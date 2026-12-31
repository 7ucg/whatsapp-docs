<!-- src-sha1: 7e2bbc1fa501638f657c6b7aa07b68cdef056147 -->
# WhatsApp Beta, Debug and Developer Features — Full RE Report
**Versión:** 2.27.2.2 | **Fecha:** 2026-12-31
**Alcance:** Funciones beta, debug, de desarrollador, internas (empleados/dogfood), test/mock, de diagnóstico y aún no lanzadas en `com.whatsapp` (consumer) y Business `com.whatsapp.w4b` 2.27.2.2: mecanismos de activación (AB props, prefs, intents, propiedades del sistema, gates de build), catálogo verificado de funciones, funciones que existen pero están apagadas, diferencias consumer vs Business, canal beta y expiración del build, trampas, límites

---

## 1. Resumen

Barrido estático de dos builds (consumer `AppShell`, Business `SmbAppShell`, ambos 2.27.2.2, árboles apktool). Pregunta: qué funciones beta/debug/developer/internal/test/diagnostic/dark existen en el código, qué las controla y cuál es el valor por defecto compilado. Fuente: research archive `Etc/dev-beta-features-2.27.2.2/` (13 barridos por ángulo, 349 claves de función, 240 verificadas en profundidad en 40 grupos; donde el barrido y el archivo profundo discrepan gana el profundo). No se ejecutó nada en un dispositivo ni en un servidor: ninguna fila es `tested`.

### 1.1 Respuestas cortas

| Pregunta | Respuesta | Tier |
|---|---|---|
| ¿Build depurable? | No. `android:debuggable="false"` en ambos manifests, sin `android:testOnly` | found |
| ¿Códigos secretos del marcador? | Ninguno. Cero filtros de intent `android_secret_code` / `SECRET_CODE` en ambos manifests | found |
| Flags de tipo de build | La clase del harness de Meta `com.facebook.endtoend.EndToEnd` registra `isDebugBuild`, `isPerfTestBuild`, `isE2EBuild`, `isInternalBuild`, `isSapienzBuild`, `isLionheadBuild` todos en false ("Not debug build" al arrancar) | found |
| ¿Qué activa las superficies live de desarrollador/internas? | AB props entregados por el servidor: código numérico a través de un único resolver, valor compilado por defecto casi siempre `false`. Nada del lado cliente los cambia en una instalación normal | found (mecanismo), unknown (valor del servidor por cuenta) |
| Hub de debug interno de Meta | Eliminado. `DebugToolsActivity`, pantallas de debug de Wamo, hub de dogfooding WAMO, `com.whatsapp.debug.*` existen solo como manejadores de menú o puntos de lanzamiento; las clases no están en ningún dex de ninguno de los APK | found |
| Hooks inertes | Prefs, extras de intent, archivos marcador y propiedades del sistema que el código release lee pero que nada en la app escribe. Solo se pueden cambiar con acceso al almacenamiento privado de la app o a la shell del dispositivo | found (lectores, sin escritor), unknown (escritores dinámicos/JNI) |
| ¿Canal beta? | Sí. Constantes `release_channel=beta`, `app_build=beta`; Acerca de muestra "Version 2.27.2.2 (Beta)"; expiración compilada 2027-02-01 06:05:08 UTC (Business 06:06:54), 47 días después de la hora de build | found; pista beta de Play inferred |
| Opt-ins para el usuario | Ajustes > "Early access to features" (grupo Oxygen `wa_public_beta`, AB 22039, funcional solo en consumer) y una fila interna "Join Beta" / "Become a dogfooder" (AB 22822). Ambas ocultas por defecto | found |

### 1.2 Clases de función

| Kind | Significado |
|---|---|
| debug UI | Pantalla, overlay, elemento de menú o gesto para desarrolladores |
| internal row | Fila de empleado/dogfood dentro de una pantalla normal |
| beta program | Opt-in, sesión de QA o marcador de canal |
| dev tool | Override local o herramienta |
| endpoint override | Selecciona staging/tier/host |
| test hook | Pref, extra, archivo o propiedad leída por código de test |
| build gate | Hecho de compilación o de manifest |
| diagnostic | Logging, reporte de bugs, crash/ANR |
| dark feature | Código de producto entregado, apagado por defecto |
| mechanism | Infraestructura de la que dependen otras filas (no es una función en sí) |

### 1.3 Reglas de evidencia de este reporte

- Tiers según `IMPORTANT.md`: `found` = leído en smali/res/manifest/strings nativos citados; `inferred` = razonado a partir de hechos found; `unknown` = no determinado. "found (code), inferred (audience)" = ruta de código leída, a quién va dirigida es razonado.
- "Default" = valor compilado por defecto (tabla consumer `X/07U`, Business `X/07H`; idénticas en valores salvo el código 45720). El valor live del servidor por cuenta es `unknown` para todo AB prop.
- Los nombres de AB props provienen del catálogo legacy 2.26.35.8 unido por código numérico; solo el 43.7% de los códigos tiene nombre, los nombres son `inferred` para 2.27.2.2, los códigos son `found`.
- "Absent" en smali = sin coincidencia de `rg`; no se excluye el acceso dinámico o JNI, así que la ausencia es `unknown`, no false.
- Las libs nativas de Business están empaquetadas en el superpack `libs.so` y no se desempaquetaron: toda afirmación del lado nativo de Business es `unknown`.
- Los ids ofuscados (`X/07T`, ...) son punteros de 2.27.2.2 resueltos en este build y rotan por build. Handles estables: strings, claves de pref, nombres de manifest, códigos AB.
- Este reporte describe cómo está controlado el código. No es un método para eludir bans, autenticación, atestación ni protecciones del lado del servidor.

---

## 2. Mecanismos de activación

### 2.1 AB props y MobileConfig (el interruptor principal)

| Parte | Detalle (2.27.2.2) | Tier |
|---|---|---|
| Resolver | Consumer `X/07T` (abstracta) con subclase `X/07U` que contiene cinco mapas de valores por defecto compilados; Business `X/07G` con `X/07H`. Lecturas tipadas: `A1J(code)` bool, `A0n` int, `A0v` string, `A13` JSON, `A0l` float | found |
| Almacén local | Archivo SharedPreferences `ab-props`, una clave por código decimal. Gana el valor almacenado, si no el valor compilado por defecto (orden exacto de fallback dentro de `X/07T.A08` no comprobado) | found |
| Ruta de escritura del servidor | IQ `get` en el namespace `abt` con un hash, escrito por el refresco (`ab_props:sys:refresh`) | found |
| Rollback por crash-loop | Dos recuperaciones sobre un contador de crashes: archivo almacenado restaurado en 5, un paso adicional en 10 | found |
| Forma de la tabla de defaults (consumer) | 24,599 códigos: bool 19,404 (1,614 `true`, 17,790 `false`), int 3,898, string 929, JSON 184, float 184. 50 props con KILL/KILLSWITCH en el nombre legacy tienen por defecto `true` | found |
| Descriptores tipados | Llevan un default de producción y uno de debug; el default de debug difiere del de producción en 1,108 props (Business 1,118) pero el slot de debug nunca se lee en release: datos muertos | found |
| Hash anti-manipulación | `X/19R` hashea `ab-props` (excluyendo las claves `ab_props:`, `prop_override:`, `mc_expo:`) y lo guarda cifrado; sin UI | found (nivel barrido) |
| Esto no es un override de desarrollador | Las prefs `ab-props` son la caché de valores asignados por el servidor | found |

**Props de identidad que desbloquean ramas "internas"** (todos con default `false`, asignados por el servidor; nombres `inferred`):

| Código | Hex | Nombre legacy | Controla (se encontraron sitios de lectura de 1777 y 2945; efectos del resto inferidos por los nombres) |
|---|---|---|---|
| 1777 | 0x6f1 | IS_META_EMPLOYEE_OR_INTERNAL_TESTER | Interruptor maestro: fila del tier Private Processing (TEE) y diálogo de función interna, ruta de bug-bash y precarga de sesión, variante interna de reporte de bugs |
| 2945 | 0xb81 | IS_INTERNAL_TESTER | IQ de override de país del servidor de pagos |
| 1570 | 0x622 | IS_META_EMPLOYEE | Ramas de empleado |
| 12978 | 0x32b2 | IS_EMPLOYEE_ACCOUNT | Extras en la subida de debug-info |
| 13886 | 0x363e | WAMO_IS_INTERNAL_TESTER | Ramas internas de WAMO (el hub en sí está eliminado) |
| 549 | 0x225 | BLOKS_IS_EMPLOYEE_ANDROID | Ramas de empleado de Bloks |

