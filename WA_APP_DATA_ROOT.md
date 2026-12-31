# WhatsApp App Data Root — Full RE Report
**Version:** 2.26.49.6 | **Date:** 2026-12-31
**Scope:** File-by-file map of the Android app private data directory (`/data/data/com.whatsapp`): multi-account layout, `shared_prefs/` families, every SQLite database, `files/`, `cache/`, small `app_*` directories, with purpose, writer/reader, lifecycle and sensitivity class per entry. Structure only, no values

---

## 1. Overview

### 1.1 What this report is

| Item | Detail | Tier |
|---|---|---|
| Source | Structural survey of one consumer 2.26.49.6 data root (rooted-device pull, 2456 files in 15 top-level areas, about 346 MB) joined with the 2.26.49.6 smali. The pull itself is private and not in this repo | `found` |
| Method | Static: file listing, `PRAGMA`/`sqlite_master` on private copies, header bytes, key names, and string/call-site reading in smali. Database rows and pref values were never read | `found` |
| Privacy rule | File, key, table and column names, formats, sizes and roles only. No values, JIDs, numbers, tokens, keys, message text or contact data. Secret-class files are described by role | n/a |
| Nothing `tested` | No live run, no traffic claim. Writer/reader claims are `found` where a file/key/table literal sits in smali; feature meaning is `inferred` where only names support it | n/a |
| Version scope | Content is 2.26.49.6. Re-check for this report: ~45 file/DB name literals (section 12.2) are present in the 2.27.2.2 consumer smali, which proves name continuity only, not owners or layout. Business (`com.whatsapp.w4b`) was not surveyed | `found` (names) |
| Obfuscated ids | `X/...` and `X.0le` style ids are 49.6 locators and rotate every build; each is paired with a stable string or behaviour. Package-named classes (`com.whatsapp...`, `androidx...`, `com.facebook...`) are stable | n/a |

### 1.2 Top-level layout

| Area (relative to data root) | Files | Detail in |
|---|---:|---|
| `shared_prefs/` (top level) | 261 | section 3 |
| `accounts/<dir_id>/` (shared_prefs 158 files, plus databases, files, cache, no_backup) | 158 prefs + trees | sections 2, 3.6 |
| `databases/` (19 databases + WAL/SHM/journal companions) | 19 DBs | section 4 |
| `files/` (+ `accounts/<id>/files/`) | about 1200 | section 5 |
| `cache/` (+ `accounts/<id>/cache/`) | 326 | section 6 |
| `app_*`, `lib-assets/`, `modules/`, `no_backup/`, `code_cache/`, `app_webview/` | about 65 | section 7 |
| `app_account_switching/` | 2 | section 2.3 |

### 1.3 Relation to other reports

| Report | Relation |
|---|---|
| `WA_LOCAL_STORAGE.md` | Feature-level view (key tables and columns of msgstore/wa/axolotl, crypt15, wipe rules, 2.26.41.6). This report is the per-file device inventory at 2.26.49.6; it does not repeat table-column detail |
| `WA_AB_PROPS.md` | `ab-props` store semantics and the MobileConfig layer (`params_map_v4_u*`), see 5.7 |
| `WA_WAM_ANALYTICS.md` | WAM event semantics behind the telemetry prefs and `files/wam/` |
| `WA_NATIVE_LIBS.md` | The 84 `.so` files in `files/decompressed/libs.spo/` |
| `WA_CLIENT_MOD_DETECTION.md` | Mod footprint inside a data root (section 10 here) |
| `WA_APPSTATE_SYNC.md`, `WA_ACCOUNT_SECURITY.md`, `WA_LINKED_DEVICE_PAIRING.md` | Semantics for `sync.db`, auth-key/password files, `companion_devices.db` |

### 1.4 Sensitivity classes used

| Class | Meaning |
|---|---|
| `secret` | Credential or key material, tickets, tokens |
| `identifier` | Per-install or per-user id, JID/LID/number bearing |
| `content` | Message-derived text, media, URLs |
| `config` | Server- or AB-driven settings and caches |
| `telemetry` | Counters and timestamps feeding analytics |
| `none` | Public assets, generic bookkeeping |

---

## 2. Multi-account layout

### 2.1 Roots

| Item | Finding | Tier |
|---|---|---|
| Primary account | Uses the plain top-level `databases/ files/ shared_prefs/ cache/ no_backup/ code_cache/`. Its registry `dir_id` is the empty string | `found` (registry), `inferred` (reading) |
| Secondary account | Lives under `accounts/<dir_id>/{databases,files,cache,no_backup,code_cache,shared_prefs}`. This pull has `1013` with data; `1008` and `1009` are empty skeletons (never registered, ids are not reused) | `found` |
| Context wrapper | Application base wraps the base context in a `ContextWrapper` whose log tag is `FileSystemInterceptingContextWrapper` (`X/00B`); it re-routes `getFilesDir`, `getCacheDir`, `getCodeCacheDir`, `getNoBackupFilesDir`, `getDir`, `getDatabasePath`, `openOrCreateDatabase` and related to an account-scoped provider (`X/06y`) once the "ultralight ready" flag is set | `found` |
| Path builders | `X/06y` builds `<dataDir>/accounts/<dirId>/<cache\|files\|databases>`; `X/59Y` is a read-only resolver used to open an inactive account's files; `X/06A` builds the `accounts/` prefix and validates `<dir_id>` (digits only, at most 10 bytes) | `found` |
| Global DB exception | `account_switcher.db` (+ `-wal`/`-shm`) is excluded from scoping and stays top-level; it survives per-account wipes (`deleteDefaultAccountDirectories` excludes it) | `found` |
| Process model | One account per process; `AccountSwitchingActivity` runs in its own `:account_switching` process; a switch rewrites `active_account` then kills the process | `found` |
| Inactive-account reads | `X/59h` (`AccountSwitchingFileManager`) opens another account's `msgstore.db`, `wa.db`, `chatsettings.db` read-only for notifications; `X/55R` walks `/proc/self` for deleted files under `accounts/<id>/` (diagnostic, role `inferred`) | `found` / `inferred` |

### 2.2 Start-up account resolution

| Step | Behaviour | Tier |
|---|---|---|
| 1 | Read `app_account_switching/active_account` (digits, dir must exist) | `found` |
| 2 | Missing or invalid: parse `app_account_switching/accounts`, pick a non-logged-out account | `found` |
| 3 | Registry unusable: scan `accounts/<digits>/` for `files/me` plus `shared_prefs/startup_prefs.xml` (or `.bak`) whose int `registration_state` marks a registered account | `found` |
| Switch ops | `AccountSwitchingContentProvider.call()` methods `add_account`, `abandon_add_account`, `switch_account`, `remove_account`, `kill_process`; `accounts.bak` is a transient backup around a switching op; a crash-recovery checkpoint file exists (name unresolved) | `found` |

### 2.3 `app_account_switching/`

| File | Format | Role | Writer / reader | Class | Tier |
|---|---|---|---|---|---|
| `accounts` (354 B) | JSON: `allAccounts` (array of JSON-encoded strings), `current_max_multi_account_unique_dir_id` (int, only grows). Element keys on disk: `dir_id`, `lid`, `jid`, `name`, `username`, `is_external_media_location_user_scoped`; code also knows `is_logged_out`, `logged_out_timestamp_ms`, `logout_reason` (`USER_INITIATED`, `FORCED_REGISTRATION`), `paymentsOnboardedLid` | Registry of all accounts on the install | `X/19a` (`AccountsRegistryFile/readJson/writeJson`, `AccountSwitchingDataRepo`) rewrites the whole file on add, logout, login, name/username change; `X/06A` iterates it at start | `identifier` | `found`; "empty dir_id = primary" `inferred` |
| `active_account` (0 B here) | Text, dir id | Which account the next process start opens; empty = primary | `X/06A` read at start, written on switch | none | `found` (paths), `inferred` (empty = primary) |

---

## 3. `shared_prefs/`

### 3.1 How the files are produced

| Item | Finding | Tier |
|---|---|---|
| Factory | `SharedPreferencesFactory` (`X/03h`, `A05(name)`) returns WhatsApp's own `LightSharedPreferences` (V1 `X/0HQ`, V2 `X/08K`, background writer, scheduler thread `light-prefs-save-scheduler`, `.bak` copy); only some names go through Android `Context.getSharedPreferences` | `found` |
| On-disk format | Standard Android `<map>` XML (string/int/long/float/boolean/set), so the files look like ordinary prefs. An opened-but-empty file is the 65-byte `<map />` | `found` (format), `inferred` (empty = 65 B) |
| Routing | Application `getSharedPreferences` override: isolated process or "ultralight not ready" pins the name to the system route (top-level `shared_prefs/` for every account); else factory, which writes under the active account's `shared_prefs/` | `found` |
| Device-global prefs | 9 names are bound to `files/shared_prefs/`; 2 exist in this pull: `account_switching_session_device_prefs.xml` (65 B), `ml_retention_device_prefs.xml` (409 B) | `found` (names), `inferred` (membership) |
| Name registry | `X/07n` (`SharedPreferenceGuardrailConstants`) holds six name sets, see 3.2 | `found` |
| Access counters | `X/07w` keeps per-file `getterCounter`/`editorCounter` (prefs-access instrumentation, `inferred`); exempt list includes `ab-props`, `ab-props-backup`, `ab-prechatd-props`, `keystore`, `dropped_wam_events` | `found` |
| Async preload | `X/M1p` (`SharedPrefsAsyncInit`) reads one key each from `tos_gating_prefs`, `username_prefs`, `status_prefs`, `stickers`, `wabai_consent_prefs` and others on a background thread | `found` |
| Name templates | `com.whatsapp_preferences` is `com.whatsapp` + `_preferences`; suffix files `_light`, `_waffle_client_cache`, `_daily_events` follow the same pattern | `found` |
| Inventory delta | 87 files are new versus an older 190-file survey, 14 older files are gone (per research archive) | `found` (per research archive), not re-counted |

