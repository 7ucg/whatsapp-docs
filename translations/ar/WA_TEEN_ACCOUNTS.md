<!-- src-sha1: 6d5a694a393f9495d5161e537d7a9c3a77f7c840 -->
# WhatsApp موافقة الراعي على حساب القاصر (Teen Account Sponsor Consent) — Full RE Report
**الإصدار:** 2.27.2.2 | **التاريخ:** 2026-12-31
**النطاق:** حزمة `com.whatsapp.vpc.sponsor` — شاشة مراجعة لولي أمر/راعٍ ("sponsor") لحساب WhatsApp خاص بقاصر ("teen")، نموذج تنقّلها، بوّابة التحقق من العمر من جانب الراعي، شاشات النتيجة الثلاث (موافَق/مرفوض/تعذُّر المراجعة)، أثر `account_deletion_time_ms` عند الرفض، ما هو وما ليس قابلاً للوصول أو مُتعقَّباً سلكياً، إعادة كتابة 2.26.48.10 إلى 2.27.2.2 (مُحث موافقة أصلي، عمليات MEX، رابط دخول Family Center، حزمة جانب القاصر؛ القسم 12)، والتمييز عن نظام الإشراف الوالدي في `WA_MANAGED_ACCOUNT.md`

---

> **ملاحظات الإصدار.** كُتبت الأقسام 1-11 مقابل `2.26.45.10`؛ كل ادعاء تغيّر موسوم ضمنياً `(changed in 2.27.2.2: ...)` / `(2.26.48.10: ...)` والحالة الراهنة المجمَّعة في القسم 12. المعرّفات المشوَّشة (`X/B18`، `X/CaB`، `LX/CvW`، `X/CS*`) هي معرّفات `2.26.45.10` وقد دُوِّرت؛ تُترك كما هي لذلك الإصدار فقط. **أُعيد التحقق في 2.27.2.2 (2026-12-31، ساكناً، مقابل إعادة التحقق 2.27.2.2 في research archive وفحص smali موضعي لشجرتي المستهلك وBusiness):** حالة تصدير البيان، doc_ids لـMEX، مفاتيح التشغيل، تخطيط الحزمة، القيم الحرفية للنطاق. لم يُعاد التحقق: انظر القسم 10.

---

## 1. ما هذا

جديد في `2.26.45.10` (غائب عن الأساس `2.26.41.6`): أربعة أصناف تحت
`com.whatsapp.vpc.sponsor` (changed in 2.27.2.2: الحزمة الآن تدفق أصلي كامل، تسعة أصناف فأكثر عبر عدة ملفات dex بالإضافة إلى حزمة جانب القاصر، انظر القسم 12) تنفّذ قراراً مراجعياً لمرة واحدة يتخذه ولي أمر/راعٍ بشأن
حساب WhatsApp خاص بقاصر — الموافقة عليه، رفضه، أو الإفادة بعدم القدرة على مراجعته. هذا
يختلف بنيوياً عن منتج الإشراف الوالدي الموجود في `WA_MANAGED_ACCOUNT.md`
(القسم 8 أدناه يوضح الفرق)؛ يُقرأ كتبنّي WhatsApp نفس نمط سلامة حساب القاصر
الذي تشحنه Meta أصلاً لـInstagram وFacebook: يجب أن يوافق ولي الأمر
على امتلاك قاصر لحساب من الأساس، مع أثر حذف الحساب عند الرفض.

"VPC" لا يُشرَح في أي مكان من العميل؛ "Verified Parent/guardian Consent" (موافقة ولي الأمر/الراعي المُوثَّقة)
هو القراءة الأكثر منطقية بالنظر إلى شكل الميزة — **مستنتج**، لا توسيع سلسلة مُعثور عليه.

| الكيان | الصنف | الدور |
|---|---|---|
| شاشة الاستضافة | `VpcSponsorActivity` | غير مُصدَّرة، لا `intent-filter` (أُعيد التحقق 2.27.2.2، found)؛ آلية التشغيل غير محسومة في 2.26.45.10 (§6)، (changed in 2.27.2.2: يُبنى `Intent` في الكود وتوجد نشاط رابط Family Center مُصدَّر، §12.3) |
| نموذج العرض | `X/B18` | يحمل معطيات التشغيل المطلوبة، يشغّل بوّابة العمر، يقود التنقّل (معرّف 2.26.45.10؛ changed in 2.27.2.2: `VpcSponsorNavigationViewModel` + `VpcSponsorConsentViewModel` مقروءان، §12.1) |
| موزِّع التنقّل/النتيجة | `X/CaB` | (2.26.45.10؛ لم يعد على مسار هذه الميزة منذ 2.26.48.10) صنف مشترَك (يدعم أيضاً `ConsentFlowActivity` غير المرتبطة للتحقق من العمر و`WamoSubActivity`)؛ الفرع الذي يعالج أحداث `VpcSponsorActivity` هو ما يتعقَّبه هذا التقرير |
| نتيجة الموافقة | `VpcSponsorApprovedFragment` | تُعرض عند الموافقة |
| نتيجة الرفض | `VpcSponsorDeclinedFragment` | تُعرض عند الرفض؛ تعرض العدّ التنازلي للحذف |
| نتيجة تعذُّر المراجعة | `VpcSponsorCannotReviewFragment` | تُعرض عندما يتعذَّر التحقق من الراعي للمراجعة |

