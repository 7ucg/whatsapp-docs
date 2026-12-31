<!-- src-sha1: 9ac0aeae0f85e804ff5ab7d0438508b5e39e4fbd -->
# WhatsApp Emparejamiento de Dispositivo Vinculado — Full RE Report
**Versión:** 2.26.41.6 | **Fecha:** 2026-10-17
**Alcance:** lado del dispositivo primario del emparejamiento de companion, flujo QR, flujo de número de teléfono / código de emparejamiento, stanzas `pair-device` y `pair-success`, material de claves, identidad de dispositivo firmada ADV y lista de índices de clave, lista de dispositivos y límites, desvinculación, errores, comparación con Baileys

---

## 1. Qué es (técnicamente)

Un dispositivo vinculado (companion) es un segundo endpoint de la misma cuenta. El teléfono primario lo autoriza produciendo una identidad firmada ADV (account device verification) sobre la clave de identidad del companion. Todas las afirmaciones son análisis estático del APK decompilado; nada fue capturado en el cable. Tier: **found** = leído en código, **inferred** = deducido del código, **unknown** = no resuelto.

Los nombres obfuscados son por build y fueron re-resueltos a partir de strings estables en 2.26.41.6. El cuerpo del reporte es 2.26.41.6; una re-verificación parcial en 2.27.2.2 (consumer, estática, 2026-12-31) está etiquetada inline y resumida en 1.1; el encabezado no se actualiza porque 5.2, 6.2, 8.x y 9.5-9.6 no fueron releídos.

| Entidad | Nombre en 2.26.41.6 | Rol |
|--------|----------------|------|
| Orquestador QR/pairing | `C45850K0w` (prefijo de log `CompanionDeviceQrHandler`) | parsea el QR, construye protos ADV, envía `pair-device` |
| Constructor de IQ `pair-device` | `RunnableC46606KYf` | construye el IQ |
| Helper de request/response `pair-device` | `KRI` (`devicePairRequest/*`) | envía, reintenta, parsea `device` / `companion-props` / hints de reintento |
| Router de errores | `C44661Jem` | mapea código de error del servidor a callback de UI |
| Parser del string QR | `C45741Jxy` → `C45423Jrn` | payload QR a datos de pairing |
| Datos de pairing parseados | `C44423JaU` | ref, claves del companion, adv secret, plataforma |
| Util ADV | `C24270w6` (`CompanionDeviceAdvUtil`) | rawId, key index, timestamp, construcción y firma de la key-index-list |
| Actualizador de key-index-list | `C24250w4` (`DeviceKeyIndexListUpdateHandler`) | empuja la lista firmada al servidor |
| Verificador ADV | `C24230w2` (`DeviceADVInfoHandler`) | verifica identidades y listas vistas en el cable |
| Handler de notificación de lista de dispositivos | clase anónima en `C1S0` (`DeviceUpdateNotificationHandler`), `RunnableC29334CoL` | notificación `devices` |
| Handler de notificación de código de vínculo | `C10J` (`LinkCodeCompanionRegNotificationHandler`) | notificación id 252 |
| Gestor de código de vínculo (primario) | `KZ3` (código ingresado, `primary_hello`), `KYB` (`companion_finish`), `C10L`, `C77` | flujo de código de emparejamiento |
| Util de criptografía de código de vínculo | `K1T` (`CompanionRegWithLinkCodeUtil`) | HKDF, PBKDF2, base32 |
| Gestor de dispositivos | `C0XQ` (`companion-device-manager`) | lista, logout |
| Helper de remoción | `C28905Ch6` (`DeviceRemoveRequestProtocolHelper`) | `remove-companion-device` |
| Wrapper de curva Signal | `C38851hm` | proveedor `org.whispersystems.curve25519` "best" |
| Clases proto ADV | `C25815BBy`, `C25792BBb`, `C25785BAt`, `C25786BAu`, `BCB` | ver sección 5 |
| DeviceProps | `C43105IrG` (enum `EnumC25120ArW`) | `companion-props` en el resultado de `pair-device` |
| Client props | `C43107IrI` | hijo `client-props` |
| Tipo de cuenta/encriptación | `EnumC32116E1o` | `E2EE` 0, `HOSTED` 1, `NON_E2EE` 2 |

Existen tres modos de entrada en la UI primaria (`EnumC26221BZl`): `QR_CODE`, `PHONE_NUMBER_AND_CODE`, `EXTERNAL_DEEPLINK_QR_CODE` (found; 2.27.2.2: los tres nombres siguen presentes en `X/Pv4`).

El mismo APK también contiene el código de registro con rol de companion (máquina de estados `C0YS`, logs `companion/registration/*`). Está fuera del alcance; solo se describen las partes necesarias para explicar qué recibe el primario (sección 9.6).

### 1.1 Mapa de nombres para 2.27.2.2 (consumer, re-resuelto por strings; found)

Todo id obfuscado de este reporte es un id de 2.26.41.6 salvo que se indique lo contrario; los ids rotan por build y varios ids de 2.26.41.6 ahora nombran clases no relacionadas en 2.27.2.2 (p. ej. `LX/R9f`, `LX/RAN`, `LX/RA1`, `LX/RUe` existen pero no son los mensajes de silent-linking). Ids re-resueltos, emparejados por el string citado, no por posición:

| Rol (id 2.26.41.6) | id 2.27.2.2 | Emparejado por |
|---------------------|-------------|------------|
| Orquestador QR/pair (`C45850K0w`) | `X/R1N` | `CompanionDeviceQrHandler/handleQrCode/invalid qr code, missing companion identity key or adv secret`, `Hosted pairing is not supported`, `startPairDevice invalid local ts`, timeout de 32000 ms (`0x7d00`) |
| Constructor del IQ `pair-device` (`RunnableC46606KYf`) | `X/RRi` | `defense mode friction triggered`, `pairing for hosted device is not supported on the consumer build`; aquí se leen los flags **29500** (`0x733c`), **18193** (`0x4711`), **28161** (`0x6e01`) |
| Helper de request/resultado `pair-device` (`KRI`) | `X/RIx` | `retry-after-challenges`, `retry-with-method`, `shortcake-with-passkeys`, `companion_qr_origin_source`, `retry-ts`, `encryption-metadata`, `client-props`; código de resultado 219 (`0xdb`), `ttl` 432000 s (`0x69780`), retardo de reintento 3000 ms x 3.0 |
| Parser del string QR (`C45741Jxy`) | `X/QxU` | `linked_devices#`, `invalid ref` |
| Util ADV / actualizador de key-index-list / verificador (`C24270w6` / `C24250w4` / `C24230w2`) | `X/14v` / `X/14u` / `X/14s` | `CompanionDeviceAdvUtil`, `getTimestampSec invalid ts` / flag **477** (`0x1dd`), `key index list update fails for more than 5 times` / `fail to verify account signature`, `advTimestampMismatch`, `incoming key-index not matching local state` |
| Handler de notificación de lista de dispositivos (clase anónima en `C1S0`) | `X/14r` (`unknown type of device notification`), `SyncDeviceNotificationRunnable` = `X/F6x` | strings |
| Handler de notificación de link-code (`C10J`) / lado hello y `primary_hello` (`KZ3`) / procesamiento de `companion_finish` (`KYB`) / util de link-code (`K1T`) | `X/17f` / `X/RRw` / `X/RQr` / `X/QzP` | `LinkCodeCompanionRegNotificationHandler`, `companion_finish`; `companion hello is null or expired`; `primary identity doesn't match`, `invalid linkCodePairingWrappedKeyBundleDecrypted`; `CompanionRegWithLinkCodeUtil`, PBKDF2 en `QzP.A02` |
| Helper de remoción (`C28905Ch6`) | `X/JgR` | `DeviceRemoveRequestProtocolHelper`, `remove-companion-device`, 32000 ms |
| Router de errores (`C44661Jem`) | `X/RMO` / `X/RMN` (callbacks `onCompanionPlatformRestricted`, `onCompanionTooOld`) | `receive 465 error`; el método de ruteo en sí no fue re-trazado |
| DDL de la tabla devices (`C1h8`) | `X/29D` | `history_sync_config_protobuf` |
| DeviceProps / PlatformType (`C43105IrG` / `EnumC25120ArW`) | `X/28X` / `X/Q47` | constantes `*_FIELD_NUMBER`; ordinales `0x0`..`0x1e` |
| Client props (`C43107IrI`) | `X/PXB` | campos proto (3.6) |
| Tipo de cuenta/encriptación (`EnumC32116E1o`) / modos de entrada (`EnumC26221BZl`) / caracteres de plataforma QR (`EnumC26332BbY`) | `X/DcO` (`A02` = HOSTED) / `X/Pv4` / `X/Pzi` | chequeo hosted `(accountType == HOSTED) == (platform == 0x14)` en `R1N`; tablas de strings de los enums |

