<!-- src-sha1: fa2d985bfc158445597322c2a44286475f2fcaab -->
# WhatsApp Code Transparency — Full RE Report
**Versión:** 2.27.2.2 | **Fecha:** 2026-12-31
**Alcance:** JWT de code-transparency del APK (`fb_code_transparency_signed.jwt`, `code_transparency_signed.jwt`): formato, certificado de firma, contenido del manifiesto por versión, verificación local, uso en la app; y el verificador nativo de artifact-transparency `libtransparency.so`, sin relación con lo anterior (perfiles Ed25519, estructura protobuf, códigos de resultado)

---

## 1. Resumen

«Transparency» designa dos mecanismos **no relacionados** en el APK de WhatsApp para Android. No se deben mezclar.

| | Bundle code transparency | Native artifact transparency |
|---|---|---|
| Qué es | Dos archivos JWT firmados que listan resúmenes SHA-256 del código distribuido | `libtransparency.so`, un verificador Ed25519 por JNI para registros de artefactos firmados por el servidor |
| Archivos | `assets/fb_code_transparency_signed.jwt`, `META-INF/code_transparency_signed.jwt` | `libtransparency.so` (1 export), clase Java `com.whatsapp.infra.transparency.TransparencyVerifier` |
| Cubre | El código propio del APK: `classes*.dex`, `lib/**/*.so`, algunos descriptores de `assets/`, `AndroidManifest.xml` | Artefactos descargados/producidos: registro de modelos ML en el dispositivo (detección de estafas), trabajos de federated analytics |
| Firmante | Certificado RSA autofirmado de Meta incrustado en cada JWT (`x5c`) | Claves Ed25519 de Meta incrustadas en el `.so` (4 claves públicas) |
| Verificado por | No por la app (no se halló ninguna referencia, sección 6); sí por un tercero que posea el JWT y el APK | La propia app, en tiempo de ejecución, por artefacto |
| Nivel del vínculo entre ambos | no se halló ninguno en el código (`inferred` por ausencia) | |

El documento del research archive `Etc/code-transparency.md` describe solo el lado JWT y llama a `libtransparency.so` un complemento; el código no muestra ningún flujo de datos entre ambos (`inferred`, sección 8).

Evidencia: estructura de los JWT `found` (cabecera/payload/certificado decodificados, más recálculo de hashes en 2.27.2.2); propósito de plataforma del esquema `inferred` (conocimiento general de Android App Bundle, no indicado en los archivos); hechos ELF y decompilación de `libtransparency.so` `found`; nada `tested` en un servidor o dispositivo reales. Reportes relacionados: `WA_NATIVE_LIBS.md` (catálogo de bibliotecas), `WA_CENSORSHIP_CIRCUMVENTION.md` (puente de proxy `libgojni.so`), `WA_CLIENT_INTEGRITY.md`, `WA_CLIENT_MOD_DETECTION.md`, `WA_DEV_BETA_FEATURES.md` (nombres de políticas de depuración).

---

## 2. Bundle code transparency: archivos y formato

### 2.1 Archivos

| Archivo | Ruta en el APK | Tamaño 2.26.34.4 | Tamaño 2.27.2.2 consumer | Tamaño 2.27.2.2 Business |
|---|---|---|---|---|
| `fb_code_transparency_signed.jwt` | `assets/` | 19,690 B | 28,286 B | 9,722 B |
| `code_transparency_signed.jwt` | `META-INF/` | 9,462 B | 21,658 B | 10,298 B |

Ambos existen en consumer y Business en las mismas dos rutas (`found`, 2.26.33.74 Business, 2.26.49.5 y 2.27.2.2 Business). Los tamaños de la columna 2.26.34.4 corresponden al build consumer.

### 2.2 Envoltorio

