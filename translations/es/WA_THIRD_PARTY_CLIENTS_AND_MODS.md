<!-- src-sha1: 17ee6017db300fcb716e98ab1405360449dbd38b -->
# WhatsApp Clientes de terceros y mods — Full RE Report
**Versión:** 2.27.2.2 | **Fecha:** 2026-12-31
**Alcance:** comparación a nivel de análisis de tres artefactos de terceros que tocan WhatsApp sin ser la app original — `zapo-js` (cliente de protocolo desde cero), WAEnhancer (`com.wmods.wppenhacer`, módulo de hooks Xposed/LSPosed) y FaWhatsApp (`com.fawhatsapp`, repack de la familia GBWhatsApp/YoWhatsApp) — qué cambia o implementa cada uno, qué expone a la detección y qué código de WhatsApp original (2.27.2.2 consumer y Business) lo observa o lo ignora

---

## 1. Resumen

Se cubren tres tipos estructuralmente distintos de software no oficial. Se diferencian en dónde se ejecutan, qué capa original reemplazan y, por tanto, en qué puede observar de ellos el cliente original.

| Artefacto | Tipo | Se ejecuta como | Código de WhatsApp original presente en tiempo de ejecución | Base de evidencia |
|----------|------|---------|-----------------------------------------|----------------|
| `zapo-js` (npm) | Implementación TypeScript desde cero del protocolo multidispositivo de WhatsApp Web | Proceso separado (Node/navegador); nunca ejecuta código de WhatsApp | ninguno | instantánea de documentación de terceros (2026-08-28), no es evidencia de WhatsApp; afirmaciones de protocolo verificadas por muestreo contra 2.27.2.2 |
| WAEnhancer / WPPEnhacer (`com.wmods.wppenhacer`) | Módulo Xposed/LSPosed | Dentro del proceso `com.whatsapp` | todo (el módulo lo hookea) | artefactos en el dispositivo de una instalación modificada (captura del data-root 2026-08-28) + barridos de ausencia en builds originales |
| FaWhatsApp (`com.fawhatsapp`) | APK de cliente reempaquetado y rebrandeado de la familia GB | Paquete propio, firma propia | una copia modificada (repack) | análisis estático de un archivo APK (llamado `WhatsApp_2.26.28.78.apk`), jadx de un solo DEX + recursos de apktool |

Los niveles de evidencia siguen `IMPORTANT.md` del research archive: `found` (leído en código, recursos o archivos), `inferred` (derivado de `found`), `unknown`. Nada de esto está `tested` en un servidor real. Todo es estático.

Límite del alcance: este reporte compara los tres artefactos. La mecánica de la pila de detección original está en otros reportes y se enlaza, no se repite:

| Tema | Reporte |
|-------|--------|
| Sonda `is_whatsapp_plus_user`, barrido de ausencia de frameworks de hooks, UI de baneo WFAC, superficie de ataque de WaEnhancer | [`WA_CLIENT_MOD_DETECTION.md`](WA_CLIENT_MOD_DETECTION.md) |
| Atestación de Keystore, Play Integrity, WASafe, autocomprobación de firma, origen de instalación, §9 clientes Baileys/de protocolo | [`WA_CLIENT_INTEGRITY.md`](WA_CLIENT_INTEGRITY.md) |
| Handshake Noise de chatd, `ClientPayload`, `UserAgent`, puertos | [`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) |
| Códec de nodos binarios (stanza) | [`WA_BINARY_NODE_ENCODING.md`](WA_BINARY_NODE_ENCODING.md) |
| Emparejamiento del lado primario, `DeviceProps`, identidad ADV | [`WA_LINKED_DEVICE_PAIRING.md`](WA_LINKED_DEVICE_PAIRING.md) |
| Canal de sincronización de app-state | [`WA_APPSTATE_SYNC.md`](WA_APPSTATE_SYNC.md) |
| Catálogo de `doc_id` GraphQL/MEX | [`WA_GRAPHQL_MEX_IDS.md`](WA_GRAPHQL_MEX_IDS.md) |
| Tokens de privacidad (`tctoken`) | [`WA_TCTOKEN_CSTOKEN.md`](WA_TCTOKEN_CSTOKEN.md) |
| Máquina de estados de baneo | [`WA_BAN_SYSTEM_DEEP_EN.md`](WA_BAN_SYSTEM_DEEP_EN.md) |
| Qué archivos del dispositivo los escribe un mod y no el original | [`WA_LOCAL_STORAGE_CACHE_TELEMETRY.md`](WA_LOCAL_STORAGE_CACHE_TELEMETRY.md) §8.2, [`WA_LOCAL_STORAGE.md`](WA_LOCAL_STORAGE.md) |

Ningún reporte existente cubre zapo-js ni FaWhatsApp. WAEnhancer solo se cubre como sección de superficie de ataque (`WA_CLIENT_MOD_DETECTION.md` §5); este reporte añade la comparación entre artefactos y no vuelve a derivar esa sección.

### 1.1 Versiones y etiquetas

| Elemento | Versión | Nota |
|------|---------|------|
| Builds originales comprobados | 2.27.2.2 consumer (`com.whatsapp`) y Business (`com.whatsapp.w4b`) | greps de ausencia/presencia sobre `smali*`, `assets`, `res`, manifest (§6) |
| Evidencia original anterior | 2.26.49.6, 2.26.41.6 | etiquetada en línea donde una afirmación o un id de clase proviene de ahí |
| Documentación de zapo-js | instantánea 2026-08-28, versión del paquete no registrada | `unknown` qué versión upstream; la documentación dice "1.0, semver" |
| Artefactos de WAEnhancer | capturados en un dispositivo con un build de la era 34.x (ver `WA_LOCAL_STORAGE_CACHE_TELEMETRY.md` §8.2) | la versión propia del mod no se registró (`unknown`) |
| APK de FaWhatsApp | archivo llamado `WhatsApp_2.26.28.78.apk`, base del mod "GBWhatsApp V34.00" según su propio asset de créditos | el nombre del archivo es el único marcador de versión (`found`); no se afirma equivalencia con ningún build original |

Los ids de clases ofuscadas rotan en cada build. Los ids de abajo indican el build en el que se leyeron.

---

## 2. Matriz de comparación

| Eje | `zapo-js` | WAEnhancer | FaWhatsApp |
|------|-----------|------------|------------|
| ¿Reemplaza el código original? | el cliente entero; el APK original no interviene | no; modifica en tiempo de ejecución el comportamiento del código original | sí; distribuye una copia modificada bajo su propio paquete |
| ¿Se ejecuta la capa Java/UI original? | no | sí, hookeada | sí, modificada, más librerías del mod |
| ¿Se ejecutan las libs nativas originales? | no | sí (intactas, `inferred`) | sí (incluidas), más sus propias `libsaleh.so` / `libabu9aleh.so` |
| Identidad del proceso | no es la app | `com.whatsapp` | `com.fawhatsapp` |
| Firma del APK | n/a | firma original (Play), el módulo es un APK aparte | refirmado (otro certificado, `inferred` del repack) |
| Dónde vive la lógica | librería JS/TS | dex del módulo Xposed, resolución de clases en tiempo de ejecución | capas Java del mod (GB/Yo/Abood/`abu9aleh`) + libs nativas stripped |
| Qué cambia | nada en WhatsApp; reimplementa el comportamiento del cliente | manejo de presencia, revocación y confirmaciones de lectura, visibilidad de stanzas (§4.3) | funciones de UI/comportamiento, rebranding, edición de chats solo local (§5.3) |
| Estado local que añade | store enchufable (SQL, Redis, Mongo, memoria) | prefs, dos BD SQLite, registro de stanzas, diagnósticos de hooks en el directorio de datos original | su propio directorio de datos de la app; no examinado |
| Protocolo de red | lo habla desde cero (según su documentación) | lo habla el cliente original; el mod puede alterar lo que se envía (rutas hookeadas) | lo habla el cliente derivado del original |
| Registro de número | ninguno (según la documentación: solo credenciales ya emparejadas) | original | derivado del original |
| Detección original del lado del cliente que puede observarlo | ninguna (no se ejecuta código original) | solo sondas genéricas (§6) | solo sondas genéricas, más diferencias de paquete/firma (§6) |
| Detección de mods por nombre en el original | ninguna | ninguna | ninguna |

---

## 3. `zapo-js` — cliente de protocolo independiente

Fuente: `Etc/zapo-comparison.md` en el research archive, que a su vez es un resumen de la documentación propia del proyecto de terceros. El research archive lo marca como no evidencia de ingeniería inversa. Toda afirmación de abajo sobre zapo es "según su propia documentación" (`inferred` como mucho respecto a WhatsApp; `unknown` respecto a cómo se comporta).

### 3.1 Qué es

| Elemento | Afirmación (según la propia documentación de zapo) |
|------|----------------------------------|
| Origen | implementación TypeScript desde cero; explícitamente no es un wrapper ni un fork de Baileys |
| Fuente de verdad declarada | el cliente de WhatsApp Web desofuscado; artefactos de esquemas protobuf / app-state / MEX generados por un proyecto de especificación externo |
| Objetivo | cargas de bots/automatización multisesión de alta escala; declara 1.0 y semver |
| Transporte | WebSocket (navegador/Node) o TCP crudo ("modo móvil") -> handshake estilo Noise `XX` (Curve25519, AES-GCM, SHA-256) -> códec de stanzas binarias -> correlación de IQ por id de stanza -> E2E Signal |
| Modelo de identidad | companion multidispositivo; solo se conecta con credenciales ya emparejadas; sin registro de números nuevos |
| Direccionamiento | prefiere LID sobre JID de número de teléfono cuando está disponible |
| Reconexión | se deja al llamador (igual que Baileys) |

### 3.2 Arquitectura y diferencias con Baileys

| Aspecto | zapo-js | Baileys (como contraste) |
|--------|---------|------------------------|
| Forma del cliente | `WaClient` fino (ciclo de vida, auth, eventos tipados) + coordinadores por dominio (`message`, `group`, `newsletter`, `presence`, `chat`, `privacy`, `profile`, `business`, `bot`, `email`, `status`, `broadcastList`, `auth`, `lowlevel`) | métodos de socket planos en un solo objeto |
| Persistencia | `createStore({ backends, providers })`; cada dominio (`auth`, `signal`, `preKey`, `session`, `identity`, `senderKey`, `appState`, `privacyToken`, opcionalmente `messages`/`threads`/`contacts`) debe asignarse explícitamente una vez que existe algún backend; `cacheLayer` LRU opcional; un único escritor por `sessionId` | objeto `AuthenticationState` (`creds` + almacén de claves), el llamador conecta `creds.update` |
| Backends | memoria, SQLite, PostgreSQL, MySQL, Redis, MongoDB, `WaStoreBackend` personalizado | archivo/JSON o personalizado |
| Ámbito de sesión | cada consulta al store y el cliente acotados por `sessionId` explícito (multi-tenant de primera clase) | un único estado de auth por socket |
| Eventos | un evento tipado por cada asunto en el cliente (`message`, `receipt`, `group`, `auth_qr`, `auth_paired`, ...) | un único emisor `ev` |
| API de envío | `client.message.send(to, content)`; el contenido es una unión discriminada por `type` o un `Proto.IMessage` crudo; los atributos de stanza `type`/media-type/`polltype`/`event_type` se resuelven a partir del campo proto rellenado | convención de forma por clave |
| Migración | paquete aparte `wa-store-migrate` convierte una instantánea Baileys `{ creds, keys }` en una instantánea de store de zapo; documentado como sin pérdidas para los dominios Signal con advertencias menores (solo se conserva el último estado de sender-key; las marcas de tiempo de privacy-token pierden precisión sub-segundo) | n/a |
| Registro de número | ninguno | soportado en forks de modo móvil |

Todas las filas: `unknown` frente a WhatsApp (describen una librería, no la app). El comportamiento del lado Baileys del fork propio de este repo está cubierto en `WA_CLIENT_INTEGRITY.md` §9 y `WA_LINKED_DEVICE_PAIRING.md` §10.

### 3.3 Afirmaciones de protocolo comprobadas contra el original 2.27.2.2

Solo se comprobaron los hechos del protocolo de WhatsApp que zapo transmite (presencia de cadenas/proto en el build de Android). La presencia muestra que la constante se distribuye, no cómo se usa en la red.

| Afirmación de zapo | Resultado en el original 2.27.2.2 | Nivel | Reporte de detalle |
|------------|-----------------------|------|----------------|
| Noise `XX` (Curve25519, AES-GCM, SHA-256) | literal `Noise_XX_25519_AESGCM_SHA256` en 1 archivo smali (consumer) y 1 en Business (comprobación propia) | `found` | [`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) |
| Códec de nodos binarios con diccionario de tokens | códec presente: cadena guarda `server to client stanza fragmentation not supported` en `smali/X/15j` (era `X/14Y` en 2.26.49.6); tabla de tokens no re-diffeada | `found` (códec) / `unknown` (tabla) | [`WA_BINARY_NODE_ENCODING.md`](WA_BINARY_NODE_ENCODING.md) |
| Tipos de payload `msg` / `pkmsg` / `skmsg` | `"pkmsg"` en 10 y `"skmsg"` en 6 archivos smali (recuento del research archive); lógica de fanout no releída | `found` (presencia) | [`WA_MESSAGE_STANZA_EXTENSIONS.md`](WA_MESSAGE_STANZA_EXTENSIONS.md) |
| `deviceSentMessage` copia a los otros dispositivos propios | campo presente en el proto desofuscado de 2.27.2.2 (un campo protobuf, no una cadena smali) | `found` | |
| `addressing_mode` de grupo (PN vs LID) | `"addressing_mode"` en 15 archivos smali; valores enviados por grupo no releídos | `found` (presencia) / `unknown` (valores) | [`WA_GROUPS_AND_COMMUNITIES.md`](WA_GROUPS_AND_COMMUNITIES.md) |
| App-state es un canal aparte cifrado, con MAC y LT-hash | no se volvió a comprobar en la pasada de zapo | `unknown` aquí; ver reporte | [`WA_APPSTATE_SYNC.md`](WA_APPSTATE_SYNC.md) |
| Los medios se cifran en el cliente (AES-CBC + HMAC), se suben fuera de banda | `AES/CBC/PKCS5Padding` en 17 archivos smali; cadena info de la clave de medios `WhatsApp Image Keys` en 1 archivo; calendario de claves y HMAC no re-derivados | `found` (primitiva) / `unknown` (esquema) | [`WA_MEDIA_UPLOAD.md`](WA_MEDIA_UPLOAD.md) |
| Las superficies más nuevas viajan por GraphQL-sobre-IQ (MEX) | literal `w:mex` en 1 archivo smali; el catálogo de doc_id se movió: 19 ops nuevas, 1 eliminada, 16 doc_ids rotados frente a 2.26.49.6 | `found` | [`WA_GRAPHQL_MEX_IDS.md`](WA_GRAPHQL_MEX_IDS.md) |
| Atributos de stanza `polltype` / `event_type` | nombres presentes en 11 / 29 archivos smali; lógica de mapeo no releída | `found` (presencia) | [`WA_POLLS.md`](WA_POLLS.md), [`WA_EVENTS.md`](WA_EVENTS.md) |
| Taxonomía de envío que respalda los mensajes (`pollUpdateMessage`, `eventMessage`, `eventResponseMessage`, `pinInChatMessage`, `keepInChatMessage`, `ptvMessage`, `stickerPackMessage`, `encReactionMessage`) | todos presentes en el proto desofuscado de 2.27.2.2; diff de proto frente a 2.26.49.6: 1046 idénticas, 37 cambiadas, 16 clases sin pareja; no se comprobó si estos ocho están entre los cambiados | `found` (presencia) / `unknown` (delta) | |
| Dominio de persistencia `privacyToken` | nombre de red `"privacy_token"` en 11 archivos smali | `found` | [`WA_TCTOKEN_CSTOKEN.md`](WA_TCTOKEN_CSTOKEN.md) |
| Estructura del store, herramienta de migración, sin registro, postura de reconexión | no son hechos de WhatsApp | `unknown` | |

