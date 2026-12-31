<!-- src-sha1: db1fb0d1893b968bd7bf62d925fdbce2ba888b91 -->
# WhatsApp App Data Root — Full RE Report
**Version:** 2.26.49.6 | **Datum:** 2026-12-31
**Umfang:** Datei-für-Datei-Karte des privaten Android-App-Datenverzeichnisses (`/data/data/com.whatsapp`): Multi-Account-Layout, `shared_prefs/`-Familien, jede SQLite-Datenbank, `files/`, `cache/`, kleine `app_*`-Verzeichnisse, mit Zweck, Writer/Reader, Lebenszyklus und Sensitivitätsklasse je Eintrag. Nur Struktur, keine Werte

---

## 1. Überblick

### 1.1 Was dieser Report ist

| Punkt | Detail | Tier |
|---|---|---|
| Quelle | Strukturelle Erhebung eines Consumer-2.26.49.6-Data-Roots (Pull von einem gerooteten Gerät, 2456 Dateien in 15 Top-Level-Bereichen, rund 346 MB), verknüpft mit dem 2.26.49.6-Smali. Der Pull selbst ist privat und nicht in diesem Repo | `found` |
| Methode | Statisch: Dateiliste, `PRAGMA`/`sqlite_master` auf privaten Kopien, Header-Bytes, Key-Namen sowie String-/Call-Site-Lesen im Smali. Datenbankzeilen und Pref-Werte wurden nie gelesen | `found` |
| Datenschutzregel | Nur Datei-, Key-, Tabellen- und Spaltennamen, Formate, Größen und Rollen. Keine Werte, JIDs, Nummern, Tokens, Schlüssel, Nachrichtentexte oder Kontaktdaten. Dateien der Klasse secret werden über ihre Rolle beschrieben | n/a |
| Nichts `tested` | Kein Live-Lauf, keine Traffic-Aussage. Writer/Reader-Aussagen sind `found`, wo ein Datei-/Key-/Tabellen-Literal im Smali steht; die Feature-Bedeutung ist `inferred`, wo nur Namen sie stützen | n/a |
| Versionsumfang | Inhalt ist 2.26.49.6. Re-Check für diesen Report: ca. 45 Datei-/DB-Namensliterale (Abschnitt 12.2) sind im 2.27.2.2-Consumer-Smali vorhanden, was nur Namenskontinuität belegt, nicht Owner oder Layout. Business (`com.whatsapp.w4b`) wurde nicht erhoben | `found` (Namen) |
| Obfuskierte IDs | `X/...` und IDs im Stil `X.0le` sind 49.6-Locatoren und rotieren bei jedem Build; jede ist mit einem stabilen String oder Verhalten gepaart. Klassen mit Paketnamen (`com.whatsapp...`, `androidx...`, `com.facebook...`) sind stabil | n/a |

### 1.2 Top-Level-Layout

| Bereich (relativ zum Data Root) | Dateien | Detail in |
|---|---:|---|
| `shared_prefs/` (Top-Level) | 261 | Abschnitt 3 |
| `accounts/<dir_id>/` (shared_prefs 158 Dateien, dazu databases, files, cache, no_backup) | 158 Prefs + Bäume | Abschnitte 2, 3.6 |
| `databases/` (19 Datenbanken + WAL/SHM/Journal-Begleiter) | 19 DBs | Abschnitt 4 |
| `files/` (+ `accounts/<id>/files/`) | ca. 1200 | Abschnitt 5 |
| `cache/` (+ `accounts/<id>/cache/`) | 326 | Abschnitt 6 |
| `app_*`, `lib-assets/`, `modules/`, `no_backup/`, `code_cache/`, `app_webview/` | ca. 65 | Abschnitt 7 |
| `app_account_switching/` | 2 | Abschnitt 2.3 |

### 1.3 Bezug zu anderen Reports

| Report | Bezug |
|---|---|
| `WA_LOCAL_STORAGE.md` | Feature-Sicht (Schlüsseltabellen und -spalten von msgstore/wa/axolotl, crypt15, Wipe-Regeln, 2.26.41.6). Dieser Report ist das Inventar je Datei auf dem Gerät bei 2.26.49.6; er wiederholt keine Tabellenspalten-Details |
| `WA_AB_PROPS.md` | Semantik des `ab-props`-Stores und die MobileConfig-Schicht (`params_map_v4_u*`), siehe 5.7 |
| `WA_WAM_ANALYTICS.md` | WAM-Event-Semantik hinter den Telemetrie-Prefs und `files/wam/` |
| `WA_NATIVE_LIBS.md` | Die 84 `.so`-Dateien in `files/decompressed/libs.spo/` |
| `WA_CLIENT_MOD_DETECTION.md` | Mod-Fußabdruck innerhalb eines Data Roots (hier Abschnitt 10) |
| `WA_APPSTATE_SYNC.md`, `WA_ACCOUNT_SECURITY.md`, `WA_LINKED_DEVICE_PAIRING.md` | Semantik für `sync.db`, Auth-Key-/Passwort-Dateien, `companion_devices.db` |

### 1.4 Verwendete Sensitivitätsklassen

| Klasse | Bedeutung |
|---|---|
| `secret` | Credential- oder Schlüsselmaterial, Tickets, Tokens |
| `identifier` | Pro-Installation- oder Pro-User-ID, JID/LID/Nummer-tragend |
| `content` | Nachrichtenabgeleiteter Text, Medien, URLs |
| `config` | Server- oder AB-gesteuerte Einstellungen und Caches |
| `telemetry` | Zähler und Zeitstempel, die Analytics speisen |
| `none` | Öffentliche Assets, generische Buchführung |

---

## 2. Multi-Account-Layout

### 2.1 Roots

| Punkt | Befund | Tier |
|---|---|---|
| Primärer Account | Nutzt die einfachen Top-Level-Verzeichnisse `databases/ files/ shared_prefs/ cache/ no_backup/ code_cache/`. Seine Registry-`dir_id` ist der leere String | `found` (Registry), `inferred` (Lesart) |
| Sekundärer Account | Liegt unter `accounts/<dir_id>/{databases,files,cache,no_backup,code_cache,shared_prefs}`. Dieser Pull hat `1013` mit Daten; `1008` und `1009` sind leere Skelette (nie registriert, IDs werden nicht wiederverwendet) | `found` |
| Context-Wrapper | Die Application-Basis wickelt den Base-Context in einen `ContextWrapper` mit dem Log-Tag `FileSystemInterceptingContextWrapper` (`X/00B`); sobald das Flag „ultralight ready“ gesetzt ist, leitet er `getFilesDir`, `getCacheDir`, `getCodeCacheDir`, `getNoBackupFilesDir`, `getDir`, `getDatabasePath`, `openOrCreateDatabase` und Verwandte an einen account-bezogenen Provider (`X/06y`) um | `found` |
| Pfad-Builder | `X/06y` baut `<dataDir>/accounts/<dirId>/<cache\|files\|databases>`; `X/59Y` ist ein Read-only-Resolver, um die Dateien eines inaktiven Accounts zu öffnen; `X/06A` baut das `accounts/`-Präfix und validiert `<dir_id>` (nur Ziffern, höchstens 10 Bytes) | `found` |
| Globale DB-Ausnahme | `account_switcher.db` (+ `-wal`/`-shm`) ist vom Scoping ausgenommen und bleibt auf Top-Level; sie überlebt Pro-Account-Wipes (`deleteDefaultAccountDirectories` schließt sie aus) | `found` |
| Prozessmodell | Ein Account pro Prozess; `AccountSwitchingActivity` läuft im eigenen Prozess `:account_switching`; ein Wechsel schreibt `active_account` neu und beendet dann den Prozess | `found` |
| Lesezugriffe auf inaktive Accounts | `X/59h` (`AccountSwitchingFileManager`) öffnet `msgstore.db`, `wa.db`, `chatsettings.db` eines anderen Accounts read-only für Benachrichtigungen; `X/55R` durchläuft `/proc/self` nach gelöschten Dateien unter `accounts/<id>/` (Diagnose, Rolle `inferred`) | `found` / `inferred` |

### 2.2 Account-Auflösung beim Start

| Schritt | Verhalten | Tier |
|---|---|---|
| 1 | `app_account_switching/active_account` lesen (Ziffern, Verzeichnis muss existieren) | `found` |
| 2 | Fehlt oder ungültig: `app_account_switching/accounts` parsen, einen nicht ausgeloggten Account wählen | `found` |
| 3 | Registry unbrauchbar: `accounts/<digits>/` nach `files/me` plus `shared_prefs/startup_prefs.xml` (oder `.bak`) durchsuchen, deren Int `registration_state` einen registrierten Account markiert | `found` |
| Switch-Operationen | `AccountSwitchingContentProvider.call()`-Methoden `add_account`, `abandon_add_account`, `switch_account`, `remove_account`, `kill_process`; `accounts.bak` ist ein transientes Backup rund um eine Switching-Operation; eine Crash-Recovery-Checkpoint-Datei existiert (Name ungeklärt) | `found` |

### 2.3 `app_account_switching/`

| Datei | Format | Rolle | Writer / Reader | Klasse | Tier |
|---|---|---|---|---|---|
| `accounts` (354 B) | JSON: `allAccounts` (Array JSON-kodierter Strings), `current_max_multi_account_unique_dir_id` (int, wächst nur). Element-Keys auf Disk: `dir_id`, `lid`, `jid`, `name`, `username`, `is_external_media_location_user_scoped`; der Code kennt zudem `is_logged_out`, `logged_out_timestamp_ms`, `logout_reason` (`USER_INITIATED`, `FORCED_REGISTRATION`), `paymentsOnboardedLid` | Registry aller Accounts der Installation | `X/19a` (`AccountsRegistryFile/readJson/writeJson`, `AccountSwitchingDataRepo`) schreibt die ganze Datei bei Hinzufügen, Logout, Login, Namens-/Username-Änderung neu; `X/06A` iteriert sie beim Start | `identifier` | `found`; „leere dir_id = primär“ `inferred` |
| `active_account` (hier 0 B) | Text, Dir-ID | Welchen Account der nächste Prozessstart öffnet; leer = primär | `X/06A` liest beim Start, schreibt beim Wechsel | none | `found` (Pfade), `inferred` (leer = primär) |

---

## 3. `shared_prefs/`

### 3.1 Wie die Dateien entstehen

| Punkt | Befund | Tier |
|---|---|---|
| Factory | `SharedPreferencesFactory` (`X/03h`, `A05(name)`) liefert WhatsApps eigene `LightSharedPreferences` (V1 `X/0HQ`, V2 `X/08K`, Background-Writer, Scheduler-Thread `light-prefs-save-scheduler`, `.bak`-Kopie); nur einige Namen laufen über Android `Context.getSharedPreferences` | `found` |
| Format auf Disk | Standard-Android-`<map>`-XML (string/int/long/float/boolean/set), die Dateien sehen also wie gewöhnliche Prefs aus. Eine geöffnete, aber leere Datei ist die 65-Byte-`<map />` | `found` (Format), `inferred` (leer = 65 B) |
| Routing | Override von `getSharedPreferences` in der Application: Ein isolierter Prozess oder „ultralight not ready“ pinnt den Namen auf die System-Route (Top-Level-`shared_prefs/` für jeden Account); sonst die Factory, die unter dem `shared_prefs/` des aktiven Accounts schreibt | `found` |
| Geräteglobale Prefs | 9 Namen sind an `files/shared_prefs/` gebunden; 2 existieren in diesem Pull: `account_switching_session_device_prefs.xml` (65 B), `ml_retention_device_prefs.xml` (409 B) | `found` (Namen), `inferred` (Zugehörigkeit) |
| Namensregister | `X/07n` (`SharedPreferenceGuardrailConstants`) hält sechs Namensmengen, siehe 3.2 | `found` |
| Zugriffszähler | `X/07w` führt pro Datei `getterCounter`/`editorCounter` (Prefs-Access-Instrumentierung, `inferred`); die Ausnahmeliste enthält `ab-props`, `ab-props-backup`, `ab-prechatd-props`, `keystore`, `dropped_wam_events` | `found` |
| Async-Preload | `X/M1p` (`SharedPrefsAsyncInit`) liest je einen Key aus `tos_gating_prefs`, `username_prefs`, `status_prefs`, `stickers`, `wabai_consent_prefs` und weiteren auf einem Hintergrund-Thread | `found` |
| Namensvorlagen | `com.whatsapp_preferences` ist `com.whatsapp` + `_preferences`; die Suffix-Dateien `_light`, `_waffle_client_cache`, `_daily_events` folgen demselben Muster | `found` |
| Inventar-Delta | 87 Dateien sind neu gegenüber einer älteren Erhebung mit 190 Dateien, 14 ältere Dateien sind weg (laut Research archive) | `found` (laut Research archive), nicht neu gezählt |