| Elemento | Valor | Nivel |
|---|---|---|
| Formato | Serialización compacta JWS, `header.payload.signature`, base64url | `found` |
| Cabecera | `{"typ":"jwt","alg":"RS256","x5c":[<1 entry>]}` | `found` |
| Longitud de la firma | 512 bytes (tamaño de módulo RSA-4096, `inferred` por la longitud; ambos archivos, 2.27.2.2 consumer) | `found` (longitud), `inferred` (tamaño de clave) |
| `x5c` | exactamente un certificado DER, base64 (estándar, no base64url) | `found` |
| Verificación de la firma | no realizada ni en el research archive ni aquí | `unknown` |

### 2.3 Certificado de firma (`x5c[0]`)

Los bytes DER son idénticos byte a byte en ambos archivos y entre consumer y Business, verificado con `openssl x509` en las cuatro extracciones en 2.26.34.4 y de nuevo en 2.26.49.6 / 2.27.2.2 (`found`). La clave no ha rotado desde 2.26.34.4.

| Campo | Valor |
|---|---|
| Subject = Issuer (autofirmado) | `C=US, ST=California, L=Menlo Park, O=Meta Platforms Inc., OU=Meta Mobile, CN=Meta Platforms Inc.` |
| notBefore | 2026-08-18 19:47:11 GMT |
| notAfter | 2028-08-17 19:47:11 GMT |
| Serial | `3171FA94189FD3FD6924A48D160607F559CBA4F4` |
| Huella SHA-256 | `00:47:44:57:14:90:C7:08:69:EC:18:05:1A:E7:15:D0:C5:81:B8:E1:62:DC:16:58:B4:89:01:6C:A1:25:79:76` |

Una ventana de 2 años que empieza el 2026-08-18 sugiere una clave emitida recientemente (`inferred`); si sustituyó a un certificado anterior es `unknown` (no se compararon snapshots antiguos del APK). El certificado es autofirmado, por lo que no es un ancla de confianza por sí mismo: un verificador necesita la huella por un canal independiente.

### 2.4 Esquema previsto (`inferred`)

El bundletool de Google puede emitir un JWT de code-transparency firmado al construir el bundle. La clave propia del desarrollador (distinta de la clave de subida/distribución de Play) firma un manifiesto de cada archivo DEX y de biblioteca nativa con su SHA-256. Quien posea el JWT y un APK/split entregado puede recalcular los hashes y detectar una refirma o una modificación del código introducida por el distribuidor. Las herramientas estándar lo limitan a `classes*.dex` y `lib/**/*.so`. Este propósito no se indica en los propios archivos.

---

## 3. Esquemas del manifiesto

Los dos archivos son estructuralmente distintos, no copias (`found`).

| | `assets/fb_code_transparency_signed.jwt` | `META-INF/code_transparency_signed.jwt` |
|---|---|---|
| Raíz del payload | `{"versions":[{"version":4,"codeTransparencyRelatedFile":[...]}]}` | `{"codeRelatedFile":[...]}` |
| Envoltorio de versión | sí, `version: 4` | ninguno |
| Clave del digest | `digest` | `sha256` |
| Clave de la ruta | `apkPath` (relativa al APK, plana) | `path` (relativa al bundle, con prefijo de módulo) + `apkPath` solo para libs nativas |
| Clave `type` | solo en la entrada del manifiesto (`ANDROID_MANIFEST_V2`); las demás entradas sin tipo | en cada entrada: `NATIVE_LIBRARY` o `DEX` |
| Entrada `AndroidManifest.xml` | sí | no |
| Alcance | `lib/`, `assets/` (descriptores de módulos), `classes*.dex` (desde 2.26.49.6), manifiesto | `classes*.dex`, libs nativas de todos los módulos |
| Más cercano al bundletool estándar | no; el prefijo `fb_` sugiere un superconjunto de Meta (`inferred`) | sí |

Formas de las entradas:

| Esquema | Entrada | Claves |
|---|---|---|
| `fb_` | manifiesto | `apkPath`, `digest`, `type: "ANDROID_MANIFEST_V2"`, `manifestAndResources: {}` |
| `fb_` | lib / asset / dex | `apkPath`, `digest` |
| META-INF | `NATIVE_LIBRARY` | `type`, `path`, `apkPath`, `sha256` |
| META-INF | `DEX` | `type`, `path`, `sha256` (sin `apkPath`) |

Los digests son 64 caracteres hex (SHA-256) en ambos. Para las bibliotecas presentes en los dos archivos los digests son iguales (`found`: `libunwindstack_binary.so`, `libsuperpack.so`, otras).

### 3.1 Atribución de módulo en el campo `path` de META-INF

| Prefijo de módulo | Significado | Nivel |
|---|---|---|
| `base/` | módulo base (`base/dex/classesN.dex`, `base/lib/<abi>/...`) | `found` |
| `proxyservice/` | módulo dynamic-feature/asset que contiene `libgojni.so` (4 ABIs) | `found` |
| `npu_sr_qnn`, `npu_sr_qnn_v68`, `_v69`, `_v73`, `_v75`, `_v79`, `_v81` | módulos de assets Qualcomm QNN HTP, solo consumer | `found` |

El JWT `fb_` lista los descriptores de módulo `assets/app_modules/contents/proxyservice.json` y `proxyservice.config.{x86_64,x86,armeabi_v7a,arm64_v8a}.json` con sus digests (`found`, idénticos en consumer y Business en 2.27.2.2).

---

## 4. Contenido por versión

### 4.1 Número de entradas

| Versión | App | Entradas `fb_` | Entradas META-INF | Nivel |
|---|---|---|---|---|
| 2.26.34.4 | consumer | 94 (1 manifiesto + 93 lib/assets) | 28 (16 `NATIVE_LIBRARY` + 12 `DEX`) | `found` |
| 2.26.33.74 | Business | 27 | 24 | `found` |
| 2.26.49.6 | consumer | 137 | 71 (55 + 16) | `found` |
| 2.26.49.5 | Business | 38 | 33 | `found` |
| 2.27.2.2 | consumer | 137 | 71 (55 `NATIVE_LIBRARY` + 16 `DEX`) | `found` |
| 2.27.2.2 | Business | 38 | 33 (16 + 17) | `found` |

Los conteos en 2.27.2.2 son iguales a 2.26.49.6; el crecimiento de 2.26.34.4 a 2.26.49.6 vino de una cobertura nueva, no de un cambio de esquema.

### 4.2 Desglose de 2.27.2.2

| JWT | App | Composición | Nivel |
|---|---|---|---|
| `fb_` | consumer | 1 `ANDROID_MANIFEST_V2` + 104 bajo `assets/` + 16 bajo `lib/` + 16 `classes*.dex` | `found` |
| `fb_` | Business | 1 manifiesto + 8 `assets/` + 12 `lib/` + 17 dex | `found` |
| META-INF | consumer | `base` 32, `proxyservice` 4, 7 módulos QNN x 5 = 35 (total 71) | `found` |
| META-INF | Business | `base` 29, `proxyservice` 4 (total 33; 16 nativas = `libgojni`, `libs`, `libsuperpack`, `libunwindstack_binary` x 4 ABIs) | `found` |

Módulos QNN (7 x 5 archivos, solo en META-INF de consumer, sin ruta `npu_sr_qnn` en los JWT de Business): `libQnnHtp.so`, `libQnnSystem.so`, `libQnnHtpV<nn>Skel.so`, `libQnnHtpV<nn>Stub.so`, `libqnn_htp_<variant>_abi_placeholder.so` (`found`).

### 4.3 Digests de bibliotecas por versión (SHA-256, truncados)

