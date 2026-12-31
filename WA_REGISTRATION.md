# WhatsApp Registration — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** phone-number registration and verification of the Android primary client (consumer `com.whatsapp` and Business `com.whatsapp.w4b`, both 2.27.2.2): end-to-end flow and client state machine, hosts/transport/headers/body encoding, 16-path `/v2/*` endpoint catalog, request parameters and responses per endpoint, OTP and verification methods with gating, registration cryptography, device identity and attestation inputs, error and rate-limit handling, post-registration, Business differences, native (JNI/WAMSYS) layer, pre-registration surface and registration-area `w:mex` doc_ids, changes versus 2.26.x, unknowns

---

## 1. Overview

Registration of a primary phone is an HTTPS request/response protocol to `v.whatsapp.net`, not an XMPP/chatd exchange and not Noise. The client posts one parameter set per step; the server answers JSON with `status` and `reason`. Only after `/v2/register` returns `status=ok` does the client open the chatd Noise connection to `g.whatsapp.net` (section 11). Everything below is static analysis of the shipped APK (smali, resources, manifest, native-library dumps) and research archive evidence; nothing was observed on the wire.

### 1.1 Entities
| Part | What | Where |
|------|------|-------|
| `/v2/*` REST API | 16 paths in the endpoint table plus 2 GET surfaces | sections 3-6 |
| Verification methods | `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `oauth_email`, `send_sms`, `silent_auth`, `silent_auth_ts_43`, `acc_tr`, `passkey`, `discoverable_credential`, `password`, `recaptcha`, `autoconf`, push-delivered code, 2FA PIN | section 7 |
| Client state machine | one persisted int `registration_state` (0..57) routed by `com.whatsapp.Main` | section 2 |
| Registration crypto | `ENC=` body sealing, Keystore attestation (`H`, `Authorization`), `token`, Signal key bundle, at-rest wrapping | section 8 |
| Attestation values (`gpia`, key attestation) | extra request params | section 9, [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| Ban / appeal payloads | `violation_type`, `appeal_token`, `custom_block_screen` | [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) |
| Pre-registration screens, deep links | account-less surface | section 14, [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) |
| Chatd Noise handshake variants (XX / IK / ML-KEM hybrid) | transport after registration | [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md) |
| Second factor / 2FA PIN / password; companion pairing | reason `security_code`; companions use no `/v2/*` OTP | [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) sections 3-5, [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) |

### 1.2 Evidence tiers

`found` = read directly in the 2.27.2.2 smali, manifest, resources or native strings/dumps, or in research archive evidence at the version tagged. `tested` = verified on a live server: **none in this report**. `inferred` = derived from names, code shape or logs. `unknown` = not determined; absent evidence is `unknown`, never "false". `found / inferred` = the fact is found, its interpretation inferred.

### 1.3 Limits (binding)

- Static analysis only. No server was contacted, no request sent, the app was not run. Server behaviour (mandatory parameters, rate-limit values, wait ladders, status semantics beyond the strings the client parses, effect of omitted or malformed parameters) is `unknown`.
- Obfuscated class ids rotate per build. Every id here is 2.27.2.2 unless tagged and is paired with a string, field name, log tag or resource handle; match across builds by handle, never by id. Unobfuscated names (`KotlinRegistrationBridge`, `RetryingHttpClient`, `RegisterPhone`, `VerifyPhoneNumber`, ...) are stable.
- AB-prop / config ids are numeric ids read from code (decimal / hex); their names are `inferred` or `unknown`, defaults and served values are server-side and `unknown`.
- No real number, token, key byte, salt, digest, IP address or device identifier is recorded. Embedded secrets are named by class and field (or library and address) only.
- Descriptive only: no part of this report is guidance for bypassing verification, rate limits, bans or attestation.

### 1.4 Headline findings
| # | Finding | Tier |
|---|---------|------|
| 1 | Registration is HTTPS POST to `https://v.whatsapp.net/v2/<name>`, form-urlencoded, JSON responses. The query string is always sealed (`ENC=`, ephemeral X25519 + AES-256-GCM to a static server key) and, on all but two endpoints, signed with an Android-Keystore key (`&H=`) plus an `Authorization` header carrying the Keystore certificate chain | found |
| 2 | 16 `/v2/*` paths in the endpoint table (`X/Now`, XOR `0x12`); `/v2/acverify*` do not exist in this build; account-defence confirmation uses `/v2/device_logout_send` / `/v2/device_logout_fetch` | found |
| 3 | HTTP engine is Meta Tigon; a legacy native WAMSYS path (`JniBridge`, `libwhatsapp.so` WCR engine, same `ENC` construction) is selected by AB prop `0x60ba` OR config `0x60bb`; production default is `unknown` | found / unknown |
| 4 | Client state is one persisted int `registration_state` (0..57) routed by `com/whatsapp/Main.A4k`; names inferred, ints and targets found | found / inferred |
| 5 | 15+ verification tokens plus FCM push code and 2FA PIN; method choice is server-driven | found |
| 6 | The `token` parameter is an HMAC over build-specific data: a per-build client authenticity value | found |
| 7 | Business uses the same wire protocol and endpoint table (class-id rotation only); differences are UA token `SMBA`, package name inside `token`, `vname` certificate flow, direct migration from consumer, SMB profile creation | found |

Obfuscated holders for 2.27.2.2: endpoint table `X/Now` (`smali_classes12`), request builder `X/Nw7`, body builder `X/NrS`, key-bundle helper `X/NrP`, facade `X/O52`, bridge `com.whatsapp.registration.core.http.KotlinRegistrationBridge` (unobfuscated). [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) names the 2.26.41.6 holders (`K49`, `AbstractC45307Jps`).

Evidence base: research archive registration research at 2.26.36.1, re-verified at 2.26.49.6 and at 2.27.2.2 (2026-12-31, 13 angle files each ending in a verification pass; the corrected value is used here), plus 2.27.2.2 checks of the endpoint table, key bundle, reason strings, response-key reads per parser, push strings, native dumps and Business presence.

---

## 2. End-to-end flow and state machine

### 2.1 Sequence

Server-side actions are `inferred` from parameter and response names; the client calls and parsers are `found`.

```
[Client]                                  [v.whatsapp.net /v2/*]               [OTP channel: SMS / call / FCM / carrier / old phone / mail]
   │ EULA (state 0) ▶ RegisterPhone (state 1)   │                                         │
   │ [pre-chatd] POST /v2/reg_onboard_abprop (ab_hash, rc, entrypoint) ▶│                  │
   │ ◀ ok, ab_key, ab_hash, exp_cfg, sim_check                                            │
   │ [funnel] POST /v2/pre_pn_client_log, /v2/client_log                                  │
   │ user enters cc + number, confirm dialog     │                                         │
   │ POST /v2/exist (cc,in,lg,lc,ids,token,key bundle,extras) ▶│                          │
   │ ◀ ok|fail; *_eligible, *_wait, *_length, method order, second_factor_methods,        │
   │   wipe_*, passkey_*, cli_*, silent_auth_*, email, consent/ban payloads               │
   │ RegisterPhone.A0h picks the first eligible method (2.4)                              │
   │ POST /v2/code (token, method, context, ...) ▶│ ── deliver code ──▶ SMS / voice / flash / FCM / old phone / mail
   │ ◀ sent|attached|ok|fail; length, *_wait, retry_after, cli_*, code_list, uri          │
   │ user types / app auto-reads (SMS Retriever, call log, FCM push_code, link)           │
   │ POST /v2/register (code, method, auth_response, context, key bundle) ▶│              │
   │ ◀ ok + login, lid, cert, flags  ▶ verified                                           │
   │ ◀ fail + reason: mismatch | stale | too_many_guesses | security_code |               │
   │   device_confirm_or_second_code | consent* | challenge | sms_required | ...          │
   │ [2FA]      POST /v2/security (code | reset + wipe_token) or /v2/register security_code=
   │ [consent]  POST /v2/consent (dob | consent_id, consent_decision, consent_version)    │
   │ [challenge] POST /v2/challenge (email_enter / email_verify / oauth_token)            │
   │ [old phone] POST /v2/device_logout_send ▶ poll /v2/device_logout_fetch               │
   │ [silent]   POST /v2/autoconf ▶ /v2/autoconf_verifier ; [passkey] POST /v2/passkey_auth
   │ RegisterName (state 2) ▶ profile ▶ upsells ▶ Home (state 3)                          │
   ▼ chatd Noise login with ClientPayload to g.whatsapp.net (section 11)
```

### 2.2 Registration-state machine

Storage: `SharedPreferences` int `registration_state` (default `0`); getter `X/0Fa.A02()`, setter `A03` (async `apply()`), side-effect writer `X/NZS.A00(int,boolean)`, facade `RegistrationManager.A0J(int)` (about 60 call sites). Cold-start router `com/whatsapp/Main.A4k()` holds one 58-entry `packed-switch` (0..57), byte-identical in consumer and Business. State ints and routing targets `found`; names `inferred`.

| State | Name (inferred) | `Main` routes to | Main setters / triggers | Tier |
|-------|-----------------|------------------|-------------------------|------|
| 0 | EULA / start | `EULA` | `EULA.A0Y`, reset paths | found / inferred |
| 1 | phone-number entry | reset to 0 then `EULA`; `RegisterPhone` when `logged_out_phone_fallback_pending` | `RegisterPhone.onCreate`, back paths | found / inferred |
| 2 | REGISTER_NAME (profile pending) | `RegisterName` | `RegisterPhone.A5D`, `Nwq.A01` | found / inferred |
| 3 | VERIFIED (complete) | home (fall-through) | `Main` fall-through, change-number back paths | found / inferred |
| 4 | SMS code entry | `NXl` ▶ `VerifyPhoneNumber` (mode 0) | `VerifyPhoneNumber.A1W/A1d/A4s`, `OcH.A04` | found / inferred |
| 5 | VOICE code entry | `VerifyPhoneNumber` | `VerifyPhoneNumber.A4p`, `OcH.A01` | found / inferred |
| 6 | DELETE_ACCOUNT pending | `DeleteAccountConfirmation` | setter unknown | found (target) / unknown (setter) |
| 7 | 2FA required after code | `VerifyTwoFactorAuth` | `ODX.BsG`, `ODV.BsG`, `Obi.BuH` | found / inferred |
| 8 | FLASH call in progress | reset to 4 then `VerifyPhoneNumber` | `OcH.A03`, `VerifyPhoneNumber.A1W` | found / inferred |
| 9 / 10 | BANNED / BLOCKED (appeal) | `BanAppealActivity` (`launch_source`=1) | `Mxp.A4r`, `VerifyPhoneNumber.A1f` | found / inferred |
| 11 | MIGRATION EXPORT done | `ExportMigrationDataExportedActivity` | `Oh9.run` | found / inferred |
| 12 | AUTOCONF verification | change-number: 4 + `VerifyPhoneNumber`; else 1 + `RegisterPhone` | `RegisterPhone.A0h` (`pref_server_start_message`) | found / inferred |
| 13 | ACCOUNT-DEFENCE second code (mode 1) | `VerifyPhoneNumber` mode 1 | `RegisterPhone.A5I` (exist status 19) | found / inferred |
| 14 | DEVICE CONFIRMATION | `DeviceConfirmationRegistrationActivity` | `RegisterPhone.A5I` (exist status 20), `VerifyPhoneNumber.A20` | found / inferred |
| 15 | DEVICE SWITCHING (`wa_old`) | `VerifyPhoneNumber` (`wa_old_eligible`=1) | `OcH.A01`, `RegisterPhone.A18(..,0xf)` | found / inferred |
| 17 | EMAIL OTP code entry | `VerifyPhoneNumber` | `OcH.A01`, `O4x.A0Q` | found / inferred |
| 18 / 19 | 2FA required at exist / PIN verified | `VerifyTwoFactorAuth` / `VerifyPhoneNumber` | `Mxp.A4r`, `VerifyTwoFactorAuth.A4n` | found / inferred |
| 20 | PASSKEY login | 1 + `RegisterPhone` | `Obx.CXN` | found / inferred |
| 21 | WFAC / underage ban | `WfacBanActivity` (`launch_source`=59) | `WfacManager`, `Ogz.run` | found / inferred |
| 22 / 42 | SEND-SMS-TO-WA (variants) | `SendSmsToWa` (`intentType` 0 / 1) | `RegisterPhone.A0a` sets 0x2a, `ManualSmsRequest` | found / inferred |
| 23 | SILENT AUTH | like 12 | `RegisterPhone.A5K`, `OcH.A05` | found / inferred |
| 24 / 38 | BACKUP-RESTORE / chat-transfer second verification (modes 4 / 5) | `RegistrationManager.A0Q()` then `NXl` | `RestoreFromBackupActivity`, `ChatTransferActivity.A4m` | found / inferred |
| 25-30, 32, 34, 35, 41, 48, 49 | consent / age / primary-linking family | `ConsentFlowActivity` | `StatedAgeCollectionHandler`, `WaConsentRepository`, `Nbt` | found (target) / inferred (names); setters of 27, 28, 30, 35, 48 unknown |
| 31 | ACCOUNT TRANSFER | `RegisterPhone` | `RegisterPhone.A5F` | found / inferred |
| 33 | AUTHENTICITY remediation | `AuthenticityActivity` or reset to 0 | `WaConsentRepository.A0B` | found / inferred |
| 39 / 40 | EMAIL challenge register / verify | `RegisterEmail` / `VerifyEmail` | `VerifyPhoneNumber.A4t`, `Ja4.BsG` | found / inferred |
| 45 | PAA / PMA onboarding | `PmaOnboardingActivity` | `WaConsentRepository.A00` | found / inferred |
| 46 | DEEP-LINK AUTO-VERIFY | like 12 | `RegisterPhone.A5O` ▶ `DeepLinkAutoVerifyUseCase` | found / inferred |
| 50 / 51 | LOGGED OUT / login-back verification | `PrimaryLoginBackActivity` | `PrimaryLoginBackActivity.A0a` | found / inferred |
| 55 | LOGOUT MESSAGE | `LogoutMessageActivity` | no setter found | found (target) |
| 56 | USERNAME management pending | `UsernameManagementFlowActivity` | `0tB.A00` | found / inferred |
| 57 | PASSWORD first-factor | `VerifyPhoneNumber` | `OcH.A07`, `RegisterPhone.A18(..,0x39)` | found / inferred |
| 16, 36, 37, 43, 44, 47, 52-54 | unused / transient | log `main/invalid/registration state=N; default to EULA` | | found |

Helper facts (`found`): predicates on `X/0Fa` (`A04` ==12, `A05` ==17, `A06` ==20, `A07` ==8, `A08` ==3, `A09` ==4, `A0A` ==23, `A0B` ==5, `A0C` ==15, `A0D` in {0,1}); `0Fa.A00(method)` maps `voice`→5, `flash`→8, `email_otp`→17, anything else→4. `NXl.A00` (Business `X/FvV`) turns state into `code_verification_mode`: 13→1, 24→4, 38→5, otherwise 0 (mode 6 = dynamic-2FA fallback OTP from `ML3.A08`); modes 4 and 5 skip the registration-state write. A separate `companion_registration_state` exists for companion devices.

"Account object exists" ladder in `Main.A4k`: states 50/51 ▶ `PrimaryLoginBackActivity`, 56 ▶ username flow, 2 ▶ `RegisterName`, 24/38 ▶ backup OTP, 45 ▶ PAA onboarding, 41 ▶ consent age ban, 21 ▶ WFAC ban, else `A0J(3)` and home (`found`).

### 2.3 Screen transitions

Main transitions (`found`): `Main.A4k` ▶ `EULA` (state 0) ▶ `RegisterPhone` (tablet: `RegTabletIntroActivity`) ▶ `/v2/exist` via `CheckIfReinstalledTask`; exist handler `Mxp.A4r` and `RegisterPhone.A0h` ▶ `VerifyPhoneNumber` / `PrimaryFlashCallEducationScreen` / `SendSmsToWa` / `ManualSmsRequest` / `DeviceConfirmationRegistrationActivity`; OTP accepted (`Nwq.A00/A01`) ▶ next stage from `0tB.A00` (56 or 2); "2FA required" ▶ `VerifyTwoFactorAuth` (S7 / S18, PIN accepted: S19 ▶ `RegisterName` or passkey upsell); "verify another way" ▶ `RequestServerDrivenOtpCodeBottomSheetFragment` / `Dynamic2faMethodSelectionBottomSheet`; `sms_required`, `next_method(_required)` ▶ S4 or the next token of `fallback_methods`; `blocked` ▶ S10 + `BanAppealActivity`; `custom_block_screen` ▶ `CustomRegistrationBlockActivity`; cold re-open during flash / autoconf resets to SMS (state 4); `RegisterName` done ▶ `BackupTokenEducationScreen`, `PasskeyCreateEducationScreen`, permission primers, Home.

Entry points beyond a fresh install (`found`): re-registration (`RegLinkChoiceActivity`), change number (`ChangeNumberOverview` ▶ `ChangeNumber`), add account (extras `add_account_source`, `abandon_add_account_*`), logged-out login-back (states 50/51/55), restore from backup, chat transfer (`ChatTransferActivity`), consumer-to-Business direct migration, deep-link OTP (`DeepLinkAutoVerifyUseCase`), NTA / accounts-center prefill (`NtaPhoneNumberPicker`), dependent account (`RegisterAsDependentActivity`).

### 2.4 Client-side method navigator

`RegisterPhone.A0h` decision order (`found`): (1) `pref_server_start_message` non-empty ▶ autoconf (S12); (2) `NlX.A01` returns email ▶ `A0q(3)`; (3) password ▶ `A0q(13)`; (4) account-defence flag ▶ `A5I()` (S13 or S14); (5) `silent_auth` ==1 prioritised (cellular data, AB `0x636d`) ▶ `A5K()` (S23); (6) account transfer eligible ▶ `A5F()` (S31); (7) device switching ▶ `A0q(2)`; (8) `silent_auth` flag != 0 non-prioritised (flag 2 goes straight to silent auth); (9) `send_sms` ▶ `A0a()`; (10) first eligible method of the server order list (`pref_reg_methods_order`).

Client method ints (`NlX.A01`, `found`): wa_old 2, email_otp 3, flash 4, sms 5 (AUTO_SMS, default), voice 7, silent_auth 9, send_sms 11, password 13. `RegisterPhone.A0q` dispatch: 2 ▶ state 15 + `VerifyPhoneNumber`; 3 ▶ email OTP; 4 ▶ flash (large screens `X/16s.A00()` skip flash and use SMS); 5/7 ▶ default branch `NnN.A00`; 9 ▶ `A5K`; 11 ▶ `A0a`; 13 ▶ state 57. Fallback navigator `NlX.A00(waOld, silentAuth, flashType)` (log tag `SIMBIND_DBG`) can also return 9.

---

## 3. Hosts, transport, headers and encoding

### 3.1 Hosts and addressing
| Item | Value / behaviour | Handle | Tier |
|------|-------------------|--------|------|
| Registration API base | `https://v.whatsapp.net` (XOR `0x12` constant) + path from `X/Now`; Business base field `X/0pz.A0b` | `X/0qC.A0Z` | found |
| Server-status GET | `https://www.whatsapp.com/status.php?v=2`, reads `available` | `X/0qC.A0H`, `X/MKX` (`reg_http_get_server_status`) | found |
| Carrier coverage probe | `https://api.ipification.com/auth/realms/ipification/coverage?client_id=<id>` (silent-auth eligibility; id not recorded) | `X/0qC.A0T` | found |
| Silent-auth redirect pattern | `Location` matched against `https://v.whatsapp.net/v2/register.*` | `X/0qC.A0D` | found |
| Chatd hosts (not used by registration HTTP) | `g.whatsapp.net`, `g-fallback.whatsapp.net` | `X/1UD` | found |
| Hard-coded fallback IP table | 18 hostnames (`e1`..`e16`, `g`, `v`, each also with trailing dot), 116 IPv4 + 52 IPv6 arrays (not recorded); used by `DnsCache`/`WuZ`, not shown to be used by the Tigon registration POST | `X/WCo` | found / unknown (use on this path) |
| Domain-fronting providers | `res/raw/domain_fronting_providers.tsv` (`0x7f14001a`): providers `amazon` and `google`; URL template carries `{PATH}` and `{QS}`; headers `Host: <provider host>`, `X-Forwarded-Host: <original host>`; file identical in Business | `X/Nqn.A00`, `RetryingHttpClient.A00` | found |
| HOST / PROXY strategies | enum members exist; their lists are always empty on this path | `X/NV2`, `X/N4V` | found |

Relay and retry background: [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) section 7. Native fallback host: the WAMSYS retry handler rewrites `v.whatsapp.net` to `vx.whatsapp.net` after a retryable failure (`found`, section 13.4).

### 3.2 HTTP engine, timeouts, retries
| Aspect | Value | Handle | Tier |
|--------|-------|--------|------|
| Client chain | repository ▶ `X/O52` facade ▶ `KotlinRegistrationBridge` ▶ `RetryingHttpClient.A00` ▶ `Nz2`/`NrS` ▶ `X/15s.A03` ▶ `WATigonService.A02` | | found |
| Kotlin vs native selector | `X/O52.A0h`: Kotlin bridge when AB prop `0x60ba` (`Nta.A02`) OR config bool `0x60bb`; else WAMSYS (`X/O0D`, `JniBridge`); log tags `<op>/kotlin` vs `<op>/wamsys` | `O52.A0h` | found; default unknown |
| Tigon timeouts | connection 15000 ms (`0x3a98`), idle 30000 ms (`0x7530`); request timeout only if config id `0x9625` > 0 (value unknown) | `X/15s.A01` | found / unknown |
| Attempt cap | 4 when `NfT.isRetryable`, else 1 unless AB `0xa6ad` | `RetryingHttpClient.A00` | found |
| Strategy order | ORIGINAL (direct) ▶ HOST ▶ PROXY ▶ DOMAIN_FRONTING; with 2 providers a retryable call makes at most 3 real attempts | `X/NV2` | found / inferred |
| Backoff before attempt n>1 | `clamp(random() * (n*n - 1) * 4.0 * 1000.0, 0, 60000)` ms; ceilings n=2 12 s, n=3 32 s, n=4 60 s | `RetryingHttpClient.A00` | found / inferred |
| Non-retryable | `failureReason` 2 (HTTP 403 `blocked`) and 12 (HTTP 400 `bad_param`) return immediately | | found |
| Per-endpoint flags (`X/NJz` ▶ `X/NfT`) | `(sendAttestationPayload, isRetryable)`: `/v2/wfs` (true, false); `/v2/client_log`, `/v2/pre_pn_client_log` (false, true); other 12 rows and default (true, true); 15 rows, `/v2/invite_preview` has none | `NJz` | found |
| HTTP code ▶ failure code (`Nok.A00(int)`) | 2xx 0; 400 ▶ 12 `bad_param`; 403 ▶ 2 `blocked`; 408 ▶ -2; 429 ▶ 9 `too_many`; 5xx by the same table | `Nok.A00(I)` | found |
| Response parse | HTTP 2xx ▶ JSON via `0RV.A03(InputStream, 0xa00000)` (10 MiB cap); no `Content-Type` check; parse failure logs `RegistrationHttpClient/processResponse/parseError` | `X/Nz2.A00` | found |

### 3.3 TLS and pinning
| Item | Finding | Tier |
|------|---------|------|
| Network security config | manifest `android:networkSecurityConfig`; base config permits cleartext; trust anchors `system` and `user` (user CAs with `overridePins="true"`) | found |
| Pinned domains | `whatsapp.com`, `whatsapp.net`, `wa.me`, `wl.co` (includeSubdomains, cleartext false) with 22 SHA-256 SPKI pins (no expiration); an unpinned second domain-config for `jiomart.com`, `facebook.com`, `instagram.com`, `hatch-api.meta.ai`; Business identical | found |
| Does Tigon enforce these pins for the registration POST? | native stack, no pin code in the Java wrapper | unknown |
| Application-layer sealing | independent of TLS (section 8.1) | found |

### 3.4 Request envelope and encoding
| Step | Behaviour | Handle | Tier |
|------|-----------|--------|------|
| 1 Param map | insertion-ordered `LinkedHashMap<String,String>` (`Nw7.A00`) + set of raw (already percent-encoded) keys (`Nw7.A01`) | `X/Nw7` | found |
| 2 Join | `k=v&k=v`; key `URLEncoder.encode(.., "UTF-8")`; value URL-encoded unless its key is in the raw set | `X/OkJ` case 47 | found |
| 3 Seal | `isEncrypted` is hard-coded true by `RetryingHttpClient.A01` | `X/NrS.A00` | found |
| 4 Wrap | body `ENC=<base64url>` (`Now.A05`); with attestation `&H=<sig>` (`Now.A08`) | `NrS` | found |
| 5 Seal-failure fallback | on exception logs `RegistrationBodyBuilder/buildPostBody/encryption failed, using plain query string` and sends the plain query (with `&H=` appended if attestation is on); server acceptance unknown | `NrS.A00` | found / unknown |
| 6 Headers | `Content-Type: application/x-www-form-urlencoded`, `Content-Length`; `15s.A03` also adds a JSON content-type first (duplicate-name behaviour unknown); gzip headers off; no `Accept` | `RetryingHttpClient.A00`, `15s.A03` | found |
| 7 `Authorization` | Base64 (NO_WRAP) of the concatenated DER of the Keystore certificate chain in reverse index order; omitted when attestation is off (AB `0x78e`) or the chain is null; chain cached per client static key | `X/Nqv.A00`, `X/18X.A04` | found |
| 8 `User-Agent` | `WhatsApp/2.27.2.2 Android/<release> Device/<manufacturer>-<model>`; each token regex `[^,\.\w\-\(\)]` ▶ `_`, fallback `unknown`; registration uses `0nP.A02()` (no `.beta` suffix); Business `0nC` uses the literal `SMBA` instead of `Android` | `X/0nP.A00/A02`, `0nC.A00` | found |
| 9 Absent | `WaMsysRequest` / `request_token` headers do not occur in the Kotlin path | | found (absence) / unknown (WAMSYS path) |

Value encoders in `Nw7`: `A00` int 0/1 ▶ `false`/`true` (others skipped); `A01` string; `A02` nullable string; `A03` UUID ▶ 16 bytes big-endian ▶ Base64url NO_PADDING|NO_WRAP (invalid UUID dropped, logged); `A04` bytes ▶ Base64url; `A05`/`A06` bytes ▶ percent-encoding of everything but `[A-Za-z0-9-._~]` (`X/NGW.A00`), key added to the raw set. Byte parameters: `authkey`, `e_*`, `client_capabilities`, `client_start_message`, `auth_response`, `encrypted_verifier_data` are Base64url; `id`, `backup_token`, `foa_backup_token`, `wipe_token` are percent-encoded; `expid` is a UUID as 16 bytes ▶ Base64url (`found`).

Non-`v.whatsapp.net` traffic in the flow: silent-auth carrier GET over a bound cellular `Network` (`HttpURLConnection`, redirects not followed, connect 15000 ms / read 30000 ms, header `X-FB-Request-Analytics-Tags`); the `verify_pn` IQ over the chat connection (section 7.3); `w:mex` operations after login. `Libs/*.so` holds no plaintext `/v2/*` path because `libwhatsapp.so` keeps endpoint strings in an AES-encrypted table (section 13.5).

---

## 4. Endpoint catalog

Base `https://v.whatsapp.net`; every registration call is `POST` with the envelope of 3.4 unless stated. "Bridge" is the obfuscated static method of `KotlinRegistrationBridge` (name from its log tag). Flags are the `NJz` pair `(attestation, retryable)`. Paths decode from `X/Now` (XOR `0x12`), aliases `X/NKx`; the Business table `X/GB7` is identical. All rows `found`; the purpose column is `inferred` from names.

| Endpoint | Bridge (log name) | Facade / QPL name | Flags | Purpose | When called | Request summary | Response summary |
|----------|-------------------|-------------------|-------|---------|-------------|-----------------|------------------|
| `/v2/exist` | `A0A` performSameDeviceCheck | `reg_http_check_if_exists`, `O52.A0p`, `CheckIfReinstalledTask` | T/T | number check, "same device" / re-install check, eligibility of all methods | after number entry; also `BanAppealExistRequester` (`context=ban_appeal`) | cc, in, lg, lc, ids, token, id, backup_token, foa_backup_token, client_capabilities, advertising_id, key bundle, ~40 extras | status ok/fail + ~90 keys (6.1) |
| `/v2/code` | `A08` generateAuthCode | `reg_http_request_code`, `RequestCodeRepository` | T/T | request an OTP / start a method | after method picked, resend | cc, in, lg, ids, token, method, context, flash booleans, client_start_message, extras | status sent/attached/ok/fail, wait/length/cli fields (6.2) |
| `/v2/register` | `A07` registerPhoneNumber | `reg_http_verify_code`, `VerifyCodeRepository`; `O52.A0r`/`A0s` | T/T | submit OTP / token / assertion; creates the account session; security-code paths | after code entry | cc, in, lg, ids, code, auth_response, context, method, key bundle, extras | status ok/fail + login, lid, flags (6.3) |
| `/v2/security` | `A0B` verifySecurityCode | `reg_http_verify_security_code`, `reg_http_reset_security_code` | T/T | 2FA PIN verify / reset | after reason `security_code` | cc, in, lg, ids, code, reset, wipe_token | status + guess_wait, wipe_* (6.4) |
| `/v2/challenge` | `A0F` challengeRequest | `reg_http_challenge_request` (`O52.A0n`, `ChallengeRepository`) | T/T | email challenge (`email_enter`, `email_verify`, `oauth_token`) | after reason `challenge` | ids + up to 4 UI pairs | status sent/fail/ok, challenge, retry_after |
| `/v2/consent` | `A06` makeConsentRequest, `A09` sendConsentResult | `reg_http_consent_request` (`O52.A0o`) | T/T | age (dob) / consent decision / PAA | after reason `consent*` | dob, security_code, supports_paa, consent_id, consent_decision, consent_version | status + consent_id, pending, paa_* (6.5) |
| `/v2/autoconf` | `A0E` makeAutoconfRequest | `reg_http_autoconf_request` (`X/MsK`) | T/T | server-started silent assertion (FeO2) | exist returned `server_start_message` | consent, client_capabilities (required) | status sent/fail, register_start_message, attribute_list |
| `/v2/autoconf_verifier` | `A0I` makeAutoconfVerifierRequest | `reg_http_autoconf_verifier_request` | T/T | autoconf verifier step | autoconf | encrypted_verifier_data | status ok/fail |
| `/v2/passkey_auth` | `A0J` passkeyAuth | `reg_http_passkey_auth_result` (`O52.A0q`) | T/T | discoverable-credential login | passkey sign-in | lg, context, credential | status ok/fail, credential_create, login, cred_token |
| `/v2/wfs` | `A0H` wfsAuth | `reg_http_wfs_auth` (`X/Ogr`) | T/**F** | WFAC / waffle auth (Meta SSO); machine id | WFAC flow | ids, id, backup_token | status ok, login, wa_ac_machine_id, lid |
| `/v2/reg_onboard_abprop` | `A0G` performABPropCheck | `reg_http_check_pre_chatd_ab_props` (`O52.A06`) | T/T | pre-chatd AB props / experiment config | before / at number entry | ids, rc, ab_hash, entrypoint | status ok, ab_key, ab_hash, exp_cfg, sim_check |
| `/v2/device_logout_send` | `A0D` sendAccountDefenceDeviceConfirmation | `reg_http_send_acct_defence_device_confirm` (`X/OhH`) | T/T | ask the old device to confirm | on `device_confirm_or_second_code` | token, advertising_id | status sent/ok/fail, reason |
| `/v2/device_logout_fetch` | `A0C` fetchAccountDefenceDeviceConfirmation | `reg_http_fetch_acct_defence_device_confirm` (`X/OhD`) | T/T | poll confirmation state | after send, on `retry_after` | token, advertising_id, mistyped, reason | status ok/fail, retry_after, login |
| `/v2/client_log` | `A03` sendClientFunnelLog | funnel logger | **F**/T | funnel telemetry | screen transitions | current_screen, previous_screen, action_taken | success/failure only |
| `/v2/pre_pn_client_log` | `A04` sendPrePNClientFunnelLog | `X/OuD` | **F**/T | pre-phone-number funnel telemetry | before number known | lg, lc, expid, access_session_id, event_name, screens | success/failure only |
| `/v2/invite_preview` | none (`X/NpY`, `X/OfY`) | via `Nz2.A03` | no row | group / org invite preview, **GET** | invite deep link | query `type` (`public_group` / `org` / `group_creation`), `code`, optional `expid` | status ok, group_subject, group_profile_pic_url / name, icon_url |
| `https://www.whatsapp.com/status.php?v=2` | none | `X/MKX` | n/a | server availability, **GET** | at start | none | JSON keys iterated |
| carrier URL from `/v2/code` (`uri` / `silent_auth_uri`) | none | `X/OvV`, `VerifySilentAuthRepository` | n/a | silent-auth carrier check, GET over cellular | silent_auth | none | `Location` redirect matched to the `/v2/register` pattern |

