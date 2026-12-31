<!-- src-sha1: db1fb0d1893b968bd7bf62d925fdbce2ba888b91 -->
# WhatsApp جذر بيانات التطبيق — تقرير RE كامل
**الإصدار:** 2.26.49.6 | **التاريخ:** 2026-12-31
**النطاق:** خريطة ملفاً بملف لمجلد البيانات الخاص بتطبيق Android (`/data/data/com.whatsapp`): بنية الحسابات المتعددة، عائلات `shared_prefs/`، كل قاعدة بيانات SQLite، و`files/` و`cache/` ومجلدات `app_*` الصغيرة، مع الغرض والكاتب/القارئ ودورة الحياة وفئة الحساسية لكل مدخل. البنية فقط، بلا قيم

---

## 1. نظرة عامة

### 1.1 ما هو هذا التقرير

| البند | التفصيل | المستوى |
|---|---|---|
| المصدر | مسح بنيوي لجذر بيانات مستهلك واحد من 2.26.49.6 (سحب من جهاز مُرَوَّت، 2456 ملفاً في 15 منطقة من المستوى الأعلى، نحو 346 MB) مدموج مع smali الخاص بـ 2.26.49.6. السحب نفسه خاص وليس في هذا المستودع | `found` |
| الطريقة | ثابتة: قائمة الملفات، و`PRAGMA`/`sqlite_master` على نسخ خاصة، وبايتات الترويسة، وأسماء المفاتيح، وقراءة السلاسل ومواقع الاستدعاء في smali. لم تُقرأ صفوف قواعد البيانات ولا قيم التفضيلات | `found` |
| قاعدة الخصوصية | أسماء الملفات والمفاتيح والجداول والأعمدة وصيغها وأحجامها وأدوارها فقط. لا قيم ولا JIDs ولا أرقام ولا رموز ولا مفاتيح ولا نص رسائل ولا بيانات جهات اتصال. الملفات من فئة السرّ تُوصف بدورها | n/a |
| لا شيء `tested` | لا تشغيل حي ولا ادعاء حركة مرور. ادعاءات الكاتب/القارئ `found` حيث يوجد literal لملف/مفتاح/جدول في smali؛ ومعنى الميزة `inferred` حيث تدعمه الأسماء فقط | n/a |
| نطاق الإصدار | المحتوى هو 2.26.49.6. إعادة التحقق لهذا التقرير: نحو 45 literal لأسماء ملفات/قواعد بيانات (القسم 12.2) موجودة في smali المستهلك 2.27.2.2، مما يثبت استمرارية الأسماء فقط، لا المالكين ولا البنية. لم يُمسح Business (`com.whatsapp.w4b`) | `found` (الأسماء) |
| المعرّفات المُعتَّمة | معرّفات بنمط `X/...` و`X.0le` هي محدِّدات 49.6 وتتغير في كل build؛ كل منها مقرون بسلسلة ثابتة أو سلوك. الأصناف ذات أسماء الحزم (`com.whatsapp...`، `androidx...`، `com.facebook...`) ثابتة | n/a |

### 1.2 التخطيط على المستوى الأعلى

| المنطقة (نسبة إلى جذر البيانات) | الملفات | التفصيل في |
|---|---:|---|
| `shared_prefs/` (المستوى الأعلى) | 261 | القسم 3 |
| `accounts/<dir_id>/` (shared_prefs: 158 ملفاً، إضافة إلى databases وfiles وcache وno_backup) | 158 prefs + أشجار | القسمان 2، 3.6 |
| `databases/` (19 قاعدة بيانات + ملفات WAL/SHM/journal المرافقة) | 19 DBs | القسم 4 |
| `files/` (+ `accounts/<id>/files/`) | نحو 1200 | القسم 5 |
| `cache/` (+ `accounts/<id>/cache/`) | 326 | القسم 6 |
| `app_*`، `lib-assets/`، `modules/`، `no_backup/`، `code_cache/`، `app_webview/` | نحو 65 | القسم 7 |
| `app_account_switching/` | 2 | القسم 2.3 |

### 1.3 العلاقة بالتقارير الأخرى

| التقرير | العلاقة |
|---|---|
| `WA_LOCAL_STORAGE.md` | منظور على مستوى الميزة (الجداول والأعمدة الرئيسية في msgstore/wa/axolotl، وcrypt15، وقواعد المسح، 2.26.41.6). هذا التقرير هو جرد الجهاز لكل ملف عند 2.26.49.6؛ ولا يكرر تفاصيل أعمدة الجداول |
| `WA_AB_PROPS.md` | دلالات مخزن `ab-props` وطبقة MobileConfig (`params_map_v4_u*`)، انظر 5.7 |
| `WA_WAM_ANALYTICS.md` | دلالات أحداث WAM وراء تفضيلات القياس عن بعد و`files/wam/` |
| `WA_NATIVE_LIBS.md` | ملفات `.so` الـ 84 في `files/decompressed/libs.spo/` |
| `WA_CLIENT_MOD_DETECTION.md` | بصمة المودات داخل جذر البيانات (القسم 10 هنا) |
| `WA_APPSTATE_SYNC.md`، `WA_ACCOUNT_SECURITY.md`، `WA_LINKED_DEVICE_PAIRING.md` | الدلالات الخاصة بـ `sync.db`، وملفات مفتاح المصادقة/كلمة المرور، و`companion_devices.db` |

### 1.4 فئات الحساسية المستخدمة

| الفئة | المعنى |
|---|---|
| `secret` | مواد اعتماد أو مفاتيح، تذاكر، رموز |
| `identifier` | معرّف لكل تثبيت أو لكل مستخدم، يحمل JID/LID/رقماً |
| `content` | نص مشتق من الرسائل، وسائط، عناوين URL |
| `config` | إعدادات وذاكرات مؤقتة يقودها الخادم أو AB |
| `telemetry` | عدّادات وطوابع زمنية تغذي التحليلات |
| `none` | أصول عامة، ومسك دفاتر عام |

---

## 2. بنية الحسابات المتعددة

### 2.1 الجذور

| البند | النتيجة | المستوى |
|---|---|---|
| الحساب الأساسي | يستخدم المجلدات العادية في المستوى الأعلى `databases/ files/ shared_prefs/ cache/ no_backup/ code_cache/`. قيمة `dir_id` في السجل لديه سلسلة فارغة | `found` (السجل)، `inferred` (القراءة) |
| الحساب الثانوي | يقع تحت `accounts/<dir_id>/{databases,files,cache,no_backup,code_cache,shared_prefs}`. في هذا السحب يحتوي `1013` على بيانات؛ أما `1008` و`1009` فهيكلان فارغان (لم يُسجَّلا قط، والمعرّفات لا تُعاد استخدامها) | `found` |
| غلاف السياق | يغلّف أساس التطبيق السياق الأساسي في `ContextWrapper` وسم السجل فيه `FileSystemInterceptingContextWrapper` (`X/00B`)؛ يعيد توجيه `getFilesDir` و`getCacheDir` و`getCodeCacheDir` و`getNoBackupFilesDir` و`getDir` و`getDatabasePath` و`openOrCreateDatabase` وما شابهها إلى مزوّد بنطاق الحساب (`X/06y`) متى ضُبط علم "ultralight ready" | `found` |
| بُناة المسارات | `X/06y` يبني `<dataDir>/accounts/<dirId>/<cache\|files\|databases>`؛ و`X/59Y` محلِّل للقراءة فقط يُستخدم لفتح ملفات حساب غير نشط؛ و`X/06A` يبني بادئة `accounts/` ويتحقق من `<dir_id>` (أرقام فقط، بحد أقصى 10 بايت) | `found` |
| استثناء DB العامة | `account_switcher.db` (+ `-wal`/`-shm`) مستثناة من التحديد بالنطاق وتبقى في المستوى الأعلى؛ وتنجو من المسح لكل حساب (`deleteDefaultAccountDirectories` يستثنيها) | `found` |
| نموذج العمليات | حساب واحد لكل عملية؛ `AccountSwitchingActivity` تعمل في عمليتها الخاصة `:account_switching`؛ التبديل يعيد كتابة `active_account` ثم يقتل العملية | `found` |
| قراءات الحساب غير النشط | `X/59h` (`AccountSwitchingFileManager`) يفتح `msgstore.db` و`wa.db` و`chatsettings.db` لحساب آخر للقراءة فقط من أجل الإشعارات؛ و`X/55R` يمرّ على `/proc/self` بحثاً عن ملفات محذوفة تحت `accounts/<id>/` (تشخيصي، الدور `inferred`) | `found` / `inferred` |

### 2.2 تحديد الحساب عند بدء التشغيل

| الخطوة | السلوك | المستوى |
|---|---|---|
| 1 | قراءة `app_account_switching/active_account` (أرقام، ويجب أن يكون المجلد موجوداً) | `found` |
| 2 | مفقود أو غير صالح: تحليل `app_account_switching/accounts` واختيار حساب لم يُسجَّل خروجه | `found` |
| 3 | السجل غير قابل للاستخدام: مسح `accounts/<digits>/` بحثاً عن `files/me` مع `shared_prefs/startup_prefs.xml` (أو `.bak`) الذي يدل فيه العدد الصحيح `registration_state` على حساب مسجَّل | `found` |
| عمليات التبديل | دوال `AccountSwitchingContentProvider.call()`: `add_account` و`abandon_add_account` و`switch_account` و`remove_account` و`kill_process`؛ و`accounts.bak` نسخة احتياطية مؤقتة حول عملية تبديل؛ ويوجد ملف نقطة تحقق لاستعادة الانهيار (الاسم غير محسوم) | `found` |

### 2.3 `app_account_switching/`

| الملف | الصيغة | الدور | الكاتب / القارئ | الفئة | المستوى |
|---|---|---|---|---|---|
| `accounts` (354 B) | JSON: `allAccounts` (مصفوفة سلاسل مشفّرة JSON)، `current_max_multi_account_unique_dir_id` (عدد صحيح، يزيد فقط). مفاتيح العناصر على القرص: `dir_id` و`lid` و`jid` و`name` و`username` و`is_external_media_location_user_scoped`؛ والكود يعرف أيضاً `is_logged_out` و`logged_out_timestamp_ms` و`logout_reason` (`USER_INITIATED`، `FORCED_REGISTRATION`) و`paymentsOnboardedLid` | سجل كل الحسابات على التثبيت | `X/19a` (`AccountsRegistryFile/readJson/writeJson`، `AccountSwitchingDataRepo`) يعيد كتابة الملف كله عند الإضافة وتسجيل الخروج والدخول وتغيير الاسم/اسم المستخدم؛ و`X/06A` يمرّ عليه عند البدء | `identifier` | `found`؛ "dir_id الفارغ = الأساسي" `inferred` |
| `active_account` (0 B هنا) | نص، معرّف المجلد | أي حساب يفتحه بدء العملية التالي؛ الفارغ = الأساسي | `X/06A` يقرأه عند البدء، ويُكتب عند التبديل | none | `found` (المسارات)، `inferred` (الفارغ = الأساسي) |

---

## 3. `shared_prefs/`

### 3.1 كيف تُنتَج الملفات

| البند | النتيجة | المستوى |
|---|---|---|
| المصنع | `SharedPreferencesFactory` (`X/03h`، `A05(name)`) يُرجع `LightSharedPreferences` الخاص بـ WhatsApp (V1 `X/0HQ`، V2 `X/08K`، كاتب في الخلفية، خيط جدولة `light-prefs-save-scheduler`، نسخة `.bak`)؛ بعض الأسماء فقط تمرّ عبر `Context.getSharedPreferences` في Android | `found` |
| الصيغة على القرص | XML قياسي لـ Android بنمط `<map>` (string/int/long/float/boolean/set)، فتبدو الملفات كتفضيلات عادية. الملف المفتوح لكن الفارغ هو `<map />` بحجم 65 بايت | `found` (الصيغة)، `inferred` (الفارغ = 65 B) |
| التوجيه | تجاوز `getSharedPreferences` في التطبيق: العملية المعزولة أو "ultralight not ready" تثبّت الاسم على المسار النظامي (`shared_prefs/` في المستوى الأعلى لكل حساب)؛ وإلا فالمصنع، الذي يكتب تحت `shared_prefs/` للحساب النشط | `found` |
| تفضيلات عامة للجهاز | 9 أسماء مرتبطة بـ `files/shared_prefs/`؛ يوجد منها 2 في هذا السحب: `account_switching_session_device_prefs.xml` (65 B) و`ml_retention_device_prefs.xml` (409 B) | `found` (الأسماء)، `inferred` (العضوية) |
| سجل الأسماء | `X/07n` (`SharedPreferenceGuardrailConstants`) يحمل ست مجموعات أسماء، انظر 3.2 | `found` |
| عدّادات الوصول | `X/07w` يحتفظ بـ `getterCounter`/`editorCounter` لكل ملف (قياس الوصول إلى prefs، `inferred`)؛ قائمة الاستثناء تشمل `ab-props` و`ab-props-backup` و`ab-prechatd-props` و`keystore` و`dropped_wam_events` | `found` |
| تحميل مسبق غير متزامن | `X/M1p` (`SharedPrefsAsyncInit`) يقرأ مفتاحاً واحداً من كل من `tos_gating_prefs` و`username_prefs` و`status_prefs` و`stickers` و`wabai_consent_prefs` وغيرها في خيط خلفي | `found` |
| قوالب الأسماء | `com.whatsapp_preferences` هو `com.whatsapp` + `_preferences`؛ وملفات اللواحق `_light` و`_waffle_client_cache` و`_daily_events` تتبع النمط نفسه | `found` |
| فرق الجرد | 87 ملفاً جديداً مقارنة بمسح أقدم من 190 ملفاً، و14 ملفاً أقدم اختفت (حسب الـ research archive) | `found` (حسب الـ research archive)، لم يُعاد العدّ |

