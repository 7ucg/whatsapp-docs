<!-- src-sha1: 84be631690b1d5d376ba94d15d20121977b2014b -->
# WhatsApp فهرس البنى التشفيرية — Full RE Report
**الإصدار:** 2.27.2.2 | **التاريخ:** 2026-12-31
**النطاق:** فهرس البنى التشفيرية الموثَّقة في أرشيف الأبحاث (مغلَّف `#PWD_WA:11`، حالات استخدام HKDF لسرّ الرسالة، مفاتيح الوسائط، نقل Noise، لفّ رمز الربط و`adv_secret`، توقيعات ADV، Shortcake، OPAQUE / VOPRF، رموز ACS، WAFFLE / WASafe، مفاتيح syncd، مفاتيح المكالمات، نسخة crypt15 الاحتياطية)، مع المدخلات ومعاملات KDF / التشفير / MAC، وما يستطيع `Tools/wa-decrypt` فكّ تشفيره، ومستوى الدليل لكل بنية

---

## 1. نظرة عامة

هذا التقرير فهرس للبنى وليس شرحاً للبروتوكولات: كل صف يشير إلى التقرير الذي يحوي التحليل الكامل ويعيد ذكر الأوليات (primitives) والوسوم والأحجام فقط. كل ما هنا تحليل ساكن (smali، استخراج proto، سلاسل native، Ghidra / `nm` على ملفات `.so` المشحونة)؛ لم يُلاحَظ شيء منه على حركة مرور حيّة. اختبارات الذهاب والإياب في `Tools/wa-decrypt` متجهات محلية حتمية (المستوى `tested` للمتجه المحلي فقط، وليس أمام خادم حيّ إطلاقاً).

### 1.1 البنى في لمحة

| # | البنية | العائلة | الأوليات | تقرير التفاصيل | مخطط `wa-decrypt` | المستوى |
|---|--------------|--------|------------|---------------|---------------------|------|
| 3 | مغلَّف كلمة المرور `#PWD_WA:11` | سلك، حساب | لفّ RSA-PKCS1 لمفتاح AES-256-GCM | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 5.3 | `pwd_wa11` (منفَّذ) | `found` |
| 4 | حالات استخدام سرّ الرسالة | سلك، إضافات E2EE | HKDF-SHA256 (ملح صفري) + AES-256-GCM | [WA_MESSAGE_SECRETS.md](./WA_MESSAGE_SECRETS.md) 3, 4 | `message_secret` (منفَّذ، info مبسَّط، انظر 17.2) | `found` |
| 5 | مفاتيح الوسائط | سلك، وسائط | HKDF-SHA256 (80 B) + AES-256-CBC + HMAC-SHA256/10 | [WA_MEDIA_UPLOAD.md](./WA_MEDIA_UPLOAD.md) 3 to 5 | `media_enc` (منفَّذ) | `found` |
| 6 | نقل Noise | سلك، chatd | Noise XX / IK (+ متغيرات ML-KEM-512)، AES-GCM، SHA-256 | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) 4 | لا يوجد | `found` |
| 7 | لفّ رمز الربط و`adv_secret` | سلك، اقتران | PBKDF2-HMAC-SHA256، AES-256-CTR، X25519، HKDF، AES-GCM | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 4.3, 4.4 | لا يوجد | `found` |
| 8 | توقيعات ADV | سلك، اقتران | توقيعات Curve25519 (XEdDSA)، HMAC-SHA256 | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 5 | لا يوجد | `found` / `inferred` (الربط) |
| 9 | Shortcake (الربط المقيَّد، CRSC v3) | سلك، اقتران | هجين ML-KEM-768 + X25519، وسوم HKDF، Rust native | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 9.3 | لا يوجد | `found` (الواجهة، الوسوم)، `unknown` (النص الكامل للمصافحة) |
| 10 | OPAQUE (WES) | سلك، نسخ احتياطي مشفَّر | VOPRF-06، PBKDF2-HMAC-SHA512 KSF، متغير AKE غير معروف | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 6 | `opaque` (هيكل فارغ) | `found` (سلاسل)، `unknown` (التخطيط) |
| 11 | VOPRF لبيانات الاعتماد المجهولة ACS | سلك، خصوصية | VOPRF بتعمية جمعية على Ed25519 / ristretto255، SHA-512، DLEQ | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 6.4 | `acs_token` (تحليل ملف الجهاز فقط) | `found` |
| 12 | رمز سلامة WAFFLE / WASafe | سلك، سلامة | X25519-ECIES، AES-GCM (mbedtls)، base64 | [WA_CLIENT_INTEGRITY.md](./WA_CLIENT_INTEGRITY.md) 4 | `waffle_token` (هيكل فارغ، إطارات فقط) | `found` (المغلَّف)، `unknown` (KDF) |
| 13 | مفاتيح طفرات syncd | سلك، حالة التطبيق | HKDF-SHA256 (160 B)، AES-256-CBC، HMAC-SHA512 / SHA256، LT-Hash | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) 5, 6 | لا يوجد | `found` |
| 14 | مفاتيح المكالمات | سلك، مكالمات | مفتاح 32 B تحت جلسة Signal؛ اشتقاقات HKDF-SHA256 | [WA_CALL_SIGNALING.md](./WA_CALL_SIGNALING.md) 6, 7 | `call_keys` (جزئي، HKDF عام) | `found` (النقل)، `inferred` (السلاسل) |
| 15 | نسخة crypt15 الاحتياطية | جهاز | HKDF + AES-256-GCM (الأداة)، هرمية المفاتيح في APK | [WA_LOCAL_STORAGE.md](./WA_LOCAL_STORAGE.md) 7 | `crypt15` (جزئي) | `inferred` (تخطيط التشفير)، `found` (البادئة، ملفات المفاتيح) |

أرقام العمود الأول هي أرقام أقسام هذا التقرير. القسم 2 يعطي اللبنات المشتركة، و16 جرد الوسوم، و17 الأدوات بالتفصيل، و18 الحدود.

### 1.2 ما ليس بنية في هذا الفهرس

| البند | أين يُغطّى |
|------|-----------------------|
| جلسات Signal الثنائية، sender keys، ترقية الجلسة PQ (`<enc session_type="pq">`، `kyber_prekeys`، `fast_ratchet_sender_keys` في `axolotl.db`) | المخطط في [WA_LOCAL_STORAGE.md](./WA_LOCAL_STORAGE.md)؛ لا يُفكَّك هنا (لا يوجد مدخل `crypto_schemes` في أرشيف الأبحاث) |
| نقل Tigon / DGW | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) 13 |
| إثبات مفتاح Keystore ("blacknoise")، Play Integrity | [WA_CLIENT_INTEGRITY.md](./WA_CLIENT_INTEGRITY.md) 2, 3 (توقيع، وليس مخطط تشفير) |
| مفتاح كشف الرسالة المجدولة (`conditionalRevealMessage`) | [WA_MESSAGE_SECRETS.md](./WA_MESSAGE_SECRETS.md) 14: مفتاح كشف عشوائي، وليس HKDF لسرّ الرسالة |
| Private Processing / `libohai.so` | [WA_NATIVE_LIBS.md](./WA_NATIVE_LIBS.md) |

### 1.3 أساس الإصدار

| البنية | أحدث إصدار فُحصت الادعاءات مقابله | كيف |
|--------------|-----------------------------------------------|-----|
| `#PWD_WA:11` | 2.27.2.2: السلاسل الحرفية وسلاسل التشفير فقط؛ التخطيط من 2.26.36.1 / 2.26.41.6 | `rg` على smali الإصدار 2.27.2.2 (`X/HE6`، `X/H33`، `X/A4l`، `X/ZcH`) |
| سرّ الرسالة | 2.27.2.2 (إعادة تحقق أرشيف الأبحاث، smali + proto) | research archive `Protocols/message-secret-encryption/info.md` |
| مفاتيح الوسائط | 2.27.2.2 (سلاسل info، حارس 80 بايت، `non-e2ee-media-key`) | `rg` + research archive |
| Noise | 2.27.2.2 لأسماء الأنماط الـ12 وأحجام TLV؛ ترتيب المزج من 2.26.41.6 | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) 19 |
| رمز الربط، `adv_secret` | 2.27.2.2 أُعيدت رؤية سلاسل الوسوم (`X/RQr`، `X/17f`)؛ الخطوات من 2.26.41.6 | `rg` |
| ADV | سلاسل 2.27.2.2؛ الخوارزمية من native الإصدار 2.26.36.1 | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 5.2a |
| Shortcake | 2.27.2.2 (الثوابت، الوسوم `X/ZBi`، أسماء الـcrates) | `rg` + research archive |
| OPAQUE / VOPRF | سلاسل 2.27.2.2؛ عناوين الدوال 2.26.41.6 | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 6.1 |
| WASafe | 2.27.2.2 (`libwasafe.so` بحجم 21,608 B، `libwasafedeps.so` دون تغيير) | دلتا native-libs في أرشيف الأبحاث |
| syncd | وسوم 2.27.2.2 (`X/QRv`، `KmpSyncdIncomingAntiTamperingValidator`) | `rg` |
| crypt15 | 2.27.2.2: الحرفية الخاصة بالوسم فقط | `rg` (`X/1PF`) |

