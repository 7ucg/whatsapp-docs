<!-- src-sha1: 9ac0aeae0f85e804ff5ab7d0438508b5e39e4fbd -->
# WhatsApp Linked-Device Pairing — Full RE Report
**الإصدار:** 2.26.41.6 | **التاريخ:** 2026-10-17
**النطاق:** جانب الجهاز الأساسي من إقران الأجهزة المرتبطة، مسار رمز QR، مسار رقم الهاتف / رمز الإقران، stanzas `pair-device` و `pair-success`، مادة المفاتيح، هوية الجهاز الموقّعة ADV وقائمة فهرس المفاتيح، قائمة الأجهزة وحدودها، فصل الارتباط، الأخطاء، مقارنة Baileys

---

## 1. ما هي هذه الآلية من الناحية التقنية

الجهاز المرتبط (المرافق) هو نقطة نهاية ثانية لنفس الحساب. يقوم الهاتف الأساسي بتفويضه عبر إصدار هوية موقّعة ADV (account device verification) على مفتاح هوية الجهاز المرافق. كل ما يُذكر هنا تحليل ثابت للـ APK المفكوك؛ لم يُسجَّل أي شيء على السلك. المستوى: **found** = موجود في الكود، **inferred** = مُستنتج من الكود، **unknown** = غير محسوم.

الأسماء المشوّشة (obfuscated) تختلف من بنية إلى أخرى، وأُعيد تحديدها هنا من نصوص ثابتة في 2.26.41.6. متن التقرير هو 2.26.41.6؛ وأُجريت إعادة تحقق جزئية في 2.27.2.2 (إصدار consumer، ثابتة، 2026-12-31) وُسمت داخل النص وتُلخَّص في 1.1؛ لم يُرفع رقم الإصدار في الترويسة لأن 5.2 و6.2 و8.x و9.5-9.6 لم تُقرأ من جديد.

| الكيان | الاسم في 2.26.41.6 | الدور |
|--------|----------------|------|
| منسّق QR/الإقران | `C45850K0w` (سابقة السجل `CompanionDeviceQrHandler`) | يحلّل QR، يبني بروتوهات ADV، يرسل `pair-device` |
| باني IQ لـ `pair-device` | `RunnableC46606KYf` | يبني الـ IQ |
| مساعد طلب/استجابة `pair-device` | `KRI` (`devicePairRequest/*`) | الإرسال، إعادة المحاولة، تحليل `device` / `companion-props` / تلميحات إعادة المحاولة |
| موجّه الأخطاء | `C44661Jem` | يربط رمز خطأ الخادم بدالة استدعاء واجهة المستخدم |
| محلّل نص QR | `C45741Jxy` → `C45423Jrn` | من حمولة QR إلى بيانات الإقران |
| بيانات الإقران المحلَّلة | `C44423JaU` | المرجع (ref)، مفاتيح المرافق، سر ADV، المنصة |
| أداة ADV | `C24270w6` (`CompanionDeviceAdvUtil`) | rawId، فهرس المفتاح، الطابع الزمني، بناء وتوقيع قائمة فهرس المفاتيح |
| محدِّث قائمة فهرس المفاتيح | `C24250w4` (`DeviceKeyIndexListUpdateHandler`) | يدفع القائمة الموقّعة إلى الخادم |
| مُحقِّق ADV | `C24230w2` (`DeviceADVInfoHandler`) | يتحقق من الهويات والقوائم المرصودة على السلك |
| معالج إشعار قائمة الأجهزة | صنف مجهول داخل `C1S0` (`DeviceUpdateNotificationHandler`)، `RunnableC29334CoL` | إشعار `devices` |
| معالج إشعار رمز الربط | `C10J` (`LinkCodeCompanionRegNotificationHandler`) | رقم الإشعار 252 |
| مدير رمز الربط (الجانب الأساسي) | `KZ3` (رمز الإدخال، `primary_hello`)، `KYB` (`companion_finish`)، `C10L`، `C77` | مسار رمز الإقران |
| أداة تشفير رمز الربط | `K1T` (`CompanionRegWithLinkCodeUtil`) | HKDF، PBKDF2، base32 |
| مدير الأجهزة | `C0XQ` (`companion-device-manager`) | القائمة، تسجيل الخروج |
| مساعد الإزالة | `C28905Ch6` (`DeviceRemoveRequestProtocolHelper`) | `remove-companion-device` |
| غلاف Curve الخاص بـ Signal | `C38851hm` | مزوّد `org.whispersystems.curve25519` "best" |
| أصناف بروتو ADV | `C25815BBy`، `C25792BBb`، `C25785BAt`، `C25786BAu`، `BCB` | انظر القسم 5 |
| DeviceProps | `C43105IrG` (التعداد `EnumC25120ArW`) | `companion-props` في نتيجة `pair-device` |
| خصائص العميل | `C43107IrI` | عنصر `client-props` الفرعي |
| نوع الحساب/التشفير | `EnumC32116E1o` | `E2EE` 0، `HOSTED` 1، `NON_E2EE` 2 |

توجد ثلاثة أنماط دخول في واجهة المستخدم للجهاز الأساسي (`EnumC26221BZl`): `QR_CODE`، `PHONE_NUMBER_AND_CODE`، `EXTERNAL_DEEPLINK_QR_CODE` (found؛ 2.27.2.2: الأسماء الثلاثة كلها ما زالت موجودة في `X/Pv4`).

يحتوي نفس الـ APK أيضًا على كود تسجيل دور المرافق (آلة الحالات `C0YS`، سجلات `companion/registration/*`). هذا خارج نطاق التقرير؛ لا يُشرح سوى الأجزاء التي يحتاجها الجهاز الأساسي لاستلام ما يرسله (القسم 9.6).

### 1.1 خريطة الأسماء لـ 2.27.2.2 (consumer، أُعيد تحديدها بالنصوص؛ found)

كل معرّف مشوّش في هذا التقرير هو معرّف 2.26.41.6 ما لم يُوسَم بخلاف ذلك؛ تتغيّر المعرّفات مع كل بنية، وعدة معرّفات من 2.26.41.6 صارت الآن تسمّي أصنافًا غير ذات صلة في 2.27.2.2 (مثل `LX/R9f` و`LX/RAN` و`LX/RA1` و`LX/RUe` موجودة لكنها ليست رسائل الإقران الصامت). المعرّفات المُعاد تحديدها، مطابَقة بالنص المقتبس لا بالموضع:

| الدور (معرّف 2.26.41.6) | معرّف 2.27.2.2 | طُوبق بـ |
|---------------------|-------------|------------|
| منسّق QR/الإقران (`C45850K0w`) | `X/R1N` | `CompanionDeviceQrHandler/handleQrCode/invalid qr code, missing companion identity key or adv secret`، `Hosted pairing is not supported`، `startPairDevice invalid local ts`، مهلة 32000 ms (`0x7d00`) |
| بانيّ IQ الخاص بـ `pair-device` (`RunnableC46606KYf`) | `X/RRi` | `defense mode friction triggered`، `pairing for hosted device is not supported on the consumer build`؛ الأعلام **29500** (`0x733c`) و**18193** (`0x4711`) و**28161** (`0x6e01`) تُقرأ هنا |
| مساعد طلب/نتيجة `pair-device` (`KRI`) | `X/RIx` | `retry-after-challenges`، `retry-with-method`، `shortcake-with-passkeys`، `companion_qr_origin_source`، `retry-ts`، `encryption-metadata`، `client-props`؛ رمز النتيجة 219 (`0xdb`)، `ttl` 432000 ث (`0x69780`)، تأخير إعادة المحاولة 3000 ms x 3.0 |
| محلّل نص QR (`C45741Jxy`) | `X/QxU` | `linked_devices#`، `invalid ref` |
| أداة ADV / محدِّث قائمة فهرس المفاتيح / المتحقق (`C24270w6` / `C24250w4` / `C24230w2`) | `X/14v` / `X/14u` / `X/14s` | `CompanionDeviceAdvUtil`، `getTimestampSec invalid ts` / العلم **477** (`0x1dd`)، `key index list update fails for more than 5 times` / `fail to verify account signature`، `advTimestampMismatch`، `incoming key-index not matching local state` |
| معالج إشعار قائمة الأجهزة (صنف مجهول داخل `C1S0`) | `X/14r` (`unknown type of device notification`)، `SyncDeviceNotificationRunnable` = `X/F6x` | نصوص |
| معالج إشعار رمز الربط (`C10J`) / جانب hello و`primary_hello` (`KZ3`) / معالجة `companion_finish` (`KYB`) / أداة رمز الربط (`K1T`) | `X/17f` / `X/RRw` / `X/RQr` / `X/QzP` | `LinkCodeCompanionRegNotificationHandler`، `companion_finish`؛ `companion hello is null or expired`؛ `primary identity doesn't match`، `invalid linkCodePairingWrappedKeyBundleDecrypted`؛ `CompanionRegWithLinkCodeUtil`، PBKDF2 في `QzP.A02` |
| مساعد الإزالة (`C28905Ch6`) | `X/JgR` | `DeviceRemoveRequestProtocolHelper`، `remove-companion-device`، 32000 ms |
| موجّه الأخطاء (`C44661Jem`) | `X/RMO` / `X/RMN` (الاستدعاءات `onCompanionPlatformRestricted`، `onCompanionTooOld`) | `receive 465 error`؛ لم تُتتبَّع دالة التوجيه نفسها من جديد |
| DDL جدول الأجهزة (`C1h8`) | `X/29D` | `history_sync_config_protobuf` |
| DeviceProps / PlatformType (`C43105IrG` / `EnumC25120ArW`) | `X/28X` / `X/Q47` | ثوابت `*_FIELD_NUMBER`؛ الترتيبات `0x0`..`0x1e` |
| خصائص العميل (`C43107IrI`) | `X/PXB` | حقول البروتو (3.6) |
| نوع الحساب/التشفير (`EnumC32116E1o`) / أنماط الدخول (`EnumC26221BZl`) / أحرف منصة QR (`EnumC26332BbY`) | `X/DcO` (`A02` = HOSTED) / `X/Pv4` / `X/Pzi` | فحص الاستضافة `(accountType == HOSTED) == (platform == 0x14)` في `R1N`؛ جداول نصوص التعداد |

لم تُعَد تسميتها في 2.27.2.2 (تبقى بمعرّفات 2.26.41.6): مدير الأجهزة `C0XQ`، غلاف المنحنى `C38851hm` (الصنف القياسي `org.whispersystems.curve25519.NativeCurve25519Provider` ما زال موجودًا)، أصناف بروتو ADV `C25815BBy` / `C25792BBb` / `C25785BAt` / `C25786BAu` / `BCB` (أُعيد التحقق من تخطيط حقولها في 5.1)، ثوابت البادئات `AbstractC051108f`.

