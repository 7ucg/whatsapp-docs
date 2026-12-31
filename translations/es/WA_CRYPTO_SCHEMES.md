<!-- src-sha1: 84be631690b1d5d376ba94d15d20121977b2014b -->
# WhatsApp Crypto Constructions Catalog — Full RE Report
**Versión:** 2.27.2.2 | **Fecha:** 2026-12-31
**Alcance:** Catálogo de las construcciones criptográficas documentadas en el research archive (envoltorio `#PWD_WA:11`, casos de uso HKDF de message-secret, claves de medios, transporte Noise, wrap del link-code y `adv_secret`, firmas ADV, Shortcake, OPAQUE / VOPRF, tokens ACS, WAFFLE / WASafe, claves syncd, claves de llamada, backup crypt15), con entradas, parámetros KDF / cifrado / MAC, qué puede descifrar `Tools/wa-decrypt` y el nivel de evidencia de cada una

---

## 1. Resumen

Este informe es un índice de construcciones, no una descripción de protocolo: cada fila apunta al informe que contiene el análisis completo y solo repite las primitivas, etiquetas y tamaños. Todo es análisis estático (smali, extracción de proto, cadenas nativas, Ghidra / `nm` sobre los `.so` distribuidos); nada de esto se observó en tráfico real. Las pruebas round-trip de `Tools/wa-decrypt` son vectores locales deterministas (nivel `tested` solo para el vector local, nunca contra un servidor real).

### 1.1 Construcciones de un vistazo

| # | Construcción | Familia | Primitivas | Informe de detalle | Esquema `wa-decrypt` | Tier |
|---|--------------|---------|------------|--------------------|----------------------|------|
| 3 | Envoltorio de contraseña `#PWD_WA:11` | wire, cuenta | wrap RSA-PKCS1 de clave AES-256-GCM | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 5.3 | `pwd_wa11` (implementado) | `found` |
| 4 | Casos de uso de message-secret | wire, extras E2EE | HKDF-SHA256 (salt cero) + AES-256-GCM | [WA_MESSAGE_SECRETS.md](./WA_MESSAGE_SECRETS.md) 3, 4 | `message_secret` (implementado, info simplificado, ver 17.2) | `found` |
| 5 | Claves de medios | wire, medios | HKDF-SHA256 (80 B) + AES-256-CBC + HMAC-SHA256/10 | [WA_MEDIA_UPLOAD.md](./WA_MEDIA_UPLOAD.md) 3 a 5 | `media_enc` (implementado) | `found` |
| 6 | Transporte Noise | wire, chatd | Noise XX / IK (+ variantes ML-KEM-512), AES-GCM, SHA-256 | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) 4 | ninguno | `found` |
| 7 | Wrap del link-code y `adv_secret` | wire, emparejamiento | PBKDF2-HMAC-SHA256, AES-256-CTR, X25519, HKDF, AES-GCM | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 4.3, 4.4 | ninguno | `found` |
| 8 | Firmas ADV | wire, emparejamiento | firmas Curve25519 (XEdDSA), HMAC-SHA256 | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 5 | ninguno | `found` / `inferred` (cableado) |
| 9 | Shortcake (vinculación tethered, CRSC v3) | wire, emparejamiento | híbrido ML-KEM-768 + X25519, etiquetas HKDF, Rust nativo | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 9.3 | ninguno | `found` (API, etiquetas), `unknown` (transcripción) |
| 10 | OPAQUE (WES) | wire, backup cifrado | VOPRF-06, KSF PBKDF2-HMAC-SHA512, variante AKE desconocida | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 6 | `opaque` (stub) | `found` (cadenas), `unknown` (layout) |
| 11 | VOPRF de credenciales anónimas ACS | wire, privacidad | VOPRF de cegado aditivo sobre Ed25519 / ristretto255, SHA-512, DLEQ | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 6.4 | `acs_token` (solo parseo de archivo del dispositivo) | `found` |
| 12 | Token de integridad WAFFLE / WASafe | wire, integridad | X25519-ECIES, AES-GCM (mbedtls), base64 | [WA_CLIENT_INTEGRITY.md](./WA_CLIENT_INTEGRITY.md) 4 | `waffle_token` (stub, solo framing) | `found` (envoltorio), `unknown` (KDF) |
| 13 | Claves de mutación syncd | wire, app state | HKDF-SHA256 (160 B), AES-256-CBC, HMAC-SHA512 / SHA256, LT-Hash | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) 5, 6 | ninguno | `found` |
| 14 | Claves de llamada | wire, llamadas | clave de 32 B bajo sesión Signal; derivaciones HKDF-SHA256 | [WA_CALL_SIGNALING.md](./WA_CALL_SIGNALING.md) 6, 7 | `call_keys` (parcial, HKDF genérico) | `found` (transporte), `inferred` (cadenas) |
| 15 | Backup crypt15 | dispositivo | HKDF + AES-256-GCM (herramienta), jerarquía de claves en el APK | [WA_LOCAL_STORAGE.md](./WA_LOCAL_STORAGE.md) 7 | `crypt15` (parcial) | `inferred` (layout del cifrado), `found` (prefijo, archivos de clave) |

Los números de la primera columna son los números de sección de este informe. La sección 2 da los bloques de construcción compartidos, la 16 el inventario de etiquetas, la 17 las herramientas en detalle, la 18 los límites.

### 1.2 Qué no es una construcción en este catálogo

| Elemento | Dónde se cubre |
|----------|----------------|
| Sesiones Signal pairwise, sender keys, upgrade de sesión PQ (`<enc session_type="pq">`, `kyber_prekeys`, `fast_ratchet_sender_keys` en `axolotl.db`) | esquema en [WA_LOCAL_STORAGE.md](./WA_LOCAL_STORAGE.md); no se descompone aquí (sin entrada `crypto_schemes` en el research archive) |
| Transporte Tigon / DGW | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) 13 |
| Attestation de claves Keystore ("blacknoise"), Play Integrity | [WA_CLIENT_INTEGRITY.md](./WA_CLIENT_INTEGRITY.md) 2, 3 (firma, no es un esquema de cifrado) |
| Clave de revelado de mensajes programados (`conditionalRevealMessage`) | [WA_MESSAGE_SECRETS.md](./WA_MESSAGE_SECRETS.md) 14: clave de revelado aleatoria, no el HKDF de message-secret |
| Private Processing / `libohai.so` | [WA_NATIVE_LIBS.md](./WA_NATIVE_LIBS.md) |

### 1.3 Base de versiones

| Construcción | Versión más reciente contra la que se comprobaron las afirmaciones | Cómo |
|--------------|--------------------------------------------------------------------|------|
| `#PWD_WA:11` | 2.27.2.2: solo literal y cadenas de cifrado; layout de 2.26.36.1 / 2.26.41.6 | `rg` sobre smali 2.27.2.2 (`X/HE6`, `X/H33`, `X/A4l`, `X/ZcH`) |
| Message secret | 2.27.2.2 (reverificación del research archive, smali + proto) | research archive `Protocols/message-secret-encryption/info.md` |
| Claves de medios | 2.27.2.2 (cadenas info, guarda de 80 bytes, `non-e2ee-media-key`) | `rg` + research archive |
| Noise | 2.27.2.2 para los 12 nombres de patrón y tamaños TLV; orden de mezcla de 2.26.41.6 | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) 19 |
| Link code, `adv_secret` | 2.27.2.2 cadenas de etiqueta vistas de nuevo (`X/RQr`, `X/17f`); pasos de 2.26.41.6 | `rg` |
| ADV | cadenas 2.27.2.2; algoritmo del nativo 2.26.36.1 | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 5.2a |
| Shortcake | 2.27.2.2 (constantes, etiquetas `X/ZBi`, nombres de crate) | `rg` + research archive |
| OPAQUE / VOPRF | cadenas 2.27.2.2; direcciones de función 2.26.41.6 | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 6.1 |
| WASafe | 2.27.2.2 (`libwasafe.so` 21.608 B, `libwasafedeps.so` sin cambios) | delta de native-libs del research archive |
| syncd | etiquetas 2.27.2.2 (`X/QRv`, `KmpSyncdIncomingAntiTamperingValidator`) | `rg` |
| crypt15 | 2.27.2.2: solo literal de etiqueta | `rg` (`X/1PF`) |