جميع النتائج تحليل ساكن للـAPK المفكَّك (فك ترميز smali بـ`apktool`؛ لا تشغيل
jadx كامل لـAPK، وفق ممارسة الأمان في هذا المستودع للبناءات الكبيرة). لا شيء هنا تم التقاطه على
السلك أو تشغيله وقت التشغيل. مستويات الأدلة: **found** = مقروء مباشرة في smali (سلسلة حرفية، حقل،
أو صنف)؛ **inferred** = مُستدَل من بنية الكود دون سلسلة حرفية تُسمّيه؛ **unknown** =
غير محسوم في هذا التمرير.

نفس الأربعة أصناف موجودة، بتماثل بايتي تام في تخطيط الحقل/السلسلة، في
`com.whatsapp.w4b` (WhatsApp Business) `2.26.45.7` — **found** بوجود الصنف؛ لم تُعاد
تتبُّعها بشكل مستقل، يُفترض أن التتبُّع الخاص ببناء المستهلك أدناه ينطبق عليها. (2.27.2.2: يحمل Business `2.27.2.2` نفس أصناف الراعي — Activity، ViewModels للتنقّل/الموافقة، `VpcRequestResolverImpl`، fragments الموافقة/ConfirmAge/Loading/CannotReview/Approved/Declined/NotSaved، ورقة Policies، حوار Unavailable — بالإضافة إلى `vpc/teen` و`vpc/mex`، و`WhatsAppVpcEntryActivity` المُصدَّر؛ **found** بوجود الصنف والبيان فقط، دون تتبُّع.)

---

## 2. نموذج التنقّل

(Changed in 2.27.2.2: يصف هذا القسم نموذج `2.26.45.10`. استُبدل النوع المغلق في `2.26.48.10` بـ`VpcSponsorNavigation` (`LX/5XO`، 9 حالات)؛ وفي 2.27.2.2 دُوِّرت أصناف الحالات مجدداً (`X/5V2`، `X/5V6`، `X/5VB`... اعتباراً من 2.26.49.6) وأصبحت `ConsentNoticeScreen` الآن `ConsentScreen`. انظر §12.2.)

تُقاد الشاشة بنوع وجهة مغلق (sealed)، `LX/CvW` (found بوجود الصنف؛ الواجهة
نفسها لا تحمل سلسلة تُسمّي نفسها)، بسبع تنفيذات مُحدَّدة بسلاسل `toString()` خاصة بها (found، 2.26.45.10):

| الصنف | `toString()` | ماذا تفعل |
|---|---|---|
| `X/CSM` | `"AgeCollectionScreen"` | تحوّل إلى تدفق التحقق من العمر المشترَك عبر التطبيقات التابع لـMeta |
| `X/CSO` | `"ConsentNoticeScreen"` | مُحث الموافقة/الرفض الفعلي — **لا يُعرَض في أي مكان من هذه الحزمة** في 2.26.45.10، انظر §4 (changed in 2.26.48.10/2.27.2.2: استُبدل بـ`ConsentScreen`، يُعرَض أصلياً بواسطة `VpcSponsorConsentFragment`) |
| `X/CSN` | `"ApprovedScreen"` | تعرض `VpcSponsorApprovedFragment` |
| `X/CSS` | `"DeclinedScreen(accountDeletionTimeMs=...)"` | تعرض `VpcSponsorDeclinedFragment`؛ تحمل طابع زمني `long` للحذف |
| `X/CSR` | `"CannotReviewScreen(teenName=...)"` | تعرض `VpcSponsorCannotReviewFragment`؛ تحمل اسم عرض القاصر |
| `X/CSP` | `"ErrorExit"` | تعرض حوار الوسم `vpc_sponsor_error_exit_dialog`، تُنهي النشاط عند الإغلاق |
| `X/CSQ` | `"Exit"` | تُنهي النشاط فوراً |

---

## 3. معطيات التشغيل المطلوبة وبوّابة العمر الخاصة بالراعي

(Changed in 2.27.2.2: لم يعد `vpc_teen_name` و`vpc_account_deletion_time_ms` يردان في أي مكان من شجرة smali أو res أو assets أو البيان (found، سلبي). مفاتيح التشغيل الحالية هي `vpc_request_id` (مطلوب) و`vpc_chat_jid` و`navigation`؛ انتقل اسم القاصر ومعلومات الحذف إلى معطيات fragment. لم تعد البوّابة الثلاثية `ContextualAgeCollectionRepository.A06()` أدناه مُشار إليها من `com.whatsapp.vpc.*` (found، سلبي)؛ تبدأ آلة الحالات الآن بـ`ResolvingRequest`. §12.1-12.2.)

يقرأ باني `X/B18` (found، 2.26.45.10) ثلاثة مفاتيح من حالة النشاط المحفوظة/معطيات
التنقّل، اثنان منها مطلوبان — قيمة غائبة تطرح `IllegalStateException("Required value
was null.")`:

| المفتاح | النوع | ملاحظات |
|---|---|---|
| `vpc_teen_name` | `String` | مطلوب؛ اسم عرض القاصر، يُنسخ لاحقاً إلى حزمة شاشة تعذُّر المراجعة كـ`teen_name` نصي خام |
| `vpc_account_deletion_time_ms` | عدد مُغلَّف (`.longValue()`) | مطلوب الحضور، لكن القيمة المقروءة هنا **تُهدَر** — مؤكَّد بقراءة بايت كود الباني، المتغير المحلي لا يُحفَظ في حقل أبداً. الرقم الذي تعرضه شاشة الرفض فعلياً يأتي من حقل `X/CSS.A00` منفصل يُضبَط لاحقاً، عندما تُنتج نتيجة المراجعة وجهة `DeclinedScreen` |
| `navigation` | قابل للقيمة الفارغة، يُقارَن بـ`X/CSM.A00` | إذا كان موجوداً وليس `AgeCollectionScreen`، يبذر الوجهة الابتدائية مباشرة (مثل تدفق مُستأنَف/مُعاد تشغيله) |

إذا لم تُبذَر أي وجهة ابتدائية، يستدعي `B18`
`Lcom/whatsapp/dobverification/ContextualAgeCollectionRepository;->A06()Ljava/lang/Boolean;` — قيمة منطقية
**قابلة للفراغ** (found):

- **`null`** ← التنقّل إلى `AgeCollectionScreen`. يُشغِّل موزِّع `X/CaB` المشترَك **شاشة تحقق من العمر من Bloks**
  لهذه الحالة — نفس مسار الكود الذي تستخدمه `ConsentFlowActivity` غير المرتبطة لفحوصات العمر وقت التسجيل
  (سطر سجل "ConsentFlowActivity/navigate/launch Bloks age
  verification screen"، مُعثور عليه في الصنف المشترَك، ليس خاصاً بـvpc، لكنه الفرع الذي تصله حالة
  `AgeCollectionScreen` الخاصة بـvpc-sponsor).
- **`true`** ← التنقّل إلى `ConsentNoticeScreen`.
- **`false`** ← التنقّل إلى `CannotReviewScreen(teenName)`.

تُبلِّغ شاشة Bloks عبر
`VpcSponsorActivity.onAgeCollectionResult(ContextualAgeCollectionUsecaseApi$CACResult)` (found،
التوقيع الدقيق؛ أُعيد التحقق 2.27.2.2 عبر واصف مرجع الدالة `X/RhQ` وسجلات `...age collected` / `collected without an age` / `dismissed`؛ لم يُعاد تتبُّع التوجيه حسب النوع الفرعي لـ`CACResult` أدناه مقابل آلة الحالات الجديدة)، معيدة تشغيل نفس القرار الثلاثي من النوع الفرعي `CACResult` بدلاً من قيمة منطقية
عادية: نتيجة تحمل قيمة منطقية تعيد الدخول إلى فرعي `true`/`false` أعلاه؛ نتيجة مُغلقة/محظورة
تُوجَّه إلى `Exit`؛ ونتيجة عدم توفر عمر أو فشل تُوجَّه إلى `ErrorExit`.

**التفسير (مستنتج، لا تسمية له داخل العميل):** يجب على *الراعي* — لا القاصر — أن يمرّ
فحص التحقق من العمر المشترَك عبر التطبيقات التابع لـMeta قبل أن يُعرَض عليه مُحث الموافقة/الرفض. راعٍ
لا يستطيع أو لا يريد إكمال ذلك لا يصل أبداً إلى قرار الموافقة الفعلي؛ بل يُوجَّه إلى
`CannotReviewScreen` أو `Exit` أو `ErrorExit` تبعاً لكيفية انتهاء فحص العمر.

---

## 4. مُحث الموافقة/الرفض لا تعرضه هذه الحزمة (2.26.45.10 فقط)

(Changed in 2.27.2.2: **انعكس الأمر.** منذ `2.26.48.10` أصبح المُحث `VpcSponsorConsentFragment` أصلياً في هذه الحزمة (found، موجود في المستهلك وBusiness 2.27.2.2)، ومنذ `2.26.49.6` رُبط التدفق بعمليات MEX مُسمّاة (§12.4). الخلاصة أدناه صحيحة لـ`2.26.45.10` فقط.)

بقراءة فرع `ConsentNoticeScreen` من `X/CaB` (found، بايت كود دقيق): عند الوصول إلى هذه
الحالة، يُعيد الكود فحص القيمة *الحالية* لـ`StateFlow` التنقّل مقابل `ConsentNoticeScreen`
مجدداً — وإذا استمرت مطابقتها، يُوجَّه فوراً إلى `ErrorExit` بدلاً من عرض أي شيء.
لا يوجد fragment أو نشاط أو تشغيل Bloks مُربوط بهذه الحالة في أي مكان من `com.whatsapp.vpc.sponsor`
أو فرع `X/CaB` المُتعقَّب.