أُعيد التحقق منه في 2.27.2.2 (ثابت، `found`): نصوص تحليل QR، و`Canonical Ent Companion Nonce Encrypt` (`QzP`)، و`shortcake-passkey-handoff-v1` (`X/Qn0`)، ونصوص الفحص المحلي في 3.2، وحد الإخفاقات الخمسة والمهل في 5.3/7.1 (32000 ms)، وثوابت تأخير إعادة محاولة `pair-device` (3000 ms، المعامل 3.0؛ عدد المحاولات 3 لم يُقرأ من جديد)، و`ttl` 432000، والأعلام 477 / 3816 (`0xee8`، `X/17f`) / 15550 (`0x3cbe`) / 18193 / 28161 / 29500، و`md_linked_devices_max_devices_limit`، و`at_device_limit`، ونصوص سجل التحقق ADV في 5.5، و`device_id should be 99 for hosted device`، وأبجدية رمز الربط، و`invalid-primary-adv-key-length`، و`pairing_handoff_proof`. التغييرات المكتشفة موسومة داخل النص (2.27.2.2) في 3.1 و3.6 و3.7 و5.2a و6.3 و7.2 و9.3 و9.3a و9.3b و9.3c.

---

## 2. مسارات الإقران نظرة عامة

| المسار | المُحفِّز على الجهاز الأساسي | ما يرسله الجهاز الأساسي | السر الذي يربط الأساسي بالمرافق |
|------|--------------------|---------------|----------------------------------------|
| QR | مسح `https://wa.me/settings/linked_devices#<payload>` (أو `whatsapp://settings/linked_devices#<payload>`) | `iq xmlns=md` `pair-device` | `adv secret` من الحقل الرابع في QR |
| رقم الهاتف + الرمز | `notification` `link_code_companion_reg` بمرحلة `companion_hello`، يكتب المستخدم رمزًا من 8 خانات | `primary_hello`، ثم (بعد `companion_finish`) نفس `pair-device` | `adv secret` مُشتق من نتيجتي X25519 بالإضافة إلى قيمة عشوائية (القسم 4.4) |

يتقارب المساران عند كائن واحد `C44423JaU` وعند IQ واحد هو `pair-device` (found: تبني `KYB` كائن `C44423JaU` من حزمة `companion_finish` بنفس المُنشئ (constructor) `C45850K0w.A01` المستخدم لـ QR).

---

## 3. مسار QR (جانب الجهاز الأساسي)

### 3.1 حمولة QR

تحذف `C45741Jxy.A01` البادئة `https://wa.me/settings/linked_devices#` أو `whatsapp://settings/linked_devices#` ثم تفكّ ترميز URL للباقي. تقسّم `A02` على `,` (found):

| الفهرس | المحتوى | الترميز | الاستخدام |
|-----|---------|----------|-----|
| 0 | `ref` | نص | مرجع الإقران؛ أي `ref` يبدأ بـ `CAPI_` يُرفض (`invalid ref`) |
| 1 | المفتاح العام للمرافق | base64 | يُرسل كـ `pub-key`، ومِلح (salt) لمفتاح الـ nonce (3.4). الاسم مُستنتج: مفتاح Noise الثابت (`companion_server_auth_key_pub` في مسار الكود) |
| 2 | مفتاح هوية المرافق | base64، 32 بايت، يضيف المحلّل `0x05` (نوع Curve25519) | يُوقَّع عليه بتوقيع الحساب |
| 3 | `adv secret` | base64 | مفتاح HMAC لغلاف ADV |
| 4 | رمز المنصة (اختياري) | حرف واحد | يُقابل نوع منصة؛ `j` = جهاز مُستضاف (hosted) |

- أقل من 3 أجزاء: `qrData/processQR/error/invalid_code parts`. غياب مفتاح الهوية أو `adv secret` (QR قديم بثلاثة حقول): `invalid qr code, missing companion identity key or adv secret` ← رمز محلي **-9**.
- جدول رموز المنصة (مستقل عن `EnumC26221BZl`، `EnumC26332BbY`): `0` UNKNOWN، `1` CHROME، `2` EDGE، `3` FIREFOX، `4` IE، `5` OPERA، `6` SAFARI، `7` DESKTOP، `8` UWP، `9` OTHER_WEB، `a` IOS_TABLET، `b` IOS_PHONE، `c` IOS_CATALYST، `d` ANDROID_TABLET، `e` ANDROID_PHONE، `f` ANDROID_AMBIGUOUS، `g` WEAR_OS، `i` AR_DEVICE، `j` HOSTED_DEVICE، `k` VR، `l` SMARTGLASSES، `n` WAIL_WAI، `o` WAIL_ALEXA (found). (2.27.2.2: يحتوي الجدول في `X/Pzi` أيضًا على `h` AR_WRIST (بين `g` و`i`؛ غير موجود في القائمة أعلاه) و`p` AUTOMOTIVE بعد `o`؛ الحرف `m` غير مستخدم؛ قائمة 2.26.41.6 أعلاه لم تتغيّر فيما عدا ذلك، found.) يُستخدم فقط لفحص الاستضافة (hosted) والتسجيل (3.2).

### 3.2 الفحوص المحلية قبل إرسال أي شيء

| الفحص | الكود | الرمز المحلي |
|-------|------|------------|
| يحتوي QR على مفتاح الهوية و `adv secret` | `C45850K0w.A01` | -9 |
| تطابق علم الاستضافة: `(accountType == HOSTED) == (platform int == 20)` | `A01` | -13 |
| عملية إقران أخرى قيد التنفيذ (`kri.A0N`، أو مدير الأجهزة المرافقة مشغول) | `A04` | -17 |
| طابع ADV الزمني المحلي صالح (`C24270w6.A00() != -1`) | `A04` | -8 |
| جهاز مرافق مُستضاف (hosted) | `A04`: `Hosted pairing is not supported` | -10 |
| حاجة إلى احتكاك وضع الدفاع (defense mode) | `RunnableC46606KYf`: `defense mode friction triggered` | -20 (إعادة محاولة مع تحديات) |

إقران الأجهزة المُستضافة محظور من جانب العميل في هذه البنية (`pairing for hosted device is not supported on the consumer build`).

### 3.3 قبل الـ IQ: تنظيف syncd وفهرس المفتاح

1. إذا كانت حالة syncd غير نظيفة (`sync-manager/shouldCleanUpSyncdOnPairing`)، يُنظِّف التطبيق syncd أولًا ثم يستمر (`handleSyncdDirty clean syncD before companion dereg`) (found).
2. `incrementCurrentKeyIndex` (في `RunnableC46617KYr`):
   - لا يوجد rawId أو فهرس مخزّن: rawId عشوائي جديد، فهرس 1؛
   - لا توجد أجهزة مرافقة مرتبطة: `rawId + 1`، الفهرس يبقى 1؛
   - توجد أجهزة مرافقة: `currentIndex + 1`؛ عند الفائض (overflow) يصبح rawId + 1 وتُسجَّل جميع الأجهزة خروجًا (`C24270w6.A03`).
3. `ts = C24270w6.A00()` (القسم 5.4).

### 3.4 ما الذي يُبنى

في `C45850K0w.A00`، حيث `E` = مفتاح هوية المرافق (32 بايت، خام)، `P` = زوج مفاتيح هوية الجهاز الأساسي (Curve25519)، `S` = `adv secret`:

| الخطوة | العملية | المستوى |
|------|-----------|------|
| 1 | `ADVDeviceIdentity` `{rawId, timestamp=ts, keyIndex=currentIndex, accountType, deviceType}` | found |
| 2 | توقيع الحساب = `Curve25519 sign(P.priv, prefix ‖ details ‖ E)`؛ البادئة `06 00` (للاستضافة `06 05`) | found |
| 3 | `ADVSignedDeviceIdentity` `{details, accountSignatureKey = P.pub, accountSignature}` (`deviceSignature` يُترك خاليًا: يضيفه المرافق) | found |
| 4 | `ADVSignedDeviceIdentityHMAC` `{details = serialized step 3, hmac = HMAC-SHA256(key = S, data = step 3 bytes), accountType}`؛ للاستضافة البيانات هي `06 05 ‖ bytes` | found |
| 5 | `BCB` (ADVKeyIndexList) من `C24270w6.A01`، موقّعة بواسطة `A02` ← `ADVSignedKeyIndexList` (5.3) | found |
| 6 | مفتاح nonce `K = HKDF-SHA256(salt = pub-key, IKM = S, info = "Canonical Ent Companion Nonce Encrypt", 32 B)`، مُغلّف كعنصر فرعي `pem` | found (الاستخلاص)؛ الغرض مُستنتج |
| 7 | اختياري `encryption-metadata` (`C38898Gvq`): `encrypted_key`، `nonce`، `encrypted_data`، `auth_tag`، من `AuthProofHelper` (تشفير كلمة مرور الحساب، تسمية `rsa2048`) | found (البنية)؛ ما تبرهنه غير معروف |
| 8 | اختياري `client-props` (`C43107IrI`، القسم 3.6) | found |

تفصيل الخطوة 6: عنصر `pem` يحمل الوسوم `version=1`، `algorithm=rsa2048`، `ttl ts_s = 5 days`، `key_id=1`، لكن عنصره الفرعي يحمل `key.getEncoded()` لخرج HKDF البالغ 32 بايت (`SecretKeySpec` بخوارزمية `AES-GCM`). الوسم والمحتوى لا يتطابقان؛ السبب غير معروف. استخدام الخادم مُستنتج (يُشفّر الخادم nonce خاصًا بكل جهاز للمرافق؛ قارن بعمود `companion_meta_nonce`).

### 3.5 الـ IQ الخاص بـ `pair-device` (من الجهاز الأساسي إلى الخادم)

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md" id="…">
  <pair-device>
    <ref>…</ref>                                    <!-- QR field 0 -->
    <pub-key>…</pub-key>                            <!-- QR field 1 -->
    <device-identity>ADVSignedDeviceIdentityHMAC</device-identity>
    <key-index-list ts="…">ADVSignedKeyIndexList</key-index-list>
    <client-props>…</client-props>                  <!-- optional -->
    <pem version="1" algorithm="rsa2048"><pem>…</pem><ttl ts_s="432000"/><key_id>1</key_id></pem>
    <encryption-metadata version="1" algorithm="rsa2048">…</encryption-metadata>   <!-- optional -->
    <companion_qr_origin_source>1|2</companion_qr_origin_source>
    <challenges><supported><friction variant="1"/><passkey-create/></supported>
                <completed>…</completed></challenges>                              <!-- optional -->
  </pair-device>