### 3.2 مجموعات الحواجز (`X/07n`، 49.6)

| المجموعة | السلوك | أعضاء نموذجيون موجودون في السحب | المستوى |
|---|---|---|---|
| `A02` | `allowAccessDuringAppInit` مفروض تفعيله | `ab-props` و`ab-prechatd-props` و`startup_prefs` و`com.whatsapp_preferences` | `found` |
| `A03` | `allowAccessDuringColdStart` مفروض تفعيله | `com.whatsapp_payment_preferences` و`critical_event_client_prefs` و`companion_mode_prefs` و`anr_shared_prefs` و`accounts_center_registration_prefs` و`scam_detection_prefs` | `found` |
| `A04` | مستثناة من التأكيد الناعم "Too many writes in the file" (الحد 50 تغييراً معلّقاً، `X/08K`/`X/0HQ`) | `network_resources_pref` و`usernames_prefs` و`com.whatsapp_preferences_light` و`status_engagement_daily_preferences_v1` و`com.whatsapp.psa.qp_surface` | `found` |
| `A05` | `MULTI_ACCOUNT_MANAGED_PREFS`: يجب فتحها عبر `MultiAccountSharedPreferencesFactory` (`X/3jn`)؛ والمصنع العادي يطلق التأكيد "Pref not allowed to instantiate using SharedPreferencesFactory" | `meta_saves_prefs` و`hatch_group_agent` و`multi_account_metadata` | `found` |
| `A00`، `A01` | لم يُعثر على قارئ خارج `X/07n`؛ الغرض مجهول | n/a | `unknown` |

### 3.3 الجرد حسب العائلة (`shared_prefs/` في المستوى الأعلى)

كل ملف أدناه فُتح عبر المصنع ما لم يُذكر خلاف ذلك. "empty" = خريطة بحجم 65 بايت وقت السحب (مجموعة المفاتيح مأخوذة من الكود، والدور `inferred`).

#### الإعدادات البعيدة، وAB props، والتجارب، والنماذج

| الملف(ات) | المالك (49.6) | الدور | الفئة | المستوى |
|---|---|---|---|---|
| `ab-props.xml` (422 KB، 8496 مفتاحاً) | `X/07Q` و`X/0CD` و`X/M4h` | مخزن AB props الحي. صفوف `ab_table_*` في `wa_props` ضمن `wa.db` ليست AB props (4.4) | `config` | `found` |
| `ab-props-backup.xml` (405 KB، 8150 مفتاحاً) | `X/M4h` و`X/4ud` و`X/0A2` | آخر لقطة AB سليمة معروفة | `config` | `found` |
| `ab-prechatd-props.xml` (empty) | `X/0CI` | AB props تُجلب قبل اتصال الدردشة | `config` | `found` |
| `ab-private-abprop.xml`، `odml_experiment_integrity.xml` | `PrivateABExpFetcher` (`X/0DX`)، `com.whatsapp.infra.privateexp` | تجارب خاصة (مجهولة الهوية)؛ مسك دفاتر الملح/السلامة لتجربة كشف الاحتيال بالتعلم الآلي على الجهاز | `identifier` | `found`؛ دور الملح `inferred` |
| `groupAbProps.xml` (16 KB، 220 مفتاحاً)، `dynamicString.xml`، `default-cask-metadata.xml`، `early_access_shared_prefs.xml`، `embeds_prefs.xml`، `embeds_model_config_prefs.xml`، `extensions_prefs.xml` | متنوعة | AB props لكل مجموعة، وبيانات وصفية للسلاسل الديناميكية، وبيانات وصفية لسجل مسارات Cask، وعلم الوصول المبكر، وإعدادات نموذج التضمين | `config` | `found` |
| `mc_fetch_tracker.xml` | `MobileConfigFetchCoordinatorImpl` | إصدار ووقت آخر جلب لنقطة نهاية الإعدادات لكل حساب (النقاط `erlang_ep` و`www_ep` و`igserver_ep`) | `config` | `found` |
| `network_resources_pref.xml` (3.3 KB) | منزِّل موارد الشبكة | حالة تنزيل أصول CDN عند الطلب (انظر 5.2) | `config` | `found` |
| `critical_event_client_prefs.xml` | `CriticalEventConfigManager` (`X/3jy`) | جدول أخذ عينات العميل لسجلات الأحداث الحرجة؛ يُمسح عند ترقية التطبيق (`build_version`) | `config` | `found` |
| `BaseXGBRankerModelManager.xml`، `ml_prefs.xml`، `integrity_ai_model_config.xml`، `integrity_ai_telemetry.xml` | مديرو نماذج ML | ذاكرة مؤقتة لنموذج ترتيب Status ML؛ بيان مجموعة نماذج السلامة على الجهاز (digests، مواقع CDN) | `config` | `found` |
| `ohai_key_config.xml`، `bot_pki_crl_prefs.xml` | `WaOhaiClient`، bot PKI | ذاكرة مؤقتة لإعداد مفتاح OHTTP HPKE؛ ذاكرة مؤقتة لقائمة إبطال شهادات bot/AI (بيانات عامة) | `config` | `found` |
| `bloks.xml`، `bloks_device_gpu_memory.xml` | Meta Bloks | فهرس ذاكرة القرص المؤقتة لواجهة UI يقودها الخادم، وتقدير ذاكرة GPU | `config` | `found` |

#### الهوية، والتسجيل، والمصادقة، والربط

| الملف(ات) | المالك (49.6) | الدور | الفئة | المستوى |
|---|---|---|---|---|
| `startup_prefs.xml` (3.5 KB، 56 مفتاحاً) | `WaStartupSharedPreferences` (`X/08J`)، مفتاح المخطط `startup_migrated_version` (إصدار التهيئة 21) | حالة التهيئة المبكرة: آخر إصدار تطبيق بدأ، وأعلام الترقية/الفحص القسري (`force_db_check`، `force_backup_check`)، و`registration_state`؛ ويُحلَّل يدوياً أيضاً لحسابات أخرى (`X/X4V`) | مختلطة | `found` |
| `reg_prefs.xml` (25 مفتاحاً)، `register_phone_prefs.xml`، `registration.verifyphone.VerifyPhoneNumber.xml`، `registration.app.*` (2، empty) | `RegistrationSharedPreferences` (`X.0DA`)، مفتاح المخطط `reg_migrated_version` | حالة تدفق تسجيل رقم الهاتف (طلب الكود، OTP، ترويج passkey، الرمز) | `identifier` | `found` |
| `keystore.xml` (2 KB) | `AuthKeyStore`/`ServerStaticKeyStore` (`X.17A`)، التدوير `X.M4u` | زوج مفاتيح Noise الثابت للعميل في نسختين مشفّرتين (اسم مستعار AES في Android Keystore ونسخة مشتقة من كلمة المرور)، ومفاتيح الخادم الثابتة المثبّتة (كلاسيكية وPQ)، وحالة التدوير | `secret` | `found` |
| `wacrypto.xml` | `X/4nm` | العلم `signed_prekey_id_seed_migration_completed` (معرّفات signed prekey القائمة على البذرة) | `config` | `found` |
| `consent.xml`، `age_experience_prefs.xml`، `tos_gating_prefs.xml`، `security_prefs.xml` | `WaConsentStore`، هدف ترحيل `X/08J` | موافقة العمر/تاريخ الميلاد، وأعلام تجربة العمر، وبوابة ToS، ومفاتيح الخصوصية (defense mode، كشف التنصت) | `identifier`/`config` | `found` |
| `username_prefs.xml`، `usernames_prefs.xml`، `push_name_banner.xml`، `contacts.xml` | ميزات اسم المستخدم | حالة اسم المستخدم، ولافتة push-name، وذاكرة مؤقتة للاسم الخاص | `identifier` | `found` |
| `companion_mode_prefs.xml`، `mft_trusted_device_prefs.xml`، `wa_tethered_epoch1.xml`، `wa_tethered_shortcake_recovery.xml` (empty) | `WhatsappTrustedDeviceRegistrar`، كود الرفيق المقيَّد | حالة وضع الرفيق، وذاكرة تسجيل الجهاز الموثوق، وepoch المقيَّد / استعادة Shortcake | `config` | `found` |
| `multi_account_metadata.xml` | `MultiAccountSharedPreferences` (`X/58J`، `X/44X`) | `badge_count` و`last_active_timestamp_ms` و`unread_messages_count` و`last_buzzed_timestamp_ms`؛ تُقرأ عبر الحسابات لقائمة المبدِّل | `identifier` | `found` |
| `canonical_ent_credentials.xml`، `canonical_ent_auth_v2_*` (2)، `fb_credentials_prefs.xml` (27 KB)، `foanative_sharedprefs.xml`، `account_linking_prefs.xml`، `accounts_center_registration_prefs.xml` | `X/17L`، `X/17I` (`FBCredentialsStore`)، `X/Lis` | ذاكرات مؤقتة لربط حسابات Meta/Facebook واعتمادات canonical-entity؛ حالة ربط Accounts Center؛ مخطط التشفير `inferred` من سلاسل السجل | `secret`/`config` | المالك `found` |
| `acs_ohai_single_use_token_pool.xml`، `acs_token_WA_<Name>.xml` (14 ملفاً، واحد لكل حالة استخدام) | `AcsTokenRepository` (`X/X37`، `X/XST`) | رموز ACS أحادية الاستخدام ولكل حالة استخدام لطلبات OHAI/المعالجة الخاصة | `secret` | `found` |
| `com.google.android.gms.appid.xml`، `com.google.firebase.messaging.xml`، `FirebaseHeartBeat<b64>+<b64>.xml` | SDKs لـ Firebase/GMS | مخزن instance-id/رمز FCM، وعلم تهيئة المراسلة، ونبض SDK | `secret` (appid)، `telemetry` | `found` |
| `tee_prefs.xml`، `hatch_*` (انظر عائلة AI) | عميل TEE | حالة عميل OHTTP/TEE | `config` | `found` |

#### حالة التطبيق الرئيسية، والنسخ الاحتياطي، والترحيل

| الملف(ات) | المالك (49.6) | الدور | الفئة | المستوى |
|---|---|---|---|---|
| `com.whatsapp_preferences_light.xml` (38.7 KB، 276 مفتاحاً) | `WaSharedPreferences` | مخزن حالة التطبيق الرئيسي؛ ويحمل أيضاً هاشات بيان `downloadable_*` وأسراراً أخرى بحسب الدور | مختلطة، تحتوي `secret` | `found` |
| `com.whatsapp_preferences.xml` (14 مفتاحاً) | تفضيلات النظام الافتراضية | تفضيلات التطبيق الافتراضية | مختلطة | `found` |
| `backup_prefs.xml` (3.1 KB)، `backup_ui_prefs.xml` (empty)، `vault_backups.xml` | `X/1Se`، `X/Ljb`، `X/M3P` | حالة النسخ الاحتياطي على Google Drive والمحلي، وأعلام UI، وحالة vault (تفريغ الوسائط) | `config` | `found` |
| `chat_transfer_prefs.xml`، `migration_export.xml`، `nc_prefs.xml`، `nc_cannot_restore_prefs.xml` (empty)، `contacts_restore_state.xml`، `contact_sync_prefs.xml` | كود النقل/التصدير/نسخ جهات الاتصال الاحتياطي | حالة النقل بين الأجهزة؛ ذاكرة مؤقتة لمعاملات مفتاح التصدير عبر المنصات؛ حالة نسخ/استعادة جهات الاتصال الأصلية؛ مؤقتات مزامنة جهات الاتصال | `config` | `found` |
| `route_selector_prefs.xml` (1.2 KB) | `RouteSelector` (`X.0cZ`) | نتيجة `media_conn` المخزنة مؤقتاً لاختيار مضيف الوسائط | `config` | `found` |

