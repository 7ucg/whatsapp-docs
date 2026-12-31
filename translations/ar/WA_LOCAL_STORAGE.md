<!-- src-sha1: 030f7346d25d15c9a2e07bc5baa04567a7bc6ee4 -->
# WhatsApp التخزين المحلي — Full RE Report
**الإصدار:** 2.26.41.6 | **التاريخ:** 2026-10-23
**النطاق:** قواعد بيانات SQLite (الأسماء، الموقع، المحرك، نظام الإصدارات، إطار الجداول)، جداول وأعمدة مفتاحية في msgstore.db و wa.db، axolotl.db، sync.db وقواعد البيانات الأصغر، النسخ الاحتياطية crypt15 وملفات مفاتيح النسخ الاحتياطي، قواعد النسخ الاحتياطي التلقائي لأندرويد ومزود محتوى الترحيل، مصنع SharedPreferences وقائمة المفاتيح، تخطيط الملفات والتخزين المؤقت، ملفات السجلات والتيليمتري، ما تحذفه عمليات تسجيل الخروج / إلغاء التسجيل / إعادة التسجيل / حذف الحساب

---

## 1. ما يُخزَّن وأين

كل العبارات هي تحليل ثابت للـ APK المُفكَّك (decompiled) ومكتباته الأصلية المرفقة. لم تُقرأ أي بيانات جهاز. المستوى: **found** = مقروء في الكود أو البيان (manifest) أو السلاسل الأصلية؛ **inferred** = مُستنتَج من الكود؛ **unknown** = غير محسوم. الأسماء المشوَّشة (obfuscated) كما تعرضها JADX للإصدار 2.26.41.6 وتتغير مع كل بناء (build)؛ لم يُعَد حلّها للإصدار 2.27.2.2 (دلتا 2.27.2.2: القسم 17).

### 1.1 خريطة التخزين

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

| الموقع | المحتوى | ينجو من النسخ الاحتياطي التلقائي لأندرويد |
|----------|---------|------------------------------|
| `databases/` | كل ملفات SQLite | لا: كل مجال (domain) مستبعد (8.1) |
| `shared_prefs/` | الإعدادات، الأعلام (flags)، المفاتيح | لا |
| `files/`, `cache/` | ملفات المفاتيح، التخزين المؤقت، السجلات | لا |
| جذر خارجي `Backups/` | نسخة احتياطية مشفَّرة للمحادثات (crypt15) | غير منطبق: آلية نسخ احتياطي خاصة بها (7) |

### 1.2 حقائق المحرك (found)

| الحقيقة | الدليل |
|------|----------|
| SQLite هو بناء `io.requery.android.database.sqlite` المرفق، وليس بناء إطار العمل (framework) | الحزمة (package) موجودة في `java_src` |
| لا SQLCipher: لا `PRAGMA key`، ولا سلسلة `sqlcipher` في أي مكان ضمن `java_src` | بحث (grep)؛ ملفات قاعدة البيانات نص صِرف (plaintext) عند التخزين داخل صندوق عزل التطبيق (sandbox) |
| تفعيل WAL لكل الأدوات المساعِدة (helpers) المبنية على `AbstractC11350Yn` (`setWriteAheadLoggingEnabled(true)`) | `AbstractC11350Yn`؛ نقطة تفتيش (checkpoint) عبر `PRAGMA wal_checkpoint(FULL)` |
| يفتح msgstore بـ `PRAGMA synchronous=NORMAL`، و`cache_size` اختياري (العلم **20777**)، و`PRAGMA secure_delete=1` | `C06980Hc.onOpen`؛ يُسجَّل فشل تفعيل secure_delete كـ `db-integrity/enable-secure-delete/error/not-enabled` |
| `PRAGMA foreign_keys=ON` مضبوط لـ sync.db، وpaa.db، وdaily_metrics.db، وليس لـ msgstore.db | `AbstractC12530bK`، `AbstractC197088a3`، `AbstractC16650iN`؛ msgstore يتسلسل (cascades) عبر المحفزات (triggers) (2.3) |

---

## 2. قواعد بيانات SQLite

### 2.1 القائمة

أسماء الملفات هي قيم حرفية (literals) (`getDatabasePath(...)` / بناة الأدوات المساعِدة). عدد الجداول هو عدد أصناف (classes) تعريف الجدول في وحدة حقن التبعيات (DI module) التي تُغذّي الأداة المساعِدة (2.3).

| الملف | الأداة المساعِدة / الوحدة (2.26.41.6) | الإصدار / الترحيل | أصناف الجداول | الدور | المستوى |
|------|-----------------------------|---------------------|---------------|------|------|
| `msgstore.db` | `C06980Hc` (المصنع `C0HH`) | `user_version` في SQLite ثابت عند 1؛ بصمة المخطط (schema fingerprint) في `props` (2.4) | 306 (المصنع `C1S0`) | الرسائل، المحادثات، JIDs، الإيصالات، المكالمات، النشرات (newsletters)، النزاهة (integrity)، الذكاء الاصطناعي، TEE | found / إسناد السمات (attribution) مُستنتَج |
| `wa.db` | `C12650bW` | **95** (`creating contacts database version 95`؛ السلسلة الحرفية نفسها في 2.27.2.2) | 88 (مُنفِّذو `C8ZL`) | جهات الاتصال، قوائم الحظر، ملفات الأعمال التجارية، رموز جهات الاتصال الموثوقة، مؤشرات النزاهة | found |
| `axolotl.db` | `C44861sL`، الجداول `AbstractC11250Yd` | **40** (2.27.2.2: `0x28` في مساعدَي axolotl كليهما) | 15 (جهاز 49.6: 17، مع `pq_session_upgrade_device_state` الجديد، `stanza_sts`) | جلسات Signal، المفاتيح المسبقة (prekeys)، مفاتيح المُرسِل، طوابير stanza | found |
| `sync.db` | `AbstractC12530bK` (الأداة المساعِدة `X.1sK`) | ترحيلات `ALTER` تدريجية تصل إلى الإصدار 50 على الأقل؛ الرجوع لإصدار أقدم (downgrade) = إعادة تهيئة | 10 | مزامنة حالة التطبيق، مزامنة السجل التاريخي، رسائل الأقران | found، الإصدار غير معروف |
| `status.db` | `C41891nD` | **2** (`StatusDbHelper creating status database version 2`؛ السلسلة الحرفية نفسها في 2.27.2.2) | 29 (`AbstractC11620Zo`) | منشورات الحالة والتفاعلات معها | found |
| `backup.db` | `C44881sN` | **1** | `backups`, `backup_props` | محاسبة النسخ الاحتياطي؛ يحمل `backup_props` قيمة `wa_db_schema_version` | found |
| `chatsettings.db` | `C11200Xy("chatsettings.db")` | غير معروف | `settings` (مُستنتَج) | الكتم، التثبيت، النغمة، الخلفية، السمة لكل محادثة | الاسم found، الجدول مُستنتَج |
| `stickers.db` | الوحدة `AbstractC149676Ty` | غير معروف | 18 (تسجّل الوحدة أيضًا `offloaded_media*`، `backups`، `backup_props`) | حزم الملصقات | found |
| `offloaded-media.db` | `CMN` (مكوِّن النسخ الاحتياطي) | غير معروف | `offloaded_media`, `offloaded_media_staging` (إسناد مُستنتَج) | فهرس الوسائط المنقولة خارج الجهاز (offloaded) | found / مُستنتَج |
| `payments.db` | أداة مساعِدة مجهولة (anon) من `C1S0`، `AbstractC22520tH` | **5** | `contacts`, `methods`, `receipts`, `tmp_transactions` | وسائل الدفع | found |
| `commerce.db` | `C27743C3e` | غير معروف | غير معروف | بيانات التجارة (commerce)؛ لها نسخة احتياطية `commerce_backup.db` | الاسم found |
| `companion_devices.db` | `C48701zE` | **27** (2.27.2.2: الثابت `0x1b` ما زال موجودًا) | `devices` (+ أخرى) | الأجهزة المرتبطة كما تُرى من الجهاز الأساسي | found |
| `paa.db` | `ManagedAccountDbHelper` (`AbstractC197088a3`) | ترحيلات من V1 إلى V7 | `paa_connection`, `contact_metadata`, `group_metadata` | بيانات الحساب المُدار (حساب موافَق عليه من الوالدين) | found |
| `daily_metrics.db` | `AbstractC16650iN` | غير معروف | `poll_event_logging`, `poll_daily_participant`, `comments_event_logging`, `pnh_daily_event_logging`, `community_home_action_logging`, `snapl_payload` | عدَّادات أحداث يومية | found |
| `qp_payload.db`, `location.db`, `fa_events.db`, `media.db`, `account_switcher.db` | دوال جلب المسار (`C23985AVo`, `C33961Wh`) | غير معروف | غير معروف | الترقيات السريعة (quick promotions)، الموقع الحي، التحليلات الموحَّدة (federated)، مهام الوسائط (مُستنتَج)، قائمة الحسابات | الاسم found |
| `sqlite_vec.db` | `MessageEmbeddingsStore` | غير معروف | جداول متجهات (vector) (غير معروف) | تمثيلات رسائل متجهية (embeddings) على الجهاز؛ تظهر فقط عند التفعيل | found |
| `emojidictionary.db`, `hsmpacks.db`, `events.db` | `C8JP`, `C6UR` | غير معروف | غير معروف؛ يحتوي `events.db` على جهاز 49.6 على `event`, `event_invitee`, `event_invitee_list`, `event_invite_link_token`, `event_creator_push_name`, `cover_image_url`, `props` (found، جديد مقارنةً باستطلاع 2.26.41.6) | قاموس الإيموجي، حزم القوالب، الأحداث/الدعوات | الاسم found؛ سلسلة `events.db` الحرفية ما زالت في smali 2.27.2.2 |
| `wa-backup.db`, `msgstore.db-backup` | `CMN` / `C26042BNa`, `C0KE` | غير منطبق | غير منطبق | نسخ أمان محلية من wa.db / msgstore | found |
| `migration_prefetcher.db`, `migration_import_metadata.db`, `migration_export_metadata.db` | `C23985AVo` | غير معروف | غير معروف | حالة ترحيل المحادثات / ترحيل نظام التشغيل؛ يحذف `C28152CMi` ملف `migration_prefetcher.db` | الاسم found |
| `androidx.work.workdb` | WorkManager (`no_backup/`) | Room | قياسي | طابور المهام | مُستنتَج من أصناف Room (`room_master_table`) |

(تغيّر بعد 2.26.41.6: يُظهر سحب جهاز 2.26.49.6 عدد 332 جدول مستخدم في `msgstore.db`، أي +24 جديدة ولا شيء محذوف مقارنةً بتفريغ الـ306 جدولًا، و31 جدولًا موجودًا اكتسبت أعمدة، found؛ تشمل الأسماء الجديدة `ai_scheduled_task_info` و`call_spam_caller_state`، وكلاهما ما زال سلسلة smali حرفية في 2.27.2.2. أعداد جداول 2.27.2.2 هي `unknown`: لم يُقرأ أي جذر بيانات لـ2.27.2.2. أعداد أخرى في 49.6: `wa.db` 107، `status.db` 33، `daily_metrics.db` 12، `stickers.db` 13.)

### 2.2 أي قاعدة بيانات تحمل الجداول المذكورة في التقارير الأخرى

| الجدول | ملف قاعدة البيانات | صنف الجدول | الدليل | التقرير |
|-------|---------|-------------|----------|--------|
| `wa_trusted_contacts`, `wa_trusted_contacts_send` | `wa.db` | `C23627AHs`, `C23628AHt` (`C8ZL`) | تُعيد الأداة المساعِدة لـwa.db إنشاءها؛ تُقرأ المخازن عبر `C12810bn` التابعة لأداة wa.db | [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md) |
| `wa_biz_integrity_signals` | `wa.db` | `C53116Nmn` (`C8ZL`) | found | [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) 5.1 |
| `start_chat_trust_signals` | `wa.db` | `AI0` (`C8ZL`)، محفِّز (trigger) على `wa_contacts` | found | تقرير الحظر 5.2 |
| `integrity_chat_info` | `msgstore.db` | `C08970Ox`، المحفِّز `chat_bd_for_integrity_chat_info_trigger` على `chat` | found، الإسناد عبر مفتاح خارجي (FK) إلى `chat` | تقرير الحظر 5.3 |
| `meta_ai_memory` | **`wa.db`** | `C23621AHm` (`C8ZL`) | found؛ الأعمدة `memory_id`, `memory_content`, `bot_jid_row_id` | [WA_META_AI.md](WA_META_AI.md) |
| `bot_memory_metadata`, `bot_chat_info`, `ai_thread_info` | `msgstore.db` | `C08640Nq`, `C08610Nn`, `C0MO` | ضمن مجموعة الـ306 صنف | تقرير Meta AI |

`meta_ai_memory` موجود في `wa.db`، لا في `msgstore.db`: يُنفِّذ صنفه `C8ZL`، التي لا يتجول فيها (iterates) إلا أداة wa.db المساعِدة (`C12650bW.onCreate` مع `new C08050Lj("wa.db")`). يشير `bot_jid_row_id` إلى صف `jid` في msgstore، فالعمود إذن مرجع ناعم (soft reference) بين قاعدتي بيانات (مُستنتَج؛ لا يمكن وجود مفتاح خارجي عبر ملفات).

### 2.3 إطار الجداول (كيف تُعرَّف المخططات)

لا تُكتب الجداول كسلاسل SQL. كل جدول هو صنف يُنفِّذ `InterfaceC08060Lk` (في wa.db: الواجهة الفرعية `C8ZL`) مع ثلاث دوال ربط (hooks) (found):

| دالة الربط | الغرض |
|------|---------|
| `ASa(ctx, builder)` | يصرِّح الأعمدة: باني (builder) `C08080Lm`، `.A02` = الاسم، `.A00` = نوع `EnumC08100Lo` (`INTEGER`, `TEXT`, `REAL`, `BLOB`, `LONG`, ...)، أعلام للمفتاح الأساسي / not null / القيمة الافتراضية |
| `ASX(ctx, builder)` | يصرِّح الفهارس (`CRN`, `CRJ` = فهرس شرطي) |
| `ASc(builder)` | يصرِّح المحفِّزات (`CRg`, `CRf`) |