### 3.2 Guardrail-Mengen (`X/07n`, 49.6)

| Menge | Verhalten | Beispielmitglieder im Pull | Tier |
|---|---|---|---|
| `A02` | `allowAccessDuringAppInit` erzwungen an | `ab-props`, `ab-prechatd-props`, `startup_prefs`, `com.whatsapp_preferences` | `found` |
| `A03` | `allowAccessDuringColdStart` erzwungen an | `com.whatsapp_payment_preferences`, `critical_event_client_prefs`, `companion_mode_prefs`, `anr_shared_prefs`, `accounts_center_registration_prefs`, `scam_detection_prefs` | `found` |
| `A04` | Ausgenommen von der Soft-Assertion „Too many writes in the file“ (Limit 50 ausstehende Änderungen, `X/08K`/`X/0HQ`) | `network_resources_pref`, `usernames_prefs`, `com.whatsapp_preferences_light`, `status_engagement_daily_preferences_v1`, `com.whatsapp.psa.qp_surface` | `found` |
| `A05` | `MULTI_ACCOUNT_MANAGED_PREFS`: müssen über `MultiAccountSharedPreferencesFactory` (`X/3jn`) geöffnet werden; die einfache Factory assertet „Pref not allowed to instantiate using SharedPreferencesFactory“ | `meta_saves_prefs`, `hatch_group_agent`, `multi_account_metadata` | `found` |
| `A00`, `A01` | Kein Reader außerhalb von `X/07n` gefunden; Zweck unbekannt | n/a | `unknown` |

### 3.3 Inventar nach Familie (Top-Level-`shared_prefs/`)

Jede Datei unten wurde über die Factory geöffnet, sofern nicht anders vermerkt. „empty“ = 65-Byte-Map zum Pull-Zeitpunkt (Key-Menge aus dem Code, Rolle `inferred`).

#### Remote Config, AB Props, Experimente, Modelle

| Datei(en) | Owner (49.6) | Rolle | Klasse | Tier |
|---|---|---|---|---|
| `ab-props.xml` (422 KB, 8496 Keys) | `X/07Q`, `X/0CD`, `X/M4h` | Live-AB-Props-Store. Die `ab_table_*`-Zeilen in `wa.db` `wa_props` sind KEINE AB Props (4.4) | `config` | `found` |
| `ab-props-backup.xml` (405 KB, 8150 Keys) | `X/M4h`, `X/4ud`, `X/0A2` | Zuletzt als gut bekannter AB-Snapshot | `config` | `found` |
| `ab-prechatd-props.xml` (empty) | `X/0CI` | Vor der Chat-Verbindung geholte AB Props | `config` | `found` |
| `ab-private-abprop.xml`, `odml_experiment_integrity.xml` | `PrivateABExpFetcher` (`X/0DX`), `com.whatsapp.infra.privateexp` | Private (anonyme) Experimente; Salt-/Integritäts-Buchführung für das On-Device-ML-Scam-Experiment | `identifier` | `found`; Salt-Rolle `inferred` |
| `groupAbProps.xml` (16 KB, 220 Keys), `dynamicString.xml`, `default-cask-metadata.xml`, `early_access_shared_prefs.xml`, `embeds_prefs.xml`, `embeds_model_config_prefs.xml`, `extensions_prefs.xml` | diverse | AB Props pro Gruppe, Dynamic-String-Metadaten, Cask-Pfadregister-Metadaten, Early-Access-Flag, Embed-Modellkonfiguration | `config` | `found` |
| `mc_fetch_tracker.xml` | `MobileConfigFetchCoordinatorImpl` | Zuletzt geholte Version und Zeit des Config-Endpunkts pro Account (Endpunkte `erlang_ep`, `www_ep`, `igserver_ep`) | `config` | `found` |
| `network_resources_pref.xml` (3.3 KB) | Network-Resource-Downloader | Download-Status von On-Demand-CDN-Assets (siehe 5.2) | `config` | `found` |
| `critical_event_client_prefs.xml` | `CriticalEventConfigManager` (`X/3jy`) | Client-Sampling-Tabelle für Critical-Event-Logs; bei App-Upgrade geleert (`build_version`) | `config` | `found` |
| `BaseXGBRankerModelManager.xml`, `ml_prefs.xml`, `integrity_ai_model_config.xml`, `integrity_ai_telemetry.xml` | ML-Modell-Manager | Cache des Status-ML-Ranker-Modells; On-Device-Modellsatz-Manifest der Integrität (Digests, CDN-Orte) | `config` | `found` |
| `ohai_key_config.xml`, `bot_pki_crl_prefs.xml` | `WaOhaiClient`, Bot-PKI | OHTTP-HPKE-Key-Config-Cache; Cache der Bot-/KI-Zertifikatssperrliste (öffentliche Daten) | `config` | `found` |
| `bloks.xml`, `bloks_device_gpu_memory.xml` | Meta Bloks | Disk-Cache-Index der Server-driven UI, GPU-Speicherschätzung | `config` | `found` |

#### Identität, Registrierung, Auth, Linking

| Datei(en) | Owner (49.6) | Rolle | Klasse | Tier |
|---|---|---|---|---|
| `startup_prefs.xml` (3.5 KB, 56 Keys) | `WaStartupSharedPreferences` (`X/08J`), Schema-Key `startup_migrated_version` (Init-Version 21) | Frühinit-Status: zuletzt gestartete App-Version, Upgrade-/Force-Check-Flags (`force_db_check`, `force_backup_check`), `registration_state`; wird für andere Accounts auch von Hand geparst (`X/X4V`) | gemischt | `found` |
| `reg_prefs.xml` (25 Keys), `register_phone_prefs.xml`, `registration.verifyphone.VerifyPhoneNumber.xml`, `registration.app.*` (2, empty) | `RegistrationSharedPreferences` (`X.0DA`), Schema-Key `reg_migrated_version` | Status des Telefonnummer-Registrierungsflusses (Code-Anforderung, OTP, Passkey-Upsell, Token) | `identifier` | `found` |
| `keystore.xml` (2 KB) | `AuthKeyStore`/`ServerStaticKeyStore` (`X.17A`), Rotation `X.M4u` | Noise-Client-Static-Key-Paar in zwei verschlüsselten Kopien (Android-Keystore-AES-Alias und passwortabgeleitet), gepinnte Server-Static-Keys (klassisch und PQ), Rotationsstatus | `secret` | `found` |
| `wacrypto.xml` | `X/4nm` | Flag `signed_prekey_id_seed_migration_completed` (seedbasierte Signed-Prekey-IDs) | `config` | `found` |
| `consent.xml`, `age_experience_prefs.xml`, `tos_gating_prefs.xml`, `security_prefs.xml` | `WaConsentStore`, Migrationsziel von `X/08J` | Alters-/Geburtsdatum-Consent, Age-Experience-Flags, ToS-Gating, Privacy-Schalter (Defense Mode, Eavesdrop Detection) | `identifier`/`config` | `found` |
| `username_prefs.xml`, `usernames_prefs.xml`, `push_name_banner.xml`, `contacts.xml` | Username-Features | Username-Status, Push-Name-Banner, Cache des eigenen Namens | `identifier` | `found` |
| `companion_mode_prefs.xml`, `mft_trusted_device_prefs.xml`, `wa_tethered_epoch1.xml`, `wa_tethered_shortcake_recovery.xml` (empty) | `WhatsappTrustedDeviceRegistrar`, Tethered-Companion-Code | Companion-Mode-Status, Cache der Trusted-Device-Registrierung, Tethered-Epoch / Shortcake-Recovery | `config` | `found` |
| `multi_account_metadata.xml` | `MultiAccountSharedPreferences` (`X/58J`, `X/44X`) | `badge_count`, `last_active_timestamp_ms`, `unread_messages_count`, `last_buzzed_timestamp_ms`; account-übergreifend für die Switcher-Liste gelesen | `identifier` | `found` |
| `canonical_ent_credentials.xml`, `canonical_ent_auth_v2_*` (2), `fb_credentials_prefs.xml` (27 KB), `foanative_sharedprefs.xml`, `account_linking_prefs.xml`, `accounts_center_registration_prefs.xml` | `X/17L`, `X/17I` (`FBCredentialsStore`), `X/Lis` | Caches für Meta/Facebook-Account-Linking und Canonical-Entity-Credentials; Accounts-Center-Link-Status; Verschlüsselungsschema aus Log-Strings `inferred` | `secret`/`config` | Owner `found` |
| `acs_ohai_single_use_token_pool.xml`, `acs_token_WA_<Name>.xml` (14 Dateien, eine pro Use Case) | `AcsTokenRepository` (`X/X37`, `X/XST`) | Einmal- und Pro-Use-Case-ACS-Tokens für OHAI-/Private-Processing-Anfragen | `secret` | `found` |
| `com.google.android.gms.appid.xml`, `com.google.firebase.messaging.xml`, `FirebaseHeartBeat<b64>+<b64>.xml` | Firebase-/GMS-SDKs | Instance-ID-/FCM-Token-Store, Messaging-Init-Flag, SDK-Heartbeat | `secret` (appid), `telemetry` | `found` |
| `tee_prefs.xml`, `hatch_*` (siehe KI-Familie) | TEE-Client | OHTTP-/TEE-Client-Status | `config` | `found` |

#### Haupt-App-Status, Backup, Migration

| Datei(en) | Owner (49.6) | Rolle | Klasse | Tier |
|---|---|---|---|---|
| `com.whatsapp_preferences_light.xml` (38.7 KB, 276 Keys) | `WaSharedPreferences` | Haupt-App-Status-Store; hält außerdem `downloadable_*`-Manifest-Hashes und weitere Secrets nach Rolle | gemischt, enthält `secret` | `found` |
| `com.whatsapp_preferences.xml` (14 Keys) | System-Impl-Default-Prefs | Standard-App-Prefs | gemischt | `found` |
| `backup_prefs.xml` (3.1 KB), `backup_ui_prefs.xml` (empty), `vault_backups.xml` | `X/1Se`, `X/Ljb`, `X/M3P` | Google-Drive- und lokaler Backup-Status, UI-Flags, Vault-Status (Media-Offload) | `config` | `found` |
| `chat_transfer_prefs.xml`, `migration_export.xml`, `nc_prefs.xml`, `nc_cannot_restore_prefs.xml` (empty), `contacts_restore_state.xml`, `contact_sync_prefs.xml` | Transfer-/Export-/Kontakt-Backup-Code | Gerät-zu-Gerät-Transferstatus; Cache der Key-Parameter für den plattformübergreifenden Export; Backup-/Restore-Status der nativen Kontakte; Kontakt-Sync-Timer | `config` | `found` |
| `route_selector_prefs.xml` (1.2 KB) | `RouteSelector` (`X.0cZ`) | Gecachtes `media_conn`-Ergebnis für die Media-Host-Auswahl | `config` | `found` |

#### Messaging, Gruppen, Status, Sticker, UI