</iq>
```

found: جميع أسماء العناصر الفرعية، قيمة الوسم `ts` (طابع زمن قائمة فهرس المفاتيح)، زمن الانتظار **32000 ms** (`c10140Tq.A0Q(…, 219, 32000L)`). `companion_qr_origin_source` تساوي `1` لقيمة الدخول 3 و `2` لقيمة الدخول 5 (معنى أعداد الدخول غير معروف). ترتيب العناصر الفرعية الدقيق وفرع `companion_qr_origin_source` مشوَّشان جزئيًا من قِبل أداة فك الترجمة (decompiler)؛ يُعامَل الترتيب كغير مؤكَّد.

### 3.6 `client-props` (`C43107IrI`)

| الحقل | العدد | النوع | يُضبط عند |
|-------|--------|------|----------|
| `isChatDbLidMigrated` | **1** | bool | اكتمال ترحيل قاعدة بيانات الدردشات إلى LID |
| `isSyncdPureLidSession` | **2** | bool | وجود علم جلسة LID خالصة في syncd |
| `isSyncdSnapshotRecoveryEnabled` | **3** | bool | علم الاستعادة |
| `isHsThumbnailSyncEnabled` | **4** | bool | علم مزامنة الصور المصغّرة لتاريخ المحادثات |
| `subscriptionSyncPayload` | **5** | bytes | يُبنى عند تفعيل مزامنة md (`buildSubscriptionSyncPayload`) |
| `isBotJidDbMigrated` | **6** | bool | ترحيل قاعدة بيانات JID الخاصة بالبوت |
| `companionAddPeerPayload` | **7** | bytes | (2.27.2.2، found: حقل في `X/PXB`؛ موجود في بروتو 2.26.45.10، غائب في 2.26.41.6؛ ما الذي يملؤه لم يُتتبَّع) |
| `isCompanionRegistrationFgsEnabled` | **8** | bool | (2.27.2.2، found: الحقل موجود منذ 2.26.45.10؛ يوحي الاسم بعلم خدمة في المقدمة (foreground service) لتسجيل المرافق، inferred) |
| `isCompanionPairingProgressUiEnabled` | **10** | bool | (2.27.2.2، found: الحقل موجود منذ 2.26.47.6؛ يوحي الاسم بعلم واجهة تقدّم الإقران، inferred؛ الحقل 9 غير معرَّف) |

### 3.7 معالجة النتيجة (`KRI.CFS`)

عناصر نتيجة النجاح (found):

| العنصر | الاستخدام |
|-------|-----|
| `device` بالوسم `jid` | `DeviceJid` الجديد للمرافق؛ رقم جهاز **99** يُقابَل مع مدخلة منصة الاستضافة |
| `companion-props` | بروتو `DeviceProps` (`C43105IrG`): `os` **1** (نص)، `version` **2** (رسالة)، `platformType` **3** (تعداد)، `requireFullSync` **4** (bool)، `historySyncConfig` **5** (رسالة)؛ (2.27.2.2: أيضًا `deviceName` **6**، نص؛ الحقول 1-6 أُعيد التحقق منها في `X/28X`، found) |
| `retry-ts` بالوسم `ts` | الخادم يطلب طابعًا زمنيًا أحدث؛ يعيد التطبيق المحاولة (`RunnableC46585KXj`) |
| `retry-after-challenges` | عناصر فرعية `friction` (الوسم `variant`، يجب أن يكون `1`، اختياري `location` بصيغة "lat,lon") أو `passkey-create` (الوسم `created`) |
| `retry-with-method` | عناصر فرعية `qr-code` أو `shortcake-with-passkeys`؛ إذا وُجد الثاني يُخزَّن مفتاح التسليم (handoff) ذو 32 بايت (HKDF لـ `adv secret`، info `shortcake-passkey-handoff-v1`) (`PairingHandoffKeyHolder`)، محجوب بعلم تجريبي (abprop) (2.27.2.2: النص وحامل المفتاح أُعيد التحقق منهما؛ المفتاح يتحكم لاحقًا بعلم `handoffSkip`، 9.3c) |

عند النجاح يخزّن التطبيق سجل الجهاز `CJY` (نص عشوائي base64 بطول 24 بايت، `adv_key_index` = الفهرس الحالي، `requireFullSync`)، ويحفظ طابع زمن قائمة فهرس المفاتيح كـ `adv_timestamp_sec` (`C24270w6.A05`)، ويبدأ حالة مزامنة التاريخ (`C8N`).

فشل التسليم (`Bog`): حتى **3** إعادات محاولة، تأخير `3000 * 3^(n-1)` ms (3 ث، 9 ث، 27 ث) إذا كان علم إعادة المحاولة مفعّلًا (found)؛ ثم استدعاء خطأ.

---

## 4. مسار رقم الهاتف / رمز الإقران (جانب الجهاز الأساسي)

### 4.1 الخطوات

| # | الاتجاه | Stanza / الإجراء | الصنف |
|---|-----------|-----------------|-------|
| 1 | المرافق ← الخادم ← الجهاز الأساسي | `notification` `link_code_companion_reg`، `stage=companion_hello` | `C10J` (رقم 252) |
| 2 | الجهاز الأساسي | يخزّن الـ hello، يُظهر إشعارًا ← `CompanionHelloConfirmationActivity` / شاشة إدخال الرمز | `C10J`، `C77`، `JYJ` |
| 3 | المستخدم | يكتب الرمز المكوَّن من 8 خانات | `LinkedDevicesEnterCodeActivity` |
| 4 | الجهاز الأساسي ← الخادم | `iq xmlns=md type=set` `link_code_companion_reg stage=primary_hello` | `KZ3` (زمن الانتظار 120000 ms) |
| 5 | الخادم ← الجهاز الأساسي | `notification` `stage=companion_finish` | `C10J` ← `KYB` الحالة 0 |
| 6 | الجهاز الأساسي ← الخادم | IQ `pair-device` (القسم 3.5) | `C45850K0w` |
| 7 | مراحل أخرى | `refresh_code` (الجهاز الأساسي يطلب تحديث الرمز، الوسم `force_manual_refresh`) | `C10J` |

### 4.2 إشعار `companion_hello` (found)

| العنصر | الاستخدام |
|-------|-----|
| `link_code_pairing_wrapped_companion_ephemeral_pub` | مفتاح X25519 المؤقت (ephemeral) للمرافق، مُغلَّف بالرمز (4.3) |
| `companion_server_auth_key_pub` | يصبح لاحقًا `pub-key` في `pair-device` |
| `link_code_pairing_ref` | مرجع الجلسة (نص) |
| `companion_platform_id` | نص معرّف المنصة |
| `companion_platform_display` | اسم العرض |
| الوسم `should_show_push_notification` | `true` ← إشعار دفع (push) |

الحالة المحفوظة (`C77`/`CE4`، SharedPrefs JSON `companion_reg_with_link_code_companion_hello_info_json`): المرجع، معرّف المنصة، المفتاح المُغلَّف، مفتاح مصادقة الخادم، انتهاء الصلاحية `now + min(360000, flag 3816 * 1000)` ms. انتهاء صلاحية الـ hello أو غيابه ← "companion hello is null or expired" (حالة واجهة المستخدم 2). hello أحدث بمرجع مختلف يلغي المرجع السابق (`KRJ.A00(oldRef, "true")`).

### 4.3 تشفير الرمز والتغليف (found)

| العنصر | القيمة |
|------|-------|
| الرمز | 5 بايتات عشوائية ← 8 خانات، 5 بتات لكل خانة، الأبجدية `123456789ABCDEFGHJKLMNPQRSTVWXYZ` (32 رمزًا، بدون `0 I O U`) (`K1T.A00`، يولّده المرافق) |
| الرمز ← المفتاح | PBKDF2-HMAC-SHA256، **131072** تكرارًا، 256 بت، كلمة السر = خانات الرمز، الملح (salt) = أول 32 بايت من الحزمة المُغلَّفة (`K1T.A02`) |
| المفتاح المؤقت المُغلَّف | `[salt 32 ‖ IV 16 ‖ AES-256-CTR ciphertext]`، النص الصريح = مفتاح عام X25519 بطول 32 بايت؛ يجب أن يكون الطول ≥ 48 |
| ردّ الجهاز الأساسي | يُنشئ الجهاز الأساسي زوج مفاتيحه المؤقت الخاص، ويُغلّف مفتاحه العام بنفس الطريقة (ملح جديد 32 بايت، IV من 16 بايت، نفس الرمز) |

### 4.4 `primary_hello` و `companion_finish`

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md">
  <link_code_companion_reg stage="primary_hello">
    <link_code_pairing_wrapped_primary_ephemeral_pub>salt32‖iv16‖ct</…>
    <primary_identity_pub>32 B primary identity key</primary_identity_pub>
    <link_code_pairing_ref>ref</link_code_pairing_ref>
  </link_code_companion_reg>
</iq>
```

عناصر إشعار `companion_finish`: `link_code_pairing_wrapped_key_bundle`، `companion_identity_public`، `link_code_pairing_ref`. معالجة الجهاز الأساسي في `KYB` الحالة 0:

1. `eph = X25519(primary eph priv, companion eph pub)` (مخزّن منذ وقت `primary_hello`).
2. تخطيط الحزمة `[salt 32 ‖ nonce 12 ‖ AES-256-GCM ciphertext+tag]`، بحدٍّ أدنى 44 بايت.
3. المفتاح = HKDF-SHA256(salt = bundle salt, IKM = `eph`, info = `link_code_pairing_key_bundle_encryption_key`, 32 B).
4. النص الصريح = `companion identity pub (32) ‖ primary identity pub (32) ‖ random (32)`.
5. الفحوص: يجب أن تطابق هوية الجهاز الأساسي مفتاح هويته الخاص؛ ويجب أن تطابق هوية المرافق `companion_identity_public` من الإشعار؛ وإلا يُسقَط المرجع ويحصل واجهة المستخدم على حالة خطأ.
6. `adv secret = HKDF-SHA256(salt = 32 zero bytes, IKM = eph ‖ X25519(primary identity priv, companion identity pub) ‖ random, info = "adv_secret", 32 B)` (`K1T.A03`).
7. مفتاح التسليم (handoff) = HKDF(adv secret, info `shortcake-passkey-handoff-v1`) (مخزّن أيضًا في `C44423JaU`).
8. يُبنى `C44423JaU` بـ `pub-key` = `companion_server_auth_key_pub`، هوية المرافق، `adv secret` ← نفس IQ `pair-device` كما في مسار QR.

تبادل ECDH المؤقت الخارجي موجود فعلًا (وهو IKM لعملية HKDF في الخطوة 3). ملاحظة من بنية سابقة قالت "لا يوجد ECDH في هذه المرحلة"؛ هذا خاطئ في هذه البنية.

علامات الخطأ على جانب الجهاز الأساسي: `getCompanionPairingDataOnCompanionFinish ref not exists`، `decryption fail`، `primary identity doesn't match`، `companion identity doesn't match`، `invalid linkCodePairingWrappedKeyBundleDecrypted` (found).

---

## 5. هوية الجهاز الموقّعة ADV

### 5.1 حقول البروتو (found، من نصوص تخطيط lite-proto)

| الرسالة | الصنف | الحقل | العدد | النوع |
|---------|-------|-------|--------|------|
| `ADVDeviceIdentity` | `C25815BBy` | `rawId` | **1** | uint32 |
| | | `timestamp` | **2** | uint64 |
| | | `keyIndex` | **3** | uint32 |
| | | `accountType` | **4** | enum (`EnumC32116E1o`) |
| | | `deviceType` | **5** | enum (`EnumC32116E1o`) |
| `ADVSignedDeviceIdentity` | `C25792BBb` | `details` | **1** | bytes |
| | | `accountSignatureKey` | **2** | bytes |
| | | `accountSignature` | **3** | bytes |
| | | `deviceSignature` | **4** | bytes (يُضبط من المرافق) |
| `ADVSignedDeviceIdentityHMAC` | `C25785BAt` | `details` | **1** | bytes |
| | | `hmac` | **2** | bytes |
| | | `accountType` | **3** | enum |
| `ADVKeyIndexList` | `BCB` | `rawId` | **1** | uint32 |
| | | `timestamp` | **2** | uint64 |
| | | `currentIndex` | **3** | uint32 |
| | | `validIndexes` | **4** | packed uint32 |
| | | `accountType` | **5** | enum |
| `ADVSignedKeyIndexList` | `C25786BAu` | `details` | **1** | bytes |
| | | `accountSignature` | **2** | bytes |
| | | `accountSignatureKey` | **3** | bytes (فقط للاستضافة) |

