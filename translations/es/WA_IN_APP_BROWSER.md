<!-- src-sha1: cb0828677072a707f8afccf9a6ce80d85956eb57 -->
# WhatsApp In-App Browser Scripts — Full RE Report
**Versión:** 2.27.2.2 | **Fecha:** 2026-12-31
**Alcance:** Los assets JavaScript `iabjs_*` que WhatsApp Android inyecta en su navegador integrado (WebView): inventario por build, comportamiento de cada script, el puente JS unificado y su nonce, clases nativas de inyección/consumo, detección de formularios de login y campos de pago, telemetría, manejo de URL/origen, propiedades de seguridad y preguntas abiertas

---

## 1. Resumen

Cuando un usuario toca un enlace en un chat, WhatsApp puede abrirlo en un WebView integrado en lugar del navegador del sistema. Un WebView que aloja una página normal no tiene canal de vuelta hacia la app anfitriona, así que WhatsApp distribuye JavaScript propio como recursos raw (`res/raw/iabjs_*`, sin extensión de archivo) y lo inyecta en la página. Los scripts añaden tres cosas: un puente de mensajes de la página al código nativo, hooks de autorrelleno / credential manager (formularios de login, campos de pago, OTP, idioma) y telemetría de carga de página. La misma familia existe para iOS (`window.webkit.messageHandlers`); aquí solo se analizó el lado Android.

| Elemento | Valor | Nivel |
|------|-------|------|
| Assets | 16 recursos raw `iabjs_*` en el consumer 2.27.2.2, 11 en Business 2.27.2.2 | `found` |
| Business vs consumer | Los 11 archivos de Business son idénticos byte a byte a las copias del consumer (`cmp`); 5 archivos de autorrelleno solo en el consumer | `found` |
| Estilo de script | Minificado, identificadores sin renombrar (nombres legibles en inglés); `//# sourceURL=iabjs://<name>` lo añade el código nativo al inyectar, no está en el recurso raw | `found` |
| Transporte | Un único objeto puente unificado `iabjs_unified_bridge` (JSON `{method, payload, nonce}`), más un objeto `addJavascriptInterface` heredado para el logger de rendimiento | `found` |
| Entrada del lado de la página | `window.__call_iabjs_unified_bridge(method, nonce, payload)` y `window.__call_iabjs_unified_bridge_tagged(...)` | `found` |
| Autenticación de las llamadas | Nonce por página comparado en el lado nativo; una discrepancia se registra como `invalid_nonce` y se descarta | `found` |
| Activities anfitrionas | `com.whatsapp.iab.IABWebCoreActivity`, `com.whatsapp.iab.watchandbrowse.WatchAndBrowseActivity`, `com.whatsapp.webview.ui.WaInAppBrowsingActivity` (`exported="false"`), `com.whatsapp.waffle.accountlinking.wfal.FxWaInAppBrowserActivity` (`exported="false"`) | `found` |
| Pruebas en ejecución | Ninguna. No se cargó ningún WebView ni se capturó tráfico; todo es lectura estática de assets raw y smali | n/a |

Puntos decisivos:

- El canal de la página al código nativo transporta metadatos estructurales y señales de eventos (tipos de campo encontrados, eventos de foco/envío, tiempos). Dos excepciones transportan datos: `iabjs_autofill_payment_detection` envía los valores de los campos de tarjeta clasificados al enviar el formulario (sección 6.3), e `iabjs_autofill_form_detection` envía ids de campo y etiquetas `autocomplete` (sección 6.2).
- El tráfico del código nativo a la página es código inyectado (`evaluateJavascript`) más llamadas a globales que definen los scripts (`window.__autofillFillFields`, `window._AutofillCallbackHandler`); los scripts de tipo function-expression (`otp_autofill`, `global_privacy_control`) reciben su argumento del código nativo.
- 19 de los 35 nombres `sourceURL=iabjs://` en smali no tienen cuerpo raw en el APK (sección 8); su comportamiento no se conoce y no debe deducirse de los nombres.

Reportes relacionados: el resumen breve de iabjs y la política de host `SecureWebView` del WebView de WhatsApp Flows, que es independiente, están en `WA_SERVER_DRIVEN_UI.md` (sección 5.3 y las secciones del puente de Flows); este reporte es el tratamiento completo y sustituye a la tabla de iabjs de allí para 2.27.2.2. Las prefs del WebView en el dispositivo se listan en `WA_LOCAL_STORAGE.md`. La acción de Bloks `bk.fx.action.OpenURLInIAB` (sección 3 de `WA_SERVER_DRIVEN_UI.md`) es una ruta dirigida por el servidor hacia el mismo navegador integrado.

