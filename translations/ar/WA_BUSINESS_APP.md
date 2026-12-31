<!-- src-sha1: 7023f792c0ddd3fb87ee94523a4b6f43b40128b1 -->
# WhatsApp تطبيق الأعمال (Business App) — Full RE Report
**الإصدار:** 2.27.2.2 (المستهلك وBusiness، البناء نفسه؛ النقاط الأقدم موسومة مضمَّناً 2.26.37.6 / 2.26.38.10-39.3 / 2.26.45.7-45.10 / 2.26.49.5-49.6) | **التاريخ:** 2026-12-31
**النطاق:** فرق بنيوي بين APK الخاص بـWhatsApp Business (`com.whatsapp.w4b`) ومستهلِك WhatsApp (`com.whatsapp`) عبر خمسة أزواج بناء (من 2.26.37.6 إلى 2.27.2.2) — جذور حزم خاصة بـBusiness، حزمة React Native، فرق المكتبات الأصلية، عدم تماثل فهرس doc_id لـGraphQL/MEX/`www`/`facebook-schema`، فرق الصلاحيات/البيان/الموارد، التكافؤ على مستوى السلك (فضاءات الأسماء، حاوية `Message`)، أسطح المطوّر/التصحيح/المحاكاة الخاصة بـBusiness فقط وبالمستهلك فقط، ميزات Business المُقيَّدة من الخادم والمعطَّلة افتراضياً؛ التمييز عن WhatsApp Business API/Cloud API وعن Managed Account

---

## 1. نظرة عامة

WhatsApp Business تطبيق منفصل (`com.whatsapp.w4b`)، لا وضع تبديل داخل WhatsApp المستهلك. يتشارك نواة بروتوكول Signal، ونقل Noise، ومعظم واجهة الدردشة مع WhatsApp المستهلك، لكنه يشحن مجموعة حزم خاصة به لميزات خاصة بالأعمال فقط، ويحمل تبعية — بيئة تشغيل React Native كاملة — لا يحملها المستهلك على الإطلاق.

يغطي هذا التقرير **التطبيق نفسه** فقط، كفرق APK مقابل WhatsApp المستهلك. هذا محور مختلف عن مفهومين آخرين متعلقين بـ"الأعمال" موثَّقين أصلاً في هذا المستودع:

| المفهوم | ما هو | التقرير |
|---|---|---|
| **تطبيق WhatsApp Business** (هذا التقرير) | APK عميل متمايز (`com.whatsapp.w4b`) يُثبِّته نشاط تجاري على هاتف، بواجهته الخاصة للكتالوج، الوسوم، رسائل الغياب، الإعلانات | هنا |
| **WhatsApp Business API / Cloud API** | بنية تحتية من جهة الخادم تستضيف/تُرحِّل رسائل رقم تجاري، تُستخدم بدلاً من تطبيق Business أو جنباً إلى جنب معه؛ تُشار إليها في أي عميل فقط عبر حقول شهادة الاسم الموثَّق (`host_storage`، `actual_actors`، بادئة المُصدِر `smb:`/`ent:`) ولافتات تعايش `business_state_id` | `WA_MANAGED_ACCOUNT.md` §9 |
| **Managed Account** | حساب مستهلك خاص بقاصر، يخضع لإشراف ولي أمر (`ManagedAccount*`/PAA/PMA/PMTA)؛ غير مرتبط بأي من مفهومي الأعمال، ولا توجد تسمية "managed" لحالة الأعمال | `WA_MANAGED_ACCOUNT.md` §1-8 |

يمكن لنشاط تجاري واحد الجمع بين الثلاثة: تشغيل تطبيق Business على جهاز، مع تفويض أجزاء من حركته إلى مزوِّد Cloud API (التعايش)، في حين يكون حساب الطرف المحاوِر حساب مستهلك عادياً. انظر §9 لكيفية تفاعل هذه المفاهيم.

مصدر الأدلة: فرق ساكن للحزم/الموارد/البيان بين `WA-Business_2.26.45.7.apk` و`WhatsApp_2.26.45.10.apk` (الزوج التجريبي الحالي وقت الفرق، لا مقارنة بين إصدارين متتاليين من نفس التطبيق). لم يُشغَّل فك تجميع jadx كامل لأي من الطرفين (قاعدة أمان صارمة للجلسة)؛ كل النتائج أدناه بمستوى شجرة smali من apktool، JSON للموارد، وبيان مُعاد بناؤه. تتبع المستويات عقد الأدلة الخاص بالبرين `found`/`inferred`/`unknown`.

**تحديث 2.27.2.2 (2026-12-31):** أُعيد فرق التطبيقين على `2.27.2.2` (versionCode `270200200` في كليهما، `com.whatsapp` مقابل `com.whatsapp.w4b`)، ساكن فقط (أشجار apktool لـsmali/الموارد/البيان، واستخراج proto من البرين)؛ لا شيء `tested`. تحتفظ الأرقام أدناه بقيمتها في 2.26.45.x حيث لم يُعَد قياسها، وتحمل وسم `(2.27.2.2: ...)` مضمَّناً حيث أُعيد قياسها. فرق المكتبات الأصلية (§4) وحده تعذَّر تكراره لبناء Business ويبقى عند قيمته في 2.26.45.x. تضيف الأقسام 1.1 و2.4 و4.1 و5.4 و6.1-6.4 و10-12 سلسلة البرين المتمددة عبر الإصدارات للمقارنة بين Business والمستهلك (2.26.37.6، 2.26.38.10 مقابل 2.26.39.3، 2.26.45.10 مقابل 2.26.45.7، 2.26.49.6 مقابل 2.26.49.5، 2.27.2.2) ومسح المطوّر/بيتا/التصحيح في 2.27.2.2؛ جرى التحقق الانتقائي منها مقابل أشجار apktool لـ2.27.2.2 (`debuggable="false"` في البيانين، و`DevSettingsActivity` معلَن في بيان Business، و`MOCK Insights data requires a Debug build` و`sandbox_subdomain` في smali الخاص بـBusiness، و`StartSimulation`/`CoachSimulationMessage`/`SmbVaultExperimentArm`/`WhatsAppGraphQLLogQEExposure` فقط في فهرس `facebook-schema` الخاص بـBusiness).

### 1.1 مقارنة ممتدة عبر الإصدارات — found

قارن البرين خمسة أزواج بناء بشكل ساكن (`Etc/wa-vs-business-comparison.md`، `Etc/wa-vs-business-research/`، `Etc/whats-new-2.26.45.10/business-diff.md`، `Etc/dev-beta-features-2.27.2.2/research/business-vs-consumer.md`). الزوجان 2.26.37.6 و2.27.2.2 فقط من البناء نفسه (`versionCode` متطابق)؛ في البقية يكون المتغيران بناءين مختلفين، فبعض الفروق انحراف بناء لا تباين بين المتغيرين.

| البند (المستهلك / Business) | 2.26.37.6 | 2.26.38.10 / 2.26.39.3 | 2.26.45.10 / 2.26.45.7 | 2.26.49.6 / 2.26.49.5 | 2.27.2.2 |
|---|---|---|---|---|---|
| نوع الزوج | البناء نفسه، `263700603` | مختلط، `263801000` / `263900300` | مختلط | مختلط، `264900606` / `264900503` | البناء نفسه، `270200200` |
| targetSdk | 36 | 36 | غير مسجَّل | 37 | 37 |
| أصناف smali | 101,386 / 110,305 (+8.8 %) | 103,081 / 112,850 (+9.5 %) | غير معدودة (أدلة مسارات الحزم 3,710 / 4,281) | 140,476 / 133,520 (Business أصغر: انحراف بناء) | 139,079 / 146,984 (+5.7 %) |
| عمليات `mex` | 225 / 225 | 225 / 225 | 242 / 242 | 252 / 252 | 260 / 260 |
| عمليات `wamo` | 23 / 23 | 22 / 22 (`doc_id` مشترك واحد منحرف) | 22 / 22 | 22 / 22 | 22 / 22 |
| مدخلات `_client-persist` | 52 / 52 | غير مدرجة | غير مدرجة | 57 / 57 | 57 / 57 |
| عمليات `www` | 208 / 210 | 213 / 214 | 244 / 237 | 278 / 261 | 288 / 270 |
| `www` خاصة بـBusiness / خاصة بالمستهلك | 2 / 0 | 2 / 1 | 4 / 11 | 4 / 21 | 4 / 22 |
| عمليات `facebook-schema` | 15 / 202 | 15 / 211 | 17 / 224 | 17 / 234 | 17 / 241 |
| `facebook-schema` خاصة بـBusiness / خاصة بالمستهلك | 188 / 1 | 197 / 1 | 215 / 7 | 223 / 6 (مُشتقّ) | 230 / 6 |
| `com/whatsapp/*` خاصة بـBusiness / خاصة بالمستهلك (يختلف العدّ بين التمريرات) | 44 / 10 | 43 / 9 | 45 جذراً / غير مدرجة | 48 / 13 | 53 / 14 |
| حقول حاوية `Message` | 110 في كليهما | لم يُفحص | `unknown` (فشلت مرحلة proto) | 119 في كليهما | 119 في كليهما |
| literals لـ`xmlns` | 30 / 31 | 30 / 31 | لم يُفحص | 29 / 30 | 29 / 30 |
| `<service>` خاصة بـBusiness | لا شيء | لا شيء | لم يُفحص | `SmbLinkingService` | `SmbLinkingService` |

القراءة: تبقى `mex`/`wamo`/`_client-persist` متطابقة في كل زوج؛ يقع السطح الخاص بـBusiness في `facebook-schema` (عمليات خاصة بـBusiness من 188 إلى 230 عبر السلسلة) وفي حزم الكود؛ أما طبقة السلك (§10) فلا تتباين. لا تظهر فروق `doc_id` في العمليات المشترَكة إلا في الأزواج المختلطة: 3 عمليات في 2.26.38.10 / 2.26.39.3 (`WamoLeadGenFormQuery`، `GetPixBankList`، `WaAutofillAddPayCreditCard`، انحراف بناء) و0 في 2.27.2.2.

---

## 2. الفرق على مستوى الحزم — found

بمقارنة كل دليل تحت `smali*/` في شجرة apktool لكل تطبيق: يحتوي Business على 4,281 مسار دليل حزمة فريد (15 شجرة `smali_classesN`)، والمستهلك على 3,710 (14 شجرة). 853 مساراً موجودة فقط في Business، و282 فقط في المستهلك. 45 جذر حزمة من المستوى الأعلى `com/whatsapp/*` خاصة بـBusiness حصراً (الدليل الجذري نفسه غائب عن المستهلك، لا مجرد مسار فرعي). (2.27.2.2: Business 4,869 دليلاً / 16 شجرة `smali_classesN`، المستهلك 4,178 / 15؛ 1,022 مساراً خاصاً بـBusiness فقط، 331 خاصاً بالمستهلك فقط؛ 53 جذراً من المستوى الأعلى `com/whatsapp/*` خاصاً بـBusiness حصراً و14 خاصاً بالمستهلك حصراً؛ عُدَّت كأدلة مميزة تحت كل شجرة `smali*`. خرج `maiba` من المجموعة الحصرية، انظر §2.2.)

### 2.1 جذور الحزم الخاصة بـBusiness حصراً، مُجمَّعة حسب الميزة

| المجموعة | جذور الحزم | ملاحظات |
|---|---|---|
| رسائل الغياب / الترحيب / الرد السريع | `businessaway`، `businessgreeting`، `businessquickreply`، `businessmissedcallfollowup` | ميزات الرد التلقائي الأساسية لـSMB |
| الوسوم / الوكلاء / تخصيص الدردشة | `chatassignment`، `authagent`، `authagentfeaturecontrol`، `smbmultideviceagents`، `businesscontactmanager`، إضافة إلى `lists/smb/labels` (مسار فرعي؛ جذر `lists` مشترَك) | مقاعد الوكلاء وتحرير الوسوم |
| إعداد/توثيق الملف الشخصي | `businessregistration`، `protectedbusinessaccounts`، `metaverified` | |
| الكتالوج/الطلبات (جانب الإدارة) | `ordermanagement` | تصفح/تحرير الكتالوج نفسه (`catalog`، `businessproduct`، `businesscollection`) **مشترَك** — انظر §2.2 |
| الإعلانات / تكامل Meta Ads | `ads4ads`، `adscreation`، `adcreationinterfaces` | انظر §3 لارتباط React Native |
| الفوترة / الاشتراكات (شرائح API) | `metabilling`، `metabillingui`، `subscription`، `billingui` | |
| تعايش التطبيق مع API | `coexistence`، `connectedaccounts`، `linkedaccounts`، `dynamicaudience` | جسور إلى جانب Cloud API، §9 |
| وكيل أعمال Meta AI | `bizai`، `genai`، `maiba` | لم يعد `maiba` جذراً حصرياً في 2.27.2.2: يحمله المستهلك بصنف واحد (`maiba/smb/onboarding/api/MaibaSmbAgentOnboardingCache`) مقابل 384 صنفاً في Business (§2.2) |
| أدوات/امتثال الأعمال | `businesstools`، `businessinsights`، `rapidfeedbacksurvey`، `reportblocksharing`، `statistics`، `integrityenforcementsinfra`، `eligibilitychecker`، `googleeligibilityapi`، `smb`، `smbauth`، `waloginmbs`، `marketingmessage`، `marketingmessagemanagement`، `mediatemplates`، `bizdatasharing`، `bizgallerypicker`، `bizmedia` | |
| جذور خاصة بـBusiness حصراً في 2.27.2.2، غائبة عن الجدول أعلاه (2.27.2.2) | `appointments` (46 صنفاً؛ تطابق عمليات `*SmbBooking*`/`*AppointmentService*` في §5.3)، `businesshomenotes` (5)، `linkedmedia` (2)، `adsdatasharing`، `bizaccountinfo`، `bizchatfooterqp`، `blokssmb`، `businesscallingreasons`، `ctwaqualitysurvey`، `messagedelete` (صنف واحد لكل منها) | `found`؛ كون كل منها جديداً في 2.27.2.2 أم فاتَه جدول 2.26.45.7 هو `unknown` (تلك الشجرة غير محفوظة) |

### 2.2 جذور مشترَكة بحزم فرعية خاصة بـBusiness

