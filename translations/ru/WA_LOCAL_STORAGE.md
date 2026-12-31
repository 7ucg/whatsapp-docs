<!-- src-sha1: 030f7346d25d15c9a2e07bc5baa04567a7bc6ee4 -->
# WhatsApp Локальное хранилище — Full RE Report
**Версия:** 2.26.41.6 | **Дата:** 2026-10-23
**Область:** базы данных SQLite (имена, расположение, движок, версионирование, фреймворк таблиц), ключевые таблицы и столбцы msgstore.db и wa.db, axolotl.db, sync.db и небольшие базы данных, резервные копии crypt15 и файлы ключей резервного копирования, правила автоматического резервного копирования Android и content provider для миграции, фабрика SharedPreferences и перечень ключей, структура файлов и кэша, файлы логов и телеметрии, что удаляется при logout / unregister / reregister / удалении аккаунта

---

## 1. Что хранится и где

Все утверждения — это результат статического анализа декомпилированного APK и его встроенных нативных библиотек. Данные устройства не читались. Уровень: **found** = прочитано в коде, манифесте или нативных строках; **inferred** = выведено из кода; **unknown** = не определено. Обфусцированные имена приведены так, как их показывает JADX для 2.26.41.6, и меняются в каждой сборке. Они не были заново разрешены для 2.27.2.2 (дельта 2.27.2.2: раздел 17).

### 1.1 Карта хранения

```
/data/data/com.whatsapp/                      (default account; secondary accounts: see 11.5)
├── databases/        msgstore.db wa.db axolotl.db sync.db status.db chatsettings.db
│                     stickers.db backup.db payments.db commerce.db companion_devices.db
│                     paa.db location.db daily_metrics.db qp_payload.db media.db ...  (+ -wal/-shm, wa-backup.db, msgstore.db-backup)
├── shared_prefs/     <name>.xml                                  (section 8)
├── files/            me  rc2  backup_token  encrypted_backup.key  Logs/  falco/  wam/  mobileconfig/
│                     decompressed/libs.spo  Stickers/  Drafts/  GroupHistory/  Wallpapers/  statistics.json ...  (section 9)
├── cache/            thumb_decoded_cache  webp_static_cache  stickers_cache  Profile Pictures  tigon_http_client ...
├── no_backup/ app_account_switching/ app_qpl/ app_minidumps/ app_light_prefs/ modules/ lib-compressed/ app_webview/
└── (Android) /Android/media/com.whatsapp/WhatsApp/   Media/  Backups/  Databases/   (section 7, 9.4)
```

| Расположение | Содержимое | Переживает автоматическое резервное копирование Android |
|----------|---------|------------------------------|
| `databases/` | все файлы SQLite | нет: каждый домен исключён (8.1) |
| `shared_prefs/` | настройки, флаги, ключи | нет |
| `files/`, `cache/` | файлы ключей, кэши, логи | нет |
| внешний корень `Backups/` | зашифрованная резервная копия чата (crypt15) | н/д: собственный механизм резервного копирования (7) |

### 1.2 Факты о движке (found)

| Факт | Свидетельство |
|------|----------|
| SQLite — это встроенная сборка `io.requery.android.database.sqlite`, а не системная | пакет в `java_src` |
| Нет SQLCipher: нет `PRAGMA key`, нет строки `sqlcipher` нигде в `java_src` | grep; файлы баз данных хранятся в открытом виде внутри песочницы приложения |
| WAL включён для всех хелперов, построенных на `AbstractC11350Yn` (`setWriteAheadLoggingEnabled(true)`) | `AbstractC11350Yn`; checkpoint через `PRAGMA wal_checkpoint(FULL)` |
| msgstore открывается с `PRAGMA synchronous=NORMAL`, опциональным `cache_size` (флаг **20777**), `PRAGMA secure_delete=1` | `C06980Hc.onOpen`; неудача включения secure_delete отражается как `db-integrity/enable-secure-delete/error/not-enabled` |
| `PRAGMA foreign_keys=ON` установлен для sync.db, paa.db, daily_metrics.db, но не для msgstore.db | `AbstractC12530bK`, `AbstractC197088a3`, `AbstractC16650iN`; msgstore выполняет каскадные удаления через триггеры (2.3) |

---

## 2. Базы данных SQLite

### 2.1 Опись

Имена файлов — литералы (`getDatabasePath(...)` / конструкторы хелперов). Количество таблиц — это число классов-определений таблиц в DI-модуле, который питает хелпер (2.3).

| Файл | Хелпер / модуль (2.26.41.6) | Версия / миграция | Классы таблиц | Роль | Уровень |
|------|-----------------------------|---------------------|---------------|------|------|
| `msgstore.db` | `C06980Hc` (фабрика `C0HH`) | SQLite `user_version` фиксирован на 1; отпечаток схемы в `props` (2.4) | 306 (фабрика `C1S0`) | сообщения, чаты, JID, получение, звонки, newsletters, integrity, AI, TEE | found / атрибуция набора inferred |
| `wa.db` | `C12650bW` | **95** (`creating contacts database version 95`; тот же литерал в 2.27.2.2) | 88 (реализации `C8ZL`) | контакты, списки блокировки, бизнес-профили, токены доверенных контактов, сигналы integrity | found |
| `axolotl.db` | `C44861sL`, таблицы `AbstractC11250Yd` | **40** (2.27.2.2: `0x28` в обоих helper-ах axolotl) | 15 (устройство 49.6: 17, новые `pq_session_upgrade_device_state`, `stanza_sts`) | сессии Signal, prekeys, sender keys, очереди stanza | found |
| `sync.db` | `AbstractC12530bK` (хелпер `X.1sK`) | поэтапные миграции `ALTER` до как минимум v50; downgrade = reset | 10 | синхронизация app-state, история синхронизации, сообщения между устройствами | found, версия unknown |
| `status.db` | `C41891nD` | **2** (`StatusDbHelper creating status database version 2`; тот же литерал в 2.27.2.2) | 29 (`AbstractC11620Zo`) | публикации статусов и взаимодействия | found |
| `backup.db` | `C44881sN` | **1** | `backups`, `backup_props` | учёт резервного копирования; `backup_props` хранит `wa_db_schema_version` | found |
| `chatsettings.db` | `C11200Xy("chatsettings.db")` | unknown | `settings` (inferred) | настройки на чат: mute, pin, тон, обои, тема | имя found, таблица inferred |
| `stickers.db` | модуль `AbstractC149676Ty` | unknown | 18 (модуль также регистрирует `offloaded_media*`, `backups`, `backup_props`) | пакеты стикеров | found |
| `offloaded-media.db` | `CMN` (компонент резервного копирования) | unknown | `offloaded_media`, `offloaded_media_staging` (атрибуция inferred) | индекс offloaded-медиа | found / inferred |
| `payments.db` | анонимный хелпер `C1S0`, `AbstractC22520tH` | **5** | `contacts`, `methods`, `receipts`, `tmp_transactions` | платёжные методы | found |
| `commerce.db` | `C27743C3e` | unknown | unknown | данные commerce; имеет резервный вариант `commerce_backup.db` | имя found |
| `companion_devices.db` | `C48701zE` | **27** (2.27.2.2: константа `0x1b` по-прежнему присутствует) | `devices` (+ другие) | связанные устройства с точки зрения основного устройства | found |
| `paa.db` | `ManagedAccountDbHelper` (`AbstractC197088a3`) | миграции V1–V7 | `paa_connection`, `contact_metadata`, `group_metadata` | данные managed-account (аккаунт, одобренный родителем) | found |
| `daily_metrics.db` | `AbstractC16650iN` | unknown | `poll_event_logging`, `poll_daily_participant`, `comments_event_logging`, `pnh_daily_event_logging`, `community_home_action_logging`, `snapl_payload` | суточные счётчики событий | found |
| `qp_payload.db`, `location.db`, `fa_events.db`, `media.db`, `account_switcher.db` | геттеры путей (`C23985AVo`, `C33961Wh`) | unknown | unknown | quick promotions, трансляция геопозиции, federated analytics, задания media (inferred), список аккаунтов | имя found |
| `sqlite_vec.db` | `MessageEmbeddingsStore` | unknown | векторные таблицы (unknown) | эмбеддинги сообщений на устройстве; присутствует только если включено | found |
| `emojidictionary.db`, `hsmpacks.db`, `events.db` | `C8JP`, `C6UR` | unknown | unknown; `events.db` на устройстве 49.6 содержит `event`, `event_invitee`, `event_invitee_list`, `event_invite_link_token`, `event_creator_push_name`, `cover_image_url`, `props` (found, новое относительно обследования 2.26.41.6) | словарь emoji, пакеты шаблонов, события/приглашения | имя found; литерал `events.db` по-прежнему в smali 2.27.2.2 |
| `wa-backup.db`, `msgstore.db-backup` | `CMN` / `C26042BNa`, `C0KE` | н/д | н/д | локальные страховочные копии wa.db / msgstore | found |
| `migration_prefetcher.db`, `migration_import_metadata.db`, `migration_export_metadata.db` | `C23985AVo` | unknown | unknown | состояние chat-transfer / миграции ОС; `migration_prefetcher.db` удаляется `C28152CMi` | имя found |
| `androidx.work.workdb` | WorkManager (`no_backup/`) | Room | стандартная | очередь задач | inferred по классам Room (`room_master_table`) |

(изменено после 2.26.41.6: снимок с устройства 2.26.49.6 показывает 332 пользовательские таблицы `msgstore.db`, +24 новых и ни одной удалённой относительно дампа из 306 таблиц, а 31 существующая таблица получила новые столбцы, found; новые имена включают `ai_scheduled_task_info` и `call_spam_caller_state`, оба по-прежнему являются smali-литералами в 2.27.2.2. Число таблиц в 2.27.2.2 — `unknown`: корень данных 2.27.2.2 не читался. Прочие счётчики 49.6: `wa.db` 107, `status.db` 33, `daily_metrics.db` 12, `stickers.db` 13.)

### 2.2 Какая БД содержит таблицы, упомянутые в других отчётах

| Таблица | Файл БД | Класс таблицы | Свидетельство | Отчёт |
|-------|---------|-------------|----------|--------|
| `wa_trusted_contacts`, `wa_trusted_contacts_send` | `wa.db` | `C23627AHs`, `C23628AHt` (`C8ZL`) | хелпер wa.db пересоздаёт их; чтение через `C12810bn` хелпера wa.db | [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md) |
| `wa_biz_integrity_signals` | `wa.db` | `C53116Nmn` (`C8ZL`) | found | [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) 5.1 |
| `start_chat_trust_signals` | `wa.db` | `AI0` (`C8ZL`), триггер на `wa_contacts` | found | отчёт о бане 5.2 |
| `integrity_chat_info` | `msgstore.db` | `C08970Ox`, триггер `chat_bd_for_integrity_chat_info_trigger` на `chat` | found, атрибуция по FK на `chat` | отчёт о бане 5.3 |
| `meta_ai_memory` | **`wa.db`** | `C23621AHm` (`C8ZL`) | found; столбцы `memory_id`, `memory_content`, `bot_jid_row_id` | [WA_META_AI.md](WA_META_AI.md) |
| `bot_memory_metadata`, `bot_chat_info`, `ai_thread_info` | `msgstore.db` | `C08640Nq`, `C08610Nn`, `C0MO` | в наборе из 306 классов | отчёт Meta AI |

`meta_ai_memory` находится в `wa.db`, а не в `msgstore.db`: её класс реализует `C8ZL`, который перебирает только хелпер wa.db (`C12650bW.onCreate` с `new C08050Lj("wa.db")`). `bot_jid_row_id` ссылается на строку `jid` в msgstore, поэтому этот столбец представляет собой мягкую межбазовую ссылку (inferred; внешний ключ между файлами невозможен).

### 2.3 Фреймворк таблиц (как определяются схемы)

Таблицы не записываются в виде строк SQL. Каждая таблица — это класс, реализующий `InterfaceC08060Lk` (в wa.db — субинтерфейс `C8ZL`), с тремя хуками (found):

| Хук | Назначение |
|------|---------|
| `ASa(ctx, builder)` | объявление столбцов: builder `C08080Lm`, `.A02` = имя, `.A00` = тип `EnumC08100Lo` (`INTEGER`, `TEXT`, `REAL`, `BLOB`, `LONG`, ...), флаги для primary key / not null / default |
| `ASX(ctx, builder)` | объявление индексов (`CRN`, `CRJ` = условный индекс) |
| `ASc(builder)` | объявление триггеров (`CRg`, `CRf`) |

