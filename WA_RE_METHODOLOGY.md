# WhatsApp RE Methodology & Tools — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** The static-analysis pipeline and tooling behind every report in this repo — APK unpack, native-library (Superpack) extraction, obfuscated-name recovery, protobuf schema reconstruction, bulk native decompilation, and binary config/crypto decoding

---

## 1. Overview

Every report in this repo is produced by the same underlying pipeline, run again on each new APK version. This page documents that pipeline and the tools behind it, in the order a fresh APK moves through them. All of it is **static**: nothing here connects to a live WhatsApp server, sends a message, or intercepts traffic — consistent with every other report's "all analysis is static" note. Tools that require a live device/account (Frida instrumentation, on-device capture) are deliberately **not** covered on this page; they are a separate, narrower category used for a handful of specific findings and are out of scope for this write-up.

| # | Stage | Tool | Produces |
|---|---|---|---|
| 1 | APK unpack | `apktool` | smali, resources, manifest, native libs (compressed) |
| 2 | Native-library extraction | Superpack emulation (§3) | the real, byte-exact `.so` files |
| 3 | Obfuscated-name recovery | `smali-deobfuscator` (§4) | class/method name map |
| 4 | Deobfuscated APK rebuild | `wa-deobfuscate-apk` (§5) | an APK that opens readable in jadx/Ghidra |
| 5 | Protobuf schema reconstruction | `proto-extractor` (§6) | a single `.proto` for the whole wire format |
| 6 | Bulk native decompilation | `native-decompile` (§7) | per-function C + restored source for native libs |
| 7 | Binary config decoding | `params-map-decoder` (§8) | AB-props/feature-flag table structure |
| 8 | Crypto/encoding schemes | `wa-decrypt` (§9) | a runnable registry of every recovered wire/device crypto scheme |
| 9 | Per-version orchestration + registration | `wa-reconstruct`, `build-ai-index` (§11) | one resumable run per build, then the machine-readable index rebuilt |

§12 is the full catalog of the research archive's `Tools/` directory (name, purpose, usage one-liner); §11 is the per-build runbook. Tiers follow the research archive's `IMPORTANT.md`: `found` (direct tool output), `tested` (run against ground truth), `inferred`, `unknown`.

---

## 2. APK unpack

Standard `apktool d <apk>` decompile — smali, `res/`, `AndroidManifest.xml`, `assets/`, and `lib/<abi>/` (native libs, still Superpack-compressed, see §3). This is the starting point for every tool below; nothing here is novel, it just has to run before anything else does.

**Memory-safety rule (research archive guide, 2.26.45.10 / `found` as an operational incident, not a tool result):** never run a full-APK `jadx` Java decompile. A full ~85k-class run on a build this size crashed/rebooted the analysis machine before. The rule has no exception:

| Need | Do | Why |
|---|---|---|
| Resources, manifest, all smali | `apktool d` (full decode, not `--no-res`) | not JVM-heavy; 120k+ smali files from a 170 MB APK decoded without memory issue |
| Java-level semantics beyond smali | extract **one** `classesN.dex` (`unzip -j <apk> classesN.dex`) and run the `bin/jadx` wrapper on that file only | the `jadx-*-all.jar` manifest `Main-Class` is `jadx.gui.JadxGUI`, so `java -jar` launches the GUI; use the wrapper |
| A single class | pull its `.smali` into a scratch dir, reassemble to a standalone one-class dex with `smali.jar`, run jadx on that | sub-second and memory-trivial; used for the `WamDaily` holder class |
| Any decompile step | check `free -h` before and after | |
| `apktool: command not found` in a non-interactive shell | `java -jar <path>/apktool_3.0.2.jar d -f -o <out> <apk>` | the wrapper is not always on `PATH` |

**Validate the decoded tree before trusting any tool's output:** the target must contain a top-level `AndroidManifest.xml` (check `package=`) plus `smali`, `smali_classes2`, ... one directory per DEX. Pointing a tool at a Gradle/Android-Studio-style project folder (`app/src/main/...`) instead of a real `apktool` output silently produces empty/null results instead of an error. Since the 2.27.2.2 refresh the research archive keeps its read-only trees at `WA-APK-BETA/<version>/apktool-base` (consumer) and `WA-APK-BETA/<version>-business/apktool-base`.

---

## 3. Extracting the native libraries (Superpack)

### 3.1 The problem

WhatsApp's `lib/arm64-v8a/` ships `libsuperpack.so` + a `libs.so` payload, not the real native libraries directly. `libsuperpack.so` is a decompression **loader**: Meta's "Superpack" scheme compresses the actual native libraries into a custom container (`SUPERPACK_OB`, magic `0x05ABAF0150C00100`) embedded in `libs.so`'s `.data` section, decompressed at runtime into the app's private storage. A plain `apktool` unpack never sees the decompressed originals — only the loader stub and the still-packed archive.

