<!-- src-sha1: 304f436a9863f0d3eb75930acfdc537e40e9cee7 -->
# WhatsApp Android Session Import — Full RE Report
**Versión:** 2.27.2.2 | **Fecha:** 2026-12-31
**Alcance:** almacenamiento de la clave estática Noise en `keystore.xml` (dos variantes de protección), el algoritmo de descifrado basado en contraseña, el layout de `axolotl.db` como estado de Signal, el mapeo completo de campos desde una raíz de datos Android a un estado de autenticación de dispositivo primario, el modelo de autenticación de login primario, y qué cambió (o no) hasta 2.27.2.2

---

## 1. Resumen

El propio material de sesión/cuenta de WhatsApp Android — el par de claves estáticas Noise, la identidad/prekeys de Signal, los datos de registro — vive enteramente en la raíz de datos privada de la app (`/data/data/com.whatsapp/`), no detrás de un secreto exclusivo del servidor. Este report documenta, a partir de análisis estático, qué se guarda, en qué formato, y cómo un lector de nivel `found` (alguien con acceso a esa raíz de datos) reconstruye cada valor, tal como `WA_LOCAL_STORAGE.md` §5.1 verificó primero en vivo contra un dispositivo real. El alcance aquí es **el mecanismo de almacenamiento/criptografía y el mapeo de campos**, no una guía para actuar sobre la cuenta de un tercero — toda la evidencia proviene de la propia raíz de datos del dueño del dispositivo.

| Entidad | Rol | Dónde |
|---|---|---|
| Par de claves estáticas Noise (`noiseKey`) | autentica al cliente ante el servidor de chat durante el handshake Noise XX ([WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md)) | `shared_prefs/keystore.xml` |
| Clave de identidad Signal, id de registro | identidad de cuenta de libsignal | `databases/axolotl.db`, fila `identities` con `recipient_id=-1` |
| Prekey firmada | `SignedPreKeyRecordStructure` de libsignal | `databases/axolotl.db`, `signed_prekeys` |
| Sesiones / prekeys de un solo uso / sender keys | estado de ratchet E2E con pares y grupos | `databases/axolotl.db` |
| Identidad de registro (número, LID, enrutamiento) | direccionamiento del lado servidor | `files/me`, `shared_prefs/*light.xml`, pref `routing_info` |

Este es un tema distinto del **emparejamiento de dispositivos vinculados** ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)): el emparejamiento aprovisiona un dispositivo acompañante *nuevo* vía QR/código y la identidad ADV `account`/`advSecretKey`. Este report cubre la lectura del material ya registrado del dispositivo primario *existente* directamente desde disco — sin ningún handshake de emparejamiento involucrado.

> **Nota de riesgo** (heredada del writeup `tested` del research archive, la conclusión de nivel `found` no se ve afectada): presentar este material a un cliente no-Android como si fuera un dispositivo primario es el patrón que las heurísticas anti-abuso de WhatsApp están diseñadas para detectar ([WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md), [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md)); la consecuencia realista es un ban o logout forzado de ese número. Este report describe el mecanismo tal como se encontró, no un flujo de trabajo respaldado.

---

## 2. `keystore.xml`: dos variantes de protección de la clave estática Noise

`found`, ambos builds analizados (baseline 2.26.36.1, reconfirmado en 2.27.2.2 — §10).

| Clave de pref | Tipo de array | Clase que la implementa (2.27.2.2) | Clase que la implementa (builds anteriores) | Protección | Legible offline |
|---|---|---|---|---|---|
| `client_static_keypair_enc` | `0` | — (ruta sin cambios) | `C40291k6` | AES/GCM, clave guardada en **AndroidKeyStore** (alias `aes_auth_key`, vinculada a TEE) | no — necesita extracción en el dispositivo (root + hook de Keystore/Frida) |
| `client_static_keypair_pwd_enc` | `2` | `X/18W` (parsea), `X/18c` (cripto), `X/18b` (orquesta) | `C18270m9` / `C18240m6` → `C18260m8` | basada en contraseña (PBKDF2 + AES-OFB, independiente del dispositivo) | **sí** |
| `can_user_android_key_store` | boolean | `X/18W` | — | selecciona cuál de las dos variantes está activa | — |

