# WhatsApp Crypto Constructions Catalog — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** Catalog of the cryptographic constructions documented in the research archive (`#PWD_WA:11` envelope, message-secret HKDF use cases, media keys, Noise transport, link-code wrap and `adv_secret`, ADV signatures, Shortcake, OPAQUE / VOPRF, ACS tokens, WAFFLE / WASafe, syncd keys, call keys, crypt15 backup), with inputs, KDF / cipher / MAC parameters, what `Tools/wa-decrypt` can decrypt, and the evidence tier of each

---

## 1. Overview

This report is an index of constructions, not a protocol write-up: each row points to the report that holds the full analysis and restates only the primitives, labels and sizes. Everything is static analysis (smali, proto extraction, native strings, Ghidra / `nm` on shipped `.so`); nothing here was observed on live traffic. `Tools/wa-decrypt` round-trip tests are local deterministic vectors (tier `tested` for the local vector only, never against a live server).

### 1.1 Constructions at a glance

| # | Construction | Family | Primitives | Detail report | `wa-decrypt` scheme | Tier |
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

Numbers in the first column are the section numbers of this report. Section 2 gives the shared building blocks, 16 the label inventory, 17 the tooling in detail, 18 the limits.

### 1.2 What is not a construction in this catalog

| Item | Where it is covered |
|------|---------------------|
| Signal pairwise sessions, sender keys, PQ session upgrade (`<enc session_type="pq">`, `kyber_prekeys`, `fast_ratchet_sender_keys` in `axolotl.db`) | schema in [WA_LOCAL_STORAGE.md](./WA_LOCAL_STORAGE.md); not decomposed here (no research archive `crypto_schemes` entry) |
| Tigon / DGW transport | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) 13 |
| Keystore key attestation ("blacknoise"), Play Integrity | [WA_CLIENT_INTEGRITY.md](./WA_CLIENT_INTEGRITY.md) 2, 3 (signing, not an encryption scheme) |
| Scheduled-message reveal key (`conditionalRevealMessage`) | [WA_MESSAGE_SECRETS.md](./WA_MESSAGE_SECRETS.md) 14: random reveal key, not the message-secret HKDF |
| Private Processing / `libohai.so` | [WA_NATIVE_LIBS.md](./WA_NATIVE_LIBS.md) |

### 1.3 Version basis

| Construction | Newest version the claims were checked against | How |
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

Obfuscated class ids rotate per build; every id below carries its version.

---

## 2. Shared building blocks

| Block | Parameters | Where used | Tier |
|-------|------------|------------|------|
| HKDF-SHA256, app helper | extract = `HMAC-SHA256(salt, ikm)`; expand = RFC 5869 loop with one-byte counter; salt is **32 zero bytes** unless stated; `info` raw bytes | message secret, media, syncd, Noise (`mixKey`), pairing, call keys | `found` |
| HKDF helper class | `AbstractC38961i0.A00` (2.26.41.6); `1l8.A00` (2.27.2.2, `EQf.A02` calls it with length 32) | | `found` |
| AES-GCM | native JNI (`WCIAPIGcmAesCreateEncryptedCiphertext`, `...DecryptedPlaintext`, tag-length argument `0x10`) for message secrets; BouncyCastle-style (`C39061iT`) in Noise; `AES/GCM/NoPadding` in `X/H33` for `#PWD_WA` | 12-byte IV, 16-byte tag appended to ciphertext | `found` |
| Curve25519 | `org.whispersystems.curve25519` provider chosen at runtime (`C38851hm.A00("best")`): `calculateSignature`, `verifySignature`, `calculateAgreement`; second native stack `oxidized-curve25519` (Rust, `curve25519-dalek 4.1.3`) | Noise DH, ADV signatures, link code | `found` |
| SHA-512 / PBKDF2 | mbedTLS (`mbedtls_pkcs5_pbkdf2_hmac`, md type `0xb`) in OPAQUE; libsodium `crypto_hash_sha512` in the ACS libs | OPAQUE, ACS | `found` (call shape), `inferred` (md type = SHA-512) |
| RSA | `RSA/ECB/PKCS1Padding` and `RSA/ECB/OAEPWithSHA-256AndMGF1Padding` (both in `X/H33`, 2.27.2.2) | `#PWD_WA` | `found` |

---

## 3. `#PWD_WA:11` password envelope

### 3.1 Parameters (`found`, 2.26.36.1 `C5ZX.A02` / 2.26.41.6 `HOZ.A02`; literal `#PWD_WA:11:` in `X/HE6`, 2.27.2.2)

