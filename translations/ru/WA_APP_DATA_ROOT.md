<!-- src-sha1: db1fb0d1893b968bd7bf62d925fdbce2ba888b91 -->
# WhatsApp Корневой каталог данных приложения — Full RE Report
**Версия:** 2.26.49.6 | **Дата:** 2026-12-31
**Охват:** Пофайловая карта приватного каталога данных приложения Android (`/data/data/com.whatsapp`): раскладка нескольких аккаунтов, семейства `shared_prefs/`, каждая база SQLite, `files/`, `cache/`, малые каталоги `app_*`, с назначением, писателем/читателем, жизненным циклом и классом чувствительности для каждой записи. Только структура, без значений

---

## 1. Обзор

### 1.1 Что это за отчёт

| Пункт | Деталь | Уровень |
|---|---|---|
| Источник | Структурный обзор одного потребительского корневого каталога данных 2.26.49.6 (выгрузка с рутованного устройства, 2456 файлов в 15 областях верхнего уровня, около 346 МБ), сопоставленный со smali 2.26.49.6. Сама выгрузка приватна и не хранится в этом репозитории | `found` |
| Метод | Статика: список файлов, `PRAGMA`/`sqlite_master` на приватных копиях, байты заголовков, имена ключей и чтение строк/мест вызова в smali. Строки баз данных и значения prefs не читались | `found` |
| Правило приватности | Только имена файлов, ключей, таблиц и столбцов, форматы, размеры и роли. Никаких значений, JID, номеров, токенов, ключей, текста сообщений или данных контактов. Файлы класса secret описаны по роли | n/a |
| Ничего `tested` | Ни живого запуска, ни утверждений о трафике. Утверждения о писателе/читателе — `found`, если литерал файла/ключа/таблицы есть в smali; смысл функции — `inferred`, если его поддерживают только имена | n/a |
| Область версий | Содержимое — 2.26.49.6. Перепроверка для этого отчёта: около 45 литералов имён файлов/БД (раздел 12.2) присутствуют в потребительском smali 2.27.2.2, что доказывает только непрерывность имён, а не владельцев или раскладку. Business (`com.whatsapp.w4b`) не обследовался | `found` (имена) |
| Обфусцированные id | Id вида `X/...` и `X.0le` — локаторы 49.6 и меняются в каждой сборке; каждый сопровождается стабильной строкой или поведением. Классы с пакетными именами (`com.whatsapp...`, `androidx...`, `com.facebook...`) стабильны | n/a |

### 1.2 Раскладка верхнего уровня

| Область (относительно корня данных) | Файлов | Подробности в |
|---|---:|---|
| `shared_prefs/` (верхний уровень) | 261 | раздел 3 |
| `accounts/<dir_id>/` (shared_prefs 158 файлов, плюс databases, files, cache, no_backup) | 158 prefs + деревья | разделы 2, 3.6 |
| `databases/` (19 баз + сопутствующие WAL/SHM/journal) | 19 БД | раздел 4 |
| `files/` (+ `accounts/<id>/files/`) | около 1200 | раздел 5 |
| `cache/` (+ `accounts/<id>/cache/`) | 326 | раздел 6 |
| `app_*`, `lib-assets/`, `modules/`, `no_backup/`, `code_cache/`, `app_webview/` | около 65 | раздел 7 |
| `app_account_switching/` | 2 | раздел 2.3 |

### 1.3 Связь с другими отчётами

| Отчёт | Связь |
|---|---|
| `WA_LOCAL_STORAGE.md` | Взгляд на уровне функций (ключевые таблицы и столбцы msgstore/wa/axolotl, crypt15, правила стирания, 2.26.41.6). Этот отчёт — пофайловая опись устройства для 2.26.49.6; он не повторяет детали столбцов таблиц |
| `WA_AB_PROPS.md` | Семантика хранилища `ab-props` и слой MobileConfig (`params_map_v4_u*`), см. 5.7 |
| `WA_WAM_ANALYTICS.md` | Семантика событий WAM за prefs телеметрии и `files/wam/` |
| `WA_NATIVE_LIBS.md` | 84 файла `.so` в `files/decompressed/libs.spo/` |
| `WA_CLIENT_MOD_DETECTION.md` | След модов внутри корня данных (раздел 10 здесь) |
| `WA_APPSTATE_SYNC.md`, `WA_ACCOUNT_SECURITY.md`, `WA_LINKED_DEVICE_PAIRING.md` | Семантика для `sync.db`, файлов auth-key/password, `companion_devices.db` |

### 1.4 Используемые классы чувствительности

| Класс | Значение |
|---|---|
| `secret` | Учётные данные или ключевой материал, тикеты, токены |
| `identifier` | Идентификатор установки или пользователя, содержащий JID/LID/номер |
| `content` | Текст, медиа, URL, полученные из сообщений |
| `config` | Настройки и кэши, управляемые сервером или AB |
| `telemetry` | Счётчики и метки времени для аналитики |
| `none` | Публичные ресурсы, общий учёт |

---

## 2. Раскладка нескольких аккаунтов

### 2.1 Корни

| Пункт | Находка | Уровень |
|---|---|---|
| Основной аккаунт | Использует обычные `databases/ files/ shared_prefs/ cache/ no_backup/ code_cache/` верхнего уровня. Его `dir_id` в реестре — пустая строка | `found` (реестр), `inferred` (трактовка) |
| Вторичный аккаунт | Находится в `accounts/<dir_id>/{databases,files,cache,no_backup,code_cache,shared_prefs}`. В этой выгрузке `1013` с данными; `1008` и `1009` — пустые каркасы (никогда не регистрировались, id не переиспользуются) | `found` |
| Обёртка контекста | Базовый класс приложения оборачивает базовый контекст в `ContextWrapper` с лог-тегом `FileSystemInterceptingContextWrapper` (`X/00B`); после установки флага "ultralight ready" он перенаправляет `getFilesDir`, `getCacheDir`, `getCodeCacheDir`, `getNoBackupFilesDir`, `getDir`, `getDatabasePath`, `openOrCreateDatabase` и родственные вызовы к провайдеру в области аккаунта (`X/06y`) | `found` |
| Построители путей | `X/06y` строит `<dataDir>/accounts/<dirId>/<cache\|files\|databases>`; `X/59Y` — резолвер только для чтения, используется для открытия файлов неактивного аккаунта; `X/06A` строит префикс `accounts/` и проверяет `<dir_id>` (только цифры, не более 10 байт) | `found` |
| Исключение глобальной БД | `account_switcher.db` (+ `-wal`/`-shm`) исключена из разделения по аккаунтам и остаётся на верхнем уровне; переживает стирание отдельных аккаунтов (`deleteDefaultAccountDirectories` её исключает) | `found` |
| Модель процессов | Один аккаунт на процесс; `AccountSwitchingActivity` работает в собственном процессе `:account_switching`; переключение переписывает `active_account`, затем убивает процесс | `found` |
| Чтение неактивных аккаунтов | `X/59h` (`AccountSwitchingFileManager`) открывает `msgstore.db`, `wa.db`, `chatsettings.db` другого аккаунта только для чтения ради уведомлений; `X/55R` обходит `/proc/self` в поисках удалённых файлов под `accounts/<id>/` (диагностика, роль `inferred`) | `found` / `inferred` |

### 2.2 Определение аккаунта при старте

| Шаг | Поведение | Уровень |
|---|---|---|
| 1 | Прочитать `app_account_switching/active_account` (цифры, каталог должен существовать) | `found` |
| 2 | Отсутствует или неверен: разобрать `app_account_switching/accounts`, выбрать аккаунт без logout | `found` |
| 3 | Реестр непригоден: просканировать `accounts/<digits>/` на `files/me` плюс `shared_prefs/startup_prefs.xml` (или `.bak`), у которого целое `registration_state` помечает зарегистрированный аккаунт | `found` |
| Операции переключения | Методы `AccountSwitchingContentProvider.call()`: `add_account`, `abandon_add_account`, `switch_account`, `remove_account`, `kill_process`; `accounts.bak` — временная резервная копия вокруг операции переключения; существует файл контрольной точки восстановления после сбоя (имя не определено) | `found` |

### 2.3 `app_account_switching/`

| Файл | Формат | Роль | Писатель / читатель | Класс | Уровень |
|---|---|---|---|---|---|
| `accounts` (354 Б) | JSON: `allAccounts` (массив строк в JSON), `current_max_multi_account_unique_dir_id` (int, только растёт). Ключи элементов на диске: `dir_id`, `lid`, `jid`, `name`, `username`, `is_external_media_location_user_scoped`; код также знает `is_logged_out`, `logged_out_timestamp_ms`, `logout_reason` (`USER_INITIATED`, `FORCED_REGISTRATION`), `paymentsOnboardedLid` | Реестр всех аккаунтов установки | `X/19a` (`AccountsRegistryFile/readJson/writeJson`, `AccountSwitchingDataRepo`) переписывает файл целиком при добавлении, logout, login, смене имени/username; `X/06A` обходит его при старте | `identifier` | `found`; "пустой dir_id = основной" `inferred` |
| `active_account` (здесь 0 Б) | Текст, id каталога | Какой аккаунт откроет следующий запуск процесса; пусто = основной | `X/06A` читает при старте, пишет при переключении | none | `found` (пути), `inferred` (пусто = основной) |

---

## 3. `shared_prefs/`

### 3.1 Как создаются файлы

| Пункт | Находка | Уровень |
|---|---|---|
| Фабрика | `SharedPreferencesFactory` (`X/03h`, `A05(name)`) возвращает собственный `LightSharedPreferences` WhatsApp (V1 `X/0HQ`, V2 `X/08K`, фоновый писатель, поток планировщика `light-prefs-save-scheduler`, копия `.bak`); только некоторые имена идут через Android `Context.getSharedPreferences` | `found` |
| Формат на диске | Стандартный Android XML `<map>` (string/int/long/float/boolean/set), поэтому файлы выглядят как обычные prefs. Открытый, но пустой файл — 65-байтовый `<map />` | `found` (формат), `inferred` (пусто = 65 Б) |
| Маршрутизация | Переопределение `getSharedPreferences` в приложении: изолированный процесс или "ultralight not ready" привязывает имя к системному маршруту (`shared_prefs/` верхнего уровня для каждого аккаунта); иначе фабрика, которая пишет в `shared_prefs/` активного аккаунта | `found` |
| Глобальные для устройства prefs | 9 имён привязаны к `files/shared_prefs/`; 2 есть в этой выгрузке: `account_switching_session_device_prefs.xml` (65 Б), `ml_retention_device_prefs.xml` (409 Б) | `found` (имена), `inferred` (членство) |
| Реестр имён | `X/07n` (`SharedPreferenceGuardrailConstants`) содержит шесть наборов имён, см. 3.2 | `found` |
| Счётчики доступа | `X/07w` ведёт для каждого файла `getterCounter`/`editorCounter` (инструментирование доступа к prefs, `inferred`); список исключений включает `ab-props`, `ab-props-backup`, `ab-prechatd-props`, `keystore`, `dropped_wam_events` | `found` |
| Асинхронная предзагрузка | `X/M1p` (`SharedPrefsAsyncInit`) читает по одному ключу из `tos_gating_prefs`, `username_prefs`, `status_prefs`, `stickers`, `wabai_consent_prefs` и других в фоновом потоке | `found` |
| Шаблоны имён | `com.whatsapp_preferences` — это `com.whatsapp` + `_preferences`; файлы с суффиксами `_light`, `_waffle_client_cache`, `_daily_events` следуют тому же шаблону | `found` |
| Дельта описи | 87 файлов новых по сравнению с более старым обзором из 190 файлов, 14 старых файлов исчезли (по research archive) | `found` (по research archive), не пересчитано |

