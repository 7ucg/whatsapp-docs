<!-- src-sha1: b7f0fe664f5163456ab8fb6687db054c21ebe2d7 -->
# WhatsApp Detección de Clientes Modificados — Full RE Report
**Versión:** 2.27.2.2 | **Fecha:** 2026-12-31
**Alcance:** Detección del lado del cliente de clientes Android no oficiales/modificados (repacks de la familia GB WhatsApp, módulos de hook Xposed/LSPosed como WaEnhancer, APKs re-firmados) — la única heurística de detección de mods encontrada (`is_whatsapp_plus_user`), búsqueda de artefactos de frameworks de hooking (Xposed/Frida/Substrate), qué hace el cliente con la telemetría de firma/fuente de instalación/root ya catalogada en `WA_CLIENT_INTEGRITY.md`, el manejo que la UI de baneo WFAC hace de las razones de baneo enviadas por el servidor, y la superficie de ataque que un módulo de hook de terceros (WaEnhancer) es conocido por atacar dentro del proceso anfitrión

---

## 1. Visión general

Este reporte está delimitado a la **detección de mods/manipulación**, no a la atestación de cuenta. La atestación de Keystore, Play Integrity, WASafe, la autoverificación de firma (WAM **6251**) y el flag de fuente de instalación (WAM **10255**) están completamente documentados en [`WA_CLIENT_INTEGRITY.md`](WA_CLIENT_INTEGRITY.md); este reporte solo indica qué aportan a la detección de mods y no repite su mecánica.

| Mecanismo | Detecta | Reportado como | Enforcement encontrado |
|-----------|---------|-----------------|--------------------------|
| `is_whatsapp_plus_user` (sondeo reflectivo de clase) | Un cliente de terceros que incluye la librería de crash-reporting ACRA | campo de telemetría `wam_daily`; string `diagnostic` en contáctanos (`nw-wap`) y reporte de depuración (`NW-WAP-1`) | ninguno |
| Autoverificación de firma de la app (`AbstractC38241gg` / `C27965CCj` en 2.26.41.6; la compuerta es `X/1dT` en 2.27.2.2, ver §2.3) — ver reporte de integridad §5 | APK re-firmado/repackeado (certificado de firma ≠ valor embebido de WhatsApp) | atributo común de WAM **6251** | ninguno |
| Flag de fuente de instalación (`CHH`) — ver reporte de integridad §5.4 | Instalación mediante sideload / no-Play | WAM **10255**, `install_source_official` | solo enrutamiento de descarga de módulos, sin compuerta |
| Flags de root / emulador / ROM personalizada (`C00L`, `Cdt` en 2.26.41.6; `X/00P` en 2.27.2.2) — ver reporte de integridad §6 | Dispositivo rooteado o emulado (un habilitador común, no una señal de mod en sí) | `wam_daily` | ninguno |
| Sondeo de VM/emulador `WASafeSignalsPrepare` de `libwasafe.so` (nuevo en 2.27.2.2, §3.1) | Marcadores de emulador/VM mediante propiedades del sistema y sondeos de existencia de archivos (propósito `inferred`) | palabra de estado dentro del token WASafe cifrado | no observable (del lado del servidor) |
| Strings de artefactos de frameworks de hooking (Xposed, Frida, Substrate, LSPosed, TracerPid) | — | — | **no encontrado** en esta build (§3) |
| Checksum propio de biblioteca nativa / dex | — | — | **no encontrado** en esta build (§3; re-verificado en smali para 2.27.2.2) |
| UI de baneo WFAC (`WfacBanActivity`) | — | muestra `ban_violation_type` / `ban_violation_source` / `ban_violation_reason` enviados por el servidor | decisión del servidor, opaca para el cliente (§5) |

No se encontró ninguna ruta de código en ningún lugar del cliente decompilado que se niegue a ejecutarse, degrade una función o bloquee una acción debido a cualquiera de los elementos anteriores. Todo mecanismo encontrado es **telemetría**, consistente con la conclusión ya alcanzada para la integridad de cuenta.