Notes (`found`):

- `/v2/exist` has two callers: the registration path (`RetryingHttpClient`, with retry and fronting) and `BanAppealExistRequester` (`X/15s.A03` directly, no retry or fronting, sends `ban_appeal_token`).
- The security PIN is verified either through `/v2/security` or through `/v2/register` with `security_code` / `reset` / `wipe_token` (`O52.A0r`/`A0s`); the selecting flag involves AB `0x6667` plus a caller flag (second flag unknown).
- Bridge method letters change per build (2.26.36.1: `verifySecurityCode` = `A0C`; 2.27.2.2: `A0B`); the log tags `KotlinRegistrationBridge/<name>` are the stable anchor.
- Per-endpoint QPL names are spread over `RequestCodeRepository`, `VerifyCodeRepository`, `X/MsK`, `X/Ogr`, `X/OhH`, `X/OhD`, `X/OuD`, `X/O52`, all gated by `O52.A0h`.
- `/v2/acverify_request` and `/v2/acverify` (2.26.36.1 table) are absent in 2.26.49.6 and 2.27.2.2; the successor addressing is `unknown`.

---

## 5. Request parameters per endpoint

Values are strings on the wire. Mandatory means required by the client builder (`found`); whether the server rejects an omitted field is `unknown`. `*` = conditional.

### 5.1 Assembly blocks (bridge helpers, `found`)

H-phone `A01(type,cc,in)` adds `cc`, `in` (skipped for identity type `WA_TWO_FA_CONTACT_POINT`); H-phone3 `A02(cc,in,lg)` adds `cc`, `in`, `lg`; H-ids `A0R` adds `lc`, `fdid`, `expid`, `access_session_id` (`lg` precedes it); H-tokens `A0S` adds `id`, `backup_token` (percent-encoded bytes); H-login `A0Q` adds `login`, `type` (only when the identity enum is non-null); H-keys `NrP.A00` adds the key bundle (5.4; failure logs `e2e keys not available`, the request is still sent); H-extras `Nw7.A06` adds every extras entry percent-encoded, applied last, overwriting duplicates.

### 5.2 Order and extras per endpoint
| Endpoint | Bridge-level order | Extras keys (facade) | Tier |
|----------|--------------------|----------------------|------|
| `/v2/exist` | H-phone, `lg`, H-ids, H-tokens, `foa_backup_token`*, `client_capabilities`*, `advertising_id`*, H-login, H-keys, H-extras | `token`, `context`*, `tmobile_exp`*, `mistyped`, `offline_ab`*, `client_metrics`, `read_phone_permission_granted`*, `sim_state`*, `sim_status`*, `nta_registration`*/`nta_nonce`*, `backup_token_error/source`, `feo2_query_status`, `is_foa_fdid_app_installed`, `push_token`*, `device_name`, `network_operator_name`, `sim_operator_name`, `gpia`*, `recaptcha`*, `cred_token`*, `tos_version`*, `entrypoint`*, `old_phone_number`*, `language_selector_*`, device block (5.5) | found |
| `/v2/code` | `cc`,`in`,`lg` (direct), H-ids, H-tokens, `token` (required), `method` (required), `context`*, for PHONE type: `clicked_education_link`, `manage_call_permission`, `call_log_permission`, `client_start_message`*, `advertising_id`*, H-login, H-keys, H-extras | `mistyped`*, `reason`, `hasav`*, `client_metrics`, `mcc`,`mnc`,`sim_mcc`,`sim_mnc`, `education_screen_displayed`, `prefer_sms_over_flash`, `push_code`*, `sim_status`*, `old_phone_number`*, `feo2_query_status`, `recaptcha`*, `gpia`*, device block | found |
| `/v2/register` | H-phone, `lg`, H-ids, H-tokens, `code` (required), `auth_response`*, `context`*, `method`*, `advertising_id`*, H-login, H-keys, H-extras | `mistyped`*, `vname`*, `client_metrics`, `entered`, mcc/mnc block, `network_operator_name`, `sim_operator_name`, `has_play_store`, `passkey_login_status`, `old_phone_number`*, `device_ram`, `first_api_level`, `gpia`*, `recaptcha`*, `tos_version`*, `entrypoint`*, `cred_token`*, `security_code`* (via `O52.A0s`), `reset` / `wipe_token` (via `O52.A0r`; `reset` only if AB `0x6667`) | found |
| `/v2/security` | H-phone3, H-ids, H-tokens, `code`*, `reset`, `wipe_token`*, `advertising_id`*, H-keys, H-extras (no H-login) | caller map | found |
| `/v2/consent` (request) | H-phone, `lg`, H-ids, H-tokens, `dob`* (non-blank), `security_code`*, `advertising_id`*, `context`, `supports_paa`="1"*, H-login, H-keys, H-extras | `tos_version`*, `rc`, `age_lower_bound`*, `entrypoint`*, `cred_token`* | found |
| `/v2/consent` (result) | as above with `context`, `consent_id`, `consent_decision`, `consent_version` (decimal), `security_code`*, `advertising_id`* | as above | found |
| `/v2/autoconf` | H-phone3, H-ids, H-tokens, `consent`, `client_capabilities` (required), H-keys, H-extras | none | found |
| `/v2/autoconf_verifier` | H-phone3, H-ids, H-tokens, `encrypted_verifier_data`, H-keys | none | found |
| `/v2/challenge` | H-phone3, H-ids (no H-tokens), H-keys, H-extras | up to 4 name/value pairs (names not traced), `rc`, `entrypoint`* | found / unknown (pair names) |
| `/v2/passkey_auth` | `lg`, H-ids, `context`, H-keys (no cc/in/id/backup_token) | `credential` | found |
| `/v2/wfs` | H-phone3, H-ids, H-tokens, H-keys, H-extras | none | found |
| `/v2/reg_onboard_abprop` | H-phone3, H-ids (no H-tokens), H-keys, H-extras | `rc`, `ab_hash`*, `entrypoint`* | found |
| `/v2/device_logout_send` / `_fetch` | H-phone3, H-ids, H-tokens, `token`, `advertising_id`*, H-keys, H-extras | fetch: `mistyped`, `reason` | found |
| `/v2/client_log` | `cc`*, `in`*, `lg`, H-ids, H-tokens, H-keys, `current_screen`, `previous_screen`, `action_taken` | `action_taken` | found |
| `/v2/pre_pn_client_log` | `lg`, `lc`, `expid`, `access_session_id`, `current_screen`, `previous_screen`, `action_taken`, `event_name`* (no cc/in, fdid, id, key bundle) | `event_name` | found |
| `/v2/invite_preview` (GET) | query `type`, `code` (pref `invite_code_from_referrer`), `expid`* (Base64url UUID, only from `X/NpY`) | | found |