No re-resueltos en 2.27.2.2 (se mantienen con sus ids de 2.26.41.6): `C0XQ` device manager, `C38851hm` wrapper de curva (la clase estándar `org.whispersystems.curve25519.NativeCurve25519Provider` sigue existiendo), las clases proto ADV `C25815BBy` / `C25792BBb` / `C25785BAt` / `C25786BAu` / `BCB` (los layouts de campos están re-verificados en 5.1), constantes de prefijo de `AbstractC051108f`.

Re-verificado en 2.27.2.2 (estático, `found`): strings de parseo QR, `Canonical Ent Companion Nonce Encrypt` (`QzP`), `shortcake-passkey-handoff-v1` (`X/Qn0`), los strings de chequeo local de 3.2, el límite de 5 fallos y los timeouts de 5.3/7.1 (32000 ms), las constantes de retardo de reintento de `pair-device` (3000 ms, factor 3.0; el conteo de 3 reintentos no fue releído), `ttl` 432000, flags 477 / 3816 (`0xee8`, `X/17f`) / 15550 (`0x3cbe`) / 18193 / 28161 / 29500, `md_linked_devices_max_devices_limit`, `at_device_limit`, los strings de log de verificación ADV de 5.5, `device_id should be 99 for hosted device`, alfabeto del link-code, `invalid-primary-adv-key-length`, `pairing_handoff_proof`. Los cambios encontrados están etiquetados inline (2.27.2.2) en 3.1, 3.6, 3.7, 5.2a, 6.3, 7.2, 9.3, 9.3a, 9.3b y 9.3c.

---

## 2. Rutas de emparejamiento de un vistazo

| Ruta | Disparador en el primario | El primario envía | Secreto que vincula primario y companion |
|------|--------------------|---------------|----------------------------------------|
| QR | escaneo de `https://wa.me/settings/linked_devices#<payload>` (o `whatsapp://settings/linked_devices#<payload>`) | `iq xmlns=md` `pair-device` | `adv secret` del campo 4 del QR |
| Número de teléfono + código | `notification` `link_code_companion_reg` etapa `companion_hello`, el usuario escribe el código de 8 caracteres | `primary_hello`, luego (tras `companion_finish`) el mismo `pair-device` | `adv secret` derivado de dos resultados X25519 más un random (sección 4.4) |

Ambas rutas convergen en un único objeto `C44423JaU` y un único IQ `pair-device` (found: `KYB` construye `C44423JaU` a partir del bundle de `companion_finish` con el mismo constructor `C45850K0w.A01` que usa para QR).

---

## 3. Flujo QR (lado primario)

### 3.1 Payload del QR

`C45741Jxy.A01` quita el prefijo `https://wa.me/settings/linked_devices#` o `whatsapp://settings/linked_devices#` y decodifica la URL del resto. `A02` divide por `,` (found):

| Idx | Contenido | Codificación | Uso |
|-----|---------|----------|-----|
| 0 | `ref` | string | referencia de pairing; una ref que empieza con `CAPI_` es rechazada (`invalid ref`) |
| 1 | clave pública del companion | base64 | enviada como `pub-key`, salt para la clave de nonce (3.4). Nombre inferido: clave estática Noise (`companion_server_auth_key_pub` en la ruta del código) |
| 2 | clave de identidad del companion | base64, 32 bytes, el parser antepone `0x05` (tipo Curve25519) | firmada por la firma de cuenta |
| 3 | `adv secret` | base64 | clave HMAC para el wrapper ADV |
| 4 | código de plataforma (opcional) | un carácter | se mapea a un tipo de plataforma; `j` = dispositivo hosted |

- Menos de 3 partes: `qrData/processQR/error/invalid_code parts`. Falta la clave de identidad o el adv secret (QR antiguo de 3 campos): `invalid qr code, missing companion identity key or adv secret` → código local **-9**.
- Tabla de caracteres de plataforma (independiente de `EnumC26221BZl`, `EnumC26332BbY`): `0` UNKNOWN, `1` CHROME, `2` EDGE, `3` FIREFOX, `4` IE, `5` OPERA, `6` SAFARI, `7` DESKTOP, `8` UWP, `9` OTHER_WEB, `a` IOS_TABLET, `b` IOS_PHONE, `c` IOS_CATALYST, `d` ANDROID_TABLET, `e` ANDROID_PHONE, `f` ANDROID_AMBIGUOUS, `g` WEAR_OS, `i` AR_DEVICE, `j` HOSTED_DEVICE, `k` VR, `l` SMARTGLASSES, `n` WAIL_WAI, `o` WAIL_ALEXA (found). (2.27.2.2: la tabla en `X/Pzi` también tiene `h` AR_WRIST (entre `g` e `i`; ausente de la lista anterior) y `p` AUTOMOTIVE después de `o`; `m` no se usa; la lista de 2.26.41.6 anterior no cambia en lo demás, found.) Solo se usa para el chequeo de hosted y el logging (3.2).

### 3.2 Chequeos locales antes de enviar algo

| Chequeo | Código | Código local |
|-------|------|------------|
| el QR tiene clave de identidad y adv secret | `C45850K0w.A01` | -9 |
| flag de hosted consistente: `(accountType == HOSTED) == (platform int == 20)` | `A01` | -13 |
| otro pairing ya en curso (`kri.A0N`, o el gestor de dispositivos companion ocupado) | `A04` | -17 |
| timestamp ADV local válido (`C24270w6.A00() != -1`) | `A04` | -8 |
| companion hosted | `A04`: `Hosted pairing is not supported` | -10 |
| se necesita fricción de defense-mode | `RunnableC46606KYf`: `defense mode friction triggered` | -20 (reintentar con challenges) |

El pairing hosted está bloqueado del lado cliente en este build (`pairing for hosted device is not supported on the consumer build`).

### 3.3 Antes del IQ: limpieza de syncd y key index

1. Si el estado de syncd está sucio (`sync-manager/shouldCleanUpSyncdOnPairing`), la app primero limpia syncd y luego continúa (`handleSyncdDirty clean syncD before companion dereg`) (found).
2. `incrementCurrentKeyIndex` (en `RunnableC46617KYr`):
   - sin rawId ni index almacenados: nuevo rawId aleatorio, index 1;
   - sin companions vinculados: `rawId + 1`, el index se mantiene en 1;
   - existen companions: `currentIndex + 1`; en overflow, rawId + 1 y se cierra sesión de todos los dispositivos (`C24270w6.A03`).
3. `ts = C24270w6.A00()` (sección 5.4).

### 3.4 Qué se construye

En `C45850K0w.A00`, con `E` = clave de identidad del companion (32 B, raw), `P` = par de claves de identidad del primario (Curve25519), `S` = adv secret:

| Paso | Operación | Tier |
|------|------|------|
| 1 | `ADVDeviceIdentity` `{rawId, timestamp=ts, keyIndex=currentIndex, accountType, deviceType}` | found |
| 2 | firma de cuenta = `Curve25519 sign(P.priv, prefix ‖ details ‖ E)`; prefijo `06 00` (hosted `06 05`) | found |
| 3 | `ADVSignedDeviceIdentity` `{details, accountSignatureKey = P.pub, accountSignature}` (`deviceSignature` vacío: el companion lo agrega) | found |
| 4 | `ADVSignedDeviceIdentityHMAC` `{details = serializado del paso 3, hmac = HMAC-SHA256(key = S, data = bytes del paso 3), accountType}`; para hosted los datos son `06 05 ‖ bytes` | found |
| 5 | `BCB` (ADVKeyIndexList) de `C24270w6.A01`, firmado por `A02` → `ADVSignedKeyIndexList` (5.3) | found |
| 6 | clave de nonce `K = HKDF-SHA256(salt = pub-key, IKM = S, info = "Canonical Ent Companion Nonce Encrypt", 32 B)`, envuelta como hijo `pem` | found (derivación); propósito inferido |
| 7 | `encryption-metadata` opcional (`C38898Gvq`): `encrypted_key`, `nonce`, `encrypted_data`, `auth_tag`, de `AuthProofHelper` (encriptación de la contraseña de la cuenta, label `rsa2048`) | found (estructura); qué prueba es unknown |
| 8 | `client-props` opcional (`C43107IrI`, sección 3.6) | found |

Detalle del paso 6: el nodo `pem` está etiquetado `version=1`, `algorithm=rsa2048`, `ttl ts_s = 5 días`, `key_id=1`, pero su hijo lleva `key.getEncoded()` de la salida HKDF de 32 bytes (`SecretKeySpec` algoritmo `AES-GCM`). La etiqueta y el contenido no coinciden; por qué es unknown. El uso en el servidor es inferido (el servidor encripta un nonce por dispositivo para el companion; cf. columna `companion_meta_nonce`).

### 3.5 El IQ `pair-device` (primario → servidor)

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

Found: todos los nombres de hijos, el valor del atributo `ts` (el timestamp de la key-index-list), timeout **32000 ms** (`c10140Tq.A0Q(…, 219, 32000L)`). `companion_qr_origin_source` es `1` para el valor de entrada 3 y `2` para el valor de entrada 5 (el significado de los enteros de entrada es unknown). El orden exacto de los hijos y la rama de `companion_qr_origin_source` están parcialmente dañados por el decompilador; tratar el orden como no verificado.

