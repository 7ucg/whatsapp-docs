<!-- src-sha1: 17ee6017db300fcb716e98ab1405360449dbd38b -->
# WhatsApp العملاء والتعديلات الخارجية — Full RE Report
**الإصدار:** 2.27.2.2 | **التاريخ:** 2026-12-31
**النطاق:** مقارنة على مستوى التحليل بين ثلاثة عناصر خارجية تتعامل مع WhatsApp دون أن تكون التطبيق الأصلي — `zapo-js` (عميل بروتوكول مكتوب من الصفر)، وWAEnhancer (`com.wmods.wppenhacer`، وحدة hook من نوع Xposed/LSPosed)، وFaWhatsApp (`com.fawhatsapp`، إعادة تغليف repack من عائلة GBWhatsApp/YoWhatsApp) — ما الذي يغيّره كل منها أو ينفّذه، وما الذي يعرّضه للكشف، وأي شيفرة WhatsApp الأصلية (2.27.2.2 consumer وBusiness) تراقبه أو تتجاهله

---

## 1. نظرة عامة

يغطي التقرير ثلاثة أنواع مختلفة بنيويًا من البرمجيات غير الرسمية. تختلف في مكان تشغيلها، وفي طبقة التطبيق الأصلي التي تستبدلها، وبالتالي في ما يستطيع العميل الأصلي ملاحظته عنها.

| العنصر | النوع | يعمل بصفة | شيفرة WhatsApp الأصلية الموجودة وقت التشغيل | أساس الأدلة |
|----------|------|---------|-----------------------------------------|----------------|
| `zapo-js` (npm) | تنفيذ TypeScript من الصفر لبروتوكول WhatsApp Web متعدد الأجهزة | عملية منفصلة (Node/متصفح)؛ لا ينفّذ أبدًا شيفرة WhatsApp | لا شيء | لقطة توثيق من طرف ثالث (2026-08-28)، وليست دليلًا من WhatsApp؛ ادعاءات البروتوكول فُحصت عيّنيًا مقابل 2.27.2.2 |
| WAEnhancer / WPPEnhacer (`com.wmods.wppenhacer`) | وحدة Xposed/LSPosed | داخل عملية `com.whatsapp` | كلها (الوحدة تعترضها بـ hook) | آثار على الجهاز لتثبيت معدَّل (التقاط data-root بتاريخ 2026-08-28) + مسوح غياب على البنى الأصلية |
| FaWhatsApp (`com.fawhatsapp`) | APK عميل معاد تغليفه وبعلامة تجارية جديدة من عائلة GB | حزمته الخاصة وتوقيعه الخاص | نسخة معدَّلة منها (repack) | تحليل ساكن لملف APK واحد (باسم `WhatsApp_2.26.28.78.apk`)، jadx لـ DEX واحد + موارد apktool |

تتبع مستويات الأدلة ملف `IMPORTANT.md` في الـ research archive: `found` (مقروء من الشيفرة أو الموارد أو الملفات)، `inferred` (مشتق من `found`)، `unknown`. لا شيء هنا `tested` على خادم حي. كل شيء ساكن.

حدود النطاق: يقارن هذا التقرير بين العناصر الثلاثة. آليات حزمة الكشف الأصلية موجودة في تقارير أخرى ومرتبطة هنا ولا تُكرَّر:

| الموضوع | التقرير |
|-------|--------|
| مسبار `is_whatsapp_plus_user`، مسح غياب أطر hook، واجهة حظر WFAC، سطح هجوم WaEnhancer | [`WA_CLIENT_MOD_DETECTION.md`](WA_CLIENT_MOD_DETECTION.md) |
| Keystore attestation، Play Integrity، WASafe، الفحص الذاتي للتوقيع، مصدر التثبيت، §9 عملاء Baileys/البروتوكول | [`WA_CLIENT_INTEGRITY.md`](WA_CLIENT_INTEGRITY.md) |
| مصافحة Chatd Noise، `ClientPayload`، `UserAgent`، المنافذ | [`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) |
| مرمّز العقدة الثنائية (stanza) | [`WA_BINARY_NODE_ENCODING.md`](WA_BINARY_NODE_ENCODING.md) |
| الاقتران من جهة الجهاز الأساسي، `DeviceProps`، هوية ADV | [`WA_LINKED_DEVICE_PAIRING.md`](WA_LINKED_DEVICE_PAIRING.md) |
| قناة مزامنة حالة التطبيق | [`WA_APPSTATE_SYNC.md`](WA_APPSTATE_SYNC.md) |
| فهرس GraphQL/MEX `doc_id` | [`WA_GRAPHQL_MEX_IDS.md`](WA_GRAPHQL_MEX_IDS.md) |
| رموز الخصوصية (`tctoken`) | [`WA_TCTOKEN_CSTOKEN.md`](WA_TCTOKEN_CSTOKEN.md) |
| آلة حالات الحظر | [`WA_BAN_SYSTEM_DEEP_EN.md`](WA_BAN_SYSTEM_DEEP_EN.md) |
| أي ملفات على الجهاز كتبتها الوحدة وليست أصلية | [`WA_LOCAL_STORAGE_CACHE_TELEMETRY.md`](WA_LOCAL_STORAGE_CACHE_TELEMETRY.md) §8.2، [`WA_LOCAL_STORAGE.md`](WA_LOCAL_STORAGE.md) |

لا يوجد تقرير قائم يغطي zapo-js أو FaWhatsApp. يُغطى WAEnhancer فقط كقسم سطح هجوم (`WA_CLIENT_MOD_DETECTION.md` §5)؛ يضيف هذا التقرير المقارنة بين العناصر ولا يعيد اشتقاق ذلك القسم.

### 1.1 الإصدارات والوسوم

| البند | الإصدار | ملاحظة |
|------|---------|------|
| البنى الأصلية المفحوصة | 2.27.2.2 consumer (`com.whatsapp`) وBusiness (`com.whatsapp.w4b`) | عمليات grep للغياب/الحضور على `smali*` و`assets` و`res` وmanifest (§6) |
| أدلة أصلية أقدم | 2.26.49.6، 2.26.41.6 | موسومة داخل النص حيث يأتي ادعاء أو معرّف فئة منها |
| توثيق zapo-js | لقطة 2026-08-28، إصدار الحزمة غير مسجّل | `unknown` أي إصدار upstream؛ يقول التوثيق "1.0, semver" |
| آثار WAEnhancer | التُقطت على جهاز يعمل ببناء من حقبة 34.x (انظر `WA_LOCAL_STORAGE_CACHE_TELEMETRY.md` §8.2) | لم يُسجَّل إصدار الوحدة نفسها (`unknown`) |
| APK الخاص بـ FaWhatsApp | ملف باسم `WhatsApp_2.26.28.78.apk`، قاعدة التعديل "GBWhatsApp V34.00" بحسب أصل credits الخاص به | اسم الملف هو العلامة الوحيدة للإصدار (`found`)؛ لا يُدَّعى أي تكافؤ مع بناء أصلي |

تتبدل معرّفات الفئات المشوَّشة مع كل بناء. تحمل المعرّفات أدناه البناء الذي قُرئت فيه.

---

## 2. مصفوفة المقارنة

| المحور | `zapo-js` | WAEnhancer | FaWhatsApp |
|------|-----------|------------|------------|
| يستبدل الشيفرة الأصلية؟ | العميل بأكمله؛ APK الأصلي غير مشارك | لا؛ يعدّل سلوك الشيفرة الأصلية وقت التشغيل | نعم؛ يشحن نسخة معدَّلة تحت حزمته الخاصة |
| هل تُنفَّذ طبقة Java/UI الأصلية؟ | لا | نعم، معترَضة بـ hook | نعم، معدَّلة، مع مكتبات التعديل |
| هل تُنفَّذ المكتبات الأصلية native؟ | لا | نعم (دون مساس، `inferred`) | نعم (مضمَّنة)، إضافة إلى `libsaleh.so` / `libabu9aleh.so` الخاصتين به |
| هوية العملية | ليست التطبيق | `com.whatsapp` | `com.fawhatsapp` |
| توقيع APK | غير منطبق | توقيع أصلي (Play)، الوحدة APK منفصل | أُعيد توقيعه (شهادة مختلفة، `inferred` من repack) |
| أين يعيش المنطق | مكتبة JS/TS | dex وحدة Xposed، حلّ الفئات وقت التشغيل | طبقات Java للتعديل (GB/Yo/Abood/`abu9aleh`) + مكتبات native منزوعة الرموز |
| ما الذي يغيّره | لا شيء في WhatsApp؛ يعيد تنفيذ سلوك العميل | معالجة الحضور (presence) والإلغاء (revoke) وإيصالات القراءة، وظهور الـ stanza (§4.3) | ميزات UI/سلوك، وإعادة العلامة التجارية، وتحرير المحادثات محليًا فقط (§5.3) |
| الحالة المحلية التي يضيفها | مخزن قابل للتوصيل (SQL وRedis وMongo وذاكرة) | prefs وقاعدتا SQLite وسجل stanza وتشخيصات hook في دليل البيانات الأصلي | دليل بيانات تطبيقه الخاص؛ لم يُفحص |
| بروتوكول السلك | يتحدثه من الصفر (بحسب توثيقه) | العميل الأصلي يتحدثه؛ الوحدة قد تغيّر ما يُرسَل (مسارات hook) | عميل مشتق من الأصلي يتحدثه |
| تسجيل الرقم | لا يوجد (بحسب التوثيق: بيانات اعتماد مقترنة مسبقًا فقط) | أصلي | مشتق من الأصلي |
| الكشف الأصلي من جهة العميل الذي يستطيع ملاحظته | لا شيء (لا شيفرة أصلية تعمل) | مسابير عامة فقط (§6) | مسابير عامة فقط، إضافة إلى فروق الحزمة/التوقيع (§6) |
| كشف الوحدات بالاسم في الأصلي | لا شيء | لا شيء | لا شيء |

---

## 3. `zapo-js` — عميل بروتوكول مستقل

المصدر: `Etc/zapo-comparison.md` في الـ research archive، وهو بذاته ملخص لتوثيق المشروع الخارجي. يصنّفه الـ research archive على أنه ليس دليل هندسة عكسية. كل عبارة أدناه عن zapo هي "بحسب توثيقه" (`inferred` في أفضل الأحوال بخصوص WhatsApp؛ `unknown` بخصوص كيفية سلوكه).

### 3.1 ما هو

| البند | العبارة (بحسب توثيق zapo نفسه) |
|------|----------------------------------|
| الأصل | تنفيذ TypeScript من الصفر؛ وليس غلافًا أو fork لـ Baileys صراحةً |
| مصدر الحقيقة المعلَن | عميل WhatsApp Web بعد إزالة التشويش؛ وأدوات مخطط protobuf / app-state / MEX مولَّدة من مشروع مواصفات خارجي |
| الهدف | أحمال عمل بوت/أتمتة عالية الحجم ومتعددة الجلسات؛ يدّعي 1.0 وsemver |
| النقل | WebSocket (متصفح/Node) أو TCP خام ("وضع الجوال") -> مصافحة بنمط Noise `XX` (Curve25519، AES-GCM، SHA-256) -> مرمّز stanza ثنائي -> ربط IQ بمعرّف stanza -> Signal E2E |
| نموذج الهوية | جهاز مرافق متعدد الأجهزة؛ يتصل فقط ببيانات اعتماد مقترنة مسبقًا؛ لا تسجيل لرقم جديد |
| العنونة | يفضّل LID على JID رقم الهاتف حيثما توفر |
| إعادة الاتصال | متروكة للمستدعي (كما في Baileys) |

### 3.2 البنية والفروق عن Baileys

| الجانب | zapo-js | Baileys (للمقارنة) |
|---------|---------|------------------------|
| شكل العميل | `WaClient` رفيع (دورة الحياة، المصادقة، أحداث مكتوبة) + منسّقات لكل مجال (`message`, `group`, `newsletter`, `presence`, `chat`, `privacy`, `profile`, `business`, `bot`, `email`, `status`, `broadcastList`, `auth`, `lowlevel`) | دوال socket مسطحة على كائن واحد |
| الاستمرارية | `createStore({ backends, providers })`؛ يجب تعيين كل مجال (`auth`, `signal`, `preKey`, `session`, `identity`, `senderKey`, `appState`, `privacyToken`، واختياريًا `messages`/`threads`/`contacts`) صراحةً مرة واحدة بمجرد وجود أي backend؛ `cacheLayer` LRU اختياري؛ كاتب واحد لكل `sessionId` | كائن `AuthenticationState` (`creds` + مخزن مفاتيح)، والمستدعي يربط `creds.update` |
| الـ Backends | ذاكرة، SQLite، PostgreSQL، MySQL، Redis، MongoDB، `WaStoreBackend` مخصص | ملف/JSON أو مخصص |
| نطاق الجلسة | كل استعلام مخزن والعميل محدد بـ `sessionId` صريح (تعدد المستأجرين من الدرجة الأولى) | حالة مصادقة واحدة لكل socket |
| الأحداث | حدث مكتوب واحد لكل اهتمام على العميل (`message`, `receipt`, `group`, `auth_qr`, `auth_paired`, ...) | مرسِل `ev` واحد |
| واجهة الإرسال | `client.message.send(to, content)`؛ المحتوى اتحاد مميَّز بـ `type` أو `Proto.IMessage` خام؛ تُحَل سمات stanza `type`/media-type/`polltype`/`event_type` من حقل proto المعبّأ | اصطلاح الشكل بحسب المفتاح |
| الترحيل | حزمة `wa-store-migrate` منفصلة تحوّل لقطة Baileys `{ creds, keys }` إلى لقطة مخزن zapo؛ موثَّق بأنه دون فقد لمجالات Signal مع تحذيرات طفيفة (يُحتفظ فقط بأحدث حالة sender-key؛ طوابع رموز الخصوصية تفقد دقة أقل من الثانية) | غير منطبق |
| تسجيل الرقم | لا يوجد | مدعوم لـ forks وضع الجوال |

كل الصفوف: `unknown` بالنسبة إلى WhatsApp (فهي تصف مكتبة لا التطبيق). سلوك fork هذا المستودع من جهة Baileys مغطى في `WA_CLIENT_INTEGRITY.md` §9 و`WA_LINKED_DEVICE_PAIRING.md` §10.

### 3.3 ادعاءات البروتوكول المفحوصة مقابل 2.27.2.2 الأصلي

فُحصت فقط حقائق بروتوكول WhatsApp التي ينقلها zapo (وجود سلسلة/proto في بناء Android). الوجود يبيّن أن الثابت يُشحَن، لا كيف يُستخدم على السلك.

| ادعاء zapo | نتيجة 2.27.2.2 الأصلي | المستوى | التقرير التفصيلي |
|------------|-----------------------|------|----------------|
| Noise `XX` (Curve25519، AES-GCM، SHA-256) | الحرفي `Noise_XX_25519_AESGCM_SHA256` في ملف smali واحد (consumer) وواحد في Business (فحص ذاتي) | `found` | [`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) |
| مرمّز عقدة ثنائي بقاموس رموز | المرمّز موجود: سلسلة الحماية `server to client stanza fragmentation not supported` في `smali/X/15j` (كانت `X/14Y` في 2.26.49.6)؛ جدول الرموز لم يُقارن من جديد | `found` (المرمّز) / `unknown` (الجدول) | [`WA_BINARY_NODE_ENCODING.md`](WA_BINARY_NODE_ENCODING.md) |
| أنواع الحمولة `msg` / `pkmsg` / `skmsg` | `"pkmsg"` في 10 ملفات smali و`"skmsg"` في 6 (عدّ الـ research archive)؛ منطق fanout لم يُعد قراءته | `found` (الوجود) | [`WA_MESSAGE_STANZA_EXTENSIONS.md`](WA_MESSAGE_STANZA_EXTENSIONS.md) |
| نسخ `deviceSentMessage` إلى الأجهزة الأخرى الخاصة | الحقل موجود في proto 2.27.2.2 بعد إزالة التشويش (حقل protobuf، لا سلسلة smali) | `found` | |
| `addressing_mode` للمجموعة (PN مقابل LID) | `"addressing_mode"` في 15 ملف smali؛ القيم المرسَلة لكل مجموعة لم تُعد قراءتها | `found` (الوجود) / `unknown` (القيم) | [`WA_GROUPS_AND_COMMUNITIES.md`](WA_GROUPS_AND_COMMUNITIES.md) |
| حالة التطبيق قناة منفصلة مشفّرة وموقَّعة MAC بـ LT-hash | لم يُعد فحصها في مرور zapo | `unknown` هنا؛ انظر التقرير | [`WA_APPSTATE_SYNC.md`](WA_APPSTATE_SYNC.md) |
| الوسائط مشفّرة من جهة العميل (AES-CBC + HMAC)، ترفع خارج النطاق | `AES/CBC/PKCS5Padding` في 17 ملف smali؛ سلسلة معلومات مفتاح الوسائط `WhatsApp Image Keys` في ملف واحد؛ جدول المفاتيح وHMAC لم يُعاد اشتقاقهما | `found` (البدائية) / `unknown` (المخطط) | [`WA_MEDIA_UPLOAD.md`](WA_MEDIA_UPLOAD.md) |
| الأسطح الأحدث تمر عبر GraphQL-over-IQ (MEX) | الحرفي `w:mex` في ملف smali واحد؛ انتقل فهرس doc_id: 19 عملية جديدة، 1 محذوفة، 16 doc_ids مبدَّلة مقابل 2.26.49.6 | `found` | [`WA_GRAPHQL_MEX_IDS.md`](WA_GRAPHQL_MEX_IDS.md) |
| سمات stanza `polltype` / `event_type` | الأسماء موجودة في 11 / 29 ملف smali؛ منطق الربط لم يُعد قراءته | `found` (الوجود) | [`WA_POLLS.md`](WA_POLLS.md), [`WA_EVENTS.md`](WA_EVENTS.md) |
| تصنيف الإرسال الداعم للرسائل (`pollUpdateMessage`, `eventMessage`, `eventResponseMessage`, `pinInChatMessage`, `keepInChatMessage`, `ptvMessage`, `stickerPackMessage`, `encReactionMessage`) | كلها موجودة في proto 2.27.2.2 بعد إزالة التشويش؛ فرق proto مقابل 2.26.49.6: 1046 متطابقة، 37 متغيرة، 16 فئة غير مطابَقة؛ لم يُفحص هل هذه الثمانية بين المتغيرة | `found` (الوجود) / `unknown` (الفرق) | |
| مجال استمرارية `privacyToken` | الاسم على السلك `"privacy_token"` في 11 ملف smali | `found` | [`WA_TCTOKEN_CSTOKEN.md`](WA_TCTOKEN_CSTOKEN.md) |
| تخطيط المخزن، أداة الترحيل، عدم التسجيل، موقف إعادة الاتصال | ليست حقائق عن WhatsApp | `unknown` | |