### 3.2 Guardrail sets (`X/07n`, 49.6)

| Set | Behaviour | Example members present in the pull | Tier |
|---|---|---|---|
| `A02` | `allowAccessDuringAppInit` forced on | `ab-props`, `ab-prechatd-props`, `startup_prefs`, `com.whatsapp_preferences` | `found` |
| `A03` | `allowAccessDuringColdStart` forced on | `com.whatsapp_payment_preferences`, `critical_event_client_prefs`, `companion_mode_prefs`, `anr_shared_prefs`, `accounts_center_registration_prefs`, `scam_detection_prefs` | `found` |
| `A04` | Exempt from the "Too many writes in the file" soft assertion (limit 50 pending changes, `X/08K`/`X/0HQ`) | `network_resources_pref`, `usernames_prefs`, `com.whatsapp_preferences_light`, `status_engagement_daily_preferences_v1`, `com.whatsapp.psa.qp_surface` | `found` |
| `A05` | `MULTI_ACCOUNT_MANAGED_PREFS`: must be opened via `MultiAccountSharedPreferencesFactory` (`X/3jn`); the plain factory asserts "Pref not allowed to instantiate using SharedPreferencesFactory" | `meta_saves_prefs`, `hatch_group_agent`, `multi_account_metadata` | `found` |
| `A00`, `A01` | No reader located outside `X/07n`; purpose unknown | n/a | `unknown` |

### 3.3 Inventory by family (top-level `shared_prefs/`)

Every file below was opened through the factory unless noted. "empty" = 65-byte map at pull time (key set taken from code, role `inferred`).

#### Remote config, AB props, experiments, models

| File(s) | Owner (49.6) | Role | Class | Tier |
|---|---|---|---|---|
| `ab-props.xml` (422 KB, 8496 keys) | `X/07Q`, `X/0CD`, `X/M4h` | Live AB props store. The `ab_table_*` rows in `wa.db` `wa_props` are NOT AB props (4.4) | `config` | `found` |
| `ab-props-backup.xml` (405 KB, 8150 keys) | `X/M4h`, `X/4ud`, `X/0A2` | Last-known-good AB snapshot | `config` | `found` |
| `ab-prechatd-props.xml` (empty) | `X/0CI` | AB props fetched before the chat connection | `config` | `found` |
| `ab-private-abprop.xml`, `odml_experiment_integrity.xml` | `PrivateABExpFetcher` (`X/0DX`), `com.whatsapp.infra.privateexp` | Private (anonymous) experiments; salt/integrity bookkeeping for the on-device-ML scam experiment | `identifier` | `found`; salt role `inferred` |
| `groupAbProps.xml` (16 KB, 220 keys), `dynamicString.xml`, `default-cask-metadata.xml`, `early_access_shared_prefs.xml`, `embeds_prefs.xml`, `embeds_model_config_prefs.xml`, `extensions_prefs.xml` | various | Per-group AB props, dynamic-string metadata, Cask path-registry metadata, early-access flag, embed model config | `config` | `found` |
| `mc_fetch_tracker.xml` | `MobileConfigFetchCoordinatorImpl` | Last-fetched config-endpoint version and time per account (endpoints `erlang_ep`, `www_ep`, `igserver_ep`) | `config` | `found` |
| `network_resources_pref.xml` (3.3 KB) | Network-resource downloader | Download state of on-demand CDN assets (see 5.2) | `config` | `found` |
| `critical_event_client_prefs.xml` | `CriticalEventConfigManager` (`X/3jy`) | Client sampling table for critical-event logs; cleared on app upgrade (`build_version`) | `config` | `found` |
| `BaseXGBRankerModelManager.xml`, `ml_prefs.xml`, `integrity_ai_model_config.xml`, `integrity_ai_telemetry.xml` | ML model managers | Status ML ranker model cache; integrity on-device model-set manifest (digests, CDN locations) | `config` | `found` |
| `ohai_key_config.xml`, `bot_pki_crl_prefs.xml` | `WaOhaiClient`, bot PKI | OHTTP HPKE key-config cache; bot/AI certificate-revocation-list cache (public data) | `config` | `found` |
| `bloks.xml`, `bloks_device_gpu_memory.xml` | Meta Bloks | Server-driven-UI disk-cache index, GPU memory estimate | `config` | `found` |

#### Identity, registration, auth, linking

| File(s) | Owner (49.6) | Role | Class | Tier |
|---|---|---|---|---|
| `startup_prefs.xml` (3.5 KB, 56 keys) | `WaStartupSharedPreferences` (`X/08J`), schema key `startup_migrated_version` (init version 21) | Early-init state: last started app version, upgrade/force-check flags (`force_db_check`, `force_backup_check`), `registration_state`; also parsed by hand for other accounts (`X/X4V`) | mixed | `found` |
| `reg_prefs.xml` (25 keys), `register_phone_prefs.xml`, `registration.verifyphone.VerifyPhoneNumber.xml`, `registration.app.*` (2, empty) | `RegistrationSharedPreferences` (`X.0DA`), schema key `reg_migrated_version` | Phone-number registration flow state (code request, OTP, passkey upsell, token) | `identifier` | `found` |
| `keystore.xml` (2 KB) | `AuthKeyStore`/`ServerStaticKeyStore` (`X.17A`), rotation `X.M4u` | Noise client static key pair in two encrypted copies (Android-Keystore AES alias and password-derived), pinned server static keys (classical and PQ), rotation state | `secret` | `found` |
| `wacrypto.xml` | `X/4nm` | `signed_prekey_id_seed_migration_completed` flag (seed-based signed prekey ids) | `config` | `found` |
| `consent.xml`, `age_experience_prefs.xml`, `tos_gating_prefs.xml`, `security_prefs.xml` | `WaConsentStore`, `X/08J` migration target | Age/DOB consent, age-experience flags, ToS gating, privacy toggles (defense mode, eavesdrop detection) | `identifier`/`config` | `found` |
| `username_prefs.xml`, `usernames_prefs.xml`, `push_name_banner.xml`, `contacts.xml` | username features | Username state, push-name banner, own-name cache | `identifier` | `found` |
| `companion_mode_prefs.xml`, `mft_trusted_device_prefs.xml`, `wa_tethered_epoch1.xml`, `wa_tethered_shortcake_recovery.xml` (empty) | `WhatsappTrustedDeviceRegistrar`, tethered-companion code | Companion-mode state, trusted-device registration cache, tethered epoch / Shortcake recovery | `config` | `found` |
| `multi_account_metadata.xml` | `MultiAccountSharedPreferences` (`X/58J`, `X/44X`) | `badge_count`, `last_active_timestamp_ms`, `unread_messages_count`, `last_buzzed_timestamp_ms`; read across accounts for the switcher list | `identifier` | `found` |
| `canonical_ent_credentials.xml`, `canonical_ent_auth_v2_*` (2), `fb_credentials_prefs.xml` (27 KB), `foanative_sharedprefs.xml`, `account_linking_prefs.xml`, `accounts_center_registration_prefs.xml` | `X/17L`, `X/17I` (`FBCredentialsStore`), `X/Lis` | Meta/Facebook account-linking and canonical-entity credentials caches; Accounts Center link state; encryption scheme `inferred` from log strings | `secret`/`config` | owner `found` |
| `acs_ohai_single_use_token_pool.xml`, `acs_token_WA_<Name>.xml` (14 files, one per use case) | `AcsTokenRepository` (`X/X37`, `X/XST`) | Single-use and per-use-case ACS tokens for OHAI/private-processing requests | `secret` | `found` |
| `com.google.android.gms.appid.xml`, `com.google.firebase.messaging.xml`, `FirebaseHeartBeat<b64>+<b64>.xml` | Firebase/GMS SDKs | Instance-id/FCM token store, messaging init flag, SDK heartbeat | `secret` (appid), `telemetry` | `found` |
| `tee_prefs.xml`, `hatch_*` (see AI family) | TEE client | OHTTP/TEE client state | `config` | `found` |

#### Main app state, backup, migration

| File(s) | Owner (49.6) | Role | Class | Tier |
|---|---|---|---|---|
| `com.whatsapp_preferences_light.xml` (38.7 KB, 276 keys) | `WaSharedPreferences` | Main app state store; also holds `downloadable_*` manifest hashes and other secrets by role | mixed, contains `secret` | `found` |
| `com.whatsapp_preferences.xml` (14 keys) | system-impl default prefs | Default app prefs | mixed | `found` |
| `backup_prefs.xml` (3.1 KB), `backup_ui_prefs.xml` (empty), `vault_backups.xml` | `X/1Se`, `X/Ljb`, `X/M3P` | Google Drive and local backup state, UI flags, vault (media offload) state | `config` | `found` |
| `chat_transfer_prefs.xml`, `migration_export.xml`, `nc_prefs.xml`, `nc_cannot_restore_prefs.xml` (empty), `contacts_restore_state.xml`, `contact_sync_prefs.xml` | transfer/export/contact-backup code | Device-to-device transfer state; cross-platform export key-param cache; native-contacts backup/restore state; contact sync timers | `config` | `found` |
| `route_selector_prefs.xml` (1.2 KB) | `RouteSelector` (`X.0cZ`) | Cached `media_conn` result for media host selection | `config` | `found` |

#### Messaging, groups, status, stickers, UI