- 422 класса реализуют `InterfaceC08060Lk`, плюс 88 реализуют `C8ZL`. Они предоставляются в DI-наборах; каждый хелпер перебирает свой набор (`C06980Hc.A03`, `C12650bW.onCreate`, `C44881sN`, `C41891nD`).
- Каскадные удаления реализованы через триггеры, а не внешние ключи: `AbstractC08210Lz.A01` строит `CREATE TRIGGER <parent>_bd_for_<child>_trigger BEFORE DELETE ON <parent> BEGIN DELETE FROM <child> WHERE ...; END` (found; пример: `message_add_on_reaction` удаляется при удалении строк `message_add_on`).
- Списки столбцов ниже извлечены из `ASa` в порядке объявления. Декомпилятор опускает некоторые столбцы, построенные хелпером (первый столбец у нескольких таблиц, значения по умолчанию); такие столбцы отмечены "(+ jid)" там, где запрос или триггер подтверждает его существование. Типы указаны только там, где код их явно задаёт.
- Атрибуция 306 классов msgstore к БД основана на DI-фабрике `C1S0` (306 вызовов `new`, включая `message`, `chat`, `jid`) и на FK-триггерах к `chat` / `message` / `jid` (inferred). Существуют таблицы с одинаковым именем в двух модулях (`status`, `status_attribution`, `mms_thumbnail_metadata`, `quick_promotion_payload`: msgstore и status.db или wa.db имеют по своему классу).

### 2.4 Версионирование и миграции

| БД | Стратегия (found) |
|----|------------------|
| `msgstore.db` | `onUpgrade` = `onCreate`; `setVersion(1)` всегда. Реальная версия — это хэш, хранящийся в таблице `props`: `msgtore_db_schema_version` и `msgtore_db_schema_indexes_version` = `Arrays.hashCode` над литеральным тегом `Consumer-<hex>` и `MessageSchemaConfig=1;isGlobalChatDbMigrated=<bool>[;includeNewsletterInteractionTable=true]` (`C06980Hc.A04`). Декларативно: таблицы и индексы создаются как `CREATE ... IF NOT EXISTS` из набора классов. Другие ключи `props`: `MessagesDBHelper_RestoredIndexesPending`, `MessagesDBHelper_CreateAsyncIndexesV2`, `..FailedAttempts` |
| `wa.db` | `onUpgrade` — это switch по старой версии от 3 до 94, который в основном удаляет таблицы, пересоздаваемые позже; неизвестная старая версия падает в `onCreate`; downgrade = `onCreate`. `wa_db_schema_version` записывается с тегом `ConsumerBeta-<hex>`. Настройка `force_wadb_check` (startup_prefs) принуждает к повторной проверке. wa.db — это восстанавливаемые данные (контакты, токены, кэши) |
| `axolotl.db` | версионирована (40); старые варианты DDL видны в `C44861sL` (например, `identities` получила `recipient_type`, `next_kyber_prekey_id`, `account_encryption_attestation_type`; `sessions` получила `recipient_account_id`, `recipient_account_type`, `session_type`, `session_scope`; `sender_keys` получила `bucket_id`) |
| `sync.db` | поэтапный `ALTER TABLE ... ADD` (например, `collection_versions.dirty_version`, `history_sync_companion.inline_payload`, `msg_history_sync.size_limit_bytes`); downgrade или неизвестная версия вызывает `sync-db-helper/reset`, который пересоздаёт таблицы, так что app state ресинхронизируется (inferred) |
| `status.db` | v2; строка `schema_version` в `key_value_store` |
| `paa.db` | `runMigrationV1`..`V7` (добавляет столбцы, такие как `age_experience`, `snooze_status`, `common_groups_count`) |
| резервные копии (`BD0`) | метаданные crypt15 до сих пор несут флаги "migration finished" по таблицам (`message_main`, `receipt_user`, `jid_store`, ...) — историю старых миграций msgstore (7.2) |

---

## 3. msgstore.db: ключевые таблицы и столбцы

### 3.1 Семейства таблиц (found, 306 классов)

| Семейство | Таблицы (примеры) |
|--------|-------------------|
| Идентичность | `jid`, `jid_map`, `lid_chat_state`, `lid_display_name`, `jid_user_metadata`, `integrator_display_name` |
| Чат | `chat`, `chat_ephemeral`, `chat_encryption_classification`, `community_chat`, `broadcast_chat_details`, `thread_messages`, `thread_id`, `draft_message_reminder` |
| Ядро сообщений | `message`, `message_text`, `message_media`, `message_quoted*` (14), `message_edit_info`, `message_revoked`, `message_forwarded`, `message_mentions`, `message_link`, `message_future`, `message_orphan`, `message_send_count`, `message_view_once_media`, `message_ephemeral*` |
| Системные сообщения | `message_system` + около 35 детальных таблиц `message_system_*` (group, number_change, lid_change, username_change, device_change, privacy, ...) |
| Дополнения (add-on) | `message_add_on` и `message_add_on_reaction`, `_poll_vote`, `_poll_vote_selected_option`, `_keep_in_chat`, `_pin_in_chat`, `_question_response`, `_event_response`, `_receipt_device`, `_receipt_coex`, `_status_*` |
| Квитанции | `receipt_user`, `receipt_device`, `receipt_coex`, `receipt_orphaned`, `played_self_receipt`, `optimised_delivery_info` |
| Группы | `group_participant_user`, `group_past_participant_user`, `group_participant_device`, `parent_group_participants`, `group_history_*`, `group_root_key_mapping`, `group_notification_version` |
| Устройства | `user_device`, `user_device_info`, `primary_device_version`, `agent_devices` |
| Медиа | `media_hash_thumbnail`, `media_content`, `mms_metadata`, `mms_thumbnail_metadata`, `extended_media_data`, `message_media_map`, `message_streaming_sidecar`, `media_refs`, `message_thumbnail`, `audio_data`, `voice_data` |
| Звонки | `call_log`, `call_log_participant_v2`, `joinable_call_log`, `missed_call_logs`, `bcall_session`, `call_link`, `scheduled_calls` |
| Newsletters | `newsletter`, `newsletter_message`, `newsletter_message_reaction`, `newsletter_admin_profile`, `newsletter_subscribers`, `newsletter_pinned_message`, `newsletter_interaction` |
| Опросы / события / метки | `message_poll`, `message_poll_option`, `poll_vote_*`, `event*`, `labels`, `labeled_jid`, `favorite`, `quick_replies*` |
| Платежи / коммерция | `pay_transaction`, `payment_*`, `message_payment*`, `message_order`, `message_product`, `cart_item` |
| Integrity / отчётность | `integrity_analysis_result`, `integrity_chat_info`, `integrity_input_feature`, `integrity_deleted_chat_*`, `message_quarantine`, `message_structure_analysis_result`, `reporting_info(_content)`, `scam_alert_events` |
| AI / TEE | `ai_thread_info`, `ai_rich_response_message_*`, `bot_*`, `agent_*`, `auth_agent_chat_metadata`, `tee_chat_request_table`, `tee_message_info_table`, `private_ai_*`, `embeddings_deletion_log` |

### 3.2 Идентичность: jid, маппинг LID

| Таблица | Столбцы (в порядке объявления) | Примечания |
|-------|--------------------------|-------|
| `jid` | `_id` (PK AUTOINCREMENT), `user`, `server`, `agent`, `device`, `type`, `raw_string` | уникальный индекс `jid_key_new_index` на (`user`,`server`,`agent`,`device`,`type`), уникальный `jid_raw_string_index` на `raw_string`. `JidStore` (`C0W4`) записывает `jid.getType()` / `getRawString()`. Любая другая таблица ссылается на JID через `*_jid_row_id` = `jid._id` |
| `jid_map` | `lid_row_id`, `jid_row_id`, `sort_id` | строка LID к строке JID номера телефона (поверхность миграции LID; триггер на `lid_row_id`) |
| `lid_chat_state` | `jid_row_id`, `is_pn_shared`, `pn_requested_ts`, `pnh_duplicate_lid_thread` (+ default-only columns) | состояние раскрытия номера телефона для каждого LID-чата |
| `lid_display_name` | `lid_row_id`, `display_name`, `username` | username, показываемый для LID-контакта, см. [WA_USERNAME.md](WA_USERNAME.md) |

### 3.3 chat

`chat` (`C0OM`), 57 объявленных столбцов. Уникальный индекс `chat_account_jid_row_id_unique_index` на `account_jid_row_id`.

| Группа | Столбцы |
|-------|---------|
| Ключевые | `_id`, `jid_row_id`, `account_jid_row_id` (владеющий аккаунт; новое с multi-account / LID), `chat_origin` |
| Отображение | `subject`, `created_timestamp`, `hidden`, `archived`, `sort_timestamp`, `group_type`, `group_member_count`, `is_contact`, `chat_lock` |
| Указатели в `message` | `display_message_row_id`, `last_message_row_id`, `last_read_message_row_id`, `last_read_receipt_sent_message_row_id`, `last_important_message_row_id`, `change_number_notified_message_row_id`, plus `*_sort_id` variants and `last_message_reaction_row_id`, `last_seen_message_reaction_row_id` |
| Счётчики непрочитанного | `unseen_message_count`, `unseen_important_message_count`, `unseen_missed_calls_count`, `unseen_row_count`, `unseen_message_reaction_count`, `unseen_comment_message_count`, `unseen_earliest_message_received_time` |
| Исчезающие сообщения | `ephemeral_expiration`, `ephemeral_setting_timestamp`, `ephemeral_displayed_exemptions`, `ephemeral_disappearing_messages_initiator`, `ephemeral_after_read_duration` |
| Крипто / политика | `plaintext_disabled`, `chat_encryption_state`, `limited_sharing`, `limited_sharing_setting_timestamp`, `growth_lock_level`, `growth_lock_expiration_ts`, `spam_detection`, `business_chat_state`, `participation_status`, `history_sync_progress`, `chat_props` |

### 3.4 message и сателлиты

`message` (`C09540Re`), 24 столбца; уникальный индекс `message_key_index` на (`chat_row_id`,`from_me`,`key_id`,`sender_jid_row_id`).

| Столбец | Назначение |
|--------|-----|
| `_id` | идентификатор строки, упоминается как `message_row_id` повсюду |
| `chat_row_id`, `sender_jid_row_id` | чат, отправитель (`jid._id`) |
| `from_me`, `key_id` | часть ключа сообщения (stanza id) |
| `status`, `broadcast`, `recipient_count`, `participant_hash` | состояние доставки и сводка по рассылке в группе |
| `origination_flags`, `origin`, `view_mode`, `sort_id` | происхождение и порядок |
| `timestamp`, `received_timestamp`, `receipt_server_timestamp`, `server_sts` | временные метки |
| `message_type`, `text_data`, `translated_text` | тип и текст сообщения в открытом виде (текст хранится прямо в строке) |
| `starred`, `view_replies_thread_id` | флаги |
| `lookup_tables`, `message_add_on_flags` | битовые маски, указывающие, какие сателлитные таблицы содержат строки (inferred по именам и использованию) |

| Сателлит | Ключевые столбцы |
|-----------|-------------|
| `message_text` | `message_row_id`, `description`, `page_title`, `url`, `font_style`, `text_color`, `background_color`, `preview_type`, `invite_link_group_type`, `counter_abuse_token`, `link_end_index` |
| `message_quoted` | `message_row_id`, `chat_row_id`, `parent_message_chat_row_id`, `from_me`, `sender_jid_row_id`, `key_id`, `timestamp`, `message_type`, `text_data`, `quoted_source`, `quoted_type` |
| `message_edit_info` | `message_row_id`, `original_key_id`, `edited_timestamp`, `sender_timestamp` |
| `message_revoked` | `message_row_id`, `revoked_key_id`, `admin_jid_row_id`, `revoke_timestamp` |
| `message_ephemeral` | `message_row_id`, `duration`, `expire_timestamp`, `keep_in_chat`, `ephemeral_trigger`, `ephemeral_initiated_by_me`, `after_read_duration` |
| `message_secret` | `message_row_id` (+ столбец secret, опущенный декомпилятором): секрет на сообщение для шифрования add-on (inferred) |
| `message_future` | `message_row_id`, `version`, `data`, `future_message_type`, `future_proof_stanza`, `edit_version`, `message_stanza_data` (неподдерживаемое сообщение, сохранённое на будущее) |
| `message_orphan` | `chat_row_id`, `from_me`, `key_id`, `sender_jid_row_id`, `parent_*`, `orphan_message_data`, `orphan_message_type`, `orphan_message_reason` (дочернее сообщение, прибывшее раньше родительского) |
| `message_quarantine` | `message_row_id`, `chat_row_id`, `timestamp`, `original_protobuf`, `serialized_stanza`, `protobuf_type` |
| `reporting_info` | `message_row_id`, `reporting_tag`, `stanza_id`, `send_timestamp`, `receive_timestamp`, `stanza_id_text`, `receive_flow`, `is_message_add_on` (см. [WA_REPORTING.md](WA_REPORTING.md)) |
| `message_send_count` | `message_row_id`, `send_count` |