Re-verificado en 2.27.2.2 (2026-12-31, consumer `com.whatsapp`, solo smali/apktool): el sondeo ACRA, la ausencia de strings de frameworks de hooking/paquetes de mods, los extras de la UI de baneo WFAC y la conclusión de "solo telemetría" se mantienen. Lo que cambió son los ids de clase (rotados), algunos conteos (§3) y la nativa `libwasafe.so`, que ya no es el stub (§3.1). Las etiquetas de versión a nivel de sección indican qué afirmaciones se re-verificaron.

---

## 2. La única heurística de mod dedicada: `is_whatsapp_plus_user`

### 2.1 Qué verifica

Tres sitios independientes, cada uno ejecutando el **mismo sondeo reflectivo** en lugar de llamar a un helper compartido:

```smali
; 2.26.41.6: smali_classes7/X/Cdt.smali, method C4k (fills LX/0Fp; = wam_daily event)
const-string v0, "org.acra.ACRA"
invoke-static {v0}, Ljava/lang/Class;->forName(Ljava/lang/String;)Ljava/lang/Class;
; ClassNotFoundException -> false, success -> true
iput-object v0, p1, LX/0Fp;->A0W:Ljava/lang/Boolean;   ; -> wam_daily.is_whatsapp_plus_user
```

**Cambiado en 2.27.2.2 (ids rotados, sondeo sin cambios, `found`, smali):** mismos tres sitios, mismo `Class.forName("org.acra.ACRA")`. `Cdt.C4k` -> `smali_classes12/X/OXo.smali` método `CGD(LX/MpA;)` (rellena `X/MpA`, el evento `wam_daily`; campo `A0W` -> `A0X`, `LX/MpA;->A0X:Ljava/lang/Boolean;`); `C1Z` (contáctanos, `nw-wap `) -> `smali_classes12/X/Nc7.smali` método `A01` (junto al string `diagnostic`); `C10V` (reporte de depuración, `NW-WAP-1 `) -> `smali/X/18P.smali`. `MpA` pone `is_whatsapp_plus_user` en el mapa de atributos de `wam_daily` dos veces (`put` en :4663, `CfF` en :9053); `A0X` solo se lee en métodos tipo serializador de `MpA` (4 lecturas), sin ramas de comportamiento (`found`, ausencia).

```java
// C1Z.java (contact-us diagnostics)
try { Class.forName("org.acra.ACRA"); sbA0m.append("nw-wap "); } catch (ClassNotFoundException unused) {}

// C10V.java (debug report builder)
try { Class.forName("org.acra.ACRA"); sb10.append("NW-WAP-1 "); } catch (ClassNotFoundException unused2) {}
```

| Ítem | Valor | Tier |
|------|-------|------|
| Verificación | `Class.forName("org.acra.ACRA")` tiene éxito (la clase está presente en el classpath) | found |
| Nombre del campo | `is_whatsapp_plus_user` (`LX/0Fp;->A0W`; `LX/MpA;->A0X` en 2.27.2.2), evento `wam_daily` | found |
| Sinks | telemetría `wam_daily`; string `diagnostic` de contáctanos (`nw-wap `); texto de reporte de depuración (`NW-WAP-1 `) | found |
| Justificación | ACRA (`org.acra`) es una librería de crash-reporting de terceros; el WhatsApp original no la incluye. Históricamente incluida por repacks de la familia "WhatsApp Plus" para su propia telemetría de crashes (`inferred`: el nombre del campo es una etiqueta elegida por WhatsApp mismo, no un valor leído del mod) | found (sondeo) / inferred (significado de la etiqueta) |
| Vacío de decompilación | `Cdt.java` mismo no decompiló (solo existe la clase hermana `CDT.java`); la verificación se lee desde smali (2.26.41.6; 2.27.2.2 se leyó solo desde smali) | found |

### 2.2 Qué NO hace

