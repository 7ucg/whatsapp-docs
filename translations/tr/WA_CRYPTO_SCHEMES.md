<!-- src-sha1: 84be631690b1d5d376ba94d15d20121977b2014b -->
# WhatsApp Crypto Constructions Catalog — Full RE Report
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** Research archive'de belgelenen kriptografik yapıların kataloğu (`#PWD_WA:11` zarfı, message-secret HKDF kullanım senaryoları, medya key'leri, Noise transport, link-code wrap ve `adv_secret`, ADV imzaları, Shortcake, OPAQUE / VOPRF, ACS token'ları, WAFFLE / WASafe, syncd key'leri, çağrı key'leri, crypt15 yedeği); girdileri, KDF / cipher / MAC parametreleri, `Tools/wa-decrypt`'in neyi çözebildiği ve her birinin kanıt katmanı

---

## 1. Genel bakış

Bu rapor bir yapı indeksidir, protokol yazısı değildir: her satır tam analizi içeren rapora işaret eder ve yalnızca primitive'leri, label'ları ve boyutları yeniden verir. Her şey statik analizdir (smali, proto çıkarımı, native string'ler, gönderilen `.so` üzerinde Ghidra / `nm`); burada hiçbir şey canlı trafikte gözlemlenmedi. `Tools/wa-decrypt` round-trip testleri yerel deterministik vektörlerdir (yalnızca yerel vektör için `tested` katmanı, canlı sunucuya karşı asla).

### 1.1 Yapılara bir bakışta

| # | Yapı | Aile | Primitive'ler | Ayrıntı raporu | `wa-decrypt` scheme | Katman |
|---|--------------|--------|------------|---------------|---------------------|------|
| 3 | `#PWD_WA:11` password envelope | wire, account | RSA-PKCS1 wrap of AES-256-GCM key | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 5.3 | `pwd_wa11` (implemented) | `found` |
| 4 | Message-secret use cases | wire, E2EE add-ons | HKDF-SHA256 (zero salt) + AES-256-GCM | [WA_MESSAGE_SECRETS.md](./WA_MESSAGE_SECRETS.md) 3, 4 | `message_secret` (implemented, simplified info, see 17.2) | `found` |
| 5 | Media keys | wire, media | HKDF-SHA256 (80 B) + AES-256-CBC + HMAC-SHA256/10 | [WA_MEDIA_UPLOAD.md](./WA_MEDIA_UPLOAD.md) 3 to 5 | `media_enc` (implemented) | `found` |
| 6 | Noise transport | wire, chatd | Noise XX / IK (+ ML-KEM-512 variants), AES-GCM, SHA-256 | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) 4 | none | `found` |
| 7 | Link-code wrap and `adv_secret` | wire, pairing | PBKDF2-HMAC-SHA256, AES-256-CTR, X25519, HKDF, AES-GCM | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 4.3, 4.4 | none | `found` |
| 8 | ADV signatures | wire, pairing | Curve25519 signatures (XEdDSA), HMAC-SHA256 | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 5 | none | `found` / `inferred` (wiring) |
| 9 | Shortcake (tethered linking, CRSC v3) | wire, pairing | ML-KEM-768 + X25519 hybrid, HKDF labels, native Rust | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 9.3 | none | `found` (API, labels), `unknown` (transcript) |
| 10 | OPAQUE (WES) | wire, encrypted backup | VOPRF-06, PBKDF2-HMAC-SHA512 KSF, AKE variant unknown | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 6 | `opaque` (stub) | `found` (strings), `unknown` (layout) |
| 11 | ACS anonymous-credential VOPRF | wire, privacy | additive-blinding VOPRF over Ed25519 / ristretto255, SHA-512, DLEQ | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 6.4 | `acs_token` (device file parse only) | `found` |
| 12 | WAFFLE / WASafe integrity token | wire, integrity | X25519-ECIES, AES-GCM (mbedtls), base64 | [WA_CLIENT_INTEGRITY.md](./WA_CLIENT_INTEGRITY.md) 4 | `waffle_token` (stub, frames only) | `found` (envelope), `unknown` (KDF) |
| 13 | syncd mutation keys | wire, app state | HKDF-SHA256 (160 B), AES-256-CBC, HMAC-SHA512 / SHA256, LT-Hash | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) 5, 6 | none | `found` |
| 14 | Call keys | wire, calls | 32 B key under Signal session; HKDF-SHA256 derivations | [WA_CALL_SIGNALING.md](./WA_CALL_SIGNALING.md) 6, 7 | `call_keys` (partial, generic HKDF) | `found` (transport), `inferred` (chains) |
| 15 | crypt15 backup | device | HKDF + AES-256-GCM (tool), key hierarchy in APK | [WA_LOCAL_STORAGE.md](./WA_LOCAL_STORAGE.md) 7 | `crypt15` (partial) | `inferred` (cipher layout), `found` (prefix, key files) |

İlk sütundaki numaralar bu raporun bölüm numaralarıdır. Bölüm 2 ortak yapı taşlarını, 16 label envanterini, 17 araçları ayrıntılı olarak, 18 sınırları verir.

### 1.2 Bu katalogda yapı sayılmayanlar

| Öğe | Nerede ele alınıyor |
|------|---------------------|
| Signal pairwise sessions, sender keys, PQ session upgrade (`<enc session_type="pq">`, `kyber_prekeys`, `fast_ratchet_sender_keys` in `axolotl.db`) | schema in [WA_LOCAL_STORAGE.md](./WA_LOCAL_STORAGE.md); not decomposed here (no research archive `crypto_schemes` entry) |
| Tigon / DGW transport | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) 13 |
| Keystore key attestation ("blacknoise"), Play Integrity | [WA_CLIENT_INTEGRITY.md](./WA_CLIENT_INTEGRITY.md) 2, 3 (signing, not an encryption scheme) |
| Scheduled-message reveal key (`conditionalRevealMessage`) | [WA_MESSAGE_SECRETS.md](./WA_MESSAGE_SECRETS.md) 14: random reveal key, not the message-secret HKDF |
| Private Processing / `libohai.so` | [WA_NATIVE_LIBS.md](./WA_NATIVE_LIBS.md) |

### 1.3 Sürüm temeli

| Yapı | İddiaların kontrol edildiği en yeni sürüm | Nasıl |
|--------------|-----------------------------------------------|-----|
| `#PWD_WA:11` | 2.27.2.2: literal and cipher strings only; layout from 2.26.36.1 / 2.26.41.6 | `rg` on 2.27.2.2 smali (`X/HE6`, `X/H33`, `X/A4l`, `X/ZcH`) |
| Message secret | 2.27.2.2 (research archive re-verification, smali + proto) | research archive `Protocols/message-secret-encryption/info.md` |
| Media keys | 2.27.2.2 (info strings, 80-byte guard, `non-e2ee-media-key`) | `rg` + research archive |
| Noise | 2.27.2.2 for the 12 pattern names and TLV sizes; mix order from 2.26.41.6 | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) 19 |
| Link code, `adv_secret` | 2.27.2.2 label strings re-seen (`X/RQr`, `X/17f`); steps from 2.26.41.6 | `rg` |
| ADV | 2.27.2.2 strings; algorithm from 2.26.36.1 native | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 5.2a |
| Shortcake | 2.27.2.2 (constants, labels `X/ZBi`, crate names) | `rg` + research archive |
| OPAQUE / VOPRF | 2.27.2.2 strings; function addresses 2.26.41.6 | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 6.1 |
| WASafe | 2.27.2.2 (`libwasafe.so` 21,608 B, `libwasafedeps.so` unchanged) | research archive native-libs delta |
| syncd | 2.27.2.2 labels (`X/QRv`, `KmpSyncdIncomingAntiTamperingValidator`) | `rg` |
| crypt15 | 2.27.2.2: label literal only | `rg` (`X/1PF`) |