| File(s) | Role | Class | Tier |
|---|---|---|---|
| `block_reasons_prefs`, `report_reasons_prefs`, `broadcast_capping_pref_file`, `disappearing_mode_prefs`, `scheduled_message`, `events_prefs`, `events_unread_prefs`, `group_bulk_add`, `group_preferences`, `group_status_end_card_prefs`, `group_member_tag_companion_device_capabilities`, `regregistration_recovery` | Per-feature caches and counters (block-reason list, report reasons, broadcast capping PSA, disappearing mode, scheduled messages, Events, group bulk add, group-status end card, group member-tag recovery after re-registration) | `config`/`identifier` | `found` |
| `status_prefs` (17 keys), `status_ranking_prefs` (9 keys), `status_client_prefs`, `status_logged_qp_events`, `updates_tab_prefs`, `chat_theme_save_audience` (empty) | Status and Updates tab state, ranking-model stats and run timestamps, QP event dedupe | `config`/`telemetry` | `found` |
| `stickers.xml` (16 keys), `pref_sticker_shared_file`, `music_prefs`, `newsletter_prefs`, `imagine_session`, `ptt_prefs` (empty), `preloads_prefs` (empty) | Sticker picker counters and migration flags, music, channel, imagine session state | `telemetry`/`config` | `found` |
| `settings_preference`, `interop_ui`, `interop_badge_prefs`, `badging_pref_file`, `pixel_besties`, `bug_reporting_pref_file`, `conversation_feature_usage_prefs`, `nudge_impressions`, `p2p_pills_thread_entry_point`, `unseen_marketing_message_count`, `not_interacted_marketing_message_count`, `marketing_opt_out` | UI state: settings, EU interop UI cache and badge, launcher badge, Pixel-only integration surface, tooltips, nudges, marketing counters | `none`/`config` | `found` |
| `user_notice_prefs`, `user_notice_cms_prefs` (empty), `privacy_disclosure_store.xml` (354 KB, 143 keys), `privacy_disclosure_icon_attempts` (empty), `privacy_highlight` (empty) | User-notice / privacy-disclosure state; the store holds per-disclosure records and `repeat_last_index_<id>` / `repeat_last_ts_<id>` counters (files in 5.2) | `config` | `found` |

#### Calls, media, network

| File(s) | Role | Class | Tier |
|---|---|---|---|
| `voip_prefs.xml` (4.5 KB, 35 keys), `ongoing_call_prefs`, `voip_time_series_pref` (empty), `unacked_call_stanzas` (empty), `voicemail_pref` (empty), `outgoing_offer_tracker` (empty) | Camera/audio/codec capability cache (`voip_camera_info_<id>_api_2`, codec flags), previous-call bookkeeping, call-screening hints, call rating | `config`/`telemetry` | `found` |
| `media_bandwidth_shared_preferences_new` / `_v2` / `_v4` (9.7 KB), `media_daily_usage_preferences_v1` (4.8 KB), `media_experience_id_daily_event_preferences`, `media_engagement_daily_preferences_v1` (empty), `media_user_engagement_daily_preferences` (empty), `offline_resume_metrics` (empty), `delay_handler_shared_preferences_v1` (empty) | Bandwidth estimator state (`BandwidthManagerV4`, `X.1II`, store `X.1LN`; three generations coexist), media usage daily accumulators, delayed-download handler state | `telemetry`/`config` | `found` |
| `ntp-scheduler.xml` | NTP clock-sync job state | `config` | `found` |

#### Business, commerce, payments, ads

| File(s) | Role | Class | Tier |
|---|---|---|---|
| `biz_opt_out`, `biz_integrity_logger`, `biz_integrity_logger_settings`, `biz_integrity_signals_rate_limit_store`, `bizIntegrityTelemetry` (thread-id secret), `com.whatsapp.biz.analytics_biz_intent_store`, `com.whatsapp_business_directory`, `pref_business_mm_disclosure` | Business interaction counters, integrity-signals fetch rate limit, directory search state (location text, `PII`), opt-out sync time | `telemetry`/`secret` (one) | `found` |
| `WAMO_PREFERENCES.xml` (9 keys), `wamo_afs_pref`, `wamo_media_expiration_preferences`, `wabai_consent_prefs` (all three empty) | Wamo ads/monetization prefs (`X/J2d`) | `config` | `found` |
| `ctwa_deeplink_rendering_content`, `ctwa_user_journey_metadata`, `entry_point_conversions_for_sending` (all empty) | Click-to-WhatsApp stores keyed by business JID (base `X/5qg`, `JidKeyedDoubleWriteSharedPreferencesStore`; value = converter JSON) | `identifier` | `found` |
| `com.whatsapp_payment_preferences`, `payment_daily_usage_preferences`, `payment_handle_prefs`, `vpa_daily_prefs`, `vpa_payment_handle_prefs`, `vpa_txn_prefs`, `hybrid_payment_methods_used`, `qr_code_daily_prefs`, `qr_code_txn_prefs` | Payments-related prefs (all empty here: payments not active on the device) | `config` | `found` |
| `com.whatsapp.psa.qp_surface.xml` (19 keys) | Quick Promotions surface impression state (payloads in `qp_payload.db`) | `telemetry` | `found` |

#### Meta AI, Hatch, Muse, private processing

| File(s) | Role | Class | Tier |
|---|---|---|---|
| `bonsai_prefs`, `meta_ai_prefs`, `meta_ai_read_only_decision`, `private_ai_prefs`, `ai_subscription_prefs` (`AiSubscriptionUsageRepository`), `nova_promo_eligibility`, `subscription_pref_file`, `subscription_ui_prefs` | Meta AI ToS and bot-command fetch time, AI read-only decision, private-AI state, Meta AI subscription cache | `config` | `found` |
| `hatch_abra_token_prefs`, `hatch_approval_notification_prefs`, `hatch_device_node`, `hatch_muse_network_status`, `hatch_option_selections_prefs`, `hatch_pairing_prefs`, `hatch_peer_pairing_prefs`, `hatch_peer_pairing_card_states`, `hatch_seen_artifacts_prefs`, `hatch_linked_status_prefs`, `hatch_primary_feature_reads`, `hatch_primary_feature_values`, `jarvis_workspace_link_prefs`, `muse_channel_status`, `muse_chat_list_fab`, `muse_default_assistant_primary_feature` | Hatch (Meta AI agent platform, `com.whatsapp.hatch.*`) device-node, pairing, approval and artifact trackers; most are empty and created lazily, cleared on unlink or account change. `hatch_abra_token_prefs` holds an encrypted token bound to `owner_lid` (`ciphertext`, `iv`) | `secret` (abra token), `none` | `found` (owners), key sets from code |

#### Telemetry and integrity counters

| File(s) | Role | Class | Tier |
|---|---|---|---|
| `chatCounts.xml`, `consumer_disclosure_events.xml`, `bizIntegrityTelemetry.xml` | WAM per-chat counters; each carries a thread-id secret (pseudonymous HMAC key) | `telemetry` + `secret` | `found` |
| `chat_display_name_logging`, `chat_message_engagement_pref`, `conversationSketch`, `core_health_event_pref_file`, `app_health`, `time_spent_prefs`, `time_spent_logging_prefs`, `thread_switch_counter`, `single_emoji_message_daily_logging_pref`, `soccer_ball_reaction_animation_prefs`, `status_engagement_daily_preferences_v1`, `transcription_daily_logger`, `daily_metrics_prefs`, `epl_alpha_daily_prefs`, `field-stats-events-sampling`, `http_logging_reliability` | Daily and per-session counters feeding WAM events (several empty) | `telemetry` | `found` |
| `thread_interaction_<Type>ThreadInteractionData.xml` (7: Ai, Biz, CoreConsumer, Integrity, Notification, PrivateIntegrity, Voip), `thread_interaction_at_creation_store`, `thread_interaction_conf`, `thread_interaction_p2p_read_rate` (22 KB) | Per-chat engagement telemetry, one object per chat; field lists map to `wam_thread_interaction_data_*` events | `telemetry` | `found` |
| `receiver_logging_daily_harm` (17 KB), `receiver_logging_harm_config`, `receiver_logging_unprocessed_notifications` (empty), `scam_detection_prefs`, `integrity_ai_*` | Receiver-side harm signals pipeline, on-device scam detection | `telemetry` | `found` |
| `wam_prefs`, `wafalco`, `anr_shared_prefs`, `lacrima`, `notif_flow_orphan_tracker` (empty) | WAM/Falco init counters, ANR/crash upload state, Lacrima crash-session library (`com.facebook.errorreporting.lacrima`) | `telemetry` | `found`; `wafalco` `no_init` meaning `inferred` |

#### Third-party SDK prefs (not WhatsApp code)

| File | Owner | Tier |
|---|---|---|
| `AwOriginVisitLoggerPrefs.xml`, `WebViewChromiumPrefs.xml` | Chromium / Android System WebView provider | `inferred` |
| `GeoMonitoringSharedPref.xml`, `com.google.geo_sdk.PREFERENCES_FILE.xml`, `com.google.maps.api.android.lib6.drd.PREFERENCES_FILE.xml` | Google Maps/geo SDK running from GMS (not in APK code) | `inferred` |
| `com.google.mlkit.internal.xml` | ML Kit SDK instance id | `found` |
| `FirebaseHeartBeat*`, `com.google.android.gms.appid`, `com.google.firebase.messaging` | Firebase / GMS | `found` |

### 3.4 Secret-class pref files (role only)

| File | Secret role |
|---|---|
| `keystore.xml` | Noise client static key pair copies, pinned server static keys |
| `acs_token_WA_*`, `acs_ohai_single_use_token_pool` | ACS / single-use tokens |
| `canonical_ent_credentials`, `fb_credentials_prefs` | Meta account credentials caches |
| `com.google.android.gms.appid` | FCM / instance-id store |
| `chatCounts`, `consumer_disclosure_events`, `bizIntegrityTelemetry` | Thread-id HMAC secrets |
| `hatch_abra_token_prefs` | Encrypted Abra token |
| `com.whatsapp_preferences_light` | Contains secrets among 276 keys |

### 3.5 Quirks