Muchas lecturas son solo etiquetas enviadas a servidores, no gates de función (efectos inferidos).

**Tabla de overrides de MobileConfig.** El `MobileConfigOverridesTableHolder` de Meta (JNI `mobileconfig-jni`) carga al iniciar un archivo local de overrides por parámetro si existe (`hasOverridesFile()`; overrides de bool/int/string/experiment). Sin escritor en la app, sin archivo en una instalación normal, gramática y ubicación no decodificadas; comprobación nativa confirmada solo en la lib consumer (found; gramática unknown).

**Las variantes de bug-bash y el enlace `override-abprops` son inertes.** La sesión de bug-bash puede llevar `variants` de AB props, pero el aplicador es un stub eliminado (§6.3). El host `override-abprops` se reconoce y se despacha a la ruta 0x9a, un `finish()` sin efecto; no existe ningún parser.

### 2.2 Rutas de override locales (no AB props)

| Ruta | Dónde | Efecto | Escritor en release | Tier |
|---|---|---|---|---|
| Pref `pref_tee_tier_override`, archivo `tee_prefs` | Consumer `X/0u9`, Business `X/0tu` | Tier de Private Processing PROD o STAGING (DEBUG filtrado) | Fila de ajustes de Private Processing (visible solo con AB 1777) y el diálogo de confirmación "Internal Feature" | found |
| `pref_tee_debug_config_overrides(_enable)` | Manejadores de peticiones TEE | Overrides de petición/config de debug | ninguno encontrado (solo lectores; los elementos de menú que la escribían nunca se crean) | found |
| `aura_flags_prefs`, claves `flag_override_<AB code>` | Hoja Aura Flags | Override por beneficio del gating de Aura | La propia hoja, accesible solo con AB 0x63c7 == 16767 | found |
| Archivo `<filesDir>/debug_chat_host` (String serializado) | Consumer `X/1TP`, Business `X/1Sp`, leído en cada conexión de chat | Sobrescribe el host del chat | ninguno | found |
| `labyrinth_debug` / `debug_toasts_enabled` | Stack Labyrinth (consumer) | Toasts de debug | ninguno | found |
| `pref_dogfooding_enabled`, `pref_mocking_enabled`, `payments_sandbox` | `com.whatsapp_payment_preferences` | Override de país soportado en pagos; parámetro sandbox `payment_dev_cycle=dev` | ninguno | found |
| `voip_prefs` / `debug_force_show_codec_avatar_consent` | UI VoIP | Fuerza la pantalla de consentimiento de codec-avatar | ninguno | found |
| `mock_acs_reqeust` (sic) | Intercambio DI | Proveedor de peticiones mock (significado de "ACS" inferido) | ninguno | found / inferred |
| `pref_skip_cert_verification` | RA-TLS (libohai) | Leído y descartado; flag nativo trazado a ctx+0xab2; no es un bypass activo en este build | ninguno | found |
| Business `ae_precheck_debug_override_ineligible`, claves de `maiba_onboarding_prefs`, pref de retardo de omisión de BBPro | Prefs de Business | Fuerzan elegibilidad / cadencia / retardo de omisión | BBPro: ids de menú ocultos 100+ en `PremiumMessagesMainActivity`; el resto ninguno | found |
| `debug_afi_bypass_server_eligibility` | WAMO / AFI | Neutralizado por el kill switch AB 0x72bc (29372, default `true`) | ninguno | found |
| IQ de servidor `get-country-override` | Init de pagos `X/Jv5` | Override de país de pagos | servidor, solo cuando AB 2945 es true | found |

### 2.3 Intents y deep links

| Entrada | Destino | Gate | Estado | Tier |
|---|---|---|---|---|
| Forma de path de una URL `bugbash` de un segmento (`feature_id`, `feature_name` obligatorios; `variants`, `min_versions`, `category` opcionales) | Ruta 0xEA de `DeepLinkActivity`, persiste una sesión de bug-bash | Cuenta en el dispositivo y AB 1777 | Funciona solo para cuentas de internal-tester; la forma de manifest `whatsapp://bugbash` está muerta (el clasificador no devuelve ruta, el manejador descarta ese esquema) | found; forma de enlace web inferred por el filtro autoVerify |
| `whatsapp-consumer://override-abprops`, `whatsapp-smb://override-abprops` | Ruta 0x9a | ninguno | Reconocido, `finish()` sin efecto; no se puede aplicar ningún valor AB | found |
| `wajest://test?action=jest_auto_login` | Builders en menús de `RegisterPhone` / logout | n/a | Sin esquema `wajest` ni `JestE2EDeepLinkActivity` en ningún manifest: inerte | found |
| `whatsapp-smb://biz-ai-hub/review-chats?...&mock_scenario=...`, `/appointments/mock` | Rutas mock de Maiba | Solo Business, gates de Maiba de Business | Rutas de datos mock, apagadas | found |
| `whatsapp://caravan`, `whatsapp://smartglasses`, enlaces `incognito`, enlace de code-linking (nonce `adl_deep_link_nonce`) | Enlaces de producto en preparación | AB por función | Apagado (caravan termina mientras el gate está apagado) | found |
| Activities solo con intent explícito (sin filtro, no exportadas) | `BackupDebugActivity`, `ManagedAccountDebug*Activity`, `DogfooderDiagnosticsActivity`, `InAppBugReportingActivity`, Business `com.facebook.react.devsupport.DevSettingsActivity` | ninguno | Sin launcher en el código (ausencia found; inicio dinámico no excluido) | found |
| Exportadas pero con comprobación del llamador | `WhatsAppBugReportingBridgeActivity` (sin filtro), `InstrumentationAuthActivity` / `InstrumentationService` | Lista de llamadores de confianza de Meta (firma/paquete) | Invocables solo por paquetes de la lista permitida firmados por Meta | found |
| Extras de intent / args de fragment sin builder en la app | `debug_shared_device_prototype` (más AB 0x8669), `debug_force_smb_intro`, `extra_debug_skip_server_call` (graduación PMA, consumer), `skip_device_binding` | extra presente | apagado | found |
| Tabla de rechazo de deep links | Tabla de 81 casos de motivo de rechazo de `DeepLinkActivity`, gate AB por enlace; el nuevo resolver "DFA" se prueba primero, el switch legacy como fallback | por enlace | mecanismo | found |

### 2.4 Propiedades del sistema, archivos marcador, entorno

| Nombre | Leído por | Efecto | Requiere | Tier |
|---|---|---|---|---|
| `fb.running_e2e`, `persist.fb.running_e2e` (propiedad Android o Java == "true") | `EndToEnd.isRunningEndToEndTest`, `X/08m` | Modo de test de Meta: compra mock, claves de proxy E2E, omisión de recolección de edad, inyección de cabeceras | escritura de propiedad privilegiada | found |
| `files/allow_config_load` (archivo regular propiedad de root) + `files/e2e/config.json` con objeto `systemproperties` | `EndToEnd.<clinit>` | Establece propiedades Java antes de que nada las lea | archivo marcador propiedad de root | found |
| `fb.e2e.webdriver_config` (Java) | Builders de peticiones GraphQL | Añade la cabecera `X-FB-E2E-Config` | modo E2E, valor no vacío | found |
| `wa.e2e.isAgeCollectionE2ETest` (Java) | Manejadores de registro | Omite el paso de recolección de edad (enlace `supports_paa=1` inferido) | Propiedad Java + modo E2E | found |
| `wa.e2e.injectSyntheticPcm` | `JNIUtils.getE2eInjectSyntheticPcm` | Flag nativo `e2e_inject_synthetic_pcm` (efecto nativo desconocido) | propiedad | found (Java), unknown (nativo) |
| `debug.wa.parallel_export_override` | Exportador de migración de chats | `1`/`true` fuerzan exportación paralela por chunks, otro valor no vacío fuerza secuencial, sin definir sigue AB 0x77cf (30671) | shell/root | found |
| `debug.wa.osmosis_override` | `X/NnG` | Fuerza/niega la disponibilidad de transferencia de datos a nivel de SO de iOS a Android | shell/root | found |
| Propiedad de hostname fwdproxy de TEE | `TeeTigonHttpClient` | Enruta el tráfico OHTTP/TEE por un host proxy, consultado solo dentro del modo E2E | modo E2E + propiedad | found |
| `debug.fbsystrace.*`, `fb.enable_class_coverage`, `fb.throw_on_class_load`, `fb.running_sapienz`, `fb.report_source=jest_e2e` | Clases de infraestructura de Meta | Tracing, logging de cobertura de clases, marcadores del harness | propiedad | found |
| Entorno nativo `GLOG_*`, `FB_UNWIND_*` | libglog / libfbunwindstack | Verbosidad/directorio de logs | entorno del proceso; la app nunca llama a `Os.setenv` | found (nivel barrido) |

