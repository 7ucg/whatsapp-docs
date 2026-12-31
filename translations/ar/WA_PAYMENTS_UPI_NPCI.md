<!-- src-sha1: 6dda55a1480a1ef38d40b7d1c70b9396be87acfb -->
# WhatsApp المدفوعات: UPI وقواعد NPCI OTP والمكتبة المشتركة — Full RE Report
**الإصدار:** 2.27.2.2 | **التاريخ:** 2026-12-31
**النطاق:** مجموعة أصول مكتبة NPCI المشتركة (CL) (`version*.properties` و`validation.properties` و`cl-messages_en_us.properties` و`cl-app`/`cl-util`)، وقوالب الحقول المبنية على أجزاء base64 وفك ترميزها، وباني `salt` المكتوب ثابتًا، وتعدادات `credType` ورموز أخطاء CL، وصيغ كتل بيانات الاعتماد/التحدّي، ومجموعة قواعد القراءة التلقائية لـ OTP (`npci_otp_rules.json`، بجيليها) ومستهلكيها، والتطوّر عبر الإصدارات (2.26.34.4 → 2.26.49.6 → 2.27.2.2)، ومحتويات بناء Business

---

## 1. نظرة عامة

إدخال PIN الخاص بـ UPI الهندي ومعالجة بيانات اعتماد البنك مفوَّضان إلى مكتبة مضمَّنة تملكها NPCI تحت `org.npci.upi.security.*` (الـ "CL"). يغطي هذا التقرير **أصول بيانات** CL و**صيغ كتل بيانات الاعتماد/OTP** التي تستهلكها وتنتجها. ميزة المدفوعات الأوسع (رسائل proto والمسارات وعمليات GraphQL وبنية AIDL وتشفير ربط الجهاز والأعلام) موجودة في `WA_PAYMENTS.md` (الأقسام 3 و6 و10)؛ ويضيف هذا التقرير فقط ما ينقص ذلك التقرير ولا يعيد ذكره. معرّفات doc_ids الخاصة بعمليات `Upi*` موجودة في `WA_GRAPHQL_MEX_IDS.md`.

| القطعة | الموقع (2.27.2.2) | الدور | المستوى |
|---|---|---|---|
| قوالب الحقول | `assets/version.properties` (14 مفتاحًا)، `assets/version_cl_1.5.properties` (10 مفاتيح) | أجزاء base64 من قوالب الرسائل `{[field]\|[field]\|...}` | `found` (فك الترميز)، منطق الاختيار `unknown` |
| التحقق من المدخلات | `assets/validation.properties` | 3 تعابير نمطية فعّالة + تصنيف أغنى معلَّق | `found` |
| حزمة السلاسل | `assets/cl-messages_en_us.properties` (2083 B) | 7 تسميات payinfo و3 رسائل تحقق ونص أخطاء `l05`–`l32` | `found` |
| ملفات فارغة | `assets/cl-app.properties` (0 B)، `assets/cl-util.properties` (4 مفاتيح فارغة) | عناصر نائبة | `found` |
| قواعد OTP | `assets/npci/npci_otp_rules.json` (636 B، 7 قواعد) | مجموعة تعابير نمطية للمرسِل/المُشغِّل/OTP في الرسائل النصية | `found` |
| الجيل القديم | `assets/cl18/*` (نسخ أقدم من كل ما سبق + ملف OTP بخمس قواعد) | جيل CL أقدم، مرآة المستهلك `com.whatsapp.npci.cl18.*` | `found` |
| المحمِّل | `org.npci.upi.security.pinactivitycomponent.OooOOOO` | يقرأ ملفات `.properties` الخاصة بـ `cl-app` و`validation` و`version`، و`cl-messages_` + اللغة | `found` |
| باني Salt | `...pinactivitycomponent.o0000O00` | يضم حقول الدفع بالفاصل `\|` من JSON حزمة `salt` | `found` (البنية) |
| باني التحدّي | `...pinactivitycomponent.o000000O` | كتل ببادئات `2.3-v1.8\|` و`2.3.lite-v1.8\|` و`2.4.token-v1.9_v1\|` | `found` (البادئات) |
| واجهة PIN/OTP | `...pinactivitycomponent.GetCredential` | يبني JSON بيانات الاعتماد، ويخزّن نوع OTP مؤقتًا | `found` |
| مستهلك OTP | `...pinactivitycomponent.o000O0O0` | يطبّق قواعد OTP | `found` |

معرّفات الأصناف المبهمة هي معرّفات 2.27.2.2 ما لم توسم بخلاف ذلك. أدلة research archive من الإصدارات الأقدم موسومة (الأصول الخام 2.26.34.4، إعادة التحقق 2.26.49.6). كل التحليل ساكن (قراءة أصول، سلاسل smali)؛ لم يُلتقط شيء على الشبكة ولم يُشغَّل شيء. أما هل يربط مسار الدفع الجيل العلوي أو `cl18` وقت التشغيل فهو `unknown`.

---

## 2. جرد الأصول لكل بناء

### 2.1 المستهلك 2.27.2.2 (`found`)

