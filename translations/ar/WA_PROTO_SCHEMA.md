<!-- src-sha1: 2e222e1bf32636a06f28d07e5352e7abfa66b8dc -->
# استعادة مخطط WhatsApp Protobuf — Full RE Report
**الإصدار:** 2.27.2.2 | **التاريخ:** 2026-12-31
**النطاق:** كيف يُستعاد مخطط protobuf الكامل لـ APK الخاص بـ WhatsApp على Android من فئات protobuf-lite (بنية RawMessageInfo وثوابتها، مصفوفات أسماء Object[]، مسار الاستخراج)، ونتائج 2.27.2.2 للنسخة العادية (consumer) ونسخة Business، والفرق المستقل عن الأسماء مقابل 2.26.49.6، وأبرز التغييرات حسب الموضوع، وكيفية استخدام `name_map` الخاص بـ Cobalt، وملفات `.proto` المُعاد بناؤها القابلة للتنزيل

---

## 1. نظرة عامة

يشحن WhatsApp Android كل رسالة سلكية كفئة protobuf-lite من نوع `GeneratedMessageLite`. تحمل كل فئة مخططها بنفسها في استدعاء واحد داخل `dynamicMethod()`: ‏`GeneratedMessageLite.newMessageInfo(DEFAULT_INSTANCE, "<info-string>", Object[])` (بعض الفئات تبني `new RawMessageInfo(...)` مباشرة). سلسلة info هي تدفق `RawMessageInfo` (أرقام الحقول، أنواع الأسلاك، تخطيط oneof وبتات الحضور has-bit)؛ أما `Object[]` فيحمل أسماء الحقول (`"name_"`) ومراجع الفئات لحقول enum والرسائل المتكررة وoneof وmap. تفك أداة الدماغ `Tools/proto-extractor` الاثنين معًا وتعيد بناء ملف `proto2` واحد صالح لـ protoc إضافةً إلى `schema.json` مقروء آليًا. هذا هو مصدر كل جداول حقول proto في تقارير هذا المستودع.

| Artifact | ما هو | Tier |
|---|---|---|
| `whatsapp.proto` / `schema.json` | مخرجات المستخرِج؛ أسماء أنواع الرسائل وenum هي معرّفات فئات مشوَّشة | `found` |
| `whatsapp-deobfuscated.proto` / `name_map.json` | المخطط نفسه مع إعادة تسمية جزء من الأنواع بأسماء حقيقية عبر المطابقة مع proto الخاص بـ WhatsApp-Web لدى Cobalt | `inferred` (إعادة التسمية) |
| `diff-from-<old>.md` | فرق بنيوي مستقل عن الأسماء بين بناءين | `found` (البنية)، `inferred` (القراءات) |
| التنزيلات (القسم 10) | إعادة بناء هذا المشروع الخاصة لـ 2.27.2.2، consumer وBusiness، مع ترويسة إخلاء مسؤولية | `found` / `inferred` كما أعلاه |

ما يُستعاد بدقة (`found`): رقم الحقل، اسم الحقل، نوع السلك، التسمية (optional / repeated / عضو oneof / map)، تجميع oneof، أنواع مفتاح map وقيمته، روابط فئات حقول الرسائل. ما **لا** يُستعاد: أسماء الأنواع الحقيقية (البناء مشوَّش)، معظم قيم enum (القسم 5.3)، أسماء أعضاء oneof و83 حقلًا في consumer (القسم 3.4).

2.27.2.2 في لمحة (consumer ‏`com.whatsapp`، Business ‏`com.whatsapp.w4b`، كلاهما versionCode 270200200، `found`):

| | Consumer | Business | 2.26.49.6 consumer |
|---|---|---|---|
| فئات الرسائل | **1102** | **971** | 1087 |
| تصريحات Enum | **256** | **256** | 248 |
| عناصر نائبة `fieldN` | 83 | 84 | 82 |
| الفرق مقابل البناء السابق كما صدر (متطابق / متغيّر / بلا مقابل) | 1046 / 37 / 16 | 924 / 30 / 15 | |
| الفرق نفسه بعد تطبيع map (القسم 6.2) | 1067 / 25 / 7 | 945 / 19 / 5 | |

تقارير ذات صلة: سياق المسار وخطوات الاستخراج الأخرى في [WA_RE_METHODOLOGY.md](./WA_RE_METHODOLOGY.md) القسم 6؛ وتقارير المواضيع المذكورة في القسم 7 لمعرفة وظيفة كل حقل جديد.

---

## 2. موضع المخطط في APK

### 2.1 الناقلان

| الناقل | المحتوى | الشكل في smali / Java |
|---|---|---|
| سلسلة info | التخطيط الثنائي: أرقام الحقول، بتات النوع، فهارس has-bit/oneof | `String` في Java من محارف UTF-16 تُمرَّر إلى `newMessageInfo` / `RawMessageInfo` |
| `Object[]` | أسماء الحقول مع شرطة سفلية لاحقة (`"mimetype_"`)، أسماء oneof وحاملات has-bit، مراجع الفئات (enum verifier، فئة الرسالة، حامل map-entry) | حرفية مصفوفة، أو تُبنى عبر دوال مساعدة (`X.A1b(2)` تُرجع المصفوفة؛ `X.A0v(objArr, "name_")` تملأ الخانات؛ `X.A1F("type_", verifier, objArr)` تأخذ المصفوفة كوسيط غير أول) |

الحقول المفردة من نوع رسالة **لا** تحمل مرجعًا في المصفوفة؛ فئتها تأتي من تصريح حقل Java. حقول enum تحمل مرجع `EnumVerifier` يشير هدف `forNumber` فيه إلى فئة enum. حقول map تحمل حامل `MapEntryLite(...)` يعطي نوعَي المفتاح والقيمة (قيم الرسائل تحتفظ بفئتها).

### 2.2 فئات بلا متن مفكَّك