توجد بعض الجذور في كلا التطبيقين لأن المستهلك يستطيع عرض/استهلاك بيانات جانب الأعمال، لكن حزم التحرير/الإدارة الفرعية خاصة بـBusiness فقط:

- `com/whatsapp/businessprofile/` — جذر مشترَك؛ `businessprofileaddress`، `businessprofilecategory`، `businessprofileedit` (+ `boostmedia`، `businessprofilecompleteness`)، `businessvertical`، `businesscompliance/smb/...` خاصة بـBusiness فقط. يحتفظ المستهلك فقط بحزم عرض الملف الشخصي الفرعية من جانب القراءة.
- `com/whatsapp/lists/` — جذر مشترَك (نموذج/واجهة بيانات الوسوم، `labelitem` في كلاهما)؛ حزمة **تحرير** الوسوم الفرعية `lists/smb/labels` خاصة بـBusiness فقط.
- `catalog`، `businessproduct` (+ `businessproductlist`)، `businesscollection` — جذور مشترَكة، مؤكَّد وجودها في شجرة smali الخاصة بالمستهلك كواجهة **تصفح** الكتالوج/المنتج المعروضة عند عرض دردشة تجارية.
- `com/whatsapp/maiba/` (2.27.2.2) — جذر مشترَك، لكن المستهلك يحمل صنفاً واحداً (`MaibaSmbAgentOnboardingCache`، `maiba/smb/onboarding/api`)؛ أصناف Business الـ383 الأخرى (المحادثة/المحرِّر، وضع العرض التجريبي، `common/ui`، ...) خاصة بـBusiness فقط. `found`؛ سبب وجود الصنف الجزئي في المستهلك `unknown`.
- أُعيد فحصه في 2.27.2.2: ما زال `businessprofile` و`lists` ينقسمان بالطريقة نفسها (خاصة بـBusiness فقط: `businessprofileaddress`/`businessprofilecategory`/`businessprofileedit`/`businesscompliance/smb`، `lists/smb/...`؛ أدلة فرعية إضافية خاصة بـBusiness فقط `businessprofile/ui` و`lists/smb/ui`، `lists/smb/labels/detectedoutcomes`).

الشكل الصافي: تصفح الكتالوج/المنتج، وعرض الملف الشخصي التجاري، وعرض الوسوم مشترَكة؛ تحرير الكتالوج/الملف الشخصي، ورسائل الغياب/الترحيب/الرد السريع، وتحرير الوسوم، ومصادقة الوكيل/الأجهزة المتعددة، وإنشاء الإعلانات، وتعايش Cloud-API خاصة بـBusiness حصراً.

### 2.3 حزم خاصة بالمستهلك حصراً — found، غير مُجمَّعة

282 مساراً موجودة فقط في المستهلك. لم يُظهر فحص عشوائي مجموعة موضوعية مماثلة في الحجم للمجموعة الخاصة بـBusiness؛ الغالبية أبناء مُتداخلون لعدد أصغر من الجذور الخاصة بالمستهلك فقط. لم يُغَصّ فيه عميقاً — مُدرَج كثغرة مفتوحة في §8.

(2.27.2.2: 331 مساراً خاصاً بالمستهلك فقط، و14 جذراً من المستوى الأعلى خاصاً بالمستهلك حصراً: `bloksconsumer`، `caravan` (eSIM/الخطط، 46 صنفاً، تطابق عمليات `Caravan*` الـ11 في §5.2)، `chatrestrictions`، `continuity`، `hera` (10)، `labyrinth` (23، تطابق عمليات `WaLabyrinth*`)، `metasaves`، `npci`، `orbit` (15)، `orbitmessages`، `orbitsso`، `pixel`، `searchuserjourney`، `whatsappplus` (2). `found` على مستوى أسماء الحزم؛ وظيفة كل جذر `inferred` من الأسماء وأسماء العمليات.)

### 2.4 حركة مجموعة الحزم عبر الإصدارات — found

تأتي الأعداد من قوائم أدلة لكل تمريرة بتطبيع مختلف (هذا الجدول: أسماء الحزم الفرعية `com/whatsapp/*`؛ §2.1 أعلاه: الجذور من المستوى الأعلى)، فقارن الحركات لا الأعداد المطلقة.

| الزوج | خاصة بـBusiness فقط | خاصة بالمستهلك فقط | الحركة |
|---|---|---|---|
| 2.26.37.6 | 44 | 10: `aichathistory`، `car`، `chatrestrictions`، `continuity`، `hera`، `orbit`، `orbitmessages`، `orbitsso`، `pixel`، `teetransparency` | خط الأساس؛ تشمل الخاصة بـBusiness فقط `bizalerts`، `invitelink`، `billingui` |
| 2.26.38.10 / 2.26.39.3 | 43 | 9 | `invitelink` موجود في كليهما (اكتسبه المستهلك)؛ `orbitsso` غائب عن الشجرتين (السبب `unknown`) |
| 2.26.49.6 / 2.26.49.5 | 48 | 13 | جديد خاص بـBusiness فقط مقابل 2.26.37.6: `appointments`، `bizmedia`، `businesscallingreasons`، `businesshomenotes`، `integrityenforcementsinfra`، `linkedmedia`؛ `bizalerts` لم يعد خاصاً بـBusiness فقط؛ `orbitsso` عاد إلى المستهلك؛ `car` مشترَك؛ اختفى `invitelink` و`teetransparency`؛ المجاميع 298 للمستهلك / 333 لـBusiness من أدلة `com/whatsapp/*` |
| 2.27.2.2 | 53 | 14 | مزيد من الخاص بـBusiness فقط مقابل قائمة 2.26.37.6: `adsdatasharing`، `bizaccountinfo`، `bizchatfooterqp`، `blokssmb`، `ctwaqualitysurvey`، `messagedelete` (إضافة إلى إضافات 49.5)؛ `maiba` و`car` و`bizalerts` في الشجرتين؛ لا دليل لـ`invitelink` و`teetransparency` و`aichathistory` في أي منهما؛ `smbmultideviceagents` خاص بـBusiness فقط؛ المجاميع 306 للمستهلك / 345 لـBusiness من أسماء الأدلة المميزة |

من الجذور التي ظهرت أول مرة بعد 2.26.37.6، يوجد `bizmedia` و`integrityenforcementsinfra` أصلاً في قائمة جذور 2.26.45.7 (§2.1)؛ أما `appointments` و`businesshomenotes` و`linkedmedia` و`businesscallingreasons` فغائبة عن تلك القائمة لكنها موجودة في 2.26.49.5 (قد تكون قائمة 45.7 ناقصة: `unknown`). كون كل إضافة في 2.27.2.2 جديدة مقابل 2.26.49.5 لم يُفحص: `unknown`.

---

## 3. حزمة React Native — found، خاصة بـBusiness حصراً

نتيجة غير متوقَّعة: يحمل Business حزمة React Native كاملة غائبة عن المستهلك على مستوى الحزمة، لا مجرد وحدة ميزة إضافية.

| الحزمة | Business | المستهلك |
|---|---|---|
| `com/facebook/react/*` (bridge، fabric، animated، devsupport، turbomodule، …) | 88 دليلاً (2.27.2.2: 81) | 0 |
| `com/facebook/catalyst/*`، `com/facebook/fbreact/*` (وحدات جسر RN، i18n، المنطقة الآمنة) | موجودة (2.27.2.2: 9 + 9 أدلة) | غائبة |
| `com/facebook/hermes/*` | 3 أدلة (2.27.2.2: 4، بما فيها `reactexecutor`، `instrumentation`) | دليل واحد (2.27.2.2: 2، `hermes` + `hermes/unicode`، صنف واحد `AndroidUnicodeUtils`) — مرجع عابر فقط، لا `com/facebook/react` ليُزاوَج معه، أي لا بيئة تشغيل RN عاملة |
| `com/caverock/androidsvg`، `com/crossapp/graphql/facebook/*` | موجودة | غائبة |
| (2.27.2.2) `com/crossapp/*` | `graphql/cxp_and_master_account`، `graphql/subs`، `tigonhttp/noise` | `graphql/cxp_and_master_account`، `tigonhttp/noise` فقط؛ لا `com/crossapp/graphql/facebook` في أي من شجرتي 2.27.2.2، فالصف أعلاه لم يعد صحيحاً كما كُتب؛ ما زال `androidsvg` خاصاً بـBusiness فقط |

مؤكَّد أيضاً على مستوى المكتبة الأصلية (§4): `libreactnative.so` (بيئة تشغيل RN)، `libappmodules.so` (مُحمِّل حزمة JS الأصلي لـRN)، و`libimagepipeline.so` (Fresco، خط أنابيب الصور لـRN) ملفات `.so` خاصة بـBusiness حصراً.

**مستنتج**، غير مؤكَّد: من المرجَّح أن بعض السطح الخاص بـBusiness فقط — الأكثر منطقية هو إنشاء الإعلانات (`adscreation/lwi/react/*` تحتوي حزمة فرعية `react` مباشرة داخل `lwi`)، أو Meta-billing، أو إلحاق التعايش — مُنفَّذ كشاشات React Native مُضمَّنة لا واجهة أندرويد أصلية. أي ميزة (ميزات) محدَّدة تستخدم حزمة RN غير مؤكَّد من أسماء الحزم وحدها؛ يحتاج ذلك فك تجميع محدود النطاق لأصناف `adscreation/lwi/react/activity`. هذا هو أوضح "اعتماد غير متوقَّع" متبقٍّ: تطبيق مراسلة تجاري يُضمِّن بيئة تشغيل JS عابرة للمنصات، على ما يبدو لشاشة واحدة أو قليلة فقط (إنشاء الإعلانات هو التطابق الأقوى بالاسم).

### 3.1 جدول مسارات RN والحزمة — found (2.27.2.2)

- يشحن Business حزمة بايتكود Hermes `assets/WhatsAppSMBAndroidBundle.js.hbc` (2,178,485 بايتاً)، تُحمَّل من `assets://` بواسطة `com/whatsapp/adscreation/lwi/react/ReactInstanceHolder`، إضافة إلى `assets/rctnavigation.json` بـ**19** مساراً لـRN.
- كل المسارات الـ19 مسارات فوترة: 17 تحت `/business_payments/*` (`ADD_FUNDS`، `ADD_PM`، `MANAGE_AUTO_RELOAD`، `DISABLE_AUTO_RELOAD`، `CANCEL_ADD_FUNDS_POST_SCREENING`، `COUNTRY_CURRENCY_TIMEZONE`، `CREATE_NEW_FROM_OLD`، `GUIDED_EXPERIENCE_NUX_INIT`، `INIT_3DS`، `MANAGE_PAYMENT_THRESHOLD`، `PAY_NOW`، `RISK_VERIFY_SDC`، `RISK_VERIFY_3DS`، `TAX_INFO_FORM`، `VERIFY_COUNTRY`، `VERIFY_CREDENTIAL`، `VERIFY_CREDIT_CARD_CVV`) إضافة إلى `/billing_hub_buat` و`/billing_wizard_buat`.
- الأنشطة المضيفة في البيان: `WaReactActivity`، `WaReactWizardActivity`، `WaReactRouteActivity`، `WaBillingHubActivity`، `WbBillingFlowReactActivity` (كلها تحت `adscreation/lwi/react/activity`)، مع `WaReactBillingHubFragment`/`WaReactWizardFragment`/`WbBillingFlowReactFragment` في `.../react/fragment`.
- النتيجة: سطح RN المُوجَّه هو **تدفق دفع الإعلانات/فوترة Meta** (مستضاف داخل حزمة إنشاء الإعلانات)، لا شاشات إنشاء الإعلانات بحد ذاتها. هذا يضيِّق تخمين "إنشاء الإعلانات / Meta-billing / التعايش" أعلاه إلى الفوترة؛ أما هل تحوي الحزمة البالغة 2.1 ميغابايت شاشات أخرى غير مُوجَّهة فيبقى `unknown` (لم يُفكَّك بايتكود Hermes).
- البرين: `Etc/dev-beta-features-2.27.2.2/research/business-vs-consumer.md` §1.1، §1.13 و`deep/g29.md`.

---

## 4. فرق المكتبات الأصلية — found

مقارنة `superpack_index.csv` (بيان المكتبات الخاص بحاوية SUPERPACK_OB) بين مخرجات إعادة بناء التطبيقين:

| | العدد |
|---|---|
| المكتبات المفهرسة للمستهلك | 84 |
| المكتبات المفهرسة لـBusiness | 89 |

**خاصة بـBusiness حصراً (5):** `libappmodules.so`، `libimagepipeline.so`، `libreactnative.so`، `libwacomponents.so` (الاسم يشير إلى مكتبة مكوِّنات جسر RN من تأليف WhatsApp، لا RN القياسية)، `libzstddecoder.so` (يُرجَّح أنها لفك ضغط حزمة/موارد RN).

**خاصة بالمستهلك حصراً:** لا شيء — كل اسم مكتبة في المستهلك يظهر أيضاً في فهرس Business.

(2.27.2.2: لم يُكرَّر. يحمل بناء المستهلك الآن 89 مكتبة مستخرَجة (البرين، كلها مُفرَّغة بـGhidra)؛ لم تُستخرَج حزمة `libs.so` superpack الخاصة بـBusiness، فقائمة مكتبات Business والأسماء الخمسة الخاصة بـBusiness حصراً وهوية المكتبات الست المشترَكة كلها `unknown` في 2.27.2.2. يُظهر فحص `strings` لحاويتي `libs.so` أن `libimagepipeline.so` و`libwacomponents.so` تظهران في حاوية Business فقط، بما يتسق مع القائمة أعلاه؛ أما الأسماء الثلاثة الأخرى فلا تظهر بهذه الطريقة. حجم `libs.so` هو 15,409,264 بايتاً في Business مقابل 15,474,904 في المستهلك، فالحاويتان مختلفتان.)

المكتبات الست المفكَّكة بـoracle الجهاز المشترَكة بين التطبيقين (`libwhatsapp.so`، `libwhatsappmerged.so`، `libwasafe.so`، `libvoprf-ed25519.so`، `libohai.so`، `libcurve25519.so`) متطابقة بين التطبيقين (نفس الأحجام، نفس عدد الرموز/التصديرات) — نواة بروتوكول Signal/الإثبات/سلامة العميل لم تُلمَس في بناء Business. حزمة React Native + Fresco خاصة بـBusiness حصراً على كلا مستوى حزم Java/Kotlin ومستوى المكتبة الأصلية — نتيجة متماسكة بطبقتين.

