<!-- src-sha1: 7e2bbc1fa501638f657c6b7aa07b68cdef056147 -->
# ميزات WhatsApp التجريبية (Beta) وميزات التصحيح والمطوّرين — تقرير RE كامل
**الإصدار:** 2.27.2.2 | **التاريخ:** 2026-12-31
**النطاق:** ميزات beta وdebug والمطوّرين والداخلية (للموظفين/dogfood) والاختبار/المحاكاة (test/mock) والتشخيص والميزات التي لم تُطلق بعد في `com.whatsapp` الاستهلاكي وفي Business `com.whatsapp.w4b` بالإصدار 2.27.2.2: آليات التفعيل (AB props، التفضيلات، الـ intents، خصائص النظام، بوابات البناء)، كتالوج الميزات المتحقق منه، الميزات الموجودة لكنها معطّلة، الفروقات بين الاستهلاكي وBusiness، قناة beta وانتهاء صلاحية البناء، المحاذير، الحدود

---

## 1. نظرة عامة

مسح ساكن (static) لبناءين (الاستهلاكي `AppShell`، وBusiness `SmbAppShell`، كلاهما 2.27.2.2، أشجار apktool). السؤال: أي ميزات beta/debug/المطوّرين/الداخلية/الاختبار/التشخيص/المخفية موجودة في الشيفرة، وما الذي يتحكم في كل منها، وما القيمة الافتراضية المُترجمة. المصدر: research archive `Etc/dev-beta-features-2.27.2.2/` (13 مسحًا حسب الزاوية، 349 مفتاح ميزة، 240 منها مُتحقق منه بعمق في 40 مجموعة؛ عند التعارض بين المسح والملف العميق يُعتمد الملف العميق). لم يُشغَّل شيء على جهاز أو خادم: لا صف بمستوى `tested`.

### 1.1 إجابات قصيرة

| السؤال | الإجابة | المستوى |
|---|---|---|
| بناء قابل للتصحيح (debuggable)؟ | لا. `android:debuggable="false"` في كلا الـ manifest، ولا `android:testOnly` | found |
| رموز اتصال سرية (secret dialer)؟ | لا شيء. صفر مرشحات intent من نوع `android_secret_code` / `SECRET_CODE` في كلا الـ manifest | found |
| أعلام نوع البناء | صنف حزمة Meta `com.facebook.endtoend.EndToEnd` يسجّل `isDebugBuild` و`isPerfTestBuild` و`isE2EBuild` و`isInternalBuild` و`isSapienzBuild` و`isLionheadBuild` كلها false ("Not debug build" عند بدء التشغيل) | found |
| ما الذي يفعّل أسطح المطوّرين/الداخلية الحية؟ | AB props تُسلَّم من الخادم: رمز رقمي عبر محلّل (resolver) واحد، والقيمة الافتراضية المُترجمة `false` تقريبًا دائمًا. لا شيء من جهة العميل يقلبها في تثبيت عادي | found (الآلية)، unknown (قيمة الخادم لكل حساب) |
| مركز تصحيح Meta الداخلي | مُجرَّد (stripped). `DebugToolsActivity` وشاشات Wamo debug ومركز WAMO dogfooding و`com.whatsapp.debug.*` موجودة فقط كمعالجات قوائم أو مواقع إطلاق؛ الأصناف غير موجودة في أي dex في أي من الـ APK | found |
| خطافات خاملة (inert hooks) | تفضيلات وextras للـ intent وملفات علامة وخصائص نظام تقرؤها شيفرة الإصدار لكن لا شيء في التطبيق يكتبها. لا يمكن قلبها إلا بالوصول إلى التخزين الخاص بالتطبيق أو shell الجهاز | found (قارئات بلا كاتب)، unknown (كتّاب ديناميكيون/JNI) |
| قناة beta؟ | نعم. الثوابت `release_channel=beta` و`app_build=beta`؛ يعرض About "Version 2.27.2.2 (Beta)"؛ انتهاء صلاحية مُترجم 2027-02-01 06:05:08 UTC (Business 06:06:54)، أي بعد 47 يومًا من وقت البناء | found؛ مسار Play beta مستنتج (inferred) |
| اشتراكات (opt-ins) للمستخدم | الإعدادات > "Early access to features" (مجموعة Oxygen `wa_public_beta`، AB 22039، تعمل في الاستهلاكي فقط) وصف داخلي "Join Beta" / "Become a dogfooder" (AB 22822). كلاهما مخفي افتراضيًا | found |

### 1.2 فئات الميزات

| النوع | المعنى |
|---|---|
| debug UI | شاشة أو تراكب أو عنصر قائمة أو إيماءة للمطوّرين |
| internal row | صف للموظفين/dogfood داخل شاشة عادية |
| beta program | اشتراك (opt-in) أو جلسة QA أو علامة قناة |
| dev tool | تجاوز محلي أو أدوات |
| endpoint override | يختار staging/tier/host |
| test hook | تفضيل أو extra أو ملف أو خاصية يقرؤها كود الاختبار |
| build gate | حقيقة وقت الترجمة أو في الـ manifest |
| diagnostic | تسجيل أو إبلاغ عن الأخطاء أو crash/ANR |
| dark feature | شيفرة منتج مشحونة، معطّلة افتراضيًا |
| mechanism | بنية تحتية تعتمد عليها صفوف أخرى (ليست ميزة بحد ذاتها) |

### 1.3 قواعد الأدلة في هذا التقرير

- المستويات حسب `IMPORTANT.md`: `found` = مقروء في smali/res/manifest/نصوص native المُستشهد بها؛ `inferred` = مستنتج من حقائق found؛ `unknown` = غير محدد. "found (code), inferred (audience)" = مسار الشيفرة مقروء، ولمن هو موجَّه مستنتج.
- "Default" = القيمة الافتراضية المُترجمة (الجدول الاستهلاكي `X/07U`، وBusiness `X/07H`؛ متطابقان في القيم عدا الرمز 45720). قيمة الخادم الحية لكل حساب `unknown` لكل AB prop.
- أسماء AB props مأخوذة من الكتالوج القديم 2.26.35.8 بالربط عبر الرمز الرقمي؛ 43.7% فقط من الرموز لها اسم، والأسماء `inferred` للإصدار 2.27.2.2 أما الرموز فـ `found`.
- "Absent" في smali = لا نتيجة في `rg`؛ لا يُستبعد الوصول الديناميكي أو عبر JNI، لذا الغياب `unknown` وليس false.
- مكتبات Business الـ native مُحزَّمة في superpack `libs.so` ولم تُفكّ: كل عبارة native لـ Business هي `unknown`.
- المعرّفات المبهمة (`X/07T`، ...) مؤشرات للإصدار 2.27.2.2 حُلّت في هذا البناء وتتغير مع كل بناء. المقابض المستقرة: النصوص، مفاتيح التفضيلات، أسماء الـ manifest، رموز AB.
- يصف هذا التقرير كيف تُبوَّب الشيفرة. وهو ليس طريقة لتجاوز الحظر أو المصادقة أو الإثبات (attestation) أو حمايات الخادم.

---

## 2. آليات التفعيل

### 2.1 AB props وMobileConfig (المفتاح الرئيسي)

| الجزء | التفصيل (2.27.2.2) | المستوى |
|---|---|---|
| المحلّل (Resolver) | الاستهلاكي `X/07T` (مجرد) مع صنف فرعي `X/07U` يحمل خمس خرائط افتراضية مُترجمة؛ Business `X/07G` مع `X/07H`. قراءات typed: `A1J(code)` bool و`A0n` int و`A0v` string و`A13` JSON و`A0l` float | found |
| المخزن المحلي | ملف SharedPreferences باسم `ab-props`، مفتاح واحد لكل رمز عشري. القيمة المخزّنة تفوز، وإلا القيمة الافتراضية المُترجمة (ترتيب الرجوع الدقيق داخل `X/07T.A08` لم يُفحص) | found |
| مسار كتابة الخادم | IQ من نوع `get` في النطاق `abt` مع hash، يُكتب بالتحديث (`ab_props:sys:refresh`) | found |
| التراجع عند حلقة الانهيار | استردادان على عداد الانهيار: استبدال الملف المخزّن عند 5، وخطوة أخرى عند 10 | found |
| شكل جدول الافتراضيات (الاستهلاكي) | 24,599 رمزًا: bool 19,404 (1,614 `true`، 17,790 `false`)، int 3,898، string 929، JSON 184، float 184. 50 prop يحتوي اسمها القديم KILL/KILLSWITCH افتراضيها `true` | found |
| واصفات typed | تحمل قيمة افتراضية للإنتاج وأخرى لـ debug؛ تختلف قيمة debug عن الإنتاج في 1,108 prop (Business 1,118) لكن خانة debug لا تُقرأ أبدًا في الإصدار: بيانات ميتة | found |
| Hash للتلاعب | `X/19R` يحسب hash لـ `ab-props` (باستثناء المفاتيح `ab_props:` و`prop_override:` و`mc_expo:`) ويخزّنه مشفّرًا؛ بلا واجهة | found (على مستوى المسح) |
| هذا ليس تجاوز مطوّر | تفضيلات `ab-props` هي ذاكرة مؤقتة (cache) للقيم المعيّنة من الخادم | found |

**Props الهوية التي تفتح فروعًا "داخلية"** (كلها افتراضيًا `false`، معيّنة من الخادم؛ الأسماء `inferred`):