| الملف | المستوى الأعلى | `cl18/` | ملاحظات |
|---|---|---|---|
| `cl-app.properties` | 0 B | 0 B | فارغ |
| `cl-util.properties` | 11 B (المفاتيح `1`–`4`، قيم فارغة) | 14 B | بلا محتوى |
| `validation.properties` | 570 B | 585 B (CRLF) | كلاهما مطابق المحتوى لنسخة بحث 2.26.34.4 (الفرق بعد إزالة CR فارغ) |
| `version.properties` | 1014 B، **14 مفتاحًا** | 624 B، 10 مفاتيح | المفاتيح 1–10 متطابقة بين الجيلين (`cl18` بلا سطر جديد أخير)؛ المفاتيح 11–14 في المستوى الأعلى فقط |
| `version_cl_1.5.properties` | 577 B، 10 مفاتيح | غير موجود | يختلف عن `version.properties` في المفتاح `4` فقط |
| `cl-messages_en_us.properties` | 2083 B | 2041 B | السطر `l30` فقط يختلف (6 مقابل 15 قيمة `credType`) |
| `npci/npci_otp_rules.json` | 636 B، 7 قواعد | 490 B، 5 قواعد | القسم 8 |

### 2.2 Business 2.27.2.2 (`found`)

| الفحص | النتيجة |
|---|---|
| أصول CL في `assets/` | `version_cl_1.5.properties` فقط (مطابق بايت ببايت لملف المستهلك) |
| `validation.properties` و`cl-messages` و`cl18/` و`npci/` | غير موجودة |
| مراجع smali إلى `org/npci` | لا شيء |
| حالة Business في 2.26.49.6 | لم تُفحص (`unknown`) |

لذلك لا يحمل Business بيئة تشغيل CL في هذا البناء؛ وكود UPI الهندي لديه هو الحزمة المنفصلة `payments.indiaupi.smb.*` (انظر `WA_PAYMENTS.md` القسم 3).

---

## 3. `version.properties`: قوالب الأجزاء

### 3.1 الترويسة (`found`، 2.26.34.4 و2.27.2.2 متطابقان)

```
# Created By - Abhishek Shaw
# This will add salt to the message vaes on the ordering as per version number
#1.0=[txnId]|[commonLibraryVersion]|[componentMessage]|[txnAmount]|[randomNumber]
#1.0=[txnId]|[commonLibraryVersion]|[componentMessage]|[deviceId]|[appId]
# Changed Number 4
```

سطرا `1.0=` المعلَّقان يصفان ترتيب حقول أقدم (`commonLibraryVersion` و`componentMessage` و`randomNumber`) لم يعد يطابق الحمولة المرمَّزة؛ وملاحظة "Changed Number 4" تتسق مع تعديل الحمولة بعد كتابة التعليقات (`inferred`). توسيع "Common Library" هو `inferred` من النص الحرفي `[commonLibraryVersion]` وتسمية `CLRemoteService`/`cl-`؛ لا توجد سلسلة تهجّئه صراحة.

### 3.2 المفاتيح 1–10: شرائح بإزاحات من سلسلة base64 واحدة (`found`، أُعيد إنتاجها في 2.27.2.2)

المفاتيح 1–10 ليست قطعًا متسلسلة. كل منها سلسلة جزئية مطابقة تمامًا من base64 للقالب أدناه عند الإزاحات المبيّنة (10 من 10 تطابق، فُحصت بسكربت مقابل ملف 2.27.2.2؛ وهي نفس إزاحات فك ترميز بحث 2.26.34.4):

```
{[txnAmount]|[txnId]|[payerAddr]|[payeeAddr]|[appId]|[mobileNumber]|[deviceId]|[credType]}
```

| المفتاح | الإزاحة في base64 | فك الترميز المستقل (بحث 2.26.34.4) |
|---|---|---|
| 1 | 0 | `{[txnAmount]\|[txnId]\|[payer` |
| 2 | 58 | UTF-8 غير صالح |
| 3 | 33 | UTF-8 غير صالح |
| 4 | 85 | UTF-8 غير صالح (ذيل `...[deviceId]\|[credType]}`) |
| 5 | 39 | خطأ في الطول |
| 6 | 76 | `ileNumber]\|[dev` |
| 7 | 36 | `Addr]\|[payeeAddr` |
| 8 | 15 | خطأ في الطول |
| 9 | 49 | خطأ في الطول |
| 10 | 5 | خطأ في الطول |

ضم المفاتيح 1→10 لا يعيد بناء السلسلة (نص سليم متداخل مع بيانات ثنائية، نتيجة سلبية `found`). أي الشرائح تُختار وقت التشغيل وبأي ترتيب هو `unknown`: المحمِّل `OooOOOO` قُرئ فقط حتى استدعاء `Properties.getProperty`، ولم يُتتبَّع مستهلك الأجزاء.

### 3.3 المفاتيح 11–14 (`found`)