| Item | Value |
|------|-------|
| Server key fetch | `WaPasswordEncryptionKeyQuery`, doc_id **27318258844468227** (2.26.36.1, schema `whatsapp-android-www`), returns `wa_password_encryption_key { public_key, key_id }`; PEM X.509 SPKI RSA key |
| `epoch` | seconds, from the app clock helper (`AbstractC81703e8.A09` = ms / 1000 in 2.26.36.1); server-time adjustment inferred |
| AES key | 32 random bytes (`KeyGenerator` 256) |
| IV | 12 random bytes |
| AEAD | `AES/GCM/NoPadding`, **no AAD** on this path; output split into `ct` and 16-byte `tag` |
| Key wrap | `RSA/ECB/PKCS1Padding(serverPublicKey, aesKey)`; wrapped length = modulus length (256 B for 2048-bit) |
| `key_id` | 1 byte, must be 1 to 255 |
| Encoding | Base64 flags `URL_SAFE`, `NO_WRAP`, `NO_PADDING` (flag 11) |

### 3.2 Blob layout

| Offset | Size | Field |
|--------|------|-------|
| 0 | 1 | version byte `0x01` |
| 1 | 1 | `key_id` |
| 2 | 12 | IV |
| 14 | 2 | `len(wrapped)`, uint16 little-endian |
| 16 | `len` | RSA-wrapped AES key |
| 16 + `len` | 16 | GCM tag |
| 32 + `len` | n | ciphertext |

String form: `#PWD_WA:11:<epoch>:<base64url-no-pad(blob)>`. `11` is the format version; the version byte inside is `0x01`.

### 3.3 Variants and users

| Variant | Parameters | Tier |
|---------|------------|------|
| PKCS1 (`A02`, via `A08`) | layout above, used for the password | `found` |
| OAEP (`A03` / `A06` in `HOZ`, 2.26.41.6) | RSA-OAEP-SHA-256-MGF1, fixed all-zero GCM IV, AAD required, 2.26.36.1 note says RSA key >= 4096 bit checked here only | `found` |
| `A07` | inverse of `A03`: RSA-OAEP unwrap + AES-GCM decrypt | `found` |
| `#PWD_WAFFLE:12:<ts>:...` | strings in `X/A4l`, `X/ZcH` (2.27.2.2); "WAFFLE-bound password blob" is inferred, semantics not decompiled | `found` (string), `inferred` (role) |

| Consumer | Notes | Tier |
|----------|-------|------|
| Registration second factor | sent as `security_code` (`/v2/security`); server keys on the `#PWD_WA:` prefix; gated by AB-prop 26215 (2.26.36.1) | `found` |
| Canonical create / change (`XfbWaCreatePasswordMutation`, `XfbWaChangePasswordMutation`) | `encrypted_password` variable; `device_id` = Base64(SHA-256(ANDROID_ID)) | `found` |
| Recovery `exchangeNonce` | payload is JSON `{version:1,timestamp,password}` before wrapping | `found` |

Tooling: `pwd_wa11` builds (`--encrypt`) and parses the string; decrypt needs the server RSA **private** key, so it only opens blobs the tool itself built. Round-trip PKCS1 and OAEP are covered by `test_pwd_wa11_roundtrip_pkcs1_and_oaep` (local vector). Inputs the caller must supply: `rsa_public_key` + `key_id` (encrypt), `rsa_private_key` (decrypt).

Discrepancy (unresolved): the 2.26.36.1 research archive note says the key is a 4096-bit key and also shows 256-byte wrapped keys "for the live 2048-bit key"; 256 B corresponds to a 2048-bit modulus. Live key size is `unknown`. The PKCS1 path does not check the modulus size (2.26.41.6 `HOZ.A06` is the only size check).

---

## 4. Message-secret HKDF use cases

### 4.1 Derivation (`found`, 2.26.35.8; structure re-confirmed 2.27.2.2 in `EQf.A02`)

```
info = UTF8(originalMessageId) ‖ UTF8(originalMessageSender.raw) ‖ UTF8(modifier.raw) ‖ UTF8(useCase)
prk  = HMAC-SHA256(key = 32 x 0x00, data = messageSecret)
key  = HMAC-SHA256(key = prk, data = info ‖ 0x01)        // HKDF-SHA256, L = 32, one block
```

No separators between the four components. JIDs are user (non-device) form; whether the helper strips devices is decided by callers (not re-checked in 2.27.2.2). Sender and modifier may be phone-number JIDs or LIDs; receivers without a mapping may try both candidates and let GCM authentication decide.

### 4.2 Parameters

| Item | Value | Tier |
|------|-------|------|
| Secret | 32 bytes (`invalid message_secret secretSize` otherwise, `EPi.A01`, 2.27.2.2) | `found` |
| IV | 12 bytes (`invalid encIv ivSize`) | `found` |
| Tag | 16 bytes appended (tag-length arg `0x10` to `JniBridge.WCIAPIGcmAesCreateDecryptedPlaintext`) | `found` |
| Cipher | AES-256-GCM, native; byte-level native routine not read | `found` (call), `unknown` (native body) |
| Output | `(encIv, encPayload, targetMessageKey)` | `found` |

### 4.3 Use cases

| Use-case string | Carrier (field in `Message`) | AAD | Gate | Tier |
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

