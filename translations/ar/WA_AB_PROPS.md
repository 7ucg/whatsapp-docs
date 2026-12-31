<!-- src-sha1: ad99ee8b8b8867ef5b5eff9fa1432369bea49056 -->
# WhatsApp خصائص AB — Full RE Report
**الإصدار:** 2.27.2.2 | **التاريخ:** 2026-12-31
**النطاق:** خصائص AB / أعلام الميزات (feature flags) على Android: معرّفات الأعلام الرقمية وجداول القيم الافتراضية المطبوعة، القارئات المطبوعة وخيارات القراءة، طبقة MobileConfig (Stable IDs، أنواع الوحدات، `params_map_v4_u*`، `MetaConfigFetchMutation`)، IQ مزامنة الخصائص (`xmlns="abt"`: hash، refresh، refresh_id، delta، مفاتيح expo، أوزان العينات)، خصائص مستوى المجموعة، خصائص ما قبل التسجيل، التجارب على الجهاز (دون اتصال)، التخزين على الجهاز، تسجيل التعرّض (exposure)، مسارات التجاوز (override) والتنقيح، العلاقة بمعرّفات الأعلام المذكورة في التقارير الأخرى، فهرس الأعلام حسب المجال، المقارنة مع Baileys

---

## 1. ما هو (تقنيًا)

خصائص AB هي أعلام الميزات التي يتحكم بها الخادم في العميل. يُعرَّف كل علم برقم **config code** فقط (مثل `20548`)؛ ولا يوجد أي اسم للعلم داخل APK. يشحن العميل جدول قيم افتراضية مطبوعًا لكل رمز، ويطلب من الخادم القيم المتجاوِزة عبر IQ، ويخزّن الجواب في SharedPreferences، ويقرأه عبر فئة قارئ مجردة واحدة. تعمل طبقة ثانية مشتقة من Meta (MobileConfig) بجانبها ويمكن أن تصبح مصدر الحقيقة. جميع العبارات مستمدة من التحليل الساكن لـ APK المفكَّك؛ لم يُلتقط شيء على الشبكة. المستويات: **found** = قُرئ في الشيفرة أو البيانات، **inferred** = مستنتج، **unknown** = غير محلول. الأسماء المشوَّشة تختلف من إصدار لآخر. أُعيد حلّ معرّفات 2.26.41.6 في 2.27.2.2 عبر السلاسل وأسماء الحقول والثوابت حيث يعرض الجدول معرّف 2.27.2.2؛ أما المعرّفات المعروضة بتسمية 2.26.41.6 فقط فلم يُعد حلّها وتبقى كمقابض للبناء القديم. نص المتن الذي يذكر معرّف `C...` هو معرّف 2.26.41.6؛ وخريطة المعرّفات في 1 و15.2.

| الطبقة | الاسم في 2.26.41.6 | الاسم في 2.27.2.2 (consumer) | الدور |
|-------|----------------|--------------------------|------|
| أساس القارئ | `C00D` (abstract) | `X/07T` (abstract) | accessors مطبوعة، caches، exposure، مفتاح تبديل MobileConfig |
| المخزن الرئيسي | `C08J` (`extends C00D`، prefs `ab-props`) | `X/07U` (`extends X/07T`؛ Business `X/07H`) | يحمل خرائط القيم الافتراضية الخمس، ويقرأ جميع الأعلام العادية |
| مخزن ما قبل chatd | `C0D9` (prefs `ab-prechatd-props`) | `X/0CI` (`extends X/07T`، السجل `ABPreChatdProps`) | أعلام تُجلب عبر HTTP قبل اتصال الحساب |
| المخزن الخاص | `C0ER` (prefs `ab-private-abprop`) | `X/0Dh` (`extends X/07T`) | قيم التجارب على الجهاز |
| خيارات القراءة | `C00F` (`AbPropsOptions`) | `X/09y` | وضع exposure + تثبيت أول وصول |
| الواصفات المطبوعة | `C054909t` ABPropBoolean، `C055109v` ABPropInt، `C1OT` ABPropFloat، `C055009u` ABPropString، `C055209w` ABPropJson | `X/09d` bool، `X/09f` int، `X/1Ek` float، `X/09e` string، `X/09g` JSON | id + القيمة الافتراضية في موضع الاستدعاء |
| مدير المزامنة | `C0D2` (`ABPropsManager`) | `X/0CC` | التخزين، hash، refresh، النسخ الاحتياطي، تحديث ما قبل chatd |
| الطلب / الاستجابة | `C27646BzW` (الطلب)، `C28894Cgv` (الاستجابة + الخطأ) | `X/NZx` (الطلب)، `X/OYK` (الاستجابة + الخطأ؛ السجل `AbPropProtocolHelper/onReceiveABProps`) | `<iq xmlns="abt">` |
| المُشغِّل | الفرع الافتراضي في `RunnableC48591z1` (السجل `MessageHandler/maybeGetNewAbProps`)، `C1S0` معالج `<... abprops/>` | `X/2Ha` (السجل `MessageHandler/maybeGetNewAbProps`)، `X/18M` (Business `X/17x`، معالج العنصر الابن `abprops`) | متى يُرسل الجلب |
| خصائص المجموعة | `C41861nA` (`GroupAbPropsManager`)، `C502324k` (المُشغِّل)، `C28900Ch1` (الاستجابة) | `X/21R` (`GroupAbPropsManager`)، `X/3x2` (بوابة الجلب، السجل `GroupAbProps/fetchSkip`)، `X/CdJ` (الطلب/الاستجابة، `_lastRefreshHash`)، `X/CPd` (أخطاء العميل) | قيم لكل مجموعة |
| MobileConfig | `C053409d` (factory)، `C054709r` (`InterfaceC054609q`)، `C06510El` (جدول Stable-ID)، `C34081Wt` / `C34091Wu` (lambdas مطبوعة)، `C06460Eg`، `C053809h` (جدول التجاوزات)، `CQN` + `C29448CqB` (الجالب)، `C41251mA` (منسّق الجلب) | `X/08h` (factory، `mc_overrides.json`)، `X/0E0` (جدول Stable-ID)، `X/095` / `X/090` / `X/091` (السياق، جدول التجاوزات، قارئ ملف التجاوزات)، `X/1qN` (الجالب)، `X/1qK` (منسّق الجلب `MobileConfigFetchCoordinatorImpl`)، `X/2Ha` (`onAbPropsFetch`) | محرك مدعوم أصليًا، جلب عبر MEX؛ لم يُعد حلّ lambdas المطبوعة و`C06460Eg` / `C054709r` |
| Exposure | `C42831om`، `BxP`، `C27952CBv`، حدث WAM `C44051qo` (5504) | فئة حدث WAM `X/28u` (5504)؛ لم يُعد حلّ `C42831om` و`BxP` و`C27952CBv` | مفاتيح exposure |
| AB دون اتصال | `C24976ApB`، `C27629BzE`، `C60839RQl`، `ON0` / `ON1` / `C53973OMy`، `ConfigVariable` | `X/Nta` (السجل `abprops-offline-assigned-after-registration-verified`)، `X/Nwc` (سلاسل exposure دون اتصال)، `X/NZZ` (خريطة معلومات المستخدم)؛ لم يُعد حلّ بقية الفئات | إسناد التجارب محليًا |
| المراقبون | `C0NE` (3 callbacks)، 46 منفِّذًا، مثل `CY8` | `X/0Hj` (4 callbacks)، 76 منفِّذًا (عدد grep)، مثل `X/EfM` | يتفاعلون مع القيم المتغيرة |

النقاط الحاسمة:

- فضاء معرّفات الأعلام فضاء رقمي واحد (أقصى معرّف **47771** (تغيّر في 2.27.2.2: كان 39140)، و24,599 معرّفًا له قيمة افتراضية (كان 21,424)). أما `C05Z.A00(n)` و`C1XG.A0I(n)` وأعداد IQ الصحيحة الخاصة بالنوع ومعرّفات WAM فهي فضاءات أرقام مختلفة (القسم 13).
- الأسماء لا تصل إلى العميل أبدًا. لا في جداول القيم الافتراضية، ولا في استجابة المزامنة (`config_code` فقط)، ولا في أي مورد.
- هناك ثلاثة مسارات مزامنة متوازية: `abt` IQ (مستوى المستخدم)، و`abt` IQ مع `group=` (مستوى المجموعة)، وجلب MobileConfig عبر MEX (القسم 4). في 2.27.2.2: لجانب MobileConfig عمليات جلب أكثر من تلك المذكورة هنا (3.3).

---

## 2. نموذج العلم

### 2.1 الأنواع وجداول القيم الافتراضية (found، `C08J`؛ 2.27.2.2: `X/07U`)

تُبنى خمس خرائط غير قابلة للتعديل في مُنشئ `C08J` (`buildKeepingLast`، لذا فإن تكرار puts في الشيفرة المفكَّكة غير ضار). الأعداد هي معرّفات فريدة لكل خريطة. أعمدة 2.26.41.6 هي المعرّفات والأعداد القديمة؛ أما أعمدة 2.27.2.2 فأُعيد عدّها بمرور يتتبّع السجلات (registers) على `X/07U` (bool 19,404، و`true` 1,614، نطاق الرموز 15..47771، المجموع 24,599، found؛ وأعداد int / string / JSON / float من الـ research archive، `Etc/dev-beta-features-2.27.2.2/research/ab-props-defaults.md`):

| النوع | الخريطة (2.27.2.2) | Accessors على `C00D` / `X/07T` (2.27.2.2) | المعرّفات 2.26.41.6 | المعرّفات 2.27.2.2 | مثال |
|------|----------------|------------------------------------------|---------------|--------------|---------|
| bool | `A1A()` / `A1O()` | `A15(id)`، `A18(ABPropBoolean)`، `A0E(...)` / `A1J(id)`، `A1M(09d)`، `A1K(09y, id)` | 16,668 (1,237 قيمتها الافتراضية `true`) | 19,404 (1,614 قيمتها الافتراضية `true`) | `9667` true |
| int | `A1C()` / `A1Q()` | `A0b(id)`، `A0f(ABPropInt)`، `A02(...)` / `A0n(id)`، `A0r(09f)`، `A0o(09y, id)` | 3,530 | 3,898 | `996` 604800 |
| float | `A1B()` / `A1P()` | `A0Z(id)`، `A0a(ABPropFloat)`، `A00(...)` / `A0l(id)`، `A0m(1Ek)` | 177 | 184 | `31535` 0.0 |
| string | `A1E()` / `A1S()` | `A0j(id)`، `A0n(ABPropString)`، `A08(...)` / `A0v(id)`، `A10(09e)`، `A0y(09y, id)` | 867 | 929 | `34350` regex |
| JSON | `A1D()` / `A1R()` | `A0p(id)`، `A0r(ABPropJson)`، `A09(...)` / `A13(id)`، `A15(09g)`، `A14(09y, id)` | 182 | 184 | `21995` `{}` |

لا يوجد معرّف في خريطتين (2.27.2.2: أُعيد الفحص، الخرائط الخمس في `X/07U` منفصلة تمامًا). القراءات الحرفية الساكنة (`A15(n)` و`A0b(n)` و`A0j(n)` و`A0Z(n)` و`A0p(n)`): 16,355 موضع استدعاء في `p000X` و`com` في 2.26.41.6؛ وتُضاف إليها قراءات الواصفات (مواضع الإنشاء: 492 ABPropBoolean، منها 482 متمايزة، و259 ABPropInt، و30 ABPropFloat، و66 ABPropString، و12 ABPropJson). 2.27.2.2 (found، مسح الـ research archive مع rg خاص): 14,308 موضع استدعاء accessor برمز ثابت على 6,840 رمزًا؛ ومواضع المُنشئ المباشرة 907 `09d` و244 `09f` و130 `09e` و21 `09g` و49 `1Ek`، إضافة إلى استدعاءات factory ساكنة (مثل 2,100 `09d` عبر factory واحد `(IZ)`، و985 عبر factory من نوع `(IZZ)`)؛ ويعدّ الـ research archive 5,418 واصفًا على 4,691 رمزًا متمايزًا. عُدَّ البناءان بمرورين مختلفين؛ فالمجاميع ليست فرقًا مقارنًا بالمثل. 13,141 رمزًا افتراضيًا ليس له مرجع برمز ثابت ولا واصف في هذا البناء (الغياب `unknown` وليس "غير مستخدم"). Business `X/07H` مطابق قيمةً بقيمة لـ consumer: الرموز الـ 24,599 نفسها، و0 قيم افتراضية مختلفة (الـ research archive، found).

حلّ القيمة الافتراضية (found، `C00D.A0D`، `A01`):

| الخطوة | القاعدة |
|------|------|
| 1 | قيمة مخزنة مؤقتًا في الذاكرة لهذه العملية |
| 2 | قيمة الخادم المخزنة في prefs `ab-props` تحت المفتاح `String.valueOf(id)` |
| 3 | القيمة الافتراضية من خريطة نوع المعرّف |
| 4 | القيمة الافتراضية في موضع الاستدعاء لواصف ABPropX (فقط عندما لا يكون للخريطة إدخال) |
| 5 | لا شيء: `IllegalArgumentException("Unknown BooleanField: <id>")` (int: `Unknown IntField`) |

