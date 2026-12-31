<!-- src-sha1: cb0828677072a707f8afccf9a6ce80d85956eb57 -->
# WhatsApp سكربتات المتصفح داخل التطبيق — Full RE Report
**الإصدار:** 2.27.2.2 | **التاريخ:** 2026-12-31
**النطاق:** أصول JavaScript من عائلة `iabjs_*` التي يحقنها WhatsApp Android في متصفحه المضمَّن داخل التطبيق (WebView): الجرد لكل بناء، وسلوك كل سكربت، والجسر الموحَّد وnonce الخاص به، وأصناف الحقن والاستهلاك الأصلية (native)، واكتشاف نماذج تسجيل الدخول وحقول الدفع، والقياس عن بُعد، ومعالجة URL/المصدر (origin)، وخصائص الأمان، والأسئلة المفتوحة

---

## 1. نظرة عامة

عندما ينقر المستخدم رابطًا في محادثة، يستطيع WhatsApp فتحه في WebView مضمَّن بدل متصفح نظام التشغيل. لا يملك WebView الذي يستضيف صفحة عادية أي قناة عودة إلى تطبيق المضيف، لذا يشحن WhatsApp شيفرة JavaScript خاصة به كموارد خام (`res/raw/iabjs_*`، بلا امتداد ملف) ويحقنها في الصفحة. تضيف السكربتات ثلاثة أشياء: جسر رسائل من الصفحة إلى native، وخطّافات الملء التلقائي / مدير بيانات الاعتماد (نماذج تسجيل الدخول، حقول الدفع، OTP، اللغة)، وقياس عن بُعد لتحميل الصفحة. توجد العائلة نفسها في iOS (`window.webkit.messageHandlers`)؛ حُلِّل هنا جانب Android فقط.

| البند | القيمة | المستوى |
|------|-------|------|
| الأصول | 16 مورد raw من `iabjs_*` في النسخة الاستهلاكية 2.27.2.2، و11 في Business 2.27.2.2 | `found` |
| Business مقابل الاستهلاكية | جميع ملفات Business الـ11 مطابقة بايتًا ببايت لنسخ النسخة الاستهلاكية (`cmp`)؛ 5 ملفات ملء تلقائي خاصة بالنسخة الاستهلاكية فقط | `found` |
| أسلوب السكربت | مصغَّر (minified)، المعرّفات غير مُعاد تسميتها (أسماء إنجليزية مقروءة)؛ يُلحِق الكود native السطر `//# sourceURL=iabjs://<name>` عند الحقن، وهو غير موجود في المورد الخام | `found` |
| الناقل | كائن جسر موحَّد واحد `iabjs_unified_bridge` (JSON على شكل `{method, payload, nonce}`)، إضافةً إلى كائن `addJavascriptInterface` قديم واحد لمسجّل الأداء | `found` |
| نقطة الدخول من جهة الصفحة | `window.__call_iabjs_unified_bridge(method, nonce, payload)` و`window.__call_iabjs_unified_bridge_tagged(...)` | `found` |
| مصادقة الاستدعاءات | nonce لكل صفحة يُقارَن في جانب native؛ عدم التطابق يُسجَّل `invalid_nonce` ويُسقَط الاستدعاء | `found` |
| الأنشطة المضيفة | `com.whatsapp.iab.IABWebCoreActivity`، `com.whatsapp.iab.watchandbrowse.WatchAndBrowseActivity`، `com.whatsapp.webview.ui.WaInAppBrowsingActivity` (`exported="false"`)، `com.whatsapp.waffle.accountlinking.wfal.FxWaInAppBrowserActivity` (`exported="false"`) | `found` |
| الاختبار وقت التشغيل | لا شيء. لم يُحمَّل أي WebView ولم تُلتقط أي حركة مرور؛ كل ذلك قراءة ساكنة للموارد الخام وsmali | n/a |

نقاط حاسمة:

- تحمل قناة الصفحة إلى native بيانات وصفية بنيوية وإشارات أحداث (أنواع الحقول المكتشفة، أحداث التركيز/الإرسال، التوقيتات). استثناءان يحملان بيانات: يرسل `iabjs_autofill_payment_detection` قيم حقول البطاقة المصنَّفة عند إرسال النموذج (القسم 6.3)، ويرسل `iabjs_autofill_form_detection` معرّفات الحقول ووسوم `autocomplete` (القسم 6.2).
- حركة native إلى الصفحة هي شيفرة محقونة (`evaluateJavascript`) إضافةً إلى استدعاءات لدوال عامة تعرّفها السكربتات (`window.__autofillFillFields`، `window._AutofillCallbackHandler`)؛ السكربتات على شكل تعبير دالة (`otp_autofill`، `global_privacy_control`) تأخذ وسيطها من native.
- 19 من أصل 35 اسم `sourceURL=iabjs://` في smali لا يملك جسمًا خامًا في APK (القسم 8)؛ سلوكها غير معروف ولا يجوز استنتاجه من الأسماء.