### 3.5 Receipts, реакции, add-on'ы

| Таблица | Столбцы | Примечания |
|-------|---------|-------|
| `receipt_user` | `_id`, `message_row_id`, `receipt_user_jid_row_id`, `receipt_timestamp`, `read_timestamp`, `played_timestamp` | на каждого получателя (1:1 и в группе) |
| `receipt_device` | `_id`, `message_row_id`, `receipt_device_jid_row_id`, `receipt_device_timestamp`, `primary_device_version` | на каждое устройство получателя |
| `receipt_orphaned` | `_id`, `chat_row_id`, `from_me`, `key_id`, `receipt_device_jid_row_id`, `receipt_recipient_jid_row_id`, `status`, `timestamp` | квитанция, пришедшая раньше сообщения |
| `message_add_on` | `_id`, `chat_row_id`, `from_me`, `key_id`, `sender_jid_row_id`, `parent_message_row_id`, `timestamp`, `status`, `message_add_on_type`, `received_timestamp`, `expiry_duration_in_secs`, `server_timestamp`, `expiry_timestamp`, `expiry_type` | одна строка на реакцию / голос / закрепление / keep; уникальный ключ — (`chat_row_id`,`key_id`,`from_me`) в запросе поиска |
| `message_add_on_reaction` | `message_add_on_row_id` (PK), `reaction`, `sender_timestamp` | частичный индекс `message_add_on_reaction_empty_reaction_index` на `reaction = ''` (пустая строка = удалённая реакция, inferred) |
| `message_poll` | `message_row_id`, `enc_key`, `selectable_options_count`, `invalid_state`, `poll_logging_id`, `poll_type`, `correct_option_id`, `content_type`, `hide_participant_names`, `end_time`, `allow_add_option` | |

`C09010Pb.A00` — это набор столбцов add-on; `AbstractC41651mo.A01` выбирает набор столбцов по id типа add-on: 56 = реакция (`C0PV`), 67 = голос в опросе (`C0PT`), остальные 68, 74, 79, 86, 93, 121, 122, 125 (found: сам switch; их значение не прослежено).

### 3.6 Группы и участники

| Таблица | Столбцы |
|-------|---------|
| `group_participant_user` | `_id`, `group_jid_row_id`, `user_jid_row_id`, `rank`, `pending`, `add_timestamp`, `label`, `join_method`, `group_history_send_state` |
| `group_past_participant_user` | `_id`, `group_jid_row_id`, `user_jid_row_id`, `is_leave`, `timestamp` |
| `group_participant_device` | `_id`, `group_participant_row_id`, `device_jid_row_id`, `sent_sender_key`, `sent_add_on_sender_key`, `sent_sender_key_bucket` (состояние распространения sender-key для каждого устройства) |
| `group_root_key_mapping` | `_id`, `group_jid_row_id`, `key_id`, `is_current` |
| `feature_key_store` | `_id`, `key_id`, `key_jid`, `key`, `key_type`, `creation_timestamp`, `expiry_timestamp` |

Настройки уровня группы (только для админов, объявления, ephemeral, одобрение вступления, переключатели истории) находятся в **wa.db** `wa_group_admin_settings`, а не здесь (4.3). История группы: [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md).

### 3.7 Устройства

| Таблица | Столбцы |
|-------|---------|
| `user_device` | `_id`, `user_jid_row_id`, `device_jid_row_id`, `key_index` |
| `user_device_info` | `user_jid_row_id`, `raw_id`, `timestamp`, `expected_timestamp`, `expected_ts_last_device_job_ts`, `expected_timestamp_update_ts`, `account_encryption_type` (состояние ADV на пользователя) |

### 3.8 Медиа, миниатюры, sidecar

| Таблица | Столбцы | Примечание |
|-------|---------|------|
| `message_media` | `message_row_id`, `chat_row_id`, `file_path`, `file_size`, `file_length`, `mime_type`, `media_name`, `media_key`, `media_key_timestamp`, `e2ee_media_key`, `file_hash`, `enc_file_hash`, `partial_media_hash`, `partial_media_enc_hash`, `original_file_hash`, `direct_path`, `message_url`, `metadata_url`, `media_duration`, `width`, `height`, `transferred`, `transcoded`, `is_offloaded`, `media_job_uuid`, `media_upload_handle`, `has_streaming_sidecar`, `media_caption`, `media_source_type`, `suspicious_content` | 55 объявленных столбцов; `file_path` хранится относительно корня медиа (`C0KE.A0A` отсекает префикс корня, found). Поля загрузки/скачивания: [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md) |
| `message_thumbnail` | `message_row_id`, `thumbnail` | байты миниатюры внутри БД |
| `message_streaming_sidecar` | `message_row_id`, `sidecar`, `chunk_lengths`, `timestamp` | streaming sidecar (данные MAC по чанкам для прогрессивного воспроизведения) в БД, а не как файл |
| `media_hash_thumbnail` | `media_hash`, `thumbnail` | миниатюра, ключом которой служит хэш содержимого |
| `media_refs` | `_id`, `path`, `ref_count` | счётчик ссылок на путь файла |
| `mms_thumbnail_metadata` | `message_row_id`, `direct_path`, `media_key`, `media_key_timestamp`, `enc_thumb_hash`, `thumb_hash`, `thumb_width`, `thumb_height`, `transferred`, `micro_thumbnail`, `insert_timestamp`, `handle` | |
| `extended_media_data` | `row_id`, `type`, `external_url`, `direct_path`, `preview_path`, `file_path`, `file_hash`, `media_key`, `enc_file_hash`, `mime_type`, `display_type` | |
| `offloaded_media` (offloaded-media.db) | `file_path`, `content_hash`, `file_size`, `media_source`, `media_state`, `is_offloadable`, `latest_reference_timestamp`, `refetch_timestamp`, `file_key` | |

### 3.9 Звонки

| Таблица | Столбцы |
|-------|---------|
| `call_log` | `_id`, `jid_row_id`, `from_me`, `call_id`, `transaction_id`, `timestamp`, `video_call`, `duration`, `call_result`, `is_dnd_mode_on`, `bytes_transferred`, `group_jid_row_id`, `is_joinable_group_call`, `call_creator_device_jid_row_id`, `call_random_id`, `call_link_row_id`, `call_type`, `offer_silence_reason`, `scheduled_id`, `telecom_uuid`, `terminated_by_device_switch` |
| `call_log_participant_v2` | `_id`, `call_log_row_id`, `jid_row_id`, `call_result` |

Сигнализация звонков: [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md). Таблицы newsletter (`newsletter`, `newsletter_message`, 45 и 17 столбцов) перечислены только в 3.1.

### 3.10 Представления (views) и таблицы integrity / AI

Представления, создаваемые в `C06980Hc.A0C` (found): `available_message_view`, `deleted_messages_view`, `deleted_messages_ids_view`, `chat_view` (два варианта, выбираются по `isGlobalChatDbMigrated`).

| Таблица | Столбцы |
|-------|---------|
| `integrity_chat_info` | `chat_row_id` (PK), `is_reach_out`, `is_eligible_for_link_friction_banner` |
| `integrity_analysis_result` | `chat_row_id`, `last_message_row_id`, `result`, `timestamp`, `animation_played`, `trusted_timestamp`, `view_timestamp`, `holdout_group`, `experiment_group`, `chatting_untrusted_timestamp`, `replied_timestamp`, `block_logged_timestamp`, `trust_logged_timestamp`, `report_logged_timestamp` |
| `integrity_input_feature` | `chat_row_id`, `sender_reputation`, `country_mismatch`, `fetched_timestamp` |
| `tee_chat_request_table` | `message_row_id`, `chat_request_type`, `anchor_message_row_id`, `node_token`, `extra_data` |
| `tee_message_info_table` | `message_row_id`, `message_interaction_type`, `message_outgoing_status`, `message_source`, `message_replay_metadata` |
| `ai_thread_info` | `thread_id_row_id`, `title`, `creation_ts`, `variant`, `last_thread_messages_row_id`, `last_message_timestamp`, `title_source`, `unseen_message_count`, `origin_chat_row_id`, `selected_mode`, `selected_modes` |
| `bot_chat_info` | `chat_row_id`, `welcome_request_message_sent`, `bot_metrics_thread_origin` |
| `bot_memory_metadata` | `_id`, `message_row_id`, `memory_annotated_user_message_key_id`, `memory`, `memory_id`, `added`, `bot_jid_row_id` |

---

## 4. wa.db: контакты, списки блокировки, данные доверия

### 4.1 Семейства (found, 88 классов)

| Семейство | Таблицы |
|--------|--------|
| Контакты | `wa_contacts`, `wa_contact_details`, `wa_contacts_created_within_wa`, `wa_contacts_pending_operations`, `wa_contact_refresh_pending`, `wa_contact_refresh_patch_log`, `wa_contact_storage_usage`, `wa_address_book`, `wa_org_contacts`, `wa_orgs`, `system_contacts_version_table` |
| Списки блокировки / разрешённые списки | `wa_block_list`, `wa_block_list_interop`, `wa_last_seen_block_list`, `wa_profile_photo_block_list`, `wa_about_block_list`, `wa_pix_block_list`, `wa_cover_photo_block_list`, `wa_status_view_allow_list`, `wa_status_view_black_list`, `wa_group_add_allow_list`, `wa_group_add_black_list`, `wa_stickers_allow_list`, `wa_profile_links_deny_list` |
| Бизнес | `wa_biz_profiles` + 12 детальных таблиц `wa_biz_profiles_*` / `wa_biz_*`, `wa_vnames`, `wa_vnames_localized` |
| Группы | `wa_group_admin_settings`, `wa_group_descriptions`, `group_membership_approval_requests`, `non_admin_group_membership_approval_requests`, `group_membership_count`, `group_membership_form_questions`, `group_relationship`, `subgroup_info`, `community_settings`, `member_suggested_groups_v2`, `group_suspension_appeal`, `group_non_wa_invites` |
| Доверие / integrity | `wa_trusted_contacts`, `wa_trusted_contacts_send`, `wa_biz_integrity_signals`, `wa_biz_integrity_chat_settings`, `start_chat_trust_signals`, `wa_contact_server_signals` |
| Конфигурация | `wa_props`, `wa_newsletter_props`, `wa_coex_properties`, `wa_ml_models`, `wa_last_entry_point`, `wa_logging_entry_point` |
| AI / боты | `meta_ai_memory`, `wa_bot_profiles`, `wa_bot_commands`, `wa_subscriptions` |
| Прочее | `status_ranking(_global)`, `wa_chat_ranking_scores`, `wa_storage_monitoring_data/_jobs`, `inbound_/outbound_connection_requests`, `dismissed_*`, `quick_promotion_payload` |

### 4.2 wa_contacts

36 столбцов (`Nn5`), с ключом `jid` (TEXT, сырая строка JID; телефонный JID или JID `@lid`, а не id строки `jid`):

`jid`, `is_whatsapp_user`, `status`, `status_timestamp`, `number`, `raw_contact_id`, `display_name`, `phone_type`, `phone_label`, `photo_ts`, `thumb_ts`, `photo_id_timestamp`, `given_name`, `family_name`, `wa_name`, `sort_name`, `nickname`, `company`, `title`, `status_autodownload_disabled`, `keep_timestamp`, `is_spam_reported`, `is_sidelist_synced`, `is_business_synced`, `disappearing_mode_duration`, `disappearing_mode_timestamp`, `disappearing_mode_support_disabled`, `history_sync_initial_phash`, `is_starred`, `is_wa_created_contact`, `sync_policy`, `status_emoji`, `is_contact_synced`, `is_reachable`, `external_user_state`, `fts_dirty_version`.

`wa_name` — это push-имя, заданное контактом; `display_name` / `given_name` берутся из адресной книги. Несколько сателлитных таблиц используют триггеры `BEFORE DELETE ON wa_contacts` (например, `start_chat_trust_signals_contact_delete`, `contact_bd_for_business_integrity_signals`).

### 4.3 Другие таблицы wa.db