Los ids de clase ofuscados rotan en cada build; cada id de abajo lleva su versión.

---

## 2. Bloques de construcción compartidos

| Bloque | Parámetros | Dónde se usa | Tier |
|--------|------------|--------------|------|
| HKDF-SHA256, helper de la app | extract = `HMAC-SHA256(salt, ikm)`; expand = bucle RFC 5869 con contador de un byte; el salt son **32 bytes cero** salvo indicación; `info` bytes crudos | message secret, medios, syncd, Noise (`mixKey`), emparejamiento, claves de llamada | `found` |
| Clase helper HKDF | `AbstractC38961i0.A00` (2.26.41.6); `1l8.A00` (2.27.2.2, `EQf.A02` la llama con longitud 32) | | `found` |
| AES-GCM | JNI nativo (`WCIAPIGcmAesCreateEncryptedCiphertext`, `...DecryptedPlaintext`, argumento de longitud de tag `0x10`) para message secrets; estilo BouncyCastle (`C39061iT`) en Noise; `AES/GCM/NoPadding` en `X/H33` para `#PWD_WA` | IV de 12 bytes, tag de 16 bytes añadido al texto cifrado | `found` |
| Curve25519 | proveedor `org.whispersystems.curve25519` elegido en runtime (`C38851hm.A00("best")`): `calculateSignature`, `verifySignature`, `calculateAgreement`; segundo stack nativo `oxidized-curve25519` (Rust, `curve25519-dalek 4.1.3`) | DH de Noise, firmas ADV, link code | `found` |
| SHA-512 / PBKDF2 | mbedTLS (`mbedtls_pkcs5_pbkdf2_hmac`, md type `0xb`) en OPAQUE; libsodium `crypto_hash_sha512` en las libs ACS | OPAQUE, ACS | `found` (forma de la llamada), `inferred` (md type = SHA-512) |
| RSA | `RSA/ECB/PKCS1Padding` y `RSA/ECB/OAEPWithSHA-256AndMGF1Padding` (ambos en `X/H33`, 2.27.2.2) | `#PWD_WA` | `found` |

---

## 3. Envoltorio de contraseña `#PWD_WA:11`

### 3.1 Parámetros (`found`, 2.26.36.1 `C5ZX.A02` / 2.26.41.6 `HOZ.A02`; literal `#PWD_WA:11:` en `X/HE6`, 2.27.2.2)

| Elemento | Valor |
|----------|-------|
| Obtención de clave del servidor | `WaPasswordEncryptionKeyQuery`, doc_id **27318258844468227** (2.26.36.1, esquema `whatsapp-android-www`), devuelve `wa_password_encryption_key { public_key, key_id }`; clave RSA PEM X.509 SPKI |
| `epoch` | segundos, del helper de reloj de la app (`AbstractC81703e8.A09` = ms / 1000 en 2.26.36.1); ajuste a hora del servidor inferido |
| Clave AES | 32 bytes aleatorios (`KeyGenerator` 256) |
| IV | 12 bytes aleatorios |
| AEAD | `AES/GCM/NoPadding`, **sin AAD** en esta ruta; salida dividida en `ct` y `tag` de 16 bytes |
| Wrap de clave | `RSA/ECB/PKCS1Padding(serverPublicKey, aesKey)`; longitud del wrap = longitud del módulo (256 B para 2048 bits) |
| `key_id` | 1 byte, debe ser de 1 a 255 |
| Codificación | flags Base64 `URL_SAFE`, `NO_WRAP`, `NO_PADDING` (flag 11) |

### 3.2 Layout del blob

| Offset | Tamaño | Campo |
|--------|--------|-------|
| 0 | 1 | byte de versión `0x01` |
| 1 | 1 | `key_id` |
| 2 | 12 | IV |
| 14 | 2 | `len(wrapped)`, uint16 little-endian |
| 16 | `len` | clave AES envuelta con RSA |
| 16 + `len` | 16 | tag GCM |
| 32 + `len` | n | texto cifrado |

Forma en cadena: `#PWD_WA:11:<epoch>:<base64url-no-pad(blob)>`. `11` es la versión de formato; el byte de versión interno es `0x01`.

### 3.3 Variantes y usuarios

| Variante | Parámetros | Tier |
|----------|------------|------|
| PKCS1 (`A02`, vía `A08`) | layout anterior, usado para la contraseña | `found` |
| OAEP (`A03` / `A06` en `HOZ`, 2.26.41.6) | RSA-OAEP-SHA-256-MGF1, IV GCM fijo todo cero, AAD obligatorio, la nota de 2.26.36.1 dice que solo aquí se comprueba clave RSA >= 4096 bits | `found` |
| `A07` | inverso de `A03`: unwrap RSA-OAEP + descifrado AES-GCM | `found` |
| `#PWD_WAFFLE:12:<ts>:...` | cadenas en `X/A4l`, `X/ZcH` (2.27.2.2); "blob de contraseña ligado a WAFFLE" es inferido, semántica no descompilada | `found` (cadena), `inferred` (rol) |

| Consumidor | Notas | Tier |
|------------|-------|------|
| Segundo factor de registro | enviado como `security_code` (`/v2/security`); el servidor se guía por el prefijo `#PWD_WA:`; protegido por AB-prop 26215 (2.26.36.1) | `found` |
| Create / change canónico (`XfbWaCreatePasswordMutation`, `XfbWaChangePasswordMutation`) | variable `encrypted_password`; `device_id` = Base64(SHA-256(ANDROID_ID)) | `found` |
| Recovery `exchangeNonce` | el payload es JSON `{version:1,timestamp,password}` antes del wrap | `found` |

Herramientas: `pwd_wa11` construye (`--encrypt`) y parsea la cadena; descifrar necesita la clave **privada** RSA del servidor, así que solo abre blobs que la propia herramienta construyó. El round-trip PKCS1 y OAEP está cubierto por `test_pwd_wa11_roundtrip_pkcs1_and_oaep` (vector local). Entradas que debe aportar el llamador: `rsa_public_key` + `key_id` (cifrar), `rsa_private_key` (descifrar).

Discrepancia (sin resolver): la nota del research archive de 2.26.36.1 dice que la clave es de 4096 bits y también muestra claves envueltas de 256 bytes "para la clave real de 2048 bits"; 256 B corresponde a un módulo de 2048 bits. El tamaño real de la clave es `unknown`. La ruta PKCS1 no comprueba el tamaño del módulo (2.26.41.6 `HOZ.A06` es la única comprobación de tamaño).

---

## 4. Casos de uso HKDF de message-secret

### 4.1 Derivación (`found`, 2.26.35.8; estructura reconfirmada en 2.27.2.2 en `EQf.A02`)

```
info = UTF8(originalMessageId) ‖ UTF8(originalMessageSender.raw) ‖ UTF8(modifier.raw) ‖ UTF8(useCase)
prk  = HMAC-SHA256(key = 32 x 0x00, data = messageSecret)
key  = HMAC-SHA256(key = prk, data = info ‖ 0x01)        // HKDF-SHA256, L = 32, one block
```