Neto: ninguna afirmación de protocolo de zapo necesitó corrección para 2.27.2.2. Esto es la consistencia de la descripción de un tercero con constantes que se distribuyen en el build, no una validación de la implementación de zapo.

### 3.4 Exposición a la detección y reacción del lado de WhatsApp

| Pregunta | Respuesta | Nivel |
|----------|--------|------|
| ¿Se ejecuta alguna comprobación original del lado del cliente contra una sesión zapo? | No. El código de atestación, firma, origen de instalación, root/emulador y WASafe se ejecuta en la app Android; un cliente de protocolo nunca lo ejecuta | `found` (por construcción, `WA_CLIENT_INTEGRITY.md` §9) |
| ¿Qué ve el servidor que un cliente original enviaría y un cliente de protocolo omite? | stanzas `keystore_attestation` / `integrity_payload` y el token WASafe (cuando las rutas protegidas por flag están activas) | `found` (lado cliente de la omisión); reacción del servidor `unknown` |
| Qué es autodeclarado | `ClientPayload.UserAgent` (plataforma, versión) y `DeviceProps` (`platformType`, versión) son campos elegidos por el cliente; ningún secreto del cliente los ata | `found` ([`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) §6.2, [`WA_LINKED_DEVICE_PAIRING.md`](WA_LINKED_DEVICE_PAIRING.md)) |
| Cómo aparece un dispositivo emparejado con zapo en la cuenta | como dispositivo vinculado con sus `companion-props` autodeclarados en la lista de dispositivos del primario | `inferred` (el código de emparejamiento del lado primario acepta cualquier companion válido para ADV; no probado con zapo) |
| ¿Hay una ruta de código original que nombre o bloquee clientes de protocolo de terceros? | ninguna encontrada | `found` (ausencia; sin lista de permitidos por nombre de cliente, `WA_CLIENT_MOD_DETECTION.md` §2.2) |
| Política del servidor sobre clientes de protocolo | depende de la presencia de atestación, comportamiento, antigüedad de la cuenta | `unknown` |

---

## 4. WAEnhancer — módulo de hooks Xposed/LSPosed

Fuente: `Protocols/waenhancer-mod/info.md` (captura del data-root 2026-08-28, reverificada contra los builds originales 2.26.49.6 y 2.27.2.2 mediante barridos de ausencia). No se analizó ningún binario ni fuente del mod.

### 4.1 Mecanismo

| Elemento | Afirmación | Nivel |
|------|-----------|------|
| Entrega | módulo cargado en el proceso `com.whatsapp` por un framework tipo Xposed; lee/escribe los `shared_prefs/`, `databases/`, `files/` propios de la app | `inferred` (la clase `StanzaLogger` se resuelve a `com.wmods.wppenhacer.xposed.features.others.StanzaLogger`, nombre de clase `found`; identidad del framework `inferred`) |
| Resolución de nombres en tiempo de ejecución | "Unobfuscator" resuelve en tiempo de ejecución las clases/métodos ofuscados de WhatsApp que necesita y cachea los handles | `found` (archivos de caché y claves), mecanismo `inferred` |
| Invalidación de caché | ligada a `wae_version_name`, de modo que la caché se reconstruye cuando se actualiza WhatsApp o el mod | `found` (claves) |
| Por qué necesita el Unobfuscator | los ids originales rotan en cada build; p. ej. el componente de rollback de sender-key es `X/Gsl` en 2.26.49.6 y `X/EfQ` en 2.27.2.2, `integrity_payload` está en `X/KfA` y luego en `X/N4x`, `keystore_attestation` en `X/1mY`+`X/2FB` y luego en `X/2HN`+`X/1o7`, mientras los literales permanecen estables | `found` (rotación observada en el original) |
| Capa tocada | capa Java/UI; no parece reemplazar la criptografía nativa ni el transporte Noise de chatd | `inferred` (no puede demostrarse desde un APK original) |

### 4.2 Huella en el dispositivo (todo escrito por el mod en el directorio de datos de WhatsApp)

| Ruta | Contenido | Nivel |
|------|---------|------|
| `shared_prefs/WaGlobal.xml` | ajustes del mod: `ghostmode` (ocultar en línea/escribiendo), `need_restart`, `pending_changes`, `ignored_version` | `found` |
| `shared_prefs/UnobfuscatorCache.xml` | caché de clases resueltas (`wae_version_name`, `loadExpirationClass`, `version`, `updateTime`) | `found` |
| `shared_prefs/UnobfuscatorCacheStrings.xml` | ids de recursos de cadenas de WhatsApp que consultó (`mystatus`, `messagedeleted`, `online`, `groups`, `lastseensun%s`, ...) | `found` |
| `databases/com_waenhancer_message_history.db` | almacén anti-revocación: tablas `MessageHistory`, `hide_seen_messages` | `found` |
| `databases/MessageHistory.db` | variante respaldada por Room de las mismas tablas (WhatsApp original no usa Room para el almacenamiento de mensajes) | `found` |
| `files/wae_stanzas.txt` | registro en texto plano de las stanzas que el cliente envía/recibe, escrito por `StanzaLogger.logStanza(...)`; contiene metadatos y contenido de mensajes, no reproducidos aquí | `found` |
| `devtrace_logs/*.jsonl` | 21 eventos JSON-line, todos `eventType:"hook_config_loaded"`, payload `{hookCount, packageName}` | `found` (forma); "diagnósticos del framework de hooks" `inferred` |
| `shared_prefs/sender_key_bucketing_rollback.xml` (`manual_enabled`, `primcomp_enabled`) | no atribuible: el experimento tiene código original (`X/EfQ` consumer, `X/DtA` Business, 2.27.2.2) pero ni el nombre del archivo ni las claves aparecen como literales en el original; no demostrado si lo fijó el mod o lo escribió el original | `unknown` (vínculo con `X/EfQ` `inferred`) |

Comprobación cruzada con el original, 2.27.2.2 consumer y Business: ninguno de `wppenhacer`, `waenhancer`, `ghostmode`, `Unobfuscator`, `StanzaLogger`, `hide_seen_messages`, `wae_version_name`, `loadExpirationClass`, `wae_stanzas`, `devtrace_logs`, `hook_config_loaded`, `com_waenhancer`, `MessageHistory.db`, `UnobfuscatorCache` aparece en smali, assets, res, manifest, `unknown/` ni en las 89 libs extraídas (research archive). Recomprobación propia en este reporte: `wppenhacer` y `waenhancer` devuelven 0 archivos en los árboles consumer y Business (`found`, ausencia). Cadenas cercanas que son del original y no guardan relación: `DirectMessageHistoryAggregator`, `FMessageHistorySyncNotification`, `deprecatedMessageHistoryBundle_`, `wae_commerce_merge` (`X/JRB`, un flag de comercio).

### 4.3 Qué cambia (por función, descriptivo)

| Función | Cambio de comportamiento | Evidencia | Nivel |
|---------|--------------------|----------|------|
| Modo fantasma | suprime la presencia en línea/escribiendo (ajuste `ghostmode`) | clave de pref | `found` (ajuste), objetivo del hook `unknown` |
| Anti-revocación | conserva una copia local de los mensajes para que "eliminar para todos" aún pueda mostrarse | tablas `MessageHistory` | `found` (store), punto de intercepción `unknown` |
| Anti-confirmación de lectura | registra los mensajes cuya confirmación de lectura se retiene (`hide_seen_messages`) | nombre de tabla | `found` (store), hook de confirmación `unknown` |
| Visibilidad de stanzas | intercepta la ruta propia de envío/recepción del cliente tras el descifrado E2E y escribe stanzas en texto plano en un archivo | `StanzaLogger`, `wae_stanzas.txt` | `found` |
| Descarga de estados/medios y otras funciones | listadas por la nota del research archive como parte del conjunto de funciones del módulo | solo descripción del research archive | `inferred` |

La intercepción de stanzas está dentro del cliente ya descifrado. No ataca Signal ni Noise.

### 4.4 Exposición a la detección y reacción del lado de WhatsApp

| Pregunta | Respuesta | Nivel |
|----------|--------|------|
| Detección nominal de WAEnhancer en el original | ninguna; ningún literal de paquete o archivo del mod en el original | `found` (ausencia) |
| Detección de frameworks de hooks (`Xposed`, `de.robv`, `LSPosed`, `Frida`, `Substrate`, `TracerPid`, Magisk/Zygisk) en smali | ninguna; solo coincidencias no relacionadas (`Exposed Dropdown Menu`, `isExposedToListExperiments`, `wam_username_exposed`, una regex de TLD que contiene `frida`) | `found` (ausencia); ver [`WA_CLIENT_MOD_DETECTION.md`](WA_CLIENT_MOD_DETECTION.md) §3 |
| Detección del lado nativo | `libwasafe.so` `WASafeSignalsPrepare` ahora ejecuta 10 comprobaciones (propiedades del sistema, una lista de bloqueo de valores, 3 sondas de archivos; códigos de acierto `0x564d01`..`0x564d0a`), cadenas decodificadas en tiempo de ejecución y sin decodificar; las 63 libs cambiadas solo se buscaron por identificadores de mods | `found` (cableado) / `unknown` (qué se sondea) |
| Señal genérica que podría dispararse | `is_whatsapp_plus_user` se dispara solo si `org.acra.ACRA` está en el classpath; si WAEnhancer lo incluye | `unknown` |
| Pila de integridad que el módulo activaría | token WAFFLE/WASafe, `keystore_attestation`, `integrity_payload`: pruebas de dispositivo/app genuinos validadas en el servidor; relevantes para una app bajo un framework, no nombradas para él | `found` (código), relevancia `inferred` |
| Distinguibilidad en el servidor de un cliente hookeado | no observable estáticamente | `unknown` |

---

## 5. FaWhatsApp — repack de la familia GB (`com.fawhatsapp`)

Fuente: `Etc/fawhatsapp-fake-chat-mod.md` (análisis estático de un archivo APK: recursos de apktool 3.0.2, jadx 1.5.6 solo sobre archivos DEX individuales; sin ejecución). El APK no está en el repo del research archive y no se volvió a abrir para este reporte.

### 5.1 Artefacto

| Campo | Valor | Nivel |
|-------|-------|------|
| Archivo | `WhatsApp_2.26.28.78.apk`, 111.163.232 bytes | `found` |
| SHA-256 | `beae62d87055d4fda171e62b3c10d371263f75bc4ab7c58cfadb57fb962f946d` | `found` |
| Paquete | `com.fawhatsapp` (manifest) | `found` |
| Base del mod | GBWhatsApp V34.00 + YoWhatsApp (`com.whatsapp.yo.*`, `com.whatsapp.youbasha.*`) + "AboodMods" (`com.AboodMods.*`) + capa propia de rebranding (`abu9aleh.*`) | `found` (espacios de nombres de paquetes y asset de créditos) |
| Distribución | acreditado en `assets/credits.html` a un distribuidor individual con cuentas de Telegram/YouTube/web (no reproducidas) | `found` |
| Libs nativas | `libsaleh.so` (268.672 B, arm64, NDK r22b) y `libabu9aleh.so`, más sus equivalentes armeabi-v7a; stripped, solo `JNI_OnLoad` exportado, ~80 métodos de `SalehMods` registrados dinámicamente | `found` |
| Cobertura de decompilación | `classes12.dex` (1152 clases) leído; `classes.dex` (3434 clases, 8 fallaron al decompilar) buscado solo parcialmente; decompilación del APK completo deliberadamente no realizada | `found` |

### 5.2 Composición (qué es un repack de la familia GB)

| Capa | Función | Nivel |
|-------|------|------|
| Núcleo derivado del original (clases ofuscadas `X.*`, `com.whatsapp.*`) | copia modificada de la app oficial; están presentes clases núcleo ofuscadas oficiales como `X.30h` | `found` |
| Librerías del mod (`com.whatsapp.yo.*`, `com.AboodMods.*`) | código de funciones, wrapper de preferencias (`shp`), una entrada de envío de mensajes (`dep.sendAMsg`, un método `native`), ayudantes de UI | `found` |
| Capa de rebranding (`abu9aleh.*`, `SalehMods`) | branding más una tabla de métodos nativos; un método nativo (`getFakeChat`) no tiene llamador Java en ninguno de los 12 archivos DEX | `found` |
| Métodos nativos | virtualizados/registrados al cargar (`classes12Init0`, `JNI_OnLoad`), sin símbolos `Java_*` | `found` (estructura), comportamiento `unknown` |

Como un repack lleva una copia modificada del código original, también lleva el código de telemetría original que no se haya eliminado (`inferred`; qué sondas sobreviven en `com.fawhatsapp` no se comprobó, `unknown`).

### 5.3 Función analizada: "Fake real-time chat" / "Modify Chat"

Descrita al nivel en que el research archive la documenta; aquí no se da ninguna receta de implementación.

| Elemento | Afirmación | Nivel |
|------|-----------|------|
| Cadenas de UI | "Modify Chat" (3 nombres de recurso), "Fake real-time chat", una advertencia de no usarla en grupos ("you may lose your data") y un aviso de que no funciona para usuarios nuevos | `found` (`strings.xml`) |
| Interruptor de activación | una clave de preferencia booleana `sammods_rtfc`; un elemento de menú por chat (etiqueta en árabe que significa "invertir mensajes") la alterna y recrea la activity | `found` |
| Alcance | solo chats 1:1; el elemento de menú se omite para JIDs de grupo | `found` |
| Superficie | dos botones extra (enviar / "recibir") en un contenedor superpuesto al área de redacción, que usa el campo de redacción real | `found` |
| Mecanismo | ambos botones llaman a la misma entrada nativa de envío; la única diferencia es un flag booleano estático (`X.30h.isFCE`, una clase núcleo original ofuscada) fijado antes de la llamada | `found` (forma de la llamada) |
| Efecto | el texto escrito se guarda y se muestra como mensaje de la otra parte en el historial local | `inferred` (el flag se escribe pero no se encontró lector, §5.5) |
| Implicación de red | sin evidencia de ninguna; la función se describe como puramente local | `inferred` (ausencia de código de red en las clases leídas) |
| Parecidos muertos | `SalehMods.getFakeChat(int)` (nativo, sin llamador Java), `com.whatsapp.yo.x.rlf` (un visor de logs), un diálogo alternativo `abu_saleh_fake_chat` en `abu9aleh.mas.extra.g` | `found` |

### 5.4 Exposición a la detección y reacción del lado de WhatsApp

| Pregunta | Respuesta | Nivel |
|----------|--------|------|
| Autocomprobación de firma | el repack está firmado con otro certificado y tiene otro nombre de paquete; la puerta original (`X/1dT`, 2.27.2.2) hashea la firma instalada contra un valor embebido y en el original es solo telemetría | `inferred` (consecuencia), puerta `found` |
| Paquete/origen de instalación | el origen de instalación se compara con `com.android.vending` en el original; un repack instalado por sideload difiere | `inferred` |
| Lista de permitidos de mods por nombre (`gbwhatsapp`, `yowhatsapp`, `fmwhatsapp`, `ogwhatsapp`, `fawhatsapp`, `abu9aleh`, `AboodMods`) | ninguna en el original 2.27.2.2 consumer ni Business; `fawhatsapp`, `abu9aleh`, `AboodMods`, `yowhatsapp`, `youbasha`, `gbwhatsapp`, `sammods_rtfc`, `isFCE` devuelven 0 archivos sobre smali, assets, res y manifest | `found` (ausencia, comprobación propia) |
| La única heurística dedicada | `is_whatsapp_plus_user` mediante `Class.forName("org.acra.ACRA")`; nombra a la familia GB/Plus en su etiqueta, pero prueba una clase de reporte de fallos, no la identidad del mod; no se sabe si `com.fawhatsapp` incluye `org.acra` | `found` (sonda) / `unknown` (acierto) |
| Funciones solo locales (edición de chats) | sin huella de red documentada; no se estudió el código original reaccionando a un registro forjado localmente | `unknown` |
| Relevancia para baneos | decisión del servidor, opaca en el cliente (`WfacBanActivity` solo muestra valores del servidor) | `found`; política del servidor `unknown` |

### 5.5 Sin resolver en el análisis fuente

| Punto abierto | Por qué |
|-----------|-----|
| Quién lee el flag de dirección y cómo se construye la fila almacenada | la clase propietaria es una de las 8 clases en las que jadx falló; requeriría análisis smali o nativo |
| Quién llama al método de setup del overlay | requiere una búsqueda de referencias completa entre DEX |
| Si la contraparte nativa de `sendAMsg` fija el flag por sí misma o reenvía a la tubería original | libs nativas no desensambladas (Ghidra no estaba conectado en esa sesión) |

---

## 6. Código del lado de WhatsApp que los observa o los ignora (2.27.2.2)

Los ids son de 2.27.2.2 salvo que se indique. Todos son telemetría/diagnóstico en el cliente; no se encontró ninguna rama que se niegue a ejecutarse (`WA_CLIENT_MOD_DETECTION.md` §1).

| Mecanismo | Consumer (2.27.2.2) | Business (2.27.2.2) | ¿Observa a zapo? | ¿Observa a WAEnhancer? | ¿Observa a FaWhatsApp? |
|-----------|---------------------|----------------------|----------------|-----------------------|-----------------------|
| Sonda `is_whatsapp_plus_user` (`Class.forName("org.acra.ACRA")`) | `X/OXo` (`wam_daily`), `X/Nc7` (contact-us `nw-wap `), `X/18P` (informe de depuración `NW-WAP-1 `); ids de 2.26.41.6 `Cdt`, `C1Z`, `C10V` | `org.acra.ACRA` en `X/180`, `X/WKG`, `X/G06` (comprobación propia; función por archivo no resuelta) | no | solo si `org.acra` está en el classpath (`unknown`) | solo si está incluido (`unknown`) |
| Puerta de autocomprobación de firma | `X/1dT` `A00(Context)J` (ventana de versión más SHA-1 del certificado de firma), llamadores `X/1bL`, `X/OhJ`, `X/Of3`, `QplUploadScheduler$QPLUploadWorker`; 2.26.41.6 `AbstractC38241gg` | no re-resuelto | no | no (firma original) | probable (refirmado), `inferred`; ninguna rama de la puerta cambia el comportamiento |
| Origen de instalación (`com.android.vending`) | `CHH` en 2.26.41.6; no re-resuelto | | no | no | probable (sideload), `inferred` |
| Flags de root / emulador / ROM personalizada | `X/00P` (`A0H` root, `A0E` emulador, `A0D` ROM personalizada, `A0F` automatización de pruebas) | | no | indirectamente (un dispositivo con root es un host típico), `inferred` | indirectamente, `inferred` |
| Sonda de VM/emulador `libwasafe.so` `WASafeSignalsPrepare` | build de 21.608 B; el campo del token indica qué comprobación se disparó | misma familia de lib | no (no se ejecuta ninguna lib) | sí, como lib original en el proceso; sondas sin decodificar | sí, si la lib está incluida sin cambios (`unknown`) |
| Atestación de Keystore / `integrity_payload` | `integrity_payload` en `JniBridge`, `X/N4x`; `keystore_attestation` en `X/2HN`, `X/1o7` | `JniBridge`, `X/FV6`; `X/2GE`, `X/1nR` | no se ejecuta; omisión visible para el servidor | se ejecuta como original | se ejecuta; una identidad de firma distinta puede afectar la atestación (`unknown`) |
| Cadenas de framework de hooks o de paquetes de mods | ninguna | ninguna | n/a | ninguna | ninguna |
| UI de baneo WFAC | `WfacBanActivity` (`smali_classes10`), ayudante `X/Hy9`, tres extras `ban_violation_*` | misma forma | solo muestra valores del servidor | igual | igual |

La rotación de ids de clase vista en esta tabla (`X/Gsl` -> `X/EfQ`, `X/KfA` -> `X/N4x`, `X/1mY`+`X/2FB` -> `X/2HN`+`X/1o7`, `Cdt`/`X/OXo`) es la razón por la que los hooks basados en nombres necesitan un resolvedor (WAEnhancer) y por la que los repacks deben reconstruirse por cada versión base (`inferred`).

---

## 7. Distinciones clave

| No confundir | Hecho |
|----------------|------|
| Cliente de protocolo (zapo, Baileys) vs mod (WAEnhancer) vs repack (FaWhatsApp) | capa distinta reemplazada: ninguna de la app original / se engancha a ella / una copia modificada de ella; el conjunto observable del lado original difiere en consecuencia (§6) |
| `is_whatsapp_plus_user` vs una lista de permitidos de mods | una sonda reflexiva de clase para una librería de reporte de fallos; no existe lista de nombres de paquetes de mods |
| Registro de stanzas por un módulo de hooks vs romper E2E | el módulo lee las stanzas después de que el cliente las descifró; la criptografía no se ataca |
| La descripción del protocolo de zapo vs evidencia de WhatsApp | la documentación de zapo es el relato de un tercero; aquí solo se comprobó la presencia de constantes |
| La ausencia de detección de un repack vs que un repack sea invisible | el código original no nombra ningún mod; la telemetría (firma, origen de instalación, ACRA, WASafe) sigue existiendo y el uso en el servidor es `unknown` |
| Funciones solo locales (edición de chats, stores de modo fantasma) vs comportamiento en la red | la función de chat falso documentada no tiene evidencia de red; el modo fantasma cambia lo que se envía (presencia), así que en principio es observable a nivel de protocolo (`inferred`) |
| "No encontrado" | significa ausente del build indicado en la fila (2.27.2.2 consumer y Business), no una afirmación sobre el servidor |

---

## 8. Flujo: qué ve el código original por artefacto

```
[zapo-js process]        no stock code ──► WebSocket/TCP ──► Noise ──► stanzas
        │                                                          (self-declared UserAgent / DeviceProps,
        │                                                           no attestation stanzas)
        ▼
[WhatsApp server]  policy on protocol clients: unknown

[com.whatsapp + Xposed module]
   hooks ──► stock Java layer runs (presence, revoke, receipt, stanza tap)
   stock probes run unchanged ──► wam_daily / contact-us / debug text / WASafe token
        │   (org.acra present? unknown;  hook strings: none;  libwasafe checks: undecoded)
        ▼
[WhatsApp server]  server-side use of telemetry: unknown

[com.fawhatsapp repack]
   modified stock core + mod layers + libsaleh/libabu9aleh
   signature / package / install source differ ──► same telemetry paths, if unpatched (unknown)
   local-only features ──► no wire footprint documented
        ▼
[WhatsApp server]  ban decision (if any) arrives as ban_violation_* extras; WfacBanActivity displays it
```

---

## 9. Notas / límites

Alcance y método:

- Solo análisis estático. No se observó tráfico, no se ejecutó ningún mod, nada está `tested`.
- zapo se evidencia con documentación, no con su código; WAEnhancer con artefactos del dispositivo y barridos de ausencia en builds originales, no con el código del mod; FaWhatsApp con un único análisis anterior de un APK que no está en el research archive.
- La nota del research archive sobre FaWhatsApp termina con una guía para reproducir la función de edición local de chats en otro cliente. Esa parte intencionadamente no se traslada; este reporte se mantiene descriptivo.
- Los resultados de ausencia son sobre smali, assets, res y manifest de los árboles apktool de 2.27.2.2 consumer y Business (comprobación propia: literales de paquetes de mods y de funciones; research archive: la lista más amplia de identificadores más las 89 libs extraídas). La ausencia de una cadena no prueba la ausencia de una comprobación, sobre todo después de que `libwasafe.so` empezó a decodificar cadenas en tiempo de ejecución.
- Reverificado en esta pasada: ausencia de `fawhatsapp`, `abu9aleh`, `AboodMods`, `yowhatsapp`, `youbasha`, `gbwhatsapp`, `wppenhacer`, `waenhancer`, `sammods_rtfc`, `isFCE`; presencia de `org.acra.ACRA` (3 archivos en cada build), `is_whatsapp_plus_user` (1 archivo en cada build), `Noise_XX_25519_AESGCM_SHA256` (1 archivo en cada build). Todo lo demás se toma del research archive con su versión indicada.

Incógnitas y puntos sin verificar:

| # | Elemento | Por qué |
|---|------|-----|
| 1 | Qué versión upstream de `zapo-js` describe la instantánea de documentación (2026-08-28) y cómo se comporta | solo documentación; sin código ni ejecución |
| 2 | Si el servidor trata una sesión emparejada con zapo de forma distinta a otros companions | no observable estáticamente; no probado |
| 3 | Afirmaciones de zapo sobre store, API y migración | describen una librería, no WhatsApp |
| 4 | Afirmaciones del canal app-state en la documentación de zapo frente a 2.27.2.2 | no re-comprobado en la pasada del research archive |
| 5 | Calendario de claves de medios y HMAC frente a la descripción de zapo | solo hay primitivas presentes |
| 6 | Si los ocho mensajes proto de la taxonomía de envío cambiaron en 2.27.2.2 | entradas del diff no inspeccionadas |
| 7 | La versión de WAEnhancer, sus objetivos de hook y su propio comportamiento anti-detección | fuente/binario del mod no analizados |
| 8 | Si WAEnhancer o algún build de la familia GB incluye `org.acra.ACRA` (¿se dispararía la única heurística?) | no se comprobó ningún build real de mod |
| 9 | Si `sender_key_bucketing_rollback.xml` lo escribe el mod o el original | los nombres de archivo y de claves no son literales en el original |
| 10 | Qué sondean las 10 comprobaciones y las 39 cadenas cifradas de `libwasafe.so` | textos planos no recuperados |
| 11 | Detección nativa de hooks/mods en las 63 libs cambiadas | buscado solo por identificadores |
| 12 | Qué sondas originales sobreviven dentro de `com.fawhatsapp` y si su firma u origen de instalación cambia alguna decisión del servidor | APK no reabierto; lado servidor inobservable |
| 13 | Lector del flag de dirección de FaWhatsApp y comportamiento del nativo `sendAMsg` | la clase propietaria falló al decompilar; libs nativas no desensambladas |
| 14 | Si el código original reacciona a un registro de mensaje forjado localmente | no estudiado |
| 15 | Uso en el servidor de `is_whatsapp_plus_user`, discrepancia de firma, origen de instalación, root y estado WASafe como entradas de baneo o confianza | del lado del servidor |
| 16 | Ids WAM 6251 / 10255 y el titular del origen de instalación en 2.27.2.2 | no re-resuelto |
| 17 | Funciones en el build Business de los tres archivos `org.acra.ACRA` (`X/180`, `X/WKG`, `X/G06`) | presencia comprobada, funciones no resueltas |
| 18 | Si el núcleo derivado del original de FaWhatsApp corresponde a algún build original concreto | el marcador de versión es solo un nombre de archivo |