| Таблица | Столбцы |
|-------|---------|
| `wa_trusted_contacts` | (+ `jid`), `incoming_tc_token` BLOB, `incoming_tc_token_timestamp` LONG. См. [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md) |
| `wa_trusted_contacts_send` | (+ `jid`), `sent_tc_token_timestamp` LONG, `real_issue_timestamp` LONG |
| `wa_biz_integrity_signals` | 17 столбцов: `_id`, `jid`, `dhash`, `fb_linked_page_number_of_likes`, `ig_linked_page_number_of_followers`, `is_suspicious`, `join_date_ms`, `is_banned`, `phone_country_code`, `trust_tier`, `is_meta_verified`, `mv_friction_eligibility`, `integrity_tags`, `chat_row_id`, `last_sync_ts`, `hide_safety_tools_for_business`, `fmx_business_holdout_group`. Полная семантика в отчёте о бане, 5.1 |
| `start_chat_trust_signals` | (+ `jid`), `is_sender_suspicious`, `is_sender_new_account`, `created_ts` REAL |
| `meta_ai_memory` | `memory_id` TEXT, `memory_content` TEXT, `bot_jid_row_id` INTEGER; индекс `meta_ai_memory_memory_content_index` на `memory_content` |
| `wa_contact_server_signals` | `chat_jid`, `signal_type`, `value`, `update_ts` |
| `wa_group_admin_settings` | `jid`, `restrict_mode`, `announcement_group`, `no_frequently_forwarded`, `ephemeral_duration`, `creator_jid`, `is_suspended`, `group_state`, `require_membership_approval`, `member_add_mode`, `addressing_mode`, `history_enabled`, `group_history_toggle_mode`, `share_group_history_setting_mode`, `earliest_group_history_message_timestamp_ms`, `allow_member_labels`, ... (31 столбец) |
| `wa_storage_monitoring_data` | `db_name`, `table_name`, `table_size_bytes`, `index_size_bytes`, `table_unused_bytes`, `index_unused_bytes` (клиент измеряет размеры собственных таблиц; см. 10.3) |

---

## 5. axolotl.db (состояние Signal)

Текущий DDL (последние варианты в `C44861sL`, таблицы регистрируются `AbstractC11250Yd`; found). Ключевой материал хранится в столбцах `record` типа BLOB; байты ключей здесь не документируются.

| Таблица | Столбцы | Роль |
|-------|---------|------|
| `identities` | `_id`, `recipient_id`, `recipient_type`, `device_id`, `registration_id`, `public_key`, `private_key`, `next_prekey_id`, `next_kyber_prekey_id`, `timestamp`, `account_encryption_attestation_type`, `mark_as_verified`, `mark_as_verified_action_seq`, ... | собственная строка идентичности и удалённые идентичности (`recipient_type` разделяет телефонные и LID-аккаунты) |
| `sessions` | `_id`, `device_id`, `record`, `timestamp`, `recipient_account_id`, `recipient_account_type`, `session_type`, `session_scope` | сессии Double Ratchet |
| `prekeys` | `_id`, `prekey_id` UNIQUE, `sent_to_server`, `record`, `direct_distribution`, `upload_timestamp`, `key_type` | одноразовые prekeys |
| `signed_prekeys` | `_id`, `prekey_id` UNIQUE, `timestamp`, `record`, `key_type` | |
| `kyber_prekeys` | `_id`, `prekey_id` UNIQUE, `sent_to_server`, `record`, `direct_distribution`, `upload_timestamp`, `last_resort_key` | постквантовые prekeys |
| `prekey_uploads` | `_id`, `upload_timestamp`, `key_type` | |
| `sender_keys` | `_id`, `group_id`, `device_id`, `record`, `timestamp`, `sender_account_id`, `sender_account_type`, `bucket_id` | sender keys групп |
| `message_base_key` | `_id`, `msg_key_remote_jid`, `msg_key_from_me`, `msg_key_id`, `recipient_id`, `recipient_type`, `device_id`, `last_alice_base_key`, `timestamp` | |
| `chat_stanza_queue`, `e2ee_stanza_queue`, `unordered_stanza_queue`, `preacks`, `stanza_sts` | `stanza_id`, `stanza_key` UNIQUE, `stanza_class`, `chat_jid`, `sender_jid`, `stanza_payload`, ... | сохранение входящих stanza до расшифровки |
| `fast_ratchet_sender_keys`, `pq_session_upgrade_device_state` (2.27.2.2: оба имени присутствуют как smali-литералы; есть в `axolotl.db` устройства 49.6) | столбцы не читались | состояние post-quantum / fast-ratchet (имена found; роль inferred по именам) |

Java-слой хранилища Signal — это код в стиле `signal_protocol_store` над этими таблицами. Крипто-настройки уровня аккаунта находятся в `keystore.xml` и `wacrypto.xml` (8.3), а не здесь. См. 5.1 — алгоритм расшифровки `keystore.xml` и протестированную миграцию строк этой таблицы в auth state в стиле Baileys.

#### 5.1 Расшифровка noiseKey из keystore.xml и миграция axolotl.db в Baileys `creds` (tested; scoped to WhatsApp 2.26.36.1, live-tested 2026-09-16)

Закрывает разрыв между именами ключей `keystore.xml` из 8.3 уровня found и схемой этого раздела тоже уровня found: полный алгоритм расшифровки плюс реальная, полевая миграция в auth state в стиле Baileys, протестированная сквозно на собственном data root реального зарегистрированного аккаунта (статические файлы расшифровывались/воспроизводились локально, не перехват трафика).

**Два варианта хранения `client_static_keypair_*`** (found):

| Ключ настроек (`keystore.xml`) | Класс-носитель | Защита | Расшифровывается offline |
|---|---|---|---|
| `client_static_keypair_enc` (тип массива `0`) | `C40291k6` | AES/GCM, ключ из AndroidKeyStore (`aes_auth_key`, привязан к TEE) | нет, требуется извлечение на устройстве |
| `client_static_keypair_pwd_enc` (тип массива `2`) | `C18270m9` (DI id 6159), парсится через `C18240m6` -> `C18260m8` | на основе пароля (PBKDF2 + AES-OFB) | да |

`can_user_android_key_store=false` выбирает вариант типа `2` (парольный); это тот вариант, который 8.3 уже называет по имени ключа, но не по алгоритму.

**Формат массива типа 2** `[2, ciphertext, iv, salt, suffix]` (поля `C18260m8`, found):

| Индекс | Поле (`C18260m8`) | Содержимое | Длина |
|---|---|---|---|
| **0** | `A00` | версия = 2 | - |
| **1** | `A02` | шифротекст | 64 Б |
| **2** | `A03` | IV (OFB) | 16 Б |
| **3** | `A04` | соль PBKDF2 | 4 Б |
| **4** | `A01` | суффикс пароля, хранится как необработанная строка base64 | 22 символа |

**Алгоритм расшифровки** (`C18270m9.A02`, tested):

```
password_bytes = UTF8( C0UI.A0X + suffix )
key             = PBKDF2-HMAC-SHA1(password_bytes, salt, iterations=16, dkLen=16)
plaintext       = AES-128-OFB-NoPadding(key, iv).decrypt(ciphertext)   # 64 bytes
noiseKey        = { private: plaintext[0:32], public: plaintext[32:64] }   // split per libsignal C40301k7.A01
```

`C0UI.A0X` — это константа, встроенная в приложение, восстановленная через XOR-18 над исходной smali `const-string` в `X/0UI.smali` (`C0UI.A00`). Она **специфична для версии**: извлекайте её заново из APK, соответствующего версии самого data root, никогда не используйте значение из другой сборки.

**Проверка (tested, WhatsApp 2.26.36.1, 2026-09-16)**: расшифровка записи `keystore.xml` реального аккаунта по алгоритму выше дала пару 32+32 байта, которая проходит проверку `X25519(private) == public` (самосогласованность) и проверку clamp Curve25519 (`private[0] & 7 == 0`) — подтверждая и алгоритм, и раскладку байт, а не только имена ключей, уже перечисленные в 8.3.

**Сопоставление полей Baileys `creds`** (tested/found как отмечено; для этой версии это заменяет общий тег "inferred" у пересекающихся строк таблицы раздела 12):

| Baileys `creds.*` | Источник на Android | Уровень |
|---|---|---|
| `noiseKey` | `keystore.xml` `client_static_keypair_pwd_enc`, расшифровывается как выше | tested |
| `signedIdentityKey` | `axolotl.db` `identities WHERE recipient_id=-1`: `public_key` (33 Б, убрать ведущий `05`), `private_key` (32 Б) | found |
| `registrationId` | та же строка, `registration_id` | found |
| `signedPreKey` | `axolotl.db` `signed_prekeys.record` (libsignal `SignedPreKeyRecordStructure`, ниже) | found |
| `me.id` / `me.lid` | `files/me` + `com.whatsapp_preferences_light.xml` (`cc`, номер, `self_lid`) | found |
| `routingInfo` | настройки `routing_info` (base64) | found |
| server-static (значение по умолчанию для handshake) | настройки `server_static_public` | found |
| `registered` | - | устанавливается вручную в true, без источника на Android |
| `account`, `advSecretKey` | - | не требуется для основного логина, см. ниже |

`files/key` (158 Б, сериализован в Java, magic `aced0005`) — это ключ резервной копии msgstore, не связанный с логином, — не часть этого сопоставления.

**`signed_prekeys.record`** (protobuf libsignal `SignedPreKeyRecordStructure`, ~148 Б, found):

| Поле | Номер | Тип | Соответствует |
|---|---|---|---|
| id | **1** | uint32 | Baileys `keyId` |
| publicKey | **2** | bytes(33) | `keyPair.public` (убрать префикс `05`) |
| privateKey | **3** | bytes(32) | `keyPair.private` |
| signature | **4** | bytes(64) | `signature` (над 33-байтовым публичным ключом с префиксом) |
| timestamp | **5** | fixed64 LE | - |

**Для основного логина не нужны ни `account`, ни `advSecretKey`** (found, из собственного `generateMobileNode` Baileys в `validate-connection.js`, не из кода Android): мобильный `ClientPayload` отправляет только `userAgent`, метаданные подключения, `device:0`, `pushName` и `username = cc‖nationalNumber`. Проверка `account`/`advSecretKey` (`configureSuccessfulPairing`) относится к связыванию companion-устройств — отдельному пути кода. Аутентификация — это Noise handshake с `noiseKey` плюс номер телефона, оба выводимы только из data root.

**Миграция состояния Signal, `axolotl.db` -> хранилище ключей Baileys** (tested):

| `axolotl.db` | Хранилище Baileys | Формат | Результат |
|---|---|---|---|
| `sessions` | `session`, id = `<user>[_<domainType>].<device>` | побайтово идентично сериализации `SessionRecord`, загружается с `haveOpenSession()=true` | tested: перенесено 13 сессий, все загрузились открытыми |
| `prekeys` (`key_type=0`) | `pre-key`, id = `keyId` | protobuf в `{private(32), public(32, убрать 05)}` | tested: перенесено 2405 prekeys |
| `sender_keys` | `sender-key` | Baileys хранит `JSON(SenderKeyRecord.serialize())`; `axolotl.db` хранит необработанную запись, нужна конвертация | не перенесено в этом тесте; вместо этого группы восстанавливаются через SKDM |
| `identities` (строки пиров) | - | Baileys `isTrustedIdentity()` всегда true (TOFU) | не требуется |

Сопоставление адресов: `recipient_account_type` 0 = PN (`@s.whatsapp.net`, domainType 0), 1 = LID (`@lid`, domainType 1); id signal-адреса Baileys = `<user>[_<domainType>].<device>`.

**Эксплуатационная оговорка**: вход как Baileys *primary* с ключами, извлечёнными таким образом, повторно использует собственный auth-ключ Android-устройства за пределами приложения, которое его зарегистрировало, — именно тот паттерн, который призвана отлавливать система anti-abuse WhatsApp. Ожидайте бан или принудительный logout номера; протестировано только на собственном аккаунте автора.

---

## 6. sync.db, companion_devices.db и небольшие базы данных

