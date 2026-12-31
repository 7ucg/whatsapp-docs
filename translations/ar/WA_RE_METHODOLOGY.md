<!-- src-sha1: 7be10564e9c7215ad9434cc0334684f6dea71da2 -->
# WhatsApp منهجية الهندسة العكسية والأدوات — Full RE Report
**الإصدار:** 2.27.2.2 | **التاريخ:** 2026-12-31
**النطاق:** خط الأنابيب الخاص بالتحليل الساكن والأدوات التي تقف خلف كل تقرير في هذا المستودع — فك حزم APK، استخراج المكتبات الأصلية (Superpack)، استرجاع الأسماء المُعتَّمة، إعادة بناء مخطط protobuf، فك تجميع الملفات الأصلية بالجملة، وفك ترميز إعدادات/تشفير ثنائية

---

## 1. نظرة عامة

كل تقرير في هذا المستودع ناتج عن نفس خط الأنابيب الأساسي، يُعاد تشغيله على كل إصدار APK جديد. تُوثّق هذه الصفحة ذلك الخط والأدوات التي تقف خلفه، بالترتيب الذي يمر به ملف APK جديد عبرها. كل ذلك **ساكن (static)**: لا شيء هنا يتصل بخادم WhatsApp حي، أو يرسل رسالة، أو يعترض حركة مرور — بما يتوافق مع ملاحظة "كل التحليل ساكن" في كل تقرير آخر. الأدوات التي تتطلب جهازًا/حسابًا حيًا (أداة Frida للتطعيم instrumentation، التسجيل على الجهاز نفسه) غير مُغطاة عمدًا في هذه الصفحة؛ فهي فئة منفصلة وأضيق تُستخدم لعدد محدود من النتائج المحددة وهي خارج نطاق هذا العرض.

| # | المرحلة | الأداة | تُنتج |
|---|---|---|---|
| 1 | فك حزم APK | `apktool` | smali، الموارد، المانيفست، المكتبات الأصلية (مضغوطة) |
| 2 | استخراج المكتبات الأصلية | محاكاة Superpack (§3) | ملفات `.so` الحقيقية مطابقة بايتيًا |
| 3 | استرجاع الأسماء المُعتَّمة | `smali-deobfuscator` (§4) | خريطة أسماء الأصناف/الدوال |
| 4 | إعادة بناء APK مُفكّك التعتيم | `wa-deobfuscate-apk` (§5) | APK يُفتح مقروءًا في jadx/Ghidra |
| 5 | إعادة بناء مخطط protobuf | `proto-extractor` (§6) | ملف `.proto` واحد لكل تنسيق الاتصال السلكي |
| 6 | فك تجميع الملفات الأصلية بالجملة | `native-decompile` (§7) | C لكل دالة + مصدر مُستعاد للمكتبات الأصلية |
| 7 | فك ترميز إعدادات ثنائية | `params-map-decoder` (§8) | بنية جدول AB-props/أعلام الميزات |
| 8 | مخططات التشفير/الترميز | `wa-decrypt` (§9) | سجل قابل للتشغيل لكل مخطط تشفير سلكي/للجهاز مُستعاد |
| 9 | تنسيق لكل إصدار + التسجيل | `wa-reconstruct`، `build-ai-index` (§11) | تشغيلة واحدة قابلة للاستئناف لكل بناء، ثم إعادة بناء الفهرس الآلي القراءة |

§12 هو الكتالوج الكامل لمجلد `Tools/` في أرشيف البحث (الاسم، الغرض، سطر استخدام واحد)؛ §11 هو دليل التشغيل لكل بناء. تتبع المستويات `IMPORTANT.md` الخاص بأرشيف البحث: `found` (مخرجات أداة مباشرة)، `tested` (مُشغَّل مقابل حقيقة أرضية)، `inferred`، `unknown`.

---

## 2. فك حزم APK

فك تجميع قياسي بـ `apktool d <apk>` — smali، `res/`، `AndroidManifest.xml`، `assets/`، و `lib/<abi>/` (المكتبات الأصلية، لا تزال مضغوطة بـ Superpack، انظر §3). هذه نقطة الانطلاق لكل أداة أدناه؛ لا جديد هنا، إنما يجب أن يُنفَّذ قبل أي شيء آخر.

**قاعدة سلامة الذاكرة (دليل أرشيف البحث، 2.26.45.10 / `found` كحادثة تشغيلية، لا كنتيجة أداة):** لا تُشغِّل أبدًا فك تجميع Java كاملًا للـ APK عبر `jadx`. تشغيلة كاملة بحجم ~85 ألف صنف على بناء بهذا الحجم أدّت سابقًا إلى انهيار/إعادة تشغيل جهاز التحليل. لا استثناء لهذه القاعدة:

| الحاجة | افعل | السبب |
|---|---|---|
| الموارد، المانيفست، كل smali | `apktool d` (فك كامل، وليس `--no-res`) | غير ثقيل على JVM؛ فُكَّ أكثر من 120 ألف ملف smali من APK بحجم 170 ميجابايت دون مشاكل ذاكرة |
| دلالات على مستوى Java تتجاوز smali | استخرج **ملف** `classesN.dex` **واحدًا** (`unzip -j <apk> classesN.dex`) وشغّل غلاف `bin/jadx` على هذا الملف وحده | قيمة `Main-Class` في manifest الخاص بـ `jadx-*-all.jar` هي `jadx.gui.JadxGUI`، فيُطلق `java -jar` الواجهة الرسومية؛ استخدم الغلاف |
| صنف واحد | اسحب ملف `.smali` الخاص به إلى مجلد مؤقت، أعد تجميعه إلى dex مستقل بصنف واحد بواسطة `smali.jar`، ثم شغّل jadx عليه | أقل من ثانية ولا يستهلك ذاكرة تُذكر؛ استُخدم لصنف حامل `WamDaily` |
| أي خطوة فك تجميع | افحص `free -h` قبلها وبعدها | |
| `apktool: command not found` في صدفة غير تفاعلية | `java -jar <path>/apktool_3.0.2.jar d -f -o <out> <apk>` | الغلاف ليس دائمًا في `PATH` |

**تحقّق من الشجرة المُفكَّكة قبل الوثوق بمخرجات أي أداة:** يجب أن يحتوي الهدف على `AndroidManifest.xml` في المستوى الأعلى (افحص `package=`) بالإضافة إلى `smali` و`smali_classes2` ... دليل واحد لكل DEX. توجيه أداة إلى مجلد مشروع بنمط Gradle/Android-Studio (`app/src/main/...`) بدلًا من مخرجات `apktool` حقيقية ينتج بصمت نتائج فارغة/null بدلًا من خطأ. منذ تحديث 2.27.2.2 يحتفظ أرشيف البحث بأشجاره للقراءة فقط في `WA-APK-BETA/<version>/apktool-base` (المستهلك) و`WA-APK-BETA/<version>-business/apktool-base`.