تقارير ذات صلة: الملخص القصير لـ iabjs وسياسة المضيف `SecureWebView` الخاصة بـ WebView منفصل لـ WhatsApp Flows موجودان في `WA_SERVER_DRIVEN_UI.md` (القسم 5.3 وأقسام جسر Flows)؛ هذا التقرير هو المعالجة الكاملة ويحلّ محل جدول iabjs هناك لـ 2.27.2.2. تفضيلات WebView على الجهاز مدرجة في `WA_LOCAL_STORAGE.md`. إجراء Bloks ‏`bk.fx.action.OpenURLInIAB` (القسم 3 من `WA_SERVER_DRIVEN_UI.md`) هو مسار موجَّه من الخادم إلى المتصفح المضمَّن نفسه.

---

## 2. الجرد وتاريخ الإصدارات

الأحجام بالبايت للمورد الخام. إصدارات الأدلة: 2.26.34.4 (دراسة research archive الأصلية)، 2.26.49.6 (إعادة التحقق)، 2.27.2.2 (أشجار apktool للنسخة الاستهلاكية وBusiness، قُرئت الملفات هنا).

| السكربت (البادئة `iabjs_`) | 2.26.34.4 | 2.26.49.6 | 2.27.2.2 استهلاكية | 2.27.2.2 Business | المستوى |
|--------------------------|-----------|-----------|-------------------|-------------------|------|
| `iabjs_bridge_init` (الملف `iabjs_iabjs_bridge_init`) | 433 | changed | 1349 | present | `found` |
| `iabjs_register_proxy` | 201 | present | 208 | present | `found` |
| `iabjs_request_idle_callback` | 219 | present | 377 | present | `found` |
| `detect_login_forms` | 14862 | changed | 17267 | present | `found` |
| `navigation_performance_logger_android` | 18893 | changed | 21828 | present | `found` |
| `navigation_timing_logger_new` | 2089 | changed | 2646 | present | `found` |
| `contentful_paint_logger` | 2529 | changed | 3437 | present | `found` |
| `web_vital_reporter` | 561 | changed | 1427 | present | `found` |
| `theme_color` | 569 | changed | 1652 | present | `found` |
| `autofill_form_detection` | 1087 | changed | 1107 | absent | `found` |
| `autofill_form_fill` | 453 | changed | 473 | absent | `found` |
| `autofill_execute_callback` | n/a | new | 89 | absent | `found` |
| `autofill_language_detect` | n/a | new | 778 | absent | `found` |
| `autofill_payment_detection` | n/a | new | 2328 | absent | `found` |
| `otp_autofill` | n/a | new | 282 | present | `found` |
| `global_privacy_control` | n/a | n/a | 236 | present | `found` |

- 2.26.34.4: 11 سكربتًا، مطابقة بايتًا ببايت بين الاستهلاكية 2.26.34.4 وBusiness 2.26.33.74 (`found`، `diff`).
- 2.26.49.6: 15 استهلاكية / 10 Business؛ الـ10 المشتركة كانت متطابقة؛ 4 سكربتات استهلاكية جديدة (`found`، إعادة تحقق research archive، لم تُقرأ مجددًا هنا).
- 2.27.2.2: 16 استهلاكية / 11 Business. الإضافة الوحيدة هي `global_privacy_control`؛ يحمله Business مع `otp_autofill`، لذا فالمجموعة الخاصة بالنسخة الاستهلاكية فقط هي سكربتات الملء التلقائي الخمسة (`found`، `ls` + `cmp`).
- تغيّرات الأحجام في كل عمود من 34.4 إلى 2.27.2.2 تعني أن كل سكربت أقدم أُعيدت كتابته مرة واحدة على الأقل؛ لذا فنسخ 34.4 الأصلية في research archive (`research/2.26.34.4/`) ليست الشيفرة الحالية.

---

## 3. الجسر الموحَّد

### 3.1 جهة الصفحة (`iabjs_bridge_init`، 2.27.2.2، `found`)

| العنصر | السلوك |
|---------|-----------|
| `window.__iabjs_unified_bridge_nonce` | يُسنَد إليه الحرفي `"%s"` في المورد الخام؛ يستبدل كود native الـ nonce الخاص بالصفحة قبل الحقن |
| `window.__iabjs.documentId` | كائن فضاء أسماء يُنشأ إن لم يوجد؛ قيمة `documentId` هي `crypto.randomUUID()` عند توفره، وإلا بديل على شكل v4 عبر `Math.random()` |
| `window.__call_iabjs_unified_bridge(method, nonce, payload)` | إن وُجد `window.iabjs_unified_bridge`: ينفِّذ `postMessage(JSON.stringify({method, payload, nonce}))` ويعيد true. وإلا يعود إلى `window.webkit.messageHandlers[method].postMessage(payload)` (مسار iOS، بلا nonce) |
| `window.__call_iabjs_unified_bridge_tagged(...)` | مثله، لكنه يضيف `documentId` أولًا إلى حمولات الكائنات غير المصفوفات |

السكربتات التي تستخدم الاستدعاء الموسوم (2.27.2.2، `found`): `contentful_paint_logger`، `navigation_timing_logger_new` (`DCL`)، `iabjs_register_proxy`. غير الموسومة: `request_idle_callback`، `autofill_language_detect`، `autofill_payment_detection`، `autofill_form_detection`، `detect_login_forms`.

### 3.2 فهرس القنوات (من الصفحة إلى native)