| БД | Таблицы и ключевые столбцы |
|----|------------------------|
| `sync.db` | `syncd_mutations` (`mutation_index` UNIQUE, `mutation_value` BLOB, `mutation_version`, `collection_name`, `are_dependencies_missing`, `mutation_mac`, `device_id`, `epoch`, `chat_jid`, `mutation_name`), `pending_mutations` (то же плюс `operation`, `is_ready_to_sync`), `collection_versions` (`collection_name` PK, `version`, `lt_hash` BLOB, `dirty_version`), `crypto_info` (`device_id`, `epoch`, `key_data`, `timestamp`, `fingerprint`, `stale_timestamp`), `missing_keys`, `msg_history_sync`, `history_sync_companion`, `peer_messages`, `placeholder_retry_message`, `rmr_response_error`. Протокол: [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md) |
| `companion_devices.db` | `devices`: `device_id`, `device_os`, `platform_type`, `last_active`, `login_time`, `logout_time`, `adv_key_index`, `full_sync_required`, `place_name`, `nickname`, ... Протокол: [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) |
| `status.db` | `status`, `status_text`, `status_thumbnail`, `status_info`, `status_interactions`, `status_interactions_totals`, `status_seen_receipt`, `status_receipt_device`, `status_reply`, `status_send_part`, `status_privacy_custom_list`, `status_crossposting_v2/_v3`, ... а также `key_value_store` (`row_id`, `key`, `value`) |
| `backup.db` | `backups`, `backup_props` (`prop_name`, `prop_value`; строка `wa_db_schema_version`) |
| `chatsettings.db` | `settings`: `_id`, `jid`, `deleted`, `mute_end`, `muted_notifications`, `use_custom_notifications`, `message_tone`, `call_tone`, `status_muted`, `pinned`, `pinned_time`, `media_visibility`, `mute_reactions`, `wallpaper_*`, `auto_delete_media`, `transcription_locale`, `source_lang`, `target_lang`, `snooze_end_time`, `theme_id` (39 столбцов) |
| `stickers.db` | `stickers` (`plain_file_hash`, `encrypted_file_hash`, `media_key`, `mime_type`, `sticker_pack_id`, `file_path`, `url`, `direct_path`, `emojis`, `is_lottie`, ...), `recent_stickers`, `starred_stickers`, `installed_sticker_packs`; `payments.db`: `methods` (`credential_id` PK, `country`, `issuer_name`, `type`, `balance_1000`), `contacts`, `receipts`, `tmp_transactions` |

---

## 7. Резервные копии и crypt15

### 7.1 Локальные файлы резервных копий

| Шаблон имени (found, `AbstractC26994Bml`, `C29412Cpb`) | Содержимое |
|--------------------------------------------------------|---------|
| `msgstore.db.crypt15`, `msgstore.db.crypt14` | полная резервная копия базы данных чатов (regex `msgstore.db.crypt(\d+)`) |
| `msgstore-increment-<N>.db.crypt<V>` | инкрементальная резервная копия |
| `backup_settings.json.crypt<V>`, `status_backup.db.crypt<V>`, `commerce_backup.db.crypt<V>`, `chat_transfer_settings.json.crypt<V>` | настройки, статус, коммерция, настройки chat-transfer |
| `stickers.db.crypt<V>`, `chatsettingsbackup.db`, `wa-backup.db` | резервные копии стикеров / настроек чата / wa.db (имена компонентов ниже) |

Корень — это `Backups/` под внешним медиа-корнем (`C0KE.A02`; устаревший `Databases/`, `C0KE.A03`). Корень выбирается настройкой `external_storage_type` (значение `scoped` проверяется в `C11160Xu.A07`; другие значения не перечислены); `EnumC046905z` может указывать на `getExternalMediaDirs()[0]`, `getExternalStorageDirectory()`, специфичные для приложения внешние каталоги или внутренние каталоги. Вторичные аккаунты используют `<root>/accounts/<dirId>` для путей `Media/WhatsApp ...` (`C0KE.A00`).

Компоненты резервного копирования (имена `A0F` в подклассах `CMN`, found): `stickers`, `stickers-db`, `wallpapers`, `payment-backgrounds-v2`, `chat-transfer`, `wa-db`, `commerce-db`, `status_db`, `offloaded-media.db`, `chatlock_backup`, `chat-settings`, `backup-settings`. `backup_prefs` хранит `<component>_backup_size` / `_backup_status` для каждого компонента (8.3).

Категории медиа в UI резервного копирования (`EnumC26330BbW`, 17 значений): `CHAT_DB`, `SETTINGS`, `STATUS_DB`, `COMMERCE_DB`, `OTHER_DB`, `IMAGES`, `VIDEOS`, `AUDIO`, `VOICE_NOTES`, `VIDEO_NOTES`, `GIFS`, `DOCUMENTS`, `STICKERS`, `STICKER_PACKS`, `PROFILE_PHOTOS`, `EXCLUDED_STICKERS`, `OTHER`.

### 7.2 Префикс файла crypt15 (found)

`EnumC26325BbR`: `UNENCRYPTED` 0, `CRYPT14` 14, `CRYPT15` 15 (суффикс `.crypt` без номера — старая форма; `CKv` соответствует `.crypt`). Считыватель crypt15 (`BN4.A09`) парсит разделённый protobuf `BackupPrefix` (`BCE`) перед шифротекстом:

| Поле | Номер | Тип | Назначение |
|-------|--------|------|-----|
| `key_type_deprecated` | **1** | enum | старый тип ключа |
| `wa_provided_key_data` | **2** | bytes | данные ключа для ключей, предоставленных сервером |
| `e2ee_key_data` | **3** | message | данные ключа для сквозной (end-to-end) зашифрованной резервной копии |
| `backup_metadata` | **4** | `BD0` | см. ниже |
| `passkey_encryption_metadata` | **5** | message | путь passkey (`parsePasskeyEncryptionMetadata`) |
| `key_type_new` | **6** | enum | текущий тип ключа |

Типы ключей (`BdX`): `WA_PROVIDED` 0, `E2EE_DEPRECATED` 1, `E2EE_PASSWORD` 2, `E2EE_ENCRYPTION_KEY` 3, `E2EE_PASSKEY` 4.

Поля `BackupMetadata` (`BD0`) (выборка): `app_version` **1**, `device_model` **2**, `jid_suffix` **3**, `backup_version` **4**, `backup_export_file_size` **38**, `cleaned_db` **39**, `backup_encrypted_hash_salt` **40**, `backup_encrypted_hash` **41**, `identifier_type` **42**, `lid_suffix` **43**, `display_suffix` **44**, плюс около 30 булевых `*_migration_finished` (номера 5–35). При восстановлении `EncBackupUtils` сравнивает `jid_suffix` с зарегистрированным пользователем (`has-jid-user-mismatch`): резервная копия привязана к аккаунту, который её создал.

Раскладка шифра, KDF и MAC шифротекста здесь не прочитана (unknown).

### 7.3 Ключевой материал резервной копии

| Файл (в `files/`) | Содержимое | Свидетельство |
|--------------------|---------|----------|
| `encrypted_backup.key` | 32-байтовый корневой ключ сквозной зашифрованной резервной копии (`C29861Ep.A09`, длина проверяется == 32); записывается `A04(...)`, возможно оборачивается ключом инкапсуляции KeyStore (`failed to load or create KeyStore encapsulation key`) | found |
| `encrypted_backup.key_id` | идентификатор ключа | found |
| `password_data.key`, `passkey_data.key` | состояние для парольного и passkey-вариантов (данные passkey в формате JSON) | found |
| `vault_backup.key` | 32-байтовый vault-ключ, генерируется через `C00L.A0H(32)`, отказывается перезаписывать нечитаемый файл (`vault backup key present but could not be read`) | found |
| `prf_derived_root_key.key`, `secret_code.key` | корневой ключ, выведенный PRF для passkey, ключ secret-code | имя found, содержимое unknown |
| `backup_token`, `foa_backup_token` | файл токена (`CMc`, вариант `foa_` для аккаунта accounts-center) | found |

`AbstractC29801Ej` удаляет `encrypted_backup.key(_id)`, `password_data.key`, `passkey_data.key`, `vault_backup.key` вместе (сброс ключей).

### 7.4 Автоматическое резервное копирование Android и provider для миграции (found)

| Пункт | Значение |
|------|-------|
| `android:allowBackup` | `true`, `fullBackupOnly=true`, backup-агент `SystemBackupAgent` |
| `fullBackupContent` (`xml0003`) и `dataExtractionRules` (`xml0006`: cloud-backup и device-transfer) | исключают **каждый** домен (`root`, `file`, `database`, `sharedpref`, `external`, `device_*`). Платформа ничего не передаёт |
| `cross-platform-transfer platform="ios"` | объявлен с bundle id iOS; передача идёт через `OsMigrationAppDataService` (разрешение `android.permission.BACKUP`) |
| `MigrationContentProvider` | экспортирован, `readPermission com.whatsapp.permission.MIGRATION_CONTENT_PROVIDER` (protectionLevel `signature`), `grantUriPermissions=false`. URI: `msg_store`, `unencrypted_msg_store`, `wa_db`, `chat_setting_store`, `sticker_store`, `wallpaper`, `share_preferences`, `media`, `chat_lock_passcode`. `DirectMigrationContentProvider` использует то же разрешение. Назначение (передача родственному приложению того же подписанта) — inferred |

---

## 8. SharedPreferences

### 8.1 Фабрика

`C00S` (SharedPreferencesFactory, `A04(C00G, name)`): возвращает собственную реализацию над `<dataDir>/shared_prefs/<name>.xml` (файловая обёртка `C052308r`; классы `C052408s` / `RRP`), с откатом на системный `getSharedPreferences(name, 0)`, если каталог не может быть создан. Являются ли байты на диске стандартным Android XML, в коде не проверено (только расширение файла).

| Факт | Свидетельство |
|------|----------|
| Наборы имён со специальной обработкой в `AbstractC051008e` (`A02`, `A03`: feature-флаги реализации; `A00`, `A01`, `A04`: ограниченные наборы) | found; семантика флагов `C00G(boolean,boolean,boolean)` unknown |
| Набор `A05` (`multi_account_metadata`, `group_history_usage`, `hatch_group_agent`, `hatch_group_agent_debug`, `smb_token_lockout_cooldown`) не должен создаваться этой фабрикой: сообщение `Pref not allowed to instantiate using SharedPreferencesFactory, use MultiAccountSharedPreferencesFactory` | found |
| Основные имена файлов происходят из `AbstractC051108f`: `com.whatsapp_preferences` и `com.whatsapp_preferences_light` | found |
| `SharedPreferencesUsageRepository` (`C052508t`) записывает время загрузки для каждого файла настроек (`load`, `load2`), пропуская `ab-props`, `ab-props-back-up`, `ab-prechatd-props`, `ab-props-backup`, `dropped_wam_events`, `keystore` | found: телеметрия о самих настройках |
| `C09E` (устаревший god-класс "Me" и настроек) оборачивает `com.whatsapp_preferences_light` (`C1WL`, case 23); множество мелких обёрток (`C1DH`, `C56902Wq`, `C0G1`) — это представления того же файла | found |
| `com.whatsapp_preferences` по умолчанию — это обычный файл Android; `chatCounts` — отдельный файл (`RP5`) | found |

### 8.2 Файлы по областям (имена найдены в коде)

| Область | Файлы |
|------|-------|
| Основное | `com.whatsapp_preferences`, `com.whatsapp_preferences_light`, `startup_prefs`, `reg_prefs`, `register_phone_prefs`, `registration.verifyphone.VerifyPhoneNumber`, `registration.app.phonenumberentry.RegisterPhone`, `registration.app.verifyphone.VerifyPhoneNumber`, `multi_account_metadata`, `account_linking_prefs`, `fb_credentials_prefs`, `fb_linked_account`, `accounts_center_registration_prefs` |
| Флаги | `ab-props`, `ab-props-backup`, `ab-props-back-up`, `ab-prechatd-props`, `groupAbProps`, `network_resources_pref` |
| Крипто | `keystore`, `wacrypto`, `security_prefs`, `nc_prefs`, `chat_lock`, `migration_export`, `AccountDefenceLocalDataRepository_prefs` |
| Резервное копирование / синхронизация | `backup_prefs`, `chat_transfer_prefs`, `syncd_prefs`, `contact_sync_prefs`, `device_capabilities`, `companion_mode_prefs` |
| Функции | `username_prefs`, `meta_ai_prefs`, `bonsai_prefs`, `paa_prefs`, `status_prefs`, `newsletter_prefs`, `voip_prefs`, `route_selector_prefs`, `interop_ui`, `interop_badge_prefs`, `avatar_prefs`, `bloks`, `privacy_disclosure_store`, `user_notice_prefs`, `tos_gating_prefs` |
| Телеметрия | `critical_event_client_prefs`, `anr_shared_prefs`, `time_spent_prefs`, `dropped_wam_events`, `wam_prefs`, `chatCounts` |
| SDK сторонних производителей | `com.google.android.gms.appid`, `com.google.firebase.messaging`, `WebViewChromiumPrefs` (системный) |

### 8.3 Важные ключи (все имена ключей найдены в 2.26.41.6; значения не приводятся)

