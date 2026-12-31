<!-- src-sha1: fa2d985bfc158445597322c2a44286475f2fcaab -->
# WhatsApp شفافية الكود (Code Transparency) — Full RE Report
**الإصدار:** 2.27.2.2 | **التاريخ:** 2026-12-31
**النطاق:** ملفات JWT لشفافية الكود في APK (`fb_code_transparency_signed.jwt`، `code_transparency_signed.jwt`): الصيغة، شهادة التوقيع، محتويات manifest لكل إصدار، التحقق المحلي، الاستخدام داخل التطبيق؛ والمُتحقِّق الأصلي (native) غير المرتبط بها لشفافية القطع الأثرية `libtransparency.so` (ملفات Ed25519 التعريفية، تخطيط protobuf، رموز النتائج)

---

## 1. نظرة عامة

يشير "Transparency" إلى آليتين **غير مرتبطتين** في APK واتساب لأندرويد. لا تدمجهما.

| | شفافية كود الحزمة (Bundle) | شفافية القطع الأثرية الأصلية (Native) |
|---|---|---|
| ماذا | ملفا JWT موقَّعان يسردان بصمات SHA-256 لملفات الكود المشحونة | `libtransparency.so`، مُتحقِّق JNI من نوع Ed25519 لسجلات القطع الأثرية الموقَّعة من الخادم |
| الملفات | `assets/fb_code_transparency_signed.jwt`، `META-INF/code_transparency_signed.jwt` | `libtransparency.so` (تصدير واحد)، صنف Java ‏`com.whatsapp.infra.transparency.TransparencyVerifier` |
| يغطي | كود الـ APK نفسه: `classes*.dex`، `lib/**/*.so`، بعض واصفات `assets/`، `AndroidManifest.xml` | القطع الأثرية المنزَّلة/المُنتَجة: سجل نماذج ML على الجهاز (كشف الاحتيال)، مهام التحليلات الاتحادية (federated analytics) |
| الموقِّع | شهادة RSA موقَّعة ذاتياً من Meta ومضمَّنة في كل JWT (`x5c`) | مفاتيح Ed25519 من Meta مضمَّنة في الـ `.so` (4 مفاتيح عامة) |
| يتحقق منه | ليس التطبيق (لا مرجع، القسم 6)؛ طرف خارجي يملك JWT + APK | التطبيق نفسه، وقت التشغيل، لكل قطعة أثرية |
| مستوى الرابط بينهما | لا شيء في الكود (`inferred` من الغياب) | |

يصف مستند research archive ‏`Etc/code-transparency.md` جانب JWT فقط ويسمّي `libtransparency.so` مكمِّلاً؛ لا يُظهر الكود أي تدفق بيانات بينهما (`inferred`، القسم 8).

الأدلة: بنية JWT هي `found` (الترويسة/الحمولة/الشهادة المفكوكة، مع إعادة حساب البصمات في 2.27.2.2)؛ الغرض المنصّاتي للمخطط `inferred` (معرفة عامة بـ Android App Bundle، غير منصوص عليه في الملفات)؛ حقائق ELF وفك التجميع لـ `libtransparency.so` هي `found`؛ لا شيء `tested` على خادم حي أو جهاز. التقارير ذات الصلة: `WA_NATIVE_LIBS.md` (فهرس المكتبات)، `WA_CENSORSHIP_CIRCUMVENTION.md` (جسر البروكسي `libgojni.so`)، `WA_CLIENT_INTEGRITY.md`، `WA_CLIENT_MOD_DETECTION.md`، `WA_DEV_BETA_FEATURES.md` (أسماء سياسات التصحيح).

---

## 2. شفافية كود الحزمة: الملفات والصيغة

### 2.1 الملفات

| الملف | المسار في APK | الحجم 2.26.34.4 | الحجم 2.27.2.2 المستهلك | الحجم 2.27.2.2 Business |
|---|---|---|---|---|
| `fb_code_transparency_signed.jwt` | `assets/` | 19,690 B | 28,286 B | 9,722 B |
| `code_transparency_signed.jwt` | `META-INF/` | 9,462 B | 21,658 B | 10,298 B |

كلاهما موجود في المستهلك وBusiness عند المسارين نفسيهما (`found`، 2.26.33.74 Business، 2.26.49.5 و2.27.2.2 Business). أحجام عمود 2.26.34.4 هي لبناء المستهلك.

### 2.2 الغلاف (Envelope)