لجميع واصفات ABPropBoolean المتمايزة البالغ عددها 482 يوجد المعرّف في الخريطة وتساوي القيمة الافتراضية الإنتاجية للواصف القيمةَ الافتراضية للخريطة. يختلف `debugDefaultValue` في ABPropBoolean عن القيمة الإنتاجية في 182 منها، لكنه لا يُقرأ في أي مكان إلا في `equals` / `hashCode` / `toString` (smali: الحقل `A02` مُشار إليه فقط داخل `09t`؛ وتستخدم accessors المعرّف والقيمة الافتراضية الإنتاجية فقط). ليس له أي أثر وقت التشغيل في هذا البناء.

2.27.2.2 (found): الأمر نفسه. يجد `rg` على كل `smali*` صفر قراءات للحقل `A02` خارج فئة الواصف نفسها لجميع فئات الواصفات الخمس (`X/09d` و`09f` و`09e` و`09g` و`1Ek`)؛ وتستخدم accessors (`A1L` / `A1M` / `A1N`) القيمة الافتراضية الإنتاجية فقط (`A01`). يعدّ الـ research archive 1,108 خاصية يختلف فيها الافتراضي التنقيحي للواصف عن الافتراضي المشحون (1,033 bool من false إلى true، و6 bool من true إلى false، و58 int، و9 string، و2 JSON؛ منها 1,106 برمز >= 25,000)؛ أما رقم 2.26.41.6 (182) فأُخذ على 482 واصف ABPropBoolean متمايزًا فقط، أي على أساس مختلف. لا يزال بلا أثر وقت التشغيل؛ ولا مفتاح تبديل حسب نوع البناء على هذا المسار.

### 2.2 تحليل القيمة عند التخزين (found، `C0D2.A00`؛ 2.27.2.2: `X/0CC.A01`، الفروع المطبوعة الخمسة نفسها عبر `A1O()` / `A1Q()` / `A1P()` / `A1S()` / `A1R()`، ورفض `ABPropsManager/invalid format for config; configCode=` نفسه)

| خريطة المعرّف | يُخزَّن كـ | التحليل |
|---------------|-----------|-------|
| bool | `putBoolean` | `Integer.parseInt(config_value) != 0` (الصيغة على السلك `"1"` / `"0"`) |
| int | `putInt` | `Integer.parseInt` |
| float | `putFloat` | `Float.parseFloat` |
| string | `putString` | كما هو |
| JSON | `putString` | يُتحقق منه بـ `new JSONObject(...)`؛ الفشل يسجّل `ABPropsManager/invalid format for config; configCode=...` ولا تُخزَّن الخاصية |
| معرّف في أي خريطة لا يوجد | `putString` | يُخزَّن كسلسلة؛ والقراءة المطبوعة لمثل هذا المعرّف لا قيمة افتراضية لها وتُلقي استثناءً (2.1 الخطوة 5) |

على خلاف جدول WA Web (تُسقَط الرموز المجهولة)، يحتفظ Android بالرموز المجهولة كسلاسل (found).

### 2.3 خيارات القراءة (found، `C00F` = `AbPropsOptions`؛ 2.27.2.2: `X/09y`، الثوابت `A03` / `A02` / `A06` / `A05` / `A04` بأزواج exposure-mode / first-access نفسها، found؛ سلاسل الأوضاع الثلاث `WITHOUT_EXPOSURE_LOGGING` و`WITH_EXPOSURE_LOGGING` و`WITH_URGENT_EXPOSURE_LOGGING` ما زالت في `X/09y.toString`؛ ومخزن ما قبل chatd `X/0CI` ما زال يعيد `A04` عندما يكون العلم **24317** مفعّلًا وإلا `A03`)

| الثابت | exposureOptions | firstAccessValue | الاستخدام |
|----------|-----------------|------------------|---------|
| `A03` | WITH_EXPOSURE_LOGGING (1) | false | الافتراضي لجميع القراءات العادية (`A15`، `A0b`، ...) |
| `A02` | WITH_EXPOSURE_LOGGING | true | `A19(...)`، `A16`، قراءات bootstrap الخاصة بـ MobileConfig |
| `A06` / `A05` | WITHOUT_EXPOSURE_LOGGING (0) | false / true | يشتقها `A00()` |
| `A04` | WITH_URGENT_EXPOSURE_LOGGING (2) | false | مخزن ما قبل chatd عندما يكون العلم **24317** مفعّلًا |

`firstAccessValue = true` يثبّت أول قيمة تُقرأ في العملية داخل `C00D.A07` (ConcurrentHashMap)؛ والقراءات اللاحقة لذلك المعرّف تعيد القيمة المثبّتة حتى بعد مزامنة (found، `C00D.A0D`، `A0i`). القراءات العادية تستخدم cache `A0P`، الذي يمسحه `A0s()` بعد كل مزامنة.

### 2.4 مسار القراءة ومصدر الحقيقة (found، `C00D.A07` smali؛ أسماء المفاتيح مستنتجة من الاستخدام)

```
read(id)
  ├─ A14() true  (A0E && A0b && !A0S)  and A08 set  and MobileConfig context present
  │      └─► MobileConfig value via C34081Wt/C34091Wu  (Stable ID lookup, C054709r.B6F)
  └─ else
         ├─ legacy value: cache A0P ► prefs "ab-props" ► default map
         └─ if A0E && A0G (shadow): also read MobileConfig and compare (A0C)
```

| الحقل | المصدر | المعنى (inferred) |
|-------|--------|--------------------|
| `A0F` | pref `23048` (bool)، `C08J` فقط | MobileConfig مُهيَّأ لهذا الحساب |
| `A0E` | `A0F` أو pref `27668` (int) > 0 | MobileConfig نشط (`C08J` فقط؛ false لـ `C0D9` و`C0ER`) |
| `A0b` | pref `24896` | MobileConfig هو مصدر الحقيقة |
| `A0S` | pref `25403`، يُعاد قراءته في `A0s()` | تجاوز يعيد إلى المسار القديم |
| `A0G` | pref `22646` | المقارنة الظلية (shadow) مفعّلة |
| `A0c` | pref `38895` == 1 | cache لكل قراءة `A0d` لقيم MobileConfig |
| `A08` | AtomicBoolean، يُضبط في `C054709r.BN4` (تهيئة MobileConfig) | MobileConfig جاهز؛ وعندها فقط يُسلك مسار MobileConfig (found)؛ يُعاد ضبطه في المُنشئ إلى false |

جميع الحقول الستة هي نفسها خصائص AB، وتُقرأ مباشرة من ملف prefs عند الإنشاء (found). يبني الوضع الظلي سجل مقارنة `N25` ويرسل حدث field-stats (`C56612Vl`، القيمة `mobile_config_inconsistent_value`) بعيّنة 1 من كل العلم **22647** (الافتراضي 10) (found). عندما يكون MobileConfig هو المصدر ولا يملك المعرّف Stable ID، تعيد lambda المطبوعة `false` / `0` / `""` مع مصدر القيمة `INVALID_SPECIFIER_MISSING_IN_WA_LOOKUP_MAP`، وليس قيمة خريطة القيم الافتراضية (found في `C34081Wt`؛ الأثر على المعرّفات الـ 70 ذات القيمة الافتراضية فقط inferred).

**2.27.2.2 (found، `X/07T.<init>` و`A1I()`):** منطق المفاتيح لم يتغير في شكله؛ أُعيدت تسمية الحقول وانتقلت بعض المدخلات.

| حقل 2.26.41.6 | حقل 2.27.2.2 | المصدر في 2.27.2.2 |
|-----------------|----------------|--------------------|
| `A0F` | `A0H` | pref `23048` (bool)، فقط عندما يكون المخزن `X/07U` |
| `A0E` | `A0F` | `A0H` أو pref `27668` (int) > 0، لـ `X/07U` فقط (false لـ `X/0CI` و`X/0Dh`) |
| `A0b` | `A0h` | pref `24896` |
| `A0S` | `A0W` (AtomicBoolean) | pref `25403`، يُعاد قراءته في `A16()` |
| `A0G` | `A0I` | pref `22646` (المقارنة الظلية، وسم السجل `WAMCShadowTestingLogger`) |
| `A0c` | `A0i` | pref `38895` == 1 |

`A1I()` = `A0F && A0h && !A0W` (قراءة smali)، وهو الشرط نفسه كما في `A14()` أعلاه. تُقرأ أيضًا في المُنشئ في 2.27.2.2 ولا ترد في نص 2.26.41.6: القيم الصحيحة `42418` / `42419` (الحقلان `A01` / `A00`، لـ `X/07U` فقط)، وقيم bool ‏`43759` (`A0J`) و`46322` (`A0K`، القيمة الافتراضية `true` في الخريطة) و`42714` (`A0E`) و`46642` (`A0G`)؛ المعنى unknown. أما `A08` في جدول 2.26.41.6 (MobileConfig جاهز) فلم يُعد حلّه؛ وللمُنشئ الآن AtomicBooleans اثنان `A0A` / `A0B` إلى جانب `A0W`.

---

## 3. طبقة MobileConfig

### 3.1 Stable IDs (found، `C06510El.A0J`؛ 2.27.2.2: `X/0E0.A00`)

`long[39141]` مفهرس بـ config code، مع 21,380 إدخالًا غير صفري. `C054709r.B6F(id)` يعيد الإدخال (0 = لا شيء). يوجد 21,354 معرّفًا في كلٍّ من خرائط القيم الافتراضية وهذا الجدول؛ و70 معرّفًا في القيم الافتراضية فقط، و26 في Stable-ID فقط.

**2.27.2.2 (found، محلَّل من تعبئات `aput-wide` في `X/0E0`؛ المصفوفة مخصَّصة بـ `0xba9c`):** `long[47772]`، و24,609 إدخالًا غير صفري (مطابق في Business، الـ research archive). يوجد 24,599 معرّفًا في كلٍّ من خرائط القيم الافتراضية وهذا الجدول؛ و**0 في القيم الافتراضية فقط** (كان 70)، و**10 في Stable-ID فقط** (كان 26): 27792 (string/JSON)، 27802 (int)، 27957، 29077، 29774، 31360، 33000، 33045، 35211، 38041 (bool؛ 35211 معرّف GROUP بلا إدخال افتراضي، و33000 يحمل بت bool-true). أُعيد فحص تخطيط الحقول أدناه على الإدخالات الـ 24,609 كلها وهو صحيح: نوع القيمة 1 bool ‏19,412، و2 int ‏3,899، و3 string أو JSON ‏1,114، و4 float ‏184 (دون عدم تطابق مع خرائط القيم الافتراضية)؛ نوع الوحدة 1 SESSIONLESS ‏671، و2 SESSIONBASED ‏23,905، و6 GROUP ‏33؛ فهرس الإعداد `0..23904`، فريد (23,905 قيمة)؛ والبتات 60-63 بالقيمة `2` في 1,615 إدخالًا (جميع المعرّفات الـ 1,614 ذات القيمة الافتراضية true إضافة إلى 33000). لذا فإن أثر "المعرّفات الـ 70 ذات القيم الافتراضية فقط" (3.1 / 2.4) لم يعد ينطبق على هذا البناء.

| البتات | الحقل | الدليل |
|------|-------|----------|
| 0-15 | slot index | `C053809h.A00`: `j & 65535`؛ المعنى inferred |
| 32-47 | config index، `0..20780` (2.27.2.2: `0..23904`)، واحد لكل إدخال بترتيب المعرّفات | `C06460Eg.A00`: `(j >>> 32) & 65535`، `C053409d.A08(int)` (الأسماء: 2.26.41.6؛ أُعيد فحص تخطيط البتات على جدول 2.27.2.2 وليس القارئات) |
| 48-53 | نوع القيمة: 1 bool، 2 int، 3 string أو JSON، 4 float | جدول تقاطعي مع خرائط القيم الافتراضية، دون استثناء (2.27.2.2: أُعيد التشغيل، 0 عدم تطابق) |
| 54-59 | نوع الوحدة: 1 SESSIONLESS (564 معرّفًا)، 2 SESSIONBASED (20,781)، 6 GROUP (35) | جدول تقاطعي؛ القسم 3.2. 2.27.2.2: 671 / 23,905 / 33 |
| 60-63 | القيمة `2` إذا وفقط إذا كانت القيمة الافتراضية لـ bool هي `true` | 1,231 من 1,231 معرّفًا؛ 6 معرّفات ذات قيمة افتراضية true ليس لها Stable ID. 2.27.2.2: 1,614 من 1,614 معرّفًا ذا قيمة افتراضية true، إضافة إلى 33000 (Stable-ID فقط) |

### 3.2 أنواع الوحدات و`params_map_v4_u*` (found؛ قيم 2.27.2.2 في الجدول وأدناه)

يُحمَّل `assets/params_map_v4_u<N>.txt` بواسطة `N3E` حيث `N` = نوع وحدة MobileConfig (`AbstractC24817AmY.A00`): 0 NULL_VALUE، 1 SESSIONLESS، 2 SESSIONBASED، 3 PAGEID، 4 ADMINID، 6 GROUP، 7 FAMILY_DEVICE_ID، 8 FRLID، 9 AD_ACCOUNT_ID، 10 WEARABLE_DEVICE_OWNER_ID (2.27.2.2: مفتاح تبديل أسماء أنواع الوحدات في `X/08h` يضيف 12 GUEST_ID؛ و5 و11 ليسا نوعي وحدة، `%d is not a MobileConfigUnitType`). اللاحقة هي نوع الوحدة، وليست عرض قيمة. تحمل المكتبة الأصلية سلسلة التنسيق نفسها `params_map_v4_u%d.txt` (`libmobileconfig-jni.so`).

