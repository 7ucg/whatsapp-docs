<!-- src-sha1: 5176949bb63572f741aea9c499cc8e25ba1eb9cd -->
# WhatsApp التخزين المحلي: Shared Preferences — تقرير RE كامل
**الإصدار:** 2.27.2.2 | **التاريخ:** 2026-12-31
**النطاق:** فهرس XML لمجلد `shared_prefs/` في Android: آلية المصنع (factory) والتسمية، جرد الملفات حسب المجال مع المالك/الكاتب/القارئ ومصدر البيانات، عائلات المفاتيح وأنواع القيم للملفات المهمة بنيوياً، الـ prefs الحاملة للأمان/بيانات الاعتماد (أسماء المفاتيح فقط)، فهرس أعلام AI ToS، الانجراف بين الإصدارات من 2.26.34.4 إلى 2.27.2.2، الملفات التابعة لأطراف ثالثة أو للتعديلات (mods)، وبنية الحسابات المتعددة

---

## 1. نظرة عامة

`shared_prefs/*.xml` هي طبقة المفتاح/القيمة الصغيرة في مخزن الجهاز: XML الخاص بـ Android `SharedPreferences` (`<map>` من مدخلات `boolean | int | long | float | string | set`)، ملف واحد لكل مالك ميزة. قواعد بيانات SQLite والنسخ الاحتياطية و`files/` والذاكرات المؤقتة مغطاة في [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (قسمه 8 هو جدول المصنع + المفاتيح المختصر؛ هذا التقرير هو الفهرس الكامل ويحل محله فيما يخص الـ prefs). يضيف هذا التقرير جرد الملفات والمالكين ومصدر البيانات والانجراف بين الإصدارات.

| الموضوع | الموضع |
|---------|--------|
| المصنع، التسمية، المجموعات الخاصة | القسم 2 |
| قاعدة الأدلة لكل إصدار | القسم 3 |
| فهرس الملفات الكامل حسب المجال | القسم 4 |
| عائلات مفاتيح الملفات البنيوية (ab-props، light prefs، startup، syncd، media_conn، ...) | القسم 5 |
| الـ prefs الحاملة لبيانات الاعتماد / المفاتيح (أسماء فقط) | القسم 6 |
| فهرس أعلام AI ToS | القسم 7 |
| prefs القياس عن بعد / المقاييس اليومية | القسم 8 |
| ملفات الأطراف الثالثة والـ mods | القسم 9 |
| انجراف الإصدارات، بنية الحسابات المتعددة | الأقسام 10-11 |
| فروق أساسية، ملاحظات وحدود | الأقسام 12-13 |

المستويات حسب عقد research archive: `found` = قُرئ في ملف prefs ضمن جذر بيانات جهاز، أو كنص حرفي (string literal) / موضع استدعاء في APK؛ `inferred` = مستنتج من الأسماء والتدفق؛ `unknown` = غير محسوم. لا شيء هنا `tested` وقت التشغيل. كل التحليل ساكن (smali/JADX للـ APK مع قراءات بأسماء المفاتيح فقط لجذور بيانات الأجهزة). **لا تُعاد أي قيم**: لا أرقام هواتف ولا JIDs ولا tokens ولا بايتات مفاتيح ولا أسماء عرض ولا عناوين بريد ولا طوابع زمنية خاصة بالمستخدم؛ فقط أسماء المفاتيح وأنواع القيم وأسماء الملفات والثوابت البنيوية غير الحساسة (معرّفات enum، قيم الحراسة sentinels، معرّفات معاملات البروتوكول).

روابط متقاطعة: صيغة سلك AB props [WA_AB_PROPS.md](WA_AB_PROPS.md)؛ مزامنة حالة التطبيق [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md)؛ مفاتيح Noise الساكنة [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md)؛ OPAQUE / أمان الحساب [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md)؛ سلامة العميل / WAFFLE [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md)؛ ملح tctoken [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md)؛ مسار الوسائط [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md)؛ اسم المستخدم [WA_USERNAME.md](WA_USERNAME.md)؛ Meta AI [WA_META_AI.md](WA_META_AI.md)؛ Hatch/Muse [WA_HATCH_MUSE.md](WA_HATCH_MUSE.md)؛ قياس WAM عن بعد [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md)؛ التشغيل البيني [WA_INTEROP.md](WA_INTEROP.md)؛ كشف التعديلات [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md).

---

## 2. الآلية

### 2.1 المصنع والتسمية

| الواقعة | المستوى | الإصدار |
|---------|---------|---------|
| تُفتح الـ prefs عبر غلاف (wrapper) وليس مباشرة: `C033100h.A02(ctx, "<name>")` تستدعي `c00r.A05("<name>")` | `found` | 2.26.36.1 |
| معظم المالكين يفتحون الملف بكسل عبر lambda مصنع (`new C34481Ye(this, <caseNo>)`، حالة `invoke()` تعيد الـ prefs)؛ الصنف الذي يحمل هذا الحقل هو المالك/المدير | `found` | 2.26.36.1 |
| `C00S` (SharedPreferencesFactory، `A04(C00G, name)`) تعيد تنفيذاً مخصصاً فوق `<dataDir>/shared_prefs/<name>.xml` (غلاف الملف `C052308r`)، مع الرجوع إلى `getSharedPreferences(name, 0)` الخاص بالنظام إذا تعذر إنشاء المجلد | `found` | 2.26.41.6 |
| مجموعات الأسماء ذات المعالجة الخاصة في `AbstractC051008e` (مجموعتا أعلام `A02`/`A03`، ومجموعات نطاق `A00`/`A01`/`A04`)؛ دلالات أعلام `C00G(boolean,boolean,boolean)` | `unknown` | 2.26.41.6 |
| المجموعة `A05` يجب ألا ينشئها هذا المصنع: `multi_account_metadata`، `group_history_usage`، `hatch_group_agent`، `hatch_group_agent_debug`، `smb_token_lockout_cooldown` (نص الخطأ: `Pref not allowed to instantiate using SharedPreferencesFactory, use MultiAccountSharedPreferencesFactory`). نص الخطأ الحرفي في smali (`X/03g`) والأسماء الخمسة كلها لا تزال موجودة | `found` | 2.26.41.6؛ النصوص أُعيد فحصها في 2.27.2.2 |
| أسماء الملفات الرئيسية مشتقة من `AbstractC051108f`: `com.whatsapp_preferences`، `com.whatsapp_preferences_light` | `found` | 2.26.41.6 |
| `SharedPreferencesUsageRepository` (`C052508t`) يسجل زمن التحميل لكل ملف prefs (`load`، `load2`)، متخطياً `ab-props` و`ab-props-back-up` و`ab-prechatd-props` و`ab-props-backup` و`dropped_wam_events` و`keystore` (قياس عن بعد حول الـ prefs نفسها) | `found` | 2.26.41.6 |
| `C09E` (الصنف الإلهي god-class المهجور "Me"/prefs) يغلّف `com.whatsapp_preferences_light` (`C1WL` الحالة 23)؛ الأغلفة `C1DH` و`C56902Wq` و`C0G1` هي واجهات عرض لذلك الملف الواحد | `found` | 2.26.41.6 |
| `com.whatsapp_preferences` الافتراضي هو ملف Android العادي؛ `chatCounts` ملف منفصل (`RP5`) | `found` | 2.26.41.6 |
| بعض الأسماء تُبنى وقت التشغيل وليس لها نص حرفي واحد: `acs_token_` + اسم الخدمة (`AcsTokenRepository`)، `tos_acceptance_state_` / `tos_last_refresh_timestamp_` + اللاحقة `20210210`، أسماء إعادة بناء `ab_table` | `found` | 2.26.36.1 / 2.27.2.2 |
| صيغة القرص لتنفيذ المصنع (XML قياسي لـ Android؟) لا يظهرها كود المصنع (الامتداد فقط)؛ جذور بيانات الأجهزة تُظهر XML قياسياً لـ Android | كود المصنع `unknown`؛ الملفات `found` | 2.26.41.6 / الجهاز |

### 2.2 وسوم المصدر المستخدمة في الفهرس

| الوسم | المعنى |
|-------|--------|
| `WA` | كود WhatsApp نفسه يملك الملف |
| `3P` | مكتبة طرف ثالث (Google/Firebase/WebView)، وليست كود WhatsApp |
| `Meta` | مكتبة Meta مشتركة مضمّنة في WhatsApp (`lacrima`) |
| `MOD` | ليس من WhatsApp: أثر mod بأسلوب WAEnhancer (القسم 9.2) |

مفردات منشأ البيانات المستخدمة في القسم 4: **server** (استجابة IQ/GraphQL/MEX، دفع إعدادات)، **user** (إعدادات/إدخال)، **local** (عدادات، تجميعات يومية، أعلام ترحيل)، **native** (يُكتب من `.so` عبر JNI). المنشأ `found` حيث يذكر research archive موضع استدعاء، وإلا فهو `inferred` من دور المالك.

---

## 3. قاعدة الأدلة

| المصدر | الإصدار | المحتوى | المستوى |
|--------|---------|---------|---------|
| جذر بيانات حساب الاختبار، 190 ملفاً | 2.26.34.4 | أسماء الملفات وأسماء المفاتيح وأنواع القيم لـ 25 ملفاً مأخوذة كعينة | `found` (الجهاز) |
| جذر بيانات حساب الاختبار، 193 ملفاً | 2.26.36.1 | مسح بنيوي لكل الملفات الـ 193؛ تتبع يدوي للمالك/الكاتب/القارئ لـ 15 ملفاً ذا صلة بالأمان | `found` (الجهاز + JADX) |
| نصوص أسماء المفاتيح الحرفية في Smali/JADX | 2.26.41.6 | المصنع، جداول المفاتيح في القسم 8 من [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) | `found` |
| إعادة فحص النصوص الحرفية (smali) | 2.26.49.6 | مفاتيح sys لـ ab-props، syncd، media_conn، enum الخاص بـ ToS، OHAI، keystore | `found` |
| سحب بنية الجهاز (`app-data-root`، مُرقّى من 2.26.47.5) | 2.26.49.6 | 261 ملفاً في المستوى الأعلى، 158 ملفاً لكل حساب؛ أسماء فقط | `found` |
| إعادة فحص نصوص smali الحرفية، شجرة apktool للمستهلك | 2.27.2.2 | كل المفاتيح المستقرة أدناه؛ أعداد الملفات والقيم غير قابلة للقراءة (لا جذر بيانات) | `found` |
| فحص عيّنة، شجرتا apktool للمستهلك وBusiness | 2.27.2.2 | النصوص الحرفية لأسماء الملفات موجودة في البناءين (القسم 10.3) | `found` |

معرّفات الأصناف المشوَّشة (obfuscated) في هذا التقرير (`C266012a`، `X/0jX`، ...) موسومة بالإصدار حسب العمود أو الجملة التي ترد فيها: المعرّفات في القسمين 4 و6 هي **2.26.36.1** ما لم يُذكر معرّف 2.27.2.2 بوسمه الخاص. المعرّفات تدور في كل بناء ولم يُعاد حلها لـ 2.27.2.2؛ هي محدِّدات مواقع فقط.

---

## 4. فهرس الملفات حسب المجال

المالك = الصنف الذي يفتح الملف (معرّفات 2.26.36.1). الأعداد لكل مجال من جرد 2.26.36.1 (193 ملفاً)؛ جهاز 2.26.49.6 فيه 261 ملفاً في المستوى الأعلى (القسم 10).

### 4.1 أعلام الميزات / التجارب

| الملف | المالك (36.1) | المنشأ | المحتوى / الاستخدام | الوسم |
|-------|---------------|--------|---------------------|-------|
| `ab-props` | `C048807t` (ABProps) | server (IQ/GraphQL) + قيم افتراضية ثابتة | ذاكرة مؤقتة لقيم A/B مفهرسة بكود إعداد رقمي | WA |
| `ab-props-backup` (واسم `ab-props-back-up` كنص حرفي) | `C048807t` | لقطة أقدم من `ab-props` | ذاكرة مؤقتة احتياطية | WA |
| `ab-prechatd-props` | `C05920Cd` | server (pre-chatd) | أعلام pre-chatd + مفاتيح التعرض | WA |
| `ab-private-abprop` | `C0E7` | server (النسخة الخاصة، `PrivateABExpFetcher`) | حسابات التجارب الخاصة | WA |
| `groupAbProps` | `C3YJ` (GroupABPropertiesManager) | server IQ لكل JID مجموعة | AB props على مستوى المجموعة | WA |
| `ab_table_init_prefs` | `AbTableInit` | local | إصدار تهيئة إعادة بناء دفتر العناوين؛ **أُزيل**، الحالة الآن في `wa.db` `wa_props` (القسم 10.2) | WA |
| `early_access_shared_prefs` | `C41893Ic3` | AB props | بوابة الوصول المبكر | WA |
| `epl_alpha_daily_prefs` | `C33947Esn` | AB props | بوابة alpha للمعاينة المبكرة | WA |
| `wafalco` | `C30568DMs` (Kaleidoscope) | server A/B | ذاكرة مؤقتة لأعلام Kaleidoscope | WA |
| `field-stats-events-sampling` | `C0BK` | config | مرشّح أخذ عينات القياس عن بعد | WA |
| `critical_event_client_prefs` | `C21S` | AB props + إصدار البناء | قواعد أخذ عينات الأحداث الحرجة | WA |

### 4.2 حالة التطبيق الأساسية، التسجيل، الحساب

| الملف | المالك (36.1) | المنشأ | المحتوى / الاستخدام | الوسم |
|-------|---------------|--------|---------------------|-------|
| `com.whatsapp_preferences` | `C00R` الأساسي | server IQ (اختبارات AB) + local | `ab_props:hash_v2`، مجموعات التعرض دون اتصال، `file_date`، `file_index`، `perform_sync_manager_version`، `thread_id_start_times` | WA |
| `com.whatsapp_preferences_light` | متغير light من `C00R` (`C09E`) | مجموعة فرعية من إعدادات المستخدم، كثيفة الهوية | ~239 مفتاحاً: الخصوصية، التسجيل، ADV، push، nux، cron، emoji، متجر الملصقات (القسم 5.2) | WA |
| `com.whatsapp_preferences_daily_events` | مُجمِّع الأحداث اليومية | local | تجميعات الأحداث اليومية | WA |
| `com.whatsapp_preferences_waffle_client_cache` | ذاكرة WAFFLE المؤقتة | server IQ + local | حالة سلامة/إثبات WAFFLE المخزنة مؤقتاً | WA |
| `startup_prefs` | `O77` | user + server ToS + NTP | حالة الإقلاع، أعلام ToS، انحراف الساعة (القسم 5.3) | WA |
| `reg_prefs` | `C06210Dp` (آلة حالة التسجيل) | إدخال المستخدم + server | الرمز، أهلية SMS، 2FA، البريد، طوابع EULA، حالة الجهاز (التقسيم لكل مفتاح `inferred`) | WA |
| `register_phone_prefs` | `RegisterPhone` | إدخال المستخدم | رمز الدولة / إدخال الهاتف (يقرؤه `C40797Hur` لتسجيل النقل) | WA |
| `registration.app.phonenumberentry.RegisterPhone`، `registration.app.verifyphone.VerifyPhoneNumber`، `registration.verifyphone.VerifyPhoneNumber` | prefs الـ Activity / `C40942HyL` | user + server OTP | حالة التسجيل لكل Activity | WA |
| `regregistration_recovery` | `C723537o` | أعلام إجراءات المستخدم | `has_sent_recovery_request_for_group_<jid>` لكل مجموعة | WA |
| `accounts_center_registration_prefs` | `AnonymousClass204` | تسجيل accounts-center | حالة خطأ ربط NTA | WA |
| `AccountDefenceLocalDataRepository_prefs` | `C40513Hp2` | مسار التسجيل | أزمنة انتظار SMS/الصوت (خنق accounts-defence) | WA |
| `multi_account_metadata` | `C28817CfO` | عدادات/طوابع زمنية | حالة جلسة الحسابات المتعددة؛ مصنع MultiAccount فقط | WA |
| `switcher_prefs` | `C5Qi` | إعدادات مبدّل التطبيقات | حالة تعدد المهام | WA |
| `activation_sandbox_pref_file` | `C228989yr` | bootstrap | علم sandbox + عدد الرسائل | WA |
| `connection_requests` | `C55P` | server IQ + user | حالة طلب اقتران الجهاز المرتبط | WA |
| `username_prefs`، `username_pin_upsell_banner` | `AbstractC06490Fo`، `C66W` | user + سحب من server؛ آلة حالة upsell | حالة اسم المستخدم، ظهور/رفض upsell التثبيت | WA |
| `user_notice_prefs`، `consent`، `tos_gating_prefs` | `C08E`، `C1177558b`/`IT7`، `AbstractC06490Fo` (ToSGating) | server IQ/GraphQL + إقرار محلي | الإشعارات، أعلام الموافقة، خنق جلب ToS | WA |

### 4.3 التشفير، المفاتيح، بيانات الاعتماد (أسماء المفاتيح فقط؛ القسم 6)

| الملف | المالك (36.1) | المنشأ | المحتوى / الاستخدام | الوسم |
|-------|---------------|--------|---------------------|-------|
| `keystore` | `C266012a` (AuthKeyStore)، `C17V` (AuthKeyRotationManager) | server (مفاتيح المصافحة، حصة التدوير) + AndroidKeyStore | مفاتيح Noise الساكنة بما فيها مفتاح PQ للخادم | WA |
| `wacrypto` | `CEZ`، الترحيل `CNV` | local | علم ترحيل بذرة معرّف signed-prekey | WA |
| `nc_prefs` | `C0YP`، `C268012u` | مفتاح بيانات وصفية يزوّده server | مفاتيح تشفير بيانات جهات الاتصال الوصفية | WA |
| `migration_export` | `C30570DMu`، `C29158Cld` | مصافحة تصدير من server | مواد مفاتيح مجلوبة مسبقاً لتصدير الدردشة المشفر | WA |
| `ohai_key_config` | `C41897Ic7`، `HUF` | server (جلب OHAI key-config) | مجموعة تشفير HPKE + مفتاح البوابة | WA |
| `security_prefs` | `C13700e6` | مزامنة خصوصية من server؛ cron يومي | وضع الدفاع، القفل، محاسبة رفع privacy-token | WA |
| `bot_pki_crl_prefs` | `DN7` | server IQ (تسليم الشهادات) | سلسلة شهادات PKI للبوتات وكتل CRL | WA |
| `canonical_ent_credentials` | `C29411Dn` | توفير بيانات اعتماد الرفيق (HTTP/JSON) | بيانات اعتماد Meta ENT | WA |
| `fb_credentials_prefs` | `C18190m1` | نفس مسار التوفير | بيانات اعتماد FB مشفرة + شهادات | WA |
| `account_linking_prefs` | `C18080lq` | استجابة XMPP IQ | رموز سلامة WAFFLE قبل الموافقة | WA |
| `nta_bundle_cache` | `NtaBundleCacheManager` | MEX `MexGetCacheableUnlinkedBundleApi` | ذاكرة عميل ربط حسابات WAFFLE | WA |
| `mft_trusted_device_prefs` | `L0X` | استجابة GraphQL mutation | كتلة عامل الجهاز الموثوق | WA |
| `chat_lock` | `C13200dG` | إجراء المستخدم | حالة قفل كل دردشة | WA |
| `acs_token_WA_StatusMusic`، `acs_token_WA_StatusMusicReporting`، `acs_token_WA_Theia` | `AcsTokenRepository` (الاسم = `acs_token_` + الخدمة) | خدمة ACS token | token مصادقة ACS لكل خدمة | WA |

### 4.4 الرفيق / الأجهزة المرتبطة / المزامنة

| الملف | المالك (36.1) | المنشأ | المحتوى / الاستخدام | الوسم |
|-------|---------------|--------|---------------------|-------|
| `syncd_prefs` | `C0UP` (SyncdPrefsManager) | حالة مزامنة الأجهزة المتعددة | آلة حالة bootstrap لمزامنة حالة التطبيق (القسم 5.4) | WA |
| `companion_mode_prefs` | `C051408u` | مخزن طفرات حالة التطبيق؛ حدث تسجيل الخروج؛ local | `primary_features`، `previously_logged_out_from_primary`، `companion_syncd_critical_bootstrap_state` | WA |
| `device_capabilities` | `C721936w`، `C3FP` | دورة حياة الاقتران؛ protobuf مصافحة القدرات | `registered_devices`، مفاتيح قدرات لكل جهاز | WA |
| `group_member_tag_companion_device_capabilities` | `C78193Us` | local + مزامنة server | بوابة member-tag على الأجهزة الرفيقة | WA |
| `linked_device_status_badge`، `cross_sell_desktop_app_pref` | `C28032CGg`، `AnonymousClass205` | IQ الجهاز المرتبط / local | شارة الرفيق، upsell تطبيق سطح المكتب | WA |
| `linked_profiles_cache_pref`، `linked_profiles_private_cache_pref` | `C23410vP`، `C34491Yf` | ربط الحسابات / IQ الرفيق | حل الملفات الشخصية، الحسابات المتعددة | WA |
| `contact_sync_prefs` | `C14430fe` (ContactSyncManager) | server IQ | backoff/آخر مزامنة لكل نطاق | WA |
| `contacts`، `contact_suggestions`، `contacts_restore_state` | `C1JX` (ContactStore)، `C23129A7e`، `J88` | user + local؛ GraphQL؛ مسار النسخ الاحتياطي | ذاكرة جهات الاتصال، الاقتراحات، تنسيق الاستعادة | WA |
| `ig_source_account_cache`، `invite_source_data_pref`، `invites` | `L49`(KT6)، `C36941dF`، `C23190v2` | IQ ربط IG؛ دعوات server | حل حساب المصدر، قائمة الدعوات | WA |
| `pixel_besties` | `C85463lw` | مسار اقتران الجهاز | `device_identifier` للرفيق | WA |

### 4.5 النسخ الاحتياطي، النقل، التخزين

| الملف | المالك (36.1) | المنشأ | المحتوى / الاستخدام | الوسم |
|-------|---------------|--------|---------------------|-------|
| `backup_prefs` | `D1O` (`C22090sX` في 41.6) | واجهة إعدادات النسخ الاحتياطي + المزوّد | حجم/حالة النسخ لكل قاعدة بيانات، المزوّد، أعلام الاستعادة (القسم 5.5) | WA |
| `backup_ui_prefs` | `HXV` | واجهة النسخ الاحتياطي المشفر | حالة واجهة مؤقتة | WA |
| `chat_transfer_prefs` | `C14G` | إعدادات المستخدم | إعدادات نقل الدردشة | WA |
| `vault_backups` | `C30575DMz` | محلّل مستوى النسخ الاحتياطي | بيانات وصفية للنسخ الاحتياطي vault (المزوّد/المستوى)، ذاكرة حجم قاعدة بيانات الدردشة | WA |
| `pref_sticker_shared_file` | `C25659BAf` | user / حالة Drive | بيانات وصفية للملصقات المشتركة | WA |

### 4.6 ميزات المراسلة وحالة الواجهة

| الملف | المالك (36.1) | المنشأ | المحتوى / الاستخدام | الوسم |
|-------|---------------|--------|---------------------|-------|
| `status_prefs` | `C17540kw` | اختيار المستخدم | جمهور/خصوصية/مستلمو الحالة | WA |
| `status_client_prefs` | `C24017Acb` | إصدار الترحيل | ترحيل أرشيف الحالة | WA |
| `status_engagement_daily_preferences_v1` | `c0wx.A03` | مقاييس syncd اليومية | التفاعل لكل حالة | WA |
| `status_logged_qp_events` | `C171577Zv` | مجموعة معرّفات أحداث QP المسجلة | أحداث الترقية السريعة للحالة | WA |
| `status_ranking_prefs`، `BaseXGBRankerModelManager` | `C7Y1`، `AbstractC48403Lel` | حالة الترتيب؛ تنزيل نموذج ML من server | إصدارات نموذج ترتيب الحالة وقائمة السماح؛ كتل JSON لكل يوم مفهرسة بتاريخ التقويم | WA |
| `group_preferences`، `group_bulk_add`، `community_shared_pref` | `C34481Ye`/`AbstractC11500aP`، `C3V4`، `C68702wr` | server IQ (مزامنة push-name)؛ عدّاد native؛ user | إعدادات إشعارات المجموعة، تجربة الإضافة الجماعية، حالة المجتمع | WA |
| `newsletter_prefs` | `C34501Yg`/`C3V0` | server GraphQL | حالة مزامنة/ترحيل النشرات | WA |
| `disappearing_mode_prefs` | `C24775Ap0` | user + طابع زمني | حالة مؤقت وضع الرسائل المختفية | WA |
| `stickers` | `C11080Zd` (StickerStore) | عدادات الاستخدام | أعداد إرسال/حذف الملصقات، أعلام الترحيل | WA |
| `ptt_prefs`، `ptv_prefs`، `conversationSketch`، `soccer_ball_reaction_animation_prefs`، `embeds_prefs`، `extensions_prefs`، `voicemail_pref` | `C65352rH`، `C190258Fx`، `C31023DdJ`، `AbstractC508127v`، `AnonymousClass205`، `C35811FkB` | local / native | معدل وحالة الملاحظات الصوتية/المرئية، قياس الرسم التخطيطي، حركة التفاعل، فهرس التضمين، ملح flows، البريد الصوتي | WA |
| `delay_handler_shared_preferences_v1`، `incoming_stanza_processing_cache_msgs`، `msg_attribute_pref_file`، `in_app_msg_source_pref_file` | `C34591Yp`، `AnonymousClass205`، `C48396Lec` | مهام native مؤجلة؛ stanzas من server؛ بيانات وصفية من server | تأخير الإرسال/الطابور، ذاكرة إزالة تكرار stanza، توجيه سمات الرسالة ومصدرها | WA |
| `badging_pref_file`، `receiver_logging_unprocessed_notifications`، `updates_tab_prefs`، `privacy_disclosure_*`، `privacy_highlight` | `C14930gU`، `C39638HWf`، `C78153Uo`، `C25910zj`/`C5Bu`، `C1KX` | نظام الإشعارات؛ حالة الواجهة؛ إعدادات server | عدد الشارات، تراكم الإشعارات غير المعالَجة، حالة التبويب والإفصاح | WA |
| `subscription_ui_prefs`، `aura_ringtone_cleanup_prefs`، `aura_upsell_impression_prefs` | `C38831gO`، `C18780n0`، `C33516Ekz` | تفاعل المستخدم | حالة واجهة الاشتراك المميز/upsell | WA |
| `bloks`، `com.whatsapp.psa.qp_surface` | `C29016Ciu`، `C39737HaU` | ذاكرة Bloks؛ server GraphQL (QP/PSA) | ذاكرة تعريفات المكوّنات، ظهور أسطح QP | WA |
| `network_resources_pref`، `preloads_prefs`، `default-cask-metadata` | `C23950wS`، `C40322HlE`، `IER` (CaskCache) | حالة جلب الشبكة؛ تهيئة native | إصدارات التحميل المسبق/التخزين المؤقت للأصول وإخلاؤها | WA |
| `route_selector_prefs` | `C09100Qc` (RouteSelector) | JSON من server (`media_conn`) | ذاكرة مسار الوسائط (القسم 5.6) | WA |
| `block_reasons_prefs`، `report_reasons_prefs` | `C82543fj`، `EvJ` | server GraphQL/JSON | نصوص أسباب الحظر/الإبلاغ المحلية | WA |
| `biz_opt_out` | `C44721rk` | server IQ + local | الانسحاب من التجارة للأعمال لكل jid/علامة | WA |

### 4.7 المكالمات

| الملف | المالك (36.1) | المنشأ | المحتوى / الاستخدام | الوسم |
|-------|---------------|--------|---------------------|-------|
| `voip_prefs` | `C14D` | كشف الكاميرا/الكوديك/relay | JSON قدرات الكاميرا لكل كاميرا، أعلام دعم الكوديك، `previous_call_peer_id` و`previous_relay_call_uuid` (معرّفات؛ لم تُقرأ القيم هنا) | WA |
| `voip_time_series_pref` | `C29469CrA` | مُجمِّع تحليلات VoIP | سلسلة زمنية لجودة المكالمات | WA |
| `unacked_call_stanzas` | `C78153Uo` | مخزن stanza لـ XMPP | تسليم موثوق لأحداث المكالمات | WA |
| `outgoing_offer_tracker` | `C43561po` | تسجيل user/الدفع | آلة حالة عرض الدفع (ليست عرض مكالمة رغم المجموعة التي ظهرت فيها) | WA |

### 4.8 المدفوعات

| الملف | المالك (36.1) | المنشأ | المحتوى / الاستخدام | الوسم |
|-------|---------------|--------|---------------------|-------|
| `com.whatsapp_payment_preferences` | `C14380fZ` | server IQ + user | prefs وسيلة الدفع، إعدادات UPI | WA |
| `payment_daily_usage_preferences`، `payment_handle_prefs`، `hybrid_payment_methods_used` | `EvT`، `C5KI`، `C262010m` | سلال native يومية؛ حالة النموذج؛ مزامنة الاستخدام | مقاييس الاستخدام، بحث المعرّف (handle)، أعداد الوسائل لكل نشاط تجاري | WA |
| `vpa_daily_prefs`، `vpa_payment_handle_prefs`، `vpa_txn_prefs`، `qr_code_daily_prefs`، `qr_code_txn_prefs` | `C5KI` | user + server (UPI) | حالة معاملات VPA/QR والحدود اليومية | WA |
| `p2p_pills_thread_entry_point` | `AnonymousClass389` | تفاعل المستخدم | حالة واجهة دفع P2P | WA |

انظر [WA_PAYMENTS.md](WA_PAYMENTS.md) لسطح المدفوعات نفسه.

### 4.9 الذكاء الاصطناعي

| الملف | المالك (36.1) | المنشأ | المحتوى / الاستخدام | الوسم |
|-------|---------------|--------|---------------------|-------|
| `meta_ai_prefs` | `C16590jJ`/`C24757Aoi` | server (GraphQL/IQ) + AB | وضع اختيار النموذج، عدادات tooltip، طوابع الحصة، JSON `serialized_model_selection_modes` | WA |
| `bonsai_prefs` | `C4EV` | إدخال المستخدم (مُرحَّل من age_experience) | قبول ToS لكل ميزة (القسم 7) | WA |
| `ai_subscription_prefs` | `C205188rG` | server GraphQL | المستوى/الأرصدة/المزايا | WA |
| `paa_prefs`، `wabai_consent_prefs` | `C5ZK`، `C717634u` | server GraphQL/IQ + موافقة | تتبع موافقة AI (المستهلك، Business-AI) | WA |
| `foa_linking_eligibility_prefs_file`، `foanative_sharedprefs` | `C34491Yf`، `ModelSelectionRepository` | server | أهلية ربط Meta-AI (FOA)، أوضاع اختيار النموذج | WA |
| `ml_prefs` | `G59` (ExecutorchModelLoaderImpl) | محمّل النماذج | إدارة نماذج integrity-AI | WA |
| `tee_prefs`، `tee_test_prefs` | `C16670jR`، `C38441fk` | تجاوز مستوى الإعداد + انتهاء الصلاحية؛ إعداد الاختبار | اختيار مستوى TEE (Theia) على الجهاز | WA |
| `music_prefs` | `C8XY` | server/GraphQL | معرّفات مزوّد الموسيقى لـ Theia/الحالة (بشكل معرّفات، لم تُقرأ) | WA |
| `private_ai_prefs`، `scam_detection_prefs`، `usernames_prefs`، `wa_tethered_*` (`wa_tethered_inbox_`، `wa_tethered_inbox_meta`، `wa_tethered_shortcake_recovery`) | n/a (أُدخلت بعد 36.1) | n/a | نصوص أسماء حرفية موجودة في smali (1، 3، 2، 6 أصناف)؛ المحتويات لم تُقرأ | WA |
| ملفات prefs `hatch_*` / `muse_*` | n/a (أُدخلت بعد 36.1) | n/a | انظر القسم 4.10 | WA |

### 4.10 prefs الخاصة بـ Hatch / Muse (جديدة منذ 36.1)

جهاز 2.26.49.6 فيه 87 ملفاً جديداً (`hatch_*`، `muse_*`، `acs_token_WA_*`، `private_ai_prefs`، `scam_detection_prefs`، `usernames_prefs`، `wa_tethered_*` وغيرها؛ `found`، أسماء فقط). النصوص الحرفية لأسماء ملفات prefs في شجرة smali للمستهلك 2.27.2.2 (`found`؛ المحتويات لم تُقرأ):

`hatch_abra_token_prefs`, `hatch_approval_notification_prefs`, `hatch_artifacts_library_prefs`, `hatch_connectors_cache`, `hatch_contacts_muse_status_prefs`, `hatch_linked_status_prefs`, `hatch_media_prefs`, `hatch_option_selections_prefs`, `hatch_pairing_prefs`, `hatch_peer_pairing_prefs`, `hatch_seen_artifacts_prefs`, `hatch_spaces_prefs`, `hatch_vm_type_hint_prefs`؛ الملفان `hatch_group_agent` و`hatch_group_agent_debug` لمصنع MultiAccount فقط (القسم 2.1). الغرض من كل ملف `inferred` من الاسم؛ انظر [WA_HATCH_MUSE.md](WA_HATCH_MUSE.md).

### 4.11 القياس عن بعد والمقاييس اليومية

| الملف | المالك (36.1) | المنشأ | المحتوى / الاستخدام | الوسم |
|-------|---------------|--------|---------------------|-------|
| `wam_prefs`، `wamo_afs_pref`، `WAMO_PREFERENCES` | `C24758Aoj`، `C41889Ibz`، `C08E` | مُجمِّع WAM؛ حالة AFS؛ WAMO + AB من server | ذاكرة مقاييس التحليلات، التفريغ غير المتزامن، أخذ العينات/المفاتيح | WA |
| `chatCounts` | `L49`/`C13130d9` | عدادات local + WAM | عدادات لكل دردشة، `thread_user_secret` (القسم 5.7) | WA |
| `bizIntegrityTelemetry`، `biz_integrity_logger`، `biz_integrity_logger_settings` | `C38340GoT`، `PTF`، `C51907NLt` | مسار الإرسال/الاستقبال | `thread_user_secret` الخاص بـ WAM + وقت البدء؛ أعداد الرسائل/الخيوط اليومية لكل نشاط تجاري؛ تجزئات الرسائل المسلَّمة | WA |
| `integrity_ai_inference_daily` | `E7T` | استدلال AI native | تحليلات استدلال integrity-AI | WA |
| `thread_interaction_{Ai,Biz,CoreConsumer,Integrity,Notification,PrivateIntegrity,Voip}ThreadInteractionData`، `thread_interaction_conf`، `thread_interaction_at_creation_store` | `C48460Lfi` (ThreadInteractionFactory) | تسجيل تفاعل لكل نطاق؛ ts الإنشاء + مسح CMC | تسجيل تفاعل الخيط لكل نطاق | WA |
| `media_bandwidth_shared_preferences_{new,v2,v4}`، `media_daily_usage_preferences_v1`، `media_engagement_daily_preferences_v1`، `media_user_engagement_daily_preferences` | `C173897dq`، `C181387rM`، `C173537dE`، `C8EP`، `C184347wb`، `C7XC` | عينات عرض النطاق؛ سجلات يومية | تكييف معدل البت/الجودة، تحليلات تفاعل الوسائط | WA |
| `time_spent_prefs`، `time_spent_logging_prefs`، `thread_switch_counter`، `chat_message_engagement_pref`، `chat_display_name_logging` | `C34521Yi`، `C1D7`، `C0GS`، `C28244CPb`، `DNC` | متتبع الحضور؛ عدادات | مقاييس زمن التفاعل والتبديل بين الخيوط | WA |
| `single_emoji_message_daily_logging_pref`، `transcription_daily_logger`، `about_consumption_daily_logger`، `entry_point_conversions_for_sending`، `daily_metrics_prefs`، `offline_resume_metrics`، `ctwa_user_journey_metadata`، `mc_fetch_tracker` | `C23960wT`، `L49`/`KG3`، مسجّل يومي، `C08E`/`C30989Dck`، `AnonymousClass122`، `C38011f2`، `ECD`، `C34461Yc` | عدادات native/local | مقاييس التجميع اليومي والقمع (funnel) | WA |
| `core_health_event_pref_file`، `app_health`، `anr_shared_prefs`، `ntp-scheduler`، `i_infra_prefs`، `instrumentation` | `C25539B5o`، `C66142sf`، `C28299CRn`، `CP6`، `C66212sm`، `C36381cK` | أحداث بدء native؛ دورة الحياة؛ عدادات NTP | البدء البارد/الدافئ، الاستيقاظات، طوابع خروج audio-NR synth، نبض مزامنة الوقت، تغليف الجهاز | WA |

### 4.12 الأطراف الثالثة والمشترك من Meta

| الملف | المصدر | المحتوى / الاستخدام |
|-------|--------|---------------------|
| `com.google.android.gms.appid` | `3P` Play Services | معرّف نسخة تطبيق Play |
| `com.google.firebase.messaging` | `3P` FCM | حالة token/اشتراك FCM |
| `com.google.mlkit.internal` | `3P` ML Kit | معرّف نسخة SDK + بيانات النموذج الوصفية |
| `FirebaseHeartBeat<base64>` | `3P` Firebase | نبض؛ اسم الملف يضمّن سلسلة base64 للمشروع/التثبيت (لم تُفك هنا) |
| `AwOriginVisitLoggerPrefs`، `WebViewChromiumPrefs` | `3P` Android WebView | تحليلات WebView، أعلام الميزات/الإصدار |
| `lacrima` | `Meta` مبلّغ الأعطال Lacrima | أحداث الأعطال، طابع الإقلاع، معرّف مستخدم عبر التطبيقات (بشكل معرّف، لم يُقرأ)؛ انظر [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) 10.2a لملفات ذاكرة Lacrima |

---

## 5. عائلات مفاتيح الملفات البنيوية

### 5.1 عائلة `ab-props` (مسح 2.26.34.4، جهاز 2.26.49.6، نصوص 2.27.2.2 الحرفية)

| عائلة المفتاح | النوع | المعنى | الإصدار |
|---------------|-------|--------|---------|
| `<numeric code>` (سلسلة رقمية صرفة، مثلاً 5 خانات) | boolean / int / string / float / long | قيمة AB prop مخزنة مؤقتاً بكود السلك؛ الأسماء لا تغادر العميل أبداً، الكود هو مفتاح الذاكرة (يطابق [WA_AB_PROPS.md](WA_AB_PROPS.md)) | 34.4؛ 6,321 مفتاحاً رقمياً من 6,357 سطراً (boolean 5,180، int 891، string 242، float 36، long 3، set واحدة) |
| `<code>_expo_key` | string | token تسجيل التعرض لكل prop (مجموعة فرعية من الأكواد)؛ الغرض `inferred` | 34.4: ~20 كوداً؛ جهاز 49.6: 412 مدخلاً |
| `ab_props:sys:last_daily_expo_key_update` | long | طابع التحديث اليومي لمفتاح التعرض | `found` في 49.6 ونصوص 2.27.2.2 الحرفية |
| `ab_props:sys:refresh`، `:config_key`، `:fetch_attemp_count` (الخطأ الإملائي محفوظ)، `:last_error_code`، `:last_exposure_keys` (set)، `:private_experimentation_id` | long / string / int / set | محاسبة الجلب | `found` نصوص 2.27.2.2 الحرفية |
| `ab_props:sys:last_version`، `:last_refresh_time`، `:config_hash`، `:fetch_app_version` | متنوعة | موجودة كنصوص حرفية في 2.27.2.2؛ على جهاز 49.6 يظهر `last_version` و`fetch_app_version` فقط في `ab-props-backup`، و`last_refresh_time`/`config_hash` في أي ملف ab-props لا | النصوص `found` 2.27.2.2؛ الجهاز `found` 49.6 |
| `mc_expo:sys:ab_key`، `mc_expo:sys:last_exposure_keys` | string / set | فضاء أسماء ثانٍ لمفتاح التعرض | `found` جهاز 49.6 ونصوص 2.27.2.2 الحرفية |
| `ab_private_props:sys:last_assigned_codes`، `:last_read_time_ms`، `:last_fetch_time_ms` | string / long | محاسبة `ab-private-abprop` (7 مفاتيح على جهاز 49.6) | `found` |
| `ab-prechatd-props` | n/a | 34.4: مفتاح واحد (`last_daily_expo_key_update`)؛ جهاز 49.6: خريطة فارغة بحجم 65 بايت. النص الحرفي لاسم الملف لا يزال مستخدماً في 2.27.2.2؛ هل هو فارغ هناك `unknown` | `found` / `unknown` |
| `com.whatsapp_preferences`: `ab_props:hash_v2` (سلسلة JSON)، `ab_offline_props:offline_exposure_strings`، `ab_offline_props:offline_exposure_hash_strings` (مجموعات من تسميات الأفواج مفصولة بـ pipe) | string / set | تجزئة سلامة الفهرس وأفواج التعرض دون اتصال (القيم لا تُعاد) | `found` 34.4 / 49.6 |
| `groupAbProps`: `<groupJid>_<code>_value`، `_lastRefreshHash`، `_nextRefreshTimeInSeconds`؛ أُضيفت `_<code>_exposureKey`، `_lastExposureKeyUpdateTime`، `_exposureKeysSet` (توجد أيضاً بادئات `N-N@g.us` بشرطة) | boolean / string / long / set | props على مستوى المجموعة، مفهرسة لكل JID مجموعة (JID لا يُعاد) | لواحق الأساس 34.4؛ الإضافات `found` 49.6؛ النصوص الحرفية الخمسة كلها `found` 2.27.2.2 |

فحص متقاطع (`found` 34.4، مطابقة الكود فقط): `groupAbProps` يحمل الأكواد **27025** و**23245** و**23246** و**28358**، وتطابق أربعاً من props مستوى المجموعة في [WA_AB_PROPS.md](WA_AB_PROPS.md) (`poll_hide_voters_enabled_group_level`، `group_history_send_group_level`، `group_history_settings_toggle_ui_group_level`، `poll_creator_edit_enabled_group_level`). كونها "نفس الـ prop" عبر العملاء `inferred`. الأكواد **31456** و**29275** و**21609** لم يكن لها تطابق في ذلك الجدول (`inferred`: props مجموعات أحدث من لقطة AB-props).

### 5.2 `com.whatsapp_preferences_light` (مسح 34.4: 490 سطراً، ~239 مفتاحاً)

الأنواع: boolean 62، int 49، long 80، string 291 ظهوراً، خريطة واحدة، 3 sets. بيان بمجالات الميزات المتتبَّعة محلياً؛ أسماء المفاتيح فقط.

| الموضوع | أسماء المفاتيح | النوع |
|---------|----------------|-------|
| إعدادات الخصوصية | `privacy_linkpreview`, `privacy_status`, `privacy_groupadd`, `privacy_channelcreation`, `privacy_calladd`, `privacy_profile_links`, `privacy_online`, `privacy_last_seen`, `privacy_profile_photo`, `privacy_stickers`, `privacy_cover_photo`, `privacy_channelview`, `privacy_setting_messages_brigading`, `read_receipts_enabled` | int enum (الجميع/جهات الاتصال/لا أحد) / bool |
| تجميع tctoken | `privacy_token_batch_offset_sec`, `privacy_token_last_batch_time_sec`, `nct_salt` (41.6) | long / ملح؛ انظر [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md) |
| التسجيل / هوية هذا التثبيت | `registration_jid`, `registration_lid`, `cc`, `ph`, `self_lid`, `new_jid`, `registration_state`, `registration_initialized_time`, `registration_success_time_ms`, `registration_wipe_info_timestamp`, `reg_attempts_check_exist`, `reg_attempts_generate_code`, `reg_attempts_verify_code`, `registration_push_notif_code`, `registration_biz_registered_on_device`, `previous_registration_action`, `previous_registration_screen`, `pref_country_code_of_logged_out_user`, `pref_phone_number_of_logged_out_user` | string / int / long / bool؛ تمسحها `RegistrationManager.A0I` (41.6)؛ القيم محجوبة |
| ADV / معرّف الهاتف | `adv_raw_id`, `adv_current_key_index`, `adv_timestamp_sec`, `adv_last_device_job_ts`, `phoneid_id`, `phoneid_timestamp`, `phoneid_last_sync_timestamp` | مختلط؛ القيم محجوبة |
| Push / ما يجاور الهوية | `self_user_name`, `push:push_pkey_data`, `push:push_pkey_generate_ts`, `push:most_recent_push_received_ts`, `push:recent_push_ts`, `push:recent_push_transport`, `encrypted_rid`, `c2dm_reg_id`, `c2dm_app_vers` | string / long؛ القيم محجوبة |
| مفاتيح الميزات | `input_enter_send`, `has_ever_set_color_scheme`, `has_ever_set_wallpaper`, `has_ever_set_chat_theme`, `has_sent_gif`, `md_messaging_enabled`, `archive_v2_enabled`, `notify_new_message_for_archived_chats`, `is_last_video_autoplay_mute`, `signal_protocol_store_is_new`, `underage_account_banned`, `spam_banned` | bool |
| nux التهيئة | `qr_education`, `ephemeral_nux`, `ephemeral_kic_nux`, `group_status_creation_tooltip_nux`, `show_nux_group_status_v2`, `wac_intro_shown`, `show_account_switching_toast` | bool / int |
| محاسبة cron | `last_read_conversation_time`, `last_login_time`, `last_daily_cron`, `last_daily_event`, `last_heartbeat_login`, `last_app_open_timestamp`, `next_daily_cron_catchup`, `next_randomized_daily_cron`, `app_background_time` | long |
| Emoji / لوحة المفاتيح | `top_emojis`, `emoji_search_algorithm_version`, `emoji_dictionary_info`, `wa_dictionary_version`, `expressions_keyboard_selected_tab`, `expressions_tray_peek_height_portrait`, `keyboard_height_portrait`, `interface_font_size` | string / int |
| مزامنة متجر الملصقات | `sticker_store_last_fetch_time`, `sticker_store_etag`, `sticker_store_backoff_time`, `sticker_store_backoff_attempt`, `sticker_picker_initial_download` | long / string / int |
| منح أذونات وقت التشغيل | `android.permission.ACCESS_FINE_LOCATION`, `android.permission.ACCESS_COARSE_LOCATION`, `android.permission.POST_NOTIFICATIONS` | string (طابع المنح، `inferred`) |

نحو 150 مفتاحاً إضافياً (تجزئة إشعارات المكالمات، رموز النسخ الاحتياطي، تحقق autoconf/FEO2، مؤقتات الموقع المباشر، عدادات مزامنة الانضمام للمجموعات، ذاكرة الدول المؤهلة للموسيقى، دورة upsell تثبيت اسم المستخدم) لم تُحصَ (`unknown`، مذكورة في القسم 13).

### 5.3 `startup_prefs` (36 مفتاحاً في 34.4)

| المفتاح / العائلة | النوع | المعنى | الإصدار |
|-------------------|-------|--------|---------|
| `registration_state` | int enum | آلة حالة التسجيل؛ محمولات `C06810Gk` تختبر 0/1 ابتدائي، 3، 4، 5، 8 (flash verify)، 12، 15، 17 (email OTP)، 20، 23 | `found` 41.6 |
| `startup_migrated_version` | int | هدف الترحيل **20** في 2.26.41.6، **21** في 2.27.2.2 (`WaStartupSharedPreferences` تقارن بـ `0x15`، تسجل `upgrade from: N to: 21`، وتشغّل قائمة الترحيل دون الهدف) | `found` |
| `master_tos_accepted`، `smb_master_tos_accepted`، `ai_open_group_tos_accepted`، `ai_studio_tos_accepted`، `ai_tee_group_tos_accepted`، `ai_world_tos_accepted`، `ai_privacy_tos_accepted`، `ai_group_call_tos_accepted`، `side_chat_tos_accepted`، `incognito_tos_accepted`، `bonsai_agent_tos_accepted`، `bonsai_invoke_tos_accepted`، `bonsai_meta_ai_shortcut_tos_accepted` | bool | مرآة محلية لقبول AI ToS (القسم 7)؛ أعلام `*_discover_tos_accepted` موجودة في 34.4 فقط | `found` 34.4؛ نصوص 2.27.2.2 الحرفية في `X/1ec` |
| `app_lock_auth_needed`، `is_following_newsletters`، `privacy_group_creation_enabled`، `paa_from_pma_in_overflow_menu` | bool | حالة الميزة/القفل | `found` 34.4 |
| `async_tasks_pending_for_version_change`، `run_on_connect_tasks_for_version_change` | bool | بوابات مهام تغيير الإصدار | `found` 34.4 |
| `force_db_check`، `force_wadb_check` | bool | فرض فحص السلامة لـ msgstore / `wa.db` (يمسحها `C0HS.BoJ`، `C12650bW.onCreate`) | `found` 41.6 |
| `pending_repair_db_name`، `_db_file_id`، `_corruption_type`، `_attempt_count`، `_request_id`، `_timestamp`، `_gate_suppressed` | string / int / long / bool | طابور إصلاح قاعدة البيانات | `found` 41.6 |
| `client_server_time_diff`، `client_ntp_time_diff` | long | انحراف الساعة (ms) | `found` 34.4 |
| `pref_device_type`، `registration_device_id` (ترتيبي صغير)، `profile_photo_thumb_id`، `profile_photo_full_id`، `privacy_dependent_account_messages`، `most_recent_navigated_to_home_tab_id`، `year_class_cached_value_pref`، `year_class_cached_value_2016_pref`، `version` (سلسلة إصدار التطبيق)، `privacy_fingerprint_enabled`، `night_mode` | مختلط | بنيوي | `found` 34.4 / 41.6 |
| `push_name` | string | اسم العرض الخاص | المفتاح فقط؛ القيمة محجوبة |

### 5.4 `syncd_prefs`

| المفتاح | النوع | الإصدار / ملاحظة |
|---------|-------|------------------|
| `syncd_dirty`, `syncd_bootstrap_state`, `mutation_counter`, `is_syncd_pure_lid_session` | int / int / long / bool | 34.4؛ نصوص حرفية في `X/0jX` / `X/0l8` في 2.27.2.2 |
| `syncd_first_companion_reg_logging_time`, `syncd_last_device_reg_time` | long | 34.4؛ `syncd_last_device_reg_time` في `X/0eu` في 2.27.2.2 |
| `syncd_bootstrapped_mutations` | set من ~51 اسم نوع طفرة (مثلاً `setting_chatLock`, `thread_pin`, `mute`, `archive`, `label_edit`, `call_log`, `star`, `interactive_message_action`, `device_capabilities`, `lid_contact`, `waffle_account_link_state`) | 34.4؛ على جهاز 49.6 يظهر فقط في النسخة الخاصة بالحساب |
| `syncd_dirty_reason`, `syncd_failure`, `syncd_last_companion_dereg_time`, `syncd_last_companion_dereg_logging_time`, `syncd_last_lthash_consistency_check_time`, `syncd_has_logged_snapshot_mac_mismatch_in_patch` | مختلط | أُضيفت بعد 34.4 (`found` 49.6؛ النصوص الحرفية دون تغيير في 2.27.2.2) |

هل `syncd_bootstrapped_mutations` يساوي قائمة أنواع الإجراءات في [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md) لم يُقارَن (`unknown`؛ الأسماء توحي بذلك، `inferred`). `syncd_prefs` في المستوى الأعلى فيه 3 مفاتيح فقط على جهاز 49.6، لذا معظم المفاتيح لكل حساب أو تعتمد على الحالة.

### 5.5 `backup_prefs` (44 مفتاحاً في 34.4)

| عائلة المفتاح | النوع | المعنى |
|---------------|-------|--------|
| `<db>_backup_size`، `<db>_backup_status` لـ `wa-db`، `stickers-db`، `commerce-db`، `chat-settings`، `status_db`، `chatlock_backup`، `payment-backgrounds-v2`، `offloaded-media.db`، `avatar-token` | long / int enum | محاسبة النسخ الاحتياطي لكل قاعدة بيانات |
| `gdrive_state`، `backup_provider`، `backup_encryption_method`، `encrypted_backup_fleet_migration_state`، `encrypted_backup_num_attempts_remaining`، `google_restore_result`، `msg_restore_timestamp`، `last_seen_app_version`، `device_backup_integration_enabled`، `cloud_api_type` (مثلاً تسمية مزوّد)، `gdrive_setup_user_prompted_count` | int / string / long / bool | حالة المزوّد والاستعادة (`C22090sX`، 41.6) |
| `blocking_restore_in_progress`، `restore_was_skipped`، `restore_funnel_logging_enabled`، `restore_second_verification_needed`، `is_new_device_backup_user`، `force_base_backup_after_lid_migration` | bool | أعلام الاستعادة |

### 5.6 `route_selector_prefs`

مفتاح واحد، `media_conn` (string، JSON). يحمل الـ JSON أيضاً auth token وIP token، لذا القيمة لا تُعاد أبداً. أسماء الحقول (`found` 34.4 و49.6 و2.27.2.2؛ الصنفان `X/26p` و`X/1o7`): `auth_token`، `conn_ttl`، `auth_ttl`، `max_buckets`، `hosts` (مصفوفة من `{hostname, ip4, ip6, fallback_hostname, fallback_ip4, fallback_ip6, download_buckets, type, force_ip}`)، `send_time_abs_ms`، `last_id`، `is_new`، `max_autodownload_retry`، `max_manual_retry`، `ip_token`، `set_ip_token`؛ ويُظهر 2.27.2.2 أيضاً النصوص الحرفية `type` و`upload` و`download`. سياق السلك: [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md). الدرس: اسم ملف يبدو بنيوياً قد يخفي token داخل قيمة سلسلة JSON.

### 5.7 ملفات بنيوية صغيرة

| الملف | المفاتيح (الأنواع) | ملاحظات |
|-------|--------------------|---------|
| `chatCounts` | عدادات لكل دردشة؛ `thread_user_secret` (32 بايت عشوائية، base64) | `WamThreadIdManager` يطبق HMAC على معرّفات الخيوط بالسر؛ `RP5.A0w` تحفظه عبر إعادة الضبط (41.6)؛ نص حرفي في 2.27.2.2 |
| `critical_event_client_prefs` | `build_version` (int)، `critical_event_client_config` (string: ~50 ثلاثية `<event>:<sample-rate>:<epoch-ms>` مضمومة بـ `;`) | قواعد أخذ العينات، طوابع تحديث الإعداد؛ النصوص الحرفية `X/7RO` (2.27.2.2) |
| `security_prefs` | `defense_mode_enabled`، `defense_mode_server_enabled`، `eavesdrop_detection_enabled`، `lockout_*` لكل فئة (bool)، `privtok_reliability_last_upload_msec` (long) | `lockout_*` ووضع الدفاع تكتبهما `C24420AjD.Bpz(Map)` من مزامنة خصوصية من server؛ طابع الرفع بواسطة `C24044Ad3` (الوسم `PrivacyToken`) عند cron اليومي |
| `tos_gating_prefs` | `tos_acceptance_state_<suffix>` (int enum)، `tos_last_refresh_timestamp_<suffix>` (long)، `tos_fetch_iteration`، `request_refresh_rate_seconds` | اللاحقة هي `20210210`، تُبنى كبادئة + لاحقة؛ حقل "seconds" مقيَّس بالميلي ثانية (يوم واحد)، عدم تطابق التسمية/الوحدة `inferred` |
| `username_prefs` | `username_reservation_state` (string enum)، `username_ever_reserved`، `username_ever_created`، `username_pin`، `is_username_revoked`، `is_teen_account` | `username_fetched` (34.4) ليس نصاً حرفياً في 49.6 ولا 2.27.2.2؛ على جهاز 49.6 كان `username_ever_reserved` و`username_fetched` غائبين و`username_ever_created` موجوداً |
| `interop_ui` | `unified_inbox_option`، `who_can_add_me_to_interop_groups` (int enums)، `has_previously_onboarded` (bool)، سلاسل أسماء تطبيقات بمفاتيح رقمية، المجموعة `optedInIntegratorNames` | النص الحرفي `has_previously_onboarded` في `InteropSettingsMainFragment`، `X/Juj` (2.27.2.2)؛ غير موجود على جهاز 49.6 |
| `interop_badge_prefs` | `pref_interop_badge_{home,setting,account,third_party_chats}_state` (int) | النص الحرفي في 2.27.2.2 `found` |
| `newsletter_prefs` | `newsletter_status_self_reactions_fetched`، `newsletter_message_received`، `newsletter_migrated_version`، `newsletter_multi_admin_nux`، `newsletter_wrong_ref_cleanup_version`، `newsletter_my_reactions_fetched`، `reco_newsletters_are_interest_filtered` + long واحد | 34.4 |
| `disappearing_mode_prefs` | `disappearing_mode_duration_int` (ثوانٍ)، `after_read_duration_int`، `disappearing_mode_timestamp` | 34.4 |
| `embeds_prefs` | `pref_key_index_state_version` (int)، `pref_key_oldest_to_be_indexed_ts` (long؛ `Long.MAX_VALUE` هي قيمة الحراسة "غير مضبوط") | 34.4 |
| `block_reasons_prefs` | `biz_block_reasons` (JSON لتسميات محلية)، `_language`، `_country`، `_version`، `_api_back_off_days`، `_api_cooling_timestamp` | 34.4 |
| `contact_sync_prefs` | longs للـ backoff/المزامنة الكاملة لكل نطاق لـ `text_status`، `reachability`، `delta`، `contact`، `sidelist`، `disappearing_mode`، `business`، `lid`، `devices`، `status`، `payment`، `bot`، `picture`؛ `contact_version` (int)؛ مفتاح واحد يحمل قيمة بشكل بريد إلكتروني (المفتاح محجوب هنا، القيمة لم تُقرأ أبداً) | 34.4 |
| `network_resources_pref` | 76 مفتاح `int downloadstate/<asset-id>`، قيمة وحيدة ملاحَظة 3 (قيمة حراسة الاكتمال، `inferred`) | 34.4 |
| `stickers` | عدادات استخدام int (`sticker_send_count`، `sticker_send_from_favorites_count`، `sticker_pack_delete_count`، ...)، أعلام ترحيل bool (`third_party_sticker_migration_completed`، `third_party_sticker_cache_cleanup_completed`، `pref_avatar_workers_cancelled`) | 34.4 |
| `meta_ai_prefs` | `meta_ai_selected_mode` (int enum)، `ai_default_bot_ftux_state`، `meta_ai_overscroll_tooltip_count`، `meta_ai_threads_tooltip_seen`، `straw_hat_ab_prop_state` (bool؛ علم يعكس AB، `inferred`)، `meta_ai_premium_model_quota_exceeding_ts`، `serialized_model_selection_modes` (JSON: معرّف/نوع/عنوان/عنوان فرعي/أيقونة النموذج)، `model_selection_last_fetch_ts` | 34.4 |

---

## 6. prefs الحاملة لبيانات الاعتماد والمفاتيح (أسماء فقط)

لا قيمة في هذه الملفات أُعيدت أو قُرئت لهذا التقرير بخلاف أسماء المفاتيح. معرّفات المالك/الكاتب/القارئ هي 2.26.36.1 (`found`) ما لم يُوسم غير ذلك.

| الملف | المفاتيح / البنية | الكاتب (مصدر البيانات) | القارئ / الاستخدام | المستوى |
|-------|-------------------|------------------------|--------------------|---------|
| `keystore` | `client_static_keypair_enc`, `client_static_keypair_pwd_enc`, `client_static_keypair_enc_success`/`_failed`, `can_user_android_key_store`, `server_static_public` (X25519 بطول 32 بايت), `server_static_pq_public` (مفتاح PQ KEM عام بحجم ~800 بايت), `remaining_auth_key_rotation_attempts`, `last_failed_/last_succeeded_auth_key_rotation_attempt`, `android_key_store_verified_failures` | `C266012a.A0B()` تختم زوج مفاتيح Noise الساكن للعميل بـ AndroidKeyStore (JNI)؛ `_pwd_enc` هو البديل الاحتياطي المبني على password-KDF ويُستخدم عندما `can_user_android_key_store=false`؛ تدوير `C17V`: الحصة من استجابة IQ لمفتاح المصادقة، backoff لإعادة المحاولة 30 دقيقة، حد أدنى للفاصل 24 ساعة | مفاتيح Noise الساكنة للمصافحة؛ الاسترداد عند تجاوز عتبة الفشل. ربط فك التشفير/Baileys: [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) 5.1 (`tested` هناك، 2.26.36.1) | `found`؛ نصوص 2.27.2.2 الحرفية `X/2H6`, `X/18W`, `X/OYR`, `X/18a` |
| `ohai_key_config` | `id`, `kem`, `kdf`, `aead`, `public_key`, `expiration_date` | جلب OHAI key-config (`WaOhaiHttpClient`، `X/HcW` في 2.27.2.2)؛ موضع الكتابة الفعلي غير ظاهر في Java | `HUF` (مدير OHAI) يغلّف طلبات Private Processing. المعرّفات الملاحَظة على جهاز 36.1: `kem=32` (DHKEM X25519 / HKDF-SHA256)، `kdf=1` (HKDF-SHA256)، `aead=1` (AES-128-GCM)، `id=150`؛ هذا يصحح تخميناً سابقاً بـ ChaCha20-Poly1305. القيم تأتي من server ولم تُعد قراءتها في 2.27.2.2 | الحقول `found`؛ موضع الكتابة `inferred` |
| `nc_prefs` | `encryption_secret_key`, `encryption_secret_key_list` (مجموعة تدوير مع معرّفات المفاتيح), `Base64(protobuf)` | `C268012u.A05()` من مفتاح بيانات وصفية يزوّده server | `C268012u.A01()/A02()` تشفّر/تفك ClientContactMetadata؛ `A04()` تمسح | `found` |
| `migration_export` | `/export/enc/prefetched/{owner, version, account_hash, server_salt, seed, last_fetch_time}` | `C29158Cld.A02()` من مصافحة تصدير من server | `A01()` تشتق مفاتيح تشفير التصدير (`seed` مادة أساسية، `server_salt` ملح KDF)؛ `A08()` تمسح المفاتيح عند الاكتمال | `found` |
| `wacrypto` | `signed_prekey_id_seed_migration_completed` (bool) | `CNV.A00()` ترحيل محلي | يتحكم بين توليد معرّف signed-prekey في Signal القديم والمبني على البذرة | `found` |
| `canonical_ent_credentials` | `fb_id`, `access_token`, `password`, `timestamp_ms`, `ttl_seconds`, `analytics_claim`, `user_lid` | `C29411Dn.A05` عبر `CanonicalUserCompanionDeviceManager.onCredentialsReceived(...)` (توفير بيانات اعتماد الرفيق HTTP/JSON، الطبقة الوسيطة `C18180m0` = FBCredentialsStore) | `A00()` تقرأ بنية بيانات الاعتماد، بوابتها `A04()` (يجب أن يطابق `user_lid` المخزن LID الحساب الحالي) وAB props. جانب حساب Meta من تسجيل الدخول؛ جانب WhatsApp هو OPAQUE | `found` |
| `fb_credentials_prefs` | `pref_fb_user_credentials_encrypted` (كتلة JSON مشفرة), `pref_fb_user_certs_encrypted`, `pref_fb_canonical_credential_validation_status_<id>` | `C18190m1.A01()` من نفس مسار التوفير، مشفرة عبر `C18270m9.A01()` | `C18180m0.A03()` تفك التشفير؛ ربط WAFFLE/accounts-center | `found` |
| `account_linking_prefs` | `pre_consent_bloks_integrity_{timestamp, disclosure_id, df_token, enc_token, jurisdiction}` (df/enc بصيغة Base64؛ فارغة في التفريغ) | `C139275yi` (معالج `BloksPreConsentGraphqlIntegrityCheck`) من استجابة XMPP IQ | `C118705Cl.A00()` تغذي التحقق من ربط WAFFLE | `found` |
| `nta_bundle_cache` | `encrypted_bundle`, `eligibility_flags` (JSON proto), `data_checksum`, `wa_rpc_session_id`, `schema_version` (2), `cache_ttl_sec`, `last_refreshed_ts` | `NtaBundleCacheManager.A02` بعد MEX `MexGetCacheableUnlinkedBundleApi.A00()` | `A04()` تحميل مسبق؛ تحقق TTL في `A00()` (`now - last_refreshed >= cache_ttl*1000`) يتحكم بحزمة الحساب المتداخل المشفرة | `found` |
| `mft_trusted_device_prefs` | `tdf_shared_prefs_key` (JSON: ربط الجهاز + `family_device_id`) | `L0X` من GraphQL mutation `fbpay_create_authentication_ticket_based_factor` | عامل الجهاز الموثوق | `found` |
| `bot_pki_crl_prefs` | `whatsapp_feature/crl-data`, `whatsapp_simple_signal/crl-data`, `crl-fetched-at`, `crl-next-update` | `DN7` من IQ تسليم شهادات من server | سلسلة شهادات PKI للبوتات + CRL (مواد CA عامة، الكتل محذوفة) | أسماء المفاتيح `found` |
| `security_prefs` | القسم 5.7 | `C24420AjD`, `C24044Ad3` | `C13700e6.A02(id)` تتحكم بإنفاذ الخصوصية، واجهة وضع الدفاع، كشف التنصت | `found` |
| `device_capabilities` | `registered_devices` (مجموعة JIDs الأجهزة الرفيقة)، `chat_lock_support_level:<deviceJid>` لكل جهاز، `member_tag_{sender,receiver}_enabled`، `contact_refresh_supported` | `C721936w.A03(Set)` عند دورة حياة الاقتران؛ `C3FP.Bgx(DeviceJid, caps)` من protobuf مصافحة قدرات الجهاز | `C721936w.A01()`؛ الأعداد لكل جهاز تتحكم بإنفاذ قفل الدردشة وواجهة القدرات. سياق الأجهزة المرتبطة: [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) | `found` |
| `companion_mode_prefs` | `primary_features` (StringSet)، `previously_logged_out_from_primary`، `companion_syncd_critical_bootstrap_state` | `C25547B5w` (من أعلام protobuf `primaryFeature_`)، `C0SG` (حدث تسجيل الخروج)، `C051408u` | أعلام مزامنة/bootstrap الرفيق، الهوية الموقّعة | `found` |
| `acs_token_*` | مدخل token واحد لكل خدمة ACS | `AcsTokenRepository` | مصادقة ACS لكل خدمة | الاسم `found`؛ المحتوى لم يُقرأ |

ملفات أخرى تحمل قيماً بشكل معرّفات (أسماء المفاتيح مذكورة، القيم لم تُقرأ): `voip_prefs` (`previous_call_peer_id`، `previous_relay_call_uuid`)، `pixel_besties` (`device_identifier`)، `lacrima`، `music_prefs`، `com.whatsapp_preferences_light` (مفاتيح الهوية أعلاه).

---

## 7. فهرس أعلام AI ToS

مرآتان: `bonsai_prefs` تخزّن `ai_entry_point_<NAME>_TOS` (int، علامة إصدار ToS بصيغة `YYYYMMDD`) أو booleans صرفة؛ `startup_prefs` تخزّن booleans `*_tos_accepted` (القسم 5.3). المالك `C4EV` (bonsai، 36.1)؛ صنف startup `X/1ec` (2.27.2.2).

| الحقبة | الأسماء | المستوى |
|--------|---------|---------|
| 34.4 (`bonsai_prefs`، 15 مفتاحاً) | `MASTER_TOS`, `AI_OPEN_GROUP_TOS`, `AI_OPEN_GROUP_DISCOVER_TOS`, `AGENT_TOS`, `AI_PRIVACY_TOS`, `INVOKE_TOS`, `SIDE_CHAT_TOS`, `AI_TEE_GROUP_TOS`, `AI_STUDIO_TOS`, `META_AI_SHORTCUT_TOS`, `AI_TEE_GROUP_DISCOVER_TOS`؛ booleans `meta_ai_imagine_me_tos_accepted`, `ai_threads_post_compatible_setup_done`, `ai_inline_tos_rendered`, `ai_threads_companion_compatible` | `found` |
| 2.26.49.6 | مدخلات `*_DISCOVER_TOS` وأعلام startup الخاصة بها اختفت؛ أُضيفت `AI_WORLD` و`IMAGINE_ME` و`GROUP_CALL_*` و`INCOGNITO` ومتغيرات BR/US/EU الإقليمية؛ `bonsai_prefs` على جهاز 49.6 فيه أيضاً مفتاح `bot_command_last_fetch_<jid>` لكل بوت | `found` |
| enum `X/1mU` في 2.27.2.2 | لا يزال يحوي `MASTER_TOS`, `AI_OPEN_GROUP_TOS`, `AGENT_TOS`, `AI_PRIVACY_TOS`, `INVOKE_TOS`, `SIDE_CHAT_TOS`, `AI_TEE_GROUP_TOS`, `AI_STUDIO_TOS`, `META_AI_SHORTCUT_TOS`, `AI_WORLD_TOS`, `IMAGINE_ME_TOS`, `INCOGNITO_TOS`, `AI_GROUP_CALL_*`, `WARP_TOS`, `*_INLINE_*` ومتغيرات BR/EU/UK/US؛ صفر تطابقات `DISCOVER_TOS` في أي مكان من شجرة smali | `found`؛ الأسماء الإقليمية/inline لم تُعد قراءتها |
| `BotInteractionType` في 2.27.2.2 (`com.whatsapp.bot.infra.core.tos`، smali_classes2) | `.enum` بحجم `$VALUES` يساوي 23 (0x17): 16 ثابتاً عادياً (`AGENT_TOS`, `AI_GROUP_CALL_{CALLEE,CALLER,START_CALL}_TOS`, `AI_OPEN_GROUP_TOS`, `AI_PRIVACY_TOS`, `AI_TEE_GROUP_TOS`, `AI_VOICE_FAB`, `AI_VOICE_WAVEFORM`, `AI_WORLD_TOS`, `INCOGNITO_TOS`, `MASTER_TOS`, `META_AI_IMAGINE_ME_NUX/TOS`, `SIDE_CHAT_TOS`, `SMB_MASTER_TOS`) + 7 أصناف فرعية بجسم ثابت `X/1q5`..`X/1qB` (`AI_STUDIO_TOS`, `META_AI_SHORTCUT_TOS`, `INVOKE_TOS`, `WARP_TOS`, `AI_GROUP_AGENT_NON_INITIATOR_NUX`, `AI_GROUP_MUSE_INITIATOR_NUX`, `AI_HATCH_M2M_CONSENT`)؛ 16 + 7 = 23. هل كان لدى 49.6 نفس المجموعة `unknown` | `found` / الفرق `unknown` |

ملاحظة: قراءة سابقة من research archive اعتبرت الأصناف ذات القيمة الواحدة `X/1q5`..`X/1qB` *ليست* `BotInteractionType`؛ إعادة الفحص نقضت ذلك (هي أجسام ثوابت enum مع `.super BotInteractionType`).

---

## 8. prefs القياس عن بعد والمقاييس اليومية: الشكل

فهرس الـ 190 ملفاً في معظمه محاسبة. الأشكال المتكررة (`found` بنيوياً عبر مسح الـ 193 ملفاً، 36.1):

| الشكل | أمثلة | المحتوى |
|-------|-------|---------|
| عدادات تجميع يومي | `*_daily_*`, `single_emoji_message_daily_logging_pref`, `transcription_daily_logger`, `qr_code_daily_prefs`, `vpa_daily_prefs` | عدادات `int` + `long` لآخر تجميع |
| طوابع backoff المزامنة / آخر مزامنة | `contact_sync_prefs`, `mc_fetch_tracker`, `sticker_store_*` | `long` لكل نطاق مزامنة |
| تتبع الظهور / QP | `status_logged_qp_events`, `com.whatsapp.psa.qp_surface`, `aura_upsell_impression_prefs`, `username_pin_upsell_banner` | مجموعات معرّفات أحداث، طوابع آخر عرض (تحديد المعدل) |
| كتل JSON لكل يوم | `chat_message_engagement_pref`, `status_ranking_prefs` | JSON مفهرس بتاريخ التقويم؛ أسماء الحقول `sent`, `received`, `min`/`p50`/`p75`/`p90`/`p95`/`max`؛ الأعداد نشاط حقيقي ولا تُعاد |
| جداول أخذ العينات / الإعداد | `critical_event_client_prefs`, `field-stats-events-sampling`, `WAMO_PREFERENCES` | جداول معدلات من AB props / server |
| تسجيل تفاعل الخيوط | `thread_interaction_*` (8 ملفات، مصنع واحد `C48460Lfi`) | درجات تفاعل لكل نطاق + طوابع الإنشاء + علم المسح |
| عناصر نائبة `<map/>` فارغة | مثلاً `about_consumption_daily_logger` في تفريغ 36.1 | لا مفاتيح |

دلالات أحداث WAM: [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md).

---

## 9. الملفات غير التابعة لـ WhatsApp

### 9.1 أطراف ثالثة

`com.google.android.gms.appid`، `com.google.firebase.messaging`، `com.google.mlkit.internal`، `FirebaseHeartBeat<base64>`، `AwOriginVisitLoggerPrefs`، `WebViewChromiumPrefs` (6 ملفات، `3P`)؛ `lacrima` هو `Meta` (القسم 4.12).

### 9.2 ملفات تملكها الـ mods (بأسلوب WAEnhancer)

| الملف | المفاتيح | الحالة |
|-------|----------|--------|
| `WaGlobal` | `ghostmode`, `need_restart`, `pending_changes`, `ignored_version` | مخزن إعدادات الـ mod، يكتبه hook من Xposed؛ النصان الحرفيان `ghostmode`/`WaGlobal` لا يظهران في أي مكان من smali 2.26.36.1 أو 2.27.2.2 (`found`، غياب فقط) |
| `UnobfuscatorCache`، `UnobfuscatorCacheStrings` | `wae_version_name`, `loadExpirationClass`؛ معرّفات موارد نصية | ذاكرة فك تشويش الأصناف/النصوص وقت التشغيل الخاصة بالـ mod |
| `sender_key_bucketing_rollback` | `manual_enabled`, `primcomp_enabled` | صُنّف كأثر mod في ملاحظة 36.1؛ **نُقض** في 49.6/2.27.2.2: smali الأصلي `X/Gsl` / `X/EfQ` يسجل `SenderKeyBucketingRollback/rollback detected primcomp=... manual=...`. اسم الملف واسما المفتاحين ليست نصوصاً حرفية في 49.6 ولا 2.27.2.2. أصل اسم الملف يبقى `unknown`؛ قراءة "مكوّن أصلي" `inferred` |

جذر بيانات 36.1 جاء من تثبيت معدَّل، لذا يجب عدم نسب هذه الملفات إلى WhatsApp. لا يوجد أي من الثلاثة على جهاز 49.6 (في المستوى الأعلى أو لكل حساب)؛ وهذا لا يثبت شيئاً عمّا إذا كان الـ mod قد ثُبّت هناك يوماً (`unknown`). ذو صلة: [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md).

---

## 10. انجراف الإصدارات

### 10.1 أعداد الملفات والمفاتيح

| الإصدار | المصدر | ملفات المستوى الأعلى | ملاحظات |
|---------|--------|----------------------|---------|
| 2.26.34.4 | الجهاز | 190 | المسح الأصلي |
| 2.26.36.1 | الجهاز | 193 | يضيف بشكل ملحوظ `nta_bundle_cache` و`migration_export` وprefs الخاصة بـ WAFFLE |
| 2.26.49.6 | الجهاز، مُرقّى من 47.5 | 261 (+ 158 لكل حساب) | 87 جديداً، 14 ملفاً موثقاً اختفت |
| 2.27.2.2 | smali فقط | `unknown` | لا جذر بيانات |

`ab-props.xml` في 2.26.49.6: 8,075 مفتاحاً رقمياً، 412 مفتاح `<code>_expo_key`؛ الأنواع boolean 6,618، int 1,097، string 726، float 51، long 2، set 2 (34.4: 6,321 رقمياً، boolean 5,180، int 891، string 242، float 36، long 3). `found`.

### 10.2 التغييرات (مقارنة بـ 2.26.34.4 ما لم يُذكر غير ذلك)

| البند | التغيير | المستوى | الإصدار |
|-------|---------|---------|---------|
| `ab_table_init_prefs` / `pref_ab_table_last_completed_init_ver` | أُزيل الملف؛ انتقلت الحالة إلى صفوف `wa.db` `wa_props` وهي `ab_table_last_completed_init_ver` و`ab_table_checkpoint_init_ver` و`ab_table_last_processed_id` (TEXT). هذه هي **نقطة تفتيش إعادة بناء دفتر العناوين** (`AbTableInitStore`)، وليست AB props للتجارب. النص الحرفي `ab_table_last_completed_init_ver` موجود في `AbTableInit$startRebuild$1` و`X/3Wd`؛ نصوص prefs الحرفية غير موجودة في المستهلك ولا في Business 2.27.2.2 | `found` | 49.6، 2.27.2.2 |
| `ab-prechatd-props` | مفتاح واحد في 34.4، خريطة فارغة في 49.6 | `found` | 49.6 |
| `ab-private-abprop` | مفتاح واحد في 34.4، 7 مفاتيح في 49.6 | `found` | 49.6 |
| `username_prefs` | `username_ever_reserved` و`username_fetched` غائبان، `username_ever_created` موجود | `found` | جهاز 49.6 |
| `interop_ui` | مجموعة المفاتيح الموثقة غائبة على الجهاز | `found` | جهاز 49.6 |
| `startup_prefs` | تغيرت مجموعة أعلام AI ToS (القسم 7)؛ `startup_migrated_version` من 20 إلى 21 | `found` | 49.6 / 2.27.2.2 |
| `syncd_prefs` | أُضيفت ستة مفاتيح (القسم 5.4)؛ انتقلت النصوص الحرفية بين الأصناف في 2.27.2.2، مجموعة المفاتيح دون تغيير | `found` | 49.6 / 2.27.2.2 |
| أُزيلت من جهاز 49.6 | 14 ملفاً موثقاً منها `ab_table_init_prefs` و`chat_lock` و`device_capabilities` و`instrumentation` و`switcher_prefs` و`ptv_prefs` و`tee_test_prefs` | `found` | جهاز 49.6 |
| جديدة في 49.6 | `hatch_*`, `muse_*`, `acs_token_WA_*`, `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*` | `found` (الأسماء) | جهاز 49.6 |
| نص حرفي لا يزال في smali 2.27.2.2 | `chat_lock`, `switcher_prefs`, `instrumentation`, `ptv_prefs`, `tee_test_prefs`, `device_capabilities` (كل منها في 1 إلى 8 أصناف، المستهلك وBusiness). وجود النص الحرفي لا يثبت أن الملف يُنشأ؛ جهاز 49.6 كان يفتقر إليها. `chat_lock` و`device_capabilities` نصان عامان قصيران وقد يُستخدمان لأغراض أخرى | النصوص الحرفية `found`؛ الإنشاء `unknown` | 2.27.2.2 |

### 10.3 فحص عيّنة للنصوص الحرفية في 2.27.2.2

أعداد أصناف smali التي تحوي الاسم المقتبس بدقة، المستهلك `com.whatsapp` / Business `com.whatsapp.w4b` (`found`، فحص ذاتي، 2026-12-31). يُظهر Business نفس طبقة prefs المشتركة؛ المحتويات لم تُقارَن.

| الاسم | المستهلك | Business |
|-------|----------|----------|
| `ab-props` | 13 | 13 |
| `keystore` | 8 | 8 |
| `chat_lock` | 8 | 8 |
| `device_capabilities` | 6 | 6 |
| `scam_detection_prefs` | 3 | 3 |
| `nc_prefs`، `voip_prefs` | 2، 2 | 2، 2 |
| `private_ai_prefs`، `switcher_prefs`، `instrumentation`، `ptv_prefs`، `tee_test_prefs` | 1 لكل منها | 1 لكل منها |
| `groupAbProps`، `security_prefs`، `chatCounts`، `thread_user_secret`، `usernames_prefs`، `fb_credentials_prefs`، `account_linking_prefs` | 2، 4، 5، 2، 2، 2، 2 | لم يُفحص |
| `wacrypto`، `nta_bundle_cache`، `canonical_ent_credentials`، `mft_trusted_device_prefs` | 1 لكل منها | لم يُفحص |
| `ab_table_init_prefs`، `WaGlobal`، `ghostmode` | 0 | 0 لـ `ab_table_init_prefs`؛ البقية لم تُفحص |

### 10.4 بنية الحسابات المتعددة (جهاز 2.26.49.6، `found`)

prefs المرتبطة بالحساب تقع في `accounts/<dir_id>/shared_prefs/` (158 ملفاً، المجلد `1013`)؛ 155 من تلك الأسماء موجودة أيضاً في المستوى الأعلى. `syncd_bootstrapped_mutations` يظهر فقط في النسخة الخاصة بالحساب. الملفات التي أسماؤها في مجموعة MultiAccount فقط (القسم 2.1) يجب إنشاؤها عبر `MultiAccountSharedPreferencesFactory`. أي الملفات لكل حساب وأيها عام في 2.27.2.2 `unknown`.

---

## 11. ملخص منشأ البيانات

| المنشأ | الملفات (ممثِّلة) | المستوى |
|--------|-------------------|---------|
| إعدادات server / IQ / GraphQL / MEX | `ab-*`, `groupAbProps`, `route_selector_prefs`, `block_reasons_prefs`, `report_reasons_prefs`, `meta_ai_prefs`, `ai_subscription_prefs`, `tos_gating_prefs`, `nta_bundle_cache`, `account_linking_prefs`, `security_prefs` (الدفاع/القفل), `bot_pki_crl_prefs`, `nc_prefs`, `migration_export`, `ohai_key_config` | `found` حيث يُذكر موضع استدعاء، وإلا `inferred` |
| إدخال المستخدم / الإعدادات | `com.whatsapp_preferences_light` (الخصوصية، المفاتيح), `register_phone_prefs`, `bonsai_prefs`, `status_prefs`, `disappearing_mode_prefs`, `chat_lock` | `found` / `inferred` |
| عدادات محلية / تجميعات يومية | ملفات القياس عن بعد (القسم 8)، `stickers`، `chatCounts` | `inferred` |
| Native (`.so` عبر JNI) | ختم مفتاح العميل في `keystore`, `integrity_ai_inference_daily`, `delay_handler_*`, `embeds_prefs`, `ptt_prefs`, `offline_resume_metrics`, `daily_metrics_prefs`؛ موضع كتابة `ohai_key_config` مستنتج native/inline | مختلط |
| توفير الرفيق (HTTP/JSON) | `canonical_ent_credentials`, `fb_credentials_prefs` | `found` |

---

## 12. فروق أساسية

| لا تخلط بين | وبين |
|-------------|------|
| `ab-props` (SharedPreferences، قيم تجارب A/B بكود السلك) | صفوف `ab_table_*` في `wa.db` `wa_props` (نقطة تفتيش إعادة بناء دفتر العناوين) |
| مفاتيح Noise الساكنة في `keystore.xml` | مفاتيح جلسة/هوية Signal في `axolotl.db` (مخزن مختلف، [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) القسم 5) |
| `canonical_ent_credentials` (بيانات اعتماد Meta ENT، توفّرها الأجهزة الرفيقة) | تسجيل الدخول بكلمة المرور OPAQUE (جانب WhatsApp، [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md)) |
| `nta_bundle_cache` (ذاكرة ربط حسابات WAFFLE؛ NTA = ذاكرة عميل ربط الحسابات، حُسم في كود 36.1) | أي معنى لـ "NTA" متعلق بتحليل الحركة |
| `WaGlobal` / `Unobfuscator*` (mod) | prefs الخاصة بـ WhatsApp |
| `outgoing_offer_tracker` (عروض الدفع) | عروض المكالمات (`unacked_call_stanzas`، `voip_prefs`) |
| `com.whatsapp_preferences` (ملف Android عادي، تجزئات AB) | `com.whatsapp_preferences_light` (إعدادات كثيفة الهوية، `C09E`) |
| `tos_gating_prefs` (خنق جلب ToS من server) | أعلام قبول AI ToS في `startup_prefs`/`bonsai_prefs` |
| أسماء prefs لـ MultiAccount فقط | الأسماء التي قد ينشئها المصنع العادي |

حالة الخطأ: إنشاء اسم خاص بـ MultiAccount عبر المصنع القياسي يفشل برسالة `Pref not allowed to instantiate using SharedPreferencesFactory` (القسم 2.1).

---

## 13. ملاحظات / حدود

تحليل ساكن فقط؛ لم تُلاحَظ أي حركة شبكة ولا شيء هنا `tested` وقت التشغيل. الصفوف المشتقة من الأجهزة مأخوذة من قراءات بأسماء المفاتيح فقط لجذور بيانات محلية (2.26.34.4، 2.26.36.1، 2.26.49.6)؛ صفوف smali هي نصوص حرفية وبنية أصناف. معرّفات الأصناف المشوَّشة خاصة بكل إصدار ولم يُعد حلها لـ 2.27.2.2 (المعرّفات في القسمين 4 و6 هي 2.26.36.1 ما لم تُوسم). جرد المالك/الكاتب/القارئ لـ 174 ملفاً جُمع بتتبع آلي متعدد المراحل على 2.26.36.1 ولم يُتحقق منه يدوياً لكل صف؛ فقط الملفات الـ 15 ذات الصلة بالأمان وملفات الـ mod تُحقق منها. إصدار الترويسة 2.27.2.2 يعكس فحوص النصوص الحرفية في الأقسام 5-7 و10؛ الفهرس نفسه صورة جهاز من 36.1 إلى 49.6.

| # | المجهول / غير المعاد التحقق منه | المستوى |
|---|---------------------------------|---------|
| 1 | عدد الملفات وتوزيعات أنواع القيم وبنية الحسابات لتثبيت 2.27.2.2 (لم يُقرأ جذر بيانات) | `unknown` |
| 2 | معرّفات أصناف المالك/الكاتب/القارئ لـ 2.27.2.2 (دارت؛ لم تُرَ إلا المعرّفات المسماة في الأقسام 5-7) | `unknown` |
| 3 | هل `ab-prechatd-props.xml` فارغ في 2.27.2.2 | `unknown` |
| 4 | البناء الديناميكي لـ `username_fetched` (ليس نصاً حرفياً في 49.6/2.27.2.2) | `unknown` |
| 5 | أصل اسم الملف `sender_key_bucketing_rollback` ومفتاحيه | `unknown` |
| 6 | موضع كتابة `ohai_key_config` (غير ظاهر في Java) وقيم `kem`/`kdf`/`aead` التي يزوّدها server في 2.27.2.2 | `unknown` |
| 7 | هل لم يُثبَّت الـ mod قط أم أُزيل على جهاز 49.6 | `unknown` |
| 8 | هل `syncd_bootstrapped_mutations` يساوي قائمة أنواع الإجراءات في [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md) (لم تُجرَ مقارنة) | `unknown` |
| 9 | هل كان لدى 49.6 نفس قيم `BotInteractionType` الـ 23؛ الأسماء الإقليمية BR/EU/UK/US و`*_INLINE_*` في `X/1mU` لم تُعد قراءتها | `unknown` |
| 10 | دلالات أعلام مصنع `C00G(boolean,boolean,boolean)` ومجموعات الأسماء الخاصة `A00`-`A04` | `unknown` |
| 11 | هل لا تزال الملفات التي بقيت نصوصها الحرفية في 2.27.2.2 (`chat_lock`, `switcher_prefs`, `instrumentation`, `ptv_prefs`, `tee_test_prefs`, `device_capabilities`) تُنشأ | `unknown` |
| 12 | محتويات ومفاتيح وأغراض الملفات الـ 87 الجديدة في 49.6 (`hatch_*`, `muse_*`, `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*`)؛ الأسماء فقط معروفة | `unknown` |
| 13 | نحو 150 مفتاحاً في `com.whatsapp_preferences_light` لم تُحصَ في research archive | `unknown` |
| 14 | فروق خاصة بـ Business في محتويات prefs (قورن وجود النصوص الحرفية فقط؛ النصوص الحرفية الخاصة بالمستهلك في القسم 10.3 لم تُفحص في Business) | `unknown` |
| 15 | دقة كل صف في الجرد الآلي لـ 174 ملفاً (المالك، المنشأ، القارئ) | `inferred` |
| 16 | غرض مفاتيح التعرض `<code>_expo_key` و`mc_expo:*` إلى ما بعد "tokens تسجيل التعرض" | `inferred` |

لم يُقرأ لهذا التقرير: أي قيمة prefs، أو محتوى ذاكرة ثنائي، أو طبقة SQLite (انظر [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md))، أو ملفات ذاكرة Lacrima/WatLS.
