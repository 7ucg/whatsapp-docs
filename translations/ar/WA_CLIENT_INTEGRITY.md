<!-- src-sha1: 8b86669c507155d1c5afaf95f8e15c3285975180 -->
# WhatsApp سلامة العميل (Client Integrity) — Full RE Report
**الإصدار:** 2.26.41.6 | **التاريخ:** 2026-10-17
**النطاق:** سلامة عميل أندرويد والتصديق (attestation) — تصديق مفاتيح Keystore ("blacknoise")، Play Integrity (واجهة Java القياسية والواجهة الأصلية classic الأصلية native)، مكتبة WASafe الأصلية للرموز (token)، stanzas الخاصة بـ `integrity_payload` / `keystore_attestation`، معامل التسجيل `gpia`، الفحص الذاتي لتوقيع التطبيق، علم مصدر التثبيت، تيليمتري الجذر (root) / المحاكي (emulator) / عميل معدَّل (`wam_daily`)، ما يُقيَّد (gated) مقابل ما يُبلَّغ عنه فقط، وما يبقى unknown

---

## 1. ما هي "سلامة العميل" في هذا الإصدار (build)

لا توجد بوابة (gate) واحدة. يُنتج العميل عدة براهين وإشارات مستقلة؛ كل واحدة منها تُنشأ على الجهاز وتُرسل إلى الخادم. لم يُعثر على أي كود من جانب العميل يرفض التشغيل على عميل معدَّل أو مُجذَّر (rooted) أو مُعاد توقيعه. كل العبارات هي تحليل ثابت (static analysis) للـ APK المُفكَّك (`versionCode 264100600`). المستويات (tiers): **found** = قُرئ في الكود، **inferred** = مُستنتج، **unknown** = لا يمكن تحديده عبر التحليل الثابت.

الأسماء المُعتَّمة (obfuscated) تختلف باختلاف الإصدار (build) وقد أُعيد تحديدها من نصوص (strings) ثابتة في 2.26.41.6. معرّفات الأصناف وحروف الدوال في الجداول أدناه هي من 2.26.41.6 ما لم تُوسَم بخلاف ذلك؛ المعرّفات المُعاد تحديدها لـ 2.27.2.2 (versionCode `270200200`، المستهلك `com.whatsapp`) موجودة في 1.1. يبقى إصدار الترويسة 2.26.41.6 لأنه لم يُعاد التحقق من كل ادعاء؛ كل ادعاء لُمس من أجل 2.27.2.2 يحمل وسماً مضمَّناً. تحليل ثابت (static analysis) فقط، لم يُختبر شيء على جهاز حي.

| الآلية (Mechanism) | تُنتج | تُرسل كـ | استخدام الخادم |
|-----------|----------|---------|-----------|
| تصديق مفاتيح Keystore، علامة سجل داخلية `blacknoise` (`C25730yT`) | سلسلة شهادات DER لمفتاح EC من `AndroidKeyStore` مع تحدي (challenge) تصديق | stanza `<ib><keystore_attestation>`؛ تسليم إلى الكود الأصلي native عند التسجيل؛ مسارات passkey وإقران الجهاز المرافق (companion-pairing) | unknown (غير قابل للمراقبة) |
| Play Integrity، واجهة Java القياسية (`C45007Jkc`) | رمز (token) Standard Integrity (`gpia`) | معامل HTTP للتسجيل `gpia`؛ رمز إقران الجهاز المرافق ("md-pairing") | unknown |
| Play Integrity، الواجهة الأصلية classic (`libwhatsapp.so`، `WAJIntegrityGpiaStatusRequest`) | رمز Classic Integrity عبر JNI | `<ib><integrity_payload>` (المستقبِل (sink) في Java found؛ الربط بالمُنتج native مُستنتج inferred) | unknown |
| WASafe (`libwasafe.so`، `libwasafedeps.so`) | كتلة (blob) مشفَّرة على طراز ECIES لبيانات يوفّرها المستدعي (caller)، بترميز base64 | مستقبِل (sink) unknown | unknown |
| الفحص الذاتي لتوقيع التطبيق (`AbstractC38241gg`، `C27965CCj`) | قيمة 0/1 | صفة WAM المشتركة common attribute **6251** | unknown |
| علم مصدر التثبيت (`CHH`) | قيمة منطقية تشير إلى المُثبِّت `com.android.vending` | صفات WAM `install_source_official`، **10255** | unknown |
| أعلام حالة الجهاز (`Cdt` → `C0Fp`) | `is_rooted`، `is_genymotion`، `is_monkeyrunner_running`، `is_using_custom_rom`، `is_whatsapp_plus_user` | حدث WAM `wam_daily` | unknown |
| تشخيصات الدعم (`C00L.A0F`) | علامة "rted" | نصوص تواصل مع الدعم / تقرير التصحيح (debug report) | للدعم فقط |

ليست تصديق سلامة (integrity attestation)، لا تخلط بينها (انظر 11): `com.whatsapp.integrityai` (كشف احتيال على الجهاز)، `bizintegritysignals`، واجهة حظر WFAC (`com.whatsapp.waffle.wfac`)، ربط الحسابات (`com.whatsapp.waffle`).

| الكيان (Entity) | اسم 2.26.41.6 | الدور |
|--------|----------------|------|
| تصديق Keystore | `C25730yT` | زوج المفاتيح، سلسلة الشهادات، التوقيع (كنية (alias) `A00`/`A01`، توليد `A02`، سلسلة `A03`، توقيع `A07`) |
| تعداد (enum) نمط التصديق | `C02U` | `C02U.A00` = ديناميكي، `C02U.A01` = ثابت (static) |
| منفِّذ (runnable) إرسال stanza | `RunnableC48591z1` الحالة 3 عبر `C41141ly` | يرسل `keystore_attestation` |
| معالج الاتصال (connected handler) | `A01` في معالج الاتصال (`smali/X/0Yq`) | يُجدول `sendKeystoreAttestation` |
| عمل وقت التسجيل | `C25810yb`، `KZ2` الحالة 39، `K49.A0s` | تصديق ثابت (static) إلى native، العلامة `regtime_ka` |
| تسخين مسبق للجهاز المرافق (companion pre-warm) | `H1K` (تصديق)، `H1J` (Play Integrity) | تخزين مؤقت للسلسلة / الرمز للإقران |
| غلاف (wrapper) Play Integrity | `C45007Jkc` | تحضير واستعلام الواجهة القياسية |
| تسجيل HTTP | `K49` | يضيف `gpia` إلى معاملات الطلب |
| جسر JNI | `com.whatsapp.wamsys.JniBridge` | `sendAttestationResult`، نداءات رجوع `jnidispatch*`، `wsafeplatform_context` |
| بوابة التوقيع | `AbstractC38241gg` | نطاق الإصدار + SHA-1 لشهادة التوقيع |
| مُحقِّق التوقيع | `C27965CCj` | اسم الحزمة + SHA-256 لشهادة التوقيع مقابل قيم مُضمَّنة embedded |
| مستقبَل (future) مصدر التثبيت | `CHH` | `install_source_official` |
| حدث WAM اليومي | `C0Fp` (`getEventNameForFalco()` = `wam_daily`) | أعلام الجهاز |
| معبِّئ أعلام WAM | `Cdt` (smali) | يُعبِّئ قيم `C0Fp` المنطقية |
| مساعدات الجذر / المحاكي | `C00L` | `A0F` جذر، `A0C` محاكي، `A0B` ROM مخصَّص، `A0D` أتمتة الاختبار (تغيّرت حروف الدوال في 2.27.2.2، انظر 1.1) |

### 1.1 المعرّفات المُعاد تحديدها في 2.27.2.2 (found، عبر النصوص واستخدام الحقول في شجرة apktool)

تتغيّر المعرّفات مع كل إصدار (build). كل معرّف أدناه طُوبق عبر نفس النصوص الثابتة أو معرّفات الخصائص أو علامات السجل كما في جدول 2.26.41.6؛ وحيث يدمج صنف حالات كثيرة غير مترابطة (`Oje`، `OjV`، `Oh2`) يُدَّعى فقط وجود الثوابت، لا الملكية.