| Biblioteca | ABI | 2.26.34.4 | 2.26.49.6 | 2.27.2.2 |
|---|---|---|---|---|
| `libgojni.so` (`proxyservice`) | arm64-v8a | `aa8dc6d4...` | `75ddf6b2...` | `75ddf6b2...` (consumer = Business) |
| `libgojni.so` | x86_64 / x86 / armeabi-v7a | no registrado | no registrado | `ab043589...` / `8349b0d1...` / `4257d08f...` |
| `libsuperpack.so` | x86_64 | `481c4ce7...` | no registrado | `481c4ce7...` |
| `libsuperpack.so` | arm64-v8a | no registrado | no registrado | `fe24d809...` |
| `libunwindstack_binary.so` | x86_64 | `20a153c3...` | no registrado | `42a71d55...` |
| `libunwindstack_binary.so` | arm64-v8a | no registrado | no registrado | `4ee16d0c...` |
| `libs.so` (contenedor superpack) | arm64-v8a | no listada | listada (consumer) | `3fc61f23...` (consumer) |
| `libs.so` | x86_64 | no listada | listada | `ddae7a6b...` (consumer), `578de9b3...` (Business) |
| `libs.so` | arm64-v8a, Business | no listada | no listada en Business | `a09991fb...` |
| descriptor `proxyservice.json` | n/a | no registrado | no registrado | `81cf1770...` |

Todos los valores `found`. El digest arm64 de `libgojni.so` en 2.26.34.4 difiere del de 2.26.49.6, por lo que el binario del proxy cambió entre medias; no cambió de 2.26.49.6 a 2.27.2.2. `libsuperpack.so` x86_64 no ha cambiado desde 2.26.34.4; `libunwindstack_binary.so` se recompiló en algún momento posterior a 2.26.34.4 (punto del cambio `unknown`, 2.26.49.6 no se comparó para esta lib).

La nota anterior del research archive «Business no incluye `libs.so`» era cierta para el texto de la comparación de 2.26.49.6 pero es **errónea en 2.27.2.2**: Business lista `base/lib/<abi>/libs.so` para las 4 ABIs en su JWT de META-INF, con hashes distintos de los del consumer. Business no lista `libSecureComponent.so`. `libs.so` no aparece en el JWT `fb_` de Business (`found`). Si Business 2.26.49.5 listaba `libs.so` no se volvió a comprobar (`unknown`).

### 4.4 Sin `libproxyservice.so`

Ningún JWT contiene una entrada `libproxyservice*` en ninguna versión comprobada (`found`). El único objeto nativo atribuido al módulo `proxyservice` es `libgojni.so`; el módulo aparece en el JWT `fb_` solo como JSON descriptor. Véase `WA_CENSORSHIP_CIRCUMVENTION.md` para el papel del puente de proxy; si `libproxyservice.so` mencionada allí es un artefacto antiguo o renombrado es `unknown`.

---

## 5. Verificación local

### 5.1 Recálculo de hashes (2.27.2.2, `found`)

Método: decodificar el payload del JWT, volver a calcular el hash de los archivos listados desde `base.apk` y `split_config.arm64_v8a.apk`, comparar.

| Comprobación | Consumer | Business | Resultado |
|---|---|---|---|
| entradas `fb_` vs `base.apk` | 120 de 121 coinciden (104 assets + 16 dex) | 25 de 26 coinciden (8 assets + 17 dex, según el recuento del research archive) | todas coinciden salvo la entrada del manifiesto |
| Número de DEX | `classes.dex` + `classes2..16.dex` = 16 | 17 | igual a las entradas DEX de ambos JWT |
| libs del split arm64-v8a | `libsuperpack.so`, `libunwindstack_binary.so`, `libs.so` coinciden con el JWT de META-INF | no repetido | `libgojni.so` no está en el split local, hash no re-comprobado |

`AndroidManifest.xml` no coincide: el digest corresponde a la forma de bundle `ANDROID_MANIFEST_V2`, que no puede recalcularse a partir del manifiesto binario instalado. Si verifica contra el manifiesto del bundle es `unknown`.

### 5.2 Pasos de verificación (observación propia, no procede de los archivos)