#### المراسلة، والمجموعات، وStatus، والملصقات، وواجهة المستخدم

| الملف(ات) | الدور | الفئة | المستوى |
|---|---|---|---|
| `block_reasons_prefs`، `report_reasons_prefs`، `broadcast_capping_pref_file`، `disappearing_mode_prefs`، `scheduled_message`، `events_prefs`، `events_unread_prefs`، `group_bulk_add`، `group_preferences`، `group_status_end_card_prefs`، `group_member_tag_companion_device_capabilities`، `regregistration_recovery` | ذاكرات مؤقتة وعدّادات لكل ميزة (قائمة أسباب الحظر، أسباب الإبلاغ، PSA الحد من البث، الوضع المؤقت، الرسائل المجدولة، Events، الإضافة الجماعية للمجموعة، بطاقة نهاية حالة المجموعة، استعادة وسم عضو المجموعة بعد إعادة التسجيل) | `config`/`identifier` | `found` |
| `status_prefs` (17 مفتاحاً)، `status_ranking_prefs` (9 مفاتيح)، `status_client_prefs`، `status_logged_qp_events`، `updates_tab_prefs`، `chat_theme_save_audience` (empty) | حالة Status وتبويب Updates، وإحصاءات نموذج الترتيب وطوابع أوقات التشغيل، وإزالة تكرار أحداث QP | `config`/`telemetry` | `found` |
| `stickers.xml` (16 مفتاحاً)، `pref_sticker_shared_file`، `music_prefs`، `newsletter_prefs`، `imagine_session`، `ptt_prefs` (empty)، `preloads_prefs` (empty) | عدّادات منتقي الملصقات وأعلام الترحيل، والموسيقى، والقنوات، وحالة جلسة imagine | `telemetry`/`config` | `found` |
| `settings_preference`، `interop_ui`، `interop_badge_prefs`، `badging_pref_file`، `pixel_besties`، `bug_reporting_pref_file`، `conversation_feature_usage_prefs`، `nudge_impressions`، `p2p_pills_thread_entry_point`، `unseen_marketing_message_count`، `not_interacted_marketing_message_count`، `marketing_opt_out` | حالة UI: الإعدادات، وذاكرة وشارة واجهة interop في الاتحاد الأوروبي، وشارة المشغّل، وسطح تكامل خاص بـ Pixel، والتلميحات، والتنبيهات، وعدّادات التسويق | `none`/`config` | `found` |
| `user_notice_prefs`، `user_notice_cms_prefs` (empty)، `privacy_disclosure_store.xml` (354 KB، 143 مفتاحاً)، `privacy_disclosure_icon_attempts` (empty)، `privacy_highlight` (empty) | حالة إشعار المستخدم / الإفصاح عن الخصوصية؛ المخزن يحمل سجلات لكل إفصاح وعدّادات `repeat_last_index_<id>` / `repeat_last_ts_<id>` (الملفات في 5.2) | `config` | `found` |

#### المكالمات، والوسائط، والشبكة

| الملف(ات) | الدور | الفئة | المستوى |
|---|---|---|---|
| `voip_prefs.xml` (4.5 KB، 35 مفتاحاً)، `ongoing_call_prefs`، `voip_time_series_pref` (empty)، `unacked_call_stanzas` (empty)، `voicemail_pref` (empty)، `outgoing_offer_tracker` (empty) | ذاكرة مؤقتة لقدرات الكاميرا/الصوت/الترميز (`voip_camera_info_<id>_api_2`، أعلام الترميز)، ومسك دفاتر المكالمة السابقة، وتلميحات فحص المكالمات، وتقييم المكالمة | `config`/`telemetry` | `found` |
| `media_bandwidth_shared_preferences_new` / `_v2` / `_v4` (9.7 KB)، `media_daily_usage_preferences_v1` (4.8 KB)، `media_experience_id_daily_event_preferences`، `media_engagement_daily_preferences_v1` (empty)، `media_user_engagement_daily_preferences` (empty)، `offline_resume_metrics` (empty)، `delay_handler_shared_preferences_v1` (empty) | حالة مقدِّر عرض النطاق (`BandwidthManagerV4`، `X.1II`، المخزن `X.1LN`؛ ثلاثة أجيال تتعايش)، ومراكمات الاستخدام اليومي للوسائط، وحالة معالج التنزيل المؤجل | `telemetry`/`config` | `found` |
| `ntp-scheduler.xml` | حالة مهمة مزامنة الساعة عبر NTP | `config` | `found` |

#### الأعمال، والتجارة، والمدفوعات، والإعلانات

| الملف(ات) | الدور | الفئة | المستوى |
|---|---|---|---|
| `biz_opt_out`، `biz_integrity_logger`، `biz_integrity_logger_settings`، `biz_integrity_signals_rate_limit_store`، `bizIntegrityTelemetry` (سر thread-id)، `com.whatsapp.biz.analytics_biz_intent_store`، `com.whatsapp_business_directory`، `pref_business_mm_disclosure` | عدّادات تفاعل الأعمال، وحد معدل جلب إشارات السلامة، وحالة بحث الدليل (نص الموقع، `PII`)، ووقت مزامنة الانسحاب | `telemetry`/`secret` (واحد) | `found` |
| `WAMO_PREFERENCES.xml` (9 مفاتيح)، `wamo_afs_pref`، `wamo_media_expiration_preferences`، `wabai_consent_prefs` (الثلاثة empty) | تفضيلات إعلانات/تحقيق دخل Wamo (`X/J2d`) | `config` | `found` |
| `ctwa_deeplink_rendering_content`، `ctwa_user_journey_metadata`، `entry_point_conversions_for_sending` (كلها empty) | مخازن Click-to-WhatsApp مفهرسة بـ JID للأعمال (الأساس `X/5qg`، `JidKeyedDoubleWriteSharedPreferencesStore`؛ القيمة = JSON المحوِّل) | `identifier` | `found` |
| `com.whatsapp_payment_preferences`، `payment_daily_usage_preferences`، `payment_handle_prefs`، `vpa_daily_prefs`، `vpa_payment_handle_prefs`، `vpa_txn_prefs`، `hybrid_payment_methods_used`، `qr_code_daily_prefs`، `qr_code_txn_prefs` | تفضيلات متعلقة بالمدفوعات (كلها empty هنا: المدفوعات غير مفعّلة على الجهاز) | `config` | `found` |
| `com.whatsapp.psa.qp_surface.xml` (19 مفتاحاً) | حالة ظهور سطح Quick Promotions (الحمولات في `qp_payload.db`) | `telemetry` | `found` |

#### Meta AI، وHatch، وMuse، والمعالجة الخاصة

| الملف(ات) | الدور | الفئة | المستوى |
|---|---|---|---|
| `bonsai_prefs`، `meta_ai_prefs`، `meta_ai_read_only_decision`، `private_ai_prefs`، `ai_subscription_prefs` (`AiSubscriptionUsageRepository`)، `nova_promo_eligibility`، `subscription_pref_file`، `subscription_ui_prefs` | ToS لـ Meta AI ووقت جلب أوامر bot، وقرار AI للقراءة فقط، وحالة private-AI، وذاكرة اشتراك Meta AI المؤقتة | `config` | `found` |
| `hatch_abra_token_prefs`، `hatch_approval_notification_prefs`، `hatch_device_node`، `hatch_muse_network_status`، `hatch_option_selections_prefs`، `hatch_pairing_prefs`، `hatch_peer_pairing_prefs`، `hatch_peer_pairing_card_states`، `hatch_seen_artifacts_prefs`، `hatch_linked_status_prefs`، `hatch_primary_feature_reads`، `hatch_primary_feature_values`، `jarvis_workspace_link_prefs`، `muse_channel_status`، `muse_chat_list_fab`، `muse_default_assistant_primary_feature` | متتبعات عقدة الجهاز والاقتران والموافقة والمخرجات لـ Hatch (منصة وكلاء Meta AI، `com.whatsapp.hatch.*`)؛ معظمها empty وتُنشأ بكسل وتُمسح عند فك الربط أو تغيير الحساب. `hatch_abra_token_prefs` يحمل رمزاً مشفراً مرتبطاً بـ `owner_lid` (`ciphertext`، `iv`) | `secret` (رمز abra)، `none` | `found` (المالكون)، مجموعات المفاتيح من الكود |

#### عدّادات القياس عن بعد والسلامة

| الملف(ات) | الدور | الفئة | المستوى |
|---|---|---|---|
| `chatCounts.xml`، `consumer_disclosure_events.xml`، `bizIntegrityTelemetry.xml` | عدّادات WAM لكل دردشة؛ يحمل كل منها سر thread-id (مفتاح HMAC مستعار الهوية) | `telemetry` + `secret` | `found` |
| `chat_display_name_logging`، `chat_message_engagement_pref`، `conversationSketch`، `core_health_event_pref_file`، `app_health`، `time_spent_prefs`، `time_spent_logging_prefs`، `thread_switch_counter`، `single_emoji_message_daily_logging_pref`، `soccer_ball_reaction_animation_prefs`، `status_engagement_daily_preferences_v1`، `transcription_daily_logger`، `daily_metrics_prefs`، `epl_alpha_daily_prefs`، `field-stats-events-sampling`، `http_logging_reliability` | عدّادات يومية ولكل جلسة تغذي أحداث WAM (عدة منها empty) | `telemetry` | `found` |
| `thread_interaction_<Type>ThreadInteractionData.xml` (7: Ai، Biz، CoreConsumer، Integrity، Notification، PrivateIntegrity، Voip)، `thread_interaction_at_creation_store`، `thread_interaction_conf`، `thread_interaction_p2p_read_rate` (22 KB) | قياس التفاعل لكل دردشة، كائن واحد لكل دردشة؛ قوائم الحقول تقابل أحداث `wam_thread_interaction_data_*` | `telemetry` | `found` |
| `receiver_logging_daily_harm` (17 KB)، `receiver_logging_harm_config`، `receiver_logging_unprocessed_notifications` (empty)، `scam_detection_prefs`، `integrity_ai_*` | خط أنابيب إشارات الضرر من جهة المستلم، وكشف الاحتيال على الجهاز | `telemetry` | `found` |
| `wam_prefs`، `wafalco`، `anr_shared_prefs`، `lacrima`، `notif_flow_orphan_tracker` (empty) | عدّادات تهيئة WAM/Falco، وحالة رفع ANR/الانهيارات، ومكتبة جلسات الانهيار Lacrima (`com.facebook.errorreporting.lacrima`) | `telemetry` | `found`؛ معنى `no_init` في `wafalco` `inferred` |

#### تفضيلات SDKs من طرف ثالث (ليست كود WhatsApp)

| الملف | المالك | المستوى |
|---|---|---|
| `AwOriginVisitLoggerPrefs.xml`، `WebViewChromiumPrefs.xml` | Chromium / مزوّد Android System WebView | `inferred` |
| `GeoMonitoringSharedPref.xml`، `com.google.geo_sdk.PREFERENCES_FILE.xml`، `com.google.maps.api.android.lib6.drd.PREFERENCES_FILE.xml` | SDK الخرائط/الجغرافيا من Google يعمل من GMS (ليس في كود APK) | `inferred` |
| `com.google.mlkit.internal.xml` | معرّف نسخة SDK لـ ML Kit | `found` |
| `FirebaseHeartBeat*`، `com.google.android.gms.appid`، `com.google.firebase.messaging` | Firebase / GMS | `found` |

### 3.4 ملفات prefs من فئة السرّ (الدور فقط)

| الملف | دور السرّ |
|---|---|
| `keystore.xml` | نسخ زوج مفاتيح Noise الثابت للعميل، ومفاتيح الخادم الثابتة المثبّتة |
| `acs_token_WA_*`، `acs_ohai_single_use_token_pool` | رموز ACS / أحادية الاستخدام |
| `canonical_ent_credentials`، `fb_credentials_prefs` | ذاكرات مؤقتة لاعتمادات حساب Meta |
| `com.google.android.gms.appid` | مخزن FCM / instance-id |
| `chatCounts`، `consumer_disclosure_events`، `bizIntegrityTelemetry` | أسرار HMAC لـ thread-id |
| `hatch_abra_token_prefs` | رمز Abra مشفّر |
| `com.whatsapp_preferences_light` | يحتوي أسراراً ضمن 276 مفتاحاً |

### 3.5 غرائب