| الملف | الوحدة | الإدخالات | مفتاح الإصدار | المعرّفات ضمن نطاق رموز WA |
|------|------|---------|-------------|------------------------------|
| `u1` | SESSIONLESS (قابلة للاستخدام قبل تسجيل الدخول) | 575 (2.27.2.2: 684) | 565 (672) | 564 (671) |
| `u2` | SESSIONBASED | 20,844 (23,988) | 20785 (23914) | 20,781 (23,905) |
| `u4` | ADMINID | 72 (79) | 2 (2) | 0 (المعرّفات 112607..121623، النطاق نفسه في 2.27.2.2) |
| `u6` | GROUP | 35 (33) | 35 (33) | 35 (33) |
| `u12` (جديد في 2.27.2.2) | GUEST_ID | 11 | 1 | 0 (جميع الإدخالات الـ 11 تحمل الرمز 123447) |

القيم بين الأقواس هي 2.27.2.2، محلَّلة من `assets/params_map_v4_u*.txt` (found). الترويسة 30 بايتًا من حقول u16 ثم hash من 32 محرفًا؛ عدد الإدخالات = (حجم الملف - الترويسة) / 8 ويطابق حقل الترويسة 5؛ ومفتاح الإصدار هو حقل الترويسة 4.

الإدخال (8 بايت، قيمتان u32 little-endian، تخطيط الترويسة كما في الملف: magic `v4`، فحص `0x7fff`، مفتاح الإصدار، العدد، hash من 32 محرفًا):

| الحقل | الاستنتاج |
|-------|---------|
| `int2 >> 12` | config code الخاص بـ WA: في `u1`/`u2`/`u6` يطابق جدول Stable-ID (564 / 20,781 / 35 تطابقًا؛ 2.27.2.2: 671 / 23,905 / 33 تطابقًا، وكل رمز ضمن النطاق مطابق) وخرائط القيم الافتراضية؛ والبتات الـ 12 الدنيا تساوي 0 لجميع الإدخالات عدا قلة (2.27.2.2: 12 في `u1`، و76 في `u2`، و77 من 79 في `u4`، و10 من 11 في `u12`) |
| `int1` البتات الـ 16 الدنيا | قناع نوع القيمة: `0x881` bool، `0x1001` int، `0x1801` string/JSON، `0x2001` float (`u2`)؛ البت 15 مضبوط تحديدًا لقيم bool الافتراضية `true` (25 + 1,206 = 1,231؛ 2.27.2.2: 41 في `u1` + 1,574 ضمن النطاق في `u2` = 1,615 = 1,614 قيمة افتراضية true + 33000 Stable-ID فقط). 2.27.2.2: أقنعة `u1` تحمل بتًّا إضافيًا 10 (`0xc81` bool، `0x1401` int، `0x1c01` string/JSON، `0x2401` float، `0x8c81` bool true) |
| `int1 >> 16` | رقم slot متسلسل (inferred) |
| معرّفات `u4` | خارج نطاق رموز WA؛ الغرض unknown |

البتات التسع الدنيا من `int1` تساوي 1 أو 129 فقط؛ وليست معرّف معامل.

معرّفات GROUP الـ 35 (found، 2.26.41.6): 18205, 23245, 23246, 23397, 23398, 24075, 26013, 26269, 26270, 26862, 27009, 27025, 27247, 28357, 28358, 29275, 30905, 30906, 31456, 32501, 33673, 34075, 34277, 34333, 35211, 35227, 35639, 35772, 36156, 36504, 36505, 37523, 37524, 38082, 38083. تغيّر في 2.27.2.2 (found، `params_map_v4_u6.txt` و`X/0E0`): 33 معرّفًا؛ **اختفت 23397 و26269 و26270** (لا قيمة افتراضية ولا Stable ID) و**46220** جديد (int، القيمة الافتراضية 1)؛ والمعرّفات الـ 32 الأخرى دون تغيير. للمعرّف 35211 Stable ID من نوع GROUP لكن بلا إدخال افتراضي (Stable-ID فقط، bool). العلم **18205** يُقرأ لكل مجموعة بواسطة `GroupAbPropsManager` (القسم 4.7).

### 3.3 جلب MobileConfig عبر MEX (found، `CQN`، `C29448CqB`؛ 2.27.2.2: `X/1qN` و`X/HB8` و`X/Ok0`)

طفرة MEX `MetaConfigFetchMutation`، المخطط `whatsapp-android-www`، doc_id **28207206725568030** (2.27.2.2: دون تغيير، doc_id نفسه في ملفي المعرّفات المحفوظة لـ 2.26.49.6 و2.27.2.2، الـ research archive)، الحقل الجذر `xwa2_mobile_config_fetch` (تغيّر في 2.27.2.2: يبني `X/HB8` الطلب بالاسم `MetaConfigFetchMutation` والحقل الجذر `xwa_wa_meta_config_fetch`؛ والسلسلة `xwa2_mobile_config_fetch` غير موجودة في أي مكان من شجرة 2.27.2.2، وما إذا كان الحقل قد أُعيدت تسميته أو أن اسم 2.26.41.6 أُخذ من مصدر آخر unknown). حقول الإدخال المضبوطة في `CQN`: `api_version`، `fetch_type`، `unit_type`، `unit_id`، `device_id`، `query_hash`، `query_string`، `bln_queries`، `mc_debug_id`، `mobile_app_universe_type`؛ وتكون دائمًا null في المسارات المقروءة: `batch_size`، `bln_li_hashes`، `bool_opt_policy`، `contact_point`. السجل: `WAMobileConfigFetcher/fetchWwwConfigs/request unit_type=...`. 2.27.2.2 (found، `X/1qN`): تُضبط أسماء الإدخال نفسها (`api_version`، `fetch_type`، `unit_type`، `unit_id`، `device_id`، `query_hash`، `query_string`، `bln_queries`، `mc_debug_id`، `mobile_app_universe_type`) إضافة إلى حقل `queries`؛ والأسماء الأربعة التي كانت دائمًا null لم تعد ترد كسلاسل في `X/1qN` / `X/HB8`؛ ويطبع سجل الطلب الآن أيضًا `isAuthenticated` و`queriesLen` و`blnQueriesLen`. الاستجابة: blob إعدادات يُسلَّم إلى المدير الأصلي (`onComplete(true, blob)`)، إضافة إلى `ep_refresh_id` و`ab_key`. يُخزَّن `ab_key` كـ `mc_expo:sys:ab_key` (2.27.2.2: السلسلة ما زالت في `X/0CC` و`X/Oj4`).

إضافات 2.27.2.2 (found؛ ولم يُسجَّل في هذا التقرير ما إذا كان كلٌّ منها موجودًا في 2.26.41.6): يحتوي `X/1qN` أيضًا على `GuestMetaConfigFetchMutation` (الحقل الجذر `xwa_wa_guest_meta_config_fetch`، doc_id ‏`29849076458110414`، جديد في فرق الـ research archive بين 2.26.49.6 و2.27.2.2، المتغير `input`؛ يُستخدم في المسار غير المصادَق عليه كما يوحي علم السجل `isAuthenticated`: inferred)، ومسار جلب ثانيًا `fetchErlangConfigs` مع استعلام MEX ‏`MobileConfigFetchQuery` (المخطط `whatsapp-android-mex`، المدخلات `unit_type` ‏`SESSIONBASED` / `SESSIONLESS`، و`fetch_type` مثل `SYNC_FULL`، و`api_version`، و`global_value_hash`، و`client_config_hash`، و`ep_refresh_id`، و`mc_debug_id`؛ السجل `WAMobileConfigFetcher/fetchErlangConfigs/request`)، و`MobileConfigConsistencyLoggingQuery` (`sendConsistencyLogging`)، وجلب QE-info باسم `mobileconfig_qe_info` (`fetchQEInfo`). كما أن `MetaConfigNameFetchMutation` مدرَج في ملفات المعرّفات المحفوظة (الغرض لم يُتتبَّع هنا).

`C41251mA` (`MobileConfigFetchCoordinatorImpl`) يقرر متى يعمل هذا الجلب بعد جلب خصائص AB: ABPropInt **36185** (الافتراضي 0) يختار الخيار: القيمة 2 تنتظر استئناف وضع عدم الاتصال (`waiting for offline resume`)، وكل قيمة أخرى تجلب الآن؛ والقيمة 1 تفحص إصدار الجلب المخزَّن لكل وحدة مقابل إصدار `abprops` (`C054709r.A01`)، وطلب delta يقارن إصدار التطبيق لآخر handle مع `2.26.41.6`. يستدعي `C054709r.CpO` الدالة `updateConfigs`، وسجل callback هو `WAMobileConfigFetcher/updateConfigs() callback: succeeded=`؛ والنجاح يخزّن `last_full_fetch_ms:<unit>:<key>`.

تغيّر في 2.27.2.2 (found، `X/2Ha` و`X/1qK` و`X/OE4`): المنسّق هو `X/1qK` (السجل `MobileConfigFetchCoordinatorImpl/runPendingFetch`، `WAMobileConfigFunctions/maybeRunFetch: fetchPlan=`)؛ والخيار هو واصف ABPropInt ‏`X/0Bt.A0G` (المعرّف **36185**، الافتراضي 0)، يُقرأ في `X/2Ha` (`MobileConfigFetchCoordinatorImpl/onAbPropsFetch option=... mcEpVersion=... abPropsVersion=... abPropsFetch=...`) و`X/1qK`. في `X/2Ha` تسلك القيم **2 و3 و5** فرع `waiting for offline resume` (ثم `offline resume already completed` إذا كانت بوابة استئناف وضع عدم الاتصال قد اكتملت)، وكل قيمة أخرى تسجّل `fetching now`؛ وفي `X/1qK` تُختبر القيم 1 و3 و4 و5، وتتفرع 4 / 5 إضافيًا على factory ‏MobileConfig ‏`X/08h`. المعنى الدقيق لكل قيمة غير محلول. مقارنة إصدار التطبيق في `X/1qK` تستخدم الآن القيمة الحرفية `2.27.2.2`. وسجل callback ‏`updateConfigs` هو `WAMobileConfigFunctions/updateConfigs() callback: succeeded=` (`X/OE4`؛ و`emergencyPushConfigs() callback: succeeded=` في `X/2Ft`)، وليس `WAMobileConfigFetcher/...`؛ ولا يزال `last_full_fetch_ms:` يُكتب في `X/1qK`. خيار مرحلة التهيئة **35778** هو `X/0Bt.A0A`، يُقرأ في `X/09A`.

يحمل stanza `<success>` الخاص بتسجيل الدخول أيضًا `mc_ep_version` (إصدار emergency-push الخاص بـ MobileConfig) بجانب `props` و`abprops` (found، `HandlerThreadC12340b0`؛ 2.27.2.2: يُحلَّل في `X/0fh`، مع تسجيل `X/2Ha` لـ `mcEpVersion`)؛ المستهلك لم يُتتبَّع.

---

## 4. مزامنة الخصائص

### 4.1 الطلب (found، `C27646BzW.A00(boolean force, boolean delta, int refreshId)`؛ 2.27.2.2: `X/NZx.A00(ZZI)V`، أُعيدت قراءة الشكل والقواعد ولم تتغير)

```xml
<iq to="s.whatsapp.net" type="get" id="..." xmlns="abt">
  <props protocol="1" hash="<stored config_hash | empty>" [refresh_id="<last_version>"]/>
</iq>
```

| السمة | القاعدة |
|-----------|------|
| `protocol` | ثابت `1` |
| `hash` | القيمة المخزَّنة `ab_props:sys:config_hash`؛ سلسلة فارغة عند ضبط `force` أو `delta`، أو عند عدم وجود شيء مخزَّن |
| `refresh_id` | فقط عند ضبط `delta` و`refreshId > 0`؛ القيمة = `ab_props:sys:last_version` المخزَّنة |
| send | `MessageClient.A0W(callback, node, id, 220, 32000L)`: عدد IQ الصحيح لنوع الطلب 220، المهلة 32,000 ms |

### 4.2 الاستجابة (found، `C28894Cgv.CFS`؛ 2.27.2.2: `X/OYK`، السجل `AbPropProtocolHelper/onReceiveABProps`؛ أُعيدت قراءة أسماء العناصر والسمات و`ab-props-backup` والافتراضي 86,400 ث والحد الأدنى 600,000 ms ولم تتغير)

```xml
<iq type="result"><props ab_key="..." hash="..." refresh="86400" refresh_id="N" [delta_update="true"]>
  <prop config_code="20548" config_value="1" config_expo_key="..."/>     <!-- one per changed flag -->
  <prop event_code="1094" sampling_weight="N"/>                         <!-- event sampling, no config_code -->
</props><erid>...</erid></iq>
```

