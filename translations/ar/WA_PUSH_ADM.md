<!-- src-sha1: 908eea6f9cbfcd70ce434d99159de9a0529e402a -->
# إشعارات Push في WhatsApp وAmazon Device Messaging — Full RE Report
**الإصدار:** 2.27.2.2 | **التاريخ:** 2026-12-31
**النطاق:** قنوات تسليم Push في Android (FCM/GCM، وFBNS المثبّت مسبقًا من Meta، ومسار Amazon Device Messaging المحذوف)، وتسجيل الرمز (token) وتخزينه، وIQ الإعداد `urn:xmpp:whatsapp:push`، ومفتاح تشفير حمولة push، وتحليل push الوارد (أنواع `nt`)، ورمز OTP للتسجيل المُسلَّم عبر push، ومعالجة push عند تسجيل الخروج، وما تغيّر في 2.27.2.2

---

## 1. نظرة عامة

يتلقى WhatsApp على Android إشعارات الإيقاظ والمحتوى عبر ما يصل إلى ثلاث قنوات مزوّدين. يحمل مقبس chatd الدائم (انظر `WA_NOISE_TRANSPORT.md`) كل الـ stanza الفعلية؛ أما push فهو المسار خارج النطاق الذي يوقظ عميلًا متوقفًا، أو يسلّم تلميحًا قصيرًا (مشفّرًا اختياريًا)، أو يحمل OTP للتسجيل.

| القناة | المزوّد | نقطة دخول العميل (2.27.2.2) | موجودة في 2.27.2.2 | المستوى |
|---------|----------|-------------------------------|------------------|------|
| FCM (تسمية السجل `GCM`) | Google Firebase Cloud Messaging | `com.whatsapp.infra.push.GcmListenerService extends FirebaseMessagingService`، `RegistrationIntentService`، `FirebaseInstanceIdReceiver` | نعم، في النسخة العادية وBusiness | `found` |
| FBNS (تسمية السجل `FBNS`) | Meta Facebook Notification Service، عبر تطبيق نظام Meta مثبّت مسبقًا | `com.whatsapp.infra.push.WAFbnsPreloadReceiver` (`com.facebook.rti.fbns.intent.RECEIVE`)، مدير الرموز `X/20c` | نعم، في النسخة العادية وBusiness؛ جانب العميل فقط، فخدمة FBNS نفسها ليست في APK | `found` |
| ADM (Amazon Device Messaging) | Amazon | لا شيء | **لا**: لا أصناف SDK، ولا receiver، ولا إذن، ولا `assets/api_key.txt`؛ والسلسلة `adm` تبقى فقط كقيمة enum للمنصة في إعداد push (القسم 4.3) | `found` (غياب) |
| push الخاص بالمصنّعين HMS / Xiaomi / OPPO / vivo | متعددة | لا شيء | لا: لا مسار حزمة SDK في أي مجلد smali؛ وإدخالات `huawei` الوحيدة في manifest هي أذونات شارات المشغّل (launcher) (القسم 2.3) | `found` (غياب) |

يُستخدم push في أربع مهام (كلها `found` ما لم يُذكر خلاف ذلك):

| المهمة | الآلية | القسم |
|-----|-----------|---------|
| الإيقاظ للرسائل / المكالمات | رسالة بيانات FCM، `nt` = `message`، `group_message`، `voip_call_offer_1on1`، `voip_call_offer_group`، `call_terminate` | 6 |
| OTP التسجيل | رسالة بيانات FCM صامتة تحمل `registration_code`، تُعاد كـ `push_code` | 8 |
| فك الحجب (عناوين IP الاحتياطية، والإعدادات، وقائمة proxy) | `nt` = `unblocking` | 6.3، `WA_CENSORSHIP_CIRCUMVENTION.md` القسم 5.3 |
| أعمال تنظيف تسجيل الخروج / إزالة الحساب | تعطيل/إعادة تفعيل `LogoutPushManager`، إعداد push `<clear>` | 9 |

روابط مرجعية بدل التكرار: حقول حمولة unblocking في `WA_CENSORSHIP_CIRCUMVENTION.md` (كُتب على 2.26.41.6 وتُذكر فيه النواقل `ADM` و`GCM` و`FBNS`؛ والقسم 7 يصحّح ذلك لـ 2.27.2.2)؛ وتدفق التسجيل `/v2/*` وموضع `push_token` في `WA_ACCOUNT_SECURITY.md`؛ وسطح التصدير في manifest (بما فيه إزالة receiver الخاص بـ ADM) في `WA_ACCOUNT_LESS_SURFACE.md`؛ ومساحات أسماء stanza في `WA_XML_STANZAS.md` (`urn:xmpp:whatsapp:push`، "Push-notification tokens").

أساس الأدلة: أدلة research archive لـ 2.26.36.1 (حلقة push للتسجيل، والمقارنة المرجعية مع Cobalt)، و2.26.38.10/2.26.41.6 (مفتاح ADM)، و2.26.49.6 و2.27.2.2 (غياب ADM). كل ما وُسم `2.27.2.2 check` أُعيدت قراءته مباشرة في شجرتي apktool لـ 2.27.2.2 (العادية وBusiness) لأجل هذا التقرير. كل التحليل ساكن.

---

## 2. سطح manifest (2.27.2.2)

### 2.1 مكوّنات push

| المكوّن | النوع | مُصدَّر | البوابة | ملاحظات |
|-----------|------|----------|------|-------|
| `com.whatsapp.infra.push.GcmListenerService` | service | لا | intent `com.google.firebase.MESSAGING_EVENT` | مصبّ رسائل FCM؛ يمتد من `FirebaseMessagingService` (smali_classes8) |
| `com.google.firebase.messaging.FirebaseMessagingService` | service | لا، `directBootAware` | `MESSAGING_EVENT` | نقطة الدخول الافتراضية للمكتبة، مُعلنة أيضًا |
| `com.whatsapp.infra.push.RegistrationIntentService` | service | لا | `BIND_JOB_SERVICE` | مهمة جلب الرمز / إعادة إرسال الإعداد (smali_classes2) |
| `com.google.firebase.iid.FirebaseInstanceIdReceiver` | receiver | نعم | `com.google.android.c2dm.permission.SEND` | `com.google.android.c2dm.intent.RECEIVE`، البيانات الوصفية `FINISHED_AFTER_HANDLED` = true |
| `com.whatsapp.infra.push.WAFbnsPreloadReceiver` | receiver | نعم | لا شيء؛ الفئة `com.whatsapp` | الإجراء `com.facebook.rti.fbns.intent.RECEIVE` |
| `com.google.firebase.components.ComponentDiscoveryService` | service | لا | لا شيء | المسجِّلات: FirebaseMessaging(+Ktx)، FirebaseInstallations(+Ktx)، datatransport |
| `com.google.firebase.provider.FirebaseInitProvider` | provider | لا | لا شيء | authority `com.whatsapp.firebaseinitprovider` (Business: `com.whatsapp.w4b.firebaseinitprovider`) |

