<!-- src-sha1: a7ee1f8f6bfd4694f57a15a87eba4eb39ea11454 -->
# WhatsApp تحليلات WAM — Full RE Report
**الإصدار:** 2.26.41.6 | **التاريخ:** 2026-10-23
**النطاق:** تلميتري WAM ("WhatsApp Metrics") في أندرويد — نموذج الأحداث (معرّفات الأحداث، الحقول، القنوات REGULAR / REALTIME / PRIVATE / channel 3)، خط أنابيب التسجيل في جافا، العينات (sampling) والأوزان لكل حدث، وقت التشغيل الأصلي (native) (`libwhatsapp.so`)، السمات المشتركة، المخازن المؤقتة على القرص، صيغة سلك WAM، الرفع العادي (`w:stats` IQ)، الرفع الخاص (credential IQ + نقل منفصل)، `wam_daily` ومهمة cron اليومية، معرّفات الإحصاءات الخاصة وتدويرها، معالجة الخصوصية، أعلام الميزات، عائلات أحداث بارزة، مقارنة Baileys، ما يبقى غير معروف

---

## 1. ما هو WAM في هذا الإصدار

WAM هو خط أنابيب تلميتري من طرف العميل: تُنشأ أحداث مكتوبة النوع في جافا (أو تُحوَّل من إحصاءات المكالمات الأصلية)، تُعيَّن (sampled)، تُسلَّم لوقت تشغيل أصلي يسلسلها في مخازن ثنائية مخزّنة تحت `files/wam/`، وتُرفع إلى الخادم. إنها تلميتري صادر فقط. لا شيء في بروتوكول الدردشة يعتمد عليه. كل العبارات هي تحليل ثابت للـ APK المُفكَّك (`versionCode 264100600`) بالإضافة إلى سلاسل نصية أصلية من `libwhatsapp.so` وتخطيط ملفات المخازن المؤقتة الموجودة في دليل بيانات تطبيق لهذا الإصدار. المستويات: **found** = قُرئت في الكود أو في ملف مخزن مؤقت، **inferred** = مُستنتج، **unknown** = لا يمكن حله بالتحليل الثابت. الأسماء المُشوَّشة (obfuscated) خاصة بكل إصدار وأُعيد حلّها من سلاسل نصية ثابتة في 2.26.41.6 (سلاسل السجل، أسماء أحداث `wam_*`، قيم سمات IQ).

| الكيان | الاسم في 2.26.41.6 | الدور |
|--------|----------------|------|
| صنف الحدث الأساسي | `C0Fc` | `code`, `samplingRate`, `bufferChannel`, `psId`؛ `getFieldsMap()` مجرّد (معرّفات رقمية)، `getFieldsMapForFalco()` (أسماء)، `getEventNameForFalco()`, `validate()` |
| ثلاثية العينات | `C036300x` | مستويات الأوزان؛ `A00` هو الوزن الذي يستخدمه المُعيِّن (sampler) |
| محلّل العينات | `C0Fg` + `C06580Fh` | تجاوز وزن لكل حدث من تفضيلات `field-stats-events-sampling` |
| المسجّل (واجهة وقت تشغيل WAM) | `C06650Fo` (`InterfaceC06640Fn`)؛ `C40098Hdb` يوجّهه كما يوجّه مسجّل Falco في جافا `C40099Hdc` | `CNW` نشر، `CNI` نشر مع عينات، `CXW` تفريغ (flush)، `CUj` إعادة ضبط، `CXZ` تفريغ وانتظار (2500 ms)؛ التهيئة في `RunnableC29323CoA` الحالة 33 |
| جسر JNI | `com.whatsapp.wamsys.JniBridge` | `jvidispatch*` من جافا إلى الأصلي، `jnidispatch*` من الأصلي إلى جافا |
| السمات المشتركة | `C06590Fi` (`CYl(value, attrId, channel)`), التهيئة في `RunnableC29340CoR` الحالة 0 | سمات عامة لكل قناة |
| معالج خصائص AB | `C28894Cgv` | يحلل `<props>` بما فيها `event_code` / `sampling_weight` |
| الحدث اليومي | `C0Fp` (`wam_daily`, id 1158) | حالة الجهاز والتطبيق |
| مهمة cron اليومية | `C28643Ccj` (`WamDailyEventDailyCron`), منبّه في `BEL` (`DailyCronAction`) | يبني وينشر `C0Fp` |
| حدث المكالمة | `com.whatsapp.fieldstats.events.WamCall` (id 462) | يُنشأ من إحصاءات المكالمات الأصلية، يُنشر عبر `C24895Anr` |
| وقت التشغيل الأصلي | `libwhatsapp.so` (`WAMRuntime`, `WAMBufferStore`, `WAMTransportRegular`, `WAMTransportPrivate`, `WAMPSIDProfile`) | المخازن المؤقتة، المعرّفات، الرفع |

### 1.1 تحديث 2.27.2.2 (2026-12-31، إعادة تحقق جزئية)

يبقى الترويس عند 2.26.41.6: فقط الادعاءات المذكورة هنا أُعيد فحصها مقابل شجرة apktool الخاصة بـ 2.27.2.2 (consumer، versionCode 270200200) وكذلك research archive (`Protocols/wam-analytics`, `Protocols/wam-daily`, "2.27.2.2 re-verification")؛ كل ما عداها لا يزال قراءة 2.26.41.6 ولا يحمل أي ادعاء خاص بـ 2.27.2.2. ثابت (static) فقط، لا شيء مُختبَر مباشرة. تدوّرت المعرّفات المُشوَّشة مرة أخرى؛ مقابض 2.27.2.2، كلٌّ منها أُعيد حلّه بسلسلة نصية أو بالسلوك (found):

| الدور | 2.26.41.6 | 2.27.2.2 | طريقة الحل |
|------|-----------|----------|-------------|
| الصنف الأساسي للحدث | `C0Fc` | `X/0Ef` | `getEventNameForFalco` / `getFieldsMap` / `getFieldsMapForFalco` / `getFieldsMapForLogging` المجرّدة، `DEFAULT_SAMPLING_RATE` |
| صف العينات (tuple) | `C036300x` | `X/00Y` | المُنشئ `(a,b,c,flag)` يفوّض إلى `(a,b,b,c,flag)`، الحقول `A02,A01,A00,A03`؛ `A00 = b` لا يزال وزن المُعيِّن؛ `DEFAULT_SAMPLING_RATE` لا يزال `(1,20,20)` |
| محلّل العينات | `C0Fg` + `C06580Fh` | `X/0Ek` (`A00(00Y,int,bool)`)، سلسلة التفضيلات في `X/0El` | "(sampled with weight " / "(dropped)" في `X/0RI.A02` |
| المسجّل / مسار النشر | `C06650Fo`؛ المهمة `X.1Fc` | `X/0RI`؛ المهمة `X/1P6` | "Unsupported channel type: ", `wam-event/`, اختبار قائمة سماح القناة 3، المزلاج `0RI.A0I` |
| قائمة سماح القناة 3 | `AbstractC38512Gog` | `X/GL3` (`A00` 3 معرّفات، `A01` 5 معرّفات) | نفس الـ 8 معرّفات لأحداث القناة 3 الثمانية |
| ضبط تهيئة وقت التشغيل | `RunnableC29323CoA` الحالة 33 | `X/Of3` | المفاتيح `platform_code` ... `enable_ps_upload_v2`، "WAJContextInitWAMRuntime" |
| السمات المشتركة | `C06590Fi` / `RunnableC29340CoR` | `X/OhJ` (`A01(…, attrId)`) | السمة 17 = `"2.27.2.2"`، 21 = `true`، بوابة 0x315d |
| الحدث اليومي / cron / المنبّه | `C0Fp` / `C28643Ccj` / `BEL` | `X/MpA` / `X/OWS` / `X/Mkp` | id 1158، `WamDailyEventDailyCron`، `com.whatsapp.action.DAILY_CRON` |

دون تغيير في 2.27.2.2 (found): `JniBridge` (30 مُرسِل `jnidispatch*` غير أصلي بأجسام، 49 `native jvidispatch*`)، `WamCall` و`WamJoinableCall` كالصنفين الوحيدين المتبقيين في `fieldstats.events`، دوال `serialize` الفارغة التي ترمي `NullPointerException("serialize")` مقابل واجهة مُغرِّق فارغة (`X/3nl`)، لا `libwamsys.so`. سلاسل `libwhatsapp.so` الأصلية لا تزال موجودة (وجود فقط، لا فرق بايتات ممكن): `WAMBeacon`, `no-enough-storage`, `wamt-o`, "buffer/rotated stream id", `wam-metadata`, `WAMMetadataPSIDProfile`, `WAMMetadataPrivateCredential`, `WAMPSIDProfileRotatePSID`, "invalid rotationInDays", `RTPS`، سلاسل مفاتيح الإحصاءات الخاصة من 2.3 (`default_ps_id`, `id_pre_metrics`, `id_ttl_daily/weekly/monthly/90_days`, `group_exit_experience_id`, `group_safety_check_id`), "beginning upload v2", `WAGAggregation`، وسلاسل بيانات اعتماد privatestats ("renewing", "401, no more endpoints", "Invalid signature received from server").

تغيّر في 2.27.2.2 (التفاصيل في مواضعها): عدد أصناف الأحداث 1008 إلى 1000 (2.2)، مُعبِّئات `wam_daily` 28 إلى 32 (11.2)، مفاتيح تهيئة وقت التشغيل `enable_extra_logging` / `enable_aggregation` / `aggregation_config` لم تعد تُضبط من جافا (4)، مخطط `wam_daily` يبلغ معرّف السلك 380 و96 مفتاح `sg_*` Falco مميزًا (11.4).

ليس WAM، لا تخلط (انظر 17): مسجّل Falco الموازي من طرف جافا (`C40099Hdc`, `FFLogger`)، رافع تقارير الأعطال والسجلات الموسوم بـ `wam-event/<name>`، رموز ACS لمشاريع أخرى، وكلمة `fieldstats` المستخدمة في إحصاءات المكالمات الأصلية (`prepare_wa_call_fieldstats`).

إشارات سلامة العميل التي تنتقل داخل WAM (`is_rooted`, `is_genymotion`, `is_whatsapp_plus_user`, السمتان 6251 و 10255) موصوفة في [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) ويُشار إليها هنا فقط.

---

## 2. نموذج الحدث

### 2.1 صنف الحدث (`C0Fc`)

كل حدث هو صنف مُولَّد؛ المُنشئ هو `super(code, samplingTuple, bufferChannel, psId)`، مثلاً `wam_daily`: `super(1158, new C036300x(1, 1, 1, false), 0, -1)`, `getEventNameForFalco() = "wam_daily"`, `internalFalcoMigrationBatchNumber() = 12`.