### 3.2 Наборы guardrail (`X/07n`, 49.6)

| Набор | Поведение | Примеры членов, присутствующих в выгрузке | Уровень |
|---|---|---|---|
| `A02` | `allowAccessDuringAppInit` принудительно включён | `ab-props`, `ab-prechatd-props`, `startup_prefs`, `com.whatsapp_preferences` | `found` |
| `A03` | `allowAccessDuringColdStart` принудительно включён | `com.whatsapp_payment_preferences`, `critical_event_client_prefs`, `companion_mode_prefs`, `anr_shared_prefs`, `accounts_center_registration_prefs`, `scam_detection_prefs` | `found` |
| `A04` | Исключены из мягкого утверждения "Too many writes in the file" (лимит 50 отложенных изменений, `X/08K`/`X/0HQ`) | `network_resources_pref`, `usernames_prefs`, `com.whatsapp_preferences_light`, `status_engagement_daily_preferences_v1`, `com.whatsapp.psa.qp_surface` | `found` |
| `A05` | `MULTI_ACCOUNT_MANAGED_PREFS`: должны открываться через `MultiAccountSharedPreferencesFactory` (`X/3jn`); обычная фабрика выдаёт assert "Pref not allowed to instantiate using SharedPreferencesFactory" | `meta_saves_prefs`, `hatch_group_agent`, `multi_account_metadata` | `found` |
| `A00`, `A01` | Читатель вне `X/07n` не найден; назначение неизвестно | n/a | `unknown` |

### 3.3 Опись по семействам (`shared_prefs/` верхнего уровня)

Каждый файл ниже был открыт через фабрику, если не указано иное. "empty" = 65-байтовая карта на момент выгрузки (набор ключей взят из кода, роль `inferred`).

#### Удалённая конфигурация, AB props, эксперименты, модели

| Файл(ы) | Владелец (49.6) | Роль | Класс | Уровень |
|---|---|---|---|---|
| `ab-props.xml` (422 КБ, 8496 ключей) | `X/07Q`, `X/0CD`, `X/M4h` | Действующее хранилище AB props. Строки `ab_table_*` в `wa.db` `wa_props` — НЕ AB props (4.4) | `config` | `found` |
| `ab-props-backup.xml` (405 КБ, 8150 ключей) | `X/M4h`, `X/4ud`, `X/0A2` | Последний заведомо рабочий снимок AB | `config` | `found` |
| `ab-prechatd-props.xml` (empty) | `X/0CI` | AB props, получаемые до соединения чата | `config` | `found` |
| `ab-private-abprop.xml`, `odml_experiment_integrity.xml` | `PrivateABExpFetcher` (`X/0DX`), `com.whatsapp.infra.privateexp` | Приватные (анонимные) эксперименты; учёт соли/целостности для эксперимента on-device-ML по скаму | `identifier` | `found`; роль соли `inferred` |
| `groupAbProps.xml` (16 КБ, 220 ключей), `dynamicString.xml`, `default-cask-metadata.xml`, `early_access_shared_prefs.xml`, `embeds_prefs.xml`, `embeds_model_config_prefs.xml`, `extensions_prefs.xml` | разные | AB props по группам, метаданные динамических строк, метаданные реестра путей Cask, флаг раннего доступа, конфигурация моделей embed | `config` | `found` |
| `mc_fetch_tracker.xml` | `MobileConfigFetchCoordinatorImpl` | Версия и время последнего получения от эндпоинта конфигурации для каждого аккаунта (эндпоинты `erlang_ep`, `www_ep`, `igserver_ep`) | `config` | `found` |
| `network_resources_pref.xml` (3,3 КБ) | Загрузчик сетевых ресурсов | Состояние загрузки CDN-ресурсов по требованию (см. 5.2) | `config` | `found` |
| `critical_event_client_prefs.xml` | `CriticalEventConfigManager` (`X/3jy`) | Клиентская таблица сэмплирования логов критических событий; очищается при обновлении приложения (`build_version`) | `config` | `found` |
| `BaseXGBRankerModelManager.xml`, `ml_prefs.xml`, `integrity_ai_model_config.xml`, `integrity_ai_telemetry.xml` | менеджеры ML-моделей | Кэш ML-модели ранжирования Status; манифест набора моделей on-device для integrity (дайджесты, расположения в CDN) | `config` | `found` |
| `ohai_key_config.xml`, `bot_pki_crl_prefs.xml` | `WaOhaiClient`, bot PKI | Кэш конфигурации ключей OHTTP HPKE; кэш списка отзыва сертификатов bot/AI (публичные данные) | `config` | `found` |
| `bloks.xml`, `bloks_device_gpu_memory.xml` | Meta Bloks | Индекс дискового кэша server-driven UI, оценка памяти GPU | `config` | `found` |

#### Идентичность, регистрация, аутентификация, привязка

| Файл(ы) | Владелец (49.6) | Роль | Класс | Уровень |
|---|---|---|---|---|
| `startup_prefs.xml` (3,5 КБ, 56 ключей) | `WaStartupSharedPreferences` (`X/08J`), ключ схемы `startup_migrated_version` (начальная версия 21) | Состояние ранней инициализации: версия последнего запуска приложения, флаги обновления/принудительной проверки (`force_db_check`, `force_backup_check`), `registration_state`; также разбирается вручную для других аккаунтов (`X/X4V`) | смешанный | `found` |
| `reg_prefs.xml` (25 ключей), `register_phone_prefs.xml`, `registration.verifyphone.VerifyPhoneNumber.xml`, `registration.app.*` (2, empty) | `RegistrationSharedPreferences` (`X.0DA`), ключ схемы `reg_migrated_version` | Состояние процесса регистрации по номеру телефона (запрос кода, OTP, предложение passkey, токен) | `identifier` | `found` |
| `keystore.xml` (2 КБ) | `AuthKeyStore`/`ServerStaticKeyStore` (`X.17A`), ротация `X.M4u` | Статическая пара ключей клиента Noise в двух зашифрованных копиях (алиас AES в Android Keystore и производная от пароля), закреплённые статические ключи сервера (классические и PQ), состояние ротации | `secret` | `found` |
| `wacrypto.xml` | `X/4nm` | Флаг `signed_prekey_id_seed_migration_completed` (id signed prekey на основе seed) | `config` | `found` |
| `consent.xml`, `age_experience_prefs.xml`, `tos_gating_prefs.xml`, `security_prefs.xml` | `WaConsentStore`, цель миграции `X/08J` | Согласие по возрасту/дате рождения, флаги age-experience, ToS gating, переключатели приватности (defense mode, eavesdrop detection) | `identifier`/`config` | `found` |
| `username_prefs.xml`, `usernames_prefs.xml`, `push_name_banner.xml`, `contacts.xml` | функции username | Состояние username, баннер push-name, кэш собственного имени | `identifier` | `found` |
| `companion_mode_prefs.xml`, `mft_trusted_device_prefs.xml`, `wa_tethered_epoch1.xml`, `wa_tethered_shortcake_recovery.xml` (empty) | `WhatsappTrustedDeviceRegistrar`, код tethered-companion | Состояние режима companion, кэш регистрации доверенных устройств, tethered epoch / восстановление Shortcake | `config` | `found` |
| `multi_account_metadata.xml` | `MultiAccountSharedPreferences` (`X/58J`, `X/44X`) | `badge_count`, `last_active_timestamp_ms`, `unread_messages_count`, `last_buzzed_timestamp_ms`; читается между аккаунтами для списка переключателя | `identifier` | `found` |
| `canonical_ent_credentials.xml`, `canonical_ent_auth_v2_*` (2), `fb_credentials_prefs.xml` (27 КБ), `foanative_sharedprefs.xml`, `account_linking_prefs.xml`, `accounts_center_registration_prefs.xml` | `X/17L`, `X/17I` (`FBCredentialsStore`), `X/Lis` | Кэши привязки аккаунтов Meta/Facebook и учётных данных canonical-entity; состояние связи Accounts Center; схема шифрования `inferred` по строкам логов | `secret`/`config` | владелец `found` |
| `acs_ohai_single_use_token_pool.xml`, `acs_token_WA_<Name>.xml` (14 файлов, по одному на сценарий) | `AcsTokenRepository` (`X/X37`, `X/XST`) | Одноразовые и по-сценарные токены ACS для запросов OHAI/private-processing | `secret` | `found` |
| `com.google.android.gms.appid.xml`, `com.google.firebase.messaging.xml`, `FirebaseHeartBeat<b64>+<b64>.xml` | SDK Firebase/GMS | Хранилище instance-id/токена FCM, флаг инициализации messaging, heartbeat SDK | `secret` (appid), `telemetry` | `found` |
| `tee_prefs.xml`, `hatch_*` (см. семейство AI) | клиент TEE | Состояние клиента OHTTP/TEE | `config` | `found` |

#### Основное состояние приложения, резервное копирование, миграция

| Файл(ы) | Владелец (49.6) | Роль | Класс | Уровень |
|---|---|---|---|---|
| `com.whatsapp_preferences_light.xml` (38,7 КБ, 276 ключей) | `WaSharedPreferences` | Основное хранилище состояния приложения; также содержит хэши манифеста `downloadable_*` и другие секреты по роли | смешанный, содержит `secret` | `found` |
| `com.whatsapp_preferences.xml` (14 ключей) | системная реализация default prefs | Настройки приложения по умолчанию | смешанный | `found` |
| `backup_prefs.xml` (3,1 КБ), `backup_ui_prefs.xml` (empty), `vault_backups.xml` | `X/1Se`, `X/Ljb`, `X/M3P` | Состояние резервных копий в Google Drive и локальных, флаги UI, состояние vault (выгрузка медиа) | `config` | `found` |
| `chat_transfer_prefs.xml`, `migration_export.xml`, `nc_prefs.xml`, `nc_cannot_restore_prefs.xml` (empty), `contacts_restore_state.xml`, `contact_sync_prefs.xml` | код передачи/экспорта/резервного копирования контактов | Состояние передачи между устройствами; кэш параметров ключей кроссплатформенного экспорта; состояние резервного копирования/восстановления нативных контактов; таймеры синхронизации контактов | `config` | `found` |
| `route_selector_prefs.xml` (1,2 КБ) | `RouteSelector` (`X.0cZ`) | Кэшированный результат `media_conn` для выбора медиа-хоста | `config` | `found` |

#### Сообщения, группы, статус, стикеры, UI