كلها `found`، `2.27.2.2 check`. يحمل Business `com.whatsapp.w4b` المجموعة نفسها (أسماء الأصناف نفسها ومشروع FCM نفسه، القسم 3.1).

### 2.2 الأذونات

| الإذن | الاستخدام | موجود |
|------------|-----|---------|
| `com.google.android.c2dm.permission.RECEIVE` | استقبال FCM (إذن c2dm قديم، ما زال مطلوبًا) | العادية، Business |
| `android.permission.POST_NOTIFICATIONS` | إذن الإشعارات وقت التشغيل في Android 13+ | العادية، Business |
| `android.permission.WAKE_LOCK` | wakelock لمعالجة push | العادية |
| `android.permission.FOREGROUND_SERVICE*` | خدمات المقدمة المصنَّفة | العادية |
| `com.amazon.device.messaging.permission.RECEIVE` | استقبال ADM | **غائب** |
| `com.whatsapp.permission.RECEIVE_ADM_MESSAGE` (`PKG.permission.RECEIVE_ADM_MESSAGE`) | إذن ADM مخصص | **غائب** (لم يعد مُعلنًا، انظر `WA_ACCOUNT_LESS_SURFACE.md`) |
| `PKG.permission.C2D_MESSAGE` | إذن GCM مخصص قديم | غير موجود |

### 2.3 فحوص الغياب (2.27.2.2 check، `found`)

| الفحص | النتيجة |
|-------|--------|
| `assets/api_key.txt` (JWT الخاص بـ Amazon ADM) | غائب، في العادية وBusiness (لا `api_key*` في `assets/`) |
| بحث smali عن `com/amazon/device/messaging` و`ADMMessageReceiver` و`RECEIVE_ADM` | 0 نتيجة، في كل المجلدات وmanifest |
| بحث smali عن `com/huawei/hms` و`com/xiaomi/mipush` و`com/heytap/msp` و`com/vivo/push` | 0 نتيجة |
| `huawei` في manifest | 3 إدخالات، كلها `com.huawei.android.launcher.permission.{READ_SETTINGS,WRITE_SETTINGS,CHANGE_BADGE}` (شارة أيقونة المشغّل، وليست push) |
| سلاسل Amazon المتبقية | قائمة السماح للمثبّتات `com.amazon.venezia` (`X/JQo`، استُبدل بها `X/J1l` في 2.26.49.6) وإدخال `<queries>` الخاص بـ `in.amazon.mShop.android.shopping` (العادية السطر 96، Business السطر 100)؛ وكلاهما لا علاقة له بـ push |

---

## 3. مسار تسجيل FCM

### 3.1 هوية Firebase (`found`، 2.27.2.2 check)

| القيمة | المورد (`res/values/strings.xml`) | ملاحظات |
|-------|-------------------------------------|-------|
| معرّف مرسل GCM / رقم المشروع `293955441834` | `gcm_defaultSenderId` | القيمة نفسها في العادية وBusiness |
| معرّف تطبيق Firebase `1:293955441834:android:7373a2d0bdfa3228` | `google_app_id` | القيمة نفسها في العادية وBusiness |
| معرّف مشروع Firebase `whatsapp-messenger` | `project_id` | |
| مفتاح Firebase API | `google_api_key`، `google_crash_reporting_api_key` | القيمة غير مُدرجة هنا (مفتاح مضمَّن، يُشار إليه بالعنوان فقط) |
| `firebase_analytics_collection_deactivated` = true | `<meta-data>` في manifest | جمع Firebase Analytics معطّل |

رقم المشروع نفسه هو رقم مشروع السحابة لـ Play Integrity (دليل research archive لـ 2.26.36.1، `setCloudProjectNumber`)؛ انظر `WA_CLIENT_INTEGRITY.md`. يحمل البناءان معرّف تطبيق Firebase نفسه، لذا يسجّل عميل Business رمزه تحت تطبيق Firebase العادي (`found` في الموارد؛ أما الأثر على توجيه الخادم فهو `unknown`).

### 3.2 دورة حياة الرمز (2.27.2.2 check، `found` ما لم يُذكر خلاف ذلك)

| الخطوة | الصنف (2.27.2.2) | السلوك |
|------|------------------|-----------|
| المُحفِّز | `RegistrationIntentService` (القاعدة `X/1zU`، جسم العمل `X/1zT`) | خدمة مهمة؛ تسجّل `RegistrationIntentService/onHandleWork/finished`؛ وإجراء intent غير معروف يسجّل `GCM: registration intent action was unknown` |
| تهيئة Firebase | `X/1zT` | `GCM: Init firebase success:` |
| جلب الرمز | `X/1zT` `blockThreadAndGetToken` | يحجب خيط عمل على مهمة Firebase؛ وسم المراقب (watchdog) `gcm-get-token-stuck` (ثابت المهلة `0x1e` = 30، الوحدة غير محلولة) |
| نتيجة الرمز | `X/OHd` | يقرأ `registrationId` من intent النتيجة؛ ويسجّل `GCM: token retrieved successfully` و`GCM: successful token fetch returned null` و`RegistrationIntentService/token updated` |
| الحفظ | `X/OHd` | يكتب `c2dm_reg_id` (سلسلة الرمز) و`c2dm_app_vers` (عدد صحيح، إصدار التطبيق وقت التسجيل) |
| اكتشاف رمز جديد | `X/OHd` | يسجّل `GCM: sending client config due to new token`، ويضبط `saved_gcm_token_server_unreg` = true إلى أن يحصل الخادم على الرمز، ثم يرسل IQ إعداد push (القسم 4) |
| أسباب أخرى لإعادة الإرسال | `X/OHd` | `GCM: sending client config due to new muted chats`، `... due to calling push payload version` (يُعاد إرسال الإعداد عند تغيّر حالة الكتم أو إصدار حمولة push للمكالمات) |
| رمز قديم | `X/1zT` | `GCM: verifying tokenUnregisteredOnServer deleting savedToken` |
| فشل أمني | `RegistrationIntentService.A04` | `SecurityException` تحتوي رسالتها على `com.google.android.c2dm.permission.RECEIVE` أو `process is bad`: تسجّل `GCM: security exception caught; switching to long-connect` وتستدعي `X/1e7.A03` (تمسح تفضيلات تسجيل GCM)؛ ثم يعتمد العميل على المقبس الدائم بدل push |