### 5.3 Core parameters
| Name | Type / encoding | Mandatory | Source / derivation | Tier |
|------|-----------------|-----------|---------------------|------|
| `cc` | string | yes (not for contact-point identity) | `Nf2.A00` from phone entry | found |
| `in` | string, national number | yes (same rule) | `Nf2.A01`; also an input of `token` | found |
| `lg` | string | yes | `O52.A0I` ▶ `0Es.A0C()` app language, regex-validated | found |
| `lc` | string | yes | `O52.A0J` ▶ `0Es.A0B()` `Locale.getCountry()`, invalid ▶ `ZZ` | found |
| `fdid` | UUID text | yes (not pre_pn log) | pref `phoneid_id` via `X/1d3` (random UUID on first read) | found |
| `fid` (extra) | `phoneyid_id` + `\|` + timestamp | if object present | `X/Jar.B46()`, prefs `phoneyid_id`, `phoneyid_timestamp` | found |
| `expid` | UUID ▶ 16 B big-endian ▶ Base64url | yes | pref `perf_device_id`: `UUID.nameUUIDFromBytes(ANDROID_ID)` else random (`X/0x8.A03`); persisted, not per request | found |
| `access_session_id` | UUID ▶ Base64url | only if non-null | `X/0v5.A02()` random UUID, reset by `resetSessionId` | found |
| `id` | bytes, percent-encoded | where H-tokens | per-number 20-byte recovery token in file `rc2` (`getFilesDir()`), AES-wrapped; generated by `00P.A0I()` (`KeyGenerator` 160 bit), `O52.A0x` | found |
| `backup_token` | bytes, percent-encoded | where H-tokens | prefs `0DE.A0u()`; generated 20 B if absent, stored `0DE.A0p` | found |
| `foa_backup_token` | percent bytes | exist, if non-null | repository layer; source class unknown | found / unknown |
| `client_capabilities` | Base64url bytes | exist*, autoconf (required) | FeO2 provider `X/Nv5.A01`; opaque blob | found / unknown (structure) |
| `client_start_message` | Base64url bytes | code, method `autoconf` | `Nv5.A03(serverStartMessage)`; opaque | found |
| `auth_response` | Base64url bytes | register, autoconf verify | `Nv5.A02(authChallenge)`; opaque | found |
| `encrypted_verifier_data` | Base64url bytes | autoconf_verifier | `$verifier` blob; origin unknown | found / unknown |
| `advertising_id` | string | optional | `O52.A0t`: alternate provider if `NKR.A00`, else GAID unless the region of `cc` is `eu` (then omitted) | found |
| `login`, `type` | string, int (`N3i`: PHONE 0, WA_TWO_FA_CONTACT_POINT 1) | optional | `$twoFaLoginKey`, `$userType` | found |
| `token` | Base64 NO_WRAP of an HMAC-SHA1 | code (required), exist (extras), device_logout_* | section 8.4 | found |
| `method` | string | code required, register optional | code: `sms`, `voice`, `flash`, `wa_old`, `autoconf`, `email_otp`, `send_sms`, `acc_tr`; register: `email_otp`, `send_sms`, `password`, `silent_auth`, `recaptcha`, `oauth_email`, `voice`, `flash`, `sms`, `passkey`, `discoverable_credential`, `acc_tr`, `silent_auth_ts_43`, `autoconf` | found |
| `context` | string | conditional | `invite_registration` (pref `server_invite_otp`, AB `0x5100` on register), `unban_registration` (pref `unban_otp`, flag `NKR.A02`), `web_registration` (pref `web_registration_otp`, AB `0x4c20`), `poll_2fa`, `sim_binding` (`O52.A0d`); `ban_appeal` only from `BanAppealExistRequester`; consent / passkey pass their own | found |
| `code` | string | register required | OTP digits; for `password` the encrypted password (`O52.A0L`; cipher unknown); flash: digits from the caller number; silent_auth: Base64 of the final `Location` | found / unknown (cipher) |
| `reset`, `wipe_token`, `security_code` | strings / percent bytes | 2FA paths | server-issued `wipe_token`; PIN | found |
| `dob`, `supports_paa`, `consent_id`, `consent_decision`, `consent_version`, `age_lower_bound` | string / decimal | consent | UI; `dob` format unknown | found |
| `clicked_education_link`, `manage_call_permission`, `call_log_permission` | `true` / `false` | code, PHONE only | flash UI and permission state (int 2 omitted) | found |
| `credential` | passkey assertion string | passkey_auth | `O52.A0q`; format unknown | found / unknown |
| `current_screen`, `previous_screen`, `action_taken`, `event_name` | string | log endpoints | funnel logger | found |

### 5.4 Signal key bundle (`NrP.A00`, appended wherever H-keys applies)

All values are public material plus one signature; no private key and no one-time prekey is uploaded.

| Param | Encoding | Source | Condition | Tier |
|-------|----------|--------|-----------|------|
| `authkey` | Base64url | `18W.A0E()` AuthKeyStore client static key pair component (same bytes as `18W.A0H()`): the chatd Noise static public key | always (throws `AuthKeyStore/failed to get client static key pair` if absent) | found / inferred (role) |
| `e_ident` | Base64url | `0c1.A0q()` libsignal identity public key, Curve25519, 32 bytes | always | found |
| `e_keytype` | Base64url of `{0x05}` (wire `BQ`) | constant `EJD` | always | found |
| `e_regid` | Base64url | `0c1.A0r()` registration id, 4 bytes | always | found |
| `e_skey_id` / `e_skey_val` / `e_skey_sig` | Base64url | `0c1.A0X()` signed prekey (`Dut.A01/A00/A02`): 3-byte id, 32-byte public, XEdDSA signature (64 bytes); a null signature aborts the bundle (`signedPreKey signature is null`) | always | found; algorithm `inferred` from the native names |
| `e_pq_last_resort_id` / `_val` / `_sig` | Base64url | `EJD.A00()` post-quantum last-resort prekey (`NhT` from `0fL`) | AB `0x859e` on and all three present | found / inferred (semantics) |

Local storage of the same material: `axolotl.db` (`identities`, `signed_prekeys`, `prekeys`, `kyber_prekeys`, per 2.26.36.1, not re-checked), see [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md).

### 5.5 Device, SIM and environment extras (`X/O52`)
| Param | Value / derivation | Gate | Endpoints | Tier |
|-------|--------------------|------|-----------|------|
| `mistyped` | pref `RegisterPhone.mistyped_state` | non-null | exist, code, register, fetch | found |
| `client_metrics` | JSON `{"attempts":N,"app_campaign_download_source":S?}` (`X/NYG.A02`); `was_activated_from_stub` in the `offline_ab` JSON | always | exist, code, register, security | found |
| `mcc`, `mnc`, `sim_mcc`, `sim_mnc` | `TelephonyManager` operator strings, mnc `%03d`, default `000` | telephony | code, register | found |
| `network_operator_name`, `sim_operator_name`, `device_name` (`Build.DEVICE`), `has_play_store` | strings / bool | always | exist, register | found |
| `read_phone_permission_granted`, `sim_state` | `"1"`, `getSimState()` | `READ_PHONE_STATE` granted | exist | found |
| `sim_status` | pref `pref_cached_sim_status`, else `not sent` | | exist, code, register | found |
| `simnum`, `hasinrc`, `pid`, `rc`, `network_radio_type` | `"1"`/`"0"` whether the device number is readable (the number is not sent); whether file `rc2` exists; `Process.myPid()`; release-channel enum; network type int | always | exist, code, register, security | found |
| `sim_type`, `airplane_mode_type`, `cellular_strength`, `roaming_type` | int strings | AB `0x1153` (strength: API >= 28) | exist, code, register | found |
| runtime-obfuscated `Settings.Global` param | decimal of a global setting whose name is decoded at runtime | AB `0x1f3f` | exist, code, register | found / unknown (name) |
| `device_ram`, `first_api_level` | GiB `DecimalFormat("#.##")`; first API level | always | exist, code, register, security | found |
| `entrypoint`, `tos_version`, `rc` | `create_paa` / `suma`; `"5"` if ToS accepted; release channel | conditional | various | found |
| `push_token`, `push_code` | pref `c2dm_reg_id` (FCM); pref `registration_push_notif_code` | non-empty | exist; code | found |
| `gpia` | integrity token (`X/NpW`, use-case enum `N4U`) | AB `0xea9` | exist, code, register, security | found / inferred (Play Integrity) |
| `cred_token` | credential store `O1n` keyed by `cc\|\|in` | AB `0x63dd` | exist, code, register, security, consent | found |
| `recaptcha` | token from `VoipRecaptchaClientHandler` | non-empty | exist, code, register | found |
| `old_phone_number` | previous `cc\|\|in` (change number) | flag | exist, code, register | found |
| `backup_token_error`, `backup_token_source`, `feo2_query_status`, `is_foa_fdid_app_installed`, `tmobile_exp`, `offline_ab`, `nta_registration`, `nta_nonce`, `language_selector_*` | prefs / JSON | conditional | exist | found |
| `vname` | Base64url of the verified-name certificate protobuf | present (Business in practice; strings in both trees) | register, security | found |
| native extras | `Map<String,byte[]>` from `JniBridge.jvidispatchOOO(0x10)` after `jvidispatchIOO(7)` (`O52.A0W`); keys unknown | always | exist, code, register, consent, security | found / unknown (keys) |

Other literals present in `KotlinRegistrationBridge` / `X/O52` without a traced call site: Business and co-existence (`coex_products`, `coex_usecase`, `is_eu_smb`, `is_meta_verified`), web and invite (`web_registration`, `web_registration_otp`, `invite_registration`, `server_invite_otp`, `server_invite_otp_consumed`, `unban_otp`, `unban_registration`), telemetry (`source`, `exist_entrypoint`, `request_source`, `language_selector_time_spent`, `language_selector_clicked_count`), and fraud / reinstall literals (`rc2`, `jest_e2e`, `suma`, `eu`) whose meaning is `unknown`. A 2.26.36.1 inventory counted 43 builder params plus the telephony map; the minimal set per endpoint is `unknown` (needs a capture).

### 5.6 Example request shapes (placeholders only)

```
POST https://v.whatsapp.net/v2/exist            (Tigon, traffic label "registration")
User-Agent: WhatsApp/2.27.2.2 Android/<rel> Device/<mfr>-<model>
Content-Type: application/x-www-form-urlencoded
Authorization: <b64 DER cert chain of the Keystore attestation key>
body:  ENC=<b64url( ephPub32 || AES-GCM(key = X25519(ephPriv, serverStaticPub), plaintext = query) )>&H=<b64url sig over the ENC string>
  plaintext query = cc=<cc>&in=<number>&lg=<lang>&lc=<country>&fdid=<uuid>&expid=<b64url16>&access_session_id=<b64url16>
        &id=<%XX>&backup_token=<%XX>&token=<b64>&authkey=<..>&e_ident=<..>&e_keytype=BQ&e_regid=<..>&e_skey_id=<..>
        &e_skey_val=<..>&e_skey_sig=<..>&<extras>

/v2/code      plaintext: cc, in, lg, lc, fdid, expid, [access_session_id], id, backup_token, token=<b64>, method=<sms|voice|flash|...>, [context], <key bundle>, <extras>
/v2/register  plaintext: cc, in, lg, lc, ..., code=<otp>, [method], [auth_response], <key bundle>, <extras>
/v2/security  plaintext: cc, in, lg, ..., code=<pin> | reset=<mode>&wipe_token=<%XX>
```

---

## 6. Responses per endpoint

### 6.0 Common handling
| Aspect | Behaviour | Tier |
|--------|-----------|------|
| Container | JSON object; `status` and `reason` are strings on every call (`autoconf*` read `reason` as int via `optInt`; `reg_onboard_abprop` has no reason) | found |
| `status` values | `/v2/exist` ok, fail (other ▶ log `unknown-exist-status`, failure int 17); `/v2/code` sent ▶ YES, attached ▶ YES_WITH_CODE, ok ▶ OK, fail ▶ reason switch, other ▶ ERROR_UNSPECIFIED; `/v2/register` ok ▶ 0, fail ▶ reason switch, else int 2; `/v2/security` ok ▶ `N56.OK`; `/v2/consent` ok ▶ 0; `/v2/challenge` fail 0, ok 1, sent 2; `/v2/autoconf` sent 1, fail 0; `/v2/autoconf_verifier` ok 1, fail 0; `/v2/passkey_auth` ok 1, fail 0; `/v2/wfs` and `/v2/reg_onboard_abprop` ok only; `/v2/device_logout_send` sent 1, ok 2, fail+reason 10..14; `/v2/device_logout_fetch` ok 1, fail+reason 10..13; `/v2/invite_preview` ok + non-empty `group_subject` | found |
| Absent strings | status `verified` and key `new_jid` do not occur in the Kotlin bridge (`verified` does occur in the native parser); the account id arrives as `login` (+ `lid`) | found (absence) |
| Wait unit | `*_wait` and `retry_after` are strings parsed with `X/O4x.A02(String,default)`; `VerifyPhoneNumber.A0X` multiplies by 1000 (seconds on the wire, `inferred`); parse failure logs `time-not-int` and uses 60000 ms | found / inferred |
| Nested objects | `version_upgrade` (valid only with `btn_primary_text` and `btn_primary_url`; keys `title`, `body`, `hide_date`) ▶ forced-update dialog (`X/Njw`, `A14`); `custom_block_screen` (`title`, `body`, `btn_primary_text/url`, `btn_secondary_text/url`) ▶ `CustomRegistrationBlockActivity` (`ML3.A07`) | found |
| Violation info `X/OBf` | `violation_type`, `violated_policy`, `violation_reason`, appeal / idv token, source int, `is_eu_smb`; `appeal_token` is assembled in `KotlinRegistrationBridge.A0M` from `idv_token`, `violation_type`, `violated_policy`, `is_eu_smb` (output format unknown) | found / unknown |

### 6.1 `/v2/exist` ▶ `X/Nr5` (ExistResult), parser `A0A`
| Key (type) | Meaning (inferred unless a UI handle gives it) | Client reaction / pref | Tier |
|------------|-----------------------------------------------|------------------------|------|
| `status`, `reason` | ok / fail + reason (6.6) | fail: `Mz4` logs `exist: Failure reason:`, shows block / version dialogs | found |
| `login` | account id for the contact-point identity | | found |
| `cert` (object) | same-device certificate | `same-device-check/has-cert/`, stored | found / inferred |
| `first_party_migration_initiated`, `fpm_initiated_cross_platform` (bool) | account migration flags | `SuccessfulRegistrationStateUtils` | found |
| `is_device_trusted` (bool) | trusted device | `pref_is_device_trusted` | found |
| `retry_after`, `sms_wait`, `voice_wait`, `wa_old_wait`, `email_otp_wait`, `send_sms_wait`, `silent_auth_wait`, `flash_wait` | per-method resend waits | `Nvz` wait prefs (`pref_<m>_wait_time`), timers | found |
| `sms_length`, `voice_length`, `wa_old_length`, `email_otp_length` (int) | expected code length | `registration_sms_code_length`, `registration_voice_code_length` | found |
| `server_time` (long), `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait` (long), `min_poll` (long) | 2FA reset / wipe timing | `registration_wipe_*` prefs | found |
| `passkey_auth_challenge`, `passkey_credential` | WebAuthn challenge / credential options | `PasskeyUseCase` | found |
| `first_dbs_eligible` (bool), `link_choice` (int), `num_visible_dbs_methods` (int) | "verify another way" sheet; re-registration link choice | `pref_num_visible_dbs_methods`, `RegLinkChoiceActivity` | found / inferred |
| `password_eligible` (nullable int), `need_chat_restore_pn_verify` (int) | password method; restore verification | `pref_password_eligible` | found |
| `flash_type` (int) | flash version V1 / V2 | `pref_flash_type` | found |
| `server_start_message`, `autoconf_type`, `autoconf_cf_type` (int) | autoconf start | `pref_server_start_message`, `autoconf_cf_type` | found |
| `email` | masked recovery email | email-OTP screen | found |
| `in_app_ban_appeal` (int) | ==1 opens in-app ban appeal | `userban` flow | found / inferred |
| `wa_old_eligible`, `wa_old_device_name`, `email_otp_eligible`, `silent_auth_eligible`, `silent_auth_ts_43_eligible`, `acc_tr_eligible`, `send_sms_eligible` (ints) | per-method eligibility | `O3d` prefs (`pref_wa_old_eligible`, `pref_email_otp_eligibility`, `pref_silent_auth_eligible`, ...) | found |
| `carrier_silent_auth_eligible` (int), `silent_auth_uri` | carrier silent auth | `pref_silent_auth_uri` | found |
| `cli_cc`, `cli_prefix`, `cli_match_length` | flash-call caller-id match data | `pref_cli_*` | found |
| `pending`, `consent_id` (int), `consent_version` (int), `appeal_token`, `age_source`, `jurisdiction` | consent / age gating | `NlO` handler | found |
| `lid_blocklist` (bool), `lid`, `paa_role` (int), `paa_pending`, `coex_products`, `coex_usecase`, `source_acct` (int) | LID, parent-managed account, coexistence | | found |
| `second_factor_methods`, `fallback_methods`, `recommended_method` (arrays), `verify_pn_device` (int) | 2FA fallback, method order, SIM-bound number | `pref_second_factor_methods`, `pref_recommended_methods`, `pref_verify_pn_device` | found |
| `violation_type`, `violated_policy`, `violation_reason`, `is_eu_smb`, `version_upgrade`, `custom_block_screen` | ban / update screens | | found |

Exist status int (UI enum, not `Nok`) handled in `Mxp.A4r(Nf2, Nr5, int status, long)`, Business twin `X/FOv`; ints `found`, names `inferred` from branch log tags: 1 reinstalled (verified, skip to name / home); 2 `phoneNumberRefusedMessage` (branch not re-read); 3, 4 connectivity / unspecified error; 5 `blocked` (S10 + ban appeal, or underage-ban dialog); 6, 7, 8 number too long / too short / bad format; 9 `temporarily-unavailable` (dialog + `REGISTRATION_RETRY` alarm); 11 `too-recent` (dialog with wait + alarm); 12 `old-version` (update dialog); 14, 15 `bad-token`, `invalid-skey`; 16 `onStatusNeedsTwoFa` (`secondFactorMethodCount=N`, S18 + `VerifyTwoFactorAuth` or dynamic 2FA); 19, 20 `onStatusNeedsAccountDefenceVerification` flow type 2 / 1 (S13 second code / S14 device confirmation); 22 `wamsys initialization fails`; 23, 25 contact strings stored and consent / age / primary-linking routing (which reason maps to which: unknown); Business only: `limited-release` dialog.

### 6.2 `/v2/code` ▶ `X/OBg` (RequestCodeResult), parser `A08`
| Key (type) | Meaning | Client reaction | Tier |
|------------|---------|-----------------|------|
| `status`, `reason` | enum `X/N3M` (31 values) | 6.7a | found |
| `login`, `retry_after`, `length` (int), `code` | account id; wait; code length; `code` in status `attached` (auto-fill, `YES_WITH_CODE`) | | found |
| `sms_wait`, `voice_wait`, `wa_old_wait`, `flash_wait`, `silent_auth_wait`, `send_sms_wait`, `email_otp_wait` | per-method waits; a null or `"-1"` wait removes that method token from the local list (`RequestCodeRepository.A00`) | timers | found |
| `param`, `cli_filter`, `cli_cc`, `cli_prefix`, `cli_match_length`, `flash_timeout`, `notify_after` | flash match data and timeouts; bad-parameter name | `X/NnQ.A01`, flash V1/V2 | found |
| `wipe_token`, `wipe_wait`, `reset_method`, `wipe_type`, `auth_challenge`, `passkey_auth_challenge`, `passkey_credential`, `aux_attributes`, `image_blob`, `audio_blob` | 2FA wipe, challenge material, media blobs (use unknown) | | found / unknown |
| `autoconf_type` (int), `email_otp_eligible` (int), `email`, `send_sms_number`, `uri`, `code_list`, `ts_43_cred`, `ts_43_nonce` | autoconf, email OTP, MO-SMS number, silent-auth URI, account-transfer OTP list, TS.43 inputs | | found |
| `first_party_migration_initiated`, `fpm_initiated_cross_platform`, `lid_blocklist`, `lid`, `next_method`, `second_factor_methods`, `fallback_methods`, `recommended_method`, `num_visible_dbs_methods`, `violation_type`, `violated_policy`, `is_eu_smb`, `appeal_token`, `version_upgrade`, `custom_block_screen` | as in 6.1 | | found |

### 6.3 `/v2/register` ▶ `X/NyA` (VerifyCodeResult), parser `A07`
| Key | Meaning | Client reaction | Tier |
|-----|---------|-----------------|------|
| `status`, `reason`; flag `next_method_required` (= fail and reason `next_method_required`) | result int 0..22 (6.7b) | | found |
| `login`, `lid` | account identity (phone JID user and LID) | `Nwq.A00/A01` (`SuccessfulRegistrationStateUtils/lid-lifecycle source=verify`) | found |
| `cert` | verified-name / same-device certificate | stored | found / inferred |
| `sim_binding_warning` (int) | SIM-binding warning | `SimBindingWarningActivity` | found / inferred |
| `retry_after`, `guess_wait`, `server_time`, `min_poll`, `wipe_expiry_time`, `wipe_wait`, `wipe_type`, `wipe_token`, `reset_method` | lockout and 2FA reset timing | `registration_wipe_*` | found |
| `security_code_set` (bool), `secure_verifier` (bool), `wa_ac_machine_id`, `password_manager`, `passkey_credential`, `passkey_aaguid` | account protection state | | found |
| `autoconf_type`, `sms_length`, `voice_length`, `sms_wait`, `voice_wait`, `flash_wait`, `need_chat_restore_pn_verify`, `edge_routing_info`, `ent_access_token`, `ent_canonical_fbid` | waits, lengths, edge routing, enterprise tokens (use of the last two unknown) | | found / unknown |
| `second_factor_methods`, `fallback_methods`, `is_device_trusted`, `pending`, `consent_id`, `consent_version`, `appeal_token`, `age_source`, `jurisdiction`, `coex_products`, `coex_usecase`, `paa_role`, `paa_pending`, `lid_blocklist`, `first_party_migration_initiated`, `fpm_initiated_cross_platform`, violation keys, `version_upgrade`, `custom_block_screen` | as above | | found |