| Файл(ы) | Роль | Класс | Уровень |
|---|---|---|---|
| `block_reasons_prefs`, `report_reasons_prefs`, `broadcast_capping_pref_file`, `disappearing_mode_prefs`, `scheduled_message`, `events_prefs`, `events_unread_prefs`, `group_bulk_add`, `group_preferences`, `group_status_end_card_prefs`, `group_member_tag_companion_device_capabilities`, `regregistration_recovery` | Кэши и счётчики по функциям (список причин блокировки, причины жалоб, PSA ограничения рассылки, режим исчезающих сообщений, запланированные сообщения, Events, массовое добавление в группу, end card группового статуса, восстановление тегов участников группы после перерегистрации) | `config`/`identifier` | `found` |
| `status_prefs` (17 ключей), `status_ranking_prefs` (9 ключей), `status_client_prefs`, `status_logged_qp_events`, `updates_tab_prefs`, `chat_theme_save_audience` (empty) | Состояние Status и вкладки Updates, статистика модели ранжирования и метки времени запусков, дедупликация событий QP | `config`/`telemetry` | `found` |
| `stickers.xml` (16 ключей), `pref_sticker_shared_file`, `music_prefs`, `newsletter_prefs`, `imagine_session`, `ptt_prefs` (empty), `preloads_prefs` (empty) | Счётчики и флаги миграции выбора стикеров, музыка, канал, состояние сессии imagine | `telemetry`/`config` | `found` |
| `settings_preference`, `interop_ui`, `interop_badge_prefs`, `badging_pref_file`, `pixel_besties`, `bug_reporting_pref_file`, `conversation_feature_usage_prefs`, `nudge_impressions`, `p2p_pills_thread_entry_point`, `unseen_marketing_message_count`, `not_interacted_marketing_message_count`, `marketing_opt_out` | Состояние UI: настройки, кэш UI и бейдж EU interop, бейдж лаунчера, интеграционная поверхность только для Pixel, подсказки, nudges, маркетинговые счётчики | `none`/`config` | `found` |
| `user_notice_prefs`, `user_notice_cms_prefs` (empty), `privacy_disclosure_store.xml` (354 КБ, 143 ключа), `privacy_disclosure_icon_attempts` (empty), `privacy_highlight` (empty) | Состояние user-notice / privacy-disclosure; хранилище содержит записи по каждому disclosure и счётчики `repeat_last_index_<id>` / `repeat_last_ts_<id>` (файлы в 5.2) | `config` | `found` |

#### Звонки, медиа, сеть

| Файл(ы) | Роль | Класс | Уровень |
|---|---|---|---|
| `voip_prefs.xml` (4,5 КБ, 35 ключей), `ongoing_call_prefs`, `voip_time_series_pref` (empty), `unacked_call_stanzas` (empty), `voicemail_pref` (empty), `outgoing_offer_tracker` (empty) | Кэш возможностей камеры/аудио/кодеков (`voip_camera_info_<id>_api_2`, флаги кодеков), учёт предыдущего звонка, подсказки call-screening, оценка звонка | `config`/`telemetry` | `found` |
| `media_bandwidth_shared_preferences_new` / `_v2` / `_v4` (9,7 КБ), `media_daily_usage_preferences_v1` (4,8 КБ), `media_experience_id_daily_event_preferences`, `media_engagement_daily_preferences_v1` (empty), `media_user_engagement_daily_preferences` (empty), `offline_resume_metrics` (empty), `delay_handler_shared_preferences_v1` (empty) | Состояние оценщика пропускной способности (`BandwidthManagerV4`, `X.1II`, хранилище `X.1LN`; три поколения сосуществуют), суточные аккумуляторы использования медиа, состояние обработчика отложенных загрузок | `telemetry`/`config` | `found` |
| `ntp-scheduler.xml` | Состояние задачи синхронизации часов NTP | `config` | `found` |

#### Business, коммерция, платежи, реклама

| Файл(ы) | Роль | Класс | Уровень |
|---|---|---|---|
| `biz_opt_out`, `biz_integrity_logger`, `biz_integrity_logger_settings`, `biz_integrity_signals_rate_limit_store`, `bizIntegrityTelemetry` (секрет thread-id), `com.whatsapp.biz.analytics_biz_intent_store`, `com.whatsapp_business_directory`, `pref_business_mm_disclosure` | Счётчики взаимодействия с Business, лимит частоты получения integrity-сигналов, состояние поиска по каталогу (текст местоположения, `PII`), время синхронизации opt-out | `telemetry`/`secret` (один) | `found` |
| `WAMO_PREFERENCES.xml` (9 ключей), `wamo_afs_pref`, `wamo_media_expiration_preferences`, `wabai_consent_prefs` (все три empty) | Prefs рекламы/монетизации Wamo (`X/J2d`) | `config` | `found` |
| `ctwa_deeplink_rendering_content`, `ctwa_user_journey_metadata`, `entry_point_conversions_for_sending` (все empty) | Хранилища Click-to-WhatsApp с ключом по JID бизнеса (база `X/5qg`, `JidKeyedDoubleWriteSharedPreferencesStore`; значение = JSON конвертера) | `identifier` | `found` |
| `com.whatsapp_payment_preferences`, `payment_daily_usage_preferences`, `payment_handle_prefs`, `vpa_daily_prefs`, `vpa_payment_handle_prefs`, `vpa_txn_prefs`, `hybrid_payment_methods_used`, `qr_code_daily_prefs`, `qr_code_txn_prefs` | Prefs, связанные с платежами (все empty: платежи на устройстве не активны) | `config` | `found` |
| `com.whatsapp.psa.qp_surface.xml` (19 ключей) | Состояние показов поверхности Quick Promotions (полезная нагрузка в `qp_payload.db`) | `telemetry` | `found` |

#### Meta AI, Hatch, Muse, private processing

| Файл(ы) | Роль | Класс | Уровень |
|---|---|---|---|
| `bonsai_prefs`, `meta_ai_prefs`, `meta_ai_read_only_decision`, `private_ai_prefs`, `ai_subscription_prefs` (`AiSubscriptionUsageRepository`), `nova_promo_eligibility`, `subscription_pref_file`, `subscription_ui_prefs` | ToS Meta AI и время получения команд бота, решение read-only для AI, состояние private-AI, кэш подписки Meta AI | `config` | `found` |
| `hatch_abra_token_prefs`, `hatch_approval_notification_prefs`, `hatch_device_node`, `hatch_muse_network_status`, `hatch_option_selections_prefs`, `hatch_pairing_prefs`, `hatch_peer_pairing_prefs`, `hatch_peer_pairing_card_states`, `hatch_seen_artifacts_prefs`, `hatch_linked_status_prefs`, `hatch_primary_feature_reads`, `hatch_primary_feature_values`, `jarvis_workspace_link_prefs`, `muse_channel_status`, `muse_chat_list_fab`, `muse_default_assistant_primary_feature` | Трекеры Hatch (платформа агентов Meta AI, `com.whatsapp.hatch.*`): device-node, pairing, подтверждения и артефакты; большинство пусты и создаются лениво, очищаются при отвязке или смене аккаунта. `hatch_abra_token_prefs` хранит зашифрованный токен, привязанный к `owner_lid` (`ciphertext`, `iv`) | `secret` (токен abra), `none` | `found` (владельцы), наборы ключей из кода |

#### Счётчики телеметрии и integrity

| Файл(ы) | Роль | Класс | Уровень |
|---|---|---|---|
| `chatCounts.xml`, `consumer_disclosure_events.xml`, `bizIntegrityTelemetry.xml` | Счётчики WAM по чатам; в каждом есть секрет thread-id (псевдонимный ключ HMAC) | `telemetry` + `secret` | `found` |
| `chat_display_name_logging`, `chat_message_engagement_pref`, `conversationSketch`, `core_health_event_pref_file`, `app_health`, `time_spent_prefs`, `time_spent_logging_prefs`, `thread_switch_counter`, `single_emoji_message_daily_logging_pref`, `soccer_ball_reaction_animation_prefs`, `status_engagement_daily_preferences_v1`, `transcription_daily_logger`, `daily_metrics_prefs`, `epl_alpha_daily_prefs`, `field-stats-events-sampling`, `http_logging_reliability` | Суточные и посессионные счётчики для событий WAM (несколько пусты) | `telemetry` | `found` |
| `thread_interaction_<Type>ThreadInteractionData.xml` (7: Ai, Biz, CoreConsumer, Integrity, Notification, PrivateIntegrity, Voip), `thread_interaction_at_creation_store`, `thread_interaction_conf`, `thread_interaction_p2p_read_rate` (22 КБ) | Телеметрия вовлечённости по чатам, один объект на чат; списки полей соответствуют событиям `wam_thread_interaction_data_*` | `telemetry` | `found` |
| `receiver_logging_daily_harm` (17 КБ), `receiver_logging_harm_config`, `receiver_logging_unprocessed_notifications` (empty), `scam_detection_prefs`, `integrity_ai_*` | Конвейер сигналов вреда на стороне получателя, обнаружение скама on-device | `telemetry` | `found` |
| `wam_prefs`, `wafalco`, `anr_shared_prefs`, `lacrima`, `notif_flow_orphan_tracker` (empty) | Счётчики инициализации WAM/Falco, состояние выгрузки ANR/сбоев, библиотека сессий сбоев Lacrima (`com.facebook.errorreporting.lacrima`) | `telemetry` | `found`; значение `no_init` у `wafalco` `inferred` |

#### Prefs сторонних SDK (не код WhatsApp)

| Файл | Владелец | Уровень |
|---|---|---|
| `AwOriginVisitLoggerPrefs.xml`, `WebViewChromiumPrefs.xml` | Chromium / провайдер Android System WebView | `inferred` |
| `GeoMonitoringSharedPref.xml`, `com.google.geo_sdk.PREFERENCES_FILE.xml`, `com.google.maps.api.android.lib6.drd.PREFERENCES_FILE.xml` | SDK Google Maps/geo, работающий из GMS (не в коде APK) | `inferred` |
| `com.google.mlkit.internal.xml` | Instance id SDK ML Kit | `found` |
| `FirebaseHeartBeat*`, `com.google.android.gms.appid`, `com.google.firebase.messaging` | Firebase / GMS | `found` |

### 3.4 Файлы prefs класса secret (только роль)

| Файл | Роль секрета |
|---|---|
| `keystore.xml` | Копии статической пары ключей клиента Noise, закреплённые статические ключи сервера |
| `acs_token_WA_*`, `acs_ohai_single_use_token_pool` | Токены ACS / одноразовые токены |
| `canonical_ent_credentials`, `fb_credentials_prefs` | Кэши учётных данных аккаунта Meta |
| `com.google.android.gms.appid` | Хранилище FCM / instance-id |
| `chatCounts`, `consumer_disclosure_events`, `bizIntegrityTelemetry` | Секреты HMAC thread-id |
| `hatch_abra_token_prefs` | Зашифрованный токен Abra |
| `com.whatsapp_preferences_light` | Содержит секреты среди 276 ключей |

### 3.5 Особенности