### 3.2 Device-based extraction (the historical approach)

The pragmatic approach used by third-party tools before a static method existed: install the APK on an emulator or rooted device, launch it once so it self-decompresses, then `adb pull` the now-plain `.so` files from the app's private data directory. Several public tools implement this (not maintained in this repo, referenced only): `duperpack` (GitHub Actions workflow, ~15 min/run, purpose-built for WhatsApp/Instagram/Messenger) and the `desuperpacking-meta-superpacked-apks` approach (reDroid emulator). `SUPERPACK-EXTRACTOR` attempts a pure static parse of the `.spo` container format but was incomplete for arm64 as of its last check.

### 3.3 Device-free extraction by emulating the vendor decompressor (the method actually used)

Rather than reverse-engineer Meta's compression codec, this repo runs Meta's own `libsuperpack.so` (arm64) under the **Unicorn** CPU emulator and lets it unpack the archive itself — no device, no Frida, no Android. Result (2.26.49.6): **84 of 84 libraries byte-exact** (sha256-verified against device-pulled ground truth), reproduced independently twice. On 2.27.2.2 the same unmodified `spemu.py` yields **89 libraries** (2.27.2.2, see 3.4).

**Inputs** (never committed — APK binaries are proprietary and gitignored):
```bash
unzip split_config.arm64_v8a.apk 'lib/arm64-v8a/*'   # -> libs.so, libsuperpack.so
# the archive = the ELF .data section of libs.so (readelf -S libs.so to find offset/size)
python3 -c "d=open('libs.so','rb').read(); open('archive.bin','wb').write(d[0x3d0:0x3d0+0xe9e01a])"
```

**Usage:**
```bash
pip install --user unicorn
ulimit -v 8000000
nice -n 19 python3 -u spemu.py libsuperpack.so archive.bin OUT_DIR
python3 verify_emu.py OUT_DIR /path/to/ground-truth-libs
```
~2.5 minutes on one CPU core, peak host RSS ~0.3 GB, output: 84 files / 66 MB (2.26.49.6 figures; time and size of the 2.27.2.2 run were not recorded).