| اسم 2.26.41.6 | اسم 2.27.2.2 | حُدِّد عبر |
|----------------|--------------|------------------|
| `C25730yT` (blacknoise) | `X/18X` | `my_personal_mini_pony`، تفضيلات `ka_*`، `attestation-creation` / `-nocertchain` / `-nosign`، الخصائص 1934، 2074-2079، 2427، 4878. حروف الدوال: `A00` توليد (خاصة)، `A04` سلسلة (static)، `A05` مسح، `A07` بوابة (الخاصية 1934)، `A08` توقيع. تعداد النمط هو `X/02A` (لم يُعاد تحديد التعيين ديناميكي/ثابت) |
| `C41141ly` / `RunnableC48591z1` (stanza) | `X/2HN` | يبني العقدة `keystore_attestation`، التفضيل `ka_stanza_sent_ts`، الخاصيتان 1935 و 2067، البوابة `18X.A07()` |
| عمل معالج الاتصال | `X/0b7` | اسم العمل `sendKeystoreAttestation` |
| `K49` (HTTP التسجيل) | `X/O52` | `gpia`، `gpia-param-prepare`، `regtime_ka`، الخصائص 3753، 4696، 26215 |
| `C45007Jkc` (غلاف Play Integrity) | `com.whatsapp.integritysignals.waiutils.GpiaLowLatencyClient` و `GpiaSuspendingClient` (غير مُعتَّمين) | `setCloudProjectNumber(0x44711c14aa)` = `293955441834` (دون تغيير)، التفضيلان `pref_gpia_prepare_call_count_in_last_interval` / `pref_last_gpia_prepare_call_timestamp`، النافذة 60000 ms، الحد 5، النصوص `GPIA_PREPARE_CALL_`، `GPIA_TRIGGER_CALL_` |
| `JCX` / أحداث مُسجِّل الأخطاء | `X/MrU` | `gpia_at_md_prepare`، `gpia_at_md_generate_attestation`، `ka_at_md_generate_attestation` |
| `H1K` / `H1J` (الجهاز المرافق) | `X/Oje` / `X/OjV` (أصناف مدموجة) | الخصائص 6430، 6431، 7217 (+6432) في `Oje`؛ 7006، 7007، 7009، 7010 (+7008) و 6433، 6434 في `OjV`؛ `md-pairing` في `X/Oqi` و `X/Ovo` و `GpiaLowLatencyClient` |
| `AbstractC38241gg` (بوابة التوقيع) | `X/1dT` | نص SHA-1 `OKD31QX-GP7GT780Psqq8xDb15k`، نافذة الإصدار (انظر 5.1) |
| `C27965CCj` (المُحقِّق) | `X/MKi` (`A00(pkg, certBytes)`)، جلب الشهادة `X/JQL.A00` | يحتوي `JQL` أيضاً على نص SHA-1 نفسه؛ تدفق المُحقِّق كما في 5.2 |
| `RunnableC29340CoR` (الصفات المشتركة) | `X/OhJ` | الصفات 6251، 10255، 15611 تُعيَّن في دالة واحدة |
| `CHH` (مستقبَل مصدر التثبيت) | `X/0xE` (`A01` مستقبَل) | الصفة 10255؛ مقارنة `com.android.vending` في `X/OhJ` |
| `C0Fp` / `Cdt` (`wam_daily`) | `X/MpA` (الحدث، `getEventNameForFalco()` = `wam_daily`) / `X/OXo` (معبِّئ الحقول) | `is_rooted`، `is_genymotion`، `is_monkeyrunner_running`، `is_using_custom_rom`، `is_whatsapp_plus_user`، `install_source`؛ `OXo` يُعيِّن `MpA.A0U/A0V/A0W` |
| `C00L` | `X/00P` | `A0H(telephony helper)` جذر، `A0E` محاكي، `A0D` ROM مخصَّص، `A0F` أتمتة الاختبار (`fb.running_sapienz`) |
| `C10V` / `C1Z` / `C28049CFz` / `KH2` | `X/18P` / `X/Nc7` / `X/NvK` / `X/WaB` | `DC-RTED ` + `DC-BACRM `، `rted ` + `nw-wap `، `register-phone-rtd`، `ExtraDeviceInfoCollector` |
| `JniBridge` | `com.whatsapp.wamsys.JniBridge` (دون تغيير) | `sendAttestationResult`، `safety-net-attestation`، `integrity_payload`، `wsafeplatform_context`، `jvidispatchIOO` |

---

## 2. تصديق مفاتيح Keystore ("blacknoise")

### 2.1 توليد المفتاح (`C25730yT.A02`)

مُقيَّد (gated) بالكامل بـ ab-prop **1934** (`A06()`، الافتراضي `true`). (2.27.2.2: نفس معرّفات الخصائص 1934، 2074، 2075، 2076، 2078، 2079، 2427، 4878 ونفس أسماء تفضيلات `ka_*`، والكنية الاحتياطية `my_personal_mini_pony`، و `EC`/`RSA`+`PKCS1`، وملخصات `SHA-256`/`SHA-512` وتخطيط التحدي (challenge) شوهدت في `X/18X`؛ البوابة الآن `A07()`. لم تُعَد قراءة القيم الافتراضية.)

| العنصر | القيمة | المستوى |
|------|-------|------|
| Keystore | `AndroidKeyStore` | found |
| غرض المفتاح | `4` (`PURPOSE_SIGN`)، الملخصات (digests) `SHA-256`، `SHA-512`، لا يُطلب مصادقة المستخدم | found |
| الخوارزمية | ab-prop **2076**، الافتراضي `"EC"`؛ `"RSA"` يضيف حشو `PKCS1` | found |
| خوارزمية التوقيع | ab-prop **2075**، الافتراضي `"SHA256withECDSA"` | found |
| أساس الكنية (alias) | ab-prop **2074**، الافتراضي `the_well_of_wishes_awaits_in_the_crypt_of_decay`؛ قيمة احتياطية مُدمجة `my_personal_mini_pony` عندما تكون الخاصية null | found |
| الكنية (Alias) | ديناميكي: `<base>[_<suffix>]`؛ ثابت (static): `<base>_static[_<suffix>]`؛ الـ suffix = UUID عشوائي مُخزَّن في تفضيلات (prefs) `ka_key_store_dynamic_alias_suffix` / `ka_key_store_static_alias_suffix`، يُدار (rotated) عندما يجد إعادة التوليد suffix موجوداً مسبقاً | found |
| صلاحية الشهادة | الآن + ab-prop **2079** ثانية (الافتراضي 86400) | found |
| تحدي (challenge) التصديق | يُحدَّد فقط على SDK >= 24 | found |
| تصديق خصائص الجهاز | `setDevicePropertiesAttestationIncluded(true)` على SDK >= 31؛ عند `ProviderException` تُعاد المحاولة بدونه (سجل `blacknoise/disbabling device ids att`) | found |

تخطيط تحدي (challenge) التصديق (found):

```
challenge = BE64(unix_seconds) ‖ 0x1F ‖ nonce
nonce     = caller-supplied bytes, else SecureRandom(ab-prop 2078 bytes, default 32)
```

### 2.2 التحديث والتقييد (throttle)

| تفضيل (pref) / خاصية (prop) | المعنى | الافتراضي | المستوى |
|-------------|---------|---------|------|
| `ka_refresh_ts` + ab-prop **2079** | يُعاد إنشاء المفتاح الديناميكي عندما يكون أقدم من هذا | 86400 ثانية | found |
| `ka_static_refresh_ts` + ab-prop **4878** | تحديث المفتاح الثابت (static) | 600 ثانية | found |
| `ka_retried_ts` + ab-prop **2427** | ديناميكي: محاولة إعادة التوليد قبل الوقت المسموح -> سجل `regeneration attempted too soon, waiting` | 600 ثانية | found |
| `A04()` | يحذف كلا الكنيتين (aliases) ويُصفِّر كل تفضيلات `ka_*` | – | found |

### 2.3 سلسلة الشهادات (`C25730yT.A03`)

`keyStore.getCertificateChain(alias)`، كل شهادة بـ `getEncoded()` (DER)، مُركَّزة (concatenated) بترتيب معكوس (الجذر أولاً، الورقة (leaf) أخيراً) في مصفوفة بايتات واحدة. سلسلة فارغة تُسجِّل `empty list of certificates found`. تُبلَّغ الأعطال إلى مُسجِّل الأخطاء كـ `attestation-creation`، `attestation-nocertchain`، `attestation-nosign` (found). يُسجَّل التوقيت كـ `att-gen` / `att-sign` (found).

### 2.4 التوقيع (`C25730yT.A07`)

`Signature.getInstance(prop 2075)` على حمولة (payload) يوفرها المستدعي (caller) بالمفتاح الثابت (static). عند غياب مُدخَل المفتاح -> `attestation-nosign` "cannot sign payload, att pair missing". لم يُعثر على مُستدعين (callers) لـ `A07` في الكود المُفكَّك (ثغرات التفكيك ممكنة)؛ المكان الذي يُرسَل فيه التوقيع هو unknown. (تغيّر في 2.27.2.2: الموقِّع هو `X/18X.A08(payload, nonce)` وله مستدعون (callers). `JniBridge.jnidispatchOO` الحالة 4 توقِّع مصفوفة بايتات يسلّمها الكود native، الـ nonce = بايتات `X/18W.A0H()`؛ و `X/NrS` (Kotlin) تستدعيها وتحوِّل النتيجة إلى سلسلة عبر `X/MJZ.A17`. `A08` تستدعي دالة توليد المفتاح مع الـ nonce قبل التوقيع (الشروط غير مُتعقَّبة). ما الذي يوقِّعه native وأين يذهب التوقيع: unknown. found لمواقع الاستدعاء.)

### 2.5 أربعة مستهلِكين (consumers) للسلسلة