| Особенность | Деталь | Уровень |
|---|---|---|
| A/B props не в `wa.db` | Они находятся в `ab-props.xml` (хранилище `X/07Q`); строки `ab_table_*` в `wa_props` — контрольная точка перестроения адресной книги (`AbTableInitStore`); `ab_table_init_prefs.xml` больше не существует | `found` |
| Три поколения bandwidth | `media_bandwidth_shared_preferences_new`, `_v2`, `_v4` сосуществуют; актуален только `_v4` (`BandwidthManagerV4`) | `found` (v4), `inferred` (остальные устарели) |
| Пустые карты — это ключи, которые код может записать | Многие 65-байтовые файлы — лениво создаваемые хранилища; отсутствие ключей не означает отсутствие функции | `inferred` |
| Неразрешённые prefs | `force_wadb_check` читается из неизвестного файла prefs; эффект флагов конфигурации `A00`/`A02`/`A03` внутри конструктора light-prefs не прослежен | `unknown` |

### 3.6 Двойник по аккаунту (`accounts/1013/shared_prefs/`, 158 файлов)

| Факт | Деталь | Уровень |
|---|---|---|
| Пересечение | 155 имён есть в обеих областях, 106 только на верхнем уровне, 3 только в `accounts/1013` | `found` |
| Трактовка | Активным аккаунтом при снимке был основной, поэтому верхний уровень — это "область основного + глобальные + системный маршрут"; большинство имён только в корне лучше всего объясняются тем, что "аккаунт 1013 никогда не использовал эту функцию" | `inferred` |
| Покрытие двойниками | Из 14 файлов `acs_token_*` двойник у аккаунта есть только у `acs_token_WA_StatusMusic.xml`; размеры двойников по файлам — в research archive | `found` |
| `no_backup` | `accounts/1013/no_backup/` содержит только `com.google.android.gms.appid-no-backup` (0 Б) | `found` |
| Читатели между аккаунтами | `multi_account_metadata.xml` и `startup_prefs.xml` (имена ключей `registration_state`, `push_name`, `self_user_name`) неактивного аккаунта читаются без переключения на него | `found` |

---

## 4. `databases/`

### 4.1 Опись

Все открываются через помощники приложения с включённым WAL (`X/0h0`, `X/0h1` "SchemaApiSQLiteOpenHelper" вызывает `setWriteAheadLoggingEnabled(true)`), если не указано иное. "acct" = копия есть в `accounts/<id>/databases/`.

| База данных | Область | `user_version` | Роль | Хелпер (49.6) | Класс | Уровень |
|---|---|---:|---|---|---|---|
| `msgstore.db` | acct | 1 | Сообщения, чаты, группы, звонки, платежи, каналы (4.2) | `X/0GH` | `content` | `found` |
| `wa.db` | acct | 95 | Контакты, списки блокировки, профили business/bot, props (4.3) | `X.0le` | `identifier` | `found` |
| `axolotl.db` | acct | 40 | Состояние Signal/PQ: identities, prekeys, kyber prekeys, сессии, sender keys, очереди входящих stanza | `X/FX8`, `X/0h2` | `secret` | `found` |
| `sync.db` | acct | 54 | Коллекции и мутации синхронизации app-state, отложенные мутации, состояние history-sync, peer-сообщения, ошибки повторной загрузки медиа | `X/26g` | рядом с `secret` | `found` |
| `status.db` | acct | 2 | Хранилище Status (stories), отдельное от msgstore | `X/1rX` | `content` | `found` |
| `stickers.db` | acct | 53 | Установленные/загружаемые/сторонние паки, недавние, поиск avatar-стикеров, звуки стикеров | `X/6IL` | `identifier` | `found` |
| `media.db` | acct | 29 | Статистика заданий медиа, состояние загрузки Express Path, флаги черновиков голосовых заметок, карта id общих медиа, история поиска | `X/0na` | `identifier` | `found` |
| `events.db` | acct | 20 | Кэш Events (календарные, RSVP); удаляется и создаётся заново при повышении/понижении версии | `X/6IK` | `identifier` | `found` |
| `location.db` | acct | 2 | Состояние обмена live-местоположением (`location_sharer`, `location_cache`, `location_key_distribution`) | `X/6IJ` | `identifier` | `found` |
| `payments.db` | acct | 5 | Кэш платежей (`methods`, `contacts`, `tmp_transactions`, `receipts`) | `X/6IM` | `identifier` | `found` |
| `qp_payload.db` | acct | 1 | Полезные нагрузки Quick Promotions (`quick_promotion_payload`) | `X/6IC` | `config` | `found` |
| `chatsettings.db` | acct | 1 | Настройки внешнего вида/уведомлений по чатам (`settings` и ещё 3 таблицы) | `X/0ha`, хранилище `X/0hK` | `identifier` | `found` |
| `commerce.db` | acct | 1 | Корзина бизнеса на стороне покупателя и применённые акции (5 таблиц) | `X/6IA`, `X/LZM` | `identifier` | `found` |
| `companion_devices.db` | acct | константа в коде 27 | Список связанных устройств, возможности, лимиты history-sync (4 таблицы) | `X/1RR`, `X/6IN` | `identifier` | `found` |
| `daily_metrics.db` | acct | 9 | Аккумуляторы аналитики раз в сутки (13 таблиц; 14 в копии аккаунта, лишняя `updates_tab_daily`) | `X/6IE` | `telemetry` | `found` |
| `_jobqueue-WhatsAppJobManager` | acct | 1 | Постоянная очередь заданий (`queue(_id, item, encrypted)`), rollback-журнал, не WAL | `X/Evu`, `X/Exv` | `content` | `found` |
| `backup.db` | global | 0 (заголовок; версия в `backup_props`) | Опись облачных резервных копий и учёт выгрузки медиа (vault) (`backups`, `local_files`, `remote_files`, `offloaded_media`) | `X/26h` | `config` | `found` |
| `account_switcher.db` | global | 4 | Почтовый ящик уведомлений неактивных аккаунтов (`notifications`, `props`) | классы уведомлений нескольких аккаунтов | `identifier` | `found` |
| `emojidictionary.db` | global | 1 | Индекс поиска эмодзи по ключевым словам (`emoji_search_tag`) | `X/6I4`, `X/7RA` | `none` | `found` |
| `com.google.android.datatransport.events` | global | 5 | Автономный буфер событий Google Transport SDK (ML Kit, логирование FCM, `GDT_CLIENT_METRICS`), rollback-журнал | Google SDK (`X/02Y`, `X/031`) | `telemetry` | `found` |
| `no_backup/androidx.work.workdb` | на аккаунт (особенность пути) | 23 | БД заданий WorkManager (`WorkSpec`, `WorkTag`, `WorkName`, `Dependency`...) | AndroidX Room | `config` | `found` |

### 4.2 Контейнер `msgstore.db`

| Факт | Деталь | Уровень |
|---|---|---|
| Формат | Обычный нешифрованный SQLite 3, UTF-8, `page_size` 4096, `auto_vacuum` 1 (кто устанавливает: `unknown`), `application_id` 0; код трактует файл, выглядящий зашифрованным, как ошибку | `found` |
| Журнал | WAL (`-wal`, `-shm`); режим WAL берётся из значения по умолчанию платформы для `SQLiteOpenHelper` (явного вызова нет), `inferred`; устаревший `-journal` обрабатывается только при очистке | `found` / `inferred` |
| Pragma при открытии | `synchronous=NORMAL`, `cache_size=<n>`, `secure_delete=1` | `found` |
| Версионирование схемы | `user_version` 1, для миграции не используется; `onUpgrade` пишет лог и вызывает `onCreate` | `found` |
| Миграция | Декларативная и идемпотентная: 445 классов schema-module (`X/0LV`: таблицы, индексы, триггеры) приводятся в соответствие при каждом открытии; недостающие столбцы через `ALTER TABLE ADD`, NOT NULL без значения по умолчанию отвергается; ключ props хранит хэш схемы | `found` |
| Размер схемы | 333 таблицы `sqlite_master` (332 пользовательских + `sqlite_sequence`), 279 индексов, 445 триггеров, 4 представления (`available_message_view`, `chat_view`, `deleted_messages_view`, `deleted_messages_ids_view`) | `found` |
| Нет внешних ключей | Очистка триггерами `BEFORE DELETE` с именами `<parent>_bd_for_<child>_trigger` (147 на `message`, 29 на `chat`) | `found` |
| Журнал резервного копирования | 36 таблиц несут `<table>_insert\|update\|delete_for_backup_changes_trigger`, добавляющие (`operation`, `table_name`, `table_row_id`) в `backup_changes`; инкрементальное резервное копирование экспортирует изменённые строки | `found` |
| Целостность/ремонт | `X/0Fl` (`msgstore-manager/checkhealth`, карантин, `deleted-corrupt-db`), `X/0FE` (`MessageStoreLifecycleManager`) | `found` |
| Чувствительность | Открытый текст сообщений, граф контактов, ключи медиа, `feature_key_store`, открытая копия FTS: весь файл — `secret` | `found` |

Семейства таблиц (research archive документирует 166 + 167 = 333 таблицы в двух половинах; счётчики семейств ниже взяты из второй половины; только имена, детали по таблицам — в research archive):

| Семейство | Примеры |
|---|---|
| Адресная книга и идентичность | `jid`, `jid_map` (PN в LID), `jid_user_metadata`, `lid_display_name`, `lid_chat_state`, `lid_pn_learn_state` |
| Чаты, черновики, метки | `chat`, таблицы состояния по чатам, черновики, метки/списки |
| Business | агенты, away-сообщения, ключевые слова, таблицы interop |
| Ядро сообщений и побочные таблицы | `message` и сателлиты по сообщениям, сообщения режима исчезновения и приватности, типизированные нагрузки (местоположение, events, коммерция, приглашения, звонки) |
| Медиа | `message_media`, миниатюры, метаданные медиа (5 таблиц) |
| Add-ons | реакции, голоса, закрепления, квитанции (8 таблиц квитанций/устройств) |
| Группы и состояние sender-key | таблицы групп, учёт sender-key |
| Звонки и Meta AI/боты | журналы звонков, таблицы bot/AI (TEE/Private AI и треды: 7) |
| Платежи и разделения | 14 таблиц (платёжные сообщения, `pay_transaction`, splits) |
| Опросы | 10 таблиц |
| Цитируемые (ответные) сообщения | 18 таблиц |
| Системные сообщения | 34 таблицы (`message_system*`) |
| Расширения нагрузки | 31 таблица (текст, шаблоны, интерактив, контакты, стикеры) |
| Рассылки (каналы) | 12 таблиц |
| Status | 9 таблиц |
| Полнотекстовый поиск | таблицы FTS4 и теневые таблицы |
| Журнал резервного копирования и инфраструктура | `backup_changes`, 2 инфраструктурные таблицы |

Около 40 записей в неразрешённых списках документов msgstore не имеют найденного по литеральному имени класса хранилища (роль только по столбцам, `inferred`), например `chat_future_proof_signal`, `broadcast_chat_details`, `agent_chat_assignment`, `agent_devices`, `away_messages`, `keywords`, `message_invoice`, `invoice_transactions`, `call_unknown_caller`, `ai_agentic_metadata`.

