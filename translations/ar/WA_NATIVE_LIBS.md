<!-- src-sha1: ca808c107723ec53fdbf6e82e50578e293d87000 -->
# WhatsApp مرجع المكتبات الأصلية — Full RE Report
**الإصدار:** 2.27.2.2 | **التاريخ:** 2026-12-31
**النطاق:** كل مكتبة `.so` أصلية يشحنها WhatsApp Android، دورها بعد إعادة الهندسة العكسية، حكم التغيير لكل مكتبة في 2.27.2.2 مقابل 2.26.49.6، نسبة تغطية التفكيك (decompilation)، والمصدر المُعاد بناؤه القابل للتحميل — مولَّد من فهرس `native-libs/` في مستودع البرين (research archive)

---

## 1. نظرة عامة

يشحن WhatsApp Android 2.27.2.2 عدد **89 مكتبة أصلية** (تم فك ضغطها من `libs.so` الخاص بـ `superpack` في النسخة الاستهلاكية)، واحدة لكل `lib<name>.so` مذكورة أدناه. مقارنةً بـ 2.26.49.6 (84 مكتبة): **63 تغيّرت، 20 مطابقة بايتياً، 6 جديدة، 1 أُزيلت** (`found`، مقارنة sha256 من `native-libs/research/2.27.2.2/facts.json`). المصدر: `WA-APK-BETA/2.27.2.2/Libs/` (مستخرجة من superpack). **لا يتم إيداع أي ملفات `.so` ثنائية أصلية في هذا المستودع أو توزيعها هنا** — فهي ملفات مُجمَّعة مملوكة لـ Meta (proprietary) ومُستثناة من git (gitignored) في البرين. ما *هو* قابل للتحميل لكل مكتبة (عبر عمود **التحميل**) هو المادة الخاصة بهذا المشروع نفسه: التحليل المكتوب (`info.md`: صادرات/استيرادات/سلاسل نصية ELF، الغرض المُستنتَج، ملاحظات Deep-RE حيثما وُجدت، وقسم `2.27.2.2 delta`)، وملفات تفريغ السلاسل النصية، وفهارس دوال Ghidra لكل إصدار (`research/<version>/functions.tsv.gz`)، و — حيث بلغت عملية التفكيك (decompilation) تلك المكتبة — مصدر C مُعاد بناؤه/إعادة كتابته وبيانات بحث Ghidra الخام.

حقائق ELF (الحجم، الصادرات، NEEDED، sha256، build-id) هي `found` (مقروءة مباشرة من الملف الثنائي باستخدام `nm`/`readelf`/`strings`). الغرض/الدور `inferred` من الاسم والاعتماديات والصادرات والسلاسل النصية، إلا إذا كانت المكتبة تملك تقرير Deep-RE كامل (مكتبات التشفير/الأمان: `libwhatsapp.so`، `libvoprf-ed25519.so`، `libvoprf-ristretto.so`، `libwasafe.so`، `libwasafedeps.so`، `libcurve25519.so`، `libsodium.so`، جسر ACS JNI، `libtransparency.so`، `libohai.so`). أحكام التغيير في 2.27.2.2 مأخوذة من أقسام `2.27.2.2 delta` لكل مكتبة في البرين: فروقات ELF/`nm`/`strings` هي `found`؛ أما مطابقة الدوال فمبنية على البصمات (الحجم + الدوال المستدعاة + السلاسل النصية)، لذا فإن أعداد المضاف/المحذوف تبالغ في التغيير الفعلي والحكم `inferred` ما لم يُذكر خلاف ذلك. لا شيء هنا تم `tested` في وقت التشغيل؛ كل التحليل ساكن (static).

| العمود | المعنى |
|---|---|
| الحجم | حجم ملف `.so` المُجمَّع بالبايت في 2.27.2.2 (ELF، `found`) |
| الصادرات | عدد الرموز الديناميكية المُعرَّفة في 2.27.2.2 (`found`، `facts.json`) |
| المصدر | مفتوح المصدر من المنبع مقابل مخصص لـ WhatsApp/Meta، حيث تم تحديد ذلك (تصنيف البرين) |
| التغطية (2.26.49.6) | نسبة دوال Ghidra لهذه المكتبة المغطاة بمصدر مُعاد بناؤه أو بفهرس الدوال التافهة الحتمي، **لنسخة 2.26.49.6** (انظر القسم 4). لم يُنقل المصدر المُعاد بناؤه إلى 2.27.2.2 |
| الغرض | دور بسطر واحد، `found` من قسم Deep-RE أو `inferred` من الاسم/الصادرات/السلاسل النصية |
| 2.27.2.2 | حكم التغيير مقابل 2.26.49.6 مع فرق الحجم: مطابقة بايتياً (`identical`، نفس sha256)، إعادة بناء فقط (`rebuild only`)، تغيير طفيف (`minor change`)، تغيير جوهري (`substantial change`)، أو جديدة (`new`) |
| التحميل | ملف `.zip` يحتوي على تقرير هذا المشروع الخاص + فهارس الدوال + المصدر المُعاد بناؤه لتلك المكتبة (ليس الملف الثنائي الأصلي) |

---

## 2. المكتبات