Sin separadores entre los cuatro componentes. Los JIDs están en forma de usuario (sin dispositivo); si el helper elimina los dispositivos lo deciden los llamadores (no revisado de nuevo en 2.27.2.2). Sender y modifier pueden ser JIDs de número de teléfono o LIDs; los receptores sin mapeo pueden probar ambos candidatos y dejar que decida la autenticación GCM.

### 4.2 Parámetros

| Elemento | Valor | Tier |
|----------|-------|------|
| Secreto | 32 bytes (si no, `invalid message_secret secretSize`, `EPi.A01`, 2.27.2.2) | `found` |
| IV | 12 bytes (`invalid encIv ivSize`) | `found` |
| Tag | 16 bytes añadidos (argumento de longitud de tag `0x10` a `JniBridge.WCIAPIGcmAesCreateDecryptedPlaintext`) | `found` |
| Cifrado | AES-256-GCM, nativo; rutina nativa a nivel de byte no leída | `found` (llamada), `unknown` (cuerpo nativo) |
| Salida | `(encIv, encPayload, targetMessageKey)` | `found` |

### 4.3 Casos de uso

| Cadena de caso de uso | Portador (campo en `Message`) | AAD | Gate | Tier |
|-----------------------|-------------------------------|-----|------|------|
| `Enc Reaction` | `encReactionMessage` **56** | vacío | | `found` |
| `Poll Vote` | `pollUpdateMessage` **50** | `targetId ‖ 0x00 ‖ modifier.raw` | | `found` |
| `Event Response` | `encEventResponseMessage` **76** | `targetId ‖ 0x00 ‖ modifier.raw` | | `found` |
| `Enc Comment` | `encCommentMessage` **71** | vacío | | `found` |
| `Event Edit` | `secretEncryptedMessage` **82**, tipo **1** | vacío | | `found` |
| `Message Edit` | `secretEncryptedMessage`, tipo **2** | vacío | flag A/B **17811** (`0x4593`, `EoZ`) | `found` |
| `Poll Edit` | `secretEncryptedMessage`, tipo **4** | vacío | flag kill-switch de recepción **24886** (`0x6136`) | `found` |
| `Poll Add Option` | `secretEncryptedMessage`, tipo **5** | vacío | flag kill-switch de recepción **25758** (`0x649e`) | `found` |
| `Bot Message` (WASA) | ruta de bot | `keyId ‖ 0x00 ‖ modifier.raw` (vínculo con stanza-id) | | `found` |
| `Report Token` | token de reporte, `WCMMessageSecretAPIUsecaseCreateDerived(..., 5)` | nativo | | literal `found` solo en `libwhatsapp.so` nativo; rol `inferred` |

Campos de `secretEncryptedMessage`: `targetMessageKey` **1**, `encPayload` **2**, `encIv` **3**, `secretEncType` **4**; el valor de tipo 3 no existe (el enum `Ddk` de 2.27.2.2 mapea 0, 1, 2, 4, 5). Un `secretEncryptedMessage` anidado se rechaza y la message key resultante debe ser igual a la externa (2.27.2.2 `EoZ`).

### 4.4 Derivación en dos etapas de WASA (bot) (`found`, 2.27.2.2 `EQf.A02` rama WASA)

```
k1  = HKDF-SHA256(secret, salt = 32 x 0x00, info = "Bot Message", L = 32)
key = HKDF-SHA256(k1,     salt = 32 x 0x00, info = id ‖ jidA.raw ‖ jidB.raw, L = 32)
```

`jidB` debe ser un JID de usuario (`WASA info jid must be a UserJid (hatch_jid)`). Contraparte nativa `WcmBotMessageSecretAPICreateWithMessageSecret` (rol inferido).

### 4.5 Clases (2.27.2.2, rotan en cada build)

| Rol | 2.26.41.6 | 2.27.2.2 |
|-----|-----------|----------|
| Derivación incl. WASA | `AbstractC33322EfC.A02` | `EQf` |
| Helper de descifrado / selección de AAD | `C33285Eeb.A04` | `EPi` |
| Ruta de cifrado | `C33285Eeb.A03` | `FB2` |
| Ediciones (`secretEncryptedMessage`) | `F3Y` | `EoZ` |
| Enum `SecretEncType` | `E2Q` | `Ddk` |

Herramientas: `message_secret` (ver 17.2 para el límite del info). El llamador aporta el `message_secret` de 32 bytes (del `MessageContextInfo` del mensaje original), el IV y los componentes del info; la herramienta nunca extrae secretos.

---

## 5. Claves de medios

### 5.1 Derivación (`found`, 2.26.41.6; 2.27.2.2 `X/H2g.A01` sigue guardando la longitud `0x50` y corta 16 / 32 / 32)

```
mediaKey   = 32 random bytes (SecureRandom)
okm        = HKDF-SHA256(ikm = mediaKey, salt = 32 x 0x00, info = MmsType.info, L = 80)
iv         = okm[0:16]     cipherKey = okm[16:48]     macKey = okm[48:80]
ciphertext = AES-256-CBC/PKCS5(cipherKey, iv, plaintext)
mac        = HMAC-SHA256(macKey, iv ‖ ciphertext)[0:10]
file       = ciphertext ‖ mac                       // length = floor(n/16)*16 + 16 + 10
fileSha256 = SHA-256(plaintext)      fileEncSha256 = SHA-256(ciphertext ‖ mac)
```

Ventana de reutilización de clave: `172800000 ms + nextInt(86400000)` (2 a 3 días). Descifrado por rangos: cuando el inicio del rango no es 0, los primeros 16 bytes leídos son el IV; los chunks internos `AES/CBC/NoPadding`, el último chunk PKCS#5 (inferido de la selección de cifrado).

### 5.2 Cadenas info de HKDF (`found`, `MmsType`; 2.27.2.2 tabla en `X/0m9`, 15 contextos `WhatsApp ... Keys` más `Group History`)

| Info | Usado para |
|------|------------|
| `WhatsApp Image Keys` | imagen, sticker, imagen de newsletter, portada de negocio, kyc-id |
| `WhatsApp Video Keys` | video, ptv, gif |
| `WhatsApp Audio Keys` | audio, ptt |
| `WhatsApp Document Keys` | documento, `db`, `maiba-file` |
| `WhatsApp Image Thumbnail Keys` / `Video Thumbnail Keys` / `Document Thumbnail Keys` / `Link Thumbnail Keys` | miniaturas por tipo |
| `WhatsApp Chat Wallpaper Keys` | `chat-wallpaper-image` |
| `WhatsApp App State Keys` | `md-app-state` (blobs externos de syncd) |
| `WhatsApp History Keys` | `md-msg-hist` |
| `Group History` | `group-history` (única entrada que no tiene la forma `WhatsApp <X> Keys`) |
| `WhatsApp Sticker Pack Keys` / `Sticker Pack Thumbnail Keys` | packs de stickers |
| `WhatsApp Payment Background Keys`, `WhatsApp Music Artwork Keys` | fondo de pago, portada de música |
| `waffle_hkdf_info`, `PAYMENT_DOC_UPLOAD`, `ads-image` / `ads-video` | medios WAFFLE, documento de pago, anuncios (cadenas info literales tal como se almacenan) |

### 5.3 Clave de medios no E2EE (`found`, `X/Gs1`, 2.27.2.2)

```
nonE2eeKey = HKDF(e2eeKey, salt = 32 x 0x00, info = "non-e2ee-media-key", L = 32)
```