جاءت مجلدات البحث القديمة من تشغيل jadx كامل. تشغيل jadx كامل على `base.apk` (1.5.6 و1.5.7 على حد سواء) يكتب نحو 740 فقط من نحو 1075 فئة protobuf (`found` في `NOTE.md` للدماغ لـ 2.26.49.6؛ وتعليق السكربت يقول "about 390 of about 1130"، والرقمان غير مطابقين). السبب `unknown`. الطريقة المرجعية منذ 2.26.49.6 تغذّي jadx بـ smali فئات protobuf وحدها (القسم 4).

---

## 3. فك تدفق RawMessageInfo

كل ما يلي مقروء من `Tools/proto-extractor/wa_proto_extractor.py` (`found`) وتم التحقق منه حقلًا بحقل مقابل `ClientPayload` في الدماغ.

### 3.1 القارئ

تُقرأ سلسلة info كتدفق أعداد صحيحة. المحرف الأقل من `0xD800` هو القيمة نفسها؛ والمحرف عند `0xD800` أو أعلى يبدأ استمرارًا: تُزاح البتات الـ 13 الدنيا (`& 0x1FFF`) من كل محرف 13 بتًا في كل مرة حتى يُنهي محرف أقل من `0xD800` العدد.

### 3.2 الترويسة والتخطيط لكل حقل

| الجزء | الأعداد المقروءة | المعنى |
|---|---|---|
| الترويسة | `flags`, `fieldCount` | `fieldCount == 0` ينهي التدفق (رسالة فارغة، 3 في 2.27.2.2: ‏`PUe` و`D1V` و`D1U`) |
| الترويسة، إذا كان `fieldCount > 0` | `oneofCount`, `hasBitsCount`, `minFieldNum`, `maxFieldNum`, `numEntries`, `mapCount`, `repeatedCount`, `checkInitialized` | أعداد التخطيط؛ `numEntries` هو عدد سجلات الحقول التي تلي |
| لكل حقل | `number`, `typeBits` | رقم الحقل وكلمة النوع |
| لكل حقل، شرطي | العدد الثالث | فهرس has-bit (حقل proto2 مفرد) أو فهرس oneof (عضو oneof)؛ غائب في الحقول المتكررة والمكدَّسة (packed) وmap |

ترويسات فعلية من `schema.json` لـ 2.27.2.2: ‏`Any` فيه `fieldCount 2, hasbits 1, minf 1, maxf 2, entries 2` (الحقل 1 `string`، الحقل 2 `bytes`)؛ و`EngineState` فيه `entries 2, repc 1` (الحقل 1 `Any` متكرر، الحقل 2 رسالة مفردة).

### 3.3 الثوابت (كلمة النوع)

| الثابت | القيمة | الاستخدام | Tier |
|---|---|---|---|
| قناع الترتيب | `typeBits & 0x3F` | ترتيب `FieldType` في protobuf-lite | `found` |
| علم الحضور | `typeBits & 0x1000` | يتبعه عدد ثالث (فهرس has-bit) | `found` |
| عضو oneof | `typeBits & 0xFF` ضمن **51..101** | الترتيب = القيمة − **51**؛ العدد الثالث هو فهرس oneof؛ الأعضاء يتشاركون خانة اسم oneof الخاصة بهم | `found` |
| المدى العادي | الترتيبات 0..50 (وكذلك 0..50 المعلَّمة بـ `0x80` وفق تعليق الشيفرة) | لا يقع أبدًا في 51..101، ما يُبقي اختبار oneof غير ملتبس | `found` (التعليق)؛ معنى بت `0x80` غير موثَّق، القسم 11 |

جدول الترتيب المستخدم في المستخرِج:

| الترتيب | النوع | التسمية |
|---|---|---|
| 0..17 | `double`, `float`, `int64`, `uint64`, `int32`, `fixed64`, `fixed32`, `bool`, `string`, `message`, `bytes`, `uint32`, `enum`, `sfixed32`, `sfixed64`, `sint32`, `sint64`, `group` | optional |
| 18..34 | الأنواع القياسية نفسها بالترتيب نفسه، غير مكدَّسة | repeated |
| 35..48 | الأنواع القياسية المكدَّسة (`double` .. `sint64`) | repeated |
| 49 | قائمة `group` | repeated |
| 50 | map | map |

### 3.4 الاقتران مع Object[] وقواعد التسمية

| القاعدة | التفصيل | Tier |
|---|---|---|
| الخانات الأولى | تُتخطى `oneofCount * 2 + hasBitsCount` خانة في بداية المصفوفة (حاملات اسم/حالة oneof، وأسماء حقول has-bit) | `found` |
| حقل عادي | يستهلك خانة `name_` واحدة؛ وحقول enum والرسائل المتكررة ورسائل/enum في oneof وmap تستهلك إضافةً خانة مرجع فئة واحدة | `found` |
| اسم عضو oneof | غير قابل للاسترجاع: يُسمّى `<oneofName>__<number>` (مثل `request__19` و`result__2`)؛ هذه عناصر نائبة وليست أسماء WhatsApp | `found` |
| خانة اسم مفقودة | يُسمّى `field<number>` وتحصل الفئة على `warn`: ‏82 رسالة في consumer تحذّر عند الحقل #1، وواحدة عند الحقل #2 (المجموع 83)؛ السبب: صيغة مساعدة لم يحلّها تضمين باني المصفوفة | `found` (العدد)، السبب `inferred` |
| أسماء فئات Java غير صالحة | يحتفظ jadx بأسماء مثل `1Tb` من smali الخام؛ يضيف المستخرِج بادئة `C` كي يقبلها protoc (ومن هنا معرّفات مثل `C0258DAx`) | `found` |
| enum المفتوحة | enum المفتوحة بأسلوب proto3 لا تخزّن verifier، فلا تُسترجع الفئة: الحقل يُكتب `int32 /* open enum, class not recoverable */` (132 حقلًا في consumer، 47 في Business) | `found` |
| أسماء قيم enum | أسماء القيم المتصادمة بين enum تُسبق ببادئة (قيم proto enum عامة النطاق)؛ وenum التي لم تُسترجع لها قيمة تحصل على `<id>_UNSET = 0` مُركَّب | `found` |

### 3.5 قبول التحليل