---

## 3. استخراج المكتبات الأصلية (Superpack)

### 3.1 المشكلة

يشحن مجلد `lib/arm64-v8a/` في WhatsApp ملف `libsuperpack.so` + حمولة `libs.so`، لا المكتبات الأصلية الحقيقية مباشرة. `libsuperpack.so` هو **محمِّل (loader)** فك ضغط: مخطط "Superpack" الخاص بـ Meta يضغط المكتبات الأصلية الفعلية في حاوية مخصصة (`SUPERPACK_OB`، الرقم السحري `0x05ABAF0150C00100`) مُضمَّنة في قسم `.data` لملف `libs.so`، ويتم فك ضغطها في وقت التشغيل إلى التخزين الخاص للتطبيق. فك تجميع `apktool` العادي لا يرى أبدًا النسخ الأصلية المفكوكة — فقط جذع المحمِّل والأرشيف الذي لا يزال مضغوطًا.

### 3.2 الاستخراج القائم على الجهاز (المنهج التاريخي)

المنهج العملي الذي استخدمته أدوات طرف ثالث قبل وجود طريقة ساكنة: تثبيت APK على محاكي أو جهاز مُجذَّر (rooted)، تشغيله مرة واحدة ليفك ضغط نفسه ذاتيًا، ثم `adb pull` لملفات `.so` الصافية الآن من مجلد بيانات التطبيق الخاص. تنفّذ عدة أدوات عامة هذا (غير مُحافظ عليها في هذا المستودع، مُشار إليها فقط): `duperpack` (سير عمل GitHub Actions، ~15 دقيقة/تشغيلة، مُصمَّم خصيصًا لـ WhatsApp/Instagram/Messenger) ومنهج `desuperpacking-meta-superpacked-apks` (محاكي reDroid). تحاول `SUPERPACK-EXTRACTOR` تحليلًا ساكنًا صرفًا لتنسيق حاوية `.spo` لكن كانت غير مكتملة لـ arm64 حتى آخر فحص لها.

### 3.3 استخراج بلا جهاز عبر محاكاة فاك الضغط الخاص بالمورّد (المنهج المُستخدَم فعليًا)

بدلًا من الهندسة العكسية لكوديك ضغط Meta، يشغّل هذا المستودع `libsuperpack.so` (arm64) الخاص بـ Meta نفسها تحت محاكي معالج **Unicorn** ويتركه يفك ضغط الأرشيف بنفسه — بلا جهاز، بلا Frida، بلا أندرويد. النتيجة (2.26.49.6): **84 من 84 مكتبة مطابقة بايتيًا** (مُتحقَّق منها بـ sha256 مقابل حقيقة أرضية مسحوبة من الجهاز)، تم استنساخها بشكل مستقل مرتين. على 2.27.2.2 يُخرج `spemu.py` نفسه دون تعديل **89 مكتبة** (2.27.2.2، انظر 3.4).

**المدخلات** (لا تُحفظ أبدًا في git — ثنائيات APK مملوكة وموضوعة في gitignore):
```bash
unzip split_config.arm64_v8a.apk 'lib/arm64-v8a/*'   # -> libs.so, libsuperpack.so
# the archive = the ELF .data section of libs.so (readelf -S libs.so to find offset/size)
python3 -c "d=open('libs.so','rb').read(); open('archive.bin','wb').write(d[0x3d0:0x3d0+0xe9e01a])"
```

**الاستخدام:**
```bash
pip install --user unicorn
ulimit -v 8000000
nice -n 19 python3 -u spemu.py libsuperpack.so archive.bin OUT_DIR
python3 verify_emu.py OUT_DIR /path/to/ground-truth-libs
```
~2.5 دقيقة على نواة معالج واحدة، أقصى استهلاك ذاكرة مُقيمة (RSS) للمضيف ~0.3 جيجابايت، المخرجات: 84 ملفًا / 66 ميجابايت (أرقام 2.26.49.6؛ لم يُسجَّل زمن وحجم تشغيلة 2.27.2.2).

**كيف يعمل، بإيجاز:** مُحمِّل ELF من جانب المضيف يُخطِّط أجزاء `LOAD` الخاصة بـ `libsuperpack.so` ويطبّق التعويضات (relocations)؛ مجموعة فرعية بايثونية صغيرة من libc تدعم استيراداته (عائلة malloc، دوال mem/str، `mmap` مجهول، TLS لكناري حماية المكدس)؛ تُنفَّذ `pthread_create`/mutex/cond تعاونيًا (بلا خيوط حقيقية، تناوب round-robin حتمي)؛ تعمل دالة المقارنة الضيفة لـ `qsort` كفرز دمج (merge sort) مستقر مُجمَّع يدويًا على جانب الضيف (لا يمكن لـ Unicorn تعشيش `emu_start`، فدالة الاستدعاء الضيفة لا يمكنها الاستدعاء رجوعًا إلى كود الضيف بالطريقة العادية). يتم بعد ذلك استدعاء كود المورّد مباشرة: استدعاء تسجيل مُشغِّل (يُنفَّذ عادة بواسطة `JNI_OnLoad`)، ثم `open(archive, "spo", …)` لفك ترميز الدفق الكامل على 4 خيوط عمل محاكاة، ثم استدعاء `next()` واحد لكل سجل لإخراج كل مكتبة، مع فحص xxhash الخاص بها مقابل فهرس الحاوية عند خروجها.

**الحدود:** مرتبط بـ `libsuperpack.so` خاص ببناء واحد (إزاحات الدوال مُثبَّتة يدويًا لكل إصدار؛ وقد عملت الإزاحات المُثبَّتة دون تغيير على 2.27.2.2، انظر 3.4)؛ فقط مسار `spo`/`so` مُفعَّل (المسارات المدعومة بملف غير مُفعَّلة)؛ هذه محاكاة للثنائي الخاص بالمورّد، لا كوديك موثَّق — تستعيد المخرجات دون تفسير التنسيق. أدرج دليل أرشيف البحث لـ 2.26.45.10 "الاستخراج الساكن بدقة بايتية لحاوية superpack" كمشكلة مفتوحة (فقط ملف `.spo` ملتقط من جهاز أعطى أحجامًا بمستوى `found`، وفهرس ساكن وحده لم يستطع استعادة حدود كل ملف)؛ ويُغلق مسار المحاكاة أعلاه ذلك للاستخراج نفسه (2.26.49.6 `tested` مقابل حقيقة أرضية من الجهاز)، بينما تخطيط كوديك الحاوية وترويستها لا يزال غير مُفسَّر (`unknown`). يبقى فرق الفهرس الساكن (`Tools/superpack-extraction/extract_libs_so_archive.py`، بلا جهاز) الطريقة الرخيصة لمقارنة حجم حاوية بنائين وفهرسهما قبل تشغيلة محاكاة كاملة.

### 3.4 إعادة التشغيل على 2.27.2.2 (2.27.2.2)