| المكتبة | الحجم | الصادرات | المصدر | التغطية (2.26.49.6) | الغرض | 2.27.2.2 | التحميل |
|---|---:|---:|---|---|---|---|---|
| `libDav1dExo.so` | 332,904 | 39 | **معدَّلة من Meta** — امتداد AV1 لـ ExoPlayer/HeroPlayer حول dav1d (`inferred`). لم تُفكَّك بعمق | 100% (886/886) | امتداد فك ترميز AV1 برمجياً لـ ExoPlayer/HeroPlayer فوق libdav1d (عارض GLES + ASurfaceControl) | إعادة بناء فقط (+2,320 B) | [.zip](/downloads/native-libs/libDav1dExo.so.zip) |
| `libSvtAv1Enc.so` | 1,340,456 | 24 | **مفتوح المصدر من المنبع (Upstream)** — SVT-AV1 v4.3.1 (AOM/Intel/Netflix). لا حاجة لإعادة الهندسة العكسية | 100% (1,773/1,773) | مُرمِّز AV1 من SVT-AV1 v4.3.1 (من المنبع؛ بلا صادرات JNI، يُستخدم عبر natives الخاصة بـ SvtAv1Jni في libwhatsapp) | تغيير طفيف (+2,640 B) | [.zip](/downloads/native-libs/libSvtAv1Enc.so.zip) |
| `libandroidx.graphics.path.so` | 9,952 | 1 | **مفتوح المصدر من المنبع (Upstream)** — AndroidX (OSS). لا حاجة لإعادة الهندسة العكسية | 100% (14/14) | JNI لمُكرِّر Path في AndroidX (مقاطع Path، تحويل conic إلى quad) لإصدارات Android < API 34 | مطابقة بايتياً | [.zip](/downloads/native-libs/libandroidx.graphics.path.so.zip) |
| `libar-bundle2.so` | 2,953,064 | 166 | **إطار عمل/بنية تحتية تابعة لـ Meta تم تحديدها** (ليست منطق بروتوكول WhatsApp مخصصاً). أولوية أقل لإعادة الهندسة العكسية العميقة | 100% (9,166/9,166) | حزمة AR مدمجة عبر SoLoader من Meta (Hermes وIGL وOboe وlibogg ورسم الصوت fba_manager) | تغيير طفيف (+4,208 B) | [.zip](/downloads/native-libs/libar-bundle2.so.zip) |
| `libar-bundle3.so` | 1,796,904 | 799 | **إطار عمل/بنية تحتية تابعة لـ Meta تم تحديدها** (ليست منطق بروتوكول WhatsApp مخصصاً). أولوية أقل لإعادة الهندسة العكسية العميقة | 42% (2,253/5,302) | حزمة AR مدمجة من كود طرف ثالث/بنية تحتية (libyuv وzlib وlibpng وlibwebp وzstd وYoga وfolly وboost وlibevent) | تغيير طفيف (+104,672 B) | [.zip](/downloads/native-libs/libar-bundle3.so.zip) |
| `libar-bundle4.so` | 1,802,176 | 38 | **إطار عمل/بنية تحتية تابعة لـ Meta تم تحديدها** (ليست منطق بروتوكول WhatsApp مخصصاً). أولوية أقل لإعادة الهندسة العكسية العميقة | 16% (968/5,898) | حزمة تأثيرات AR / ARD / التجزئة (segmentation) من Meta | تغيير طفيف (+5,768 B) | [.zip](/downloads/native-libs/libar-bundle4.so.zip) |
| `libar-bundle5.so` | 7,268,392 | 1218 | **إطار عمل/بنية تحتية تابعة لـ Meta تم تحديدها** (ليست منطق بروتوكول WhatsApp مخصصاً). أولوية أقل لإعادة الهندسة العكسية العميقة | 20% (6,556/33,270) | حزمة محرك AR من Meta Spark/Arfx | تغيير جوهري (-2,321,248 B) | [.zip](/downloads/native-libs/libar-bundle5.so.zip) |
| `libar-bundle6.so` | 1,420,120 | 1 | **إطار عمل/بنية تحتية تابعة لـ Meta تم تحديدها** (Facebook cameracore/onecamera/IGL)، وليست منطق بروتوكول WhatsApp. بلا تشفير. أولوية أقل لإعادة الهندسة العكسية العميقة | غير متاح (لا استعادة لـ 2.26.49.6؛ جديدة في 2.27.2.2) | مكدس مدمج لمرشحات IGLU / خط وسائط OneCamera (رسوم مرشحات GPU، IGLU Script، غراء سياق GL) | جديدة | [.zip](/downloads/native-libs/libar-bundle6.so.zip) |
| `libar-bundle7.so` | 1,707,272 | 6 | **إطار عمل/بنية تحتية تابعة لـ Meta تم تحديدها** (ليست منطق بروتوكول WhatsApp). أولوية أقل لإعادة الهندسة العكسية العميقة | غير متاح (لا استعادة لـ 2.26.49.6؛ جديدة في 2.27.2.2) | جزء من محرك Meta Spark AR ("arfx") (صادرات C++ فقط، بلا JNI_OnLoad) | جديدة | [.zip](/downloads/native-libs/libar-bundle7.so.zip) |
| `libarcore_sdk_c.so` | 68,120 | 343 | **مفتوح المصدر من المنبع (Upstream)** — Google ARCore SDK. لا حاجة لإعادة الهندسة العكسية | 100% (373/373) | واجهة C API لـ Google ARCore SDK | مطابقة بايتياً | [.zip](/downloads/native-libs/libarcore_sdk_c.so.zip) |
| `libavif_utils_wa.so` | 166,040 | 1 | **غراء JNI من Meta/WhatsApp** فوق libavif الأصلية (مضمَّنة ثابتاً). بلا تشفير | غير متاح (لا استعادة لـ 2.26.49.6؛ جديدة في 2.27.2.2) | JNI لفك/ترميز صور AVIF الثابتة (يضمّن libavif؛ يفك عبر libdav1d ويرمّز عبر libSvtAv1Enc) | جديدة | [.zip](/downloads/native-libs/libavif_utils_wa.so.zip) |
| `libbloks_gpu_query.so` | 20,672 | 1 | **إطار عمل/بنية تحتية تابعة لـ Meta تم تحديدها** (ليست منطق بروتوكول WhatsApp مخصصاً). أولوية أقل لإعادة الهندسة العكسية العميقة | 100% (43/43) | JNI لاستعلام GPU الخاص بـ Bloks (`inferred` من الاسم؛ JNI_OnLoad فقط) | إعادة بناء فقط (+0 B) | [.zip](/downloads/native-libs/libbloks_gpu_query.so.zip) |
| `libc++_shared.so` | 498,736 | 297 | **مفتوح المصدر من المنبع (Upstream)** — LLVM libc++. لا حاجة لإعادة الهندسة العكسية | 100% (1,234/1,234) | وقت تشغيل C++ المشترك libc++ من LLVM | إعادة بناء فقط (+7,064 B) | [.zip](/downloads/native-libs/libc++_shared.so.zip) |
| `libctsmarttrim-frame-based-native.so` | 263,360 | 1 | **خاصة بـ Meta (مغلقة المصدر)** — غراء محرك القص الذكي CVAT (`inferred`). ليست منطق بروتوكول WhatsApp | 100% (949/949) | قص فيديو ذكي على الجهاز قائم على الإطارات (fbjni hybrid + طبقة ExecuTorch؛ `inferred`) | تغيير طفيف (+1,432 B) | [.zip](/downloads/native-libs/libctsmarttrim-frame-based-native.so.zip) |
| `libcurve25519.so` | 98,008 | 14 | **معاد هندستها عكسياً بالكامل** (مكتبة تشفير/أمان). لا حاجة لمزيد من إعادة الهندسة العكسية | 100% (156/156) | مزوّد Curve25519 قائم بذاته (واجهة curve25519 الخاصة بـ libsignal) | مطابقة بايتياً | [.zip](/downloads/native-libs/libcurve25519.so.zip) |
| `libdav1d.so` | 632,736 | 16 | **مفتوح المصدر من المنبع (Upstream)** — dav1d (VideoLAN AV1). لا حاجة لإعادة الهندسة العكسية | 100% (948/948) | مُفكِّك فيديو AV1 من dav1d (VideoLAN) | تغيير طفيف (+3,688 B) | [.zip](/downloads/native-libs/libdav1d.so.zip) |
| `libdgw-tigon-service.so` | 45,880 | 3 | **إطار عمل تابع لـ Meta تم تحديده** — غراء خدمة Tigon MNS HTTP/QUIC. ليس منطق بروتوكول WhatsApp | غير متاح (لا استعادة لـ 2.26.49.6؛ جديدة في 2.27.2.2) | غراء JNI يبني خدمة شبكة Tigon MNS HTTP/QUIC من Meta ("DGW") انطلاقاً من إعداد Java | جديدة | [.zip](/downloads/native-libs/libdgw-tigon-service.so.zip) |
| `libessential.so` | 261,768 | 12 | **خاصة بـ WhatsApp/Meta (مغلقة المصدر)** — بنية تحتية لتعطل WhatsApp/ANR. أُعيد اشتقاقها من التفكيك (49.6) | 100% (787/787) | JNI لبنية التعطل/ANR في WhatsApp (AbortHooks، كاشف ANR عبر SIGQUIT، Apollo، إصلاحات Fixie) | تغيير طفيف (+2,744 B) | [.zip](/downloads/native-libs/libessential.so.zip) |
| `libexecutorch.so` | 13,473,504 | 22 | **مفتوح المصدر من المنبع (Upstream)** — PyTorch ExecuTorch (OSS). لا حاجة لإعادة الهندسة العكسية | 100% (10,022/10,022) | وقت تشغيل تعلّم آلي على الجهاز من PyTorch ExecuTorch (يستخدمه pyspeech وxplat_psi وtranscription وsmart-trim) | تغيير طفيف (+154,176 B) | [.zip](/downloads/native-libs/libexecutorch.so.zip) |
| `libfb.so` | 38,368 | 11 | **مفتوح المصدر من المنبع (Upstream)** — fbjni base (Meta OSS). لا حاجة لإعادة الهندسة العكسية | 100% (93/93) | أساس fbjni من Meta / دعم وقت تشغيل C++ | إعادة بناء فقط (+824 B) | [.zip](/downloads/native-libs/libfb.so.zip) |
| `libfb_libyuv_jni.so` | 21,696 | 1 | **مفتوح المصدر من المنبع (Upstream)** — libyuv (OSS). لا حاجة لإعادة الهندسة العكسية | 100% (47/47) | JNI لـ libyuv (أداة مساعدة للصور/صيغ البكسل) | مطابقة بايتياً | [.zip](/downloads/native-libs/libfb_libyuv_jni.so.zip) |
| `libfb_sqlite_3540100.so` | 906,032 | 65 | **مفتوح المصدر من المنبع (Upstream)** — SQLite 3.54.1 (Meta `fb_sqlite_<ver>` rebuild). لا حاجة لإعادة الهندسة العكسية | 100% (2,694/2,694) | SQLite 3.54.1 (إعادة بناء fb_sqlite من Meta)؛ خليفة libfb_sqlite_3530200 (3.53.2) | مطابقة بايتياً | [.zip](/downloads/native-libs/libfb_sqlite_3540100.so.zip) |
| `libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so` | 5,824 | 6 | **معاد هندستها عكسياً بالكامل** (مكتبة تشفير/أمان). لا حاجة لمزيد من إعادة الهندسة العكسية | 100% (16/16) | جسر JNI لخدمة ACS (Anonymous Credential Service) من Meta يعرض واجهة VOPRF API | مطابقة بايتياً | [.zip](/downloads/native-libs/libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so.zip) |
| `libfbjni.so` | 66,608 | 68 | **مفتوح المصدر من المنبع (Upstream)** — fbjni (Meta OSS). لا حاجة لإعادة الهندسة العكسية | 100% (213/213) | Meta fbjni (طبقة مساعدة C++/JNI) | تغيير طفيف (-384 B) | [.zip](/downloads/native-libs/libfbjni.so.zip) |
| `libfbjni_kt.so` | 23,872 | 1 | **مفتوح المصدر من المنبع (Upstream)** — fbjni (Meta OSS). لا حاجة لإعادة الهندسة العكسية | 100% (45/45) | دعم Kotlin لـ Meta fbjni | إعادة بناء فقط (+0 B) | [.zip](/downloads/native-libs/libfbjni_kt.so.zip) |
| `libfbsocketthreadlocalscope.so` | 4,440 | 2 | **مفتوح المصدر من المنبع (Upstream)** — Meta OSS. لا حاجة لإعادة الهندسة العكسية | 100% (8/8) | دعم وقت تشغيل Meta fbjni / C++ | مطابقة بايتياً | [.zip](/downloads/native-libs/libfbsocketthreadlocalscope.so.zip) |
| `libfbsofterror.so` | 14,896 | 5 | **مفتوح المصدر من المنبع (Upstream)** — Meta OSS. لا حاجة لإعادة الهندسة العكسية | 100% (29/29) | دعم وقت تشغيل Meta fbjni / C++ | إعادة بناء فقط (-176 B) | [.zip](/downloads/native-libs/libfbsofterror.so.zip) |
| `libfbunwindstack.so` | 330,616 | 19 | **مفتوح المصدر من المنبع (Upstream)** — unwindstack (AOSP). لا حاجة لإعادة الهندسة العكسية | 100% (1,176/1,176) | تفكيك المكدس الأصلي (stack unwinding) (AOSP unwindstack) | إعادة بناء فقط (+1,104 B) | [.zip](/downloads/native-libs/libfbunwindstack.so.zip) |
| `libffsingletonmerged.so` | 2,419,144 | 1 | **إطار عمل تابع لـ Meta تم تحديده** — عناصر singleton مُدمجة، بما فيها طبقة نقل شبكة Tigon. موثّق في info.md | 100% (8,278/8,278) | عناصر singleton مدمجة من Meta: نقل شبكة Tigon، قياس عن بُعد falco/onefabric، غراء SQLite | تغيير طفيف (+39,904 B) | [.zip](/downloads/native-libs/libffsingletonmerged.so.zip) |
| `libflexlayout.so` | 47,496 | 1 | **مفتوح المصدر من المنبع (Upstream)** — Yoga/flexbox (OSS). لا حاجة لإعادة الهندسة العكسية | 100% (107/107) | محرك تخطيط Yoga/flexbox | مطابقة بايتياً | [.zip](/downloads/native-libs/libflexlayout.so.zip) |
| `libforce_dlopen.so` | 8,432 | 3 | **إطار عمل/بنية تحتية تابعة لـ Meta تم تحديدها** (ليست منطق بروتوكول WhatsApp مخصصاً). أولوية أقل لإعادة الهندسة العكسية العميقة | 100% (17/17) | مساعدات android_aware_dlopen (`inferred` من الصادرات) | إعادة بناء فقط (+400 B) | [.zip](/downloads/native-libs/libforce_dlopen.so.zip) |
| `libfortify.so` | 5,168 | 3 | **إطار عمل/بنية تحتية تابعة لـ Meta تم تحديدها** (ليست منطق بروتوكول WhatsApp مخصصاً). أولوية أقل لإعادة الهندسة العكسية العميقة | 100% (13/13) | مكتبة دعم بلا صادرات مطلوبة (NEEDED) من libwhatsapp/librust/libmlock؛ الدور `inferred` من الاسم فقط | مطابقة بايتياً | [.zip](/downloads/native-libs/libfortify.so.zip) |
| `libggml_core_ops_enhanced.so` | 13,224 | 2 | **مفتوح المصدر من المنبع (Upstream)** — GGML (OSS). لا حاجة لإعادة الهندسة العكسية | 100% (9/9) | عمليات موترات (tensor) GGML (نوى تعلّم آلي على الجهاز) | مطابقة بايتياً | [.zip](/downloads/native-libs/libggml_core_ops_enhanced.so.zip) |
| `libggml_core_ops_universal.so` | 13,256 | 2 | **مفتوح المصدر من المنبع (Upstream)** — GGML (OSS). لا حاجة لإعادة الهندسة العكسية | 100% (9/9) | عمليات موترات (tensor) GGML (نوى تعلّم آلي على الجهاز) | مطابقة بايتياً | [.zip](/downloads/native-libs/libggml_core_ops_universal.so.zip) |
| `libgifimage.so` | 38,144 | 1 | **مفتوح المصدر من المنبع (Upstream)** — giflib. لا حاجة لإعادة الهندسة العكسية | 100% (114/114) | JNI لـ giflib (فك ترميز GIF) | إعادة بناء فقط (+688 B) | [.zip](/downloads/native-libs/libgifimage.so.zip) |
| `libglog.so` | 42,912 | 27 | **مفتوح المصدر من المنبع (Upstream)** — Google glog. لا حاجة لإعادة الهندسة العكسية | 100% (110/110) | تسجيل Google glog | إعادة بناء فقط (+896 B) | [.zip](/downloads/native-libs/libglog.so.zip) |
| `libgraphicsengine-arengineservices-whatsappservicehost-native.so` | 1,562,096 | 1 | **إطار عمل/بنية تحتية تابعة لـ Meta تم تحديدها** (ليست منطق بروتوكول WhatsApp مخصصاً). أولوية أقل لإعادة الهندسة العكسية العميقة | 16% (649/3,935) | مضيف خدمات محرك AR من Meta (مطابقة التعابير، النموذج/الإعداد؛ JNI_OnLoad فقط) | تغيير طفيف (-52,704 B) | [.zip](/downloads/native-libs/libgraphicsengine-arengineservices-whatsappservicehost-native.so.zip) |
| `libgraphstorecerealutil.so` | 12,896 | 5 | **إطار عمل/بنية تحتية تابعة لـ Meta تم تحديدها** (ليست منطق بروتوكول WhatsApp مخصصاً). أولوية أقل لإعادة الهندسة العكسية العميقة | 100% (25/25) | أداة تسلسل (serialization) لـ graph-store من Meta (`inferred` من الاسم) | مطابقة بايتياً | [.zip](/downloads/native-libs/libgraphstorecerealutil.so.zip) |
| `libgraphutil.so` | 12,760 | 7 | **إطار عمل/بنية تحتية تابعة لـ Meta تم تحديدها** (ليست منطق بروتوكول WhatsApp مخصصاً). أولوية أقل لإعادة الهندسة العكسية العميقة | 100% (32/32) | أداة graph من Meta (الأصناف EmptyToken/ServiceToken/UpdatingToken/WrappingToken/CompoundToken) | إعادة بناء فقط (+944 B) | [.zip](/downloads/native-libs/libgraphutil.so.zip) |
| `libhiddenapis2.so` | 22,168 | 1 | **إطار عمل/بنية تحتية تابعة لـ Meta تم تحديدها** (ليست منطق بروتوكول WhatsApp مخصصاً). أولوية أقل لإعادة الهندسة العكسية العميقة | 100% (45/45) | مساعد متعلق بـ Hidden-API (`inferred` من الاسم؛ JNI_OnLoad فقط) | إعادة بناء فقط (+704 B) | [.zip](/downloads/native-libs/libhiddenapis2.so.zip) |
| `liblacrimajni.so` | 163,144 | 1 | **إطار عمل/بنية تحتية تابعة لـ Meta تم تحديدها** (ليست منطق بروتوكول WhatsApp مخصصاً). أولوية أقل لإعادة الهندسة العكسية العميقة | 100% (488/488) | Lacrima — تتبّع الأخطاء/القياس عن بُعد من جانب العميل لدى Meta | إعادة بناء فقط (+1,552 B) | [.zip](/downloads/native-libs/liblacrimajni.so.zip) |
| `libmlock.so` | 42,048 | 1 | **إطار عمل/بنية تحتية تابعة لـ Meta تم تحديدها** — قفل صفحات (dextricks) لأداء الإقلاع. بلا تشفير | غير متاح (لا استعادة لـ 2.26.49.6؛ جديدة في 2.27.2.2) | مساعد mlock/readahead لقفل صفحات dex/odex/oat عبر dextricks (أداء الإقلاع) | جديدة | [.zip](/downloads/native-libs/libmlock.so.zip) |
| `libmobileconfig-jni.so` | 869,112 | 1 | **إطار عمل/بنية تحتية تابعة لـ Meta تم تحديدها** (ليست منطق بروتوكول WhatsApp مخصصاً). أولوية أقل لإعادة الهندسة العكسية العميقة | 100% (2,959/2,959) | عميل Meta MobileConfig (AB props / إعدادات مُوجَّهة من الخادم) | تغيير طفيف (+10,648 B) | [.zip](/downloads/native-libs/libmobileconfig-jni.so.zip) |
| `libnative-filters.so` | 20,440 | 1 | **خاصة بـ WhatsApp/Meta (مغلقة المصدر)** (تافهة/trivial). معاد هندستها عكسياً (انظر info.md) | 100% (34/34) | تمويه صندوقي تكراري (box-blur) على Bitmap في Android (JNI) | إعادة بناء فقط (+368 B) | [.zip](/downloads/native-libs/libnative-filters.so.zip) |
| `libnative_utils.so` | 13,208 | 9 | **خاصة بـ WhatsApp/Meta (مغلقة المصدر)** — أدوات مساعدة منخفضة المستوى للملفات/المقابس (sockets). معاد هندستها عكسياً (انظر info.md) | 100% (27/27) | JNI صغير لأدوات الملفات/المقابس في WhatsApp | إعادة بناء فقط (+0 B) | [.zip](/downloads/native-libs/libnative_utils.so.zip) |
| `libohai.so` | 303,496 | 22 | **معاد هندستها عكسياً بالكامل** (مكتبة تشفير/أمان). لا حاجة لمزيد من إعادة الهندسة العكسية | 100% (762/762) | OHAI: Oblivious HTTP (RFC 9458) فوق HPKE (RFC 9180) مع التحقق من شهادة SEV-SNP (Private Processing) | تغيير طفيف (+4,512 B) | [.zip](/downloads/native-libs/libohai.so.zip) |
| `libopus_mlow.so` | 816,536 | 48 | **مفتوح المصدر من المنبع (Upstream)** — Opus codec. لا حاجة لإعادة الهندسة العكسية | 100% (460/460) | Opus مع وضع "mlow" منخفض معدل البت (صوت المكالمات) | تغيير طفيف (+528 B) | [.zip](/downloads/native-libs/libopus_mlow.so.zip) |
| `libpando-client-runtimedefaults-jni.so` | 32,968 | 1 | **إطار عمل/بنية تحتية تابعة لـ Meta تم تحديدها** (ليست منطق بروتوكول WhatsApp مخصصاً). أولوية أقل لإعادة الهندسة العكسية العميقة | 100% (81/81) | JNI للقيم الافتراضية لوقت تشغيل عميل Pando GraphQL | تغيير طفيف (+864 B) | [.zip](/downloads/native-libs/libpando-client-runtimedefaults-jni.so.zip) |
| `libprofilo.so` | 94,976 | 12 | **مفتوح المصدر من المنبع (Upstream)** — Profilo (Meta OSS). لا حاجة لإعادة الهندسة العكسية | 100% (265/265) | تتبّع/تحليل الأداء على الجهاز من Meta Profilo | تغيير طفيف (+1,440 B) | [.zip](/downloads/native-libs/libprofilo.so.zip) |
| `libprofilo_atrace.so` | 66,784 | 2 | **مفتوح المصدر من المنبع (Upstream)** — Profilo (OSS). لا حاجة لإعادة الهندسة العكسية | 100% (160/160) | تتبّع/تحليل الأداء على الجهاز من Meta Profilo | إعادة بناء فقط (+2,096 B) | [.zip](/downloads/native-libs/libprofilo_atrace.so.zip) |
| `libprofilo_counters.so` | 47,136 | 15 | **مفتوح المصدر من المنبع (Upstream)** — Profilo (OSS). لا حاجة لإعادة الهندسة العكسية | 100% (91/91) | تتبّع/تحليل الأداء على الجهاز من Meta Profilo | إعادة بناء فقط (+728 B) | [.zip](/downloads/native-libs/libprofilo_counters.so.zip) |
| `libprofilo_logger.so` | 14,144 | 13 | **مفتوح المصدر من المنبع (Upstream)** — Profilo (OSS). لا حاجة لإعادة الهندسة العكسية | 100% (35/35) | تتبّع/تحليل الأداء على الجهاز من Meta Profilo | إعادة بناء فقط (+440 B) | [.zip](/downloads/native-libs/libprofilo_logger.so.zip) |
| `libprofilo_mmapbuf.so` | 26,664 | 1 | **مفتوح المصدر من المنبع (Upstream)** — Profilo (OSS). لا حاجة لإعادة الهندسة العكسية | 100% (60/60) | تتبّع/تحليل الأداء على الجهاز من Meta Profilo | إعادة بناء فقط (+664 B) | [.zip](/downloads/native-libs/libprofilo_mmapbuf.so.zip) |
| `libprofilo_mmapbuf_buffer.so` | 12,664 | 4 | **مفتوح المصدر من المنبع (Upstream)** — Profilo (OSS). لا حاجة لإعادة الهندسة العكسية | 100% (20/20) | تتبّع/تحليل الأداء على الجهاز من Meta Profilo | مطابقة بايتياً | [.zip](/downloads/native-libs/libprofilo_mmapbuf_buffer.so.zip) |
| `libprofilo_mmapbuf_buffer_jni.so` | 21,048 | 2 | **مفتوح المصدر من المنبع (Upstream)** — Profilo (OSS). لا حاجة لإعادة الهندسة العكسية | 100% (58/58) | تتبّع/تحليل الأداء على الجهاز من Meta Profilo | تغيير طفيف (+552 B) | [.zip](/downloads/native-libs/libprofilo_mmapbuf_buffer_jni.so.zip) |
| `libprofilo_multi_buffer_logger.so` | 12,504 | 4 | **مفتوح المصدر من المنبع (Upstream)** — Profilo (OSS). لا حاجة لإعادة الهندسة العكسية | 100% (29/29) | تتبّع/تحليل الأداء على الجهاز من Meta Profilo | إعادة بناء فقط (+496 B) | [.zip](/downloads/native-libs/libprofilo_multi_buffer_logger.so.zip) |
| `libprofilo_stacktrace.so` | 148,560 | 8 | **مفتوح المصدر من المنبع (Upstream)** — Profilo (OSS). لا حاجة لإعادة الهندسة العكسية | 100% (388/388) | تتبّع/تحليل الأداء على الجهاز من Meta Profilo | تغيير طفيف (+1,544 B) | [.zip](/downloads/native-libs/libprofilo_stacktrace.so.zip) |
| `libprofilo_systemcounters.so` | 49,992 | 1 | **مفتوح المصدر من المنبع (Upstream)** — Profilo (OSS). لا حاجة لإعادة الهندسة العكسية | 100% (113/113) | تتبّع/تحليل الأداء على الجهاز من Meta Profilo | إعادة بناء فقط (+1,096 B) | [.zip](/downloads/native-libs/libprofilo_systemcounters.so.zip) |
| `libprofilo_threadmetadata.so` | 19,168 | 1 | **مفتوح المصدر من المنبع (Upstream)** — Profilo (OSS). لا حاجة لإعادة الهندسة العكسية | 100% (31/31) | تتبّع/تحليل الأداء على الجهاز من Meta Profilo | إعادة بناء فقط (+720 B) | [.zip](/downloads/native-libs/libprofilo_threadmetadata.so.zip) |
| `libpsi.so` | 80,512 | 1 | **خاصة بـ WhatsApp/Meta (مغلقة المصدر)** — غلاف JNI لفهرس الرسائل الدلالي (semantic) على الجهاز. معاد هندستها عكسياً (انظر info.md) | 100% (280/280) | واجهة JNI لفهرس الرسائل الدلالي على الجهاز (libxplat_psi) | إعادة بناء فقط (+344 B) | [.zip](/downloads/native-libs/libpsi.so.zip) |
| `libpyspeech.so` | 570,320 | 67 | **خاصة بـ Meta (مغلقة المصدر)** — وقت تشغيل تعلّم آلي للكلام على الجهاز. معاد هندستها عكسياً (انظر info.md) | 100% (1,630/1,630) | وقت تشغيل نموذج الكلام على الجهاز (Meta xplat/langtech/pyspeech، ExecuTorch) | تغيير طفيف (+2,920 B) | [.zip](/downloads/native-libs/libpyspeech.so.zip) |
| `libqnn_runtime_paths_jni.so` | 10,680 | 1 | **إطار عمل/بنية تحتية تابعة لـ Meta تم تحديدها** (ليست منطق بروتوكول WhatsApp مخصصاً). أولوية أقل لإعادة الهندسة العكسية العميقة | 100% (16/16) | طبقة مسارات وقت تشغيل QNN من Qualcomm (تسريع شبكات عصبية على الجهاز) | مطابقة بايتياً | [.zip](/downloads/native-libs/libqnn_runtime_paths_jni.so.zip) |
| `libqpl.so` | 288,072 | 48 | **إطار عمل/بنية تحتية تابعة لـ Meta تم تحديدها** (ليست منطق بروتوكول WhatsApp مخصصاً). أولوية أقل لإعادة الهندسة العكسية العميقة | 100% (1,075/1,075) | مكتبة تتبّع الأداء QuickPerformanceLogger (QPL) من Meta | تغيير طفيف (+1,456 B) | [.zip](/downloads/native-libs/libqpl.so.zip) |
| `librtvip.so` | 6,888 | 1 | **خاصة بـ Meta (مغلقة المصدر)** — مُرقِّع التحقق من DEX في ART (DexTricks). معاد هندستها عكسياً (انظر info.md) | 100% (9/9) | مُرقِّع التحقق من DEX في ART (DexTricks "RunTime Verification InPainter") | مطابقة بايتياً | [.zip](/downloads/native-libs/librtvip.so.zip) |
| `librust.so` | 6,350,592 | 498 | **خاصة بـ WhatsApp/Meta (مغلقة المصدر)** — Rust cdylib (jni, cxxbridge) مع crates مضمَّنة؛ سلوك التشفير لم يُتحقق منه بالكامل | 100% (26,813/26,819) | Rust cdylib (jni, cxxbridge): محلّلات وسائط، vesta، Shortcake، crates تشفير مضمَّنة | تغيير جوهري (-135,112 B) | [.zip](/downloads/native-libs/librust.so.zip) |
| `libsigmux.so` | 10,040 | 4 | **خاصة بـ WhatsApp/Meta (مغلقة المصدر)** — مُضاعِف معالجات الإشارات (signal-handler) لبنية التعطل/ANR. أُعيد اشتقاقها من التفكيك (49.6) | 100% (22/22) | مُضاعِف معالجات الإشارات (signal-handler) لبنية التعطل/ANR (libessential) | إعادة بناء فقط (+440 B) | [.zip](/downloads/native-libs/libsigmux.so.zip) |
| `libsimplejni.so` | 45,488 | 100 | **إطار عمل/بنية تحتية تابعة لـ Meta تم تحديدها** (ليست منطق بروتوكول WhatsApp مخصصاً). أولوية أقل لإعادة الهندسة العكسية العميقة | 100% (164/164) | طبقة مساعدة Meta SimpleJNI (facebook::simplejni)، تستخدمها أصناف Msys | إعادة بناء فقط (+392 B) | [.zip](/downloads/native-libs/libsimplejni.so.zip) |
| `libsmartglasses-bundle.so` | 1,785,344 | 191 | **خاصة بـ Meta (مغلقة المصدر)** — محرك مكالمات للنظارات الذكية/الأجهزة القابلة للارتداء (Hera). معاد هندستها عكسياً (انظر info.md) | 19% (1,354/7,080) | محرك مكالمات "Hera" من Meta للأجهزة القابلة للارتداء/النظارات الذكية | تغيير طفيف (+9,248 B) | [.zip](/downloads/native-libs/libsmartglasses-bundle.so.zip) |
| `libsodium.so` | 76,712 | 33 | **معاد هندستها عكسياً بالكامل** (مكتبة تشفير/أمان). لا حاجة لمزيد من إعادة الهندسة العكسية | 100% (126/126) | libsodium — الخلفية التشفيرية (backend) المستخدمة من قِبل libvoprf-* | تغيير طفيف (+80 B) | [.zip](/downloads/native-libs/libsodium.so.zip) |
| `libsqlitejni.so` | 46,488 | 1 | **مفتوح المصدر من المنبع (Upstream)** — SQLite JNI. لا حاجة لإعادة الهندسة العكسية | 100% (135/135) | JNI لـ SQLite | مطابقة بايتياً | [.zip](/downloads/native-libs/libsqlitejni.so.zip) |
| `libsqlitevec.so` | 86,320 | 1 | **مفتوح المصدر من المنبع (Upstream)** — sqlite-vec (OSS). لا حاجة لإعادة الهندسة العكسية | 100% (177/177) | امتداد بحث المتجهات sqlite-vec | مطابقة بايتياً | [.zip](/downloads/native-libs/libsqlitevec.so.zip) |
| `libstatic-webp.so` | 29,072 | 1 | **مفتوح المصدر من المنبع (Upstream)** — libwebp. لا حاجة لإعادة الهندسة العكسية | 100% (83/83) | libwebp (فك ترميز WebP ثابت، JNI) | إعادة بناء فقط (+608 B) | [.zip](/downloads/native-libs/libstatic-webp.so.zip) |
| `libtigon-ue-reporter.so` | 16,776 | 1 | **إطار عمل تابع لـ Meta تم تحديده** — قياس عن بُعد (telemetry) لمكدس شبكة Tigon. خفيف؛ موثّق في info.md | 100% (40/40) | مُبلِّغ JNI يمرّر "الأحداث غير المتوقعة" لمكدس شبكة Tigon | إعادة بناء فقط (+184 B) | [.zip](/downloads/native-libs/libtigon-ue-reporter.so.zip) |
| `libtranscription_executorch.so` | 26,040 | 1 | **خاصة بـ WhatsApp/Meta (مغلقة المصدر)** — جسر JNI لتحويل الصوت إلى نص على الجهاز. لم تُفكَّك بعمق | غير متاح (لا استعادة لـ 2.26.49.6؛ جديدة في 2.27.2.2) | جسر JNI بين تحويل الصوت إلى نص على الجهاز ("SraVaani") وlibexecutorch | جديدة | [.zip](/downloads/native-libs/libtranscription_executorch.so.zip) |
| `libtransparency.so` | 50,424 | 1 | **معاد هندستها عكسياً بالكامل** (مكتبة تشفير/أمان). لا حاجة لمزيد من إعادة الهندسة العكسية | 100% (176/176) | مُتحقِّق توقيعات شفافية الكود/الملفات الثنائية (يستخدم libsodium) | إعادة بناء فقط (+704 B) | [.zip](/downloads/native-libs/libtransparency.so.zip) |
| `libunityjni.so` | 233,272 | 9 | **خاصة بـ WhatsApp/Meta (مغلقة المصدر)** — ذكاء اصطناعي متعدد الوسائط (multimodal) باسم "Unity" على الجهاز (ترجمة + تحويل الصوت إلى نص). معاد هندستها عكسياً (انظر info.md) | 100% (619/619) | JNI لذكاء اصطناعي متعدد الوسائط "Unity" على الجهاز (ترجمة + تحويل الصوت إلى نص) | إعادة بناء فقط (+1,424 B) | [.zip](/downloads/native-libs/libunityjni.so.zip) |
| `libvesta_client_jni.so` | 18,320 | 1 | **خاصة بـ WhatsApp/Meta (مغلقة المصدر)** — طبقة JNI رقيقة إلى `librust.so` `vesta_client_*`. أُعيد اشتقاقها من التفكيك (49.6) | 100% (41/41) | طبقة JNI لـ VestaClient تمرّر إلى `vesta_client_*` في librust (تسجيل/دخول مدعوم بـ HSM؛ `inferred`) | إعادة بناء فقط (+0 B) | [.zip](/downloads/native-libs/libvesta_client_jni.so.zip) |
| `libvlc.so` | 5,240 | 2 | **مفتوح المصدر من المنبع (Upstream)** — VLC (OSS). لا حاجة لإعادة الهندسة العكسية | 100% (9/9) | أداة مساعدة صغيرة للوسائط مشتقة من VLC | مطابقة بايتياً | [.zip](/downloads/native-libs/libvlc.so.zip) |
| `libvoprf-ed25519.so` | 17,280 | 1 | **معاد هندستها عكسياً بالكامل** (مكتبة تشفير/أمان). لا حاجة لمزيد من إعادة الهندسة العكسية | 100% (29/29) | VOPRF من ACS لدى Meta عبر Ed25519 (مدعوم بـ libsodium) | إعادة بناء فقط (+0 B) | [.zip](/downloads/native-libs/libvoprf-ed25519.so.zip) |
| `libvoprf-ristretto.so` | 16,632 | 1 | **معاد هندستها عكسياً بالكامل** (مكتبة تشفير/أمان). لا حاجة لمزيد من إعادة الهندسة العكسية | 100% (26/26) | VOPRF من ACS لدى Meta عبر Ristretto255 (مدعوم بـ libsodium) | إعادة بناء فقط (+0 B) | [.zip](/downloads/native-libs/libvoprf-ristretto.so.zip) |
| `libwa_log.so` | 13,984 | 36 | **إطار عمل/بنية تحتية تابعة لـ Meta تم تحديدها** (ليست منطق بروتوكول WhatsApp مخصصاً). أولوية أقل لإعادة الهندسة العكسية العميقة | 100% (70/70) | مَصبّ التسجيل الأصلي لـ WhatsApp (واجهة `wa_log*`) | تغيير طفيف (-1,648 B) | [.zip](/downloads/native-libs/libwa_log.so.zip) |
| `libwasafe.so` | 21,608 | 6 | **معاد هندستها عكسياً بالكامل** (مكتبة تشفير/أمان). لا حاجة لمزيد من إعادة الهندسة العكسية | 100% (15/15) | WASafe — الواجهة الأصلية لرمز النزاهة (integrity-token) WAFFLE | تغيير جوهري (+8,648 B) | [.zip](/downloads/native-libs/libwasafe.so.zip) |
| `libwasafedeps.so` | 15,384 | 8 | **معاد هندستها عكسياً بالكامل** (مكتبة تشفير/أمان). لا حاجة لمزيد من إعادة الهندسة العكسية | 100% (27/27) | اعتماديات تشفير WASafe (صادرات `WASafeDepsCrypto*`) | مطابقة بايتياً | [.zip](/downloads/native-libs/libwasafedeps.so.zip) |
| `libwebpencoder-native.so` | 19,088 | 1 | **مفتوح المصدر من المنبع (Upstream)** — libwebp. لا حاجة لإعادة الهندسة العكسية | 100% (39/39) | JNI لمرمّز libwebp (WebPEncoder) | إعادة بناء فقط (+0 B) | [.zip](/downloads/native-libs/libwebpencoder-native.so.zip) |
| `libwhatsapp.so` | 8,601,656 | 292 | المكتبة الرئيسية **الخاصة بـ WhatsApp (مغلقة المصدر)**. تقرير Deep-RE لأجزاء التشفير/البروتوكول مع إعادة اشتقاق مستهدفة من التفكيك (49.6)؛ لم تُقرأ دالة بدالة | 100% (19,916/19,916) | المكتبة الأصلية الرئيسية لـ WhatsApp: واجهة JNI، مكدس VoIP، natives الخاصة بـ libsignal/ML-KEM، OPAQUE (WES) | تغيير طفيف (-88,976 B) | [.zip](/downloads/native-libs/libwhatsapp.so.zip) |
| `libwhatsappmerged.so` | 7,645,488 | 730 | **إطار عمل/بنية تحتية تابعة لـ Meta تم تحديدها** (ليست منطق بروتوكول WhatsApp مخصصاً). أولوية أقل لإعادة الهندسة العكسية العميقة | 61% (16,397/26,854) | كود أصلي مدمج من Meta/xplat (mbedtls وliboqs ومُتحقِّق شفافية المفاتيح وNoise وغراء pando/mobileconfig) | تغيير جوهري (+258,280 B) | [.zip](/downloads/native-libs/libwhatsappmerged.so.zip) |
| `libwzav1.so` | 1,118,216 | 10 | **خاصة بـ Meta (مغلقة المصدر)** — مُرمِّز فيديو RTC AV1. معاد هندستها عكسياً (انظر info.md) | 100% (642/642) | مُرمِّز فيديو RTC AV1 من Meta (`wz_encoder_*`) | مطابقة بايتياً | [.zip](/downloads/native-libs/libwzav1.so.zip) |
| `libxplat_psi.so` | 189,320 | 28 | **خاصة بـ WhatsApp/Meta (مغلقة المصدر)** — فهرس الرسائل الدلالي على الجهاز لـ GenAI/Meta-AI. معاد هندستها عكسياً (انظر info.md) | 100% (346/346) | فهرس الرسائل الدلالي على الجهاز لـ GenAI / Meta AI (نواة C++ لـ libpsi) | تغيير طفيف (+1,272 B) | [.zip](/downloads/native-libs/libxplat_psi.so.zip) |
| `libyoga.so` | 67,160 | 1 | **مفتوح المصدر من المنبع (Upstream)** — Yoga (Meta OSS). لا حاجة لإعادة الهندسة العكسية | 100% (181/181) | محرك تخطيط Yoga/flexbox (ربط JNI) | تغيير طفيف (+6,272 B) | [.zip](/downloads/native-libs/libyoga.so.zip) |
أُزيلت في 2.27.2.2 (غير موجودة في الجدول أعلاه): انظر القسم 3.5.