### 4.3 Контейнер `wa.db`

| Факт | Деталь | Уровень |
|---|---|---|
| Форма | `user_version` 95, `page_size` 4096, WAL; 108 таблиц (94 обычных + 12 внутренних FTS4 + `android_metadata` + `sqlite_sequence`), 115 индексов, 26 триггеров; 27 таблиц используют AUTOINCREMENT | `found` |
| Открывающий класс | `X.0le` (`WaDatabaseHelper`, "contacts database"), литерал версии 95; `onDowngrade` вызывает `onCreate` | `found` |
| Схема | Декларативная: классы-регистраторы по таблицам (546 по всем БД приложения) питают модель схемы, согласуемую `X.0e9`. Строка-отпечаток `wa_props.wa_db_schema_version` = `ConsumerBeta-<32 hex>` (константа APK); несовпадение запускает полное согласование в одной транзакции | `found` |
| Принудительная проверка | Булев `force_wadb_check` (файл prefs неизвестен) принуждает к согласованию | `found` (ключ), `unknown` (файл) |
| Устаревшее обновление | Переключатель `onUpgrade` (3..94) в основном удаляет производные таблицы: wa.db считается перестраиваемой | `found` |
| Повреждение | `onCorruption` удаляет через координатор удаления БД и создаёт заново; контакты перестраиваются синхронизацией контактов | `found` |
| Триггеры | Мягкие внешние ключи по строке JID (объявленных FK нет): BEFORE DELETE на `wa_contacts` каскадно затрагивает строки business-profile, group-admin, trust-signal и FTS; BEFORE UPDATE при смене `jid` перепривязывает `wa_biz_profiles`, `wa_coex_properties`, `wa_org_contacts` (путь PN в LID) | `found` |
| Резервное копирование | `WaDatabaseBackupProducer` (`X.KQL`) копирует только `group_membership_approval_requests`, `group_membership_form_submissions`, `wa_trusted_contacts`, `wa_trusted_contacts_send` в отдельную `wa-backup.db` (место промежуточного хранения `unknown`; в выгрузке отсутствует) | `found` / `unknown` |
| `wa_props` | Универсальное хранилище ключ/значение: отпечаток схемы, контрольная точка адресной книги (`ab_table_*`), флаги миграции LID, флаги одноразовой очистки, ключи `canonical::` и `tee::` (кэш токена TEE ACS, предпочтение relay, подписанный JSON конфигурации OHTTP), `read_self_watermark_last_sent_sts::<chat jid>`, кэши использования хранилища и размера резервных копий, ключи `media_daily::`, счётчики снимка integrity-inbox | `found` |

Группы таблиц (только имена):

| Группа | Таблицы |
|---|---|
| Ядро контактов | `wa_contacts`, `wa_address_book`, `system_contacts_version_table`, `wa_contacts_pending_operations`, `wa_contacts_created_within_wa`, `wa_contact_details`, `wa_contact_server_signals`, `wa_contact_refresh_pending`, `wa_contact_refresh_patch_log`, `wa_contacts_fts`, `wa_vnames`, `wa_vnames_localized` |
| Приватность и списки блокировки | `wa_block_list`, `wa_block_list_interop`, `wa_about_block_list`, `wa_cover_photo_block_list`, `wa_last_seen_block_list`, `wa_pix_block_list`, `wa_profile_links_deny_list`, `wa_profile_photo_block_list`, `wa_group_add_allow_list`, `wa_status_view_allow_list`, `wa_stickers_allow_list`, `wa_pn_sharing_list` |
| Группы и сообщества | `wa_group_admin_settings`, `wa_group_descriptions`, `group_membership_count`, `group_relationship`, `subgroup_info`, `community_settings`, `member_suggested_groups_v2`, `group_membership_*` (approval, form), `group_non_wa_invites`, `group_suspension_appeal`, `recently_accepted_deeplink_invites` |
| Доверие и точки входа | `wa_trusted_contacts`, `wa_trusted_contacts_send`, `wa_last_entry_point`, `wa_logging_entry_point`, `start_chat_trust_signals`, `wa_coex_properties`, `dismissed_chat`, `mm_notification_impression`, `dismissed_contacts` |
| Запросы на соединение (кросс-приложение) | `inbound_connection_requests`, `outbound_connection_requests`, `dismissed_connection_requests`, `foa_crosspost` |
| Business и боты | `wa_biz_profiles` (+ дочерние таблицы), `wa_biz_brand_id_list`, `wa_biz_integrity_signals`, `wa_biz_integrity_chat_settings`, `wa_bot_profiles`, `wa_bot_commands`, `meta_ai_memory`, `wa_orgs`, `wa_work_public_contact_info`, `wa_subscriptions`, `wa_cover_photos`, `profile_links` |
| Status, ранжирование, ML | `status_ranking`, `status_ranking_global`, `status_prefetch_info`, `wa_chat_ranking_scores`, `wa_ml_models`, `integrity_inbox_snapshot` |
| Мониторинг хранилища | `wa_storage_monitoring_jobs`, `wa_storage_monitoring_data`, `wa_contact_storage_usage` |
| Конфигурация и прочее | `wa_props`, `wa_newsletter_props`, `quick_promotion_payload`, `dogfooder_diagnostics_events` |

### 4.4 Общие механизмы малых баз данных

| Механизм | Деталь | Уровень |
|---|---|---|
| Хелпер Schema-API | `X/0h1` ("SchemaApiSQLiteOpenHelper") объявляет таблицы, индексы, триггеры; таблица ключ/значение `props` в каждой БД хранит хэш схемы; используется `account_switcher`, `axolotl`, `commerce`, `daily_metrics`, `companion_devices`, `chatsettings` | `found` |
| Содержимое в WAL | Несколько БД показывают основной файл 4096 Б, а все страницы в `-wal` (например `events.db`, `sync.db`, `payments.db`, `companion_devices.db`); сырой `.db` сам по себе выглядит пустым, пока WAL не применён | `found` |
| Правило размера WAL | Многие WAL останавливаются ровно на 524 288 Б (Android `journal_size_limit` 512 КиБ); WAL в 0 байт = полностью checkpointed (`commerce`, `stickers`); `-shm` всегда 32 768 Б | `inferred` (поведение платформы) |
| БД без WAL | `_jobqueue-WhatsAppJobManager` и БД datatransport используют rollback-журналы (остаток `-journal` в 0 байт) | `found` |
| Перестраиваемые БД | `events.db` удаляет все таблицы при смене версии; обновления `wa.db` в основном удаляют и создают заново; `stickers.db` при повреждении удаляется и восстанавливается из резервной копии (`sticker_picker_restore_from_backup`) | `found` |
| Внешние ключи | Эмулируются триггерами (`status.db`: 22 из 51 `status_bd_for_<child>_trigger`); хелпер `media.db` включает внешние ключи | `found` |
| Таблицы `axolotl.db` | `identities`, `prekeys`, `signed_prekeys`, `kyber_prekeys`, `prekey_uploads`, `sessions`, `sender_keys`, `fast_ratchet_sender_keys`, `message_base_key`, `pq_session_upgrade_device_state`, `chat_stanza_queue`, `unordered_stanza_queue`, `preacks`, `stanza_sts`, плюс универсальные таблицы; всего 18 таблиц; шифрование на уровне файла не найдено | `found` |
| `account_switcher.db` | Единственная глобальная БД, кроме backup/emoji/datatransport; таблицы `notifications`, `props` | `found` |
| Особенность пути БД WorkManager | Копия аккаунта 1013 находится в `accounts/1013/databases/data/user/0/com.whatsapp/accounts/1013/no_backup/androidx.work.workdb`: абсолютный путь был переукоренён резолвером путей с учётом аккаунта | `found` (путь), `inferred` (причина) |

### 4.5 Не-базы данных в `databases/`

| Файл | Роль | Уровень |
|---|---|---|
| `<db>-wal`, `<db>-shm` для 18 БД | Сопутствующие файлы WAL и wal-index | `found` |
| `_jobqueue-WhatsAppJobManager-journal`, `com.google.android.datatransport.events-journal` | Остатки rollback-журнала в 0 байт | `found` |
| `companion_device.db` (0 Б, единственное число), `signal.db` (0 Б) | Литерала ни одного из имён нет нигде в smali, ресурсах или assets 49.6; созданы в ту же секунду без журнала/WAL; настоящие хранилища — `companion_devices.db` и `axolotl.db`. Лучшая трактовка: создано инструментом или пробой, а не WhatsApp | владелец `unknown`; отсутствие литерала `found` |

---

## 5. `files/`

Два корня: `files/` (уровень приложения) и `accounts/<dir_id>/files/` (уровень аккаунта). Один и тот же код пишет в любой из них в зависимости от Context. Копии каталогов ресурсов по аккаунтам могут быть устаревшими подмножествами (mtime = создание аккаунта), тогда как более поздние загрузки идут на уровень приложения (`inferred`).

### 5.1 Идентичность, резервные копии и состояние регистрации (класс secret)

| Запись | Корень / аккаунт | Формат | Роль | Писатель / читатель (49.6) | Уровень |
|---|---|---|---|---|---|
| `me` | оба, 158 Б | Сериализованный Java `com.whatsapp.Me` (`cc`, `jabber_id`, `lid`, `number`) | Собственная запись идентичности аккаунта; удаляется `removeMe` при logout/unregister (также удаляет pref `self_lid`) | `X/08E` MeManager (`memanager/setMe`), `X/0Bv` MePersistenceStore | `found` |
| `key` | оба, 158 Б | Сериализованный Java `byte[]` | Файл ключа устаревшего локального резервного копирования (crypt14); выбирается `X/KPm`, когда E2EE-резервное копирование выключено; писатель не найден | `X/KPm`, `X/LgA` | читатель `found`, писатель `unknown` |
| `rc2` | оба, 69 Б | Сериализованный Java `byte[]`, AES/OFB с ключом PBKDF2 плюс HMAC-SHA1 | Зашифрованный blob регистрации/восстановления (`hasinrc` в запросе регистрации); удаляется по завершении регистрации | `X/00P`, `X/Lso`, `X/MXO`, читатель `X/LlC` | `found`; значение `rc` `inferred` |
| `password_data.key` | корень, 177 Б | `ObjectOutputStream`: int версии, hash[64], salt[64], int итераций | Локальный верификатор пароля E2EE-резервной копии (`PasswordData`) | `X/1Sc` (`encb/EncBackupLocalStorage`) | `found` |
| `encrypted_backup.key` | корень, 88 Б | Сериализованный Java `byte[]` с blob, обёрнутым Keystore | Корневой ключ зашифрованной резервной копии; запасной вариант в открытом виде только ниже API 23; атомарная запись с fsync и обратным чтением; соседний `vault_backup.key` отсутствует | `X/1Sc`, читает `X/KPm`/`X/LgA` | `found`; состав blob `inferred` |
| `backup_token`, `foa_backup_token` | оба, 382 Б | Сериализованный Java кэш (v1, сохранён для отката); также protobuf в Google BlockStore, prefs и файлах `*_v2` | Токены автовхода без SMS после переустановки; токен FoA доставляется broadcast-ом соседнего приложения Meta (`com.facebook.GET_FOA_BACKUP_TOKEN`) | `X/Ll4` BackupTokenUtils, `X/KQN` агент резервного копирования | `found` |
| `login_failed` | корень, 5 Б | `DataOutputStream`: boolean + int | Сохранённый флаг login-failed и код причины; перезаписывается при каждой смене состояния (всё нули = не сбой); класс `none` | `X/0FT` LoginManager (`loginmanager/failed/save login_failed`) | `found` |
| `invalid_numbers` | оба, 73 Б | Сериализованный Java `HashSet` | Номера телефонов, которые синхронизация контактов сочла непригодными, чтобы не отправлять их повторно; растёт с синхронизациями, очистка не прослежена; класс `identifier` | `X/25S`, пользователь `X/21g` ContactSyncRequestExecutor | `found` (класс), семантика `inferred` |

