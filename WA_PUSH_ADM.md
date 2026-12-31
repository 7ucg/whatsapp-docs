# WhatsApp Push Notifications and Amazon Device Messaging — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** Android push delivery channels (FCM/GCM, Meta FBNS preload, the removed Amazon Device Messaging path), token registration and storage, the `urn:xmpp:whatsapp:push` config IQs, push payload encryption key, incoming push parsing (`nt` types), push-delivered registration OTP, logout push handling, and what changed in 2.27.2.2

---

## 1. Overview

WhatsApp Android receives wake-up and content pushes over up to three provider channels. The persistent chatd socket (see `WA_NOISE_TRANSPORT.md`) carries all real stanzas; push is the out-of-band path that wakes a stopped client, delivers a short (optionally encrypted) hint, or carries a registration OTP.

| Channel | Provider | Client entry point (2.27.2.2) | Present 2.27.2.2 | Tier |
|---------|----------|-------------------------------|------------------|------|
| FCM (log label `GCM`) | Google Firebase Cloud Messaging | `com.whatsapp.infra.push.GcmListenerService extends FirebaseMessagingService`, `RegistrationIntentService`, `FirebaseInstanceIdReceiver` | yes, consumer and Business | `found` |
| FBNS (log label `FBNS`) | Meta Facebook Notification Service, via a preloaded Meta system app | `com.whatsapp.infra.push.WAFbnsPreloadReceiver` (`com.facebook.rti.fbns.intent.RECEIVE`), token manager `X/20c` | yes, consumer and Business; client side only, the FBNS service itself is not in the APK | `found` |
| ADM (Amazon Device Messaging) | Amazon | none | **no**: no SDK classes, no receiver, no permission, no `assets/api_key.txt`; the string `adm` survives only as a push-config platform enum value (section 4.3) | `found` (absence) |
| HMS / Xiaomi / OPPO / vivo vendor push | various | none | no SDK package path in any smali dir; the only `huawei` manifest entries are launcher badge permissions (section 2.3) | `found` (absence) |

Push is used for four jobs (all `found` unless noted):

| Job | Mechanism | Section |
|-----|-----------|---------|
| Wake for messages / calls | FCM data message, `nt` = `message`, `group_message`, `voip_call_offer_1on1`, `voip_call_offer_group`, `call_terminate` | 6 |
| Registration OTP | silent FCM data message with `registration_code`, echoed back as `push_code` | 8 |
| Unblocking (fallback IPs, config, proxy list) | `nt` = `unblocking` | 6.3, `WA_CENSORSHIP_CIRCUMVENTION.md` section 5.3 |
| Logout / account removal housekeeping | `LogoutPushManager` disable/re-enable, `<clear>` push config | 9 |

Cross-links instead of duplication: unblocking payload fields live in `WA_CENSORSHIP_CIRCUMVENTION.md` (written against 2.26.41.6, transports listed there as `ADM`, `GCM`, `FBNS`; section 7 corrects that for 2.27.2.2); the `/v2/*` registration flow and `push_token` placement are in `WA_ACCOUNT_SECURITY.md`; the manifest export surface (including the ADM receiver removal) is in `WA_ACCOUNT_LESS_SURFACE.md`; stanza namespaces in `WA_XML_STANZAS.md` (`urn:xmpp:whatsapp:push`, "Push-notification tokens").

Evidence basis: research archive evidence for 2.26.36.1 (registration push loop, Cobalt cross-reference), 2.26.38.10/2.26.41.6 (ADM key), 2.26.49.6 and 2.27.2.2 (ADM absence). Everything tagged `2.27.2.2 check` was re-read directly in the 2.27.2.2 apktool trees (consumer and Business) for this report. All analysis is static.

---

## 2. Manifest surface (2.27.2.2)

### 2.1 Push components

| Component | Type | Exported | Gate | Notes |
|-----------|------|----------|------|-------|
| `com.whatsapp.infra.push.GcmListenerService` | service | no | intent `com.google.firebase.MESSAGING_EVENT` | FCM message sink; extends `FirebaseMessagingService` (smali_classes8) |
| `com.google.firebase.messaging.FirebaseMessagingService` | service | no, `directBootAware` | `MESSAGING_EVENT` | library default entry, also declared |
| `com.whatsapp.infra.push.RegistrationIntentService` | service | no | `BIND_JOB_SERVICE` | token fetch / config re-send job (smali_classes2) |
| `com.google.firebase.iid.FirebaseInstanceIdReceiver` | receiver | yes | `com.google.android.c2dm.permission.SEND` | `com.google.android.c2dm.intent.RECEIVE`, meta `FINISHED_AFTER_HANDLED` = true |
| `com.whatsapp.infra.push.WAFbnsPreloadReceiver` | receiver | yes | none; category `com.whatsapp` | action `com.facebook.rti.fbns.intent.RECEIVE` |
| `com.google.firebase.components.ComponentDiscoveryService` | service | no | none | registrars: FirebaseMessaging(+Ktx), FirebaseInstallations(+Ktx), datatransport |
| `com.google.firebase.provider.FirebaseInitProvider` | provider | no | none | authority `com.whatsapp.firebaseinitprovider` (Business: `com.whatsapp.w4b.firebaseinitprovider`) |

