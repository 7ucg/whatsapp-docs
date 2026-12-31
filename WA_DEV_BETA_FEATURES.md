# WhatsApp Beta, Debug and Developer Features — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** Beta, debug, developer, internal (employee/dogfood), test/mock, diagnostic and not-yet-launched features in consumer `com.whatsapp` and Business `com.whatsapp.w4b` 2.27.2.2: activation mechanisms (AB props, prefs, intents, system properties, build gates), verified feature catalogue, features that exist but are off, consumer vs Business differences, beta channel and build expiry, gotchas, limits

---

## 1. Overview

Static sweep of two builds (consumer `AppShell`, Business `SmbAppShell`, both 2.27.2.2, apktool trees). Question: which beta/debug/developer/internal/test/diagnostic/dark features exist in the code, what gates each, and what is the compiled default. Source: research archive `Etc/dev-beta-features-2.27.2.2/` (13 angle sweeps, 349 feature keys, 240 deep-verified in 40 groups; where sweep and deep file disagree the deep file wins). Nothing was run on a device or server: no row is `tested`.

### 1.1 Short answers

| Question | Answer | Tier |
|---|---|---|
| Debuggable build? | No. `android:debuggable="false"` in both manifests, no `android:testOnly` | found |
| Secret dialer codes? | None. Zero `android_secret_code` / `SECRET_CODE` intent filters in either manifest | found |
| Build-type flags | Meta harness class `com.facebook.endtoend.EndToEnd` logs `isDebugBuild`, `isPerfTestBuild`, `isE2EBuild`, `isInternalBuild`, `isSapienzBuild`, `isLionheadBuild` all false ("Not debug build" at startup) | found |
| What switches live developer/internal surfaces? | Server-delivered AB props: numeric code through one resolver, compiled default almost always `false`. Nothing client-side flips them in a normal install | found (mechanism), unknown (per-account server value) |
| Meta-internal debug hub | Stripped. `DebugToolsActivity`, Wamo debug screens, WAMO dogfooding hub, `com.whatsapp.debug.*` exist only as menu handlers or launch sites; the classes are in no dex of either APK | found |
| Inert hooks | Prefs, intent extras, marker files and system properties that release code reads but nothing in the app writes. Flippable only with access to app-private storage or the device shell | found (readers, no writer), unknown (dynamic/JNI writers) |
| Beta channel? | Yes. Constants `release_channel=beta`, `app_build=beta`; About shows "Version 2.27.2.2 (Beta)"; compiled expiry 2027-02-01 06:05:08 UTC (Business 06:06:54), 47 days after build time | found; Play beta track inferred |
| User-facing opt-ins | Settings > "Early access to features" (Oxygen group `wa_public_beta`, AB 22039, functional in consumer only) and an internal "Join Beta" / "Become a dogfooder" row (AB 22822). Both hidden by default | found |

### 1.2 Feature classes

| Kind | Meaning |
|---|---|
| debug UI | Screen, overlay, menu item or gesture for developers |
| internal row | Employee/dogfood row inside a normal screen |
| beta program | Opt-in, QA session or channel marker |
| dev tool | Local override or tooling |
| endpoint override | Selects staging/tier/host |
| test hook | Pref, extra, file or property read by test code |
| build gate | Compile-time or manifest fact |
| diagnostic | Logging, bug reporting, crash/ANR |
| dark feature | Shipped product code, default off |
| mechanism | Infrastructure other rows depend on (not a feature itself) |

### 1.3 Evidence rules for this report

- Tiers per `IMPORTANT.md`: `found` = read in cited smali/res/manifest/native strings; `inferred` = reasoned from found facts; `unknown` = not determined. "found (code), inferred (audience)" = code path read, who it is for is reasoned.
- "Default" = compiled default (consumer table `X/07U`, Business `X/07H`; value-identical except code 45720). The live server value per account is `unknown` for every AB prop.
- AB prop names come from the 2.26.35.8 legacy catalog joined by numeric code; only 43.7% of codes have a name, names are `inferred` for 2.27.2.2, codes are `found`.
- "Absent" in smali = no `rg` hit; dynamic or JNI access is not excluded, so absence is `unknown`, not false.
- Business native libs are packed in the superpack `libs.so` and were not unpacked: every Business native-side statement is `unknown`.
- Obfuscated ids (`X/07T`, ...) are 2.27.2.2 pointers resolved in this build and rotate per build. Stable handles: strings, pref keys, manifest names, AB codes.
- This report describes how code is gated. It is not a method to bypass bans, authentication, attestation or server-side protections.

---

## 2. Activation mechanisms

### 2.1 AB props and MobileConfig (the main switch)

| Part | Detail (2.27.2.2) | Tier |
|---|---|---|
| Resolver | Consumer `X/07T` (abstract) with subclass `X/07U` holding five compiled default maps; Business `X/07G` with `X/07H`. Typed reads: `A1J(code)` bool, `A0n` int, `A0v` string, `A13` JSON, `A0l` float | found |
| Local store | SharedPreferences file `ab-props`, one key per decimal code. Stored value wins, else compiled default (exact fallback order inside `X/07T.A08` not checked) | found |
| Server write path | IQ `get` in namespace `abt` with a hash, written by the refresh (`ab_props:sys:refresh`) | found |
| Crash-loop rollback | Two recoveries on a crash counter: stored file swapped back at 5, a further step at 10 | found |
| Default table shape (consumer) | 24,599 codes: bool 19,404 (1,614 `true`, 17,790 `false`), int 3,898, string 929, JSON 184, float 184. 50 props with KILL/KILLSWITCH in the legacy name default `true` | found |
| Typed descriptors | Carry a production and a debug default; the debug default differs from production for 1,108 props (Business 1,118) but the debug slot is never read in release: dead data | found |
| Tamper hash | `X/19R` hashes `ab-props` (excluding `ab_props:`, `prop_override:`, `mc_expo:` keys) and stores it encrypted; no UI | found (sweep-level) |
| This is not a dev override | The `ab-props` prefs are the cache of server-assigned values | found |

**Identity props that unlock "internal" branches** (all default `false`, server-assigned; names `inferred`):

| Code | Hex | Legacy name | Gates (1777 and 2945 read sites found; effects of the rest inferred from names) |
|---|---|---|---|
| 1777 | 0x6f1 | IS_META_EMPLOYEE_OR_INTERNAL_TESTER | Master switch: Private Processing (TEE) tier row and internal-feature dialog, bug-bash route and session preload, internal bug-report variant |
| 2945 | 0xb81 | IS_INTERNAL_TESTER | Payments server country override IQ |
| 1570 | 0x622 | IS_META_EMPLOYEE | Employee branches |
| 12978 | 0x32b2 | IS_EMPLOYEE_ACCOUNT | Extras in the debug-info upload |
| 13886 | 0x363e | WAMO_IS_INTERNAL_TESTER | WAMO-internal branches (the hub itself is stripped) |
| 549 | 0x225 | BLOKS_IS_EMPLOYEE_ANDROID | Bloks employee branches |

Many reads are only labels sent to servers, not feature gates (inferred effects).