---

## 3. تغييرات 2.27.2.2 مقابل 2.26.49.6

### 3.1 ملخص الأحكام

| الحكم | المكتبات | المعنى |
|---|---:|---|
| مطابقة بايتياً (identical) | 20 | نفس sha256 كما في 2.26.49.6؛ كل ما قيل عن 2.26.49.6 ينطبق دون تغيير (`found`) |
| إعادة بناء فقط (rebuild only) | 33 | نفس الصادرات والاستيرادات وNEEDED والسلاسل النصية؛ بايتات مختلفة (build-id، ملاحظة خاصية BTI/PAC، PLT/التخطيط، outlining)؛ لا تغيير وظيفي ظاهر ساكناً (`inferred`) |
| تغيير طفيف (minor change) | 26 | منطق إضافي/معدَّل صغير، أو فرق في الصادرات، أو رفع إصدار مكتبة مضمَّنة؛ نفس الدور |
| تغيير جوهري (substantial change) | 4 | تغيّر منطق متعلق بالأمان أو البروتوكول، أو انتقل محتوى المكتبة |
| جديدة (new) | 6 | غير موجودة في 2.26.49.6 |

اكتسبت كثير من المكتبات المتغيرة `.note.gnu.property` خاصية AArch64 BTI/PAC وأطراف PLT من نوع `bti c` (تغيير في إعداد سلسلة الأدوات/التقوية، `found` في الفروقات لكل مكتبة)؛ وهذا وحده يُحتسب «إعادة بناء فقط».