Nota de plataforma (inferred): establecer propiedades del sistema o editar prefs privadas de la app requiere acceso a nivel de shell/root. Son hooks de infraestructura de test, no funciones de usuario.

### 2.5 Gates de build, manifest e identidad

| Gate | Hecho | Tier |
|---|---|---|
| Flags de aplicación | `debuggable=false`, sin `testOnly`; consumer `gwpAsanMode` 1 en API 31+ (Business `default`); `hasFragileUserData`; consumer `largeHeap` false, Business true | found |
| Sin `BuildConfig` | Ninguna clase `BuildConfig` a nivel de app en ninguno de los árboles; el tipo de build se expresa mediante literales de string y las constantes del harness | found |
| Marcadores beta | `app_build=beta`, `release_channel=beta`, `app_version=2.27.2.2` en el mapa user-info de experimentación (`X/NZZ` consumer, `X/Fxc` Business con `platform=smba`); string de Acerca de "Version %s (Beta)"; telemetría `app_is_beta_release` | found |
| Gate del instalador | La factoría de providers compara el paquete instalador con Google Play en cada instalación | found |
| App marcador de Meta | El paquete instalado `com.meta.testing`, firmado con una clave de Meta fijada y con meta-data `com.meta.testing.group`, alimenta el grupo de experimento | found (código), unknown (dispositivo) |
| Confianza de wearable firmado en debug | La confianza del paquete `stella_debug` y el fallback de servidor de debug de `SocketClientTransport` requieren que el propio WhatsApp esté firmado con una clave de desarrollo | found |
| Compañero de test de Play Billing | Ruta de librería (billing-eap) usada solo si el meta-data de la app `enableBillingOverridesTesting` es true; meta-data ausente en ambos manifests: muerto | found |
| Fallback de dex de Exopackage | Dos hooks de exopackage de Buck en el cargador de dex; la primera búsqueda debe fallar, aquí no falla | found |
| Experimentos GK de Dextricks | 35 constantes que nombran switches del cargador de dex/ART (p. ej. `disable_dex_verifier`), archivos marcador/GK | found |
| Comprobación de cert DCC en debug | AB 23916 (0x5d6c) `ANDROID_DCC_CERT_CHECK_ON_DEBUG_ENABLED`, default `true`, sin lector Java (inerte) | found |
| Network security config | Idéntica byte a byte en ambas apps: `base-config` con cleartext permitido, anclas de confianza `system` y `user` (entrada user con `overridePins="true"`); domain-configs de `facebook.com`, `instagram.com`, `jiomart.com`, `hatch-api.meta.ai` con cleartext apagado; `whatsapp.com`, `whatsapp.net`, `wa.me`, `wl.co` llevan un conjunto de 22 pines. Que el conjunto de pines herede las anclas base es inferido por las reglas de la plataforma. El mismo bloque está presente en 2.25.20.83, ausente en 2.24.1.71. Rige solo los stacks HTTP de la plataforma; el socket Noise/chatd no está cubierto (inferred). Lectura estática, no se observó tráfico | found / inferred |
| Heurísticas de identidad (lado cliente, solo mecanismo) | El worker de subida QPL etiqueta `is_employee` / `is_tester` (identidades de estilo ficticio-555 y de dominio interno); el filtro de contactos descarta contactos que parecen de staff cuando AB 20700 está activo; la capa de passkeys trata de forma especial un patrón de número de prueba | found |

### 2.6 Gestos y elementos de menú ocultos

Sin códigos de marcador. Los gestos alcanzables están todos controlados por AB:

| Gesto / elemento | Gate | Tier |
|---|---|---|
| Sacudir el teléfono (rage shake) | AB 0x1128 (4392) interno; AB 0x278f (10127) público más pref de usuario | found |
| Pulsación larga en una nota de voz | AB 0x21b8 (8632) y AB maestro de transcripción 0xb4a (2890) | found |
| Pulsación larga en una fila de lista del design-system | AB 0x1eac (7852) más atributo de layout por fila (puesto en 219 de 792 filas) | found |
| Desbordamiento del visor de estados "Media Quality" | AB 15770 | found |
| Desbordamiento de ajustes de backup de chats "Backup Info" | AB 0x8ac5 (35525), no bajo Sapienz | found |
| Desbordamiento de Aura "Aura Flags" | AB 0x63c7 (25543) igual a 16767 | found |
| Manejadores de `menuitem_debug_new`, `menuitem_wamo_afs_dogfooding_hub`, `menuitem_psp_test_tool`, Business "Email Debug logs" | Productor de menú o binding DI (0x21f) ausente | found |

---

## 3. Catálogo de funciones (verificado)

Una fila por función distinta; las entradas duplicadas de archivos profundos están agrupadas. **APK:** C consumer, B Business.

### 3.1 Superficies de debug en la app y filas internas

| Feature | Kind | APK | Qué hace | Cómo se activa | Default | Tier |
|---|---|---|---|---|---|---|
| Backup Info (`BackupDebugActivity`) | debug UI | C+B | Informe de solo lectura: AB props, estimación del tamaño de backup, estado del banner de almacenamiento, copiar al portapapeles | Elemento del menú de ajustes de backup de chats, AB 0x8ac5 | off | found |
| Acciones "[Debug Only]" de transcripción PTT | debug UI | C+B | Pulsación larga en nota de voz: borrar transcripción, transcripción de debug, modo solo manual para notas largas | AB 0x21b8 Y AB maestro 0xb4a | off | found |
| Panel de debug de elementos de lista WDS | debug UI | C+B | Panel de debug por pulsación larga en filas del design-system | AB 0x1eac Y atributo por fila | off | found |
| Línea de debug del ranker de audiencia de estados | debug UI | C+B | Cabecera de debug en el selector de audiencia de estados | AB 0x52b1 (21169) | off | found |
| Elementos de menú de debug por superficie | debug UI | C+B | Un elemento live "Media Quality" en el visor de estados; otros 7 elementos de debug solo con manejador | AB 15770 | off | found |
| Overlay de debug de vídeo (`FbVideoDebugDialog`, reproductor Hero) | debug UI | C+B | Overlay de texto con internals del reproductor | AB 20031 (0x4e3f) | off | found |
| Indicador de grupo interno | internal row | C+B | Insignia "INTERNAL" bajo el nombre del grupo | AB 18109 (0x46bd) Y flag por grupo en el objeto del grupo | hidden | found |
| Elevación de logs ARCI / Hera | diagnostic | C | Sube la verbosidad de logs del stack del wearable (`com.meta.wearable.warp`), inicia logging periódico de estadísticas de conectividad; sin UI (la etiqueta "debug view" es un error de nomenclatura) | AB 9245 (0x241d), leído en tres sitios | off | found |
| Hoja Aura Flags y simulación de suscripción | dev tool | C+B | Override local de flags de beneficios de Aura (WhatsApp Plus / Meta One); "WA+ Simulation Mode" | El menú requiere AB 0x63c7 == 16767; la simulación requiere AB 26086 (0x65e6) | off | found |
| Fila "internal features" de Private Processing y diálogo de confirmación | internal row | C+B | Fila de ajustes que pone el override de tier TEE en STAGING; diálogo de confirmación solo para empleados | AB 1777; el diálogo además requiere ausencia de override de tier, ToS del grupo AI TEE, bot de Meta AI en el grupo | hidden | found |
| Fila interna "Log out" (más variante legacy "[Internal][Old]") | internal row | C+B | Ajustes > Cuenta cerrar sesión con diálogo de conservar o borrar | AB 16405 (0x4015) true y AB de logout primario 28385 false; fila legacy cuando 28385 está apagado | hidden | found |
| Icono de reporte de calidad de Meta AI | internal row | C+B | Icono de bug en la barra de título / barra de acción del side-chat que abre el formulario interno de bugs con un flag de Meta AI | AB 23833 (0x5d19) / 0x5ad9 (23257) | off | found |
| Override de país del servidor (pagos) | internal row | C+B | `PaymentsCountryManager` pide al servidor un override de país | AB 2945 | off | found |
| Dogfooding interno de búsqueda de negocios | internal row | C+B | Override de forzado a on para la superficie de negocios en la búsqueda global | AB 6743 (0x1a57); token string opcional 6744, blocklist 6777 | off | found |
| Quitar empleados de las sugerencias | internal row | C+B | Filtra contactos que parecen de staff del ranking de sugerencias | AB 20700 (0x50dc) | off | found |
| Linking de instrumentación con gate de dogfood | internal row | C+B | Gates de línea de producto de la `InstrumentationAuthActivity` exportada (registro del compañero de smart-glasses, CRSC v3 / QR) | AB del servidor más llamador de confianza firmado por Meta que envía los extras `device_type` / `pairing_mode` | off | found (gates), inferred (propósito) |
| Assets de dogfood de emojis animados | test hook | C+B | Ids alternativos de assets de animación para mensajes de solo emoji | AB 12495 (0x30cf); sin UI ni comprobación de build | off | found |
| `SAVE_CAPTURE_INTERNAL` | internal row | C+B | La tarea de foto de cámara guarda las capturas en un destino interno | Solo AB 401; sin comprobación de build ni de empleado | off | found |
| Pestañas "[Debug Only]" Feed/Goals de Hatch | debug UI | C+B | Pestañas y pantallas de debug (`HatchFeedActivity`, `HatchGoalsActivity`) en la info del chat del agente Muse | `isEnabled()` fijado en false: no se puede activar | off | found |