| الرمز | Hex | الاسم القديم | ما تبوّبه (وُجد 1777 و2945 في مواقع قراءة؛ آثار الباقي مستنتجة من الأسماء) |
|---|---|---|---|
| 1777 | 0x6f1 | IS_META_EMPLOYEE_OR_INTERNAL_TESTER | المفتاح الرئيسي: صف مستوى Private Processing (TEE) وحوار الميزة الداخلية، ومسار bug-bash والتحميل المسبق للجلسة، ونسخة الإبلاغ الداخلية عن الأخطاء |
| 2945 | 0xb81 | IS_INTERNAL_TESTER | IQ تجاوز دولة خادم المدفوعات |
| 1570 | 0x622 | IS_META_EMPLOYEE | فروع الموظفين |
| 12978 | 0x32b2 | IS_EMPLOYEE_ACCOUNT | إضافات في رفع معلومات debug |
| 13886 | 0x363e | WAMO_IS_INTERNAL_TESTER | فروع WAMO الداخلية (المركز نفسه مُجرَّد) |
| 549 | 0x225 | BLOKS_IS_EMPLOYEE_ANDROID | فروع موظفي Bloks |

كثير من القراءات مجرد وسوم تُرسل إلى الخوادم، وليست بوابات ميزات (آثار مستنتجة).

**جدول تجاوزات MobileConfig.** يحمّل `MobileConfigOverridesTableHolder` من Meta (JNI `mobileconfig-jni`) ملف تجاوزات محلي لكل معامل عند التهيئة إن وُجد (`hasOverridesFile()`؛ تجاوزات bool/int/string/experiment). لا كاتب داخل التطبيق، ولا ملف في تثبيت عادي، والقواعد النحوية والموقع غير مفكوكين؛ التحقق الـ native أُكّد على المكتبة الاستهلاكية فقط (found؛ القواعد unknown).

**متغيّرات Bug-bash ورابط `override-abprops` خاملة.** يمكن أن تحمل جلسة bug-bash `variants` لـ AB props، لكن المُطبِّق stub مُجرَّد (§6.3). المضيف `override-abprops` يُطابَق ويُوجَّه إلى المسار 0x9a، وهو `finish()` بلا أثر؛ لا يوجد محلّل (parser).

### 2.2 مسارات التجاوز المحلية (ليست AB props)

| المسار | أين | الأثر | كاتب في الإصدار | المستوى |
|---|---|---|---|---|
| تفضيل `pref_tee_tier_override`، الملف `tee_prefs` | الاستهلاكي `X/0u9`، Business `X/0tu` | مستوى Private Processing: PROD أو STAGING (يُرشَّح DEBUG) | صف إعدادات Private Processing (مرئي فقط مع AB 1777) وحوار تأكيد "Internal Feature" | found |
| `pref_tee_debug_config_overrides(_enable)` | معالجات طلبات TEE | تجاوزات طلب/إعداد debug | لا شيء (قارئات فقط؛ عناصر القائمة التي كانت تكتبه لا تُنشأ أبدًا) | found |
| `aura_flags_prefs`، المفاتيح `flag_override_<AB code>` | ورقة Aura Flags | تجاوز لكل ميزة لتبويب Aura | الورقة نفسها، يمكن بلوغها فقط عند AB 0x63c7 == 16767 | found |
| الملف `<filesDir>/debug_chat_host` (String مُسلسَل) | الاستهلاكي `X/1TP`، Business `X/1Sp`، يُقرأ عند كل اتصال دردشة | يتجاوز مضيف الدردشة | لا شيء | found |
| `labyrinth_debug` / `debug_toasts_enabled` | حزمة Labyrinth (الاستهلاكي) | رسائل toast للتصحيح | لا شيء | found |
| `pref_dogfooding_enabled` و`pref_mocking_enabled` و`payments_sandbox` | `com.whatsapp_payment_preferences` | تجاوز دعم دولة المدفوعات؛ معامل sandbox `payment_dev_cycle=dev` | لا شيء | found |
| `voip_prefs` / `debug_force_show_codec_avatar_consent` | واجهة VoIP | يفرض إظهار شاشة موافقة codec-avatar | لا شيء | found |
| `mock_acs_reqeust` (sic) | استبدال DI | مزوّد طلبات وهمي (معنى "ACS" مستنتج) | لا شيء | found / inferred |
| `pref_skip_cert_verification` | RA-TLS (libohai) | يُقرأ ويُهمَل؛ العلم الـ native مُتتبَّع إلى ctx+0xab2؛ ليس تجاوزًا فعّالًا في هذا البناء | لا شيء | found |
| Business `ae_precheck_debug_override_ineligible`، مفاتيح `maiba_onboarding_prefs`، تفضيل تأخير تخطي BBPro | تفضيلات Business | يفرض الأهلية / الوتيرة / تأخير التخطي | BBPro: معرّفات قوائم مخفية 100+ في `PremiumMessagesMainActivity`؛ الباقي لا شيء | found |
| `debug_afi_bypass_server_eligibility` | WAMO / AFI | مُبطَل بمفتاح القتل AB 0x72bc (29372، افتراضيًا `true`) | لا شيء | found |
| IQ الخادم `get-country-override` | تهيئة المدفوعات `X/Jv5` | تجاوز دولة المدفوعات | الخادم، فقط عندما AB 2945 true | found |

### 2.3 الـ Intents والروابط العميقة (deep links)

| المدخل | الهدف | البوابة | الحالة | المستوى |
|---|---|---|---|---|
| شكل المسار لرابط `bugbash` ذي مقطع واحد (`feature_id` و`feature_name` مطلوبان؛ `variants` و`min_versions` و`category` اختيارية) | `DeepLinkActivity` المسار 0xEA، يحفظ جلسة bug-bash | حساب على الجهاز وAB 1777 | يعمل فقط لحسابات المختبرين الداخليين؛ شكل manifest `whatsapp://bugbash` ميت (المصنِّف لا يعيد مسارًا، والمعالج يُسقط ذلك الـ scheme) | found؛ شكل رابط الويب inferred من مرشح autoVerify |
| `whatsapp-consumer://override-abprops`، `whatsapp-smb://override-abprops` | المسار 0x9a | لا شيء | يُطابَق، `finish()` بلا أثر؛ لا يمكن تطبيق أي قيمة AB | found |
| `wajest://test?action=jest_auto_login` | بُناة في قوائم `RegisterPhone` / تسجيل الخروج | n/a | لا scheme باسم `wajest` ولا `JestE2EDeepLinkActivity` في أي manifest: خامل | found |
| `whatsapp-smb://biz-ai-hub/review-chats?...&mock_scenario=...`، `/appointments/mock` | مسارات Maiba الوهمية | Business فقط، بوابات Maiba في Business | مسارات بيانات وهمية، معطّلة | found |
| `whatsapp://caravan` و`whatsapp://smartglasses` وروابط `incognito`، رابط ربط الشيفرة (nonce `adl_deep_link_nonce`) | روابط منتجات مرحلية | AB لكل ميزة | معطّل (caravan ينتهي بـ finish ما دامت البوابة مغلقة) | found |
| Activities بـ intent صريح فقط (بلا مرشح، غير مُصدَّرة) | `BackupDebugActivity` و`ManagedAccountDebug*Activity` و`DogfooderDiagnosticsActivity` و`InAppBugReportingActivity`، وفي Business `com.facebook.react.devsupport.DevSettingsActivity` | لا شيء | لا مُطلِق في الشيفرة (الغياب found؛ لا يُستبعد البدء الديناميكي) | found |
| مُصدَّرة لكن يُتحقق من المتصل | `WhatsAppBugReportingBridgeActivity` (بلا مرشح)، `InstrumentationAuthActivity` / `InstrumentationService` | قائمة سماح Meta للمتصلين الموثوقين (توقيع/حزمة) | قابلة للاستدعاء فقط من حزم موقّعة من Meta ضمن القائمة | found |
| extras للـ intent / معاملات fragment بلا باني داخل التطبيق | `debug_shared_device_prototype` (إضافة إلى AB 0x8669) و`debug_force_smb_intro` و`extra_debug_skip_server_call` (تخرّج PMA، الاستهلاكي) و`skip_device_binding` | وجود extra | معطّل | found |
| جدول رفض الروابط العميقة | جدول `DeepLinkActivity` بـ 81 حالة لأسباب الرفض، بوابة AB لكل رابط؛ المحلّل الأحدث "DFA" يُجرَّب أولًا، وswitch القديم احتياطيًا | لكل رابط | آلية | found |

### 2.4 خصائص النظام وملفات العلامة والبيئة

| الاسم | يقرؤه | الأثر | يتطلب | المستوى |
|---|---|---|---|---|
| `fb.running_e2e`، `persist.fb.running_e2e` (خاصية Android أو Java == "true") | `EndToEnd.isRunningEndToEndTest`، `X/08m` | وضع اختبار Meta: شراء وهمي، مفاتيح E2E proxy، تخطي جمع العمر، حقن ترويسات | كتابة خاصية بصلاحيات مرتفعة | found |
| `files/allow_config_load` (ملف عادي يملكه root) + `files/e2e/config.json` بكائن `systemproperties` | `EndToEnd.<clinit>` | يضبط خصائص Java قبل أن يقرأها أي شيء | ملف علامة يملكه root | found |
| `fb.e2e.webdriver_config` (Java) | بُناة طلبات GraphQL | يضيف الترويسة `X-FB-E2E-Config` | وضع E2E، قيمة غير فارغة | found |
| `wa.e2e.isAgeCollectionE2ETest` (Java) | معالجات التسجيل | يتخطى خطوة جمع العمر (رابط `supports_paa=1` مستنتج) | خاصية Java + وضع E2E | found |
| `wa.e2e.injectSyntheticPcm` | `JNIUtils.getE2eInjectSyntheticPcm` | علم native `e2e_inject_synthetic_pcm` (الأثر الـ native unknown) | خاصية | found (Java)، unknown (native) |
| `debug.wa.parallel_export_override` | مُصدِّر ترحيل الدردشات | `1`/`true` يفرض تصدير الأجزاء بالتوازي، وأي قيمة غير فارغة أخرى تفرض التسلسلي، وغير المضبوط يتبع AB 0x77cf (30671) | shell/root | found |
| `debug.wa.osmosis_override` | `X/NnG` | يفرض/يمنع توفر نقل البيانات على مستوى النظام من iOS إلى Android | shell/root | found |
| خاصية اسم مضيف TEE fwdproxy | `TeeTigonHttpClient` | يوجّه حركة OHTTP/TEE عبر مضيف وكيل، يُستشار داخل وضع E2E فقط | وضع E2E + خاصية | found |
| `debug.fbsystrace.*` و`fb.enable_class_coverage` و`fb.throw_on_class_load` و`fb.running_sapienz` و`fb.report_source=jest_e2e` | أصناف بنية Meta التحتية | تتبع، تسجيل تغطية الأصناف، علامات harness | خاصية | found |
| بيئة native `GLOG_*`، `FB_UNWIND_*` | libglog / libfbunwindstack | تفصيل/دليل السجل | بيئة العملية؛ التطبيق لا يستدعي `Os.setenv` أبدًا | found (على مستوى المسح) |