| # | المُحرِّك (Trigger) | النمط | Nonce | المستقبِل (Sink) | المستوى |
|---|---------|------|-------|------|------|
| 1 | الاتصال بالخادم (`handleConnected` في معالج الاتصال، اسم العمل `sendKeystoreAttestation`) | ديناميكي (`C02U.A00`) | المفتاح العام الثابت (static) للعميل (Noise) (`C25710yR.A0H()`) | `<ib><keystore_attestation>chain</keystore_attestation></ib>` عبر `C10140Tq.A0X(node, 6)` | found |
| 2 | التسجيل (`K49.A0s`، العمل `regtime_ka`، المنفِّذ `KZ2` الحالة 39) | ثابت (static) (`C02U.A01`) | المفتاح العام الثابت للعميل | `JniBridge.jvidispatchIOO(1, ctx, chain)` إلى native، مع إعادة محاولة/backoff (ab-props **2863** 1000 ms، **2864** 5 محاولات)؛ `K49.A0s` ينتظر حتى ab-prop **4696** (1880 ms) عندما يُطلب منه ذلك | found (استخدام native unknown) |
| 3 | بدء تسجيل الجهاز المرافق (`C0YS` `startcompanionreg` -> `H1K.A00`) | ديناميكي | المفتاح العام الثابت للعميل | مُخزَّن مؤقتاً في `H1K` (الحقل `A02`)، يُحدَّث بواسطة مساعد على طراز `KeyAttestationLifetimeManager`؛ مُقيَّد بـ ab-props **6430** (الافتراضي `true`)، **7217** (bucket)، الفترة **6431** (600000 ms)، إعادة المحاولات **6433**/**6434** | found (التخزين المؤقت)؛ مستهلِك البايتات المخزَّنة غير محدَّد: unknown |
| 4 | واجهة خادم Passkey (`I16` الحالة 18، `PasskeyServerApiImpl`) | ديناميكي | بايتات من الخادم | يُعاد إلى مستدعي passkey | found (ما يفعله المستدعي هو unknown) |

بوابة الـ stanza للمورد #1: `A06()` و ab-prop **1935** (الافتراضي `true`)، وبحد أقصى مرة واحدة كل ab-prop **2067** ثانية (الافتراضي 86400)، مُخزَّنة في تفضيل (pref) `ka_stanza_sent_ts`. سلسلة null تُسجِّل `blacknoise: got null attestation chain in custom stanza` ولا تُرسل شيئاً (found). (2.27.2.2: خاصيتا بوابة الـ stanza 1935 و 2067، والتفضيل `ka_stanza_sent_ts`، والعمل `sendKeystoreAttestation` واسم العقدة `keystore_attestation` شوهدت مجدداً في `X/2HN` / `X/0b7`؛ مستهلِك passkey `PasskeyServerApiImpl` ما زال موجوداً، ولم يُعَد تعقُّب مواقع استدعاء المستهلِكين #2-#4. الخاصيتان 2863/2864 تظهران في الصنف المدموج `X/Oh2`، و 4696 في `X/O52`، وخصائص الجهاز المرافق 6430/6431/7217 في `X/Oje`؛ تظهر خاصية مجاورة جديدة 6432 في `X/Oje`، معناها unknown.)

شكل stanza (found):

```
<ib>
  <keystore_attestation>[binary: DER certs, root first]</keystore_attestation>
</ib>
```

`keystore_attestation` هو أيضاً رمز قاموس (dictionary token) (القاموس الثاني، `AbstractC40911lb.A01[0]`)، لذا يُرمَّز كرمز (token) على السلك (wire) (found).

الربط (Binding): بما أن الـ nonce في #1 إلى #3 هو المفتاح العام الثابت الخاص بـ Noise للعميل نفسه، فإن امتداد تحدي (challenge) سلسلة الشهادات يحمل مفتاح الهوية، مما يربط مفتاح العتاد (hardware key) بالمفتاح الثابت للحساب (مُستنتج inferred من اختيار الـ nonce؛ فحص الخادم unknown).

---

## 3. Play Integrity

### 3.1 واجهة Java القياسية (`C45007Jkc`)

| العنصر | القيمة | المستوى |
|------|-------|------|
| الواجهة (API) | `IntegrityManagerFactory.createStandard` -> `StandardIntegrityManager` | found |
| رقم مشروع السحابة (Cloud project number) | `293955441834` (`PrepareIntegrityTokenRequest.setCloudProjectNumber`) | found |
| التحضير (`A00(callback, tag)`) | موسوم بعلامة (tag)؛ يُتخطّى إذا كان موفِّر رمز موجوداً مسبقاً؛ يرفض بدون شبكة؛ حد أقصى 5 تحضيرات لكل 60 ثانية (تفضيل `pref_gpia_prepare_call_count_in_last_interval`) | found |
| الطلب (`A01(callback, nonce, tag)`) | `StandardIntegrityTokenRequest.setRequestHash(nonce)`؛ يفشل بـ 1003 عند عدم وجود موفِّر | found |
| رموز الخطأ الداخلية (`JCX`) | 1001 لا شبكة، 1002 طلبات تحضير كثيرة جداً، 1003 غير مُحضَّر، 1004 انتهاء مهلة (`C47238Kk7`)، 1005 لا مفتاح ثابت (`Kmc`) | found |
| أحداث مُسجِّل الأخطاء (`GKY`) | `ka_at_md_generate_attestation`، `gpia_at_md_prepare`، `gpia_at_md_generate_attestation` | found |

مواقع استدعاء التحضير (found): `RegisterPhone` (العلامة `register_phone`)، `VerifyPhoneNumber` (العلامة `verify_phone`)، إقران الجهاز المرافق (العلامة `md-pairing`، `H1J`)، وكذلك مسار إعادة محاولة في `C41354Hz3`.

(2.27.2.2، found) الغلاف الآن زوج غير مُعتَّم هو `com.whatsapp.integritysignals.waiutils.GpiaLowLatencyClient` (التحضير: `StandardIntegrityManager.prepareIntegrityToken`، رقم مشروع السحابة دون تغيير `293955441834`، حد أقصى 5 تحضيرات لكل 60000 ms في نفس التفضيلات، علامات نصية `GPIA_PREPARE_CALL_` / `GPIA_TRIGGER_CALL_`) و `GpiaSuspendingClient` (نسخة coroutine؛ تقرأ الخاصية 4263 وتتتبّع توقيتات `_queue` / `_call`). خطّاف الفشل فيه يقبل العلامتين `md-pairing` و `debugtool`. صنف في جانب التسجيل `com.whatsapp.registration.core.integritysignals.*` يلفّ الطلب في coroutine مع `caller_budget_ms` = الخاصية 4263 وتسمية الفشل `on_failure_exception/1004` (1004 = انتهاء مهلة في جدول الرموز لكود 2.26.41.6؛ التعيين inferred). هل `GpiaLowLatencyClient` / `GpiaSuspendingClient` جديدان في 2.27.2.2 مقارنةً بـ 2.26.49.6: unknown (لم تُجرَ مقارنة). رموز الخطأ الداخلية 1001-1005 ومواقع استدعاء `RegisterPhone` / `VerifyPhoneNumber` لم تُعَد قراءتها.

### 3.2 معامل HTTP للتسجيل `gpia`

`K49.A0V` يضيف حقلاً واحداً إلى خريطة طلب HTTP للتسجيل:

```java
if (!flag(3753)) return;               // default false
nonce = Base64(static_public_key, NO_PADDING|NO_WRAP);   // C47343Kmc case 48
token = request(nonce, tag="reg");     // timeout ab-prop 4263, default 1800
map.put("gpia", token);
```

| العنصر | القيمة | المستوى |
|------|-------|------|
| البوابة (Gate) | ab-prop **3753**، الافتراضي `false` | found |
| Nonce | base64 (العلامات 3) للمفتاح العام الثابت للعميل (`C25710yR.A0H()`)؛ مفتاح null -> خطأ 1005 | found |
| يُضاف في | `checkIfExists` (مساران للكود)، `verifySecurityCode` | found |
| طلبات أخرى (طلب الرمز، التسجيل النهائي) | `A0V` لا يُستدعى هناك في الكود المُفكَّك | found (غياب في التفكيك) |
| مقياس التوقيت | `gpia-param-prepare` | found |

الافتراضي `false` يعني أن المعامل يُرسَل فقط عندما يُفعِّل الخادم الخاصية 3753. هل يتطلب خادم التسجيل ذلك فعلياً: unknown.

(2.27.2.2، found) ما زال في `X/O52` خلف الخاصية **3753**، مفتاح الخريطة `gpia`، مقياس التوقيت `gpia-param-prepare`. التغيير: يعمل الطلب الآن عبر Kotlin coroutines (المساعد `X/OvP` وصنف طلب Kotlin يغذّيانه؛ ميزانية الخاصية 4263)، وقيمة الخريطة هي `byte[]` مصنوعة من سلسلة الرمز (`X/7RG.A1U(String)`)، وليست `String` كما هو موضّح أعلاه؛ لم يُقرأ ترميز البايتات (inferred UTF-8). ما زالت الخاصية **26215** ظاهرة في `X/O52`؛ وكذلك **4696** (انتظار `regtime_ka`).

### 3.3 رمز إقران الجهاز المرافق (Companion pairing token)

`H1J` (مُقيَّد بـ `A07(...)`، الخاصية **7006** الافتراضي `false`، الفترة **7007** = 21600000 ms) يُحضِّر ("md-pairing") و `I16` الحالة 3 يطلب رمزاً بـ nonce = base64(المفتاح العام الثابت، العلامات 3)، انتهاء مهلة الخاصية **7010** (1000 ms). تُسجَّل الأعطال كـ `gpia_at_md_prepare` / `gpia_at_md_generate_attestation`. مستهلِك الرمز غير محدَّد (unknown).

### 3.4 الواجهة الأصلية Classic و `integrity_payload`

نصوص (Strings) في `libwhatsapp.so` (found): `WAJIntegrityGpiaStatusRequest`، `WAJIntegrityGpiaStatusRequestAttributes`، `_WAJIntegrityTriggerGPIAWithRequestAttributes`، `_WAJIntegritySendResponseOrRetry`، `_WCAAPIGenerateGPIAParamOnMain`، وتوقيعات JNI لـ `IntegrityManagerFactory.create(Context)`، `IntegrityTokenRequest.Builder` (`setNonce`، `setCloudProjectNumber`)، `IntegrityManager.requestIntegrityToken`. وبالتالي يُشغِّل الكود native نفسه Play Integrity (الطلب classic) عبر JNI.

مستقبِل (sink) Java (found):

```java
// JniBridge.jnidispatch... case 3  (callback "sendAttestationResult")
node = <ib><integrity_payload>{string}</integrity_payload></ib>   // C10140Tq.A0X(node, 194)
metric type "safety-net-attestation", result "success"/"failed"
```

(2.27.2.2، found) ما زال `libwhatsapp.so` يحتوي على جميع النصوص `WAJIntegrityGpiaStatusRequest*`، `_WAJIntegrityTriggerGPIAWithRequestAttributes`، `_WAJIntegritySendResponseOrRetry`، `_WCAAPIGenerateGPIAParamOnMain`، `WAIntegrityPrepareSafeSignals(WASafeDetectionType)`، `safesignals/prepare` / `safesignals/generate` و `WASafeSignalsStub`؛ مستقبِل (sink) Java في `JniBridge` (`integrity_payload`، `safety-net-attestation`، `sendAttestationResult`) دون تغيير. تحمل المكتبة نفسها أيضاً النصوص `WAJIntegrityDataStore*`، `WAJIntegrityEncryptionUtils`، `WAJIntegrityHashUtils`، `_WAJIntegrityCreateEncryptedAES256CBC`، `_WAJIntegrityHashCreateFileSHABase64EncodedData` (موجودة؛ هل هي جديدة مقارنةً بـ 2.26.41.6 وما الذي تحميه: unknown؛ الغرض من الأسماء فقط، inferred).

نص نوع المقياس (metric type string) `safety-net-attestation` هو تسمية قديمة (legacy label)؛ لا تُستخدم أي واجهة SafetyNet (انظر 10). العبارة "الكود native `WAJIntegrityGpiaStatusRequest` يُنتج نص `integrity_payload`" هي **inferred** من الأسماء؛ لم يُتعقَّب سلسلة الاستدعاء داخل الكود native المُجرَّد من الرموز (stripped). ما يُحرِّك طلب حالة native (جدول العميل مقابل طلب الخادم) هو unknown.

يقرأ الكود native خصائص ab عبر `jnidispatchIII(feature, kind)`؛ المعرِّفات المُطابَقة (found): النوع 0: 12->13178، 13->13456، 15->22925، 16->24048؛ النوع 1: 13->13455. `jnidispatchO(1)` يُعيد نص خاصية ab **10266** (الافتراضي سلسلة فارغة). الغرض من هذه الخصائص هو unknown. (2.27.2.2: ما زالت الخاصية 10266 تُقرأ في `JniBridge`؛ لم يُعَد قراءة جدول تعيين `jnidispatchIII`.)

### 3.5 مستخدمون آخرون لـ Play Integrity

| الصنف (Class) | الاستخدام | المستوى |
|-------|-----|------|
| عائلة `JK4`، `KM0` | SDK لـ reCAPTCHA Enterprise (`recaptcha.net`) مع `StandardIntegrityManager` خاص بها؛ النتيجة تدخل معامل HTTP `recaptcha` (`K49.A0Z`) عند وجودها | found |
| `KLL`، `KLN`، `C42885In8`… | تطبيق Play Core integrity المُدمَج (كود مكتبة) | found |

---

## 4. مكتبة WASafe الأصلية (native)

### 4.1 جانب Java

| الربط (Hook) | السلوك | المستوى |
|------|-----------|------|
| `jnidispatchI(4)` | يُحمِّل `libwasafe.so` (`"wasafe"`)، يُسجِّل `WCAAPIEnsureSafeLibraryLoaded libwasafe.so load failed` عند `UnsatisfiedLinkError` | found |
| `jnidispatchI(5)` | يُعيد التفضيل `runtime_override` من SharedPreferences `wsafeplatform_context`، وإلا الثابت `1090327562` (تغيّر في 2.27.2.2: الثابت هو `1142674896` = `0x441bd5d0`) | found |
| صفة WAM **15611** | الثابت نفسه، مكتوباً كسلسلة `1090327562` في الصفات المشتركة (تغيّر في 2.27.2.2: السلسلة `1142674896`، تُعيَّن في `X/OhJ`) | found |

معنى `1090327562` هو unknown (مرشَّح: قيمة runtime/نوع كشف (detection-type) خاصة بـ WASafe، غير مؤكَّدة). (حُسم في 2.27.2.2، found: `0x441bd5d0` هو معرّف بناء التطبيق (build id). نفس القيمة الحرفية موجودة في باني نص الإصدار `X/00X.A00()` بجانب `"2.27.2.2"` وفي الحقل `build_id` في باني تقرير الأخطاء `X/18P`. فـ "الثابت" يتغيّر مع كل إصدار، وليس نوع كشف WASafe، والصفة 15611 تُبلِّغ معرّف البناء. كون `1090327562` هو معرّف بناء 2.26.41.6 هو inferred من هذا، ولم يُتحقَّق منه في ذلك الإصدار.)

### 4.2 `libwasafe.so` (14480 بايت، arm64، مُجرَّد من الرموز stripped؛ إصدار 2.26.41.6، حلّ محله إصدار 2.27.2.2، انظر 4.2a)

المُصدَّرات (Exports): `WASafeSignalsCreate`، `WASafeSignalsConfigure`، `WASafeSignalsPrepare`، `WASafeSignalsGetBase64EncodedData`، `WASafeSignalsRelease`، `WASafeStatus`. المستوردات (Imports): libc (`stat`، `rand`، `srand`، `gettimeofday`، `malloc`…) و `WASafeDepsCrypto*` من `libwasafedeps.so`.

| الدالة (Function) | السلوك المُفكَّك | المستوى |
|----------|---------------------|------|
| `WASafeSignalsConfigure(x)` | يُخزِّن `x` (نوع الكشف) في متغيِّر عام (global)، يمحو متغيِّراً عاماً ثانياً | found |
| `WASafeSignalsPrepare()` | يكتب ثابت الحالة `0x1092` في متغيِّر عام؛ لا عمل آخر | found |
| `WASafeSignalsGetBase64EncodedData()` | يمرِّر بيانات/طول السياق (context) عبر تشفير+base64 (`sub_6a00`) ويُعيد `{ptr, len}` | found |

هذا الإصدار (build 2.26.41.6) من `libwasafe.so` لا يحتوي على أي جمع إشارات (signal collection) (لا ينطبق على 2.27.2.2، انظر 4.2a): لا جذر، لا مُنقِّح (debugger)، لا hook، لا محاكي ولا نصوص مسارات ملفات، والاستيراد الوحيد المتعلق بنظام الملفات هو `stat`. يحتوي `libwhatsapp.so` أيضاً على نص `WASafeSignalsStub` و `WAIntegrityPrepareSafeSignals(WASafeDetectionType)` بعلامات سجل `safesignals/prepare` و `safesignals/generate` (found). من أين تأتي البيانات التي تُشفَّر هو unknown.

#### 4.2a `libwasafe.so` في 2.27.2.2: استبدال الـ stub بفحوصات حقيقية (تغيّر في 2.27.2.2؛ الدليل: delta الملاحظة `native-libs/libwasafe.so` في research archive، `readelf`/`nm`، تفكيك Ghidra)

| العنصر | 2.26.49.6 (ملاحظة research archive) | 2.27.2.2 | المستوى |
|------|------------------------|----------|------|
| الحجم | 12,960 B | 21,608 B، sha256 `3a1c8321...e7d9a6`، build-id `b9b9e586...22bb52f874e5` | found |
| المُصدَّرات | 6 | نفس الأسماء الستة (`Configure`، `Create`، `GetBase64EncodedData`، `Prepare`، `Release`، `WASafeStatus`) | found |
| مستوردات libc الجديدة | | `getauxval`، `__system_property_get`، `strncmp`، `memcmp` (إضافةً إلى `stat`، `rand`، `srand`، `gettimeofday` المرصودة سابقاً) | found |
| `WASafeSignalsPrepare` | stub، يُخزِّن `0x1092` | 0x444 بايت؛ تأخذ وسيطة قناع بتات (bitmask)؛ مع ضبط البت 0 تفكّ ترميز 14 نصاً وتُشغِّل 10 فحوصات: مقارنات خصائص النظام (الرموز `0x564d01`..`0x564d07`، أربع منها عبر مُصنِّف قيم بقائمة حظر من 7 رموز tokens) وثلاثة فحوصات وجود `stat()` (`0x564d08`..`0x564d0a`)؛ الإصابة تُخزِّن رمزها وتزيد عدّاداً؛ وعند عدم الإصابة تُخزِّن `0x1092` كما سبق | found (البنية) |
| معنى الرموز | | النصف العالي `0x564d` هو ASCII "VM": يُقرأ كعلامات كشف آلة افتراضية / محاكي | inferred |
| أسماء الخصائص، مسارات الملفات، الرموز tokens | | مُشفَّرة في حالة السكون (at rest)، لم تُفكّ | unknown |
| حماية النصوص | مُفكِّك واحد (Feistel بمفتاح FNV-1a) | متغيّران للمُفكِّك بثوابت جديدة (`WASafeSignalsCreate` 17 نصاً، `Prepare` 14، المُصنِّف 8) | found |
| `WASafeSignalsCreate` (0x738 B) | يبني كتلة نصية 240 بايتاً، 13 فحص `stat`، 19 حقلاً، كلمة الحالة أخيراً | نفس التخطيط؛ الحقل الأخير يحمل الآن نتيجة Prepare، فيُبلِّغ الرمز المُشفَّر أي فحص أصاب | found (الربط)، inferred (المعنى) |
| المُنشئ `_INIT_0` | | يقرأ `getauxval(AT_HWCAP)`؛ على Exynos 9810 (`ro.arch` يبدأ بـ `exynos9810`) يعطِّل ذرّيات LSE؛ ليس منطق أمان | found / الغرض inferred |
| المفتاح العام للخادم | ثابت 32 بايتاً | مطابق بايتاً ببايت (بادئة sha256 `eb99a0d5`)، انتقل إلى إزاحة الملف `0xe4b`؛ التدوير مقارنةً بـ 2.26.36.1 unknown | found |

النتائج: عبارات 4.2 "تكتب ثابت الحالة `0x1092` ولا عمل آخر" و "لا جمع إشارات" لم تعد صحيحة لـ 2.27.2.2، وادعاء الغياب في 6.4 "لا نصوص جذر/محاكي في native" أصبح أضعف (النصوص مُشفَّرة في حالة السكون، فغياب النص الصريح لا يُثبت شيئاً). ما هي الوسيطة الممرَّرة إلى `Prepare` / `Configure` من `libwhatsapp.so`، وما هي الخصائص والمسارات، وهل يستخدم الخادم رموز VM: unknown. لم يُرصد شيء من هذا على جهاز.

### 4.3 `libwasafedeps.so`

المُصدَّرات `WASafeDepsCryptoInputCreate`، `...SetServerPublicKey`، `...SetData`، `...EncryptBase64`، `...ResultGetData/GetLength/Release`؛ المستوردات mbedtls (`ctr_drbg`، `entropy`، `gcm_setkey`، `gcm_crypt_and_tag`). البنية (found من المستوردات والأسماء): مفتاح لحظي (ephemeral) عشوائي، سر مشترك (shared secret) مع مفتاح عام للخادم، AES-GCM، base64. لم يُعَد تفكيك المنحنى (curve) الدقيق وKDF لهذا الإصدار (build)؛ بنية Curve25519 ECDH + AES-GCM هي **inferred**. قيمة المفتاح العام للخادم وتدويره (rotation): unknown. (2.27.2.2، found: حجم `libwasafedeps.so` هو 15,384 B ولها نفس sha256 لإصدار 2.26.49.6؛ تُصدِّر نفس دوال `WASafeDepsCrypto*` الثماني، وتستورد `mbedtls_gcm_*`، `ctr_drbg`، `entropy`، `platform_zeroize` و `MCIBase64EncodeURLSafeCreateASCIIString`، فنص الخرج هو base64 آمن للـ URL. هل تطابق ثنائية 2.26.36.1 / 2.26.41.6: لم تُجرَ مقارنة.)

#### 4.3a بنية `WASafeDepsCryptoEncryptBase64` المُفكَّكة (الدليل: تفكيك Ghidra لعام 2.26.36.1 لـ `libwasafe.so`/`libwasafedeps.so`، found)

تم تفكيك `WASafeDepsCryptoEncryptBase64` فعلاً (ليس فقط استنتاجاً من الاستيراد/الاسم) في استخراج (extract) 2.26.36.1 لهاتين المكتبتين. جملة "inferred" في القسم 4 أعلاه تحلّ محلها هذه البنية، وهي **found**، مكتملة التحليل الثابت، دون استخدام أي خطوة Frida/وقت التشغيل:

| الخطوة | العملية | المستوى |
|------|-------|------|
| 1 | `mbedtls_ctr_drbg_random(..., 0x20)` ← 32 بايتاً عشوائياً، ثم تقليم (clamp) Curve25519 (قناع AND على البتات المنخفضة بـ `0xf8`، تعيين OR للبت 6، مسح البت الأعلى) ← كمية سرية لحظية (ephemeral private scalar) X25519 | found |
| 2 | `FUN_0010597c(ephemeralPub, scalar, basepoint@DAT_0010100a)` — scalar·G ← مفتاح عام لحظي X25519 | found |
| 3 | `FUN_0010597c(shared, scalar, serverPubKey)` — ECDH بـ X25519 مع المفتاح العام للخادم الذي يوفره المستدعي (caller) (`WASafeDepsCryptoInputSetServerPublicKey`) ← سر مشترك (shared secret)؛ ثم يتم `mbedtls_platform_zeroize` للكمية السرية اللحظية (ephemeral scalar) | found |
| 4 | `mbedtls_gcm_init` / `_setkey` / `_crypt_and_tag` — AES-GCM يُشفِّر بيانات الإشارة (`WASafeDepsCryptoInputSetData`) بمفتاح مُشتَق (derived) من السر المشترك؛ طول الإدخال محدود بـ `< 0x2801` (10241 بايتاً) | found |
| 5 | الخرج = `ephemeral_pub ‖ AES-GCM ciphertext+tag`، مُرمَّز بـ base64 — هذه هي القيمة التي تُعيدها `WASafeSignalsGetBase64EncodedData` (4.2) كرمز (token) | found |

أسماء الدوال كما فُكِّكت (`FUN_0010597c` إلخ هي أسماء تلقائية من Ghidra في ذلك الاستخراج، غير محدَّدة إلى رمز (symbol) مكتبة). ما يبقى مفتوحاً في هذا الإصدار (build)، غير محدَّد بما سبق وغير معاد تصنيفه كـ found: اشتقاق KDF من السر المشترك X25519 إلى مفتاح AES-GCM، واشتقاق nonce الخاص بـ GCM، وقيمة/تدوير المفتاح العام للخادم (كل ذلك unknown، كما في 4.3). إشارات الجهاز الملموسة التي تُشفَّر بهذه البنية وقيم تعداد (enum) `WASafeDetectionType` هي أيضاً unknown — دالة `WASafeSignalsPrepare` في هذا الإصدار هي دالة وهمية (stub) (4.2، "تكتب ثابت الحالة `0x1092` في متغيِّر عام؛ لا عمل آخر")، فلم يُرصد أي كود جمع إشارات ليُفكَّك؛ إصدار (build) أكمل أو بيانات يوفرها المستدعي عبر `...SetData` قد تحمل بايتات الإشارة الفعلية، وليس هذا الإصدار. (تغيّر في 2.27.2.2: `Prepare` لم تعد stub، انظر 4.2a؛ يجب أن ينطبق تفكيك 36.1 لـ `libwasafedeps.so` ما دامت المكتبة مطابقة بايتاً ببايت لإصدار 2.26.49.6، لكن لم يُتحقَّق من تطابق 36.1 مع 49.6.)

---

## 5. الفحص الذاتي لتوقيع التطبيق ومصدر التثبيت

### 5.1 البوابة (`AbstractC38241gg.A00`)

```java
long vc = versionCode;
if (vc < 264100600 || vc > 264100608) return 0;          // outside window (2.27.2.2: 270200200 .. 270200208, `X/1dT`)
sha1 = Base64(SHA-1(signatures[0]), 11);
return "OKD31QX-GP7GT780Psqq8xDb15k".equals(sha1) ? 1 : 0;
```

نطاق الإصدار (version window) يبدأ عند `versionCode` لهذا الإصدار (264100600). النتيجة مُخزَّنة مؤقتاً في متغيِّر ثابت (static). (2.27.2.2، found: النافذة هي `0x101aed88`..`0x101aed90` = 270200200..270200208 = `versionCode` لهذا الإصدار و +8، فهي تتدوّر مجدداً مع كل إصدار؛ نص SHA-1 `OKD31QX-GP7GT780Psqq8xDb15k` دون تغيير. البوابة هي `X/1dT.A00`، والنتيجة 1 فقط عند تطابق النافذة و SHA-1.)

### 5.2 المُحقِّق (`C27965CCj.A00(pkg, certBytes)`)

| الخطوة | السلوك | المستوى |
|------|-----------|------|
| 1 | اسم الحزمة مُقنَّع (XOR-masked) بمفتاح من 5 بايتات ومُقارَن بمصفوفتي بايتات مُضمَّنتين (embedded) تُفكَّان إلى `com.whatsapp` و `com.whatsapp.w4b` | found |
| 2 | إذا لم تكن الحزمة أياً منهما: يُعيد `true` فوراً | found |
| 3 | وإلا SHA-256 لبايتات الشهادة، مُقنَّعة (XOR-masked) ومُقارَنة بقيمتين مُضمَّنتين (embedded) من 32 بايتاً؛ تطابق -> `false`، عدم تطابق -> `true` | found |

فشل تفكيك هذه الدالة؛ الخطوات قُرئت من تفريغ (dump) التعليمات. (2.27.2.2: المُحقِّق هو `X/MKi.A00(pkg, certBytes)`، والشهادة عبر `X/JQL.A00`؛ ما زالت مقارنات اسم الحزمة المُقنَّع (XOR-masked) و SHA-256 موجودة. لم تُعَد مقارنة القيم المُضمَّنة.)

### 5.3 المستهلِك (Consumer)

داخل WAM `initializeCommonAttributes` (المنفِّذ (runnable) `RunnableC29340CoR`):

```java
long r = AbstractC38241gg.A00(ctx);          // 1 only when version window + SHA-1 match
if (r == 1) r = verifier(pkg, cert) ? 0 : 1;
common attribute 6251 = r;                   // 1 = both checks passed, 0 = otherwise
```

(2.27.2.2، found: نفس المنطق في `X/OhJ`: `1dT.A00` = 1، ثم `MKi.A00` true تعطي 0، و false تعطي 1؛ الصفة المشتركة 6251 تُعيَّن هناك، بجانب 10255 و 15611.)

فإن **6251 = 1** تعني "شهادة التوقيع تطابق القيم المُضمَّنة (embedded) لـ WhatsApp" (found)؛ 0 تعني عدم تطابق أو إصدار (build) خارج النطاق (found). القيمة تُبلَّغ فقط في التيليمتري. لا يوجد في العميل شيء يتفاعل معها (لا مسار كود موجود (found) يقرأ النتيجة لحظر أو تقليل أداء). استخدام الخادم: unknown.

### 5.4 مصدر التثبيت

`getInstallSourceInfo().getInstallingPackageName()` (SDK >= 30، وإلا `getInstallerPackageName`) مُقارَن بـ `com.android.vending` (`C18970md`، `RunnableC29340CoR`): مُخزَّن في المستقبَل (future) `CHH.A01`. يُبلَّغ عنه كصفة WAM **10255** وكـ `install_source_official` في مجموعات صفات السجل (`HO4`، `C08650Nr`، `AbstractC35718FdU`). وكذلك حقل `install_source` في `C0Fp` (`wam_daily`). استخدامات منفصلة لنفس المقارنة تختار مُثبِّت وحدة Voltron (`AbstractC12860bs`) (found). النتيجة تيليمتري بالإضافة إلى توجيه تنزيل الوحدات (module-download routing)؛ لم يُعثر على أي تطبيق إلزامي (enforcement). (2.27.2.2، found: تُعيَّن الصفة 10255 في `X/OhJ` من المستقبَل `X/0xE.A01` ويحتوي `OhJ` على النص الحرفي `com.android.vending`. يُستدعى `getInstallerPackageName` الآن من 15 ملف smali، منها `WhatsAppLibLoader` (السجل `load-startup-libs: install source`) و `com.facebook.common.dextricks.DexStoreUtils` و 13 صنفاً `X/*` مُعتَّماً، 7 منها تحمل النص الحرفي `com.android.vending`. ما الذي يُحرِّكه عدم التطابق هناك: unknown؛ لم يُعثر على تطبيق إلزامي.)

---

## 6. إشارات الجذر والمحاكي والعميل المُعدَّل (modded-client)

### 6.1 أعلام الجهاز في `wam_daily`

`C0Fp` هو حدث `wam_daily` (`getEventNameForFalco()`)؛ حقوله أدناه تُعبَّأ في `Cdt` (smali). تُبلَّغ، لا تُطبَّق إلزامياً (found).

| الحقل | المصدر | المستوى |
|-------|--------|------|
| `is_rooted` | `C00L.A0F(telephony helper)` (2.27.2.2: `X/00P.A0H(telephony helper)`) | found |
| `is_using_custom_rom` | `C00L.A0B()` (نصوص kernel/الشركة المُصنِّعة/العرض: cyanogen، debug، Darky، XDAndroid، MIUI…) (2.27.2.2: `X/00P.A0D()`، نفس قائمة النصوص) | found |
| `is_whatsapp_plus_user` | `Class.forName("org.acra.ACRA")` ينجح (2.27.2.2: النص الحرفي `org.acra.ACRA` ما زال في `X/OXo`، `X/18P`، `X/Nc7`) (الصنف غائب عن هذا الـ APK؛ عادةً يُدمَج من عملاء جهة ثالثة) | found (الفحص)؛ "عادةً يُدمَج" مُستنتج (inferred) |
| `is_genymotion` | فحص (probe) حزمة لمنطقة `com.genymotion.superuser` في `Cdt`؛ الشرط الدقيق مُتعقَّب جزئياً (2.27.2.2، `X/OXo`: true عندما يوجد الملف `/dev/com.genymotion.superuser.daemon` أو تكون الحزمة `com.genymotion.superuser` مُثبَّتة) | found (الفحص)، المنطق inferred في 2.26.41.6؛ found في 2.27.2.2 |
| `is_monkeyrunner_running` | المصدر غير محدَّد (2.27.2.2، `X/OXo`: يُشغِّل `ps` عبر `Runtime.exec` ويفحص الخرج بحثاً عن `com.android.commands.monkey`) | unknown في 2.26.41.6؛ found في 2.27.2.2 |
| `google_play_services_available`، `google_play_services_version`، `install_source` | موجودة في الحدث نفسه | found |

### 6.2 خوارزمية استدلال الجذر `C00L.A0F`

متغيِّر ثابت (static) مُخزَّن مؤقتاً. صحيح عندما يتحقق أي من: `Build.TAGS` يحتوي `test-keys`؛ وجود `/system/app/Superuser.apk`؛ ملف تنفيذي `su` في `/system/bin/su` أو `/system/xbin/su` (`canExecute`)، مع سجل إضافي `app/dly`؛ أو منتج/طراز/شركة مُصنِّعة شبيهة بالمحاكي (`sdk`) أو لا SIM/لا telephony (علم `z` يُستخدم فقط في لاحقة السجل، found). مساعِدات ذات صلة: `A0C` محاكي (`generic` ماركة/جهاز، `goldfish`، `ranchu`، `google_sdk`، `Emulator`، `Android SDK built for x86`، `Genymotion`)، `A0D` أتمتة الاختبار (خاصية النظام `fb.running_sapienz`).

(تغيّر في 2.27.2.2، found: انتقلت المساعِدات الأربعة كلها إلى `X/00P` بحروف جديدة: الجذر `A0H`، المحاكي `A0E`، ROM المخصَّص `A0D`، أتمتة الاختبار `A0F`. فحوصات الجذر في `A0H` هي نفسها (`test-keys`، `/system/app/Superuser.apk`، `/system/bin/su`، `/system/xbin/su`، السجل `app/dly `). قائمة المحاكي توسّعت: إضافةً إلى النصوص أعلاه تطابق الآن أيضاً `unknown`، `sdk_google`، `sdk`، `sdk_x86`، `sdk_gphone64_arm64`، `vbox86p`، `emulator`، `simulator`. قائمة ROM المخصَّص ما زالت تحتوي `cyanogen`، `debug`، `Darky`، `XDAndroid`، `MIUI` وغيرها. أي حقول من Build تُطابَق معها نصوص المحاكي لم يُعَد قراءتها.)

### 6.3 أين يُستهلَك `A0F`

| المستهلِك (Consumer) | الاستخدام | المستوى |
|----------|-----|------|
| مُنشِئ تقرير التصحيح `C10V` | يُضيف `DC-RTED` (جذر) و `DC-BACRM` (ROM مخصَّص) إلى نص التشخيص | found |
| خريطة تشخيص التواصل مع الدعم `C1Z` | المفتاح `diagnostic` = `rted ` (و `nw-wap ` إذا كان `org.acra.ACRA` موجوداً) | found |
| `C28049CFz` (حالة تدفق التحقق) | سياق التواصل مع الدعم `register-phone-rtd` في شاشة رقم الهاتف | found |
| `Cdt` | `wam_daily.is_rooted` | found |
| مُسجِّل الأعطال `KH2` (`lacrima`) | `ExtraDeviceInfoCollector` يكتب علم الجذر (`test-keys`، `Superuser.apk`، `su` في `PATH`) في تقارير الأعطال | found |

(2.27.2.2: أُعيد تحديد المستهلِكين كـ `X/18P` (`DC-RTED ` عبر `A0H`، `DC-BACRM ` عبر `A0D`)، `X/Nc7` (`rted `، `nw-wap `)، `X/NvK` (`register-phone-rtd`)، `X/WaB` (مُسجِّل الأعطال `ExtraDeviceInfoCollector`، `lacrima`)، `X/OXo` -> `MpA` (`wam_daily`). توجد مواقع استدعاء جديدة لـ `A0F` (أتمتة الاختبار) في `X/NbW`، `X/MKX`، `ChatTransferActivity` و `SettingsGoogleDrive`؛ ما تفعله بها لم يُقرأ.)

لا شيء من هذه يحظر التسجيل أو المراسلة (found: لا فرع يُنهي التدفق على هذه القيم المنطقية). هل يُقيِّم الخادم أعلام `wam_daily`: unknown.

### 6.4 لم يُعثر عليه

| الفحص | النتيجة |
|-------|--------|
| نصوص Magisk، Xposed (`de.robv`)، Substrate، Frida في كود WhatsApp (`libwhatsapp.so`، Java) | غير موجود (2.27.2.2: لم يُعَد مسحها؛ أضعف لأن `libwasafe.so` الجديدة تفكّ نصوصها وقت التشغيل، 4.2a) |
| فحص ذاتي لـ `ro.kernel.qemu`، `FLAG_DEBUGGABLE` | غير موجود |
| قائمة حظر لعملاء مُعدَّلين مُسمَّين (GB، FM، Plus) | غير موجود (2.27.2.2: لم يُعَد مسحها) |
| فحص ذاتي CRC لـ dex / assets | غير موجود في هذا التمرير (لم يُبحث عنه بشكل شامل) |
| فحص المفتاح المدعوم بالعتاد (`KeyInfo.isInsideSecureHardware`) في كود تصديق WhatsApp الخاص | غير موجود (فقط في أصناف مكتبة `BinderC48420LDc`، `C51962N8y`) |
| `FetchIntegritySignals`، `IntegrityChallengeResponse`، `relax_integrity_constraints_for_bb_wa_tenured_accounts` | غير موجود في أي مكان في الـ APK (Java، smali، assets، native) (2.27.2.2: ما زال `FetchIntegritySignals` و `IntegrityChallengeResponse` غائبَين عن شجرة apktool بحسب إعادة تحقق research archive؛ الاسم الثالث لم يُعَد البحث عنه؛ الغياب في الشجرة ليس دليلاً على عدم وجودهما في جانب الخادم أو الويب) |
| واجهة `SafetyNet` | غير موجودة (2.27.2.2: ما زال `safety-net-attestation` مجرد تسمية مقياس في `JniBridge`) |

`isDebuggerConnected` يظهر فقط في كاشف ANR (`SigquitBasedANRDetector`) ومساعِدات الأعطال.

---

## 7. أعلام الميزات (Feature flags) وخصائص ab

| المعرِّف (ID) | القيمة / الافتراضي | يتحكَّم في |
|----|-----------------|----------|
| **1934** | `true` | البوابة الرئيسية لـ blacknoise (`C25730yT.A06`) |
| **1935** | `true` | إرسال stanza `keystore_attestation` بعد الاتصال |
| **2067** | 86400 | الحد الأدنى من الثواني بين عمليات إرسال الـ stanza |
| **2074** | `the_well_of_wishes_awaits_in_the_crypt_of_decay` | أساس كنية (alias) المفتاح |
| **2075** | `SHA256withECDSA` | خوارزمية التوقيع |
| **2076** | `EC` | خوارزمية المفتاح |
| **2078** | 32 | طول nonce العشوائي |
| **2079** | 86400 | صلاحية الشهادة وثواني التحديث الديناميكي |
| **2427** | 600 | الحد الأدنى من الثواني بين إعادات التوليد الديناميكية |
| **4878** | 600 | ثواني التحديث الثابت (static) |
| **2863** / **2864** | 1000 / 5 | أساس backoff وقت التسجيل (ms) / عدد المحاولات |
| **4696** | 1880 | انتظار التصديق عند التسجيل (ms) |
| **3753** | `false` | معامل `gpia` في التسجيل |
| **4263** | 1800 | انتهاء مهلة طلب `gpia` |
| **6430** | `true` | التسخين المسبق لتصديق الجهاز المرافق (`H1K`) |
| **6431** | 600000 | عمر التخزين المؤقت لتصديق الجهاز المرافق (ms) |
| **6433** / **6434** | 5 / 1000 | عدد محاولات/انتهاء مهلة مدير دورة حياة تصديق الجهاز المرافق |
| **7217** | 1 | معامل bucket لتصديق الجهاز المرافق |
| **7006** | `false` | التسخين المسبق لـ Play Integrity للجهاز المرافق (`H1J`) |
| **7007** | 21600000 | عمر التخزين المؤقت لرمز الجهاز المرافق (ms) |
| **7009** / **7010** | 5 / 1000 | عدد محاولات/انتهاء مهلة Play Integrity للجهاز المرافق |
| **10266** | سلسلة فارغة | سلسلة تُسلَّم إلى native عبر `jnidispatchO(1)` |
| **26215** | `false` | مسار بديل لـ verifySecurityCode في `K49` (غير خاص بالسلامة) |

القيم الافتراضية هي القيم المُجمَّعة (compiled-in)؛ يمكن للخادم تجاوز خصائص ab (found: جدول الخصائص؛ قيم الخادم unknown).

فحص 2.27.2.2 (found للمعرّفات، لم تُعَد قراءة القيم الافتراضية): المعرّفات 1934، 1935، 2067، 2074، 2075، 2076، 2078، 2079، 2427، 2863، 2864، 3753، 4263، 4696، 4878، 6430، 6431، 6433، 6434، 7006، 7007، 7009، 7010، 7217، 10266 و 26215 ما زالت كلها تظهر في أصناف السلامة المذكورة في 1.1 (`X/18X`، `X/2HN`، `X/O52`، `X/Oje`، `X/OjV`، `X/Oh2`، `JniBridge`، عملاء Gpia). لم تُعَد ترقيم معرّفات الخصائص؛ لم يُعثر على أي معرّف في الجدول انتقل. ملكية خصائص الجهاز المرافق (الصنفان المدموجان `Oje`/`OjV`) غير محدَّدة إلى ميزة واحدة. تظهر خاصيتان مجاورتان جديدتان 6432 و 7008 بجانب خصائص الجهاز المرافق (المعنى unknown).

---

## 8. حالات الخطأ

| العرض (Symptom) | السبب | الإصلاح / ملاحظة |
|---------|-------|-----------|
| لا توجد stanza `keystore_attestation` | الخاصية 1934 أو 1935 false؛ أُرسلت خلال آخر 2067 ثانية؛ سلسلة null | بالتصميم |
| تقرير خطأ `attestation-creation` | فشل توليد المفتاح (`ProviderException`، لا TEE) | يُعاد المحاولة لاحقاً، مُقيَّد بـ 2427 |
| `attestation-nocertchain` | فشل `getCertificateChain` أو كانت فارغة | – |
| `attestation-nosign` | استُدعيت `A07` بدون مُدخَل مفتاح ثابت (static) | – |
| `blacknoise/regeneration attempted too soon, waiting` | `ka_retried_ts` خلال 600 ثانية | انتظر |
| `blacknoise: not boostrapped for reg` | `C25810yb.A00` false عند التسجيل | التصديق يُتخطَّى لهذا التسجيل |
| Play Integrity 1001 / 1002 / 1003 / 1004 / 1005 | لا شبكة / > 5 تحضيرات لكل 60 ثانية / غير مُحضَّر / انتهاء مهلة / لا مفتاح ثابت | رموز داخلية (`JCX`) |
| `gpia` مفقود في طلب التسجيل | الخاصية 3753 false أو فشل الطلب (النتيجة null تُدرَج كسلسلة فارغة) | انظر 3.2 |
| `libwasafe.so load failed` | `UnsatisfiedLinkError` | يُسجَّل فقط (2.27.2.2: النص `JniCallbacksAndroidIntegrity/WCAAPIEnsureSafeLibraryLoaded libwasafe.so load failed` ما زال في `JniBridge`) |
| صفة التوقيع 6251 = 0 | APK مُعاد توقيعه، شهادة مختلفة، أو إصدار (build) خارج `264100600..264100608` (2.27.2.2: `270200200..270200208`) | تيليمتري فقط |

---

## 9. عملاء Baileys / بروتوكول

| العنصر | العبارة | المستوى |
|------|-----------|------|
| فحوصات جانب التطبيق | عميل بروتوكول خالص لا يُشغِّل أياً من الكود أعلاه مطلقاً | found (بالتعريف) |
| stanzas `keystore_attestation` / `integrity_payload` | عميل يحذفها لا يُرسلها فحسب؛ هل يرفض الخادم أو يُقيِّد أو يُشير إلى هذه الحسابات: unknown | unknown |
| معامل `gpia` في التسجيل | اختياري بشكل افتراضي (الخاصية 3753 `false`)؛ التطبيق الإلزامي من جانب الخادم بحسب المنطقة/الحساب: unknown | unknown |
| تزييف التصديق | يجب أن تكون السلسلة متجذِّرة في جذور العتاد/Google وتحمل التحدي (challenge)؛ لا يوجد سر عميل لنسخه، التحقق يعيش على الخادم | inferred |
| الخطر المعروف | سياسة الخادم تعتمد على بيانات لا يمكن لهذا التقرير رصدها (السلوك، عمر الحساب) | unknown |

الإصلاح: لا يوجد شيء قابل للاستنتاج ثابتاً (statically derivable). إرسال قيم مزيَّفة غير مدعوم بأي دليل موجود هنا.

---

## 10. تمييزات أساسية

| لا تخلط بينهما | الحقيقة |
|----------------|------|
| نص مقياس `safety-net-attestation` مقابل SafetyNet | تسمية فقط؛ الحمولة تأتي من Play Integrity؛ لا توجد واجهة SafetyNet في الكود |
| `keystore_attestation` مقابل `integrity_payload` | stanzas مختلفة: سلسلة شهادات DER (بايتات) مقابل سلسلة رمز Play Integrity؛ مُنتِجون مختلفون (Java/Keystore مقابل native/Play) |
| `gpia` في Java (واجهة قياسية، تجزيء الطلب) مقابل GPIA classic الأصلي | واجهات ومستقبِلات (sinks) مختلفة (معامل HTTP مقابل `<ib>`)؛ بناء nonce للنسخة native غير مُتعقَّب |
| التصديق الثابت مقابل الديناميكي | كنية ثابتة `..._static` (التسجيل)، كنية ديناميكية (بعد الاتصال، الجهاز المرافق، passkey) |
| Nonce | المفتاح العام الثابت للعميل في ثلاثة مستهلِكين؛ بايتات من الخادم في مستهلِك passkey |
| `blacknoise` مقابل WASafe | تصديق Keystore (Java) مقابل مكتبة كتلة (blob) مشفَّرة native |
| WASafe مقابل "الإشارات" | `libwasafe.so` في 2.26.41.6 لا تجمع شيئاً؛ الاسم يُلمِّح إلى إشارات، الكود لا يفعل. تغيّر في 2.27.2.2: `Prepare` تُشغِّل الآن فحوصات خصائص النظام و `stat` (4.2a)، فلم يعد الاسم مضلِّلاً؛ مجموعة الإشارات ما زالت unknown |
| 6251 مقابل 10255 | تطابق التوقيع مقابل مُثبِّت Play |
| `is_whatsapp_plus_user` مقابل قائمة سماح لعميل مُعدَّل | فحص صنف (class) انعكاسي واحد؛ لا توجد قائمة سماح |
| `integrityai`، `bizintegritysignals` | ميزات محتوى / سلامة أعمال (كشف احتيال، واجهة إشارات أعمال)، لا تصديق عميل |
| معرّف البناء مقابل قيمة WASafe | 2.27.2.2: الصفة 15611 والقيمة الافتراضية لـ `jnidispatchI(5)` هما معرّف بناء التطبيق `1142674896`، وليستا نوع WASafe |
| WFAC / `waffle` | واجهة حظر وربط حسابات، لا مكوِّن تصديق |
| التبليغ مقابل التطبيق الإلزامي | كل نتائج الجذر والمحاكي والتوقيع والمُثبِّت الموجودة (found) هي تيليمتري أو نص دعم |

---

## 11. مكوِّنات ذات صلة ليست سلامة عميل (client attestation)

| المكوِّن | الحقائق | المستوى |
|-----------|-------|------|
| `com.whatsapp.integrityai` | `IntegrityAiOrchestrator`، `ScamDetectorImpl`، تنزيل نموذج (`IntegrityAiModelDownloadCoordinator`، فئة الجهاز)، واجهة اختيار المشاركة `ScamDetectionSettingsActivity`؛ علامة مخزن النتائج `IntegrityAi/ScamDetectionResultStore`؛ مُصنِّف native مُسمَّى `kaleidoscope` لم يُعاد التحقق منه في هذا الإصدار (2.27.2.2: بحسب research archive، يُقرأ `kaleidoscope` في `librust.so` كمُتحقِّق من نوع ملف المرفقات، مُتحقِّقات zip/gz/PDF/`was` ومطابقة jpeg/png، بلا نصوص ban/scam/phishing؛ "ليس مُصنِّف سلامة" هو inferred؛ `review/ScamVerdictReviewWorker` يقرأ الجدول `integrity_analysis_result`، والتسميات والإجراءات المُقيَّدة unknown) | found (البنية)؛ الجزء native unknown |
| `com.whatsapp.bizintegritysignals` | جالب (fetcher) ومُدير GraphQL لإشارات سلامة الأعمال الظاهرة في الواجهة | found |
| `com.whatsapp.waffle.wfac` | واجهة قرار الحظر (`WfacBanActivity`، `WfacBanDecisionFragment`، `WfacUnbanDecisionFragment`) | found |
| `com.whatsapp.waffle.accountlinking` وما يُشابهها | ربط الحساب، تسجيل دخول موحَّد (SSO)، النشر المتعدِّد (crossposting)، فحص العمر (مجلدات 2.27.2.2: accountlinking، age، api، clientcacheprivate، companions، crossposting، deeplink، foagraph، foalinking، integration، reglinkingupsell، sso، wfac؛ قد يكون `clientcacheprivate` و `foalinking` جديدَين، الغرض unknown) | found |

---

## 12. التدفق من البداية إلى النهاية (End-to-end)

معرّفات الأصناف في المخطط هي لـ 2.26.41.6؛ المقابِلات في 2.27.2.2 موجودة في 1.1. لم يُعَد تعقُّب شكل التدفق من البداية إلى النهاية في 2.27.2.2؛ التغييرات هي استبدال عملاء Gpia لـ `C45007Jkc`، وقيمة `gpia` من نوع `byte[]`، والموقِّع القابل للاستدعاء من JNI (2.4)، و WASafe غير الـ stub (4.2a).

```
[Registration screens: RegisterPhone / VerifyPhoneNumber]
    │  C45007Jkc.A00  prepareIntegrityToken (cloud project 293955441834, tag register_phone / verify_phone)
    │  K49.A0s  "regtime_ka": C25730yT.A03(static)  nonce = static pubkey
    │      └── JniBridge.jvidispatchIOO(1, ctx, chain)  ──►  [native wamsys]  (use unknown)
    ▼
[K49 HTTP: exist / verifySecurityCode]
    │  if ab-prop 3753:  gpia = standard-API token, requestHash = b64(static pubkey)
    ▼
[WA registration server]  (validation not observed)

[Connected session]
    │  handleConnected ─► job "sendKeystoreAttestation"
    │  ab-props 1934 && 1935, once per 86400 s
    │  C25730yT.A03(dynamic, nonce = static pubkey) ─ AndroidKeyStore EC key, challenge = ts ‖ 0x1F ‖ nonce
    ▼
<ib><keystore_attestation>DER chain, root first</keystore_attestation></ib>
    ▼
[WA server]  (use unknown)

[Native libwhatsapp]  WAJIntegrityGpiaStatusRequest ─► classic IntegrityManager via JNI   (inferred link)
    │  JniBridge callback sendAttestationResult
    ▼
<ib><integrity_payload>token</integrity_payload></ib>   (node code 194)
    ▼
[WA server]  (use unknown)

[Companion pairing]
    │  C0YS startcompanionreg ─► H1K (chain cache) + H1J (GPIA token, tag md-pairing)
    ▼  consumer of cached bytes/token: unknown

[Telemetry, daily and common attributes]
    │  6251 signature match, 10255 Play installer, 15611 wasafe constant
    │  wam_daily: is_rooted, is_genymotion, is_using_custom_rom, is_whatsapp_plus_user, install_source
    ▼
[WA server]  (use unknown)
```

---

## 13. المجاهيل (Unknowns)

| السؤال | سبب كونه unknown |
|----------|-------------|
| تحقق الخادم وتطبيقه الإلزامي لأي رمز (token) | جانب الخادم، لم تُرصَد حركة مرور (traffic) |
| ما يُحرِّك `WAJIntegrityGpiaStatusRequest` الأصلي (native) وكيف يُبنى الـ nonce | الكود native المُجرَّد من الرموز غير مُتعقَّب (مُفكِّك المكتبة الكبيرة غير متوفِّر هنا) |
| من أين تنشأ بيانات إدخال WASafe وما معنى `1090327562` | لم يُعثر على مُنتِج في الأكواد native المُجرَّدة من الرموز. 2.27.2.2: الرقم هو معرّف بناء التطبيق (4.1)، حُسم؛ ويبقى مصدر البيانات unknown (`Create` تبني كتلتها الخاصة بحجم 240 بايتاً، 4.2a) |
| اشتقاق مفتاح WASafe من السر المشترك X25519 إلى مفتاح AES-GCM (KDF) واشتقاق nonce الخاص بـ GCM (4.3a) | لم يُعَد تفكيكه؛ هيئات الدوال بعد خطوة ECDH غير مُتعقَّبة |
| قيمة/تدوير المفتاح العام للخادم في WASafe (4.3a) | يوفره المستدعي (caller) عبر `WASafeDepsCryptoInputSetServerPublicKey`، لم يُعثر على مُنتِج |
| إشارات الجهاز الملموسة لـ WASafe وقيم تعداد (enum) `WASafeDetectionType` (4.3a) | 2.26.41.6: `WASafeSignalsPrepare` هي دالة وهمية (stub) (4.2). 2.27.2.2: توجد فحوصات حقيقية (4.2a) لكن أسماء خصائصها ومسارات ملفاتها ورموزها مُشفَّرة في حالة السكون ولم تُفكّ؛ لم تُقرأ وسائط `Configure` / `Prepare` الفعلية من `libwhatsapp.so` |
| استخدام الخادم لرموز VM في WASafe `0x564d01`..`0x564d0a` (4.2a) | لا دليل من الخادم؛ قراءة "VM" هي inferred من النصف العالي ASCII |
| استخدام native لبايتات التصديق وقت التسجيل | فقط مدخل JNI (`jvidispatchIOO(1)`) مرئي |
| مستهلِكو سلسلة `H1K` المخزَّنة مؤقتاً ورمز `H1J` | مواقع الاستدعاء غير محدَّدة في الكود المُفكَّك |
| معنى خاصية ab 10266 ومعرِّفات الميزات (feature IDs) لـ `jnidispatchIII` | قيم فقط |
| مصدر `is_monkeyrunner_running`، الشرط الدقيق لـ `is_genymotion` | غير مُتعقَّب في 2.26.41.6؛ تُعقِّب في 2.27.2.2 (خرج `ps` يحتوي `com.android.commands.monkey`؛ ملف أو حزمة Genymotion daemon، 6.1) |
| مُستدعو (callers) `C25730yT.A07` (التوقيع) | لم يُعثر على أي منها في 2.26.41.6؛ ثغرات التفكيك ممكنة. 2.27.2.2: عُثر على مُستدعين (`JniBridge.jnidispatchOO` الحالة 4، `X/NrS`، 2.4)؛ الحمولة native التي تُوقَّع ووجهة التوقيع unknown |
| هل يوجد أي تطبيق إلزامي (enforcement) لأعلام التيليمتري | لا فرع كود موجود؛ الخادم unknown |