| Файл | Ключ | Тип / назначение |
|------|-----|-----------|
| `startup_prefs` | `registration_state` | int; предикаты `C06810Gk`: 0/1 начальное, 3, 4, 5, 8 (flash verify), 12, 15, 17 (email OTP), 20, 23 |
| | `startup_migrated_version` | int; цель **20** в 2.26.41.6, **21** в 2.27.2.2 (изменено в 2.27.2.2: `WaStartupSharedPreferences` сравнивает сохранённое значение с `0x15`; пишет в лог `upgrade from: N to: 21` и выполняет список миграций ниже цели) |
| | `push_name` | собственное отображаемое имя |
| | `force_db_check`, `force_wadb_check` | принуждает к проверке целостности msgstore / wa.db (сбрасывается `C0HS.BoJ`, `C12650bW.onCreate`) |
| | `pending_repair_db_name`, `pending_repair_db_file_id`, `pending_repair_corruption_type`, `pending_repair_attempt_count`, `pending_repair_request_id`, `pending_repair_timestamp`, `pending_repair_gate_suppressed` | очередь восстановления базы данных |
| | `privacy_fingerprint_enabled`, `night_mode`, `client_server_time_diff` (читается `C050708b`) | |
| `com.whatsapp_preferences_light` | `registration_jid`, `registration_lid`, `cc`, `ph`, `self_lid`, `registration_initialized_time`, `registration_success_time_ms`, `registration_wipe_info_timestamp`, `reg_attempts_verify_code` | идентичность данной установки (сбрасывается `RegistrationManager.A0I`) |
| | `adv_raw_id`, `adv_current_key_index`, `adv_timestamp_sec`, `phoneid_id`, `phoneid_timestamp` | состояние ADV / phone id |
| | `privacy_last_seen`, `privacy_profile_photo`, `privacy_status`, `privacy_online`, `read_receipts_enabled`, `privacy_token_batch_offset_sec` | настройки приватности (`C18260lS`, `C09E.A0S()`) |
| | `md_messaging_enabled`, `last_login_time`, `last_daily_cron`, `next_randomized_daily_cron`, `nct_salt` | флаг multi-device, учёт cron, соль tctoken ([WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md)) |
| `backup_prefs` | `gdrive_state`, `backup_provider`, `backup_encryption_method`, `encrypted_backup_fleet_migration_state`, `encrypted_backup_num_attempts_remaining`, `google_restore_result`, `msg_restore_timestamp`, `last_seen_app_version`, `device_backup_integration_enabled`, `blocking_restore_in_progress`, `cloud_api_type`, `restore_second_verification_needed` | состояние резервного копирования и восстановления (`C22090sX`) |
| `keystore` | `server_static_public`, `server_static_pq_public`, `client_static_keypair_pwd_enc`, `client_static_keypair_enc_success`, `can_user_android_key_store`, `remaining_auth_key_rotation_attempts` | статические ключи Noise ([WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md), [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md)); алгоритм расшифровки `client_static_keypair_pwd_enc` и сопоставление с Baileys `creds`: 5.1 |
| `wacrypto` | `signed_prekey_id_seed_migration_completed` | миграция семени id prekey Signal |
| `ohai_key_config` (имя настроек в `C53596Nzj`) | `public_key` и поля конфигурации ключа | ключ шлюза OHAI |
| `syncd_prefs` | `syncd_dirty`, `syncd_bootstrap_state`, `syncd_bootstrapped_mutations` (набор), `mutation_counter` | начальная загрузка синхронизации app-state |
| `companion_mode_prefs` | `previously_logged_out_from_primary` | состояние companion |
| `username_prefs` | `username_reservation_state`, `username_pin` | см. [WA_USERNAME.md](WA_USERNAME.md) |
| `route_selector_prefs` | `media_conn` | закэшированный маршрут медиа (список хостов и данные авторизации; [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md)) |
| `ab-props` | строковые ключи-числа (коды конфигурации), `ab_props:sys:last_refresh_time`, `ab_props:sys:config_hash`, `ab_props:sys:last_version`; `com.whatsapp_preferences` хранит `ab_props:hash_v2` | кэш AB-свойств; `ab-props-backup` — предыдущая копия |
| `chatCounts` | счётчики на чат, `thread_user_secret` (32 случайных байта, base64) | `WamThreadIdManager` вычисляет HMAC thread id с его помощью; `RP5.A0w` сохраняет его через сброс |

---

## 9. Файлы, кэши и структура медиа

### 9.1 Внутренний `files/` (found, если не отмечено иначе)

| Путь | Содержимое |
|------|---------|
| `me` | сериализованная в Java запись `Me` (`C9V.A01`, поля включают `cc`, `number`); `me.jpg` / `me_old.jpg` фото профиля |
| `rc2` | 160-битное случайное значение, зашифрованное AES/OFB, генерируется при первом использовании для двух строковых входов (`K49.A0v`, `C00L.A0G`; inferred: код страны и номер); назначение inferred (секрет регистрации). Удаляется runnable-объектами очистки `RunnableC29329CoG`, `RunnableC46625KYz` |
| `backup_token`, `foa_backup_token`, `encrypted_backup.key*`, `vault_backup.key` | раздел 7.3 |
| `invalid_numbers`, `login_failed`, `customTSValues`, `emoji` | небольшие файлы состояния (`IJU`, `C06850Go`); на устройстве 49.6 `customTSValues` и `emoji` отсутствовали (found; код называет их, создание файлов по требованию — inferred) |
| `statistics.json`, `network_statistics.json` | счётчики rx / tx (`C17B`, `C17J`; ключи `statistics`, `bytes`, `timestamp`, `rx_data`, `tx_data`) |
| `Logs/` | файлы логов (10.1) |
| `decompressed/libs.spo/` (+ `.superpack_version`) | библиотеки, распаковываемые во время работы `C0EE`; **исключены из любой очистки**. Число библиотек: 84 `.so` на устройстве 49.6 (равно поставляемому набору); APK 2.27.2.2 поставляет 89 (изменено в 2.27.2.2: +`libar-bundle6`, `libar-bundle7`, `libavif_utils_wa`, `libdgw-tigon-service`, `libmlock`, `libtranscription_executorch`; -`libwa_sandboxed_gifimage`). Равен ли `libs.spo` на устройстве 2.27.2.2 поставляемому набору — `unknown` |
| `mobileconfig/` | `mc_overrides.json`, `id_name_mapping.json` (`C053409d`) и хранилище конфигурации |
| `falco/`, `wam/` | телеметрические движки (10) |
| `Stickers/`, `Drafts/`, `GroupHistory/`, `Payment Backgrounds/`, `Wallpapers/`, `.trash/`, `biz_directory/`, `privacy_disclosure/<version>/`, `downloadable/`, `NetworkResource/`, `MNSResolverCache/`, `app_state/` | кэши функций (`C0I1`, `C58398QKk`, `C27574Bxe`, `MNSStreamRuntime`, `C06110Cn`) |

Другие приватные каталоги, именуемые через switch конфигурации хранилища (`AbstractC13030c9`): `lib-compressed`, `app_secure_shared`, `app_sigquit`, `modules`, `app_optsvc_analytics`, `app_overtheair`, `app_qpl`, `app_light_prefs`, `cache/secure_shared`, `files/secure_shared`, `app_minidumps`, `app_fb-forker-tmp`.

### 9.2 `cache/` (found)

| Каталог | Примечание |
|-----|------|
| `thumb_decoded_cache` | дисковый LRU, **52428800 байт (50 МиБ)** (`C33000EZy`) |
| `webp_static_cache`, `stickers_cache`, `avatar-temporary`, `interop_image_cache`, `tigon_http_client`, `ML_MODEL`, `hatch_space_images`, `meta_ai_thread_photo_uploads` | кэши изображений / сети / модели |
| `Profile Pictures/` | привязан к аккаунту (`C28025CFb.A01` возвращает каталог кэша; `QLH` строит `Profile Pictures`) |

#### 9.2a `cache/watls-sessions` — специфичный для WhatsApp кэш восстановления TLS 1.3-сессий (new, found; scoped to 2.26.34.4, device capture 2026-08-28)

Один файл; **само имя файла является ключом кэша**: base64 от `<sni>#<port>#<tls-cipher-suite>`. Наблюдаемый экземпляр: хост `media-*.cdn.whatsapp.net`, порт `443`, шифр `TLS_AES_128_GCM_SHA256` (TLS 1.3). "watls" = **WhatsApp TLS**.

Содержимое файла (JSON): `{"sni", "port", "cipher", "psks": ["<base64>"]}`; 2.27.2.2 также читает и пишет массив `certs` из объектов `{type, data}` (изменено в 2.27.2.2, found: в снимке 2.26.34.4 ключа `certs` нет). `psks[0]` декодируется во вложенный сериализованный в Java объект; единственное полностью квалифицированное имя класса, найденное в обследовании 2.26.34.4 — `com.whatsapp.net.WatCache$WsPsk` — подтверждает, что механизм — собственный код WhatsApp (`com.whatsapp.net.*`), а не общий код транспортной библиотеки Meta. (изменено в 2.26.49.6/2.27.2.2: класс PSK — `com.whatsapp.net.tls13.WtCachedPsk`, `serialVersionUID` 0x5084d15; строки `WatCache` в smali 2.27.2.2 не осталось; код кэша пишет в лог как `WtPersistentSessionCacheImpl/{readSession,putSession,removeSession,getCacheDir}`.)

Поля `WsPsk` (found, из встроенных строковых констант, 2.26.34.4): `sni`, `cipher`, `psk` (сырые секретные байты PSK), `certsIssuer`, `maxEarlyDataSize`, `ticketAgeAddend`, `ticketIssueTime`, `ticketLifetime`, `useTestTime` — набор полей `NewSessionTicket` из RFC 8446 §4.6.1. Поля `WtCachedPsk` (изменено в 2.27.2.2, found, список полей из smali): `sni`, `cipher`, `pskVal` (byte[]), `ticket` (byte[], новое), `certsID` (byte, заменяет `certsIssuer`), `maxEarlyDataSize`, `ticketAgeAdd`, `ticketIssuedTime`, `ticketLifetime`, `useTestTime`. Изменились ли имя файла на диске и раскладка содержимого — `unknown` (данных устройства 2.27.2.2 нет).

| Кэш | Область | Основа |
|---|---|---|
| `cache/watls-sessions` (`WatCache$WsPsk`) | только TLS-запросы к media-CDN WhatsApp | класс, специфичный для WhatsApp, `com.whatsapp.net` |
| `cache/tigon_http_client/mvfst_resumption_fizz`, `secure_tcp_resumption_fizz` | Tigon/QUIC (общий стек HTTP/QUIC Meta) | библиотека Fizz/mvfst, не специфична для WhatsApp |

На одном клиенте параллельно работают два независимых кэша восстановления TLS-сессий: собственное хранилище общего транспорта Meta Tigon/Fizz и этот специфичный для WhatsApp кэш для пути запросов к media-CDN. Ни одна более ранняя часть этого отчёта не описывала состояние восстановления TLS-сессий.

**Уровень**: found (снимок 2.26.34.4; имя класса и поля перечитаны в smali 2.27.2.2, см. выше) — схема "имя файла как ключ", JSON-обёртка, имя класса, имена полей, оба экземпляра кэша. Сырые секретные байты `psk` и полностью декодированный объект не переписывались (действующий ключевой материал); независимо не протестировано.

### 9.3 Вторичные аккаунты (found)

`getDir("account_switching")` (= `app_account_switching/`) хранит `active_account` (id активного каталога, `C00W`) и список аккаунтов (`C25160AsA`). Данные вторичного аккаунта находятся в `<dataDir>/accounts/<dirId>/{databases,files,cache}` (`C28025CFb`), а его медиа — в `<root>/accounts/<dirId>`; аккаунт по умолчанию использует обычные каталоги. `account_switcher.db` и настройки multi-account являются общими.

### 9.4 Внешний медиа-корень (found)

`<root>/Media/WhatsApp <Category>/` с категориями `Images`, `Video`, `Audio`, `Documents`, `Voice Notes`, `Video Notes`, `Animated Gifs`, `Stickers`, `Sticker Packs`, `Profile Photos`, `Backup Excluded Stickers` (`AbstractC26994Bml`), подкаталоги `Sent`, `Private`, `.Thumbs` (`*.prog.thumb.jpg`, `C0I1.A08`), `.Shared`, маркеры `.nomedia`. `message_media.file_path` хранит часть пути после корня.

---

## 10. Логи и телеметрия, хранимые на устройстве

### 10.1 Логи (found)

| Файл | Детали |
|------|--------|
| `files/Logs/whatsapp.log`, `whatsapp.tmp` | текстовый лог, заголовок `==== logfile version=2.26.41.6 level=4 ====`; ротация сжимает в `.gz` с датой (`Log.rotate`, `AbstractC28128CKx.A00`). `C24971Ap6` собирает `Logs` вместе с каталогом БД для экспорта в поддержку / bug-report |
| `app_minidumps/`, `<dir>/minidumps`, `crash_upload/` | дампы краша нативного кода и промежуточная область для загрузки (`C0FQ`, `JJ1`, `CKN`, `ExceptionsUploadService`) |
| `anr_report_<n>.dmp`, `anr_shared_prefs` | отчёты ANR (`C45432Jrw`) |
| `cache/qpl`, `app_qpl` | трассировки QuickPerformanceLogger |