### 3.6 `client-props` (`C43107IrI`)

| Campo | Número | Tipo | Se establece cuando |
|-------|--------|------|----------|
| `isChatDbLidMigrated` | **1** | bool | migración de LID en la DB de chat completada |
| `isSyncdPureLidSession` | **2** | bool | presente el flag de sesión syncd pure-LID |
| `isSyncdSnapshotRecoveryEnabled` | **3** | bool | flag de recuperación |
| `isHsThumbnailSyncEnabled` | **4** | bool | flag de miniatura de history-sync |
| `subscriptionSyncPayload` | **5** | bytes | se construye cuando md sync está habilitado (`buildSubscriptionSyncPayload`) |
| `isBotJidDbMigrated` | **6** | bool | JID de bot migrado en la DB |
| `companionAddPeerPayload` | **7** | bytes | (2.27.2.2, found: campo en `X/PXB`; presente en el proto de 2.26.45.10, ausente en 2.26.41.6; qué lo llena no está trazado) |
| `isCompanionRegistrationFgsEnabled` | **8** | bool | (2.27.2.2, found: el campo existe, desde 2.26.45.10; el nombre sugiere un flag de foreground-service para el registro de companion, inferred) |
| `isCompanionPairingProgressUiEnabled` | **10** | bool | (2.27.2.2, found: el campo existe, desde 2.26.47.6; el nombre sugiere un flag de UI de progreso de pairing, inferred; el campo 9 no está definido) |

### 3.7 Manejo del resultado (`KRI.CFS`)

Hijos del resultado exitoso (found):

| Hijo | Uso |
|-------|-----|
| `device` attr `jid` | el nuevo `DeviceJid` del companion; el device id **99** se mapea a la entrada de plataforma hosted |
| `companion-props` | proto `DeviceProps` (`C43105IrG`): `os` **1** (string), `version` **2** (message), `platformType` **3** (enum), `requireFullSync` **4** (bool), `historySyncConfig` **5** (message); (2.27.2.2: también `deviceName` **6**, string; campos 1-6 re-verificados en `X/28X`, found) |
| `retry-ts` attr `ts` | el servidor pide un timestamp más nuevo; la app reintenta (`RunnableC46585KXj`) |
| `retry-after-challenges` | hijos `friction` (attr `variant`, debe ser `1`, `location` opcional "lat,lon") o `passkey-create` (attr `created`) |
| `retry-with-method` | hijos `qr-code` o `shortcake-with-passkeys`; si está presente el segundo, se guarda la clave de handoff de 32 bytes (HKDF del adv secret, info `shortcake-passkey-handoff-v1`) (`PairingHandoffKeyHolder`), controlado por un abprop (2.27.2.2: string y key holder re-verificados; la clave luego controla el flag `handoffSkip`, 9.3c) |

En éxito, la app guarda el registro de dispositivo `CJY` (string base64 aleatorio de 24 bytes, `adv_key_index` = index actual, `requireFullSync`), guarda el timestamp de la key-index-list como `adv_timestamp_sec` (`C24270w6.A05`), e inicia el estado de history sync (`C8N`).

Fallo de entrega (`Bog`): hasta **3** reintentos, demora `3000 * 3^(n-1)` ms (3 s, 9 s, 27 s) si el flag de reintento está activo (found); luego el callback de error.

---

## 4. Flujo de número de teléfono / código de emparejamiento (lado primario)

### 4.1 Pasos

| # | Dirección | Stanza / acción | Clase |
|---|-----------|-----------------|-------|
| 1 | companion → servidor → primario | `notification` `link_code_companion_reg`, `stage=companion_hello` | `C10J` (id 252) |
| 2 | primario | guarda el hello, muestra la notificación push → `CompanionHelloConfirmationActivity` / pantalla de ingreso de código | `C10J`, `C77`, `JYJ` |
| 3 | usuario | escribe el código de 8 caracteres | `LinkedDevicesEnterCodeActivity` |
| 4 | primario → servidor | `iq xmlns=md type=set` `link_code_companion_reg stage=primary_hello` | `KZ3` (timeout 120000 ms) |
| 5 | servidor → primario | `notification` `stage=companion_finish` | `C10J` → `KYB` caso 0 |
| 6 | primario → servidor | IQ `pair-device` (sección 3.5) | `C45850K0w` |
| 7 | otras etapas | `refresh_code` (el primario pide refrescar el código, attr `force_manual_refresh`) | `C10J` |

### 4.2 Notificación `companion_hello` (found)

| Hijo | Uso |
|-------|-----|
| `link_code_pairing_wrapped_companion_ephemeral_pub` | clave efímera X25519 del companion, envuelta con el código (4.3) |
| `companion_server_auth_key_pub` | luego se convierte en el `pub-key` de `pair-device` |
| `link_code_pairing_ref` | referencia de sesión (string) |
| `companion_platform_id` | string de id de plataforma |
| `companion_platform_display` | nombre de display |
| attr `should_show_push_notification` | `true` → notificación push |

Estado guardado (`C77`/`CE4`, JSON en SharedPrefs `companion_reg_with_link_code_companion_hello_info_json`): ref, id de plataforma, clave envuelta, server auth key, expiración `now + min(360000, flag 3816 * 1000)` ms. Hello expirado o ausente → "companion hello is null or expired" (estado de UI 2). Un hello más nuevo con una ref distinta cancela la ref anterior (`KRJ.A00(oldRef, "true")`).

### 4.3 Criptografía de código y envoltura (found)

| Elemento | Valor |
|------|-------|
| Código | 5 bytes aleatorios → 8 caracteres, 5 bits cada uno, alfabeto `123456789ABCDEFGHJKLMNPQRSTVWXYZ` (32 símbolos, sin `0 I O U`) (`K1T.A00`, generado por el companion) |
| Código → clave | PBKDF2-HMAC-SHA256, **131072** iteraciones, 256 bits, contraseña = caracteres del código, salt = primeros 32 bytes del blob envuelto (`K1T.A02`) |
| Clave efímera envuelta | `[salt 32 ‖ IV 16 ‖ texto cifrado AES-256-CTR]`, texto plano = clave pública X25519 de 32 bytes; la longitud debe ser ≥ 48 |
| Respuesta del primario | el primario genera su propio par de claves efímero, envuelve su clave pública de la misma forma (salt fresco de 32 B, IV de 16 B, mismo código) |

### 4.4 `primary_hello` y `companion_finish`

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md">
  <link_code_companion_reg stage="primary_hello">
    <link_code_pairing_wrapped_primary_ephemeral_pub>salt32‖iv16‖ct</…>
    <primary_identity_pub>32 B primary identity key</primary_identity_pub>
    <link_code_pairing_ref>ref</link_code_pairing_ref>
  </link_code_companion_reg>