### 5.2 Загружаемые и раздаваемые сервером ресурсы (класс `none`)

| Каталог | Содержимое | Писатель | Жизненный цикл | Уровень |
|---|---|---|---|---|
| `downloadable/` (473 файла) | `manifest.json` (пакеты `categories.doodle_emoji` + `id_hash`, `categories.filter`), `doodle_emoji_<idx>_<hash>/` (по 100 PNG, `e<NNNN>.png`), `filter_<idhash>/` (5 PNG в стиле LUT), `wallpaper-v3-1/`, `wallpaper-v4/` (только JPEG-миниатюры), необязательный `bloks_pay/` | `X/X77` ManifestManager (конечный автомат `UP_TO_DATE/READ_NEEDED/NO_MANIFEST/MANIFEST_STALE/LOADING_FAILED/LOADING`), `X/X5M` CategoryManager, обои `X/OIF`/`X/OHm`; URL `https://<host>/wa/static/downloadable` с `category`, `locale`, `existing_id`, `version`, ответ с заголовком `idhash`; поток ZIP с проверками zip-slip; локальные хэши хранятся в `com.whatsapp_preferences_light` | В `files/`, поэтому входит в резервную копию и переживает "очистку кэша"; пути кода, удаляющего устаревшие каталоги `doodle_emoji_*`/`filter_*`, не найдено (очистка `unknown`) | `found` |
| `privacy_disclosure/<id>/` (252 файла, 52 каталога) | Изображения (байты WebP с именем `.png`) и один JSON Lottie на id disclosure | `X/57H` `DisclosureIconsFetcher`, рендерер `X/5Xd`; состояние в `privacy_disclosure_store.xml` | Полное стирание `X/13m.A06()` при смене логина / удалении аккаунта; вытеснения по файлам нет | `found` |
| `NetworkResource/` (45 файлов, подхранилище `Dynamic/`) | Графика передачи чата, образцы AI-стикеров, JSON Lottie эмодзи (`v<k>_<name>_<codepoints>_...`), ttf/webp, `.m4a` call-screening в `Dynamic/` | `X/Nyc` (`NetworkResourceDownloadTask`), `X/NKG` (dynamic); 104 id ресурсов enum `X/YJR` | Ежедневный cron удаляет ресурсы из набора, который в 49.6 пуст (фактически вытеснения нет); повторная загрузка ограничена раз в сутки на id | `found` |
| `Avatars/` (144 файла) | Миниатюры `<jid>.j` (JPEG, `.j` — собственное расширение приложения), `me.j`; ключи по `@s.whatsapp.net`, `@newsletter`, `@g.us`, `@lid`, `@bot` | `X/0jY` ContactPhotoHelper (`.tmp`, fsync, rename; LRU-кэш bitmap) | Перезаписываются при смене фото, удаляются при удалении фото; имена файлов содержат номера телефонов/LID: класс `identifier` высокий | `found` |

### 5.3 Библиотеки, модели, медиа

| Запись | Содержимое | Писатель / читатель | Жизненный цикл / примечания | Класс | Уровень |
|---|---|---|---|---|---|
| `decompressed/` (только корень, 89 файлов, 69,7 МБ) | `libs.spo/` с 84 `lib*.so` (aarch64, NDK r25c), токен `.superpack_version` `<versionName>:<abi>:<apk mtime s>`; паки `strings_en.spo`, `strings_de.spo` | `X/0Cx` (`whatsappassetdecompressor`, libsuperpack `AssetDecompressor`); читатели `WhatsAppLibLoader`, `AbstractAppShellDelegate` | Распаковываются заново при несовпадении токена; другие локали догружаются лениво (найден устаревший немецкий пак от 37.6); побайтово идентичны эталонным `Libs/`, использованным для отчёта по native-libs | `none` | `found` |
| `ML_MODEL/<model>/<model>_<version>` (51 файл в корне, 49 в аккаунте) | Модели ExecuTorch `ET12` (`wa_bwe_pl_classifier_mobile`, `wa_bwe_undershoot_mobile`, `wa_bwe_hd_target_mobile`, `wa_bwe_quickhd_mobile`, `wa_media_vmos_mobile`, `wa_media_ns_mobile`, `wa_transport_mobile`), blob `DNNw` (`wa_media_mlow_companion_mobile`), ранкеры XGBoost (`whatsapp_forward_picker_ranker`, `whatsapp_status_ranker`, `whatsapp_status_audience_allow_list_ranker`, `whatsapp_status_prefetch`) | `X/GcW` MLModelManager, кэш `X/Gdt`, `X/GgU` LargeMlModelDownloadManager (BWE, только Wi-Fi); runtime `libexecutorch.so` через `WhatsAppDynamicExecuTorchLoader` | Обновляются при смене версии AB-prop; старые версии остаются до `removeModels` или cron v2 | `low` | `found`; сопоставление с функциями звонков частично `inferred` |
| `ExoPlayerCacheDir/videocache/` (24 файла) | Файлы span `SimpleCache` ExoPlayer `<id>.null.<stream><a\|v>.-1.<token>.mp4.<pos>.<ts>.v2.exo` | `X/TtA` video CacheManager; зарегистрирован в реестре Cask `X/Wq2` | Вытеснение по времени жизни в коде (`runTimeToLiveCacheEviction`); функция за этими видео не прослежена | `medium` | `found` / `inferred` |
| `Stickers/` | `<base64 plain hash>.webp`, `<hash>.was` (zip с JSON Lottie, `application/was`), значок лотка встроенного пака | пути `X/0H4`, хранилища стикеров; хэш = `plain_file_hash` в `stickers.db` | значки лотка копируются в место, исключённое из резервного копирования | `medium` | `found` |
| `ViewOnce/` | `IMG-<8 base36>.jpg` плюс `.nomedia` | таблица медиа-каталогов `X/8cy`, `X/OII` | Приватно для приложения (в отличие от `WhatsApp Images`); класс `high` | `high` | `found` |
| `Wallpapers/` | `received_theme_<theme id>_<message row id>` JPEG без расширения | `X/OmJ` (`SharedChatThemeSettingManager`), `X/MpY` | Копируется при получении общей темы чата; устаревший `files/wallpaper.jpg` отсутствует | `medium` | `found` |
| Прочее | `StickerAudio/` (`.opus`), `SavedStickerAudio/`, `Gifs/`, `Drafts/`, `Payment Backgrounds/`, `Channels Admin Profile Photos/`, `billpayments/`, `doodle_state/`, `biz_directory/directory_recent_search_history`, `meta_ai_*_list.json.<lang>`, `music_catalog_disk_cache.json`, `me.jpg`, `me_cover_photo.jpg`, маркеры `.nomedia` в `GroupHistory/`, `WhatsApp Images/`, `WhatsApp Video/` | разные | Кэши контента и медиа; многие пустые рабочие каталоги | смешанный | `found` (раскладка) |

### 5.4 Каталоги логов и телеметрии

| Запись | Содержимое | Писатель | Примечания | Класс | Уровень |
|---|---|---|---|---|---|
| `Logs/` (корень, 3 файла, 30 МБ) | `whatsapp.log` (текст, формат строки `<ts> LL_<V\|D\|I\|W\|E\|A> <tag> [<tid>:<thread>] <msg>`), суточные архивы `whatsapp-<date>.<N>.log.gz` | `com.whatsapp.infra.logging.Log` (`X/005`); `.tmp` — черновик ротации | Суточная ротация + gzip; хвост лога может содержать идентификаторы, считать чувствительным | `high` | `found` |
| `falco/` | `FFLogger.sql` (SQLite, WAL, `user_version` 18; таблицы `batch`, `event`, `buffer_event`, `event_config`, `collection_constraint`, `checksum`, `claim`, `upload`), `fflogger_health_counters.bin` (устаревший 2 МиБ), `hc_v2/<hex of package name>/fflogger_health_counters.bin` | нативный `libffsingletonmerged.so`; Java `WAFalcoLoggerImpl` создаёт каталог | строки `claim` рядом с secret; `event_config` содержит тысячи строк сэмплирования по событиям (2869 имён `wam_` в корне); удаление строк после выгрузки `inferred` | `medium` | `found` |
| `wam/` (11 файлов) | `wam-metadata` (магия `MTD`), `WAMMetadataPrivateCredential-0`, `WAMMetadataPSIDProfile-0-<n>` (8 id профилей), `wamt-a-0-0-<n>` (транспортный буфер 64 КиБ, магия `WMT`, `<n>` растёт) | рантайм WAM `libwhatsapp.so` через `com.whatsapp.wamsys.JniBridge` | Приватные учётные данные аутентифицируют приватный канал WAM; значения полей `unknown` | `medium` | `found` |
| `mobileconfig/` (10 в корне, 14 в аккаунте) | `<short id>@s.whatsapp.net.data/` с `<k>.mctable` (таблица значений, заголовок `3c f1 01 08`, затем u32 длина файла) и `<k>.meta` (id параметров, типы, значения по умолчанию), плюс файлы индекса/rate-limiter | `libmobileconfig-jni.so`; загрузчик `X/1ov` | Управляемые сервером таблицы параметров на пользователя; внутреннее устройство `unknown` | `medium` | структура `found` |

### 5.5 Начальная загрузка конфигурации и состояние библиотек

