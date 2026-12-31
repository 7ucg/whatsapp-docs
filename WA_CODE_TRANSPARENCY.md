# WhatsApp Code Transparency — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** APK code-transparency JWTs (`fb_code_transparency_signed.jwt`, `code_transparency_signed.jwt`): format, signing certificate, per-version manifest contents, local verification, in-app usage; and the unrelated native artifact-transparency verifier `libtransparency.so` (Ed25519 profiles, protobuf layout, result codes)

---

## 1. Overview

"Transparency" names two **unrelated** mechanisms in the WhatsApp Android APK. Do not merge them.

| | Bundle code transparency | Native artifact transparency |
|---|---|---|
| What | Two signed JWT files listing SHA-256 digests of shipped code files | `libtransparency.so`, a JNI Ed25519 verifier for server-signed artifact records |
| Files | `assets/fb_code_transparency_signed.jwt`, `META-INF/code_transparency_signed.jwt` | `libtransparency.so` (1 export), Java class `com.whatsapp.infra.transparency.TransparencyVerifier` |
| Covers | The APK's own code: `classes*.dex`, `lib/**/*.so`, some `assets/` descriptors, `AndroidManifest.xml` | Downloaded/produced artifacts: on-device ML model ledger (scam detection), federated-analytics jobs |
| Signer | Meta self-signed RSA certificate embedded in each JWT (`x5c`) | Meta Ed25519 keys embedded in the `.so` (4 public keys) |
| Verified by | Not by the app (no reference found, section 6); by an external party holding JWT + APK | The app itself, at runtime, per artifact |
| Tier of the link between them | none found in code (`inferred` from absence) | |

The research archive doc `Etc/code-transparency.md` describes only the JWT side and calls `libtransparency.so` a complement; the code shows no data flow between them (`inferred`, section 8).

Evidence: JWT structure `found` (decoded header/payload/certificate, plus hash re-computation at 2.27.2.2); platform purpose of the scheme `inferred` (general Android App Bundle knowledge, not stated in the files); `libtransparency.so` ELF facts and decompile `found`; nothing `tested` on a live server or device. Related reports: `WA_NATIVE_LIBS.md` (library catalog), `WA_CENSORSHIP_CIRCUMVENTION.md` (`libgojni.so` proxy bridge), `WA_CLIENT_INTEGRITY.md`, `WA_CLIENT_MOD_DETECTION.md`, `WA_DEV_BETA_FEATURES.md` (debug policy names).

---

## 2. Bundle code transparency: files and format

### 2.1 Files

| File | Path in APK | Size 2.26.34.4 | Size 2.27.2.2 consumer | Size 2.27.2.2 Business |
|---|---|---|---|---|
| `fb_code_transparency_signed.jwt` | `assets/` | 19,690 B | 28,286 B | 9,722 B |
| `code_transparency_signed.jwt` | `META-INF/` | 9,462 B | 21,658 B | 10,298 B |

Both exist in consumer and Business at the same two paths (`found`, 2.26.33.74 Business, 2.26.49.5 and 2.27.2.2 Business). Sizes of the 2.26.34.4 column are for the consumer build.

### 2.2 Envelope

| Item | Value | Tier |
|---|---|---|
| Format | JWS compact serialization, `header.payload.signature`, base64url | `found` |
| Header | `{"typ":"jwt","alg":"RS256","x5c":[<1 entry>]}` | `found` |
| Signature length | 512 bytes (RSA-4096 modulus size, `inferred` from length; both files, 2.27.2.2 consumer) | `found` (length), `inferred` (key size) |
| `x5c` | exactly one DER certificate, base64 (standard, not base64url) | `found` |
| Signature verification | not performed in the research archive or here | `unknown` |

### 2.3 Signing certificate (`x5c[0]`)

DER bytes are byte-identical across both files and across consumer and Business, verified with `openssl x509` on all four extractions at 2.26.34.4 and again at 2.26.49.6 / 2.27.2.2 (`found`). The key has not rotated since 2.26.34.4.

