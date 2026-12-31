<!-- src-sha1: 6dda55a1480a1ef38d40b7d1c70b9396be87acfb -->
# WhatsApp Pagos: UPI, reglas OTP de NPCI y Common Library — Full RE Report
**Versión:** 2.27.2.2 | **Fecha:** 2026-12-31
**Alcance:** conjunto de assets de la NPCI Common Library (CL) (`version*.properties`, `validation.properties`, `cl-messages_en_us.properties`, `cl-app`/`cl-util`), las plantillas de campos en fragmentos base64 y su decodificación, el constructor del `salt` codificado en el código, enumeraciones de `credType` y códigos de error de la CL, formatos de bloques de credencial/challenge, el conjunto de reglas de lectura automática de OTP (`npci_otp_rules.json`, ambas generaciones) y sus consumidores, evolución por versión (2.26.34.4 → 2.26.49.6 → 2.27.2.2), contenido del build Business

---

## 1. Resumen

La entrada del PIN UPI de India y el manejo de credenciales bancarias se delegan a una biblioteca embebida propiedad de NPCI bajo `org.npci.upi.security.*` (la "CL"). Este informe cubre los **assets de datos** de la CL y los **formatos de bloques de credencial/OTP** que la CL consume y produce. La funcionalidad de pagos en general (mensajes proto, rails, operaciones GraphQL, arquitectura AIDL, criptografía de vinculación de dispositivo, flags) está en `WA_PAYMENTS.md` (secciones 3, 6, 10); este informe solo añade lo que ese informe no tiene y no lo repite. Los doc_ids GraphQL de las operaciones `Upi*` están en `WA_GRAPHQL_MEX_IDS.md`.

| Pieza | Dónde (2.27.2.2) | Función | Tier |
|---|---|---|---|
| Plantillas de campos | `assets/version.properties` (14 claves), `assets/version_cl_1.5.properties` (10 claves) | fragmentos base64 de plantillas de mensaje `{[field]\|[field]\|...}` | `found` (decodificación), lógica de selección `unknown` |
| Validación de entrada | `assets/validation.properties` | 3 regex activas + taxonomía más rica comentada | `found` |
| Bundle de cadenas | `assets/cl-messages_en_us.properties` (2083 B) | 7 etiquetas payinfo, 3 mensajes de validación, texto de error `l05`–`l32` | `found` |
| Stubs vacíos | `assets/cl-app.properties` (0 B), `assets/cl-util.properties` (4 claves vacías) | marcadores de posición | `found` |
| Reglas OTP | `assets/npci/npci_otp_rules.json` (636 B, 7 reglas) | conjunto de regex de remitente SMS/disparador/OTP | `found` |
| Generación legacy | `assets/cl18/*` (copias antiguas de todo lo anterior + archivo OTP de 5 reglas) | generación antigua de la CL, espejo del consumidor `com.whatsapp.npci.cl18.*` | `found` |
| Loader | `org.npci.upi.security.pinactivitycomponent.OooOOOO` | lee `cl-app`, `validation`, `version` `.properties`, `cl-messages_` + locale | `found` |
| Constructor del salt | `...pinactivitycomponent.o0000O00` | une los campos de pago con `\|` a partir del JSON del bundle `salt` | `found` (estructura) |
| Constructor del challenge | `...pinactivitycomponent.o000000O` | blobs con prefijo `2.3-v1.8\|`, `2.3.lite-v1.8\|`, `2.4.token-v1.9_v1\|` | `found` (prefijos) |
| UI de PIN/OTP | `...pinactivitycomponent.GetCredential` | construye el JSON de credencial, cachea el tipo de OTP | `found` |
| Consumidor OTP | `...pinactivitycomponent.o000O0O0` | aplica las reglas OTP | `found` |

Los ids de clases ofuscadas son de 2.27.2.2 salvo indicación. La evidencia del research archive de builds anteriores está etiquetada (assets crudos 2.26.34.4, reverificación 2.26.49.6). Todo el análisis es estático (lectura de assets, strings smali); nada se capturó en la red ni se ejecutó. Si el flujo de pago enlaza en runtime la generación de nivel superior o la `cl18` es `unknown`.

---

## 2. Inventario de assets por build

### 2.1 Consumer 2.27.2.2 (`found`)