| المفتاح | المحتوى | حالة فك الترميز |
|---|---|---|
| 11 | `mVyXXxbZGV2aWNlSWRdfFtlUnVwZWVXYW` | شريحة من قالب نسخة eRupee، الإزاحة 85 |
| 12 | `xsZXRBZGRyZXNzXXxbY3JlZFR5cGVdfQ` | شريحة من القالب نفسه، الإزاحة 118 (تبدأ حيث ينتهي المفتاح 11) |
| 13 | base64 كاملة، مع حشو | `{[txnId]\|[txnAmount]\|[appId]\|[deviceId]\|[mobileNumber]\|[credType]\|[payeeAddr]\|[payerAddr]\|[purposeCode]\|[initiationMode]\|[txnTimestamp]}` |
| 14 | base64 كاملة، بلا حشو | `{[txnAmount]\|[txnId]\|[payerAddr]\|[payeeAddr]\|[appId]\|[mobileNumber]\|[deviceId]\|[credType]\|[txnTimestamp]}` |

ضم المفتاحين 11 + 12 (مع حرف أول وهمي واحد للوصول إلى حد 4 أحرف) يفك إلى `er]|[deviceId]|[eRupeeWalletAddress]|[credType]}` (`found`). وهما شريحتان من القالب ذي الحقول الثمانية مع إدراج `[eRupeeWalletAddress]` قبل `[credType]`، وبإزاحات تطابق `{[txnAmount]|[txnId]|[payerAddr]|[payeeAddr]|[appId]|[mobileNumber]|[deviceId]|[eRupeeWalletAddress]|[credType]}` (`inferred` كقالب كامل؛ الذيل فقط مفكوك مباشرة).

### 3.4 `version_cl_1.5.properties` (`found`)

نفس الترويسة والمفاتيح كما في `version.properties`، عدا أن المفتاح `4` أقصر (`mVyXXxbZGV2aWNlSWRdfQ==`). تطابق الأجزاء العشرة جميعها سلاسل جزئية من القالب **بدون** `[credType]` عند الإزاحات نفسها:

```
{[txnAmount]|[txnId]|[payerAddr]|[payeeAddr]|[appId]|[mobileNumber]|[deviceId]}
```

يضمّن اسم الملف إصدار CL وهو `1.5`؛ واسم المجلد `cl18` يوحي بـ CL 1.8 (`inferred`؛ وبادئة التحدّي `2.3-v1.8` في القسم 7.2 تدعم ذلك). أما هل `version_cl_1.5` خيار احتياطي أو هدف تراجع أو وزن ميت فهو `unknown`. وهو أصل CL الوحيد الذي يشحنه Business.

### 3.5 مفردات الحقول

| الحقل | في القالب ذي 8 حقول | في المفتاح 13 | في المفتاح 14 | في باني salt `o0000O00` (القسم 4) |
|---|---|---|---|---|
| `txnAmount` | نعم | نعم | نعم | نعم |
| `txnId` | نعم | نعم | نعم | لا (يُمرَّر كوسيط، `inferred`) |
| `payerAddr` / `payeeAddr` | نعم | نعم | نعم | نعم |
| `appId`, `mobileNumber`, `deviceId` | نعم | نعم | نعم | نعم |
| `credType` | نعم | نعم | نعم | لا (وسيط، `inferred`) |
| `txnTimestamp` | لا | نعم | نعم | نعم |
| `purposeCode`, `initiationMode` | لا | نعم | لا | لا |
| `eRupeeWalletAddress` | المفتاحان 11/12 فقط | لا | لا | نعم |
| `accountRef`, `payerLiteAccNumber`, `tokenDetails`, `bioAuthRef`, `random` | لا | لا | لا | نعم |

---

## 4. باني `salt` المكتوب ثابتًا (`o0000O00`، 2.27.2.2، البنية `found`)

تقرأ `o0000O00.OooO00o(Context, String, String, String)` JSON حزمة `salt` (المفاتيح مذكورة أدناه) وتبني سلسلة واحدة مضمومة بالفاصل `|`. قُرئت من smali (دون decompile)، لذا فإن ربط السجلات بالحقول `inferred` من ترتيب التعليمات.

| الخطوة | التفصيل |
|---|---|
| الحقول المقروءة من JSON `salt` | `txnAmount` و`appId` و`deviceId` و`mobileNumber` و`payerAddr` و`payeeAddr` و`accountRef` و`payerLiteAccNumber` و`txnTimestamp` و`eRupeeWalletAddress` و`random` (سلاسل، `optString`)؛ `tokenDetails` (JSONObject)؛ `bioAuthRef` (سلسلة) |
| الضم | `StringBuilder` يبدأ بوسيطين نصيين (لم تُتتبَّع هويتهما)، ثم كل حقل غير فارغ متبوعًا بـ `\|` |
| ترتيب الإلحاق (`inferred` من السجلات) | `appId` و`mobileNumber` و`deviceId` و`payerAddr` و`payeeAddr` و`txnAmount` و`accountRef` و`payerLiteAccNumber` و`txnTimestamp` و`eRupeeWalletAddress` و`tokenDetails` (إن لم يكن فارغًا) و`bioAuthRef` |
| الذيل | يُحذف `\|` الأخير عندما يكون آخر حرف |
| `random` | يُقرأ لكن لا يُلحق في هذا المسار (`inferred`) |
| التسليم | تُمرَّر النتيجة مع قيم التطبيق/الثقة إلى `o000oOoO.OooO00o(String,String,String,String)` |