### 3.2 التغييرات الجوهرية

| المكتبة | ما الذي تغيّر |
|---|---|
| `libar-bundle5.so` | قاعدة الكود أصغر بنحو 24%؛ كود مرشحات الكاميرا/IGLU ومظللات Core Image غادرت هذه الحزمة؛ لم تعد libandroid/libfb/libEGL مطلوبة (NEEDED)؛ الصادرات 293 -> 1,218 |
| `librust.so` | اختفى مُتحقِّق شهادة hatch؛ اكتسبت Shortcake واجهة JNI للمبادِر/PQ-v3 مع ربط AAD واسم مكتبة جديد؛ أُضيفت 3 crates JNI وأُزيلت 11 صادرة عادية (538 -> 498 صادرة) |
| `libwasafe.so` | صارت `WASafeSignalsPrepare` المبتورة (stub) فاحصاً حقيقياً للآلة الافتراضية/المحاكي (خصائص النظام + فحوص الملفات؛ النصوص الصريحة للرموز المفحوصة `unknown`)؛ مفكّكا سلاسل نصية جديدان؛ +8,648 B |
| `libwhatsappmerged.so` | تغيّر ملف Noise PQ الهجين، وتسميات noise-auth الخاصة بـ hatch (v1 -> v2)، ومُتحقِّق SEV وقائمة السماح للشرائح وواجهة JNI؛ +8 صادرات `_Z`؛ معظم تقلّب الدوال ضجيج إعادة الربط |