| Запись | Роль | Уровень |
|---|---|---|
| `lacrima/experiments.bin` (магия `LEXP`, версия 1, типизированные записи, завершающий CRC), `experiments.bin.lock`, `lacrima_boot_count` | Устойчивый к сбоям снимок экспериментов, читаемый до стека AB-prop/MobileConfig, плюс счётчик загрузок, обнаруживающий циклы сбоев; атомарная запись через `.tmp` (`X/07G`, `X/07E`) | `found` |
| `GkBootstrap/mc_ratelimit_api2` (4 Б), `MNSResolverCache/dns` (магия `MNSD`), `http/historical/vps_network_info_store`, `app_state/1` (2048 Б) | Маркер лимита частоты получения mobile-config (интервал 30 дней с джиттером, `X/Tvx`, `X/083`); DNS-кэш Meta Network Stack (нативный писатель, раскладка записей `unknown`); построчная история качества сети для видеоплеера (`id=,bw=,ttfb=,ts=,bwt=`); кольцо надгробий UI-навигации недавних событий жизненного цикла, читаемое следующим отчётом о сбое/ANR (`X/0Bq`) | `found` |
| `cldr_strings_<N>.pack`, `strings_de_<N>.pack` (новый пак на каждый APK mtime, старые не удаляются), `dynamic_string_bundle.langpack`, `dynamic_string_bundle.adopted.langpack`, `statistics.json` (счётчики сообщений/медиа), `network_statistics.json` (`rx_data`, `tx_data`) | Паки локализации, пакеты динамических строк, счётчики использования сети в Настройках (сбрасываются пользователем) | `found` |
| `PersistedInstallation.<b64>+<b64>.json`, `generatefid.lock`, `DATA_ServerControlledParametersManager.data.v1.com.whatsapp`, `SavedClientParameters.data.cs`, `_m_t`, `phenotype_storage_info/shared/storage-info.pb`, `ShortcutInfoCompatSaver_share_targets/` | Firebase Installations, состояние GMS/Phenotype и ярлыков AndroidX (не логика WhatsApp) | `found` |
| `accounts/1013/files/.Shared/<b64>.tmp.chck` (2 x 0 Б), `.trash/<uuid>/` (2 пустых каталога), `uj_files/`, `hatch_device_node_sync/`, `wa_canary/`, `migration/export/` | Временные/lock-файлы и пустые рабочие каталоги, создаваемые лениво | `inferred` (роли) |
| `files/shared_prefs/` | Глобальные для устройства prefs (3.1) | `found` |

### 5.6 `mobileconfig` и статические карты параметров

| Пункт | Деталь | Уровень |
|---|---|---|
| `assets/params_map_v4_u1/u2/u4/u6.txt` | Не текст и не шифрование: двоичные таблицы little-endian, заголовок 30 байт (магия `v4`, проверка магии `0x7fff`, ключ версии, число N, длина хэша + ASCII-хэш), затем N записей по 8 байт (`param_id` 9 бит, биты типа значения, смещения). Суффикс = шард по ширине значения (1, 2, 4, 6 байт). Статический индекс раскладки, потребляемый `libmobileconfig-jni`; содержат раскладку, а не значения по умолчанию | `found` (раскладка), `inferred` (семантика полей) |
| Счётчики на 2.26.41.6 | `u1` 575, `u2` 20 844, `u4` 72, `u6` 35 записей | `found` |
| Связь с корнем данных | Таблицы `mobileconfig/` по пользователям выше содержат назначенные сервером значения; карты APK содержат раскладку слотов | `inferred` |

(Полная семантика AB-prop и MobileConfig: `WA_AB_PROPS.md`.)

---

## 6. `cache/` и `accounts/<id>/cache/`

Глобальный `cache/` (284 файла, 43 записи верхнего уровня) — это `getCacheDir()`; кэш аккаунта — `accounts/<id>/cache` (31 запись). Какой из них использует писатель, определяется переданным ему Context; по замыслу с учётом аккаунта: Pathfinder (лог "refusing shared-cache fallback to preserve account isolation") и stash Bloks.

| Каталог | Корень | Писатель / роль (49.6) | Класс | Уровень |
|---|---|---|---|---|
| `.facebook_cache` | G | DiskLruCache тайлов Facebook Maps SDK (`X/K2d`) | `identifier` (грубое местоположение) | `found` |
| `qpl/` (`qpl_<version>_<i>.txt`) | G, A | `X/0C3` `QplFSWriter`; трассы QPL в формате JSON-lines с заголовком (`app_version`, `app_build_number`); один набор на установленную сборку; семейства ключей аннотаций включают тайминги GraphQL/MEX (`operation_name`, `doc_id`, `client_doc_id`, `cache_hit`, `status_code`) | `identifier` | `found` |
| `voip/` | G | Нативное хранилище истории VoIP: первая строка = десятичный CRC-32 остального, затем JSON `WA_STORAGE_ROOT_NODE` (`kCallingHistory*RecordType`, `wa_voip_history.json`) | `identifier` | `found` |
| `LARGE_ML_MODEL/`, `ML_MODEL/` | G, A | ML-модели пропускной способности звонков (ExecuTorch `ET12`), временный каталог загрузки | `none` | `found` |
| `tigon_http_client/`, `tigon_cache/` | G (A для первого) | Постоянное состояние Tigon (HTTP/QUIC-клиент Meta в `libwhatsappmerged.so`): `dns`, `mvfst_resumption_fizz`, `secure_tcp_resumption` (магия `MNSD`); `tigon_cache` принадлежит `TeeTigonHttpClient` (relay TEE/OHTTP) | `secret` (тикеты возобновления) | `found` |
| `thumb_decoded_cache` | G, A | `ThumbDiskCache` (`X/QVS`, 50 МиБ) | `identifier` | `found` |
| `Profile Pictures` | G, A | Помощник фото профиля `X/0jY` | `identifier` | `found` |
| `event_cover_images`, `events` | G | Обложки Events (DiskLruCache 16 МиБ), JSON предустановленных обложек | `none` | `found` |
| `interop_image_cache`, `privacy_disclosure_image_cache` | A | DiskLruCache загрузчика изображений (8 МиБ) | `identifier` / `none` | `found` |
| `bk_cache_dir`, `bloks_entrypoints_shared_templates_session_scoped` | G, A | Дисковые кэши Bloks (`X/BWc`, `X/Wfy`) | `none` | `found` |
| `crash_upload`, `minidumps`, `account_report`, `export_*` (6), `flows_responses`, `avatar-temporary`, `mlkit_docscan_ui_client`, `hatch_workspace_thumbs`, `Places` | G, A | Промежуточные каталоги (отчёты о сбоях, minidumps через Lacrima, GDPR/экспорт, ответы Flows, результаты сканирования документов); в покое в основном пусты | `identifier` | `found` / `inferred` |
| `SSLSessionCache` | G, A | Каталог `android.net.SSLSessionCache` | `secret`, когда заполнен | `found` |
| `ai_presets_thumbnails`, `lottie_network_cache`, `sticker_outlines`, `sticker_sound`, `stickers_cache`, `music_album_artwork`, `music_media`, `ar_effects_cache`, `pathfinder`, `simple_db_migration`, `com.google.android.gms.maps.volley` | G / A | Кэши пресетов/Lottie/стикеров/музыки/AR, конфигурация unsampling Pathfinder, файловое хранилище SimpleDbMigration, кэш тайлов GMS Maps | `none`/`identifier` | `found` / `inferred` (писатель AI presets не найден) |
| `data/user/0/com.whatsapp/...` | G, A | Файл Room `ProcessLock` для БД WorkManager | `none` | `found` |
| `Crash Reports/ANR Variations`, `WebView/` | G | Артефакты Chromium WebView (список вариаций, HTTP-кэш) | `identifier` | `inferred` |

Белый список обмена файлами: поставщик путей `X/0H4` возвращает `HashSet<File>` каталогов (cache: `export_chats`, `export_chat_folder`, `export_gdpr`, `export_personal_dyi`, `export_business_dyi`, `export_business_activity`, `flows_responses`, `account_report`, `avatar-temporary`, `stickers_cache`, `music_album_artwork`, `mlkit_docscan_ui_client`; files: `Gifs` и другие); `X/1gq` строит белый список префиксов канонических путей (`externalfilevalidator/initializing allowlist lazily`). Он определяет, какие приватные каталоги приложения могут быть открыты через FileProvider/intents, а не вытеснение (`found`).

Вытеснение в целом: ОС может удалить любой каталог кэша; кэши приложения — экземпляры `libcore.io.DiskLruCache` с жёстким лимитом размера или явным кодом очистки (`inferred` из поведения платформы плюс кода каждого кэша).

---

## 7. Малые каталоги верхнего уровня

| Каталог | Файлов | Содержимое и роль | Владелец (49.6) | Класс | Уровень |
|---|---:|---|---|---|---|
| `app_account_switching/` | 2 | См. 2.3 | WhatsApp (`X/19a`, `X/06A`) | `identifier` | `found` |
| `app_light_prefs/com.whatsapp/` | 4 | Двоичное хранилище Meta LightSharedPreferences (не XML): байт версии `01`, 4-байтовое BE число записей, для каждой записи байт типа (`02` long, `00` boolean), ключ с префиксом длины. Файлы `AppModules::InitialInstallRequestTs-1`, `AppModules::InstallLatency-1`, `AppModules::PrevDownload`, `AppModules::Uninstall`; соседние ключи `InitialPrefetchTime`/`LastPrefetchTime` есть в коде, но не на диске | Установщик модулей Voltron (`X/0mU`, `OxygenScheduledInstallerJobService`) | `low` | имена/писатель `found`, раскладка `inferred` |
| `app_qpl/` | 5 | `qpl_sampling_config_v2.<sha256 hex>`: поток сериализации Java, содержащий HyperThrift `SetQPLConfigDirective` с int версии; конфигурация сэмплирования для QPL/Falco | инфраструктура Meta (`X/X02`) | `low`-`medium` | `found`; содержимое не декодировано |
| `app_webview/` | около 40 | Профиль Chromium Android System WebView: `last-exit-info`, `pref_store`, `webview_data.lock`, `Default/` (`Preferences` с `aw_client_hints_cached_per_origin_map` для origin Flows, SQLite `Cookies`, `IndexedDB`, `Local Storage`, `Session Storage`, `Shared Dictionary`, `WebStorage/QuotaManager`, `shared_proto_db`, `blob_storage`) | Android WebView, управляется activity WebView WhatsApp (встроенного Chromium нет) | `medium` | раскладка `found`, роли `inferred` |
| `lib-assets/` | 3 | Учёт хранилища распаковки SoLoader: `dso_lock` (0 Б), `dso_state` (1 байт, `01` = чисто), `dso_deps` (220 Б отпечатка пути установленного `base.apk` плюс имя источника `lib-assets`) | `X/PLO`, `X/PLN` (`fb-UnpackingSoSource`) | `low` | `found`; поля `dso_deps` `inferred` |
| `modules/` | 1 + 2 каталога | Хранилище динамических функций Voltron: `usage_log` (CSV по модулю: `first_request_ver`, `last_fg_ver`, `first_entry_time`, `last_fg_result`), сплиты языковых паков `i18n_<locale>_<64 hex>/lib-compressed/arm64-v8a/1/` (код также перечисляет `npu_sr_qnn*` и прокси-модули) | `X/0mR`, `X/Pni`, `X/0FN` | `low` | `found` |
| `no_backup/` | 4 | `androidx.work.workdb` (+ `-wal`, `-shm`), `com.google.android.gms.appid-no-backup` (маркер 0 Б: обнаружение восстановления из резервной копии для хранилища instance-id) | AndroidX WorkManager, Firebase/GMS (`X/05C`) | `medium` | `found` |
| `code_cache/` | 0 | Кэш кода фреймворка Android | Android OS | `none` | `found` |
| `app_textures/` | 0 | Каталог миниатюр/текстур Chromium, создаётся при первом запуске WebView | Chromium (вне APK) | `none` | `inferred` |
| `app_/testdata/map_cache.key` | 1 (48 Б) | Непрозрачный двоичный файл с именем, похожим на ключ; ни один класс в smali, assets или libs 49.6 его не называет | владелец `unknown` (см. 10) | считать `secret` | `unknown` |