| Paso | Acción |
|---|---|
| 1 | Dividir el JWT por `.`; decodificar base64url cabecera y payload (re-rellenar el padding) |
| 2 | Decodificar en base64 `x5c[0]`, ejecutar `openssl x509 -inform DER -noout -subject -issuer -dates -serial -fingerprint -sha256`, comparar con la sección 2.3 |
| 3 | Verificar la firma RS256 con la clave pública del certificado (no realizado en este proyecto) |
| 4 | Para cada ruta listada, calcular el SHA-256 del archivo en el APK/split y compararlo con `digest` / `sha256` |
| 5 | Considerar válida una decisión de confianza solo si la huella procede de una fuente independiente |

Uso: línea base de integridad de que un árbol de decompilación local es igual a lo que firmó el build de Meta; diff barato entre versiones (comparar digests, sin decompilar).

### 5.3 Relación con la firma v1 del APK

`META-INF/MANIFEST.MF` del APK consumer 2.27.2.2 lista ambos archivos JWT con sus propias entradas SHA-256 (`found`: `META-INF/code_transparency_signed.jwt` y `assets/fb_code_transparency_signed.jwt`). Es decir, los propios archivos JWT están cubiertos por la firma normal del APK, aparte de los digests que contienen.

---

## 6. Qué hace la app con los JWT

| Pregunta | Respuesta | Nivel |
|---|---|---|
| ¿Algún smali referencia alguno de los nombres de archivo (`code_transparency`, `fb_code_transparency`)? | Ninguna coincidencia en ningún árbol `smali*` de consumer 2.27.2.2 (solo `original/META-INF/MANIFEST.MF` y `BNDLTOOL.SF` contienen el nombre) | `found` |
| ¿La app los analiza o verifica en tiempo de ejecución? | no se halló consumidor en la app; no se excluye acceso nativo o por reflexión | `inferred` (negativo por ausencia) |
| ¿Quién los consume? | Un verificador externo que posea el JWT y un APK/split (sección 2.4) | `inferred` |
| Presencia de `BNDLTOOL.SF` | `original/META-INF/BNDLTOOL.SF` es el archivo de firma producido por bundletool, coherente con el pipeline de construcción del bundle | `found` (archivo), `inferred` (significado) |

---

## 7. Native artifact transparency: `libtransparency.so`

### 7.1 Hechos ELF

| Elemento | 2.26.49.6 | 2.27.2.2 | Nivel |
|---|---|---|---|
| Tamaño | 49,720 B | 50,424 B (+704) | `found` |
| sha256 | `c0246271...f6ae` | `716c1410...45f7` | `found` |
| build-id | `4466f12f1a8761cba32b8f8ad32ac13ae2702cea` | `32f4553400046a574e7a3cd255db1a79c864112a` | `found` |
| Export | 1: `Java_com_whatsapp_infra_transparency_TransparencyVerifier_nativeVerifyTransparentArtifact` | igual, offset 0x4b88 (antes 0x4afc) | `found` |
| NEEDED | `libsodium.so`, `liblog.so`, `libc++_shared.so`, `libc.so` | idéntico | `found` |
| Import criptográfico | solo `crypto_sign_open` (libsodium) | idéntico | `found` |
| Imports | 76 (36.1: 75; +`__register_atfork`, `stderr` sustituye a `__sF`) | idéntico a 49.6 | `found` |
| Tamaño 2.26.36.1 | 59,960 B | n/a | `found` |

Veredicto 2.27.2.2 (`found`): solo recompilación. Misma lógica, datos, claves, perfiles, namespaces y antigüedad máxima. Las diferencias son de toolchain: nueva sección `.note.gnu.property`, nuevo build-id, offsets desplazados unos 0x8c, algunos helpers C++ externalizados (4 funciones diminutas añadidas, propósito `inferred`). Las 13 ranuras de la vtable de `SignatureResponse` listadas como «eliminadas» en el diff de funciones son un artefacto del volcado masivo de Ghidra, no código eliminado (el código coincide palabra por palabra en direcciones desplazadas).