### 3.3 وجهة الرمز (`found`، 2.27.2.2 check)

| المصبّ | الصنف | الكيفية |
|------|-------|-----|
| IQ إعداد push `<config>` للمنصة `gcm` | `X/E2r` (العادية)، `X/DIF` (Business) | القسم 4 |
| `push_token` في التسجيل (استدعاءات `/v2/*` الموثَّقة بالإثبات) | `X/O52` (RegistrationHttpManager) | يقرأ `c2dm_reg_id` ويضع `push_token` في خريطة الطلب (بايتات UTF-8 مع فحص الطول) |
| تعطيل push عند تسجيل الخروج | `LogoutPushManager` | يقرأ `c2dm_reg_id`؛ والسجل `/no gcm token available, skipping` عند الفراغ |
| تعدد الحسابات | `X/9YP` (`AddAccountNavigator`) | `executeAddAccountFlow/pushId is null` / `is not null`، `updatePushConfigForCurrentAccount` |

---

## 4. IQ إعداد push (`urn:xmpp:whatsapp:push`)

مساحة الأسماء `urn:xmpp:whatsapp:push` ("Push-notification tokens") هي إحدى 29 مساحة أسماء ببادئة مكتوبة كحرفيات (`WA_XML_STANZAS.md`). حُدّدت ثلاثة بُناة (builders) في 2.27.2.2 (`found`)؛ أسماء سمات stanza هي حرفيات داخل البُناة، أما أشكال الاستجابة فهي `unknown`.

### 4.1 ضبط الإعداد (`X/E2r.A00`، Business `X/DIF`)

سطر السجل في الباني: `Sending config for platform:`. شكل العقدة (مُعاد بناؤه من حرفيات الباني؛ مدقّقات بنمط المخطط ذات نطاقات min/max):

| العنصر | السمة / الابن | النوع / النطاق المرصود في الكود | المعنى (كما سُمّي) |
|---------|--------------------|---------------------------|--------------------|
| `<iq type="set" xmlns="urn:xmpp:whatsapp:push">` | | | الطلب |
| ابن الإعداد (`config`) | `id` | سلسلة (الرمز / معرّف التسجيل) | معرّف تسجيل push |
| | `platform` | enum `adm`، `fbns`، `gcm` | قناة المزوّد |
| | `pkey` | سلسلة، نطاق `0..` محدود | مادة مفتاح حمولة push (القسم 5) |
| | `num_acc` | عدد صحيح حتى 2^53-1 | عدد الحسابات على الجهاز |
| | `app_mute` | عدد صحيح، حدود `0x40` / `0x400` مرصودة | علم إعدادات الكتم على مستوى التطبيق |
| | `settings` | عدد صحيح | حقل بتات لإعدادات push (الدلالات غير محلولة) |
| | `voip_payload_type` | عدد صحيح | إصدار حمولة push للمكالمات (قارن السجل `calling push payload version`) |
| (ثوابت المدقّق) | enum من 4 سلاسل رقمية وenum `0`،`1`،`2` | | المعنى غير محلول (القسم 12) |

ما يقابل كل حقلٍ من نطاقات المدقّق قُرئ من ثوابت الباني؛ ولم يُتتبَّع التداخل الدقيق للسمات/الأبناء عقدةً عقدة (`inferred` للتخطيط أعلاه، و`found` لوجود كل حرفية).

### 4.2 جلب الإعداد (`X/1od`)

`<iq type="get" xmlns="urn:xmpp:whatsapp:push"><config version=...></iq>`؛ الصنف `X/1od extends X/0T1` يأخذ سلسلة واحدة (قيمة السمة `version`). `found`؛ ولم يُتتبَّع مستهلك الاستجابة.

### 4.3 مسح الإعداد (`X/Jyh`، Business `X/Buh`)

سطر السجل `Sending clear config for platform:`؛ العقدة `<iq type="set" xmlns="urn:xmpp:whatsapp:push"><clear platform=...>`. موضع الاستدعاء داخل تدفق إزالة الحساب (`RemoveAccountActivity`، مع استدعاء MEX `MultiAccountRevokeAccount` في الصنف نفسه؛ doc id `25846242091639661`، research archive `Querys/mex/managed-account.md`). يُمرَّر إليه `gcm`. مدقّق المنصة لـ `clear` هو enum مرتّب من 14 قيمة (`gcm` هو الفهرس 6 فيه):

| القيمة | القراءة (مستنتجة من الأسماء؛ غير موثّقة في الكود) |
|-------|--------------------------------------------------------|
| `fbns` | Meta FBNS (هذا العميل) |
| `gcm` | Google FCM (هذا العميل) |
| `apple`، `apple_dev`، `apple_inhouse` | بناءات iOS APNS للإنتاج / التطوير / المؤسسات |
| `ent` | بناء مؤسسي |
| `fb` | تطبيق من عائلة Facebook |
| `smbi`، `smbi_dev` | تطبيق iOS Business للإنتاج / التطوير |
| `web` | push للويب |
| `wns` | خدمة إشعارات Windows |
| `worki`، `worki_dev`، `worki_inhouse` | متغيرات iOS من عائلة Workplace |

`adm` **ليس** في enum الخاص بـ `clear`، بينما هو في enum ضبط الإعداد (4.1، 4.4). `found` للحرفيات، و`inferred` لكل قراءة في العمود الأيمن.

### 4.4 بقايا ADM (2.27.2.2 check)