**MobileConfig overrides table.** Meta `MobileConfigOverridesTableHolder` (JNI `mobileconfig-jni`) loads a local per-parameter overrides file at init if one exists (`hasOverridesFile()`; bool/int/string/experiment overrides). No in-app writer, no file in a normal install, grammar and location not decoded; native check confirmed on the consumer lib only (found; grammar unknown).

**Bug-bash variants and `override-abprops` link are inert.** The bug-bash session can carry AB-prop `variants`, but the applier is a stripped stub (§6.3). Host `override-abprops` is matched and dispatched to route 0x9a, a no-op `finish()`; no parser exists.

### 2.2 Local override paths (not AB props)

| Path | Where | Effect | Writer in release | Tier |
|---|---|---|---|---|
| Pref `pref_tee_tier_override`, file `tee_prefs` | Consumer `X/0u9`, Business `X/0tu` | Private Processing tier PROD or STAGING (DEBUG filtered out) | Private Processing settings row (visible only with AB 1777) and the "Internal Feature" confirm dialog | found |
| `pref_tee_debug_config_overrides(_enable)` | TEE request handlers | Debug request/config overrides | none found (readers only; menu items that wrote it are never created) | found |
| `aura_flags_prefs`, keys `flag_override_<AB code>` | Aura Flags sheet | Per-benefit override of Aura gating | The sheet itself, reachable only with AB 0x63c7 == 16767 | found |
| File `<filesDir>/debug_chat_host` (serialized String) | Consumer `X/1TP`, Business `X/1Sp`, read at every chat connect | Overrides the chat host | none | found |
| `labyrinth_debug` / `debug_toasts_enabled` | Labyrinth stack (consumer) | Debug toasts | none | found |
| `pref_dogfooding_enabled`, `pref_mocking_enabled`, `payments_sandbox` | `com.whatsapp_payment_preferences` | Payments country-support override; sandbox param `payment_dev_cycle=dev` | none | found |
| `voip_prefs` / `debug_force_show_codec_avatar_consent` | VoIP UI | Forces codec-avatar consent screen | none | found |
| `mock_acs_reqeust` (sic) | DI swap | Mock request provider ("ACS" meaning inferred) | none | found / inferred |
| `pref_skip_cert_verification` | RA-TLS (libohai) | Read and discarded; native flag traced to ctx+0xab2; not an active bypass in this build | none | found |
| Business `ae_precheck_debug_override_ineligible`, `maiba_onboarding_prefs` keys, BBPro skip-delay pref | Business prefs | Force eligibility / cadence / skip delay | BBPro: hidden menu ids 100+ in `PremiumMessagesMainActivity`; others none | found |
| `debug_afi_bypass_server_eligibility` | WAMO / AFI | Neutralised by kill switch AB 0x72bc (29372, default `true`) | none | found |
| Server `get-country-override` IQ | Payments init `X/Jv5` | Payments country override | server, only when AB 2945 true | found |

### 2.3 Intents and deep links

| Entry | Target | Gate | State | Tier |
|---|---|---|---|---|
| Path form of a one-segment `bugbash` URL (`feature_id`, `feature_name` required; `variants`, `min_versions`, `category` optional) | `DeepLinkActivity` route 0xEA, persists a bug-bash session | Account on device and AB 1777 | Works only for internal-tester accounts; the `whatsapp://bugbash` manifest form is dead (classifier returns no route, handler drops that scheme) | found; web-link form inferred from the autoVerify filter |
| `whatsapp-consumer://override-abprops`, `whatsapp-smb://override-abprops` | Route 0x9a | none | Matched, no-op `finish()`; no AB value can be applied | found |
| `wajest://test?action=jest_auto_login` | Builders in `RegisterPhone` / logout menus | n/a | No `wajest` scheme and no `JestE2EDeepLinkActivity` in either manifest: inert | found |
| `whatsapp-smb://biz-ai-hub/review-chats?...&mock_scenario=...`, `/appointments/mock` | Maiba mock routes | Business only, Business Maiba gates | Mock data paths, off | found |
| `whatsapp://caravan`, `whatsapp://smartglasses`, `incognito` links, code-linking link (nonce `adl_deep_link_nonce`) | Staged product links | Per-feature AB | Off (caravan finishes while gate is off) | found |
| Explicit-intent-only activities (no filter, not exported) | `BackupDebugActivity`, `ManagedAccountDebug*Activity`, `DogfooderDiagnosticsActivity`, `InAppBugReportingActivity`, Business `com.facebook.react.devsupport.DevSettingsActivity` | none | No launcher in code (absence found; dynamic start not excluded) | found |
| Exported but caller-checked | `WhatsAppBugReportingBridgeActivity` (no filter), `InstrumentationAuthActivity` / `InstrumentationService` | Meta trusted-caller allow-list (signature/package) | Callable only by allow-listed Meta-signed packages | found |
| Intent extras / fragment args with no in-app builder | `debug_shared_device_prototype` (plus AB 0x8669), `debug_force_smb_intro`, `extra_debug_skip_server_call` (PMA graduation, consumer), `skip_device_binding` | extra present | off | found |
| Deep-link reject table | `DeepLinkActivity` 81-case reject-reason table, per-link AB gate; newer "DFA" resolver tried first, legacy switch as fallback | per link | mechanism | found |

### 2.4 System properties, marker files, environment

| Name | Read by | Effect | Needs | Tier |
|---|---|---|---|---|
| `fb.running_e2e`, `persist.fb.running_e2e` (Android or Java property == "true") | `EndToEnd.isRunningEndToEndTest`, `X/08m` | Meta test mode: mock purchase, E2E proxy keys, age-collection skip, header injection | privileged property write | found |
| `files/allow_config_load` (root-owned regular file) + `files/e2e/config.json` with `systemproperties` object | `EndToEnd.<clinit>` | Sets Java properties before anything reads them | root-owned marker file | found |
| `fb.e2e.webdriver_config` (Java) | GraphQL request builders | Adds header `X-FB-E2E-Config` | E2E mode, non-empty value | found |
| `wa.e2e.isAgeCollectionE2ETest` (Java) | Registration handlers | Skips the age-collection step (`supports_paa=1` link inferred) | Java property + E2E mode | found |
| `wa.e2e.injectSyntheticPcm` | `JNIUtils.getE2eInjectSyntheticPcm` | Native flag `e2e_inject_synthetic_pcm` (native effect unknown) | property | found (Java), unknown (native) |
| `debug.wa.parallel_export_override` | Chat-migration exporter | `1`/`true` force parallel chunk export, other non-empty force sequential, unset follows AB 0x77cf (30671) | shell/root | found |
| `debug.wa.osmosis_override` | `X/NnG` | Forces/denies iOS-to-Android OS-level data transfer availability | shell/root | found |
| TEE fwdproxy hostname property | `TeeTigonHttpClient` | Routes OHTTP/TEE traffic via a proxy host, consulted only inside E2E mode | E2E mode + property | found |
| `debug.fbsystrace.*`, `fb.enable_class_coverage`, `fb.throw_on_class_load`, `fb.running_sapienz`, `fb.report_source=jest_e2e` | Meta infra classes | Tracing, class-coverage logging, harness markers | property | found |
| Native env `GLOG_*`, `FB_UNWIND_*` | libglog / libfbunwindstack | Log verbosity/dir | process environment; app never calls `Os.setenv` | found (sweep-level) |