### 3.2 Reporte de bugs y diagnóstico

| Feature | Kind | APK | Qué hace | Cómo se activa | Default | Tier |
|---|---|---|---|---|---|---|
| Stack de reporte de bugs en la app | internal row | C+B | `InAppBugReportingActivity`, `BugReportingCategoriesActivity`, `WAAIBugReportingActivity`; variante interna (categoría "fishfooding", switch "feature in development"), rage shake, workers de subida, mutación MEX de envío | Interno: AB 2090 (0x82a) + 18303 (0x477f); rage shake 4392 / 10127 (+ 19892 variante de bottom-sheet); entrada de Ayuda AB 18302; bloqueo offline AB 18501 (default `true`) | off | found (código), inferred (audiencia) |
| Puente de reporte de bugs entre apps | dev tool | C+B | La `WhatsAppBugReportingBridgeActivity` exportada sube logs de WhatsApp para apps first-party de Meta | Intent explícito más comprobación de llamador de confianza de Meta | invocable solo por llamadores de la lista permitida | found |
| Grupo "Share logs" de Ayuda | diagnostic | C+B | Filas ocultas de Ayuda: compartir logs recientes (10 min, 2 h), todos los logs, rango personalizado | ViewStub oculto; gate AB | off | found |
| `DogfooderDiagnosticsActivity` | diagnostic | C+B | Lista en el dispositivo de eventos de tipo ghost-view/crash más envío de reporte (prefijo "[DogfooderDiagnostics]") | Sin launcher y sin escritor de eventos en el código | dormant | found |
| Almacén de debug de Labyrinth | dev tool | C | Toasts de debug y toggles AB 40520/40521 para el stack Labyrinth (sincronización/backup de mensajes); ruta de mensaje de prueba compañera en `LabyrinthJniBridge` | Archivo de prefs `labyrinth_debug`, clave `debug_toasts_enabled`; sin escritor | off | found |
| Params debug/mock de VoIP | test hook | C (nativo) | Campos de struct nativos con semántica debug/mock (logging verboso, log de decisión FEC, series temporales) | Entrega desde voip_settings del servidor inferida; lib de Business empaquetada | off | found (strings), inferred |
| Taps de captura de llamadas VoIP, acondicionador de red, prefs de build de debug | diagnostic | C+B (nativo C) | Java tiene el lado receptor de un volcado de media (RAW_CAPTURED, OUTGOING_ENCODED, ...); los getters del acondicionador son stubs nativos; los stubs `getDebugVoipRecord*` devuelven false | Dirigido por nativo/servidor; sin disparador Java | off | found |
| Layout de overlay de debug de llamadas, overlay de debug del motor AR, hooks de prueba de crash de Breakpad, exports JNI huérfanos | debug UI | C+B | Layouts/nativos sin llamador Java (`cycleDebugOverlaySetup`, `panicInRust()`, `sigsegvInRust()`) | Ninguna: argumentos constantes en off, sin inflater | dead | found |
| Ids de clave de debug de transparencia | test hook | C+B | Ids de clave de libtransparency `odml_debug`, `odml_staging`, `fa_job_debug` como strings de política a `nativeVerifyTransparency` | String de política; se usa la política de prod | prod | found |

### 3.3 Overrides de endpoint, tier y entorno

| Feature | Kind | APK | Qué hace | Cómo se activa | Default | Tier |
|---|---|---|---|---|---|---|
| Selección de tier TEE | endpoint override | C+B | El enum PROD / STAGING / DEBUG selecciona los endpoints de Private Processing; DEBUG no seleccionable por UI; 16 políticas de cliente OHAI (`WaTeeTLSSession`) | `pref_tee_tier_override` + AB 1777 | PROD | found |
| Asignación de tier de clúster TEE | mechanism | C+B | La acción de app-state `teeClusterAssignmentAction` (campo 103) lleva id de clúster, clave, string de tier; el override local es solo STAGING | Acción sincronizada | PROD | found |
| Overrides de config de debug TEE, ajustes internos de incognito | dev tool | C+B | Overrides locales de la config del cliente TEE; activity de ajustes internos de incognito de Meta AI | Interruptor maestro más lista/diálogo; sin escritor para la pref de override | off | found |
| Políticas de staging OHAI, entornos de la allow-list de chips de Hatch | endpoint override | C (nativo) | Tabla de políticas de libohai con entradas de staging; nombres de entorno para `HatchChipAllowlistVerifier` en libwhatsappmerged | Selección de tier / config nativa; libs de Business empaquetadas | PROD / unknown | found (strings) |
| Propiedad fwdproxy de TEE, claves de proxy Tigon E2E | endpoint override | C+B | Host proxy para el cliente HTTP Tigon usado por el tráfico OHTTP/TEE | Solo dentro del modo E2E (corregido respecto al barrido) | off | found |
| Endpoint de staging de Voice TEE | endpoint override | C+B | `VoiceTeeHttpSignalingHandler` puede apuntar a un endpoint de staging | String guarda, con gate de tier/E2E | off | found |
| Archivo `debug_chat_host` | endpoint override | C+B | Sobrescribe el host del chat en cada conexión | String serializado en `<filesDir>` (requiere escritura en datos de la app) | absent | found |
| Subdominio sandbox de RN Relay | endpoint override | B | `RelayAPIConfigModule.setSandbox("<label>")` cambia el host GraphQL a un subdominio sandbox | Llamada desde JS; llamadores desconocidos | off | found (método), unknown (llamadores) |
| RP de passkey sandbox de Pix, stub sandbox de `RequestStream` | endpoint override | C+B | Constantes de relying-party sandbox en `PixNativePaymentsEnabler`; stub Java de la selección sandbox del cliente realtime | Constantes / stub | off | found |
| RP de passkey dev para números de prueba | test hook | C+B | Devuelve un id de relying-party WebAuthn dev cuando la identidad de la cuenta coincide con un patrón de número de prueba (solo mecanismo) | Patrón de identidad de la cuenta | RP de prod para cuentas normales | found |
| Tabla de overrides de MobileConfig | mechanism | C+B | Ver §2.1 | Archivo; sin escritor en la app | off | found |

### 3.4 Hooks de test y harness