- No existe ninguna lista blanca/negra de nombres de paquetes de mods (`com.gbwhatsapp`, `com.yowhatsapp`, `com.fmwhatsapp`, `com.wmods.wppenhacer`, …) en ningún lugar del cliente decompilado — ninguno de estos strings aparece en `java_src` ni en `smali*` (2.26.41.6; re-barrido en smali de 2.27.2.2, `assets`, `res`, manifest: `gbwhatsapp`/`yowhatsapp`/`fmwhatsapp`/`ogwhatsapp`/`wppenhacer` siguen ausentes, ausencia `found`).
- El sondeo es una única búsqueda reflectiva de clase, no una verificación de firma, hash o comportamiento. Un mod que simplemente no incluya `org.acra.ACRA` (o que oculte/renombre la clase) lo derrota trivialmente; este reporte no afirma lo contrario.
- Los tres sinks son texto de diagnóstico/telemetría y un evento de analítica diario. No se encontró ninguna rama que lea `A0W`/`is_whatsapp_plus_user` y cambie el comportamiento del cliente.

### 2.3 Ids de la autoverificación de firma en 2.27.2.2 (re-resueltos)

| Ítem | 2.26.41.6 | 2.27.2.2 | Tier |
|------|-----------|----------|------|
| Compuerta (ventana de versión + SHA-1 del certificado de firma) | `AbstractC38241gg.A00` | `smali/X/1dT.smali` `A00(Context)J`: lee el version code instalado vía `X/1dV.A00`, acepta `0x101aed88..0x101aed90` (270200200..270200208, es decir, la ventana de version code propia de esta build), luego firmas de `X/1dV.A08`, `MessageDigest "SHA-1"`, Base64 | found |
| Llamadores | | `X/1bL`, `X/OhJ`, `X/Of3`, `QplUploadScheduler$QPLUploadWorker`; comparado con `1L` (coincide) | found |
| Verificador (paquete + SHA-256 del certificado) | `C27965CCj.A00(pkg, certBytes)` | `X/JQL.A00(PackageManager, String)` devuelve una `Signature` (llamado junto a la compuerta en `X/OhJ`, `X/Of3`); rol emparejado solo por la forma de la llamada | inferred |
| Atributo común de WAM **6251** / **10255** | indicado en el reporte de integridad §5 | no re-resuelto (las tablas de ids de atributos son switches numéricos; no se re-leyó ninguna etiqueta por id) | unknown |

---

## 3. Búsqueda de artefactos de frameworks de hooking y repacks (no encontrado)

Búsqueda en todo el árbol decompilado (`java_src/`, todo `smali*/`) para 2.26.41.6; re-buscado en 2.27.2.2 sobre todos los directorios `smali*` (`smali` .. `smali_classes16`) y `assets` con los mismos anclajes, con resultados en la última columna donde difieren:

| String(s) ancla | Objetivo | Resultado |
|-------------------|--------|--------|
| `Xposed`, `XposedBridge`, `de.robv`, `LSPosed` | Presencia del framework de hooking Xposed/LSPosed | no encontrado (2.27.2.2: sigue sin haber ninguno; solo hits no relacionados `Exposed`/`isExposedToListExperiments`/`wam_username_exposed` en un barrido sin distinguir mayúsculas) |
| `frida`, `Frida`, `re.frida`, `frida-server`, puerto `27042` | Servidor de instrumentación Frida | no encontrado (el único hit del substring `frida` está dentro de un literal de expresión regular de sufijos públicos/TLD, no relacionado; igual en 2.27.2.2, `smali_classes2/X/27b`) |
| `substrate`, `Substrate` | Framework de hooking Cydia Substrate | no encontrado |
| `TracerPid` | detección clásica de tracer por ptrace vía `/proc/self/status` | no encontrado (2.27.2.2: sigue sin haber ninguno) |
| `GBWhatsApp`, `gbwhatsapp`, `com.gbwhatsapp`, `FMWhatsApp`, `YoWhatsApp`, `OGWhatsApp`, `com.wmods.wppenhacer` | strings de nombres de paquetes de clientes mod | no encontrado |
| `modded`, `unofficial`, `tampered`, `fake whatsapp`, `clone app` | texto/log genérico de detección de mods | no encontrado |
| usos de `CRC32` (10 hits) | checksum propio de dex/assets | todos en carga multidex (`dextricks`) o empaquetado de zip de reporte de crash, ninguno es una autoverificación de manipulación de la app (cambiado en 2.27.2.2: 12 archivos smali referencian `CRC32`; los leídos son `dextricks/InputDex`, `ExceptionsUploadService`, el checksum de listado de assets `X/OE0`, código EXIF/media y de archivos QPL/experimentos; ninguno es una autoverificación de manipulación de la app; el resto no se leyó por completo, por lo que es `found` solo para los archivos leídos) |
| `checkSignatures` (3 hits) | comparación de firmas | todos son verificaciones de confianza IPC/llamador (verificación de firma idéntica del llamador en `FileSharingHelper`, una verificación de confianza de app complementaria de Pixel) no relacionadas con detectar un cliente WhatsApp modificado (cambiado en 2.27.2.2: 10 hits en 8 archivos: `X/1dV` (`FileSharingHelper/checkSameSignatureCaller`), `X/04r` (`PackageManagerCompat.checkSignatures`), `X/NlW` (`CompatibilityChecker/isIntentTrusted`, `isCreatorAppTrusted`, paquete de relaciones de Pixel), `MigrationProviderOrderedBroadcastReceiver`, más `X/K3L`, `X/JYQ`, `X/JJN`, `X/Nh4` no leídos; los leídos son de confianza del llamador, por lo que "no relacionado con detectar un cliente modificado" es `found` para ellos e `inferred` para los cuatro no leídos) |
| `isDebuggerConnected` | anti-debug | solo en el detector de ANR (`SigquitBasedANRDetector`) y helpers de crash, no una compuerta de manipulación (confirma `WA_CLIENT_INTEGRITY.md` §6.4) (2.27.2.2: misma forma del conjunto de archivos, `SigquitBasedANRDetector` más `X/WYG`, `X/Mxs`; los dos ofuscados no se leyeron) |
| `/proc/self/status` (4 hits, `KGi`/`KGw`/`KH8`/`KGp`) | — | lectores de estadísticas de memoria (probablemente recolección de `VmRSS` para diagnósticos); no se encontró ahí ningún parseo de `TracerPid` (2.27.2.2: 5 archivos `X/RS5`, `X/WaF`, `X/Wa5`, `X/WZy`, `X/WZs`; ids rotados, `TracerPid` ausente en todo el smali, por lo que no existe parseo de tracer; el propósito de los lectores no se re-leyó) |

**Corrección al enfoque de una nota de investigación anterior:** una nota de análisis estático previa describe a WaEnhancer como "exactamente el tipo de cliente modded/no oficial que el sistema de integridad de la app original tiene como objetivo" pero no afirma que la app original lo detecte por nombre — esa lectura se confirma aquí: no existe código de detección específico para WaEnhancer, para GB, ni para Xposed en 2.26.41.6 (igual en el smali de 2.27.2.2; el barrido nativo del research archive sobre las 63 libs cambiadas solo buscó identificadores de mods, por lo que la detección del lado nativo es `unknown`, ver §3.1). La única señal del lado del cliente que se activaría con una instalación de WaEnhancer es el sondeo genérico ACRA de `is_whatsapp_plus_user`, y solo si el módulo (o una dependencia incluida) resulta incluir esa clase — no verificado en ningún sentido para WaEnhancer específicamente (`unknown`).

Esto extiende `WA_CLIENT_INTEGRITY.md` §6.4, que marcó el CRC de dex/assets como "no buscado exhaustivamente" — ahora se buscó y sigue sin encontrarse.

### 3.1 Nuevo en 2.27.2.2: `libwasafe.so` ya no es un stub

Delta del research archive (`native-libs/libwasafe.so`, `Protocols/client-integrity`), tiers según se registraron ahí; no se re-desensambló para este reporte.