| اسم الدالة / المعالج | الآلية | السكربت | الحمولة | المستوى |
|-----------------------|-----------|--------|---------|------|
| `iabjs_register_proxy` | الجسر الموحَّد (موسوم) | `iabjs_register_proxy` | `{}` (+ `documentId`)؛ محروس بوجود `__call_iabjs_unified_bridge` والـ nonce | `found` |
| `iabjs_idle_callback` | الجسر الموحَّد | `iabjs_request_idle_callback` | `{}`؛ يُتخطى داخل iframes؛ `requestIdleCallback` (مهلة 2000 ms) أو `setTimeout(0)` | `found` |
| `IABAPMJSHandler` | الجسر الموحَّد | `detect_login_forms` (Android) | `{type: login_form_detected \| login_form_field_detected \| login_form_field_focused \| login_submit_button_clicked, fieldType?}` | `found` |
| `ucmLoginFormsLogger` | iOS `messageHandlers` | `detect_login_forms` (iOS) | الأحداث نفسها | `found` (السكربت)، لا مستهلك على Android |
| `requestAutoFill` | الجسر الموحَّد | `autofill_form_detection`، `autofill_payment_detection` | `{selectedAutoCompleteTag, fieldId, eventType}` | `found` |
| `notifyAutofillFocusoutEventV2` | الجسر الموحَّد | `autofill_form_detection` | `{fieldId}` | `found` |
| `formSubmitted` | الجسر الموحَّد | `autofill_form_detection` (`{}`)، `autofill_payment_detection` (`{fields:[{autocomplete,value}]}`) | انظر القسمين 6.2، 6.3 | `found` |
| `languageDetermined` | الجسر الموحَّد أو معالج iOS بالاسم نفسه | `autofill_language_detect` | `{languageCode}` | `found` |
| `DCL` | الجسر الموحَّد (موسوم) | `navigation_timing_logger_new` | `{type:"FBNavDomContentLoaded", value, documentId}` | `found` |
| `ContentfulPaintLogger` | الجسر الموحَّد (موسوم)، مشروط بـ `window.webkit` | `contentful_paint_logger` | `{fcp}` / `{lcp}` / `{inp}` | `found` |
| `navigationPerformanceLoggerJavascriptInterface` | كائن `addJavascriptInterface`، ‏`.postMessage(encodedObject)` | `navigation_performance_logger_android` | قياس JSON عن بُعد (القسم 7) | `found` |
| لا شيء (وحدة التحكم فقط) | بادئة `console.log` ‏`FBNav...` | `web_vital_reporter`، وبقية `navigation_timing_logger_new` | n/a | `found` |

### 3.3 من native إلى الصفحة

| السكربت | الشكل | كيف يقوده native | المستوى |
|--------|------|----------------------|------|
| `theme_color` | يُقيَّم إلى قيمة | يقرأ `evaluateJavascript(source, callback)` القيمة `#RRGGBB` (الافتراضي `#FFFFFF`؛ يُتحقق من نطاق ألفا في rgba) | `found` (حاقن 2.26.34.4 ‏`C43851K1q`؛ أُعيدت قراءة السكربت في 2.27.2.2) |
| `autofill_form_fill` | يعرّف `window.__autofillFillFields(fields)` مرة واحدة | يستدعيه native بـ `[{k,v}]`؛ تذهب كل `v` إلى أول عنصر `[autocomplete*="<k>"]`، ثم تُطلق أحداث `input` و`change` اصطناعية | `found` |
| `otp_autofill` | تعبير دالة `(function(otp){...})` | يطبّقه native على سلسلة OTP؛ يركّز `input[autocomplete="one-time-code"]`، ويضبط القيمة، ويطلق `input` و`change` | `found` |
| `autofill_execute_callback` | `window._AutofillCallbackHandler(!0,"%s","%s","%s")` إن كان المعالج معرَّفًا | ثلاث خانات قالب يستبدلها native؛ دلالات الخانات لم تُتتبَّع | `found` (السكربت)، الخانات `unknown` |
| `global_privacy_control` | تعبير دالة `(function(enabled){...})` | يعرّف `navigator.globalPrivacyControl = enabled` غير قابل للكتابة وغير قابل للضبط ما لم يكن `true` أصلًا أو مساويًا لـ `enabled`؛ الأخطاء مبتلَعة | `found` |

لا يملك `autofill_form_fill` و`otp_autofill` فحص origin خاصًا بهما: أي شيء يحويه DOM الصفحة نفسه هدف صالح (`found`، نص السكربت).

---

## 4. جانب native (معرّفات أصناف 2.27.2.2)

تُدوَّر المعرّفات في كل بناء؛ تنتقل النصوص والسلوك فقط. معرّفات 2.27.2.2 أدناه، موجودة في `smali_classes14/X` و`smali_classes15/X` و`smali_classes16/X` و`com/whatsapp/iab/`.