أعداد الحقول وأنواع السلك مأخوذة من معلومات الرسالة المُولَّدة؛ الأسماء تطابق رسائل ADV القياسية. أسماء التعداد: `EnumC32116E1o` بالقيم E2EE 0، HOSTED 1، NON_E2EE 2.

### 5.2 بادئات التوقيع والخوارزميات

| البادئة | الثابت | البيانات الموقَّعة / الممهورة بـ MAC | الموقِّع | المستوى |
|--------|----------|---------------------|--------|------|
| `06 00` | `AbstractC051108f.A0F` | توقيع الحساب: `‖ details ‖ companion identity pub` | مفتاح هوية الجهاز الأساسي | found |
| `06 05` | `A0G` | النسخة المُستضافة من توقيع الحساب؛ تُضاف أيضًا أمام بيانات HMAC للاستضافة | مفتاح هوية الجهاز الأساسي / adv secret | found |
| `06 01` | `A0H` | توقيع الجهاز: `‖ details ‖ companion identity pub ‖ accountSignatureKey` | مفتاح هوية المرافق | found (جانب التحقق) |
| `06 06` | `A0I` | النسخة المُستضافة من توقيع الجهاز | مفتاح هوية المرافق | found (جانب التحقق) |
| `06 02` | `A0J` | `ADVSignedKeyIndexList`: `‖ details` | مفتاح هوية الجهاز الأساسي | found |
| `06 07` | `A0K` | شهادة غير E2EE ("hybrid") (`AeaUtils`)، وليست بادئة لقائمة فهرس المفاتيح | مفتاح هوية الجهاز الأساسي | found |

- أساس التوقيع: `C38851hm.A00("best")` يحمّل `org.whispersystems.curve25519.OpportunisticCurve25519Provider`؛ `A03` = `calculateSignature(random 64 B, priv, msg)`، `A01` = `verifySignature` (توقيع بطول 64 بايت)، `A02` = `calculateAgreement`. المفاتيح بطول 32 بايت مع بايت نوع `5`. أي توقيعات Curve25519 من مكتبة curve25519 الخاصة بـ Signal (بنمط XEdDSA، مُستنتج من اختيار المكتبة لا من اسم الخوارزمية). اختيار المزوّد (أصلي native أم جافا) يُحدَّد وقت التشغيل (غير معروف أيّهما يُستخدم على جهاز معيّن).
- HMAC: `HmacSHA256` عبر `javax.crypto.Mac` (`AbstractC38971i1.A00`).

#### 5.2a خوارزمية التوقيع مُؤكَّدة أصليًا (natively) — `oxidized-curve25519` / XEdDSA (فك ترجمة أصلي، بنية 2.26.36.1، found)

يذكر القسم 5.2 الأساس فقط من تحميل المزوّد على جانب جافا، ويصنّفه كـ"XEdDSA-style" مُستنتج من اختيار المكتبة لا من اسم الخوارزمية. فك الترجمة الأصلي لـ `libwhatsapp.so` (2.26.36.1) يحسم هذا بشكل مستقل ويرفع خوارزمية التوقيع لـ ADV `accountSignature`/`deviceSignature` ولـ `ADVSignedKeyIndexList` إلى مستوى **found**: إنها **XEdDSA على Curve25519**.

يشحن WhatsApp تطبيقًا أصليًا ثانيًا غير موثَّق سابقًا لـ Curve25519 — `oxidized-curve25519`، مكتبة Rust مختلفة عن مكدس `org.whispersystems.curve25519` في القسم 5.2 (`C38851hm`/`OpportunisticCurve25519Provider`) وعن `libcurve25519.so` الأصلية الكلاسيكية. مُسجَّلة عبر JNI باسم `Java_com_whatsapp_infra_security_sandbox_OxidizedCurve25519_nativeRegister` (`@0x001124fd`). نصوص مسارات مصدر Rust المُضمَّنة في الملف الثنائي تسمّي الخوارزمية مباشرة:

| مسار المصدر (نص موجود - found string) | المحتوى |
|---|---|
| `xplat/whatsapp/security/oxidized-curve25519/src/xeddsa.rs` | **XEdDSA** — بنية التوقيع X25519→Ed25519 (مخطط Signal) |
| `xplat/whatsapp/security/oxidized-curve25519/src/vrf.rs` | دالة عشوائية قابلة للتحقق (VRF)، مكشوفة أيضًا من نفس المكتبة |
| `xplat/whatsapp/security/oxidized-curve25519/src/elligator.rs` | خريطة تشفير النقاط Elligator2 |
| `third-party/rust/vendor/curve25519-dalek-4.1.3/src/{edwards,scalar}.rs` | حساب الحقل/النقاط الأساسي: **curve25519-dalek 4.1.3** |

(تغيّر منذ 2.26.36.1، فرق المكتبات الأصلية، found عبر `nm -D`/النصوص دون فك ترجمة: في 2.26.49.6 اختفى التصدير `OxidizedCurve25519_nativeRegister` من `libwhatsapp.so` وصارت حزمة `oxidized-curve25519` (`xeddsa_sign`/`xeddsa_verify`، `curve25519-dalek 4.1.3`) موجودة في `librust.so` و`libwhatsappmerged.so`؛ ما زال `librust.so` في 2.27.2.2 يحتوي `liboxidized_curve25519_jni.so` و`VEdDSA_25519_SHA512_Elligator2`، مع إسقاط `ed25519-dalek 2.2.0`. العنوان `@0x001124fd` أعلاه خاص بـ 2.26.36.1 فقط. لم يُعَد فحص ربط التوقيع/التحقق في 2.27.2.2.)

بالإضافة إلى دليل نصي على مسار التحقق (`VerifySignature: …`، `verifySignature`). إذن: توقيعات حساب/جهاز ADV (`06 00`/`06 01`/`06 05`/`06 06`) وتوقيع قائمة فهرس المفاتيح (`06 02`) تعمل على **XEdDSA على Curve25519**، مبنيَّة على `oxidized-curve25519` / `curve25519-dalek 4.1.3` — found، وليس مُستنتجًا من العرف.

**لا يزال غير معروف** (لم يُحسم بهذا التمرير الأصلي): مواقع الاستدعاء الدقيقة التي تربط هذه المكتبة الأصلية بكود توقيع/تحقق ADV (`C24270w6`/`C24230w2`) لم تُتَابَع. يبقى `inferred` وليس `found` أن سلسلة ADV تستدعي بالتحديد `oxidized-curve25519` بدلًا من مسار كود Curve25519/XEdDSA آخر في نفس الملف الثنائي — `oxidized-curve25519` هي بكل بساطة المكتبة الوحيدة في `libwhatsapp.so` التي تسمّي نصوصها XEdDSA. وهل اختيار المزوّد وقت التشغيل "best" في القسم 5.2 (`C38851hm`، أصلي أم جافا) يحسم لصالح هذه المكتبة أم مسار كود غير مرتبط، فهذا أيضًا لم يُتَابَع. استخلاص IKM من رمز الربط (أي سر يُغذّي HKDF في القسم 4.3) يبقى غير معروف وغير مرتبط بهذا الاكتشاف.

### 5.3 قائمة فهرس المفاتيح

`C24270w6.A01` يبني `ADVKeyIndexList`؛ `validIndexes` مجموعة مكوَّنة (found) من: مدخلة واحدة لفتحة الجهاز الأساسي (القيمة 0 عندما لا يكون في وضع المرافق؛ شرط الفرع مُستنتج)، و `adv_key_index` لكل مرافق مخزّن (`CJY.A07`)، و `currentIndex`. توقّع `A02` بـ `06 02 ‖ details`.

يدفعها `C24250w4.A00` بالشكل:

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md" id="…">
  <key-index-list ts="…">ADVSignedKeyIndexList</key-index-list>