**الخلاصة (مستنتج):** واجهة الموافقة/الرفض الحقيقية التي يتصرف الراعي بناءً عليها غير قابلة للوصول
من كود أصلي في هذه الحزمة. التفسير الأكثر اتساقاً، بالنظر إلى أن بوّابة العمر مُدارة بـBloks أيضاً، هو
شاشة Bloks مُعرَّضة من جهة الخادم تُشغَّل *قبل* بدء `VpcSponsorActivity`، بحيث لا يستقبل هذا النشاط إلا
**النتيجة** — موافَق، مرفوض، أو تعذُّر مراجعة — لعرض الـfragment النهائي المطابق. لم يُعثر على أي اسم
عملية GraphQL/MEX أو معرّف شاشة Bloks لإرسال الموافقة/الرفض نفسه في هذا التمرير. **غير معروف** (2.26.45.10؛ عملية القرار الآن مُسمّاة، §12.4).

---

## 5. شاشات النتيجة النهائية

(Changed in 2.27.2.2: ما زالت الـfragments الثلاثة موجودة. اختفى `account_deletion_time_ms` من الشجرة كلها؛ معطيات fragment الرفض/الموافقة الآن `teen_name` و`shows_account_deletion` (boolean) و`request_scope` و`requester_app` و`requester_account_id` (found، في `X/RTg` و`X/RWz` و`X/OjO`)، لذا قراءة "العدّ التنازلي للحذف" أدناه **غير مؤكدة لـ2.27.2.2**. لم يعد `VpcSponsorCannotReviewFragment` يأخذ `teen_name` منذ 2.26.48.10. fragments الموافقة/الرفض رفيعة (227 سطر smali لكل منها، بلا سلاسل `const-string` حرفية، ومعرّف النفخ عبر استدعاء واجهة). الجدول والنص أدناه يصفان `2.26.45.10`.)

| الشاشة | تقرأ | تعرض | استدعاء شبكة في الـfragment نفسه |
|---|---|---|---|
| `VpcSponsorApprovedFragment` | لا شيء من معطياتها الخاصة | صورة رأسية، نص عنوان/متن، فسحة قابلة للنقر موسومة بـ"manage" داخل المتن، زر "Done" | لا شيء مُعثور عليه |
| `VpcSponsorDeclinedFragment` | `account_deletion_time_ms` (long، حزمة معطيات Fragment، مضبوطة من `CSS.A00`) | صورة رأسية، عنوان، نص متن بوقت الحذف **مُنسَّقاً كسلسلة نسبية/مدة** (عبر `LX/0Fg;->A05(LX/0Fc;J)Ljava/lang/String;`، لا طابع زمني خام)، زر "Done" | لا شيء مُعثور عليه |
| `VpcSponsorCannotReviewFragment` | `teen_name` (String، حزمة معطيات Fragment، مضبوطة من `CSR.A00`) | صورة رأسية، عنوان يُدرج اسم القاصر، نص متن، زر "OK" يُغلق | لا شيء مُعثور عليه |

**ماذا تعني `account_deletion_time_ms` عملياً:** تُنسِّق شاشة الرفض هذه القيمة
عبر مُنسِّق مدة نسبية وتعرضها كـ"وقت متبقٍّ"، أي أنها تُقدَّم للمُشاهِد كـ**عدّ تنازلي**، لا
كإشعار بأن الحذف وقع أصلاً — مُعثور عليه، من استدعاء المُنسِّق. ما إذا كان الرفض يُجدوِل
الحذف فعلياً من جهة الخادم، أم أن الحذف قيد التنفيذ أصلاً بحلول وقت عرض هذه الشاشة، **غير معروف**:
لا fragment في هذه الحزمة يقوم باستدعاء شبكة خاص به؛ القيمة تصل ببساطة كمعطى تشغيل/تنقّل
تعرضه الشاشة.

كل نص متن هذه الشاشات الثلاث (`str5e24`-`str5e2c` في `res/values/strings.xml` لهذا البناء)
نص Lorem-ipsum نائب حرفي — هذا بناء بيتا؛ التخطيط وربط البيانات مُعثور عليهما، النص
النهائي المشحون **غير معروف**. (2.27.2.2: ما زالت شاشات CannotReview وNotSaved وPolicies تستخدم سلاسل Lorem-ipsum، found.)

---

## 6. نقطة الدخول — غير محسومة (2.26.45.10)

(Changed in 2.27.2.2: حُسمت جزئياً. يبني `X/Z1h` و`X/Qrp` `Intent` التشغيل بـ`setClassName("com.whatsapp.vpc.sponsor.VpcSponsorActivity")` — باسم الصنف كسلسلة، وهذا سبب أن البحث السلبي أدناه فاته — ويضعان `vpc_request_id` (و`Qrp` أيضاً `vpc_chat_jid`). يُشير `WhatsAppVpcEntryActivity` المُصدَّر إلى `Z1h`. §12.3. لم تُتعقَّب مستدعيات `Qrp`.)