| Datei(en) | Rolle | Klasse | Tier |
|---|---|---|---|
| `block_reasons_prefs`, `report_reasons_prefs`, `broadcast_capping_pref_file`, `disappearing_mode_prefs`, `scheduled_message`, `events_prefs`, `events_unread_prefs`, `group_bulk_add`, `group_preferences`, `group_status_end_card_prefs`, `group_member_tag_companion_device_capabilities`, `regregistration_recovery` | Caches und Zähler pro Feature (Blockgrund-Liste, Meldegründe, Broadcast-Capping-PSA, Disappearing Mode, geplante Nachrichten, Events, Gruppen-Bulk-Add, Gruppenstatus-Endkarte, Recovery der Gruppenmitglieder-Tags nach Neuregistrierung) | `config`/`identifier` | `found` |
| `status_prefs` (17 Keys), `status_ranking_prefs` (9 Keys), `status_client_prefs`, `status_logged_qp_events`, `updates_tab_prefs`, `chat_theme_save_audience` (empty) | Status- und Updates-Tab-Status, Ranking-Modell-Statistiken und Laufzeitstempel, QP-Event-Dedupe | `config`/`telemetry` | `found` |
| `stickers.xml` (16 Keys), `pref_sticker_shared_file`, `music_prefs`, `newsletter_prefs`, `imagine_session`, `ptt_prefs` (empty), `preloads_prefs` (empty) | Zähler und Migrations-Flags des Sticker-Pickers, Musik, Channel, Imagine-Session-Status | `telemetry`/`config` | `found` |
| `settings_preference`, `interop_ui`, `interop_badge_prefs`, `badging_pref_file`, `pixel_besties`, `bug_reporting_pref_file`, `conversation_feature_usage_prefs`, `nudge_impressions`, `p2p_pills_thread_entry_point`, `unseen_marketing_message_count`, `not_interacted_marketing_message_count`, `marketing_opt_out` | UI-Status: Einstellungen, EU-Interop-UI-Cache und Badge, Launcher-Badge, Pixel-only-Integrationsfläche, Tooltips, Nudges, Marketing-Zähler | `none`/`config` | `found` |
| `user_notice_prefs`, `user_notice_cms_prefs` (empty), `privacy_disclosure_store.xml` (354 KB, 143 Keys), `privacy_disclosure_icon_attempts` (empty), `privacy_highlight` (empty) | User-Notice-/Privacy-Disclosure-Status; der Store hält Pro-Disclosure-Records und `repeat_last_index_<id>` / `repeat_last_ts_<id>`-Zähler (Dateien in 5.2) | `config` | `found` |

#### Calls, Medien, Netzwerk

| Datei(en) | Rolle | Klasse | Tier |
|---|---|---|---|
| `voip_prefs.xml` (4.5 KB, 35 Keys), `ongoing_call_prefs`, `voip_time_series_pref` (empty), `unacked_call_stanzas` (empty), `voicemail_pref` (empty), `outgoing_offer_tracker` (empty) | Cache der Kamera-/Audio-/Codec-Fähigkeiten (`voip_camera_info_<id>_api_2`, Codec-Flags), Buchführung früherer Calls, Call-Screening-Hinweise, Call-Bewertung | `config`/`telemetry` | `found` |
| `media_bandwidth_shared_preferences_new` / `_v2` / `_v4` (9.7 KB), `media_daily_usage_preferences_v1` (4.8 KB), `media_experience_id_daily_event_preferences`, `media_engagement_daily_preferences_v1` (empty), `media_user_engagement_daily_preferences` (empty), `offline_resume_metrics` (empty), `delay_handler_shared_preferences_v1` (empty) | Zustand des Bandbreiten-Schätzers (`BandwidthManagerV4`, `X.1II`, Store `X.1LN`; drei Generationen koexistieren), tägliche Medien-Nutzungs-Akkumulatoren, Zustand des Delayed-Download-Handlers | `telemetry`/`config` | `found` |
| `ntp-scheduler.xml` | Job-Status der NTP-Uhrsynchronisation | `config` | `found` |

#### Business, Commerce, Payments, Ads

| Datei(en) | Rolle | Klasse | Tier |
|---|---|---|---|
| `biz_opt_out`, `biz_integrity_logger`, `biz_integrity_logger_settings`, `biz_integrity_signals_rate_limit_store`, `bizIntegrityTelemetry` (Thread-ID-Secret), `com.whatsapp.biz.analytics_biz_intent_store`, `com.whatsapp_business_directory`, `pref_business_mm_disclosure` | Business-Interaktionszähler, Rate Limit für das Holen von Integrity-Signalen, Verzeichnissuche-Status (Ortstext, `PII`), Opt-out-Sync-Zeit | `telemetry`/`secret` (eine) | `found` |
| `WAMO_PREFERENCES.xml` (9 Keys), `wamo_afs_pref`, `wamo_media_expiration_preferences`, `wabai_consent_prefs` (alle drei empty) | Wamo-Ads-/Monetarisierungs-Prefs (`X/J2d`) | `config` | `found` |
| `ctwa_deeplink_rendering_content`, `ctwa_user_journey_metadata`, `entry_point_conversions_for_sending` (alle empty) | Click-to-WhatsApp-Stores, nach Business-JID gekeyt (Basis `X/5qg`, `JidKeyedDoubleWriteSharedPreferencesStore`; Wert = Converter-JSON) | `identifier` | `found` |
| `com.whatsapp_payment_preferences`, `payment_daily_usage_preferences`, `payment_handle_prefs`, `vpa_daily_prefs`, `vpa_payment_handle_prefs`, `vpa_txn_prefs`, `hybrid_payment_methods_used`, `qr_code_daily_prefs`, `qr_code_txn_prefs` | Payments-bezogene Prefs (hier alle empty: Payments auf dem Gerät nicht aktiv) | `config` | `found` |
| `com.whatsapp.psa.qp_surface.xml` (19 Keys) | Impressions-Status der Quick-Promotions-Surface (Payloads in `qp_payload.db`) | `telemetry` | `found` |

#### Meta AI, Hatch, Muse, Private Processing

| Datei(en) | Rolle | Klasse | Tier |
|---|---|---|---|
| `bonsai_prefs`, `meta_ai_prefs`, `meta_ai_read_only_decision`, `private_ai_prefs`, `ai_subscription_prefs` (`AiSubscriptionUsageRepository`), `nova_promo_eligibility`, `subscription_pref_file`, `subscription_ui_prefs` | Meta-AI-ToS und Abrufzeit der Bot-Commands, Read-only-Entscheidung der KI, Private-AI-Status, Meta-AI-Abo-Cache | `config` | `found` |
| `hatch_abra_token_prefs`, `hatch_approval_notification_prefs`, `hatch_device_node`, `hatch_muse_network_status`, `hatch_option_selections_prefs`, `hatch_pairing_prefs`, `hatch_peer_pairing_prefs`, `hatch_peer_pairing_card_states`, `hatch_seen_artifacts_prefs`, `hatch_linked_status_prefs`, `hatch_primary_feature_reads`, `hatch_primary_feature_values`, `jarvis_workspace_link_prefs`, `muse_channel_status`, `muse_chat_list_fab`, `muse_default_assistant_primary_feature` | Hatch (Meta-AI-Agentenplattform, `com.whatsapp.hatch.*`) Device-Node-, Pairing-, Approval- und Artifact-Tracker; die meisten sind empty und werden lazy angelegt, bei Unlink oder Account-Wechsel geleert. `hatch_abra_token_prefs` hält ein verschlüsseltes, an `owner_lid` gebundenes Token (`ciphertext`, `iv`) | `secret` (Abra-Token), `none` | `found` (Owner), Key-Mengen aus dem Code |

#### Telemetrie- und Integritätszähler

| Datei(en) | Rolle | Klasse | Tier |
|---|---|---|---|
| `chatCounts.xml`, `consumer_disclosure_events.xml`, `bizIntegrityTelemetry.xml` | WAM-Zähler pro Chat; jede trägt ein Thread-ID-Secret (pseudonymer HMAC-Key) | `telemetry` + `secret` | `found` |
| `chat_display_name_logging`, `chat_message_engagement_pref`, `conversationSketch`, `core_health_event_pref_file`, `app_health`, `time_spent_prefs`, `time_spent_logging_prefs`, `thread_switch_counter`, `single_emoji_message_daily_logging_pref`, `soccer_ball_reaction_animation_prefs`, `status_engagement_daily_preferences_v1`, `transcription_daily_logger`, `daily_metrics_prefs`, `epl_alpha_daily_prefs`, `field-stats-events-sampling`, `http_logging_reliability` | Tägliche und Pro-Session-Zähler, die WAM-Events speisen (mehrere empty) | `telemetry` | `found` |
| `thread_interaction_<Type>ThreadInteractionData.xml` (7: Ai, Biz, CoreConsumer, Integrity, Notification, PrivateIntegrity, Voip), `thread_interaction_at_creation_store`, `thread_interaction_conf`, `thread_interaction_p2p_read_rate` (22 KB) | Engagement-Telemetrie pro Chat, ein Objekt je Chat; die Feldlisten entsprechen den `wam_thread_interaction_data_*`-Events | `telemetry` | `found` |
| `receiver_logging_daily_harm` (17 KB), `receiver_logging_harm_config`, `receiver_logging_unprocessed_notifications` (empty), `scam_detection_prefs`, `integrity_ai_*` | Empfängerseitige Harm-Signal-Pipeline, On-Device-Scam-Erkennung | `telemetry` | `found` |
| `wam_prefs`, `wafalco`, `anr_shared_prefs`, `lacrima`, `notif_flow_orphan_tracker` (empty) | WAM-/Falco-Init-Zähler, ANR-/Crash-Upload-Status, Lacrima-Crash-Session-Bibliothek (`com.facebook.errorreporting.lacrima`) | `telemetry` | `found`; Bedeutung von `wafalco` `no_init` `inferred` |

#### Prefs von Drittanbieter-SDKs (kein WhatsApp-Code)

| Datei | Owner | Tier |
|---|---|---|
| `AwOriginVisitLoggerPrefs.xml`, `WebViewChromiumPrefs.xml` | Chromium / Android-System-WebView-Provider | `inferred` |
| `GeoMonitoringSharedPref.xml`, `com.google.geo_sdk.PREFERENCES_FILE.xml`, `com.google.maps.api.android.lib6.drd.PREFERENCES_FILE.xml` | Google-Maps-/Geo-SDK, läuft aus GMS (nicht im APK-Code) | `inferred` |
| `com.google.mlkit.internal.xml` | ML-Kit-SDK-Instance-ID | `found` |
| `FirebaseHeartBeat*`, `com.google.android.gms.appid`, `com.google.firebase.messaging` | Firebase / GMS | `found` |

### 3.4 Pref-Dateien der Klasse secret (nur Rolle)

| Datei | Secret-Rolle |
|---|---|
| `keystore.xml` | Kopien des Noise-Client-Static-Key-Paars, gepinnte Server-Static-Keys |
| `acs_token_WA_*`, `acs_ohai_single_use_token_pool` | ACS-/Einmal-Tokens |
| `canonical_ent_credentials`, `fb_credentials_prefs` | Caches der Meta-Account-Credentials |
| `com.google.android.gms.appid` | FCM-/Instance-ID-Store |
| `chatCounts`, `consumer_disclosure_events`, `bizIntegrityTelemetry` | Thread-ID-HMAC-Secrets |
| `hatch_abra_token_prefs` | Verschlüsseltes Abra-Token |
| `com.whatsapp_preferences_light` | Enthält Secrets unter 276 Keys |

### 3.5 Eigenheiten