| Archivo | Nivel superior | `cl18/` | Notas |
|---|---|---|---|
| `cl-app.properties` | 0 B | 0 B | vacío |
| `cl-util.properties` | 11 B (claves `1`–`4`, valores vacíos) | 14 B | sin contenido |
| `validation.properties` | 570 B | 585 B (CRLF) | ambos con contenido idéntico a la copia de investigación 2.26.34.4 (diff sin CR vacío) |
| `version.properties` | 1014 B, **14 claves** | 624 B, 10 claves | claves 1–10 idénticas entre generaciones (`cl18` no tiene salto de línea final); claves 11–14 solo en el nivel superior |
| `version_cl_1.5.properties` | 577 B, 10 claves | ausente | difiere de `version.properties` solo en la clave `4` |
| `cl-messages_en_us.properties` | 2083 B | 2041 B | solo difiere la línea `l30` (6 vs 15 valores de `credType`) |
| `npci/npci_otp_rules.json` | 636 B, 7 reglas | 490 B, 5 reglas | sección 8 |

### 2.2 Business 2.27.2.2 (`found`)

| Comprobación | Resultado |
|---|---|
| Assets de CL en `assets/` | solo `version_cl_1.5.properties` (idéntico byte a byte al archivo del consumer) |
| `validation.properties`, `cl-messages`, `cl18/`, `npci/` | ausentes |
| Referencia smali a `org/npci` | ninguna |
| Estado de Business 2.26.49.6 | no comprobado (`unknown`) |

Por tanto Business no incluye runtime de CL en este build; su código UPI de India es el paquete separado `payments.indiaupi.smb.*` (ver `WA_PAYMENTS.md` sección 3).

---

## 3. `version.properties`: plantillas de fragmentos

### 3.1 Cabecera (`found`, 2.26.34.4 y 2.27.2.2 idénticas)

```
# Created By - Abhishek Shaw
# This will add salt to the message vaes on the ordering as per version number
#1.0=[txnId]|[commonLibraryVersion]|[componentMessage]|[txnAmount]|[randomNumber]
#1.0=[txnId]|[commonLibraryVersion]|[componentMessage]|[deviceId]|[appId]
# Changed Number 4
```

Las dos líneas comentadas `1.0=` describen un orden de campos más antiguo (`commonLibraryVersion`, `componentMessage`, `randomNumber`) que ya no coincide con el payload codificado; la nota "Changed Number 4" es coherente con que el payload se editó después de escribir los comentarios (`inferred`). La expansión "Common Library" es `inferred` a partir del literal `[commonLibraryVersion]` y de la nomenclatura `CLRemoteService`/`cl-`; ninguna cadena la escribe explícitamente.

### 3.2 Claves 1–10: cortes por offset de una sola cadena base64 (`found`, reproducido en 2.27.2.2)

Las claves 1–10 no son piezas secuenciales. Cada una es una subcadena exacta del base64 de la plantilla siguiente, en los offsets indicados (10 de 10 coinciden, comprobado con un script contra el archivo 2.27.2.2; los mismos offsets que la decodificación de investigación de 2.26.34.4):

```
{[txnAmount]|[txnId]|[payerAddr]|[payeeAddr]|[appId]|[mobileNumber]|[deviceId]|[credType]}
```

| Clave | Offset en base64 | Decodificación aislada (investigación 2.26.34.4) |
|---|---|---|
| 1 | 0 | `{[txnAmount]\|[txnId]\|[payer` |
| 2 | 58 | UTF-8 no válido |
| 3 | 33 | UTF-8 no válido |
| 4 | 85 | UTF-8 no válido (cola `...[deviceId]\|[credType]}`) |
| 5 | 39 | error de longitud |
| 6 | 76 | `ileNumber]\|[dev` |
| 7 | 36 | `Addr]\|[payeeAddr` |
| 8 | 15 | error de longitud |
| 9 | 49 | error de longitud |
| 10 | 5 | error de longitud |

Concatenar las claves 1→10 no reconstruye la cadena (texto limpio intercalado con binario, resultado negativo `found`). Qué cortes se eligen en runtime y en qué orden es `unknown`: el loader `OooOOOO` se leyó solo hasta la llamada a `Properties.getProperty`, el consumidor de los fragmentos no se trazó.

### 3.3 Claves 11–14 (`found`)