</iq>
```

Hijos de la notificación `companion_finish`: `link_code_pairing_wrapped_key_bundle`, `companion_identity_public`, `link_code_pairing_ref`. Procesamiento en el primario en `KYB` caso 0:

1. `eph = X25519(primary eph priv, companion eph pub)` (guardado en el momento de `primary_hello`).
2. Layout del bundle `[salt 32 ‖ nonce 12 ‖ texto cifrado+tag AES-256-GCM]`, mínimo 44 bytes.
3. Clave = HKDF-SHA256(salt = salt del bundle, IKM = `eph`, info = `link_code_pairing_key_bundle_encryption_key`, 32 B).
4. Texto plano = `identidad pública del companion (32) ‖ identidad pública del primario (32) ‖ random (32)`.
5. Chequeos: la identidad del primario debe ser igual a la propia clave de identidad; la identidad del companion debe ser igual a `companion_identity_public` de la notificación; de lo contrario se descarta la ref y la UI recibe un estado de error.
6. `adv secret = HKDF-SHA256(salt = 32 bytes cero, IKM = eph ‖ X25519(primary identity priv, companion identity pub) ‖ random, info = "adv_secret", 32 B)` (`K1T.A03`).
7. Clave de handoff = HKDF(adv secret, info `shortcake-passkey-handoff-v1`) (también guardada en `C44423JaU`).
8. `C44423JaU` se construye con `pub-key` = `companion_server_auth_key_pub`, identidad del companion, adv secret → mismo IQ `pair-device` que el QR.

El ECDH efímero externo existe (es el IKM del HKDF del paso 3). Una nota de un build anterior decía "no ECDH in this stage"; eso es incorrecto para este build.

Marcadores de error en el lado primario: `getCompanionPairingDataOnCompanionFinish ref not exists`, `decryption fail`, `primary identity doesn't match`, `companion identity doesn't match`, `invalid linkCodePairingWrappedKeyBundleDecrypted` (found).

---

## 5. Identidad de dispositivo firmada ADV

### 5.1 Campos del proto (found, de los strings del layout lite-proto)

| Mensaje | Clase | Campo | Número | Tipo |
|---------|-------|-------|--------|------|
| `ADVDeviceIdentity` | `C25815BBy` | `rawId` | **1** | uint32 |
| | | `timestamp` | **2** | uint64 |
| | | `keyIndex` | **3** | uint32 |
| | | `accountType` | **4** | enum (`EnumC32116E1o`) |
| | | `deviceType` | **5** | enum (`EnumC32116E1o`) |
| `ADVSignedDeviceIdentity` | `C25792BBb` | `details` | **1** | bytes |
| | | `accountSignatureKey` | **2** | bytes |
| | | `accountSignature` | **3** | bytes |
| | | `deviceSignature` | **4** | bytes (establecido por el companion) |
| `ADVSignedDeviceIdentityHMAC` | `C25785BAt` | `details` | **1** | bytes |
| | | `hmac` | **2** | bytes |
| | | `accountType` | **3** | enum |
| `ADVKeyIndexList` | `BCB` | `rawId` | **1** | uint32 |
| | | `timestamp` | **2** | uint64 |
| | | `currentIndex` | **3** | uint32 |
| | | `validIndexes` | **4** | uint32 empaquetado |
| | | `accountType` | **5** | enum |
| `ADVSignedKeyIndexList` | `C25786BAu` | `details` | **1** | bytes |
| | | `accountSignature` | **2** | bytes |
| | | `accountSignatureKey` | **3** | bytes (solo hosted) |

Los números de campo y los tipos de wire se leen de la información del mensaje generado; los nombres coinciden con los mensajes canónicos de ADV. Nombres del enum: `EnumC32116E1o` valores E2EE 0, HOSTED 1, NON_E2EE 2.

### 5.2 Prefijos de firma y algoritmos

| Prefijo | Constante | Datos firmados / con MAC | Firmante | Tier |
|--------|----------|---------------------|--------|------|
| `06 00` | `AbstractC051108f.A0F` | firma de cuenta: `‖ details ‖ identidad pública del companion` | clave de identidad del primario | found |
| `06 05` | `A0G` | variante hosted de la firma de cuenta; también antepuesta a los datos del HMAC para hosted | clave de identidad del primario / adv secret | found |
| `06 01` | `A0H` | firma de dispositivo: `‖ details ‖ identidad del companion ‖ accountSignatureKey` | clave de identidad del companion | found (lado verificación) |
| `06 06` | `A0I` | variante hosted de la firma de dispositivo | clave de identidad del companion | found (lado verificación) |
| `06 02` | `A0J` | `ADVSignedKeyIndexList`: `‖ details` | clave de identidad del primario | found |
| `06 07` | `A0K` | atestación non-E2EE ("hybrid") (`AeaUtils`), no es un prefijo de key-index-list | clave de identidad del primario | found |

- Primitiva de firma: `C38851hm.A00("best")` carga `org.whispersystems.curve25519.OpportunisticCurve25519Provider`; `A03` = `calculateSignature(random 64 B, priv, msg)`, `A01` = `verifySignature` (firma de 64 bytes), `A02` = `calculateAgreement`. Las claves son de 32 bytes con byte de tipo `5`. Entonces, firmas Curve25519 de la librería curve25519 de Signal (estilo XEdDSA, inferido de la librería, no del nombre del algoritmo). La elección del proveedor nativo vs Java se decide en runtime (unknown cuál se usa en un dispositivo dado).
- HMAC: `HmacSHA256` vía `javax.crypto.Mac` (`AbstractC38971i1.A00`).

#### 5.2a Algoritmo de firma confirmado nativamente — `oxidized-curve25519` / XEdDSA (decompilación nativa, build 2.26.36.1, found)

La §5.2 nombra la primitiva solo a partir de la carga del proveedor del lado Java y marca "estilo XEdDSA" como inferido de la elección de librería, no del nombre del algoritmo. La decompilación nativa de `libwhatsapp.so` (2.26.36.1) resuelve esto de forma independiente y eleva el algoritmo de firma de `accountSignature`/`deviceSignature` del ADV y de `ADVSignedKeyIndexList` a tier **found**: es **XEdDSA sobre Curve25519**.

WhatsApp incluye una segunda implementación nativa de Curve25519, previamente no documentada — `oxidized-curve25519`, una librería Rust distinta del stack `org.whispersystems.curve25519` de §5.2 (`C38851hm`/`OpportunisticCurve25519Provider`) y de la clásica `libcurve25519.so` nativa. Está registrada vía JNI como `Java_com_whatsapp_infra_security_sandbox_OxidizedCurve25519_nativeRegister` (`@0x001124fd`). Strings de ruta de código fuente Rust embebidos en el binario nombran el algoritmo directamente:

| Ruta de origen (string found) | Contenido |
|---|---|
| `xplat/whatsapp/security/oxidized-curve25519/src/xeddsa.rs` | **XEdDSA** — la construcción de firma X25519→Ed25519 (el esquema de Signal) |
| `xplat/whatsapp/security/oxidized-curve25519/src/vrf.rs` | Una función verificable aleatoria (VRF), también expuesta por la misma lib |
| `xplat/whatsapp/security/oxidized-curve25519/src/elligator.rs` | Mapa de codificación de puntos Elligator2 |
| `third-party/rust/vendor/curve25519-dalek-4.1.3/src/{edwards,scalar}.rs` | Aritmética subyacente de cuerpo/puntos: **curve25519-dalek 4.1.3** |

(Cambiado desde 2.26.36.1, delta de native-lib, found por `nm -D`/strings, sin decompilar: en 2.26.49.6 el export `OxidizedCurve25519_nativeRegister` ya no está en `libwhatsapp.so` y el crate `oxidized-curve25519` (`xeddsa_sign`/`xeddsa_verify`, `curve25519-dalek 4.1.3`) lo llevan `librust.so` y `libwhatsappmerged.so`; el `librust.so` de 2.27.2.2 todavía tiene `liboxidized_curve25519_jni.so` y `VEdDSA_25519_SHA512_Elligator2`, con `ed25519-dalek 2.2.0` eliminado. La dirección `@0x001124fd` de arriba es solo de 2.26.36.1. El cableado de sign/verify no fue re-verificado en 2.27.2.2.)

Más evidencia por string de la ruta de verificación (`VerifySignature: …`, `verifySignature`). Entonces: las firmas de cuenta/dispositivo del ADV (`06 00`/`06 01`/`06 05`/`06 06`) y la firma de la key-index-list (`06 02`) corren sobre **XEdDSA sobre Curve25519**, construida sobre `oxidized-curve25519` / `curve25519-dalek 4.1.3` — found, no inferido por convención.

**Aún unknown** (no resuelto por este pase nativo): los puntos de llamada exactos que ligan esta lib nativa al código de firma/verificación del ADV (`C24270w6`/`C24230w2`) no fueron trazados. Sigue siendo `inferred`, no `found`, que la cadena ADV invoque específicamente `oxidized-curve25519` en lugar de alguna otra ruta de código Curve25519/XEdDSA en el mismo binario — `oxidized-curve25519` es simplemente la única lib en `libwhatsapp.so` cuyos strings nombran XEdDSA. Si la elección del proveedor "best" en runtime de §5.2 (`C38851hm`, nativo vs Java) alguna vez resuelve hacia esta lib, o es una ruta de código no relacionada, tampoco fue trazado. La derivación del link-code al IKM (qué secreto alimenta el HKDF en §4.3) sigue siendo unknown y no está relacionada con este hallazgo.

### 5.3 Lista de índices de clave

`C24270w6.A01` construye `ADVKeyIndexList`; `validIndexes` es un conjunto hecho de (found): una entrada para el slot primario (valor 0 cuando no está en modo companion; condición de rama inferida), el `adv_key_index` de cada companion guardado (`CJY.A07`), y `currentIndex`. `A02` firma `06 02 ‖ details`.

`C24250w4.A00` la empuja como:

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md" id="…">
  <key-index-list ts="…">ADVSignedKeyIndexList</key-index-list>
</iq>
```

Timeout 32000 ms. Gate `A02`: flag **477** distinto de cero, hay companions presentes (o modo companion), no está en modo companion. Si falla, se incrementa `adv_key_index_list_update_retry_count`; por encima de **5** la app loguea `adv-key-index-list-update … fails for more than 5 times` y cierra sesión de todos los companions (`C24270w6.A03`). El éxito limpia los contadores (`A05`).

### 5.4 Regla de timestamp (`C24270w6.A00`)

`last` = SharedPrefs `adv_timestamp_sec`; `now` = reloj corregido por NTP, `srv` = hora del servidor. `ts = max(srv si |srv - now| <= 86400 si no now, last + 1)`. Si `last + 1 > now + 86400` el valor es inválido (-1, logueado `getTimestampSec invalid ts`), lo que bloquea el pairing con código local -8. Monótono por cuenta (found).

### 5.5 Verificación en el cable (`C24230w2`)

Para cualquier identidad de dispositivo que ve el primario (la propia y las de los companions de los contactos), se chequea, en orden (found):