### 6.4 `/v2/security` ▶ `X/NVo`, parser `A0B`

Keys: `status`, `reason`, `login`, `guess_wait`, `server_time`, `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait`, `wipe_expiry_time`, `min_poll`, `security_code_set`, fpm flags, `pending`, `consent_id`, `consent_version`, `appeal_token`, `age_source`, `jurisdiction`, `wa_ac_machine_id`, `passkey_credential`, `lid_blocklist`, `paa_*`, `lid`, `coex_*`, violation keys, `version_upgrade`, `custom_block_screen` (`found`). Result enum `X/N56`: OK (stable name `verified`) ▶ PIN accepted, proceed like register-verified; FAIL_INCORRECT, FAIL_MISMATCH, FAIL_TOO_MANY_GUESSES / FAIL_GUESSED_TOO_FAST (countdown from `guess_wait`), FAIL_RESET_TOO_SOON, FAIL_STALE, FAIL_TEMPORARILY_UNAVAILABLE, FAIL_BLOCKED, FAIL_CONSENT_PENDING, FAIL_CONSENT_PRIMARY_LINKING_ALREADY_REGISTERED, other ▶ ERROR_UNSPECIFIED (`found`).

### 6.5 Small endpoints
| Endpoint | Keys | Client reaction | Tier |
|----------|------|-----------------|------|
| `/v2/consent` (`NVl`) | `status`, `reason`, `login`, fpm flags, `pending` (literal `parent_verification`), `retry_after`, `consent_id`, `consent_version`, `lid`, `appeal_token`, `age_source`, `jurisdiction`, `paa_link_token`, `lid_blocklist`, `paa_role`, `paa_pending`, `url` (parental-consent prefix `https://whatsapp.com/parent_consent/`) | status 0 continues the pending flow | found |
| `/v2/device_logout_fetch` | `status`, `reason` (`not_allowed`, `security_code`, `temporarily_unavailable`, `incorrect`), `login`, fpm flags, `retry_after`, `lid` | ok ▶ device confirmed, proceed | found / inferred |
| `/v2/device_logout_send` | `status` (`sent`, `ok`, `fail`), `reason` (`too_recent`, `not_allowed`, `security_code`, `too_many`, `temporarily_unavailable`), `login`, `retry_after`, `lid` (no fpm flags) | sent / ok ▶ client polls fetch on the `retry_after` schedule | found |
| `/v2/autoconf` | `status` (`sent`/`fail`), `reason` (int), `register_start_message`, `attribute_list`, `version_upgrade`, `custom_block_screen` | `AutoconfUseCase/onAutoconfCodeSent` | found |
| `/v2/autoconf_verifier` | `status`, `reason` (int), `version_upgrade`, `custom_block_screen` | pref `pref_autoconf_secure_verifier` | found |
| `/v2/challenge` | `status`, `login`, `challenge`, `retry_after` | recaptcha / email challenge continues | found |
| `/v2/reg_onboard_abprop` | `status`, `ab_key`, `ab_hash`, `exp_cfg`, `sim_check` (int), `retry_after` (long) | persists AB data; `sim_check==1` ▶ SIM check (`needSimCheck`) | found |
| `/v2/wfs` | `status`, `login`, `wa_ac_machine_id`, `reason`, `lid` | login without code | found / inferred |
| `/v2/passkey_auth` | `status`, `reason` (`temporarily_unavailable` 0, `disabled` 2, else -1), `credential_create`, `login`, `cred_token` | passkey login / create | found |
| `/v2/client_log`, `/v2/pre_pn_client_log` | body keys not read; result enum success / failure | none | found |
| `/v2/invite_preview` | `status`=`ok`, `group_subject`, `group_profile_pic_url`; org: `name`, `icon_url` | invite preview | found |

### 6.6 `reason` vocabulary (`X/Nok`, Business `X/GAu`)

46 entries (code 35 unused) plus a second map `new`=1 / `existing`=2 for the response `type` key. `string = code` (`found`): incorrect 1, blocked 2, length_long 3, length_short 4, format_wrong 5, temporarily_unavailable 6, old_version 7, too_recent 8, too_many 9, next_method 10, too_many_guesses 11, bad_param 12, missing_param 13, provider_timeout 14, provider_unroutable 15, bad_token 16, too_many_all_methods 17, no_routes 18, mismatch 19, guessed_too_fast 20, missing 21, stale 22, security_code 23, invalid_skey 24, biz_not_allowed 25, limited_release 26, old_platform 27, reset_too_soon 28, flash_disabled 29, device_confirm_or_second_code 30, second_code 31, not_allowed 32, ab_server_error 33, code_checkpoint 34, send_sms 36, waiting_for_sms 37, consent 38, consent_underage_block 39, consent_impossible_age 40, consent_parent_block 41, challenge 42, challenge_email_start 43, consent_minor 44, app_store_age 45, consent_parent_linking_ineligible 46, consent_parent_linking_already_registered 47. Reason strings outside the map: `sms_required`, `next_method_required` (only `/v2/register`), `disabled` (only `/v2/passkey_auth`). HTTP-level codes are in 3.2. The UI status ints of `Mxp.A4r` (6.1) are a separate enum, not `Nok` codes. Meanings are `inferred` from names.

### 6.7 Result mappings and client reactions

**a. `/v2/code` fail reasons ▶ `X/N3M`** (`found`): bad_token ERROR_BAD_TOKEN; bad_param ERROR_BAD_PARAMETER; too_recent ERROR_TOO_RECENT; not_allowed ERROR_NOT_ALLOWED; device_confirm_or_second_code ERROR_DEVICE_CONFIRM_OR_SECOND_OTP; challenge ERROR_CHALLENGE; next_method ERROR_NEXT_METHOD; send_sms ERROR_SEND_SMS_TO_WA; old_version ERROR_OLD_VERSION; no_routes ERROR_NO_ROUTES; invalid_skey ERROR_INVALID_SKEY_SIGNATURE; second_code ERROR_SECOND_OTP; blocked ERROR_BLOCKED; too_many_guesses ERROR_TOO_MANY_GUESSES; security_code SECURITY_CODE; too_many_all_methods ERROR_TOO_MANY_ALL_METHODS; limited_release ERROR_LIMITED_RELEASE; too_many ERROR_TOO_MANY; waiting_for_sms ERROR_WAITING_FOR_SMS; flash_disabled ERROR_FLASH_CALL_DISABLED; missing_param ERROR_MISSING_PARAMETER; temporarily_unavailable ERROR_TEMPORARILY_UNAVAILABLE; provider_unroutable ERROR_PROVIDER_UNROUTABLE; provider_timeout ERROR_PROVIDER_TIMEOUT; format_wrong ERROR_FORMAT_WRONG; other ERROR_UNSPECIFIED. Handler `VerifyPhoneNumber.A4t(OBg, method)`:

Client reactions to these results (dialogs, countdowns from `retry_after`, method fallbacks, 2FA / account-defence / ban screens; handler `VerifyPhoneNumber.A4t(OBg, method)`) are tabulated by symptom in 10.1.

**b. `/v2/register` fail reasons ▶ result int (`X/NnM`, handler `VerifyPhoneNumber.A4s`)** (`found`): 0 OK; 1 init-failed; 2 ERROR_UNSPECIFIED; 3 CONNECTIVITY; 4 mismatch; 5 too_many_guesses; 6 guessed_too_fast; 7 missing; 8 stale; 9 temporarily_unavailable; 10 blocked; 11 security_code; 12 limited_release; 13 device_confirm_or_second_code; 14 second_code; 15 not_allowed; 16 consent; 17 format_wrong; 18 consent_parent_linking_already_registered; 19 incorrect; 20 reset_too_soon; 21 challenge (recaptcha); 22 sms_required.

Handler `VerifyPhoneNumber.A4s`: 0 hands `login`, `lid`, `type`, fpm flags and violation info to `A10` (route name / username stage); 21 replays the call after a recaptcha token; 16, 18 and 10 with an appeal token go to the consent / appeal handler `NlO.A01`; 22 requests an SMS OTP; flag `next_method_required` picks the next token of `fallback_methods`; 11 starts 2FA (stores `second_factor_methods`, `is_device_trusted`); 13 and 14 open `DeviceConfirmationRegistrationActivity`; other results use per-method error handlers (mismatch default wait 60000 ms). `found`.

**c. `/v2/exist` fail reasons ▶ int (`KotlinRegistrationBridge.A05`, domain `X/NGQ`)** (`found`): 1 incorrect, 2 blocked, 3 length_long, 4 length_short, 5 format_wrong, 6 temporarily_unavailable, 7 old_version, 8 bad_token, 9 invalid_skey, 10 security_code, 11 limited_release, 12 biz_not_allowed, 13 not_allowed, 14 device_confirm_or_second_code, 15 second_code, 16 consent, 17 UNKNOWN_REASON (default), 18 consent_parent_linking_already_registered.

**d. `/v2/consent` reason ▶ status (`X/NGP`)** (`found`): incorrect 5, blocked 6, mismatch 7, too_many_guesses 8, guessed_too_fast 9, temporarily_unavailable 10, security_code 11, consent 12, consent_underage_block 14, consent_impossible_age 15, consent_parent_block 16, old_version 17, consent_minor 18 (REQUIRES_PAA when `supports_paa` is set, else 14), consent_parent_linking_ineligible 19, `_already_registered` 20, bad_param / missing_param 4, other 2; 13 (YOUTH_REQUIRED) is never produced.

**e. Other**: `/v2/exist` ok ▶ `processExistResult` status 1 fills the eligibility prefs; a `pending` string ▶ "pendingFor"; register / consent with a non-empty appeal token ▶ `NlO`.

### 6.8 Consent, age gate and ban payloads

`found` (semantics inferred): `/v2/consent` parser `A0V` reads `consent_id`, `consent_version`, `age_source`, `parent_verification`, `jurisdiction`, `paa_link_token`; the request carries `consent`, `consent_decision`, `consent_id`, `consent_version`, `dob`, `supports_paa`. Age reasons in the `/v2/register` enum: `consent`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `consent_minor`, `app_store_age`, `consent_parent_linking_ineligible`, `consent_parent_linking_already_registered`. Parent-linked account fields `paa_role`, `paa_pending`, `paa_link_token`, `create_paa`, `supports_paa` ("PAA" expansion unknown; screen `RegisterAsDependentActivity`, 2.26.36.1). Age `w:mex` operations in 14.2. Ban / block payloads: `violation_type`, `violated_policy`, `violation_reason`, `appeal_token`, `in_app_ban_appeal`, `custom_block_screen`, `version_upgrade` (block screen `CustomRegistrationBlockActivity`; state machine in [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md)). Teen-side and sponsor-side consent after registration: [WA_TEEN_ACCOUNTS.md](WA_TEEN_ACCOUNTS.md).

---

## 7. Verification methods

`method` is the wire token in `/v2/code` and `/v2/register` and the key of the local wait maps. Token helpers `X/MJY.A1V..A1a` (sms, flash, voice, wa_old, send_sms, email_otp); `VerifyCodeRepository.A00` filters the `/v2/register` `method` through a 13-literal switch (`wa_old` is not in it; whether `method` is omitted for `wa_old` is `inferred`). Server-side delivery behaviour is `inferred` from parameter names.

### 7.1 Method inventory
| Token | Delivery channel | Request | Verify | Client-side extraction | Tier |
|-------|------------------|---------|--------|------------------------|------|
| `sms` | SMS to the SIM number | `/v2/code method=sms` | `/v2/register method=sms code=<6 digits>` | Play SMS Retriever receiver (`X/OEK`, `X/NnN`) or legacy `SMS_RECEIVED` receiver (`X/MLi`); the message is matched by a pattern of app name plus two 3-digit groups, code = group1+group2; `SMSRetrieverAppInactiveReceiver` when the app is dead | found |
| `voice` | automated call reading the code | `/v2/code method=voice` | `/v2/register method=voice code=` | none; user types digits (length pref `registration_voice_code_length`); optional reCAPTCHA pre-step (`VoipRecaptchaClientHandler`) | found |
| `flash` | silent incoming call; caller number carries the code | `/v2/code method=flash` + flash booleans; reply `cli_filter`, `cli_cc`, `cli_prefix`, `cli_match_length`, `flash_timeout` | `/v2/register method=flash code=<digits from caller number>` | V1: `PHONE_STATE` receiver `X/OEL` + call-log observer `X/MLr`, matcher `X/NnQ.A01(num, filter)`; V2: Play missed-call retriever (`X/Ns1`, `IncomingCallRetrieverRequest(cli_cc, cli_prefix, digit range x cli_match_length)`, user consent) | found; "code = trailing digits of the caller number" inferred |
| `wa_old` | code displayed on the already-registered old phone | `/v2/code method=wa_old`; old device fetches via MEX `GetWaOldResponse` (`X/K3x`, doc_id `25784374561179853`, in `assets/whatsapp-android-mex_client_persist_ids.json`) | `/v2/register code=<typed>` (wire `method` omitted: inferred) | user reads the code on the old phone | found / inferred |
| `email_otp` | OTP mailed to the recovery email (masked address from exist `email`) | `/v2/code method=email_otp` (reply `email_otp_wait`) | `/v2/register method=email_otp code=` or deep link into `VerifyEmail` | optional auto-verify with a Google ID token (`EmailVerificationUtils`, `GET_ACCOUNTS`) | found |
| `oauth_email` | Google ID token for the masked email, no code | token client-side | `/v2/register method=oauth_email` and/or `/v2/challenge` field `oauth_token` | `GoogleIdTokenUtils` (Credential Manager) | found |
| `send_sms` | mobile-originated SMS sent by the user to a WhatsApp number | `/v2/code method=send_sms` (reply `send_sms_number`, `code`, `send_sms_wait`) | `/v2/register method=send_sms code=""` (client polls) | none; `SendSmsToWa` composes the SMS (`sms_body` = localized text + SHA-1 hex digest, inputs unknown); `SEND_SMS` permission ▶ in-app send, else `ACTION_SENDTO smsto:` | found |
| `silent_auth` | carrier redirect check over cellular, no user code | `/v2/code method=silent_auth` (reply `uri`, `silent_auth_wait`) | `/v2/register method=silent_auth code=<Base64 of final Location>` | `SilentAuthProcessCellularBinding` + `VerifySilentAuthRepository` over a bound cellular `Network`; strings reference the `ipification` carrier API | found |
| `silent_auth_ts_43` | TS.43 digital credential from the SIM carrier | `/v2/code` reply `ts_43_cred`, `ts_43_nonce` | `/v2/register method=silent_auth_ts_43` with `vp_token` | Credential Manager (`requestTs43Credential`, `extractVpToken`) | found (param name inferred) |
| `acc_tr` | phone-to-phone account transfer | `/v2/code method=acc_tr` (reply `code_list`) | `/v2/register method=acc_tr`, polled every 5000 ms; old device approves via MEX `RegAccountTransferVerifyTokenMutation` (doc_id `7580940708621318`) | `AccountTransferManager` | found (attempt cap unknown) |
| `passkey` | WebAuthn assertion against `passkey_auth_challenge` | exist / code reply carries the challenge | `/v2/register method=passkey` (+ `passkey_login_status`) | Credential Manager, `PasskeyUseCase` / `PasskeyVerifier` | found |
| `discoverable_credential` | resident passkey, login without typing the number | `/v2/passkey_auth` (`credential`) | `/v2/register method=discoverable_credential` | `PasskeyUseCase.verifyChallengeDiscoverableCred` | found |
| `password` | account password (re-registration gate) | none | `/v2/register method=password code=<encrypted password>` (server key fetch `O52.A0L`; cipher unknown) | `VerifyCodeUseCase` | found / unknown (cipher) |
| `recaptcha` | challenge signal, not an OTP | | param `recaptcha` (token); result int 21 replays the call | `VoipRecaptchaClientHandler.A07` | found |
| `autoconf` | server-started silent assertion (FeO2) | `/v2/autoconf` ▶ `/v2/autoconf_verifier` | `/v2/register method=autoconf auth_response=` | `X/Nv5` typed contract (Query / Authenticate / Start) | found |
| push-delivered | FCM data message type `RegistrationVerification`, key `registration_code` | exist sends `push_token` (pref `c2dm_reg_id`) | echoed as `push_code` on `/v2/code`; no own method token | `X/OYW.BMd`, pref `registration_push_notif_code`, `GcmListenerService` | found |
| 2FA PIN | six-digit PIN set by the user | contact-point mode `type=1` + `login` for the reset mail | `/v2/security code=` or `/v2/register security_code=` | `VerifyTwoFactorAuth` | found |