### 4.1 المجموعة الأصلية عبر السلسلة — found

| الزوج | النتيجة |
|---|---|
| 2.26.37.6، 2.26.38.10 / 2.26.39.3 | يحتوي `lib/arm64-v8a` الملفات الثلاثة نفسها في كليهما (`libs.so`، `libsuperpack.so`، `libunwindstack_binary.so`)، ووُصف بأنه "مجموعة متطابقة"؛ قارنت هذه أسماء الملفات لا حمولة superpack، فلا تناقض المكتبات الخمس الخاصة بـBusiness حصراً في §4 |
| 2.26.49.6 / 2.26.49.5 | بيانات شفافية الكود الموقَّعة (`META-INF`): يسرد المستهلك 55 مكتبة أصلية تشمل مجموعة QNN HTP (`npu_sr_qnn*`) و`libSecureComponent.so`؛ ويسرد Business 16 (`libgojni`، `libs`، `libsuperpack`، `libunwindstack_binary`) |
| 2.27.2.2 | `libsuperpack.so` و`libunwindstack_binary.so` متطابقان بايتياً؛ `libs.so` مختلف (15,474,904 بايتاً للمستهلك مقابل 15,409,264 لـBusiness)؛ يشحن المستهلك إضافة إلى ذلك `libSecureComponent.so`؛ JWT شفافية الكود: المستهلك 71 ملف كود / 55 مدخل `.so`، Business 33 / 16 (المكتبات الأربع أعلاه × 4 ABI)؛ لم تُفرَّق محتويات حمولة superpack: `unknown` |

---

## 5. فرق فهرس doc_id لـGraphQL / MEX / `www` / `facebook-schema` — found

يشحن كل تطبيق فهرس doc_id الخاص به `assets/whatsapp-android-<schema>_client_persist_ids.json`، مقروءاً مباشرة من شجرة موارد apktool المُفكَّكة (لا حاجة إلى فك تجميع).

| المخطط | عمليات Business | عمليات المستهلك | خاصة بـBusiness | خاصة بالمستهلك |
|---|---|---|---|---|
| `mex` | 242 (2.27.2.2: 260) | 242 (2.27.2.2: 260) | 0 | 0 — مجموعة مطابقة |
| `wamo` | 22 (2.27.2.2: 22) | 22 (2.27.2.2: 22) | 0 | 0 — مجموعة مطابقة |
| `www` | 237 (2.27.2.2: 270) | 244 (2.27.2.2: 288) | 4 (2.27.2.2: 4) | 11 (2.27.2.2: 22) |
| `facebook-schema` | 224 (2.27.2.2: 241) | 17 (2.27.2.2: 17) | 215 (2.27.2.2: 230) | 7 (2.27.2.2: 6) |

(2.27.2.2: أُعيد العدّ من `assets/whatsapp-android-<schema>_client_persist_ids.json` في شجرتي 2.27.2.2؛ `found`. لكل اسم عملية موجود في كلا التطبيقين، قيمة `doc_id` مطابقة، في المخططات الأربعة كلها.)

### 5.1 `mex` و`wamo` — متطابقان بين التطبيقين

يحمل كلا الفهرسين نفس أسماء العمليات تماماً في كلا APK (الفرق بين المجموعتين فارغ، لا مجرد تساوٍ في العدد). لا يحمل Business سطح MEX/GraphQL خاصاً به على مستوى هذا المخطط — يتشارك فهرس المستهلك كاملاً.

### 5.2 `www` — عدم تماثل صغير

- خاصة بـBusiness (4؛ دون تغيير في 2.27.2.2): `BPAccessTokenAndSessionCookiesMutation`، `CatkitTypeaheadProxy`، `WACreateEnforcementAppeal`، `WAGetEnforcementAppealStatus`.
- خاصة بالمستهلك (11؛ 2.27.2.2: 22، نفس الـ11 إضافة إلى 11 عملية `Caravan*`: `CaravanAcceptTermsMutation`، `CaravanCancelPlanMutation`، `CaravanCheckoutMutation`، `CaravanContractQuery`، `CaravanDestinationsQuery`، `CaravanEligibilityQuery`، `CaravanInstallInfoQuery`، `CaravanMyPlansQuery`، `CaravanOrderQuery`، `CaravanPlanDetailsQuery`، `CaravanPlansQuery`): `WaAutofillAcknowledgeWalletTerms`، `WaAutofillFetchContactData`، `WaAutofillFetchSettings`، `WaAutofillSaveContactData`، `WaAutofillUpdateNegativeInteraction`، `WaAutofillUpdateSaveCvv`، `WaCreateLabyrinthBackupMutation`، `WaDeleteLabyrinthAccountMutation`، `WaDeleteLabyrinthThreadsMutation`، `WaRotateLabyrinthEpochMutation`، `WaUploadLabyrinthMessagesMutation`.

يحمل المستهلك عمليات المدفوعات الشخصية/التعبئة التلقائية الخاصة به (`WaAutofill*`) ونسخ الاحتياطي المشفَّر من طرف إلى طرف للدردشات (`WaCreateLabyrinthBackupMutation` وغيرها — نظام نسخ احتياطي الدردشات الخاص بـWhatsApp، "Labyrinth" داخلياً) التي لا يحملها Business؛ يحمل Business عمليتين أو ثلاثاً من استئناف إنفاذ الحساب وجلسة/اقتراح نصي لا يحتاجها المستهلك.

### 5.3 `facebook-schema` — النتيجة الرئيسية: 215 عملية خاصة بـBusiness (2.27.2.2: 230)

هنا يعيش سطح GraphQL الحقيقي الخاص بـBusiness — لا `mex`/`wamo`، المتطابقتان بايتياً بين التطبيقين. يحمل Business 224 عملية في هذا المخطط مقابل 17 للمستهلك؛ الـ17 الخاصة بالمستهلك هي عمليات مدفوعات شخصية/nonce تجاري غير مرتبطة (`AcDcCreateCanonicalDigitalCommerceNonce`، `WaAutofillAddPayCreditCard`، `WaGetServerEncryptionKey`، إلخ) لا يحملها Business. (2.27.2.2: Business 241، منها 230 خاصة بـBusiness فقط؛ المستهلك ما زال 17، منها 6 خاصة بالمستهلك فقط: `AcDcCreateDigitalCommerceNonse` (يحل محل `AcDcCreateCanonicalDigitalCommerceNonce` الغائبة عن فهرسي 2.27.2.2)، `WaAutofillAddPayCreditCard`، `WaAutofillBindCard`، `WaAutofillFetchPaymentData`، `WaAutofillGetEncryptedPan`، `WaGetServerEncryptionKey`؛ أما عمليات المستهلك الـ11 الأخرى فموجودة في Business أيضاً.)

العمليات الـ215 الخاصة بـBusiness (2.27.2.2: 230؛ أُعيد التحقق من أن كل اسم عملية مثال في الجدول موجود وخاص بـBusiness فقط في 2.27.2.2)، مُجمَّعة بالاسم (تجميع وصفي، مُستخرَج من التحليل الساكن، لا تصنيف وظيفي مؤكَّد):

| المجموعة | أمثلة العمليات |
|---|---|
| قاعدة المعرفة / الرد بالذكاء الاصطناعي / المحاكاة ("coach") | `FetchAIAbilities`، `KnowledgeRepoFetchV2`، `UpdateAIKnowledge`، `DeleteAIKnowledge`، `CoachSimulationMessage`، `CoachSuggestedReply`، `StartSimulation`، `SubmitSimulationFeedback`، `FetchSuggestedReply`، `MarkSuggestedReplyUsed` |
| وكيل أعمال Meta AI / MAIBA | `MAIBAOnboarding`، `MAIBACompleteParallelOnboarding`، `Maiba1pCalendarEvents`، `MaibaGetCurrentCatalog`، `MaibaDownloadLeadGenFlow`، `MetaAIBizAgentWAAIHome`، `MetaAIBizAgentWACoachingMutation` |
| توليد العملاء المحتملين / المواعيد | `CreateLeadGenFlow`، `GetLeadGenFlowLeads`، `UpdateLeadStages`، `CreateAppointmentFlow`، `GetAppointmentPrefill`، `GetDefaultAvailability`؛ (2.27.2.2) عمليات الحجز `CreateSmbBooking`، `AcceptSmbBooking`، `DeclineSmbBooking`، `CancelSmbBooking`، `SmbBookingsSync`، `SmbBookingFreeTimes`، `SmbAppointmentServices`، `CreateSmbAppointmentService`، `UpdateSmbAppointmentService`، `ArchiveSmbAppointmentService` (تطابق جذر `appointments`، §2.1) |
| وكيل المصادقة / وكلاء SMB متعددون / تسجيل الدخول | `AuthAgentCompanyInfoQuery`، `AuthAgentFeaturePolicyQuery`، `AddSmbAgentAndCoexQr`، `SmbRegistrationInit`، `WALoginClaimAuthChallenge`، `WALoginConfirmAuthChallenge` |
| تعايش التطبيق مع Cloud-API | `CoexUnifiedOnboarding`، `CoexMultiAppEligiblity`، `CoexAppsAndServicesOffboardProduct`، `CoexCompanionPairingStatusCallback`، `CoexistenceQRCodeFetch` |
| إعلانات النقر إلى WhatsApp (CTWA) | `CTWACreateLookAlikeAudienceMutation`، `CTWAPreviousAdsRecommendationQuery`، `CtwaLinkedMediaQuery`، `CtwaNativeUploadAdMediaMutation` |
| حساب الإعلانات / الأهلية | `AdAccountEligibilityCheckerQuery`، `OnboardToWhatsAppAdAccount`، `WhatsAppBizFetchAdDefaults`، `WhatsAppBizGetEstimatedAdReach` |
| إدارة الكتالوج (جانب الكتابة) | `WhatsAppCatalogAddProduct`، `WhatsAppCatalogEditProduct`، `WhatsAppCatalogDeleteProduct`، `WhatsAppCatalogCreateCollections`، `WhatsAppCatalogProductVisibilityUpdate` |
| بث رسائل تسويقية ("Pro") | `BusinessBroadcastProCampaignContent`، `BusinessBroadcastProCustomAudiencesQuery`، `BusinessBroadcastProInsights`، `WAMarketingMessagesCustomAudienceCreateMutation` |
| مدير جهات الاتصال / ملفات العملاء | `BizContactManagerProfiles`، `ContactManagerAccessState`، `WACustomerProfiles`، `UpsertWACustomerProfiles`، `DeleteWACustomerProfile` |
| الفوترة / الاشتراك (شرائح تُفوَّتر بواسطة Meta) | `FetchSubscriptionState`، `FetchSubscriptionStateV2`، `WaSmbMetaOneTierPaymentPrefetchTargetQuery`، `AcceptBizAiPaymentTerms` |
| تصدير تاريخ الدردشة / تكامل جهة ثالثة (GDrive) | `FetchChatHistoryExportStatus`، `GDriveGetFiles`، `UploadHistoricalMetadata`، `Disconnect3PPartners` |
| حساب IG/FB مربوط | `SetIGDisplayContactInfoMutation`، `WAFBPageProfileImportGet`، `WhatsAppBusinessLinkedAccountsQuery` |
| بنية أعلام الميزات/QE (جانب الأعمال) | `CheckQEBool`، `WaFetchQEBool`، `WaFetchQEString`، `WhatsAppGraphQLCheckQE` |

القائمة الكاملة للأسماء الـ215 قابلة للاستنساخ من ملفات موارد التطبيقين المذكورة أعلاه؛ لا تُستنسَخ حرفياً هنا (2.27.2.2: 230). **قيم** doc_id لـ`www`/`facebook-schema` (لا أسماء العمليات فقط) لم تُفرَّق في 2.26.45.x؛ أما في 2.27.2.2 فقد فُرِّقت: لا تختلف أي عملية مشترَكة في `doc_id` بين التطبيقين (`found`). أيٌّ من العمليات الـ15 الإضافية الخاصة بـBusiness جديدة في 2.27.2.2 هو `unknown` (قائمة موارد 2.26.45.7 غير محفوظة).

### 5.4 نمو العمليات الخاصة بـBusiness وأعداد المحاور عبر الإصدارات — found

عمليات `facebook-schema` الخاصة بـBusiness فقط حسب التمريرة: 188 (2.26.37.6)، 197 (2.26.39.3)، 215 (2.26.45.7)، 223 (2.26.49.5، مُشتقّ)، 230 (2.27.2.2). أعداد المحاور أدناه بكلمة مفتاحية في الاسم وتتداخل بين الخانات؛ خانات 2.26.37.6 حصرية ومجموعها 188، وقيم 2.26.39.3 تقريبية، والمجموعات **لم** تُعَد حسابها في 2.27.2.2 (`unknown`).

| المحور | 2.26.37.6 | 2.26.39.3 (تقريبي) |
|---|---|---|
| ذكاء اصطناعي / وكيل (Maiba، coach، ردود الذكاء الاصطناعي، مستودع المعرفة، المحاكاة، صورة GenAI) | 29 | ~60 (عُدّ بنطاق أوسع: يشمل صورة GenAI للتسييل، `MetaAIBizAgentWA*`) |
| الكتالوج / التجارة (يشمل توليد العملاء المحتملين، تدفقات المواعيد، ملفات العملاء) | 29 | ~39 |
| الإلحاق / المصادقة (يشمل التعايش في 39.3) | 17 | ~42 (التعايش / الإلحاق / المصادقة) |
| الإعلانات / CTWA | 16 | ~11 |
| البث / التسويق في Business | 11 | ~24 |
| التعايش (`Coex*`) | 11 | مدمج في خانة الإلحاق/المصادقة |
| القواعد / التدفقات / المواعيد | 10 | ~16 |
| الفوترة / الاشتراك / الأهلية / QE | 2 | ~16 |
| أخرى | 63 | غير مقسَّمة |

رُسمت الخانات بشكل مختلف بين التمريرات، فالاتجاه وحده صالح للاستخدام: يتركز النمو في الذكاء الاصطناعي/الوكيل وBroadcast Pro وCTWA.