| Field | Value |
|---|---|
| Subject = Issuer (self-signed) | `C=US, ST=California, L=Menlo Park, O=Meta Platforms Inc., OU=Meta Mobile, CN=Meta Platforms Inc.` |
| notBefore | 2026-08-18 19:47:11 GMT |
| notAfter | 2028-08-17 19:47:11 GMT |
| Serial | `3171FA94189FD3FD6924A48D160607F559CBA4F4` |
| SHA-256 fingerprint | `00:47:44:57:14:90:C7:08:69:EC:18:05:1A:E7:15:D0:C5:81:B8:E1:62:DC:16:58:B4:89:01:6C:A1:25:79:76` |

A 2-year window starting 2026-08-18 suggests a recently issued key (`inferred`); whether it replaced an older certificate is `unknown` (older APK snapshots were not compared). The certificate is self-signed, so it is no trust anchor by itself: a verifier needs the fingerprint from an independent channel.

### 2.4 Intended scheme (`inferred`)

Google's bundletool can emit a signed code-transparency JWT at bundle build time. The developer's own key (separate from the Play upload/distribution key) signs a manifest of every DEX and native-library file with its SHA-256. A party holding the JWT plus a delivered APK/split can recompute the hashes and detect re-signing or code modification introduced by the distributor. Stock tooling scopes it to `classes*.dex` and `lib/**/*.so`. This purpose is not stated in the files themselves.

---

## 3. Manifest schemas

The two files are structurally different, not copies (`found`).

| | `assets/fb_code_transparency_signed.jwt` | `META-INF/code_transparency_signed.jwt` |
|---|---|---|
| Payload root | `{"versions":[{"version":4,"codeTransparencyRelatedFile":[...]}]}` | `{"codeRelatedFile":[...]}` |
| Version wrapper | yes, `version: 4` | none |
| Digest key | `digest` | `sha256` |
| Path key | `apkPath` (flat APK-relative) | `path` (bundle-relative, module-prefixed) + `apkPath` for native libs only |
| `type` key | only on the manifest entry (`ANDROID_MANIFEST_V2`); all other entries untyped | on every entry: `NATIVE_LIBRARY` or `DEX` |
| `AndroidManifest.xml` entry | yes | no |
| Scope | `lib/`, `assets/` (module descriptors), `classes*.dex` (since 2.26.49.6), manifest | `classes*.dex`, native libs of all modules |
| Closest to stock bundletool | no; the `fb_` prefix suggests a Meta superset (`inferred`) | yes |

Entry shapes:

| Schema | Entry | Keys |
|---|---|---|
| `fb_` | manifest | `apkPath`, `digest`, `type: "ANDROID_MANIFEST_V2"`, `manifestAndResources: {}` |
| `fb_` | lib / asset / dex | `apkPath`, `digest` |
| META-INF | `NATIVE_LIBRARY` | `type`, `path`, `apkPath`, `sha256` |
| META-INF | `DEX` | `type`, `path`, `sha256` (no `apkPath`) |

Digests are 64 hex chars (SHA-256) in both. For libraries present in both files the digests are equal (`found`: `libunwindstack_binary.so`, `libsuperpack.so`, others).

### 3.1 Module attribution in the META-INF `path` field

| Module prefix | Meaning | Tier |
|---|---|---|
| `base/` | base module (`base/dex/classesN.dex`, `base/lib/<abi>/...`) | `found` |
| `proxyservice/` | dynamic-feature/asset module holding `libgojni.so` (4 ABIs) | `found` |
| `npu_sr_qnn`, `npu_sr_qnn_v68`, `_v69`, `_v73`, `_v75`, `_v79`, `_v81` | Qualcomm QNN HTP asset modules, consumer only | `found` |