يُعلَن `VpcSponsorActivity` بـ`android:exported="false"` دون `<intent-filter>` في
البيان (found). بحث على مستوى المستودع عن مفاتيح معطيات التنقّل الحرفية
(`vpc_teen_name`، `vpc_account_deletion_time_ms`) وعن أي إنشاء لـ
`VpcSponsorActivity` خارج أصنافه الأربعة الخاصة وأصناف `X/CaB`/بنية التنقّل المساعدة المشترَكة
لا يُعيد **أي نتائج في أي مكان من شجرة smali المُفكَّكة** — نتيجة سلبية، مُعثور عليها.

**مستنتج:** لا شيء في هذا العميل يبني `Intent` التشغيل ساكناً. التفسير الأكثر منطقية،
بما يتسق مع كيفية عمل التنقّل المدفوع بالدفع في مواضع أخرى من هذا التطبيق، هو إجراء إشعار
مدفوع من جهة الخادم يحل النشاط الهدف ومعطياته الإضافية من بيانات حمولة الدفع وقت التشغيل بدلاً من
موقع استدعاء مُثبَّت في الكود — لكن لم يُحدَّد موزِّع من هذا النوع في هذا التمرير. **غير معروف** كيف يُخبَر
الراعي فعلياً ويُوجَّه إلى هذه الشاشة.

---

## 7. سطح الشبكة

(Changed in 2.27.2.2: يُشير التدفق الآن إلى ثلاث عمليات MEX مُسمّاة، §12.4. العبارة أدناه صحيحة لـ`2.26.45.10`.)

لم يُعثر على أي اسم عملية GraphQL/MEX، أو معرّف شاشة Bloks، أو `xmlns` لـstanza ثنائي في أي مكان
من هذه الحزمة لأي خطوة من التدفق: لا لإخبار الراعي بأن مراجعة معلَّقة، ولا لبوّابة العمر
(مستنتَجة أنها Bloks، لا معرّف شاشة مُلتقَط)، ولا لإرسال الموافقة/الرفض نفسه
(§4)، ولا لما يُحفِّز فعلياً العدّ التنازلي لحذف الحساب عند الرفض. كل ما له شكل شبكي في هذا التدفق
مُستنتَج أنه ينتقل عبر Bloks لا عبر استعلام GraphQL/MEX مُسمّى ودائم — بما يتسق مع كيفية عمل
بقية أدوات التحقق من العمر المشترَكة عبر التطبيقات التابعة لـMeta في هذا العميل — لكن لم يُلتقط
أي معرّف عملية أو شاشة لأي منها.

---

## 8. فروق أساسية

### 8.1 مقابل `WA_MANAGED_ACCOUNT.md` ("Managed account")

| `vpc.sponsor` (هذا التقرير) | `managedaccount.*` / PAA / PMA / PMTA (`WA_MANAGED_ACCOUNT.md` §2-8) |
|---|---|
| **قرار مراجعة لمرة واحدة**: الموافقة، الرفض، أو الإفادة بعدم القدرة على مراجعة حساب قاصر معيَّن | **علاقة إشراف مستمرة** بين حسابين مُسجَّلين بشكل مستقل |
| لا عملية `w:mex` مُعثور عليها في 2.26.45.10 (changed in 2.27.2.2: `VpcRedeemConsent` / `VpcDecideConsent` / `VpcRequestConsent`، §12.4)؛ مستنتَجة أنها Bloks، لا معرّف عملية/شاشة مُلتقَط | تسع عمليات `w:mex` مُسمّاة `ManagedAccount*` بمعرّفات doc_id، مخطط `whatsapp-android-mex` |
| لا سجل علاقة محلي مُعثور عليه في هذه الحزمة | صف `ManagedAccountConnection` محلي (`connectionLid`، `role`، `linkTs`، `connectionPnJid`، ...) |
| الرفض يُنتج أثر `account_deletion_time_ms` على **حساب القاصر نفسه** | فكّ الربط (`ManagedAccountRevokeLinkingMutation`) يُنهي الإشراف؛ لا يُحذَف أي حساب |
| لا تعداد أدوار؛ الراعي مجرد "المُراجِع" | `EnumC08540Ng`: `NONE`/`DEPENDENT`/`SPONSOR`/`SPONSOR_ADMIN` |
| نقطة الدخول غير محسومة في 2.26.45.10؛ النشاط غير مُصدَّر، لا رابط عميق (changed in 2.27.2.2: `WhatsAppVpcEntryActivity` مُصدَّر على `familycenter.meta.com`، §12.3) | نقطة الدخول رابط عميق داخل التطبيق (`ManagedAccountSponsorOnboardingViewModel`) |
| لا تتشارك صنفاً، حزمة، أو سلسلة مع `managedaccount.*`/`pma.*`/`pmta.*` | — |

لا كود في أي من الحزمتين يُشير إلى الأخرى بصنف أو سلسلة (أُعيد التحقق 2.27.2.2: grep على كل مجلدات `com/whatsapp/vpc` لا يجد أي مرجع لـ`managedaccount`؛ عمليات `ManagedAccountAcknowledgeTransitionMutation`/graduation الجديدة لا تستخدمها حزمة الراعي، found سلبي). ما إذا كانت موافقة `vpc.sponsor`
تُنشئ أو تتفاعل بعد ذلك مع علاقة `managedaccount.*` لم يُتعقَّب؛
**غير معروف**.