| البند | 2.26.49.6 | 2.27.2.2 (المستهلك) | المستوى |
|---|---|---|---|
| إزاحة / حجم `.data` في `libs.so` (= الأرشيف) | `0x3d0` / `0xe9e01a` (15,327,258 B) | `0x3d0` / `0xec1870` (15,472,752 B)؛ حجم `libs.so` هو 15,474,904 B | found (`readelf -S`) |
| حجم `libsuperpack.so` | 220,920 B | 220,920 B (sha256 `fe24d809…`؛ بناء Business له نفس التجزئة) | found |
| السجلات / المكتبات المفكوكة | 84 | **89** (`spemu.py` دون تغيير، رمز الخروج 0، فحص xxhash لكل سجل من المورّد مُفعَّل) | found |
| التحقق | sha256 مقابل مكتبات مسحوبة من الجهاز | لا حقيقة أرضية من جهاز لهذا البناء: فقط فحص xxhash الخاص بالمورّد نفسه، دون مقارنة sha256 | found (الطريقة)، وليس `tested` |

مقارنةً بـ 2.26.49.6 يسجّل أرشيف البحث 63 مكتبة تغيّرت، و20 مطابقة بايتيًا، و6 جديدة (`libar-bundle6`، `libar-bundle7`، `libavif_utils_wa`، `libdgw-tigon-service`، `libmlock`، `libtranscription_executorch`) و1 محذوفة (`libwa_sandboxed_gifimage`). تأتي حقائق ELF لكل مكتبة (الحجم، sha256، الصادرات، NEEDED، build-id، الحالة مقابل القديم) من `Tools/native-decompile/lib_facts.py` إلى `native-libs/research/2.27.2.2/facts.json`. لم يُفحص ما إذا كان تخطيط ترويسة/فهرس `libs.so` قد تغيّر بما يتجاوز حجم القسم.

---

## 4. استرجاع الأسماء المُعتَّمة

يشحن WhatsApp كودًا مُعتَّمًا بـ Redex: تُقرأ الأصناف كـ `LX/C66432yA;`، الدوال `A00`، الحقول `A0O`، مع إزالة `.source` وبيانات Kotlin الوصفية `@Metadata`. ما يبقى هو تسجيل التطبيق نفسه (logging): العديد من الدوال تُسجِّل علامة `"<RealClassName>/<realMethod> …"`، وتقع هذه السلسلة النصية داخل الدالة نفسها التي تسمّيها. تُنقِّب `smali-deobfuscator` عن هذه العلامات.

```bash
# 1) build the map from an extracted APK's smali dirs
python3 deobfuscate_names.py build <project>/smali <project>/smali_classes* -o name-map.json

# 2) look names up (both directions + substring grep)
python3 lookup.py name-map.json 'LX/0Xb;'          # obfuscated -> readable + methods
python3 lookup.py name-map.json ConnectionThread   # readable -> obfuscated class(es)
python3 lookup.py name-map.json --grep Handshake

# 3) annotate smali in place with readable-name comments (still reassembles)
python3 deobfuscate_names.py annotate <smali-dir> --map name-map.json
```

مستقل عن الإصدار (يُعاد تشغيله لكل بناء)؛ آخر تشغيلة مسجَّلة في أرشيف البحث كانت على 2.26.38.10 (لا توجد خريطة أسماء لـ 2.27.2.2 تحت `Tools/smali-deobfuscator/research/`)، وقد ربطت 17,328 من 103,064 صنفًا و1,608 دالة. فقط الأصناف/الدوال التي تُسجِّل اسمها الخاص قابلة للاستعادة على الإطلاق — أصناف البنية التحتية المُسجَّلة بكثافة تخرج مُسمَّاة بالكامل تقريبًا، أصناف البيانات/النماذج الصرفة لا تخرج مُسمَّاة على الإطلاق. تتغير معرفات التعتيم في كل بناء، فيجب البحث عن `LX/…;` معين من جديد لكل إصدار بدلًا من إعادة استخدامه من تقرير أقدم.

---

## 5. إعادة بناء APK مُفكّك التعتيم

تستهلك `wa-deobfuscate-apk` خريطة الأسماء من §4 وتعيد بناء APK حيث يُعاد تسمية كل صنف مُستعاد بثقة إلى `Lcom/whatsapp/deob/<ReadableName>__<origLeaf>;` (يُحفظ معرّف الورقة المُعتَّم الأصلي في الاسم، فيبقى قابلًا للتتبع إليه دائمًا) ويُعاد كتابة كل إشارة إليه بشكل متسق. تُعلَّق الدوال (تعليقات `# >> method: <name>`) بدلًا من إعادة تسميتها، لأن إعادة التسمية تتطلب حل كل موقع إرسال افتراضي/موروث (virtual/inherited dispatch)، وهو ما لا يُنصح بفعله تلقائيًا.

```bash
python3 deobfuscate_apk.py --project <apktool-project> --map name-map.json -o out-deob.apk --rebuild
```

تُفتح النتيجة في jadx/JEB/Ghidra بأسماء أصناف حقيقية بدلًا من معرفات `LX/…;`. يستخدم `--rebuild` أمر `apktool b` + مخزن مفاتيح تطوير مُستهلَك + `zipalign`/`apksigner`؛ تُعاد تعبئة طبقة `lib/` الأصلية دون تغيير، فتبقى مطابقة بايتيًا.

---

## 6. إعادة بناء مخطط protobuf

رسائل WhatsApp السلكية هي protobuf-lite. كل صنف رسالة يُرمِّز مخططه الخاص في استدعاء واحد: `GeneratedMessageLite.newMessageInfo(DEFAULT_INSTANCE, "<info-string>", objArr)`. سلسلة المعلومات هي دفق `RawMessageInfo` من نوع protobuf-lite (أرقام الحقول، أنواع الربط السلكي wire types، تخطيط oneof/hasbits)؛ مصفوفة `Object[]` الموازية تحمل أسماء الحقول ومراجع الأصناف لحقول enum/repeated-message/oneof/map. تفك `proto-extractor` ترميز الاثنين وتعيد بناء المخطط الكامل كملف `.proto` واحد صالح لـ protoc (`proto2`) بالإضافة إلى `schema.json` قابل للقراءة آليًا.

```bash
python3 wa_proto_extractor.py <java_src_dir> <out_dir>
python3 wa_proto_extractor.py --test   # self-check: decode + print ClientPayload
extract_from_smali.sh <apktool_dir> <out_dir> [jadx]   # 2.26.49.x and later: feed jadx only the protobuf-class smali, then extractor + deobfuscate.py + protoc
python3 diff_versions.py OLD_schema.json NEW_schema.json OUT.md OLD_label NEW_label   # name-independent version diff
```