### 10.2 Телеметрические движки

| Путь | Движок | Свидетельство |
|------|--------|----------|
| `files/wam/` | каталог среды выполнения WAM, передаваемый в `WAJContextInitWAMRuntime` (JNI) | `RunnableC29323CoA`; настройки `dropped_wam_events` и `wam_prefs` |
| `files/falco/` | логгер событий в `libffsingletonmerged.so` | нативные строки ниже |
| `files/mobileconfig/` | хранилище Mobile Config | `C053409d` |

Файл SQLite Falco `FFLogger.sql` (расположение inferred: Java создаёт `files/falco/`, имя файла — строка в нативной библиотеке): таблицы, присутствующие в строках нативной схемы (found): `event`, `buffer_event`, `upload` (`request_data`, `num_events`, `is_compressed`, `compression_method`), `claim` (`principal_subject_hash`, `claim`, `expires_at`), `collection_constraint`, `event_config` (`event_config_hash` UNIQUE, `event_name`, `sampling_rate`, `collection_constraint_ref`, `is_deidentified`), `checksum`, `amendment_outbox`, индекс `event_0` на `event(requested_latency)`; `batch` соединяется по `identities_hash`. (исправлено при обновлении до 2.27.2.2: `amendment_outbox` не является таблицей `FFLogger.sql`. Это строка отдельного хранилища outbox запросного потока bladerunner (`xplat/bladerunner/requeststream/outbox/SqliteAmendmentOutboxStore.cpp`, `rs_amendment_outbox`) в той же нативной библиотеке, и её нет в `FFLogger.sql` устройства 49.6; сохраняется ли это хранилище в файл — `unknown`. `FFLogger.sql` устройства 49.6 также имеет SQLite user_version 18, дополнительные столбцы `event`/`buffer_event` `device_timezone`, `device_utc_offset_sec`, `clock_offset_*` и индексы `event_1`, `event_2`. В 2.27.2.2 набор строк `CREATE`/`ALTER` в `libffsingletonmerged.so` (2 419 144 Б) идентичен 49.6, found.) `fflogger_health_counters.bin` хранит счётчики самоинструментирования (`mobile_health_counters`). Java-сторона только создаёт каталог.

#### 10.2a `files/lacrima/` — кэш экспериментальных флагов Lacrima (new, found; scoped to 2.26.34.4, device capture 2026-08-28)

Второй, гораздо меньший механизм экспериментальных флагов на устройстве по сравнению с `ab-props` (8.3), опирающийся на нативный код (`decompressed/libs.spo/liblacrimajni.so`, 191 КБ в снимке 2.26.34.4; 163 144 Б в `Libs/` 2.27.2.2, изменено в 2.27.2.2) и сопутствующие файлы верхнего уровня `lacrima_boot_count`, `lacrima_poison_flag`, `lacrima_divergence_count` (последние два видны как smali-литералы в 2.27.2.2, с вариантами `.tmp`; found). Файл пишется атомарно через `experiments.bin.tmp`, а при неудаче атомарного переименования — прямой записью. В 2.27.2.2 новая `libmlock.so` (42 048 Б, found) обеспечивает `MLockedFile.mlockBuffer/munlockBuffer`, а код откатывается к обычному отображённому файлу, если инициализация mlock не удалась ("закрепляет буфер в RAM" — inferred по именам).

`files/lacrima/experiments.bin` (59 Б) + `experiments.bin.lock` (0 Б, пустой). Байтовая раскладка (found, файл прочитан полностью, снимок 2.26.34.4). **Исправленное чтение (изменено в 2.27.2.2, found: читатель 2.27.2.2 проверяет magic `0x4c455850`, требует байт версии 1, читает `short` количество и `short` длины имён, типизированные значения и хвост CRC32, удаляя файл при "CRC mismatch"; захваченные байты точно укладываются в этот разбор):** прежнее чтение смещений 4-7 как little-endian u16 было неверным.

| Смещение | Байты | Значение |
|---|---|---|
| 0-3 | `"LEXP"` (ASCII) | magic (`0x4c455850`), предположительно "Lacrima EXPeriments" |
| 4 | `0x01` | версия формата = 1 (один байт) |
| 5-6 | `0x0002` (u16 BE) | количество записей = 2 |
| 7-8 | `0x0012` (u16 BE) | длина имени 18 |
| 9-26 | `"wa_lacrima_enabled"` | имя флага (18 Б ASCII) |
| 27 | `0x00` | байт типа значения (читатель поддерживает значения byte / short / int / long; тип `0` = 1-байтовое значение — inferred по этому файлу) |
| 28 | `0x00` | значение (ноль) |
| 29-30 | `0x0016` (u16 BE) | длина имени 22 |
| 31-52 | `"wa_lacrima_keep_legacy"` | имя флага (22 Б ASCII) |
| 53 | `0x00` | байт типа значения |
| 54 | `0x00` | значение (ноль) |
| 55-58 | `56 65 2f 5d` | хвост CRC32 (изменено в 2.27.2.2: контрольная сумма проверяется читателем; прежняя пометка "не декодированы" заменена; диапазон, покрываемый CRC, здесь не пересчитывался) |

Оба флага читаются как неустановленные/отключённые на захваченном аккаунте (все значения нулевые). Отличается от `ab-props` (8.3): здесь крохотный бинарный блоб с magic-тегом, индексированный по имени, с 2 записями, против тысяч строк с числовыми кодами там; общее именование или формат передачи данных между ними не подтверждены.

**Уровень**: found (файл прочитан полностью, 59 байт; раскладка сверена со smali 2.27.2.2). Unknown: значение каждого кода типа (наблюдался только тип `0`) и диапазон, покрываемый CRC.

### 10.3 Самоизмерение

wa.db `wa_storage_monitoring_data` / `_jobs` (размеры по таблицам и неиспользуемые байты по `db_name`) и статистика загрузки настроек (8.1) — это телеметрия, которую клиент хранит о собственном хранилище. Сам конвейер событий WAM здесь не рассматривается.

---

## 11. Что удаляется и когда

### 11.1 Операции

| Операция | Точка входа (2.26.41.6) | Эффект |
|-----------|-------------------|--------|
| Удаление аккаунта / сброс локальных данных | `C25007Aph.A0L`, затем `A02` (`removeDatabasesAndResetState`) | полная локальная очистка, 11.2 |
| Companion удалён | `C25007Aph.A0M` (`deleteCompanionCleanup`) | `ActivityManager.clearApplicationUserData()` (откат на `pm clear <package>`, откат на `A02`) |
| Повторная регистрация | `RegistrationManager.A06` (`reregister reason=`) | очищает настройки регистрации и `me`, 11.3 |
| Отмена регистрации с устройства | `RegistrationManager.A0F` | останавливает соединение с `should_unregister=true`, удаляет `me`, очищает состояние |
| Logout (основной аккаунт, с multi-account) | `LogoutManager` (`AccountLogoutMutation`, w:mex) | logout на сервере, аккаунт отмечается как разлогиненный; данные остаются, пока пользователь не удалит разлогиненный аккаунт (11.4). Удаляет ли первый шаг что-либо локально, не прослежено (unknown) |
| Удаление разлогиненного аккаунта | `LogoutManager.removeLoggedOutAccountWithCleanup` | удаляет запись аккаунта, затем `deleteDefaultAccountDirectories` или `deleteSecondaryAccountDirectories`, затем состояние резервного копирования GMS |

### 11.2 Удаление аккаунта (`C25007Aph.A02`, found)

| Цель | Действие |
|--------|--------|
| Хранилища в памяти, менеджеры функций | очищаются; `last_contact_full_sync` = -1 |
| Базы данных | удаление через каждый хелпер (`A0D`, `A0N`): msgstore через `C0HC` (`msgstore-manager/deletedb/result`), wa.db (`deleteaccountconfirm/wa-db-delete-incomplete` — ошибка, если файлы остались), commerce, `emojidictionary`, хранилище языковых пакетов, `MediaJobDataStore`, хранилища history-sync, каталог бизнеса (`files/biz_directory`) |
| `files/` | все записи, кроме `decompressed`; `Logs` сохраняется, если установлен флаг `z` (путь companion) |
| Внешний корень | `Backups/` удаляется и пересоздаётся пустым, файлы `Databases/` удаляются (`AbstractC28132CLd.A04`), только если состояние внешнего хранилища пригодно |
| `com.whatsapp_preferences` | `clear()`, затем `version` перезаписывается значением `2.26.41.6` |
| `backup_prefs` | `clear()`, но `last_seen_app_version` и `device_backup_integration_enabled` восстанавливаются |
| `chatCounts` | все ключи удаляются, кроме `thread_user_secret` (`RP5.A0A`) |
| Другие настройки | `avatar_prefs`, файлы регистрации и VerifyPhone, регистрация companion (`registration_device_id`, `companion_registration_state` = 0), несколько настроек функций |
| WebView | cookies и web storage удаляются, также для именованных профилей, если доступен multi-profile |

### 11.3 Повторная регистрация / отмена регистрации (found)

`RegistrationManager.A0I` удаляет `registration_jid`, `registration_lid`, `cc`, `ph` и `registration_wipe_info_timestamp`; `A0A` очищает настройки двух экранов регистрации; файл `me` удаляется (`rm-me`).

### 11.4 Диалог разлогиненных чатов (`FilesDeletionUtility`)

Удаляет внешний корень разлогиненного пользователя, `cacheDir`, каждую запись `filesDir` кроме `decompressed`, каталог файлов вторичного аккаунта, затем вызывает удаление в хелперах БД; неудачное удаление wa.db бросает исключение, и диалог сообщает об ошибке (`FilesDeletionUtility/deleteInternalFiles/wa-db-delete-incomplete`).

### 11.5 Удаление файлов multi-account (`AccountSwitchingFileManager.deleteDefaultAccountDirectories`)

Для аккаунта по умолчанию: `shared_prefs` удаляется, кроме разрешённого списка; `databases` удаляется, кроме `account_switcher.db` (и его вариантов с суффиксами); другие каталоги удаляются целиком.

---

## 12. Заметки о Baileys (сопоставление inferred)

Baileys хранит credentials и хранилище с ключами (`creds`, pre-key, session, sender-key, app-state-sync-key / -version, lid-mapping, device-list, tctoken). Концептуальные аналоги на Android (inferred; код их не связывает):

| Состояние Baileys | Хранилище на Android |
|---------------|-----------------|
| `session`, `pre-key`, signed pre-key | `axolotl.db` `sessions`, `prekeys`, `signed_prekeys` (+ `kyber_prekeys` на Android) |
| `sender-key`, `sender-key-memory` | `axolotl.db` `sender_keys`; распространение по устройствам в msgstore `group_participant_device` |
| ключ/версия синхронизации app-state | `sync.db` `crypto_info` (`key_data`, `epoch`), `collection_versions` (`lt_hash`) |
| маппинг lid | msgstore `jid_map` (+ `lid_display_name`) |
| список устройств | msgstore `user_device`, `user_device_info` |
| `tctoken` | wa.db `wa_trusted_contacts(_send)` |
| `creds.me`, registration id, ADV | `files/me`, настройки `adv_*`, строка `identities` |

У сессии Baileys нет аналога таблицы `message`; удаление её auth state — это аналог очистки из раздела 11 и требует новой привязки (link).

5.1 поднимает строки `noiseKey` / `signedIdentityKey` / `registrationId` / `signedPreKey` выше, а также миграцию `session` / `pre-key`, с уровня inferred до tested/found, с проверенным алгоритмом расшифровки и реальным тестом миграции — scoped to WhatsApp 2.26.36.1, not re-verified against 2.26.41.6.

---

## 13. Ошибки и подводные камни

| Симптом | Причина | Исправление / примечание |
|---------|-------|-----------|
| `msgstore/upgrade version 1 to N` никогда не появляется | msgstore `user_version` всегда равен 1 | читайте `props.msgtore_db_schema_version` для реального состояния схемы |
| msgstore "restored-db-not-indexed" / `RestoredIndexesPending` | БД восстановлена из резервной копии; индексы создаются лениво | ключи `props` `MessagesDBHelper_*`; выполнение завершается асинхронно |
| `still-corrupt-after-repair`, `delete-superseded-by-new-repair` | проверка целостности не пройдена (`C0HC.checkhealth`) | очередь в `startup_prefs` `pending_repair_*`; `force_db_check` |
| wa.db внезапно пуста после обновления | switch обновления удалил таблицы (версии 3–94) или изменился хэш схемы | wa.db восстанавливается с сервера и из адресной книги |
| `deleteaccountconfirm/completion-blocked/wa-db-files-remain` | файлы wa.db не удалось удалить | повторите; очистка прерывается с `Be5` |
| Восстановление отказывается принять резервную копию (`has-jid-user-mismatch`) | `BackupMetadata.jid_suffix` отличается от аккаунта | восстанавливайте с тем же номером |
| `backup-file-crypt15/prefix null` | файл пуст или не является crypt15 | проверьте разделённый префикс (7.2) |
| `vault backup key present but could not be read` | `vault_backup.key` нечитаем | код отказывается создавать замену, чтобы не перезаписать восстанавливаемый файл |
| `Pref not allowed to instantiate using SharedPreferencesFactory` | настройка, предназначенная только для multi-account, создана неправильной фабрикой | используйте `MultiAccountSharedPreferencesFactory` |
| Данные разлогиненного аккаунта остаются | logout не удаляет данные аккаунта (11.1) | удалите аккаунт явно |