### 8.2 مقابل إنشاء الحساب العادي

تسجيل WhatsApp العادي (`WA_ACCOUNT_LESS_SURFACE.md` / تدفق OTP القياسي بالـSMS/البريد الإلكتروني) لا يحتوي
خطوة مراجعة من ولي أمر على الإطلاق؛ يُصبح الحساب نشطاً فور إكمال صاحبه نفسه
التسجيل. يُدخِل `vpc.sponsor` بوّابة موافقة خارجية — يحملها شخص مختلف، على
جهاز مختلف — بين مُحفِّز ما (غير محسوم، §6) واستمرار وجود الحساب،
مع أثر حذف يحمله الرفض. ما يُسبِّب بالضبط توجيه حساب إلى حالة مراجعة ولي الأمر
من الأساس (العمر وقت التسجيل، إشارة عمر على الجهاز، إعادة تصنيف لاحقة) لم يُعثر عليه
في هذه الحزمة وهو **غير معروف**.

---

## 9. ملاحظة إمكانية الوصول لـBaileys / velowa

(Changed in 2.27.2.2: توجد ثلاثة doc_ids لـ`VpcXxxConsent` في MEX وحقل رسالة `vpcRequestMessage = 139`، §12.4-12.5؛ أشكال الطلب/الاستجابة `unknown` ولم يُنفَّذ شيء هنا حياً. الفقرة أدناه هي عبارة 2.26.45.10.)

لا شيء في هذا التدفق قابل للوصول من عميل طرف ثالث سلكي فقط. قرار الموافقة/الرفض
نفسه مُستنتَج أنه شاشة Bloks مُعرَّضة من جهة الخادم تعرضها عميل الراعي الأول
نفسه (§4) — لا رسالة، لا IQ، ولا طفرة GraphQL/MEX مُسمّاة يمكن لـvelowa إرسالها أو مراقبتها. بوّابة
التحقق من العمر من جانب الراعي (§3) مُدارة بـBloks أيضاً. لا يوجد doc_id، ولا اسم عملية MEX، ولا
`xmlns` لعقدة ثنائية لأي جزء من هذا التدفق في فهارس هذا البناء. لا شيء هنا يمكن تنفيذه؛
يوجد هذا القسم لتسجيل ذلك صريحاً بدلاً من تركه مُستنتَجاً ضمناً.

---

## 10. المجاهيل

حالة كل صف في 2.27.2.2 في ملاحظات العمود الأيمن؛ الصفوف الموسومة "not re-verified 2.27.2.2" لم يُعاد تتبُّعها. أُضيفت صفوف في النهاية.

| الموضوع | السبب |
|---|---|
| توسيع "VPC" | لم يُشرَح أبداً داخل العميل؛ مستنتَج أنه Verified Parent/guardian Consent |
| ما يُشغِّل `VpcSponsorActivity` ويضبط معطيات تنقّله | لا موقع استدعاء ساكن مُعثور عليه في أي مكان من الشجرة المُفكَّكة؛ غير مُصدَّر، لا intent-filter |
| إرسال الموافقة/الرفض نفسه (عملية الشبكة، معرّف الشاشة) | غير منفَّذ في هذه الحزمة؛ مستنتَج أنه Bloks، لا معرّف مُلتقَط |
| ما إذا كان الرفض يُجدوِل حذفاً من جهة الخادم، أو أن العدّ التنازلي معلوماتي بحت | لا استدعاء شبكة في `VpcSponsorDeclinedFragment`؛ يُفترض أن الحذف بدأ أصلاً من جهة الخادم بحلول وقت عرض هذه الشاشة |
| ما يُوجِّه حساب قاصر إلى مراجعة ولي الأمر من الأساس | غير مُتعقَّب؛ لا شرط مُحفِّز مُعثور عليه في هذه الحزمة |
| العلاقة، إن وُجدت، بـ`managedaccount.*` | لا مرجع ترافقي مُعثور عليه في أي اتجاه |
| النص النهائي المشحون لكل سلاسل `vpc.sponsor` | هذا بناء بيتا يشحن نص Lorem-ipsum نائباً |
| الدلالة الدقيقة لحالات `ContextualAgeCollectionRepository.A06()` الفارغة/الصحيحة/الخاطئة بما يتجاوز "غير معروف/كافٍ/غير كافٍ" | مستنتَجة من مسار التحكم فقط؛ لا أسماء حقل أو تعداد مُعثور عليها |
| الحركة الفعلية | تحليل ساكن فقط؛ لا شيء مُلتقَط أو مُشغَّل وقت التشغيل |
| (2.27.2.2) أشكال الطلب/الاستجابة ومتغيرات `VpcRedeemConsent` / `VpcDecideConsent` / `VpcRequestConsent` | غير قابلة للتحديد ساكناً؛ دلالات العمليات مستنتَجة من الأسماء والقيم الحرفية |
| (2.27.2.2) هل يصبح رمز مسار رابط Family Center هو `vpc_request_id`؛ والمستدعون الكاملون لـ`X/Qrp` | regex و`setClassName` مُعثور عليهما، الربط `inferred`، المستدعون لم يُتعقَّبوا |
| (2.27.2.2) ما الذي حلّ محل بوّابة `ContextualAgeCollectionRepository.A06()`؛ والتوجيه حسب النوع الفرعي لـ`CACResult` | لم يُعاد التحقق في 2.27.2.2؛ لم يعد المستودع مُشاراً إليه من `vpc/` |
| (2.27.2.2) أين انتقل دور `VpcSponsorActionCoordinatorImpl` من جانب المحادثة | الصنف اختفى؛ سلسلة السجل `VpcSponsorActionCoordinator/launchApproval sponsor flow not launched` باقية في `X/RgG`، الدور `inferred` |
| (2.27.2.2) هل ما زال الرفض يعرض عدّاً تنازلياً | معطى الطابع الزمني اختفى، استُبدل بـ`shows_account_deletion` المنطقي؛ لم يُتعقَّب كود fragment الرفض أبعد |
| (2.27.2.2) هل `vpc.teen` و`VpcSponsorNotSavedDialogFragment` ومدخل Family Center جديدة في 2.27.2.2 | لا شجرة 2.26.49.6 متاحة لمقارنة تلك الأصناف |

