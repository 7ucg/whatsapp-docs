<!-- src-sha1: 84be631690b1d5d376ba94d15d20121977b2014b -->
# WhatsApp Каталог криптографических конструкций — Full RE Report
**Версия:** 2.27.2.2 | **Дата:** 2026-12-31
**Охват:** Каталог криптографических конструкций, описанных в research archive (конверт `#PWD_WA:11`, случаи использования HKDF для message-secret, ключи медиа, транспорт Noise, обёртка link-code и `adv_secret`, подписи ADV, Shortcake, OPAQUE / VOPRF, токены ACS, WAFFLE / WASafe, ключи syncd, ключи звонков, резервная копия crypt15), с входами, параметрами KDF / шифра / MAC, тем, что умеет расшифровывать `Tools/wa-decrypt`, и уровнем доказательности каждой конструкции

---

## 1. Обзор

Этот отчёт — индекс конструкций, а не описание протокола: каждая строка указывает на отчёт с полным анализом и повторяет только примитивы, метки и размеры. Всё получено статическим анализом (smali, извлечение proto, нативные строки, Ghidra / `nm` по поставляемым `.so`); ничего из этого не наблюдалось в живом трафике. Круговые (round-trip) тесты `Tools/wa-decrypt` — локальные детерминированные векторы (уровень `tested` только для локального вектора, никогда против живого сервера).

### 1.1 Конструкции с первого взгляда

| # | Construction | Family | Primitives | Detail report | `wa-decrypt` scheme | Tier |
|---|--------------|--------|------------|---------------|---------------------|------|
| 3 | Конверт пароля `#PWD_WA:11` | wire, account | RSA-PKCS1 wrap of AES-256-GCM key | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 5.3 | `pwd_wa11` (implemented) | `found` |
| 4 | Случаи использования message-secret | wire, E2EE add-ons | HKDF-SHA256 (zero salt) + AES-256-GCM | [WA_MESSAGE_SECRETS.md](./WA_MESSAGE_SECRETS.md) 3, 4 | `message_secret` (implemented, simplified info, see 17.2) | `found` |
| 5 | Ключи медиа | wire, media | HKDF-SHA256 (80 B) + AES-256-CBC + HMAC-SHA256/10 | [WA_MEDIA_UPLOAD.md](./WA_MEDIA_UPLOAD.md) 3 to 5 | `media_enc` (implemented) | `found` |
| 6 | Транспорт Noise | wire, chatd | Noise XX / IK (+ ML-KEM-512 variants), AES-GCM, SHA-256 | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) 4 | none | `found` |
| 7 | Обёртка link-code и `adv_secret` | wire, pairing | PBKDF2-HMAC-SHA256, AES-256-CTR, X25519, HKDF, AES-GCM | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 4.3, 4.4 | none | `found` |
| 8 | Подписи ADV | wire, pairing | Curve25519 signatures (XEdDSA), HMAC-SHA256 | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 5 | none | `found` / `inferred` (wiring) |
| 9 | Shortcake (tethered linking, CRSC v3) | wire, pairing | ML-KEM-768 + X25519 hybrid, HKDF labels, native Rust | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 9.3 | none | `found` (API, labels), `unknown` (transcript) |
| 10 | OPAQUE (WES) | wire, encrypted backup | VOPRF-06, PBKDF2-HMAC-SHA512 KSF, AKE variant unknown | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 6 | `opaque` (stub) | `found` (strings), `unknown` (layout) |
| 11 | Анонимный-credential VOPRF ACS | wire, privacy | additive-blinding VOPRF over Ed25519 / ristretto255, SHA-512, DLEQ | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 6.4 | `acs_token` (device file parse only) | `found` |
| 12 | Токен целостности WAFFLE / WASafe | wire, integrity | X25519-ECIES, AES-GCM (mbedtls), base64 | [WA_CLIENT_INTEGRITY.md](./WA_CLIENT_INTEGRITY.md) 4 | `waffle_token` (stub, frames only) | `found` (envelope), `unknown` (KDF) |
| 13 | Ключи мутаций syncd | wire, app state | HKDF-SHA256 (160 B), AES-256-CBC, HMAC-SHA512 / SHA256, LT-Hash | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) 5, 6 | none | `found` |
| 14 | Ключи звонков | wire, calls | 32 B key under Signal session; HKDF-SHA256 derivations | [WA_CALL_SIGNALING.md](./WA_CALL_SIGNALING.md) 6, 7 | `call_keys` (partial, generic HKDF) | `found` (transport), `inferred` (chains) |
| 15 | Резервная копия crypt15 | device | HKDF + AES-256-GCM (tool), key hierarchy in APK | [WA_LOCAL_STORAGE.md](./WA_LOCAL_STORAGE.md) 7 | `crypt15` (partial) | `inferred` (cipher layout), `found` (prefix, key files) |

Номера в первом столбце — номера разделов этого отчёта. Раздел 2 содержит общие строительные блоки, 16 — инвентарь меток, 17 — подробности по инструментарию, 18 — ограничения.

### 1.2 Что не является конструкцией в этом каталоге

| Item | Where it is covered |
|------|---------------------|
| Парные сессии Signal, sender keys, PQ-апгрейд сессии (`<enc session_type="pq">`, `kyber_prekeys`, `fast_ratchet_sender_keys` в `axolotl.db`) | схема в [WA_LOCAL_STORAGE.md](./WA_LOCAL_STORAGE.md); здесь не разбирается (в research archive нет записи `crypto_schemes`) |
| Транспорт Tigon / DGW | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) 13 |
| Аттестация ключей Keystore ("blacknoise"), Play Integrity | [WA_CLIENT_INTEGRITY.md](./WA_CLIENT_INTEGRITY.md) 2, 3 (подпись, не схема шифрования) |
| Ключ раскрытия отложенного сообщения (`conditionalRevealMessage`) | [WA_MESSAGE_SECRETS.md](./WA_MESSAGE_SECRETS.md) 14: случайный ключ раскрытия, не HKDF от message-secret |
| Private Processing / `libohai.so` | [WA_NATIVE_LIBS.md](./WA_NATIVE_LIBS.md) |

### 1.3 Основа версий

| Construction | Newest version the claims were checked against | How |
|--------------|-----------------------------------------------|-----|
| `#PWD_WA:11` | 2.27.2.2: только литералы и строки шифров; раскладка из 2.26.36.1 / 2.26.41.6 | `rg` по smali 2.27.2.2 (`X/HE6`, `X/H33`, `X/A4l`, `X/ZcH`) |
| Message secret | 2.27.2.2 (повторная проверка research archive, smali + proto) | research archive `Protocols/message-secret-encryption/info.md` |
| Ключи медиа | 2.27.2.2 (строки info, защита по 80 байтам, `non-e2ee-media-key`) | `rg` + research archive |
| Noise | 2.27.2.2 для 12 имён паттернов и размеров TLV; порядок mix из 2.26.41.6 | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) 19 |
| Link code, `adv_secret` | 2.27.2.2: строки меток увидены повторно (`X/RQr`, `X/17f`); шаги из 2.26.41.6 | `rg` |
| ADV | строки 2.27.2.2; алгоритм из нативного кода 2.26.36.1 | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 5.2a |
| Shortcake | 2.27.2.2 (константы, метки `X/ZBi`, имена crate) | `rg` + research archive |
| OPAQUE / VOPRF | строки 2.27.2.2; адреса функций 2.26.41.6 | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 6.1 |
| WASafe | 2.27.2.2 (`libwasafe.so` 21,608 B, `libwasafedeps.so` без изменений) | дельта native-libs в research archive |
| syncd | метки 2.27.2.2 (`X/QRv`, `KmpSyncdIncomingAntiTamperingValidator`) | `rg` |
| crypt15 | 2.27.2.2: только литерал метки | `rg` (`X/1PF`) |