| الدور | الصنف (2.27.2.2) | الدليل | المستوى |
|------|------------------|----------|------|
| يسجّل مستمع الجسر | `X/TKL` | `addWebMessageListener("iabjs_unified_bridge", origins, listener, ...)` و`removeWebMessageListener`، عبر حدود مكتبة الدعم | `found` |
| يزيل الواجهة القديمة | `X/UEc` | `removeJavascriptInterface("iabjs_unified_bridge")` | `found` |
| التسجيل القديم، حقن bridge-init وregister-proxy، إنشاء nonce | `X/Txm` | `addJavascriptInterface`، ‏`sourceURL=iabjs://iabjs_bridge_init` و`iabjs_register_proxy`؛ يُبنى nonce من `W09.A00()` (‏`UUID.randomUUID()` داخل سماح قراءة قرص StrictMode) ‏`.toString()`؛ مسار الخطأ `nonceScriptString_is_null` | `found` |
| موزّع رسائل الجسر | `X/TRM` | يحلّل JSON، ويقرأ `nonce` عبر `optString`، ومقارنة equals آمنة للقيمة null مع الحقل المخزَّن `A07`؛ عند التطابق مع `A07` غير null تُقرأ `method` (`getString`) و`payload` (`getJSONObject`)؛ وإلا يوسم `invalid_nonce` | `found` |
| مستهلك idle callback | `X/TI0` | الحرفي `iabjs_idle_callback` | `found` |
| كائن واجهة الأداء | `X/TIq` (يُبنى بواسطة `X/UGB` الحالة `0x14`، ويمرَّر عبر `X/Sy7` الحقل `A06` إلى `X/Rxm`) | تعيد دالتا `@JavascriptInterface` ‏`enableLoafReporting()` و`enableSubresourceLogging()` الثابت 0 | `found` |
| تسجيل واجهة الأداء | `X/Rxm` | `addJavascriptInterface(obj, "navigationPerformanceLoggerJavascriptInterface")` | `found` |
| تسجيل `IABAPMJSHandler` | `com/whatsapp/iab/IABWebCoreActivity` | نص المعالج موجود | `found` |
| حاقن `global_privacy_control` | `X/UGF` | يقرأ المورد الخام، ويغلّفه كـ `(` + arg + `)`، ويُلحِق `sourceURL=iabjs://global_privacy_control`، ويسجّل عبر `X/TKL.A01` مع مجموعة origin ‏`{"*"}` (`Collections.singleton`) | `found` |
| مرجع مورد `otp_autofill` | `X/LmI` | معرّف raw مُشار إليه | `found` |
| مرجع `autofill_execute_callback`؛ نصوص `requestAutoFill` / `formSubmitted` | `X/TRh`؛ `X/TRh`، `X/Tkf`، `X/UIe` | النصوص موجودة؛ المعالجة لم تُقرأ | `found` (النصوص)، المعالجة `unknown` |

بُنى سابقة (معرّفات الأصناف، 2.26.34.4، `found`): الحاقن `C43125Jkh` (يقرأ المورد الخام، ويُلحِق `sourceURL`، و`addJavascriptInterface`)، و`L34` (‏`addWebMessageListener`/`removeJavascriptInterface`)، و`L8J` (مقارنة نصية على `iabjs_register_proxy`)، و`C46260L4s` (idle callback)، و`C43851K1q` (لون السمة). في 2.26.49.6 انتقل كود الجسر إلى `smali_classes11/X/Lbb` و`MFB` و`Ma9` (`found`، research archive). في البناء الاستهلاكي 2.26.41.6 كانت مكافئات الموزّع `HJY.A05` و`RunnableC40709HoJ` و`C39590HNn` (`found`، `WA_SERVER_DRIVEN_UI.md`، حيث يُوصَف أيضًا بأنه يسجّل في عالم JS المعزول `iab_js` حين تسمح مكتبة الدعم؛ لم يُعاد قراءة اسم هذا العالم في 2.27.2.2، لذا يُحمَل كـ `found` عند 2.26.41.6 فقط).

نصوص بلا أي إصابة native في أي مكان من `smali*` (2.27.2.2): `ucmLoginFormsLogger` (معالج iOS، متوقَّع)، `ContentfulPaintLogger` (السكربت مشروط بـ iOS أيضًا). `found` (`rg`، والغياب يعني فقط عدم وجود حرفي).

### 4.1 تدفق الحقن (2.27.2.2)

| الخطوة | ما يحدث | المستوى |
|------|--------------|------|
| 1 | يبني native الـ nonce (سلسلة UUID عشوائية) ويستبدله في `"%s"` الخاص بـ `iabjs_bridge_init` (موضع الاستبدال لم يُتتبَّع) | الإنشاء `found`، الاستبدال `unknown` |
| 2 | يُحقن `bridge_init` مع `sourceURL=iabjs://iabjs_bridge_init`؛ يعرّف `__call_iabjs_unified_bridge[_tagged]` و`__iabjs.documentId` | `found` |
| 3 | يُسجَّل كائن الجسر `iabjs_unified_bridge` عبر `addWebMessageListener` (المفضَّل) أو `addJavascriptInterface` (البديل) | `found` |
| 4 | يُطلق `iabjs_register_proxy` الدالة `iabjs_register_proxy` (موسومة، `{}`)؛ يقارن `X/TRM` اسم الدالة | `found` |
| 5 | تُحقن سكربتات الميزات مع `sourceURL` خاص بها؛ يتبادل JS الصفحة وnative الأحداث كما في القسم 3 | `found` |

---

## 5. خصائص الأمان