---

## 11. التدفق (بقدر ما يبلغه الدليل، حالة 2.26.45.10؛ الحالة الراهنة في القسم 12)

```
[Server / push — mechanism unresolved]
   │
   ▼
[VpcSponsorActivity starts] (launch args: vpc_teen_name, vpc_account_deletion_time_ms, navigation)
   │
   ▼
ContextualAgeCollectionRepository.A06() : Boolean?
   │
   ├─ null  ──► [Bloks age-verification screen] ──► onAgeCollectionResult(CACResult)
   │                                                     │
   │                                     ┌───────────────┼───────────────────┐
   │                                     ▼               ▼                   ▼
   │                             boolean payload   dismissed/blocked   no-age / failed
   │                             (re-enter below)      Exit               ErrorExit
   │
   ├─ true  ──► ConsentNoticeScreen
   │                 │
   │                 ▼
   │      [approve/decline prompt — not native to this package; inferred Bloks, unknown op]
   │                 │
   │      ┌──────────┼──────────────────┐
   │      ▼          ▼                  ▼
   │  ApprovedScreen  DeclinedScreen      (re-check of current state == ConsentNoticeScreen
   │      │          (accountDeletionTimeMs)   with no result yet falls to ErrorExit)
   │      ▼                 ▼
   │  VpcSponsorApproved  VpcSponsorDeclined
   │  Fragment ("Done")   Fragment (countdown text, "Done")
   │
   └─ false ──► CannotReviewScreen(teenName) ──► VpcSponsorCannotReviewFragment ("OK")
```

---

## 12. الحالة في 2.27.2.2 (المستهلك وBusiness، ساكن)

أدلة من إعادة التحقق 2.27.2.2 في research archive لـ`Protocols/teen-account-sponsor-consent` بالإضافة إلى فحص smali موضعي للشجرتين. نمت الحزمة على خطوتين: `2.26.48.10` (مُحث موافقة أصلي، نوع تنقّل جديد) و`2.26.49.6` (أسماء أصناف مقروءة، ربط MEX). لا شيء مُختبَر وقت التشغيل.

### 12.1 تخطيط الحزمة (found)

| الصنف (مقروء، غير مُعاد تسميته) | الدور |
|---|---|
| `VpcSponsorActivity` | المضيف؛ `android:exported="false"`، لا intent-filter (أُعيد التحقق، سطر البيان 1767) |
| `VpcSponsorNavigationViewModel`, `VpcSponsorConsentViewModel` | مفاتيح التشغيل `vpc_request_id` (مطلوب)، `vpc_chat_jid`، `navigation`؛ قيم النطاق الحرفية `META`، `WHATSAPP`، `WHATSAPP_META_AI` (changed in 2.27.2.2 مقابل 2.26.49.6: لا قيمة حرفية `META_AI` مجرّدة)؛ `APPROVE`، `REJECT` |
| `VpcRequestResolverImpl` | يحسم المراجعة المعلَّقة: MEX `VpcRedeemConsent`، القيمة الحرفية `REDEEM`، السجلات `VpcRequestResolver/resolve redeem failed reason=`، `...not actionable consents=`، `dpdpConsents` |
| `VpcSponsorConsentFragment`, `VpcSponsorConfirmAgeFragment`, `VpcSponsorLoadingFragment` | مُحث الموافقة الأصلي، تأكيد العمر، التحميل |
| `VpcSponsorApprovedFragment`, `VpcSponsorDeclinedFragment`, `VpcSponsorCannotReviewFragment` | الشاشات النهائية |
| `VpcSponsorPoliciesBottomSheet`, `VpcSponsorNotSavedDialogFragment` (الوسوم `vpc_sponsor_not_saved_dialog_close` / `_try_again`), `VpcSponsorUnavailableDialogFragment` (extra `reason`، الآن في `com.whatsapp.vpc.sponsor`) | ورقة السياسات والحوارات |
| `vpc/mex/*` (`VpcConsentMexKt`, `VpcConsentDecisionClient`), `vpc/teen/*` | عملاء MEX؛ حزمة جانب القاصر (القسم 12.6) |