**تغيّر العمليات من 2.26.37.6 إلى 2.26.39.3 (`found`):** +10 عمليات جديدة خاصة بـBusiness فقط: `BbProSendingRestrictionQuery`، `BusinessBroadcastProCampaignContent`، `BusinessBroadcastProCustomerBaseNameQuery`، `BusinessBroadcastProDataSharingConsentMutation`، `BusinessBroadcastProDataSharingQuery`، `BusinessBroadcastProSetupSubscriberPoolMutation`، `CoexAppsAndServicesUnifiedOnboarding`، `CTWAPreviousAdsRecommendationQuery`، `WABBProUpdateCampaignMutation`، `WAMarketingMessagesCustomAudienceDeleteMutation`؛ -1 اختفت: `BusinessBroadcastProPostCoexOnboardMutation`. اكتسب `www` الخاص بالمستهلك فقط `WaAutofillDeleteContactData` (جديد في 2.26.38.10). عمليتا `www` الخاصتان بـBusiness (`BPAccessTokenAndSessionCookiesMutation`، `CatkitTypeaheadProxy`) ثابتتان منذ 2.26.37.6؛ وانضمت عمليتا استئناف الإنفاذ بحلول 2.26.45.7.

**عمليات `facebook-schema` الخاصة بالمستهلك فقط (تاريخ الأسماء):** `AcDcCreateDigitalCommerceNonse` في 2.26.37.6 و2.26.38.10، و`AcDcCreateCanonicalDigitalCommerceNonce` في 2.26.45.10 (§5.3)، ومجدداً `AcDcCreateDigitalCommerceNonse` في 2.27.2.2؛ هل هذه إعادة تسمية أم عمليتان مختلفتان هو `unknown`.

**مجاميع العمليات المحفوظة في 2.27.2.2 (كل المخططات في `assets/*persist*ids.json`):** المستهلك 587، Business 793؛ خاصة بـBusiness فقط 234 (230 `facebook-schema` + 4 `www`)، خاصة بالمستهلك فقط 28 (22 `www` + 6 `facebook-schema`). `found`.

**إضافات المجموعات في 2.27.2.2 (`found`، عمليات موجودة فقط في فهرس `facebook-schema` الخاص بـBusiness):**

| المجموعة | العمليات |
|---|---|
| محاكاة Maiba ("Test your AI"، §11.1) | `StartSimulation`، `SimulationState`، `FetchSimulationPrompts`، `SubmitSimulationFeedback`، `CoachSimulationMessage` (تصنفها ملاحظة البرين تحت `www`؛ بينما يضعها فحص فهرس 2.27.2.2 في `facebook-schema`) |
| فحوص Quick-Experiment وتسجيل التعرُّض | `CheckQEBool`، `WaFetchQEBool`، `WaFetchQEString`، `WhatsAppGraphQLCheckQE`، `WhatsAppGraphQLLogQEExposure` (السلسلة `/isAllowedCheckAsync/EXPERIMENT QE status=`) |
| ذراع A/B من جهة الخادم لتخزين "Vault" السحابي في Business | `SmbVaultExperimentArm`: يخزّن `SmbVaultExperimentFetcher` (`X/H1e`) القيم `in_test` و`fetched_at_ms` و`is_override` في ملف SharedPreferences المسمى `smb_vault_experiment` (`X/GvE`)؛ صنف البيانات `SmbVaultExperimentCheck` (`X/G4n`)؛ يوحي `is_override` بتجاوز من الخادم/مستخدم اختبار (`inferred`)؛ لا ذراع حتى الجلب (`unknown`) |
| Maiba / BizAi / المعرفة / المحاكاة / توليد العملاء المحتملين / المواعيد | نحو 46 عملية بمطابقة الاسم (`FetchAIAbilities`، `UpdateResponseSettingsV2`، `GenWhatsAppRules`، `KnowledgeRepoFetch`، `Maiba*`)؛ تطابق 53 مكوِّن بيان `maiba.smb.*` (§12) |
| مصادقة Instagram الأصلية | `SetIGWALinkNativeAuthMutation` (§11.1) |

معرّفات الأصناف في هذا القسم الفرعي (`X/H1e`، `X/GvE`، `X/G4n`) محدِّدات مواقع لـ2.27.2.2 فقط.

---

## 6. فرق الصلاحيات ومكوّنات البيان والموارد وأعلام البناء — found

### 6.1 الصلاحيات

من فهرس بيان كل تطبيق:

| | خاصة بـBusiness حصراً | خاصة بالمستهلك حصراً |
|---|---|---|
| الصلاحية | `com.whatsapp.permission.MIGRATION_CONTENT_PROVIDER` | `android.permission.RECEIVE_SMS` (2.27.2.2: إضافة إلى `READ_CALENDAR`، `WRITE_CALENDAR`، `com.android.alarm.permission.SET_ALARM`) |

يطلب كل تطبيق إضافة إلى ذلك صلاحيات بث ذاتي/خرائط خاصة بحزمته تحت اسم حزمته (`com.whatsapp.w4b.*` مقابل `com.whatsapp.*`) — هذه مُكافِئات مُشوَّشة بالاسم لحزمة لبعضها البعض، لا جديدة وظيفياً، ولا تُحصى أعلاه.

(2.27.2.2: 94 إدخال `uses-permission` في المستهلك، و91 في Business؛ يطلب Business الصلاحية `MIGRATION_CONTENT_PROVIDER`، بينما يعلنها المستهلك (`protectionLevel=signature`) ويستخدمها كـ`readPermission` لمزوِّدي الترحيل لديه. صلاحيتا التقويم/المنبِّه الخاصتان بالمستهلك فقط جديدتان نسبة إلى هذا الجدول؛ استخدامهما `unknown`.)

لا يطلب Business استقبال SMS. **مستنتج**، غير مؤكَّد من الكود: يتسق مع كون حسابات Business غالباً ما تُسجَّل عبر مسار Cloud/Business API بدلاً من الاعتماد على القراءة التلقائية لرسائل SMS على الجهاز لـOTP — لكن هذا الاستدلال غير مُتحقَّق مقابل أي كود لتدفق التسجيل في هذا التمرير.

حركة الصلاحيات عبر السلسلة (`found`):

| الزوج | خاصة بالمستهلك فقط | خاصة بـBusiness فقط |
|---|---|---|
| 2.26.37.6 | `RECEIVE_SMS` | `MIGRATION_CONTENT_PROVIDER` (الترحيل من المستهلك إلى Business) |
| 2.26.38.10 / 2.26.39.3 | `RECEIVE_SMS`، `com.amazon.device.messaging.permission.RECEIVE`، `PKG.permission.RECEIVE_ADM_MESSAGE` (دفع Amazon Device Messaging) | `MIGRATION_CONTENT_PROVIDER`، `android.permission.ACCESS_LOCAL_NETWORK` |
| 2.26.49.6 / 2.26.49.5 | `RECEIVE_SMS`، `READ_CALENDAR`، `WRITE_CALENDAR`، `SET_ALARM`؛ `ACCESS_LOCAL_NETWORK` الآن في كليهما؛ ADM اختفى | `MIGRATION_CONTENT_PROVIDER` |
| 2.27.2.2 | مثل 2.26.49.6 | مثل 2.26.49.6 |

### 6.2 مكوّنات البيان

| الزوج | خاصة بـBusiness فقط | خاصة بالمستهلك فقط |
|---|---|---|
| 2.26.38.10 / 2.26.39.3 | 276 (273 نشاطاً، 3 مستقبِلات): `maiba.smb.*` ~50، `adscreation.lwi.*` ~36، `businessprofile.*` ~24، `marketingmessage.*` ~12، `coexistence.ui.*` ~8، إضافة إلى `ordermanagement`، `order.smb`، `lists.smb`، `subscriptionui.smb`، `smbmultideviceagents.view` | 109 (92 نشاطاً، 9 خدمات، 6 مزوِّدين، مستقبِلان)؛ نحو 78 من الأنشطة `payments.*` (UPI الهند وغيرها)، على الأرجح انحراف بناء مع تغليف المتغير، السبب `unknown` |
| 2.27.2.2 (1,123 للمستهلك مقابل 1,305 لـBusiness إجمالاً) | 306: إعلانات `lwi`، `maiba`، `marketingmessage*`، `coexistence`، `metaverified`، `businessprofile*`، `flexiblecheckout`، `waloginmbs`، `wamosub`، `smbmultideviceagents`، `reachouttimelock.smb`، `facebook.react.devsupport.DevSettingsActivity` | 124: `caravan`، `payments.indiaupi.*` للمستهلك، `pma.product`، `orbit*`، `pixel.besties`، Garmin/WearOS/ACDC، `metasaves`، `migration.export`، `subscriptionui.consumer`، `npci` |

- `<service>` خاصة بـBusiness فقط: لا شيء في 2.26.37.6 و2.26.39.3؛ و`PKG.accountlinking.ipc.service.SmbLinkingService` (مُصدَّرة، الإجراء `com.whatsapp.w4b.wfl.OPERATION`) منذ 2.26.49.5. النظير في المستهلك: `WaAccountsCenterService` (`com.whatsapp.wfl.OPERATION`) إضافة إلى `QuickSendsContactsProvider` المُصدَّر (`com.whatsapp.qs.contacts`). خاص بالمستهلك فقط في 2.27.2.2: 6 خدمات (منها `WaAccountsCenterService` وخدمات Garmin/WearOS و`ACDCRegistrationService` و`CLRemoteServiceImpl`) و9 مزوِّدين (`OrbitSsoProvider`، `OrbitMessagesProvider`، `FamilyAppsCredentialsProvider`، `QuickSendsContactsProvider`، `StickerCommandProvider`، ...)؛ مزوِّدو Business فقط: 0.
- `<receiver>` خاصة بـBusiness فقط (6 في 2.27.2.2): مستقبِلات منبِّهات التسويق/Premium المجدولة، `CreditExpiryReminderClockReceiver`، `BusinessBroadcastNotificationDismissedReceiver`، `BusinessPlatformSetupReminderBroadcastReceiver`، `ContentHubShareTargetReceiver`. في 2.26.37.6/39.3 رُئيت مستقبِلات المنبِّهات فقط ومستقبِل تذكير إعداد التعايش.
- مكوّنات مُصدَّرة أخرى خاصة بـBusiness فقط (2.27.2.2): `coexistence.bizapplink.CoexBizAppLinkActivity`، `fbusers.smb.weblogin.WebLoginResultHandlerActivity`.
- نقاط دخول مدير الإعلانات (أسماء فقط، موجودة في بيان Business في 2.26.37.6 ومجدداً في 2.27.2.2، 0 نتيجة في المستهلك): `adscreation.lwi.` `HubV2Activity`، `ManageAdsRootActivity`، `NativeAdEditHubActivity`، `BkAdPerformanceActivity`، `WaBillingHubActivity`، `AdAccountSettingsActivity`، `AudienceInterestSearchActivity`، `CtwaResolvePaymentIntermediateLoadingScreenActivity`؛ `bizalerts.ui.BizAlertsActivity`؛ أنشطة `bizdatasharing` وهي `SmbDataSharingActivity` و`PerCustomerSmbDataSharingActivity`. لم تُفحص متون الأصناف.
- الروابط العميقة: لدى Business `whatsapp-smb://` 61 مضيفاً، وللمستهلك `whatsapp-consumer://` 58؛ المضيفون الـ58 المشتركون هم أنفسهم؛ خاصة بـBusiness فقط: `customer-manager`، `r`، `sso`؛ ولا إضافي للمستهلك. يحمل البيانان مدخلي `override-abprops` و`whatsapp://bugbash` (§11.3). مدخل بيانات `whatsapp-smb://biz-ai-hub` واحد بالضبط.
- صلاحيات Orbit `PKG.orbit.permission.{MESSAGES,SSO}` (2.26.37.6): في 2.27.2.2 يعلن بيان المستهلك `OrbitMessagesProvider` و`OrbitSsoProvider` ورمز `permission.SSO` واحداً؛ لم يوجد رمز `MESSAGES` (`unknown`). صلاحيتا Meta للأجهزة القابلة للارتداء `com.facebook.wearable.companion.fbpermission.APP_LINKS` و`com.meta.wearable.acdc.service.fbpermission.ACDC_SERVICE` في بيان المستهلك.

Amazon Device Messaging (ADM): خاص بالمستهلك فقط في 2.26.38.10 (`assets/api_key.txt`، ومكوّنات البيان `infra.push.adm.AdmMessageReceiver` و`AdmJobMessageHandler` و`AdmLegacyMessageHandler`، وصلاحيتا ADM في 6.1؛ الأصناف الخمسة المغلِّفة تحت `com/whatsapp/infra/push/adm` تمتد من `ADMMessageHandlerBase` وجُمِّعت في المتغيرين، فكان التقييد بالمورد + البيان + الصلاحية لا بوجود الأصناف). في 2.26.49.6 و2.27.2.2 غائب عن البيانين، و`api_key.txt` غائب في كليهما (النتيجة الوحيدة لـ"amazon" هي مدخل `<queries>` لـ`in.amazon.mShop.android.shopping`، في كليهما).

### 6.3 الموارد

| الجانب | 2.26.37.6 / 2.26.38.10 | 2.27.2.2 |
|---|---|---|
| خاص بـBusiness فقط | `WhatsAppSMBAndroidBundle.js.hbc`، `rctnavigation.json`، `mediatemplate`، `vec_anim_SMBProfile_{BusinessProfile,Hours,Location,Sign}.data` | دون تغيير؛ يحوي `mediatemplate/` 14 ملفاً (`template_list.json` إضافة إلى ملفات SVG) |
| خاص بالمستهلك فقط | `app_modules(.json)`، `cl-{app,messages_en_us,util}.properties`، `validation.properties`، `version.properties`، `npci`، `i18n_de`، `api_key.txt` (38.10 فقط) | `app_modules/contents` موجود في كليهما؛ الخاص بالمستهلك فقط هو مجموعة `i18n_*.json` (بما فيها `i18n_de.json`) إضافة إلى إعدادات `npu_sr_qnn*` (من v68 إلى v81)؛ `cl18/` (cl-app وcl-messages_en_us وcl-util وvalidation وملفات version properties، `cl18/npci/npci_otp_rules.json`)، وملفات `cl-*.properties` و`validation.properties` و`version.properties` و`npci/npci_otp_rules.json` في المستوى الأعلى، و`compressed/strings/strings_{am,ha,om}.spo` |