- 422 صنفًا تُنفِّذ `InterfaceC08060Lk` إضافةً إلى 88 صنفًا تُنفِّذ `C8ZL`. تُقدَّم عبر مجموعات DI؛ كل أداة مساعِدة تتجوَّل في مجموعتها (`C06980Hc.A03`, `C12650bW.onCreate`, `C44881sN`, `C41891nD`).
- الحذف المتسلسل (cascade) يتم عبر المحفِّزات لا المفاتيح الخارجية: يبني `AbstractC08210Lz.A01` العبارة `CREATE TRIGGER <parent>_bd_for_<child>_trigger BEFORE DELETE ON <parent> BEGIN DELETE FROM <child> WHERE ...; END` (found؛ مثال: تُحذف `message_add_on_reaction` عند حذف صفوف `message_add_on`).
- قوائم الأعمدة أدناه مُستخرَجة من `ASa` بالترتيب المُصرَّح. يحذف المُفكِّك (decompiler) بعض الأعمدة المبنية عبر دوال مساعِدة (أول عمود في بعض الجداول، القيم الافتراضية)؛ تلك مُعلَّمة بـ"(+ jid)" حيث يُثبت استعلام أو محفِّز وجود العمود. الأنواع مذكورة فقط حين يُصرِّح الكود بها.
- إسناد قاعدة البيانات لأصناف msgstore الـ306 يتم عبر مصنع DI `C1S0` (306 استدعاء `new`، تشمل `message`, `chat`, `jid`) وعبر محفِّزات المفتاح الخارجي إلى `chat` / `message` / `jid` (مُستنتَج). توجد جداول بأسماء متطابقة في وحدتين (`status`, `status_attribution`, `mms_thumbnail_metadata`, `quick_promotion_payload`: لكل من msgstore وstatus.db أو wa.db صنفه الخاص).

### 2.4 نظام الإصدارات والترحيلات

| قاعدة البيانات | الاستراتيجية (found) |
|----|------------------|
| `msgstore.db` | `onUpgrade` = `onCreate`؛ `setVersion(1)` دائمًا. الإصدار الحقيقي هو تجزئة (hash) محفوظة في جدول `props`: `msgtore_db_schema_version` و`msgtore_db_schema_indexes_version` = `Arrays.hashCode` فوق علامة (tag) حرفية `Consumer-<hex>` و`MessageSchemaConfig=1;isGlobalChatDbMigrated=<bool>[;includeNewsletterInteractionTable=true]` (`C06980Hc.A04`). تصريحي (declarative): الجداول والفهارس تُنشأ بـ`CREATE ... IF NOT EXISTS` من مجموعة الأصناف. مفاتيح `props` أخرى: `MessagesDBHelper_RestoredIndexesPending`, `MessagesDBHelper_CreateAsyncIndexesV2`, `..FailedAttempts` |
| `wa.db` | `onUpgrade` عبارة switch على الإصدار القديم من 3 إلى 94 تحذف في معظمها جداول تُعاد إنشاؤها لاحقًا؛ إصدار قديم غير معروف ينتقل إلى `onCreate`؛ الرجوع لإصدار أقدم = `onCreate`. يُكتب `wa_db_schema_version` بعلامة `ConsumerBeta-<hex>`. التفضيل (pref) `force_wadb_check` (في startup_prefs) يفرض إعادة الفحص. wa.db بيانات قابلة لإعادة البناء (جهات الاتصال، الرموز، المخابئ المؤقتة) |
| `axolotl.db` | مُرقَّم بالإصدار (40)؛ متغيرات DDL القديمة ظاهرة في `C44861sL` (مثلًا، `identities` اكتسب `recipient_type`, `next_kyber_prekey_id`, `account_encryption_attestation_type`؛ `sessions` اكتسب `recipient_account_id`, `recipient_account_type`, `session_type`, `session_scope`؛ `sender_keys` اكتسب `bucket_id`) |
| `sync.db` | `ALTER TABLE ... ADD` تدريجية (مثل `collection_versions.dirty_version`, `history_sync_companion.inline_payload`, `msg_history_sync.size_limit_bytes`)؛ الرجوع لإصدار أقدم أو إصدار غير معروف يستدعي `sync-db-helper/reset` الذي يعيد إنشاء الجداول، فتُعاد مزامنة حالة التطبيق (مُستنتَج) |
| `status.db` | الإصدار 2؛ صف `key_value_store` باسم `schema_version` |
| `paa.db` | `runMigrationV1`..`V7` (يضيف أعمدة مثل `age_experience`, `snooze_status`, `common_groups_count`) |
| النسخ الاحتياطية (`BD0`) | بيانات تعريف crypt15 الوصفية (metadata) لا تزال تحمل أعلام "اكتملت" لكل جدول (`message_main`, `receipt_user`, `jid_store`, ...)، أثر ترحيلات msgstore القديمة (7.2) |

---

## 3. msgstore.db: الجداول والأعمدة المفتاحية

### 3.1 عائلات الجداول (found، 306 صنف)

| العائلة | الجداول (أمثلة) |
|--------|-------------------|
| الهوية | `jid`, `jid_map`, `lid_chat_state`, `lid_display_name`, `jid_user_metadata`, `integrator_display_name` |
| المحادثة | `chat`, `chat_ephemeral`, `chat_encryption_classification`, `community_chat`, `broadcast_chat_details`, `thread_messages`, `thread_id`, `draft_message_reminder` |
| نواة الرسائل | `message`, `message_text`, `message_media`, `message_quoted*` (14)، `message_edit_info`, `message_revoked`, `message_forwarded`, `message_mentions`, `message_link`, `message_future`, `message_orphan`, `message_send_count`, `message_view_once_media`, `message_ephemeral*` |
| رسائل النظام | `message_system` + نحو 35 جدول تفاصيل `message_system_*` (مجموعة، تغيير رقم، تغيير LID، تغيير اسم مستخدم، تغيير جهاز، خصوصية، ...) |
| الإضافات (add-ons) | `message_add_on` و`message_add_on_reaction`, `_poll_vote`, `_poll_vote_selected_option`, `_keep_in_chat`, `_pin_in_chat`, `_question_response`, `_event_response`, `_receipt_device`, `_receipt_coex`, `_status_*` |
| الإيصالات | `receipt_user`, `receipt_device`, `receipt_coex`, `receipt_orphaned`, `played_self_receipt`, `optimised_delivery_info` |
| المجموعات | `group_participant_user`, `group_past_participant_user`, `group_participant_device`, `parent_group_participants`, `group_history_*`, `group_root_key_mapping`, `group_notification_version` |
| الأجهزة | `user_device`, `user_device_info`, `primary_device_version`, `agent_devices` |
| الوسائط | `media_hash_thumbnail`, `media_content`, `mms_metadata`, `mms_thumbnail_metadata`, `extended_media_data`, `message_media_map`, `message_streaming_sidecar`, `media_refs`, `message_thumbnail`, `audio_data`, `voice_data` |
| المكالمات | `call_log`, `call_log_participant_v2`, `joinable_call_log`, `missed_call_logs`, `bcall_session`, `call_link`, `scheduled_calls` |
| النشرات (newsletters) | `newsletter`, `newsletter_message`, `newsletter_message_reaction`, `newsletter_admin_profile`, `newsletter_subscribers`, `newsletter_pinned_message`, `newsletter_interaction` |
| استطلاعات / أحداث / تسميات | `message_poll`, `message_poll_option`, `poll_vote_*`, `event*`, `labels`, `labeled_jid`, `favorite`, `quick_replies*` |
| الدفعات / التجارة | `pay_transaction`, `payment_*`, `message_payment*`, `message_order`, `message_product`, `cart_item` |
| النزاهة / التقارير | `integrity_analysis_result`, `integrity_chat_info`, `integrity_input_feature`, `integrity_deleted_chat_*`, `message_quarantine`, `message_structure_analysis_result`, `reporting_info(_content)`, `scam_alert_events` |
| الذكاء الاصطناعي / TEE | `ai_thread_info`, `ai_rich_response_message_*`, `bot_*`, `agent_*`, `auth_agent_chat_metadata`, `tee_chat_request_table`, `tee_message_info_table`, `private_ai_*`, `embeddings_deletion_log` |

### 3.2 الهوية: jid وربط LID

| الجدول | الأعمدة (بالترتيب المُصرَّح) | ملاحظات |
|-------|--------------------------|-------|
| `jid` | `_id` (مفتاح أساسي تلقائي الزيادة)، `user`، `server`، `agent`، `device`، `type`، `raw_string` | فهرس فريد `jid_key_new_index` على (`user`,`server`,`agent`,`device`,`type`)، وفهرس فريد `jid_raw_string_index` على `raw_string`. تكتب `JidStore` (`C0W4`) قيمتي `jid.getType()` / `getRawString()`. كل جدول آخر يشير إلى JID عبر `*_jid_row_id` = `jid._id` |
| `jid_map` | `lid_row_id`, `jid_row_id`, `sort_id` | ربط صف LID بصف JID لرقم الهاتف (سطح ترحيل LID؛ محفِّز على `lid_row_id`) |
| `lid_chat_state` | `jid_row_id`, `is_pn_shared`, `pn_requested_ts`, `pnh_duplicate_lid_thread` (+ أعمدة ذات قيم افتراضية فقط) | حالة مشاركة رقم الهاتف لكل محادثة LID |
| `lid_display_name` | `lid_row_id`, `display_name`, `username` | اسم المستخدم المعروض لجهة اتصال LID، انظر [WA_USERNAME.md](WA_USERNAME.md) |

### 3.3 chat

`chat` (`C0OM`)، 57 عمودًا مُصرَّحًا. فهرس فريد `chat_account_jid_row_id_unique_index` على `account_jid_row_id`.

| المجموعة | الأعمدة |
|-------|---------|
| المفتاح | `_id`, `jid_row_id`, `account_jid_row_id` (الحساب المالك؛ جديد مع تعدد الحسابات / LID)، `chat_origin` |
| العرض | `subject`, `created_timestamp`, `hidden`, `archived`, `sort_timestamp`, `group_type`, `group_member_count`, `is_contact`, `chat_lock` |
| مؤشرات داخل `message` | `display_message_row_id`, `last_message_row_id`, `last_read_message_row_id`, `last_read_receipt_sent_message_row_id`, `last_important_message_row_id`, `change_number_notified_message_row_id`، بالإضافة إلى متغيرات `*_sort_id` و`last_message_reaction_row_id`, `last_seen_message_reaction_row_id` |
| عدَّادات غير المقروء | `unseen_message_count`, `unseen_important_message_count`, `unseen_missed_calls_count`, `unseen_row_count`, `unseen_message_reaction_count`, `unseen_comment_message_count`, `unseen_earliest_message_received_time` |
| العابر (ephemeral) | `ephemeral_expiration`, `ephemeral_setting_timestamp`, `ephemeral_displayed_exemptions`, `ephemeral_disappearing_messages_initiator`, `ephemeral_after_read_duration` |
| التشفير / السياسة | `plaintext_disabled`, `chat_encryption_state`, `limited_sharing`, `limited_sharing_setting_timestamp`, `growth_lock_level`, `growth_lock_expiration_ts`, `spam_detection`, `business_chat_state`, `participation_status`, `history_sync_progress`, `chat_props` |

### 3.4 message والجداول التابعة

`message` (`C09540Re`)، 24 عمودًا؛ فهرس فريد `message_key_index` على (`chat_row_id`,`from_me`,`key_id`,`sender_jid_row_id`).

| العمود | الاستخدام |
|--------|-----|
| `_id` | رقم الصف، يُشار إليه بـ`message_row_id` في كل مكان |
| `chat_row_id`, `sender_jid_row_id` | المحادثة، المُرسِل (`jid._id`) |
| `from_me`, `key_id` | جزء مفتاح الرسالة (رقم تعريف stanza) |
| `status`, `broadcast`, `recipient_count`, `participant_hash` | حالة التسليم وملخص توزيع المجموعة |
| `origination_flags`, `origin`, `view_mode`, `sort_id` | المصدر والترتيب |
| `timestamp`, `received_timestamp`, `receipt_server_timestamp`, `server_sts` | الأوقات |
| `message_type`, `text_data`, `translated_text` | النوع والنص الصِّرف (text يعيش في الصف نفسه) |
| `starred`, `view_replies_thread_id` | أعلام |
| `lookup_tables`, `message_add_on_flags` | أقنعة بتية (bitmasks) تحدد أي جداول تابعة تحمل صفوفًا (مُستنتَج من الأسماء والاستخدام) |

| التابع | الأعمدة المفتاحية |
|-----------|-------------|
| `message_text` | `message_row_id`, `description`, `page_title`, `url`, `font_style`, `text_color`, `background_color`, `preview_type`, `invite_link_group_type`, `counter_abuse_token`, `link_end_index` |
| `message_quoted` | `message_row_id`, `chat_row_id`, `parent_message_chat_row_id`, `from_me`, `sender_jid_row_id`, `key_id`, `timestamp`, `message_type`, `text_data`, `quoted_source`, `quoted_type` |
| `message_edit_info` | `message_row_id`, `original_key_id`, `edited_timestamp`, `sender_timestamp` |
| `message_revoked` | `message_row_id`, `revoked_key_id`, `admin_jid_row_id`, `revoke_timestamp` |
| `message_ephemeral` | `message_row_id`, `duration`, `expire_timestamp`, `keep_in_chat`, `ephemeral_trigger`, `ephemeral_initiated_by_me`, `after_read_duration` |
| `message_secret` | `message_row_id` (+ عمود السر، يحذفه المُفكِّك): سر لكل رسالة لتشفير الإضافات (مُستنتَج) |
| `message_future` | `message_row_id`, `version`, `data`, `future_message_type`, `future_proof_stanza`, `edit_version`, `message_stanza_data` (رسالة غير مدعومة محفوظة لاحقًا) |
| `message_orphan` | `chat_row_id`, `from_me`, `key_id`, `sender_jid_row_id`, `parent_*`, `orphan_message_data`, `orphan_message_type`, `orphan_message_reason` (ابن وصل قبل أبيه) |
| `message_quarantine` | `message_row_id`, `chat_row_id`, `timestamp`, `original_protobuf`, `serialized_stanza`, `protobuf_type` |
| `reporting_info` | `message_row_id`, `reporting_tag`, `stanza_id`, `send_timestamp`, `receive_timestamp`, `stanza_id_text`, `receive_flow`, `is_message_add_on` (انظر [WA_REPORTING.md](WA_REPORTING.md)) |
| `message_send_count` | `message_row_id`, `send_count` |

### 3.5 الإيصالات، التفاعلات، الإضافات