The 2.26.41.6 server-driven sheet (`RequestServerDrivenOtpCodeBottomSheetFragment`) lists `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `password`, `passkey`, `send_sms`; `second_factor_methods` additionally carries `twofac_pin`, `oauth_email`, `wipe_full`, `wipe_offline` ([WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6). Whether 2.27.2.2 added a method beyond section 7.1 was not exhaustively checked (`unknown`).

### 7.2 Gating, eligibility and ordering

- Eligibility comes from `/v2/exist` (`*_eligible`, `*_wait`, `*_length`, `flash_type`, `recommended_method`, `fallback_methods`, `second_factor_methods`, `num_visible_dbs_methods`); prefs in `X/O3d` and `X/Nvz`. The server order is stored in `pref_reg_methods_order` and consumed first-eligible by `NlX.A01`; the list is cleared on success (`Nwq.A02`). `found`; the server-side gating logic is `inferred`.
- A per-method wait that is null or `"-1"` removes that token from the stored ordered list (not `silent_auth`); it is not a disabled flag (`RequestCodeRepository.A00`).
- Server-forced next step: `next_method`, `next_method_required` (code and register responses); client fallbacks after failure are steered by `flash_disabled`, `sms_required` (`inferred` from reasons).
- "Verify another way": `RequestServerDrivenOtpCodeBottomSheetFragment` (extras `EXTRA_*_RETRY_TIME`, `EXTRA_SHOULD_ENABLE_PASSKEY_FALLBACK`, ...) and `Dynamic2faMethodSelectionBottomSheet` (methods `sms`, `voice`, `flash`, `email_otp`).
- Request fields that shape method choice: `method`, `context`, `token`, `clicked_education_link`, `manage_call_permission`, `call_log_permission`, `client_start_message`, `advertising_id`, `prefer_sms_over_flash`, `education_screen_displayed`.
- Method-selection AB ids (decimal / hex; names `inferred`, defaults and served values unknown): 21677 `0x54ad` always-use SMS Retriever; 11185 `0x2bb1` / 11186 `0x2bb2` retriever restart / keep-after-kill; 21865 `0x5569` retriever-inactive notification; 18099 `0x46b3` flash V2; 8940 `0x22ec` flash progress bar; 20356 `0x4f84` hide verify-another-way on the flash screen; 16081 `0x3ed1` flash in chat-restore IQ; 41786 `0xa33a` flash ▶ voice fallback thresholds; 17445 `0x4425` MO-SMS registration; 20250 `0x4f1a` MO-SMS on the sheet; 26036 `0x65b4` send_sms wait fix; 6320 `0x18b0` silent auth force cellular; 16295 `0x3fa7` silent auth skip when cellular off; 22056 `0x5628` TS.43; 18562 `0x4882` / 22103 `0x5657` silent auth on the sheet; 25453 `0x636d` high-priority silent auth on number entry; 9810 `0x2652` remove silent-auth verification screen; 11092 `0x2b54` auto-verify email; 17577 `0x44a9` new ID-token flow; 19488 `0x4c20` web OTP auto-verify; 20736 `0x5100` invite OTP auto-verify; 16591 `0x40cf` early passkey client check; 25565 `0x63dd` discoverable-credential disable (also the `cred_token` gate; one flag or two is `unknown`); 5732 `0x1664` pre-reg 2FA redesign; 26215 `0x6667` use `/v2/register` for the security endpoint; 24763 `0x60bb` bypass WAMSYS for pre-chatd registration; 11505 `0x2cf1` / 23390 `0x5b5e` account transfer; 13141 `0x3355` second PN verification before restore; 18968 `0x4a18` verify while backgrounded; 12965 `0x32a5` obfuscated hardware fingerprint for registration. Values are served via `/v2/reg_onboard_abprop` (`ab_key`, `ab_hash`, `exp_cfg`). See [WA_AB_PROPS.md](WA_AB_PROPS.md).

### 7.3 Non-HTTP verification channel (`verify_pn` IQ)

`found`: `<iq xmlns="urn:xmpp:whatsapp:account" type="set"><verify_pn><method>{sms|voice|flash}</method><lg/><lc/></verify_pn></iq>` over the chat connection (`MessageClient`; pre-auth chatd Noise transport not traced), timeout code `0x1bc`; used for `code_verification_mode` 4 / 5 (backup-restore, chat-transfer second verification) and when `useEmailPNOtpIq`. Reply children `sms_wait_time`, `voice_wait_time`, `flash_wait_time`, `cli_filter`, `flash_timeout`; errors `IQErrorPNOTPTooMany`, `IQErrorPNOTPTooRecent`. Verify: `type="get"` `<verify_pn><code>..</code>`, reply `code_match`, `guess_wait_time`; errors `IQErrorPNOTPStale`. Related IQs: `confirm_email` (`context` onboarding / settings), account `<2fa>` get (`TwoFactorXmppMethods`).

### 7.4 2FA, passkey, account defence, account move
| Topic | Behaviour | Tier |
|-------|-----------|------|
| 2FA (registration lock) | reason `security_code` on code / register / exist ▶ `VerifyTwoFactorAuth`; `/v2/security` `code`; forgot-PIN reset uses `reset` + `wipe_token` after `wipe_wait` (`wipe_type` offline / full, `reset_method`); prefs `registration_wipe_*`; trusted-device checkbox prefs; dynamic 2FA via `second_factor_methods` (`N6H` values `twofac_pin`, `password`, `email_otp`, `oauth_email`, `sms`, `voice`, `flash`, `wipe_full`, `wipe_offline`) | found |
| Account defence (account move) | registering a number active on another phone: reasons `device_confirm_or_second_code` / `second_code` ▶ `DeviceConfirmationRegistrationActivity`: path A `/v2/device_logout_send` (`token`; log tag `device_confirm_send`, class `X/OhH`) then polling `/v2/device_logout_fetch`, a notice appears on the old phone; path B a second code over another channel through `/v2/code`, submitted via the same `code` / `security_code` field (no dedicated param, `inferred`); local prefs `AccountDefenceLocalDataRepository_prefs`; old-phone screens `OldDeviceMoveAccountNoticeActivity` (extra `server_token`), `OldDeviceMoveAccountConfirmationDialogFragment`, `OldDeviceSecureAccountActivity`, `OldDeviceSecureAccount2FaActivity` | found; wire bodies inferred |
| Pre-account information in `/v2/exist` | `email` (masked recovery email), `wa_old_device_name`, `wa_old_eligible`; eligibility rule is server-side; `possible_migration` (named in older research) has no exact-string hit in 2.27.2.2 | found / unknown |
| Related transfer paths | `AccountTransferManager` (`RegAccountTransferVerifyTokenMutation`, flag-gated `acc_tr_eligible`), `AccountTransferReceiver` (`START_ACCOUNT_EXPORT`, requires secure keyguard), direct migration providers between consumer and Business installs; `RegAccountTransferRequestCodeMutation` (named in 2.26.36.1 notes) not found in 2.27.2.2 | found |
| Passkey | login: exist `passkey_auth_challenge` / `passkey_credential`; stage pref `passkey_login_stage` mapped by `N5U` to `passkey_login_status` (`not_attempted`, `no_credentials`, `success`, `cancel`, `error`); creation upsell after registration (11.5) | found |
| Email challenge | `/v2/challenge` `challenge_type` `email_enter` / `email_verify`; screens `RegisterEmail`, `VerifyEmail` (states 39 / 40) | found |

### 7.5 Timers, limits, permissions
| Item | Value | Tier |
|------|-------|------|
| Resend end-time prefs | file `registration.verifyphone.VerifyPhoneNumber` via `X/O1p` (`saveRequestCodeRetryTime`); wait prefs `pref_<method>_wait_time` (`X/Nvz`); intent extras `sms_retry_time`, `voice_retry_time`, `flash_retry_time`, `wa_old_retry_time`, `email_otp_retry_time`, `send_sms_retry_time` | found |
| Timer engine | `VerifyPhoneNumber/updateRequestCodeTimers`; re-tick 5000 ms or 1500 ms; refresh broadcast `com.whatsapp.verifynumber.timer_refresh`; alarm `com.whatsapp.alarm.REGISTRATION_RETRY` | found |
| Attempt history | `X/NxZ` JSON `{m,t}` in `pref_code_request_attempts`; constants 172800000 (48 h), 7200000, 900000 ms inside `VerifyPhoneNumber.A0W` (purpose inferred) | found / inferred |
| 2FA lockout | `guess_wait` on `/v2/security`; prefs `code_retry_time`, `cooldown_message_is_too_many`; wipe prefs | found |
| Server limits (daily caps, ladders) | not in the client | unknown |
| Permissions (consumer manifest) | `RECEIVE_SMS` (runtime-requested only for the legacy receiver), `SEND_SMS`, `READ_PHONE_STATE`, `READ_PHONE_NUMBERS`, `READ_BASIC_PHONE_STATE`, `READ_CALL_LOG`, `ANSWER_PHONE_CALLS`, `CALL_PHONE`, `MANAGE_OWN_CALLS`, `GET_ACCOUNTS`, `POST_NOTIFICATIONS`; receivers `SMSRetrieverAppInactiveReceiver` (exported, guarded by the GMS `SEND` permission), `RegRetryVerificationReceiver`; alias `VerifyOtpDeepLink` for App Links `https://v.whatsapp.com` and `https://b.whatsapp.com` ▶ `DeepLinkActivity` (autoVerify) | found |

### 7.6 Push-based code delivery

`found`: the client sends `push_token` (FCM token, pref `c2dm_reg_id`) on `/v2/exist`; the server sends a silent FCM data message; `GcmListenerService` (`FirebaseMessagingService`, `smali_classes8`) reads the map key `registration_code` (and encrypted-payload keys `enc_p`, `enc_iv`, `enc_c`, `enc_t`, whether these wrap the code is unknown) and stores it in pref `registration_push_notif_code` (`X/O52`, `RequestCodeRepository`, `X/OYW`); the client returns it as `push_code` in the code request and clears the pref after the exist check (2.26.36.1). Firebase sender id (project number `293955441834`) and `google_app_id` in `res/values/strings.xml` are identical in consumer and Business and equal the Play Integrity cloud project (9.2). The Google check-in / installations / MCS handshake and the iOS (APNS `regcode`) variant belong to a third-party reference client, are not in this APK, and are `inferred` only.

---

## 8. Cryptography

Key bytes, salts, digests and the server public key are not reproduced; each is named by class and field (or library and address). All constructions are static readings; nothing was run or compared with a capture.

### 8.0 Layers

`found`: L1 `ENC=` body sealing (`X/NrS.A00`: ephemeral X25519, raw ECDH with a static server key, AES-256-GCM); L2 `H` + `Authorization` (`X/Nqv`, `X/18X`: AndroidKeyStore signing key, X.509 attestation chain); L3 `token` (`X/NVz.A00`: PBKDF2WithHmacSHA1And8BIT ▶ HMAC-SHA1); L4 key bundle (`X/NrP.A00`: Curve25519 identity + XEdDSA signed prekey + optional ML-KEM-1024 last-resort prekey); L5 chatd Noise (`X/1jx`, `X/1kk`, `X/1l2`: `Noise_XX_25519_AESGCM_SHA256` + ML-KEM hybrids, HKDF-SHA256; not used by the REST calls); L6 at rest (`X/18W`, `X/18a`, `X/1iU`, `X/18c`, `X/00P`, `X/O4r`: AndroidKeyStore AES-GCM wrap, PBKDF2 + AES-OFB); L7 secret-bearing params (`X/H33`, `X/Ogr`, `X/O52.A0L`, `X/MsK`: RSA-wrapped AES-GCM envelopes, XEdDSA, opaque blobs); L8 native twin (`libwhatsapp.so` WCR module: same server key and parameter names, mbedTLS AES-GCM; role inferred).

### 8.1 `ENC=` body sealing (L1)
| Item | Value | Handle | Tier |
|------|-------|--------|------|
| Ephemeral keypair | `EUJ.A01()`, provider `"best"` (`OpportunisticCurve25519Provider`: native `libcurve25519.so` or Java fallback), public key type byte 5; scalar from `SHA1PRNG` 32 bytes | `X/EUJ`, `X/1ko`, `X/E8S`, `X/1kr` | found |
| Server key | 32-byte static array wrapped `E8S(const, type 5)`; value not recorded; the same 32 bytes occur in `libwhatsapp.so` and `libwasafe.so` and nowhere else under `Libs/` | `X/NJB.A00` | found |
| Agreement / KDF | raw X25519 output (32 B) used directly as the AES-256 key; no KDF | `EUJ.A0B`, `1ko.A03`, `NrS.A00` | found |
| Cipher | `AES/GCM/NoPadding`, 128-bit tag, fixed all-zero 12-byte IV (safe only because the key is fresh per request), no AAD set | `NrS.A00`, `MJY.A11` | found; AAD in the native twin unknown |
| Plaintext / output | UTF-8 joined query string; output `eph_pub[1:]` (32 B, type byte dropped) `\|\|` ciphertext `\|\|` tag, Base64url flags 11 (URL_SAFE, NO_PADDING, NO_WRAP) | `7RG.A1U`, `MJZ.A17` | found |
| Native twin | `FUN_00468c18` (VA `0x368c18`, 1636 B) loads the same key, type byte 5, zero IV, tag length 16, `eph_pub[1:]` first, via mbedTLS `WCIGcmAesCreateEncryptedCiphertextWithOutputDataPrefixLength` | `libwhatsapp.so` | found |
| Plain fallback | on exception the plain query is sent (3.4 step 5) | `NrS` | found |
| Rotation / key id | no key id in the request; rotation schedule unknown (single build analysed) | | unknown |

### 8.2 Key attestation: `H` and `Authorization` (L2)
| Item | Value | Handle | Tier |
|------|-------|--------|------|
| Per-path switch | `NfT.sendAttestationPayload`: false only for `/v2/client_log`, `/v2/pre_pn_client_log` | `NJz.A01` | found |
| Master switch | AB `0x78e` (`18X.A07`): off ▶ `H` sent empty, no `Authorization` | `18X` | found |
| Signed data | the Base64url ENC blob (without `ENC=`) when encrypted, else the plain query | `NrS.A00` ▶ `18X.A08` | found |
| Signature | `Signature.getInstance(<AB string 0x81b>)`, `initSign(AndroidKeyStore private key)`; default `SHA256withECDSA` in the config default map; Base64url flags 11 | `18X.A08`, `X/07U` | found (default) / unknown (live value) |
| Key algorithm | AB string `0x81c`, default `EC` (an `RSA` + `PKCS1` branch exists); `KeyGenParameterSpec` purpose sign, digests SHA-256 / SHA-512; no StrongBox call seen | `18X.A00` | found |
| Alias | AB string `0x81a` selects the Keystore alias (static alias for registration, dynamic alias builder with prefix fallback elsewhere); names not recorded | `18X`, `07U` | found |
| Challenge | `setAttestationChallenge( BE int64(time/1000) \|\| 0x1f \|\| payload )`; payload = the client static public key bytes (same as `authkey`); random bytes (length AB `0x81e`) only when no payload is passed | `18X.A00`, `Nqv.A00` | found |
| Chain | `KeyStore.getCertificateChain(alias)`; DER concatenated in reverse index order; `Authorization` = Base64 flags 2; cached, reused on read failure | `18X.A04`, `Nqv.A00` | found |
| Refresh / telemetry | prefs `ka_refresh_ts`, `ka_static_refresh_ts`, `ka_retried_ts`; log `blacknoise/disbabling device ids att`; error tags `attestation-creation`, `attestation-nosign`, `att-gen`, `att-sign` | `18X` | found |
| Server-side validation | not determinable from the client | | unknown |

### 8.3 Key bundle generation and storage (L4)
| Item | Algorithm / source | Handle | Tier |
|------|--------------------|--------|------|
| Identity keypair | Curve25519 at first run (`EUJ.A01()`), SQLite table `identities`; the private key never leaves the device | `X/0jC.A02`, `X/0ii` | found |
| Registration id | `SecureRandom "SHA1PRNG"` `nextInt(0x7ffffffe) + 1`, sent as 4 bytes | `0jC.A02` | found |
| Signed prekey | `EUJ.A01()`, stored in `signed_prekeys` (protobuf `D90`); id 3 bytes via `E59.A00()` (`SecureRandom.getInstanceStrong()` on API >= 26, `nextInt(0xfffffe)`) | `X/E59`, `X/18Y`, `1iy.A04` | found |
| Signed prekey signature | XEdDSA over the 33-byte type-prefixed public key (`EUJ.A0C` ▶ `1ko.A04`, 64 random bytes); `libcurve25519.so` exports X25519 (`generatePublicKey` VA `0x2cc4`, `calculateAgreement` `0x2dd8`) and XEdDSA sign / verify | `X/EUJ`, `libcurve25519.so` | found |
| Last-resort PQ prekey | `KEMKeyPair.generateNative(ML_KEM_1024)` (`KEMKeyType` ML_KEM_512=6, 768=7, 1024=10), signed by the identity key over the raw `KEMPublicKey` bytes; natives in `libwhatsapp.so` (`generateNative` VA `0x2e6e0c`); PQXDH info string `WhisperText_X25519_SHA-256_CRYSTALS-KYBER-1024` | `X/EG0`, `X/0jN`, `X/0fL`, `X/E3y` | found |
| One-time prekeys | none in any registration request | `NrP` scan | found (absence) |
| `authkey` pair | `18W.A04` ▶ `1ix.A00()` Curve25519; 64-byte serialization stored wrapped in prefs file `keystore` (`client_static_keypair_enc`, `_pwd_enc` fallback); only the public half is sent | `X/18W`, `X/1ix` | found |
| Native twin | `FUN_0046ae60` (VA `0x36ae60`) builds `e_keytype={5}`, byte-swapped 4-byte `e_regid`, 3-byte `e_skey_id`, PQ gate on three pointers | `libwhatsapp.so` | found |
| Does the native twin run on Android? | gate `O52.A0h` (false ▶ `/wamsys`); default unknown | | found (direction) / unknown |

### 8.4 `token` (L3)
| Step | Behaviour | Tier |
|------|-----------|------|
| Inputs | package name (`Context.getPackageName()`), a resource bundled in the APK, the signing certificate, the digest of `classes.dex`, and the national number | found |
| Construction | key derived with `SecretKeyFactory "PBKDF2WithHmacSHA1And8BIT"` from the package name and the bundled resource with a fixed salt (`X/NJ9.A00`, Business `X/Fh6.A00`; value not recorded); `HMACSHA1` over the certificate bytes, the dex digest (null fallback) and the number | found |
| Output | `Base64.encodeToString(mac, 2)` (standard alphabet, padded, no wrap); plain string param | found |
| Callers | `RequestCodeRepository`, `CheckIfReinstalledTask`, `X/OhH`, `X/OhD`, `X/MKX`, `BanAppealExistParamsCollector` | found |
| Build dependence | depends on package name, signing certificate, dex digest and bundled resource: a per-build value; Business tokens differ because the package name differs | inferred |
| What the server verifies | | unknown |

The remaining constants of the recipe (iteration count, key size, resource ids, salt) are intentionally not published here.

### 8.5 Randomness

`found`: Curve25519 scalars (ENC ephemeral, identity, signed prekey, Noise static / ephemeral) come from `SHA1PRNG` 32 bytes ▶ native `generatePrivateKey`; XEdDSA nonce `getRandom(64)`; registration id and initial prekey ids `SHA1PRNG.nextInt`; signed prekey id `SecureRandom.getInstanceStrong()` (API >= 26); 20-byte secrets (`backup_token`, `id`) `KeyGenerator "AES"` 160 bit (`00P.A0I`); at-rest salts / IVs `00P.A0J(n)`; `#PWD_WA:11` GCM IV 12 random bytes (`18Y`); `fdid`, `access_session_id` random UUIDs (`X/1d3`, `X/0v5`). ML-KEM key-generation entropy inside JNI: `unknown`.

### 8.6 Secret-bearing parameters and local token formats
| Item | Behaviour | Tier |
|------|-----------|------|
| Password envelope `#PWD_WA:11` | `"#PWD_WA:11:<epoch>:<blob>"`; blob = RSA-wrapped AES-GCM (`RSA/ECB/PKCS1Padding`, 12-byte IV, tag before ciphertext), Base64url flags 11; produced by `H33.A01` / `A4l`; the server RSA key is fetched by GraphQL `WaPasswordEncryptionKeyQuery` (`wa_password_encryption_key`, `CanonicalPasswordService`) and used by `O52.A0L` (`encryptRegistrationPassword`) | found |
| Variant `#PWD_WAFFLE:12` | no IV field; 16-byte zero IV, RSA-OAEP-SHA-256 (`H33.A02`) | found |
| `/v2/wfs` blob | `wfs_enc_blob` (`H33.A04(json, X509Certificate)`, RSA modulus >= 4096-bit check; the JSON labels the algorithm `rsa2048`, discrepancy unexplained); JSON keys `foa_authproof`, `wa_ac_ent_enc_pw`; params `foa_authproof`, `wa_ac_ent_id`, `id_ac_sign` (XEdDSA by the identity key; concatenation order inferred), `wfs_enc_blob`, `wa_ac_machine_id` | found / inferred |
| FeO2 autoconf | `content://com.facebook.services.identity.feo2.api` `ContentResolver.call` (`X/MsK`, `NHF`, `Nv5`); verifier content opaque | found / unknown |
| `backup_token` file | v1 / v2 LRU of per-phone entries `header(2) \|\| salt(4) \|\| IV(16) \|\| AES-OFB(ct)`; `AES/OFB/NoPadding`, PBKDF2WithHmacSHA1And8BIT; stores `backup_token(_v2)`, `foa_backup_token(_v2)` + Block Store | found |

### 8.7 Chatd Noise after registration (L5, context)

The REST registration is not Noise. The Java Noise socket (`NoiseSocket`, `X/1jx`, `X/1kk`, `X/1l2`) is the later chatd transport and consumes the `authkey` pair as its static key (`inferred`). Detail: [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md).

| Item | Value | Tier |
|------|-------|------|
| Patterns | 12-entry table incl. `Noise_XX_25519_AESGCM_SHA256`, `Noise_IK_25519_AESGCM_SHA256`, XXfallback and ML-KEM hybrids (`XXkem`, `XXkem-FS`, `XXkemEph`, `IKkem`, `IKkem-FS`, `IKkem2`); names > 32 B hashed with SHA-256, XX/IK zero padded to 32 B | found |
| Prologue / intro | `0x57 0x41 0x06 0x03` (`"WA"` + 6, 3) mixed as prologue and written first (`X/1jx.A04`); optional edge-routing header `45 44 00 01` + 3-byte length + routing info (pref `routing_info`, Base64 flags 3) | found |
| Symmetric state | `mixHash` SHA-256, HKDF-SHA256 (`1l8`/`1l9`, 64 B ▶ 32 + 32), AES-GCM with AAD = current hash, nonce = 4 zero bytes + 8-byte BE counter | found |
| Messages | `HandshakeMessage` { ClientHello=2, ServerHello=3, ClientFinish=4 }; `ClientHello` fields ephemeral=1, static=2, payload=3, useExtended=4, extendedCiphertext=5, paddedBytes=6; `ServerHello` ephemeral=1, static=2, payload=3, extendedStatic=4, paddingBytes=5, extendedCiphertext=6; `ClientFinish` static=1, payload=2, extendedCiphertext=3, paddedBytes=4, simulateXxkemFs=5; `pqMode` enum 0 UNKNOWN, 1 XXKEM, 2 XXKEM_FS, 3 WA_CLASSICAL, 4 WA_PQ, ... (`XXKEM_EPH` 9) | found |
| Server authentication | decrypted `ServerHello.payload` parsed as `CertChain` (leaf, intermediate); issuer / serial checks; pinned root `WhatsAppLongTerm1` (`X/2BZ`); learned server static (and PQ static) keys in prefs `server_static_public`, `server_static_pq_public` | found |
| Byte-exact schedule vs a capture | not done | unknown |

---

## 9. Device identity, attestation and integrity inputs

### 9.1 Identifiers and persistent state ("same device" to the server)
| State | Storage | Lifetime | Tier |
|-------|---------|----------|------|
| `fdid` (`phoneid_id`, `phoneid_timestamp`) | prefs via `X/08H` | until data cleared | found |
| `fid` (`phoneyid_id` + `\|` + timestamp) | prefs (`X/Jar.B46`) | same | found |
| `expid` (`perf_device_id`) | prefs (`X/0x8`); type-3 UUID of `ANDROID_ID`, so re-derivable on the same device | same | found |
| `access_session_id` | prefs (`0DE.A09`), lazy random UUID | session; `resetSessionId` | found |
| `id` recovery token | file `rc2`, per-number key | survives restore only if the file is kept | found |
| `backup_token`, `foa_backup_token` | prefs + Block Store + `*_v2` files | Block Store may survive reinstall on the same Google account | found |
| `authkey` Noise static pair | AndroidKeyStore-wrapped prefs | device | found |
| Release channel `rc` | enum `1dH`: RELEASE 0, BETA 1, ALPHA 2, DEBUG 3; this build sends BETA (1); Business `1ci/1cj` BETA 1 | build | found |