يجرّب `decode_info` استراتيجيتَي حضور بالترتيب: (أ) عدد ثالث فقط للترتيبات المفردة الأقل من 18 مع `0x1000`، (ب) عدد ثالث كلما ضُبط `0x1000`. لا يُقبل التحليل إلا إذا بلغ القارئ نهاية السلسلة، وقُرئ `numEntries` حقلًا بالضبط، وأرقام الحقول تصاعدية وضمن `[minFieldNum, maxFieldNum]`. نتيجة 2.27.2.2: **0 إخفاقات تحليل** في البناءين (`found`، ‏`parse_ok` في `schema.json`).

---

## 4. مسار الاستخراج

| الخطوة | الأمر / الأداة | التفصيل |
|---|---|---|
| 1 | `extract_from_smali.sh <apktool_dir> <out_dir> [jadx]` | اختيار ملفات smali التي تذكر `newMessageInfo` أو `RawMessageInfo` أو `EnumVerifier` أو `EnumLiteMap` أو `forNumber`، مع استبعاد `com/google` و`org` و`androidx` و`kotlin` |
| 2 | السكربت نفسه | إضافة الفئات المساعدة التي تملأ مصفوفات `Object[]` (أهداف `invoke-static` التي تُرجع `Object[]` أو تأخذ `[Ljava/lang/Object;`) |
| 3 | `jadx -j 2` (`-Xmx4g`) على تلك الملفات فقط | المخرجات في `<out>/jadx/sources` |
| 4 | `wa_proto_extractor.py` | يكتب `whatsapp.proto` و`schema.json` |
| 5 | `deobfuscate.py <schema.json> reference/cobalt-web-whatsapp.proto <out> <sources>` | يكتب `name_map.json` و`whatsapp-deobfuscated.proto` |
| 6 | `protoc --descriptor_set_out=/dev/null` | فحص الصلاحية (`protoc OK` لمخرجَي 2.27.2.2، وأُعيد تشغيله على التنزيلات في القسم 10) |
| 7 | `diff_versions.py OLD_schema.json NEW_schema.json OUT.md OLD NEW` | فرق بنيوي، القسم 6 |

مزالق وُجدت في 2.26.49.6 وبقيت كقواعد (`NOTE.md` للدماغ، `found`):

| العَرَض | السبب | الحل |
|---|---|---|
| أسماء الحقول منزاحة عن الأرقام (الحقل 2 في AudioMessage سُمّي `seconds`) | الفئات المساعدة غائبة عن مدخلات jadx | تضمين smali المساعد (الخطوة 2) |
| حقول enum تفقد فئتها (15 enum بدل 248) | اسم مستعار محلي للـ verifier (`Internal.EnumVerifier v = X.A00;`) لم يُضمَّن | تضمين الاسم المستعار في المستخرِج |
| غياب `HandshakeMessage` و`ClientHello` و`ServerHello` و`ClientFinish` و`ClientPayload` و`UserAgent` و`DevicePairingRegistrationData` وغيرها | تلك الفئات تستدعي `new RawMessageInfo(...)` مباشرة | يجب أن تكون `RawMessageInfo` ضمن الاختيار |
| `protoc` يرفض معرّفًا | اسم الفئة يبدأ برقم | بادئة `C` (القسم 3.4) |
| الأعداد والفروق المعتمدة على الأسماء لـ 2.26.47.6 / 2.26.48.10 وما قبلها ليست دليلًا | تشغيلات jadx الكاملة ناقصة وقد تنزاح أسماؤها | استخدام الفرق المستقل عن الأسماء؛ وإعادة الاستخراج عبر مسار smali |

إعادة تحقق مقابل أشجار 2.27.2.2 (هذا التقرير، `found`): عدد ملفات smali خارج حزم المكتبات التي تذكر `newMessageInfo` أو `RawMessageInfo` هو **1102** (consumer) و**971** (Business)، مساويًا لعدد الرسائل المستخرَجة. مواضع `new-instance ... RawMessageInfo` المباشرة: 4 (consumer) و8 (Business)، مقابل 12 فئة ببانٍ مباشر سُمّيت لـ 2.26.49.6؛ غير مطابقة (القسم 11).

---

## 5. نتائج 2.27.2.2

### 5.1 الأعداد

محسوبة من ملفات `schema.json` و`.proto` في `Tools/proto-extractor/research/` (`found`):

| المقياس | Consumer 2.27.2.2 | Business 2.27.2.2 | Consumer 2.26.49.6 |
|---|---|---|---|
| فئات الرسائل | 1102 | 971 | 1087 |
| فئات فيها حقل واحد على الأقل | 1099 | 969 | 1084 |
| الحقول | 5255 | 4728 | 5156 |
| optional / repeated / عضو oneof / map | 4722 / 344 / 165 / 24 | 4235 / 317 / 152 / 24 | 4631 / 338 / 163 / 24 |
| رسائل تحوي oneof | 45 | غير محسوب | غير محسوب |
| أكبر فئة | `C0260DAz`، ‏119 حقلًا (حاوية `Message` العليا، انظر 5.4) | `C0175CTq`، ‏119 حقلًا | غير محسوب |
| تصريحات Enum | 256 | 256 | 248 |
| حقول من نوع enum (بفئة / مفتوحة) | 432 (300 / 132) | 346 (299 / 47) | غير محسوب |
| إخفاقات التحليل | 0 | 0 | 0 |
| حجم `.proto` (الملف منزوع التشويش) | 9,899 سطرًا | 8,968 سطرًا | غير محسوب |

أحجام بناءات سابقة للسياق (README الدماغ، `found`): ‏2.26.36.1 فيه 1035 رسالة / 4778 حقلًا، و2.26.38.10 فيه 1052 / 4864؛ كلاهما من تشغيلات jadx كاملة وناقصان بحسب استنتاج القسم 2.2.

### 5.2 Consumer مقابل Business

