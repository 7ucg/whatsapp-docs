<!-- src-sha1: f0b63d32ab5cccc47fd2311290a472d7b8c481f4 -->
# WhatsApp توقيع APK وقناة الإصدار — تقرير RE كامل
**الإصدار:** 2.27.2.2 | **التاريخ:** 2026-12-31
**النطاق:** مخططات توقيع APK (v1 وv2 وv3 وv3.1 وv4)، عدد الموقّعين وسلسلة شهادات v3 مع البصمات العامة، ختم مصدر Google Play، التكافؤ بين النسخة العادية وBusiness، حزم APK المقسّمة، التاريخ لكل build، التواقيع الأخرى داخل الحزمة (JWT الشفافية البرمجية، أذونات مستوى signature، الفحص الذاتي للعميل)، ثوابت قناة الإصدار في build التجريبي (beta)، آليات انتهاء صلاحية build المُجمَّعة والمدفوعة من الخادم، مسارات الاشتراك في beta والاختبار

---

## 1. نظرة عامة

يغطي التقرير أمرين مختلفين، كلاهما يتعلق بـ "من أين يأتي هذا الـ build وكم يعيش":

| الموضوع | ما هو | القسم |
|---|---|---|
| توقيع APK | توقيع حزمة Android (v1 JAR + v2 + v3 + v3.1 + ختم مصدر Google Play). يثبت أن الملفات هي المنتجات الأصلية غير المعدّلة الموزَّعة عبر Play بهوية توقيع WhatsApp | 2-6 |
| تواقيع أخرى في APK | JWT الشفافية البرمجية (مفتاح مختلف)، أذونات مستوى `signature`، الفحص الذاتي لشهادة العميل | 7 |
| قناة الإصدار | ثوابت نكهة "Beta" وقت التجميع في build 2.27.2.2، وسوم القياس عن بُعد | 8 |
| انتهاء صلاحية build | تاريخ انتهاء مُجمَّع مع تجاوز مفروض من الخادم (Roadblocks) | 9 |
| مسارات تسليم beta | الاشتراك عبر Meta Oxygen، رابط الانسحاب من اختبار Google Play | 10 |

الأهداف: النسخة العادية `com.whatsapp` وBusiness `com.whatsapp.w4b`، كلتاهما `versionName 2.27.2.2` و`versionCode 270200200` و`minSdkVersion 23` و`targetSdkVersion 37` و`android:debuggable="false"` (`found`، `apktool.yml` + manifest للشجرتين).

الحقائق الرئيسية (`found`، أُعيد تشغيل `apksigner` من build-tools 36.0.0 على `base.apk` المستخرج وكل حزم APK المقسّمة للتطبيقين لهذا التقرير):

| الحقيقة | القيمة |
|---|---|
| المخططات المتحقَّق منها | v1 وv2 وv3 وv3.1 = true؛ v4 = false (لا `.idsig` منفصل، متوقع) |
| ختم المصدر | متحقَّق منه، موقَّع بواسطة `CN=Android, OU=Android, O=Google Inc.` |
| عدد موقّعي `apksigner` | 1 (سلسلة إثبات تدوير v3 بشهادتين) |
| الموقّع الحالي (SDK 33+) | `CN=WhatsApp LLC`، RSA 4096، SHA-256 `fb920d38…a6c2` |
| الموقّع القديم (SDK 24-32 وv1) | `CN=Brian Acton, O=WhatsApp Inc.`، DSA 1024، SHA-256 `3987d043…5d44` |
| العادية مقابل Business | سلسلة موقّعين متطابقة وشهادة ختم مصدر متطابقة |
| الانتهاء المُجمَّع | 2027-02-01 06:05:08 UTC (العادية)، بعد 47 يوماً من وقت تجميع build |
| وسم القناة | `Version 2.27.2.2 (Beta)`، `app_build=beta`، `app_distribution=store` |