| الخاصية | الملاحظة | المستوى |
|----------|-------------|------|
| مصادقة الصفحة إلى native | nonce في كل غلاف جسر موحَّد، يُقارَن في `X/TRM`؛ الـ nonce غير الصالح يُسقَط ويوسم `invalid_nonce` | `found` |
| مصدر nonce | UUID عشوائي (`UUID.randomUUID()` في `X/W09`) لكل حقن صفحة | `found` (الإنشاء)، القوة كسر لا يمكن تخمينه `inferred` |
| انكشاف nonce | الـ nonce متغير JS عام (`window.__iabjs_unified_bridge_nonce`) يقرؤه أي سكربت يعمل في عالم JS نفسه؛ لم يُعاد قراءة ما إذا كان عالم الجسر معزولًا عن سكربتات الصفحة نفسها في 2.27.2.2 | `inferred` / `unknown` |
| مسار iOS | ‏`messageHandlers[method].postMessage(payload)`: لا nonce على السلك | `found` (السكربت) |
| مرشّح origin على `addWebMessageListener` | يمرّر native مجموعة origin يزوّدها المستدعي؛ في `global_privacy_control` هي `{"*"}`؛ أما للجسر نفسه فلم تُتتبَّع المجموعة | `found` (GPC)، `unknown` (الجسر) |
| البديل القديم | كائن `addJavascriptInterface` مكشوف لكل إطار في WebView؛ لا مرشّح origin (سلوك المنصة) | `inferred` |
| توزيع الدوال | مقارنة نصية عادية / بحث مستمع بمفتاح الدالة، لا جدول موقَّع أو مُنمَّط | `found` (2.26.34.4 ‏`L8J`، 2.27.2.2 ‏`X/TRM`) |
| تصدير النشاط المضيف | يضبط `WaInAppBrowsingActivity` و`FxWaInAppBrowserActivity` ‏`exported="false"`؛ أما `IABWebCoreActivity` و`WatchAndBrowseActivity` فلا يصرّحان بـ `exported` ولا بـ intent filter (المانيفست من عصر `targetSdkVersion` 36، فلا يُصدَّران افتراضيًا) | `found` (المانيفست)، السلوك الافتراضي `inferred` |
| نطاق الإطارات | يعود `iabjs_request_idle_callback` مبكرًا عندما `window.self !== window.top`؛ ويعمل `detect_login_forms` على المستند الذي يُحقن فيه | `found` |
| علامات `iabjs_*` | تعلّم السكربتات نفسها بـ `//# sourceURL=iabjs://...`؛ يصنّف مسجّل الأداء نسب long-animation-frame إلى `iab` بواسطة `IABJS_TSS_PATTERN` (‏`^iabjs://` أو `^https?://connect.facebook.(net\|com)/[locale/]promo.v2.js(\?\|$)`) | `found` |
| إشارة الخصوصية | يضبط `global_privacy_control` القيمة `navigator.globalPrivacyControl` للصفحات في المتصفح؛ أي قيمة يمرّرها native (الحرفي `"true"` موجود في `X/UGF`) وتحت أي إعداد لم يُتتبَّع | `found` (الآلية)، `unknown` (الاختيار) |
| تحصين WebView | سياسة URL في `SecureWebView` (https فقط، مضيف أو نطاق فرعي لـ URL الإطلاق، الوصول إلى الملفات والمحتوى معطَّل) تخص WebView الخاص بـ WhatsApp Flows لا عائلة iab؛ إعدادات WebView الخاصة بأنشطة iab لم تُقرأ هنا | انظر `WA_SERVER_DRIVEN_UI.md`؛ إعدادات iab `unknown` |

---

## 6. سكربتات الملء التلقائي وبيانات الاعتماد

### 6.1 اكتشاف نماذج تسجيل الدخول (`iabjs_detect_login_forms`، ‏17267 B)

| الجانب | السلوك (أُعيد فحص نصوص 2.27.2.2؛ الأساليب الاستدلالية كما قُرئت في 2.26.34.4) | المستوى |
|--------|---------------------------------------------------------------------------|------|
| مفتاح المنصة | يختار `ON_IOS` معالج `ucmLoginFormsLogger`؛ ويختار `ON_ANDROID = !ON_IOS` الجسر الموحَّد `IABAPMJSHandler` | `found` |
| حلقة المسح | `MutationObserver` على `document.body`، خنق 1000 ms (`THROTTLE_MS`)، ويتوقف بعد 30 مسحًا دون تقدّم (`MAX_SCANS_WITHOUT_PROGRESS`) | `found` |
| حقول البريد / اسم المستخدم | `input[type=email]`، ومدخلات نصية / بلا نوع تحوي `name` أو `id` أو `autocomplete` أو `aria-label` أو `placeholder` فيها `email` أو `user` أو `login` (محدِّدات جزء نصي)، و`autocomplete="username"`، و`input[type=tel][autocomplete=username]` | `found` |
| حقول مكافئة لكلمة المرور | `input[type=password]`، و`autocomplete` من `current-password` أو `new-password` أو `one-time-code` | `found` |
| مرشّح الإيجابيات الكاذبة | `isLikelyNewsletterOrSubscription`: صياغة النشرة البريدية / القسيمة / الترويج بدون صياغة تسجيل دخول ترفض الحقل؛ ويُرفض النموذج ذو المدخل الواحد بلا كلمة مرور وبلا سياق تسجيل دخول | `found` |
| زر الإرسال | `isValidLoginSubmitButton`: قائمة محدِّدات (`submit`، `login`، `signin`، `signup`، `register`، `continue`، `next`)، ويُستثنى عند ظهور رموز carousel / سلة / إغلاق modal أو نص متجر؛ الأزرار غير `type=submit` تحتاج صياغة تسجيل دخول أو النموذج نفسه للحقل المكتشف | `found` |
| الرؤية | يُرفض الحقل ذو الحجم صفر إن كان هو أو أحد أسلافه (10 مستويات) `display:none` أو `visibility:hidden` | `found` |
| iframe الخاص بـ Shop Pay | ‏`iframe[id*='shop-pay-login-iframe']` (‏`detectShopPayLoginIframe`، Android فقط) يطلق `login_form_detected` مباشرة | `found` |
| الأحداث | ‏`login_form_field_detected {fieldType: "email_or_userid" \| "password"}`، ‏`login_form_detected {}`، ‏`login_form_field_focused {fieldType}`، ‏`login_submit_button_clicked {}` (عند `submit` للنموذج) | `found` |
| البيانات المرسلة | أنواع الحقول وإشارات الأحداث فقط؛ لا قيم مكتوبة ولا محتوى صفحة | `found` |
| مستهلك native / الواجهة | حُدِّد موقع تسجيل `IABAPMJSHandler` في `IABWebCoreActivity` فقط؛ لم يُتتبَّع ما إذا كانت الأحداث تقود واجهة مدير بيانات اعتماد | `unknown` |