Obfuscate edilmiş class id'leri her build'de değişir; aşağıdaki her id kendi sürümünü taşır.

---

## 2. Ortak yapı taşları

| Blok | Parametreler | Nerede kullanılıyor | Katman |
|-------|------------|------------|------|
| HKDF-SHA256, app helper | extract = `HMAC-SHA256(salt, ikm)`; expand = RFC 5869 loop with one-byte counter; salt is **32 zero bytes** unless stated; `info` raw bytes | message secret, media, syncd, Noise (`mixKey`), pairing, call keys | `found` |
| HKDF helper class | `AbstractC38961i0.A00` (2.26.41.6); `1l8.A00` (2.27.2.2, `EQf.A02` calls it with length 32) | | `found` |
| AES-GCM | native JNI (`WCIAPIGcmAesCreateEncryptedCiphertext`, `...DecryptedPlaintext`, tag-length argument `0x10`) for message secrets; BouncyCastle-style (`C39061iT`) in Noise; `AES/GCM/NoPadding` in `X/H33` for `#PWD_WA` | 12-byte IV, 16-byte tag appended to ciphertext | `found` |
| Curve25519 | `org.whispersystems.curve25519` provider chosen at runtime (`C38851hm.A00("best")`): `calculateSignature`, `verifySignature`, `calculateAgreement`; second native stack `oxidized-curve25519` (Rust, `curve25519-dalek 4.1.3`) | Noise DH, ADV signatures, link code | `found` |
| SHA-512 / PBKDF2 | mbedTLS (`mbedtls_pkcs5_pbkdf2_hmac`, md type `0xb`) in OPAQUE; libsodium `crypto_hash_sha512` in the ACS libs | OPAQUE, ACS | `found` (call shape), `inferred` (md type = SHA-512) |
| RSA | `RSA/ECB/PKCS1Padding` and `RSA/ECB/OAEPWithSHA-256AndMGF1Padding` (both in `X/H33`, 2.27.2.2) | `#PWD_WA` | `found` |

---

## 3. `#PWD_WA:11` parola zarfı

### 3.1 Parametreler (`found`, 2.26.36.1 `C5ZX.A02` / 2.26.41.6 `HOZ.A02`; literal `#PWD_WA:11:` in `X/HE6`, 2.27.2.2)

| Öğe | Değer |
|------|-------|
| Server key fetch | `WaPasswordEncryptionKeyQuery`, doc_id **27318258844468227** (2.26.36.1, schema `whatsapp-android-www`), returns `wa_password_encryption_key { public_key, key_id }`; PEM X.509 SPKI RSA key |
| `epoch` | seconds, from the app clock helper (`AbstractC81703e8.A09` = ms / 1000 in 2.26.36.1); server-time adjustment inferred |
| AES key | 32 random bytes (`KeyGenerator` 256) |
| IV | 12 random bytes |
| AEAD | `AES/GCM/NoPadding`, **no AAD** on this path; output split into `ct` and 16-byte `tag` |
| Key wrap | `RSA/ECB/PKCS1Padding(serverPublicKey, aesKey)`; wrapped length = modulus length (256 B for 2048-bit) |
| `key_id` | 1 byte, must be 1 to 255 |
| Encoding | Base64 flags `URL_SAFE`, `NO_WRAP`, `NO_PADDING` (flag 11) |

### 3.2 Blob yapısı

| Offset | Boyut | Alan |
|--------|------|-------|
| 0 | 1 | version byte `0x01` |
| 1 | 1 | `key_id` |
| 2 | 12 | IV |
| 14 | 2 | `len(wrapped)`, uint16 little-endian |
| 16 | `len` | RSA-wrapped AES key |
| 16 + `len` | 16 | GCM tag |
| 32 + `len` | n | ciphertext |

String biçimi: `#PWD_WA:11:<epoch>:<base64url-no-pad(blob)>`. `11` format sürümüdür; içteki sürüm byte'ı `0x01`'dir.

### 3.3 Varyantlar ve kullanıcılar

| Varyant | Parametreler | Katman |
|---------|------------|------|
| PKCS1 (`A02`, via `A08`) | layout above, used for the password | `found` |
| OAEP (`A03` / `A06` in `HOZ`, 2.26.41.6) | RSA-OAEP-SHA-256-MGF1, fixed all-zero GCM IV, AAD required, 2.26.36.1 note says RSA key >= 4096 bit checked here only | `found` |
| `A07` | inverse of `A03`: RSA-OAEP unwrap + AES-GCM decrypt | `found` |
| `#PWD_WAFFLE:12:<ts>:...` | strings in `X/A4l`, `X/ZcH` (2.27.2.2); "WAFFLE-bound password blob" is inferred, semantics not decompiled | `found` (string), `inferred` (role) |

| Tüketici | Notlar | Katman |
|----------|-------|------|
| Registration second factor | sent as `security_code` (`/v2/security`); server keys on the `#PWD_WA:` prefix; gated by AB-prop 26215 (2.26.36.1) | `found` |
| Canonical create / change (`XfbWaCreatePasswordMutation`, `XfbWaChangePasswordMutation`) | `encrypted_password` variable; `device_id` = Base64(SHA-256(ANDROID_ID)) | `found` |
| Recovery `exchangeNonce` | payload is JSON `{version:1,timestamp,password}` before wrapping | `found` |

Araç: `pwd_wa11` string'i oluşturur (`--encrypt`) ve ayrıştırır; decrypt için sunucunun RSA **private** key'i gerekir, bu yüzden yalnızca aracın kendi ürettiği blob'ları açar. PKCS1 ve OAEP round-trip'i `test_pwd_wa11_roundtrip_pkcs1_and_oaep` ile kapsanır (yerel vektör). Çağıranın sağlaması gereken girdiler: `rsa_public_key` + `key_id` (encrypt), `rsa_private_key` (decrypt).

Tutarsızlık (çözülmedi): 2.26.36.1 research archive notu key'in 4096-bit olduğunu söyler ve ayrıca "canlı 2048-bit key için" 256-byte wrapped key'ler gösterir; 256 B, 2048-bit modüle karşılık gelir. Canlı key boyutu `unknown`'dır. PKCS1 yolu modül boyutunu kontrol etmez (2.26.41.6 `HOZ.A06` tek boyut kontrolüdür).

---

## 4. Message-secret HKDF kullanım senaryoları

### 4.1 Türetim (`found`, 2.26.35.8; yapı 2.27.2.2'de `EQf.A02` içinde yeniden doğrulandı)

```
info = UTF8(originalMessageId) ‖ UTF8(originalMessageSender.raw) ‖ UTF8(modifier.raw) ‖ UTF8(useCase)
prk  = HMAC-SHA256(key = 32 x 0x00, data = messageSecret)
key  = HMAC-SHA256(key = prk, data = info ‖ 0x01)        // HKDF-SHA256, L = 32, one block
```

