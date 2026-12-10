# WhatsApp RE Methodology & Tools — Full RE Report
**Version:** 2.26.49.6 | **Date:** 2026-12-10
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

---

## 2. APK unpack

Standard `apktool d <apk>` decompile — smali, `res/`, `AndroidManifest.xml`, `assets/`, and `lib/<abi>/` (native libs, still Superpack-compressed, see §3). This is the starting point for every tool below; nothing here is novel, it just has to run before anything else does.

---

## 3. Extracting the native libraries (Superpack)

### 3.1 The problem

WhatsApp's `lib/arm64-v8a/` ships `libsuperpack.so` + a `libs.so` payload, not the real native libraries directly. `libsuperpack.so` is a decompression **loader**: Meta's "Superpack" scheme compresses the actual native libraries into a custom container (`SUPERPACK_OB`, magic `0x05ABAF0150C00100`) embedded in `libs.so`'s `.data` section, decompressed at runtime into the app's private storage. A plain `apktool` unpack never sees the decompressed originals — only the loader stub and the still-packed archive.

### 3.2 Device-based extraction (the historical approach)

The pragmatic approach used by third-party tools before a static method existed: install the APK on an emulator or rooted device, launch it once so it self-decompresses, then `adb pull` the now-plain `.so` files from the app's private data directory. Several public tools implement this (not maintained in this repo, referenced only): `duperpack` (GitHub Actions workflow, ~15 min/run, purpose-built for WhatsApp/Instagram/Messenger) and the `desuperpacking-meta-superpacked-apks` approach (reDroid emulator). `SUPERPACK-EXTRACTOR` attempts a pure static parse of the `.spo` container format but was incomplete for arm64 as of its last check.

### 3.3 Device-free extraction by emulating the vendor decompressor (the method actually used)

Rather than reverse-engineer Meta's compression codec, this repo runs Meta's own `libsuperpack.so` (arm64) under the **Unicorn** CPU emulator and lets it unpack the archive itself — no device, no Frida, no Android. Result: **84 of 84 libraries byte-exact** (sha256-verified against device-pulled ground truth), reproduced independently twice.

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
~2.5 minutes on one CPU core, peak host RSS ~0.3 GB, output: 84 files / 66 MB.