تبقى الحرفية `adm` في enum المنصة لضبط الإعداد (`X/E2r`، القيم `adm`، `fbns`، `gcm`) رغم أنه لا يُشحن أي كود عميل ADM، وأن enum الخاص بـ `clear` (4.3) لا يحتوي `adm`. الحالة: `found` (الحرفية)؛ أما كون enum مجرد enum مخطط خادم مشترك وليس مسارًا حيًا في العميل فهو `inferred`. لا يوجد مسار كود في الأشجار المفحوصة يختار `adm`.

---

## 5. مفتاح تشفير حمولة push

`PushEncryptionHelper` (`X/NtU`، 2.27.2.2 check، `found` للوقائع أدناه):

| الواقعة | التفصيل |
|------|--------|
| المفتاح | 32 بايتًا عشوائيًا (`const 0x20`)، يُسجَّل `PushEncryptionHelper/created new shared secret` |
| التخزين | التفضيل `push:push_pkey_data` (يُخزَّن كمصفوفة JSON، ويُحلَّل في `getSavedPKey`؛ وفشل التحليل يسجّل `getSavedPKey failed to parse`) |
| وقت التوليد | التفضيل `push:push_pkey_generate_ts` |
| الانتهاء | يُعاد توليد المفتاح عند تجاوز عمره `0x9a7ec800` ms = 2,592,000,000 ms = **30 يومًا** (`isKeyExpired yes`) |
| المزامنة مع الخادم | يُسجَّل `pKey hash mismatch with server` عند اختلاف الهاش الذي يبلّغ عنه الخادم؛ ويُرسل المفتاح كـ `pkey` في IQ إعداد push (4.1) |
| نقاط دخول فك التشفير | `decryptPushPayloadInternal`، `decryptPushPayloadToJSON` (الأخطاء: `bad JSON`، `bad payload attributes`، `missing payload attributes`)، `decryptPushPayloadForInactiveAccounts` (تعدد الحسابات: يجرّب pKey لكل حساب غير نشط) |
| تخطيط السلك | كائن JSON بمفاتيح `payload` و`IV` و`tag` (يُقرأ في `X/O3E`) |

لا تُسمّى الشيفرة (cipher) ولا KDF بحرفية هنا؛ ويُستنتج AES-GCM (`inferred`) من أسماء الحقول `IV`/`tag` (الاستنتاج نفسه في `WA_CENSORSHIP_CIRCUMVENTION.md`). أما العلاقة بين هاش `pkey` وحقول FCM `enc_p/enc_iv/enc_c/enc_t` (القسم 6.1) فلم تُحسم.

---

## 6. push الوارد

### 6.1 مفاتيح بيانات FCM التي يقرأها `GcmListenerService.onMessageReceived` (2.27.2.2 check، `found`)

| المفتاح | المجموعة | الاستخدام |
|-----|-------|-----|
| `from`، `message_type`، `collapse_key` | غلاف FCM | بيانات FCM وصفية عادية |
| `google.sent_time`، `google.priority`، `google.original_priority`، `google.delivered_priority`، `google.priority_reduced` | أولوية FCM | تُسجَّل كـ `originalPriority` و`deliveredPriority` و`providerSentTime`؛ حارس `Invalid sent time:` |
| `pim` | WhatsApp | JSON `push_infra_metadata`؛ يُقرأ المفتاح `pjid`؛ وJSON غير صالح يسجّل `invalid push_infra_metadata:` |
| `id`، `ip`، `cl_sess`، `er_ri`، `notify` | WhatsApp | معرّف push، و`ip`، ومعرّف جلسة العميل (`sessionId`)، ومعلومات التوجيه (`routingInfo`)، و`notifyOnFailure` (يُقارَن بـ `"1"`) |
| `push_batch_id`، `push_event_id`، `push_ts`، `push_server_timestamp` | WhatsApp | التجميع / التوقيت؛ `pushTs` |
| `pn` | WhatsApp | موجود في 2.26.36.1 و2.27.2.2 (المعنى غير محلول) |
| `registration_code` | WhatsApp | OTP التسجيل (القسم 8) |
| `enc_p`، `enc_iv`، `enc_c`، `enc_t` | WhatsApp | حقول الحمولة المشفّرة (علم `has encPayload` في السجلات) |
| `data_payload_title`، `data_payload_body` | WhatsApp | حقول نص العرض |
| `pf` | WhatsApp | يُسجَّل كـ `pf=`؛ المعنى غير محلول |

وسوم سجل المعالجة: `IncomingPushHandler/pushWait type=` بالنوع `group` أو `1to1` أو `call` مع `heldMs` / `budgetMs` (انتظار محدود زمنيًا لكل فئة push)؛ `PushProcessingReturnManager/waitForProcessing interrupted`؛ ويُكتسب wakelock لمعالجة push (`acquiring push processing wakelock for`). الميزانيات الرقمية غير محلولة.

### 6.2 تسميات المعالج والنقل (`X/O3E`، Business `X/QMF`)

يسجّل `IncomingPushHandler` ‏`<label> push received; id=...; pushTransport=<int>; pushNonce is empty=...; has encPayload=...; pushProvider=<int>; providerSentTime=...; pf=...`. التسمية هي `FBNS` إذا وصل push عبر مسار FBNS، وإلا `GCM`.

تغيّر مقارنةً بـ 2.26.41.6 (`WA_CENSORSHIP_CIRCUMVENTION.md`: النواقل `ADM` و`GCM` و`FBNS`): مجموعة التسميات في 2.27.2.2 هي **`FBNS` / `GCM` فقط**؛ والسلسلة `ADM` غير موجودة في المعالج (`found`، 2.27.2.2 check). تفضيلات أخرى: `push:most_recent_push_received_ts` و`push:recent_push_ts` و`push:recent_push_transport`؛ ومفاتيح المقاييس `is_duplicate_push_dropped` و`unread_messages_count` و`logins_with_messages`.

### 6.3 أنواع حمولة `nt` (`PushPayloadParser/fromJSON`، 2.27.2.2 check، `found`)