المُستعاد بدقة: رقم الحقل، الاسم، نوع الربط السلكي، التصنيف (اختياري/مُكرَّر)، تجميع oneof، أنواع مفتاح/قيمة map، قيم enum. غير القابل للاستعادة من الـ APK وحده: **أسماء أنواع** الرسالة/enum (الـ APK معتَّم إلى حد مثل `C39321ha`) — بيانات رسم الحقول نفسها مربوطة بالكامل وقابلة للتصفح بغض النظر عن ذلك. تعيد `deobfuscate.py` جزءًا منها إلى أسماء حقيقية عبر مطابقة بصمات اسم الحقل/رقمه مع ملف `.proto` الخاص بـ WhatsApp-Web المضمَّن في Cobalt (الأنواع المطابقة فقط؛ والباقي يحتفظ بمعرّفه المُعتَّم؛ `inferred` بمطابقة بنيوية ما لم تكن بصمة أسماء الحقول مطابقة تمامًا). هذا هو مصدر كل جدول حقول proto في تقارير هذا المستودع.

**2.27.2.2 (found، ساكن):** تعطي تشغيلة `extract_from_smali.sh` على `base.apk` للمستهلك **1102 رسالة / 256 enum**، و`protoc` سليم (2.26.49.6: 1087 / 248)؛ Business 2.27.2.2: 971 / 256 (Business 2.26.49.5: 959 / 248). ربطت `deobfuscate.py` عدد 459 رسالة + 150 enum بأسماء حقيقية في بناء المستهلك. تطابق `diff_versions.py` الأصناف بتوقيع مستقل عن الاسم (رقم الحقل، نوع الصنف، التصنيف)، لأن أسماء الأصناف تتدوَّر مع كل بناء: 1046 متطابقة، 37 متغيّرة (تشابه >= 0.6)، 16 غير مطابقة (جديدة أو متغيّرة بشدة) مقابل 2.26.49.6؛ Business 924 / 30 / 15. يظهر حقل من نوع map كـ "متغيّر" عندما يتغيّر نوع مفتاح/قيمة الـ map في تطبيع المستخرِج، لذا افحص الصف قبل وصفه بتغيير سلكي. تُسقط تشغيلات jadx الكاملة وراء مجلدات research حتى 2.26.48.10 نحو 390 من ~1075 صنف protobuf وهي ناقصة؛ مسار smali هو المرجع منذ 2.26.49.6.

---

## 7. فك تجميع الملفات الأصلية بالجملة

`native-decompile` هو خط أنابيب Ghidra الذي يقف خلف المصدر المُعاد بناؤه وأرقام التغطية في `WA_NATIVE_LIBS.md`. المدخلات هي المكتبات المطابقة بايتيًا من §3 (84 لـ 2.26.49.6؛ و89 لـ 2.27.2.2 (2.27.2.2)، جميعها فُرِّغت عبر Ghidra).

```bash
# one lib, into a throwaway Ghidra project (throttle externally, e.g. nice/CPUQuota)
run_one.sh <lib.so> <out_root> [maxmem]   # (GHIDRA_INSTALL_DIR / JAVA_HOME override the defaults) runs ExportAll.java headless -> <lib>.c + <lib>.functions.tsv

# split the raw decompile into agent-sized restoration jobs
make_plan.py <decompiled_root> <plan.json> [max_kb] [restore_list]
```

يفك `ExportAll.java` تجميع **كل** دالة في المكتبة ويكتب كود C الخام بالإضافة إلى فهرس دوال (العنوان، الاسم، الحجم، الأعلام، عدد المستدعين، الدوال المُستدعاة، السلاسل النصية المُشار إليها). ثم تُجمِّع `make_plan.py` المكتبات الصغيرة ككل وتُقطِّع المكتبات الكبيرة (أي مكتبة تتجاوز 2.5 ميجابايت من كود C الخام تُختصَر إلى صادراتها (exports) بالإضافة إلى إغلاق مستدعين بعمق 3، باستثناء الأسماء التي تبدو من مكتبات) إلى مهام مُقدَّرة لجلسة استعادة. مخرجات فك التجميع الخام هي `found` (مخرجات أداة مباشرة)؛ الأسماء/التعليقات المُستعادة هي `inferred` إلا إذا كانت ثقة الدالة مُعلَّمة HIGH (مُبرَّرة بسلاسل نصية، أو خوارزمية معروفة، أو اسم JNI) — لا شيء في هذه المرحلة `tested` في وقت التشغيل. انظر §1 من `WA_NATIVE_LIBS.md` للتغطية الحالية لكل مكتبة.

### 7.1 إضافات 2.27.2.2 (2.27.2.2)

| البند | الحقيقة | المستوى |
|---|---|---|
| Ghidra / JDK | عمل تفريغ 2.27.2.2 على Ghidra 12.2 مع Temurin JDK 25 (من `ghidra.log` لكل مكتبة)؛ لا يزال `run_one.sh` يفترض Ghidra 12.1.3 / JDK 21 ما لم تُضبط `GHIDRA_INSTALL_DIR` / `JAVA_HOME`؛ يُمرَّر `maxmem` كـ `GHIDRA_HEADLESS_MAXMEM` (و`MAXMEM`) | found |
| `lib_facts.py <libs_dir> <out.json> [old_facts.json]` | حقائق ELF لكل مكتبة + الحالة مقابل حقائق البناء القديم | found |
| `fn_diff.py <old_tsv(.gz)> <new_tsv>` | فرق الدوال بين البناءات؛ تتحرك أسماء `FUN_<addr>`، فتُطابَق الدوال ببصمة مستقلة عن الاسم (الحجم، أسماء المُستدعَين المرتبة، السلاسل المُشار إليها)، والأسماء المُصدَّرة/JNI بالاسم | found (الأداة)؛ المطابقة استدلالية، وصفوف الإضافة/الإزالة الصغيرة هي في معظمها ضجيج PLT-thunk |
| `make_lib_deltas.py <repo> <old_ver> <new_decompiled_root> <out_dir> [cap_kb]` | لكل مكتبة متغيّرة: JSON للفرق + كود C خام للدوال المُضافة (الأكبر/الحاملة للسلاسل أولًا، بسقف) كي يقرأ المراجع الفرق لا المكتبة كاملة | found |
| النتيجة مقابل 2.26.49.6 | معظم المكتبات المتغيّرة إعادة بناء فقط (نفس الدوال، بايتات مختلفة: `inferred` من مطابقة البصمات)؛ `libwasafe.so` هو التغيير الجوهري (12,960 -> 21,608 B؛ لم تعد `WASafeSignalsPrepare` جذعًا stub) | found (الأحجام)، inferred (إعادة بناء فقط) |
| المصدر المُستعاد | لا يزال `native-libs/<lib>/src/` بحالة 2.26.49.6؛ لم يُنقل إلى 2.27.2.2 | found |
| `Tools/native-decompile/workflows/` | نصوص التنسيق المستخدمة في التحديث (`native_libs_2_27_2_2.js`، `proto_delta_2_27_2_2.js`، `refresh_docs_2_27_2_2.js`، `restore_full.js`، `dev_beta_features.js`) | found |