### 3.3 التغييرات الطفيفة

| المكتبة | ما الذي تغيّر |
|---|---|
| `libSvtAv1Enc.so` | نحو 185 من 2,478 دالة مرمِّز داخلية تختلف (~7%)؛ الواجهة والصادرات و`v4.3.1` دون تغيير |
| `libar-bundle2.so` | تعديلات كود قليلة؛ كتلة polyfill الخاصة بـ Hermes المضمَّنة تذكر الآن `WeakSet`؛ أُضيفت ملاحظة خاصية BTI/PAC |
| `libar-bundle3.so` | رفع إصدار libyuv وYoga (CSS grid) و{fmt} (v9 -> v12)؛ +86 صادرة، +104 KB |
| `libar-bundle4.so` | {fmt} 9 -> 12.2.1، تجريد مفكّك Brotli، قائمة سماح نطاقات مُوجَّهة بـ manifest، NEEDED جديدة `libar-bundle7.so` |
| `libctsmarttrim-frame-based-native.so` | رفع ABI لـ {fmt} من v9 إلى v12؛ تغيّر نوع غلاف الحالة في طبقة ExecuTorch |
| `libdav1d.so` | نواة dav1d 1.5.1؛ صادرة إضافية واحدة `dav1d_meta_set_image_fast_paths`؛ +3.2 KB نص (text) |
| `libessential.so` | تغييرات Apollo فقط (مجموعة مسارات framework-dir، سبب `NO_PATH`، إصدار السجل 3 -> 4، معالجة `(deleted)` في `scanM`) |
| `libexecutorch.so` | رفع إصدارات بأسلوب المنبع: نوى Vulkan Adreno/SDPA-mask، فحوص أطوال الترويسات، خيار QNN واحد، `ftruncate` -> `posix_fallocate`؛ commit المنبع الدقيق غير معروف |
| `libfbjni.so` | تحميل زائد (overload) إضافي `make_jstring(const char*, size_t)`؛ إعادة ربط الداخليات |
| `libffsingletonmerged.so` | مخطط ختم ClockSync جديد (أُسقط ختم HMAC-SHA256 في Java)، تغييرات توقيعات JNI، مكتبة NEEDED جديدة واحدة |
| `libgraphicsengine-arengineservices-whatsappservicehost-native.so` | {fmt} v9 -> v12، إعادة تسمية namespace داخلية، إعادة ربط |
| `libmobileconfig-jni.so` | تسجيل إضافي للتعرّض مع بيانات وصفية (exposure-with-metadata) ومدخل فك ترميز جديد `MetaConfigSwitchNative`؛ سطح الصادرات وNEEDED دون تغيير |
| `libohai.so` | +4.5 KB في مسار التحقق من الشهادة/العضوية (طبقات الإثبات، انحراف الساعة، فحص نطاق TCB للسياسة)؛ نواة OHTTP/HPKE و22 صادرة JNI دون تغيير |
| `libopus_mlow.so` | +512 B في `.text` ضمن مساري CTL للترميز/فك الترميز؛ القصد غير معروف |
| `libpando-client-runtimedefaults-jni.so` | كتابات خريطة المعاملات تمر الآن عبر `Parameters::mutableMap()` في libwhatsappmerged |
| `libprofilo.so` | إعداد بناء فقط (BTI/PAC، تخطيط PLT جديد) مع منسِّق أعداد صحيحة مُجزَّأ (outlined)؛ لم يُعثر على تغيير سلوكي |
| `libprofilo_mmapbuf_buffer_jni.so` | native JNI واحد مُضاف يشبه محدِّد ترويسة (header-setter) ومساعد ذري (atomic) |
| `libprofilo_stacktrace.so` | تفعيل BTI/PAC؛ أُضيف مدخل تتبّع لاسم الخيط عند بدء خيط المفكّك غير المتزامن (async-unwinder) |
| `libpyspeech.so` | `am_fft_context(int, bool)` مع مسار pffft، مساعدات DSP صغيرة (resampler/RMS/dot product)، تحديث c10/pthreadpool؛ ~+600 B |
| `libqpl.so` | صادرة جديدة `QPL::isMarkerOn(int,int)`؛ ربط `vformat` من {fmt} v12 |
| `libsmartglasses-bundle.so` | منطق إضافي: قائمة سماح لخادم المقابس الآمن، سطح JNI لخدمات مصادقة airshield، معالجة إلغاء الكاميرا وفشل codec-avatar؛ ~+3.3 KB |
| `libsodium.so` | 33 صادرة (+`crypto_sign_ed25519_verify_detached`)؛ حارس تقوية واحد في تهيئة HMAC-SHA-256؛ الثوابت مطابقة بايتياً |
| `libwa_log.so` | أُزيلت عشر صادرات `wa_logj_*`؛ أُعيدت هيكلة مسار سجل JNI في مساعد واحد |
| `libwhatsapp.so` | +2 صادرتان لتوقيع مكالمات Muse، يبدو أن 5 natives من `WebpUtils` انتقلت إلى librust (`inferred`)، أُسقطت 9 صادرات Opus مكررة من `com_facebook`؛ تعديلات VoIP/AV1؛ أُزيح الكود بنحو 0x23000 |
| `libxplat_psi.so` | مُطبِّع نصوص يزيل اللهجات (accent-stripping) على مسار مفردات WordPiece؛ 582 من 602 دالة مطابقة |
| `libyoga.so` | أُضيفت ربوط JNI لـ CSS-grid وjustify-items/justify-self |