| الغريبة | التفصيل | المستوى |
|---|---|---|
| A/B props ليست في `wa.db` | تعيش في `ab-props.xml` (المخزن `X/07Q`)؛ وصفوف `ab_table_*` في `wa_props` هي نقطة تحقق إعادة بناء دفتر العناوين (`AbTableInitStore`)؛ و`ab_table_init_prefs.xml` لم يعد موجوداً | `found` |
| ثلاثة أجيال لعرض النطاق | `media_bandwidth_shared_preferences_new` و`_v2` و`_v4` تتعايش؛ الحالي هو `_v4` فقط (`BandwidthManagerV4`) | `found` (v4)، `inferred` (البقية قديمة) |
| الخرائط الفارغة هي مفاتيح يمكن للكود كتابتها | كثير من الملفات بحجم 65 بايت مخازن تُنشأ بكسل؛ غياب المفاتيح ليس غياب الميزة | `inferred` |
| prefs غير محسومة | `force_wadb_check` يُقرأ من ملف prefs مجهول؛ ولم يُتتبَّع أثر أعلام الإعداد `A00`/`A02`/`A03` داخل منشئ light-prefs | `unknown` |

### 3.6 التوأم لكل حساب (`accounts/1013/shared_prefs/`، 158 ملفاً)

| الحقيقة | التفصيل | المستوى |
|---|---|---|
| التداخل | 155 اسماً موجوداً في النطاقين، و106 في المستوى الأعلى فقط، و3 فقط تحت `accounts/1013` | `found` |
| القراءة | الحساب النشط وقت الالتقاط كان الأساسي، فالمستوى الأعلى هو "نطاق الأساسي + العام + المسار النظامي"؛ وأفضل تفسير لمعظم الأسماء الموجودة في الجذر فقط هو "الحساب 1013 لم يستخدم الميزة قط" | `inferred` |
| تغطية التوأم | من ملفات `acs_token_*` الـ 14 لا يملك توأماً للحساب إلا `acs_token_WA_StatusMusic.xml`؛ وأحجام التوائم لكل ملف في الـ research archive | `found` |
| `no_backup` | `accounts/1013/no_backup/` لا يحمل إلا `com.google.android.gms.appid-no-backup` (0 B) | `found` |
| قارئو الحسابات المتقاطعة | `multi_account_metadata.xml` و`startup_prefs.xml` (أسماء المفاتيح `registration_state` و`push_name` و`self_user_name`) لحساب غير نشط تُقرأ دون التبديل إليه | `found` |

---

## 4. `databases/`

### 4.1 الجرد

كلها تُفتح عبر مساعدات التطبيق مع تفعيل WAL (`X/0h0`، و`X/0h1` "SchemaApiSQLiteOpenHelper" يستدعي `setWriteAheadLoggingEnabled(true)`) ما لم يُذكر خلاف ذلك. "acct" = توجد نسخة في `accounts/<id>/databases/`.

| قاعدة البيانات | النطاق | `user_version` | الدور | المساعد (49.6) | الفئة | المستوى |
|---|---|---:|---|---|---|---|
| `msgstore.db` | acct | 1 | الرسائل، والدردشات، والمجموعات، والمكالمات، والمدفوعات، والقنوات (4.2) | `X/0GH` | `content` | `found` |
| `wa.db` | acct | 95 | جهات الاتصال، وقوائم الحظر، وملفات الأعمال/البوتات، وprops (4.3) | `X.0le` | `identifier` | `found` |
| `axolotl.db` | acct | 40 | حالة Signal/PQ: الهويات، وprekeys، وkyber prekeys، والجلسات، ومفاتيح المرسل، وطوابير stanza الواردة | `X/FX8`، `X/0h2` | `secret` | `found` |
| `sync.db` | acct | 54 | مجموعات ومعالجات مزامنة حالة التطبيق، والمعالجات المعلّقة، وحالة مزامنة السجل، ورسائل الأقران، وأخطاء إعادة رفع الوسائط | `X/26g` | قريبة من `secret` | `found` |
| `status.db` | acct | 2 | مخزن Status (القصص) منفصل عن msgstore | `X/1rX` | `content` | `found` |
| `stickers.db` | acct | 53 | الحزم المثبتة/القابلة للتنزيل/من طرف ثالث، والأخيرة، وبحث ملصقات الصورة الرمزية، وأصوات الملصقات | `X/6IL` | `identifier` | `found` |
| `media.db` | acct | 29 | إحصاءات مهام الوسائط، وحالة تنزيل Express Path، وأعلام المذكرات الصوتية المسودة، وخريطة معرّفات الوسائط المشتركة، وسجل البحث | `X/0na` | `identifier` | `found` |
| `events.db` | acct | 20 | ذاكرة Events المؤقتة (بنمط التقويم، RSVP)؛ تُحذف وتُعاد عند الترقية/خفض الإصدار | `X/6IK` | `identifier` | `found` |
| `location.db` | acct | 2 | حالة مشاركة الموقع المباشر (`location_sharer` و`location_cache` و`location_key_distribution`) | `X/6IJ` | `identifier` | `found` |
| `payments.db` | acct | 5 | ذاكرة المدفوعات المؤقتة (`methods` و`contacts` و`tmp_transactions` و`receipts`) | `X/6IM` | `identifier` | `found` |
| `qp_payload.db` | acct | 1 | حمولات Quick Promotions (`quick_promotion_payload`) | `X/6IC` | `config` | `found` |
| `chatsettings.db` | acct | 1 | إعدادات المظهر/الإشعارات لكل دردشة (`settings` و3 جداول أخرى) | `X/0ha`، المخزن `X/0hK` | `identifier` | `found` |
| `commerce.db` | acct | 1 | سلة الأعمال من جهة المشتري والعروض المطبقة (5 جداول) | `X/6IA`، `X/LZM` | `identifier` | `found` |
| `companion_devices.db` | acct | ثابت الكود 27 | قائمة الأجهزة المرتبطة، والقدرات، وحدود مزامنة السجل (4 جداول) | `X/1RR`، `X/6IN` | `identifier` | `found` |
| `daily_metrics.db` | acct | 9 | مراكمات التحليلات اليومية (13 جدولاً؛ و14 في نسخة الحساب، الإضافي `updates_tab_daily`) | `X/6IE` | `telemetry` | `found` |
| `_jobqueue-WhatsAppJobManager` | acct | 1 | طابور مهام دائم (`queue(_id, item, encrypted)`)، rollback journal، ليس WAL | `X/Evu`، `X/Exv` | `content` | `found` |
| `backup.db` | global | 0 (الترويسة؛ الإصدار في `backup_props`) | جرد النسخ الاحتياطي السحابي ومسك دفاتر تفريغ الوسائط (vault) (`backups` و`local_files` و`remote_files` و`offloaded_media`) | `X/26h` | `config` | `found` |
| `account_switcher.db` | global | 4 | صندوق إشعارات الحسابات غير النشطة (`notifications`، `props`) | أصناف إشعارات الحسابات المتعددة | `identifier` | `found` |
| `emojidictionary.db` | global | 1 | فهرس بحث كلمات الإيموجي المفتاحية (`emoji_search_tag`) | `X/6I4`، `X/7RA` | `none` | `found` |
| `com.google.android.datatransport.events` | global | 5 | مخزن أحداث Google Transport SDK دون اتصال (ML Kit، تسجيل FCM، `GDT_CLIENT_METRICS`)، rollback journal | Google SDK (`X/02Y`، `X/031`) | `telemetry` | `found` |
| `no_backup/androidx.work.workdb` | لكل حساب (غريبة مسار) | 23 | قاعدة مهام WorkManager (`WorkSpec` و`WorkTag` و`WorkName` و`Dependency`...) | AndroidX Room | `config` | `found` |

### 4.2 حاوية `msgstore.db`

| الحقيقة | التفصيل | المستوى |
|---|---|---|
| الصيغة | SQLite 3 عادية غير مشفّرة، UTF-8، `page_size` 4096، `auto_vacuum` 1 (من يضبطه: `unknown`)، `application_id` 0؛ والكود يعامل الملف الذي يبدو مشفراً كخطأ | `found` |
| السجل (Journal) | WAL (`-wal`، `-shm`)؛ وضع WAL يأتي من الافتراضي في المنصة لـ `SQLiteOpenHelper` (دون استدعاء صريح)، `inferred`؛ و`-journal` القديم يُعالَج للتنظيف فقط | `found` / `inferred` |
| Pragmas الفتح | `synchronous=NORMAL` و`cache_size=<n>` و`secure_delete=1` | `found` |
| إصدار المخطط | `user_version` 1، لا يُستخدم قط للترحيل؛ و`onUpgrade` يسجّل ويستدعي `onCreate` | `found` |
| الترحيل | تصريحي وعديم الأثر عند التكرار: 445 صنف وحدة مخطط (`X/0LV`: جداول وفهارس ومشغّلات) تتوفّق عند كل فتح؛ الأعمدة المفقودة عبر `ALTER TABLE ADD`، وNOT NULL دون افتراضي مرفوض؛ ومفتاح props يحمل هاش المخطط | `found` |
| حجم المخطط | 333 جدولاً في `sqlite_master` (332 للمستخدم + `sqlite_sequence`)، و279 فهرساً، و445 مشغّلاً، و4 views (`available_message_view` و`chat_view` و`deleted_messages_view` و`deleted_messages_ids_view`) | `found` |
| لا مفاتيح أجنبية | التنظيف بمشغّلات `BEFORE DELETE` المسماة `<parent>_bd_for_<child>_trigger` (147 على `message`، و29 على `chat`) | `found` |
| سجل النسخ الاحتياطي | 36 جدولاً تحمل `<table>_insert\|update\|delete_for_backup_changes_trigger` تُلحق (`operation`، `table_name`، `table_row_id`) إلى `backup_changes`؛ والنسخ التزايدي يصدّر الصفوف المتغيرة | `found` |
| السلامة/الإصلاح | `X/0Fl` (`msgstore-manager/checkhealth`، الحجر، `deleted-corrupt-db`)، `X/0FE` (`MessageStoreLifecycleManager`) | `found` |
| الحساسية | نص الرسائل الصريح، ورسم جهات الاتصال، ومفاتيح الوسائط، و`feature_key_store`، ونسخة FTS الصريحة: الملف كله `secret` | `found` |

عائلات الجداول (الـ research archive يوثّق 166 + 167 = 333 جدولاً في نصفين؛ أعداد العائلات أدناه من النصف الثاني؛ أسماء فقط، وتفاصيل كل جدول في الـ research archive):

| العائلة | أمثلة |
|---|---|
| دفتر العناوين والهوية | `jid` و`jid_map` (PN إلى LID) و`jid_user_metadata` و`lid_display_name` و`lid_chat_state` و`lid_pn_learn_state` |
| الدردشات، والمسودات، والتسميات | `chat`، وجداول حالة كل دردشة، والمسودات، والتسميات/القوائم |
| الأعمال | الوكلاء، ورسائل الغياب، والكلمات المفتاحية، وجداول interop |
| نواة الرسالة والجداول الجانبية | `message` والتوابع لكل رسالة، ورسائل الوضع المؤقت والخصوصية، والحمولات المصنّفة (الموقع، الأحداث، التجارة، الدعوات، المكالمات) |
| الوسائط | `message_media`، والصور المصغّرة، وبيانات الوسائط الوصفية (5 جداول) |
| الإضافات | التفاعلات، والتصويتات، والتثبيتات، والإيصالات (8 جداول إيصالات/أجهزة) |
| المجموعات وحالة مفتاح المرسل | جداول المجموعات، ومسك دفاتر مفتاح المرسل |
| المكالمات وMeta AI/البوتات | سجلات المكالمات، وجداول bot/AI (TEE/Private AI والخيوط: 7) |
| المدفوعات والتقسيمات | 14 جدولاً (رسائل الدفع، `pay_transaction`، التقسيمات) |
| الاستطلاعات | 10 جداول |
| الرسائل المقتبسة (الردود) | 18 جدولاً |
| رسائل النظام | 34 جدولاً (`message_system*`) |
| امتدادات الحمولة | 31 جدولاً (النص، القوالب، التفاعلي، جهات الاتصال، الملصقات) |
| Newsletters (القنوات) | 12 جدولاً |
| Status | 9 جداول |
| البحث النصي الكامل | جداول FTS4 والجداول الظلية |
| سجل النسخ الاحتياطي والبنية التحتية | `backup_changes`، وجدولا بنية تحتية |

نحو 40 مدخلاً ضمن قوائم "غير المحسوم" في وثائق msgstore لم يُعثر لها على صنف مخزن بالاسم الحرفي (الدور من الأعمدة فقط، `inferred`)، مثل `chat_future_proof_signal` و`broadcast_chat_details` و`agent_chat_assignment` و`agent_devices` و`away_messages` و`keywords` و`message_invoice` و`invoice_transactions` و`call_unknown_caller` و`ai_agentic_metadata`.

### 4.3 حاوية `wa.db`