All `found`, `2.27.2.2 check`. Business `com.whatsapp.w4b` carries the same set (same class names, same FCM project, section 3.1).

### 2.2 Permissions

| Permission | Use | Present |
|------------|-----|---------|
| `com.google.android.c2dm.permission.RECEIVE` | FCM receive (legacy c2dm permission, still requested) | consumer, Business |
| `android.permission.POST_NOTIFICATIONS` | Android 13+ notification runtime permission | consumer, Business |
| `android.permission.WAKE_LOCK` | push processing wakelock | consumer |
| `android.permission.FOREGROUND_SERVICE*` | typed foreground services | consumer |
| `com.amazon.device.messaging.permission.RECEIVE` | ADM receive | **absent** |
| `com.whatsapp.permission.RECEIVE_ADM_MESSAGE` (`PKG.permission.RECEIVE_ADM_MESSAGE`) | ADM custom permission | **absent** (no longer declared, see `WA_ACCOUNT_LESS_SURFACE.md`) |
| `PKG.permission.C2D_MESSAGE` | old GCM custom permission | not present |

### 2.3 Absence checks (2.27.2.2 check, `found`)

| Check | Result |
|-------|--------|
| `assets/api_key.txt` (Amazon ADM JWT) | absent, consumer and Business (no `api_key*` in `assets/`) |
| smali grep for `com/amazon/device/messaging`, `ADMMessageReceiver`, `RECEIVE_ADM` | 0 hits, all dirs and manifest |
| smali grep for `com/huawei/hms`, `com/xiaomi/mipush`, `com/heytap/msp`, `com/vivo/push` | 0 hits |
| `huawei` in manifest | 3 entries, all `com.huawei.android.launcher.permission.{READ_SETTINGS,WRITE_SETTINGS,CHANGE_BADGE}` (launcher icon badge, not push) |
| remaining Amazon strings | `com.amazon.venezia` installer allowlist (`X/JQo`, rotated from `X/J1l` at 2.26.49.6) and `in.amazon.mShop.android.shopping` `<queries>` entry (consumer line 96, Business line 100); neither is push-related |

---

## 3. FCM registration path

### 3.1 Firebase identity (`found`, 2.27.2.2 check)

| Value | Resource (`res/values/strings.xml`) | Notes |
|-------|-------------------------------------|-------|
| GCM sender id / project number `293955441834` | `gcm_defaultSenderId` | same value in consumer and Business |
| Firebase app id `1:293955441834:android:7373a2d0bdfa3228` | `google_app_id` | same value in consumer and Business |
| Firebase project id `whatsapp-messenger` | `project_id` | |
| Firebase API key | `google_api_key`, `google_crash_reporting_api_key` | value not reproduced here (embedded key, by address only) |
| `firebase_analytics_collection_deactivated` = true | manifest `<meta-data>` | Firebase Analytics collection off |

The same project number is the Play Integrity cloud project number (2.26.36.1 research archive evidence, `setCloudProjectNumber`); see `WA_CLIENT_INTEGRITY.md`. Both builds ship the same Firebase app id, so the Business client registers its token under the consumer Firebase app (`found` in resources; effect on server routing `unknown`).

### 3.2 Token lifecycle (2.27.2.2 check, `found` unless noted)

| Step | Class (2.27.2.2) | Behaviour |
|------|------------------|-----------|
| Trigger | `RegistrationIntentService` (base `X/1zU`, work body `X/1zT`) | job service; logs `RegistrationIntentService/onHandleWork/finished`; unknown intent action logs `GCM: registration intent action was unknown` |
| Firebase init | `X/1zT` | `GCM: Init firebase success:` |
| Token fetch | `X/1zT` `blockThreadAndGetToken` | blocks a worker thread on the Firebase task; watchdog tag `gcm-get-token-stuck` (timeout constant `0x1e` = 30, unit not resolved) |
| Token result | `X/OHd` | reads `registrationId` from the result intent; logs `GCM: token retrieved successfully`, `GCM: successful token fetch returned null`, `RegistrationIntentService/token updated` |
| Persist | `X/OHd` | writes `c2dm_reg_id` (token string) and `c2dm_app_vers` (int, app version at registration time) |
| New token detected | `X/OHd` | logs `GCM: sending client config due to new token`, sets `saved_gcm_token_server_unreg` = true until the server has the token, then sends the push config IQ (section 4) |
| Other re-send reasons | `X/OHd` | `GCM: sending client config due to new muted chats`, `... due to calling push payload version` (config re-sent when mute state or call push payload version changes) |
| Stale token | `X/1zT` | `GCM: verifying tokenUnregisteredOnServer deleting savedToken` |
| Security failure | `RegistrationIntentService.A04` | `SecurityException` whose message contains `com.google.android.c2dm.permission.RECEIVE` or `process is bad`: logs `GCM: security exception caught; switching to long-connect` and calls `X/1e7.A03` (clears GCM registration prefs); client then relies on the persistent socket instead of push |