1. clave de identidad del primario conocida (guardada, o `accountSignatureKey` de la lista), si no `no primary key`;
2. la clave de identidad del companion parsea (`0x05`+32 B), si no `invalid companion public key`;
3. firma de cuenta sobre `prefix ‖ details ‖ identidad del companion`, si no `fail to verify account signature`;
4. firma de dispositivo sobre `06 01 ‖ details ‖ identidad del companion ‖ accountSignatureKey` (hosted `06 06`), si no se rechaza el dispositivo;
5. key-index-list: firma sobre `06 02 ‖ details` con la clave primaria; el `adv timestamp` de la lista debe ser consistente (`advTimestampMismatch`, `advListTimestampInvalid`); un key index entrante que no coincide resetea el estado local (`incoming key-index not matching local state, resetting`); un index mayor para el mismo dispositivo ya presente descarta la entrada más vieja (`filterDeviceWithKeyIndexList`).

---

## 6. Lista de dispositivos, registro y límites

### 6.1 Notificación `devices` (que recibe el primario)

`notification` con hijo `add` o `remove` (cualquier otra cosa: `unknown type of device notification`). Atributos e hijos (found): `device_hash`, opcional `device_lid_hash` más `lid`, entradas `device` (jid, key index), `key-index-list` opcional (bytes, attr `ts`, `expected_ts`). Si la notificación lleva el attr `offline` el usuario se encola para sincronizar después; si no, corre un job de sincronización (`SyncDeviceNotificationRunnable`). La lista solo se acepta si su timestamp no es más viejo que el `adv_timestamp_sec` guardado (`local ts is larger than notification one` en caso contrario).

### 6.2 Registro de dispositivo guardado (tabla `devices`, `C1h8`)

| Grupo | Columnas (found) |
|-------|-----------------|
| Identidad | `device_id`, `platform_type`, `device_os`, `adv_key_index`, `companion_meta_nonce`, `instrumentation_device_id`, `nickname`, `place_name` |
| Tiempo | `last_active`, `login_time`, `logout_time` |
| Sincronización | `full_sync_required`, `full_sync_days_limit`, `full_sync_size_mb_limit`, `recent_sync_days_limit`, `storage_quota_mb`, `inline_initial_hist_sync_payload_enabled`, `history_sync_config_protobuf`, `history_sync_access_type`, `on_demand_ready` |
| Capacidad | `support_hosted_group_msg`, `support_biz_hosted_msg`, `support_group_history`, `support_call_log_history`, `support_message_association`, `support_add_on_history_sync_migration`, `support_guest_chat`, `support_bot_user_agent_chat_history`, `support_fbid_bot_chat_history`, `support_manus_history`, `support_hatch_history`, `support_cag_reactions_and_polls_history`, `support_recent_sync_chunk_message_tuning`, `supported_bot_channel_fbids` |

Los valores de `platform_type` vienen de `companion-props.platformType` (`EnumC25120ArW`): 0 UNKNOWN, 1 CHROME, 2 FIREFOX, 3 IE, 4 OPERA, 5 SAFARI, 6 EDGE, 7 DESKTOP, 8 IPAD, 9 ANDROID_TABLET, 10 OHANA, 11 ALOHA, 12 CATALINA, 13 TCL_TV, 14 IOS_PHONE, 15 IOS_CATALYST, 16 ANDROID_PHONE, 17 ANDROID_AMBIGUOUS, 18 WEAR_OS, 19 AR_WRIST, 20 AR_DEVICE, 21 UWP, 22 VR, 23 CLOUD_API, 24 SMARTGLASSES, 25 WAIL, 26 WASS, 27 BUSINESS_BACK_OFFICE, 28 WAIL_WAI, 29 WAIL_ALEXA, 30 AUTOMOTIVE (found).

### 6.3 Límites y flags

| Flag / elemento | Significado | Tier |
|-------------|---------|------|
| **15550** | entero: máximo de dispositivos vinculados (`LinkedDevicesSharedViewModel.hasMaxDeviceLimitReached`: `loggedInDeviceCount >= max` bloquea "vincular un dispositivo"; el escáner QR recibe el extra `at_device_limit`; `OrbitCompanionLinkActivity` se niega cuando se alcanza) | found (uso); valor por defecto unknown (abprop entregado por el servidor); existe el campo de métrica `md_linked_devices_max_devices_limit` |
| **3816** | segundos que el `companion_hello` permanece válido, con tope en 360 s | found |
| **477** | gate (distinto de cero) para las actualizaciones de key-index-list | found |
| **18193** | agrega `friction` (variant 1) a `challenges/supported` anunciados | found (uso); efecto en el servidor unknown |
| **28161** | agrega el segundo challenge anunciado (`passkey-create`) | mapeo inferido (el decompilador perdió la rama) |
| **29500** | gate de hosted-pairing usado en el chequeo de defense-mode | found (lectura), significado inferido |
| **31019** | agrega el attr `exclude_hosted_companion=true` al remove-all para algunas razones | found (2.26.41.6); cambiado en 2.27.2.2: el string `exclude_hosted_companion` está ausente de todo el árbol 2.27.2.2 y el constructor de remove-all (`X/JgR`) emite solo `all` y `reason` (found). El prop `0x792b` (31019) todavía se lee en otros lugares (`X/0E0`, `X/07U`); su uso actual es unknown |

Si el servidor aplica el límite independientemente del chequeo del cliente es unknown. El primario no tiene timeout de inactividad del lado cliente para companions en el código leído aquí; la expiración del lado servidor de companions inactivos es unknown.

---

## 7. Desvinculación (lado primario)

### 7.1 Dispositivo único

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md" id="…">
  <remove-companion-device jid="user:device@…" reason="user_initiated"/>
</iq>
```

`C28905Ch6.A00`, timeout 32000 ms. El resultado puede llevar el hijo `coex_token` (pasado al handler de coexistencia). El fallo de entrega o un error llama al callback de fallo con código -1 (found).

### 7.2 Todos los dispositivos

`C0XQ.A0Y(reason, removeOnError, isEncryptionTypeTransitioning)`:

```xml
<remove-companion-device all="true" reason="…" [exclude_hosted_companion="true"]/>
```

(Cambiado en 2.27.2.2: el atributo `exclude_hosted_companion` desapareció, el IQ es `<remove-companion-device all="true" reason="…"/>`, found en `X/JgR`.)

Una lista local vacía atajo directo al callback de éxito. Strings de razón vistas en el código: `user_initiated`, `unknown_companion`, `invalid_adv_status`, `lid_migration_peer_sync_limit_exceeded`, `lid_migration_peer_sync_message_failed`, `lid_migration_missing_mappings_in_peer_sync_message` (found; la lista puede ser más larga, la expresión fuente está truncada). (2.27.2.2: `user_initiated`, `unknown_companion`, `invalid_adv_status` re-encontrados; los tres strings `lid_migration_*` no están presentes en el árbol 2.27.2.2, found por rg sobre smali, assets y res.)

### 7.3 Disparadores automáticos de desvinculación (found)

| Disparador | Razón |
|---------|--------|
| actualización de key-index-list falló más de 5 veces | `adv-key-index-list-update`, logout de todos |
| overflow de key index | reset `A03` |
| estado ADV inválido / companion desconocido (`KZD` caso 43) | `invalid_adv_status` |
| transición de tipo de cuenta hosted ↔ E2EE | expulsa a todos los dispositivos (log `handleADVMetadata`) |
| el servidor envía notificación `devices` tipo `remove` | registro local eliminado (inferred) |
| acción del usuario en la pantalla de dispositivos vinculados / `EavesdropMonitor/disconnectDevice` | `user_initiated` (found para el monitor; ruta de UI inferred) |

La eliminación de cuenta en su totalidad (`urn:xmpp:whatsapp:account` `remove`) es un IQ distinto y no está relacionado con la desvinculación de companions.

---

## 8. Casos de error

### 8.1 Códigos del servidor manejados por `C44661Jem.A01`

| Código | Callback | UI | Tier |
|------|----------|----|------|
| **465** | `Blp` → `onCompanionPlatformRestricted` | `CompanionPlatformRestrictedBottomSheet` | found |
| **496** | `Blv` → `onCompanionTooOld` | estado "companion too old" | found |
| 404 / 405 / 443 / 445 | `C2w` genérico | mapeo de strings `C44648JeY`: 405 y 443 tienen textos dedicados; 404/405/443/445 comparten un título | found (strings por id); el significado exacto de 404/443/445 es unknown |
| otro | `C2w` genérico | pair failed | found |

`InstrumentationAuthActivity` nombra los códigos de resultado 1 `CONSUMER_SMB_CROSS_PAIRING`, 2 `UNSUPPORTED_PRIMARY_VERSION`, 3 `INVALID_QR_CODE`, 4 `COMPANION_PLATFORM_RESTRICTED`, 5 `COMPANION_TOO_OLD`, 6 `MAX_DEVICE_LIMIT_REACHED`, si no `PAIRING_FAILED` (found). El mapeo del 405 del servidor al caso consumer/SMB es inferido a partir del id del string.

### 8.2 Códigos locales

| Código | Causa | Solución |
|------|------|-----|
| -8 | timestamp ADV local inválido (reloj vs último ts guardado + 1) | corregir la hora del dispositivo; string de UI "invalid device time" |
| -9 | al QR le falta la clave de identidad / adv secret | usar un QR vigente |
| -10 | pairing hosted en build de consumidor | n/a |
| -13 | discrepancia entre plataforma y flag hosted | n/a |
| -17 | otro pairing en curso | esperar; el request vive hasta 32 s |
| -20 | el servidor pidió challenges (`retry-after-challenges`) | completar el challenge de friction / passkey |
| -1 | request de remoción no enviado o falló | reintentar |

### 8.3 Fallos del código de vínculo

| Síntoma (log) | Causa |
|---------------|-------|
| `companion hello is null or expired` | código escrito después de la expiración (flag 3816, máx 360 s) |
| `decryption fail` (hello) | código incorrecto (la clave PBKDF2 difiere; AES-CTR no tiene tag, así que un código incorrecto da una clave basura, se captura en pasos posteriores; inferred) |
| `primary identity doesn't match` | el bundle fue construido para otra clave primaria |
| `companion identity doesn't match` | la notificación y el bundle no coinciden |
| `invalid-primary-adv-key-length` / `adv public key is 0` | chequeos del rol companion sobre la clave efímera del primario |