| Quirk | Detail | Tier |
|---|---|---|
| A/B props are not in `wa.db` | They live in `ab-props.xml` (store `X/07Q`); `ab_table_*` rows in `wa_props` are the address-book rebuild checkpoint (`AbTableInitStore`); `ab_table_init_prefs.xml` no longer exists | `found` |
| Three bandwidth generations | `media_bandwidth_shared_preferences_new`, `_v2`, `_v4` coexist; only `_v4` is current (`BandwidthManagerV4`) | `found` (v4), `inferred` (others stale) |
| Empty maps are keys-the-code-can-write | Many 65-byte files are lazily created stores; absence of keys is not absence of the feature | `inferred` |
| Unresolved prefs | `force_wadb_check` is read from an unknown prefs file; the effect of the `A00`/`A02`/`A03` config flags inside the light-prefs constructor was not traced | `unknown` |

### 3.6 Per-account twin (`accounts/1013/shared_prefs/`, 158 files)

| Fact | Detail | Tier |
|---|---|---|
| Overlap | 155 names exist in both scopes, 106 only at top level, 3 only under `accounts/1013` | `found` |
| Reading | Active account at capture was the primary, so the top level is "primary scope + global + system-route"; most root-only names are best explained as "account 1013 never exercised the feature" | `inferred` |
| Twin coverage | Of the 14 `acs_token_*` files only `acs_token_WA_StatusMusic.xml` has an account twin; per-file twin sizes are in the research archive | `found` |
| `no_backup` | `accounts/1013/no_backup/` holds only `com.google.android.gms.appid-no-backup` (0 B) | `found` |
| Cross-account readers | `multi_account_metadata.xml` and `startup_prefs.xml` (`registration_state`, `push_name`, `self_user_name` key names) of an inactive account are read without switching to it | `found` |

---

## 4. `databases/`

### 4.1 Inventory

All opened through app helpers with WAL on (`X/0h0`, `X/0h1` "SchemaApiSQLiteOpenHelper" calls `setWriteAheadLoggingEnabled(true)`) unless noted. "acct" = a copy exists in `accounts/<id>/databases/`.

| Database | Scope | `user_version` | Role | Helper (49.6) | Class | Tier |
|---|---|---:|---|---|---|---|
| `msgstore.db` | acct | 1 | Messages, chats, groups, calls, payments, channels (4.2) | `X/0GH` | `content` | `found` |
| `wa.db` | acct | 95 | Contacts, block lists, business/bot profiles, props (4.3) | `X.0le` | `identifier` | `found` |
| `axolotl.db` | acct | 40 | Signal/PQ state: identities, prekeys, kyber prekeys, sessions, sender keys, incoming stanza queues | `X/FX8`, `X/0h2` | `secret` | `found` |
| `sync.db` | acct | 54 | App-state sync collections and mutations, pending mutations, history-sync state, peer messages, media re-upload errors | `X/26g` | `secret`-adjacent | `found` |
| `status.db` | acct | 2 | Status (stories) store separate from msgstore | `X/1rX` | `content` | `found` |
| `stickers.db` | acct | 53 | Installed/downloadable/third-party packs, recents, avatar-sticker search, sticker sounds | `X/6IL` | `identifier` | `found` |
| `media.db` | acct | 29 | Media job stats, Express Path download state, draft voice-note flags, shared-media id map, search history | `X/0na` | `identifier` | `found` |
| `events.db` | acct | 20 | Events (calendar-style, RSVP) cache; dropped and recreated on up/downgrade | `X/6IK` | `identifier` | `found` |
| `location.db` | acct | 2 | Live-location sharing state (`location_sharer`, `location_cache`, `location_key_distribution`) | `X/6IJ` | `identifier` | `found` |
| `payments.db` | acct | 5 | Payments cache (`methods`, `contacts`, `tmp_transactions`, `receipts`) | `X/6IM` | `identifier` | `found` |
| `qp_payload.db` | acct | 1 | Quick Promotions payloads (`quick_promotion_payload`) | `X/6IC` | `config` | `found` |
| `chatsettings.db` | acct | 1 | Per-chat appearance/notification settings (`settings` and 3 more tables) | `X/0ha`, store `X/0hK` | `identifier` | `found` |
| `commerce.db` | acct | 1 | Buyer-side business cart and applied promotions (5 tables) | `X/6IA`, `X/LZM` | `identifier` | `found` |
| `companion_devices.db` | acct | code const 27 | Linked-device list, capabilities, history-sync limits (4 tables) | `X/1RR`, `X/6IN` | `identifier` | `found` |
| `daily_metrics.db` | acct | 9 | Once-a-day analytics accumulators (13 tables; 14 in the account copy, extra `updates_tab_daily`) | `X/6IE` | `telemetry` | `found` |
| `_jobqueue-WhatsAppJobManager` | acct | 1 | Persistent job queue (`queue(_id, item, encrypted)`), rollback journal, not WAL | `X/Evu`, `X/Exv` | `content` | `found` |
| `backup.db` | global | 0 (header; version in `backup_props`) | Cloud backup inventory and media-offload (vault) bookkeeping (`backups`, `local_files`, `remote_files`, `offloaded_media`) | `X/26h` | `config` | `found` |
| `account_switcher.db` | global | 4 | Inactive-account notification mailbox (`notifications`, `props`) | multi-account notification classes | `identifier` | `found` |
| `emojidictionary.db` | global | 1 | Emoji keyword search index (`emoji_search_tag`) | `X/6I4`, `X/7RA` | `none` | `found` |
| `com.google.android.datatransport.events` | global | 5 | Google Transport SDK offline event buffer (ML Kit, FCM logging, `GDT_CLIENT_METRICS`), rollback journal | Google SDK (`X/02Y`, `X/031`) | `telemetry` | `found` |
| `no_backup/androidx.work.workdb` | per acct (path quirk) | 23 | WorkManager job DB (`WorkSpec`, `WorkTag`, `WorkName`, `Dependency`...) | AndroidX Room | `config` | `found` |

### 4.2 `msgstore.db` container

| Fact | Detail | Tier |
|---|---|---|
| Format | Plain unencrypted SQLite 3, UTF-8, `page_size` 4096, `auto_vacuum` 1 (who sets it: `unknown`), `application_id` 0; the code treats an encrypted-looking file as an error | `found` |
| Journal | WAL (`-wal`, `-shm`); WAL mode comes from the platform default of `SQLiteOpenHelper` (no explicit call), `inferred`; legacy `-journal` only handled for cleanup | `found` / `inferred` |
| Open pragmas | `synchronous=NORMAL`, `cache_size=<n>`, `secure_delete=1` | `found` |
| Schema versioning | `user_version` 1, never used for migration; `onUpgrade` logs and calls `onCreate` | `found` |
| Migration | Declarative and idempotent: 445 schema-module classes (`X/0LV`: tables, indexes, triggers) reconcile on every open; missing columns via `ALTER TABLE ADD`, NOT NULL without default refused; props key holds a schema hash | `found` |
| Size of schema | 333 `sqlite_master` tables (332 user + `sqlite_sequence`), 279 indexes, 445 triggers, 4 views (`available_message_view`, `chat_view`, `deleted_messages_view`, `deleted_messages_ids_view`) | `found` |
| No foreign keys | Cleanup by `BEFORE DELETE` triggers named `<parent>_bd_for_<child>_trigger` (147 on `message`, 29 on `chat`) | `found` |
| Backup journal | 36 tables carry `<table>_insert\|update\|delete_for_backup_changes_trigger` appending (`operation`, `table_name`, `table_row_id`) to `backup_changes`; incremental backup exports changed rows | `found` |
| Integrity/repair | `X/0Fl` (`msgstore-manager/checkhealth`, quarantine, `deleted-corrupt-db`), `X/0FE` (`MessageStoreLifecycleManager`) | `found` |
| Sensitivity | Plaintext message text, contact graph, media keys, `feature_key_store`, plaintext FTS copy: whole file is `secret` | `found` |

Table families (the research archive documents 166 + 167 = 333 tables in two halves; family counts below come from the second half; names only, per-table detail is in the research archive):

| Family | Examples |
|---|---|
| Address book and identity | `jid`, `jid_map` (PN to LID), `jid_user_metadata`, `lid_display_name`, `lid_chat_state`, `lid_pn_learn_state` |
| Chats, drafts, labels | `chat`, per-chat state tables, drafts, labels/lists |
| Business | agents, away messages, keywords, interop tables |
| Message core and side tables | `message` and per-message satellites, disappearing-mode and privacy messages, typed payloads (location, events, commerce, invites, calls) |
| Media | `message_media`, thumbnails, media metadata (5 tables) |
| Add-ons | reactions, votes, pins, receipts (8 receipt/device tables) |
| Groups and sender-key state | group tables, sender-key bookkeeping |
| Calls and Meta AI/bots | call logs, bot/AI tables (TEE/Private AI and threads: 7) |
| Payments and splits | 14 tables (payment messages, `pay_transaction`, splits) |
| Polls | 10 tables |
| Quoted (reply) messages | 18 tables |
| System messages | 34 tables (`message_system*`) |
| Payload extensions | 31 tables (text, templates, interactive, contacts, stickers) |
| Newsletters (channels) | 12 tables |
| Status | 9 tables |
| Full-text search | FTS4 tables and shadow tables |
| Backup journal and infrastructure | `backup_changes`, 2 infrastructure tables |

About 40 entries under the msgstore documents' unresolved lists have no store class found by literal name (role from columns only, `inferred`), e.g. `chat_future_proof_signal`, `broadcast_chat_details`, `agent_chat_assignment`, `agent_devices`, `away_messages`, `keywords`, `message_invoice`, `invoice_transactions`, `call_unknown_caller`, `ai_agentic_metadata`.

### 4.3 `wa.db` container