| الاستنتاج | القيمة | Tier |
|---|---|---|
| فئات رسائل في consumer فقط (فرق العدد) | 131 | `found` |
| فئات consumer التي لا يظهر توقيعها البنيوي (رقم الحقل، النوع، التسمية) في أي فئة Business | 61 | `found` (إعادة تشغيل ذاتية) |
| فئات Business بلا مقابل في consumer | 3 | `found` (إعادة تشغيل ذاتية) |
| محتوى الـ 61 | تقريبًا كلها عنقود واحد: بروتوكول مضيف الأجهزة القابلة للارتداء / النظارات الذكية (حالة محرك المكالمات، التحكم بالكاميرا والأفاتار الترميزي، سجلات الخيوط / الرسائل / جهات الاتصال / نقل الملفات، حالة الجهاز والبطارية)؛ أمثلة `Call` و`CallIntent` و`CameraHardware` و`D91` (المكالمات، قوائم التحقق، حالات الانتظار) و`DAD` (مفصلة النظارة، التثبيت، الحرارة) و`PWM` و`PW4` و`PXM` و`PX5` و`PX1` | `found` (أسماء الحقول)؛ الدور `inferred` |
| الثلاث الخاصة بـ Business | `F12` (`nonce`, `serverSignedData`, `supportedOnboardingSurface`, `loggingContext`, `providerContext`)، `P1w` (`tasksPicked`, `tasks`, `entries`, `cardCollapsed`)، `P20` (`task`, `state`, `completedAt`, `completionSeenAt`, `hiddenAt`)؛ أشكال مزوّد onboarding وقائمة مهام | `found` (الحقول)؛ الدور `inferred` |

يتوافق عنقود الأجهزة القابلة للارتداء الخاص بـ consumer مع ملاحظة محرك المكالمات Hera في [WA_CALL_SIGNALING.md](./WA_CALL_SIGNALING.md) ومع الإقران المربوط/الطرفي في [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md).

### 5.3 قيم enum في معظمها غير مُسترجَعة

| الحقيقة (2.27.2.2) | Consumer | Business | Tier |
|---|---|---|---|
| تصريحات enum في `.proto` المولَّد | 256 | 256 | `found` |
| تصريحات هي مجرد بديل مُركَّب `<id>_UNSET = 0` | 240 | 241 | `found` |
| تصريحات بقيم حقيقية | 16 (389 قيمة في الملف) | 15 | `found` |
| الشيء نفسه في 2.26.49.6 | 15 بقيم، و233 بديلًا من 248 | | `found` |

لذلك فإن أرقام "256 enum محلولة" في `NOTE.md` للدماغ تعدّ **تصريحات وروابط** enum، لا enum ذات قيم. مثال عملي: الحقل 4 في `C0170D7k` (‏`CompanionEphemeralIdentity`، الإقران) من نوع `enum Q32` ويعرض proto القيمة `Q32_UNSET = 0`؛ وsmali الخاص بـ `X/Q32` يحمل اسم الثابت `XWING`، وتسجّل [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) القيمة `XWING = 1`. للحصول على قيم enum بديلة، اقرأ فئة enum في smali من apktool (سلاسل الثوابت إضافةً إلى وسيطات الترتيب/القيمة في الباني). يتوافق سبب البدائل مع ملاحظة اقتران المفكِّك في README الدماغ (يعرض jadx 1.5.6 enum الخاصة بـ protobuf كمُهيِّئات `new Enum("NAME", ord, number)` لا يقرؤها محلل `NAME(value)` / `forNumber` في المستخرِج)، لكنني لم أعد التحقق من هذه الآلية هنا: `inferred`.

تتضمن enum الـ 16 ذات القيم في ملف consumer القيمَ `ConnectType` (‏`CELLULAR_UNKNOWN = 0` و`WIFI_UNKNOWN = 1` و`CELLULAR_EDGE = 100` وهكذا).

### 5.4 أي الفئات تحمل أسماء حقيقية

لا يعيد `deobfuscate.py` تسمية إلا الفئات التي يستطيع مطابقتها مع proto الخاص بـ WhatsApp-Web لدى Cobalt، وليست أي من الحاويات الكبيرة في جانب Android بينها:

| الفئة (2.27.2.2) | الدور | في `name_map`؟ |
|---|---|---|
| `C0260DAz` (119 حقلًا) | `Message` العليا | لا |
| `PXV` (96 حقلًا) | `SyncActionValue` (مزامنة الحالة app-state، [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md)) | لا |
| `C0241DAd` (66 حقلًا) | `Conversation` ([WA_GROUP_HISTORY.md](./WA_GROUP_HISTORY.md)) | لا |
| `C0258DAx` | `MessageContextInfo` ([WA_MESSAGE_SECRETS.md](./WA_MESSAGE_SECRETS.md)) | لا |
| `C0257DAw` (45 حقلًا) | `BotMetadata` ([WA_META_AI.md](./WA_META_AI.md)) | لا |
| `C1lg`, `C28Z` | Noise ‏`ClientHello`، تفاصيل سلسلة الشهادات ([WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md)) | لا |

الأدوار في العمود الأوسط مأخوذة من تقارير المواضيع (تحديد بمجموعة الحقول ومواضع الاستدعاء، و`inferred` حيث تقول تلك التقارير ذلك)، وليس من `name_map.json`.

---

## 6. الفرق بين البناءات

### 6.1 الطريقة

يحدّد `diff_versions.py` الفئة بمجموعة `(رقم الحقل، النوع المطبَّع، التسمية)`. يُطبَّع النوع بالعبارة `re.sub(r'^(msg|enum):.*', r'\1', type)`، فتفقد مراجع الرسائل وenum معرّف فئتها (الدوّار). ترتيب المطابقة لكل فئة جديدة: مجموعة متطابقة؛ وإلا الفئة القديمة ذات أعلى تشابه Jaccard إن بلغ 0.6 على الأقل ("changed")؛ وإلا بلا مقابل. الأسماء لا تثبت شيئًا لأن معرّفات الفئات تدور لكل بناء. الدليل `found` (ساكن)، ولا يكون `tested` أبدًا.

### 6.2 أثر حاملات map

التطبيع **لا** يشمل حقول map: نوع حقل map هو `map:<holder class id>`، ويدور معرّف الحامل كأي معرّف آخر (مثال: `configOverrides` هو `map:Ptf` في `POb` في 2.26.49.6 و`map:QGR` في `PY5` في 2.27.2.2، بأرقام حقول وأسماء وأنواع متطابقة). لذلك تسقط أي فئة فيها حقل map من "متطابق". أعدت تشغيل الخوارزمية نفسها مع إضافة `map` إلى الأنواع المطبَّعة (فحص ذاتي على ملفات `schema.json` للدماغ، `found`):