| Eigenheit | Detail | Tier |
|---|---|---|
| A/B Props sind nicht in `wa.db` | Sie liegen in `ab-props.xml` (Store `X/07Q`); `ab_table_*`-Zeilen in `wa_props` sind der Checkpoint für den Address-Book-Rebuild (`AbTableInitStore`); `ab_table_init_prefs.xml` existiert nicht mehr | `found` |
| Drei Bandbreiten-Generationen | `media_bandwidth_shared_preferences_new`, `_v2`, `_v4` koexistieren; nur `_v4` ist aktuell (`BandwidthManagerV4`) | `found` (v4), `inferred` (andere veraltet) |
| Leere Maps sind Keys, die der Code schreiben kann | Viele 65-Byte-Dateien sind lazy angelegte Stores; fehlende Keys bedeuten nicht, dass das Feature fehlt | `inferred` |
| Ungeklärte Prefs | `force_wadb_check` wird aus einer unbekannten Prefs-Datei gelesen; die Wirkung der Config-Flags `A00`/`A02`/`A03` im Light-Prefs-Konstruktor wurde nicht verfolgt | `unknown` |

### 3.6 Pro-Account-Zwilling (`accounts/1013/shared_prefs/`, 158 Dateien)

| Fakt | Detail | Tier |
|---|---|---|
| Überlappung | 155 Namen existieren in beiden Scopes, 106 nur auf Top-Level, 3 nur unter `accounts/1013` | `found` |
| Lesart | Der aktive Account bei der Erfassung war der primäre, daher ist das Top-Level „Primär-Scope + global + System-Route“; die meisten reinen Root-Namen erklären sich am besten damit, dass „Account 1013 das Feature nie genutzt hat“ | `inferred` |
| Zwillingsabdeckung | Von den 14 `acs_token_*`-Dateien hat nur `acs_token_WA_StatusMusic.xml` einen Account-Zwilling; Zwillingsgrößen pro Datei stehen im Research archive | `found` |
| `no_backup` | `accounts/1013/no_backup/` enthält nur `com.google.android.gms.appid-no-backup` (0 B) | `found` |
| Account-übergreifende Reader | `multi_account_metadata.xml` und `startup_prefs.xml` (Key-Namen `registration_state`, `push_name`, `self_user_name`) eines inaktiven Accounts werden gelesen, ohne zu ihm zu wechseln | `found` |

---

## 4. `databases/`

### 4.1 Inventar

Alle über App-Helper mit WAL an geöffnet (`X/0h0`, `X/0h1` „SchemaApiSQLiteOpenHelper“ ruft `setWriteAheadLoggingEnabled(true)` auf), sofern nicht anders vermerkt. „acct“ = eine Kopie existiert in `accounts/<id>/databases/`.

| Datenbank | Scope | `user_version` | Rolle | Helper (49.6) | Klasse | Tier |
|---|---|---:|---|---|---|---|
| `msgstore.db` | acct | 1 | Nachrichten, Chats, Gruppen, Calls, Payments, Channels (4.2) | `X/0GH` | `content` | `found` |
| `wa.db` | acct | 95 | Kontakte, Blocklisten, Business-/Bot-Profile, Props (4.3) | `X.0le` | `identifier` | `found` |
| `axolotl.db` | acct | 40 | Signal-/PQ-Status: Identities, Prekeys, Kyber-Prekeys, Sessions, Sender Keys, Queues eingehender Stanzas | `X/FX8`, `X/0h2` | `secret` | `found` |
| `sync.db` | acct | 54 | App-State-Sync-Collections und -Mutations, ausstehende Mutations, History-Sync-Status, Peer-Messages, Media-Re-Upload-Fehler | `X/26g` | `secret`-nah | `found` |
| `status.db` | acct | 2 | Status-Store (Stories), getrennt von msgstore | `X/1rX` | `content` | `found` |
| `stickers.db` | acct | 53 | Installierte/herunterladbare/Drittanbieter-Packs, Recents, Avatar-Sticker-Suche, Sticker-Sounds | `X/6IL` | `identifier` | `found` |
| `media.db` | acct | 29 | Media-Job-Statistiken, Express-Path-Download-Status, Draft-Voice-Note-Flags, Shared-Media-ID-Map, Suchverlauf | `X/0na` | `identifier` | `found` |
| `events.db` | acct | 20 | Events-Cache (kalenderartig, RSVP); wird bei Up-/Downgrade verworfen und neu angelegt | `X/6IK` | `identifier` | `found` |
| `location.db` | acct | 2 | Status des Live-Location-Sharings (`location_sharer`, `location_cache`, `location_key_distribution`) | `X/6IJ` | `identifier` | `found` |
| `payments.db` | acct | 5 | Payments-Cache (`methods`, `contacts`, `tmp_transactions`, `receipts`) | `X/6IM` | `identifier` | `found` |
| `qp_payload.db` | acct | 1 | Quick-Promotions-Payloads (`quick_promotion_payload`) | `X/6IC` | `config` | `found` |
| `chatsettings.db` | acct | 1 | Aussehen-/Benachrichtigungs-Einstellungen pro Chat (`settings` und 3 weitere Tabellen) | `X/0ha`, Store `X/0hK` | `identifier` | `found` |
| `commerce.db` | acct | 1 | Käuferseitiger Business-Warenkorb und angewandte Promotions (5 Tabellen) | `X/6IA`, `X/LZM` | `identifier` | `found` |
| `companion_devices.db` | acct | Code-Konstante 27 | Liste verknüpfter Geräte, Capabilities, History-Sync-Limits (4 Tabellen) | `X/1RR`, `X/6IN` | `identifier` | `found` |
| `daily_metrics.db` | acct | 9 | Einmal-täglich-Analytics-Akkumulatoren (13 Tabellen; 14 in der Account-Kopie, zusätzlich `updates_tab_daily`) | `X/6IE` | `telemetry` | `found` |
| `_jobqueue-WhatsAppJobManager` | acct | 1 | Persistente Job-Queue (`queue(_id, item, encrypted)`), Rollback-Journal, nicht WAL | `X/Evu`, `X/Exv` | `content` | `found` |
| `backup.db` | global | 0 (Header; Version in `backup_props`) | Inventar des Cloud-Backups und Buchführung des Media-Offloads (Vault) (`backups`, `local_files`, `remote_files`, `offloaded_media`) | `X/26h` | `config` | `found` |
| `account_switcher.db` | global | 4 | Benachrichtigungs-Mailbox inaktiver Accounts (`notifications`, `props`) | Multi-Account-Benachrichtigungsklassen | `identifier` | `found` |
| `emojidictionary.db` | global | 1 | Emoji-Keyword-Suchindex (`emoji_search_tag`) | `X/6I4`, `X/7RA` | `none` | `found` |
| `com.google.android.datatransport.events` | global | 5 | Offline-Event-Puffer des Google-Transport-SDK (ML Kit, FCM-Logging, `GDT_CLIENT_METRICS`), Rollback-Journal | Google-SDK (`X/02Y`, `X/031`) | `telemetry` | `found` |
| `no_backup/androidx.work.workdb` | pro acct (Pfad-Eigenheit) | 23 | WorkManager-Job-DB (`WorkSpec`, `WorkTag`, `WorkName`, `Dependency`...) | AndroidX Room | `config` | `found` |

### 4.2 `msgstore.db`-Container

| Fakt | Detail | Tier |
|---|---|---|
| Format | Unverschlüsseltes SQLite 3, UTF-8, `page_size` 4096, `auto_vacuum` 1 (wer es setzt: `unknown`), `application_id` 0; der Code behandelt eine verschlüsselt wirkende Datei als Fehler | `found` |
| Journal | WAL (`-wal`, `-shm`); der WAL-Modus kommt vom Plattform-Default von `SQLiteOpenHelper` (kein expliziter Aufruf), `inferred`; Legacy-`-journal` wird nur fürs Aufräumen behandelt | `found` / `inferred` |
| Open-Pragmas | `synchronous=NORMAL`, `cache_size=<n>`, `secure_delete=1` | `found` |
| Schema-Versionierung | `user_version` 1, nie für Migration genutzt; `onUpgrade` loggt und ruft `onCreate` | `found` |
| Migration | Deklarativ und idempotent: 445 Schema-Modul-Klassen (`X/0LV`: Tabellen, Indizes, Trigger) gleichen bei jedem Öffnen ab; fehlende Spalten per `ALTER TABLE ADD`, NOT NULL ohne Default wird abgelehnt; ein Props-Key hält einen Schema-Hash | `found` |
| Schema-Größe | 333 `sqlite_master`-Tabellen (332 User + `sqlite_sequence`), 279 Indizes, 445 Trigger, 4 Views (`available_message_view`, `chat_view`, `deleted_messages_view`, `deleted_messages_ids_view`) | `found` |
| Keine Foreign Keys | Aufräumen durch `BEFORE DELETE`-Trigger mit Namen `<parent>_bd_for_<child>_trigger` (147 auf `message`, 29 auf `chat`) | `found` |
| Backup-Journal | 36 Tabellen tragen `<table>_insert\|update\|delete_for_backup_changes_trigger`, die (`operation`, `table_name`, `table_row_id`) an `backup_changes` anhängen; das inkrementelle Backup exportiert geänderte Zeilen | `found` |
| Integrität/Reparatur | `X/0Fl` (`msgstore-manager/checkhealth`, Quarantäne, `deleted-corrupt-db`), `X/0FE` (`MessageStoreLifecycleManager`) | `found` |
| Sensitivität | Klartext-Nachrichtentext, Kontaktgraph, Media-Keys, `feature_key_store`, Klartext-FTS-Kopie: die ganze Datei ist `secret` | `found` |

Tabellenfamilien (das Research archive dokumentiert 166 + 167 = 333 Tabellen in zwei Hälften; die Familienzahlen unten stammen aus der zweiten Hälfte; nur Namen, Detail pro Tabelle steht im Research archive):

| Familie | Beispiele |
|---|---|
| Address Book und Identität | `jid`, `jid_map` (PN zu LID), `jid_user_metadata`, `lid_display_name`, `lid_chat_state`, `lid_pn_learn_state` |
| Chats, Entwürfe, Labels | `chat`, Statustabellen pro Chat, Entwürfe, Labels/Listen |
| Business | Agents, Abwesenheitsnachrichten, Keywords, Interop-Tabellen |
| Nachrichtenkern und Nebentabellen | `message` und Pro-Nachricht-Satelliten, Disappearing-Mode- und Privacy-Nachrichten, typisierte Payloads (Location, Events, Commerce, Einladungen, Calls) |
| Medien | `message_media`, Thumbnails, Medien-Metadaten (5 Tabellen) |
| Add-ons | Reactions, Votes, Pins, Receipts (8 Receipt-/Device-Tabellen) |
| Gruppen und Sender-Key-Status | Gruppentabellen, Sender-Key-Buchführung |
| Calls und Meta AI/Bots | Call-Logs, Bot-/KI-Tabellen (TEE/Private AI und Threads: 7) |
| Payments und Splits | 14 Tabellen (Payment-Nachrichten, `pay_transaction`, Splits) |
| Polls | 10 Tabellen |
| Zitierte (Antwort-)Nachrichten | 18 Tabellen |
| Systemnachrichten | 34 Tabellen (`message_system*`) |
| Payload-Erweiterungen | 31 Tabellen (Text, Templates, interaktiv, Kontakte, Sticker) |
| Newsletter (Channels) | 12 Tabellen |
| Status | 9 Tabellen |
| Volltextsuche | FTS4-Tabellen und Shadow-Tabellen |
| Backup-Journal und Infrastruktur | `backup_changes`, 2 Infrastruktur-Tabellen |

Rund 40 Einträge in den Unresolved-Listen der msgstore-Dokumente haben keine per Literalnamen gefundene Store-Klasse (Rolle nur aus Spalten, `inferred`), z. B. `chat_future_proof_signal`, `broadcast_chat_details`, `agent_chat_assignment`, `agent_devices`, `away_messages`, `keywords`, `message_invoice`, `invoice_transactions`, `call_unknown_caller`, `ai_agentic_metadata`.

### 4.3 `wa.db`-Container