| الحقيقة | التفصيل | المستوى |
|---|---|---|
| الشكل | `user_version` 95، `page_size` 4096، WAL؛ 108 جداول (94 عادياً + 12 من دواخل FTS4 + `android_metadata` + `sqlite_sequence`)، و115 فهرساً، و26 مشغّلاً؛ و27 جدولاً تستخدم AUTOINCREMENT | `found` |
| الفاتح | `X.0le` (`WaDatabaseHelper`، "contacts database")، literal الإصدار 95؛ و`onDowngrade` يستدعي `onCreate` | `found` |
| المخطط | تصريحي: أصناف مسجِّلة لكل جدول (546 عبر كل قواعد التطبيق) تغذي نموذج مخطط يوفّقه `X.0e9`. صف البصمة `wa_props.wa_db_schema_version` = `ConsumerBeta-<32 hex>` (ثابت APK)؛ وعدم التطابق يطلق توفيقاً كاملاً في معاملة واحدة | `found` |
| فحص قسري | القيمة المنطقية `force_wadb_check` (ملف prefs مجهول) تفرض التوفيق | `found` (المفتاح)، `unknown` (الملف) |
| ترقية قديمة | switch في `onUpgrade` (3..94) يُسقط في الغالب الجداول المشتقة: wa.db تُعامل كقابلة لإعادة البناء | `found` |
| التلف | `onCorruption` يحذف عبر منسّق إزالة DB ويعيد الإنشاء؛ وتُعاد بناء جهات الاتصال بمزامنة جهات الاتصال | `found` |
| المشغّلات | مفاتيح أجنبية ناعمة بسلسلة JID (دون FKs معلنة): BEFORE DELETE على `wa_contacts` يتتالى إلى صفوف ملف الأعمال ومشرفي المجموعة وإشارات الثقة وFTS؛ وBEFORE UPDATE عند تغيير `jid` يعيد ترميز `wa_biz_profiles` و`wa_coex_properties` و`wa_org_contacts` (مسار PN إلى LID) | `found` |
| النسخ الاحتياطي | `WaDatabaseBackupProducer` (`X.KQL`) ينسخ فقط `group_membership_approval_requests` و`group_membership_form_submissions` و`wa_trusted_contacts` و`wa_trusted_contacts_send` إلى `wa-backup.db` منفصلة (موقع التجهيز `unknown`؛ غير موجودة في السحب) | `found` / `unknown` |
| `wa_props` | مخزن مفتاح/قيمة عام: بصمة المخطط، ونقطة تحقق دفتر العناوين (`ab_table_*`)، وأعلام ترحيل LID، وأعلام تنظيف لمرة واحدة، ومفاتيح `canonical::` و`tee::` (ذاكرة رمز TEE ACS، وتفضيل المرحِّل، وJSON إعداد OHTTP الموقَّع)، و`read_self_watermark_last_sent_sts::<chat jid>`، وذاكرات مؤقتة لاستخدام التخزين وحجم النسخ الاحتياطي، ومفاتيح `media_daily::`، وعدّادات لقطة صندوق السلامة | `found` |

مجموعات الجداول (أسماء فقط):

| المجموعة | الجداول |
|---|---|
| نواة جهات الاتصال | `wa_contacts` و`wa_address_book` و`system_contacts_version_table` و`wa_contacts_pending_operations` و`wa_contacts_created_within_wa` و`wa_contact_details` و`wa_contact_server_signals` و`wa_contact_refresh_pending` و`wa_contact_refresh_patch_log` و`wa_contacts_fts` و`wa_vnames` و`wa_vnames_localized` |
| الخصوصية وقوائم الحظر | `wa_block_list` و`wa_block_list_interop` و`wa_about_block_list` و`wa_cover_photo_block_list` و`wa_last_seen_block_list` و`wa_pix_block_list` و`wa_profile_links_deny_list` و`wa_profile_photo_block_list` و`wa_group_add_allow_list` و`wa_status_view_allow_list` و`wa_stickers_allow_list` و`wa_pn_sharing_list` |
| المجموعات والمجتمعات | `wa_group_admin_settings` و`wa_group_descriptions` و`group_membership_count` و`group_relationship` و`subgroup_info` و`community_settings` و`member_suggested_groups_v2` و`group_membership_*` (الموافقة، النموذج) و`group_non_wa_invites` و`group_suspension_appeal` و`recently_accepted_deeplink_invites` |
| الثقة ونقاط الدخول | `wa_trusted_contacts` و`wa_trusted_contacts_send` و`wa_last_entry_point` و`wa_logging_entry_point` و`start_chat_trust_signals` و`wa_coex_properties` و`dismissed_chat` و`mm_notification_impression` و`dismissed_contacts` |
| طلبات الاتصال (عبر التطبيقات) | `inbound_connection_requests` و`outbound_connection_requests` و`dismissed_connection_requests` و`foa_crosspost` |
| الأعمال والبوتات | `wa_biz_profiles` (+ الجداول الفرعية) و`wa_biz_brand_id_list` و`wa_biz_integrity_signals` و`wa_biz_integrity_chat_settings` و`wa_bot_profiles` و`wa_bot_commands` و`meta_ai_memory` و`wa_orgs` و`wa_work_public_contact_info` و`wa_subscriptions` و`wa_cover_photos` و`profile_links` |
| Status والترتيب وML | `status_ranking` و`status_ranking_global` و`status_prefetch_info` و`wa_chat_ranking_scores` و`wa_ml_models` و`integrity_inbox_snapshot` |
| مراقبة التخزين | `wa_storage_monitoring_jobs` و`wa_storage_monitoring_data` و`wa_contact_storage_usage` |
| الإعدادات ومتفرقات | `wa_props` و`wa_newsletter_props` و`quick_promotion_payload` و`dogfooder_diagnostics_events` |

### 4.4 آليات مشتركة لقواعد البيانات الأصغر

| الآلية | التفصيل | المستوى |
|---|---|---|
| مساعد Schema-API | `X/0h1` ("SchemaApiSQLiteOpenHelper") يعلن الجداول والفهارس والمشغّلات؛ وجدول مفتاح/قيمة `props` لكل DB يحمل هاش المخطط؛ تستخدمه `account_switcher` و`axolotl` و`commerce` و`daily_metrics` و`companion_devices` و`chatsettings` | `found` |
| المحتوى في WAL | عدة قواعد تُظهر ملفاً رئيسياً بحجم 4096 B وكل الصفحات في `-wal` (مثل `events.db` و`sync.db` و`payments.db` و`companion_devices.db`)؛ و`.db` الخام وحده يبدو فارغاً حتى يُطبَّق WAL | `found` |
| قاعدة حجم WAL | كثير من ملفات WAL تتوقف عند 524,288 B بالضبط (`journal_size_limit` في Android = 512 KiB)؛ وWAL بحجم 0 بايت = اكتملت نقاط التحقق بالكامل (`commerce`، `stickers`)؛ و`-shm` دائماً 32,768 B | `inferred` (سلوك المنصة) |
| قواعد غير WAL | `_jobqueue-WhatsAppJobManager` وقاعدة datatransport تستخدمان rollback journals (بقايا `-journal` بحجم 0 بايت) | `found` |
| قواعد قابلة لإعادة البناء | `events.db` تُسقط كل الجداول عند تغيّر الإصدار؛ وترقيات `wa.db` في الغالب تُسقط وتعيد الإنشاء؛ و`stickers.db` تُسقط وتستعيد من النسخة الاحتياطية عند التلف (`sticker_picker_restore_from_backup`) | `found` |
| المفاتيح الأجنبية | تُحاكى بمشغّلات (`status.db`: 22 `status_bd_for_<child>_trigger` من 51)؛ ومساعد `media.db` يفعّل المفاتيح الأجنبية | `found` |
| جداول `axolotl.db` | `identities` و`prekeys` و`signed_prekeys` و`kyber_prekeys` و`prekey_uploads` و`sessions` و`sender_keys` و`fast_ratchet_sender_keys` و`message_base_key` و`pq_session_upgrade_device_state` و`chat_stanza_queue` و`unordered_stanza_queue` و`preacks` و`stanza_sts`، إضافة إلى جداول عامة؛ 18 جدولاً إجمالاً؛ لم يُعثر على تشفير على مستوى الملف | `found` |
| `account_switcher.db` | القاعدة العامة الوحيدة عدا backup/emoji/datatransport؛ الجداول `notifications` و`props` | `found` |
| غريبة مسار قاعدة WorkManager | نسخة الحساب 1013 تقع تحت `accounts/1013/databases/data/user/0/com.whatsapp/accounts/1013/no_backup/androidx.work.workdb`: مسار مطلق أُعيد تجذيره بواسطة محلِّل المسارات الواعي بالحساب | `found` (المسار)، `inferred` (السبب) |

### 4.5 ملفات غير قواعد بيانات في `databases/`

| الملف | الدور | المستوى |
|---|---|---|
| `<db>-wal`، `<db>-shm` لـ 18 قاعدة | الملفات المرافقة لـ WAL وwal-index | `found` |
| `_jobqueue-WhatsAppJobManager-journal`، `com.google.android.datatransport.events-journal` | بقايا rollback-journal بحجم 0 بايت | `found` |
| `companion_device.db` (0 B، مفرد)، `signal.db` (0 B) | لا literal لأي من الاسمين في أي مكان في smali 49.6 أو الموارد أو الأصول؛ أُنشئا في الثانية نفسها دون journal/WAL؛ المخزنان الحقيقيان هما `companion_devices.db` و`axolotl.db`. أفضل قراءة: أنشأتهما أداة أو مجسّ، لا WhatsApp | المالك `unknown`؛ غياب literal `found` |

---

## 5. `files/`

جذران: `files/` (على مستوى التطبيق) و`accounts/<dir_id>/files/` (على مستوى الحساب). الكود نفسه يكتب في أيٍّ منهما بحسب Context. نسخ مجلدات الأصول لكل حساب قد تكون مجموعات جزئية قديمة (mtime = إنشاء الحساب) بينما تذهب الجلبات اللاحقة إلى مستوى التطبيق (`inferred`).

### 5.1 الهوية، والنسخ الاحتياطي، وحالة التسجيل (فئة السرّ)

| المدخل | الجذر / الحساب | الصيغة | الدور | الكاتب / القارئ (49.6) | المستوى |
|---|---|---|---|---|---|
| `me` | كلاهما، 158 B | `com.whatsapp.Me` مُسلسَل بـ Java (`cc` و`jabber_id` و`lid` و`number`) | سجل هوية الحساب نفسه؛ يحذفه `removeMe` عند تسجيل الخروج/إلغاء التسجيل (ويحذف أيضاً pref الـ `self_lid`) | `X/08E` MeManager (`memanager/setMe`)، `X/0Bv` MePersistenceStore | `found` |
| `key` | كلاهما، 158 B | `byte[]` مُسلسَل بـ Java | ملف مفتاح النسخ الاحتياطي المحلي القديم (crypt14)؛ يختاره `X/KPm` عند إيقاف E2EE للنسخ الاحتياطي؛ الكاتب غير محدد | `X/KPm`، `X/LgA` | القارئ `found`، الكاتب `unknown` |
| `rc2` | كلاهما، 69 B | `byte[]` مُسلسَل بـ Java، AES/OFB بمفتاح مشتق بـ PBKDF2 مع HMAC-SHA1 | كتلة تسجيل/استعادة مشفّرة (`hasinrc` في طلب التسجيل)؛ تُحذف عند اكتمال التسجيل | `X/00P`، `X/Lso`، `X/MXO`، القارئ `X/LlC` | `found`؛ معنى `rc` `inferred` |
| `password_data.key` | الجذر، 177 B | `ObjectOutputStream`: عدد صحيح للإصدار، hash[64]، salt[64]، عدد صحيح للتكرارات | المُتحقِّق المحلي من كلمة مرور نسخ E2EE الاحتياطي (`PasswordData`) | `X/1Sc` (`encb/EncBackupLocalStorage`) | `found` |
| `encrypted_backup.key` | الجذر، 88 B | `byte[]` مُسلسَل بـ Java يحمل كتلة مغلّفة بـ Keystore | المفتاح الجذري للنسخ الاحتياطي المشفّر؛ بديل صريح تحت API 23 فقط؛ كتابة ذرية مع fsync وقراءة تحقق؛ الشقيق `vault_backup.key` غائب | `X/1Sc`، يقرأه `X/KPm`/`X/LgA` | `found`؛ تركيب الكتلة `inferred` |
| `backup_token`، `foa_backup_token` | كلاهما، 382 B | ذاكرة مؤقتة مُسلسَلة بـ Java (v1، محفوظة للتراجع)؛ وأيضاً protobuf في Google BlockStore وprefs وملفات `*_v2` | رموز الدخول التلقائي دون SMS بعد إعادة التثبيت؛ رمز FoA يصل ببث من تطبيق Meta شقيق (`com.facebook.GET_FOA_BACKUP_TOKEN`) | `X/Ll4` BackupTokenUtils، `X/KQN` وكيل النسخ الاحتياطي | `found` |
| `login_failed` | الجذر، 5 B | `DataOutputStream`: boolean + int | علم فشل تسجيل الدخول المحفوظ ورمز السبب؛ يُعاد كتابته عند كل تغيّر حالة (كله أصفار = لم يفشل)؛ الفئة `none` | `X/0FT` LoginManager (`loginmanager/failed/save login_failed`) | `found` |
| `invalid_numbers` | كلاهما، 73 B | `HashSet` مُسلسَل بـ Java | أرقام الهاتف التي وجدت مزامنة جهات الاتصال أنها غير صالحة، فلا يُعاد إرسالها؛ تنمو مع المزامنات، ولم يُتتبَّع أي تنقية؛ الفئة `identifier` | `X/25S`، المستخدِم `X/21g` ContactSyncRequestExecutor | `found` (الفئة)، الدلالات `inferred` |