| الجدول | الأعمدة | ملاحظات |
|-------|---------|-------|
| `receipt_user` | `_id`, `message_row_id`, `receipt_user_jid_row_id`, `receipt_timestamp`, `read_timestamp`, `played_timestamp` | لكل مستلم (فردي وجماعي) |
| `receipt_device` | `_id`, `message_row_id`, `receipt_device_jid_row_id`, `receipt_device_timestamp`, `primary_device_version` | لكل جهاز مستلم |
| `receipt_orphaned` | `_id`, `chat_row_id`, `from_me`, `key_id`, `receipt_device_jid_row_id`, `receipt_recipient_jid_row_id`, `status`, `timestamp` | إيصال وصل قبل رسالته |
| `message_add_on` | `_id`, `chat_row_id`, `from_me`, `key_id`, `sender_jid_row_id`, `parent_message_row_id`, `timestamp`, `status`, `message_add_on_type`, `received_timestamp`, `expiry_duration_in_secs`, `server_timestamp`, `expiry_timestamp`, `expiry_type` | صف واحد لكل تفاعل / تصويت / تثبيت / احتفاظ؛ المفتاح الفريد هو (`chat_row_id`,`key_id`,`from_me`) في استعلام البحث |
| `message_add_on_reaction` | `message_add_on_row_id` (مفتاح أساسي)، `reaction`، `sender_timestamp` | فهرس جزئي `message_add_on_reaction_empty_reaction_index` على `reaction = ''` (السلسلة الفارغة = تفاعل محذوف، مُستنتَج) |
| `message_poll` | `message_row_id`, `enc_key`, `selectable_options_count`, `invalid_state`, `poll_logging_id`, `poll_type`, `correct_option_id`, `content_type`, `hide_participant_names`, `end_time`, `allow_add_option` | |

`C09010Pb.A00` هو مجموعة أعمدة الإضافة (add-on)؛ يختار `AbstractC41651mo.A01` مجموعة الأعمدة بحسب رقم تعريف نوع الإضافة: 56 = تفاعل (`C0PV`)، 67 = تصويت استطلاع (`C0PT`)، وأرقام أخرى 68، 74، 79، 86، 93، 121، 122، 125 (found: عبارة switch؛ لم تُتعقَّب دلالتها).

### 3.6 المجموعات والمشاركون

| الجدول | الأعمدة |
|-------|---------|
| `group_participant_user` | `_id`, `group_jid_row_id`, `user_jid_row_id`, `rank`, `pending`, `add_timestamp`, `label`, `join_method`, `group_history_send_state` |
| `group_past_participant_user` | `_id`, `group_jid_row_id`, `user_jid_row_id`, `is_leave`, `timestamp` |
| `group_participant_device` | `_id`, `group_participant_row_id`, `device_jid_row_id`, `sent_sender_key`, `sent_add_on_sender_key`, `sent_sender_key_bucket` (حالة توزيع مفتاح المُرسِل لكل جهاز) |
| `group_root_key_mapping` | `_id`, `group_jid_row_id`, `key_id`, `is_current` |
| `feature_key_store` | `_id`, `key_id`, `key_jid`, `key`, `key_type`, `creation_timestamp`, `expiry_timestamp` |

إعدادات المجموعة (المشرف فقط، الإعلانات، العابر، موافقة العضوية، مفاتيح السجل التاريخي) موجودة في **wa.db** تحت `wa_group_admin_settings`، لا هنا (4.3). السجل التاريخي للمجموعة: [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md).

### 3.7 الأجهزة

| الجدول | الأعمدة |
|-------|---------|
| `user_device` | `_id`, `user_jid_row_id`, `device_jid_row_id`, `key_index` |
| `user_device_info` | `user_jid_row_id`, `raw_id`, `timestamp`, `expected_timestamp`, `expected_ts_last_device_job_ts`, `expected_timestamp_update_ts`, `account_encryption_type` (حالة ADV لكل مستخدم) |

### 3.8 الوسائط، الصور المصغَّرة، sidecar

| الجدول | الأعمدة | ملاحظة |
|-------|---------|------|
| `message_media` | `message_row_id`, `chat_row_id`, `file_path`, `file_size`, `file_length`, `mime_type`, `media_name`, `media_key`, `media_key_timestamp`, `e2ee_media_key`, `file_hash`, `enc_file_hash`, `partial_media_hash`, `partial_media_enc_hash`, `original_file_hash`, `direct_path`, `message_url`, `metadata_url`, `media_duration`, `width`, `height`, `transferred`, `transcoded`, `is_offloaded`, `media_job_uuid`, `media_upload_handle`, `has_streaming_sidecar`, `media_caption`, `media_source_type`, `suspicious_content` | 55 عمودًا مُصرَّحًا؛ يُخزَّن `file_path` نسبيًا إلى جذر الوسائط (يحذف `C0KE.A0A` بادئة الجذر، found). حقول الرفع / التنزيل: [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md) |
| `message_thumbnail` | `message_row_id`, `thumbnail` | بايتات الصورة المصغَّرة داخل قاعدة البيانات |
| `message_streaming_sidecar` | `message_row_id`, `sidecar`, `chunk_lengths`, `timestamp` | بيانات sidecar البَثِّي (بيانات MAC للأجزاء لأجل التشغيل التدريجي) داخل قاعدة البيانات، لا كملف |
| `media_hash_thumbnail` | `media_hash`, `thumbnail` | صورة مصغَّرة مفتاحها تجزئة المحتوى |
| `media_refs` | `_id`, `path`, `ref_count` | عداد مرجعية لكل مسار ملف |
| `mms_thumbnail_metadata` | `message_row_id`, `direct_path`, `media_key`, `media_key_timestamp`, `enc_thumb_hash`, `thumb_hash`, `thumb_width`, `thumb_height`, `transferred`, `micro_thumbnail`, `insert_timestamp`, `handle` | |
| `extended_media_data` | `row_id`, `type`, `external_url`, `direct_path`, `preview_path`, `file_path`, `file_hash`, `media_key`, `enc_file_hash`, `mime_type`, `display_type` | |
| `offloaded_media` (offloaded-media.db) | `file_path`, `content_hash`, `file_size`, `media_source`, `media_state`, `is_offloadable`, `latest_reference_timestamp`, `refetch_timestamp`, `file_key` | |

### 3.9 المكالمات

| الجدول | الأعمدة |
|-------|---------|
| `call_log` | `_id`, `jid_row_id`, `from_me`, `call_id`, `transaction_id`, `timestamp`, `video_call`, `duration`, `call_result`, `is_dnd_mode_on`, `bytes_transferred`, `group_jid_row_id`, `is_joinable_group_call`, `call_creator_device_jid_row_id`, `call_random_id`, `call_link_row_id`, `call_type`, `offer_silence_reason`, `scheduled_id`, `telecom_uuid`, `terminated_by_device_switch` |
| `call_log_participant_v2` | `_id`, `call_log_row_id`, `jid_row_id`, `call_result` |

إشارات المكالمات (call signaling): [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md). جداول النشرات (`newsletter`, `newsletter_message`، بـ45 و17 عمودًا) مذكورة في 3.1 فقط.

### 3.10 العروض (views) وجداول النزاهة / الذكاء الاصطناعي

عروض مُنشأة في `C06980Hc.A0C` (found): `available_message_view`, `deleted_messages_view`, `deleted_messages_ids_view`, `chat_view` (نسختان، يُختار بينهما بحسب `isGlobalChatDbMigrated`).

| الجدول | الأعمدة |
|-------|---------|
| `integrity_chat_info` | `chat_row_id` (مفتاح أساسي)، `is_reach_out`، `is_eligible_for_link_friction_banner` |
| `integrity_analysis_result` | `chat_row_id`, `last_message_row_id`, `result`, `timestamp`, `animation_played`, `trusted_timestamp`, `view_timestamp`, `holdout_group`, `experiment_group`, `chatting_untrusted_timestamp`, `replied_timestamp`, `block_logged_timestamp`, `trust_logged_timestamp`, `report_logged_timestamp` |
| `integrity_input_feature` | `chat_row_id`, `sender_reputation`, `country_mismatch`, `fetched_timestamp` |
| `tee_chat_request_table` | `message_row_id`, `chat_request_type`, `anchor_message_row_id`, `node_token`, `extra_data` |
| `tee_message_info_table` | `message_row_id`, `message_interaction_type`, `message_outgoing_status`, `message_source`, `message_replay_metadata` |
| `ai_thread_info` | `thread_id_row_id`, `title`, `creation_ts`, `variant`, `last_thread_messages_row_id`, `last_message_timestamp`, `title_source`, `unseen_message_count`, `origin_chat_row_id`, `selected_mode`, `selected_modes` |
| `bot_chat_info` | `chat_row_id`, `welcome_request_message_sent`, `bot_metrics_thread_origin` |
| `bot_memory_metadata` | `_id`, `message_row_id`, `memory_annotated_user_message_key_id`, `memory`, `memory_id`, `added`, `bot_jid_row_id` |

---

## 4. wa.db: جهات الاتصال، قوائم الحظر، بيانات الثقة

### 4.1 العائلات (found، 88 صنفًا)

| العائلة | الجداول |
|--------|--------|
| جهات الاتصال | `wa_contacts`, `wa_contact_details`, `wa_contacts_created_within_wa`, `wa_contacts_pending_operations`, `wa_contact_refresh_pending`, `wa_contact_refresh_patch_log`, `wa_contact_storage_usage`, `wa_address_book`, `wa_org_contacts`, `wa_orgs`, `system_contacts_version_table` |
| قوائم الحظر / السماح | `wa_block_list`, `wa_block_list_interop`, `wa_last_seen_block_list`, `wa_profile_photo_block_list`, `wa_about_block_list`, `wa_pix_block_list`, `wa_cover_photo_block_list`, `wa_status_view_allow_list`, `wa_status_view_black_list`, `wa_group_add_allow_list`, `wa_group_add_black_list`, `wa_stickers_allow_list`, `wa_profile_links_deny_list` |
| الأعمال التجارية | `wa_biz_profiles` + 12 جدولًا من تفاصيل `wa_biz_profiles_*` / `wa_biz_*`، `wa_vnames`, `wa_vnames_localized` |
| المجموعات | `wa_group_admin_settings`, `wa_group_descriptions`, `group_membership_approval_requests`, `non_admin_group_membership_approval_requests`, `group_membership_count`, `group_membership_form_questions`, `group_relationship`, `subgroup_info`, `community_settings`, `member_suggested_groups_v2`, `group_suspension_appeal`, `group_non_wa_invites` |
| الثقة / النزاهة | `wa_trusted_contacts`, `wa_trusted_contacts_send`, `wa_biz_integrity_signals`, `wa_biz_integrity_chat_settings`, `start_chat_trust_signals`, `wa_contact_server_signals` |
| الإعدادات | `wa_props`, `wa_newsletter_props`, `wa_coex_properties`, `wa_ml_models`, `wa_last_entry_point`, `wa_logging_entry_point` |
| الذكاء الاصطناعي / البوتات | `meta_ai_memory`, `wa_bot_profiles`, `wa_bot_commands`, `wa_subscriptions` |
| أخرى | `status_ranking(_global)`, `wa_chat_ranking_scores`, `wa_storage_monitoring_data/_jobs`, `inbound_/outbound_connection_requests`, `dismissed_*`, `quick_promotion_payload` |

### 4.2 wa_contacts

36 عمودًا (`Nn5`)، المفتاح هو `jid` (TEXT، سلسلة JID الخام؛ JID لرقم هاتف أو JID بـ`@lid`، لا رقم صف `jid`):

`jid`, `is_whatsapp_user`, `status`, `status_timestamp`, `number`, `raw_contact_id`, `display_name`, `phone_type`, `phone_label`, `photo_ts`, `thumb_ts`, `photo_id_timestamp`, `given_name`, `family_name`, `wa_name`, `sort_name`, `nickname`, `company`, `title`, `status_autodownload_disabled`, `keep_timestamp`, `is_spam_reported`, `is_sidelist_synced`, `is_business_synced`, `disappearing_mode_duration`, `disappearing_mode_timestamp`, `disappearing_mode_support_disabled`, `history_sync_initial_phash`, `is_starred`, `is_wa_created_contact`, `sync_policy`, `status_emoji`, `is_contact_synced`, `is_reachable`, `external_user_state`, `fts_dirty_version`.

`wa_name` هو اسم الدفع (push name) الذي ضبطته جهة الاتصال؛ `display_name` / `given_name` يأتيان من دفتر العناوين. تستخدم عدة جداول تابعة محفِّزات `BEFORE DELETE ON wa_contacts` (مثل `start_chat_trust_signals_contact_delete`, `contact_bd_for_business_integrity_signals`).

### 4.3 جداول wa.db أخرى

| الجدول | الأعمدة |
|-------|---------|
| `wa_trusted_contacts` | (+ `jid`)، `incoming_tc_token` نوع BLOB، `incoming_tc_token_timestamp` نوع LONG. انظر [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md) |
| `wa_trusted_contacts_send` | (+ `jid`)، `sent_tc_token_timestamp` نوع LONG، `real_issue_timestamp` نوع LONG |
| `wa_biz_integrity_signals` | 17 عمودًا: `_id`, `jid`, `dhash`, `fb_linked_page_number_of_likes`, `ig_linked_page_number_of_followers`, `is_suspicious`, `join_date_ms`, `is_banned`, `phone_country_code`, `trust_tier`, `is_meta_verified`, `mv_friction_eligibility`, `integrity_tags`, `chat_row_id`, `last_sync_ts`, `hide_safety_tools_for_business`, `fmx_business_holdout_group`. الدلالة الكاملة في تقرير الحظر 5.1 |
| `start_chat_trust_signals` | (+ `jid`)، `is_sender_suspicious`، `is_sender_new_account`، `created_ts` نوع REAL |
| `meta_ai_memory` | `memory_id` نوع TEXT، `memory_content` نوع TEXT، `bot_jid_row_id` نوع INTEGER؛ فهرس `meta_ai_memory_memory_content_index` على `memory_content` |
| `wa_contact_server_signals` | `chat_jid`, `signal_type`, `value`, `update_ts` |
| `wa_group_admin_settings` | `jid`, `restrict_mode`, `announcement_group`, `no_frequently_forwarded`, `ephemeral_duration`, `creator_jid`, `is_suspended`, `group_state`, `require_membership_approval`, `member_add_mode`, `addressing_mode`, `history_enabled`, `group_history_toggle_mode`, `share_group_history_setting_mode`, `earliest_group_history_message_timestamp_ms`, `allow_member_labels`، ... (31 عمودًا) |
| `wa_storage_monitoring_data` | `db_name`, `table_name`, `table_size_bytes`, `index_size_bytes`, `table_unused_bytes`, `index_unused_bytes` (يقيس العميل أحجام جداوله الخاصة؛ انظر 10.3) |