### 9.2 Play Integrity (`gpia`) and related
| Item | Detail | Tier |
|------|--------|------|
| API | Play Integrity Standard (`IntegrityManagerFactory.createStandard` ▶ prepare / request) in `GpiaLowLatencyClient`; cloud project number constant `0x44711c14aa` (decimal 293955441834); prepare / trigger bookkeeping prefs `pref_last_gpia_prepare_call_timestamp`, `pref_gpia_prepare_call_count_in_last_inter...` | found |
| Request hash / nonce | Base64 (flags 3) of the `authkey` public key bytes, via `Ovi`, `Ouq`, `OmA`, `GpiaLowLatencyClient.A02` | found |
| Param | `gpia` = UTF-8 bytes of a string from the string-encrypted class `registration/core/integritysignals/F43FA254595FE297CBAE8` via coroutine `Cbd`; gate AB `0xea9`; no token ▶ param omitted; token-to-param transformation unknown | found / unknown |
| Use-case enum `X/N4U` | `registration_exist`, `registration_request_code`, `registration_register`, `registration_verify_security_code`, `ban_appeal_exist`; caller enum `N5n` {REGISTRATION, APPEAL} | found |
| Ban-appeal exist only | `gpia`, `_gg` (`gpia_native`), `_gi` (`integrity_payload`); the literal `_gp` named in older notes has no Java hit but exists in the native string table | found |
| Native | `_WCAAPIGenerateGPIAParamOnMain` (`FUN_004642d0`), classic Play Integrity via JNI, `WCAAPISha256Create`, `WAJIntegrityCreateEncryptedStringUsingKey` (`FUN_004634b0`), periodic integrity (`_WCAAPIInitiatePeriodicIntegrityRequest`, `_WCAAPISendNonce`) | found (names) / unknown (layout) |

Details of the integrity stack: [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md). Server enforcement is `unknown`.

### 9.3 Telephony, SIM and environment signals

The telephony and device-state parameters (`mcc`, `mnc`, `sim_*`, `network_*`, `roaming_type`, `cellular_strength`, `airplane_mode_*`, `device_ram`, `first_api_level`, `hasinrc`, `simnum`) are tabulated in 5.5. SIM binding: log tag `SIMBIND` in `performSameDeviceCheck`, `sim_check` from the AB-prop response, `sim_binding_warning` from register, prefs `pref_cached_sim_status`, `CheckIfReinstalledTask`, funnel `reg_sim_binding_passed` (`found` literals; mechanism `inferred`).

### 9.4 WASafe / WAFFLE signals and other checks
| Item | Detail | Tier |
|------|--------|------|
| `libwasafe.so` | exports `WASafeSignalsConfigure`, `WASafeSignalsPrepare` (1092 B at `0x103bf4`, decodes 14 obfuscated names, sets status codes `0x564d01..0a`), `WASafeStatus`, `WASafeSignalsCreate` (1848 B at `0x104058`, 17 decoded paths, 13 `stat()` probes) | found (structure) / unknown (names, semantics) |
| `libwasafedeps.so` | 8 `WASafeDepsCrypto*` exports (set server public key, encrypt Base64); same recipe as L1 (`inferred`) | found / inferred |
| Reaching registration | `jvidispatchOOO` selector `0x10` ▶ `FUN_004579f4` ▶ `WASafeSignalsCreate` / base64 / release via dlsym; resulting map keys unknown | found / unknown |
| Local input filter | `X/Mxs.A2y()` (AB `0x1f0a`) reads `Settings.Global adb_enabled`; the wire param is the runtime-obfuscated `Settings.Global` int (AB `0x1f3f`) | found / inferred |
| Root / emulator probes | `00P.A0H` (`test-keys`, `su` paths) exists; no root / emulator key in the exist / code / register parameter set; WAM `WamAndroidRootedDeviceCheck` exists | found (absence in params) |
| Other | reCAPTCHA Enterprise (`VoipRecaptchaClientHandler`, `X/NCF`), Play Age Signals (`AgeSignalsService`, `X/Npx`, `X/Nnx`), Credential Manager passkey attestation (`RegistrationPasskeyFinishRegisterMutation` `credential_create`, `key_attestation`), App Bundle code transparency JWT ([WA_CODE_TRANSPARENCY.md](WA_CODE_TRANSPARENCY.md)) | found |

---

## 10. Errors, rate limits and anti-abuse (client view)

Only the client's view is documented. Thresholds, windows, scoring and the server meaning of any reason are `unknown`. The rows describe what the client shows and persists.

### 10.1 Symptom / cause / client reaction
| Symptom (wire) | Cause (as far as the client shows) | Client reaction | Tier |
|----------------|------------------------------------|-----------------|------|
| HTTP 400 (`bad_param`, code 12) / 403 (`blocked`, code 2) | transport-level mapping `Nok.A00(I)` | not retried, surfaced as error / block | found |
| HTTP 429 (`too_many`, 9), 5xx, timeouts, IO errors | transport | retry up to 4 attempts on retryable endpoints, backoff `rand*(n^2-1)*4 s` capped at 60 s, then fronting providers | found |
| `too_recent` (`/v2/code`, exist) | code requested too recently for the method | dialog, countdown from `retry_after`; exist status 11 also schedules the `REGISTRATION_RETRY` alarm | found |
| `too_many` | too many requests for one method | method locked, offers another method (`showErrorOrOfferAnotherWay`) | found |
| `too_many_all_methods` | all methods exhausted | all methods locked, funnel `verify-tma`, pref `pref_fail_too_many_attempts`, contact-support offer | found |
| `too_many_guesses` / `guessed_too_fast` (register, security) | wrong or too-fast code entries | lock until `guess_wait` / `retry_after`; funnel `verify-tmg` | found |
| `mismatch` / `incorrect` | wrong code | wrong-code message; cool-down from `retry_after`, default 60000 ms if unparsable | found |
| `stale` / `missing` | code expired / none on file | "code sent too long ago", request again | found |
| `temporarily_unavailable`, `provider_timeout` | server / provider transient | countdown dialog, retry timer | found |
| `provider_unroutable`, `no_routes` | no route for the method / number | `noRouteSms` / `noRouteVoice` dialog, fall back to voice or another method | found |
| `flash_disabled` | flash call not available | fall back to voice | found |
| `next_method` / `next_method_required` | server directs another method | switch to the next token of `fallback_methods` | found |
| `sms_required` (register) | SMS must be used | request an SMS OTP (state 4) | found |
| `send_sms` / `waiting_for_sms` | mobile-originated SMS required / pending | `SendSmsToWa` (states 22 / 42) | found |
| `old_version`, `bad_token`, `invalid_skey` | client too old; rejected `token` / key bundle (inferred from names) | `version_upgrade` dialog; log `/bad-token`, `/invalid-skey` | found / inferred |
| `blocked` (+ `violation_*`, `appeal_token`) | number or device blocked | S10 + `BanAppealActivity` when an appeal token and numeric violation type are present (`VerifyPhoneNumber.A1f`), else ban dialog (`O4x.A09/A0A/A0B`) or `custom_block_screen`; temporary vs permanent not distinguished at this layer | found / unknown |
| `security_code` | registration lock set | `VerifyTwoFactorAuth` (S7 / S18) | found |
| `device_confirm_or_second_code`, `second_code` | account defence | `DeviceConfirmationRegistrationActivity` (S13 / S14) | found |
| `challenge`, `challenge_email_start` | challenge required | recaptcha replay (result 21) or email challenge (S39 / S40) | found |
| `consent*`, `app_store_age` | age / consent gate | `ConsentFlowActivity` family, `/v2/consent` | found |

### 10.2 Client-side persistence of limits
| Item | Detail | Tier |
|------|--------|------|
| Fail flags | `pref_fail_too_many`, `pref_fail_too_many_attempts`, `pref_fail_too_many_guesses` (`X/NvK.A00`) | found |
| Attempt log | `pref_code_request_attempts` (`{m,t}`, 48 h window) | found / inferred |
| Retry alarm | `com.whatsapp.alarm.REGISTRATION_RETRY` + `RegRetryVerificationReceiver`; pref `reg_retry_verification_timer_scheduled`; re-engagement `EnterPhoneNumberNotificationReceiver`, `OnboardingIncompleteReceiver` | found |
| 2FA lock | `VerifyTwoFactorAuth.A09` classifies the reset state (`NOT_ALLOWED`, 0-7 days, 7-30 days, over 30 days labels; thresholds inferred from labels) from `registration_wipe_type`, `_wait`, `_expiry`, `_server_time` | found / inferred |
| Wait signals on the wire | `retry_after`, `*_wait`, `guess_wait`, `min_poll`, `notify_after`, `wipe_wait`, `wipe_expiry_time`, `server_time`; units inferred as seconds, server thresholds unknown | found / unknown |

### 10.3 First chatd login failures after `/v2/register` (`X/0fh` ▶ `X/1pO` ▶ `X/0dw`)

`<failure reason=N>` becomes `LoginFailureException(type, serverCode)`; fields on `X/1pO` include `ageCollection`, `ageSource`, `ageTimelockJurisdiction`, `banAppealToken`, `banMessage`, `code`, `expiration_time`, `faqUrl`, `isEu`, `logout*`, `regInfo`, `violationReason`, `violationSourceAcct`, `violationType`.

Mapping (`found`): 402 ▶ intermediate 13 (sub-code 106), 14 (107), 15 (109), else 2, rewritten to 17 / 18 for jurisdiction `ID` (`0fh.A0M`), attributes `code`, `expire`, `message`, `url`, `appeal_token`, `age_collection`, `age_source`; 403 ▶ 7 (`vt`, `violation_reason`, `appeal_token`, `is_eu`, `reg_info`); 405 ▶ 3 (`expiration_time`); 406 ▶ 5 (`code`); 416 ▶ 11 (`vt`, `violation_reason`, `source_acct`, `appeal_token`); 500..599 ▶ 4.

Handler branches (`X/0dw`): `perm-banned`, `U13Banned`, `U13Banned from OS age`, `U13 Banned PAA Pending`, `underage-account`, `wf-underage-account`, `VPC required timelock`, `age unknown timelock`, `not authorized`, `missing self LID`, `exception-password`, `login-back in progress` (strings `found`; server meaning inferred).

### 10.4 Ban appeal and exist reuse

`BanAppealExistRequester` posts `/v2/exist` with `context=ban_appeal`, `ban_appeal_token`, `token`, cc/in/lg/lc, `id`, `backup_token`, `gpia`, `_gg`, `_gi`, `recaptcha`, `fdid`, key bundle; preconditions logged (`no key bundle`, `attestation preparation failed`); signals from `BanAppealSignalsAggregator`, `BanAppealExistParamsCollector`, `FirstApiLevelSignalCollector`; UI `BanAppealActivity` (extras `is_eu_smb`, `appeal_request_token`, `ban_violation_*`), `BanAppealRepository` statuses `IN_REVIEW`, `UNKNOWN_IN_CLIENT`; MEX `CreateEnforcementAppeal` (not re-verified at 2.27.2.2). `found`; see [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md).

### 10.5 Other AB ids and telemetry

AB ids seen in registration code with unknown names or effects: 42669 `0xa6ad` retry budget on non-retryable endpoints; 26242 `0x6682` QPL for reg endpoints; 24686 `0x606e` support icon; 17577 `0x44a9`; 16644 `0x4104` int config (discoverable-credential retries, inferred); 47286, 35178, 30037, 30038, 30589, 32520, 39149, 36568, 38641; 26278 `0x66a6` (`SHOULD_ATTEMPT_DC_RECOVERY_IN_REGISTRATION`, reader not located). Id `0xddc` (3548) in the `/v2/code` parser is `"ok".hashCode()`, not an AB prop (`found`).

WAM events (`found`): `wam_reg_init` 2046 (`X/MoT`), `wam_registration_complete` 1342 (`X/Mou`), `wam_login` 460 (`X/1pm`), `login_dns_resolver` 4562 (`X/1Ta`), `wam_otp_retriever` 3468 (`X/KnR`), `wam_automatic_identity_verification` 3966 (`X/IDQ`), `wam_wa_old_code` 3940 (`X/IDK`), `wam_android_rooted_device_check` 3580 (`X/IDP`), `wam_wa_fs_backup_token_event` 6790 (`X/IDh`), `wam_email_event` 5236 (`X/IDk`), `wam_passkey_event` 4696 (`X/IDn`), `wam_android_reg_direct_migration_flow` 2054 (`X/IDl`), `wam_android_direct_migration_improvement` 6406 (`X/Mom`), `wam_reg_contact_sync` 7512 (`X/MoX`), `wam_post_reg_permissions_dialog` 7746 (`X/IDs`).

Funnels: `/v2/client_log`, `/v2/pre_pn_client_log`, in-app funnel logger `X/ORn`, QPL markers `reg_http_*`, `cac_age_*`, `cac_under13_*`, `cac_impossible_age_*`. See [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md).

---

## 11. Post-registration

### 11.1 Client timeline (order from call edges and log strings; adjacency `inferred`)
| Step | Trigger | Client action | Handle | Tier |
|------|---------|---------------|--------|------|
| 1 | `/v2/register` OK | `VerifyPhoneNumber.A10` `updateStateOnVerificationComplete`; modes 4 / 5 skip the state write | `X/Nwq` (`SuccessfulRegistrationStateUtils/lid-lifecycle source=verify`) | found |
| 2 | `Nwq.A00` | update backup token for the new account (`BackupTokenUtils/updateBackupTokenOnSuccessfullRegistration`), create the autoconf verifier if the method is known | `X/Nwq`, `X/OgX`, `X/Jxx` | found |
| 3 | `Nwq.A01` | requires both `login` JID and `lid` (else `IllegalStateException`); stores `registration_jid`, `registration_lid` (anomaly events `registration_jid_set_without_lid`) | `RegistrationManager.A0M/A06/A07` | found |
| 4 | `Nwq.A01` | start passive mode (`RegistrationManager.A0H`, pref `passive_connection_started`), cancel the `REGISTRATION_RETRY` alarm, clear file `login_failed`; `Nwq.A02` clears per-method timers and `pref_reg_methods_order` | `RegistrationManager`, `X/0Fc.A0X` | found |
| 5 | `Nwq.A01` | next stage from the server `pending` list via `0tB.A00(list)`: contains `username` ▶ state 56 else 2; `passkey` is deferred | `X/0tB` | found |
| 6 | dialog ends (`VerifyPhoneNumber.A17`) | fetch quick-promotion upsells (pref `pref_has_fetched_qp_upsell`), passkey early-upsell check, wait for online AB props with timeout (`startAbPropsTimeout`) | `VerifyPhoneNumber.A17/A0j/A1A` | found |
| 7 | stage 56 / 2 | `UsernameManagementFlowActivity` (`extra_from_registration`) or `RegisterName` | `ML3.A04/A0K` | found |
| 8 | `RegisterName` | mark `reg_sim_binding_passed`; look for Google / local backups; validate push name (`NX2.A00` ▶ enum `N2M`: `EMPTY_NAME`, `CONTAINS_BLACKLISTED_EMOJI`, ...); optional photo (sources emoji / meta_ai / ig / fb / gallery / camera); `onProfileInfoSubmissionComplete` | `RegisterName`, `X/NX2` | found |
| 9 | `showNextScreen` | upsells (11.4), permission primers, Home | `RegisterNameManager.A03/A04` | found |
| 10 | initializer | `RegistrationInitializer.runInternal` (11.2), sets `registration_state` 3 | `X/OhN` (Business `X/Gtx`) | found |

`RegistrationCompletedReceiver` (exported, `REGISTRATION` signature permission) is not the onboarding trigger; its strings relate to the SMB / co-install case (`com.whatsapp.SMBRegistrationCompleted`).

### 11.2 `RegistrationInitializer` (consumer `X/OhN`)

Contact sync (`contact_sync_start`, `last_contact_full_sync`); DB-ready check and message restore; go active (`setconnection/active`, IQ `<iq xmlns="passive" type="set"><active/>`); refresh broadcast lists and payments; prefetch photos; email sync (`sync_email_address_reg` ▶ `EmailVerificationXmppMethods.A04`); AB-props `fetch_app_version`; pending registration-completion report (prefs `pending_registration_completion_session_id`, `..._time`); `A0J(3)` = verified; `registration_initialized_time`; multi-device opt-in (`MDOptInInitializer/forceOptIn`); WFS / NTA data from prefs `pref_wfs_user`, `pref_wfs_pw`, `pref_wfs_id_sign`, `pref_nta_disclosure_id`; PAA / PMTA gates. `found`; meanings partly inferred.

### 11.3 Auth and account state persisted (names only)
| Item | Store | Tier |
|------|-------|------|
| JID / LID / cc / national number | prefs `registration_jid`, `registration_lid`, `cc`, `ph` (`X/08H.A0m..A0p`) | found |
| `registration_state`, timestamps | startup prefs; `registration_success_time_ms`, `registration_initialized_time` | found |
| Edge routing | pref `routing_info` (Base64) from `edge_routing_info`, replayed before the Noise intro, cap 256 bytes (`X/1jz`) | found |
| Noise static pair ("authkey") | prefs file `keystore` (AndroidKeyStore wrapped), rotation `X/OYR` (`AuthkeyRotationManager`, SetAuthkeyIq shape unknown) | found |
| 2FA PIN | prefs `two_factor_auth_code`, `two_factor_auth_using_encryption` (cipher unknown), nag prefs | found |
| Trusted device, wipe info | `pref_is_device_trusted`, `registration_wipe_*` | found |
| Passkey caches | prefs `reg_passkey_exists`, `reg_passkey_credential_id`, `reg_passkey_created_ts`; PRF root key file `prf_derived_root_key.key` wrapped by an Android KeyStore key | found |

Preference layout of the app data root: [WA_LOCAL_STORAGE_PREFS.md](WA_LOCAL_STORAGE_PREFS.md).

### 11.4 First chatd login and upsells

`ClientPayload` assembly (providers of `X/1ae`; connect parameters `1ac` from `X/1Tr.A07` / `X/0fh`); field numbers are `ClientPayload` fields, values by source only:

| Provider | Sets | Source | Tier |
|----------|------|--------|------|
| `X/1hz` IdentityInfoProvider (Business `X/1ec`) | `username`=1 (uint64 of the JID user part; may be the LID: log "using lid for login", `product`=20 `WHATSAPP_LID`=4) | login JID in `1ac.A04` | found |
| `X/1e6` SessionInfoProvider | `passive`=3, `sessionId`=9, `shortConnect`=10, `lc`=24 | connection state | found |
| `X/1hy` CompanionRegInfoProvider | `device`=18 only if `registration_device_id` > 0; `devicePairingData`=19 only on the companion path | companion pairing | found / inferred (primary) |
| `X/1bL` | `userAgent`=5, `memClass`=37, `yearClass`=36, `oc`=23 (mcc / mnc fallback `000`) | device info | found |
| `X/1dt`, `X/1dx`, `X/1e9`, `X/1eA` | `trafficAnonymization`=40, `connectAttemptCount`=16, `connectionSequenceInfo`=43, `paaLink`=44, `pairedPeripherals`=47 | connection / app state | found |
| no Java setter | `pull`=33, `lidDbMigrated`=41, `accountType`=42, `integrationAttestation`=50 | native population unknown | found (absence) / unknown |

Transport: edge header `45 44 00 01` + 3-byte length + routing blob, then `57 41 06 03`; Noise XX with optional ML-KEM-512 hybrid (TLV public-key length 800); server `CertChain` verified against `WhatsAppLongTerm1` (8.7). Passive-mode manager `X/1TM`, `X/F6n` (give-up / stuck stats). `found`.

First-run upsells (order as wired, `found`): early passkey upsell right after verification (`passkey_reg_early_upsell_shown`; ineligibility reasons `gms_too_old`, `device_not_secured`, `play_services_disabled`, `android_too_old`, ...); email upsell (`EmailEducationScreen`, `RegisterEmail`, `VerifyEmail`, skipped if the passkey upsell was shown); backup-token upsell (`BackupTokenEducationScreen`; QP templates `whatsapp_reg_upsell_add_email`, `wa_reg_upsell_backup_token`); late passkey upsell (`passkey_reg_late_upsell_shown_with_education`); password upsell (`PasswordUpsellEligibility`); permission and notification primers (`RegPermissionsExplainerActivity`, `RegNotificationPermissionPrimerActivity`).