هذا الترتيب المكتوب ثابتًا يختلف عن قوالب `version.properties` (التي تبدأ بـ `txnAmount`). أما كيف ترتبط القوالب بهذا الباني (قالب يُختار بحسب إصدار CL مقابل قالب غير مستخدم في هذا المسار) فهو `unknown`. لا تساوِ قوالب الأصول بترتيب salt على السلك.

مسار JSON ثانٍ لكل بيانات اعتماد في `GetCredential` (`OooO00o` حول النص الحرفي `{ "version": "1.0", "credType": "`) يقرأ `txnAmount` و`payerAddr` و`payeeAddr` و`mobileNumber` و`appId` و`deviceId` و`txnTimestamp` و`bioAuthRef` بقيمة افتراضية `""` وفاصل `|` (سلاسل `found`؛ الترتيب المجمَّع لم يُتتبَّع).

---

## 5. `validation.properties` (`found`)

| المفتاح | القيمة |
|---|---|
| `validation.alpha.regex` | `^[a-zA-Z]+$` |
| `validation.num.regex` | `^[0-9]+$` |
| `validation.alphanum.regex` | `^[a-zA-Z0-9]+$` |

تصنيف معلَّق (غير فعّال) مع `[min]`/`[max]` تُستبدلان وقت التشغيل: `a=^[a-zA-Z]{[min],[max]}+$` و`an=^[a-zA-Z0-9]{[min],[max]}+$` و`ans=^[a-zA-Z0-9!@#$%^&*()_-]{[min],[max]}+$` و`ns=^[0-9!@#$%^&*()_-]{[min],[max]}+$` و`n=^[0-9]{[min],[max]}+$`. تعليق الترويسة يقول إن الملف "is read by the component and the validation is imposed based on that" (`found`). استخدام المتغيرات المحدَّدة بحدود في مواضع أخرى وقت التشغيل `unknown`. الملف `cl18/validation.properties` (585 B، نهايات أسطر CRLF) مطابق المحتوى لملف المستوى الأعلى (570 B) بعد إزالة CR (`found`، الفرق فارغ).

---

## 6. `cl-messages_en_us.properties`

### 6.1 التسميات ورسائل التحقق (`found`)

| المفتاح | النص |
|---|---|
| `payinfo.payeename.label` | Payee Name |
| `payinfo.note.label` | Note |
| `payinfo.refid.label` | Ref Id |
| `payinfo.refurl.label` | Ref Url |
| `payinfo.account.label` | Account No. |
| `payinfo.txnamount.label` | Amount |
| `payinfo.mobilenumber.label` | Registered Mobile No. |
| `validation.alpha.error.message` | Should be alphabets only |
| `validation.num.error.message` | Should be numeric only |
| `validation.alphanum.error.message` | Should be blend of alphabets & numeric only |
| `validation.error.displaymessage` | Technical Issue, please try after some time |

### 6.2 جدول أخطاء CL من `l05` إلى `l32` (`found`)

رموز `L` المشار إليها في `o0000O00` (2.27.2.2، عدّ const-string): `L06`–`L17` و`L24` و`L25` و`L27`–`L32`، إضافة إلى `L40`. الرموز `L05` و`L18`–`L23` و`L26` غير مشار إليها في ذلك الصنف (لم تُبحث الأصناف الأخرى، فاستخدامها `unknown`).

| الرمز | الرسالة | مشار إليه في `o0000O00` |
|---|---|---|
| l05 | Technical Issue, please try after some time | لا |
| l06 | Key Code has not been provided in input | نعم |
| l07 | Error while parsing Key Code from input | نعم |
| l08 | XML Payload has not been provided in input | نعم |
| l09 | Error while parsing XML Payload from input | نعم |
| l10 | Error while parsing Controls from input | نعم |
| l11 | Error while parsing Configuration from input | نعم |
| l12 | Salt has not been provided in input | نعم |
| l13 | Error while parsing Salt from input | نعم |
| l14 | Error while parsing Pay Info from input | نعم |
| l15 | Error while parsing Locale from input | نعم |
| l16 | Unknown error occurred | الرمز فقط (`L16`، بلا مفتاح رسالة) |
| l17 | Trust has not been provided | نعم |
| l18 | Mandatory salt values have not been provided | لا |
| l19 | Error while parsing mandatory salt values | لا |
| l20 | Trust is not valid | لا |
| l21 | Need to initialize first | لا |
| l22 | Valid SecurePinUrl missing from Cred Allowed | لا |
| l23 | Invalid response received from issuer bank for ATM Pin | لا |
| l24 | CredType is missing | نعم |
| l25 | Invalid credType combination.Allowed-[pay,reqBalChk] or [collect,reqBalChk] | نعم |
| l26 | CredType - reqBalChk is missing supporting types.Allowed-[pay,reqBalChk] or [collect,reqBalChk] | لا |
| l27 | CredType and TransactionId should be an array | نعم |
| l28 | TransactionId count is not same as CredType | نعم |
| l29 | TransactionId can not be same | نعم |
| l30 | Invalid cred type. Supported-[...] (القسم 6.3) | نعم |
| l31 | Transaction Id is missing | نعم |
| l32 | Invalid Controls combo received. | نعم |
| `L40` | `Lite or Biometric key not found` (نص حرفي في الكود، **بلا** مفتاح حزمة) | نعم (جديد مقابل حزمة 2.26.34.4) |

