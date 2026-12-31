<!-- src-sha1: f0b63d32ab5cccc47fd2311290a472d7b8c481f4 -->
# WhatsApp APK Signing and Release Channel — Full RE Report
**Versión:** 2.27.2.2 | **Fecha:** 2026-12-31
**Alcance:** esquemas de firma del APK (v1, v2, v3, v3.1, v4), número de firmantes y linaje de certificados v3 con huellas públicas, source stamp de Google Play, paridad consumer vs Business, split APKs, historial por build, las otras firmas del paquete (JWT de code-transparency, permisos de nivel signature, autocomprobación del cliente), constantes del canal de release del build beta, mecánica de caducidad del build compilada y dirigida por el servidor, rutas de opt-in a beta/testing

---

## 1. Resumen

Se cubren dos cosas distintas, ambas sobre "de dónde viene este build y cuánto vive":

| Tema | Qué es | Sección |
|---|---|---|
| Firma del APK | Firma del paquete Android (v1 JAR + v2 + v3 + v3.1 + source stamp de Google Play). Demuestra que los archivos son los artefactos sin modificar distribuidos por Play con la identidad de firma de WhatsApp | 2-6 |
| Otras firmas en el APK | JWT de code-transparency (otra clave), permisos de nivel `signature`, la autocomprobación del certificado del propio cliente | 7 |
| Canal de release | Constantes de compilación del flavour "Beta" del build 2.27.2.2, etiquetas de telemetría | 8 |
| Caducidad del build | Fecha de caducidad compilada más override forzado por el servidor (Roadblocks) | 9 |
| Rutas de entrega beta | Opt-in de Meta Oxygen, enlace de opt-out de pruebas de Google Play | 10 |

Objetivos: consumer `com.whatsapp` y Business `com.whatsapp.w4b`, ambos `versionName 2.27.2.2`, `versionCode 270200200`, `minSdkVersion 23`, `targetSdkVersion 37`, `android:debuggable="false"` (`found`, `apktool.yml` + manifest de ambos árboles).

Hechos principales (`found`, vueltos a ejecutar con `apksigner` build-tools 36.0.0 sobre el `base.apk` extraído y todos los split APKs de ambas apps para este reporte):

| Hecho | Valor |
|---|---|
| Esquemas verificados | v1, v2, v3, v3.1 = true; v4 = false (sin `.idsig` separado, esperado) |
| Source stamp | verificado, firmado por `CN=Android, OU=Android, O=Google Inc.` |
| Número de firmantes de `apksigner` | 1 (un linaje v3 proof-of-rotation con dos certificados) |
| Firmante actual (SDK 33+) | `CN=WhatsApp LLC`, RSA 4096, SHA-256 `fb920d38…a6c2` |
| Firmante legacy (SDK 24-32 y v1) | `CN=Brian Acton, O=WhatsApp Inc.`, DSA 1024, SHA-256 `3987d043…5d44` |
| Consumer vs Business | Linaje de firmantes idéntico y certificado de source stamp idéntico |
| Caducidad compilada | 2027-02-01 06:05:08 UTC (consumer), 47 días después de la hora de build compilada |
| Etiqueta de canal | `Version 2.27.2.2 (Beta)`, `app_build=beta`, `app_distribution=store` |