### 5.2 الأصول القابلة للتنزيل والمخدومة من الخادم (الفئة `none`)

| المجلد | المحتويات | الكاتب | دورة الحياة | المستوى |
|---|---|---|---|---|
| `downloadable/` (473 ملفاً) | `manifest.json` (حزم `categories.doodle_emoji` + `id_hash`، و`categories.filter`)، و`doodle_emoji_<idx>_<hash>/` (100 PNG لكل منها، `e<NNNN>.png`)، و`filter_<idhash>/` (5 PNG بنمط LUT)، و`wallpaper-v3-1/`، و`wallpaper-v4/` (صور JPEG مصغّرة فقط)، و`bloks_pay/` اختياري | `X/X77` ManifestManager (آلة حالات `UP_TO_DATE/READ_NEEDED/NO_MANIFEST/MANIFEST_STALE/LOADING_FAILED/LOADING`)، و`X/X5M` CategoryManager، والخلفيات `X/OIF`/`X/OHm`؛ URL `https://<host>/wa/static/downloadable` مع `category` و`locale` و`existing_id` و`version`، يُجاب برأس `idhash`؛ تدفق ZIP مع فحوصات zip-slip؛ الهاشات المحلية محفوظة في `com.whatsapp_preferences_light` | في `files/` فيُضمَّن في النسخ الاحتياطي وينجو من "مسح الذاكرة المؤقتة"؛ لم يُعثر على مسار كود يحذف مجلدات `doodle_emoji_*`/`filter_*` المُستبدَلة (التنظيف `unknown`) | `found` |
| `privacy_disclosure/<id>/` (252 ملفاً، 52 مجلداً) | صور (بايتات WebP باسم `.png`) وJSON واحد من Lottie لكل معرّف إفصاح | `X/57H` `DisclosureIconsFetcher`، المصيِّر `X/5Xd`؛ الحالة في `privacy_disclosure_store.xml` | مسح كامل بواسطة `X/13m.A06()` عند تغيير تسجيل الدخول / إزالة الحساب؛ لا إخلاء لكل ملف | `found` |
| `NetworkResource/` (45 ملفاً، مخزن فرعي `Dynamic/`) | فن نقل الدردشة، وعينات ملصقات AI، وJSON إيموجي Lottie (`v<k>_<name>_<codepoints>_...`)، وttf/webp، وملفات `.m4a` لفحص المكالمات في `Dynamic/` | `X/Nyc` (`NetworkResourceDownloadTask`)، `X/NKG` (ديناميكي)؛ 104 معرّف مورد في enum `X/YJR` | مهمة cron يومية تحذف الموارد في مجموعة فارغة في 49.6 (فعلياً لا إخلاء)؛ وإعادة الجلب مخنوقة مرة في اليوم لكل معرّف | `found` |
| `Avatars/` (144 ملفاً) | صور `<jid>.j` المصغّرة (JPEG، `.j` امتداد خاص بالتطبيق)، و`me.j`؛ مفهرسة بـ `@s.whatsapp.net` و`@newsletter` و`@g.us` و`@lid` و`@bot` | `X/0jY` ContactPhotoHelper (`.tmp`، fsync، إعادة تسمية؛ ذاكرة bitmap مؤقتة LRU) | تُستبدل عند تغيير الصورة، وتُحذف عند حذف الصورة؛ أسماء الملفات تحمل أرقام هواتف/LIDs: الفئة `identifier` عالية | `found` |

### 5.3 المكتبات، والنماذج، والوسائط

| المدخل | المحتويات | الكاتب / القارئ | دورة الحياة / ملاحظات | الفئة | المستوى |
|---|---|---|---|---|---|
| `decompressed/` (الجذر فقط، 89 ملفاً، 69.7 MB) | `libs.spo/` مع 84 ملف `lib*.so` (aarch64، NDK r25c)، والرمز `.superpack_version` بصيغة `<versionName>:<abi>:<apk mtime s>`؛ وحزم `strings_en.spo` و`strings_de.spo` | `X/0Cx` (`whatsappassetdecompressor`، `AssetDecompressor` من libsuperpack)؛ القارئان `WhatsAppLibLoader` و`AbstractAppShellDelegate` | يُعاد فك الضغط عند عدم تطابق الرمز؛ اللغات الأخرى تُملأ بكسل (عُثر على حزمة ألمانية قديمة من 37.6)؛ مطابقة بايتاً ببايت لـ `Libs/` المرجعية المستخدمة في تقرير native-libs | `none` | `found` |
| `ML_MODEL/<model>/<model>_<version>` (51 ملفاً في الجذر، 49 للحساب) | نماذج ExecuTorch `ET12` (`wa_bwe_pl_classifier_mobile` و`wa_bwe_undershoot_mobile` و`wa_bwe_hd_target_mobile` و`wa_bwe_quickhd_mobile` و`wa_media_vmos_mobile` و`wa_media_ns_mobile` و`wa_transport_mobile`)، وكتلة `DNNw` (`wa_media_mlow_companion_mobile`)، ومرتّبات XGBoost (`whatsapp_forward_picker_ranker` و`whatsapp_status_ranker` و`whatsapp_status_audience_allow_list_ranker` و`whatsapp_status_prefetch`) | `X/GcW` MLModelManager، ذاكرة `X/Gdt`، و`X/GgU` LargeMlModelDownloadManager (BWE، Wi-Fi فقط)؛ وقت التشغيل `libexecutorch.so` عبر `WhatsAppDynamicExecuTorchLoader` | تُحدَّث عند تغيّر إصدار AB-prop؛ والإصدارات القديمة تبقى حتى `removeModels` أو cron الإصدار v2 | `low` | `found`؛ ربط ميزات المكالمات جزئياً `inferred` |
| `ExoPlayerCacheDir/videocache/` (24 ملفاً) | ملفات span لـ ExoPlayer `SimpleCache` بصيغة `<id>.null.<stream><a\|v>.-1.<token>.mp4.<pos>.<ts>.v2.exo` | `X/TtA` video CacheManager؛ مسجَّل في سجل Cask `X/Wq2` | إخلاء بمدة بقاء في الكود (`runTimeToLiveCacheEviction`)؛ الميزة وراء الفيديوهات لم تُتتبَّع | `medium` | `found` / `inferred` |
| `Stickers/` | `<base64 plain hash>.webp`، و`<hash>.was` (zip مع Lottie JSON، `application/was`)، وأيقونة صينية الحزمة المدمجة | مسارات `X/0H4`، ومخازن الملصقات؛ الهاش = `plain_file_hash` في `stickers.db` | أيقونات الصينية تُنسخ إلى موقع مستثنى من النسخ الاحتياطي | `medium` | `found` |
| `ViewOnce/` | `IMG-<8 base36>.jpg` مع `.nomedia` | جدول مجلدات الوسائط `X/8cy`، و`X/OII` | خاص بالتطبيق (بخلاف `WhatsApp Images`)؛ الفئة `high` | `high` | `found` |
| `Wallpapers/` | `received_theme_<theme id>_<message row id>` بصيغة JPEG دون امتداد | `X/OmJ` (`SharedChatThemeSettingManager`)، `X/MpY` | تُنسخ عند وصول سمة دردشة مشتركة؛ `files/wallpaper.jpg` القديم غائب | `medium` | `found` |
| أخرى | `StickerAudio/` (`.opus`)، `SavedStickerAudio/`، `Gifs/`، `Drafts/`، `Payment Backgrounds/`، `Channels Admin Profile Photos/`، `billpayments/`، `doodle_state/`، `biz_directory/directory_recent_search_history`، `meta_ai_*_list.json.<lang>`، `music_catalog_disk_cache.json`، `me.jpg`، `me_cover_photo.jpg`، وعلامات `.nomedia` في `GroupHistory/` و`WhatsApp Images/` و`WhatsApp Video/` | متنوعة | ذاكرات مؤقتة للمحتوى والوسائط؛ كثير منها مجلدات عمل فارغة | مختلطة | `found` (التخطيط) |

### 5.4 مجلدات السجلات والقياس عن بعد

| المدخل | المحتويات | الكاتب | ملاحظات | الفئة | المستوى |
|---|---|---|---|---|---|
| `Logs/` (الجذر، 3 ملفات، 30 MB) | `whatsapp.log` (نص، صيغة السطر `<ts> LL_<V\|D\|I\|W\|E\|A> <tag> [<tid>:<thread>] <msg>`)، وأرشيفات يومية `whatsapp-<date>.<N>.log.gz` | `com.whatsapp.infra.logging.Log` (`X/005`)؛ و`.tmp` مسودة التدوير | تدوير يومي + gzip؛ ذيل السجل قد يحمل معرّفات، عامله كحسّاس | `high` | `found` |
| `falco/` | `FFLogger.sql` (SQLite، WAL، `user_version` 18؛ الجداول `batch` و`event` و`buffer_event` و`event_config` و`collection_constraint` و`checksum` و`claim` و`upload`)، و`fflogger_health_counters.bin` (قديم 2 MiB)، و`hc_v2/<hex of package name>/fflogger_health_counters.bin` | `libffsingletonmerged.so` الأصلية؛ و`WAFalcoLoggerImpl` في Java ينشئ المجلد | صفوف `claim` قريبة من السرّ؛ و`event_config` يحمل آلاف صفوف أخذ العينات لكل حدث (2869 اسم `wam_` في الجذر)؛ حذف الصفوف بعد الرفع `inferred` | `medium` | `found` |
| `wam/` (11 ملفاً) | `wam-metadata` (magic `MTD`)، و`WAMMetadataPrivateCredential-0`، و`WAMMetadataPSIDProfile-0-<n>` (8 معرّفات ملفات)، و`wamt-a-0-0-<n>` (مخزن نقل 64 KiB، magic `WMT`، `<n>` يزيد) | وقت تشغيل WAM في `libwhatsapp.so` عبر `com.whatsapp.wamsys.JniBridge` | الاعتماد الخاص يوثّق قناة WAM الخاصة؛ ومعاني الحقول `unknown` | `medium` | `found` |
| `mobileconfig/` (10 في الجذر، 14 للحساب) | `<short id>@s.whatsapp.net.data/` مع `<k>.mctable` (جدول القيم، الترويسة `3c f1 01 08`، ثم طول الملف u32) و`<k>.meta` (معرّفات المعاملات، الأنواع، الافتراضيات)، إضافة إلى ملفات الفهرس/محدِّد المعدل | `libmobileconfig-jni.so`؛ الجالب `X/1ov` | جداول معاملات يقودها الخادم لكل مستخدم؛ الدواخل `unknown` | `medium` | البنية `found` |

### 5.5 إقلاع الإعدادات وحالة المكتبات