أصناف الراعي موزَّعة على عدة ملفات dex في 2.27.2.2 (المستهلك `smali_classes{3,4,12,13}`؛ Business `smali_classes{4,5,13}`).

### 12.2 حالات التنقّل (found؛ المعرّفات تُدوَّر مع كل بناء)

الحالات: `ResolvingRequest`، `AgeCollectionScreen`، `ConfirmAgeScreen`، `ConsentScreen`، `ApprovedScreen`، `DeclinedScreen`، `CannotReviewScreen`، `ErrorExit`، `Exit`. الحمولات (2.26.49.6، found؛ لم تُحَلّ مجدداً إلى معرّفات أصناف 2.27.2.2): `ConsentScreen(teenName, showsAccountDeletion, scope)`، `ApprovedScreen(scope)`، `DeclinedScreen(showsAccountDeletion)`، `CannotReviewScreen` بلا حقول. معطيات fragment في 2.27.2.2 (found، `X/RTg` و`X/RWz` و`X/OjO`): `teen_name`، `shows_account_deletion` (boolean)، `request_scope`، `requester_app`، `requester_account_id`. قيمة منطقية تحل محل طابع الحذف الزمني.

### 12.3 مسار الدخول (found؛ ربط الرمز inferred)

| البند | القيمة |
|---|---|
| المدخل المُصدَّر | `com.whatsapp.deeplink.ui.WhatsAppVpcEntryActivity`: VIEW/BROWSABLE، `autoVerify`، `https://familycenter.meta.com/approval/confirm_info_proto/`، meta-data `com.meta.familycenter.vpcrouting.PROTOCOL_VERSION=1` |
| التحقق من المسار | regex `^/approval/confirm_info_proto/([A-Za-z0-9_-]{1,1024})/?$` (`X/VWw`) |
| extras التوجيه المقروءة | `ATTEMPTED_APP_IDS`، `CANDIDATE_ORDER`، `CORRELATION_ID`، `HAND_OFF_COUNT`، `INCOMPLETE_FALLBACK_APP_ID`، `vpc_order`، `vpc_routed`؛ الدلالات غير معروفة |
| `Intent` التشغيل | `X/Z1h`، `X/Qrp`: `setClassName("com.whatsapp.vpc.sponsor.VpcSponsorActivity")` + `vpc_request_id` (`Qrp`: + `vpc_chat_jid`) |
| أُزيل | مرشِّح `whatsapp://dpdp_vpc` من 2.26.49.6: لا `dpdp_vpc` في البيان أو smali أو res |

كون رمز مسار الرابط يصبح `vpc_request_id` **مستنتَج**. إطار DPDP (الهند) **مستنتَج** من القيم الحرفية `INDIA_DPDP` و`dpdpConsents`.

### 12.4 عمليات MEX (found؛ الدلالات inferred)

المخطط `whatsapp-android-mex`، المعرّفات من `assets/whatsapp-android-mex_client_persist_ids.json` (لم تتغير منذ 2.26.49.6، لا عملية Vpc في فرق doc_id بين 2.26.49.6 و2.27.2.2؛ فُحصت موضعياً في 2.27.2.2):

| العملية | doc_id | تستخدمها | الدلالة |
|---|---|---|---|
| `VpcRedeemConsent` | `30279632131623655` | `vpc/sponsor/VpcRequestResolverImpl` | استرداد رمز طلب (inferred، القيمة الحرفية `REDEEM`) |
| `VpcDecideConsent` | `27431173896580682` | `vpc/mex/VpcConsentDecisionClient` | موافقة/رفض (inferred، القيم الحرفية `APPROVE`، `REJECT`) |
| `VpcRequestConsent` | `29459387233691016` | فقط `vpc/teen/VpcTeenConsentRequester` (القيم الحرفية `INDIA_DPDP`، `REQUEST`، `program`، `recipient`)، لا حزمة الراعي | طلب من جانب القاصر (inferred) |

المتغيرات والاستجابات: **غير معروفة**.

### 12.5 بروتو الرسالة

`vpcRequestMessage = 139` (`PW9`: `payloadSchemaVersion`، `scopeHint`، `token`) في بروتو الرسائل المفكَّك التشويش؛ موجود منذ 2.26.48.10، لا تغيير في فرق 2.26.49.6 إلى 2.27.2.2 (found). كيف يستلمه الراعي وصلته بـ`vpc_request_id` **غير معروفتان**.

### 12.6 حزمة جانب القاصر `com.whatsapp.vpc.teen` (found، غير مُتعقَّبة)

`VpcTeenAskParent`، `VpcTeenConsentRequester`، `VpcTeenRecipientRepository`، `VpcTeenActivity` (`.../teen/ui`)، `VpcTeenQrCodeActivity` (`.../teen/qr`)؛ كلا النشاطين `exported="false"`. موجودة في المستهلك وBusiness. هل هي جديدة منذ 2.26.49.6 غير معروف.