**How it works, in short:** a host-side ELF loader maps `libsuperpack.so`'s `LOAD` segments and applies relocations; a small Python libc subset backs its imports (malloc family, mem/str functions, anonymous `mmap`, TLS for the stack-protector canary); `pthread_create`/mutex/cond are implemented cooperatively (no real threads, deterministic round-robin); `qsort`'s guest comparator runs as a tiny hand-compiled guest-side stable merge sort (Unicorn cannot nest `emu_start`, so a guest callback can't call back into guest code the normal way). The vendor code is then just called directly: a driver-registration call (normally done by `JNI_OnLoad`), then `open(archive, "spo", …)` to decode the whole stream on 4 emulated worker threads, then one `next()` call per record to yield each library, with its own xxhash checked against the container's index as it comes out.

**Limits:** tied to one build's `libsuperpack.so` (function offsets are hardcoded per version; the hardcoded offsets still worked unchanged on 2.27.2.2, see 3.4); only the `spo`/`so` path is wired (file-backed paths are not); this is emulation of the vendor binary, not a documented codec — it reproduces the output without explaining the format. The research archive's 2.26.45.10 guide listed "byte-exact static extraction of the superpack container" as an open problem (only a device-captured `.spo` gave `found`-tier sizes, a static index alone could not recover per-file boundaries); the emulation route above closes that for the extraction itself (2.26.49.6 `tested` against device ground truth), while the container's own codec/header layout is still unexplained (`unknown`). The static index-level diff (`Tools/superpack-extraction/extract_libs_so_archive.py`, no device) remains the cheap way to compare two builds' container size and index before a full emulation run.

### 3.4 Re-run on 2.27.2.2 (2.27.2.2)

| Item | 2.26.49.6 | 2.27.2.2 (consumer) | Tier |
|---|---|---|---|
| `libs.so` `.data` (= archive) offset / size | `0x3d0` / `0xe9e01a` (15,327,258 B) | `0x3d0` / `0xec1870` (15,472,752 B); `libs.so` is 15,474,904 B | found (`readelf -S`) |
| `libsuperpack.so` size | 220,920 B | 220,920 B (sha256 `fe24d809…`; the Business build has the same hash) | found |
| Records / libraries unpacked | 84 | **89** (`spemu.py` unchanged, exit 0, vendor per-record xxhash check on) | found |
| Verification | sha256 vs device-pulled libs | no device ground truth for this build: only the vendor's own xxhash check, not sha256-compared | found (method), not `tested` |

Against 2.26.49.6 the research archive records 63 changed, 20 byte-identical, 6 new (`libar-bundle6`, `libar-bundle7`, `libavif_utils_wa`, `libdgw-tigon-service`, `libmlock`, `libtranscription_executorch`) and 1 removed (`libwa_sandboxed_gifimage`). Per-lib ELF facts (size, sha256, exports, NEEDED, build-id, status vs old) come from `Tools/native-decompile/lib_facts.py` into `native-libs/research/2.27.2.2/facts.json`. Whether the `libs.so` header/index layout changed beyond the section size was not diffed.

---

## 4. Recovering obfuscated names

WhatsApp ships Redex-obfuscated code: classes read `LX/C66432yA;`, methods `A00`, fields `A0O`, with `.source` and Kotlin `@Metadata` stripped. What survives is the app's own logging: many methods log a `"<RealClassName>/<realMethod> …"` tag, and that string sits inside the very method it names. `smali-deobfuscator` mines these tags.

```bash
# 1) build the map from an extracted APK's smali dirs
python3 deobfuscate_names.py build <project>/smali <project>/smali_classes* -o name-map.json

# 2) look names up (both directions + substring grep)
python3 lookup.py name-map.json 'LX/0Xb;'          # obfuscated -> readable + methods
python3 lookup.py name-map.json ConnectionThread   # readable -> obfuscated class(es)
python3 lookup.py name-map.json --grep Handshake

# 3) annotate smali in place with readable-name comments (still reassembles)
python3 deobfuscate_names.py annotate <smali-dir> --map name-map.json
```

Version-independent (re-run per build); the last recorded run in the research archive is on 2.26.38.10 (no 2.27.2.2 name map exists under `Tools/smali-deobfuscator/research/`), which mapped 17,328 of 103,064 classes and 1,608 methods. Only classes/methods that log their own name are recoverable at all — heavily-logged infrastructure classes come out almost fully named, pure data/model classes not at all. Obfuscated ids churn every build, so a given `LX/…;` must be looked up fresh per version rather than reused from an older report.

---

## 5. Rebuilding a deobfuscated APK

`wa-deobfuscate-apk` consumes the name map from §4 and rebuilds an APK where every confidently-recovered class is renamed to `Lcom/whatsapp/deob/<ReadableName>__<origLeaf>;` (the original obfuscated leaf id is kept in the name, so it's always traceable back) and every reference to it is rewritten consistently. Methods are annotated (`# >> method: <name>` comments) rather than renamed, since renaming would require resolving every virtual/inherited dispatch site, which isn't safe to do automatically.

```bash
python3 deobfuscate_apk.py --project <apktool-project> --map name-map.json -o out-deob.apk --rebuild
```

The result opens in jadx/JEB/Ghidra with real class names instead of `LX/…;` ids. `--rebuild` uses `apktool b` + a throwaway dev keystore + `zipalign`/`apksigner`; the native `lib/` layer is repackaged untouched, so it stays byte-identical.

---

## 6. Reconstructing the protobuf schema

WhatsApp's wire messages are protobuf-lite. Every message class encodes its own schema in one call: `GeneratedMessageLite.newMessageInfo(DEFAULT_INSTANCE, "<info-string>", objArr)`. The info string is a protobuf-lite `RawMessageInfo` stream (field numbers, wire types, oneof/hasbits layout); the parallel `Object[]` carries field names and the class references for enum/repeated-message/oneof/map fields. `proto-extractor` decodes both and rebuilds the full schema as a single protoc-valid `.proto` (`proto2`) plus a machine-readable `schema.json`.

```bash
python3 wa_proto_extractor.py <java_src_dir> <out_dir>
python3 wa_proto_extractor.py --test   # self-check: decode + print ClientPayload
extract_from_smali.sh <apktool_dir> <out_dir> [jadx]   # 2.26.49.x and later: feed jadx only the protobuf-class smali, then extractor + deobfuscate.py + protoc
python3 diff_versions.py OLD_schema.json NEW_schema.json OUT.md OLD_label NEW_label   # name-independent version diff
```

Recovered exactly: field number, name, wire type, label (optional/repeated), oneof grouping, map key/value types, enum values. Not recoverable from the APK alone: message/enum **type names** (the APK is obfuscated down to e.g. `C39321ha`) — the field graph itself is fully linked and navigable regardless. `deobfuscate.py` maps part of them back to real names by matching field-name/number fingerprints against Cobalt's vendored WhatsApp-Web `.proto` (matched types only; the rest keep their obfuscated id; inferred by structural match unless the field-name signature is exact). This is the source of every proto field table across this repo's reports.

**2.27.2.2 (found, static):** the `extract_from_smali.sh` run on the consumer `base.apk` gives **1102 messages / 256 enums**, `protoc` OK (2.26.49.6: 1087 / 248); Business 2.27.2.2: 971 / 256 (Business 2.26.49.5: 959 / 248). `deobfuscate.py` mapped 459 messages + 150 enums to real names on the consumer build. `diff_versions.py` matches classes by a name-independent signature (field number, type kind, label), because class names rotate per build: 1046 identical, 37 changed (similarity >= 0.6), 16 unmatched (new or heavily changed) vs 2.26.49.6; Business 924 / 30 / 15. A map-typed field shows up as "changed" when the map's key/value type kind changed in the extractor's normalisation, so check the row before calling it a wire change. The full-jadx runs behind research dirs up to 2.26.48.10 drop about 390 of ~1075 protobuf classes and are incomplete; the smali route is the reference since 2.26.49.6.

---

## 7. Bulk native decompilation

`native-decompile` is the Ghidra pipeline behind `WA_NATIVE_LIBS.md`'s reconstructed source and coverage numbers. Inputs are the byte-exact libraries from §3 (84 for 2.26.49.6; 89 for 2.27.2.2 (2.27.2.2), all 89 Ghidra-dumped).

```bash
# one lib, into a throwaway Ghidra project (throttle externally, e.g. nice/CPUQuota)
run_one.sh <lib.so> <out_root> [maxmem]   # (GHIDRA_INSTALL_DIR / JAVA_HOME override the defaults) runs ExportAll.java headless -> <lib>.c + <lib>.functions.tsv

# split the raw decompile into agent-sized restoration jobs
make_plan.py <decompiled_root> <plan.json> [max_kb] [restore_list]
```

`ExportAll.java` decompiles **every** function in a library and writes the raw C plus a function index (address, name, size, flags, caller count, callees, referenced strings). `make_plan.py` then groups small libraries whole and chunks large ones (any library over 2.5 MB of raw C is reduced to its exports plus a depth-3 callee closure, library-looking names excluded) into jobs sized for a restoration pass. Raw decompile output is `found` (direct tool output); restored names/comments are `inferred` unless a function's confidence is marked HIGH (justified by strings, a recognized algorithm, or a JNI name) — nothing from this stage is runtime-`tested`. See `WA_NATIVE_LIBS.md` §1 for current per-library coverage.

### 7.1 2.27.2.2 additions (2.27.2.2)

| Item | Fact | Tier |
|---|---|---|
| Ghidra / JDK | the 2.27.2.2 dump ran on Ghidra 12.2 with Temurin JDK 25 (from the per-lib `ghidra.log`); `run_one.sh` still defaults to Ghidra 12.1.3 / JDK 21 unless `GHIDRA_INSTALL_DIR` / `JAVA_HOME` are set; `maxmem` is passed as `GHIDRA_HEADLESS_MAXMEM` (and `MAXMEM`) | found |
| `lib_facts.py <libs_dir> <out.json> [old_facts.json]` | ELF facts per lib + status vs the old build's facts | found |
| `fn_diff.py <old_tsv(.gz)> <new_tsv>` | function delta across builds; `FUN_<addr>` names move, so functions are matched by a name-independent fingerprint (size, sorted callee names, referenced strings), exported/JNI names by name | found (tool); matching is heuristic, tiny added/removed rows are largely PLT-thunk noise |
| `make_lib_deltas.py <repo> <old_ver> <new_decompiled_root> <out_dir> [cap_kb]` | per changed lib: delta JSON + raw C of the added functions (largest/string-bearing first, capped) so a reviewer reads the delta, not the whole lib | found |
| Result vs 2.26.49.6 | most changed libs are rebuild-only (same functions, different bytes: inferred from fingerprint matching); `libwasafe.so` is the substantial change (12,960 -> 21,608 B; `WASafeSignalsPrepare` is no longer a stub) | found (sizes), inferred (rebuild-only) |
| Restored source | `native-libs/<lib>/src/` is still the 2.26.49.6 state; not ported to 2.27.2.2 | found |
| `Tools/native-decompile/workflows/` | orchestration scripts used for the refresh (`native_libs_2_27_2_2.js`, `proto_delta_2_27_2_2.js`, `refresh_docs_2_27_2_2.js`, `restore_full.js`, `dev_beta_features.js`) | found |


---

## 8. Decoding binary config tables

WhatsApp ships `assets/params_map_v4_u{1,2,4,6}.txt` (changed in 2.27.2.2: a fifth shard `params_map_v4_u12.txt` is also shipped, see below) — despite the `.txt` extension, these are **not text and not encrypted**: a little-endian binary map of parameter-id → storage slot, sharded by value width. `params-map-decoder` parses and validates the structure.

```bash
python3 decode.py                             # decodes the four files of the pinned APK
python3 decode.py path/to/params_map_v4_u2.txt # or an arbitrary file
```

Prints the header (magic check, version, param count, content hash, metadata shorts) and decoded entries (`param_id`, `value_type_bits`, `offset_a`, `offset_b`). On 2.27.2.2 (found) the decoder reports `VALID` for all five files (u1 684 entries, u2 23,988, u4 79, u6 33, u12 11); consumer and Business assets are byte-identical per the research archive. The `u{N}` suffix may be a MobileConfigUnitType id rather than a value width (inferred, research archive `Etc/params-map-format.md`); whether u12 existed in 2.26.49.6 is unknown. This recovers the table *layout* only — the actual default values live elsewhere in the mobileconfig blob, and the exact meaning of the header's metadata shorts and the offset-pair lookup is `unknown`.

---

## 9. Crypto/encoding scheme toolkit

`wa-decrypt` is a version-aware registry of every WhatsApp wire/device encryption or encoding scheme this repo has recovered, each grounded in a specific evidence path, with a Python core (CLI + library) and a JS port for client/Baileys use. A scheme ships as `implemented` only once it is runnable and tested; schemes with unresolved parameters are shipped as `partial` or `stub` rather than fabricating a result.

| Scheme | Category | Status | Needs | What it does |
|---|---|---|---|---|
| `pwd_wa11` | wire | implemented | the server's RSA public key | `#PWD_WA:11` 2FA password: RSA-PKCS1/OAEP-wrapped AES-256-GCM; builds/decrypts the blob |
| `message_secret` | wire | implemented | 32 B message secret + original message id + IV, from a captured stanza/ciphertext | Edit/reaction/poll-vote message-secret bind: HKDF-SHA256 -> AES-256-GCM (`iv(12) \|\| ciphertext \|\| tag(16)`) |
| `media_enc` | wire | implemented | the 32 B media key shipped with the message | Media `.enc`: mediaKey -> HKDF -> AES-256-CBC + truncated HMAC |
| `acs_token` | device | implemented | the on-device `acs_token_WA_*.xml` file | **Decodes** (a token, not ciphertext) the account-switcher/companion token |
| `crypt15` | device | partial | the user's 64-char backup key | `.crypt15` backup: HKDF(rootKey) -> AES-256-GCM over zlib(sqlite); the header offset varies per file, inspect before assuming a fixed one |
| `call_keys` | wire | partial | none | Call/SRTP HKDF-SHA256 chain; documented, not independently re-verified against a given build's Android natives |
| `waffle_token` | wire | stub | native-side observation (runtime, out of scope here) | WASafe integrity token envelope; KDF/payload layout not recovered |
| `opaque` | wire | stub | native-side observation (runtime, out of scope here) | OPAQUE password login; KE1/KE2/KE3 layouts still open |

**Version resolution:** each scheme declares the build it is known for and resolves parameters newest-`<=`-requested, so a newer build keeps working with a scheme's latest known parameters until someone adds a version entry. If a refresh finds a scheme-relevant change (a new KDF label, a changed envelope magic), add a new version entry under `Tools/wa-decrypt/wa_decrypt/schemes/<scheme>.py` instead of overwriting the old one; the registry keeps old-version correctness. The 2.26.45.10 pass found no scheme-relevant change (binary-node codec and superpack container came back byte-identical), and most schemes are pinned at 2.26.35.x / 2.26.36.1 in the research archive (`found`, registry pins; not re-derived per build). `list --detect <apktool_dir>` reports which schemes apply to a decoded tree.

**Hard rule:** never fabricate a decrypted result for a `stub`/`partial` scheme missing its required input. The CLI/library refuse by design; anything built on top must keep that. `waffle_token` and `opaque` cannot be decrypted from static APK analysis alone.

```bash
PYTHONPATH=. python3 -m wa_decrypt.cli list [--detect <apktool_dir>]
PYTHONPATH=. python3 -m wa_decrypt.cli info pwd_wa11
PYTHONPATH=. python3 -m wa_decrypt.cli run media_enc --in image.enc media_key=hex:<32B> media_type=str:image
```

No real WhatsApp keys, tokens, or passwords are stored in the toolkit — only the scheme logic. See each report's own Baileys section for the same constructions applied to a specific message type.

---

## 10. Narrower, topic-specific extraction scripts

One-off scripts that fed a single report or audit rather than the general pipeline above:

| Script | Extracts | Feeds |
|---|---|---|
| `ab-props-android-extraction` | Feature-flag/AB-prop defaults from smali tables + Stable-ID registry + MobileConfig call sites | `WA_AB_PROPS.md` |
| `wam-daily-extraction` | `WamDaily` numeric-id ↔ Falco-name field catalog | `WA_WAM_ANALYTICS.md` |
| `message-context-info-audit` | `messageContextInfo`/`BotMetadata`/`sessionTransparencyMetadata`/TEEResponse schema | `WA_META_AI.md` |
| `protocol-message-audit` | `ProtocolMessage` field/behavior validation | `WA_MESSAGE_SECRETS.md` |
| `message-stanza-extension-extraction` | Message-stanza child-node/attribute handler inventory | `WA_MESSAGE_STANZA_EXTENSIONS.md` |
| `apk-link-audit` | `wa.me`/`api.whatsapp.com` literal-to-call-site tracing | Deep-link coverage checks across reports |
| `dav1d-fuzzing` | Coverage-fuzzing harness for the AV1 decoder on the incoming-media path | `WA_MEDIA_UPLOAD.md` §15 |

**Version-pinned scripts (research archive guide, 2.26.45.10, `found`):** `message-context-info-audit/audit.mjs` hardcodes 2.26.35.8-era anchor class names (`MessageContextInfo`, `BotMetadata`), and needs a local Baileys checkout (`WAProto/WAProto.proto` + `protobufjs`) plus a full jadx `sources/X` tree exposing `_FIELD_NUMBER` constants. `message-stanza-extension-extraction` hardcodes the handler interface name and a fixed set of per-build ProGuard accessor method names it greps for in decompiled Java (not smali); R8 re-pools those identifiers every release, and the tool needs the interface's new name before it can find implementors. Neither is a quick fix (renaming constants is not enough; the missing inputs are structural), and both need a broader-than-single-class decompile that §2's rule forbids doing wholesale. Their last verified inputs are 2.26.35.8; do not assume they run on a later build.

---

## 11. Per-version runbook

The order the research archive follows for a new build (consumer `com.whatsapp` and Business `com.whatsapp.w4b`). All commands are repo-relative in the research archive; paths below are examples.

| Step | Action | Tool / command | Output |
|---|---|---|---|
| 1 | Decode both APKs fully | `apktool d -f -o WA-APK-BETA/<ver>/apktool-base <apk>` (§2) | smali + res + manifest |
| 2 | Structural reconstruction, 9 stages: inventory, config, java, proto, superpack, native, jni, decrypt-plan, report | `python3 Tools/wa-reconstruct/reconstruct.py [--apk <apk>] <apktool_dir> <version>` | `Tools/wa-reconstruct/out/<version>/` (gitignored) |
| 3 | Per-dimension extraction against the decoded tree | see the list below | `research/<version>/` dirs next to each topic |
| 4 | Decrypt-capability check | `wa_decrypt.cli list --detect <apktool_dir>` (§9) | which schemes apply |
| 5 | Register the findings | `python3 Tools/build-ai-index/build_index.py`, also with `--check` (must exit 0) | `INDEX.md`, `AI_INDEX.json` |

**`wa-reconstruct`** is the canonical resumable per-version pipeline. It requires the `apktool`-decoded directory, not the raw `.apk` or a Gradle folder. Each stage writes a `.STAGE.done` marker under `out/<version>/`; delete the whole output dir (not single markers) to force a clean rerun. Flags: `--dry-run`, `--force`, `--java-depth {names,decompile,full}` (default `names`, smali-only and safe), `--native-depth {exports,functions,full}` (default `exports`). Honest scope (`inferred`/`unknown` stay marked): "deobfuscate" means readable renamed code only where evidence exists (smali self-log tags, the Cobalt proto dictionary, protobuf metadata, never-obfuscated descriptors) and original Kotlin source does not round-trip; "decrypt everything" means decoding the artifacts that are not actually encrypted (superpack `libs.so`, `params_map_v4`, persisted ids, manifest/resources) while key-gated data (message-secret, backup, OPAQUE, WAFFLE) gets a capture plan and never fabricated plaintext; native "source" is Ghidra/Hopper pseudo-C plus recovered boundaries, strings, xrefs and a JNI binding map, with Rust natives near-unreadable (`unknown`). Prerequisites: Python >= 3.10, `protoc`, binutils; the Ghidra/JADX engines are optional (the tool degrades to binutils plus the repo tools).

**Step 3 dimensions** (each diffed against the last-analyzed baseline; an `inferred` match, e.g. a class matched only by field count, is not upgraded to `found` without a unique identifying string):

| Dimension | Tool | Output dir |
|---|---|---|
| Proto schema | `proto-extractor` + `deobfuscate.py` against the vendored Cobalt `.proto` (§6) | `Tools/proto-extractor/research/<ver>/` |
| GraphQL/MEX/www ops | diff each `assets/*_client_persist_ids.json` catalog keyed on `operation_name`, old vs new `doc_id` | `Querys/graphql-diff-<old>-to-<new>.md` |
| richResponse/GenAI | `search-whatsapp-rich-responses/scripts/dex_rich_scan.py` + `dex_deep_trace.py` over extracted DEX | `Messages/richResponseMessage/research/<ver>/` |
| Binary-node (XMPP stanza) codec | targeted smali reads of the decoder/encoder/token-dictionary classes, grepping by tag-byte constants, not by old obfuscated names | `Protocols/binary-node-encoding/research/<ver>/` |
| Native libs / superpack | `superpack-extraction` static index diff, or the Unicorn emulation (§3.3) | `Tools/superpack-extraction/research/<ver>/` |
| WAM telemetry | locate the `WamDaily` holder (`grep -rl "wam_daily" smali*`), single-class decompile (§2), then `wam-daily-extraction` | `Protocols/wam-daily/research/<ver>/` |

The research archive's guide was written for consumer 2.26.45.10 / Business 2.26.45.7 and is a methodology page (how), distinct from the per-version "what was found" pages. The 2.27.2.2 refresh was driven by the orchestration scripts under `Tools/native-decompile/workflows/` (§7.1); `wa-reconstruct` was not re-run on 2.27.2.2 as part of this write-up (not verified).

---

## 12. Tool catalog (`Tools/`)

The research archive counts 28 deterministic tools; 26 directories exist under `Tools/` on disk in the checked tree (the count difference was not reconciled). Detailed usage for the pipeline tools is in §3-§9; this table is the whole catalog. Evidence per tool is its own output tier, never `tested` against a live server.

| Tool | Purpose | Usage one-liner | Detail |
|---|---|---|---|
| `wa-reconstruct` | resumable per-version pipeline: inventory, config, java, proto, superpack, native, jni, decrypt-plan, report | `python3 Tools/wa-reconstruct/reconstruct.py <apktool_dir> <ver>` | §11 |
| `superpack-extraction` | device-free extraction of the Superpack native libs: Unicorn emulation of the vendor `libsuperpack.so` (`emu/spemu.py`, `verify_emu.py`) plus a static index extractor | `python3 -u spemu.py libsuperpack.so archive.bin OUT_DIR` | §3 |
| `smali-deobfuscator` | name map from self-logged `"<Class>/<method>"` tags; lookup; in-place smali annotation | `deobfuscate_names.py build <smali dirs> -o name-map.json` | §4 |
| `wa-deobfuscate-apk` | rebuild an APK with recovered class names (`Lcom/whatsapp/deob/...`) | `deobfuscate_apk.py --project <dir> --map name-map.json -o out.apk --rebuild` | §5 |
| `apk-rebuild` | rebuild an apktool project 1:1 into a signed installable APK (`apktool b`, dev keystore, `zipalign`, `apksigner`); not a Gradle port, since AAPT2 rejects raw decompiled `res/` | `Tools/apk-rebuild/rebuild.sh <apktool-dir> [out-name]` | below |
| `proto-extractor` | whole-schema `.proto` + `schema.json` from protobuf-lite classes; Cobalt name matching; version diff | `wa_proto_extractor.py <java_src> <out>`; `extract_from_smali.sh <apktool_dir> <out>` | §6 |
| `native-decompile` | Ghidra bulk export, job planner, ELF facts, function-delta tools, coverage/status reports | `run_one.sh <lib.so> <out_root> [maxmem]` | §7 |
| `params-map-decoder` | decode `params_map_v4_u*.txt` binary tables | `python3 decode.py [file]` | §8 |
| `wa-decrypt` | version-aware crypto/encoding scheme registry (Python CLI + JS port) | `python3 -m wa_decrypt.cli run <scheme> ...` | §9 |
| `ab-props-android-extraction` | AB-prop defaults: older named `*_CODE` smali table joined with the target's typed default maps, Stable-ID registry and MobileConfig call sites; no local path dependence | `python3 extract_ab_props.py ...` (see tool README) | §10 |
| `wam-daily-extraction` | `WamDaily` numeric-id <-> Falco-name field catalog from a jadx source tree | `python3 extract_wam_daily.py <WamDaily.java> ...` | §10 |
| `message-context-info-audit` | `messageContextInfo` / `BotMetadata` / `sessionTransparencyMetadata` / TEEResponse schema audit (Node `.mjs`) | `node audit.mjs` (needs a Baileys checkout + jadx tree) | §10, 2.26.35.8-pinned |
| `protocol-message-audit` | `ProtocolMessage` field/behavior extraction and offline validation; also AI-bot call and chat-theme audits | `node Tools/protocol-message-audit/extract.mjs <baileys> <jadx X dir> <out>` | §10, 2.26.35.8-pinned |
| `message-stanza-extension-extraction` | message-stanza handler inventory from a jadx tree: direct child-node and attribute lookups, unresolved methods, companion-mode allowlist | `python extract_message_stanza_extensions.py <jadx-sources> <out.json> --version <v> --expected-handlers <n>` | §10, build-pinned |
| `apk-link-audit` | trace `wa.me` / `api.whatsapp.com` literals (and compiled-manifest intent filters) to DEX classes/methods across APKS/XAPK/APKM/APK/DEX inputs | `python apk_link_audit.py <artifact> --version <v> [--term <t>]` | §10 |
| `search-whatsapp-rich-responses` | skill + scripts for `richResponseMessage`/Unified Response renderers: DEX scan, deep trace, reverse refs, schema extraction, scan comparison | `scripts/dex_rich_scan.py`, `dex_deep_trace.py`, `compare_rich_scans.py` | §11 |
| `dav1d-fuzzing` | deterministic coverage-fuzz setup for the AV1 decoder version on the incoming-media path | see tool README | §10 |
| `baileys-group-history` | patch for a version-pinned Baileys checkout (`7.0.0-rc14`) adding Android-style group-history bundle creation/upload, reusing Baileys' `media_conn`, streaming encryption and relay code; evidence is WhatsApp 2.26.35.2, a clean apply does not prove wire compatibility | `git apply Tools/baileys-group-history/baileys-7.0.0-rc14.patch` (after checking the base commit) | n/a |
| `build-ai-index` | deterministic message/doc catalog; validates every `Messages/<shortName>/` against its usage files | `python3 Tools/build-ai-index/build_index.py [--check]` | §10 |
| `docs-export` (2.27.2.2 addition) | regenerate docs-repo pages deterministically from the research archive: `gen_graphql_page.py` (`WA_GRAPHQL_MEX_IDS.md`), `gen_message_catalog.py` (`WA_MESSAGE_CATALOG.md`), `gen_native_libs_page.py` (`WA_NATIVE_LIBS.md` plus per-lib download zips) | `gen_graphql_page.py [--out PATH] [--version V] [--prev V] [--date D]` | below |
| `whatsbaron` | interop tooling from the WhatsBaron client project (WhatsApp 2.26.36.1 on a rooted test device) | n/a | runtime, §13 |
| `frida`, `frida-feature-flags`, `frida-name-recovery`, `frida-richresponse-capture` | runtime Frida tools: stanza loggers, feature-gate toggler, runtime class-name recovery, raw rich-response JSON capture | n/a | runtime, §13 |

The `native-decompile` directory also holds, beyond §7: `coverage.py <repo> <decompiled_root> [--missing OUT.json]` (per-lib share of decompiled functions that appear in some `native-libs/<lib>/src/*.md` index), `status.py <repo> <decompiled_root> <plan_full.json>` (regenerates `native-libs/RESTORATION-STATUS.md`), `plan_full.py <repo> <decompiled_root> <work_dir> [--write-auto]` (plans restoration of every not-yet-covered function: trivial single-call thunks get a deterministic auto index, the rest is cut into address-ordered chunks; open-source engines such as `libexecutorch.so`, `libdav1d.so` or `libDav1dExo.so` are mapped to upstream instead), `make_source_index.py` (source-restoration/function-index overview; hardcoded to the 2.26.49.6 research dirs), plus `RESUME.md`. **`apk-rebuild` caveats:** the rebuilt APK keeps the package name but is signed with a new certificate, so it will not install over the Play-Store build without an uninstall; the native `lib/` layer is repackaged untouched (byte-identical); output (proprietary bytes) is gitignored; verified by the research archive on 2.26.41.6 (175 MB signed APK, 13 dex plus `libs.so`), not on 2.27.2.2. **`docs-export`** generators are read-only against the research archive and deterministic (same inputs, byte-identical page); the `gen_graphql_page.py` Business input is optional and shows `unknown` when the Business assets are absent.

---

## 13. Out of scope on this page

This repo's research archive also holds a smaller set of **runtime** tools — Frida-based stanza loggers, feature-flag togglers, and a name-recovery pass that hooks a live app on a rooted test device — used for a handful of specific findings elsewhere in these reports (always disclosed inline as such, never presented as static). They are intentionally not documented here: this page covers the offline, repeatable pipeline that produced the bulk of this repo's evidence, consistent with the "all analysis is static" note on every other report.

---

## Maintenance

This page summarizes tooling documented in the research archive's `Tools/` directory. Update it when a tool's usage or results materially change, or when a new pipeline stage is added.

Extended 2026-12-31 with the research archive's RE-and-decrypt guide (2.26.45.10), and the `Tools/` catalog (§11-§12); the guide's own build-specific claims keep their 2.26.45.10 tag. Re-verified 2.27.2.2 (2026-12-31): tool descriptions and usage re-checked against the research archive's `Tools/` tree; version-specific numbers carry inline tags. Not re-run on 2.27.2.2: the `smali-deobfuscator` / `wa-deobfuscate-apk` outputs (§4, §5), the `wa-decrypt` registry statuses (§9, unchanged in the research archive README), and the §10 one-off scripts.