ملاحظة المنصة (inferred): ضبط خصائص النظام أو تحرير تفضيلات التطبيق الخاصة يتطلب وصولًا على مستوى shell/root. هذه خطافات بنية تحتية للاختبار، وليست ميزات للمستخدم.

### 2.5 بوابات البناء والـ manifest والهوية

| البوابة | الحقيقة | المستوى |
|---|---|---|
| أعلام التطبيق | `debuggable=false`، بلا `testOnly`؛ الاستهلاكي `gwpAsanMode` يساوي 1 على API 31+ (Business `default`)؛ `hasFragileUserData`؛ الاستهلاكي `largeHeap` false وBusiness true | found |
| لا `BuildConfig` | لا صنف `BuildConfig` على مستوى التطبيق في أي من الشجرتين؛ يُعبَّر عن نوع البناء عبر نصوص حرفية وثوابت harness | found |
| علامات beta | `app_build=beta` و`release_channel=beta` و`app_version=2.27.2.2` في خريطة معلومات المستخدم للتجارب (`X/NZZ` الاستهلاكي، `X/Fxc` Business مع `platform=smba`)؛ نص About "Version %s (Beta)"؛ قياس عن بعد (telemetry) `app_is_beta_release` | found |
| بوابة المُثبِّت | مصنع المزوّد يقارن حزمة المُثبِّت بـ Google Play عند كل تثبيت | found |
| تطبيق علامة Meta | الحزمة المثبتة `com.meta.testing` الموقّعة بمفتاح Meta مثبّت والحاملة للبيانات الوصفية `com.meta.testing.group` تغذّي مجموعة التجربة | found (الشيفرة)، unknown (الجهاز) |
| ثقة wearable الموقّعة بـ debug | ثقة الحزمة `stella_debug` والرجوع الاحتياطي لخادم debug في `SocketClientTransport` يتطلبان أن يكون WhatsApp نفسه موقّعًا بمفتاح مطوّر | found |
| مرافق اختبار Play Billing | مسار المكتبة (billing-eap) يُستخدم فقط إن كانت البيانات الوصفية `enableBillingOverridesTesting` تساوي true؛ البيانات الوصفية غائبة في كلا الـ manifest: ميت | found |
| رجوع dex الاحتياطي Exopackage | خطافا Buck exopackage في محمّل dex؛ يجب أن يفشل البحث الأول، ولا يفشل هنا | found |
| تجارب Dextricks GK | 35 ثابتًا تسمّي مفاتيح محمّل dex/ART (مثل `disable_dex_verifier`)، وملفات علامة/GK | found |
| فحص شهادة DCC في debug | AB 23916 (0x5d6c) `ANDROID_DCC_CERT_CHECK_ON_DEBUG_ENABLED`، افتراضيًا `true`، بلا قارئ Java (خامل) | found |
| إعداد أمان الشبكة | مطابق بايت-ببايت في التطبيقين: `base-config` يسمح بـ cleartext، ومراسي الثقة `system` و`user` (مدخل user بـ `overridePins="true"`)؛ إعدادات النطاق `facebook.com` و`instagram.com` و`jiomart.com` و`hatch-api.meta.ai` تمنع cleartext؛ و`whatsapp.com` و`whatsapp.net` و`wa.me` و`wl.co` تحمل مجموعة من 22 pin. وراثة مجموعة الـ pin للمراسي الأساسية مستنتجة من قواعد المنصة. الكتلة نفسها موجودة في 2.25.20.83 وغائبة في 2.24.1.71. تحكم فقط حزم HTTP الخاصة بالمنصة؛ مقبس Noise/chatd غير مشمول (inferred). قراءة ساكنة، لم تُرصد حركة مرور | found / inferred |
| استدلالات الهوية (من جهة العميل، الآلية فقط) | عامل رفع QPL يضع وسمي `is_employee` / `is_tester` (هويات بنمط 555 الوهمي ونطاقات داخلية)؛ مرشح جهات الاتصال يُسقط الجهات التي تبدو لموظفين عند تفعيل AB 20700؛ طبقة passkey تعالج نمط رقم اختبار معاملة خاصة | found |

### 2.6 الإيماءات وعناصر القوائم المخفية

لا رموز اتصال. كل الإيماءات القابلة للبلوغ مقيّدة بـ AB:

| الإيماءة / العنصر | البوابة | المستوى |
|---|---|---|
| هز الهاتف (rage shake) | AB 0x1128 (4392) داخلي؛ AB 0x278f (10127) عام مع تفضيل المستخدم | found |
| ضغطة مطوّلة على رسالة صوتية | AB 0x21b8 (8632) وAB النسخ الرئيسي 0xb4a (2890) | found |
| ضغطة مطوّلة على صف قائمة design-system | AB 0x1eac (7852) مع سمة تخطيط لكل صف (مضبوطة على 219 من 792 صفًا) | found |
| قائمة المزيد في عارض الحالة "Media Quality" | AB 15770 | found |
| قائمة المزيد في إعدادات النسخ الاحتياطي للدردشة "Backup Info" | AB 0x8ac5 (35525)، ليس تحت Sapienz | found |
| قائمة المزيد في Aura "Aura Flags" | AB 0x63c7 (25543) يساوي 16767 | found |
| معالجات `menuitem_debug_new` و`menuitem_wamo_afs_dogfooding_hub` و`menuitem_psp_test_tool` و"Email Debug logs" في Business | منتِج القائمة أو ربط DI (0x21f) غائب | found |

---

## 3. كتالوج الميزات (المتحقق منها)

صف واحد لكل ميزة متميزة؛ مدخلات الملف العميق المكررة مدموجة. **APK:** C استهلاكي، B Business.

### 3.1 أسطح debug داخل التطبيق والصفوف الداخلية

| الميزة | النوع | APK | ما تفعله | كيف تُفعَّل | الافتراضي | المستوى |
|---|---|---|---|---|---|---|
| Backup Info (`BackupDebugActivity`) | debug UI | C+B | تقرير للقراءة فقط: AB props وتقدير حجم النسخة الاحتياطية وحالة لافتة التخزين، مع نسخ إلى الحافظة | عنصر قائمة إعدادات النسخ الاحتياطي للدردشة، AB 0x8ac5 | off | found |
| إجراءات "[Debug Only]" لنسخ PTT | debug UI | C+B | ضغطة مطوّلة على رسالة صوتية: مسح النسخ، نسخ debug، وضع يدوي فقط للرسائل الطويلة | AB 0x21b8 وAB الرئيسي 0xb4a | off | found |
| لوحة debug لعنصر قائمة WDS | debug UI | C+B | لوحة debug بضغطة مطوّلة على صفوف design-system | AB 0x1eac وسمة الصف | off | found |
| سطر debug لمُرتِّب جمهور الحالة | debug UI | C+B | ترويسة debug في منتقي جمهور الحالة | AB 0x52b1 (21169) | off | found |
| عناصر قائمة debug لكل سطح | debug UI | C+B | عنصر حي واحد "Media Quality" في عارض الحالة؛ 7 عناصر debug أخرى معالجات فقط | AB 15770 | off | found |
| تراكب debug للفيديو (`FbVideoDebugDialog`، مشغّل Hero) | debug UI | C+B | تراكب نصي بتفاصيل المشغّل الداخلية | AB 20031 (0x4e3f) | off | found |
| مؤشر المجموعة الداخلية | internal row | C+B | شارة "INTERNAL" تحت اسم المجموعة | AB 18109 (0x46bd) وعلم لكل مجموعة على كائن المجموعة | hidden | found |
| رفع مستوى سجل ARCI / Hera | diagnostic | C | يرفع تفصيل سجل حزمة wearable (`com.meta.wearable.warp`)، ويبدأ تسجيل إحصاءات الاتصال الدوري؛ بلا واجهة (تسمية "debug view" تسمية خاطئة) | AB 9245 (0x241d)، يُقرأ في ثلاثة مواقع | off | found |
| ورقة Aura Flags ومحاكاة الاشتراك | dev tool | C+B | تجاوز محلي لأعلام مزايا Aura (WhatsApp Plus / Meta One)؛ "WA+ Simulation Mode" | القائمة تتطلب AB 0x63c7 == 16767؛ المحاكاة تتطلب AB 26086 (0x65e6) | off | found |
| صف "internal features" لـ Private Processing وحوار التأكيد | internal row | C+B | صف إعدادات يضبط تجاوز مستوى TEE على STAGING؛ حوار تأكيد للموظفين فقط | AB 1777؛ الحوار يتطلب أيضًا عدم وجود تجاوز مستوى، وشروط خدمة مجموعة AI TEE، وبوت Meta AI في المجموعة | hidden | found |
| صف "Log out" الداخلي (مع نسخة قديمة "[Internal][Old]") | internal row | C+B | الإعدادات > الحساب تسجيل الخروج مع حوار الإبقاء أو المسح | AB 16405 (0x4015) true وAB تسجيل الخروج الأساسي 28385 false؛ الصف القديم عندما يكون 28385 معطّلًا | hidden | found |
| أيقونة تقرير جودة Meta AI | internal row | C+B | أيقونة خطأ في شريط عنوان/إجراءات الدردشة الجانبية تفتح نموذج الأخطاء الداخلي مع علم Meta AI | AB 23833 (0x5d19) / 0x5ad9 (23257) | off | found |
| تجاوز دولة الخادم (المدفوعات) | internal row | C+B | `PaymentsCountryManager` يطلب من الخادم تجاوز الدولة | AB 2945 | off | found |
| dogfooding داخلي لبحث الأعمال | internal row | C+B | تجاوز فرض التشغيل لسطح الأعمال في البحث العام | AB 6743 (0x1a57)؛ رمز نصي اختياري 6744، قائمة حظر 6777 | off | found |
| إزالة الموظفين من الاقتراحات | internal row | C+B | يرشّح جهات الاتصال التي تبدو لموظفين من ترتيب الاقتراحات | AB 20700 (0x50dc) | off | found |
| ربط الأدوات المقيّد بـ dogfood | internal row | C+B | بوابات خطوط المنتجات في `InstrumentationAuthActivity` المُصدَّرة (تسجيل مرافق النظارات الذكية، CRSC v3 / QR) | AB من الخادم ومتصل موثوق موقّع من Meta يرسل extras `device_type` / `pairing_mode` | off | found (البوابات)، inferred (الغرض) |
| أصول dogfood للإيموجي المتحركة | test hook | C+B | معرّفات أصول حركة بديلة لرسائل الإيموجي فقط | AB 12495 (0x30cf)؛ بلا واجهة أو فحص بناء | off | found |
| `SAVE_CAPTURE_INTERNAL` | internal row | C+B | مهمة صورة الكاميرا تحفظ اللقطات في وجهة داخلية | AB 401 فقط؛ بلا فحص بناء أو موظف | off | found |
| تبويبا Feed/Goals "[Debug Only]" في Hatch | debug UI | C+B | تبويبات وشاشات debug (`HatchFeedActivity`، `HatchGoalsActivity`) في معلومات دردشة وكيل Muse | `isEnabled()` مثبّت على false: لا يمكن تفعيله | off | found |