---

## 2. Inventario e historial de versiones

Los tamaños son bytes del recurso raw. Versiones de evidencia: 2.26.34.4 (estudio original del research archive), 2.26.49.6 (reverificación), 2.27.2.2 (árboles apktool de consumer + Business, archivos leídos aquí).

| Script (prefijo `iabjs_`) | 2.26.34.4 | 2.26.49.6 | 2.27.2.2 consumer | 2.27.2.2 Business | Nivel |
|--------------------------|-----------|-----------|-------------------|-------------------|------|
| `iabjs_bridge_init` (archivo `iabjs_iabjs_bridge_init`) | 433 | changed | 1349 | present | `found` |
| `iabjs_register_proxy` | 201 | present | 208 | present | `found` |
| `iabjs_request_idle_callback` | 219 | present | 377 | present | `found` |
| `detect_login_forms` | 14862 | changed | 17267 | present | `found` |
| `navigation_performance_logger_android` | 18893 | changed | 21828 | present | `found` |
| `navigation_timing_logger_new` | 2089 | changed | 2646 | present | `found` |
| `contentful_paint_logger` | 2529 | changed | 3437 | present | `found` |
| `web_vital_reporter` | 561 | changed | 1427 | present | `found` |
| `theme_color` | 569 | changed | 1652 | present | `found` |
| `autofill_form_detection` | 1087 | changed | 1107 | absent | `found` |
| `autofill_form_fill` | 453 | changed | 473 | absent | `found` |
| `autofill_execute_callback` | n/a | new | 89 | absent | `found` |
| `autofill_language_detect` | n/a | new | 778 | absent | `found` |
| `autofill_payment_detection` | n/a | new | 2328 | absent | `found` |
| `otp_autofill` | n/a | new | 282 | present | `found` |
| `global_privacy_control` | n/a | n/a | 236 | present | `found` |

- 2.26.34.4: 11 scripts, idénticos byte a byte entre el consumer 2.26.34.4 y Business 2.26.33.74 (`found`, `diff`).
- 2.26.49.6: 15 consumer / 10 Business; los 10 compartidos eran idénticos; 4 scripts nuevos solo en el consumer (`found`, reverificación del research archive, no releídos aquí).
- 2.27.2.2: 16 consumer / 11 Business. La única adición es `global_privacy_control`; Business la incluye junto con `otp_autofill`, así que el conjunto exclusivo del consumer son los cinco scripts de autorrelleno (`found`, `ls` + `cmp`).
- Los cambios de tamaño por columna entre 34.4 y 2.27.2.2 implican que todos los scripts antiguos se reescribieron al menos una vez; por tanto, las copias originales de 34.4 en el research archive (`research/2.26.34.4/`) no son el código actual.

---

## 3. Puente unificado

### 3.1 Lado de la página (`iabjs_bridge_init`, 2.27.2.2, `found`)

| Elemento | Comportamiento |
|---------|-----------|
| `window.__iabjs_unified_bridge_nonce` | Se le asigna el literal `"%s"` en el recurso raw; el código nativo sustituye el nonce por página antes de la inyección |
| `window.__iabjs.documentId` | Objeto de espacio de nombres creado si no existe; `documentId` es `crypto.randomUUID()` cuando está disponible, si no un fallback con forma de v4 basado en `Math.random()` |
| `window.__call_iabjs_unified_bridge(method, nonce, payload)` | Si existe `window.iabjs_unified_bridge`: `postMessage(JSON.stringify({method, payload, nonce}))`, devuelve true. Si no, recurre a `window.webkit.messageHandlers[method].postMessage(payload)` (ruta iOS, sin nonce) |
| `window.__call_iabjs_unified_bridge_tagged(...)` | Igual, pero antes añade `documentId` a los payloads de tipo objeto que no sean arrays |

Qué scripts usan la llamada tagged (2.27.2.2, `found`): `contentful_paint_logger`, `navigation_timing_logger_new` (`DCL`), `iabjs_register_proxy`. Sin tag: `request_idle_callback`, `autofill_language_detect`, `autofill_payment_detection`, `autofill_form_detection`, `detect_login_forms`.

### 3.2 Catálogo de canales (página a nativo)

