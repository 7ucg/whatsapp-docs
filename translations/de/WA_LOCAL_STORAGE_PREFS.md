<!-- src-sha1: 5176949bb63572f741aea9c499cc8e25ba1eb9cd -->
# WhatsApp Local Storage: Shared Preferences — Full RE Report
**Version:** 2.27.2.2 | **Datum:** 2026-12-31
**Umfang:** Katalog der Android-`shared_prefs/`-XML-Dateien: Factory- und Namensmechanismus, Dateiinventar nach Bereich mit Owner/Writer/Reader und Datenherkunft, Key-Familien und Werttypen der strukturell wichtigen Dateien, sicherheits-/credentialhaltende Prefs (nur Key-Namen), Katalog der AI-ToS-Flags, Drift pro Version 2.26.34.4 bis 2.27.2.2, Dateien von Drittanbietern und Mods, Multi-Account-Layout

---

## 1. Overview

`shared_prefs/*.xml` ist die kleine Key/Value-Schicht des On-Device-Speichers: Android-`SharedPreferences`-XML (`<map>` aus `boolean | int | long | float | string | set`-Einträgen), eine Datei pro Feature-Owner. SQLite-Datenbanken, Backups, `files/` und Caches behandelt [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (dessen Abschnitt 8 ist die kurze Factory- und Key-Tabelle; dieser Report ist der vollständige Katalog und ersetzt ihn für Prefs). Dieser Report ergänzt Dateiinventar, Owner, Datenherkunft und Drift pro Version.

| Thema | Wo |
|-------|-----|
| Factory, Namensgebung, Sondermengen | Abschnitt 2 |
| Evidenzbasis pro Version | Abschnitt 3 |
| Vollständiger Dateikatalog nach Bereich | Abschnitt 4 |
| Key-Familien der Strukturdateien (ab-props, light prefs, startup, syncd, media_conn, ...) | Abschnitt 5 |
| Credential-/Key-haltende Prefs (nur Namen) | Abschnitt 6 |
| Katalog der AI-ToS-Flags | Abschnitt 7 |
| Telemetrie-/Daily-Metric-Prefs | Abschnitt 8 |
| Dateien von Drittanbietern und Mods | Abschnitt 9 |
| Versionsdrift, Multi-Account-Layout | Abschnitte 10-11 |
| Wichtige Unterscheidungen, Hinweise und Grenzen | Abschnitte 12-13 |

Tiers gemäß Research archive-Vertrag: `found` = in einer Prefs-Datei eines Geräte-Datenroots gelesen oder als String-Literal / Call-Site im APK; `inferred` = aus Namen und Ablauf abgeleitet; `unknown` = nicht aufgelöst. Nichts hier ist zur Laufzeit `tested`. Die gesamte Analyse ist statisch (APK-smali/JADX plus Lesezugriffe auf Geräte-Datenroots, die nur Key-Namen betreffen). **Es werden keine Werte wiedergegeben**: keine Telefonnummern, JIDs, Tokens, Key-Bytes, Anzeigenamen, E-Mail-Adressen oder Zeitstempel einzelner Nutzer; nur Key-Namen, Werttypen, Dateinamen und nicht sensible strukturelle Konstanten (Enum-IDs, Sentinels, Protokollparameter-IDs).

Querverweise: AB-Props-Wire-Format [WA_AB_PROPS.md](WA_AB_PROPS.md); App-State-Sync [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md); statische Noise-Keys [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md); OPAQUE / Account-Sicherheit [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md); Client-Integrität / WAFFLE [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md); tctoken-Salt [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md); Media-Route [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md); Username [WA_USERNAME.md](WA_USERNAME.md); Meta AI [WA_META_AI.md](WA_META_AI.md); Hatch/Muse [WA_HATCH_MUSE.md](WA_HATCH_MUSE.md); WAM-Telemetrie [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md); Interop [WA_INTEROP.md](WA_INTEROP.md); Mod-Erkennung [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md).

---

## 2. Mechanism

### 2.1 Factory and naming

| Fakt | Tier | Version |
|------|------|---------|
| Prefs werden über einen Wrapper geöffnet, nicht direkt: `C033100h.A02(ctx, "<name>")` ruft `c00r.A05("<name>")` auf | `found` | 2.26.36.1 |
| Die meisten Owner öffnen die Datei lazy über ein Factory-Lambda (`new C34481Ye(this, <caseNo>)`, der `invoke()`-Case liefert die Prefs); die Klasse, die dieses Feld hält, ist Owner/Manager | `found` | 2.26.36.1 |
| `C00S` (SharedPreferencesFactory, `A04(C00G, name)`) liefert eine eigene Implementierung über `<dataDir>/shared_prefs/<name>.xml` (Dateiwrapper `C052308r`), mit Fallback auf das System-`getSharedPreferences(name, 0)`, wenn das Verzeichnis nicht angelegt werden kann | `found` | 2.26.41.6 |
| Namensmengen mit Sonderbehandlung liegen in `AbstractC051008e` (Flag-Mengen `A02`/`A03`, Scoped-Mengen `A00`/`A01`/`A04`); Semantik der `C00G(boolean,boolean,boolean)`-Flags | `unknown` | 2.26.41.6 |
| Menge `A05` darf nicht von dieser Factory angelegt werden: `multi_account_metadata`, `group_history_usage`, `hatch_group_agent`, `hatch_group_agent_debug`, `smb_token_lockout_cooldown` (Fehlertext: `Pref not allowed to instantiate using SharedPreferencesFactory, use MultiAccountSharedPreferencesFactory`). Fehler-Literal in smali (`X/03g`) und alle fünf Namen weiterhin vorhanden | `found` | 2.26.41.6; Literale in 2.27.2.2 erneut geprüft |
| Hauptdateinamen stammen aus `AbstractC051108f`: `com.whatsapp_preferences`, `com.whatsapp_preferences_light` | `found` | 2.26.41.6 |
| `SharedPreferencesUsageRepository` (`C052508t`) erfasst die Ladezeit pro Prefs-Datei (`load`, `load2`) und überspringt `ab-props`, `ab-props-back-up`, `ab-prechatd-props`, `ab-props-backup`, `dropped_wam_events`, `keystore` (Telemetrie über die Prefs selbst) | `found` | 2.26.41.6 |
| `C09E` (veraltete "Me"/Prefs-God-Class) wrappt `com.whatsapp_preferences_light` (`C1WL` Case 23); die Wrapper `C1DH`, `C56902Wq`, `C0G1` sind Sichten auf diese eine Datei | `found` | 2.26.41.6 |
| Die Standarddatei `com.whatsapp_preferences` ist die einfache Android-Datei; `chatCounts` ist eine separate Datei (`RP5`) | `found` | 2.26.41.6 |
| Manche Namen werden zur Laufzeit gebaut und haben kein einzelnes Literal: `acs_token_` + Servicename (`AcsTokenRepository`), `tos_acceptance_state_` / `tos_last_refresh_timestamp_` + Suffix `20210210`, Namen beim `ab_table`-Rebuild | `found` | 2.26.36.1 / 2.27.2.2 |
| Das On-Disk-Format der Factory-Implementierung (Standard-Android-XML?) zeigt der Factory-Code nicht (nur die Endung); Geräte-Datenroots zeigen Standard-Android-XML | Factory-Code `unknown`; Dateien `found` | 2.26.41.6 / Gerät |

### 2.2 Source tags used in the catalog

| Tag | Bedeutung |
|-----|-----------|
| `WA` | Die Datei gehört WhatsApps eigenem Code |
| `3P` | Drittanbieter-Bibliothek (Google/Firebase/WebView), kein WhatsApp-Code |
| `Meta` | in WhatsApp gebündelte Meta-Shared-Library (`lacrima`) |
| `MOD` | nicht WhatsApp: Artefakt eines Mods im WAEnhancer-Stil (Abschnitt 9.2) |

Vokabular der Datenherkunft in Abschnitt 4: **server** (IQ-/GraphQL-/MEX-Antwort, Config-Push), **user** (Einstellungen/Eingabe), **local** (Zähler, Tagesaggregate, Migrations-Flags), **native** (aus einer `.so` per JNI geschrieben). Die Herkunft ist `found`, wo das Research archive eine Call-Site nennt, sonst `inferred` aus der Rolle des Owners.

---

## 3. Evidence base

| Quelle | Version | Inhalt | Tier |
|--------|---------|--------|------|
| Datenroot des Testaccounts, 190 Dateien | 2.26.34.4 | Dateinamen, Key-Namen, Werttypen von 25 Stichprobendateien | `found` (Gerät) |
| Datenroot des Testaccounts, 193 Dateien | 2.26.36.1 | alle 193 Dateien strukturell gescannt; Owner/Writer/Reader-Trace von 15 sicherheitsrelevanten Dateien von Hand | `found` (Gerät + JADX) |
| Smali/JADX-Key-Name-Literale | 2.26.41.6 | Factory, Key-Tabellen aus Abschnitt 8 von [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) | `found` |
| Literal-Nachprüfung (smali) | 2.26.49.6 | ab-props-sys-Keys, syncd, media_conn, ToS-Enum, OHAI, keystore | `found` |
| Geräte-Strukturabzug (`app-data-root`, Upgrade von 2.26.47.5) | 2.26.49.6 | 261 Top-Level-Dateien, 158 Dateien pro Account; nur Namen | `found` |
| Smali-Literal-Nachprüfung, apktool-Baum der Consumer-App | 2.27.2.2 | alle stabilen Keys unten; Dateianzahlen und Werte nicht lesbar (kein Datenroot) | `found` |
| Stichprobe, apktool-Bäume von Consumer und Business | 2.27.2.2 | Dateinamen-Literale in beiden Builds vorhanden (Abschnitt 10.3) | `found` |

Obfuskierte Klassen-IDs in diesem Report (`C266012a`, `X/0jX`, ...) sind über die Spalte oder den Satz, in dem sie stehen, versionsmarkiert: IDs in den Abschnitten 4 und 6 sind **2.26.36.1**, sofern nicht eine 2.27.2.2-ID mit eigenem Tag angegeben ist. IDs rotieren pro Build und wurden für 2.27.2.2 nicht neu aufgelöst; sie sind nur Fundstellen.

---

## 4. File catalog by area

Owner = Klasse, die die Datei öffnet (IDs aus 2.26.36.1). Die Anzahlen pro Bereich stammen aus dem Inventar von 2.26.36.1 (193 Dateien); das Gerät mit 2.26.49.6 hat 261 Top-Level-Dateien (Abschnitt 10).

### 4.1 Feature flags / experiments

| Datei | Owner (36.1) | Herkunft | Inhalt / Nutzung | Src |
|-------|--------------|----------|------------------|-----|
| `ab-props` | `C048807t` (ABProps) | server (IQ/GraphQL) + statische Defaults | A/B-Wert-Cache, geschlüsselt über numerischen Config-Code | WA |
| `ab-props-backup` (und Namensliteral `ab-props-back-up`) | `C048807t` | älterer Snapshot von `ab-props` | Fallback-Cache | WA |
| `ab-prechatd-props` | `C05920Cd` | server (pre-chatd) | Pre-chatd-Flags + Exposure-Keys | WA |
| `ab-private-abprop` | `C0E7` | server (private Variante, `PrivateABExpFetcher`) | Buchführung privater Experimente | WA |
| `groupAbProps` | `C3YJ` (GroupABPropertiesManager) | server-IQ pro Gruppen-JID | A/B-Props auf Gruppenebene | WA |
| `ab_table_init_prefs` | `AbTableInit` | local | Init-Version des Adressbuch-Rebuilds; **entfernt**, Zustand jetzt in `wa.db` `wa_props` (Abschnitt 10.2) | WA |
| `early_access_shared_prefs` | `C41893Ic3` | AB props | Early-Access-Gate | WA |
| `epl_alpha_daily_prefs` | `C33947Esn` | AB props | Early-Preview-Alpha-Gate | WA |
| `wafalco` | `C30568DMs` (Kaleidoscope) | server A/B | Kaleidoscope-Flag-Cache | WA |
| `field-stats-events-sampling` | `C0BK` | config | Sampling-Filter der Telemetrie | WA |
| `critical_event_client_prefs` | `C21S` | AB props + Build-Version | Sampling-Regeln für kritische Events | WA |

### 4.2 Core app state, registration, account

| Datei | Owner (36.1) | Herkunft | Inhalt / Nutzung | Src |
|-------|--------------|----------|------------------|-----|
| `com.whatsapp_preferences` | `C00R` core | server-IQ (AB-Tests) + local | `ab_props:hash_v2`, Offline-Exposure-Mengen, `file_date`, `file_index`, `perform_sync_manager_version`, `thread_id_start_times` | WA |
| `com.whatsapp_preferences_light` | `C00R` Light-Variante (`C09E`) | Teilmenge der Nutzereinstellungen, identitätslastig | ~239 Keys: Privacy, Registrierung, ADV, Push, Nux, Cron, Emoji, Sticker-Store (Abschnitt 5.2) | WA |
| `com.whatsapp_preferences_daily_events` | Daily-Event-Batcher | local | Tagesaggregate von Events | WA |
| `com.whatsapp_preferences_waffle_client_cache` | WAFFLE-Cache | server-IQ + local | gecachter WAFFLE-Integritäts-/Attestierungszustand | WA |
| `startup_prefs` | `O77` | user + server-ToS + NTP | Boot-Zustand, ToS-Flags, Clock-Skew (Abschnitt 5.3) | WA |
| `reg_prefs` | `C06210Dp` (Registrierungs-Zustandsmaschine) | Nutzereingabe + server | Code, SMS-Eligibility, 2FA, E-Mail, EULA-Stempel, Gerätezustand (Aufteilung pro Key `inferred`) | WA |
| `register_phone_prefs` | `RegisterPhone` | Nutzereingabe | Ländercode / Telefonnummern-Eingabe (von `C40797Hur` für Transfer-Logging gelesen) | WA |
| `registration.app.phonenumberentry.RegisterPhone`, `registration.app.verifyphone.VerifyPhoneNumber`, `registration.verifyphone.VerifyPhoneNumber` | Activity-Prefs / `C40942HyL` | user + server-OTP | Registrierungszustand pro Activity | WA |
| `regregistration_recovery` | `C723537o` | Flags für Nutzeraktionen | `has_sent_recovery_request_for_group_<jid>` pro Gruppe | WA |
| `accounts_center_registration_prefs` | `AnonymousClass204` | Accounts-Center-Registrierung | NTA-Linking-Fehlerzustand | WA |
| `AccountDefenceLocalDataRepository_prefs` | `C40513Hp2` | Registrierungsablauf | SMS-/Voice-Wartezeiten (Account-Defence-Throttle) | WA |
| `multi_account_metadata` | `C28817CfO` | Zähler/Zeitstempel | Multi-Account-Sitzungszustand; nur MultiAccount-Factory | WA |
| `switcher_prefs` | `C5Qi` | App-Switcher-Config | Multitasking-Zustand | WA |
| `activation_sandbox_pref_file` | `C228989yr` | Bootstrap | Sandbox-Flag + Nachrichtenzähler | WA |
| `connection_requests` | `C55P` | server-IQ + user | Zustand von Pairing-Anfragen für verknüpfte Geräte | WA |
| `username_prefs`, `username_pin_upsell_banner` | `AbstractC06490Fo`, `C66W` | user + Server-Pull; Upsell-Zustandsmaschine | Username-Zustand, Impression/Dismiss des Pin-Upsells | WA |
| `user_notice_prefs`, `consent`, `tos_gating_prefs` | `C08E`, `C1177558b`/`IT7`, `AbstractC06490Fo` (ToSGating) | server-IQ/GraphQL + lokale Bestätigung | Hinweise, Consent-Flags, ToS-Fetch-Throttle | WA |

### 4.3 Crypto, keys, credentials (key names only; section 6)

| Datei | Owner (36.1) | Herkunft | Inhalt / Nutzung | Src |
|-------|--------------|----------|------------------|-----|
| `keystore` | `C266012a` (AuthKeyStore), `C17V` (AuthKeyRotationManager) | server (Handshake-Keys, Rotationsquote) + AndroidKeyStore | statische Noise-Keys inkl. PQ-Server-Key | WA |
| `wacrypto` | `CEZ`, Migration `CNV` | local | Migrations-Flag für den Signed-Prekey-ID-Seed | WA |
| `nc_prefs` | `C0YP`, `C268012u` | vom Server gelieferter Metadaten-Key | Verschlüsselungs-Keys für Kontaktmetadaten | WA |
| `migration_export` | `C30570DMu`, `C29158Cld` | server-Export-Handshake | vorab geladenes Schlüsselmaterial für den verschlüsselten Chat-Export | WA |
| `ohai_key_config` | `C41897Ic7`, `HUF` | server (OHAI-Key-Config-Fetch) | HPKE-Ciphersuite + Gateway-Key | WA |
| `security_prefs` | `C13700e6` | server-Privacy-Sync; Daily-Cron | Defense-Mode, Lockout, Buchführung zum Privacy-Token-Upload | WA |
| `bot_pki_crl_prefs` | `DN7` | server-IQ (Zertifikatsauslieferung) | Bot-PKI-Zertifikatskette und CRL-Blobs | WA |
| `canonical_ent_credentials` | `C29411Dn` | Companion-Credential-Provisioning (HTTP/JSON) | Meta-ENT-Credential | WA |
| `fb_credentials_prefs` | `C18190m1` | derselbe Provisioning-Pfad | verschlüsseltes FB-Credential + Zertifikate | WA |
| `account_linking_prefs` | `C18080lq` | XMPP-IQ-Antwort | WAFFLE-Integritäts-Tokens vor der Zustimmung | WA |
| `nta_bundle_cache` | `NtaBundleCacheManager` | MEX `MexGetCacheableUnlinkedBundleApi` | WAFFLE-Account-Linking-Client-Cache | WA |
| `mft_trusted_device_prefs` | `L0X` | GraphQL-Mutation-Antwort | Blob des Trusted-Device-Faktors | WA |
| `chat_lock` | `C13200dG` | Nutzeraktion | Sperrzustand pro Chat | WA |
| `acs_token_WA_StatusMusic`, `acs_token_WA_StatusMusicReporting`, `acs_token_WA_Theia` | `AcsTokenRepository` (Name = `acs_token_` + Service) | ACS-Token-Service | ACS-Auth-Token pro Service | WA |

### 4.4 Companion / linked devices / sync

| Datei | Owner (36.1) | Herkunft | Inhalt / Nutzung | Src |
|-------|--------------|----------|------------------|-----|
| `syncd_prefs` | `C0UP` (SyncdPrefsManager) | Multi-Device-Sync-Zustand | Bootstrap-FSM des App-State-Syncs (Abschnitt 5.4) | WA |
| `companion_mode_prefs` | `C051408u` | App-State-Mutation-Store; Logout-Event; local | `primary_features`, `previously_logged_out_from_primary`, `companion_syncd_critical_bootstrap_state` | WA |
| `device_capabilities` | `C721936w`, `C3FP` | Pairing-Lebenszyklus; Capabilities-Handshake-Protobuf | `registered_devices`, Capability-Keys pro Gerät | WA |
| `group_member_tag_companion_device_capabilities` | `C78193Us` | local + server-Sync | Member-Tag-Gating auf Companions | WA |
| `linked_device_status_badge`, `cross_sell_desktop_app_pref` | `C28032CGg`, `AnonymousClass205` | Linked-Device-IQ / local | Companion-Badge, Desktop-Upsell | WA |
| `linked_profiles_cache_pref`, `linked_profiles_private_cache_pref` | `C23410vP`, `C34491Yf` | Account-Linking- / Companion-IQ | Profilauflösung, Multi-Account | WA |
| `contact_sync_prefs` | `C14430fe` (ContactSyncManager) | server-IQ | Backoff/letzter Sync pro Domain | WA |
| `contacts`, `contact_suggestions`, `contacts_restore_state` | `C1JX` (ContactStore), `C23129A7e`, `J88` | user + local; GraphQL; Backup-Ablauf | Kontakt-Cache, Vorschläge, Restore-Orchestrierung | WA |
| `ig_source_account_cache`, `invite_source_data_pref`, `invites` | `L49`(KT6), `C36941dF`, `C23190v2` | IG-Linking-IQ; Server-Einladungen | Auflösung des Quell-Accounts, Einladungsliste | WA |
| `pixel_besties` | `C85463lw` | Geräte-Pairing-Ablauf | Companion-`device_identifier` | WA |

### 4.5 Backup, transfer, storage

| Datei | Owner (36.1) | Herkunft | Inhalt / Nutzung | Src |
|-------|--------------|----------|------------------|-----|
| `backup_prefs` | `D1O` (`C22090sX` in 41.6) | Backup-Einstellungs-UI + Provider | Backup-Größe/-Status pro DB, Provider, Restore-Flags (Abschnitt 5.5) | WA |
| `backup_ui_prefs` | `HXV` | UI des verschlüsselten Backups | flüchtiger UI-Zustand | WA |
| `chat_transfer_prefs` | `C14G` | Nutzereinstellungen | Konfiguration des Chat-Transfers | WA |
| `vault_backups` | `C30575DMz` | Backup-Tier-Resolver | Metadaten der Vault-Backups (Provider/Tier), Größen-Cache der Chat-DB | WA |
| `pref_sticker_shared_file` | `C25659BAf` | user / Drive-Zustand | Metadaten geteilter Sticker | WA |

### 4.6 Messaging features and UI state

| Datei | Owner (36.1) | Herkunft | Inhalt / Nutzung | Src |
|-------|--------------|----------|------------------|-----|
| `status_prefs` | `C17540kw` | Nutzerauswahl | Status-Zielgruppe/-Privacy/-Empfänger | WA |
| `status_client_prefs` | `C24017Acb` | Migrationsversion | Migration des Status-Archivs | WA |
| `status_engagement_daily_preferences_v1` | `c0wx.A03` | syncd-Tagesmetriken | Engagement pro Status | WA |
| `status_logged_qp_events` | `C171577Zv` | Menge geloggter QP-Event-IDs | Quick-Promotion-Events im Status | WA |
| `status_ranking_prefs`, `BaseXGBRankerModelManager` | `C7Y1`, `AbstractC48403Lel` | Ranking-Zustand; Server-ML-Modell-Download | Versionen von Status-Ranking und Allowlist-Modell; JSON-Blobs pro Tag, geschlüsselt nach Kalenderdatum | WA |
| `group_preferences`, `group_bulk_add`, `community_shared_pref` | `C34481Ye`/`AbstractC11500aP`, `C3V4`, `C68702wr` | server-IQ (Push-Name-Sync); nativer Zähler; user | Gruppen-Benachrichtigungseinstellungen, Bulk-Add-UX, Community-Zustand | WA |
| `newsletter_prefs` | `C34501Yg`/`C3V0` | server-GraphQL | Sync-/Migrationszustand von Newslettern | WA |
| `disappearing_mode_prefs` | `C24775Ap0` | user + Zeitstempel | Timer-Zustand des Disappearing Mode | WA |
| `stickers` | `C11080Zd` (StickerStore) | Nutzungszähler | Zähler für gesendete/gelöschte Sticker, Migrations-Flags | WA |
| `ptt_prefs`, `ptv_prefs`, `conversationSketch`, `soccer_ball_reaction_animation_prefs`, `embeds_prefs`, `extensions_prefs`, `voicemail_pref` | `C65352rH`, `C190258Fx`, `C31023DdJ`, `AbstractC508127v`, `AnonymousClass205`, `C35811FkB` | local / native | Rate und Zustand von Sprach-/Videonachrichten, Sketch-Telemetrie, Reaktionsanimation, Embed-Index, Flows-Salt, Voicemail | WA |
| `delay_handler_shared_preferences_v1`, `incoming_stanza_processing_cache_msgs`, `msg_attribute_pref_file`, `in_app_msg_source_pref_file` | `C34591Yp`, `AnonymousClass205`, `C48396Lec` | native verzögerte Tasks; Server-Stanzas; Server-Metadaten | Sende-/Queue-Verzögerung, Stanza-Dedup-Cache, Nachrichtenattribut- und Quellen-Routing | WA |
| `badging_pref_file`, `receiver_logging_unprocessed_notifications`, `updates_tab_prefs`, `privacy_disclosure_*`, `privacy_highlight` | `C14930gU`, `C39638HWf`, `C78153Uo`, `C25910zj`/`C5Bu`, `C1KX` | Benachrichtigungs-Subsystem; UI-Zustand; Server-Config | Badge-Zähler, Backlog unverarbeiteter Benachrichtigungen, Tab- und Disclosure-Zustand | WA |
| `subscription_ui_prefs`, `aura_ringtone_cleanup_prefs`, `aura_upsell_impression_prefs` | `C38831gO`, `C18780n0`, `C33516Ekz` | Nutzerinteraktion | Premium-/Upsell-UI-Zustand | WA |
| `bloks`, `com.whatsapp.psa.qp_surface` | `C29016Ciu`, `C39737HaU` | Bloks-Cache; server-GraphQL (QP/PSA) | Cache der Komponentendefinitionen, QP-Surface-Impressionen | WA |
| `network_resources_pref`, `preloads_prefs`, `default-cask-metadata` | `C23950wS`, `C40322HlE`, `IER` (CaskCache) | Netzwerk-Fetch-Zustand; nativer Init | Versionierung und Eviction von Asset-Preload/-Cache | WA |
| `route_selector_prefs` | `C09100Qc` (RouteSelector) | server-JSON (`media_conn`) | Media-Route-Cache (Abschnitt 5.6) | WA |
| `block_reasons_prefs`, `report_reasons_prefs` | `C82543fj`, `EvJ` | server-GraphQL/JSON | lokalisierte Strings der Block-/Report-Gründe | WA |
| `biz_opt_out` | `C44721rk` | server-IQ + local | Commerce-Opt-out von Businesses pro JID/Marke | WA |

### 4.7 Calling

| Datei | Owner (36.1) | Herkunft | Inhalt / Nutzung | Src |
|-------|--------------|----------|------------------|-----|
| `voip_prefs` | `C14D` | Kamera-/Codec-/Relay-Erkennung | Kamera-Capability-JSON pro Kamera, Codec-Support-Flags, `previous_call_peer_id` und `previous_relay_call_uuid` (Identifier; Werte hier nicht gelesen) | WA |
| `voip_time_series_pref` | `C29469CrA` | VoIP-Analytics-Aggregator | Zeitreihe der Anrufqualität | WA |
| `unacked_call_stanzas` | `C78153Uo` | XMPP-Stanza-Puffer | zuverlässige Zustellung von Call-Events | WA |
| `outgoing_offer_tracker` | `C43561po` | user/Payment-Logging | Zustandsmaschine für Payment-Angebote (kein Call-Offer, trotz der Gruppe, in der sie auftauchte) | WA |

### 4.8 Payments

| Datei | Owner (36.1) | Herkunft | Inhalt / Nutzung | Src |
|-------|--------------|----------|------------------|-----|
| `com.whatsapp_payment_preferences` | `C14380fZ` | server-IQ + user | Payment-Methoden-Prefs, UPI-Config | WA |
| `payment_daily_usage_preferences`, `payment_handle_prefs`, `hybrid_payment_methods_used` | `EvT`, `C5KI`, `C262010m` | native Tages-Buckets; Formularzustand; Nutzungs-Sync | Nutzungsmetriken, Handle-Lookup, Methodenzähler pro Business | WA |
| `vpa_daily_prefs`, `vpa_payment_handle_prefs`, `vpa_txn_prefs`, `qr_code_daily_prefs`, `qr_code_txn_prefs` | `C5KI` | user + server (UPI) | VPA-/QR-Transaktionszustand und Tageslimits | WA |
| `p2p_pills_thread_entry_point` | `AnonymousClass389` | Nutzerinteraktion | P2P-Payment-UI-Zustand | WA |

Die Payment-Oberfläche selbst steht in [WA_PAYMENTS.md](WA_PAYMENTS.md).

### 4.9 AI

| Datei | Owner (36.1) | Herkunft | Inhalt / Nutzung | Src |
|-------|--------------|----------|------------------|-----|
| `meta_ai_prefs` | `C16590jJ`/`C24757Aoi` | server (GraphQL/IQ) + AB | Modellauswahlmodus, Tooltip-Zähler, Quota-Zeitstempel, JSON `serialized_model_selection_modes` | WA |
| `bonsai_prefs` | `C4EV` | Nutzereingabe (aus age_experience migriert) | ToS-Zustimmung pro Feature (Abschnitt 7) | WA |
| `ai_subscription_prefs` | `C205188rG` | server-GraphQL | Tier/Credits/Vorteile | WA |
| `paa_prefs`, `wabai_consent_prefs` | `C5ZK`, `C717634u` | server-GraphQL/IQ + Consent | Nachverfolgung der AI-Zustimmung (Consumer, Business-AI) | WA |
| `foa_linking_eligibility_prefs_file`, `foanative_sharedprefs` | `C34491Yf`, `ModelSelectionRepository` | server | Linking-Eligibility für Meta AI (FOA), Modellauswahlmodi | WA |
| `ml_prefs` | `G59` (ExecutorchModelLoaderImpl) | Modell-Loader | Verwaltung des Integrity-AI-Modells | WA |
| `tee_prefs`, `tee_test_prefs` | `C16670jR`, `C38441fk` | Config-Tier-Override + Ablauf; Test-Config | Tier-Auswahl des On-Device-TEE (Theia) | WA |
| `music_prefs` | `C8XY` | server/GraphQL | Musik-Provider-IDs für Theia/Status (identifierartig, nicht gelesen) | WA |
| `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*` (`wa_tethered_inbox_`, `wa_tethered_inbox_meta`, `wa_tethered_shortcake_recovery`) | n/a (nach 36.1 eingeführt) | n/a | Namensliterale in smali vorhanden (1, 3, 2, 6 Klassen); Inhalte nicht gelesen | WA |
| `hatch_*` / `muse_*`-Pref-Dateien | n/a (nach 36.1 eingeführt) | n/a | siehe Abschnitt 4.10 | WA |

### 4.10 Hatch / Muse prefs (new since 36.1)

Das 2.26.49.6-Gerät hat 87 neue Dateien (`hatch_*`, `muse_*`, `acs_token_WA_*`, `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*` und weitere; `found`, nur Namen). Pref-Dateinamen-Literale im smali-Baum der Consumer-App 2.27.2.2 (`found`; Inhalte nicht gelesen):

`hatch_abra_token_prefs`, `hatch_approval_notification_prefs`, `hatch_artifacts_library_prefs`, `hatch_connectors_cache`, `hatch_contacts_muse_status_prefs`, `hatch_linked_status_prefs`, `hatch_media_prefs`, `hatch_option_selections_prefs`, `hatch_pairing_prefs`, `hatch_peer_pairing_prefs`, `hatch_seen_artifacts_prefs`, `hatch_spaces_prefs`, `hatch_vm_type_hint_prefs`; `hatch_group_agent` und `hatch_group_agent_debug` gibt es nur über die MultiAccount-Factory (Abschnitt 2.1). Der Zweck jeder Datei ist aus dem Namen `inferred`; siehe [WA_HATCH_MUSE.md](WA_HATCH_MUSE.md).

### 4.11 Telemetry and daily metrics

| Datei | Owner (36.1) | Herkunft | Inhalt / Nutzung | Src |
|-------|--------------|----------|------------------|-----|
| `wam_prefs`, `wamo_afs_pref`, `WAMO_PREFERENCES` | `C24758Aoj`, `C41889Ibz`, `C08E` | WAM-Collector; AFS-Zustand; WAMO + Server-AB | Cache der Analytics-Metriken, asynchroner Flush, Sampling/Schalter | WA |
| `chatCounts` | `L49`/`C13130d9` | lokale Zähler + WAM | Zähler pro Chat, `thread_user_secret` (Abschnitt 5.7) | WA |
| `bizIntegrityTelemetry`, `biz_integrity_logger`, `biz_integrity_logger_settings` | `C38340GoT`, `PTF`, `C51907NLt` | Sende-/Empfangs-Pipeline | WAM-`thread_user_secret` + Startzeit; tägliche Nachrichten-/Thread-Zähler pro Business; Hashes zugestellter Nachrichten | WA |
| `integrity_ai_inference_daily` | `E7T` | native AI-Inferenz | Analytics der Integrity-AI-Inferenz | WA |
| `thread_interaction_{Ai,Biz,CoreConsumer,Integrity,Notification,PrivateIntegrity,Voip}ThreadInteractionData`, `thread_interaction_conf`, `thread_interaction_at_creation_store` | `C48460Lfi` (ThreadInteractionFactory) | Engagement-Scoring pro Domain; Erstellungszeitstempel + CMC-Sweep | Thread-Engagement-Scoring pro Domain | WA |
| `media_bandwidth_shared_preferences_{new,v2,v4}`, `media_daily_usage_preferences_v1`, `media_engagement_daily_preferences_v1`, `media_user_engagement_daily_preferences` | `C173897dq`, `C181387rM`, `C173537dE`, `C8EP`, `C184347wb`, `C7XC` | Bandbreiten-Samples; Tageslogs | Bitrate-/Qualitätsanpassung, Media-Engagement-Analytics | WA |
| `time_spent_prefs`, `time_spent_logging_prefs`, `thread_switch_counter`, `chat_message_engagement_pref`, `chat_display_name_logging` | `C34521Yi`, `C1D7`, `C0GS`, `C28244CPb`, `DNC` | Presence-Tracker; Zähler | Metriken zu Engagement-Zeit und Thread-Wechseln | WA |
| `single_emoji_message_daily_logging_pref`, `transcription_daily_logger`, `about_consumption_daily_logger`, `entry_point_conversions_for_sending`, `daily_metrics_prefs`, `offline_resume_metrics`, `ctwa_user_journey_metadata`, `mc_fetch_tracker` | `C23960wT`, `L49`/`KG3`, Daily-Logger, `C08E`/`C30989Dck`, `AnonymousClass122`, `C38011f2`, `ECD`, `C34461Yc` | native/lokale Zähler | Tagesaggregate und Funnel-Metriken | WA |
| `core_health_event_pref_file`, `app_health`, `anr_shared_prefs`, `ntp-scheduler`, `i_infra_prefs`, `instrumentation` | `C25539B5o`, `C66142sf`, `C28299CRn`, `CP6`, `C66212sm`, `C36381cK` | native Startup-Events; Lifecycle; NTP-Zähler | Cold/Warm-Start, Wakeups, Audio-NR-Synth-Exit-Stempel, Zeitsync-Heartbeat, Device-Packaging | WA |

### 4.12 Third-party and Meta shared

| Datei | Quelle | Inhalt / Nutzung |
|-------|--------|------------------|
| `com.google.android.gms.appid` | `3P` Play Services | Play-App-Instanz-ID |
| `com.google.firebase.messaging` | `3P` FCM | FCM-Token-/Subscription-Zustand |
| `com.google.mlkit.internal` | `3P` ML Kit | SDK-Instanz-ID + Modellmetadaten |
| `FirebaseHeartBeat<base64>` | `3P` Firebase | Heartbeat; der Dateiname enthält einen Base64-Projekt-/Installations-String (hier nicht dekodiert) |
| `AwOriginVisitLoggerPrefs`, `WebViewChromiumPrefs` | `3P` Android WebView | WebView-Analytics, Feature-Flags/Version |
| `lacrima` | `Meta` Lacrima-Crash-Reporter | Crash-Events, Boot-Stempel, appübergreifende User-ID (identifierartig, nicht gelesen); zu den Lacrima-Cache-Dateien siehe [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) 10.2a |

---

## 5. Key families of the structural files

### 5.1 `ab-props` family (2.26.34.4 survey, 2.26.49.6 device, 2.27.2.2 literals)

| Key-Familie | Typ | Bedeutung | Version |
|-------------|-----|-----------|---------|
| `<numeric code>` (reiner numerischer String, z. B. 5 Stellen) | boolean / int / string / float / long | AB-Prop-Wert, gecacht über den Wire-Code; Namen verlassen den Client nie, der Code ist der Cache-Key (passt zu [WA_AB_PROPS.md](WA_AB_PROPS.md)) | 34.4; 6.321 numerische Keys in 6.357 Zeilen (boolean 5.180, int 891, string 242, float 36, long 3, ein set) |
| `<code>_expo_key` | string | Exposure-Logging-Token pro Prop (Teilmenge der Codes); Zweck `inferred` | 34.4: ~20 Codes; 49.6-Gerät: 412 Einträge |
| `ab_props:sys:last_daily_expo_key_update` | long | täglicher Refresh-Stempel der Exposure-Keys | `found` in 49.6 und in den 2.27.2.2-Literalen |
| `ab_props:sys:refresh`, `:config_key`, `:fetch_attemp_count` (Tippfehler beibehalten), `:last_error_code`, `:last_exposure_keys` (set), `:private_experimentation_id` | long / string / int / set | Buchführung des Fetch | `found` 2.27.2.2-Literale |
| `ab_props:sys:last_version`, `:last_refresh_time`, `:config_hash`, `:fetch_app_version` | verschieden | als Literale in 2.27.2.2 vorhanden; auf dem 49.6-Gerät erscheinen `last_version` und `fetch_app_version` nur in `ab-props-backup`, und `last_refresh_time`/`config_hash` in keiner ab-props-Datei | Literale `found` 2.27.2.2; Gerät `found` 49.6 |
| `mc_expo:sys:ab_key`, `mc_expo:sys:last_exposure_keys` | string / set | zweiter Namensraum für Exposure-Keys | `found` 49.6-Gerät und 2.27.2.2-Literale |
| `ab_private_props:sys:last_assigned_codes`, `:last_read_time_ms`, `:last_fetch_time_ms` | string / long | Buchführung von `ab-private-abprop` (7 Keys auf dem 49.6-Gerät) | `found` |
| `ab-prechatd-props` | n/a | 34.4: ein Key (`last_daily_expo_key_update`); 49.6-Gerät: leere Map mit 65 Byte. Das Dateinamen-Literal wird in 2.27.2.2 weiter verwendet; ob sie dort leer ist, ist `unknown` | `found` / `unknown` |
| `com.whatsapp_preferences`: `ab_props:hash_v2` (JSON-String), `ab_offline_props:offline_exposure_strings`, `ab_offline_props:offline_exposure_hash_strings` (Mengen pipe-getrennter Kohortenlabels) | string / set | Integritäts-Hash des Katalogs und Offline-Exposure-Kohorten (Werte nicht wiedergegeben) | `found` 34.4 / 49.6 |
| `groupAbProps`: `<groupJid>_<code>_value`, `_lastRefreshHash`, `_nextRefreshTimeInSeconds`; ergänzt `_<code>_exposureKey`, `_lastExposureKeyUpdateTime`, `_exposureKeysSet` (auch Präfixe mit Bindestrich `N-N@g.us` kommen vor) | boolean / string / long / set | Props auf Gruppenebene, pro Gruppen-JID geschlüsselt (JID nicht wiedergegeben) | 34.4 Basis-Suffixe; Zusätze `found` 49.6; alle fünf Literale `found` 2.27.2.2 |

Gegenprobe (`found` 34.4, nur Code-Abgleich): `groupAbProps` enthält die Codes **27025**, **23245**, **23246**, **28358**, die vier der Props auf Gruppenebene in [WA_AB_PROPS.md](WA_AB_PROPS.md) entsprechen (`poll_hide_voters_enabled_group_level`, `group_history_send_group_level`, `group_history_settings_toggle_ui_group_level`, `poll_creator_edit_enabled_group_level`). Dass es sich clientübergreifend um "dieselbe Prop" handelt, ist `inferred`. Die Codes **31456**, **29275**, **21609** hatten in dieser Tabelle keinen Treffer (`inferred`: neuere Gruppen-Props als der AB-Props-Snapshot).

### 5.2 `com.whatsapp_preferences_light` (34.4 survey: 490 lines, ~239 keys)

Typen: boolean 62, int 49, long 80, string 291 Vorkommen, eine Map, 3 Sets. Ein Manifest lokal verfolgter Feature-Bereiche; nur Key-Namen.

| Thema | Key-Namen | Typ |
|-------|-----------|-----|
| Privacy-Einstellungen | `privacy_linkpreview`, `privacy_status`, `privacy_groupadd`, `privacy_channelcreation`, `privacy_calladd`, `privacy_profile_links`, `privacy_online`, `privacy_last_seen`, `privacy_profile_photo`, `privacy_stickers`, `privacy_cover_photo`, `privacy_channelview`, `privacy_setting_messages_brigading`, `read_receipts_enabled` | int-Enum (everyone/contacts/nobody) / bool |
| tctoken-Batching | `privacy_token_batch_offset_sec`, `privacy_token_last_batch_time_sec`, `nct_salt` (41.6) | long / Salt; siehe [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md) |
| Registrierung / Identität dieser Installation | `registration_jid`, `registration_lid`, `cc`, `ph`, `self_lid`, `new_jid`, `registration_state`, `registration_initialized_time`, `registration_success_time_ms`, `registration_wipe_info_timestamp`, `reg_attempts_check_exist`, `reg_attempts_generate_code`, `reg_attempts_verify_code`, `registration_push_notif_code`, `registration_biz_registered_on_device`, `previous_registration_action`, `previous_registration_screen`, `pref_country_code_of_logged_out_user`, `pref_phone_number_of_logged_out_user` | string / int / long / bool; von `RegistrationManager.A0I` gelöscht (41.6); Werte zurückgehalten |
| ADV / Phone-ID | `adv_raw_id`, `adv_current_key_index`, `adv_timestamp_sec`, `adv_last_device_job_ts`, `phoneid_id`, `phoneid_timestamp`, `phoneid_last_sync_timestamp` | gemischt; Werte zurückgehalten |
| Push / identitätsnah | `self_user_name`, `push:push_pkey_data`, `push:push_pkey_generate_ts`, `push:most_recent_push_received_ts`, `push:recent_push_ts`, `push:recent_push_transport`, `encrypted_rid`, `c2dm_reg_id`, `c2dm_app_vers` | string / long; Werte zurückgehalten |
| Feature-Schalter | `input_enter_send`, `has_ever_set_color_scheme`, `has_ever_set_wallpaper`, `has_ever_set_chat_theme`, `has_sent_gif`, `md_messaging_enabled`, `archive_v2_enabled`, `notify_new_message_for_archived_chats`, `is_last_video_autoplay_mute`, `signal_protocol_store_is_new`, `underage_account_banned`, `spam_banned` | bool |
| Onboarding-Nux | `qr_education`, `ephemeral_nux`, `ephemeral_kic_nux`, `group_status_creation_tooltip_nux`, `show_nux_group_status_v2`, `wac_intro_shown`, `show_account_switching_toast` | bool / int |
| Cron-Buchführung | `last_read_conversation_time`, `last_login_time`, `last_daily_cron`, `last_daily_event`, `last_heartbeat_login`, `last_app_open_timestamp`, `next_daily_cron_catchup`, `next_randomized_daily_cron`, `app_background_time` | long |
| Emoji / Tastatur | `top_emojis`, `emoji_search_algorithm_version`, `emoji_dictionary_info`, `wa_dictionary_version`, `expressions_keyboard_selected_tab`, `expressions_tray_peek_height_portrait`, `keyboard_height_portrait`, `interface_font_size` | string / int |
| Sticker-Store-Sync | `sticker_store_last_fetch_time`, `sticker_store_etag`, `sticker_store_backoff_time`, `sticker_store_backoff_attempt`, `sticker_picker_initial_download` | long / string / int |
| Runtime-Permission-Grants | `android.permission.ACCESS_FINE_LOCATION`, `android.permission.ACCESS_COARSE_LOCATION`, `android.permission.POST_NOTIFICATIONS` | string (Grant-Stempel, `inferred`) |

Etwa 150 weitere Keys (Hashing von Call-Benachrichtigungen, Backup-Tokens, Autoconf-/FEO2-Verifikation, Live-Location-Timer, Zähler für den Gruppenbeitritts-Sync, Cache der Musik-berechtigten Länder, Zyklus des Username-Pin-Upsells) wurden nicht aufgelistet (`unknown`, aufgeführt in Abschnitt 13).

### 5.3 `startup_prefs` (36 keys at 34.4)

| Key / Familie | Typ | Bedeutung | Version |
|---------------|-----|-----------|---------|
| `registration_state` | int-Enum | Registrierungs-FSM; `C06810Gk`-Prädikate testen 0/1 initial, 3, 4, 5, 8 (Flash-Verify), 12, 15, 17 (E-Mail-OTP), 20, 23 | `found` 41.6 |
| `startup_migrated_version` | int | Migrationsziel **20** in 2.26.41.6, **21** in 2.27.2.2 (`WaStartupSharedPreferences` vergleicht mit `0x15`, loggt `upgrade from: N to: 21`, führt die Migrationsliste unterhalb des Ziels aus) | `found` |
| `master_tos_accepted`, `smb_master_tos_accepted`, `ai_open_group_tos_accepted`, `ai_studio_tos_accepted`, `ai_tee_group_tos_accepted`, `ai_world_tos_accepted`, `ai_privacy_tos_accepted`, `ai_group_call_tos_accepted`, `side_chat_tos_accepted`, `incognito_tos_accepted`, `bonsai_agent_tos_accepted`, `bonsai_invoke_tos_accepted`, `bonsai_meta_ai_shortcut_tos_accepted` | bool | lokale Spiegelung der AI-ToS-Zustimmung (Abschnitt 7); `*_discover_tos_accepted`-Flags gibt es nur in 34.4 | `found` 34.4; 2.27.2.2-Literale in `X/1ec` |
| `app_lock_auth_needed`, `is_following_newsletters`, `privacy_group_creation_enabled`, `paa_from_pma_in_overflow_menu` | bool | Feature-/Sperrzustand | `found` 34.4 |
| `async_tasks_pending_for_version_change`, `run_on_connect_tasks_for_version_change` | bool | Gates für Tasks bei Versionswechsel | `found` 34.4 |
| `force_db_check`, `force_wadb_check` | bool | erzwingt Integritätsprüfung von msgstore / `wa.db` (gelöscht von `C0HS.BoJ`, `C12650bW.onCreate`) | `found` 41.6 |
| `pending_repair_db_name`, `_db_file_id`, `_corruption_type`, `_attempt_count`, `_request_id`, `_timestamp`, `_gate_suppressed` | string / int / long / bool | Warteschlange der Datenbankreparatur | `found` 41.6 |
| `client_server_time_diff`, `client_ntp_time_diff` | long | Clock-Skew (ms) | `found` 34.4 |
| `pref_device_type`, `registration_device_id` (kleine Ordinalzahl), `profile_photo_thumb_id`, `profile_photo_full_id`, `privacy_dependent_account_messages`, `most_recent_navigated_to_home_tab_id`, `year_class_cached_value_pref`, `year_class_cached_value_2016_pref`, `version` (App-Versionsstring), `privacy_fingerprint_enabled`, `night_mode` | gemischt | strukturell | `found` 34.4 / 41.6 |
| `push_name` | string | eigener Anzeigename | nur Key; Wert zurückgehalten |

### 5.4 `syncd_prefs`

| Key | Typ | Version / Hinweis |
|-----|-----|-------------------|
| `syncd_dirty`, `syncd_bootstrap_state`, `mutation_counter`, `is_syncd_pure_lid_session` | int / int / long / bool | 34.4; Literale in `X/0jX` / `X/0l8` bei 2.27.2.2 |
| `syncd_first_companion_reg_logging_time`, `syncd_last_device_reg_time` | long | 34.4; `syncd_last_device_reg_time` in `X/0eu` bei 2.27.2.2 |
| `syncd_bootstrapped_mutations` | Set von ~51 Mutationstyp-Namen (z. B. `setting_chatLock`, `thread_pin`, `mute`, `archive`, `label_edit`, `call_log`, `star`, `interactive_message_action`, `device_capabilities`, `lid_contact`, `waffle_account_link_state`) | 34.4; auf dem 49.6-Gerät nur in der Kopie pro Account |
| `syncd_dirty_reason`, `syncd_failure`, `syncd_last_companion_dereg_time`, `syncd_last_companion_dereg_logging_time`, `syncd_last_lthash_consistency_check_time`, `syncd_has_logged_snapshot_mac_mismatch_in_patch` | gemischt | nach 34.4 hinzugekommen (`found` 49.6; Literale unverändert in 2.27.2.2) |

Ob `syncd_bootstrapped_mutations` der Action-Type-Liste in [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md) entspricht, wurde nicht per Diff geprüft (`unknown`; die Namen legen es nahe, `inferred`). Das Top-Level-`syncd_prefs` hat auf dem 49.6-Gerät nur 3 Keys, die meisten Keys sind also pro Account oder zustandsabhängig.

### 5.5 `backup_prefs` (44 keys at 34.4)

| Key-Familie | Typ | Bedeutung |
|-------------|-----|-----------|
| `<db>_backup_size`, `<db>_backup_status` für `wa-db`, `stickers-db`, `commerce-db`, `chat-settings`, `status_db`, `chatlock_backup`, `payment-backgrounds-v2`, `offloaded-media.db`, `avatar-token` | long / int-Enum | Backup-Buchführung pro Datenbank |
| `gdrive_state`, `backup_provider`, `backup_encryption_method`, `encrypted_backup_fleet_migration_state`, `encrypted_backup_num_attempts_remaining`, `google_restore_result`, `msg_restore_timestamp`, `last_seen_app_version`, `device_backup_integration_enabled`, `cloud_api_type` (z. B. ein Provider-Label), `gdrive_setup_user_prompted_count` | int / string / long / bool | Provider- und Restore-Zustand (`C22090sX`, 41.6) |
| `blocking_restore_in_progress`, `restore_was_skipped`, `restore_funnel_logging_enabled`, `restore_second_verification_needed`, `is_new_device_backup_user`, `force_base_backup_after_lid_migration` | bool | Restore-Flags |

### 5.6 `route_selector_prefs`

Ein Key, `media_conn` (string, JSON). Das JSON trägt außerdem ein Auth-Token und ein IP-Token, daher wird der Wert nie wiedergegeben. Feldnamen (`found` 34.4, 49.6, 2.27.2.2; Klassen `X/26p`, `X/1o7`): `auth_token`, `conn_ttl`, `auth_ttl`, `max_buckets`, `hosts` (Array aus `{hostname, ip4, ip6, fallback_hostname, fallback_ip4, fallback_ip6, download_buckets, type, force_ip}`), `send_time_abs_ms`, `last_id`, `is_new`, `max_autodownload_retry`, `max_manual_retry`, `ip_token`, `set_ip_token`; 2.27.2.2 zeigt zusätzlich die Literale `type`, `upload`, `download`. Wire-Kontext: [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md). Lehre: Ein strukturell harmlos wirkender Dateiname kann dennoch ein Token in einem JSON-String-Wert verbergen.

### 5.7 Small structural files

| Datei | Keys (Typen) | Hinweise |
|-------|--------------|----------|
| `chatCounts` | Zähler pro Chat; `thread_user_secret` (32 Zufallsbytes, Base64) | `WamThreadIdManager` bildet mit dem Secret HMACs der Thread-IDs; `RP5.A0w` behält es über einen Reset hinweg (41.6); Literal in 2.27.2.2 |
| `critical_event_client_prefs` | `build_version` (int), `critical_event_client_config` (string: ~50 Tripel `<event>:<sample-rate>:<epoch-ms>`, mit `;` verbunden) | Sampling-Regeln, Stempel der Config-Refreshes; Literale `X/7RO` (2.27.2.2) |
| `security_prefs` | `defense_mode_enabled`, `defense_mode_server_enabled`, `eavesdrop_detection_enabled`, `lockout_*` pro Kategorie (bool), `privtok_reliability_last_upload_msec` (long) | `lockout_*` und Defense-Mode werden von `C24420AjD.Bpz(Map)` aus einem Server-Privacy-Sync geschrieben; Upload-Stempel von `C24044Ad3` (Tag `PrivacyToken`) im Daily-Cron |
| `tos_gating_prefs` | `tos_acceptance_state_<suffix>` (int-Enum), `tos_last_refresh_timestamp_<suffix>` (long), `tos_fetch_iteration`, `request_refresh_rate_seconds` | Suffix ist `20210210`, gebaut als Präfix + Suffix; das "seconds"-Feld ist millisekundenskaliert (1 Tag), `inferred` Diskrepanz zwischen Name und Einheit |
| `username_prefs` | `username_reservation_state` (string-Enum), `username_ever_reserved`, `username_ever_created`, `username_pin`, `is_username_revoked`, `is_teen_account` | `username_fetched` (34.4) ist in 49.6 und 2.27.2.2 kein Literal; auf dem 49.6-Gerät fehlten `username_ever_reserved` und `username_fetched`, `username_ever_created` war vorhanden |
| `interop_ui` | `unified_inbox_option`, `who_can_add_me_to_interop_groups` (int-Enums), `has_previously_onboarded` (bool), numerisch geschlüsselte App-Namen-Strings, Set `optedInIntegratorNames` | Literal `has_previously_onboarded` in `InteropSettingsMainFragment`, `X/Juj` (2.27.2.2); auf dem 49.6-Gerät nicht vorhanden |
| `interop_badge_prefs` | `pref_interop_badge_{home,setting,account,third_party_chats}_state` (int) | 2.27.2.2-Literal `found` |
| `newsletter_prefs` | `newsletter_status_self_reactions_fetched`, `newsletter_message_received`, `newsletter_migrated_version`, `newsletter_multi_admin_nux`, `newsletter_wrong_ref_cleanup_version`, `newsletter_my_reactions_fetched`, `reco_newsletters_are_interest_filtered` + ein long | 34.4 |
| `disappearing_mode_prefs` | `disappearing_mode_duration_int` (Sekunden), `after_read_duration_int`, `disappearing_mode_timestamp` | 34.4 |
| `embeds_prefs` | `pref_key_index_state_version` (int), `pref_key_oldest_to_be_indexed_ts` (long; `Long.MAX_VALUE` ist der Sentinel für "nicht gesetzt") | 34.4 |
| `block_reasons_prefs` | `biz_block_reasons` (JSON lokalisierter Labels), `_language`, `_country`, `_version`, `_api_back_off_days`, `_api_cooling_timestamp` | 34.4 |
| `contact_sync_prefs` | Backoff-/Full-Sync-longs pro Domain für `text_status`, `reachability`, `delta`, `contact`, `sidelist`, `disappearing_mode`, `business`, `lid`, `devices`, `status`, `payment`, `bot`, `picture`; `contact_version` (int); ein Key hält einen E-Mail-förmigen Wert (Key hier zurückgehalten, Wert nie gelesen) | 34.4 |
| `network_resources_pref` | 76 `int downloadstate/<asset-id>`-Keys, einziger beobachteter Wert 3 (Sentinel für abgeschlossen, `inferred`) | 34.4 |
| `stickers` | int-Nutzungszähler (`sticker_send_count`, `sticker_send_from_favorites_count`, `sticker_pack_delete_count`, ...), bool-Migrations-Flags (`third_party_sticker_migration_completed`, `third_party_sticker_cache_cleanup_completed`, `pref_avatar_workers_cancelled`) | 34.4 |
| `meta_ai_prefs` | `meta_ai_selected_mode` (int-Enum), `ai_default_bot_ftux_state`, `meta_ai_overscroll_tooltip_count`, `meta_ai_threads_tooltip_seen`, `straw_hat_ab_prop_state` (bool; AB-gespiegeltes Flag, `inferred`), `meta_ai_premium_model_quota_exceeding_ts`, `serialized_model_selection_modes` (JSON: Modell-ID/-Typ/-Titel/-Untertitel/-Icon), `model_selection_last_fetch_ts` | 34.4 |

---

## 6. Credential and key-holding prefs (names only)

Kein Wert in diesen Dateien wird wiedergegeben oder wurde für diesen Report über Key-Namen hinaus gelesen. Owner-/Writer-/Reader-IDs sind 2.26.36.1 (`found`), sofern nicht anders markiert.

| Datei | Keys / Struktur | Writer (Datenquelle) | Reader / Nutzung | Tier |
|-------|-----------------|----------------------|------------------|------|
| `keystore` | `client_static_keypair_enc`, `client_static_keypair_pwd_enc`, `client_static_keypair_enc_success`/`_failed`, `can_user_android_key_store`, `server_static_public` (32-Byte-X25519), `server_static_pq_public` (~800-Byte-PQ-KEM-Public-Key), `remaining_auth_key_rotation_attempts`, `last_failed_/last_succeeded_auth_key_rotation_attempt`, `android_key_store_verified_failures` | `C266012a.A0B()` versiegelt das statische Noise-Client-Schlüsselpaar mit dem AndroidKeyStore (JNI); `_pwd_enc` ist der Passwort-KDF-Fallback, wenn `can_user_android_key_store=false`; Rotation `C17V`: Quote aus der Auth-Key-IQ-Antwort, 30-Minuten-Retry-Backoff, 24-Stunden-Mindestintervall | statische Keys des Noise-Handshakes; Recovery, wenn die Fehlerschwelle überschritten wird. Mapping zu Decrypt/Baileys: [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) 5.1 (dort `tested`, 2.26.36.1) | `found`; 2.27.2.2-Literale `X/2H6`, `X/18W`, `X/OYR`, `X/18a` |
| `ohai_key_config` | `id`, `kem`, `kdf`, `aead`, `public_key`, `expiration_date` | OHAI-Key-Config-Fetch (`WaOhaiHttpClient`, `X/HcW` bei 2.27.2.2); die eigentliche Schreibstelle ist in Java nicht sichtbar | `HUF` (OHAI-Manager) kapselt Private-Processing-Requests. Beobachtete IDs auf dem 36.1-Gerät: `kem=32` (DHKEM X25519 / HKDF-SHA256), `kdf=1` (HKDF-SHA256), `aead=1` (AES-128-GCM), `id=150`; das korrigiert eine frühere ChaCha20-Poly1305-Vermutung. Die Werte kommen vom Server und wurden bei 2.27.2.2 nicht erneut gelesen | Felder `found`; Schreibstelle `inferred` |
| `nc_prefs` | `encryption_secret_key`, `encryption_secret_key_list` (Rotationsmenge mit Key-IDs), `Base64(protobuf)` | `C268012u.A05()` aus einem vom Server gelieferten Metadaten-Key | `C268012u.A01()/A02()` ver-/entschlüsseln ClientContactMetadata; `A04()` löscht | `found` |
| `migration_export` | `/export/enc/prefetched/{owner, version, account_hash, server_salt, seed, last_fetch_time}` | `C29158Cld.A02()` aus einem Server-Export-Handshake | `A01()` leitet Export-Verschlüsselungs-Keys ab (`seed` Basismaterial, `server_salt` KDF-Salt); `A08()` löscht die Keys nach Abschluss | `found` |
| `wacrypto` | `signed_prekey_id_seed_migration_completed` (bool) | `CNV.A00()` lokale Migration | steuert die Legacy- vs. seedbasierte Generierung der Signal-Signed-Prekey-ID | `found` |
| `canonical_ent_credentials` | `fb_id`, `access_token`, `password`, `timestamp_ms`, `ttl_seconds`, `analytics_claim`, `user_lid` | `C29411Dn.A05` über `CanonicalUserCompanionDeviceManager.onCredentialsReceived(...)` (HTTP/JSON-Companion-Credential-Provisioning, Shim `C18180m0` = FBCredentialsStore) | `A00()` liest eine Credential-Struktur, abgesichert durch `A04()` (gespeicherte `user_lid` muss zur aktuellen Account-LID passen) und AB props. Meta-Account-Seite des Logins; die WhatsApp-Seite ist OPAQUE | `found` |
| `fb_credentials_prefs` | `pref_fb_user_credentials_encrypted` (verschlüsselter JSON-Blob), `pref_fb_user_certs_encrypted`, `pref_fb_canonical_credential_validation_status_<id>` | `C18190m1.A01()` aus demselben Provisioning-Pfad, verschlüsselt über `C18270m9.A01()` | `C18180m0.A03()` entschlüsselt; WAFFLE-/Accounts-Center-Link | `found` |
| `account_linking_prefs` | `pre_consent_bloks_integrity_{timestamp, disclosure_id, df_token, enc_token, jurisdiction}` (df/enc Base64; im Dump leer) | `C139275yi` (Handler `BloksPreConsentGraphqlIntegrityCheck`) aus einer XMPP-IQ-Antwort | `C118705Cl.A00()` speist die WAFFLE-Link-Validierung | `found` |
| `nta_bundle_cache` | `encrypted_bundle`, `eligibility_flags` (JSON-Proto), `data_checksum`, `wa_rpc_session_id`, `schema_version` (2), `cache_ttl_sec`, `last_refreshed_ts` | `NtaBundleCacheManager.A02` nach MEX `MexGetCacheableUnlinkedBundleApi.A00()` | `A04()` Preload; die TTL-Validierung `A00()` (`now - last_refreshed >= cache_ttl*1000`) steuert das verschlüsselte Nested-Account-Bundle | `found` |
| `mft_trusted_device_prefs` | `tdf_shared_prefs_key` (JSON: Gerätebindung + `family_device_id`) | `L0X` aus der GraphQL-Mutation `fbpay_create_authentication_ticket_based_factor` | Trusted-Device-Faktor | `found` |
| `bot_pki_crl_prefs` | `whatsapp_feature/crl-data`, `whatsapp_simple_signal/crl-data`, `crl-fetched-at`, `crl-next-update` | `DN7` aus einer Server-Cert-Delivery-IQ | Bot-PKI-Zertifikatskette + CRL (öffentliches CA-Material, Blobs ausgelassen) | `found` Key-Namen |
| `security_prefs` | Abschnitt 5.7 | `C24420AjD`, `C24044Ad3` | `C13700e6.A02(id)` steuert Privacy-Durchsetzung, Defense-Mode-UI, Eavesdrop-Erkennung | `found` |
| `device_capabilities` | `registered_devices` (Set von Companion-Geräte-JIDs), `chat_lock_support_level:<deviceJid>` pro Gerät, `member_tag_{sender,receiver}_enabled`, `contact_refresh_supported` | `C721936w.A03(Set)` im Pairing-Lebenszyklus; `C3FP.Bgx(DeviceJid, caps)` aus dem Protobuf des Device-Capabilities-Handshakes | `C721936w.A01()`; ints pro Gerät steuern die Durchsetzung von Chat-Lock und die Capability-UI. Linked-Device-Kontext: [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) | `found` |
| `companion_mode_prefs` | `primary_features` (StringSet), `previously_logged_out_from_primary`, `companion_syncd_critical_bootstrap_state` | `C25547B5w` (aus `primaryFeature_`-Protobuf-Flags), `C0SG` (Logout-Event), `C051408u` | Companion-Sync-/Bootstrap-Flags, signierte Identität | `found` |
| `acs_token_*` | ein einzelner Token-Eintrag pro ACS-Service | `AcsTokenRepository` | ACS-Auth pro Service | `found` Name; Inhalt nicht gelesen |

Weitere Dateien mit identifierartigen Werten (Key-Namen notiert, Werte nicht gelesen): `voip_prefs` (`previous_call_peer_id`, `previous_relay_call_uuid`), `pixel_besties` (`device_identifier`), `lacrima`, `music_prefs`, `com.whatsapp_preferences_light` (identitätsbezogene Keys oben).

---

## 7. AI ToS flag catalogue

Zwei Spiegelungen: `bonsai_prefs` speichert `ai_entry_point_<NAME>_TOS` (int, ToS-Versionsmarker `YYYYMMDD`) oder einfache Booleans; `startup_prefs` speichert `*_tos_accepted`-Booleans (Abschnitt 5.3). Owner `C4EV` (bonsai, 36.1); Startup-Klasse `X/1ec` (2.27.2.2).

| Ära | Namen | Tier |
|-----|-------|------|
| 34.4 (`bonsai_prefs`, 15 Keys) | `MASTER_TOS`, `AI_OPEN_GROUP_TOS`, `AI_OPEN_GROUP_DISCOVER_TOS`, `AGENT_TOS`, `AI_PRIVACY_TOS`, `INVOKE_TOS`, `SIDE_CHAT_TOS`, `AI_TEE_GROUP_TOS`, `AI_STUDIO_TOS`, `META_AI_SHORTCUT_TOS`, `AI_TEE_GROUP_DISCOVER_TOS`; Booleans `meta_ai_imagine_me_tos_accepted`, `ai_threads_post_compatible_setup_done`, `ai_inline_tos_rendered`, `ai_threads_companion_compatible` | `found` |
| 2.26.49.6 | `*_DISCOVER_TOS`-Einträge und ihre Startup-Flags entfernt; `AI_WORLD`, `IMAGINE_ME`, `GROUP_CALL_*`, `INCOGNITO` und regionale BR/US/EU-Varianten ergänzt; `bonsai_prefs` des 49.6-Geräts hat außerdem einen Key `bot_command_last_fetch_<jid>` pro Bot | `found` |
| 2.27.2.2 Enum `X/1mU` | enthält weiterhin `MASTER_TOS`, `AI_OPEN_GROUP_TOS`, `AGENT_TOS`, `AI_PRIVACY_TOS`, `INVOKE_TOS`, `SIDE_CHAT_TOS`, `AI_TEE_GROUP_TOS`, `AI_STUDIO_TOS`, `META_AI_SHORTCUT_TOS`, `AI_WORLD_TOS`, `IMAGINE_ME_TOS`, `INCOGNITO_TOS`, `AI_GROUP_CALL_*`, `WARP_TOS`, `*_INLINE_*` und BR/EU/UK/US-Varianten; null `DISCOVER_TOS`-Treffer im gesamten smali-Baum | `found`; regionale/Inline-Namen nicht erneut gelesen |
| 2.27.2.2 `BotInteractionType` (`com.whatsapp.bot.infra.core.tos`, smali_classes2) | `.enum` mit `$VALUES`-Größe 23 (0x17): 16 einfache Konstanten (`AGENT_TOS`, `AI_GROUP_CALL_{CALLEE,CALLER,START_CALL}_TOS`, `AI_OPEN_GROUP_TOS`, `AI_PRIVACY_TOS`, `AI_TEE_GROUP_TOS`, `AI_VOICE_FAB`, `AI_VOICE_WAVEFORM`, `AI_WORLD_TOS`, `INCOGNITO_TOS`, `MASTER_TOS`, `META_AI_IMAGINE_ME_NUX/TOS`, `SIDE_CHAT_TOS`, `SMB_MASTER_TOS`) + 7 Subklassen mit Konstantenkörper `X/1q5`..`X/1qB` (`AI_STUDIO_TOS`, `META_AI_SHORTCUT_TOS`, `INVOKE_TOS`, `WARP_TOS`, `AI_GROUP_AGENT_NON_INITIATOR_NUX`, `AI_GROUP_MUSE_INITIATOR_NUX`, `AI_HATCH_M2M_CONSENT`); 16 + 7 = 23. Ob 49.6 dieselbe Menge hatte, ist `unknown` | `found` / Delta `unknown` |

Hinweis: Ein früherer Research archive-Durchlauf las die Einzelwert-Klassen `X/1q5`..`X/1qB` als *nicht* zu `BotInteractionType` gehörig; die Nachprüfung hat das widerlegt (es sind Enum-Konstantenkörper mit `.super BotInteractionType`).

---

## 8. Telemetry and daily-metric prefs: shape

Der Katalog der 190 Dateien ist überwiegend Buchführung. Wiederkehrende Formen (`found` strukturell über den 193-Dateien-Scan, 36.1):

| Form | Beispiele | Inhalt |
|------|-----------|--------|
| Tägliche Rollup-Zähler | `*_daily_*`, `single_emoji_message_daily_logging_pref`, `transcription_daily_logger`, `qr_code_daily_prefs`, `vpa_daily_prefs` | `int`-Zähler + `long` des letzten Rollups |
| Sync-Backoff- / Last-Sync-Stempel | `contact_sync_prefs`, `mc_fetch_tracker`, `sticker_store_*` | `long` pro Sync-Domain |
| Impression- / QP-Tracking | `status_logged_qp_events`, `com.whatsapp.psa.qp_surface`, `aura_upsell_impression_prefs`, `username_pin_upsell_banner` | Event-ID-Mengen, Zeitstempel der letzten Anzeige (Rate-Limit) |
| JSON-Blobs pro Tag | `chat_message_engagement_pref`, `status_ranking_prefs` | JSON, geschlüsselt nach Kalenderdatum; Feldnamen `sent`, `received`, `min`/`p50`/`p75`/`p90`/`p95`/`max`; die Zählwerte sind echte Aktivität und werden nicht wiedergegeben |
| Sampling-/Config-Tabellen | `critical_event_client_prefs`, `field-stats-events-sampling`, `WAMO_PREFERENCES` | Ratentabellen aus AB props / Server |
| Thread-Interaction-Scoring | `thread_interaction_*` (8 Dateien, eine Factory `C48460Lfi`) | Engagement-Scores pro Domain + Erstellungszeitstempel + Sweep-Flag |
| Leere `<map/>`-Platzhalter | z. B. `about_consumption_daily_logger` im 36.1-Dump | keine Keys |

WAM-Event-Semantik: [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md).

---

## 9. Non-WhatsApp files

### 9.1 Third-party

`com.google.android.gms.appid`, `com.google.firebase.messaging`, `com.google.mlkit.internal`, `FirebaseHeartBeat<base64>`, `AwOriginVisitLoggerPrefs`, `WebViewChromiumPrefs` (6 Dateien, `3P`); `lacrima` ist `Meta` (Abschnitt 4.12).

### 9.2 Mod-owned files (WAEnhancer-style)

| Datei | Keys | Status |
|-------|------|--------|
| `WaGlobal` | `ghostmode`, `need_restart`, `pending_changes`, `ignored_version` | Einstellungsspeicher des Mods, von einem Xposed-Hook geschrieben; die Literale `ghostmode`/`WaGlobal` kommen in smali von 2.26.36.1 und 2.27.2.2 nirgends vor (`found`, nur Abwesenheit) |
| `UnobfuscatorCache`, `UnobfuscatorCacheStrings` | `wae_version_name`, `loadExpirationClass`; String-Resource-IDs | Laufzeit-Cache des Mods für die Deobfuskierung von Klassen/Strings |
| `sender_key_bucketing_rollback` | `manual_enabled`, `primcomp_enabled` | in der 36.1-Notiz als Mod-Artefakt eingestuft; bei 49.6/2.27.2.2 **widerlegt**: das Stock-smali `X/Gsl` / `X/EfQ` loggt `SenderKeyBucketingRollback/rollback detected primcomp=... manual=...`. Dateiname und beide Key-Namen sind in 49.6 und 2.27.2.2 keine String-Literale. Die Herkunft des Dateinamens bleibt `unknown`; die Lesart als Stock-Komponente ist `inferred` |

Der Datenroot von 36.1 stammte von einer gemoddeten Installation, daher dürfen diese Dateien nicht WhatsApp zugeschrieben werden. Keine der drei Dateien existiert auf dem 49.6-Gerät (weder Top-Level noch pro Account); das beweist nichts darüber, ob der Mod dort je installiert war (`unknown`). Siehe auch: [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md).

---

## 10. Version drift

### 10.1 File and key counts

| Version | Quelle | Top-Level-Dateien | Hinweise |
|---------|--------|-------------------|----------|
| 2.26.34.4 | Gerät | 190 | ursprünglicher Survey |
| 2.26.36.1 | Gerät | 193 | ergänzt v. a. `nta_bundle_cache`, `migration_export`, WAFFLE-Prefs |
| 2.26.49.6 | Gerät, Upgrade von 47.5 | 261 (+ 158 pro Account) | 87 neu, 14 dokumentierte Dateien verschwunden |
| 2.27.2.2 | nur smali | `unknown` | kein Datenroot |

`ab-props.xml` bei 2.26.49.6: 8.075 numerische Keys, 412 `<code>_expo_key`; Typen boolean 6.618, int 1.097, string 726, float 51, long 2, set 2 (34.4: 6.321 numerisch, boolean 5.180, int 891, string 242, float 36, long 3). `found`.

### 10.2 Changes (checked against 2.26.34.4 unless noted)

| Punkt | Änderung | Tier | Version |
|-------|----------|------|---------|
| `ab_table_init_prefs` / `pref_ab_table_last_completed_init_ver` | Datei entfernt; Zustand in `wa.db`-`wa_props`-Zeilen verlagert: `ab_table_last_completed_init_ver`, `ab_table_checkpoint_init_ver`, `ab_table_last_processed_id` (TEXT). Das sind der **Checkpoint des Adressbuch-Rebuilds** (`AbTableInitStore`), keine A/B-Experiment-Props. Das Literal `ab_table_last_completed_init_ver` steht in `AbTableInit$startRebuild$1` und `X/3Wd`; die Prefs-Literale existieren weder in Consumer noch in Business 2.27.2.2 | `found` | 49.6, 2.27.2.2 |
| `ab-prechatd-props` | ein Key bei 34.4, leere Map bei 49.6 | `found` | 49.6 |
| `ab-private-abprop` | 1 Key bei 34.4, 7 Keys bei 49.6 | `found` | 49.6 |
| `username_prefs` | `username_ever_reserved`, `username_fetched` fehlen, `username_ever_created` vorhanden | `found` | 49.6-Gerät |
| `interop_ui` | dokumentierte Key-Menge auf dem Gerät nicht vorhanden | `found` | 49.6-Gerät |
| `startup_prefs` | Menge der AI-ToS-Flags geändert (Abschnitt 7); `startup_migrated_version` 20 auf 21 | `found` | 49.6 / 2.27.2.2 |
| `syncd_prefs` | sechs Keys hinzugekommen (Abschnitt 5.4); Literale bei 2.27.2.2 zwischen Klassen verschoben, Key-Menge unverändert | `found` | 49.6 / 2.27.2.2 |
| Auf dem 49.6-Gerät entfernt | 14 dokumentierte Dateien, u. a. `ab_table_init_prefs`, `chat_lock`, `device_capabilities`, `instrumentation`, `switcher_prefs`, `ptv_prefs`, `tee_test_prefs` | `found` | 49.6-Gerät |
| Neu bei 49.6 | `hatch_*`, `muse_*`, `acs_token_WA_*`, `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*` | `found` (Namen) | 49.6-Gerät |
| Literal weiterhin in smali von 2.27.2.2 | `chat_lock`, `switcher_prefs`, `instrumentation`, `ptv_prefs`, `tee_test_prefs`, `device_capabilities` (jeweils in 1 bis 8 Klassen, Consumer und Business). Das Vorhandensein eines Literals zeigt nicht, dass die Datei angelegt wird; dem 49.6-Gerät fehlten sie. `chat_lock` und `device_capabilities` sind kurze generische Strings und können anderweitig verwendet werden | Literale `found`; Instanziierung `unknown` | 2.27.2.2 |

### 10.3 2.27.2.2 literal spot check

Anzahl der smali-Klassen, die den exakt gequoteten Namen enthalten, Consumer `com.whatsapp` / Business `com.whatsapp.w4b` (`found`, eigene Prüfung, 2026-12-31). Business zeigt dieselbe gemeinsame Pref-Schicht; die Inhalte wurden nicht per Diff verglichen.

| Name | Consumer | Business |
|------|----------|----------|
| `ab-props` | 13 | 13 |
| `keystore` | 8 | 8 |
| `chat_lock` | 8 | 8 |
| `device_capabilities` | 6 | 6 |
| `scam_detection_prefs` | 3 | 3 |
| `nc_prefs`, `voip_prefs` | 2, 2 | 2, 2 |
| `private_ai_prefs`, `switcher_prefs`, `instrumentation`, `ptv_prefs`, `tee_test_prefs` | je 1 | je 1 |
| `groupAbProps`, `security_prefs`, `chatCounts`, `thread_user_secret`, `usernames_prefs`, `fb_credentials_prefs`, `account_linking_prefs` | 2, 4, 5, 2, 2, 2, 2 | nicht geprüft |
| `wacrypto`, `nta_bundle_cache`, `canonical_ent_credentials`, `mft_trusted_device_prefs` | je 1 | nicht geprüft |
| `ab_table_init_prefs`, `WaGlobal`, `ghostmode` | 0 | 0 für `ab_table_init_prefs`; die übrigen nicht geprüft |

### 10.4 Multi-account layout (2.26.49.6 device, `found`)

Account-bezogene Prefs liegen in `accounts/<dir_id>/shared_prefs/` (158 Dateien, Verzeichnis `1013`); 155 dieser Namen existieren auch auf Top-Level. `syncd_bootstrapped_mutations` erscheint nur in der Kopie pro Account. Dateien, deren Namen zur reinen MultiAccount-Menge gehören (Abschnitt 2.1), müssen über `MultiAccountSharedPreferencesFactory` angelegt werden. Welche Dateien bei 2.27.2.2 pro Account und welche global sind, ist `unknown`.

---

## 11. Data-origin summary

| Herkunft | Dateien (repräsentativ) | Tier |
|----------|-------------------------|------|
| Server-Config / IQ / GraphQL / MEX | `ab-*`, `groupAbProps`, `route_selector_prefs`, `block_reasons_prefs`, `report_reasons_prefs`, `meta_ai_prefs`, `ai_subscription_prefs`, `tos_gating_prefs`, `nta_bundle_cache`, `account_linking_prefs`, `security_prefs` (Defense/Lockout), `bot_pki_crl_prefs`, `nc_prefs`, `migration_export`, `ohai_key_config` | `found`, wo eine Call-Site genannt ist, sonst `inferred` |
| Nutzereingabe / Einstellungen | `com.whatsapp_preferences_light` (Privacy, Schalter), `register_phone_prefs`, `bonsai_prefs`, `status_prefs`, `disappearing_mode_prefs`, `chat_lock` | `found` / `inferred` |
| Lokale Zähler / Tages-Rollups | Telemetrie-Dateien (Abschnitt 8), `stickers`, `chatCounts` | `inferred` |
| Native (`.so` über JNI) | Versiegelung des Client-Keys in `keystore`, `integrity_ai_inference_daily`, `delay_handler_*`, `embeds_prefs`, `ptt_prefs`, `offline_resume_metrics`, `daily_metrics_prefs`; Schreibstelle von `ohai_key_config` als nativ/inline `inferred` | gemischt |
| Companion-Provisioning (HTTP/JSON) | `canonical_ent_credentials`, `fb_credentials_prefs` | `found` |

---

## 12. Key distinctions

| Nicht verwechseln | Mit |
|-------------------|-----|
| `ab-props` (SharedPreferences, A/B-Experimentwerte nach Wire-Code) | `wa.db`-`wa_props`-`ab_table_*`-Zeilen (Checkpoint des Adressbuch-Rebuilds) |
| statische Noise-Keys in `keystore.xml` | Signal-Session-/Identity-Keys in `axolotl.db` (anderer Store, [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) Abschnitt 5) |
| `canonical_ent_credentials` (Meta-ENT-Credential, Companion-provisioniert) | OPAQUE-Passwort-Login (WhatsApp-Seite, [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md)) |
| `nta_bundle_cache` (WAFFLE-Account-Linking-Cache; NTA = Account-Linking-Client-Cache, in 36.1-Code aufgelöst) | jede Bedeutung von "NTA" im Sinne von Traffic-Analyse |
| `WaGlobal` / `Unobfuscator*` (Mod) | WhatsApp-Prefs |
| `outgoing_offer_tracker` (Payment-Angebote) | Call-Offers (`unacked_call_stanzas`, `voip_prefs`) |
| `com.whatsapp_preferences` (einfache Android-Datei, AB-Hashes) | `com.whatsapp_preferences_light` (identitätslastige Einstellungen, `C09E`) |
| `tos_gating_prefs` (Gating des Server-ToS-Fetch) | AI-ToS-Zustimmungs-Flags in `startup_prefs`/`bonsai_prefs` |
| reine MultiAccount-Pref-Namen | Namen, die die einfache Factory anlegen darf |

Fehlerfall: Wird ein reiner MultiAccount-Name über die Standard-Factory angelegt, schlägt das mit der Meldung `Pref not allowed to instantiate using SharedPreferencesFactory` fehl (Abschnitt 2.1).

---

## 13. Notes / limits

Nur statische Analyse; es wurde kein Traffic beobachtet, und nichts hier ist zur Laufzeit `tested`. Gerätebasierte Zeilen stammen aus Lesezugriffen auf lokale Datenroots, die nur Key-Namen betreffen (2.26.34.4, 2.26.36.1, 2.26.49.6); smali-Zeilen sind String-Literale und Klassenstruktur. Obfuskierte Klassen-IDs sind versionsspezifisch und wurden für 2.27.2.2 nicht neu aufgelöst (die IDs in den Abschnitten 4 und 6 sind 2.26.36.1, sofern nicht markiert). Das Owner/Writer/Reader-Inventar der 174 Dateien wurde durch einen automatisierten Multi-Pass-Trace auf 2.26.36.1 erstellt und nicht pro Zeile von Hand geprüft; nur die 15 sicherheitsrelevanten Dateien und die Mod-Dateien wurden es. Die Header-Version 2.27.2.2 spiegelt die Literal-Prüfungen der Abschnitte 5-7 und 10 wider; der Katalog selbst ist ein Geräte-Bild von 36.1 bis 49.6.

| # | Unknown / nicht erneut verifiziert | Tier |
|---|------------------------------------|------|
| 1 | Dateianzahl, Verteilung der Werttypen und Layout pro Account einer 2.27.2.2-Installation (kein Datenroot gelesen) | `unknown` |
| 2 | Owner-/Writer-/Reader-Klassen-IDs für 2.27.2.2 (rotiert; nur die in den Abschnitten 5-7 genannten IDs wurden gesehen) | `unknown` |
| 3 | Ob `ab-prechatd-props.xml` bei 2.27.2.2 leer ist | `unknown` |
| 4 | Dynamischer Aufbau von `username_fetched` (bei 49.6/2.27.2.2 kein Literal) | `unknown` |
| 5 | Herkunft des Dateinamens `sender_key_bucketing_rollback` und seiner zwei Keys | `unknown` |
| 6 | Schreibstelle von `ohai_key_config` (in Java nicht sichtbar) und die vom Server gelieferten Werte von `kem`/`kdf`/`aead` bei 2.27.2.2 | `unknown` |
| 7 | Ob der Mod auf dem 49.6-Gerät nie installiert war oder entfernt wurde | `unknown` |
| 8 | Ob `syncd_bootstrapped_mutations` der Action-Type-Liste in [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md) entspricht (kein Diff gemacht) | `unknown` |
| 9 | Ob 49.6 dieselben 23 `BotInteractionType`-Werte hatte; regionale BR/EU/UK/US- und `*_INLINE_*`-Namen von `X/1mU` nicht erneut gelesen | `unknown` |
| 10 | Semantik der `C00G(boolean,boolean,boolean)`-Factory-Flags und der speziellen Namensmengen `A00`-`A04` | `unknown` |
| 11 | Ob Dateien, deren Literale in 2.27.2.2 bleiben (`chat_lock`, `switcher_prefs`, `instrumentation`, `ptv_prefs`, `tee_test_prefs`, `device_capabilities`), noch angelegt werden | `unknown` |
| 12 | Inhalte, Keys und Zwecke der 87 bei 49.6 neuen Dateien (`hatch_*`, `muse_*`, `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*`); nur die Namen sind bekannt | `unknown` |
| 13 | Etwa 150 Keys von `com.whatsapp_preferences_light`, die im Research archive nicht aufgelistet sind | `unknown` |
| 14 | Business-spezifische Unterschiede in den Pref-Inhalten (nur das Vorhandensein der Literale verglichen; reine Consumer-Literale aus Abschnitt 10.3 in Business nicht geprüft) | `unknown` |
| 15 | Genauigkeit des automatisierten 174-Dateien-Inventars pro Zeile (Owner, Herkunft, Reader) | `inferred` |
| 16 | Zweck der Exposure-Keys `<code>_expo_key` und `mc_expo:*` über "Exposure-Logging-Token" hinaus | `inferred` |

Für diesen Report nicht gelesen: jeder Pref-Wert, binäre Cache-Inhalte, die SQLite-Schicht (siehe [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md)) und die Lacrima-/WatLS-Cache-Dateien.