### 3.4 الجديد في 2.27.2.2

| المكتبة | الحجم | الصادرات | الدور (`inferred` ما لم يُذكر خلاف ذلك) |
|---|---:|---:|---|
| `libar-bundle6.so` | 1,420,120 | 1 | حزمة SoLoader مدمجة لست مكتبات JNI سابقة للكاميرا/مؤثرات الوسائط (سياق IGL/مخزن الإطارات، مرشح IGLU، خط OneCamera، مصنع مرشحات WhatsApp)؛ `JNI_OnLoad` فقط والباقي عبر `RegisterNatives` |
| `libar-bundle7.so` | 1,707,272 | 6 | جزء من محرك Meta Spark AR ("arfx")؛ 6 صادرات C++ مشوَّهة الأسماء، بلا `JNI_OnLoad`؛ الاستيرادات تُحَل من libar-bundle2/3/5؛ مطلوبة (NEEDED) من libar-bundle4. بلا تشفير |
| `libavif_utils_wa.so` | 166,040 | 1 | JNI لـ `AvifDecoder`/`AvifEncoder` (libavif مضمَّنة، فك الترميز عبر libdav1d، الترميز عبر libSvtAv1Enc بواسطة dlopen)؛ من المستدعين فحص أمان AVIF قبل فك الترميز (`inferred`). بلا تشفير ولا شبكة |
| `libdgw-tigon-service.so` | 45,880 | 3 | النصف الأصلي لـ `com.facebook.tigon.dgw.DGWTigonService`: يقرأ نحو 40 حقل إعداد Java إلى `MinimalTigonHttpClientConfig`، ويبني حلقة أحداث MNS وخدمة HTTP/QUIC (ومنها إعدادات QUIC DSCP/QoS)؛ تشحنها النسختان الاستهلاكية وBusiness |
| `libmlock.so` | 42,048 | 1 | المساعد الأصلي لـ "mlock optimization" في مكدس الإقلاع: `mlock`/`mlock2` لنطاقات dex/odex/oat الساخنة تحت `RLIMIT_MEMLOCK`، وreadahead؛ 15 native مربوطة عبر fbjni؛ تشحنها النسختان الاستهلاكية وBusiness |
| `libtranscription_executorch.so` | 26,040 | 1 | جسر JNI (Rust `jni` + C++) لـ `SraVaaniNatives` (تحويل الرسائل الصوتية إلى نص): تحميل/تشغيل ExecuTorch `.pte` عبر طبقة تُحمَّل وقت التشغيل؛ أسماء encode / decoder-step / joint-step توحي بنموذج transducer (`inferred`) |