---

## 8. فك ترميز جداول الإعدادات الثنائية

يشحن WhatsApp ملفات `assets/params_map_v4_u{1,2,4,6}.txt` (تغيّر في 2.27.2.2: يُشحَن أيضًا جزء خامس `params_map_v4_u12.txt`، انظر أدناه) — رغم امتداد `.txt`، هذه الملفات **ليست نصية وليست مُشفَّرة**: خريطة ثنائية بترتيب little-endian من معرّف-معامل إلى فتحة تخزين، مُجزَّأة حسب عرض القيمة. تحلّل `params-map-decoder` البنية وتتحقق منها.

```bash
python3 decode.py                             # decodes the four files of the pinned APK
python3 decode.py path/to/params_map_v4_u2.txt # or an arbitrary file
```

تطبع الترويسة (فحص الرقم السحري، الإصدار، عدد المعاملات، تجزئة المحتوى، الأعداد القصيرة للبيانات الوصفية) والمُدخلات المُفكَّكة (`param_id`، `value_type_bits`، `offset_a`، `offset_b`). على 2.27.2.2 (found) يُبلغ المفكِّك `VALID` للملفات الخمسة (u1 684 مُدخلًا، u2 23,988، u4 79، u6 33، u12 11)؛ أصول المستهلك وBusiness مطابقة بايتيًا بحسب أرشيف البحث. قد يكون اللاحق `u{N}` معرّف MobileConfigUnitType لا عرض قيمة (inferred، أرشيف البحث `Etc/params-map-format.md`)؛ وهل وُجد u12 في 2.26.49.6 `unknown`. يستعيد هذا *تخطيط* الجدول فقط — القيم الافتراضية الفعلية تعيش في مكان آخر داخل حزمة mobileconfig، ومعنى الأعداد القصيرة للبيانات الوصفية في الترويسة بدقة وآلية البحث بزوج الإزاحة `unknown`.

---

## 9. عتاد مخططات التشفير/الترميز

`wa-decrypt` هو سجل واعٍ بالإصدار لكل مخطط تشفير أو ترميز سلكي/للجهاز خاص بـ WhatsApp استعاده هذا المستودع، كل واحد مُثبَّت في مسار دليل محدد، بنواة بايثون (CLI + مكتبة) ومنفذ JS للاستخدام من جانب العميل/Baileys. لا يُشحَن مخطط كـ `implemented` إلا حين يكون قابلًا للتشغيل ومُختبَرًا؛ المخططات ذات المعاملات غير المحسومة تُشحَن كـ `partial` أو `stub` بدلًا من تلفيق نتيجة.

| المخطط | الفئة | الحالة | يحتاج | ما يفعله |
|---|---|---|---|---|
| `pwd_wa11` | سلكي | implemented | المفتاح العام RSA للخادم | كلمة سر المصادقة الثنائية `#PWD_WA:11`: AES-256-GCM مُغلَّف بـ RSA-PKCS1/OAEP؛ يبني/يفك الكتلة |
| `message_secret` | سلكي | implemented | سر الرسالة 32 B + معرّف الرسالة الأصلية + IV، من stanza/نص مشفَّر ملتقط | ربط سر رسالة التعديل/التفاعل/تصويت الاستفتاء: HKDF-SHA256 -> AES-256-GCM (`iv(12) \|\| ciphertext \|\| tag(16)`) |
| `media_enc` | سلكي | implemented | مفتاح الوسائط 32 B المُرسَل مع الرسالة | وسائط `.enc`: mediaKey -> HKDF -> AES-256-CBC + HMAC مُقتطَع |
| `acs_token` | للجهاز | implemented | ملف `acs_token_WA_*.xml` على الجهاز | **يفك ترميز** (رمز، لا نص مشفَّر) رمز مبدِّل الحسابات/الرفيق |
| `crypt15` | للجهاز | partial | مفتاح النسخة الاحتياطية للمستخدم المؤلف من 64 حرفًا | نسخة احتياطية `.crypt15`: HKDF(rootKey) -> AES-256-GCM فوق zlib(sqlite)؛ إزاحة الترويسة تختلف من ملف لآخر، افحصها قبل افتراض إزاحة ثابتة |
| `call_keys` | سلكي | partial | لا شيء | سلسلة HKDF-SHA256 للمكالمة/SRTP؛ موثَّقة، دون إعادة تحقق مستقلة مقابل أصليات أندرويد لبناء معين |
| `waffle_token` | سلكي | stub | ملاحظة من جانب الأصلي (وقت تشغيل، خارج النطاق هنا) | غلاف رمز سلامة WASafe؛ تخطيط KDF/الحمولة غير مُستعاد |
| `opaque` | سلكي | stub | ملاحظة من جانب الأصلي (وقت تشغيل، خارج النطاق هنا) | تسجيل دخول كلمة سر OPAQUE؛ تخطيطات KE1/KE2/KE3 لا تزال مفتوحة |

**حل الإصدار:** يُصرِّح كل مخطط بالبناء المعروف له ويحل المعاملات بأحدث إصدار `<=` المطلوب، فيستمر البناء الأحدث بالعمل بأحدث معاملات معروفة للمخطط حتى يضيف أحدهم مُدخل إصدار. إن وجد تحديث تغييرًا متعلقًا بمخطط (تسمية KDF جديدة، رقم سحري متغيّر للغلاف)، أضف مُدخل إصدار جديدًا تحت `Tools/wa-decrypt/wa_decrypt/schemes/<scheme>.py` بدلًا من الكتابة فوق القديم؛ يحافظ السجل على صحة الإصدارات القديمة. لم تجد جولة 2.26.45.10 أي تغيير متعلق بالمخططات (رجع مُرمِّز binary-node وحاوية superpack مطابقَين بايتيًا)، ومعظم المخططات مُثبَّتة عند 2.26.35.x / 2.26.36.1 في أرشيف البحث (`found`، تثبيتات السجل؛ لا تُعاد اشتقاقها لكل بناء). يُبلغ `list --detect <apktool_dir>` عن المخططات المنطبقة على شجرة مُفكَّكة.

**قاعدة صارمة:** لا تُلفِّق أبدًا نتيجة فك تشفير لمخطط `stub`/`partial` ينقصه مُدخله المطلوب. يرفض CLI/المكتبة ذلك عمدًا؛ وعلى أي شيء يُبنى فوقهما أن يحافظ على ذلك. لا يمكن فك تشفير `waffle_token` و`opaque` بالتحليل الساكن للـ APK وحده.

```bash
PYTHONPATH=. python3 -m wa_decrypt.cli list [--detect <apktool_dir>]
PYTHONPATH=. python3 -m wa_decrypt.cli info pwd_wa11
PYTHONPATH=. python3 -m wa_decrypt.cli run media_enc --in image.enc media_key=hex:<32B> media_type=str:image
```