| Fact | Detail | Tier |
|---|---|---|
| Shape | `user_version` 95, `page_size` 4096, WAL; 108 tables (94 regular + 12 FTS4 internals + `android_metadata` + `sqlite_sequence`), 115 indexes, 26 triggers; 27 tables use AUTOINCREMENT | `found` |
| Opener | `X.0le` (`WaDatabaseHelper`, "contacts database"), version literal 95; `onDowngrade` calls `onCreate` | `found` |
| Schema | Declarative: per-table registrar classes (546 across all app DBs) feed a schema model reconciled by `X.0e9`. Fingerprint row `wa_props.wa_db_schema_version` = `ConsumerBeta-<32 hex>` (APK constant); mismatch triggers a full reconcile in one transaction | `found` |
| Forced check | Boolean `force_wadb_check` (prefs file unknown) forces reconcile | `found` (key), `unknown` (file) |
| Legacy upgrade | `onUpgrade` switch (3..94) mostly drops derived tables: wa.db is treated as rebuildable | `found` |
| Corruption | `onCorruption` deletes via the DB-removal coordinator and recreates; contacts rebuilt by contact sync | `found` |
| Triggers | Soft foreign keys by JID string (no declared FKs): BEFORE DELETE on `wa_contacts` cascades to business-profile, group-admin, trust-signal and FTS rows; BEFORE UPDATE on `jid` change re-keys `wa_biz_profiles`, `wa_coex_properties`, `wa_org_contacts` (PN to LID path) | `found` |
| Backup | `WaDatabaseBackupProducer` (`X.KQL`) copies only `group_membership_approval_requests`, `group_membership_form_submissions`, `wa_trusted_contacts`, `wa_trusted_contacts_send` into a separate `wa-backup.db` (staging location `unknown`; not present in the pull) | `found` / `unknown` |
| `wa_props` | Generic key/value store: schema fingerprint, address-book checkpoint (`ab_table_*`), LID migration flags, one-time cleanup flags, `canonical::` and `tee::` keys (TEE ACS-token cache, relay preference, signed OHTTP config JSON), `read_self_watermark_last_sent_sts::<chat jid>`, storage-usage and backup-size caches, `media_daily::` keys, integrity-inbox snapshot counters | `found` |

Table groups (names only):

| Group | Tables |
|---|---|
| Contact core | `wa_contacts`, `wa_address_book`, `system_contacts_version_table`, `wa_contacts_pending_operations`, `wa_contacts_created_within_wa`, `wa_contact_details`, `wa_contact_server_signals`, `wa_contact_refresh_pending`, `wa_contact_refresh_patch_log`, `wa_contacts_fts`, `wa_vnames`, `wa_vnames_localized` |
| Privacy and block lists | `wa_block_list`, `wa_block_list_interop`, `wa_about_block_list`, `wa_cover_photo_block_list`, `wa_last_seen_block_list`, `wa_pix_block_list`, `wa_profile_links_deny_list`, `wa_profile_photo_block_list`, `wa_group_add_allow_list`, `wa_status_view_allow_list`, `wa_stickers_allow_list`, `wa_pn_sharing_list` |
| Groups and communities | `wa_group_admin_settings`, `wa_group_descriptions`, `group_membership_count`, `group_relationship`, `subgroup_info`, `community_settings`, `member_suggested_groups_v2`, `group_membership_*` (approval, form), `group_non_wa_invites`, `group_suspension_appeal`, `recently_accepted_deeplink_invites` |
| Trust and entry points | `wa_trusted_contacts`, `wa_trusted_contacts_send`, `wa_last_entry_point`, `wa_logging_entry_point`, `start_chat_trust_signals`, `wa_coex_properties`, `dismissed_chat`, `mm_notification_impression`, `dismissed_contacts` |
| Connection requests (cross-app) | `inbound_connection_requests`, `outbound_connection_requests`, `dismissed_connection_requests`, `foa_crosspost` |
| Business and bots | `wa_biz_profiles` (+ child tables), `wa_biz_brand_id_list`, `wa_biz_integrity_signals`, `wa_biz_integrity_chat_settings`, `wa_bot_profiles`, `wa_bot_commands`, `meta_ai_memory`, `wa_orgs`, `wa_work_public_contact_info`, `wa_subscriptions`, `wa_cover_photos`, `profile_links` |
| Status, ranking, ML | `status_ranking`, `status_ranking_global`, `status_prefetch_info`, `wa_chat_ranking_scores`, `wa_ml_models`, `integrity_inbox_snapshot` |
| Storage monitoring | `wa_storage_monitoring_jobs`, `wa_storage_monitoring_data`, `wa_contact_storage_usage` |
| Config and misc | `wa_props`, `wa_newsletter_props`, `quick_promotion_payload`, `dogfooder_diagnostics_events` |

### 4.4 Shared mechanics of the smaller databases

| Mechanism | Detail | Tier |
|---|---|---|
| Schema-API helper | `X/0h1` ("SchemaApiSQLiteOpenHelper") declares tables, indexes, triggers; per-DB `props` key/value table holds a schema hash; used by `account_switcher`, `axolotl`, `commerce`, `daily_metrics`, `companion_devices`, `chatsettings` | `found` |
| Content in WAL | Several DBs show a 4096 B main file and all pages in `-wal` (e.g. `events.db`, `sync.db`, `payments.db`, `companion_devices.db`); the raw `.db` alone looks empty until WAL is applied | `found` |
| WAL size rule | Many WALs stop at exactly 524,288 B (Android `journal_size_limit` 512 KiB); 0-byte WAL = fully checkpointed (`commerce`, `stickers`); `-shm` is always 32,768 B | `inferred` (platform behaviour) |
| Non-WAL DBs | `_jobqueue-WhatsAppJobManager` and the datatransport DB use rollback journals (0-byte `-journal` leftover) | `found` |
| Rebuildable DBs | `events.db` drops all tables on version change; `wa.db` upgrades mostly drop and recreate; `stickers.db` drops and restores from backup on corruption (`sticker_picker_restore_from_backup`) | `found` |
| Foreign keys | Emulated by triggers (`status.db`: 22 `status_bd_for_<child>_trigger` of 51); `media.db` helper turns foreign keys ON | `found` |
| `axolotl.db` tables | `identities`, `prekeys`, `signed_prekeys`, `kyber_prekeys`, `prekey_uploads`, `sessions`, `sender_keys`, `fast_ratchet_sender_keys`, `message_base_key`, `pq_session_upgrade_device_state`, `chat_stanza_queue`, `unordered_stanza_queue`, `preacks`, `stanza_sts`, plus generic tables; 18 tables total; no file-level encryption found | `found` |
| `account_switcher.db` | Only global DB besides backup/emoji/datatransport; tables `notifications`, `props` | `found` |
| WorkManager DB path quirk | Account 1013's copy sits under `accounts/1013/databases/data/user/0/com.whatsapp/accounts/1013/no_backup/androidx.work.workdb`: an absolute path was re-rooted by the account-aware path resolver | `found` (path), `inferred` (cause) |

### 4.5 Non-database files in `databases/`

| File | Role | Tier |
|---|---|---|
| `<db>-wal`, `<db>-shm` for 18 DBs | WAL and wal-index companions | `found` |
| `_jobqueue-WhatsAppJobManager-journal`, `com.google.android.datatransport.events-journal` | 0-byte rollback-journal leftovers | `found` |
| `companion_device.db` (0 B, singular), `signal.db` (0 B) | No literal of either name anywhere in the 49.6 smali, resources or assets; created in the same second with no journal/WAL; the real stores are `companion_devices.db` and `axolotl.db`. Best reading: created by tooling or a probe, not by WhatsApp | owner `unknown`; absence of literal `found` |

---

## 5. `files/`

Two roots: `files/` (app level) and `accounts/<dir_id>/files/` (account level). The same code writes to either depending on the Context. Per-account copies of asset dirs can be stale subsets (mtime = account creation) while later fetches go to the app level (`inferred`).

### 5.1 Identity, backup and registration state (secret class)

| Entry | Root / account | Format | Role | Writer / reader (49.6) | Tier |
|---|---|---|---|---|---|
| `me` | both, 158 B | Java-serialized `com.whatsapp.Me` (`cc`, `jabber_id`, `lid`, `number`) | The account's own identity record; deleted by `removeMe` on logout/unregister (also deletes the `self_lid` pref) | `X/08E` MeManager (`memanager/setMe`), `X/0Bv` MePersistenceStore | `found` |
| `key` | both, 158 B | Java-serialized `byte[]` | Legacy local-backup (crypt14) key file; selected by `X/KPm` when E2EE backup is off; writer not located | `X/KPm`, `X/LgA` | reader `found`, writer `unknown` |
| `rc2` | both, 69 B | Java-serialized `byte[]`, AES/OFB with PBKDF2-derived key plus HMAC-SHA1 | Encrypted registration/recovery blob (`hasinrc` in the registration request); deleted on registration completion | `X/00P`, `X/Lso`, `X/MXO`, reader `X/LlC` | `found`; meaning of `rc` `inferred` |
| `password_data.key` | root, 177 B | `ObjectOutputStream`: version int, hash[64], salt[64], iteration int | Local verifier of the E2EE-backup password (`PasswordData`) | `X/1Sc` (`encb/EncBackupLocalStorage`) | `found` |
| `encrypted_backup.key` | root, 88 B | Java-serialized `byte[]` holding a Keystore-wrapped blob | Encrypted-backup root key; plaintext fallback only below API 23; atomic write with fsync and read-back; sibling `vault_backup.key` absent | `X/1Sc`, read by `X/KPm`/`X/LgA` | `found`; blob composition `inferred` |
| `backup_token`, `foa_backup_token` | both, 382 B | Java-serialized cache (v1, kept for rollback); also protobuf in Google BlockStore, prefs and `*_v2` files | Tokens for SMS-less auto-login after reinstall; FoA token delivered by a sibling Meta app broadcast (`com.facebook.GET_FOA_BACKUP_TOKEN`) | `X/Ll4` BackupTokenUtils, `X/KQN` backup agent | `found` |
| `login_failed` | root, 5 B | `DataOutputStream`: boolean + int | Persisted login-failed flag and reason code; overwritten on each state change (all-zero = not failed); class `none` | `X/0FT` LoginManager (`loginmanager/failed/save login_failed`) | `found` |
| `invalid_numbers` | both, 73 B | Java-serialized `HashSet` | Phone numbers contact sync found unusable, so they are not resubmitted; grows with syncs, no purge traced; class `identifier` | `X/25S`, user `X/21g` ContactSyncRequestExecutor | `found` (class), semantics `inferred` |