Dört bileşen arasında ayırıcı yok. JID'ler kullanıcı (cihazsız) biçimindedir; helper'ın cihazları ayıklayıp ayıklamadığına çağıranlar karar verir (2.27.2.2'de yeniden kontrol edilmedi). Gönderen ve modifier telefon numarası JID'leri veya LID'ler olabilir; eşlemesi olmayan alıcılar iki adayı da deneyip kararı GCM doğrulamasına bırakabilir.

### 4.2 Parametreler

| Öğe | Değer | Tier |
|------|-------|------|
| Secret | 32 bytes (`invalid message_secret secretSize` otherwise, `EPi.A01`, 2.27.2.2) | `found` |
| IV | 12 bytes (`invalid encIv ivSize`) | `found` |
| Tag | 16 bytes appended (tag-length arg `0x10` to `JniBridge.WCIAPIGcmAesCreateDecryptedPlaintext`) | `found` |
| Cipher | AES-256-GCM, native; byte-level native routine not read | `found` (call), `unknown` (native body) |
| Output | `(encIv, encPayload, targetMessageKey)` | `found` |

### 4.3 Kullanım senaryoları

| Use-case string | Taşıyıcı (`Message` içindeki alan) | AAD | Kapı | Katman |
|-----------------|------------------------------|-----|------|------|
| `Enc Reaction` | `encReactionMessage` **56** | empty | | `found` |
| `Poll Vote` | `pollUpdateMessage` **50** | `targetId ‖ 0x00 ‖ modifier.raw` | | `found` |
| `Event Response` | `encEventResponseMessage` **76** | `targetId ‖ 0x00 ‖ modifier.raw` | | `found` |
| `Enc Comment` | `encCommentMessage` **71** | empty | | `found` |
| `Event Edit` | `secretEncryptedMessage` **82**, type **1** | empty | | `found` |
| `Message Edit` | `secretEncryptedMessage`, type **2** | empty | A/B flag **17811** (`0x4593`, `EoZ`) | `found` |
| `Poll Edit` | `secretEncryptedMessage`, type **4** | empty | receive kill-switch flag **24886** (`0x6136`) | `found` |
| `Poll Add Option` | `secretEncryptedMessage`, type **5** | empty | receive kill-switch flag **25758** (`0x649e`) | `found` |
| `Bot Message` (WASA) | bot path | `keyId ‖ 0x00 ‖ modifier.raw` (stanza-id binding) | | `found` |
| `Report Token` | reporting token, `WCMMessageSecretAPIUsecaseCreateDerived(..., 5)` | native | | literal `found` in native `libwhatsapp.so` only; role `inferred` |

`secretEncryptedMessage` alanları: `targetMessageKey` **1**, `encPayload` **2**, `encIv` **3**, `secretEncType` **4**; tip değeri 3 mevcut değildir (2.27.2.2 enum'u `Ddk` 0, 1, 2, 4, 5'i eşler). İç içe `secretEncryptedMessage` reddedilir ve ortaya çıkan message key dış key'e eşit olmalıdır (2.27.2.2 `EoZ`).

### 4.4 WASA (bot) iki aşamalı türetim (`found`, 2.27.2.2 `EQf.A02` WASA dalı)

```
k1  = HKDF-SHA256(secret, salt = 32 x 0x00, info = "Bot Message", L = 32)
key = HKDF-SHA256(k1,     salt = 32 x 0x00, info = id ‖ jidA.raw ‖ jidB.raw, L = 32)
```

`jidB` bir kullanıcı JID'i olmalıdır (`WASA info jid must be a UserJid (hatch_jid)`). Native karşılığı `WcmBotMessageSecretAPICreateWithMessageSecret` (rol inferred).

### 4.5 Class'lar (2.27.2.2, her build'de değişir)

| Rol | 2.26.41.6 | 2.27.2.2 |
|------|-----------|----------|
| Derivation incl. WASA | `AbstractC33322EfC.A02` | `EQf` |
| Decrypt helper / AAD selection | `C33285Eeb.A04` | `EPi` |
| Encrypt path | `C33285Eeb.A03` | `FB2` |
| Edits (`secretEncryptedMessage`) | `F3Y` | `EoZ` |
| `SecretEncType` enum | `E2Q` | `Ddk` |

Araç: `message_secret` (info-string sınırı için bkz. 17.2). Çağıran 32-byte `message_secret`'i (orijinal mesajın `MessageContextInfo`'sundan), IV'yi ve info bileşenlerini sağlar; araç secret'ları asla çıkarmaz.

---

## 5. Medya key'leri

### 5.1 Türetim (`found`, 2.26.41.6; 2.27.2.2 `X/H2g.A01` hâlâ `0x50` uzunluğunu kontrol eder ve 16 / 32 / 32 böler)

```
mediaKey   = 32 random bytes (SecureRandom)
okm        = HKDF-SHA256(ikm = mediaKey, salt = 32 x 0x00, info = MmsType.info, L = 80)
iv         = okm[0:16]     cipherKey = okm[16:48]     macKey = okm[48:80]
ciphertext = AES-256-CBC/PKCS5(cipherKey, iv, plaintext)
mac        = HMAC-SHA256(macKey, iv ‖ ciphertext)[0:10]
file       = ciphertext ‖ mac                       // length = floor(n/16)*16 + 16 + 10
fileSha256 = SHA-256(plaintext)      fileEncSha256 = SHA-256(ciphertext ‖ mac)
```

Key yeniden kullanım penceresi: `172800000 ms + nextInt(86400000)` (2 ila 3 gün). Aralıklı (ranged) decrypt: aralık başlangıcı 0 değilse okunan ilk 16 byte IV'dir; iç chunk'lar `AES/CBC/NoPadding`, son chunk PKCS#5 (cipher seçiminden inferred).

### 5.2 HKDF info string'leri (`found`, `MmsType`; 2.27.2.2 tablosu `X/0m9` içinde, 15 `WhatsApp ... Keys` bağlamı artı `Group History`)

| Info | Kullanım |
|------|----------|
| `WhatsApp Image Keys` | image, sticker, newsletter image, business cover, kyc-id |
| `WhatsApp Video Keys` | video, ptv, gif |
| `WhatsApp Audio Keys` | audio, ptt |
| `WhatsApp Document Keys` | document, `db`, `maiba-file` |
| `WhatsApp Image Thumbnail Keys` / `Video Thumbnail Keys` / `Document Thumbnail Keys` / `Link Thumbnail Keys` | thumbnails per kind |
| `WhatsApp Chat Wallpaper Keys` | `chat-wallpaper-image` |
| `WhatsApp App State Keys` | `md-app-state` (syncd external blobs) |
| `WhatsApp History Keys` | `md-msg-hist` |
| `Group History` | `group-history` (only entry not of the form `WhatsApp <X> Keys`) |
| `WhatsApp Sticker Pack Keys` / `Sticker Pack Thumbnail Keys` | sticker packs |
| `WhatsApp Payment Background Keys`, `WhatsApp Music Artwork Keys` | payment background, music artwork |
| `waffle_hkdf_info`, `PAYMENT_DOC_UPLOAD`, `ads-image` / `ads-video` | WAFFLE media, payment document, ads (literal info strings as stored) |