### 11.5 IQ and MEX surface after registration

All IQs go over chatd. MEX transport name `whatsapp-android-mex`; doc_ids from the 2.27.2.2 persisted-id catalog; response shapes beyond logged field names `unknown`; no doc_id `tested`. Stanza vocabulary: [WA_XML_STANZAS.md](WA_XML_STANZAS.md).

| Op / IQ | Purpose | Notes / doc_id | Tier |
|---------|---------|----------------|------|
| `<iq xmlns="passive" type="set">` `<passive/>` / `<active/>` | leave / enter passive mode | `X/2B3` | found |
| `<iq xmlns="encrypt" type="set">` | prekey upload: `registration`, `type`, `identity`, `list{key{id,value}}`, `skey{id,value,signature}`, PQ batch (`pq_list`, `pq_last_resort_key`; log `uploadPqKeys=`, `pqBatchSize=`) | `X/0c1` `MyPreKeysManager` | found |
| `<iq xmlns="urn:xmpp:whatsapp:account">` `<2fa/>` get / set `code`, `email` | read / set 2FA PIN and recovery email | `X/1Nt`, `X/1Nr.A07` | found |
| `confirm_email` (`context` onboarding / settings) | confirm account email | `EmailVerificationXmppMethods.A03` | found |
| `<iq xmlns="w:auth:backup:token" type="set">` `token` `type="foa"` | upload backup token | `X/JNS` | found |
| `<iq xmlns="passkey">` get / set | `credential_create`, `credential`, `key_attestation`, `smax_id` | `PasskeyServerApiImpl` | found |
| `w:biz` business_profile | Business only | `X/Gtx` | found |
| MEX `GetTwofaQuery` `27607098285573573`, `SetTwofaMutation` `28092515560345874`, `GetRegMethodsInfoQuery` `28676776871949577` | 2FA / method state | | found |
| MEX `AccountLogoutMutation` `26863447609979194`, `AccountLoginMutation` `27298465499757127` | primary logout / login back (states 50 / 51) | `LogoutManager` | found |
| MEX `UsernameSet` `27108705368767936`, `UsernamePinSet` `25529696019976770`, `UsernameCheck` `28847520141576154`, `UsernameGet` `39273761942272284` | username (state 56; flow inferred); see [WA_USERNAME.md](WA_USERNAME.md) | | found |

Other registration-area operations (password, passkey, trusted device, upsell, age, WAMO, ACS token) are in 14.2.

### 11.6 Two-step verification, password, multi-device, backup

2FA PIN (`two_factor_auth_code`) is set after registration in settings (`SettingsTwoFactorAuthActivity`); during registration the PIN is verified through `/v2/security` or `/v2/register`. Password: (a) `#PWD_WA:11` envelope with a server RSA key (8.6), (b) canonical Meta password via `WaPasswordEncryptionKeyQuery` + `XfbWa*PasswordMutation`, (c) OPAQUE aPAKE state machines in `libwhatsapp.so` / `librust.so` (`WESOpaqueClient{Registration,Login}`; link to the password mutations unproven). PIN-to-password upgrade via `GetRegMethodsInfoQuery.eligibleForPinToPasswordUpgrade`. Trusted device: checkbox prefs; untrust with `REREG` on re-registration.

`RestoreFromBackupActivity` (second verification state 24 ▶ `code_verification_mode` 4 via the `verify_pn` IQ), encrypted-backup key prompts, `RestoreFromConsumerDatabaseActivity`, `MigrationStartTransferActivity` (sister-app migration), chat transfer (`ChatTransferActivity` ▶ states 38 / 25 / 49 / 7), contacts-backup restore (`ContactsBackupRestoreManager`). A primary registration does not send `devicePairingData`; linked-device pairing is a separate flow ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)). `found` / `inferred` as marked.

---

## 12. Business (w4b) differences

Business `com.whatsapp.w4b` 2.27.2.2 (versionCode 270200200) uses the same protocol, endpoint table and `Main` state switch with different class ids (`found`; match by handle).

| Role | Consumer | Business |
|------|----------|----------|
| Endpoint table / request builder / body builder / key bundle | `X/Now` / `X/Nw7` / `X/NrS` / `X/NrP` | `X/GB7` (same 16 paths, `ENC`, `H`) / `X/GHU` / `X/GDI` / `X/GDH` |
| Facade / HTTP client / endpoint config | `X/O52` / `X/Nz2` / `X/NJz` + `X/NfT` | `X/GOi` / `X/GJl` / `X/Fhx` + `X/G3E` (alias table `X/Fiz`) |
| Attestation / key store / reason map / token class | `X/Nqv`, `X/18X`, `X/18W` / `X/Nok` / `X/NVz` | `X/GCo`, `X/188`, `X/187` / `X/GAu` / `X/Ftd` |
| URL table / Tigon wrapper / silent auth / router state launcher | `X/0qC` / `X/15s` / `X/OvV` / `X/NXl` | `X/0pz` / `X/15W` / `X/H1K` / `X/FvV` |
| `VerifyPhoneNumber`, Gpia client | `smali_classes12` | `smali_classes9` (44389 lines), `smali_classes17` |

| Topic | Business behaviour | Tier |
|-------|--------------------|------|
| Hosts, pins, fronting file | none different; `Fhx` has the same 15 rows; `domain_fronting_providers.tsv` and network security config identical | found |
| User-Agent | `WhatsApp/<ver> SMBA/<release> Device/<mfr>-<model>` (`X/0nC.A00`) | found |
| `token` | package name `com.whatsapp.w4b` and its own bundled resource enter the HMAC input, so tokens differ from consumer | found |
| `vname` | verified-name certificate protobuf as Base64url param on `/v2/register`; logs `verifyCode/vname-attached` / `vname-absent` | found |
| Reasons | `limited_release` (26) has dedicated Business handlers (`onVerifyGenericCodeErrorLimitedRelease`, exist status "limited-release"); `biz_not_allowed` (25) in both maps; one extra literal `send_sms` on the parse side | found |
| Facade differences | no `preloads_app_manager_id`, `preloads_attribution`, `jest_e2e` strings, no standalone `verifySecurityCodeViaRegister` (placement elsewhere unknown) | found / inferred |
| Extra activities | `businessregistration.OnboardingActivity`, `MigrateFromConsumerDirectlyActivity`, `MigrationConfirmTransferActivity`, `RequestPermissionFromSisterAppActivity`, SMB profile creation under `registration/smb/profilecreation/*` | found |
| `RegisterName` / EULA | SMB profile steps (business name, category, address, description), `ProfilePhotoReminderManager`; Business ToS and privacy links | found |
| Direct migration from consumer | Business requests via sister-app IPC (`MigrationRequesterBroadcastReceiver`, content providers; the consumer manifest has `MigrationContentProvider`, Business does not); extra `is_from_direct_migration_flow` | found |
| Post-registration | `RegistrationInitializer` `X/Gtx` sets the `w:biz` business profile (v=3) and broadcasts `com.whatsapp.SMBRegistrationCompleted` (extra `jid`); co-existence (`coex_products`, `coex_usecase`, `CoexReregReonboardingInitializerImpl`) | found |
| Server behaviour for Business | not observable statically | unknown |

See also [WA_BUSINESS_APP.md](WA_BUSINESS_APP.md).

---

## 13. Native layer (JNI, libraries, key functions)

Addresses are Ghidra virtual addresses in `libwhatsapp.so` 2.27.2.2 (8,601,656 bytes).

```
UI ▶ Repository ▶ X.O52 (RegistrationHttpManager)       params assembled in Java (key bundle NrP, native signal map A0W)
        O52.A0h(): Kotlin = AB 24762 (0x60ba) OR 24763 (0x60bb)          [log tags "<op>/kotlin" vs "<op>/wamsys"]
        ├─ Kotlin: KotlinRegistrationBridge ▶ RetryingHttpClient ▶ Nz2 ▶ NrS (ENC)                 (0 native methods in the bridge)
        └─ WAMSYS: X.NyW subclasses Mz5..MzI ▶ JniBridge.jvidispatch<sig>(sel,..) ▶ libwhatsapp.so WCR C engine
                   builds the ENC body, URL = https://v.whatsapp.net + path ▶ MCI session ▶ Java DataTask ▶ Tigon ("WaMsysRequest: 1")
                   result via JniBridge.jnidispatch<sig> ▶ X.NAr ▶ X.Mz4 "WamsysRegistrationWrapper" callbacks A00..A0E
```

Even on the Kotlin path the native library is entered: `O52.A0v` bootstraps `WaMsysSetup/bootstrapForReg` (`X/1W1.A04`) and `O52.A0W` merges the native signal map. The default of the selector flags is `unknown`.

| Library | Role in registration | Tier |
|---------|----------------------|------|
| `libwhatsapp.so` (24,944 dumped functions) | JNI table (49 natives), WCR (WhatsAppCoreRegistration) engine, GPIA, integrity probes, string table, mbedTLS AES-GCM, `curve25519_scalarmult` | found |
| `libwhatsappmerged.so` | MCF / MCI containers, base64 and string APIs; ML-KEM / Noise strings; no registration logic | found / inferred |
| `libcurve25519.so` | `NativeCurve25519Provider` X25519 / XEdDSA / VOPRF natives | found |
| `libwasafe.so`, `libwasafedeps.so` | WASafe signals, WAFFLE ECIES (`WASafeDepsCrypto*`), called via dlsym from `libwhatsapp.so` | found |
| `librust.so` | OPAQUE / vesta client strings, `jni_registration` (unrelated JNI crate); no registration endpoint code | found / inferred |
| `libohai.so`, `libsodium.so`, `libvoprf-*.so`, `libtransparency.so`, `libvesta_client_jni.so` | no registration use found | found (absence) |
| `libSecureComponent.so` (consumer split), `libdgw-tigon-service.so` | not examined / role name-based | unknown |

`JniBridge` (`com/whatsapp/wamsys/JniBridge`) has 97 methods: 49 `static native jvidispatch<sig>` (Java ▶ C, first int/long arg is a selector; registered via `RegisterNatives`, stub VAs `0x444080..0x44ed20`) and 48 Java statics, 30 of them `jnidispatch<sig>` upcalls looked up by name. `X/0fP` (AndroidRegistration callbacks) is empty; results arrive through `X/NAr` / `X/Mz4`. The Java task class blocks on `CountDownLatch.await(60000 ms)` (`found`).

| JNI family / selector (stub VA) | Java task / caller | Native request | Tier |
|---------------------------------|--------------------|----------------|------|
| `IOOOOO` 0 (`0x44be40`) / 1 | `Mz7` / `O52.A06`, `O52.A0n` | `/v2/reg_onboard_abprop` / `/v2/challenge` | found |
| `IOOOOOOOOOO` 0 (`0x44c1b4`) / 1 | `MzC` (`O52.A0p`) / `MzB` | `/v2/exist` / `/v2/client_log` | found |
| `IIIIOOOOOOOOOOOO` (`0x44c758`) | `MzI` / `RequestCodeRepository` | `/v2/code` | found |
| `IOOOOOOOOOOOOO` (`0x44ce7c`) | `MzG` / `VerifyCodeRepository`, `O52.A0r/A0s` | `/v2/register` | found |
| `IIOOOOOOOOOO` (`0x44d204`) | `MzF` / `O52.A08` | `/v2/security` | found |
| `IOOOOOOO` 0..3 (`0x44d56c`) | `MzA`, `Mz8`, `MzH`/`MzE`, `Mz9` | `/v2/autoconf`, `/v2/wfs`, `/v2/consent`, `/v2/pre_pn_client_log` | found |
| `IOOOOOO` (`0x44de08`) / `IOOOOOOOOO` 0, 1 (`0x44e018`) | `Mz6` / `MzD` | `/v2/autoconf_verifier` / `/v2/device_logout_send`, `_fetch` | found |
| `IOOOO` 2 (`0x445ed0`) | `Mz5` / `O52.A0q` | `/v2/passkey_auth` | found |
| `IOO` 0, `IOOO` 0, `OOO` 0x10, `IIDOOOO` | `X/1W1.A04`, `O52.A0v`, `O52.A0W`, integrity-signals class | WCR manager init (`0x4710d8`, `0x451a74`); store the PQ last-resort prekey triple; native device / integrity signal map (`FUN_004579f4`); GPIA parameter generation (`0x4642d0`) | found |

Result upcalls: `NAr.A00` pre_pn log, `A01` client log, `A02` passkey_auth, `A03` fetch, `A04` send, `A05` challenge, `A06` wfs, `A07` abprop, `A08` consent, `A09` exist (largest), `A0A` code, `A0B` register (incl. `coexProducts`), `A0C` security, `A0D` autoconf, `A0E` autoconf_verifier (`found`; selector roles 1 and 8-0xb inferred).

| VA | Name (restored) | Function | Tier |
|----|-----------------|----------|------|
| `0x451a74` | `WCRManager_create` | loads registration id, identity / signed prekey, auth key | found |
| `0x467e3c`, `0x467fd8`, `0x467b08`, `0x4689ec` | `WCRBuildURL`, `_WCRRegistrationDoExecuteRequest`, `WCRCreateURLRequest`, `WCRBuildQueryString` | string-table host + path; enqueue on the MCI queue; POST with body `ENC=<enc>` and `&H=` when flag bit 0 is set (flag 0 for abprop, client_log, pre_pn log); percent-encoded joins | found |
| `0x468c18` | `WCREncryptQuery` | ephemeral X25519, ECDH with the embedded 32-byte key, AES-GCM (`0x489f44`), URL-safe Base64 | found |
| `0x46aaa0`, `0x46ac0c`, `0x46ae60`, `0x46b0cc` | `WCRAddCommonParams`, `WCRAddIdAndBackupToken`, `WCRAddKeyBundleParams`, `WCRAddTokenAndAdId` | `cc`, `in`, `lg`, `lc`, `fdid`, `expid`, `access_session_id`; `id`, `backup_token`; key bundle; `token`, `advertising_id` | found |
| `0x46b16c`..`0x46ec24` | status / login-type / response / reason / ban-field / method-name / `second_factor_methods` parsers | status set {`ok`, `sent`, `fail`, `attached`, `verified`}; login type {`new`, `existing`}; 14 method names (`any`, `sms`, `voice`, `flash`, `autoconf`, `wa_old`, `captcha`, `email_otp`, `passkey`, ...); reason parser has 49 values | found |
| `0x48cb78`, `0x48d154` | `_WCIRetryingHTTPCreateMCIURLRequest`, `_WCIRetryingHTTPDataCompletionHandler` | fronting rewrite of `{PATH}` / `{QS}`; retry on HTTP >= 500 / error, fallback host `vx.whatsapp.net`; max attempts and backoff not decoded | found / unknown |
| `0x488578`, `0x89e1bc` | `WCIDecryptString(idx)`, `curve25519_scalarmult` | string-table decryption; X25519 primitive | found (name inferred) |

Native-only status and reason vocabulary beyond the Kotlin bridge: status `verified`, method `captcha`, reasons `app_store_age`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `challenge_email_start`, `disabled`, `flash_disabled`, `old_platform`, `biz_not_allowed`, `code_checkpoint`, and keys `icdc_*`, `wa_device_id`, `devices`, `ent_access_token`, `ent_canonical_fbid`, `invited_user_hash`, `idv_token` (an ICDC device-list shape, apparently for an unreferenced path; `found` as set membership, interpretation inferred).

Encrypted native string table: `FUN_00488578(idx)` decrypts entry `idx` of a 104-entry table (AES-128-ECB via mbedTLS, key stored beside each entry; obfuscation, not secrecy, `inferred`). Decoded classes (`found`): the endpoint paths (all 16 Java paths except `/v2/invite_preview`; `/v2/acverify*` in neither), `https://v.whatsapp.net`, `ENC`, `H`; entries with no loader found in the dump (reachability `unknown`): `/v2/captcha_verify`, `/v2/fb_icdc_fetch`, `/v2/fb_register_v2`, `/3p/interop_reg`, `/3p/interop_msgr_reg`, three `reg-e2ee` hosts of the Meta family; WAM telemetry transport (not registration); root / emulator / monkey probe paths; APK-hash probe; integrity-signal keys (`_dh`, `_lh`, `_ln`, `_iln`, `_isb`, `_is`, `_icr`, `_das`, `hwfp`, `_p`, `_ip`, `_n`, `_gg`, `_acg`, `_acj`, `_gi`, `_gp`, `_ga`, `_ge`, `_gs`, `em`, `ai`, `ap`, `ae`, `mu`, `mp`, `bi`, `sv`, `sb`, `su`, `aid`, `did`).

Native signal map (`OOO` sel 0x10, `FUN_004579f4`) collects Google-signal copies (`_gg`, `_gi`, `_gp`, `_ga`, `_ge`, `_gs`), automation / boot id, `su` / emulator probes, library and app hashes, loaded-library hashes and `em` from WASafe (gated by WAJ config booleans). Values are not interpreted; which keys reach `/v2/*` requests is `unknown`. GPIA request attributes: `token`, `sha256`, `packageName`, `code`, `retries` (`0x465220`). Native crypto: same pinned server key and layout as 8.1; Curve25519 / XEdDSA through `libcurve25519.so` and mbedTLS (`WESCryptoProviderGcmEncrypt` `0x489f44`); ML-KEM-1024 prekey by `KEMKeyPair.generateNative` (`0x2e6e0c`); OPAQUE state machines (`WESOpaqueClient*`) in `libwhatsapp.so` / `librust.so`. No registration Noise handshake exists natively for the REST calls. Library findings: [WA_NATIVE_LIBS.md](WA_NATIVE_LIBS.md).

---

## 14. Pre-registration surface

### 14.1 Surfaces and deep links
| Surface | Runs when / network | Handle | Tier |
|---------|---------------------|--------|------|
| Install-referrer parse | first launch after Play install; none | `X/JyD` (Business `X/GtI`) | found |
| Deep links into registration | browser / SMS / Instagram link; none until `/v2/exist` | `DeepLinkActivity`, `X/Hsh` | found |
| EULA / ToS / privacy | state 0; none on accept (`tos_version` added to later requests) | `EULA`, `X/Nlw` | found |
| Phone entry and validation | state 1; `/v2/exist` after validation | `RegisterPhone`, `X/JRK`, `X/18d` | found |
| Pre-chatd AB props | around exist, daily; `/v2/reg_onboard_abprop` | `O52.A06`, `PreChatdABPropsUseCase`, `X/OWi` | found |
| Group-invite preview | invite link on fresh install; `GET /v2/invite_preview` | `X/NpY`, `X/OfY` | found |
| Consent / age | exist or code returns consent state; `/v2/consent` + MEX age ops | bridge `A06/A09/A0V`, `dobverification/*` | found |
| Network fallback | HTTP / connect failure; fronting hosts, `g-fallback`, user proxy | `RetryingHttpClient`, `X/1UD`, `X/0h5` | found |

Deep links (`found`): App Links alias `com.whatsapp.VerifyOtpDeepLink` for `https://v.whatsapp.com` and `https://b.whatsapp.com` ▶ `DeepLinkActivity`; `DEEP_LINK_WEB_SIGNUP` (6-digit code ▶ pref `web_registration_otp`, `context=web_registration`); `DEEP_LINK_SERVER_INVITE` (query `sc`, 10 alphanumerics ▶ `server_invite_otp`, `context=invite_registration`); `DEEP_LINK_UNBAN_OTP_AUTO_VERIFY` (query `ubc`, 6 digits ▶ `unban_otp`, `context=unban_registration`); `DEEP_LINK_USER_INVITE` (`/dl/code=<10 chars>`); proxy setup, chat-transfer code, code-linking and download-attribution links. Install-referrer keys include `utm_source`, `wame_code`, `1on1_invite_code`, `invite_code` (▶ `GET /v2/invite_preview type=public_group`), `event_code`, `org_invite_token` (▶ `type=org`), `qr_code`, `pre_reg_gc` (▶ `type=group_creation`), `wsu` (▶ `web_registration_otp`), `server_invite_code`, `unban_code`, `wa_web_visit_id`, `bct` (backup token), username-claim keys. Other filters: `WhatsAppVpcEntryActivity` (parent consent), `TpalOAuthRedirectActivity`, `cuif.ConsentActivity`; re-engagement receivers `EnterPhoneNumberNotificationReceiver`, `OnboardingIncompleteReceiver`, `RegRetryVerificationReceiver`, `PreRegNotificationLearnMoreReceiver`. Detail: [WA_DEEP_LINKS.md](WA_DEEP_LINKS.md), [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md).