</iq>
```

زمن الانتظار 32000 ms. بوَّابة `A02`: العلم **477** غير صفري، وجود مرافقين (أو وضع المرافق)، وليس في وضع المرافق. عند الفشل يُزاد `adv_key_index_list_update_retry_count`؛ أعلى من **5** يسجّل التطبيق `adv-key-index-list-update … fails for more than 5 times` ويُسجّل خروج جميع المرافقين (`C24270w6.A03`). النجاح يصفّر العدادات (`A05`).

### 5.4 قاعدة الطابع الزمني (`C24270w6.A00`)

`last` = SharedPrefs `adv_timestamp_sec`؛ `now` = الساعة المصحَّحة بـ NTP، `srv` = زمن الخادم. `ts = max(srv if |srv - now| <= 86400 else now, last + 1)`. إذا كانت `last + 1 > now + 86400` تكون القيمة غير صالحة (-1، مُسجَّلة تحت `getTimestampSec invalid ts`)، ما يمنع الإقران بالرمز المحلي -8. أحادي الاتجاه التصاعدي (monotonic) على مستوى الحساب (found).

### 5.5 التحقق على السلك (`C24230w2`)

لكل هوية جهاز يراها الجهاز الأساسي (هويته الخاصة وهويات مرافقي جهات الاتصال) يفحص، بالترتيب (found):

1. مفتاح هوية الجهاز الأساسي معروف (مخزّن، أو `accountSignatureKey` من القائمة)، وإلا `no primary key`؛
2. مفتاح هوية المرافق قابل للتحليل (`0x05`+32 بايت)، وإلا `invalid companion public key`؛
3. توقيع الحساب على `prefix ‖ details ‖ companion identity`، وإلا `fail to verify account signature`؛
4. توقيع الجهاز على `06 01 ‖ details ‖ companion identity ‖ accountSignatureKey` (للاستضافة `06 06`)، وإلا يُرفض الجهاز؛
5. قائمة فهرس المفاتيح: توقيع على `06 02 ‖ details` بمفتاح الجهاز الأساسي؛ يجب أن يكون `adv timestamp` للقائمة متسقًا (`advTimestampMismatch`، `advListTimestampInvalid`)؛ فهرس مفتاح وارد غير مطابق يصفّر الحالة المحلية (`incoming key-index not matching local state, resetting`)؛ فهرس أكبر لنفس الجهاز موجود مسبقًا يحذف المدخلة الأقدم (`filterDeviceWithKeyIndexList`).

---

## 6. قائمة الأجهزة، السجل، والحدود

### 6.1 إشعار `devices` (يستلمه الجهاز الأساسي)

`notification` بعنصر فرعي `add` أو `remove` (أي شيء آخر: `unknown type of device notification`). السمات والعناصر (found): `device_hash`، اختياريًا `device_lid_hash` مع `lid`، مدخلات `device` (jid، فهرس المفتاح)، اختياريًا `key-index-list` (bytes، الوسم `ts`، `expected_ts`). إذا حمل الإشعار الوسم `offline` يوضع المستخدم في قائمة انتظار للمزامنة اللاحقة؛ وإلا تعمل مهمة مزامنة (`SyncDeviceNotificationRunnable`). تُقبَل القائمة فقط إذا لم يكن طابعها الزمني أقدم من `adv_timestamp_sec` المخزّن (`local ts is larger than notification one` في الحالة المعاكسة).

### 6.2 سجل الجهاز المخزَّن (جدول `devices`، `C1h8`)

| المجموعة | الأعمدة (found) |
|-------|-----------------|
| الهوية | `device_id`، `platform_type`، `device_os`، `adv_key_index`، `companion_meta_nonce`، `instrumentation_device_id`، `nickname`، `place_name` |
| الزمن | `last_active`، `login_time`، `logout_time` |
| المزامنة | `full_sync_required`، `full_sync_days_limit`، `full_sync_size_mb_limit`، `recent_sync_days_limit`، `storage_quota_mb`، `inline_initial_hist_sync_payload_enabled`، `history_sync_config_protobuf`، `history_sync_access_type`، `on_demand_ready` |
| القدرات | `support_hosted_group_msg`، `support_biz_hosted_msg`، `support_group_history`، `support_call_log_history`، `support_message_association`، `support_add_on_history_sync_migration`، `support_guest_chat`، `support_bot_user_agent_chat_history`، `support_fbid_bot_chat_history`، `support_manus_history`، `support_hatch_history`، `support_cag_reactions_and_polls_history`، `support_recent_sync_chunk_message_tuning`، `supported_bot_channel_fbids` |

قيم `platform_type` تأتي من `companion-props.platformType` (`EnumC25120ArW`): 0 UNKNOWN، 1 CHROME، 2 FIREFOX، 3 IE، 4 OPERA، 5 SAFARI، 6 EDGE، 7 DESKTOP، 8 IPAD، 9 ANDROID_TABLET، 10 OHANA، 11 ALOHA، 12 CATALINA، 13 TCL_TV، 14 IOS_PHONE، 15 IOS_CATALYST، 16 ANDROID_PHONE، 17 ANDROID_AMBIGUOUS، 18 WEAR_OS، 19 AR_WRIST، 20 AR_DEVICE، 21 UWP، 22 VR، 23 CLOUD_API، 24 SMARTGLASSES، 25 WAIL، 26 WASS، 27 BUSINESS_BACK_OFFICE، 28 WAIL_WAI، 29 WAIL_ALEXA، 30 AUTOMOTIVE (found).

### 6.3 الحدود والأعلام

| العلم / العنصر | المعنى | المستوى |
|-------------|---------|------|
| **15550** | عدد صحيح: الحد الأقصى للأجهزة المرتبطة (`LinkedDevicesSharedViewModel.hasMaxDeviceLimitReached`: `loggedInDeviceCount >= max` يمنع "ربط جهاز"؛ ماسح QR يحصل على `at_device_limit` إضافي؛ `OrbitCompanionLinkActivity` يرفض عند الوصول للحد) | found (الاستخدام)؛ القيمة الافتراضية غير معروفة (علم تجريبي يرسله الخادم)؛ يوجد حقل مقاييس `md_linked_devices_max_devices_limit` |
| **3816** | عدد الثواني التي يبقى فيها `companion_hello` صالحًا، محدودة عند 360 ث | found |
| **477** | بوَّابة (غير صفرية) لتحديثات قائمة فهرس المفاتيح | found |
| **18193** | يضيف `friction` (المتغيّر 1) إلى `challenges/supported` المُعلَن | found (الاستخدام)؛ التأثير على الخادم غير معروف |
| **28161** | يضيف التحدي الثاني المُعلَن (`passkey-create`) | تعيين مُستنتج (الفرع ضائع من فاكّ الترجمة) |
| **29500** | بوَّابة إقران الاستضافة المُستخدمة في فحص وضع الدفاع | found (القراءة)، المعنى مُستنتج |
| **31019** | يضيف الوسم `exclude_hosted_companion=true` إلى إزالة الكل لبعض الأسباب | found (2.26.41.6)؛ تغيّر في 2.27.2.2: النص `exclude_hosted_companion` غائب عن شجرة 2.27.2.2 بأكملها، وبانيّ إزالة الكل (`X/JgR`) يُصدر `all` و`reason` فقط (found). ما زال العلم `0x792b` (31019) يُقرأ في مواضع أخرى (`X/0E0`، `X/07U`)؛ استخدامه الحالي غير معروف |

ما إذا كان الخادم يطبّق الحد بشكل مستقل عن فحص العميل غير معروف. لا يوجد للجهاز الأساسي مهلة خمول من جانب العميل للمرافقين في الكود المقروء هنا؛ انتهاء الصلاحية من جانب الخادم للمرافقين الخاملين غير معروف.

---

## 7. فصل الارتباط (جانب الجهاز الأساسي)

### 7.1 جهاز واحد

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md" id="…">
  <remove-companion-device jid="user:device@…" reason="user_initiated"/>
</iq>
```

`C28905Ch6.A00`، زمن الانتظار 32000 ms. قد تحمل النتيجة عنصرًا فرعيًا `coex_token` (يُمرَّر إلى معالج التعايش - coexistence). فشل التسليم أو خطأ يستدعي دالة الفشل بالرمز -1 (found).

### 7.2 جميع الأجهزة

`C0XQ.A0Y(reason, removeOnError, isEncryptionTypeTransitioning)`:

```xml
<remove-companion-device all="true" reason="…" [exclude_hosted_companion="true"]/>
```

(تغيّر في 2.27.2.2: اختفى الوسم `exclude_hosted_companion`، وصار الـ IQ `<remove-companion-device all="true" reason="…"/>`، found في `X/JgR`.)

قائمة محلية خالية تختصر المسار مباشرة إلى دالة النجاح. نصوص الأسباب المرصودة في الكود: `user_initiated`، `unknown_companion`، `invalid_adv_status`، `lid_migration_peer_sync_limit_exceeded`، `lid_migration_peer_sync_message_failed`، `lid_migration_missing_mappings_in_peer_sync_message` (found؛ القائمة قد تكون أطول، تعبير المصدر مقطوع). (2.27.2.2: أُعيد العثور على `user_initiated` و`unknown_companion` و`invalid_adv_status`؛ نصوص `lid_migration_*` الثلاثة غير موجودة في شجرة 2.27.2.2، found عبر rg على smali والأصول والموارد.)

### 7.3 محفِّزات فصل الارتباط الآلية (found)

| المحفِّز | السبب |
|---------|------|
| فشل تحديث قائمة فهرس المفاتيح أكثر من 5 مرات | `adv-key-index-list-update`، تسجيل خروج الجميع |
| فائض فهرس المفتاح | إعادة ضبط `A03` |
| حالة ADV غير صالحة / مرافق غير معروف (`KZD` الحالة 43) | `invalid_adv_status` |
| تحوّل نوع الحساب بين الاستضافة ↔ E2EE | يطرد جميع الأجهزة (سجل `handleADVMetadata`) |
| الخادم يرسل إشعار `devices` من نوع `remove` | يُحذف السجل المحلي (مُستنتج) |
| فعل مستخدم في شاشة الأجهزة المرتبطة / `EavesdropMonitor/disconnectDevice` | `user_initiated` (found بخصوص المراقب؛ مسار واجهة المستخدم مُستنتج) |

إزالة الحساب بالكامل (`urn:xmpp:whatsapp:account` `remove`) هي IQ مختلف ولا علاقة له بفصل ارتباط المرافق.

---

## 8. حالات الخطأ

### 8.1 رموز الخادم التي تعالجها `C44661Jem.A01`

| الرمز | دالة الاستدعاء | واجهة المستخدم | المستوى |
|------|----------|----|------|
| **465** | `Blp` ← `onCompanionPlatformRestricted` | `CompanionPlatformRestrictedBottomSheet` | found |
| **496** | `Blv` ← `onCompanionTooOld` | حالة "companion too old" | found |
| 404 / 405 / 443 / 445 | عام `C2w` | ربط النصوص `C44648JeY`: 405 و443 لهما نصوص مخصَّصة؛ 404/405/443/445 تتشارك عنوانًا واحدًا | found (النصوص بالمعرّف)؛ المعنى الدقيق لـ 404/443/445 غير معروف |
| غير ذلك | عام `C2w` | فشل الإقران | found |

تُسمّي `InstrumentationAuthActivity` رموز النتيجة 1 `CONSUMER_SMB_CROSS_PAIRING`، 2 `UNSUPPORTED_PRIMARY_VERSION`، 3 `INVALID_QR_CODE`، 4 `COMPANION_PLATFORM_RESTRICTED`، 5 `COMPANION_TOO_OLD`، 6 `MAX_DEVICE_LIMIT_REACHED`، وإلا `PAIRING_FAILED` (found). ربط رمز الخادم 405 بحالة المستهلك/SMB مُستنتج من معرّف النص.

### 8.2 الرموز المحلية

| الرمز | السبب | الحل |
|------|------|------|
| -8 | طابع ADV الزمني المحلي غير صالح (الساعة في مقابل آخر طابع مخزّن + 1) | تصحيح وقت الجهاز؛ نص واجهة المستخدم "invalid device time" |
| -9 | QR يفتقد مفتاح الهوية / adv secret | استخدام QR حالي |
| -10 | إقران جهاز مُستضاف على بنية المستهلك | غير قابل للتطبيق |
| -13 | عدم تطابق علم المنصة مع علم الاستضافة | غير قابل للتطبيق |
| -17 | عملية إقران أخرى قيد التنفيذ | الانتظار؛ الطلب يبقى حيًّا حتى 32 ث |
| -20 | الخادم طلب تحديات (`retry-after-challenges`) | إتمام تحدي الاحتكاك (friction) / مفتاح المرور (passkey) |
| -1 | طلب الإزالة لم يُرسَل أو فشل | إعادة المحاولة |

### 8.3 أعطال رمز الربط

| العرض (السجل) | السبب |
|---------------|-------|
| `companion hello is null or expired` | إدخال الرمز بعد انتهاء صلاحيته (العلم 3816، حد أقصى 360 ث) |
| `decryption fail` (hello) | رمز خاطئ (مفتاح PBKDF2 مختلف؛ AES-CTR بدون علامة (tag)، لذا رمز خاطئ يُعطي مفتاحًا عشوائيًا، يُكتشَف في خطوات لاحقة؛ مُستنتج) |
| `primary identity doesn't match` | الحزمة بُنيَت لمفتاح جهاز أساسي آخر |
| `companion identity doesn't match` | الإشعار والحزمة غير متطابقين |
| `invalid-primary-adv-key-length` / `adv public key is 0` | فحوص دور المرافق على المفتاح المؤقت للجهاز الأساسي |

---

## 9. فروق مهمة

### 9.1 ما يجب عدم الخلط بينه