| Nombre de método / handler | Mecanismo | Script | Payload | Nivel |
|-----------------------|-----------|--------|---------|------|
| `iabjs_register_proxy` | puente unificado (tagged) | `iabjs_register_proxy` | `{}` (+ `documentId`); protegido por la presencia de `__call_iabjs_unified_bridge` y del nonce | `found` |
| `iabjs_idle_callback` | puente unificado | `iabjs_request_idle_callback` | `{}`; se omite en iframes; `requestIdleCallback` (timeout 2000 ms) o `setTimeout(0)` | `found` |
| `IABAPMJSHandler` | puente unificado | `detect_login_forms` (Android) | `{type: login_form_detected \| login_form_field_detected \| login_form_field_focused \| login_submit_button_clicked, fieldType?}` | `found` |
| `ucmLoginFormsLogger` | `messageHandlers` de iOS | `detect_login_forms` (iOS) | mismos eventos | `found` (script), sin consumidor en Android |
| `requestAutoFill` | puente unificado | `autofill_form_detection`, `autofill_payment_detection` | `{selectedAutoCompleteTag, fieldId, eventType}` | `found` |
| `notifyAutofillFocusoutEventV2` | puente unificado | `autofill_form_detection` | `{fieldId}` | `found` |
| `formSubmitted` | puente unificado | `autofill_form_detection` (`{}`), `autofill_payment_detection` (`{fields:[{autocomplete,value}]}`) | véanse las secciones 6.2, 6.3 | `found` |
| `languageDetermined` | puente unificado o handler iOS del mismo nombre | `autofill_language_detect` | `{languageCode}` | `found` |
| `DCL` | puente unificado (tagged) | `navigation_timing_logger_new` | `{type:"FBNavDomContentLoaded", value, documentId}` | `found` |
| `ContentfulPaintLogger` | puente unificado (tagged), condicionado a `window.webkit` | `contentful_paint_logger` | `{fcp}` / `{lcp}` / `{inp}` | `found` |
| `navigationPerformanceLoggerJavascriptInterface` | objeto `addJavascriptInterface`, `.postMessage(encodedObject)` | `navigation_performance_logger_android` | telemetría JSON (sección 7) | `found` |
| ninguno (solo consola) | prefijo `console.log` `FBNav...` | `web_vital_reporter`, resto de `navigation_timing_logger_new` | n/a | `found` |

### 3.3 Nativo a página

| Script | Forma | Cómo lo dirige el código nativo | Nivel |
|--------|------|----------------------|------|
| `theme_color` | Se evalúa a un valor | `evaluateJavascript(source, callback)` lee de vuelta `#RRGGBB` (por defecto `#FFFFFF`; se valida el rango del alfa de rgba) | `found` (inyector de 2.26.34.4 `C43851K1q`; script releído en 2.27.2.2) |
| `autofill_form_fill` | Define `window.__autofillFillFields(fields)` una sola vez | El nativo la llama con `[{k,v}]`; cada `v` va al primer elemento `[autocomplete*="<k>"]`, seguido de eventos sintéticos `input` y `change` | `found` |
| `otp_autofill` | Function expression `(function(otp){...})` | El nativo la aplica a una cadena OTP; enfoca `input[autocomplete="one-time-code"]`, fija el valor y dispara `input` y `change` | `found` |
| `autofill_execute_callback` | `window._AutofillCallbackHandler(!0,"%s","%s","%s")` si el handler está definido | Tres slots de plantilla sustituidos por el nativo; la semántica de los slots no se trazó | `found` (script), slots `unknown` |
| `global_privacy_control` | Function expression `(function(enabled){...})` | Define un `navigator.globalPrivacyControl = enabled` no escribible y no configurable, salvo que ya sea `true` o ya sea igual a `enabled`; errores silenciados | `found` |

`autofill_form_fill` y `otp_autofill` no tienen comprobación de origen propia: cualquier cosa que contenga el DOM de la propia página es un destino válido (`found`, texto del script).

---

## 4. Lado nativo (ids de clase de 2.27.2.2)

Los ids rotan en cada build; solo las strings y el comportamiento se mantienen. Ids de 2.27.2.2 a continuación, hallados en `smali_classes14/X`, `smali_classes15/X`, `smali_classes16/X` y `com/whatsapp/iab/`.