| | Consumer كما صدر | Consumer بعد تطبيع map | Business كما صدر | Business بعد تطبيع map |
|---|---|---|---|---|
| متطابق | 1046 | **1067** | 924 | **945** |
| متغيّر (تشابه >= 0.6) | 37 | **25** | 30 | **19** |
| بلا مقابل (جديد أو متغيّر بشدة) | 16 | **7** | 15 | **5** |
| فئات قديمة بلا شريك | 12 | 2 | 11 | 1 |

12 من صفوف "changed" الـ 37 و9 من صفوف "unmatched" الـ 16 هي أثر حاملات map (كلها `configOverrides` و`messageKeys` و`parameters` و`subfield` و`localSettings` و`threads`/`guestThreads` و`extraFields` و`valueToCode` و`clientSecretMap` وما شابهها). يصيغ `NOTE.md` للدماغ ذلك على أنه تغيّر في نوع مفتاح/قيمة map ضمن تطبيع المستخرِج؛ أما السبب الظاهر في `diff_versions.py` فهو معرّف فئة الحامل. تذكر [WA_META_AI.md](./WA_META_AI.md) سلفًا أن إضافات `configOverrides` أثر للمستخرِج.

من صفوف "changed" الـ 25 المتبقية، 23 تضيف حقولًا (القسم 7). اثنان (`D6Y` و`D7G`) لا يضيفان شيئًا: فئتان من 3 حقول توقيعهما مجموعة جزئية من فئة قديمة غير ذات صلة من 4 حقول (تشابه 0.75)، فصف "changed" صدفة وليس حقلًا محذوفًا.

### 6.3 ما لا يراه الفرق

| النقطة العمياء | الأثر |
|---|---|
| إعادة تسمية حقل مع بقاء الرقم والنوع | يُبلَّغ كمتطابق |
| تغيّر النوع ضمن الصنف (`int32` إلى `int64`، فئة enum إلى أخرى) | يُبلَّغ كمتطابق |
| تغيّر قيم enum | لا تفرقه هذه الأداة؛ وتوجد قيم في 16 enum فقط أصلًا (5.3) |
| استبدال فئة رسالة بفئة أخرى بالشكل نفسه | يُبلَّغ كمتطابق |
| حقول محذوفة في فئة مطابَقة | تُدرج في عمود "removed" فقط عندما تبقى الفئة مطابِقة عند 0.6 أو أكثر |

---

## 7. أبرز التغييرات حسب الموضوع (2.26.49.6 إلى 2.27.2.2)

معرّفات consumer أولًا، ونظير Business بين قوسين حيث يعطيه الفرق. المعرّفات هي معرّفات 2.27.2.2 وتدور. أرقام الحقول وأسماؤها وأنواعها `found`؛ والغرض `inferred` ما لم يقل التقرير المرتبط غير ذلك. معرّفات الرسائل المشوَّشة أدناه لا تحمل اسمًا حقيقيًا في `name_map` ما لم يُذكر خلاف ذلك.