| Clave | Contenido | Estado de decodificación |
|---|---|---|
| 11 | `mVyXXxbZGV2aWNlSWRdfFtlUnVwZWVXYW` | corte de la plantilla de la variante eRupee, offset 85 |
| 12 | `xsZXRBZGRyZXNzXXxbY3JlZFR5cGVdfQ` | corte de la misma plantilla, offset 118 (empieza donde termina la clave 11) |
| 13 | base64 completo, con padding | `{[txnId]\|[txnAmount]\|[appId]\|[deviceId]\|[mobileNumber]\|[credType]\|[payeeAddr]\|[payerAddr]\|[purposeCode]\|[initiationMode]\|[txnTimestamp]}` |
| 14 | base64 completo, sin padding | `{[txnAmount]\|[txnId]\|[payerAddr]\|[payeeAddr]\|[appId]\|[mobileNumber]\|[deviceId]\|[credType]\|[txnTimestamp]}` |

Las claves 11 + 12 unidas (con un carácter inicial ficticio para llegar al límite de 4 caracteres) decodifican a `er]|[deviceId]|[eRupeeWalletAddress]|[credType]}` (`found`). Son cortes de la plantilla de 8 campos con `[eRupeeWalletAddress]` insertado antes de `[credType]`, con offsets que coinciden con `{[txnAmount]|[txnId]|[payerAddr]|[payeeAddr]|[appId]|[mobileNumber]|[deviceId]|[eRupeeWalletAddress]|[credType]}` (`inferred` como plantilla completa; solo la cola está decodificada directamente).

### 3.4 `version_cl_1.5.properties` (`found`)

Misma cabecera y claves que `version.properties`, salvo que la clave `4` es más corta (`mVyXXxbZGV2aWNlSWRdfQ==`). Los diez fragmentos coinciden con subcadenas de la plantilla **sin** `[credType]` en los mismos offsets:

```
{[txnAmount]|[txnId]|[payerAddr]|[payeeAddr]|[appId]|[mobileNumber]|[deviceId]}
```

El nombre del archivo incluye la versión de CL `1.5`; el nombre del directorio `cl18` sugiere CL 1.8 (`inferred`; el prefijo de challenge `2.3-v1.8` de la sección 7.2 lo respalda). Si `version_cl_1.5` es un fallback, un destino de rollback o peso muerto es `unknown`. Es el único asset de CL que incluye Business.

### 3.5 Vocabulario de campos

| Campo | En plantilla de 8 campos | En clave 13 | En clave 14 | En el constructor de salt `o0000O00` (sección 4) |
|---|---|---|---|---|
| `txnAmount` | sí | sí | sí | sí |
| `txnId` | sí | sí | sí | no (se pasa como argumento, `inferred`) |
| `payerAddr` / `payeeAddr` | sí | sí | sí | sí |
| `appId`, `mobileNumber`, `deviceId` | sí | sí | sí | sí |
| `credType` | sí | sí | sí | no (argumento, `inferred`) |
| `txnTimestamp` | no | sí | sí | sí |
| `purposeCode`, `initiationMode` | no | sí | no | no |
| `eRupeeWalletAddress` | solo claves 11/12 | no | no | sí |
| `accountRef`, `payerLiteAccNumber`, `tokenDetails`, `bioAuthRef`, `random` | no | no | no | sí |

---

## 4. Constructor del `salt` codificado en el código (`o0000O00`, 2.27.2.2, estructura `found`)

`o0000O00.OooO00o(Context, String, String, String)` lee el JSON del bundle `salt` (claves listadas abajo) y construye una única cadena unida con `|`. Leído desde smali (sin decompilación), por lo que el mapeo registro-campo es `inferred` a partir del orden de instrucciones.

| Paso | Detalle |
|---|---|
| Campos leídos del JSON `salt` | `txnAmount`, `appId`, `deviceId`, `mobileNumber`, `payerAddr`, `payeeAddr`, `accountRef`, `payerLiteAccNumber`, `txnTimestamp`, `eRupeeWalletAddress`, `random` (strings, `optString`); `tokenDetails` (JSONObject); `bioAuthRef` (string) |
| Unión | `StringBuilder` con dos argumentos string primero (identidad no trazada), luego cada campo no nulo seguido de `\|` |
| Orden de anexado (inferido de los registros) | `appId`, `mobileNumber`, `deviceId`, `payerAddr`, `payeeAddr`, `txnAmount`, `accountRef`, `payerLiteAccNumber`, `txnTimestamp`, `eRupeeWalletAddress`, `tokenDetails` (si no está vacío), `bioAuthRef` |
| Cola | se elimina el `\|` final cuando es el último carácter |
| `random` | se lee pero no se anexa en esta ruta (`inferred`) |
| Entrega | el resultado se pasa con los valores de app/trust a `o000oOoO.OooO00o(String,String,String,String)` |