| المدخل | الدور | المستوى |
|---|---|---|
| `lacrima/experiments.bin` (magic `LEXP`، الإصدار 1، مدخلات مصنّفة، CRC ختامي)، `experiments.bin.lock`، `lacrima_boot_count` | لقطة تجارب آمنة عند الانهيار تُقرأ قبل حزمة AB-prop/MobileConfig، إضافة إلى عدّاد إقلاع يكشف حلقات الانهيار؛ كتابة ذرية عبر `.tmp` (`X/07G`، `X/07E`) | `found` |
| `GkBootstrap/mc_ratelimit_api2` (4 B)، `MNSResolverCache/dns` (magic `MNSD`)، `http/historical/vps_network_info_store`، `app_state/1` (2048 B) | علامة حد معدل جلب mobile-config (فاصل 30 يوماً مع jitter، `X/Tvx`، `X/083`)؛ ذاكرة DNS لـ Meta Network Stack (كاتب أصلي، تخطيط السجل `unknown`)؛ سجل جودة الشبكة بالأسطر لمشغّل الفيديو (`id=,bw=,ttfb=,ts=,bwt=`)؛ حلقة شواهد تنقّل UI لأحداث دورة الحياة الأخيرة يقرؤها تقرير الانهيار/ANR التالي (`X/0Bq`) | `found` |
| `cldr_strings_<N>.pack`، `strings_de_<N>.pack` (حزمة جديدة لكل APK mtime، والقديمة لا تُحذف)، `dynamic_string_bundle.langpack`، `dynamic_string_bundle.adopted.langpack`، `statistics.json` (عدّادات الرسائل/الوسائط)، `network_statistics.json` (`rx_data`، `tx_data`) | حزم التوطين، وحزم السلاسل الديناميكية، وعدّادات استخدام الشبكة في الإعدادات (يصفّرها المستخدم) | `found` |
| `PersistedInstallation.<b64>+<b64>.json`، `generatefid.lock`، `DATA_ServerControlledParametersManager.data.v1.com.whatsapp`، `SavedClientParameters.data.cs`، `_m_t`، `phenotype_storage_info/shared/storage-info.pb`، `ShortcutInfoCompatSaver_share_targets/` | حالة Firebase Installations وGMS/Phenotype واختصارات AndroidX (ليست منطق WhatsApp) | `found` |
| `accounts/1013/files/.Shared/<b64>.tmp.chck` (2 x 0 B)، `.trash/<uuid>/` (مجلدان فارغان)، `uj_files/`، `hatch_device_node_sync/`، `wa_canary/`، `migration/export/` | ملفات مؤقتة/أقفال ومجلدات عمل فارغة تُنشأ بكسل | `inferred` (الأدوار) |
| `files/shared_prefs/` | تفضيلات عامة للجهاز (3.1) | `found` |

### 5.6 `mobileconfig` وخرائط المعاملات الثابتة

| البند | التفصيل | المستوى |
|---|---|---|
| `assets/params_map_v4_u1/u2/u4/u6.txt` | ليست نصاً ولا مشفّرة: جداول ثنائية little-endian، ترويسة 30 بايت (magic `v4`، وفحص magic `0x7fff`، ومفتاح الإصدار، والعدد N، وطول الهاش + هاش ASCII) ثم N مدخلاً بحجم 8 بايت (`param_id` من 9 بِتات، وبِتات نوع القيمة، والإزاحات). اللاحقة = شريحة عرض القيمة (1 و2 و4 و6 بايت). فهرس تخطيط ثابت تستهلكه `libmobileconfig-jni`؛ يحمل التخطيط لا القيم الافتراضية | `found` (التخطيط)، `inferred` (دلالات الحقول) |
| الأعداد عند 2.26.41.6 | `u1` 575 و`u2` 20,844 و`u4` 72 و`u6` 35 مدخلاً | `found` |
| العلاقة بجذر البيانات | جداول `mobileconfig/` لكل مستخدم أعلاه تحمل القيم المعيّنة من الخادم؛ وخرائط APK تحمل تخطيط الخانات | `inferred` |

(دلالات AB-prop وMobileConfig الكاملة: `WA_AB_PROPS.md`.)

---

## 6. `cache/` و`accounts/<id>/cache/`

`cache/` العام (284 ملفاً، 43 مدخلاً في المستوى الأعلى) هو `getCacheDir()`؛ وذاكرة الحساب هي `accounts/<id>/cache` (31 مدخلاً). أيٌّ منهما يستخدمه الكاتب يحدده Context الممرَّر إليه؛ وهي واعية بالحساب بالتصميم: Pathfinder (السجل "refusing shared-cache fallback to preserve account isolation") ومخبأ Bloks.

| المجلد | الجذر | الكاتب / الدور (49.6) | الفئة | المستوى |
|---|---|---|---|---|
| `.facebook_cache` | G | DiskLruCache لبلاطات Facebook Maps SDK (`X/K2d`) | `identifier` (موقع تقريبي) | `found` |
| `qpl/` (`qpl_<version>_<i>.txt`) | G, A | `X/0C3` `QplFSWriter`؛ تتبعات QPL بصيغة JSON-lines مع ترويسة (`app_version`، `app_build_number`)؛ مجموعة لكل build مثبّت؛ عائلات مفاتيح التعليقات تشمل توقيت GraphQL/MEX (`operation_name` و`doc_id` و`client_doc_id` و`cache_hit` و`status_code`) | `identifier` | `found` |
| `voip/` | G | مخزن سجل VoIP الأصلي: السطر الأول = CRC-32 عشري لبقية الملف، ثم JSON بصيغة `WA_STORAGE_ROOT_NODE` (`kCallingHistory*RecordType`، `wa_voip_history.json`) | `identifier` | `found` |
| `LARGE_ML_MODEL/`، `ML_MODEL/` | G, A | نماذج ML لعرض نطاق المكالمات (ExecuTorch `ET12`)، مجلد تنزيل مؤقت | `none` | `found` |
| `tigon_http_client/`، `tigon_cache/` | G (A للأول) | حالة Tigon الدائمة (عميل HTTP/QUIC من Meta في `libwhatsappmerged.so`): `dns` و`mvfst_resumption_fizz` و`secure_tcp_resumption` (magic `MNSD`)؛ و`tigon_cache` يخص `TeeTigonHttpClient` (مرحِّلات TEE/OHTTP) | `secret` (تذاكر الاستئناف) | `found` |
| `thumb_decoded_cache` | G, A | `ThumbDiskCache` (`X/QVS`، 50 MiB) | `identifier` | `found` |
| `Profile Pictures` | G, A | مساعد صور الملف الشخصي `X/0jY` | `identifier` | `found` |
| `event_cover_images`، `events` | G | صور أغلفة Events (DiskLruCache بحجم 16 MiB)، وJSON الأغلفة المسبقة | `none` | `found` |
| `interop_image_cache`، `privacy_disclosure_image_cache` | A | DiskLruCaches لمحمِّل الصور (8 MiB) | `identifier` / `none` | `found` |
| `bk_cache_dir`، `bloks_entrypoints_shared_templates_session_scoped` | G, A | ذاكرات قرص Bloks (`X/BWc`، `X/Wfy`) | `none` | `found` |
| `crash_upload`، `minidumps`، `account_report`، `export_*` (6)، `flows_responses`، `avatar-temporary`، `mlkit_docscan_ui_client`، `hatch_workspace_thumbs`، `Places` | G, A | مجلدات تجهيز (تقارير الانهيار، minidumps عبر Lacrima، GDPR/التصدير، ردود Flows، نتائج مسح المستندات)؛ في الغالب فارغة وقت السكون | `identifier` | `found` / `inferred` |
| `SSLSessionCache` | G, A | مجلد `android.net.SSLSessionCache` | `secret` عند امتلائه | `found` |
| `ai_presets_thumbnails`، `lottie_network_cache`، `sticker_outlines`، `sticker_sound`، `stickers_cache`، `music_album_artwork`، `music_media`، `ar_effects_cache`، `pathfinder`، `simple_db_migration`، `com.google.android.gms.maps.volley` | G / A | ذاكرات الإعدادات المسبقة/Lottie/الملصقات/الموسيقى/AR، وإعداد Pathfinder لإلغاء أخذ العينات، وتخزين ملفات SimpleDbMigration، وذاكرة بلاطات GMS Maps | `none`/`identifier` | `found` / `inferred` (كاتب AI presets غير محدد) |
| `data/user/0/com.whatsapp/...` | G, A | ملف Room `ProcessLock` لقاعدة WorkManager | `none` | `found` |
| `Crash Reports/ANR Variations`، `WebView/` | G | آثار Chromium WebView (قائمة variations، ذاكرة HTTP) | `identifier` | `inferred` |

قائمة السماح لمشاركة الملفات: مزوّد المسارات `X/0H4` يُرجع `HashSet<File>` من المجلدات (cache: `export_chats` و`export_chat_folder` و`export_gdpr` و`export_personal_dyi` و`export_business_dyi` و`export_business_activity` و`flows_responses` و`account_report` و`avatar-temporary` و`stickers_cache` و`music_album_artwork` و`mlkit_docscan_ui_client`؛ files: `Gifs` وغيرها)؛ و`X/1gq` يبني قائمة سماح ببادئة المسار القانوني (`externalfilevalidator/initializing allowlist lazily`). تحدد أي مجلدات خاصة بالتطبيق يجوز كشفها عبر FileProvider/intents، لا الإخلاء (`found`).

الإخلاء عموماً: يجوز لنظام التشغيل حذف أي مجلد cache؛ وذاكرات التطبيق هي نسخ `libcore.io.DiskLruCache` بسقف حجم صارم أو كود تنقية صريح (`inferred` من سلوك المنصة مع كود كل ذاكرة).

---

## 7. مجلدات صغيرة في المستوى الأعلى

| المجلد | الملفات | المحتويات والدور | المالك (49.6) | الفئة | المستوى |
|---|---:|---|---|---|---|
| `app_account_switching/` | 2 | انظر 2.3 | WhatsApp (`X/19a`، `X/06A`) | `identifier` | `found` |
| `app_light_prefs/com.whatsapp/` | 4 | مخزن Meta LightSharedPreferences الثنائي (ليس XML): بايت إصدار `01`، وعدد المدخلات 4 بايت BE، ولكل مدخل بايت نوع (`02` long، `00` boolean) ومفتاح مسبوق بالطول. الملفات `AppModules::InitialInstallRequestTs-1` و`AppModules::InstallLatency-1` و`AppModules::PrevDownload` و`AppModules::Uninstall`؛ والمفاتيح الشقيقة `InitialPrefetchTime`/`LastPrefetchTime` موجودة في الكود لكن ليس على القرص | مثبّت وحدات Voltron (`X/0mU`، `OxygenScheduledInstallerJobService`) | `low` | الأسماء/الكاتب `found`، التخطيط `inferred` |
| `app_qpl/` | 5 | `qpl_sampling_config_v2.<sha256 hex>`: تدفق تسلسل Java يحوي HyperThrift `SetQPLConfigDirective` مع عدد صحيح للإصدار؛ إعداد أخذ العينات لـ QPL/Falco | بنية Meta التحتية (`X/X02`) | `low`-`medium` | `found`؛ المحتويات لم تُفك |
| `app_webview/` | نحو 40 | ملف Chromium الشخصي لـ Android System WebView: `last-exit-info` و`pref_store` و`webview_data.lock` و`Default/` (`Preferences` مع `aw_client_hints_cached_per_origin_map` لأصل Flows، و`Cookies` SQLite، و`IndexedDB`، و`Local Storage`، و`Session Storage`، و`Shared Dictionary`، و`WebStorage/QuotaManager`، و`shared_proto_db`، و`blob_storage`) | Android WebView، تقوده أنشطة WebView في WhatsApp (لا Chromium مدمج) | `medium` | التخطيط `found`، الأدوار `inferred` |
| `lib-assets/` | 3 | مسك دفاتر مخزن فك تعبئة SoLoader: `dso_lock` (0 B)، و`dso_state` (بايت واحد، `01` = نظيف)، و`dso_deps` (220 B بصمة مسار `base.apk` المثبّت مع اسم المصدر `lib-assets`) | `X/PLO`، `X/PLN` (`fb-UnpackingSoSource`) | `low` | `found`؛ حقول `dso_deps` `inferred` |
| `modules/` | 1 + مجلدان | مخزن ميزات Voltron الديناميكية: `usage_log` (CSV لكل وحدة: `first_request_ver` و`last_fg_ver` و`first_entry_time` و`last_fg_result`)، وشرائح حزم اللغات `i18n_<locale>_<64 hex>/lib-compressed/arm64-v8a/1/` (الكود يسرد أيضاً `npu_sr_qnn*` ووحدات الوكيل) | `X/0mR`، `X/Pni`، `X/0FN` | `low` | `found` |
| `no_backup/` | 4 | `androidx.work.workdb` (+ `-wal`، `-shm`)، و`com.google.android.gms.appid-no-backup` (علامة 0 B: كشف الاستعادة من النسخة الاحتياطية لمخزن instance-id) | AndroidX WorkManager، Firebase/GMS (`X/05C`) | `medium` | `found` |
| `code_cache/` | 0 | ذاكرة كود إطار عمل Android | نظام Android | `none` | `found` |
| `app_textures/` | 0 | مجلد صور مصغّرة/تكسترات Chromium يُنشأ عند أول تشغيل لـ WebView | Chromium (خارج APK) | `none` | `inferred` |
| `app_/testdata/map_cache.key` | 1 (48 B) | ثنائي معتم باسم يشبه مفتاحاً؛ لا يسمّيه أي صنف في smali 49.6 أو الأصول أو المكتبات | المالك `unknown` (انظر 10) | عامله كـ `secret` | `unknown` |