| الموضوع | معرّف الفئة (Business) | التغيير | التقرير |
|---|---|---|---|
| مزامنة app-state | `PXV` (`C0375F1n`)، ‏`SyncActionValue` | حقول جديدة **103** `teeClusterAssignmentAction` (`PWE`)، **104** `channelsFolderChatPreferenceAction`، **105** `labelScheduleAction` (`D9D`) | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md), [WA_CHANNELS_NEWSLETTERS.md](./WA_CHANNELS_NEWSLETTERS.md) |
| طبقة TEE cluster | `PWE` (`a28`) | الحقل **3** `tier` (string) | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) |
| جدولة التسمية | `D9D` (`F1J`)، بلا مقابل أي جديد | 6 حقول: `notificationScheduleEnabled` 1 و`windows` 2 (‏`D7G`: ‏`days` و`startMinutes` و`endMinutes`) و`muteOutside` 3 و`hideOutside` 4 و`unmutedUntilMs` 5 و`unhiddenUntilMs` 6 | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) |
| ترحيل القنوات | `C0171D7l` (`C0354F0s`) | الحقل **4** `channelsFolder` (bool) | [WA_CHANNELS_NEWSLETTERS.md](./WA_CHANNELS_NEWSLETTERS.md) |
| الإقران، ما بعد الكم | `C0170D7k` (`C0351F0p`) هوية الرفيق | الحقل **4** `offeredSuite` (enum ‏`Q32`، القيمة `XWING`) | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| الإقران، ما بعد الكم | `PWQ` (`C0352F0q`) الهوية الأساسية | الحقل **4** `handoffSkip` (bool) | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| الإقران، ما بعد الكم | `D6Y` الرسالة الأولى؛ ‏`C0400PVd` (`Ui9`) بلا مقابل | `D6Y`: ‏`companionEphemeralIdentity` 1 و`commitment` 2 و`shortcakeMessage1` 3؛ ‏`C0400PVd`: الحقلان **16** `primaryEphemeralIdentity` و**17** `shortcakeMessage2` (bytes)، لا تشير إليهما أي فئة مخطط أخرى | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| مصافحة Noise | `C1lg` (`C1l6`) ‏`ClientHello` | الحقل **12** `serverAuthProfile` (enum) | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) |
| سلسلة شهادات Noise | `C28Z` (`C27j`) | الحقلان **6** `altKey` (bytes) و**8** `certificateProfile` (enum، 7 قيم بأسماء `ML_KEM_512` / `ML_DSA_44` / `ML_DSA_65`، القيم مُسترجَعة) | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) |
| Meta AI / bot | `C0257DAw` (`C0172CTn`) ‏`BotMetadata` | الحقول **46** `responsePartMetadata` و**47** `promptTemplateMetadata` و**48** `streamPhase` (enum) | [WA_META_AI.md](./WA_META_AI.md) |
| Meta AI / bot | `D83` (`CRV`)، يُبلَغ عبر `C0259DAy` الحقل 20 `requestWelcomeMessageMetadata` | الحقل **4** `activationVariant` (uint32) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / طلب المعالجة الخاصة | `C0477PYc` (`C0461Ujp`) طلب دردشة TEE | الحقل **20** `agentStateRootKey` (bytes) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / استجابة المعالجة الخاصة | `C0479PYe` (`C0463Ujr`) بيانات الاستجابة المشتركة الوصفية | الحقلان **9** `admissionRefusalReason` و**10** `agentStateRootStatus` (enums) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / المعالجة الخاصة | `C0488PYn` (`C0471Ujz`) | الحقل **22** `senderDeviceId` (uint32) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / المعالجة الخاصة | `PYU` (`C0453Ujh`)، عضو الطلب 19 في المغلّف `C0489PYo` | نما من 3 حقول (`userJid` و`labyrinthReadBundle` و`userRootKey`، قديمًا `SaG`) إلى 6: الجديدة **4** `identityToken` و**5** `agentStateRootEnrollment` و**7** `indexStatus` | غير مغطى في مكان آخر؛ أسماء الحقول فقط |
| TEE / المعالجة الخاصة | `C0557Xvz` (`a31`)، يُشار إليه بـ `indexStatus` من `PY4` | حالة فهرس من 20 حقلًا: ‏`status` enum و`nowMs` و`indexExists` و`indexStartedMs` و`messagesIndexed` و`newestMessageMs` و`oldestMessageMs` و`chatsTotal` و`chatsComplete` و`chatsAtOldest` و`chatsBackfilling` و`chatsNotStarted` و`chatsStopped` و`chatsWithGap` و... (نسخة Business تسمّي الحقل 1 `field1`) | غير مغطى في مكان آخر؛ أسماء الحقول فقط |
| الرسائل / السجل | `C0241DAd` (`C0374F1m`) ‏`Conversation` | الحقل **70** `unreadReplyToMyMessageCount` (uint32) | [WA_GROUP_HISTORY.md](./WA_GROUP_HISTORY.md) |
| الرسائل | `PXT` (`C0440Uiu`) سجل رسالة من 36 حقلًا | الحقول **35** `albumId` (bytes) و**36** `albumIndex` و**37** `albumCount` (uint32) | غير مغطى في مكان آخر |
| الحالة المجدولة | `V7E` (`KOL`)، بلا مقابل أي جديد | 7 حقول (`content` هو حاوية `Message`، ‏`audience` و`recipientLid` و`payloadVersion` و`statusMentions` و`pairedContent` و`linkPreviewFavicon`)؛ حمولة محلية على القرص لمنشورات الحالة المجدولة، وليست حمولة stanza | [WA_MESSAGE_STANZA_EXTENSIONS.md](./WA_MESSAGE_STANZA_EXTENSIONS.md) |
| ردود الطرفية المربوطة | `PXH` (`C0480a2i`) | الحقل **12** `phoneOffline` (bool) | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| مضيف الأجهزة القابلة للارتداء (consumer فقط) | `Call` و`DAM` و`DAB` و`D6I` و`D9N` | ‏`Call` **19** / **20** و`DAM` **16** / **17** ‏`hfpGatewayMac` / `hfpCompanionMac` (bytes)؛ ‏`DAB` **14** `calleeIdType` (enum)؛ ‏`D6I` **3** `predefinedCallId`؛ ‏`D9N` **7** `hostRestoresCamera` | [WA_CALL_SIGNALING.md](./WA_CALL_SIGNALING.md) |
| مضيف الجهاز القابل للارتداء / الطرفي | `PWM` بلا مقابل؛ ‏`PW4`؛ ‏`C0448PWz` (`C0429Uij`)؛ ‏`C0415PVs` بلا مقابل | `PWM`: ‏`contacts` و`hasMore` و`appliedSortOrder` و`contactIdFormat`؛ ‏`PW4` الحقل **3** `sortOrder` (enum)؛ ‏`C0448PWz` الحقل **7** `isGroup`؛ ‏`C0415PVs`: ‏`threadId`، ونتيجة oneof (‏`PXL` أو enum) | غير مغطى في مكان آخر |
| التعايش / تحرير الوكيل | `C28Y` (`C27i`) | الحقل **6** `sentByAgentPairingId` (string) | غير مغطى في مكان آخر |
| إضافات enum (مجموعات القيم) | `AssociationType` من 25 قيمة (`C1Dg`) | + `AVIF_IMAGE_DUAL_UPLOAD = 26` | غير مغطى في مكان آخر |
| إضافات enum (مجموعات القيم) | enum المنصة من 45 قيمة (`C1bP`، بشكل `PlatformType` للرفيق) | + `WAIL_ALEXA = 42` و`WAIL_WAI = 43` و`WAIL_WINDOWS = 44` | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| إضافات enum (مجموعات القيم) | `C1lo` من 7 قيم (ملف الشهادة) | `CERTIFICATE_PROFILE_UNSPECIFIED`, `XED25519_X25519`, `P_384_X25519_ML_KEM_512`, `RSA_3072_X25519_ML_KEM_512`, `XED25519_ML_DSA_44_X25519_ML_KEM_512`, `XED25519_ML_DSA_65_X25519_ML_KEM_512`, `XED25519_X25519_ML_KEM_512`؛ لا مقابل بقيم في 2.26.49.6 | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) |

صفوف enum مأخوذة من مقارنتي الخاصة لمجموعات أسماء القيم في enum الـ 16 ذات القيم (Jaccard ‏0.96 و0.93 و0.00 مقابل أفضل enum قديمة)؛ وكل تغييرات enum الأخرى غير مرئية (5.3). يُظهر Business تغييرات غير map نفسها في الفئات التي أُعطي لها معرّف Business؛ والصفوف بلا معرّف (`Call` و`DAM` و`DAB` و`D6I` و`D9N` و`PWM` و`PW4` و`C0415PVs`) ليس لها نظير Business متغيّر، بما يطابق كتلة الأجهزة القابلة للارتداء الخاصة بـ consumer في القسم 5.2 (لـ `D6Y` و`D7G` نظيران في Business يدرجهما الفرق دون إقران بالاسم، ولم يُسندا هنا).