Platform note (inferred): setting system properties or editing app-private prefs needs shell/root-level access. These are test-infrastructure hooks, not user features.

### 2.5 Build, manifest and identity gates

| Gate | Fact | Tier |
|---|---|---|
| Application flags | `debuggable=false`, no `testOnly`; consumer `gwpAsanMode` 1 on API 31+ (Business `default`); `hasFragileUserData`; consumer `largeHeap` false, Business true | found |
| No `BuildConfig` | No app-level `BuildConfig` class in either tree; build type is expressed through string literals and the harness constants | found |
| Beta markers | `app_build=beta`, `release_channel=beta`, `app_version=2.27.2.2` in the experimentation user-info map (`X/NZZ` consumer, `X/Fxc` Business with `platform=smba`); About string "Version %s (Beta)"; telemetry `app_is_beta_release` | found |
| Installer gate | Provider factory compares the installer package to Google Play on every install | found |
| Meta marker app | Installed package `com.meta.testing` signed with a pinned Meta key and carrying meta-data `com.meta.testing.group` feeds the experiment group | found (code), unknown (device) |
| Debug-signed wearable trust | `stella_debug` package trust and `SocketClientTransport` debug-server fallback need WhatsApp itself signed with a dev key | found |
| Play Billing test companion | Library path (billing-eap) used only if app meta-data `enableBillingOverridesTesting` is true; meta-data absent in both manifests: dead | found |
| Exopackage dex fallback | Two Buck exopackage hooks in the dex loader; first lookup must fail, it does not here | found |
| Dextricks GK experiments | 35 constants naming dex-loader/ART switches (e.g. `disable_dex_verifier`), marker/GK files | found |
| DCC cert check on debug | AB 23916 (0x5d6c) `ANDROID_DCC_CERT_CHECK_ON_DEBUG_ENABLED`, default `true`, no Java reader (inert) | found |
| Network security config | Byte-identical in both apps: `base-config` cleartext permitted, trust anchors `system` and `user` (user entry `overridePins="true"`); `facebook.com`, `instagram.com`, `jiomart.com`, `hatch-api.meta.ai` domain-configs cleartext off; `whatsapp.com`, `whatsapp.net`, `wa.me`, `wl.co` carry a 22-pin set. Pin set inheriting base anchors is inferred from platform rules. Same block present in 2.25.20.83, absent in 2.24.1.71. Governs platform HTTP stacks only; Noise/chatd socket not covered (inferred). Static read, no traffic was observed | found / inferred |
| Identity heuristics (client-side, mechanism only) | QPL upload worker tags `is_employee` / `is_tester` (fictional-555-style and internal-domain identities); contact filter drops staff-looking contacts when AB 20700 on; passkey layer special-cases a test-number pattern | found |

### 2.6 Hidden gestures and menu items

No dialer codes. Reachable gestures are all AB-gated:

| Gesture / item | Gate | Tier |
|---|---|---|
| Shake the phone (rage shake) | AB 0x1128 (4392) internal; AB 0x278f (10127) public plus user pref | found |
| Long-press a voice note | AB 0x21b8 (8632) and master transcription AB 0xb4a (2890) | found |
| Long-press a design-system list row | AB 0x1eac (7852) plus per-row layout attribute (set on 219 of 792 rows) | found |
| Status viewer overflow "Media Quality" | AB 15770 | found |
| Chat-backup settings overflow "Backup Info" | AB 0x8ac5 (35525), not under Sapienz | found |
| Aura overflow "Aura Flags" | AB 0x63c7 (25543) equals 16767 | found |
| Handlers for `menuitem_debug_new`, `menuitem_wamo_afs_dogfooding_hub`, `menuitem_psp_test_tool`, Business "Email Debug logs" | Menu producer or DI binding (0x21f) absent | found |

---

## 3. Feature catalogue (verified)

One row per distinct feature; duplicate deep-file entries are bundled. **APK:** C consumer, B Business.

### 3.1 In-app debug surfaces and internal rows

| Feature | Kind | APK | What it does | How activated | Default | Tier |
|---|---|---|---|---|---|---|
| Backup Info (`BackupDebugActivity`) | debug UI | C+B | Read-only report: AB props, backup size estimate, storage banner state, copy to clipboard | Chat backup settings menu item, AB 0x8ac5 | off | found |
| PTT transcription "[Debug Only]" actions | debug UI | C+B | Long-press voice note: clear transcription, debug transcript, manual-only mode for long notes | AB 0x21b8 AND master AB 0xb4a | off | found |
| WDS list-item debug panel | debug UI | C+B | Long-press debug panel on design-system rows | AB 0x1eac AND per-row attribute | off | found |
| Status audience ranker debug line | debug UI | C+B | Debug header in the status audience picker | AB 0x52b1 (21169) | off | found |
| Per-surface debug menu items | debug UI | C+B | One live item "Media Quality" in status viewer; 7 other debug items handler-only | AB 15770 | off | found |
| Video debug overlay (`FbVideoDebugDialog`, Hero player) | debug UI | C+B | Text overlay with player internals | AB 20031 (0x4e3f) | off | found |
| Internal group indicator | internal row | C+B | "INTERNAL" badge under group name | AB 18109 (0x46bd) AND per-group flag on the group object | hidden | found |
| ARCI / Hera log elevation | diagnostic | C | Raises log verbosity of the wearable (`com.meta.wearable.warp`) stack, starts periodic connectivity-stats logging; no UI (the "debug view" label is a misnomer) | AB 9245 (0x241d), read at three sites | off | found |
| Aura Flags sheet and subscription simulation | dev tool | C+B | Local override of Aura (WhatsApp Plus / Meta One) benefit flags; "WA+ Simulation Mode" | Menu needs AB 0x63c7 == 16767; simulation needs AB 26086 (0x65e6) | off | found |
| Private Processing "internal features" row and confirm dialog | internal row | C+B | Settings row that sets the TEE tier override to STAGING; employee-only confirmation dialog | AB 1777; dialog also needs no tier override, AI TEE group ToS, Meta AI bot in group | hidden | found |
| Internal "Log out" row (plus legacy "[Internal][Old]" variant) | internal row | C+B | Settings > Account log out with keep-or-erase dialog | AB 16405 (0x4015) true and primary-logout AB 28385 false; legacy row when 28385 is off | hidden | found |
| Meta AI quality-report icon | internal row | C+B | Bug icon in side-chat title bar / action bar opening the internal bug form with a Meta AI flag | AB 23833 (0x5d19) / 0x5ad9 (23257) | off | found |
| Server country override (payments) | internal row | C+B | `PaymentsCountryManager` asks the server for a country override | AB 2945 | off | found |
| Business search internal dogfooding | internal row | C+B | Force-on override for the business surface in global search | AB 6743 (0x1a57); optional string 6744 token, blocklist 6777 | off | found |
| Remove employees from suggestions | internal row | C+B | Filters staff-looking contacts out of suggestions ranking | AB 20700 (0x50dc) | off | found |
| Dogfood-gated instrumentation linking | internal row | C+B | Product-line gates of exported `InstrumentationAuthActivity` (smart-glasses companion registration, CRSC v3 / QR) | Server AB plus trusted Meta-signed caller sending `device_type` / `pairing_mode` extras | off | found (gates), inferred (purpose) |
| Animated emojis dogfood assets | test hook | C+B | Alternative animation asset ids for emoji-only messages | AB 12495 (0x30cf); no UI or build check | off | found |
| `SAVE_CAPTURE_INTERNAL` | internal row | C+B | Camera picture task saves captures to an internal destination | AB 401 only; no build or employee check | off | found |
| Hatch "[Debug Only]" Feed/Goals tabs | debug UI | C+B | Debug tabs and screens (`HatchFeedActivity`, `HatchGoalsActivity`) in the Muse agent chat info | `isEnabled()` hard-coded false: not enableable | off | found |