معرّفات الأصناف المُشوَّشة تتغيّر مع كل بناء؛ كل معرّف أدناه مرفق بإصداره.

---

## 2. اللبنات المشتركة

| اللبنة | المعاملات | أين تُستخدم | المستوى |
|-------|------------|------------|------|
| HKDF-SHA256، مساعد التطبيق | extract = `HMAC-SHA256(salt, ikm)`؛ expand = حلقة RFC 5869 بعدّاد من بايت واحد؛ الملح **32 بايت صفرية** ما لم يُذكر خلاف ذلك؛ `info` بايتات خام | سرّ الرسالة، الوسائط، syncd، Noise (`mixKey`)، الاقتران، مفاتيح المكالمات | `found` |
| صنف مساعد HKDF | `AbstractC38961i0.A00` (2.26.41.6)؛ `1l8.A00` (2.27.2.2، يستدعيه `EQf.A02` بطول 32) | | `found` |
| AES-GCM | JNI native (`WCIAPIGcmAesCreateEncryptedCiphertext`، `...DecryptedPlaintext`، وسيط طول الوسم `0x10`) لأسرار الرسائل؛ بأسلوب BouncyCastle (`C39061iT`) في Noise؛ `AES/GCM/NoPadding` في `X/H33` لـ`#PWD_WA` | IV بطول 12 بايت، وسم 16 بايت يُلحَق بالنص المشفَّر | `found` |
| Curve25519 | مزوّد `org.whispersystems.curve25519` يُختار وقت التشغيل (`C38851hm.A00("best")`): `calculateSignature`، `verifySignature`، `calculateAgreement`؛ حزمة native ثانية `oxidized-curve25519` (Rust، `curve25519-dalek 4.1.3`) | DH في Noise، توقيعات ADV، رمز الربط | `found` |
| SHA-512 / PBKDF2 | mbedTLS (`mbedtls_pkcs5_pbkdf2_hmac`، نوع md `0xb`) في OPAQUE؛ libsodium `crypto_hash_sha512` في مكتبات ACS | OPAQUE، ACS | `found` (شكل الاستدعاء)، `inferred` (نوع md = SHA-512) |
| RSA | `RSA/ECB/PKCS1Padding` و`RSA/ECB/OAEPWithSHA-256AndMGF1Padding` (كلاهما في `X/H33`، 2.27.2.2) | `#PWD_WA` | `found` |

---

## 3. مغلَّف كلمة المرور `#PWD_WA:11`

### 3.1 المعاملات (`found`، 2.26.36.1 `C5ZX.A02` / 2.26.41.6 `HOZ.A02`؛ الحرفية `#PWD_WA:11:` في `X/HE6`، 2.27.2.2)

| البند | القيمة |
|------|-------|
| جلب مفتاح الخادم | `WaPasswordEncryptionKeyQuery`، doc_id **27318258844468227** (2.26.36.1، المخطط `whatsapp-android-www`)، يعيد `wa_password_encryption_key { public_key, key_id }`؛ مفتاح RSA بصيغة PEM X.509 SPKI |
| `epoch` | ثوانٍ، من مساعد ساعة التطبيق (`AbstractC81703e8.A09` = ms / 1000 في 2.26.36.1)؛ تعديل وقت الخادم مُستنتَج |
| مفتاح AES | 32 بايت عشوائية (`KeyGenerator` 256) |
| IV | 12 بايت عشوائية |
| AEAD | `AES/GCM/NoPadding`، **بلا AAD** في هذا المسار؛ الناتج يُقسَّم إلى `ct` ووسم `tag` بطول 16 بايت |
| لفّ المفتاح | `RSA/ECB/PKCS1Padding(serverPublicKey, aesKey)`؛ الطول بعد اللفّ = طول المقياس (256 B لمفتاح 2048 بت) |
| `key_id` | بايت واحد، يجب أن يكون من 1 إلى 255 |
| الترميز | أعلام Base64: `URL_SAFE`، `NO_WRAP`، `NO_PADDING` (العلم 11) |

### 3.2 تخطيط الكتلة (Blob)

| الإزاحة | الحجم | الحقل |
|--------|------|-------|
| 0 | 1 | بايت الإصدار `0x01` |
| 1 | 1 | `key_id` |
| 2 | 12 | IV |
| 14 | 2 | `len(wrapped)`، uint16 little-endian |
| 16 | `len` | مفتاح AES الملفوف بـRSA |
| 16 + `len` | 16 | وسم GCM |
| 32 + `len` | n | النص المشفَّر |

الصيغة النصية: `#PWD_WA:11:<epoch>:<base64url-no-pad(blob)>`. العدد `11` هو إصدار الصيغة؛ أما بايت الإصدار الداخلي فهو `0x01`.

### 3.3 المتغيرات والمستخدمون

| المتغير | المعاملات | المستوى |
|---------|------------|------|
| PKCS1 (`A02`، عبر `A08`) | التخطيط أعلاه، يُستخدم لكلمة المرور | `found` |
| OAEP (`A03` / `A06` في `HOZ`، 2.26.41.6) | RSA-OAEP-SHA-256-MGF1، IV لـGCM ثابت كله أصفار، AAD مطلوب، ملاحظة 2.26.36.1 تقول إن فحص مفتاح RSA >= 4096 بت يجري هنا فقط | `found` |
| `A07` | عكس `A03`: فكّ لفّ RSA-OAEP + فكّ تشفير AES-GCM | `found` |
| `#PWD_WAFFLE:12:<ts>:...` | سلاسل في `X/A4l`، `X/ZcH` (2.27.2.2)؛ كون الكتلة "كتلة كلمة مرور مرتبطة بـWAFFLE" مُستنتَج، الدلالات لم تُفكَّك | `found` (السلسلة)، `inferred` (الدور) |

| المستهلك | ملاحظات | المستوى |
|----------|-------|------|
| عامل التحقق الثاني عند التسجيل | يُرسَل كـ`security_code` (`/v2/security`)؛ يعتمد الخادم على البادئة `#PWD_WA:`؛ محكوم بـAB-prop 26215 (2.26.36.1) | `found` |
| الإنشاء / التغيير القانوني (`XfbWaCreatePasswordMutation`، `XfbWaChangePasswordMutation`) | المتغير `encrypted_password`؛ `device_id` = Base64(SHA-256(ANDROID_ID)) | `found` |
| الاسترداد `exchangeNonce` | الحمولة JSON `{version:1,timestamp,password}` قبل اللفّ | `found` |

الأدوات: `pwd_wa11` يبني (`--encrypt`) السلسلة ويحلّلها؛ فكّ التشفير يحتاج **المفتاح الخاص** RSA للخادم، لذا لا يفتح إلا الكتل التي بنتها الأداة نفسها. الذهاب والإياب لـPKCS1 وOAEP مغطّى بـ`test_pwd_wa11_roundtrip_pkcs1_and_oaep` (متجه محلي). المدخلات التي يجب أن يوفّرها المستدعي: `rsa_public_key` + `key_id` (للتشفير)، `rsa_private_key` (لفكّ التشفير).

تعارض (غير محسوم): ملاحظة أرشيف الأبحاث للإصدار 2.26.36.1 تقول إن المفتاح بحجم 4096 بت، وتُظهر أيضاً مفاتيح ملفوفة بطول 256 بايت "للمفتاح الحيّ 2048 بت"؛ و256 B يوافق مقياس 2048 بت. حجم المفتاح الحيّ `unknown`. مسار PKCS1 لا يفحص حجم المقياس (2.26.41.6 `HOZ.A06` هو فحص الحجم الوحيد).

---

## 4. حالات استخدام HKDF لسرّ الرسالة

### 4.1 الاشتقاق (`found`، 2.26.35.8؛ أُعيد تأكيد البنية في 2.27.2.2 ضمن `EQf.A02`)

```
info = UTF8(originalMessageId) ‖ UTF8(originalMessageSender.raw) ‖ UTF8(modifier.raw) ‖ UTF8(useCase)
prk  = HMAC-SHA256(key = 32 x 0x00, data = messageSecret)
key  = HMAC-SHA256(key = prk, data = info ‖ 0x01)        // HKDF-SHA256, L = 32, one block
```