### 6.2 خطّافات الملء التلقائي العامة (`iabjs_autofill_form_detection`، `iabjs_autofill_form_fill`)

| البند | السلوك | المستوى |
|------|-----------|------|
| المستمعون | `focusin` و`focusout` و`click` و`submit` في مرحلة الالتقاط؛ محروسة بـ `window.__autofillListenersAttached` | `found` |
| العناصر المؤهَّلة | `INPUT` و`TEXTAREA` و`SELECT`، والنوع ليس `hidden`/`submit`/`button` | `found` |
| `requestAutoFill` | يُرسَل عند `focusin` / `click` فقط حين يكون الحقل فارغًا: `{selectedAutoCompleteTag, fieldId, eventType}` (‏`fieldId` = id، وإلا name) | `found` |
| `notifyAutofillFocusoutEventV2` | `{fieldId}` | `found` |
| `formSubmitted` | `{}` عند أي إرسال نموذج | `found` |
| الملء | ‏`autofill_form_fill`: يضبط `value` لأول تطابق `[autocomplete*="<k>"]` ويطلق `input` و`change` | `found` |
| معالجة native | نصوص `requestAutoFill` / `formSubmitted` في `X/TRh` و`X/Tkf` و`X/UIe`؛ السلوك لم يُتتبَّع؛ في 2.26.34.4 ظهر `requestAutoFill` في `L2M` / `C46100Kyw` | `found` (النصوص)، المعالجة `unknown` |

### 6.3 حقول الدفع (`iabjs_autofill_payment_detection`، ‏2328 B، جديد في 2.26.49.6)

| البند | السلوك | المستوى |
|------|-----------|------|
| الوسوم | `cc-csc` و`cc-exp-month` و`cc-exp-year` و`cc-exp` و`cc-name` و`cc-number`، تُصنَّف بواسطة رمز `autocomplete` صريح (أي رمز `cc-*`، ويُتجاهل `on`/`off`) أو بتعبير نمطي على `name` + `id` + `placeholder` + `aria-label` | `found` |
| المدخلات المؤهَّلة | ‏`INPUT` بنوع `text` أو `tel` أو `number` أو فارغ؛ أو `SELECT` | `found` |
| إشارة على مستوى الحقل | ‏`requestAutoFill {selectedAutoCompleteTag: <cc-tag>, fieldId, eventType}` عند `focusin` و`click` | `found` |
| عند الإرسال | ‏`formSubmitted {fields: [{autocomplete: <cc-tag>, value: <field value>}]}` لكل حقل مصنَّف غير فارغ في النموذج المرسَل | `found` |
| النتيجة | تغادر قيم رقم البطاقة وتاريخ الانتهاء وCVC والاسم الصفحةَ نحو كود native عند إرسال نموذج في المتصفح داخل التطبيق. النسخة الأولى التي حملت هذا السلوك غير معروفة (2.26.49.6 لم يُقارَن) | `found` (2.27.2.2)، `unknown` (49.6) |
| استخدام native | إلى أين تذهب `formSubmitted` مع `fields` (تخزين، واجهة، شبكة): لم يُتتبَّع | `unknown` |

### 6.4 السكربتات الأصغر

| السكربت | السلوك | المستوى |
|--------|-----------|------|
| `autofill_language_detect` | لغة الصفحة من `document.documentElement.lang`، ثم `meta[http-equiv=Content-Language]`، ثم `html[lang]`؛ تُرسَل كـ `languageDetermined {languageCode}` عبر معالج iOS أو الجسر الموحَّد | `found` |
| `otp_autofill` | ملء OTP من native إلى الصفحة في أول `input[autocomplete=one-time-code]`؛ بلا فحص origin | `found` |

---

## 7. سكربتات القياس عن بُعد