| Rol | Clase (2.27.2.2) | Evidencia | Nivel |
|------|------------------|----------|------|
| Registra el listener del puente | `X/TKL` | `addWebMessageListener("iabjs_unified_bridge", origins, listener, ...)` y `removeWebMessageListener`, a través del límite de la support library | `found` |
| Elimina la interfaz heredada | `X/UEc` | `removeJavascriptInterface("iabjs_unified_bridge")` | `found` |
| Registro heredado, inyección de bridge-init y register-proxy, creación del nonce | `X/Txm` | `addJavascriptInterface`, `sourceURL=iabjs://iabjs_bridge_init` e `iabjs_register_proxy`; nonce construido a partir de `W09.A00()` (`UUID.randomUUID()` dentro de una excepción StrictMode de lectura de disco) `.toString()`; ruta de error `nonceScriptString_is_null` | `found` |
| Dispatcher de mensajes del puente | `X/TRM` | Parsea JSON, lee `nonce` con `optString`, equals null-safe contra el campo almacenado `A07`; si coincide con `A07` no nulo, entonces `method` (`getString`) y `payload` (`getJSONObject`); si no, anota `invalid_nonce` | `found` |
| Consumidor del idle callback | `X/TI0` | literal `iabjs_idle_callback` | `found` |
| Objeto de interfaz de rendimiento | `X/TIq` (construido por `X/UGB` caso `0x14`, pasado a través del campo `A06` de `X/Sy7` hasta `X/Rxm`) | Los métodos `@JavascriptInterface` `enableLoafReporting()` y `enableSubresourceLogging()` devuelven la constante 0 | `found` |
| Registro de la interfaz de rendimiento | `X/Rxm` | `addJavascriptInterface(obj, "navigationPerformanceLoggerJavascriptInterface")` | `found` |
| Registro de `IABAPMJSHandler` | `com/whatsapp/iab/IABWebCoreActivity` | string del handler presente | `found` |
| Inyector de `global_privacy_control` | `X/UGF` | lee el recurso raw, lo envuelve como `(` + arg + `)`, añade `sourceURL=iabjs://global_privacy_control`, registra mediante `X/TKL.A01` con el conjunto de orígenes `{"*"}` (`Collections.singleton`) | `found` |
| Referencia al recurso `otp_autofill` | `X/LmI` | id raw referenciado | `found` |
| Referencia a `autofill_execute_callback`; strings `requestAutoFill` / `formSubmitted` | `X/TRh`; `X/TRh`, `X/Tkf`, `X/UIe` | strings presentes; manejo no leído | `found` (strings), manejo `unknown` |

Builds anteriores (ids de clase, 2.26.34.4, `found`): inyector `C43125Jkh` (lee el recurso raw, añade `sourceURL`, `addJavascriptInterface`), `L34` (`addWebMessageListener`/`removeJavascriptInterface`), `L8J` (comparación de strings sobre `iabjs_register_proxy`), `C46260L4s` (idle callback), `C43851K1q` (theme color). En 2.26.49.6 el código del puente pasó a `smali_classes11/X/Lbb`, `MFB`, `Ma9` (`found`, research archive). En el build consumer 2.26.41.6 los equivalentes del dispatcher eran `HJY.A05`, `RunnableC40709HoJ`, `C39590HNn` (`found`, `WA_SERVER_DRIVEN_UI.md`, donde además se describe que se registra en el mundo JS aislado `iab_js` cuando la support library lo permite; ese nombre de mundo no se volvió a leer en 2.27.2.2, así que se conserva como `found` solo en 2.26.41.6).

Strings sin ningún hit nativo en `smali*` (2.27.2.2): `ucmLoginFormsLogger` (handler iOS, esperado), `ContentfulPaintLogger` (el script también está condicionado a iOS). `found` (`rg`, la ausencia solo significa que no hay literal).

### 4.1 Flujo de inyección (2.27.2.2)

| Paso | Qué ocurre | Nivel |
|------|--------------|------|
| 1 | El nativo construye el nonce (string UUID aleatorio) y lo sustituye en el `"%s"` de `iabjs_bridge_init` (sitio de sustitución no trazado) | `found` creación, `unknown` sustitución |
| 2 | `bridge_init` se inyecta con `sourceURL=iabjs://iabjs_bridge_init`; define `__call_iabjs_unified_bridge[_tagged]`, `__iabjs.documentId` | `found` |
| 3 | El objeto puente `iabjs_unified_bridge` se registra con `addWebMessageListener` (preferido) o `addJavascriptInterface` (fallback) | `found` |
| 4 | `iabjs_register_proxy` dispara `iabjs_register_proxy` (tagged, `{}`); `X/TRM` compara el nombre del método | `found` |
| 5 | Los scripts de funcionalidad se inyectan con su propio `sourceURL`; el JS de la página y el nativo intercambian eventos como en la sección 3 | `found` |

---

## 5. Propiedades de seguridad