| A | B |
|---|---|
| `pair-device` المُرسَل من **الجهاز الأساسي** (هذا التقرير) | `pair-device` **المُستلَم** من تطبيق بدور مرافق (المعالج `AbstractC40501kw`، الرقم 242، يحمل مراجع QR) |
| `ADVSignedDeviceIdentity` (موقَّع، بدون HMAC) | `ADVSignedDeviceIdentityHMAC` (الغلاف المُرسَل في `device-identity`) |
| عنصر `device-identity` الفرعي في `pair-device` (غلاف HMAC) | عنصر `device-identity` الفرعي في stanzas الرسائل الصادرة (هوية الحساب المُرفَقة من مرافق؛ خاصية `adv_signed_identity`) |
| توقيع الحساب (مفتاح الجهاز الأساسي، البادئة `06 00`) | توقيع الجهاز (مفتاح المرافق، البادئة `06 01`) |
| بادئة قائمة فهرس المفاتيح `06 02` | `06 07` (شهادة غير E2EE) |
| `pub-key`/`companion_server_auth_key_pub` في QR | مفتاح هوية المرافق (الذي يحصل على توقيع الحساب) |
| `rawId` (معرّف على مستوى الحساب يتغيّر عند إعادة الضبط) | `keyIndex` (لكل مرافق) |
| حرف منصة QR (`EnumC26332BbY`) | `DeviceProps.platformType` في السلك (`EnumC25120ArW`)، ترقيم مختلف |

### 9.2 الجهاز المُستضاف (hosted)

رقم جهاز JID **99** (`device_id should be 99 for hosted device`)، علامة التسجيل/فصل الارتباط `hosted_device_pairing`، بادئات التوقيع `06 05` / `06 06`، `exclude_hosted_companion`. يرفض الجهاز الأساسي إقران جهاز مُستضاف في هذه البنية (الرمز المحلي -10). كل ما بعد هذه النصوص غير معروف.

### 9.3 Shortcake

قد تذكر `retry-with-method` خيار `shortcake-with-passkeys`؛ يخزّن التطبيق بعدها مفتاح تسليم (handoff) ويبدّل واجهة المستخدم. يكشف `ShortcakeJni` عن `nativeMlkem768GenerateKeypair/Encapsulate/Decapsulate` و `nativeResponderStart/Finish` (found). نص المحادثة (transcript) الخاص بالمصافحة أصلي ولم يُفَكّ هنا: غير معروف. (2.27.2.2: أُعيد التحقق من ثوابت `ShortcakeJni`، `MLKEM768_PUBLIC_KEY_SIZE=0x4a0` و`CIPHERTEXT=0x440` و`SHARED_SECRET=0x20` و`PRIVATE_KEY=0x40` و`SAS_SIZE=0x20` و`SESSION_KEY_SIZE=0x20` و`MESSAGE_TWO_SIZE=0x482` و`RESPONDER_STATE_SIZE=0x985`؛ صنف ثانٍ `ShortcakePqJni` يحمل مسار CRSC v3 لما بعد الكم (PQ)، انظر 9.3c؛ انتقلت الدوال الأصلية خارج `libwhatsapp.so`، انظر 9.3b.)

#### 9.3a الإقران الصامت — إقران الأجهزة المرافقة المربوطة/الطرفية + ترحيل الحقبة (epoch migration) (جديد في 2.26.45.10، found)

آلية إقران **رابعة**، أضيق مما سبق (ADV/QR الكلاسيكي، رمز الإقران/CRSC، الجهاز المُستضاف): إقران صامت للمرافقين **المربوطين/الطرفيين (tethered/peripheral)** — الأجهزة القابلة للّبس والنظارات الذكية، `DeviceProps.platformType` بالقيم `WEAR_OS` / `AR_WRIST` / `AR_DEVICE` / `SMARTGLASSES`. الحزمة `com.whatsapp.instrumentation.product.silentlinking` (`SilentLinkingNativeRegistration`، `SilentLinkingSessionManager$Session`).

**"الصامت" يعني عدم مسح QR، لا عدم تفاعل المستخدم.** نصوص التلغرافيا (telemetry) (found) تُظهر مسار تأكيد برمز مختصر: `"code displayed to user"` ← `"user confirmed code on primary"` ← `"companion registration start"`. يعرض الجهاز الطرفي رمزًا مختصرًا ويؤكده المستخدم على الهاتف — نفس نموذج وجود المستخدم كما في مسار رمز الإقران (القسم 4)، لكن بدون صورة QR. نقطة الدخول هي واجهة ترويج الأجهزة القابلة للّبس بعد المكالمة (`PostCallWearableUpsellBottomSheet`، `com.whatsapp.calling.wearableupsell`) التي تُغذّي `SilentLinkingVerificationActivity` (`android:exported="false"`، داخلي فقط، بدون رابط عميق). (تغيّر في 2.27.2.2: لا يوجد صنف ولا مدخلة manifest باسم `SilentLinkingVerificationActivity` في شجرة consumer، found عبر rg؛ ما زالت الحزمة `silentlinking` تحوي `SilentLinkingNativeRegistration` و`SilentLinkingSessionManager$Session`، وما زالت ورقة الترويج تشير إلى الجلسة، وصارت نصوص التلغرافيا `LinkingFlowTelemetryLogger/code displayed to user` و`…/user confirmed code on primary` و`…/companion registration start` في `X/R2G`. ما الذي حلّ محل النشاط غير معروف. وبشكل منفصل، `InstrumentationAuthActivity` هو `exported="true"` مع فحص مُستدعٍ موثوق ويعالج الأنماط `PERIPHERAL` و`VERIFICATION_CODE` و`REVERSE_QR_CODE`، ونمط `SILENT_QR_CODE` الأقدم يُرفض لأنه متقاعد؛ research archive `Etc/dev-beta-features-2.27.2.2` g13، found.) المحفِّز من واجهة المستخدم فقط على جانب العميل: لم يُعثر على نقطة دخول من `AlarmManager`/`WorkManager`/دفع من الخادم في أيٍّ من الصنفين، ولا يظهر أي منطق `unlink`/`unpair`/"جهاز موجود" في أيٍّ منهما — هذا يُنشئ ارتباطًا، ولا يزيله بصمت.

يستأجر `SilentLinkingNativeRegistration` فتحة تسجيل من قناة CRSC v2/v3 الجانبية الموجودة (`CompanionRegOverSideChannelV2Manager`/`V3Manager`، نفس بنية القسم 4؛ 2.27.2.2: لا يوجد كأصناف سوى `CompanionRegOverSideChannelV3Manager` و`CRSCManager`، صنف `V2Manager` غائب ولم يبقَ سوى نصوص العلامات `CRSCV2_SET_ENCRYPTED_PAIRING_REQUEST`/`CRSCV2_GET_REF` في `X/1z5`؛ هل أُزيل في هذه البنية غير معروف) لنقل تسجيل الهوية الناتج. تبادل مفتاح المرافق الفعلي هو عائلة بروتوبوف منفصلة وموثَّقة لأول مرة هنا:

**عائلة غلاف RPC الخاصة بـ Shortcake** (found، أسماء/أعداد الحقول من smali، لم تُفكَّك إلى جافا بشكل مستقل). معرّفات الأصناف أدناه هي معرّفات 2.26.45.10. 2.27.2.2: تغيّرت المعرّفات وصارت المعرّفات القديمة أصنافًا غير ذات صلة؛ أُعيد تحديدها بتخطيط الحقول في البروتو المستخرج: `LX/RAN` صار الآن `X/Xvo` (الحقول 1-11 مطابقة، found)، و`LX/RA1` صار `X/PWk` (الحقول 1-6 مطابقة، found)، و`LX/RUe` صار `X/Q3h` (`PERIPHERAL_PROPS_PLATFORM_UNKNOWN`/`_IOS`؛ `_ANDROID` لم يُقرأ من جديد)، وتسميات HKDF `LX/SdB` صارت `X/ZBi` (أُعيد العثور على التسميات السبع كلها)، وأخطاء الترحيل `LX/TIR` صارت `X/ZnE`/`X/ZnT` (`Migration epoch mismatch`، `Migration shadow serial mismatch`، `Invalid migration frame version`). تعذّر إعادة تحديد غلافي `oneof` وهما `LX/R9f` و`LX/RAW` (الاستخراج لا يسمّي حقولهما)؛ قوائم حقولهما أدناه خاصة بـ 2.26.45.10 فقط، غير متحقَّق منها لـ 2.27.2.2:

| الصنف | الدور |
|-------|------|
| `LX/R9f` | غلاف `oneof` من المستوى الأعلى: `protocolVersion`(1)، `bootstrapAndHello`(2)، `finishAndReady`(3)، `peripheralAck`(4)، `postCommitProofEnvelope`(5)، `readinessRequestEnvelope`(6)، `readinessResponseEnvelope`(7)، `exactCleanupRequest`(8)، `exactCleanupReceipt`(9) |
| `LX/RAN` | Bootstrap&Hello: `linkId`(1)، `setupAttemptId`(2)، `epochId`(3)، `purpose`(4)، `hnSignPub`(5)، `hnEpoch1EphPub`(6، ECDH مؤقت كلاسيكي)، `hnMlkemPub`(7، مفتاح عام ML-KEM-768)، `protocolVersion`(8)، `selectedCapabilities`(9)، `migrationContextHash`(10)، `hnDeviceSerial`(11) |
| `LX/RA1` | غلاف مُغلَّف بنص مشفَّر Signal: `signalCiphertext`(1)، `signalMessageType`(2)، `peripheralHello`(3)، `signalRequestId`(4)، `companionAdvFingerprint`(5)، `primarySignalPeerFingerprint`(6) — يربط المصافحة ببصمة هوية ADV الخاصة بالمرافق (القسم 5) |
| `LX/RAW` | غلاف `oneof` ثانٍ، جانب ترحيل الحقبة: `rpcRequest`(1)، `rpcResponse`(2)، `primaryReady`(3)، `peripheralAck`(4)، `rotationControl`(5)، `requestStatus`(6)، `migrationPostCommitProof`(7)، `migrationStatusRequest`(8)، `migrationStatusResponse`(9)، `migrationProbeRequest`(10)، `migrationProbeResponse`(11) |
| `LX/RUe` | تعداد `PERIPHERAL_PROPS_PLATFORM_{UNKNOWN,IOS,ANDROID}` — نظام تشغيل الجهاز الطرفي نفسه |

`RAN.hnEpoch1EphPub` (كلاسيكي) إلى جانب `RAN.hnMlkemPub` (ML-KEM-768) يؤكد **تبادل مفاتيح هجين كلاسيكي-ECDH + ما بعد الكمّي**، لا تبادلًا PQ فقط. هذا هو **أول آلية تشفير ما بعد كمّي تُوثَّق في هذا التقرير**: ML-KEM-768 (FIPS 203 / Kyber-768)، يعمل عبر `ShortcakeJni` الأصلي (liboqs `OQS_KEM_ml_kem_768`، مُغلَّف بـ `KEMPublicKey`/`KEMSecretKey` الخاصة بـ libsignal — found بفك ترجمة أصلي في تمرير منفصل، انظر research archive `research/2.26.36.1/shortcake-kem-native.md`). هذا الاكتشاف على جانب جافا هو تأطير نص المحادثة (transcript framing) الذي تركه التحليل الأصلي وحده غير معروف؛ المصافحة الفعلية على مستوى البايت لـ Responder-Start/Finish تبقى أصلية فقط وغير معروفة.