| العنصر | المعالجة |
|------|----------|
| `config_code` + `config_value` | تخزين مطبوع وفق 2.2، بمفتاح `String.valueOf(code)` |
| `config_expo_key` | يُخزَّن كـ `<code>_expo_key` عندما يكون غير فارغ وقد خُزِّنت القيمة (مفتاح exposure للتجربة / المجموعة التي ينتمي إليها الحساب؛ صيغة المفتاح unknown) |
| `ab_key` | يُخزَّن `ab_props:sys:config_key`؛ ويُضبط كسمة WAM **4473** (كلتا القناتين) عندما لا يكون MobileConfig هو المصدر |
| `hash` | hash المحتوى للمجموعة كاملة؛ يُخزَّن `ab_props:sys:config_hash`؛ والاستجابة بلا hash وبلا `delta_update` لا تغيّر أي قيم |
| `refresh` | ثوانٍ، الافتراضي 86400؛ يُخزَّن × 1000 ms في `ab_props:sys:refresh`، بحد أدنى 600,000 ms؛ لا يُحدَّث بواسطة delta |
| `refresh_id` | إصدار المجموعة؛ يُخزَّن `ab_props:sys:last_version` (وبعد delta أيضًا) |
| `delta_update="true"` | دمج في prefs الموجودة؛ يُترك hash والمفتاح وrefresh و`last_refresh_time` دون تغيير |
| hash موجود | تُنسخ prefs السابقة إلى `ab-props-backup` (تُمسح أولًا) |
| تحديث كامل (hash موجود، وليس delta) | يُمسح المخزن (مع الإبقاء على `refresh` و`last_exposure_keys`)، وتُكتب جميع الخصائص |
| `event_code` + `sampling_weight` | صفوف بلا `config_code`؛ تُعاد كتابتها في prefs `field-stats-events-sampling` (المفتاح = رمز الحدث، القيمة = الوزن)؛ والرمز **1094** يضبط أيضًا `app_launch_event_sampling_weight` |
| `<erid>` | rid مشفّر: مع تفعيل العلم **3664** يُمسح، ومع تفعيل **6084** وتغيّر القيمة يُخزَّن كـ `encrypted_rid` |

بعد تحديث كامل ناجح: `last_refresh_time` = الآن (ms)، و`fetch_app_version` = `2.26.41.6` (2.27.2.2: القيمة الحرفية في `X/OYK` هي `2.27.2.2`)، وتُعاد ضبط عدّادات الأخطاء، ويُبلَّغ المراقبون (4.8). 2.27.2.2: أُعيدت قراءة بوابة `encrypted_rid` في `X/OYK`: العلم **3664** (`0xe50`) المفعّل يمسحه، والعلم **6084** (`0x17c4`) المفعّل مع قيمة متغيرة يخزّنه، دون تغيير.

### 4.3 المُشغِّلات (found ما لم يُذكر خلاف ذلك)

محدِّدات مواضع 2.27.2.2: تحليل `<success>` الخاص بتسجيل الدخول في `X/0fh` (يقرأ `props` و`abprops` و`mc_ep_version`)، ومقارنة الإصدار وسلاسل السجل `MessageHandler/maybeGetNewAbProps: AB props fetch: versionMismatch:` / `AB Props too old:` في `X/2Ha`، ومعالج العنصر الابن push في `X/18M` (معرّف وسم stanza ‏`0xeb` = 235، وفي Business `X/17x`؛ السجل `MessagingSendMethods/forceFetchABPropsAndMobileConfig/fetch`، وسجل التخطي `.../skip: message sending not ready`). العنصر الابن `push-config` للمعالج نفسه (النوع `gcm`) يفرض استبدال push-token، والعنصر الابن `log` (مع `bug_id` و`is_bug_reporter`) يطلق التقاط تشخيصات على العميل (الـ research archive، found؛ ما يغادر الجهاز unknown).

| المُشغِّل | الشرط |
|---------|-----------|
| تسجيل الدخول `<success abprops="N">` (و`props` و`mc_ep_version` أيضًا) | الإصدار `N` > `last_version` المخزَّن: طلب مع `force` + `delta` + `refresh_id`؛ الوضع DELTA (السجل `versionMismatch`) |
| المسار نفسه | `last_refresh_time + refresh < now`، أو `now < last_refresh_time` (تراجع الساعة؛ الفرع مقروء في smali، والشيفرة المفكَّكة تحذف else): طلب عادي مع hash المخزَّن؛ الوضع FULL (السجل `AB Props too old`) |
| عنصر ابن وارد `<... abprops/>` (يُوجَّه مع العنصرين الابنين `log` و`push-config`؛ العنصر الأب `ib` inferred) | `forceFetchABPropsAndMobileConfig`: `A00(true, false, 0)` (hash فارغ، كامل) عندما يكون إرسال الرسائل جاهزًا؛ ثم MobileConfig `BMu` + `CpO` |
| التسجيل | جلب ما قبل chatd (4.6)؛ إسناد دون اتصال (6) |

### 4.4 فترة التحديث والأخطاء (found)

| العنصر | القيمة |
|------|-------|
| الفترة الافتراضية | `ab_props:sys:refresh` الافتراضي 86,400,000 ms |
| `refresh` من الخادم | ثوانٍ، × 1000، بحد أدنى 600,000 ms |
| رموز الأخطاء المعدودة | 207، 304، 400-503 (`C28894Cgv.Brt`)؛ الرموز الأخرى تسجّل فقط `unknown error code` |
| احتساب إعادة المحاولة | `fetch_attemp_count` +1 لكل خطأ؛ عند 3 يصبح `last_refresh_time` = الآن ويُعاد ضبط العدّاد، فتنتظر المحاولة التالية فترة واحدة |
| آخر خطأ | `ab_props:sys:last_error_code`، يُمسح عند النجاح |
| فشل التسليم (`Bog`) | no-op |

### 4.5 القراءات أثناء نافذة الجلب

يمكن أن يصل `<props>` بعد أن تقرأ الشاشات الأولى الأعلام. القراءة الأولى لمعرّف قبل توفّر البيانات تستخدم القيمة الافتراضية؛ ومع تثبيت `firstAccessValue` (2.3) تبقى القيمة الافتراضية المثبّتة طوال العملية (found)؛ وتنتظر شاشات التسجيل مع مهلة وصول الخصائص عبر الاتصال (سلاسل السجل `RegisterPhoneViewModel/cancelOnlineAbPropsTimeout` و`OnlineAbpropsAsyncStatus`، found؛ مدة الانتظار الدقيقة unknown).

### 4.6 خصائص ما قبل chatd (found، `C44707Jfc`، `C43414Iwr`، `K49`، `C0D2.A08`؛ 2.27.2.2: الطلب `X/O52` (السلاسل `checkPreChatdABProps` و`reg-onboard-abprop-request` و`pref_pre_chatd_ab_hash`)، والمخزن `X/0CI` (`pref_expo_keys`، `ABPreChatdProps`)، ومفاتيح الحالة في `X/0CC`؛ وprefs ‏`pref_pre_chatd_ab_key` و`pref_pre_chatd_ab_next_fetch_time` و`pref_is_blocking_prechatd_exposure` وسلاسل قمع `abprop_exposure` / `ab_prechatd_exposure` (`X/Nqh`) ما زالت موجودة)

قبل اتصال الحساب، يستدعي عميل HTTP الخاص بالتسجيل `checkPreChatdABProps` (`reg-onboard-abprop-request`) مع `ab_hash` (pref `pref_pre_chatd_ab_hash`). تحمل النتيجة hash جديدًا، ومصفوفة JSON باسم `expConfigs` من `{config_code, config_value, config_expo_key}`، و`ab_key`، وتأخيرًا للجلب التالي (`pref_pre_chatd_ab_next_fetch_time` = الآن + التأخير). يمسح `C0D2.A08` مخزن ما قبل chatd (`A04`) ويعيد كتابته بقواعد الطباعة نفسها (2.2) في prefs `ab-prechatd-props`. يُحفظ exposure في `pref_expo_keys` (مصفوفة JSON من `<expo_key>,<timestamp>`) ويُرسل عبر سجل قمع التسجيل (`abprop_exposure` / `ab_prechatd_exposure`، مع `ab_key` من `pref_pre_chatd_ab_key`)، وليس عبر WAM 5504. قراءات ما قبل chatd تستخدم الخيار `A04` (urgent) عندما يكون العلم **24317** مفعّلًا، وإلا `A03`.

### 4.7 خصائص مستوى المجموعة (found، `C41861nA`، `C502324k`، `C28900Ch1`؛ 2.27.2.2: `X/21R` و`X/3x2` و`X/CdJ` و`X/CPd`)

```xml
<iq to="s.whatsapp.net" type="get" xmlns="abt"><props group="<group jid>" hash="<cached | empty>"/></iq>
```

النوع 220 والمهلة 32,000 ms نفسهما كما في 4.1. مصفوفة سمات الطلب فيها إدخالان: `group` و`hash` (smali). البوابة: العلم **16206** (الرئيسي) وفتح محادثة مجموعة (`COK` / `Bnc`)؛ يُتخطّى مع `reason=cacheValid` حتى `_nextRefreshTimeInSeconds`، أو `reason=disabled`. الاستجابة: `hash`، و`refresh` مقيَّد بين 600..604,800 ث (الافتراضي 86,400)، و`refresh_id`، و`<prop config_code config_value config_expo_key>`، مطبوعة بخرائط القيم الافتراضية نفسها (bool وint وfloat، وإلا string). المعرّفات في فضاء المعرّفات المشترك؛ ونوع الوحدة GROUP (3.2) يحدد المعرّفات الـ 35 المخصصة له، والعلم المقروء لمجموعة هو `A04(groupJid, id)`. تعيد القراءات `null` عندما لا تملك المجموعة قيمة مخزَّنة (يعود المستدعي حينها إلى بديل، لم يُتتبَّع). المفاتيح في prefs المجموعة (`groupAbProps`، الاسم inferred من `C00E`): `<jid>_<id>_value`، `<jid>_<id>_exposureKey`، `<jid>_exposureKeysSet`، `<jid>_nextRefreshTimeInSeconds`، `<jid>_lastRefreshHash`. لا يوجد نوع JSON لقيم المجموعة.

2.27.2.2 (found): يُقرأ علم البوابة **16206** في `X/21R` (الثابت `0x3f4e`)، والقراءة لكل مجموعة للعلم **18205** تمرّ عبر `X/21R.A04(groupJid, 0x471d)` من `X/3x2`؛ وسلاسل السجل `GroupAbProps/fetchSkip ... reason=disabled` / `reason=cacheValid nextRefreshTime=` و`GroupAbProps/fetchSend ... cachedHash= isFirstFetch=` و`GroupAbPropsManager/onOfflineResumeCompleted/deferring: group abprops not loaded yet` موجودة؛ و`GroupAbPropsClient/malformedResponse` مع `noPropsChild` / `parseFailed` في `X/CPd`. يظهر مفتاح إضافي في `X/21R`: `<jid>_lastExposureKeyUpdateTime` (long؛ تُحدَّث مفاتيح exposure لمجموعة عندما يمرّ أكثر من 86,400,000 ms منذ ذلك)؛ لم يُسجَّل في قسم 2.26.41.6، وما إذا كان موجودًا حينها unknown. ويحتوي `X/3x2` أيضًا على علامات قمع `group_abprops_blocking_load` و`group_abprops_load_start` و`group_abprops_load_end`.

### 4.8 المراقبون (found)

لدى `C0NE` ثلاثة callbacks: `BhX` قبل كتابة القيم الجديدة (الحدث 34)، و`Bfk` و`C2K` بعدها (الحدثان 33 و32). مثال `CY8` (`PQKeysUploadABPropsObserver`): يتذكر العلم **21198** في `BhX`؛ وإن انتقل من `true` إلى `false` في `Bfk`، يسجّل `PQ_KEYS_UPLOAD_CODE changed from true to false, deleting all kyber prekeys` ويضع `DeleteKyberPreKeysJob` في الطابور. 46 فئة تنفّذ `C0NE` (عدد grep).

تغيّر في 2.27.2.2 (found): الواجهة هي `X/0Hj` مع **أربعة** callbacks (`Bls` و`Bn2` و`BpC` و`CDM`)، تُوزَّع من مفتاح تبديل أحداث في `X/HHn`؛ و76 فئة تنفّذها (عدد grep). يتذكر `X/EfM` (`PQKeysUploadABPropsObserver`، العلم نفسه **21198** = `0x52ce`) العلم في `BpC` (قبل الكتابة) ويقارن في `Bn2` (بعدها)، ثم يسجّل السلسلة نفسها ويضع `DeleteKyberPreKeysJob` في الطابور؛ أما `Bls` لديه فهو افتراضي no-op. لم يُحَلّ أي الأحداث يقابل `Bls` / `CDM`.

---

## 5. التخزين على الجهاز