| السكربت | ما يقيسه | الوجهة | المستوى |
|--------|------------------|------|------|
| `navigation_performance_logger_android` (‏21828 B) | توقيت التنقل، وFCP، وLCP (`largestContentfulPaintData`)، وINP/توقيت الأحداث (`event`، `firstEventMessage`)، والمهام الطويلة (`longtask`)، والرسم (`paint`، `paintData`)، وlong-animation-frame (LoAF) مع نسب لكل سكربت (`iab` مقابل `publisher` مقابل `third_party`)، وتوقيت الموارد الفرعية مع تجزئة SHA-256 (`crypto.subtle.digest`)، وعمق التمرير، وعدد النقرات، وpage-show / before-unload | `navigationPerformanceLoggerJavascriptInterface.postMessage(encodedObject)` | `found` (النصوص، 2.27.2.2)؛ تفصيل المقاييس `found` عند 2.26.34.4 |
| `navigation_timing_logger_new` | `FBNavDomContentLoaded` و`FBNavResponseStart` و`FBNavResponseEnd` و`FBNavLoadEventEnd` و`FBNavAmpDetect` و`FBNavStatusCode` | يُرسَل `FBNavDomContentLoaded` فقط (`DCL`، موسوم)؛ والباقي `console.log`، باللاحقة `:<documentId>` | `found` |
| `contentful_paint_logger` | FCP وLCP وINP | تتطلب استدعاءات الجسر الثلاثة `window.webkit`؛ ومسار Android يكتفي بـ `console.log` للقيمتين `FBNavFirstContentfulPaint` / `FBNavLargestContentfulPaint` | `found` |
| `web_vital_reporter` | INP | ‏`console.log("FBNav" + "INP:" + value + ":" + documentId)`، بلا جسر | `found` |

الحَجب في 2.27.2.2 (`found`): يتطلب سكربت الأداء أولًا أن تكون `iface.enableLoafReporting()` و`iface.enableSubresourceLogging()` truthy. الكائن المسجَّل تحت `navigationPerformanceLoggerJavascriptInterface` (‏`X/TIq`) يعيد false ثابتًا لكليهما، فتسجيل LoAF وتجزئة الموارد الفرعية معطَّلان ساكنًا على مسار التسجيل هذا. تطبيقات أخرى للواجهة، وما إذا كان الحَجب موجودًا في 2.26.49.6، غير معروفة. لم يُقرأ ما إذا كانت أي كتلة مقاييس أخرى (توقيت التنقل، التمرير، عدد النقرات) محجوبة.

يقرأ `detect_login_forms` وسكربتات الملء التلقائي حالة DOM؛ وتقرأ سكربتات القياس عن بُعد مدخلات `performance` / `PerformanceObserver`. أن السكربتات لا تحوي نداء `fetch` أو `XMLHttpRequest` أو `sendBeacon` أو WebSocket خاصًا بها لم يُبحث عنه بـ grep في 2.27.2.2 (`unknown`، البند المفتوح 14).

---

## 8. سكربتات بلا جسم

يُنتج smali في 2.27.2.2 ما مجموعه 35 نص `sourceURL=iabjs://<name>` متمايزًا؛ 16 منها تقابل ملفات خام (`bridge_init` و`register_proxy` و`request_idle_callback` تقابل `iabjs_iabjs_*`)، و19 لا تقابل (`found`، ‏`rg -o` على `smali*`). عدد الـ19 اسمًا بلا جسم أُبلغ عنه أيضًا لـ 2.26.49.6 (research archive، لم يُعاد اشتقاقه).

| مجموعة الأسماء بلا جسم | الأسماء المرئية | المستوى |
|----------------------|---------------|------|
| سكربتات بأسلوب over-the-air | `readability`، `reader mode`، `info hub`، `bookmark`، `AI-agent context`، `form_selector_extraction_ota` (مجموعة `_ota`) | الأسماء `found`؛ الأجسام والتسليم `unknown` |
| المسجِّلات / التسجيل | `session_replay_recorder`، `qr_code_logging` | الأسماء `found`؛ الأجسام `unknown` |
| ترويج | `promo_v2` (يطابقه أيضًا `IABJS_TSS_PATTERN`) | الاسم `found`؛ الجسم `unknown` |

لا يجوز استنتاج سلوك هذه السكربتات من أسمائها. لم يُحسم ما إذا كانت تُنزَّل، أو مضمَّنة في مكان آخر (أصول غير `res/raw`، نصوص dex، خادم) أو شيفرة ميتة. اللاحقة `_ota` تلميح تسمية فقط (`inferred`).

---

## 9. الفروق بين الإصدارات (ملخص)

| الموضوع | 2.26.34.4 | 2.26.49.6 | 2.27.2.2 |
|-------|-----------|-----------|----------|
| عدد السكربتات (استهلاكية / Business) | 11 / 11 | 15 / 10 | 16 / 11 |
| الجسر | nonce، ‏`__call_iabjs_unified_bridge` | + `documentId`، ‏`_tagged` | نفسه، ‏`bridge_init` ‏1349 B |
| سكربتات النسخة الاستهلاكية فقط | لا شيء | 5 سكربتات ملء تلقائي | الخمسة نفسها |
| رفع قيم الدفع | لا شيء | سكربت جديد (سلوك القيم لم يُقارَن) | تُرسَل القيم عند `formSubmitted` |
| حَجب مسجّل الأداء | غير موجود في الملاحظات | unknown | بوابتا `enableLoafReporting` / `enableSubresourceLogging`، ثابتتان false |
| معرّفات أصناف native | `C43125Jkh`، `L34`، `L8J`، ... | `smali_classes11` (‏`X/Lbb`، `MFB`، `Ma9`، `LXe`، `MIF`) | `X/TKL`، `X/Txm`، `X/TRM`، `X/TI0`، `X/TIq`، `X/Rxm`، `X/UGF` |
| Global privacy control | لا شيء | لا شيء | `global_privacy_control` |