| Ítem | 2.26.49.6 | 2.27.2.2 | Tier |
|------|-----------|----------|------|
| Tamaño de `libwasafe.so` | 12,960 B | 21,608 B (sha256 `3a1c8321...d9a6`) | found |
| `WASafeSignalsPrepare` | stub (ignora el argumento, almacena `0x1092`) | toma una máscara de bits; con el bit 0 activo decodifica 14 strings y ejecuta 10 verificaciones: comparaciones de propiedades del sistema, un clasificador de lista de bloqueo de valores de propiedades, 3 sondeos de existencia de archivos (`stat`) | found |
| Códigos de hit | solo `0x1092` | `0x564d01`..`0x564d0a` en un hit (`0x1092` = nada encontrado); mezclados en el último campo del blob WASafe, de modo que el token lleva cuál verificación se disparó | found (cableado) |
| Significado de los códigos | | la mitad alta `0x564d` es ASCII "VM": marcadores de VM/emulador detectado | inferred |
| Nombres de propiedades, rutas de archivos, plaintexts del token | cifrados en reposo | siguen cifrados en reposo (dos decodificadores de strings nuevos, 39 strings), no decodificados | unknown |
| Detección de mods/hooks | | nada en la estructura decodificada apunta a Xposed/Frida/archivos de mods; los plaintexts no están decodificados, así que esto no lo descarta | unknown |
| Uso de la palabra de estado por el servidor | | no observable | unknown |
| Clientes GPIA de Play Integrity | | existen `com/whatsapp/integritysignals/waiutils/GpiaLowLatencyClient`, `GpiaSuspendingClient` (prefs `pref_last_gpia_prepare_call_timestamp`, `GPIA_PREPARE_CALL_`); si son nuevos respecto a 49.6 es desconocido | found (presencia) / unknown (novedad) |
| `.rodata` `ro.arch`, `exynos9810` | | el constructor elige una ruta de atómicos sin LSE en Exynos 9810; workaround de hardware, no lógica de seguridad | inferred |

Consecuencia para este reporte: la conclusión de "sin sondeo del entorno del lado del cliente más allá de la telemetría" sigue valiendo para la capa Java, pero la única `libwasafe.so` es ahora un verdadero sondeo de emulador/VM cuya salida se envía al servidor, por lo que la afirmación de §1 "sin verificaciones de root/emulador/Frida/Xposed en `libs.so`" es más débil que en 2.26.41.6 (`unknown` en cuanto a qué lee). Detalles y mecánica: `WA_CLIENT_INTEGRITY.md`.

---

## 4. Consecuencias del lado del servidor visibles del lado del cliente

### 4.1 UI de baneo WFAC

`WfacBanActivity` (`com.whatsapp.waffle.wfac.p191ui`; ruta smali `com/whatsapp/waffle/wfac/ui/`, `smali_classes10`, en 2.27.2.2) lee tres extras suministrados por el servidor y los renderiza; no calcula una razón. Re-verificado en 2.27.2.2: los tres extras `ban_violation_type` / `ban_violation_reason` / `ban_violation_source` se siguen leyendo; la activity además los persiste como prefs `wfac_ban_violation_*` y el cuerpo del reseteo vive en el helper `X/Hy9`:

```java
int violationType   = getIntent().getIntExtra("ban_violation_type", -1);
String violationReason = getIntent().getStringExtra("ban_violation_reason");
int violationSource  = getIntent().getIntExtra("ban_violation_source", -1);
```

| Ítem | Tier |
|------|------|
| `ban_violation_type` / `ban_violation_source` son enteros opacos; no se encontró ningún enum del lado del cliente que los resuelva a causas nombradas (p. ej. "cliente modificado") (2.27.2.2: `X/Hy9.A1d()` solo acota `wfac_ban_violation_source` a 0/1/2, si no -1 (research archive, `found`); sin tabla código->nombre, y las etiquetas del research archive para 0/1/2 no son una causa de "cliente modificado") | found (ausencia) |
| `ban_violation_reason` es un string de texto libre, presumiblemente plantillado por el servidor | found |
| No se encontró ninguna ruta de código que conecte ninguna de las señales de detección de §1–§3 (`is_whatsapp_plus_user`, discrepancia de firma, root, fuente de instalación) con un valor `ban_violation_*` | found (ausencia) |