---

## 5. axolotl.db (حالة Signal)

DDL الحالي (أحدث المتغيرات في `C44861sL`، الجداول مسجَّلة عبر `AbstractC11250Yd`؛ found). المادة المفتاحية (key material) مُخزَّنة كأعمدة `record` من نوع BLOB؛ لم تُوثَّق أي بايتات مفاتيح هنا.

| الجدول | الأعمدة | الدور |
|-------|---------|------|
| `identities` | `_id`, `recipient_id`, `recipient_type`, `device_id`, `registration_id`, `public_key`, `private_key`, `next_prekey_id`, `next_kyber_prekey_id`, `timestamp`, `account_encryption_attestation_type`, `mark_as_verified`, `mark_as_verified_action_seq`, ... | صف الهوية الخاصة والهويات البعيدة (`recipient_type` يفصل بين حسابات الهاتف وحسابات LID) |
| `sessions` | `_id`, `device_id`, `record`, `timestamp`, `recipient_account_id`, `recipient_account_type`, `session_type`, `session_scope` | جلسات Double Ratchet |
| `prekeys` | `_id`, `prekey_id` فريد، `sent_to_server`, `record`, `direct_distribution`, `upload_timestamp`, `key_type` | مفاتيح مسبقة أحادية الاستخدام |
| `signed_prekeys` | `_id`, `prekey_id` فريد، `timestamp`, `record`, `key_type` | |
| `kyber_prekeys` | `_id`, `prekey_id` فريد، `sent_to_server`, `record`, `direct_distribution`, `upload_timestamp`, `last_resort_key` | مفاتيح مسبقة ما بعد-كمومية (post-quantum) |
| `prekey_uploads` | `_id`, `upload_timestamp`, `key_type` | |
| `sender_keys` | `_id`, `group_id`, `device_id`, `record`, `timestamp`, `sender_account_id`, `sender_account_type`, `bucket_id` | مفاتيح مُرسِل المجموعة |
| `message_base_key` | `_id`, `msg_key_remote_jid`, `msg_key_from_me`, `msg_key_id`, `recipient_id`, `recipient_type`, `device_id`, `last_alice_base_key`, `timestamp` | |
| `chat_stanza_queue`, `e2ee_stanza_queue`, `unordered_stanza_queue`, `preacks`, `stanza_sts` | `stanza_id`, `stanza_key` فريد، `stanza_class`, `chat_jid`, `sender_jid`, `stanza_payload`, ... | ثبات (persistence) الـstanzas الواردة قبل فك التشفير |
| `fast_ratchet_sender_keys`, `pq_session_upgrade_device_state` (2.27.2.2: الاسمان موجودان كسلاسل smali حرفية؛ موجودان في `axolotl.db` على جهاز 49.6) | الأعمدة لم تُقرأ | حالة ما بعد الكم / fast-ratchet (الأسماء found؛ الدور inferred من الأسماء) |

طبقة جافا لمخزن Signal هي كود على نمط `signal_protocol_store` فوق هذه الجداول. تفضيلات التشفير على مستوى الحساب تعيش في `keystore.xml` و`wacrypto.xml` (8.3)، لا هنا. انظر 5.1 لخوارزمية فك تشفير `keystore.xml` وترحيل مُختبَر (tested) لصفوف هذا الجدول إلى حالة مصادقة (auth state) على نمط Baileys.

#### 5.1 فك تشفير noiseKey في keystore.xml وترحيل axolotl.db -> حالة Baileys `creds` (tested؛ محصور بـWhatsApp 2.26.36.1، اختبار مباشر (live-tested) بتاريخ 2026-09-16)

يُغلق الفجوة بين المفاتيح المذكورة found-فقط في 8.3 لـ`keystore.xml` وبين مخطط هذا القسم found-فقط: خوارزمية فك التشفير الكاملة بالإضافة إلى ترحيل مباشر على مستوى الحقول إلى حالة مصادقة على نمط Baileys، مُختبَر من البداية إلى النهاية على جذر بيانات حساب مسجَّل حقيقي (ملفات ثابتة فُكَّت وأُعيد تشغيلها محليًا، لا اعتراض (interception) لحركة البيانات).

**نوعان لتخزين `client_static_keypair_*`** (found):

| مفتاح التفضيل (`keystore.xml`) | الصنف الحامل | الحماية | قابل لفك التشفير دون اتصال (offline) |
|---|---|---|---|
| `client_static_keypair_enc` (نوع المصفوفة `0`) | `C40291k6` | AES/GCM، المفتاح من AndroidKeyStore (`aes_auth_key`، مرتبط بـTEE) | لا، يحتاج استخراجًا على الجهاز |
| `client_static_keypair_pwd_enc` (نوع المصفوفة `2`) | `C18270m9` (رقم تعريف DI 6159)، يُحلَّل عبر `C18240m6` -> `C18260m8` | مبني على كلمة سر (PBKDF2 + AES-OFB) | نعم |

`can_user_android_key_store=false` يختار النوع `2` (المتغير القائم على كلمة السر)؛ وهذا هو المتغير الذي يسمِّيه 8.3 سابقًا بالمفتاح فقط دون الخوارزمية.

**تنسيق مصفوفة النوع-2** `[2, ciphertext, iv, salt, suffix]` (حقول `C18260m8`، found):

| الفهرس | الحقل (`C18260m8`) | المحتوى | الطول |
|---|---|---|---|
| **0** | `A00` | الإصدار = 2 | - |
| **1** | `A02` | النص المشفَّر | 64 بايت |
| **2** | `A03` | IV (نمط OFB) | 16 بايت |
| **3** | `A04` | ملح (salt) PBKDF2 | 4 بايت |
| **4** | `A01` | لاحقة كلمة السر، تُحفظ كسلسلة base64 خام | 22 محرفًا |

**خوارزمية فك التشفير** (`C18270m9.A02`، tested):

```
password_bytes = UTF8( C0UI.A0X + suffix )
key             = PBKDF2-HMAC-SHA1(password_bytes, salt, iterations=16, dkLen=16)
plaintext       = AES-128-OFB-NoPadding(key, iv).decrypt(ciphertext)   # 64 bytes
noiseKey        = { private: plaintext[0:32], public: plaintext[32:64] }   // split per libsignal C40301k7.A01
```

`C0UI.A0X` هو ثابت مُدرَج في التطبيق، يُستعاد عبر XOR-18 فوق سلسلة smali الخام `const-string` في `X/0UI.smali` (`C0UI.A00`). وهو **خاص بالإصدار**: يجب استخراجه مجددًا من ملف APK المطابق لإصدار جذر البيانات نفسه، ولا يُعاد استخدام قيمة من بناء (build) آخر مطلقًا.

**التحقق (tested، WhatsApp 2.26.36.1، 2026-09-16)**: فك تشفير مُدخَل `keystore.xml` لحساب حقيقي بالخوارزمية أعلاه أعطى زوجًا من 32+32 بايت يحقِّق `X25519(private) == public` (الاتساق الذاتي) وفحص تحديد (clamp) Curve25519 (`private[0] & 7 == 0`) — وهذا يؤكد الخوارزمية وتخطيط البايتات معًا، لا أسماء المفاتيح التي يذكرها 8.3 سابقًا فقط.

**خريطة حقول `creds` في Baileys** (tested/found كما هو مُعلَّم؛ بالنسبة لهذا الإصدار يتجاوز هذا وسمَ "inferred" الشامل على الصفوف المتداخلة في جدول 12):

| `creds.*` في Baileys | المصدر على أندرويد | المستوى |
|---|---|---|
| `noiseKey` | `keystore.xml` `client_static_keypair_pwd_enc`، مفكوك التشفير كما أعلاه | tested |
| `signedIdentityKey` | `axolotl.db` `identities WHERE recipient_id=-1`: `public_key` (33 بايت، إزالة `05` البادئة)، `private_key` (32 بايت) | found |
| `registrationId` | نفس الصف، `registration_id` | found |
| `signedPreKey` | `axolotl.db` `signed_prekeys.record` (بروتوبف libsignal `SignedPreKeyRecordStructure`، أدناه) | found |
| `me.id` / `me.lid` | `files/me` + `com.whatsapp_preferences_light.xml` (`cc`، الرقم، `self_lid`) | found |
| `routingInfo` | التفضيل `routing_info` (base64) | found |
| server-static (افتراضي المصافحة/handshake) | التفضيل `server_static_public` | found |
| `registered` | - | يُضبط يدويًا إلى true، لا مصدر على أندرويد |
| `account`, `advSecretKey` | - | غير مطلوبين لتسجيل الدخول الأساسي، انظر أدناه |

`files/key` (158 بايت، مُسلسَل بجافا (Java-serialized)، علامة سحرية `aced0005`) هو مفتاح النسخة الاحتياطية لـmsgstore، غير مرتبط بتسجيل الدخول — ليس جزءًا من هذه الخريطة.

**`signed_prekeys.record`** (بروتوبف libsignal `SignedPreKeyRecordStructure`، نحو 148 بايت، found):

| الحقل | الرقم | النوع | يُقابل |
|---|---|---|---|
| id | **1** | uint32 | `keyId` في Baileys |
| publicKey | **2** | bytes(33) | `keyPair.public` (إزالة بادئة `05`) |
| privateKey | **3** | bytes(32) | `keyPair.private` |
| signature | **4** | bytes(64) | `signature` (فوق المفتاح العام المُسبَق بـ33 بايت) |
| timestamp | **5** | fixed64 LE | - |

**تسجيل الدخول الأساسي لا يحتاج إلى `account` ولا إلى `advSecretKey`** (found، من دالة `generateMobileNode` الخاصة بـBaileys نفسها في `validate-connection.js`، لا من كود أندرويد): يرسل `ClientPayload` الخاص بالموبايل فقط `userAgent`، بيانات اتصال التعريف، `device:0`، `pushName`، و`username = cc‖nationalNumber`. التحقق من `account`/`advSecretKey` (`configureSuccessfulPairing`) ينتمي إلى ربط الأجهزة المرافقة (companion-linking)، وهو مسار كود منفصل. المصادقة هي مصافحة Noise مع `noiseKey` ورقم الهاتف، وكلاهما قابل للاستخراج من جذر البيانات وحده.

**ترحيل حالة Signal، من `axolotl.db` إلى مخزن مفاتيح Baileys** (tested):

| `axolotl.db` | مخزن Baileys | التنسيق | النتيجة |
|---|---|---|---|
| `sessions` | `session`، رقم التعريف = `<user>[_<domainType>].<device>` | مطابقة بايتًا-ببايت لتسلسل `SessionRecord`، يُحمَّل بـ`haveOpenSession()=true` | tested: تُرحَّل 13 جلسة، وتُحمَّل جميعها مفتوحة |
| `prekeys` (`key_type=0`) | `pre-key`، رقم التعريف = `keyId` | بروتوبف إلى `{private(32), public(32, إزالة 05)}` | tested: تُرحَّل 2405 مفتاحًا مسبقًا |
| `sender_keys` | `sender-key` | يخزِّن Baileys `JSON(SenderKeyRecord.serialize())`؛ يخزِّن `axolotl.db` السجل الخام، يحتاج تحويلًا | لم يُرحَّل في هذا الاختبار؛ المجموعات تتعافى (re-heal) عبر SKDM بدلًا من ذلك |
| `identities` (صفوف الأقران) | - | `isTrustedIdentity()` في Baileys دائمًا true (TOFU) | غير مطلوب |

ربط العنوان: `recipient_account_type` القيمة 0 = PN (`@s.whatsapp.net`، نوع المجال 0)، والقيمة 1 = LID (`@lid`، نوع المجال 1)؛ رقم تعريف عنوان Signal في Baileys هو `<user>[_<domainType>].<device>`.

**تحذير تشغيلي**: تسجيل الدخول كـBaileys *أساسي* (primary) بمفاتيح مُستخرَجة بهذه الطريقة يعيد استخدام مفتاح مصادقة جهاز أندرويد نفسه خارج التطبيق الذي سجَّله — وهذا النمط بالضبط الذي صُمِّم نظام مكافحة سوء الاستخدام في WhatsApp لرصده. يُتوقَّع حظر أو تسجيل خروج قسري للرقم؛ اختُبر فقط على حساب المؤلف الخاص.

---

## 6. sync.db وcompanion_devices.db وقواعد البيانات الأصغر

| قاعدة البيانات | الجداول والأعمدة المفتاحية |
|----|------------------------|
| `sync.db` | `syncd_mutations` (`mutation_index` فريد، `mutation_value` نوع BLOB، `mutation_version`, `collection_name`, `are_dependencies_missing`, `mutation_mac`, `device_id`, `epoch`, `chat_jid`, `mutation_name`)، `pending_mutations` (نفسها زائد `operation`, `is_ready_to_sync`)، `collection_versions` (`collection_name` مفتاح أساسي، `version`, `lt_hash` نوع BLOB، `dirty_version`)، `crypto_info` (`device_id`, `epoch`, `key_data`, `timestamp`, `fingerprint`, `stale_timestamp`)، `missing_keys`, `msg_history_sync`, `history_sync_companion`, `peer_messages`, `placeholder_retry_message`, `rmr_response_error`. البروتوكول: [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md) |
| `companion_devices.db` | `devices`: `device_id`, `device_os`, `platform_type`, `last_active`, `login_time`, `logout_time`, `adv_key_index`, `full_sync_required`, `place_name`, `nickname`, ... البروتوكول: [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) |
| `status.db` | `status`, `status_text`, `status_thumbnail`, `status_info`, `status_interactions`, `status_interactions_totals`, `status_seen_receipt`, `status_receipt_device`, `status_reply`, `status_send_part`, `status_privacy_custom_list`, `status_crossposting_v2/_v3`, ... بالإضافة إلى `key_value_store` (`row_id`, `key`, `value`) |
| `backup.db` | `backups`, `backup_props` (`prop_name`, `prop_value`؛ الصف `wa_db_schema_version`) |
| `chatsettings.db` | `settings`: `_id`, `jid`, `deleted`, `mute_end`, `muted_notifications`, `use_custom_notifications`, `message_tone`, `call_tone`, `status_muted`, `pinned`, `pinned_time`, `media_visibility`, `mute_reactions`, `wallpaper_*`, `auto_delete_media`, `transcription_locale`, `source_lang`, `target_lang`, `snooze_end_time`, `theme_id` (39 عمودًا) |
| `stickers.db` | `stickers` (`plain_file_hash`, `encrypted_file_hash`, `media_key`, `mime_type`, `sticker_pack_id`, `file_path`, `url`, `direct_path`, `emojis`, `is_lottie`, ...)، `recent_stickers`, `starred_stickers`, `installed_sticker_packs`؛ `payments.db`: `methods` (`credential_id` مفتاح أساسي، `country`, `issuer_name`, `type`, `balance_1000`)، `contacts`, `receipts`, `tmp_transactions` |