---

## 9. Distinciones clave

### 9.1 No confundir

| A | B |
|---|---|
| `pair-device` enviado por el **primario** (este reporte) | `pair-device` **recibido** por una app con rol de companion (handler `AbstractC40501kw`, id 242, lleva refs para el QR) |
| `ADVSignedDeviceIdentity` (firmado, sin HMAC) | `ADVSignedDeviceIdentityHMAC` (el wrapper enviado en `device-identity`) |
| hijo `device-identity` de `pair-device` (wrapper HMAC) | hijo `device-identity` en stanzas de mensaje salientes (identidad de cuenta adjuntada por un companion; pref `adv_signed_identity`) |
| firma de cuenta (clave primaria, prefijo `06 00`) | firma de dispositivo (clave del companion, prefijo `06 01`) |
| prefijo de key-index-list `06 02` | `06 07` (atestación non-E2EE) |
| `pub-key` del QR / `companion_server_auth_key_pub` | clave de identidad del companion (la que recibe la firma de cuenta) |
| `rawId` (id de toda la cuenta, cambia en un reset) | `keyIndex` (por companion) |
| carácter de plataforma del QR (`EnumC26332BbY`) | `DeviceProps.platformType` del wire (`EnumC25120ArW`), numeración distinta |

### 9.2 Dispositivo hosted

JID device id **99** (`device_id should be 99 for hosted device`), marcador de registro/desvinculación `hosted_device_pairing`, prefijos de firma `06 05` / `06 06`, `exclude_hosted_companion`. El primario se niega a emparejar un dispositivo hosted en este build (local -10). Todo más allá de estos strings es unknown.

### 9.3 Shortcake

`retry-with-method` puede listar `shortcake-with-passkeys`; la app entonces guarda una clave de handoff y cambia de UI. `ShortcakeJni` expone `nativeMlkem768GenerateKeypair/Encapsulate/Decapsulate` y `nativeResponderStart/Finish` (found). El transcript del handshake es nativo y no fue decompilado aquí: unknown. (2.27.2.2: constantes de `ShortcakeJni` re-verificadas, `MLKEM768_PUBLIC_KEY_SIZE=0x4a0`, `CIPHERTEXT=0x440`, `SHARED_SECRET=0x20`, `PRIVATE_KEY=0x40`, `SAS_SIZE=0x20`, `SESSION_KEY_SIZE=0x20`, `MESSAGE_TWO_SIZE=0x482`, `RESPONDER_STATE_SIZE=0x985`; una segunda clase `ShortcakePqJni` lleva el flujo PQ de CRSC v3, ver 9.3c; los natives salieron de `libwhatsapp.so`, ver 9.3b.)

#### 9.3a Silent linking — emparejamiento de companion tethered/periférico + migración de epoch (nuevo en 2.26.45.10, found)

Un **cuarto** mecanismo de pairing, más estrecho que los tres anteriores (ADV/QR clásico, pair-code/CRSC, dispositivo hosted): vinculación silenciosa de **companions tethered/periféricos** — wearables y lentes inteligentes, `DeviceProps.platformType` `WEAR_OS` / `AR_WRIST` / `AR_DEVICE` / `SMARTGLASSES`. Paquete `com.whatsapp.instrumentation.product.silentlinking` (`SilentLinkingNativeRegistration`, `SilentLinkingSessionManager$Session`).

**"Silent" significa sin escaneo de QR, no sin interacción del usuario.** Strings de telemetría (found) muestran un flujo de confirmación con código corto: `"code displayed to user"` → `"user confirmed code on primary"` → `"companion registration start"`. El periférico muestra un código corto y el usuario lo confirma en el teléfono — el mismo modelo de presencia de usuario que el flujo de pair-code (§4), solo que sin la imagen QR. El punto de entrada es la UI de upsell de wearable post-llamada (`PostCallWearableUpsellBottomSheet`, `com.whatsapp.calling.wearableupsell`) que alimenta a `SilentLinkingVerificationActivity` (`android:exported="false"`, solo interno, sin deep link). (Cambiado en 2.27.2.2: no existe ninguna clase ni entrada de manifest llamada `SilentLinkingVerificationActivity` en el árbol consumer, found por rg; el paquete `silentlinking` aún contiene `SilentLinkingNativeRegistration` y `SilentLinkingSessionManager$Session`, la hoja de upsell sigue referenciando la sesión, y los strings de telemetría ahora son `LinkingFlowTelemetryLogger/code displayed to user`, `…/user confirmed code on primary`, `…/companion registration start` en `X/R2G`. Qué reemplazó a la activity es unknown. Por separado, `InstrumentationAuthActivity` es `exported="true"` con un chequeo de caller de confianza y maneja los modos `PERIPHERAL`, `VERIFICATION_CODE` y `REVERSE_QR_CODE`, rechazando el modo más antiguo `SILENT_QR_CODE` como retirado; research archive `Etc/dev-beta-features-2.27.2.2` g13, found.) El disparador es solo UI de cliente: no se encontró ningún punto de entrada `AlarmManager`/`WorkManager`/server-push en ninguna de las dos clases, y no aparece ninguna lógica de `unlink`/`unpair`/"dispositivo existente" en ninguna de ellas — esto establece un vínculo, no elimina uno silenciosamente.

`SilentLinkingNativeRegistration` arrienda un slot de registro del canal lateral CRSC v2/v3 existente (`CompanionRegOverSideChannelV2Manager`/`V3Manager`, la misma infraestructura de §4; 2.27.2.2: solo existen como clases `CompanionRegOverSideChannelV3Manager` y `CRSCManager`, la clase `V2Manager` está ausente y solo quedan los strings marcadores `CRSCV2_SET_ENCRYPTED_PAIRING_REQUEST`/`CRSCV2_GET_REF` en `X/1z5`; si fue eliminada en este build es unknown) para transportar el registro de identidad resultante. El intercambio de claves del companion en sí es una familia de protobuf separada, previamente no documentada:

**Familia de envoltorios RPC Shortcake** (found, nombres/números de campo de smali, no decompilados independientemente a Java). Los ids de clase de abajo son ids de 2.26.45.10. 2.27.2.2: los ids rotaron y los ids viejos son clases no relacionadas; re-resueltos por layout de campos en el proto extraído: `LX/RAN` ahora es `X/Xvo` (campos 1-11 idénticos, found), `LX/RA1` ahora es `X/PWk` (campos 1-6 idénticos, found), `LX/RUe` ahora es `X/Q3h` (`PERIPHERAL_PROPS_PLATFORM_UNKNOWN`/`_IOS`; `_ANDROID` no releído), las etiquetas HKDF `LX/SdB` ahora es `X/ZBi` (las siete etiquetas re-encontradas), los errores de migración `LX/TIR` ahora es `X/ZnE`/`X/ZnT` (`Migration epoch mismatch`, `Migration shadow serial mismatch`, `Invalid migration frame version`). Los dos envoltorios `oneof` `LX/R9f` y `LX/RAW` no pudieron re-resolverse (la extracción no nombra sus campos; sus listas de campos de abajo son solo de 2.26.45.10, no verificadas para 2.27.2.2).