| البند | القيمة | المستوى |
|---|---|---|
| الصيغة | تسلسل JWS المضغوط، `header.payload.signature`، base64url | `found` |
| الترويسة | `{"typ":"jwt","alg":"RS256","x5c":[<1 entry>]}` | `found` |
| طول التوقيع | 512 بايت (حجم معامل RSA-4096، `inferred` من الطول؛ كلا الملفين، 2.27.2.2 المستهلك) | `found` (الطول)، `inferred` (حجم المفتاح) |
| `x5c` | شهادة DER واحدة بالضبط، base64 (قياسي، وليس base64url) | `found` |
| التحقق من التوقيع | لم يُجرَ في research archive أو هنا | `unknown` |

### 2.3 شهادة التوقيع (`x5c[0]`)

بايتات DER متطابقة تماماً عبر الملفين وعبر المستهلك وBusiness، جرى التحقق بـ `openssl x509` على الاستخراجات الأربعة كلها في 2.26.34.4 ومجدداً في 2.26.49.6 / 2.27.2.2 (`found`). لم يتغير المفتاح منذ 2.26.34.4.

| الحقل | القيمة |
|---|---|
| Subject = Issuer (موقَّعة ذاتياً) | `C=US, ST=California, L=Menlo Park, O=Meta Platforms Inc., OU=Meta Mobile, CN=Meta Platforms Inc.` |
| notBefore | 2026-08-18 19:47:11 GMT |
| notAfter | 2028-08-17 19:47:11 GMT |
| Serial | `3171FA94189FD3FD6924A48D160607F559CBA4F4` |
| SHA-256 fingerprint | `00:47:44:57:14:90:C7:08:69:EC:18:05:1A:E7:15:D0:C5:81:B8:E1:62:DC:16:58:B4:89:01:6C:A1:25:79:76` |

نافذة سنتين تبدأ في 2026-08-18 توحي بمفتاح صادر حديثاً (`inferred`)؛ أما هل حلّ محل شهادة أقدم فهو `unknown` (لم تُقارَن لقطات APK الأقدم). الشهادة موقَّعة ذاتياً، فهي ليست مرساة ثقة بحد ذاتها: يحتاج المُتحقِّق إلى البصمة من قناة مستقلة.

### 2.4 المخطط المقصود (`inferred`)

يستطيع bundletool من Google إصدار JWT موقَّع لشفافية الكود وقت بناء الحزمة. يوقّع مفتاح المطوّر الخاص (المنفصل عن مفتاح الرفع/التوزيع في Play) manifest لكل ملف DEX ومكتبة أصلية مع SHA-256 الخاص به. يستطيع الطرف الذي يملك JWT مع APK/split مُسلَّم إعادة حساب البصمات وكشف إعادة التوقيع أو تعديل الكود الذي أدخله الموزِّع. تحصر الأدوات القياسية النطاق في `classes*.dex` و`lib/**/*.so`. هذا الغرض غير منصوص عليه في الملفات نفسها.

---

## 3. مخططات Manifest

الملفان مختلفان بنيوياً وليسا نسختين (`found`).

| | `assets/fb_code_transparency_signed.jwt` | `META-INF/code_transparency_signed.jwt` |
|---|---|---|
| جذر الحمولة | `{"versions":[{"version":4,"codeTransparencyRelatedFile":[...]}]}` | `{"codeRelatedFile":[...]}` |
| غلاف الإصدار | نعم، `version: 4` | لا |
| مفتاح البصمة | `digest` | `sha256` |
| مفتاح المسار | `apkPath` (مسطّح نسبةً إلى APK) | `path` (نسبةً إلى الحزمة، مسبوق باسم الوحدة) + `apkPath` للمكتبات الأصلية فقط |
| مفتاح `type` | في مدخل manifest فقط (`ANDROID_MANIFEST_V2`)؛ بقية المدخلات بلا نوع | في كل مدخل: `NATIVE_LIBRARY` أو `DEX` |
| مدخل `AndroidManifest.xml` | نعم | لا |
| النطاق | `lib/`، `assets/` (واصفات الوحدات)، `classes*.dex` (منذ 2.26.49.6)، manifest | `classes*.dex`، المكتبات الأصلية لكل الوحدات |
| الأقرب إلى bundletool القياسي | لا؛ البادئة `fb_` توحي بمجموعة شاملة من Meta (`inferred`) | نعم |

أشكال المدخلات:

| المخطط | المدخل | المفاتيح |
|---|---|---|
| `fb_` | manifest | `apkPath`، `digest`، `type: "ANDROID_MANIFEST_V2"`، `manifestAndResources: {}` |
| `fb_` | lib / asset / dex | `apkPath`، `digest` |
| META-INF | `NATIVE_LIBRARY` | `type`، `path`، `apkPath`، `sha256` |
| META-INF | `DEX` | `type`، `path`، `sha256` (بلا `apkPath`) |

البصمات 64 خانة hex (SHA-256) في كليهما. وللمكتبات الموجودة في الملفين تتساوى البصمات (`found`: ‏`libunwindstack_binary.so`، `libsuperpack.so`، وغيرها).

### 3.1 نسب الوحدة في حقل `path` في META-INF

| بادئة الوحدة | المعنى | المستوى |
|---|---|---|
| `base/` | الوحدة الأساسية (`base/dex/classesN.dex`، `base/lib/<abi>/...`) | `found` |
| `proxyservice/` | وحدة ميزة ديناميكية/أصول تحوي `libgojni.so` (4 ABIs) | `found` |
| `npu_sr_qnn`، `npu_sr_qnn_v68`، `_v69`، `_v73`، `_v75`، `_v79`، `_v81` | وحدات أصول Qualcomm QNN HTP، للمستهلك فقط | `found` |

يسرد JWT ‏`fb_` واصفات الوحدات `assets/app_modules/contents/proxyservice.json` و`proxyservice.config.{x86_64,x86,armeabi_v7a,arm64_v8a}.json` مع بصماتها (`found`، متطابقة في المستهلك وBusiness عند 2.27.2.2).

---

## 4. المحتويات لكل إصدار

### 4.1 أعداد المدخلات

| الإصدار | التطبيق | مدخلات `fb_` | مدخلات META-INF | المستوى |
|---|---|---|---|---|
| 2.26.34.4 | المستهلك | 94 (1 manifest + 93 lib/assets) | 28 (16 `NATIVE_LIBRARY` + 12 `DEX`) | `found` |
| 2.26.33.74 | Business | 27 | 24 | `found` |
| 2.26.49.6 | المستهلك | 137 | 71 (55 + 16) | `found` |
| 2.26.49.5 | Business | 38 | 33 | `found` |
| 2.27.2.2 | المستهلك | 137 | 71 (55 `NATIVE_LIBRARY` + 16 `DEX`) | `found` |
| 2.27.2.2 | Business | 38 | 33 (16 + 17) | `found` |

أعداد 2.27.2.2 تساوي 2.26.49.6؛ نمو 2.26.34.4 إلى 2.26.49.6 جاء من تغطية جديدة لا من تغيير في المخطط.

### 4.2 تفصيل 2.27.2.2

| JWT | التطبيق | التركيب | المستوى |
|---|---|---|---|
| `fb_` | المستهلك | 1 `ANDROID_MANIFEST_V2` + 104 تحت `assets/` + 16 تحت `lib/` + 16 `classes*.dex` | `found` |
| `fb_` | Business | 1 manifest + 8 `assets/` + 12 `lib/` + 17 dex | `found` |
| META-INF | المستهلك | `base` 32، `proxyservice` 4، 7 وحدات QNN x 5 = 35 (المجموع 71) | `found` |
| META-INF | Business | `base` 29، `proxyservice` 4 (المجموع 33؛ 16 أصلية = `libgojni`، `libs`، `libsuperpack`، `libunwindstack_binary` x 4 ABIs) | `found` |

وحدات QNN (7 x 5 ملفات، META-INF للمستهلك فقط، ولا مسار `npu_sr_qnn` في JWT الخاصة بـ Business): ‏`libQnnHtp.so`، `libQnnSystem.so`، `libQnnHtpV<nn>Skel.so`، `libQnnHtpV<nn>Stub.so`، `libqnn_htp_<variant>_abi_placeholder.so` (`found`).

### 4.3 بصمات المكتبات حسب الإصدار (SHA-256، مقتطعة)