| Propiedad | Observación | Nivel |
|----------|-------------|------|
| Autenticación página-a-nativo | Nonce en cada envelope del puente unificado, comparado en `X/TRM`; un nonce inválido se descarta y se anota como `invalid_nonce` | `found` |
| Origen del nonce | UUID aleatorio (`UUID.randomUUID()` en `X/W09`) por inyección de página | `found` (creación), fortaleza como secreto no adivinable `inferred` |
| Exposición del nonce | El nonce es un global JS (`window.__iabjs_unified_bridge_nonce`) legible por cualquier script que corra en el mismo mundo JS; no se volvió a leer si en 2.27.2.2 el mundo del puente está aislado de los scripts propios de la página | `inferred` / `unknown` |
| Ruta iOS | `messageHandlers[method].postMessage(payload)`: sin nonce en el cable | `found` (script) |
| Filtro de origen en `addWebMessageListener` | El nativo pasa un conjunto de orígenes proporcionado por el llamador; para `global_privacy_control` es `{"*"}`; para el puente en sí no se trazó el conjunto | `found` (GPC), `unknown` (puente) |
| Fallback heredado | El objeto `addJavascriptInterface` se expone a todos los frames del WebView; no hay filtro por origen (comportamiento de la plataforma) | `inferred` |
| Despacho de métodos | Comparación simple de strings / búsqueda en listener por método, no una tabla firmada ni tipada | `found` (2.26.34.4 `L8J`, 2.27.2.2 `X/TRM`) |
| Exportación de la activity anfitriona | `WaInAppBrowsingActivity` y `FxWaInAppBrowserActivity` fijan `exported="false"`; `IABWebCoreActivity` y `WatchAndBrowseActivity` no declaran `exported` ni intent filter (el manifest es de la época `targetSdkVersion` 36, así que no se exportan por defecto) | `found` (manifest), comportamiento por defecto `inferred` |
| Alcance entre frames | `iabjs_request_idle_callback` retorna pronto cuando `window.self !== window.top`; `detect_login_forms` corre sobre el documento en el que se inyecta | `found` |
| Marcadores `iabjs_*` | Los scripts se marcan a sí mismos con `//# sourceURL=iabjs://...`; el logger de rendimiento clasifica la culpa de long-animation-frame como `iab` mediante `IABJS_TSS_PATTERN` (`^iabjs://` o `^https?://connect.facebook.(net\|com)/[locale/]promo.v2.js(\?\|$)`) | `found` |
| Señal de privacidad | `global_privacy_control` fija `navigator.globalPrivacyControl` para las páginas del navegador; qué valor pasa el nativo (existe el literal `"true"` en `X/UGF`) y bajo qué ajuste no se trazó | `found` (mecanismo), `unknown` (selección) |
| Endurecimiento del WebView | La política de URL de `SecureWebView` (solo https, host o subdominio de la URL de lanzamiento, acceso a file y content desactivado) pertenece al WebView de WhatsApp Flows, no a la familia iab; los ajustes propios del WebView de las activities iab no se leyeron aquí | véase `WA_SERVER_DRIVEN_UI.md`; ajustes de iab `unknown` |

---

## 6. Scripts de autorrelleno y credenciales

### 6.1 Detección de formularios de login (`iabjs_detect_login_forms`, 17267 B)

| Aspecto | Comportamiento (strings de 2.27.2.2 recomprobadas; heurísticas según lo leído en 2.26.34.4) | Nivel |
|--------|---------------------------------------------------------------------------|------|
| Conmutador de plataforma | `ON_IOS` selecciona el messageHandler `ucmLoginFormsLogger`; `ON_ANDROID = !ON_IOS` selecciona el puente unificado `IABAPMJSHandler` | `found` |
| Bucle de escaneo | `MutationObserver` sobre `document.body`, throttle de 1000 ms (`THROTTLE_MS`), se rinde tras 30 escaneos sin progreso (`MAX_SCANS_WITHOUT_PROGRESS`) | `found` |
| Campos de email / usuario | `input[type=email]`, inputs de texto / sin tipo cuyos `name`, `id`, `autocomplete`, `aria-label`, `placeholder` contienen `email`, `user`, `login` (selectores de subcadena), `autocomplete="username"`, `input[type=tel][autocomplete=username]` | `found` |
| Campos equivalentes a contraseña | `input[type=password]`, `autocomplete` en `current-password`, `new-password`, `one-time-code` | `found` |
| Filtro de falsos positivos | `isLikelyNewsletterOrSubscription`: un texto de newsletter / cupón / promo sin texto de login rechaza el campo; se rechaza un formulario de un solo input sin contraseña y sin contexto de login | `found` |
| Botón de envío | `isValidLoginSubmitButton`: lista de selectores (`submit`, `login`, `signin`, `signup`, `register`, `continue`, `next`), excluido cuando aparecen tokens de carrusel / carrito / cierre de modal o texto de tienda; los botones que no son `type=submit` necesitan texto de login o el mismo formulario que el campo detectado | `found` |
| Visibilidad | Un campo de tamaño cero se rechaza si él o un ancestro (10 niveles) es `display:none` o `visibility:hidden` | `found` |
| iframe de Shop Pay | `iframe[id*='shop-pay-login-iframe']` (`detectShopPayLoginIframe`, solo Android) dispara `login_form_detected` directamente | `found` |
| Eventos | `login_form_field_detected {fieldType: "email_or_userid" \| "password"}`, `login_form_detected {}`, `login_form_field_focused {fieldType}`, `login_submit_button_clicked {}` (en el `submit` del formulario) | `found` |
| Datos enviados | Solo tipos de campo y señales de eventos; ni valores escritos ni contenido de la página | `found` |
| Consumidor nativo / UI | Solo se localizó el registro de `IABAPMJSHandler` en `IABWebCoreActivity`; no se trazó si los eventos activan una UI de credential manager | `unknown` |