| `nt` | مفاتيح الحمولة المقروءة | الأثر |
|------|-------------------|--------|
| `message` | `from_jid`، `display_name`، `sender_pn` | تلميح رسالة 1:1 |
| `group_message` | `group_jid`، `participant_jid`، `from_jid`، `participant_pn`، `display_name` | تلميح رسالة مجموعة |
| `voip_call_offer_1on1` | `call_id`، `from_device_jid`، `from_username`، `video_call`، `offer_ts_sec`، `offer_push_timeout_sec`، `from_pn` | مكالمة 1:1 واردة |
| `voip_call_offer_group` | كما أعلاه مع `group_jid` | مكالمة جماعية واردة |
| `call_terminate` | `call_id` | يلغي push مكالمة معلّقة |
| `wfac_ban` | `decision` | push قرار الحظر (`WA_BAN_SYSTEM_DEEP_EN.md`) |
| `unblocking` | `fbips`، `unblocking_props`، `psl` | انظر `WA_CENSORSHIP_CIRCUMVENTION.md` القسم 5.3 |
| `pre_reg`، `post_reg` | تُبنى في خريطة مع `registration_code` و`content_title` و`content_text` و`push_payload` | push مرحلة التسجيل |
| `reserved_username_activation` | `version`، `event_id` | **جديد في هذا التقرير**: تلميح تفعيل حجز اسم المستخدم (الصنف `X/Mt5` يُبنى من `nt` و`version` و`event_id`)؛ غير موجود في research archive أو في وثائق أخرى قبل هذا الفحص؛ ولم يُفحص وجوده في الإصدارات السابقة |
| أي قيمة أخرى | | تُسجَّل `PushPayloadParser/fromJSON unknown nt:` |

يتوافق `reserved_username_activation` مع حالة اسم المستخدم `RESERVED` (`WA_USERNAME.md`) لكن المُحفِّز في جهة الخادم ومستهلك `X/Mt5` في العميل لم يُتتبَّعا (ارتباط `inferred`).

---

## 7. FBNS (push المثبّت مسبقًا من Meta)

FBNS هو عميل Facebook Notification Service الذي تستخدمه تطبيقات Meta عبر تطبيق نظام مثبّت مسبقًا. يحتوي WhatsApp على جانب العميل فقط (`found`، 2.27.2.2 check، العادية `X/20c`، Business `X/1zr`).

| البند | التفصيل |
|------|--------|
| Receiver | `WAFbnsPreloadReceiver`، مُصدَّر، بلا إذن؛ منفِّذ ملفوف بـ wakelock (`FBNSPreloadWakefulExecutor/Notification skipped` عند الإسقاط) |
| intent التسجيل | `com.facebook.rti.fbns.intent.REGISTER` مع الإضافات `pkg_name` و`appid` |
| الخدمات المستهدفة | `com.facebook.oxygen.services.fbns.PreloadedFbnsService` (التثبيت المسبق من Meta/Oxygen)، `com.oculus.vrshell.notifications.fbns.VrFbnsService` (الحزمة `com.oculus.vrshell`؛ وطابقت `com.oculus.horizon` أيضًا) |
| مدير الرموز | `FbnsTokenManager/requestFbnsToken fbns-enabled:`؛ علامات التتبع `on_request_fbns_token_<...>_start/_end`، `on_verify_fbns_token_<...>` |
| التفضيلات | `fbns_token`، `fbns_app_vers`، `last_server_fbns_token` |
| الخطأ | `FBNSPreloadClient/register failed`، `FBNSPreloadIPC/Unknown package` |
| قيمة منصة الخادم | `fbns` (enum ضبط الإعداد وenum الـ 14 قيمة لـ clear، القسم 4) |

أما هل يثبّت أي جهاز مُسوَّق خدمة FBNS مسبقًا لـ WhatsApp، وأيّهما يغلب عند وجود رمزَي FCM وFBNS معًا، فهو سلوك وقت التشغيل/الخادم و`unknown`.

---

## 8. OTP التسجيل عبر push

يمكن لتدفق التسجيل `/v2/*` تسليم رمز التحقق كـ push صامت بدل SMS/صوت. أُعيد التحقق من ربط عميل Android في 2.27.2.2 (`found`)؛ أما آليات النقل دون عميل Android (Google check-in وMCS وAPNS) فهي `inferred` من عميل Cobalt المرجعي وغير موجودة في APK.

| الخطوة | دليل research archive في 2.26.36.1 | 2.27.2.2 check |
|------|--------------------------|----------------|
| الإعلان عن الرمز | `push_token` من التفضيل `c2dm_reg_id` في `/v2/exist` ونقاط النهاية الموثَّقة (الصنف `I0R`) | `X/O52` يقرأ `c2dm_reg_id` ويضع `push_token` |
| push الـ OTP | مفتاح بيانات FCM `registration_code` يُقرأ في `GcmListenerService` | المفتاح نفسه في `GcmListenerService`؛ ويُعالَج أيضًا في `X/O3E` (خريطة `pre_reg`/`post_reg`) و`X/F6r` و`X/0DE` و`X/OYW` |
| جسر التفضيلات | `registration_push_notif_code` (الصنف `IP0`) | اسم التفضيل موجود في `X/NDM` و`X/O52` و`X/OYW` و`RequestCodeRepository` |
| الإرسال | `push_code` في طلب الرمز، ويُمسح التفضيل بعد فحص exist | الحرفية `push_code` في `com.whatsapp.registration.ui.task.RequestCodeRepository` |

سطح معاملات الطلب/الاستجابة وجدول نقاط نهاية `/v2/*` في `WA_ACCOUNT_SECURITY.md`؛ وإعادة التحقق من research archive لـ 2.27.2.2 لم تجد تغيّرًا سلوكيًا مقارنةً بـ 2.26.49.6 لهذا السطح، بل معرّفات أصناف مُدوَّرة فقط. وهل تغلّف `enc_p/enc_iv/enc_c/enc_t` الـ OTP أم البيانات الوصفية فقط، فهو `unknown`.

### 8.1 آليات مشتقة من Cobalt (`inferred`، لم تُختبر، بحث research archive لـ 2.26.36.1)

