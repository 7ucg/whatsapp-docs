<!-- src-sha1: 8b86669c507155d1c5afaf95f8e15c3285975180 -->
# WhatsApp Integridad del Cliente — Full RE Report
**Versión:** 2.26.41.6 | **Fecha:** 2026-10-17
**Alcance:** Integridad y atestación del cliente Android — atestación de clave de Keystore ("blacknoise"), Play Integrity (API Java estándar y API nativa clásica), librería nativa de tokens WASafe, stanzas `integrity_payload` / `keystore_attestation`, parámetro de registro `gpia`, autocomprobación de firma de la app, flag de origen de instalación, telemetría de root / emulador / cliente modificado (`wam_daily`), qué está controlado por puerta vs. solo reportado, qué permanece unknown

---

## 1. Qué es la "integridad del cliente" en este build

No existe una única puerta de control. El cliente produce varias pruebas y señales independientes; cada una se genera en el dispositivo y se envía al servidor. No se encontró código del lado del cliente que se niegue a ejecutarse en un cliente modificado, rooteado o re-firmado. Todas las afirmaciones son análisis estático del APK decompilado (`versionCode 264100600`). Niveles: **found** = leído en código, **inferred** = deducido, **unknown** = no resoluble de forma estática.

Los nombres ofuscados son por build y se volvieron a resolver a partir de cadenas estables en 2.26.41.6. Los ids de clase y las letras de método en las tablas de abajo son de 2.26.41.6 salvo que estén etiquetados; los ids re-resueltos de 2.27.2.2 (versionCode `270200200`, consumer `com.whatsapp`) están en 1.1. La versión del encabezado se deja en 2.26.41.6 porque no todas las afirmaciones se re-verificaron; cada afirmación tocada para 2.27.2.2 lleva una etiqueta en línea. Solo análisis estático, nada probado en vivo.

| Mecanismo | Produce | Enviado como | Uso del servidor |
|-----------|----------|---------|-----------|
| Atestación de clave de Keystore, etiqueta de log interna `blacknoise` (`C25730yT`) | Cadena de certificados DER de una clave EC de `AndroidKeyStore` con desafío de atestación | stanza `<ib><keystore_attestation>`; traspaso a nativo en tiempo de registro; rutas de passkey y emparejamiento de dispositivo vinculado | unknown (no observable) |
| Play Integrity, API Java estándar (`C45007Jkc`) | Token Standard Integrity (`gpia`) | Parámetro HTTP de registro `gpia`; token de emparejamiento de dispositivo vinculado ("md-pairing") | unknown |
| Play Integrity, API nativa clásica (`libwhatsapp.so`, `WAJIntegrityGpiaStatusRequest`) | Token Classic Integrity vía JNI | `<ib><integrity_payload>` (sumidero Java found; vínculo con el productor nativo inferred) | unknown |
| WASafe (`libwasafe.so`, `libwasafedeps.so`) | Blob cifrado estilo ECIES de datos suministrados por el llamador, base64 | sumidero unknown | unknown |
| Autocomprobación de firma de la app (`AbstractC38241gg`, `C27965CCj`) | Valor 0/1 | Atributo común de WAM **6251** | unknown |
| Flag de origen de instalación (`CHH`) | booleano de instalador `com.android.vending` | Atributos WAM `install_source_official`, **10255** | unknown |
| Flags de estado del dispositivo (`Cdt` → `C0Fp`) | `is_rooted`, `is_genymotion`, `is_monkeyrunner_running`, `is_using_custom_rom`, `is_whatsapp_plus_user` | Evento WAM `wam_daily` | unknown |
| Diagnóstico de soporte (`C00L.A0F`) | etiqueta "rted" | cadenas de contact-us / informe de depuración | solo soporte |

No es atestación de integridad, no confundir (ver 11): `com.whatsapp.integrityai` (detección de estafas en el dispositivo), `bizintegritysignals`, UI de baneo WFAC (`com.whatsapp.waffle.wfac`), vinculación de cuentas (`com.whatsapp.waffle`).

| Entidad | Nombre en 2.26.41.6 | Rol |
|--------|----------------|------|
| Atestación de Keystore | `C25730yT` | par de claves, cadena de certificados, firma (`A00`/`A01` alias, `A02` generar, `A03` cadena, `A07` firmar) |
| Enum de modo de atestación | `C02U` | `C02U.A00` = dinámico, `C02U.A01` = estático |
| Runnable que envía la stanza | `RunnableC48591z1` caso 3 vía `C41141ly` | envía `keystore_attestation` |
| Handler de conexión | `A01` en el handler de conexión (`smali/X/0Yq`) | programa `sendKeystoreAttestation` |
| Trabajo en tiempo de registro | `C25810yb`, `KZ2` caso 39, `K49.A0s` | atestación estática hacia nativo, tag `regtime_ka` |
| Precalentamiento de dispositivo vinculado | `H1K` (atestación), `H1J` (Play Integrity) | cachea cadena / token para emparejamiento |
| Wrapper de Play Integrity | `C45007Jkc` | prepare + request de la API estándar |
| HTTP de registro | `K49` | agrega `gpia` a los parámetros de la solicitud |
| Puente JNI | `com.whatsapp.wamsys.JniBridge` | callbacks `sendAttestationResult`, `jnidispatch*`, `wsafeplatform_context` |
| Puerta de firma | `AbstractC38241gg` | ventana de versión + SHA-1 del certificado de firma |
| Verificador de firma | `C27965CCj` | nombre de paquete + SHA-256 del certificado de firma vs. valores embebidos |
| Future de origen de instalación | `CHH` | `install_source_official` |
| Evento diario WAM | `C0Fp` (`getEventNameForFalco()` = `wam_daily`) | flags del dispositivo |
| Rellenador de flags WAM | `Cdt` (smali) | rellena los booleanos de `C0Fp` |
| Helpers de root / emulador | `C00L` | `A0F` root, `A0C` emulador, `A0B` ROM personalizada, `A0D` automatización de pruebas (las letras de método cambiaron en 2.27.2.2, ver 1.1) |

### 1.1 Ids re-resueltos de 2.27.2.2 (found, por cadenas y uso de campos en el árbol apktool)

Los ids rotan por build. Cada id de abajo se emparejó mediante las mismas cadenas estables, ids de prop o tags de log que en la tabla de 2.26.41.6; donde una clase fusiona muchos casos no relacionados (`Oje`, `OjV`, `Oh2`) solo se afirma la presencia de las constantes, no la propiedad.