لا تُخزَّن مفاتيح أو رموز أو كلمات سر WhatsApp حقيقية في العتاد — فقط منطق المخطط. انظر قسم Baileys الخاص بكل تقرير لذات التراكيب المُطبَّقة على نوع رسالة محدد.

---

## 10. نصوص استخراج ضيقة خاصة بموضوع معين

نصوص لمرة واحدة غذّت تقريرًا أو تدقيقًا واحدًا بدلًا من خط الأنابيب العام أعلاه:

| النص | يستخرج | يغذّي |
|---|---|---|
| `ab-props-android-extraction` | قيم افتراضية لأعلام الميزات/AB-prop من جداول smali + سجل Stable-ID + مواقع استدعاء MobileConfig | `WA_AB_PROPS.md` |
| `wam-daily-extraction` | كتالوج حقول `WamDaily` معرّف-رقمي ↔ اسم-Falco | `WA_WAM_ANALYTICS.md` |
| `message-context-info-audit` | مخطط `messageContextInfo`/`BotMetadata`/`sessionTransparencyMetadata`/TEEResponse | `WA_META_AI.md` |
| `protocol-message-audit` | التحقق من حقل/سلوك `ProtocolMessage` | `WA_MESSAGE_SECRETS.md` |
| `message-stanza-extension-extraction` | جرد معالجات العقدة الفرعية/السمة لـ stanza الرسالة | `WA_MESSAGE_STANZA_EXTENSIONS.md` |
| `apk-link-audit` | تتبع حرفي-إلى-موقع-استدعاء لـ `wa.me`/`api.whatsapp.com` | فحوصات تغطية الروابط العميقة عبر التقارير |
| `dav1d-fuzzing` | عتاد fuzzing للتغطية لفاك ترميز AV1 على مسار الوسائط الواردة | `WA_MEDIA_UPLOAD.md` §15 |

**نصوص مثبَّتة على إصدار (دليل أرشيف البحث، 2.26.45.10، `found`):** يُثبِّت `message-context-info-audit/audit.mjs` أسماء أصناف مرساة من حقبة 2.26.35.8 (`MessageContextInfo`، `BotMetadata`)، ويحتاج نسخة Baileys محلية (`WAProto/WAProto.proto` + `protobufjs`) بالإضافة إلى شجرة jadx كاملة `sources/X` تكشف ثوابت `_FIELD_NUMBER`. يُثبِّت `message-stanza-extension-extraction` اسم واجهة المعالج ومجموعة ثابتة من أسماء دوال الوصول ProGuard لكل بناء يبحث عنها بـ grep في Java المفكوكة (لا smali)؛ يُعيد R8 تجميع هذه المعرّفات في كل إصدار، وتحتاج الأداة إلى الاسم الجديد للواجهة قبل أن تجد المُنفِّذين. لا إصلاح سريع لأي منهما (إعادة تسمية الثوابت لا تكفي؛ المدخلات الناقصة بنيوية)، وكلاهما يحتاج فك تجميع أوسع من صنف واحد وهو ما تمنع قاعدة §2 فعله بالجملة. آخر مدخلاتهما المُتحقَّق منها هي 2.26.35.8؛ لا تفترض أنهما يعملان على بناء لاحق.

---

## 11. دليل التشغيل لكل إصدار

الترتيب الذي يتبعه أرشيف البحث لبناء جديد (المستهلك `com.whatsapp` وBusiness `com.whatsapp.w4b`). كل الأوامر نسبية إلى المستودع في أرشيف البحث؛ المسارات أدناه أمثلة.

| الخطوة | الإجراء | الأداة / الأمر | المخرجات |
|---|---|---|---|
| 1 | فك ترميز كلا الـ APK كاملًا | `apktool d -f -o WA-APK-BETA/<ver>/apktool-base <apk>` (§2) | smali + res + manifest |
| 2 | إعادة بناء بنيوية، 9 مراحل: inventory, config, java, proto, superpack, native, jni, decrypt-plan, report | `python3 Tools/wa-reconstruct/reconstruct.py [--apk <apk>] <apktool_dir> <version>` | `Tools/wa-reconstruct/out/<version>/` (في gitignore) |
| 3 | استخراج لكل بُعد مقابل الشجرة المُفكَّكة | انظر القائمة أدناه | مجلدات `research/<version>/` بجوار كل موضوع |
| 4 | فحص قدرة فك التشفير | `wa_decrypt.cli list --detect <apktool_dir>` (§9) | أي المخططات تنطبق |
| 5 | تسجيل النتائج | `python3 Tools/build-ai-index/build_index.py`، أيضًا مع `--check` (يجب أن يخرج بـ 0) | `INDEX.md`، `AI_INDEX.json` |

**`wa-reconstruct`** هو خط الأنابيب القانوني القابل للاستئناف لكل إصدار. يتطلب الدليل المُفكَّك بـ `apktool`، لا ملف `.apk` الخام ولا مجلد Gradle. تكتب كل مرحلة علامة `.STAGE.done` تحت `out/<version>/`؛ احذف دليل المخرجات كاملًا (لا العلامات منفردة) لفرض إعادة تشغيل نظيفة. الأعلام: `--dry-run`، `--force`، `--java-depth {names,decompile,full}` (الافتراضي `names`، smali فقط وآمن)، `--native-depth {exports,functions,full}` (الافتراضي `exports`). النطاق الصادق (تبقى `inferred`/`unknown` معلَّمة): "فك التعتيم" تعني كودًا مُعاد التسمية مقروءًا فقط حيث يوجد دليل (علامات التسجيل الذاتي في smali، قاموس proto الخاص بـ Cobalt، بيانات protobuf الوصفية، الواصفات غير المُعتَّمة أصلًا) ولا يعود مصدر Kotlin الأصلي؛ و"فك تشفير كل شيء" تعني فك ترميز العناصر غير المشفَّرة فعليًا (`libs.so` الخاص بـ superpack، `params_map_v4`، المعرّفات المحفوظة، manifest/الموارد) بينما تحصل البيانات المقيَّدة بمفتاح (سر الرسالة، النسخة الاحتياطية، OPAQUE، WAFFLE) على خطة التقاط ولا تُلفَّق نصوصًا واضحة أبدًا؛ و"المصدر" الأصلي هو شبه-C من Ghidra/Hopper مع الحدود المُستعادة، السلاسل، xrefs وخريطة ربط JNI، مع كون أصليات Rust شبه غير مقروءة (`unknown`). المتطلبات: Python >= 3.10، `protoc`، binutils؛ محركا Ghidra/JADX اختياريان (تتراجع الأداة إلى binutils وأدوات المستودع).

**أبعاد الخطوة 3** (كل بُعد يُقارَن بآخر خط أساس مُحلَّل؛ مطابقة `inferred`، مثل صنف طُوبق بعدد الحقول فقط، لا تُرقَّى إلى `found` دون سلسلة تعريف فريدة):