| Fakt | Detail | Tier |
|---|---|---|
| Form | `user_version` 95, `page_size` 4096, WAL; 108 Tabellen (94 reguläre + 12 FTS4-Interna + `android_metadata` + `sqlite_sequence`), 115 Indizes, 26 Trigger; 27 Tabellen nutzen AUTOINCREMENT | `found` |
| Opener | `X.0le` (`WaDatabaseHelper`, „contacts database“), Versionsliteral 95; `onDowngrade` ruft `onCreate` | `found` |
| Schema | Deklarativ: Registrar-Klassen pro Tabelle (546 über alle App-DBs) speisen ein Schema-Modell, das von `X.0e9` abgeglichen wird. Fingerprint-Zeile `wa_props.wa_db_schema_version` = `ConsumerBeta-<32 hex>` (APK-Konstante); eine Abweichung löst einen vollständigen Abgleich in einer Transaktion aus | `found` |
| Erzwungene Prüfung | Boolean `force_wadb_check` (Prefs-Datei unbekannt) erzwingt den Abgleich | `found` (Key), `unknown` (Datei) |
| Legacy-Upgrade | `onUpgrade`-Switch (3..94) verwirft größtenteils abgeleitete Tabellen: wa.db gilt als wiederaufbaubar | `found` |
| Korruption | `onCorruption` löscht über den DB-Removal-Coordinator und legt neu an; Kontakte werden per Contact Sync neu aufgebaut | `found` |
| Trigger | Weiche Foreign Keys über JID-Strings (keine deklarierten FKs): BEFORE DELETE auf `wa_contacts` kaskadiert auf Business-Profile-, Group-Admin-, Trust-Signal- und FTS-Zeilen; BEFORE UPDATE bei `jid`-Änderung re-keyt `wa_biz_profiles`, `wa_coex_properties`, `wa_org_contacts` (PN-zu-LID-Pfad) | `found` |
| Backup | `WaDatabaseBackupProducer` (`X.KQL`) kopiert nur `group_membership_approval_requests`, `group_membership_form_submissions`, `wa_trusted_contacts`, `wa_trusted_contacts_send` in eine separate `wa-backup.db` (Staging-Ort `unknown`; nicht im Pull vorhanden) | `found` / `unknown` |
| `wa_props` | Generischer Key/Value-Store: Schema-Fingerprint, Address-Book-Checkpoint (`ab_table_*`), LID-Migrations-Flags, Einmal-Cleanup-Flags, `canonical::`- und `tee::`-Keys (TEE-ACS-Token-Cache, Relay-Präferenz, signierte OHTTP-Config-JSON), `read_self_watermark_last_sent_sts::<chat jid>`, Caches für Speichernutzung und Backup-Größe, `media_daily::`-Keys, Snapshot-Zähler der Integrity-Inbox | `found` |

Tabellengruppen (nur Namen):

| Gruppe | Tabellen |
|---|---|
| Kontaktkern | `wa_contacts`, `wa_address_book`, `system_contacts_version_table`, `wa_contacts_pending_operations`, `wa_contacts_created_within_wa`, `wa_contact_details`, `wa_contact_server_signals`, `wa_contact_refresh_pending`, `wa_contact_refresh_patch_log`, `wa_contacts_fts`, `wa_vnames`, `wa_vnames_localized` |
| Privacy- und Blocklisten | `wa_block_list`, `wa_block_list_interop`, `wa_about_block_list`, `wa_cover_photo_block_list`, `wa_last_seen_block_list`, `wa_pix_block_list`, `wa_profile_links_deny_list`, `wa_profile_photo_block_list`, `wa_group_add_allow_list`, `wa_status_view_allow_list`, `wa_stickers_allow_list`, `wa_pn_sharing_list` |
| Gruppen und Communities | `wa_group_admin_settings`, `wa_group_descriptions`, `group_membership_count`, `group_relationship`, `subgroup_info`, `community_settings`, `member_suggested_groups_v2`, `group_membership_*` (approval, form), `group_non_wa_invites`, `group_suspension_appeal`, `recently_accepted_deeplink_invites` |
| Trust und Entry Points | `wa_trusted_contacts`, `wa_trusted_contacts_send`, `wa_last_entry_point`, `wa_logging_entry_point`, `start_chat_trust_signals`, `wa_coex_properties`, `dismissed_chat`, `mm_notification_impression`, `dismissed_contacts` |
| Verbindungsanfragen (app-übergreifend) | `inbound_connection_requests`, `outbound_connection_requests`, `dismissed_connection_requests`, `foa_crosspost` |
| Business und Bots | `wa_biz_profiles` (+ Kindtabellen), `wa_biz_brand_id_list`, `wa_biz_integrity_signals`, `wa_biz_integrity_chat_settings`, `wa_bot_profiles`, `wa_bot_commands`, `meta_ai_memory`, `wa_orgs`, `wa_work_public_contact_info`, `wa_subscriptions`, `wa_cover_photos`, `profile_links` |
| Status, Ranking, ML | `status_ranking`, `status_ranking_global`, `status_prefetch_info`, `wa_chat_ranking_scores`, `wa_ml_models`, `integrity_inbox_snapshot` |
| Speicher-Monitoring | `wa_storage_monitoring_jobs`, `wa_storage_monitoring_data`, `wa_contact_storage_usage` |
| Config und Sonstiges | `wa_props`, `wa_newsletter_props`, `quick_promotion_payload`, `dogfooder_diagnostics_events` |

### 4.4 Gemeinsame Mechanik der kleineren Datenbanken

| Mechanismus | Detail | Tier |
|---|---|---|
| Schema-API-Helper | `X/0h1` („SchemaApiSQLiteOpenHelper“) deklariert Tabellen, Indizes, Trigger; eine `props`-Key/Value-Tabelle pro DB hält einen Schema-Hash; genutzt von `account_switcher`, `axolotl`, `commerce`, `daily_metrics`, `companion_devices`, `chatsettings` | `found` |
| Inhalt im WAL | Mehrere DBs zeigen eine 4096-B-Hauptdatei und alle Seiten im `-wal` (z. B. `events.db`, `sync.db`, `payments.db`, `companion_devices.db`); die rohe `.db` allein wirkt leer, bis das WAL angewendet wird | `found` |
| WAL-Größenregel | Viele WALs enden bei genau 524,288 B (Android-`journal_size_limit` 512 KiB); 0-Byte-WAL = vollständig gecheckpointet (`commerce`, `stickers`); `-shm` ist immer 32,768 B | `inferred` (Plattformverhalten) |
| Nicht-WAL-DBs | `_jobqueue-WhatsAppJobManager` und die Datatransport-DB nutzen Rollback-Journale (0-Byte-`-journal`-Überrest) | `found` |
| Wiederaufbaubare DBs | `events.db` verwirft bei Versionswechsel alle Tabellen; `wa.db`-Upgrades verwerfen und legen größtenteils neu an; `stickers.db` verwirft und stellt bei Korruption aus dem Backup wieder her (`sticker_picker_restore_from_backup`) | `found` |
| Foreign Keys | Per Trigger emuliert (`status.db`: 22 `status_bd_for_<child>_trigger` von 51); der `media.db`-Helper schaltet Foreign Keys AN | `found` |
| `axolotl.db`-Tabellen | `identities`, `prekeys`, `signed_prekeys`, `kyber_prekeys`, `prekey_uploads`, `sessions`, `sender_keys`, `fast_ratchet_sender_keys`, `message_base_key`, `pq_session_upgrade_device_state`, `chat_stanza_queue`, `unordered_stanza_queue`, `preacks`, `stanza_sts`, dazu generische Tabellen; insgesamt 18 Tabellen; keine Verschlüsselung auf Dateiebene gefunden | `found` |
| `account_switcher.db` | Einzige globale DB neben backup/emoji/datatransport; Tabellen `notifications`, `props` | `found` |
| WorkManager-DB-Pfad-Eigenheit | Die Kopie von Account 1013 liegt unter `accounts/1013/databases/data/user/0/com.whatsapp/accounts/1013/no_backup/androidx.work.workdb`: ein absoluter Pfad wurde vom account-bewussten Path-Resolver neu gerootet | `found` (Pfad), `inferred` (Ursache) |

### 4.5 Nicht-Datenbank-Dateien in `databases/`

| Datei | Rolle | Tier |
|---|---|---|
| `<db>-wal`, `<db>-shm` für 18 DBs | WAL- und WAL-Index-Begleiter | `found` |
| `_jobqueue-WhatsAppJobManager-journal`, `com.google.android.datatransport.events-journal` | 0-Byte-Rollback-Journal-Überreste | `found` |
| `companion_device.db` (0 B, Singular), `signal.db` (0 B) | Kein Literal eines der beiden Namen irgendwo im 49.6-Smali, in Ressourcen oder Assets; in derselben Sekunde ohne Journal/WAL angelegt; die echten Stores sind `companion_devices.db` und `axolotl.db`. Beste Lesart: von Tooling oder einer Probe angelegt, nicht von WhatsApp | Owner `unknown`; Fehlen des Literals `found` |

---

## 5. `files/`

Zwei Roots: `files/` (App-Ebene) und `accounts/<dir_id>/files/` (Account-Ebene). Derselbe Code schreibt je nach Context in eines von beiden. Pro-Account-Kopien von Asset-Verzeichnissen können veraltete Teilmengen sein (mtime = Account-Erstellung), während spätere Abrufe auf die App-Ebene gehen (`inferred`).

### 5.1 Identitäts-, Backup- und Registrierungsstatus (Klasse secret)

| Eintrag | Root / Account | Format | Rolle | Writer / Reader (49.6) | Tier |
|---|---|---|---|---|---|
| `me` | beide, 158 B | Java-serialisiertes `com.whatsapp.Me` (`cc`, `jabber_id`, `lid`, `number`) | Der Identitätsdatensatz des eigenen Accounts; wird bei Logout/Unregister von `removeMe` gelöscht (löscht auch die `self_lid`-Pref) | `X/08E` MeManager (`memanager/setMe`), `X/0Bv` MePersistenceStore | `found` |
| `key` | beide, 158 B | Java-serialisiertes `byte[]` | Legacy-Schlüsseldatei des lokalen Backups (crypt14); von `X/KPm` gewählt, wenn E2EE-Backup aus ist; Writer nicht gefunden | `X/KPm`, `X/LgA` | Reader `found`, Writer `unknown` |
| `rc2` | beide, 69 B | Java-serialisiertes `byte[]`, AES/OFB mit PBKDF2-abgeleitetem Key plus HMAC-SHA1 | Verschlüsselter Registrierungs-/Recovery-Blob (`hasinrc` in der Registrierungsanfrage); bei Registrierungsabschluss gelöscht | `X/00P`, `X/Lso`, `X/MXO`, Reader `X/LlC` | `found`; Bedeutung von `rc` `inferred` |
| `password_data.key` | Root, 177 B | `ObjectOutputStream`: Version-Int, hash[64], salt[64], Iterations-Int | Lokaler Verifier des E2EE-Backup-Passworts (`PasswordData`) | `X/1Sc` (`encb/EncBackupLocalStorage`) | `found` |
| `encrypted_backup.key` | Root, 88 B | Java-serialisiertes `byte[]` mit einem Keystore-gewrappten Blob | Root-Key des verschlüsselten Backups; Klartext-Fallback nur unter API 23; atomares Schreiben mit fsync und Read-back; Geschwisterdatei `vault_backup.key` fehlt | `X/1Sc`, gelesen von `X/KPm`/`X/LgA` | `found`; Blob-Zusammensetzung `inferred` |
| `backup_token`, `foa_backup_token` | beide, 382 B | Java-serialisierter Cache (v1, für Rollback behalten); zudem Protobuf in Google BlockStore, Prefs und `*_v2`-Dateien | Tokens für SMS-loses Auto-Login nach Neuinstallation; das FoA-Token wird per Broadcast einer Meta-Schwester-App geliefert (`com.facebook.GET_FOA_BACKUP_TOKEN`) | `X/Ll4` BackupTokenUtils, `X/KQN` Backup-Agent | `found` |
| `login_failed` | Root, 5 B | `DataOutputStream`: Boolean + Int | Persistiertes Login-failed-Flag und Reason-Code; bei jeder Zustandsänderung überschrieben (alles null = nicht fehlgeschlagen); Klasse `none` | `X/0FT` LoginManager (`loginmanager/failed/save login_failed`) | `found` |
| `invalid_numbers` | beide, 73 B | Java-serialisiertes `HashSet` | Telefonnummern, die der Contact Sync als unbrauchbar fand, damit sie nicht erneut übermittelt werden; wächst mit Syncs, keine Bereinigung gefunden; Klasse `identifier` | `X/25S`, Nutzer `X/21g` ContactSyncRequestExecutor | `found` (Klasse), Semantik `inferred` |