Este orden codificado en el código difiere de las plantillas de `version.properties` (que empiezan con `txnAmount`). Cómo se relacionan las plantillas y este constructor (plantilla seleccionada por versión de CL vs plantilla sin usar en esta ruta) es `unknown`. No equiparar las plantillas de los assets con el orden del salt en la red.

Una segunda ruta de JSON por credencial en `GetCredential` (`OooO00o` alrededor del literal `{ "version": "1.0", "credType": "`) lee `txnAmount`, `payerAddr`, `payeeAddr`, `mobileNumber`, `appId`, `deviceId`, `txnTimestamp`, `bioAuthRef` con valor por defecto `""` y separador `|` (strings `found`; orden de ensamblado no trazado).

---

## 5. `validation.properties` (`found`)

| Clave | Valor |
|---|---|
| `validation.alpha.regex` | `^[a-zA-Z]+$` |
| `validation.num.regex` | `^[0-9]+$` |
| `validation.alphanum.regex` | `^[a-zA-Z0-9]+$` |

Taxonomía comentada (inactiva) con `[min]`/`[max]` sustituidos en runtime: `a=^[a-zA-Z]{[min],[max]}+$`, `an=^[a-zA-Z0-9]{[min],[max]}+$`, `ans=^[a-zA-Z0-9!@#$%^&*()_-]{[min],[max]}+$`, `ns=^[0-9!@#$%^&*()_-]{[min],[max]}+$`, `n=^[0-9]{[min],[max]}+$`. El comentario de cabecera dice que el archivo "is read by the component and the validation is imposed based on that" (`found`). El uso de las variantes con límites en otras partes en runtime es `unknown`. `cl18/validation.properties` (585 B, finales de línea CRLF) tiene contenido idéntico al archivo de nivel superior de 570 B tras quitar los CR (`found`, diff vacío).

---

## 6. `cl-messages_en_us.properties`

### 6.1 Etiquetas y mensajes de validación (`found`)

| Clave | Texto |
|---|---|
| `payinfo.payeename.label` | Payee Name |
| `payinfo.note.label` | Note |
| `payinfo.refid.label` | Ref Id |
| `payinfo.refurl.label` | Ref Url |
| `payinfo.account.label` | Account No. |
| `payinfo.txnamount.label` | Amount |
| `payinfo.mobilenumber.label` | Registered Mobile No. |
| `validation.alpha.error.message` | Should be alphabets only |
| `validation.num.error.message` | Should be numeric only |
| `validation.alphanum.error.message` | Should be blend of alphabets & numeric only |
| `validation.error.displaymessage` | Technical Issue, please try after some time |

### 6.2 Tabla de errores de la CL `l05`–`l32` (`found`)

Códigos `L` referenciados en `o0000O00` (2.27.2.2, conteo de const-string): `L06`–`L17`, `L24`, `L25`, `L27`–`L32`, más `L40`. `L05`, `L18`–`L23`, `L26` no se referencian en esa clase (no se buscaron otras clases, por lo que el uso es `unknown`).

| Código | Mensaje | Referenciado en `o0000O00` |
|---|---|---|
| l05 | Technical Issue, please try after some time | no |
| l06 | Key Code has not been provided in input | sí |
| l07 | Error while parsing Key Code from input | sí |
| l08 | XML Payload has not been provided in input | sí |
| l09 | Error while parsing XML Payload from input | sí |
| l10 | Error while parsing Controls from input | sí |
| l11 | Error while parsing Configuration from input | sí |
| l12 | Salt has not been provided in input | sí |
| l13 | Error while parsing Salt from input | sí |
| l14 | Error while parsing Pay Info from input | sí |
| l15 | Error while parsing Locale from input | sí |
| l16 | Unknown error occurred | solo código (`L16`, sin clave de mensaje) |
| l17 | Trust has not been provided | sí |
| l18 | Mandatory salt values have not been provided | no |
| l19 | Error while parsing mandatory salt values | no |
| l20 | Trust is not valid | no |
| l21 | Need to initialize first | no |
| l22 | Valid SecurePinUrl missing from Cred Allowed | no |
| l23 | Invalid response received from issuer bank for ATM Pin | no |
| l24 | CredType is missing | sí |
| l25 | Invalid credType combination.Allowed-[pay,reqBalChk] or [collect,reqBalChk] | sí |
| l26 | CredType - reqBalChk is missing supporting types.Allowed-[pay,reqBalChk] or [collect,reqBalChk] | no |
| l27 | CredType and TransactionId should be an array | sí |
| l28 | TransactionId count is not same as CredType | sí |
| l29 | TransactionId can not be same | sí |
| l30 | Invalid cred type. Supported-[...] (sección 6.3) | sí |
| l31 | Transaction Id is missing | sí |
| l32 | Invalid Controls combo received. | sí |
| `L40` | `Lite or Biometric key not found` (literal en el código, **sin** clave de bundle) | sí (nuevo respecto al bundle de 2.26.34.4) |