| ملف / مفتاح Prefs | المحتوى |
|-----------------|---------|
| `ab-props` (`C08J`، `C0D2.A00`؛ 2.27.2.2: يكتبه `X/0CC` / `X/OYK`، ويقرأه `X/07U`) | قيمة `<id>`، و`<id>_expo_key`، ومفاتيح `ab_props:sys:*` أدناه |
| `ab_props:sys:config_hash`، `config_key`، `last_version`، `refresh`، `last_refresh_time`، `fetch_app_version`، `fetch_attemp_count`، `last_error_code` | حالة المزامنة |
| `ab_props:sys:last_exposure_keys` (مجموعة سلاسل)، `last_daily_expo_key_update` | حالة exposure |
| `ab_props:sys:private_experimentation_id` | معرّف عشوائي للتجارب على الجهاز (6) |
| `ab_offline_props:offline_exposure_strings`، `ab_offline_props:offline_exposure_hash_strings` | exposure للتجارب دون اتصال (في `ab-props`) |
| `ab-props-backup` | نسخة من المخزن السابق، تُعاد كتابتها عند كل تحديث كامل. 2.27.2.2 (found للسلاسل، الـ research archive للتبديل): استرداد حلقة الانهيار `X/0A6` (السلاسل `ForegroundAppCrashLoop` و`BackgroundAppCrashLoop`، والملف `crash_counter`، و pref ‏`mc_instacrash_recovery_enabled` الافتراضي false، و`mc_instacrash_recovery_pending`) و`X/NWi` يستعيدان هذه النسخة فوق `ab-props` دون رحلة إلى الخادم؛ ومصدر قيمة `mc_instacrash_recovery_enabled` inferred، لم يُتتبَّع |
| `ab-prechatd-props` | قيم ما قبل chatd إضافة إلى `pref_expo_keys` |
| `ab-private-abprop` | `last_read_time_ms` (يُحدَّث مرة كل ساعة كحد أقصى) والقيم الخاصة |
| `mc_expo:sys:ab_key`، `mc_expo:sys:last_exposure_keys`، `mc_expo:sys:last_exposure_keys_without_logging` | حالة exposure من جانب MobileConfig |
| `ab_props:hash_v2` (2.27.2.2: `X/19P` و`X/1fy`) | pref من نوع string في عائلة `ab-props`؛ الغرض لم يُتتبَّع (جديد في هذا التقرير، وما إذا كان موجودًا في 2.26.41.6 unknown) |
| `field-stats-events-sampling` | رمز الحدث إلى وزن العيّنة |
| `groupAbProps` | قيم المجموعات (4.7)؛ ويضيف 2.27.2.2 `<jid>_lastExposureKeyUpdateTime` |
| `<dataDir>/mobileconfig/mc_overrides.json`، `id_name_mapping.json` | جدول تجاوزات MobileConfig، وخريطة المعرّف-الاسم (أسماء الملفات found في `C053409d`؛ غير موجودة في APK؛ 2.27.2.2: `mc_overrides.json` في `X/08h` و`X/08j` و`X/0DG`، و`id_name_mapping` في `X/08h`، والملفات ما زالت غير مشحونة) |
| `pref_pre_chatd_ab_hash`، `pref_pre_chatd_ab_key`، `pref_pre_chatd_ab_next_fetch_time`، `pref_is_blocking_prechatd_exposure` | حالة ما قبل chatd (prefs التسجيل) |

(2.27.2.2: أُعيد العثور على `ab_props:sys:last_error_code` و`fetch_app_version` و`last_daily_expo_key_update` (`X/23P`) و`private_experimentation_id` كسلاسل؛ و`fetch_attemp_count` و`last_refresh_time` و`refresh` و`config_hash` و`config_key` و`last_version` و`last_exposure_keys` في `X/OYK` / `X/0CC`.)

تُفتح جميع الملفات عبر `C00S.A05(name)` (مقبض `SharedPreferences` في دليل البيانات الخاص بالتطبيق)؛ ولم يُفحص ما إذا كان هذا المصنع يضيف تشفيرًا أو تعتيمًا (unknown).

---

## 6. Exposure والتجارب والمجموعات

### 6.1 تسجيل Exposure (found)

| الخطوة | التفصيل |
|------|--------|
| 1 | قراءة مع تسجيل exposure (2.3) تستدعي `A0B(options, this, "<id>_expo_key")` -> `A12` |
| 2 | مفتاح expo غير فارغ لم يكن بعدُ في `last_exposure_keys`: يُضاف ويُحفظ |
| 3 | المخزن الرئيسي: `C42831om.A01` ينشر حدث WAM **5504** `WamWefrClientExposure` (`wam_wefr_client_exposure`)، مع debounce لا يقل عن ثانية واحدة؛ و`BxP` يستدعي وقت تشغيل WAM (`C0D6.CYl(value, 5029, ...)`؛ "attribute" inferred من شكل الاستدعاء) مع المفاتيح المربوطة بفواصل (دمج لكل مصدر عندما يكون العلم **31830** مفعّلًا) |
| 4 | بعد مزامنة كاملة تبقى في المجموعة فقط المفاتيح التي لا تزال الاستجابة الجديدة تحملها |
| 5 | إعادة الإرسال اليومية: عند callback التحول إلى المقدمة `A0A0.BvR`، إذا مرّ أكثر من 24 ساعة منذ `last_daily_expo_key_update` (`sent_with_daily` = true) |
| 6 | ما قبل chatd: خيط النبض `C27952CBv` يرسل سجل القمع (4.6)؛ ووضع URGENT يُطلقه فورًا |

حقول WAM 5504 (أسماء Falco): `dedup_key`، `device_exp_id`، `exposure_key`، `from_metaconfig`، `sent_with_daily`. 2.27.2.2 (found): فئة الحدث هي `X/28u` (المعرّف `0x1580` = 5504، `wam_wefr_client_exposure`، `WamWefrClientExposure {`)؛ ويسرد تسلسلها تسعة حقول، الخمسة أعلاه إضافة إلى `canonical_ent_last_validation_ts_ms` و`guest_id` و`is_canonical_ent_present` و`user_lid`؛ والأسماء الأربعة الإضافية ليست في نص 2.26.41.6، وما إذا كانت موجودة حينها unknown. مدير مجموعة مفاتيح exposure هو `X/23P` (المفاتيح مربوطة بفواصل، وإعادة الإرسال اليومية عندما يمرّ أكثر من 86,400,000 ms منذ `ab_props:sys:last_daily_expo_key_update`، و`mc_expo:sys:last_exposure_keys`)؛ والشيفرة التي تستخدم سمة WAM ‏5029 والعلم **31830** في `X/MKh` (كلا الثابتين موجود؛ وسمة **4473** في `X/OYK`)؛ ويظهر `device_exp_id` في `X/ZBp`. الخطوات 1 و4 و6 أعلاه لم يُعد تتبعها في 2.27.2.2. `device_exp_id` سلسلة مشتقة من كائن هوية الجهاز (`C09E.A0J().A03()`)؛ الاشتقاق لم يُتتبَّع (unknown).

### 6.2 معرّفات التجارب والمجموعات

| المعرّف | الموضع | المعنى |
|----|-------|---------|
| `config_expo_key` | لكل `<prop>` | مفتاح exposure لذراع التجربة؛ معتَّم بالنسبة للعميل، يُقارَن ويُسجَّل فقط |
| `ab_key` | سمة `<props>` | مفتاح المجموعة المسندة كاملة؛ سمة WAM 4473 |
| `refresh_id` | سمة `<props>` | إصدار المجموعة؛ يُقارَن مع `abprops` في `<success>` الخاص بتسجيل الدخول |
| `hash` | سمة `<props>` | hash المحتوى المستخدم لـ "لا تغيير" |
| `private_experimentation_id` | محلي | معرّف عشوائي يُستخدم كوحدة للتجارب على الجهاز |
| `device_id`، `unit_id` | جلب MEX | هوية وحدة MobileConfig |

الاستهداف من جانب الخادم (البلد، الشريحة، النسبة المئوية) غير مرئي؛ لا يرى العميل سوى القيم الناتجة (unknown).

### 6.3 أوزان العيّنات (found)

صفوف `<prop event_code sampling_weight>` تغذّي مسجِّل field-stats: وزن عيّنة 1 من N لكل حدث. الحدث **1094** (إطلاق التطبيق) يُعكَس إلى `app_launch_event_sampling_weight`. المفتاح هو رمز حدث WAM، وليس معرّف علم.

---

## 7. التقييم المحلي والتجاوزات ومسارات التنقيح

### 7.1 AB دون اتصال (found، `C24976ApB`، `C27629BzE`، `C60839RQl`؛ 2.27.2.2: أُعيد حلّه جزئيًا، انظر نهاية هذا القسم)

التجارب المُجمَّعة داخل APK (`C60839RQl.A00`، قائمة `ON0` -> `ON1` -> `C53973OMy` -> `ConfigVariable{id, name, value, type}`) تُقيَّم مقابل خريطة معلومات مستخدم محلية وتُكتب في مخزن `ab-props` بقواعد الطباعة نفسها. يجوز للشروط (شجرة `RM2`) استخدام الخصائص `platform` و`app_version` و`app_build` و`release_channel` و`os_version` فقط (`C0ER.A0B`). مفاتيح معلومات المستخدم: `device_id`، `app_build`، `release_channel`، `app_version`، `os_version`، `platform`، `country` (بلد SIM)، `private_experimentation_id`. في هذا الإصدار التجريبي، `app_build` و`release_channel` هما الثابت `beta`. عند الإسناد تُزال مفاتيح المزامنة (`config_hash`، `last_refresh_time`، `fetch_app_version`، `last_version`) ليكون الجلب التالي عبر الاتصال كاملًا، ويُطلَق سجل حرج `abprops-offline-assigned-after-registration-verified` عندما يحدث الإسناد مع `registration_state == 3`. تعريفات التجارب غير مُعدَّدة هنا (unknown).

2.27.2.2 (found): تُبنى خريطة معلومات المستخدم في `X/NZZ` بالمفاتيح نفسها (`device_id`، `app_build`، `release_channel`، `app_version`، `os_version`، `platform`، `country`، و`private_experimentation_id` المقروء من `ab_props:sys:private_experimentation_id`)؛ ولا يزال `app_build` و`release_channel` القيمة الحرفية `beta`، و`app_version` القيمة الحرفية `2.27.2.2`؛ وعندما تساوي خاصية النظام `fb.report_source` القيمة `jest_e2e` يُستبدل `device_id` بـ UUID اختباري ثابت حرفي. ولا تزال شيفرة الإسناد `X/Nta` تسجّل `abprops-offline-assigned-after-registration-verified`، وتزيل `config_hash` و`last_refresh_time` و`fetch_app_version` و`last_version`، وتكتب `ab_offline_props:offline_exposure_strings` / `offline_exposure_hash_strings`؛ ويبني `X/Nwc` معاملات AB دون اتصال في قمع التسجيل (`exposure` و`exp_hash` و`metrics`، إضافة إلى سمات الاتصال مثل `is_wifi` و`is_vpn` و`client_mcc`). أما فئات تعريف التجارب (`C60839RQl` وسلسلة `ON0` / `ON1`) فلم يُعد حلّها.

2.27.2.2، مسار منفصل (found، `com.whatsapp.infra.privateexp.PrivateABExpFetcher`؛ يصفه الـ research archive بأنه إسناد تجارب خاصة يحافظ على الخصوصية بجانب الخصائص العادية): يزامن `fetchAndAssignIfNeeded` عوالم التجارب الخاصة فقط عندما يكون `last_fetch_time_ms` أقدم من فترة يحددها الخادم (الفترة <= 0 تعني "التجربة الخاصة غير مفعّلة") وقد قُرئت خاصية AB خاصة خلال آخر 7 أيام (`last_read_time_ms` في `ab-private-abprop`، النافذة `0x240c8400` ms = 604,800,000)؛ ويرسل `sync_request_id` و`sync_time_delay_min` و`encrypted_rid`، ويسجّل الرموز المسندة في `ab_private_props:sys:last_assigned_codes`، ويحدّ عدد العوالم (`universe_count_exceeded:`)، ويحتفظ بمفاتيح `pe_integrity_<...>_state`؛ وفئة API هي `PrivateExperimentConfigApi` (`fetchPrivateUniverses`). وما إذا كان هذا المسار موجودًا في 2.26.41.6 unknown؛ وجانب الخادم ومحتوى التجارب غير مرئيين.

### 7.2 تجاوزات MobileConfig (found، الأثر inferred)

يحمّل `C053809h` الملف `mc_overrides.json` (`hasOverridesFile`، `boolOverrideForParam`، `intOverrideForParam`، `stringOverrideForParam`، `doubleOverrideForParam`، مفهرسة بـ Stable ID المعبّأ بـ 64 بت)، ويعيده `C053409d.getOrCreateOverridesTable` إلى المحرك. تنطبق التجاوزات على مسار MobileConfig فقط، وليس على مسار prefs القديم. ما إذا كان المحرك يستشير الجدول في بناء release unknown؛ ولا دليل على اختبار وقت التشغيل.

2.27.2.2 (found، `X/08h` و`X/095` و`X/090` و`X/091`): الملف هو `<dataDir>/mobileconfig/mc_overrides.json` (`X/08h`)؛ يحلّله `X/091` (كائن JSON بترميز UTF-8، تُبتلع الأخطاء)، ويسأل السياق `X/095` جدول التجاوزات (`hasBoolOverrideForParam` ونظائره int / double / string) قبل قيمة MobileConfig، ويوسم أي إصابة بمصدر القيمة `OVERRIDE`. أي أن جانب القراءة يستشير الجدول فعلًا في بناء release هذا عندما يوجد الملف (found)؛ ولا يُشحن أي ملف ولا يوجد كاتب في شيفرة التطبيق: الدوال الأصلية `updateOverrideForBool` / `Int` / `Double` / `String` / `QE` و`removeAllOverrides` و`setSandboxURL` لها تصريحات فقط دون مستدعٍ Java (rg، found)؛ ومن يستطيع إنشاء الملف في تثبيت إنتاجي يبقى unknown (المسار الخاص بالتطبيق يجعله غير قابل للوصول من تطبيقات أخرى دون root، inferred). كما يسجّل `X/08h` callback ليُعاد قراءة الملف عند تغيّره (`onOverridesFileUpdated`).

### 7.3 رابط `override-abprops` العميق (found)