### 7.2 Lado Java

| Elemento | Valor | Nivel |
|---|---|---|
| Clase | `com.whatsapp.infra.transparency.TransparencyVerifier`, carga `System.loadLibrary("transparency")` | `found` |
| Firma nativa | `nativeVerifyTransparentArtifact([B proof, [B expectedDigest, String policyName)I` | `found` |
| Wrapper | `A00(policyName, proof, expectedDigest)`; protege contra "Proof bytes are empty", "Expected digest is empty", "Policy name is empty"; `0` = OK, cualquier otro `n` se convierte en "Transparency verification failed with native error code n" | `found` (smali 2.26.49.6) |
| Llamadores 2.26.49.6 | `X/1hO` (comprobación del ledger de modelos ODML, política `odml_prod`, SHA-256 del contenido firmado pasado como digest), `X/WrO`, `X/Xsh` (referencia reflexiva `verify([B[BLjava/lang/String;)`), `FaReportingOrchestrator` (`fa_job_prod`) | `found` |
| Llamadores 2.27.2.2 | `smali/X/1gh`, `X/Rid`, `X/Qnl`, `FaReportingOrchestrator` (`fa_job_prod`); `TransparencyVerifier` en `smali_classes13` | `found` |
| Strings vistos cerca de la comprobación del modelo | `LEDGER_VERIFICATION_FAILED`, "Failed to build SignatureResponse for model " | `found` |

Los ids ofuscados de los llamadores rotan por build; los conjuntos de 49.6 y 2.27.2.2 difieren y ninguno es el vigente para builds posteriores.

### 7.3 Estructura protobuf (paquete `facebook.bt`, protobuf-lite 3.20.3)

| Mensaje | Campo | Número | Tipo | Uso |
|---|---|---|---|---|
| `Epoch` | `inner` | **1** | uint64 | contador de epoch |
| `SignatureMessage` | `version` | **1** | uint32 | versión del registro |
| | `namespace` | **2** | string | namespace del artefacto, comprobado contra la lista de permitidos del perfil |
| | `timestamp` | **3** | uint64 | milisegundos |
| | `epoch` | **4** | `Epoch` | |
| | `digest` | **5** | bytes | SHA-256 del contenido del artefacto (hash calculado por el llamador Java) |
| `SignatureResponse` | `message` | **1** | `SignatureMessage` | |
| | `signature` | **2** | bytes | firma Ed25519 separada, 64 B |
| | `key_id` | **3** | uint32 | opcional; selecciona la clave de verificación |
| | `serialized_message` | **4** | bytes | opcional; los bytes exactos firmados |

`found`: números de campo leídos de las etiquetas del serializador (`0x08/0x12/0x18/0x22/0x2a` para `SignatureMessage`, `0x0a/0x12/0x18/0x22` para `SignatureResponse`), sin cambios en 2.27.2.2. La misma estructura aparece también como descriptores protobuf-c en `libohai.so` (véase `WA_NATIVE_LIBS.md`).

### 7.4 Perfiles de verificación (argumento de nombre de política)

Los cinco llevan `max_age` 0x76a700 s = 7,776,000 s = 90 días (`found`, cinco stores en el export, sin cambios en 2.27.2.2).

| Política | Namespaces permitidos | Conjunto de claves | Uso |
|---|---|---|---|
| `fa_job_prod` | `prod.whatsapp_federated_analytics_jobs` | prod (2 claves) | artefactos de trabajos de federated analytics, `FaReportingOrchestrator` |
| `fa_job_debug` | `test.` y `prod.whatsapp_federated_analytics_jobs` | unión debug (4 claves) | hook de depuración |
| `odml_prod` | `prod.whatsapp_odml_scam_detection`, `prod.whatsapp_odml_scam_detection_groups` | prod (2 claves) | ledger de modelos ML en el dispositivo |
| `odml_staging` | los mismos 4 (`test.` + `prod.` x 2 nombres) | unión debug | staging |
| `odml_debug` | los mismos 4 | unión debug | hook de depuración |