Обфусцированные id классов меняются с каждой сборкой; каждый приведённый ниже id указан вместе с версией.

---

## 2. Общие строительные блоки

| Block | Parameters | Where used | Tier |
|-------|------------|------------|------|
| HKDF-SHA256, помощник приложения | extract = `HMAC-SHA256(salt, ikm)`; expand = цикл RFC 5869 с однобайтовым счётчиком; salt — **32 нулевых байта**, если не указано иное; `info` — сырые байты | message secret, media, syncd, Noise (`mixKey`), pairing, ключи звонков | `found` |
| Класс-помощник HKDF | `AbstractC38961i0.A00` (2.26.41.6); `1l8.A00` (2.27.2.2, `EQf.A02` вызывает его с длиной 32) | | `found` |
| AES-GCM | нативный JNI (`WCIAPIGcmAesCreateEncryptedCiphertext`, `...DecryptedPlaintext`, аргумент длины тега `0x10`) для message secrets; в стиле BouncyCastle (`C39061iT`) в Noise; `AES/GCM/NoPadding` в `X/H33` для `#PWD_WA` | 12-байтовый IV, 16-байтовый тег дописывается к шифртексту | `found` |
| Curve25519 | провайдер `org.whispersystems.curve25519`, выбираемый во время выполнения (`C38851hm.A00("best")`): `calculateSignature`, `verifySignature`, `calculateAgreement`; второй нативный стек `oxidized-curve25519` (Rust, `curve25519-dalek 4.1.3`) | Noise DH, подписи ADV, link code | `found` |
| SHA-512 / PBKDF2 | mbedTLS (`mbedtls_pkcs5_pbkdf2_hmac`, md type `0xb`) в OPAQUE; libsodium `crypto_hash_sha512` в библиотеках ACS | OPAQUE, ACS | `found` (форма вызова), `inferred` (md type = SHA-512) |
| RSA | `RSA/ECB/PKCS1Padding` и `RSA/ECB/OAEPWithSHA-256AndMGF1Padding` (оба в `X/H33`, 2.27.2.2) | `#PWD_WA` | `found` |

---

## 3. Конверт пароля `#PWD_WA:11`

### 3.1 Параметры (`found`, 2.26.36.1 `C5ZX.A02` / 2.26.41.6 `HOZ.A02`; литерал `#PWD_WA:11:` в `X/HE6`, 2.27.2.2)

| Item | Value |
|------|-------|
| Получение ключа с сервера | `WaPasswordEncryptionKeyQuery`, doc_id **27318258844468227** (2.26.36.1, схема `whatsapp-android-www`), возвращает `wa_password_encryption_key { public_key, key_id }`; ключ RSA в PEM X.509 SPKI |
| `epoch` | секунды, из помощника часов приложения (`AbstractC81703e8.A09` = мс / 1000 в 2.26.36.1); поправка на серверное время предполагается |
| Ключ AES | 32 случайных байта (`KeyGenerator` 256) |
| IV | 12 случайных байт |
| AEAD | `AES/GCM/NoPadding`, **без AAD** на этом пути; выход делится на `ct` и 16-байтовый `tag` |
| Обёртка ключа | `RSA/ECB/PKCS1Padding(serverPublicKey, aesKey)`; длина обёрнутого значения = длина модуля (256 B для 2048 бит) |
| `key_id` | 1 байт, должен быть от 1 до 255 |
| Кодировка | флаги Base64 `URL_SAFE`, `NO_WRAP`, `NO_PADDING` (флаг 11) |

### 3.2 Раскладка blob

| Offset | Size | Field |
|--------|------|-------|
| 0 | 1 | байт версии `0x01` |
| 1 | 1 | `key_id` |
| 2 | 12 | IV |
| 14 | 2 | `len(wrapped)`, uint16 little-endian |
| 16 | `len` | AES-ключ, обёрнутый RSA |
| 16 + `len` | 16 | тег GCM |
| 32 + `len` | n | шифртекст |

Строковая форма: `#PWD_WA:11:<epoch>:<base64url-no-pad(blob)>`. `11` — версия формата; байт версии внутри — `0x01`.

### 3.3 Варианты и потребители

| Variant | Parameters | Tier |
|---------|------------|------|
| PKCS1 (`A02`, через `A08`) | раскладка выше, используется для пароля | `found` |
| OAEP (`A03` / `A06` в `HOZ`, 2.26.41.6) | RSA-OAEP-SHA-256-MGF1, фиксированный нулевой IV GCM, AAD обязателен, примечание 2.26.36.1 говорит, что ключ RSA >= 4096 бит проверяется только здесь | `found` |
| `A07` | обратная к `A03`: распаковка RSA-OAEP + расшифровка AES-GCM | `found` |
| `#PWD_WAFFLE:12:<ts>:...` | строки в `X/A4l`, `X/ZcH` (2.27.2.2); "blob пароля, привязанный к WAFFLE" — предположение, семантика не декомпилирована | `found` (строка), `inferred` (роль) |

| Consumer | Notes | Tier |
|----------|-------|------|
| Второй фактор при регистрации | отправляется как `security_code` (`/v2/security`); сервер ориентируется по префиксу `#PWD_WA:`; управляется AB-prop 26215 (2.26.36.1) | `found` |
| Canonical create / change (`XfbWaCreatePasswordMutation`, `XfbWaChangePasswordMutation`) | переменная `encrypted_password`; `device_id` = Base64(SHA-256(ANDROID_ID)) | `found` |
| Восстановление `exchangeNonce` | перед обёрткой полезная нагрузка — JSON `{version:1,timestamp,password}` | `found` |

Инструментарий: `pwd_wa11` строит (`--encrypt`) и разбирает строку; для расшифровки нужен **закрытый** RSA-ключ сервера, поэтому открываются только blob, собранные самим инструментом. Круговые тесты PKCS1 и OAEP покрыты `test_pwd_wa11_roundtrip_pkcs1_and_oaep` (локальный вектор). Входы, которые должен передать вызывающий: `rsa_public_key` + `key_id` (шифрование), `rsa_private_key` (расшифровка).

Расхождение (не разрешено): примечание research archive для 2.26.36.1 говорит, что ключ 4096-битный, и при этом показывает обёрнутые ключи по 256 байт "для живого 2048-битного ключа"; 256 B соответствует 2048-битному модулю. Размер живого ключа — `unknown`. Путь PKCS1 не проверяет размер модуля (2.26.41.6 `HOZ.A06` — единственная проверка размера).

---

## 4. Случаи использования HKDF для message-secret

### 4.1 Вывод ключа (`found`, 2.26.35.8; структура повторно подтверждена в 2.27.2.2 в `EQf.A02`)

```
info = UTF8(originalMessageId) ‖ UTF8(originalMessageSender.raw) ‖ UTF8(modifier.raw) ‖ UTF8(useCase)
prk  = HMAC-SHA256(key = 32 x 0x00, data = messageSecret)
key  = HMAC-SHA256(key = prk, data = info ‖ 0x01)        // HKDF-SHA256, L = 32, one block
```