مضيف manifest ‏`whatsapp-consumer://override-abprops` (اسم مستعار مُصدَّر لـ `DeepLinkActivity`). يربطه `IJB` بمعرّف الوجهة 154 (2.27.2.2: يربط `X/Hsh` المضيف بمعرّف المسار `0x9a` = 154؛ وفي Business `whatsapp-smb://override-abprops`). تحلل `DeepLinkActivity.A0w` مقطع المسار `bugbash` ومعاملات الاستعلام `feature_name` و`feature_id` و`category` و`min_app_version` و`ready_to_test_time` و`variants` (مصفوفة JSON بصيغة base64 من `{label, abprops:[{abprop_key, abprop_value}]}`) إلى `BugBashSession` / `BugBashVariant`. يوجد سبب خطأ `abprop_override_not_allowed`. لم يُعثر على شيفرة تكتب `abprop_key` / `abprop_value` في أي مخزن خصائص: `BugBashVariant` مُشار إليه فقط من المحلل والمسلسِل الخاص به، و`bugbash_session` يُقرأ فقط (`C51723Mxj`). شرط البوابة ومسار التطبيق unknown.

تغيّر في 2.27.2.2 (found، `DeepLinkActivity` و`X/JLQ` و`X/Jx9` و`X/JMp`): يصرّح manifest أيضًا بالمضيف العادي `whatsapp://bugbash`. معاملات الاستعلام هي `feature_id` و`feature_name` و`category` و`variants` ومصفوفة JSON باسم `min_versions` من `{platform, build_type, min_version}` (تحل محل `min_app_version`؛ ولم يعد `ready_to_test_time` سلسلة في `DeepLinkActivity`). تقارن البوابة الإدخال الخاص بالمنصة `android` ونوع البناء `beta` (كلاهما حرفي) مع إصدار التطبيق الحرفي `2.27.2.2`؛ وتُطابَق أسباب الفشل مع سلاسل منها `abprop_override_not_allowed`، ولم تُتتبَّع الحالة التي تنتج هذا السبب بالضبط. نموذج الجلسة `com.whatsapp.bugbash.BugBashSession(featureName, featureId, category, minVersions, variants)` و`BugBashVariant(name, abProps)` و`BugBashMinVersion(platform, buildType, minVersion)`؛ ويحتفظ المخزن `X/JLQ` بـ `session` و`active` و`selected_variant_index` و`variant_applied`؛ واسم مهمة التطبيق هو `bugbash_variant_override` (`X/Jx9`، `X/JMp`). `BugBashVariant.abProps` لا تقرؤه أي شيفرة خارج حزمة bugbash وخطوة التطبيق تمرّ عبر `Optional` محقون (الـ research archive، found؛ والكاتب المفقود inferred أنه وحدة داخلية محذوفة). لذا فإن التجاوز نفسه لا يزال غير مُثبَت وصوله إلى أي مخزن خصائص. موجود أيضًا: رابط بوابة داخلية لـ Meta يُبنى في `X/JMp`، وفئات إبلاغ الأخطاء داخل التطبيق التي تشير إلى الجلسة.

### 7.4 أخرى

| المسار | التفصيل |
|------|--------|
| ABPropBoolean `debugDefaultValue` | مُعلَن (182 تختلف؛ 2.27.2.2: 1,108 على جميع أنواع الواصفات)، لا يُقرأ أبدًا (2.1) |
| واجهة التنقيح | `com.whatsapp.backup.debugscreen.BackupAbPropsUiState` (اسم الفئة فقط، شاشة تنقيح النسخ الاحتياطي؛ 2.27.2.2: سلسلة في `X/K1u`) |
| محاكاة أعلام Aura (2.27.2.2، found) | تعرض `AuraActivity` قائمة "Aura Flags" فقط عندما يكون `X/1Hh.A00` صحيحًا، أي عندما يساوي علم int ‏**25543** القيمة 16767 (الافتراضي 0 في الخريطة)؛ وتكتب `AuraFlagsBottomSheet` قيم bool ‏`flag_override_<benefitId>` في prefs ‏`aura_flags_prefs` تتجاوز البوابة الحقيقية عندما يكون علم المحاكاة **26086** (bool، الافتراضي false) مفعّلًا (الـ research archive، found؛ جانب القراءة لم يُعد قراءته هنا) |
| أعلام المختبِرين الداخليين (2.27.2.2، found بواسطة الـ research archive) | العلم **12978** (bool false) يُقرأ في 26 موضعًا برمز ثابت (`wamo.*`، الإبلاغ عن الأخطاء داخل التطبيق، تهيئة الجهاز المرافق)؛ و**2945** (bool false) يتحكم في IQ ‏`get-country-override` وأحد ثلاثة مدخلات `is_tester`؛ وأسماء `IS_EMPLOYEE_ACCOUNT` / `IS_INTERNAL_TESTER` من الفهرس القديم لـ 2.26.35.8 (inferred لهذا البناء). القائمة الكاملة: `Etc/dev-beta-features-2.27.2.2/research/ab-props-defaults.md` القسم 5 |
| تجاوزات خصائص النظام (2.27.2.2، found بواسطة الـ research archive) | يقرأ `X/05i` الفئة `android.os.SystemProperties` بالانعكاس (reflection)؛ و`debug.wa.parallel_export_override` يستبدل قيمة واصف AB واحد، و`fb.report_source=jest_e2e` يفرض معرّف جهاز ثابتًا في خريطة طلب AB (7.1) |
| محلل الأداء لكل قراءة | prefs `31165` (int) و`32010` (bool) تغذّيان `C00D.A0H/A0I/A0J` وفئة عدّاد (`Pr8`)؛ الغرض غير محلول |

---

## 8. معرّفات الأعلام المذكورة في التقارير الأخرى (تم التحقق في 2.26.41.6؛ وأُعيد التحقق في 2.27.2.2)

بُحث عن كل معرّف في خرائط القيم الافتراضية وجدول Stable-ID. الأنواع هي أنواع الخرائط. 2.27.2.2 (found): أُعيد البحث عن كل معرّف أدناه في خرائط `X/07U` و`X/0E0` بالنتائج المذكورة هنا؛ جميع القيم الافتراضية والأنواع دون تغيير إلا حيث يُشار، وكل المعرّفات التي كانت موجودة في 2.26.41.6 لا تزال لها قيمة افتراضية وStable ID (الوحدات: كلها SESSIONBASED عدا 24317 SESSIONLESS ومعرّفات GROUP).

| التقرير | النتيجة |
|--------|--------|
| `WA_BAN_SYSTEM_DEEP_EN.md` | 11061، 11064، 11065 (int 86400)، 12709، 16349، 19793، 19893، 26697، 27269، 14837، 25631 موجودة، bool قيمتها الافتراضية false؛ 12840 و20278 خريطتا **JSON** (القيم الافتراضية تتطابق)؛ 31535 / 31536 من نوع **float**، القيمة الافتراضية 0.0. **34166 ليس علمًا**: لا قيمة افتراضية، ولا Stable ID؛ `ContactInfoActivity.A0K = C1XG.A0I(34166)` هو معرّف حقن (الجيران 34165 و34168 و34169 من النوع نفسه). 2923 غائب (كما ورد) |
| `WA_TCTOKEN_CSTOKEN.md` | جميع المعرّفات الـ 16 موجودة؛ القيم الافتراضية: 996 / 865 / 26897 = 604800، 997 / 909 = 4، 3802 / 22012 = 26، 4063 = 0، 20606 = 2000، وجميع معرّفات bool قيمتها false. `299` هو عدد IQ الصحيح لنوع الطلب الخاص بـ IQ رمز الخصوصية، وليس علمًا |
| `WA_META_AI.md` | 25119، 26189، 27083، 37227، 37852، 37054 bool false؛ **26190 هو JSON**، القيمة الافتراضية `""` |
| `WA_USERNAME.md` | جميع المعرّفات الـ 18 موجودة بالقيم الافتراضية الموثّقة؛ **34350 إدخال خريطة string** (regex)، **21995 إدخال خريطة JSON** |
| `WA_USYNC.md` | جميع معرّفات الأعلام الـ 21 موجودة بالقيم الافتراضية الموثّقة (730 = 35، 471 = 1140، 9667 / 33609 / 20988 = true) |

يظهر فضاء الرموز نفسه على WA Web: بالنسبة لـ 11 اسم خاصية معروفًا من جدول خصائص WA Web العام، يملك إدخال Android الرمز والنوع والقيمة الافتراضية نفسها (مثل 22797 JSON `{}`، 32276 string `info_card, list_card`، 26270 int 1209600، 35639 int -1، 12539 bool true، 25071 / 1133 / 23245 / 28357 / 27009 / 6939 bool false) (found من جهة Android، inferred بالنسبة لـ "الخاصية نفسها"). المعرّفات الخاصة بـ Web فقط (3042، 30590، 24037، 25322) ليس لها قيمة افتراضية في Android. 12 من أصل 16 معرّف مستوى مجموعة في Web هي معرّفات وحدة GROUP في Android (3.2). تغيّر في 2.27.2.2 (found من جهة Android): **32276** أصبح الآن `info_card, list_card, choices, confirmation` (يسجّل الـ research archive الافتراضي في 2.26.49.6 بصيغة `info_card, list_card, choices, confirmation, steps`، أي أن `steps` أُسقطت؛ وقيمة 2.26.41.6 في هذا التقرير تُنقل كما كُتبت)؛ و**26270 لم يعد موجودًا** (لا قيمة افتراضية، ولا Stable ID، ولم يعد معرّف GROUP)، وكذلك 23397 و26269؛ و22797 و35639 و12539 و25071 و1133 و23245 و28357 و27009 و6939 دون تغيير؛ والمعرّفات الأربعة الخاصة بـ Web فقط ما زالت بلا قيمة افتراضية في Android. عدد "12 من 16" لم يُعد حسابه (لقطة Web لم تُحدَّث؛ يبقى بين 9 و12 منها بعد تغيّر مجموعة GROUP: أيها unknown).

---

## 9. التسمية والفئات

| الموضوع | الاستنتاج |
|-------|---------|
| الأسماء | لم يُعثر على جدول أسماء مقروء في dex أو assets (بحث عن اسمي علمين قديمين معروفين طابق سلاسل السجل فقط)؛ و`id_name_mapping.json` مجرد اسم ملف وقت التشغيل في `C053409d` (2.27.2.2: ما زال مجرد سلسلة في `X/08h`، found). يربط الـ research archive الرموز بفهرس الأسماء القديم لـ 2.26.35.8: 10,753 من 24,599 رمزًا (43.7%) تحصل على اسم، و13,846 تبقى بلا اسم، و2,923 من أصل 13,676 رمزًا في الفهرس لم تعد في الخرائط؛ هذه الأسماء inferred لـ 2.27.2.2، وليست مقروءة من البناء |
| الأسماء في السجلات | بعض سلاسل السجل تعيد استخدام أسماء: `PQ_KEYS_UPLOAD_CODE` (21198)، `abprop_override_not_allowed`؛ والأسماء من الإصدارات الأقدم أو من WA Web هي الطريق الوحيد إلى الدلالات |
| الفئات | لا حقل فئة. تأتي البنية من نوع الوحدة (SESSIONLESS 564، SESSIONBASED 20,781، GROUP 35) ونوع القيمة. 2.27.2.2: SESSIONLESS 671، SESSIONBASED 23,905، GROUP 33 |
| الأكثر قراءة | المعرّفات الحرفية الأكثر قراءة: **20548** (bool true، 511 موضعًا)، **9970** (false، 312)، **1107** (false، 151)، **12267** (true، 147)، **1600** (string `{"allowed_product_type":"none"}`، 146)، **27008** (false، 104)، **13989** (int 7، 87). الدلالات غير محلولة. 2.27.2.2 (found، مسح خاص يتتبّع السجلات، استدعاءات accessor برمز ثابت فقط): هذه الأعداد **غير قابلة لإعادة الإنتاج**؛ لـ 20548 موضعان، ولـ 9970 خمسة، ولـ 1107 سبعة، ولـ 12267 خمسة، ولـ 1600 موضعان، ولـ 27008 أحد عشر، وأعلى عدد لأي رمز 29، لذا فإن أرقام 2.26.41.6 تعتمد على الطريقة ولا ينبغي مقارنتها. أعلى الرموز في 2.27.2.2: **4746** (bool true، 29 موضعًا)، **12978** (false، 26)، **18970** (false، 26)، **22957** (false، 26)، **22221** (false، 23)، **36827** (false، 23)، **13886** (false، 23)، **6084** (false، 22)؛ و112 رمزًا لها 10 مواضع أو أكثر. الأسماء، حيث يملك الفهرس القديم اسمًا، inferred (4746 `USERNAME_CONTACT_DISPLAY`، 12978 `IS_EMPLOYEE_ACCOUNT`، 13886 `WAMO_IS_INTERNAL_TESTER`، 6084 `QPL_ENCRYPTED_RID_CONFIG`)؛ و36827 بلا اسم قديم |

---

## 10. فهرس الأعلام حسب المجال (القيم الافتراضية found في `C08J`؛ الاستخدام مقروء من التقارير الأخرى وأُعيد فحصه هنا؛ 2.27.2.2: أُعيدت قراءة القيم الافتراضية وأنواع كل علم أدناه في `X/07U`، دون تغيير إلا حيث يُشار)

### 10.1 المزامنة وبنية MobileConfig التحتية