Los namespaces `whatsapp_federated_analytics_jobs` y `whatsapp_odml_scam_detection_groups` aparecen por primera vez en 2.26.49.6; 2.26.36.1 solo tenía `whatsapp_odml_scam_detection` (`found`). El propósito de los artefactos es `inferred` a partir de los nombres. Los nombres de política de depuración también figuran como hooks de prueba en `WA_DEV_BETA_FEATURES.md`; las políticas prod son las que usan los llamadores distribuidos.

### 7.5 Claves incrustadas

| Conjunto | Ids de clave | Dónde | Nivel |
|---|---|---|---|
| solo debug | 177, 206 | `.rodata`, 2.26.49.6 offset 0x29cc, 2 entradas | `found` |
| prod | 212, 187 | `.rodata`, 2.26.49.6 offset 0x2a14, 2 entradas | `found` |

Formato de entrada: id de clave u32 little-endian seguido de una clave pública Ed25519 de 32 bytes. En 2.27.2.2 las cuatro son idénticas byte a byte en los offsets de archivo 10848, 10884, 10920, 10956. Los valores de las claves están en `functions.md` del research archive, sección 3 (claves públicas, no reproducidas aquí). Cada id de clave es igual al último byte de su clave pública (`found` como patrón); que sea por diseño es `inferred`. Qué claves están activas y quién posee las mitades privadas es `unknown`.

### 7.6 Algoritmo (`found`, decompilación de 2.26.49.6, sin cambios en 2.27.2.2)

```
resp = parse SignatureResponse(proof)           -> fail: 1
policy = lookup profile(policyName)             -> unknown/null: 6
digest argument empty                           -> 3
msg = resp.serialized_message if present else serialize(resp.message)
if key_id absent: try every key of the profile
else:             key = profile.keys[key_id]    -> miss: "Invalid key id"
verify: crypto_sign_open(sig(64) || msg, pk)    -> fail: "Invalid signature"
if serialized_message present:
    reparse it, require equal to resp.message in order:
    version, namespace, timestamp, epoch, digest
    -> "<Field>s are different", logged to std::cout as "Failed match: ..."
any failure above                               -> 2
resp.message.digest != digest argument          -> 3
resp.message.namespace not in profile.ns        -> 4
ts = timestamp/1000; ts < now && now - ts > max_age -> 5
else                                            -> 0
```

| Código | Significado | Nivel |
|---|---|---|
| 0 | todas las comprobaciones superadas | `found` |
| 1 | proof vacío o falló el análisis de `SignatureResponse` | `found` |
| 2 | fallo de firma o de igualdad de campos | `found` |
| 3 | digest vacío o distinto del digest esperado | `found` |
| 4 | namespace no permitido por el perfil | `found` |
| 5 | más antiguo de 90 días | `found` |
| 6 | política nula, desconocida o falló la obtención del string por JNI | `found` |

Detalles: la firma separada se concatena delante del mensaje para alimentar el `crypto_sign_open` «attached» de libsodium (helper `FUN_00105e14`, nombre asignado en el research archive, no un símbolo original). Un timestamp en el futuro nunca se informa como expirado (la comprobación de antigüedad está protegida por `ts < now`). La biblioteca no contiene lógica de Merkle, prueba de inclusión, checkpoint, witness ni cofirma: solo Ed25519 + igualdad de campos + namespace + antigüedad (`found` como decompilación; el negativo es `inferred` por ausencia). Esas comprobaciones, si existen, residen en otro lugar (el research archive las sitúa en `libohai.so`).

---

## 8. Distinciones clave