شروط الإطلاق المرئية في الدالة نفسها (`inferred` من فحوص `String.contains`، دون decompile لتدفق التحكم): يُطلَق `L32` عندما تحتوي سلسلة controls على `AADHAAR` و`ATMPIN` معًا؛ ويُطلَق `L40` عندما تحتوي على `BIOAUTH` أو `ARQC` أو `IDENTITY` ولا يوجد مفتاح `NPCI-LITE`. أما بقية المُطلِقات (ما يرفع `L25` و`L28` إلخ) فلم تُتتبَّع.

### 6.3 قيم `credType` حسب الجيل (`found`)

| `credType` | حزمة `cl18` (6 قيم) | حزمة المستوى الأعلى (15 قيمة) |
|---|---|---|
| `setMpin` | نعم | نعم |
| `changeMpin` | لا | نعم |
| `pay` | نعم | نعم |
| `collect` | نعم | نعم |
| `reqBalChk` | نعم | نعم |
| `reqBalEnq` | نعم | نعم |
| `mandate` | لا | نعم |
| `binding` | نعم | نعم |
| `kyc` | لا | نعم |
| `setTpin` | لا | نعم |
| `changeTpin` | لا | نعم |
| `logs` | لا | نعم |
| `clsync` | لا | نعم |
| `walletsync` | لا | نعم |
| `mandateUpiLite` | لا | نعم |

قواعد التركيب من `l25`/`l26` (نص رسالة `found`): يجب أن يصاحب `pay` أو `collect` القيمة `reqBalChk`؛ و`credType` و`TransactionId` مصفوفتان متساويتا الطول بمعرّفات معاملات متمايزة (`l27`–`l29`). لم يُتتبَّع كود التطبيق. القيم الجديدة تقابل ميزات موثقة في مواضع أخرى: `mandate` (تفويضات UPI) و`setTpin`/`changeTpin`/`mandateUpiLite` (UPI Lite، انظر `WA_PAYMENTS.md` القسم 4) و`walletsync` وحقل قالب eRupee (مسار CBDC، نوع الخدمة `ERUPEE`، القسم 7.2). أما ربط `credType` بعمليات GraphQL محددة فغير مثبت (`unknown`).

---

## 7. كتل بيانات الاعتماد والتحدّي كما وُجدت

### 7.1 حزمة الإدخال إلى `GetCredential` (`found`، المفاتيح نفسها في الجيلين)

| مفتاح الحزمة | المحتوى |
|---|---|
| `keyCode` | رمز مفتاح NPCI (الخطأ `l06`/`l07` إن كان مفقودًا/غير قابل للتحليل) |
| `keyXmlPayload` | حمولة XML للمفتاح العام لـ NPCI (`l08`/`l09`) |
| `controls` | JSON ضوابط بيانات الاعتماد (`l10`؛ تُفحص التركيبات، `L32`/`L40`) |
| `configuration` | إعدادات الواجهة/السلوك (`l11`) |
| `salt` | JSON حقول الدفع في القسم 4 (`l12`/`l13`/`l18`/`l19`) |
| `payInfo` | حقول العرض لسلاسل `payinfo.*.label` (`l14`) |
| `trust` | رمز الثقة (`l17`/`l20`) |
| `languagePref` | اللغة (وأيضًا التفضيل `org.npci.upi.language.pref`؛ `l15`) |

أدوار `keyCode`/`keyXmlPayload`/`trust` تتبع مفردات NPCI ونص الأخطاء؛ ولم تُفحص الحمولات (`inferred`).

### 7.2 بادئات سلاسل التحدّي/بيانات الاعتماد في `o000000O` (2.27.2.2، نصوص `found`)

| البادئة الحرفية | نص الخدمة/الوضع القريب منها | المعنى (`inferred`) |
|---|---|---|
| `2.3-v1.8\|` | `initial` و`rotate` و`DS` و`BIOAUTH` | تحدّي/بيانات اعتماد CL القياسية في UPI، وسم البروتوكول |
| `2.3.lite-v1.8\|` | `Lite` و`NPCI-LITE` | متغيّر UPI Lite |
| `2.4.token-v1.9_v1\|` | `JweToken` و`Token` | متغيّر الرمز (تسمية CL 1.9) |
| (بلا بادئة حرفية) | `NPCI-ERUPEE` | نوع خدمة eRupee، أنواع `CLServices` هي `UPI`/`ERUPEE` حسب `WA_PAYMENTS.md` القسم 6.4 |