### 3.5 المُزالة

| المكتبة | آخر حجم | الحالة |
|---|---:|---|
| `libwa_sandboxed_gifimage.so` | 82,056 (2.26.49.6) | غير مشحونة في 2.27.2.2؛ السبب غير معروف، ولم يُحدَّد خليفة (`libgifimage.so` ما زالت مشحونة، وهل حلّت محلها `unknown`). يبقى ملف zip الخاص بها وأبحاثها كحالة 2.26.49.6. |
| `libfb_sqlite_3530200.so` | 974,768 (2.26.36.1) | غير مشحونة منذ 2.26.49.6؛ الخليفة `libfb_sqlite_3540100.so` (SQLite 3.53.2 -> 3.54.1، نفس مجموعة 65 صادرة). يبقى ملف zip. |
| `libminscompiler-jni.so` | 78,592 (2.26.36.1) | غير مشحونة منذ 2.26.49.6؛ اختفى `MinsCompilerImpl$Helper` في Java ولم يُعثر على خليفة (found-negative). يبقى ملف zip. |

### 3.6 المطابقة بايتياً لـ 2.26.49.6

`libandroidx.graphics.path.so`, `libarcore_sdk_c.so`, `libcurve25519.so`, `libfb_libyuv_jni.so`, `libfb_sqlite_3540100.so`, `libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so`, `libfbsocketthreadlocalscope.so`, `libflexlayout.so`, `libfortify.so`, `libggml_core_ops_enhanced.so`, `libggml_core_ops_universal.so`, `libgraphstorecerealutil.so`, `libprofilo_mmapbuf_buffer.so`, `libqnn_runtime_paths_jni.so`, `librtvip.so`, `libsqlitejni.so`, `libsqlitevec.so`, `libvlc.so`, `libwasafedeps.so`, `libwzav1.so`.