The `fb_` JWT lists the module descriptors `assets/app_modules/contents/proxyservice.json` and `proxyservice.config.{x86_64,x86,armeabi_v7a,arm64_v8a}.json` with digests (`found`, identical in consumer and Business at 2.27.2.2).

---

## 4. Contents per version

### 4.1 Entry counts

| Version | App | `fb_` entries | META-INF entries | Tier |
|---|---|---|---|---|
| 2.26.34.4 | consumer | 94 (1 manifest + 93 lib/assets) | 28 (16 `NATIVE_LIBRARY` + 12 `DEX`) | `found` |
| 2.26.33.74 | Business | 27 | 24 | `found` |
| 2.26.49.6 | consumer | 137 | 71 (55 + 16) | `found` |
| 2.26.49.5 | Business | 38 | 33 | `found` |
| 2.27.2.2 | consumer | 137 | 71 (55 `NATIVE_LIBRARY` + 16 `DEX`) | `found` |
| 2.27.2.2 | Business | 38 | 33 (16 + 17) | `found` |

Counts at 2.27.2.2 equal 2.26.49.6; the 2.26.34.4 to 2.26.49.6 growth came from new coverage, not from a schema change.

### 4.2 2.27.2.2 breakdown

| JWT | App | Composition | Tier |
|---|---|---|---|
| `fb_` | consumer | 1 `ANDROID_MANIFEST_V2` + 104 under `assets/` + 16 under `lib/` + 16 `classes*.dex` | `found` |
| `fb_` | Business | 1 manifest + 8 `assets/` + 12 `lib/` + 17 dex | `found` |
| META-INF | consumer | `base` 32, `proxyservice` 4, 7 QNN modules x 5 = 35 (total 71) | `found` |
| META-INF | Business | `base` 29, `proxyservice` 4 (total 33; 16 native = `libgojni`, `libs`, `libsuperpack`, `libunwindstack_binary` x 4 ABIs) | `found` |

QNN modules (7 x 5 files, consumer META-INF only, no `npu_sr_qnn` path in the Business JWTs): `libQnnHtp.so`, `libQnnSystem.so`, `libQnnHtpV<nn>Skel.so`, `libQnnHtpV<nn>Stub.so`, `libqnn_htp_<variant>_abi_placeholder.so` (`found`).

### 4.3 Library digests by version (SHA-256, truncated)

| Library | ABI | 2.26.34.4 | 2.26.49.6 | 2.27.2.2 |
|---|---|---|---|---|
| `libgojni.so` (`proxyservice`) | arm64-v8a | `aa8dc6d4...` | `75ddf6b2...` | `75ddf6b2...` (consumer = Business) |
| `libgojni.so` | x86_64 / x86 / armeabi-v7a | not recorded | not recorded | `ab043589...` / `8349b0d1...` / `4257d08f...` |
| `libsuperpack.so` | x86_64 | `481c4ce7...` | not recorded | `481c4ce7...` |
| `libsuperpack.so` | arm64-v8a | not recorded | not recorded | `fe24d809...` |
| `libunwindstack_binary.so` | x86_64 | `20a153c3...` | not recorded | `42a71d55...` |
| `libunwindstack_binary.so` | arm64-v8a | not recorded | not recorded | `4ee16d0c...` |
| `libs.so` (superpack container) | arm64-v8a | not listed | listed (consumer) | `3fc61f23...` (consumer) |
| `libs.so` | x86_64 | not listed | listed | `ddae7a6b...` (consumer), `578de9b3...` (Business) |
| `libs.so` | arm64-v8a, Business | not listed | not listed in Business | `a09991fb...` |
| `proxyservice.json` descriptor | n/a | not recorded | not recorded | `81cf1770...` |

All values `found`. The 2.26.34.4 `libgojni.so` arm64 digest differs from 2.26.49.6, so the proxy binary changed in between; it did not change from 2.26.49.6 to 2.27.2.2. `libsuperpack.so` x86_64 is unchanged since 2.26.34.4; `libunwindstack_binary.so` was rebuilt at some point after 2.26.34.4 (point of change `unknown`, 2.26.49.6 not compared for this lib).