يحتوي `o000000O` أيضًا أسماء حقول JSON هي `txnId` و`credential` والتعبير النمطي `\{([^}]*)\}`. يحمل الجيل القديم الوسم العادي `2.3-v1.8|` (`X.UbX.getChallenge` و`X.VMx`، انظر `WA_PAYMENTS.md` القسم 6.4). خطوات التشفير/التوقيع خلف كل بادئة لم يُعد تتبعها هنا (تشفير ربط الجهاز: `WA_PAYMENTS.md` القسم 6.2).

### 7.3 JSON لكل بيانات اعتماد ومفتاح الجهاز (`GetCredential`، نصوص `found`)

قالب سلسلة كتلة مفتاح الجهاز (مجمَّع من نصوص حرفية في `GetCredential.OooO00o(String,String,String)`، والنتيجة تُحوَّل بمساعد base64 هو `X.ClE.A1B`):

```json
{ "version": "1.0", "credType": "<credType>", "ki": "<ki>", "owner": "DEVICE-OS", "keyValue": "<key>", "keyType": "ECwithSPEC256r1", "timestamp": "<ts>" }
```

| الحقل | القيمة | المستوى |
|---|---|---|
| `version` | `"1.0"` | `found` |
| `owner` | `"DEVICE-OS"` | `found` |
| `keyType` | `"ECwithSPEC256r1"` (مفتاح EC P-256، وليس مفتاح ربط الجهاز RSA-2048 في `WA_PAYMENTS.md` 6.2) | نص `found`؛ وما يحمله `keyValue` هو `inferred` (مفتاح عام، base64) |
| `ki`, `timestamp` | سلاسل من المستدعي | خانات `found`، الدلالات `inferred` |

يظهر نص حرفي ثانٍ `{ "version": "1.0", "credType": "` بعد نحو 1000 سطر في الصنف نفسه (تجميع بيانات الاعتماد بحقول salt من القسم 4)؛ ولم يُقرأ حتى نهايته (الشكل الكامل `unknown`).

نصوص حرفية أخرى في النشاط نفسه (`found`): حقول إدخال التحكم `type` و`subtype` و`dLength`؛ قيم `subtype` وهي `MPIN` (مع `setMpin`) و`NMPIN` (مع `changeMpin`) تظهر بجوار سلاسل نوع بيانات الاعتماد (الارتباط `inferred`)؛ `OTP` و`TRIGGER_OTP` و`SMS`؛ مفاتيح إعداد إعادة إرسال OTP `resendIssuerOTPFeature` و`issuerResendOTPLimit` و`resendAadhaarOTPFeature` و`aadhaarResendOTPLimit`؛ `mandateSubType`؛ `CredAllowed` (يوضع على JSON controls في `o0000O00`).

---

## 8. قواعد القراءة التلقائية لـ NPCI OTP

### 8.1 ملفان، مخطط واحد (`found`)

مخطط كل قاعدة: `sender` (مصفوفة تعابير نمطية) و`message` (مُشغِّل تعبير نمطي/سلسلة جزئية) و`otp` (تعبير نمطي). كل قاعدة في الملفين لها `sender: ["[a-zA-Z]+"]` و`otp: "\\d{6}"`؛ ولا يختلف سوى `message`. لا تظهر أرقام هواتف أو أسماء بنوك أو رموز قصيرة في أي من الملفين.

| # | مُشغِّل `message` | `cl18/` (490 B، 5 قواعد) | المستوى الأعلى (636 B، 7 قواعد) | الترتيب في المستوى الأعلى |
|---|---|---|---|---|
| 1 | `.*OTP for Aadhaar.*` | نعم (الموضع 5) | نعم | 1 |
| 2 | `is your OTP` | نعم (1) | نعم | 2 |
| 3 | `OTP is` | نعم (2) | نعم | 3 |
| 4 | `OTP for UPI` | لا | نعم (جديدة بحلول 2.26.49.6) | 4 |
| 5 | `UPI PIN` | لا | نعم (جديدة بحلول 2.26.49.6) | 5 |
| 6 | `one time password is` | نعم (3) | نعم | 6 |
| 7 | `is your one time password` | نعم (4) | نعم | 7 |

ملف 2.26.34.4 (5 قواعد) يساوي نسخة `cl18` (`found`، research archive). لم يتغير الأصل بين 2.26.49.6 → 2.27.2.2. القواعد 1 و4–5 هي الوحيدة بصيغة تعبير نمطي صريحة (أحرف `.*` في القاعدة 1)؛ والبقية سلاسل جزئية حرفية تُحلَّل أيضًا كتعابير نمطية.

### 8.2 المستهلكون (`found`)