`can_user_android_key_store=false` ⇒ la variante PWD está en uso y la clave es descifrable offline a partir de una copia fría de la raíz de datos por sí sola; `true` ⇒ la clave nunca sale del TEE y este método no aplica.

---

## 3. Algoritmo de descifrado de la variante PWD

`found` (derivación estática, ambos builds); el algoritmo y el layout de bytes fueron además confirmados `tested` contra la raíz de datos de una cuenta real y registrada en 2.26.36.1 en [WA_LOCAL_STORAGE.md §5.1](WA_LOCAL_STORAGE.md#5-axolotldb-signal-state) — ver esa sección para la derivación completa y la prueba de auto-consistencia (round-trip X25519 + chequeo de clamp Curve25519); los valores no se reproducen aquí.

### 3.1 Formato del array JSON

`client_static_keypair_pwd_enc` contiene un array JSON `[version, ciphertext, iv, salt, suffix]`:

| Índice | Campo | Contenido | Longitud |
|---|---|---|---|
| `[0]` | version | literal `2` | — |
| `[1]` | ciphertext | salida de AES-OFB | 64 B |
| `[2]` | iv | IV de OFB | 16 B |
| `[3]` | salt | salt de PBKDF2 | 4 B |
| `[4]` | sufijo de contraseña | se mantiene como string base64 crudo, **no decodificado** | 22 caracteres |

### 3.2 KDF y cifrado

```
password      = <app-fixed prefix string> + array[4]      # concatenation, then UTF-8 encode
key           = PBKDF2(HMAC-SHA1, UTF8(password), salt=array[3], iterations=16, dkLen=16 bytes)
plaintext(64) = AES-128/OFB/NoPadding(key, iv=array[2]).decrypt(array[1])
noiseKey      = { private: plaintext[0:32], public: plaintext[32:64] }   # libsignal keypair split
```

El prefijo de contraseña fijo de la app está a su vez ofuscado en el APK como una constante de string cruda con XOR por carácter con `0x12` (18). Debe re-extraerse por versión de APK desde la clase propietaria de la constante de string cruda — ver §10 para la clase propietaria en 2.27.2.2.

---

## 4. Mapeo de campos: raíz de datos Android → estado de autenticación de dispositivo primario

`found` salvo que se indique; la migración de campos en vivo (incluida la conversión `session`/`pre-key`) fue `tested` en 2.26.36.1 en [WA_LOCAL_STORAGE.md §5.1](WA_LOCAL_STORAGE.md#5-axolotldb-signal-state).

| Campo objetivo | Origen Android | Formato / nota |
|---|---|---|
| `noiseKey` `{private, public}` | `keystore.xml` → descifrar según §3 | 32+32 B, privada pre-clampeada |
| `signedIdentityKey` `{private, public}` | `axolotl.db` `identities WHERE recipient_id=-1` | `public_key` 33 B (prefijo `0x05`, recortar a 32 B), `private_key` 32 B |
| `registrationId` | `axolotl.db` `identities.registration_id` | entero |
| `signedPreKey` `{keyPair, signature, keyId}` | `axolotl.db` `signed_prekeys.record` | protobuf de libsignal, §5 |
| id de cuenta / LID / código de país | `files/me`, `shared_prefs/*light.xml` | identificadores de direccionamiento del servidor |
| `routingInfo` | pref `routing_info` (base64) | blob opaco, ≤256 B ([WA_NOISE_TRANSPORT.md §3.1](WA_NOISE_TRANSPORT.md)) |
| server-static (default del handshake) | pref `server_static_public` | clave Noise estática actual del servidor según la vio este dispositivo por última vez |
| flag `registered` | n/a | se pone a true al importar — no es en sí un campo almacenado |
| `account` (identidad de dispositivo firmada ADV), `advSecretKey` | n/a | **no requerido** para login primario — §7 |

`files/key` (158 B, serializado en Java) es la clave local de cifrado de backup para los backups crypt15 de `msgstore.db`/`wa.db` ([WA_LOCAL_STORAGE.md §7](WA_LOCAL_STORAGE.md)) — no relacionada con el login, no forma parte de este mapeo.

---

## 5. `signed_prekeys.record`: `SignedPreKeyRecordStructure`

`found` (números/tipos de campo); el layout de bytes en sí es un protobuf propiedad de **libsignal**, no parte del pipeline de extracción del `.proto` de WA ([WA_RE_METHODOLOGY.md](WA_RE_METHODOLOGY.md)) y no cubierto por el diff de proto de 2.27.2.2 — la re-verificación del layout en 2.27.2.2 es `unknown` (§13).

| Campo | # | Tipo | Contenido |
|---|---|---|---|
| id | 1 | uint32 | id de la prekey |
| publicKey | 2 | bytes(33) | prefijo `0x05` + 32 B de clave pública |
| privateKey | 3 | bytes(32) | clave privada |
| signature | 4 | bytes(64) | firma de la forma pública de 33 bytes, hecha por la clave de identidad |
| timestamp | 5 | fixed64 (LE) | milisegundos |

---

## 6. Migración del estado E2E de Signal (`axolotl.db` → almacén de sesiones)

`tested` en 2.26.36.1 (migración en vivo de 13 sesiones + 2405 prekeys, todas recargando como sesiones abiertas — [WA_LOCAL_STORAGE.md §5](WA_LOCAL_STORAGE.md#5-axolotldb-signal-state) para el esquema del que provienen estas filas).

| Tabla de `axolotl.db` | Entrada del almacén destino | Formato | Estado de migración |
|---|---|---|---|
| `sessions` | `session`, id = `<user>[_<domainType>].<device>` | idéntica byte a byte a un `SessionRecord` serializado de libsignal | copia directa |
| `prekeys` (`key_type=0`) | `pre-key`, id = `keyId` | protobuf → `{private(32), public(32, recortar 0x05)}` | directa, con desenvoltura |
| `sender_keys` | `sender-key` | los almacenes destino típicamente quieren `JSON(SenderKeyRecord.serialize())`, no el registro crudo de libsignal que guarda `axolotl.db` | **no migrada** en la corrida probada — las sesiones de grupo se re-sanan vía distribución SKDM en su lugar |
| `identities` (filas de pares) | — | confianza en el primer uso; no hay flag explícito de "confiado" que importar | no necesaria |

Mapeo de direcciones: `recipient_account_type` `0` = PN (`@s.whatsapp.net`, domain type 0), `1` = LID (`@lid`, domain type 1); una dirección de protocolo Signal se construye como `<user>[_<domainType>]` y `.{device}`.

---

## 7. El login primario no necesita ni `account` ni `advSecretKey`

`found` (lado Android, por referencia cruzada): la ruta de verificación de identidad de dispositivo firmada ADV (lógica estilo `configureSuccessfulPairing`) pertenece exclusivamente al **emparejamiento de acompañantes** ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)), una ruta de código separada de la autenticación primaria. Un dispositivo primario se autentica puramente a través del **handshake Noise XX usando `noiseKey`** ([WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md)) más el número de teléfono registrado en el `ClientPayload`. Cada campo que ese handshake necesita es derivable de la raíz de datos por sí sola según §4 — no hace falta reconstruir ningún estado de acompañante del lado servidor.

La afirmación específica de que el constructor del payload de login de un cliente móvil externo (no-WhatsApp) no envía ningún campo `account`/`advSecretKey` trata sobre código fuera del APK de WhatsApp y **no** se re-verifica aquí — nivel `unknown`, fuera del alcance de análisis estático de este repo (§13).

---

## 8. Checklist previo a la importación (volcado fresco de raíz de datos)

Operacionalmente relevante, `found`/procedural — aplica al propio volcado fresco de un dueño de dispositivo, no al de un tercero:

1. **¿Qué variante de keystore?** `client_static_keypair_pwd_enc` presente + `can_user_android_key_store=false` → aplica §3. Solo `client_static_keypair_enc` + `can_user_android_key_store=true` → la clave está vinculada al TEE, no resoluble a partir de un volcado frío.
2. **¿Coincide la versión del APK?** La constante del prefijo de contraseña (§3.2) es propiedad de una clase específica por build; re-extraerla del APK que coincida con la versión instalada en el dispositivo volcado, no de un build no relacionado.
3. **Releer cada valor en vivo** — ciphertext/IV/salt/sufijo, identidad, id de registro, prekey, routing info son todos por cuenta/por dispositivo; ninguno de ellos es una constante fija.

---

## 9. Notas operacionales

- `w:auth:key` es la etiqueta de pref/rotación en Android para la clave estática Noise (rotación estilo `AuthKeyRotationManager`). WhatsApp rota esta clave; una importación siempre debe leer el `client_static_keypair_pwd_enc` **actual**, no una copia obsoleta.
- `msgstore.db`/`wa.db` (historial de chats/contactos) no son requeridos para el login ni para la continuidad de sesión E2E — opcionales, importación separada.
- `advSecretKey`/`account` solo importan si la identidad importada en sí necesita **vincular acompañantes**, lo cual está fuera de la operación primaria simple.

---

## 10. Re-verificación en 2.27.2.2

`found` salvo que se indique. Re-chequeado contra los árboles locales de apktool de 2.27.2.2 por string/comportamiento (los nombres de clase rotan en cada build; los ids de la era 2.26.36.1 `C18240m6`/`C18260m8`/`C18270m9`/`C0UI` ya no existen en 2.27.2.2). No hay entrada relacionada en el diff de proto de 2.27.2.2 (37 cambiados / 16 sin emparejar) ni en el diff de doc_id de GraphQL/MEX — este tema no tiene `doc_id`s asociados (es criptografía local en el dispositivo, no una superficie GraphQL/MEX; contrástese con [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md)).

| Afirmación | Veredicto | Nivel | Clase en 2.27.2.2 (id anterior) |
|---|---|---|---|
| Las claves de pref `client_static_keypair_pwd_enc` / `_enc` / `can_user_android_key_store` siguen presentes | confirmado | `found` | `X/18W` |
| La variante AndroidKeyStore sigue con el alias `aes_auth_key` | confirmado | `found` | `X/18W` |
| Formato de array JSON `[version, ct, iv, salt, suffix]`, dispatch por `version==2` | confirmado, misma lógica de índices | `found` | `X/1iW` (antes `C18260m8`) |
| PBKDF2 `HmacSHA1And8BIT`, 16 iteraciones, clave de 128 bits | confirmado | `found` | `X/18c` (antes inline en `C18260m8`) |
| Cifrado AES/OFB/NoPadding, IV de 16 B, salt de 4 B | confirmado | `found` | `X/18c` |
| Password = prefijo fijo de la app + array[4] (sufijo base64 sin decodificar) | confirmado | `found` | `X/18b` → `X/18c` |
| Bytes crudos del prefijo de contraseña de la app **sin cambios** entre 2.26.36.1 → 2.27.2.2 (solo cambió el nombre de la clase propietaria, `X/0UI.A0X` → `LX/0qC;->A0Y`) | confirmado; acota la suposición general de "el prefijo rota por versión" para este prefijo específico | `found` | `LX/0qC;->A0Y` (antes `X/0UI.A0X`) |
| Se mantiene el helper de desofuscación de string XOR-18 | confirmado | `found` | `X/0qC.A00` |
| Se mantiene la orquestación de descifrado PWD, clase renombrada | confirmado | `found` | `X/18c.A02` (antes `C18270m9.A02`) |
| La etiqueta de rotación `w:auth:key` sigue presente | confirmado | `found` | `X/1TK` |
| Los strings relacionados con `axolotl.db` (`signed_prekeys`, `identities`, `sender_keys`, `routing_info`, `server_static_public`) siguen referenciados | confirmado | `found` | `JniBridge` + varios `X/*` |
| El layout de campos de `SignedPreKeyRecordStructure` (§5) sin cambios | no re-chequeado de forma independiente | `unknown`/`inferred` | — protobuf propiedad de libsignal, fuera del diff de proto de WA |
| El constructor de payload de login no-WhatsApp no envía `account`/`advSecretKey` (§7) | no re-chequeado, fuera del alcance del repo | `unknown` | — código externo, no parte del APK |

---

## 11. Distinciones clave

| Este tema | No confundir con |
|---|---|
| Leer la clave estática/estado de Signal ya emitidos del *propio* dispositivo primario desde disco | **Emparejamiento de dispositivos vinculados** ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)) — aprovisionar un acompañante *nuevo* vía QR/código de emparejamiento y el intercambio de identidad ADV |
| `noiseKey` = el par de claves **estáticas** Noise usado en cada handshake | las claves **efímeras** del handshake Noise XX, generadas por conexión ([WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md)) |
| Envoltura de clave criptográfica local basada en contraseña (tipo 2) de `keystore.xml` | **contraseña de cuenta / login OPAQUE** del lado servidor (`#PWD_WA`) en [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) — credencial no relacionada, misma área del repo |
| `files/key` (clave local de cifrado de backup para `msgstore.db`/`wa.db`) | la clave estática Noise — propósito distinto, archivo distinto, no necesaria para el login |