الـAPK المقسَّمة في 2.27.2.2 (`base.apk` وحده: المستهلك 175,199,550 بايتاً، Business 194,612,605؛ تقسيم arm64 بحجم 17 / 16 ميغابايت، xxhdpi بحجم 2.6 / 2.9 ميغابايت، `i18n_de` للمستهلك 0.4 ميغابايت). أحجام 2.26.37.6 (~148 / ~167 ميغابايت) كانت على الأرجح أحجام تثبيت كاملة ولا تصلح للمقارنة (`unknown`).

### 6.4 أعلام مستوى البناء (2.27.2.2، البناءان كلاهما) — found

- `android:debuggable="false"`، `allowBackup="true"`، لا `testOnly`، ولا صنف `BuildConfig` في أي من الشجرتين؛ بوابات نوع البناء مُزالة وقت التصريف أو تُفحص وقت التشغيل (مثل `MOCK Insights data requires a Debug build` و`Release app; not trying debug servers`، §11).
- `networkSecurityConfig` متطابق بايتياً في كليهما: `base-config cleartextTrafficPermitted="true"` مع مراسي ثقة النظام إضافة إلى `certificates src="user" overridePins="true"` (أُعيد التحقق من `overridePins="true"` في الشجرتين)؛ `facebook.com` و`instagram.com` و`jiomart.com` و`hatch-api.meta.ai` بنص صريح مُعطَّل؛ `whatsapp.com` و`whatsapp.net` و`wa.me` و`wl.co` بنص صريح مُعطَّل مع مجموعة تثبيت SHA-256. هل يُضعف `overridePins` على مراسي المستخدم النطاقات المثبَّتة: `inferred` من XML، لم يُختبر.
- يسرد `<queries>` الخدمة `com.google.android.apps.play.billingtestcompanion.BillingOverrideService.BIND` في كليهما (مرافق اختبار Play Billing)؛ لم يُعثر على مسار كود يفعّل تجاوز الفوترة في الإصدار النهائي (`unknown`).

---

## 7. ملاحظة Baileys / velowa

لا شيء تقريباً من سطح هذا التقرير قابل للوصول من عميل WhatsApp Web عادي (velowa أو أي تنفيذ لبروتوكول Noise/الأجهزة المتعددة):

- فهرسا `mex`/`wamo` **متطابقان** مع المستهلك (2.27.2.2: ما زالا متطابقين) — لا شيء خاص بـBusiness يُضاف هناك؛ أي عميل WA Web يملك أصلاً نفس قيم doc_id.
- العمليات الـ215 (2.27.2.2: 230) الخاصة بـ`facebook-schema` (§5.3) هي سطح GraphQL الحقيقي الخاص بـBusiness، لكنها تدفقات موجَّهة بواجهة **تطبيق** Business نفسه (تحرير الكتالوج، إنشاء الإعلانات، التدريب/MAIBA، إلحاق التعايش، مصادقة الوكيل) ومحجوبة خلف حالة حساب تطبيق Business نفسه، وفي عدة مجموعات، خلف جانب خادم WhatsApp Business API/Cloud API كاملاً (التعايش، الفوترة، حسابات الإعلانات). عميل WA Web يتحدث بروتوكول الأجهزة المتعددة العادي لا مسار له لمعظم هذه — ليست ميزات بروتوكول سلكي على الإطلاق، بل استدعاءات REST/GraphQL تجريها واجهة تطبيق Business نفسه مقابل خلفية منصة الأعمال لدى Meta.
- سطح React Native لإنشاء الإعلانات / الفوترة (§3، §3.1) هو واجهة تطبيق أندرويد فقط (شاشات JS مُضمَّنة تُعرَض بواسطة `libreactnative.so`)؛ لا شيء منه ينتقل عبر بروتوكول السلك الخاص بالدردشة.
- المنطقة الوحيدة ذات الصلة بروتوكول الأجهزة المتعددة هي التعايش (`coexistence`/`connectedaccounts`/`linkedaccounts`)، التي يُغطَّى تمثيلها على مستوى الجهاز/الجلسة بالفعل في الوثائق الموجودة في `WA_MANAGED_ACCOUNT.md` §9.3 و`WA_LINKED_DEVICE_PAIRING.md` (نوع الحساب `HOSTED`، معرّف الجهاز 99، `platformType` 23/25-27) — هذا الجزء بالفعل بأقصى ما يمكن لعرض من جانب العميل فقط الوصول إليه.

الخلاصة: هذا التقرير مفيد لفهم ما *يحتويه* APK الخاص بـBusiness، لا كمصدر سطح بروتوكول سلكي جديد لـvelowa.

---

## 8. ما لم يتحقَّق منه هذا التقرير

| الثغرة | السبب | المتابعة اللازمة |
|---|---|---|
| فرق مخطط proto/السلك بين التطبيقين | **2.27.2.2: أُغلق جزئياً، انظر §8.1.** 2.26.45.x: `unknown`، لا مستنتج كمتماثل. لم تُشغَّل مرحلة proto في خط أنابيب إعادة البناء لأي من البناءين (`protoc_ok=False` في الطرفين)؛ استخراج proto الأعمق المستخدَم في مواضع أخرى من تمرير تحديث الإصدار هذا (1089 رسالة، خروج `protoc` بـ0) عمل فقط مقابل فك تجميع jadx الموجود أصلاً للمستهلك — لا يوجد فك تجميع مُكافِئ لـ`com.whatsapp.w4b` في مساحة العمل هذه. إنتاج أحدها يحتاج تشغيل jadx كامل لـAPK، محظور بقاعدة أمان صارمة لهذه الجلسة (تسبَّب سابقاً في تعطُّل آلة التحليل). غياب الدليل ليس دليلاً على الغياب. | استخراج jadx لصنف واحد أو DEX واحد محدود بأصناف الرسالة/proto فقط (لا فك تجميع كامل لـAPK) |
| أي ميزة (ميزات) تُعرَض عبر حزمة React Native الخاصة بـBusiness | ترابط اسم حزمة/مكتبة فقط (`adscreation/lwi/react/*` هو التطابق الأقوى بالاسم، لكنه غير مؤكَّد). 2.27.2.2: جدول المسارات الـ19 كله فوترة (§3.1)؛ محتوى الحزمة غير المُوجَّه ما زال غير معروف | فك تجميع محدود النطاق لأصناف `com/whatsapp/adscreation/lwi/react/*` |
| مجموعة الحزم الخاصة بالمستهلك حصراً (282 مساراً) | 2.27.2.2: أُدرجت 14 جذراً في §2.3. 2.26.45.x: غير مُجمَّعة موضوعياً في هذا التمرير — أولوية أدنى بالنظر إلى تأطير المهمة على سطح Business الخاص | تمرير مخصَّص على فرق الـ282 مساراً |
| **قيم** doc_id لـ`www`/`facebook-schema` | 2.26.45.x: فُرِّقت فقط **أسماء** العمليات. 2.27.2.2: أُنجز، لا تختلف أي عملية مشترَكة (§5) | لا شيء لـ2.27.2.2 |
| قائمة مكتبات Business الأصلية لـ2.27.2.2 | لم تُستخرَج حزمة `libs.so` superpack لبناء Business (§4) | استخراج Business `libs.so` بـoracle الجهاز/Frida |
| القائمة الكاملة للعمليات الـ215 في `facebook-schema` / المتغيرات / أشكال الاستجابة | التجميع بكلمة مفتاحية بالاسم فقط؛ لا محاولة لاستخراج موقع استدعاء أو حقل استجابة | تتبع موقع استدعاء مُستهدَف لكل مجموعة، كما فُعل لعمليات MEX في تقارير أخرى |
| العدّ لكل محور في `facebook-schema` وأي العمليات الخاصة بـBusiness جديدة منذ 2.26.49.5 | 2.27.2.2: لم تُعَد حساب الأعداد (§5.4)؛ قوائم موارد 2.26.45.7 / 2.26.49.5 غير محفوظة | إعادة تجميع مورد 2.27.2.2؛ حفظ فهرس كل بناء في البرين |
| سلاسل Business الأصلية وحمولات superpack | المكتبات الأصلية لـBusiness داخل `libs.so` (superpack) ولم تُستخرَج؛ `Libs/` للمستهلك فقط (§4.1) | استخراج بـoracle الجهاز/Frida |
| محتوى حزمة Hermes (`WhatsAppSMBAndroidBundle.js.hbc`) | فُحصت بـ`strings` فقط (أسماء وحدات RN/Relay/Billing/Comet UI)؛ لم يُفكَّك البايتكود؛ ولم يُقيَّم أي مفتاح `__DEV__` بخلاف ما في الإطار نفسه | تفكيك Hermes |
| معالج مسار `override-abprops` (`0x9a`)، وربط DI لـ`menuitem_debug_new` و`Email Debug logs` | لم يُتتبَّع (§11.3، §11.1) | تتبع معالج المسار ورسم DI |
| أسماء AB-prop لـ115 رمزاً خاصاً بـBusiness و90 خاصاً بالمستهلك؛ خصائص الأعداد الصحيحة/السلاسل/JSON | غير موجودة في الفهرس القديم 2.26.35.8؛ عُدِّد قارئ القيم المنطقية فقط؛ لم تُفحص المغلِّفات حول القارئ (أعداد الاستخدام حد أدنى) (§12) | إعادة اشتقاق الأسماء من فهرس 2.27.2.2 |
| تكافؤ ترميز العُقد/الستانزا ونظام المعرّفات في 2.27.2.2 | أُعيد فحص تكافؤ `doc_id` فقط (§10) | مقارنة قاموس رموز العقد الثنائية ومعالجات `w:biz_utils` |
| أي قيمة افتراضية أو من جهة الخادم لميزة مُقيَّدة | ساكن فقط؛ لا تشغيل على جهاز أو خادم | اختبار وقت التشغيل (لم يُجرَ شيء) |

### 8.1 فرق proto، المستهلك مقابل Business 2.27.2.2 — البنية found، المعنى inferred (2.27.2.2)

- استخراج البرين (`Tools/proto-extractor/research/2.27.2.2*`): المستهلك 1,102 رسالة / 256 enum، Business 971 رسالة / 256 enum، كلاهما `protoc` سليم. `found`.
- مطابقة بصمة مستقلة عن الاسم (`diff_versions.py`: رقم الحقل، نوع الحقل، التسمية)، من المستهلك إلى Business على 969 صنفاً من Business ذا حقول (1,099 للمستهلك): **944 مطابقاً**، 14 متغيراً (تشابه >= 0.6)، 11 بلا مقابل؛ و70 صنفاً من المستهلك بلا نظير في Business. في الاتجاه المعاكس: 1,016 مطابقاً، 28 متغيراً، 55 صنفاً من المستهلك بلا مقابل، 13 صنفاً من Business بلا مقابل في المستهلك.
- الصفوف الـ14 المتغيرة هي في الغالب حقول `configOverrides`/من نوع map أعاد المستخرِج تطبيعها (تنص ملاحظة البرين على فحص هذه الصفوف قبل وصفها بتغييرات سلكية) إضافة إلى `F12` (`loggingContext`، `providerContext`). أصناف Business الـ11 بلا مقابل لا تحمل حقولاً مسمّاة خاصة بـBusiness (أغلفة طلب/استجابة لوكيل ذكاء اصطناعي مع `configOverrides`، قائمة إلغاء `UiM`، معرّف مستخدم موسيقى `F0K`، بطاقات مهام `P1w`/`P20`، وبضع خرائط من حقل أو حقلين). معرّفات الأصناف محدِّدات مواقع لـ2.27.2.2 فقط.
- حقول حاوية `Message` (رسالة الغلاف العليا): 110 في المتغيرين كليهما في 2.26.37.6 (proto لـBusiness مستخرَج من فك تجميعه الخاص)، و119 في كليهما في 2.26.49.6 / 2.26.49.5 وفي 2.27.2.2 (أعلى رقم حقل 142؛ قوائم أرقام الحقول والأسماء متطابقة بين المتغيرين؛ معرّفات صنف الغلاف `NEH`/`FHH` في 2.26.49، و`C0260DAz` للمستهلك / `C0175CTq` لـBusiness في 2.27.2.2). المجاميع في 2.27.2.2: المستهلك 1,102 رسالة + 256 enum، Business 971 + 256. لا نوع رسالة سلكية خاص بـBusiness فقط على مستوى `Message` في أي زوج (`found`).
- القراءة: مخطط Business السلكي مجموعة جزئية تقريباً من مخطط المستهلك؛ لم تُحدَّد أي رسالة proto خاصة بـBusiness فقط. هذا **مستنتج** من المطابقة البنيوية (قد تتطابق بصمة عامة قليلة الحقول مصادفةً)؛ وليس فرقاً دلالياً حقلاً بحقل، ولم يُشغَّل شيء حياً.

---

## 9. فروق أساسية

| A | B |
|---|---|
| **تطبيق** WhatsApp Business (`com.whatsapp.w4b`) — APK متمايز بمجموعة حزمه الخاصة، هذا التقرير | WhatsApp Business **API / Cloud API** — استضافة/ترحيل رسائل رقم تجاري من جهة الخادم؛ لا APK عميل مخصَّص، يُشار إليه في أي عميل عبر حقول شهادة الاسم الموثَّق (`WA_MANAGED_ACCOUNT.md` §9) |
| حزم `coexistence`/`connectedaccounts`/`linkedaccounts` الخاصة بتطبيق Business — واجهة التطبيق الخاصة به للربط بمزوِّد Cloud API | لافتات تعايش `business_state_id` التي يراها عميل **نظير** (مستهلك أو Business) عندما يُشغِّل رقم تجاري التطبيق وAPI في آن واحد (`WA_MANAGED_ACCOUNT.md` §9.2) |
| Managed Account (`ManagedAccount*`، PAA/PMA/PMTA) — حساب **مستهلك** خاص بقاصر تحت إشراف ولي الأمر | تطبيق Business — حساب نشاط تجاري، مفهوم غير مرتبط على الإطلاق، لا تداخل كود/مخطط |
| فهرسا doc_id لـ`mex`/`wamo` — مجموعتا أسماء عمليات متطابقتان بايتياً في كلا التطبيقين | فهرس doc_id لـ`facebook-schema` — 215 عملية موجودة فقط في Business؛ هنا يعيش سطح GraphQL الخاص بـBusiness فعلياً |
| **عرض** الكتالوج/الملف الشخصي/الوسم — جذور حزم مشترَكة، موجودة في المستهلك أيضاً (فيستطيع مستخدم المستهلك تصفح كتالوج نشاط تجاري) | **تحرير** الكتالوج/الملف الشخصي/الوسم — جذور حزم خاصة بـBusiness حصراً (جانب الكتابة الذي لا يصل إليه إلا النشاط التجاري نفسه) |