Condiciones de disparo vistas en el mismo método (`inferred` a partir de comprobaciones `String.contains`, flujo de control no decompilado): `L32` se dispara cuando la cadena de controls contiene tanto `AADHAAR` como `ATMPIN`; `L40` se dispara cuando contiene `BIOAUTH`, `ARQC` o `IDENTITY` y no hay clave `NPCI-LITE`. Los demás disparadores (qué provoca `L25`, `L28`, etc.) no se trazaron.

### 6.3 Valores de `credType` por generación (`found`)

| `credType` | bundle `cl18` (6 valores) | Bundle de nivel superior (15 valores) |
|---|---|---|
| `setMpin` | sí | sí |
| `changeMpin` | no | sí |
| `pay` | sí | sí |
| `collect` | sí | sí |
| `reqBalChk` | sí | sí |
| `reqBalEnq` | sí | sí |
| `mandate` | no | sí |
| `binding` | sí | sí |
| `kyc` | no | sí |
| `setTpin` | no | sí |
| `changeTpin` | no | sí |
| `logs` | no | sí |
| `clsync` | no | sí |
| `walletsync` | no | sí |
| `mandateUpiLite` | no | sí |

Reglas de combinación de `l25`/`l26` (texto del mensaje `found`): `pay` o `collect` deben ir acompañados de `reqBalChk`; `credType` y `TransactionId` son arrays de igual longitud con ids de transacción distintos (`l27`–`l29`). El código que lo aplica no se trazó. Los valores nuevos se corresponden con funciones documentadas en otro lugar: `mandate` (mandatos UPI), `setTpin`/`changeTpin`/`mandateUpiLite` (UPI Lite, ver `WA_PAYMENTS.md` sección 4), `walletsync` y el campo de plantilla eRupee (rail CBDC, tipo de servicio `ERUPEE`, sección 7.2). El mapeo de `credType` a operaciones GraphQL concretas no está establecido (`unknown`).

---

## 7. Bloques de credencial y challenge tal como se encontraron

### 7.1 Bundle de entrada a `GetCredential` (`found`, mismas claves en ambas generaciones)

| Clave del bundle | Contenido |
|---|---|
| `keyCode` | código de clave NPCI (error `l06`/`l07` si falta o no se puede parsear) |
| `keyXmlPayload` | payload XML de clave pública NPCI (`l08`/`l09`) |
| `controls` | JSON de control de credenciales (`l10`; combinaciones comprobadas, `L32`/`L40`) |
| `configuration` | configuración de UI/comportamiento (`l11`) |
| `salt` | JSON de campos de pago de la sección 4 (`l12`/`l13`/`l18`/`l19`) |
| `payInfo` | campos de visualización para las cadenas `payinfo.*.label` (`l14`) |
| `trust` | token de confianza (`l17`/`l20`) |
| `languagePref` | locale (también la pref `org.npci.upi.language.pref`; `l15`) |

Los roles de `keyCode`/`keyXmlPayload`/`trust` siguen el vocabulario NPCI y el texto de error; los payloads no se inspeccionaron (`inferred`).

### 7.2 Prefijos de cadenas de challenge/credencial en `o000000O` (2.27.2.2, literales `found`)

| Prefijo literal | Literal de servicio/modo cercano | Significado (`inferred`) |
|---|---|---|
| `2.3-v1.8\|` | `initial`, `rotate`, `DS`, `BIOAUTH` | challenge/credencial estándar de la CL UPI, etiqueta de protocolo |
| `2.3.lite-v1.8\|` | `Lite`, `NPCI-LITE` | variante UPI Lite |
| `2.4.token-v1.9_v1\|` | `JweToken`, `Token` | variante de token (nomenclatura CL 1.9) |
| (sin literal de prefijo) | `NPCI-ERUPEE` | tipo de servicio eRupee, tipos `CLServices` `UPI`/`ERUPEE` según `WA_PAYMENTS.md` sección 6.4 |

