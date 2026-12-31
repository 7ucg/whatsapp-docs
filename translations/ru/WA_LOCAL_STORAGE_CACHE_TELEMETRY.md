<!-- src-sha1: 136385074686d1e665ee7b215e968106d3562959 -->
# WhatsApp Локальное хранилище: кэши и телеметрия — Full RE Report
**Версия:** 2.27.2.2 | **Дата:** 2026-12-31
**Охват:** Каталоги кэша на устройстве (`cache/`, `no_backup/`, `app_webview/`, `app_qpl/`, малые служебные каталоги), трассы производительности QPL, записи метрик VoIP, транспортные кэши (Tigon, Fizz/mvfst, watls, Bloks, Flows), буферы crash/ANR и хранилища телеметрии в `files/` (Falco `FFLogger.sql`, счётчики здоровья, Lacrima, `app_state`): расположение, форматы, хранение, что сохраняется локально. Только структура, без значений

---

## 1. Обзор

Этот отчёт — дополнение о кэшах и телеметрии к [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (базы данных, prefs, бэкапы, поведение при wipe; его §9 и §10 дают краткую форму того, что подробно описано здесь). Конвейер событий WAM описан в [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md), AB props — в [WA_AB_PROPS.md](WA_AB_PROPS.md), поставляемые нативные библиотеки — в [WA_NATIVE_LIBS.md](WA_NATIVE_LIBS.md), сигнализация звонков — в [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md). Здесь не повторяются: схемы SQLite для `msgstore.db` и ей подобных, матрица wipe/logout, инвентарь ключей SharedPreferences.

Доказательства происходят из трёх источников разного возраста. Каждое утверждение несёт свой источник, если это не версия из заголовка:

| Тег | Источник | Что может доказать |
|-----|----------|--------------------|
| 2.27.2.2 | потребительский smali apktool + строки `Libs/*.so` (перепроверка research archive 2026-12-30, точечная перепроверка через `rg` по дереву 2.27.2.2 для этого отчёта) | литералы имён классов/полей/файлов, код разбора форматов |
| 49.6 device | приватная выгрузка структуры установки 2.26.49.6 (только имена файлов/таблиц/столбцов) | раскладка, размеры, количества в этой сборке |
| 34.4 capture | обзор корня данных тестовой установки от 2026-08-28 (эпоха 2.26.34.x) | исходные раскладки, байтовые форматы малых файлов |

Ничто в этом отчёте не является `tested` (ни один путь кода не выполнялся). Корня данных 2.27.2.2 на устройстве не существует, поэтому каждый размер, количество и содержимое каталога ниже для 2.27.2.2 — `unknown`, если не указано иное. Весь анализ статический.

| Хранилище | Путь (в корне данных) | Формат | Владелец | В бэкапе | Раздел |
|-----------|-----------------------|--------|----------|----------|--------|
| Трассы QPL | `cache/qpl/qpl_<ver>_0.txt` | NDJSON | Meta QPL (`libqpl.so`, Java-писатель) | нет (кэш) | 3.1 |
| Конфиг сэмплирования QPL | `app_qpl/qpl_sampling_config_v2.<hash>` | сериализация Java | Meta QPL / директива Falco | `unknown` | 3.2 |
| Записи метрик VoIP | `cache/voip/*.json` | фрагмент JSON, голое целое в первой строке | стек звонков `libwhatsapp.so` | нет (кэш) | 4 |
| Транспортные кэши Tigon | `cache/tigon_http_client/`, `cache/tigon_cache/` | двоичные блобы | Meta Tigon/Fizz/mvfst | нет (кэш) | 5.1 |
| Кэш сессий watls | `cache/watls-sessions` | JSON + сериализованный в Java PSK | WhatsApp `com.whatsapp.net.tls13` | нет (кэш) | 5.2 |
| Кэш компонентов Bloks | `cache/bloks_entrypoints_shared_templates_session_scoped/` | блоб + сериализованные в Java метаданные | библиотека Bloks, происходящая из Instagram | нет (кэш) | 5.3 |
| Кэш точек входа Flows | `cache/FLOWS_ENTRYPOINT_METADATA_CACHE/` | дисковый кэш с ограничением размера | WhatsApp Flows | нет (кэш) | 5.4 |
| Кэши изображений / миниатюр / стикеров | `cache/thumb_decoded_cache`, `webp_static_cache`, `stickers_cache`, ... | двоичные изображения | UI WhatsApp | нет (кэш) | 6 |
| БД WorkManager | `no_backup/androidx.work.workdb` | SQLite WAL | AndroidX | исключена по замыслу | 7.1 |
| Встроенный профиль WebView | `app_webview/` | раскладка профиля Chromium | встроенный браузер | `unknown` | 7.2 |
| Реестр аккаунтов, служебные данные модулей/DSO | `app_account_switching/`, `modules/`, `lib-assets/`, `app_light_prefs/` | JSON / текст / байты-флаги | WhatsApp | `unknown` | 8 |
| Буферы crash / ANR | `cache/Crash Reports/`, `crash_upload/`, `minidumps/`, `app_minidumps/` | дампы, список хешей | репортёры сбоев | нет (кэш) / `unknown` | 9 |
| Хранилище событий Falco | `files/falco/FFLogger.sql` (+ WAL) | SQLite | `libffsingletonmerged.so` | `unknown` | 10 |
| Счётчики здоровья Falco | `files/falco/fflogger_health_counters.bin`, `hc_v2/` | записи с префиксом длины | `libffsingletonmerged.so` | `unknown` | 10.5 |
| Кэш экспериментов Lacrima | `files/lacrima/experiments.bin` | двоичный, трейлер CRC32 | `liblacrimajni.so` + Java | `unknown` | 11 |
| Надгробие жизненного цикла приложения | `files/app_state/<slot>` | текст с null-заполнением | `UiNavigationPersistenceManager` | `unknown` | 12 |

### 1.1 Классы бэкапа и вытеснения (`found`, семантика фреймворка Android)

| Класс | API каталога | Поведение вытеснения / бэкапа |
|-------|--------------|-------------------------------|
| Кэш | `getCacheDir()` → `cache/` | ОС может вытеснить в любой момент; никогда не входит в авто-бэкап Android |
| No-backup | `getNoBackupFilesDir()` → `no_backup/` | никогда не бэкапится, не вытесняется |
| Приватные файлы | `getFilesDir()` → `files/` | сохраняется до wipe; включение в бэкап определяется правилами манифеста в [WA_LOCAL_STORAGE.md §7.4](WA_LOCAL_STORAGE.md) |
| Каталоги приложения | `getDir(<name>)` → `app_<name>/` | тот же класс, что и `files/` |

---

## 2. Раскладка корня данных для частей кэша/телеметрии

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

Вторичные аккаунты хранят собственные `cache/`, `files/` и `no_backup/` в `accounts/<dir_id>/` (`found`, 49.6 device: каталог `1013` содержал около 169 МБ; `1008`/`1009` были почти пустыми каркасами). Какие из классов кэша ниже дублируются для каждого аккаунта, `unknown`.

---

## 3. QuickPerformanceLogger (QPL)

QPL — фреймворк Meta для инструментирования производительности Android. Он не зависит от WAM: WAM определяет аналитические события, QPL записывает трассы маркеров с замерами времени и имеет собственный конфиг сэмплирования. Свидетельств того, что одна из систем использует транспорт другой, нет (`found`: отсутствие в обследованном коде/данных, `inferred`, что они независимы).

### 3.1 `cache/qpl/qpl_<version>_0.txt` (`found`, литералы писателя 2.27.2.2; раскладка из 34.4 / 49.6)

JSON с разделителем-переводом строки, один файл на версию приложения (49.6 device: `qpl_2.26.47.5_0.txt` 109 КБ / 143 строки и `qpl_2.26.49.6_0.txt` 42 КБ / 53 строки; 34.4: два файла около 14 КБ и 22 КБ, 46 записей в большем). Писатель — файловый писатель QPL (`X/0C7` в 2.27.2.2; `X/0C3` в 49.6; только локатор). Части имени файла `qpl` и `qpl_` там — литералы.

Строка 1 (заголовок): `{"app_version":"<x.y.z.w>","app_build_number":<int>}`.

| Ключ | Тип | Значение |
|------|-----|----------|
| `marker_id` | int | id маркера QPL (также литерал в `X/1fs`) |
| `instance_id` | int | экземпляр этого маркера |
| `action_id` | int | завершающее действие маркера |
| `method` | string | метод сэмплирования, наблюдаемое значение `random_sampling` |
| `per_user` | литерал в писателе | присутствует как строка-ключ в 2.27.2.2/49.6; выдаётся ли в каждой записи, `unknown` |
| `sample_rate` | number | применённая частота сэмплирования |
| `duration_ns` | int | длительность маркера |
| `wa_ab_key2`, `wa_ab_expo_key` | CSV string | ключи AB props / ключи экспозиции, активные для маркера |
| `points[]` | array | таймлайн `{name, time_since_start_ns}`; наблюдаемые имена `request_start`, `request_end`, `decoding_start`, `decoding_end` |
| `annotations` | object | наблюдаемые `operation_name`, `data_format`, `doc_id` (строки) |
| `annotations_bool` | object | наблюдаемые `has_data`, `is_pando` |

Наблюдаемый класс содержимого (34.4): маркеры времени запросов GraphQL/MEX, то есть клиентская трасса производительности сетевых запросов с ключом `doc_id` ([WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md)). `inferred` по аннотациям `operation_name` / `doc_id` и именам `points`. Пишутся ли несетевые маркеры, `unknown`. Политика ротации / очистки файлов старых версий `unknown` (на 49.6 device сосуществовали две версии).

### 3.2 `app_qpl/qpl_sampling_config_v2.<64-hex-hash>` (`found`)

| Свойство | Значение | Источник |
|----------|----------|----------|
| Шаблон имени | `qpl_sampling_config_v2.%s` (`%s` = 64-hex хеш); `qpl_sampling_config_v2_%s` также встречается в `FFSamplingBridgeJava` (2.27.2.2; новизна относительно 49.6 `unknown`) | smali 2.27.2.2 (`X/XeS`, `FFSamplingBridgeJava`) |
| Контейнер | `java.io.ObjectInputStream`, магия `AC ED 00 05` | 34.4 capture + smali |
| Первое поле | `int` версия конфига, сверяется с поддерживаемой версией (`unsupported config version %d`) | smali 2.27.2.2 |
| Тег лога / ошибка | `QPLConfig`; `Failed to deserialize config - file may be corrupted` | smali 2.27.2.2 |
| Связанная директива | `com.facebook.logginginfra.falco.SetQPLConfigDirective` (директива Falco HyperThrift, переносимая в конфиге) | smali 2.27.2.2 |
| Количество / размер файлов | 4 файла, от 6,5 до 7,4 КБ (34.4); 5 файлов, от 6 559 до 8 986 Б (49.6 device) | выгрузки |
| Читаемый словарь | `revision_id`, `style_type`, `session_id`, `effect_instance_id`, `min_version`, `model_type`, `product_session_id`, `version` | строки 34.4 |

Словарь читается как конфигурация сэмплирования камеры/AR-эффектов (`inferred`: имена полей `effect_instance_id`, `model_type`, `style_type`). Значения частоты сэмплирования по маркерам не десериализовались (`unknown`).

**Чувствительность (`found`, 34.4 capture):** извлечённые строки всех четырёх конфигов содержали живые строки в форме токенов и числовой идентификатор устройства/сессии, по-видимому из объекта контекста аутентификации, сериализованного вместе с правилами сэмплирования (причина `inferred`). Относитесь к `app_qpl/` как к каталогу с учётными данными; значения здесь не воспроизводятся. Встраивают ли конфиги 49.6/2.27.2.2 по-прежнему строки токенов, не проверялось.

---

## 4. `cache/voip/*.json`: записи метрик звонков на устройстве

Локальное, вытесняемое хранилище записей качества звонков и истории звонков, пишется нативным стеком звонков (`libwhatsapp.so`). Строки типов записей и полей присутствуют в библиотеке 2.27.2.2 (`found`: `WA_STORAGE_ROOT_NODE`, `WA_STORAGE_TIMESTAMP`, `kCallingHistoryDialRecordType`, `kCallingHistoryCallStateV1RecordType`, `kAudioDeviceRestartRecordType`, `detailed_transport_record`, `call_self_ip_str_hashed`, `uaqc_record`, `wa_voip_history`).

**Формат файла (`found`, 34.4 capture):** несмотря на расширение, это не стандартный JSON. Первая строка — голое десятичное целое (наблюдались 10-значные значения; смысл, длина или контрольная сумма, `unknown`), далее фрагмент JSON без внешних фигурных скобок:

```
<int>
"WA_STORAGE_ROOT_NODE": { "<RecordType>": { "WA_STORAGE_TIMESTAMP": "<unix-ms>", "<field>": "<string>", ... }, "<RecordType>": { ... } }
```

Все значения, включая числа, — строки в кавычках.

| Файл | Наблюдаемые поля записи (34.4) | На 49.6 device |
|------|--------------------------------|----------------|
| `detailed_transport_record_record.json` | `call_self_ip_str_hashed`, `call_peer_ip_str_hashed` (хешированные, не сырые IP), `p2p_enabled`, `video_tx_bitrate`, `video_rx_bitrate`, `call_avg_rtt` / `call_min_rtt` / `call_max_rtt`, `video_tx_pkt_loss_pct` | отсутствует |
| `kAudioDeviceRestartRecordType_record.json` | `audio_device_preference`, `is_fatal_error` | отсутствует |
| `kCallingHistoryCallStateV1RecordType_record.json` | `call_participants_identifier`, `call_participants_num`, `call_end_reconnecting`, `call_end_by_user_hangup`, `call_duration_ms` | присутствует |
| `kCallingHistoryDialRecordType_record.json` | та же обёртка, история звонков по пути набора (2,2 КБ в 34.4; поля не перечислены) | присутствует |
| `uaqc_record_record.json` | та же обёртка, запись качества звонка (2,9 КБ в 34.4; поля не перечислены; расшифровка `uaqc` `unknown`) | отсутствует |
| `wa_voip_history.json` | `call_participants_identifier`, `call_participants_num` | присутствует |

Шесть файлов в 34.4 (от 202 Б до 2,9 КБ), три на 49.6 device. `call_participants_identifier` — значение группировки по звонку; обратимо ли оно в JID, `unknown`. Это хранилище — локальные метрики, отличное от сообщений сигнализации в [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md). Питают ли эти записи событие звонка WAM (например `WamCall`, [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md)), `unknown`.

---

## 5. Сетевые кэши и кэши компонентов

### 5.1 Tigon / Fizz / mvfst (`cache/tigon_http_client/`, `cache/tigon_cache/`)

Tigon — стек HTTP/QUIC-клиента Meta. `tigon_http_client` — литерал в smali (`X/1gD`, также `tigon_http_client_dgw`); `tigon_cache` строится `TeeTigonHttpClient` через `File(getCacheDir(), "tigon_cache")` (2.27.2.2, `found`). Имена файлов возобновления `mvfst_resumption_fizz` и `secure_tcp_resumption_fizz` — строки только в `libwhatsappmerged.so`, но не в новой `libdgw-tigon-service.so` (`found`, 2.27.2.2).

| Файл | Роль | Размер 34.4 | Размер 49.6 device | Уровень |
|------|------|-------------|--------------------|---------|
| `tigon_http_client/dns` | имя хоста + метки времени + поля в форме TTL; читаемые хосты — имена CDN/API WhatsApp (`whatsapp.com`, `static.whatsapp.net`, `scontent.whatsapp.net`, `mmg.whatsapp.*`, `media-*.cdn.whatsapp.net`) | 635 Б | 928 Б | `found` (имена); границы полей `unknown` |
| `tigon_http_client/mvfst_resumption_fizz` | кэш возобновления сессии QUIC (mvfst/Fizz) | 4,9 КБ | 7 164 Б | `found` (имя); содержимое `inferred` как TLS/QUIC-тикеты |
| `tigon_http_client/secure_tcp_resumption_fizz` | кэш возобновления сессии TCP TLS 1.3 (Fizz) | 708 Б | 1 408 Б | то же |
| `tigon_cache/dns` | второй кэш DNS | н/д | 302 Б | `found` (49.6) |
| `tigon_cache/secure_tcp_resumption` | второй кэш возобновления | н/д | 686 Б | `found` (49.6) |

Блобы возобновления по умолчанию чувствительны (`inferred`: содержат секреты session-ticket); не декодированы и не процитированы. Содержимое любого из каталогов в 2.27.2.2 — `unknown`.

### 5.2 `cache/watls-sessions`: кэш PSK TLS 1.3 WhatsApp

Полное описание в [WA_LOCAL_STORAGE.md §9.2a](WA_LOCAL_STORAGE.md); здесь только дельта. Код: `X/0nU` (`WtPersistentSessionCacheImpl`, теги лога `readSession`, `putSession`, `removeSession`, `getCacheDir`) в 2.27.2.2.

| Аспект | 34.4 capture | Код 2.27.2.2 (`found`) |
|--------|--------------|------------------------|
| Расположение | `cache/watls-sessions` как один файл, имя = base64 от `<sni>#<port>#<cipher>` | каталог `watls-sessions` в `getCacheDir()`; на 49.6 device это был **пустой каталог** |
| JSON | `{sni, port, cipher, psks[]}` | добавляет `certs[]` из `{type, data}` (тип сертификата + закодированные байты) |
| Класс PSK | `com.whatsapp.net.WatCache$WsPsk` | `com.whatsapp.net.tls13.WtCachedPsk`, `serialVersionUID` 0x5084d15; строки `WatCache` не осталось |
| Поля PSK | `psk`, `certsIssuer`, `ticketAgeAddend`, `ticketIssueTime`, `ticketLifetime`, `maxEarlyDataSize`, `useTestTime`, `sni`, `cipher` | `pskVal` (byte[]), `ticket` (byte[]), `certsID` (byte), `ticketAgeAdd`, `ticketIssuedTime`, `ticketLifetime`, `maxEarlyDataSize`, `useTestTime`, `sni`, `cipher` |

Раскладка на диске в 2.27.2.2 (именование файлов, содержимое JSON) `unknown`: код пишет те же ключи, но заполненного экземпляра 2.27.2.2 или 49.6 не наблюдалось. Байты секрета PSK — живой ключевой материал и не транскрибируются.

### 5.3 Кэш запросов компонентов Bloks (`cache/bloks_entrypoints_shared_templates_session_scoped/`)

| Пункт | Значение | Уровень |
|-------|----------|---------|
| Раскладка | один блоб с именем-хешем (24 КБ в 34.4) + `__disk_metadata`; подкаталог `__out_of_scope__/` в 34.4; подкаталоги `1013/` и `__out_of_scope__/` на 49.6 (только файл метаданных) | `found` (выгрузки) |
| Класс метаданных | `com.instagram.common.bloks.componentquery.cache.DiskCacheMetadata` (сериализован в Java; `smali_classes6` в 2.27.2.2) | `found` |
| Поля | `responseCreatedTimestampMs` (long), `responseWallClockTimestampMs` (long, новое с 49.6), `resources` (`BloksComponentQueryResources`); `toString` по-прежнему называет только первое | `found` (2.27.2.2) |
| Размер `__disk_metadata` | 332 Б в 34.4; 26 Б на 49.6 device (начинается с `AC ED 00 05 73 72`, слишком коротко для полного объекта) | `found`; причина уменьшения размера `unknown` |

Имена пакетов `com.instagram.*` показывают, что библиотека Bloks — общий код Instagram/Meta, а не специфичный для WhatsApp (`found`). Контекст server-driven UI в [WA_SERVER_DRIVEN_UI.md](WA_SERVER_DRIVEN_UI.md).

### 5.4 `cache/FLOWS_ENTRYPOINT_METADATA_CACHE/`

| Пункт | Значение | Уровень |
|-------|----------|---------|
| Код | `X/EK6` строит `File(getCacheDir(), "FLOWS_ENTRYPOINT_METADATA_CACHE")` с лимитом 1 МиБ (`0x100000`) через Closeable-класс кэша (`X/HXx`) | `found` (2.27.2.2) |
| Ключи | `FLOW_ENTRY_POINT`, `CLICK_SEQUENCE_NUMBER`, `AD_CONTEXT` | `found` (2.27.2.2) |
| На диске (34.4) | две 105-байтовые записи с именем-хешем + `journal` в формате `libcore.io.DiskLruCache` (строка-магия, версия `1`, `DIRTY`/`CLEAN <key> <size>`) | `found` (34.4) |
| На диске (49.6 device) | каталог отсутствует | `found` |
| Что класс — это `DiskLruCache` | по формату журнала в 34.4; для 2.27.2.2 только `inferred` (класс не назван этой строкой) | `inferred` |

Хранит метаданные точек входа WhatsApp Flows (ключи контекста ad-click / CTWA по именам; семантика `inferred`).

---

## 6. Кэши медиа и изображений (`cache/`)

Только структура и имена; содержимое изображений не открывалось. Двоичные файлы с именами-хешами или id.

| Каталог | Класс содержимого | Размер / количество | Уровень |
|---------|-------------------|---------------------|---------|
| `thumb_decoded_cache` | декодированные миниатюры, дисковый LRU **52 428 800 Б (50 МиБ)** (`0x3200000` рядом с именем; `X/Gtc` в 2.27.2.2) | 27 файлов в 34.4 | `found` |
| `webp_static_cache` | статический webp (стикеры/эмодзи) | 45 файлов в 34.4 | `found` (имя) |
| `stickers_cache`, `stickers_preview_images` | данные стикеров и превью | `unknown` | `found` (имя) |
| `Profile Pictures/` | `.jpg` с именем из голого числового id, в области аккаунта | 4 файла в 34.4; числовая схема `unknown` (вывод из JID/LID `inferred`, не подтверждён) | `found` |
| `ProfilePictureTemp/`, `avatar-temporary/` | буфер | пусты в 34.4 | `found` |
| `interop_image_cache` | кэш изображений для interop-чатов | 4 файла в 34.4 | `found` (имя) |
| `music_album_artwork`, `ar_effects_cache`, `mlkit_docscan_ui_client` | обложки, ресурсы AR-эффектов, ресурсы UI ML для сканирования документов | `unknown` | `found` (имя) |
| `WebView` | HTTP-кэш системного WebView, отличный от `app_webview/` | `unknown` | `found` (имя) |
| `.facebook_cache` (75 файлов), `ai_presets_thumbnails`, `LARGE_ML_MODEL`, `pathfinder`, `events`, `event_cover_images`, `hatch_workspace_thumbs`, `lottie_network_cache` | новые на 49.6 device по сравнению с 34.4 | количества `unknown`, кроме `.facebook_cache` | `found` (49.6 device) |
| `hatch_space_images`, `meta_ai_thread_photo_uploads`, `ML_MODEL` | названы в [WA_LOCAL_STORAGE.md §9.2](WA_LOCAL_STORAGE.md) по коду | `unknown` | `found` (код) |
| `account_report`, `crash_upload`, `minidumps`, `SSLSessionCache`, `simple_db_migration`, `export_*` (`export_chats`, `export_gdpr`, `export_personal_dyi`, `export_business_dyi`, `export_business_activity`, `export_chat_folder`), `flows_responses`, `bk_cache_dir` | буферные каталоги, пусты в 34.4 (`bk_cache_dir` содержал 31-байтовый `journal`); назначение по именам, `inferred` | пусто | `found` (имена) |

Свободные файлы только в 34.4: шесть `.tmp` с числовыми именами (от 514 до 744 Б) и `MessageHistory.db.lck` (0 Б); оба отсутствуют на 49.6 device. `MessageHistory.db.lck` отсутствует в smali/assets 2.27.2.2 и считается не штатным (см. §8.2). Постоянные медиа (дерево `Media/WhatsApp <Category>/`) — не кэш: [WA_LOCAL_STORAGE.md §9.4](WA_LOCAL_STORAGE.md).

---

## 7. `no_backup/` и `app_webview/`

### 7.1 `no_backup/` (`found`, 34.4 и 49.6 device: ровно эти записи, от 632 до 640 КБ)

| Файл | Содержимое | Почему здесь |
|------|------------|--------------|
| `androidx.work.workdb` (+ `-shm`, `-wal`) | SQLite БД AndroidX WorkManager (отложенные фоновые задания), режим WAL; 112 КБ + 32 КБ + 495 КБ в 34.4 | восстановленное устройство не должно возобновлять задания предыдущей установки (обоснование `inferred`) |
| `com.google.android.gms.appid-no-backup` | 0-байтовый маркер Play Services | стандартное соглашение GMS (instance-id не должен восстанавливаться); не код WhatsApp |

### 7.2 `app_webview/`: приватный для приложения профиль Chromium встроенного браузера

Стандартный каталог данных Chromium WebView (профиль `Default/`), отдельный от системного кэша `cache/WebView`. Присутствующее происхождение IndexedDB — `https_flows.whatsapp.net_0`, то есть профиль загружал страницы WhatsApp Flows (`found`). Контекст внедряемых скриптов: [WA_SERVER_DRIVEN_UI.md](WA_SERVER_DRIVEN_UI.md) и тема research archive `in-app-browser-scripts`.

| Путь | Содержимое | Наблюдаемое состояние |
|------|------------|-----------------------|
| `Default/Cookies` (+ `-journal`) | хранилище cookie SQLite (схема не выгружалась) | присутствует |
| `Default/IndexedDB/https_flows.whatsapp.net_0.indexeddb.leveldb/` | LevelDB IndexedDB для источника Flows | крошечный (самый большой файл 208 Б в 34.4) |
| `Default/Local Storage/leveldb/`, `Default/Session Storage/` | LevelDB веб-хранилищ | почти пусты |
| `Default/PersistentOriginTrials/`, `Default/Shared Dictionary/`, `Default/shared_proto_db/` (+ `metadata/`), `Default/WebStorage/QuotaManager` | хранилища функций Chromium | пусты / почти пусты |
| `Default/Preferences` | JSON; в 34.4 90 Б только с `aw_client_hints_cached_per_origin_map` для `https://flows.whatsapp.net` (список числовых кодов UA-подсказок) | на 49.6 уже не 90 Б |
| `Default/blob_storage/<uuid>` | хранилище блобов Chromium | новое на 49.6 device |
| `last-exit-info` | JSON `{"version":2,"dataArray":[{"pid","timeMillis","appState"}]}`; учёт чистого завершения WebView | 81 Б в 34.4 |
| `pref_store` | JSON: `android_webview.last_known_app_cache_quota`, `profile.list`, `uninstall_metrics.installation_date2`, `user_experience_metrics.low_entropy_source3` (источник UMA с низкой энтропией Chromium, по замыслу не стабильный id устройства) | 196 Б в 34.4 |
| `webview_data.lock` | 18-байтовый маркер блокировки | присутствует |

49.6 device: 45 файлов, 240 КБ, все названные части присутствуют. Это собственное состояние Chromium, а не код WhatsApp; содержимое cookie/IndexedDB не читалось.

---

## 8. Малые служебные каталоги

### 8.1 Файлы и форматы

| Путь | Формат | Содержимое (только имена) | Уровень |
|------|--------|---------------------------|---------|
| `app_account_switching/accounts` | JSON, 224 Б (34.4), 354 Б (49.6 device) | `allAccounts[]` (каждый — строка JSON с экранированным JSON), `current_max_multi_account_unique_dir_id`; для каждого аккаунта `dir_id`, `lid`, `jid`, `name`, `username`, `is_external_media_location_user_scoped`; 49.6/2.27.2.2 добавляют `is_logged_out`, `logged_out_timestamp_ms`, `logout_reason` (`USER_INITIATED`, `FORCED_REGISTRATION` как строки), `paymentsOnboardedLid` (`X/18L` `AccountsRegistryFile` readJson/writeJson в 2.27.2.2) | `found` |
| `app_account_switching/active_account` | 0 Б в 34.4 и 49.6 | активный dir id согласно [WA_LOCAL_STORAGE.md §9.3](WA_LOCAL_STORAGE.md) | `found` |
| `modules/usage_log` | одна ASCII-строка типа CSV на модуль | `<module>,last_fg_ver:<v>,first_entry_time:<unix-ms>,last_fg_result:<result>` (`X/0sK` `LoggingMetadataStore`, литерал `usage_log`) | `found` |
| `modules/i18n_<lang>_<64-hex>/lib-compressed` | сжатый модуль ресурсов локали | `i18n_de` в 34.4; `i18n_de` и `i18n_en` на 49.6 device | `found` (имена) |
| `lib-assets/dso_deps` | 220 Б, смесь двоичного/текста | путь установки `base.apk` под `/data/app/~~<random>/...`, относительно которого вычислялось разрешение DSO | `found` |
| `lib-assets/dso_lock` | 0-байтовый маркер блокировки | н/д | `found` |
| `lib-assets/dso_state` | 1 байт (`0x01` на 49.6 device) | флаг состояния | `found` |
| `app_light_prefs/com.whatsapp/AppModules::Uninstall` | 5 Б двоичный | файл-флаг; ключи `AppModules::*` и `last_fg_ver`, `first_request_ver`, `first_entry_time`, `last_fg_result` в `X/0sM` | `found` (имена); раскладка `inferred` как сырой битсет/булево |

Имена DSO (`dso_state`, `dso_lock`, `dso_deps`) — литералы в `X/OeX`, `X/OET`, `X/MUK` (2.27.2.2). Это служебные данные динамической загрузки нативных библиотек модульной системы, а не пользовательские данные.

### 8.2 Артефакты, не являющиеся штатными

| Артефакт | Почему исключён | Уровень |
|----------|-----------------|---------|
| `devtrace_logs/r<N>.jsonl` (`eventType":"hook_config_loaded"`, `payload:{hookCount, packageName}`), `wae_stanzas.txt`, `MessageHistory.db.lck` | диагностика Xposed-модуля WAEnhancer, замеченная в выгрузке 34.4; ни одна из строк не встречается в smali или assets 2.27.2.2. Только свидетельство отсутствия: «нет в штатном APK», не доказательство о моде. См. [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md) | `found` (отсутствие) |

Ничего из этого нет в корне данных 49.6 device, и файлов модов там не наблюдалось (`found`).

---

## 9. Буферы crash, ANR и логов

Файлы логов и буфер минидампов перечислены в [WA_LOCAL_STORAGE.md §10.1](WA_LOCAL_STORAGE.md) (`files/Logs/whatsapp.log` с ротацией в датированные `.gz`, `app_minidumps/`, `crash_upload/`, `anr_report_<n>.dmp`). Дополнения из этого обзора:

| Пункт | Наблюдение | Уровень |
|-------|------------|---------|
| `cache/Crash Reports/ANR Variations/<hash>` | небольшой текстовый файл: 5 токенов `<hex>-<hex>` через запятую (34.4); 92-байтовый файл по-прежнему присутствует на 49.6 device; без текста стека и символов; трактовка как ключа группировки (дедупликация похожих ANR перед выгрузкой) `inferred` | `found` (раскладка); назначение `inferred` |
| Происхождение `ANR Variations` | строки нет в smali 2.27.2.2; вероятно фреймворк или нативный код, не утверждается | `unknown` |
| `cache/crash_upload`, `cache/minidumps`, `cache/account_report` | пусты в 34.4; назначение буфера по именам | `found` (имена) |
| WebView `last-exit-info` | запись чистого завершения на уровне WebView (7.2) | `found` |
| Трассы QPL | маркеры времени, данных о сбоях нет (§3.1) | `found` |

Несут ли файлы crash/ANR JID или содержимое сообщений, не исследовалось (`unknown`). Выгрузка логов устройства по WAM (строковый AB prop 31314, `code:N;code:M`) описана в [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md).

---

## 10. Falco: `files/falco/`

Falco — общий для продуктов Meta клиентский субстрат логирования событий, встроенный в APK WhatsApp в `libffsingletonmerged.so` (2 419 144 Б в 2.27.2.2; 2 379 240 Б в 49.6; владеет строками `FFLogger.sql`, `/fflogger_health_counters.bin`, `hc_v2`, `PRAGMA user_version`; `found`). Java-сторона лишь создаёт каталог.

### 10.1 Связь с WAM (`found` / `inferred`)

События WAM зеркалируются в Falco как события `wam_<name>_shadow` / `_shadow_sampled`; Java-логгер `X/1fv` добавляет `_shadow` или `_shadow_sampled` к имени и логирует `event.logged` (`found`, 2.27.2.2). Называть Falco «транспортом/хранилищем Android, через которое WAM пишет shadow-копии» — архитектурный `inferred` по именованию и совместной встречаемости; сквозной путь кода не прослеживался. Falco также хранит события не из WAM, так что он не специфичен для WhatsApp (`found`: `account_linking_*`, `age_verification_client_events`, `avatars_core_*`, `assistant_latency_federated` среди настроенных имён). Связано ли соглашение `_shadow` на Android в коде с полем `falcoName` классов событий WAM, `unknown` (см. [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md)).

### 10.2 Схема `FFLogger.sql`

Живая база SQLite, несмотря на расширение `.sql`. 34.4: писатель SQLite 3.53.2, версия схемы 4, 11 МБ с WAL. 49.6 device: SQLite 3.54.1, `user_version` 18, 643 КБ + 4,4 МБ WAL. В 2.27.2.2 набор строк `CREATE`/`ALTER` нативной библиотеки идентичен 49.6 (`found`).

| Таблица | Столбцы (DDL 34.4) | Роль | Строк 34.4 | Строк 49.6 device |
|---------|--------------------|------|------------|-------------------|
| `batch` | `id`, `identities_hash` (UNIQUE), `timestamp`, `device_id`, `family_device_id`, `os_build_number`, `app_id`, `app_version`, `build_num`, `bundle_id`, `session_id`, `sequence_id`, `consent_state`, `user_identity_type`, `claims`, `account_id`, `actor_id`, `uid`, `identifier`, `proxy_app_id`, `proxy_app_version`, `mode_state`, `lane` | одна строка на контекст логирующей идентичности/сессии; несёт все идентификаторы устройства/сессии/аккаунта, которым приписываются события | 357 | 6 |
| `event` | `id`, `identities_hash`, `name`, `time_in_ms`, `tags`, `sample_rate`, `requested_latency`, `extra`, `extra_binary`, `compression_method`, `trace_id`, `debug_token`, `lane` | залогированные события; полезная нагрузка в `extra`/`extra_binary` (не исследовалась) | 95 | 3 |
| `buffer_event` | как `event` без `debug_token`, `lane` | буфер перед сбросом | 0 | `unknown` |
| `claim` | `id`, `principal_subject_hash`, `claim`, `expires_at` | кэш claim согласия/авторизации с TTL | 2 | 1 |
| `upload` | `id`, `request_data`, `num_events`, `is_compressed`, `compression_method`, `event_names`, `event_timestamps`, `lane` | подготовленный/отправленный пакет выгрузки (`request_data` = сериализованная нагрузка, `inferred`) | 0 | `unknown` |
| `collection_constraint` | `id`, `identities_hash`, `node_type`, `value`, `expression_op`, `expression_refs`, `mode_bit` | ограничения сбора/сэмплирования на основе выражений | 0 | `unknown` |
| `event_config` | `id`, `event_config_hash` (UNIQUE), `identities_hash`, `event_name`, `sampling_rate`, `collection_constraint_ref`, `is_deidentified` | каталог конфигурации по событиям | 2 616 | 3 479 |
| `checksum` | `id`, `checksum_hash` (UNIQUE), `identities_hash`, `type`, `checksum`, `timestamp` | кэш контрольных сумм целостности | 1 | 2 |

Индексы: `event_0` на `event(requested_latency)`, `collection_constraint_0` на `collection_constraint(identities_hash)` (34.4); 49.6 device добавляет `event_1` и `event_2`.

Изменения на 49.6 device (`found`): `event` и `buffer_event` получают `device_timezone`, `device_utc_offset_sec`, `clock_offset_ms`, `clock_offset_error_ms`, `clock_offset_source`; `buffer_event.lane` объявлен как `DEFAULT 0`; миграции основаны на `ALTER`. `amendment_outbox` — **не** таблица `FFLogger.sql`: это набор строк отдельного хранилища outbox потока запросов bladerunner в той же нативной библиотеке (`xplat/bladerunner/requeststream/outbox/SqliteAmendmentOutboxStore.cpp`, `rs_amendment_outbox`, `DELETE FROM amendment_outbox`), отсутствующего в БД 49.6 device; сохраняется ли оно в файл, `unknown`. Новые строки 2.27.2.2 рядом с ним: "database path already open in this process", `setReduceSQLCacheSize`, `PRAGMA cache_size = -80;` (`found`; смысл не прослеживался).

Рост `batch` быстрее `event` (357 против 95 в 34.4) согласуется с одной строкой `batch` на контекст сессии/входа даже при малом числе событий (`inferred`; путь кода не прослеживался). `batch` хранит идентификаторы устройства, family-device, сессии, аккаунта и актора: атрибуция идентичности локальной телеметрии живёт здесь, значения не читались.

### 10.3 Имена событий в таблице `event`

| Выгрузка | Различные значения `event.name` | Уровень |
|----------|---------------------------------|---------|
| 34.4 (11 значений) | `canonical_ent_recovery_primary`, `wa_android_storage_monitoring`, `wam_e2e_message_recv_shadow`, `wam_iq_send_shadow`, `wam_login_shadow`, `wam_login_shadow_sampled`, `wam_logout_shadow`, `wam_logout_shadow_sampled`, `wam_message_receive_shadow`, `wam_mex_event_v2_shadow`, `wam_notification_delivery_shadow` | `found` |
| 49.6 device (2 значения, 3 строки) | `wa_pathfinder_android`, `wam_ts_navigation_shadow` | `found` |

Все 11 имён 34.4 — литералы в таблице shadow-имён 2.27.2.2 (`X/0uR`); `canonical_ent_recovery_primary` также в `X/FRP`, `X/Fir`; `wa_android_storage_monitoring` в `X/RHz`; `wam_ts_navigation_shadow` в `X/0uR`, `X/Fic`; `wa_pathfinder_android` в `X/1gO` (`found`, 2.27.2.2). Какие имена хранит устройство с 2.27.2.2, `unknown`.

### 10.4 Каталог `event_config`

| Показатель | 34.4 | 49.6 device | Уровень |
|------------|------|-------------|---------|
| Различных `event_name` | 2 616 | 3 479 (все 2 616 сохранены, 863 новых) | `found` |
| Содержащих `wam_` | 2 353 (90%) | 2 842 (82%) | `found` |
| Без `wam_` | 263 (10%) | 637 | `found` |
| С префиксом `_test$` | 659 | 659 (без изменений) | `found` |

Каталог — это настроенное знание клиента о событиях, которые можно логировать, а не то, что было залогировано. `_test$` — литерал в smali (`X/1fv`, `X/1P6`, `X/0yj` в 2.27.2.2; в `X/1fv` приклеивается к имени события; в классе 49.6 `X/0oq` — один элемент двухэлементного списка `{"", "_test$"}`): вариант префикса имени события (`inferred`); его семантика (QA, когорта, пространство имён) `unknown`.

### 10.5 `fflogger_health_counters.bin` и `hc_v2/`

| Свойство | Значение | Уровень |
|----------|----------|---------|
| Размер | ровно 2 097 152 Б (2 МиБ), `file(1)` = `data`, без магии | `found` (обе выгрузки) |
| Заполненность | 7 514 ненулевых байт (0,36%) в 34.4; 3 515 (0,17%) на 49.6 device | `found` |
| Запись | `<uint16 LE length N><N bytes ASCII key><8 bytes, int64 LE counter inferred>` | `found` (раскладка); ширина счётчика `inferred` |
| Форма ключа | `<event_or_component>$#<stage>` (разделитель `$#`), у некоторых ключей без суффикса | `found` |
| Наблюдаемые стадии | `event.logged`, `event.persisted`, `event.captured` (новая на 49.6), `wa:wa_analytics_captured`, `sys_sql_persistence_store_db_dbop_called`, `sys_sql_persistence_store_db_dbop_succeeded` | `found` |
| Значения | малые целые (1 до 8 в выборке) | `found` (34.4) |
| `hc_v2/` | новый каталог на 49.6 device с одним 56-байтовым файлом, названным hex-представлением id пакета | `found`; формат `unknown` |

Читается как подсчёт Falco стадий собственного конвейера (`inferred`): `event.logged` / `event.persisted` / `event.captured` есть в нативной библиотеке; `wa:wa_analytics_captured` — литерал в `X/1fv` и `WAFalcoLoggerImpl`, не в нативной; `$#` — литерал в `X/0qC` (2.27.2.2). Около 100 ключей последовательно разбираются в файле 49.6. Фиксированный буфер 2 МиБ с заполненностью менее 1% согласуется с заранее выделенной таблицей (`inferred`).

### 10.6 Prefs рядом с Falco (только имена, 49.6 device)

| Файл | Ключи |
|------|-------|
| `shared_prefs/wafalco.xml` | `no_init` |
| `shared_prefs/wam_prefs.xml` | `wam_migrated_version` |
| `shared_prefs/lacrima.xml` | `last_boot_completed_s`, `waxl_user_id` |
| `shared_prefs/mc_fetch_tracker.xml` | для каждого аккаунта `last_known_ep_version`, `last_full_fetch_ms` |

### 10.7 Метки синхронизации часов в библиотеке Falco (2.27.2.2 против 49.6, `found` по diff `strings`)

| 49.6 | 2.27.2.2 |
|------|----------|
| `clocksync.stamp.v2.boot`, `clocksync.stamp.v2.tag`, `stamp_hash_failed`, `javax/crypto/Mac`, `SecretKeySpec` | все отсутствуют |
| н/д | `meta.bootidentity.v1.{boot_id,boot_start,process_id,tag}`, `stamp_boot_identity_mismatch`, `stamp_boot_start_outside_tolerance`, `stamp_taken_near_boot`, `clocksync.net.refused_background`, `setClockSyncInBackground` |
| `edge_transport_failure`, `edge_transport_not_set` | добавляет `_cancelled`, `_network_changed`, `_not_ready`, `_request_refused`, `_retry_refused`, `_timed_out` |

То, что метки перешли от тега в стиле HMAC к полям идентичности загрузки, — `inferred` по отсутствию/присутствию строк; остаётся ли тег с ключом, `unknown`; код не дизассемблировался.

---

## 11. Кэш экспериментов Lacrima (`files/lacrima/`)

Байтовая раскладка, трейлер CRC и исправленное чтение big-endian — в [WA_LOCAL_STORAGE.md §10.2a](WA_LOCAL_STORAGE.md). Сводка и дополнения:

| Пункт | Значение | Уровень |
|-------|----------|---------|
| `experiments.bin` | 59 Б (34.4 и 49.6 device, оба аккаунта); `experiments.bin.lock` 0 Б | `found` |
| Формат (читатель 2.27.2.2 `X/07J`) | магия `LEXP` (`0x4c455850`), 1-байтовая версия = 1, u16 BE число записей, для каждой записи u16 BE длина имени + имя + типизированное значение (byte/short/int/long), трейлер CRC32; "CRC mismatch, deleting experiments file" | `found` |
| Присутствующие флаги | `wa_lacrima_enabled`, `wa_lacrima_keep_legacy`, значения ноль | `found` (34.4 / 49.6) |
| Побочные файлы | `lacrima_poison_flag`, `lacrima_boot_count`, `lacrima_divergence_count` (+ варианты `.tmp`); запись через `experiments.bin.tmp`, "Atomic rename failed, falling back to direct write" | `found` (литералы smali) |
| `libmlock.so` (новая в 2.27.2.2, 42 048 Б) | `MLockedFile.mlockBuffer/munlockBuffer`; запасной вариант логирует "Failed to initialize mlocked file, using fallback", затем "Failed to initialize mapped file" (`X/WaT`, `X/WaS`) | `found`; «закрепляет буфер в RAM» `inferred` |
| `liblacrimajni.so` | 191 КБ (34.4), 163 144 Б (2.27.2.2) | `found` |
| Связь с AB props | схожее назначение (клиентский кэш экспериментов), но двухзаписьный двоичный блоб против тысяч числовых props; общего именования или формата передачи нет | `found` (отсутствие) / связь `unknown` |

---

## 12. `files/app_state/<slot>`: надгробие навигации UI

| Свойство | Значение | Уровень |
|----------|----------|---------|
| Размер | ровно 2 048 Б, текст с null-заполнением, без магии | `found` (34.4, 49.6 device) |
| Имя слота | `0` в 34.4, `1` на 49.6 device; вывод не прослежен для 2.27.2.2 | `unknown` |
| Содержимое | первая строка числовая (читатель её отбрасывает), далее токены стадий через перевод строки | `found` |
| Токены (34.4) | `AppInit Resume`, `AppInit End` | `found` |
| Токены (49.6 device) | `AppInit Resume`, `Main Create`, `Main Start`, `Main Resume`, `Main>HomeActivity`, `Main Pause`, `HomeActiv...` (далее ещё) | `found` |
| Токены (код 2.27.2.2, `X/0Bw`) | `AppInit`, `AppInit End`, `Calling End`, `Calling Resume`, ` Resume`, ` backgrounded`, ` visible` | `found` |
| Читатель | `UiNavigationPersistenceManager` (лог: `uitombstone not initialized`), `BufferedReader`, первый `readLine()` отбрасывается, заполнение `\u0000` обрабатывается (в 49.6 был `X/0Bq`) | `found` |
| Смысл строки 1 (PID, счётчик загрузок, иное) | читателем не разбирается; исключена как фиксированная константа | `unknown` |

Читается как навигационная «хлебная крошка» фиксированного размера для сбоя/перезапуска (`inferred`).

---

## 13. `files/e2e/`

Обзор 34.4: каталог существовал, 0 файлов. 49.6 device: **не существует** ни в одном аккаунте. Ни один smali не создаёт каталог с именем `e2e` (единственные литералы `e2e` — теги типов заданий вроде `SendE2eStatusJob`, `found`, 49.6). Состояние Signal живёт в `databases/axolotl.db` (WAL присутствует на 49.6 device; [WA_LOCAL_STORAGE.md §5](WA_LOCAL_STORAGE.md)). Создаёт ли какой-либо путь 2.27.2.2 `files/e2e/`, повторно не проверялось (`unknown`).

---

## 14. Что телеметрия и кэши хранят локально

| Хранилище | Классы хранимых данных | Хранимые идентификаторы | Уровень |
|-----------|------------------------|-------------------------|---------|
| Трассы QPL | время запросов, ключи AB, `doc_id`, имя операции, флаги формата нагрузки | id аккаунтов в наборе ключей не наблюдались (`found`); строки ключей AB раскрывают участие в экспериментах | `found` |
| Конфиг сэмплирования QPL | правила сэмплирования, словарь AR-эффектов, сериализованный контекст аутентификации | строки в форме токенов и числовой id устройства/сессии (34.4) | `found` (34.4) |
| `cache/voip` | битрейты, RTT, потери пакетов, длительность звонка, причины завершения, число участников | хешированные собственные/пиринговые IP, id группы участников на звонок | `found` (34.4) |
| Falco `batch` | контекст идентичности/сессии | id устройства, id family device, id сессии, id аккаунта, id актора, uid (имена столбцов; значения не читались) | `found` (схема) |
| Falco `event` | shadow-логируемые события WAM + собственные события Falco | `trace_id`, `debug_token`, сессия через `identities_hash` | `found` (схема) |
| Falco `claim` | claim согласия/авторизации | хешированный принципал | `found` (схема) |
| Счётчики здоровья | счётчики стадий по событиям | нет | `found` |
| Lacrima | флаги экспериментов | ключ `waxl_user_id` в `lacrima.xml` (только имя pref) | `found` (имена) |
| `app_state` | «хлебные крошки» стадий UI | числовая первая строка (смысл `unknown`) | `found` |
| Сетевые кэши | записи DNS, тикеты TLS/QUIC и секреты PSK, нагрузки компонентов | имена хостов CDN WhatsApp; секреты тикетов/PSK | `found` / `inferred` для содержимого тикетов |
| `app_account_switching/accounts` | реестр аккаунтов | JID, LID, отображаемое имя, имя пользователя для каждого аккаунта | `found` (имена ключей) |

Хранение (что фактически ограничивает код или формат):

| Хранилище | Ограничение | Уровень |
|-----------|-------------|---------|
| `thumb_decoded_cache` | LRU 50 МиБ | `found` |
| `FLOWS_ENTRYPOINT_METADATA_CACHE` | лимит 1 МиБ | `found` (2.27.2.2) |
| Falco `claim` | TTL `expires_at` | `found` (столбец) |
| Счётчики здоровья | фиксированный буфер 2 МиБ | `found` |
| `app_state` | фиксированные 2 048 Б | `found` |
| `experiments.bin` | удаляется при несовпадении CRC | `found` |
| TLS PSK / тикеты | `ticketLifetime` на тикет (поле RFC 8446) | `found` (имя поля) |
| Любая запись `cache/` | вытеснение ОС | `found` (семантика фреймворка) |
| Файлы QPL, `cache/voip`, ротация и очистка после выгрузки Falco `event` / `batch` / `upload` | не определено | `unknown` |

---

## 15. Сводка дельты версий

| Пункт | 34.4 capture | 49.6 device / код 49.6 | 2.27.2.2 |
|-------|--------------|------------------------|----------|
| `cache/` | 5,2 МБ, ~35 подкаталогов | 14,9 МБ, 43 подкаталога | `unknown` |
| Класс PSK watls | `WatCache$WsPsk` | `WtCachedPsk`, добавлен `certs[]` | `WtCachedPsk` подтверждён |
| Bloks `DiskCacheMetadata` | 2 поля | + `responseWallClockTimestampMs` | подтверждено |
| Конфиги `app_qpl` | 4 файла | 5 файлов; версия int + директива Falco | `qpl_sampling_config_v2.%s` + литерал варианта `_%s` |
| `cache/voip` | 6 файлов | 3 файла | строки подтверждены в `libwhatsapp.so` |
| `tigon_cache/` | отсутствует | присутствует (`dns`, `secure_tcp_resumption`) | `TeeTigonHttpClient` строит его |
| FFLogger | 8 таблиц, схема v4 | + столбцы часов, `user_version` 18 | строки таблиц/столбцов идентичны 49.6 |
| Синхронизация часов Falco | н/д | строки меток в стиле HMAC | поля идентичности загрузки |
| Формат Lacrima | читалось как u16 LE | CRC32 проверяется, BE | подтверждено; + `libmlock.so` |
| JSON `accounts` | 6 ключей | + поля logout, `paymentsOnboardedLid` | подтверждено |
| `files/e2e/` | пустой каталог | отсутствует | `unknown` |
| Артефакты WAEnhancer | присутствуют | отсутствуют | нет в штатном smali |

---

## 16. Ключевые различия

| Не путать | Различие |
|-----------|----------|
| Falco и WAM | WAM определяет события и формат передачи TLV; Falco — общий для Meta логгер/хранилище, через которое на Android проходят shadow-копии (`inferred`). Falco также логирует события не из WAM |
| QPL и WAM | QPL = трассы маркеров с замерами времени + собственный конфиг сэмплирования; независимые системы |
| Lacrima и AB props | оба — клиентские кэши экспериментов; различаются формат, масштаб и происхождение платформы |
| `watls-sessions` и `tigon_http_client/*_resumption_fizz` | два независимых хранилища возобновления TLS: специфичный для WhatsApp путь медиа-CDN против общего стека Meta Tigon/Fizz |
| `app_webview/` и `cache/WebView` | приватный для приложения профиль Chromium против HTTP-кэша системного WebView |
| `no_backup/` и `cache/` | оба исключены из бэкапа; `no_backup/` не вытесняется, `cache/` вытесняется |
| `amendment_outbox` и таблицы FFLogger | outbox — отдельное хранилище bladerunner, не в `FFLogger.sql` |
| Выгрузки устройств и 2.27.2.2 | размеры и содержимое взяты из более старых сборок; свидетельства 2.27.2.2 — только код/строки библиотек |

---

## 17. Примечания / ограничения

Только статический анализ; ничего здесь не выполнялось в рантайме, трафик не перехватывался. Все утверждения о данных устройства происходят из обзоров раскладки файлов других сборок (тестовая установка 2.26.34.x, устройство 2.26.49.6); читались только имена, размеры, имена ключей и столбцов, никогда не значения. Секреты, присутствующие в обследованных данных (токены внутри QPL, байты TLS PSK, блобы возобновления Tigon, идентификаторы Falco, значения реестра аккаунтов), описаны только по расположению и имени поля и не воспроизводятся. Обфусцированные id классов (`X/0nU`, `X/XeS`, `X/0C7`, `X/18L`, `X/07J`, `X/0Bw`, `X/1fv`, `X/EK6` и другие) — локаторы 2.27.2.2, меняющиеся в каждой сборке, а не стабильные имена.

Перепроверено через `rg` по дереву apktool 2.27.2.2 для этого отчёта: наличие `qpl_sampling_config_v2`, `watls-sessions`, `FLOWS_ENTRYPOINT_METADATA_CACHE`, `tigon_cache`, `thumb_decoded_cache`, `uitombstone`, `lacrima_poison_flag`, `DiskCacheMetadata`, `WtCachedPsk`. Всё остальное перенесено из перепроверки research archive от 2026-12-30, заново не читалось.

| # | Неизвестный / непроверенный пункт |
|---|-----------------------------------|
| 1 | Любая раскладка, размер, количество или содержимое файлов на устройстве для 2.27.2.2 (корня данных 2.27.2.2 не существует) |
| 2 | Имя файла на диске и содержимое `cache/watls-sessions` в 2.27.2.2 (каталог 49.6 был пуст) |
| 3 | Частоты сэмплирования по маркерам внутри `qpl_sampling_config_v2.*` (граф Java-объектов не десериализован) |
| 4 | Встраивают ли конфиги `app_qpl` 49.6/2.27.2.2 по-прежнему строки токенов |
| 5 | Новизна варианта `qpl_sampling_config_v2_%s` относительно 49.6 |
| 6 | Ротация/очистка файлов трасс QPL; пишутся ли несетевые маркеры; появляется ли `per_user` в каждой записи |
| 7 | Смысл ведущего целого в `cache/voip/*.json`; расшифровка `uaqc`; обратимость `call_participants_identifier`; питают ли записи voip событие звонка WAM |
| 8 | Границы полей `tigon_http_client/dns` и `tigon_cache/dns`; фактическое содержимое тикетов блобов Fizz/mvfst (только `inferred`) |
| 9 | Почему `__disk_metadata` Bloks уменьшился с 332 Б до 26 Б на 49.6 |
| 10 | Является ли `FLOWS_ENTRYPOINT_METADATA_CACHE` по классу `DiskLruCache` в 2.27.2.2 (по имени только `inferred`); его отсутствие на 49.6 device |
| 11 | Числовая схема имён файлов `Profile Pictures/` (вывод из JID/LID не подтверждён) |
| 12 | Происхождение `cache/Crash Reports/ANR Variations`; несут ли файлы crash/ANR JID или содержимое |
| 13 | Семантика префикса имени события `_test$` |
| 14 | Связано ли соглашение Falco `_shadow` в коде с WAM `falcoName`; сквозной путь кода Falco-WAM не прослежен |
| 15 | Устойчивое состояние `collection_constraint` / `upload` (пусты в 34.4) и строки `buffer_event` |
| 16 | Сохраняется ли `amendment_outbox` в файл; смысл новых строк outbox в 2.27.2.2 |
| 17 | Остаётся ли тег метки синхронизации часов Falco с ключом после смены строк; код не дизассемблирован |
| 18 | Формат файла `hc_v2/`; точная ширина счётчика записей счётчиков здоровья |
| 19 | Вывод имени слота `app_state` и смысл строки 1 |
| 20 | Создаёт ли что-либо `files/e2e/` в 2.27.2.2 |
| 21 | Включение в бэкап `app_qpl/`, `app_account_switching/`, `modules/`, `lib-assets/`, `files/falco/`, `files/lacrima/`, `files/app_state/` (правила манифеста для этого отчёта не перечитывались) |
| 22 | Какие каталоги кэша дублируются для каждого вторичного аккаунта в `accounts/<dir_id>/` |
| 23 | Изменения на уровне функций нативных библиотек для файлов кэша/телеметрии среди 63 изменённых библиотек (проверено только наличие строк) |
| 24 | Содержимое медиакэшей и хранилищ Chromium в `app_webview/` (содержимое не открывалось) |
| 25 | Путь выгрузки, периодичность и серверная обработка строк Falco `upload` и трасс QPL (только клиентское хранилище; сетевое поведение не документировано) |

Версия в заголовке — 2.27.2.2, потому что утверждения уровня кода (имена, списки полей, разбор форматов) проверялись по этой сборке; каждое утверждение о раскладке на устройстве сохраняет собственный тег источника.