The research archive's earlier note "Business does not ship `libs.so`" was true of the 2.26.49.6 comparison text but is **wrong at 2.27.2.2**: Business lists `base/lib/<abi>/libs.so` for all 4 ABIs in its META-INF JWT, with hashes different from the consumer's. Business does not list `libSecureComponent.so`. `libs.so` is absent from the Business `fb_` JWT (`found`). Whether Business 2.26.49.5 listed `libs.so` was not re-checked (`unknown`).

### 4.4 No `libproxyservice.so`

Neither JWT contains a `libproxyservice*` entry at any checked version (`found`). The only native object attributed to the `proxyservice` module is `libgojni.so`; the module appears in the `fb_` JWT only as descriptor JSON. See `WA_CENSORSHIP_CIRCUMVENTION.md` for the proxy bridge role; whether `libproxyservice.so` named there is an older or renamed artifact is `unknown`.

---

## 5. Local verification

### 5.1 Hash re-computation (2.27.2.2, `found`)

Method: decode JWT payload, re-hash the listed files out of `base.apk` and `split_config.arm64_v8a.apk`, compare.

| Check | Consumer | Business | Result |
|---|---|---|---|
| `fb_` entries vs `base.apk` | 120 of 121 match (104 assets + 16 dex) | 25 of 26 match (8 assets + 17 dex, as counted by the research archive) | all match except the manifest entry |
| DEX count | `classes.dex` + `classes2..16.dex` = 16 | 17 | equals the DEX entries in both JWTs |
| arm64-v8a split libs | `libsuperpack.so`, `libunwindstack_binary.so`, `libs.so` match the META-INF JWT | not re-run | `libgojni.so` is not in the local split, hash not re-checked |

`AndroidManifest.xml` does not match: the digest is for the `ANDROID_MANIFEST_V2` bundle form, which cannot be recomputed from the installed binary manifest. Whether it verifies against the bundle manifest is `unknown`.

### 5.2 Verification steps (own observation, not from the files)

| Step | Action |
|---|---|
| 1 | Split the JWT on `.`; base64url-decode header and payload (re-pad) |
| 2 | Base64-decode `x5c[0]`, run `openssl x509 -inform DER -noout -subject -issuer -dates -serial -fingerprint -sha256`, compare with section 2.3 |
| 3 | Verify the RS256 signature with the certificate public key (not performed in this project) |
| 4 | For each listed path, SHA-256 the file in the APK/split, compare with `digest` / `sha256` |
| 5 | Treat a trust decision as valid only if the fingerprint came from an independent source |

Use: integrity baseline that a local decompile tree equals what Meta's build signed; cheap diff between versions (compare digests, no decompile needed).

### 5.3 Relation to the APK v1 signature

`META-INF/MANIFEST.MF` of the 2.27.2.2 consumer APK lists both JWT files with their own SHA-256 entries (`found`: `META-INF/code_transparency_signed.jwt` and `assets/fb_code_transparency_signed.jwt`). So the JWT files themselves are covered by the normal APK signature, separately from the digests they contain.

---

## 6. What the app does with the JWTs

| Question | Answer | Tier |
|---|---|---|
| Does smali reference either file name (`code_transparency`, `fb_code_transparency`)? | No match in any `smali*` tree of consumer 2.27.2.2 (only `original/META-INF/MANIFEST.MF` and `BNDLTOOL.SF` contain the name) | `found` |
| Does the app parse or verify them at runtime? | no in-app consumer found; not excluded for native or reflective access | `inferred` (negative from absence) |
| Who consumes them? | An external verifier holding the JWT and an APK/split (section 2.4) | `inferred` |
| `BNDLTOOL.SF` presence | `original/META-INF/BNDLTOOL.SF` is the bundletool-produced signature file, consistent with the bundle build pipeline | `found` (file), `inferred` (meaning) |