### 5.3 Non-E2EE medya key'i (`found`, `X/Gs1`, 2.27.2.2)

```
nonE2eeKey = HKDF(e2eeKey, salt = 32 x 0x00, info = "non-e2ee-media-key", L = 32)
```

`ContextInfo.mediaDomainInfo` alanı **74**: `mediaKeyDomain` **1** (0 unknown, 1 E2EE, 2 NON_E2EE), `e2eeMediaKey` **2**. Kontrol flag **24661** ile kapılanır (çağrı noktası 2.27.2.2'de bulunamadı: unknown). Hangi ürünlerin NON_E2EE domain'ini kullandığı: unknown.

Araç: `media_enc`, `media_key` ve `media_type` verildiğinde indirilmiş bir `.enc`'i decrypt eder (uygulamadan iki fark için bkz. 17.3).

---

## 6. Noise transport

### 6.1 Parametreler (`found`, 2.26.41.6; 12 pattern string'i `X/1l2` içinde yeniden görüldü, 2.27.2.2)

| Öğe | Değer |
|------|-------|
| Prologue | `WA 06 03` hashed into the state after the pattern name |
| Names, classical | `Noise_XX_25519_AESGCM_SHA256`, `Noise_IK_25519_AESGCM_SHA256`, `Noise_XXfallback_25519_AESGCM_SHA256` (NUL-padded to 32 bytes; longer names are SHA-256 hashed) |
| Names, PQ | `Noise_XXkem_`, `Noise_XXkem-FS_`, `Noise_XXkemEph_` + `25519_MLKEM512_AESGCM_SHA256`; `Noise_IKkem+`, `Noise_IKkem-FS+`, `Noise_IKkem2+` + `X25519+MLKEM512+AESGCM256+SHA256`; matching `...fallback_` forms |
| Hash | SHA-256, `mixHash(d): h = SHA256(h ‖ d)` |
| `mixKey(dh)` | `okm = HKDF-SHA256(salt = ck, ikm = dh, info = none, 64)`; `ck = okm[0:32]`, `k = okm[32:64]`, `n = 0` |
| AEAD | AES-256-GCM, 12-byte IV = `00000000 ‖ n (big-endian 8 B)`, AAD = `h`, 128-bit tag |
| `split()` | `okm = HKDF-SHA256(salt = ck, ikm = empty, info = none, 64)`; `sendKey = okm[0:32]`, `recvKey = okm[32:64]` |
| DH | Curve25519 `calculateAgreement` |
| KEM | ML-KEM-512 (`MLKEM512`); server PQ public key TLV type `0x02`, length 800; TLV header type `0x01`; FS ciphertext TLV type `0x04`, length 768 (strings still present in `X/1jx`, `X/1kk`, 2.27.2.2) |
| PQ policy | flag **20161** (mode NONE / ENABLE / ENFORCE), flag **34536** (variant `IKKEM`, `IKKEM_FS`, `XXKEM_EPH_IKKEM2`, `XXKEM_EPH_ONLY`) |
| Certificate chain | `NoiseCertificate` leaf and intermediate, issuer `WhatsAppLongTerm1`, pinned root key; validity window not read (2.27.2.2: only `serial`, `issuerSerial`, `key` read) |

### 6.2 XX dizisi

| # | Yön | State işlemleri |
|---|-----------|------------------|
| 1 | C to S: ClientHello (ephemeral) | `mixHash(e_c)` |
| 2 | S to C: ServerHello (ephemeral, static, payload) | `mixHash(e_s)`, `mixKey(DH(e_c, e_s))`, decrypt static, `mixKey(DH(e_c, s_s))`, decrypt cert chain |
| 3 | local | leaf key must equal `s_s` |
| 4 | C to S: ClientFinish (static, payload) | encrypt `s_c`, `mixKey(DH(s_c, e_s))`, encrypt ClientPayload |
| 5 | local | `split()`, both counters 0 |

PQ adımları: encapsulation ciphertext'i `mixHash`'ten, paylaşılan secret `mixKey`'den geçer (found yapı, TLV'lerin wire üzerindeki yerleşimi çözülmedi). `<success>` içindeki `static_pq_key` (base64) yalnızca `IKKEM_FS` varyantı için okunur. Resume (IK) ve fallback transcript'leri standart Noise fallback modifier'ından inferred'dır.

Araç: yok. Pasif bir yakalama registry ile decrypt edilemez; oturum key'leri yalnızca handshake'in içinde bulunur.

---

## 7. Link-code wrap ve `adv_secret`

### 7.1 Link code ve wrap (`found`, 2.26.41.6 `K1T`; label string'leri `X/RQr`, `X/17f` içinde, 2.27.2.2)

| Adım | Parametreler |
|------|------------|
| Code | 5 random bytes encoded as 8 chars of 5 bits, alphabet `123456789ABCDEFGHJKLMNPQRSTVWXYZ` (32 symbols) |
| Code to key | PBKDF2-HMAC-SHA256, **131072** iterations, 256-bit output, password = code characters, salt = first 32 bytes of the wrapped blob |
| Wrapped ephemeral key | `[salt 32 ‖ IV 16 ‖ AES-256-CTR ciphertext]`, plaintext = 32-byte X25519 public key, minimum length 48 |
| Primary reply | own ephemeral X25519 key wrapped the same way (fresh salt and IV, same code) |

### 7.2 Key bundle ve `adv_secret` (`found`, `KYB` case 0 / `K1T.A03`, 2.26.41.6)

| Adım | Parametreler |
|------|------------|
| `eph` | `X25519(primary ephemeral priv, companion ephemeral pub)` |
| Bundle | `[salt 32 ‖ nonce 12 ‖ AES-256-GCM ciphertext+tag]`, minimum 44 bytes |
| Bundle key | `HKDF-SHA256(salt = bundle salt, ikm = eph, info = "link_code_pairing_key_bundle_encryption_key", L = 32)` |
| Bundle plaintext | `companion identity pub (32) ‖ primary identity pub (32) ‖ random (32)` |
| `adv_secret` | `HKDF-SHA256(salt = 32 x 0x00, ikm = eph ‖ X25519(primary identity priv, companion identity pub) ‖ random, info = "adv_secret", L = 32)` |
| Handoff key | `HKDF(adv_secret, info = "shortcake-passkey-handoff-v1")`, 32 B, held in `PairingHandoffKeyHolder`; used as the HMAC key of `pairing_handoff_proof` (`X/Qn0`, 2.27.2.2) |

QR yolu `adv_secret`'i base64 QR alanı **4** olarak taşır (companion tarafından üretilir; bkz. [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 3). Bu, ADV wrapper'ının HMAC key'idir (`ADVSignedDeviceIdentityHMAC`, `HmacSHA256`; found); hosted hesaplar MAC verisinin başına `06 05` önekini ekler.

Ayrı bir label olan `Canonical Ent Companion Nonce Encrypt` (`QzP`, 2.27.2.2) canonical-user companion kaydı için mevcuttur; yapısı izlenmedi (unknown).

Araç: yok.

---

## 8. ADV imzaları

### 8.1 Önekler (`found`, 2.26.41.6 `AbstractC051108f`)