لا فواصل بين المكوّنات الأربعة. الـJID بصيغة المستخدم (دون الجهاز)؛ ويُترك للمستدعين تقرير ما إذا كان المساعد يزيل الأجهزة (لم يُعَد فحصه في 2.27.2.2). قد يكون المُرسِل والمُعدِّل JID أرقام هواتف أو LID؛ والمستقبِلون دون تعيين قد يجرّبون المرشحَين معاً ويترك القرار لمصادقة GCM.

### 4.2 المعاملات

| البند | القيمة | المستوى |
|------|-------|------|
| السرّ | 32 بايت (وإلا `invalid message_secret secretSize`، `EPi.A01`، 2.27.2.2) | `found` |
| IV | 12 بايت (`invalid encIv ivSize`) | `found` |
| الوسم | 16 بايت يُلحَق (وسيط طول الوسم `0x10` إلى `JniBridge.WCIAPIGcmAesCreateDecryptedPlaintext`) | `found` |
| التشفير | AES-256-GCM، native؛ روتين native على مستوى البايت لم يُقرأ | `found` (الاستدعاء)، `unknown` (جسم native) |
| الناتج | `(encIv, encPayload, targetMessageKey)` | `found` |

### 4.3 حالات الاستخدام

| سلسلة حالة الاستخدام | الحامل (حقل في `Message`) | AAD | البوابة | المستوى |
|-----------------|------------------------------|-----|------|------|
| `Enc Reaction` | `encReactionMessage` **56** | فارغ | | `found` |
| `Poll Vote` | `pollUpdateMessage` **50** | `targetId ‖ 0x00 ‖ modifier.raw` | | `found` |
| `Event Response` | `encEventResponseMessage` **76** | `targetId ‖ 0x00 ‖ modifier.raw` | | `found` |
| `Enc Comment` | `encCommentMessage` **71** | فارغ | | `found` |
| `Event Edit` | `secretEncryptedMessage` **82**، النوع **1** | فارغ | | `found` |
| `Message Edit` | `secretEncryptedMessage`، النوع **2** | فارغ | علم A/B **17811** (`0x4593`، `EoZ`) | `found` |
| `Poll Edit` | `secretEncryptedMessage`، النوع **4** | فارغ | علم kill-switch للاستقبال **24886** (`0x6136`) | `found` |
| `Poll Add Option` | `secretEncryptedMessage`، النوع **5** | فارغ | علم kill-switch للاستقبال **25758** (`0x649e`) | `found` |
| `Bot Message` (WASA) | مسار البوت | `keyId ‖ 0x00 ‖ modifier.raw` (ربط stanza-id) | | `found` |
| `Report Token` | رمز الإبلاغ، `WCMMessageSecretAPIUsecaseCreateDerived(..., 5)` | native | | الحرفية `found` في native `libwhatsapp.so` فقط؛ الدور `inferred` |

حقول `secretEncryptedMessage`: `targetMessageKey` **1**، `encPayload` **2**، `encIv` **3**، `secretEncType` **4**؛ قيمة النوع 3 غير موجودة (تعداد `Ddk` في 2.27.2.2 يعيّن 0، 1، 2، 4، 5). `secretEncryptedMessage` المتداخل مرفوض ويجب أن يساوي مفتاح الرسالة الناتج المفتاحَ الخارجي (2.27.2.2 `EoZ`).

### 4.4 اشتقاق WASA (البوت) على مرحلتين (`found`، 2.27.2.2 فرع WASA في `EQf.A02`)

```
k1  = HKDF-SHA256(secret, salt = 32 x 0x00, info = "Bot Message", L = 32)
key = HKDF-SHA256(k1,     salt = 32 x 0x00, info = id ‖ jidA.raw ‖ jidB.raw, L = 32)
```

يجب أن يكون `jidB` JID مستخدم (`WASA info jid must be a UserJid (hatch_jid)`). النظير native هو `WcmBotMessageSecretAPICreateWithMessageSecret` (الدور مُستنتَج).

### 4.5 الأصناف (2.27.2.2، تتغيّر مع كل بناء)

| الدور | 2.26.41.6 | 2.27.2.2 |
|------|-----------|----------|
| الاشتقاق بما فيه WASA | `AbstractC33322EfC.A02` | `EQf` |
| مساعد فكّ التشفير / اختيار AAD | `C33285Eeb.A04` | `EPi` |
| مسار التشفير | `C33285Eeb.A03` | `FB2` |
| التحريرات (`secretEncryptedMessage`) | `F3Y` | `EoZ` |
| تعداد `SecretEncType` | `E2Q` | `Ddk` |

الأدوات: `message_secret` (انظر 17.2 لحدّ سلسلة info). يوفّر المستدعي `message_secret` بطول 32 بايت (من `MessageContextInfo` للرسالة الأصلية) وIV ومكوّنات info؛ والأداة لا تستخرج الأسرار أبداً.

---

## 5. مفاتيح الوسائط

### 5.1 الاشتقاق (`found`، 2.26.41.6؛ 2.27.2.2 `X/H2g.A01` ما زال يحرس الطول `0x50` ويقطع 16 / 32 / 32)

```
mediaKey   = 32 random bytes (SecureRandom)
okm        = HKDF-SHA256(ikm = mediaKey, salt = 32 x 0x00, info = MmsType.info, L = 80)
iv         = okm[0:16]     cipherKey = okm[16:48]     macKey = okm[48:80]
ciphertext = AES-256-CBC/PKCS5(cipherKey, iv, plaintext)
mac        = HMAC-SHA256(macKey, iv ‖ ciphertext)[0:10]
file       = ciphertext ‖ mac                       // length = floor(n/16)*16 + 16 + 10
fileSha256 = SHA-256(plaintext)      fileEncSha256 = SHA-256(ciphertext ‖ mac)
```

نافذة إعادة استخدام المفتاح: `172800000 ms + nextInt(86400000)` (من يومين إلى ثلاثة). فكّ التشفير بالنطاق: عندما لا تكون بداية النطاق 0، فأول 16 بايت مقروءة هي IV؛ الأجزاء الداخلية `AES/CBC/NoPadding`، والجزء الأخير PKCS#5 (مُستنتَج من اختيار التشفير).

### 5.2 سلاسل HKDF info (`found`، `MmsType`؛ 2.27.2.2 الجدول في `X/0m9`، 15 سياق `WhatsApp ... Keys` إضافة إلى `Group History`)

| Info | يُستخدم من أجل |
|------|---------------|
| `WhatsApp Image Keys` | صورة، ملصق، صورة newsletter، غلاف business، kyc-id |
| `WhatsApp Video Keys` | فيديو، ptv، gif |
| `WhatsApp Audio Keys` | صوت، ptt |
| `WhatsApp Document Keys` | مستند، `db`، `maiba-file` |
| `WhatsApp Image Thumbnail Keys` / `Video Thumbnail Keys` / `Document Thumbnail Keys` / `Link Thumbnail Keys` | المصغَّرات حسب النوع |
| `WhatsApp Chat Wallpaper Keys` | `chat-wallpaper-image` |
| `WhatsApp App State Keys` | `md-app-state` (كتل syncd الخارجية) |
| `WhatsApp History Keys` | `md-msg-hist` |
| `Group History` | `group-history` (المدخل الوحيد الذي ليس بالصيغة `WhatsApp <X> Keys`) |
| `WhatsApp Sticker Pack Keys` / `Sticker Pack Thumbnail Keys` | حزم الملصقات |
| `WhatsApp Payment Background Keys`، `WhatsApp Music Artwork Keys` | خلفية الدفع، غلاف الموسيقى |
| `waffle_hkdf_info`، `PAYMENT_DOC_UPLOAD`، `ads-image` / `ads-video` | وسائط WAFFLE، مستند الدفع، الإعلانات (سلاسل info الحرفية كما هي مخزَّنة) |

### 5.3 مفتاح الوسائط غير E2EE (`found`، `X/Gs1`، 2.27.2.2)

```
nonE2eeKey = HKDF(e2eeKey, salt = 32 x 0x00, info = "non-e2ee-media-key", L = 32)
```

`ContextInfo.mediaDomainInfo` الحقل **74**: `mediaKeyDomain` **1** (0 unknown، 1 E2EE، 2 NON_E2EE)، `e2eeMediaKey` **2**. الفحص محكوم بالعلم **24661** (موضع الاستدعاء لم يُعثر عليه في 2.27.2.2: unknown). أي المنتجات تستخدم نطاق NON_E2EE: unknown.

الأدوات: `media_enc` يفكّ تشفير ملف `.enc` منزَّل بمعلومية `media_key` و`media_type` (انظر 17.3 لاختلافين عن التطبيق).