| البُعد | الأداة | مجلد المخرجات |
|---|---|---|
| مخطط Proto | `proto-extractor` + `deobfuscate.py` مقابل `.proto` المضمَّن لـ Cobalt (§6) | `Tools/proto-extractor/research/<ver>/` |
| عمليات GraphQL/MEX/www | قارن كل كتالوج `assets/*_client_persist_ids.json` مفتاحه `operation_name`، `doc_id` القديم مقابل الجديد | `Querys/graphql-diff-<old>-to-<new>.md` |
| richResponse/GenAI | `search-whatsapp-rich-responses/scripts/dex_rich_scan.py` + `dex_deep_trace.py` فوق DEX المُستخرَج | `Messages/richResponseMessage/research/<ver>/` |
| مُرمِّز Binary-node (stanza XMPP) | قراءات smali مستهدفة لأصناف المفكِّك/المُرمِّز/قاموس الرموز، ببحث grep عن ثوابت بايت الوسم لا عن أسماء مُعتَّمة قديمة | `Protocols/binary-node-encoding/research/<ver>/` |
| المكتبات الأصلية / superpack | فرق الفهرس الساكن في `superpack-extraction`، أو محاكاة Unicorn (§3.3) | `Tools/superpack-extraction/research/<ver>/` |
| قياس WAM | حدّد حامل `WamDaily` (`grep -rl "wam_daily" smali*`)، فك تجميع صنف واحد (§2)، ثم `wam-daily-extraction` | `Protocols/wam-daily/research/<ver>/` |

كُتب دليل أرشيف البحث للمستهلك 2.26.45.10 / Business 2.26.45.7 وهو صفحة منهجية (كيف)، متميزة عن صفحات "ما وُجد" لكل إصدار. قِيد تحديث 2.27.2.2 بنصوص التنسيق تحت `Tools/native-decompile/workflows/` (§7.1)؛ لم يُعاد تشغيل `wa-reconstruct` على 2.27.2.2 ضمن هذه الكتابة (غير مُتحقَّق).

---

## 12. كتالوج الأدوات (`Tools/`)

يعدّ أرشيف البحث 28 أداة حتمية؛ وتوجد 26 مجلدًا تحت `Tools/` على القرص في الشجرة المفحوصة (لم يُسوَّ فرق العدد). الاستخدام المفصَّل لأدوات خط الأنابيب في §3-§9؛ هذا الجدول هو الكتالوج الكامل. دليل كل أداة هو مستوى مخرجاتها نفسها، ولا يكون `tested` أبدًا مقابل خادم حي.

| الأداة | الغرض | سطر الاستخدام | التفاصيل |
|---|---|---|---|
| `wa-reconstruct` | خط أنابيب قابل للاستئناف لكل إصدار: inventory, config, java, proto, superpack, native, jni, decrypt-plan, report | `python3 Tools/wa-reconstruct/reconstruct.py <apktool_dir> <ver>` | §11 |
| `superpack-extraction` | استخراج بلا جهاز للمكتبات الأصلية Superpack: محاكاة Unicorn لـ `libsuperpack.so` الخاص بالمورّد (`emu/spemu.py`، `verify_emu.py`) بالإضافة إلى مستخرج فهرس ساكن | `python3 -u spemu.py libsuperpack.so archive.bin OUT_DIR` | §3 |
| `smali-deobfuscator` | خريطة أسماء من علامات `"<Class>/<method>"` المُسجَّلة ذاتيًا؛ بحث؛ تعليق smali في مكانه | `deobfuscate_names.py build <smali dirs> -o name-map.json` | §4 |
| `wa-deobfuscate-apk` | إعادة بناء APK بأسماء أصناف مُستعادة (`Lcom/whatsapp/deob/...`) | `deobfuscate_apk.py --project <dir> --map name-map.json -o out.apk --rebuild` | §5 |
| `apk-rebuild` | إعادة بناء مشروع apktool بنسبة 1:1 إلى APK موقَّع قابل للتثبيت (`apktool b`، مخزن مفاتيح تطوير، `zipalign`، `apksigner`)؛ ليس منفذ Gradle، لأن AAPT2 يرفض `res/` الخام المفكوك | `Tools/apk-rebuild/rebuild.sh <apktool-dir> [out-name]` | أدناه |
| `proto-extractor` | `.proto` للمخطط كاملًا + `schema.json` من أصناف protobuf-lite؛ مطابقة أسماء Cobalt؛ فرق الإصدارات | `wa_proto_extractor.py <java_src> <out>`; `extract_from_smali.sh <apktool_dir> <out>` | §6 |
| `native-decompile` | تصدير Ghidra بالجملة، مخطِّط المهام، حقائق ELF، أدوات فرق الدوال، تقارير التغطية/الحالة | `run_one.sh <lib.so> <out_root> [maxmem]` | §7 |
| `params-map-decoder` | فك ترميز جداول `params_map_v4_u*.txt` الثنائية | `python3 decode.py [file]` | §8 |
| `wa-decrypt` | سجل مخططات تشفير/ترميز واعٍ بالإصدار (CLI بايثون + منفذ JS) | `python3 -m wa_decrypt.cli run <scheme> ...` | §9 |
| `ab-props-android-extraction` | القيم الافتراضية لـ AB-prop: جدول smali أقدم باسم `*_CODE` مضمومًا إلى خرائط القيم الافتراضية المُنمَّطة للهدف، سجل Stable-ID ومواقع استدعاء MobileConfig؛ بلا اعتماد على مسار محلي | `python3 extract_ab_props.py ...` (انظر README الأداة) | §10 |
| `wam-daily-extraction` | كتالوج حقول `WamDaily` معرّف-رقمي <-> اسم-Falco من شجرة مصدر jadx | `python3 extract_wam_daily.py <WamDaily.java> ...` | §10 |
| `message-context-info-audit` | تدقيق مخطط `messageContextInfo` / `BotMetadata` / `sessionTransparencyMetadata` / TEEResponse (Node `.mjs`) | `node audit.mjs` (يحتاج نسخة Baileys + شجرة jadx) | §10، مثبَّت على 2.26.35.8 |
| `protocol-message-audit` | استخراج حقل/سلوك `ProtocolMessage` والتحقق منه دون اتصال؛ وكذلك تدقيقات مكالمات بوت الذكاء الاصطناعي وسمات الدردشة | `node Tools/protocol-message-audit/extract.mjs <baileys> <jadx X dir> <out>` | §10، مثبَّت على 2.26.35.8 |
| `message-stanza-extension-extraction` | جرد معالجات stanza الرسالة من شجرة jadx: عمليات بحث مباشرة عن العقد الفرعية والسمات، الدوال غير المحلولة، قائمة السماح لوضع الرفيق | `python extract_message_stanza_extensions.py <jadx-sources> <out.json> --version <v> --expected-handlers <n>` | §10، مثبَّت على بناء |
| `apk-link-audit` | تتبع حروف `wa.me` / `api.whatsapp.com` (ومرشحات النوايا في manifest المُترجَم) إلى أصناف/دوال DEX عبر مدخلات APKS/XAPK/APKM/APK/DEX | `python apk_link_audit.py <artifact> --version <v> [--term <t>]` | §10 |
| `search-whatsapp-rich-responses` | مهارة + نصوص لمُصيِّرات `richResponseMessage`/Unified Response: فحص DEX، تتبع عميق، مراجع عكسية، استخراج المخطط، مقارنة الفحوص | `scripts/dex_rich_scan.py`, `dex_deep_trace.py`, `compare_rich_scans.py` | §11 |
| `dav1d-fuzzing` | إعداد fuzzing حتمي للتغطية لإصدار فاك ترميز AV1 على مسار الوسائط الواردة | انظر README الأداة | §10 |
| `baileys-group-history` | رقعة لنسخة Baileys مثبَّتة الإصدار (`7.0.0-rc14`) تضيف إنشاء/رفع حزمة سجل المجموعة بنمط أندرويد، وتعيد استخدام `media_conn` وتشفير البث وكود الترحيل في Baileys؛ الدليل هو WhatsApp 2.26.35.2، وتطبيق نظيف لا يثبت توافقًا سلكيًا | `git apply Tools/baileys-group-history/baileys-7.0.0-rc14.patch` (بعد فحص الـ commit الأساسي) | n/a |
| `build-ai-index` | كتالوج رسائل/وثائق حتمي؛ يتحقق من كل `Messages/<shortName>/` مقابل ملفات استخدامه | `python3 Tools/build-ai-index/build_index.py [--check]` | §10 |
| `docs-export` (إضافة 2.27.2.2) | إعادة توليد صفحات مستودع الوثائق حتميًا من أرشيف البحث: `gen_graphql_page.py` (`WA_GRAPHQL_MEX_IDS.md`)، `gen_message_catalog.py` (`WA_MESSAGE_CATALOG.md`)، `gen_native_libs_page.py` (`WA_NATIVE_LIBS.md` بالإضافة إلى ملفات zip للتنزيل لكل مكتبة) | `gen_graphql_page.py [--out PATH] [--version V] [--prev V] [--date D]` | أدناه |
| `whatsbaron` | أدوات تشغيل بيني من مشروع عميل WhatsBaron (WhatsApp 2.26.36.1 على جهاز اختبار مُجذَّر) | n/a | وقت تشغيل، §13 |
| `frida`، `frida-feature-flags`، `frida-name-recovery`، `frida-richresponse-capture` | أدوات Frida وقت التشغيل: مُسجِّلات stanza، مُبدِّل بوابات الميزات، استرجاع أسماء الأصناف وقت التشغيل، التقاط JSON الخام للاستجابات الغنية | n/a | وقت تشغيل، §13 |