**وسوم سياق HKDF** (found، نصوص حرفية في `LX/SdB`، KDF = HMAC-SHA256 / HKDF-SHA256، نفس الأساس الذي يستخدمه KDF في تغليف رمز الربط بالقسم 4.3): `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_V1`، `WA_TETHERED_EPOCH1_HN_KEY_POP_V1`، `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_HASH_V1`، `WA_TETHERED_EPOCH1_PRIMARY_FINISH_V1`، `WA_TETHERED_EPOCH1_WA_KEY_POP_V1`، `WA_TETHERED_EPOCH1_HYBRID_KX_V1`، `WA_TETHERED_LINK_IDENTITY_CONTEXT_V1`. ("HN" = جانب الجهاز الأساسي/الهاتف؛ غير مُفصَّل في أي مكان آخر داخل الشجرة، على الأرجح "Host/Home Network".)

**تدوير/ترحيل الحقبة (نصوص موجودة - found strings، دور مُستنتج).** يحمل `LX/TIR` مفردات أخطاء ترحيل واسعة (`"Invalid migration frame version"`، `"Migration epoch mismatch"`، `"Migration shadow serial mismatch"`، `migration_shadow`، إلخ)، مجتمعة مع `RAN.epochId` وحقول التدوير/فحص الترحيل/الحالة/برهان ما بعد الالتزام الخاصة بـ `RAW`. مقروءة معًا، هذه **آلية تدوير مفاتيح الحقبة في الخلفية لرابط مربوط قائم مسبقًا** — `SilentLinkingSessionManager$Session` يستدعي `SilentLinkingNativeRegistration` بشكل دوري لتدوير مفاتيح Shortcake تحت `epochId` جديد، مع مسار فحص/حالة/ترقية/إعادة تشغيل وتراجع (rollback) بسجل "ظِل" (shadow). هذا سرد مُستنتج فوق نصوص/حقول موجودة؛ ليس آلية استرداد لجلسة مرافق كلاسيكية مفقودة، ولا فصل ارتباط مدفوع من الخادم. شرط التحفيز الملموس لدورة التدوير، والنقل السلكي (wire transport) الدقيق لـ `R9f`/`RAW` (حمولة قناة CRSC الجانبية في مقابل IQ/stanza مخصَّص) غير معروفان.

**صفر علاقة بـ Baileys/velowa.** محجوب خلف تشفير `ShortcakeJni` الأصلي ونشاط داخلي (`exported="false"`) يُصل إليه فقط من واجهة المستخدم داخل التطبيق، مقصور بالكامل على فئة أجهزة WhatsApp الخاصة القابلة للّبس/النظارات الذكية. لا يلمس إقران المرافق ADV/CRSC الكلاسيكي (القسم 2-4، ما يُنفّذه عميل متعدد الأجهزة من طرف ثالث)، ولم تُعثر آلية يمكنها من خلالها فصل ارتباط مرافق Web/Desktop أو إعادة ربطه بصمت.

#### 9.3b تطبيق `ShortcakeJni` الأصلي — جدول التسجيل، إيفاد ML-KEM، وإعادة استخدام KEM من PQXDH الخاصة بـ libsignal (فك ترجمة أصلي، بنية 2.26.36.1، found)

يوسّع هذا القسم قائمة أساليب JNI في القسم 9.3 باكتشافات أصلية من فك ترجمة `libwhatsapp.so` (2.26.36.1، Ghidra؛ found، لم يُختبَر وقت التشغيل).

**تغيّر منذ 2.26.36.1 (فرق المكتبات الأصلية، found عبر النصوص/`nm -D`، دون فك ترجمة):** كل ما يلي مرتبط بـ 2.26.36.1. في 2.26.49.6 لا يحتوي `libwhatsapp.so` على أي نص `ShortcakeJni`/`nativeResponder`؛ الدوال الأصلية لـ Shortcake موجودة في `librust.so` (الحزمة `shortcake-tethered-jni`، و`shortcake 0.1.0-pre.4` المضمَّنة، وX-Wing، و`ml-kem 0.3.4` بـ Rust الخالص، وصفر نصوص `OQS_`). في 2.27.2.2 الحزمة هي `shortcake-jni`، والمكتبة `libshortcake_jni.so` (كانت `libshortcake_tethered.so`)، و`shortcake 0.1.0-pre.5`. لذلك فإن عبارات 36.1 القائلة إن خلفية ML-KEM هي liboqs وإنها تُبلَغ عبر `KEMPublicKey.encapsulateNative` في libsignal غير صالحة لـ 2.26.49.6 وما بعدها (مسار KEM الخاص بـ PQXDH في libsignal ما زال يستخدم liboqs، لكن Shortcake لم يعد يستخدمها؛ دورها مُستنتج من مسارات المورّدين). عناوين Ghidra (`FUN_0060c2d4` و`FUN_0060c698` و`FUN_0060a3c4` و`@0x0076c660` و`@0x0076c39c`) خاصة بـ 2.26.36.1 فقط. أحجام ML-KEM-768 (ek 1184 / ct 1088 / ss 32) وثوابت `ShortcakeJni` أُعيد التحقق منها في smali 2.27.2.2 (9.3).

**جدول التسجيل والإيفاد (dispatch):**

| الأسلوب | توقيع JNI | المُسجَّل الوسيط ← التطبيق الفعلي |
|---|---|---|
| `nativeResponderStart` | `([B[B)[B` | `FUN_0060c698` ← التطبيق الفعلي `FUN_0060a3c4` (Rust) |
| `nativeResponderFinish` | `([B[B[B[B)V` | `FUN_0060c6d4` |
| `nativeMlkem768GenerateKeypair` | `([B[B)V` | `FUN_0060c80c` |
| `nativeMlkem768Encapsulate` / `nativeMlkem768Decapsulate` | — | مُسجَّلة عبر مساعد مشترك (العناوين الفردية غير محسومة) |

الأربعة جميعًا مُسجَّلة في استدعاء `RegisterNatives` بنمط `JNI_OnLoad` عند `FUN_0060c2d4`. تأخذ `ResponderStart` مصفوفتي `byte[]` كدخل (رسالة المُبادِر + مادة المفتاح المحلية) وتُرجع `byte[]` واحدة (رسالة المستجيب)؛ تأخذ `ResponderFinish` أربع مصفوفات `byte[]` كدخل ولا تُرجع شيئًا — متوافق مع مصافحة "الرسائل الثلاث" "Missing Shortcake message 1/3" المذكورة سابقًا في القسم 9.3.

**إيفاد متغيّرات ML-KEM (found، مُفكَّك):** يختار غلاف الـ encapsulation لـ KEM مجموعة معاملات ML-KEM حسب طول المفتاح العام:

| طول المفتاح العام | المتغيّر | طول النص المُشفَّر | السر المشترك |
|---:|---|---:|---|
| 800 بايت (`0x320`) | ML-KEM-512 | 768 بايت (`0x300`) | 32 بايت |
| **1184 بايت (`0x4a0`)** | **ML-KEM-768** (الخاص بـ Shortcake) | **1088 بايت (`0x440`)** | 32 بايت |
| 1568 بايت (`0x620`) | ML-KEM-1024 | 1568 بايت (`0x620`) | 32 بايت |

مدخل ثانٍ بطول 32 بايت، يُفحَص `== 0x20`، هو عشوائية/بذور الـ encapsulation — مسار encapsulation محدَّد مسبقًا (مبذور/seeded) يطابق نمط derand الخاص بـ `OQS_KEM_ml_kem_768_keypair_derand`. هذه الأطوال (ek 1184 / ct 1088 / ss 32) هي بالضبط FIPS 203 ML-KEM-768، ما يؤكد المتغيّر الذي سمّاه القسم 9.3 سابقًا.

**لا يوجد كود KEM مخصَّص لـ Shortcake.** الخلفية (backend) لـ ML-KEM هي **liboqs** (رموز `OQS_KEM_ml_kem_{512,768,1024}_{encaps,decaps,keypair,keypair_derand}` موجودة — التطبيق المرجعي لـ FIPS 203 من Open Quantum Safe)، والدالة التي يستدعيها `ShortcakeJni.nativeMlkem768Encapsulate/Decapsulate` ليست غلافًا مخصَّصًا لـ Shortcake: إنها **مكدس JNI الخاص بـ libsignal نفسها لـ PQ-KEM** — `Java_org_whispersystems_libsignal_kem_KEMPublicKey_encapsulateNative` (`@0x0076c660`) و `Java_org_whispersystems_libsignal_kem_KEMSecretKey_decapsulateNative` (`@0x0076c39c`)، نفس صنف KEM الذي تستخدمه libsignal لـ **PQXDH** الخاصة بها (امتداد X3DH ما بعد الكمّي). مصافحة KEM الخاصة بإقران Shortcake المربوط تعيد استخدام أساس PQ-KEM الموجود في libsignal بالكامل، بدلًا من ربط ML-KEM مخصَّص من تأليف WhatsApp.

**لا يزال غير معروف** (يحتاج Frida؛ لم يُحسم بهذا التمرير الأصلي): نص المحادثة (transcript) على مستوى البايت — كيف تُؤطِّر `ResponderStart`/`ResponderFinish` رسائل السلك وتدمج السر المشترك لـ ML-KEM في الجلسة، وآلية AEAD/النقل المُستخدمة — هو كود Rust عند `FUN_0060a3c4` وما تحته، أحادي النمط (monomorphized) وغير عملي للنسخ ثابتًا؛ حسم هذا يحتاج ربط Frida مباشرًا بـ `ShortcakeJni.nativeResponderStart/Finish` لتفريغ بايتات السلك الحقيقية `byte[]`. ما إذا كانت المصافحة هجينة كلاسيكية+PQ لم يُحسم عند هذا المستوى الأصلي فقط؛ اكتشاف القسم 9.3a اللاحق على جانب جافا (`RAN.hnEpoch1EphPub` إلى جانب `RAN.hnMlkemPub`) يحسم ذلك على مستوى تأطير البروتوكول — نص المحادثة الخام على مستوى البايت داخل `ResponderStart`/`Finish` نفسها يبقى مفتوحًا.

#### 9.3c تفاوض حزمة ما بعد الكم في CRSC v3 وتخطي التسليم (handoff) (2.27.2.2، found ما لم يُوسَم)

فحص ثابت لشجرة consumer (`WA-APK-BETA/2.27.2.2`) والبروتو المستخرج لـ 2.27.2.2 مقابل 2.26.49.6؛ لم يُختبر شيء مباشرة. معرّفات الأصناف هي معرّفات 2.27.2.2.