`ContextInfo.mediaDomainInfo` campo **74**: `mediaKeyDomain` **1** (0 unknown, 1 E2EE, 2 NON_E2EE), `e2eeMediaKey` **2**. Comprobación protegida por el flag **24661** (call site no encontrado en 2.27.2.2: unknown). Qué productos usan el dominio NON_E2EE: unknown.

Herramientas: `media_enc` descifra un `.enc` descargado dados `media_key` y `media_type` (ver 17.3 para dos diferencias con la app).

---

## 6. Transporte Noise

### 6.1 Parámetros (`found`, 2.26.41.6; las 12 cadenas de patrón vistas de nuevo en `X/1l2`, 2.27.2.2)

| Elemento | Valor |
|----------|-------|
| Prólogo | `WA 06 03` hasheado en el estado tras el nombre del patrón |
| Nombres, clásicos | `Noise_XX_25519_AESGCM_SHA256`, `Noise_IK_25519_AESGCM_SHA256`, `Noise_XXfallback_25519_AESGCM_SHA256` (relleno NUL hasta 32 bytes; los nombres más largos se hashean con SHA-256) |
| Nombres, PQ | `Noise_XXkem_`, `Noise_XXkem-FS_`, `Noise_XXkemEph_` + `25519_MLKEM512_AESGCM_SHA256`; `Noise_IKkem+`, `Noise_IKkem-FS+`, `Noise_IKkem2+` + `X25519+MLKEM512+AESGCM256+SHA256`; formas `...fallback_` equivalentes |
| Hash | SHA-256, `mixHash(d): h = SHA256(h ‖ d)` |
| `mixKey(dh)` | `okm = HKDF-SHA256(salt = ck, ikm = dh, info = none, 64)`; `ck = okm[0:32]`, `k = okm[32:64]`, `n = 0` |
| AEAD | AES-256-GCM, IV de 12 bytes = `00000000 ‖ n (big-endian 8 B)`, AAD = `h`, tag de 128 bits |
| `split()` | `okm = HKDF-SHA256(salt = ck, ikm = empty, info = none, 64)`; `sendKey = okm[0:32]`, `recvKey = okm[32:64]` |
| DH | Curve25519 `calculateAgreement` |
| KEM | ML-KEM-512 (`MLKEM512`); TLV de clave pública PQ del servidor tipo `0x02`, longitud 800; tipo de cabecera TLV `0x01`; TLV de texto cifrado FS tipo `0x04`, longitud 768 (cadenas aún presentes en `X/1jx`, `X/1kk`, 2.27.2.2) |
| Política PQ | flag **20161** (modo NONE / ENABLE / ENFORCE), flag **34536** (variante `IKKEM`, `IKKEM_FS`, `XXKEM_EPH_IKKEM2`, `XXKEM_EPH_ONLY`) |
| Cadena de certificados | `NoiseCertificate` hoja e intermedio, emisor `WhatsAppLongTerm1`, clave raíz fijada (pinned); ventana de validez no leída (2.27.2.2: solo se leen `serial`, `issuerSerial`, `key`) |

### 6.2 Secuencia XX

| # | Dirección | Operaciones de estado |
|---|-----------|-----------------------|
| 1 | C a S: ClientHello (efímera) | `mixHash(e_c)` |
| 2 | S a C: ServerHello (efímera, estática, payload) | `mixHash(e_s)`, `mixKey(DH(e_c, e_s))`, descifrar estática, `mixKey(DH(e_c, s_s))`, descifrar cadena de certificados |
| 3 | local | la clave hoja debe ser igual a `s_s` |
| 4 | C a S: ClientFinish (estática, payload) | cifrar `s_c`, `mixKey(DH(s_c, e_s))`, cifrar ClientPayload |
| 5 | local | `split()`, ambos contadores en 0 |

Pasos PQ: el texto cifrado de encapsulación pasa por `mixHash`, el secreto compartido por `mixKey` (estructura found, la ubicación de los TLV en el wire no está decodificada). `static_pq_key` (base64) en `<success>` solo se lee para la variante `IKKEM_FS`. Las transcripciones de resume (IK) y fallback son inferidas del modificador estándar de fallback de Noise.

Herramientas: ninguna. Una captura pasiva no se puede descifrar con el registro; las claves de sesión existen solo dentro del handshake.

---

## 7. Wrap del link-code y `adv_secret`

### 7.1 Link code y wrap (`found`, 2.26.41.6 `K1T`; cadenas de etiqueta en `X/RQr`, `X/17f`, 2.27.2.2)

| Paso | Parámetros |
|------|------------|
| Código | 5 bytes aleatorios codificados como 8 caracteres de 5 bits, alfabeto `123456789ABCDEFGHJKLMNPQRSTVWXYZ` (32 símbolos) |
| Código a clave | PBKDF2-HMAC-SHA256, **131072** iteraciones, salida de 256 bits, contraseña = caracteres del código, salt = primeros 32 bytes del blob envuelto |
| Clave efímera envuelta | `[salt 32 ‖ IV 16 ‖ AES-256-CTR ciphertext]`, plaintext = clave pública X25519 de 32 bytes, longitud mínima 48 |
| Respuesta del primario | clave X25519 efímera propia envuelta igual (salt e IV nuevos, mismo código) |

### 7.2 Key bundle y `adv_secret` (`found`, `KYB` caso 0 / `K1T.A03`, 2.26.41.6)

| Paso | Parámetros |
|------|------------|
| `eph` | `X25519(primary ephemeral priv, companion ephemeral pub)` |
| Bundle | `[salt 32 ‖ nonce 12 ‖ AES-256-GCM ciphertext+tag]`, mínimo 44 bytes |
| Clave del bundle | `HKDF-SHA256(salt = bundle salt, ikm = eph, info = "link_code_pairing_key_bundle_encryption_key", L = 32)` |
| Plaintext del bundle | `companion identity pub (32) ‖ primary identity pub (32) ‖ random (32)` |
| `adv_secret` | `HKDF-SHA256(salt = 32 x 0x00, ikm = eph ‖ X25519(primary identity priv, companion identity pub) ‖ random, info = "adv_secret", L = 32)` |
| Clave de handoff | `HKDF(adv_secret, info = "shortcake-passkey-handoff-v1")`, 32 B, guardada en `PairingHandoffKeyHolder`; usada como clave HMAC de `pairing_handoff_proof` (`X/Qn0`, 2.27.2.2) |