| Feature | Kind | APK | Qué hace | Cómo se activa | Default | Tier |
|---|---|---|---|---|---|---|
| Harness `EndToEnd` de Meta | test hook | C+B | Flags de modo, cargador de config, overrides de test; 13 clases que lo referencian; flags de tipo de build plegados a constantes | Propiedad `fb.running_e2e`, o marcador propiedad de root + `e2e/config.json` (§2.4) | off | found |
| Efectos del modo E2E | test hook | C+B | Compra in-app mock (`is_mock_purchase`), omisión de recolección de edad, cabecera `X-FB-E2E-Config`, flag PCM sintético. La allow-list `X/TAS` que podría hacer `proceed()` ante errores SSL nunca se rellena (la rama parece inalcanzable); la señal de tamaño de payload de Bloks se suprime, no se activa, con E2E | Modo E2E (§2.4) | off | found |
| Deep links Jest E2E, flag Jest de reonboarding Coex | test hook | C+B / B | Builders `wajest://` sin esquema ni activity; rama de fallo de test de `CoexAutomaticReonboardingManager` de Business | Inerte; AB 22984 (0x59c8) | inert / off | found |
| Hooks de test E2E de MobileConfig, `REG_HTTP_MOCKING_ENABLED` | test hook | C+B | `sessionbasedMcE2ETestValues`, lectura de test de prereg; AB 4126 solo tiene entrada en la tabla de defaults y mapeo (sin lector) | AB 0x7237 (29239) etc.; sin comprobación de build | off | found |
| Compañero de test de Play Billing | test hook | C+B | Cliente de override de Billing Lab | Meta-data `enableBillingOverridesTesting` (ausente) | off, dead | found |
| App marcador `com.meta.testing`, confianza `stella_debug`, Exopackage, GK de Dextricks | test hook | C+B (stella C, parcialmente B) | Ver §2.5 | App marcador / build firmado con clave dev / archivos GK | off | found (código), unknown (dispositivo) |
| Overrides por propiedad `debug.wa.*` | test hook | C+B | Disponibilidad de Osmosis y forzado de exportación paralela de chats (lector reflectivo de `SystemProperties` `X/05i`) | Propiedad shell/root | unset | found |
| Bundle de prefs/extras de debug ocultos | test hook | C+B | `debug_force_smb_intro`, `debug_afi_bypass_server_eligibility`, `debug_key_validity_ms` (muerto), `debug_simulate_new_years_day`, prototipo de dispositivo compartido (+AB 0x8669), consentimiento de codec-avatar, `skip_device_binding`, pref forzada de FAB de Muse, `extra_debug_skip_server_call` (C), `psp_test_tool_enabled` (C) | Prefs/extras/archivos con una lectura cada uno, sin escritor | off | found |
| Dogfood/mocking y sandbox de pagos | test hook | C+B | `pref_dogfooding_enabled` / `pref_mocking_enabled` override de país soportado (pertenecen a la familia de elegibilidad de pagos `X/15n`), `payments_sandbox` añade `payment_dev_cycle=dev` | Prefs, sin escritor | off | found |
| Herramientas de test de UPI India | dev tool | C (B solo id de menú) | Herramienta de test PSP, entorno de pago de facturas, props de omisión de prechecks | Requiere código que añade menús, que está ausente; AB props | Herramienta PSP off; pago de facturas prod; skip-prechecks on | found |
| Prop de menú de debug de Garmin WAG | test hook | C (Java) | `wag_enable_debug_menu` es un booleano del conjunto de props de periférico devuelto a la app del reloj | Decide la tabla de reglas nativa | off | found / inferred |
| `MockRawAudioSource/Sink` de Hera, fallback de `SocketClientTransport` | test hook | C | Audio mock en el stack del wearable dentro de libsmartglasses-bundle; servicio de socket de servidor de debug | Sin otro llamador / WhatsApp firmado con clave dev | off, dead | found (sonda), inferred |
| Campos de petición mock/load-test de Aletheia | dark feature | C+B | `AletheiaRequest` lleva `mockSoteriaLookup`, `loadTestQps`, `loadTestRunningPeriodInSec`; ningún código cliente los rellena | ninguno encontrado | unknown | found (nivel barrido) |

### 3.5 Eliminado, muerto o inerte (presente solo como strings, manejadores o recursos)

| Feature | APK | Estado | Tier |
|---|---|---|---|
| `DebugToolsActivity`, pantallas de debug de Wamo (incl. `WamoStatusDebugActivity`), hub de dogfooding WAMO (`wamo_dogfooding_hub_prefs`), registro de prefs del debug drawer, `com.whatsapp.debug.*` | C+B | Clases ausentes de los 16 archivos dex de cada APK; permanecen puntos de lanzamiento y manejadores de menú (`RegisterPhone`, `RegisterName`, menús de Contactos/Inicio, un clic en burbuja "BCall" que hace un `startActivity` sin guarda sobre una clase ausente) | found |
| `ManagedAccountDebug*Activity` ("Debug Connections", prueba de autenticación por passcode) | C+B | Presentes, sin launcher; solo intent explícito | found |
| Fila "[Internal] Debug" de Ajustes | C+B | ViewStub nunca inflado | found |
| Recursos de debug huérfanos (layout de overlay de llamada, "[Internal] Set location to Colombia", herramientas "[DEBUG]" de stickers, controles de zoom) | C+B | Sin inflater/llamador | found |
| Elemento de menú "Debug IG Native Auth" (AB 26751 para la propia native auth) | B | Elemento invisible; ningún código lo hace visible | found |
| Elemento de menú "Email Debug logs" | B | Requiere binding DI opcional 0x21f; sin implementación en el build | found + inferred |
| Enlace `override-abprops`, enlaces Jest, aplicador de variantes de bug-bash | C+B | Ver §2.3 | found |
| Reparación `SqliteShell` | C+B | No es una función de desarrollo: recuperación ordinaria de la BD durante la restauración de backup | found |

### 3.6 Funciones solo de Business

| Feature | Kind | Qué hace | Cómo se activa | Default | Tier |
|---|---|---|---|---|---|
| `DevSettingsActivity` de React Native ("Debug Settings") | dev tool | `PreferenceActivity` estándar de RN; props de test de RN webview-debug y RTL | Solo intent explícito (`exported=false`, sin filtro) | off | found |
| Fuente LIVE/MOCK de Insights v2 | test hook | `MockMetricsSource`; seleccionar MOCK lanza excepción en release | UI de desarrollo (muerta) | solo live | found |
| Escenarios mock de Organize-your-day, repos falsos de citas/OAuth de Maiba | test hook | Parámetro `mock_scenario` en `MaibaReviewChatsActivity`, fuente QP falsa, rutas `/appointments/mock` | `whatsapp-smb://biz-ai-hub/...` | off / no-op | found |
| Retardo de envío omitido de BBPro | dev tool | Omite el retardo del carrusel de broadcast "For you" | Los ids de menú ocultos 100+ escriben una pref | off | found |
| Encuesta de calidad de debug de CTWA, override de precheck AE, overrides del banner educativo de Maiba | test hook | Fuerzan encuesta / precheck inelegible / cadencia | Prefs de debug, sin escritor | off | found |
| Modo demo "Test your AI" de Maiba (`MaibaDemoModeActivity`), flujo demo de perfil de Google | dark feature | Conversación simulada de agente destinada a producción; pantalla de redacción "Demo flow - production will use Google OAuth" con "Mock multiple locations" | Con gate del servidor / gate desconocido | unknown / off | found |
| Modo de depuración de UI de alertas biz | ab prop | `BIZ_ALERTS_ENBALE_UI_DEBUGGING_MODE` (sic) leído en el repo de alertas | AB del servidor | off | found (nivel barrido) |

### 3.7 No son funciones de desarrollo (no clasificar como debug)

Prefs `ab-props`, ruta de refresco/rollback/lectura de AB, etiquetado de internal tester de QPL, esquemas de URL de producción (58 hosts), puntos de entrada de linking exportados para apps de Meta de la lista permitida (`WFL_IPC`), puente de Instrumentation para clientes first-party de Meta (smart glasses), rutas RN `Billing BUAT`, ajuste de proxy de usuario, network security config, reparación `SqliteShell`, gate del instalador de Play. Veredicto por pasada profunda: producción o infraestructura.

---

## 4. Funciones que existen pero no están activas

Código entregado con default compilado apagado, un kill switch o sin entrada alcanzable. "Turn-on" = lo que exige el código; si alguna cuenta lo recibe es `unknown`.