| العلم | النوع | الافتراضي | ما يتحكم به |
|------|------|---------|----------|
| **23048** | bool | false | MobileConfig مُهيَّأ (`A0F`؛ 2.27.2.2: الحقل `A0H`) |
| **27668** | int | 0 | `AbstractC06100Cm.A0E`؛ > 0 يفعّل MobileConfig (`A0E`؛ 2.27.2.2: الحقل `A0F`) |
| **24896** | bool | false | MobileConfig هو مصدر الحقيقة (inferred) |
| **25403** | bool | false | العودة إلى المصدر القديم (inferred) |
| **22646** | bool | false | المقارنة الظلية |
| **22647** | int | 10 | معدل أخذ عيّنات سجل الظل |
| **38895** | int | 0 | `== 1`: cache MobileConfig لكل قراءة |
| **26524**، **28443**، **30441**، **30556** | bool | false | خيارات factory الخاصة بـ MobileConfig (`CbW`، `BMu`). 2.27.2.2: تُقرأ 26524 و28443 و30441 و26640 في `X/07T.A19()` (وقراءات جديدة هناك أيضًا: المعرّفان 44597 و44598)؛ و28443 و30441 أيضًا في `X/09A`؛ و30556 لم يُحدَّد موضعه |
| **26525** | int | 600 | خيار factory الخاص بـ MobileConfig (`CbW`)، الوحدة غير محلولة (2.27.2.2: يُقرأ في `X/07T.A19()` و`X/09A`) |
| **26640** | bool | false | معامل تهيئة MobileConfig (`BN4`) |
| **35778** / **36185** | int | 0 | مرحلة التهيئة / خيار توقيت الجلب (`C054709r.APn`، `C41251mA.A00`؛ 2.27.2.2: `X/0Bt.A0A` يُقرأ في `X/09A`، و`X/0Bt.A0G` يُقرأ في `X/2Ha` و`X/1qK`) |
| **24317** | bool (SESSIONLESS) | false | قراءات ما قبل chatd تستخدم urgent exposure |
| **31830** | bool | false | دمج لكل مصدر لسمة exposure رقم 5029 |
| **16206** | bool | false | البوابة الرئيسية لخصائص المجموعة |
| **18205** | bool (GROUP) | false | قراءة لكل مجموعة في `GroupAbPropsManager` |
| **3664** / **6084** | bool | false | مسح / ضبط `encrypted_rid` |
| **21198** | bool | false | `PQ_KEYS_UPLOAD`: رفع prekeys من نوع Kyber؛ الانتقال من `true` إلى `false` يحذفها |
| **42418** / **42419** | int | 0 | تُقرأ في مُنشئ `X/07T` (`X/07U` فقط)، المعنى unknown (2.27.2.2) |
| **43759**، **42714**، **46642**، **46322** | bool | false (46322: true) | تُقرأ في مُنشئ `X/07T`، المعنى unknown (2.27.2.2) |

### 10.2 الحظر والسلامة (`WA_BAN_SYSTEM_DEEP_EN.md`)

11061، 11064، 11065 (int 86400)، 12709، 16349، 19793، 19893، 26697، 27269، 14837، 25631 (bool false)؛ 12840 (JSON `{"automation_bulk_messaging":{"max_dismiss_count":7,"max_display_days":7}}`)؛ 20278 (JSON `{"max_messages": 10000, "farthest_time_days": 30}`)؛ 31535 / 31536 (float 0.0).

### 10.3 رمز الخصوصية وcstoken (`WA_TCTOKEN_CSTOKEN.md`)

| العلم | النوع | الافتراضي |
|------|------|---------|
| **996** / **997** | int | 604800 / 4 |
| **865** / **909** | int | 604800 / 4 |
| **4063** | int | 0 |
| **3802** / **22012** | int | 26 / 26 |
| **20605** / **14303** / **15491** | bool | false |
| **20606** | int | 2000 |
| **24915** / **24941** / **18639** / **25253** | bool | false |
| **26897** | int | 604800 |

### 10.4 Meta AI واسم المستخدم وUSync

| التقرير | الأعلام (القيمة الافتراضية) |
|--------|-----------------|
| `WA_META_AI.md` | **26189**، **27083**، **25119** (بلا قارئ)، **37227**، **37852**، **37054**: bool false؛ **26190** JSON `""` |
| `WA_USERNAME.md` | **4745**، **20189**، **23817**، **21199**، **16033**، **8421**، **12402**، **28678**: bool false؛ **21995** JSON `{}`؛ **20494** 3، **20459** 35، **34347** 4، **34348** 6، **28127** 30، **29327** 60؛ **34350** string `^([0-9]{4}\|[A-Z0-9]{6})$` |
| `WA_USYNC.md` | **5751**، **5839**، **20798**، **29769**-**29771**، **9732**، **33432**، **14565**، **26739**، **31261**: bool false؛ **9667**، **33609**، **20988**: true؛ **730** 35، **471** 1140، **37780** 0 |

### 10.5 مستوى المجموعة (وحدة GROUP، 35 معرّفًا في 2.26.41.6؛ و33 في 2.27.2.2، والقائمة أدناه هي 2.26.41.6)

Bool false: 18205، 23245، 23246، 26013، 26269، 26862، 27009، 27025، 28357، 28358، 29275، 30905، 30906، 31456، 32501، 34075، 35211، 35772، 36156، 36504، 36505، 38082، 38083. Int: 26270 (1209600 ث = 14 يومًا)، 27247 (0)، 23397 / 23398 / 24075 / 34277 / 34333 / 35227 / 35639 / 37523 / 37524 (-1). String: 33673 (`none`). أسماء 26270 و23245 و23246 و26269 و30905 و30906 و28357 و28358 و27009 و27025 و35639 و35772 تأتي من WA Web (سجل المجموعة وإعدادات الاستطلاع؛ inferred).

2.27.2.2 (found، القيم الافتراضية من `X/07U`، والوحدة من `X/0E0` و`params_map_v4_u6.txt`): 33 معرّفًا. Bool false: 18205، 23245، 23246، 26013، 26862، 27009، 27025، 28357، 28358، 29275، 30905، 30906، 31456، 32501، 34075، 35772، 36156، 36504، 36505، 38082، 38083 (21). Int: 27247 (0)، 23398 / 24075 / 34277 / 34333 / 35227 / 35639 / 37523 / 37524 (-1)، **46220 (1، جديد)**. String: 33673 (`none`). للمعرّف **35211** Stable ID من نوع GROUP وبلا إدخال افتراضي (bool من نوع Stable-ID فقط). **اختفت:** 26269 (bool) و26270 (int 1209600) و23397 (int -1) لا قيمة افتراضية لها ولا Stable ID في 2.27.2.2. لذا فإن أسماء WA Web المذكورة أعلاه لـ 26270 و26269 ليس لها مقابل في Android في هذا البناء.

---

## 11. Baileys (`baron-baileys-v2`، `src/Socket/chats.js`)

| الموضوع | Baileys | Android 2.26.41.6 (2.27.2.2: أُعيدت قراءة طلب المستخدم ومفاتيح الاستجابة وrefresh، دون تغيير؛ وفئة قاموس رموز stanza هي `X/1o7`) |
|-------|---------|-------------------|
| طلب المستخدم | `fetchABProps(protocol='1', hash, refreshId)`: `<props protocol hash? refresh_id?>` في `xmlns="abt"` | الشكل نفسه؛ `hash` موجود دائمًا (فارغ عند الإجبار)، و`refresh_id` فقط مع delta |
| طلب المجموعة | `{ group }` فقط | `group` + `hash` (مصفوفة من 2 في smali) |
| مفاتيح الاستجابة | `reduceBinaryNodeToDictionary(props, 'prop')`: قاموس `config_code` -> `config_value` | تخزين مطبوع؛ و`config_expo_key` وصفوف `event_code` و`hash` و`refresh` و`refresh_id` و`delta_update` كلها مستخدمة |
| البحث | باسم العلم (`abProps['stella_interop_enabled']`) | بالرمز الرقمي فقط |
| الخصائص القديمة | `fetchProps`: `xmlns="w"` ‏`<props protocol="2" hash>` خصائص مسمّاة | لم يُعثر على builder؛ تظهر الأسماء فقط في قاموس رموز stanza (`AbstractC40911lb`) |
| refresh | لا شيء (مرة لكل اتصال) | فترة + فحص إصدار + push |

| العَرَض | السبب | الحل |
|---------|-------|-----|
| `abProps['<name>']` قيمته `undefined` | استجابة `abt` تحمل `config_code` فقط | استخدم الرمز كمفتاح؛ فضاء الرموز هو المذكور في القسم 8 |
| يظهر مفتاح `undefined` في القاموس | صفوف `event_code` / `sampling_weight` لا تحمل `config_code` | تخطَّ الصفوف التي بلا `config_code` |
| قيم قديمة | لا معالجة لـ hash / refresh / `refresh_id`، ولا delta | خزّن `hash` و`refresh` و`refresh_id`؛ وأرسل `hash` و`refresh_id` في الطلب التالي |
| قراءة bool كسلسلة truthy | `config_value` هو `"1"` / `"0"` | حلّل حسب النوع (`!= 0`) |

---

## 12. حالات الخطأ

| العَرَض | السبب | الحل |
|---------|-------|-----|
| `ABPropsManager/onABPropError; unknown error code: N` | خطأ خارج 207 / 304 / 400-503 | لا شيء؛ العدّاد لا يتقدم |
| 3 عمليات جلب فاشلة، ولا إعادة محاولة ليوم | بلغ `fetch_attemp_count` القيمة 3، و`last_refresh_time` = الآن | انتظر فترة واحدة أو ارتفاع إصدار `abprops` في تسجيل الدخول |
| `AbPropProtocolHelper/onReceiveABProps failed to parse response` (`C49828Lvo`؛ 2.27.2.2: `X/OYK`، يُبنى السجل من السلسلتين `AbPropProtocolHelper/onReceiveABProps` و`failed to parse response`) | `<props>` مشوَّه | يُعاد إلقاء الاستثناء، والمخزن لا يُمس |
| `ABPropsManager/invalid format for config; configCode=N; value=V` | int/float غير رقمي أو JSON غير صالح | تُتخطّى تلك الخاصية |
| `IllegalArgumentException: Unknown BooleanField: N` | قراءة مطبوعة لمعرّف بلا قيمة افتراضية في الخريطة وبلا قيمة افتراضية في الواصف | أضف قيمة افتراضية؛ `N` هو config code |
| قراءة MobileConfig تعيد `false` / `0` / `""` | المعرّف بلا Stable ID (`INVALID_SPECIFIER_MISSING_IN_WA_LOOKUP_MAP`؛ 2.27.2.2: السلسلة ما زالت في `X/07T` و`X/1gm` و`X/Okf`؛ لا معرّف في خرائط القيم الافتراضية بلا Stable ID بعد الآن، لذا لا يصيب هذا إلا الرموز خارج الخرائط) | اقرأ عبر المسار القديم |
| `WAMCEvaluation/invalid json format; key=N` | قيمة علم JSON غير قابلة للتحليل على مسار MobileConfig | يُعاد `JSONObject` فارغ |
| `GroupAbPropsClient/malformedResponse ... noPropsChild` / `parseFailed` | استجابة مجموعة بلا `<props>` أو تحليل فاشل | لا تُخزَّن قيمة مجموعة |
| `GroupAbProps/fetchSkip reason=cacheValid` / `disabled` | قبل `_nextRefreshTimeInSeconds` / العلم 16206 مُعطَّل | لا شيء |
| `ABPreChatdProps/exception ... error add expo key` | JSON تالف في `pref_expo_keys` | لا يُضاف المفتاح |

---

## 13. فروق أساسية

| لا تخلط بين | التفصيل |
|----------------|--------|
| config code مقابل معرّف الحقن | `A15(20548)` علم؛ أما `C05Z.A00(66)` و`C1XG.A0I(34166)` و`C00C.A02(61)` فهي معرّفات تبعية |
| config code مقابل نوع طلب IQ | `A0W(..., 220, 32000L)` (220 هنا، و299 في IQ رمز الخصوصية) هو عدد صحيح لنوع الطلب |
| config code مقابل معرّفات WAM | 5504 حدث، و5029 و4473 سمتا WAM، و1094 رمز حدث في صفوف العيّنات |
| config code مقابل Stable ID | الرمز (<= 39140) يفهرس الجدول؛ أما Stable ID فهو محدِّد MobileConfig بـ 64 بت |
| `abt` IQ مقابل خصائص `w` مقابل جدول DB ‏`props` | `abt` = خصائص AB الرقمية؛ خصائص `w` القديمة = خصائص الخادم المسمّاة؛ جدول SQL ‏`props` = مخزن مفتاح-قيمة محلي |
| خصائص المستخدم مقابل خصائص المجموعة | فضاء المعرّفات نفسه، والخرائط نفسها؛ قيم المجموعة تعيش في `groupAbProps`، بمفتاح group jid، والوحدة GROUP |
| `ab_key` مقابل `config_expo_key` مقابل `hash` مقابل `refresh_id` | مفتاح المجموعة / مفتاح التجربة لكل خاصية / hash المحتوى / الإصدار |
| `abprops` في تسجيل الدخول مقابل `<props refresh_id>` | إصدار الخادم الحالي مقابل الإصدار المخزَّن من آخر جواب |
| MEX ‏`MetaConfigFetchMutation` مقابل `abt` | blob الخاص بـ MobileConfig مقابل الخصائص الرقمية القديمة؛ يعمل كلاهما عندما يكون MobileConfig نشطًا |
| القيمة الافتراضية الإنتاجية مقابل قيمة التنقيح الافتراضية | تُقرأ القيمة الافتراضية الإنتاجية فقط |
| تثبيت أول وصول مقابل cache العادي | القيم المثبّتة تنجو من المزامنات حتى نهاية العملية |
| الإسناد دون اتصال مقابل عبر الاتصال | التجارب دون اتصال تكتب المخزن نفسه، ثم تفرض جلبًا كاملًا عبر الاتصال |