### 5.2 Downloadable and server-served assets (class `none`)

| Directory | Contents | Writer | Lifecycle | Tier |
|---|---|---|---|---|
| `downloadable/` (473 files) | `manifest.json` (`categories.doodle_emoji` bundles + `id_hash`, `categories.filter`), `doodle_emoji_<idx>_<hash>/` (100 PNGs each, `e<NNNN>.png`), `filter_<idhash>/` (5 LUT-style PNGs), `wallpaper-v3-1/`, `wallpaper-v4/` (JPEG thumbnails only), optional `bloks_pay/` | `X/X77` ManifestManager (state machine `UP_TO_DATE/READ_NEEDED/NO_MANIFEST/MANIFEST_STALE/LOADING_FAILED/LOADING`), `X/X5M` CategoryManager, wallpaper `X/OIF`/`X/OHm`; URL `https://<host>/wa/static/downloadable` with `category`, `locale`, `existing_id`, `version`, answered with an `idhash` header; ZIP stream with zip-slip checks; local hashes kept in `com.whatsapp_preferences_light` | In `files/` so included in backup and survives "clear cache"; no code path found deleting superseded `doodle_emoji_*`/`filter_*` dirs (cleanup `unknown`) | `found` |
| `privacy_disclosure/<id>/` (252 files, 52 dirs) | Images (WebP bytes with `.png` name) and one Lottie JSON per disclosure id | `X/57H` `DisclosureIconsFetcher`, `X/5Xd` renderer; state in `privacy_disclosure_store.xml` | Full wipe by `X/13m.A06()` on login change / account removal; no per-file eviction | `found` |
| `NetworkResource/` (45 files, `Dynamic/` sub-store) | Chat-transfer art, AI sticker samples, Lottie emoji JSON (`v<k>_<name>_<codepoints>_...`), ttf/webp, call-screening `.m4a` in `Dynamic/` | `X/Nyc` (`NetworkResourceDownloadTask`), `X/NKG` (dynamic); 104 resource ids enum `X/YJR` | Daily cron deletes resources in a set that is empty in 49.6 (effectively no eviction); refetch throttled to once a day per id | `found` |
| `Avatars/` (144 files) | `<jid>.j` thumbnails (JPEG, `.j` is the app's own extension), `me.j`; keyed by `@s.whatsapp.net`, `@newsletter`, `@g.us`, `@lid`, `@bot` | `X/0jY` ContactPhotoHelper (`.tmp`, fsync, rename; LRU bitmap cache) | Overwritten on photo change, deleted on photo deletion; file names carry phone numbers/LIDs: class `identifier` high | `found` |

### 5.3 Libraries, models, media

| Entry | Contents | Writer / reader | Lifecycle / notes | Class | Tier |
|---|---|---|---|---|---|
| `decompressed/` (root only, 89 files, 69.7 MB) | `libs.spo/` with 84 `lib*.so` (aarch64, NDK r25c), `.superpack_version` token `<versionName>:<abi>:<apk mtime s>`; `strings_en.spo`, `strings_de.spo` packs | `X/0Cx` (`whatsappassetdecompressor`, libsuperpack `AssetDecompressor`); readers `WhatsAppLibLoader`, `AbstractAppShellDelegate` | Re-decompressed when the token mismatches; other locales refilled lazily (a stale German pack from 37.6 was found); byte-identical to the ground-truth `Libs/` used for the native-libs report | `none` | `found` |
| `ML_MODEL/<model>/<model>_<version>` (51 files root, 49 account) | ExecuTorch `ET12` models (`wa_bwe_pl_classifier_mobile`, `wa_bwe_undershoot_mobile`, `wa_bwe_hd_target_mobile`, `wa_bwe_quickhd_mobile`, `wa_media_vmos_mobile`, `wa_media_ns_mobile`, `wa_transport_mobile`), a `DNNw` blob (`wa_media_mlow_companion_mobile`), XGBoost rankers (`whatsapp_forward_picker_ranker`, `whatsapp_status_ranker`, `whatsapp_status_audience_allow_list_ranker`, `whatsapp_status_prefetch`) | `X/GcW` MLModelManager, `X/Gdt` cache, `X/GgU` LargeMlModelDownloadManager (BWE, Wi-Fi only); runtime `libexecutorch.so` via `WhatsAppDynamicExecuTorchLoader` | Refreshed when the AB-prop version changes; old versions stay until `removeModels` or the v2 cron | `low` | `found`; call-feature mapping partly `inferred` |
| `ExoPlayerCacheDir/videocache/` (24 files) | ExoPlayer `SimpleCache` span files `<id>.null.<stream><a\|v>.-1.<token>.mp4.<pos>.<ts>.v2.exo` | `X/TtA` video CacheManager; registered in Cask registry `X/Wq2` | Time-to-live eviction in code (`runTimeToLiveCacheEviction`); feature behind the videos not traced | `medium` | `found` / `inferred` |
| `Stickers/` | `<base64 plain hash>.webp`, `<hash>.was` (zip with Lottie JSON, `application/was`), built-in pack tray icon | `X/0H4` paths, sticker stores; hash = `plain_file_hash` in `stickers.db` | tray icons copied to an excluded-from-backup location | `medium` | `found` |
| `ViewOnce/` | `IMG-<8 base36>.jpg` plus `.nomedia` | `X/8cy` media-dir table, `X/OII` | App-private (unlike `WhatsApp Images`); class `high` | `high` | `found` |
| `Wallpapers/` | `received_theme_<theme id>_<message row id>` JPEG without extension | `X/OmJ` (`SharedChatThemeSettingManager`), `X/MpY` | Copied when a shared chat theme arrives; legacy `files/wallpaper.jpg` absent | `medium` | `found` |
| Others | `StickerAudio/` (`.opus`), `SavedStickerAudio/`, `Gifs/`, `Drafts/`, `Payment Backgrounds/`, `Channels Admin Profile Photos/`, `billpayments/`, `doodle_state/`, `biz_directory/directory_recent_search_history`, `meta_ai_*_list.json.<lang>`, `music_catalog_disk_cache.json`, `me.jpg`, `me_cover_photo.jpg`, `.nomedia` markers in `GroupHistory/`, `WhatsApp Images/`, `WhatsApp Video/` | various | Content and media caches; many empty working dirs | mixed | `found` (layout) |

### 5.4 Logs and telemetry directories

| Entry | Contents | Writer | Notes | Class | Tier |
|---|---|---|---|---|---|
| `Logs/` (root, 3 files, 30 MB) | `whatsapp.log` (text, line format `<ts> LL_<V\|D\|I\|W\|E\|A> <tag> [<tid>:<thread>] <msg>`), `whatsapp-<date>.<N>.log.gz` daily archives | `com.whatsapp.infra.logging.Log` (`X/005`); `.tmp` rotation scratch | Daily rotation + gzip; log tail can carry identifiers, treat as sensitive | `high` | `found` |
| `falco/` | `FFLogger.sql` (SQLite, WAL, `user_version` 18; tables `batch`, `event`, `buffer_event`, `event_config`, `collection_constraint`, `checksum`, `claim`, `upload`), `fflogger_health_counters.bin` (legacy 2 MiB), `hc_v2/<hex of package name>/fflogger_health_counters.bin` | native `libffsingletonmerged.so`; Java `WAFalcoLoggerImpl` creates the dir | `claim` rows are secret-adjacent; `event_config` carries thousands of per-event sampling rows (2869 `wam_` names at root); row deletion after upload `inferred` | `medium` | `found` |
| `wam/` (11 files) | `wam-metadata` (`MTD` magic), `WAMMetadataPrivateCredential-0`, `WAMMetadataPSIDProfile-0-<n>` (8 profile ids), `wamt-a-0-0-<n>` (64 KiB transport buffer, magic `WMT`, `<n>` grows) | `libwhatsapp.so` WAM runtime via `com.whatsapp.wamsys.JniBridge` | Private credential authenticates the private WAM channel; field meanings `unknown` | `medium` | `found` |
| `mobileconfig/` (10 root, 14 account) | `<short id>@s.whatsapp.net.data/` with `<k>.mctable` (value table, header `3c f1 01 08`, then u32 file length) and `<k>.meta` (param ids, types, defaults), plus index/rate-limiter files | `libmobileconfig-jni.so`; fetcher `X/1ov` | Server-driven parameter tables per user; internals `unknown` | `medium` | structure `found` |

### 5.5 Config bootstrap and library state

| Entry | Role | Tier |
|---|---|---|
| `lacrima/experiments.bin` (magic `LEXP`, version 1, typed entries, trailing CRC), `experiments.bin.lock`, `lacrima_boot_count` | Crash-safe experiment snapshot read before the AB-prop/MobileConfig stack, plus a boot counter detecting crash loops; atomic write via `.tmp` (`X/07G`, `X/07E`) | `found` |
| `GkBootstrap/mc_ratelimit_api2` (4 B), `MNSResolverCache/dns` (`MNSD` magic), `http/historical/vps_network_info_store`, `app_state/1` (2048 B) | Mobile-config fetch rate-limit marker (30-day interval with jitter, `X/Tvx`, `X/083`); Meta Network Stack DNS cache (native writer, record layout `unknown`); line-based network-quality history for the video player (`id=,bw=,ttfb=,ts=,bwt=`); UI-navigation tombstone ring of recent lifecycle events read by the next crash/ANR report (`X/0Bq`) | `found` |
| `cldr_strings_<N>.pack`, `strings_de_<N>.pack` (a new pack per APK mtime, old ones not deleted), `dynamic_string_bundle.langpack`, `dynamic_string_bundle.adopted.langpack`, `statistics.json` (message/media counters), `network_statistics.json` (`rx_data`, `tx_data`) | Localization packs, dynamic string bundles, the Settings network-usage counters (reset by the user) | `found` |
| `PersistedInstallation.<b64>+<b64>.json`, `generatefid.lock`, `DATA_ServerControlledParametersManager.data.v1.com.whatsapp`, `SavedClientParameters.data.cs`, `_m_t`, `phenotype_storage_info/shared/storage-info.pb`, `ShortcutInfoCompatSaver_share_targets/` | Firebase Installations, GMS/Phenotype and AndroidX shortcut state (not WhatsApp logic) | `found` |
| `accounts/1013/files/.Shared/<b64>.tmp.chck` (2 x 0 B), `.trash/<uuid>/` (2 empty dirs), `uj_files/`, `hatch_device_node_sync/`, `wa_canary/`, `migration/export/` | Temp/lock files and empty working dirs created lazily | `inferred` (roles) |
| `files/shared_prefs/` | Device-global prefs (3.1) | `found` |

### 5.6 `mobileconfig` and static parameter maps

| Item | Detail | Tier |
|---|---|---|
| `assets/params_map_v4_u1/u2/u4/u6.txt` | Not text, not encrypted: little-endian binary tables, 30-byte header (`v4` magic, `0x7fff` magic check, version key, count N, hash length + ASCII hash) then N x 8-byte entries (`param_id` 9 bits, value-type bits, offsets). Suffix = value-width shard (1, 2, 4, 6 bytes). Static layout index consumed by `libmobileconfig-jni`; they hold layout, not default values | `found` (layout), `inferred` (field semantics) |
| Counts at 2.26.41.6 | `u1` 575, `u2` 20,844, `u4` 72, `u6` 35 entries | `found` |
| Relation to the data root | The per-user `mobileconfig/` tables above hold the server-assigned values; the APK maps hold the slot layout | `inferred` |

(Full AB-prop and MobileConfig semantics: `WA_AB_PROPS.md`.)

---

## 6. `cache/` and `accounts/<id>/cache/`

Global `cache/` (284 files, 43 top-level entries) is `getCacheDir()`; the account cache is `accounts/<id>/cache` (31 entries). Which one a writer uses is decided by the Context it was handed; account-aware by design: Pathfinder (log "refusing shared-cache fallback to preserve account isolation") and the Bloks stash.

| Directory | Root | Writer / role (49.6) | Class | Tier |
|---|---|---|---|---|
| `.facebook_cache` | G | Facebook Maps SDK tile DiskLruCache (`X/K2d`) | `identifier` (coarse location) | `found` |
| `qpl/` (`qpl_<version>_<i>.txt`) | G, A | `X/0C3` `QplFSWriter`; JSON-lines QPL traces with a header (`app_version`, `app_build_number`); one set per installed build; annotation key families include GraphQL/MEX timing (`operation_name`, `doc_id`, `client_doc_id`, `cache_hit`, `status_code`) | `identifier` | `found` |
| `voip/` | G | Native VoIP history store: first line = decimal CRC-32 of the rest, then `WA_STORAGE_ROOT_NODE` JSON (`kCallingHistory*RecordType`, `wa_voip_history.json`) | `identifier` | `found` |
| `LARGE_ML_MODEL/`, `ML_MODEL/` | G, A | Call bandwidth ML models (ExecuTorch `ET12`), temp download dir | `none` | `found` |
| `tigon_http_client/`, `tigon_cache/` | G (A for the first) | Tigon (Meta HTTP/QUIC client in `libwhatsappmerged.so`) persistent state: `dns`, `mvfst_resumption_fizz`, `secure_tcp_resumption` (magic `MNSD`); `tigon_cache` belongs to `TeeTigonHttpClient` (TEE/OHTTP relays) | `secret` (resumption tickets) | `found` |
| `thumb_decoded_cache` | G, A | `ThumbDiskCache` (`X/QVS`, 50 MiB) | `identifier` | `found` |
| `Profile Pictures` | G, A | `X/0jY` profile photo helper | `identifier` | `found` |
| `event_cover_images`, `events` | G | Events cover images (16 MiB DiskLruCache), preset covers JSON | `none` | `found` |
| `interop_image_cache`, `privacy_disclosure_image_cache` | A | Image-loader DiskLruCaches (8 MiB) | `identifier` / `none` | `found` |
| `bk_cache_dir`, `bloks_entrypoints_shared_templates_session_scoped` | G, A | Bloks disk caches (`X/BWc`, `X/Wfy`) | `none` | `found` |
| `crash_upload`, `minidumps`, `account_report`, `export_*` (6), `flows_responses`, `avatar-temporary`, `mlkit_docscan_ui_client`, `hatch_workspace_thumbs`, `Places` | G, A | Staging dirs (crash reports, minidumps via Lacrima, GDPR/export, Flows responses, doc-scan results); mostly empty at rest | `identifier` | `found` / `inferred` |
| `SSLSessionCache` | G, A | `android.net.SSLSessionCache` dir | `secret` when populated | `found` |
| `ai_presets_thumbnails`, `lottie_network_cache`, `sticker_outlines`, `sticker_sound`, `stickers_cache`, `music_album_artwork`, `music_media`, `ar_effects_cache`, `pathfinder`, `simple_db_migration`, `com.google.android.gms.maps.volley` | G / A | Preset/Lottie/sticker/music/AR caches, Pathfinder unsampling config, SimpleDbMigration file storage, GMS Maps tile cache | `none`/`identifier` | `found` / `inferred` (AI presets writer not located) |
| `data/user/0/com.whatsapp/...` | G, A | Room `ProcessLock` file for the WorkManager DB | `none` | `found` |
| `Crash Reports/ANR Variations`, `WebView/` | G | Chromium WebView artefacts (variations list, HTTP cache) | `identifier` | `inferred` |

File-sharing allowlist: the path provider `X/0H4` returns a `HashSet<File>` of directories (cache: `export_chats`, `export_chat_folder`, `export_gdpr`, `export_personal_dyi`, `export_business_dyi`, `export_business_activity`, `flows_responses`, `account_report`, `avatar-temporary`, `stickers_cache`, `music_album_artwork`, `mlkit_docscan_ui_client`; files: `Gifs` and others); `X/1gq` builds a canonical-path prefix allowlist (`externalfilevalidator/initializing allowlist lazily`). It gates which app-private dirs may be exposed via FileProvider/intents, not eviction (`found`).

Eviction in general: the OS may delete any cache dir; app caches are `libcore.io.DiskLruCache` instances with a hard size cap or explicit purge code (`inferred` from platform behaviour plus per-cache code).

---

## 7. Small top-level directories

| Directory | Files | Contents and role | Owner (49.6) | Class | Tier |
|---|---:|---|---|---|---|
| `app_account_switching/` | 2 | See 2.3 | WhatsApp (`X/19a`, `X/06A`) | `identifier` | `found` |
| `app_light_prefs/com.whatsapp/` | 4 | Meta LightSharedPreferences binary store (not XML): `01` version byte, 4-byte BE entry count, per entry a type byte (`02` long, `00` boolean), length-prefixed key. Files `AppModules::InitialInstallRequestTs-1`, `AppModules::InstallLatency-1`, `AppModules::PrevDownload`, `AppModules::Uninstall`; sibling keys `InitialPrefetchTime`/`LastPrefetchTime` exist in code but not on disk | Voltron module installer (`X/0mU`, `OxygenScheduledInstallerJobService`) | `low` | names/writer `found`, layout `inferred` |
| `app_qpl/` | 5 | `qpl_sampling_config_v2.<sha256 hex>`: Java serialization stream containing a HyperThrift `SetQPLConfigDirective` with a version int; sampling config for QPL/Falco | Meta infra (`X/X02`) | `low`-`medium` | `found`; contents not decoded |
| `app_webview/` | about 40 | Chromium profile of the Android System WebView: `last-exit-info`, `pref_store`, `webview_data.lock`, `Default/` (`Preferences` with `aw_client_hints_cached_per_origin_map` for the Flows origin, `Cookies` SQLite, `IndexedDB`, `Local Storage`, `Session Storage`, `Shared Dictionary`, `WebStorage/QuotaManager`, `shared_proto_db`, `blob_storage`) | Android WebView, driven by WhatsApp WebView activities (no embedded Chromium) | `medium` | layout `found`, roles `inferred` |
| `lib-assets/` | 3 | SoLoader unpacking-store bookkeeping: `dso_lock` (0 B), `dso_state` (1 byte, `01` = clean), `dso_deps` (220 B fingerprint of the installed `base.apk` path plus source name `lib-assets`) | `X/PLO`, `X/PLN` (`fb-UnpackingSoSource`) | `low` | `found`; `dso_deps` fields `inferred` |
| `modules/` | 1 + 2 dirs | Voltron dynamic-feature store: `usage_log` (CSV per module: `first_request_ver`, `last_fg_ver`, `first_entry_time`, `last_fg_result`), `i18n_<locale>_<64 hex>/lib-compressed/arm64-v8a/1/` language-pack splits (code also lists `npu_sr_qnn*` and proxy modules) | `X/0mR`, `X/Pni`, `X/0FN` | `low` | `found` |
| `no_backup/` | 4 | `androidx.work.workdb` (+ `-wal`, `-shm`), `com.google.android.gms.appid-no-backup` (0 B marker: restore-from-backup detection for the instance-id store) | AndroidX WorkManager, Firebase/GMS (`X/05C`) | `medium` | `found` |
| `code_cache/` | 0 | Android framework code cache | Android OS | `none` | `found` |
| `app_textures/` | 0 | Chromium thumbnail/texture dir created when WebView first runs | Chromium (outside APK) | `none` | `inferred` |
| `app_/testdata/map_cache.key` | 1 (48 B) | Opaque binary named like a key; no class in 49.6 smali, assets or libs names it | owner `unknown` (see 10) | treat as `secret` | `unknown` |

---

## 8. Lifecycle summary

| Event | Effect on the data root | Tier |
|---|---|---|
| Install / update | `files/decompressed/` refilled when `.superpack_version` mismatches; `startup_prefs` runs schema migration and sets `run_on_connect_tasks_for_version_change`; DB helpers reconcile schemas on every open; `critical_event_client_prefs` cleared on upgrade | `found` |
| Android "Clear cache" | Removes `cache/`; `files/` (including `downloadable`, `Avatars`, `Logs`) survives | `found` (layout), `inferred` (OS behaviour) |
| Android "Clear data" / uninstall | Removes everything incl. `files/downloadable`, WebView profile, `no_backup/` | `inferred` (platform) |
| Backup / device transfer | `no_backup/` excluded; `files/` included unless excluded; tray icons are copied to an excluded-from-backup location; `wa.db` only partially backed up (4 tables, 4.3) | `found` / `inferred` |
| Logout / unregister | `removeMe` deletes `me` and the `self_lid` pref; `rc2` is deleted on registration completion; deleting the default account's directories spares `account_switcher.db`, secondary accounts are deleted under `accounts/`; full wipe rules: `WA_LOCAL_STORAGE.md` section 11 | `found` |
| Account add | New `accounts/<dir_id>/` tree with its own `databases/ files/ cache/ no_backup/ shared_prefs/`; `current_max_multi_account_unique_dir_id` increments and is never reused | `found` |

---

## 9. Key distinctions

| Do not confuse | Distinction |
|---|---|
| `ab-props.xml` vs `wa_props` `ab_table_*` rows | AB props live in the prefs file; `ab_table_*` is the address-book rebuild checkpoint |
| `companion_devices.db` vs `companion_device.db` | The plural file is the real linked-device store; the singular 0-byte file is not referenced by any WhatsApp code in 49.6 |
| `axolotl.db` vs `signal.db` | `axolotl.db` is the Signal/PQ store; `signal.db` (0 B) has no code reference |
| `app_light_prefs/` vs `shared_prefs/` | The first is a binary Meta key/value store for Voltron bookkeeping; the second is Android-format XML even when written by `LightSharedPreferences` |
| `files/Avatars/*.j` vs avatar stickers | `Avatars/` is a contact/group/channel photo thumbnail cache, not the 3D avatar feature |
| `msgstore.db` vs `status.db` | Status posts have their own database and helper |
| `downloadable/` vs `app_modules.json` "downloadable" | The directory is the static-asset downloader; the other word is Play feature-module metadata |
| `files/` vs `cache/` | `files/` survives "Clear cache" and is part of backup unless excluded |
| WhatsApp prefs vs mod prefs | Files written by an Xposed mod into the data root are not WhatsApp state (section 10) |

---

## 10. Foreign and unexplained artifacts

| Artifact | Finding | Tier |
|---|---|---|
| WAEnhancer / WPPEnhacer (Xposed/LSPosed, `com.wmods.wppenhacer`) footprint files | Not part of WhatsApp. Per the research archive's mod note: `shared_prefs/WaGlobal.xml` (mod settings), `UnobfuscatorCache.xml`, `UnobfuscatorCacheStrings.xml`, `files/wae_stanzas.txt` (stanza log), `databases/com_waenhancer_message_history.db`, `databases/MessageHistory.db` (anti-revoke stores). They appear only in an earlier, separate `wa-data-root` test capture | `found` there |
| `shared_prefs/sender_key_bucketing_rollback.xml` | Listed in that capture's mod footprint, but corrected in the research archive: the experiment has stock code (`SenderKeyBucketingRollback`) and the file/key names are not referenced by literal, so mod-set vs stock-written is unproven | `unknown` |
| Present pull (2.26.49.6) | None of `WaGlobal`, `Unobfuscator*`, `sender_key_bucketing_rollback`, `wae_stanzas` exist. Absence in one dump does not show the mod was never installed | `found` (absence) |
| `app_/testdata/map_cache.key` (48 B) | No WhatsApp class names it; best inference is a test or modding tool on the device; treat as secret | owner `unknown`, mod origin `inferred` |
| `databases/companion_device.db`, `databases/signal.db` (0 B each) | Same-second creation, no literal in APK: tooling or probe, not WhatsApp | `inferred` |
| Mod-detection context | See `WA_CLIENT_MOD_DETECTION.md` for what such a mod hooks and which identifiers do not occur in stock 2.27.2.2 | n/a |

---

## 11. Sensitivity map

| Class | Where |
|---|---|
| `secret` | `axolotl.db`, `msgstore.db` (as a whole), `keystore.xml`, `acs_*`, `canonical_ent_credentials`, `fb_credentials_prefs`, `com.google.android.gms.appid`, `files/key`, `rc2`, `password_data.key`, `encrypted_backup.key`, `backup_token`, `foa_backup_token`, `cache/tigon_*` and `SSLSessionCache`, `wam/WAMMetadataPrivateCredential-0`, `app_/testdata/map_cache.key` |
| `identifier` | `app_account_switching/accounts`, `files/me`, `files/Avatars/`, `wa.db`, `companion_devices.db`, `chatsettings.db`, per-JID CTWA prefs, thread-id secrets, `qpl/` traces |
| `content` | `msgstore.db`, `status.db`, `files/ViewOnce/`, `Logs/`, `_jobqueue-WhatsAppJobManager` |
| `config` / `telemetry` / `none` | AB and MobileConfig stores, counters, downloadable and network-resource assets, decompressed libs, ML models |

---

## 12. Notes / limits

### 12.1 Limits

| Limit | Detail |
|---|---|
| Static and structural only | No live run, no traffic interception, nothing `tested`. Rows, pref values and secrets were not read |
| One device, one moment | Upgraded from 2.26.47.5 (per `cache/qpl`); a fresh install or other account state has different file sets. Server-side meaning of values not examined |
| Consumer only | Business (`com.whatsapp.w4b`) data root not surveyed; file sets and prefs families may differ |
| Obfuscated ids | Every `X/...` id is a 49.6 locator; ids were not re-resolved for 2.27.2.2 |
| Counts | File counts and sizes are from one pull; msgstore row counts deliberately omitted |

### 12.2 Re-check against 2.27.2.2 (consumer smali, own check)

String presence only (rg over `apktool-base/smali*`): `active_account`, `account_switching`, `ExoPlayerCacheDir`, `privacy_disclosure`, `NetworkResource`, `msgstore.db`, `axolotl.db`, `account_switcher.db`, `decompressed`, `ML_MODEL`, `Avatars`, `backup_token`, `encrypted_backup.key`, `password_data.key`, `ab-props`, `app_light_prefs`, `qpl_sampling_config_v2`, `_jobqueue-`, `startup_prefs`, `com.whatsapp_preferences`, `keystore.xml`, `ViewOnce`, `mobileconfig`, `wa_bwe_pl_classifier`, `params_map_v4`, `chatsettings.db`, `companion_devices.db`, `daily_metrics.db`, `status.db`, `qp_payload.db`, `stickers.db`, `emojidictionary.db`, `sync.db`, `wa.db`, `backup.db`, `commerce.db`, `payments.db`, `events.db`, `location.db`, `media.db` all occur. `FFLogger.sql` is a native-lib string (not in smali; the native strings are identical per `WA_LOCAL_STORAGE.md` section 17). This shows name continuity only.

### 12.3 Unknown / unverified items

| # | Item | State |
|---|---|---|
| 1 | Owner and origin of `app_/testdata/map_cache.key` | `unknown` |
| 2 | Owner of `companion_device.db` and `signal.db` (0 B) | `unknown` (tooling inferred) |
| 3 | Writer of `files/key` (crypt14 key) | `unknown` |
| 4 | Which prefs file holds `force_wadb_check` | `unknown` |
| 5 | Effect of `X/07n` sets `A00`/`A01` and of the `A02`/`A03` flags in the light-prefs constructor | `unknown` |
| 6 | Who sets `auto_vacuum` 1 on `msgstore.db`; WAL mode source is `inferred` | `unknown` |
| 7 | Staging location of `wa-backup.db` | `unknown` |
| 8 | Cleanup of superseded `downloadable/doodle_emoji_*` and `filter_*` dirs | `unknown` |
| 9 | Meaning of 8-digit `privacy_disclosure/<id>` ids and of the 64-hex suffix of `modules/i18n_*` | `unknown` |
| 10 | Field layout of `app_light_prefs` values (type bytes beyond long/boolean), `lib-assets/dso_deps`, `app_qpl` HyperThrift directive contents | `unknown` / `inferred` |
| 11 | Internals of `mobileconfig/*.mctable` and `.meta`, `wam/` files and PSID expansion | `unknown` |
| 12 | Which context (app vs account) writes each `files/` dir; per-account stale-copy reading | `inferred` |
| 13 | Number of empty 65-byte prefs: the research archive headline says 16 but chunk 3 alone lists 20 | unverified, not re-counted |
| 14 | `*_bwe_*` call-feature mapping of ML models beyond names | `inferred` |
| 15 | Owner of `cache/ai_presets_thumbnails` and of the `Crash Reports`/`WebView` caches | `inferred` |
| 16 | `login_failed`, `invalid_numbers` file semantics and the crash-recovery checkpoint file name in account switching | `inferred` / `unknown` |
| 17 | About 40 msgstore tables/entries with no store class found by name (role from columns only) | `inferred` |
| 18 | Whether the mod-footprint prefs/DBs (section 10) still match current WAEnhancer builds | not checked |
| 19 | Business (`w4b`) data-root differences | not checked |
| 20 | Per-file owner/key detail for pref chunks listed only by family here (full per-key lists remain in the research archive, about 180 unresolved entries across documents) | not re-verified |