### 3.3 Where the token goes (`found`, 2.27.2.2 check)

| Sink | Class | How |
|------|-------|-----|
| Push config IQ `<config>` for platform `gcm` | `X/E2r` (consumer), `X/DIF` (Business) | section 4 |
| Registration `push_token` (attested `/v2/*` calls) | `X/O52` (RegistrationHttpManager) | reads `c2dm_reg_id`, puts `push_token` into the request map (UTF-8 bytes length-checked) |
| Logout push disable | `LogoutPushManager` | reads `c2dm_reg_id`; log `/no gcm token available, skipping` when empty |
| Multi-account | `X/9YP` (`AddAccountNavigator`) | `executeAddAccountFlow/pushId is null` / `is not null`, `updatePushConfigForCurrentAccount` |

---

## 4. Push config IQs (`urn:xmpp:whatsapp:push`)

The namespace `urn:xmpp:whatsapp:push` ("Push-notification tokens") is one of 29 prefixed namespace literals (`WA_XML_STANZAS.md`). Three builders were located in 2.27.2.2 (`found`); stanza attribute names are literals in the builders, the response shapes are `unknown`.

### 4.1 Set config (`X/E2r.A00`, Business `X/DIF`)

Builder log line: `Sending config for platform:`. Node shape (reconstructed from the builder's literals; schema-style validators with min/max ranges):

| Element | Attribute / child | Type / range seen in code | Meaning (as named) |
|---------|-------------------|---------------------------|--------------------|
| `<iq type="set" xmlns="urn:xmpp:whatsapp:push">` | | | request |
| config child (`config`) | `id` | string (the token / registration id) | push registration id |
| | `platform` | enum `adm`, `fbns`, `gcm` | provider channel |
| | `pkey` | string, range `0..` bounded | push payload key material (section 5) |
| | `num_acc` | integer up to 2^53-1 | number of accounts on the device |
| | `app_mute` | integer, bounds `0x40` / `0x400` seen | app-wide mute settings flag |
| | `settings` | integer | push settings bitfield (semantics unresolved) |
| | `voip_payload_type` | integer | call push payload version (cf. log `calling push payload version`) |
| (validator constants) | enum of 4 numeric strings and enum `0`,`1`,`2` | | meaning unresolved (section 12) |

Which field maps to which validator range was read from the builder constants; exact attribute/child nesting was not traced node by node (`inferred` for the layout above, `found` for each literal's existence).

### 4.2 Get config (`X/1od`)

`<iq type="get" xmlns="urn:xmpp:whatsapp:push"><config version=...></iq>`; class `X/1od extends X/0T1` takes one string (the `version` attribute value). `found`; the response consumer was not traced.

### 4.3 Clear config (`X/Jyh`, Business `X/Buh`)

Log line `Sending clear config for platform:`; node `<iq type="set" xmlns="urn:xmpp:whatsapp:push"><clear platform=...>`. The call site is inside the account-removal flow (`RemoveAccountActivity`, with a `MultiAccountRevokeAccount` MEX call in the same class; doc id `25846242091639661`, research archive `Querys/mex/managed-account.md`). It is passed `gcm`. The platform validator for `clear` is a sorted 14-value enum (`gcm` is index 6 of it):

| Value | Reading (inferred from names; not documented in code) |
|-------|--------------------------------------------------------|
| `fbns` | Meta FBNS (this client) |
| `gcm` | Google FCM (this client) |
| `apple`, `apple_dev`, `apple_inhouse` | iOS APNS production / development / enterprise builds |
| `ent` | enterprise build |
| `fb` | Facebook-family app |
| `smbi`, `smbi_dev` | iOS Business app production / development |
| `web` | web push |
| `wns` | Windows notification service |
| `worki`, `worki_dev`, `worki_inhouse` | Workplace-family iOS variants |

`adm` is **not** in the `clear` enum, while it is in the set-config enum (4.1, 4.4). `found` for the literals, `inferred` for every reading in the right column.

### 4.4 ADM leftover (2.27.2.2 check)

The `adm` literal remains in the set-config platform enum (`X/E2r`, values `adm`, `fbns`, `gcm`) although no ADM client code ships and the `clear` enum (4.3) has no `adm`. State: `found` (the literal); that the enum is a shared server-schema enum rather than a live client path is `inferred`. No code path in the checked trees selects `adm`.

---

## 5. Push payload encryption key

`PushEncryptionHelper` (`X/NtU`, 2.27.2.2 check, `found` for the facts below):

| Fact | Detail |
|------|--------|
| Key | 32 random bytes (`const 0x20`), logged `PushEncryptionHelper/created new shared secret` |
| Storage | pref `push:push_pkey_data` (stored as a JSON array, parsed in `getSavedPKey`; parse failure logs `getSavedPKey failed to parse`) |
| Generation time | pref `push:push_pkey_generate_ts` |
| Expiry | key regenerated when older than `0x9a7ec800` ms = 2,592,000,000 ms = **30 days** (`isKeyExpired yes`) |
| Server sync | `pKey hash mismatch with server` is logged when the server-reported hash differs; the key is sent as `pkey` in the push config IQ (4.1) |
| Decrypt entry points | `decryptPushPayloadInternal`, `decryptPushPayloadToJSON` (errors: `bad JSON`, `bad payload attributes`, `missing payload attributes`), `decryptPushPayloadForInactiveAccounts` (multi-account: tries the pKey of each inactive account) |
| Wire layout | JSON object with keys `payload`, `IV`, `tag` (read in `X/O3E`) |

The cipher and KDF are not named by a literal here; AES-GCM is `inferred` from the `IV`/`tag` field names (same inference as `WA_CENSORSHIP_CIRCUMVENTION.md`). The relation between `pkey` hash and the FCM `enc_p/enc_iv/enc_c/enc_t` fields (section 6.1) was not resolved.

---

## 6. Incoming push

### 6.1 FCM data keys read by `GcmListenerService.onMessageReceived` (2.27.2.2 check, `found`)

| Key | Group | Use |
|-----|-------|-----|
| `from`, `message_type`, `collapse_key` | FCM envelope | plain FCM metadata |
| `google.sent_time`, `google.priority`, `google.original_priority`, `google.delivered_priority`, `google.priority_reduced` | FCM priority | logged as `originalPriority`, `deliveredPriority`, `providerSentTime`; `Invalid sent time:` guard |
| `pim` | WhatsApp | JSON `push_infra_metadata`; key `pjid` read; invalid JSON logs `invalid push_infra_metadata:` |
| `id`, `ip`, `cl_sess`, `er_ri`, `notify` | WhatsApp | push id, `ip`, client session id (`sessionId`), routing info (`routingInfo`), `notifyOnFailure` (compares to `"1"`) |
| `push_batch_id`, `push_event_id`, `push_ts`, `push_server_timestamp` | WhatsApp | batching / timing; `pushTs` |
| `pn` | WhatsApp | present in 2.26.36.1 and 2.27.2.2 (meaning unresolved) |
| `registration_code` | WhatsApp | registration OTP (section 8) |
| `enc_p`, `enc_iv`, `enc_c`, `enc_t` | WhatsApp | encrypted-payload fields (`has encPayload` flag in logs) |
| `data_payload_title`, `data_payload_body` | WhatsApp | display text fields |
| `pf` | WhatsApp | logged as `pf=`; meaning unresolved |

Processing log tags: `IncomingPushHandler/pushWait type=` with type `group`, `1to1` or `call` plus `heldMs` / `budgetMs` (a time-budgeted wait per push class); `PushProcessingReturnManager/waitForProcessing interrupted`; a wakelock is acquired for push processing (`acquiring push processing wakelock for`). Numeric budgets not resolved.

### 6.2 Handler and transport labels (`X/O3E`, Business `X/QMF`)

`IncomingPushHandler` logs `<label> push received; id=...; pushTransport=<int>; pushNonce is empty=...; has encPayload=...; pushProvider=<int>; providerSentTime=...; pf=...`. The label is `FBNS` when the push came through the FBNS path, else `GCM`.

Changed vs 2.26.41.6 (`WA_CENSORSHIP_CIRCUMVENTION.md`: transports `ADM`, `GCM`, `FBNS`): the label set in 2.27.2.2 is **`FBNS` / `GCM` only**; the string `ADM` is not present in the handler (`found`, 2.27.2.2 check). Other prefs: `push:most_recent_push_received_ts`, `push:recent_push_ts`, `push:recent_push_transport`; metrics keys `is_duplicate_push_dropped`, `unread_messages_count`, `logins_with_messages`.

### 6.3 `nt` payload types (`PushPayloadParser/fromJSON`, 2.27.2.2 check, `found`)

| `nt` | Payload keys read | Effect |
|------|-------------------|--------|
| `message` | `from_jid`, `display_name`, `sender_pn` | 1:1 message hint |
| `group_message` | `group_jid`, `participant_jid`, `from_jid`, `participant_pn`, `display_name` | group message hint |
| `voip_call_offer_1on1` | `call_id`, `from_device_jid`, `from_username`, `video_call`, `offer_ts_sec`, `offer_push_timeout_sec`, `from_pn` | incoming 1:1 call |
| `voip_call_offer_group` | same as above plus `group_jid` | incoming group call |
| `call_terminate` | `call_id` | cancels a pending call push |
| `wfac_ban` | `decision` | ban decision push (`WA_BAN_SYSTEM_DEEP_EN.md`) |
| `unblocking` | `fbips`, `unblocking_props`, `psl` | see `WA_CENSORSHIP_CIRCUMVENTION.md` section 5.3 |
| `pre_reg`, `post_reg` | built into a map with `registration_code`, `content_title`, `content_text`, `push_payload` | registration-phase pushes |
| `reserved_username_activation` | `version`, `event_id` | **new in this report**: username-reservation activation hint (class `X/Mt5` built from `nt`, `version`, `event_id`); not in the research archive or other docs before this check; earlier-version presence not checked |
| anything else | | logged `PushPayloadParser/fromJSON unknown nt:` |

`reserved_username_activation` fits the `RESERVED` username state (`WA_USERNAME.md`) but the server-side trigger and the client consumer of `X/Mt5` were not traced (`inferred` link).

---

## 7. FBNS (Meta preloaded push)

FBNS is the Facebook Notification Service client that Meta apps use through a preloaded system app. WhatsApp contains only the client side (`found`, 2.27.2.2 check, consumer `X/20c`, Business `X/1zr`).

| Item | Detail |
|------|--------|
| Receiver | `WAFbnsPreloadReceiver`, exported, no permission; wakelock-wrapped executor (`FBNSPreloadWakefulExecutor/Notification skipped` on drop) |
| Register intent | `com.facebook.rti.fbns.intent.REGISTER` with extras `pkg_name`, `appid` |
| Target services | `com.facebook.oxygen.services.fbns.PreloadedFbnsService` (Meta/Oxygen preload), `com.oculus.vrshell.notifications.fbns.VrFbnsService` (package `com.oculus.vrshell`; `com.oculus.horizon` also matched) |
| Token manager | `FbnsTokenManager/requestFbnsToken fbns-enabled:`; trace markers `on_request_fbns_token_<...>_start/_end`, `on_verify_fbns_token_<...>` |
| Prefs | `fbns_token`, `fbns_app_vers`, `last_server_fbns_token` |
| Error | `FBNSPreloadClient/register failed`, `FBNSPreloadIPC/Unknown package` |
| Server platform value | `fbns` (set-config enum and 14-value clear enum, section 4) |

Whether any shipping device preloads the FBNS service for WhatsApp, and which one wins when both FCM and FBNS tokens exist, is runtime/server behaviour and `unknown`.

---

## 8. Registration OTP over push

The `/v2/*` registration flow can deliver the verification code as a silent push instead of SMS/voice. Android linkage re-verified on 2.27.2.2 (`found`); transport mechanics below the Android client (Google check-in, MCS, APNS) are `inferred` from the Cobalt reference client and not present in the APK.

| Step | Research archive evidence 2.26.36.1 | 2.27.2.2 check |
|------|--------------------------|----------------|
| Token advertised | `push_token` from pref `c2dm_reg_id` on `/v2/exist` and attested endpoints (class `I0R`) | `X/O52` reads `c2dm_reg_id`, puts `push_token` |
| OTP push | FCM data key `registration_code` read in `GcmListenerService` | same key in `GcmListenerService`; also handled in `X/O3E` (`pre_reg`/`post_reg` map), `X/F6r`, `X/0DE`, `X/OYW` |
| Pref bridge | `registration_push_notif_code` (class `IP0`) | pref name present in `X/NDM`, `X/O52`, `X/OYW`, `RequestCodeRepository` |
| Submission | `push_code` on the code request, pref cleared after the exist check | literal `push_code` in `com.whatsapp.registration.ui.task.RequestCodeRepository` |

Request/response parameter surface and the `/v2/*` endpoint table are in `WA_ACCOUNT_SECURITY.md`; the research archive re-verification of 2.27.2.2 found no behavioural change versus 2.26.49.6 for this surface, only rotated class ids. Whether `enc_p/enc_iv/enc_c/enc_t` wrap the OTP or only metadata is `unknown`.

### 8.1 Cobalt-derived mechanics (`inferred`, not exercised, 2.26.36.1 research archive research)

| Stage | Detail (from the Cobalt Java re-implementation, not from the APK) |
|-------|--------------------------------------------------------------------|
| Google check-in | gzipped `AndroidCheckin` protobuf to Google's check-in endpoint returns a per-device id and security token |
| Firebase Installations | JSON request returns a confirmed FID and auth token (FID = 17 random bytes, leading nibble `0111`, URL-safe base64, 22 chars) |
| `c2dm/register3` | form POST with `app`, `sender`, `device`, `cert`, `X-scope=*`, `X-appid=<fid>` returns the FCM registration token |
| MCS stream | TLS to `mtalk.google.com:5228`, version byte `41`, frames `[tag][varint len][protobuf]`, tags `HeartbeatPing=0`, `HeartbeatAck=1`, `LoginRequest=2`, `LoginResponse=3`, `Close=4`, `IqStanza=7`, `DataMessageStanza=8`; heartbeat every 10 minutes; OTP arrives as a `DataMessageStanza` `app_data` entry `registration_code` |
| iOS APNS | topics `net.whatsapp.WhatsApp(.voip)` and `net.whatsapp.WhatsAppSMB(.voip)` (Business); OTP in a NOTIFICATION JSON field `regcode`; device activation with a leaked FairPlay chain (Cobalt only, no iOS code in this APK) |

None of this is `tested`; the APK does not contain the Google check-in/MCS client (it lives in Google Play Services) and contains no APNS code.

---

## 9. Logout and multi-account push handling

| Item | Detail | Tier |
|------|--------|------|
| `LogoutPushManager` (`com.whatsapp.logout.core`) | on soft logout disables GCM push for the account (`disable`), re-enables on revert; waits for XMPP reconnect (up to 5000 ms, `awaitXmppReconnect`); logs push params: `numberOfAccounts`, `muteConfigPresent`, `muteConfigMutedChatsCount`, `muteConfigAppMuteSettingFlag`, `pKeyPresent`, `pKeyLength`; skips when xmpp not connected or no token (`/no gcm token available, skipping`), `/gcm/timed out` | `found`, 2.27.2.2 check; 2.26.41.6 research archive: `WA_ACCOUNT_SECURITY.md` |
| Account removal | `RemoveAccountActivity` sends `<clear platform=gcm>` (4.3) | `found` |
| Multi-account add | `AddAccountNavigator/updatePushConfigForCurrentAccount` | `found` |
| Inactive accounts | `decryptPushPayloadForInactiveAccounts` tries each inactive account's pKey | `found` |

The push config carries `num_acc`, so the server learns the number of accounts on the device (`inferred` from the attribute name).

---

## 10. Local storage

| File / pref | Key | Value | Owner | Tier |
|-------------|-----|-------|-------|------|
| WhatsApp prefs (file name not resolved; read through `X/0Eo.A02`) | `c2dm_reg_id` | FCM registration token | WhatsApp | `found` |
| | `c2dm_app_vers` | app version at token time | WhatsApp | `found` |
| | `saved_gcm_token_server_unreg` | token not yet acknowledged by the server | WhatsApp | `found` |
| | `fbns_token`, `fbns_app_vers`, `last_server_fbns_token` | FBNS token and bookkeeping | WhatsApp | `found` |
| | `push:push_pkey_data`, `push:push_pkey_generate_ts` | payload key and creation time | WhatsApp | `found` |
| | `push:most_recent_push_received_ts`, `push:recent_push_ts`, `push:recent_push_transport` | delivery bookkeeping | WhatsApp | `found` |
| | `registration_push_notif_code` | received registration OTP (cleared after use) | WhatsApp | `found` |
| `com.google.android.gms.appid.xml` | `\|T\|<sender-id>\|*` | cached FCM token (Firebase IID store) | Firebase SDK, not WhatsApp code | `found` (2.26.47.x device dump) |
| `com.google.firebase.messaging.xml` | init flag | | Firebase SDK | `found` |
| `FirebaseHeartBeat<b64 id>.xml`, `PersistedInstallation.<id>.json`, `generatefid.lock` | Firebase install id, auth token cache | | Firebase SDK | `found` (2.26.47.x device dump) |

Values are not recorded here. Cross-link: `WA_LOCAL_STORAGE.md` (prefs inventory). Clearing: `X/1e7` (`wa-shared-preferences/cleangcmregsettings`) removes `c2dm_reg_id`, `c2dm_app_vers`, `saved_gcm_token_server_unreg`.

---

## 11. Amazon Device Messaging history and 2.27.2.2 changes

### 11.1 ADM timeline

| Version | Consumer `com.whatsapp` | Business `com.whatsapp.w4b` | Tier | Source |
|---------|-------------------------|-----------------------------|------|--------|
| 2.26.36.1 | no `api_key.txt` | not checked | `found` | research archive |
| 2.26.38.10 | **new** `assets/api_key.txt` (only new text asset vs 36.1); ADM SDK classes `ADMMessageHandlerBase`, `ADMMessageHandlerJobBase`, `ADMMessageReceiver`; `com.amazon.venezia` string | n/a | `found` | research archive |
| 2.26.39.3 (Business) | | `api_key.txt` absent | `found` | research archive |
| 2.26.41.6 | `api_key.txt` still present (same JWT shape) | | `found` | research archive |
| 2.26.49.6 | **gone**: no `api_key.txt`, no ADM classes (smali grep + class search over 125,173 classes), no ADM permission or receiver | 2.26.49.5 clean | `found` | research archive re-verification 2026-12-10 |
| 2.27.2.2 | still gone (this report's check, section 2.3) | still gone | `found` | 2.27.2.2 check |
| 45.10 to 48.10 | removal version between 41.6 and 49.6 | | `unknown` | not checked |

### 11.2 What the ADM key was (historical, 38.10 / 41.6)

`assets/api_key.txt` was a compact JWT (`RSA-SHA256`, issuer Amazon, type `APIKey`) that the ADM SDK requires for registration (`ADM.startRegister()` reads it). It is public client configuration, not a secret: package `com.whatsapp`, an Amazon OAuth client id, app-family/app/app-variant ids, endpoints `https://www.amazon.com/ap/oa` (authz) and `https://api.amazon.com/auth/o2/token` (token exchange), plus the SHA-256 of WhatsApp's signing cert (`appsigSha256`) binding it to the APK. `found` for the decoded fields (research archive, 38.10 and 41.6); the signature and the raw JWT are not stored.

Purpose: push on Amazon devices (Fire tablets/phones, Amazon Appstore installs) without Google Play Services. This is `inferred` from the standard ADM integration (`api_key.txt` + `ADMMessageReceiver`) and stays `inferred`; there is nothing left to test it against. It was not a "Login with Amazon" or shopping integration (`business_has_shopping_flow` / `fab_shopping` are unrelated Business commerce flags). Only the key shipped to the consumer build in that cycle; the consumer-only claim in `Etc/wa-vs-business-comparison.md` 38.10 no longer holds (neither build has ADM at 2.27.2.2).

### 11.3 What changed, in one table

| Area | 2.26.41.6 | 2.26.49.6 | 2.27.2.2 | Tier |
|------|-----------|-----------|----------|------|
| ADM key asset | present | absent | absent | `found` |
| ADM SDK classes / receiver | present | absent | absent | `found` |
| `RECEIVE_ADM_MESSAGE` custom permission | declared | not re-listed | **not declared** | `found` |
| Incoming-push transport labels | `ADM`, `GCM`, `FBNS` | not re-read | `FBNS`, `GCM` | `found` (41.6 per `WA_CENSORSHIP_CIRCUMVENTION.md`, 2.27.2.2 per this check) |
| Push-config platform enum | not read | not read | `adm`, `fbns`, `gcm` (`adm` literal remains) | `found` |
| FCM components | `GcmListenerService`, `RegistrationIntentService`, `FirebaseInstanceIdReceiver`, `WAFbnsPreloadReceiver` | not re-read | same set, same names | `found` |
| FCM sender / app id | `293955441834` | confirmed (`push-registration`) | same | `found` |
| `PushPayloadParser` `nt` set | 9 values (`pre_reg`, `post_reg`, `voip_call_offer_1on1`, `voip_call_offer_group`, `call_terminate`, `message`, `group_message`, `wfac_ban`, `unblocking`) | not re-read | those 9 plus `reserved_username_activation` | `found` |
| Obfuscated ids | incoming push handler `C28912ChD`/`CLl` parser (as named in `WA_CENSORSHIP_CIRCUMVENTION.md`) | | `X/O3E` (Business `X/QMF`) | rotates per build |
| Registration class ids | `I0R`, `IP0`, `C21L` (2.26.36.1) | | `X/O52`, `RequestCodeRepository`, `X/NDM`, `X/OYW` | rotates per build |

---

## 12. Key distinctions

| Do not confuse | With | Difference |
|----------------|------|------------|
| ADM `adm` platform literal (still present) | working ADM support | the literal is a schema enum value; no ADM client code, key or manifest entry ships |
| FCM token (`c2dm_reg_id`) | `push:push_pkey_data` | token addresses the device at Google; pkey is a 32-byte app-level payload key rotated every 30 days |
| `GCM` log label | legacy GCM | the label is historical; the service is Firebase Messaging (`FirebaseMessagingService`) |
| FBNS | FCM | FBNS goes through a Meta preload service (`PreloadedFbnsService`, Oculus `VrFbnsService`); FCM through Google Play Services |
| `registration_code` (push OTP) | SMS/voice OTP | push OTP is delivered over FCM and submitted as `push_code`; endpoints unchanged |
| `fbips` push field | `<ib><fbip>` stanza and `media_conn` `fallback_*` | different carriers, see `WA_CENSORSHIP_CIRCUMVENTION.md` |
| Firebase `FirebaseHeartBeat`/`PersistedInstallation` files | WhatsApp prefs | third-party SDK artifacts, not WhatsApp code |
| Push config `platform=gcm` clear | account deletion | clear removes the push registration for that platform (account removal flow), not the account |

---

## 13. End-to-end flow

```
[App start / token refresh]
        │
        ▼
RegistrationIntentService ── Firebase getToken ──► c2dm_reg_id, c2dm_app_vers
        │ new token / mute change / call push payload version
        ▼
<iq set urn:xmpp:whatsapp:push><config id=token platform=gcm pkey=... num_acc=... app_mute=... settings=... voip_payload_type=.../>
        │                                     (X/E2r, over chatd)
        ▼
[WhatsApp server] ── stores token + pkey, chooses provider (FCM or FBNS)
        │
        ▼ push (nt = message | group_message | voip_call_offer_* | call_terminate | wfac_ban | unblocking | pre_reg | post_reg | reserved_username_activation)
[Google FCM] ──► FirebaseInstanceIdReceiver ──► GcmListenerService.onMessageReceived
[Meta FBNS ] ──► WAFbnsPreloadReceiver
        │
        ▼
IncomingPushHandler (X/O3E): wakelock, dedupe (is_duplicate_push_dropped), PushEncryptionHelper decrypt (payload/IV/tag with pkey)
        │
        ├─ message / call ─► reconnect chatd, fetch real stanzas
        ├─ unblocking ─────► fallback IPs / props / Psiphon PSL
        └─ registration_code ─► registration_push_notif_code ─► push_code on /v2 code request
```

---

## 14. Notes / limits

- Static analysis only (smali/manifest/resource reads of the 2.27.2.2 apktool trees plus research archive evidence). No traffic captured, nothing `tested`, no live push, no server interaction.
- Version tags: research archive evidence is carried at its own version (2.26.36.1 registration and Cobalt, 2.26.38.10 / 2.26.41.6 ADM key, 2.26.49.6 absence). The header version 2.27.2.2 is the newest version this page was actually checked against; those claims marked `2.27.2.2 check` were re-read in both consumer and Business trees. Obfuscated ids (`X/O3E`, `X/NtU`, `X/E2r`, ...) are valid for 2.27.2.2 only.
- No keys, tokens, credentials, device ids or account data are reproduced; the Firebase API key and the Amazon JWT are referenced by address only. Firebase project number, app id and project id are public client identifiers.
- Not re-verified in this pass: the Cobalt-derived Google check-in / FIS / MCS / APNS mechanics (section 8.1); the registration `/v2/*` request serialisation; the exact push config node nesting.
- Server-side behaviour (provider choice, priority, batching, how `pkey` is used, push timeouts) is not observable from the APK.

Unknown / unverified items:

| # | Item | Why |
|---|------|-----|
| 1 | Version in which the ADM key, classes and receiver were removed (between 2.26.41.6 and 2.26.49.6) | intermediate builds 45.10 to 48.10 not checked |
| 2 | Why `adm` stays in the push-config platform enum (stale schema vs live server value) | no code path found that selects it; reading is `inferred` |
| 3 | Cipher, KDF and exact use of `pkey` for the `payload`/`IV`/`tag` decrypt, and its relation to FCM `enc_p/enc_iv/enc_c/enc_t` | decrypt body in `X/O3E` not traced; AES-GCM is `inferred` from field names |
| 4 | Meaning of the validator enums in the set-config builder (4 numeric strings, `0`/`1`/`2`) and the `settings` and `app_mute` bit layouts | constants read, semantics not resolved |
| 5 | Semantics of FCM keys `pn`, `pf`, `er_ri`, `ip` and of `pim`/`pjid` (`push_infra_metadata`) | names and reads only |
| 6 | Per-class push wait budgets (`group`, `1to1`, `call`) and the `0x1e` token-fetch watchdog unit | numeric constants not resolved |
| 7 | Whether any device actually delivers pushes through FBNS (and its precedence over FCM) | runtime / server behaviour |
| 8 | Server-side effect of the Business app registering under the consumer Firebase app id | same project in both builds, routing not observable |
| 9 | Client consumer and server trigger of `reserved_username_activation` (`X/Mt5`) and whether the `nt` existed before 2.27.2.2 | only the parser literal and constructor were read; 2.26.49.6 not re-checked |
| 10 | Response shapes of the push config get/set/clear IQs | builders only, no response parser traced |
| 11 | Google check-in / FIS / MCS and the entire APNS side | Cobalt-derived (`inferred`), absent from the APK |
| 12 | Platform enum readings for the 14 `clear` values (`apple_*`, `ent`, `fb`, `smbi*`, `web`, `wns`, `worki*`) | inferred from names, not documented in code |