يحتوي مجلد `native-decompile` أيضًا، إضافة إلى §7: `coverage.py <repo> <decompiled_root> [--missing OUT.json]` (حصة كل مكتبة من الدوال المفكوكة التي تظهر في فهرس `native-libs/<lib>/src/*.md` ما)، `status.py <repo> <decompiled_root> <plan_full.json>` (يعيد توليد `native-libs/RESTORATION-STATUS.md`)، `plan_full.py <repo> <decompiled_root> <work_dir> [--write-auto]` (يخطط لاستعادة كل دالة غير مغطاة بعد: تحصل الجذوع ذات الاستدعاء الواحد البسيط على فهرس تلقائي حتمي، والباقي يُقطَّع إلى أجزاء مرتبة بالعنوان؛ أما المحركات مفتوحة المصدر مثل `libexecutorch.so` أو `libdav1d.so` أو `libDav1dExo.so` فتُربَط بالمصدر الأصلي upstream بدلًا من ذلك)، `make_source_index.py` (نظرة عامة على استعادة المصدر/فهرس الدوال؛ مُثبَّت على مجلدات research لـ 2.26.49.6)، بالإضافة إلى `RESUME.md`. **تحفظات `apk-rebuild`:** يحتفظ الـ APK المُعاد بناؤه باسم الحزمة لكنه موقَّع بشهادة جديدة، فلا يُثبَّت فوق بناء متجر Play دون إزالة؛ طبقة `lib/` الأصلية تُعاد تعبئتها دون تغيير (مطابقة بايتيًا)؛ المخرجات (بايتات مملوكة) في gitignore؛ تحقق منه أرشيف البحث على 2.26.41.6 (APK موقَّع 175 ميجابايت، 13 dex بالإضافة إلى `libs.so`)، لا على 2.27.2.2. مولِّدات **`docs-export`** للقراءة فقط مقابل أرشيف البحث وحتمية (نفس المدخلات، صفحة مطابقة بايتيًا)؛ مدخل Business في `gen_graphql_page.py` اختياري ويظهر `unknown` عند غياب أصول Business.

---

## 13. خارج نطاق هذه الصفحة

يحتفظ أرشيف البحث لهذا المستودع أيضًا بمجموعة أصغر من أدوات **وقت التشغيل** — مُسجِّلات stanza قائمة على Frida، مُبدِّلات أعلام الميزات، ومسار استرجاع أسماء يُطعِّم تطبيقًا حيًا على جهاز اختبار مُجذَّر — تُستخدَم لعدد محدود من النتائج المحددة في مكان آخر من هذه التقارير (يُصرَّح عنها دائمًا صراحة على هذا النحو، ولا تُعرَض أبدًا كساكنة). لم تُوثَّق عمدًا هنا: تُغطّي هذه الصفحة خط الأنابيب غير المتصل والقابل للتكرار الذي أنتج الجزء الأكبر من أدلة هذا المستودع، بما يتوافق مع ملاحظة "كل التحليل ساكن" في كل تقرير آخر.

---

## الصيانة

تُلخِّص هذه الصفحة الأدوات الموثَّقة في مجلد `Tools/` الخاص بأرشيف البحث. حدِّثها عند تغيّر استخدام أداة أو نتائجها جوهريًا، أو عند إضافة مرحلة جديدة لخط الأنابيب.

مُمدَّدة في 2026-12-31 بدليل RE-وفك-التشفير الخاص بأرشيف البحث (2.26.45.10)، وكتالوج `Tools/` (§11-§12)؛ وتحتفظ ادعاءات الدليل الخاصة ببناء معين بوسم 2.26.45.10. أُعيد التحقق على 2.27.2.2 (2026-12-31): أُعيد فحص أوصاف الأدوات واستخدامها مقابل شجرة `Tools/` في أرشيف البحث؛ والأرقام الخاصة بالإصدار تحمل وسومًا مضمَّنة. لم يُعاد تشغيله على 2.27.2.2: مخرجات `smali-deobfuscator` / `wa-deobfuscate-apk` (§4، §5)، وحالات سجل `wa-decrypt` (§9، دون تغيير في README أرشيف البحث)، ونصوص §10 ذات الاستخدام الواحد.