---

## 8. استخدام name_map.json

### 8.1 البنية

يحتوي `name_map.json` على ثلاثة مفاتيح: `message_map` (‏`{obfuscatedId: realName}`) و`enum_map` (الشيء نفسه لـ enum) و`detail` (‏`{obfuscatedId: {real, qualified, method}}`). المفتاح هو أي معرّف يعرضه المستخرِج، بما فيه المعرّفات التي تركها jadx مقروءة (`EngineState` و`Device` و`Call`).

| إحصاء (2.27.2.2) | Consumer | Business |
|---|---|---|
| مدخلات الرسائل / الأسماء الحقيقية المتمايزة | 459 / 399 | 449 / 398 |
| مدخلات enum / الأسماء الحقيقية المتمايزة | 150 / 139 | 150 / 139 |
| طريقة المطابقة (الرسائل) `field-names` / `structural` / `combined` | 349 / 102 / 8 | 349 / 92 / 8 |
| أسماء حقيقية مُسنَدة لأكثر من فئة (أسماء / فئات) | 38 / 98 | 35 / 86 |
| الحقول في فئات الرسائل المُعيَّنة | 1583 من 5255 (30%) | 1559 من 4728 (33%) |

معنى الطرق (README الدماغ): ‏`field-names` مطابقة توقيع أسماء الحقول تمامًا مع proto ذي الأسماء الحقيقية لدى Cobalt؛ و`combined` يضيف البصمة البنيوية؛ و`structural` هو `(number, type category, label)` فقط (للرسائل) أو Jaccard لأسماء القيم بحد أدنى 0.6 (لـ enum).

### 8.2 وصفات

```bash
# real name of an obfuscated message id
jq -r '.message_map["C0170D7k"]' Tools/proto-extractor/research/2.27.2.2/name_map.json
# how it was matched
jq '.detail["PWR"]' .../name_map.json
# every id that claims a given real name (check for ambiguity)
jq -r '.message_map | to_entries[] | select(.value=="ADVSignedDeviceIdentity") | .key' .../name_map.json
```

حلّ معرّفًا في بناء جديد بالشكل لا بالاسم: خذ مجموعة الحقول `(number, name, type kind)` للفئة القديمة من `schema.json` القديم وابحث في `schema.json` الجديد عن الفئة ذات المجموعة نفسها؛ ويفعل `diff_versions.py` ذلك بالضبط على نطاق واسع. أسماء الفئات لا تنتقل أبدًا.

### 8.3 مزالق

| المزلق | الدليل | القاعدة |
|---|---|---|
| اسم حقيقي واحد على عدة فئات | `URLMetadata` على 7 فئات consumer (كلها بحقل واحد، معظمها `structural`)؛ ‏`ADVSignedDeviceIdentity` على 4 (`PWR` و`PWO` و`XvX` و`PWF`)؛ ‏`MusicUserIdAction` على `C0411PVo` و`V7C` و`C0469PXu` (مجموعات حقول `musicUserId/musicUserIdMap` و`featureName/valueToCode` و`name/extraFields`، أدوار مختلفة بوضوح) | فئة واحدة على الأكثر لكل اسم حقيقي هي الصحيحة. عامل الأسماء على الفئات الصغيرة جدًا كـ `unknown`، لا كمطابقة، ما لم تكن `method` هي `field-names` وللفئة عدة أسماء مميِّزة |
| مطابقة بنيوية زائفة | `EngineState` يُعيَّن إلى `UnCountedAssociatedMessageListWithMessageBytes` رغم أن jadx أبقى الاسم المقروء `EngineState` | فضّل اسم الفئة المقروء عندما أبقاه المستخرِج |
| عمر Cobalt | المرجع هو proto WhatsApp-Web مضمَّن من Cobalt (MIT)؛ يحمل Android نحو 40% رسائل داخلية أكثر من Web (README، 2.26.36.1)، وأكبر حاويات Android غير مُعيَّنة (5.4) | الاسم المفقود يعني "ليس في المرجع" لا "غير موجود" |
| الأسماء ليست إصدارات | الأسماء الحقيقية مستقرة عبر البناءات، أما المعرّفات فلا | اذكر المعرّفات مع وسم إصدارها، ولا تذكر معرّفًا قديمًا كحالي |

---

## 9. إعادة الإنتاج وإعادة التحقق

| المهمة | الطريقة |
|---|---|
| إعادة استخراج بناء | `extract_from_smali.sh <apktool_dir> <out_dir> [jadx]` (يحتاج `jadx` و`protoc`)؛ مدخلات 2.27.2.2: ‏`WA-APK-BETA/2.27.2.2/apktool-base` و`2.27.2.2-business/apktool-base` |
| مقارنة بناءين | `python3 diff_versions.py OLD/schema.json NEW/schema.json out.md OLD NEW`؛ أضف `map` إلى regex التطبيع لإصلاح حامل map (6.2) |
| فحص عدد الفئات | `grep -rlE 'newMessageInfo\|RawMessageInfo' <apktool_dir> --include=*.smali` مع استبعاد مسارات المكتبات (5.4 من هذا التقرير: ‏1102 و971) |
| قراءة قيم enum | افتح smali الخاص بـ enum المسمّاة في `enum:<id>` للحقل واقرأ سلاسل الثوابت والترتيبات (5.3) |
| التحقق | `protoc --proto_path=<dir> --descriptor_set_out=/dev/null <file>` |

مجلدات بحث الدماغ لـ 2.27.2.2 هي `Tools/proto-extractor/research/2.27.2.2/` (consumer) و`.../2.27.2.2-business/` (Business). ‏`NOTE.md` و`diff-from-2.26.49.6.md` في مجلد consumer، و`diff-from-2.26.49.5-business.md` في مجلد Business. المجلدات حتى 2.26.48.10 جاءت من تشغيلات jadx كاملة وهي ناقصة (2.2).

---

## 10. التنزيلات

كلا الملفين إعادة بناء خاصة بهذا المشروع، **وليسا ملفات Meta ولا مخططًا رسميًا**. يبدأ كل منهما بتعليق ترويسة يقول ذلك. وهما `whatsapp-deobfuscated.proto` للدماغ لـ 2.27.2.2 مع إضافة تلك الترويسة في أوله؛ ويقبلهما `protoc` كليهما.