| Feature | APK | Gate | Qué exige el código | Default | Tier |
|---|---|---|---|---|---|
| Stickers de IA ("Imagine") | C+B | AB 0xa3c8 (41928) | Servidor true, términos del bot aceptados, consulta de elegibilidad elegible; ops `AiStickerImagine*` nuevas en 2.27.2.2 | off | found |
| Caravan "Travel eSIM" | C | `X/Bo6.A00` (módulo opcional enlazado, no menor de edad, AB 0x9ac6 / 39622; pantalla de detalle 0xada7) | Elegibilidad del servidor ELIGIBLE; `whatsapp://caravan` termina mientras está apagado | off | found |
| Agente Muse de grupo | C+B | `X/2ML.A08` isGroupMuseMemberAccessEnabled; AB 33864 (prod false), 37866 | El servidor cambia los props; cada miembro necesita un cliente suficientemente nuevo | off | found |
| Onboarding / upsell por código de invitación de Muse | C+B | AB 0xb501 (46337), 0x98d8 (39128), 0x93e7 (37863) | Servidor; muchas negativas de elegibilidad (under_18, business_app, companion_device, ...) | off | found |
| Suite de agentes Hatch (Muse) | C+B | 50 activities (`exported=false`); 9 flags `ai_hatch_*` ligados a códigos AB (p. ej. 37223, 37854, 38652, 39093); el debug-default-true de 36472, 36027 es dato muerto | Servidor | off | found (existencia), inferred (propósito) |
| Migración de Channels a Chats | C+B | AB 37159 (0x9127) true y 0x9129 (37161) false; snapshot de `NewsletterMigrationDestinationsQuery` | Servidor | off | found |
| Aura / WhatsApp Plus / Meta One | C+B (promo C) | AB 23270 (0x5ae6) on, kill switch 28345 (0x6eb9) off; props por beneficio | Servidor por cuenta/promo | off | found |
| Chat incógnito de Meta AI | C+B | AB 29865 (0x74a9) y gestor de sesión; enlaces `whatsapp-consumer://incognito`, `whatsapp-smb://incognito` | Servidor | off | found |
| `CarAppService` de Android Auto (2 servicios) | C+B | `enabled=false`; `CarServiceEnabler` (comprobación de gearhead) | Habilitador en runtime más AB | off | found |
| Puntos de entrada de Meta AI (tile, acción de texto, widget; 5 componentes) | C (B stubs vacíos) | Componentes deshabilitados conmutados por reconcilers | Reconcilers en runtime, AB | off | found |
| Exportación de Android a iOS (`ExportMigrationActivity/Provider`, handshake Move to iOS) | C (B solo código) | Componentes deshabilitados | Habilitador en runtime / AB | off | found |
| Deep link de code-linking | C+B | Nonce `adl_deep_link_nonce` creado solo por el `/altLinkingPrefillRequest` de consumer | Flujo consumer | off | found |
| Onboarding de dispositivo compartido (texto "[Internal test]") | C+B | AB 0x8669 (34409) más extra `debug_shared_device_prototype` | Servidor más extra | off | found |
| Embeddings de búsqueda semántica | C+B | AB 0x62cf (25295): job de indexación de embeddings de nombres de contactos | Servidor | off | found |
| History sync bajo demanda (beta Android) | C+B | AB 0x1027 (4135) variante beta o 0xd09 (3337) | Servidor; el primario responde a la petición de un dispositivo vinculado y anuncia `history_sync_on_demand` | off | found |
| Rama de test beta de CAWC | C+B | AB 20087 (0x4e77) y un enlace de llamada de anuncio | Rama de experimento en el flujo de enlace de llamada de anuncios click-to-WhatsApp (nomenclatura de rollout, no una beta de usuario) | off | found |
| Usernames (crear, reservar, buscar) | C+B | AB 4745, 20189, 15956 | Servidor | off | found (nivel barrido) |
| Programación de Lists | C+B | Descriptor 47577 (0xb9d9); acción de sync `labelScheduleAction` (105) | Servidor | off | found (nivel barrido) |
| Business: suite de IA Maiba (53 componentes), coexistencia, Meta Verified, BBPro | B | AB por función, mayormente default false; entrada `whatsapp-smb://biz-ai-hub` | Servidor | off/unknown | found |

**Kill switches con default entregado `true`** (la función sigue activa hasta que el servidor los cambia): 50 props con KILL/KILLSWITCH en el nombre legacy (p. ej. 1934, 2337, 4015, 11985, 24866; polaridad en cada sitio de lectura no comprobada), 0x72bc (kill switch del bypass AFI), 17586 `BLOKS_ENABLE_DEBUG_ERROR_NOTIFICATION`, 23916 comprobación de cert DCC (sin lector), `OVERRIDE_INTERACTIVE_MESSAGE_TYPE_STRING_ENABLED`.

---

## 5. Consumer vs Business

Mismo código, ids ofuscados distintos. Las tablas de defaults de AB son idénticas en valores salvo el código 45720. Compartido: harness `EndToEnd`, maquinaria AB, almacén de tier TEE, bug-bash, reporte de bugs, activities de debug de Backup/ManagedAccount, el módulo de debug eliminado. Manifest: 1,122 componentes consumer / 1,304 Business; 306 solo de Business, 124 solo de consumer. GraphQL: 234 ops solo de Business, 28 solo de consumer. Lecturas AB: 546 códigos solo de Business, 298 solo de consumer, 4,250 compartidos.

| Solo en Business | Solo en consumer |
|---|---|
| Stack React Native: `DevSettingsActivity`, `RelayAPIConfigModule.setSandbox`, hooks de RN webview-debug/RTL | Almacén de debug de Labyrinth y mensaje de prueba compañero |
| Insights LIVE/MOCK, escenarios mock de Organize-day, repos falsos de Maiba | Caravan Travel eSIM |
| Maiba "Test your AI", overrides del banner educativo, BBPro skip-delay, encuesta de debug CTWA, override de precheck AE | Elevación de logs del wearable Hera/ARCI (AB 9245), `MockRawAudioSource/Sink`, tabla de reglas Garmin WAG en Java, fallback de servidor de debug de `SocketClientTransport` |
| "Debug IG Native Auth", "Email Debug logs", flujo demo de perfil de Google, flag Jest de reonboarding coex, depuración de UI de biz-alerts | Pref de herramienta de test UPI India `psp_test_tool_enabled` (B: solo id de menú y manejador) |
| Mensaje de registro "beta is full" (código de servidor 0x11, limited release, manejador de registro `X/FOv`) | Omisión de debug de `PmaGraduationNuxActivity`, activity/provider de exportación a iOS, componentes provider Orbit/pixel |
| `platform=smba` en el mapa de experimentación; `largeHeap` true | Los reconcilers de tile/acción de texto de Meta AI realmente se ejecutan (Business: stubs vacíos) |

Diferencias en la mecánica beta:

| Elemento | Consumer | Business |
|---|---|---|
| Opt-in de Early access (Oxygen) | Funcional si AB 22039 es true y existe un id de dispositivo de AppManager | Misma pantalla; las corrutinas de opt-in/out/disponibilidad registran incondicionalmente "no AppManager device ID, device cannot enroll"; el literal `wa_public_beta` está ausente del smali de Business |
| "Leave Testing Program" en el diálogo de expirado | Siempre mostrado (`X/IWu` lo pone visible) | Oculto (`X/FKY` lo pone GONE) |
| Constante de expiración | 2027-02-01 06:05:08 UTC | 2027-02-01 06:06:54 UTC |
| Enlace dogfood | Enlace corto `df_android` | Enlace corto `df_smb` |
| Lado nativo | Dumps de Ghidra de 89 libs | Empaquetado en superpack, `unknown` |

---

## 6. Programa beta y mecánica de expiración

### 6.1 Qué identifica este build como beta

| Marcador | Valor | Tier |
|---|---|---|
| Pantalla Acerca de | "Version 2.27.2.2 (Beta)" (literal en tiempo de compilación) | found |
| Mapa user-info de experimentación | `app_build=beta`, `release_channel=beta`, `app_version=2.27.2.2` | found |
| Telemetría | `app_is_beta_release` | found |
| Coincidencia de versión mínima de bug-bash | Fija la plataforma `android`, el tipo de build `beta`, el literal de versión `2.27.2.2` | found |
| Ruta de rechazo de deep link | Envía `release_channel "BETA"` | found |
| Universos del servidor | Nombres como `*_android_beta_universe` en la tabla de ~390 entradas `X/ZBp`; cómo el servidor mapea `release_channel=beta` a asignaciones | found / unknown |
| Email de soporte | Asunto "Question about WhatsApp (Beta) for Android" (Business "...Business (Beta)..."); CC extra solo cuando AB 0x680 es true | found (nivel barrido) |

### 6.2 Opt-ins y programas

