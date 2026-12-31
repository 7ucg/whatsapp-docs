<!-- src-sha1: 136385074686d1e665ee7b215e968106d3562959 -->
# WhatsApp Lokaler Speicher: Caches und Telemetrie — Full RE Report
**Version:** 2.27.2.2 | **Datum:** 2026-12-31
**Umfang:** Cache-Verzeichnisse auf dem Gerät (`cache/`, `no_backup/`, `app_webview/`, `app_qpl/`, kleine Bookkeeping-Verzeichnisse), QPL-Performance-Traces, VoIP-Metrikeinträge, Transport-Caches (Tigon, Fizz/mvfst, watls, Bloks, Flows), Crash-/ANR-Staging und die Telemetrie-Speicher in `files/` (Falco `FFLogger.sql`, Health-Counter, Lacrima, `app_state`): Orte, Formate, Aufbewahrung, was lokal gespeichert wird. Nur Struktur, keine Werte

---

## 1. Überblick

Dieser Report ist die Cache- und Telemetrie-Ergänzung zu [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (Datenbanken, Prefs, Backups, Wipe-Verhalten; dessen §9 und §10 geben die Kurzform des hier Detaillierten). Die WAM-Event-Pipeline steht in [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md), AB-Props in [WA_AB_PROPS.md](WA_AB_PROPS.md), die ausgelieferten nativen Libs in [WA_NATIVE_LIBS.md](WA_NATIVE_LIBS.md), Call-Signaling in [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md). Hier nicht wiederholt: SQLite-Schemata von `msgstore.db` und Verwandten, die Wipe-/Logout-Matrix, das SharedPreferences-Key-Inventar.

Die Evidenz stammt aus drei Quellen unterschiedlichen Alters. Jede Aussage nennt ihre Quelle, wenn sie nicht die Header-Version ist:

| Tag | Quelle | Was sie belegen kann |
|-----|--------|----------------------|
| 2.27.2.2 | Consumer-apktool-Smali + `Libs/*.so`-Strings (Research archive-Re-Verifikation 2026-12-30, Stichproben-Recheck per `rg` auf dem 2.27.2.2-Baum für diesen Report) | Klassen-/Feld-/Dateinamen-Literale, Format-Parsing-Code |
| 49.6 device | privater Strukturabzug einer 2.26.49.6-Installation (nur Datei-/Tabellen-/Spaltennamen) | Layout, Größen, Anzahlen bei diesem Build |
| 34.4 capture | Data-Root-Survey einer Testinstallation vom 2026-08-28 (Ära 2.26.34.x) | ursprüngliche Layouts, Byte-Formate kleiner Dateien |

Nichts in diesem Report ist `tested` (kein Codepfad wurde ausgeführt). Für 2.27.2.2 existiert kein Geräte-Data-Root, daher ist jede Größe, Anzahl und jeder Verzeichnisinhalt unten für 2.27.2.2 `unknown`, sofern nicht anders angegeben. Die gesamte Analyse ist statisch.

| Speicher | Pfad (unter Data Root) | Format | Eigentümer | Im Backup | Abschnitt |
|----------|------------------------|--------|------------|-----------|-----------|
| QPL traces | `cache/qpl/qpl_<ver>_0.txt` | NDJSON | Meta QPL (`libqpl.so`, Java-Writer) | nein (Cache) | 3.1 |
| QPL sampling config | `app_qpl/qpl_sampling_config_v2.<hash>` | Java-Serialisierung | Meta QPL / Falco-Directive | `unknown` | 3.2 |
| VoIP metric records | `cache/voip/*.json` | JSON-Fragment, nackte Ganzzahl in erster Zeile | `libwhatsapp.so` Call-Stack | nein (Cache) | 4 |
| Tigon transport caches | `cache/tigon_http_client/`, `cache/tigon_cache/` | Binär-Blobs | Meta Tigon/Fizz/mvfst | nein (Cache) | 5.1 |
| watls session cache | `cache/watls-sessions` | JSON + Java-serialisierter PSK | WhatsApp `com.whatsapp.net.tls13` | nein (Cache) | 5.2 |
| Bloks component cache | `cache/bloks_entrypoints_shared_templates_session_scoped/` | Blob + Java-serialisierte Metadaten | Instagram-abgeleitete Bloks-Bibliothek | nein (Cache) | 5.3 |
| Flows entrypoint cache | `cache/FLOWS_ENTRYPOINT_METADATA_CACHE/` | größenbegrenzter Disk-Cache | WhatsApp Flows | nein (Cache) | 5.4 |
| Image / thumbnail / sticker caches | `cache/thumb_decoded_cache`, `webp_static_cache`, `stickers_cache`, ... | Bild-Binaries | WhatsApp UI | nein (Cache) | 6 |
| WorkManager DB | `no_backup/androidx.work.workdb` | SQLite WAL | AndroidX | per Design ausgeschlossen | 7.1 |
| Embedded WebView profile | `app_webview/` | Chromium-Profil-Layout | In-App-Browser | `unknown` | 7.2 |
| Account registry, module/DSO bookkeeping | `app_account_switching/`, `modules/`, `lib-assets/`, `app_light_prefs/` | JSON / Text / Flag-Bytes | WhatsApp | `unknown` | 8 |
| Crash / ANR staging | `cache/Crash Reports/`, `crash_upload/`, `minidumps/`, `app_minidumps/` | Dumps, Hash-Liste | Crash-Reporter | nein (Cache) / `unknown` | 9 |
| Falco event store | `files/falco/FFLogger.sql` (+ WAL) | SQLite | `libffsingletonmerged.so` | `unknown` | 10 |
| Falco health counters | `files/falco/fflogger_health_counters.bin`, `hc_v2/` | längenpräfigierte Records | `libffsingletonmerged.so` | `unknown` | 10.5 |
| Lacrima experiment cache | `files/lacrima/experiments.bin` | binär, CRC32-Trailer | `liblacrimajni.so` + Java | `unknown` | 11 |
| App lifecycle tombstone | `files/app_state/<slot>` | nullbyte-aufgefüllter Text | `UiNavigationPersistenceManager` | `unknown` | 12 |

### 1.1 Backup- und Eviction-Klassen (found, Android-Framework-Semantik)

| Klasse | Directory-API | Eviction- / Backup-Verhalten |
|--------|---------------|------------------------------|
| Cache | `getCacheDir()` → `cache/` | das OS darf jederzeit löschen; nie Teil des Android-Auto-Backups |
| No-backup | `getNoBackupFilesDir()` → `no_backup/` | nie gesichert, nicht evictet |
| Private files | `getFilesDir()` → `files/` | bleibt bis zum Wipe; Backup-Einbezug richtet sich nach den Manifest-Regeln in [WA_LOCAL_STORAGE.md §7.4](WA_LOCAL_STORAGE.md) |
| App dirs | `getDir(<name>)` → `app_<name>/` | gleiche Klasse wie `files/` |

---

## 2. Data-Root-Layout der Cache-/Telemetrie-Teile

```
<data root>/
├── cache/                      OS-evictable (43 subdirs, 14.9 MB on the 49.6 device; ~35 / 5.2 MB at 34.4)
│   ├── qpl/                    QPL NDJSON traces
│   ├── voip/                   call metric records
│   ├── tigon_http_client/  tigon_cache/   transport caches
│   ├── watls-sessions          TLS 1.3 PSK cache
│   ├── bloks_entrypoints_shared_templates_session_scoped/
│   ├── FLOWS_ENTRYPOINT_METADATA_CACHE/
│   ├── Crash Reports/ANR Variations/
│   └── thumb_decoded_cache/ webp_static_cache/ stickers_cache/ ...
├── no_backup/                  WorkManager DB, GMS marker
├── app_webview/                Chromium profile of the in-app browser
├── app_qpl/                    QPL sampling configs
├── app_account_switching/  modules/  lib-assets/  app_light_prefs/
├── files/
│   ├── falco/                  FFLogger.sql, fflogger_health_counters.bin, hc_v2/
│   ├── lacrima/                experiments.bin (+ .lock)
│   ├── app_state/              lifecycle tombstone
│   └── wam/                    WAM runtime dir (see WA_WAM_ANALYTICS.md)
└── accounts/<dir_id>/          per-account root: cache, databases, files, no_backup, shared_prefs
```

Sekundäre Konten halten eigene `cache/`, `files/` und `no_backup/` unter `accounts/<dir_id>/` (found, 49.6 device: Verzeichnis `1013` hielt etwa 169 MB; `1008`/`1009` waren nahezu leere Skelette). Welche der unten genannten Cache-Klassen pro Konto dupliziert sind, ist `unknown`.

---

## 3. QuickPerformanceLogger (QPL)

QPL ist Metas Android-Framework zur Performance-Instrumentierung. Es ist unabhängig von WAM: WAM definiert Analytics-Events, QPL zeichnet zeitgestempelte Marker-Traces auf und hat eine eigene Sampling-Config. Kein Hinweis, dass eines den Transport des anderen nutzt (found: Abwesenheit im untersuchten Code/den Daten, `inferred`, dass sie unabhängig sind).

### 3.1 `cache/qpl/qpl_<version>_0.txt` (found, 2.27.2.2-Writer-Literale; Layout aus 34.4 / 49.6)

Zeilenweise getrenntes JSON, eine Datei pro App-Version (49.6 device: `qpl_2.26.47.5_0.txt` 109 KB / 143 Zeilen und `qpl_2.26.49.6_0.txt` 42 KB / 53 Zeilen; 34.4: zwei Dateien von etwa 14 KB und 22 KB, 46 Records in der größeren). Writer ist der QPL-Dateisystem-Writer (`X/0C7` in 2.27.2.2; `X/0C3` in 49.6; nur Locator). Die Dateinamen-Teile `qpl` und `qpl_` sind dort Literale.

Zeile 1 (Header): `{"app_version":"<x.y.z.w>","app_build_number":<int>}`.

| Key | Typ | Bedeutung |
|-----|-----|-----------|
| `marker_id` | int | QPL-Marker-ID (auch Literal in `X/1fs`) |
| `instance_id` | int | Instanz dieses Markers |
| `action_id` | int | terminale Aktion des Markers |
| `method` | string | Sampling-Methode, beobachteter Wert `random_sampling` |
| `per_user` | literal in writer | als Key-String in 2.27.2.2/49.6 vorhanden; ob in jedem Record ausgegeben, ist `unknown` |
| `sample_rate` | number | angewandte Sampling-Rate |
| `duration_ns` | int | Marker-Dauer |
| `wa_ab_key2`, `wa_ab_expo_key` | CSV string | für den Marker aktive AB-Prop-Keys / Exposure-Keys |
| `points[]` | array | `{name, time_since_start_ns}`-Zeitleiste; beobachtete Namen `request_start`, `request_end`, `decoding_start`, `decoding_end` |
| `annotations` | object | beobachtet `operation_name`, `data_format`, `doc_id` (Strings) |
| `annotations_bool` | object | beobachtet `has_data`, `is_pando` |

Beobachtete Inhaltsklasse (34.4): GraphQL/MEX-Request-Timing-Marker, d. h. ein clientseitiger Netzwerk-Request-Performance-Trace, geschlüsselt über `doc_id` ([WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md)). `inferred` aus den Annotationen `operation_name` / `doc_id` und den `points`-Namen. Ob Nicht-Netzwerk-Marker geschrieben werden, ist `unknown`. Rotation / Pruning-Policy alter Versionsdateien ist `unknown` (auf dem 49.6 device koexistierten zwei Versionen).

### 3.2 `app_qpl/qpl_sampling_config_v2.<64-hex-hash>` (found)

| Eigenschaft | Wert | Quelle |
|-------------|------|--------|
| Namensmuster | `qpl_sampling_config_v2.%s` (`%s` = 64-Hex-Hash); `qpl_sampling_config_v2_%s` taucht zusätzlich in `FFSamplingBridgeJava` auf (2.27.2.2; neu ggü. 49.6 ist `unknown`) | 2.27.2.2 smali (`X/XeS`, `FFSamplingBridgeJava`) |
| Container | `java.io.ObjectInputStream`, Magic `AC ED 00 05` | 34.4 capture + smali |
| Erstes Feld | `int` Config-Version, gegen eine unterstützte Version geprüft (`unsupported config version %d`) | 2.27.2.2 smali |
| Log-Tag / Fehler | `QPLConfig`; `Failed to deserialize config - file may be corrupted` | 2.27.2.2 smali |
| Zugehörige Directive | `com.facebook.logginginfra.falco.SetQPLConfigDirective` (HyperThrift-Falco-Directive, in der Config mitgeführt) | 2.27.2.2 smali |
| Dateianzahl / Größe | 4 Dateien, 6,5 bis 7,4 KB (34.4); 5 Dateien, 6.559 bis 8.986 B (49.6 device) | captures |
| Lesbares Vokabular | `revision_id`, `style_type`, `session_id`, `effect_instance_id`, `min_version`, `model_type`, `product_session_id`, `version` | 34.4 strings |

Das Vokabular liest sich als Kamera-/AR-Effekt-Sampling-Konfiguration (`inferred`: die Feldnamen `effect_instance_id`, `model_type`, `style_type`). Sample-Rate-Werte pro Marker wurden nicht deserialisiert (`unknown`).

**Sensitivität (found, 34.4 capture):** Die extrahierten Strings aller vier Configs enthielten aktive tokenförmige Strings und eine numerische Geräte-/Session-Kennung, offenbar aus einem Auth-Context-Objekt, das neben den Sampling-Regeln serialisiert wurde (Ursache `inferred`). `app_qpl/` wie ein Credentials-Verzeichnis behandeln; keine Werte werden hier wiedergegeben. Ob 49.6-/2.27.2.2-Configs noch Token-Strings einbetten, wurde nicht geprüft.

---

## 4. `cache/voip/*.json`: Call-Metrikeinträge auf dem Gerät

Lokaler, evictbarer Speicher für Anrufqualität und Anrufverlauf, geschrieben vom nativen Call-Stack (`libwhatsapp.so`). Record-Typ- und Feld-Strings sind in der 2.27.2.2-Lib vorhanden (found: `WA_STORAGE_ROOT_NODE`, `WA_STORAGE_TIMESTAMP`, `kCallingHistoryDialRecordType`, `kCallingHistoryCallStateV1RecordType`, `kAudioDeviceRestartRecordType`, `detailed_transport_record`, `call_self_ip_str_hashed`, `uaqc_record`, `wa_voip_history`).

**Dateiformat (found, 34.4 capture):** trotz der Endung kein Standard-JSON. Die erste Zeile ist eine nackte Dezimalzahl (10-stellige Werte beobachtet; Bedeutung, Länge oder Prüfsumme, ist `unknown`), danach ein JSON-Fragment ohne umschließende Klammern:

```
<int>
"WA_STORAGE_ROOT_NODE": { "<RecordType>": { "WA_STORAGE_TIMESTAMP": "<unix-ms>", "<field>": "<string>", ... }, "<RecordType>": { ... } }
```

Alle Werte, auch Zahlen, sind als Strings in Anführungszeichen abgelegt.

| Datei | Beobachtete Record-Felder (34.4) | Auf 49.6 device |
|-------|----------------------------------|-----------------|
| `detailed_transport_record_record.json` | `call_self_ip_str_hashed`, `call_peer_ip_str_hashed` (gehasht, keine Roh-IPs), `p2p_enabled`, `video_tx_bitrate`, `video_rx_bitrate`, `call_avg_rtt` / `call_min_rtt` / `call_max_rtt`, `video_tx_pkt_loss_pct` | absent |
| `kAudioDeviceRestartRecordType_record.json` | `audio_device_preference`, `is_fatal_error` | absent |
| `kCallingHistoryCallStateV1RecordType_record.json` | `call_participants_identifier`, `call_participants_num`, `call_end_reconnecting`, `call_end_by_user_hangup`, `call_duration_ms` | vorhanden |
| `kCallingHistoryDialRecordType_record.json` | gleicher Wrapper, Anrufverlauf des Dial-Pfads (2,2 KB bei 34.4; Felder nicht aufgezählt) | vorhanden |
| `uaqc_record_record.json` | gleicher Wrapper, Call-Quality-Record (2,9 KB bei 34.4; Felder nicht aufgezählt; Auflösung von `uaqc` ist `unknown`) | absent |
| `wa_voip_history.json` | `call_participants_identifier`, `call_participants_num` | vorhanden |

Sechs Dateien bei 34.4 (202 B bis 2,9 KB), drei auf dem 49.6 device. `call_participants_identifier` ist ein Gruppierungswert pro Anruf; ob er auf eine JID zurückführbar ist, ist `unknown`. Dieser Speicher enthält lokale Metriken, getrennt von den Signaling-Nachrichten in [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md). Ob diese Records ein WAM-Call-Event speisen (zum Beispiel `WamCall`, [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md)), ist `unknown`.

---

## 5. Netzwerk- und Komponenten-Caches

### 5.1 Tigon / Fizz / mvfst (`cache/tigon_http_client/`, `cache/tigon_cache/`)

Tigon ist Metas HTTP/QUIC-Client-Stack. `tigon_http_client` ist ein Literal in Smali (`X/1gD`, auch `tigon_http_client_dgw`); `tigon_cache` wird von `TeeTigonHttpClient` über `File(getCacheDir(), "tigon_cache")` gebaut (2.27.2.2, found). Die Resumption-Dateinamen `mvfst_resumption_fizz` und `secure_tcp_resumption_fizz` sind Strings nur in `libwhatsappmerged.so`, nicht in der neuen `libdgw-tigon-service.so` (found, 2.27.2.2).

| Datei | Rolle | Größe 34.4 | Größe 49.6 device | Tier |
|-------|-------|------------|-------------------|------|
| `tigon_http_client/dns` | Hostname + Zeitstempel + TTL-förmige Felder; lesbare Hosts sind WhatsApp-CDN-/API-Namen (`whatsapp.com`, `static.whatsapp.net`, `scontent.whatsapp.net`, `mmg.whatsapp.*`, `media-*.cdn.whatsapp.net`) | 635 B | 928 B | found (Namen); Feldgrenzen `unknown` |
| `tigon_http_client/mvfst_resumption_fizz` | QUIC-Session-Resumption-Cache (mvfst/Fizz) | 4,9 KB | 7.164 B | found (Name); Inhalt `inferred` als TLS/QUIC-Tickets |
| `tigon_http_client/secure_tcp_resumption_fizz` | TCP-TLS-1.3-Session-Resumption-Cache (Fizz) | 708 B | 1.408 B | gleich |
| `tigon_cache/dns` | zweiter DNS-Cache | n/a | 302 B | found (49.6) |
| `tigon_cache/secure_tcp_resumption` | zweiter Resumption-Cache | n/a | 686 B | found (49.6) |

Die Resumption-Blobs sind standardmäßig sensitiv (`inferred`: sie halten Session-Ticket-Secrets); nicht dekodiert und nicht ausgezogen. Der Inhalt beider Verzeichnisse in 2.27.2.2 ist `unknown`.

### 5.2 `cache/watls-sessions`: WhatsApp-TLS-1.3-PSK-Cache

Vollständige Beschreibung in [WA_LOCAL_STORAGE.md §9.2a](WA_LOCAL_STORAGE.md); hier nur das Delta. Code: `X/0nU` (`WtPersistentSessionCacheImpl`, Log-Tags `readSession`, `putSession`, `removeSession`, `getCacheDir`) in 2.27.2.2.

| Aspekt | 34.4 capture | 2.27.2.2 code (found) |
|--------|--------------|-----------------------|
| Ort | `cache/watls-sessions` als eine Datei, Name = Base64 von `<sni>#<port>#<cipher>` | Verzeichnis `watls-sessions` unter `getCacheDir()`; auf dem 49.6 device war es ein **leeres Verzeichnis** |
| JSON | `{sni, port, cipher, psks[]}` | ergänzt `certs[]` aus `{type, data}` (Zertifikatstyp + kodierte Bytes) |
| PSK-Klasse | `com.whatsapp.net.WatCache$WsPsk` | `com.whatsapp.net.tls13.WtCachedPsk`, `serialVersionUID` 0x5084d15; kein `WatCache`-String mehr vorhanden |
| PSK-Felder | `psk`, `certsIssuer`, `ticketAgeAddend`, `ticketIssueTime`, `ticketLifetime`, `maxEarlyDataSize`, `useTestTime`, `sni`, `cipher` | `pskVal` (byte[]), `ticket` (byte[]), `certsID` (byte), `ticketAgeAdd`, `ticketIssuedTime`, `ticketLifetime`, `maxEarlyDataSize`, `useTestTime`, `sni`, `cipher` |

Das On-Disk-Layout in 2.27.2.2 (Dateibenennung, JSON-Inhalt) ist `unknown`: der Code schreibt dieselben Keys, aber es wurde keine befüllte 2.27.2.2- oder 49.6-Instanz beobachtet. Die PSK-Secret-Bytes sind aktives Schlüsselmaterial und werden nicht transkribiert.

### 5.3 Bloks-Component-Query-Cache (`cache/bloks_entrypoints_shared_templates_session_scoped/`)

| Element | Wert | Tier |
|---------|------|------|
| Layout | ein hash-benannter Blob (24 KB bei 34.4) + `__disk_metadata`; Unterverzeichnis `__out_of_scope__/` bei 34.4; Unterverzeichnisse `1013/` und `__out_of_scope__/` auf 49.6 (nur Metadatendatei) | found (captures) |
| Metadaten-Klasse | `com.instagram.common.bloks.componentquery.cache.DiskCacheMetadata` (Java-serialisiert; `smali_classes6` in 2.27.2.2) | found |
| Felder | `responseCreatedTimestampMs` (long), `responseWallClockTimestampMs` (long, neu seit 49.6), `resources` (`BloksComponentQueryResources`); `toString` nennt weiterhin nur das erste | found (2.27.2.2) |
| `__disk_metadata`-Größe | 332 B bei 34.4; 26 B auf dem 49.6 device (beginnt mit `AC ED 00 05 73 72`, zu kurz für das vollständige Objekt) | found; Grund für den Größenrückgang `unknown` |

Die `com.instagram.*`-Paketnamen zeigen, dass die Bloks-Bibliothek gemeinsamer Instagram-/Meta-Code ist, nicht WhatsApp-spezifisch (found). Server-driven-UI-Kontext in [WA_SERVER_DRIVEN_UI.md](WA_SERVER_DRIVEN_UI.md).

### 5.4 `cache/FLOWS_ENTRYPOINT_METADATA_CACHE/`

| Element | Wert | Tier |
|---------|------|------|
| Code | `X/EK6` baut `File(getCacheDir(), "FLOWS_ENTRYPOINT_METADATA_CACHE")` mit 1-MiB-Obergrenze (`0x100000`) über eine Closeable-Cache-Klasse (`X/HXx`) | found (2.27.2.2) |
| Keys | `FLOW_ENTRY_POINT`, `CLICK_SEQUENCE_NUMBER`, `AD_CONTEXT` | found (2.27.2.2) |
| On-Disk (34.4) | zwei hash-benannte 105-Byte-Einträge + `journal` im Format `libcore.io.DiskLruCache` (Magic-Zeile, Version `1`, `DIRTY`/`CLEAN <key> <size>`) | found (34.4) |
| On-Disk (49.6 device) | Verzeichnis fehlt | found |
| Dass die Klasse ein `DiskLruCache` ist | über das Journal-Format bei 34.4; für 2.27.2.2 nur `inferred` (Klasse nicht durch diesen String benannt) | `inferred` |

Hält Metadaten für WhatsApp-Flows-Entry-Points (Ad-Click-/CTWA-Kontext-Keys per Name; Semantik `inferred`).

---

## 6. Medien- und Bild-Caches (`cache/`)

Nur Struktur und Namen; Bildinhalte wurden nicht geöffnet. Hash- oder ID-benannte Binaries.

| Verzeichnis | Inhaltsklasse | Größe / Anzahl | Tier |
|-------------|---------------|----------------|------|
| `thumb_decoded_cache` | dekodierte Thumbnails, Disk-LRU **52.428.800 B (50 MiB)** (`0x3200000` neben dem Namen; `X/Gtc` in 2.27.2.2) | 27 Dateien bei 34.4 | found |
| `webp_static_cache` | statisches webp (Sticker/Emoji) | 45 Dateien bei 34.4 | found (Name) |
| `stickers_cache`, `stickers_preview_images` | Sticker-Daten und Vorschauen | `unknown` | found (Name) |
| `Profile Pictures/` | `.jpg`, benannt nach einer nackten numerischen ID, kontobezogen | 4 Dateien bei 34.4; numerisches Schema `unknown` (JID/LID-abgeleitet ist `inferred`, unbestätigt) | found |
| `ProfilePictureTemp/`, `avatar-temporary/` | Staging | leer bei 34.4 | found |
| `interop_image_cache` | Bild-Cache für Interop-Chats | 4 Dateien bei 34.4 | found (Name) |
| `music_album_artwork`, `ar_effects_cache`, `mlkit_docscan_ui_client` | Artwork, AR-Effekt-Assets, ML-UI-Assets für Dokumentenscan | `unknown` | found (Name) |
| `WebView` | HTTP-Cache des System-WebView, getrennt von `app_webview/` | `unknown` | found (Name) |
| `.facebook_cache` (75 Dateien), `ai_presets_thumbnails`, `LARGE_ML_MODEL`, `pathfinder`, `events`, `event_cover_images`, `hatch_workspace_thumbs`, `lottie_network_cache` | neu auf dem 49.6 device ggü. 34.4 | Anzahlen `unknown` außer `.facebook_cache` | found (49.6 device) |
| `hatch_space_images`, `meta_ai_thread_photo_uploads`, `ML_MODEL` | aus Code in [WA_LOCAL_STORAGE.md §9.2](WA_LOCAL_STORAGE.md) benannt | `unknown` | found (code) |
| `account_report`, `crash_upload`, `minidumps`, `SSLSessionCache`, `simple_db_migration`, `export_*` (`export_chats`, `export_gdpr`, `export_personal_dyi`, `export_business_dyi`, `export_business_activity`, `export_chat_folder`), `flows_responses`, `bk_cache_dir` | Staging-Verzeichnisse, leer bei 34.4 (`bk_cache_dir` hielt ein 31-Byte-`journal`); Zweck aus Namen, `inferred` | leer | found (Namen) |

Lose Dateien nur bei 34.4: sechs numerisch benannte `.tmp`-Dateien (514 bis 744 B) und `MessageHistory.db.lck` (0 B); beide fehlen auf dem 49.6 device. `MessageHistory.db.lck` kommt in 2.27.2.2 weder in Smali noch in Assets vor und gilt als nicht stock (siehe §8.2). Persistente Medien (der `Media/WhatsApp <Category>/`-Baum) sind kein Cache: [WA_LOCAL_STORAGE.md §9.4](WA_LOCAL_STORAGE.md).

---

## 7. `no_backup/` und `app_webview/`

### 7.1 `no_backup/` (found, 34.4 und 49.6 device: genau diese Einträge, 632 bis 640 KB)

| Datei | Inhalt | Warum hier |
|-------|--------|------------|
| `androidx.work.workdb` (+ `-shm`, `-wal`) | AndroidX-WorkManager-SQLite-DB (aufgeschobene Hintergrundjobs), WAL-Modus; 112 KB + 32 KB + 495 KB bei 34.4 | ein wiederhergestelltes Gerät darf keine Jobs einer früheren Installation fortsetzen (Begründung `inferred`) |
| `com.google.android.gms.appid-no-backup` | 0-Byte-Play-Services-Marker | übliche GMS-Konvention (Instance-ID darf nicht wiederhergestellt werden); kein WhatsApp-Code |

### 7.2 `app_webview/`: app-privates Chromium-Profil des In-App-Browsers

Standard-Chromium-WebView-Datenverzeichnis (Profil `Default/`), getrennt vom System-Cache `cache/WebView`. Der vorhandene IndexedDB-Origin ist `https_flows.whatsapp.net_0`, das Profil hat also WhatsApp-Flows-Seiten geladen (found). Kontext zu injizierten Skripten: [WA_SERVER_DRIVEN_UI.md](WA_SERVER_DRIVEN_UI.md) und das Research archive-Thema `in-app-browser-scripts`.

| Pfad | Inhalt | Beobachteter Zustand |
|------|--------|----------------------|
| `Default/Cookies` (+ `-journal`) | SQLite-Cookie-Store (Schema nicht gedumpt) | vorhanden |
| `Default/IndexedDB/https_flows.whatsapp.net_0.indexeddb.leveldb/` | LevelDB-IndexedDB für den Flows-Origin | winzig (größte Datei 208 B bei 34.4) |
| `Default/Local Storage/leveldb/`, `Default/Session Storage/` | Web-Storage-LevelDBs | nahezu leer |
| `Default/PersistentOriginTrials/`, `Default/Shared Dictionary/`, `Default/shared_proto_db/` (+ `metadata/`), `Default/WebStorage/QuotaManager` | Chromium-Feature-Stores | leer / nahezu leer |
| `Default/Preferences` | JSON; bei 34.4 90 B mit nur `aw_client_hints_cached_per_origin_map` für `https://flows.whatsapp.net` (Liste numerischer UA-Hint-Codes) | auf 49.6 nicht mehr 90 B |
| `Default/blob_storage/<uuid>` | Chromium-Blob-Store | neu auf dem 49.6 device |
| `last-exit-info` | JSON `{"version":2,"dataArray":[{"pid","timeMillis","appState"}]}`; WebView-Bookkeeping für sauberes Beenden | 81 B bei 34.4 |
| `pref_store` | JSON: `android_webview.last_known_app_cache_quota`, `profile.list`, `uninstall_metrics.installation_date2`, `user_experience_metrics.low_entropy_source3` (Chromium-Low-Entropy-UMA-Seed, per Design keine stabile Geräte-ID) | 196 B bei 34.4 |
| `webview_data.lock` | 18-Byte-Lock-Marker | vorhanden |

49.6 device: 45 Dateien, 240 KB, alle genannten Teile vorhanden. Das ist Chromiums eigener Zustand, kein WhatsApp-Code; Cookie-/IndexedDB-Inhalte wurden nicht gelesen.

---

## 8. Kleine Bookkeeping-Verzeichnisse

### 8.1 Dateien und Formate

| Pfad | Format | Inhalt (nur Namen) | Tier |
|------|--------|--------------------|------|
| `app_account_switching/accounts` | JSON, 224 B (34.4), 354 B (49.6 device) | `allAccounts[]` (jeweils ein JSON-String mit escaptem JSON), `current_max_multi_account_unique_dir_id`; pro Konto `dir_id`, `lid`, `jid`, `name`, `username`, `is_external_media_location_user_scoped`; 49.6/2.27.2.2 ergänzen `is_logged_out`, `logged_out_timestamp_ms`, `logout_reason` (`USER_INITIATED`, `FORCED_REGISTRATION` als Strings), `paymentsOnboardedLid` (`X/18L` `AccountsRegistryFile` readJson/writeJson in 2.27.2.2) | found |
| `app_account_switching/active_account` | 0 B bei 34.4 und 49.6 | aktive Dir-ID gemäß [WA_LOCAL_STORAGE.md §9.3](WA_LOCAL_STORAGE.md) | found |
| `modules/usage_log` | eine CSV-artige ASCII-Zeile pro Modul | `<module>,last_fg_ver:<v>,first_entry_time:<unix-ms>,last_fg_result:<result>` (`X/0sK` `LoggingMetadataStore` Literal `usage_log`) | found |
| `modules/i18n_<lang>_<64-hex>/lib-compressed` | komprimiertes Locale-Ressourcenmodul | `i18n_de` bei 34.4; `i18n_de` und `i18n_en` auf dem 49.6 device | found (Namen) |
| `lib-assets/dso_deps` | 220 B, gemischt binär/Text | Installationspfad von `base.apk` unter `/data/app/~~<random>/...`, gegen den die DSO-Auflösung berechnet wurde | found |
| `lib-assets/dso_lock` | 0-B-Lock-Marker | n/a | found |
| `lib-assets/dso_state` | 1 Byte (`0x01` auf dem 49.6 device) | Status-Flag | found |
| `app_light_prefs/com.whatsapp/AppModules::Uninstall` | 5 B binär | Flag-Datei; `AppModules::*`-Keys und `last_fg_ver`, `first_request_ver`, `first_entry_time`, `last_fg_result` in `X/0sM` | found (Namen); Layout `inferred` als rohes Bitset/Boolean |

DSO-Namen (`dso_state`, `dso_lock`, `dso_deps`) sind Literale in `X/OeX`, `X/OET`, `X/MUK` (2.27.2.2). Das ist das Bookkeeping des Modulsystems für dynamisches Laden nativer Bibliotheken, keine Nutzerdaten.

### 8.2 Artefakte, die nicht Stock sind

| Artefakt | Warum ausgeschlossen | Tier |
|----------|----------------------|------|
| `devtrace_logs/r<N>.jsonl` (`eventType":"hook_config_loaded"`, `payload:{hookCount, packageName}`), `wae_stanzas.txt`, `MessageHistory.db.lck` | WAEnhancer-Xposed-Modul-Diagnosedaten, gesehen im 34.4 capture; keiner der Strings kommt in 2.27.2.2 Smali oder Assets vor. Nur Abwesenheitsevidenz: "nicht im Stock-APK", kein Beweis über den Mod. Siehe [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md) | found (absence) |

Keines davon existiert im Data Root des 49.6 device, und dort wurden keine Mod-Dateien beobachtet (found).

---

## 9. Crash-, ANR- und Log-Puffer

Log-Dateien und Minidump-Staging stehen in [WA_LOCAL_STORAGE.md §10.1](WA_LOCAL_STORAGE.md) (`files/Logs/whatsapp.log`-Rotation zu datierten `.gz`, `app_minidumps/`, `crash_upload/`, `anr_report_<n>.dmp`). Ergänzungen aus diesem Survey:

| Element | Beobachtung | Tier |
|---------|-------------|------|
| `cache/Crash Reports/ANR Variations/<hash>` | kleine Textdatei: 5 kommagetrennte `<hex>-<hex>`-Tokens (34.4); eine 92-B-Datei ist auf dem 49.6 device weiterhin vorhanden; kein Stacktext oder Symbole; die Lesart als Gruppierungsschlüssel (Deduplizierung ähnlicher ANRs vor dem Upload) ist `inferred` | found (Layout); Zweck `inferred` |
| Herkunft von `ANR Variations` | der String kommt in 2.27.2.2 Smali nicht vor; wahrscheinlich Framework oder nativ, nicht behauptet | `unknown` |
| `cache/crash_upload`, `cache/minidumps`, `cache/account_report` | leer bei 34.4; Staging-Zweck aus Namen | found (Namen) |
| WebView `last-exit-info` | WebView-seitiger Clean-Exit-Record (7.2) | found |
| QPL traces | Timing-Marker, keine Crash-Daten (§3.1) | found |

Ob Crash-/ANR-Dateien JIDs oder Nachrichteninhalt enthalten, wurde nicht untersucht (`unknown`). Der WAM-gesteuerte Upload von Geräte-Logs (AB-String-Prop 31314, `code:N;code:M`) steht in [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md).

---

## 10. Falco: `files/falco/`

Falco ist Metas produktübergreifendes Client-Event-Logging-Substrat, im WhatsApp-APK in `libffsingletonmerged.so` eingebettet (2.419.144 B in 2.27.2.2; 2.379.240 B in 49.6; besitzt die Strings `FFLogger.sql`, `/fflogger_health_counters.bin`, `hc_v2`, `PRAGMA user_version`; found). Die Java-Seite legt nur das Verzeichnis an.

### 10.1 Beziehung zu WAM (found / inferred)

WAM-Events werden als `wam_<name>_shadow` / `_shadow_sampled`-Events nach Falco gespiegelt; der Java-Logger `X/1fv` hängt `_shadow` oder `_shadow_sampled` an einen Namen an und loggt `event.logged` (found, 2.27.2.2). Falco als "den Android-Transport/-Speicher, durch den WAM Shadow-Logs schickt" zu bezeichnen, ist eine architektonische `inferred`-Aussage aus Benennung und gemeinsamem Auftreten; es wurde kein End-to-End-Codepfad verfolgt. Falco hält auch Nicht-WAM-Events, ist also nicht WhatsApp-spezifisch (found: `account_linking_*`, `age_verification_client_events`, `avatars_core_*`, `assistant_latency_federated` unter den konfigurierten Namen). Ob die Android-`_shadow`-Konvention per Code mit dem Feld `falcoName` der WAM-Event-Klassen verknüpft ist, ist `unknown` (siehe [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md)).

### 10.2 `FFLogger.sql`-Schema

Aktive SQLite-Datenbank trotz der Endung `.sql`. 34.4: SQLite-3.53.2-Writer, Schema-Version 4, 11 MB inkl. WAL. 49.6 device: SQLite 3.54.1, `user_version` 18, 643 KB + 4,4 MB WAL. In 2.27.2.2 ist die `CREATE`/`ALTER`-String-Menge der nativen Lib identisch mit 49.6 (found).

| Tabelle | Spalten (34.4 DDL) | Rolle | Zeilen 34.4 | Zeilen 49.6 device |
|---------|--------------------|-------|-------------|--------------------|
| `batch` | `id`, `identities_hash` (UNIQUE), `timestamp`, `device_id`, `family_device_id`, `os_build_number`, `app_id`, `app_version`, `build_num`, `bundle_id`, `session_id`, `sequence_id`, `consent_state`, `user_identity_type`, `claims`, `account_id`, `actor_id`, `uid`, `identifier`, `proxy_app_id`, `proxy_app_version`, `mode_state`, `lane` | eine Zeile pro Logging-Identität/Session-Kontext; trägt jede Geräte-/Session-/Konto-Kennung, der Events zugeordnet werden | 357 | 6 |
| `event` | `id`, `identities_hash`, `name`, `time_in_ms`, `tags`, `sample_rate`, `requested_latency`, `extra`, `extra_binary`, `compression_method`, `trace_id`, `debug_token`, `lane` | geloggte Events; Payload in `extra`/`extra_binary` (nicht inspiziert) | 95 | 3 |
| `buffer_event` | wie `event` ohne `debug_token`, `lane` | Staging vor dem Flush | 0 | `unknown` |
| `claim` | `id`, `principal_subject_hash`, `claim`, `expires_at` | Consent-/Autorisierungs-Claim-Cache mit TTL | 2 | 1 |
| `upload` | `id`, `request_data`, `num_events`, `is_compressed`, `compression_method`, `event_names`, `event_timestamps`, `lane` | vorbereiteter/gesendeter Upload-Batch (`request_data` = serialisierte Payload, `inferred`) | 0 | `unknown` |
| `collection_constraint` | `id`, `identities_hash`, `node_type`, `value`, `expression_op`, `expression_refs`, `mode_bit` | ausdrucksbasierte Collection-/Sampling-Constraints | 0 | `unknown` |
| `event_config` | `id`, `event_config_hash` (UNIQUE), `identities_hash`, `event_name`, `sampling_rate`, `collection_constraint_ref`, `is_deidentified` | Konfigurationskatalog pro Event | 2.616 | 3.479 |
| `checksum` | `id`, `checksum_hash` (UNIQUE), `identities_hash`, `type`, `checksum`, `timestamp` | Integritäts-Checksum-Cache | 1 | 2 |

Indizes: `event_0` auf `event(requested_latency)`, `collection_constraint_0` auf `collection_constraint(identities_hash)` (34.4); das 49.6 device ergänzt `event_1` und `event_2`.

Änderungen auf dem 49.6 device (found): `event` und `buffer_event` erhalten `device_timezone`, `device_utc_offset_sec`, `clock_offset_ms`, `clock_offset_error_ms`, `clock_offset_source`; `buffer_event.lane` ist als `DEFAULT 0` deklariert; Migrationen sind `ALTER`-basiert. `amendment_outbox` ist **keine** Tabelle von `FFLogger.sql`: es ist eine String-Menge eines separaten Bladerunner-Request-Stream-Outbox-Stores in derselben nativen Lib (`xplat/bladerunner/requeststream/outbox/SqliteAmendmentOutboxStore.cpp`, `rs_amendment_outbox`, `DELETE FROM amendment_outbox`), in der 49.6-device-DB nicht vorhanden; ob er in eine Datei persistiert, ist `unknown`. Neue 2.27.2.2-Strings in seiner Nähe: "database path already open in this process", `setReduceSQLCacheSize`, `PRAGMA cache_size = -80;` (found; Bedeutung nicht verfolgt).

Dass `batch` schneller wächst als `event` (357 vs 95 bei 34.4) passt zu einer `batch`-Zeile pro Session-/Login-Kontext auch bei wenigen Events (`inferred`; kein Codepfad verfolgt). `batch` speichert Geräte-, Family-Device-, Session-, Konto- und Actor-Kennungen: die Identitätszuordnung der lokalen Telemetrie liegt hier, Werte nicht gelesen.

### 10.3 Event-Namen in der Tabelle `event`

| Capture | Distinkte `event.name`-Werte | Tier |
|---------|------------------------------|------|
| 34.4 (11 Werte) | `canonical_ent_recovery_primary`, `wa_android_storage_monitoring`, `wam_e2e_message_recv_shadow`, `wam_iq_send_shadow`, `wam_login_shadow`, `wam_login_shadow_sampled`, `wam_logout_shadow`, `wam_logout_shadow_sampled`, `wam_message_receive_shadow`, `wam_mex_event_v2_shadow`, `wam_notification_delivery_shadow` | found |
| 49.6 device (2 Werte, 3 Zeilen) | `wa_pathfinder_android`, `wam_ts_navigation_shadow` | found |

Alle 11 34.4-Namen sind Literale in der 2.27.2.2-Shadow-Namenstabelle (`X/0uR`); `canonical_ent_recovery_primary` auch in `X/FRP`, `X/Fir`; `wa_android_storage_monitoring` in `X/RHz`; `wam_ts_navigation_shadow` in `X/0uR`, `X/Fic`; `wa_pathfinder_android` in `X/1gO` (found, 2.27.2.2). Welche Namen ein 2.27.2.2-Gerät hält, ist `unknown`.

### 10.4 `event_config`-Katalog

| Maß | 34.4 | 49.6 device | Tier |
|-----|------|-------------|------|
| Distinkte `event_name` | 2.616 | 3.479 (alle 2.616 behalten, 863 neu) | found |
| Enthalten `wam_` | 2.353 (90 %) | 2.842 (82 %) | found |
| Ohne `wam_` | 263 (10 %) | 637 | found |
| Mit `_test$`-Präfix | 659 | 659 (unverändert) | found |

Der Katalog ist das konfigurierte Wissen des Clients über loggbare Events, nicht das, was geloggt wurde. `_test$` ist ein Literal in Smali (`X/1fv`, `X/1P6`, `X/0yj` in 2.27.2.2; in `X/1fv` an einen Event-Namen angehängt; in der 49.6-Klasse `X/0oq` ein Element einer Zwei-Element-Liste `{"", "_test$"}`): eine Event-Namen-Präfixvariante (`inferred`); ihre Semantik (QA, Kohorte, Namespace) ist `unknown`.

### 10.5 `fflogger_health_counters.bin` und `hc_v2/`

| Eigenschaft | Wert | Tier |
|-------------|------|------|
| Größe | exakt 2.097.152 B (2 MiB), `file(1)` = `data`, kein Magic | found (beide Captures) |
| Belegung | 7.514 Nicht-Null-Bytes (0,36 %) bei 34.4; 3.515 (0,17 %) auf dem 49.6 device | found |
| Record | `<uint16 LE length N><N bytes ASCII key><8 bytes, int64 LE counter inferred>` | found (Layout); Zählerbreite `inferred` |
| Key-Form | `<event_or_component>$#<stage>` (Trenner `$#`), einige Keys ohne Suffix | found |
| Gesehene Stages | `event.logged`, `event.persisted`, `event.captured` (neu auf 49.6), `wa:wa_analytics_captured`, `sys_sql_persistence_store_db_dbop_called`, `sys_sql_persistence_store_db_dbop_succeeded` | found |
| Werte | kleine Ganzzahlen (1 bis 8 stichprobenartig) | found (34.4) |
| `hc_v2/` | neues Verzeichnis auf dem 49.6 device mit einer 56-Byte-Datei, benannt nach dem Hex der Package-ID | found; Format `unknown` |

Liest sich als Falco, das seine eigenen Pipeline-Stages zählt (`inferred`): `event.logged` / `event.persisted` / `event.captured` stehen in der nativen Lib; `wa:wa_analytics_captured` ist ein Literal in `X/1fv` und `WAFalcoLoggerImpl`, nicht in nativ; `$#` ist ein Literal in `X/0qC` (2.27.2.2). Etwa 100 Keys lassen sich in der 49.6-Datei sequentiell parsen. Ein fester 2-MiB-Puffer mit unter 1 % Belegung passt zu einer vorab dimensionierten Tabelle (`inferred`).

### 10.6 Falco-nahe Prefs (nur Namen, 49.6 device)

| Datei | Keys |
|-------|------|
| `shared_prefs/wafalco.xml` | `no_init` |
| `shared_prefs/wam_prefs.xml` | `wam_migrated_version` |
| `shared_prefs/lacrima.xml` | `last_boot_completed_s`, `waxl_user_id` |
| `shared_prefs/mc_fetch_tracker.xml` | pro Konto `last_known_ep_version`, `last_full_fetch_ms` |

### 10.7 Clock-Sync-Stamps in der Falco-Lib (2.27.2.2 vs 49.6, found per `strings`-Diff)

| 49.6 | 2.27.2.2 |
|------|----------|
| `clocksync.stamp.v2.boot`, `clocksync.stamp.v2.tag`, `stamp_hash_failed`, `javax/crypto/Mac`, `SecretKeySpec` | alle absent |
| n/a | `meta.bootidentity.v1.{boot_id,boot_start,process_id,tag}`, `stamp_boot_identity_mismatch`, `stamp_boot_start_outside_tolerance`, `stamp_taken_near_boot`, `clocksync.net.refused_background`, `setClockSyncInBackground` |
| `edge_transport_failure`, `edge_transport_not_set` | ergänzt `_cancelled`, `_network_changed`, `_not_ready`, `_request_refused`, `_retry_refused`, `_timed_out` |

Dass die Stamps von einem HMAC-artigen Tag zu Boot-Identity-Feldern gewechselt haben, ist `inferred` aus String-Abwesenheit/-Anwesenheit; ob der Tag weiterhin gekeyt ist, ist `unknown`; der Code wurde nicht disassembliert.

---

## 11. Lacrima-Experiment-Cache (`files/lacrima/`)

Byte-Layout, CRC-Trailer und die korrigierte Big-Endian-Lesart stehen in [WA_LOCAL_STORAGE.md §10.2a](WA_LOCAL_STORAGE.md). Zusammenfassung und Ergänzungen:

| Element | Wert | Tier |
|---------|------|------|
| `experiments.bin` | 59 B (34.4 und 49.6 device, beide Konten); `experiments.bin.lock` 0 B | found |
| Format (2.27.2.2-Reader `X/07J`) | Magic `LEXP` (`0x4c455850`), 1-Byte-Version = 1, u16-BE-Eintragsanzahl, pro Eintrag u16-BE-Namenslänge + Name + typisierter Wert (byte/short/int/long), CRC32-Trailer; "CRC mismatch, deleting experiments file" | found |
| Vorhandene Flags | `wa_lacrima_enabled`, `wa_lacrima_keep_legacy`, Werte null | found (34.4 / 49.6) |
| Sidecars | `lacrima_poison_flag`, `lacrima_boot_count`, `lacrima_divergence_count` (+ `.tmp`-Varianten); Schreiben über `experiments.bin.tmp`, "Atomic rename failed, falling back to direct write" | found (Smali-Literale) |
| `libmlock.so` (neu in 2.27.2.2, 42.048 B) | `MLockedFile.mlockBuffer/munlockBuffer`; Fallback loggt "Failed to initialize mlocked file, using fallback" dann "Failed to initialize mapped file" (`X/WaT`, `X/WaS`) | found; "pinnt Puffer im RAM" `inferred` |
| `liblacrimajni.so` | 191 KB (34.4), 163.144 B (2.27.2.2) | found |
| Beziehung zu AB-Props | zweckähnlich (Client-Experiment-Cache), aber ein 2-Einträge-Binärblob vs. Tausende numerisch kodierter Props; keine gemeinsame Benennung oder Wire-Format | found (absence) / Beziehung `unknown` |

---

## 12. `files/app_state/<slot>`: UI-Navigations-Tombstone

| Eigenschaft | Wert | Tier |
|-------------|------|------|
| Größe | exakt 2.048 B, nullbyte-aufgefüllter Text, kein Magic | found (34.4, 49.6 device) |
| Slot-Name | `0` bei 34.4, `1` auf dem 49.6 device; Herleitung für 2.27.2.2 nicht verfolgt | `unknown` |
| Inhalt | erste Zeile numerisch (vom Reader verworfen), danach zeilengetrennte Stage-Tokens | found |
| Tokens (34.4) | `AppInit Resume`, `AppInit End` | found |
| Tokens (49.6 device) | `AppInit Resume`, `Main Create`, `Main Start`, `Main Resume`, `Main>HomeActivity`, `Main Pause`, `HomeActiv...` (mehr) | found |
| Tokens (2.27.2.2 code, `X/0Bw`) | `AppInit`, `AppInit End`, `Calling End`, `Calling Resume`, ` Resume`, ` backgrounded`, ` visible` | found |
| Reader | `UiNavigationPersistenceManager` (Log: `uitombstone not initialized`), `BufferedReader`, erstes `readLine()` verworfen, `\u0000`-Padding behandelt (war `X/0Bq` in 49.6) | found |
| Bedeutung von Zeile 1 (PID, Boot-Zähler, anderes) | vom Reader nicht geparst; als feste Konstante ausgeschlossen | `unknown` |

Liest sich als Navigations-Breadcrumb fester Größe für Crash/Neustart (`inferred`).

---

## 13. `files/e2e/`

34.4-Survey: Verzeichnis existierte, 0 Dateien. 49.6 device: **existiert nicht** in beiden Konten. Kein Smali konstruiert ein Verzeichnis namens `e2e` (die einzigen `e2e`-Literale sind Job-Typ-Tags wie `SendE2eStatusJob`, found, 49.6). Signal-State liegt in `databases/axolotl.db` (WAL auf dem 49.6 device vorhanden; [WA_LOCAL_STORAGE.md §5](WA_LOCAL_STORAGE.md)). Ob ein 2.27.2.2-Pfad `files/e2e/` anlegt, wurde nicht erneut geprüft (`unknown`).

---

## 14. Was Telemetrie und Caches lokal halten

| Speicher | Gehaltene Datenklassen | Gespeicherte Kennungen | Tier |
|----------|------------------------|------------------------|------|
| QPL traces | Request-Timing, AB-Keys, `doc_id`, Operationsname, Payload-Format-Flags | keine Konto-IDs im Key-Set beobachtet (found); AB-Key-Strings legen Experiment-Mitgliedschaft offen | found |
| QPL sampling config | Sampling-Regeln, AR-Effekt-Vokabular, serialisierter Auth-Context | tokenförmige Strings und eine numerische Geräte-/Session-ID (34.4) | found (34.4) |
| `cache/voip` | Bitraten, RTT, Paketverlust, Anrufdauer, Beendigungsgründe, Teilnehmeranzahlen | gehashte Self-/Peer-IPs, Teilnehmergruppen-ID pro Anruf | found (34.4) |
| Falco `batch` | Identitäts-/Session-Kontext | Geräte-ID, Family-Device-ID, Session-ID, Konto-ID, Actor-ID, uid (Spaltennamen; Werte nicht gelesen) | found (schema) |
| Falco `event` | Shadow-geloggte WAM-Events + Falco-native Events | `trace_id`, `debug_token`, Session über `identities_hash` | found (schema) |
| Falco `claim` | Consent-/Autorisierungs-Claims | gehashter Principal | found (schema) |
| Health counters | Stage-Zähler pro Event | keine | found |
| Lacrima | Experiment-Flags | Key `waxl_user_id` in `lacrima.xml` (nur Pref-Name) | found (Namen) |
| `app_state` | UI-Stage-Breadcrumbs | numerische erste Zeile (Bedeutung `unknown`) | found |
| Network caches | DNS-Einträge, TLS/QUIC-Tickets und PSK-Secrets, Komponenten-Payloads | WhatsApp-CDN-Hostnamen; Ticket-/PSK-Secrets | found / `inferred` für Ticket-Inhalt |
| `app_account_switching/accounts` | Konto-Registry | JID, LID, Anzeigename, Username pro Konto | found (Key-Namen) |

Aufbewahrung (was der Code oder das Format tatsächlich begrenzt):

| Speicher | Grenze | Tier |
|----------|--------|------|
| `thumb_decoded_cache` | 50-MiB-LRU | found |
| `FLOWS_ENTRYPOINT_METADATA_CACHE` | 1-MiB-Obergrenze | found (2.27.2.2) |
| Falco `claim` | `expires_at`-TTL | found (Spalte) |
| Health counters | fester 2-MiB-Puffer | found |
| `app_state` | fest 2.048 B | found |
| `experiments.bin` | bei CRC-Mismatch gelöscht | found |
| TLS PSK / tickets | `ticketLifetime` pro Ticket (RFC-8446-Feld) | found (Feldname) |
| Jeder `cache/`-Eintrag | OS-Eviction | found (Framework-Semantik) |
| QPL-Dateien, `cache/voip`, Falco `event` / `batch` / `upload` Rotation und Upload-Bereinigung | nicht bestimmt | `unknown` |

---

## 15. Versions-Delta-Zusammenfassung

| Element | 34.4 capture | 49.6 device / 49.6 code | 2.27.2.2 |
|---------|--------------|-------------------------|----------|
| `cache/` | 5,2 MB, ~35 Unterverz. | 14,9 MB, 43 Unterverz. | `unknown` |
| watls PSK class | `WatCache$WsPsk` | `WtCachedPsk`, `certs[]` ergänzt | `WtCachedPsk` bestätigt |
| Bloks `DiskCacheMetadata` | 2 Felder | + `responseWallClockTimestampMs` | bestätigt |
| `app_qpl` configs | 4 Dateien | 5 Dateien; Versions-int + Falco-Directive | `qpl_sampling_config_v2.%s` + Literal der `_%s`-Variante |
| `cache/voip` | 6 Dateien | 3 Dateien | Strings in `libwhatsapp.so` bestätigt |
| `tigon_cache/` | absent | vorhanden (`dns`, `secure_tcp_resumption`) | `TeeTigonHttpClient` baut es |
| FFLogger | 8 Tabellen, Schema v4 | + Clock-Spalten, `user_version` 18 | Tabellen-/Spalten-Strings identisch zu 49.6 |
| Falco clock-sync | n/a | HMAC-artige Stamp-Strings | Boot-Identity-Felder |
| Lacrima format | als u16 LE gelesen | CRC32 geprüft, BE | bestätigt; + `libmlock.so` |
| `accounts` JSON | 6 Keys | + Logout-Felder, `paymentsOnboardedLid` | bestätigt |
| `files/e2e/` | leeres Verz. | absent | `unknown` |
| WAEnhancer artifacts | vorhanden | absent | nicht in Stock-Smali |

---

## 16. Wichtige Unterscheidungen

| Nicht verwechseln | Unterscheidung |
|-------------------|----------------|
| Falco vs WAM | WAM definiert Events und das TLV-Wire-Format; Falco ist der Meta-weite Logger/Speicher, durch den die Shadow-Kopien auf Android laufen (`inferred`). Falco loggt auch Nicht-WAM-Events |
| QPL vs WAM | QPL = zeitgestempelte Marker-Traces + eigene Sampling-Config; unabhängige Systeme |
| Lacrima vs AB props | beides Client-Experiment-Caches; unterschiedliches Format, Umfang und plattformseitige Herkunft |
| `watls-sessions` vs `tigon_http_client/*_resumption_fizz` | zwei unabhängige TLS-Resumption-Speicher: WhatsApp-spezifischer Media-CDN-Pfad vs. der gemeinsame Meta-Tigon/Fizz-Stack |
| `app_webview/` vs `cache/WebView` | app-privates Chromium-Profil vs. HTTP-Cache des System-WebView |
| `no_backup/` vs `cache/` | beide vom Backup ausgeschlossen; `no_backup/` wird nicht evictet, `cache/` schon |
| `amendment_outbox` vs FFLogger-Tabellen | Outbox ist ein separater Bladerunner-Store, nicht in `FFLogger.sql` |
| Device captures vs 2.27.2.2 | Größen und Inhalte stammen von älteren Builds; 2.27.2.2-Evidenz sind nur Code-/Lib-Strings |

---

## 17. Hinweise / Grenzen

Nur statische Analyse; nichts hier wurde zur Laufzeit ausgeführt und kein Traffic abgefangen. Alle Aussagen zu Gerätedaten stammen aus Datei-Layout-Surveys anderer Builds (2.26.34.x-Testinstallation, 2.26.49.6-Gerät); gelesen wurden nur Namen, Größen, Key- und Spaltennamen, nie Werte. In den untersuchten Daten vorhandene Secrets (in QPL eingebettete Tokens, TLS-PSK-Bytes, Tigon-Resumption-Blobs, Falco-Kennungen, Werte der Account-Registry) werden nur nach Ort und Feldname beschrieben und nicht wiedergegeben. Obfuskierte Klassen-IDs (`X/0nU`, `X/XeS`, `X/0C7`, `X/18L`, `X/07J`, `X/0Bw`, `X/1fv`, `X/EK6` und weitere) sind 2.27.2.2-Locatoren, die pro Build rotieren, keine stabilen Namen.

Für diesen Report per `rg` auf dem 2.27.2.2-apktool-Baum erneut geprüft: Vorhandensein von `qpl_sampling_config_v2`, `watls-sessions`, `FLOWS_ENTRYPOINT_METADATA_CACHE`, `tigon_cache`, `thumb_decoded_cache`, `uitombstone`, `lacrima_poison_flag`, `DiskCacheMetadata`, `WtCachedPsk`. Alles Übrige stammt aus der Research archive-Re-Verifikation vom 2026-12-30 und wurde nicht erneut gelesen.

| # | Unbekannter / unverifizierter Punkt |
|---|-------------------------------------|
| 1 | Jedes On-Device-Layout, jede Größe, Anzahl oder Dateiinhalt von 2.27.2.2 (kein 2.27.2.2-Data-Root vorhanden) |
| 2 | On-Disk-Dateiname und Inhalt von `cache/watls-sessions` in 2.27.2.2 (49.6-Verzeichnis war leer) |
| 3 | Sample-Rates pro Marker in `qpl_sampling_config_v2.*` (Java-Objektgraph nicht deserialisiert) |
| 4 | Ob 49.6-/2.27.2.2-`app_qpl`-Configs weiterhin Token-Strings einbetten |
| 5 | Ob die Variante `qpl_sampling_config_v2_%s` ggü. 49.6 neu ist |
| 6 | QPL-Trace-Dateirotation/-Pruning; ob Nicht-Netzwerk-Marker geschrieben werden; ob `per_user` in jedem Record auftaucht |
| 7 | Bedeutung der führenden Ganzzahl in `cache/voip/*.json`; Auflösung von `uaqc`; Rückführbarkeit von `call_participants_identifier`; ob VoIP-Records ein WAM-Call-Event speisen |
| 8 | Feldgrenzen von `tigon_http_client/dns` und `tigon_cache/dns`; tatsächlicher Ticket-Inhalt der Fizz/mvfst-Blobs (nur `inferred`) |
| 9 | Warum das Bloks-`__disk_metadata` auf 49.6 von 332 B auf 26 B schrumpfte |
| 10 | Ob `FLOWS_ENTRYPOINT_METADATA_CACHE` in 2.27.2.2 per Klasse ein `DiskLruCache` ist (nur über den Namen `inferred`); seine Abwesenheit auf dem 49.6 device |
| 11 | Numerisches Dateinamenschema von `Profile Pictures/` (JID/LID-abgeleitet unbestätigt) |
| 12 | Herkunft von `cache/Crash Reports/ANR Variations`; ob Crash-/ANR-Dateien JIDs oder Inhalte tragen |
| 13 | Semantik des Event-Namen-Präfixes `_test$` |
| 14 | Ob die Falco-`_shadow`-Konvention per Code mit WAM `falcoName` verknüpft ist; kein End-to-End-Falco-WAM-Codepfad verfolgt |
| 15 | Steady State von `collection_constraint` / `upload` (leer bei 34.4) und `buffer_event`-Zeilen |
| 16 | Ob `amendment_outbox` in eine Datei persistiert; Bedeutung der neuen 2.27.2.2-Outbox-Strings |
| 17 | Ob der Falco-Clock-Sync-Stamp-Tag nach den String-Änderungen noch gekeyt ist; Code nicht disassembliert |
| 18 | Dateiformat von `hc_v2/`; exakte Zählerbreite der Health-Counter-Records |
| 19 | Herleitung des `app_state`-Slot-Namens und Bedeutung von Zeile 1 |
| 20 | Ob irgendetwas in 2.27.2.2 `files/e2e/` anlegt |
| 21 | Backup-Einbezug von `app_qpl/`, `app_account_switching/`, `modules/`, `lib-assets/`, `files/falco/`, `files/lacrima/`, `files/app_state/` (Manifest-Regeln für diesen Report nicht erneut gelesen) |
| 22 | Welche Cache-Verzeichnisse pro Sekundärkonto unter `accounts/<dir_id>/` dupliziert sind |
| 23 | Funktionsebenen-Änderungen der nativen Libs für die Cache-/Telemetrie-Dateien über die 63 geänderten Libs (nur String-Vorhandensein geprüft) |
| 24 | Inhalte der Medien-Caches und der Chromium-Stores in `app_webview/` (Inhalt nie geöffnet) |
| 25 | Upload-Pfad, Takt und serverseitige Behandlung von Falco-`upload`-Zeilen und QPL-Traces (nur Client-Speicher; kein Netzwerkverhalten dokumentiert) |

Die Header-Version ist 2.27.2.2, weil die Code-Aussagen (Namen, Feldlisten, Format-Parsing) gegen diesen Build geprüft wurden; jede Geräte-Layout-Aussage behält ihr eigenes Quell-Tag.
