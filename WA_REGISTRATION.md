# WhatsApp Registration — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** phone-number registration of the Android primary client over the `/v2/*` HTTPS API (endpoint table, request and response fields per endpoint, OTP delivery methods and method selection, error reasons, wait and retry fields, device and integrity values sent, Signal key bundle), registration Noise handshake patterns, push-based code delivery, account-move second factor (`wa_old`), consent and age gate, post-register bootstrap, and the registration-area w:mex operations with 2.27.2.2 doc_ids

---

## 1. Overview

Registration of a primary phone is an HTTPS request/response protocol to `v.whatsapp.net`, not an XMPP/chatd exchange. The client posts a parameter set per step, the server answers JSON with `status` and `reason`. Only after `/v2/register` returns `status=ok` does the client open the chatd Noise connection to `g.whatsapp.net` (section 12). Everything below is static analysis (smali string checks, research archive evidence); nothing was observed on the wire.

| Part | What | Where documented |
|------|------|------------------|
| `/v2/*` REST API | 16 endpoints in the 2.27.2.2 table (section 2) | this report |
| OTP methods | `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `send_sms`, `silent_auth`, `passkey`, push-delivered code (section 4) | this report |
| Second factor, 2FA PIN, password, forgot-PIN wipe | same endpoints, `security_code` reason | [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) sections 3-5 |
| Attestation values (`gpia`, `regtime_ka`, key attestation) | extra request params | [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| Ban / appeal payloads in responses | `violation_type`, `appeal_token`, `custom_block_screen` | [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) |
| Relay providers and retry strategies for `v.whatsapp.net` | cloud-function relay, backoff | [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) section 7 |
| Pre-registration screens, deep links, ids sent before login | account-less surface | [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) |
| Noise handshake variants (XX / IK / ML-KEM-512) | chatd transport | [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md) |
| Companion (linked device) registration | different path, no `/v2/*` OTP | [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) |
| Registration-area w:mex operations (passwords, passkeys, upsells, age, ACS token) | section 14 | this report, ids also in [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md) |

Obfuscated ids rotate per build and carry a version tag. 2.27.2.2 holders re-resolved by string: endpoint table `X/Now` (`smali_classes12`), registration HTTP manager `X/O52`, key-bundle helper `X/NrP`, bridge `com.whatsapp.registration.core.http.KotlinRegistrationBridge` (unobfuscated name, 14482 smali lines consumer, 14475 Business). The report [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) names the 2.26.41.6 holders (`K49`, `AbstractC45307Jps`).

| Tier | Meaning here |
|------|--------------|
| `found` | string or wiring read in the 2.27.2.2 smali, or in research archive evidence at the version tagged |
| `inferred` | derived from names or code shape, not read as a value |
| `unknown` | not resolvable statically, or not re-read |

Evidence base: research archive `Protocols/mobile-registration/` (research at 2.26.36.1, re-verified 2026-12-10 against 2.26.49.6 and 2026-12-30 against 2.27.2.2) plus own 2.27.2.2 checks of endpoint table, key-bundle strings, reason strings, response-key reads per parser, push strings, Business presence. Nothing is `tested` on a live server.

---

## 2. Transport, hosts and endpoint table

### 2.1 Hosts

| Host | Use | Tier |
|------|-----|------|
| `v.whatsapp.net:443` | HTTPS REST `/v2/*` | found (literal in `smali_classes15/X/WCo`, `X/WuY`, and in `libwhatsapp.so`) |
| `g.whatsapp.net:443` (+ `g-fallback`) | Noise gateway (chatd after registration) | found (`smali/X/1UD` with the `e1`..`e16.whatsapp.net` DNS map, `X/WCo`) |
| `android.clients.google.com`, `mtalk.google.com:5228`, `firebaseinstallations.googleapis.com` | Google push registration used for push-delivered codes | inferred (third-party client; Play Services code, not in the APK) |

Both WhatsApp hosts are in the pinned-host lists of 2.26.36.1 (`found` there; not re-read in 2.27.2.2).

### 2.2 Request envelope

| Item | Value | Tier |
|------|-------|------|
| Method | POST, parameters as `name=value` pairs | inferred (exact serialization not captured) |
| Body protection | the encoded parameter string is sealed to a server public key shipped in the client (ephemeral X25519 + AES-256-GCM, body `ENC=<base64url>`); the literal `ENC` is present in the 2.27.2.2 endpoint class `X/Now`, the construction comes from a working third-party client | literal found; construction `inferred` (third-party client), not re-read |
| Byte parameters | `authkey`, `e_*`: Base64 URL-safe, no padding; `id`, `backup_token`, `foa_backup_token`, `wipe_token`: percent-encoding; `expid`: UUID as 16 bytes big-endian then Base64url | found (2.26.36.1 builder `C40638HrQ`), not re-read |
| Stack selection | Kotlin bridge vs native `wamsys` client, chosen by config 24762 / flag 24763 | found (2.26.41.6, see [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.1) |
| Retry | `RetryingHttpClient`: at most 4 attempts, strategies `ORIGINAL`, `HOST`, `PROXY`, `DOMAIN_FRONTING` | found (2.26.41.6, see [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) 7.3) |

### 2.3 Endpoint table (XOR 0x12 decoded, 2.27.2.2)

The paths are stored as strings XOR-ed with `0x12` and decoded at runtime (`found`; same scheme as 2.26.36.1 `AbstractC40286Hkc`, 2.26.49.6 `X/LSC`). The 2.27.2.2 class `X/Now` decodes to exactly 16 paths plus the literal `ENC`:

| Path | Bridge method (2.27.2.2 obfuscated name) | Role | Tier |
|------|------------------------------------------|------|------|
| `/v2/exist` | `performSameDeviceCheck` (`A0A`) | account state of the number, eligible methods, wait times, second-factor methods | found |
| `/v2/code` | `generateAuthCode` (`A08`) | request an OTP for a `method` | found |
| `/v2/register` | `registerPhoneNumber` (`A07`) | submit the code (and `security_code`) plus key bundle | found |
| `/v2/security` | `verifySecurityCode` (`A0B`) | legacy 2FA PIN path (flag 26215 off) | found (2.26.41.6 gate) |
| `/v2/challenge` | `challengeRequest` (`A0F`) | extra challenge round | found |
| `/v2/consent` | `makeConsentRequest` (`A06`), `sendConsentResult` (`A09`), parser `A0V` | consent and age gate | found |
| `/v2/autoconf` | `makeAutoconfRequest` (`A0E`) | auto-configuration (silent verification) | found |
| `/v2/autoconf_verifier` | `makeAutoconfVerifierRequest` (`A0I`) | verifier step of autoconf | found |
| `/v2/passkey_auth` | `passkeyAuth` (`A0J`) | passkey assertion login | found |
| `/v2/wfs` | `wfsAuth` (`A0H`) | Meta SSO ("WFS") auth | found |
| `/v2/reg_onboard_abprop` | `performABPropCheck` (`A0G`) | pre-chatd AB props (`ab_key`, `ab_hash`) | found |
| `/v2/device_logout_send`, `/v2/device_logout_fetch` | `sendAccountDefenceDeviceConfirmation` (`A0D`), `fetchAccountDefenceDeviceConfirmation` (`A0C`) | old-device confirmation on an account move (section 13) | found for paths and method tags; which path each method calls: inferred |
| `/v2/client_log`, `/v2/pre_pn_client_log` | `sendClientFunnelLog` (`A03`), `sendPrePNClientFunnelLog` (`A04`) | funnel telemetry, the pre-number variant sends only the phone id | found |
| `/v2/invite_preview` | not mapped to a bridge method | added in 2.26.49.6 | found (path); role unknown |
| `/v2/acverify_request`, `/v2/acverify` | none | listed in the 2.26.36.1 table; absent as plain or XOR string in 2.26.49.6 and 2.27.2.2 | removed or re-addressed, unknown |

Bridge method letters changed between builds (2.26.36.1: `verifySecurityCode` = `A0C`; 2.27.2.2: `A0B`). The log tags `KotlinRegistrationBridge/<name>` are the stable anchor.

---

## 3. Flow and state machine

| # | Step | Endpoint | Evidence |
|---|------|----------|----------|
| 1 | EULA accepted, phone entered (`RegisterPhone`: `cc`, `in`) | none | found (`master_tos_accepted` pref in 2.26.36.1) |
| 2 | Pre-chatd AB props fetched (`ab_key`, `ab_hash`; response also `exp_cfg`, `sim_check`) | `/v2/reg_onboard_abprop` | found |
| 3 | Account state and method eligibility for the number | `/v2/exist` | found |
| 4 | Optional shortcuts: passkey login if `passkey_auth_challenge` is present; silent verification via `/v2/autoconf` | `/v2/passkey_auth`, `/v2/autoconf` | found |
| 5 | User or server picks a `method`; code requested | `/v2/code` | found |
| 6 | Branches: `/v2/challenge`, `/v2/consent`, device confirmation (section 13) | see 2.3 | found |
| 7 | Code submitted; for an account with a second factor `reason=security_code` and a second `/v2/register` with `security_code` | `/v2/register` | found (2.26.41.6 for the second round) |
| 8 | `status=ok`: `login`, `lid`, `edge_routing_info`, ... parsed; chatd Noise connection opens | `/v2/register` then `g.whatsapp.net` | found / inferred (section 12) |

An existing account is not a separate API: the same `exist` / `code` / `register` calls serve it, with extra response fields (`possible_migration`, `acc_tr_eligible`, `wa_old_eligible`; see [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.2). Order of steps 4-6 is `inferred` from the parser set and screens; the server decides which branch applies.

Screen order (inferred from class names, `found` for the classes): tablet intro (`RegTabletIntroActivity`) > EULA > phone entry (`RegisterPhone`) > verification (`VerifyPhoneNumber` / flash-call / email screens) > 2FA method sheet (`Dynamic2faMethodSelectionBottomSheet`) > PIN (`VerifyTwoFactorAuth`) > name and photo (`RegisterName`) > permission primers > upsells. Changing an existing number uses `ChangeNumber` / `ChangeNumberNotifyContacts` in the same package family (2.26.36.1, `found`).

---

## 4. OTP methods and method selection

### 4.1 `method` values

| `method` | Delivery | Client classes (2.27.2.2 unless tagged) | Tier |
|----------|----------|------------------------------------------|------|
| `sms` | text message with code; Play SMS Retriever auto-read | `app/verifyphone/*`, `SMSRetrieverAppInactiveReceiver` (exported, GMS `SEND` permission), alarm `RegRetryVerificationReceiver` | found |
| `voice` | voice call reading the code; reCAPTCHA handler on this path | `recaptcha/VoipRecaptchaClientHandler` (present in 2.27.2.2) | found; reCAPTCHA role `inferred` from the class name (2.26.36.1 map) |
| `flash` | flash call: an incoming call whose caller number carries the code (`cli_*` fields) | `app/flashcall/*`; permissions `READ_CALL_LOG`, `ANSWER_PHONE_CALLS`, `MANAGE_OWN_CALLS`, `CALL_PHONE` in the manifest | found; caller-id mechanism `inferred` |
| `wa_old` | code delivered inside the number's existing WhatsApp on the old phone | fields `wa_old_eligible`, `wa_old_wait`, `wa_old_length`, `wa_old_device_name` | found (fields) |
| `email_otp` | code to the recovery email, also via link `v.whatsapp.com/<code>` or `whatsapp://r?c=<code>` | `verification/email`, fields `email_otp_eligible`, `email_otp_wait`, `email_otp_length`, `email` | found; link handling in [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) 4.2 |
| `send_sms` | user sends an SMS to a number given by the server (`send_sms_number`) | `verification/sendsmstowa`, `app/sendsmstowa`; fields `send_sms_eligible`, `send_sms_wait` | found; direction (user to WhatsApp) `inferred` from class name `SendSmsToWa` |
| `silent_auth` | carrier-side silent verification, no user input | `verification/silentauth/VerifySilentAuthUseCase` (string `ipification` present); fields `silent_auth_eligible`, `carrier_silent_auth_eligible`, `silent_auth_ts_43_eligible`, `silent_auth_uri`, `ts_43_cred`, `ts_43_nonce` | found (strings); TS.43 digital-credential and cellular-binding mechanics from the 2.26.36.1 map, not re-read in 2.27.2.2 |
| `passkey` | FIDO2 assertion at `/v2/passkey_auth` | `verification/passkey`; `passkey_auth_challenge`, `passkey_credential` in `exist` / `code` responses; `credential_create`, `cred_token` in the passkey response | found |
| `password` | account password envelope in the code position | [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6 | found there |
| push-delivered | OTP arrives as a silent push, not in any HTTP response (section 11) | `GcmListenerService`, `push_token`, `push_code` | found (Android side) |

The value set `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `password`, `passkey`, `send_sms` is the 2.26.41.6 list of the server-driven sheet (`RequestServerDrivenOtpCodeBottomSheetFragment`); not re-read in 2.27.2.2 (`unknown` whether a method was added). `second_factor_methods` additionally carries `twofac_pin`, `oauth_email`, `wipe_full`, `wipe_offline` ([WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6).

### 4.2 Who selects the method

| Mechanism | Detail | Tier |
|-----------|--------|------|
| Server eligibility | `/v2/exist` returns per-method `*_eligible`, `*_wait`, `*_length` fields (section 8); the client only offers eligible methods | found (field names); gating logic `inferred` |
| Server ordering | `recommended_method`, `fallback_methods`, `num_visible_dbs_methods`, `first_dbs_eligible` (response of `exist` / `code`) | found (keys); UI use `inferred` |
| Server-driven sheet | `RequestServerDrivenOtpCodeBottomSheetFragment` renders the server's list | found (2.26.36.1 / 2.26.41.6) |
| Server-forced next step | `next_method`, `next_method_required` (code and register responses); reason `next_method` | found (keys) |
| Client fallbacks | after a failure the client offers another method; `flash_disabled`, `sms_required` steer it | `inferred` from reasons |
| Silent paths before any user choice | `autoconf`, `passkey_auth` | found |

Client request fields that shape method choice: `method`, `context`, `token` (from a previous response), `clicked_education_link`, `manage_call_permission`, `call_log_permission` (flash), `client_start_message`, `advertising_id`, `prefer_sms_over_flash` (literal in `X/O52`), `education_screen_displayed` (literal in `RequestCodeRepository`), both 2.27.2.2.

---

## 5. Request fields

Literals present in `KotlinRegistrationBridge` and `X/O52` in 2.27.2.2 (`found`). Which request carries which field was not re-traced per endpoint for all of them; the endpoint column states only what the research archive traced (2.26.36.1 / 2.26.41.6).

| Group | Fields | Notes |
|-------|--------|-------|
| Number and locale | `cc`, `in`, `lg`, `lc` | country calling code, national number, language, country; `lg`/`lc` from `Locale` (2.26.36.1) |
| Device identity | `id`, `fdid`, `expid`, `access_session_id`, `backup_token`, `foa_backup_token`, `advertising_id`, `pid` | `id` and `backup_token` are persisted random bytes; `expid` is a UUID; `fdid` a device fingerprint UUID (2.26.36.1, generation site of `fdid` unknown) |
| OTP | `method`, `code`, `context`, `token`, `auth_response`, `reason`, `entered`, `mistyped`, `push_token`, `push_code` | `token` is also a build proof (section 6) |
| Second factor | `security_code`, `reset`, `wipe_token`, `credential`, `cred_token`, `wipe`, `poll_2fa` | see [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6-3.7 |
| Flash call | `clicked_education_link`, `manage_call_permission`, `call_log_permission` | sent on `/v2/code` (2.26.41.6) |
| Autoconf | `client_capabilities`, `encrypted_verifier_data`, `feo2_query_status`, `cred_token` | `feo2_query_status` is also in `X/O52` |
| Consent and age | `consent`, `consent_id`, `consent_version`, `consent_decision`, `consent_entrypoint`, `dob`, `age_lower_bound`, `age_source`, `supports_paa`, `parent_verification`, `create_paa` | section 9 |
| Telemetry | `action_taken`, `event_name`, `current_screen`, `previous_screen`, `client_metrics`, `source`, `entrypoint`, `exist_entrypoint`, `request_source`, `language_selector_time_spent`, `language_selector_clicked_count`, `tos_version` | funnel logs and attribution |
| Business / coex | `coex_products`, `coex_usecase`, `is_eu_smb`, `is_meta_verified` | SMB and co-existence flows; semantics `inferred` from names |
| Web / invite | `web_registration`, `web_registration_otp`, `invite_registration`, `server_invite_otp`, `server_invite_otp_consumed`, `unban_otp`, `unban_registration`, `nta_nonce`, `nta_registration` | literals in `X/O52`; flows not traced |

A 2.26.36.1 inventory counts 43 params passed to the request builder plus the telephony set passed as a map. The minimal set per endpoint is `unknown` (needs a capture).

---

## 6. Device and integrity values sent

| Value | Param | Source | Tier |
|-------|-------|--------|------|
| Phone id | `fdid` (and pref `phoneid_id`) | UUID, first launch | found (2.26.36.1) |
| Device registration identity | `id` | Block Store value `perf_device_id`, fallback local `backup_token` file | found (2.26.36.1) |
| Recovery link | `backup_token`, `foa_backup_token` | random token stored encrypted at rest (`backup_token` / `backup_token_v2` files); `backup_token_error`, `backup_token_source`, `backup_token_retrieval_error` report failures | found literals; generation 2.26.36.1 |
| Advertising id | `advertising_id` | Google Advertising ID | found |
| Telephony | `mcc`, `mnc`, `sim_mcc`, `sim_mnc`, `sim_state`, `simnum`, `sim_type`, `network_radio_type`, `network_operator_name`, `sim_operator_name`, `roaming_type`, `cellular_strength`, `hasinrc`, `device_name` | `TelephonyManager` (MCC/MNC by regex on operator string, 2.26.36.1) | found literals in `X/O52`; per-endpoint use unknown |
| Device state | `device_ram`, `first_api_level`, `airplane_mode_type`, `airplane_mode_on`, `is_foa_fdid_app_installed`, `tmobile_exp`, `preloads_app_manager_id`, `preloads_attribution`, `downloader_stub`, `was_activated_from_stub` | system properties and install source | found literals; meaning `inferred` from names |
| Permission state | `read_phone_permission_granted`, `call_log_permission`, `manage_call_permission` | runtime permission checks | found literals |
| Client-origin proof | `token` | MAC over the app signing certificate, the `classes.dex` digest and the phone number, keyed from a resource bundled in the APK; build-specific | found (2.26.36.1 `C40419Hmz`), not re-read in 2.27.2.2: `unknown` whether unchanged |
| Play Integrity | `gpia` | Standard Integrity token, gated by ab-prop **3753** (default `false`), cloud project `293955441834` | found, see [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) 3.2; server enforcement unknown |
| Key attestation | `regtime_ka` (job tag in `X/O52`) | static-alias keystore attestation handed to native code | found (tag); consumer unknown, see [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| reCAPTCHA | `recaptcha` | reCAPTCHA Enterprise result when present | found (literal also in `BanAppealExistRequester`) |
| SIM binding | `sim_binding`, `sim_check`, `sim_binding_warning`, `sim_status`, `pref_cached_sim_status` | `SIMBIND` log tag in `performSameDeviceCheck`; `sim_check` read from the AB-prop response; `CheckIfReinstalledTask` | found literals; mechanism `inferred` |
| AB state | `ab_key`, `ab_hash`, `offline_ab`, `pref_pre_chatd_ab_hash`, `exp_cfg` | `/v2/reg_onboard_abprop` | found |
| Noise static key | `authkey` | client chatd Noise static public key, binds registration to the Noise identity used later | found (2.26.36.1); public half `inferred` |
| Signal bundle | `e_*` | section 7 | found |
| Fraud / reinstall | `rc`, `rc2`, `pid`, `jest_e2e`, `suma`, `eu` | literals in `X/O52` | found; meaning `unknown` |

Which of these the server weighs, rejects on or only logs is `unknown`. This report does not describe how to produce or alter any of them.

---

## 7. Signal registration key bundle

Attached to `/v2/register` by the helper `X/NrP` (2.27.2.2; `X/LVl` in 2.26.49.6, `C40430HnC` in 2.26.36.1). All values are public material plus one signature; no private key is uploaded.

| Param | Content | Tier |
|-------|---------|------|
| `authkey` | chatd Noise static public key (AuthKeyStore, `client_static_keypair` in `keystore.xml`) | found; public half `inferred` |
| `e_ident` | libsignal identity public key, Curve25519, 32 bytes | found |
| `e_keytype` | curve type, value `{5}` (Curve25519) | found 2.26.36.1; not re-read in 2.27.2.2 |
| `e_regid` | registration id, 4 bytes | found |
| `e_skey_id` | signed-prekey id, 3 bytes | found (width 2.26.36.1) |
| `e_skey_val` | signed-prekey public, 32 bytes | found |
| `e_skey_sig` | signature of the signed prekey (XEdDSA, 64 bytes); null check message `signedPreKey signature is null` | found (message in `X/NrP`); algorithm `inferred` |
| `e_pq_last_resort_id`, `_val`, `_sig` | post-quantum last-resort prekey id, public, signature | found (new in 2.26.49.6, present in `X/NrP` 2.27.2.2); semantics `inferred` |

Local storage of the same material: `axolotl.db` (`identities`, `signed_prekeys`, `prekeys`, `kyber_prekeys`), see [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md).

---

## 8. Responses per endpoint (2.27.2.2)

Keys read from the JSON result inside each bridge parser (`JSONObject.opt*` with a literal key, `found`). Types and units were not tabulated; meaning is `inferred` from the key name unless noted. All parsers share `status` and `reason`.

| Endpoint (parser, 2.27.2.2 letter) | Keys read |
|------------------------------------|-----------|
| `/v2/exist` (`parseSameDeviceCheckResponse`, `A0A`) | `login`, `lid`, `is_device_trusted`, `retry_after`, `server_time`; waits `sms_wait`, `voice_wait`, `wa_old_wait`, `email_otp_wait`, `send_sms_wait`, `silent_auth_wait`, `flash_wait`; lengths `sms_length`, `voice_length`, `wa_old_length`, `email_otp_length`; eligibility `wa_old_eligible`, `email_otp_eligible`, `silent_auth_eligible`, `silent_auth_ts_43_eligible`, `carrier_silent_auth_eligible`, `send_sms_eligible`, `acc_tr_eligible`, `first_dbs_eligible`; `email`, `wa_old_device_name`; `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait`; `passkey_auth_challenge`, `passkey_credential`; `flash_type`, `cli_cc`, `cli_prefix`, `cli_match_length`; `silent_auth_uri`; `autoconf_type`, `autoconf_cf_type`; `link_choice`, `verify_pn_device`, `source_acct`, `server_start_message`; `need_chat_restore_pn_verify`, `first_party_migration_initiated`, `fpm_initiated_cross_platform`; `second_factor_methods`, `fallback_methods`, `recommended_method`, `num_visible_dbs_methods`; `pending`, `consent_id`, `consent_version`; `paa_role`, `paa_pending`; `coex_products`, `coex_usecase`, `lid_blocklist`, `is_eu_smb`; ban and upgrade: `in_app_ban_appeal`, `appeal_token`, `violation_type`, `violated_policy`, `violation_reason`, `version_upgrade`, `custom_block_screen` |
| `/v2/code` (`parseGenerateAuthCodeResponse`, `A08`) | `login`, `lid`, `retry_after`, `length`, `code`; waits `sms_wait`, `voice_wait`, `wa_old_wait`, `flash_wait`, `silent_auth_wait`, `send_sms_wait`, `email_otp_wait`; `param`; flash `cli_filter`, `cli_cc`, `cli_prefix`, `cli_match_length`, `flash_timeout`; `notify_after`; `next_method`; `send_sms_number`; `email`, `email_otp_eligible`; `uri`; `code_list`; `image_blob`, `audio_blob`, `aux_attributes` (challenge media); `auth_challenge`, `passkey_auth_challenge`, `passkey_credential`; `ts_43_cred`, `ts_43_nonce`; `wipe_token`, `reset_method`, `wipe_type`; `autoconf_type`; `second_factor_methods`, `fallback_methods`, `recommended_method`, `num_visible_dbs_methods`; `lid_blocklist`, `is_eu_smb`; ban and upgrade keys as above |
| `/v2/register` (`parseRegisterPhoneResponse`, `A07`) | `login`, `lid`, `retry_after`, `guess_wait`, `min_poll`, `server_time`, `edge_routing_info`; `voice_length`, `sms_length`, `sms_wait`, `voice_wait`, `flash_wait`; `next_method_required`; `security_code_set`; `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait`, `wipe_expiry_time`; `wa_ac_machine_id`; `ent_access_token`, `ent_canonical_fbid`; `secure_verifier`; `passkey_credential`, `passkey_aaguid`, `password_manager`; `second_factor_methods`, `fallback_methods`, `is_device_trusted`; `autoconf_type`; `pending`, `consent_id`, `consent_version`; `paa_role`, `paa_pending`; `sim_binding_warning`; `coex_usecase`, `lid_blocklist`, `need_chat_restore_pn_verify`, `first_party_migration_initiated`, `fpm_initiated_cross_platform`; ban and upgrade keys |
| `/v2/security` (`parseSecurityCodeResponse`, `A0B`) | `login`, `lid`, `guess_wait`, `server_time`, `min_poll`, `wipe_*`, `reset_method`, `security_code_set`, `wa_ac_machine_id`, `passkey_credential`, `consent_id`, `consent_version`, `paa_role`, `paa_pending`, `coex_*`, ban and upgrade keys |
| `/v2/challenge` (`parseChallengeResponse`, `A0F`) | `login`, `challenge`, `retry_after` |
| `/v2/consent` (`parseConsentResponse`, `A0V`) | `login`, `lid`, `pending`, `retry_after`, `consent_id`, `consent_version`, `appeal_token`, `paa_link_token`, `paa_role`, `paa_pending`, `age_source`, `parent_verification`, `jurisdiction`, `lid_blocklist`, `first_party_migration_initiated`, `fpm_initiated_cross_platform` |
| `/v2/autoconf` (`parseAutoconfResponse`, `A0E`) | `register_start_message`, `attribute_list`, `version_upgrade`, `custom_block_screen` |
| `/v2/autoconf_verifier` (`parseAutoconfVerifierResponse`, `A0I`) | `version_upgrade`, `custom_block_screen` |
| `/v2/passkey_auth` (`parsePasskeyAuthResponse`, `A0J`) | `login`, `credential_create`, `cred_token` |
| `/v2/wfs` (`parseWfsAuthResponse`, `A0H`) | `login`, `lid`, `wa_ac_machine_id` |
| `/v2/reg_onboard_abprop` (`parseABPropCheckResponse`, `A0G`) | `ab_key`, `ab_hash`, `exp_cfg`, `sim_check` |
| device confirmation (`A0C`, `A0D`) | `login`, `lid`, `retry_after`, `first_party_migration_initiated`, `fpm_initiated_cross_platform` |

Status values seen in code and research archive: `ok`, `fail`, `sent`, `verified`. `new_jid` (named in older research archive text) has no hit in the registration classes in 2.26.49.6 or 2.27.2.2; do not treat it as a registration response key.

---

## 9. Consent, age gate and ban payloads

| Item | Detail | Tier |
|------|--------|------|
| Consent gate | `/v2/consent`; parser `A0V` reads `consent_id`, `consent_version`, `age_source`, `parent_verification`, `jurisdiction`, `paa_link_token`; request carries `consent`, `consent_decision`, `consent_id`, `consent_version`, `dob`, `supports_paa` | found (keys); semantics `inferred` |
| Age reasons in the `/v2/register` enum | `consent`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `consent_minor`, `app_store_age`, `consent_parent_linking_ineligible`, `consent_parent_linking_already_registered` | found (all present in 2.27.2.2 smali) |
| Parent-linked account fields | `paa_role`, `paa_pending`, `paa_link_token`, `create_paa`, `supports_paa`; screen `RegisterAsDependentActivity` (2.26.36.1) | found (keys); "PAA" expansion unknown |
| Age mex operations | `AgeCollection`, `GetAgeExperience`, `SetAgeExperienceMutation`, `SubmitAge`, `GetUNKUAgeCollectionInfoQuery` (section 14) | found |
| Ban / block in registration responses | `violation_type`, `violated_policy`, `violation_reason`, `appeal_token`, `in_app_ban_appeal`, `custom_block_screen`, `version_upgrade`; block screen `app/parole/CustomRegistrationBlockActivity` (2.26.36.1) | found; state machine in [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) |

Teen-side and sponsor-side consent after registration: [WA_TEEN_ACCOUNTS.md](WA_TEEN_ACCOUNTS.md).

---

## 10. Error reasons, wait fields and rate limits

### 10.1 `/v2/register` reason enum (46 values)

Enum in 2.26.36.1 (`HJR`, 46 values, `found`). In 2.27.2.2 every one of the 46 strings occurs in the registration smali (`found`; `old_platform`, `code_checkpoint`, `consent_*` variants and `challenge_email_start` each in one class). Meanings are `inferred` from names; the client's reactions (screen, retry) were mapped only for the rows marked in section 3.5 of [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md).

| Group | Reasons |
|-------|---------|
| Code entry | `incorrect`, `format_wrong`, `length_long`, `length_short`, `mismatch`, `missing`, `stale`, `bad_token`, `invalid_skey`, `bad_param`, `missing_param` |
| Guess and send limits | `too_many_guesses`, `guessed_too_fast`, `too_many`, `too_many_all_methods`, `too_recent`, `reset_too_soon` |
| Routing and provider | `no_routes`, `provider_timeout`, `provider_unroutable`, `temporarily_unavailable`, `ab_server_error`, `waiting_for_sms` |
| Method steering | `next_method`, `send_sms`, `sms_required`, `flash_disabled`, `code_checkpoint` |
| Second factor and account move | `security_code`, `second_code`, `device_confirm_or_second_code`, `challenge`, `challenge_email_start` |
| Policy and eligibility | `blocked`, `not_allowed`, `limited_release`, `biz_not_allowed`, `old_version`, `old_platform` |
| Consent and age | `consent`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `consent_minor`, `app_store_age`, `consent_parent_linking_ineligible`, `consent_parent_linking_already_registered` |

### 10.2 Rate-limit and wait signals found

The server's thresholds, windows and per-number or per-device accounting are `unknown`. What the client receives and stores:

| Signal | Where | Meaning (inferred from names) | Tier |
|--------|-------|-------------------------------|------|
| `retry_after` | `exist`, `code`, `register`, `challenge`, `consent`, device confirmation | time before another attempt | found (key); unit unknown |
| `sms_wait`, `voice_wait`, `flash_wait`, `wa_old_wait`, `email_otp_wait`, `send_sms_wait`, `silent_auth_wait` | `exist`, `code`, `register` | per-channel cooldown before the next request | found (keys); unit unknown |
| `guess_wait` | `register`, `security` | cooldown after wrong guesses (reasons `too_many_guesses`, `guessed_too_fast`) | found |
| `min_poll`, `notify_after` | `register`, `exist`, `code` | polling interval and notification delay for pending steps (device confirmation, silent paths) | inferred |
| `wipe_wait`, `wipe_expiry_time`, `server_time` | `exist`, `register`, `security` | forgot-PIN cooldown; client maps it to four states, see [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.7 | found |
| `*_length` | `exist` | expected code length | found |
| Client retry | `RetryingHttpClient`, backoff `clamp(r * (n*n - 1) * 4 * 1000, 0, 60000)` ms, result codes 2, 5, 7, 12 non-retryable | transport retry, not a server limit | found 2.26.41.6, see [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) 7.3 |
| Pre-register reminders | alarms `RegRetryVerificationReceiver`, `OnboardingIncompleteReceiver`, `EnterPhoneNumberNotificationReceiver` | local re-engagement, not limits | found |

---

## 11. Push-based code delivery

The code can arrive over the platform push channel instead of SMS or voice (`found` for the Android linkage in 2.26.36.1, key strings re-found in 2.27.2.2).

| Step | Detail | Tier |
|------|--------|------|
| 1 | client sends `push_token` (FCM registration token from pref `c2dm_reg_id`) on `/v2/exist`; `push_token` literal in `X/O52` | found (2.27.2.2) |
| 2 | server sends a silent FCM data message; `GcmListenerService` (`FirebaseMessagingService`, `smali_classes8`) reads the map key `registration_code`; the same service reads encrypted-payload keys `enc_p`, `enc_iv`, `enc_c`, `enc_t` | found; whether the encrypted fields wrap the code: unknown |
| 3 | value stored in pref `registration_push_notif_code` (strings in `X/O52`, `RequestCodeRepository`, `X/OYW`) | found |
| 4 | client returns it as `push_code` in the code request (`RequestCodeRepository`); the pref is cleared after the exist check | found (clearing: 2.26.36.1) |

Firebase identity: sender id and app id in `res/values/strings.xml` (`gcm_defaultSenderId` = project number `293955441834`, `google_app_id`) are identical in consumer and Business 2.27.2.2 (`found`); the same project number is the Play Integrity cloud project ([WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md)). The Google check-in / installations / MCS handshake and the iOS (APNS `regcode`) variant come from a third-party reference client; they are not in this APK and `inferred` only. They are not reproduced here.

---

## 12. After `/v2/register`

| Step | Detail | Tier |
|------|--------|------|
| 1 | `login` becomes the self JID, plus `lid`, `server_time`, `edge_routing_info`, `security_code_set`, `wa_ac_machine_id`; stored in registration prefs (`registration_jid`, `self_lid`, `registration_state`) | found (keys 2.27.2.2; pref names 2.26.36.1) |
| 2 | `RegistrationCompletedReceiver` (exported, `REGISTRATION` signature permission) broadcasts completion; sister-app signal `com.whatsapp.SMBRegistrationCompleted` | found |
| 3 | chatd Noise connection to `g.whatsapp.net:443`, routed by `edge_routing_info`; first login of a fresh account carries registration data instead of a plain login | `inferred` (native transport, not the registration Java) |
| 4 | one-time prekey upload (IQ `xmlns="encrypt"`), prekey count and digest checks, passive/active switch, md and usync IQs, props, presence | `inferred` order, from a working third-party client |
| 5 | app-state bootstrap (`syncd_prefs`, `sync.db`), name and photo (`RegisterName`), trusted-device registration (`AddTrustedDeviceMutation`, section 14), passkey and email upsells | found / inferred |

Noise patterns for the chatd handshake (XX, IK, `XXkem`, `XXkem-FS`, `XXkemEph`, `IKkem`, `IKkem-FS`, `IKkem2` and fallback variants, ML-KEM-512 hybrid): 12-entry table in `X/1l2` (2.27.2.2, `found`); detail in [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md). Mobile prologue `WA` + version bytes (`[5,2]` / `[5,3]` conflict across research archive sources): written in the socket/native layer, `unknown` for 2.27.2.2.

---

## 13. Account move (`wa_old`) and account-defence

Registering a number that is active on another phone triggers a second-factor requirement (`found` 2.26.36.1, strings re-found in 2.27.2.2).

| Item | Detail | Tier |
|------|--------|------|
| Trigger | `/v2/register` with the first `wa_old` code answers `reason=device_confirm_or_second_code`, then `second_code` | found |
| Path A: old-device confirmation | bridge `sendAccountDefenceDeviceConfirmation` (log tag `device_confirm_send`, class `X/OhH` in 2.27.2.2); a "confirm moving phones" notice appears on the old phone; the new client polls; screen `app/accountdefence/DeviceConfirmationRegistrationActivity` | found (strings, classes); wire body `inferred` |
| Path B: second code | a second code over a different channel (`/v2/code` `method=sms|voice|flash`), submitted through the same `code` / `security_code` field; no dedicated param | found (2.26.36.1); wire `inferred` |
| Old-device side | `OldDeviceMoveAccountNoticeActivity`, `OldDeviceMoveAccountConfirmationDialogFragment`, `OldDeviceSecureAccountActivity`, `OldDeviceSecureAccount2FaActivity` | found (2.26.36.1) |
| Pre-account information in `/v2/exist` | `email` (masked recovery email), `wa_old_device_name`, `wa_old_eligible`, `possible_migration`, shown only when the server includes them | found (keys in `A0A`: `email`, `wa_old_device_name`, `wa_old_eligible`); eligibility rule server-side, unknown; `possible_migration` not found as an exact string in 2.27.2.2 |
| Related transfer paths | `AccountTransferManager` (`RegAccountTransferVerifyTokenMutation`, flag-gated `acc_tr_eligible`), `AccountTransferReceiver` (`START_ACCOUNT_EXPORT`, requires secure keyguard), direct migration providers between consumer and Business installs | found; `RegAccountTransferRequestCodeMutation` not found in 2.27.2.2 |
| Removed addressing | `/v2/acverify_request`, `/v2/acverify` | not in the 2.26.49.6 or 2.27.2.2 table; new addressing of the account-defence confirm unknown |

---

## 14. Registration-area w:mex operations

Operations on the `w:mex` IQ transport that belong to account setup. doc_ids are the Android catalog values for 2.27.2.2 (`Querys/mex/research/2.27.2.2`, `found`), checked against the 49.6 catalog. Variables and response roots come from a third-party client source (`baron-baileys-v2` `REGISTRATION_MEX_IDS`), `found in` that source only; nested response fields are `unknown`. Nothing here is `tested`. Mutations kept the same doc_id from the older source value through 2.27.2.2; queries rotated (pattern, not a rule). Full catalog and rotation history: [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md).

### 14.1 Password, passkey, trusted device

| Operation | doc_id (2.27.2.2) | Variables (third-party source) | Response root | Note |
|-----------|-------------------|--------------------------------|---------------|------|
| `HasPasswordQuery` | `25386132944400003` | none | `xwa2_has_password` | source value `25379221318423478` is stale |
| `SetPasswordMutation` | `33855141324134176` | `input{password, old_password?}` | `xwa2_set_password` | |
| `CheckPasswordMutation` | `26881928138061632` | `input{password}` | `xwa2_check_password` | |
| `DeletePasswordMutation` | `27247058691550586` | `input{password}` | `xwa2_delete_password` | |
| `PasskeyExistResponseQuery` | `29959071793682838` | none | `xwa2_passkey_exist_response` | source value `25188064727509430` stale |
| `PasskeyListExistResponseQuery` | `29302342196118997` | none | `xwa2_passkey_list_exist_response` | source value `26930537423220681` stale |
| `PasskeyRequestChallengeMutation` | `26311497405176139` | none | `xwa2_passkey_request_challenge` | |
| `PasskeyVerifyChallengeMutation` | `26876394218624479` | `credential_id`, `authenticator_data`, `client_data_json`, `signature` | `xwa2_passkey_verify_challenge` | assertion fields |
| `PasskeyDeleteMutation` | `25225683640428243` | `credential_id` | `xwa2_passkey_delete` | |
| `RegistrationPasskeyStartRegisterMutation` | `25415371271434748` | none | `xwa2_reg_passkey_start_register` | |
| `RegistrationPasskeyFinishRegisterMutation` | `24611221275218156` | `credential_id`, `attestation_object`, `client_data_json` | `xwa2_reg_passkey_finish_register` | attestation fields |
| `RegistrationPasskeyEnableMutation` / `DisableMutation` / `Clear` | `25147880151540247` / `27775237998742831` / `25111972538494859` | none | `xwa2_reg_passkey_enable` / `_disable` / `_clear` | |
| `RegistrationPasskeyUpdateClientEncryptionStatusMutation` | `24866837389649930` | `encryption_enabled` | `xwa2_reg_passkey_update_encryption_status` | |
| `AddTrustedDeviceMutation` | `24522952587403287` | `device_id`, `device_name` (2.26.36.1) | `xwa2_add_trusted_device` | call site `RegTrustedDeviceGraphQLHelper` |
| `UntrustTrustedDeviceMutation` | `26574930682133620` | `reason=REREG` (2.26.36.1) | `xwa2_untrust_trusted_device` | |

The older `/v2/passkey_auth` path is the one the registration screen uses for passkey login in 2.26.41.6 ([WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) section 7).

### 14.2 Upsells, age, linking data, WAMO, ACS token

| Operation | doc_id (2.27.2.2) | Variables | Response root |
|-----------|-------------------|-----------|---------------|
| `GetRegistrationUpsells` | `7568663459923361` | none | `xwa2_dynamic_reg_upsells` |
| `GetDynamicRegistrationUpsells` | `28809288025418238` | none | `xwa2_dynamic_reg_upsells` |
| `RegistrationUpsellShown` / `RegistrationDynamicUpsellShown` | `25896605016620945` / `25435755019399064` | `upsell_id` | `xwa2_reg_dynamic_upsell_shown` |
| `RegAccountTransferVerifyTokenMutation` | `7580940708621318` | `token` | `xwa2_reg_account_transfer_verify_token` |
| `AgeCollection` | `28777969948525048` | none | `xwa2_age_collection` |
| `GetAgeExperience` | `39911998051779941` | none | `xwa2_get_age_experience` |
| `SetAgeExperienceMutation` | `26051006311231325` | `input{birth_year, country?}` | `xwa2_set_age_experience` |
| `SubmitAge` | `26049558371296621` | `input{birth_year, country?}` | `xwa2_submit_age` |
| `GetUNKUAgeCollectionInfoQuery` | `25889467174066434` | none | `xwa2_get_unku_age_info` |
| `GenerateLinkingDataBundle` | `29616293324638717` | none | `xwa2_waffle_generate_linking_data_bundle` |
| `GetCacheableUnlinkedDataBundle` / `GetUnlinkedDataBundle` / `GetDsbInfo` | `28227909353555527` / `27312253971806041` / `24832343819719050` | none | `xwa2_get_cacheable_unlinked_bundle` / `xwa2_get_unlinked_bundle` / `xwa2_get_dsb_info` |
| `WamoUserIdVersion` / `SetWamoUserIdVersion` | `7832084743535023` / `8148672891859281` | none / `version` | `xwa2_wamo_user_id_version` / `_set` |
| `WWWGetNonceForCompanionDevice` | `24635485196143064` | none | `xwa2_ent_get_canonical_ent_device_nonce` |
| `WWWExchangeNonceForAccessToken` | `25727187160203620` | `nonce` | `xwa2_www_exchange_nonce_for_access_token` |
| `WWWTradeNonceForAccessTokens` | `24184092467936760` | `nonces` | `xwa2_www_trade_nonce_for_access_tokens` |
| `WWWCreateAccessToken` / `WWWCreateUser` / `WWWDeleteUser` | `7956082757804344` / `8548056818544135` / `7989555047767245` | `nonce`, `user_id` / `input` / none | `xwa2_www_create_access_token` / `_create_user` / `_delete_user` |
| `WWWGetCertificates` | `26134625216181237` | none | `xwa2_www_get_certificates` |
| `WWWTriggerAcountRecovery` (spelling is WhatsApp's) | `24896267680055094` | `phone_number` (source); `nonce_encryption_key`, `use_case`, `registration_trace_id`, `request_id` (app, [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) section 9) | `xwa2_www_trigger_account_recovery` |
| `WWWValidateCanonicalUser` | `26336216866031557` | `token` | `xwa2_www_validate_canonical_user` |
| `ValidateVerifierConfidence` / `GetAutoConfConfidenceChallenge` | `25879669248324812` / `25578301865133112` | `verifier_id`, `confidence` / none | `xwa2_autoconf_validate_confidence` / `xwa2_autoconf_request_confidence_challenge` |
| `TosSetResult` | `25225843213776555` | `tos_id`, `result` | `xwa2_tos_set_result` |
| `GetAccountEmailStateQuery` | `40577184611896434` | unknown | unknown |

Notes: `GetAccountEmailStateQuery` is new in 2.27.2.2 (absent from the 49.6 catalog; smali string in `X/5OF`); its link to registration is `inferred` from the name. `GetImagineMeOnboarded` (`25082125671408942`) and `DeleteImagineMeOnboarding` (`7106989772737677`) appear only in the third-party source and in no first-party catalog (also absent in 2.27.2.2). The same source hardcodes different ids for `SelfContactsQuery`, `SuggestedContactsV2` and `UsyncQuery` than the Android catalogs; Android 2.27.2.2 values are `29166244983007672`, `29369474772663779`, `29124469490552615` (a third distinct value per build, so the "WA Web vs Android" explanation is unsupported). Contact-related operations (`ContactsUploadMutation`, `ContactsBackupMutation`, `ContactsBackupQuery`, `UserCountryCodeGet`) are listed in [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md) and [WA_USYNC.md](WA_USYNC.md). Pre-registration use of MEX without a user session: [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) section 8.

---

## 15. Version deltas

| Change | 2.26.36.1 | 2.26.49.6 | 2.27.2.2 | Tier |
|--------|-----------|-----------|----------|------|
| Endpoint table class | `AbstractC40286Hkc` | `X/LSC` | `X/Now` (`smali_classes12`) | found |
| `/v2/acverify_request`, `/v2/acverify` | present | absent | absent | found |
| `/v2/invite_preview` | absent | present | present | found |
| `/v2/wfs` | `wfsAuth` method | not confirmed in the research archive 49.6 text | present in `X/Now` | found |
| Key bundle | 7 params | + `e_pq_last_resort_{id,val,sig}` | same 10 params (`X/NrP`) | found |
| Key-bundle helper class | `C40430HnC` | `X/LVl` | `X/NrP` | found |
| Noise pattern class | `C40491kT` | `smali/X/1X5` | `X/1l2` (`smali_classes2`) | found |
| Repository package | `p152ui/task` | not re-read | `com.whatsapp.registration.ui.task` (plain names) | found |
| Mex doc_ids (this area) | baseline | 28 match / about 24 queries rotated vs older values | only `SuggestedContactsV2` rotated again | found |
| New mex op | n/a | n/a | `GetAccountEmailStateQuery` | found |
| Business app | not read | not read | same bridge, key-bundle and push strings present (`smali_classes9` / `X/GDH`) | found (presence only) |

---

## 16. Key distinctions

| Do not confuse | With | Difference |
|----------------|------|------------|
| This report (`/v2/*` HTTPS) | Companion pairing | companion devices connect to chatd with a null JID and pairing data; no OTP ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)) |
| `/v2/*` registration | `w:mex` account operations | different transport and ids; the mex set is account management around registration |
| `login` / `lid` in responses | `ent_*` fields | `login` is the phone-number JID, `ent_access_token` / `ent_canonical_fbid` belong to the Meta canonical user |
| `security_code` (registration lock PIN) | `code` (OTP) | both are posted to `/v2/register`; the PIN is the second round |
| `token` request param | `gpia` | `token` is a build proof; `gpia` is a Play Integrity token gated by prop 3753 |
| Account-defence device confirmation | account recovery (`WWWTriggerAcountRecovery`) | the first moves a number to a new phone, the second re-creates Meta canonical credentials |
| `authkey` | `e_ident` | `authkey` is the chatd Noise static key, `e_ident` the Signal identity key |

---

## 17. End-to-end flow

```
[Client]                                   [v.whatsapp.net]                 [g.whatsapp.net]
   │  EULA, phone entry (cc, in)                  │                                │
   │ ── /v2/reg_onboard_abprop (ab_key, ab_hash) ─▶│                                │
   │ ── /v2/exist (ids, telephony, push_token) ───▶│ eligibility, *_wait, methods   │
   │ ◀─ status, second_factor_methods, passkey_auth_challenge                       │
   │        ├─ passkey: /v2/passkey_auth ─────────▶│ login, cred_token              │
   │        ├─ silent:  /v2/autoconf ─────────────▶│ (carrier / TS.43 path)         │
   │ ── /v2/code method=sms|voice|flash|wa_old|email_otp|send_sms ─▶│               │
   │ ◀─ length, *_wait, cli_*, next_method, send_sms_number         │ (code out of band: SMS, call, push, email)
   │        ├─ /v2/challenge, /v2/consent, device confirmation      │               │
   │ ── /v2/register (code, method, authkey, e_* bundle, ids) ─────▶│               │
   │ ◀─ status=fail reason=security_code | device_confirm_or_second_code | ...      │
   │ ── /v2/register (security_code) ─────────────▶│                                │
   │ ◀─ status=ok login, lid, edge_routing_info, security_code_set                  │
   │                                               │                                │
   │ ── Noise handshake (authkey as static) ───────────────────────────────────────▶│
   │ ── prekey upload, app-state bootstrap, RegisterName, trusted device ──────────▶│
   ▼
```

---

## 18. Notes / limits

Static analysis only. No traffic was captured or intercepted; request serialization, server thresholds and success behaviour are not observed. This report describes the shape of the registration protocol for documentation and defence; it contains no procedure to avoid verification, rate limits or bans, and omits the build-proof recipe constants, key material, server public keys and credentials by design.

| Item | State |
|------|-------|
| Scope of own 2.27.2.2 checks | endpoint table, key-bundle strings, 46 reason strings, response keys per bridge parser, push strings, Business presence, mex doc_ids; everything else carries its older version tag |
| Request serialization (`ENC=` construction, headers, `WaMsysRequest`) | third-party client only; literal `ENC` found; construction unknown for 2.27.2.2 |
| `token` build-proof recipe | read in 2.26.36.1; not re-read in 2.27.2.2; unknown |
| Mobile Noise prologue bytes (`[5,2]` vs `[5,3]`) | research archive sources disagree; native layer; unknown |
| `e_keytype` value `{5}`, `e_skey_id` width | 2.26.36.1 only; not re-read |
| Per-endpoint required request fields | unknown (needs capture); only literal presence is known |
| Units and server thresholds of `*_wait`, `retry_after`, `guess_wait`, `min_poll`, `notify_after` | unknown |
| Server-side weighing of `gpia`, `regtime_ka`, `token`, SIM binding, `rc`, `rc2`, `jest_e2e`, `suma` | unknown |
| Meaning of `rc`, `rc2`, `jest_e2e`, `suma`, `eu`, `pid` | unknown (literals only) |
| `/v2/acverify*` successor addressing | unknown |
| `/v2/invite_preview` role | unknown |
| `/v2/exist` fields `possible_migration`, `new_jid` | `possible_migration` not found as an exact string in 2.27.2.2; `new_jid` not a registration key |
| `RegAccountTransferRequestCodeMutation` | named in 2.26.36.1 notes, not found in 2.27.2.2 smali or catalog; unknown |
| `generateAuthCodeStandalone` / `verifyAuthCodeStandalone` | names are research archive inference, no log tag in 2.26.49.6 or 2.27.2.2; unknown |
| Silent-auth mechanics (TS.43 credential, cellular binding, timeouts) | 2.26.36.1 map; strings re-found, mechanism not re-read |
| Method list completeness | 2.26.41.6 server-driven sheet values; additions in 2.27.2.2 not checked |
| Whether `enc_*` push fields wrap the OTP | unknown |
| Google push handshake and iOS APNS side | third-party client, not in the APK, `inferred`, not exercised |
| Variables and nested response fields of mex operations | unknown (Argo-typed; roots from third-party source) |
| `GetAccountEmailStateQuery` variables, response and registration relation | unknown / inferred |
| "PAA" and "UNKU" expansions | unknown |
| Post-register chatd stanza order | inferred from a working third-party client, native transport not read |
| Native `libwhatsapp.so` registration code (wamsys path) | not read for 2.27.2.2 |
| Business 2.27.2.2 | presence of bridge, key bundle and push strings only; no per-endpoint diff against consumer |
| `X/O52` request-key literals per endpoint (grouping in section 5) | grouping from research archive and names; not traced per call site |