---

## 7. النسخ الاحتياطية وcrypt15

### 7.1 ملفات النسخ الاحتياطي المحلية

| نمط الاسم (found، `AbstractC26994Bml`, `C29412Cpb`) | المحتوى |
|--------------------------------------------------------|---------|
| `msgstore.db.crypt15`, `msgstore.db.crypt14` | نسخة احتياطية كاملة لقاعدة بيانات المحادثات (نمط `msgstore.db.crypt(\d+)`) |
| `msgstore-increment-<N>.db.crypt<V>` | نسخة احتياطية تزايدية (incremental) |
| `backup_settings.json.crypt<V>`, `status_backup.db.crypt<V>`, `commerce_backup.db.crypt<V>`, `chat_transfer_settings.json.crypt<V>` | الإعدادات، الحالة، التجارة، إعدادات ترحيل المحادثات |
| `stickers.db.crypt<V>`, `chatsettingsbackup.db`, `wa-backup.db` | نسخ احتياطية للملصقات / إعدادات المحادثة / wa.db (أسماء المكوِّنات أدناه) |

الجذر هو `Backups/` تحت جذر الوسائط الخارجي (`C0KE.A02`؛ القديم `Databases/`، `C0KE.A03`). يُختار الجذر بواسطة التفضيل `external_storage_type` (القيمة `scoped` تُفحَص في `C11160Xu.A07`؛ قيم أخرى غير مُعدَّدة)؛ يمكن أن تُحلَّ `EnumC046905z` إلى `getExternalMediaDirs()[0]`، `getExternalStorageDirectory()`، أدلة خارجية خاصة بالتطبيق، أو الأدلة الداخلية. الحسابات الثانوية تستخدم `<root>/accounts/<dirId>` لمسارات `Media/WhatsApp ...` (`C0KE.A00`).

مكوِّنات النسخ الاحتياطي (أسماء `A0F` في أصناف فرعية من `CMN`، found): `stickers`, `stickers-db`, `wallpapers`, `payment-backgrounds-v2`, `chat-transfer`, `wa-db`, `commerce-db`, `status_db`, `offloaded-media.db`, `chatlock_backup`, `chat-settings`, `backup-settings`. يحفظ `backup_prefs` قيمتَي `<component>_backup_size` / `_backup_status` لكل مكوِّن (8.3).

فئات الوسائط في واجهة النسخ الاحتياطي (`EnumC26330BbW`، 17 قيمة): `CHAT_DB`, `SETTINGS`, `STATUS_DB`, `COMMERCE_DB`, `OTHER_DB`, `IMAGES`, `VIDEOS`, `AUDIO`, `VOICE_NOTES`, `VIDEO_NOTES`, `GIFS`, `DOCUMENTS`, `STICKERS`, `STICKER_PACKS`, `PROFILE_PHOTOS`, `EXCLUDED_STICKERS`, `OTHER`.

### 7.2 بادئة ملف crypt15 (found)

`EnumC26325BbR`: `UNENCRYPTED` 0، `CRYPT14` 14، `CRYPT15` 15 (لاحقة `.crypt` دون رقم هي الصيغة القديمة؛ تطابق `CKv` الصيغة `.crypt`). قارئ crypt15 (`BN4.A09`) يُحلِّل بروتوبف محدودًا (delimited) اسمه `BackupPrefix` (`BCE`) قبل النص المشفَّر:

| الحقل | الرقم | النوع | الاستخدام |
|-------|--------|------|-----|
| `key_type_deprecated` | **1** | enum | نوع المفتاح القديم |
| `wa_provided_key_data` | **2** | bytes | بيانات المفتاح للمفاتيح المُقدَّمة من الخادم |
| `e2ee_key_data` | **3** | message | بيانات المفتاح للنسخة الاحتياطية المشفَّرة من طرف إلى طرف |
| `backup_metadata` | **4** | `BD0` | انظر أدناه |
| `passkey_encryption_metadata` | **5** | message | مسار المفتاح التمريري (passkey) (`parsePasskeyEncryptionMetadata`) |
| `key_type_new` | **6** | enum | نوع المفتاح الحالي |

أنواع المفاتيح (`BdX`): `WA_PROVIDED` 0، `E2EE_DEPRECATED` 1، `E2EE_PASSWORD` 2، `E2EE_ENCRYPTION_KEY` 3، `E2EE_PASSKEY` 4.

حقول `BackupMetadata` (`BD0`) (مختارة): `app_version` **1**، `device_model` **2**، `jid_suffix` **3**، `backup_version` **4**، `backup_export_file_size` **38**، `cleaned_db` **39**، `backup_encrypted_hash_salt` **40**، `backup_encrypted_hash` **41**، `identifier_type` **42**، `lid_suffix` **43**، `display_suffix` **44**، بالإضافة إلى نحو 30 متغيرًا منطقيًا (boolean) من نوع `*_migration_finished` (الأرقام 5 إلى 35). عند الاستعادة، تُقارن `EncBackupUtils` قيمة `jid_suffix` بالمستخدم المسجَّل (`has-jid-user-mismatch`): النسخة الاحتياطية مرتبطة بالحساب الذي أنشأها.

لم تُقرأ هنا طبقة التشفير وKDF وتخطيط MAC للنص المشفَّر (غير معروف).

### 7.3 مادة مفتاح النسخة الاحتياطية

| الملف (في `files/`) | المحتوى | الدليل |
|--------------------|---------|----------|
| `encrypted_backup.key` | مفتاح جذري بطول 32 بايت للنسخة الاحتياطية المشفَّرة من طرف إلى طرف (`C29861Ep.A09`، يُفحَص الطول == 32)؛ يكتبه `A04(...)`، ويُحتمل أن يُلفَّ بمفتاح تغليف (encapsulation) من KeyStore (`failed to load or create KeyStore encapsulation key`) | found |
| `encrypted_backup.key_id` | معرِّف المفتاح | found |
| `password_data.key`, `passkey_data.key` | حالة متغيري كلمة السر والمفتاح التمريري (بيانات المفتاح التمريري بصيغة JSON) | found |
| `vault_backup.key` | مفتاح خزنة (vault) بطول 32 بايت، يُولَّد بـ`C00L.A0H(32)` ويرفض الكتابة فوق ملف غير قابل للقراءة (`vault backup key present but could not be read`) | found |
| `prf_derived_root_key.key`, `secret_code.key` | مفتاح جذري مُشتَق من PRF للمفتاح التمريري، مفتاح الرمز السري (secret code) | الاسم found، المحتوى غير معروف |
| `backup_token`, `foa_backup_token` | ملف رمز (`CMc`، متغير `foa_` لحساب مركز الحسابات) | found |

يحذف `AbstractC29801Ej` معًا الملفات `encrypted_backup.key(_id)`, `password_data.key`, `passkey_data.key`, `vault_backup.key` (إعادة ضبط المفاتيح).

### 7.4 النسخ الاحتياطي التلقائي لأندرويد ومزود الترحيل (found)

| العنصر | القيمة |
|------|-------|
| `android:allowBackup` | `true`، `fullBackupOnly=true`، وكيل النسخ الاحتياطي `SystemBackupAgent` |
| `fullBackupContent` (`xml0003`) و`dataExtractionRules` (`xml0006`: النسخ الاحتياطي السحابي وترحيل الجهاز) | تستبعد **كل** المجالات (`root`, `file`, `database`, `sharedpref`, `external`, `device_*`). لا شيء يُنقَل بواسطة منصة التشغيل |
| `cross-platform-transfer platform="ios"` | مُصرَّح به بمعرِّف حزمة iOS؛ يمر الترحيل عبر `OsMigrationAppDataService` (صلاحية `android.permission.BACKUP`) |
| `MigrationContentProvider` | مُصدَّر (exported)، صلاحية القراءة `com.whatsapp.permission.MIGRATION_CONTENT_PROVIDER` (مستوى الحماية `signature`)، `grantUriPermissions=false`. عناوين URI: `msg_store`, `unencrypted_msg_store`, `wa_db`, `chat_setting_store`, `sticker_store`, `wallpaper`, `share_preferences`, `media`, `chat_lock_passcode`. يستخدم `DirectMigrationContentProvider` الصلاحية نفسها. الغرض (التسليم إلى التطبيق الشقيق لنفس الموقِّع) مُستنتَج |

---

## 8. SharedPreferences

### 8.1 المصنع

`C00S` (مصنع SharedPreferences، `A04(C00G, name)`): يُعيد تنفيذًا مخصَّصًا فوق `<dataDir>/shared_prefs/<name>.xml` (غلاف ملف `C052308r`؛ أصناف `C052408s` / `RRP`)، ويرجع إلى `getSharedPreferences(name, 0)` النظامي إن تعذَّر إنشاء الدليل. لم يُتحقَّق في الكود مما إذا كانت البايتات على القرص صيغة XML أندرويد القياسية (امتداد الملف فقط).

| الحقيقة | الدليل |
|------|----------|
| مجموعات أسماء لها معالجة خاصة في `AbstractC051008e` (`A02`, `A03`: أعلام ميزات التنفيذ؛ `A00`, `A01`, `A04`: مجموعات محدودة النطاق) | found؛ دلالة أعلام `C00G(boolean,boolean,boolean)` غير معروفة |
| يجب ألا يُنشئ هذا المصنع مجموعة `A05` (`multi_account_metadata`, `group_history_usage`, `hatch_group_agent`, `hatch_group_agent_debug`, `smb_token_lockout_cooldown`): رسالة `Pref not allowed to instantiate using SharedPreferencesFactory, use MultiAccountSharedPreferencesFactory` | found |
| أسماء الملفات الأساسية تُستمَد من `AbstractC051108f`: `com.whatsapp_preferences` و`com.whatsapp_preferences_light` | found |
| يسجِّل `SharedPreferencesUsageRepository` (`C052508t`) أوقات التحميل لكل ملف تفضيلات (`load`, `load2`)، متجاوزًا `ab-props`, `ab-props-back-up`, `ab-prechatd-props`, `ab-props-backup`, `dropped_wam_events`, `keystore` | found: تيليمتري حول التفضيلات نفسها |
| `C09E` (صنف "Me" الضخم (god-class) المتقادم والتفضيلات) يغلِّف `com.whatsapp_preferences_light` (الحالة `C1WL` رقم 23)؛ أغلفة صغيرة عديدة (`C1DH`, `C56902Wq`, `C0G1`) هي أوجه (views) لهذا الملف نفسه | found |
| `com.whatsapp_preferences` الافتراضي هو ملف أندرويد الصِّرف؛ `chatCounts` ملف منفصل (`RP5`) | found |

### 8.2 الملفات بحسب المجال (الأسماء found في الكود)

| المجال | الملفات |
|------|-------|
| الأساس | `com.whatsapp_preferences`, `com.whatsapp_preferences_light`, `startup_prefs`, `reg_prefs`, `register_phone_prefs`, `registration.verifyphone.VerifyPhoneNumber`, `registration.app.phonenumberentry.RegisterPhone`, `registration.app.verifyphone.VerifyPhoneNumber`, `multi_account_metadata`, `account_linking_prefs`, `fb_credentials_prefs`, `fb_linked_account`, `accounts_center_registration_prefs` |
| الأعلام | `ab-props`, `ab-props-backup`, `ab-props-back-up`, `ab-prechatd-props`, `groupAbProps`, `network_resources_pref` |
| التشفير | `keystore`, `wacrypto`, `security_prefs`, `nc_prefs`, `chat_lock`, `migration_export`, `AccountDefenceLocalDataRepository_prefs` |
| النسخ الاحتياطي / المزامنة | `backup_prefs`, `chat_transfer_prefs`, `syncd_prefs`, `contact_sync_prefs`, `device_capabilities`, `companion_mode_prefs` |
| الميزات | `username_prefs`, `meta_ai_prefs`, `bonsai_prefs`, `paa_prefs`, `status_prefs`, `newsletter_prefs`, `voip_prefs`, `route_selector_prefs`, `interop_ui`, `interop_badge_prefs`, `avatar_prefs`, `bloks`, `privacy_disclosure_store`, `user_notice_prefs`, `tos_gating_prefs` |
| التيليمتري | `critical_event_client_prefs`, `anr_shared_prefs`, `time_spent_prefs`, `dropped_wam_events`, `wam_prefs`, `chatCounts` |
| حزم تطوير طرف ثالث (SDK) | `com.google.android.gms.appid`, `com.google.firebase.messaging`, `WebViewChromiumPrefs` (نظام) |

### 8.3 المفاتيح المهمة (كل أسماء المفاتيح found في الإصدار 2.26.41.6؛ القيم لم تُستنسَخ)