### 3.2 الإبلاغ عن الأخطاء والتشخيص

| الميزة | النوع | APK | ما تفعله | كيف تُفعَّل | الافتراضي | المستوى |
|---|---|---|---|---|---|---|
| حزمة الإبلاغ عن الأخطاء داخل التطبيق | internal row | C+B | `InAppBugReportingActivity` و`BugReportingCategoriesActivity` و`WAAIBugReportingActivity`؛ نسخة داخلية (فئة "fishfooding"، مفتاح "feature in development")، rage shake، عمال رفع، طفرة إرسال MEX | داخلي: AB 2090 (0x82a) + 18303 (0x477f)؛ rage shake 4392 / 10127 (+ 19892 نسخة bottom-sheet)؛ مدخل Help AB 18302؛ كتلة offline AB 18501 (افتراضيًا `true`) | off | found (الشيفرة)، inferred (الجمهور) |
| جسر الإبلاغ عن الأخطاء بين التطبيقات | dev tool | C+B | `WhatsAppBugReportingBridgeActivity` المُصدَّرة ترفع سجلات WhatsApp لتطبيقات Meta الأولى | intent صريح مع فحص المتصل الموثوق من Meta | قابلة للاستدعاء فقط من متصلين في قائمة السماح | found |
| مجموعة Help "Share logs" | diagnostic | C+B | صفوف Help مخفية: مشاركة السجلات الأخيرة (10 دقائق، ساعتان)، كل السجلات، نطاق مخصص | ViewStub مخفي؛ بوابة AB | off | found |
| `DogfooderDiagnosticsActivity` | diagnostic | C+B | قائمة على الجهاز بأحداث ghost-view/نوع الانهيار مع إرسال تقرير (بادئة "[DogfooderDiagnostics]") | لا مُطلِق ولا كاتب أحداث في الشيفرة | dormant | found |
| مخزن debug لـ Labyrinth | dev tool | C | رسائل toast للتصحيح ومفاتيح AB 40520/40521 لحزمة Labyrinth (مزامنة الرسائل/النسخ الاحتياطي)؛ مسار رسائل اختبار المرافق في `LabyrinthJniBridge` | ملف التفضيلات `labyrinth_debug`، المفتاح `debug_toasts_enabled`؛ لا كاتب | off | found |
| معاملات debug/mock لـ VoIP | test hook | C (native) | حقول بنية native بدلالات debug/mock (تسجيل مفصّل، سجل قرار FEC، سلسلة زمنية) | التسليم من voip_settings الخادم مستنتج؛ مكتبة Business مُحزَّمة | off | found (نصوص)، inferred |
| نقاط التقاط مكالمات VoIP، ومُكيّف الشبكة، وتفضيلات بناء debug | diagnostic | C+B (native C) | تحتوي Java جانب الاستقبال لتفريغ الوسائط (RAW_CAPTURED، OUTGOING_ENCODED، ...)؛ قارئات المكيّف stubs native؛ stubs `getDebugVoipRecord*` تعيد false | تحركه native/الخادم؛ لا مُحفّز Java | off | found |
| تخطيط تراكب debug للمكالمات، وتراكب debug لمحرك AR، وخطافات اختبار انهيار Breakpad، وصادرات JNI اليتيمة | debug UI | C+B | تخطيطات/native بلا مستدعٍ Java (`cycleDebugOverlaySetup`، `panicInRust()`، `sigsegvInRust()`) | لا شيء: معاملات مغلقة دائمًا، لا inflater | dead | found |
| معرّفات مفاتيح debug للشفافية | test hook | C+B | معرّفات مفاتيح libtransparency `odml_debug` و`odml_staging` و`fa_job_debug` كنصوص سياسة إلى `nativeVerifyTransparency` | نص سياسة؛ تُستخدم سياسة الإنتاج | prod | found |

### 3.3 تجاوزات نقاط النهاية والمستوى والبيئة

| الميزة | النوع | APK | ما تفعله | كيف تُفعَّل | الافتراضي | المستوى |
|---|---|---|---|---|---|---|
| اختيار مستوى TEE | endpoint override | C+B | تعداد PROD / STAGING / DEBUG يختار نقاط نهاية Private Processing؛ DEBUG غير قابل للاختيار من الواجهة؛ 16 سياسة عميل OHAI (`WaTeeTLSSession`) | `pref_tee_tier_override` + AB 1777 | PROD | found |
| تعيين مستوى عنقود TEE | mechanism | C+B | إجراء app-state `teeClusterAssignmentAction` (الحقل 103) يحمل معرّف العنقود والمفتاح ونص المستوى؛ التجاوز المحلي STAGING فقط | إجراء متزامن | PROD | found |
| تجاوزات إعداد debug لـ TEE، وإعدادات incognito الداخلية | dev tool | C+B | تجاوزات محلية لإعداد عميل TEE؛ Activity إعدادات Meta AI incognito الداخلية | المفتاح الرئيسي مع قائمة/حوار؛ لا كاتب لتفضيل التجاوز | off | found |
| سياسات OHAI staging، وبيئات قائمة السماح لشرائح Hatch | endpoint override | C (native) | جدول سياسات libohai مع مدخلات staging؛ أسماء بيئات لـ `HatchChipAllowlistVerifier` في libwhatsappmerged | اختيار المستوى / إعداد native؛ مكتبات Business مُحزَّمة | PROD / unknown | found (نصوص) |
| خاصية TEE fwdproxy، ومفاتيح E2E Tigon proxy | endpoint override | C+B | مضيف وكيل لعميل Tigon HTTP المستخدم في حركة OHTTP/TEE | داخل وضع E2E فقط (مُصحَّح عن المسح) | off | found |
| نقطة نهاية Voice TEE staging | endpoint override | C+B | يمكن لـ `VoiceTeeHttpSignalingHandler` استهداف نقطة staging | نص حارس، مقيّد بالمستوى/E2E | off | found |
| ملف `debug_chat_host` | endpoint override | C+B | يتجاوز مضيف الدردشة عند كل اتصال | String مُسلسَل في `<filesDir>` (يتطلب كتابة في بيانات التطبيق) | absent | found |
| نطاق فرعي sandbox لـ RN Relay | endpoint override | B | `RelayAPIConfigModule.setSandbox("<label>")` يحوّل مضيف GraphQL إلى نطاق فرعي sandbox | استدعاء من جهة JS؛ المستدعون غير معروفين | off | found (الدالة)، unknown (المستدعون) |
| RP لـ passkey في Pix sandbox، وstub sandbox في `RequestStream` | endpoint override | C+B | ثوابت relying-party للـ sandbox في `PixNativePaymentsEnabler`؛ stub Java لاختيار sandbox لعميل الزمن الحقيقي | ثوابت / stub | off | found |
| RP تطوير لـ passkey لأرقام الاختبار | test hook | C+B | يعيد معرّف relying-party لـ WebAuthn للتطوير عندما تطابق هوية الحساب نمط رقم اختبار (الآلية فقط) | نمط هوية الحساب | RP الإنتاج للحسابات العادية | found |
| جدول تجاوزات MobileConfig | mechanism | C+B | انظر §2.1 | ملف؛ لا كاتب داخل التطبيق | off | found |

### 3.4 خطافات الاختبار وharness