La máquina de estados de baneo completa, GraphQL (`BizIntegrityQuery`), niveles de confianza y stanzas de fallo XMPP están en [`WA_BAN_SYSTEM_DEEP_EN.md`](WA_BAN_SYSTEM_DEEP_EN.md); este reporte no repite ese contenido. Si el servidor usa alguna de la telemetría de §1 (discrepancia de firma, `is_whatsapp_plus_user`, root) como input de baneo/confianza es **unknown** — es del lado del servidor y no observable estáticamente, la misma conclusión que `WA_CLIENT_INTEGRITY.md` §13.

### 4.2 Restricción de funciones

No se encontró ninguna rama del lado del cliente que deshabilite una función basándose en las señales de §1. La única "restricción" observada en toda la superficie de integridad/mod es el throttling de las propias solicitudes de atestación/token (ab-props, documentado en el reporte de integridad) — no una respuesta a detectar un mod.

---

## 5. Superficie de ataque: qué ataca un módulo de hook (WaEnhancer, `com.wmods.wppenhacer`)

Esta sección describe el otro lado de la frontera — qué hookea dentro del proceso anfitrión un módulo Xposed/LSPosed representativo — para enmarcar lo que la detección del lado del cliente (en su mayoría ausente) necesitaría cubrir. Fuente de evidencia: artefactos que dejó una instalación modificada con WaEnhancer en un directorio de prueba `wa-data-root/` capturado (`Protocols/waenhancer-mod/info.md`), no análisis estático del propio APK de WhatsApp. Tiers según se registraron ahí. Re-verificado en 2.27.2.2 (research archive, grep de smali/assets/Libs, consumer y Business): nada en esta sección cambió; ninguno de los identificadores del mod (`wppenhacer`, `waenhancer`, `ghostmode`, `Unobfuscator`, `StanzaLogger`, `wae_stanzas`, `devtrace_logs`, `hook_config_loaded`, `com_waenhancer`, `MessageHistory.db`, `UnobfuscatorCache`, `hide_seen_messages`) aparece en el 2.27.2.2 original, por lo que los archivos de huella siguen siendo escritos por el mod (`found`, ausencia). No se verificaron la versión propia del mod ni su comportamiento anti-detección. La entrega vía Xposed/LSPosed y "cripto nativa sin tocar" siguen siendo `inferred`. Los ids de clase originales rotan en cada build (p. ej. rollback de sender-key `X/Gsl` -> `X/EfQ`), razón por la cual el mod necesita el Unobfuscator.

| Capacidad | Mecanismo | Tier |
|------------|-----------|------|
| Entrega | Módulo Xposed/LSPosed ejecutándose **dentro** del proceso `com.whatsapp` (no una app separada, no un repack) | found |
| Manejo de ofuscación | "Unobfuscator" en tiempo de ejecución: resuelve los nombres ofuscados de clases/métodos de WhatsApp al iniciar el módulo y cachea los handles resueltos (`UnobfuscatorCache.xml`, `UnobfuscatorCacheStrings.xml`), asociados a la versión propia de WhatsApp de forma que la caché se invalida con la actualización de cualquiera de los dos lados | found |
| Ocultamiento de presencia ("ghost mode") | Hookea métodos relacionados con presencia; el ajuste se guarda en `WaGlobal.xml` (`ghostmode`) | found (artefacto) |
| Anti-revocación / anti-confirmación de lectura | Intercepta las rutas de código de eliminar-para-todos y confirmación de lectura; mantiene copias sombra en sus propios almacenes (`com_waenhancer_message_history.db`, y un `MessageHistory.db` basado en Room — WhatsApp mismo no usa Room para el almacenamiento de mensajes) | found |
| Visibilidad del protocolo en crudo | `StanzaLogger.logStanza(...)` escribe las stanzas XMPP entrantes/salientes en un archivo en texto plano (`wae_stanzas.txt`) — es decir, el módulo intercepta la propia ruta de envío/recepción de stanzas del cliente después de que la capa Noise/E2E ya las descifró | found |
| Registro contable de hooks | Logging de diagnóstico por ejecución de un conteo de hooks (`devtrace_logs/*.jsonl`, `eventType:"hook_config_loaded"`, `payload.hookCount`) | found |
| Límite de alcance | Hookea solo la capa Java/UI; no parece reemplazar la cripto nativa ni el transporte Noise/chatd (store axolotl/Signal, prekeys post-cuánticas, keystore, nativos OHAI/OPAQUE/WAFFLE sin tocar) | inferred |