---

## 8. ملخص دورة الحياة

| الحدث | الأثر على جذر البيانات | المستوى |
|---|---|---|
| التثبيت / التحديث | يُعاد ملء `files/decompressed/` عند عدم تطابق `.superpack_version`؛ و`startup_prefs` يجري ترحيل المخطط ويضبط `run_on_connect_tasks_for_version_change`؛ وأدوات DB توفّق المخططات عند كل فتح؛ و`critical_event_client_prefs` يُمسح عند الترقية | `found` |
| "مسح الذاكرة المؤقتة" في Android | يزيل `cache/`؛ و`files/` (بما فيه `downloadable` و`Avatars` و`Logs`) ينجو | `found` (التخطيط)، `inferred` (سلوك OS) |
| "مسح البيانات" / إلغاء التثبيت في Android | يزيل كل شيء بما فيه `files/downloadable` وملف WebView و`no_backup/` | `inferred` (المنصة) |
| النسخ الاحتياطي / نقل الجهاز | يُستثنى `no_backup/`؛ ويُضمَّن `files/` ما لم يُستثنَ؛ وأيقونات الصينية تُنسخ إلى موقع مستثنى من النسخ الاحتياطي؛ و`wa.db` يُنسخ جزئياً فقط (4 جداول، 4.3) | `found` / `inferred` |
| تسجيل الخروج / إلغاء التسجيل | `removeMe` يحذف `me` وpref الـ `self_lid`؛ و`rc2` يُحذف عند اكتمال التسجيل؛ وحذف مجلدات الحساب الافتراضي يستثني `account_switcher.db`، وتُحذف الحسابات الثانوية تحت `accounts/`؛ قواعد المسح الكامل: `WA_LOCAL_STORAGE.md` القسم 11 | `found` |
| إضافة حساب | شجرة `accounts/<dir_id>/` جديدة بمجلداتها `databases/ files/ cache/ no_backup/ shared_prefs/`؛ و`current_max_multi_account_unique_dir_id` يزيد ولا يُعاد استخدامه | `found` |

---

## 9. فروق أساسية

| لا تخلط بين | الفرق |
|---|---|
| `ab-props.xml` مقابل صفوف `ab_table_*` في `wa_props` | AB props تعيش في ملف prefs؛ و`ab_table_*` نقطة تحقق إعادة بناء دفتر العناوين |
| `companion_devices.db` مقابل `companion_device.db` | الملف بصيغة الجمع هو مخزن الأجهزة المرتبطة الحقيقي؛ والمفرد بحجم 0 بايت لا يشير إليه أي كود WhatsApp في 49.6 |
| `axolotl.db` مقابل `signal.db` | `axolotl.db` هو مخزن Signal/PQ؛ و`signal.db` (0 B) لا إشارة إليه في الكود |
| `app_light_prefs/` مقابل `shared_prefs/` | الأول مخزن مفتاح/قيمة ثنائي من Meta لمسك دفاتر Voltron؛ والثاني XML بصيغة Android حتى عندما يكتبه `LightSharedPreferences` |
| `files/Avatars/*.j` مقابل ملصقات avatar | `Avatars/` ذاكرة صور مصغّرة لصور جهات الاتصال/المجموعات/القنوات، لا ميزة avatar ثلاثية الأبعاد |
| `msgstore.db` مقابل `status.db` | منشورات Status لها قاعدتها ومساعدها الخاصان |
| `downloadable/` مقابل "downloadable" في `app_modules.json` | المجلد هو منزِّل الأصول الثابتة؛ أما الكلمة الأخرى فبيانات وصفية لوحدة ميزات Play |
| `files/` مقابل `cache/` | `files/` ينجو من "مسح الذاكرة المؤقتة" وهو جزء من النسخ الاحتياطي ما لم يُستثنَ |
| prefs لـ WhatsApp مقابل prefs المود | الملفات التي يكتبها مود Xposed في جذر البيانات ليست حالة WhatsApp (القسم 10) |

---

## 10. آثار غريبة وغير مفسَّرة

| الأثر | النتيجة | المستوى |
|---|---|---|
| ملفات بصمة WAEnhancer / WPPEnhacer (Xposed/LSPosed، `com.wmods.wppenhacer`) | ليست جزءاً من WhatsApp. بحسب ملاحظة المود في الـ research archive: `shared_prefs/WaGlobal.xml` (إعدادات المود)، و`UnobfuscatorCache.xml`، و`UnobfuscatorCacheStrings.xml`، و`files/wae_stanzas.txt` (سجل stanza)، و`databases/com_waenhancer_message_history.db`، و`databases/MessageHistory.db` (مخازن مكافحة السحب). تظهر فقط في التقاط اختبار `wa-data-root` سابق ومنفصل | `found` هناك |
| `shared_prefs/sender_key_bucketing_rollback.xml` | مدرج في بصمة المود لذلك الالتقاط، لكنه صُحِّح في الـ research archive: التجربة لها كود أصلي (`SenderKeyBucketingRollback`) وأسماء الملف/المفاتيح غير مشار إليها بـ literal، فكون الكاتب هو المود أو الأصل غير مثبت | `unknown` |
| السحب الحالي (2.26.49.6) | لا يوجد أي من `WaGlobal` و`Unobfuscator*` و`sender_key_bucketing_rollback` و`wae_stanzas`. الغياب في تفريغ واحد لا يثبت أن المود لم يُثبَّت قط | `found` (الغياب) |
| `app_/testdata/map_cache.key` (48 B) | لا صنف WhatsApp يسمّيه؛ أفضل استنتاج أنه أداة اختبار أو تعديل على الجهاز؛ عامله كسرّ | المالك `unknown`، أصل المود `inferred` |
| `databases/companion_device.db`، `databases/signal.db` (0 B لكل منهما) | إنشاء في الثانية نفسها، لا literal في APK: أداة أو مجسّ، لا WhatsApp | `inferred` |
| سياق كشف المودات | انظر `WA_CLIENT_MOD_DETECTION.md` لما يعترضه هذا المود وأي معرّفات لا تظهر في 2.27.2.2 الأصلي | n/a |

---

## 11. خريطة الحساسية

| الفئة | أين |
|---|---|
| `secret` | `axolotl.db`، و`msgstore.db` (ككل)، و`keystore.xml`، و`acs_*`، و`canonical_ent_credentials`، و`fb_credentials_prefs`، و`com.google.android.gms.appid`، و`files/key`، و`rc2`، و`password_data.key`، و`encrypted_backup.key`، و`backup_token`، و`foa_backup_token`، و`cache/tigon_*` و`SSLSessionCache`، و`wam/WAMMetadataPrivateCredential-0`، و`app_/testdata/map_cache.key` |
| `identifier` | `app_account_switching/accounts`، و`files/me`، و`files/Avatars/`، و`wa.db`، و`companion_devices.db`، و`chatsettings.db`، وprefs CTWA لكل JID، وأسرار thread-id، وتتبعات `qpl/` |
| `content` | `msgstore.db`، و`status.db`، و`files/ViewOnce/`، و`Logs/`، و`_jobqueue-WhatsAppJobManager` |
| `config` / `telemetry` / `none` | مخازن AB وMobileConfig، والعدّادات، وأصول downloadable وnetwork-resource، والمكتبات المفكوكة، ونماذج ML |

---

## 12. ملاحظات / حدود

### 12.1 الحدود

| الحد | التفصيل |
|---|---|
| ثابت وبنيوي فقط | لا تشغيل حي ولا اعتراض حركة مرور، ولا شيء `tested`. لم تُقرأ الصفوف ولا قيم prefs ولا الأسرار |
| جهاز واحد، لحظة واحدة | ترقية من 2.26.47.5 (حسب `cache/qpl`)؛ والتثبيت الجديد أو حالة حساب أخرى لها مجموعات ملفات مختلفة. المعنى من جهة الخادم للقيم لم يُفحص |
| المستهلك فقط | جذر بيانات Business (`com.whatsapp.w4b`) لم يُمسح؛ وقد تختلف مجموعات الملفات وعائلات prefs |
| المعرّفات المُعتَّمة | كل معرّف `X/...` هو محدِّد 49.6؛ ولم تُعاد حلّها لـ 2.27.2.2 |
| الأعداد | أعداد الملفات والأحجام من سحب واحد؛ وأعداد صفوف msgstore حُذفت عمداً |

### 12.2 إعادة التحقق مقابل 2.27.2.2 (smali المستهلك، فحص ذاتي)

وجود السلاسل فقط (rg على `apktool-base/smali*`): `active_account` و`account_switching` و`ExoPlayerCacheDir` و`privacy_disclosure` و`NetworkResource` و`msgstore.db` و`axolotl.db` و`account_switcher.db` و`decompressed` و`ML_MODEL` و`Avatars` و`backup_token` و`encrypted_backup.key` و`password_data.key` و`ab-props` و`app_light_prefs` و`qpl_sampling_config_v2` و`_jobqueue-` و`startup_prefs` و`com.whatsapp_preferences` و`keystore.xml` و`ViewOnce` و`mobileconfig` و`wa_bwe_pl_classifier` و`params_map_v4` و`chatsettings.db` و`companion_devices.db` و`daily_metrics.db` و`status.db` و`qp_payload.db` و`stickers.db` و`emojidictionary.db` و`sync.db` و`wa.db` و`backup.db` و`commerce.db` و`payments.db` و`events.db` و`location.db` و`media.db` كلها موجودة. `FFLogger.sql` سلسلة في مكتبة أصلية (ليست في smali؛ والسلاسل الأصلية متطابقة بحسب `WA_LOCAL_STORAGE.md` القسم 17). هذا يُظهر استمرارية الأسماء فقط.

### 12.3 بنود مجهولة / غير متحقَّق منها

| # | البند | الحالة |
|---|---|---|
| 1 | مالك وأصل `app_/testdata/map_cache.key` | `unknown` |
| 2 | مالك `companion_device.db` و`signal.db` (0 B) | `unknown` (الأداة مستنتجة) |
| 3 | كاتب `files/key` (مفتاح crypt14) | `unknown` |
| 4 | أي ملف prefs يحمل `force_wadb_check` | `unknown` |
| 5 | أثر مجموعتي `X/07n` المسماتين `A00`/`A01` وأعلام `A02`/`A03` في منشئ light-prefs | `unknown` |
| 6 | من يضبط `auto_vacuum` 1 على `msgstore.db`؛ مصدر وضع WAL `inferred` | `unknown` |
| 7 | موقع تجهيز `wa-backup.db` | `unknown` |
| 8 | تنظيف مجلدات `downloadable/doodle_emoji_*` و`filter_*` المُستبدَلة | `unknown` |
| 9 | معنى معرّفات `privacy_disclosure/<id>` ذات 8 أرقام ولاحقة 64-hex في `modules/i18n_*` | `unknown` |
| 10 | تخطيط حقول قيم `app_light_prefs` (بايتات أنواع تتجاوز long/boolean)، و`lib-assets/dso_deps`، ومحتويات توجيه HyperThrift في `app_qpl` | `unknown` / `inferred` |
| 11 | دواخل `mobileconfig/*.mctable` و`.meta`، وملفات `wam/`، وتوسعة PSID | `unknown` |
| 12 | أي سياق (التطبيق أم الحساب) يكتب كل مجلد في `files/`؛ قراءة النسخ القديمة لكل حساب | `inferred` |
| 13 | عدد ملفات prefs الفارغة بحجم 65 بايت: عنوان الـ research archive يقول 16 لكن المقطع 3 وحده يسرد 20 | غير متحقَّق، لم يُعاد العدّ |
| 14 | ربط ميزات المكالمات `*_bwe_*` لنماذج ML ما وراء الأسماء | `inferred` |
| 15 | مالك `cache/ai_presets_thumbnails` وذاكرات `Crash Reports`/`WebView` | `inferred` |
| 16 | دلالات ملفي `login_failed` و`invalid_numbers` واسم ملف نقطة تحقق استعادة الانهيار في تبديل الحسابات | `inferred` / `unknown` |
| 17 | نحو 40 جدول/مدخل في msgstore بلا صنف مخزن يُعثر عليه بالاسم (الدور من الأعمدة فقط) | `inferred` |
| 18 | هل ما زالت prefs/DBs بصمة المود (القسم 10) تطابق بناءات WAEnhancer الحالية | لم يُفحص |
| 19 | فروق جذر بيانات Business (`w4b`) | لم يُفحص |
| 20 | تفاصيل المالك/المفتاح لكل ملف في مقاطع prefs المذكورة بالعائلة فقط هنا (قوائم المفاتيح الكاملة تبقى في الـ research archive، نحو 180 مدخلاً غير محسوم عبر الوثائق) | لم يُعاد التحقق |