Reportes relacionados: [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) (§5 autocomprobación de firma en el cliente, origen de instalación), [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md) (§2.3 ids re-resueltos), [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) (§6 programa beta y caducidad, mismos hechos de caducidad en forma de catálogo de features), [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (`MigrationContentProvider` protegido por firma).

---

## 2. Verificación de los esquemas de firma

### 2.1 Resultado por esquema (2.27.2.2, consumer y Business, base y todos los splits)

| Esquema | Verificado | Notas | Tier |
|---|---|---|---|
| v1 (firma JAR) | true | Archivos de bloque `META-INF/BNDLTOOL.SF` y `BNDLTOOL.DSA` (los nombres de archivo sugieren bundletool como herramienta de firma; `inferred`). El `.SF` lleva `Created-By: 1.0 (Android)` y `X-Android-APK-Signed: 2, 3` | found |
| v2 | true | | found |
| v3 | true | Lleva el linaje de rotación (§3) | found |
| v3.1 | true | Verificado por `apksigner`; la rotación apunta a SDK 33+ (§3.2) | found |
| v4 | false | Sin `.idsig` junto a los archivos extraídos. No evaluado | found |
| SourceStamp | true | §4 | found |
| Número de firmantes | 1 | El linaje cuenta como un firmante | found |

`X-Android-APK-Signed: 2, 3` en el `.SF` de v1 es el atributo de protección contra stripping del lado JAR: un verificador que solo ve v1 puede detectar que se quitaron los bloques v2 y v3 (comportamiento general de Android, `inferred` como propósito; el texto de la cabecera en sí es `found`).

### 2.2 Qué esquema se aplica según la versión de Android

| SDK del dispositivo | Firma efectiva | Tier |
|---|---|---|
| 23 | solo v1 (v2 empieza en SDK 24; el `minSdkVersion` del manifest es 23, así que una instalación en SDK 23 depende de la firma JAR, que es el certificado DSA legacy) | inferred |
| 24-32 | firmante v3 `minSdkVersion=24..32`, certificado legacy (§3.3) | found |
| 33+ | firmante v3 `minSdkVersion=33..2147483647`, certificado actual (§3.2) | found |

### 2.3 Split APKs

Cada bundle incluye `base.apk` más splits de configuración/idioma. Todos se verificaron en 2.27.2.2 (esto cierra la laguna anterior "splits no comprobados").

| Split | Consumer | Business |
|---|---|---|
| `base.apk` | v1-v3.1 true, stamp true | igual |
| `split_config.arm64_v8a.apk` | v1-v3.1 true, stamp true | igual |
| `split_config.xxhdpi.apk` | v1-v3.1 true, stamp true | igual |
| `split_i18n_de.apk` | v1-v3.1 true, stamp true | no presente en el bundle Business local |

Cada split lleva el mismo linaje de dos certificados y el mismo certificado de source stamp que su base. Los timestamps del source stamp de un bundle están a menos de 1 s entre sí (consumer base `1797629435`, splits `1797629434`; Business base `1797630364`, splits `1797630362`/`1797630363`), por lo que el stamping ocurre por build de bundle (`found`).

---

## 3. Linaje del certificado de firma

### 3.1 Forma del linaje

| Propiedad | Valor | Tier |
|---|---|---|
| Contenedor | bloque de firma v3, cadena proof-of-rotation de 2 certificados | found |
| Viejo → nuevo | `CN=Brian Acton` (DSA 1024) → `CN=WhatsApp LLC` (RSA 4096) | found |
| Gate | El certificado nuevo se aplica desde SDK 33; SDK 24-32 conservan el viejo | found |
| Bloque v1 | Firmado solo por el certificado legacy (`BNDLTOOL.DSA`, `SHA1withDSA`) | found |
| Fecha de rotación | No está en el paquete; el linaje v3 no lleva una que `apksigner` imprima | unknown |

### 3.2 Certificado actual (SDK 33+)

| Campo | Valor |
|---|---|
| DN | `CN=WhatsApp LLC, O=WhatsApp LLC, L=Menlo Park, ST=California, C=US` |
| Clave | RSA 4096 |
| SHA-256 | `fb920d381bee1b2093f27dc8f13d994da629dc91887d0529b35c9a2dc4f4a6c2` |
| SHA-1 | `8b0debf9516af037c9be2f539584b97fe9781764` |
| MD5 | `0d200010f949baaa30c3764458066452` |
| SHA-256 de la clave pública | `da20616489af7f02458b5e488c3fcf7f51f7cce20360a7b7da978d23666bf660` |
| SHA-1 de la clave pública | `3bb0b191c6eddc01c5de12d53c7d6dd2984900c1` |

### 3.3 Certificado legacy (SDK 24-32 y el bloque v1)

| Campo | Valor |
|---|---|
| DN | `CN=Brian Acton, OU=Engineering, O=WhatsApp Inc., L=Santa Clara, ST=California, C=US` |
| Clave | DSA 1024 (`keytool` marca el algoritmo como deshabilitado; Android aún lo acepta aquí para v1/v3) |
| Validez (keytool, vista local) | 2010-06-26 a 2044-02-16; serial `4c2536a4` |
| SHA-256 | `3987d043d10aefaf5a8710b3671418fe57e0e19b653c9df82558feb5ffce5d44` |
| SHA-1 | `38a0f7d505fe18fec64fbf343ecaaaf310dbd799` |
| MD5 | `556c6019249bbc0cab70495178d3a9d1` |
| SHA-256 de la clave pública | `f1de30ca96948e887cf743c792498851ad019a294169d93202b4ce772656540f` |
| SHA-1 de la clave pública | `41688e3470d2c4d31648d4f48d2e629cabc0d97d` |

El par SHA-1/SHA-256 legacy es la huella de firma de WhatsApp publicada desde hace tiempo. Son digests públicos de certificado, no secretos. Lectura: una clave longeva rotada a una identidad `WhatsApp LLC` para el Android moderno (`inferred`; el paquete solo indica la cadena, no el motivo).

### 3.4 Referencia cruzada de huellas para comprobaciones

| Uso | Comparar con |
|---|---|
| Huella de `adb`/`apksigner` de un build instalado o extraído en SDK 33+ | `fb920d38…a6c2` (SHA-256) |
| Igual en SDK 24-32 o una lectura solo v1 (`keytool -printcert -jarfile`) | `3987d043…5d44` (SHA-256) |
| Listas históricas de huellas publicadas | `38:A0:F7:D5:…:DB:D7:99` (SHA-1) |
| Prueba de build genuino | Ambos certificados del linaje más un source stamp verificado (§4) |

---

## 4. Source stamp de Google Play

| Campo | Valor | Tier |
|---|---|---|
| Verificado | `SourceStamp: true` (consumer, Business, todos los splits) | found |
| DN del firmante | `CN=Android, OU=Android, O=Google Inc., L=Mountain View, ST=California, C=US` | found |
| Clave | RSA 4096 | found |
| SHA-256 del certificado | `3257d599a49d2c961a471ca9843f59d341a405884583fc087df4237b733bbd6d` | found |
| SHA-1 del certificado | `b1af3a0bf998aeede1a8716a539e5a59da1d86d6` | found |
| MD5 del certificado | `577b8a9fbc7e308321aec6411169d2fb` | found |
| SHA-256 de la clave pública | `4c53c1d28f2ecceadcb1351603f0b702615b3454b6e30070de759359f241b802` | found |
| SHA-1 de la clave pública | `188b067a9ee881bde55dabe0f8f7ecb320b1a091` | found |
| Nota de la herramienta | `SourceStamp: No digests are available in the source stamp for signature scheme: 31` (informativo; el stamp sigue verificándose) | found |

### 4.1 Qué demuestra el stamp

| Afirmación | Base | Tier |
|---|---|---|
| Google Play inyecta un source stamp en la distribución y lo firma con la clave de Google | comportamiento general de Android/Play | inferred |
| Estos archivos pasaron por Play en lugar de ser refirmados por un tercero | stamp verificado + el linaje de WhatsApp en conjunto | inferred (fuerte), cada parte found |
| Los APK analizados son originales, no repacks | igual | inferred; contraste con los datos de app modificados por WAEnhancer anotados en el research archive (no son prefs propias de WhatsApp) |

### 4.2 Timestamps del stamp (segundos Unix, "Source Stamp Timestamp" de apksigner)

| Build | Timestamp | UTC | Tier |
|---|---|---|---|
| Consumer `base.apk` | `1797629435` | 2026-12-18 21:30:35 | found (valor), inferred (significado = hora en que Play estampó el artefacto) |
| Business `base.apk` | `1797630364` | 2026-12-18 21:46:04 | igual |

Los stamps están unos 2d 15h después de la hora de build compilada usada por la comprobación de reloj de la caducidad (2026-12-16 06:05:08 UTC, §9.1): solo aritmética, la relación no está demostrada.

---

## 5. Consumer vs Business

| Elemento | Consumer `com.whatsapp` | Business `com.whatsapp.w4b` | Tier |
|---|---|---|---|
| versionName / versionCode | 2.27.2.2 / 270200200 | 2.27.2.2 / 270200200 | found |
| Linaje de firmantes | `fb920d38…a6c2` / `3987d043…5d44` | idéntico | found |
| Certificado del source stamp | `3257d599…bd6d` | idéntico | found |
| Timestamp del source stamp | `1797629435` | `1797630364` (+929 s) | found |
| Bloque v1 | `BNDLTOOL.SF/.DSA` | igual | found |
| Número de permisos `protectionLevel="signature"` en el manifest | 7 | 6 | found |
| Certificado firmante del JWT de code-transparency (§7.1) | `00:47:44:…:79:76` | idéntico según el research archive (no reextraído aquí) | found (consumer), found en el research archive (Business, build anterior) |
| Caducidad compilada | 2027-02-01 06:05:08 UTC | 2027-02-01 06:06:54 UTC | found |

Ambas apps están firmadas por la misma identidad, así que los permisos de nivel signature de una app son otorgables a la otra (regla general de Android; el único consumidor dentro del paquete encontrado es el traspaso `MigrationContentProvider` descrito en [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md), propósito `inferred`).

---

## 6. Historial por build

| Build | App | Esquemas | Firmantes | Cambio de linaje / stamp | Fuente | Tier |
|---|---|---|---|---|---|---|
| 2.26.48.10 | consumer | v1, v2, v3, v3.1 true; v4 false | 1 | baseline: las mismas tres huellas que abajo | research archive `Etc/apk-signing-certificate.md` | found (research archive) |
| 2.26.49.6 | consumer | igual | 1 | ninguno vs 2.26.48.10 | research archive | found (research archive) |
| 2.26.49.5 | Business | igual | 1 | ninguno; primera verificación de Business, idéntica a consumer | research archive | found (research archive) |
| 2.27.2.2 | consumer + Business | igual | 1 | ninguno | research archive y re-ejecución en este reporte | found |

Conclusión sobre los cuatro builds verificados: ningún cambio de certificado ni de linaje; los tres digests SHA-256 (actual, legacy, source stamp) son idénticos byte a byte en todos los builds y en ambas apps. Los builds anteriores a 2.26.48.10 y los builds Business anteriores a 2.26.49.5 no se comprobaron (`unknown`).

Reproducir:

```bash
apksigner verify --verbose --print-certs --print-certs-pem base.apk
unzip -p base.apk META-INF/BNDLTOOL.DSA | keytool -printcert    # legacy v1 certificate
```

---

## 7. Otras firmas en el paquete (no confundir)

### 7.1 JWT de code-transparency

| Elemento | Valor | Tier |
|---|---|---|
| Archivos | `META-INF/code_transparency_signed.jwt` (21,658 B en 2.27.2.2), `assets/fb_code_transparency_signed.jwt` (28,286 B) | found |
| JWT | `alg RS256`, `x5c` con 1 certificado | found |
| DN del certificado | `C=US, ST=California, L=Menlo Park, O=Meta Platforms Inc., OU=Meta Mobile, CN=Meta Platforms Inc.`, autofirmado | found |
| Validez | 2026-08-18 19:47:11 GMT a 2028-08-17 19:47:11 GMT | found |
| Huella SHA-256 | `00:47:44:57:14:90:C7:08:69:EC:18:05:1A:E7:15:D0:C5:81:B8:E1:62:DC:16:58:B4:89:01:6C:A1:25:79:76` | found |
| Relación con la firma del APK | Otra clave. Identidad de code-signing de Meta Platforms sobre una lista de hashes de archivos de código, no la identidad de distribución de Play | found (clave), inferred (rol según la convención de code-transparency de bundletool) |
| Validez de la firma del JWT | no verificada (sin trust anchor) | unknown |
| Advertencia de `apksigner` | `META-INF/code_transparency_signed.jwt`, `META-INF/androidx.compose.ui_ui.version` y `META-INF/services/kotlinx.coroutines.CoroutineExceptionHandler` no están cubiertos por la firma JAR (advertencia de la herramienta sobre entradas META-INF sin firmar, no un fallo de verificación) | found (research archive, 2.27.2.2) |

El research archive guarda el decode completo en `Etc/code-transparency.md` (esquemas, listas de archivos). Ningún reporte del repo de docs lo cubre más allá de una mención de una línea en [WA_NATIVE_LIBS.md](WA_NATIVE_LIBS.md) (`libtransparency`, un componente distinto).

### 7.2 Uso del certificado de firma en el cliente

| Mecanismo | Detalle | Reporte |
|---|---|---|
| Autocomprobación de firma | El gate (`X/1dT.A00` en 2.27.2.2) acepta solo version codes `270200200..270200208`, hashea con SHA-1 la firma instalada; el verificador (`X/MKi.A00` + `X/JQL.A00`, rol por forma de las llamadas) compara el nombre de paquete y un SHA-256 enmascarado con XOR con valores embebidos. El resultado va al atributo común WAM 6251 (solo telemetría, sin enforcement encontrado) | [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) §5, [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md) §2.3 |
| Origen de instalación | `getInstallSourceInfo` / `getInstallerPackageName` comparado con `com.android.vending`, atributo WAM 10255 | WA_CLIENT_INTEGRITY.md §5.4 |
| Valores de certificado esperados embebidos | no recomparados con las huellas de §3 en este reporte | unknown |
| AB props de firma dev | `ENABLE_INTEGRITY_ALL_DEV_SIGNATURES_IN_DIP` 13455 (0x348f), `..._IN_REGISTRATION` 13456 (0x3490), `ANDROID_DCC_CERT_CHECK_ON_DEBUG_ENABLED` 23916 (0x5d6c): sin call site encontrado en 2.27.2.2 (nombres del catálogo de 2.26.35.8, `inferred` para este build; la ausencia de un lector con código literal no prueba su inexistencia) | WA_DEV_BETA_FEATURES.md |

### 7.3 Permisos de manifest de nivel signature (2.27.2.2)

| Elemento | Detalle | Tier |
|---|---|---|
| Permisos de consumer con `protectionLevel="signature"` | 7, incluidos `com.whatsapp.permission.BROADCAST`, `MAPS_RECEIVE`, `IDENTITY_VERIFICATION`, `REGISTRATION`, `MIGRATION_CONTENT_PROVIDER`, `com.whatsapp.sticker.READ`, `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | found |
| `sharedUserId` | ninguno declarado en el manifest de consumer | found |
| Significado | Una app firmada con el mismo linaje puede tener estos permisos; un repack refirmado no (regla de la plataforma Android) | inferred |

---

## 8. Constantes del canal de release

Los APK 2.27.2.2 distribuidos están compilados como **flavour beta** sin interruptor en runtime (`found`). El `BuildConfig` propio de WhatsApp lo pliega R8; los marcadores de abajo son literales y constantes repartidos por varias clases.

| Marcador | Valor | Dónde | Tier |
|---|---|---|---|
| Pantalla About | literal `"2.27.2.2"` dentro de `Version %s (Beta)` (Business tiene el mismo texto) | `com.whatsapp.settings.ui.help.About` | found |
| Atributo de telemetría `app_build` | `"beta"` | `X/0XD` (Business `X/0X3`) y unos 20 emisores más | found |
| Atributo de telemetría `app_distribution` | `"store"` | mismos emisores | found |
| Atributo de telemetría `app_is_beta_release` | `true` (el string aparece 21x en consumer, 23x en Business) | igual | found |
| Mapa user-info de experimentación | `app_build=beta`, `release_channel=beta`, `app_version=2.27.2.2` | ver [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.1 | found |
| Coincidencia `min_versions` de bug-bash | plataforma `android`, tipo de build `beta`, literal de versión `2.27.2.2` | `DeepLinkActivity.A0W` | found |
| Ruta de rechazo | envía `release_channel "BETA"` | rechazo de deep-link | found |
| Tipos de build vecinos | los strings del diálogo nombran `beta`, `alpha`, `debug` como tipos de build internos distintos; este APK es el `beta` | strings de `DeepLinkActivity` | found |
| Lista de capacidades companion | `is_primary_beta_build`, `external_web_beta_opt_in` incondicionales | `X/Pef.A0f` | found |
| Marcadores de esquema de DB | las filas `wa_db_schema_version` / `schema_version` contienen `ConsumerBeta-<md5>` (tres valores en `X/0kr`, `X/29E`, `X/1uS`); significado (guarda de upgrade/downgrade por canal) | | found (strings), inferred (significado) |
| Extras solo beta | `DLL.loadAll betaBuild:%s flags:0x%08x` (`DexLibLoader`), `DownloadableUtils/reportCriticalEventIfBeta` (`X/O3i`), `SoftError ... mOnlyIfEmployeeOrBetaBuild` (`X/1sZ`, solo visto en `toString`) | | found (strings), unknown (efecto) |
| Correo de soporte | asunto `Question about WhatsApp (Beta) for Android` (Business `...WhatsApp Business (Beta)...`) a `android@support.whatsapp.com` | `X/IF0` | found |
| Universos del servidor | nombres de universo MobileConfig `*_android_beta_universe` en la tabla de ~390 entradas `X/ZBp` (grupos A/B del lado servidor dirigidos a la población beta, `inferred` por los nombres) | | found (nombres), inferred (significado) |

### 8.1 Constantes de tipo de build que son todas `false`

| Elemento | Valor | Tier |
|---|---|---|
| `android:debuggable` (ambos manifests) | `false` | found |
| Flags de `EndToEnd` `isDebugBuild`, `isPerfTestBuild`, `isE2EBuild`, `isInternalBuild`, `isSapienzBuild`, `isLionheadBuild` | todos plegados a `false` (`com/facebook/endtoend/EndToEnd.smali`) | found |
| Telemetría `is_debug_build` | constante `false` | found |
| `BuildConfig` de librerías de terceros | `crossdevicesdk` `DEBUG=false`, `BUILD_TYPE="release"` | found |

### 8.2 Cambio frente al baseline 2.25.20.83

| Elemento | 2.25.20.83 | 2.27.2.2 | Tier |
|---|---|---|---|
| `app_build` | `release` | `beta` | found (según [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.4) |
| Base de caducidad | base + (90 + k) días, jitter a partir de un valor derivado del número de teléfono | una única constante 47 días después de la hora de build compilada | found |

---

## 9. Mecánica de caducidad del build (Roadblocks)

### 9.1 Constantes compiladas (2.27.2.2)

| Valor | Consumer (`X/0A7`) | Business (`X/09v`) | Tier |
|---|---|---|---|
| Caducidad (`const-wide`) | `0x1a36f7f4220` ms = 2027-02-01 06:05:08 UTC | `0x1a36f80e030` ms = 2027-02-01 06:06:54 UTC | found (reverificado en smali) |
| Hora de build compilada (comprobación de reloj) | `0x1a27d745e20` ms = 2026-12-16 06:05:08 UTC | `0x1a27d75fc30` ms = 2026-12-16 06:06:54 UTC | found |
| Vida | 47 días (2026-12-16 a 2027-02-01) | 47 días | found (aritmética) |
| Restante el 2026-12-31 | 32 días | 32 días | found (aritmética) |
| Ventana de "muy pasada la caducidad" | `0x757b12c00` ms = 365 días | igual | found |

El método de caducidad de consumer también lee un valor derivado del número de teléfono y registra `Roadblocks/regularExpirationDate: phone number format not valid` cuando no se puede parsear, pero la fecha que devuelve es la constante compilada en ambas ramas (`found`, lectura de smali; el valor derivado no se usa en la fecha devuelta). Por tanto, el jitter por cuenta de 2.25.20.83 no está presente en la lógica de fechas de 2.27.2.2 (`found`).

### 9.2 Resolución de la caducidad efectiva (`X/0A7.A00()`)

| Prioridad | Fuente | Tier |
|---|---|---|
| 1 | pref `software_forced_expiration` (long ms) si > 0 | found |
| 2 | pref `client_expiration_time` (long ms) si > 0 | found |
| 3 | constante compilada (§9.1) | found |

| Método | Comportamiento | Tier |
|---|---|---|
| `A01()` | `now.after(A00())`, cacheado en un campo | found |
| `A02()` reloj incorrecto | true si existe un `clockWrongDate` guardado, o `now` es anterior a la hora de build compilada (log `roadblocks/isclockwrong build time in future`), o `now` está más de 365 días después de la caducidad (log `roadblocks/isclockwrong expiration date in the past`) | found |

### 9.3 Caducidad dirigida por el servidor

| Ruta | Efecto | Tier |
|---|---|---|
| Fallo de login con `expiration_time` (`X/0dw`, registra `MessageHandler/onSoftwareHasExpired/send` y `.../recv/software-expired`) | escribe la pref `software_forced_expiration` (fallback now), luego `X/1Q3.A02` deja que la pantalla roadblock tome el control | found |
| Código de motivo de fallo `405` con atributo `t` (segundos) | según [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.4; no reaislado en la pasada del research archive que escribió este reporte (esa pasada: código `unknown`) | found (reporte de docs), unknown (ángulo research archive) |
| Hijo `ib` `client_expiration` con `t` | escribe `client_expiration_time` vía `X/0cX.A02(long)` (registra `wa-shared-prefs/set-client-expiration-time/`, `.../clear-client-expiration-time`) | found (reporte de docs) |
| Actualización de la app (`X/5BC`, `Roadblocks/onAppUpdated`) | borra ambas prefs | found |
| String de motivo | `WA_VERSION_EXPIRED`: "This version of WhatsApp is no longer supported. Please download the latest version" (`X/Q0z`) | found |
| Telemetría | campos WAM `client_expiry_*`; evento construido en el diálogo de caducado | found |

### 9.4 UI y cadencia

| Elemento | Detalle | Tier |
|---|---|---|
| Cadencia de aviso | `X/0cX.A01()` devuelve los días restantes; suprimido 24 h mediante la pref `software_expiration_last_warned` (registra `software/expiration/suppress/24h`, `software/expiration/days`) | found |
| Diálogo de caducado | `X/IWu`, layout `0x7f0e1686` (ids `software_too_old*`): título "Update WhatsApp", "This version of %1$s became out of date on <date>…", "Download" abre Google Play | found |
| Variante de reloj incorrecto | "Your device's date is <date>. If this is incorrect, please correct your device's date settings then restart" (enlace `date-settings`) | found |
| Botón de opt-out de beta | `beta_optout_text` / `beta_optout_button` ("Leave Testing Program"), `visibility=gone` en el XML pero puesto VISIBLE incondicionalmente en `X/IWu`; el clic (`X/JYH` caso `0x20`) abre `X/07p.A05` = `https://play.google.com/apps/testing/<package>` (Business `X/07c`) | found |

El orden de los diálogos en la pantalla de inicio (reloj incorrecto, luego caducado, luego aviso de últimos 3 días) está documentado en [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.4 y no se repite aquí.

---

## 10. Entrega beta y rutas de opt-in

| Ruta | Mecanismo | Evidencia | Tier |
|---|---|---|---|
| Meta Oxygen "Early access to features" | Fila de ajustes con gate AB `0x5617` (22039, nombre `ANDROID_EARLY_ACCESS_SETTINGS_ENABLED` del catálogo de 2.26.35.8) y no-companion. Pando/GraphQL `OxygenChannelOptInMutation` / `OxygenChannelOptOutMutation` en la superficie `whatsapp-android-www`, variables `device_id`, `group_identifier`, `package_name`; el string de log de consumer lleva `packageName=com.whatsapp`, `groupIdentifier=wa_public_beta`. La elegibilidad requiere un device id de Meta AppManager (content provider `content://com.facebook.appmanager.attribution`, pref `preloads_app_manager_id`); sin él la pantalla muestra "unavailable" | `SettingsEarlyAccessActivity`, `X/Hwv`, `X/K3f`, `X/K3L` | found |
| Quién puede inscribirse | Solo dispositivos con el preload de Meta AppManager/Oxygen (`inferred`: un teléfono Play normal no tiene id) | | inferred |
| Valores Oxygen de Business | `group_identifier` / `package_name` no encontrados en claro en el smali de Business | | unknown |
| Pruebas de Google Play | Enlace `https://play.google.com/apps/testing/<package>` abierto desde el diálogo de caducado; sin UI "unirse" en la app | `X/07p.A05` | found (enlace), inferred (existe un track beta de Play; el mismo enlace también existe en el código compartido de 2.25.20.83) |
| Comprobación del instalador de Play | `getInstallerPackageName(self) == "com.android.vending"` selecciona el comportamiento del instalador de módulos on-demand (`X/1eV`, `X/0sH`) | | found; comportamiento en sideload inferred |
| Sincronización web beta | acción de app-state `external_web_beta` (`ExternalWebBetaAction{isOptIn=1}`) desde un cliente web vinculado; el teléfono solo la refleja | | found |

Los detalles de cada programa (ids de mutación Oxygen, fila dogfooder, bug bash) están en [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6 y en la nota del research archive `Etc/dev-beta-features-2.27.2.2/research/beta-programs-optin.md`.

Cadena que une firma y canal (`inferred` en conjunto, cada nodo `found`):

```
 [Meta build pipeline] beta flavour, compiled expiry = build + 47 d
        │
        ▼
 [Google Play / Oxygen] distribution; Play adds source stamp (§4)
        │
        ▼
 [Device] v3 lineage checked by the OS (SDK 33+: WhatsApp LLC cert)
        │
        ▼
 [App start] Roadblocks: forced pref > client pref > compiled date (§9)
        │      client self-check: cert hash -> WAM 6251 (telemetry)
        ▼
 [Expired] dialog -> Google Play / "Leave Testing Program" link
```

---

## 11. Gotchas y distinciones clave

| Confusión | Realidad |
|---|---|
| "El APK tiene 2 firmantes" | Un firmante para `apksigner`; los dos certificados son un único linaje de rotación |
| "El certificado de Brian Acton es el actual" | Solo para SDK 24-32 y el bloque v1; SDK 33+ usa `WhatsApp LLC` |
| "Source stamp = firma de WhatsApp" | Es el stamp de Google sobre el artefacto distribuido por Play |
| "Certificado de code-transparency = certificado de firma del APK" | Otra clave (`00:47:44…`, Meta Platforms Inc.), otro propósito |
| "6251 = 1 hace cumplir algo" | Solo atributo de telemetría; sin enforcement encontrado |
| "La caducidad es por cuenta (jitter del número de teléfono)" | No en 2.27.2.2; una fecha compilada, más prefs de override del servidor |
| "`build-channel-gates` dice que no hay fecha incrustada en el build" | Esa pasada anterior del research archive solo encontró las prefs; la constante compilada en `X/0A7` la encontró la pasada posterior de beta-programs y se reverificó aquí |
| ids `X/*` en este reporte | Etiquetados con la versión 2.27.2.2; rotan en cada build |

---

## 12. Notas / límites

Solo análisis estático. Nada se probó en un dispositivo ni en un servidor; no se interceptó tráfico. Los hechos de firma provienen de lecturas de `apksigner`, `keytool` y `openssl` sobre los archivos distribuidos; los hechos de código provienen del smali de los árboles apktool de 2.27.2.2.

| Elemento | Estado |
|---|---|
| Validación de la cadena hasta la raíz del certificado del source stamp | no hecha (sin trust anchor fijado); el `SourceStamp: true` de `apksigner` se toma tal cual (`unknown` más allá de eso) |
| Esquema v4 | no evaluado (sin `.idsig`) (`unknown`) |
| Fecha y motivo de la rotación del linaje | no están en el paquete (`unknown`) |
| Builds anteriores a 2.26.48.10, Business anteriores a 2.26.49.5 | no comprobados (`unknown`) |
| Valores de certificado esperados embebidos en la autocomprobación del cliente vs huellas de §3 | no recomparados (`unknown`) |
| Certificado de code-transparency de Business | idéntico según el research archive (build anterior); no reextraído para 2.27.2.2 (`unknown` para este build) |
| Validez de la firma de los JWT de code-transparency | no verificada (`unknown`) |
| Qué código de fallo lleva `expiration_time` / `client_expiration` | registrado en el reporte beta de docs (405 + `t`); la pasada beta-programs del research archive lo dejó `unknown`; no retrazado aquí |
| Efecto de los demás llamadores de `X/0A7` (registro, `PopupNotification`, `ProfilePhotoReminder`, `InstrumentationAuthActivity`, `WaAccountsCenterServiceBinder`, `FamilyAppsCredentialsProvider`) cuando está caducado | no trazado (`unknown`) |
| Defaults AB compilados de 0x5617 y de las props de firma dev en 2.27.2.2 | solo se conocen los defaults (false) del catálogo de 2.26.35.8; el valor en vivo lo asigna el servidor por cuenta (`unknown`) |
| Si existe un track beta de Play | solo se encontró un enlace de opt-out (`inferred`) |
| `group_identifier` / `package_name` de Oxygen en Business | `unknown` |
| Significado del timestamp del source stamp | `inferred` (hora en que Play estampó el artefacto) |
| No reverificado en este reporte | internos de Oxygen/App Manager, bug-bash, conteos de atributos de telemetría, nombres de universo de `X/ZBp`, comparación con el baseline 2.25.20.83 (tomados del research archive y del reporte beta de docs) |
| Reverificado en este reporte | `apksigner` sobre `base.apk` de consumer y Business y todos los splits locales; certificado v1 vía `keytool`; certificado de code-transparency vía `openssl`; constantes de caducidad y orden de prioridad en el smali de `X/0A7` / `X/09v`; conteos de permisos del manifest; niveles SDK de `apktool.yml` |
| Bundle Business local | contiene solo `base`, `split_config.arm64_v8a`, `split_config.xxhdpi` (sin `split_i18n_de`) |