### 6.2 Hooks genéricos de autorrelleno (`iabjs_autofill_form_detection`, `iabjs_autofill_form_fill`)

| Elemento | Comportamiento | Nivel |
|------|-----------|------|
| Listeners | `focusin`, `focusout`, `click`, `submit` en fase de captura; protegidos por `window.__autofillListenersAttached` | `found` |
| Elementos elegibles | `INPUT`, `TEXTAREA`, `SELECT`, tipo distinto de `hidden`/`submit`/`button` | `found` |
| `requestAutoFill` | Se envía en `focusin` / `click` solo cuando el campo está vacío: `{selectedAutoCompleteTag, fieldId, eventType}` (`fieldId` = id, si no name) | `found` |
| `notifyAutofillFocusoutEventV2` | `{fieldId}` | `found` |
| `formSubmitted` | `{}` en cualquier envío de formulario | `found` |
| Relleno | `autofill_form_fill`: fija el `value` de la primera coincidencia `[autocomplete*="<k>"]`, dispara `input` y `change` | `found` |
| Manejo nativo | strings `requestAutoFill` / `formSubmitted` en `X/TRh`, `X/Tkf`, `X/UIe`; comportamiento no trazado; en 2.26.34.4 `requestAutoFill` aparecía en `L2M` / `C46100Kyw` | `found` (strings), manejo `unknown` |

### 6.3 Campos de pago (`iabjs_autofill_payment_detection`, 2328 B, nuevo en 2.26.49.6)

| Elemento | Comportamiento | Nivel |
|------|-----------|------|
| Tags | `cc-csc`, `cc-exp-month`, `cc-exp-year`, `cc-exp`, `cc-name`, `cc-number`, clasificados por token `autocomplete` explícito (cualquier token `cc-*`, `on`/`off` ignorados) o por regex sobre `name` + `id` + `placeholder` + `aria-label` | `found` |
| Inputs elegibles | `INPUT` con type en `text`, `tel`, `number`, vacío; o `SELECT` | `found` |
| Señal a nivel de campo | `requestAutoFill {selectedAutoCompleteTag: <cc-tag>, fieldId, eventType}` en `focusin` y `click` | `found` |
| Al enviar | `formSubmitted {fields: [{autocomplete: <cc-tag>, value: <field value>}]}` por cada campo clasificado no vacío del formulario enviado | `found` |
| Consecuencia | Los valores de número de tarjeta, vencimiento, CVC y nombre salen de la página hacia el código nativo cuando se envía un formulario en el navegador integrado. Se desconoce la primera versión que incluye este comportamiento (2.26.49.6 no se volvió a diffear) | `found` (2.27.2.2), `unknown` (49.6) |
| Uso nativo | A dónde va `formSubmitted` con `fields` (almacenamiento, UI, red): no trazado | `unknown` |

### 6.4 Scripts menores

| Script | Comportamiento | Nivel |
|--------|-----------|------|
| `autofill_language_detect` | Idioma de la página a partir de `document.documentElement.lang`, luego `meta[http-equiv=Content-Language]`, luego `html[lang]`; se envía como `languageDetermined {languageCode}` mediante el handler iOS o el puente unificado | `found` |
| `otp_autofill` | Relleno de OTP de nativo a página en el primer `input[autocomplete=one-time-code]`; sin comprobación de origen | `found` |

---

## 7. Scripts de telemetría