---

## 10. التكافؤ على مستوى السلك عبر الإصدارات — found

على طبقة XMPP الثنائية يكاد المتغيران يتطابقان في كل زوج؛ التباين في طبقة GraphQL/`doc_id` وكود التطبيق (§5)، لا في سطح الستانزا.

| الجانب | النتيجة | الإصدار |
|---|---|---|
| فضاء أسماء خاص بـBusiness فقط | واحد بالضبط: `w:biz_utils`؛ ولا فضاء أسماء خاص بالمستهلك فقط | 2.26.37.6، 2.26.38.10 / 2.26.39.3، 2.26.49.6 / 2.26.49.5، 2.27.2.2 |
| عدد literals فضاءات الأسماء (مسح `const-string` في smali، حد أدنى) | المستهلك 30 / Business 31 (2.26.37.6، 2.26.39.3)؛ المستهلك 29 / Business 30 (2.26.49.6، 2.27.2.2: لم يعد `w:biz:p2b_report` literal في أي من التطبيقين) | لكل زوج |
| صنف حامل `w:biz_utils` | `X/GMN` (2.26.37.6)، `X/PCY` (2.27.2.2، `smali_classes13`)؛ تتبدل معرّفات الأصناف | لكل زوج |
| سمات `w:biz_utils` | 2.26.37.6: `accept_pay`، `amount`، `auth_token`، `cpf` / `cpf_value` (المعرّف الضريبي البرازيلي)، `credential_id`، `email`، `device_locale`، `fetch`، `action_id`. 2.27.2.2: `accept_pay`، `credential_id`، `device_locale`، `payment_config_id`، `success_url` وإجراءات `w:pay` وهي `br-get-merchant-config`، `br-get-p2m-checkout-session`، `remove-custom-payment-method`، `recover-account`؛ ولم يُعَد البحث عن `cpf`/`cpf_value`/`auth_token`/`email`/`amount` هناك (`unknown`) | لكل زوج |
| غرض `w:biz_utils` | IQ أداة مدفوعات/إلحاق خاصة بـBusiness؛ `inferred` من أسماء السمات، غير مُتحقَّق وقت التشغيل | الكل |
| فضاءات IQ تجارية مشتركة | `w:biz` و`w:biz:catalog` و`w:biz:directory` و`w:biz:msg_feedback` (و`w:biz:p2b_report` حتى 2.26.39.3): يشحنها المستهلك للتفاعل مع حسابات الأعمال؛ لا يكتسب Business بروتوكول ستانزا خاصاً للكتالوج/الطلبات، وتجري تدفقات الكتالوج/الطلبات عبر هذه الفضاءات إضافة إلى GraphQL | 2.26.37.6، 2.26.39.3؛ أُعيد تأكيد `directory`/`msg_feedback` في 2.27.2.2 |
| حاوية `Message` | 110 حقول في كليهما (2.26.37.6)، 119 في كليهما (2.26.49.x، 2.27.2.2)؛ أنواع التجارة (`orderMessage`، `productMessage`، `interactiveMessage`، `buttonsMessage`، `listMessage`، `templateMessage`، `paymentInviteMessage`) موجودة أصلاً في proto المستهلك | انظر §8.1 |
| تأطير العقد الثنائية، قاموس الرموز | كود مشترَك ومكتبات أصلية مشتركة معبَّأة في superpack، فلا تباين في طبقة العقد ملحوظ؛ لم يُعَد فحصه في 2.27.2.2 (`unknown`) | 2.26.37.6، 2.26.38.10 / 2.26.39.3 |
| المعرّفات | `mex`/`wamo`/`_client-persist` متطابقة بايتياً (§1.1)؛ لعمليات `www`/`facebook-schema` المشتركة 0 اختلاف في `doc_id` في 2.27.2.2؛ نظام معرّف الستانزا/JID: لا اختلاف مرئي في 2.26.37.6 | لكل زوج |

مجموعة `xmlns` للمستهلك في 2.26.37.6 (30): `fb:graphql`، `fb:multiway`، `fb:thrift_iq`، `fb:update`، `urn:xmpp:ping`، `urn:xmpp:whatsapp:account`، `urn:xmpp:whatsapp:dirty`، `urn:xmpp:whatsapp:push`، `w:account_defence`، `w:auth:backup:token`، `w:auth:key`، `w:b`، `w:biz`، `w:biz:catalog`، `w:biz:directory`، `w:biz:msg_feedback`، `w:biz:p2b_report`، `w:comms`، `w:comms:chat`، `w:g2`، `w:gp2`، `w:interop`، `w:m`، `w:mex`، `w:p`، `w:pay`، `w:profile:picture`، `w:qr`، `w:stats`، `w:sync:app:state`. لم تكن `fb:graphql` و`fb:multiway` و`fb:update` و`urn:xmpp:whatsapp:dirty` و`w:account_defence` و`w:biz:directory` و`w:biz:msg_feedback` و`w:biz:p2b_report` مدرجة في موضوع فضاءات الأسماء الأقدم `2.26.20.8` في البرين؛ هل هي جديدة أم غير مدرجة سابقاً فحسب هو `unknown`.

---

## 11. أسطح المطوّر والتصحيح والمحاكاة وبيتا — found (2.27.2.2)

فرق ساكن لـsmali/الموارد/البيان/الأصول لبناءي 2.27.2.2 (المستهلك 310,408 مقابل Business 321,946 قيمة `const-string` فريدة، فُرِّقت وصُفِّيت بـ`debug|internal|dogfood|mock|demo|beta|sandbox|staging|fake|override|simulat|force_|experiment|bypass|killswitch`؛ وفرق معرّفات `res/values/strings.xml` و`public.xml`). كل شيء `found` ما لم يُوسَم؛ لم يُشغَّل شيء على جهاز أو خادم، فكل "افتراضي" هو افتراضي الكود لا قيمة مرصودة. معرّفات الأصناف (`X/...`) محدِّدات مواقع لـ2.27.2.2؛ ومعرّفات `X/` لـBusiness والمستهلك غير مترابطة.

### 11.1 أسطح خاصة بـBusiness فقط

| السطح | الدليل (2.27.2.2) | الافتراضي / إمكانية الوصول |
|---|---|---|
| `DevSettingsActivity` في React Native ("Debug Settings") | البيان `com.facebook.react.devsupport.DevSettingsActivity`، `exported="false"`، بلا intent filter، ولا مرجع إلا البيان؛ `PreferenceActivity` مع `js_dev_mode_debug` (الافتراضي true)، `js_minify_debug` (false)، `animations_debug` (false)، `debug_http_host`؛ مدير دعم المطوّر في RN مبتور (`ReactHostImpl` `X/YpI` يسجّل `DevSupportManager.onNewReactContextCreated()` فقط)؛ أثر التفضيلات `inferred` | لا يمكن الوصول إليه؛ كود ميت |
| وحدة sandbox في RN `RelayAPIConfigModule` | `com/facebook/catalyst/modules/fbauth/`؛ `getSandbox(Callback)` / `setSandbox(String)` قابلتان للاستدعاء من JS، تخزّنان `sandbox_subdomain` (regex `[A-Za-z0-9]+([._-][A-Za-z0-9]+)*`، حد أقصى 253 حرفاً)، وافتراضات المُنشئ `facebook.com` / `graph`؛ الغرض (توجيه Graph API إلى مضيف sandbox تطويري لدى Meta) `inferred`؛ هل تقرؤه طبقة الشبكة: `unknown` | مُعطَّل (فارغ)؛ التفعيل باستدعاء JS أو تعديل تفضيل |
| خطافات تصحيح إطار RN | الخاصية `webviewDebuggingEnabled` في `ReactWebViewManager`، و`FORCE_RTL_FOR_TESTING` في `I18nUtil`، و`unstable_devToolsRequestId`، و`ReactNative__DevToolsSettings`، والسلسلة `okhttp3.mockwebserver.MockWebServer` | خامل، غير موصول بالواجهة |
| بيانات Insights التجريبية | `com.whatsapp.businesstools.insights.v2` (`InsightsOverviewActivity`، `InsightsDetailActivity`، `exported="false"`)؛ enum `X/N2J` بقيمتي `LIVE`/`MOCK`؛ extras الـintent هي `initial_data_mode` (null = LIVE) و`metric_ids`؛ يُنهي MOCK بـ`IllegalArgumentException("MOCK Insights data requires a Debug build")` (`DefaultInsightsMetricsProvider.A00`، `X/OGM`، `X/Mkj`)؛ سلاسل مُحدِّد مصدر البيانات `Choose data source` / `Live data` / `Mock data` في `X/OSk`، تظهر حين تكون `InsightsOverviewActivity.A09` false (`A09` من `X/NRi.A00()`)؛ الشرط الذي يُظهر المُحدِّد في الإصدار النهائي: `unknown`؛ المعرّفات `insight_in_development` و`mock_locations_button` و`action_add_mock_data` و`new_test_button` خاصة بـBusiness فقط | LIVE؛ MOCK غير صالح في الإصدار النهائي |
| سيناريوهات تجريبية "Organize your day" في Business Home | بطاقات مكتوبة ثابتاً في `X/Nzq`: `mock_organize_day_{no_chats_ad,no_chats_broadcast,chats_down_ad,chats_down_broadcast,no_status_post,no_status_link,waiting_up_ai,waiting_up_quick_replies}` مع روابط عميقة (`whatsapp-smb://advertise`، `business-broadcast?destination=create`، `status?gallery=1`، `biz-linked-accounts`، `biz-agents-onboarding`، `biztab/quick-replies`)؛ السطح `MOCK_WHATSAPP_FOR_SMBA_BUSINESS_HOME_ORGANIZE_DAY_QP` في `X/NB6`؛ يضيف `X/5Uj` متغير `mock_scenario` إلى طلب GraphQL (السجل `section filters recognized, mock scenario requested: `)؛ المُعيِّن `unknown` (لا مستدعٍ في الواجهة) | مُعطَّل؛ يُستخدم مسار QP الحقيقي |
| Maiba "Test your AI" / وضع العرض التجريبي | `maiba.smb.demomode.ui.MaibaDemoModeActivity` (+ شظايا `CustomPrompt` و`Feedback` و`SimulationStatePollingManager`)؛ enum نقطة الدخول `TEST_YOUR_AI` (`X/4Vy`)؛ المعرّفات `test_ai_button` و`test_ai_entrypoint_viewstub` و`demo_mode_composer_banner*`؛ العمليات الداعمة `StartSimulation` و`SimulationState` و`FetchSimulationPrompts` و`SubmitSimulationFeedback` و`CoachSimulationMessage` (§5.4)؛ بيانات محلية ثابتة `maiba_simulation_id_mock_consumer_` / `maiba_simulation_id_mock_ai_` مع دردشة عيّنة مكتوبة ثابتاً | مُقيَّد من الخادم؛ لم تُحَل بوابة AB/QE؛ خصائص ذات أسماء قديمة ذات صلة `BIZ_AI_COACHING_ENTRYPOINT_IMPROVEMENTS` (24466)، `BIZ_AI_HOME_SETTINGS_SEARCH` (14854)، الافتراضي false |
| مسارات تجريبية للروابط العميقة في Maiba | enum المسارات `X/4UO` لـ`whatsapp-smb://biz-ai-hub...` (المعالجات `X/5H*`): `/appointments/mock` و`/appointments/mock-disconnected` و`/appointments/mock-empty` و`/demo-mode-conversation` بجانب مسارات الإنتاج (`/ai-checklist` و`/review-knowledge` و`/knowledge-center` و`/ai-replies` و`/chat-history` و`/finish-setup` و`/ads-upsell` و`/lead-gen-collect-info` و`/select-catalog` و`/review-chats` و`/ai-handoffs` و`/oauth/biz_ai_redirect` و`/appointments` و`/customer-appointments` و`/retry-onboarding` و`/gdrive-connect` و`/connections` و`/setup-payment` و`/verbatim-review`)؛ يقرأ `MaibaReviewChatsActivity` معاملي استعلام URI هما `mock_scenario` و`section_ids` | مدخل `biz-ai-hub` واحد قابل للتصفح؛ هل يحترم الإصدار النهائي المسارات التجريبية: `unknown` (لم يُتتبَّع المعالج) |
| تدفق Google Business Profile التجريبي | السلاسل `Demo flow - production will use Google OAuth to verify business ownership` و`Mock multiple locations` و`Google Place ID` و`Enter a Google Place ID to link your business profile`؛ شاشة Compose `X/OIq` (`google_place_id_field`، `mock_locations_button`)؛ الأنشطة `ConnectGoogleAccountActivity` و`GoogleAccountSettingsActivity` و`GoogleEligibilityApiOptOutActivity`؛ قراءته كتدفق بديل غير مكتمل `inferred`؛ أقرب خاصية مسمّاة `WA_GOOGLE_ELIGIBILITY_API_OPT_OUT_ENABLED` (الافتراضي false) | البوابة `unknown` |
| قائمة مخفية "Debug IG Native Auth" | `action_debug_ig_native_auth` (`0x7f0b0306`، `visible="false"`) في قائمة `ConnectedAccountsActivity`؛ لا smali يشير إلى المعرّف؛ مصادقة Instagram الأصلية `connectedaccounts.ig.nativeauth.*`، `IgNativeAuthLauncherImpl`؛ `SMBA_IG_LINKING_NATIVE_AUTH_ENABLED` (26751 = `0x687f`، الافتراضي false) يُقرأ في `IgNativeAuthViewModel$loadAccounts$1` و`IgNativeAuthLauncherImpl` (متحقَّق منه)؛ `SetIGWALinkNativeAuthMutation`، extra `force_linked_account_refresh` | عنصر قائمة ميت |
| قائمة "Email Debug logs" | يضيف `X/8D7` عنصر قائمة بمعرّف 3 حين يوجد حقل Guava `Optional` (`A0B`)؛ السلسلة غائبة عن المستهلك؛ وجود DI مجهول (يُفترض غائباً) | `unknown` |
| SharedPreferences للتصحيح (قراءات فقط، لم يوجد كاتب) | `debug_skip_first_send_delay` (دوّار "For you" في Broadcast، `X/A61`، `X/A5j`)؛ `pref_should_show_quality_survey` و`pref_is_debug_quality_survey` (الافتراضي true؛ يبني `CtwaQualitySurveyViewModel$loadQualitySurvey$1` في CTWA استبياناً بديلاً `[Debug]`؛ AB `CTWA_CONVERSATION_QUALITY_SURVEY_ENABLED` الافتراضي false)؛ `ae_precheck_debug_override_ineligible` (`AeEligibilityPrecheckManagerImpl`، يجبر الفحص المسبق للنتائج المكتشَفة على غير مؤهل)؛ `maiba_suggestions_education_banner_{cooldown_override_ms,impressions_per_cycle_override,max_cycles_override}` (`X/5UV`)؛ `smb_qp_emergency_force_fetch_last_handled_nonce` (`X/O4C`، مدفوع من الخادم: `inferred`) | لا يُضبط إلا من بناء تصحيح أو تعديل root/ملف أو تفضيلات مدفوعة من الخادم |
| مسارات BUAT للفوترة | `assets/rctnavigation.json`: يبدو `BillingHubBUATRoute` و`BillingWizardBUATRoute` مسارَي اختبار؛ قراءة "BUAT" على أنها "business user acceptance test" `inferred` (§3.1) | ضمن مجموعة RN الموجَّهة |
| نقاط دخول مُصدَّرة خاصة بـBusiness فقط | `SmbLinkingService` (الإجراء `com.whatsapp.w4b.wfl.OPERATION`)، `CoexBizAppLinkActivity`، `WebLoginResultHandlerActivity` (§6.2) | مُصدَّرة |