| Nombre en 2.26.41.6 | Nombre en 2.27.2.2 | Resuelto mediante |
|----------------|---------------|------------------|
| `C25730yT` (blacknoise) | `X/18X` | `my_personal_mini_pony`, prefs `ka_*`, `attestation-creation` / `-nocertchain` / `-nosign`, props 1934, 2074-2079, 2427, 4878. Letras de método: `A00` generar (privado), `A04` cadena (static), `A05` borrar, `A07` puerta (prop 1934), `A08` firmar. El enum de modo es `X/02A` (mapeo dinámico/estático no re-resuelto) |
| `C41141ly` / `RunnableC48591z1` (stanza) | `X/2HN` | construye el nodo `keystore_attestation`, pref `ka_stanza_sent_ts`, props 1935 y 2067, puerta `18X.A07()` |
| job del handler de conexión | `X/0b7` | nombre de job `sendKeystoreAttestation` |
| `K49` (HTTP de registro) | `X/O52` | `gpia`, `gpia-param-prepare`, `regtime_ka`, props 3753, 4696, 26215 |
| `C45007Jkc` (wrapper de Play Integrity) | `com.whatsapp.integritysignals.waiutils.GpiaLowLatencyClient` y `GpiaSuspendingClient` (sin ofuscar) | `setCloudProjectNumber(0x44711c14aa)` = `293955441834` (sin cambios), prefs `pref_gpia_prepare_call_count_in_last_interval` / `pref_last_gpia_prepare_call_timestamp`, ventana de 60000 ms, límite 5, cadenas `GPIA_PREPARE_CALL_`, `GPIA_TRIGGER_CALL_` |
| `JCX` / eventos del error reporter | `X/MrU` | `gpia_at_md_prepare`, `gpia_at_md_generate_attestation`, `ka_at_md_generate_attestation` |
| `H1K` / `H1J` (dispositivo vinculado) | `X/Oje` / `X/OjV` (clases fusionadas) | props 6430, 6431, 7217 (+6432) en `Oje`; 7006, 7007, 7009, 7010 (+7008) y 6433, 6434 en `OjV`; `md-pairing` en `X/Oqi`, `X/Ovo` y `GpiaLowLatencyClient` |
| `AbstractC38241gg` (puerta de firma) | `X/1dT` | cadena SHA-1 `OKD31QX-GP7GT780Psqq8xDb15k`, ventana de versión (ver 5.1) |
| `C27965CCj` (verificador) | `X/MKi` (`A00(pkg, certBytes)`), obtención del cert `X/JQL.A00` | `JQL` también contiene la misma cadena SHA-1; flujo del verificador como en 5.2 |
| `RunnableC29340CoR` (atributos comunes) | `X/OhJ` | atributos 6251, 10255, 15611 establecidos en un solo método |
| `CHH` (future de origen de instalación) | `X/0xE` (`A01` future) | atributo 10255; comparación con `com.android.vending` en `X/OhJ` |
| `C0Fp` / `Cdt` (`wam_daily`) | `X/MpA` (evento, `getEventNameForFalco()` = `wam_daily`) / `X/OXo` (rellenador de campos) | `is_rooted`, `is_genymotion`, `is_monkeyrunner_running`, `is_using_custom_rom`, `is_whatsapp_plus_user`, `install_source`; `OXo` establece `MpA.A0U/A0V/A0W` |
| `C00L` | `X/00P` | `A0H(telephony helper)` root, `A0E` emulador, `A0D` ROM personalizada, `A0F` automatización de pruebas (`fb.running_sapienz`) |
| `C10V` / `C1Z` / `C28049CFz` / `KH2` | `X/18P` / `X/Nc7` / `X/NvK` / `X/WaB` | `DC-RTED ` + `DC-BACRM `, `rted ` + `nw-wap `, `register-phone-rtd`, `ExtraDeviceInfoCollector` |
| `JniBridge` | `com.whatsapp.wamsys.JniBridge` (sin cambios) | `sendAttestationResult`, `safety-net-attestation`, `integrity_payload`, `wsafeplatform_context`, `jvidispatchIOO` |

---

## 2. Atestación de clave de Keystore ("blacknoise")

### 2.1 Generación de claves (`C25730yT.A02`)

Todo controlado por el ab-prop **1934** (`A06()`, default `true`). (2.27.2.2: los mismos ids de prop 1934, 2074, 2075, 2076, 2078, 2079, 2427, 4878 y los mismos nombres de pref `ka_*`, alias de fallback `my_personal_mini_pony`, `EC`/`RSA`+`PKCS1`, digests `SHA-256`/`SHA-512` y estructura del desafío vistos en `X/18X`; la puerta ahora es `A07()`. Los valores default no se re-leyeron.)

| Elemento | Valor | Nivel |
|------|-------|------|
| Keystore | `AndroidKeyStore` | found |
| Propósito de la clave | `4` (`PURPOSE_SIGN`), digests `SHA-256`, `SHA-512`, no requiere autenticación de usuario | found |
| Algoritmo | ab-prop **2076**, default `"EC"`; `"RSA"` agrega padding `PKCS1` | found |
| Algoritmo de firma | ab-prop **2075**, default `"SHA256withECDSA"` | found |
| Alias base | ab-prop **2074**, default `the_well_of_wishes_awaits_in_the_crypt_of_decay`; fallback fijo `my_personal_mini_pony` cuando el prop es null | found |
| Alias | dinámico: `<base>[_<suffix>]`; estático: `<base>_static[_<suffix>]`; suffix = UUID aleatorio guardado en las prefs `ka_key_store_dynamic_alias_suffix` / `ka_key_store_static_alias_suffix`, rotado cuando una regeneración encuentra un suffix existente | found |
| Validez del certificado | ahora + ab-prop **2079** segundos (default 86400) | found |
| Desafío de atestación | se establece solo en SDK >= 24 | found |
| Atestación de propiedades del dispositivo | `setDevicePropertiesAttestationIncluded(true)` en SDK >= 31; en `ProviderException` se reintenta sin ella (log `blacknoise/disbabling device ids att`) | found |

Estructura del desafío de atestación (found):

```
challenge = BE64(unix_seconds) ‖ 0x1F ‖ nonce
nonce     = caller-supplied bytes, else SecureRandom(ab-prop 2078 bytes, default 32)
```

### 2.2 Renovación y limitación

| Pref / prop | Significado | Default | Nivel |
|-------------|---------|---------|------|
| `ka_refresh_ts` + ab-prop **2079** | la clave dinámica se recrea cuando es más antigua que esto | 86400 s | found |
| `ka_static_refresh_ts` + ab-prop **4878** | renovación de la clave estática | 600 s | found |
| `ka_retried_ts` + ab-prop **2427** | dinámica: se intentó la regeneración demasiado pronto -> log `regeneration attempted too soon, waiting` | 600 s | found |
| `A04()` | elimina ambos alias y pone a cero todas las prefs `ka_*` | – | found |

### 2.3 Cadena de certificados (`C25730yT.A03`)

`keyStore.getCertificateChain(alias)`, cada certificado con `getEncoded()` (DER), concatenados en orden inverso (raíz primero, hoja al final) en un solo array de bytes. Una cadena vacía registra `empty list of certificates found`. Los fallos se reportan al error reporter como `attestation-creation`, `attestation-nocertchain`, `attestation-nosign` (found). El tiempo se registra como `att-gen` / `att-sign` (found).

### 2.4 Firma (`C25730yT.A07`)

`Signature.getInstance(prop 2075)` sobre un payload del llamador con la clave estática. Si falta la entrada de clave -> `attestation-nosign` "cannot sign payload, att pair missing". No se encontraron llamadores de `A07` en el código decompilado (posibles huecos de decompilación); a dónde se enviaría una firma es unknown. (Cambiado en 2.27.2.2: el firmante es `X/18X.A08(payload, nonce)` y sí tiene llamadores. `JniBridge.jnidispatchOO` caso 4 firma un array de bytes entregado por el código nativo, nonce = bytes de `X/18W.A0H()`; `X/NrS` (Kotlin) lo llama y convierte el resultado en cadena vía `X/MJZ.A17`. `A08` llama al método de generación de claves con el nonce antes de firmar (condiciones no trazadas). Qué firma el nativo y a dónde va la firma: unknown. found para los sitios de llamada.)

### 2.5 Cuatro consumidores de la cadena