**How it works, in short:** a host-side ELF loader maps `libsuperpack.so`'s `LOAD` segments and applies relocations; a small Python libc subset backs its imports (malloc family, mem/str functions, anonymous `mmap`, TLS for the stack-protector canary); `pthread_create`/mutex/cond are implemented cooperatively (no real threads, deterministic round-robin); `qsort`'s guest comparator runs as a tiny hand-compiled guest-side stable merge sort (Unicorn cannot nest `emu_start`, so a guest callback can't call back into guest code the normal way). The vendor code is then just called directly: a driver-registration call (normally done by `JNI_OnLoad`), then `open(archive, "spo", …)` to decode the whole stream on 4 emulated worker threads, then one `next()` call per record to yield each library, with its own xxhash checked against the container's index as it comes out.

**Limits:** tied to one build's `libsuperpack.so` (function offsets are hardcoded per version); only the `spo`/`so` path is wired (file-backed paths are not); this is emulation of the vendor binary, not a documented codec — it reproduces the output without explaining the format.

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

Version-independent (re-run per build); a recent run (2.26.38.10) mapped 17,328 of 103,064 classes and 1,608 methods. Only classes/methods that log their own name are recoverable at all — heavily-logged infrastructure classes come out almost fully named, pure data/model classes not at all. Obfuscated ids churn every build, so a given `LX/…;` must be looked up fresh per version rather than reused from an older report.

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
```

Recovered exactly: field number, name, wire type, label (optional/repeated), oneof grouping, map key/value types, enum values. Not recoverable: message/enum **type names** (the APK is obfuscated down to e.g. `C39321ha`) — the field graph itself is fully linked and navigable regardless. This is the source of every proto field table across this repo's reports.

---

## 7. Bulk native decompilation

`native-decompile` is the Ghidra pipeline behind `WA_NATIVE_LIBS.md`'s reconstructed source and coverage numbers. Inputs are the 84 byte-exact libraries from §3.

```bash
# one lib, into a throwaway Ghidra project (throttle externally, e.g. nice/CPUQuota)
run_one.sh <lib.so> <out_root> [maxmem]   # runs ExportAll.java headless -> <lib>.c + <lib>.functions.tsv

# split the raw decompile into agent-sized restoration jobs
make_plan.py <decompiled_root> <plan.json> [max_kb] [restore_list]
```

`ExportAll.java` decompiles **every** function in a library and writes the raw C plus a function index (address, name, size, flags, caller count, callees, referenced strings). `make_plan.py` then groups small libraries whole and chunks large ones (any library over 2.5 MB of raw C is reduced to its exports plus a depth-3 callee closure, library-looking names excluded) into jobs sized for a restoration pass. Raw decompile output is `found` (direct tool output); restored names/comments are `inferred` unless a function's confidence is marked HIGH (justified by strings, a recognized algorithm, or a JNI name) — nothing from this stage is runtime-`tested`. See `WA_NATIVE_LIBS.md` §1 for current per-library coverage.

---

## 8. Decoding binary config tables

WhatsApp ships `assets/params_map_v4_u{1,2,4,6}.txt` — despite the `.txt` extension, these are **not text and not encrypted**: a little-endian binary map of parameter-id → storage slot, sharded by value width. `params-map-decoder` parses and validates the structure.

```bash
python3 decode.py                             # decodes the four files of the pinned APK
python3 decode.py path/to/params_map_v4_u2.txt # or an arbitrary file
```

Prints the header (magic check, version, param count, content hash, metadata shorts) and decoded entries (`param_id`, `value_type_bits`, `offset_a`, `offset_b`). This recovers the table *layout* only — the actual default values live elsewhere in the mobileconfig blob, and the exact meaning of the header's metadata shorts and the offset-pair lookup is `unknown`.

---

## 9. Crypto/encoding scheme toolkit

`wa-decrypt` is a version-aware registry of every WhatsApp wire/device encryption or encoding scheme this repo has recovered, each grounded in a specific evidence path, with a Python core (CLI + library) and a JS port for client/Baileys use. A scheme ships as `implemented` only once it is runnable and tested; schemes with unresolved parameters are shipped as `partial` or `stub` rather than fabricating a result.

| Scheme | Category | Status | What it does |
|---|---|---|---|
| `pwd_wa11` | wire | implemented | `#PWD_WA:11` 2FA password: RSA-PKCS1/OAEP-wrapped AES-256-GCM |
| `message_secret` | wire | implemented | Edit/reaction/poll message-secret bind: HKDF-SHA256 → AES-256-GCM |
| `media_enc` | wire | implemented | Media `.enc`: mediaKey → HKDF → AES-256-CBC + truncated HMAC |
| `acs_token` | device | implemented | Decode on-device `acs_token_WA_*.xml` |
| `crypt15` | device | partial | `.crypt15` backup: HKDF(rootKey) → AES-256-GCM over zlib(sqlite); needs the backup key |
| `call_keys` | wire | partial | Call/SRTP HKDF-SHA256 chain |
| `waffle_token` | wire | stub | WASafe integrity token envelope; KDF/payload still unknown |
| `opaque` | wire | stub | OPAQUE password login; KE1/KE2/KE3 layouts still open |

```bash
PYTHONPATH=. python3 -m wa_decrypt.cli list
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
| `build-ai-index` | This repo's own machine index (not WhatsApp data) | `AI_INDEX.json`/`INDEX.md` for the brain itself |
| `dav1d-fuzzing` | Coverage-fuzzing harness for the AV1 decoder on the incoming-media path | `WA_MEDIA_UPLOAD.md` §15 |

---

## 11. Out of scope on this page

This repo's brain also holds a smaller set of **runtime** tools — Frida-based stanza loggers, feature-flag togglers, and a name-recovery pass that hooks a live app on a rooted test device — used for a handful of specific findings elsewhere in these reports (always disclosed inline as such, never presented as static). They are intentionally not documented here: this page covers the offline, repeatable pipeline that produced the bulk of this repo's evidence, consistent with the "all analysis is static" note on every other report.

---

## Maintenance

This page summarizes tooling documented in the brain's `Tools/` directory. Update it when a tool's usage or results materially change, or when a new pipeline stage is added.