`o000000O` también contiene los nombres de campo JSON `txnId` y `credential` y la regex `\{([^}]*)\}`. La generación legacy lleva la etiqueta simple `2.3-v1.8|` (`X.UbX.getChallenge`, `X.VMx`, ver `WA_PAYMENTS.md` sección 6.4). Los pasos de cifrado/firma detrás de cada prefijo no se vuelven a trazar aquí (criptografía de vinculación de dispositivo: `WA_PAYMENTS.md` sección 6.2).

### 7.3 JSON por credencial y de clave de dispositivo (`GetCredential`, literales `found`)

Plantilla de cadena del bloque de clave de dispositivo (ensamblada a partir de literales en `GetCredential.OooO00o(String,String,String)`, resultado convertido por un helper base64 `X.ClE.A1B`):

```json
{ "version": "1.0", "credType": "<credType>", "ki": "<ki>", "owner": "DEVICE-OS", "keyValue": "<key>", "keyType": "ECwithSPEC256r1", "timestamp": "<ts>" }
```

| Campo | Valor | Tier |
|---|---|---|
| `version` | `"1.0"` | `found` |
| `owner` | `"DEVICE-OS"` | `found` |
| `keyType` | `"ECwithSPEC256r1"` (una clave EC P-256, no la clave RSA-2048 de vinculación de dispositivo de `WA_PAYMENTS.md` 6.2) | literal `found`; qué clave contiene `keyValue` es `inferred` (clave pública, base64) |
| `ki`, `timestamp` | strings del llamador | slots `found`, semántica `inferred` |

Un segundo literal `{ "version": "1.0", "credType": "` aparece ~1000 líneas más adelante en la misma clase (ensamblado de credencial con los campos de salt de la sección 4); no se leyó hasta el final (forma completa `unknown`).

Otros literales en la misma activity (`found`): campos de entrada de control `type`, `subtype`, `dLength`; valores de `subtype` `MPIN` (con `setMpin`) y `NMPIN` (con `changeMpin`) aparecen junto a las cadenas de cred-type (asociación `inferred`); `OTP`, `TRIGGER_OTP`, `SMS`; claves de configuración de reenvío de OTP `resendIssuerOTPFeature`, `issuerResendOTPLimit`, `resendAadhaarOTPFeature`, `aadhaarResendOTPLimit`; `mandateSubType`; `CredAllowed` (puesto en el JSON de controls en `o0000O00`).

---

## 8. Reglas de lectura automática de OTP de NPCI

### 8.1 Dos archivos, un esquema (`found`)

Esquema por regla: `sender` (array de regex), `message` (regex/subcadena disparadora), `otp` (regex). Cada regla en ambos archivos tiene `sender: ["[a-zA-Z]+"]` y `otp: "\\d{6}"`; solo difiere `message`. No aparecen números de teléfono, nombres de bancos ni códigos cortos en ninguno de los dos archivos.

| # | Disparador `message` | `cl18/` (490 B, 5 reglas) | Nivel superior (636 B, 7 reglas) | Orden en nivel superior |
|---|---|---|---|---|
| 1 | `.*OTP for Aadhaar.*` | sí (posición 5) | sí | 1 |
| 2 | `is your OTP` | sí (1) | sí | 2 |
| 3 | `OTP is` | sí (2) | sí | 3 |
| 4 | `OTP for UPI` | no | sí (nueva en 2.26.49.6) | 4 |
| 5 | `UPI PIN` | no | sí (nueva en 2.26.49.6) | 5 |
| 6 | `one time password is` | sí (3) | sí | 6 |
| 7 | `is your one time password` | sí (4) | sí | 7 |

El archivo de 2.26.34.4 (5 reglas) es igual a la copia `cl18` (`found`, research archive). El asset no cambió entre 2.26.49.6 → 2.27.2.2. Las reglas 1 y 4–5 son las únicas con forma de regex explícita (comodines `.*` en la regla 1); las demás son subcadenas literales que también se parsean como regex.

### 8.2 Consumidores (`found`)