| Önek | İmzalanan | İmzalayan |
|--------|-------|--------|
| `06 00` | account signature: `prefix ‖ details ‖ companion identity pub` | primary identity key |
| `06 05` | hosted account signature; also prepended to hosted HMAC data | primary identity key / adv secret |
| `06 01` | device signature: `prefix ‖ details ‖ companion identity pub ‖ accountSignatureKey` | companion identity key |
| `06 06` | hosted device signature | companion identity key |
| `06 02` | `ADVSignedKeyIndexList`: `prefix ‖ details` | primary identity key |
| `06 07` | non-E2EE ("hybrid") attestation (`AeaUtils`) | primary identity key |

Key'ler: tip byte'ı `5` ile 32 byte; imzalar 64 byte; HMAC `HmacSHA256`. Proto mesajları: `ADVDeviceIdentity` (`rawId` 1, `timestamp` 2, `keyIndex` 3, `accountType` 4, `deviceType` 5), `ADVSignedDeviceIdentity` (`details` 1, `accountSignatureKey` 2, `accountSignature` 3, `deviceSignature` 4), `ADVSignedDeviceIdentityHMAC` (`details` 1, `hmac` 2, `accountType` 3), `ADVKeyIndexList`, `ADVSignedKeyIndexList`. Hesap tipleri: E2EE 0, HOSTED 1, NON_E2EE 2.

### 8.2 Algoritma

| İddia | Kanıt | Katman |
|-------|----------|------|
| Java-side signer is the Signal curve25519 provider (`calculateSignature(random 64 B, priv, msg)`) | `C38851hm.A00("best")` | `found` |
| Native `oxidized-curve25519` implements XEdDSA (`src/xeddsa.rs`), VRF (`vrf.rs`), Elligator2 (`elligator.rs`) over `curve25519-dalek 4.1.3` | Rust source-path strings, 2.26.36.1 `libwhatsapp.so`; moved to `librust.so` / `libwhatsappmerged.so` by 2.26.49.6; 2.27.2.2 `librust.so` has `liboxidized_curve25519_jni.so` and `VEdDSA_25519_SHA512_Elligator2` | `found` |
| The ADV chain specifically calls `oxidized-curve25519` | call site not traced | `inferred` |
| Timestamp rule: `ts = max(srv if abs(srv - now) <= 86400 else now, last + 1)`, monotonic per account | `C24270w6.A00` | `found` |