تقارير ذات صلة: [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) (§5 الفحص الذاتي لتوقيع العميل، مصدر التثبيت)، [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md) (§2.3 معرّفات أُعيد حلّها)، [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) (§6 برنامج beta والانتهاء، نفس حقائق الانتهاء بصيغة كتالوج الميزات)، [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (`MigrationContentProvider` المحمي بالتوقيع).

---

## 2. التحقق من مخططات التوقيع

### 2.1 النتيجة لكل مخطط (2.27.2.2، العادية وBusiness، الأساس وكل الحزم المقسّمة)

| المخطط | متحقَّق منه | ملاحظات | المستوى |
|---|---|---|---|
| v1 (توقيع JAR) | true | ملفا الكتلة `META-INF/BNDLTOOL.SF` و`BNDLTOOL.DSA` (أسماء الملفات توحي بأن bundletool أداة التوقيع؛ `inferred`). يحمل `.SF` القيمتين `Created-By: 1.0 (Android)` و`X-Android-APK-Signed: 2, 3` | found |
| v2 | true | | found |
| v3 | true | يحمل سلسلة التدوير (§3) | found |
| v3.1 | true | تحقق منه `apksigner`؛ التدوير يستهدف SDK 33+ (§3.2) | found |
| v4 | false | لا `.idsig` بجوار الملفات المستخرجة. لم يُقيَّم | found |
| SourceStamp | true | §4 | found |
| عدد الموقّعين | 1 | السلسلة تُحسب موقّعاً واحداً | found |

`X-Android-APK-Signed: 2, 3` في `.SF` الخاص بـ v1 هي سمة الحماية من التجريد في جانب JAR: المُحقِّق الذي يرى v1 فقط يستطيع اكتشاف إزالة كتلتي v2 وv3 (سلوك Android العام، الغرض `inferred`؛ نص الترويسة نفسه `found`).

### 2.2 أي مخطط يُطبَّق لكل إصدار Android

| SDK الجهاز | التوقيع الفعّال | المستوى |
|---|---|---|
| 23 | v1 فقط (v2 يبدأ من SDK 24؛ قيمة `minSdkVersion` في manifest هي 23، لذا يعتمد التثبيت على SDK 23 على توقيع JAR، وهو شهادة DSA القديمة) | inferred |
| 24-32 | موقّع v3 بـ `minSdkVersion=24..32`، الشهادة القديمة (§3.3) | found |
| 33+ | موقّع v3 بـ `minSdkVersion=33..2147483647`، الشهادة الحالية (§3.2) | found |

### 2.3 حزم APK المقسّمة

تأتي كل حزمة بـ `base.apk` مع حزم تهيئة/لغة مقسّمة. جميعها تُحقق منها في 2.27.2.2 (هذا يسد فجوة "لم تُفحص الحزم المقسّمة" السابقة).

| الحزمة المقسّمة | العادية | Business |
|---|---|---|
| `base.apk` | v1-v3.1 true، الختم true | نفسه |
| `split_config.arm64_v8a.apk` | v1-v3.1 true، الختم true | نفسه |
| `split_config.xxhdpi.apk` | v1-v3.1 true، الختم true | نفسه |
| `split_i18n_de.apk` | v1-v3.1 true، الختم true | غير موجودة في حزمة Business المحلية |

تحمل كل حزمة مقسّمة نفس سلسلة الشهادتين ونفس شهادة ختم المصدر كأساسها. الطوابع الزمنية لختم المصدر ضمن حزمة واحدة متقاربة بفارق أقل من ثانية (أساس العادية `1797629435`، الحزم المقسّمة `1797629434`؛ أساس Business `1797630364`، الحزم المقسّمة `1797630362`/`1797630363`)، فالختم يحدث لكل عملية بناء حزمة (`found`).

---

## 3. سلسلة شهادات التوقيع

### 3.1 شكل السلسلة

| الخاصية | القيمة | المستوى |
|---|---|---|
| الحاوية | كتلة توقيع v3، سلسلة إثبات تدوير من شهادتين | found |
| القديمة ← الجديدة | `CN=Brian Acton` (DSA 1024) ← `CN=WhatsApp LLC` (RSA 4096) | found |
| البوابة | الشهادة الجديدة تُطبَّق من SDK 33؛ و SDK 24-32 تحتفظ بالقديمة | found |
| كتلة v1 | موقَّعة بالشهادة القديمة فقط (`BNDLTOOL.DSA`، `SHA1withDSA`) | found |
| تاريخ التدوير | ليس في الحزمة؛ سلسلة v3 لا تحمل تاريخاً تطبعه `apksigner` | unknown |

### 3.2 الشهادة الحالية (SDK 33+)

| الحقل | القيمة |
|---|---|
| DN | `CN=WhatsApp LLC, O=WhatsApp LLC, L=Menlo Park, ST=California, C=US` |
| المفتاح | RSA 4096 |
| SHA-256 | `fb920d381bee1b2093f27dc8f13d994da629dc91887d0529b35c9a2dc4f4a6c2` |
| SHA-1 | `8b0debf9516af037c9be2f539584b97fe9781764` |
| MD5 | `0d200010f949baaa30c3764458066452` |
| SHA-256 للمفتاح العام | `da20616489af7f02458b5e488c3fcf7f51f7cce20360a7b7da978d23666bf660` |
| SHA-1 للمفتاح العام | `3bb0b191c6eddc01c5de12d53c7d6dd2984900c1` |

### 3.3 الشهادة القديمة (SDK 24-32، وكتلة v1)

| الحقل | القيمة |
|---|---|
| DN | `CN=Brian Acton, OU=Engineering, O=WhatsApp Inc., L=Santa Clara, ST=California, C=US` |
| المفتاح | DSA 1024 (يعلّم `keytool` الخوارزمية بأنها معطّلة؛ ما زال Android يقبلها لـ v1/v3 هنا) |
| الصلاحية (keytool، عرض محلي) | من 2010-06-26 إلى 2044-02-16؛ الرقم التسلسلي `4c2536a4` |
| SHA-256 | `3987d043d10aefaf5a8710b3671418fe57e0e19b653c9df82558feb5ffce5d44` |
| SHA-1 | `38a0f7d505fe18fec64fbf343ecaaaf310dbd799` |
| MD5 | `556c6019249bbc0cab70495178d3a9d1` |
| SHA-256 للمفتاح العام | `f1de30ca96948e887cf743c792498851ad019a294169d93202b4ce772656540f` |
| SHA-1 للمفتاح العام | `41688e3470d2c4d31648d4f48d2e629cabc0d97d` |

زوج SHA-1/SHA-256 القديم هو بصمة توقيع WhatsApp المنشورة منذ زمن طويل. هذه ملخصات شهادات عامة وليست أسراراً. القراءة: مفتاح طويل العمر جرى تدويره إلى هوية `WhatsApp LLC` لـ Android الحديث (`inferred`؛ الحزمة تذكر السلسلة فقط لا السبب).

### 3.4 مرجع البصمات للفحوصات

| الاستخدام | القارِن بـ |
|---|---|
| بصمة `adb`/`apksigner` لـ build مثبّت أو مستخرج على SDK 33+ | `fb920d38…a6c2` (SHA-256) |
| نفس الشيء على SDK 24-32 أو قراءة v1 فقط (`keytool -printcert -jarfile`) | `3987d043…5d44` (SHA-256) |
| قوائم البصمات المنشورة تاريخياً | `38:A0:F7:D5:…:DB:D7:99` (SHA-1) |
| اختبار الـ build الأصلي | شهادتا السلسلة معاً مع ختم مصدر متحقَّق منه (§4) |

---

## 4. ختم مصدر Google Play

| الحقل | القيمة | المستوى |
|---|---|---|
| متحقَّق منه | `SourceStamp: true` (العادية، Business، كل الحزم المقسّمة) | found |
| DN للموقّع | `CN=Android, OU=Android, O=Google Inc., L=Mountain View, ST=California, C=US` | found |
| المفتاح | RSA 4096 | found |
| SHA-256 للشهادة | `3257d599a49d2c961a471ca9843f59d341a405884583fc087df4237b733bbd6d` | found |
| SHA-1 للشهادة | `b1af3a0bf998aeede1a8716a539e5a59da1d86d6` | found |
| MD5 للشهادة | `577b8a9fbc7e308321aec6411169d2fb` | found |
| SHA-256 للمفتاح العام | `4c53c1d28f2ecceadcb1351603f0b702615b3454b6e30070de759359f241b802` | found |
| SHA-1 للمفتاح العام | `188b067a9ee881bde55dabe0f8f7ecb320b1a091` | found |
| ملاحظة الأداة | `SourceStamp: No digests are available in the source stamp for signature scheme: 31` (معلوماتية؛ الختم ما زال يتحقق) | found |

### 4.1 ما الذي يثبته الختم

| الادعاء | الأساس | المستوى |
|---|---|---|
| يحقن Google Play ختم مصدر عند التوزيع ويوقّعه بمفتاح Google | سلوك Android/Play العام | inferred |
| مرّت هذه الملفات عبر Play ولم يُعاد توقيعها من طرف ثالث | الختم المتحقَّق منه + سلسلة WhatsApp معاً | inferred (قوي)، كل جزء found |
| حزم APK المحلَّلة أصلية وليست معاد تجميعها | نفسه | inferred؛ قارن ببيانات التطبيق المعدّل بـ WAEnhancer المذكورة في الـ research archive (ليست prefs من WhatsApp نفسه) |

### 4.2 الطوابع الزمنية للختم (ثوانٍ Unix، "Source Stamp Timestamp" في apksigner)

| Build | الطابع الزمني | UTC | المستوى |
|---|---|---|---|
| `base.apk` العادية | `1797629435` | 2026-12-18 21:30:35 | found (القيمة)، inferred (المعنى = وقت ختم Play للحزمة) |
| `base.apk` لـ Business | `1797630364` | 2026-12-18 21:46:04 | نفسه |

الأختام بعد وقت تجميع build المستخدم في فحص ساعة الانتهاء بنحو يومين و15 ساعة (2026-12-16 06:05:08 UTC، §9.1): حساب فقط، العلاقة غير مثبتة.

---

## 5. العادية مقابل Business

| العنصر | العادية `com.whatsapp` | Business `com.whatsapp.w4b` | المستوى |
|---|---|---|---|
| versionName / versionCode | 2.27.2.2 / 270200200 | 2.27.2.2 / 270200200 | found |
| سلسلة الموقّعين | `fb920d38…a6c2` / `3987d043…5d44` | متطابقة | found |
| شهادة ختم المصدر | `3257d599…bd6d` | متطابقة | found |
| الطابع الزمني لختم المصدر | `1797629435` | `1797630364` (+929 ث) | found |
| كتلة v1 | `BNDLTOOL.SF/.DSA` | نفسها | found |
| عدد أذونات `protectionLevel="signature"` في manifest | 7 | 6 | found |
| شهادة موقّع JWT الشفافية البرمجية (§7.1) | `00:47:44:…:79:76` | متطابقة بحسب الـ research archive (لم تُستخرج مجدداً هنا) | found (العادية)، found في الـ research archive (Business، build أقدم) |
| الانتهاء المُجمَّع | 2027-02-01 06:05:08 UTC | 2027-02-01 06:06:54 UTC | found |

كلا التطبيقين موقَّعان بنفس الهوية، لذا فأذونات مستوى signature لأحدهما يمكن منحها للآخر (قاعدة Android العامة؛ المستهلك الوحيد داخل الحزمة الذي وُجد هو تسليم `MigrationContentProvider` الموصوف في [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md)، الغرض `inferred`).

---

## 6. التاريخ لكل build

| Build | التطبيق | المخططات | الموقّعون | تغيّر السلسلة / الختم | المصدر | المستوى |
|---|---|---|---|---|---|---|
| 2.26.48.10 | العادية | v1 وv2 وv3 وv3.1 true؛ v4 false | 1 | خط الأساس: نفس البصمات الثلاث أدناه | research archive `Etc/apk-signing-certificate.md` | found (research archive) |
| 2.26.49.6 | العادية | نفسها | 1 | لا شيء مقابل 2.26.48.10 | research archive | found (research archive) |
| 2.26.49.5 | Business | نفسها | 1 | لا شيء؛ أول تحقق من Business، مطابق للعادية | research archive | found (research archive) |
| 2.27.2.2 | العادية + Business | نفسها | 1 | لا شيء | research archive وإعادة التشغيل في هذا التقرير | found |

الخلاصة عبر الـ builds الأربعة المتحقَّق منها: لا تغيّر في الشهادة أو السلسلة؛ ملخصات SHA-256 الثلاثة (الحالية، القديمة، ختم المصدر) متطابقة بايتاً بايتاً في كل build وفي كلا التطبيقين. الـ builds الأقدم من 2.26.48.10 وbuilds Business الأقدم من 2.26.49.5 لم تُفحص (`unknown`).

إعادة الإنتاج:

```bash
apksigner verify --verbose --print-certs --print-certs-pem base.apk
unzip -p base.apk META-INF/BNDLTOOL.DSA | keytool -printcert    # legacy v1 certificate
```

---

## 7. تواقيع أخرى في الحزمة (لا تخلطها)

### 7.1 JWT الشفافية البرمجية

| العنصر | القيمة | المستوى |
|---|---|---|
| الملفات | `META-INF/code_transparency_signed.jwt` (‏21,658 B في 2.27.2.2)، `assets/fb_code_transparency_signed.jwt` (‏28,286 B) | found |
| JWT | `alg RS256`، `x5c` بشهادة واحدة | found |
| DN للشهادة | `C=US, ST=California, L=Menlo Park, O=Meta Platforms Inc., OU=Meta Mobile, CN=Meta Platforms Inc.`، موقّعة ذاتياً | found |
| الصلاحية | من 2026-08-18 19:47:11 GMT إلى 2028-08-17 19:47:11 GMT | found |
| بصمة SHA-256 | `00:47:44:57:14:90:C7:08:69:EC:18:05:1A:E7:15:D0:C5:81:B8:E1:62:DC:16:58:B4:89:01:6C:A1:25:79:76` | found |
| العلاقة بتوقيع APK | مفتاح مختلف. هوية توقيع كود لدى Meta Platforms على قائمة تجزئات ملفات الكود، وليست هوية توزيع Play | found (المفتاح)، inferred (الدور من عُرف الشفافية البرمجية في bundletool) |
| صلاحية توقيع JWT | لم يُتحقق منها (لا مرساة ثقة) | unknown |
| تحذير `apksigner` | `META-INF/code_transparency_signed.jwt` و`META-INF/androidx.compose.ui_ui.version` و`META-INF/services/kotlinx.coroutines.CoroutineExceptionHandler` غير مشمولة بتوقيع JAR (تحذير الأداة بشأن مدخلات META-INF غير الموقَّعة، وليس فشل تحقق) | found (research archive، 2.27.2.2) |

يحتفظ الـ research archive بفك الترميز الكامل في `Etc/code-transparency.md` (المخططات، قوائم الملفات). لا يغطيه أي تقرير في مستودع docs سوى إشارة من سطر واحد في [WA_NATIVE_LIBS.md](WA_NATIVE_LIBS.md) (`libtransparency`، مكوّن مختلف).

### 7.2 استخدام العميل لشهادة التوقيع

| الآلية | التفصيل | التقرير |
|---|---|---|
| الفحص الذاتي للتوقيع | البوابة (`X/1dT.A00` في 2.27.2.2) تقبل رموز الإصدار `270200200..270200208` فقط، وتجزّئ التوقيع المثبّت بـ SHA-1؛ المُحقِّق (`X/MKi.A00` + `X/JQL.A00`، الدور بحسب شكل الاستدعاء) يقارن اسم الحزمة وSHA-256 مقنّعاً بـ XOR مع قيم مضمَّنة. تذهب النتيجة إلى سمة WAM المشتركة 6251 (قياس عن بُعد فقط، لم يُعثر على إنفاذ) | [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) §5، [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md) §2.3 |
| مصدر التثبيت | `getInstallSourceInfo` / `getInstallerPackageName` تُقارَن مع `com.android.vending`، سمة WAM ‏10255 | WA_CLIENT_INTEGRITY.md §5.4 |
| قيم الشهادة المتوقعة المضمَّنة | لم تُقارَن مجدداً ببصمات §3 في هذا التقرير | unknown |
| AB props لتواقيع التطوير | `ENABLE_INTEGRITY_ALL_DEV_SIGNATURES_IN_DIP` ‏13455 (0x348f)، `..._IN_REGISTRATION` ‏13456 (0x3490)، `ANDROID_DCC_CERT_CHECK_ON_DEBUG_ENABLED` ‏23916 (0x5d6c): لم يُعثر على موضع استدعاء في 2.27.2.2 (الأسماء من كتالوج 2.26.35.8، `inferred` لهذا الـ build؛ غياب قارئ بالكود الحرفي ليس دليل غياب) | WA_DEV_BETA_FEATURES.md |

### 7.3 أذونات manifest بمستوى signature (2.27.2.2)

| العنصر | التفصيل | المستوى |
|---|---|---|
| أذونات العادية بـ `protectionLevel="signature"` | 7، منها `com.whatsapp.permission.BROADCAST` و`MAPS_RECEIVE` و`IDENTITY_VERIFICATION` و`REGISTRATION` و`MIGRATION_CONTENT_PROVIDER` و`com.whatsapp.sticker.READ` و`DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | found |
| `sharedUserId` | غير مُعلَن في manifest العادية | found |
| المعنى | التطبيق الموقَّع بنفس السلسلة يستطيع حمل هذه الأذونات؛ أما النسخة المعاد توقيعها فلا (قاعدة منصة Android) | inferred |

---

## 8. ثوابت قناة الإصدار

حزم APK 2.27.2.2 المشحونة مجمَّعة بـ **نكهة beta** دون مفتاح تبديل وقت التشغيل (`found`). `BuildConfig` الخاص بـ WhatsApp مطوي بواسطة R8؛ العلامات أدناه حروف وثوابت موزعة عبر الأصناف.

| العلامة | القيمة | أين | المستوى |
|---|---|---|---|
| شاشة About | الحرف `"2.27.2.2"` داخل `Version %s (Beta)` (لدى Business نفس النص) | `com.whatsapp.settings.ui.help.About` | found |
| سمة القياس `app_build` | `"beta"` | `X/0XD` (Business `X/0X3`) ونحو 20 مُصدِراً آخر | found |
| سمة القياس `app_distribution` | `"store"` | نفس المُصدِرات | found |
| سمة القياس `app_is_beta_release` | `true` (السلسلة تظهر 21 مرة في العادية، 23 في Business) | نفسها | found |
| خريطة معلومات المستخدم للتجارب | `app_build=beta` و`release_channel=beta` و`app_version=2.27.2.2` | انظر [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.1 | found |
| مطابقة `min_versions` لـ bug-bash | المنصة `android`، نوع build ‏`beta`، الحرف الحرفي للإصدار `2.27.2.2` | `DeepLinkActivity.A0W` | found |
| مسار الرفض | يرسل `release_channel "BETA"` | رفض deep-link | found |
| أنواع build المجاورة | نصوص الحوار تسمّي `beta` و`alpha` و`debug` كأنواع build داخلية مميّزة؛ وهذا APK هو نوع `beta` | نصوص `DeepLinkActivity` | found |
| قائمة قدرات الرفيق (companion) | `is_primary_beta_build` و`external_web_beta_opt_in` دون شرط | `X/Pef.A0f` | found |
| علامات مخطط DB | الصفوف `wa_db_schema_version` / `schema_version` تحمل `ConsumerBeta-<md5>` (ثلاث قيم في `X/0kr` و`X/29E` و`X/1uS`)؛ المعنى (حارس ترقية/تخفيض لكل قناة) | | found (النصوص)، inferred (المعنى) |
| إضافات beta فقط | `DLL.loadAll betaBuild:%s flags:0x%08x` (`DexLibLoader`)، `DownloadableUtils/reportCriticalEventIfBeta` (`X/O3i`)، `SoftError ... mOnlyIfEmployeeOrBetaBuild` (`X/1sZ`، لا يُرى إلا في `toString`) | | found (النصوص)، unknown (الأثر) |
| بريد الدعم | الموضوع `Question about WhatsApp (Beta) for Android` (Business `...WhatsApp Business (Beta)...`) إلى `android@support.whatsapp.com` | `X/IF0` | found |
| عوالم الخادم | أسماء عوالم MobileConfig ‏`*_android_beta_universe` في الجدول ذي نحو 390 مدخلاً `X/ZBp` (مجموعات A/B في الخادم موجّهة لشريحة beta، `inferred` من الأسماء) | | found (الأسماء)، inferred (المعنى) |

### 8.1 ثوابت نوع build التي كلها `false`

| العنصر | القيمة | المستوى |
|---|---|---|
| `android:debuggable` (كلا manifest) | `false` | found |
| أعلام `EndToEnd` ‏`isDebugBuild` و`isPerfTestBuild` و`isE2EBuild` و`isInternalBuild` و`isSapienzBuild` و`isLionheadBuild` | كلها مطوية إلى `false` (`com/facebook/endtoend/EndToEnd.smali`) | found |
| قياس `is_debug_build` | ثابت `false` | found |
| `BuildConfig` لمكتبات الطرف الثالث | `crossdevicesdk` ‏`DEBUG=false`، `BUILD_TYPE="release"` | found |

### 8.2 التغيّر مقابل خط الأساس 2.25.20.83

| العنصر | 2.25.20.83 | 2.27.2.2 | المستوى |
|---|---|---|---|
| `app_build` | `release` | `beta` | found (بحسب [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.4) |
| أساس الانتهاء | الأساس + (90 + k) يوماً، مع اهتزاز من قيمة مشتقة من رقم الهاتف | ثابت واحد بعد 47 يوماً من وقت تجميع build | found |

---

## 9. آليات انتهاء صلاحية build (Roadblocks)

### 9.1 الثوابت المُجمَّعة (2.27.2.2)

| القيمة | العادية (`X/0A7`) | Business (`X/09v`) | المستوى |
|---|---|---|---|
| الانتهاء (`const-wide`) | `0x1a36f7f4220` ms = 2027-02-01 06:05:08 UTC | `0x1a36f80e030` ms = 2027-02-01 06:06:54 UTC | found (أُعيد التحقق في smali) |
| وقت تجميع build (فحص الساعة) | `0x1a27d745e20` ms = 2026-12-16 06:05:08 UTC | `0x1a27d75fc30` ms = 2026-12-16 06:06:54 UTC | found |
| العمر | 47 يوماً (من 2026-12-16 إلى 2027-02-01) | 47 يوماً | found (حساب) |
| المتبقي في 2026-12-31 | 32 يوماً | 32 يوماً | found (حساب) |
| نافذة "بعيد جداً عن الانتهاء" | `0x757b12c00` ms = 365 يوماً | نفسها | found |

تقرأ دالة الانتهاء في العادية أيضاً قيمة مشتقة من رقم الهاتف وتسجّل `Roadblocks/regularExpirationDate: phone number format not valid` عند تعذّر تحليلها، لكن التاريخ الذي تعيده هو الثابت المُجمَّع في كلا الفرعين (`found`، قراءة smali؛ القيمة المشتقة لا تُستخدم في التاريخ المُعاد). فاهتزاز كل حساب في 2.25.20.83 غير موجود إذن في منطق التاريخ في 2.27.2.2 (`found`).

### 9.2 حل الانتهاء الفعّال (`X/0A7.A00()`)

| الأولوية | المصدر | المستوى |
|---|---|---|
| 1 | الـ pref ‏`software_forced_expiration` (long ms) إن كان > 0 | found |
| 2 | الـ pref ‏`client_expiration_time` (long ms) إن كان > 0 | found |
| 3 | الثابت المُجمَّع (§9.1) | found |

| الدالة | السلوك | المستوى |
|---|---|---|
| `A01()` | `now.after(A00())`، مخزَّنة مؤقتاً في حقل | found |
| `A02()` الساعة خاطئة | true إن وُجد `clockWrongDate` مخزَّن، أو كان `now` قبل وقت تجميع build (سجل `roadblocks/isclockwrong build time in future`)، أو كان `now` بعد الانتهاء بأكثر من 365 يوماً (سجل `roadblocks/isclockwrong expiration date in the past`) | found |

### 9.3 الانتهاء المدفوع من الخادم

| المسار | الأثر | المستوى |
|---|---|---|
| فشل تسجيل الدخول الحامل لـ `expiration_time` (`X/0dw`، يسجّل `MessageHandler/onSoftwareHasExpired/send` و`.../recv/software-expired`) | يكتب الـ pref ‏`software_forced_expiration` (احتياطياً now)، ثم يجعل `X/1Q3.A02` شاشة roadblock تتولى | found |
| رمز سبب الفشل `405` مع السمة `t` (ثوانٍ) | بحسب [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.4؛ لم يُعزل مجدداً في مرور الـ research archive الذي كتب هذا التقرير (ذلك المرور: الرمز `unknown`) | found (تقرير docs)، unknown (زاوية research archive) |
| الابن `client_expiration` في `ib` مع `t` | يكتب `client_expiration_time` عبر `X/0cX.A02(long)` (يسجّل `wa-shared-prefs/set-client-expiration-time/`، `.../clear-client-expiration-time`) | found (تقرير docs) |
| تحديث التطبيق (`X/5BC`، `Roadblocks/onAppUpdated`) | يمسح كلا الـ prefs | found |
| نص السبب | `WA_VERSION_EXPIRED`: "This version of WhatsApp is no longer supported. Please download the latest version" (`X/Q0z`) | found |
| القياس عن بُعد | حقول WAM ‏`client_expiry_*`؛ الحدث يُبنى في حوار الانتهاء | found |

### 9.4 الواجهة والوتيرة

| العنصر | التفصيل | المستوى |
|---|---|---|
| وتيرة التحذير | `X/0cX.A01()` يعيد الأيام المتبقية؛ يُكتم 24 ساعة عبر الـ pref ‏`software_expiration_last_warned` (يسجّل `software/expiration/suppress/24h`، `software/expiration/days`) | found |
| حوار الانتهاء | `X/IWu`، التخطيط `0x7f0e1686` (المعرّفات `software_too_old*`): العنوان "Update WhatsApp"، "This version of %1$s became out of date on <date>…"، "Download" يفتح Google Play | found |
| صيغة الساعة الخاطئة | "Your device's date is <date>. If this is incorrect, please correct your device's date settings then restart" (الرابط `date-settings`) | found |
| زر الانسحاب من beta | `beta_optout_text` / `beta_optout_button` ("Leave Testing Program")، `visibility=gone` في XML لكنه يُضبط VISIBLE دون شرط في `X/IWu`؛ النقر (`X/JYH` الحالة `0x20`) يفتح `X/07p.A05` = `https://play.google.com/apps/testing/<package>` (Business `X/07c`) | found |

ترتيب الحوارات في الشاشة الرئيسية (الساعة خاطئة، ثم منتهٍ، ثم تحذير آخر 3 أيام) موثّق في [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.4 ولا يتكرر هنا.

---

## 10. تسليم beta ومسارات الاشتراك

| المسار | الآلية | الدليل | المستوى |
|---|---|---|---|
| Meta Oxygen "Early access to features" | صف في الإعدادات محكوم بـ AB ‏`0x5617` (22039، الاسم `ANDROID_EARLY_ACCESS_SETTINGS_ENABLED` من كتالوج 2.26.35.8) وبكون الجهاز ليس companion. ‏Pando/GraphQL ‏`OxygenChannelOptInMutation` / `OxygenChannelOptOutMutation` على السطح `whatsapp-android-www`، المتغيرات `device_id` و`group_identifier` و`package_name`؛ نص سجل العادية يحمل `packageName=com.whatsapp` و`groupIdentifier=wa_public_beta`. الأهلية تحتاج معرّف جهاز Meta AppManager (مزوّد المحتوى `content://com.facebook.appmanager.attribution`، الـ pref ‏`preloads_app_manager_id`)؛ دونه تعرض الشاشة "unavailable" | `SettingsEarlyAccessActivity` و`X/Hwv` و`X/K3f` و`X/K3L` | found |
| من يمكنه التسجيل | الأجهزة الحاملة لـ AppManager/Oxygen preload من Meta فقط (`inferred`: هاتف Play عادي لا معرّف له) | | inferred |
| قيم Oxygen لـ Business | `group_identifier` / `package_name` لم تُوجد بصيغة واضحة في smali الخاص بـ Business | | unknown |
| اختبار Google Play | الرابط `https://play.google.com/apps/testing/<package>` يُفتح من حوار الانتهاء؛ لا واجهة "انضمام" داخل التطبيق | `X/07p.A05` | found (الرابط)، inferred (وجود مسار beta في Play؛ الرابط نفسه موجود أيضاً في كود 2.25.20.83 المشترك) |
| فحص مثبّت Play | `getInstallerPackageName(self) == "com.android.vending"` يحدد سلوك مثبّت الوحدات عند الطلب (`X/1eV`، `X/0sH`) | | found؛ سلوك التحميل الجانبي inferred |
| مزامنة beta للويب | إجراء حالة التطبيق `external_web_beta` (`ExternalWebBetaAction{isOptIn=1}`) من عميل ويب مرتبط؛ الهاتف يعكسه فقط | | found |

تفاصيل كل برنامج (معرّفات طفرة Oxygen، صف dogfooder، bug bash) في [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6 وملاحظة الـ research archive ‏`Etc/dev-beta-features-2.27.2.2/research/beta-programs-optin.md`.

سلسلة تربط التوقيع بالقناة (`inferred` ككل، وكل عقدة `found`):

```
 [Meta build pipeline] beta flavour, compiled expiry = build + 47 d
        │
        ▼
 [Google Play / Oxygen] distribution; Play adds source stamp (§4)
        │
        ▼
 [Device] v3 lineage checked by the OS (SDK 33+: WhatsApp LLC cert)
        │
        ▼
 [App start] Roadblocks: forced pref > client pref > compiled date (§9)
        │      client self-check: cert hash -> WAM 6251 (telemetry)
        ▼
 [Expired] dialog -> Google Play / "Leave Testing Program" link
```

---

## 11. المزالق والفروق الأساسية

| الالتباس | الواقع |
|---|---|
| "APK له موقّعان" | موقّع واحد بالنسبة لـ `apksigner`؛ والشهادتان سلسلة تدوير واحدة |
| "شهادة Brian Acton هي الشهادة الحالية" | فقط لـ SDK 24-32 وكتلة v1؛ SDK 33+ يستخدم `WhatsApp LLC` |
| "ختم المصدر = توقيع WhatsApp" | هو ختم Google على المنتج الموزَّع عبر Play |
| "شهادة الشفافية البرمجية = شهادة توقيع APK" | مفتاح مختلف (`00:47:44…`، Meta Platforms Inc.)، غرض مختلف |
| "6251 = 1 يُنفِّذ شيئاً" | سمة قياس فقط؛ لم يُعثر على إنفاذ |
| "الانتهاء لكل حساب (اهتزاز من رقم الهاتف)" | ليس في 2.27.2.2؛ تاريخ مُجمَّع واحد، مع prefs تجاوز من الخادم |
| "`build-channel-gates` يقول لا تاريخ مضمَّن في build" | ذلك المرور السابق للـ research archive وجد الـ prefs فقط؛ والثابت المُجمَّع في `X/0A7` وجده مرور برامج beta اللاحق وأُعيد التحقق منه هنا |
| معرّفات `X/*` في هذا التقرير | موسومة بالإصدار 2.27.2.2؛ تتدوّر لكل build |

---

## 12. ملاحظات / حدود

تحليل ثابت فقط. لم يُختبر شيء على جهاز أو خادم؛ ولم تُعترض أي حركة مرور. حقائق التوقيع من مخرجات `apksigner` و`keytool` و`openssl` على الملفات المشحونة؛ وحقائق الكود من smali لأشجرة apktool الخاصة بـ 2.27.2.2.

| العنصر | الحالة |
|---|---|
| التحقق من السلسلة حتى الجذر لشهادة ختم المصدر | لم يُنجز (لا مرساة ثقة مثبّتة)؛ `SourceStamp: true` من `apksigner` مأخوذ كما هو (`unknown` فيما عدا ذلك) |
| مخطط v4 | لم يُقيَّم (لا `.idsig`) (`unknown`) |
| تاريخ التدوير وسببه في السلسلة | ليس في الحزمة (`unknown`) |
| Builds قبل 2.26.48.10، وBusiness قبل 2.26.49.5 | لم تُفحص (`unknown`) |
| قيم الشهادة المتوقعة المضمَّنة في الفحص الذاتي للعميل مقابل بصمات §3 | لم تُقارَن مجدداً (`unknown`) |
| شهادة الشفافية البرمجية لـ Business | متطابقة بحسب الـ research archive (build أقدم)؛ لم تُستخرج مجدداً لـ 2.27.2.2 (`unknown` لهذا الـ build) |
| صلاحية توقيع JWT الشفافية البرمجية | لم يُتحقق منها (`unknown`) |
| أي رمز فشل يحمل `expiration_time` / `client_expiration` | مسجّل في تقرير beta في docs (405 + `t`)؛ وترك مرور برامج beta في الـ research archive الأمر `unknown`؛ لم يُتتبَّع مجدداً هنا |
| أثر بقية مستدعي `X/0A7` (التسجيل، `PopupNotification`، `ProfilePhotoReminder`، `InstrumentationAuthActivity`، `WaAccountsCenterServiceBinder`، `FamilyAppsCredentialsProvider`) عند الانتهاء | لم يُتتبَّع (`unknown`) |
| القيم الافتراضية المُجمَّعة لـ AB ‏0x5617 وprops تواقيع التطوير في 2.27.2.2 | المعروف فقط القيم الافتراضية (false) من كتالوج 2.26.35.8؛ والقيمة الحية يعيّنها الخادم لكل حساب (`unknown`) |
| هل يوجد مسار beta في Play | وُجد رابط انسحاب فقط (`inferred`) |
| `group_identifier` / `package_name` لـ Oxygen في Business | `unknown` |
| معنى الطابع الزمني لختم المصدر | `inferred` (وقت ختم Play للحزمة) |
| لم يُعاد التحقق منه في هذا التقرير | بنية Oxygen/App Manager الداخلية، bug-bash، أعداد سمات القياس، أسماء عوالم `X/ZBp`، مقارنة خط الأساس 2.25.20.83 (مأخوذة من الـ research archive وتقرير beta في docs) |
| أُعيد التحقق منه في هذا التقرير | `apksigner` على `base.apk` للعادية وBusiness وكل الحزم المقسّمة المحلية؛ شهادة v1 عبر `keytool`؛ شهادة الشفافية البرمجية عبر `openssl`؛ ثوابت الانتهاء وترتيب الأولوية في smali ‏`X/0A7` / `X/09v`؛ أعداد أذونات manifest؛ مستويات SDK في `apktool.yml` |
| حزمة Business المحلية | تحتوي `base` و`split_config.arm64_v8a` و`split_config.xxhdpi` فقط (دون `split_i18n_de`) |