### 3.2 Bug reporting and diagnostics

| Feature | Kind | APK | What it does | How activated | Default | Tier |
|---|---|---|---|---|---|---|
| In-app bug reporting stack | internal row | C+B | `InAppBugReportingActivity`, `BugReportingCategoriesActivity`, `WAAIBugReportingActivity`; internal variant ("fishfooding" category, "feature in development" switch), rage shake, upload workers, MEX submit mutation | Internal: AB 2090 (0x82a) + 18303 (0x477f); rage shake 4392 / 10127 (+ 19892 bottom-sheet variant); Help entry AB 18302; offline block AB 18501 (default `true`) | off | found (code), inferred (audience) |
| Cross-app bug-report bridge | dev tool | C+B | Exported `WhatsAppBugReportingBridgeActivity` uploads WhatsApp logs for Meta first-party apps | Explicit intent plus Meta trusted-caller check | callable only by allow-listed callers | found |
| Help "Share logs" group | diagnostic | C+B | Hidden Help rows: share recent logs (10 min, 2 h), all logs, custom range | Hidden ViewStub; AB gate | off | found |
| `DogfooderDiagnosticsActivity` | diagnostic | C+B | On-device list of ghost-view/crash-type events plus report submit (prefix "[DogfooderDiagnostics]") | No launcher and no event writer in code | dormant | found |
| Labyrinth debug store | dev tool | C | Debug toasts and AB 40520/40521 toggles for Labyrinth (message sync/backup) stack; companion test-message path in `LabyrinthJniBridge` | Pref file `labyrinth_debug`, key `debug_toasts_enabled`; no writer | off | found |
| VoIP debug/mock params | test hook | C (native) | Native struct fields with debug/mock semantics (verbose logging, FEC decision log, time series) | Delivery from server voip_settings inferred; Business lib packed | off | found (strings), inferred |
| VoIP call-capture taps, network conditioner, debug-build prefs | diagnostic | C+B (native C) | Java has the receiving side of a media dump (RAW_CAPTURED, OUTGOING_ENCODED, ...); conditioner getters are native stubs; `getDebugVoipRecord*` stubs return false | Native/server driven; no Java trigger | off | found |
| Call debug overlay layout, AR engine debug overlay, Breakpad crash test hooks, orphan JNI exports | debug UI | C+B | Layouts/natives with no Java caller (`cycleDebugOverlaySetup`, `panicInRust()`, `sigsegvInRust()`) | None: constant-off arguments, no inflater | dead | found |
| Transparency debug key ids | test hook | C+B | libtransparency key ids `odml_debug`, `odml_staging`, `fa_job_debug` as policy strings to `nativeVerifyTransparency` | Policy string; prod policy used | prod | found |

### 3.3 Endpoint, tier and environment overrides

| Feature | Kind | APK | What it does | How activated | Default | Tier |
|---|---|---|---|---|---|---|
| TEE tier selection | endpoint override | C+B | Enum PROD / STAGING / DEBUG selects Private Processing endpoints; DEBUG unselectable via UI; 16 OHAI client policies (`WaTeeTLSSession`) | `pref_tee_tier_override` + AB 1777 | PROD | found |
| TEE cluster tier assignment | mechanism | C+B | App-state action `teeClusterAssignmentAction` (field 103) carries cluster id, key, tier string; local override is STAGING-only | Synced action | PROD | found |
| TEE debug config overrides, incognito internal settings | dev tool | C+B | Local overrides of TEE client config; Meta AI incognito internal settings activity | Master switch plus list/dialog; no writer for the override pref | off | found |
| OHAI staging policies, Hatch chip allow-list envs | endpoint override | C (native) | libohai policy table with staging entries; environment names for `HatchChipAllowlistVerifier` in libwhatsappmerged | Tier selection / native config; Business libs packed | PROD / unknown | found (strings) |
| TEE fwdproxy property, E2E Tigon proxy keys | endpoint override | C+B | Proxy host for the Tigon HTTP client used by OHTTP/TEE traffic | Only inside E2E mode (corrected from sweep) | off | found |
| Voice TEE staging endpoint | endpoint override | C+B | `VoiceTeeHttpSignalingHandler` can target a staging endpoint | Guard string, tier/E2E gated | off | found |
| `debug_chat_host` file | endpoint override | C+B | Overrides the chat host at each connect | Serialized String in `<filesDir>` (needs app-data write) | absent | found |
| RN Relay sandbox subdomain | endpoint override | B | `RelayAPIConfigModule.setSandbox("<label>")` switches the GraphQL host to a sandbox subdomain | JS-side call; callers unknown | off | found (method), unknown (callers) |
| Pix sandbox passkey RP, `RequestStream` sandbox stub | endpoint override | C+B | Sandbox relying-party constants in `PixNativePaymentsEnabler`; Java stub of the realtime client sandbox selection | Constants / stub | off | found |
| Passkey dev RP for test numbers | test hook | C+B | Returns a dev WebAuthn relying-party id when the account identity matches a test-number pattern (mechanism only) | Account identity pattern | prod RP for normal accounts | found |
| MobileConfig overrides table | mechanism | C+B | See §2.1 | File; no in-app writer | off | found |

### 3.4 Test hooks and harness