| الجانب | القديم `com.whatsapp.npci.cl18.org.npci.upi.security.pinactivitycomponent.u` (+ `s`) | الجديد `org.npci.upi.security.pinactivitycomponent.o000O0O0` |
|---|---|---|
| مسار الأصل | `"cl18/npci/"` + `"npci_otp_rules.json"` | `"npci_otp_rules.json"` تُمرَّر إلى `o0000Ooo.OooO00o(String, Context)` التي تضيف `"npci/"` في البداية وتستدعي `AssetManager.open` |
| مفاتيح القاعدة المقروءة | `sender` و`message` و`otp` و`\d{` | `sender` و`message` فقط (لا نص `"otp"` في الصنف) |
| استخراج OTP | التعبير النمطي `otp` للقاعدة (`\d{6}`)؛ طول `i` يمرّره المستدعي يبني `\d{` + `i` + `}` بدلًا منه (إغلاق الباني مستنتج من قراءة 2.26.34.4) | مكتوب ثابتًا `\b(\d{4}\|\d{6}\|\d{8}\|\d{10}\|\d{12})\b`، `Pattern.compile` و`Matcher.find()` و`group(0)` |
| مطابقة المرسِل/الرسالة | `Pattern.compile(regex, 2)` (`CASE_INSENSITIVE`)، `find()` | مثله، عبر `X.UZI.A1T(regex, input)` |
| التصنيف | الجسم يحتوي `Aadhaar`/`AADHAAR` ← التفضيل `otp_type_aadhaar`، وإلا `otp_type_bank` | المفاتيح نفسها؛ ويشار إليها أيضًا في `GetCredential` و`o000OO00$OooO0OO` و`s` القديم |

نتيجة سلوكية (`found`): في المستهلك الجديد يتحكم ملف القواعد فقط في **ما إذا** كانت الرسالة النصية تطابق؛ ومرونة عدد الأرقام (4/6/8/10/12) تأتي من الكود، فـ `\d{6}` في الملفين بيانات ميتة هناك. ملاحظة 2.26.49.6 السابقة كتبت فاصل التبديل بالشكل `/`؛ والنص الحرفي في 2.27.2.2 يستخدم `|` (خطأ نسخ في الملاحظة الأقدم، لا تغيير في البناء).

القواعد مجرد راحة للقراءة التلقائية: يصدر البنك/NPCI رمز OTP، ويُستخرج من جهة العميل فقط ويُخزَّن مؤقتًا في SharedPreferences لواجهة PIN/التسجيل. لا شيء هنا يولّد OTP أو يتحقق منه (`found` لمسار الاستخراج؛ والتحقق من جهة الخادم لدى البنك `inferred`).

### 8.3 Manifest والتقييد

| العنصر | الحالة | المستوى |
|---|---|---|
| `android.permission.RECEIVE_SMS` | مُعلَن (السطر 156 من manifest) | `found` |
| `android.permission.READ_SMS` | غير موجود | `found` |
| هل يغذّي `RECEIVE_SMS` تدفق NPCI، أم يصل OTP بآلية أخرى (مثل واجهة موافقة المستخدم) | لم يُتتبَّع | `unknown` |
| أي حزمة (المستوى الأعلى أو `cl18`) تُختار وقت التشغيل | لم يُتتبَّع | `unknown` |

يحتوي `GetCredential` أيضًا مسار نتيجة OTP المكافئ لـ `AQR`: نصوص `execute` الحرفية في AIDL هي `TRIGGERED_OTP_RESPONSE` / `TRIGGERED_AADHAAR_OTP_RESPONSE` (رابط cl18، والربط `inferred` في `WA_PAYMENTS.md` القسم 6.4).

---

## 9. التطوّر

| العنصر | 2.26.34.4 (بحث research archive) | 2.26.49.6 (إعادة تحقق research archive) | 2.27.2.2 (هذا الفحص) |
|---|---|---|---|
| مفاتيح `version.properties` | 10 | 14 (المفاتيح 11–14 جديدة) | 14، دون تغيير |
| قيم `credType` في `l30` | 6 | 15 | 15 (دون تغيير)؛ و`cl18` يبقى 6 |
| مجلد `cl18/` | غير موجود (الأصول في المستوى الأعلى) | موجود، نسخ قديمة | موجود، `cl18/version.properties` بحجم 624 B |
| قواعد OTP | 5 | 7 | 7 |
| مستهلك OTP | `C0315u` (`smali_classes10`) | `o000O0O0` (`smali_classes11`) + `u` القديم | `o000O0O0` في `smali_classes15`؛ و`u`/`s` القديمان في `com.whatsapp.npci.cl18` موزعان على `smali_classes6/10/13/14/15` |
| محمِّل الخصائص | لم يُحدَّد موقعه | `OooOOOO` (`smali_classes11`) | `OooOOOO` في `smali_classes15`؛ منطق اللغة وبادئة `cl-messages_` في `OooOOOO`، وفتح `cl-messages_en_us.properties` ثابت const في `OooOo00` من نوع الاستثناء |
| إثبات العتاد (`setAttestationChallenge`) في الجيل الجديد | غير متاح | غير متاح | موجود (`WA_PAYMENTS.md` القسم 6.4) |
| أصول CL في Business | لم تُفحص | لم تُفحص | `version_cl_1.5.properties` فقط |

انقسام dex الذي يوجد فيه الصنف يتغير لكل بناء؛ ومعرّفات الأصناف غير ثابتة. أعد الحل عبر السلاسل (`validation.properties` و`npci_otp_rules.json` و`2.3-v1.8|` و`otp_type_aadhaar`) عند الانتقال إلى بناء جديد.

---

## 10. المزالق والفروق الأساسية