| Feature | Kind | APK | Qué hace | Cómo se activa | Default | Tier |
|---|---|---|---|---|---|---|
| Early access (opt-in de Oxygen) | beta program | C funcional, B stub | Ajustes "Early access to features" (`SettingsEarlyAccessActivity`), switch "Join the beta program": GraphQL `OxygenChannelOptInMutation`, `group_identifier=wa_public_beta`, `package_name=com.whatsapp`; opt-out vía `OxygenChannelOptOutMutation`; el éxito guarda `early_access_enabled` | Fila inflada solo con AB 0x5617 (22039); la entrada de búsqueda de ajustes tiene un gate extra de visibilidad; id de dispositivo de Meta AppManager (pref `preloads_app_manager_id` o `attribution_json` del content-resolver), sin id = inscripción abortada | hidden | found (estructura), inferred (efecto) |
| Fila "Join Beta" / "Become a dogfooder" | beta program | C+B | `WDSListItem` (icono `wa_ic_science`, subtexto puesto en código) que abre un enlace corto externo de Meta; no inscribe nada en la app | AB 0x5926 (22822) true Y 0x5617 false; sin comprobación de empleado | hidden | found |
| Sesión de bug-bash | beta program | C+B | QA interno: se une a una sesión para una función, etiqueta reportes de bugs (`key_bug_bash_feature_id`), muestra el switch "feature in development" | Ver §6.3 | off | found |
| Beta de companion/web | beta program | C+B | El primario anuncia strings de capacidad (`is_primary_beta_build`, `external_web_beta_opt_in`, `history_sync_on_demand` cuando AB 4135/3337 es true); acción de app-state `external_web_beta` (`ExternalWebBetaAction{isOptIn}`, campo 40 de `SyncActionValue`) desde un cliente web beta vinculado | La mutación llega desde un dispositivo vinculado; nada en el teléfono la envía; el gate AB 3530 del lado del teléfono no tiene lector literal | unknown | found |
| Botón "Leave Testing Program" | beta program | C (B oculto) | Abre `https://play.google.com/apps/testing/<package>` desde el diálogo de expirado; también presente en 2.25.20.83, así que es código compartido, no prueba de una pista beta de Play | Mostrado en cada diálogo de expirado de consumer; no es un switch | off hasta la expiración | found |

### 6.3 Ruta de código de bug-bash

```
 link (one-segment bugbash URL, feature_id + feature_name)
   │   whatsapp://bugbash form: classifier returns no route → dropped
   ▼
 DeepLinkActivity classifier (X/Hsh C, X/Eic B): needs account on device AND AB 1777
   ▼
 route 0xEA → parse feature_id, feature_name, category, variants[], min_versions[]
   ▼
 min-version check (android + beta + "2.27.2.2") → VALID / UPDATE_REQUIRED / BUILD_CHECK_WARNING
   ▼
 session persisted: prefs file bugbash_session {session, active, selected_variant_index, variant_applied=false}
   ▼
 variant applier: injected Optional absent in shipped build → NPE stub "applySelectedVariant"
   ▼
 result: reports tagged, NO AB-prop write
```

Las AB props de variante se parsean y persisten pero nunca se leen (`BugBashVariant.abProps` referenciado solo por el parser de enlaces y el serializador). Cualquiera puede disparar el enlace (alias exportado, sin comprobación de origen), pero para cuentas no internas el clasificador no produce ruta; el efecto para cuentas internas se limita al etiquetado (inferred).

### 6.4 Expiración del build (mecanismo ordinario "Roadblocks", no exclusivo de beta)

| Paso | Detalle | Tier |
|---|---|---|
| Prioridad de la expiración efectiva | pref `software_forced_expiration` (> 0), si no `client_expiration_time` (> 0), si no la constante compilada (`X/0A7.A00`, Business `X/09v`) | found |
| Constantes compiladas | Hora de build 2026-12-16 06:05:08 UTC; expiración 2027-02-01 06:05:08 UTC (Business 06:06:54 ambas); exactamente 47 días | found |
| Tiempo restante | 33 días el 2026-12-30; 32 días en la fecha del reporte (aritmética) | found |
| Diálogo de reloj incorrecto | Existe `clockWrongDate` almacenado, o el reloj está antes de la hora de build, o más de 365 días después de la expiración | found |
| Orden de diálogos en Home | Reloj incorrecto, luego expirado (`SoftwareExpiredDialogFragment`: "became out of date", "Download" abre Play), luego a punto de expirar (últimos 3 días, umbrales {1,2,3}, como máximo un aviso por 24 h vía `software_expiration_last_warned`, construido en `X/JNI`) | found |
| Otros llamadores de la comprobación de expiración | Pantallas de registro, `PopupNotification`, `ProfilePhotoReminder`, `InstrumentationAuthActivity`, `WaAccountsCenterServiceBinder`, `FamilyAppsCredentialsProvider`; comportamiento de cada uno no trazado | found (lista), unknown (comportamiento) |
| Expiración forzada por el servidor | `failure` de login con motivo 405 y atributo `t` (segundos) escribe `software_forced_expiration` (puede fijar cualquier fecha); un hijo `client_expiration` de `ib` con `t` escribe `client_expiration_time` (solo puede acortar, al menos 3 días adelante, retractable); una migración de BD atascada fija ahora + 14 días. Ambas prefs se eliminan tras actualizar la app (`Roadblocks/onAppUpdated`) | found |
| Comparado con 2.25.20.83 | `app_build=release`, expiración base + (90 + k) días con jitter por número de teléfono; 2.27.2.2 tiene una única constante 47 días después del build. Vida corta fija consistente con un canal beta | found (hechos), inferred (lectura) |
| Telemetría | Evento WAM `client_expiry_*` construido en el diálogo de expirado, con gate AB 0xce3 | found |

---

## 7. Trampas y distinciones clave

| Síntoma / confusión | Causa | Solución |
|---|---|---|
| "debug view" en el nombre de un flag significa una UI | Los nombres son nombres legacy del catálogo; p. ej. AB 9245 sube la verbosidad de logs del wearable, no existe ninguna vista | Leer el código del lector, no el nombre |
| El nombre de un AB prop visto en un catálogo se toma como hecho de 2.27.2.2 | Los nombres vienen de 2.26.35.8, unidos por código; el 56.3% de los códigos no tiene nombre | Citar el código (found), el nombre como inferred |
| El "debug default" difiere del de prod en un descriptor, así que el build debug lo activa | El slot de debug nunca se lee en release | Tratar los 1,108 descriptores que difieren como datos muertos |
| Las prefs `ab-props` tratadas como archivo de override local | Son la caché de valores del servidor escritos por el refresco | No es un override de desarrollador |
| `mc_early_access` / `early_access_snapshot` tomado como el opt-in beta | Colisión de nombres: es un snapshot de MobileConfig | El estado del opt-in es `early_access_enabled` |
| Se asume que `whatsapp://bugbash` inicia una sesión | El clasificador descarta esa forma; solo la forma web de un segmento de path llega a la ruta 0xEA, y solo para cuentas AB 1777 | Ver §6.3 |
| Se asume que el enlace `override-abprops` aplica valores AB | La ruta 0x9a despacha a un `finish()` sin efecto; la etiqueta `abprop_override_not_allowed` es clasificación, no logging | Inerte |
| La presencia de un string de manejador implica un hub de debug alcanzable | Los manejadores (`menuitem_debug_new`, hub WAMO) apuntan a clases ausentes de todos los dex | Ausente = no activable aquí |
| Una pref con lector es un switch que los usuarios pueden cambiar | Sin escritor en la app; requiere acceso al almacenamiento privado de la app | Hook inerte |
| `pref_skip_cert_verification` es un bypass de certificado | Leído y descartado; flag nativo trazado, no es un bypass activo en este build | No es un switch |
| La network security config leída como prueba de intercepción | Solo config estática (anclas de CA de usuario con `overridePins`, cleartext en base-config); presente desde 2.25.20.83 | No se observó tráfico; socket Noise no cubierto (inferred) |
| La propiedad fwdproxy de TEE funciona sola | Solo se consulta dentro del modo E2E | Requiere modo E2E primero |
| El modo E2E "activa" avisos de payload / SSL proceed | La señal de tamaño de payload de Bloks la suprime E2E; la allow-list `X/TAS` nunca se rellena | Corregido en la pasada profunda |
| "Leave Testing Program" prueba una pista beta de Play | Mismo código en 2.25.20.83; Business oculta el botón | Código compartido |
| "Maiba Test your AI", rutas Billing BUAT, puente de Instrumentation como herramientas de desarrollo | Superficies de producción o de interoperabilidad first-party de Meta | No son funciones de desarrollo (§3.7) |
| Afirmaciones nativas de Business | `libs.so` de Business no desempaquetado | `unknown` |

### 7.1 Distinciones clave