| Feature | Kind | APK | What it does | How activated | Default | Tier |
|---|---|---|---|---|---|---|
| Meta `EndToEnd` harness | test hook | C+B | Mode flags, config loader, test overrides; 13 referencing classes; build-type flags folded to constants | `fb.running_e2e` property, or root-owned marker + `e2e/config.json` (§2.4) | off | found |
| E2E-mode effects | test hook | C+B | Mock in-app purchase (`is_mock_purchase`), age-collection skip, `X-FB-E2E-Config` header, synthetic PCM flag. The `X/TAS` allow-list that could `proceed()` on SSL errors is never populated (branch looks unreachable); Bloks payload-size signal is suppressed, not enabled, by E2E | E2E mode (§2.4) | off | found |
| Jest E2E deep links, Coex reonboard Jest flag | test hook | C+B / B | `wajest://` builders with no scheme or activity; Business `CoexAutomaticReonboardingManager` test-failure branch | Inert; AB 22984 (0x59c8) | inert / off | found |
| MobileConfig E2E test hooks, `REG_HTTP_MOCKING_ENABLED` | test hook | C+B | `sessionbasedMcE2ETestValues`, prereg test read; AB 4126 has only a default-table entry and mapping (no reader) | AB 0x7237 (29239) etc.; no build check | off | found |
| Play Billing test companion | test hook | C+B | Billing Lab override client | Meta-data `enableBillingOverridesTesting` (absent) | off, dead | found |
| `com.meta.testing` marker app, `stella_debug` trust, Exopackage, Dextricks GK | test hook | C+B (stella C, partly B) | See §2.5 | Marker app / dev-signed build / GK files | off | found (code), unknown (device) |
| `debug.wa.*` property overrides | test hook | C+B | Osmosis availability and parallel chat-export forcing (reflective `SystemProperties` reader `X/05i`) | Shell/root property | unset | found |
| Hidden debug prefs/extras bundle | test hook | C+B | `debug_force_smb_intro`, `debug_afi_bypass_server_eligibility`, `debug_key_validity_ms` (dead), `debug_simulate_new_years_day`, shared-device prototype (+AB 0x8669), codec-avatar consent, `skip_device_binding`, Muse FAB forced pref, `extra_debug_skip_server_call` (C), `psp_test_tool_enabled` (C) | Prefs/extras/files with one read each, no writer | off | found |
| Payments dogfood/mocking and sandbox | test hook | C+B | `pref_dogfooding_enabled` / `pref_mocking_enabled` country support override (belong to payments eligibility `X/15n` family), `payments_sandbox` appends `payment_dev_cycle=dev` | Prefs, no writer | off | found |
| India UPI test tooling | dev tool | C (B menu id only) | PSP test tool, bill-pay env, skip-prechecks props | Needs menu-adding code that is absent; AB props | PSP tool off; bill-pay prod; skip-prechecks on | found |
| Garmin WAG debug menu prop | test hook | C (Java) | `wag_enable_debug_menu` is one boolean of the peripheral-props set returned to the watch app | Native rule table decides | off | found / inferred |
| Hera `MockRawAudioSource/Sink`, `SocketClientTransport` fallback | test hook | C | Mock audio in the wearable stack inside libsmartglasses-bundle; debug-server socket service | No other caller / dev-signed WhatsApp | off, dead | found (probe), inferred |
| Aletheia mock/load-test request fields | dark feature | C+B | `AletheiaRequest` carries `mockSoteriaLookup`, `loadTestQps`, `loadTestRunningPeriodInSec`; no client code fills them | none found | unknown | found (sweep-level) |

### 3.5 Stripped, dead or inert (present as strings, handlers or resources only)

| Feature | APK | State | Tier |
|---|---|---|---|
| `DebugToolsActivity`, Wamo debug screens (incl. `WamoStatusDebugActivity`), WAMO dogfooding hub (`wamo_dogfooding_hub_prefs`), debug drawer pref registry, `com.whatsapp.debug.*` | C+B | Classes absent from all 16 dex files of each APK; launch sites and menu handlers remain (`RegisterPhone`, `RegisterName`, Contacts/Home menus, a "BCall" bubble click doing an unguarded `startActivity` on an absent class) | found |
| `ManagedAccountDebug*Activity` ("Debug Connections", passcode-auth test) | C+B | Present, no launcher; explicit intent only | found |
| Settings "[Internal] Debug" row | C+B | ViewStub never inflated | found |
| Orphan debug resources (call overlay layout, "[Internal] Set location to Colombia", sticker "[DEBUG]" tools, zoom controls) | C+B | No inflater/caller | found |
| "Debug IG Native Auth" menu item (AB 26751 for native auth itself) | B | Invisible item; no code makes it visible | found |
| "Email Debug logs" menu item | B | Needs optional DI binding 0x21f; no implementation in the build | found + inferred |
| `override-abprops` link, Jest links, bug-bash variant applier | C+B | See §2.3 | found |
| `SqliteShell` repair | C+B | Not a dev feature: ordinary DB recovery during backup restore | found |

### 3.6 Business-only features

| Feature | Kind | What it does | How activated | Default | Tier |
|---|---|---|---|---|---|
| React Native `DevSettingsActivity` ("Debug Settings") | dev tool | Stock RN `PreferenceActivity`; RN webview-debug and RTL test props | Explicit intent only (`exported=false`, no filter) | off | found |
| Insights v2 LIVE/MOCK source | test hook | `MockMetricsSource`; selecting MOCK throws in release | Dev UI (dead) | live only | found |
| Organize-your-day mock scenarios, fake Maiba appointment/OAuth repos | test hook | `mock_scenario` param on `MaibaReviewChatsActivity`, fake QP source, routes `/appointments/mock` | `whatsapp-smb://biz-ai-hub/...` | off / no-op | found |
| BBPro skip send delay | dev tool | Skips the delay of the "For you" broadcast carousel | Hidden menu ids 100+ write a pref | off | found |
| CTWA debug quality survey, AE precheck override, Maiba education banner overrides | test hook | Force survey / ineligible precheck / cadence | Debug prefs, no writer | off | found |
| Maiba "Test your AI" demo mode (`MaibaDemoModeActivity`), Google profile demo flow | dark feature | Production-bound simulated agent conversation; compose screen "Demo flow - production will use Google OAuth" with "Mock multiple locations" | Server-gated / gate unknown | unknown / off | found |
| Biz alerts UI debugging mode | ab prop | `BIZ_ALERTS_ENBALE_UI_DEBUGGING_MODE` (sic) read in the alerts repo | Server AB | off | found (sweep-level) |

### 3.7 Not dev features (do not file under debug)

`ab-props` prefs, AB refresh/rollback/read path, QPL internal tester tagging, production URL schemes (58 hosts), exported linking entry points for allow-listed Meta apps (`WFL_IPC`), Instrumentation bridge for Meta first-party clients (smart glasses), `Billing BUAT` RN routes, user proxy setting, network security config, `SqliteShell` repair, Play installer gate. Verdict per deep pass: production or infrastructure.

---

## 4. Features that exist but are not on

Shipped code with compiled default off, a kill switch, or no reachable entry. "Turn-on" = what the code requires; whether any account receives it is `unknown`.