---

## 7. Native artifact transparency: `libtransparency.so`

### 7.1 ELF facts

| Item | 2.26.49.6 | 2.27.2.2 | Tier |
|---|---|---|---|
| Size | 49,720 B | 50,424 B (+704) | `found` |
| sha256 | `c0246271...f6ae` | `716c1410...45f7` | `found` |
| build-id | `4466f12f1a8761cba32b8f8ad32ac13ae2702cea` | `32f4553400046a574e7a3cd255db1a79c864112a` | `found` |
| Export | 1: `Java_com_whatsapp_infra_transparency_TransparencyVerifier_nativeVerifyTransparentArtifact` | same, offset 0x4b88 (was 0x4afc) | `found` |
| NEEDED | `libsodium.so`, `liblog.so`, `libc++_shared.so`, `libc.so` | identical | `found` |
| Crypto import | `crypto_sign_open` only (libsodium) | identical | `found` |
| Imports | 76 (36.1: 75; +`__register_atfork`, `stderr` replaces `__sF`) | identical to 49.6 | `found` |
| 2.26.36.1 size | 59,960 B | n/a | `found` |

2.27.2.2 verdict (`found`): rebuild only. Same logic, data, keys, profiles, namespaces and max age. Differences are toolchain: new `.note.gnu.property` section, new build-id, offsets shifted by about 0x8c, a few outlined C++ helpers (4 tiny added functions, purpose `inferred`). The 13 `SignatureResponse` vtable slots listed as "removed" in the function diff are a Ghidra bulk-dump artifact, not removed code (code matches word-by-word at shifted addresses).

### 7.2 Java side

| Item | Value | Tier |
|---|---|---|
| Class | `com.whatsapp.infra.transparency.TransparencyVerifier`, loads `System.loadLibrary("transparency")` | `found` |
| Native signature | `nativeVerifyTransparentArtifact([B proof, [B expectedDigest, String policyName)I` | `found` |
| Wrapper | `A00(policyName, proof, expectedDigest)`; guards "Proof bytes are empty", "Expected digest is empty", "Policy name is empty"; `0` = OK, other `n` becomes "Transparency verification failed with native error code n" | `found` (2.26.49.6 smali) |
| Callers 2.26.49.6 | `X/1hO` (ODML model ledger check, policy `odml_prod`, SHA-256 of signed content passed as digest), `X/WrO`, `X/Xsh` (reflective `verify([B[BLjava/lang/String;)` reference), `FaReportingOrchestrator` (`fa_job_prod`) | `found` |
| Callers 2.27.2.2 | `smali/X/1gh`, `X/Rid`, `X/Qnl`, `FaReportingOrchestrator` (`fa_job_prod`); `TransparencyVerifier` in `smali_classes13` | `found` |
| Strings seen near the model check | `LEDGER_VERIFICATION_FAILED`, "Failed to build SignatureResponse for model " | `found` |

Obfuscated caller ids rotate per build; the 49.6 and 2.27.2.2 sets differ and neither is current for later builds.

### 7.3 Protobuf layout (package `facebook.bt`, protobuf-lite 3.20.3)

| Message | Field | Number | Type | Use |
|---|---|---|---|---|
| `Epoch` | `inner` | **1** | uint64 | epoch counter |
| `SignatureMessage` | `version` | **1** | uint32 | record version |
| | `namespace` | **2** | string | artifact namespace, checked against profile allow-list |
| | `timestamp` | **3** | uint64 | milliseconds |
| | `epoch` | **4** | `Epoch` | |
| | `digest` | **5** | bytes | SHA-256 of the artifact content (hash computed by the Java caller) |
| `SignatureResponse` | `message` | **1** | `SignatureMessage` | |
| | `signature` | **2** | bytes | detached Ed25519 signature, 64 B |
| | `key_id` | **3** | uint32 | optional; selects the verification key |
| | `serialized_message` | **4** | bytes | optional; the exact signed bytes |