| المكتبة | ABI | 2.26.34.4 | 2.26.49.6 | 2.27.2.2 |
|---|---|---|---|---|
| `libgojni.so` (`proxyservice`) | arm64-v8a | `aa8dc6d4...` | `75ddf6b2...` | `75ddf6b2...` (المستهلك = Business) |
| `libgojni.so` | x86_64 / x86 / armeabi-v7a | غير مسجَّل | غير مسجَّل | `ab043589...` / `8349b0d1...` / `4257d08f...` |
| `libsuperpack.so` | x86_64 | `481c4ce7...` | غير مسجَّل | `481c4ce7...` |
| `libsuperpack.so` | arm64-v8a | غير مسجَّل | غير مسجَّل | `fe24d809...` |
| `libunwindstack_binary.so` | x86_64 | `20a153c3...` | غير مسجَّل | `42a71d55...` |
| `libunwindstack_binary.so` | arm64-v8a | غير مسجَّل | غير مسجَّل | `4ee16d0c...` |
| `libs.so` (حاوية superpack) | arm64-v8a | غير مدرج | مدرج (المستهلك) | `3fc61f23...` (المستهلك) |
| `libs.so` | x86_64 | غير مدرج | مدرج | `ddae7a6b...` (المستهلك)، `578de9b3...` (Business) |
| `libs.so` | arm64-v8a، Business | غير مدرج | غير مدرج في Business | `a09991fb...` |
| واصف `proxyservice.json` | n/a | غير مسجَّل | غير مسجَّل | `81cf1770...` |

كل القيم `found`. بصمة `libgojni.so` arm64 في 2.26.34.4 تختلف عن 2.26.49.6، فالثنائي الخاص بالبروكسي تغيّر بينهما؛ ولم يتغير من 2.26.49.6 إلى 2.27.2.2. `libsuperpack.so` x86_64 دون تغيير منذ 2.26.34.4؛ أُعيد بناء `libunwindstack_binary.so` في نقطة ما بعد 2.26.34.4 (نقطة التغيير `unknown`، لم يُقارَن 2.26.49.6 لهذه المكتبة).

ملاحظة research archive السابقة "Business لا يشحن `libs.so`" كانت صحيحة بالنسبة لنص مقارنة 2.26.49.6 لكنها **خاطئة عند 2.27.2.2**: يسرد Business ‏`base/lib/<abi>/libs.so` للـ 4 ABIs كلها في JWT الخاص به في META-INF، بتجزئات تختلف عن تجزئات المستهلك. لا يسرد Business ‏`libSecureComponent.so`. و`libs.so` غائب عن JWT ‏`fb_` الخاص بـ Business (`found`). أما هل أدرج Business 2.26.49.5 ‏`libs.so` فلم يُعاد فحصه (`unknown`).

### 4.4 لا `libproxyservice.so`

لا يحوي أي من JWT مدخل `libproxyservice*` في أي إصدار جرى فحصه (`found`). الكائن الأصلي الوحيد المنسوب إلى وحدة `proxyservice` هو `libgojni.so`؛ وتظهر الوحدة في JWT ‏`fb_` كـ JSON واصف فقط. انظر `WA_CENSORSHIP_CIRCUMVENTION.md` لدور جسر البروكسي؛ أما هل `libproxyservice.so` المذكور هناك قطعة أقدم أو أُعيدت تسميتها فهو `unknown`.

---

## 5. التحقق المحلي

### 5.1 إعادة حساب البصمات (2.27.2.2، `found`)

الطريقة: فك حمولة JWT، وإعادة تجزئة الملفات المدرجة من `base.apk` و`split_config.arm64_v8a.apk`، ثم المقارنة.

| الفحص | المستهلك | Business | النتيجة |
|---|---|---|---|
| مدخلات `fb_` مقابل `base.apk` | 120 من 121 تطابق (104 assets + 16 dex) | 25 من 26 تطابق (8 assets + 17 dex، كما عدّها research archive) | الكل يتطابق عدا مدخل manifest |
| عدد DEX | `classes.dex` + `classes2..16.dex` = 16 | 17 | يساوي مدخلات DEX في كلا JWT |
| مكتبات split ‏arm64-v8a | `libsuperpack.so`، `libunwindstack_binary.so`، `libs.so` تطابق JWT في META-INF | لم يُعاد التشغيل | `libgojni.so` ليس في split المحلي، لم تُفحص بصمته |

لا يتطابق `AndroidManifest.xml`: البصمة هي لصيغة الحزمة `ANDROID_MANIFEST_V2` التي لا يمكن إعادة حسابها من manifest الثنائي المثبَّت. أما هل يتحقق مقابل manifest الحزمة فهو `unknown`.

### 5.2 خطوات التحقق (ملاحظة ذاتية، ليست من الملفات)