| Feature | APK | Gate | What the code requires | Default | Tier |
|---|---|---|---|---|---|
| AI stickers ("Imagine") | C+B | AB 0xa3c8 (41928) | Server true, bot terms accepted, eligibility query eligible; ops `AiStickerImagine*` new in 2.27.2.2 | off | found |
| Caravan "Travel eSIM" | C | `X/Bo6.A00` (optional module bound, not a minor, AB 0x9ac6 / 39622; detail screen 0xada7) | Server eligibility ELIGIBLE; `whatsapp://caravan` finishes while off | off | found |
| Group Muse agent | C+B | `X/2ML.A08` isGroupMuseMemberAccessEnabled; AB 33864 (prod false), 37866 | Server flips props; every member needs a new enough client | off | found |
| Muse invite-code onboarding / upsell | C+B | AB 0xb501 (46337), 0x98d8 (39128), 0x93e7 (37863) | Server; many eligibility refusals (under_18, business_app, companion_device, ...) | off | found |
| Hatch (Muse) agent suite | C+B | 50 activities (`exported=false`); 9 `ai_hatch_*` flags bound to AB codes (e.g. 37223, 37854, 38652, 39093); debug-default-true for 36472, 36027 is dead data | Server | off | found (existence), inferred (purpose) |
| Channels to Chats migration | C+B | AB 37159 (0x9127) true and 0x9129 (37161) false; `NewsletterMigrationDestinationsQuery` snapshot | Server | off | found |
| Aura / WhatsApp Plus / Meta One | C+B (promo C) | AB 23270 (0x5ae6) on, kill switch 28345 (0x6eb9) off; per-benefit props | Server per account/promo | off | found |
| Meta AI incognito chat | C+B | AB 29865 (0x74a9) and session manager; links `whatsapp-consumer://incognito`, `whatsapp-smb://incognito` | Server | off | found |
| Android Auto `CarAppService` (2 services) | C+B | `enabled=false`; `CarServiceEnabler` (gearhead check) | Runtime enabler plus AB | off | found |
| Meta AI entry points (tile, text action, widget; 5 components) | C (B empty stubs) | Disabled components switched by reconcilers | Runtime reconcilers, AB | off | found |
| Android-to-iOS export (`ExportMigrationActivity/Provider`, Move to iOS handshake) | C (B code only) | Disabled components | Runtime enabler / AB | off | found |
| Code-linking deep link | C+B | Nonce `adl_deep_link_nonce` created only by consumer `/altLinkingPrefillRequest` | Consumer flow | off | found |
| Shared-device onboarding ("[Internal test]" copy) | C+B | AB 0x8669 (34409) plus extra `debug_shared_device_prototype` | Server plus extra | off | found |
| Semantic search embeddings | C+B | AB 0x62cf (25295): contact-name embeddings indexing job | Server | off | found |
| History sync on demand (Android beta) | C+B | AB 0x1027 (4135) beta variant or 0xd09 (3337) | Server; primary answers a linked device's request and advertises `history_sync_on_demand` | off | found |
| CAWC beta test branch | C+B | AB 20087 (0x4e77) and a call-option ad link | Experiment branch in click-to-WhatsApp-ads call link flow (rollout naming, not a user beta) | off | found |
| Usernames (create, reserve, search) | C+B | AB 4745, 20189, 15956 | Server | off | found (sweep-level) |
| Lists schedule | C+B | Descriptor 47577 (0xb9d9); sync action `labelScheduleAction` (105) | Server | off | found (sweep-level) |
| Business: Maiba AI suite (53 components), coexistence, Meta Verified, BBPro | B | Per-feature AB, mostly default false; entry `whatsapp-smb://biz-ai-hub` | Server | off/unknown | found |

**Kill switches with shipped default `true`** (feature stays on until the server flips them): 50 props with KILL/KILLSWITCH in the legacy name (e.g. 1934, 2337, 4015, 11985, 24866; polarity at each read site not checked), 0x72bc (AFI bypass kill switch), 17586 `BLOKS_ENABLE_DEBUG_ERROR_NOTIFICATION`, 23916 DCC cert check (no reader), `OVERRIDE_INTERACTIVE_MESSAGE_TYPE_STRING_ENABLED`.

---

## 5. Consumer vs Business

Same code, different obfuscated ids. AB default tables are value-identical except code 45720. Shared: `EndToEnd` harness, AB machinery, TEE tier store, bug-bash, bug reporting, Backup/ManagedAccount debug activities, the stripped debug module. Manifest: 1,122 consumer / 1,304 Business components; 306 Business-only, 124 consumer-only. GraphQL: Business-only 234 ops, consumer-only 28. AB reads: Business-only 546 codes, consumer-only 298, shared 4,250.

| Only in Business | Only in consumer |
|---|---|
| React Native stack: `DevSettingsActivity`, `RelayAPIConfigModule.setSandbox`, RN webview-debug/RTL hooks | Labyrinth debug store and companion test message |
| Insights LIVE/MOCK, Organize-day mock scenarios, fake Maiba repos | Caravan Travel eSIM |
| Maiba "Test your AI", education-banner overrides, BBPro skip-delay, CTWA debug survey, AE precheck override | Hera/ARCI wearable log elevation (AB 9245), `MockRawAudioSource/Sink`, Garmin WAG rule table in Java, `SocketClientTransport` debug-server fallback |
| "Debug IG Native Auth", "Email Debug logs", Google profile demo flow, coex reonboard Jest flag, biz-alerts UI debugging | India UPI test tool pref `psp_test_tool_enabled` (B: menu id and handler only) |
| Registration "beta is full" message (server code 0x11, limited release, registration handler `X/FOv`) | `PmaGraduationNuxActivity` debug skip, iOS-export activity/provider, Orbit/pixel provider components |
| `platform=smba` in the experimentation map; `largeHeap` true | Meta AI tile/text-action reconcilers actually run (Business: empty stubs) |

Differences in beta mechanics:

| Item | Consumer | Business |
|---|---|---|
| Early access (Oxygen) opt-in | Functional if AB 22039 true and an AppManager device id exists | Same screen; opt-in/out/availability coroutines unconditionally log "no AppManager device ID, device cannot enroll"; literal `wa_public_beta` absent from Business smali |
| "Leave Testing Program" in expired dialog | Always shown (`X/IWu` sets visible) | Hidden (`X/FKY` sets GONE) |
| Expiry constant | 2027-02-01 06:05:08 UTC | 2027-02-01 06:06:54 UTC |
| Dogfood link | `df_android` short link | `df_smb` short link |
| Native side | Ghidra dumps of 89 libs | Packed in superpack, `unknown` |

---

## 6. Beta program and expiry mechanics

### 6.1 What identifies this build as beta

| Marker | Value | Tier |
|---|---|---|
| About screen | "Version 2.27.2.2 (Beta)" (compile-time literal) | found |
| Experimentation user-info map | `app_build=beta`, `release_channel=beta`, `app_version=2.27.2.2` | found |
| Telemetry | `app_is_beta_release` | found |
| Bug-bash min-version matching | Hard-codes platform `android`, build type `beta`, version literal `2.27.2.2` | found |
| Deep-link reject path | Sends `release_channel "BETA"` | found |
| Server universes | Names such as `*_android_beta_universe` in the ~390-entry table `X/ZBp`; how the server maps `release_channel=beta` to assignments | found / unknown |
| Support email | Subject "Question about WhatsApp (Beta) for Android" (Business "...Business (Beta)..."); extra CC only when AB 0x680 is true | found (sweep-level) |

### 6.2 Opt-ins and programs