### 5.2 Herunterladbare und serverseitig gelieferte Assets (Klasse `none`)

| Verzeichnis | Inhalt | Writer | Lebenszyklus | Tier |
|---|---|---|---|---|
| `downloadable/` (473 Dateien) | `manifest.json` (`categories.doodle_emoji`-Bundles + `id_hash`, `categories.filter`), `doodle_emoji_<idx>_<hash>/` (je 100 PNGs, `e<NNNN>.png`), `filter_<idhash>/` (5 LUT-artige PNGs), `wallpaper-v3-1/`, `wallpaper-v4/` (nur JPEG-Thumbnails), optional `bloks_pay/` | `X/X77` ManifestManager (Zustandsmaschine `UP_TO_DATE/READ_NEEDED/NO_MANIFEST/MANIFEST_STALE/LOADING_FAILED/LOADING`), `X/X5M` CategoryManager, Wallpaper `X/OIF`/`X/OHm`; URL `https://<host>/wa/static/downloadable` mit `category`, `locale`, `existing_id`, `version`, beantwortet mit einem `idhash`-Header; ZIP-Stream mit Zip-Slip-Prüfungen; lokale Hashes in `com.whatsapp_preferences_light` | In `files/`, also im Backup enthalten und überlebt „Cache leeren“; kein Codepfad gefunden, der überholte `doodle_emoji_*`-/`filter_*`-Verzeichnisse löscht (Cleanup `unknown`) | `found` |
| `privacy_disclosure/<id>/` (252 Dateien, 52 Verzeichnisse) | Bilder (WebP-Bytes mit `.png`-Namen) und je Disclosure-ID ein Lottie-JSON | `X/57H` `DisclosureIconsFetcher`, `X/5Xd` Renderer; Status in `privacy_disclosure_store.xml` | Vollständiger Wipe durch `X/13m.A06()` bei Login-Wechsel / Account-Entfernung; keine Eviction pro Datei | `found` |
| `NetworkResource/` (45 Dateien, `Dynamic/`-Unterstore) | Chat-Transfer-Grafiken, KI-Sticker-Samples, Lottie-Emoji-JSON (`v<k>_<name>_<codepoints>_...`), ttf/webp, Call-Screening-`.m4a` in `Dynamic/` | `X/Nyc` (`NetworkResourceDownloadTask`), `X/NKG` (dynamic); 104 Resource-IDs Enum `X/YJR` | Täglicher Cron löscht Ressourcen aus einer Menge, die in 49.6 leer ist (faktisch keine Eviction); Refetch auf einmal täglich pro ID gedrosselt | `found` |
| `Avatars/` (144 Dateien) | `<jid>.j`-Thumbnails (JPEG, `.j` ist die app-eigene Endung), `me.j`; gekeyt nach `@s.whatsapp.net`, `@newsletter`, `@g.us`, `@lid`, `@bot` | `X/0jY` ContactPhotoHelper (`.tmp`, fsync, rename; LRU-Bitmap-Cache) | Bei Fotowechsel überschrieben, bei Foto-Löschung gelöscht; Dateinamen tragen Telefonnummern/LIDs: Klasse `identifier` hoch | `found` |

### 5.3 Bibliotheken, Modelle, Medien

| Eintrag | Inhalt | Writer / Reader | Lebenszyklus / Hinweise | Klasse | Tier |
|---|---|---|---|---|---|
| `decompressed/` (nur Root, 89 Dateien, 69.7 MB) | `libs.spo/` mit 84 `lib*.so` (aarch64, NDK r25c), `.superpack_version`-Token `<versionName>:<abi>:<apk mtime s>`; `strings_en.spo`-, `strings_de.spo`-Packs | `X/0Cx` (`whatsappassetdecompressor`, libsuperpack `AssetDecompressor`); Reader `WhatsAppLibLoader`, `AbstractAppShellDelegate` | Wird bei Token-Abweichung neu dekomprimiert; andere Locales werden lazy nachgefüllt (ein veraltetes deutsches Pack aus 37.6 wurde gefunden); byte-identisch zu den Ground-Truth-`Libs/` des Native-Libs-Reports | `none` | `found` |
| `ML_MODEL/<model>/<model>_<version>` (51 Dateien Root, 49 Account) | ExecuTorch-`ET12`-Modelle (`wa_bwe_pl_classifier_mobile`, `wa_bwe_undershoot_mobile`, `wa_bwe_hd_target_mobile`, `wa_bwe_quickhd_mobile`, `wa_media_vmos_mobile`, `wa_media_ns_mobile`, `wa_transport_mobile`), ein `DNNw`-Blob (`wa_media_mlow_companion_mobile`), XGBoost-Ranker (`whatsapp_forward_picker_ranker`, `whatsapp_status_ranker`, `whatsapp_status_audience_allow_list_ranker`, `whatsapp_status_prefetch`) | `X/GcW` MLModelManager, `X/Gdt` Cache, `X/GgU` LargeMlModelDownloadManager (BWE, nur WLAN); Runtime `libexecutorch.so` über `WhatsAppDynamicExecuTorchLoader` | Aktualisiert, wenn sich die AB-Prop-Version ändert; alte Versionen bleiben bis `removeModels` oder dem v2-Cron | `low` | `found`; Call-Feature-Zuordnung teils `inferred` |
| `ExoPlayerCacheDir/videocache/` (24 Dateien) | ExoPlayer-`SimpleCache`-Span-Dateien `<id>.null.<stream><a\|v>.-1.<token>.mp4.<pos>.<ts>.v2.exo` | `X/TtA` Video-CacheManager; im Cask-Register `X/Wq2` registriert | Time-to-live-Eviction im Code (`runTimeToLiveCacheEviction`); das Feature hinter den Videos nicht verfolgt | `medium` | `found` / `inferred` |
| `Stickers/` | `<base64 plain hash>.webp`, `<hash>.was` (Zip mit Lottie-JSON, `application/was`), Tray-Icon des eingebauten Packs | `X/0H4`-Pfade, Sticker-Stores; Hash = `plain_file_hash` in `stickers.db` | Tray-Icons werden an einen vom Backup ausgeschlossenen Ort kopiert | `medium` | `found` |
| `ViewOnce/` | `IMG-<8 base36>.jpg` plus `.nomedia` | `X/8cy`-Media-Dir-Tabelle, `X/OII` | App-privat (anders als `WhatsApp Images`); Klasse `high` | `high` | `found` |
| `Wallpapers/` | `received_theme_<theme id>_<message row id>` JPEG ohne Endung | `X/OmJ` (`SharedChatThemeSettingManager`), `X/MpY` | Wird kopiert, wenn ein geteiltes Chat-Theme eintrifft; Legacy-`files/wallpaper.jpg` fehlt | `medium` | `found` |
| Weitere | `StickerAudio/` (`.opus`), `SavedStickerAudio/`, `Gifs/`, `Drafts/`, `Payment Backgrounds/`, `Channels Admin Profile Photos/`, `billpayments/`, `doodle_state/`, `biz_directory/directory_recent_search_history`, `meta_ai_*_list.json.<lang>`, `music_catalog_disk_cache.json`, `me.jpg`, `me_cover_photo.jpg`, `.nomedia`-Marker in `GroupHistory/`, `WhatsApp Images/`, `WhatsApp Video/` | diverse | Inhalts- und Medien-Caches; viele leere Arbeitsverzeichnisse | gemischt | `found` (Layout) |

### 5.4 Log- und Telemetrie-Verzeichnisse

| Eintrag | Inhalt | Writer | Hinweise | Klasse | Tier |
|---|---|---|---|---|---|
| `Logs/` (Root, 3 Dateien, 30 MB) | `whatsapp.log` (Text, Zeilenformat `<ts> LL_<V\|D\|I\|W\|E\|A> <tag> [<tid>:<thread>] <msg>`), tägliche Archive `whatsapp-<date>.<N>.log.gz` | `com.whatsapp.infra.logging.Log` (`X/005`); `.tmp`-Rotations-Scratch | Tägliche Rotation + gzip; das Log-Ende kann Identifier tragen, als sensibel behandeln | `high` | `found` |
| `falco/` | `FFLogger.sql` (SQLite, WAL, `user_version` 18; Tabellen `batch`, `event`, `buffer_event`, `event_config`, `collection_constraint`, `checksum`, `claim`, `upload`), `fflogger_health_counters.bin` (Legacy 2 MiB), `hc_v2/<hex of package name>/fflogger_health_counters.bin` | nativ `libffsingletonmerged.so`; Java `WAFalcoLoggerImpl` legt das Verzeichnis an | `claim`-Zeilen sind `secret`-nah; `event_config` trägt Tausende Pro-Event-Sampling-Zeilen (2869 `wam_`-Namen im Root); Zeilenlöschung nach Upload `inferred` | `medium` | `found` |
| `wam/` (11 Dateien) | `wam-metadata` (`MTD`-Magic), `WAMMetadataPrivateCredential-0`, `WAMMetadataPSIDProfile-0-<n>` (8 Profil-IDs), `wamt-a-0-0-<n>` (64-KiB-Transportpuffer, Magic `WMT`, `<n>` wächst) | `libwhatsapp.so`-WAM-Runtime über `com.whatsapp.wamsys.JniBridge` | Die Private Credential authentifiziert den privaten WAM-Kanal; Feldbedeutungen `unknown` | `medium` | `found` |
| `mobileconfig/` (10 Root, 14 Account) | `<short id>@s.whatsapp.net.data/` mit `<k>.mctable` (Werttabelle, Header `3c f1 01 08`, dann u32-Dateilänge) und `<k>.meta` (Param-IDs, Typen, Defaults), plus Index-/Rate-Limiter-Dateien | `libmobileconfig-jni.so`; Fetcher `X/1ov` | Server-driven Parametertabellen pro User; Interna `unknown` | `medium` | Struktur `found` |

### 5.5 Config-Bootstrap und Bibliotheksstatus

| Eintrag | Rolle | Tier |
|---|---|---|
| `lacrima/experiments.bin` (Magic `LEXP`, Version 1, typisierte Einträge, abschließendes CRC), `experiments.bin.lock`, `lacrima_boot_count` | Crash-sicherer Experiment-Snapshot, der vor dem AB-Prop-/MobileConfig-Stack gelesen wird, plus ein Boot-Zähler zur Erkennung von Crash-Loops; atomares Schreiben über `.tmp` (`X/07G`, `X/07E`) | `found` |
| `GkBootstrap/mc_ratelimit_api2` (4 B), `MNSResolverCache/dns` (`MNSD`-Magic), `http/historical/vps_network_info_store`, `app_state/1` (2048 B) | Rate-Limit-Marker für den Mobile-Config-Fetch (30-Tage-Intervall mit Jitter, `X/Tvx`, `X/083`); DNS-Cache des Meta Network Stack (nativer Writer, Record-Layout `unknown`); zeilenbasierte Netzwerkqualitäts-Historie für den Video-Player (`id=,bw=,ttfb=,ts=,bwt=`); UI-Navigations-Tombstone-Ring jüngster Lifecycle-Events, vom nächsten Crash-/ANR-Report gelesen (`X/0Bq`) | `found` |
| `cldr_strings_<N>.pack`, `strings_de_<N>.pack` (je APK-mtime ein neues Pack, alte werden nicht gelöscht), `dynamic_string_bundle.langpack`, `dynamic_string_bundle.adopted.langpack`, `statistics.json` (Nachrichten-/Medienzähler), `network_statistics.json` (`rx_data`, `tx_data`) | Lokalisierungs-Packs, Dynamic-String-Bundles, die Netzwerknutzungs-Zähler der Einstellungen (vom User zurückgesetzt) | `found` |
| `PersistedInstallation.<b64>+<b64>.json`, `generatefid.lock`, `DATA_ServerControlledParametersManager.data.v1.com.whatsapp`, `SavedClientParameters.data.cs`, `_m_t`, `phenotype_storage_info/shared/storage-info.pb`, `ShortcutInfoCompatSaver_share_targets/` | Firebase Installations, GMS-/Phenotype- und AndroidX-Shortcut-Status (keine WhatsApp-Logik) | `found` |
| `accounts/1013/files/.Shared/<b64>.tmp.chck` (2 x 0 B), `.trash/<uuid>/` (2 leere Verzeichnisse), `uj_files/`, `hatch_device_node_sync/`, `wa_canary/`, `migration/export/` | Temp-/Lock-Dateien und leere Arbeitsverzeichnisse, lazy angelegt | `inferred` (Rollen) |
| `files/shared_prefs/` | Geräteglobale Prefs (3.1) | `found` |