| المرحلة | التفصيل (من إعادة التنفيذ بـ Java في Cobalt، وليس من APK) |
|-------|--------------------------------------------------------------------|
| Google check-in | بروتوبف `AndroidCheckin` مضغوط بـ gzip إلى نقطة check-in لدى Google يعيد معرّف جهاز ورمزًا أمنيًا |
| Firebase Installations | طلب JSON يعيد FID مؤكَّدًا ورمز مصادقة (FID = 17 بايتًا عشوائيًا، النبلة الأولى `0111`، base64 آمن للـ URL، 22 حرفًا) |
| `c2dm/register3` | POST بنمط form مع `app` و`sender` و`device` و`cert` و`X-scope=*` و`X-appid=<fid>` يعيد رمز تسجيل FCM |
| تدفق MCS | TLS إلى `mtalk.google.com:5228`، بايت الإصدار `41`، الإطارات `[tag][varint len][protobuf]`، الوسوم `HeartbeatPing=0` و`HeartbeatAck=1` و`LoginRequest=2` و`LoginResponse=3` و`Close=4` و`IqStanza=7` و`DataMessageStanza=8`؛ نبض كل 10 دقائق؛ ويصل الـ OTP كإدخال `app_data` في `DataMessageStanza` باسم `registration_code` |
| iOS APNS | المواضيع `net.whatsapp.WhatsApp(.voip)` و`net.whatsapp.WhatsAppSMB(.voip)` (Business)؛ الـ OTP في حقل JSON باسم `regcode` ضمن NOTIFICATION؛ وتفعيل الجهاز بسلسلة FairPlay مسرَّبة (Cobalt فقط، لا كود iOS في هذا APK) |

لا شيء من هذا `tested`؛ فـ APK لا يحتوي عميل Google check-in/MCS (فهو في Google Play Services) ولا يحتوي أي كود APNS.

---

## 9. معالجة push عند تسجيل الخروج وتعدد الحسابات

| البند | التفصيل | المستوى |
|------|--------|------|
| `LogoutPushManager` (`com.whatsapp.logout.core`) | عند تسجيل الخروج الناعم يعطّل push الخاص بـ GCM للحساب (`disable`)، ويعيد التفعيل عند التراجع؛ ينتظر إعادة اتصال XMPP (حتى 5000 ms، `awaitXmppReconnect`)؛ يسجّل معاملات push: `numberOfAccounts` و`muteConfigPresent` و`muteConfigMutedChatsCount` و`muteConfigAppMuteSettingFlag` و`pKeyPresent` و`pKeyLength`؛ ويتخطى عند عدم اتصال xmpp أو غياب الرمز (`/no gcm token available, skipping`)، `/gcm/timed out` | `found`، 2.27.2.2 check؛ research archive لـ 2.26.41.6: `WA_ACCOUNT_SECURITY.md` |
| إزالة الحساب | يرسل `RemoveAccountActivity` ‏`<clear platform=gcm>` (4.3) | `found` |
| إضافة حساب (تعدد الحسابات) | `AddAccountNavigator/updatePushConfigForCurrentAccount` | `found` |
| الحسابات غير النشطة | `decryptPushPayloadForInactiveAccounts` يجرّب pKey لكل حساب غير نشط | `found` |

يحمل إعداد push القيمة `num_acc`، فيعرف الخادم عدد الحسابات على الجهاز (`inferred` من اسم السمة).

---

## 10. التخزين المحلي

| الملف / التفضيل | المفتاح | القيمة | المالك | المستوى |
|-------------|-----|-------|-------|------|
| تفضيلات WhatsApp (اسم الملف غير محلول؛ يُقرأ عبر `X/0Eo.A02`) | `c2dm_reg_id` | رمز تسجيل FCM | WhatsApp | `found` |
| | `c2dm_app_vers` | إصدار التطبيق وقت الرمز | WhatsApp | `found` |
| | `saved_gcm_token_server_unreg` | رمز لم يؤكّده الخادم بعد | WhatsApp | `found` |
| | `fbns_token`، `fbns_app_vers`، `last_server_fbns_token` | رمز FBNS وبيانات المتابعة | WhatsApp | `found` |
| | `push:push_pkey_data`، `push:push_pkey_generate_ts` | مفتاح الحمولة ووقت إنشائه | WhatsApp | `found` |
| | `push:most_recent_push_received_ts`، `push:recent_push_ts`، `push:recent_push_transport` | بيانات متابعة التسليم | WhatsApp | `found` |
| | `registration_push_notif_code` | OTP التسجيل المستلَم (يُمسح بعد الاستخدام) | WhatsApp | `found` |
| `com.google.android.gms.appid.xml` | `\|T\|<sender-id>\|*` | رمز FCM المخزَّن مؤقتًا (مخزن Firebase IID) | Firebase SDK، وليس كود WhatsApp | `found` (تفريغ جهاز 2.26.47.x) |
| `com.google.firebase.messaging.xml` | علم التهيئة | | Firebase SDK | `found` |
| `FirebaseHeartBeat<b64 id>.xml`، `PersistedInstallation.<id>.json`، `generatefid.lock` | معرّف تثبيت Firebase، وذاكرة مؤقتة لرمز المصادقة | | Firebase SDK | `found` (تفريغ جهاز 2.26.47.x) |

لا تُسجَّل القيم هنا. رابط مرجعي: `WA_LOCAL_STORAGE.md` (جرد التفضيلات). المسح: `X/1e7` (`wa-shared-preferences/cleangcmregsettings`) يزيل `c2dm_reg_id` و`c2dm_app_vers` و`saved_gcm_token_server_unreg`.

---

## 11. تاريخ Amazon Device Messaging وتغييرات 2.27.2.2

### 11.1 الخط الزمني لـ ADM

| الإصدار | العادية `com.whatsapp` | Business `com.whatsapp.w4b` | المستوى | المصدر |
|---------|-------------------------|-----------------------------|------|--------|
| 2.26.36.1 | لا `api_key.txt` | لم يُفحص | `found` | research archive |
| 2.26.38.10 | **جديد** `assets/api_key.txt` (الأصل النصي الجديد الوحيد مقارنةً بـ 36.1)؛ أصناف ADM SDK ‏`ADMMessageHandlerBase` و`ADMMessageHandlerJobBase` و`ADMMessageReceiver`؛ السلسلة `com.amazon.venezia` | غير متاح | `found` | research archive |
| 2.26.39.3 (Business) | | `api_key.txt` غائب | `found` | research archive |
| 2.26.41.6 | `api_key.txt` ما زال موجودًا (شكل JWT نفسه) | | `found` | research archive |
| 2.26.49.6 | **اختفى**: لا `api_key.txt`، ولا أصناف ADM (بحث smali + بحث أصناف عبر 125,173 صنفًا)، ولا إذن ADM أو receiver | 2.26.49.5 نظيف | `found` | إعادة تحقق research archive بتاريخ 2026-12-10 |
| 2.27.2.2 | ما زال غائبًا (فحص هذا التقرير، القسم 2.3) | ما زال غائبًا | `found` | 2.27.2.2 check |
| 45.10 إلى 48.10 | إصدار الإزالة بين 41.6 و49.6 | | `unknown` | لم يُفحص |