| Aspecto | Legacy `com.whatsapp.npci.cl18.org.npci.upi.security.pinactivitycomponent.u` (+ `s`) | Nuevo `org.npci.upi.security.pinactivitycomponent.o000O0O0` |
|---|---|---|
| Ruta del asset | `"cl18/npci/"` + `"npci_otp_rules.json"` | `"npci_otp_rules.json"` pasado a `o0000Ooo.OooO00o(String, Context)`, que antepone `"npci/"` y llama a `AssetManager.open` |
| Claves de regla leídas | `sender`, `message`, `otp`, `\d{` | solo `sender`, `message` (sin literal `"otp"` en la clase) |
| Extracción de OTP | regex `otp` de la regla (`\d{6}`); una longitud `i` suministrada por el llamador construye `\d{` + `i` + `}` en su lugar (cierre del builder inferido de la lectura de 2.26.34.4) | `\b(\d{4}\|\d{6}\|\d{8}\|\d{10}\|\d{12})\b` codificado en el código, `Pattern.compile`, `Matcher.find()`, `group(0)` |
| Coincidencia de remitente/mensaje | `Pattern.compile(regex, 2)` (`CASE_INSENSITIVE`), `find()` | igual, vía `X.UZI.A1T(regex, input)` |
| Clasificación | el cuerpo contiene `Aadhaar`/`AADHAAR` → pref `otp_type_aadhaar`, si no `otp_type_bank` | mismas claves; también referenciadas en `GetCredential`, `o000OO00$OooO0OO` y el legacy `s` |

Consecuencia de comportamiento (`found`): en el nuevo consumidor el archivo de reglas solo decide **si** un SMS coincide; la flexibilidad en el número de dígitos (4/6/8/10/12) viene del código, por lo que el `\d{6}` de los archivos es dato muerto ahí. La nota anterior de 2.26.49.6 escribió el separador de la alternancia como `/`; el literal de 2.27.2.2 usa `|` (error de transcripción en la nota antigua, no un cambio de build).

Las reglas son puramente una comodidad de lectura automática: el OTP lo emite el banco/NPCI, solo se extrae en el cliente y se cachea en SharedPreferences para la UI de PIN/registro. Nada aquí genera ni valida un OTP (`found` para la ruta de extracción; la validación en el servidor del banco es `inferred`).

### 8.3 Manifest y condicionamiento

| Elemento | Estado | Tier |
|---|---|---|
| `android.permission.RECEIVE_SMS` | declarado (línea 156 del manifest) | `found` |
| `android.permission.READ_SMS` | ausente | `found` |
| Si `RECEIVE_SMS` alimenta el flujo NPCI, o el OTP llega por otro mecanismo (p. ej. una API de consentimiento de usuario) | no trazado | `unknown` |
| Qué bundle (nivel superior o `cl18`) se selecciona en runtime | no trazado | `unknown` |

`GetCredential` también contiene la ruta de resultado OTP equivalente a `AQR`: literales de `execute` AIDL `TRIGGERED_OTP_RESPONSE` / `TRIGGERED_AADHAAR_OTP_RESPONSE` (binder cl18, mapeo `inferred` en `WA_PAYMENTS.md` sección 6.4).

---

## 9. Evolución

| Elemento | 2.26.34.4 (investigación research archive) | 2.26.49.6 (recomprobación research archive) | 2.27.2.2 (esta comprobación) |
|---|---|---|---|
| Claves de `version.properties` | 10 | 14 (claves 11–14 nuevas) | 14, sin cambios |
| Valores de `credType` en `l30` | 6 | 15 | 15 (sin cambios); `cl18` mantiene 6 |
| Directorio `cl18/` | ausente (assets en nivel superior) | presente, copias legacy | presente, `cl18/version.properties` 624 B |
| Reglas OTP | 5 | 7 | 7 |
| Consumidor OTP | `C0315u` (`smali_classes10`) | `o000O0O0` (`smali_classes11`) + legacy `u` | `o000O0O0` en `smali_classes15`; legacy `u`/`s` en `com.whatsapp.npci.cl18` repartidos en `smali_classes6/10/13/14/15` |
| Loader de properties | no localizado | `OooOOOO` (`smali_classes11`) | `OooOOOO` en `smali_classes15`; la lógica de locale y el prefijo `cl-messages_` están en `OooOOOO`, la apertura de `cl-messages_en_us.properties` es una constante fija en `OooOo00`, tipado por excepción |
| Atestación de hardware (`setAttestationChallenge`) en la nueva generación | n/a | n/a | presente (`WA_PAYMENTS.md` sección 6.4) |
| Assets de CL en Business | no comprobado | no comprobado | solo `version_cl_1.5.properties` |

El split de dex donde está una clase cambia por build; los ids de clase no son estables. Re-resolver por strings (`validation.properties`, `npci_otp_rules.json`, `2.3-v1.8|`, `otp_type_aadhaar`) al pasar a un build nuevo.