| No confundir | Motivo |
|---|---|
| JWT de bundle code-transparency vs `libtransparency.so` | distinto firmante (certificado RSA autofirmado vs 4 claves Ed25519 incrustadas), distinto objeto (archivos de código del APK vs artefactos en ejecución), distinto verificador (externo vs en la app). No se halló código ni datos compartidos. |
| `fb_code_transparency_signed.jwt` vs `code_transparency_signed.jwt` | distinto esquema, nombre de la clave de digest y alcance; solapan solo en los digests de libs nativas |
| Coincidencia del `digest` del JWT vs validez de la firma | una coincidencia de digest indica que el archivo es igual a los bytes listados; no prueba nada salvo que se comprueben la firma y la huella del certificado (no hecho aquí) |
| Nombres de política de depuración vs producción | `fa_job_debug`, `odml_debug`, `odml_staging` aceptan namespaces `test.*` y la unión de 4 claves; los llamadores distribuidos usan `fa_job_prod` / `odml_prod` |
| Key transparency (claves de cuenta) vs code/binary transparency | `WA_NATIVE_LIBS.md` lista un verificador de key-transparency en `libwhatsappmerged.so`; es un subsistema separado de ambos mecanismos de este reporte |

---

## 9. Notas / límites

- Solo análisis estático. Sin tráfico capturado, sin ejecución en dispositivo, sin interacción con servidores reales; nada de lo aquí expuesto es `tested`.
- Los hechos de los JWT proceden de decodificar los archivos incrustados en el APK; las copias en bruto guardadas en el research archive son solo el par de 2.26.34.4. Los números de 2.26.49.6 y 2.27.2.2 proceden de las pasadas de re-verificación del research archive; la comprobación de ausencia en smali, las entradas del manifiesto JAR y la longitud de la firma se volvieron a comprobar directamente en el árbol apktool consumer 2.27.2.2.
- La decompilación de `libtransparency.so` (algoritmo, esquema, claves) se hizo sobre 2.26.49.6; 2.27.2.2 se comparó mediante diff y comprobaciones puntuales, veredicto solo recompilación.
- Los llamadores Java ofuscados (`X/1hO`, `X/WrO`, `X/Xsh`, `X/1gh`, `X/Rid`, `X/Qnl`) son específicos de la versión y cambiarán.

Desconocido / no verificado:

| # | Elemento | Motivo |
|---|---|---|
| 1 | Validez de la firma RS256 de cualquiera de los JWT | la verificación nunca se realizó |
| 2 | Si el formato `fb_` es una extensión de Meta o una variante de Google usada por otros publicadores | no se comparó el APK de ningún otro publicador |
| 3 | Si el digest de `ANDROID_MANIFEST_V2` coincide con el manifiesto del bundle | no puede recalcularse a partir del manifiesto binario instalado |
| 4 | Si Google Play u otra parte consume los JWT | no se halló consumidor en la app; el uso externo no es observable |
| 5 | Si el certificado de firma sustituyó a uno anterior | no se compararon snapshots anteriores |
| 6 | Versión en la que cambió `libunwindstack_binary.so` tras 2.26.34.4 | versiones intermedias no comparadas |
| 7 | Si Business 2.26.49.5 listaba `libs.so` | no re-comprobado |
| 8 | Coincidencia del hash de `libgojni.so` con un split local | no está en el split arm64 local |
| 9 | Cualquier vínculo de flujo de datos entre el esquema JWT y `libtransparency.so` | solo ausencia de evidencia |
| 10 | Cómo construye el servidor `SignatureResponse` y elige `key_id` | no derivable desde el cliente |
| 11 | Si id de clave = último byte de la clave pública es por diseño | solo patrón `inferred` |
| 12 | Cuáles de las cuatro claves Ed25519 incrustadas están activas y quién las posee | no derivable del binario |
| 13 | Si existe alguna comprobación Merkle/witness fuera de `libtransparency.so` | no cubierto en este reporte |
| 14 | Tipos reales de artefacto tras los namespaces `odml_*` / `fa_job_*` | solo nombres (`inferred`) |
| 15 | Comportamiento en ejecución de cualquiera de lo anterior en un dispositivo | nunca ejecutado |