| الملف | البناء | الرسائل / enum | الأسطر |
|---|---|---|---|
| [whatsapp-2.27.2.2.proto](/downloads/proto/whatsapp-2.27.2.2.proto) | consumer ‏`com.whatsapp` | 1102 / 256 | 9,910 |
| [whatsapp-2.27.2.2-business.proto](/downloads/proto/whatsapp-2.27.2.2-business.proto) | Business ‏`com.whatsapp.w4b` | 971 / 256 | 8,979 |

ما يُتوقع عند قراءتهما:

| البند | قاعدة القراءة |
|---|---|
| معرّفات أنواع مثل `C0260DAz` | معرّفات فئات 2.27.2.2 المشوَّشة، صالحة لهذا البناء فقط |
| الأنواع المُعاد تسميتها | `inferred` (القسم 8)؛ تحقق من التكرارات |
| أسماء `fieldN` و`<group>__<number>` | عناصر نائبة وليست أسماء WhatsApp (3.4) |
| enum من نوع `<id>_UNSET = 0` | بدائل بلا قيم (5.3) |
| `int32 /* open enum */` | enum مفتوحة، الفئة مجهولة (3.4) |
| `syntax = "proto2"` | الحضور والتسميات كما قُرئت من البناء |

---

## 11. ملاحظات / حدود

كل التحليل ساكن (smali من apktool، وjadx على smali مختار، ومخرجات مستخرِج الدماغ). لم يُختبر شيء مقابل خادم حي، ولم تُعترَض أي حركة مرور، وليس أي حقل في هذا التقرير `tested`؛ أما هل يقرأ العميل حقلًا جديدًا ما أو يكتبه فخارج هذه الصفحة ويُذكر، حيث يُعرف، في تقارير المواضيع المرتبطة.

لم يُعَد التحقق منه هنا: الاستخراج نفسه (لم أعد تشغيل `extract_from_smali.sh`)؛ أعدت عدّ الفئات والحقول والتسميات وenum وإحصاءات name-map من ملفات مخرجات الدماغ، وأعدت grep لأعداد فئات smali (5.4)، وأعدت تشغيل خوارزمية الفرق مع تطبيع map (6.2)، وأعدت حساب مقارنات مجموعات قيم enum وconsumer مقابل Business.

| # | البند المجهول أو غير المتحقق منه | Tier |
|---|---|---|
| 1 | لماذا يُسقط تشغيل jadx الكامل نحو 390 من نحو 1075 فئة protobuf (ولماذا يقول تعليق السكربت نحو 1130) | `unknown` |
| 2 | آلية بدائل enum الخالية من القيم البالغة 240؛ تفسير عرض jadx لـ enum مأخوذ من README الدماغ ولم يُعَد التحقق منه | `inferred` |
| 3 | فئات enum الفعلية لحقول enum المفتوحة الـ 132 في consumer / 47 في Business | `unknown` |
| 4 | الأسماء الحقيقية لخانات `fieldN` الـ 83 / 84 ولكل أعضاء oneof (`<group>__<number>`) | `unknown` |
| 5 | أي فئة تملك اسمًا حقيقيًا يعطيه `name_map` لعدة فئات (38 اسمًا في consumer) | `unknown` |
| 6 | الأسماء الحقيقية للحاويات الكبيرة غير المُعيَّنة (`C0260DAz` و`PXV` و`C0241DAd` و`C0258DAx` و`C0257DAw`): مأخوذة من تقارير المواضيع لا من `name_map` | `inferred` |
| 7 | عمر proto المرجعي المضمَّن من Cobalt | `unknown` |
| 8 | لم تُفحص الفئتان القديمتان في consumer والفئة القديمة الواحدة في Business اللواتي بقين بلا شريك في الفرق بعد تطبيع map | `unknown` |
| 9 | بُناة `RawMessageInfo` المباشرون: وُجد 4 و8 مواضع، و12 فئة سُمّيت لـ 2.26.49.6؛ غير مطابقة | `unknown` |
| 10 | معنى بت `0x80` وأعلام كلمة النوع الأخرى التي يتجاهلها المستخرِج (يُفكّ `0x3F` و`0x1000` ومدى oneof ‏51..101 فقط) | `unknown` |
| 11 | غرض الفئات التي بلا مقابل أو الجديدة `PYU` و`C0557Xvz` و`PWM` و`C0415PVs` و`C0400PVd` وحقول album في `PXT` ومعرّف إقران الوكيل في `C28Y` (أسماء الحقول `found`، والأدوار مستنتجة أو مفتوحة) | `inferred` / `unknown` |
| 12 | هل `D6Y` جديدة أم أُعيدت هيكلتها: لا توجد فئة في 2.26.49.6 بهذا الشكل، والشكل القديم غير معروف | `unknown` |
| 13 | إعادة تسمية الحقول، وتغيّر الأنواع ضمن الصنف نفسه، وتغيّر قيم enum بين البناءات (غير مرئية للفرق، 6.3) | `unknown` |
| 14 | مجلدات البحث 2.26.38.10 إلى 2.26.48.10: هل ستتغير لو أُعيد استخراجها عبر مسار smali؛ لا APK قديمة ولا تفكيكات محلية | `unknown` |
| 15 | تغييرات خاصة بـ Business تتجاوز فئات Business الثلاث الحصرية (5.2): يُظهر فرق Business تغييرات غير map نفسها كما في consumer، ولم تُفحص الاختلافات الأخرى | `unknown` |

قواعد الإصدار: الأعداد والتغييرات هي 2.27.2.2 مقابل 2.26.49.6 (consumer) و2.26.49.5 (Business)؛ المعرّفات المشوَّشة في القسم 7 هي معرّفات 2.27.2.2، والمعرّفات "القديمة" في ملفات فرق الدماغ هي معرّفات 2.26.49.6 / 2.26.49.5. ‏`Q32` و`XWING` هما enum الإقران المتحقق منه تبادليًا في [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) عند 2.27.2.2.