| Clase | Rol |
|-------|-----|
| `LX/R9f` | Envoltorio `oneof` de nivel superior: `protocolVersion`(1), `bootstrapAndHello`(2), `finishAndReady`(3), `peripheralAck`(4), `postCommitProofEnvelope`(5), `readinessRequestEnvelope`(6), `readinessResponseEnvelope`(7), `exactCleanupRequest`(8), `exactCleanupReceipt`(9) |
| `LX/RAN` | Bootstrap&Hello: `linkId`(1), `setupAttemptId`(2), `epochId`(3), `purpose`(4), `hnSignPub`(5), `hnEpoch1EphPub`(6, ECDH efímero clásico), `hnMlkemPub`(7, clave pública ML-KEM-768), `protocolVersion`(8), `selectedCapabilities`(9), `migrationContextHash`(10), `hnDeviceSerial`(11) |
| `LX/RA1` | Envoltorio envuelto en ciphertext de Signal: `signalCiphertext`(1), `signalMessageType`(2), `peripheralHello`(3), `signalRequestId`(4), `companionAdvFingerprint`(5), `primarySignalPeerFingerprint`(6) — liga el handshake a la propia huella de identidad ADV del companion (§5) |
| `LX/RAW` | Segundo envoltorio `oneof`, lado de migración de epoch: `rpcRequest`(1), `rpcResponse`(2), `primaryReady`(3), `peripheralAck`(4), `rotationControl`(5), `requestStatus`(6), `migrationPostCommitProof`(7), `migrationStatusRequest`(8), `migrationStatusResponse`(9), `migrationProbeRequest`(10), `migrationProbeResponse`(11) |
| `LX/RUe` | Enum `PERIPHERAL_PROPS_PLATFORM_{UNKNOWN,IOS,ANDROID}` — el propio SO del periférico |

`RAN.hnEpoch1EphPub` (clásico) junto a `RAN.hnMlkemPub` (ML-KEM-768) confirma un **intercambio de claves híbrido ECDH clásico + post-cuántico**, no solo PQ. Este es el **primer mecanismo de criptografía post-cuántica documentado en este reporte**: ML-KEM-768 (FIPS 203 / Kyber-768), ejecutado a través del `ShortcakeJni` nativo (liboqs `OQS_KEM_ml_kem_768`, envuelto por `KEMPublicKey`/`KEMSecretKey` de libsignal — found por decompilación nativa en un pase separado, ver en el research archive `research/2.26.36.1/shortcake-kem-native.md`). Este esquema del lado Java es el framing del transcript que el análisis nativo solo había dejado unknown; el handshake Responder-Start/Finish a nivel de bytes en sí permanece nativo-solo y unknown.

**Labels de contexto HKDF** (found, strings literales en `LX/SdB`, KDF = HMAC-SHA256 / HKDF-SHA256, la misma primitiva que el KDF de envoltura del link-code en §4.3): `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_V1`, `WA_TETHERED_EPOCH1_HN_KEY_POP_V1`, `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_HASH_V1`, `WA_TETHERED_EPOCH1_PRIMARY_FINISH_V1`, `WA_TETHERED_EPOCH1_WA_KEY_POP_V1`, `WA_TETHERED_EPOCH1_HYBRID_KX_V1`, `WA_TETHERED_LINK_IDENTITY_CONTEXT_V1`. ("HN" = el lado primario/teléfono; no se expande en ningún lugar del árbol de código, probablemente "Host/Home Network".)

**Rotación/migración de epoch (strings found, rol inferido).** `LX/TIR` lleva un extenso vocabulario de errores de migración (`"Invalid migration frame version"`, `"Migration epoch mismatch"`, `"Migration shadow serial mismatch"`, `migration_shadow`, etc.), combinado con `RAN.epochId` y los campos de rotación/probe de migración/status/post-commit-proof de `RAW`. Leído en conjunto, esto es un **protocolo de rotación de key-epoch en segundo plano para un vínculo tethered ya establecido** — `SilentLinkingSessionManager$Session` re-invocando periódicamente `SilentLinkingNativeRegistration` para rotar las claves Shortcake bajo un nuevo `epochId`, con una ruta de probe/status/promoción/replay y rollback de registro "shadow". Esto es narrativa inferida sobre strings/campos found; no es un mecanismo de recuperación para una sesión de companion clásica perdida ni una desvinculación empujada por el servidor. La condición de disparo concreta para un ciclo de rotación, y el transporte de cable exacto para `R9f`/`RAW` (payload del canal lateral CRSC vs. una stanza/IQ dedicada), son unknown.

**Relevancia nula para Baileys/velowa.** Protegido detrás de la criptografía nativa `ShortcakeJni` y una activity interna (`exported="false"`) alcanzable solo desde la UI de la app, limitada por completo a la categoría de companion wearable/lentes inteligentes propia de WhatsApp. No toca el pairing de companion ADV/CRSC clásico (§2-§4, lo que implementa un cliente multi-dispositivo de terceros), y no se encontró ningún mecanismo por el cual desvincularía o re-vincularía silenciosamente un companion Web/Desktop.

#### 9.3b Implementación nativa de ShortcakeJni — tabla de registro, dispatch de ML-KEM, y reuso del KEM PQXDH de libsignal (decompilación nativa, build 2.26.36.1, found)

Extiende la lista de métodos JNI de §9.3 con hallazgos del lado nativo de decompilar `libwhatsapp.so` (2.26.36.1, Ghidra; found, no probado en runtime).

**Cambiado desde 2.26.36.1 (delta de native-lib, found por strings/`nm -D`, no decompilado):** todo lo que sigue está ligado a 2.26.36.1. En 2.26.49.6 `libwhatsapp.so` no tiene ningún string `ShortcakeJni`/`nativeResponder`; los natives de Shortcake viven en `librust.so` (crate `shortcake-tethered-jni`, `shortcake 0.1.0-pre.4` vendoreado, X-Wing, `ml-kem 0.3.4` en Rust puro, cero strings `OQS_`). En 2.27.2.2 el crate es `shortcake-jni`, la librería `libshortcake_jni.so` (antes `libshortcake_tethered.so`), `shortcake 0.1.0-pre.5`. Por tanto, las afirmaciones de 36.1 de que el backend ML-KEM es liboqs y se alcanza a través de `KEMPublicKey.encapsulateNative` de libsignal no son válidas para 2.26.49.6 y posteriores (la ruta KEM PQXDH de libsignal todavía usa liboqs, pero Shortcake ya no; su rol se infiere de las rutas vendoreadas). Las direcciones de Ghidra (`FUN_0060c2d4`, `FUN_0060c698`, `FUN_0060a3c4`, `@0x0076c660`, `@0x0076c39c`) son solo de 2.26.36.1. Los tamaños de ML-KEM-768 (ek 1184 / ct 1088 / ss 32) y las constantes de `ShortcakeJni` están re-verificados en el smali de 2.27.2.2 (9.3).

**Tabla de registro y dispatch:**

| Método | Firma JNI | Stub registrado → implementación |
|---|---|---|
| `nativeResponderStart` | `([B[B)[B` | `FUN_0060c698` → implementación real `FUN_0060a3c4` (Rust) |
| `nativeResponderFinish` | `([B[B[B[B)V` | `FUN_0060c6d4` |
| `nativeMlkem768GenerateKeypair` | `([B[B)V` | `FUN_0060c80c` |
| `nativeMlkem768Encapsulate` / `nativeMlkem768Decapsulate` | — | registrados vía un helper compartido (direcciones individuales no resueltas) |

Los cuatro están registrados en la llamada `RegisterNatives` de estilo `JNI_OnLoad` en `FUN_0060c2d4`. `ResponderStart` toma dos `byte[]` de entrada (mensaje del iniciador + material de clave local) y devuelve un `byte[]` (el mensaje del responder); `ResponderFinish` toma cuatro `byte[]` de entrada y devuelve void — consistente con el handshake de 3 mensajes "Missing Shortcake message 1/3" ya nombrado en §9.3.

**Dispatch de variante ML-KEM (found, decompilado):** el wrapper de encapsulación KEM elige su conjunto de parámetros ML-KEM por la longitud de la clave pública:

| Longitud de clave pública | Variante | Longitud de ciphertext | Secreto compartido |
|---:|---|---:|---|
| 800 B (`0x320`) | ML-KEM-512 | 768 B (`0x300`) | 32 B |
| **1184 B (`0x4a0`)** | **ML-KEM-768** (la de Shortcake) | **1088 B (`0x440`)** | 32 B |
| 1568 B (`0x620`) | ML-KEM-1024 | 1568 B (`0x620`) | 32 B |

Una segunda entrada de 32 bytes, chequeada `== 0x20`, es la aleatoriedad/coins de encapsulación — una ruta de encapsulación determinística (con seed) que coincide con el estilo derand de `OQS_KEM_ml_kem_768_keypair_derand`. Estos tamaños (ek 1184 / ct 1088 / ss 32) son exactamente FIPS 203 ML-KEM-768, confirmando la variante que §9.3 ya nombra.

**Sin código KEM a medida para Shortcake.** El backend ML-KEM es **liboqs** (presentes los símbolos `OQS_KEM_ml_kem_{512,768,1024}_{encaps,decaps,keypair,keypair_derand}` — la implementación de referencia FIPS 203 de Open Quantum Safe), y la función a la que llama `ShortcakeJni.nativeMlkem768Encapsulate/Decapsulate` no es un wrapper específico de Shortcake: es el **propio stack JNI de PQ-KEM de libsignal** — `Java_org_whispersystems_libsignal_kem_KEMPublicKey_encapsulateNative` (`@0x0076c660`) y `Java_org_whispersystems_libsignal_kem_KEMSecretKey_decapsulateNative` (`@0x0076c39c`), la misma clase KEM que libsignal usa para su propio **PQXDH** (extensión post-cuántica de X3DH). El handshake KEM de tethered-linking de Shortcake reutiliza por completo la primitiva PQ-KEM existente de libsignal en lugar de un binding ML-KEM propio de WhatsApp separado.