`found`: field numbers read from the serializer tags (`0x08/0x12/0x18/0x22/0x2a` for `SignatureMessage`, `0x0a/0x12/0x18/0x22` for `SignatureResponse`), unchanged at 2.27.2.2. The same layout also appears as protobuf-c descriptors in `libohai.so` (see `WA_NATIVE_LIBS.md`).

### 7.4 Verification profiles (policy-name argument)

All five carry `max_age` 0x76a700 s = 7,776,000 s = 90 days (`found`, five stores in the export, unchanged at 2.27.2.2).

| Policy | Allowed namespaces | Key set | Use |
|---|---|---|---|
| `fa_job_prod` | `prod.whatsapp_federated_analytics_jobs` | prod (2 keys) | federated-analytics job artifacts, `FaReportingOrchestrator` |
| `fa_job_debug` | `test.` and `prod.whatsapp_federated_analytics_jobs` | debug union (4 keys) | debug hook |
| `odml_prod` | `prod.whatsapp_odml_scam_detection`, `prod.whatsapp_odml_scam_detection_groups` | prod (2 keys) | on-device ML model ledger |
| `odml_staging` | same 4 (`test.` + `prod.` x 2 names) | debug union | staging |
| `odml_debug` | same 4 | debug union | debug hook |

Namespaces `whatsapp_federated_analytics_jobs` and `whatsapp_odml_scam_detection_groups` first appear at 2.26.49.6; 2.26.36.1 had only `whatsapp_odml_scam_detection` (`found`). Purpose of the artifacts is `inferred` from names. The debug policy names are also listed as test hooks in `WA_DEV_BETA_FEATURES.md`; the prod policies are the ones the shipped callers use.

### 7.5 Embedded keys

| Set | Key ids | Where | Tier |
|---|---|---|---|
| debug-only | 177, 206 | `.rodata`, 2.26.49.6 offset 0x29cc, 2 entries | `found` |
| prod | 212, 187 | `.rodata`, 2.26.49.6 offset 0x2a14, 2 entries | `found` |

Entry format: u32 little-endian key id followed by a 32-byte Ed25519 public key. At 2.27.2.2 all four are byte-identical at file offsets 10848, 10884, 10920, 10956. Key values are in the research archive `functions.md` section 3 (public keys, not reproduced here). Each key id equals the last byte of its public key (`found` as a pattern); that this is by design is `inferred`. Which keys are active and who holds the private halves is `unknown`.

### 7.6 Algorithm (`found`, decompile of 2.26.49.6, unchanged at 2.27.2.2)

```
resp = parse SignatureResponse(proof)           -> fail: 1
policy = lookup profile(policyName)             -> unknown/null: 6
digest argument empty                           -> 3
msg = resp.serialized_message if present else serialize(resp.message)
if key_id absent: try every key of the profile
else:             key = profile.keys[key_id]    -> miss: "Invalid key id"
verify: crypto_sign_open(sig(64) || msg, pk)    -> fail: "Invalid signature"
if serialized_message present:
    reparse it, require equal to resp.message in order:
    version, namespace, timestamp, epoch, digest
    -> "<Field>s are different", logged to std::cout as "Failed match: ..."
any failure above                               -> 2
resp.message.digest != digest argument          -> 3
resp.message.namespace not in profile.ns        -> 4
ts = timestamp/1000; ts < now && now - ts > max_age -> 5
else                                            -> 0
```

| Code | Meaning | Tier |
|---|---|---|
| 0 | all checks passed | `found` |
| 1 | proof empty or `SignatureResponse` parse failed | `found` |
| 2 | signature or field-equality failure | `found` |
| 3 | digest empty or different from the expected digest | `found` |
| 4 | namespace not allowed by the profile | `found` |
| 5 | older than 90 days | `found` |
| 6 | policy null, unknown, or JNI string fetch failed | `found` |

