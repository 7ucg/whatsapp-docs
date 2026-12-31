# WhatsApp APK Signing and Release Channel — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** APK signature schemes (v1, v2, v3, v3.1, v4), signer count and v3 certificate lineage with public fingerprints, Google Play source stamp, consumer vs Business parity, split APKs, per-build history, the other signatures in the package (code-transparency JWTs, signature-level permissions, client self-check), release-channel constants of the beta build, compiled and server-driven build expiry mechanics, beta/testing opt-in paths

---

## 1. Overview

Two different things are covered, both about "where does this build come from and how long does it live":

| Topic | What it is | Section |
|---|---|---|
| APK signature | Android package signature (v1 JAR + v2 + v3 + v3.1 + Google Play source stamp). Proves the files are the unmodified Play-distributed artifacts of the WhatsApp signing identity | 2-6 |
| Other signatures in the APK | Code-transparency JWTs (different key), `signature`-level permissions, the client's own cert self-check | 7 |
| Release channel | Compile-time "Beta" flavour constants of the 2.27.2.2 build, telemetry labels | 8 |
| Build expiry | Compiled expiry date plus server-forced override (Roadblocks) | 9 |
| Beta delivery paths | Meta Oxygen opt-in, Google Play testing opt-out link | 10 |

Targets: consumer `com.whatsapp` and Business `com.whatsapp.w4b`, both `versionName 2.27.2.2`, `versionCode 270200200`, `minSdkVersion 23`, `targetSdkVersion 37`, `android:debuggable="false"` (`found`, `apktool.yml` + manifest of both trees).

Headline facts (`found`, re-run with `apksigner` build-tools 36.0.0 on the extracted `base.apk` and all split APKs of both apps for this report):

| Fact | Value |
|---|---|
| Schemes verified | v1, v2, v3, v3.1 = true; v4 = false (no detached `.idsig`, expected) |
| Source stamp | verified, signed by `CN=Android, OU=Android, O=Google Inc.` |
| `apksigner` signer count | 1 (a v3 proof-of-rotation lineage with two certificates) |
| Current signer (SDK 33+) | `CN=WhatsApp LLC`, RSA 4096, SHA-256 `fb920d38…a6c2` |
| Legacy signer (SDK 24-32 and v1) | `CN=Brian Acton, O=WhatsApp Inc.`, DSA 1024, SHA-256 `3987d043…5d44` |
| Consumer vs Business | Identical signer lineage and identical source-stamp certificate |
| Compiled expiry | 2027-02-01 06:05:08 UTC (consumer), 47 days after the compiled build time |
| Channel label | `Version 2.27.2.2 (Beta)`, `app_build=beta`, `app_distribution=store` |