| # | Disparador | Modo | Nonce | Sumidero | Nivel |
|---|---------|------|-------|------|------|
| 1 | Servidor conectado (`handleConnected` en el handler de conexión, nombre de job `sendKeystoreAttestation`) | dinámico (`C02U.A00`) | clave pública estática del cliente (Noise) (`C25710yR.A0H()`) | `<ib><keystore_attestation>chain</keystore_attestation></ib>` vía `C10140Tq.A0X(node, 6)` | found |
| 2 | Registro (`K49.A0s`, job `regtime_ka`, runnable `KZ2` caso 39) | estático (`C02U.A01`) | clave pública estática del cliente | `JniBridge.jvidispatchIOO(1, ctx, chain)` hacia nativo, con reintento/backoff (ab-props **2863** 1000 ms, **2864** 5 intentos); `K49.A0s` espera hasta el ab-prop **4696** (1880 ms) cuando se le pide | found (uso nativo unknown) |
| 3 | Inicio de registro de dispositivo vinculado (`C0YS` `startcompanionreg` -> `H1K.A00`) | dinámico | clave pública estática del cliente | cacheado en `H1K` (campo `A02`), renovado por un helper tipo `KeyAttestationLifetimeManager`; controlado por ab-props **6430** (default `true`), **7217** (bucket), intervalo **6431** (600000 ms), reintentos **6433**/**6434** | found (caché); el consumidor de los bytes cacheados no está resuelto: unknown |
| 4 | API de servidor de passkey (`I16` caso 18, `PasskeyServerApiImpl`) | dinámico | bytes provistos por el servidor | se devuelven al llamador de passkey | found (qué hace el llamador es unknown) |

Puerta de la stanza para #1: `A06()` y ab-prop **1935** (default `true`), y como máximo una vez cada ab-prop **2067** segundos (default 86400), guardado en la pref `ka_stanza_sent_ts`. Una cadena nula registra `blacknoise: got null attestation chain in custom stanza` y no envía nada (found). (2.27.2.2: props de puerta de la stanza 1935 y 2067, pref `ka_stanza_sent_ts`, job `sendKeystoreAttestation` y nombre de nodo `keystore_attestation` vistos de nuevo en `X/2HN` / `X/0b7`; el consumidor de passkey `PasskeyServerApiImpl` sigue presente, los sitios de llamada de los consumidores #2-#4 no se re-trazaron. Los props 2863/2864 aparecen en la clase fusionada `X/Oh2`, 4696 en `X/O52`, los props de dispositivo vinculado 6430/6431/7217 en `X/Oje`; un nuevo prop vecino 6432 aparece en `X/Oje`, significado unknown.)

Forma de la stanza (found):

```
<ib>
  <keystore_attestation>[binary: DER certs, root first]</keystore_attestation>
</ib>
```

`keystore_attestation` también es un token de diccionario (segundo diccionario, `AbstractC40911lb.A01[0]`), por lo que se codifica como token en el wire (found).

Vínculo: como el nonce en #1 a #3 es la propia clave pública estática Noise del cliente, la extensión de desafío de la cadena de certificados transporta la clave de identidad, atando la clave de hardware a la clave estática de la cuenta (inferred a partir de la elección del nonce; la verificación del servidor es unknown).

---

## 3. Play Integrity

### 3.1 API Java estándar (`C45007Jkc`)

| Elemento | Valor | Nivel |
|------|-------|------|
| API | `IntegrityManagerFactory.createStandard` -> `StandardIntegrityManager` | found |
| Número de proyecto en la nube | `293955441834` (`PrepareIntegrityTokenRequest.setCloudProjectNumber`) | found |
| Prepare (`A00(callback, tag)`) | etiquetado por tag; se omite si ya existe un proveedor de token; se niega sin red; máximo 5 prepares cada 60 s (pref `pref_gpia_prepare_call_count_in_last_interval`) | found |
| Request (`A01(callback, nonce, tag)`) | `StandardIntegrityTokenRequest.setRequestHash(nonce)`; falla con 1003 si no hay proveedor | found |
| Códigos de error internos (`JCX`) | 1001 sin red, 1002 demasiadas llamadas prepare, 1003 no preparado, 1004 timeout (`C47238Kk7`), 1005 sin clave estática (`Kmc`) | found |
| Eventos del error reporter (`GKY`) | `ka_at_md_generate_attestation`, `gpia_at_md_prepare`, `gpia_at_md_generate_attestation` | found |

Sitios de llamada a prepare (found): `RegisterPhone` (tag `register_phone`), `VerifyPhoneNumber` (tag `verify_phone`), emparejamiento de dispositivo vinculado (tag `md-pairing`, `H1J`), más una ruta de reintento en `C41354Hz3`.

(2.27.2.2, found) El wrapper ahora es el par sin ofuscar `com.whatsapp.integritysignals.waiutils.GpiaLowLatencyClient` (prepare: `StandardIntegrityManager.prepareIntegrityToken`, número de proyecto en la nube sin cambios en `293955441834`, máximo 5 prepares cada 60000 ms en las mismas prefs, tags de cadena `GPIA_PREPARE_CALL_` / `GPIA_TRIGGER_CALL_`) y `GpiaSuspendingClient` (variante con corrutinas; lee el prop 4263 y registra tiempos de `_queue` / `_call`). Su hook de fallo acepta los tags `md-pairing` y `debugtool`. Una clase del lado del registro `com.whatsapp.registration.core.integritysignals.*` envuelve la solicitud en una corrutina con `caller_budget_ms` = prop 4263 y la etiqueta de fallo `on_failure_exception/1004` (1004 = timeout en la tabla de códigos de 2.26.41.6; mapeo inferred). Si `GpiaLowLatencyClient` / `GpiaSuspendingClient` son nuevos en 2.27.2.2 frente a 2.26.49.6: unknown (no comparado). Los códigos de error internos 1001-1005 y los sitios de llamada de `RegisterPhone` / `VerifyPhoneNumber` no se re-leyeron.

### 3.2 Parámetro HTTP de registro `gpia`

`K49.A0V` agrega un campo al mapa de la solicitud HTTP de registro:

```java
if (!flag(3753)) return;               // default false
nonce = Base64(static_public_key, NO_PADDING|NO_WRAP);   // C47343Kmc case 48
token = request(nonce, tag="reg");     // timeout ab-prop 4263, default 1800
map.put("gpia", token);
```

| Elemento | Valor | Nivel |
|------|-------|------|
| Puerta | ab-prop **3753**, default `false` | found |
| Nonce | base64 (flags 3) de la clave pública estática del cliente (`C25710yR.A0H()`); clave null -> error 1005 | found |
| Agregado en | `checkIfExists` (dos rutas de código), `verifySecurityCode` | found |
| Otras solicitudes (solicitud de código, registro final) | `A0V` no se llama ahí en el código decompilado | found (ausencia en la decompilación) |
| Métrica de tiempo | `gpia-param-prepare` | found |

Default `false` significa que el parámetro solo se envía cuando el servidor habilita el prop 3753. Si el servidor de registro lo requiere: unknown.

(2.27.2.2, found) Sigue en `X/O52` tras el prop **3753**, clave de mapa `gpia`, métrica de tiempo `gpia-param-prepare`. Cambiado: la solicitud ahora corre mediante corrutinas de Kotlin (el helper `X/OvP` y una clase de solicitud Kotlin la alimentan; presupuesto prop 4263), y el valor del mapa es un `byte[]` creado a partir de la cadena del token (`X/7RG.A1U(String)`), no el `String` mostrado arriba; la codificación de bytes no se leyó (inferred UTF-8). El prop **26215** sigue visto en `X/O52`; el prop **4696** también (espera de `regtime_ka`).

### 3.3 Token de emparejamiento de dispositivo vinculado

`H1J` (controlado por `A07(...)`, prop **7006** default `false`, intervalo **7007** = 21600000 ms) prepara ("md-pairing") y `I16` caso 3 solicita un token con nonce = base64(clave pública estática, flags 3), timeout prop **7010** (1000 ms). Los fallos se registran como `gpia_at_md_prepare` / `gpia_at_md_generate_attestation`. El consumidor del token no está resuelto (unknown).

### 3.4 API nativa clásica e `integrity_payload`

Cadenas en `libwhatsapp.so` (found): `WAJIntegrityGpiaStatusRequest`, `WAJIntegrityGpiaStatusRequestAttributes`, `_WAJIntegrityTriggerGPIAWithRequestAttributes`, `_WAJIntegritySendResponseOrRetry`, `_WCAAPIGenerateGPIAParamOnMain`, y firmas JNI para `IntegrityManagerFactory.create(Context)`, `IntegrityTokenRequest.Builder` (`setNonce`, `setCloudProjectNumber`), `IntegrityManager.requestIntegrityToken`. Por lo tanto, el código nativo maneja Play Integrity (solicitud clásica) él mismo a través de JNI.

Sumidero Java (found):

```java
// JniBridge.jnidispatch... case 3  (callback "sendAttestationResult")
node = <ib><integrity_payload>{string}</integrity_payload></ib>   // C10140Tq.A0X(node, 194)
metric type "safety-net-attestation", result "success"/"failed"
```

(2.27.2.2, found) `libwhatsapp.so` sigue teniendo todas las cadenas `WAJIntegrityGpiaStatusRequest*`, `_WAJIntegrityTriggerGPIAWithRequestAttributes`, `_WAJIntegritySendResponseOrRetry`, `_WCAAPIGenerateGPIAParamOnMain`, `WAIntegrityPrepareSafeSignals(WASafeDetectionType)`, `safesignals/prepare` / `safesignals/generate` y `WASafeSignalsStub`; el sumidero Java en `JniBridge` (`integrity_payload`, `safety-net-attestation`, `sendAttestationResult`) no cambió. La misma librería también contiene las cadenas `WAJIntegrityDataStore*`, `WAJIntegrityEncryptionUtils`, `WAJIntegrityHashUtils`, `_WAJIntegrityCreateEncryptedAES256CBC`, `_WAJIntegrityHashCreateFileSHABase64EncodedData` (presentes; si son nuevas frente a 2.26.41.6 y qué protegen: unknown; propósito solo por los nombres, inferred).

La cadena de tipo de métrica `safety-net-attestation` es una etiqueta legada; no se usa ninguna API de SafetyNet (ver 10). La afirmación "el `WAJIntegrityGpiaStatusRequest` nativo produce la cadena `integrity_payload`" es **inferred** a partir de los nombres; la cadena de llamadas dentro del código nativo despojado de símbolos no fue trazada. Qué dispara una solicitud de estado nativa (programación del cliente vs. solicitud del servidor) es unknown.

El nativo lee ab-props a través de `jnidispatchIII(feature, kind)`; IDs mapeados (found): kind 0: 12->13178, 13->13456, 15->22925, 16->24048; kind 1: 13->13455. `jnidispatchO(1)` devuelve la cadena de ab-prop **10266** (default vacío). El propósito de estos props es unknown. (2.27.2.2: el prop 10266 sigue leído en `JniBridge`; la tabla de mapeo de `jnidispatchIII` no se re-leyó.)

### 3.5 Otros usuarios de Play Integrity

| Clase | Uso | Nivel |
|-------|-----|------|
| Familia `JK4`, `KM0` | SDK de reCAPTCHA Enterprise (`recaptcha.net`) con su propio `StandardIntegrityManager`; el resultado va al parámetro HTTP `recaptcha` (`K49.A0Z`) cuando está presente | found |
| `KLL`, `KLN`, `C42885In8`… | implementación de integridad de Play Core empaquetada (código de librería) | found |

---

## 4. Librería nativa WASafe

### 4.1 Lado Java

| Hook | Comportamiento | Nivel |
|------|-----------|------|
| `jnidispatchI(4)` | carga `libwasafe.so` (`"wasafe"`), registra `WCAAPIEnsureSafeLibraryLoaded libwasafe.so load failed` en `UnsatisfiedLinkError` | found |
| `jnidispatchI(5)` | devuelve la pref `runtime_override` de SharedPreferences `wsafeplatform_context`, si no, la constante `1090327562` (cambiado en 2.27.2.2: la constante es `1142674896` = `0x441bd5d0`) | found |
| Atributo WAM **15611** | la misma constante, escrita como cadena `1090327562` en atributos comunes (cambiado en 2.27.2.2: cadena `1142674896`, establecida en `X/OhJ`) | found |

El significado de `1090327562` es unknown (candidato: valor de runtime / tipo de detección de WASafe, no verificado). (Resuelto en 2.27.2.2, found: `0x441bd5d0` es el build id de la app. El mismo literal está en el constructor de la cadena de versión `X/00X.A00()` junto a `"2.27.2.2"` y en el campo `build_id` del constructor de reportes de error `X/18P`. Por lo tanto la "constante" cambia en cada build, no es un tipo de detección de WASafe, y 15611 reporta el build id. Que `1090327562` fuera el build id de 2.26.41.6 es inferred a partir de esto, no verificado en ese build.)

### 4.2 `libwasafe.so` (14480 bytes, arm64, stripped; build 2.26.41.6, superado en 2.27.2.2, ver 4.2a)

Exports: `WASafeSignalsCreate`, `WASafeSignalsConfigure`, `WASafeSignalsPrepare`, `WASafeSignalsGetBase64EncodedData`, `WASafeSignalsRelease`, `WASafeStatus`. Imports: libc (`stat`, `rand`, `srand`, `gettimeofday`, `malloc`…) y `WASafeDepsCrypto*` de `libwasafedeps.so`.

| Función | Comportamiento decompilado | Nivel |
|----------|---------------------|------|
| `WASafeSignalsConfigure(x)` | guarda `x` (tipo de detección) en una global, limpia una segunda global | found |
| `WASafeSignalsPrepare()` | escribe la constante de estado `0x1092` en una global; ningún otro trabajo | found |
| `WASafeSignalsGetBase64EncodedData()` | pasa los datos/longitud del contexto por encrypt+base64 (`sub_6a00`) y devuelve `{ptr, len}` | found |

Este build (2.26.41.6) de `libwasafe.so` no contiene recolección de señales (no es cierto para 2.27.2.2, ver 4.2a): no hay cadenas de root, debugger, hook, emulador o rutas de archivo, y el único import de filesystem es `stat`. `libwhatsapp.so` también contiene una cadena `WASafeSignalsStub` y `WAIntegrityPrepareSafeSignals(WASafeDetectionType)` con las etiquetas de log `safesignals/prepare` y `safesignals/generate` (found). De dónde provienen los datos que se cifran es unknown.

#### 4.2a `libwasafe.so` en 2.27.2.2: el stub reemplazado por sondeos reales (cambiado en 2.27.2.2; evidencia: delta de `native-libs/libwasafe.so` del research archive, `readelf`/`nm`, decompilación Ghidra)

| Elemento | 2.26.49.6 (nota del research archive) | 2.27.2.2 | Nivel |
|------|------------------------|----------|------|
| Tamaño | 12,960 B | 21,608 B, sha256 `3a1c8321...e7d9a6`, build-id `b9b9e586...22bb52f874e5` | found |
| Exports | 6 | los mismos 6 nombres (`Configure`, `Create`, `GetBase64EncodedData`, `Prepare`, `Release`, `WASafeStatus`) | found |
| Nuevos imports de libc | | `getauxval`, `__system_property_get`, `strncmp`, `memcmp` (además de `stat`, `rand`, `srand`, `gettimeofday` vistos antes) | found |
| `WASafeSignalsPrepare` | stub, guarda `0x1092` | 0x444 bytes; toma un argumento de máscara de bits; con el bit 0 activo decodifica 14 cadenas y ejecuta 10 comprobaciones: comparaciones de propiedades del sistema (códigos `0x564d01`..`0x564d07`, cuatro de ellas mediante un clasificador de valores con una lista de bloqueo de 7 tokens) y tres sondeos de existencia con `stat()` (`0x564d08`..`0x564d0a`); un acierto guarda su código e incrementa un contador; sin aciertos guarda `0x1092` como antes | found (estructura) |
| Significado de los códigos | | la mitad alta `0x564d` es ASCII "VM": se lee como marcadores de detección de máquina virtual / emulador | inferred |
| Nombres de propiedades, rutas de archivo, tokens | | cifrados en reposo, no decodificados | unknown |
| Protección de cadenas | un decodificador (Feistel con clave FNV-1a) | dos variantes de decodificador con nuevas constantes (`WASafeSignalsCreate` 17 cadenas, `Prepare` 14, clasificador 8) | found |
| `WASafeSignalsCreate` (0x738 B) | construye un blob de texto de 240 bytes, 13 sondeos `stat`, 19 campos, palabra de estado al final | mismo layout; el campo final ahora lleva el resultado de Prepare, así que el token cifrado reporta qué comprobación saltó | found (cableado), inferred (significado) |
| Constructor `_INIT_0` | | lee `getauxval(AT_HWCAP)`; en Exynos 9810 (`ro.arch` empieza con `exynos9810`) desactiva los atómicos LSE; no es lógica de seguridad | found / propósito inferred |
| Clave pública del servidor | constante de 32 bytes | idéntica byte a byte (prefijo sha256 `eb99a0d5`), movida al offset de archivo `0xe4b`; rotación frente a 2.26.36.1 unknown | found |

Consecuencias: las afirmaciones de 4.2 "escribe la constante de estado `0x1092` y no hace otro trabajo" y "no hay recolección de señales" ya no se sostienen para 2.27.2.2, y la afirmación de ausencia de 6.4 "no hay cadenas de root/emulador en el nativo" queda debilitada (las cadenas están cifradas en reposo, así que la ausencia de texto plano no prueba nada). Qué es el argumento pasado a `Prepare` / `Configure` desde `libwhatsapp.so`, cuáles son las propiedades y rutas, y si el servidor usa los códigos VM: unknown. Nada de esto se observó en un dispositivo.

### 4.3 `libwasafedeps.so`

Exports `WASafeDepsCryptoInputCreate`, `...SetServerPublicKey`, `...SetData`, `...EncryptBase64`, `...ResultGetData/GetLength/Release`; imports mbedtls (`ctr_drbg`, `entropy`, `gcm_setkey`, `gcm_crypt_and_tag`). Estructura (found a partir de imports y nombres): clave efímera aleatoria, secreto compartido con una clave pública del servidor, AES-GCM, base64. La curva exacta y el KDF no se volvieron a decompilar para este build; una construcción Curve25519 ECDH + AES-GCM es **inferred**. El valor y la rotación de la clave pública del servidor: unknown. (2.27.2.2, found: `libwasafedeps.so` pesa 15,384 B y tiene el mismo sha256 que el build 2.26.49.6; exporta las mismas 8 funciones `WASafeDepsCrypto*`, importa `mbedtls_gcm_*`, `ctr_drbg`, `entropy`, `platform_zeroize` y `MCIBase64EncodeURLSafeCreateASCIIString`, por lo que la cadena de salida es base64 URL-safe. Si coincide con el binario 2.26.36.1 / 2.26.41.6: no comparado.)

#### 4.3a Construcción decompilada de `WASafeDepsCryptoEncryptBase64` (evidencia: decompilación Ghidra de 2.26.36.1 de `libwasafe.so`/`libwasafedeps.so`, found)

`WASafeDepsCryptoEncryptBase64` fue decompilada (no solo inferencia por imports/nombres) en un extracto de 2.26.36.1 de estas dos librerías. La frase "inferred" de 4.3 arriba queda superada para esa construcción, que es **found**, completa por RE estática, sin ningún paso de Frida/runtime:

| Paso | Operación | Nivel |
|------|-----------|------|
| 1 | `mbedtls_ctr_drbg_random(..., 0x20)` → 32 bytes aleatorios, luego clamping Curve25519 (máscara AND de los bits bajos con `0xf8`, set OR del bit 6, se limpia el bit superior) → escalar privado efímero X25519 | found |
| 2 | `FUN_0010597c(ephemeralPub, scalar, basepoint@DAT_0010100a)` — scalar·G → clave pública efímera X25519 | found |
| 3 | `FUN_0010597c(shared, scalar, serverPubKey)` — ECDH X25519 con la clave pública del servidor suministrada por el llamador (`WASafeDepsCryptoInputSetServerPublicKey`) → secreto compartido; el escalar efímero luego se pone a cero con `mbedtls_platform_zeroize` | found |
| 4 | `mbedtls_gcm_init` / `_setkey` / `_crypt_and_tag` — AES-GCM cifra los datos de señal (`WASafeDepsCryptoInputSetData`) bajo una clave derivada del secreto compartido; la longitud de entrada está limitada a `< 0x2801` (10241 bytes) | found |
| 5 | Salida = `ephemeral_pub ‖ AES-GCM ciphertext+tag`, codificada en base64 — el valor que `WASafeSignalsGetBase64EncodedData` (4.2) devuelve como token | found |

Los nombres de función son como fueron decompilados (`FUN_0010597c`, etc. son nombres automáticos de Ghidra en ese extracto, no resueltos a un símbolo de librería). Sigue abierto en este build, no resuelto por lo anterior y no reafirmado como found: el KDF del secreto compartido X25519 a la clave AES-GCM, la derivación del nonce de GCM, y el valor/rotación de la clave pública del servidor (todo unknown, igual que en 4.3). Las señales concretas del dispositivo cifradas por esta construcción y los valores del enum `WASafeDetectionType` también son unknown — el `WASafeSignalsPrepare` de este build es un stub (4.2, "escribe la constante de estado `0x1092` en una global; ningún otro trabajo"), así que no se observó recolección de señales para decompilar; un build más completo o datos suministrados por el llamador vía `...SetData` llevarían los bytes de señal reales, no este. (Cambiado en 2.27.2.2: `Prepare` ya no es un stub, ver 4.2a; la decompilación de 36.1 de `libwasafedeps.so` aún debería aplicar porque esa librería es idéntica byte a byte al build 2.26.49.6, pero la identidad 36.1-49.6 no se verificó.)

---

## 5. Autocomprobación de firma de la app y origen de instalación

### 5.1 Puerta (`AbstractC38241gg.A00`)

```java
long vc = versionCode;
if (vc < 264100600 || vc > 264100608) return 0;          // outside window (2.27.2.2: 270200200 .. 270200208, `X/1dT`)
sha1 = Base64(SHA-1(signatures[0]), 11);
return "OKD31QX-GP7GT780Psqq8xDb15k".equals(sha1) ? 1 : 0;
```

La ventana de versión comienza en el `versionCode` de este build (264100600). El resultado se cachea en un static. (2.27.2.2, found: la ventana es `0x101aed88`..`0x101aed90` = 270200200..270200208 = el `versionCode` de este build y +8, así que de nuevo rota con cada build; la cadena SHA-1 `OKD31QX-GP7GT780Psqq8xDb15k` no cambió. La puerta es `X/1dT.A00`, resultado 1 solo cuando la ventana y el SHA-1 coinciden.)

### 5.2 Verificador (`C27965CCj.A00(pkg, certBytes)`)

| Paso | Comportamiento | Nivel |
|------|-----------|------|
| 1 | Nombre de paquete enmascarado con XOR usando una clave de 5 bytes y comparado con dos arrays de bytes embebidos que decodifican a `com.whatsapp` y `com.whatsapp.w4b` | found |
| 2 | Si el paquete no es ninguno de los dos: devuelve `true` inmediatamente | found |
| 3 | Si no, SHA-256 de los bytes del certificado, enmascarado con XOR y comparado con dos valores embebidos de 32 bytes; coincide -> `false`, no coincide -> `true` | found |

La decompilación de este método falló; los pasos se leyeron del dump de instrucciones. (2.27.2.2: el verificador es `X/MKi.A00(pkg, certBytes)`, cert vía `X/JQL.A00`; las comparaciones de paquete enmascarado con XOR y de SHA-256 siguen ahí. Los valores embebidos no se volvieron a comparar.)

### 5.3 Consumidor

Dentro de `initializeCommonAttributes` de WAM (runnable `RunnableC29340CoR`):

```java
long r = AbstractC38241gg.A00(ctx);          // 1 only when version window + SHA-1 match
if (r == 1) r = verifier(pkg, cert) ? 0 : 1;
common attribute 6251 = r;                   // 1 = both checks passed, 0 = otherwise
```

(2.27.2.2, found: misma lógica en `X/OhJ`: `1dT.A00` = 1, luego `MKi.A00` true da 0, false da 1; el atributo común 6251 se establece ahí, junto a 10255 y 15611.)

Así, **6251 = 1** significa "el certificado de firma coincide con los valores embebidos de WhatsApp" (found); 0 significa no coincidencia o build fuera de la ventana (found). El valor solo se reporta en telemetría. Nada en el cliente reacciona a él (no se encontró ninguna ruta de código que lea el resultado para bloquear o degradar). Uso del servidor: unknown.

### 5.4 Origen de instalación

`getInstallSourceInfo().getInstallingPackageName()` (SDK >= 30, si no `getInstallerPackageName`) comparado con `com.android.vending` (`C18970md`, `RunnableC29340CoR`): guardado en el future `CHH.A01`. Se reporta como atributo WAM **10255** y como `install_source_official` en los conjuntos de atributos de logging (`HO4`, `C08650Nr`, `AbstractC35718FdU`). También el campo `install_source` de `C0Fp` (`wam_daily`). Usos separados de la misma comparación seleccionan el instalador de módulos Voltron (`AbstractC12860bs`) (found). El resultado es telemetría más enrutamiento de descarga de módulos; no se encontró aplicación coercitiva (enforcement). (2.27.2.2, found: el atributo 10255 se establece en `X/OhJ` a partir del future `X/0xE.A01` y `OhJ` contiene el literal `com.android.vending`. `getInstallerPackageName` ahora se llama desde 15 archivos smali, incluidos `WhatsAppLibLoader` (log `load-startup-libs: install source`), `com.facebook.common.dextricks.DexStoreUtils` y 13 clases `X/*` ofuscadas, 7 de ellas con el literal `com.android.vending`. Qué desencadena una discrepancia ahí: unknown; no se encontró enforcement.)

---

## 6. Señales de root, emulador y cliente modificado

### 6.1 Flags de dispositivo de `wam_daily`

`C0Fp` es el evento `wam_daily` (`getEventNameForFalco()`); sus campos de abajo se rellenan en `Cdt` (smali). Se reporta, no se aplica (found).

| Campo | Fuente | Nivel |
|-------|--------|------|
| `is_rooted` | `C00L.A0F(telephony helper)` (2.27.2.2: `X/00P.A0H(telephony helper)`) | found |
| `is_using_custom_rom` | `C00L.A0B()` (cadenas de kernel/fabricante/display: cyanogen, debug, Darky, XDAndroid, MIUI…) (2.27.2.2: `X/00P.A0D()`, misma lista de cadenas) | found |
| `is_whatsapp_plus_user` | `Class.forName("org.acra.ACRA")` tiene éxito (2.27.2.2: el literal `org.acra.ACRA` sigue en `X/OXo`, `X/18P`, `X/Nc7`) (la clase está ausente de este APK; típicamente empaquetada por clientes de terceros) | found (comprobación); "típicamente empaquetada" inferred |
| `is_genymotion` | sondeo de paquete para la región `com.genymotion.superuser` en `Cdt`; condición exacta parcialmente trazada (2.27.2.2, `X/OXo`: true cuando existe el archivo `/dev/com.genymotion.superuser.daemon` o el paquete `com.genymotion.superuser` está instalado) | found (sondeo), lógica inferred en 2.26.41.6; found en 2.27.2.2 |
| `is_monkeyrunner_running` | fuente no resuelta (2.27.2.2, `X/OXo`: ejecuta `ps` vía `Runtime.exec` y busca `com.android.commands.monkey` en la salida) | unknown en 2.26.41.6; found en 2.27.2.2 |
| `google_play_services_available`, `google_play_services_version`, `install_source` | presentes en el mismo evento | found |

### 6.2 Heurística de root `C00L.A0F`

Static cacheado. Verdadero cuando se cumple alguna de: `Build.TAGS` contiene `test-keys`; existe `/system/app/Superuser.apk`; `su` ejecutable en `/system/bin/su` o `/system/xbin/su` (`canExecute`), con logging extra `app/dly`; product/model/manufacturer tipo emulador (`sdk`) o sin SIM/telefonía (el flag `z` solo se usa para el sufijo del log, found). Helpers relacionados: `A0C` emulador (marca/dispositivo `generic`, `goldfish`, `ranchu`, `google_sdk`, `Emulator`, `Android SDK built for x86`, `Genymotion`), `A0D` automatización de pruebas (propiedad del sistema `fb.running_sapienz`).

(Cambiado en 2.27.2.2, found: los cuatro helpers se movieron a `X/00P` con letras nuevas: root `A0H`, emulador `A0E`, ROM personalizada `A0D`, automatización de pruebas `A0F`. Las comprobaciones de root de `A0H` son las mismas (`test-keys`, `/system/app/Superuser.apk`, `/system/bin/su`, `/system/xbin/su`, log `app/dly `). La lista de emulador creció: además de las cadenas de arriba ahora también coincide con `unknown`, `sdk_google`, `sdk`, `sdk_x86`, `sdk_gphone64_arm64`, `vbox86p`, `emulator`, `simulator`. La lista de ROM personalizada sigue teniendo `cyanogen`, `debug`, `Darky`, `XDAndroid`, `MIUI` y más. Contra qué campos de Build se comparan las cadenas de emulador no se re-leyó.)

### 6.3 Dónde se consume `A0F`

| Consumidor | Uso | Nivel |
|----------|-----|------|
| Constructor de informes de depuración `C10V` | agrega `DC-RTED` (root) y `DC-BACRM` (ROM personalizada) al texto de diagnóstico | found |
| Mapa de diagnóstico de contact-us `C1Z` | clave `diagnostic` = `rted ` (y `nw-wap ` si `org.acra.ACRA` está presente) | found |
| `C28049CFz` (estado del flujo de verificación) | contexto de contact-us `register-phone-rtd` en la pantalla de número de teléfono | found |
| `Cdt` | `wam_daily.is_rooted` | found |
| `KH2` (crash reporter `lacrima`) | `ExtraDeviceInfoCollector` escribe el flag de root (`test-keys`, `Superuser.apk`, `su` en `PATH`) en los reportes de fallos | found |

(2.27.2.2: consumidores re-resueltos como `X/18P` (`DC-RTED ` vía `A0H`, `DC-BACRM ` vía `A0D`), `X/Nc7` (`rted `, `nw-wap `), `X/NvK` (`register-phone-rtd`), `X/WaB` (crash reporter `ExtraDeviceInfoCollector`, `lacrima`), `X/OXo` -> `MpA` (`wam_daily`). Existen nuevos sitios de llamada de `A0F` (automatización de pruebas) en `X/NbW`, `X/MKX`, `ChatTransferActivity` y `SettingsGoogleDrive`; qué hacen con él no se leyó.)

Ninguno de estos bloquea el registro o la mensajería (found: ninguna rama termina el flujo por estos booleanos). Si el servidor pondera los flags de `wam_daily`: unknown.

### 6.4 No encontrado

| Comprobación | Resultado |
|-------|--------|
| Cadenas de Magisk, Xposed (`de.robv`), Substrate, Frida en el código de WhatsApp (`libwhatsapp.so`, Java) | not found (2.27.2.2: no se volvió a barrer; debilitado porque el nuevo `libwasafe.so` decodifica sus cadenas en runtime, 4.2a) |
| Autocomprobación de `ro.kernel.qemu`, `FLAG_DEBUGGABLE` | not found |
| Lista de paquetes prohibidos para clientes modificados conocidos (GB, FM, Plus) | not found (2.27.2.2: no se volvió a barrer) |
| Autocomprobación de CRC de dex / assets | not found en esta pasada (no se buscó exhaustivamente) |
| Comprobación de clave respaldada por hardware (`KeyInfo.isInsideSecureHardware`) en el código de atestación propio de WhatsApp | not found (solo en las clases de librería `BinderC48420LDc`, `C51962N8y`) |
| `FetchIntegritySignals`, `IntegrityChallengeResponse`, `relax_integrity_constraints_for_bb_wa_tenured_accounts` | not found en ninguna parte del APK (Java, smali, assets, nativo) (2.27.2.2: `FetchIntegritySignals` e `IntegrityChallengeResponse` siguen ausentes del árbol apktool según la re-verificación del research archive; el tercer nombre no se volvió a buscar; la ausencia en el árbol no es evidencia de que no existan en el servidor o la web) |
| API `SafetyNet` | not found (2.27.2.2: `safety-net-attestation` sigue siendo solo una etiqueta de métrica en `JniBridge`) |

`isDebuggerConnected` aparece solo en el detector de ANR (`SigquitBasedANRDetector`) y en los helpers de fallos.

---

## 7. Feature flags y ab-props

| ID | Valor / default | Controla |
|----|-----------------|----------|
| **1934** | `true` | puerta maestra de blacknoise (`C25730yT.A06`) |
| **1935** | `true` | envía la stanza `keystore_attestation` después de conectar |
| **2067** | 86400 | segundos mínimos entre envíos de stanza |
| **2074** | `the_well_of_wishes_awaits_in_the_crypt_of_decay` | base del alias de clave |
| **2075** | `SHA256withECDSA` | algoritmo de firma |
| **2076** | `EC` | algoritmo de clave |
| **2078** | 32 | longitud del nonce aleatorio |
| **2079** | 86400 | segundos de validez del certificado y renovación dinámica |
| **2427** | 600 | segundos mínimos entre regeneraciones dinámicas |
| **4878** | 600 | segundos de renovación estática |
| **2863** / **2864** | 1000 / 5 | base de backoff en tiempo de registro (ms) / intentos |
| **4696** | 1880 | espera de registro para atestación (ms) |
| **3753** | `false` | parámetro `gpia` de registro |
| **4263** | 1800 | timeout de solicitud `gpia` |
| **6430** | `true` | precalentamiento de atestación de dispositivo vinculado (`H1K`) |
| **6431** | 600000 | edad de caché de atestación de dispositivo vinculado (ms) |
| **6433** / **6434** | 5 / 1000 | intentos / timeout del lifetime-manager de atestación de dispositivo vinculado |
| **7217** | 1 | módulo de bucket de atestación de dispositivo vinculado |
| **7006** | `false` | precalentamiento de Play Integrity de dispositivo vinculado (`H1J`) |
| **7007** | 21600000 | edad de caché del token de dispositivo vinculado (ms) |
| **7009** / **7010** | 5 / 1000 | intentos / timeout de Play Integrity de dispositivo vinculado |
| **10266** | cadena vacía | cadena entregada al nativo vía `jnidispatchO(1)` |
| **26215** | `false` | ruta alternativa de verifySecurityCode en `K49` (no específica de integridad) |

Los defaults son los valores compilados; el servidor puede sobrescribir los ab-props (found: tabla de props; los valores del servidor son unknown).

Verificación en 2.27.2.2 (found para los ids, defaults no re-leídos): los ids 1934, 1935, 2067, 2074, 2075, 2076, 2078, 2079, 2427, 2863, 2864, 3753, 4263, 4696, 4878, 6430, 6431, 6433, 6434, 7006, 7007, 7009, 7010, 7217, 10266 y 26215 siguen apareciendo todos en las clases de integridad listadas en 1.1 (`X/18X`, `X/2HN`, `X/O52`, `X/Oje`, `X/OjV`, `X/Oh2`, `JniBridge`, los clientes Gpia). Los ids de prop no se renumeraron; no se encontró ningún id de la tabla que se haya movido. La propiedad de los props de dispositivo vinculado (clases fusionadas `Oje`/`OjV`) no está resuelta a una sola función. Nuevos vecinos 6432 y 7008 aparecen junto a los props de dispositivo vinculado (significado unknown).

---

## 8. Casos de error

| Síntoma | Causa | Solución / nota |
|---------|-------|-----------|
| Sin stanza `keystore_attestation` | prop 1934 o 1935 en false; enviada dentro de los últimos 2067 s; cadena nula | por diseño |
| Reporte de error `attestation-creation` | falló la generación de clave (`ProviderException`, sin TEE) | se reintenta después, limitado por 2427 |
| `attestation-nocertchain` | `getCertificateChain` falló o está vacía | – |
| `attestation-nosign` | se llamó `A07` sin entrada de clave estática | – |
| `blacknoise/regeneration attempted too soon, waiting` | `ka_retried_ts` dentro de 600 s | esperar |
| `blacknoise: not boostrapped for reg` | `C25810yb.A00` en false en tiempo de registro | la atestación se omite para ese registro |
| Play Integrity 1001 / 1002 / 1003 / 1004 / 1005 | sin red / > 5 prepare cada 60 s / no preparado / timeout / sin clave estática | códigos internos (`JCX`) |
| Falta `gpia` en la solicitud de registro | prop 3753 en false o la solicitud falló (resultado null puesto como vacío) | ver 3.2 |
| `libwasafe.so load failed` | `UnsatisfiedLinkError` | solo se registra (2.27.2.2: la cadena `JniCallbacksAndroidIntegrity/WCAAPIEnsureSafeLibraryLoaded libwasafe.so load failed` sigue en `JniBridge`) |
| Atributo de firma 6251 = 0 | APK re-firmado, certificado distinto, o build fuera de `264100600..264100608` (2.27.2.2: `270200200..270200208`) | solo telemetría |

---

## 9. Clientes Baileys / de protocolo

| Elemento | Afirmación | Nivel |
|------|-----------|------|
| Comprobaciones del lado de la app | Un cliente de protocolo puro nunca ejecuta nada del código anterior | found (por definición) |
| Stanzas `keystore_attestation` / `integrity_payload` | Un cliente que las omite simplemente no las envía; si el servidor rechaza, limita o marca esas cuentas: unknown | unknown |
| Parámetro de registro `gpia` | Opcional por default (prop 3753 `false`); la aplicación del lado del servidor por región/cuenta: unknown | unknown |
| Falsificar la atestación | La cadena debe estar anclada en raíces de hardware/Google y portar el desafío; no hay secreto del cliente para copiar, la validación vive en el servidor | inferred |
| Riesgo conocido | La política del lado del servidor depende de datos que este reporte no puede observar (comportamiento, antigüedad de la cuenta) | unknown |

Solución: ninguna derivable estáticamente. Enviar valores fabricados no está respaldado por ninguna evidencia encontrada aquí.

---

## 10. Distinciones clave

| No confundir | Hecho |
|----------------|------|
| Cadena de métrica `safety-net-attestation` vs. SafetyNet | solo una etiqueta; el payload viene de Play Integrity; no existe ninguna API de SafetyNet en el código |
| `keystore_attestation` vs. `integrity_payload` | stanzas distintas: cadena de certificados DER (bytes) vs. cadena de token de Play Integrity; productores distintos (Java/Keystore vs. nativo/Play) |
| `gpia` Java (API estándar, request hash) vs. GPIA clásico nativo | APIs y sumideros distintos (parámetro HTTP vs. `<ib>`); la construcción del nonce de la variante nativa no fue trazada |
| Atestación estática vs. dinámica | alias estático `..._static` (registro), alias dinámico (post-conexión, dispositivo vinculado, passkey) |
| Nonce | clave pública estática del cliente en tres consumidores; bytes del servidor en el consumidor de passkey |
| `blacknoise` vs. WASafe | atestación de Keystore (Java) vs. librería nativa de blob cifrado |
| WASafe vs. "señales" | el `libwasafe.so` de 2.26.41.6 no recolecta nada; el nombre implica señales, el código no. Cambiado en 2.27.2.2: `Prepare` ahora ejecuta sondeos de propiedades del sistema y `stat` (4.2a), así que el nombre ya no engaña; el conjunto de señales sigue siendo unknown |
| 6251 vs. 10255 | coincidencia de firma vs. instalador de Play |
| `is_whatsapp_plus_user` vs. una allowlist de clientes modificados | un sondeo reflectivo de clase; no existe ninguna allowlist |
| `integrityai`, `bizintegritysignals` | funciones de seguridad de contenido / negocio (detección de estafas, UI de señales de negocio), no atestación del cliente |
| Build id vs. valor de WASafe | 2.27.2.2: el atributo 15611 y el default de `jnidispatchI(5)` son el build id de la app `1142674896`, no un tipo de WASafe |
| WFAC / `waffle` | UI de baneo y vinculación de cuentas, no un componente de atestación |
| Reporte vs. aplicación (enforcement) | todos los resultados de root, emulador, firma e instalador encontrados son telemetría o texto de soporte |

---

## 11. Componentes relacionados que no son atestación del cliente

| Componente | Hechos | Nivel |
|-----------|-------|------|
| `com.whatsapp.integrityai` | `IntegrityAiOrchestrator`, `ScamDetectorImpl`, descarga de modelo (`IntegrityAiModelDownloadCoordinator`, tier de dispositivo), UI de opt-in `ScamDetectionSettingsActivity`; etiqueta de almacén de resultados `IntegrityAi/ScamDetectionResultStore`; un clasificador nativo llamado `kaleidoscope` no fue re-verificado en este build (2.27.2.2: según el research archive, `kaleidoscope` en `librust.so` se lee como un validador de tipo de archivo adjunto, validadores zip/gz/PDF/`was` y coincidencia jpeg/png, sin cadenas de ban/scam/phishing; "no es un clasificador de integridad" es inferred; `review/ScamVerdictReviewWorker` lee la tabla `integrity_analysis_result`, etiquetas y acciones controladas unknown) | found (estructura); la parte nativa es unknown |
| `com.whatsapp.bizintegritysignals` | fetcher y manager de GraphQL para las señales de integridad de negocio mostradas en la UI | found |
| `com.whatsapp.waffle.wfac` | UI de decisión de baneo (`WfacBanActivity`, `WfacBanDecisionFragment`, `WfacUnbanDecisionFragment`) | found |
| `com.whatsapp.waffle.accountlinking` y relacionados | vinculación de cuentas, SSO, crossposting, verificación de edad (directorios de 2.27.2.2: accountlinking, age, api, clientcacheprivate, companions, crossposting, deeplink, foagraph, foalinking, integration, reglinkingupsell, sso, wfac; `clientcacheprivate` y `foalinking` pueden ser nuevos, propósito unknown) | found |

---

## 12. Flujo de extremo a extremo

Los ids de clase del diagrama son de 2.26.41.6; los equivalentes de 2.27.2.2 están en 1.1. La forma del flujo no se re-trazó de extremo a extremo en 2.27.2.2; los cambios son los clientes Gpia que reemplazan a `C45007Jkc`, el valor `gpia` como `byte[]`, el firmante invocable por JNI (2.4) y el WASafe que ya no es un stub (4.2a).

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

## 13. Incógnitas

| Pregunta | Por qué es unknown |
|----------|-------------|
| Validación y aplicación en el servidor de cualquier token | del lado del servidor, no se observó tráfico |
| Qué dispara el `WAJIntegrityGpiaStatusRequest` nativo y cómo se construye el nonce | código nativo despojado de símbolos no trazado (decompilador para la librería grande no disponible aquí) |
| De dónde provienen los datos de entrada de WASafe y qué significa `1090327562` | no se encontró ningún productor en los nativos despojados de símbolos. 2.27.2.2: el número es el build id de la app (4.1), resuelto; el origen de los datos sigue unknown (`Create` construye su propio blob de 240 bytes, 4.2a) |
| Derivación de clave (KDF) del secreto compartido X25519 de WASafe → AES-GCM y derivación del nonce de GCM (4.3a) | no se volvió a decompilar; los cuerpos de función posteriores al paso ECDH no fueron trazados |
| Valor/rotación de la clave pública del servidor de WASafe (4.3a) | suministrada por el llamador vía `WASafeDepsCryptoInputSetServerPublicKey`, no se encontró ningún productor |
| Señales concretas de dispositivo de WASafe y valores del enum `WASafeDetectionType` (4.3a) | 2.26.41.6: `WASafeSignalsPrepare` es un stub (4.2). 2.27.2.2: existen sondeos reales (4.2a) pero sus nombres de propiedades, rutas de archivo y tokens están cifrados en reposo y no decodificados; los argumentos reales de `Configure` / `Prepare` desde `libwhatsapp.so` no se leyeron |
| Uso en el servidor de los códigos VM de WASafe `0x564d01`..`0x564d0a` (4.2a) | sin evidencia del servidor; la lectura "VM" es inferred a partir de la mitad alta ASCII |
| Uso nativo de los bytes de atestación en tiempo de registro | solo es visible la entrada JNI (`jvidispatchIOO(1)`) |
| Consumidores de la cadena cacheada de `H1K` y el token de `H1J` | los sitios de llamada no están resueltos en el código decompilado |
| Significado del ab-prop 10266 y los IDs de feature de `jnidispatchIII` | solo valores |
| Fuente de `is_monkeyrunner_running`, condición exacta de `is_genymotion` | no trazado en 2.26.41.6; trazado en 2.27.2.2 (la salida de `ps` contiene `com.android.commands.monkey`; archivo del daemon de Genymotion o paquete, 6.1) |
| Llamadores de `C25730yT.A07` (firma) | ninguno encontrado en 2.26.41.6; posibles huecos de decompilación. 2.27.2.2: llamadores encontrados (`JniBridge.jnidispatchOO` caso 4, `X/NrS`, 2.4); el payload nativo firmado y el destino de la firma son unknown |
| Si existe alguna aplicación (enforcement) para los flags de telemetría | no se encontró ninguna rama del cliente; el servidor es unknown |
</content>