| الخطوة | الإجراء |
|---|---|
| 1 | قسّم JWT على `.`؛ فُكَّ base64url للترويسة والحمولة (أعد الحشو) |
| 2 | فُكَّ base64 لـ `x5c[0]`، شغّل `openssl x509 -inform DER -noout -subject -issuer -dates -serial -fingerprint -sha256`، وقارن مع القسم 2.3 |
| 3 | تحقق من توقيع RS256 بالمفتاح العام للشهادة (لم يُنفَّذ في هذا المشروع) |
| 4 | لكل مسار مدرج، احسب SHA-256 للملف في APK/split وقارنه مع `digest` / `sha256` |
| 5 | اعتبر قرار الثقة صالحاً فقط إذا جاءت البصمة من مصدر مستقل |

الاستخدام: خط أساس للسلامة بأن شجرة فك التجميع المحلية تساوي ما وقّعه بناء Meta؛ ومقارنة رخيصة بين الإصدارات (قارن البصمات، دون فك تجميع).

### 5.3 العلاقة بتوقيع APK v1

يسرد `META-INF/MANIFEST.MF` في APK المستهلك 2.27.2.2 كلا ملفي JWT مع مدخلات SHA-256 خاصة بهما (`found`: ‏`META-INF/code_transparency_signed.jwt` و`assets/fb_code_transparency_signed.jwt`). فملفات JWT نفسها مغطاة بتوقيع APK العادي، بمعزل عن البصمات التي تحتويها.

---

## 6. ماذا يفعل التطبيق بملفات JWT

| السؤال | الجواب | المستوى |
|---|---|---|
| هل يشير smali إلى أي من اسمي الملفين (`code_transparency`، `fb_code_transparency`)؟ | لا تطابق في أي شجرة `smali*` للمستهلك 2.27.2.2 (فقط `original/META-INF/MANIFEST.MF` و`BNDLTOOL.SF` يحويان الاسم) | `found` |
| هل يحلّل التطبيق أو يتحقق منها وقت التشغيل؟ | لا مستهلك داخل التطبيق وُجد؛ الوصول الأصلي أو بالانعكاس (reflection) غير مستبعد | `inferred` (سلبي من الغياب) |
| من يستهلكها؟ | مُتحقِّق خارجي يملك JWT وAPK/split (القسم 2.4) | `inferred` |
| وجود `BNDLTOOL.SF` | `original/META-INF/BNDLTOOL.SF` هو ملف التوقيع الذي أنتجه bundletool، ويتسق مع خط بناء الحزمة | `found` (الملف)، `inferred` (المعنى) |

---

## 7. شفافية القطع الأثرية الأصلية: `libtransparency.so`

### 7.1 حقائق ELF

| البند | 2.26.49.6 | 2.27.2.2 | المستوى |
|---|---|---|---|
| الحجم | 49,720 B | 50,424 B (+704) | `found` |
| sha256 | `c0246271...f6ae` | `716c1410...45f7` | `found` |
| build-id | `4466f12f1a8761cba32b8f8ad32ac13ae2702cea` | `32f4553400046a574e7a3cd255db1a79c864112a` | `found` |
| التصدير | 1: `Java_com_whatsapp_infra_transparency_TransparencyVerifier_nativeVerifyTransparentArtifact` | نفسه، الإزاحة 0x4b88 (كانت 0x4afc) | `found` |
| NEEDED | `libsodium.so`، `liblog.so`، `libc++_shared.so`، `libc.so` | مطابق | `found` |
| استيراد التشفير | `crypto_sign_open` فقط (libsodium) | مطابق | `found` |
| الاستيرادات | 76 (36.1: ‏75؛ +`__register_atfork`، `stderr` يحل محل `__sF`) | مطابقة لـ 49.6 | `found` |
| حجم 2.26.36.1 | 59,960 B | n/a | `found` |

حكم 2.27.2.2 (`found`): إعادة بناء فقط. المنطق والبيانات والمفاتيح والملفات التعريفية ومساحات الأسماء والعمر الأقصى كلها نفسها. الفروق في سلسلة الأدوات: قسم `.note.gnu.property` جديد، build-id جديد، إزاحات منزاحة بنحو 0x8c، وبضع دوال مساعدة C++ مُخرَجة (outlined) (4 دوال صغيرة مضافة، الغرض `inferred`). فتحات vtable الـ 13 لـ `SignatureResponse` المدرجة كـ "محذوفة" في فرق الدوال هي أثر من تفريغ Ghidra الجماعي، لا كود محذوف (الكود يتطابق كلمةً بكلمة عند عناوين منزاحة).

### 7.2 جانب Java