| الملف | المفتاح | النوع / الاستخدام |
|------|-----|-----------|
| `startup_prefs` | `registration_state` | عدد صحيح؛ مُحدِّدات `C06810Gk`: 0/1 أولي، 3، 4، 5، 8 (تحقق فلاش)، 12، 15، 17 (رمز OTP بالبريد)، 20، 23 |
| | `startup_migrated_version` | عدد صحيح؛ الهدف **20** في 2.26.41.6، و**21** في 2.27.2.2 (تغيّر في 2.27.2.2: يقارن `WaStartupSharedPreferences` القيمة المخزَّنة مع `0x15`؛ يسجّل `upgrade from: N to: 21` ويُشغّل قائمة الترحيلات دون الهدف) |
| | `push_name` | الاسم المعروض الخاص بالمستخدم |
| | `force_db_check`, `force_wadb_check` | فرض فحص نزاهة msgstore / wa.db (يُزال عبر `C0HS.BoJ`، `C12650bW.onCreate`) |
| | `pending_repair_db_name`, `pending_repair_db_file_id`, `pending_repair_corruption_type`, `pending_repair_attempt_count`, `pending_repair_request_id`, `pending_repair_timestamp`, `pending_repair_gate_suppressed` | طابور إصلاح قاعدة البيانات |
| | `privacy_fingerprint_enabled`, `night_mode`, `client_server_time_diff` (تُقرأ عبر `C050708b`) | |
| `com.whatsapp_preferences_light` | `registration_jid`, `registration_lid`, `cc`, `ph`, `self_lid`, `registration_initialized_time`, `registration_success_time_ms`, `registration_wipe_info_timestamp`, `reg_attempts_verify_code` | هوية هذا التنصيب (تُزال عبر `RegistrationManager.A0I`) |
| | `adv_raw_id`, `adv_current_key_index`, `adv_timestamp_sec`, `phoneid_id`, `phoneid_timestamp` | حالة ADV / رقم تعريف الهاتف |
| | `privacy_last_seen`, `privacy_profile_photo`, `privacy_status`, `privacy_online`, `read_receipts_enabled`, `privacy_token_batch_offset_sec` | إعدادات الخصوصية (`C18260lS`, `C09E.A0S()`) |
| | `md_messaging_enabled`, `last_login_time`, `last_daily_cron`, `next_randomized_daily_cron`, `nct_salt` | علم تعدد الأجهزة، محاسبة cron، ملح tctoken ([WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md)) |
| `backup_prefs` | `gdrive_state`, `backup_provider`, `backup_encryption_method`, `encrypted_backup_fleet_migration_state`, `encrypted_backup_num_attempts_remaining`, `google_restore_result`, `msg_restore_timestamp`, `last_seen_app_version`, `device_backup_integration_enabled`, `blocking_restore_in_progress`, `cloud_api_type`, `restore_second_verification_needed` | حالة النسخ الاحتياطي والاستعادة (`C22090sX`) |
| `keystore` | `server_static_public`, `server_static_pq_public`, `client_static_keypair_pwd_enc`, `client_static_keypair_enc_success`, `can_user_android_key_store`, `remaining_auth_key_rotation_attempts` | مفاتيح Noise الثابتة ([WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md)، [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md))؛ خوارزمية فك تشفير `client_static_keypair_pwd_enc` وخريطة Baileys `creds`: 5.1 |
| `wacrypto` | `signed_prekey_id_seed_migration_completed` | ترحيل بذرة (seed) رقم تعريف المفتاح المسبق في Signal |
| `ohai_key_config` (اسم التفضيل في `C53596Nzj`) | `public_key` وحقول إعداد المفتاح | مفتاح بوابة OHAI |
| `syncd_prefs` | `syncd_dirty`, `syncd_bootstrap_state`, `syncd_bootstrapped_mutations` (مجموعة)، `mutation_counter` | تمهيد (bootstrap) مزامنة حالة التطبيق |
| `companion_mode_prefs` | `previously_logged_out_from_primary` | حالة الجهاز المرافق |
| `username_prefs` | `username_reservation_state`, `username_pin` | انظر [WA_USERNAME.md](WA_USERNAME.md) |
| `route_selector_prefs` | `media_conn` | مسار وسائط مخبَّأ (قائمة مضيفين وبيانات مصادقة؛ [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md)) |
| `ab-props` | مفاتيح سلاسل رقمية (رموز الإعدادات)، `ab_props:sys:last_refresh_time`, `ab_props:sys:config_hash`, `ab_props:sys:last_version`؛ يحمل `com.whatsapp_preferences` قيمة `ab_props:hash_v2` | مخبأ خصائص AB؛ `ab-props-backup` هو النسخة السابقة |
| `chatCounts` | عدَّادات لكل محادثة، `thread_user_secret` (32 بايت عشوائية، بصيغة base64) | يحسب `WamThreadIdManager` رمز HMAC لأرقام تعريف السلاسل (threads) به؛ يحفظ `RP5.A0w` القيمة عبر إعادة الضبط |

---

## 9. الملفات، التخزين المؤقت، وتخطيط الوسائط

### 9.1 دليل `files/` الداخلي (found إلا ما هو مُعلَّم)

| المسار | المحتوى |
|------|---------|
| `me` | سجل `Me` مُسلسَل بجافا (`C9V.A01`، تشمل الحقول `cc`, `number`)؛ صورة الملف الشخصي `me.jpg` / `me_old.jpg` |
| `rc2` | قيمة عشوائية بطول 160 بت مشفَّرة بـAES/OFB، تُولَّد عند أول استخدام لإدخالَين نصيَّين (`K49.A0v`, `C00L.A0G`؛ مُستنتَج: رمز الدولة والرقم)؛ الغرض مُستنتَج (سر التسجيل). يُحذَف عبر مهام الإزالة `RunnableC29329CoG`, `RunnableC46625KYz` |
| `backup_token`, `foa_backup_token`, `encrypted_backup.key*`, `vault_backup.key` | القسم 7.3 |
| `invalid_numbers`, `login_failed`, `customTSValues`, `emoji` | ملفات حالة صغيرة (`IJU`, `C06850Go`)؛ على جهاز 49.6 كان `customTSValues` و`emoji` غائبَين (found؛ الكود يسمّيهما، وإنشاء الملفات عند الطلب inferred) |
| `statistics.json`, `network_statistics.json` | عدَّادات rx / tx (`C17B`, `C17J`؛ المفاتيح `statistics`, `bytes`, `timestamp`, `rx_data`, `tx_data`) |
| `Logs/` | ملفات السجلات (10.1) |
| `decompressed/libs.spo/` (+ `.superpack_version`) | مكتبات تُفكَّك أثناء التشغيل بواسطة `C0EE`؛ **مُستبعدة من كل عمليات المحو (wipe)**. عدد المكتبات: 84 ملف `.so` على جهاز 49.6 (يساوي المجموعة المشحونة)؛ يشحن APK الإصدار 2.27.2.2 عدد 89 (تغيّر في 2.27.2.2: +`libar-bundle6`, `libar-bundle7`, `libavif_utils_wa`, `libdgw-tigon-service`, `libmlock`, `libtranscription_executorch`؛ -`libwa_sandboxed_gifimage`). كون `libs.spo` على جهاز 2.27.2.2 يساوي المجموعة المشحونة هو `unknown` |
| `mobileconfig/` | `mc_overrides.json`, `id_name_mapping.json` (`C053409d`) ومخزن الإعدادات |
| `falco/`, `wam/` | محركات التيليمتري (10) |
| `Stickers/`, `Drafts/`, `GroupHistory/`, `Payment Backgrounds/`, `Wallpapers/`, `.trash/`, `biz_directory/`, `privacy_disclosure/<version>/`, `downloadable/`, `NetworkResource/`, `MNSResolverCache/`, `app_state/` | مخابئ الميزات (`C0I1`, `C58398QKk`, `C27574Bxe`, `MNSStreamRuntime`, `C06110Cn`) |

أدلة خاصة أخرى مُسمَّاة عبر مُحدِّد إعدادات التخزين (`AbstractC13030c9`): `lib-compressed`, `app_secure_shared`, `app_sigquit`, `modules`, `app_optsvc_analytics`, `app_overtheair`, `app_qpl`, `app_light_prefs`, `cache/secure_shared`, `files/secure_shared`, `app_minidumps`, `app_fb-forker-tmp`.

### 9.2 `cache/` (found)

| الدليل | ملاحظة |
|-----|------|
| `thumb_decoded_cache` | مخزن مؤقت على القرص بسياسة LRU، **52428800 بايت (50 ميبيبايت)** (`C33000EZy`) |
| `webp_static_cache`, `stickers_cache`, `avatar-temporary`, `interop_image_cache`, `tigon_http_client`, `ML_MODEL`, `hatch_space_images`, `meta_ai_thread_photo_uploads` | مخابئ الصور / الشبكة / النماذج |
| `Profile Pictures/` | محدود بنطاق الحساب (`C28025CFb.A01` تُعيد دليل المخبأ؛ `QLH` تبني `Profile Pictures`) |

#### 9.2a `cache/watls-sessions` — مخبأ استئناف جلسة TLS 1.3 الخاص بـWhatsApp (جديد، found؛ محصور بالإصدار 2.26.34.4، لقطة جهاز بتاريخ 2026-08-28)

ملف واحد؛ **اسم الملف نفسه هو مفتاح المخبأ**: base64 لـ`<sni>#<port>#<tls-cipher-suite>`. مثال رُصد: مضيف من نوع `media-*.cdn.whatsapp.net`، المنفذ `443`، مجموعة التشفير `TLS_AES_128_GCM_SHA256` (TLS 1.3). "watls" = **WhatsApp TLS**.

محتوى الملف (JSON): `{"sni", "port", "cipher", "psks": ["<base64>"]}`؛ يقرأ 2.27.2.2 ويكتب أيضًا مصفوفة `certs` من كائنات `{type, data}` (تغيّر في 2.27.2.2، found: لقطة 2.26.34.4 لا تحتوي مفتاح `certs`). يُفكَّك `psks[0]` إلى كائن مُسلسَل بجافا متداخل؛ اسم الصنف الكامل (fully-qualified) الوحيد الموجود في استطلاع 2.26.34.4 هو `com.whatsapp.net.WatCache$WsPsk` — ما يؤكد أن الآلية كود WhatsApp الخاص (`com.whatsapp.net.*`)، لا كود مكتبة نقل Meta المشترك. (تغيّر في 2.26.49.6/2.27.2.2: صنف PSK هو `com.whatsapp.net.tls13.WtCachedPsk`، و`serialVersionUID` هو 0x5084d15؛ لا تبقى أي سلسلة `WatCache` في smali 2.27.2.2؛ يسجّل كود المخبأ باسم `WtPersistentSessionCacheImpl/{readSession,putSession,removeSession,getCacheDir}`.)

حقول `WsPsk` (found، من ثوابت السلاسل المُدرَجة، 2.26.34.4): `sni`, `cipher`, `psk` (بايتات السر PSK الخام)، `certsIssuer`, `maxEarlyDataSize`, `ticketAgeAddend`, `ticketIssueTime`, `ticketLifetime`, `useTestTime` — مجموعة حقول `NewSessionTicket` الخاصة بـRFC 8446 §4.6.1. حقول `WtCachedPsk` (تغيّر في 2.27.2.2، found، قائمة حقول smali): `sni`, `cipher`, `pskVal` (byte[])، `ticket` (byte[]، جديد)، `certsID` (byte، يحل محل `certsIssuer`)، `maxEarlyDataSize`, `ticketAgeAdd`, `ticketIssuedTime`, `ticketLifetime`, `useTestTime`. ما إذا كان اسم الملف على القرص وتخطيط محتواه قد تغيّرا هو `unknown` (لا بيانات جهاز لـ2.27.2.2).

| المخبأ | النطاق | الدعم (backing) |
|---|---|---|
| `cache/watls-sessions` (`WatCache$WsPsk`) | طلبات TLS لشبكة توصيل محتوى وسائط WhatsApp فقط | صنف خاص بـWhatsApp، `com.whatsapp.net` |
| `cache/tigon_http_client/mvfst_resumption_fizz`, `secure_tcp_resumption_fizz` | Tigon/QUIC (مكدِّس HTTP/QUIC المشترك لدى Meta) | مكتبة Fizz/mvfst، ليست خاصة بـWhatsApp |

مخبآن مستقلان لاستئناف جلسة TLS يعملان جنبًا إلى جنب على العميل نفسه: مخزن مكدِّس النقل Tigon/Fizz المشترك لدى Meta الخاص به، وهذا المخبأ الخاص بـWhatsApp لمسار جلب شبكة توصيل محتوى الوسائط. لم يُغطَّ حالة استئناف جلسة TLS في أي جزء سابق من هذا التقرير.

**المستوى**: found (لقطة 2.26.34.4؛ أُعيدت قراءة اسم الصنف والحقول في smali 2.27.2.2، انظر أعلاه) — نظام الملف-كمفتاح، غلاف JSON، اسم الصنف، أسماء الحقول، وكلا مثيلي المخبأ. لم تُستنسَخ بايتات السر `psk` الخام ولا الكائن المفكوك الكامل (مادة مفتاح مباشرة)؛ لم يُختبَر بشكل مستقل.

### 9.3 الحسابات الثانوية (found)

يحمل `getDir("account_switching")` (= `app_account_switching/`) `active_account` (رقم تعريف الدليل النشط، `C00W`) وقائمة الحسابات (`C25160AsA`). تعيش بيانات الحساب الثانوي في `<dataDir>/accounts/<dirId>/{databases,files,cache}` (`C28025CFb`) ووسائطه تحت `<root>/accounts/<dirId>`؛ يستخدم الحساب الافتراضي الأدلة العادية. `account_switcher.db` وتفضيلات تعدد الحسابات مشتركة.

### 9.4 جذر الوسائط الخارجي (found)

`<root>/Media/WhatsApp <Category>/` بالفئات `Images`, `Video`, `Audio`, `Documents`, `Voice Notes`, `Video Notes`, `Animated Gifs`, `Stickers`, `Sticker Packs`, `Profile Photos`, `Backup Excluded Stickers` (`AbstractC26994Bml`)، والأدلة الفرعية `Sent`, `Private`, `.Thumbs` (`*.prog.thumb.jpg`, `C0I1.A08`)، `.Shared`, وعلامات `.nomedia`. يخزِّن `message_media.file_path` الجزء الذي يتبع الجذر.

---

## 10. السجلات والتيليمتري المحفوظة على الجهاز

### 10.1 السجلات (found)

| الملف | التفصيل |
|------|--------|
| `files/Logs/whatsapp.log`, `whatsapp.tmp` | سجل نصي، الترويسة `==== logfile version=2.26.41.6 level=4 ====`؛ التدوير (rotation) يضغط إلى `.gz` مع تاريخ (`Log.rotate`, `AbstractC28128CKx.A00`). يجمع `C24971Ap6` ملفات `Logs` مع دليل قاعدة البيانات لأجل الدعم / تصدير تقرير العطل |
| `app_minidumps/`, `<dir>/minidumps`, `crash_upload/` | تفريغات الأعطال (minidumps) الأصلية ومنطقة تجهيز الرفع (`C0FQ`, `JJ1`, `CKN`, `ExceptionsUploadService`) |
| `anr_report_<n>.dmp`, `anr_shared_prefs` | تقارير ANR (`C45432Jrw`) |
| `cache/qpl`, `app_qpl` | تتبعات QuickPerformanceLogger |

### 10.2 محركات التيليمتري

| المسار | المحرك | الدليل |
|------|--------|----------|
| `files/wam/` | دليل تشغيل WAM المُمرَّر إلى `WAJContextInitWAMRuntime` (JNI) | `RunnableC29323CoA`؛ تفضيلات `dropped_wam_events` و`wam_prefs` |
| `files/falco/` | مُسجِّل أحداث في `libffsingletonmerged.so` | السلاسل الأصلية أدناه |
| `files/mobileconfig/` | مخزن Mobile Config | `C053409d` |