---

## 6. نقل Noise

### 6.1 المعاملات (`found`، 2.26.41.6؛ سلاسل الأنماط الـ12 أُعيدت رؤيتها في `X/1l2`، 2.27.2.2)

| البند | القيمة |
|------|-------|
| Prologue | `WA 06 03` يُمزَج في الحالة بعد اسم النمط |
| الأسماء، الكلاسيكية | `Noise_XX_25519_AESGCM_SHA256`، `Noise_IK_25519_AESGCM_SHA256`، `Noise_XXfallback_25519_AESGCM_SHA256` (محشوّة بـNUL إلى 32 بايت؛ الأسماء الأطول تُجزَّأ بـSHA-256) |
| الأسماء، PQ | `Noise_XXkem_`، `Noise_XXkem-FS_`، `Noise_XXkemEph_` + `25519_MLKEM512_AESGCM_SHA256`؛ `Noise_IKkem+`، `Noise_IKkem-FS+`، `Noise_IKkem2+` + `X25519+MLKEM512+AESGCM256+SHA256`؛ وصيغ `...fallback_` المقابلة |
| التجزئة | SHA-256، `mixHash(d): h = SHA256(h ‖ d)` |
| `mixKey(dh)` | `okm = HKDF-SHA256(salt = ck, ikm = dh, info = none, 64)`؛ `ck = okm[0:32]`، `k = okm[32:64]`، `n = 0` |
| AEAD | AES-256-GCM، IV بطول 12 بايت = `00000000 ‖ n (big-endian 8 B)`، AAD = `h`، وسم 128 بت |
| `split()` | `okm = HKDF-SHA256(salt = ck, ikm = empty, info = none, 64)`؛ `sendKey = okm[0:32]`، `recvKey = okm[32:64]` |
| DH | Curve25519 `calculateAgreement` |
| KEM | ML-KEM-512 (`MLKEM512`)؛ نوع TLV للمفتاح العام PQ للخادم `0x02`، الطول 800؛ نوع ترويسة TLV `0x01`؛ نوع TLV للنص المشفَّر FS هو `0x04`، الطول 768 (السلاسل ما زالت موجودة في `X/1jx`، `X/1kk`، 2.27.2.2) |
| سياسة PQ | العلم **20161** (الوضع NONE / ENABLE / ENFORCE)، العلم **34536** (المتغير `IKKEM`، `IKKEM_FS`، `XXKEM_EPH_IKKEM2`، `XXKEM_EPH_ONLY`) |
| سلسلة الشهادات | `NoiseCertificate` الورقة والوسيطة، المُصدِر `WhatsAppLongTerm1`، مفتاح الجذر مثبَّت؛ نافذة الصلاحية لم تُقرأ (2.27.2.2: تُقرأ `serial` و`issuerSerial` و`key` فقط) |

### 6.2 تسلسل XX

| # | الاتجاه | عمليات الحالة |
|---|-----------|------------------|
| 1 | C إلى S: ClientHello (مؤقت) | `mixHash(e_c)` |
| 2 | S إلى C: ServerHello (مؤقت، ثابت، حمولة) | `mixHash(e_s)`، `mixKey(DH(e_c, e_s))`، فكّ تشفير الثابت، `mixKey(DH(e_c, s_s))`، فكّ تشفير سلسلة الشهادات |
| 3 | محلي | يجب أن يساوي مفتاح الورقة `s_s` |
| 4 | C إلى S: ClientFinish (ثابت، حمولة) | تشفير `s_c`، `mixKey(DH(s_c, e_s))`، تشفير ClientPayload |
| 5 | محلي | `split()`، كلا العدّادين 0 |

خطوات PQ: النص المشفَّر للتغليف (encapsulation) يمرّ عبر `mixHash` والسرّ المشترك عبر `mixKey` (بنية `found`، موضع TLV على السلك لم يُفكَّك). `static_pq_key` (base64) في `<success>` يُقرأ فقط للمتغير `IKKEM_FS`. نصوص الاستئناف (IK) والرجوع (fallback) مُستنتَجة من معدِّل fallback القياسي في Noise.

الأدوات: لا يوجد. لا يمكن فكّ تشفير التقاط سلبي بالسجلّ؛ مفاتيح الجلسة موجودة داخل المصافحة فقط.

---

## 7. لفّ رمز الربط و`adv_secret`

### 7.1 رمز الربط واللفّ (`found`، 2.26.41.6 `K1T`؛ سلاسل الوسوم في `X/RQr`، `X/17f`، 2.27.2.2)

| الخطوة | المعاملات |
|------|------------|
| الرمز | 5 بايتات عشوائية تُرمَّز كـ8 محارف من 5 بتات، الأبجدية `123456789ABCDEFGHJKLMNPQRSTVWXYZ` (32 رمزاً) |
| من الرمز إلى المفتاح | PBKDF2-HMAC-SHA256، **131072** تكرار، ناتج 256 بت، كلمة المرور = محارف الرمز، الملح = أول 32 بايت من الكتلة الملفوفة |
| المفتاح المؤقت الملفوف | `[salt 32 ‖ IV 16 ‖ AES-256-CTR ciphertext]`، النص الأصلي = مفتاح X25519 عام بطول 32 بايت، الحد الأدنى للطول 48 |
| رد الجهاز الأساسي | مفتاح X25519 المؤقت الخاص به ملفوف بالطريقة نفسها (ملح وIV جديدان، الرمز نفسه) |

### 7.2 حزمة المفاتيح و`adv_secret` (`found`، `KYB` الحالة 0 / `K1T.A03`، 2.26.41.6)

| الخطوة | المعاملات |
|------|------------|
| `eph` | `X25519(primary ephemeral priv, companion ephemeral pub)` |
| الحزمة | `[salt 32 ‖ nonce 12 ‖ AES-256-GCM ciphertext+tag]`، الحد الأدنى 44 بايت |
| مفتاح الحزمة | `HKDF-SHA256(salt = bundle salt, ikm = eph, info = "link_code_pairing_key_bundle_encryption_key", L = 32)` |
| النص الأصلي للحزمة | `companion identity pub (32) ‖ primary identity pub (32) ‖ random (32)` |
| `adv_secret` | `HKDF-SHA256(salt = 32 x 0x00, ikm = eph ‖ X25519(primary identity priv, companion identity pub) ‖ random, info = "adv_secret", L = 32)` |
| مفتاح التسليم (Handoff) | `HKDF(adv_secret, info = "shortcake-passkey-handoff-v1")`، 32 B، محفوظ في `PairingHandoffKeyHolder`؛ يُستخدم كمفتاح HMAC لـ`pairing_handoff_proof` (`X/Qn0`، 2.27.2.2) |