- Default compilado vs valor live: cada "off" aquí es el default compilado; el valor del servidor por cuenta es `unknown`.
- Presente vs alcanzable vs activado: la presencia en manifest/clase, una ruta de escritor y un gate AB son tres comprobaciones separadas; la mayoría de las filas fallan la segunda.
- Flags de empleado/internal tester vs opt-ins de usuario: AB 1777/2945/1570/12978/13886/549 desbloquean ramas internas; AB 22039/22822 gobiernan las dos filas para el usuario.
- Sabor beta vs pertenencia al canal beta: las constantes hacen que el build se identifique como beta; el opt-in de Oxygen es un programa aparte, oculto y solo de consumer.
- La expiración del build es un mecanismo de producción; solo la vida de 47 días es de tipo beta.

---

## 8. Flujos de extremo a extremo

### 8.1 Cómo se llega a una superficie de debug o interna con gate

```
 [Server]  AB assignment (employee / tester / cohort)
    │
    ▼
 IQ get xmlns="abt" + hash (ab_props:sys:refresh)
    │
    ▼
 [ab-props prefs]  key = decimal code  (crash counter 5 / 10: rollback)
    │
    ▼
 [Resolver X/07T.A1J(code)]  stored value, else compiled default (false)
    │
    ├── false ──────────────────────────────► surface never appears
    ▼ true
 second condition?  other AB (e.g. 0xb4a, 0x5617 false)  |  per-object flag  |  pref  |  not-under-Sapienz
    │
    ├── fails ──────────────────────────────► surface hidden
    ▼ passes
 entry point exists in this build?
    │
    ├── menu producer / class / DI binding absent ──► dead end (stripped hub, handler-only items)
    ├── no inflater, no launcher ──────────────────► dead (orphan layouts, ManagedAccountDebug*)
    ▼ yes
 [User gesture]  shake  |  long-press voice note / list row  |  overflow menu item  |  Settings row
    │
    ▼
 [Debug / internal surface]  Backup Info, PTT debug actions, rage-shake bug form, Media Quality ...
    │
    ▼
 optional local write  (tier pref, aura_flags_prefs)  ──►  next read of the pref changes behaviour
```

### 8.2 Ruta de infraestructura de test (no alcanzable por el usuario)

```
 [Device shell / root]  property fb.running_e2e=true   or   root-owned allow_config_load + e2e/config.json
    │
    ▼
 [EndToEnd.<clinit>]  load config → set Java properties → isRunningEndToEndTest()
    │
    ▼
 consumers of the flag:  mock IAP | age-collection skip | X-FB-E2E-Config header |
                         Tigon proxy keys | TEE fwdproxy | synthetic PCM flag
```

### 8.3 Ciclo de vida de la expiración

```
 [Build time 2026-12-16]  ──47 days──►  [Compiled expiry 2027-02-01]
    │                                          │
    │  server may override:                    ▼
    │  reason 405 (any date)            last 3 days: about-to-expire dialog (≤1 per 24 h)
    │  client_expiration (shorten only)        │
    ▼                                          ▼
 Home: clock-wrong? → expired? → about-to-expire?     expired: blocking dialog, "Download" → Play
```

---

## 9. Límites y desconocidos

### 9.1 Lo que ninguna pasada estática aquí puede cerrar

- Qué cuentas reciben cualquiera de los AB props anteriores, y cuándo. Cada "off" es un default compilado.
- Si un build interno o firmado por Meta restaura el módulo eliminado `com.whatsapp.debug.*`, los eventos de `DogfooderDiagnosticsActivity` o un manejador para la ruta 0x9a.
- Gramática del archivo `mc_overrides.json` / archivo nativo de overrides de MobileConfig, y quién lo escribe en un dispositivo aprovisionado por Meta.
- Efecto nativo de `e2e_inject_synthetic_pcm`; defaults de params debug/mock de VoIP (`libwhatsapp.so` / `libwhatsappmerged.so` no tienen dump de Ghidra); todo lo nativo en Business.
- Qué dispositivos llevan el id de AppManager que necesita el opt-in de Oxygen, y si Play lista una pista de testing para estos paquetes.
- Nombres de la mayoría de códigos AB por encima de ~27,000 (sin entrada en el catálogo legacy); 13,141 códigos solo-default pueden leerse dinámicamente o vía JNI.
- Comportamiento del servidor para `is_mock_purchase`, `X-FB-E2E-Config`, `payment_dev_cycle`, `supportsPAA` y marcadores de test similares.
- Si los builds del canal release incluyen una network security config distinta (no se comparó ningún build de tienda de 2.27.x); si la confianza en CA de usuario es intencionada.
- Orden de fallback dentro de `X/07T.A08`; identificadores Oxygen de Business (ninguno en claro).
- Vínculo entre el string de motivo `limited_release` de Business y el código de registro 0x11 (no trazado).

### 9.2 Límites del método

- Solo estático (smali/res/manifest de apktool más strings nativos y dumps de Ghidra para consumer). Sin runtime, sin servidor, sin tráfico observado.
- 349 claves de función: 240 verificadas en profundidad en 40 grupos con pasada escéptica; 109 quedaron en nivel barrido (un solo lector, sin contraste cruzado). El conjunto descartado se reconstruye reproduciendo la fusión, así que algunas claves frontera pueden estar mal clasificadas.
- 234 filas de resumen del research archive se colapsan en las funciones distintas de arriba; los duplicados vistos por distintos grupos profundos se agruparon.

### 9.3 Solo nivel barrido (sin verificación escéptica)

| Elemento | Qué encontró el barrido | Tier |
|---|---|---|
| Nivel de log fijado en 4 | `Application.attachBaseContext` establece `Log.level=4` incondicionalmente, escribe una cabecera `logfile version=2.27.2.2 level=4`; sin switch en runtime | found (un solo lector) |
| Subidor de logs de debug-info | `X/18P` (Business `X/180`) construye `debuginfo.json` más `logs.tar.gz`, los sube al endpoint `wa_clb_data` con `is_internal`; los extras dependen de AB 1777, 2090, 2945, 10127, 12978, 13007 | found (un solo lector) |
| Disparador de logs por push del servidor | El tag de stanza id 0xeb con hijo `log` (`bug_id`, `is_bug_reporter`) hace que el cliente construya un string de diagnóstico; sin acción del usuario | found (un solo lector) |
| Subida interna QPL | `QPLUploadWorker` publica en `wa_qpl_data` con `is_employee` / `is_tester` | found (un solo lector) |
| ANR / OOM / Breakpad | `SigquitBasedANRDetector` (instalación con gate AB 36088), manejador de heap-dump por OOM (condiciones en el código), Breakpad vía libessential; captura `os-exitinfo` AB 7771 | found (un solo lector) |
| Tracing Profilo / Loom | AB 11667 (0x2d93) `PROFILO_PROFILING_ENABLED`; 11 `libprofilo*.so`; loom de apertura de chat AB 5233 | found (un solo lector) |
| Datos de debug de Syncd | AB 6614 `ENABLE_SYNCD_DEBUG_DATA_IN_PATCH`, AB 624 `MD_INTERNAL_APP_LOG` | found (un solo lector) |
| Otros AB props de diagnóstico | 7287 placeholder visible de mensaje descartado (solo interno), 25217 toast de debug de Pathfinder, 4725 info de debug de encuesta ACE, 17974 logging de conversación fuera de orden, 4435 / 7999 flags de registro de estado ADB, 25812 log-to-file optimizado, 9591 logs de WorkManager, 22590 `USE_TEST_AGE_SIGNAL` (gestor falso de Play Age Signals), 24042 petición de test TEE a intervalos aleatorios | found (un solo lector) |
| Detectores de huella | Marcadores de emulador/ROM personalizada/su y detección de androidx Espresso/Robolectric/monkey recogidos para reportes; las sondas se ejecutan automáticamente, no son toggles | found (un solo lector) |
| Nativos de Falco y canary | Nativos de config de debug de `FFSingletonJNILogger` (directiva del servidor; ningún llamador del lado de WhatsApp trazado); `getCanarySentinelDirectory` (AB 0x7b47 / 31559) | found (un solo lector) |
| Receivers de androidx | `ProfileInstallReceiver`, `WorkManager DiagnosticsReceiver` exportados, protegidos por `android.permission.DUMP` | found (un solo lector) |
| Otras dark features | Checkout de facturas UPI (India), me-tab (AB 4023), insignia de email de cuenta, llamadas con smart-glasses, SSO de enlace companion Orbit (AB 0x9491 / 38033), anti-spam sandbox de activación (AB 27506), holdouts de negocios (AB 36764), migración MEX de group-ack (AB 45522) | found (un solo lector) |