Related reports: [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) (§5 client-side signature self-check, install source), [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md) (§2.3 re-resolved ids), [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) (§6 beta program and expiry, same expiry facts in feature-catalogue form), [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (signature-guarded `MigrationContentProvider`).

---

## 2. Signature scheme verification

### 2.1 Result per scheme (2.27.2.2, consumer and Business, base and all splits)

| Scheme | Verified | Notes | Tier |
|---|---|---|---|
| v1 (JAR signing) | true | Block files `META-INF/BNDLTOOL.SF` and `BNDLTOOL.DSA` (file names suggest bundletool as signing tool; `inferred`). `.SF` carries `Created-By: 1.0 (Android)` and `X-Android-APK-Signed: 2, 3` | found |
| v2 | true | | found |
| v3 | true | Carries the rotation lineage (§3) | found |
| v3.1 | true | Verified by `apksigner`; the rotation targets SDK 33+ (§3.2) | found |
| v4 | false | No `.idsig` next to the extracted files. Not evaluated | found |
| SourceStamp | true | §4 | found |
| Number of signers | 1 | Lineage counts as one signer | found |

`X-Android-APK-Signed: 2, 3` in the v1 `.SF` is the JAR-side stripping-protection attribute: a verifier that sees v1 only can detect that v2 and v3 blocks were removed (general Android behaviour, `inferred` as the purpose; the header text itself is `found`).

### 2.2 Which scheme applies per Android version

| Device SDK | Effective signature | Tier |
|---|---|---|
| 23 | v1 only (v2 starts at SDK 24; manifest `minSdkVersion` is 23, so an SDK 23 install relies on the JAR signature, which is the legacy DSA certificate) | inferred |
| 24-32 | v3 signer `minSdkVersion=24..32`, legacy certificate (§3.3) | found |
| 33+ | v3 signer `minSdkVersion=33..2147483647`, current certificate (§3.2) | found |

### 2.3 Split APKs

Each bundle ships `base.apk` plus config/language splits. All were verified in 2.27.2.2 (this closes the earlier "splits not checked" gap).

| Split | Consumer | Business |
|---|---|---|
| `base.apk` | v1-v3.1 true, stamp true | same |
| `split_config.arm64_v8a.apk` | v1-v3.1 true, stamp true | same |
| `split_config.xxhdpi.apk` | v1-v3.1 true, stamp true | same |
| `split_i18n_de.apk` | v1-v3.1 true, stamp true | not present in the local Business bundle |

Every split carries the same two-certificate lineage and the same source-stamp certificate as its base. Source-stamp timestamps of one bundle are within 1 s of each other (consumer base `1797629435`, splits `1797629434`; Business base `1797630364`, splits `1797630362`/`1797630363`), so stamping happens per bundle build (`found`).

---

## 3. Signing certificate lineage

### 3.1 Lineage shape

| Property | Value | Tier |
|---|---|---|
| Container | v3 signing block, proof-of-rotation chain of 2 certificates | found |
| Old → new | `CN=Brian Acton` (DSA 1024) → `CN=WhatsApp LLC` (RSA 4096) | found |
| Gate | The new certificate applies from SDK 33; SDK 24-32 keep the old one | found |
| v1 block | Signed by the legacy certificate only (`BNDLTOOL.DSA`, `SHA1withDSA`) | found |
| Rotation date | Not in the package; the v3 lineage does not carry one that `apksigner` prints | unknown |

### 3.2 Current certificate (SDK 33+)

| Field | Value |
|---|---|
| DN | `CN=WhatsApp LLC, O=WhatsApp LLC, L=Menlo Park, ST=California, C=US` |
| Key | RSA 4096 |
| SHA-256 | `fb920d381bee1b2093f27dc8f13d994da629dc91887d0529b35c9a2dc4f4a6c2` |
| SHA-1 | `8b0debf9516af037c9be2f539584b97fe9781764` |
| MD5 | `0d200010f949baaa30c3764458066452` |
| Public-key SHA-256 | `da20616489af7f02458b5e488c3fcf7f51f7cce20360a7b7da978d23666bf660` |
| Public-key SHA-1 | `3bb0b191c6eddc01c5de12d53c7d6dd2984900c1` |

### 3.3 Legacy certificate (SDK 24-32, and the v1 block)

| Field | Value |
|---|---|
| DN | `CN=Brian Acton, OU=Engineering, O=WhatsApp Inc., L=Santa Clara, ST=California, C=US` |
| Key | DSA 1024 (`keytool` marks the algorithm as disabled; Android still accepts it for v1/v3 here) |
| Validity (keytool, local view) | 2010-06-26 to 2044-02-16; serial `4c2536a4` |
| SHA-256 | `3987d043d10aefaf5a8710b3671418fe57e0e19b653c9df82558feb5ffce5d44` |
| SHA-1 | `38a0f7d505fe18fec64fbf343ecaaaf310dbd799` |
| MD5 | `556c6019249bbc0cab70495178d3a9d1` |
| Public-key SHA-256 | `f1de30ca96948e887cf743c792498851ad019a294169d93202b4ce772656540f` |
| Public-key SHA-1 | `41688e3470d2c4d31648d4f48d2e629cabc0d97d` |

The legacy SHA-1/SHA-256 pair is the long-published WhatsApp signing fingerprint. These are public certificate digests, not secrets. Reading: a long-lived key rotated to a `WhatsApp LLC` identity for modern Android (`inferred`; the package states only the chain, not the reason).

### 3.4 Fingerprint cross-reference for checks

| Use | Compare against |
|---|---|
| `adb`/`apksigner` fingerprint of an installed or extracted build on SDK 33+ | `fb920d38…a6c2` (SHA-256) |
| Same on SDK 24-32 or a v1-only read (`keytool -printcert -jarfile`) | `3987d043…5d44` (SHA-256) |
| Historic published fingerprint lists | `38:A0:F7:D5:…:DB:D7:99` (SHA-1) |
| Genuine-build test | Both lineage certificates plus a verified source stamp (§4) |

---

## 4. Google Play source stamp

| Field | Value | Tier |
|---|---|---|
| Verified | `SourceStamp: true` (consumer, Business, all splits) | found |
| Signer DN | `CN=Android, OU=Android, O=Google Inc., L=Mountain View, ST=California, C=US` | found |
| Key | RSA 4096 | found |
| Certificate SHA-256 | `3257d599a49d2c961a471ca9843f59d341a405884583fc087df4237b733bbd6d` | found |
| Certificate SHA-1 | `b1af3a0bf998aeede1a8716a539e5a59da1d86d6` | found |
| Certificate MD5 | `577b8a9fbc7e308321aec6411169d2fb` | found |
| Public-key SHA-256 | `4c53c1d28f2ecceadcb1351603f0b702615b3454b6e30070de759359f241b802` | found |
| Public-key SHA-1 | `188b067a9ee881bde55dabe0f8f7ecb320b1a091` | found |
| Tool note | `SourceStamp: No digests are available in the source stamp for signature scheme: 31` (informational; stamp still verifies) | found |

### 4.1 What the stamp proves

| Claim | Basis | Tier |
|---|---|---|
| A source stamp is injected by Google Play at distribution and signed with Google's key | general Android/Play behaviour | inferred |
| These files went through Play rather than being re-signed by a third party | verified stamp + the WhatsApp lineage together | inferred (strong), each part found |
| The analysed APKs are original, not repacks | same | inferred; contrast the WAEnhancer-modded app data noted in the research archive (not WhatsApp's own prefs) |

### 4.2 Stamp timestamps (Unix seconds, apksigner "Source Stamp Timestamp")

| Build | Timestamp | UTC | Tier |
|---|---|---|---|
| Consumer `base.apk` | `1797629435` | 2026-12-18 21:30:35 | found (value), inferred (meaning = time Play stamped the artifact) |
| Business `base.apk` | `1797630364` | 2026-12-18 21:46:04 | same |

The stamps are about 2d 15h after the compiled build time used by the expiry clock check (2026-12-16 06:05:08 UTC, §9.1): arithmetic only, the relation is not proven.

---

## 5. Consumer vs Business

| Item | Consumer `com.whatsapp` | Business `com.whatsapp.w4b` | Tier |
|---|---|---|---|
| versionName / versionCode | 2.27.2.2 / 270200200 | 2.27.2.2 / 270200200 | found |
| Signer lineage | `fb920d38…a6c2` / `3987d043…5d44` | identical | found |
| Source-stamp certificate | `3257d599…bd6d` | identical | found |
| Source-stamp timestamp | `1797629435` | `1797630364` (+929 s) | found |
| v1 block | `BNDLTOOL.SF/.DSA` | same | found |
| Count of `protectionLevel="signature"` permissions in manifest | 7 | 6 | found |
| Code-transparency JWT signer cert (§7.1) | `00:47:44:…:79:76` | identical per research archive (not re-extracted here) | found (consumer), found in research archive (Business, older build) |
| Compiled expiry | 2027-02-01 06:05:08 UTC | 2027-02-01 06:06:54 UTC | found |

Both apps are signed by the same identity, so the signature-level permissions of one app are grantable to the other (general Android rule; the only in-package consumer found is the `MigrationContentProvider` hand-over described in [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md), purpose `inferred`).

---

## 6. Per-build history

| Build | App | Schemes | Signers | Lineage / stamp change | Source | Tier |
|---|---|---|---|---|---|---|
| 2.26.48.10 | consumer | v1, v2, v3, v3.1 true; v4 false | 1 | baseline: same three fingerprints as below | research archive `Etc/apk-signing-certificate.md` | found (research archive) |
| 2.26.49.6 | consumer | same | 1 | none vs 2.26.48.10 | research archive | found (research archive) |
| 2.26.49.5 | Business | same | 1 | none; first Business verification, identical to consumer | research archive | found (research archive) |
| 2.27.2.2 | consumer + Business | same | 1 | none | research archive and re-run in this report | found |

Conclusion across the four verified builds: no certificate or lineage change; the three SHA-256 digests (current, legacy, source stamp) are byte-identical in every build and in both apps. Builds older than 2.26.48.10 and older Business builds than 2.26.49.5 were not checked (`unknown`).

Reproduce:

```bash
apksigner verify --verbose --print-certs --print-certs-pem base.apk
unzip -p base.apk META-INF/BNDLTOOL.DSA | keytool -printcert    # legacy v1 certificate
```

---

## 7. Other signatures in the package (do not confuse)

### 7.1 Code-transparency JWTs

| Item | Value | Tier |
|---|---|---|
| Files | `META-INF/code_transparency_signed.jwt` (21,658 B in 2.27.2.2), `assets/fb_code_transparency_signed.jwt` (28,286 B) | found |
| JWT | `alg RS256`, `x5c` with 1 certificate | found |
| Certificate DN | `C=US, ST=California, L=Menlo Park, O=Meta Platforms Inc., OU=Meta Mobile, CN=Meta Platforms Inc.`, self-signed | found |
| Validity | 2026-08-18 19:47:11 GMT to 2028-08-17 19:47:11 GMT | found |
| SHA-256 fingerprint | `00:47:44:57:14:90:C7:08:69:EC:18:05:1A:E7:15:D0:C5:81:B8:E1:62:DC:16:58:B4:89:01:6C:A1:25:79:76` | found |
| Relation to the APK signature | Different key. Meta Platforms code-signing identity over a code-file hash list, not the Play distribution identity | found (key), inferred (role from bundletool code-transparency convention) |
| Signature validity of the JWT | not verified (no trust anchor) | unknown |
| `apksigner` warning | `META-INF/code_transparency_signed.jwt`, `META-INF/androidx.compose.ui_ui.version` and `META-INF/services/kotlinx.coroutines.CoroutineExceptionHandler` are not covered by the JAR signature (tool warning about unsigned META-INF entries, not a verification failure) | found (research archive, 2.27.2.2) |

The research archive keeps the full decode in `Etc/code-transparency.md` (schemas, file lists). No docs-repo report covers it beyond a one-line mention in [WA_NATIVE_LIBS.md](WA_NATIVE_LIBS.md) (`libtransparency`, a different component).

### 7.2 Client-side use of the signing cert

| Mechanism | Detail | Report |
|---|---|---|
| Signature self-check | Gate (`X/1dT.A00` in 2.27.2.2) accepts only version codes `270200200..270200208`, hashes the installed signature with SHA-1; verifier (`X/MKi.A00` + `X/JQL.A00`, role by call shape) compares package name and an XOR-masked SHA-256 with embedded values. Result goes to WAM common attribute 6251 (telemetry only, no enforcement found) | [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) §5, [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md) §2.3 |
| Install source | `getInstallSourceInfo` / `getInstallerPackageName` compared with `com.android.vending`, WAM attribute 10255 | WA_CLIENT_INTEGRITY.md §5.4 |
| Embedded expected cert values | not re-compared against the §3 fingerprints in this report | unknown |
| Dev-signature AB props | `ENABLE_INTEGRITY_ALL_DEV_SIGNATURES_IN_DIP` 13455 (0x348f), `..._IN_REGISTRATION` 13456 (0x3490), `ANDROID_DCC_CERT_CHECK_ON_DEBUG_ENABLED` 23916 (0x5d6c): no call site found in 2.27.2.2 (names from the 2.26.35.8 catalog, `inferred` for this build; absence of a literal-code reader is not proof of absence) | WA_DEV_BETA_FEATURES.md |

### 7.3 Signature-level manifest permissions (2.27.2.2)

| Item | Detail | Tier |
|---|---|---|
| Consumer permissions with `protectionLevel="signature"` | 7, including `com.whatsapp.permission.BROADCAST`, `MAPS_RECEIVE`, `IDENTITY_VERIFICATION`, `REGISTRATION`, `MIGRATION_CONTENT_PROVIDER`, `com.whatsapp.sticker.READ`, `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | found |
| `sharedUserId` | none declared in the consumer manifest | found |
| Meaning | An app signed with the same lineage can hold these permissions; a re-signed repack cannot (Android platform rule) | inferred |

---

## 8. Release channel constants

The shipped 2.27.2.2 APKs are compiled as the **beta flavour** with no runtime switch (`found`). WhatsApp's own `BuildConfig` is folded by R8; the markers below are literals and constants spread across classes.

| Marker | Value | Where | Tier |
|---|---|---|---|
| About screen | literal `"2.27.2.2"` into `Version %s (Beta)` (Business has the same text) | `com.whatsapp.settings.ui.help.About` | found |
| Telemetry attribute `app_build` | `"beta"` | `X/0XD` (Business `X/0X3`) and about 20 other emitters | found |
| Telemetry attribute `app_distribution` | `"store"` | same emitters | found |
| Telemetry attribute `app_is_beta_release` | `true` (string occurs 21x consumer, 23x Business) | same | found |
| Experimentation user-info map | `app_build=beta`, `release_channel=beta`, `app_version=2.27.2.2` | see [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.1 | found |
| Bug-bash `min_versions` match | platform `android`, build type `beta`, version literal `2.27.2.2` | `DeepLinkActivity.A0W` | found |
| Reject path | sends `release_channel "BETA"` | deep-link reject | found |
| Build-type neighbours | dialog strings name `beta`, `alpha`, `debug` as distinct internal build types; this APK is the `beta` one | `DeepLinkActivity` strings | found |
| Companion capability list | unconditional `is_primary_beta_build`, `external_web_beta_opt_in` | `X/Pef.A0f` | found |
| DB schema markers | rows `wa_db_schema_version` / `schema_version` hold `ConsumerBeta-<md5>` (three values in `X/0kr`, `X/29E`, `X/1uS`); meaning (per-channel upgrade/downgrade guard) | | found (strings), inferred (meaning) |
| Beta-only extras | `DLL.loadAll betaBuild:%s flags:0x%08x` (`DexLibLoader`), `DownloadableUtils/reportCriticalEventIfBeta` (`X/O3i`), `SoftError ... mOnlyIfEmployeeOrBetaBuild` (`X/1sZ`, only seen in `toString`) | | found (strings), unknown (effect) |
| Support mail | subject `Question about WhatsApp (Beta) for Android` (Business `...WhatsApp Business (Beta)...`) to `android@support.whatsapp.com` | `X/IF0` | found |
| Server universes | MobileConfig universe names `*_android_beta_universe` in the ~390-entry table `X/ZBp` (server-side A/B groups aimed at the beta population, `inferred` from names) | | found (names), inferred (meaning) |

### 8.1 Build-type constants that are all `false`

| Item | Value | Tier |
|---|---|---|
| `android:debuggable` (both manifests) | `false` | found |
| `EndToEnd` flags `isDebugBuild`, `isPerfTestBuild`, `isE2EBuild`, `isInternalBuild`, `isSapienzBuild`, `isLionheadBuild` | all folded to `false` (`com/facebook/endtoend/EndToEnd.smali`) | found |
| Telemetry `is_debug_build` | constant `false` | found |
| Third-party library `BuildConfig` | `crossdevicesdk` `DEBUG=false`, `BUILD_TYPE="release"` | found |

### 8.2 Change vs the 2.25.20.83 baseline

| Item | 2.25.20.83 | 2.27.2.2 | Tier |
|---|---|---|---|
| `app_build` | `release` | `beta` | found (per [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.4) |
| Expiry base | base + (90 + k) days, jitter from a phone-number-derived value | single constant 47 days after compiled build time | found |

---

## 9. Build expiry mechanics (Roadblocks)

### 9.1 Compiled constants (2.27.2.2)

| Value | Consumer (`X/0A7`) | Business (`X/09v`) | Tier |
|---|---|---|---|
| Expiry (`const-wide`) | `0x1a36f7f4220` ms = 2027-02-01 06:05:08 UTC | `0x1a36f80e030` ms = 2027-02-01 06:06:54 UTC | found (re-verified in smali) |
| Compiled build time (clock check) | `0x1a27d745e20` ms = 2026-12-16 06:05:08 UTC | `0x1a27d75fc30` ms = 2026-12-16 06:06:54 UTC | found |
| Life | 47 days (2026-12-16 to 2027-02-01) | 47 days | found (arithmetic) |
| Remaining on 2026-12-31 | 32 days | 32 days | found (arithmetic) |
| "Far past expiry" window | `0x757b12c00` ms = 365 days | same | found |

The consumer's expiry method also reads a phone-number-derived value and logs `Roadblocks/regularExpirationDate: phone number format not valid` when it cannot be parsed, but the date it returns is the compiled constant in both branches (`found`, smali read; the derived value is not used in the returned date). The 2.25.20.83 per-account jitter is therefore not present in the date logic of 2.27.2.2 (`found`).

### 9.2 Effective expiry resolution (`X/0A7.A00()`)

| Priority | Source | Tier |
|---|---|---|
| 1 | pref `software_forced_expiration` (long ms) if > 0 | found |
| 2 | pref `client_expiration_time` (long ms) if > 0 | found |
| 3 | compiled constant (§9.1) | found |

| Method | Behaviour | Tier |
|---|---|---|
| `A01()` | `now.after(A00())`, cached in a field | found |
| `A02()` clock-wrong | true if a stored `clockWrongDate` exists, or `now` is before the compiled build time (log `roadblocks/isclockwrong build time in future`), or `now` is more than 365 days after the expiry (log `roadblocks/isclockwrong expiration date in the past`) | found |

### 9.3 Server-driven expiry

| Path | Effect | Tier |
|---|---|---|
| Login failure carrying `expiration_time` (`X/0dw`, logs `MessageHandler/onSoftwareHasExpired/send` and `.../recv/software-expired`) | writes pref `software_forced_expiration` (fallback now), then `X/1Q3.A02` lets the roadblock screen take over | found |
| Failure reason code `405` with attribute `t` (seconds) | per [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.4; not re-isolated in the research archive pass that wrote this report (that pass: code `unknown`) | found (docs report), unknown (research archive-angle) |
| `ib` child `client_expiration` with `t` | writes `client_expiration_time` via `X/0cX.A02(long)` (logs `wa-shared-prefs/set-client-expiration-time/`, `.../clear-client-expiration-time`) | found (docs report) |
| App update (`X/5BC`, `Roadblocks/onAppUpdated`) | clears both prefs | found |
| Reason string | `WA_VERSION_EXPIRED`: "This version of WhatsApp is no longer supported. Please download the latest version" (`X/Q0z`) | found |
| Telemetry | WAM `client_expiry_*` fields; event built in the expired dialog | found |

### 9.4 UI and cadence

| Element | Detail | Tier |
|---|---|---|
| Warning cadence | `X/0cX.A01()` returns days left; suppressed for 24 h via pref `software_expiration_last_warned` (logs `software/expiration/suppress/24h`, `software/expiration/days`) | found |
| Expired dialog | `X/IWu`, layout `0x7f0e1686` (ids `software_too_old*`): title "Update WhatsApp", "This version of %1$s became out of date on <date>…", "Download" opens Google Play | found |
| Wrong-clock variant | "Your device's date is <date>. If this is incorrect, please correct your device's date settings then restart" (link `date-settings`) | found |
| Beta opt-out button | `beta_optout_text` / `beta_optout_button` ("Leave Testing Program"), `visibility=gone` in XML but set VISIBLE unconditionally in `X/IWu`; click (`X/JYH` case `0x20`) opens `X/07p.A05` = `https://play.google.com/apps/testing/<package>` (Business `X/07c`) | found |

Dialog ordering on the home screen (clock wrong, then expired, then last-3-days warning) is documented in [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.4 and not repeated here.

---

## 10. Beta delivery and opt-in paths

| Path | Mechanism | Evidence | Tier |
|---|---|---|---|
| Meta Oxygen "Early access to features" | Settings row gated by AB `0x5617` (22039, name `ANDROID_EARLY_ACCESS_SETTINGS_ENABLED` from the 2.26.35.8 catalog) and not-companion. Pando/GraphQL `OxygenChannelOptInMutation` / `OxygenChannelOptOutMutation` on surface `whatsapp-android-www`, variables `device_id`, `group_identifier`, `package_name`; consumer log string carries `packageName=com.whatsapp`, `groupIdentifier=wa_public_beta`. Eligibility needs a Meta AppManager device id (content provider `content://com.facebook.appmanager.attribution`, pref `preloads_app_manager_id`); without it the screen shows "unavailable" | `SettingsEarlyAccessActivity`, `X/Hwv`, `X/K3f`, `X/K3L` | found |
| Who can enrol | Only devices that carry Meta's AppManager/Oxygen preload (`inferred`: a plain Play phone has no id) | | inferred |
| Business Oxygen values | `group_identifier` / `package_name` not found in clear in the Business smali | | unknown |
| Google Play testing | Link `https://play.google.com/apps/testing/<package>` opened from the expired dialog; no in-app "join" UI | `X/07p.A05` | found (link), inferred (a Play beta track exists; the same link also exists in 2.25.20.83 shared code) |
| Play installer check | `getInstallerPackageName(self) == "com.android.vending"` selects the on-demand module installer behaviour (`X/1eV`, `X/0sH`) | | found; sideload behaviour inferred |
| Web beta sync | app-state action `external_web_beta` (`ExternalWebBetaAction{isOptIn=1}`) from a linked web client; phone only mirrors it | | found |

Details of each program (Oxygen mutation ids, dogfooder row, bug bash) are in [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6 and the research archive note `Etc/dev-beta-features-2.27.2.2/research/beta-programs-optin.md`.

Chain tying signature and channel together (`inferred` as a whole, each node `found`):

```
 [Meta build pipeline] beta flavour, compiled expiry = build + 47 d
        │
        ▼
 [Google Play / Oxygen] distribution; Play adds source stamp (§4)
        │
        ▼
 [Device] v3 lineage checked by the OS (SDK 33+: WhatsApp LLC cert)
        │
        ▼
 [App start] Roadblocks: forced pref > client pref > compiled date (§9)
        │      client self-check: cert hash -> WAM 6251 (telemetry)
        ▼
 [Expired] dialog -> Google Play / "Leave Testing Program" link
```

---

## 11. Gotchas and key distinctions

| Confusion | Reality |
|---|---|
| "The APK has 2 signers" | One signer to `apksigner`; the two certificates are one rotation lineage |
| "The Brian Acton cert is the current cert" | Only for SDK 24-32 and the v1 block; SDK 33+ uses `WhatsApp LLC` |
| "Source stamp = WhatsApp's signature" | It is Google's stamp over the Play-distributed artifact |
| "Code-transparency cert = APK signing cert" | Different key (`00:47:44…`, Meta Platforms Inc.), different purpose |
| "6251 = 1 enforces anything" | Telemetry attribute only; no enforcement found |
| "Expiry is per-account (phone-number jitter)" | Not in 2.27.2.2; one compiled date, plus server override prefs |
| "`build-channel-gates` says no build-baked date" | That earlier research archive pass only found the prefs; the compiled constant in `X/0A7` was found by the later beta-programs pass and re-verified here |
| `X/*` ids in this report | Version-tagged to 2.27.2.2; they rotate per build |

---

## 12. Notes / limits

Static analysis only. Nothing was tested on a device or server; no traffic was intercepted. Signature facts come from `apksigner`, `keytool` and `openssl` read-outs of the shipped files; code facts come from smali of the 2.27.2.2 apktool trees.

| Item | State |
|---|---|
| Chain-to-root validation of the source-stamp certificate | not done (no pinned trust anchor); `apksigner`'s `SourceStamp: true` taken at face value (`unknown` beyond that) |
| v4 scheme | not evaluated (no `.idsig`) (`unknown`) |
| Rotation date and rotation reason of the lineage | not in the package (`unknown`) |
| Builds before 2.26.48.10, Business before 2.26.49.5 | not checked (`unknown`) |
| Embedded expected-cert values of the client self-check vs §3 fingerprints | not re-compared (`unknown`) |
| Business code-transparency certificate | identical per research archive (older build); not re-extracted for 2.27.2.2 (`unknown` for this build) |
| Signature validity of the code-transparency JWTs | not verified (`unknown`) |
| Which failure code carries `expiration_time` / `client_expiration` | recorded in the docs beta report (405 + `t`); the research archive beta-programs pass left it `unknown`; not re-traced here |
| Effect of the other `X/0A7` callers (registration, `PopupNotification`, `ProfilePhotoReminder`, `InstrumentationAuthActivity`, `WaAccountsCenterServiceBinder`, `FamilyAppsCredentialsProvider`) when expired | not traced (`unknown`) |
| Compiled AB defaults for 0x5617 and the dev-signature props in 2.27.2.2 | only the 2.26.35.8 catalog defaults (false) are known; live value is server-assigned per account (`unknown`) |
| Whether a Play beta track exists | only an opt-out link was found (`inferred`) |
| Business Oxygen `group_identifier` / `package_name` | `unknown` |
| Source-stamp timestamp meaning | `inferred` (time Play stamped the artifact) |
| Not re-verified in this report | Oxygen/App Manager internals, bug-bash, telemetry attribute counts, `X/ZBp` universe names, 2.25.20.83 baseline comparison (taken from the research archive and the docs beta report) |
| Re-verified in this report | `apksigner` on consumer and Business `base.apk` and all local splits; v1 certificate via `keytool`; code-transparency certificate via `openssl`; expiry constants and priority order in `X/0A7` / `X/09v` smali; manifest permission counts; `apktool.yml` SDK levels |
| Local Business bundle | contains `base`, `split_config.arm64_v8a`, `split_config.xxhdpi` only (no `split_i18n_de`) |