| العضو | المعنى | المستوى |
|--------|---------|------|
| `code` | معرّف الحدث الرقمي (1158 لـ `wam_daily`, 460 `wam_login`, 462 `wam_call`, 854 `wam_message_send`) | found |
| `samplingRate` | `C036300x(a, b, c, flag)` تُخزَّن كـ `A02=a, A01=b, A00=b, A03=c`؛ المُعيِّن يستخدم `A00 = b`. القيمة الافتراضية `C0Fc.DEFAULT_SAMPLING_RATE = (1, 20, 20)` | found |
| `bufferChannel` | 0..3، انظر 2.2 | found |
| `psId` | `-1` = غير خاص؛ وإلا فهو تجزئة (hash) مفتاح إحصاءات خاصة، انظر 2.3 | found |
| `getFieldsMap()` / `getFieldsMapForFalco()` | معرّف حقل رقمي إلى قيمة (يُمرَّر إلى الأصلي) / اسم snake_case إلى قيمة | found |
| `validate()` | قائمة المخالفات (قواعد `.nonnull` وما شابه)، انظر 3.2 | found |
| `serialize(C3T8)` | جسم الدالة هو `throw new NullPointerException("serialize")`؛ التسلسل (serialization) أصلي | found |
| `getFieldsMapForLogging()` / `writeFieldsForFalco(...)` / `getHasFalcoFieldWriter()` | أعضاء إضافية في أصناف أحداث 2.27.2.2 (`X/0Ef`, `X/MpA`)؛ وجودها في 2.26.41.6 غير معروف | found (2.27.2.2) |

الحقول تستخدم أنواع جافا المُغلَّفة (`Boolean`, `Integer`, `Long`, `Double`, `String`). التعدادات (enums) والمؤقتات تنتقل كأعداد صحيحة (مُستنتج من دالة ضبط السمة، التي تقبل فقط null / String / Integer / Long / Double / Boolean). لـ `wam_daily` 218 خانة رقمية و 205 خانة مسمّاة (13 خانة رقمية null فقط)، مطابقة لعدد 2.26.35.8 السابق.

### 2.2 القنوات

| `bufferChannel` | الأحداث (مُحلَّلة) | الاسم (التسميات مُستنتجة؛ جافا تستخدم أعدادًا صحيحة عادية) | المستوى |
|-----------------|-----------------|------|------|
| 0 | 824 | REGULAR | found |
| 1 | 8 | REALTIME | found |
| 2 | 168 | PRIVATE (تحتاج معرّف إحصاءات خاصة، انظر 2.3) | found |
| 3 | 8 | إحصاءات خاصة فورية مجهولة، "RTPS" في سلاسل سجل الأصلي (تسمية مُستنتجة) | found / inferred |

الإجمالي المُحلَّل: 1,008 صنف حدث بمعرّفات مميزة (2.26.41.6). (تغيّر في 2.27.2.2: `rg -l getEventNameForFalco smali*` يُعيد 1,000 ملف، 995 منها تُعرِّف الدالة؛ لم يُعاد اشتقاق التقسيم لكل قناة، فتبقى أعداد 824 / 8 / 168 / 8 أعلاه خاصة بـ 2.26.41.6 والفرق 1,008 إلى 1,000 تغيّر في العدد فقط، found لجانب 2.27.2.2.) التخطيط يُمرَّر دون تغيير إلى الأصلي (وسيط القناة في `jvidispatchIIIIIOO` 0..3). أي قيمة أخرى تطرح `IllegalArgumentException("Unsupported channel type")`.

أحداث REALTIME (المعرّفات): 2098 `wam_ui_action_real_time`, 5504 `wam_wefr_client_exposure`, 5278 `wam_android_test_realtime`, 6640 `wam_wefr_group_client_exposure`, 6088 `wam_restore_contacts_realtime_event`, 4290 `wam_wa_fs_chat_transfer`, 2872 `wam_xplatform_migration_export`, 6266 `wam_cac_client_event` (found).

أحداث القناة 3: 5164 `wam_wam_test_anonymous_realtime`, 7312 `wam_mm_signal_undisclosed`, 7352 `wam_mm_signal_realtime`, 6160 `wam_wamo_video_event`, 6158 `wam_wamo_ctwa_1pd_conversion`, 7956 `wam_wamo_promo_pog_impression`, 5712 `wam_wamo_promo_reporting_events`, 7350 `wam_wamo_alv2_link_click` (found). `C06650Fo.A01` يُسقط حدث القناة 3 إلا إذا كان معرّفه موجودًا في مصفوفتين مُحدَّدتين مُبرمجيًا (`AbstractC38512Gog.A00` 3 معرّفات، `A01` 5 معرّفات). هذه الـ 8 معرّفات هي تمامًا أحداث القناة 3 الثمانية، فالتحقق في هذا الإصدار لا يُسقط شيئًا (مُستنتج من مجموعتي المعرّفات). (2.27.2.2: لا يزال صحيحًا، `X/GL3.A00` = 5164, 7312, 7352 و`A01` = 5712, 7956, 6160, 7350, 6158، مُحلَّلة من أصناف الأحداث؛ تلك الأحداث الثمانية لا تزال تحمل القناة 3؛ found.)

### 2.3 معرّفات الإحصاءات الخاصة (`psId`)

| `psId` (int) | سلسلة المفتاح في ملف الملف الشخصي الأصلي | التدوير (أيام) | الأحداث | المستوى |
|--------------|-----------------------------------|-----------------|--------|------|
| `-1` | لا يوجد (غير خاص) | – | 832 (عادي + فوري) | found |
| `0` | `none` (المتغيّر العام للمخزن المؤقت 6005 يحمل السلسلة `none`) | – | 94 (86 خاص + 8 قناة 3) | found؛ ربط "none" مُستنتج |
| `113760892` | `default_ps_id` | أبدًا (`-1`) | 66 | found |
| `56300709` | `id_pre_metrics` | أبدًا (`-1`) | 1 (`wam_ps_app_launch`) | found |
| `248614979` | `id_ttl_daily` | 1 | 4 | found |
| `42196056` / `191000728` | `id_ttl_weekly` / `id_ttl_monthly` | 7 / 30 | 0 | found |
| `37887164` | `id_ttl_90_days` | 90 | 1 (`wam_clock_skew_difference_t`) | found |
| `152546501` | `group_exit_experience_id` | 30 | 4 | found |
| `216763284` | `group_safety_check_id` | 30 | 6 | found |

سلاسل المفاتيح وأيام التدوير قُرئت من ملفات `WAMMetadataPSIDProfile-*` الثمانية (انظر 6.3)، وأعداد الأحداث من أصناف الأحداث. (2.27.2.2: سلاسل المفاتيح الثماني كلها لا تزال موجودة في `libwhatsapp.so`؛ psId 56300709 `wam_ps_app_launch` و37887164 `wam_clock_skew_difference_t` أُعيدت قراءتهما في مُنشئات الأحداث؛ لم تُعاد اشتقاق الأعداد لكل psId. `wam_ps_app_launch` يأخذ الآن عيّنات `(1,200,1000)`، أي وزن 200؛ found.)

### 2.4 الأوزان عبر الكتالوج

وزن المخطط الفعلي `A00` لكل حدث (يُحتفَظ بالحدث بالاحتمال 1/الوزن ويُخزَّن الوزن مع الحدث):

| الوزن | الأحداث | أمثلة نمطية |
|--------|--------|-----------------|
| 1 (دائمًا) | 826 | `wam_daily`, `wam_registration_complete`, `wam_blocking_funnel` |
| 5 / 10 | 6 / 12 | `wam_message_send` (5), `wam_message_context_menu_actions` (10), `wam_ui_action_real_time` (10) |
| 20 | 135 | `wam_message_delete_actions`, `wam_message_high_retry_count`, كل الأحداث على `DEFAULT_SAMPLING_RATE` (81) |
| 100 / 200 | 4 / 2 | `wam_login_stage_reliability` (100) |
| 1000 | 17 | `wam_message_stanza_receive`, `wam_call_stanza_receive`, `wam_status_stanza_receive`, `wam_iq_send`, `wam_push_latency`, `wam_db_perf` |
| 10000 | 4 | `wam_receipt_stanza_receive`, `wam_android_profilo_usage`, `wam_android_message_target_perf`, `wam_notification_highlight_result` |

الوزن ليس مفتاح ميزة: يمكن للخادم تجاوزه لكل حدث (8.2). حدث واحد بوزن ثابت في البناء (build-constant) لم يُصنَّف. (الفئات هي كتالوج 2.26.41.6؛ فحوص عيّنة 2.27.2.2 تتفق: `wam_message_send` 5، `wam_ui_action_real_time` 10، `wam_call_stanza_receive` 1000، `wam_login` على `DEFAULT_SAMPLING_RATE`، `wam_sign_credential` وزن 1؛ found. لم تُعاد إحصاء أحجام الفئات.)

---

## 3. خط أنابيب التسجيل في جافا

### 3.1 مسار النشر

`CNW` = `CNI(event, null, false)`: يحلّ الوزن (8.1)، يشغّل قائمة السماح للقناة 3 (`A01`)، ثم ينفّذ المهمة القابلة للتشغيل `X.1Fc` على مُنفّذ WAM (`C06600Fj.A01`):

| الخطوة | السلوك | المستوى |
|------|-----------|------|
| قفل وقت التشغيل | `C06650Fo.A0K` (`CountDownLatch`) يحجب المُنفّذ حتى تُهيَّأ السمات المشتركة ("wamruntime/initializeCommonAttributes: runtime initialized") | found |
| التحقق | `event.validate()` يعمل للقناتين 0 و1 فقط (ليس لصنف حدث التحقق `C40251kT`). كل مخالفة تصبح حدث `wam_wam_validation_error_event` (id 5560) يحمل معرّف الحدث المخالف، قيمة جلسة عشوائية، وأجزاء القواعد مفصولة بـ `;` | found |
| أنماط المسجّل (`A04`) | `3`: للمعرّفات في مجموعة مُهيَّأة يكتب `traceIdInt` (64 بت عشوائي) في الحدث عبر الانعكاس (reflection)؛ `10`: للأحداث التي تمر عبر `C06630Fm` (دفعة ترحيل Falco 1..16، غير موجودة في قائمة رفض) يكتب `dedupKey` (64 بت عشوائي)؛ `1` / `3`: يُضيف أيضًا نشر حدث Falco (`_test$<name>` / `<name>_shadow`) | found |
| الإرسال | `jvidispatchIIIIIOO(code, weight, psId, channel, ctx, fieldsMap)` بعد التأكد من تحميل المكتبة | found |
| مشغّل رفع السجل | خاصية AB النصية **31314** تحمل `"code:N;code:M"`؛ إذا كان `Random.nextInt(N)==0` للمعرّف المنشور، يُطلب من مُبلّغ الأعطال والسجلات رفع سجلات الجهاز بالوسم `wam-event/<falco name>`. هذا يرفع السجلات، لا مخزن WAM المؤقت | found |

