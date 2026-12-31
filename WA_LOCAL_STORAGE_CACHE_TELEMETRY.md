# WhatsApp Local Storage: Caches and Telemetry — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** On-device cache directories (`cache/`, `no_backup/`, `app_webview/`, `app_qpl/`, small bookkeeping dirs), QPL performance traces, VoIP metric records, transport caches (Tigon, Fizz/mvfst, watls, Bloks, Flows), crash/ANR staging, and the telemetry stores in `files/` (Falco `FFLogger.sql`, health counters, Lacrima, `app_state`): locations, formats, retention, what is stored locally. Structure only, no values

---

## 1. Overview

This report is the cache and telemetry companion to [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (databases, prefs, backups, wipe behaviour; its §9 and §10 give the short form of what is detailed here). The WAM event pipeline is in [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md), AB props in [WA_AB_PROPS.md](WA_AB_PROPS.md), the shipped native libs in [WA_NATIVE_LIBS.md](WA_NATIVE_LIBS.md), call signaling in [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md). Not repeated here: SQLite schemas of `msgstore.db` and friends, the wipe/logout matrix, SharedPreferences key inventory.

Evidence comes from three sources of different age. Every claim carries its source when it is not the header version:

| Tag | Source | What it can prove |
|-----|--------|-------------------|
| 2.27.2.2 | consumer apktool smali + `Libs/*.so` strings (research archive re-verification 2026-12-30, spot re-check by `rg` on the 2.27.2.2 tree for this report) | class/field/file-name literals, format-parsing code |
| 49.6 device | private structure pull of a 2.26.49.6 install (file/table/column names only) | layout, sizes, counts at that build |
| 34.4 capture | 2026-08-28 data-root survey of a test install (2.26.34.x era) | original layouts, byte formats of small files |

Nothing in this report is `tested` (no code path was exercised). No 2.27.2.2 device data root exists, so every size, count and directory content below is `unknown` for 2.27.2.2 unless stated. All analysis is static.

| Store | Path (under data root) | Format | Owner | Backed up | Section |
|-------|------------------------|--------|-------|-----------|---------|
| QPL traces | `cache/qpl/qpl_<ver>_0.txt` | NDJSON | Meta QPL (`libqpl.so`, Java writer) | no (cache) | 3.1 |
| QPL sampling config | `app_qpl/qpl_sampling_config_v2.<hash>` | Java serialization | Meta QPL / Falco directive | `unknown` | 3.2 |
| VoIP metric records | `cache/voip/*.json` | JSON fragment, bare-int first line | `libwhatsapp.so` call stack | no (cache) | 4 |
| Tigon transport caches | `cache/tigon_http_client/`, `cache/tigon_cache/` | binary blobs | Meta Tigon/Fizz/mvfst | no (cache) | 5.1 |
| watls session cache | `cache/watls-sessions` | JSON + Java-serialized PSK | WhatsApp `com.whatsapp.net.tls13` | no (cache) | 5.2 |
| Bloks component cache | `cache/bloks_entrypoints_shared_templates_session_scoped/` | blob + Java-serialized metadata | Instagram-derived Bloks library | no (cache) | 5.3 |
| Flows entrypoint cache | `cache/FLOWS_ENTRYPOINT_METADATA_CACHE/` | size-capped disk cache | WhatsApp Flows | no (cache) | 5.4 |
| Image / thumbnail / sticker caches | `cache/thumb_decoded_cache`, `webp_static_cache`, `stickers_cache`, ... | image binaries | WhatsApp UI | no (cache) | 6 |
| WorkManager DB | `no_backup/androidx.work.workdb` | SQLite WAL | AndroidX | excluded by design | 7.1 |
| Embedded WebView profile | `app_webview/` | Chromium profile layout | in-app browser | `unknown` | 7.2 |
| Account registry, module/DSO bookkeeping | `app_account_switching/`, `modules/`, `lib-assets/`, `app_light_prefs/` | JSON / text / flag bytes | WhatsApp | `unknown` | 8 |
| Crash / ANR staging | `cache/Crash Reports/`, `crash_upload/`, `minidumps/`, `app_minidumps/` | dumps, hash list | crash reporters | no (cache) / `unknown` | 9 |
| Falco event store | `files/falco/FFLogger.sql` (+ WAL) | SQLite | `libffsingletonmerged.so` | `unknown` | 10 |
| Falco health counters | `files/falco/fflogger_health_counters.bin`, `hc_v2/` | length-prefixed records | `libffsingletonmerged.so` | `unknown` | 10.5 |
| Lacrima experiment cache | `files/lacrima/experiments.bin` | binary, CRC32 trailer | `liblacrimajni.so` + Java | `unknown` | 11 |
| App lifecycle tombstone | `files/app_state/<slot>` | null-padded text | `UiNavigationPersistenceManager` | `unknown` | 12 |

### 1.1 Backup and eviction classes (found, Android framework semantics)

| Class | Directory API | Eviction / backup behaviour |
|-------|---------------|-----------------------------|
| Cache | `getCacheDir()` → `cache/` | OS may evict at any time; never part of Android auto-backup |
| No-backup | `getNoBackupFilesDir()` → `no_backup/` | never backed up, not evicted |
| Private files | `getFilesDir()` → `files/` | persists until wipe; backup inclusion governed by the manifest rules in [WA_LOCAL_STORAGE.md §7.4](WA_LOCAL_STORAGE.md) |
| App dirs | `getDir(<name>)` → `app_<name>/` | same class as `files/` |

---

## 2. Data-root layout of the cache/telemetry parts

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

Secondary accounts keep their own `cache/`, `files/` and `no_backup/` under `accounts/<dir_id>/` (found, 49.6 device: dir `1013` held about 169 MB; `1008`/`1009` were near-empty skeletons). Which of the cache classes below are duplicated per account is `unknown`.

---

## 3. QuickPerformanceLogger (QPL)

QPL is Meta's Android performance-instrumentation framework. It is independent of WAM: WAM defines analytics events, QPL records timed marker traces and has its own sampling config. No evidence that either uses the other's transport (found: absence in the surveyed code/data, `inferred` that they are independent).

### 3.1 `cache/qpl/qpl_<version>_0.txt` (found, 2.27.2.2 writer literals; layout from 34.4 / 49.6)

Newline-delimited JSON, one file per app version (49.6 device: `qpl_2.26.47.5_0.txt` 109 KB / 143 lines and `qpl_2.26.49.6_0.txt` 42 KB / 53 lines; 34.4: two files of about 14 KB and 22 KB, 46 records in the larger). Writer is the QPL file-system writer (`X/0C7` in 2.27.2.2; `X/0C3` in 49.6; locator only). File-name parts `qpl` and `qpl_` are literals there.

Line 1 (header): `{"app_version":"<x.y.z.w>","app_build_number":<int>}`.

| Key | Type | Meaning |
|-----|------|---------|
| `marker_id` | int | QPL marker id (also literal in `X/1fs`) |
| `instance_id` | int | instance of that marker |
| `action_id` | int | terminal action of the marker |
| `method` | string | sampling method, observed value `random_sampling` |
| `per_user` | literal in writer | present as a key string in 2.27.2.2/49.6; whether emitted on every record is `unknown` |
| `sample_rate` | number | sampling rate applied |
| `duration_ns` | int | marker duration |
| `wa_ab_key2`, `wa_ab_expo_key` | CSV string | AB-prop keys / exposure keys active for the marker |
| `points[]` | array | `{name, time_since_start_ns}` timeline; observed names `request_start`, `request_end`, `decoding_start`, `decoding_end` |
| `annotations` | object | observed `operation_name`, `data_format`, `doc_id` (strings) |
| `annotations_bool` | object | observed `has_data`, `is_pando` |

Observed content class (34.4): GraphQL/MEX request-timing markers, i.e. a client-side network-request performance trace keyed by `doc_id` ([WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md)). `inferred` from `operation_name` / `doc_id` annotations and `points` names. Whether non-network markers are written is `unknown`. Rotation / pruning policy of old-version files is `unknown` (two versions coexisted on the 49.6 device).

### 3.2 `app_qpl/qpl_sampling_config_v2.<64-hex-hash>` (found)

| Property | Value | Source |
|----------|-------|--------|
| Name pattern | `qpl_sampling_config_v2.%s` (`%s` = 64-hex hash); `qpl_sampling_config_v2_%s` also appears in `FFSamplingBridgeJava` (2.27.2.2; new vs 49.6 is `unknown`) | 2.27.2.2 smali (`X/XeS`, `FFSamplingBridgeJava`) |
| Container | `java.io.ObjectInputStream`, magic `AC ED 00 05` | 34.4 capture + smali |
| First field | `int` config version, checked against a supported version (`unsupported config version %d`) | 2.27.2.2 smali |
| Log tag / error | `QPLConfig`; `Failed to deserialize config - file may be corrupted` | 2.27.2.2 smali |
| Related directive | `com.facebook.logginginfra.falco.SetQPLConfigDirective` (HyperThrift Falco directive carried in the config) | 2.27.2.2 smali |
| File count / size | 4 files, 6.5 to 7.4 KB (34.4); 5 files, 6,559 to 8,986 B (49.6 device) | captures |
| Readable vocabulary | `revision_id`, `style_type`, `session_id`, `effect_instance_id`, `min_version`, `model_type`, `product_session_id`, `version` | 34.4 strings |

The vocabulary reads as camera/AR-effect sampling configuration (`inferred`: the field names `effect_instance_id`, `model_type`, `style_type`). Per-marker sample-rate values were not deserialized (`unknown`).

**Sensitivity (found, 34.4 capture):** the extracted strings of all four configs contained live token-shaped strings and a numeric device/session identifier, apparently from an auth-context object serialized alongside the sampling rules (`inferred` cause). Treat `app_qpl/` like a credentials directory; no values are reproduced here. Whether 49.6/2.27.2.2 configs still embed token strings was not checked.

---

## 4. `cache/voip/*.json`: on-device call metric records

Local, evictable call-quality and call-history record store written by the native call stack (`libwhatsapp.so`). Record-type and field strings are present in the 2.27.2.2 lib (found: `WA_STORAGE_ROOT_NODE`, `WA_STORAGE_TIMESTAMP`, `kCallingHistoryDialRecordType`, `kCallingHistoryCallStateV1RecordType`, `kAudioDeviceRestartRecordType`, `detailed_transport_record`, `call_self_ip_str_hashed`, `uaqc_record`, `wa_voip_history`).

**File format (found, 34.4 capture):** not standard JSON despite the extension. First line is a bare decimal integer (10-digit values observed; meaning, length or checksum, is `unknown`), followed by a JSON fragment with no enclosing braces:

```
<int>
"WA_STORAGE_ROOT_NODE": { "<RecordType>": { "WA_STORAGE_TIMESTAMP": "<unix-ms>", "<field>": "<string>", ... }, "<RecordType>": { ... } }
```

All values, including numbers, are quoted strings.

| File | Record fields observed (34.4) | On 49.6 device |
|------|-------------------------------|----------------|
| `detailed_transport_record_record.json` | `call_self_ip_str_hashed`, `call_peer_ip_str_hashed` (hashed, not raw IPs), `p2p_enabled`, `video_tx_bitrate`, `video_rx_bitrate`, `call_avg_rtt` / `call_min_rtt` / `call_max_rtt`, `video_tx_pkt_loss_pct` | absent |
| `kAudioDeviceRestartRecordType_record.json` | `audio_device_preference`, `is_fatal_error` | absent |
| `kCallingHistoryCallStateV1RecordType_record.json` | `call_participants_identifier`, `call_participants_num`, `call_end_reconnecting`, `call_end_by_user_hangup`, `call_duration_ms` | present |
| `kCallingHistoryDialRecordType_record.json` | same wrapper, dial-path call history (2.2 KB at 34.4; fields not enumerated) | present |
| `uaqc_record_record.json` | same wrapper, call-quality record (2.9 KB at 34.4; fields not enumerated; expansion of `uaqc` is `unknown`) | absent |
| `wa_voip_history.json` | `call_participants_identifier`, `call_participants_num` | present |

Six files at 34.4 (202 B to 2.9 KB), three on the 49.6 device. `call_participants_identifier` is a per-call grouping value; whether it is reversible to a JID is `unknown`. This store is local metrics, distinct from the signaling messages in [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md). Whether these records feed a WAM call event (for example `WamCall`, [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md)) is `unknown`.

---

## 5. Network and component caches

### 5.1 Tigon / Fizz / mvfst (`cache/tigon_http_client/`, `cache/tigon_cache/`)

Tigon is Meta's HTTP/QUIC client stack. `tigon_http_client` is a literal in smali (`X/1gD`, also `tigon_http_client_dgw`); `tigon_cache` is built by `TeeTigonHttpClient` via `File(getCacheDir(), "tigon_cache")` (2.27.2.2, found). The resumption file names `mvfst_resumption_fizz` and `secure_tcp_resumption_fizz` are strings in `libwhatsappmerged.so` only, not in the new `libdgw-tigon-service.so` (found, 2.27.2.2).

| File | Role | Size 34.4 | Size 49.6 device | Tier |
|------|------|-----------|------------------|------|
| `tigon_http_client/dns` | hostname + timestamps + TTL-shaped fields; readable hosts are WhatsApp CDN/API names (`whatsapp.com`, `static.whatsapp.net`, `scontent.whatsapp.net`, `mmg.whatsapp.*`, `media-*.cdn.whatsapp.net`) | 635 B | 928 B | found (names); field boundaries `unknown` |
| `tigon_http_client/mvfst_resumption_fizz` | QUIC session-resumption cache (mvfst/Fizz) | 4.9 KB | 7,164 B | found (name); content `inferred` as TLS/QUIC tickets |
| `tigon_http_client/secure_tcp_resumption_fizz` | TCP TLS 1.3 session-resumption cache (Fizz) | 708 B | 1,408 B | same |
| `tigon_cache/dns` | second DNS cache | n/a | 302 B | found (49.6) |
| `tigon_cache/secure_tcp_resumption` | second resumption cache | n/a | 686 B | found (49.6) |

The resumption blobs are sensitive by default (`inferred`: they hold session-ticket secrets); not decoded and not excerpted. Contents of either directory in 2.27.2.2 are `unknown`.

### 5.2 `cache/watls-sessions`: WhatsApp TLS 1.3 PSK cache

Full write-up in [WA_LOCAL_STORAGE.md §9.2a](WA_LOCAL_STORAGE.md); delta only here. Code: `X/0nU` (`WtPersistentSessionCacheImpl`, log tags `readSession`, `putSession`, `removeSession`, `getCacheDir`) in 2.27.2.2.

| Aspect | 34.4 capture | 2.27.2.2 code (found) |
|--------|--------------|-----------------------|
| Location | `cache/watls-sessions` as one file, name = base64 of `<sni>#<port>#<cipher>` | directory `watls-sessions` under `getCacheDir()`; on the 49.6 device it was an **empty directory** |
| JSON | `{sni, port, cipher, psks[]}` | adds `certs[]` of `{type, data}` (certificate type + encoded bytes) |
| PSK class | `com.whatsapp.net.WatCache$WsPsk` | `com.whatsapp.net.tls13.WtCachedPsk`, `serialVersionUID` 0x5084d15; no `WatCache` string remains |
| PSK fields | `psk`, `certsIssuer`, `ticketAgeAddend`, `ticketIssueTime`, `ticketLifetime`, `maxEarlyDataSize`, `useTestTime`, `sni`, `cipher` | `pskVal` (byte[]), `ticket` (byte[]), `certsID` (byte), `ticketAgeAdd`, `ticketIssuedTime`, `ticketLifetime`, `maxEarlyDataSize`, `useTestTime`, `sni`, `cipher` |

The on-disk layout in 2.27.2.2 (file naming, JSON content) is `unknown`: the code writes the same keys, but no populated 2.27.2.2 or 49.6 instance was observed. The PSK secret bytes are live key material and are not transcribed.

### 5.3 Bloks component-query cache (`cache/bloks_entrypoints_shared_templates_session_scoped/`)

| Item | Value | Tier |
|------|-------|------|
| Layout | one hash-named blob (24 KB at 34.4) + `__disk_metadata`; subdir `__out_of_scope__/` at 34.4; subdirs `1013/` and `__out_of_scope__/` on 49.6 (metadata file only) | found (captures) |
| Metadata class | `com.instagram.common.bloks.componentquery.cache.DiskCacheMetadata` (Java-serialized; `smali_classes6` in 2.27.2.2) | found |
| Fields | `responseCreatedTimestampMs` (long), `responseWallClockTimestampMs` (long, new since 49.6), `resources` (`BloksComponentQueryResources`); `toString` still names only the first | found (2.27.2.2) |
| `__disk_metadata` size | 332 B at 34.4; 26 B on the 49.6 device (starts `AC ED 00 05 73 72`, too short for the full object) | found; reason for the size drop `unknown` |

`com.instagram.*` package names show the Bloks library is Instagram/Meta shared code, not WhatsApp-specific (found). Server-driven UI context in [WA_SERVER_DRIVEN_UI.md](WA_SERVER_DRIVEN_UI.md).

### 5.4 `cache/FLOWS_ENTRYPOINT_METADATA_CACHE/`

| Item | Value | Tier |
|------|-------|------|
| Code | `X/EK6` builds `File(getCacheDir(), "FLOWS_ENTRYPOINT_METADATA_CACHE")` with a 1 MiB cap (`0x100000`) through a Closeable cache class (`X/HXx`) | found (2.27.2.2) |
| Keys | `FLOW_ENTRY_POINT`, `CLICK_SEQUENCE_NUMBER`, `AD_CONTEXT` | found (2.27.2.2) |
| On-disk (34.4) | two 105-byte hash-named entries + `journal` in `libcore.io.DiskLruCache` format (magic line, version `1`, `DIRTY`/`CLEAN <key> <size>`) | found (34.4) |
| On-disk (49.6 device) | directory absent | found |
| That the class is a `DiskLruCache` | by journal format at 34.4; for 2.27.2.2 only `inferred` (class not named by that string) | `inferred` |

Holds metadata for WhatsApp Flows entry points (ad-click / CTWA context keys by name; semantics `inferred`).

---

## 6. Media and image caches (`cache/`)

Structure and names only; image content was not opened. Hash- or id-named binaries.

| Directory | Content class | Size / count | Tier |
|-----------|---------------|--------------|------|
| `thumb_decoded_cache` | decoded thumbnails, disk LRU **52,428,800 B (50 MiB)** (`0x3200000` next to the name; `X/Gtc` in 2.27.2.2) | 27 files at 34.4 | found |
| `webp_static_cache` | static webp (sticker/emoji) | 45 files at 34.4 | found (name) |
| `stickers_cache`, `stickers_preview_images` | sticker data and previews | `unknown` | found (name) |
| `Profile Pictures/` | `.jpg` named by a bare numeric id, account-scoped | 4 files at 34.4; numeric scheme `unknown` (JID/LID-derived is `inferred`, unconfirmed) | found |
| `ProfilePictureTemp/`, `avatar-temporary/` | staging | empty at 34.4 | found |
| `interop_image_cache` | image cache for interop chats | 4 files at 34.4 | found (name) |
| `music_album_artwork`, `ar_effects_cache`, `mlkit_docscan_ui_client` | artwork, AR effect assets, document-scan ML UI assets | `unknown` | found (name) |
| `WebView` | system WebView HTTP cache, distinct from `app_webview/` | `unknown` | found (name) |
| `.facebook_cache` (75 files), `ai_presets_thumbnails`, `LARGE_ML_MODEL`, `pathfinder`, `events`, `event_cover_images`, `hatch_workspace_thumbs`, `lottie_network_cache` | new on the 49.6 device vs 34.4 | counts `unknown` except `.facebook_cache` | found (49.6 device) |
| `hatch_space_images`, `meta_ai_thread_photo_uploads`, `ML_MODEL` | named in [WA_LOCAL_STORAGE.md §9.2](WA_LOCAL_STORAGE.md) from code | `unknown` | found (code) |
| `account_report`, `crash_upload`, `minidumps`, `SSLSessionCache`, `simple_db_migration`, `export_*` (`export_chats`, `export_gdpr`, `export_personal_dyi`, `export_business_dyi`, `export_business_activity`, `export_chat_folder`), `flows_responses`, `bk_cache_dir` | staging dirs, empty at 34.4 (`bk_cache_dir` held a 31-byte `journal`); purpose from names, `inferred` | empty | found (names) |

Loose files at 34.4 only: six numeric-named `.tmp` files (514 to 744 B) and `MessageHistory.db.lck` (0 B); both absent on the 49.6 device. `MessageHistory.db.lck` is not present in 2.27.2.2 smali/assets and is treated as not stock (see §8.2). Persistent media (the `Media/WhatsApp <Category>/` tree) is not cache: [WA_LOCAL_STORAGE.md §9.4](WA_LOCAL_STORAGE.md).

---

## 7. `no_backup/` and `app_webview/`

### 7.1 `no_backup/` (found, 34.4 and 49.6 device: exactly these entries, 632 to 640 KB)

| File | Content | Why here |
|------|---------|----------|
| `androidx.work.workdb` (+ `-shm`, `-wal`) | AndroidX WorkManager SQLite DB (deferred background jobs), WAL mode; 112 KB + 32 KB + 495 KB at 34.4 | a restored device must not resume jobs of a previous install (`inferred` rationale) |
| `com.google.android.gms.appid-no-backup` | 0-byte Play Services marker | standard GMS convention (instance-id must not be restored); not WhatsApp code |

### 7.2 `app_webview/`: app-private Chromium profile of the in-app browser

Standard Chromium WebView data directory (`Default/` profile), separate from the system cache `cache/WebView`. The IndexedDB origin present is `https_flows.whatsapp.net_0`, so the profile has loaded WhatsApp Flows pages (found). Injected-script context: [WA_SERVER_DRIVEN_UI.md](WA_SERVER_DRIVEN_UI.md) and the research archive topic `in-app-browser-scripts`.

| Path | Content | State observed |
|------|---------|----------------|
| `Default/Cookies` (+ `-journal`) | SQLite cookie store (schema not dumped) | present |
| `Default/IndexedDB/https_flows.whatsapp.net_0.indexeddb.leveldb/` | LevelDB IndexedDB for the Flows origin | tiny (largest file 208 B at 34.4) |
| `Default/Local Storage/leveldb/`, `Default/Session Storage/` | web storage LevelDBs | near-empty |
| `Default/PersistentOriginTrials/`, `Default/Shared Dictionary/`, `Default/shared_proto_db/` (+ `metadata/`), `Default/WebStorage/QuotaManager` | Chromium feature stores | empty / near-empty |
| `Default/Preferences` | JSON; at 34.4 90 B with only `aw_client_hints_cached_per_origin_map` for `https://flows.whatsapp.net` (list of numeric UA-hint codes) | no longer 90 B on 49.6 |
| `Default/blob_storage/<uuid>` | Chromium blob store | new on 49.6 device |
| `last-exit-info` | JSON `{"version":2,"dataArray":[{"pid","timeMillis","appState"}]}`; WebView clean-exit bookkeeping | 81 B at 34.4 |
| `pref_store` | JSON: `android_webview.last_known_app_cache_quota`, `profile.list`, `uninstall_metrics.installation_date2`, `user_experience_metrics.low_entropy_source3` (Chromium low-entropy UMA seed, not a stable device id by design) | 196 B at 34.4 |
| `webview_data.lock` | 18-byte lock marker | present |

49.6 device: 45 files, 240 KB, all named parts present. This is Chromium's own state, not WhatsApp code; cookie/IndexedDB contents were not read.

---

## 8. Small bookkeeping directories

### 8.1 Files and formats

| Path | Format | Content (names only) | Tier |
|------|--------|----------------------|------|
| `app_account_switching/accounts` | JSON, 224 B (34.4), 354 B (49.6 device) | `allAccounts[]` (each a JSON string containing escaped JSON), `current_max_multi_account_unique_dir_id`; per account `dir_id`, `lid`, `jid`, `name`, `username`, `is_external_media_location_user_scoped`; 49.6/2.27.2.2 add `is_logged_out`, `logged_out_timestamp_ms`, `logout_reason` (`USER_INITIATED`, `FORCED_REGISTRATION` as strings), `paymentsOnboardedLid` (`X/18L` `AccountsRegistryFile` readJson/writeJson in 2.27.2.2) | found |
| `app_account_switching/active_account` | 0 B at 34.4 and 49.6 | active dir id per [WA_LOCAL_STORAGE.md §9.3](WA_LOCAL_STORAGE.md) | found |
| `modules/usage_log` | one CSV-ish ASCII line per module | `<module>,last_fg_ver:<v>,first_entry_time:<unix-ms>,last_fg_result:<result>` (`X/0sK` `LoggingMetadataStore` literal `usage_log`) | found |
| `modules/i18n_<lang>_<64-hex>/lib-compressed` | compressed locale-resource module | `i18n_de` at 34.4; `i18n_de` and `i18n_en` on the 49.6 device | found (names) |
| `lib-assets/dso_deps` | 220 B, mixed binary/text | install path of `base.apk` under `/data/app/~~<random>/...` that DSO resolution was computed against | found |
| `lib-assets/dso_lock` | 0 B lock marker | n/a | found |
| `lib-assets/dso_state` | 1 byte (`0x01` on 49.6 device) | state flag | found |
| `app_light_prefs/com.whatsapp/AppModules::Uninstall` | 5 B binary | flag file; `AppModules::*` keys and `last_fg_ver`, `first_request_ver`, `first_entry_time`, `last_fg_result` in `X/0sM` | found (names); layout `inferred` as raw bitset/boolean |

DSO names (`dso_state`, `dso_lock`, `dso_deps`) are literals in `X/OeX`, `X/OET`, `X/MUK` (2.27.2.2). These are the native-library dynamic-loading bookkeeping of the module system, not user data.

### 8.2 Artifacts that are not stock

| Artifact | Why excluded | Tier |
|----------|--------------|------|
| `devtrace_logs/r<N>.jsonl` (`eventType":"hook_config_loaded"`, `payload:{hookCount, packageName}`), `wae_stanzas.txt`, `MessageHistory.db.lck` | WAEnhancer Xposed-module diagnostics seen on the 34.4 capture; none of the strings occurs in 2.27.2.2 smali or assets. Absence evidence only: "not in the stock APK", not proof about the mod. See [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md) | found (absence) |

None of these exist on the 49.6 device data root, and no mod files were observed there (found).

---

## 9. Crash, ANR and log buffers

Log files and minidump staging are listed in [WA_LOCAL_STORAGE.md §10.1](WA_LOCAL_STORAGE.md) (`files/Logs/whatsapp.log` rotation to dated `.gz`, `app_minidumps/`, `crash_upload/`, `anr_report_<n>.dmp`). Additions from this survey:

| Item | Observation | Tier |
|------|-------------|------|
| `cache/Crash Reports/ANR Variations/<hash>` | small text file: 5 comma-separated `<hex>-<hex>` tokens (34.4); 92 B file still present on the 49.6 device; no stack text or symbols; the grouping-key reading (dedupe of similar ANRs before upload) is `inferred` | found (layout); purpose `inferred` |
| Origin of `ANR Variations` | the string is not in 2.27.2.2 smali; likely framework or native, not asserted | `unknown` |
| `cache/crash_upload`, `cache/minidumps`, `cache/account_report` | empty at 34.4; staging purpose from names | found (names) |
| WebView `last-exit-info` | WebView-level clean-exit record (7.2) | found |
| QPL traces | timing markers, no crash data (§3.1) | found |

Whether crash/ANR files carry JIDs or message content was not examined (`unknown`). The WAM-driven upload of device logs (AB string prop 31314, `code:N;code:M`) is in [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md).

---

## 10. Falco: `files/falco/`

Falco is Meta's cross-product client event-logging substrate, embedded in the WhatsApp APK in `libffsingletonmerged.so` (2,419,144 B in 2.27.2.2; 2,379,240 B in 49.6; owns the strings `FFLogger.sql`, `/fflogger_health_counters.bin`, `hc_v2`, `PRAGMA user_version`; found). The Java side only creates the directory.

### 10.1 Relationship to WAM (found / inferred)

WAM events are mirrored into Falco as `wam_<name>_shadow` / `_shadow_sampled` events; the Java logger `X/1fv` appends `_shadow` or `_shadow_sampled` to a name and logs `event.logged` (found, 2.27.2.2). Calling Falco "the Android transport/store that WAM shadow-logs through" is an architectural `inferred` from naming and co-occurrence; no end-to-end code path was traced. Falco also holds non-WAM events, so it is not WhatsApp-specific (found: `account_linking_*`, `age_verification_client_events`, `avatars_core_*`, `assistant_latency_federated` among the configured names). Whether the on-Android `_shadow` convention is code-linked to the `falcoName` field of the WAM event classes is `unknown` (see [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md)).

### 10.2 `FFLogger.sql` schema

Live SQLite database despite the `.sql` extension. 34.4: SQLite 3.53.2 writer, schema version 4, 11 MB incl. WAL. 49.6 device: SQLite 3.54.1, `user_version` 18, 643 KB + 4.4 MB WAL. In 2.27.2.2 the `CREATE`/`ALTER` string set of the native lib is identical to 49.6 (found).

| Table | Columns (34.4 DDL) | Role | Rows 34.4 | Rows 49.6 device |
|-------|--------------------|------|-----------|------------------|
| `batch` | `id`, `identities_hash` (UNIQUE), `timestamp`, `device_id`, `family_device_id`, `os_build_number`, `app_id`, `app_version`, `build_num`, `bundle_id`, `session_id`, `sequence_id`, `consent_state`, `user_identity_type`, `claims`, `account_id`, `actor_id`, `uid`, `identifier`, `proxy_app_id`, `proxy_app_version`, `mode_state`, `lane` | one row per logging identity/session context; carries every device/session/account identifier events are attributed to | 357 | 6 |
| `event` | `id`, `identities_hash`, `name`, `time_in_ms`, `tags`, `sample_rate`, `requested_latency`, `extra`, `extra_binary`, `compression_method`, `trace_id`, `debug_token`, `lane` | logged events; payload in `extra`/`extra_binary` (not inspected) | 95 | 3 |
| `buffer_event` | as `event` without `debug_token`, `lane` | pre-flush staging | 0 | `unknown` |
| `claim` | `id`, `principal_subject_hash`, `claim`, `expires_at` | consent/authorization claim cache with TTL | 2 | 1 |
| `upload` | `id`, `request_data`, `num_events`, `is_compressed`, `compression_method`, `event_names`, `event_timestamps`, `lane` | prepared/sent upload batch (`request_data` = serialized payload, `inferred`) | 0 | `unknown` |
| `collection_constraint` | `id`, `identities_hash`, `node_type`, `value`, `expression_op`, `expression_refs`, `mode_bit` | expression-based collection/sampling constraints | 0 | `unknown` |
| `event_config` | `id`, `event_config_hash` (UNIQUE), `identities_hash`, `event_name`, `sampling_rate`, `collection_constraint_ref`, `is_deidentified` | per-event configuration catalog | 2,616 | 3,479 |
| `checksum` | `id`, `checksum_hash` (UNIQUE), `identities_hash`, `type`, `checksum`, `timestamp` | integrity checksum cache | 1 | 2 |

Indexes: `event_0` on `event(requested_latency)`, `collection_constraint_0` on `collection_constraint(identities_hash)` (34.4); the 49.6 device adds `event_1` and `event_2`.

Changes on the 49.6 device (found): `event` and `buffer_event` gain `device_timezone`, `device_utc_offset_sec`, `clock_offset_ms`, `clock_offset_error_ms`, `clock_offset_source`; `buffer_event.lane` is declared `DEFAULT 0`; migrations are `ALTER`-based. `amendment_outbox` is **not** an `FFLogger.sql` table: it is a string set of a separate bladerunner request-stream outbox store in the same native lib (`xplat/bladerunner/requeststream/outbox/SqliteAmendmentOutboxStore.cpp`, `rs_amendment_outbox`, `DELETE FROM amendment_outbox`), absent from the 49.6 device DB; whether it persists to a file is `unknown`. New 2.27.2.2 strings near it: "database path already open in this process", `setReduceSQLCacheSize`, `PRAGMA cache_size = -80;` (found; meaning not traced).

`batch` growing faster than `event` (357 vs 95 at 34.4) fits one `batch` row per session/login context even with few events (`inferred`; no code path traced). `batch` stores device, family-device, session, account and actor identifiers: the identity attribution of local telemetry lives here, values not read.

### 10.3 Event names in the `event` table

| Capture | Distinct `event.name` values | Tier |
|---------|------------------------------|------|
| 34.4 (11 values) | `canonical_ent_recovery_primary`, `wa_android_storage_monitoring`, `wam_e2e_message_recv_shadow`, `wam_iq_send_shadow`, `wam_login_shadow`, `wam_login_shadow_sampled`, `wam_logout_shadow`, `wam_logout_shadow_sampled`, `wam_message_receive_shadow`, `wam_mex_event_v2_shadow`, `wam_notification_delivery_shadow` | found |
| 49.6 device (2 values, 3 rows) | `wa_pathfinder_android`, `wam_ts_navigation_shadow` | found |

All 11 34.4 names are literals in the 2.27.2.2 shadow-name table (`X/0uR`); `canonical_ent_recovery_primary` also in `X/FRP`, `X/Fir`; `wa_android_storage_monitoring` in `X/RHz`; `wam_ts_navigation_shadow` in `X/0uR`, `X/Fic`; `wa_pathfinder_android` in `X/1gO` (found, 2.27.2.2). Which names a 2.27.2.2 device holds is `unknown`.

### 10.4 `event_config` catalog

| Measure | 34.4 | 49.6 device | Tier |
|---------|------|-------------|------|
| Distinct `event_name` | 2,616 | 3,479 (all 2,616 kept, 863 new) | found |
| Containing `wam_` | 2,353 (90%) | 2,842 (82%) | found |
| Without `wam_` | 263 (10%) | 637 | found |
| With `_test$` prefix | 659 | 659 (unchanged) | found |

The catalog is the client's configured knowledge of loggable events, not what was logged. `_test$` is a literal in smali (`X/1fv`, `X/1P6`, `X/0yj` in 2.27.2.2; in `X/1fv` concatenated onto an event name; in the 49.6 class `X/0oq` one element of a two-item list `{"", "_test$"}`): an event-name prefix variant (`inferred`); its semantics (QA, cohort, namespace) are `unknown`.

### 10.5 `fflogger_health_counters.bin` and `hc_v2/`

| Property | Value | Tier |
|----------|-------|------|
| Size | exactly 2,097,152 B (2 MiB), `file(1)` = `data`, no magic | found (both captures) |
| Occupancy | 7,514 non-zero bytes (0.36%) at 34.4; 3,515 (0.17%) on the 49.6 device | found |
| Record | `<uint16 LE length N><N bytes ASCII key><8 bytes, int64 LE counter inferred>` | found (layout); counter width `inferred` |
| Key shape | `<event_or_component>$#<stage>` (separator `$#`), some keys without suffix | found |
| Stages seen | `event.logged`, `event.persisted`, `event.captured` (new on 49.6), `wa:wa_analytics_captured`, `sys_sql_persistence_store_db_dbop_called`, `sys_sql_persistence_store_db_dbop_succeeded` | found |
| Values | small integers (1 to 8 sampled) | found (34.4) |
| `hc_v2/` | new directory on the 49.6 device with one 56-byte file named by the hex of the package id | found; format `unknown` |

Reads as Falco counting its own pipeline stages (`inferred`): `event.logged` / `event.persisted` / `event.captured` are in the native lib; `wa:wa_analytics_captured` is a literal in `X/1fv` and `WAFalcoLoggerImpl`, not in native; `$#` is a literal in `X/0qC` (2.27.2.2). About 100 keys parse sequentially on the 49.6 file. A fixed 2 MiB buffer with under 1% occupancy is consistent with a pre-sized table (`inferred`).

### 10.6 Falco-adjacent prefs (names only, 49.6 device)

| File | Keys |
|------|------|
| `shared_prefs/wafalco.xml` | `no_init` |
| `shared_prefs/wam_prefs.xml` | `wam_migrated_version` |
| `shared_prefs/lacrima.xml` | `last_boot_completed_s`, `waxl_user_id` |
| `shared_prefs/mc_fetch_tracker.xml` | per-account `last_known_ep_version`, `last_full_fetch_ms` |

### 10.7 Clock-sync stamps in the Falco lib (2.27.2.2 vs 49.6, found by `strings` diff)

| 49.6 | 2.27.2.2 |
|------|----------|
| `clocksync.stamp.v2.boot`, `clocksync.stamp.v2.tag`, `stamp_hash_failed`, `javax/crypto/Mac`, `SecretKeySpec` | all absent |
| n/a | `meta.bootidentity.v1.{boot_id,boot_start,process_id,tag}`, `stamp_boot_identity_mismatch`, `stamp_boot_start_outside_tolerance`, `stamp_taken_near_boot`, `clocksync.net.refused_background`, `setClockSyncInBackground` |
| `edge_transport_failure`, `edge_transport_not_set` | adds `_cancelled`, `_network_changed`, `_not_ready`, `_request_refused`, `_retry_refused`, `_timed_out` |

That stamps moved from an HMAC-style tag to boot-identity fields is `inferred` from string absence/presence; whether the tag is still keyed is `unknown`; the code was not disassembled.

---

## 11. Lacrima experiment cache (`files/lacrima/`)

Byte layout, CRC trailer and the corrected big-endian reading are in [WA_LOCAL_STORAGE.md §10.2a](WA_LOCAL_STORAGE.md). Summary and additions:

| Item | Value | Tier |
|------|-------|------|
| `experiments.bin` | 59 B (34.4 and 49.6 device, both accounts); `experiments.bin.lock` 0 B | found |
| Format (2.27.2.2 reader `X/07J`) | magic `LEXP` (`0x4c455850`), 1-byte version = 1, u16 BE entry count, per entry u16 BE name length + name + typed value (byte/short/int/long), CRC32 trailer; "CRC mismatch, deleting experiments file" | found |
| Flags present | `wa_lacrima_enabled`, `wa_lacrima_keep_legacy`, values zero | found (34.4 / 49.6) |
| Sidecars | `lacrima_poison_flag`, `lacrima_boot_count`, `lacrima_divergence_count` (+ `.tmp` variants); write via `experiments.bin.tmp`, "Atomic rename failed, falling back to direct write" | found (smali literals) |
| `libmlock.so` (new in 2.27.2.2, 42,048 B) | `MLockedFile.mlockBuffer/munlockBuffer`; fallback logs "Failed to initialize mlocked file, using fallback" then "Failed to initialize mapped file" (`X/WaT`, `X/WaS`) | found; "pins buffer in RAM" `inferred` |
| `liblacrimajni.so` | 191 KB (34.4), 163,144 B (2.27.2.2) | found |
| Relation to AB props | purpose-similar (client experiment cache) but a 2-entry binary blob vs thousands of numeric-coded props; no shared naming or wire format | found (absence) / `unknown` relation |

---

## 12. `files/app_state/<slot>`: UI navigation tombstone

| Property | Value | Tier |
|----------|-------|------|
| Size | exactly 2,048 B, null-padded text, no magic | found (34.4, 49.6 device) |
| Slot name | `0` at 34.4, `1` on the 49.6 device; derivation not traced for 2.27.2.2 | `unknown` |
| Content | first line numeric (discarded by the reader), then newline-separated stage tokens | found |
| Tokens (34.4) | `AppInit Resume`, `AppInit End` | found |
| Tokens (49.6 device) | `AppInit Resume`, `Main Create`, `Main Start`, `Main Resume`, `Main>HomeActivity`, `Main Pause`, `HomeActiv...` (more) | found |
| Tokens (2.27.2.2 code, `X/0Bw`) | `AppInit`, `AppInit End`, `Calling End`, `Calling Resume`, ` Resume`, ` backgrounded`, ` visible` | found |
| Reader | `UiNavigationPersistenceManager` (log: `uitombstone not initialized`), `BufferedReader`, first `readLine()` discarded, `\u0000` padding handled (was `X/0Bq` in 49.6) | found |
| Meaning of line 1 (PID, boot counter, other) | not parsed by the reader; ruled out as a fixed constant | `unknown` |

Reads as a fixed-size crash/restart navigation breadcrumb (`inferred`).

---

## 13. `files/e2e/`

34.4 survey: directory existed, 0 files. 49.6 device: **does not exist** in either account. No smali constructs a directory named `e2e` (the only `e2e` literals are job-type tags such as `SendE2eStatusJob`, found, 49.6). Signal state lives in `databases/axolotl.db` (WAL present on the 49.6 device; [WA_LOCAL_STORAGE.md §5](WA_LOCAL_STORAGE.md)). Whether any 2.27.2.2 path creates `files/e2e/` was not re-checked (`unknown`).

---

## 14. What telemetry and caches hold locally

| Store | Data classes held | Identifiers stored | Tier |
|-------|-------------------|--------------------|------|
| QPL traces | request timing, AB keys, `doc_id`, operation name, payload format flags | no account ids observed in key set (found); AB-key strings expose experiment membership | found |
| QPL sampling config | sampling rules, AR-effect vocabulary, serialized auth context | token-shaped strings and a numeric device/session id (34.4) | found (34.4) |
| `cache/voip` | bitrates, RTT, packet loss, call duration, end reasons, participant counts | hashed self/peer IPs, per-call participant group id | found (34.4) |
| Falco `batch` | identity/session context | device id, family device id, session id, account id, actor id, uid (column names; values not read) | found (schema) |
| Falco `event` | shadow-logged WAM events + Falco-native events | `trace_id`, `debug_token`, session via `identities_hash` | found (schema) |
| Falco `claim` | consent/authorization claims | hashed principal | found (schema) |
| Health counters | per-event stage counters | none | found |
| Lacrima | experiment flags | `waxl_user_id` key in `lacrima.xml` (pref name only) | found (names) |
| `app_state` | UI stage breadcrumbs | numeric first line (meaning `unknown`) | found |
| Network caches | DNS entries, TLS/QUIC tickets and PSK secrets, component payloads | WhatsApp CDN host names; ticket/PSK secrets | found / `inferred` for ticket content |
| `app_account_switching/accounts` | account registry | JID, LID, display name, username per account | found (key names) |

Retention (what the code or format actually bounds):

| Store | Bound | Tier |
|-------|-------|------|
| `thumb_decoded_cache` | 50 MiB LRU | found |
| `FLOWS_ENTRYPOINT_METADATA_CACHE` | 1 MiB cap | found (2.27.2.2) |
| Falco `claim` | `expires_at` TTL | found (column) |
| Health counters | fixed 2 MiB buffer | found |
| `app_state` | fixed 2,048 B | found |
| `experiments.bin` | deleted on CRC mismatch | found |
| TLS PSK / tickets | `ticketLifetime` per ticket (RFC 8446 field) | found (field name) |
| Any `cache/` entry | OS eviction | found (framework semantics) |
| QPL files, `cache/voip`, Falco `event` / `batch` / `upload` rotation and upload-clearing | not determined | `unknown` |

---

## 15. Version delta summary

| Item | 34.4 capture | 49.6 device / 49.6 code | 2.27.2.2 |
|------|--------------|-------------------------|----------|
| `cache/` | 5.2 MB, ~35 subdirs | 14.9 MB, 43 subdirs | `unknown` |
| watls PSK class | `WatCache$WsPsk` | `WtCachedPsk`, `certs[]` added | `WtCachedPsk` confirmed |
| Bloks `DiskCacheMetadata` | 2 fields | + `responseWallClockTimestampMs` | confirmed |
| `app_qpl` configs | 4 files | 5 files; version int + Falco directive | `qpl_sampling_config_v2.%s` + `_%s` variant literal |
| `cache/voip` | 6 files | 3 files | strings confirmed in `libwhatsapp.so` |
| `tigon_cache/` | absent | present (`dns`, `secure_tcp_resumption`) | `TeeTigonHttpClient` builds it |
| FFLogger | 8 tables, schema v4 | + clock columns, `user_version` 18 | table/column strings identical to 49.6 |
| Falco clock-sync | n/a | HMAC-style stamp strings | boot-identity fields |
| Lacrima format | read as u16 LE | CRC32 verified, BE | confirmed; + `libmlock.so` |
| `accounts` JSON | 6 keys | + logout fields, `paymentsOnboardedLid` | confirmed |
| `files/e2e/` | empty dir | absent | `unknown` |
| WAEnhancer artifacts | present | absent | not in stock smali |

---

## 16. Key distinctions

| Do not confuse | Distinction |
|----------------|-------------|
| Falco vs WAM | WAM defines events and the TLV wire format; Falco is the Meta-wide logger/store the shadow copies go through on Android (`inferred`). Falco also logs non-WAM events |
| QPL vs WAM | QPL = timed marker traces + its own sampling config; independent systems |
| Lacrima vs AB props | both client experiment caches; different format, scale and platform provenance |
| `watls-sessions` vs `tigon_http_client/*_resumption_fizz` | two independent TLS resumption stores: WhatsApp-specific media-CDN path vs the shared Meta Tigon/Fizz stack |
| `app_webview/` vs `cache/WebView` | app-private Chromium profile vs system WebView HTTP cache |
| `no_backup/` vs `cache/` | both excluded from backup; `no_backup/` is not evicted, `cache/` is |
| `amendment_outbox` vs FFLogger tables | outbox is a separate bladerunner store, not in `FFLogger.sql` |
| Device captures vs 2.27.2.2 | sizes and contents come from older builds; 2.27.2.2 evidence is code/lib strings only |

---

## 17. Notes / limits

Static analysis only; nothing here was exercised at runtime and no traffic was intercepted. All device-data statements come from file-layout surveys of other builds (2.26.34.x test install, 2.26.49.6 device); only names, sizes, key and column names were read, never values. Secrets present in the surveyed data (QPL-embedded tokens, TLS PSK bytes, Tigon resumption blobs, Falco identifiers, account registry values) are described by location and field name only and are not reproduced. Obfuscated class ids (`X/0nU`, `X/XeS`, `X/0C7`, `X/18L`, `X/07J`, `X/0Bw`, `X/1fv`, `X/EK6` and others) are 2.27.2.2 locators that rotate per build, not stable names.

Re-checked by `rg` on the 2.27.2.2 apktool tree for this report: presence of `qpl_sampling_config_v2`, `watls-sessions`, `FLOWS_ENTRYPOINT_METADATA_CACHE`, `tigon_cache`, `thumb_decoded_cache`, `uitombstone`, `lacrima_poison_flag`, `DiskCacheMetadata`, `WtCachedPsk`. Everything else is carried from the research archive's 2026-12-30 re-verification, not re-read.

| # | Unknown / unverified item |
|---|---------------------------|
| 1 | Any 2.27.2.2 on-device layout, size, count or file content (no 2.27.2.2 data root exists) |
| 2 | On-disk file name and content of `cache/watls-sessions` in 2.27.2.2 (49.6 directory was empty) |
| 3 | Per-marker sample rates inside `qpl_sampling_config_v2.*` (Java object graph not deserialized) |
| 4 | Whether 49.6/2.27.2.2 `app_qpl` configs still embed token strings |
| 5 | Whether the `qpl_sampling_config_v2_%s` variant is new vs 49.6 |
| 6 | QPL trace file rotation/pruning; whether non-network markers are written; whether `per_user` appears on every record |
| 7 | Meaning of the leading integer in `cache/voip/*.json`; expansion of `uaqc`; reversibility of `call_participants_identifier`; whether voip records feed a WAM call event |
| 8 | Field boundaries of `tigon_http_client/dns` and `tigon_cache/dns`; actual ticket content of the Fizz/mvfst blobs (`inferred` only) |
| 9 | Why Bloks `__disk_metadata` shrank from 332 B to 26 B on 49.6 |
| 10 | Whether `FLOWS_ENTRYPOINT_METADATA_CACHE` is a `DiskLruCache` by class in 2.27.2.2 (by name only `inferred`); its absence on the 49.6 device |
| 11 | Numeric `Profile Pictures/` filename scheme (JID/LID-derived is unconfirmed) |
| 12 | Origin of `cache/Crash Reports/ANR Variations`; whether crash/ANR files carry JIDs or content |
| 13 | Semantics of the `_test$` event-name prefix |
| 14 | Whether the Falco `_shadow` convention is code-linked to WAM `falcoName`; no end-to-end Falco-WAM code path traced |
| 15 | `collection_constraint` / `upload` steady state (empty at 34.4) and `buffer_event` rows |
| 16 | Whether `amendment_outbox` persists to a file; meaning of the new 2.27.2.2 outbox strings |
| 17 | Whether the Falco clock-sync stamp tag is still keyed after the string changes; code not disassembled |
| 18 | `hc_v2/` file format; exact counter width of health-counter records |
| 19 | `app_state` slot-name derivation and the meaning of line 1 |
| 20 | Whether anything creates `files/e2e/` in 2.27.2.2 |
| 21 | Backup inclusion of `app_qpl/`, `app_account_switching/`, `modules/`, `lib-assets/`, `files/falco/`, `files/lacrima/`, `files/app_state/` (manifest rules not re-read for this report) |
| 22 | Which cache directories are duplicated per secondary account under `accounts/<dir_id>/` |
| 23 | Native-lib function-level changes for the cache/telemetry files across the 63 changed libs (only string presence checked) |
| 24 | Contents of media caches and `app_webview/` Chromium stores (content never opened) |
| 25 | Upload path, cadence and server-side handling of Falco `upload` rows and QPL traces (client storage only; no network behaviour documented) |

Header Version is 2.27.2.2 because the code-level claims (names, field lists, format-parsing) were checked against that build; each device-layout claim keeps its own source tag.