---

## 14. Ключевые различия

| Не путать | Различие |
|----------------|-----------|
| `msgstore.db` против `wa.db` | сообщения, чаты и строки `jid` против контактов, списков блокировки, токенов доверенных контактов, кэшей бизнеса и integrity; id строк JID существуют только в msgstore, wa.db использует как ключ сырые строки JID |
| `jid._id` против сырого JID | столбцы `*_jid_row_id` — это id строк msgstore; таблицы `wa_*` используют `jid` TEXT |
| SQLite `user_version` против версии схемы | msgstore всегда 1; wa.db 95; схема — это хэш в `props` (msgstore) или тег (wa.db) |
| Автоматическое резервное копирование Android против резервной копии чата | auto-backup исключает всё; резервная копия чата — это собственный файл приложения `crypt15` во внешнем корне |
| Файл crypt15 против файлов ключей | шифротекст в `Backups/`; ключи в `files/*.key` (никогда в одной папке) |
| `com.whatsapp_preferences` против `_light` | обычные настройки Android (очищаются до ключа версии) против файла собственной реализации, используемого `C09E` (идентичность, приватность, флаги) |
| `ab-props` против `wa_props` | коды AB-экспериментов (настройки) против серверных свойств аккаунта (таблица wa.db) |
| Logout против удаления аккаунта | logout только отмечает аккаунт; удаление очищает БД, файлы, Backups, настройки (11) |
| Falco против WAM | Falco — это логгер событий SQLite в нативной библиотеке; `wam/` — это каталог среды выполнения WAM; оба — телеметрия |
| Файлы от сторонних модов | дополнительные базы данных, логи stanza или диагностика хуков не создаются оригинальным приложением и не охватываются этим отчётом |
---

## 15. Структура и жизненный цикл

```
[App start]
   │
   ▼
 SharedPreferencesFactory ── shared_prefs/<name>.xml
   │         startup_prefs: registration_state, startup_migrated_version (20; 21 in 2.27.2.2)
   ▼
 DB helpers open (WAL, requery SQLite, no cipher)
   ├─ msgstore.db   user_version 1 ── props.msgtore_db_schema_version (hash) ── CREATE IF NOT EXISTS
   ├─ wa.db         v95 ── upgrade switch (3..94) | onCreate ── wa_db_schema_version
   ├─ axolotl.db    v40 ── Signal sessions / prekeys / kyber / sender keys
   └─ sync.db       stepwise ALTER | reset on downgrade
   │
   ▼
 Runtime
   ├─ message in/out ──► message + satellites + receipt_* + message_add_on*
   ├─ media ───────────► message_media / thumbnails in DB; files under <root>/Media/WhatsApp <Cat>/
   ├─ contacts / tokens ► wa_contacts, wa_trusted_contacts(_send), wa_biz_integrity_signals
   └─ telemetry ───────► Logs/whatsapp.log, falco/, wam/, daily_metrics.db
   │
   ▼
 [Backup]  msgstore.db ──► Backups/msgstore.db.crypt15 (BackupPrefix + ciphertext)
             keys ───────► files/encrypted_backup.key, vault_backup.key
   │
   ▼
 [Logout / delete]
   logout ───► AccountLogoutMutation, account marked logged out (data kept)
   delete ───► DB helpers delete, files/ (except decompressed), Backups/, prefs cleared,
               chatCounts keeps thread_user_secret, backup_prefs keeps 2 keys
```

---

## 16. Не охвачено и неизвестно

| Тема | Статус |
|-------|--------|
| Атрибуция таблиц к БД для 306 + 422 классов таблиц, за пределами проверенных | размеры наборов found; соответствие каждого класса своей БД по графу DI не прослежено (inferred по FK и именам) |
| Типы столбцов, значения по умолчанию и NOT NULL для таблиц, построенных с помощью вспомогательных функций | декомпилятор опускает некоторые; перечислены только имена |
| Оставшиеся ~250 таблиц msgstore, оставшиеся таблицы wa.db и status.db | имена перечислены по семействам; столбцы не извлечены |
| Формат шифротекста crypt15, KDF, MAC; содержимое вложенных сообщений `BackupPrefix` | unknown |
| Стандартный формат XML на диске для собственной реализации настроек | не проверено |
| Полный список ключей каждого файла настроек (сотни ключей) | только файлы и ключи, названные в 8.3 |
| Значение флагов `C00G`, id типов add-on, значений `registration_state` | названы частично |
| Версии `sync.db`, `chatsettings.db`, `stickers.db`, `commerce.db`, `daily_metrics.db`, `location.db` | не определено |
| Назначение `files/rc2`, `files/key` | `rc2` inferred; `key` не определено |
| Удаляет ли сам logout основного устройства локальные данные | не прослежено |
| Поведение во время выполнения, размеры файлов, содержимое WAL | только статический анализ |

---

## 17. Дельта 2.27.2.2 и повторная проверка

Обновление относительно WhatsApp 2.27.2.2 (consumer; versionCode 270200200), только статически, вживую ничего не тестировалось. Источники: разделы повторной проверки research archive `Protocols/local-storage-{schema,prefs,cache,telemetry}` (2026-12-30), снимок структуры устройства 2.26.49.6 (только имена файлов/таблиц/столбцов) и прямые проверки smali/`strings` дерева apktool 2.27.2.2. Id классов в разделах 1-16 относятся к 2.26.41.6 и меняются в каждой сборке; они не разрешались заново. Заголовок отчёта остаётся на 2.26.41.6: таблицы, списки столбцов и id классов разделов 2-4 и 6-7 не перечитывались относительно 2.27.2.2, поэтому каждое затронутое утверждение несёт встроенную пометку. Корня данных 2.27.2.2 нет, поэтому счётчики, размеры и содержимое каталогов для этой сборки — `unknown`.

### 17.1 Изменено в 2.27.2.2 (или после 2.26.41.6)

| Элемент | Отчёт 2.26.41.6 | 2.27.2.2 / новее | Уровень |
|------|------------------|------------------|------|
| Цель `startup_migrated_version` | 20 | 21 (сравнение с `0x15` в `WaStartupSharedPreferences`) | found |
| Класс PSK возобновления TLS | `WatCache$WsPsk` (34.4) | `com.whatsapp.net.tls13.WtCachedPsk`; в JSON добавлен массив `certs` | found |
| Раскладка `experiments.bin` | u16 LE версия/количество, хвостовые байты не декодированы | байт версии, u16 BE количество и длины, хвост CRC32 | found |
| Размер `liblacrimajni.so` | 191 КБ (34.4) | 163 144 Б | found |
| Новая `libmlock.so` (42 048 Б) | отсутствует | обеспечивает `MLockedFile` для отображённого файла Lacrima | found; назначение inferred |
| Поставляемые нативные библиотеки | 79 (34.4) / 84 (49.6) | 89 | found |
| Штампы синхронизации часов Falco (`libffsingletonmerged.so`, 2 419 144 Б) | n/a | `clocksync.stamp.v2.{boot,tag}`, `stamp_hash_failed`, ссылки на `javax/crypto/Mac` и `SecretKeySpec` удалены; добавлены `meta.bootidentity.v1.{boot_id,boot_start,process_id,tag}`, `stamp_boot_identity_mismatch`, `stamp_boot_start_outside_tolerance`, `stamp_taken_near_boot`, `setClockSyncInBackground`; добавлены причины `edge_transport_*` `_cancelled`, `_network_changed`, `_not_ready`, `_request_refused`, `_retry_refused`, `_timed_out`. Подписывается ли по-прежнему тег штампа ключом — `unknown` | found (только строки); интерпретация unknown |
| Счётчики таблиц msgstore / прочих | 306 классов | 332 таблицы на устройстве 49.6 (+24, ни одной удалённой); `wa.db` 107, `status.db` 33, `axolotl.db` 17 | found (устройство 49.6) |
| `amendment_outbox` | указана как таблица `FFLogger.sql` | отдельное хранилище outbox, отсутствует в `FFLogger.sql` устройства 49.6 | found / сохранение unknown |
| Новые или изменённые файлы на устройстве 49.6 (не в обследовании 2.26.41.6) | n/a | `events.db`; записи `files/` `DATA_ServerControlledParametersManager.data.v1.com.whatsapp`, `SavedClientParameters.data.cs`, `dynamic_string_bundle.langpack`, `dynamic_string_bundle.adopted.langpack` (литералы `dynamic_string_bundle.langpack` есть в smali 2.27.2.2), `encrypted_backup.key`, `password_data.key` (сериализован в Java); второй аккаунт в `accounts/<id>/`; каталог данных `mobileconfig` с единственным поколением | found (устройство 49.6); раскладка 2.27.2.2 unknown |

### 17.2 Повторно проверено без изменений в 2.27.2.2

| Утверждение | Доказательство (2.27.2.2) | Уровень |
|-------|---------------------|------|
| `wa.db` версия 95, `status.db` версия 2, `axolotl.db` версия 40, `companion_devices.db` версия 27 | литералы версий и константы найдены в helper-ах БД | found |
| Открывающий msgstore код задаёт `PRAGMA synchronous=NORMAL` и `cache_size` из флага **20777** (`0x5129`); присутствует строка `enable-secure-delete/error/not-enabled` | smali helper-а msgstore | found |
| Размер `thumb_decoded_cache` 52428800 (50 МиБ) | константа `0x3200000` рядом с именем кэша | found |
| Имена post-quantum axolotl (`kyber_prekeys`, `next_kyber_prekey_id`, `last_resort_key`, `direct_distribution`, `message_base_key`, `sender_keys`, `signed_prekeys`) | smali-литералы | found |
| Таблицы msgstore `group_root_key_mapping`, `feature_key_store`, `message_quarantine`, `tee_chat_request_table`, `tee_message_info_table`; ключи props `msgtore_db_schema_version`, `MessagesDBHelper_*` | smali-литералы | found |
| Имена файлов резервных копий/ключей `encrypted_backup.key(_id)`, `password_data.key`, `vault_backup.key`, `prf_derived_root_key`, `secret_code.key`, `chat_transfer_settings.json`, `msgstore-increment-`; строки ошибок `has-jid-user-mismatch`, `backup-file-crypt15/prefix null` | smali-литералы | found |
| Ключи настроек `thread_user_secret`, `force_wadb_check`, `pending_repair_gate_suppressed`, `client_static_keypair_pwd_enc`, `signed_prekey_id_seed_migration_completed`, `previously_logged_out_from_primary`, `ohai_key_config`, `critical_event_client_prefs`, ключи `syncd_prefs`, поля `media_conn` в `route_selector_prefs` | smali-литералы (литералы ключей syncd и ToS перенесены в другие классы, поведение не изменилось) | found |
| Имена путей очистки `deleteaccountconfirm`, `FilesDeletionUtility`, `removeLoggedOutAccountWithCleanup`, `account_switching`; литерал заголовка лога `==== logfile version=` | smali-литералы | found |
| `sqlite_vec.db`, `wa_storage_monitoring_data` | smali-литералы | found |
| Falco `FFLogger.sql` / `fflogger_health_counters.bin` принадлежат `libffsingletonmerged.so`; набор таблиц FFLogger не изменился относительно 49.6 | нативные строки | found |
| Артефакты в стиле WAEnhancer (`wae_stanzas`, `com_waenhancer`, `Unobfuscator*`, `devtrace_logs`) отсутствуют в стоковом APK | отсутствие строк в smali и assets 2.27.2.2 (только отсутствие) | found |

### 17.3 Не проверялось повторно для 2.27.2.2

Списки столбцов разделов 3, 4 и 6; счётчики классов 306 / 422 / 88; номера полей `BackupPrefix` и `BackupMetadata` из 7.2 (у полей proto нет строковых литералов; diff proto 2.27.2.2 не показывает изменений резервного копирования); константа расшифровки `keystore.xml` `C0UI.A0X` из 5.1 (зависит от версии, протестирована только на 2.26.36.1); id классов очистки из раздела 11; размеры файлов, содержимое `libs.spo` и содержимое каталогов на установке 2.27.2.2.