### 11.2 ما كان عليه مفتاح ADM (تاريخي، 38.10 / 41.6)

كان `assets/api_key.txt` عبارة عن JWT مضغوط (`RSA-SHA256`، المُصدِر Amazon، النوع `APIKey`) يطلبه ADM SDK للتسجيل (يقرؤه `ADM.startRegister()`). وهو إعداد عميل عام وليس سرًّا: الحزمة `com.whatsapp`، ومعرّف عميل OAuth لدى Amazon، ومعرّفات عائلة التطبيق/التطبيق/متغيّر التطبيق، ونقطتا النهاية `https://www.amazon.com/ap/oa` (التفويض) و`https://api.amazon.com/auth/o2/token` (تبادل الرمز)، إضافةً إلى SHA-256 لشهادة توقيع WhatsApp (`appsigSha256`) التي تربطه بـ APK. `found` للحقول المفكوكة (research archive، 38.10 و41.6)؛ ولا يُخزَّن التوقيع ولا JWT الخام.

الغرض: push على أجهزة Amazon (أجهزة Fire اللوحية/الهواتف، وتثبيتات Amazon Appstore) بدون Google Play Services. وهذا `inferred` من تكامل ADM القياسي (`api_key.txt` + `ADMMessageReceiver`) ويبقى `inferred`؛ فلم يعد هناك ما يُختبر عليه. لم يكن تكاملًا مع "Login with Amazon" ولا مع التسوّق (`business_has_shopping_flow` / `fab_shopping` أعلام تجارة في Business لا علاقة لها). لم يُشحن المفتاح إلا في النسخة العادية في تلك الدورة؛ وادّعاء "العادية فقط" في `Etc/wa-vs-business-comparison.md` 38.10 لم يعد صحيحًا (لا يوجد ADM في أي من البناءين في 2.27.2.2).

### 11.3 ما تغيّر، في جدول واحد

| المجال | 2.26.41.6 | 2.26.49.6 | 2.27.2.2 | المستوى |
|------|-----------|-----------|----------|------|
| أصل مفتاح ADM | موجود | غائب | غائب | `found` |
| أصناف ADM SDK / receiver | موجودة | غائبة | غائبة | `found` |
| الإذن المخصص `RECEIVE_ADM_MESSAGE` | مُعلن | لم يُدرج مجددًا | **غير مُعلن** | `found` |
| تسميات نقل push الوارد | `ADM` و`GCM` و`FBNS` | لم يُعد قراءته | `FBNS`، `GCM` | `found` (41.6 حسب `WA_CENSORSHIP_CIRCUMVENTION.md`، و2.27.2.2 حسب هذا الفحص) |
| enum منصة إعداد push | لم يُقرأ | لم يُقرأ | `adm` و`fbns` و`gcm` (الحرفية `adm` باقية) | `found` |
| مكوّنات FCM | `GcmListenerService`، `RegistrationIntentService`، `FirebaseInstanceIdReceiver`، `WAFbnsPreloadReceiver` | لم يُعد قراءتها | المجموعة نفسها، الأسماء نفسها | `found` |
| معرّف مرسل / تطبيق FCM | `293955441834` | مؤكَّد (`push-registration`) | نفسه | `found` |
| مجموعة `nt` في `PushPayloadParser` | 9 قيم (`pre_reg` و`post_reg` و`voip_call_offer_1on1` و`voip_call_offer_group` و`call_terminate` و`message` و`group_message` و`wfac_ban` و`unblocking`) | لم يُعد قراءتها | هذه التسع مع `reserved_username_activation` | `found` |
| المعرّفات المشوّشة | معالج push الوارد `C28912ChD` / محلّل `CLl` (كما سُمّيا في `WA_CENSORSHIP_CIRCUMVENTION.md`) | | `X/O3E` (Business `X/QMF`) | تتدوّر لكل بناء |
| معرّفات أصناف التسجيل | `I0R` و`IP0` و`C21L` (2.26.36.1) | | `X/O52` و`RequestCodeRepository` و`X/NDM` و`X/OYW` | تتدوّر لكل بناء |

---

## 12. فروق أساسية

| لا تخلط بين | وبين | الفرق |
|----------------|------|------------|
| الحرفية `adm` لمنصة ADM (ما زالت موجودة) | دعم ADM فعلي | الحرفية قيمة enum في مخطط؛ ولا يُشحن أي كود عميل ADM ولا مفتاح ولا إدخال manifest |
| رمز FCM (`c2dm_reg_id`) | `push:push_pkey_data` | الرمز يخاطب الجهاز لدى Google؛ أما pkey فهو مفتاح حمولة بمستوى التطبيق بطول 32 بايتًا يُدوَّر كل 30 يومًا |
| تسمية السجل `GCM` | GCM القديم | التسمية تاريخية؛ والخدمة هي Firebase Messaging (`FirebaseMessagingService`) |
| FBNS | FCM | FBNS يمر عبر خدمة Meta مثبّتة مسبقًا (`PreloadedFbnsService`، و`VrFbnsService` الخاصة بـ Oculus)؛ وFCM عبر Google Play Services |
| `registration_code` (OTP عبر push) | OTP عبر SMS/صوت | OTP عبر push يُسلَّم عبر FCM ويُرسل كـ `push_code`؛ ونقاط النهاية لم تتغيّر |
| حقل push ‏`fbips` | الـ stanza ‏`<ib><fbip>` وحقول `fallback_*` في `media_conn` | ناقلات مختلفة، انظر `WA_CENSORSHIP_CIRCUMVENTION.md` |
| ملفات Firebase ‏`FirebaseHeartBeat`/`PersistedInstallation` | تفضيلات WhatsApp | مخلّفات SDK من طرف ثالث، وليست كود WhatsApp |
| مسح إعداد push بالمنصة `platform=gcm` | حذف الحساب | المسح يزيل تسجيل push لتلك المنصة (تدفق إزالة الحساب)، لا الحساب نفسه |