مسار QR يحمل `adv_secret` كحقل QR رقم **4** بصيغة base64 (يولّده الرفيق؛ انظر [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 3). وهو مفتاح HMAC لغلاف ADV (`ADVSignedDeviceIdentityHMAC`، `HmacSHA256`؛ found)؛ الحسابات المستضافة (hosted) تضيف البادئة `06 05` قبل بيانات MAC.

وسم منفصل `Canonical Ent Companion Nonce Encrypt` (`QzP`، 2.27.2.2) موجود لتسجيل الرفيق للمستخدم القانوني (canonical)؛ لم تُتتبَّع بنيته (unknown).

الأدوات: لا يوجد.

---

## 8. توقيعات ADV

### 8.1 البادئات (`found`، 2.26.41.6 `AbstractC051108f`)

| البادئة | ما يوقّعه | الموقِّع |
|--------|-------|--------|
| `06 00` | توقيع الحساب: `prefix ‖ details ‖ companion identity pub` | مفتاح هوية الجهاز الأساسي |
| `06 05` | توقيع الحساب المستضاف؛ تُضاف أيضاً قبل بيانات HMAC المستضافة | مفتاح هوية الجهاز الأساسي / adv secret |
| `06 01` | توقيع الجهاز: `prefix ‖ details ‖ companion identity pub ‖ accountSignatureKey` | مفتاح هوية الرفيق |
| `06 06` | توقيع الجهاز المستضاف | مفتاح هوية الرفيق |
| `06 02` | `ADVSignedKeyIndexList`: `prefix ‖ details` | مفتاح هوية الجهاز الأساسي |
| `06 07` | إثبات غير E2EE ("هجين") (`AeaUtils`) | مفتاح هوية الجهاز الأساسي |

المفاتيح: 32 بايت مع بايت نوع `5`؛ التوقيعات 64 بايت؛ HMAC هو `HmacSHA256`. رسائل proto: `ADVDeviceIdentity` (`rawId` 1، `timestamp` 2، `keyIndex` 3، `accountType` 4، `deviceType` 5)، `ADVSignedDeviceIdentity` (`details` 1، `accountSignatureKey` 2، `accountSignature` 3، `deviceSignature` 4)، `ADVSignedDeviceIdentityHMAC` (`details` 1، `hmac` 2، `accountType` 3)، `ADVKeyIndexList`، `ADVSignedKeyIndexList`. أنواع الحسابات: E2EE 0، HOSTED 1، NON_E2EE 2.

### 8.2 الخوارزمية

| الادعاء | الدليل | المستوى |
|-------|----------|------|
| الموقِّع في جانب Java هو مزوّد Signal curve25519 (`calculateSignature(random 64 B, priv, msg)`) | `C38851hm.A00("best")` | `found` |
| `oxidized-curve25519` الـnative ينفّذ XEdDSA (`src/xeddsa.rs`) وVRF (`vrf.rs`) وElligator2 (`elligator.rs`) فوق `curve25519-dalek 4.1.3` | سلاسل مسارات مصدر Rust، `libwhatsapp.so` الإصدار 2.26.36.1؛ نُقل إلى `librust.so` / `libwhatsappmerged.so` بحلول 2.26.49.6؛ `librust.so` في 2.27.2.2 فيه `liboxidized_curve25519_jni.so` و`VEdDSA_25519_SHA512_Elligator2` | `found` |
| سلسلة ADV تستدعي `oxidized-curve25519` تحديداً | موضع الاستدعاء لم يُتتبَّع | `inferred` |
| قاعدة الطابع الزمني: `ts = max(srv if abs(srv - now) <= 86400 else now, last + 1)`، رتيب لكل حساب | `C24270w6.A00` | `found` |

ترتيب التحقق على السلك: المفتاح الأساسي معروف، مفتاح الرفيق قابل للتحليل، توقيع الحساب، توقيع الجهاز، توقيع قائمة فهرس المفاتيح واتساق الطابع الزمني ([WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 5.5). الأدوات: لا يوجد.

---

## 9. Shortcake (الربط المقيَّد، CRSC v3)

| البند | القيمة | المستوى |
|------|-------|------|
| KEM | ML-KEM-768: المفتاح العام 1184 B (`0x4a0`)، النص المشفَّر 1088 B (`0x440`)، السرّ المشترك 32 B؛ ثوابت `ShortcakeJni`: `PRIVATE_KEY_SIZE = 0x40`، `SAS_SIZE = 0x20`، `SESSION_KEY_SIZE = 0x20`، `MESSAGE_TWO_SIZE = 0x482`، `RESPONDER_STATE_SIZE = 0x985` (2.27.2.2) | `found` |
| هجين | `hnEpoch1EphPub` (مؤقت كلاسيكي) بجانب `hnMlkemPub` (ML-KEM-768) في مغلَّف الإقلاع: ECDH كلاسيكي زائد KEM من نوع PQ | `found` (الحقول)، `inferred` (الجمع) |
| الحزمة (Suite) | `CompanionEphemeralIdentity.offeredSuite` **4** تعداد `XWING = 1`؛ الجهاز الأساسي يكتب `XWING` في `selectedSuite` **3**؛ تفسير "X-Wing hybrid KEM" مُستنتَج (2.27.2.2) | `found` (الحقل)، `inferred` (المعنى) |
| رسائل CRSC v3 PQ | `shortcakeMessage1` يُفحص حجمها `0x4e2` (1250 B)؛ `shortcakeMessage2` `0x482` (1154 B)؛ دوال `ShortcakePqJni` native: `nativeInitiatorStart/Finish`، `nativeResponderStart/Finish`، `nativeCheckMessageOne/Two`، `nativeFree`؛ الحالة `OK 0`، -1 decode، -2 length، -3 empty AAD، -4 start، -5 commitment mismatch، -6 handle، -7 finish | `found` |
| حزمة native | 2.26.36.1: `libwhatsapp.so` مع liboqs ML-KEM عبر libsignal `KEMPublicKey.encapsulateNative`؛ 2.26.49.6: `librust.so` crate `shortcake-tethered-jni`، `shortcake 0.1.0-pre.4`، `ml-kem 0.3.4` (Rust صرف، بلا `OQS_`)؛ 2.27.2.2: crate `shortcake-jni`، `libshortcake_jni.so`، `shortcake 0.1.0-pre.5` | `found` (سلاسل) |
| سياقات وسوم HKDF (`X/ZBi`، 2.27.2.2؛ أُعيد العثور على السبعة كلها) | `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_V1`، `WA_TETHERED_EPOCH1_HN_KEY_POP_V1`، `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_HASH_V1`، `WA_TETHERED_EPOCH1_PRIMARY_FINISH_V1`، `WA_TETHERED_EPOCH1_WA_KEY_POP_V1`، `WA_TETHERED_EPOCH1_HYBRID_KX_V1`، `WA_TETHERED_LINK_IDENTITY_CONTEXT_V1` | `found` |
| نص المصافحة، AEAD، كيفية مزج سرّ KEM | كود Rust، لم يُنسَخ | `unknown` |
| تدوير / ترحيل الحقبة (epoch) (سجلات "shadow") | السلاسل `Migration epoch mismatch`، `Migration shadow serial mismatch`، `Invalid migration frame version`؛ الدور مُستنتَج | `found` (سلاسل)، `inferred` (الدور) |

مسار KEM الخاص بـPQXDH في libsignal ما زال يستخدم liboqs (2.26.49.6 وما بعده)؛ Shortcake وحده تركه. الأدوات: لا يوجد (يتطلب hook حياً لـ`nativeResponderStart/Finish` لالتقاط نص البايتات).

---

## 10. OPAQUE (WES) ووسوم VOPRF-06

### 10.1 ما هو موجود

| البند | القيمة | المستوى |
|------|-------|------|
| آلة الحالة | `WESOpaqueClientRegistration{Start,Finish}Result`، `...State`، `WESOpaqueClientLogin{Start,Finish}Result`، `...State` في `libwhatsapp.so` (أُعيد التأكيد في 2.27.2.2) | `found` |
| وسوم OPRF | `VOPRF06-HashToGroup-`، `VOPRF06-Finalize-`: draft-irtf-cfrg-voprf-06؛ معرّف ciphersuite المُلحَق وقت التشغيل لم يُلتقط | `found` (الوسوم)، `unknown` (معرّف الحزمة) |
| التجزئة | SHA-512 (mbedTLS init / update / finish في دوال hash-to-group وfinalize) | `found` |
| KSF | `mbedtls_pkcs5_pbkdf2_hmac`: كلمة المرور = ناتج OPRF بطول 64 بايت، الملح = ASCII `OPAQUE_PBKDF2_SALT` (18 بايت)، الطول المشتق 64، نوع md `0xb` (SHA-512 في ترقيم mbedTLS 3.6، مُستنتَج)، عدد التكرارات وسيط من المستدعي | `found` (الشكل)، `inferred` (التجزئة) |
| ما بعد KSF | `mbedtls_hkdf_extract` + ثلاث `mbedtls_hkdf_expand` (نوع md `0xb`) | `found` |
| الحزمة الثانية | `com/facebook/vesta/VestaClient` إلى `libvesta_client_jni.so`، و`opaque-ke` مضمَّن في `librust.so` | `found`؛ أي الحزمتين تخدم تسجيل دخول حيّاً هو `unknown` |

### 10.2 من يستدعيه

| السؤال | النتيجة | المستوى |
|----------|---------|------|
| هل تستخدم كلمة مرور الحساب OPAQUE؟ | لا: مسار كلمة المرور يبني `#PWD_WA:11` (القسم 3)؛ و`SetPasswordMutation` / `CheckPasswordMutation` بلا موضع استدعاء | `found` (غياب في المسارات المقروءة) |
| المستدعي Java لآلة الحالة native | بروتوكول النسخ الاحتياطي المشفَّر (بادئة السجل `encb/`): `EncBackupViewModel`، وIQs `sendInitRegIq`، `sendBeginRegIq`، `sendFinishRegIq`، `sendInitLoginIq`، `sendDeleteAccountIq`؛ استدعاءات الإنهاء native تأخذ `100000` | `found` (Java)، `inferred` (الربط بـ`WESOpaque*`، `100000` = تكرارات PBKDF2) |
| استجابة begin-login | تحقق Ed25519 من `l2` بالتوقيع `l2_sig` والمفتاح `ed_pub`؛ الحقول `count`، `backoff`، `max_attempts` | `found` |
| أي مكتبة VOPRF يستدعيها OPAQUE | libsignal `NativeVOPRFExtension` (وسوم VOPRF06) مقابل Meta ACS `libvoprf-*.so`: لم تُتتبَّع | `inferred` (VOPRF06) |
| تخطيطات KE1 / KE2 / KE3 وسجل التسجيل، متغير AKE، محتويات المغلَّف، مفتاح التصدير / MAC | لم تُفكَّك | `unknown` |

الأدوات: `opaque` هيكل فارغ؛ لا توجد عملية خارج الجهاز. تصحيح منقول من أرشيف الأبحاث: ملخص السجلّ "additive-blinding VOPRF-06 over 25519" يخلط مكتبتين؛ التعمية الجمعية في مكتبات ACS (القسم 11)، ووسوم OPAQUE في `libwhatsapp.so`.

---

## 11. VOPRF لبيانات الاعتماد المجهولة ACS

| البند | القيمة | المستوى |
|------|-------|------|
| المكتبات | `libvoprf-ed25519.so`، `libvoprf-ristretto.so`، صادرات جسر JNI: `initVoprfBuffer`، `blind`، `unblind`، `unblindBatched`، `computeSharedSecret`، `verifyEd25519`؛ مطابقة بايتاً ببايت في 2.27.2.2 و2.26.49.6 عدا ملاحظة build-id | `found` |
| `blind(msg)` (Ed25519) | `r = scalar_random`؛ `blinded = from_uniform(SHA512(msg)) + r*G` (جمعي، وليس ضربياً كما في RFC 9497) | `found` |
| `blind(msg)` (ristretto) | `blinded = ristretto255_from_hash(SHA-512(msg)) + r*B`؛ السياق `"OPRFV1-" 0x01 "-ristretto255-SHA512"` (2.26.49.6) | `found` |
| إزالة التعمية / السرّ المشترك | unblind `Z - bf*Y`؛ `computeSharedSecret = SHA-512(message ‖ unblindedSignature)` في مخزن 64 بايت يوفّره المستدعي (2.26.49.6) | `found` |
| DLEQ | تحدّي إثبات مفرد `SHA-512(G ‖ Y ‖ M ‖ Z ‖ t2 ‖ t3)`؛ سياق الدفعة `"OPRFV1-" 0x01 "-ed25519-SHA512"`؛ `verify` = `crypto_sign_verify_detached` | `found` |
| مستهلكو Java | كود `ACSToken/` في `X/Z7B`، `X/ZlY`، `X/ZmM` (2.27.2.2) عبر `com.whatsapp.infra.acs.VoprfEd25519`؛ libsignal `NativeVOPRFExtension` (`libcurve25519.so`) ينفّذ blind / unblind؛ لا مستدعي من WhatsApp لأغلفة `com.facebook.privacy.acs.Voprf*` | `found` |
| العمليات | `WaAcsGetConfig` doc_id **27388182297440754**، `WaAcsIssueCredentials` doc_id **26645395115100537** (أصول فقط؛ النقل لم يُتتبَّع) | `found` (المعرّفات)، `unknown` (الاستخدام) |
| الحالة على الجهاز | `shared_prefs/acs_token_WA_*.xml`: قيم base64 هي `original_token_string`، `shared_secret_string` | `found` |

الأدوات: `acs_token` يحلّل ملف XML على الجهاز إلى أطوال وhex (دون فكّ تشفير: القيم base64 في حالة السكون، وليست مشفَّرة أكثر)؛ مغطّى بـ`test_acs_token_parse_real_device`. المخطط لا يمسّ VOPRF.

---

## 12. رمز سلامة WAFFLE / WASafe

### 12.1 المغلَّف (`found`، فكّ تجميع `libwasafedeps.so` في 2.26.36.1؛ المكتبة دون تغيير في 2.27.2.2)

| الخطوة | العملية |
|------|-----------|
| 1 | `mbedtls_ctr_drbg_random(..., 0x20)`: 32 بايت عشوائية، مقصوصة بأسلوب Curve25519، العدد القياسي الخاص المؤقت لـX25519 |
| 2 | المفتاح العام المؤقت = scalar * base point |
| 3 | ECDH من نوع X25519 مع المفتاح العام للخادم (`WASafeDepsCryptoInputSetServerPublicKey`)؛ يُصفَّر العدد القياسي |
| 4 | `mbedtls_gcm_setkey` / `crypt_and_tag` على بيانات الإشارة (المدخل محدود بـ`< 0x2801` = 10241 B) بمفتاح مشتق من السرّ المشترك |
| 5 | الناتج `ephemeral_pub ‖ AES-GCM ciphertext+tag`، base64: القيمة التي تعيدها `WASafeSignalsGetBase64EncodedData` |

دورة الحياة: `WASafeSignalsCreate`، `Configure(detectionType)`، `Prepare`، `GetBase64EncodedData`، `Release`؛ و`libwhatsapp.so` يحلّ `libwasafe.so` عبر `dlsym` ويغلّفه كـ`WAIntegrityPrepareSafeSignals(WASafeDetectionType)`.

### 12.2 لكل إصدار

| البند | 2.26.36.1 / 2.26.41.6 | 2.27.2.2 | المستوى |
|------|----------------------|----------|------|
| `libwasafe.so` الدالة `Prepare` | هيكل فارغ، يخزّن `0x1092` | دالة بحجم 0x444 بايت، وسيط قناع بتات، 14 سلسلة مفكوكة التشفير، 10 فحوص (مقارنات خصائص النظام `0x564d01` إلى `0x564d07`، ثلاثة فحوص `stat()` من `0x564d08` إلى `0x564d0a`)؛ النصف العالي `0x564d` = ASCII "VM" يُقرأ كعلامات محاكي | `found` (البنية)، `inferred` (المعنى) |
| حجم `libwasafe.so` | 12,960 B (2.26.49.6) | 21,608 B | `found` |
| `libwasafedeps.so` | | 15,384 B، نفس sha256 كما في 2.26.49.6 | `found` |
| المفتاح العام للخادم | ثابت 32 بايت | مطابق بايتاً ببايت (بادئة sha256 `eb99a0d5`)، إزاحة الملف `0xe4b` | `found` |
| KDF من السرّ المشترك إلى مفتاح AES، اشتقاق nonce لـGCM | | | `unknown` |
| محتوى الإشارات، قيم `WASafeDetectionType`، أسماء الخصائص والمسارات (مشفَّرة في حالة السكون) | | | `unknown` |

ثابت build id المرئي من Java (`jnidispatchI(5)`، سمة WAM رقم 15611) هو build id للتطبيق (`0x441bd5d0` في 2.27.2.2)، وليس قيمة WASafe (found).

الأدوات: `waffle_token` يؤطّر كتلة base64 فقط (الطول الكلي، أول 32 بايت يُفترض أنها المفتاح العام المؤقت، طول الباقي)؛ ولا يستطيع فكّ التشفير دون المفتاح الخاص للخادم (محفوظ في جانب الخادم، وليس في العميل) وKDF.

---

## 13. مفاتيح syncd (حالة التطبيق)

| البند | القيمة | المستوى |
|------|-------|------|
| مفاتيح الطفرات | `HKDF-SHA256(ikm = syncKey(32), salt = 32 x 0x00, info = "WhatsApp Mutation Keys", L = 160)` (الوسم في `X/QRv`، 2.27.2.2) | `found` |
| التقسيم | 0-31 مفتاح الفهرس (HMAC-SHA256)؛ 32-63 مفتاح القيمة (AES-256-CBC)؛ 64-95 مفتاح MAC للقيمة (HMAC-SHA512)؛ 96-127 مفتاح MAC للقطة؛ 128-159 مفتاح MAC للرقعة | `found` |
| السجل | `iv(16) ‖ AES-CBC ciphertext ‖ valueMac(32)`؛ `valueMac = HMAC-SHA512(valueMacKey, op ‖ keyId(6) ‖ iv ‖ ct ‖ len8)[0:32]` (`op` 0x01 SET، 0x02 REMOVE)؛ `indexMac = HMAC-SHA256(indexKey, UTF8(index))` | `found` |
| LT-Hash | 128 بايت = 64 مساراً u16 بنظام little-endian؛ `expanded = HKDF-SHA256(ikm = valueMac, salt = 32 x 0x00, info = "WhatsApp Patch Integrity", L = 128)`؛ جمع أو طرح المسارات بمقياس 2^16 | `found` |
| MACs | `snapshotMac = HMAC-SHA256(snapshotKey, ltHash ‖ version8 ‖ collection)`؛ `patchMac = HMAC-SHA256(patchKey, snapshotMac ‖ valueMacs ‖ version8 ‖ collection)` | `found` |
| الكتل الخارجية | مفتاح بأسلوب الوسائط مع info هو `WhatsApp App State Keys` (القسم 5.2) | `found` |
| مفتاح المزامنة | عشوائي، غير مشتق من مفاتيح Signal؛ يُشارَك عبر رسائل مشاركة مفتاح حالة التطبيق | `found` |

الأدوات: لا يوجد في `wa-decrypt`. التفاصيل: [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) 5, 6.

---

## 14. مفاتيح المكالمات

| البند | القيمة | المستوى |
|------|-------|------|
| مفتاح المكالمة | 32 بايت عشوائية، تُسلَّم لكل جهاز داخل `Message` مشفَّرة بـSignal (`call.callKey` الحقل **1**) في `<enc v type="msg" or "pkmsg">`؛ `session_type="pq"` يدلّ على جلسة Signal من نوع PQ | `found` |
| `generateE2EKeysV2` | `HKDF-SHA256(salt = 32 x 0x00, ikm = callKey, info = engine string, L = 46)` (`E2E_EXTENDED_V2_KEY_LENGTH`) | `found` |
| `getSecureSsrc` | HKDF-SHA256 إلى 4 بايتات | `found` |
| وسوم المحرّك | `e2e sframe key`، `hbh srtp key`، `uplink hbh srtcp key`، `downlink hbh srtcp key`، `warp auth key`؛ 2.27.2.2 يضيف `e2e sframe key hbh dc`، `warp auth salt` (`derive_and_update_warp_mi_keys` لم يعد موجوداً) | `found` (سلاسل)، `inferred` (الأدوار) |
| إعادة المفتاح (Rekey) | `enc_rekey` الإصدار 2 unicast / fanout يعيد تشفير المفتاح الخام لكل جهاز؛ الإصدار 3 حمولة `RekeyKeyEntry` متكررة، keygen **3** | `found` (الشكل)، `inferred` (اختيار v3) |
| المفتاح الأساسي لـSFrame (Web / Desktop، إعادة تنفيذ Cobalt، ملاحظة أرشيف الأبحاث) | `HKDF-SHA256(ikm = rawKey[16:32], salt = rawKey[0:16], info = "e2e sframe key" + device-qualified JID, L = 32)`؛ يجب أن يكون keygen 2 | `inferred` (native الخاص بـAndroid لم يُقرأ) |
| سرّ SRTP الرئيسي (المصدر نفسه) | `HKDF-SHA256(ikm = rawKey, salt = 32 x 0x00, info = deviceJid, L = 30)` = مفتاح 16 B + ملح 14 B | `inferred` |
| مفاتيح قفزة بقفزة (hop-by-hop) (المصدر نفسه) | من `<hbh_key>` الخاص بالمرحِّل (30 B): `chainSalt = HKDF(ikm = key[0:14], salt = 32 x 0x00, info = "<label> salt", 32)`، `master = HKDF(ikm = key[14:30], salt = chainSalt, info = "<label> key", L)` | `inferred` |
| تخطيط 46 بايت، سلاسل `info` الدقيقة في Android، سلاسل SFrame / hop-by-hop | native، لم يُفكَّك | `unknown` |

الأدوات: `call_keys` موسِّع HKDF-SHA256 عام (`derive(shared_secret, info, length, salt)`)؛ لا يأتي بأي وسوم ولا يفكّ تشفيراً. لا تدّعِ أبداً أنه يفكّ تشفير مكالمة.

---

## 15. النسخة الاحتياطية crypt15

| البند | القيمة | المستوى |
|------|-------|------|
| بادئة الملف | protobuf محدَّد الطول `BackupPrefix`: `key_type_deprecated` 1، `wa_provided_key_data` 2، `e2ee_key_data` 3، `backup_metadata` 4، `passkey_encryption_metadata` 5، `key_type_new` 6؛ أنواع المفاتيح `WA_PROVIDED` 0، `E2EE_DEPRECATED` 1، `E2EE_PASSWORD` 2، `E2EE_ENCRYPTION_KEY` 3، `E2EE_PASSKEY` 4 | `found` (2.26.41.6) |
| ملفات المفاتيح | `encrypted_backup.key` (مفتاح جذر 32 B)، `encrypted_backup.key_id`، `password_data.key`، `passkey_data.key`، `vault_backup.key` (32 B)، `prf_derived_root_key.key`، `secret_code.key` | `found` (الأسماء، الأحجام)، `unknown` (محتوى الأخيرين) |
| الوسم | ASCII `backup encryption` كبايتات ثابتة (`X/1PF`، 2.27.2.2) | `found` |
| مخطط الأداة | `key = HKDF-SHA256(rootKey, 32, salt = 32 x 0x00, info = "backup encryption\x01")`؛ AES-256-GCM على zlib(sqlite)؛ IV بطول 16 بايت يؤخذ من نهاية الترويسة المسبوقة بالطول | `inferred` (المخطط العام كما هو مرمَّز في الأداة) |
| تخطيط التشفير / KDF / MAC للنص المشفَّر في هذا APK | لم يُقرأ | `unknown` |
| النسخ المحمية بكلمة مرور | نوع المفتاح `E2EE_PASSWORD` موجود؛ تدفق OPAQUE `encb/` (القسم 10) يعيد مفتاح نسخة احتياطية عبر حقلَي proto `backupKeyData_` / `opaqueChallenge_`؛ علاقة ذلك المفتاح بمفتاح جذر crypt15 لم تُتتبَّع | `found` (نوع المفتاح، الحقول)، `unknown` (العلاقة) |

عيب محتمل في الأداة (`inferred`، من قراءة `crypto.hkdf_expand`): الأداة تمرّر الوسم مع `\x01` لاحقة كـ`info` لـHKDF، والتوسيع العام يُلحق بايت العدّاد `0x01` مرة أخرى. حرفية 2.27.2.2 لا تحوي `\x01`، وهذا يوافق القراءة بأن `\x01` هو عدّاد expand في HKDF يدوي من كتلة واحدة. لم يُختبر على نسخة احتياطية حقيقية؛ ولهذا السبب `crypt15` بحالة `partial`.

الأدوات: `crypt15` يحتاج مفتاح الجذر بطول 32 بايت من المستدعي، وكذلك `iv` / `header_len` لكل ملف.

---

## 16. جرد الوسوم

| الوسم / info / الملح | البنية | الطول | القسم |
|---------------------|--------------|--------|---------|
| `WhatsApp <Type> Keys`، `Group History` | HKDF للوسائط | 80 | 5.2 |
| `non-e2ee-media-key` | مفتاح وسائط غير E2EE | 32 | 5.3 |
| `<id><senderJid><modifierJid><useCase>` | مفتاح سرّ الرسالة | 32 | 4.1 |
| `Bot Message` | المرحلة 1 من WASA | 32 | 4.4 |
| `WhatsApp Mutation Keys` | مفاتيح syncd | 160 | 13 |
| `WhatsApp Patch Integrity` | توسيع مسارات LT-Hash | 128 | 13 |
| `link_code_pairing_key_bundle_encryption_key` | مفتاح حزمة الاقتران | 32 | 7.2 |
| `adv_secret` | سرّ الاقتران | 32 | 7.2 |
| `shortcake-passkey-handoff-v1` | مفتاح HMAC للتسليم | 32 | 7.2 |
| `WA_TETHERED_*_V1` (7 وسوم) | Shortcake | n/a | 9 |
| `VOPRF06-HashToGroup-`، `VOPRF06-Finalize-`، `OPAQUE_PBKDF2_SALT` | OPAQUE | 64 | 10 |
| سياقات `OPRFV1-<ver>-<suite>` | DLEQ في ACS | n/a | 11 |
| `backup encryption` (+ `\x01` في الأداة) | crypt15 | 32 | 15 |
| `e2e sframe key`، `hbh srtp key`، `warp auth key` | محرّك المكالمات | n/a | 14 |
| `Canonical Ent Companion Nonce Encrypt` | nonce رفيق canonical | unknown | 7.2 |
| أسماء أنماط Noise | تهيئة حالة Noise | 32 | 6.1 |

---

## 17. الأدوات: `Tools/wa-decrypt`

### 17.1 السجلّ (research archive، 8 مخططات)

| المخطط | الحالة | الاتجاه | المدخلات التي يجب أن يحملها المستدعي | هل يفكّ بيانات حقيقية ملتقَطة؟ |
|--------|--------|-----------|-----------------------------|------------------------------|
| `pwd_wa11` | منفَّذ | تشفير، فكّ تشفير | المفتاح العام RSA للخادم + `key_id` / المفتاح الخاص | فكّ التشفير للكتل ذاتية الصنع فقط (المفتاح الخاص للخادم) |
| `message_secret` | منفَّذ | تشفير، فكّ تشفير | `message_secret`، `original_message_id`، `iv`، `aad` اختياري | فقط بالحل البديل في 17.2 |
| `media_enc` | منفَّذ | فكّ تشفير | `media_key`، `media_type` | نعم، مع التحفظات في 17.3 |
| `acs_token` | منفَّذ | تحليل | `acs_token_*.xml` | تحليل فقط |
| `crypt15` | جزئي | فكّ تشفير | مفتاح جذر 32 بايت، `iv` و`header_len` اختياريان | لم يُختبر على ملف حقيقي |
| `call_keys` | جزئي | مساعد HKDF | السرّ، `info`، `length` | لا |
| `waffle_token` | هيكل فارغ | تأطير | base64 للرمز | لا |
| `opaque` | هيكل فارغ | لا شيء | لا شيء | لا |

الواجهات: CLI بلغة Python (`wa_decrypt.cli list | info | run`)، مكتبة (`load_schemes()`)، ومنفذ JS هو `js/wa-decrypt.mjs` لـ`messageSecret` و`media` و`pwdWa11` و`hkdf`. `--version` / `--detect` يختاران `params_by_version`؛ والإصدارات المستقبلية المجهولة تعود إلى أحدث معاملات معروفة. الاختبارات: 6 تنجح (متجه HKDF من RFC 5869، message-secret، `pwd_wa11` PKCS1 + OAEP، ذهاب وإياب الوسائط، تحليل `acs_token` حقيقي، حلّ الإصدار)، شُغّلت في 2026-12-31. كلها اختبارات اتساق ذاتي؛ لا يستخدم أي منها كتلة WhatsApp ملتقَطة.

### 17.2 `message_secret`: سلسلة info مبسَّطة

التطبيق يشتق بـinfo من أربعة مكوّنات (القسم 4.1). أما `derive_key` في الأداة فيأخذ `info = original_message_id` (+ `info_extra` اختياري لا تمرّره `decrypt` ولا `encrypt`). لذلك لا تُفكّ كتلة من عميل حقيقي إلا إذا مرّر المستدعي **سلسلة info المتسلسلة كاملة** كـ`original_message_id` (مُستنتَج من قراءة `message_secret.py`: القيمة تُرمَّز UTF-8 وتُستخدم كـinfo دون تغيير؛ لم يُختبر). كما يحتاج Poll Vote وEvent Response إلى `aad` = `targetId ‖ 0x00 ‖ modifier`. السطر "info=originalMessageId" في README هو التبسيط، وليس سلوك التطبيق. مستوى أرشيف الأبحاث نفسه للبنية الكاملة هو `found` (2.26.35.8، 2.27.2.2)؛ أما الذهاب والإياب في الأداة فمستواه `tested` للمتجه المحلي فقط.

### 17.3 `media_enc`: الفروق عن التطبيق

| البند | التطبيق (`found`) | الأداة |
|------|---------------|------|
| طول HKDF | 80 بايت (`iv` 16، cipher 32، mac 32) | 112 بايت؛ `ref_key` الإضافي (80 إلى 112) لا يستخدمه التطبيق؛ أول 80 بايت متطابقة |
| info المصغَّرات | `thumbnail-image` يستخدم `WhatsApp Image Thumbnail Keys` | `APP_INFO["thumbnail-image"]` = `WhatsApp Image Keys` (عدم تطابق؛ مفتاح خاطئ للمصغَّرات) |
| الأنواع | 19 مجموعة info (القسم 5.2) | 6 أنواع وسائط فقط |
| MAC | `HMAC-SHA256(macKey, iv ‖ ciphertext)[0:10]` | نفسه |

---

## 18. ملاحظات / حدود

### 18.1 النطاق

| البند | ملاحظة |
|------|------|
| المنهج | ساكن فقط (smali، proto مستخرج، `strings` / `nm`، مخرجات Ghidra من أرشيف الأبحاث)؛ لا اعتراض حركة مرور، ولا شيء شُغّل أمام خادم حيّ |
| الأسرار | لا شيء منها مُعاد إنتاجه؛ جذر Noise المثبَّت والمفتاح العام لخادم WASafe يُشار إليهما بخاصية فقط، والقيم المضمَّنة بهويتها (بادئة sha256) |
| البناء | المستهلك `com.whatsapp` 2.27.2.2؛ Business `com.whatsapp.w4b` لم يُفحص لأي بنية هنا |
| التشويش | كل معرّفات الأصناف خاصة بالبناء؛ تُحلّ بالسلسلة أو السلوك |
| مستويات أرشيف الأبحاث | حيث يقول أرشيف الأبحاث `inferred` يقول هذا التقرير `inferred`؛ ملخصات سجلّ أرشيف الأبحاث صُحّحت مقابل تقارير التفاصيل (الأقسام 10، 17) |
| لم يُعَد التحقق منه في هذه الجولة | أجسام الخوارزميات المنقولة من 2.26.36.1 / 2.26.41.6 (تخطيط PKCS1، ترتيب مزج Noise، خطوات رمز الربط، تخطيط سجل syncd، مغلَّف WASafe)؛ الحرفيات المذكورة في 1.3 فقط أُعيد فحصها في 2.27.2.2 |
| غير مغطّى | مقارنة Baileys / whatsmeow وحالة Baileys PR 2690 (خارجي، لم يُفحص) |

### 18.2 غير معروف / غير متحقَّق منه

| # | البند | سبب بقائه مفتوحاً |
|---|------|----------|
| U1 | معرّف ciphersuite لـOPAQUE، تخطيطات KE1 / KE2 / KE3 وسجل التسجيل، متغير AKE، محتويات المغلَّف | آلة الحالة native لم تُفكَّك |
| U2 | أي مكتبة VOPRF يستدعيها OPAQUE (libsignal VOPRF06 مقابل مكتبات ACS) | لم يُتتبَّع موضع استدعاء؛ ربط VOPRF06 مُستنتَج |
| U3 | أي حزمة OPAQUE تخدم تسجيل دخول حيّاً (`libwhatsapp.so` مقابل Vesta / `opaque-ke`) | كلتاهما موجودة |
| U4 | عدد تكرارات PBKDF2 (`100000` مُستنتَج من وسيط Java) | وسيط من المستدعي، وليس ثابتاً في الدالة native |
| U5 | KDF في WAFFLE من السرّ المشترك X25519 إلى مفتاح AES، اشتقاق nonce لـGCM | لم يُستردّ من فكّ التجميع |
| U6 | تدوير المفتاح العام لخادم WASafe، محتوى الإشارات، قيم `WASafeDetectionType`، أسماء الخصائص والملفات (مشفَّرة في حالة السكون) | السلاسل محمية، لا تشغيل فعلي |
| U7 | نص Shortcake، AEAD، مزج سرّ KEM | Rust مُحوَّل إلى نسخ محددة (monomorphized)، يحتاج hook حياً |
| U8 | مستهلك `selectedSuite` في Shortcake ومعنى `XWING` | لم يُعثر على قارئ؛ القراءة مُستنتَجة |
| U9 | تخطيطات مفتاح المكالمة (46 B)، سلاسل `info` في Android، سلاسل SFrame وhop-by-hop | native، غير مفكَّك؛ سلاسل Cobalt غير متحقَّق منها على Android |
| U10 | تخطيط النص المشفَّر لـcrypt15 في APK، إزاحات الترويسة، معالجة `\x01` في الأداة | تخطيط التشفير لم يُقرأ؛ الأداة لم تُشغَّل على ملف حقيقي |
| U11 | اشتقاق `Report Token` (native) وروتين GCM على مستوى البايت | جسم native لم يُقرأ |
| U12 | موضع استدعاء HKDF للوسائط ووسيط الطول في 2.27.2.2؛ مستهلكو `non-e2ee-media-key` وموضع استدعاء العلم **24661** | لم يُعَد تحديد موقعها |
| U13 | هل تستدعي سلسلة ADV الـ`oxidized-curve25519` أم مزوّد Java | موضع الاستدعاء لم يُتتبَّع |
| U14 | حجم المفتاح الحيّ لمفتاح RSA في `#PWD_WA` (2048 مقابل 4096) | ملاحظة أرشيف الأبحاث متناقضة داخلياً؛ لا جلب حيّ |
| U15 | Noise: اشتقاق مفتاح PQ، نص استئناف IK، موضع TLV داخل `ServerHello.payload` في 2.27.2.2 | لم يُعَد التحقق |
| U16 | بنية `Canonical Ent Companion Nonce Encrypt` | وسم فقط |
| U17 | تخطيط كتلة `#PWD_WAFFLE:12` ودورها | سلاسل فقط |
| U18 | الحل البديل لـ`message_secret` في 17.2 وعدم تطابق `thumbnail-image` في 17.3 | مستنتَج من قراءة الأداة، دون اختبار ببيانات ملتقَطة |