| Feature | Kind | APK | What it does | How activated | Default | Tier |
|---|---|---|---|---|---|---|
| Early access (Oxygen opt-in) | beta program | C functional, B stubbed | Settings "Early access to features" (`SettingsEarlyAccessActivity`), switch "Join the beta program": GraphQL `OxygenChannelOptInMutation`, `group_identifier=wa_public_beta`, `package_name=com.whatsapp`; opt-out via `OxygenChannelOptOutMutation`; success stores `early_access_enabled` | Row inflated on AB 0x5617 (22039) alone; settings-search entry has an extra visibility gate; device id from Meta AppManager (pref `preloads_app_manager_id` or content-resolver `attribution_json`), no id = enrol aborted | hidden | found (structure), inferred (effect) |
| "Join Beta" / "Become a dogfooder" row | beta program | C+B | `WDSListItem` (icon `wa_ic_science`, sub text set in code) opening an external Meta short link; enrols nothing in-app | AB 0x5926 (22822) true AND 0x5617 false; no employee check | hidden | found |
| Bug-bash session | beta program | C+B | Internal QA: joins a session for one feature, tags bug reports (`key_bug_bash_feature_id`), shows the "feature in development" switch | See §6.3 | off | found |
| Companion/web beta | beta program | C+B | Primary advertises capability strings (`is_primary_beta_build`, `external_web_beta_opt_in`, `history_sync_on_demand` when AB 4135/3337 true); app-state action `external_web_beta` (`ExternalWebBetaAction{isOptIn}`, `SyncActionValue` field 40) from a linked web beta client | Mutation arrives from a linked device; nothing on the phone sends it; phone-side AB 3530 gate has no literal reader | unknown | found |
| "Leave Testing Program" button | beta program | C (B hidden) | Opens `https://play.google.com/apps/testing/<package>` from the expired dialog; also present in 2.25.20.83, so shared code, not proof of a Play beta track | Shown on every consumer expired dialog; not a switch | off until expiry | found |

### 6.3 Bug-bash code path

```
 link (one-segment bugbash URL, feature_id + feature_name)
   │   whatsapp://bugbash form: classifier returns no route → dropped
   ▼
 DeepLinkActivity classifier (X/Hsh C, X/Eic B): needs account on device AND AB 1777
   ▼
 route 0xEA → parse feature_id, feature_name, category, variants[], min_versions[]
   ▼
 min-version check (android + beta + "2.27.2.2") → VALID / UPDATE_REQUIRED / BUILD_CHECK_WARNING
   ▼
 session persisted: prefs file bugbash_session {session, active, selected_variant_index, variant_applied=false}
   ▼
 variant applier: injected Optional absent in shipped build → NPE stub "applySelectedVariant"
   ▼
 result: reports tagged, NO AB-prop write
```

Variant AB props are parsed and persisted but never read (`BugBashVariant.abProps` referenced only by the link parser and serializer). Anyone can fire the link (exported alias, no source check), but for non-internal accounts the classifier yields no route; effect for internal accounts is limited to tagging (inferred).

### 6.4 Build expiry (ordinary "Roadblocks" mechanism, not beta-only)

| Step | Detail | Tier |
|---|---|---|
| Effective expiry priority | pref `software_forced_expiration` (> 0), else `client_expiration_time` (> 0), else compiled constant (`X/0A7.A00`, Business `X/09v`) | found |
| Compiled constants | Build time 2026-12-16 06:05:08 UTC; expiry 2027-02-01 06:05:08 UTC (Business 06:06:54 both); exactly 47 days | found |
| Time left | 33 days on 2026-12-30; 32 days on the report date (arithmetic) | found |
| Clock-wrong dialog | Stored `clockWrongDate` exists, or clock before build time, or more than 365 days after expiry | found |
| Dialog order on Home | Clock wrong, then expired (`SoftwareExpiredDialogFragment`: "became out of date", "Download" opens Play), then about-to-expire (last 3 days, thresholds {1,2,3}, at most one warning per 24 h via `software_expiration_last_warned`, built in `X/JNI`) | found |
| Other callers of the expiry check | Registration screens, `PopupNotification`, `ProfilePhotoReminder`, `InstrumentationAuthActivity`, `WaAccountsCenterServiceBinder`, `FamilyAppsCredentialsProvider`; behaviour of each not traced | found (list), unknown (behaviour) |
| Server-forced expiry | Login `failure` with reason 405 and attribute `t` (seconds) writes `software_forced_expiration` (can set any date); an `ib` `client_expiration` child with `t` writes `client_expiration_time` (can only shorten, at least 3 days out, retractable); stuck DB migration sets now + 14 days. Both prefs removed after app update (`Roadblocks/onAppUpdated`) | found |
| Compared with 2.25.20.83 | `app_build=release`, expiry base + (90 + k) days with a phone-number jitter; 2.27.2.2 has a single constant 47 days after build. Short fixed life consistent with a beta channel | found (facts), inferred (reading) |
| Telemetry | WAM `client_expiry_*` event built in the expired dialog, gated by AB 0xce3 | found |

---

## 7. Gotchas and key distinctions

| Symptom / confusion | Cause | Resolution |
|---|---|---|
| "debug view" in a flag name means a UI | Names are legacy catalog names; e.g. AB 9245 raises wearable log verbosity, no view exists | Read the reader code, not the name |
| AB prop name seen in a catalog is taken as 2.27.2.2 fact | Names come from 2.26.35.8, joined by code; 56.3% of codes have no name | Quote the code (found), the name as inferred |
| "Debug default" differs from prod in a descriptor, so the debug build enables it | The debug slot is never read in release | Treat 1,108 differing descriptors as dead data |
| `ab-props` prefs treated as a local override file | They are the cache of server values written by the refresh | Not a dev override |
| `mc_early_access` / `early_access_snapshot` taken as the beta opt-in | Name collision: it is a MobileConfig snapshot | The opt-in state is `early_access_enabled` |
| `whatsapp://bugbash` assumed to start a session | Classifier drops that form; only the one-path-segment web form reaches route 0xEA, and only for AB 1777 accounts | See §6.3 |
| `override-abprops` link assumed to apply AB values | Route 0x9a dispatches to a no-op `finish()`; tag `abprop_override_not_allowed` is classification, not logging | Inert |
| Presence of a handler string implies a reachable debug hub | Handlers (`menuitem_debug_new`, WAMO hub) point at classes absent from every dex | Absent = not enableable here |
| Pref with a reader is a switch users can flip | No writer in the app; needs access to app-private storage | Inert hook |
| `pref_skip_cert_verification` is a certificate bypass | Read and discarded; native flag traced, not an active bypass in this build | Not a switch |
| Network security config read as proof of interception | Static config only (user CA anchors with `overridePins`, cleartext in base-config); present since 2.25.20.83 | No traffic was observed; Noise socket not covered (inferred) |
| TEE fwdproxy property works standalone | Only consulted inside E2E mode | Needs E2E mode first |
| E2E mode "enables" payload warnings / SSL proceed | Bloks payload-size signal is suppressed by E2E; `X/TAS` allow-list never populated | Corrected in deep pass |
| "Leave Testing Program" proves a Play beta track | Same code in 2.25.20.83; Business hides the button | Shared code |
| "Maiba Test your AI", Billing BUAT routes, Instrumentation bridge as dev tools | Production or Meta-first-party interop surfaces | Not dev features (§3.7) |
| Business native statements | Business `libs.so` not unpacked | `unknown` |

### 7.1 Key distinctions

- Compiled default vs live value: every "off" here is the compiled default; per-account server value is `unknown`.
- Present vs reachable vs enabled: manifest/class presence, a writer path, and an AB gate are three separate checks; most rows fail the second.
- Employee/internal tester flags vs user opt-ins: AB 1777/2945/1570/12978/13886/549 unlock internal branches; AB 22039/22822 drive the two user-facing rows.
- Beta flavour vs beta channel membership: constants make the build self-identify as beta; the Oxygen opt-in is a separate, hidden, consumer-only program.
- Build expiry is a production mechanism; only the 47-day life is beta-like.