Между четырьмя компонентами нет разделителей. JID — в пользовательской форме (без устройства); убирает ли помощник устройства, решают вызывающие (в 2.27.2.2 не перепроверялось). Отправитель и модификатор могут быть JID с номером телефона или LID; получатели без сопоставления могут попробовать оба варианта и позволить аутентификации GCM решить.

### 4.2 Параметры

| Item | Value | Tier |
|------|-------|------|
| Секрет | 32 байта (иначе `invalid message_secret secretSize`, `EPi.A01`, 2.27.2.2) | `found` |
| IV | 12 байт (`invalid encIv ivSize`) | `found` |
| Тег | 16 байт дописывается (аргумент длины тега `0x10` для `JniBridge.WCIAPIGcmAesCreateDecryptedPlaintext`) | `found` |
| Шифр | AES-256-GCM, нативный; побайтовая нативная процедура не читалась | `found` (вызов), `unknown` (тело native) |
| Выход | `(encIv, encPayload, targetMessageKey)` | `found` |

### 4.3 Случаи использования

| Use-case string | Carrier (field in `Message`) | AAD | Gate | Tier |
|-----------------|------------------------------|-----|------|------|
| `Enc Reaction` | `encReactionMessage` **56** | пусто | | `found` |
| `Poll Vote` | `pollUpdateMessage` **50** | `targetId ‖ 0x00 ‖ modifier.raw` | | `found` |
| `Event Response` | `encEventResponseMessage` **76** | `targetId ‖ 0x00 ‖ modifier.raw` | | `found` |
| `Enc Comment` | `encCommentMessage` **71** | пусто | | `found` |
| `Event Edit` | `secretEncryptedMessage` **82**, тип **1** | пусто | | `found` |
| `Message Edit` | `secretEncryptedMessage`, тип **2** | пусто | флаг A/B **17811** (`0x4593`, `EoZ`) | `found` |
| `Poll Edit` | `secretEncryptedMessage`, тип **4** | пусто | kill-switch приёма, флаг **24886** (`0x6136`) | `found` |
| `Poll Add Option` | `secretEncryptedMessage`, тип **5** | пусто | kill-switch приёма, флаг **25758** (`0x649e`) | `found` |
| `Bot Message` (WASA) | путь бота | `keyId ‖ 0x00 ‖ modifier.raw` (привязка stanza-id) | | `found` |
| `Report Token` | токен жалобы, `WCMMessageSecretAPIUsecaseCreateDerived(..., 5)` | нативный | | литерал `found` только в нативной `libwhatsapp.so`; роль `inferred` |

Поля `secretEncryptedMessage`: `targetMessageKey` **1**, `encPayload` **2**, `encIv` **3**, `secretEncType` **4**; значения типа 3 не существует (enum `Ddk` в 2.27.2.2 отображает 0, 1, 2, 4, 5). Вложенный `secretEncryptedMessage` отклоняется, а получившийся ключ сообщения должен совпадать с внешним ключом (2.27.2.2 `EoZ`).

### 4.4 Двухэтапный вывод WASA (бот) (`found`, 2.27.2.2 ветка WASA в `EQf.A02`)

```
k1  = HKDF-SHA256(secret, salt = 32 x 0x00, info = "Bot Message", L = 32)
key = HKDF-SHA256(k1,     salt = 32 x 0x00, info = id ‖ jidA.raw ‖ jidB.raw, L = 32)
```

`jidB` должен быть пользовательским JID (`WASA info jid must be a UserJid (hatch_jid)`). Нативный аналог `WcmBotMessageSecretAPICreateWithMessageSecret` (роль предполагается).

### 4.5 Классы (2.27.2.2, меняются с каждой сборкой)

| Role | 2.26.41.6 | 2.27.2.2 |
|------|-----------|----------|
| Вывод ключа, включая WASA | `AbstractC33322EfC.A02` | `EQf` |
| Помощник расшифровки / выбор AAD | `C33285Eeb.A04` | `EPi` |
| Путь шифрования | `C33285Eeb.A03` | `FB2` |
| Правки (`secretEncryptedMessage`) | `F3Y` | `EoZ` |
| enum `SecretEncType` | `E2Q` | `Ddk` |

Инструментарий: `message_secret` (о пределе строки info см. 17.2). Вызывающий передаёт 32-байтовый `message_secret` (из `MessageContextInfo` исходного сообщения), IV и компоненты info; инструмент никогда не извлекает секреты.

---

## 5. Ключи медиа

### 5.1 Вывод ключа (`found`, 2.26.41.6; `X/H2g.A01` в 2.27.2.2 по-прежнему проверяет длину `0x50` и нарезает 16 / 32 / 32)

```
mediaKey   = 32 random bytes (SecureRandom)
okm        = HKDF-SHA256(ikm = mediaKey, salt = 32 x 0x00, info = MmsType.info, L = 80)
iv         = okm[0:16]     cipherKey = okm[16:48]     macKey = okm[48:80]
ciphertext = AES-256-CBC/PKCS5(cipherKey, iv, plaintext)
mac        = HMAC-SHA256(macKey, iv ‖ ciphertext)[0:10]
file       = ciphertext ‖ mac                       // length = floor(n/16)*16 + 16 + 10
fileSha256 = SHA-256(plaintext)      fileEncSha256 = SHA-256(ciphertext ‖ mac)
```

Окно повторного использования ключа: `172800000 ms + nextInt(86400000)` (от 2 до 3 суток). Расшифровка диапазона: если начало диапазона не 0, первые 16 прочитанных байт — это IV; внутренние чанки `AES/CBC/NoPadding`, последний чанк PKCS#5 (предполагается по выбору шифра).

### 5.2 Строки HKDF info (`found`, `MmsType`; таблица 2.27.2.2 в `X/0m9`, 15 контекстов `WhatsApp ... Keys` плюс `Group History`)

| Info | Used for |
|------|----------|
| `WhatsApp Image Keys` | изображение, стикер, изображение канала, обложка business, kyc-id |
| `WhatsApp Video Keys` | video, ptv, gif |
| `WhatsApp Audio Keys` | audio, ptt |
| `WhatsApp Document Keys` | document, `db`, `maiba-file` |
| `WhatsApp Image Thumbnail Keys` / `Video Thumbnail Keys` / `Document Thumbnail Keys` / `Link Thumbnail Keys` | превью по видам |
| `WhatsApp Chat Wallpaper Keys` | `chat-wallpaper-image` |
| `WhatsApp App State Keys` | `md-app-state` (внешние blob syncd) |
| `WhatsApp History Keys` | `md-msg-hist` |
| `Group History` | `group-history` (единственная запись не вида `WhatsApp <X> Keys`) |
| `WhatsApp Sticker Pack Keys` / `Sticker Pack Thumbnail Keys` | наборы стикеров |
| `WhatsApp Payment Background Keys`, `WhatsApp Music Artwork Keys` | фон платежа, обложка музыки |
| `waffle_hkdf_info`, `PAYMENT_DOC_UPLOAD`, `ads-image` / `ads-video` | медиа WAFFLE, платёжный документ, реклама (литеральные строки info как хранятся) |

### 5.3 Ключ медиа без E2EE (`found`, `X/Gs1`, 2.27.2.2)

```
nonE2eeKey = HKDF(e2eeKey, salt = 32 x 0x00, info = "non-e2ee-media-key", L = 32)
```

`ContextInfo.mediaDomainInfo` поле **74**: `mediaKeyDomain` **1** (0 unknown, 1 E2EE, 2 NON_E2EE), `e2eeMediaKey` **2**. Проверка управляется флагом **24661** (место вызова в 2.27.2.2 не найдено: unknown). Какие продукты используют домен NON_E2EE: unknown.