---

## 8. Сводка жизненного цикла

| Событие | Эффект на корень данных | Уровень |
|---|---|---|
| Установка / обновление | `files/decompressed/` заполняется заново при несовпадении `.superpack_version`; `startup_prefs` выполняет миграцию схемы и устанавливает `run_on_connect_tasks_for_version_change`; хелперы БД согласуют схемы при каждом открытии; `critical_event_client_prefs` очищается при обновлении | `found` |
| Android "Очистить кэш" | Удаляет `cache/`; `files/` (включая `downloadable`, `Avatars`, `Logs`) сохраняется | `found` (раскладка), `inferred` (поведение ОС) |
| Android "Очистить данные" / удаление | Удаляет всё, включая `files/downloadable`, профиль WebView, `no_backup/` | `inferred` (платформа) |
| Резервное копирование / перенос устройства | `no_backup/` исключён; `files/` включён, если не исключён; значки лотка копируются в место, исключённое из резервного копирования; `wa.db` копируется лишь частично (4 таблицы, 4.3) | `found` / `inferred` |
| Logout / unregister | `removeMe` удаляет `me` и pref `self_lid`; `rc2` удаляется по завершении регистрации; удаление каталогов аккаунта по умолчанию щадит `account_switcher.db`, вторичные аккаунты удаляются под `accounts/`; полные правила стирания: `WA_LOCAL_STORAGE.md` раздел 11 | `found` |
| Добавление аккаунта | Новое дерево `accounts/<dir_id>/` с собственными `databases/ files/ cache/ no_backup/ shared_prefs/`; `current_max_multi_account_unique_dir_id` увеличивается и никогда не переиспользуется | `found` |

---

## 9. Ключевые различия

| Не путать | Различие |
|---|---|
| `ab-props.xml` vs строки `ab_table_*` в `wa_props` | AB props живут в файле prefs; `ab_table_*` — контрольная точка перестроения адресной книги |
| `companion_devices.db` vs `companion_device.db` | Файл во множественном числе — настоящее хранилище связанных устройств; файл в единственном числе в 0 байт не упоминается ни в одном коде WhatsApp в 49.6 |
| `axolotl.db` vs `signal.db` | `axolotl.db` — хранилище Signal/PQ; у `signal.db` (0 Б) нет ссылок в коде |
| `app_light_prefs/` vs `shared_prefs/` | Первое — двоичное хранилище ключ/значение Meta для учёта Voltron; второе — XML формата Android, даже если пишется `LightSharedPreferences` |
| `files/Avatars/*.j` vs avatar-стикеры | `Avatars/` — кэш миниатюр фото контактов/групп/каналов, а не функция 3D-аватаров |
| `msgstore.db` vs `status.db` | У публикаций Status своя база данных и свой хелпер |
| `downloadable/` vs "downloadable" в `app_modules.json` | Каталог — загрузчик статических ресурсов; другое слово — метаданные feature-модулей Play |
| `files/` vs `cache/` | `files/` переживает "Очистить кэш" и входит в резервную копию, если не исключён |
| Prefs WhatsApp vs prefs модов | Файлы, записанные модом Xposed в корень данных, не являются состоянием WhatsApp (раздел 10) |

---

## 10. Чужие и необъяснённые артефакты

| Артефакт | Находка | Уровень |
|---|---|---|
| Файлы следа WAEnhancer / WPPEnhacer (Xposed/LSPosed, `com.wmods.wppenhacer`) | Не часть WhatsApp. По заметке research archive о моде: `shared_prefs/WaGlobal.xml` (настройки мода), `UnobfuscatorCache.xml`, `UnobfuscatorCacheStrings.xml`, `files/wae_stanzas.txt` (лог stanza), `databases/com_waenhancer_message_history.db`, `databases/MessageHistory.db` (хранилища anti-revoke). Появляются только в более раннем отдельном тестовом снимке `wa-data-root` | `found` там |
| `shared_prefs/sender_key_bucketing_rollback.xml` | Указан в следе мода того снимка, но исправлен в research archive: у эксперимента есть стандартный код (`SenderKeyBucketingRollback`), а имена файла/ключей не упоминаются литералами, поэтому записан ли файл модом или стандартным кодом, не доказано | `unknown` |
| Текущая выгрузка (2.26.49.6) | Ни `WaGlobal`, ни `Unobfuscator*`, ни `sender_key_bucketing_rollback`, ни `wae_stanzas` не существуют. Отсутствие в одном дампе не показывает, что мод никогда не был установлен | `found` (отсутствие) |
| `app_/testdata/map_cache.key` (48 Б) | Ни один класс WhatsApp его не называет; лучший вывод — тестовый инструмент или инструмент моддинга на устройстве; считать секретом | владелец `unknown`, происхождение от мода `inferred` |
| `databases/companion_device.db`, `databases/signal.db` (по 0 Б) | Создание в ту же секунду, литерала в APK нет: инструмент или проба, а не WhatsApp | `inferred` |
| Контекст обнаружения модов | См. `WA_CLIENT_MOD_DETECTION.md`: что такой мод перехватывает и какие идентификаторы не встречаются в стандартной 2.27.2.2 | n/a |

---

## 11. Карта чувствительности

| Класс | Где |
|---|---|
| `secret` | `axolotl.db`, `msgstore.db` (целиком), `keystore.xml`, `acs_*`, `canonical_ent_credentials`, `fb_credentials_prefs`, `com.google.android.gms.appid`, `files/key`, `rc2`, `password_data.key`, `encrypted_backup.key`, `backup_token`, `foa_backup_token`, `cache/tigon_*` и `SSLSessionCache`, `wam/WAMMetadataPrivateCredential-0`, `app_/testdata/map_cache.key` |
| `identifier` | `app_account_switching/accounts`, `files/me`, `files/Avatars/`, `wa.db`, `companion_devices.db`, `chatsettings.db`, CTWA prefs по JID, секреты thread-id, трассы `qpl/` |
| `content` | `msgstore.db`, `status.db`, `files/ViewOnce/`, `Logs/`, `_jobqueue-WhatsAppJobManager` |
| `config` / `telemetry` / `none` | Хранилища AB и MobileConfig, счётчики, ресурсы downloadable и network-resource, распакованные библиотеки, ML-модели |

---

## 12. Примечания / ограничения

### 12.1 Ограничения

| Ограничение | Деталь |
|---|---|
| Только статика и структура | Ни живого запуска, ни перехвата трафика, ничего `tested`. Строки, значения prefs и секреты не читались |
| Одно устройство, один момент | Обновлено с 2.26.47.5 (по `cache/qpl`); у свежей установки или другого состояния аккаунта наборы файлов иные. Серверный смысл значений не исследовался |
| Только consumer | Корень данных Business (`com.whatsapp.w4b`) не обследовался; наборы файлов и семейства prefs могут отличаться |
| Обфусцированные id | Каждый id `X/...` — локатор 49.6; id не разрешались заново для 2.27.2.2 |
| Счётчики | Количества и размеры файлов взяты из одной выгрузки; количества строк msgstore намеренно опущены |

### 12.2 Перепроверка на 2.27.2.2 (потребительский smali, собственная проверка)

Только наличие строк (rg по `apktool-base/smali*`): `active_account`, `account_switching`, `ExoPlayerCacheDir`, `privacy_disclosure`, `NetworkResource`, `msgstore.db`, `axolotl.db`, `account_switcher.db`, `decompressed`, `ML_MODEL`, `Avatars`, `backup_token`, `encrypted_backup.key`, `password_data.key`, `ab-props`, `app_light_prefs`, `qpl_sampling_config_v2`, `_jobqueue-`, `startup_prefs`, `com.whatsapp_preferences`, `keystore.xml`, `ViewOnce`, `mobileconfig`, `wa_bwe_pl_classifier`, `params_map_v4`, `chatsettings.db`, `companion_devices.db`, `daily_metrics.db`, `status.db`, `qp_payload.db`, `stickers.db`, `emojidictionary.db`, `sync.db`, `wa.db`, `backup.db`, `commerce.db`, `payments.db`, `events.db`, `location.db`, `media.db` — все встречаются. `FFLogger.sql` — строка нативной библиотеки (не в smali; нативные строки идентичны согласно `WA_LOCAL_STORAGE.md` раздел 17). Это показывает только непрерывность имён.

### 12.3 Неизвестные / непроверенные пункты

| # | Пункт | Состояние |
|---|---|---|
| 1 | Владелец и происхождение `app_/testdata/map_cache.key` | `unknown` |
| 2 | Владелец `companion_device.db` и `signal.db` (0 Б) | `unknown` (инструмент предположен) |
| 3 | Писатель `files/key` (ключ crypt14) | `unknown` |
| 4 | Какой файл prefs хранит `force_wadb_check` | `unknown` |
| 5 | Эффект наборов `X/07n` `A00`/`A01` и флагов `A02`/`A03` в конструкторе light-prefs | `unknown` |
| 6 | Кто устанавливает `auto_vacuum` 1 для `msgstore.db`; источник режима WAL — `inferred` | `unknown` |
| 7 | Место промежуточного хранения `wa-backup.db` | `unknown` |
| 8 | Очистка устаревших каталогов `downloadable/doodle_emoji_*` и `filter_*` | `unknown` |
| 9 | Значение 8-значных id `privacy_disclosure/<id>` и 64-hex суффикса `modules/i18n_*` | `unknown` |
| 10 | Раскладка полей значений `app_light_prefs` (байты типов кроме long/boolean), `lib-assets/dso_deps`, содержимое директивы HyperThrift в `app_qpl` | `unknown` / `inferred` |
| 11 | Внутреннее устройство `mobileconfig/*.mctable` и `.meta`, файлов `wam/` и расширения PSID | `unknown` |
| 12 | Какой контекст (приложение или аккаунт) пишет каждый каталог `files/`; трактовка устаревших копий по аккаунтам | `inferred` |
| 13 | Число пустых 65-байтовых prefs: в заголовке research archive 16, но один только chunk 3 перечисляет 20 | не проверено, не пересчитано |
| 14 | Сопоставление ML-моделей `*_bwe_*` с функциями звонков помимо имён | `inferred` |
| 15 | Владелец `cache/ai_presets_thumbnails` и кэшей `Crash Reports`/`WebView` | `inferred` |
| 16 | Семантика файлов `login_failed`, `invalid_numbers` и имя файла контрольной точки восстановления после сбоя в переключении аккаунтов | `inferred` / `unknown` |
| 17 | Около 40 таблиц/записей msgstore без найденного по имени класса хранилища (роль только по столбцам) | `inferred` |
| 18 | Соответствуют ли prefs/БД следа мода (раздел 10) текущим сборкам WAEnhancer | не проверено |
| 19 | Различия корня данных Business (`w4b`) | не проверено |
| 20 | Детали владельца/ключей по файлам для chunks prefs, перечисленных здесь только по семействам (полные списки по ключам остаются в research archive, около 180 неразрешённых записей по документам) | не перепроверено |
