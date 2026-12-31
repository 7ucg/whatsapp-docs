# WhatsApp Local Storage: Shared Preferences — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** Android `shared_prefs/` XML catalog: factory and naming mechanism, file inventory by area with owner/writer/reader and data origin, key families and value types of the structurally important files, security/credential-holding prefs (key names only), AI ToS flag catalogue, per-version drift 2.26.34.4 to 2.27.2.2, third-party and mod-owned files, multi-account layout

---

## 1. Overview

`shared_prefs/*.xml` is the small key/value layer of the on-device store: Android `SharedPreferences` XML (`<map>` of `boolean | int | long | float | string | set` entries), one file per feature owner. SQLite databases, backups, `files/` and caches are covered in [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (its section 8 is the short factory + key table; this report is the full catalog and supersedes it for prefs). This report adds the file inventory, owners, data origin and per-version drift.

| Topic | Where |
|-------|-------|
| Factory, naming, special sets | section 2 |
| Evidence base per version | section 3 |
| Full file catalog by area | section 4 |
| Key families of structural files (ab-props, light prefs, startup, syncd, media_conn, ...) | section 5 |
| Credential / key-holding prefs (names only) | section 6 |
| AI ToS flag catalogue | section 7 |
| Telemetry / daily-metric prefs | section 8 |
| Third-party and mod-owned files | section 9 |
| Version drift, multi-account layout | sections 10-11 |
| Key distinctions, notes and limits | sections 12-13 |

Tiers per the research archive contract: `found` = read in a prefs file on a device data root, or as a string literal / call site in the APK; `inferred` = deduced from names and flow; `unknown` = not resolved. Nothing here is runtime `tested`. All analysis is static (APK smali/JADX plus key-name-only reads of device data roots). **No values are reproduced**: no phone numbers, JIDs, tokens, key bytes, display names, e-mail addresses or per-user timestamps; only key names, value types, file names, and non-sensitive structural constants (enum ids, sentinels, protocol parameter ids).

Cross-links: AB props wire format [WA_AB_PROPS.md](WA_AB_PROPS.md); app-state sync [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md); Noise static keys [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md); OPAQUE / account security [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md); client integrity / WAFFLE [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md); tctoken salt [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md); media route [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md); username [WA_USERNAME.md](WA_USERNAME.md); Meta AI [WA_META_AI.md](WA_META_AI.md); Hatch/Muse [WA_HATCH_MUSE.md](WA_HATCH_MUSE.md); WAM telemetry [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md); interop [WA_INTEROP.md](WA_INTEROP.md); mod detection [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md).

---

## 2. Mechanism

### 2.1 Factory and naming

| Fact | Tier | Version |
|------|------|---------|
| Prefs are opened through a wrapper, not directly: `C033100h.A02(ctx, "<name>")` calls `c00r.A05("<name>")` | `found` | 2.26.36.1 |
| Most owners open the file lazily through a factory lambda (`new C34481Ye(this, <caseNo>)`, `invoke()` case returns the prefs); the class holding that field is the owner/manager | `found` | 2.26.36.1 |
| `C00S` (SharedPreferencesFactory, `A04(C00G, name)`) returns a custom implementation over `<dataDir>/shared_prefs/<name>.xml` (`C052308r` file wrapper), falling back to the system `getSharedPreferences(name, 0)` if the directory cannot be created | `found` | 2.26.41.6 |
| Special-handling name sets live in `AbstractC051008e` (`A02`/`A03` flag sets, `A00`/`A01`/`A04` scoped sets); semantics of the `C00G(boolean,boolean,boolean)` flags | `unknown` | 2.26.41.6 |
| Set `A05` must not be created by this factory: `multi_account_metadata`, `group_history_usage`, `hatch_group_agent`, `hatch_group_agent_debug`, `smb_token_lockout_cooldown` (error text: `Pref not allowed to instantiate using SharedPreferencesFactory, use MultiAccountSharedPreferencesFactory`). Error literal in smali (`X/03g`) and all five names still present | `found` | 2.26.41.6; literals re-checked 2.27.2.2 |
| Main file names derive from `AbstractC051108f`: `com.whatsapp_preferences`, `com.whatsapp_preferences_light` | `found` | 2.26.41.6 |
| `SharedPreferencesUsageRepository` (`C052508t`) records load time per prefs file (`load`, `load2`), skipping `ab-props`, `ab-props-back-up`, `ab-prechatd-props`, `ab-props-backup`, `dropped_wam_events`, `keystore` (telemetry about the prefs themselves) | `found` | 2.26.41.6 |
| `C09E` (deprecated "Me"/prefs god-class) wraps `com.whatsapp_preferences_light` (`C1WL` case 23); wrappers `C1DH`, `C56902Wq`, `C0G1` are views of that one file | `found` | 2.26.41.6 |
| Default `com.whatsapp_preferences` is the plain Android file; `chatCounts` is a separate file (`RP5`) | `found` | 2.26.41.6 |
| Some names are built at runtime and have no single literal: `acs_token_` + service name (`AcsTokenRepository`), `tos_acceptance_state_` / `tos_last_refresh_timestamp_` + `20210210` suffix, `ab_table` rebuild names | `found` | 2.26.36.1 / 2.27.2.2 |
| On-disk format of the factory implementation (standard Android XML?) is not shown by the factory code (extension only); device data roots show standard Android XML | factory code `unknown`; files `found` | 2.26.41.6 / device |

### 2.2 Source tags used in the catalog

| Tag | Meaning |
|-----|---------|
| `WA` | WhatsApp's own code owns the file |
| `3P` | third-party library (Google/Firebase/WebView), not WhatsApp code |
| `Meta` | Meta shared library bundled in WhatsApp (`lacrima`) |
| `MOD` | not WhatsApp: WAEnhancer-style mod artifact (section 9.2) |

Data-origin vocabulary used in section 4: **server** (IQ/GraphQL/MEX response, config push), **user** (settings/input), **local** (counters, daily rollups, migration flags), **native** (written from a `.so` through JNI). Origin is `found` where the research archive cites a call site, otherwise `inferred` from the owner's role.

---

## 3. Evidence base

| Source | Version | Content | Tier |
|--------|---------|---------|------|
| Test-account data root, 190 files | 2.26.34.4 | file names, key names, value types of 25 sampled files | `found` (device) |
| Test-account data root, 193 files | 2.26.36.1 | all 193 files structurally scanned; owner/writer/reader trace of 15 security-relevant files by hand | `found` (device + JADX) |
| Smali/JADX key-name literals | 2.26.41.6 | factory, key tables of [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) section 8 | `found` |
| Literal re-check (smali) | 2.26.49.6 | ab-props sys keys, syncd, media_conn, ToS enum, OHAI, keystore | `found` |
| Device structure pull (`app-data-root`, upgraded from 2.26.47.5) | 2.26.49.6 | 261 top-level files, 158 per-account files; names only | `found` |
| Smali literal re-check, consumer apktool tree | 2.27.2.2 | all stable keys below; file counts and values not readable (no data root) | `found` |
| Spot check, consumer + Business apktool trees | 2.27.2.2 | file-name literals present in both builds (section 10.3) | `found` |

Obfuscated class ids in this report (`C266012a`, `X/0jX`, ...) are version-tagged by the column or sentence they appear in: ids in sections 4 and 6 are **2.26.36.1** unless a 2.27.2.2 id is given with its own tag. Ids rotate per build and were not re-resolved for 2.27.2.2; they are locators only.

---

## 4. File catalog by area

Owner = class that opens the file (2.26.36.1 ids). Counts per area are from the 2.26.36.1 inventory (193 files); the 2.26.49.6 device has 261 top-level files (section 10).

### 4.1 Feature flags / experiments

| File | Owner (36.1) | Origin | Content / use | Src |
|------|--------------|--------|---------------|-----|
| `ab-props` | `C048807t` (ABProps) | server (IQ/GraphQL) + static defaults | A/B value cache keyed by numeric config code | WA |
| `ab-props-backup` (and `ab-props-back-up` name literal) | `C048807t` | older snapshot of `ab-props` | fallback cache | WA |
| `ab-prechatd-props` | `C05920Cd` | server (pre-chatd) | pre-chatd flags + exposure keys | WA |
| `ab-private-abprop` | `C0E7` | server (private variant, `PrivateABExpFetcher`) | private-experiment bookkeeping | WA |
| `groupAbProps` | `C3YJ` (GroupABPropertiesManager) | server IQ per group JID | group-level A/B props | WA |
| `ab_table_init_prefs` | `AbTableInit` | local | address-book rebuild init version; **removed**, state now in `wa.db` `wa_props` (section 10.2) | WA |
| `early_access_shared_prefs` | `C41893Ic3` | AB props | early-access gate | WA |
| `epl_alpha_daily_prefs` | `C33947Esn` | AB props | early-preview alpha gate | WA |
| `wafalco` | `C30568DMs` (Kaleidoscope) | server A/B | Kaleidoscope flag cache | WA |
| `field-stats-events-sampling` | `C0BK` | config | telemetry sampling filter | WA |
| `critical_event_client_prefs` | `C21S` | AB props + build version | critical-event sampling rules | WA |

### 4.2 Core app state, registration, account

| File | Owner (36.1) | Origin | Content / use | Src |
|------|--------------|--------|---------------|-----|
| `com.whatsapp_preferences` | `C00R` core | server IQ (AB tests) + local | `ab_props:hash_v2`, offline exposure sets, `file_date`, `file_index`, `perform_sync_manager_version`, `thread_id_start_times` | WA |
| `com.whatsapp_preferences_light` | `C00R` light variant (`C09E`) | user settings subset, identity-heavy | ~239 keys: privacy, registration, ADV, push, nux, cron, emoji, sticker store (section 5.2) | WA |
| `com.whatsapp_preferences_daily_events` | daily-event batcher | local | daily-event aggregates | WA |
| `com.whatsapp_preferences_waffle_client_cache` | WAFFLE cache | server IQ + local | cached WAFFLE integrity/attestation state | WA |
| `startup_prefs` | `O77` | user + server ToS + NTP | boot state, ToS flags, clock skew (section 5.3) | WA |
| `reg_prefs` | `C06210Dp` (registration state machine) | user input + server | code, SMS eligibility, 2FA, e-mail, EULA stamps, device state (per-key split `inferred`) | WA |
| `register_phone_prefs` | `RegisterPhone` | user input | country code / phone input (read by `C40797Hur` for transfer logging) | WA |
| `registration.app.phonenumberentry.RegisterPhone`, `registration.app.verifyphone.VerifyPhoneNumber`, `registration.verifyphone.VerifyPhoneNumber` | Activity prefs / `C40942HyL` | user + server OTP | per-Activity registration state | WA |
| `regregistration_recovery` | `C723537o` | user-action flags | `has_sent_recovery_request_for_group_<jid>` per group | WA |
| `accounts_center_registration_prefs` | `AnonymousClass204` | accounts-center registration | NTA linking-error state | WA |
| `AccountDefenceLocalDataRepository_prefs` | `C40513Hp2` | registration flow | SMS/voice wait times (account-defence throttle) | WA |
| `multi_account_metadata` | `C28817CfO` | counters/timestamps | multi-account session state; MultiAccount factory only | WA |
| `switcher_prefs` | `C5Qi` | app-switcher config | multitasking state | WA |
| `activation_sandbox_pref_file` | `C228989yr` | bootstrap | sandbox flag + message count | WA |
| `connection_requests` | `C55P` | server IQ + user | linked-device pairing request state | WA |
| `username_prefs`, `username_pin_upsell_banner` | `AbstractC06490Fo`, `C66W` | user + server pull; upsell state machine | username state, pin upsell impression/dismiss | WA |
| `user_notice_prefs`, `consent`, `tos_gating_prefs` | `C08E`, `C1177558b`/`IT7`, `AbstractC06490Fo` (ToSGating) | server IQ/GraphQL + local ack | notices, consent flags, ToS fetch throttle | WA |

### 4.3 Crypto, keys, credentials (key names only; section 6)

| File | Owner (36.1) | Origin | Content / use | Src |
|------|--------------|--------|---------------|-----|
| `keystore` | `C266012a` (AuthKeyStore), `C17V` (AuthKeyRotationManager) | server (handshake keys, rotation quota) + AndroidKeyStore | Noise static keys incl. PQ server key | WA |
| `wacrypto` | `CEZ`, migration `CNV` | local | signed-prekey id seed migration flag | WA |
| `nc_prefs` | `C0YP`, `C268012u` | server-provided metadata key | contact-metadata encryption keys | WA |
| `migration_export` | `C30570DMu`, `C29158Cld` | server export handshake | encrypted chat-export prefetched key material | WA |
| `ohai_key_config` | `C41897Ic7`, `HUF` | server (OHAI key-config fetch) | HPKE ciphersuite + gateway key | WA |
| `security_prefs` | `C13700e6` | server privacy sync; daily cron | defense-mode, lockout, privacy-token upload bookkeeping | WA |
| `bot_pki_crl_prefs` | `DN7` | server IQ (cert delivery) | bot PKI cert chain and CRL blobs | WA |
| `canonical_ent_credentials` | `C29411Dn` | companion credential provisioning (HTTP/JSON) | Meta ENT credential | WA |
| `fb_credentials_prefs` | `C18190m1` | same provisioning path | encrypted FB credential + certs | WA |
| `account_linking_prefs` | `C18080lq` | XMPP IQ response | WAFFLE pre-consent integrity tokens | WA |
| `nta_bundle_cache` | `NtaBundleCacheManager` | MEX `MexGetCacheableUnlinkedBundleApi` | WAFFLE account-linking client cache | WA |
| `mft_trusted_device_prefs` | `L0X` | GraphQL mutation response | trusted-device factor blob | WA |
| `chat_lock` | `C13200dG` | user action | per-chat lock state | WA |
| `acs_token_WA_StatusMusic`, `acs_token_WA_StatusMusicReporting`, `acs_token_WA_Theia` | `AcsTokenRepository` (name = `acs_token_` + service) | ACS token service | per-service ACS auth token | WA |

### 4.4 Companion / linked devices / sync

| File | Owner (36.1) | Origin | Content / use | Src |
|------|--------------|--------|---------------|-----|
| `syncd_prefs` | `C0UP` (SyncdPrefsManager) | multi-device sync state | app-state sync bootstrap FSM (section 5.4) | WA |
| `companion_mode_prefs` | `C051408u` | app-state mutation store; logout event; local | `primary_features`, `previously_logged_out_from_primary`, `companion_syncd_critical_bootstrap_state` | WA |
| `device_capabilities` | `C721936w`, `C3FP` | pairing lifecycle; capabilities handshake protobuf | `registered_devices`, per-device capability keys | WA |
| `group_member_tag_companion_device_capabilities` | `C78193Us` | local + server sync | member-tag gating on companions | WA |
| `linked_device_status_badge`, `cross_sell_desktop_app_pref` | `C28032CGg`, `AnonymousClass205` | linked-device IQ / local | companion badge, desktop upsell | WA |
| `linked_profiles_cache_pref`, `linked_profiles_private_cache_pref` | `C23410vP`, `C34491Yf` | account-linking / companion IQ | profile resolution, multi-account | WA |
| `contact_sync_prefs` | `C14430fe` (ContactSyncManager) | server IQ | per-domain sync backoff/last-sync | WA |
| `contacts`, `contact_suggestions`, `contacts_restore_state` | `C1JX` (ContactStore), `C23129A7e`, `J88` | user + local; GraphQL; backup flow | contact cache, suggestions, restore orchestration | WA |
| `ig_source_account_cache`, `invite_source_data_pref`, `invites` | `L49`(KT6), `C36941dF`, `C23190v2` | IG linking IQ; server invites | source-account resolution, invite list | WA |
| `pixel_besties` | `C85463lw` | device pairing flow | companion `device_identifier` | WA |

### 4.5 Backup, transfer, storage

| File | Owner (36.1) | Origin | Content / use | Src |
|------|--------------|--------|---------------|-----|
| `backup_prefs` | `D1O` (`C22090sX` in 41.6) | backup settings UI + provider | per-DB backup size/status, provider, restore flags (section 5.5) | WA |
| `backup_ui_prefs` | `HXV` | encrypted-backup UI | ephemeral UI state | WA |
| `chat_transfer_prefs` | `C14G` | user settings | chat-transfer config | WA |
| `vault_backups` | `C30575DMz` | backup-tier resolver | vault-backup metadata (provider/tier), chat-db size cache | WA |
| `pref_sticker_shared_file` | `C25659BAf` | user / Drive state | shared-sticker metadata | WA |

### 4.6 Messaging features and UI state

| File | Owner (36.1) | Origin | Content / use | Src |
|------|--------------|--------|---------------|-----|
| `status_prefs` | `C17540kw` | user selection | status audience/privacy/recipients | WA |
| `status_client_prefs` | `C24017Acb` | migration version | status-archive migration | WA |
| `status_engagement_daily_preferences_v1` | `c0wx.A03` | syncd daily metrics | per-status engagement | WA |
| `status_logged_qp_events` | `C171577Zv` | logged QP event-id set | status quick-promotion events | WA |
| `status_ranking_prefs`, `BaseXGBRankerModelManager` | `C7Y1`, `AbstractC48403Lel` | ranking state; server ML-model download | status ranking and allowlist model versions; per-day JSON blobs keyed by calendar date | WA |
| `group_preferences`, `group_bulk_add`, `community_shared_pref` | `C34481Ye`/`AbstractC11500aP`, `C3V4`, `C68702wr` | server IQ (push-name sync); native counter; user | group notification settings, bulk-add UX, community state | WA |
| `newsletter_prefs` | `C34501Yg`/`C3V0` | server GraphQL | newsletter sync/migration state | WA |
| `disappearing_mode_prefs` | `C24775Ap0` | user + timestamp | disappearing-mode timer state | WA |
| `stickers` | `C11080Zd` (StickerStore) | usage counters | sticker send/delete counts, migration flags | WA |
| `ptt_prefs`, `ptv_prefs`, `conversationSketch`, `soccer_ball_reaction_animation_prefs`, `embeds_prefs`, `extensions_prefs`, `voicemail_pref` | `C65352rH`, `C190258Fx`, `C31023DdJ`, `AbstractC508127v`, `AnonymousClass205`, `C35811FkB` | local / native | voice/video-note rate and state, sketch telemetry, reaction animation, embed index, flows salt, voicemail | WA |
| `delay_handler_shared_preferences_v1`, `incoming_stanza_processing_cache_msgs`, `msg_attribute_pref_file`, `in_app_msg_source_pref_file` | `C34591Yp`, `AnonymousClass205`, `C48396Lec` | native delayed tasks; server stanzas; server metadata | send/queue delay, stanza dedup cache, message attribute and source routing | WA |
| `badging_pref_file`, `receiver_logging_unprocessed_notifications`, `updates_tab_prefs`, `privacy_disclosure_*`, `privacy_highlight` | `C14930gU`, `C39638HWf`, `C78153Uo`, `C25910zj`/`C5Bu`, `C1KX` | notification subsystem; UI state; server config | badge count, unprocessed-notification backlog, tab and disclosure state | WA |
| `subscription_ui_prefs`, `aura_ringtone_cleanup_prefs`, `aura_upsell_impression_prefs` | `C38831gO`, `C18780n0`, `C33516Ekz` | user interaction | premium/upsell UI state | WA |
| `bloks`, `com.whatsapp.psa.qp_surface` | `C29016Ciu`, `C39737HaU` | Bloks cache; server GraphQL (QP/PSA) | component-definition cache, QP surface impressions | WA |
| `network_resources_pref`, `preloads_prefs`, `default-cask-metadata` | `C23950wS`, `C40322HlE`, `IER` (CaskCache) | network fetch state; native init | asset preload/cache versioning and eviction | WA |
| `route_selector_prefs` | `C09100Qc` (RouteSelector) | server JSON (`media_conn`) | media route cache (section 5.6) | WA |
| `block_reasons_prefs`, `report_reasons_prefs` | `C82543fj`, `EvJ` | server GraphQL/JSON | localized block/report reason strings | WA |
| `biz_opt_out` | `C44721rk` | server IQ + local | business commerce opt-out per jid/brand | WA |

### 4.7 Calling

| File | Owner (36.1) | Origin | Content / use | Src |
|------|--------------|--------|---------------|-----|
| `voip_prefs` | `C14D` | camera/codec/relay detection | camera-capability JSON per camera, codec-support flags, `previous_call_peer_id` and `previous_relay_call_uuid` (identifiers; values not read here) | WA |
| `voip_time_series_pref` | `C29469CrA` | VoIP analytics aggregator | call-quality time series | WA |
| `unacked_call_stanzas` | `C78153Uo` | XMPP stanza buffer | reliable call-event delivery | WA |
| `outgoing_offer_tracker` | `C43561po` | user/payment logging | payment-offer state machine (not a call offer despite the group it appeared in) | WA |

### 4.8 Payments

| File | Owner (36.1) | Origin | Content / use | Src |
|------|--------------|--------|---------------|-----|
| `com.whatsapp_payment_preferences` | `C14380fZ` | server IQ + user | payment-method prefs, UPI config | WA |
| `payment_daily_usage_preferences`, `payment_handle_prefs`, `hybrid_payment_methods_used` | `EvT`, `C5KI`, `C262010m` | native daily buckets; form state; usage sync | usage metrics, handle lookup, per-biz method counts | WA |
| `vpa_daily_prefs`, `vpa_payment_handle_prefs`, `vpa_txn_prefs`, `qr_code_daily_prefs`, `qr_code_txn_prefs` | `C5KI` | user + server (UPI) | VPA/QR transaction state and daily caps | WA |
| `p2p_pills_thread_entry_point` | `AnonymousClass389` | user interaction | P2P payment UI state | WA |

See [WA_PAYMENTS.md](WA_PAYMENTS.md) for the payment surface itself.

### 4.9 AI

| File | Owner (36.1) | Origin | Content / use | Src |
|------|--------------|--------|---------------|-----|
| `meta_ai_prefs` | `C16590jJ`/`C24757Aoi` | server (GraphQL/IQ) + AB | model selection mode, tooltip counters, quota timestamps, `serialized_model_selection_modes` JSON | WA |
| `bonsai_prefs` | `C4EV` | user input (migrated from age_experience) | per-feature ToS acceptance (section 7) | WA |
| `ai_subscription_prefs` | `C205188rG` | server GraphQL | tier/credits/benefits | WA |
| `paa_prefs`, `wabai_consent_prefs` | `C5ZK`, `C717634u` | server GraphQL/IQ + consent | AI consent tracking (consumer, Business-AI) | WA |
| `foa_linking_eligibility_prefs_file`, `foanative_sharedprefs` | `C34491Yf`, `ModelSelectionRepository` | server | Meta-AI (FOA) linking eligibility, model-selection modes | WA |
| `ml_prefs` | `G59` (ExecutorchModelLoaderImpl) | model loader | integrity-AI model management | WA |
| `tee_prefs`, `tee_test_prefs` | `C16670jR`, `C38441fk` | config tier override + expiry; test config | on-device TEE (Theia) tier selection | WA |
| `music_prefs` | `C8XY` | server/GraphQL | music provider ids for Theia/status (identifier-shaped, not read) | WA |
| `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*` (`wa_tethered_inbox_`, `wa_tethered_inbox_meta`, `wa_tethered_shortcake_recovery`) | n/a (introduced after 36.1) | n/a | name literals present in smali (1, 3, 2, 6 classes); contents not read | WA |
| `hatch_*` / `muse_*` pref files | n/a (introduced after 36.1) | n/a | see section 4.10 | WA |

### 4.10 Hatch / Muse prefs (new since 36.1)

2.26.49.6 device has 87 new files (`hatch_*`, `muse_*`, `acs_token_WA_*`, `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*` and others; `found`, names only). Pref-file name literals in the 2.27.2.2 consumer smali tree (`found`; contents not read):

`hatch_abra_token_prefs`, `hatch_approval_notification_prefs`, `hatch_artifacts_library_prefs`, `hatch_connectors_cache`, `hatch_contacts_muse_status_prefs`, `hatch_linked_status_prefs`, `hatch_media_prefs`, `hatch_option_selections_prefs`, `hatch_pairing_prefs`, `hatch_peer_pairing_prefs`, `hatch_seen_artifacts_prefs`, `hatch_spaces_prefs`, `hatch_vm_type_hint_prefs`; `hatch_group_agent` and `hatch_group_agent_debug` are MultiAccount-factory-only (section 2.1). Purpose of each is `inferred` from the name; see [WA_HATCH_MUSE.md](WA_HATCH_MUSE.md).

### 4.11 Telemetry and daily metrics

| File | Owner (36.1) | Origin | Content / use | Src |
|------|--------------|--------|---------------|-----|
| `wam_prefs`, `wamo_afs_pref`, `WAMO_PREFERENCES` | `C24758Aoj`, `C41889Ibz`, `C08E` | WAM collector; AFS state; WAMO + server AB | analytics metric cache, async flush, sampling/toggles | WA |
| `chatCounts` | `L49`/`C13130d9` | local counters + WAM | per-chat counters, `thread_user_secret` (section 5.7) | WA |
| `bizIntegrityTelemetry`, `biz_integrity_logger`, `biz_integrity_logger_settings` | `C38340GoT`, `PTF`, `C51907NLt` | send/receive pipeline | WAM `thread_user_secret` + start time; per-biz daily message/thread counts; delivered-message hashes | WA |
| `integrity_ai_inference_daily` | `E7T` | native AI inference | integrity-AI inference analytics | WA |
| `thread_interaction_{Ai,Biz,CoreConsumer,Integrity,Notification,PrivateIntegrity,Voip}ThreadInteractionData`, `thread_interaction_conf`, `thread_interaction_at_creation_store` | `C48460Lfi` (ThreadInteractionFactory) | per-domain engagement scoring; creation ts + CMC sweep | thread engagement scoring per domain | WA |
| `media_bandwidth_shared_preferences_{new,v2,v4}`, `media_daily_usage_preferences_v1`, `media_engagement_daily_preferences_v1`, `media_user_engagement_daily_preferences` | `C173897dq`, `C181387rM`, `C173537dE`, `C8EP`, `C184347wb`, `C7XC` | bandwidth samples; daily logs | bitrate/quality adaptation, media engagement analytics | WA |
| `time_spent_prefs`, `time_spent_logging_prefs`, `thread_switch_counter`, `chat_message_engagement_pref`, `chat_display_name_logging` | `C34521Yi`, `C1D7`, `C0GS`, `C28244CPb`, `DNC` | presence tracker; counters | engagement-time and thread-switch metrics | WA |
| `single_emoji_message_daily_logging_pref`, `transcription_daily_logger`, `about_consumption_daily_logger`, `entry_point_conversions_for_sending`, `daily_metrics_prefs`, `offline_resume_metrics`, `ctwa_user_journey_metadata`, `mc_fetch_tracker` | `C23960wT`, `L49`/`KG3`, daily logger, `C08E`/`C30989Dck`, `AnonymousClass122`, `C38011f2`, `ECD`, `C34461Yc` | native/local counters | daily-rollup and funnel metrics | WA |
| `core_health_event_pref_file`, `app_health`, `anr_shared_prefs`, `ntp-scheduler`, `i_infra_prefs`, `instrumentation` | `C25539B5o`, `C66142sf`, `C28299CRn`, `CP6`, `C66212sm`, `C36381cK` | native startup events; lifecycle; NTP counters | cold/warm start, wakeups, audio-NR synth-exit stamps, time-sync heartbeat, device packaging | WA |

### 4.12 Third-party and Meta shared

| File | Source | Content / use |
|------|--------|---------------|
| `com.google.android.gms.appid` | `3P` Play Services | Play app instance id |
| `com.google.firebase.messaging` | `3P` FCM | FCM token/subscription state |
| `com.google.mlkit.internal` | `3P` ML Kit | SDK instance id + model metadata |
| `FirebaseHeartBeat<base64>` | `3P` Firebase | heartbeat; the file name embeds a base64 project/installation string (not decoded here) |
| `AwOriginVisitLoggerPrefs`, `WebViewChromiumPrefs` | `3P` Android WebView | WebView analytics, feature flags/version |
| `lacrima` | `Meta` Lacrima crash reporter | crash events, boot stamp, cross-app user id (identifier-shaped, not read); see [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) 10.2a for the Lacrima cache files |

---

## 5. Key families of the structural files

### 5.1 `ab-props` family (2.26.34.4 survey, 2.26.49.6 device, 2.27.2.2 literals)

| Key family | Type | Meaning | Version |
|------------|------|---------|---------|
| `<numeric code>` (bare numeric string, e.g. 5 digits) | boolean / int / string / float / long | AB prop value cached by wire code; names never leave the client, the code is the cache key (matches [WA_AB_PROPS.md](WA_AB_PROPS.md)) | 34.4; 6,321 numeric keys of 6,357 lines (boolean 5,180, int 891, string 242, float 36, long 3, one set) |
| `<code>_expo_key` | string | per-prop exposure-logging token (subset of codes); purpose `inferred` | 34.4: ~20 codes; 49.6 device: 412 entries |
| `ab_props:sys:last_daily_expo_key_update` | long | exposure-key daily refresh stamp | `found` in 49.6 and 2.27.2.2 literals |
| `ab_props:sys:refresh`, `:config_key`, `:fetch_attemp_count` (typo preserved), `:last_error_code`, `:last_exposure_keys` (set), `:private_experimentation_id` | long / string / int / set | fetch bookkeeping | `found` 2.27.2.2 literals |
| `ab_props:sys:last_version`, `:last_refresh_time`, `:config_hash`, `:fetch_app_version` | various | present as literals in 2.27.2.2; on the 49.6 device `last_version` and `fetch_app_version` appear only in `ab-props-backup`, and `last_refresh_time`/`config_hash` in no ab-props file | literals `found` 2.27.2.2; device `found` 49.6 |
| `mc_expo:sys:ab_key`, `mc_expo:sys:last_exposure_keys` | string / set | second exposure-key namespace | `found` 49.6 device and 2.27.2.2 literals |
| `ab_private_props:sys:last_assigned_codes`, `:last_read_time_ms`, `:last_fetch_time_ms` | string / long | `ab-private-abprop` bookkeeping (7 keys on the 49.6 device) | `found` |
| `ab-prechatd-props` | n/a | 34.4: one key (`last_daily_expo_key_update`); 49.6 device: 65-byte empty map. File-name literal still used in 2.27.2.2; whether it is empty there is `unknown` | `found` / `unknown` |
| `com.whatsapp_preferences`: `ab_props:hash_v2` (JSON string), `ab_offline_props:offline_exposure_strings`, `ab_offline_props:offline_exposure_hash_strings` (sets of pipe-delimited cohort labels) | string / set | catalogue integrity hash and offline exposure cohorts (values not reproduced) | `found` 34.4 / 49.6 |
| `groupAbProps`: `<groupJid>_<code>_value`, `_lastRefreshHash`, `_nextRefreshTimeInSeconds`; added `_<code>_exposureKey`, `_lastExposureKeyUpdateTime`, `_exposureKeysSet` (hyphenated `N-N@g.us` prefixes also occur) | boolean / string / long / set | group-level props, keyed per group JID (JID not reproduced) | 34.4 base suffixes; extras `found` 49.6; all five literals `found` 2.27.2.2 |

Cross-check (`found` 34.4, code match only): `groupAbProps` carries codes **27025**, **23245**, **23246**, **28358**, matching four of the group-level props in [WA_AB_PROPS.md](WA_AB_PROPS.md) (`poll_hide_voters_enabled_group_level`, `group_history_send_group_level`, `group_history_settings_toggle_ui_group_level`, `poll_creator_edit_enabled_group_level`). That these are "the same prop" across clients is `inferred`. Codes **31456**, **29275**, **21609** had no match in that table (`inferred`: newer group props than the AB-props snapshot).

### 5.2 `com.whatsapp_preferences_light` (34.4 survey: 490 lines, ~239 keys)

Types: boolean 62, int 49, long 80, string 291 occurrences, one map, 3 sets. A manifest of locally tracked feature areas; key names only.

| Theme | Key names | Type |
|-------|-----------|------|
| Privacy settings | `privacy_linkpreview`, `privacy_status`, `privacy_groupadd`, `privacy_channelcreation`, `privacy_calladd`, `privacy_profile_links`, `privacy_online`, `privacy_last_seen`, `privacy_profile_photo`, `privacy_stickers`, `privacy_cover_photo`, `privacy_channelview`, `privacy_setting_messages_brigading`, `read_receipts_enabled` | int enum (everyone/contacts/nobody) / bool |
| tctoken batching | `privacy_token_batch_offset_sec`, `privacy_token_last_batch_time_sec`, `nct_salt` (41.6) | long / salt; see [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md) |
| Registration / identity of this install | `registration_jid`, `registration_lid`, `cc`, `ph`, `self_lid`, `new_jid`, `registration_state`, `registration_initialized_time`, `registration_success_time_ms`, `registration_wipe_info_timestamp`, `reg_attempts_check_exist`, `reg_attempts_generate_code`, `reg_attempts_verify_code`, `registration_push_notif_code`, `registration_biz_registered_on_device`, `previous_registration_action`, `previous_registration_screen`, `pref_country_code_of_logged_out_user`, `pref_phone_number_of_logged_out_user` | string / int / long / bool; cleared by `RegistrationManager.A0I` (41.6); values withheld |
| ADV / phone id | `adv_raw_id`, `adv_current_key_index`, `adv_timestamp_sec`, `adv_last_device_job_ts`, `phoneid_id`, `phoneid_timestamp`, `phoneid_last_sync_timestamp` | mixed; values withheld |
| Push / identity-adjacent | `self_user_name`, `push:push_pkey_data`, `push:push_pkey_generate_ts`, `push:most_recent_push_received_ts`, `push:recent_push_ts`, `push:recent_push_transport`, `encrypted_rid`, `c2dm_reg_id`, `c2dm_app_vers` | string / long; values withheld |
| Feature toggles | `input_enter_send`, `has_ever_set_color_scheme`, `has_ever_set_wallpaper`, `has_ever_set_chat_theme`, `has_sent_gif`, `md_messaging_enabled`, `archive_v2_enabled`, `notify_new_message_for_archived_chats`, `is_last_video_autoplay_mute`, `signal_protocol_store_is_new`, `underage_account_banned`, `spam_banned` | bool |
| Onboarding nux | `qr_education`, `ephemeral_nux`, `ephemeral_kic_nux`, `group_status_creation_tooltip_nux`, `show_nux_group_status_v2`, `wac_intro_shown`, `show_account_switching_toast` | bool / int |
| Cron bookkeeping | `last_read_conversation_time`, `last_login_time`, `last_daily_cron`, `last_daily_event`, `last_heartbeat_login`, `last_app_open_timestamp`, `next_daily_cron_catchup`, `next_randomized_daily_cron`, `app_background_time` | long |
| Emoji / keyboard | `top_emojis`, `emoji_search_algorithm_version`, `emoji_dictionary_info`, `wa_dictionary_version`, `expressions_keyboard_selected_tab`, `expressions_tray_peek_height_portrait`, `keyboard_height_portrait`, `interface_font_size` | string / int |
| Sticker store sync | `sticker_store_last_fetch_time`, `sticker_store_etag`, `sticker_store_backoff_time`, `sticker_store_backoff_attempt`, `sticker_picker_initial_download` | long / string / int |
| Runtime permission grants | `android.permission.ACCESS_FINE_LOCATION`, `android.permission.ACCESS_COARSE_LOCATION`, `android.permission.POST_NOTIFICATIONS` | string (grant stamp, `inferred`) |

About 150 further keys (call-notification hashing, backup tokens, autoconf/FEO2 verification, live-location timers, group-join sync counters, music-eligible-country cache, username-pin upsell cycle) were not enumerated (`unknown`, listed in section 13).

### 5.3 `startup_prefs` (36 keys at 34.4)

| Key / family | Type | Meaning | Version |
|--------------|------|---------|---------|
| `registration_state` | int enum | registration FSM; `C06810Gk` predicates test 0/1 initial, 3, 4, 5, 8 (flash verify), 12, 15, 17 (email OTP), 20, 23 | `found` 41.6 |
| `startup_migrated_version` | int | migration target **20** in 2.26.41.6, **21** in 2.27.2.2 (`WaStartupSharedPreferences` compares with `0x15`, logs `upgrade from: N to: 21`, runs the migration list below the target) | `found` |
| `master_tos_accepted`, `smb_master_tos_accepted`, `ai_open_group_tos_accepted`, `ai_studio_tos_accepted`, `ai_tee_group_tos_accepted`, `ai_world_tos_accepted`, `ai_privacy_tos_accepted`, `ai_group_call_tos_accepted`, `side_chat_tos_accepted`, `incognito_tos_accepted`, `bonsai_agent_tos_accepted`, `bonsai_invoke_tos_accepted`, `bonsai_meta_ai_shortcut_tos_accepted` | bool | local mirror of AI ToS acceptance (section 7); `*_discover_tos_accepted` flags exist at 34.4 only | `found` 34.4; 2.27.2.2 literals in `X/1ec` |
| `app_lock_auth_needed`, `is_following_newsletters`, `privacy_group_creation_enabled`, `paa_from_pma_in_overflow_menu` | bool | feature/lock state | `found` 34.4 |
| `async_tasks_pending_for_version_change`, `run_on_connect_tasks_for_version_change` | bool | version-change task gates | `found` 34.4 |
| `force_db_check`, `force_wadb_check` | bool | force integrity check of msgstore / `wa.db` (cleared by `C0HS.BoJ`, `C12650bW.onCreate`) | `found` 41.6 |
| `pending_repair_db_name`, `_db_file_id`, `_corruption_type`, `_attempt_count`, `_request_id`, `_timestamp`, `_gate_suppressed` | string / int / long / bool | database repair queue | `found` 41.6 |
| `client_server_time_diff`, `client_ntp_time_diff` | long | clock skew (ms) | `found` 34.4 |
| `pref_device_type`, `registration_device_id` (small ordinal), `profile_photo_thumb_id`, `profile_photo_full_id`, `privacy_dependent_account_messages`, `most_recent_navigated_to_home_tab_id`, `year_class_cached_value_pref`, `year_class_cached_value_2016_pref`, `version` (app version string), `privacy_fingerprint_enabled`, `night_mode` | mixed | structural | `found` 34.4 / 41.6 |
| `push_name` | string | own display name | key only; value withheld |

### 5.4 `syncd_prefs`

| Key | Type | Version / note |
|-----|------|----------------|
| `syncd_dirty`, `syncd_bootstrap_state`, `mutation_counter`, `is_syncd_pure_lid_session` | int / int / long / bool | 34.4; literals in `X/0jX` / `X/0l8` at 2.27.2.2 |
| `syncd_first_companion_reg_logging_time`, `syncd_last_device_reg_time` | long | 34.4; `syncd_last_device_reg_time` in `X/0eu` at 2.27.2.2 |
| `syncd_bootstrapped_mutations` | set of ~51 mutation-type names (e.g. `setting_chatLock`, `thread_pin`, `mute`, `archive`, `label_edit`, `call_log`, `star`, `interactive_message_action`, `device_capabilities`, `lid_contact`, `waffle_account_link_state`) | 34.4; on the 49.6 device it appears only in the per-account copy |
| `syncd_dirty_reason`, `syncd_failure`, `syncd_last_companion_dereg_time`, `syncd_last_companion_dereg_logging_time`, `syncd_last_lthash_consistency_check_time`, `syncd_has_logged_snapshot_mac_mismatch_in_patch` | mixed | added after 34.4 (`found` 49.6; literals unchanged 2.27.2.2) |

Whether `syncd_bootstrapped_mutations` equals the action-type list in [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md) was not diffed (`unknown`; names suggest it, `inferred`). The top-level `syncd_prefs` has only 3 keys on the 49.6 device, so most keys are per-account or state-dependent.

### 5.5 `backup_prefs` (44 keys at 34.4)

| Key family | Type | Meaning |
|------------|------|---------|
| `<db>_backup_size`, `<db>_backup_status` for `wa-db`, `stickers-db`, `commerce-db`, `chat-settings`, `status_db`, `chatlock_backup`, `payment-backgrounds-v2`, `offloaded-media.db`, `avatar-token` | long / int enum | per-database backup bookkeeping |
| `gdrive_state`, `backup_provider`, `backup_encryption_method`, `encrypted_backup_fleet_migration_state`, `encrypted_backup_num_attempts_remaining`, `google_restore_result`, `msg_restore_timestamp`, `last_seen_app_version`, `device_backup_integration_enabled`, `cloud_api_type` (e.g. a provider label), `gdrive_setup_user_prompted_count` | int / string / long / bool | provider and restore state (`C22090sX`, 41.6) |
| `blocking_restore_in_progress`, `restore_was_skipped`, `restore_funnel_logging_enabled`, `restore_second_verification_needed`, `is_new_device_backup_user`, `force_base_backup_after_lid_migration` | bool | restore flags |

### 5.6 `route_selector_prefs`

One key, `media_conn` (string, JSON). The JSON also carries an auth token and an IP token, so the value is never reproduced. Field names (`found` 34.4, 49.6, 2.27.2.2; classes `X/26p`, `X/1o7`): `auth_token`, `conn_ttl`, `auth_ttl`, `max_buckets`, `hosts` (array of `{hostname, ip4, ip6, fallback_hostname, fallback_ip4, fallback_ip6, download_buckets, type, force_ip}`), `send_time_abs_ms`, `last_id`, `is_new`, `max_autodownload_retry`, `max_manual_retry`, `ip_token`, `set_ip_token`; 2.27.2.2 also shows `type`, `upload`, `download` literals. Wire context: [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md). Lesson: a structural-looking file name can still hide a token inside a JSON string value.

### 5.7 Small structural files

| File | Keys (types) | Notes |
|------|--------------|-------|
| `chatCounts` | per-chat counters; `thread_user_secret` (32 random bytes, base64) | `WamThreadIdManager` HMACs thread ids with the secret; `RP5.A0w` keeps it across a reset (41.6); literal in 2.27.2.2 |
| `critical_event_client_prefs` | `build_version` (int), `critical_event_client_config` (string: ~50 `<event>:<sample-rate>:<epoch-ms>` triples joined by `;`) | sampling rules, config-refresh stamps; literals `X/7RO` (2.27.2.2) |
| `security_prefs` | `defense_mode_enabled`, `defense_mode_server_enabled`, `eavesdrop_detection_enabled`, `lockout_*` per category (bool), `privtok_reliability_last_upload_msec` (long) | `lockout_*` and defense-mode written by `C24420AjD.Bpz(Map)` from a server privacy sync; upload stamp by `C24044Ad3` (tag `PrivacyToken`) on daily cron |
| `tos_gating_prefs` | `tos_acceptance_state_<suffix>` (int enum), `tos_last_refresh_timestamp_<suffix>` (long), `tos_fetch_iteration`, `request_refresh_rate_seconds` | suffix is `20210210`, built as prefix + suffix; the "seconds" field is millisecond-scaled (1 day), `inferred` naming/unit mismatch |
| `username_prefs` | `username_reservation_state` (string enum), `username_ever_reserved`, `username_ever_created`, `username_pin`, `is_username_revoked`, `is_teen_account` | `username_fetched` (34.4) is not a literal in 49.6 or 2.27.2.2; on the 49.6 device `username_ever_reserved` and `username_fetched` were absent and `username_ever_created` present |
| `interop_ui` | `unified_inbox_option`, `who_can_add_me_to_interop_groups` (int enums), `has_previously_onboarded` (bool), numeric-keyed app-name strings, set `optedInIntegratorNames` | `has_previously_onboarded` literal in `InteropSettingsMainFragment`, `X/Juj` (2.27.2.2); not present on the 49.6 device |
| `interop_badge_prefs` | `pref_interop_badge_{home,setting,account,third_party_chats}_state` (int) | 2.27.2.2 literal `found` |
| `newsletter_prefs` | `newsletter_status_self_reactions_fetched`, `newsletter_message_received`, `newsletter_migrated_version`, `newsletter_multi_admin_nux`, `newsletter_wrong_ref_cleanup_version`, `newsletter_my_reactions_fetched`, `reco_newsletters_are_interest_filtered` + one long | 34.4 |
| `disappearing_mode_prefs` | `disappearing_mode_duration_int` (seconds), `after_read_duration_int`, `disappearing_mode_timestamp` | 34.4 |
| `embeds_prefs` | `pref_key_index_state_version` (int), `pref_key_oldest_to_be_indexed_ts` (long; `Long.MAX_VALUE` is the "not set" sentinel) | 34.4 |
| `block_reasons_prefs` | `biz_block_reasons` (JSON of localized labels), `_language`, `_country`, `_version`, `_api_back_off_days`, `_api_cooling_timestamp` | 34.4 |
| `contact_sync_prefs` | per-domain backoff/full-sync longs for `text_status`, `reachability`, `delta`, `contact`, `sidelist`, `disappearing_mode`, `business`, `lid`, `devices`, `status`, `payment`, `bot`, `picture`; `contact_version` (int); one key holds an e-mail-shaped value (key withheld here, value never read) | 34.4 |
| `network_resources_pref` | 76 `int downloadstate/<asset-id>` keys, single observed value 3 (completed sentinel, `inferred`) | 34.4 |
| `stickers` | int usage counters (`sticker_send_count`, `sticker_send_from_favorites_count`, `sticker_pack_delete_count`, ...), bool migration flags (`third_party_sticker_migration_completed`, `third_party_sticker_cache_cleanup_completed`, `pref_avatar_workers_cancelled`) | 34.4 |
| `meta_ai_prefs` | `meta_ai_selected_mode` (int enum), `ai_default_bot_ftux_state`, `meta_ai_overscroll_tooltip_count`, `meta_ai_threads_tooltip_seen`, `straw_hat_ab_prop_state` (bool; AB-mirrored flag, `inferred`), `meta_ai_premium_model_quota_exceeding_ts`, `serialized_model_selection_modes` (JSON: model id/type/title/subtitle/icon), `model_selection_last_fetch_ts` | 34.4 |

---

## 6. Credential and key-holding prefs (names only)

No value in these files is reproduced or was read for this report beyond key names. Owner/writer/reader ids are 2.26.36.1 (`found`) unless tagged.

| File | Keys / structure | Writer (data source) | Reader / use | Tier |
|------|------------------|----------------------|--------------|------|
| `keystore` | `client_static_keypair_enc`, `client_static_keypair_pwd_enc`, `client_static_keypair_enc_success`/`_failed`, `can_user_android_key_store`, `server_static_public` (32-byte X25519), `server_static_pq_public` (~800-byte PQ KEM public key), `remaining_auth_key_rotation_attempts`, `last_failed_/last_succeeded_auth_key_rotation_attempt`, `android_key_store_verified_failures` | `C266012a.A0B()` seals the Noise client static keypair with AndroidKeyStore (JNI); `_pwd_enc` is the password-KDF fallback used when `can_user_android_key_store=false`; `C17V` rotation: quota from the auth-key IQ response, 30-min retry backoff, 24-h minimum interval | Noise handshake static keys; recovery when failure threshold crossed. Decrypt/Baileys mapping: [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) 5.1 (`tested` there, 2.26.36.1) | `found`; 2.27.2.2 literals `X/2H6`, `X/18W`, `X/OYR`, `X/18a` |
| `ohai_key_config` | `id`, `kem`, `kdf`, `aead`, `public_key`, `expiration_date` | OHAI key-config fetch (`WaOhaiHttpClient`, `X/HcW` at 2.27.2.2); actual write site not visible in Java | `HUF` (OHAI manager) encapsulates Private Processing requests. Observed ids on the 36.1 device: `kem=32` (DHKEM X25519 / HKDF-SHA256), `kdf=1` (HKDF-SHA256), `aead=1` (AES-128-GCM), `id=150`; this corrects an earlier ChaCha20-Poly1305 guess. Values come from the server and were not re-read at 2.27.2.2 | fields `found`; write site `inferred` |
| `nc_prefs` | `encryption_secret_key`, `encryption_secret_key_list` (rotation set with key ids), `Base64(protobuf)` | `C268012u.A05()` from a server-provided metadata key | `C268012u.A01()/A02()` encrypt/decrypt ClientContactMetadata; `A04()` clears | `found` |
| `migration_export` | `/export/enc/prefetched/{owner, version, account_hash, server_salt, seed, last_fetch_time}` | `C29158Cld.A02()` from a server export handshake | `A01()` derives export-encryption keys (`seed` base material, `server_salt` KDF salt); `A08()` wipes the keys on completion | `found` |
| `wacrypto` | `signed_prekey_id_seed_migration_completed` (bool) | `CNV.A00()` local migration | gates legacy vs seed-based Signal signed-prekey id generation | `found` |
| `canonical_ent_credentials` | `fb_id`, `access_token`, `password`, `timestamp_ms`, `ttl_seconds`, `analytics_claim`, `user_lid` | `C29411Dn.A05` via `CanonicalUserCompanionDeviceManager.onCredentialsReceived(...)` (HTTP/JSON companion credential provisioning, shim `C18180m0` = FBCredentialsStore) | `A00()` reads a credential struct, gated by `A04()` (stored `user_lid` must match the current account LID) and AB props. Meta-account side of login; WhatsApp side is OPAQUE | `found` |
| `fb_credentials_prefs` | `pref_fb_user_credentials_encrypted` (encrypted JSON blob), `pref_fb_user_certs_encrypted`, `pref_fb_canonical_credential_validation_status_<id>` | `C18190m1.A01()` from the same provisioning path, encrypted via `C18270m9.A01()` | `C18180m0.A03()` decrypts; WAFFLE/accounts-center link | `found` |
| `account_linking_prefs` | `pre_consent_bloks_integrity_{timestamp, disclosure_id, df_token, enc_token, jurisdiction}` (df/enc Base64; empty in the dump) | `C139275yi` (`BloksPreConsentGraphqlIntegrityCheck` handler) from an XMPP IQ response | `C118705Cl.A00()` feeds WAFFLE link validation | `found` |
| `nta_bundle_cache` | `encrypted_bundle`, `eligibility_flags` (JSON proto), `data_checksum`, `wa_rpc_session_id`, `schema_version` (2), `cache_ttl_sec`, `last_refreshed_ts` | `NtaBundleCacheManager.A02` after MEX `MexGetCacheableUnlinkedBundleApi.A00()` | `A04()` preload; `A00()` TTL validation (`now - last_refreshed >= cache_ttl*1000`) gates the encrypted nested-account bundle | `found` |
| `mft_trusted_device_prefs` | `tdf_shared_prefs_key` (JSON: device binding + `family_device_id`) | `L0X` from GraphQL mutation `fbpay_create_authentication_ticket_based_factor` | trusted-device factor | `found` |
| `bot_pki_crl_prefs` | `whatsapp_feature/crl-data`, `whatsapp_simple_signal/crl-data`, `crl-fetched-at`, `crl-next-update` | `DN7` from a server cert-delivery IQ | bot PKI cert chain + CRL (public CA material, blobs omitted) | `found` key names |
| `security_prefs` | section 5.7 | `C24420AjD`, `C24044Ad3` | `C13700e6.A02(id)` gates privacy enforcement, defense-mode UI, eavesdrop detection | `found` |
| `device_capabilities` | `registered_devices` (set of companion device JIDs), per-device `chat_lock_support_level:<deviceJid>`, `member_tag_{sender,receiver}_enabled`, `contact_refresh_supported` | `C721936w.A03(Set)` on pairing lifecycle; `C3FP.Bgx(DeviceJid, caps)` from the device-capabilities handshake protobuf | `C721936w.A01()`; per-device ints gate chat-lock enforcement and capability UI. Linked-device context: [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) | `found` |
| `companion_mode_prefs` | `primary_features` (StringSet), `previously_logged_out_from_primary`, `companion_syncd_critical_bootstrap_state` | `C25547B5w` (from `primaryFeature_` protobuf flags), `C0SG` (logout event), `C051408u` | companion sync/bootstrap flags, signed identity | `found` |
| `acs_token_*` | single token entry per ACS service | `AcsTokenRepository` | per-service ACS auth | `found` name; content not read |

Other files that hold identifier-shaped values (key names noted, values not read): `voip_prefs` (`previous_call_peer_id`, `previous_relay_call_uuid`), `pixel_besties` (`device_identifier`), `lacrima`, `music_prefs`, `com.whatsapp_preferences_light` (identity keys above).

---

## 7. AI ToS flag catalogue

Two mirrors: `bonsai_prefs` stores `ai_entry_point_<NAME>_TOS` (int, `YYYYMMDD` ToS-version marker) or plain booleans; `startup_prefs` stores `*_tos_accepted` booleans (section 5.3). Owner `C4EV` (bonsai, 36.1); startup class `X/1ec` (2.27.2.2).

| Era | Names | Tier |
|-----|-------|------|
| 34.4 (`bonsai_prefs`, 15 keys) | `MASTER_TOS`, `AI_OPEN_GROUP_TOS`, `AI_OPEN_GROUP_DISCOVER_TOS`, `AGENT_TOS`, `AI_PRIVACY_TOS`, `INVOKE_TOS`, `SIDE_CHAT_TOS`, `AI_TEE_GROUP_TOS`, `AI_STUDIO_TOS`, `META_AI_SHORTCUT_TOS`, `AI_TEE_GROUP_DISCOVER_TOS`; bools `meta_ai_imagine_me_tos_accepted`, `ai_threads_post_compatible_setup_done`, `ai_inline_tos_rendered`, `ai_threads_companion_compatible` | `found` |
| 2.26.49.6 | `*_DISCOVER_TOS` entries and their startup flags gone; `AI_WORLD`, `IMAGINE_ME`, `GROUP_CALL_*`, `INCOGNITO` and regional BR/US/EU variants added; 49.6 device `bonsai_prefs` also has a per-bot `bot_command_last_fetch_<jid>` key | `found` |
| 2.27.2.2 enum `X/1mU` | still holds `MASTER_TOS`, `AI_OPEN_GROUP_TOS`, `AGENT_TOS`, `AI_PRIVACY_TOS`, `INVOKE_TOS`, `SIDE_CHAT_TOS`, `AI_TEE_GROUP_TOS`, `AI_STUDIO_TOS`, `META_AI_SHORTCUT_TOS`, `AI_WORLD_TOS`, `IMAGINE_ME_TOS`, `INCOGNITO_TOS`, `AI_GROUP_CALL_*`, `WARP_TOS`, `*_INLINE_*` and BR/EU/UK/US variants; zero `DISCOVER_TOS` matches anywhere in the smali tree | `found`; regional/inline names not re-read |
| 2.27.2.2 `BotInteractionType` (`com.whatsapp.bot.infra.core.tos`, smali_classes2) | `.enum` with `$VALUES` size 23 (0x17): 16 plain constants (`AGENT_TOS`, `AI_GROUP_CALL_{CALLEE,CALLER,START_CALL}_TOS`, `AI_OPEN_GROUP_TOS`, `AI_PRIVACY_TOS`, `AI_TEE_GROUP_TOS`, `AI_VOICE_FAB`, `AI_VOICE_WAVEFORM`, `AI_WORLD_TOS`, `INCOGNITO_TOS`, `MASTER_TOS`, `META_AI_IMAGINE_ME_NUX/TOS`, `SIDE_CHAT_TOS`, `SMB_MASTER_TOS`) + 7 constant-body subclasses `X/1q5`..`X/1qB` (`AI_STUDIO_TOS`, `META_AI_SHORTCUT_TOS`, `INVOKE_TOS`, `WARP_TOS`, `AI_GROUP_AGENT_NON_INITIATOR_NUX`, `AI_GROUP_MUSE_INITIATOR_NUX`, `AI_HATCH_M2M_CONSENT`); 16 + 7 = 23. Whether 49.6 had the same set is `unknown` | `found` / delta `unknown` |

Note: an earlier research archive pass read the single-value classes `X/1q5`..`X/1qB` as *not* `BotInteractionType`; the recheck overturned that (they are enum constant bodies with `.super BotInteractionType`).

---

## 8. Telemetry and daily-metric prefs: shape

The 190-file catalog is mostly bookkeeping. Recurring shapes (`found` structurally across the 193-file scan, 36.1):

| Shape | Examples | Content |
|-------|----------|---------|
| Daily rollup counters | `*_daily_*`, `single_emoji_message_daily_logging_pref`, `transcription_daily_logger`, `qr_code_daily_prefs`, `vpa_daily_prefs` | `int` counters + last-rollup `long` |
| Sync backoff / last-sync stamps | `contact_sync_prefs`, `mc_fetch_tracker`, `sticker_store_*` | `long` per sync domain |
| Impression / QP tracking | `status_logged_qp_events`, `com.whatsapp.psa.qp_surface`, `aura_upsell_impression_prefs`, `username_pin_upsell_banner` | event-id sets, last-shown stamps (rate limit) |
| Per-day JSON blobs | `chat_message_engagement_pref`, `status_ranking_prefs` | JSON keyed by calendar date; field names `sent`, `received`, `min`/`p50`/`p75`/`p90`/`p95`/`max`; counts are real activity and not reproduced |
| Sampling / config tables | `critical_event_client_prefs`, `field-stats-events-sampling`, `WAMO_PREFERENCES` | rate tables from AB props / server |
| Thread-interaction scoring | `thread_interaction_*` (8 files, one factory `C48460Lfi`) | per-domain engagement scores + creation timestamps + sweep flag |
| Empty `<map/>` placeholders | e.g. `about_consumption_daily_logger` in the 36.1 dump | no keys |

WAM event semantics: [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md).

---

## 9. Non-WhatsApp files

### 9.1 Third-party

`com.google.android.gms.appid`, `com.google.firebase.messaging`, `com.google.mlkit.internal`, `FirebaseHeartBeat<base64>`, `AwOriginVisitLoggerPrefs`, `WebViewChromiumPrefs` (6 files, `3P`); `lacrima` is `Meta` (section 4.12).

### 9.2 Mod-owned files (WAEnhancer-style)

| File | Keys | Status |
|------|------|--------|
| `WaGlobal` | `ghostmode`, `need_restart`, `pending_changes`, `ignored_version` | mod settings store, written by an Xposed hook; `ghostmode`/`WaGlobal` literals occur nowhere in 2.26.36.1 or 2.27.2.2 smali (`found`, absence only) |
| `UnobfuscatorCache`, `UnobfuscatorCacheStrings` | `wae_version_name`, `loadExpirationClass`; string-resource ids | runtime class/string de-obfuscation cache of the mod |
| `sender_key_bucketing_rollback` | `manual_enabled`, `primcomp_enabled` | classed as mod artifact in the 36.1 note; **contradicted** at 49.6/2.27.2.2: stock smali `X/Gsl` / `X/EfQ` logs `SenderKeyBucketingRollback/rollback detected primcomp=... manual=...`. The file name and both key names are not string literals in 49.6 or 2.27.2.2. Origin of the file name stays `unknown`; the stock-component reading is `inferred` |

The 36.1 data root came from a modded install, so these files must not be attributed to WhatsApp. None of the three exists on the 49.6 device (top-level or per-account); that proves nothing about whether the mod was ever installed there (`unknown`). Related: [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md).

---

## 10. Version drift

### 10.1 File and key counts

| Version | Source | Top-level files | Notes |
|---------|--------|-----------------|-------|
| 2.26.34.4 | device | 190 | original survey |
| 2.26.36.1 | device | 193 | adds notably `nta_bundle_cache`, `migration_export`, WAFFLE prefs |
| 2.26.49.6 | device, upgraded from 47.5 | 261 (+ 158 per-account) | 87 new, 14 documented files gone |
| 2.27.2.2 | smali only | `unknown` | no data root |

2.26.49.6 `ab-props.xml`: 8,075 numeric keys, 412 `<code>_expo_key`; types boolean 6,618, int 1,097, string 726, float 51, long 2, set 2 (34.4: 6,321 numeric, boolean 5,180, int 891, string 242, float 36, long 3). `found`.

### 10.2 Changes (checked against 2.26.34.4 unless noted)

| Item | Change | Tier | Version |
|------|--------|------|---------|
| `ab_table_init_prefs` / `pref_ab_table_last_completed_init_ver` | file removed; state moved to `wa.db` `wa_props` rows `ab_table_last_completed_init_ver`, `ab_table_checkpoint_init_ver`, `ab_table_last_processed_id` (TEXT). These are the **address-book rebuild checkpoint** (`AbTableInitStore`), not A/B experiment props. Literal `ab_table_last_completed_init_ver` is in `AbTableInit$startRebuild$1` and `X/3Wd`; the prefs literals exist in neither consumer nor Business 2.27.2.2 | `found` | 49.6, 2.27.2.2 |
| `ab-prechatd-props` | one key at 34.4, empty map at 49.6 | `found` | 49.6 |
| `ab-private-abprop` | 1 key at 34.4, 7 keys at 49.6 | `found` | 49.6 |
| `username_prefs` | `username_ever_reserved`, `username_fetched` absent, `username_ever_created` present | `found` | 49.6 device |
| `interop_ui` | documented key set absent on the device | `found` | 49.6 device |
| `startup_prefs` | AI ToS flag set changed (section 7); `startup_migrated_version` 20 to 21 | `found` | 49.6 / 2.27.2.2 |
| `syncd_prefs` | six keys added (section 5.4); literals moved between classes at 2.27.2.2, key set unchanged | `found` | 49.6 / 2.27.2.2 |
| Removed from the 49.6 device | 14 documented files incl. `ab_table_init_prefs`, `chat_lock`, `device_capabilities`, `instrumentation`, `switcher_prefs`, `ptv_prefs`, `tee_test_prefs` | `found` | 49.6 device |
| New at 49.6 | `hatch_*`, `muse_*`, `acs_token_WA_*`, `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*` | `found` (names) | 49.6 device |
| Literal still in 2.27.2.2 smali | `chat_lock`, `switcher_prefs`, `instrumentation`, `ptv_prefs`, `tee_test_prefs`, `device_capabilities` (each in 1 to 8 classes, consumer and Business). Literal presence does not show the file is created; the 49.6 device lacked them. `chat_lock` and `device_capabilities` are short generic strings and may be used for other purposes | `found` literals; instantiation `unknown` | 2.27.2.2 |

### 10.3 2.27.2.2 literal spot check

Counts of smali classes containing the exact quoted name, consumer `com.whatsapp` / Business `com.whatsapp.w4b` (`found`, own check, 2026-12-31). Business shows the same shared pref layer; contents were not diffed.

| Name | Consumer | Business |
|------|----------|----------|
| `ab-props` | 13 | 13 |
| `keystore` | 8 | 8 |
| `chat_lock` | 8 | 8 |
| `device_capabilities` | 6 | 6 |
| `scam_detection_prefs` | 3 | 3 |
| `nc_prefs`, `voip_prefs` | 2, 2 | 2, 2 |
| `private_ai_prefs`, `switcher_prefs`, `instrumentation`, `ptv_prefs`, `tee_test_prefs` | 1 each | 1 each |
| `groupAbProps`, `security_prefs`, `chatCounts`, `thread_user_secret`, `usernames_prefs`, `fb_credentials_prefs`, `account_linking_prefs` | 2, 4, 5, 2, 2, 2, 2 | not checked |
| `wacrypto`, `nta_bundle_cache`, `canonical_ent_credentials`, `mft_trusted_device_prefs` | 1 each | not checked |
| `ab_table_init_prefs`, `WaGlobal`, `ghostmode` | 0 | 0 for `ab_table_init_prefs`; others not checked |

### 10.4 Multi-account layout (2.26.49.6 device, `found`)

Account-scoped prefs live in `accounts/<dir_id>/shared_prefs/` (158 files, dir `1013`); 155 of those names also exist at top level. `syncd_bootstrapped_mutations` appears only in the per-account copy. Files whose names are in the MultiAccount-only set (section 2.1) must be created through `MultiAccountSharedPreferencesFactory`. Which files are per-account vs global on 2.27.2.2 is `unknown`.

---

## 11. Data-origin summary

| Origin | Files (representative) | Tier |
|--------|------------------------|------|
| Server config / IQ / GraphQL / MEX | `ab-*`, `groupAbProps`, `route_selector_prefs`, `block_reasons_prefs`, `report_reasons_prefs`, `meta_ai_prefs`, `ai_subscription_prefs`, `tos_gating_prefs`, `nta_bundle_cache`, `account_linking_prefs`, `security_prefs` (defense/lockout), `bot_pki_crl_prefs`, `nc_prefs`, `migration_export`, `ohai_key_config` | `found` where a call site is cited, else `inferred` |
| User input / settings | `com.whatsapp_preferences_light` (privacy, toggles), `register_phone_prefs`, `bonsai_prefs`, `status_prefs`, `disappearing_mode_prefs`, `chat_lock` | `found` / `inferred` |
| Local counters / daily rollups | telemetry files (section 8), `stickers`, `chatCounts` | `inferred` |
| Native (`.so` through JNI) | `keystore` client key sealing, `integrity_ai_inference_daily`, `delay_handler_*`, `embeds_prefs`, `ptt_prefs`, `offline_resume_metrics`, `daily_metrics_prefs`; `ohai_key_config` write site inferred native/inline | mixed |
| Companion provisioning (HTTP/JSON) | `canonical_ent_credentials`, `fb_credentials_prefs` | `found` |

---

## 12. Key distinctions

| Do not confuse | With |
|----------------|------|
| `ab-props` (SharedPreferences, A/B experiment values by wire code) | `wa.db` `wa_props` `ab_table_*` rows (address-book rebuild checkpoint) |
| `keystore.xml` Noise static keys | `axolotl.db` Signal session/identity keys (different store, [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) section 5) |
| `canonical_ent_credentials` (Meta ENT credential, companion-provisioned) | OPAQUE password login (WhatsApp side, [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md)) |
| `nta_bundle_cache` (WAFFLE account-linking cache; NTA = account-linking client cache, resolved in 36.1 code) | any traffic-analysis meaning of "NTA" |
| `WaGlobal` / `Unobfuscator*` (mod) | WhatsApp prefs |
| `outgoing_offer_tracker` (payment offers) | call offers (`unacked_call_stanzas`, `voip_prefs`) |
| `com.whatsapp_preferences` (plain Android file, AB hashes) | `com.whatsapp_preferences_light` (identity-heavy settings, `C09E`) |
| `tos_gating_prefs` (server ToS fetch gating) | `startup_prefs`/`bonsai_prefs` AI ToS acceptance flags |
| MultiAccount-only pref names | names the plain factory may create |

Error case: creating a MultiAccount-only name through the standard factory fails with the `Pref not allowed to instantiate using SharedPreferencesFactory` message (section 2.1).

---

## 13. Notes / limits

Static analysis only; no traffic was observed and nothing here is runtime `tested`. Device-derived rows come from key-name-only reads of local data roots (2.26.34.4, 2.26.36.1, 2.26.49.6); smali rows are string literals and class structure. Obfuscated class ids are version-specific and were not re-resolved for 2.27.2.2 (the ids in section 4 and 6 are 2.26.36.1 unless tagged). The 174-file owner/writer/reader inventory was compiled by an automated multi-pass trace on 2.26.36.1 and was not hand-verified per row; only the 15 security-relevant files and the mod files were. Header version 2.27.2.2 reflects the literal checks of sections 5-7 and 10; the catalog itself is a 36.1 to 49.6 device picture.

| # | Unknown / not re-verified | Tier |
|---|---------------------------|------|
| 1 | File count, value-type distributions and per-account layout of a 2.27.2.2 install (no data root read) | `unknown` |
| 2 | Owner/writer/reader class ids for 2.27.2.2 (rotated; only the ids named in sections 5-7 were seen) | `unknown` |
| 3 | Whether `ab-prechatd-props.xml` is empty on 2.27.2.2 | `unknown` |
| 4 | Dynamic build of `username_fetched` (not a literal at 49.6/2.27.2.2) | `unknown` |
| 5 | Origin of the `sender_key_bucketing_rollback` file name and its two keys | `unknown` |
| 6 | `ohai_key_config` write site (not visible in Java) and the 2.27.2.2 server-supplied values of `kem`/`kdf`/`aead` | `unknown` |
| 7 | Whether the mod was never installed or was removed on the 49.6 device | `unknown` |
| 8 | Whether `syncd_bootstrapped_mutations` equals the action-type list of [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md) (no diff done) | `unknown` |
| 9 | Whether 49.6 had the same 23 `BotInteractionType` values; regional BR/EU/UK/US and `*_INLINE_*` names of `X/1mU` not re-read | `unknown` |
| 10 | Semantics of the `C00G(boolean,boolean,boolean)` factory flags and of the special name sets `A00`-`A04` | `unknown` |
| 11 | Whether files whose literals remain in 2.27.2.2 (`chat_lock`, `switcher_prefs`, `instrumentation`, `ptv_prefs`, `tee_test_prefs`, `device_capabilities`) are still created | `unknown` |
| 12 | Contents, keys and purposes of the 87 files new at 49.6 (`hatch_*`, `muse_*`, `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*`); only names are known | `unknown` |
| 13 | About 150 `com.whatsapp_preferences_light` keys not enumerated in the research archive | `unknown` |
| 14 | Business-specific differences in pref contents (only literal presence compared; consumer-only literals of section 10.3 not checked in Business) | `unknown` |
| 15 | Per-row accuracy of the automated 174-file inventory (owner, origin, reader) | `inferred` |
| 16 | Purpose of `<code>_expo_key` and `mc_expo:*` exposure keys beyond "exposure-logging tokens" | `inferred` |

Not read for this report: any pref value, binary cache content, the SQLite layer (see [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md)), and the Lacrima/WatLS cache files.