Инструментарий: `media_enc` расшифровывает скачанный `.enc` по `media_key` и `media_type` (о двух отличиях от приложения см. 17.3).

---

## 6. Транспорт Noise

### 6.1 Параметры (`found`, 2.26.41.6; 12 строк паттернов увидены повторно в `X/1l2`, 2.27.2.2)

| Item | Value |
|------|-------|
| Пролог | `WA 06 03` хешируется в состояние после имени паттерна |
| Имена, классические | `Noise_XX_25519_AESGCM_SHA256`, `Noise_IK_25519_AESGCM_SHA256`, `Noise_XXfallback_25519_AESGCM_SHA256` (дополняются NUL до 32 байт; более длинные имена хешируются SHA-256) |
| Имена, PQ | `Noise_XXkem_`, `Noise_XXkem-FS_`, `Noise_XXkemEph_` + `25519_MLKEM512_AESGCM_SHA256`; `Noise_IKkem+`, `Noise_IKkem-FS+`, `Noise_IKkem2+` + `X25519+MLKEM512+AESGCM256+SHA256`; соответствующие формы `...fallback_` |
| Хеш | SHA-256, `mixHash(d): h = SHA256(h ‖ d)` |
| `mixKey(dh)` | `okm = HKDF-SHA256(salt = ck, ikm = dh, info = none, 64)`; `ck = okm[0:32]`, `k = okm[32:64]`, `n = 0` |
| AEAD | AES-256-GCM, 12-байтовый IV = `00000000 ‖ n (big-endian 8 B)`, AAD = `h`, 128-битный тег |
| `split()` | `okm = HKDF-SHA256(salt = ck, ikm = empty, info = none, 64)`; `sendKey = okm[0:32]`, `recvKey = okm[32:64]` |
| DH | Curve25519 `calculateAgreement` |
| KEM | ML-KEM-512 (`MLKEM512`); TLV открытого PQ-ключа сервера тип `0x02`, длина 800; тип заголовка TLV `0x01`; TLV шифртекста FS тип `0x04`, длина 768 (строки по-прежнему присутствуют в `X/1jx`, `X/1kk`, 2.27.2.2) |
| Политика PQ | флаг **20161** (режим NONE / ENABLE / ENFORCE), флаг **34536** (вариант `IKKEM`, `IKKEM_FS`, `XXKEM_EPH_IKKEM2`, `XXKEM_EPH_ONLY`) |
| Цепочка сертификатов | `NoiseCertificate` leaf и intermediate, издатель `WhatsAppLongTerm1`, закреплённый корневой ключ; окно действия не читалось (2.27.2.2: читаются только `serial`, `issuerSerial`, `key`) |

### 6.2 Последовательность XX

| # | Direction | State operations |
|---|-----------|------------------|
| 1 | C to S: ClientHello (ephemeral) | `mixHash(e_c)` |
| 2 | S to C: ServerHello (ephemeral, static, payload) | `mixHash(e_s)`, `mixKey(DH(e_c, e_s))`, decrypt static, `mixKey(DH(e_c, s_s))`, decrypt cert chain |
| 3 | local | ключ leaf должен совпадать с `s_s` |
| 4 | C to S: ClientFinish (static, payload) | encrypt `s_c`, `mixKey(DH(s_c, e_s))`, encrypt ClientPayload |
| 5 | local | `split()`, оба счётчика 0 |

Шаги PQ: шифртекст инкапсуляции проходит через `mixHash`, общий секрет — через `mixKey` (структура found, размещение TLV на проводе не декодировано). `static_pq_key` (base64) в `<success>` читается только для варианта `IKKEM_FS`. Транскрипты возобновления (IK) и fallback предполагаются по стандартному модификатору fallback в Noise.

Инструментарий: нет. Пассивный захват нельзя расшифровать с помощью реестра; сессионные ключи существуют только внутри рукопожатия.

---

## 7. Обёртка link-code и `adv_secret`

### 7.1 Link code и обёртка (`found`, 2.26.41.6 `K1T`; строки меток в `X/RQr`, `X/17f`, 2.27.2.2)

| Step | Parameters |
|------|------------|
| Код | 5 случайных байт, закодированных как 8 символов по 5 бит, алфавит `123456789ABCDEFGHJKLMNPQRSTVWXYZ` (32 символа) |
| Код в ключ | PBKDF2-HMAC-SHA256, **131072** итерации, 256-битный выход, пароль = символы кода, salt = первые 32 байта обёрнутого blob |
| Обёрнутый эфемерный ключ | `[salt 32 ‖ IV 16 ‖ AES-256-CTR ciphertext]`, открытый текст = 32-байтовый публичный ключ X25519, минимальная длина 48 |
| Ответ primary | собственный эфемерный ключ X25519, обёрнутый так же (новые salt и IV, тот же код) |

### 7.2 Пакет ключей и `adv_secret` (`found`, `KYB` case 0 / `K1T.A03`, 2.26.41.6)

| Step | Parameters |
|------|------------|
| `eph` | `X25519(primary ephemeral priv, companion ephemeral pub)` |
| Пакет | `[salt 32 ‖ nonce 12 ‖ AES-256-GCM ciphertext+tag]`, минимум 44 байта |
| Ключ пакета | `HKDF-SHA256(salt = bundle salt, ikm = eph, info = "link_code_pairing_key_bundle_encryption_key", L = 32)` |
| Открытый текст пакета | `companion identity pub (32) ‖ primary identity pub (32) ‖ random (32)` |
| `adv_secret` | `HKDF-SHA256(salt = 32 x 0x00, ikm = eph ‖ X25519(primary identity priv, companion identity pub) ‖ random, info = "adv_secret", L = 32)` |
| Ключ передачи (handoff) | `HKDF(adv_secret, info = "shortcake-passkey-handoff-v1")`, 32 B, хранится в `PairingHandoffKeyHolder`; используется как ключ HMAC для `pairing_handoff_proof` (`X/Qn0`, 2.27.2.2) |