`dedup_key` و `trace_id_int` هما حقلان من مخطط الحدث (موجودان في `wam_login`, `wam_app_launch`, `wam_message_send`)؛ هما عشوائيان لكل حدث ولا يُعدّان معرّفات هوية مستخدم (مُستنتج من المُولِّد).

### 3.2 قواعد التحقق

في `C0Fp` (`wam_daily`) يُسجَّل الحقل `ai_widget_installed` دائمًا كمخالفة لأنه لا يوجد عضو جافا يدعمه (قاعدة `daily .nonnull`)، وكذلك `default_after_read_enabled` عندما يكون عضوه null. النتيجة (مُستنتجة): كل حدث يومي على القناة 0 يُنتج أيضًا أحداث تحقق (id 5560). (2.27.2.2: `X/MpA.validate()` لا يزال يبني مخالفة `.nonnull` الخاصة بـ `ai_widget_installed` دون شرط و`default_after_read_enabled` عند null؛ found.)

### 3.3 مشغّلات التفريغ ودورة الحياة

| المشغّل | الاستدعاء | العملية الأصلية | المستوى |
|---------|------|------------|------|
| معالج الاتصال متصل | `C0A4.BvO` -> `CKt(0)` | `jvidispatchIIO(4, 0, ctx)` | found |
| جاري الاتصال / منقطع | `BvP`, `BvQ` -> `CKt(1)` | `jvidispatchIIO(4, 1, ctx)` | found |
| اكتملت معالجة الرسائل غير المتصلة (`XmppStateManager/offlineProcessComplete`، يمسح أيضًا `C0A2.A07`) | `BvR` -> `CXW(false)` فقط إذا كانت خاصية AB **9654** مفعّلة | `jvidispatchIO(10, ctx)` (تفريغ المخازن المؤقتة النشطة) | found |
| تفريغ صريح | `Bba()` -> `CXW(true)`؛ `CXZ()` يُفرِّغ وينتظر حتى 2500 ms | `jvidispatchIO(10, ctx)` | found |
| نهاية المكالمة | `C24895Anr.A02` ينشر `WamCall`، ثم `Bba()` إذا كانت المكالمة مُعلَّمة أو خاصية AB **16047** مفعّلة | تفريغ | found |
| إعادة التسجيل / إزالة الحساب | `C25100xS` ("RegistrationManager/reregister/rm-me") -> `CUj()` | `jvidispatchIO(12, ctx)` ("wamruntime/resetruntime") | found |

وسيط الحالة 0/1 هو حالة اتصال XMPP المنعكسة إلى النقل الأصلي (سلسلة السجل "wameta/transport/status - %d"). (2.27.2.2: التفريغ عند اكتمال معالجة الرسائل غير المتصلة لا يزال مشروطًا بخاصية AB 9654، `X/0RI.C5L`؛ انتظار `CXZ` لمدة 2500 ms لا يزال `0x9c4` في `X/0RI`؛ found.) معنى 0 = متصل مُستخرَج من خريطة رد النداء، ليس من الكود الأصلي (مُستنتج). حالات `C0A2.A04`: 1 جاري الاتصال، 2 متصل، 3 منقطع، 4 متوقف؛ `A07` صحيحة من الاتصال حتى اكتمال معالجة الرسائل غير المتصلة، لذا `A0N()` تعني "متصل ولا يزال يُستنزف رسائل غير متصلة".

### 3.4 واجهة JNI

| الاتجاه | التوقيع | الغرض | المستوى |
|-----------|-----------|---------|------|
| جافا إلى الأصلي | `jvidispatchIOOOO(0, path, networkSession, ctx, config)` | تهيئة وقت التشغيل (سجل "WAJContextInitWAMRuntime")، انظر 4 | found |
| جافا إلى الأصلي | `jvidispatchIIIIIOO(code, weight, psId, channel, ctx, fields)` | تسجيل حدث | found |
| جافا إلى الأصلي | `jvidispatchIIIOO(0, channel, attrId, String, ctx)` / `jvidispatchIIIO(4, channel, attrId, ctx)` / `jvidispatchIIIIO(1, channel, attrId, bool, ctx)` / `jvidispatchIIIDO` / نسخ int, long | ضبط سمة مشتركة (null, string, boolean, double, integer) | found |
| جافا إلى الأصلي | `jvidispatchIIO(4, state, ctx)` / `jvidispatchIO(10, ctx)` / `jvidispatchIO(12, ctx)` | حالة الاتصال / تفريغ / إعادة ضبط | found |
| جافا إلى الأصلي | `jvidispatchIOOOO(4, ctx, signedCredential, acsPublicKey, configId)` | نتيجة IQ بيانات الاعتماد (الكل null عند الفشل) | found |
| الأصلي إلى جافا | `jnidispatchIO(6, byte[])` | إرسال مخزن مؤقت عادي واحد كـ IQ من نوع `w:stats`، يُعيد 1 عند `result` | found |
| الأصلي إلى جافا | `jnidispatchIO(7, byte[32])` | إرسال طلب بيانات اعتماد `privatestats` | found |

2.27.2.2: `JniBridge` لا يزال يحمل سلاسل `privatestats` / `sign_credential` و`WamJniBridge/upload postponed` / `FieldStatsXmppImpl/error sending fieldstats IQ`؛ أرقام الفتحات أعلاه لم تُعاد قراءتها هناك (تبقى قراءة 2.26.41.6).

---

## 4. تهيئة وقت التشغيل

`RunnableC29323CoA` الحالة 33 (2.27.2.2: `X/Of3`) يبني خريطة ضبط ويستدعي التهيئة الأصلية مرة واحدة. المسار هو `<filesDir>/wam`.

| مفتاح الضبط | خاصية AB | النوع | المعنى المحتمل | المستوى |
|------------|---------|------|----------------|------|
| `platform_code` | – | int `2` | معرّف منصة أندرويد | found |
| `beacon_probability` | **6977** | int | احتمالية حالة "beaconing" الأصلية لكل حدث (`WAMBeacon`) | found؛ المعنى مُستنتج |
| `storage_size` | **9822** (× 1024) | long | سقف تخزين المخزن المؤقت (كيلوبايت إلى بايت)؛ الأصلي يسجّل "no-enough-storage" ويُسقط الأحداث | found؛ الوحدة مُستنتجة |
| `buffer_timeout` | **12399** | int | مؤقت تدوير المخزن المؤقت | found؛ المعنى مُستنتج |
| `throttling_percentage` / `throttling_exempt` | **9457** / **9456** | int / string | تقييد الرفع وقائمة الاستبعاد | found؛ المعنى مُستنتج، الصيغة غير معروفة |
| `enable_extra_logging` | **14310** | bool | تسجيل أصلي مُفصَّل | found (2.26.41.6)؛ **تغيّر في 2.27.2.2: المفتاح لم يعد يُضبط** (السلسلة غائبة عن كل أصناف smali وعن `libwhatsapp.so`؛ found، غياب فقط) |
| `enable_ps_upload_v2` | **15205** | bool (فقط عند التفعيل) | الأصلي "beginning upload v2 logic" على النقل الخاص | found |
| `enable_aggregation` / `aggregation_config` | **11981** / **11982** | bool (فقط عند التفعيل) / string | يفعّل `WAGAggregation` بقواعده | found؛ الصيغة غير معروفة (2.26.41.6)؛ **تغيّر في 2.27.2.2: لم يعد أي من المفتاحين يُضبط من جافا** (لا إصابة سلسلة في smali، لكن `libwhatsapp.so` لا يزال يحتوي سلسلتي المفتاحين و`WAGAggregation`، فالأصلي لا يزال يبحث عن المفتاحين ولا يحصل الآن على قيمة من جافا؛ الافتراضي الأصلي الناتج غير معروف) |

2.27.2.2 (`X/Of3`، found): تحمل الخريطة الآن `platform_code` و`beacon_probability` (6977) و`storage_size` (9822 × 1024) و`buffer_timeout` (12399) و`throttling_percentage` (9457) و`throttling_exempt` (9456) و، فقط عند تفعيل 15205، `enable_ps_upload_v2`؛ المفاتيح والخصائص والمسار `<filesDir>/wam` دون تغيير فيما عدا ذلك. لا تزال 12637 تتحكم بالسمة 15 في `X/OhJ`.

نفس الاستدعاء يستلم كائن `networkSession` منشأ بواسطة `C25810yb`؛ استخدامه من قبل أغلفة HTTP الأصلية مُستنتج. القيم الافتراضية لخصائص AB تُسلَّم من الخادم ولم تُحل.

---

## 5. السمات المشتركة (العامة)

السمات العامة تُكتَب بواسطة `RunnableC29340CoR` الحالة 0 عبر `C06590Fi.CYl(value, attrId, channel)` بالقنوات 0..3. دالة مساعدة تضبط القنوات الأربعة دفعة واحدة؛ دوال أخرى تضبط فقط 0 و1. القنوات الخاصة (2، 3) تحصل بذلك على مجموعة مُخفَّضة.