ملف SQLite لـFalco باسم `FFLogger.sql` (الموقع مُستنتَج: جافا تُنشئ `files/falco/`، اسم الملف سلسلة في المكتبة الأصلية): جداول موجودة في سلاسل المخطط الأصلي (found): `event`, `buffer_event`, `upload` (`request_data`, `num_events`, `is_compressed`, `compression_method`)، `claim` (`principal_subject_hash`, `claim`, `expires_at`)، `collection_constraint`, `event_config` (`event_config_hash` فريد، `event_name`, `sampling_rate`, `collection_constraint_ref`, `is_deidentified`)، `checksum`, `amendment_outbox`، فهرس `event_0` على `event(requested_latency)`؛ `batch` ينضم (joins) عبر `identities_hash`. (صُحِّح في تحديث 2.27.2.2: `amendment_outbox` ليس جدولًا في `FFLogger.sql`. إنه سلسلة في مخزن outbox منفصل لتدفق طلبات bladerunner (`xplat/bladerunner/requeststream/outbox/SqliteAmendmentOutboxStore.cpp`، `rs_amendment_outbox`) في المكتبة الأصلية نفسها، وهو غائب عن `FFLogger.sql` على جهاز 49.6؛ ما إذا كان هذا المخزن يحفظ في ملف هو `unknown`. يحتوي `FFLogger.sql` على جهاز 49.6 أيضًا على SQLite user_version 18، وأعمدة إضافية في `event`/`buffer_event` هي `device_timezone`, `device_utc_offset_sec`, `clock_offset_*`، وفهرسَين `event_1`, `event_2`. في 2.27.2.2 مجموعة سلاسل `CREATE`/`ALTER` في `libffsingletonmerged.so` (2,419,144 بايت) مطابقة لـ49.6، found.) يحمل `fflogger_health_counters.bin` عدَّادات ذاتية القياس (`mobile_health_counters`). الجانب الجافا يُنشئ الدليل فقط.

#### 10.2a `files/lacrima/` — مخبأ أعلام تجارب Lacrima (جديد، found؛ محصور بالإصدار 2.26.34.4، لقطة جهاز بتاريخ 2026-08-28)

آلية ثانية لأعلام التجارب على الجهاز أصغر كثيرًا من `ab-props` (8.3)، مدعومة بكود أصلي (`decompressed/libs.spo/liblacrimajni.so`، 191 كيلوبايت في لقطة 2.26.34.4؛ و163,144 بايت في `Libs/` الخاص بـ2.27.2.2، تغيّر في 2.27.2.2) وملفات مُصاحِبة في المستوى الأعلى هي `lacrima_boot_count` و`lacrima_poison_flag` و`lacrima_divergence_count` (الأخيران شوهدا كسلاسل smali حرفية في 2.27.2.2، مع متغيرات `.tmp`؛ found). يُكتب الملف ذريًا عبر `experiments.bin.tmp`، وعند فشل إعادة التسمية الذرية بكتابة مباشرة. في 2.27.2.2 تدعم `libmlock.so` الجديدة (42,048 بايت، found) الدالتين `MLockedFile.mlockBuffer/munlockBuffer`، ويرجع الكود إلى ملف مُخطَّط عادي عند فشل تهيئة mlock ("تثبيت المخزن المؤقت في الذاكرة" inferred من الأسماء).

`files/lacrima/experiments.bin` (59 بايت) + `experiments.bin.lock` (0 بايت، فارغ). تخطيط البايتات (found، قراءة الملف كاملًا، لقطة 2.26.34.4). **قراءة مُصحَّحة (تغيّر في 2.27.2.2، found: يتحقق قارئ 2.27.2.2 من العلامة السحرية `0x4c455850`، ويشترط بايت إصدار 1، ويقرأ عدّادًا من نوع `short` وأطوال أسماء `short`، وقيمًا مُنوَّعة، وذيل CRC32، ويحذف الملف عند "CRC mismatch"؛ تتطابق البايتات الملتقطة مع هذا التحليل تمامًا):** قراءة u16 little-endian السابقة للإزاحتين 4-7 كانت خاطئة.

| الإزاحة | البايتات | المعنى |
|---|---|---|
| 0-3 | `"LEXP"` (ASCII) | علامة سحرية (`0x4c455850`)، على الأرجح "Lacrima EXPeriments" |
| 4 | `0x01` | إصدار الصيغة = 1 (بايت واحد) |
| 5-6 | `0x0002` (u16 BE) | عدد المُدخَلات = 2 |
| 7-8 | `0x0012` (u16 BE) | طول الاسم 18 |
| 9-26 | `"wa_lacrima_enabled"` | اسم العلم (18 بايت ASCII) |
| 27 | `0x00` | بايت نوع القيمة (يدعم القارئ قيم byte / short / int / long؛ النوع `0` = قيمة من بايت واحد inferred من هذا الملف) |
| 28 | `0x00` | القيمة (صفر) |
| 29-30 | `0x0016` (u16 BE) | طول الاسم 22 |
| 31-52 | `"wa_lacrima_keep_legacy"` | اسم العلم (22 بايت ASCII) |
| 53 | `0x00` | بايت نوع القيمة |
| 54 | `0x00` | القيمة (صفر) |
| 55-58 | `56 65 2f 5d` | ذيل CRC32 (تغيّر في 2.27.2.2: يتحقق القارئ من المجموع الاختباري؛ ملاحظة "غير مُفكَّكة" السابقة حلّ محلها هذا؛ لم يُعَد حساب نطاق تغطية CRC هنا) |

كلا العلمَين يُقرآن كغير مُفعَّلين على الحساب المُستَخرَج (كل القيم أصفار). يختلف عن `ab-props` (8.3): كُتلة ثنائية (blob) صغيرة ذات علامة سحرية مفهرسة بالاسم بمُدخَلين هنا مقابل آلاف الصفوف ذات الرموز العددية هناك؛ لا تنسيق سلكي (wire format) أو تسمية مشتركة مؤكَّدة بينهما.

**المستوى**: found (قراءة كاملة لملف 59 بايت؛ التخطيط مُتحقَّق منه بمقارنته مع smali 2.27.2.2). غير معروف: معنى كل رمز نوع قيمة (لوحظ النوع `0` فقط) ونطاق تغطية CRC.

### 10.3 القياس الذاتي

يُعَد `wa_storage_monitoring_data` / `_jobs` في wa.db (أحجام كل جدول والبايتات غير المستخدَمة بحسب `db_name`) وإحصائيات تحميل التفضيلات (8.1) تيليمتري يحفظه العميل حول تخزينه الخاص. خط أنابيب أحداث WAM نفسه خارج نطاق هذا القسم.

---

## 11. ما يُمحى، ومتى

### 11.1 العمليات

| العملية | نقطة الدخول (2.26.41.6) | التأثير |
|-----------|-------------------|--------|
| حذف الحساب / إعادة ضبط البيانات المحلية | `C25007Aph.A0L` ثم `A02` (`removeDatabasesAndResetState`) | محو محلي كامل، 11.2 |
| إزالة الجهاز المرافق | `C25007Aph.A0M` (`deleteCompanionCleanup`) | `ActivityManager.clearApplicationUserData()` (احتياطي `pm clear <package>`، ثم احتياطي إلى `A02`) |
| إعادة التسجيل | `RegistrationManager.A06` (`reregister reason=`) | يمحو تفضيلات التسجيل وملف `me`، 11.3 |
| إلغاء التسجيل من الجهاز | `RegistrationManager.A0F` | يوقف الاتصال بـ`should_unregister=true`، يحذف `me`، يمحو الحالة |
| تسجيل الخروج (أساسي، مع تعدد الحسابات) | `LogoutManager` (`AccountLogoutMutation`، w:mex) | تسجيل خروج على الخادم، يُعلَّم الحساب كمسجَّل خروجه؛ تبقى البيانات حتى يُزيل المستخدم الحساب المسجَّل خروجه (11.4). ما إذا كانت الخطوة الأولى تحذف أي شيء محليًا لم يُتعقَّب (غير معروف) |
| إزالة حساب مسجَّل خروجه | `LogoutManager.removeLoggedOutAccountWithCleanup` | يزيل مُدخَل الحساب، ثم `deleteDefaultAccountDirectories` أو `deleteSecondaryAccountDirectories`، ثم حالة النسخ الاحتياطي لخدمات غوغل (GMS) |

### 11.2 حذف الحساب (`C25007Aph.A02`، found)

| الهدف | الإجراء |
|--------|--------|
| مخازن داخل الذاكرة، مدراء الميزات | تُمحى؛ `last_contact_full_sync` = -1 |
| قواعد البيانات | حذف كل أداة مساعِدة (`A0D`, `A0N`): msgstore عبر `C0HC` (`msgstore-manager/deletedb/result`)، wa.db (يُعَد `deleteaccountconfirm/wa-db-delete-incomplete` خطأ إن تبقَّت ملفات)، التجارة، `emojidictionary`، مخزن حزمة اللغة، `MediaJobDataStore`، مخازن مزامنة السجل التاريخي، دليل الأعمال التجارية (`files/biz_directory`) |
| `files/` | كل المُدخَلات إلا `decompressed`؛ يُحتفَظ بـ`Logs` عند ضبط العلم `z` (مسار الجهاز المرافق) |
| الجذر الخارجي | إزالة `Backups/` وإعادة إنشائه فارغًا، إزالة ملفات `Databases/` (`AbstractC28132CLd.A04`)، فقط إذا كانت حالة التخزين الخارجي قابلة للاستخدام |
| `com.whatsapp_preferences` | `clear()` ثم إعادة كتابة `version` بـ`2.26.41.6` |
| `backup_prefs` | `clear()` لكن تُستعاد `last_seen_app_version` و`device_backup_integration_enabled` |
| `chatCounts` | إزالة كل المفاتيح إلا `thread_user_secret` (`RP5.A0A`) |
| تفضيلات أخرى | `avatar_prefs`، شاشتا التسجيل وVerifyPhone، تسجيل الجهاز المرافق (`registration_device_id`، `companion_registration_state` = 0)، تفضيلات ميزات قليلة |
| WebView | حذف ملفات تعريف الارتباط (cookies) ومساحة تخزين الويب، أيضًا للملفات الشخصية المُسمَّاة عند توفُّر تعدد الملفات الشخصية |

### 11.3 إعادة التسجيل / إلغاء التسجيل (found)

يزيل `RegistrationManager.A0I` القيم `registration_jid`, `registration_lid`, `cc`, `ph` و`registration_wipe_info_timestamp`؛ يمحو `A0A` تفضيلات شاشتَي التسجيل؛ يُزال ملف `me` (`rm-me`).

### 11.4 نافذة محادثات الحساب المسجَّل خروجه (`FilesDeletionUtility`)

يحذف الجذر الخارجي للمستخدم المسجَّل خروجه، و`cacheDir`، وكل مُدخَل في `filesDir` إلا `decompressed`، ودليل ملفات الحساب الثانوي، ثم يستدعي حذف أدوات قاعدة البيانات المساعِدة؛ فشل حذف wa.db يرمي استثناءً وتُبلِّغ النافذة بخطأ (`FilesDeletionUtility/deleteInternalFiles/wa-db-delete-incomplete`).

### 11.5 حذف ملفات تعدد الحسابات (`AccountSwitchingFileManager.deleteDefaultAccountDirectories`)

للحساب الافتراضي: يُحذَف `shared_prefs` إلا قائمة سماح (allow-list)؛ يُحذَف `databases` إلا `account_switcher.db` (ومتغيرات اللاحقة التابعة له)؛ تُزال الأدلة الأخرى كاملةً.

---

## 12. ملاحظات Baileys (ربط مُستنتَج)

يحفظ Baileys بيانات الاعتماد (credentials) ومخزنًا مُفهرَسًا (`creds`، مفتاح مسبق، جلسة، مفتاح مُرسِل، مفتاح/إصدار مزامنة حالة التطبيق، ربط lid، قائمة الأجهزة، tctoken). النظائر المفهومية على أندرويد (مُستنتَج؛ لا كود يربطها):

| حالة Baileys | التخزين على أندرويد |
|---------------|-----------------|
| `session`, `pre-key`, المفتاح المسبق المُوقَّع | `axolotl.db` `sessions`, `prekeys`, `signed_prekeys` (+ `kyber_prekeys` على أندرويد) |
| `sender-key`, `sender-key-memory` | `axolotl.db` `sender_keys`؛ التوزيع لكل جهاز في `group_participant_device` ضمن msgstore |
| مفتاح/إصدار مزامنة حالة التطبيق | `sync.db` `crypto_info` (`key_data`, `epoch`)، `collection_versions` (`lt_hash`) |
| ربط lid | `jid_map` (+ `lid_display_name`) ضمن msgstore |
| قائمة الأجهزة | `user_device`, `user_device_info` ضمن msgstore |
| `tctoken` | `wa_trusted_contacts(_send)` ضمن wa.db |
| `creds.me`، رقم تعريف التسجيل، ADV | `files/me`، تفضيلات `adv_*`، صف `identities` |

جلسة Baileys لا تملك نظيرًا لجدول `message`؛ حذف حالة مصادقتها هو نظير المحو في القسم 11 ويتطلَّب ربطًا جديدًا.

يُرقِّي القسم 5.1 صفوف `noiseKey` / `signedIdentityKey` / `registrationId` / `signedPreKey` أعلاه، وترحيل `session` / `pre-key`، من مُستنتَج إلى tested/found، بخوارزمية فك تشفير مُتحقَّق منها واختبار ترحيل مباشر — محصور بـWhatsApp 2.26.36.1، لم يُعَد التحقق منه مقابل 2.26.41.6.

---

## 13. حالات الخطأ والمزالق