Путь QR передаёт `adv_secret` как поле QR **4** в base64 (генерируется companion; см. [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 3). Это ключ HMAC обёртки ADV (`ADVSignedDeviceIdentityHMAC`, `HmacSHA256`; found); hosted-аккаунты добавляют префикс `06 05` перед данными MAC.

Отдельная метка `Canonical Ent Companion Nonce Encrypt` (`QzP`, 2.27.2.2) присутствует для регистрации companion канонического пользователя; её конструкция не прослежена (unknown).

Инструментарий: нет.

---

## 8. Подписи ADV

### 8.1 Префиксы (`found`, 2.26.41.6 `AbstractC051108f`)

| Prefix | Signs | Signer |
|--------|-------|--------|
| `06 00` | подпись аккаунта: `prefix ‖ details ‖ companion identity pub` | primary identity key |
| `06 05` | подпись hosted-аккаунта; также добавляется перед данными hosted HMAC | primary identity key / adv secret |
| `06 01` | подпись устройства: `prefix ‖ details ‖ companion identity pub ‖ accountSignatureKey` | companion identity key |
| `06 06` | подпись hosted-устройства | companion identity key |
| `06 02` | `ADVSignedKeyIndexList`: `prefix ‖ details` | primary identity key |
| `06 07` | аттестация non-E2EE ("hybrid") (`AeaUtils`) | primary identity key |

Ключи: 32 байта с байтом типа `5`; подписи 64 байта; HMAC `HmacSHA256`. Сообщения proto: `ADVDeviceIdentity` (`rawId` 1, `timestamp` 2, `keyIndex` 3, `accountType` 4, `deviceType` 5), `ADVSignedDeviceIdentity` (`details` 1, `accountSignatureKey` 2, `accountSignature` 3, `deviceSignature` 4), `ADVSignedDeviceIdentityHMAC` (`details` 1, `hmac` 2, `accountType` 3), `ADVKeyIndexList`, `ADVSignedKeyIndexList`. Типы аккаунтов: E2EE 0, HOSTED 1, NON_E2EE 2.

### 8.2 Алгоритм

| Claim | Evidence | Tier |
|-------|----------|------|
| Подписывающая сторона на Java — провайдер Signal curve25519 (`calculateSignature(random 64 B, priv, msg)`) | `C38851hm.A00("best")` | `found` |
| Нативный `oxidized-curve25519` реализует XEdDSA (`src/xeddsa.rs`), VRF (`vrf.rs`), Elligator2 (`elligator.rs`) поверх `curve25519-dalek 4.1.3` | строки путей исходников Rust, `libwhatsapp.so` 2.26.36.1; перенесено в `librust.so` / `libwhatsappmerged.so` к 2.26.49.6; `librust.so` 2.27.2.2 содержит `liboxidized_curve25519_jni.so` и `VEdDSA_25519_SHA512_Elligator2` | `found` |
| Цепочка ADV именно вызывает `oxidized-curve25519` | место вызова не прослежено | `inferred` |
| Правило временной метки: `ts = max(srv if abs(srv - now) <= 86400 else now, last + 1)`, монотонна для аккаунта | `C24270w6.A00` | `found` |

Порядок проверки на проводе: известен ключ primary, разбирается ключ companion, подпись аккаунта, подпись устройства, подпись списка индексов ключей и согласованность временной метки ([WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 5.5). Инструментарий: нет.

---

## 9. Shortcake (tethered linking, CRSC v3)

| Item | Value | Tier |
|------|-------|------|
| KEM | ML-KEM-768: открытый ключ 1184 B (`0x4a0`), шифртекст 1088 B (`0x440`), общий секрет 32 B; константы `ShortcakeJni` `PRIVATE_KEY_SIZE = 0x40`, `SAS_SIZE = 0x20`, `SESSION_KEY_SIZE = 0x20`, `MESSAGE_TWO_SIZE = 0x482`, `RESPONDER_STATE_SIZE = 0x985` (2.27.2.2) | `found` |
| Hybrid | `hnEpoch1EphPub` (классический эфемерный) рядом с `hnMlkemPub` (ML-KEM-768) в конверте bootstrap: классический ECDH плюс PQ KEM | `found` (поля), `inferred` (комбинация) |
| Suite | `CompanionEphemeralIdentity.offeredSuite` **4**, enum `XWING = 1`; primary записывает `XWING` в `selectedSuite` **3**; смысл "гибридный KEM X-Wing" предполагается (2.27.2.2) | `found` (поле), `inferred` (смысл) |
| Сообщения PQ в CRSC v3 | `shortcakeMessage1` с проверкой размера `0x4e2` (1250 B); `shortcakeMessage2` `0x482` (1154 B); нативные методы `ShortcakePqJni` `nativeInitiatorStart/Finish`, `nativeResponderStart/Finish`, `nativeCheckMessageOne/Two`, `nativeFree`; статус `OK 0`, -1 decode, -2 length, -3 empty AAD, -4 start, -5 commitment mismatch, -6 handle, -7 finish | `found` |
| Нативный crate | 2.26.36.1: `libwhatsapp.so` с liboqs ML-KEM через libsignal `KEMPublicKey.encapsulateNative`; 2.26.49.6: `librust.so` crate `shortcake-tethered-jni`, `shortcake 0.1.0-pre.4`, `ml-kem 0.3.4` (чистый Rust, без `OQS_`); 2.27.2.2: crate `shortcake-jni`, `libshortcake_jni.so`, `shortcake 0.1.0-pre.5` | `found` (строки) |
| Метки контекста HKDF (`X/ZBi`, 2.27.2.2; все семь найдены повторно) | `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_V1`, `WA_TETHERED_EPOCH1_HN_KEY_POP_V1`, `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_HASH_V1`, `WA_TETHERED_EPOCH1_PRIMARY_FINISH_V1`, `WA_TETHERED_EPOCH1_WA_KEY_POP_V1`, `WA_TETHERED_EPOCH1_HYBRID_KX_V1`, `WA_TETHERED_LINK_IDENTITY_CONTEXT_V1` | `found` |
| Транскрипт рукопожатия, AEAD, как смешивается секрет KEM | код на Rust, не транскрибирован | `unknown` |
| Ротация эпох / миграция ("shadow"-записи) | строки `Migration epoch mismatch`, `Migration shadow serial mismatch`, `Invalid migration frame version`; роль предполагается | `found` (строки), `inferred` (роль) |

Путь KEM PQXDH в libsignal по-прежнему использует liboqs (2.26.49.6 и позже); отказался от него только Shortcake. Инструментарий: нет (нужен живой хук `nativeResponderStart/Finish`, чтобы захватить байтовый транскрипт).

---

## 10. OPAQUE (WES) и теги VOPRF-06

### 10.1 Что присутствует

| Item | Value | Tier |
|------|-------|------|
| Конечный автомат | `WESOpaqueClientRegistration{Start,Finish}Result`, `...State`, `WESOpaqueClientLogin{Start,Finish}Result`, `...State` в `libwhatsapp.so` (повторно подтверждено в 2.27.2.2) | `found` |
| Теги OPRF | `VOPRF06-HashToGroup-`, `VOPRF06-Finalize-`: draft-irtf-cfrg-voprf-06; id ciphersuite, добавляемый во время выполнения, не захвачен | `found` (теги), `unknown` (id suite) |
| Хеш | SHA-512 (init / update / finish mbedTLS в функциях hash-to-group и finalize) | `found` |
| KSF | `mbedtls_pkcs5_pbkdf2_hmac`: пароль = 64-байтовый выход OPRF, salt = ASCII `OPAQUE_PBKDF2_SALT` (18 байт), длина вывода 64, md type `0xb` (SHA-512 в нумерации mbedTLS 3.6, предполагается), число итераций — аргумент вызывающего | `found` (форма), `inferred` (хеш) |
| Пост-KSF | `mbedtls_hkdf_extract` + три `mbedtls_hkdf_expand` (md type `0xb`) | `found` |
| Второй стек | `com/facebook/vesta/VestaClient` к `libvesta_client_jni.so`, вендорный `opaque-ke` в `librust.so` | `found`; какой стек обслуживает живой логин — `unknown` |

### 10.2 Кто его вызывает

| Question | Finding | Tier |
|----------|---------|------|
| Использует ли пароль аккаунта OPAQUE? | Нет: путь пароля строит `#PWD_WA:11` (раздел 3); у `SetPasswordMutation` / `CheckPasswordMutation` нет места вызова | `found` (отсутствие в прочитанных путях) |
| Java-вызывающий нативного конечного автомата | протокол зашифрованного бэкапа (префикс логов `encb/`): `EncBackupViewModel`, IQ `sendInitRegIq`, `sendBeginRegIq`, `sendFinishRegIq`, `sendInitLoginIq`, `sendDeleteAccountIq`; нативные вызовы finish принимают `100000` | `found` (Java), `inferred` (привязка к `WESOpaque*`, `100000` = итерации PBKDF2) |
| Ответ begin-login | проверка Ed25519 для `l2` с `l2_sig` и `ed_pub`; поля `count`, `backoff`, `max_attempts` | `found` |
| Какую библиотеку VOPRF вызывает OPAQUE | libsignal `NativeVOPRFExtension` (теги VOPRF06) или Meta ACS `libvoprf-*.so`: не прослежено | `inferred` (VOPRF06) |
| Раскладки KE1 / KE2 / KE3 и записи регистрации, вариант AKE, содержимое конверта, export-key / MAC | не декомпилировано | `unknown` |

Инструментарий: `opaque` — заглушка; операций вне устройства нет. Поправка, перенесённая из research archive: резюме реестра "additive-blinding VOPRF-06 over 25519" смешивает две библиотеки; аддитивное ослепление находится в библиотеках ACS (раздел 11), теги OPAQUE — в `libwhatsapp.so`.

---

## 11. Анонимный-credential VOPRF ACS

| Item | Value | Tier |
|------|-------|------|
| Библиотеки | `libvoprf-ed25519.so`, `libvoprf-ristretto.so`, экспорты моста JNI `initVoprfBuffer`, `blind`, `unblind`, `unblindBatched`, `computeSharedSecret`, `verifyEd25519`; побайтово идентичны в 2.27.2.2 и 2.26.49.6, кроме заметки build-id | `found` |
| `blind(msg)` (Ed25519) | `r = scalar_random`; `blinded = from_uniform(SHA512(msg)) + r*G` (аддитивное, не мультипликативное по RFC 9497) | `found` |
| `blind(msg)` (ristretto) | `blinded = ristretto255_from_hash(SHA-512(msg)) + r*B`; контекст `"OPRFV1-" 0x01 "-ristretto255-SHA512"` (2.26.49.6) | `found` |
| Unblind / общий секрет | unblind `Z - bf*Y`; `computeSharedSecret = SHA-512(message ‖ unblindedSignature)` в предоставленный вызывающим 64-байтовый буфер (2.26.49.6) | `found` |
| DLEQ | вызов одиночного доказательства `SHA-512(G ‖ Y ‖ M ‖ Z ‖ t2 ‖ t3)`; контекст пакетного режима `"OPRFV1-" 0x01 "-ed25519-SHA512"`; `verify` = `crypto_sign_verify_detached` | `found` |
| Java-потребители | код `ACSToken/` в `X/Z7B`, `X/ZlY`, `X/ZmM` (2.27.2.2) через `com.whatsapp.infra.acs.VoprfEd25519`; libsignal `NativeVOPRFExtension` (`libcurve25519.so`) выполняет blind / unblind; у обёрток `com.facebook.privacy.acs.Voprf*` вызывающего в WhatsApp нет | `found` |
| Операции | `WaAcsGetConfig` doc_id **27388182297440754**, `WaAcsIssueCredentials` doc_id **26645395115100537** (только в assets; транспорт не прослежен) | `found` (id), `unknown` (использование) |
| Состояние на устройстве | `shared_prefs/acs_token_WA_*.xml`: значения base64 `original_token_string`, `shared_secret_string` | `found` |

Инструментарий: `acs_token` разбирает XML на устройстве в длины и hex (без расшифровки: значения в покое хранятся в base64 и не зашифрованы дополнительно); покрыт `test_acs_token_parse_real_device`. Схема не затрагивает VOPRF.

---

## 12. Токен целостности WAFFLE / WASafe

### 12.1 Конверт (`found`, декомпиляция `libwasafedeps.so` 2.26.36.1; библиотека без изменений в 2.27.2.2)

| Step | Operation |
|------|-----------|
| 1 | `mbedtls_ctr_drbg_random(..., 0x20)`: 32 случайных байта, зажатые по Curve25519 (clamped), эфемерный закрытый скаляр X25519 |
| 2 | эфемерный открытый ключ = скаляр * базовая точка |
| 3 | X25519 ECDH с открытым ключом сервера (`WASafeDepsCryptoInputSetServerPublicKey`); скаляр обнуляется |
| 4 | `mbedtls_gcm_setkey` / `crypt_and_tag` над данными сигналов (вход ограничен `< 0x2801` = 10241 B) под ключом, выведенным из общего секрета |
| 5 | выход `ephemeral_pub ‖ AES-GCM ciphertext+tag`, base64: значение, которое возвращает `WASafeSignalsGetBase64EncodedData` |

Жизненный цикл: `WASafeSignalsCreate`, `Configure(detectionType)`, `Prepare`, `GetBase64EncodedData`, `Release`; `libwhatsapp.so` разрешает `libwasafe.so` через `dlsym` и оборачивает её как `WAIntegrityPrepareSafeSignals(WASafeDetectionType)`.

### 12.2 По версиям

| Item | 2.26.36.1 / 2.26.41.6 | 2.27.2.2 | Tier |
|------|----------------------|----------|------|
| `libwasafe.so` `Prepare` | заглушка, сохраняет `0x1092` | функция 0x444 байт, аргумент-битовая маска, 14 декодированных строк, 10 проверок (сравнения системных свойств `0x564d01` до `0x564d07`, три зонда `stat()` `0x564d08` до `0x564d0a`); старшая половина `0x564d` = ASCII "VM", читается как маркеры эмулятора | `found` (структура), `inferred` (смысл) |
| Размер `libwasafe.so` | 12,960 B (2.26.49.6) | 21,608 B | `found` |
| `libwasafedeps.so` | | 15,384 B, тот же sha256, что в 2.26.49.6 | `found` |
| Открытый ключ сервера | 32-байтовая константа | побайтово идентичен (префикс sha256 `eb99a0d5`), смещение в файле `0xe4b` | `found` |
| KDF от общего секрета к ключу AES, вывод nonce GCM | | | `unknown` |
| Содержимое сигналов, значения `WASafeDetectionType`, имена свойств и пути (зашифрованы в покое) | | | `unknown` |

Константа build id, видимая из Java (`jnidispatchI(5)`, атрибут WAM 15611), — это build id приложения (`0x441bd5d0` в 2.27.2.2), а не значение WASafe (found).

Инструментарий: `waffle_token` только размечает blob в base64 (общая длина, первые 32 байта — предполагаемый эфемерный открытый ключ, длина остатка); без закрытого ключа сервера (хранится на стороне сервера, не в клиенте) и KDF расшифровать нельзя.

---

## 13. Ключи syncd (состояние приложения)

| Item | Value | Tier |
|------|-------|------|
| Ключи мутаций | `HKDF-SHA256(ikm = syncKey(32), salt = 32 x 0x00, info = "WhatsApp Mutation Keys", L = 160)` (метка в `X/QRv`, 2.27.2.2) | `found` |
| Разбиение | 0-31 ключ индекса (HMAC-SHA256); 32-63 ключ значения (AES-256-CBC); 64-95 ключ MAC значения (HMAC-SHA512); 96-127 ключ MAC снимка; 128-159 ключ MAC патча | `found` |
| Запись | `iv(16) ‖ AES-CBC ciphertext ‖ valueMac(32)`; `valueMac = HMAC-SHA512(valueMacKey, op ‖ keyId(6) ‖ iv ‖ ct ‖ len8)[0:32]` (`op` 0x01 SET, 0x02 REMOVE); `indexMac = HMAC-SHA256(indexKey, UTF8(index))` | `found` |
| LT-Hash | 128 байт = 64 little-endian дорожки u16; `expanded = HKDF-SHA256(ikm = valueMac, salt = 32 x 0x00, info = "WhatsApp Patch Integrity", L = 128)`; дорожки складываются или вычитаются по модулю 2^16 | `found` |
| MAC | `snapshotMac = HMAC-SHA256(snapshotKey, ltHash ‖ version8 ‖ collection)`; `patchMac = HMAC-SHA256(patchKey, snapshotMac ‖ valueMacs ‖ version8 ‖ collection)` | `found` |
| Внешние blob | ключ в стиле медиа с info `WhatsApp App State Keys` (раздел 5.2) | `found` |
| Ключ синхронизации | случайный, не выводится из ключей Signal; распространяется сообщениями app-state key share | `found` |

Инструментарий: в `wa-decrypt` нет. Подробности: [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) 5, 6.

---

## 14. Ключи звонков

| Item | Value | Tier |
|------|-------|------|
| Ключ звонка | 32 случайных байта, доставляются на каждое устройство внутри зашифрованного Signal `Message` (поле `call.callKey` **1**) в `<enc v type="msg" or "pkmsg">`; `session_type="pq"` помечает PQ-сессию Signal | `found` |
| `generateE2EKeysV2` | `HKDF-SHA256(salt = 32 x 0x00, ikm = callKey, info = engine string, L = 46)` (`E2E_EXTENDED_V2_KEY_LENGTH`) | `found` |
| `getSecureSsrc` | HKDF-SHA256 до 4 байт | `found` |
| Метки движка | `e2e sframe key`, `hbh srtp key`, `uplink hbh srtcp key`, `downlink hbh srtcp key`, `warp auth key`; 2.27.2.2 добавляет `e2e sframe key hbh dc`, `warp auth salt` (`derive_and_update_warp_mi_keys` больше не найден) | `found` (строки), `inferred` (роли) |
| Rekey | `enc_rekey` v2 unicast / fanout повторно шифрует сырой ключ для каждого устройства; полезная нагрузка v3 — повторяющийся `RekeyKeyEntry`, keygen **3** | `found` (форма), `inferred` (выбор v3) |
| Базовый ключ SFrame (Web / Desktop, реимплементация Cobalt, заметка research archive) | `HKDF-SHA256(ikm = rawKey[16:32], salt = rawKey[0:16], info = "e2e sframe key" + device-qualified JID, L = 32)`; keygen должен быть 2 | `inferred` (нативный Android не читался) |
| Мастер SRTP (тот же источник) | `HKDF-SHA256(ikm = rawKey, salt = 32 x 0x00, info = deviceJid, L = 30)` = 16 B ключ + 14 B salt | `inferred` |
| Ключи hop-by-hop (тот же источник) | из `<hbh_key>` реле (30 B): `chainSalt = HKDF(ikm = key[0:14], salt = 32 x 0x00, info = "<label> salt", 32)`, `master = HKDF(ikm = key[14:30], salt = chainSalt, info = "<label> key", L)` | `inferred` |
| 46-байтовая раскладка, точные строки `info` Android, цепочки SFrame / hop-by-hop | нативные, не декомпилированы | `unknown` |

Инструментарий: `call_keys` — универсальный расширитель HKDF-SHA256 (`derive(shared_secret, info, length, salt)`); меток и расшифровки он не содержит. Никогда не утверждайте, что он расшифровывает звонок.

---

## 15. Резервная копия crypt15

| Item | Value | Tier |
|------|-------|------|
| Префикс файла | protobuf `BackupPrefix` с разделителем длины: `key_type_deprecated` 1, `wa_provided_key_data` 2, `e2ee_key_data` 3, `backup_metadata` 4, `passkey_encryption_metadata` 5, `key_type_new` 6; типы ключей `WA_PROVIDED` 0, `E2EE_DEPRECATED` 1, `E2EE_PASSWORD` 2, `E2EE_ENCRYPTION_KEY` 3, `E2EE_PASSKEY` 4 | `found` (2.26.41.6) |
| Файлы ключей | `encrypted_backup.key` (32 B корневой ключ), `encrypted_backup.key_id`, `password_data.key`, `passkey_data.key`, `vault_backup.key` (32 B), `prf_derived_root_key.key`, `secret_code.key` | `found` (имена, размеры), `unknown` (содержимое двух последних) |
| Метка | ASCII `backup encryption` как статические байты (`X/1PF`, 2.27.2.2) | `found` |
| Схема инструмента | `key = HKDF-SHA256(rootKey, 32, salt = 32 x 0x00, info = "backup encryption\x01")`; AES-256-GCM над zlib(sqlite); 16-байтовый IV берётся из конца заголовка с префиксом длины | `inferred` (публичная схема, как закодирована в инструменте) |
| Раскладка шифра / KDF / MAC шифртекста в этом APK | не читалась | `unknown` |
| Бэкапы, защищённые паролем | тип ключа `E2EE_PASSWORD` существует; поток OPAQUE `encb/` (раздел 10) возвращает ключ бэкапа через поля proto `backupKeyData_` / `opaqueChallenge_`; как этот ключ связан с корневым ключом crypt15, не прослежено | `found` (тип ключа, поля), `unknown` (связь) |

Возможный дефект инструмента (`inferred`, по чтению `crypto.hkdf_expand`): инструмент передаёт метку с завершающим `\x01` как HKDF `info`, а универсальный expand ещё раз добавляет байт счётчика `0x01`. Литерал 2.27.2.2 не содержит `\x01`, что согласуется с прочтением, что `\x01` — счётчик expand рукописного одноблочного HKDF. Не проверено на реальном бэкапе; поэтому `crypt15` помечен как `partial`.

Инструментарий: `crypt15` требует от вызывающего 32-байтовый корневой ключ и, для каждого файла, `iv` / `header_len`.

---

## 16. Инвентарь меток

| Label / info / salt | Construction | Length | Section |
|---------------------|--------------|--------|---------|
| `WhatsApp <Type> Keys`, `Group History` | media HKDF | 80 | 5.2 |
| `non-e2ee-media-key` | ключ медиа без E2EE | 32 | 5.3 |
| `<id><senderJid><modifierJid><useCase>` | ключ message-secret | 32 | 4.1 |
| `Bot Message` | WASA, этап 1 | 32 | 4.4 |
| `WhatsApp Mutation Keys` | ключи syncd | 160 | 13 |
| `WhatsApp Patch Integrity` | расширение дорожек LT-Hash | 128 | 13 |
| `link_code_pairing_key_bundle_encryption_key` | ключ пакета pairing | 32 | 7.2 |
| `adv_secret` | секрет pairing | 32 | 7.2 |
| `shortcake-passkey-handoff-v1` | ключ HMAC передачи | 32 | 7.2 |
| `WA_TETHERED_*_V1` (7 labels) | Shortcake | n/a | 9 |
| `VOPRF06-HashToGroup-`, `VOPRF06-Finalize-`, `OPAQUE_PBKDF2_SALT` | OPAQUE | 64 | 10 |
| `OPRFV1-<ver>-<suite>` contexts | ACS DLEQ | n/a | 11 |
| `backup encryption` (+ `\x01` in the tool) | crypt15 | 32 | 15 |
| `e2e sframe key`, `hbh srtp key`, `warp auth key` | движок звонков | n/a | 14 |
| `Canonical Ent Companion Nonce Encrypt` | nonce companion канонического пользователя | unknown | 7.2 |
| Имена паттернов Noise | инициализация состояния Noise | 32 | 6.1 |

---

## 17. Инструментарий: `Tools/wa-decrypt`

### 17.1 Реестр (research archive, 8 схем)

| Scheme | Status | Direction | Inputs the caller must hold | Decrypts real captured data? |
|--------|--------|-----------|-----------------------------|------------------------------|
| `pwd_wa11` | implemented | encrypt, decrypt | открытый RSA-ключ сервера + `key_id` / закрытый ключ | расшифровка только для самодельных blob (закрытый ключ сервера) |
| `message_secret` | implemented | encrypt, decrypt | `message_secret`, `original_message_id`, `iv`, необязательный `aad` | только с обходным путём из 17.2 |
| `media_enc` | implemented | decrypt | `media_key`, `media_type` | да, с оговорками из 17.3 |
| `acs_token` | implemented | parse | `acs_token_*.xml` | только разбор |
| `crypt15` | partial | decrypt | 32-байтовый корневой ключ, необязательные `iv`, `header_len` | не проверено на реальном файле |
| `call_keys` | partial | HKDF helper | secret, `info`, `length` | нет |
| `waffle_token` | stub | frame | token base64 | нет |
| `opaque` | stub | none | none | нет |

Интерфейсы: Python CLI (`wa_decrypt.cli list | info | run`), библиотека (`load_schemes()`), порт на JS `js/wa-decrypt.mjs` для `messageSecret`, `media`, `pwdWa11`, `hkdf`. `--version` / `--detect` выбирают `params_by_version`; неизвестные будущие версии откатываются к параметрам новейшей известной. Тесты: 6 проходят (вектор HKDF RFC 5869, message-secret, `pwd_wa11` PKCS1 + OAEP, круговые тесты media, разбор реального `acs_token`, определение версии), запущены 2026-12-31. Все они — тесты самосогласованности; ни один не использует захваченный blob WhatsApp.

### 17.2 `message_secret`: строка info упрощена

Приложение выводит ключ с info из четырёх компонентов (раздел 4.1). `derive_key` инструмента принимает `info = original_message_id` (+ необязательный `info_extra`, который `decrypt` и `encrypt` не передают). Поэтому blob от реального клиента расшифровывается, только если вызывающий передаёт **всю конкатенированную строку info** как `original_message_id` (предполагается по чтению `message_secret.py`: значение кодируется в UTF-8 и используется как info без изменений; не проверено). Poll Vote и Event Response дополнительно требуют `aad` = `targetId ‖ 0x00 ‖ modifier`. Строка README "info=originalMessageId" — это упрощение, а не поведение приложения. Собственный уровень research archive для полной структуры — `found` (2.26.35.8, 2.27.2.2); круговой тест инструмента — уровень `tested` только для локального вектора.

### 17.3 `media_enc`: отличия от приложения

| Item | App (`found`) | Tool |
|------|---------------|------|
| Длина HKDF | 80 байт (`iv` 16, cipher 32, mac 32) | 112 байт; лишний `ref_key` (80 до 112) приложением не используется; первые 80 байт идентичны |
| Info превью | `thumbnail-image` использует `WhatsApp Image Thumbnail Keys` | `APP_INFO["thumbnail-image"]` = `WhatsApp Image Keys` (несовпадение; неверный ключ для превью) |
| Типы | 19 групп info (раздел 5.2) | только 6 типов медиа |
| MAC | `HMAC-SHA256(macKey, iv ‖ ciphertext)[0:10]` | то же |

---

## 18. Примечания / ограничения

### 18.1 Охват

| Item | Note |
|------|------|
| Метод | только статика (smali, извлечённый proto, `strings` / `nm`, декомпиляции Ghidra из research archive); без перехвата трафика, ничего не запускалось против живого сервера |
| Секреты | не воспроизводятся; закреплённый корень Noise и серверный ключ WASafe упоминаются только по свойствам, встроенные значения — по идентичности (префикс sha256) |
| Сборка | consumer `com.whatsapp` 2.27.2.2; Business `com.whatsapp.w4b` ни для одной конструкции здесь не проверялся |
| Обфускация | все id классов специфичны для сборки; искать по строке или поведению |
| Уровни research archive | где research archive говорит `inferred`, этот отчёт говорит `inferred`; резюме реестра research archive исправлены по подробным отчётам (разделы 10, 17) |
| Не перепроверено в этом проходе | тела алгоритмов, перенесённые из 2.26.36.1 / 2.26.41.6 (раскладка PKCS1, порядок mix Noise, шаги link-code, раскладка записи syncd, конверт WASafe); в 2.27.2.2 повторно проверялись только литералы из 1.3 |
| Не охвачено | сравнение с Baileys / whatsmeow и статус Baileys PR 2690 (внешнее, не проверялось) |

### 18.2 Неизвестное / непроверенное

| # | Item | Why open |
|---|------|----------|
| U1 | id ciphersuite OPAQUE, раскладки KE1 / KE2 / KE3 и записи регистрации, вариант AKE, содержимое конверта | нативный конечный автомат не декомпилирован |
| U2 | Какую библиотеку VOPRF вызывает OPAQUE (libsignal VOPRF06 или библиотеки ACS) | место вызова не прослежено; привязка VOPRF06 предполагается |
| U3 | Какой стек OPAQUE обслуживает живой логин (`libwhatsapp.so` или Vesta / `opaque-ke`) | присутствуют оба |
| U4 | Число итераций PBKDF2 (`100000` предполагается по аргументу Java) | аргумент вызывающего, а не константа в нативной функции |
| U5 | KDF WAFFLE от общего секрета X25519 к ключу AES, вывод nonce GCM | не восстановлено из декомпиляции |
| U6 | Ротация открытого ключа сервера WASafe, содержимое сигналов, значения `WASafeDetectionType`, имена свойств и файлов (зашифрованы в покое) | строки защищены, нет рантайма |
| U7 | Транскрипт Shortcake, AEAD, смешивание секрета KEM | мономорфизированный Rust, нужен живой хук |
| U8 | Потребитель `selectedSuite` в Shortcake и смысл `XWING` | читателя не найдено; чтение предполагается |
| U9 | Раскладки ключей звонков (46 B), строки `info` Android, цепочки SFrame и hop-by-hop | нативные, не декомпилированы; цепочки Cobalt для Android не проверены |
| U10 | Раскладка шифртекста crypt15 в APK, смещения заголовка, обработка `\x01` в инструменте | раскладка шифра не читалась; инструмент никогда не запускался на реальном файле |
| U11 | Вывод `Report Token` (нативный) и побайтовая процедура GCM | тело native не читалось |
| U12 | Место вызова media HKDF и аргумент длины в 2.27.2.2; потребители `non-e2ee-media-key` и место вызова флага **24661** | заново не найдены |
| U13 | Вызывает ли цепочка ADV `oxidized-curve25519` или провайдер Java | место вызова не прослежено |
| U14 | Размер живого ключа RSA для `#PWD_WA` (2048 или 4096) | примечание research archive внутренне противоречиво; живое получение не выполнялось |
| U15 | Noise: вывод ключа PQ, транскрипт возобновления IK, размещение TLV внутри `ServerHello.payload` в 2.27.2.2 | не перепроверялось |
| U16 | Конструкция `Canonical Ent Companion Nonce Encrypt` | только метка |
| U17 | Раскладка и роль blob `#PWD_WAFFLE:12` | только строки |
| U18 | Обходной путь `message_secret` в 17.2 и несовпадение `thumbnail-image` в 17.3 | получено чтением инструмента, без теста на захваченных данных |