| الميزة | النوع | APK | ما تفعله | كيف تُفعَّل | الافتراضي | المستوى |
|---|---|---|---|---|---|---|
| harness `EndToEnd` من Meta | test hook | C+B | أعلام الوضع، محمّل الإعداد، تجاوزات الاختبار؛ 13 صنفًا مرجعيًا؛ أعلام نوع البناء مطوية إلى ثوابت | الخاصية `fb.running_e2e`، أو علامة يملكها root + `e2e/config.json` (§2.4) | off | found |
| آثار وضع E2E | test hook | C+B | شراء وهمي داخل التطبيق (`is_mock_purchase`)، تخطي جمع العمر، الترويسة `X-FB-E2E-Config`، علم PCM اصطناعي. قائمة السماح `X/TAS` التي يمكنها `proceed()` عند أخطاء SSL لا تُملأ أبدًا (الفرع يبدو غير قابل للبلوغ)؛ إشارة حجم حمولة Bloks تُكبَت ولا تُفعَّل بوضع E2E | وضع E2E (§2.4) | off | found |
| روابط Jest E2E العميقة، وعلم Jest لإعادة تأهيل Coex | test hook | C+B / B | بُناة `wajest://` بلا scheme أو activity؛ فرع فشل الاختبار في `CoexAutomaticReonboardingManager` لـ Business | خامل؛ AB 22984 (0x59c8) | inert / off | found |
| خطافات اختبار E2E لـ MobileConfig، و`REG_HTTP_MOCKING_ENABLED` | test hook | C+B | `sessionbasedMcE2ETestValues`، قراءة اختبار prereg؛ AB 4126 له مدخل جدول افتراضي وتعيين فقط (بلا قارئ) | AB 0x7237 (29239) إلخ؛ بلا فحص بناء | off | found |
| مرافق اختبار Play Billing | test hook | C+B | عميل تجاوز Billing Lab | البيانات الوصفية `enableBillingOverridesTesting` (غائبة) | off, dead | found |
| تطبيق العلامة `com.meta.testing`، وثقة `stella_debug`، وExopackage، وDextricks GK | test hook | C+B (stella C، جزئيًا B) | انظر §2.5 | تطبيق علامة / بناء موقّع بمفتاح مطوّر / ملفات GK | off | found (الشيفرة)، unknown (الجهاز) |
| تجاوزات خصائص `debug.wa.*` | test hook | C+B | فرض توفر Osmosis وتصدير الدردشة المتوازي (قارئ `SystemProperties` بالانعكاس `X/05i`) | خاصية shell/root | unset | found |
| حزمة تفضيلات/extras debug المخفية | test hook | C+B | `debug_force_smb_intro` و`debug_afi_bypass_server_eligibility` و`debug_key_validity_ms` (ميت) و`debug_simulate_new_years_day` ونموذج الجهاز المشترك (+AB 0x8669) وموافقة codec-avatar و`skip_device_binding` وتفضيل FAB Muse المفروض و`extra_debug_skip_server_call` (C) و`psp_test_tool_enabled` (C) | تفضيلات/extras/ملفات بقراءة واحدة لكل منها، بلا كاتب | off | found |
| dogfood/mocking وsandbox للمدفوعات | test hook | C+B | تجاوز دعم الدولة `pref_dogfooding_enabled` / `pref_mocking_enabled` (ينتميان إلى عائلة أهلية المدفوعات `X/15n`)، و`payments_sandbox` يلحق `payment_dev_cycle=dev` | تفضيلات، بلا كاتب | off | found |
| أدوات اختبار UPI الهندية | dev tool | C (B معرّف قائمة فقط) | أداة PSP للاختبار، بيئة bill-pay، props تخطي الفحوص المسبقة | يتطلب شيفرة إضافة قائمة غائبة؛ AB props | أداة PSP off؛ bill-pay prod؛ تخطي الفحوص on | found |
| prop قائمة debug لـ Garmin WAG | test hook | C (Java) | `wag_enable_debug_menu` قيمة منطقية واحدة في مجموعة props الطرفية المعادة لتطبيق الساعة | جدول قواعد native يقرّر | off | found / inferred |
| `MockRawAudioSource/Sink` في Hera، والرجوع الاحتياطي `SocketClientTransport` | test hook | C | صوت وهمي في حزمة wearable داخل libsmartglasses-bundle؛ خدمة مقبس خادم debug | لا مستدعٍ آخر / WhatsApp موقّع بمفتاح مطوّر | off, dead | found (فحص)، inferred |
| حقول طلب mock/اختبار الحمل في Aletheia | dark feature | C+B | `AletheiaRequest` يحمل `mockSoteriaLookup` و`loadTestQps` و`loadTestRunningPeriodInSec`؛ لا شيفرة عميل تملؤها | لم يُعثر على شيء | unknown | found (على مستوى المسح) |

### 3.5 المُجرَّد أو الميت أو الخامل (موجود كنصوص أو معالجات أو موارد فقط)

| الميزة | APK | الحالة | المستوى |
|---|---|---|---|
| `DebugToolsActivity`، شاشات Wamo debug (منها `WamoStatusDebugActivity`)، مركز WAMO dogfooding (`wamo_dogfooding_hub_prefs`)، سجل تفضيلات debug drawer، `com.whatsapp.debug.*` | C+B | الأصناف غائبة من ملفات dex الـ 16 كلها في كل APK؛ مواقع الإطلاق ومعالجات القوائم باقية (`RegisterPhone` و`RegisterName` وقوائم Contacts/Home، ونقرة فقاعة "BCall" تنفّذ `startActivity` غير محروس على صنف غائب) | found |
| `ManagedAccountDebug*Activity` ("Debug Connections"، اختبار مصادقة رمز المرور) | C+B | موجودة، بلا مُطلِق؛ intent صريح فقط | found |
| صف الإعدادات "[Internal] Debug" | C+B | ViewStub لم يُنفَخ (inflate) أبدًا | found |
| موارد debug اليتيمة (تخطيط تراكب المكالمة، "[Internal] Set location to Colombia"، أدوات "[DEBUG]" للملصقات، أدوات التكبير) | C+B | لا inflater/مستدعٍ | found |
| عنصر قائمة "Debug IG Native Auth" (AB 26751 للمصادقة الأصلية نفسها) | B | عنصر غير مرئي؛ لا شيفرة تجعله مرئيًا | found |
| عنصر قائمة "Email Debug logs" | B | يتطلب ربط DI اختياري 0x21f؛ لا تنفيذ في البناء | found + inferred |
| رابط `override-abprops`، وروابط Jest، ومُطبِّق متغيّرات bug-bash | C+B | انظر §2.3 | found |
| إصلاح `SqliteShell` | C+B | ليست ميزة مطوّر: استرداد عادي لقاعدة البيانات أثناء استعادة النسخة الاحتياطية | found |

### 3.6 ميزات Business فقط

| الميزة | النوع | ما تفعله | كيف تُفعَّل | الافتراضي | المستوى |
|---|---|---|---|---|---|
| `DevSettingsActivity` في React Native ("Debug Settings") | dev tool | `PreferenceActivity` قياسي من RN؛ props اختبار webview-debug وRTL في RN | intent صريح فقط (`exported=false`، بلا مرشح) | off | found |
| مصدر LIVE/MOCK في Insights v2 | test hook | `MockMetricsSource`؛ اختيار MOCK يرمي استثناءً في الإصدار | واجهة مطوّر (ميتة) | live فقط | found |
| سيناريوهات mock لـ Organize-your-day، ومستودعات Maiba الوهمية للمواعيد/OAuth | test hook | معامل `mock_scenario` في `MaibaReviewChatsActivity`، مصدر QP وهمي، المسارات `/appointments/mock` | `whatsapp-smb://biz-ai-hub/...` | off / no-op | found |
| تأخير إرسال BBPro | dev tool | يتخطى تأخير دوّار البث "For you" | معرّفات قوائم مخفية 100+ تكتب تفضيلًا | off | found |
| استبيان جودة CTWA للتصحيح، وتجاوز AE precheck، وتجاوزات لافتة تعليم Maiba | test hook | يفرض الاستبيان / الفحص المسبق غير المؤهل / الوتيرة | تفضيلات debug، بلا كاتب | off | found |
| وضع العرض "Test your AI" في Maiba (`MaibaDemoModeActivity`)، وتدفق عرض ملف Google | dark feature | محادثة وكيل محاكاة موجّهة للإنتاج؛ شاشة كتابة "Demo flow - production will use Google OAuth" مع "Mock multiple locations" | مقيّد بالخادم / البوابة unknown | unknown / off | found |
| وضع تصحيح واجهة تنبيهات Biz | ab prop | `BIZ_ALERTS_ENBALE_UI_DEBUGGING_MODE` (sic) يُقرأ في مستودع التنبيهات | AB من الخادم | off | found (على مستوى المسح) |

### 3.7 ليست ميزات مطوّر (لا تُصنَّف تحت debug)

تفضيلات `ab-props`، مسار تحديث/تراجع/قراءة AB، وسم QPL للمختبر الداخلي، مخططات URL الإنتاجية (58 مضيفًا)، نقاط دخول الربط المُصدَّرة لتطبيقات Meta في قائمة السماح (`WFL_IPC`)، جسر Instrumentation لعملاء Meta الأوائل (النظارات الذكية)، مسارات RN لـ `Billing BUAT`، إعداد وكيل المستخدم، إعداد أمان الشبكة، إصلاح `SqliteShell`، بوابة مُثبِّت Play. الحكم لكل مرور عميق: إنتاج أو بنية تحتية.

---

## 4. ميزات موجودة لكنها غير مفعّلة

شيفرة مشحونة بقيمة افتراضية مُترجمة معطّلة، أو بمفتاح قتل، أو بلا مدخل يمكن بلوغه. "Turn-on" = ما تتطلبه الشيفرة؛ وهل يتلقاها أي حساب فعلًا `unknown`.