| البند | القيمة | المستوى |
|---|---|---|
| الصنف | `com.whatsapp.infra.transparency.TransparencyVerifier`، يحمّل `System.loadLibrary("transparency")` | `found` |
| التوقيع الأصلي | `nativeVerifyTransparentArtifact([B proof, [B expectedDigest, String policyName)I` | `found` |
| الغلاف (Wrapper) | `A00(policyName, proof, expectedDigest)`؛ يحرس "Proof bytes are empty"، "Expected digest is empty"، "Policy name is empty"؛ `0` = OK، وأي `n` آخر يصبح "Transparency verification failed with native error code n" | `found` (smali 2.26.49.6) |
| المستدعون 2.26.49.6 | `X/1hO` (فحص سجل نماذج ODML، السياسة `odml_prod`، وSHA-256 للمحتوى الموقَّع يُمرَّر كبصمة)، `X/WrO`، `X/Xsh` (مرجع `verify([B[BLjava/lang/String;)` بالانعكاس)، `FaReportingOrchestrator` (`fa_job_prod`) | `found` |
| المستدعون 2.27.2.2 | `smali/X/1gh`، `X/Rid`، `X/Qnl`، `FaReportingOrchestrator` (`fa_job_prod`)؛ `TransparencyVerifier` في `smali_classes13` | `found` |
| نصوص شوهدت قرب فحص النموذج | `LEDGER_VERIFICATION_FAILED`، "Failed to build SignatureResponse for model " | `found` |

تتبدل معرّفات المستدعين المعتَّمة لكل بناء؛ مجموعتا 49.6 و2.27.2.2 تختلفان ولا واحدة منهما حالية للبنيات اللاحقة.

### 7.3 تخطيط Protobuf (الحزمة `facebook.bt`، protobuf-lite 3.20.3)

| الرسالة | الحقل | الرقم | النوع | الاستخدام |
|---|---|---|---|---|
| `Epoch` | `inner` | **1** | uint64 | عدّاد الحقبة (epoch) |
| `SignatureMessage` | `version` | **1** | uint32 | إصدار السجل |
| | `namespace` | **2** | string | مساحة اسم القطعة الأثرية، تُفحص مقابل قائمة السماح في الملف التعريفي |
| | `timestamp` | **3** | uint64 | بالميلي ثانية |
| | `epoch` | **4** | `Epoch` | |
| | `digest` | **5** | bytes | SHA-256 لمحتوى القطعة الأثرية (التجزئة يحسبها مستدعي Java) |
| `SignatureResponse` | `message` | **1** | `SignatureMessage` | |
| | `signature` | **2** | bytes | توقيع Ed25519 منفصل، 64 B |
| | `key_id` | **3** | uint32 | اختياري؛ يختار مفتاح التحقق |
| | `serialized_message` | **4** | bytes | اختياري؛ البايتات الموقَّعة بالضبط |

`found`: أرقام الحقول مقروءة من وسوم المُسلسِل (`0x08/0x12/0x18/0x22/0x2a` لـ `SignatureMessage`، `0x0a/0x12/0x18/0x22` لـ `SignatureResponse`)، دون تغيير في 2.27.2.2. يظهر التخطيط نفسه أيضاً كواصفات protobuf-c في `libohai.so` (انظر `WA_NATIVE_LIBS.md`).

### 7.4 الملفات التعريفية للتحقق (وسيط اسم السياسة)

الخمسة كلها تحمل `max_age` ‏0x76a700 ث = 7,776,000 ث = 90 يوماً (`found`، خمس عمليات تخزين في التصدير، دون تغيير في 2.27.2.2).

| السياسة | مساحات الأسماء المسموحة | مجموعة المفاتيح | الاستخدام |
|---|---|---|---|
| `fa_job_prod` | `prod.whatsapp_federated_analytics_jobs` | prod (مفتاحان) | قطع مهام التحليلات الاتحادية، `FaReportingOrchestrator` |
| `fa_job_debug` | `test.` و`prod.whatsapp_federated_analytics_jobs` | اتحاد debug (4 مفاتيح) | خطّاف تصحيح |
| `odml_prod` | `prod.whatsapp_odml_scam_detection`، `prod.whatsapp_odml_scam_detection_groups` | prod (مفتاحان) | سجل نماذج ML على الجهاز |
| `odml_staging` | نفس الأربع (`test.` + `prod.` x اسمان) | اتحاد debug | staging |
| `odml_debug` | نفس الأربع | اتحاد debug | خطّاف تصحيح |