Wire üzerindeki doğrulama sırası: primary key bilinir, companion key ayrıştırılır, account signature, device signature, key-index list signature ve timestamp tutarlılığı ([WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 5.5). Araç: yok.

---

## 9. Shortcake (tethered linking, CRSC v3)

| Öğe | Değer | Tier |
|------|-------|------|
| KEM | ML-KEM-768: public key 1184 B (`0x4a0`), ciphertext 1088 B (`0x440`), shared secret 32 B; `ShortcakeJni` constants `PRIVATE_KEY_SIZE = 0x40`, `SAS_SIZE = 0x20`, `SESSION_KEY_SIZE = 0x20`, `MESSAGE_TWO_SIZE = 0x482`, `RESPONDER_STATE_SIZE = 0x985` (2.27.2.2) | `found` |
| Hybrid | `hnEpoch1EphPub` (classical ephemeral) next to `hnMlkemPub` (ML-KEM-768) in the bootstrap envelope: classical ECDH plus PQ KEM | `found` (fields), `inferred` (combination) |
| Suite | `CompanionEphemeralIdentity.offeredSuite` **4** enum `XWING = 1`; primary writes `XWING` into `selectedSuite` **3**; "X-Wing hybrid KEM" as the meaning is inferred (2.27.2.2) | `found` (field), `inferred` (meaning) |
| CRSC v3 PQ messages | `shortcakeMessage1` size-checked `0x4e2` (1250 B); `shortcakeMessage2` `0x482` (1154 B); `ShortcakePqJni` natives `nativeInitiatorStart/Finish`, `nativeResponderStart/Finish`, `nativeCheckMessageOne/Two`, `nativeFree`; status `OK 0`, -1 decode, -2 length, -3 empty AAD, -4 start, -5 commitment mismatch, -6 handle, -7 finish | `found` |
| Native crate | 2.26.36.1: `libwhatsapp.so` with liboqs ML-KEM via libsignal `KEMPublicKey.encapsulateNative`; 2.26.49.6: `librust.so` crate `shortcake-tethered-jni`, `shortcake 0.1.0-pre.4`, `ml-kem 0.3.4` (pure Rust, no `OQS_`); 2.27.2.2: crate `shortcake-jni`, `libshortcake_jni.so`, `shortcake 0.1.0-pre.5` | `found` (strings) |
| HKDF context labels (`X/ZBi`, 2.27.2.2; all seven re-found) | `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_V1`, `WA_TETHERED_EPOCH1_HN_KEY_POP_V1`, `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_HASH_V1`, `WA_TETHERED_EPOCH1_PRIMARY_FINISH_V1`, `WA_TETHERED_EPOCH1_WA_KEY_POP_V1`, `WA_TETHERED_EPOCH1_HYBRID_KX_V1`, `WA_TETHERED_LINK_IDENTITY_CONTEXT_V1` | `found` |
| Handshake transcript, AEAD, how the KEM secret is mixed | Rust code, not transcribed | `unknown` |
| Epoch rotation / migration ("shadow" records) | strings `Migration epoch mismatch`, `Migration shadow serial mismatch`, `Invalid migration frame version`; role is inferred | `found` (strings), `inferred` (role) |

libsignal PQXDH KEM yolu hâlâ liboqs kullanır (2.26.49.6 ve sonrası); yalnızca Shortcake ondan ayrıldı. Araç: yok (bayt transcript'ini yakalamak için `nativeResponderStart/Finish`'in canlı hook'u gerekir).

---

## 10. OPAQUE (WES) ve VOPRF-06 tag'leri

### 10.1 Mevcut olanlar

| Öğe | Değer | Tier |
|------|-------|------|
| State machine | `WESOpaqueClientRegistration{Start,Finish}Result`, `...State`, `WESOpaqueClientLogin{Start,Finish}Result`, `...State` in `libwhatsapp.so` (re-confirmed 2.27.2.2) | `found` |
| OPRF tags | `VOPRF06-HashToGroup-`, `VOPRF06-Finalize-`: draft-irtf-cfrg-voprf-06; ciphersuite id appended at runtime not captured | `found` (tags), `unknown` (suite id) |
| Hash | SHA-512 (mbedTLS init / update / finish in the hash-to-group and finalize functions) | `found` |
| KSF | `mbedtls_pkcs5_pbkdf2_hmac`: password = 64-byte OPRF output, salt = ASCII `OPAQUE_PBKDF2_SALT` (18 bytes), derived length 64, md type `0xb` (SHA-512 in mbedTLS 3.6 numbering, inferred), iteration count a caller argument | `found` (shape), `inferred` (hash) |
| Post-KSF | `mbedtls_hkdf_extract` + three `mbedtls_hkdf_expand` (md type `0xb`) | `found` |
| Second stack | `com/facebook/vesta/VestaClient` to `libvesta_client_jni.so`, vendored `opaque-ke` in `librust.so` | `found`; which stack serves a live login is `unknown` |

### 10.2 Kim çağırıyor

| Soru | Bulgu | Katman |
|----------|---------|------|
| Does the account password use OPAQUE? | No: the password path builds `#PWD_WA:11` (section 3); `SetPasswordMutation` / `CheckPasswordMutation` have no call site | `found` (absence in the paths read) |
| Java caller of the native state machine | encrypted-backup protocol (log prefix `encb/`): `EncBackupViewModel`, IQs `sendInitRegIq`, `sendBeginRegIq`, `sendFinishRegIq`, `sendInitLoginIq`, `sendDeleteAccountIq`; native finish calls take `100000` | `found` (Java), `inferred` (binding to `WESOpaque*`, `100000` = PBKDF2 iterations) |
| Begin-login response | Ed25519 verification of `l2` with `l2_sig` and `ed_pub`; fields `count`, `backoff`, `max_attempts` | `found` |
| Which VOPRF lib OPAQUE calls | libsignal `NativeVOPRFExtension` (VOPRF06 tags) vs Meta ACS `libvoprf-*.so`: not traced | `inferred` (VOPRF06) |
| KE1 / KE2 / KE3 and registration-record layouts, AKE variant, envelope contents, export-key / MAC | not decompiled | `unknown` |

Araç: `opaque` bir stub'dır; cihaz dışı hiçbir işlem yoktur. Research archive'den taşınan düzeltme: registry özeti "additive-blinding VOPRF-06 over 25519" iki kütüphaneyi karıştırır; additive blinding ACS kütüphanelerindedir (bölüm 11), OPAQUE tag'leri `libwhatsapp.so` içindedir.

---

## 11. ACS anonymous-credential VOPRF

| Öğe | Değer | Tier |
|------|-------|------|
| Libraries | `libvoprf-ed25519.so`, `libvoprf-ristretto.so`, JNI bridge exports `initVoprfBuffer`, `blind`, `unblind`, `unblindBatched`, `computeSharedSecret`, `verifyEd25519`; byte-identical in 2.27.2.2 and 2.26.49.6 except the build-id note | `found` |
| `blind(msg)` (Ed25519) | `r = scalar_random`; `blinded = from_uniform(SHA512(msg)) + r*G` (additive, not RFC 9497 multiplicative) | `found` |
| `blind(msg)` (ristretto) | `blinded = ristretto255_from_hash(SHA-512(msg)) + r*B`; context `"OPRFV1-" 0x01 "-ristretto255-SHA512"` (2.26.49.6) | `found` |
| Unblind / shared secret | unblind `Z - bf*Y`; `computeSharedSecret = SHA-512(message ‖ unblindedSignature)` into a caller-supplied 64-byte buffer (2.26.49.6) | `found` |
| DLEQ | single proof challenge `SHA-512(G ‖ Y ‖ M ‖ Z ‖ t2 ‖ t3)`; batched context `"OPRFV1-" 0x01 "-ed25519-SHA512"`; `verify` = `crypto_sign_verify_detached` | `found` |
| Java consumers | `ACSToken/` code in `X/Z7B`, `X/ZlY`, `X/ZmM` (2.27.2.2) via `com.whatsapp.infra.acs.VoprfEd25519`; libsignal `NativeVOPRFExtension` (`libcurve25519.so`) does blind / unblind; no WhatsApp caller of the `com.facebook.privacy.acs.Voprf*` wrappers | `found` |
| Operations | `WaAcsGetConfig` doc_id **27388182297440754**, `WaAcsIssueCredentials` doc_id **26645395115100537** (assets only; transport not traced) | `found` (ids), `unknown` (use) |
| On-device state | `shared_prefs/acs_token_WA_*.xml`: base64 values `original_token_string`, `shared_secret_string` | `found` |

Araç: `acs_token` cihazdaki XML'i uzunluklara ve hex'e ayrıştırır (decrypt yok: değerler dinlenirken base64'tür, ayrıca şifrelenmemiştir); `test_acs_token_parse_real_device` ile kapsanır. Bu scheme VOPRF'a dokunmaz.

---

## 12. WAFFLE / WASafe integrity token

### 12.1 Zarf (`found`, `libwasafedeps.so`'nun 2.26.36.1 decompile'ı; kütüphane 2.27.2.2'de değişmedi)

| Adım | İşlem |
|------|-----------|
| 1 | `mbedtls_ctr_drbg_random(..., 0x20)`: 32 random bytes, Curve25519-clamped, X25519 ephemeral private scalar |
| 2 | ephemeral public = scalar * base point |
| 3 | X25519 ECDH with the server public key (`WASafeDepsCryptoInputSetServerPublicKey`); scalar zeroized |
| 4 | `mbedtls_gcm_setkey` / `crypt_and_tag` over the signal data (input capped `< 0x2801` = 10241 B) under a key derived from the shared secret |
| 5 | output `ephemeral_pub ‖ AES-GCM ciphertext+tag`, base64: the value `WASafeSignalsGetBase64EncodedData` returns |

Yaşam döngüsü: `WASafeSignalsCreate`, `Configure(detectionType)`, `Prepare`, `GetBase64EncodedData`, `Release`; `libwhatsapp.so`, `libwasafe.so`'yu `dlsym` ile çözer ve `WAIntegrityPrepareSafeSignals(WASafeDetectionType)` olarak sarar.

### 12.2 Sürüm başına

| Öğe | 2.26.36.1 / 2.26.41.6 | 2.27.2.2 | Katman |
|------|----------------------|----------|------|
| `libwasafe.so` `Prepare` | stub, stores `0x1092` | 0x444-byte function, bitmask argument, 14 strings decoded, 10 checks (system-property comparisons `0x564d01` to `0x564d07`, three `stat()` probes `0x564d08` to `0x564d0a`); high half `0x564d` = ASCII "VM" read as emulator markers | `found` (structure), `inferred` (meaning) |
| `libwasafe.so` size | 12,960 B (2.26.49.6) | 21,608 B | `found` |
| `libwasafedeps.so` | | 15,384 B, same sha256 as 2.26.49.6 | `found` |
| Server public key | 32-byte constant | byte-identical (sha256 prefix `eb99a0d5`), file offset `0xe4b` | `found` |
| KDF shared secret to AES key, GCM nonce derivation | | | `unknown` |
| Signal content, `WASafeDetectionType` values, property names and paths (encrypted at rest) | | | `unknown` |

Java'dan görünen build id sabiti (`jnidispatchI(5)`, WAM attribute 15611) uygulama build id'sidir (2.27.2.2'de `0x441bd5d0`), bir WASafe değeri değildir (found).

Araç: `waffle_token` yalnızca base64 blob'u çerçeveler (toplam uzunluk, ephemeral public key olduğu varsayılan ilk 32 byte, kalan uzunluk); sunucu private key'i (sunucu tarafında tutulur, istemcide yoktur) ve KDF olmadan decrypt edemez.

---

## 13. syncd (app state) key'leri

| Öğe | Değer | Tier |
|------|-------|------|
| Mutation keys | `HKDF-SHA256(ikm = syncKey(32), salt = 32 x 0x00, info = "WhatsApp Mutation Keys", L = 160)` (label in `X/QRv`, 2.27.2.2) | `found` |
| Split | 0-31 index key (HMAC-SHA256); 32-63 value key (AES-256-CBC); 64-95 value MAC key (HMAC-SHA512); 96-127 snapshot MAC key; 128-159 patch MAC key | `found` |
| Record | `iv(16) ‖ AES-CBC ciphertext ‖ valueMac(32)`; `valueMac = HMAC-SHA512(valueMacKey, op ‖ keyId(6) ‖ iv ‖ ct ‖ len8)[0:32]` (`op` 0x01 SET, 0x02 REMOVE); `indexMac = HMAC-SHA256(indexKey, UTF8(index))` | `found` |
| LT-Hash | 128 bytes = 64 little-endian u16 lanes; `expanded = HKDF-SHA256(ikm = valueMac, salt = 32 x 0x00, info = "WhatsApp Patch Integrity", L = 128)`; add or subtract lanes mod 2^16 | `found` |
| MACs | `snapshotMac = HMAC-SHA256(snapshotKey, ltHash ‖ version8 ‖ collection)`; `patchMac = HMAC-SHA256(patchKey, snapshotMac ‖ valueMacs ‖ version8 ‖ collection)` | `found` |
| External blobs | media-style key with info `WhatsApp App State Keys` (section 5.2) | `found` |
| Sync key | random, not derived from Signal keys; shared via app-state key share messages | `found` |

Araç: `wa-decrypt` içinde yok. Ayrıntı: [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) 5, 6.

---

## 14. Çağrı key'leri

| Öğe | Değer | Tier |
|------|-------|------|
| Call key | 32 random bytes, delivered per device inside a Signal-encrypted `Message` (`call.callKey` field **1**) in `<enc v type="msg" or "pkmsg">`; `session_type="pq"` marks a PQ Signal session | `found` |
| `generateE2EKeysV2` | `HKDF-SHA256(salt = 32 x 0x00, ikm = callKey, info = engine string, L = 46)` (`E2E_EXTENDED_V2_KEY_LENGTH`) | `found` |
| `getSecureSsrc` | HKDF-SHA256 to 4 bytes | `found` |
| Engine labels | `e2e sframe key`, `hbh srtp key`, `uplink hbh srtcp key`, `downlink hbh srtcp key`, `warp auth key`; 2.27.2.2 adds `e2e sframe key hbh dc`, `warp auth salt` (`derive_and_update_warp_mi_keys` no longer found) | `found` (strings), `inferred` (roles) |
| Rekey | `enc_rekey` v2 unicast / fanout re-encrypts the raw key per device; v3 payload repeated `RekeyKeyEntry`, keygen **3** | `found` (shape), `inferred` (v3 selection) |
| SFrame base key (Web / Desktop, Cobalt reimplementation, research archive note) | `HKDF-SHA256(ikm = rawKey[16:32], salt = rawKey[0:16], info = "e2e sframe key" + device-qualified JID, L = 32)`; keygen must be 2 | `inferred` (Android native not read) |
| SRTP master (same source) | `HKDF-SHA256(ikm = rawKey, salt = 32 x 0x00, info = deviceJid, L = 30)` = 16 B key + 14 B salt | `inferred` |
| Hop-by-hop keys (same source) | from the relay `<hbh_key>` (30 B): `chainSalt = HKDF(ikm = key[0:14], salt = 32 x 0x00, info = "<label> salt", 32)`, `master = HKDF(ikm = key[14:30], salt = chainSalt, info = "<label> key", L)` | `inferred` |
| 46-byte layout, exact Android `info` strings, SFrame / hop-by-hop chains | native, not decompiled | `unknown` |

Araç: `call_keys` genel amaçlı bir HKDF-SHA256 expander'dır (`derive(shared_secret, info, length, salt)`); label içermez ve decrypt etmez. Bir çağrıyı decrypt ettiğini asla iddia etmeyin.

---

## 15. crypt15 yedeği

| Öğe | Değer | Tier |
|------|-------|------|
| File prefix | delimited protobuf `BackupPrefix`: `key_type_deprecated` 1, `wa_provided_key_data` 2, `e2ee_key_data` 3, `backup_metadata` 4, `passkey_encryption_metadata` 5, `key_type_new` 6; key types `WA_PROVIDED` 0, `E2EE_DEPRECATED` 1, `E2EE_PASSWORD` 2, `E2EE_ENCRYPTION_KEY` 3, `E2EE_PASSKEY` 4 | `found` (2.26.41.6) |
| Key files | `encrypted_backup.key` (32 B root key), `encrypted_backup.key_id`, `password_data.key`, `passkey_data.key`, `vault_backup.key` (32 B), `prf_derived_root_key.key`, `secret_code.key` | `found` (names, sizes), `unknown` (contents of the last two) |
| Label | ASCII `backup encryption` as static bytes (`X/1PF`, 2.27.2.2) | `found` |
| Tool scheme | `key = HKDF-SHA256(rootKey, 32, salt = 32 x 0x00, info = "backup encryption\x01")`; AES-256-GCM over zlib(sqlite); 16-byte IV taken from the end of the length-prefixed header | `inferred` (public scheme as encoded in the tool) |
| Cipher / KDF / MAC layout of the ciphertext in this APK | not read | `unknown` |
| Password-protected backups | key type `E2EE_PASSWORD` exists; the `encb/` OPAQUE flow (section 10) returns a backup key via `backupKeyData_` / `opaqueChallenge_` proto fields; how that key relates to the crypt15 root key is not traced | `found` (key type, fields), `unknown` (relation) |

Olası araç hatası (`inferred`, `crypto.hkdf_expand` okumasından): araç label'ı sondaki `\x01` ile HKDF `info` olarak geçirir ve genel expand sayaç byte'ı `0x01`'i tekrar ekler. 2.27.2.2 literal'inde `\x01` yoktur; bu da `\x01`'in elle yazılmış tek bloklu bir HKDF'nin expand sayacı olduğu okumasıyla uyuşur. Gerçek bir yedeğe karşı test edilmedi; `crypt15` bu nedenle `partial`'dır.

Araç: `crypt15` çağıranın 32-byte root key'ini ve dosya başına `iv` / `header_len` değerlerini gerektirir.

---

## 16. Label envanteri

| Label / info / salt | Yapı | Uzunluk | Bölüm |
|---------------------|--------------|--------|---------|
| `WhatsApp <Type> Keys`, `Group History` | media HKDF | 80 | 5.2 |
| `non-e2ee-media-key` | non-E2EE media key | 32 | 5.3 |
| `<id><senderJid><modifierJid><useCase>` | message-secret key | 32 | 4.1 |
| `Bot Message` | WASA stage 1 | 32 | 4.4 |
| `WhatsApp Mutation Keys` | syncd keys | 160 | 13 |
| `WhatsApp Patch Integrity` | LT-Hash lane expansion | 128 | 13 |
| `link_code_pairing_key_bundle_encryption_key` | pairing bundle key | 32 | 7.2 |
| `adv_secret` | pairing secret | 32 | 7.2 |
| `shortcake-passkey-handoff-v1` | handoff HMAC key | 32 | 7.2 |
| `WA_TETHERED_*_V1` (7 labels) | Shortcake | n/a | 9 |
| `VOPRF06-HashToGroup-`, `VOPRF06-Finalize-`, `OPAQUE_PBKDF2_SALT` | OPAQUE | 64 | 10 |
| `OPRFV1-<ver>-<suite>` contexts | ACS DLEQ | n/a | 11 |
| `backup encryption` (+ `\x01` in the tool) | crypt15 | 32 | 15 |
| `e2e sframe key`, `hbh srtp key`, `warp auth key` | call engine | n/a | 14 |
| `Canonical Ent Companion Nonce Encrypt` | canonical companion nonce | unknown | 7.2 |
| Noise pattern names | Noise state init | 32 | 6.1 |

---

## 17. Araçlar: `Tools/wa-decrypt`

### 17.1 Registry (research archive, 8 scheme)

| Scheme | Durum | Yön | Çağıranın sağlaması gereken girdiler | Gerçek yakalanmış veriyi decrypt eder mi? |
|--------|--------|-----------|-----------------------------|------------------------------|
| `pwd_wa11` | implemented | encrypt, decrypt | server RSA public key + `key_id` / private key | decrypt only for self-made blobs (server private key) |
| `message_secret` | implemented | encrypt, decrypt | `message_secret`, `original_message_id`, `iv`, optional `aad` | only with the workaround in 17.2 |
| `media_enc` | implemented | decrypt | `media_key`, `media_type` | yes, with the caveats in 17.3 |
| `acs_token` | implemented | parse | `acs_token_*.xml` | parse only |
| `crypt15` | partial | decrypt | 32-byte root key, optional `iv`, `header_len` | untested on a real file |
| `call_keys` | partial | HKDF helper | secret, `info`, `length` | no |
| `waffle_token` | stub | frame | token base64 | no |
| `opaque` | stub | none | none | no |

Arayüzler: Python CLI (`wa_decrypt.cli list | info | run`), kütüphane (`load_schemes()`), `messageSecret`, `media`, `pwdWa11`, `hkdf` için JS portu `js/wa-decrypt.mjs`. `--version` / `--detect`, `params_by_version`'ı seçer; bilinmeyen gelecek sürümler bilinen en yeni parametrelere düşer. Testler: 6 geçer (HKDF RFC 5869 vektörü, message-secret, `pwd_wa11` PKCS1 + OAEP, media round trip'leri, gerçek `acs_token` ayrıştırma, sürüm çözümleme), 2026-12-31'de çalıştırıldı. Hepsi kendi içinde tutarlılık testleridir; hiçbiri yakalanmış bir WhatsApp blob'u kullanmaz.

### 17.2 `message_secret`: info string basitleştirilmiş

Uygulama dört bileşenli bir info ile türetir (bölüm 4.1). Aracın `derive_key`'i `info = original_message_id` alır (+ `decrypt` ve `encrypt`'in geçirmediği isteğe bağlı `info_extra`). Gerçek bir istemciden gelen blob bu yüzden yalnızca çağıran **tüm birleştirilmiş info string'ini** `original_message_id` olarak geçirirse decrypt edilir (`message_secret.py` okumasından inferred: değer UTF-8 kodlanır ve değişmeden info olarak kullanılır; test edilmedi). Poll Vote ve Event Response ayrıca `aad` = `targetId ‖ 0x00 ‖ modifier` gerektirir. README'deki "info=originalMessageId" satırı basitleştirmedir, uygulama davranışı değildir. Tam yapı için research archive'in kendi katmanı `found`'dır (2.26.35.8, 2.27.2.2); araç round trip'i yalnızca yerel vektör için `tested` katmanındadır.

### 17.3 `media_enc`: uygulamadan farklar

| Öğe | Uygulama (`found`) | Araç |
|------|---------------|------|
| HKDF length | 80 bytes (`iv` 16, cipher 32, mac 32) | 112 bytes; the extra `ref_key` (80 to 112) is unused by the app; the first 80 bytes are identical |
| Thumbnail info | `thumbnail-image` uses `WhatsApp Image Thumbnail Keys` | `APP_INFO["thumbnail-image"]` = `WhatsApp Image Keys` (mismatch; wrong key for thumbnails) |
| Types | 19 info groups (section 5.2) | 6 media types only |
| MAC | `HMAC-SHA256(macKey, iv ‖ ciphertext)[0:10]` | same |

---

## 18. Notlar / sınırlar

### 18.1 Kapsam

| Öğe | Not |
|------|------|
| Method | static only (smali, extracted proto, `strings` / `nm`, Ghidra decompiles from the research archive); no traffic interception, nothing run against a live server |
| Secrets | none reproduced; the pinned Noise root and the WASafe server key are referenced by property only, embedded values by identity (sha256 prefix) |
| Build | consumer `com.whatsapp` 2.27.2.2; Business `com.whatsapp.w4b` not checked for any construction here |
| Obfuscation | all class ids are build-specific; resolve by string or behavior |
| Research archive tiers | where the research archive says `inferred`, this report says `inferred`; the research archive registry summaries were corrected against the detail reports (sections 10, 17) |
| Not re-verified in this pass | algorithm bodies carried from 2.26.36.1 / 2.26.41.6 (PKCS1 layout, Noise mix order, link-code steps, syncd record layout, WASafe envelope); only the literals listed in 1.3 were re-checked in 2.27.2.2 |
| Not covered | Baileys / whatsmeow comparison and the status of Baileys PR 2690 (external, not checked) |

### 18.2 Bilinmeyen / doğrulanmamış

| # | Öğe | Neden açık |
|---|------|----------|
| U1 | OPAQUE ciphersuite id, KE1 / KE2 / KE3 and registration-record layouts, AKE variant, envelope contents | native state machine not decompiled |
| U2 | Which VOPRF library OPAQUE calls (libsignal VOPRF06 vs ACS libs) | no call site traced; VOPRF06 binding is inferred |
| U3 | Which OPAQUE stack serves a live login (`libwhatsapp.so` vs Vesta / `opaque-ke`) | both present |
| U4 | PBKDF2 iteration count (`100000` is inferred from a Java argument) | caller argument, not a constant in the native function |
| U5 | WAFFLE KDF from X25519 shared secret to AES key, GCM nonce derivation | not recovered from the decompile |
| U6 | WASafe server public key rotation, signal contents, `WASafeDetectionType` values, property and file names (encrypted at rest) | strings protected, no runtime |
| U7 | Shortcake transcript, AEAD, KEM-secret mixing | monomorphized Rust, needs a live hook |
| U8 | Shortcake `selectedSuite` consumer and the meaning of `XWING` | no reader found; reading inferred |
| U9 | Call key layouts (46 B), Android `info` strings, SFrame and hop-by-hop chains | native, undecompiled; Cobalt chains are Android-unverified |
| U10 | crypt15 ciphertext layout in the APK, header offsets, the `\x01` handling in the tool | cipher layout not read; tool never run on a real file |
| U11 | `Report Token` derivation (native) and the byte-level GCM routine | native body not read |
| U12 | Media HKDF call site and length argument in 2.27.2.2; `non-e2ee-media-key` consumers and flag **24661** call site | not re-located |
| U13 | Whether the ADV chain calls `oxidized-curve25519` or the Java provider | call site not traced |
| U14 | Live key size of the `#PWD_WA` RSA key (2048 vs 4096) | research archive note is internally inconsistent; no live fetch |
| U15 | Noise: PQ key derivation, IK resume transcript, TLV placement inside `ServerHello.payload` in 2.27.2.2 | not re-verified |
| U16 | `Canonical Ent Companion Nonce Encrypt` construction | label only |
| U17 | `#PWD_WAFFLE:12` blob layout and role | strings only |
| U18 | `message_secret` workaround in 17.2 and the `thumbnail-image` mismatch in 17.3 | derived from reading the tool, no test with captured data |