`secretEncryptedMessage` fields: `targetMessageKey` **1**, `encPayload` **2**, `encIv` **3**, `secretEncType` **4**; type value 3 does not exist (2.27.2.2 enum `Ddk` maps 0, 1, 2, 4, 5). Nested `secretEncryptedMessage` is rejected and the resulting message key must equal the outer key (2.27.2.2 `EoZ`).

### 4.4 WASA (bot) two-stage derivation (`found`, 2.27.2.2 `EQf.A02` WASA branch)

```
k1  = HKDF-SHA256(secret, salt = 32 x 0x00, info = "Bot Message", L = 32)
key = HKDF-SHA256(k1,     salt = 32 x 0x00, info = id ‖ jidA.raw ‖ jidB.raw, L = 32)
```

`jidB` must be a user JID (`WASA info jid must be a UserJid (hatch_jid)`). Native counterpart `WcmBotMessageSecretAPICreateWithMessageSecret` (inferred role).

### 4.5 Classes (2.27.2.2, rotate every build)

| Role | 2.26.41.6 | 2.27.2.2 |
|------|-----------|----------|
| Derivation incl. WASA | `AbstractC33322EfC.A02` | `EQf` |
| Decrypt helper / AAD selection | `C33285Eeb.A04` | `EPi` |
| Encrypt path | `C33285Eeb.A03` | `FB2` |
| Edits (`secretEncryptedMessage`) | `F3Y` | `EoZ` |
| `SecretEncType` enum | `E2Q` | `Ddk` |