تظهر مساحتا الأسماء `whatsapp_federated_analytics_jobs` و`whatsapp_odml_scam_detection_groups` أول مرة في 2.26.49.6؛ وكان 2.26.36.1 يملك `whatsapp_odml_scam_detection` فقط (`found`). غرض القطع الأثرية `inferred` من الأسماء. أسماء سياسات debug مدرجة أيضاً كخطّافات اختبار في `WA_DEV_BETA_FEATURES.md`؛ وسياسات prod هي التي يستخدمها المستدعون المشحونون.

### 7.5 المفاتيح المضمَّنة

| المجموعة | معرّفات المفاتيح | الموضع | المستوى |
|---|---|---|---|
| debug فقط | 177، 206 | `.rodata`، 2.26.49.6 الإزاحة 0x29cc، مدخلان | `found` |
| prod | 212، 187 | `.rodata`، 2.26.49.6 الإزاحة 0x2a14، مدخلان | `found` |

صيغة المدخل: معرّف المفتاح u32 little-endian يتبعه مفتاح Ed25519 عام من 32 بايت. في 2.27.2.2 المفاتيح الأربعة كلها متطابقة بايتاً ببايت عند إزاحات الملف 10848 و10884 و10920 و10956. قيم المفاتيح في `functions.md` الخاص بـ research archive القسم 3 (مفاتيح عامة، لا تُستنسخ هنا). يساوي كل معرّف مفتاح آخر بايت من مفتاحه العام (`found` كنمط)؛ وكون ذلك مقصوداً في التصميم هو `inferred`. أي المفاتيح فعّال ومن يملك النصفين الخاصين هو `unknown`.

### 7.6 الخوارزمية (`found`، فك تجميع 2.26.49.6، دون تغيير في 2.27.2.2)

```
resp = parse SignatureResponse(proof)           -> fail: 1
policy = lookup profile(policyName)             -> unknown/null: 6
digest argument empty                           -> 3
msg = resp.serialized_message if present else serialize(resp.message)
if key_id absent: try every key of the profile
else:             key = profile.keys[key_id]    -> miss: "Invalid key id"
verify: crypto_sign_open(sig(64) || msg, pk)    -> fail: "Invalid signature"
if serialized_message present:
    reparse it, require equal to resp.message in order:
    version, namespace, timestamp, epoch, digest
    -> "<Field>s are different", logged to std::cout as "Failed match: ..."
any failure above                               -> 2
resp.message.digest != digest argument          -> 3
resp.message.namespace not in profile.ns        -> 4
ts = timestamp/1000; ts < now && now - ts > max_age -> 5
else                                            -> 0
```

| الرمز | المعنى | المستوى |
|---|---|---|
| 0 | اجتازت كل الفحوص | `found` |
| 1 | الـ proof فارغ أو فشل تحليل `SignatureResponse` | `found` |
| 2 | فشل التوقيع أو تساوي الحقول | `found` |
| 3 | البصمة فارغة أو تختلف عن البصمة المتوقعة | `found` |
| 4 | مساحة الاسم غير مسموحة في الملف التعريفي | `found` |
| 5 | أقدم من 90 يوماً | `found` |
| 6 | السياسة null أو غير معروفة أو فشل جلب نص JNI | `found` |

التفاصيل: يُلصَق التوقيع المنفصل أمام الرسالة ليغذي `crypto_sign_open` المرفق في libsodium (الدالة المساعدة `FUN_00105e14`، اسم عُيّن في research archive، وليس رمزاً أصلياً). لا يُبلَّغ أبداً عن طابع زمني في المستقبل بأنه منتهي (فحص العمر محروس بـ `ts < now`). لا تحوي المكتبة أي منطق Merkle أو إثبات إدراج أو checkpoint أو شاهد (witness) أو توقيع مشترك: فقط Ed25519 + تساوي الحقول + مساحة الاسم + العمر (`found` كفك تجميع؛ والسلب `inferred` من الغياب). هذه الفحوص، إن وُجدت، تقع في مكان آخر (يضعها research archive في `libohai.so`).

---

## 8. فروق أساسية