| الميزة | APK | البوابة | ما تتطلبه الشيفرة | الافتراضي | المستوى |
|---|---|---|---|---|---|
| ملصقات AI ("Imagine") | C+B | AB 0xa3c8 (41928) | الخادم true، قبول شروط البوت، استعلام الأهلية مؤهَّل؛ عمليات `AiStickerImagine*` جديدة في 2.27.2.2 | off | found |
| Caravan "Travel eSIM" | C | `X/Bo6.A00` (وحدة اختيارية مربوطة، ليس قاصرًا، AB 0x9ac6 / 39622؛ شاشة التفاصيل 0xada7) | أهلية الخادم ELIGIBLE؛ `whatsapp://caravan` ينتهي بـ finish ما دامت معطّلة | off | found |
| وكيل Muse للمجموعات | C+B | `X/2ML.A08` isGroupMuseMemberAccessEnabled؛ AB 33864 (prod false)، 37866 | الخادم يقلب props؛ كل عضو يحتاج عميلًا حديثًا بما يكفي | off | found |
| تأهيل/ترويج Muse بكود الدعوة | C+B | AB 0xb501 (46337) و0x98d8 (39128) و0x93e7 (37863) | الخادم؛ رفضات أهلية كثيرة (under_18 وbusiness_app وcompanion_device، ...) | off | found |
| حزمة وكلاء Hatch (Muse) | C+B | 50 activity (`exported=false`)؛ 9 أعلام `ai_hatch_*` مربوطة برموز AB (مثل 37223 و37854 و38652 و39093)؛ القيمة الافتراضية debug=true لـ 36472 و36027 بيانات ميتة | الخادم | off | found (الوجود)، inferred (الغرض) |
| ترحيل Channels إلى Chats | C+B | AB 37159 (0x9127) true و0x9129 (37161) false؛ لقطة `NewsletterMigrationDestinationsQuery` | الخادم | off | found |
| Aura / WhatsApp Plus / Meta One | C+B (الترويج C) | AB 23270 (0x5ae6) مفعّل، ومفتاح القتل 28345 (0x6eb9) معطّل؛ props لكل ميزة | الخادم لكل حساب/ترويج | off | found |
| دردشة Meta AI incognito | C+B | AB 29865 (0x74a9) ومدير الجلسة؛ الروابط `whatsapp-consumer://incognito` و`whatsapp-smb://incognito` | الخادم | off | found |
| `CarAppService` لـ Android Auto (خدمتان) | C+B | `enabled=false`؛ `CarServiceEnabler` (فحص gearhead) | مُفعِّل وقت التشغيل مع AB | off | found |
| نقاط دخول Meta AI (بلاطة، إجراء نصي، widget؛ 5 مكونات) | C (B stubs فارغة) | مكونات معطّلة تبدّلها reconcilers | reconcilers وقت التشغيل، AB | off | found |
| تصدير Android إلى iOS (`ExportMigrationActivity/Provider`، مصافحة Move to iOS) | C (B شيفرة فقط) | مكونات معطّلة | مُفعِّل وقت التشغيل / AB | off | found |
| رابط عميق لربط الشيفرة | C+B | nonce `adl_deep_link_nonce` لا يُنشئه إلا الاستهلاكي `/altLinkingPrefillRequest` | تدفق الاستهلاكي | off | found |
| تأهيل الجهاز المشترك (نص "[Internal test]") | C+B | AB 0x8669 (34409) مع extra `debug_shared_device_prototype` | الخادم مع extra | off | found |
| تضمينات البحث الدلالي | C+B | AB 0x62cf (25295): مهمة فهرسة تضمينات أسماء جهات الاتصال | الخادم | off | found |
| مزامنة السجل عند الطلب (Android beta) | C+B | AB 0x1027 (4135) نسخة beta أو 0xd09 (3337) | الخادم؛ الجهاز الأساسي يجيب على طلب جهاز مرتبط ويعلن `history_sync_on_demand` | off | found |
| فرع اختبار CAWC beta | C+B | AB 20087 (0x4e77) ورابط إعلان بخيار مكالمة | فرع تجربة في تدفق رابط مكالمة إعلانات click-to-WhatsApp (تسمية إطلاق، ليس beta للمستخدم) | off | found |
| أسماء المستخدمين (إنشاء، حجز، بحث) | C+B | AB 4745 و20189 و15956 | الخادم | off | found (على مستوى المسح) |
| جدولة Lists | C+B | الواصف 47577 (0xb9d9)؛ إجراء المزامنة `labelScheduleAction` (105) | الخادم | off | found (على مستوى المسح) |
| Business: حزمة Maiba AI (53 مكونًا)، coexistence، Meta Verified، BBPro | B | AB لكل ميزة، غالبًا افتراضيًا false؛ المدخل `whatsapp-smb://biz-ai-hub` | الخادم | off/unknown | found |

**مفاتيح القتل ذات القيمة الافتراضية المشحونة `true`** (تبقى الميزة مفعّلة إلى أن يقلبها الخادم): 50 prop يحتوي اسمها القديم KILL/KILLSWITCH (مثل 1934 و2337 و4015 و11985 و24866؛ القطبية عند كل موقع قراءة لم تُفحص)، و0x72bc (مفتاح قتل AFI bypass)، و17586 `BLOKS_ENABLE_DEBUG_ERROR_NOTIFICATION`، و23916 فحص شهادة DCC (بلا قارئ)، و`OVERRIDE_INTERACTIVE_MESSAGE_TYPE_STRING_ENABLED`.

---

## 5. الاستهلاكي مقابل Business

الشيفرة نفسها، بمعرّفات مبهمة مختلفة. جداول AB الافتراضية متطابقة القيم عدا الرمز 45720. المشترك: harness `EndToEnd` وآلية AB ومخزن مستوى TEE وbug-bash والإبلاغ عن الأخطاء وactivities الـ Backup/ManagedAccount debug ووحدة debug المُجرَّدة. الـ manifest: 1,122 مكونًا للاستهلاكي / 1,304 لـ Business؛ 306 لـ Business فقط، و124 للاستهلاكي فقط. GraphQL: 234 عملية لـ Business فقط، و28 للاستهلاكي فقط. قراءات AB: 546 رمزًا لـ Business فقط، و298 للاستهلاكي فقط، و4,250 مشتركة.

| في Business فقط | في الاستهلاكي فقط |
|---|---|
| حزمة React Native: `DevSettingsActivity` و`RelayAPIConfigModule.setSandbox` وخطافات RN webview-debug/RTL | مخزن debug لـ Labyrinth ورسالة اختبار المرافق |
| Insights LIVE/MOCK وسيناريوهات mock لـ Organize-day ومستودعات Maiba الوهمية | Caravan Travel eSIM |
| Maiba "Test your AI" وتجاوزات لافتة التعليم وتأخير تخطي BBPro واستبيان debug لـ CTWA وتجاوز AE precheck | رفع سجل wearable لـ Hera/ARCI (AB 9245) و`MockRawAudioSource/Sink` وجدول قواعد Garmin WAG في Java والرجوع الاحتياطي لخادم debug في `SocketClientTransport` |
| "Debug IG Native Auth" و"Email Debug logs" وتدفق عرض ملف Google وعلم Jest لإعادة تأهيل coex وتصحيح واجهة تنبيهات Biz | تفضيل أداة اختبار UPI الهندية `psp_test_tool_enabled` (B: معرّف القائمة والمعالج فقط) |
| رسالة التسجيل "beta is full" (رمز الخادم 0x11، إطلاق محدود، معالج التسجيل `X/FOv`) | تخطي debug لـ `PmaGraduationNuxActivity` وactivity/provider تصدير iOS ومكونات Orbit/pixel provider |
| `platform=smba` في خريطة التجارب؛ `largeHeap` true | reconcilers بلاطة/إجراء نصي Meta AI تعمل فعلًا (Business: stubs فارغة) |

الفروقات في آليات beta:

| البند | الاستهلاكي | Business |
|---|---|---|
| اشتراك Early access (Oxygen) | يعمل إذا كان AB 22039 true ويوجد معرّف جهاز AppManager | الشاشة نفسها؛ coroutines الاشتراك/الإلغاء/التوفر تسجّل دائمًا بلا شرط "no AppManager device ID, device cannot enroll"؛ الحرف `wa_public_beta` غائب عن smali الخاص بـ Business |
| "Leave Testing Program" في حوار الانتهاء | يظهر دائمًا (`X/IWu` يجعله visible) | مخفي (`X/FKY` يضبط GONE) |
| ثابت الانتهاء | 2027-02-01 06:05:08 UTC | 2027-02-01 06:06:54 UTC |
| رابط dogfood | رابط قصير `df_android` | رابط قصير `df_smb` |
| الجانب native | تفريغات Ghidra لـ 89 مكتبة | مُحزَّم في superpack، `unknown` |

---

## 6. آليات برنامج beta والانتهاء

### 6.1 ما الذي يعرّف هذا البناء كـ beta

| العلامة | القيمة | المستوى |
|---|---|---|
| شاشة About | "Version 2.27.2.2 (Beta)" (نص حرفي وقت الترجمة) | found |
| خريطة معلومات المستخدم للتجارب | `app_build=beta` و`release_channel=beta` و`app_version=2.27.2.2` | found |
| Telemetry | `app_is_beta_release` | found |
| مطابقة الحد الأدنى للإصدار في Bug-bash | يثبّت المنصة `android` ونوع البناء `beta` ونص الإصدار `2.27.2.2` | found |
| مسار رفض الرابط العميق | يرسل `release_channel "BETA"` | found |
| عوالم الخادم (universes) | أسماء مثل `*_android_beta_universe` في الجدول `X/ZBp` بنحو 390 مدخلًا؛ كيف يربط الخادم `release_channel=beta` بالتعيينات | found / unknown |
| بريد الدعم | الموضوع "Question about WhatsApp (Beta) for Android" (Business "...Business (Beta)...")؛ نسخة CC إضافية فقط عندما AB 0x680 true | found (على مستوى المسح) |

### 6.2 الاشتراكات والبرامج