Tooling: `message_secret` (see 17.2 for the info-string limit). Caller supplies the 32-byte `message_secret` (from the original message's `MessageContextInfo`), the IV and the info components; the tool never extracts secrets.

---

## 5. Media keys

### 5.1 Derivation (`found`, 2.26.41.6; 2.27.2.2 `X/H2g.A01` still guards length `0x50` and slices 16 / 32 / 32)

```
mediaKey   = 32 random bytes (SecureRandom)
okm        = HKDF-SHA256(ikm = mediaKey, salt = 32 x 0x00, info = MmsType.info, L = 80)
iv         = okm[0:16]     cipherKey = okm[16:48]     macKey = okm[48:80]
ciphertext = AES-256-CBC/PKCS5(cipherKey, iv, plaintext)
mac        = HMAC-SHA256(macKey, iv ‖ ciphertext)[0:10]
file       = ciphertext ‖ mac                       // length = floor(n/16)*16 + 16 + 10
fileSha256 = SHA-256(plaintext)      fileEncSha256 = SHA-256(ciphertext ‖ mac)
```

Key reuse window: `172800000 ms + nextInt(86400000)` (2 to 3 days). Ranged decrypt: when the range start is not 0, the first 16 bytes read are the IV; inner chunks `AES/CBC/NoPadding`, last chunk PKCS#5 (inferred from cipher selection).

### 5.2 HKDF info strings (`found`, `MmsType`; 2.27.2.2 table in `X/0m9`, 15 `WhatsApp ... Keys` contexts plus `Group History`)

| Info | Used for |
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

### 5.3 Non-E2EE media key (`found`, `X/Gs1`, 2.27.2.2)

```
nonE2eeKey = HKDF(e2eeKey, salt = 32 x 0x00, info = "non-e2ee-media-key", L = 32)
```

`ContextInfo.mediaDomainInfo` field **74**: `mediaKeyDomain` **1** (0 unknown, 1 E2EE, 2 NON_E2EE), `e2eeMediaKey` **2**. Check gated by flag **24661** (call site not found in 2.27.2.2: unknown). Which products use the NON_E2EE domain: unknown.

Tooling: `media_enc` decrypts a downloaded `.enc` given `media_key` and `media_type` (see 17.3 for two differences from the app).

---

## 6. Noise transport

### 6.1 Parameters (`found`, 2.26.41.6; the 12 pattern strings re-seen in `X/1l2`, 2.27.2.2)

| Item | Value |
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

### 6.2 XX sequence

| # | Direction | State operations |
|---|-----------|------------------|
| 1 | C to S: ClientHello (ephemeral) | `mixHash(e_c)` |
| 2 | S to C: ServerHello (ephemeral, static, payload) | `mixHash(e_s)`, `mixKey(DH(e_c, e_s))`, decrypt static, `mixKey(DH(e_c, s_s))`, decrypt cert chain |
| 3 | local | leaf key must equal `s_s` |
| 4 | C to S: ClientFinish (static, payload) | encrypt `s_c`, `mixKey(DH(s_c, e_s))`, encrypt ClientPayload |
| 5 | local | `split()`, both counters 0 |

PQ steps: encapsulation ciphertext goes through `mixHash`, the shared secret through `mixKey` (found structure, wire placement of the TLVs not decoded). `static_pq_key` (base64) in `<success>` is read only for variant `IKKEM_FS`. Resume (IK) and fallback transcripts are inferred from the standard Noise fallback modifier.

Tooling: none. A passive capture cannot be decrypted with the registry; the session keys exist only inside the handshake.

---

## 7. Link-code wrap and `adv_secret`

### 7.1 Link code and wrap (`found`, 2.26.41.6 `K1T`; label strings in `X/RQr`, `X/17f`, 2.27.2.2)

| Step | Parameters |
|------|------------|
| Code | 5 random bytes encoded as 8 chars of 5 bits, alphabet `123456789ABCDEFGHJKLMNPQRSTVWXYZ` (32 symbols) |
| Code to key | PBKDF2-HMAC-SHA256, **131072** iterations, 256-bit output, password = code characters, salt = first 32 bytes of the wrapped blob |
| Wrapped ephemeral key | `[salt 32 ‖ IV 16 ‖ AES-256-CTR ciphertext]`, plaintext = 32-byte X25519 public key, minimum length 48 |
| Primary reply | own ephemeral X25519 key wrapped the same way (fresh salt and IV, same code) |

### 7.2 Key bundle and `adv_secret` (`found`, `KYB` case 0 / `K1T.A03`, 2.26.41.6)

| Step | Parameters |
|------|------------|
| `eph` | `X25519(primary ephemeral priv, companion ephemeral pub)` |
| Bundle | `[salt 32 ‖ nonce 12 ‖ AES-256-GCM ciphertext+tag]`, minimum 44 bytes |
| Bundle key | `HKDF-SHA256(salt = bundle salt, ikm = eph, info = "link_code_pairing_key_bundle_encryption_key", L = 32)` |
| Bundle plaintext | `companion identity pub (32) ‖ primary identity pub (32) ‖ random (32)` |
| `adv_secret` | `HKDF-SHA256(salt = 32 x 0x00, ikm = eph ‖ X25519(primary identity priv, companion identity pub) ‖ random, info = "adv_secret", L = 32)` |
| Handoff key | `HKDF(adv_secret, info = "shortcake-passkey-handoff-v1")`, 32 B, held in `PairingHandoffKeyHolder`; used as the HMAC key of `pairing_handoff_proof` (`X/Qn0`, 2.27.2.2) |

The QR path carries `adv_secret` as base64 QR field **4** (companion-generated; see [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 3). It is the HMAC key of the ADV wrapper (`ADVSignedDeviceIdentityHMAC`, `HmacSHA256`; found); hosted accounts prepend prefix `06 05` to the MAC data.

A separate label `Canonical Ent Companion Nonce Encrypt` (`QzP`, 2.27.2.2) is present for canonical-user companion registration; its construction was not traced (unknown).

Tooling: none.

---

## 8. ADV signatures

### 8.1 Prefixes (`found`, 2.26.41.6 `AbstractC051108f`)

| Prefix | Signs | Signer |
|--------|-------|--------|
| `06 00` | account signature: `prefix ‖ details ‖ companion identity pub` | primary identity key |
| `06 05` | hosted account signature; also prepended to hosted HMAC data | primary identity key / adv secret |
| `06 01` | device signature: `prefix ‖ details ‖ companion identity pub ‖ accountSignatureKey` | companion identity key |
| `06 06` | hosted device signature | companion identity key |
| `06 02` | `ADVSignedKeyIndexList`: `prefix ‖ details` | primary identity key |
| `06 07` | non-E2EE ("hybrid") attestation (`AeaUtils`) | primary identity key |

Keys: 32 bytes with type byte `5`; signatures 64 bytes; HMAC `HmacSHA256`. Proto messages: `ADVDeviceIdentity` (`rawId` 1, `timestamp` 2, `keyIndex` 3, `accountType` 4, `deviceType` 5), `ADVSignedDeviceIdentity` (`details` 1, `accountSignatureKey` 2, `accountSignature` 3, `deviceSignature` 4), `ADVSignedDeviceIdentityHMAC` (`details` 1, `hmac` 2, `accountType` 3), `ADVKeyIndexList`, `ADVSignedKeyIndexList`. Account types: E2EE 0, HOSTED 1, NON_E2EE 2.

### 8.2 Algorithm

| Claim | Evidence | Tier |
|-------|----------|------|
| Java-side signer is the Signal curve25519 provider (`calculateSignature(random 64 B, priv, msg)`) | `C38851hm.A00("best")` | `found` |
| Native `oxidized-curve25519` implements XEdDSA (`src/xeddsa.rs`), VRF (`vrf.rs`), Elligator2 (`elligator.rs`) over `curve25519-dalek 4.1.3` | Rust source-path strings, 2.26.36.1 `libwhatsapp.so`; moved to `librust.so` / `libwhatsappmerged.so` by 2.26.49.6; 2.27.2.2 `librust.so` has `liboxidized_curve25519_jni.so` and `VEdDSA_25519_SHA512_Elligator2` | `found` |
| The ADV chain specifically calls `oxidized-curve25519` | call site not traced | `inferred` |
| Timestamp rule: `ts = max(srv if abs(srv - now) <= 86400 else now, last + 1)`, monotonic per account | `C24270w6.A00` | `found` |

Verification order on the wire: primary key known, companion key parses, account signature, device signature, key-index list signature and timestamp consistency ([WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 5.5). Tooling: none.

---

## 9. Shortcake (tethered linking, CRSC v3)

| Item | Value | Tier |
|------|-------|------|
| KEM | ML-KEM-768: public key 1184 B (`0x4a0`), ciphertext 1088 B (`0x440`), shared secret 32 B; `ShortcakeJni` constants `PRIVATE_KEY_SIZE = 0x40`, `SAS_SIZE = 0x20`, `SESSION_KEY_SIZE = 0x20`, `MESSAGE_TWO_SIZE = 0x482`, `RESPONDER_STATE_SIZE = 0x985` (2.27.2.2) | `found` |
| Hybrid | `hnEpoch1EphPub` (classical ephemeral) next to `hnMlkemPub` (ML-KEM-768) in the bootstrap envelope: classical ECDH plus PQ KEM | `found` (fields), `inferred` (combination) |
| Suite | `CompanionEphemeralIdentity.offeredSuite` **4** enum `XWING = 1`; primary writes `XWING` into `selectedSuite` **3**; "X-Wing hybrid KEM" as the meaning is inferred (2.27.2.2) | `found` (field), `inferred` (meaning) |
| CRSC v3 PQ messages | `shortcakeMessage1` size-checked `0x4e2` (1250 B); `shortcakeMessage2` `0x482` (1154 B); `ShortcakePqJni` natives `nativeInitiatorStart/Finish`, `nativeResponderStart/Finish`, `nativeCheckMessageOne/Two`, `nativeFree`; status `OK 0`, -1 decode, -2 length, -3 empty AAD, -4 start, -5 commitment mismatch, -6 handle, -7 finish | `found` |
| Native crate | 2.26.36.1: `libwhatsapp.so` with liboqs ML-KEM via libsignal `KEMPublicKey.encapsulateNative`; 2.26.49.6: `librust.so` crate `shortcake-tethered-jni`, `shortcake 0.1.0-pre.4`, `ml-kem 0.3.4` (pure Rust, no `OQS_`); 2.27.2.2: crate `shortcake-jni`, `libshortcake_jni.so`, `shortcake 0.1.0-pre.5` | `found` (strings) |
| HKDF context labels (`X/ZBi`, 2.27.2.2; all seven re-found) | `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_V1`, `WA_TETHERED_EPOCH1_HN_KEY_POP_V1`, `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_HASH_V1`, `WA_TETHERED_EPOCH1_PRIMARY_FINISH_V1`, `WA_TETHERED_EPOCH1_WA_KEY_POP_V1`, `WA_TETHERED_EPOCH1_HYBRID_KX_V1`, `WA_TETHERED_LINK_IDENTITY_CONTEXT_V1` | `found` |
| Handshake transcript, AEAD, how the KEM secret is mixed | Rust code, not transcribed | `unknown` |
| Epoch rotation / migration ("shadow" records) | strings `Migration epoch mismatch`, `Migration shadow serial mismatch`, `Invalid migration frame version`; role is inferred | `found` (strings), `inferred` (role) |

The libsignal PQXDH KEM path still uses liboqs (2.26.49.6 and later); only Shortcake left it. Tooling: none (needs a live hook of `nativeResponderStart/Finish` to capture the byte transcript).

---

## 10. OPAQUE (WES) and the VOPRF-06 tags

### 10.1 What is present

| Item | Value | Tier |
|------|-------|------|
| State machine | `WESOpaqueClientRegistration{Start,Finish}Result`, `...State`, `WESOpaqueClientLogin{Start,Finish}Result`, `...State` in `libwhatsapp.so` (re-confirmed 2.27.2.2) | `found` |
| OPRF tags | `VOPRF06-HashToGroup-`, `VOPRF06-Finalize-`: draft-irtf-cfrg-voprf-06; ciphersuite id appended at runtime not captured | `found` (tags), `unknown` (suite id) |
| Hash | SHA-512 (mbedTLS init / update / finish in the hash-to-group and finalize functions) | `found` |
| KSF | `mbedtls_pkcs5_pbkdf2_hmac`: password = 64-byte OPRF output, salt = ASCII `OPAQUE_PBKDF2_SALT` (18 bytes), derived length 64, md type `0xb` (SHA-512 in mbedTLS 3.6 numbering, inferred), iteration count a caller argument | `found` (shape), `inferred` (hash) |
| Post-KSF | `mbedtls_hkdf_extract` + three `mbedtls_hkdf_expand` (md type `0xb`) | `found` |
| Second stack | `com/facebook/vesta/VestaClient` to `libvesta_client_jni.so`, vendored `opaque-ke` in `librust.so` | `found`; which stack serves a live login is `unknown` |

### 10.2 Who calls it

| Question | Finding | Tier |
|----------|---------|------|
| Does the account password use OPAQUE? | No: the password path builds `#PWD_WA:11` (section 3); `SetPasswordMutation` / `CheckPasswordMutation` have no call site | `found` (absence in the paths read) |
| Java caller of the native state machine | encrypted-backup protocol (log prefix `encb/`): `EncBackupViewModel`, IQs `sendInitRegIq`, `sendBeginRegIq`, `sendFinishRegIq`, `sendInitLoginIq`, `sendDeleteAccountIq`; native finish calls take `100000` | `found` (Java), `inferred` (binding to `WESOpaque*`, `100000` = PBKDF2 iterations) |
| Begin-login response | Ed25519 verification of `l2` with `l2_sig` and `ed_pub`; fields `count`, `backoff`, `max_attempts` | `found` |
| Which VOPRF lib OPAQUE calls | libsignal `NativeVOPRFExtension` (VOPRF06 tags) vs Meta ACS `libvoprf-*.so`: not traced | `inferred` (VOPRF06) |
| KE1 / KE2 / KE3 and registration-record layouts, AKE variant, envelope contents, export-key / MAC | not decompiled | `unknown` |

Tooling: `opaque` is a stub; no off-device operation exists. Correction carried from the research archive: the registry summary "additive-blinding VOPRF-06 over 25519" mixes two libraries; the additive blinding is in the ACS libs (section 11), the OPAQUE tags are in `libwhatsapp.so`.

---

## 11. ACS anonymous-credential VOPRF

| Item | Value | Tier |
|------|-------|------|
| Libraries | `libvoprf-ed25519.so`, `libvoprf-ristretto.so`, JNI bridge exports `initVoprfBuffer`, `blind`, `unblind`, `unblindBatched`, `computeSharedSecret`, `verifyEd25519`; byte-identical in 2.27.2.2 and 2.26.49.6 except the build-id note | `found` |
| `blind(msg)` (Ed25519) | `r = scalar_random`; `blinded = from_uniform(SHA512(msg)) + r*G` (additive, not RFC 9497 multiplicative) | `found` |
| `blind(msg)` (ristretto) | `blinded = ristretto255_from_hash(SHA-512(msg)) + r*B`; context `"OPRFV1-" 0x01 "-ristretto255-SHA512"` (2.26.49.6) | `found` |
| Unblind / shared secret | unblind `Z - bf*Y`; `computeSharedSecret = SHA-512(message ‖ unblindedSignature)` into a caller-supplied 64-byte buffer (2.26.49.6) | `found` |
| DLEQ | single proof challenge `SHA-512(G ‖ Y ‖ M ‖ Z ‖ t2 ‖ t3)`; batched context `"OPRFV1-" 0x01 "-ed25519-SHA512"`; `verify` = `crypto_sign_verify_detached` | `found` |
| Java consumers | `ACSToken/` code in `X/Z7B`, `X/ZlY`, `X/ZmM` (2.27.2.2) via `com.whatsapp.infra.acs.VoprfEd25519`; libsignal `NativeVOPRFExtension` (`libcurve25519.so`) does blind / unblind; no WhatsApp caller of the `com.facebook.privacy.acs.Voprf*` wrappers | `found` |
| Operations | `WaAcsGetConfig` doc_id **27388182297440754**, `WaAcsIssueCredentials` doc_id **26645395115100537** (assets only; transport not traced) | `found` (ids), `unknown` (use) |
| On-device state | `shared_prefs/acs_token_WA_*.xml`: base64 values `original_token_string`, `shared_secret_string` | `found` |

Tooling: `acs_token` parses the on-device XML into lengths and hex (no decryption: values are base64 at rest, not further encrypted); covered by `test_acs_token_parse_real_device`. The scheme does not touch the VOPRF.

---

## 12. WAFFLE / WASafe integrity token

### 12.1 Envelope (`found`, 2.26.36.1 decompile of `libwasafedeps.so`; library unchanged in 2.27.2.2)

| Step | Operation |
|------|-----------|
| 1 | `mbedtls_ctr_drbg_random(..., 0x20)`: 32 random bytes, Curve25519-clamped, X25519 ephemeral private scalar |
| 2 | ephemeral public = scalar * base point |
| 3 | X25519 ECDH with the server public key (`WASafeDepsCryptoInputSetServerPublicKey`); scalar zeroized |
| 4 | `mbedtls_gcm_setkey` / `crypt_and_tag` over the signal data (input capped `< 0x2801` = 10241 B) under a key derived from the shared secret |
| 5 | output `ephemeral_pub ‖ AES-GCM ciphertext+tag`, base64: the value `WASafeSignalsGetBase64EncodedData` returns |

Lifecycle: `WASafeSignalsCreate`, `Configure(detectionType)`, `Prepare`, `GetBase64EncodedData`, `Release`; `libwhatsapp.so` resolves `libwasafe.so` via `dlsym` and wraps it as `WAIntegrityPrepareSafeSignals(WASafeDetectionType)`.

### 12.2 Per version

| Item | 2.26.36.1 / 2.26.41.6 | 2.27.2.2 | Tier |
|------|----------------------|----------|------|
| `libwasafe.so` `Prepare` | stub, stores `0x1092` | 0x444-byte function, bitmask argument, 14 strings decoded, 10 checks (system-property comparisons `0x564d01` to `0x564d07`, three `stat()` probes `0x564d08` to `0x564d0a`); high half `0x564d` = ASCII "VM" read as emulator markers | `found` (structure), `inferred` (meaning) |
| `libwasafe.so` size | 12,960 B (2.26.49.6) | 21,608 B | `found` |
| `libwasafedeps.so` | | 15,384 B, same sha256 as 2.26.49.6 | `found` |
| Server public key | 32-byte constant | byte-identical (sha256 prefix `eb99a0d5`), file offset `0xe4b` | `found` |
| KDF shared secret to AES key, GCM nonce derivation | | | `unknown` |
| Signal content, `WASafeDetectionType` values, property names and paths (encrypted at rest) | | | `unknown` |

The Java-visible build id constant (`jnidispatchI(5)`, WAM attribute 15611) is the app build id (`0x441bd5d0` in 2.27.2.2), not a WASafe value (found).

Tooling: `waffle_token` only frames the base64 blob (total length, first 32 bytes presumed ephemeral public key, rest length); it cannot decrypt without the server private key (held server side, not in the client) and the KDF.

---

## 13. syncd (app state) keys

| Item | Value | Tier |
|------|-------|------|
| Mutation keys | `HKDF-SHA256(ikm = syncKey(32), salt = 32 x 0x00, info = "WhatsApp Mutation Keys", L = 160)` (label in `X/QRv`, 2.27.2.2) | `found` |
| Split | 0-31 index key (HMAC-SHA256); 32-63 value key (AES-256-CBC); 64-95 value MAC key (HMAC-SHA512); 96-127 snapshot MAC key; 128-159 patch MAC key | `found` |
| Record | `iv(16) ‖ AES-CBC ciphertext ‖ valueMac(32)`; `valueMac = HMAC-SHA512(valueMacKey, op ‖ keyId(6) ‖ iv ‖ ct ‖ len8)[0:32]` (`op` 0x01 SET, 0x02 REMOVE); `indexMac = HMAC-SHA256(indexKey, UTF8(index))` | `found` |
| LT-Hash | 128 bytes = 64 little-endian u16 lanes; `expanded = HKDF-SHA256(ikm = valueMac, salt = 32 x 0x00, info = "WhatsApp Patch Integrity", L = 128)`; add or subtract lanes mod 2^16 | `found` |
| MACs | `snapshotMac = HMAC-SHA256(snapshotKey, ltHash ‖ version8 ‖ collection)`; `patchMac = HMAC-SHA256(patchKey, snapshotMac ‖ valueMacs ‖ version8 ‖ collection)` | `found` |
| External blobs | media-style key with info `WhatsApp App State Keys` (section 5.2) | `found` |
| Sync key | random, not derived from Signal keys; shared via app-state key share messages | `found` |

Tooling: none in `wa-decrypt`. Detail: [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) 5, 6.

---

## 14. Call keys

| Item | Value | Tier |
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

Tooling: `call_keys` is a generic HKDF-SHA256 expander (`derive(shared_secret, info, length, salt)`); it ships no labels and no decrypt. Never claim it decrypts a call.

---

## 15. crypt15 backup

| Item | Value | Tier |
|------|-------|------|
| File prefix | delimited protobuf `BackupPrefix`: `key_type_deprecated` 1, `wa_provided_key_data` 2, `e2ee_key_data` 3, `backup_metadata` 4, `passkey_encryption_metadata` 5, `key_type_new` 6; key types `WA_PROVIDED` 0, `E2EE_DEPRECATED` 1, `E2EE_PASSWORD` 2, `E2EE_ENCRYPTION_KEY` 3, `E2EE_PASSKEY` 4 | `found` (2.26.41.6) |
| Key files | `encrypted_backup.key` (32 B root key), `encrypted_backup.key_id`, `password_data.key`, `passkey_data.key`, `vault_backup.key` (32 B), `prf_derived_root_key.key`, `secret_code.key` | `found` (names, sizes), `unknown` (contents of the last two) |
| Label | ASCII `backup encryption` as static bytes (`X/1PF`, 2.27.2.2) | `found` |
| Tool scheme | `key = HKDF-SHA256(rootKey, 32, salt = 32 x 0x00, info = "backup encryption\x01")`; AES-256-GCM over zlib(sqlite); 16-byte IV taken from the end of the length-prefixed header | `inferred` (public scheme as encoded in the tool) |
| Cipher / KDF / MAC layout of the ciphertext in this APK | not read | `unknown` |
| Password-protected backups | key type `E2EE_PASSWORD` exists; the `encb/` OPAQUE flow (section 10) returns a backup key via `backupKeyData_` / `opaqueChallenge_` proto fields; how that key relates to the crypt15 root key is not traced | `found` (key type, fields), `unknown` (relation) |

Possible tool defect (`inferred`, from reading `crypto.hkdf_expand`): the tool passes the label with a trailing `\x01` as HKDF `info`, and the generic expand appends the counter byte `0x01` again. The 2.27.2.2 literal has no `\x01`, which fits the reading that `\x01` is the expand counter of a hand-rolled single-block HKDF. Not tested against a real backup; `crypt15` is `partial` for that reason.

Tooling: `crypt15` needs the caller's 32-byte root key and, per file, `iv` / `header_len`.

---

## 16. Label inventory

| Label / info / salt | Construction | Length | Section |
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

## 17. Tooling: `Tools/wa-decrypt`

### 17.1 Registry (research archive, 8 schemes)

| Scheme | Status | Direction | Inputs the caller must hold | Decrypts real captured data? |
|--------|--------|-----------|-----------------------------|------------------------------|
| `pwd_wa11` | implemented | encrypt, decrypt | server RSA public key + `key_id` / private key | decrypt only for self-made blobs (server private key) |
| `message_secret` | implemented | encrypt, decrypt | `message_secret`, `original_message_id`, `iv`, optional `aad` | only with the workaround in 17.2 |
| `media_enc` | implemented | decrypt | `media_key`, `media_type` | yes, with the caveats in 17.3 |
| `acs_token` | implemented | parse | `acs_token_*.xml` | parse only |
| `crypt15` | partial | decrypt | 32-byte root key, optional `iv`, `header_len` | untested on a real file |
| `call_keys` | partial | HKDF helper | secret, `info`, `length` | no |
| `waffle_token` | stub | frame | token base64 | no |
| `opaque` | stub | none | none | no |

Interfaces: Python CLI (`wa_decrypt.cli list | info | run`), library (`load_schemes()`), JS port `js/wa-decrypt.mjs` for `messageSecret`, `media`, `pwdWa11`, `hkdf`. `--version` / `--detect` select `params_by_version`; unknown future versions fall back to the newest known parameters. Tests: 6 pass (HKDF RFC 5869 vector, message-secret, `pwd_wa11` PKCS1 + OAEP, media round trips, real `acs_token` parse, version resolution), run on 2026-12-31. All are self-consistency tests; none uses a captured WhatsApp blob.

### 17.2 `message_secret`: info string is simplified

The app derives with a four-component info (section 4.1). The tool's `derive_key` takes `info = original_message_id` (+ an optional `info_extra` that `decrypt` and `encrypt` do not pass). A blob from a real client therefore decrypts only if the caller passes the **entire concatenated info string** as `original_message_id` (inferred from reading `message_secret.py`: the value is UTF-8 encoded and used as info unchanged; untested). Poll Vote and Event Response additionally need `aad` = `targetId ‖ 0x00 ‖ modifier`. The README line "info=originalMessageId" is the simplification, not the app behavior. The research archive's own tier for the full structure is `found` (2.26.35.8, 2.27.2.2); the tool round trip is tier `tested` for the local vector only.

### 17.3 `media_enc`: differences from the app

| Item | App (`found`) | Tool |
|------|---------------|------|
| HKDF length | 80 bytes (`iv` 16, cipher 32, mac 32) | 112 bytes; the extra `ref_key` (80 to 112) is unused by the app; the first 80 bytes are identical |
| Thumbnail info | `thumbnail-image` uses `WhatsApp Image Thumbnail Keys` | `APP_INFO["thumbnail-image"]` = `WhatsApp Image Keys` (mismatch; wrong key for thumbnails) |
| Types | 19 info groups (section 5.2) | 6 media types only |
| MAC | `HMAC-SHA256(macKey, iv ‖ ciphertext)[0:10]` | same |

---

## 18. Notes / limits

### 18.1 Scope

| Item | Note |
|------|------|
| Method | static only (smali, extracted proto, `strings` / `nm`, Ghidra decompiles from the research archive); no traffic interception, nothing run against a live server |
| Secrets | none reproduced; the pinned Noise root and the WASafe server key are referenced by property only, embedded values by identity (sha256 prefix) |
| Build | consumer `com.whatsapp` 2.27.2.2; Business `com.whatsapp.w4b` not checked for any construction here |
| Obfuscation | all class ids are build-specific; resolve by string or behavior |
| Research archive tiers | where the research archive says `inferred`, this report says `inferred`; the research archive registry summaries were corrected against the detail reports (sections 10, 17) |
| Not re-verified in this pass | algorithm bodies carried from 2.26.36.1 / 2.26.41.6 (PKCS1 layout, Noise mix order, link-code steps, syncd record layout, WASafe envelope); only the literals listed in 1.3 were re-checked in 2.27.2.2 |
| Not covered | Baileys / whatsmeow comparison and the status of Baileys PR 2690 (external, not checked) |

### 18.2 Unknown / unverified

| # | Item | Why open |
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