Country detection and validation: `res/raw/countries.tsv` (243 rows x 24 columns; ISO code, calling code, MCC list, allowed lengths, trunk prefixes, format groups, ToS region column `row` / `eu` used by the advertising-id decision); validators `X/JRK.A00(cc, number)` (Business `X/GOM`) with an in-DEX libphonenumber copy; default country from the SIM; number-confirmation dialog before `/v2/exist` (`found`). EULA: privacy / terms links, region text, clock check (`EULA/clock-wrong`). Change number: `ChangeNumberOverview` ▶ `ChangeNumber`, `old_phone_number` on later calls, notify-contacts screens, `ChangeNumberManager.sendChangeNumber` (`X/1E4.A05`, notify stanza unknown). Delete account: `DeleteAccountActivity` / `DeleteAccountV2Activity`, IQ `urn:xmpp:whatsapp:account` `<remove>` (`X/0zM.A01`; response format unknown), cold-start state 6. Forgot PIN: `VerifyTwoFactorAuth.ForgotPinDialog`, `wipe_type` offline / full, wait from `wipe_wait`, `/v2/security` reset with `wipe_token`. Build expiry: static `Roadblocks/regularExpirationDate` (`X/0A7`) 2027-02-01 consumer, server-pushed `software_forced_expiration` overrides; `minSdkVersion 23`, `targetSdkVersion 37` (`found`).

### 14.2 `w:mex` operations around registration (doc_ids as in the research archive)

Pando persisted queries via `WaMexCallBuilder`; schema `whatsapp-android-mex` (www operations: `whatsapp-android-www`); doc_ids are the Android catalog values for 2.27.2.2 (`found`, checked against the 2.26.49.6 catalog). Variables marked "(source)" come from a third-party client source only; nested response fields are `unknown`; nothing is `tested`. Mutations kept their doc_id from older source values through 2.27.2.2; queries rotated. Full catalog and rotation history: [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md).

| Operation | doc_id (2.27.2.2) | Variables / response root | Tier |
|-----------|-------------------|---------------------------|------|
| `HasPasswordQuery` | `25386132944400003` | none; `xwa2_has_password` (source value `25379221318423478` stale) | found |
| `SetPasswordMutation` / `CheckPasswordMutation` / `DeletePasswordMutation` | `33855141324134176` / `26881928138061632` / `27247058691550586` | `input{password, old_password?}` (source); `xwa2_set_password`, `xwa2_check_password`, `xwa2_delete_password` | found |
| `GetRegMethodsInfoQuery` | `28676776871949577` | none; `xwa2_get_reg_methods_info`: `has_pin`, `password.has_password`, `eligibleForPinToPasswordUpgrade` | found |
| `GetTwofaQuery` / `SetTwofaMutation` | `27607098285573573` / `28092515560345874` | `device_id` (SHA-256 of a local string), `twofa_enabled` | found |
| `WaPasswordEncryptionKeyQuery`, `XfbWaCreatePasswordMutation`, `XfbWaChangePasswordMutation` (www) | `27318258844468227` / `36595298760118580` / `27534818572826036` | `encrypted_password` | found |
| `PasskeyExistResponseQuery` / `PasskeyListExistResponseQuery` | `29959071793682838` / `29302342196118997` | none; `xwa2_passkey_exist_response`, `xwa2_passkey_list_exist_response` (older source values stale) | found |
| `PasskeyRequestChallengeMutation` / `PasskeyVerifyChallengeMutation` / `PasskeyDeleteMutation` | `26311497405176139` / `26876394218624479` / `25225683640428243` | verify: `credential_id`, `authenticator_data`, `client_data_json`, `signature` (source); delete: `credential_id` | found |
| `RegistrationPasskeyStartRegisterMutation` / `FinishRegisterMutation` | `25415371271434748` / `24611221275218156` (plus `Enable` / `Disable` / `Clear` / `UpdateClientEncryptionStatus` `25147880151540247` / `27775237998742831` / `25111972538494859` / `24866837389649930`) | finish: `credential_id`, `attestation_object`, `client_data_json` (source) | found |
| `AddTrustedDeviceMutation` / `GetTrustedDevicesQuery` / `DeleteTrustedDeviceMutation` / `UntrustTrustedDeviceMutation` | `24522952587403287` / `27153479274308570` / `33867503889559538` / `26574930682133620` | `device_id`, `device_name`, `last_ts`, `latitude`, `longitude`; untrust `reason=REREG` (2.26.36.1); call site `RegTrustedDeviceGraphQLHelper` | found |
| `GetRegistrationUpsells` / `GetDynamicRegistrationUpsells` / `RegistrationUpsellShown` / `RegistrationDynamicUpsellShown` | `7568663459923361` / `28809288025418238` / `25896605016620945` / `25435755019399064` | `upsell_id`; `xwa2_dynamic_reg_upsells` (legacy names absent from smali: inferred) | found |
| `RegAccountTransferVerifyTokenMutation`, `GetWaOldResponse` | `7580940708621318`, `25784374561179853` | `token`; none (`expiry_tts`) | found |
| `GetAutoConfConfidenceChallenge` / `ValidateVerifierConfidence` | `25578301865133112` / `25879669248324812` | `autoconf_cf_last_ping`; `verifier_id`, `confidence`, `auth_challenge` | found |
| `AgeCollection` / `SubmitAge` / `GetAgeExperience` / `SetAgeExperienceMutation` | `28777969948525048` / `26049558371296621` / `39911998051779941` / `26051006311231325` | `input{birth_year, country?}` (source) | found |
| `GetUNKUAgeCollectionInfoQuery` / `WamoAfsAgeCollection` / `WaffleUserAgeCheckQuery` | `25889467174066434` / `26154657254175071` / `26764575806469446` | unknown (only the last has a call site) | found (1 of 3) |
| `TosSetResult`, `FetchUserNoticesByID`, `WamoFetchAdhocNoticeById` | `25225843213776555`, `24915568951426291`, `24836056786043942` | `tos_id`, `result`, `notice_stage`, `dependent_id`; `notice_ids` | found |
| `VpcRequestConsent` / `VpcDecideConsent` / `VpcRedeemConsent` | `29459387233691016` / `27431173896580682` / `30279632131623655` | `action`, `token`, `scopes` | found |
| `GenerateLinkingDataBundle`, `GetCacheableUnlinkedDataBundle`, `GetUnlinkedDataBundle`, `GetDsbInfo`, `GetUnpauseWithoutFoaNonce` | `29616293324638717`, `28227909353555527`, `27312253971806041`, `24832343819719050`, `29267872862838654` | none (NTA eligibility fields) | found |
| `WamoUserIdVersion` / `SetWamoUserIdVersion` | `7832084743535023` / `8148672891859281` | none / `version` | found |
| `WWWGetNonceForCompanionDevice`, `WWWExchangeNonceForAccessToken`, `WWWTradeNonceForAccessTokens`, `WWWCreateAccessToken`, `WWWCreateUser`, `WWWDeleteUser`, `WWWGetCertificates`, `WWWValidateCanonicalUser` | `24635485196143064`, `25727187160203620`, `24184092467936760`, `7956082757804344`, `8548056818544135`, `7989555047767245`, `26134625216181237`, `26336216866031557` | `nonce`, `nonces`, `user_id`, `input`, `token` (ACS token family) | found |
| `WWWTriggerAcountRecovery` (spelling is WhatsApp's) | `24896267680055094` | `phone_number` (source); `nonce_encryption_key`, `use_case`, `registration_trace_id`, `request_id` (app, [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) section 9) | found |
| `AccountLogoutMutation` / `AccountLoginMutation` | `26863447609979194` / `27298465499757127` | `enabled_biometric`; call site `LogoutManager` | found |
| `GetAccountEmailStateQuery` | `40577184611896434` | unknown; new in 2.27.2.2 (absent from the 49.6 catalog), smali string in `X/5OF`; registration link inferred from the name | found |
| `FetchReachoutTimelockQuery` / `RemoveAccountReachoutTimelock` | `28799938419666228` / `25040013452293167` | unknown | found |
| `GetPreRegGroupSetupQuery` / `GetPreRegGroupAddRequestsQuery` / `SendPreRegGroupInvitesMutation` | `30376131075307164` / `24289956657350147` / `29245962545093486` | `preRegGroupCreationCode`; `groupJid`, `phoneNumbers`, `emails` | found |
| `GetInviteInfo` / `GetWaMeLinkQuery` / `QRCodeScan` | `28739831402335149` / `28524705720558348` / `28094661400207385` | invite code from the referrer | found |
| `GuestMetaConfigFetchMutation` (www) / `MobileConfigFetchQuery` / `MobileConfigConsistencyLoggingQuery` | `29849076458110414` / `38808546565425547` / `40810973575156506` | `unit_type` | found |
| `ReportSimStatus` | `36650869897861120` | `sim_status`, `force_logout`, `device_network_state`, `source` + sim slot telemetry (`SimStatusMexReporter`) | found |
| `UserCountryCodeGet`, `WaVerifyDeepLinkQuery` (www), `OhaiKeyConfigQuery` | `28521691434198653`, `29667450026226787`, `24125252010416736` | `input` (lids); `platform`, `release_channel`, `url`; none (no reference from registration classes) | found |

Third-party-source-only ids (`GetImagineMeOnboarded` `25082125671408942`, `DeleteImagineMeOnboarding` `7106989772737677`) appear in no first-party catalog and not in 2.27.2.2; the same source hardcodes other ids for `SelfContactsQuery`, `SuggestedContactsV2`, `UsyncQuery` than the Android values `29166244983007672`, `29369474772663779`, `29124469490552615` (a third distinct value per build, so the "WA Web vs Android" explanation is unsupported). `CreateEnforcementAppeal` and contact operations (`ContactsUploadMutation`, `ContactsBackupMutation`, `ContactsBackupQuery`, `UserCountryCodeGet`): [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md), [WA_USYNC.md](WA_USYNC.md).

---

## 15. Changes versus 2.26.36.1 / 2.26.49.6
| # | Delta | Direction | Tier |
|---|-------|-----------|------|
| 1 | 16 `/v2/*` paths + `ENC` + `H` (XOR `0x12`); `/v2/acverify*` absent (also in 49.6); account-defence confirm via `/v2/device_logout_send` / `_fetch`; `reg_onboard_abprop` is the AB pre-fetch (was mis-mapped); `/v2/wfs` and `/v2/invite_preview` present (`invite_preview` added in 49.6) | corrected | found |
| 2 | Body `ENC=` (+ `&H=` + `Authorization`); per-endpoint policy map `NJz` / `NfT`; Kotlin retry client with fronting strategies and quadratic backoff (36.1 said "exponential") | new documentation | found |
| 3 | Key bundle on every bridge request except `pre_pn_client_log` (36.1: register only); `e_pq_last_resort_{id,val,sig}` only when all three are present (added in 49.6); `e_keytype` `{5}` re-read | corrected | found |
| 4 | `token` password input = package name + bundled resource (36.1: resource only) | corrected | found |
| 5 | `expid` = persisted `perf_device_id` (36.1: per-request random); `fdid` = `phoneid_id` random UUID; `fid` = `phoneyid_id\|ts` | corrected | found |
| 6 | Response `type`: `new` / `existing`; `login` instead of `new_jid`; status `verified` only in the native parser | corrected | found |
| 8 | New params since baseline: `client_metrics`, `gpia`, `cred_token`, `tos_version`, `entrypoint`, `old_phone_number`, SIM / device telemetry block, `recaptcha`, `vname`, `passkey_login_status`, `coex_*`, `lid_blocklist`, `sim_binding_warning`, `next_method_required` | new | found |
| 9 | UI package restructured under `app/`, `verification/`, `core/`, `ui/task/` (`com.whatsapp.registration.ui.task`, plain names; 36.1: `p152ui/task`); new `simbinding/*`, `RegLinkChoiceActivity`, `NtaPhoneNumberPicker`, `DeepLinkAutoVerifyUseCase`, `RequestServerDrivenOtpCodeBottomSheetFragment`, `PreChatdABPropsUseCase`, passkey / password / QP upsell classes | structural | found |
| 10 | Method choice is server-driven (`fallback_methods`, `recommended_method`, `num_visible_dbs_methods`); 15+ tokens vs sms / voice / flash / wa_old | expanded | found |
| 11 | Bridge letters reordered vs 36.1; `generateAuthCodeStandalone` / `verifyAuthCodeStandalone` absent | stale 36.1 table | found |
| 12 | LID lifecycle (`RegistrationManager/lid-lifecycle/*`): `login` and `lid` both required after register; chatd username may be the LID | new | found |
| 13 | Noise 12-pattern table unchanged; prologue `57 41 06 03` read in `X/1jx.A04` (earlier research archive sources disagreed on `[5,2]` vs `[5,3]`); edge header `45 44 00 01` | clarified | found |
| 15 | New `w:mex` op `GetAccountEmailStateQuery`; of the registration-area doc_ids only `SuggestedContactsV2` rotated again | new | found |
| 16 | Business 2.27.2.2 read for bridge, key bundle, push strings and behaviour (section 12); static build expiry 2027-02-01 | new | found |

Hosts unchanged (`v.whatsapp.net`); earlier trees 2.20 / 2.23 held full XOR URLs of 4 endpoints, 2.24+ base + relative paths, 2.25 added `rupload.facebook.com` (history). Registration-package class counts: 2.20.13 21, 2.23.10.74 45, 2.24.1.71 67, 2.25.20.83 146, 2.27.2.2 131. Class-id map across builds (by handle): endpoint table `X/Now` (2.27) / `X/LSC` (49.6) / `AbstractC40286Hkc` (36.1); key-bundle helper `X/NrP` / `X/LVl` / `C40430HnC`; Noise table `X/1l2` / `smali/X/1X5` / `C40491kT`; AuthKeyStore `X/18W` (Business `X/187`); URL table `X/0qC` (`X/0pz`); DNS map `X/WCo`; token `X/NVz` (`X/Ftd`); expiry `X/0A7` (`X/09v`). Version history across builds: [WA_VERSION_CHANGES.md](WA_VERSION_CHANGES.md).

---

## 16. Unknowns and open questions
| # | Item | Why unknown |
|---|------|-------------|
| U1 | Server behaviour of every endpoint: mandatory vs optional params, effect of omission, status / reason semantics beyond client strings, rate-limit values, wait ladders, caps; server-side use of `H`, `Authorization`, `token`, `gpia`, `cert`, key bundle, telemetry fields; acceptance of the plain-query fallback after an ENC exception | nothing sent, no capture |
| U2 | Live values and defaults of AB / config ids `0x60ba`, `0x60bb`, `0xa6ad`, `0xea9`, `0x859e`, `0x78e`, `0x81a..0x81f`, `0x9625`, `0x69ab`, `0x945e`, `0x9f31` (therefore whether Kotlin or WAMSYS is the production default, and the `H` signature / key algorithm at runtime); names of AB ids 41786, 47286, 35178, 30037, 30038, 30589, 32520, 39149, 36568, 38641, 14434, 42669, 16644; whether `0x63dd` is one flag or two | served at runtime / no catalog entry |
| U3 | Whether Tigon enforces the pin set for the registration POST; whether the POST resolves `v.whatsapp.net` through `X/1TI` + `X/WCo` fallback IPs; Tigon request timeout; whether `WAUserAgentInterceptor` rewrites the UA; duplicate-header behaviour; WAMSYS native retry policy | native stack, not decoded |
| U4 | Second flag selecting `/v2/security` vs via-register verification (besides AB `0x6667`); pair names added by `O52.A0n` (challenge) and `O52.A0s` (second factor) | arguments not traced |
| U5 | Keys of the native extras map (`jvidispatchOOO` sel 0x10) and which reach `/v2/*`; selectors 7 / 0xa; reachability of native-only `/v2/captcha_verify`, `/v2/fb_icdc_fetch`, `/v2/fb_register_v2`, `/3p/interop_*`, `reg-e2ee*` hosts | `RegisterNatives` dispatch, no loader in the dump |
| U6 | Layout of `WAJIntegrityCreateEncryptedStringUsingKey` output; names probed by `libwasafe.so`; status codes `0x564d01..0a`; `gpia` token-to-param transformation; AAD of the native AES-GCM call; ML-KEM key-generation entropy in JNI; serialization of the signed `e_pq_last_resort_val` | obfuscated / not read |
| U7 | Cipher of the password envelope `O52.A0L`, of 2FA PIN storage (`18c.A02`); source class of `foa_backup_token`; format of `appeal_token`, `dob`, `hasav`, `entered`, `image_blob`, `audio_blob`, `aux_attributes`, `param`, `ent_access_token`, `ent_canonical_fbid`, `passkey_aaguid`; blob structure of `client_capabilities` / `client_start_message` / `auth_response` / `encrypted_verifier_data` | partial reads, opaque or UI-set |
| U8 | State names of 6 (setter), 16, 27, 28, 30, 35, 48; setters of 55; status-2 branch of `Mxp.A4r`; reason mapping to exist status 23 vs 25; semantics of `link_choice`, `first_dbs_eligible`, `verify_pn_device`, `flash_type`; ordering of `second_factor_methods`; how `reset_method` is chosen | no unambiguous evidence, unlabelled ints / arrays |
| U9 | Whether the `verify_pn` IQ is active in production (`useEmailPNOtpIq` gate); `SetAuthkeyIq` shape; change-number notify stanza; delete-account `remove` response; exact URL shape of `wsu` / download links | gate not resolved, not extracted |
| U10 | Whether `/v2/acverify*` were the same calls under other names; `possible_migration` (not an exact string in 2.27.2.2); `RegAccountTransferRequestCodeMutation` (not found); `/v2/invite_preview` role beyond preview; whether the user proxy applies to `/v2/*` HTTP; whether any registration relay path exists | no older Java, absence only |
| U11 | Meaning of `rc`, `rc2`, `jest_e2e`, `suma`, `eu`, `pid`; "PAA" and "UNKU" expansions; silent-auth mechanics (TS.43, cellular binding, timeouts); SMS Retriever restart cap; account-transfer poll cap; whether 2.27.2.2 added a method beyond 7.1; whether `enc_*` push fields wrap the OTP | literals only / not re-read |
| U12 | Flash code = trailing digits of the caller number and its length; what `type=1` (`WA_TWO_FA_CONTACT_POINT`, removes `cc` / `in` from code and register) addresses; `GetAccountEmailStateQuery` variables, response and registration relation; variables and nested response fields of all mex operations (Argo-typed) | structure only / not extracted |
| U13 | Business server behaviour and `ClientPayload` differences; native `libwhatsapp.so` WCR behaviour on a current Android build; primary Signal DB layout in 2.27.2.2 | static diff only |


Residual conflicts between research archive angle files, resolved: attestation alias default (the config-default map and the dynamic alias builder hold different values, see 8.2); `fdid` origin (random UUID, `X/1d3`); Noise prologue (found in `X/1jx.A04`); `_gp` (absent in Java, present in the native string table); `0x60bb` (config bool feeding `O52.A0h` together with `0x60ba`); silent-auth timeouts reuse the Tigon constants `0x3a98` / `0x7530` (`0x1388` role unknown). A live-capture comparison of the ENC layout, the Noise schedule and `token` would be required for any `tested` upgrade.

---

## 17. Notes and limits

Static analysis only. No traffic was captured or intercepted; request serialization details, server thresholds and success behaviour are not observed. This report describes the shape of the registration protocol for documentation and defence. It contains no procedure to avoid verification, rate limits, bans or attestation and omits by design the recipe constants of `token`, key material, server public keys, keystore aliases and credentials. Own 2.27.2.2 checks cover the endpoint table, key bundle, 46 reason strings, response keys per bridge parser, push strings, native dumps, Business presence and mex doc_ids; everything else carries its older version tag.

Key distinctions:

| Do not confuse | With | Difference |
|----------------|------|------------|
| This report (`/v2/*` HTTPS) | companion pairing | companion devices connect to chatd with a null JID and pairing data; no OTP |
| `/v2/*` registration | `w:mex` account operations | different transport and ids; the mex set is account management around registration |
| `login` / `lid` in responses | `ent_*` fields | `login` is the phone-number JID; `ent_access_token` / `ent_canonical_fbid` belong to the Meta canonical user |
| `security_code` (registration lock PIN) | `code` (OTP) | both are posted to `/v2/register`; the PIN is the second round |
| `token` request param | `gpia` | `token` is a build proof; `gpia` is a Play Integrity token gated by AB `0xea9` |
| `H` + `Authorization` | `token` | hardware-backed request signature and chain vs per-build HMAC |
| Account-defence device confirmation | account recovery (`WWWTriggerAcountRecovery`) | the first moves a number to a new phone, the second re-creates Meta canonical credentials |
| `authkey` | `e_ident` | `authkey` is the chatd Noise static key, `e_ident` the Signal identity key |
| Native-only `/v2/captcha_verify`, `/3p/interop_*` strings | the 16-path Java table | present only in the encrypted native string table; reachability unknown |