### 11.2 أسطح خاصة بالمستهلك فقط

| السطح | الدليل (2.27.2.2) | الافتراضي |
|---|---|---|
| مخزن تصحيح نسخ/مزامنة Labyrinth الاحتياطي | الحزمة `com.whatsapp.labyrinth` (`LabyrinthJniBridge`، `LabyrinthSyncJob`، `CompanionTestMessage`، `Backup`، `Epoch`، `Device`)؛ العمليات `WaCreateLabyrinthBackupMutation` و`WaDeleteLabyrinthAccountMutation` و`WaDeleteLabyrinthThreadsMutation` و`WaRotateLabyrinthEpochMutation` و`WaUploadLabyrinthMessagesMutation` و`WaGetServerEncryptionKey`؛ ملف SharedPreferences المسمى `labyrinth_debug` (`X/R0l`)، سُجِّلت أسماء المفاتيح فقط: `backup_id` و`device_id` و`epoch_id` و`orf_client_state` و`mailbox_root_*` و`epoch_*` و`recovery_code` و`global_sync_backup_id` و`created_backup_state` و`enabled_feature` و`debug_toasts_enabled`؛ enum `enabled_feature` هو `X/Pvj` = `INTERNAL_INDEXING` و`SIDECHAT` و`COMPANION_TEST_BACKUP`؛ يسجّل `QZy` القيمة `LabyrinthSidechatConfig/isUploadEligible result=false reason=privateProcessingDisabled/uploadDisabled`؛ يجعل `debug_toasts_enabled` الصنف `LabyrinthSyncJob` يعرض toasts | كلها مُعطَّلة؛ لا كاتب في الواجهة |
| Caravan (eSIM / الخطط) | `CaravanActivity`، `CaravanEntryActivity` (`exported="false"`)، المستقبِل `caravan.esim.EsimDownloadReceiver` (الإجراءان `...DOWNLOAD_RESULT` و`...SWITCH_RESULT`)، مضيف الرابط العميق `caravan` تحت `whatsapp://`، و11 عملية `Caravan*` | البوابة `unknown` (تبدو مقيَّدة من الخادم/AB) |
| Hera / ARCI القابل للارتداء (النظارات الذكية) | خصائص بأسماء قديمة: `ARCI_DEBUG_VIEW_ENABLED` (9245، `HeraPluginImpl`)، `ARCI_TCP_SERVER_ENABLED` (9241، الكود في `X/F6u`، الربط `inferred`)، `ENABLE_ARCI_LOGGING` (12267، true)، `ARCI_RELAY_ALWAYS_ON_ENABLED` (18855، true)، `WA_ON_GARMIN` (17317)، `CRSC_ENABLED_WEAROS` (13282)، `SATELLITE_NETWORK_ENABLED` (18095)، `HN_ENABLE_WA_GROUP_VIDEO_CALL` (22283)، `DISABLE_META_AI_FOR_GARMIN` (true)؛ السلاسل `MockRawAudioSink` و`MockRawAudioSource` و`[codec-bypass]` (`HeraEncodeBypass`) و`Simulating BLE, sleeping ` و`Simulator connected` و`Waiting for simulator connection.` (`X/RQS`) و`Simulated IMU sample ready`؛ يربط `SocketClientTransport` بـ`com.facebook.stella`، ويرجع إلى `com.facebook.stella_debug` فقط حين يكون التطبيق موقَّعاً للتصحيح (`Release app; not trying debug servers`) | توقيع الإصدار النهائي لا يجرّب خادم التصحيح أبداً |
| أدوات اختبار UPI/المدفوعات في الهند | `psp_test_tool_enabled` (`X/JMY`)، القائمة `menuitem_psp_test_tool` و`menuitem_debug_fetch_bill_details`؛ `PAYMENTS_INDIA_BILL_PAY_UAT_ENV_ENABLED` (17034، الافتراضي false، `X/K0L`، `X/Jyo`)؛ `PAYMENT_SKIP_DEVICE_BINDING_PRECHECKS` (1774، الافتراضي **true**، `IndiaUpiSimVerificationActivity`)؛ سلسلة `IndiaUpiMpinDebugActivity` (في البناءين)؛ `FBPAY_DEBUG_PIN` قيمة enum من الخادم فقط؛ لدى Business `payments.indiaupi.smb.*` و`brazilpay.smb.*` و`PAYMENTS_BR_*` الخاصة به، ولم تُوجد خاصية UAT | UAT مُعطَّل |
| خطافات اختبار في كود المنتج | extra في `PmaGraduationNuxActivity` هو `extra_debug_skip_server_call` (الافتراضي false، `exported="false"`)؛ يبني `ContextualAgeCollectionRepository$verifyParentalControlsDob$2$2` طلباً بالقيمة الحرفية `nbac_mock_appeal_token` (الأثر غير متحقَّق)؛ `USE_TEST_AGE_SIGNAL` مشترَك | مُعطَّلة |
| مكوّنات ذات حالة افتراضية مجهولة | Orbit (`OrbitMessagesProvider`، `OrbitSsoProvider`، `companiondevice.orbit`)، Pixel Besties (`pixel.besties.*`، الإجراءان `...ACTION_CHAT/INVITE`)، `MetaSavesPreviewActivity`، تصدير ترحيل iOS (`migration.export.*`، الإجراء `com.whatsapp.intent.action.migrate.ios.START`)، الإهداء في الهند (`payments.indiaupi.gifting.*`)، `UnlinkedYouthAfsSubscriptionCancellationActivity`، `WearOsCtaActionReceiver`، ربط Garmin ConnectIQ | `unknown` |

### 11.3 آليات موجودة في البناءين كليهما

| الآلية | الدليل | ملاحظة |
|---|---|---|
| أنشطة أدوات التصحيح المُشار إليها بالاسم لكن **غير المشحونة** | السلاسل `com.whatsapp.debug.core.library.DebugToolsActivity` و`...debug.core.tools.wamo.WamoAfsDogfoodingHubActivity` و`...debug.wamo.WamoStatusDebugActivity` و`...payments.indiaupi.debug.ui.IndiaUpiPspTestToolActivity` و`...calling.debug.bcall.BCallSubscriberActivity`؛ لا صنف smali ولا مدخل بيان | توجد في البنى الداخلية فقط؛ يعالج `HomeActivity` وشظايا الذكاء الاصطناعي (`X/4yO`، `X/55o`) معرّف القائمة `menuitem_debug_new` (`0x7f0b2add` للمستهلك / `0x7f0b3400` لـBusiness) بـ`Intent.setClassName(..., DebugToolsActivity)`؛ عنصر القائمة يُضاف في الكود، وأي نوع بناء يضيفه `unknown` |
| سجل سلاسل أدوات التصحيح | يربط `X/Wu5` (المستهلك) / `X/WG8` (Business) مفاتيح `DEBUG_TOOLS_*`: About، Accessibility، Contacts، Conversation logging، Cron، Data Generator، Database Subsystem، Desktop Cross Sell، Gestures Education، Group Appeal، Logs، Privacy Disclosure، Privacy Tip، Reactions، Stickers، Threads logging، User Notice Framework، User Session، وحفظ/نسخ/إعادة ضبط/تجاوز الإعدادات؛ تحذير "Make sure to disable flows_ssl_pinning_enabled abprop, if you are pointing to OD" (خادم عند الطلب) | واجهة الأدوات غائبة |
| `OsmosisImporterActivity` | extra صحيح `com.whatsapp.migration.extra.OSMOSIS_DEBUG_INITIAL_SCREEN` (الافتراضي 3) | شاشة بدء مستورد ترحيل الدردشات |
| `BackupDebugActivity` | `com.whatsapp.backup.debugscreen`، التسمية "Backup debug"، `exported="false"`، العروض `backup_debug_abprops_*` و`backup_debug_estimate_*` و`backup_debug_storage_banner_*`؛ مشار إليه فقط بمراجع دوال Kotlin `X/K1u` / `X/Gxf` | |
| تشخيصات Dogfooder | `DogfooderDiagnosticsActivity` و`DogfooderDiagnosticsDetailReportActivity` (التفضيلات `dogfooder_diagnostics_preferences`، الأحداث `dogfooder_diagnostics_events`، الوسم `[DogfooderDiagnostics]`)؛ تُطلَق من الكود؛ `ANDROID_DOGFOODER_DIAGNOSTICS_ENABLED` (7814، الافتراضي false)، لم يوجد استخدام مباشر للقارئ فالبوابة `inferred` | |
| شاشات تصحيح Managed-account وغيرها | `ManagedAccountDebugConnectionActivity` و`ManagedAccountDebugPinAuthActivity` (بلا intent filter)؛ `DebugAccountInfoBottomSheetFragment` و`DebugBotProfileBottomSheetFragment` و`WDSListItemDebugPanel` (`ENABLE_WDS_LIST_ITEM_DEBUG_CONTROL_PANEL` 7852، الافتراضي false) | |
| تصحيح Meta AI incognito / TEE | التفضيلات `pref_tee_debug_config_overrides` و`pref_tee_debug_config_overrides_enable` و`pref_tee_incognito_use_case_override` و`tee_debug_request_overrides`؛ صف Compose "Incognito use case" (`Default (gtm1/ABProp)` أو مخصص؛ `X/5O0` للمستهلك، `X/5UJ` لـBusiness)؛ `metaai.incognito.internal.IncognitoChatSettingsActivity` | |
| تسجيل VoIP للتصحيح | `JNIUtils.getDebugVoipRecord{Decoder,Encoder,PreprocessedCapture,RawCapture,RawRender}Video()` تُرجع `false` ثابتاً بعد لمس `waDebugBuildSharedPreferences` | بتر في الإصدار النهائي، مقيَّد وقت التصريف |
| تفضيلات / وسائط التصحيح | `debug_force_smb_intro` (`ListsEducationalBottomSheetFragment`)، `debug_shared_device_prototype` (`LinkedDevicesActivity`)، `debug_afi_bypass_server_eligibility` (`WamoStatusPlaybackFragment`)، `debug_simulate_new_years_day`، `debug_key_validity_ms`، `debug_chat_host`، `debugGraduationScreenShownInRelease`، `pending_invite_reminder_debug_prefs`، `subscription_debug_pref_file`، `args_is_debug_flow`، `extra_unknown_age_debug_*`، `debug.wa.osmosis_override`، `debug.wa.parallel_export_override` | |
| واجهة برنامج بيتا | السلاسل "Join the beta program" و"Early access to features" و"Leave the beta program?"؛ المعرّفات `beta_optout_button` و`beta_optout_text` و`beta_text` (المستهلك `X/IWu`، `X/Mvi`؛ Business `X/FKY`، `X/89A`)؛ إضافات خاصة بـBusiness فقط: نص قائمة الانتظار "the beta is full right now ... allow more businesses" وموضوع الدعم "Question about WhatsApp Business (Beta) for Android" | |
| دفعة Dogfood وخصائص المختبِر الداخلي | يُضخّم `SettingsTabActivity` العرض `settings_dogfooding_nudge` (`0x7f0b4025` للمستهلك / `0x7f0b4b60` لـBusiness، "Join Beta" / "Become a dogfooder") حين تكون `DOGFOODING_NUDGE_SETTINGS_ENTRYPOINT_ENABLED` (22822 = `0x5926`، الافتراضي false؛ متحقَّق في البناءين)؛ `IS_INTERNAL_TESTER` (2945) و`IS_META_EMPLOYEE_OR_INTERNAL_TESTER` (1777، `WaFaConfigFetcher`) و`INTERNAL_IN_APP_BUG_REPORTING_ENABLE` (2090) و`PUBLIC_BUG_REPORTING_ANDROID` (10127) و`INTERNAL_RAGE_SHAKE_ENABLED` (4392، `InAppBugReportingActivity` مع `feature_in_development_switch`)، كلها الافتراضي false | |
| Bug bash | مضيف الرابط العميق `whatsapp://bugbash` في البيانين؛ السلاسل `BugBashSession` و`BugBashMinVersion` و`bugbash_variant_override` و`bugbash_uri`؛ النص "You joined the bug bash" و"Start bug bash" و"This test requires version %1$s or newer. Install the latest beta, alpha or debug build."؛ المحلِّل `X/Hsh` (المستهلك) / `X/Eic` (Business) | |
| الرابط العميق `override-abprops` | `whatsapp-consumer://override-abprops` و`whatsapp-smb://override-abprops`؛ يربط المحلِّلان كلاهما المضيف برمز المسار `0x9a` مع عدد صحيح لنقطة الدخول؛ لم يُعثر على المعالج الذي يستهلك `0x9a` | التوافر وكونه داخلياً فقط `unknown` |