Leído junto con §3: el cliente original no tiene código que enumere los módulos Xposed/LSPosed cargados, escanee su propia memoria de proceso en busca de trampolines de hook, ni verifique `TracerPid`/`/proc/self/maps` en busca de bibliotecas inyectadas. Lo único que se encuentra entre esta superficie de ataque y la detección es el único sondeo genérico de clase `is_whatsapp_plus_user` (§2), que apunta a una librería de crash-reporting, no a un framework de hooking.

---

## 6. Casos de error / gotchas

| Síntoma | Causa | Nota |
|---------|-------|------|
| `is_whatsapp_plus_user = true` en `wam_daily` sin ningún efecto adicional en el cliente | `org.acra.ACRA` resoluble en el classpath | solo telemetría, por diseño |
| `diagnostic` contiene `nw-wap` / `NW-WAP-1` en contáctanos o reportes de depuración | mismo sondeo ACRA, sink distinto | texto del flujo de soporte, no una compuerta |
| Ninguna razón en la pantalla de baneo WFAC más allá de un código numérico | `ban_violation_type`/`ban_violation_source` no tienen enum del lado del cliente | controlado por el servidor, no se puede resolver estáticamente |
| Buscar "Xposed"/"Frida" no arroja nada | correcto — esta build no contiene detección de frameworks de hooking | no es un vacío de decompilación para estos strings específicos (búsqueda en todo el árbol) |
| Una instalación de WaEnhancer cambia el comportamiento de mensajes/confirmación de lectura sin ningún log del lado de WhatsApp | WaEnhancer hookea la capa Java antes de que la telemetría propia de WhatsApp pueda observar la llamada original | esperado dado el alcance de §5 |

---

## 7. Distinciones clave

| No confundir | Hecho |
|-----------------|------|
| `is_whatsapp_plus_user` vs una lista blanca de clientes mod | un sondeo reflectivo para una clase de librería de terceros; no existe ninguna lista de nombres de paquetes de mods |
| Detección de mods/manipulación (este reporte) vs atestación de cuenta (`WA_CLIENT_INTEGRITY.md`) | problemas distintos: este reporte trata sobre detectar un *binario/runtime de cliente modificado*; el reporte de integridad trata sobre *atestar un dispositivo/clave genuino* ante el servidor — solo se superponen en que ambos son telemetría, no enforcement |
| UI de baneo WFAC (`WfacBanActivity`) vs lógica de decisión de baneo | la activity renderiza códigos/strings suministrados por el servidor; no decide ni calcula una razón de baneo |
| El tap de `StanzaLogger` de WaEnhancer vs romper el cifrado E2E | el módulo lee las stanzas dentro del proceso del cliente ya descifradas; no ataca la criptografía Signal/Noise en sí |
| Telemetría de `safety-net-attestation` / firma / fuente de instalación | estas existen y están documentadas en `WA_CLIENT_INTEGRITY.md`; este reporte no agrega mecánica nueva para ellas, solo indica que ninguna restringe nada |
| "No encontrado" en este reporte | significa ausente del Java/smali/strings decompilados de la build nombrada en esa fila (2.26.41.6, re-verificado en 2.27.2.2 donde se indica); no es una afirmación sobre detección del lado del servidor, que no es observable estáticamente |

---