الأعمدة الثلاثة كلها `found` عند إصدارها (أدلة research archive لـ 34.4 و49.6؛ ملفات قُرئت لـ 2.27.2.2).

---

## 10. ملاحظات / حدود

- ساكن فقط. لم تُحمَّل أي صفحة متصفح داخل التطبيق، ولم يُرصد أي استدعاء جسر، ولا شيء `tested`. تعني `found` هنا أنه قُرئ في الموارد الخام أو المانيفست أو smali؛ ولا تعني أن السلوك جُرِّب.
- معرّفات الأصناف المشوَّشة (`X/TKL`، `X/Txm`، `X/TRM`، ...) هي معرّفات 2.27.2.2 وتُدوَّر في كل بناء؛ معرّفات 2.26.34.4 و2.26.49.6 تبقى موسومة بإصداراتها.
- أدلة research archive عند 2.26.34.4 (11 نسخة سكربت مخزَّنة تحت `research/2.26.34.4/`) وعند 2.26.49.6 (إعادة تحقق، بلا شجرة محلية) أُعيد استخدامها لا إعادة قراءتها، لكل الأساليب الاستدلالية غير المدرجة كمُعاد فحصها في 2.27.2.2 (أساليب نماذج تسجيل الدخول، قائمة مقاييس الأداء).
- أُعيد فحصه في 2.27.2.2 بقراءة الملفات هنا: جرد الموارد الخام وأحجامها (استهلاكية وBusiness)، ومجموعة ملفات Business مقابل الاستهلاكية، و`bridge_init` و`register_proxy` و`request_idle_callback` و`autofill_*` و`otp_autofill` و`global_privacy_control`، وتصريحات أنشطة المانيفست، وقائمة إصابات `iabjs_unified_bridge` في smali، ووجود نصوص رئيسية في `detect_login_forms` ومسجّل الأداء. تفاصيل smali لـ `X/TKL` و`X/Txm` و`X/TRM` و`X/TIq` و`X/UGF` و`X/W09` تأتي من إعادة تحقق research archive لـ 2.27.2.2 (لم تُعاد قراءتها في هذه الجولة).
- لا يغطي هذا التقرير عميل iOS، ولا WebView الخاص بـ WhatsApp Flows، ولا مكوّنات Bloks ‏`WebView` (هذه في `WA_SERVER_DRIVEN_UI.md`).

البنود المفتوحة (`unknown`):

| # | البند |
|---|------|
| 1 | أين يُستبدل nonce في قالب `%s`، وعمر nonce (لكل صفحة، لكل تنقل، لكل جلسة) |
| 2 | مجموعة origin المسموح بها الممرَّرة إلى `addWebMessageListener` للجسر `iabjs_unified_bridge` (المعروف فقط `{"*"}` لـ `global_privacy_control`) |
| 3 | هل يعمل مستمع الجسر في عالم JS معزول في 2.27.2.2 (عالم `iab_js` المعزول وُجد عند 2.26.41.6) وبالتالي هل تستطيع سكربتات الصفحة قراءة nonce |
| 4 | معالجة native لـ `requestAutoFill` و`formSubmitted` (‏`X/TRh`، `X/Tkf`، `X/UIe`) ولأحداث نموذج تسجيل الدخول من `IABAPMJSHandler`؛ وهل تنتج واجهة مدير بيانات اعتماد أو ملء تلقائي |
| 5 | إلى أين تذهب قيم حقول البطاقة من `autofill_payment_detection` بعد `formSubmitted` |
| 6 | هل أرسل `iabjs_autofill_payment_detection` قيم الحقول في 2.26.49.6 |
| 7 | ما الذي يختار القيمة `"true"` لـ `global_privacy_control` في `X/UGF`، وأي إعداد مستخدم يقودها |
| 8 | هل `X/TIq` هو التطبيق الوحيد لواجهة الأداء، وهل وُجدت بوابة LoAF / الموارد الفرعية في 2.26.49.6 |
| 9 | أجسام وتسليم الأسماء الـ19 من `sourceURL=iabjs://` بلا جسم (القسم 8) |
| 10 | معنى خانات القالب الثلاث لـ `autofill_execute_callback` |
| 11 | إعدادات WebView لأنشطة iab (JavaScript، الوصول إلى الملفات، قائمة سماح URL، `shouldOverrideUrlLoading`، safe-browsing)؛ لم تُقرأ هنا، لذا لا توجد قائمة سماح URL موثَّقة للمتصفح داخل التطبيق |
| 12 | يحوي `X/R3A` و`X/HZA` أيضًا `invalid_nonce`؛ علاقتهما بـ `X/TRM` |
| 13 | ربط iOS native لأسماء `messageHandlers` |
| 14 | هل تحوي السكربتات أي بدائية شبكة خاصة بها (لم يُبحث عنها بـ grep في 2.27.2.2) |

عدد غير المعروف أو غير المتحقَّق منه في هذا التقرير: 14.