---

## 8. End-to-end flows

### 8.1 How a gated debug or internal surface is reached

```
 [Server]  AB assignment (employee / tester / cohort)
    │
    ▼
 IQ get xmlns="abt" + hash (ab_props:sys:refresh)
    │
    ▼
 [ab-props prefs]  key = decimal code  (crash counter 5 / 10: rollback)
    │
    ▼
 [Resolver X/07T.A1J(code)]  stored value, else compiled default (false)
    │
    ├── false ──────────────────────────────► surface never appears
    ▼ true
 second condition?  other AB (e.g. 0xb4a, 0x5617 false)  |  per-object flag  |  pref  |  not-under-Sapienz
    │
    ├── fails ──────────────────────────────► surface hidden
    ▼ passes
 entry point exists in this build?
    │
    ├── menu producer / class / DI binding absent ──► dead end (stripped hub, handler-only items)
    ├── no inflater, no launcher ──────────────────► dead (orphan layouts, ManagedAccountDebug*)
    ▼ yes
 [User gesture]  shake  |  long-press voice note / list row  |  overflow menu item  |  Settings row
    │
    ▼
 [Debug / internal surface]  Backup Info, PTT debug actions, rage-shake bug form, Media Quality ...
    │
    ▼
 optional local write  (tier pref, aura_flags_prefs)  ──►  next read of the pref changes behaviour
```

### 8.2 Test-infrastructure path (not user-reachable)

```
 [Device shell / root]  property fb.running_e2e=true   or   root-owned allow_config_load + e2e/config.json
    │
    ▼
 [EndToEnd.<clinit>]  load config → set Java properties → isRunningEndToEndTest()
    │
    ▼
 consumers of the flag:  mock IAP | age-collection skip | X-FB-E2E-Config header |
                         Tigon proxy keys | TEE fwdproxy | synthetic PCM flag
```

### 8.3 Expiry lifecycle

```
 [Build time 2026-12-16]  ──47 days──►  [Compiled expiry 2027-02-01]
    │                                          │
    │  server may override:                    ▼
    │  reason 405 (any date)            last 3 days: about-to-expire dialog (≤1 per 24 h)
    │  client_expiration (shorten only)        │
    ▼                                          ▼
 Home: clock-wrong? → expired? → about-to-expire?     expired: blocking dialog, "Download" → Play
```

---

## 9. Limits and unknowns

### 9.1 What no static pass here can close

- Which accounts receive any AB prop above, and when. Every "off" is a compiled default.
- Whether an internal or Meta-signed build restores the stripped `com.whatsapp.debug.*` module, `DogfooderDiagnosticsActivity` events, or a handler for route 0x9a.
- `mc_overrides.json` / native MobileConfig override file grammar, and who writes it on a Meta-provisioned device.
- Native effect of `e2e_inject_synthetic_pcm`; VoIP debug/mock param defaults (`libwhatsapp.so` / `libwhatsappmerged.so` have no Ghidra dump); everything native in Business.
- Which devices carry the AppManager id the Oxygen opt-in needs, and whether Play lists a testing track for these packages.
- Names of most AB codes above about 27,000 (no legacy catalog entry); 13,141 default-only codes may be read dynamically or via JNI.
- Server behaviour for `is_mock_purchase`, `X-FB-E2E-Config`, `payment_dev_cycle`, `supportsPAA` and similar test markers.
- Whether release-channel builds ship a different network security config (no store build of 2.27.x was compared); whether the user-CA trust is intended.
- Fallback order inside `X/07T.A08`; Business Oxygen identifiers (none in cleartext).
- Link between the Business `limited_release` reason string and registration code 0x11 (not traced).

### 9.2 Method limits

- Static only (apktool smali/res/manifest plus native strings and Ghidra dumps for consumer). No runtime, no server, no traffic observed.
- 349 feature keys: 240 deep-verified in 40 groups with a skeptic pass; 109 stayed at sweep level (single reader, not cross-checked). The dropped set is reconstructed by replaying the merge, so a few boundary keys may be mis-sorted.
- 234 summary rows in the research archive collapse to the distinct features above; duplicates seen by different deep groups were bundled.

### 9.3 Sweep-level only (not skeptic-verified)

| Item | What the sweep found | Tier |
|---|---|---|
| Log level hard-coded 4 | `Application.attachBaseContext` sets `Log.level=4` unconditionally, writes a `logfile version=2.27.2.2 level=4` header; no runtime switch | found (single reader) |
| Debug-info log uploader | `X/18P` (Business `X/180`) builds `debuginfo.json` plus `logs.tar.gz`, uploads to the `wa_clb_data` endpoint with `is_internal`; extras depend on AB 1777, 2090, 2945, 10127, 12978, 13007 | found (single reader) |
| Server-push log trigger | Stanza tag id 0xeb with child `log` (`bug_id`, `is_bug_reporter`) makes the client build a diagnostics string; no user action | found (single reader) |
| QPL internal upload | `QPLUploadWorker` posts to `wa_qpl_data` with `is_employee` / `is_tester` | found (single reader) |
| ANR / OOM / Breakpad | `SigquitBasedANRDetector` (install gated by AB 36088), OOM heap-dump handler (conditions in code), Breakpad via libessential; `os-exitinfo` capture AB 7771 | found (single reader) |
| Profilo / Loom tracing | AB 11667 (0x2d93) `PROFILO_PROFILING_ENABLED`; 11 `libprofilo*.so`; chat-open loom AB 5233 | found (single reader) |
| Syncd debug data | AB 6614 `ENABLE_SYNCD_DEBUG_DATA_IN_PATCH`, AB 624 `MD_INTERNAL_APP_LOG` | found (single reader) |
| Other diagnostic AB props | 7287 visible message-drop placeholder (internal only), 25217 Pathfinder debug toast, 4725 ACE survey debug info, 17974 conversation-logging out-of-order, 4435 / 7999 ADB-state registration flags, 25812 optimized log-to-file, 9591 WorkManager logs, 22590 `USE_TEST_AGE_SIGNAL` (fake Play Age Signals manager), 24042 TEE test request at random intervals | found (single reader) |
| Fingerprint detectors | Emulator/custom-ROM/su markers and androidx Espresso/Robolectric/monkey detection collected for reports; probes run automatically, not toggles | found (single reader) |
| Falco and canary natives | `FFSingletonJNILogger` debug-config natives (server directive; no WhatsApp-side caller traced); `getCanarySentinelDirectory` (AB 0x7b47 / 31559) | found (single reader) |
| androidx receivers | `ProfileInstallReceiver`, `WorkManager DiagnosticsReceiver` exported, guarded by `android.permission.DUMP` | found (single reader) |
| Other dark features | UPI bill checkout (India), me-tab (AB 4023), account email badge, smart-glasses calling, Orbit companion-link SSO (AB 0x9491 / 38033), activation sandbox anti-spam (AB 27506), business holdouts (AB 36764), group-ack MEX migration (AB 45522) | found (single reader) |