## 8. Flujo de extremo a extremo

```
[Device boots WhatsApp, possibly under a hook module or with a bundled crash-reporter lib]
    │
    ▼
[Cdt.C4k / C1Z / C10V  (2.27.2.2: X/OXo.CGD / X/Nc7.A01 / X/18P)]  Class.forName("org.acra.ACRA")
    │  success ──► is_whatsapp_plus_user = true ─► wam_daily
    │  success ──► "nw-wap" / "NW-WAP-1" ─► contact-us / debug-report text
    │  (no further branch — nothing reacts to this value in the client)
    ▼
[AbstractC38241gg / C27965CCj  (2.27.2.2: X/1dT / X/JQL, inferred)]  signature self-check → WAM 6251   (see WA_CLIENT_INTEGRITY.md §5)
[CHH]                           install-source flag  → WAM 10255  (see WA_CLIENT_INTEGRITY.md §5.4)
[C00L / Cdt  (2.27.2.2: X/00P)] root / emulator / custom-ROM     → wam_daily  (see WA_CLIENT_INTEGRITY.md §6)
[libwasafe.so Prepare]          VM/emulator probe (2.27.2.2)     → state word in WASafe token (§3.1)
    │
    ▼
[WA telemetry backend]  (server-side use of all of the above: unknown, not observable)
    │
    ▼
[If the server bans the account]
    │  ban_violation_type / ban_violation_source / ban_violation_reason sent as intent extras
    ▼
[WfacBanActivity]  displays the server's values verbatim — no client-side cause mapping
```

```
[Attack surface, other side of the boundary — not WhatsApp code]
[Xposed/LSPosed host process: com.whatsapp]
    │
    ▼
[WaEnhancer module loads] ─ Unobfuscator resolves WhatsApp's classes at runtime
    │
    ├─► hooks presence methods ──────► ghost mode (WaGlobal.xml)
    ├─► hooks delete/read-receipt ───► shadow stores (MessageHistory.db, com_waenhancer_message_history.db)
    └─► taps stanza send/receive ────► wae_stanzas.txt (post-decryption plaintext)
```

---

## 9. Desconocidos

| Pregunta | Por qué es desconocido |
|----------|-------------|
| Si el servidor usa `is_whatsapp_plus_user`, la discrepancia de firma (6251), la fuente de instalación (10255) o los flags de root como inputs de baneo/puntaje de confianza | del lado del servidor, sin tráfico observado |
| Si `org.acra.ACRA` está realmente presente en una build actual de WaEnhancer/GB WhatsApp (es decir, si la única heurística que existe siquiera se activaría con él) | no verificado contra una build de mod en vivo en este pase |
| Mapeo nombrado de razones de baneo para los valores de `ban_violation_type` / `ban_violation_source` | sin enum resuelto del lado del cliente; definido por el servidor |
| Si algún código nativo (`libwhatsapp.so`, `libwasafe.so`) realiza detección de hooks/manipulación más allá de lo que `WA_CLIENT_INTEGRITY.md` ya encontró ausente | las bibliotecas nativas stripped no se retrazaron exhaustivamente para este reporte más allá de la búsqueda de strings en §3; en 2.27.2.2 `libwasafe.so` tiene un verdadero sondeo de strings cifrados (§3.1) cuyos objetivos no están decodificados, por lo que podría incluir rutas de hooks/mods (`unknown`) |
| Qué leen las 10 verificaciones de propiedades/archivos de `libwasafe.so` (2.27.2.2) | los strings se decodifican en tiempo de ejecución, plaintexts no recuperados (requiere portar el decodificador o un volcado del lado del dispositivo) |
| Ids de atributos WAM 6251/10255 y el holder de fuente de instalación `CHH` en 2.27.2.2 | no re-resueltos contra el árbol nuevo |
| Manejo del lado del servidor de una visibilidad tipo `wae_stanzas.txt` interceptada por WaEnhancer (es decir, si el servidor puede distinguir un cliente hookeado de uno genuino a nivel de protocolo) | no observable estáticamente |