---

## 13. التدفق من البداية إلى النهاية

```
[App start / token refresh]
        │
        ▼
RegistrationIntentService ── Firebase getToken ──► c2dm_reg_id, c2dm_app_vers
        │ new token / mute change / call push payload version
        ▼
<iq set urn:xmpp:whatsapp:push><config id=token platform=gcm pkey=... num_acc=... app_mute=... settings=... voip_payload_type=.../>
        │                                     (X/E2r, over chatd)
        ▼
[WhatsApp server] ── stores token + pkey, chooses provider (FCM or FBNS)
        │
        ▼ push (nt = message | group_message | voip_call_offer_* | call_terminate | wfac_ban | unblocking | pre_reg | post_reg | reserved_username_activation)
[Google FCM] ──► FirebaseInstanceIdReceiver ──► GcmListenerService.onMessageReceived
[Meta FBNS ] ──► WAFbnsPreloadReceiver
        │
        ▼
IncomingPushHandler (X/O3E): wakelock, dedupe (is_duplicate_push_dropped), PushEncryptionHelper decrypt (payload/IV/tag with pkey)
        │
        ├─ message / call ─► reconnect chatd, fetch real stanzas
        ├─ unblocking ─────► fallback IPs / props / Psiphon PSL
        └─ registration_code ─► registration_push_notif_code ─► push_code on /v2 code request
```

---

## 14. ملاحظات / حدود

- تحليل ساكن فقط (قراءات smali/manifest/الموارد لأشجار apktool الخاصة بـ 2.27.2.2 إضافةً إلى أدلة research archive). لم تُلتقط حركة مرور، ولا شيء `tested`، ولا push حي، ولا تفاعل مع الخادم.
- وسوم الإصدار: تُحمل أدلة research archive بإصدارها الخاص (التسجيل وCobalt في 2.26.36.1، ومفتاح ADM في 2.26.38.10 / 2.26.41.6، والغياب في 2.26.49.6). إصدار الترويسة 2.27.2.2 هو أحدث إصدار فُحصت هذه الصفحة عليه فعلًا؛ والادّعاءات الموسومة `2.27.2.2 check` أُعيدت قراءتها في شجرتي العادية وBusiness. المعرّفات المشوّشة (`X/O3E` و`X/NtU` و`X/E2r` ...) صالحة لـ 2.27.2.2 فقط.
- لا تُدرج أي مفاتيح أو رموز أو بيانات اعتماد أو معرّفات أجهزة أو بيانات حسابات؛ ويُشار إلى مفتاح Firebase API وJWT الخاص بـ Amazon بالعنوان فقط. رقم مشروع Firebase ومعرّف التطبيق ومعرّف المشروع معرّفات عميل عامة.
- لم يُعد التحقق منه في هذه الجولة: آليات Google check-in / FIS / MCS / APNS المشتقة من Cobalt (القسم 8.1)؛ وتسلسل طلب التسجيل `/v2/*`؛ والتداخل الدقيق لعقدة إعداد push.
- سلوك جهة الخادم (اختيار المزوّد، والأولوية، والتجميع، وكيفية استخدام `pkey`، ومهل push) غير قابل للرصد من APK.

بنود غير معروفة / غير متحقق منها:

| # | البند | السبب |
|---|------|-----|
| 1 | الإصدار الذي أُزيل فيه مفتاح ADM وأصنافه وreceiver (بين 2.26.41.6 و2.26.49.6) | لم تُفحص البناءات الوسيطة 45.10 إلى 48.10 |
| 2 | سبب بقاء `adm` في enum منصة إعداد push (مخطط قديم أم قيمة حية في الخادم) | لا مسار كود يختاره؛ والقراءة `inferred` |
| 3 | الشيفرة وKDF والاستخدام الدقيق لـ `pkey` في فك تشفير `payload`/`IV`/`tag`، وعلاقته بحقول FCM ‏`enc_p/enc_iv/enc_c/enc_t` | لم يُتتبَّع جسم فك التشفير في `X/O3E`؛ وAES-GCM `inferred` من أسماء الحقول |
| 4 | معنى enums المدقّق في باني ضبط الإعداد (4 سلاسل رقمية، `0`/`1`/`2`) وتخطيطات بتات `settings` و`app_mute` | قُرئت الثوابت ولم تُحسم الدلالات |
| 5 | دلالات مفاتيح FCM ‏`pn` و`pf` و`er_ri` و`ip` و`pim`/`pjid` (`push_infra_metadata`) | الأسماء والقراءات فقط |
| 6 | ميزانيات الانتظار لكل فئة push (`group` و`1to1` و`call`) ووحدة مراقب جلب الرمز `0x1e` | الثوابت الرقمية غير محلولة |
| 7 | هل يسلّم أي جهاز pushes فعليًا عبر FBNS (وأسبقيته على FCM) | سلوك وقت التشغيل / الخادم |
| 8 | الأثر في الخادم لتسجيل تطبيق Business تحت معرّف تطبيق Firebase العادي | المشروع نفسه في البناءين، والتوجيه غير قابل للرصد |
| 9 | مستهلك العميل ومُحفِّز الخادم لـ `reserved_username_activation` (`X/Mt5`) وهل وُجد `nt` قبل 2.27.2.2 | قُرئت الحرفية في المحلّل والباني فقط؛ ولم يُعد فحص 2.26.49.6 |
| 10 | أشكال استجابة IQ الجلب/الضبط/المسح لإعداد push | بُناة فقط، ولم يُتتبَّع أي محلّل استجابة |
| 11 | Google check-in / FIS / MCS وجانب APNS بالكامل | مشتق من Cobalt (`inferred`)، وغائب عن APK |
| 12 | قراءات enum المنصة للقيم الـ 14 في `clear` (`apple_*` و`ent` و`fb` و`smbi*` و`web` و`wns` و`worki*`) | مستنتجة من الأسماء، وغير موثّقة في الكود |