### 5.6 `mobileconfig` und statische Parameter-Maps

| Punkt | Detail | Tier |
|---|---|---|
| `assets/params_map_v4_u1/u2/u4/u6.txt` | Kein Text, nicht verschlüsselt: Little-Endian-Binärtabellen, 30-Byte-Header (`v4`-Magic, `0x7fff`-Magic-Check, Versions-Key, Anzahl N, Hash-Länge + ASCII-Hash), dann N x 8-Byte-Einträge (`param_id` 9 Bits, Value-Type-Bits, Offsets). Suffix = Shard nach Wertbreite (1, 2, 4, 6 Bytes). Statischer Layout-Index, den `libmobileconfig-jni` konsumiert; sie halten Layout, keine Default-Werte | `found` (Layout), `inferred` (Feldsemantik) |
| Zahlen bei 2.26.41.6 | `u1` 575, `u2` 20,844, `u4` 72, `u6` 35 Einträge | `found` |
| Bezug zum Data Root | Die obigen `mobileconfig/`-Tabellen pro User halten die server-zugewiesenen Werte; die APK-Maps halten das Slot-Layout | `inferred` |

(Vollständige AB-Prop- und MobileConfig-Semantik: `WA_AB_PROPS.md`.)

---

## 6. `cache/` und `accounts/<id>/cache/`

Das globale `cache/` (284 Dateien, 43 Top-Level-Einträge) ist `getCacheDir()`; der Account-Cache ist `accounts/<id>/cache` (31 Einträge). Welchen ein Writer nutzt, entscheidet der Context, der ihm übergeben wurde; account-bewusst per Design: Pathfinder (Log „refusing shared-cache fallback to preserve account isolation“) und der Bloks-Stash.

| Verzeichnis | Root | Writer / Rolle (49.6) | Klasse | Tier |
|---|---|---|---|---|
| `.facebook_cache` | G | DiskLruCache des Facebook-Maps-SDK für Kacheln (`X/K2d`) | `identifier` (grober Standort) | `found` |
| `qpl/` (`qpl_<version>_<i>.txt`) | G, A | `X/0C3` `QplFSWriter`; JSON-Lines-QPL-Traces mit Header (`app_version`, `app_build_number`); ein Satz pro installiertem Build; Annotation-Key-Familien umfassen GraphQL/MEX-Timing (`operation_name`, `doc_id`, `client_doc_id`, `cache_hit`, `status_code`) | `identifier` | `found` |
| `voip/` | G | Nativer VoIP-Verlaufsstore: erste Zeile = dezimales CRC-32 des Rests, dann `WA_STORAGE_ROOT_NODE`-JSON (`kCallingHistory*RecordType`, `wa_voip_history.json`) | `identifier` | `found` |
| `LARGE_ML_MODEL/`, `ML_MODEL/` | G, A | ML-Modelle für Call-Bandbreite (ExecuTorch `ET12`), temporäres Download-Verzeichnis | `none` | `found` |
| `tigon_http_client/`, `tigon_cache/` | G (A für das erste) | Persistenter Status von Tigon (Meta-HTTP/QUIC-Client in `libwhatsappmerged.so`): `dns`, `mvfst_resumption_fizz`, `secure_tcp_resumption` (Magic `MNSD`); `tigon_cache` gehört zu `TeeTigonHttpClient` (TEE-/OHTTP-Relays) | `secret` (Resumption-Tickets) | `found` |
| `thumb_decoded_cache` | G, A | `ThumbDiskCache` (`X/QVS`, 50 MiB) | `identifier` | `found` |
| `Profile Pictures` | G, A | Profilfoto-Helper `X/0jY` | `identifier` | `found` |
| `event_cover_images`, `events` | G | Event-Titelbilder (16-MiB-DiskLruCache), Preset-Cover-JSON | `none` | `found` |
| `interop_image_cache`, `privacy_disclosure_image_cache` | A | Image-Loader-DiskLruCaches (8 MiB) | `identifier` / `none` | `found` |
| `bk_cache_dir`, `bloks_entrypoints_shared_templates_session_scoped` | G, A | Bloks-Disk-Caches (`X/BWc`, `X/Wfy`) | `none` | `found` |
| `crash_upload`, `minidumps`, `account_report`, `export_*` (6), `flows_responses`, `avatar-temporary`, `mlkit_docscan_ui_client`, `hatch_workspace_thumbs`, `Places` | G, A | Staging-Verzeichnisse (Crash-Reports, Minidumps über Lacrima, GDPR/Export, Flows-Antworten, Doc-Scan-Ergebnisse); im Ruhezustand meist leer | `identifier` | `found` / `inferred` |
| `SSLSessionCache` | G, A | `android.net.SSLSessionCache`-Verzeichnis | `secret`, wenn befüllt | `found` |
| `ai_presets_thumbnails`, `lottie_network_cache`, `sticker_outlines`, `sticker_sound`, `stickers_cache`, `music_album_artwork`, `music_media`, `ar_effects_cache`, `pathfinder`, `simple_db_migration`, `com.google.android.gms.maps.volley` | G / A | Preset-/Lottie-/Sticker-/Musik-/AR-Caches, Pathfinder-Unsampling-Config, SimpleDbMigration-Dateispeicher, GMS-Maps-Kachel-Cache | `none`/`identifier` | `found` / `inferred` (Writer der AI-Presets nicht gefunden) |
| `data/user/0/com.whatsapp/...` | G, A | Room-`ProcessLock`-Datei für die WorkManager-DB | `none` | `found` |
| `Crash Reports/ANR Variations`, `WebView/` | G | Chromium-WebView-Artefakte (Variations-Liste, HTTP-Cache) | `identifier` | `inferred` |

Datei-Sharing-Allowlist: Der Pfad-Provider `X/0H4` liefert ein `HashSet<File>` von Verzeichnissen (cache: `export_chats`, `export_chat_folder`, `export_gdpr`, `export_personal_dyi`, `export_business_dyi`, `export_business_activity`, `flows_responses`, `account_report`, `avatar-temporary`, `stickers_cache`, `music_album_artwork`, `mlkit_docscan_ui_client`; files: `Gifs` und weitere); `X/1gq` baut eine Allowlist von Canonical-Path-Präfixen (`externalfilevalidator/initializing allowlist lazily`). Sie steuert, welche app-privaten Verzeichnisse über FileProvider/Intents freigegeben werden dürfen, nicht die Eviction (`found`).

Eviction allgemein: Das OS darf jedes Cache-Verzeichnis löschen; App-Caches sind `libcore.io.DiskLruCache`-Instanzen mit hartem Größenlimit oder explizitem Purge-Code (`inferred` aus Plattformverhalten plus Code pro Cache).

---

## 7. Kleine Top-Level-Verzeichnisse

| Verzeichnis | Dateien | Inhalt und Rolle | Owner (49.6) | Klasse | Tier |
|---|---:|---|---|---|---|
| `app_account_switching/` | 2 | Siehe 2.3 | WhatsApp (`X/19a`, `X/06A`) | `identifier` | `found` |
| `app_light_prefs/com.whatsapp/` | 4 | Binärer Meta-LightSharedPreferences-Store (kein XML): `01`-Versionsbyte, 4-Byte-BE-Eintragszahl, pro Eintrag ein Typbyte (`02` long, `00` boolean), längenpräfixierter Key. Dateien `AppModules::InitialInstallRequestTs-1`, `AppModules::InstallLatency-1`, `AppModules::PrevDownload`, `AppModules::Uninstall`; Geschwister-Keys `InitialPrefetchTime`/`LastPrefetchTime` existieren im Code, aber nicht auf Disk | Voltron-Modul-Installer (`X/0mU`, `OxygenScheduledInstallerJobService`) | `low` | Namen/Writer `found`, Layout `inferred` |
| `app_qpl/` | 5 | `qpl_sampling_config_v2.<sha256 hex>`: Java-Serialisierungs-Stream mit einer HyperThrift-`SetQPLConfigDirective` samt Versions-Int; Sampling-Config für QPL/Falco | Meta-Infra (`X/X02`) | `low`-`medium` | `found`; Inhalt nicht dekodiert |
| `app_webview/` | ca. 40 | Chromium-Profil des Android-System-WebView: `last-exit-info`, `pref_store`, `webview_data.lock`, `Default/` (`Preferences` mit `aw_client_hints_cached_per_origin_map` für den Flows-Origin, `Cookies`-SQLite, `IndexedDB`, `Local Storage`, `Session Storage`, `Shared Dictionary`, `WebStorage/QuotaManager`, `shared_proto_db`, `blob_storage`) | Android WebView, gesteuert von WhatsApp-WebView-Activities (kein eingebettetes Chromium) | `medium` | Layout `found`, Rollen `inferred` |
| `lib-assets/` | 3 | Buchführung des SoLoader-Unpacking-Stores: `dso_lock` (0 B), `dso_state` (1 Byte, `01` = clean), `dso_deps` (220 B Fingerprint des installierten `base.apk`-Pfads plus Quellname `lib-assets`) | `X/PLO`, `X/PLN` (`fb-UnpackingSoSource`) | `low` | `found`; `dso_deps`-Felder `inferred` |
| `modules/` | 1 + 2 Verz. | Voltron-Dynamic-Feature-Store: `usage_log` (CSV pro Modul: `first_request_ver`, `last_fg_ver`, `first_entry_time`, `last_fg_result`), Sprachpaket-Splits `i18n_<locale>_<64 hex>/lib-compressed/arm64-v8a/1/` (der Code listet außerdem `npu_sr_qnn*`- und Proxy-Module) | `X/0mR`, `X/Pni`, `X/0FN` | `low` | `found` |
| `no_backup/` | 4 | `androidx.work.workdb` (+ `-wal`, `-shm`), `com.google.android.gms.appid-no-backup` (0-B-Marker: Restore-from-Backup-Erkennung für den Instance-ID-Store) | AndroidX WorkManager, Firebase/GMS (`X/05C`) | `medium` | `found` |
| `code_cache/` | 0 | Code-Cache des Android-Frameworks | Android OS | `none` | `found` |
| `app_textures/` | 0 | Chromium-Thumbnail-/Textur-Verzeichnis, angelegt, wenn WebView erstmals läuft | Chromium (außerhalb des APK) | `none` | `inferred` |
| `app_/testdata/map_cache.key` | 1 (48 B) | Opake Binärdatei mit schlüsselartigem Namen; keine Klasse im 49.6-Smali, in Assets oder Libs nennt sie | Owner `unknown` (siehe 10) | als `secret` behandeln | `unknown` |

---

## 8. Lebenszyklus-Zusammenfassung