---

## 4. التغطية وحالة الاستعادة

أرقام التغطية مأخوذة من `native-libs/RESTORATION-STATUS.md` في البرين (مولَّد 2026-12-14) للملفات الثنائية **2.26.49.6**. وهي **لم تُعَد اشتقاقها لـ 2.27.2.2**: المصدر المُستعاد (`<lib>/src/`) وربط فهرس الدوال بالمصدر ما زالا بحالة 2.26.49.6. فهارس دوال Ghidra لـ 2.27.2.2 (`research/2.27.2.2/functions.tsv.gz`) موجودة لـ 69 مكتبة متغيرة/جديدة (المكتبات الـ 20 المطابقة بايتياً تعيد استخدام فهرس 2.26.49.6)، لكن لم يُنقل أي مصدر. النتائج:

- بالنسبة للمكتبات الـ 20 المطابقة بايتياً، ينطبق المصدر المُستعاد كما هو (`found`، نفس sha256).
- بالنسبة للمكتبات المُعاد بناؤها/المتغيرة، يصف المصدر نسخة 2.26.49.6؛ العناوين وبعض حدود الدوال تختلف (أجسام 2.27.2.2 دون تغيير فقط حيثما يقول الفرق ذلك). لا تُسقِط عناوين 2.26.49.6 على 2.27.2.2.
- المكتبات الجديدة الـ 6 بلا مصدر مُستعاد ولا رقم تغطية؛ و`info.md` الخاص بها هو سطح ELF مع تقرير بأسلوب Deep-RE.

| المقياس (نسخة 2.26.49.6، 84 مكتبة مع تفريغ دوال) | الدوال |
|---|---:|
| الدوال في تفريغات Ghidra | 180,691 |
| المُستعادة/المفهرسة بواسطة الوكلاء (C مُعاد كتابته أو ربط بالمنبع) | 93,759 (51.9%) |
| المفهرسة تلقائياً كتافهة (stubs فارغة، أغلفة رقيقة؛ حتمية) | 32,764 (18.1%) |
| المفتوحة (لا صف فهرس مصدر) | 54,168 (30.0%) |
| **التغطية** (مُستعاد + تافه) | **70.0%** |

تشمل الإجماليات `libwa_sandboxed_gifimage.so` (148 دالة، أُزيلت في 2.27.2.2). العمل المفتوح مركَّز في حزم AR/الرسوميات من Meta (`libar-bundle3`/`4`/`5`، `libsmartglasses-bundle`، `libgraphicsengine-...`، `libwhatsappmerged`). المقامات هي الدوال في تفريغ Ghidra الخام؛ أما فهارس TSV لكل مكتبة فتسرد صفوفاً أكثر (PLT thunks، خانات GOT). يُحتسب الصف مغطّى عندما يسرد `src/*.index.md` عنوانه؛ وهذا لا يعني أن إعادة البناء مُتحقَّق منها: الأسماء والأغراض وتخطيطات البنى `inferred`، وصفوف الثقة LOW (بما فيها كل الأجزاء المُجزَّأة outlined بحجم <= 64 B) تبقى، والمخرج إعادة بناء مقروءة، وليس المصدر الأصلي ولا قابلاً لإعادة الترجمة. محركات المصدر المفتوح (dav1d، SQLite، ExecuTorch، ...) مربوطة بدالتها في المنبع، ومصدر المنبع هو المصدر المقروء. لا شيء تم `tested` في وقت التشغيل.

---

## 5. ترتيب التحميل والتجميعات البارزة

`assets/native_deps.txt` هو بيان تحميل المكتبات الأصلية الخاص بـ WhatsApp، مرتَّب حسب الاعتماديات (نص ASCII عادي، `found`)؛ يقوم المُحمِّل الأصلي المخصص بتنفيذ `dlopen` لكل مكتبة بعد المتطلبات المُسبقة المذكورة لها. التجميعات البارزة حسب الميزة (أسماء `found`، غرض `inferred`):

- **استنتاج تعلّم آلي على الجهاز / GenAI:** `executorch`، `ggml_core_ops_enhanced`/`ggml_core_ops_universal`، `qnn_runtime_paths_jni` (شبكة عصبية Qualcomm)، `pyspeech`، `transcription_executorch` (جديدة)، `ctsmarttrim-frame-based-native`، `xplat_psi`/`psi`، `unityjni`.
- **التشفير:** `curve25519`، `sodium`، `voprf-ed25519`، `voprf-ristretto` (OPAQUE/VOPRF)، `transparency` (شفافية المفاتيح/الكود)، crates تشفير Rust مضمَّنة في `rust`، و`whatsappmerged` (mbedtls/liboqs).
- **النزاهة / الخصوصية:** `wasafe` + `wasafedeps` (WA Safe؛ `wasafe` هي التغيير الجوهري في هذا البناء)، `ohai` (Private Processing)، `pando-client-runtimedefaults-jni`، `tigon-ue-reporter`، `hiddenapis2`.
- **الشبكة (Tigon):** `ffsingletonmerged`، `dgw-tigon-service` (جديدة)، `tigon-ue-reporter`، `whatsappmerged`.
- **AR / الكاميرا / العتاد (hardware):** `arcore_sdk_c`، `ar-bundle2`..`ar-bundle7` (`ar-bundle6` و`ar-bundle7` جديدتان)، `graphicsengine-arengineservices-whatsappservicehost-native` (نظارات Ray-Ban Meta)، `smartglasses-bundle`.
- **الوسائط:** `dav1d` (فك AV1)، `Dav1dExo`، `SvtAv1Enc`، `wzav1` (ترميز AV1)، `avif_utils_wa` (جديدة)، `static-webp`/`webpencoder-native`/`gifimage`، `opus_mlow`، `fb_libyuv_jni`، `vlc`.
- **الإقلاع / بنية التعطل:** `mlock` (جديدة)، `rtvip`، `essential` + `sigmux` (التعطل/ANR)، `qpl`، `profilo*` (تتبّع الأداء)، `force_dlopen`، `fortify`.
- **البنية التحتية:** `superpack` (مُحزِّم `libs.so` نفسه)، `fbjni`، `mobileconfig-jni`، `fb_sqlite_3540100`/`sqlitejni`/`sqlitevec`، `whatsappmerged`، `rust`.

---

## الصيانة

تُولَّد هذه الصفحة وملفات `.zip` القابلة للتحميل منها من فهرس `native-libs/` الخاص بالبرين (research archive) بواسطة `Tools/docs-export/gen_native_libs_page.py` (مستودع البرين). أعِد توليدها بعد كل دفعة تفكيك (decompilation) في البرين أو تحديث إصدار عوضاً عن التحرير اليدوي. تُترك ملفات zip للمكتبات المُزالة كما كانت.