| العَرَض / الالتباس | السبب | الحل / ملاحظة |
|---|---|---|
| افتراض أن ترتيب القالب في `version.properties` هو ترتيب salt على السلك | باني salt `o0000O00` يكتب ترتيب حقول مختلفًا ثابتًا (القسم 4) | عامل قوالب الأصول والباني كلًّا على حدة؛ العلاقة `unknown` |
| افتراض OTP من 6 أرقام فقط | المستهلك القديم افتراضيًا `\d{6}`، والجديد يقبل 4/6/8/10/12 رقمًا | استخدم تعبير المستهلك الجديد لـ 2.27.2.2 |
| "5 قواعد OTP" المقتبسة من موضوع research archive لـ 2.26.34.4 | الملف الفعّال فيه 7 قواعد منذ 2.26.49.6؛ وملف القواعد الخمس هو نسخة `cl18` | اذكر لكل جيل |
| افتراض أن قوالب `eRupeeWalletAddress`/`purposeCode` مفكوكة بالكامل | المفتاحان 11/12 يُفكان كذيل فقط؛ و13/14 كاملان | القسم 3.3 |
| معاملة JSON مفتاح الجهاز `ECwithSPEC256r1` كأنه مفتاح الربط RSA | مسارات نصوص حرفية مختلفة؛ و`CN=NPCI_CERT` من نوع RSA-2048 موجود في مستدعيات `X.UZJ.A0l` | `WA_PAYMENTS.md` القسم 6.4 |
| مساواة نص أخطاء CL برموز صادرة عن NPCI | رموز `L` سلاسل داخل المكتبة؛ ولا يعبر حدّ AIDL أي رمز غير القيم المنطقية (`WA_PAYMENTS.md` القسم 12.4) | رسالة من جهة WhatsApp من القيمة المنطقية |
| لغة `cl-messages` | المحمِّل يجرب `cl-messages_` + `Locale.getLanguage()` مع الرجوع إلى `en_US`؛ ولا يُشحن سوى `en_us` (`found`) | اللغات الأخرى `unknown` |

---

## 11. ملاحظات / حدود

- ساكن فقط: قراءة أصول مستهلك 2.27.2.2 وأشجار apktool الخاصة بـ Business، وقراءة const-string/تدفق التحكم في smali. دون decompile لأصناف CL فوق المذكور، ودون التقاط حركة مرور، ودون تشغيل. لا شيء هنا `tested`.
- أُعيد التحقق منه مقابل 2.27.2.2 في هذه الجولة: أحجام الأصول وأعداد المفاتيح، وإزاحات الأجزاء (سكربت)، وفك ترميز المفاتيح 11–14، وفرق حزمة `l` بين الجيلين، وملفات قواعد OTP، ووجود سلاسل المحمِّل/المستهلك، وباني salt `o0000O00`، وبادئات `o000000O`، ونصوص JSON في `GetCredential`، ومجموعة أصول Business.
- لم يُعد التحقق منه (مأخوذ من research archive): النسخ الخام للأصول في 2.26.34.4، ومعرّفات الأصناف ومواقعها لكل إصدار في 2.26.34.4/2.26.49.6؛ وقائمة دوال `CLRemoteService` وتشفير ربط الجهاز (انظر `WA_PAYMENTS.md`)؛ وسلوك `C0315u` في 2.26.34.4.
- سلاسل التأليف في ترويسة الأصل ("Created By - ...") تعليقات حرفية من المصدر ولا تحمل دليلًا إضافيًا.
- لا تُقتبس مفاتيح ولا رموز ولا أرقام هواتف ولا بيانات حسابات؛ ولم تُقرأ قيم `keyCode`/`keyXmlPayload`/`trust`.

| مجهول / غير متحقَّق منه | السبب |
|---|---|
| كيف تُختار أجزاء `version.properties` وتُرتَّب وقت التشغيل | لم يُتتبَّع المستهلك |
| العلاقة بين قوالب الأصول وترتيب salt المكتوب ثابتًا في `o0000O00` | لم تُتتبَّع |
| أي جيل CL (المستوى الأعلى مقابل `cl18`) يربطه مسار الدفع | لم يُتتبَّع |
| أي ملف قواعد OTP يُقرأ وقت التشغيل | لم يُتتبَّع |
| هل يغذّي `RECEIVE_SMS` (لا `READ_SMS`) تدفق OTP | لم يُتتبَّع |
| استخدام `L05` و`L18`–`L23` و`L26` وما يرفع `L25`/`L28`/`L29` | بُحث `o0000O00` فقط |
| الشكل الكامل لـ JSON بيانات الاعتماد خارج كتلة مفتاح الجهاز | النص الحرفي الثاني لـ `credType` لم يُقرأ حتى نهايته |
| قالب base64 الكامل للمفتاحين 11/12 (الرأس غير مفكوك) | شريحة الذيل فقط تُفك |
| ربط `credType` بعمليات GraphQL | لا ربط مثبت |
| حالة أصول CL في Business 2.26.49.6 | لم تُفحص شجرة Business لـ 2.26.49.6 |
| هل نطاق UPI صريح | لا نص حرفي "UPI" في ملفات properties؛ النطاق يقوم على المفردات (`inferred`) |