الخلاصة: لم يحتج أي ادعاء بروتوكول لدى zapo إلى تصحيح لـ 2.27.2.2. هذا اتساق وصف طرف ثالث مع ثوابت تُشحَن في البناء، وليس تحققًا من تنفيذ zapo.

### 3.4 التعرّض للكشف وردّ فعل جهة WhatsApp

| السؤال | الجواب | المستوى |
|----------|--------|------|
| هل يعمل أي فحص أصلي من جهة العميل ضد جلسة zapo؟ | لا. شيفرة attestation والتوقيع ومصدر التثبيت وroot/المحاكي وWASafe تعمل في تطبيق Android؛ عميل البروتوكول لا ينفّذها أبدًا | `found` (بالبناء، `WA_CLIENT_INTEGRITY.md` §9) |
| ما الذي يراه الخادم مما كان العميل الأصلي سيرسله ويحذفه عميل البروتوكول؟ | stanzas `keystore_attestation` / `integrity_payload` ورمز WASafe (عندما تكون المسارات المحكومة بالأعلام مفعّلة) | `found` (جهة العميل من الحذف)؛ ردّ فعل الخادم `unknown` |
| ما المُعلَن ذاتيًا | `ClientPayload.UserAgent` (المنصة، الإصدار) و`DeviceProps` (`platformType`، الإصدار) حقول يختارها العميل؛ لا سرّ من جهة العميل يربطها | `found` ([`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) §6.2، [`WA_LINKED_DEVICE_PAIRING.md`](WA_LINKED_DEVICE_PAIRING.md)) |
| كيف يظهر جهاز مقترن عبر zapo للحساب | كجهاز مرتبط مع `companion-props` المعلَن ذاتيًا في قائمة أجهزة الجهاز الأساسي | `inferred` (شيفرة الاقتران من جهة الأساسي تقبل أي مرافق صالح ADV؛ لم يُختبر مع zapo) |
| هل يوجد مسار شيفرة أصلي يسمّي عملاء البروتوكول الخارجيين أو يحظرهم | لم يوجد | `found` (غياب؛ لا قائمة سماح بأسماء العملاء، `WA_CLIENT_MOD_DETECTION.md` §2.2) |
| سياسة الخادم تجاه عملاء البروتوكول | تعتمد على وجود attestation والسلوك وقِدم الحساب | `unknown` |

---

## 4. WAEnhancer — وحدة hook من نوع Xposed/LSPosed

المصدر: `Protocols/waenhancer-mod/info.md` (التقاط data-root بتاريخ 2026-08-28، أُعيد التحقق منه مقابل البنى الأصلية 2.26.49.6 و2.27.2.2 بمسوح غياب). لم يُحلَّل أي ثنائي أو مصدر للوحدة.

### 4.1 الآلية

| البند | العبارة | المستوى |
|------|-----------|------|
| التسليم | الوحدة محمَّلة في عملية `com.whatsapp` بواسطة إطار على نمط Xposed؛ تقرأ/تكتب `shared_prefs/` و`databases/` و`files/` الخاصة بالتطبيق | `inferred` (الفئة `StanzaLogger` تُحَل إلى `com.wmods.wppenhacer.xposed.features.others.StanzaLogger`، اسم الفئة `found`؛ هوية الإطار `inferred`) |
| حلّ الأسماء وقت التشغيل | "Unobfuscator" يحلّ فئات/دوال WhatsApp المشوَّشة التي يحتاجها وقت التشغيل ويخزّن المقابض مؤقتًا | `found` (ملفات المخبأ والمفاتيح)، الآلية `inferred` |
| إبطال المخبأ | مرتبط بـ `wae_version_name`، فيُعاد بناء المخبأ عند تحديث WhatsApp أو الوحدة | `found` (المفاتيح) |
| لماذا يحتاج Unobfuscator | المعرّفات الأصلية تتبدل مع كل بناء؛ مثلًا مكوّن rollback لـ sender-key هو `X/Gsl` في 2.26.49.6 و`X/EfQ` في 2.27.2.2، و`integrity_payload` في `X/KfA` ثم `X/N4x`، و`keystore_attestation` في `X/1mY`+`X/2FB` ثم `X/2HN`+`X/1o7` بينما تبقى الحرفيات ثابتة | `found` (التبدل مرصود في الأصلي) |
| الطبقة التي يمسّها | طبقة Java/UI؛ لا يبدو أنه يستبدل التشفير native ولا نقل chatd Noise | `inferred` (لا يمكن إثباته من APK أصلي) |

### 4.2 البصمة على الجهاز (كلها مكتوبة من الوحدة في دليل بيانات WhatsApp)

| المسار | المحتوى | المستوى |
|------|---------|------|
| `shared_prefs/WaGlobal.xml` | إعدادات الوحدة: `ghostmode` (إخفاء online/typing)، `need_restart`، `pending_changes`، `ignored_version` | `found` |
| `shared_prefs/UnobfuscatorCache.xml` | مخبأ الفئات المحلولة (`wae_version_name`، `loadExpirationClass`، `version`، `updateTime`) | `found` |
| `shared_prefs/UnobfuscatorCacheStrings.xml` | معرّفات موارد السلاسل في WhatsApp التي بحث عنها (`mystatus`، `messagedeleted`، `online`، `groups`، `lastseensun%s`، ...) | `found` |
| `databases/com_waenhancer_message_history.db` | مخزن anti-revoke: الجدولان `MessageHistory` و`hide_seen_messages` | `found` |
| `databases/MessageHistory.db` | نسخة مدعومة بـ Room من الجداول نفسها (WhatsApp الأصلي لا يستخدم Room لتخزين الرسائل) | `found` |
| `files/wae_stanzas.txt` | سجل نصي صريح للـ stanzas التي يرسلها/يستقبلها العميل، يكتبه `StanzaLogger.logStanza(...)`؛ يحتوي بيانات وصفية للرسائل ومحتواها، لا يُعاد إنتاجه هنا | `found` |
| `devtrace_logs/*.jsonl` | 21 حدث JSON-line، كلها `eventType:"hook_config_loaded"`، الحمولة `{hookCount, packageName}` | `found` (الشكل)؛ "تشخيصات إطار hook" `inferred` |
| `shared_prefs/sender_key_bucketing_rollback.xml` (`manual_enabled`، `primcomp_enabled`) | غير قابل للإسناد: للتجربة شيفرة أصلية (`X/EfQ` consumer، `X/DtA` Business، 2.27.2.2) لكن لا اسم الملف ولا المفاتيح ترد كحرفيات في الأصلي؛ لم يثبت هل كتبته الوحدة أم الأصلي | `unknown` (الربط بـ `X/EfQ` `inferred`) |

فحص تقاطعي للأصلي، 2.27.2.2 consumer وBusiness: لا شيء من `wppenhacer` و`waenhancer` و`ghostmode` و`Unobfuscator` و`StanzaLogger` و`hide_seen_messages` و`wae_version_name` و`loadExpirationClass` و`wae_stanzas` و`devtrace_logs` و`hook_config_loaded` و`com_waenhancer` و`MessageHistory.db` و`UnobfuscatorCache` يرد في smali أو assets أو res أو manifest أو `unknown/` أو المكتبات الـ 89 المستخرجة (research archive). إعادة فحص ذاتية في هذا التقرير: `wppenhacer` و`waenhancer` يعيدان 0 ملفات في شجرتي consumer وBusiness (`found`، غياب). سلاسل قريبة هي أصلية وغير ذات صلة: `DirectMessageHistoryAggregator` و`FMessageHistorySyncNotification` و`deprecatedMessageHistoryBundle_` و`wae_commerce_merge` (`X/JRB`، علم تجاري).

### 4.3 ما الذي يغيّره (بحسب الميزة، وصفي)

| الميزة | التغيير السلوكي | الدليل | المستوى |
|---------|--------------------|----------|------|
| Ghost mode | يكبت حضور online/typing (الإعداد `ghostmode`) | مفتاح pref | `found` (الإعداد)، هدف hook `unknown` |
| Anti-revoke | يحتفظ بنسخة محلية من الرسائل ليظل "الحذف للجميع" قابلًا للعرض | جداول `MessageHistory` | `found` (المخزن)، نقطة الاعتراض `unknown` |
| Anti-read-receipt | يتتبع الرسائل التي يُحجب إيصال قراءتها (`hide_seen_messages`) | اسم الجدول | `found` (المخزن)، hook الإيصال `unknown` |
| ظهور Stanza | يتنصت على مسار الإرسال/الاستقبال في العميل بعد فك تشفير E2E ويكتب stanzas نصية صريحة إلى ملف | `StanzaLogger`، `wae_stanzas.txt` | `found` |
| تنزيل الحالة/الوسائط وميزات أخرى | مدرجة في ملاحظة الـ research archive كجزء من مجموعة ميزات الوحدة | وصف الـ research archive فقط | `inferred` |

يقع تنصت stanza داخل العميل الذي فكّ التشفير بالفعل. لا يهاجم Signal ولا Noise.

### 4.4 التعرّض للكشف وردّ فعل جهة WhatsApp

| السؤال | الجواب | المستوى |
|----------|--------|------|
| كشف WAEnhancer بالاسم في الأصلي | لا يوجد؛ لا حرفي لحزمة وحدة أو ملف في الأصلي | `found` (غياب) |
| كشف إطار hook (`Xposed` و`de.robv` و`LSPosed` و`Frida` و`Substrate` و`TracerPid` وMagisk/Zygisk) في smali | لا يوجد؛ فقط نتائج غير ذات صلة (`Exposed Dropdown Menu`، `isExposedToListExperiments`، `wam_username_exposed`، regex لـ TLD يحتوي `frida`) | `found` (غياب)؛ انظر [`WA_CLIENT_MOD_DETECTION.md`](WA_CLIENT_MOD_DETECTION.md) §3 |
| الكشف من جهة native | `libwasafe.so` `WASafeSignalsPrepare` ينفّذ الآن 10 فحوص (خصائص النظام، قائمة حظر للقيم، 3 مسابير ملفات؛ رموز الإصابة `0x564d01`..`0x564d0a`)، السلاسل تُفك وقت التشغيل وغير مفكوكة؛ المكتبات الـ 63 المتغيرة بُحث فيها عن معرّفات الوحدات فقط | `found` (الربط) / `unknown` (ما يُفحص) |
| إشارة عامة قد تنطلق | `is_whatsapp_plus_user` ينطلق فقط إذا كانت `org.acra.ACRA` على classpath؛ وهل يشحنها WAEnhancer | `unknown` |
| حزمة السلامة التي ستعثّر بها الوحدة | رمز WAFFLE/WASafe، و`keystore_attestation`، و`integrity_payload`: إثباتات جهاز أصلي/تطبيق أصلي يتحقق منها الخادم؛ ذات صلة بتطبيق يعمل تحت إطار، وغير مسمّاة له | `found` (الشيفرة)، الصلة `inferred` |
| تمييز الخادم لعميل معترَض بـ hook | غير قابل للرصد ساكنًا | `unknown` |

---

## 5. FaWhatsApp — repack من عائلة GB (`com.fawhatsapp`)

المصدر: `Etc/fawhatsapp-fake-chat-mod.md` (تحليل ساكن لملف APK واحد: موارد apktool 3.0.2، وjadx 1.5.6 على ملفات DEX المفردة فقط؛ دون تنفيذ). الـ APK ليس في مستودع الـ research archive ولم يُعَد فتحه لهذا التقرير.

### 5.1 العنصر

| الحقل | القيمة | المستوى |
|-------|-------|------|
| الملف | `WhatsApp_2.26.28.78.apk`، 111,163,232 بايت | `found` |
| SHA-256 | `beae62d87055d4fda171e62b3c10d371263f75bc4ab7c58cfadb57fb962f946d` | `found` |
| الحزمة | `com.fawhatsapp` (manifest) | `found` |
| قاعدة التعديل | GBWhatsApp V34.00 + YoWhatsApp (`com.whatsapp.yo.*`، `com.whatsapp.youbasha.*`) + "AboodMods" (`com.AboodMods.*`) + طبقة إعادة علامة تجارية خاصة (`abu9aleh.*`) | `found` (مساحات أسماء الحزم وأصل credits) |
| التوزيع | منسوب في `assets/credits.html` إلى موزّع فرد مع حسابات Telegram/YouTube/ويب (لا تُعاد) | `found` |
| المكتبات native | `libsaleh.so` (268,672 B، arm64، NDK r22b) و`libabu9aleh.so`، إضافة إلى نظيراتهما armeabi-v7a؛ منزوعة الرموز، تُصدَّر فقط `JNI_OnLoad`، نحو 80 دالة `SalehMods` تُسجَّل ديناميكيًا | `found` |
| تغطية فك الترجمة | `classes12.dex` (1152 فئة) مقروء؛ `classes.dex` (3434 فئة، 8 فشل فك ترجمتها) بُحث فيه جزئيًا فقط؛ فك ترجمة APK كاملًا لم يُجرَ عمدًا | `found` |

### 5.2 التركيب (ما هو repack من عائلة GB)

| الطبقة | الدور | المستوى |
|-------|------|------|
| نواة مشتقة من الأصلي (فئات `X.*` المشوَّشة، `com.whatsapp.*`) | نسخة معدَّلة من التطبيق الرسمي؛ فئات النواة الرسمية المشوَّشة مثل `X.30h` موجودة | `found` |
| مكتبات التعديل (`com.whatsapp.yo.*`، `com.AboodMods.*`) | شيفرة الميزات، غلاف التفضيلات (`shp`)، نقطة دخول لإرسال الرسائل (`dep.sendAMsg`، دالة `native`)، مساعدات UI | `found` |
| طبقة إعادة العلامة التجارية (`abu9aleh.*`، `SalehMods`) | العلامة التجارية إضافة إلى جدول دوال native؛ إحدى دوال native (`getFakeChat`) بلا مستدعٍ Java في أي من ملفات DEX الـ 12 | `found` |
| دوال native | مفتَرَضة/مسجَّلة عند التحميل (`classes12Init0`، `JNI_OnLoad`)، بلا رموز `Java_*` | `found` (البنية)، السلوك `unknown` |

لأن repack يحمل نسخة معدَّلة من الشيفرة الأصلية، فهو يحمل أيضًا أي شيفرة قياس أصلية لم تُنزع (`inferred`؛ أي المسابير تبقى في `com.fawhatsapp` لم يُفحص، `unknown`).

### 5.3 الميزة المحلَّلة: "Fake real-time chat" / "Modify Chat"

موصوفة بالمستوى الذي يوثّقه الـ research archive؛ لا تُعطى هنا وصفة تنفيذ.

| البند | العبارة | المستوى |
|------|-----------|------|
| سلاسل UI | "Modify Chat" (3 أسماء موارد)، "Fake real-time chat"، تحذير بعدم استخدامها في المجموعات ("you may lose your data")، وإشعار بأنها لا تعمل للمستخدمين الجدد | `found` (`strings.xml`) |
| مفتاح التفعيل | مفتاح تفضيل منطقي `sammods_rtfc`؛ عنصر قائمة لكل محادثة (تسمية عربية معناها "عكس الرسائل") يبدّله ويعيد إنشاء النشاط | `found` |
| النطاق | محادثات 1:1 فقط؛ يُتخطى عنصر القائمة لـ JIDs المجموعات | `found` |
| السطح | زران إضافيان (إرسال / "استقبال") في حاوية مركّبة فوق منطقة الكتابة، تستخدم حقل الكتابة الحقيقي | `found` |
| الآلية | يستدعي الزران نقطة إرسال native نفسها؛ والفرق الوحيد علم منطقي ساكن (`X.30h.isFCE`، فئة نواة أصلية مشوَّشة) يُضبط قبل الاستدعاء | `found` (شكل الاستدعاء) |
| الأثر | يُخزَّن النص المكتوب ويُعرض كرسالة من الطرف الآخر في السجل المحلي | `inferred` (العلم يُكتب لكن لم يوجد قارئ، §5.5) |
| الاتصال بالشبكة | لا دليل على أي منه؛ الميزة موصوفة بأنها محلية بحتة | `inferred` (غياب شيفرة شبكة في الفئات المقروءة) |
| أشباه ميتة | `SalehMods.getFakeChat(int)` (native، بلا مستدعٍ Java)، و`com.whatsapp.yo.x.rlf` (عارض سجل)، وحوار بديل `abu_saleh_fake_chat` في `abu9aleh.mas.extra.g` | `found` |

### 5.4 التعرّض للكشف وردّ فعل جهة WhatsApp

| السؤال | الجواب | المستوى |
|----------|--------|------|
| الفحص الذاتي للتوقيع | الـ repack موقَّع بشهادة مختلفة وله اسم حزمة مختلف؛ البوابة الأصلية (`X/1dT`، 2.27.2.2) تجزّئ التوقيع المثبَّت مقابل قيمة مضمَّنة، وهي قياس (telemetry) فقط في الأصلي | `inferred` (النتيجة)، البوابة `found` |
| الحزمة/مصدر التثبيت | مصدر التثبيت يقارَن بـ `com.android.vending` في الأصلي؛ والـ repack المثبَّت جانبيًا (sideload) يختلف | `inferred` |
| قائمة سماح بالوحدات المسماة (`gbwhatsapp` و`yowhatsapp` و`fmwhatsapp` و`ogwhatsapp` و`fawhatsapp` و`abu9aleh` و`AboodMods`) | لا شيء في 2.27.2.2 الأصلي consumer أو Business؛ `fawhatsapp` و`abu9aleh` و`AboodMods` و`yowhatsapp` و`youbasha` و`gbwhatsapp` و`sammods_rtfc` و`isFCE` تعيد 0 ملفات عبر smali وassets وres وmanifest | `found` (غياب، فحص ذاتي) |
| الاستدلال المخصص الوحيد | `is_whatsapp_plus_user` عبر `Class.forName("org.acra.ACRA")`؛ يسمّي عائلة GB/Plus بالتسمية، ويختبر فئة مُبلِّغ أعطال لا هوية الوحدة؛ هل يضمّن `com.fawhatsapp` الحزمة `org.acra` غير معروف | `found` (المسبار) / `unknown` (الإصابة) |
| الميزات المحلية فقط (تحرير المحادثات) | لا بصمة على السلك موثَّقة؛ ردّ فعل الشيفرة الأصلية على سجل مزوَّر محليًا لم يُدرس | `unknown` |
| صلة الحظر | قرار الخادم، معتّم في العميل (`WfacBanActivity` يعرض قيم الخادم فقط) | `found`؛ سياسة الخادم `unknown` |

### 5.5 غير المحلول في التحليل المصدري

| البند المفتوح | السبب |
|-----------|-----|
| من يقرأ علم الاتجاه وكيف يُبنى الصف المخزَّن | الفئة المالكة إحدى الفئات الـ 8 التي فشل jadx معها؛ يحتاج smali أو تحليل native |
| من يستدعي دالة إعداد الطبقة المركَّبة (overlay) | يحتاج بحث مراجع كاملًا عبر DEX |
| هل يضبط نظير `sendAMsg` native العلم بنفسه أم يمرّره إلى المسار الأصلي | لم تُفكَّك المكتبات native (Ghidra غير متصل في تلك الجلسة) |

---

## 6. شيفرة جهة WhatsApp التي تراقبها أو تتجاهلها (2.27.2.2)

المعرّفات هي 2.27.2.2 ما لم توسَم. كلها قياس/تشخيص في العميل؛ لم يوجد أي فرع يرفض التشغيل (`WA_CLIENT_MOD_DETECTION.md` §1).

| الآلية | Consumer (2.27.2.2) | Business (2.27.2.2) | هل تراقب zapo؟ | هل تراقب WAEnhancer؟ | هل تراقب FaWhatsApp؟ |
|-----------|---------------------|----------------------|----------------|-----------------------|-----------------------|
| مسبار `is_whatsapp_plus_user` (`Class.forName("org.acra.ACRA")`) | `X/OXo` (`wam_daily`)، `X/Nc7` (contact-us `nw-wap `)، `X/18P` (تقرير debug `NW-WAP-1 `)؛ معرّفات 2.26.41.6 `Cdt` و`C1Z` و`C10V` | `org.acra.ACRA` في `X/180` و`X/WKG` و`X/G06` (فحص ذاتي؛ الدور لكل ملف غير محلول) | لا | فقط إذا كانت `org.acra` على classpath (`unknown`) | فقط إذا كانت مضمَّنة (`unknown`) |
| بوابة الفحص الذاتي للتوقيع | `X/1dT` `A00(Context)J` (نافذة إصدار + SHA-1 لشهادة التوقيع)، المستدعون `X/1bL` و`X/OhJ` و`X/Of3` و`QplUploadScheduler$QPLUploadWorker`؛ 2.26.41.6 `AbstractC38241gg` | لم يُعَد حلّها | لا | لا (توقيع أصلي) | على الأرجح (أُعيد توقيعه)، `inferred`؛ لا فرع في البوابة يغيّر السلوك |
| مصدر التثبيت (`com.android.vending`) | `CHH` في 2.26.41.6؛ لم يُعَد حلّه | | لا | لا | على الأرجح (sideload)، `inferred` |
| أعلام root / المحاكي / ROM مخصص | `X/00P` (`A0H` root، `A0E` محاكي، `A0D` ROM مخصص، `A0F` أتمتة اختبار) | | لا | بصورة غير مباشرة (الجهاز المروَّت مضيف نموذجي)، `inferred` | بصورة غير مباشرة، `inferred` |
| مسبار VM/المحاكي `libwasafe.so` `WASafeSignalsPrepare` | بناء 21,608 B؛ حقل الرمز يحمل أي فحص انطلق | عائلة المكتبة نفسها | لا (لا مكتبة تعمل) | نعم، كمكتبة أصلية في العملية؛ المسابير غير مفكوكة | نعم، إذا كانت المكتبة مضمَّنة دون تغيير (`unknown`) |
| Keystore attestation / `integrity_payload` | `integrity_payload` في `JniBridge`، `X/N4x`؛ `keystore_attestation` في `X/2HN`، `X/1o7` | `JniBridge`، `X/FV6`؛ `X/2GE`، `X/1nR` | لا يعمل؛ الحذف مرئي للخادم | يعمل كأصلي | يعمل؛ هوية توقيع مختلفة قد تؤثر على attestation (`unknown`) |
| سلاسل إطار hook أو حزمة وحدة | لا شيء | لا شيء | غير منطبق | لا شيء | لا شيء |
| واجهة حظر WFAC | `WfacBanActivity` (`smali_classes10`)، المساعد `X/Hy9`، ثلاث extras `ban_violation_*` | الشكل نفسه | يعرض قيم الخادم فقط | نفسه | نفسه |

تبدّل معرّفات الفئات الملاحَظ في هذا الجدول (`X/Gsl` -> `X/EfQ`، `X/KfA` -> `X/N4x`، `X/1mY`+`X/2FB` -> `X/2HN`+`X/1o7`، `Cdt`/`X/OXo`) هو سبب حاجة hooks القائمة على الأسماء إلى محلِّل (WAEnhancer) وسبب وجوب إعادة بناء repacks لكل إصدار أساسي (`inferred`).

---

## 7. فروق أساسية

| لا تخلط بين | الحقيقة |
|----------------|------|
| عميل بروتوكول (zapo، Baileys) مقابل وحدة (WAEnhancer) مقابل repack (FaWhatsApp) | الطبقة المستبدلة مختلفة: لا شيء من التطبيق الأصلي / تعترضه بـ hook / نسخة معدَّلة منه؛ والمجموعة الملاحَظة من جهة الأصلي تختلف تبعًا لذلك (§6) |
| `is_whatsapp_plus_user` مقابل قائمة سماح للوحدات | مسبار فئة انعكاسي واحد لمكتبة مُبلِّغ أعطال؛ لا توجد قائمة بأسماء حزم الوحدات |
| تسجيل stanza بواسطة وحدة hook مقابل كسر E2E | تقرأ الوحدة stanzas بعد أن فكّ العميل تشفيرها؛ ولا يُهاجَم التشفير |
| وصف zapo للبروتوكول مقابل أدلة WhatsApp | توثيق zapo رواية طرف ثالث؛ وفُحص هنا وجود الثوابت فقط |
| غياب كشف repack مقابل كون repack غير مرئي | الشيفرة الأصلية لا تسمّي أي وحدة؛ ويظل القياس (التوقيع، مصدر التثبيت، ACRA، WASafe) موجودًا، واستخدام الخادم له `unknown` |
| الميزات المحلية فقط (تحرير المحادثات، مخازن ghost mode) مقابل سلوك السلك | ميزة fake-chat الموثَّقة بلا دليل شبكي؛ وghost mode يغيّر ما يُرسَل (الحضور)، فهو مرصود على مستوى البروتوكول من حيث المبدأ (`inferred`) |
| "غير موجود" | يعني غائبًا عن البناء المذكور في الصف (2.27.2.2 consumer وBusiness)، لا عبارة عن الخادم |

---

## 8. التدفق: ما تراه الشيفرة الأصلية لكل عنصر

```
[zapo-js process]        no stock code ──► WebSocket/TCP ──► Noise ──► stanzas
        │                                                          (self-declared UserAgent / DeviceProps,
        │                                                           no attestation stanzas)
        ▼
[WhatsApp server]  policy on protocol clients: unknown

[com.whatsapp + Xposed module]
   hooks ──► stock Java layer runs (presence, revoke, receipt, stanza tap)
   stock probes run unchanged ──► wam_daily / contact-us / debug text / WASafe token
        │   (org.acra present? unknown;  hook strings: none;  libwasafe checks: undecoded)
        ▼
[WhatsApp server]  server-side use of telemetry: unknown

[com.fawhatsapp repack]
   modified stock core + mod layers + libsaleh/libabu9aleh
   signature / package / install source differ ──► same telemetry paths, if unpatched (unknown)
   local-only features ──► no wire footprint documented
        ▼
[WhatsApp server]  ban decision (if any) arrives as ban_violation_* extras; WfacBanActivity displays it
```

---

## 9. ملاحظات / حدود

النطاق والمنهج:

- تحليل ساكن فقط. لم تُرصد حركة شبكة، ولم تُشغَّل أي وحدة، ولا شيء `tested`.
- zapo موثَّق بالتوثيق لا بشيفرته؛ وWAEnhancer بآثار على الجهاز ومسوح غياب في البناء الأصلي لا بشيفرة الوحدة؛ وFaWhatsApp بتحليل سابق واحد لـ APK واحد ليس في الـ research archive.
- تنتهي ملاحظة الـ research archive عن FaWhatsApp بدليل لإعادة إنتاج ميزة تحرير المحادثات محليًا في عميل آخر. هذا الجزء لم يُنقل عمدًا؛ يبقى هذا التقرير وصفيًا.
- نتائج الغياب على smali وassets وres وmanifest لشجرتي apktool لـ 2.27.2.2 consumer وBusiness (فحص ذاتي: حرفيات حزم الوحدات والميزات؛ research archive: قائمة المعرّفات الأوسع إضافة إلى المكتبات الـ 89 المستخرجة). غياب سلسلة لا يثبت غياب فحص، خاصة بعد أن بدأت `libwasafe.so` بفك السلاسل وقت التشغيل.
- أُعيد التحقق في هذا المرور من: غياب `fawhatsapp` و`abu9aleh` و`AboodMods` و`yowhatsapp` و`youbasha` و`gbwhatsapp` و`wppenhacer` و`waenhancer` و`sammods_rtfc` و`isFCE`؛ ووجود `org.acra.ACRA` (3 ملفات لكل بناء) و`is_whatsapp_plus_user` (ملف واحد لكل بناء) و`Noise_XX_25519_AESGCM_SHA256` (ملف واحد لكل بناء). كل ما عدا ذلك مأخوذ من الـ research archive بإصداره المذكور.

المجهولات والبنود غير المتحقق منها:

| # | البند | السبب |
|---|------|-----|
| 1 | أي إصدار upstream من `zapo-js` تصفه لقطة التوثيق (2026-08-28)، وكيف يتصرف | توثيق فقط؛ لا شيفرة ولا وقت تشغيل |
| 2 | هل تُعامَل جلسة مقترنة عبر zapo بصورة مختلفة من الخادم عن المرافقين الآخرين | غير قابل للرصد ساكنًا؛ لم يُختبر |
| 3 | ادعاءات zapo عن المخزن وAPI والترحيل | تصف مكتبة لا WhatsApp |
| 4 | ادعاءات قناة حالة التطبيق في توثيق zapo مقابل 2.27.2.2 | لم تُعاد فحصها في مرور الـ research archive |
| 5 | جدول مفاتيح الوسائط وHMAC مقابل وصف zapo | البدائيات موجودة فقط |
| 6 | هل تغيّرت رسائل proto الثمانية لتصنيف الإرسال في 2.27.2.2 | لم تُفحص مدخلات الفرق |
| 7 | إصدار WAEnhancer وأهداف hook فيه وسلوكه الخاص لمقاومة الكشف | مصدر/ثنائي الوحدة لم يُحلَّل |
| 8 | هل يشحن WAEnhancer أو أي بناء من عائلة GB الحزمة `org.acra.ACRA` (أي هل سينطلق الاستدلال الوحيد) | لم يُفحص أي بناء وحدة حي |
| 9 | هل `sender_key_bucketing_rollback.xml` من كتابة الوحدة أم الأصلي | أسماء الملف والمفاتيح ليست حرفيات في الأصلي |
| 10 | ما الذي تفحصه فحوص `libwasafe.so` العشرة والسلاسل المشفّرة الـ 39 | لم تُستعد النصوص الصريحة |
| 11 | كشف hook/وحدة من جهة native في المكتبات الـ 63 المتغيرة | بُحث عن معرّفات فقط |
| 12 | أي مسابير أصلية تبقى داخل `com.fawhatsapp` وهل يغيّر توقيعه أو مصدر تثبيته أي قرار للخادم | لم يُعَد فتح APK؛ جهة الخادم غير مرصودة |
| 13 | قارئ علم اتجاه FaWhatsApp وسلوك `sendAMsg` native | فشل فك ترجمة الفئة المالكة؛ لم تُفكَّك المكتبات native |
| 14 | هل تتفاعل الشيفرة الأصلية مع سجل رسالة مزوَّر محليًا | لم يُدرس |
| 15 | استخدام الخادم لـ `is_whatsapp_plus_user` وعدم تطابق التوقيع ومصدر التثبيت وroot وحالة WASafe كمدخلات للحظر أو الثقة | من جهة الخادم |
| 16 | معرّفات WAM 6251 / 10255 وحامل مصدر التثبيت في 2.27.2.2 | لم يُعَد حلّها |
| 17 | أدوار بناء Business لملفات `org.acra.ACRA` الثلاثة (`X/180`, `X/WKG`, `X/G06`) | فُحص الوجود، الأدوار غير محلولة |
| 18 | هل تقابل نواة FaWhatsApp المشتقة من الأصلي أي بناء أصلي محدد | علامة الإصدار اسم ملف فقط |