| البند | التفصيل | المستوى |
|------|--------|------|
| `CompanionEphemeralIdentity` (`X/D7k`) | `publicKey` **1**، `deviceType` **2**، `ref` **3**، **`offeredSuite` 4** (تعداد `X/Q32`، قيمة وحيدة `XWING=1`)؛ الحقل 4 جديد مقارنة ببروتو 2.26.49.6 (تغيّر في 2.27.2.2) | found |
| هوية الجهاز الأساسي المؤقتة (`X/PWQ`) | `publicKey` **1**، `nonce` **2**، `selectedSuite` **3** (`Q32`)، **`handoffSkip` 4** (bool، جديد في 2.27.2.2). يكتب الجهاز الأساسي دائمًا `XWING` في `selectedSuite`؛ لم يُعثر على قارئ لـ `selectedSuite` في هذا الـ APK، لذا الاستخدام على جانب المرافق غير معروف | found (الحقول، الكاتب)؛ الغرض inferred |
| اختيار الحزمة على الجهاز الأساسي | يسلك `CompanionRegOverSideChannelV3Manager` مسار ما بعد الكم عندما `offeredSuite == XWING` ويكون معالج `ShortcakePqJni` موجودًا؛ القيمة الغائبة أو المجهولة تعود إلى `XWING` بعد `forNumber`. كون "X-Wing hybrid KEM" هو معنى التسمية مُستنتج | found (الفرع)؛ القراءة inferred |
| الرسالة الأولى (`X/D6Y`) | `companionEphemeralIdentity` **1**، `commitment` **2**، `shortcakeMessage1` **3** (يُفحص حجمها `0x4e2` = 1250 بايت، وتُمرَّر إلى `ShortcakePqJni.checkMessageOne`؛ لا يُنشأ سياق PQ إلا إذا أعادت 0). يحمل ردّ الجهاز الأساسي `primaryEphemeralIdentity` **16** و`shortcakeMessage2` **17** في رسالة منفصلة (`MESSAGE_TWO_SIZE=0x482` = 1154 بايت) | found |
| `ShortcakePqJni` | الحزمة `crsc/crscv3/crypto`؛ الدوال الأصلية `nativeInitiatorStart/Finish` و`nativeResponderStart/Finish` و`nativeCheckMessageOne/Two` و`nativeFree`؛ رموز الحالة `OK=0`، -1 فشل فك الترميز، -2 طول سيئ، -3 AAD فارغ، -4 فشل البدء، -5 عدم تطابق الالتزام، -6 مقبض غير صالح، -7 فشل الإنهاء؛ تحمّل `shortcake_jni`. كونه جديدًا مقارنة بـ 2.26.49.6 غير معروف؛ تأطير النص (transcript) غير معروف | found (الواجهة)؛ الجِدّة غير معروفة |
| كاتب `handoffSkip` | يُضبط على `true` فقط عند قبول إثبات تسليم الإقران (`validateHandoffProof` في `CompanionRegOverSideChannelV3Manager.A02`): العلم مفعّل، التطبيق ليس في الخلفية، مفتاح HMAC ذو 32 بايت محفوظ في `PairingHandoffKeyHolder` (المفتاح من 3.7 / 4.4 الخطوة 7)، والإثبات موجود كـ `pairing_handoff_proof` في إشعار passkey-prologue (`X/17n`)؛ يُجهض `completeRegistration` عند "companion keys differ from the handoff attempt"؛ نشاطا الماسح وإدخال الرمز يحفظان `muse_handoff_pairing_ref`. ما الذي يتخطاه المرافق (مقارنة SAS أم تأكيد المستخدم) غير مبيَّن؛ الجانب المستهلِك غير معروف | found (الكاتب، البوّابة)؛ الغرض inferred |

ليس إقرانًا: ردّ واجهة API الهاتف/القابل للّبس `PXH.phoneOffline` **12** وترتيب قائمة جهات الاتصال `PW4.sortOrder` **3** تغيّرا أيضًا في 2.27.2.2؛ وهما ينتميان إلى قناة phone-API الخاصة بالأجهزة القابلة للّبس (`PXH.phoneMessageType` فيه `PAIRING_DATA` و`UNPAIR` ...)، والتطبيق لا يقرؤهما أبدًا (found).

### 9.4 الاحتكاك (friction) / وضع الدفاع

يُعلن `pair-device` عن التحديات المدعومة ويُرجع التحديات `completed` عند إعادة المحاولة. يقرّر الجهاز الأساسي محليًا طلب الاحتكاك عندما يكون وضع الدفاع مفعَّلًا (`C271211x.A0N()`) ولم يُكتمَل تحدي الاحتكاك بعد؛ يُتَّخذ هذا القرار قبل الـ IQ الأول (`defense mode friction triggered`). السياسة من جانب الخادم التي تُرسل `retry-after-challenges` غير مرئية (غير معروف).

### 9.5 لا توجد شهادة عميل (attestation) للمرافق

لا شيء في حمولة pair-device يُبرهن أي برنامج يُشغِّله المرافق: `ref`، `pub-key`، مفتاح الهوية، adv secret، وحرف المنصة كلها مُعلَنة ذاتيًا من QR. ما تُبرهنه التوقيعات هو أن هذا الحساب الأساسي فوَّض ذلك مفتاح الهوية. أي فحص "عميل رسمي" هو من جانب الخادم (حكم 465 يُعالَج من جانب العميل فقط).

### 9.6 كود دور المرافق في نفس الـ APK (باختصار)

| العنصر | الاكتشاف |
|------|---------|
| عناصر IQ لـ `companion_hello` | `link_code_pairing_wrapped_companion_ephemeral_pub`، `companion_server_auth_key_pub`، `companion_platform_id`، `companion_platform_display`، `link_code_pairing_nonce`؛ الوسم `should_show_push_notification` (found، `C0YS`) |
| الرمز | `K1T.A00` base32 لـ 5 بايتات عشوائية (4.3) |
| تدوير QR | IQ `pair-device-rotate-qr` بالوسوم `stage` 0/1/2 واختياريًا `sentinel`، العنصر الفرعي `ref` |
| IQs الواردة لـ md | `pair-device`، `pair-success`، `ref`، `companion_reg_refresh`، `integrity` (الأرقام 242، 243، 266، 278، 279) |
| محتوى `pair-success` ورد `pair-device-sign` من المرافق | لم يُتَابَع في هذه البنية: غير معروف |

---

## 10. Baileys (`baron-baileys-v2`)

مقارنة مع المصدر المحلي؛ فقط التطابقات وفرق واحد تم فحصهما على الجانبين.

| العنصر | APK 2.26.41.6 | `baron-baileys-v2` | النتيجة |
|------|---------------|--------------------|--------|
| حمولة QR | `ref,noisePub,identityPub,advSecret[,platform]` | `[ref, noiseKeyB64, identityKeyB64, advB64].join(',')` (`socket.js`) | تطابق (4 حقول) |
| استخلاص رمز الإقران | PBKDF2-SHA256 131072 تكرارًا، الأبجدية `123456789ABCDEFGHJKLMNPQRSTVWXYZ` | `iterations: 2 << 16`، نفس الأبجدية (`crypto.js`، `generics.js`) | تطابق |
| حزمة المفتاح | `[salt32 ‖ nonce12 ‖ GCM]`، info `link_code_pairing_key_bundle_encryption_key`، النص الصريح identity ‖ identity ‖ random32 | نفس التخطيط (`messages-recv.js`) | تطابق |
| adv secret | HKDF(zero salt, `eph ‖ DH(identity) ‖ random`, info `adv_secret`) | `hkdf(identityPayload, 32, {info:'adv_secret'})` | تطابق |
| غلاف HMAC | HMAC-SHA256(adv secret, [06 05 للاستضافة ‖] ADVSignedDeviceIdentity bytes) | نفس الشيء (`validate-connection.js`) | تطابق |
| رسائل توقيع الحساب / الجهاز | `06 00 ‖ details ‖ companionIdentity`؛ `06 01 ‖ details ‖ companionIdentity ‖ accountSignatureKey` | نفس الشيء | تطابق |
| بادئة قائمة فهرس المفاتيح للاستضافة | المُحقِّق والموقِّع يستخدمان `06 02` لكل قائمة؛ `06 07` هي بادئة شهادة غير E2EE | `WA_ADV_HOSTED_KEY_INDEX_LIST_SIG_PREFIX = [6, 7]` مُستخدَمة عندما `accountType == HOSTED` (`chats.js`) | **تختلف**؛ مسار الاستضافة لا يُمارَس في بنية المستهلك هذه، لذا تأثير الفرق غير معروف |

لا يُطرَح أي زعم "لماذا يفشل": مرافق Baileys يتبع الصفوف المتطابقة متوافق مع ما يحلّله الجهاز الأساسي هنا؛ القبول من الخادم غير قابل للتحقق ثابتًا.

---

## 11. التدفقات الكاملة

### 11.1 مسار QR

```
[Companion]  shows QR  https://wa.me/settings/linked_devices#ref,noisePub,identityPub,advSecret[,platform]
     │
     ▼
[Primary]    scan → C45741Jxy.A02 → C45423Jrn → C44423JaU
     │       checks: -9 / -13 / -17 / -8 / -10 ; defense mode → challenges (-20)
     │       incrementCurrentKeyIndex ; ts = C24270w6.A00()
     │       details  = ADVDeviceIdentity{rawId, ts, keyIndex, accountType, deviceType}
     │       accSig   = Curve25519.sign(P.priv, 06 00 ‖ details ‖ companionIdentity)
     │       signed   = ADVSignedDeviceIdentity{details, P.pub, accSig}
     │       wrapper  = ADVSignedDeviceIdentityHMAC{signed, HMAC-SHA256(advSecret, signed)}
     │       list     = ADVSignedKeyIndexList (sig 06 02)
     │       K        = HKDF(salt = noisePub, IKM = advSecret, "Canonical Ent Companion Nonce Encrypt")
     ▼
iq set xmlns=md  <pair-device> ref, pub-key, device-identity, key-index-list ts, client-props, pem, … </pair-device>
     │
     ▼
[WA Server]   (not observed) validates, creates device jid, sends pair-device / pair-success to the companion
     │
     ▼
Result to primary: <device jid/> <companion-props/>   (or retry-ts / retry-after-challenges / retry-with-method / error 465, 496, …)
     │
     ▼
[Primary]    store CJY record, adv_timestamp_sec = list ts, start history sync
     │
     ▼
[Server → Primary]  notification devices add{device_hash, device…, key-index-list ts}  → SyncDeviceNotificationRunnable → verify (5.5)
```

### 11.2 مسار رمز الإقران

```
[Companion]  iq link_code_companion_reg stage=companion_hello
     │         wrapped_ephemeral = salt32 ‖ iv16 ‖ AES-CTR(PBKDF2(code, salt), ephPub)
     ▼
[WA Server]  → notification stage=companion_hello  → [Primary] C10J (id 252)
     │                                               store hello (ttl ≤ 360 s), push notification
     │                                               user types 8-char code
     ▼
[Primary]    unwrap companion eph pub ; make own eph pair ; eph = X25519(...)
     │         iq link_code_companion_reg stage=primary_hello
     │             wrapped_primary_ephemeral_pub, primary_identity_pub, link_code_pairing_ref
     ▼
[Companion]  eph = X25519(...) ; bundle = salt32 ‖ nonce12 ‖ GCM(HKDF(eph, salt), companionId ‖ primaryId ‖ random32)
     │         iq stage=companion_finish
     ▼
[WA Server]  → notification stage=companion_finish → [Primary] KYB
     │            decrypt, check both identities, advSecret = HKDF0(eph ‖ DH(id) ‖ random, "adv_secret")
     ▼
[Primary]    pair-device IQ (same as 11.1, pub-key = companion_server_auth_key_pub)
     ▼
(11.1 continues)
```

### 11.3 فصل الارتباط

```
[Primary UI / auto trigger]
     │   remove-companion-device jid=… reason=…     (or all="true")
     ▼
iq set xmlns=md  →  [WA Server]  →  result (optional coex_token)
     │
     ▼
[Primary]   remove local record, new key-index-list on next update (iq key-index-list ts)
[Server → other devices]  notification devices remove{…}
```