| Script | Qué mide | Destino | Nivel |
|--------|------------------|------|------|
| `navigation_performance_logger_android` (21828 B) | Navigation timing, FCP, LCP (`largestContentfulPaintData`), INP/event timing (`event`, `firstEventMessage`), long tasks (`longtask`), paint (`paint`, `paintData`), long-animation-frame (LoAF) con culpa por script (`iab` vs `publisher` vs `third_party`), subresource timing con hash SHA-256 (`crypto.subtle.digest`), profundidad de scroll, número de clics, page-show / before-unload | `navigationPerformanceLoggerJavascriptInterface.postMessage(encodedObject)` | `found` (strings, 2.27.2.2); detalle de métricas `found` en 2.26.34.4 |
| `navigation_timing_logger_new` | `FBNavDomContentLoaded`, `FBNavResponseStart`, `FBNavResponseEnd`, `FBNavLoadEventEnd`, `FBNavAmpDetect`, `FBNavStatusCode` | Solo se envía `FBNavDomContentLoaded` (`DCL`, tagged); el resto va por `console.log`, con sufijo `:<documentId>` | `found` |
| `contentful_paint_logger` | FCP, LCP, INP | Las tres llamadas al puente requieren `window.webkit`; la ruta Android solo hace `console.log` de `FBNavFirstContentfulPaint` / `FBNavLargestContentfulPaint` | `found` |
| `web_vital_reporter` | INP | `console.log("FBNav" + "INP:" + value + ":" + documentId)`, sin puente | `found` |

Condicionamiento en 2.27.2.2 (`found`): el script de rendimiento primero exige que `iface.enableLoafReporting()` y `iface.enableSubresourceLogging()` sean truthy. El objeto registrado bajo `navigationPerformanceLoggerJavascriptInterface` (`X/TIq`) devuelve la constante false para ambos, de modo que el registro de LoAF y de hashes de subrecursos está estáticamente desactivado en esta ruta de registro. Otras implementaciones de la interfaz y si la condición existía en 2.26.49.6 son desconocidas. No se leyó si algún otro bloque de métricas (navigation timing, scroll, conteo de clics) está condicionado.

`detect_login_forms` y los scripts de autorrelleno leen el estado del DOM; los scripts de telemetría leen entradas de `performance` / `PerformanceObserver`. Que los scripts no contengan llamadas propias a `fetch`, `XMLHttpRequest`, `sendBeacon` ni WebSocket no se verificó con grep en 2.27.2.2 (`unknown`, punto abierto 14).

---

## 8. Scripts sin cuerpo

Smali en 2.27.2.2 produce 35 strings `sourceURL=iabjs://<name>` distintas; 16 corresponden a archivos raw (`bridge_init`, `register_proxy`, `request_idle_callback` corresponden a `iabjs_iabjs_*`), 19 no (`found`, `rg -o` sobre `smali*`). El recuento de 19 nombres sin cuerpo también se reportó para 2.26.49.6 (research archive, no rederivado).

| Grupo de nombres sin cuerpo | Nombres visibles | Nivel |
|----------------------|-------------|------|
| Scripts de estilo over-the-air | `readability`, `reader mode`, `info hub`, `bookmark`, `AI-agent context`, `form_selector_extraction_ota` (conjunto `_ota`) | nombres `found`; cuerpos y entrega `unknown` |
| Grabadores / logging | `session_replay_recorder`, `qr_code_logging` | nombres `found`; cuerpos `unknown` |
| Promo | `promo_v2` (también coincide con `IABJS_TSS_PATTERN`) | nombre `found`; cuerpo `unknown` |

El comportamiento de estos scripts no debe deducirse de los nombres. No está resuelto si se descargan, si están empaquetados en otro sitio (assets que no son `res/raw`, strings dex, un servidor) o si son código muerto. El sufijo `_ota` es solo una pista de nomenclatura (`inferred`).

---

## 9. Diferencias entre versiones (resumen)

| Tema | 2.26.34.4 | 2.26.49.6 | 2.27.2.2 |
|-------|-----------|-----------|----------|
| Número de scripts (consumer / Business) | 11 / 11 | 15 / 10 | 16 / 11 |
| Puente | nonce, `__call_iabjs_unified_bridge` | + `documentId`, `_tagged` | igual, `bridge_init` 1349 B |
| Scripts solo del consumer | ninguno | 5 scripts de autorrelleno | los mismos 5 |
| Envío de valores de pago | ninguno | script nuevo (comportamiento de valores no diffeado) | valores enviados en `formSubmitted` |
| Condicionamiento del logger de rendimiento | no presente en las notas | unknown | condiciones `enableLoafReporting` / `enableSubresourceLogging`, constante false |
| Ids de clase nativos | `C43125Jkh`, `L34`, `L8J`, ... | `smali_classes11` (`X/Lbb`, `MFB`, `Ma9`, `LXe`, `MIF`) | `X/TKL`, `X/Txm`, `X/TRM`, `X/TI0`, `X/TIq`, `X/Rxm`, `X/UGF` |
| Global privacy control | ninguno | ninguno | `global_privacy_control` |