| معرّف السمة | مصدر القيمة | القنوات | المستوى |
|---------|--------------|----------|------|
| 3 / 5 | MNC / MCC المُحللة من `TelephonyManager.getNetworkOperator()` (5 أو 6 أرقام، GSM فقط) | 0 1 2 3 | found |
| 11 / 1659 / 1657 | كود المنصة `2` / كود المنصة `2` / ثابت `3` | 0 1 2 3 | found |
| 13 / 15 / 17 / 21 | `Build.MODEL-Build.MANUFACTURER` / `Build.VERSION.RELEASE` (يُتخطَّى بخاصية AB **12637**) / إصدار التطبيق `2.26.41.6` (`2.27.2.2` في ذلك البناء، `X/OhJ`) / `true` (علم البيتا مُستنتج؛ مُثبَّت في هذا APK البيتا؛ لا يزال `true` في 2.27.2.2) | 0 1 2 3 | found |
| 287 / 289 / 495 | `Build.MANUFACTURER` / `Build.MODEL` / سلسلة جهاز (لم تُحل) | 0 1 | found |
| 655 / 689 / 2617 | مقاييس ذاكرة وفئة الجهاز (`C38271gj`, `IJJ.A02/1048576`, `C38261gi`) | 0 1 2 3 | found؛ الأسماء مُستنتجة |
| 4473 | مفتاح ضبط AB (`ab_key` من آخر استجابة `<props>`، يُعاد ضبطه مع كل تحديث AB) | 0 1 | found |
| 5029 | معرّفات تعرُّض تجارب AB مفصولة بفواصل (`BxP`)؛ مع خاصية AB **31830** خريطة مدمجة من `ab-props` و `ab-private-abprop` | 0 1؛ موجودة أيضًا في مخزن مؤقت خاص (قناة 2) | found |
| 6251 / 10255 | فحص توقيع التطبيق / علم مُثبِّت Play | 6251: 0 1 2 3؛ 10255: 0 1 | found، انظر [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| 12017, 12027, 14507, 15265, 15611, 23, 707, 7335, 13293, 23043 | قيم متنوعة لحالة التطبيق (12027 قيمة بوليانية من كائن حالة الحساب، 707 `primary_platform_name` فقط عندما تكون 12027 صحيحة، 13293 = خاصية AB **3664**، 15611 ثابت WASafe (انظر [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md))، 7335 `true` بعد تشغيل خطاطف التهيئة) | غالبًا 0 1؛ 13293 الأربعة كلها | found؛ المعاني مُستنتجة أو غير معروفة |
| 47 | وقت الالتزام (commit time)، int32 بالثواني، مُضاف من الأصلي | الكل | found (ملف مخزن مؤقت) |
| 6005 | قيمة معرّف الإحصاءات الخاصة (سلسلة UUID أو `none`)، مُضافة من الأصلي | مخازن مؤقتة خاصة | found (ملف مخزن مؤقت) |
| 2795, 105 / 6833 | مُضاف من الأصلي، مخازن مؤقتة عادية فقط / قيمة من `C21730rv`، القناتان 2 و3 فقط | 0 / 2 3 | found؛ المعاني غير معروفة |

(2.27.2.2: السمات 3 و5 و11 و13 و15 و17 و21 و12027 و707 أُعيدت قراءتها في `X/OhJ`؛ لم يُعاد قراءة بقية الجدول.) لا يوجد رقم هاتف أو JID أو معرّف حساب بين السمات المشتركة التي تكتبها جافا. النقل العادي مرتبط بالحساب عبر الاتصال المُصادَق عليه الذي يُرسَل من خلاله (مُستنتج، انظر 9).

---

## 6. التخزين الأصلي

سلاسل من `libwhatsapp.so` (`WAMBufferStoreImpl`, `WAMPSIDProfileStoreImpl`, `WAMPrivateCredentialStoreImpl`, `WAMMetadataStoreImpl`) وملفات دليل بيانات مُثبَّت من 2.26.41.6 تتوافق.

### 6.1 الدليل `files/wam/`

| الملف | المحتوى | المستوى |
|------|---------|------|
| `wamt-a-<channel>-0-<seq>` | مخزن مؤقت نشط، 65,559 بايت (مُخصَّص مسبقًا، محشو بالأصفار)؛ سلسلة أصلية `wamt-o` تُشير إلى مخازن مؤقتة مُدوَّرة (مُستنتج) | found |
| `wam-metadata` | حاوية `MTD` إصدار 4 بعدادات لكل قناة؛ رقم التسلسل التالي المُخزَّن للقناة 0 يساوي أعلى رقم تسلسل ملف زائد واحد | found؛ التخطيط مُستنتج |
| `WAMMetadataPSIDProfile-<n>-<keyHash>` | ملف شخصي واحد لإحصاءات خاصة لكل تجزئة مفتاح (8 ملفات مرصودة) | found |
| `WAMMetadataPrivateCredential-<n>` | بيانات اعتماد مُخزَّنة للنقل الخاص (`signed_credential`, المفتاح, معرّف الضبط؛ إصدار 2، ~120 بايت) | found؛ التخطيط مُستنتج |

الرقم الثالث في اسم الملف هو معرّف تيار (log "wameta/buffer/rotated stream id: %d, channel: %d, buffer sequenceNumber: %d"؛ دائمًا `0` في العينة)، الأخير هو تسلسل المخزن المؤقت.

### 6.2 تخطيط ملف المخزن المؤقت

```
off  0   "WMT" 03                      container magic, version 3
off  4   u32 LE  used length           = (end of used data) - 31   (checked in 2 files)
off  8   u32 LE  ?                     counter, meaning unknown
off 12   u32 LE  event count           equals the number of event markers decoded
off 16   u32 LE  ?                     close to the used length (+4, +6, +31 in samples)
off 20   u32     ?                     check value (inferred), algorithm unknown
off 24   "WAM" 05                      WAM header: magic + protocol version 5
off 28   u8  0                         flag byte (0 in all samples)
off 29   u16 LE  buffer sequence       equals the number in the file name
off 31   u8  channel                   0 regular, 2 private in samples
off 32   TLV entries                   globals first, then events
```

found لكل بايت مُدرَج له قيمة؛ الحقول المُعلَّمة بـ "?" غير معروفة.

### 6.3 الملف الشخصي للإحصاءات الخاصة

`WAMMetadataPSIDProfile-<n>-<keyHash>` (78 إلى 90 بايت)، التخطيط مقروء من الملفات الثمانية جميعها:

```
u8 version(2) │ i32 LE keyHash │ i32 LE rotationDays │ u8 ? │ float64 LE (timestamp, inferred) │ u32 ? (1) │
u32 keyLen │ u32 uuidLen(36) │ key string (e.g. "id_ttl_daily") │ UUID string
```

أيام التدوير المقروءة من الملفات: -1 (`default_ps_id`, `id_pre_metrics`)، 1، 7، 30، 30، 30، 90 (انظر 2.3). السلاسل الأصلية تسمي العمليات `WAMPSIDProfileRotatePSID`, "psid delegated rotation was not persisted" وفحوصات التلف (`invalid rotationInDays`). الـ UUID هو ما يدخل في المتغيّر العام 6005 للمخازن المؤقتة الخاصة. ما إذا كان التدوير مُحرَّكًا بالوقت المحلي أو بالخادم غير معروف.

---

## 7. صيغة سلك WAM

مؤكَّد على مخازن مؤقتة حقيقية: مُفكِّك مكتوب من مخطط الوسم أدناه حلَّل المتغيّرات العامة والأحداث لمخزنين مؤقتين (عادي وخاص) دون أي بقايا.

### 7.1 ترميز المُدخَلة (entry)

كل مُدخَلة هي `[tag][field id][payload]`.

| الجزء | الترميز | المستوى |
|------|----------|------|
| النصف المنخفض من الوسم (tag low nibble) | الدور: `0` عام، `1` علامة حدث، `2` حقل؛ أو `0x04` الأخير في المجموعة؛ أو `0x08` معرّف الحقل هو `u16 LE` بدلًا من `u8` | found |
| النصف المرتفع من الوسم (tag high nibble) | نوع القيمة: `0x00` null، `0x10` int 0، `0x20` int 1، `0x30` int8، `0x40` int16 LE، `0x50` int32 LE، `0x60` int64 LE، `0x70` float64 LE، `0x80` string (u8 length)، `0x90` string (u16 LE length)، `0xA0` string (u32 LE length) | found لـ int 0/1, int8, int16, int32, string u8 و u16 (الكل مُحلَّل من مخازن مؤقتة)؛ الباقي مُستنتج من المخطط ومن مُرمِّز Baileys |
| الأعداد الصحيحة، السلاسل، ترتيب البايت | أصغر صيغة عدد صحيح (0 و1 يعيشان في الوسم)؛ سلاسل UTF-8؛ ترتيب البايت الصغير (little-endian) في كل مكان (مُرمِّز الـ stanza هو big-endian) | found |

### 7.2 علامة الحدث (event marker)

علامة الحدث هي دور `1` مع معرّف الحدث كمعرّف حقل. قيمتها هي وزن العينة، مُخزَّن بقيمة موجبة في المخازن المؤقتة: الأحداث بوزن مخطط 20 (`wam_secure_file_usage`, `wam_whatsapp_quick_promotion_client_eligibility_waterfall`) تحمل 20، الأحداث بوزن 1 تحمل 1 (found). الحقول تتبع بدور `2` (علم `0x04` الأخير-في-الحقل لم يُفحَص). كتلة عامة (دور `0`) تُكتَب عند تغيُّر السمات، لذا تتكرر المتغيّرات العامة بين الأحداث (وقت الالتزام 47 يُعاد كتابته مرات كثيرة، found).

حمولة IQ تتراوح من 4 إلى 126,976 بايت (9). أنها تساوي المخزن المؤقت من الإزاحة 24 (رأس `WAM` فصاعدًا) ليس مُثبتًا بالكود؛ هذا مُستنتج من التخطيط ومن إرسال Baileys لنفس الرأس (15).

---

## 8. العينات والأوزان لكل حدث

### 8.1 الحل (`C0Fg.A00`، مُبسَّط؛ 2.27.2.2: `X/0Ek.A00`، نفس الشكل)

```
override = prefs(code == 1094 ? "app_launch_event_sampling_weight" : "field-stats-events-sampling"[code], 0)
weight   = override != 0 ? override : schema.A00         // sampler becomes (|w|,|w|,|w|,|w|) for an override
keep     = random.nextInt(sampler.A00) == 0              // 1-in-N; null return = "(dropped)"
```

| العنصر | القيمة | المستوى |
|------|-------|------|
| التجاوزات المحلية | ملف تفضيلات `field-stats-events-sampling` (المفتاح = معرّف الحدث) و `app_launch_event_sampling_weight` (الحدث 1094)؛ الوزن 1 يُحتفَظ به دائمًا | found |
| الحارس الأصلي | "wameta/logger event weight exceeds max, dropped"؛ الحد أصلي | found؛ القيمة غير معروفة |
| العينات لكل مكالمة | `WamCall`: حقل `logSampleRatio` (id 1120) للحدث يقرر الوزن، `new C036300x(i, i)` | found |

### 8.2 التسليم من الخادم (استجابة خصائص AB)

`C28894Cgv.CFS` يعالج نتيجة خصائص AB (عقدة `<props>`). كل طفل `<prop>` هو إما خاصية ضبط أو مُدخَلة عينات حدث:

```
<props ab_key hash refresh refresh_id delta_update>
  <prop config_code config_value config_expo_key/>    -> ab-props
  <prop event_code="854" sampling_weight="5"/>        -> field-stats-events-sampling
</props>
```

(2.27.2.2: سلسلتا التفضيلات `field-stats-events-sampling` و`app_launch_event_sampling_weight` وسلسلتا السمتين `event_code` / `sampling_weight` كلها لا تزال موجودة، الأخيرتان في `X/1o7` و`X/OYK` وغيرهما؛ لم يُعاد حل معالج `<props>` إلى صنف واحد؛ found كسلاسل.)

عندما يكون `hash` غير فارغ، تُمسَح تفضيلات العينات وتُعاد كتابتها من كل أزواج `event_code`/`sampling_weight`؛ المُدخَلة 1094 تكتب أيضًا `app_launch_event_sampling_weight` (وتحذفها عند غيابها). إذن الخادم يتحكم بالأوزان لكل حدث، والأوزان تُرسَل مرة أخرى مع كل حدث حتى يتمكن الخادم من معايرة العدّ (مُستنتج من انتقال الحقل مع الحدث؛ استخدام الخادم غير معروف).

الخادم بذلك يُشكِّل WAM من خلال خصائص AB، أوزان العينات، وبيانات الاعتماد الخاصة؛ لا شيء يُدفَع على IQ الرفع نفسه (الـ IQ يحصل فقط على `result`).

---

## 9. الرفع العادي (`w:stats`)

الأصلي يستدعي `JniBridge.jnidispatchIO(6, bytes)`. جافا تبني وترسل:

```
<iq xmlns="w:stats" to="s.whatsapp.net" type="set" id="..">
  <add t="<unix seconds>">[binary: WAM buffer]</add>
</iq>
```

| العنصر | القيمة | المستوى |
|------|-------|------|
| النقل | تيار الدردشة المُصادَق عليه العادي (`C10140Tq`)، كأي IQ | found |
| `t`, الحدود, المهلة | `t` = ثواني يونكس الحالية (تُضاف فقط في النطاق 1,577,865,600..4,102,473,600)؛ الحمولة مُفحوصة بين 4..126,976 بايت؛ مهلة IQ هي 32,000 ms (انتظار متزامن) | found |
| النجاح | سمة الاستجابة `type == "result"` -> محاسبة `C0VI.A02(len, 32)`، تُعيد 1 | found |
| الفشل | نوع آخر أو مقاطعة -> سجل "FieldStatsXmppImpl/error sending fieldstats IQ"، تُعيد 0 (الأصلي يقرر إعادة المحاولات؛ "_WAMTransportManagerUploadFailedPermanently" موجودة) | found |
| مؤجَّل خلال مكالمة | تُعيد 0 مع سجل "WamJniBridge/upload postponed" إذا كانت مكالمة نشطة، إلا إذا كانت خاصية AB **15507** مفعّلة، أو كانت المكالمة مكالمة جماعية وخاصية AB **468** مفعّلة | found (مسار المُفكِّك، الافتراضي للعلم الجماعي مُفترَض false) |
| مؤجَّل خلال معالجة غير متصلة | تُعيد 0 إذا كانت `C0A2.A0N()` (متصل ورسائل غير متصلة لم تُستنزف بعد) وخاصية AB **9654** مفعّلة؛ مع تعطيل 9654 يُرسَل الـ IQ | found |
| ربط الحساب / الضغط | لا معرّف حساب في الحمولة، الخادم يرى الجلسة المُصادَق عليها؛ لا ضغط على مسار جافا | مُستنتج / found |

(2.27.2.2: `JniBridge` لا يزال يختبر خصائص AB 9654 و15507 و468 في مسار التأجيل؛ found.) نفس الخاصية 9654 تُفعِّل التفريغ عند `offlineProcessComplete` (3.3). معًا: مع تفعيل 9654، الرفع ينتظر حتى تُستنزف قائمة انتظار الرسائل غير المتصلة ويعمل تفريغ في تلك اللحظة (مُستنتج من موضعي الاستدعاء؛ توقيت إعادة المحاولة بعد محاولة مؤجَّلة أصلي وغير معروف).

---

## 10. الرفع الخاص

القنوات الخاصة (2 و3) لا تُرسَل كـ `w:stats`. الـ `WAMTransportPrivate` الأصلي يرفع عبر نقل HTTP منفصل (`WCIHTTPImpl`) ببيانات اعتماد مجهولة. كل ما يلي يأتي من سلاسل سجل أصلية ومعالج بيانات اعتماد جافا.

### 10.1 طلب بيانات الاعتماد

```
<iq xmlns="privatestats" to="s.whatsapp.net" type="get" id="..">
  <sign_credential version="1">
    <blinded_credential>[32 bytes]</blinded_credential>
  </sign_credential>
</iq>
```

| الجزء | التفصيل | المستوى |
|------|--------|------|
| المُرسِل | `JniBridge.jnidispatchIO(7, byte[32])`؛ رمز الخطأ في مُتابع IQ هو 239، المهلة 32,000 ms | found |
| الاستجابة (`KRL.CFS`) | `<sign_credential t=..><signed_credential/><acs_public_key/><config_id/></sign_credential>`؛ مصفوفات البايت الثلاث تُسلَّم إلى الأصلي بـ `jvidispatchIOOOO(4, ctx, ...)`؛ عند الخطأ أو عدم الاستجابة يستلم الأصلي قيم null | found |
| التلميتري | الحدث 2242 `wam_sign_credential` (قناة عادية) بحالة 3 = فشل، 1 = نجاح، والوقت المنقضي | found |
| التحقق والتخزين | سلاسل أصلية "Invalid signature received from server"، "fails validation" (العميل يتحقق من التوقيع)؛ مُخزَّن في `WAMMetadataPrivateCredential-<n>`، يُجدَّد عند 401 ("send failed, renew credentials") | found |
| المخطط | طلب معتم (blinded)، استجابة موقَّعة، مفتاح عام ACS: بيانات اعتماد مجهولة، لذا بيانات الاعتماد لا تربط الرفع الخاص بالحساب | مُستنتج |

مُرسِل عام منفصل `C1N8` يستخدم نفس المساحة الاسمية بـ `<sign_credential version="2">` و `project_name` لمشاريع ACS أخرى (تفضيلات `acs_token_*`)؛ ليس مسار WAM.

### 10.2 الرفع

| العنصر | التفصيل | المستوى |
|------|--------|------|
| نقاط النهاية | سجلات أصلية "url/received"، "fetch_endpoints/custom_endpoints - got endpoints: %d"، "invalid_ps_endpoint, ignoring"؛ لا رابط ثابت في جافا أو `libwhatsapp.so` | found؛ مصدر القائمة غير معروف |
| معالجة الفشل والمؤقت | "try next endpoint"، "have next credentials"، "401, no more endpoints"؛ مؤقت النقل ("timer/started - interval: %.1f seconds") يبدأ عند "connection_ready"، يتوقف عند "connection_unavailable" | found؛ الفاصل غير معروف |
| إحصاءات خاصة فورية | مخازن مؤقتة لكل حدث: "create_buffer/realtime/buffer-created ... event id"، "sendsingleeventimpl/realtime" | found |
| الرؤوس، تأطير الجسم، الضغط | غير مرئية | unknown |

مسجّل Falco `C40099Hdc` بنمط 9 يُسقط الأحداث من القناة 2 أو 3 أو بـ psId من مساره الخاص ويُحصيها كـ `wa:dropped_private_stats` (found)، فالأحداث الخاصة لا تُكرَّر في ذلك المسجّل (مُستنتج).

---

## 11. `wam_daily` والأحداث الدورية

الحدث برقم 1158، اسم Falco `wam_daily`، القناة 0، الوزن 1، 218 حقلًا رقميًا / 205 حقلًا مسمّى. لحقول الروت، المحاكي، الرومات المخصصة، وعميل التعديل (mod-client)، انظر [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md)؛ فقط الآلية مُسجَّلة هنا.

### 11.1 الجدولة (found؛ إعادة قراءة 2.27.2.2: صنف المنبّه `X/Mkp`، خاصية الاهتزاز 5529، الإجراءان `DAILY_CRON` / `DAILY_CATCHUP_CRON` والتفضيل `last_daily_cron` دون تغيير)

| العنصر | التفصيل |
|-------|--------|
| المنبّه | `BEL.A01`: منتصف الليل المحلي التالي + تذبذب عشوائي `nextInt(AB prop 5529)` (الوحدة محوَّلة بـ `C20D.A02`)، الإجراء `com.whatsapp.action.DAILY_CRON` |
| اللحاق (catch-up) | الإجراء `com.whatsapp.action.DAILY_CATCHUP_CRON`، يُعاد المحاولة كل 15 دقيقة بينما "last_daily_cron" ليست من اليوم |
| الحارس | يتخطى بـ "too frequent" إذا كانت المهمة الدورية قد عملت اليوم (تفضيل `last_daily_cron`)؛ يتخطى كل المهام الدورية بينما نقل دردشة قيد التنفيذ؛ المهام التي تحتاج مخزن الرسائل تُتخطى عندما لا يكون جاهزًا |
| المُنفِّذ | يتكرر على مجموعة DI من مهام دورية `InterfaceC29983D2n` (`Bo5`)؛ `C28643Ccj` (الوسم `WamDailyEventDailyCron`) يعمل فقط عندما يكون `anonymousClass091.BS3()` (حالة الحساب، المعنى لم يُحل) صحيحًا |

### 11.2 التعبئة

`C28643Ccj.Bo5` يُنشئ `new C0Fp()`، يستدعي `C4k(C0Fp)` على كل مُعبِّئ في مجموعة DI (28 ملفًا تُعرِّف مُعبِّئ `C4k(C0Fp)` في 2.26.41.6؛ **تغيّر في 2.27.2.2: 32 صنفًا تنفّذ واجهة المُعبِّئ `X/P46` (`CGD(MpA)`)، found**؛ `X/OWS` يستدعي `CGD` على كل منها ثم ينشر الحدث، ويُصدر أيضًا `wam_daily_permission` بخاصيتي AB 25576 / 34207 كما سبق)، ثم `CNW(c0Fp)` بوزن المخطط الافتراضي. مُعبِّئ علم الجهاز هو smali فقط في هذا الإصدار (`smali_classes7/X/Cdt.smali`؛ المُفكِّك يفشل عليه) ويقرأ ويكتب تفضيل `last_daily_event` (2.27.2.2: يُقرأ التفضيل في المُعبِّئ `X/OXo` الذي يضبط أيضًا root / custom-ROM / Plus على الحدث) (ملي ثانية ساعة حائط)، ويُعيِّن `time_delta_since_last_event`. الفرع المُفكَّك يغيّر الدلتا فقط من 0 إلى 1، فلا يُقدَّم أي ادعاء بشأن الوحدة أو الوتيرة لذلك الحقل. `last_daily_event` ليس المُجدوِل (المنبّه في 11.1 هو المُجدوِل).

نفس المهمة الدورية تُصدر حدثًا خاصًا بـ Falco فقط `wam_daily_permission` (مُعيَّن بعينة): حالة إذن جهات الاتصال، إذن المعرض، منح الكاميرا / تسجيل الصوت / الموقع التقريبي والدقيق، إعداد إشعارات نظام التشغيل، أحجام دفتر العناوين، أعداد المحادثات الاختيارية (خاصية AB **25576**) و `profile_photo_is_set` (خاصية AB **34207**)، `os_version` (found).

### 11.3 أحداث دورية أخرى

أحداث أخرى لبدء التطبيق والأحداث الدورية: 1094 `wam_app_launch` (الوزن يمكن تجاوزه بـ `app_launch_event_sampling_weight`)، 3300 `wam_ps_app_launch` (خاص، `id_pre_metrics`)، 3178 `wam_clock_skew_difference_t` (خاص، `id_ttl_90_days`)، عائلة `*_daily` (5798 `wam_reaction_daily`، 3680 `wam_polls_daily_stats`؛ المشغّلات مُستنتجة).

### 11.4 تحديث عدد الحقول وكتلة ترحيل مخزن المفاتيح `sg_*` (جديد في 2.26.45.10 / أُعيد التأكيد في 2.26.47.6، حُدِّث إلى 2.27.2.2، found/unknown)

عدد الحقول 218/205 في §11 هو صنف `C0BR` كما كان في 2.26.35.8. استخراجان لاحقان لنفس صنف الحدث (id 1158، Falco `wam_daily`، عينات `(1,1,1,false)`، قناة 0، psId -1 — كل ذلك دون تغيير) زادا المخطط بشكل كبير:

| إصدار APK | الصنف | حقول السلك (`getFieldsMap()`) | حقول Falco (`getFieldsMapForFalco()`) | معرّفات سلك جديدة مقارنة بالسابق | محذوفة |
| --- | --- | --- | --- | --- | --- |
| 2.26.35.8 | `C0BR` | 218 | 205 | – | – |
| 2.26.45.10 | `LX/0S6;` | 318 | 295 | 100 (264-265, 267-364) | 0 |
| 2.26.47.6 | `LX/0Tk;` (`C06770Tk.java`, الصنف الأساسي `C0EN`) | 319 | 296 | 1 (365) | 0 |
| 2.26.48.10 / 2.26.49.6 | `X/YIT` (الصنف الأساسي `C0EX`) | لم يُعاد اشتقاقه (jadx يلف معظم إضافات السلك في دوال مساعدة) | 308 في 48.10؛ 307 إضافة حرفية في 49.6 (دالة مختلفة، غير قابلة للمقارنة) | 48.10: 9 (370-378)؛ 49.6: 379 (سلك null، مُستنتج) | 0 |
| 2.27.2.2 | `X/MpA` (`smali_classes12`، الصنف الأساسي `X/0Ef`) | لم يُحسب المجموع؛ حروف السلك 264, 265, 267-365, 370-380 (112 معرّفًا في 264-380) | 308 مفتاح نصي في `getFieldsMapForFalco()` | 1 (380، سلك null، بلا اسم Falco) | 0 |

(found لـ 2.27.2.2: مسح smali لـ `X/MpA`، 308 مفتاح `const-string` في `getFieldsMapForFalco()`، حروف معرّفات السلك حتى 380؛ صف 48.10 / 49.6 مأخوذ من ملاحظات `wam-daily` في research archive، لم يُعاد قياسه. الصفوف الأقدم: found — مقارنات مباشرة لمجموعات المعرّفات بين كل زوج من `research/<version>/field-catalog.json`، وفي 2.26.47.6 بحث `linkedHashMap.put(` عبر شجرة jadx الكاملة: 319 إضافة سلك، 296 إضافة Falco)

**معرّفات جديدة مُحلَّلة بوضوح:**

| wam_id | اسم Falco | حقل جافا | النوع | أول ظهور |
| ---: | --- | --- | --- | --- |
| **264** | `in_network_unique_lid_contacts_size` | – | Long | 2.26.45.10 |
| **265** | `magic_cue_whatsapp_enabled` | – | Boolean | 2.26.45.10 |
| **365** | `is_cover_photo_set` | `A0Q` | Boolean | 2.26.47.6 |
| **173** | `show_meta_ai_button_setting` | `A0h` | – | خامد (dormant) منذ 2.26.45.10 (انظر أدناه؛ لا يزال يتيمًا في 2.27.2.2: المعرّف 173 إضافة سلك null واسم Falco إضافة null) |
| **378** | `proximity_score_backfill_state` | `A11` | Integer | 2.26.48.10 (إضافة Falco مشروطة، فقط عندما لا يكون null / 0 / (-1)؛ أُعيد فحص الربط في 2.27.2.2 كـ `0x17a` -> `A11`) |
| **380** | – | – | – | 2.27.2.2: إضافة سلك null عبر دالة مساعدة، بلا نظير Falco (found)؛ المعنى غير معروف. 370-377 إضافات سلك null (48.10) و379 كذلك (مُستنتج في 49.6، أُعيدت قراءته في 2.27.2.2) |

**المعرّفان 267/268 — زوج سلك ميت منفصل، ليس جزءًا من كتلة `sg_*` (found).** اثنان من المعرّفات الجديدة الـ 100 في 2.26.45.10 يقعان بين الزوج "المُحلَّل بوضوح" (264-265) وكتلة `sg_*` (269-364) ولا ينتميان لأي منهما: `wam_id` 267 و268 هما سلك فقط (`falco_name: null`، لا حقل جافا) ويُجمَّعان بأداة كتالوج العقل (research archive) الخاصة في مجموعة غامضة منفصلة من 4 معرّفات/2 أسماء مع معرّفين سابقين غير مُوثَّقين سابقًا **207** و**208** — أسماء Falco مُرشَّحة `webc_contacts_table_size` و `webc_filtered_contacts_size` (اسمان لـ 4 معرّفات، نفس شكل الغموض غير القابل للاختزال مثل فجوة 97-مقابل-92 في كتلة `sg_*`، لكنها مجموعة مميّزة بلا مفتاح مشترك مع نظام ترحيل مخزن المفاتيح الفرعي). تسوية رقم "100 معرّف جديد" في الجدول: 264-265 (2، مُحلَّلة) + 267-268 (2، هذا الزوج الميت) + 269-364 (96، كتلة `sg_*` أدناه) = 100.

**كتلة ترحيل مخزن المفاتيح `sg_*` (المعرّفات 269-364، found):** الـ 96 معرّف سلك جديد المتبقية في 2.26.45.10 هي كتلة تلميتري بادئتها `sg_*` لنظام فرعي لترحيل بيانات اعتماد آمنة/Android Keystore: عدادات وجود/حالة ترحيل لبيانات اعتماد `auth_token`/`package_key`/`request_token`/`sciek` (`sg_<credential>_present_count`, `_migrated_secure_only_count`, `_migrated_with_backup_count`, `_migration_unknown_count`, `_unknown_presence_count`, `_durability_uncertain_count`, `_prepared_unverified_count`, `_legacy_count`)، عدادات فشل عمليات مخزن المفاتيح لكل فترة، عدادات إرسال الترحيل المؤجَّل، ومقاييس صحة مخزون/لقطة `sg_credential_*` (مثل `sg_credential_days_since_progress`, `sg_credential_interval_duration_ms`). كل الـ 96 معرّفًا وكل أسماء Falco الـ 91 الخاصة بـ `sg_*` موجودة فرديًا في المصدر (found؛ الرقم "91" هو عدد 2.26.45.10 / 47.6 — في 2.27.2.2 يعطي مسح بسيط لـ `getFieldsMapForFalco()` في `X/MpA` 96 مفتاح `sg_*` مميزًا، هي نفسها الـ 96 في عدد 48.10، فلا تتكرر فجوة الأسماء الخمسة أدناه بهذه الطريقة؛ found)؛ الكتلة متطابقة بايت-ببايت بين 2.26.45.10 و2.26.47.6، أي دون تغيير عبر تلك الفترة (found). في 2.27.2.2 لا تزال معرّفات السلك 269-364 كلها موجودة (found).

**استثناء المعرّف 173 / `show_meta_ai_button_setting` (found، بالتطابق عبر الإصدارات):** في 2.26.35.8 كان هذا زوجًا نظيفًا (`wam_id 173` <-> حقل جافا `A0h`). من 2.26.45.10 فصاعدًا، أُعيد تعيين `A0h` إلى wam_id 172 (`secret_code_active`)، تاركًا المعرّف 173 والاسم `show_meta_ai_button_setting` كليهما بلا تعبئة (خامدين، غير محذوفين) في نفس منطقة المصدر التي تحتوي كتلة `sg_*` الجديدة — استُعيدا كزوج مؤكَّد بالتطابق عبر الإصدارات بدلًا من أي مرجع داخل الصنف.

**غير محلول: ارتباط المعرّفات/الأسماء 97-مقابل-92 داخل كتلة `sg_*`.** بعد إزالة استثناء المعرّف 173، سلسلة الارتكاز هي **96 معرّف سلك جديد متتالي (269-364، ترتيب التصريح/التخصيص) مقابل 91 اسم Falco جديد من `sg_*` (ترتيب أبجدي صارم)** — فجوة بـ 5 عناصر، أُعيد استخلاصها بشكل مستقل في 2.26.47.6 من تفكيك jadx كامل ونظيف للمشروع (مما يستثني طريقة إعادة التجميع لصنف واحد في 2.26.45.10 كسبب). الترتيبان لا يتشاركان مفتاحًا مشتركًا داخل `LX/0Tk;` أو صنفه الأساسي `C0EN` (مقروء بالكامل في 2.26.47.6: فقط `code`/`samplingRate`/`bufferChannel`/`psId` وأربع دوال خريطة/تسلسل مجرّدة، لا جدول بحث معرّف حقل) — الربط الموضعي (positional zipping) غير سليم منهجيًا هنا. هذا يطابق نمط معرّف سلك ميت موجود مسبقًا في هذا الصنف (المعرّفات 49، 64، وسلسلة من 14 معرّفًا هي كل منها سلك فقط بلا نظير Falco)، فالقراءة الأكثر معقولية هي أن 5 من المعرّفات الـ 96 في نطاق `sg_*` هي سلك فقط — **لكن أي الخمسة غير معروف**، ولا يمكن استخلاصه من هذا الصنف أو صنفه الأساسي وحدهما. حل هذا يحتاج إلى تفكيك أوسع لأي صنف (إن وُجد) يملك بيانات تعريف معرّف الحقل في مكان آخر من التطبيق، أو حمولة سلك `WamDaily` مُسجَّلة مباشرة ومرتبطة بحمولة Falco الخاصة بها لنفس نسخة الحدث — كلاهما خارج نطاق هذا التحليل الثابت لحدث واحد. (2.27.2.2: لا يزال غير محلول؛ `X/MpA` ليس فيه جدول معرّف/اسم والصنف الأساسي `X/0Ef` يحمل فقط حقول البيانات الوصفية الأربعة ودوال الخريطة المجرّدة. أي معرّف سلك يحمل أي اسم `sg_*` يبقى غير معروف، ومع 96 مفتاح `sg_*` مقابل 96 معرّف سلك فإن تخمين "سلك فقط" أعلاه لا يدعمه العدد أيضًا (مُستنتج)؛ unknown.)

إعادة قراءة ربط 2.27.2.2 (found): 60 / 61 / 38 -> `A0V` / `A0W` / `A0X` (`is_rooted`, `is_using_custom_rom`, `is_whatsapp_plus_user`)، 264 -> `A1b`، 265 -> `A0a`، 365 -> `A0Q`، 172 -> `A0i`، 378 -> `A11`؛ كاشف root هو `X/00P.A0H`، كاشف custom-ROM هو `X/00P.A0D`، المُعبِّئ `X/OXo`. العينات `(1,1,1,false)` والقناة 0 وpsId -1 دون تغيير. ترتيب قواعد الكاشف لم يُعاد مقارنته.

الأدلة: `/home/baron/Dokumente/GitHub/Whatsapp/Protocols/wam-daily/info.md`، `research/2.26.35.8/{analysis.md,field-catalog.json}`، `research/2.26.45.10/{notes.md,field-catalog.json}`، `research/2.26.47.6/{notes.md,field-catalog.json}`.

---

## 12. معالجة الخصوصية

| الجانب | النتيجة | المستوى |
|--------|---------|------|
| معرّفات ثابتة في الدفعات | لا JID أو رقم هاتف في السمات المشتركة المكتوبة من جافا؛ `dedup_key` و `trace_id_int` عشوائيان لكل حدث؛ القناة العادية مُصادَق عليها بواسطة التيار الذي تنتقل عبره | found / inferred |
| معرّفات الإحصاءات الخاصة | UUID لكل مفتاح في `WAMMetadataPSIDProfile-*`، المتغيّر العام 6005 في المخازن المؤقتة الخاصة؛ تدوير 1، 7، 30، 90 يومًا أو أبدًا | found |
| بيانات اعتماد مجهولة | رمز معتم (blinded) موقَّع من الخادم للرفع الخاص (10.1) | found؛ عدم قابلية الربط مُستنتج |
| معرّفات مُجزَّأة (hashed) وعادية | حقول معرّفات مُجزَّأة موجودة (`hashed_blocked_conversation_jids`, `hashed_reported_conversation_jids`, `message_key_hash`, `invited_user_hash`؛ دالة التجزئة لم تُتعقَّب)؛ سلاسل من نوع JID موجودة أيضًا (`reported_jid`, `e2e_sender_jid`؛ التجزئة قبل التسجيل لم تُتعقَّب) | found (الأسماء)، unknown |
| إعادة الضبط | إزالة الحساب وإعادة التسجيل تستدعيان إعادة ضبط أصلية (`jvidispatchIO(12)`)؛ إعادة ضبط للملفات الشخصية PSID بواسطتها غير مُثبَتة | found / unknown |
| اختيار عدم المشاركة من المستخدم | لم يُعثَر على إعداد أو سلسلة أو علم يُعطِّل WAM؛ السلسلة الوحيدة الشبيهة بالموافقة في الموارد تتعلق بتشخيصات الدعم. قد يوجد إعداد في مسارات كود لم تُبحَث | unknown |
| تحكم الخادم | أوزان لكل حدث (8.2)، خصائص AB (13)، ضبط `throttling_*` و `beacon_probability` (4)؛ الخوارزميات أصلية | found؛ unknown |

---

## 13. أعلام الميزات (خصائص AB كما قُرئت في مسارات الكود أعلاه)

| الخاصية | النوع | تتحكم في |
|------|------|----------|
| **9654** | bool | التفريغ عند اكتمال المعالجة غير المتصلة (3.3)؛ الرفع المؤجَّل بينما تُستنزف الرسائل غير المتصلة (9) |
| **15507** / **468** / **16047** | bool | الرفع لا يُؤجَّل خلال مكالمة / خلال مكالمة جماعية / تفريغ بعد أحداث المكالمات |
| **6977**, **9822**, **12399**, **9457**, **9456**, **14310**, **15205**, **11981**, **11982** | مختلط | مفاتيح ضبط تهيئة وقت التشغيل (القسم 4)؛ في 2.27.2.2 فقط 6977 و9822 و12399 و9457 و9456 و15205 لا تزال يقرؤها كود التهيئة (`X/Of3`)؛ 14310 و11981 و11982 لم تعد تغذي مفتاح ضبط (found) |
| **31314** | string | معدل مشغّل رفع السجل لكل معرّف حدث بصيغة `"code:N;..."` |
| **5529** | int | تذبذب مهمة cron اليومية |
| **12637** | bool | يتخطى إصدار نظام التشغيل، الصانع، وسمات الشركة المصاحبة (15، 287، 21، 12027، 707) |
| **31830** / **25576** / **34207** | bool | قائمة AB خاصة مدمجة في السمة 5029 / حقول `wam_daily_permission` الاختيارية |
| **34494..34507, 35169, 35170** | – | مصفوفة في `AbstractC38513Goh.A01` (16 معرّفًا، نفس عدد دفعات ترحيل Falco 1..16)؛ الاستخدام مُستنتج |

إعادة فحص 2.27.2.2 (found كثوابت في الأصناف المذكورة): 9654 (`X/0RI`, `JniBridge`)، 15507 و468 (`JniBridge`)، 5529 (`X/Mkp`)، 12637 (`X/OhJ`)، 31830 (`X/MKh`)، 25576 و34207 (`X/OWS`)، 16047 و31314 خصائص AB مسجّلة (`X/09c` يحمل 31314)؛ لم تُحدَّد مواضع قراءتها (تفريغ نهاية المكالمة، مُشغّل رفع السجلات)، والمصفوفة ذات الـ 16 معرّفًا `34494..35170` لم تُعاد فحصها. كل القيم مُعيَّنة من الخادم؛ القيم الافتراضية لم تُحل.

---

## 14. عائلات أحداث بارزة

الأسماء هي أسماء Falco؛ المعرّفات والقنوات من أصناف الأحداث. قوائم الحقول هي الحقول المسمّاة من `getFieldsMapForFalco()`. (2.27.2.2: المعرّفات والقناة والوزن أُعيدت قراءتها في المُنشئات للأحداث 854 و460 و2242 و5504 و2098 و2582 (كلها دون تغيير)؛ قوائم الحقول أدناه هي قراءة 2.26.41.6 ولم تُعاد استخلاصها.)

### 14.1 الرسائل

| الحدث | id | القناة / الوزن | حقول بارزة |
|-------|----|-------------|----------------|
| `wam_message_send` | 854 | 0 / 5 | 89 حقلًا: `message_send_result`, `message_send_t`, `message_type_str`, `e2e_ciphertext_type`, `e2e_ciphertext_version`, `is_pq`, `is_lid`, `retry_count`, `resend_count`, `message_is_forward`, `message_is_fanout`, `message_distribution_type`, `participant_count`, `device_count`, `message_key_hash`, `is_view_once`، حقول الزوال (ephemerality)، التعديل/الإلغاء، حقول البوت والذكاء الاصطناعي الخاص |
| `wam_message_receive` | 450 | 0 / 20 | 58 حقلًا: `message_receive_t0..t2`, `message_queue_time`, `message_is_offline`, `offline_count`, `stanza_process_count`, `padding_bytes_size`, `message_addressing_mode`, `server_addressing_mode`, `session_scope`، حقول الملصقات وبطاقة الاتصال |
| `wam_e2e_message_send` / `_recv` | 476 / 478 | 0 / 20 | `e2e_successful`, `e2e_failure_reason`, `e2e_destination`, `group_encryption_state`, `enc_retry_count`, `pq_receive_gate_state` |
| `wam_e2e_message_decrypt_fail_sender` | 3524 | خاص (ps `none`) | `e2e_sender_jid`, `e2e_failure_reason`, `retry_count` |

### 14.2 المكالمات

`WamCall` (id 462، قناة 0) يُنشأ من إحصاءات أصلية (`ConvertFieldStats`، "can not construct com/whatsapp/fieldstats/events/WamCall") ويحتوي على نحو 1,700 حقل مسمّى (1,716 موضع `put` في خريطة Falco). `WamJoinableCall` هو id 2572. العينات هي `logSampleRatio` (الحقل 1120)، والحدث يُفرَّغ عند نهاية المكالمة (3.3). أحداث مكالمات أخرى: 2582 `wam_call_stanza_receive` (وزن 1000)، 3452 `wam_call_critical_events`، 4568 `wam_call_user_journey`. إشارات المكالمات نفسها في [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md).

### 14.3 تسجيل الدخول والتسجيل

| الحدث | id | الحقول |
|-------|----|--------|
| `wam_login` | 460 | `login_result`, `login_t`, `connection_origin`, `connection_t`, `login_dns_resolver`, `login_ip_source`, `login_port`, `login_resolved_pop`, `login_socket_provider`, `noise_protocol_version`, `retry_count`, `server_error_code`, `passive`, `long_connect`, `network_is_vpn`, `android_keystore_state`, `pending_acks_count`, `unprocessed_message_count` (30 خانة)؛ انظر [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md) |
| `wam_reg_init` / `wam_registration_complete` | 2046 / 1342 | توقيتات التهيئة (`contacts_sync_t`, `groups_init_t`, `total_t`)؛ 30 حقلًا منها `registration_t`, `addressbook_size`, `contacts_permission_authorization_status`, `device_identifier`, `google_account_list_hashed_reg`, `invited_user_hash`, `is_new_jid`، حقول صورة الملف الشخصي والإذن |
| `wam_account_encryption_attestation` | 8164 | الاسم يُشير إلى نتيجة تصديق (attestation) (مُستنتج)؛ انظر [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |

### 14.4 البريد العشوائي، التقرير، الحظر

التدفقات في [WA_REPORTING.md](WA_REPORTING.md) و [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) (`wam_wfacp_ban_action`، id 5028)؛ جانب WAM:

| الحدث | id | القناة | الحقول |
|-------|----|---------|--------|
| `wam_spam_report_perf` | 6310 | 0 | `report_spam_flow`, `report_status`, `report_attempt_count`, `report_duration_ms`, `report_error_code` |
| `wam_report_conversation_context` | 4608 | 0 | `reported_jid`, `spam_flow`, `estimated_num_messages_sent/received`, `is_chat_maybe_suspicious`, `is_in_addressbook`, `first_entry_point`, `num_call_msgs_to_report` |
| `wam_blocking_funnel` / `wam_reporting_funnel` | 4920 / 4924 | 0 | `block_flow_action`, `hashed_blocked_conversation_jids`, `hashed_reported_conversation_jids` |
| `wam_reporting_token_validation_failure` | 5466 | 0 | `reporting_token_validation_failure_reason`, `reporting_token_version`, `is_part_of_group_history` |
| `wam_reporting_token_validation_failure_sender`, `wam_reporting_token_additional_client_validation` | 6094, 6702 | 2 (`default_ps_id`) | صيغ من طرف المُرسِل |
| `wam_message_template_blocks` | 3002 | 2 (`default_ps_id`) | أسباب حظر قوالب الأعمال |

### 14.5 التجارب

`wam_wefr_client_exposure` (id 5504، فوري) يسجّل التعرُّض بـ `exposure_key`, `device_exp_id`, `user_lid`, `guest_id`, `is_canonical_ent_present`, `sent_with_daily`. يحمل حقل LID للمستخدم (found؛ استخدام الخادم غير معروف). `wam_ui_action_real_time` (2098، وزن 10) يحمل فقط `chatd_internet_connectivity` و `dedup_key`.

---

## 15. Baileys (`baron-baileys-v2`، بالمقارنة مع مصدرها)

Baileys ترسل مخازن مؤقتة WAM بنفس IQ الذي يستخدمه عميل أندرويد.

| الجانب | Baileys (`src/Socket/socket.js`, `src/WAM/encode.js`) | أندرويد 2.26.41.6 | المستوى |
|--------|--------------------------------------------------------|-------------------|------|
| سطر الرفع | `<iq to=s.whatsapp.net xmlns="w:stats" type="set"><add t=…>buffer</add></iq>` | نفسه | found لكليهما |
| الرأس | `"WAM"`, بايت الإصدار 5، البايت 4 = `1`، تسلسل `u16 BE` عند 5، القناة `0` عند 7 | `"WAM"`, إصدار 5، البايت 4 = `0`، تسلسل `u16 LE` عند 29، القناة عند 31 (في الملف مع حاوية `WMT` أمامه) | found لكليهما |
| ترميز القيمة | `0/1` في الوسم، int8، int16/int32 LE، float64 LE، سلاسل بطول u8/u16 LE/u32 LE، علم معرّف عريض `0x08` | نفس البتات | found لكليهما |
| وزن الحدث | يُكتَب كـ `-weight` | مُخزَّن بقيمة موجبة في ملفات المخزن المؤقت | found لكليهما |
| القنوات، التفريغ | عادية فقط؛ تفريغ كل 30 ثانية وبعد تسجيل الدخول، الإخفاقات تُسجَّل فقط | 0..3؛ تدوير ونقل أصليان | found |

الاختلاف في ترتيب بايت التسلسل وعلامة الوزن ليس خطأ مُثبتًا بهذا التقرير: ملفات أندرويد على القرص لا يلزم أن تساوي البايتات التي يرفعها النقل الأصلي، ومُحلِّل الخادم لم يُرصَد. لا شيء في مسارات كود الدردشة المقروءة هنا ينتظر حالة WAM؛ ما إذا كان الخادم يتفاعل مع رفع مفقود أو غير معتاد غير معروف (19).

---

## 16. حالات الخطأ

| العرض | السبب | الإصلاح / ملاحظة |
|---------|-------|------------|
| حدث مفقود في المخازن المؤقتة | فشل قرعة الوزن (1-من-N)، قائمة سماح القناة 3، سقف التخزين، "weight exceeds max" الأصلي، "have to drop event" | تحقق من الوزن 2.4 وخصائص AB 8.2، 4 |
| الحدث اليومي يُنتج أحداث تحقق | قاعدة `ai_widget_installed` تفشل لكل `wam_daily` (3.2) | متوقَّع في هذا الإصدار |
| "WamJniBridge/upload postponed" | مكالمة نشطة بدون 15507 / 468، أو قائمة انتظار غير متصلة لا تزال تُستنزف مع 9654 | عابر؛ الأصلي يعيد المحاولة (مُستنتج) |
| "FieldStatsXmppImpl/error sending fieldstats IQ" | خطأ IQ، مهلة (32 ثانية) أو مقاطعة | إعادة محاولة أصلية / مسار فشل دائم |
| "Cannot log before WAM runtime is initialized" / "after ... terminated" | ترتيب دورة حياة أصلي | جافا تنتظر على `A0K`؛ الإنهاء حالة أصلية |
| الرفع الخاص يفشل بـ 401 | بيانات اعتماد مرفوضة | التجديد عبر IQ `privatestats` (10.1) |

---

## 17. فروق أساسية

| الزوج | الفرق |
|------|------------|
| WAM مقابل Falco | أحداث WAM تمر عبر وقت التشغيل الأصلي والمخازن المؤقتة؛ مسجّل Falco من جافا (`C40099Hdc`, `FFLogger`) مسار موازٍ يُعيد استخدام نفس أصناف الأحداث باسم Falco. دفعة ترحيل Falco 1..16 هي لكل حدث (`internalFalcoMigrationBatchNumber`) |
| وزن الحدث مقابل علم الميزة | الوزن = عينات 1-من-N ومُضاعِف يُرسَل مع الحدث؛ الأعلام فقط تتحكم بسلوك النقل |
| الرفع العادي مقابل الخاص | العادي = IQ من نوع `w:stats` على تيار الدردشة؛ الخاص = نقل HTTP منفصل ببيانات اعتماد معتمة (blinded) |
| `psId` مقابل المتغيّر العام 6005 | `psId` تجزئة مفتاح ثابتة على صنف الحدث؛ 6005 هو UUID مُتدوِّر يُكتَب من الأصلي في المخازن المؤقتة الخاصة |
| معرّف الحقل مقابل معرّف المتغيّر العام | مساحات الأعداد تتداخل (47 متغيّر عام؛ الحقل 47 لحدث يختلف)؛ دور الوسم يفصل بينهما |
| `wam-event/<name>` مقابل رفع WAM | الأول يرفع سجلات الجهاز عبر مُبلِّغ الأعطال، الثاني يرفع مخازن مقاييس |
| المخزن المؤقت على القرص مقابل حمولة السلك | الملف له حاوية `WMT` وحشو؛ تخطيط حمولة IQ مُستنتج |

---

## 18. التدفق الكامل

```
[App code / native call stats]  new Event(...) / ConvertFieldStats -> WamCall
    ▼
[C06650Fo.CNW / CNI]  weight = override (prefs) or schema A00, keep 1-in-N ; validate (ch 0,1) -> event 5560
    ▼
[WAM executor]  jvidispatchIIIIIOO(code, weight, psId, channel, ctx, fields)
    ▼
[libwhatsapp.so WAMRuntime]  encode TLV (LE), add globals (47 commit time, 6005 psId UUID, common attrs)
    ▼
[files/wam/wamt-a-<channel>-0-<seq>]  "WMT" container + "WAM" 5 header, 64 KiB
    │  rotate (buffer_timeout) / flush (offline-complete with 9654, Bba, call end, CXZ)
    ├── channel 0, 1 ─────────────────────────────┬── channel 2, 3 ───────────────────────────────┐
    ▼                                             ▼                                              
jnidispatchIO(6, bytes)                       jnidispatchIO(7, 32 bytes blinded token)
    │  postponed in calls / offline drain          │  <iq xmlns="privatestats" type="get">
    ▼                                             ▼
<iq xmlns="w:stats" type="set"><add t=..>     [WA server] signed_credential, acs_public_key, config_id
  bytes</add></iq>  on the chat stream              │  stored, renewed on 401
    ▼                                             ▼
[WA server] type="result" -> return 1         HTTP upload, endpoint list source unknown -> [private-stats backend]

[WA server] <props> response: event_code -> sampling_weight, config_code -> AB props  ──►  prefs (8.2)
[DailyCronAction alarm: next local midnight + jitter(5529)] -> C28643Ccj populates C0Fp (wam_daily 1158) -> CNW (same path, channel 0)
```

---

## 19. المجهولات

| السؤال | سبب كونه مجهولًا |
|----------|-------------|
| البايتات الدقيقة لحمولة الرفع مقابل ملف المخزن المؤقت | النقل الأصلي غير مُفكَّك؛ فقط حدود IQ مرصودة |
| الضغط وتأطير رأس الرفع الخاص، مصدر قائمة نقاط النهاية | لا سلسلة ثابتة في جافا أو في السلاسل؛ مسار HTTP الأصلي لم يُتعقَّب |
| فاصل التدوير الأصلي، جدول إعادة المحاولة، حد الوزن الأقصى، قواعد الإسقاط، خوارزمية beaconing | كود أصلي مُجرَّد (stripped)، لا مُفكِّك للمكتبة الكبيرة المستخدمة هنا |
| معنى السمات 495، 6833، 2795، 105 وعدة سمات أعلام؛ حقول `WMT` عند الإزاحات 8، 16، 20؛ حقول `MTD` | المصادر لم تُحل، القيم فقط |
| ما إذا كان أي سلوك للخادم يعتمد على WAM مفقود أو غير معتاد | جانب الخادم |
| تجزئة حقول `*_jid`؛ وجود اختيار عدم مشاركة يواجه المستخدم | لم يُتعقَّب لكل حدث / لم يُعثَر عليه (الغياب ليس دليلًا) |
| توقيت إعادة المحاولة الأصلي، مُشغِّل تدوير PSID (وقت العميل أو تعليمات الخادم)، القيم الافتراضية لخصائص AB | المنطق الأصلي لم يُتعقَّب؛ القيم الافتراضية تأتي من ضبط الخادم |
| مُشغِّل مهام cron اليومية الأخرى غير `wam_daily` | فقط سجل المهام الدورية ومهمة `wam_daily` قُرئا |
| أي wam_id يُطابق أي اسم Falco من `sg_*` لـ 5 من المعرّفات الـ 96 الجديدة لترحيل مخزن المفاتيح (269-364) في `wam_daily`، كما في 2.26.47.6 (§11.4؛ في 2.27.2.2 لا يزال الربط غير معروف، وعدد المعرّفات وعدد الأسماء كلاهما 96) | 96 معرّف سلك مقابل 91 اسم `sg_*`، ترتيبان مستقلان بلا مفتاح مشترك في `LX/0Tk;` أو صنفه الأساسي `C0EN`؛ يحتاج تفكيكًا أوسع أو ربط حمولة سلك مقابل حمولة Falco مباشرة |
| أي من `wam_id` 207، 208، 267، 268 يُطابق `webc_contacts_table_size` مقابل `webc_filtered_contacts_size` في `wam_daily` (§11.4) | 4 معرّفات سلك فقط، اسمان مُرشَّحان فقط من Falco، بلا مفتاح مشترك؛ نفس شكل الغموض غير القابل للاختزال مثل كتلة `sg_*` لكنها مجموعة منفصلة |
</content>