La ruta QR lleva `adv_secret` como campo QR base64 **4** (generado por el companion; ver [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 3). Es la clave HMAC del wrapper ADV (`ADVSignedDeviceIdentityHMAC`, `HmacSHA256`; found); las cuentas hosted anteponen el prefijo `06 05` a los datos del MAC.

Una etiqueta aparte `Canonical Ent Companion Nonce Encrypt` (`QzP`, 2.27.2.2) está presente para el registro de companion de usuario canónico; su construcción no se trazó (unknown).

Herramientas: ninguna.

---

## 8. Firmas ADV

### 8.1 Prefijos (`found`, 2.26.41.6 `AbstractC051108f`)

| Prefijo | Firma | Firmante |
|---------|-------|----------|
| `06 00` | firma de cuenta: `prefix ‖ details ‖ companion identity pub` | clave de identidad primaria |
| `06 05` | firma de cuenta hosted; también antepuesto a los datos HMAC hosted | clave de identidad primaria / adv secret |
| `06 01` | firma de dispositivo: `prefix ‖ details ‖ companion identity pub ‖ accountSignatureKey` | clave de identidad del companion |
| `06 06` | firma de dispositivo hosted | clave de identidad del companion |
| `06 02` | `ADVSignedKeyIndexList`: `prefix ‖ details` | clave de identidad primaria |
| `06 07` | attestation no E2EE ("hybrid") (`AeaUtils`) | clave de identidad primaria |

Claves: 32 bytes con byte de tipo `5`; firmas de 64 bytes; HMAC `HmacSHA256`. Mensajes proto: `ADVDeviceIdentity` (`rawId` 1, `timestamp` 2, `keyIndex` 3, `accountType` 4, `deviceType` 5), `ADVSignedDeviceIdentity` (`details` 1, `accountSignatureKey` 2, `accountSignature` 3, `deviceSignature` 4), `ADVSignedDeviceIdentityHMAC` (`details` 1, `hmac` 2, `accountType` 3), `ADVKeyIndexList`, `ADVSignedKeyIndexList`. Tipos de cuenta: E2EE 0, HOSTED 1, NON_E2EE 2.

### 8.2 Algoritmo

| Afirmación | Evidencia | Tier |
|------------|-----------|------|
| El firmante del lado Java es el proveedor curve25519 de Signal (`calculateSignature(random 64 B, priv, msg)`) | `C38851hm.A00("best")` | `found` |
| `oxidized-curve25519` nativo implementa XEdDSA (`src/xeddsa.rs`), VRF (`vrf.rs`), Elligator2 (`elligator.rs`) sobre `curve25519-dalek 4.1.3` | cadenas de ruta de fuente Rust, `libwhatsapp.so` 2.26.36.1; movido a `librust.so` / `libwhatsappmerged.so` en 2.26.49.6; `librust.so` 2.27.2.2 tiene `liboxidized_curve25519_jni.so` y `VEdDSA_25519_SHA512_Elligator2` | `found` |
| La cadena ADV llama específicamente a `oxidized-curve25519` | call site no trazado | `inferred` |
| Regla de timestamp: `ts = max(srv if abs(srv - now) <= 86400 else now, last + 1)`, monótono por cuenta | `C24270w6.A00` | `found` |

Orden de verificación en el wire: clave primaria conocida, la clave del companion se parsea, firma de cuenta, firma de dispositivo, firma de la lista de key-index y consistencia del timestamp ([WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 5.5). Herramientas: ninguna.

---

## 9. Shortcake (vinculación tethered, CRSC v3)

| Elemento | Valor | Tier |
|----------|-------|------|
| KEM | ML-KEM-768: clave pública 1184 B (`0x4a0`), texto cifrado 1088 B (`0x440`), secreto compartido 32 B; constantes de `ShortcakeJni` `PRIVATE_KEY_SIZE = 0x40`, `SAS_SIZE = 0x20`, `SESSION_KEY_SIZE = 0x20`, `MESSAGE_TWO_SIZE = 0x482`, `RESPONDER_STATE_SIZE = 0x985` (2.27.2.2) | `found` |
| Híbrido | `hnEpoch1EphPub` (efímera clásica) junto a `hnMlkemPub` (ML-KEM-768) en el envoltorio bootstrap: ECDH clásico más KEM PQ | `found` (campos), `inferred` (combinación) |
| Suite | `CompanionEphemeralIdentity.offeredSuite` **4** enum `XWING = 1`; el primario escribe `XWING` en `selectedSuite` **3**; "KEM híbrido X-Wing" como significado es inferido (2.27.2.2) | `found` (campo), `inferred` (significado) |
| Mensajes PQ de CRSC v3 | `shortcakeMessage1` con comprobación de tamaño `0x4e2` (1250 B); `shortcakeMessage2` `0x482` (1154 B); nativos de `ShortcakePqJni` `nativeInitiatorStart/Finish`, `nativeResponderStart/Finish`, `nativeCheckMessageOne/Two`, `nativeFree`; estado `OK 0`, -1 decode, -2 length, -3 empty AAD, -4 start, -5 commitment mismatch, -6 handle, -7 finish | `found` |
| Crate nativo | 2.26.36.1: `libwhatsapp.so` con ML-KEM de liboqs vía libsignal `KEMPublicKey.encapsulateNative`; 2.26.49.6: `librust.so` crate `shortcake-tethered-jni`, `shortcake 0.1.0-pre.4`, `ml-kem 0.3.4` (Rust puro, sin `OQS_`); 2.27.2.2: crate `shortcake-jni`, `libshortcake_jni.so`, `shortcake 0.1.0-pre.5` | `found` (cadenas) |
| Etiquetas de contexto HKDF (`X/ZBi`, 2.27.2.2; las siete reencontradas) | `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_V1`, `WA_TETHERED_EPOCH1_HN_KEY_POP_V1`, `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_HASH_V1`, `WA_TETHERED_EPOCH1_PRIMARY_FINISH_V1`, `WA_TETHERED_EPOCH1_WA_KEY_POP_V1`, `WA_TETHERED_EPOCH1_HYBRID_KX_V1`, `WA_TETHERED_LINK_IDENTITY_CONTEXT_V1` | `found` |
| Transcripción del handshake, AEAD, cómo se mezcla el secreto KEM | código Rust, no transcrito | `unknown` |
| Rotación de epoch / migración (registros "shadow") | cadenas `Migration epoch mismatch`, `Migration shadow serial mismatch`, `Invalid migration frame version`; el rol es inferido | `found` (cadenas), `inferred` (rol) |

La ruta KEM PQXDH de libsignal sigue usando liboqs (2.26.49.6 y posteriores); solo Shortcake la dejó. Herramientas: ninguna (necesita un hook en vivo de `nativeResponderStart/Finish` para capturar la transcripción de bytes).

---

## 10. OPAQUE (WES) y las etiquetas VOPRF-06

### 10.1 Qué está presente

| Elemento | Valor | Tier |
|----------|-------|------|
| Máquina de estados | `WESOpaqueClientRegistration{Start,Finish}Result`, `...State`, `WESOpaqueClientLogin{Start,Finish}Result`, `...State` en `libwhatsapp.so` (reconfirmado 2.27.2.2) | `found` |
| Etiquetas OPRF | `VOPRF06-HashToGroup-`, `VOPRF06-Finalize-`: draft-irtf-cfrg-voprf-06; el id de ciphersuite añadido en runtime no se capturó | `found` (etiquetas), `unknown` (id de suite) |
| Hash | SHA-512 (init / update / finish de mbedTLS en las funciones hash-to-group y finalize) | `found` |
| KSF | `mbedtls_pkcs5_pbkdf2_hmac`: contraseña = salida OPRF de 64 bytes, salt = ASCII `OPAQUE_PBKDF2_SALT` (18 bytes), longitud derivada 64, md type `0xb` (SHA-512 en la numeración de mbedTLS 3.6, inferido), número de iteraciones argumento del llamador | `found` (forma), `inferred` (hash) |
| Post-KSF | `mbedtls_hkdf_extract` + tres `mbedtls_hkdf_expand` (md type `0xb`) | `found` |
| Segundo stack | `com/facebook/vesta/VestaClient` hacia `libvesta_client_jni.so`, `opaque-ke` vendorizado en `librust.so` | `found`; cuál stack atiende un login real es `unknown` |

### 10.2 Quién lo llama

| Pregunta | Hallazgo | Tier |
|----------|----------|------|
| ¿La contraseña de la cuenta usa OPAQUE? | No: la ruta de contraseña construye `#PWD_WA:11` (sección 3); `SetPasswordMutation` / `CheckPasswordMutation` no tienen call site | `found` (ausencia en las rutas leídas) |
| Llamador Java de la máquina de estados nativa | protocolo de backup cifrado (prefijo de log `encb/`): `EncBackupViewModel`, IQs `sendInitRegIq`, `sendBeginRegIq`, `sendFinishRegIq`, `sendInitLoginIq`, `sendDeleteAccountIq`; las llamadas finish nativas toman `100000` | `found` (Java), `inferred` (vínculo con `WESOpaque*`, `100000` = iteraciones PBKDF2) |
| Respuesta de begin-login | verificación Ed25519 de `l2` con `l2_sig` y `ed_pub`; campos `count`, `backoff`, `max_attempts` | `found` |
| Qué lib VOPRF llama OPAQUE | libsignal `NativeVOPRFExtension` (etiquetas VOPRF06) vs Meta ACS `libvoprf-*.so`: no trazado | `inferred` (VOPRF06) |
| Layouts de KE1 / KE2 / KE3 y del registration-record, variante AKE, contenido del envelope, export-key / MAC | no descompilado | `unknown` |

Herramientas: `opaque` es un stub; no existe ninguna operación fuera del dispositivo. Corrección heredada del research archive: el resumen del registro "additive-blinding VOPRF-06 over 25519" mezcla dos librerías; el cegado aditivo está en las libs ACS (sección 11), las etiquetas OPAQUE están en `libwhatsapp.so`.

---

## 11. VOPRF de credenciales anónimas ACS

| Elemento | Valor | Tier |
|----------|-------|------|
| Librerías | `libvoprf-ed25519.so`, `libvoprf-ristretto.so`, exports del puente JNI `initVoprfBuffer`, `blind`, `unblind`, `unblindBatched`, `computeSharedSecret`, `verifyEd25519`; idénticas byte a byte en 2.27.2.2 y 2.26.49.6 salvo la nota build-id | `found` |
| `blind(msg)` (Ed25519) | `r = scalar_random`; `blinded = from_uniform(SHA512(msg)) + r*G` (aditivo, no multiplicativo como RFC 9497) | `found` |
| `blind(msg)` (ristretto) | `blinded = ristretto255_from_hash(SHA-512(msg)) + r*B`; contexto `"OPRFV1-" 0x01 "-ristretto255-SHA512"` (2.26.49.6) | `found` |
| Unblind / secreto compartido | unblind `Z - bf*Y`; `computeSharedSecret = SHA-512(message ‖ unblindedSignature)` en un buffer de 64 bytes suministrado por el llamador (2.26.49.6) | `found` |
| DLEQ | desafío de prueba única `SHA-512(G ‖ Y ‖ M ‖ Z ‖ t2 ‖ t3)`; contexto por lotes `"OPRFV1-" 0x01 "-ed25519-SHA512"`; `verify` = `crypto_sign_verify_detached` | `found` |
| Consumidores Java | código `ACSToken/` en `X/Z7B`, `X/ZlY`, `X/ZmM` (2.27.2.2) vía `com.whatsapp.infra.acs.VoprfEd25519`; libsignal `NativeVOPRFExtension` (`libcurve25519.so`) hace blind / unblind; ningún llamador de WhatsApp de los wrappers `com.facebook.privacy.acs.Voprf*` | `found` |
| Operaciones | `WaAcsGetConfig` doc_id **27388182297440754**, `WaAcsIssueCredentials` doc_id **26645395115100537** (solo assets; transporte no trazado) | `found` (ids), `unknown` (uso) |
| Estado en el dispositivo | `shared_prefs/acs_token_WA_*.xml`: valores base64 `original_token_string`, `shared_secret_string` | `found` |

Herramientas: `acs_token` parsea el XML del dispositivo en longitudes y hex (sin descifrado: los valores están en base64 en reposo, no cifrados además); cubierto por `test_acs_token_parse_real_device`. El esquema no toca el VOPRF.

---

## 12. Token de integridad WAFFLE / WASafe

### 12.1 Envoltorio (`found`, descompilación 2.26.36.1 de `libwasafedeps.so`; librería sin cambios en 2.27.2.2)

| Paso | Operación |
|------|-----------|
| 1 | `mbedtls_ctr_drbg_random(..., 0x20)`: 32 bytes aleatorios, con clamp Curve25519, escalar privado efímero X25519 |
| 2 | pública efímera = escalar * punto base |
| 3 | ECDH X25519 con la clave pública del servidor (`WASafeDepsCryptoInputSetServerPublicKey`); escalar puesto a cero |
| 4 | `mbedtls_gcm_setkey` / `crypt_and_tag` sobre los datos de señal (entrada limitada a `< 0x2801` = 10241 B) bajo una clave derivada del secreto compartido |
| 5 | salida `ephemeral_pub ‖ AES-GCM ciphertext+tag`, base64: el valor que devuelve `WASafeSignalsGetBase64EncodedData` |

Ciclo de vida: `WASafeSignalsCreate`, `Configure(detectionType)`, `Prepare`, `GetBase64EncodedData`, `Release`; `libwhatsapp.so` resuelve `libwasafe.so` vía `dlsym` y lo envuelve como `WAIntegrityPrepareSafeSignals(WASafeDetectionType)`.

### 12.2 Por versión

| Elemento | 2.26.36.1 / 2.26.41.6 | 2.27.2.2 | Tier |
|----------|----------------------|----------|------|
| `libwasafe.so` `Prepare` | stub, guarda `0x1092` | función de 0x444 bytes, argumento bitmask, 14 cadenas decodificadas, 10 comprobaciones (comparaciones de propiedades del sistema `0x564d01` a `0x564d07`, tres sondas `stat()` `0x564d08` a `0x564d0a`); la mitad alta `0x564d` = ASCII "VM" leído como marcadores de emulador | `found` (estructura), `inferred` (significado) |
| Tamaño de `libwasafe.so` | 12.960 B (2.26.49.6) | 21.608 B | `found` |
| `libwasafedeps.so` | | 15.384 B, mismo sha256 que 2.26.49.6 | `found` |
| Clave pública del servidor | constante de 32 bytes | idéntica byte a byte (prefijo sha256 `eb99a0d5`), offset de archivo `0xe4b` | `found` |
| KDF del secreto compartido a clave AES, derivación del nonce GCM | | | `unknown` |
| Contenido de las señales, valores de `WASafeDetectionType`, nombres y rutas de propiedades (cifrados en reposo) | | | `unknown` |

La constante de build id visible en Java (`jnidispatchI(5)`, atributo WAM 15611) es el build id de la app (`0x441bd5d0` en 2.27.2.2), no un valor de WASafe (found).

Herramientas: `waffle_token` solo hace framing del blob base64 (longitud total, primeros 32 bytes presumidos clave pública efímera, longitud del resto); no puede descifrar sin la clave privada del servidor (en el lado servidor, no en el cliente) y el KDF.

---

## 13. Claves syncd (app state)

| Elemento | Valor | Tier |
|----------|-------|------|
| Claves de mutación | `HKDF-SHA256(ikm = syncKey(32), salt = 32 x 0x00, info = "WhatsApp Mutation Keys", L = 160)` (etiqueta en `X/QRv`, 2.27.2.2) | `found` |
| División | 0-31 clave de índice (HMAC-SHA256); 32-63 clave de valor (AES-256-CBC); 64-95 clave MAC de valor (HMAC-SHA512); 96-127 clave MAC de snapshot; 128-159 clave MAC de patch | `found` |
| Registro | `iv(16) ‖ AES-CBC ciphertext ‖ valueMac(32)`; `valueMac = HMAC-SHA512(valueMacKey, op ‖ keyId(6) ‖ iv ‖ ct ‖ len8)[0:32]` (`op` 0x01 SET, 0x02 REMOVE); `indexMac = HMAC-SHA256(indexKey, UTF8(index))` | `found` |
| LT-Hash | 128 bytes = 64 lanes u16 little-endian; `expanded = HKDF-SHA256(ikm = valueMac, salt = 32 x 0x00, info = "WhatsApp Patch Integrity", L = 128)`; suma o resta de lanes mod 2^16 | `found` |
| MACs | `snapshotMac = HMAC-SHA256(snapshotKey, ltHash ‖ version8 ‖ collection)`; `patchMac = HMAC-SHA256(patchKey, snapshotMac ‖ valueMacs ‖ version8 ‖ collection)` | `found` |
| Blobs externos | clave estilo medios con info `WhatsApp App State Keys` (sección 5.2) | `found` |
| Sync key | aleatoria, no derivada de claves Signal; compartida mediante mensajes de key share de app-state | `found` |

Herramientas: ninguna en `wa-decrypt`. Detalle: [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) 5, 6.

---

## 14. Claves de llamada

| Elemento | Valor | Tier |
|----------|-------|------|
| Clave de llamada | 32 bytes aleatorios, entregados por dispositivo dentro de un `Message` cifrado con Signal (campo `call.callKey` **1**) en `<enc v type="msg" or "pkmsg">`; `session_type="pq"` marca una sesión Signal PQ | `found` |
| `generateE2EKeysV2` | `HKDF-SHA256(salt = 32 x 0x00, ikm = callKey, info = engine string, L = 46)` (`E2E_EXTENDED_V2_KEY_LENGTH`) | `found` |
| `getSecureSsrc` | HKDF-SHA256 a 4 bytes | `found` |
| Etiquetas del engine | `e2e sframe key`, `hbh srtp key`, `uplink hbh srtcp key`, `downlink hbh srtcp key`, `warp auth key`; 2.27.2.2 añade `e2e sframe key hbh dc`, `warp auth salt` (`derive_and_update_warp_mi_keys` ya no se encuentra) | `found` (cadenas), `inferred` (roles) |
| Rekey | `enc_rekey` v2 unicast / fanout recifra la clave cruda por dispositivo; v3 payload `RekeyKeyEntry` repetido, keygen **3** | `found` (forma), `inferred` (selección v3) |
| Clave base SFrame (Web / Desktop, reimplementación Cobalt, nota del research archive) | `HKDF-SHA256(ikm = rawKey[16:32], salt = rawKey[0:16], info = "e2e sframe key" + device-qualified JID, L = 32)`; keygen debe ser 2 | `inferred` (nativo Android no leído) |
| SRTP master (misma fuente) | `HKDF-SHA256(ikm = rawKey, salt = 32 x 0x00, info = deviceJid, L = 30)` = clave 16 B + salt 14 B | `inferred` |
| Claves hop-by-hop (misma fuente) | de la `<hbh_key>` del relay (30 B): `chainSalt = HKDF(ikm = key[0:14], salt = 32 x 0x00, info = "<label> salt", 32)`, `master = HKDF(ikm = key[14:30], salt = chainSalt, info = "<label> key", L)` | `inferred` |
| Layout de 46 bytes, cadenas `info` exactas de Android, cadenas SFrame / hop-by-hop | nativo, no descompilado | `unknown` |

Herramientas: `call_keys` es un expansor HKDF-SHA256 genérico (`derive(shared_secret, info, length, salt)`); no incluye etiquetas ni descifrado. Nunca afirmar que descifra una llamada.

---

## 15. Backup crypt15

| Elemento | Valor | Tier |
|----------|-------|------|
| Prefijo de archivo | protobuf delimitado `BackupPrefix`: `key_type_deprecated` 1, `wa_provided_key_data` 2, `e2ee_key_data` 3, `backup_metadata` 4, `passkey_encryption_metadata` 5, `key_type_new` 6; tipos de clave `WA_PROVIDED` 0, `E2EE_DEPRECATED` 1, `E2EE_PASSWORD` 2, `E2EE_ENCRYPTION_KEY` 3, `E2EE_PASSKEY` 4 | `found` (2.26.41.6) |
| Archivos de clave | `encrypted_backup.key` (clave raíz de 32 B), `encrypted_backup.key_id`, `password_data.key`, `passkey_data.key`, `vault_backup.key` (32 B), `prf_derived_root_key.key`, `secret_code.key` | `found` (nombres, tamaños), `unknown` (contenido de los dos últimos) |
| Etiqueta | ASCII `backup encryption` como bytes estáticos (`X/1PF`, 2.27.2.2) | `found` |
| Esquema de la herramienta | `key = HKDF-SHA256(rootKey, 32, salt = 32 x 0x00, info = "backup encryption\x01")`; AES-256-GCM sobre zlib(sqlite); IV de 16 bytes tomado del final de la cabecera con prefijo de longitud | `inferred` (esquema público tal como está codificado en la herramienta) |
| Layout de cifrado / KDF / MAC del texto cifrado en este APK | no leído | `unknown` |
| Backups protegidos con contraseña | existe el tipo de clave `E2EE_PASSWORD`; el flujo OPAQUE `encb/` (sección 10) devuelve una clave de backup mediante los campos proto `backupKeyData_` / `opaqueChallenge_`; cómo se relaciona esa clave con la clave raíz de crypt15 no está trazado | `found` (tipo de clave, campos), `unknown` (relación) |

Posible defecto de la herramienta (`inferred`, de la lectura de `crypto.hkdf_expand`): la herramienta pasa la etiqueta con un `\x01` final como `info` de HKDF, y el expand genérico añade de nuevo el byte contador `0x01`. El literal de 2.27.2.2 no tiene `\x01`, lo que encaja con la lectura de que `\x01` es el contador de expand de un HKDF de un solo bloque hecho a mano. No probado contra un backup real; `crypt15` es `partial` por ese motivo.

Herramientas: `crypt15` necesita la clave raíz de 32 bytes del llamador y, por archivo, `iv` / `header_len`.

---

## 16. Inventario de etiquetas

| Etiqueta / info / salt | Construcción | Longitud | Sección |
|------------------------|--------------|----------|---------|
| `WhatsApp <Type> Keys`, `Group History` | HKDF de medios | 80 | 5.2 |
| `non-e2ee-media-key` | clave de medios no E2EE | 32 | 5.3 |
| `<id><senderJid><modifierJid><useCase>` | clave de message-secret | 32 | 4.1 |
| `Bot Message` | etapa 1 de WASA | 32 | 4.4 |
| `WhatsApp Mutation Keys` | claves syncd | 160 | 13 |
| `WhatsApp Patch Integrity` | expansión de lanes de LT-Hash | 128 | 13 |
| `link_code_pairing_key_bundle_encryption_key` | clave del bundle de emparejamiento | 32 | 7.2 |
| `adv_secret` | secreto de emparejamiento | 32 | 7.2 |
| `shortcake-passkey-handoff-v1` | clave HMAC de handoff | 32 | 7.2 |
| `WA_TETHERED_*_V1` (7 etiquetas) | Shortcake | n/a | 9 |
| `VOPRF06-HashToGroup-`, `VOPRF06-Finalize-`, `OPAQUE_PBKDF2_SALT` | OPAQUE | 64 | 10 |
| contextos `OPRFV1-<ver>-<suite>` | DLEQ de ACS | n/a | 11 |
| `backup encryption` (+ `\x01` en la herramienta) | crypt15 | 32 | 15 |
| `e2e sframe key`, `hbh srtp key`, `warp auth key` | engine de llamadas | n/a | 14 |
| `Canonical Ent Companion Nonce Encrypt` | nonce de companion canónico | unknown | 7.2 |
| Nombres de patrón Noise | init de estado Noise | 32 | 6.1 |

---

## 17. Herramientas: `Tools/wa-decrypt`

### 17.1 Registro (research archive, 8 esquemas)

| Esquema | Estado | Dirección | Entradas que debe tener el llamador | ¿Descifra datos reales capturados? |
|---------|--------|-----------|-------------------------------------|------------------------------------|
| `pwd_wa11` | implementado | cifrar, descifrar | clave pública RSA del servidor + `key_id` / clave privada | descifrar solo blobs propios (clave privada del servidor) |
| `message_secret` | implementado | cifrar, descifrar | `message_secret`, `original_message_id`, `iv`, `aad` opcional | solo con el workaround de 17.2 |
| `media_enc` | implementado | descifrar | `media_key`, `media_type` | sí, con las salvedades de 17.3 |
| `acs_token` | implementado | parsear | `acs_token_*.xml` | solo parseo |
| `crypt15` | parcial | descifrar | clave raíz de 32 bytes, `iv` opcional, `header_len` | no probado con un archivo real |
| `call_keys` | parcial | helper HKDF | secreto, `info`, `length` | no |
| `waffle_token` | stub | framing | token base64 | no |
| `opaque` | stub | ninguna | ninguna | no |

Interfaces: CLI Python (`wa_decrypt.cli list | info | run`), librería (`load_schemes()`), port JS `js/wa-decrypt.mjs` para `messageSecret`, `media`, `pwdWa11`, `hkdf`. `--version` / `--detect` seleccionan `params_by_version`; las versiones futuras desconocidas recurren a los parámetros conocidos más recientes. Tests: 6 pasan (vector HKDF RFC 5869, message-secret, `pwd_wa11` PKCS1 + OAEP, round trips de medios, parseo real de `acs_token`, resolución de versión), ejecutados el 2026-12-31. Todos son tests de autoconsistencia; ninguno usa un blob capturado de WhatsApp.

### 17.2 `message_secret`: la cadena info está simplificada

La app deriva con un info de cuatro componentes (sección 4.1). El `derive_key` de la herramienta toma `info = original_message_id` (+ un `info_extra` opcional que `decrypt` y `encrypt` no pasan). Por tanto, un blob de un cliente real solo se descifra si el llamador pasa la **cadena info concatenada completa** como `original_message_id` (inferido de la lectura de `message_secret.py`: el valor se codifica en UTF-8 y se usa como info sin cambios; no probado). Poll Vote y Event Response además necesitan `aad` = `targetId ‖ 0x00 ‖ modifier`. La línea del README "info=originalMessageId" es la simplificación, no el comportamiento de la app. El tier propio del research archive para la estructura completa es `found` (2.26.35.8, 2.27.2.2); el round trip de la herramienta es tier `tested` solo para el vector local.

### 17.3 `media_enc`: diferencias con la app

| Elemento | App (`found`) | Herramienta |
|----------|---------------|-------------|
| Longitud HKDF | 80 bytes (`iv` 16, cipher 32, mac 32) | 112 bytes; el `ref_key` extra (80 a 112) no lo usa la app; los primeros 80 bytes son idénticos |
| Info de miniatura | `thumbnail-image` usa `WhatsApp Image Thumbnail Keys` | `APP_INFO["thumbnail-image"]` = `WhatsApp Image Keys` (discrepancia; clave incorrecta para miniaturas) |
| Tipos | 19 grupos info (sección 5.2) | solo 6 tipos de medios |
| MAC | `HMAC-SHA256(macKey, iv ‖ ciphertext)[0:10]` | igual |

---

## 18. Notas / límites

### 18.1 Alcance

| Elemento | Nota |
|----------|------|
| Método | solo estático (smali, proto extraído, `strings` / `nm`, descompilaciones Ghidra del research archive); sin interceptación de tráfico, nada ejecutado contra un servidor real |
| Secretos | ninguno reproducido; la raíz Noise fijada y la clave del servidor WASafe se referencian solo por propiedad, los valores embebidos por identidad (prefijo sha256) |
| Build | consumer `com.whatsapp` 2.27.2.2; Business `com.whatsapp.w4b` no comprobado para ninguna construcción de aquí |
| Ofuscación | todos los ids de clase son específicos del build; resolver por cadena o comportamiento |
| Tiers del research archive | donde el research archive dice `inferred`, este informe dice `inferred`; los resúmenes del registro del research archive se corrigieron contra los informes de detalle (secciones 10, 17) |
| No reverificado en esta pasada | cuerpos de algoritmo heredados de 2.26.36.1 / 2.26.41.6 (layout PKCS1, orden de mezcla Noise, pasos del link-code, layout de registro syncd, envoltorio WASafe); solo los literales listados en 1.3 se recomprobaron en 2.27.2.2 |
| No cubierto | comparación con Baileys / whatsmeow y estado del PR 2690 de Baileys (externo, no comprobado) |

### 18.2 Desconocido / sin verificar

| # | Elemento | Por qué sigue abierto |
|---|----------|-----------------------|
| U1 | Id de ciphersuite de OPAQUE, layouts de KE1 / KE2 / KE3 y del registration-record, variante AKE, contenido del envelope | máquina de estados nativa no descompilada |
| U2 | Qué librería VOPRF llama OPAQUE (libsignal VOPRF06 vs libs ACS) | ningún call site trazado; el vínculo con VOPRF06 es inferido |
| U3 | Qué stack OPAQUE atiende un login real (`libwhatsapp.so` vs Vesta / `opaque-ke`) | ambos presentes |
| U4 | Número de iteraciones PBKDF2 (`100000` se infiere de un argumento Java) | argumento del llamador, no una constante en la función nativa |
| U5 | KDF de WAFFLE del secreto compartido X25519 a clave AES, derivación del nonce GCM | no recuperado de la descompilación |
| U6 | Rotación de la clave pública del servidor WASafe, contenido de señales, valores de `WASafeDetectionType`, nombres de propiedades y archivos (cifrados en reposo) | cadenas protegidas, sin runtime |
| U7 | Transcripción de Shortcake, AEAD, mezcla del secreto KEM | Rust monomorfizado, necesita un hook en vivo |
| U8 | Consumidor de `selectedSuite` de Shortcake y significado de `XWING` | no se encontró lector; lectura inferida |
| U9 | Layouts de claves de llamada (46 B), cadenas `info` de Android, cadenas SFrame y hop-by-hop | nativo, sin descompilar; las cadenas de Cobalt no están verificadas en Android |
| U10 | Layout del texto cifrado de crypt15 en el APK, offsets de cabecera, el manejo de `\x01` en la herramienta | layout de cifrado no leído; herramienta nunca ejecutada con un archivo real |
| U11 | Derivación de `Report Token` (nativa) y la rutina GCM a nivel de byte | cuerpo nativo no leído |
| U12 | Call site del HKDF de medios y argumento de longitud en 2.27.2.2; consumidores de `non-e2ee-media-key` y call site del flag **24661** | no relocalizados |
| U13 | Si la cadena ADV llama a `oxidized-curve25519` o al proveedor Java | call site no trazado |
| U14 | Tamaño real de la clave RSA de `#PWD_WA` (2048 vs 4096) | la nota del research archive es internamente inconsistente; sin obtención en vivo |
| U15 | Noise: derivación de clave PQ, transcripción de resume IK, ubicación de TLV dentro de `ServerHello.payload` en 2.27.2.2 | no reverificado |
| U16 | Construcción de `Canonical Ent Companion Nonce Encrypt` | solo la etiqueta |
| U17 | Layout y rol del blob `#PWD_WAFFLE:12` | solo cadenas |
| U18 | Workaround de `message_secret` en 17.2 y la discrepancia de `thumbnail-image` en 17.3 | derivado de leer la herramienta, sin prueba con datos capturados |