---

## 12. Notas / límites

- Todo el análisis aquí es estático (inspección de APK/smali/strings); los únicos ítems que este report toma de una prueba **en vivo** son los marcados explícitamente `tested` en §3, §4 y §6, todos acotados a WhatsApp **2.26.36.1** y documentados por completo (con la prueba en vivo) en [WA_LOCAL_STORAGE.md §5.1](WA_LOCAL_STORAGE.md#5-axolotldb-signal-state) — no repetidos aquí para evitar duplicar esa sección.
- Los valores reales de sesión (claves, número de teléfono, LID, id de registro, bytes de routing-info) del ejemplo trabajado del research archive intencionalmente **no se reproducen** en este report (según política del repo: sin datos reales de cuenta).
- El layout exacto de campos de `SignedPreKeyRecordStructure` (§5) es `unknown`/`inferred` en 2.27.2.2 — es un protobuf interno de libsignal fuera de la extracción del `.proto` de WA de este repo y fuera del diff de proto de 2.27.2.2; no re-verificado de forma independiente en esta pasada.
- La afirmación en §7 sobre el contenido del payload de login de un cliente externo no-WhatsApp es `unknown` aquí — describe código fuera del APK de WhatsApp y está fuera del alcance de análisis estático de este repo; incluida solo porque la evidencia del research archive la cita para explicar por qué `account`/`advSecretKey` no bloquean el login primario.
- La variante vinculada a AndroidKeyStore (`client_static_keypair_enc`, §2) no se analiza más a fondo — extraer una clave vinculada al TEE necesita herramientas en el dispositivo/a nivel de root, fuera del análisis estático de APK.
- No aplican `doc_id`s de GraphQL/MEX a este tema (confirmado contra el catálogo de 2.27.2.2 de [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md)) — el mecanismo es enteramente criptografía local en el dispositivo y almacenamiento SQLite, no una superficie wire/GraphQL.
- No re-verificado en esta pasada: si la *ubicación* de la constante del prefijo de contraseña de la app (a diferencia de su valor en bytes, confirmado sin cambios en §10) es estable en builds posteriores más allá de 2.27.2.2 — la guía del research archive es re-extraerla siempre por versión objetivo.