Details: the detached signature is concatenated in front of the message to feed libsodium's attached `crypto_sign_open` (helper `FUN_00105e14`, a name assigned in the research archive, not an original symbol). A timestamp in the future is never reported as expired (age check guarded by `ts < now`). The library contains no Merkle, inclusion-proof, checkpoint, witness or cosignature logic: only Ed25519 + field equality + namespace + age (`found` as decompile; the negative is `inferred` from absence). Those checks, if any, live elsewhere (the research archive places them in `libohai.so`).

---

## 8. Key distinctions

| Do not confuse | Reason |
|---|---|
| Bundle code-transparency JWT vs `libtransparency.so` | different signer (RSA self-signed cert vs 4 embedded Ed25519 keys), different object (APK code files vs runtime artifacts), different verifier (external vs in-app). No shared code or data found. |
| `fb_code_transparency_signed.jwt` vs `code_transparency_signed.jwt` | different schema, digest key name and scope; overlap only on native-lib digests |
| JWT `digest` match vs signature validity | a digest match says the file equals the listed bytes; it proves nothing unless the signature and certificate fingerprint are checked (not done here) |
| Debug policy names vs production | `fa_job_debug`, `odml_debug`, `odml_staging` accept `test.*` namespaces and the 4-key union; shipped callers use `fa_job_prod` / `odml_prod` |
| Key transparency (account keys) vs code/binary transparency | `WA_NATIVE_LIBS.md` lists a key-transparency verifier in `libwhatsappmerged.so`; that is a separate subsystem from both mechanisms here |

---

## 9. Notes / limits

- Static analysis only. No traffic captured, no device run, no live server interaction; nothing here is `tested`.
- JWT facts come from decoding the APK-embedded files; the raw copies kept in the research archive are the 2.26.34.4 pair only. The 2.26.49.6 and 2.27.2.2 numbers are from the research archive's re-verification passes; the smali absence check, the JAR manifest entries and the signature length were re-checked directly on the consumer 2.27.2.2 apktool tree.
- The `libtransparency.so` decompile (algorithm, schema, keys) was done on 2.26.49.6; 2.27.2.2 was compared by diff and spot checks, verdict rebuild only.
- Obfuscated Java callers (`X/1hO`, `X/WrO`, `X/Xsh`, `X/1gh`, `X/Rid`, `X/Qnl`) are version-specific and will change.

Unknown / not verified:

| # | Item | Why |
|---|---|---|
| 1 | RS256 signature validity of either JWT | verification never performed |
| 2 | Whether the `fb_` format is a Meta extension or a Google variant used by other publishers | no other publisher's APK compared |
| 3 | Whether the `ANDROID_MANIFEST_V2` digest matches the bundle manifest | cannot be recomputed from the installed binary manifest |
| 4 | Whether Google Play or any other party consumes the JWTs | no in-app consumer found; external use not observable |
| 5 | Whether the signing certificate replaced an older one | no older snapshots compared |
| 6 | Version at which `libunwindstack_binary.so` changed after 2.26.34.4 | intermediate versions not compared |
| 7 | Whether Business 2.26.49.5 listed `libs.so` | not re-checked |
| 8 | `libgojni.so` hash match against a local split | not in the local arm64 split |
| 9 | Any data-flow link between the JWT scheme and `libtransparency.so` | absence of evidence only |
| 10 | How the server builds `SignatureResponse` and chooses `key_id` | not derivable from the client |
| 11 | Whether key id = last public-key byte is by design | `inferred` pattern only |
| 12 | Which of the four embedded Ed25519 keys are active, and who holds them | not derivable from the binary |
| 13 | Whether any Merkle/witness check exists outside `libtransparency.so` | not covered in this report |
| 14 | Real artifact types behind `odml_*` / `fa_job_*` namespaces | names only (`inferred`) |
| 15 | Runtime behavior of any of the above on a device | never run |