Las tres columnas son `found` en su versión respectiva (evidencia del research archive para 34.4 y 49.6; archivos leídos para 2.27.2.2).

---

## 10. Notas / límites

- Solo estático. No se cargó ninguna página del navegador integrado, no se observó ninguna llamada al puente, nada está `tested`. `found` aquí significa leído en recursos raw, manifest o smali; no significa que el comportamiento se haya ejercitado.
- Los ids de clase ofuscados (`X/TKL`, `X/Txm`, `X/TRM`, ...) son ids de 2.27.2.2 y rotan por build; los ids de 2.26.34.4 y 2.26.49.6 se mantienen etiquetados con sus versiones.
- La evidencia del research archive en 2.26.34.4 (11 copias de scripts guardadas en `research/2.26.34.4/`) y en 2.26.49.6 (reverificación, sin árbol local) se reutilizó, sin releerla, para todas las heurísticas que no figuran como recomprobadas en 2.27.2.2 (heurísticas de login-form, lista de métricas de rendimiento).
- Recomprobado en 2.27.2.2 leyendo archivos aquí: inventario de recursos raw y tamaños (consumer y Business), conjunto de archivos Business-vs-consumer, `bridge_init`, `register_proxy`, `request_idle_callback`, `autofill_*`, `otp_autofill`, `global_privacy_control`, declaraciones de activity del manifest, lista de hits de `iabjs_unified_bridge` en smali, presencia de strings clave en `detect_login_forms` y en el logger de rendimiento. Los detalles smali de `X/TKL`, `X/Txm`, `X/TRM`, `X/TIq`, `X/UGF`, `X/W09` provienen de la recomprobación 2.27.2.2 del research archive (no releídos en esta pasada).
- Este reporte no cubre el cliente iOS, el WebView de WhatsApp Flows ni los componentes `WebView` de Bloks (están en `WA_SERVER_DRIVEN_UI.md`).

Puntos abiertos (`unknown`):

| # | Elemento |
|---|------|
| 1 | Dónde se sustituye el nonce en la plantilla `%s`, y la vida útil del nonce (por página, por navegación, por sesión) |
| 2 | Conjunto de orígenes permitidos pasado a `addWebMessageListener` para `iabjs_unified_bridge` (solo se conoce `{"*"}` para `global_privacy_control`) |
| 3 | Si el listener del puente corre en un mundo JS aislado en 2.27.2.2 (mundo aislado `iab_js` hallado en 2.26.41.6) y, por tanto, si los scripts de la página pueden leer el nonce |
| 4 | Manejo nativo de `requestAutoFill`, `formSubmitted` (`X/TRh`, `X/Tkf`, `X/UIe`) y de los eventos de login-form de `IABAPMJSHandler`; si resulta en una UI de credential manager o de autorrelleno |
| 5 | A dónde van los valores de los campos de tarjeta de `autofill_payment_detection` tras `formSubmitted` |
| 6 | Si `iabjs_autofill_payment_detection` enviaba valores de campo en 2.26.49.6 |
| 7 | Qué selecciona el valor `"true"` para `global_privacy_control` en `X/UGF`, y qué ajuste de usuario lo controla |
| 8 | Si `X/TIq` es la única implementación de la interfaz de rendimiento, y si la condición de LoAF / subrecursos existía en 2.26.49.6 |
| 9 | Cuerpos y entrega de los 19 nombres `sourceURL=iabjs://` sin cuerpo (sección 8) |
| 10 | Significado de los tres slots de plantilla de `autofill_execute_callback` |
| 11 | Ajustes del WebView de las activities iab (JavaScript, acceso a archivos, allowlist de URL, `shouldOverrideUrlLoading`, safe-browsing); no se leyeron aquí, así que no hay documentada ninguna allowlist de URL para el navegador integrado |
| 12 | `X/R3A` y `X/HZA` también contienen `invalid_nonce`; su relación con `X/TRM` |
| 13 | Cableado nativo iOS de los nombres de `messageHandlers` |
| 14 | Si los scripts contienen alguna primitiva de red propia (no se hizo grep para 2.27.2.2) |

Recuento de elementos desconocidos o sin verificar en este reporte: 14.