---

## 10. Gotchas y distinciones clave

| Síntoma / confusión | Causa | Solución / nota |
|---|---|---|
| Se asume que el orden de plantilla de `version.properties` es el orden del salt en la red | el constructor de salt `o0000O00` codifica un orden de campos distinto (sección 4) | tratar las plantillas de assets y el constructor por separado; relación `unknown` |
| Suposición de OTP solo de 6 dígitos | el consumidor legacy usa `\d{6}` por defecto, el nuevo acepta 4/6/8/10/12 dígitos | usar la regex del nuevo consumidor para 2.27.2.2 |
| "5 reglas OTP" citadas del tema research archive de 2.26.34.4 | el archivo activo tiene 7 reglas desde 2.26.49.6; el archivo de 5 reglas es la copia `cl18` | citar por generación |
| Se asume que las plantillas `eRupeeWalletAddress`/`purposeCode` están decodificadas por completo | las claves 11/12 solo decodifican como cola; 13/14 son completas | sección 3.3 |
| Tratar el JSON de clave de dispositivo `ECwithSPEC256r1` como la clave RSA de vinculación | rutas de literales distintas; el RSA-2048 `CN=NPCI_CERT` está en los llamadores de `X.UZJ.A0l` | `WA_PAYMENTS.md` sección 6.4 |
| Equiparar el texto de error de la CL con códigos emitidos por NPCI | los códigos `L` son strings dentro de la biblioteca; ningún código cruza la frontera AIDL más allá de booleanos (`WA_PAYMENTS.md` sección 12.4) | mensaje del lado WhatsApp a partir del booleano |
| Locale de `cl-messages` | el loader prueba `cl-messages_` + `Locale.getLanguage()`, con fallback `en_US`; solo se incluye `en_us` (`found`) | otros locales `unknown` |

---

## 11. Notas / límites

- Solo estático: lectura de assets de los árboles apktool del consumer y Business 2.27.2.2, lectura de const-string/flujo de control en smali. Sin decompilación de las clases de la CL más allá de lo citado, sin captura de tráfico, sin ejecución en runtime. Nada aquí es `tested`.
- Reverificado contra 2.27.2.2 en esta pasada: tamaños de assets y conteos de claves, offsets de fragmentos (script), decodificación de claves 11–14, diff del bundle `l` entre generaciones, archivos de reglas OTP, presencia de strings en loader/consumidor, constructor de salt `o0000O00`, prefijos de `o000000O`, literales JSON de `GetCredential`, conjunto de assets de Business.
- No reverificado (tomado del research archive): copias crudas de assets de 2.26.34.4 y los ids de clase y ubicaciones por versión de 2.26.34.4/2.26.49.6; lista de métodos de `CLRemoteService` y la criptografía de vinculación de dispositivo (ver `WA_PAYMENTS.md`); comportamiento de `C0315u` en 2.26.34.4.
- Las cadenas de autoría en la cabecera del asset ("Created By - ...") son comentarios literales del código fuente y no aportan más evidencia.
- No se citan claves, tokens, números de teléfono ni datos de cuenta; los valores de `keyCode`/`keyXmlPayload`/`trust` no se leyeron.

| Desconocido / sin verificar | Por qué |
|---|---|
| Cómo se seleccionan/ordenan en runtime los fragmentos de `version.properties` | consumidor no trazado |
| Relación entre las plantillas de assets y el orden de salt codificado en `o0000O00` | no trazado |
| Qué generación de CL (nivel superior vs `cl18`) enlaza el flujo de pago | no trazado |
| Qué archivo de reglas OTP se lee en runtime | no trazado |
| Si `RECEIVE_SMS` (no `READ_SMS`) alimenta el flujo OTP | no trazado |
| Uso de `L05`, `L18`–`L23`, `L26` y qué provoca `L25`/`L28`/`L29` | solo se buscó en `o0000O00` |
| Forma completa del JSON de credencial más allá del bloque de clave de dispositivo | segundo literal `credType` no leído hasta el final |
| Plantilla base64 completa de las claves 11/12 (cabeza no decodificada) | solo decodifica un corte de la cola |
| Mapeo `credType` a operación GraphQL | sin mapeo evidenciado |
| Estado de assets de CL en Business 2.26.49.6 | no se comprobó ningún árbol Business 2.26.49.6 |
| Si el alcance UPI es explícito | no hay literal "UPI" en los properties; el alcance se apoya en el vocabulario (`inferred`) |