| Ereignis | Wirkung auf den Data Root | Tier |
|---|---|---|
| Installation / Update | `files/decompressed/` wird bei `.superpack_version`-Abweichung neu befüllt; `startup_prefs` führt die Schema-Migration aus und setzt `run_on_connect_tasks_for_version_change`; DB-Helper gleichen Schemata bei jedem Öffnen ab; `critical_event_client_prefs` wird beim Upgrade geleert | `found` |
| Android „Cache leeren“ | Entfernt `cache/`; `files/` (einschließlich `downloadable`, `Avatars`, `Logs`) überlebt | `found` (Layout), `inferred` (OS-Verhalten) |
| Android „Daten löschen“ / Deinstallation | Entfernt alles inkl. `files/downloadable`, WebView-Profil, `no_backup/` | `inferred` (Plattform) |
| Backup / Gerätetransfer | `no_backup/` ausgeschlossen; `files/` enthalten, sofern nicht ausgeschlossen; Tray-Icons werden an einen vom Backup ausgeschlossenen Ort kopiert; `wa.db` nur teilweise gesichert (4 Tabellen, 4.3) | `found` / `inferred` |
| Logout / Unregister | `removeMe` löscht `me` und die `self_lid`-Pref; `rc2` wird bei Registrierungsabschluss gelöscht; das Löschen der Verzeichnisse des Default-Accounts verschont `account_switcher.db`, sekundäre Accounts werden unter `accounts/` gelöscht; vollständige Wipe-Regeln: `WA_LOCAL_STORAGE.md` Abschnitt 11 | `found` |
| Account hinzufügen | Neuer `accounts/<dir_id>/`-Baum mit eigenen `databases/ files/ cache/ no_backup/ shared_prefs/`; `current_max_multi_account_unique_dir_id` wird erhöht und nie wiederverwendet | `found` |

---

## 9. Wichtige Unterscheidungen

| Nicht verwechseln | Unterscheidung |
|---|---|
| `ab-props.xml` vs `wa_props`-`ab_table_*`-Zeilen | AB Props liegen in der Prefs-Datei; `ab_table_*` ist der Checkpoint für den Address-Book-Rebuild |
| `companion_devices.db` vs `companion_device.db` | Die Plural-Datei ist der echte Linked-Device-Store; die 0-Byte-Singular-Datei wird von keinem WhatsApp-Code in 49.6 referenziert |
| `axolotl.db` vs `signal.db` | `axolotl.db` ist der Signal-/PQ-Store; `signal.db` (0 B) hat keine Code-Referenz |
| `app_light_prefs/` vs `shared_prefs/` | Ersteres ist ein binärer Meta-Key/Value-Store für Voltron-Buchführung; Letzteres ist XML im Android-Format, auch wenn es von `LightSharedPreferences` geschrieben wird |
| `files/Avatars/*.j` vs Avatar-Sticker | `Avatars/` ist ein Thumbnail-Cache für Kontakt-/Gruppen-/Channel-Fotos, nicht das 3D-Avatar-Feature |
| `msgstore.db` vs `status.db` | Status-Posts haben eigene Datenbank und eigenen Helper |
| `downloadable/` vs `app_modules.json` „downloadable“ | Das Verzeichnis ist der Downloader für statische Assets; das andere Wort sind Play-Feature-Module-Metadaten |
| `files/` vs `cache/` | `files/` überlebt „Cache leeren“ und ist Teil des Backups, sofern nicht ausgeschlossen |
| WhatsApp-Prefs vs Mod-Prefs | Von einem Xposed-Mod in den Data Root geschriebene Dateien sind kein WhatsApp-Status (Abschnitt 10) |

---

## 10. Fremde und ungeklärte Artefakte

| Artefakt | Befund | Tier |
|---|---|---|
| Fußabdruck-Dateien von WAEnhancer / WPPEnhacer (Xposed/LSPosed, `com.wmods.wppenhacer`) | Nicht Teil von WhatsApp. Laut Mod-Notiz des Research archive: `shared_prefs/WaGlobal.xml` (Mod-Einstellungen), `UnobfuscatorCache.xml`, `UnobfuscatorCacheStrings.xml`, `files/wae_stanzas.txt` (Stanza-Log), `databases/com_waenhancer_message_history.db`, `databases/MessageHistory.db` (Anti-Revoke-Stores). Sie tauchen nur in einer früheren, separaten `wa-data-root`-Test-Erfassung auf | dort `found` |
| `shared_prefs/sender_key_bucketing_rollback.xml` | In der Mod-Fußabdruck-Liste jener Erfassung geführt, im Research archive aber korrigiert: Das Experiment hat Stock-Code (`SenderKeyBucketingRollback`), und die Datei-/Key-Namen werden nicht per Literal referenziert, daher ist ungeklärt, ob vom Mod gesetzt oder von Stock geschrieben | `unknown` |
| Vorliegender Pull (2.26.49.6) | Keines von `WaGlobal`, `Unobfuscator*`, `sender_key_bucketing_rollback`, `wae_stanzas` existiert. Das Fehlen in einem Dump zeigt nicht, dass der Mod nie installiert war | `found` (Fehlen) |
| `app_/testdata/map_cache.key` (48 B) | Keine WhatsApp-Klasse nennt sie; beste Schlussfolgerung ist ein Test- oder Modding-Tool auf dem Gerät; als Secret behandeln | Owner `unknown`, Mod-Herkunft `inferred` |
| `databases/companion_device.db`, `databases/signal.db` (je 0 B) | Erstellung in derselben Sekunde, kein Literal im APK: Tooling oder Probe, nicht WhatsApp | `inferred` |
| Mod-Detection-Kontext | Siehe `WA_CLIENT_MOD_DETECTION.md`, was ein solcher Mod hookt und welche Identifier in Stock 2.27.2.2 nicht vorkommen | n/a |

---

## 11. Sensitivitätskarte

| Klasse | Wo |
|---|---|
| `secret` | `axolotl.db`, `msgstore.db` (als Ganzes), `keystore.xml`, `acs_*`, `canonical_ent_credentials`, `fb_credentials_prefs`, `com.google.android.gms.appid`, `files/key`, `rc2`, `password_data.key`, `encrypted_backup.key`, `backup_token`, `foa_backup_token`, `cache/tigon_*` und `SSLSessionCache`, `wam/WAMMetadataPrivateCredential-0`, `app_/testdata/map_cache.key` |
| `identifier` | `app_account_switching/accounts`, `files/me`, `files/Avatars/`, `wa.db`, `companion_devices.db`, `chatsettings.db`, CTWA-Prefs pro JID, Thread-ID-Secrets, `qpl/`-Traces |
| `content` | `msgstore.db`, `status.db`, `files/ViewOnce/`, `Logs/`, `_jobqueue-WhatsAppJobManager` |
| `config` / `telemetry` / `none` | AB- und MobileConfig-Stores, Zähler, Downloadable- und Network-Resource-Assets, dekomprimierte Libs, ML-Modelle |

---

## 12. Hinweise / Grenzen

### 12.1 Grenzen

| Grenze | Detail |
|---|---|
| Nur statisch und strukturell | Kein Live-Lauf, kein Traffic-Abfangen, nichts `tested`. Zeilen, Pref-Werte und Secrets wurden nicht gelesen |
| Ein Gerät, ein Zeitpunkt | Upgrade von 2.26.47.5 (laut `cache/qpl`); eine frische Installation oder ein anderer Account-Zustand hat andere Dateimengen. Die serverseitige Bedeutung von Werten wurde nicht untersucht |
| Nur Consumer | Business-(`com.whatsapp.w4b`-)Data-Root nicht erhoben; Dateimengen und Prefs-Familien können abweichen |
| Obfuskierte IDs | Jede `X/...`-ID ist ein 49.6-Locator; die IDs wurden für 2.27.2.2 nicht neu aufgelöst |
| Zahlen | Dateizahlen und Größen stammen aus einem Pull; msgstore-Zeilenzahlen bewusst weggelassen |

### 12.2 Re-Check gegen 2.27.2.2 (Consumer-Smali, eigene Prüfung)

Nur String-Vorkommen (rg über `apktool-base/smali*`): `active_account`, `account_switching`, `ExoPlayerCacheDir`, `privacy_disclosure`, `NetworkResource`, `msgstore.db`, `axolotl.db`, `account_switcher.db`, `decompressed`, `ML_MODEL`, `Avatars`, `backup_token`, `encrypted_backup.key`, `password_data.key`, `ab-props`, `app_light_prefs`, `qpl_sampling_config_v2`, `_jobqueue-`, `startup_prefs`, `com.whatsapp_preferences`, `keystore.xml`, `ViewOnce`, `mobileconfig`, `wa_bwe_pl_classifier`, `params_map_v4`, `chatsettings.db`, `companion_devices.db`, `daily_metrics.db`, `status.db`, `qp_payload.db`, `stickers.db`, `emojidictionary.db`, `sync.db`, `wa.db`, `backup.db`, `commerce.db`, `payments.db`, `events.db`, `location.db`, `media.db` kommen alle vor. `FFLogger.sql` ist ein Native-Lib-String (nicht im Smali; die nativen Strings sind laut `WA_LOCAL_STORAGE.md` Abschnitt 17 identisch). Dies zeigt nur Namenskontinuität.

### 12.3 Unbekannte / unverifizierte Punkte

| # | Punkt | Stand |
|---|---|---|
| 1 | Owner und Herkunft von `app_/testdata/map_cache.key` | `unknown` |
| 2 | Owner von `companion_device.db` und `signal.db` (0 B) | `unknown` (Tooling vermutet) |
| 3 | Writer von `files/key` (crypt14-Schlüssel) | `unknown` |
| 4 | Welche Prefs-Datei `force_wadb_check` hält | `unknown` |
| 5 | Wirkung der `X/07n`-Mengen `A00`/`A01` und der `A02`/`A03`-Flags im Light-Prefs-Konstruktor | `unknown` |
| 6 | Wer `auto_vacuum` 1 auf `msgstore.db` setzt; die WAL-Modus-Quelle ist `inferred` | `unknown` |
| 7 | Staging-Ort von `wa-backup.db` | `unknown` |
| 8 | Cleanup überholter `downloadable/doodle_emoji_*`- und `filter_*`-Verzeichnisse | `unknown` |
| 9 | Bedeutung der 8-stelligen `privacy_disclosure/<id>`-IDs und des 64-Hex-Suffixes von `modules/i18n_*` | `unknown` |
| 10 | Feldlayout der `app_light_prefs`-Werte (Typbytes jenseits von long/boolean), `lib-assets/dso_deps`, Inhalte der `app_qpl`-HyperThrift-Directive | `unknown` / `inferred` |
| 11 | Interna von `mobileconfig/*.mctable` und `.meta`, `wam/`-Dateien und PSID-Expansion | `unknown` |
| 12 | Welcher Context (App vs Account) jedes `files/`-Verzeichnis schreibt; Lesart veralteter Pro-Account-Kopien | `inferred` |
| 13 | Anzahl leerer 65-Byte-Prefs: Die Research archive-Überschrift sagt 16, aber Chunk 3 allein listet 20 | unverifiziert, nicht neu gezählt |
| 14 | `*_bwe_*`-Call-Feature-Zuordnung der ML-Modelle jenseits der Namen | `inferred` |
| 15 | Owner von `cache/ai_presets_thumbnails` und der `Crash Reports`-/`WebView`-Caches | `inferred` |
| 16 | Semantik der Dateien `login_failed`, `invalid_numbers` und der Name der Crash-Recovery-Checkpoint-Datei im Account-Switching | `inferred` / `unknown` |
| 17 | Rund 40 msgstore-Tabellen/-Einträge ohne per Namen gefundene Store-Klasse (Rolle nur aus Spalten) | `inferred` |
| 18 | Ob die Mod-Fußabdruck-Prefs/-DBs (Abschnitt 10) noch zu aktuellen WAEnhancer-Builds passen | nicht geprüft |
| 19 | Unterschiede im Business-(`w4b`-)Data-Root | nicht geprüft |
| 20 | Owner-/Key-Detail pro Datei für Pref-Chunks, die hier nur nach Familie gelistet sind (vollständige Key-Listen pro Datei bleiben im Research archive, rund 180 ungeklärte Einträge über Dokumente hinweg) | nicht neu verifiziert |