**Aún unknown** (necesita Frida; no resuelto por este pase nativo): el transcript del handshake a nivel de bytes — cómo `ResponderStart`/`ResponderFinish` enmarcan los mensajes de cable y mezclan el secreto compartido ML-KEM en la sesión, y el AEAD/transporte usado — es código Rust en `FUN_0060a3c4` y más abajo, monomorfizado e impráctico de transcribir estáticamente; cerrar esto necesita un hook en vivo de `ShortcakeJni.nativeResponderStart/Finish` para volcar los bytes de cable reales del `byte[]`. Si el handshake es híbrido clásico+PQ no estaba determinado en este tier solo-nativo; el hallazgo posterior del esquema del lado Java de §9.3a (`RAN.hnEpoch1EphPub` junto a `RAN.hnMlkemPub`) responde eso a nivel de framing de protocolo — el transcript de bytes crudo dentro de `ResponderStart`/`Finish` en sí sigue abierto.

#### 9.3c Negociación de suite post-cuántica de CRSC v3 y handoff skip (2.27.2.2, found salvo indicación)

Chequeo estático del árbol consumer (`WA-APK-BETA/2.27.2.2`) y del proto extraído de 2.27.2.2 contra 2.26.49.6; nada probado en vivo. Los ids de clase son ids de 2.27.2.2.

| Ítem | Detalle | Tier |
|------|--------|------|
| `CompanionEphemeralIdentity` (`X/D7k`) | `publicKey` **1**, `deviceType` **2**, `ref` **3**, **`offeredSuite` 4** (enum `X/Q32`, valor único `XWING=1`); el campo 4 es nuevo respecto al proto de 2.26.49.6 (cambiado en 2.27.2.2) | found |
| Identidad efímera del primario (`X/PWQ`) | `publicKey` **1**, `nonce` **2**, `selectedSuite` **3** (`Q32`), **`handoffSkip` 4** (bool, nuevo en 2.27.2.2). El primario siempre escribe `XWING` en `selectedSuite`; no se encontró ningún lector de `selectedSuite` en este APK, por lo que el uso del lado companion es unknown | found (campos, escritor); propósito inferred |
| Elección de suite en el primario | `CompanionRegOverSideChannelV3Manager` toma la ruta post-cuántica cuando `offeredSuite == XWING` y el handler `ShortcakePqJni` está presente; un valor ausente o desconocido cae a `XWING` tras `forNumber`. "X-Wing hybrid KEM" como significado de la etiqueta es inferred | found (rama); lectura inferred |
| Primer mensaje (`X/D6Y`) | `companionEphemeralIdentity` **1**, `commitment` **2**, `shortcakeMessage1` **3** (tamaño verificado `0x4e2` = 1250 B, pasado a `ShortcakePqJni.checkMessageOne`; el contexto PQ se crea solo si devuelve 0). La respuesta del primario lleva `primaryEphemeralIdentity` **16** y `shortcakeMessage2` **17** en un mensaje separado (`MESSAGE_TWO_SIZE=0x482` = 1154 B) | found |
| `ShortcakePqJni` | paquete `crsc/crscv3/crypto`; natives `nativeInitiatorStart/Finish`, `nativeResponderStart/Finish`, `nativeCheckMessageOne/Two`, `nativeFree`; códigos de estado `OK=0`, -1 decode failed, -2 bad length, -3 empty AAD, -4 start failed, -5 commitment mismatch, -6 invalid handle, -7 finish failed; carga `shortcake_jni`. Si es nuevo respecto a 2.26.49.6 es unknown; el framing del transcript es unknown | found (API); novedad unknown |
| Escritor de `handoffSkip` | se pone en `true` solo cuando se aceptó una prueba de pairing-handoff (`validateHandoffProof` en `CompanionRegOverSideChannelV3Manager.A02`): feature flag activo, app no en segundo plano, clave HMAC de 32 bytes en `PairingHandoffKeyHolder` (la clave de 3.7 / 4.4 paso 7), prueba presente como `pairing_handoff_proof` en la notificación passkey-prologue (`X/17n`); `completeRegistration` aborta cuando "companion keys differ from the handoff attempt"; las activities de scanner y enter-code guardan `muse_handoff_pairing_ref`. Qué omite el companion (comparación SAS vs confirmación de usuario) no se muestra; el lado consumidor es unknown | found (escritor, gate); propósito inferred |

No es pairing: la respuesta de la phone-API/wearable `PXH.phoneOffline` **12** y la lista de contactos `PW4.sortOrder` **3** también cambiaron en 2.27.2.2; pertenecen al canal phone-API de wearables (`PXH.phoneMessageType` tiene `PAIRING_DATA`, `UNPAIR`, ...), la app nunca los lee (found).

### 9.4 Friction / defense mode

`pair-device` anuncia los challenges soportados y devuelve los `completed` en el reintento. El primario decide localmente requerir friction cuando defense mode está activo (`C271211x.A0N()`) y el challenge de friction aún no está completado; esta decisión se toma antes del primer IQ (`defense mode friction triggered`). La política del lado servidor que envía `retry-after-challenges` no es visible (unknown).

### 9.5 Sin atestación de cliente del companion

Nada en el payload de pair-device prueba qué software corre el companion: `ref`, `pub-key`, clave de identidad, adv secret y carácter de plataforma son autodeclarados por el QR. Lo que las firmas prueban es que esta cuenta primaria autorizó esa clave de identidad. Cualquier chequeo de "cliente oficial" es del lado servidor (el veredicto 465 solo se maneja del lado cliente).

### 9.6 Código con rol de companion en el mismo APK (breve)

| Elemento | Hallazgo |
|------|---------|
| Hijos del IQ `companion_hello` | `link_code_pairing_wrapped_companion_ephemeral_pub`, `companion_server_auth_key_pub`, `companion_platform_id`, `companion_platform_display`, `link_code_pairing_nonce`; attr `should_show_push_notification` (found, `C0YS`) |
| código | `K1T.A00` base32 de 5 bytes aleatorios (4.3) |
| rotar QR | IQ `pair-device-rotate-qr` con attrs `stage` 0/1/2 y `sentinel` opcional, hijo `ref` |
| IQs md entrantes | `pair-device`, `pair-success`, `ref`, `companion_reg_refresh`, `integrity` (ids 242, 243, 266, 278, 279) |
| contenido de `pair-success` y respuesta `pair-device-sign` del companion | no trazado en este build: unknown |

---

## 10. Baileys (`baron-baileys-v2`)

Comparado contra el código fuente local; solo coincidencias y una diferencia que fueron chequeadas en ambos lados.

| Elemento | APK 2.26.41.6 | `baron-baileys-v2` | Resultado |
|------|---------------|--------------------|--------|
| Payload del QR | `ref,noisePub,identityPub,advSecret[,platform]` | `[ref, noiseKeyB64, identityKeyB64, advB64].join(',')` (`socket.js`) | coincide (4 campos) |
| Derivación de pair-code | PBKDF2-SHA256 131072 it., alfabeto `123456789ABCDEFGHJKLMNPQRSTVWXYZ` | `iterations: 2 << 16`, mismo alfabeto (`crypto.js`, `generics.js`) | coincide |
| Bundle de clave | `[salt32 ‖ nonce12 ‖ GCM]`, info `link_code_pairing_key_bundle_encryption_key`, texto plano identidad ‖ identidad ‖ random32 | mismo layout (`messages-recv.js`) | coincide |
| adv secret | HKDF(salt cero, `eph ‖ DH(identity) ‖ random`, info `adv_secret`) | `hkdf(identityPayload, 32, {info:'adv_secret'})` | coincide |
| Wrapper HMAC | HMAC-SHA256(adv secret, [06 05 para hosted ‖] bytes de ADVSignedDeviceIdentity) | igual (`validate-connection.js`) | coincide |
| Mensajes de firma de cuenta / dispositivo | `06 00 ‖ details ‖ companionIdentity`; `06 01 ‖ details ‖ companionIdentity ‖ accountSignatureKey` | igual | coincide |
| Prefijo de key-index-list hosted | el verificador y el firmante usan `06 02` para toda lista; `06 07` es el prefijo de atestación non-E2EE | `WA_ADV_HOSTED_KEY_INDEX_LIST_SIG_PREFIX = [6, 7]` usado cuando `accountType == HOSTED` (`chats.js`) | **difiere**; el flujo hosted no se ejercita en este build de consumidor, así que el efecto de la diferencia es unknown |

No se afirma ningún "por qué falla": un companion Baileys que siga las filas que coinciden es consistente con lo que el primario parsea aquí; la aceptación por parte del servidor no es verificable estáticamente.

---

## 11. Flujos completos

### 11.1 Flujo QR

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

### 11.2 Flujo de pair-code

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

### 11.3 Desvinculación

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