| الميزة | النوع | APK | ما تفعله | كيف تُفعَّل | الافتراضي | المستوى |
|---|---|---|---|---|---|---|
| Early access (اشتراك Oxygen) | beta program | C يعمل، B stub | إعدادات "Early access to features" (`SettingsEarlyAccessActivity`)، مفتاح "Join the beta program": GraphQL `OxygenChannelOptInMutation` و`group_identifier=wa_public_beta` و`package_name=com.whatsapp`؛ الانسحاب عبر `OxygenChannelOptOutMutation`؛ النجاح يخزّن `early_access_enabled` | الصف يُنفَخ بـ AB 0x5617 (22039) وحده؛ مدخل بحث الإعدادات له بوابة رؤية إضافية؛ معرّف الجهاز من Meta AppManager (التفضيل `preloads_app_manager_id` أو `attribution_json` عبر content-resolver)، بلا معرّف = يُجهَض الاشتراك | hidden | found (البنية)، inferred (الأثر) |
| صف "Join Beta" / "Become a dogfooder" | beta program | C+B | `WDSListItem` (أيقونة `wa_ic_science`، النص الفرعي يُضبط في الشيفرة) يفتح رابط Meta قصيرًا خارجيًا؛ لا يسجّل شيئًا داخل التطبيق | AB 0x5926 (22822) true و0x5617 false؛ بلا فحص موظف | hidden | found |
| جلسة Bug-bash | beta program | C+B | QA داخلي: ينضم إلى جلسة لميزة واحدة، ويوسم تقارير الأخطاء (`key_bug_bash_feature_id`)، ويُظهر مفتاح "feature in development" | انظر §6.3 | off | found |
| beta للمرافق/الويب | beta program | C+B | الجهاز الأساسي يعلن نصوص القدرات (`is_primary_beta_build` و`external_web_beta_opt_in` و`history_sync_on_demand` عندما AB 4135/3337 true)؛ إجراء app-state `external_web_beta` (`ExternalWebBetaAction{isOptIn}`، الحقل 40 في `SyncActionValue`) من عميل ويب beta مرتبط | الطفرة تصل من جهاز مرتبط؛ لا شيء على الهاتف يرسلها؛ بوابة AB 3530 على جانب الهاتف بلا قارئ حرفي | unknown | found |
| زر "Leave Testing Program" | beta program | C (B مخفي) | يفتح `https://play.google.com/apps/testing/<package>` من حوار الانتهاء؛ موجود أيضًا في 2.25.20.83، فهو شيفرة مشتركة وليس دليلًا على مسار Play beta | يظهر في كل حوار انتهاء للاستهلاكي؛ ليس مفتاحًا | off حتى الانتهاء | found |

### 6.3 مسار شيفرة Bug-bash

```
 link (one-segment bugbash URL, feature_id + feature_name)
   │   whatsapp://bugbash form: classifier returns no route → dropped
   ▼
 DeepLinkActivity classifier (X/Hsh C, X/Eic B): needs account on device AND AB 1777
   ▼
 route 0xEA → parse feature_id, feature_name, category, variants[], min_versions[]
   ▼
 min-version check (android + beta + "2.27.2.2") → VALID / UPDATE_REQUIRED / BUILD_CHECK_WARNING
   ▼
 session persisted: prefs file bugbash_session {session, active, selected_variant_index, variant_applied=false}
   ▼
 variant applier: injected Optional absent in shipped build → NPE stub "applySelectedVariant"
   ▼
 result: reports tagged, NO AB-prop write
```

تُحلَّل AB props الخاصة بالمتغيّرات وتُحفَظ لكنها لا تُقرأ أبدًا (`BugBashVariant.abProps` مُشار إليه فقط من محلّل الرابط والمُسلسِل). يمكن لأي أحد إطلاق الرابط (alias مُصدَّر، بلا فحص مصدر)، لكن لحسابات غير داخلية يعيد المصنِّف بلا مسار؛ والأثر لحسابات داخلية يقتصر على الوسم (inferred).

### 6.4 انتهاء صلاحية البناء (آلية "Roadblocks" العادية، ليست خاصة بـ beta)

| الخطوة | التفصيل | المستوى |
|---|---|---|
| أولوية الانتهاء الفعلي | التفضيل `software_forced_expiration` (> 0)، وإلا `client_expiration_time` (> 0)، وإلا الثابت المُترجم (`X/0A7.A00`، Business `X/09v`) | found |
| الثوابت المُترجمة | وقت البناء 2026-12-16 06:05:08 UTC؛ الانتهاء 2027-02-01 06:05:08 UTC (Business 06:06:54 كلاهما)؛ 47 يومًا بالضبط | found |
| الوقت المتبقي | 33 يومًا في 2026-12-30؛ 32 يومًا في تاريخ التقرير (حساب) | found |
| حوار الساعة الخاطئة | وجود `clockWrongDate` مخزّن، أو الساعة قبل وقت البناء، أو أكثر من 365 يومًا بعد الانتهاء | found |
| ترتيب الحوارات في Home | الساعة خاطئة، ثم منتهي (`SoftwareExpiredDialogFragment`: "became out of date"، "Download" يفتح Play)، ثم على وشك الانتهاء (آخر 3 أيام، عتبات {1,2,3}، تحذير واحد على الأكثر كل 24 ساعة عبر `software_expiration_last_warned`، يُبنى في `X/JNI`) | found |
| مستدعون آخرون لفحص الانتهاء | شاشات التسجيل و`PopupNotification` و`ProfilePhotoReminder` و`InstrumentationAuthActivity` و`WaAccountsCenterServiceBinder` و`FamilyAppsCredentialsProvider`؛ سلوك كل منها لم يُتتبَّع | found (القائمة)، unknown (السلوك) |
| انتهاء مفروض من الخادم | `failure` عند تسجيل الدخول بالسبب 405 والسمة `t` (ثوانٍ) يكتب `software_forced_expiration` (يمكنه ضبط أي تاريخ)؛ طفل `client_expiration` في `ib` مع `t` يكتب `client_expiration_time` (يمكنه التقصير فقط، بعد 3 أيام على الأقل، قابل للسحب)؛ ترحيل قاعدة بيانات عالق يضبط الآن + 14 يومًا. كلا التفضيلين يُزالان بعد تحديث التطبيق (`Roadblocks/onAppUpdated`) | found |
| مقارنة مع 2.25.20.83 | `app_build=release`، الانتهاء = الأساس + (90 + k) يومًا مع jitter مبني على رقم الهاتف؛ 2.27.2.2 له ثابت واحد بعد 47 يومًا من البناء. عمر ثابت قصير متسق مع قناة beta | found (الوقائع)، inferred (القراءة) |
| Telemetry | حدث WAM `client_expiry_*` يُبنى في حوار الانتهاء، مقيّد بـ AB 0xce3 | found |

---

## 7. المحاذير والفروق الأساسية

| العَرَض / الالتباس | السبب | الحل |
|---|---|---|
| "debug view" في اسم علم تعني واجهة | الأسماء أسماء كتالوج قديمة؛ مثلًا AB 9245 يرفع تفصيل سجل wearable ولا توجد واجهة | اقرأ شيفرة القارئ لا الاسم |
| اسم AB prop رُئي في كتالوج يُعتبر حقيقة 2.27.2.2 | الأسماء من 2.26.35.8، مربوطة بالرمز؛ 56.3% من الرموز بلا اسم | اذكر الرمز (found) والاسم كـ inferred |
| قيمة "Debug default" تختلف عن prod في واصف، فيُظن أن بناء debug يفعّله | خانة debug لا تُقرأ أبدًا في الإصدار | عامل الواصفات الـ 1,108 المختلفة كبيانات ميتة |
| تفضيلات `ab-props` تُعامل كملف تجاوز محلي | هي ذاكرة مؤقتة لقيم الخادم يكتبها التحديث | ليست تجاوز مطوّر |
| أُخذ `mc_early_access` / `early_access_snapshot` على أنه اشتراك beta | تصادم أسماء: هو لقطة MobileConfig | حالة الاشتراك هي `early_access_enabled` |
| افتُرض أن `whatsapp://bugbash` يبدأ جلسة | المصنِّف يُسقط ذلك الشكل؛ شكل الويب بمقطع مسار واحد فقط يبلغ المسار 0xEA، ولحسابات AB 1777 فقط | انظر §6.3 |
| افتُرض أن رابط `override-abprops` يطبّق قيم AB | المسار 0x9a يوجّه إلى `finish()` بلا أثر؛ الوسم `abprop_override_not_allowed` تصنيف وليس تسجيلًا | خامل |
| وجود نص معالج يعني مركز debug يمكن بلوغه | المعالجات (`menuitem_debug_new`، مركز WAMO) تشير إلى أصناف غائبة من كل dex | الغياب = غير قابل للتفعيل هنا |
| تفضيل له قارئ هو مفتاح يمكن للمستخدمين قلبه | لا كاتب في التطبيق؛ يتطلب وصولًا إلى التخزين الخاص بالتطبيق | خطاف خامل |
| `pref_skip_cert_verification` تجاوز للشهادات | يُقرأ ويُهمَل؛ العلم الـ native مُتتبَّع، وليس تجاوزًا فعّالًا في هذا البناء | ليس مفتاحًا |
| قراءة إعداد أمان الشبكة كدليل على اعتراض | إعداد ساكن فقط (مراسي CA للمستخدم مع `overridePins`، وcleartext في base-config)؛ موجود منذ 2.25.20.83 | لم تُرصد حركة مرور؛ مقبس Noise غير مشمول (inferred) |
| خاصية TEE fwdproxy تعمل منفردة | تُستشار داخل وضع E2E فقط | تتطلب وضع E2E أولًا |
| وضع E2E "يفعّل" تحذيرات الحمولة / SSL proceed | إشارة حجم حمولة Bloks تُكبَت بوضع E2E؛ قائمة السماح `X/TAS` لا تُملأ أبدًا | صُحِّح في المرور العميق |
| "Leave Testing Program" يثبت وجود مسار Play beta | الشيفرة نفسها في 2.25.20.83؛ وBusiness يخفي الزر | شيفرة مشتركة |
| "Maiba Test your AI" ومسارات Billing BUAT وجسر Instrumentation كأدوات مطوّر | أسطح إنتاج أو تشغيل بيني مع Meta من الطرف الأول | ليست ميزات مطوّر (§3.7) |
| عبارات native لـ Business | `libs.so` الخاص بـ Business لم يُفك | `unknown` |

### 7.1 الفروق الأساسية