---

## 14. التدفق الكامل

```
[Server]            [Login]                 [C0D2 / C27646BzW]               [C08J reads]         [WAM]
   │ <success abprops=N props mc_ep_version>   │                                   │                 │
   ├──────────────────►│ N > last_version? or  │                                   │                 │
   │                   │ last_refresh+refresh<now                                  │                 │
   │                   ├──────────────────────►│ <iq xmlns=abt>                    │                 │
   │◄───────────────────────────────────────── │  <props protocol=1 hash [refresh_id]>             │
   │ <props ab_key hash refresh refresh_id [delta_update]>                          │                 │
   │   <prop config_code config_value config_expo_key/> ... <prop event_code sampling_weight/>      │
   ├──────────────────────────────────────────►│ typed store per id (bool/int/float/string/JSON)   │
   │                                           │ backup, hash, refresh, last_version, ab_key       │
   │                                           ├─ observers BhX ► write ► Bfk / C2K ──────────────►│
   │                                           │ A0s(): clear read cache                           │
   │                                           │                                   │                 │
   │ <ib><abprops/>  (force, empty hash) ─────►│                                   │                 │
   │                                           │                                   │                 │
   │                                      A15(id) / A0b(id) / A0j(id)...           │                 │
   │                                           │          cache ► prefs ► default map ► (descriptor)│
   │                                           │          MobileConfig path if A0E && A0b && !A0S   │
   │                                           │                                   ├ first read ────►│ 5504 exposure
   │                                           │                                   │ + 24 h resend   │ 5029, 4473
   │                                           │                                   │                 │
   │ MEX MetaConfigFetchMutation ◄─────────────┼── C41251mA (option 36185) ────────┤                 │
   │ xwa2_mobile_config_fetch {blob, ep_refresh_id, ab_key} ───► native MobileConfig, Stable IDs    │
   │                                           │                                   │                 │
   │ <iq xmlns=abt><props group hash> (group opened, flag 16206) ► groupAbProps ► A04(groupJid,id)   │
```

(2.27.2.2: معرّفات المخطط هي معرّفات 2.26.41.6، والخريطة في 15.2؛ أُعيدت قراءة التدفق لمُشغِّل تسجيل الدخول والطلب وتخزين الاستجابة والعنصر الابن push وخيار المنسّق وجلب المجموعة، ويبقى الشكل صحيحًا. في خطوة MEX الحقل الجذر هو `xwa_wa_meta_config_fetch`، القسم 3.3.)

---

## 15. التغييرات 2.26.41.6 إلى 2.27.2.2

فُحص بواسطة rg على smali / السلاسل / الثوابت في شجرة apktool الخاصة بـ consumer (`WA-APK-BETA/2.27.2.2/apktool-base`)، وتحليل جداول `X/07U` و`X/0E0` و`assets/params_map_v4_u*.txt`، ومسوح الـ research archive لـ 2.27.2.2 (`Etc/dev-beta-features-2.27.2.2/research/ab-props-defaults.md` و`override-mechanisms.md`). يملك Business 2.27.2.2 الرموز الـ 24,599 والقيم الافتراضية نفسها و24,609 إدخالًا في Stable-ID (الـ research archive، found). لم يُختبر شيء مباشرةً. لا تتوفر هنا شجرة 2.26.41.6، لذا فإن قيم "كان" مأخوذة من نص هذا التقرير الخاص بـ 2.26.41.6.

### 15.1 حقائق تغيّرت

| العنصر | 2.26.41.6 | 2.27.2.2 | المستوى |
|------|-----------|----------|------|
| أقصى معرّف علم | 39140 | 47771 | found |
| معرّفات لها قيمة افتراضية | 21,424 | 24,599 (bool 19,404 / int 3,898 / string 929 / JSON 184 / float 184) | found |
| قيم bool الافتراضية `true` | 1,237 | 1,614 | found |
| جدول Stable-ID | `long[39141]`، 21,380 إدخالًا | `long[47772]`، 24,609 إدخالًا | found |
| معرّفات في الافتراضي فقط / في Stable-ID فقط | 70 / 26 | 0 / 10 | found |
| توزيع الوحدات (SESSIONLESS / SESSIONBASED / GROUP) | 564 / 20,781 / 35 | 671 / 23,905 / 33 | found |
| ملفات `params_map_v4_u*` | `u1` و`u2` و`u4` و`u6` | + `u12` (GUEST_ID، 11 إدخالًا)؛ أعداد الإدخالات 684 / 23,988 / 79 / 33 | found |
| معرّفات GROUP | تشمل 23397 و26269 و26270 | الثلاثة اختفت؛ أُضيف 46220؛ 35211 بلا قيمة افتراضية | found |
| الافتراضي في Android للمعرّف 32276 | `info_card, list_card` (هذا التقرير) | `info_card, list_card, choices, confirmation` | found |
| واصفات يختلف فيها الافتراضي التنقيحي | 182 من 482 واصف bool | 1,108 على جميع أنواع الواصفات (ما زال لا يُقرأ أبدًا) | found |
| الحقل الجذر لـ `MetaConfigFetchMutation` | `xwa2_mobile_config_fetch` | `xwa_wa_meta_config_fetch` في `X/HB8` (doc_id دون تغيير)؛ السلسلة القديمة غائبة | found |
| مسارات جلب MobileConfig | `MetaConfigFetchMutation` فقط (هذا التقرير) | + `GuestMetaConfigFetchMutation` و`MobileConfigFetchQuery` (`fetchErlangConfigs`) و`MobileConfigConsistencyLoggingQuery` وجلب QE-info | found |
| خيار المنسّق 36185 | القيمة 2 تنتظر استئناف وضع عدم الاتصال | القيم 2 و3 و5 تنتظر | found |
| واجهة المراقب | 3 callbacks، 46 منفِّذًا | 4 callbacks، 76 منفِّذًا | found |
| رابط `bugbash` العميق | `min_app_version`، `ready_to_test_time` | JSON باسم `min_versions`؛ مضيف عادي `whatsapp://bugbash` | found |
| المعرّفات الأكثر قراءة | 20548 (511 موضعًا) | الأعداد غير قابلة لإعادة الإنتاج؛ أعلى عدد 29 | found |

### 15.2 خريطة المعرّفات (consumer)

| الدور | 2.26.41.6 | 2.27.2.2 |
|------|-----------|----------|
| أساس القارئ / المخزن الرئيسي / ما قبل chatd / الخاص | `C00D` / `C08J` / `C0D9` / `C0ER` | `X/07T` / `X/07U` (Business `X/07H`) / `X/0CI` / `X/0Dh` |
| خيارات القراءة | `C00F` | `X/09y` |
| الواصفات bool / int / string / JSON / float | `C054909t` / `C055109v` / `C055009u` / `C055209w` / `C1OT` | `X/09d` / `X/09f` / `X/09e` / `X/09g` / `X/1Ek` |
| مدير المزامنة، الطلب، الاستجابة | `C0D2`، `C27646BzW`، `C28894Cgv` | `X/0CC`، `X/NZx`، `X/OYK` |
| مُشغِّل الجلب، معالج push | `RunnableC48591z1`، `C1S0` | `X/2Ha`، `X/18M` (Business `X/17x`) |
| مدير المجموعة، البوابة | `C41861nA`، `C502324k` | `X/21R`، `X/3x2` |
| جدول Stable-ID، factory ‏MobileConfig | `C06510El`، `C053409d` | `X/0E0`، `X/08h` |
| جالب MEX، المنسّق | `CQN` + `C29448CqB`، `C41251mA` | `X/1qN` (+ `X/HB8`، `X/Ok0`)، `X/1qK` |
| حدث WAM الخاص بـ exposure، مدير exposure | `C44051qo`، `C42831om` | `X/28u`، `X/23P` |
| واجهة المراقب، مراقب PQ | `C0NE`، `CY8` | `X/0Hj`، `X/EfM` |
| إسناد AB دون اتصال، خريطة معلومات المستخدم | غير مسمّى في 7.1 | `X/Nta`، `X/NZZ` |

لم يُعد حلّ: `C054709r` و`C34081Wt` / `C34091Wu` و`C06460Eg` و`C053809h` (جزئيًا: التجاوزات في `X/08h` / `X/095` / `X/091`) و`BxP` و`C27952CBv` و`C24976ApB` و`C27629BzE` و`C60839RQl` و`ON0` / `ON1` / `C53973OMy` و`C44707Jfc` / `C43414Iwr` / `K49` (ما قبل chatd؛ الطلب هو `X/O52`) و`HandlerThreadC12340b0` (تحليل تسجيل الدخول هو `X/0fh`) و`N3E` / `AbstractC24817AmY` (محمِّل params-map؛ أسماء الوحدات في `X/08h`، ومسار الأصل في `X/WIR`).

### 15.3 دون تغيير عند إعادة القراءة (found)

شكل الطلب (`protocol` و`hash` و`refresh_id`، النوع 220، 32,000 ms)، وأسماء سمات الاستجابة، والافتراضي 86,400 ث والحد الأدنى 600,000 ms، ورموز الأخطاء 207 / 304 / 400-503، و`ab-props-backup` عند التحديث بوجود hash، ومفاتيح `ab_props:sys:*`، والعنصر الابن push ‏`abprops` (وسم stanza ‏`0xeb`)، وتحليل التخزين المطبوع، وخيارات تثبيت أول وصول، ونتيجة أن القيمة التنقيحية الافتراضية بيانات ميتة، وdoc_id ‏**28207206725568030**، وحدث WAM ‏5504 والسمة 4473، والأعلام 3664 / 6084 / 16206 / 18205 / 24317 / 31830 / 21198، وجميع المعرّفات المذكورة في القسم 8 (القيم الافتراضية والأنواع).

---

## 16. المجهولات

| الموضوع | السبب |
|-------|--------|
| دلالات الأعلام | لا أسماء؛ الدلالات فقط حيث يحلّها موضع استدعاء أو تقرير آخر |
| الإسناد من جهة الخادم | الاستهداف ونسب الإطلاق وتعريفات التجارب ليست في العميل |
| الـ stanza الأب لعنصر push الابن `abprops` | المعالج مسجَّل تحت رمز الرسالة 235 (2.27.2.2: وسم stanza ‏`0xeb` في `X/18M`)؛ `ib` inferred |
| الرابط بين `abprops` في تسجيل الدخول ووسيط الإصدار في المُشغِّل | يأخذ المُشغِّل `Integer`؛ وتحليل تسجيل الدخول يضبط `AtomicReference`؛ الاتصال inferred |
| `mc_overrides.json` الخاص بـ MobileConfig في بناءات release | شيفرة الجدول موجودة وجانب القراءة يستشيره أولًا (2.27.2.2، 7.2)؛ لا ملف مشحون ولا كاتب Java؛ ومن يستطيع إنشاءه unknown |
| بوابة `override-abprops` ومسار التطبيق | سبب `abprop_override_not_allowed` موجود؛ لم يُعثر على كاتب إلى أي مخزن خصائص |
| اشتقاق `device_exp_id`، وصيغة `config_expo_key` | لم يُتتبَّعا |
| بتات Stable-ID 0-15، وإدخالات وحدة `u4`، و`int1 >> 16` | المعنى غير محلول |
| prefs ‏`31165` و`32010`، والعلم `35778`، والمعنى لكل قيمة لـ `36185` (2.27.2.2: القيم 1-5 تتفرع في `X/2Ha` / `X/1qK`)، ومعرّفات المُنشئ 42418 / 42419 / 43759 / 42714 / 46322 / 46642 | مقروءة جزئيًا (المنسّق، مُنشئ `X/07T`) |
| سلوك المعرّفات الـ 70 ذات القيم الافتراضية فقط تحت MobileConfig | تعيد lambda المطبوعة قيمًا صفرية (found)؛ الأثر على الميزات لم يُتتبَّع. 2.27.2.2: لا موضوع له، 0 معرّف في الافتراضي فقط؛ والمعرّفات الـ 10 في Stable-ID فقط بلا قيمة افتراضية ولم تُتتبَّع |
| دلالات delta من جهة الخادم | أي الخصائص يحملها delta |
| هل أُعيدت تسمية الحقل الجذر لـ MetaConfigFetchMutation أم كان اسم 2.26.41.6 خاطئًا | `xwa2_mobile_config_fetch` غائب في 2.27.2.2؛ لا شجرة أقدم للمقارنة |
| غرض `GuestMetaConfigFetchMutation` و`MetaConfigNameFetchMutation` وعوالم `PrivateABExpFetcher` و`ab_props:hash_v2` | قُرئت السلاسل والحقول، ولم يُتتبَّع السلوك |
| حركة المرور الفعلية والقيم الحية المقدَّمة | تحليل ساكن فقط |