| لا تخلط بين | السبب |
|---|---|
| JWT شفافية كود الحزمة و`libtransparency.so` | موقِّع مختلف (شهادة RSA موقَّعة ذاتياً مقابل 4 مفاتيح Ed25519 مضمَّنة)، وكائن مختلف (ملفات كود APK مقابل قطع وقت التشغيل)، ومُتحقِّق مختلف (خارجي مقابل داخل التطبيق). لم يُعثر على كود أو بيانات مشتركة. |
| `fb_code_transparency_signed.jwt` و`code_transparency_signed.jwt` | مخطط ومفتاح بصمة ونطاق مختلف؛ التداخل فقط في بصمات المكتبات الأصلية |
| تطابق `digest` في JWT وصلاحية التوقيع | تطابق البصمة يقول إن الملف يساوي البايتات المدرجة؛ ولا يثبت شيئاً ما لم يُفحص التوقيع وبصمة الشهادة (لم يُنفَّذ هنا) |
| أسماء سياسات debug والإنتاج | `fa_job_debug` و`odml_debug` و`odml_staging` تقبل مساحات الأسماء `test.*` واتحاد المفاتيح الأربعة؛ المستدعون المشحونون يستخدمون `fa_job_prod` / `odml_prod` |
| شفافية المفاتيح (مفاتيح الحسابات) وشفافية الكود/الثنائي | يسرد `WA_NATIVE_LIBS.md` مُتحقِّق شفافية مفاتيح في `libwhatsappmerged.so`؛ وهو نظام فرعي منفصل عن الآليتين هنا |

---

## 9. ملاحظات / حدود

- تحليل ثابت فقط. لا حركة مرور مُلتقطة، ولا تشغيل على جهاز، ولا تفاعل مع خادم حي؛ لا شيء هنا `tested`.
- حقائق JWT مصدرها فك الملفات المضمَّنة في APK؛ والنسخ الخام المحفوظة في research archive هي زوج 2.26.34.4 فقط. أرقام 2.26.49.6 و2.27.2.2 من تمريرات إعادة التحقق في research archive؛ أما فحص غياب smali ومدخلات manifest في JAR وطول التوقيع فقد أُعيد فحصها مباشرة على شجرة apktool للمستهلك 2.27.2.2.
- فك تجميع `libtransparency.so` (الخوارزمية، المخطط، المفاتيح) أُجري على 2.26.49.6؛ وقورن 2.27.2.2 بالفرق وفحوص عينة، والحكم إعادة بناء فقط.
- مستدعو Java المعتَّمون (`X/1hO`، `X/WrO`، `X/Xsh`، `X/1gh`، `X/Rid`، `X/Qnl`) خاصون بالإصدار وسيتغيرون.

Unknown / غير متحقق منه:

| # | البند | السبب |
|---|---|---|
| 1 | صلاحية توقيع RS256 لأي من JWT | لم يُنفَّذ التحقق أبداً |
| 2 | هل صيغة `fb_` امتداد من Meta أم متغير من Google يستخدمه ناشرون آخرون | لم تُقارَن APK لناشر آخر |
| 3 | هل تطابق بصمة `ANDROID_MANIFEST_V2` manifest الحزمة | لا يمكن إعادة حسابها من manifest الثنائي المثبَّت |
| 4 | هل يستهلك Google Play أو أي طرف آخر ملفات JWT | لا مستهلك داخل التطبيق؛ الاستخدام الخارجي غير قابل للرصد |
| 5 | هل حلّت شهادة التوقيع محل أقدم | لم تُقارَن لقطات أقدم |
| 6 | الإصدار الذي تغيّر فيه `libunwindstack_binary.so` بعد 2.26.34.4 | لم تُقارَن الإصدارات الوسيطة |
| 7 | هل أدرج Business 2.26.49.5 ‏`libs.so` | لم يُعاد الفحص |
| 8 | تطابق تجزئة `libgojni.so` مع split محلي | ليس في split arm64 المحلي |
| 9 | أي رابط تدفق بيانات بين مخطط JWT و`libtransparency.so` | غياب أدلة فقط |
| 10 | كيف يبني الخادم `SignatureResponse` ويختار `key_id` | لا يمكن اشتقاقه من العميل |
| 11 | هل كون معرّف المفتاح = آخر بايت من المفتاح العام مقصود في التصميم | نمط `inferred` فقط |
| 12 | أي المفاتيح Ed25519 الأربعة المضمَّنة فعّال، ومن يملكها | لا يمكن اشتقاقه من الثنائي |
| 13 | هل يوجد فحص Merkle/witness خارج `libtransparency.so` | غير مغطى في هذا التقرير |
| 14 | أنواع القطع الأثرية الفعلية خلف مساحات الأسماء `odml_*` / `fa_job_*` | أسماء فقط (`inferred`) |
| 15 | السلوك وقت التشغيل لأي مما سبق على جهاز | لم يُشغَّل أبداً |