- القيمة الافتراضية المُترجمة مقابل القيمة الحية: كل "off" هنا هو القيمة الافتراضية المُترجمة؛ قيمة الخادم لكل حساب `unknown`.
- موجود مقابل قابل للبلوغ مقابل مفعّل: وجود manifest/صنف، ومسار كاتب، وبوابة AB ثلاثة فحوص منفصلة؛ معظم الصفوف تفشل في الثاني.
- أعلام الموظف/المختبر الداخلي مقابل اشتراكات المستخدم: AB 1777/2945/1570/12978/13886/549 تفتح فروعًا داخلية؛ وAB 22039/22822 تحرّك الصفين الموجّهين للمستخدم.
- نكهة beta مقابل عضوية قناة beta: الثوابت تجعل البناء يعرّف نفسه كـ beta؛ واشتراك Oxygen برنامج منفصل ومخفي وللاستهلاكي فقط.
- انتهاء البناء آلية إنتاج؛ العمر البالغ 47 يومًا فقط يشبه beta.

---

## 8. التدفقات من الطرف إلى الطرف

### 8.1 كيف يُبلَغ سطح debug أو داخلي مقيّد

```
 [Server]  AB assignment (employee / tester / cohort)
    │
    ▼
 IQ get xmlns="abt" + hash (ab_props:sys:refresh)
    │
    ▼
 [ab-props prefs]  key = decimal code  (crash counter 5 / 10: rollback)
    │
    ▼
 [Resolver X/07T.A1J(code)]  stored value, else compiled default (false)
    │
    ├── false ──────────────────────────────► surface never appears
    ▼ true
 second condition?  other AB (e.g. 0xb4a, 0x5617 false)  |  per-object flag  |  pref  |  not-under-Sapienz
    │
    ├── fails ──────────────────────────────► surface hidden
    ▼ passes
 entry point exists in this build?
    │
    ├── menu producer / class / DI binding absent ──► dead end (stripped hub, handler-only items)
    ├── no inflater, no launcher ──────────────────► dead (orphan layouts, ManagedAccountDebug*)
    ▼ yes
 [User gesture]  shake  |  long-press voice note / list row  |  overflow menu item  |  Settings row
    │
    ▼
 [Debug / internal surface]  Backup Info, PTT debug actions, rage-shake bug form, Media Quality ...
    │
    ▼
 optional local write  (tier pref, aura_flags_prefs)  ──►  next read of the pref changes behaviour
```

### 8.2 مسار البنية التحتية للاختبار (لا يبلغه المستخدم)

```
 [Device shell / root]  property fb.running_e2e=true   or   root-owned allow_config_load + e2e/config.json
    │
    ▼
 [EndToEnd.<clinit>]  load config → set Java properties → isRunningEndToEndTest()
    │
    ▼
 consumers of the flag:  mock IAP | age-collection skip | X-FB-E2E-Config header |
                         Tigon proxy keys | TEE fwdproxy | synthetic PCM flag
```

### 8.3 دورة حياة الانتهاء

```
 [Build time 2026-12-16]  ──47 days──►  [Compiled expiry 2027-02-01]
    │                                          │
    │  server may override:                    ▼
    │  reason 405 (any date)            last 3 days: about-to-expire dialog (≤1 per 24 h)
    │  client_expiration (shorten only)        │
    ▼                                          ▼
 Home: clock-wrong? → expired? → about-to-expire?     expired: blocking dialog, "Download" → Play
```

---

## 9. الحدود والمجهولات

### 9.1 ما لا يستطيع أي مرور ساكن هنا إغلاقه

- أي الحسابات تتلقى أي AB prop أعلاه، ومتى. كل "off" قيمة افتراضية مُترجمة.
- هل يعيد بناء داخلي أو موقّع من Meta وحدة `com.whatsapp.debug.*` المُجرَّدة، أو أحداث `DogfooderDiagnosticsActivity`، أو معالجًا للمسار 0x9a.
- قواعد ملف `mc_overrides.json` / ملف تجاوز MobileConfig الـ native، ومن يكتبه على جهاز مُجهَّز من Meta.
- الأثر الـ native لـ `e2e_inject_synthetic_pcm`؛ القيم الافتراضية لمعاملات VoIP debug/mock (لا يوجد تفريغ Ghidra لـ `libwhatsapp.so` / `libwhatsappmerged.so`)؛ كل ما هو native في Business.
- أي الأجهزة تحمل معرّف AppManager الذي يحتاجه اشتراك Oxygen، وهل يسرد Play مسار اختبار لهذه الحزم.
- أسماء معظم رموز AB فوق نحو 27,000 (لا مدخل في الكتالوج القديم)؛ 13,141 رمزًا بقيمة افتراضية فقط قد تُقرأ ديناميكيًا أو عبر JNI.
- سلوك الخادم تجاه `is_mock_purchase` و`X-FB-E2E-Config` و`payment_dev_cycle` و`supportsPAA` وعلامات الاختبار المشابهة.
- هل تشحن بناءات قناة الإصدار إعداد أمان شبكة مختلفًا (لم يُقارَن أي بناء متجر من 2.27.x)؛ وهل ثقة CA المستخدم مقصودة.
- ترتيب الرجوع داخل `X/07T.A08`؛ معرّفات Oxygen في Business (لا شيء بنص صريح).
- الصلة بين نص السبب `limited_release` في Business ورمز التسجيل 0x11 (لم تُتتبَّع).

### 9.2 حدود المنهج

- ساكن فقط (smali/res/manifest من apktool إضافة إلى نصوص native وتفريغات Ghidra للاستهلاكي). لا وقت تشغيل ولا خادم ولا حركة مرور مرصودة.
- 349 مفتاح ميزة: 240 متحقق منها بعمق في 40 مجموعة بمرور متشكك (skeptic)؛ و109 بقيت على مستوى المسح (قارئ واحد، دون تحقق متقاطع). المجموعة المُسقطة أُعيد بناؤها بإعادة تشغيل الدمج، لذا قد تكون بعض مفاتيح الحدود مصنَّفة خطأً.
- 234 صف ملخص في research archive تنهار إلى الميزات المتميزة أعلاه؛ والمكررات التي رأتها مجموعات عميقة مختلفة دُمجت.

### 9.3 مستوى المسح فقط (دون تحقق متشكك)

| البند | ما وجده المسح | المستوى |
|---|---|---|
| مستوى السجل مثبّت على 4 | `Application.attachBaseContext` يضبط `Log.level=4` دون شرط، ويكتب ترويسة `logfile version=2.27.2.2 level=4`؛ لا مفتاح وقت تشغيل | found (قارئ واحد) |
| رافع سجلات debug-info | `X/18P` (Business `X/180`) يبني `debuginfo.json` مع `logs.tar.gz`، ويرفعها إلى نقطة نهاية `wa_clb_data` مع `is_internal`؛ تعتمد الإضافات على AB 1777 و2090 و2945 و10127 و12978 و13007 | found (قارئ واحد) |
| محفّز السجل بدفع الخادم | وسم stanza بالمعرّف 0xeb مع الطفل `log` (`bug_id` و`is_bug_reporter`) يجعل العميل يبني نص تشخيص؛ بلا إجراء مستخدم | found (قارئ واحد) |
| رفع QPL الداخلي | `QPLUploadWorker` يرسل إلى `wa_qpl_data` مع `is_employee` / `is_tester` | found (قارئ واحد) |
| ANR / OOM / Breakpad | `SigquitBasedANRDetector` (التثبيت مقيّد بـ AB 36088)، معالج heap-dump عند OOM (الشروط في الشيفرة)، Breakpad عبر libessential؛ التقاط `os-exitinfo` بـ AB 7771 | found (قارئ واحد) |
| تتبع Profilo / Loom | AB 11667 (0x2d93) `PROFILO_PROFILING_ENABLED`؛ 11 ملف `libprofilo*.so`؛ loom فتح الدردشة AB 5233 | found (قارئ واحد) |
| بيانات debug لـ Syncd | AB 6614 `ENABLE_SYNCD_DEBUG_DATA_IN_PATCH`، AB 624 `MD_INTERNAL_APP_LOG` | found (قارئ واحد) |
| AB props تشخيصية أخرى | 7287 عنصر نائب مرئي لإسقاط الرسالة (داخلي فقط)، 25217 toast debug لـ Pathfinder، 4725 معلومات debug لاستبيان ACE، 17974 تسجيل المحادثة خارج الترتيب، 4435 / 7999 أعلام تسجيل حالة ADB، 25812 تسجيل محسّن إلى ملف، 9591 سجلات WorkManager، 22590 `USE_TEST_AGE_SIGNAL` (مدير Play Age Signals وهمي)، 24042 طلب اختبار TEE بفواصل عشوائية | found (قارئ واحد) |
| كاشفات البصمة | علامات المحاكي/ROM مخصص/su وكشف androidx Espresso/Robolectric/monkey تُجمَع للتقارير؛ الفحوص تعمل تلقائيًا، وليست مفاتيح | found (قارئ واحد) |
| native لـ Falco وcanary | natives إعداد debug في `FFSingletonJNILogger` (توجيه من الخادم؛ لم يُتتبَّع مستدعٍ من جهة WhatsApp)؛ `getCanarySentinelDirectory` (AB 0x7b47 / 31559) | found (قارئ واحد) |
| مستقبلات androidx | `ProfileInstallReceiver` و`WorkManager DiagnosticsReceiver` مُصدَّران، محميان بـ `android.permission.DUMP` | found (قارئ واحد) |
| ميزات مخفية أخرى | الدفع بفواتير UPI (الهند)، علامة me-tab (AB 4023)، شارة بريد الحساب، المكالمات عبر النظارات الذكية، SSO لربط مرافق Orbit (AB 0x9491 / 38033)، sandbox التفعيل لمكافحة السبام (AB 27506)، holdouts للأعمال (AB 36764)، ترحيل group-ack MEX (AB 45522) | found (قارئ واحد) |