خصائص AB شبه مطوّرية مشتركة (تُقرأ في البناءين، الافتراضي في الفهرس القديم false ما لم يُذكر؛ القيمة الحية لكل حساب من الخادم، `unknown`): `BLOKS_IS_EMPLOYEE_ANDROID` (549)، `IS_EMPLOYEE_ACCOUNT` (12978)، `WAMO_IS_INTERNAL_TESTER` (13886)، `BIZ_SEARCH_INTERNAL_DOGFOODING_ENABLED` (6743)، `ANDROID_ENABLE_VIDEO_DEBUG_OVERLAY` (20031)، `INTERNAL_GROUP_INDICATOR`، `ENABLE_SYNCD_DEBUG_DATA_IN_PATCH`، `USE_TEST_AGE_SIGNAL`، `AURA_SUBSCRIPTION_SIMULATION_ENABLED`، `AI_INFRA_TEE_TEST_REQUEST_ENABLED`، `HN_DOGFOODING`، `MALIBU_DOGFOODING`، `BLOKS_ENABLE_DEBUG_ERROR_NOTIFICATION` (الافتراضي true)، `OVERRIDE_INTERACTIVE_MESSAGE_TYPE_STRING_ENABLED` (الافتراضي true)، `NATIVE_LIB_SANDBOXING_ENABLE_{OPUSFILE,MOZJPEG,OXIDIZED_CURVE25519}`، `ANIMATED_EMOJIS_{TEST_ASSET,DOGFOOD_TEST_ASSETS}_ENABLED`.

---

## 12. ميزات خاصة بـBusiness فقط مُقيَّدة من الخادم، معطَّلة افتراضياً — found (2.27.2.2)

الكود موجود (`found`)؛ "معطَّل افتراضياً" هو افتراضي الكود المقروء من `target_default` في فهرس AB القديم 2.26.35.8 (المستوى `inferred` في 2.27.2.2)؛ الحالة الفعلية لكل حساب `unknown`.

المنهج: تُقرأ القيم المنطقية عبر `->A1J(I)Z` على قارئ MobileConfig (`LX/07T` للمستهلك، `LX/07G` لـBusiness)؛ استُخرج كل ثابت صحيح مُمرَّر إليه: المستهلك 4,548 رمزاً، Business 4,796، خاصة بـBusiness فقط 546، خاصة بالمستهلك فقط 298، مشتركة 4,250؛ الأسماء من `Protocols/ab-props/research/2.26.35.8/android-legacy-code-catalog.csv`، و115 رمزاً خاصاً بـBusiness فقط و90 خاصاً بالمستهلك فقط بلا اسم هناك. لم تُعدَّد خصائص الأعداد الصحيحة والسلاسل وJSON؛ ولم تُفحص المغلِّفات (`A0I`/`A0F`)، فالأعداد حد أدنى.

| الميزة | الدليل | خصائص AB (الأسماء القديمة، الافتراضي) |
|---|---|---|
| وكيل الذكاء الاصطناعي (Maiba / Meta Business Agent) | 53 مكوِّن بيان `maiba.smb.*` (ربط gdrive، مستودع المعرفة، مركز الشركاء، الصفحة الرئيسية للمدفوعات، تقويم 1p، القواعد، التدريب، تصدير سجل الدردشة، مراجعة الدردشات، ربط muse)؛ نحو 46 عملية مطابقة (§5.4) | `BIZ_AI_CHAT_HISTORY_EXPLICIT_OPT_IN_ENABLED` (29017)، `BIZ_AI_PAYMENT_METHOD_LINKING_ENABLED`، `BIZ_AI_THREAD_STATUS_SYNC_ENABLED`، `BIZ_AI_HIDE_MAIBA_ENTRY_POINT_WHEN_DETECTED_OUTCOME_ENABLED`: كلها false |
| البث / الرسائل المميزة في Business (Broadcast / Premium Messages) | أنشطة `marketingmessage*` و`marketingmessagemanagement` (ميزانية `BbPro*`، حدود المراسلة، التوثيق، الجماهير المخصصة) | `SMB_MARKETING_MESSAGES_ENABLED`، `SMBA_BUSINESS_BROADCAST_GENAI_MASTER_ABPROP` (22384)، `..._GENAI_TEXT`، `..._GENAI_TEXT_TO_IMAGE`، `..._GENAI_PHOTO_TO_IMAGE`، `BUSINESS_BROADCAST_CATALOG_MESSAGE_SEND_ENABLED`، `BUSINESS_BROADCAST_DOCUMENT_MESSAGE_SEND_ENABLED`: false؛ الافتراضي true: `PREMIUM_BROADCAST_SMB_PREVIEW_ENABLED`، تفاعلية `SMBA_PREMIUM_MESSAGES_*`، `BUSINESS_BROADCAST_CAMPAIGN_SYNCD_ENABLED`، `BUSINESS_BROADCAST_ACCOUNT_RECOVERY_ENABLED` |
| Meta Verified | `metaverified.*`، `MetaVerified*Activity`، `subscriptionui.smb.metaone` | `SMB_META_VERIFIED_PHASE_1B_ELIGIBILITY`، `SMB_META_VERIFIED_ADDITIONAL_ENTRY_POINTS_ENABLED`، `SMB_META_VERIFIED_MD_EXTENSION_TIERING_ENABLED`، `WA_META_VERIFIED_LOCKED_PROFILE_*`: false؛ `META_VERIFIED_QPL_ENABLED` true |
| الإعلانات (CTWA، `adscreation.lwi.*`، RN + Bloks) | §3.1، §6.2 | `CTWA_*`، `SMBA_CTWA_*`، `NAC_VALUE_PROP_*`، `SMBA_CTWA_REACT_NATIVE_BILLING_HUB_SUPPORT_ENABLED`، `..._MSITE_SUPPORT_ENABLED` (false)، `SMBA_CTWA_BLOKS_STEPPER_FLOW_ENABLED`، `SMBA_ADS4ADS_M1/M2/M3_*` |
| التعايش (تطبيق Business + Cloud API/BSP) | `coexistence.*`، عمليات `Coex*`، `CoexDummyQuery` | `COEX_ONBOARDING_ENABLED` (4705)، `COEX_ONE_CLICK_REONBOARDING_CHANGE_NUMBER_ENABLED`، `COEX_ON_DEMAND_MULTI_1P_HISTORY_SYNC_M1`، `COEX_WA_LOGIN_M2_ENABLED`، `COEX_REVOKE_MESSAGE_ENABLED`: false؛ `COEX_INFRA_PAIRING_MUTEX_KILLSWITCH` true؛ من جانب المستهلك `COEX_REVOKE_MESSAGE_ENABLED_FOR_MAIBA_CONSUMER` (رمز خاص بالمستهلك فقط، false) |
| وكلاء الأجهزة المتعددة | `smbmultideviceagents.*` | `SMB_MULTI_DEVICE_AGENTS_ENABLED` (1438)، خصائص تخصيص الدردشة: false |
| الكتالوج / الطلبات / الدفع / المواعيد / الصفحات | `flexiblecheckout`، `order*` | `ORDER_MANAGEMENT_ENABLED`، `DRAFT_ORDERS_ENABLED`، `FLEXIBLE_CHECKOUT_SMB_ENABLED`، `FLEX_CHECKOUT_AI_FORM_GENERATION_ENABLED` (26260)، `SMB_WA_PAGES_ONBOARDING_ENABLED`، `SMB_MV_CUSTOM_URL_SCALING_ENABLED`: false |
| دليل الأعمال "Project Waldo" | `nativediscovery.businessdirectory.smb` | `SMB_PROJECT_WALDO_*`، `SMB_DIRECTORY_*_GRAPHQL_REQUEST_ENABLED`: false |
| تسليم Windows/XDR | كود خاص بـBusiness فقط | `ENABLE_WINDOWS_XDR_CHAT_HANDOFF` (24783)، `ENABLE_WINDOWS_XDR_CALL_TRANSFER` (29120): false |
| واجهة reach-out timelock، حسابات الأعمال المحمية، bizalerts | `reachouttimelock.smb.*`، `protectedbusinessaccounts`، `bizalerts` | `WABIE_*REACHOUT_TIMELOCK*`: false |
| خصائص بنكهة المطوّر خاصة بـBusiness فقط | قارئات متحقَّق منها في 2.27.2.2: `BIZ_ALERTS_ENBALE_UI_DEBUGGING_MODE` (20022 = `0x4e36`، مستودع bizalerts `X/5kd`)، `COEX_REONBOARD_JEST_TEST_REREG_FAILURE_ENABLE` (22984 = `0x59c8`، `CoexAutomaticReonboardingManager`)، `SMBA_IG_LINKING_NATIVE_AUTH_ENABLED` (`0x687f`)، `FLEX_CHECKOUT_AI_FORM_GENERATION_ENABLED` (`0x6694`، `flexiblecheckout.view.CreateFormActivity`)، `ENABLE_BIZ_ALERTS` (18418 = `0x47f2`، `OrdersDeprecationAlertTrigger`)؛ وكذلك `SMB_AUTH_AGENTS_FEATURE_CONTROL_ENABLED` (27585)، `KA_AT_MD_ENABLED` (true)، وكثير من مفاتيح الإيقاف | الافتراضي false إلا ما ذُكر |

التحقق من الكود إلى السلوك: فُحصت انتقائياً سبعة رموز في 2.27.2.2، `0x4e36` و`0x59c8` و`0x687f` و`0x6694` و`0x47f2` (Business) و`0x5926` و`0x1128` (البناءان؛ ويُقرأ `0x278f` و`0x82a` أيضاً في `SettingsTabActivity`)، وطابقت كلها أسماءها القديمة؛ ومع ذلك قد يكون الرمز الواحد أُعيد استخدامه (`inferred`).

---

## 13. الخلاصة

يؤكد الشكل المتوقَّع مسبقاً — الكتالوج، الملف الشخصي/التوثيق التجاري، الوسوم، تجميع الردود السريعة/الترحيب/الغياب، ومصادقة الوكيل/الأجهزة المتعددة في كود خاص بـBusiness فقط، مع نصف العرض/الظهور من كل ميزة مشترَكاً مع المستهلك — ويضيف نتيجتين غير متوقَّعتين:

1. **`facebook-schema` هو المكان الذي يعيش فيه سطح GraphQL الحقيقي الخاص بـBusiness** (215 عملية خاصة بـBusiness: مدرِّب/قاعدة معرفة بالذكاء الاصطناعي، MAIBA، توليد العملاء المحتملين، وكيل المصادقة، التعايش، إعلانات CTWA، عمليات كتابة الكتالوج، البث التسويقي، الفوترة)، لا فهرسا `mex`/`wamo` الرئيسيان، المتطابقان بايتياً في أسماء العمليات بين التطبيقين.
2. **يحمل Business حزمة React Native + Fresco كاملة** (`com.facebook.react.*`، `libreactnative.so`، `libimagepipeline.so`، `libwacomponents.so`) غائبة تماماً عن المستهلك، على مستوى الحزمة والمكتبة الأصلية كلاهما — على الأرجح لدعم شاشات إنشاء الإعلانات، لكن حدود الميزة الدقيقة غير مؤكَّدة دون فك تجميع محدود النطاق.

فرق مخطط proto/السلك لم يُتمكَّن من إجرائه في هذا التمرير (§8) ويُسجَّل كـunknown، لا كمستنتج بأنه متماثل.

**تحديث 2.27.2.2:** يصمد الشكل نفسه. نما السطح الخاص بـBusiness (53 جذر حزمة حصرياً، 230 عملية `facebook-schema`؛ `maiba` الآن جذر مشترَك بصنف واحد للمستهلك)، وما زال `mex`/`wamo` متطابقين (260/22 عملية) ولا تختلف أي عملية مشترَكة في `doc_id`. جدول مسارات RN كله فوترة (19 مساراً، §3.1). تجد مقارنة proto مستقلة عن الاسم أن 944 من 969 صنفاً من Business مطابقة بنيوياً لأصناف المستهلك (§8.1، مجموعة جزئية تقريباً مستنتجة). لم يُعَد فرق مكتبات Business الأصلية (§4). أُعيد التحقق على 2.27.2.2 باستثناء §4.

**تحديث ممتد عبر الإصدارات (2.26.37.6 إلى 2.27.2.2):** عبر خمسة أزواج بناء لا تتباين أبداً `mex`/`wamo`/`_client-persist`، ويتنامى سطح `facebook-schema` الخاص بـBusiness فقط بشكل رتيب (188، 197، 215، 223، 230 عملية) مع تركز النمو في عمليات الذكاء الاصطناعي/الوكيل وBroadcast Pro وCTWA (§5.4)، وتنمو جذور الحزم الخاصة بـBusiness فقط 44، 43، 48، 53 بينما تتراوح الجذور الخاصة بالمستهلك فقط حول 9-14 مع انتقال `orbitsso` و`invitelink` و`car` و`bizalerts` و`maiba` داخل المجموعات الحصرية وخارجها (§2.4)، وحاوية `Message` متطابقة في المتغيرين عند 110 حقول (2.26.37.6) و119 (2.26.49.x، 2.27.2.2)، ويبقى `w:biz_utils` فضاء الأسماء الوحيد الخاص بـBusiness (§10)، واكتسب البيان خدمة مُصدَّرة واحدة خاصة بـBusiness (`SmbLinkingService`) منذ 2.26.49.5 (§6.2). أسطح المطوّر/التصحيح في معظمها ميتة أو مبتورة في الإصدار النهائي في البناءين (`debuggable="false"` في كليهما؛ `DevSettingsActivity` في RN لـBusiness بلا مراجع، وInsights MOCK يرمي استثناءً في الإصدار النهائي، و`DebugToolsActivity` مشار إليه لكنه غير مشحون، §11)؛ وميزات Business المُقيَّدة من الخادم (Maiba، Broadcast Pro، Meta Verified، CTWA، التعايش) تُشحن بافتراضات كود معطَّلة وحالة حية مجهولة (§12). كل شيء ساكن (`found`/`inferred`)؛ لا شيء `tested`.