| العارض | السبب | الإصلاح / ملاحظة |
|---------|-------|-----------|
| `msgstore/upgrade version 1 to N` لا يظهر مطلقًا | `user_version` في msgstore ثابت دائمًا عند 1 | اقرأ `props.msgtore_db_schema_version` لحالة المخطط الحقيقية |
| "restored-db-not-indexed" / `RestoredIndexesPending` في msgstore | قاعدة البيانات مُستعادة من نسخة احتياطية؛ تُنشأ الفهارس بتكاسل (lazily) | مفاتيح `props` من نوع `MessagesDBHelper_*`؛ تكتمل العملية بشكل غير متزامن |
| `still-corrupt-after-repair`, `delete-superseded-by-new-repair` | فشل فحص النزاهة (`C0HC.checkhealth`) | طابور في `startup_prefs` بـ`pending_repair_*`؛ `force_db_check` |
| wa.db فارغ فجأة بعد تحديث | عبارة switch الترقية حذفت جداول (الإصدارات 3 إلى 94) أو تغيَّرت تجزئة المخطط | wa.db قابل لإعادة البناء من الخادم ودفتر العناوين |
| `deleteaccountconfirm/completion-blocked/wa-db-files-remain` | تعذَّر حذف ملفات wa.db | إعادة المحاولة؛ يُلغَى المحو بـ`Be5` |
| الاستعادة ترفض نسخة احتياطية (`has-jid-user-mismatch`) | تختلف `BackupMetadata.jid_suffix` عن الحساب | استعِد بالرقم نفسه |
| `backup-file-crypt15/prefix null` | الملف فارغ أو غير crypt15 | فحص البادئة المحدودة (7.2) |
| `vault backup key present but could not be read` | `vault_backup.key` غير قابل للقراءة | يرفض الكود صياغة بديل لتجنُّب الكتابة فوق ملف قابل للاستعادة |
| `Pref not allowed to instantiate using SharedPreferencesFactory` | أُنشئ تفضيل خاص بتعدد الحسابات فقط بالمصنع الخاطئ | استخدم `MultiAccountSharedPreferencesFactory` |
| تبقى بيانات حساب مسجَّل خروجه | تسجيل الخروج لا يحذف بيانات الحساب (11.1) | أزل الحساب صريحًا |

---

## 14. فروق أساسية يجب عدم الخلط بينها

| لا تخلط بين | الفرق |
|----------------|-----------|
| `msgstore.db` و`wa.db` | الرسائل والمحادثات وصفوف `jid` مقابل جهات الاتصال، قوائم الحظر، رموز جهات الاتصال الموثوقة، مخابئ الأعمال التجارية والنزاهة؛ رقم تعريف صف JID لا يوجد إلا في msgstore، مفاتيح wa.db هي سلاسل JID خامة |
| `jid._id` و JID الخام | أعمدة `*_jid_row_id` هي أرقام صفوف msgstore؛ جداول `wa_*` تستخدم `jid` من نوع TEXT |
| `user_version` في SQLite وإصدار المخطط | msgstore ثابت دائمًا عند 1؛ wa.db عند 95؛ المخطط هو تجزئة في `props` (msgstore) أو علامة (tag) (wa.db) |
| النسخ الاحتياطي التلقائي لأندرويد والنسخ الاحتياطي للمحادثات | النسخ الاحتياطي التلقائي يستبعد كل شيء؛ نسخ المحادثات هو ملف `crypt15` الخاص بالتطبيق في الجذر الخارجي |
| ملف crypt15 وملفات المفاتيح | النص المشفَّر في `Backups/`؛ المفاتيح في `files/*.key` (لا تكون معًا في المجلد نفسه مطلقًا) |
| `com.whatsapp_preferences` و`_light` | تفضيلات أندرويد الصِّرف (تُمحى إلى مفتاح إصدار) مقابل الملف ذي التنفيذ المخصَّص الذي يستخدمه `C09E` (الهوية، الخصوصية، الأعلام) |
| `ab-props` و`wa_props` | رموز تجارب AB (تفضيلات) مقابل خصائص حساب الخادم (جدول في wa.db) |
| تسجيل الخروج وحذف الحساب | تسجيل الخروج يُعلِّم الحساب فقط؛ الحذف يمحو قواعد البيانات والملفات والنسخ الاحتياطية والتفضيلات (11) |
| Falco وWAM | Falco هو مُسجِّل أحداث SQLite في مكتبة أصلية؛ `wam/` دليل تشغيل WAM؛ كلاهما تيليمتري |
| ملفات من تعديلات (mods) طرف ثالث | قواعد بيانات إضافية، سجلات stanza، أو أدوات تشخيص hook ليست من إنشاء التطبيق الأصلي وغير مُغطَّاة هنا |
---

## 15. التخطيط ودورة الحياة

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

## 16. ما هو غير مُغطَّى وغير معروف

| الموضوع | الحالة |
|-------|--------|
| إسناد قاعدة البيانات لكل جدول ضمن أصناف الجداول الـ306 + 422 بعد ما جرى فحصه | أحجام المجموعات found؛ ربط كل صنف بقاعدة بياناته عبر بنية DI لم يُتعقَّب (مُستنتَج بالمفاتيح الخارجية والأسماء) |
| أنواع الأعمدة، القيم الافتراضية، وNOT NULL للجداول المبنية بدوال مساعِدة | يحذف المُفكِّك بعضها؛ الأسماء فقط مذكورة |
| نحو 250 جدولًا متبقيًا في msgstore، وجداول متبقية في wa.db وstatus.db | الأسماء مذكورة في العائلات؛ لم تُستخرَج الأعمدة |
| تنسيق النص المشفَّر لـcrypt15، KDF، MAC؛ محتويات الرسائل الفرعية (sub-messages) لـ`BackupPrefix` | غير معروف |
| صيغة XML القياسية على القرص للتنفيذ المخصَّص للتفضيلات | لم تُتحقَّق |
| القائمة الكاملة لمفاتيح كل ملف تفضيلات (مئات المفاتيح) | فقط الملفات والمفاتيح المذكورة في 8.3 |
| دلالة أعلام `C00G`، أرقام تعريف أنواع الإضافات، قيم `registration_state` | مُسمَّاة جزئيًا |
| إصدارات `sync.db`, `chatsettings.db`, `stickers.db`, `commerce.db`, `daily_metrics.db`, `location.db` | غير محسومة |
| الغرض من `files/rc2`, `files/key` | `rc2` مُستنتَج؛ `key` غير محسوم |
| ما إذا كان تسجيل الخروج الأساسي وحده يمحو البيانات المحلية | لم يُتعقَّب |
| سلوك وقت التشغيل، أحجام الملفات، محتويات WAL | تحليل ثابت فقط |

---

## 17. دلتا 2.27.2.2 وإعادة التحقق

تحديث مقابل WhatsApp 2.27.2.2 (إصدار المستهلك؛ versionCode 270200200)، تحليل ثابت فقط، ولم يُختبَر شيء حيًا. المصادر: أقسام إعادة التحقق في `Protocols/local-storage-{schema,prefs,cache,telemetry}` في الدماغ (research archive) (2026-12-30)، وسحب بنية جهاز 2.26.49.6 (أسماء الملفات/الجداول/الأعمدة فقط)، وفحوص مباشرة لـsmali/`strings` في شجرة apktool الخاصة بـ2.27.2.2. معرّفات الأصناف في الأقسام 1-16 هي لـ2.26.41.6 وتتبدّل مع كل بناء؛ لم يُعَد حلّها. يبقى ترويس التقرير على 2.26.41.6: لم تُعَد قراءة جداول وقوائم أعمدة ومعرّفات أصناف الأقسام 2-4 و6-7 مقابل 2.27.2.2، لذا يحمل كل ادعاء مُمَسّ وسمًا مضمّنًا. لا يوجد جذر بيانات لـ2.27.2.2، فالأعداد والأحجام ومحتويات الأدلة هي `unknown` لهذا البناء.

### 17.1 ما تغيّر في 2.27.2.2 (أو منذ 2.26.41.6)

| البند | تقرير 2.26.41.6 | 2.27.2.2 / الأحدث | المستوى |
|------|------------------|------------------|------|
| هدف `startup_migrated_version` | 20 | 21 (مقارنة `0x15` في `WaStartupSharedPreferences`) | found |
| صنف PSK لاستئناف TLS | `WatCache$WsPsk` (34.4) | `com.whatsapp.net.tls13.WtCachedPsk`؛ أُضيفت مصفوفة `certs` إلى JSON | found |
| تخطيط `experiments.bin` | إصدار/عدد u16 LE، بايتات ذيلية غير مُفكَّكة | بايت إصدار، عدّاد وأطوال u16 BE، ذيل CRC32 | found |
| حجم `liblacrimajni.so` | 191 كيلوبايت (34.4) | 163,144 بايت | found |
| `libmlock.so` جديدة (42,048 بايت) | غائبة | تدعم `MLockedFile` لملف Lacrima المُخطَّط | found؛ الغرض inferred |
| المكتبات الأصلية المشحونة | 79 (34.4) / 84 (49.6) | 89 | found |
| ختوم مزامنة ساعة Falco (`libffsingletonmerged.so`، 2,419,144 بايت) | غير منطبق | حُذفت `clocksync.stamp.v2.{boot,tag}` و`stamp_hash_failed` والإشارات إلى `javax/crypto/Mac` و`SecretKeySpec`؛ أُضيفت `meta.bootidentity.v1.{boot_id,boot_start,process_id,tag}` و`stamp_boot_identity_mismatch` و`stamp_boot_start_outside_tolerance` و`stamp_taken_near_boot` و`setClockSyncInBackground`؛ أُضيفت أسباب `edge_transport_*` وهي `_cancelled` و`_network_changed` و`_not_ready` و`_request_refused` و`_retry_refused` و`_timed_out`. ما إذا كان وسم الختم ما زال مُوقَّعًا بمفتاح هو `unknown` | found (سلاسل فقط)؛ التفسير غير معروف |
| أعداد جداول msgstore / غيرها | 306 صنفًا | 332 جدولًا على جهاز 49.6 (+24، ولا شيء محذوف)؛ `wa.db` 107، `status.db` 33، `axolotl.db` 17 | found (جهاز 49.6) |
| `amendment_outbox` | مُدرَج كجدول في `FFLogger.sql` | مخزن outbox منفصل، غائب عن `FFLogger.sql` على جهاز 49.6 | found / الحفظ في ملف unknown |
| ملفات جديدة أو متغيّرة على جهاز 49.6 (غير موجودة في استطلاع 2.26.41.6) | غير منطبق | `events.db`؛ عناصر `files/` هي `DATA_ServerControlledParametersManager.data.v1.com.whatsapp` و`SavedClientParameters.data.cs` و`dynamic_string_bundle.langpack` و`dynamic_string_bundle.adopted.langpack` (سلاسل `dynamic_string_bundle.langpack` الحرفية موجودة في smali 2.27.2.2) و`encrypted_backup.key` و`password_data.key` (مُسلسَل بجافا)؛ حساب ثانٍ تحت `accounts/<id>/`؛ دليل بيانات `mobileconfig` بجيل واحد | found (جهاز 49.6)؛ تخطيط 2.27.2.2 unknown |

### 17.2 أُعيد التحقق منه دون تغيير في 2.27.2.2

| الادعاء | الدليل (2.27.2.2) | المستوى |
|-------|---------------------|------|
| `wa.db` الإصدار 95، `status.db` الإصدار 2، `axolotl.db` الإصدار 40، `companion_devices.db` الإصدار 27 | سلاسل وثوابت الإصدار موجودة في مساعدات قواعد البيانات | found |
| يضبط فاتح msgstore القيمة `PRAGMA synchronous=NORMAL` و`cache_size` من العلم **20777** (`0x5129`)؛ السلسلة `enable-secure-delete/error/not-enabled` موجودة | smali مساعد msgstore | found |
| حجم `thumb_decoded_cache` هو 52428800 (50 ميبيبايت) | الثابت `0x3200000` بجوار اسم المخبأ | found |
| أسماء axolotl ما بعد الكم (`kyber_prekeys`, `next_kyber_prekey_id`, `last_resort_key`, `direct_distribution`, `message_base_key`, `sender_keys`, `signed_prekeys`) | سلاسل smali حرفية | found |
| جداول msgstore `group_root_key_mapping`, `feature_key_store`, `message_quarantine`, `tee_chat_request_table`, `tee_message_info_table`؛ مفاتيح الخصائص `msgtore_db_schema_version`, `MessagesDBHelper_*` | سلاسل smali حرفية | found |
| أسماء ملفات النسخ الاحتياطي/المفاتيح `encrypted_backup.key(_id)`, `password_data.key`, `vault_backup.key`, `prf_derived_root_key`, `secret_code.key`, `chat_transfer_settings.json`, `msgstore-increment-`؛ سلاسل الأخطاء `has-jid-user-mismatch`, `backup-file-crypt15/prefix null` | سلاسل smali حرفية | found |
| مفاتيح التفضيلات `thread_user_secret`, `force_wadb_check`, `pending_repair_gate_suppressed`, `client_static_keypair_pwd_enc`, `signed_prekey_id_seed_migration_completed`, `previously_logged_out_from_primary`, `ohai_key_config`, `critical_event_client_prefs`، مفاتيح `syncd_prefs`، حقول `media_conn` في `route_selector_prefs` | سلاسل smali حرفية (انتقلت سلاسل مفاتيح syncd وToS إلى أصناف أخرى، والسلوك دون تغيير) | found |
| أسماء مسارات المحو `deleteaccountconfirm`, `FilesDeletionUtility`, `removeLoggedOutAccountWithCleanup`, `account_switching`؛ السلسلة الحرفية لترويسة السجل `==== logfile version=` | سلاسل smali حرفية | found |
| `sqlite_vec.db`, `wa_storage_monitoring_data` | سلاسل smali حرفية | found |
| `FFLogger.sql` / `fflogger_health_counters.bin` الخاصة بـFalco تملكها `libffsingletonmerged.so`؛ مجموعة جداول FFLogger دون تغيير مقابل 49.6 | سلاسل أصلية | found |
| آثار بأسلوب WAEnhancer (`wae_stanzas`, `com_waenhancer`, `Unobfuscator*`, `devtrace_logs`) ليست في APK الأصلي | غياب السلاسل في smali وأصول 2.27.2.2 (غياب فقط) | found |

### 17.3 لم يُعَد التحقق منه لـ2.27.2.2

قوائم أعمدة الأقسام 3 و4 و6؛ أعداد الأصناف 306 / 422 / 88؛ أرقام حقول `BackupPrefix` و`BackupMetadata` في 7.2 (حقول proto لا تملك سلاسل حرفية؛ ولا يُظهر فرق proto لـ2.27.2.2 أي تغيير في النسخ الاحتياطي)؛ ثابت فك تشفير `keystore.xml` المسمّى `C0UI.A0X` في 5.1 (خاص بالإصدار، اختُبر على 2.26.36.1 فقط)؛ معرّفات أصناف المحو في القسم 11؛ أحجام الملفات ومحتويات `libs.spo` ومحتويات الأدلة على تثبيت 2.27.2.2.
