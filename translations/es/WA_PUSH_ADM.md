<!-- src-sha1: 908eea6f9cbfcd70ce434d99159de9a0529e402a -->
# Notificaciones push de WhatsApp y Amazon Device Messaging — Full RE Report
**Versión:** 2.27.2.2 | **Fecha:** 2026-12-31
**Alcance:** canales de entrega push en Android (FCM/GCM, preinstalación Meta FBNS, la ruta eliminada de Amazon Device Messaging), registro y almacenamiento de tokens, los IQ de configuración `urn:xmpp:whatsapp:push`, clave de cifrado del payload push, análisis de push entrantes (tipos `nt`), OTP de registro entregado por push, gestión de push en el cierre de sesión y qué cambió en 2.27.2.2

---

## 1. Visión general

WhatsApp Android recibe pushes de despertar y de contenido a través de hasta tres canales de proveedor. El socket chatd persistente (ver `WA_NOISE_TRANSPORT.md`) transporta todos los stanzas reales; el push es la vía fuera de banda que despierta a un cliente detenido, entrega una pista corta (opcionalmente cifrada) o lleva un OTP de registro.

| Canal | Proveedor | Punto de entrada del cliente (2.27.2.2) | Presente 2.27.2.2 | Tier |
|---------|----------|-------------------------------|------------------|------|
| FCM (etiqueta de log `GCM`) | Google Firebase Cloud Messaging | `com.whatsapp.infra.push.GcmListenerService extends FirebaseMessagingService`, `RegistrationIntentService`, `FirebaseInstanceIdReceiver` | sí, consumer y Business | `found` |
| FBNS (etiqueta de log `FBNS`) | Meta Facebook Notification Service, mediante una app de sistema de Meta preinstalada | `com.whatsapp.infra.push.WAFbnsPreloadReceiver` (`com.facebook.rti.fbns.intent.RECEIVE`), gestor de tokens `X/20c` | sí, consumer y Business; solo lado cliente, el servicio FBNS en sí no está en el APK | `found` |
| ADM (Amazon Device Messaging) | Amazon | ninguno | **no**: sin clases del SDK, sin receiver, sin permiso, sin `assets/api_key.txt`; la cadena `adm` sobrevive solo como valor enum de plataforma de la configuración push (sección 4.3) | `found` (ausencia) |
| Push de proveedores HMS / Xiaomi / OPPO / vivo | varios | ninguno | sin ruta de paquete del SDK en ningún directorio smali; las únicas entradas `huawei` del manifest son permisos de badge del launcher (sección 2.3) | `found` (ausencia) |

El push se usa para cuatro tareas (todas `found` salvo indicación):

| Tarea | Mecanismo | Sección |
|-----|-----------|---------|
| Despertar para mensajes / llamadas | mensaje de datos FCM, `nt` = `message`, `group_message`, `voip_call_offer_1on1`, `voip_call_offer_group`, `call_terminate` | 6 |
| OTP de registro | mensaje de datos FCM silencioso con `registration_code`, devuelto como `push_code` | 8 |
| Desbloqueo (IPs de respaldo, config, lista de proxies) | `nt` = `unblocking` | 6.3, `WA_CENSORSHIP_CIRCUMVENTION.md` sección 5.3 |
| Tareas de cierre de sesión / eliminación de cuenta | `LogoutPushManager` disable/re-enable, config push `<clear>` | 9 |

Referencias cruzadas en lugar de duplicación: los campos del payload de desbloqueo viven en `WA_CENSORSHIP_CIRCUMVENTION.md` (escrito contra 2.26.41.6, transportes listados allí como `ADM`, `GCM`, `FBNS`; la sección 7 lo corrige para 2.27.2.2); el flujo de registro `/v2/*` y la ubicación de `push_token` están en `WA_ACCOUNT_SECURITY.md`; la superficie exportada del manifest (incluida la eliminación del receiver ADM) está en `WA_ACCOUNT_LESS_SURFACE.md`; los namespaces de stanza en `WA_XML_STANZAS.md` (`urn:xmpp:whatsapp:push`, "Push-notification tokens").

Base de evidencia: evidencia del research archive para 2.26.36.1 (bucle push de registro, referencia cruzada con Cobalt), 2.26.38.10/2.26.41.6 (clave ADM), 2.26.49.6 y 2.27.2.2 (ausencia de ADM). Todo lo etiquetado `2.27.2.2 check` se volvió a leer directamente en los árboles apktool de 2.27.2.2 (consumer y Business) para este informe. Todo el análisis es estático.

---

## 2. Superficie del manifest (2.27.2.2)

### 2.1 Componentes push

| Componente | Tipo | Exportado | Gate | Notas |
|-----------|------|----------|------|-------|
| `com.whatsapp.infra.push.GcmListenerService` | service | no | intent `com.google.firebase.MESSAGING_EVENT` | sumidero de mensajes FCM; extiende `FirebaseMessagingService` (smali_classes8) |
| `com.google.firebase.messaging.FirebaseMessagingService` | service | no, `directBootAware` | `MESSAGING_EVENT` | entrada por defecto de la librería, también declarada |
| `com.whatsapp.infra.push.RegistrationIntentService` | service | no | `BIND_JOB_SERVICE` | job de obtención de token / reenvío de config (smali_classes2) |
| `com.google.firebase.iid.FirebaseInstanceIdReceiver` | receiver | sí | `com.google.android.c2dm.permission.SEND` | `com.google.android.c2dm.intent.RECEIVE`, meta `FINISHED_AFTER_HANDLED` = true |
| `com.whatsapp.infra.push.WAFbnsPreloadReceiver` | receiver | sí | ninguno; categoría `com.whatsapp` | acción `com.facebook.rti.fbns.intent.RECEIVE` |
| `com.google.firebase.components.ComponentDiscoveryService` | service | no | ninguno | registrars: FirebaseMessaging(+Ktx), FirebaseInstallations(+Ktx), datatransport |
| `com.google.firebase.provider.FirebaseInitProvider` | provider | no | ninguno | authority `com.whatsapp.firebaseinitprovider` (Business: `com.whatsapp.w4b.firebaseinitprovider`) |

Todo `found`, `2.27.2.2 check`. Business `com.whatsapp.w4b` lleva el mismo conjunto (mismos nombres de clase, mismo proyecto FCM, sección 3.1).

### 2.2 Permisos

| Permiso | Uso | Presente |
|------------|-----|---------|
| `com.google.android.c2dm.permission.RECEIVE` | recepción FCM (permiso c2dm heredado, aún solicitado) | consumer, Business |
| `android.permission.POST_NOTIFICATIONS` | permiso de notificaciones en tiempo de ejecución de Android 13+ | consumer, Business |
| `android.permission.WAKE_LOCK` | wakelock del procesamiento push | consumer |
| `android.permission.FOREGROUND_SERVICE*` | servicios en primer plano tipados | consumer |
| `com.amazon.device.messaging.permission.RECEIVE` | recepción ADM | **ausente** |
| `com.whatsapp.permission.RECEIVE_ADM_MESSAGE` (`PKG.permission.RECEIVE_ADM_MESSAGE`) | permiso personalizado ADM | **ausente** (ya no se declara, ver `WA_ACCOUNT_LESS_SURFACE.md`) |
| `PKG.permission.C2D_MESSAGE` | antiguo permiso personalizado de GCM | no presente |

### 2.3 Comprobaciones de ausencia (2.27.2.2 check, `found`)

| Comprobación | Resultado |
|-------|--------|
| `assets/api_key.txt` (JWT de Amazon ADM) | ausente, consumer y Business (ningún `api_key*` en `assets/`) |
| grep en smali de `com/amazon/device/messaging`, `ADMMessageReceiver`, `RECEIVE_ADM` | 0 coincidencias, todos los directorios y el manifest |
| grep en smali de `com/huawei/hms`, `com/xiaomi/mipush`, `com/heytap/msp`, `com/vivo/push` | 0 coincidencias |
| `huawei` en el manifest | 3 entradas, todas `com.huawei.android.launcher.permission.{READ_SETTINGS,WRITE_SETTINGS,CHANGE_BADGE}` (badge del icono del launcher, no push) |
| cadenas restantes de Amazon | lista de instaladores permitidos `com.amazon.venezia` (`X/JQo`, rotado desde `X/J1l` en 2.26.49.6) y entrada `<queries>` `in.amazon.mShop.android.shopping` (consumer línea 96, Business línea 100); ninguna relacionada con push |

---

## 3. Ruta de registro FCM

### 3.1 Identidad Firebase (`found`, 2.27.2.2 check)

| Valor | Recurso (`res/values/strings.xml`) | Notas |
|-------|-------------------------------------|-------|
| GCM sender id / número de proyecto `293955441834` | `gcm_defaultSenderId` | mismo valor en consumer y Business |
| Firebase app id `1:293955441834:android:7373a2d0bdfa3228` | `google_app_id` | mismo valor en consumer y Business |
| Firebase project id `whatsapp-messenger` | `project_id` | |
| Firebase API key | `google_api_key`, `google_crash_reporting_api_key` | valor no reproducido aquí (clave embebida, solo por dirección) |
| `firebase_analytics_collection_deactivated` = true | `<meta-data>` del manifest | recopilación de Firebase Analytics desactivada |

El mismo número de proyecto es el número de proyecto cloud de Play Integrity (evidencia del research archive 2.26.36.1, `setCloudProjectNumber`); ver `WA_CLIENT_INTEGRITY.md`. Ambas builds incluyen el mismo Firebase app id, así que el cliente Business registra su token bajo la app Firebase del consumer (`found` en recursos; efecto en el enrutamiento del servidor `unknown`).

### 3.2 Ciclo de vida del token (2.27.2.2 check, `found` salvo indicación)

| Paso | Clase (2.27.2.2) | Comportamiento |
|------|------------------|-----------|
| Disparador | `RegistrationIntentService` (base `X/1zU`, cuerpo de trabajo `X/1zT`) | job service; registra `RegistrationIntentService/onHandleWork/finished`; una acción de intent desconocida registra `GCM: registration intent action was unknown` |
| Inicio de Firebase | `X/1zT` | `GCM: Init firebase success:` |
| Obtención del token | `X/1zT` `blockThreadAndGetToken` | bloquea un hilo de trabajo en la tarea de Firebase; etiqueta de watchdog `gcm-get-token-stuck` (constante de timeout `0x1e` = 30, unidad no resuelta) |
| Resultado del token | `X/OHd` | lee `registrationId` del intent de resultado; registra `GCM: token retrieved successfully`, `GCM: successful token fetch returned null`, `RegistrationIntentService/token updated` |
| Persistencia | `X/OHd` | escribe `c2dm_reg_id` (cadena del token) y `c2dm_app_vers` (int, versión de la app en el momento del registro) |
| Token nuevo detectado | `X/OHd` | registra `GCM: sending client config due to new token`, fija `saved_gcm_token_server_unreg` = true hasta que el servidor tenga el token, y luego envía el IQ de config push (sección 4) |
| Otros motivos de reenvío | `X/OHd` | `GCM: sending client config due to new muted chats`, `... due to calling push payload version` (la config se reenvía cuando cambia el estado de silenciado o la versión del payload push de llamadas) |
| Token obsoleto | `X/1zT` | `GCM: verifying tokenUnregisteredOnServer deleting savedToken` |
| Fallo de seguridad | `RegistrationIntentService.A04` | `SecurityException` cuyo mensaje contiene `com.google.android.c2dm.permission.RECEIVE` o `process is bad`: registra `GCM: security exception caught; switching to long-connect` y llama a `X/1e7.A03` (borra las prefs de registro GCM); el cliente pasa a depender del socket persistente en lugar del push |

### 3.3 Adónde va el token (`found`, 2.27.2.2 check)

| Destino | Clase | Cómo |
|------|-------|-----|
| IQ de config push `<config>` para la plataforma `gcm` | `X/E2r` (consumer), `X/DIF` (Business) | sección 4 |
| `push_token` del registro (llamadas `/v2/*` atestadas) | `X/O52` (RegistrationHttpManager) | lee `c2dm_reg_id`, pone `push_token` en el mapa de la petición (bytes UTF-8 con longitud comprobada) |
| Desactivación de push en el cierre de sesión | `LogoutPushManager` | lee `c2dm_reg_id`; registra `/no gcm token available, skipping` cuando está vacío |
| Multicuenta | `X/9YP` (`AddAccountNavigator`) | `executeAddAccountFlow/pushId is null` / `is not null`, `updatePushConfigForCurrentAccount` |

---

## 4. IQ de configuración push (`urn:xmpp:whatsapp:push`)

El namespace `urn:xmpp:whatsapp:push` ("Push-notification tokens") es uno de los 29 literales de namespace con prefijo (`WA_XML_STANZAS.md`). Se localizaron tres builders en 2.27.2.2 (`found`); los nombres de atributo del stanza son literales en los builders, las formas de respuesta son `unknown`.

### 4.1 Establecer config (`X/E2r.A00`, Business `X/DIF`)

Línea de log del builder: `Sending config for platform:`. Forma del nodo (reconstruida a partir de los literales del builder; validadores estilo esquema con rangos mín/máx):

| Elemento | Atributo / hijo | Tipo / rango visto en el código | Significado (según el nombre) |
|---------|-------------------|---------------------------|--------------------|
| `<iq type="set" xmlns="urn:xmpp:whatsapp:push">` | | | petición |
| hijo config (`config`) | `id` | cadena (el token / id de registro) | id de registro push |
| | `platform` | enum `adm`, `fbns`, `gcm` | canal del proveedor |
| | `pkey` | cadena, rango `0..` acotado | material de la clave del payload push (sección 5) |
| | `num_acc` | entero hasta 2^53-1 | número de cuentas en el dispositivo |
| | `app_mute` | entero, se ven límites `0x40` / `0x400` | flag de ajustes de silenciado de toda la app |
| | `settings` | entero | bitfield de ajustes push (semántica sin resolver) |
| | `voip_payload_type` | entero | versión del payload push de llamadas (cf. log `calling push payload version`) |
| (constantes del validador) | enum de 4 cadenas numéricas y enum `0`,`1`,`2` | | significado sin resolver (sección 12) |

Qué campo corresponde a qué rango del validador se leyó de las constantes del builder; el anidamiento exacto de atributos/hijos no se trazó nodo por nodo (`inferred` para el diseño anterior, `found` para la existencia de cada literal).

### 4.2 Obtener config (`X/1od`)

`<iq type="get" xmlns="urn:xmpp:whatsapp:push"><config version=...></iq>`; la clase `X/1od extends X/0T1` toma una cadena (el valor del atributo `version`). `found`; el consumidor de la respuesta no se trazó.

### 4.3 Borrar config (`X/Jyh`, Business `X/Buh`)

Línea de log `Sending clear config for platform:`; nodo `<iq type="set" xmlns="urn:xmpp:whatsapp:push"><clear platform=...>`. El punto de llamada está dentro del flujo de eliminación de cuenta (`RemoveAccountActivity`, con una llamada MEX `MultiAccountRevokeAccount` en la misma clase; doc id `25846242091639661`, research archive `Querys/mex/managed-account.md`). Se le pasa `gcm`. El validador de plataforma de `clear` es un enum ordenado de 14 valores (`gcm` es el índice 6):

| Valor | Lectura (inferred a partir de nombres; no documentada en el código) |
|-------|--------------------------------------------------------|
| `fbns` | Meta FBNS (este cliente) |
| `gcm` | Google FCM (este cliente) |
| `apple`, `apple_dev`, `apple_inhouse` | builds iOS APNS de producción / desarrollo / enterprise |
| `ent` | build enterprise |
| `fb` | app de la familia Facebook |
| `smbi`, `smbi_dev` | app iOS Business de producción / desarrollo |
| `web` | web push |
| `wns` | Windows notification service |
| `worki`, `worki_dev`, `worki_inhouse` | variantes iOS de la familia Workplace |

`adm` **no** está en el enum de `clear`, mientras que sí está en el enum de set-config (4.1, 4.4). `found` para los literales, `inferred` para cada lectura de la columna derecha.

### 4.4 Resto de ADM (2.27.2.2 check)

El literal `adm` permanece en el enum de plataforma de set-config (`X/E2r`, valores `adm`, `fbns`, `gcm`) aunque no se incluye código cliente de ADM y el enum de `clear` (4.3) no tiene `adm`. Estado: `found` (el literal); que el enum sea un enum de esquema de servidor compartido y no una ruta cliente viva es `inferred`. Ninguna ruta de código en los árboles revisados selecciona `adm`.

---

## 5. Clave de cifrado del payload push

`PushEncryptionHelper` (`X/NtU`, 2.27.2.2 check, `found` para los hechos siguientes):

| Hecho | Detalle |
|------|--------|
| Clave | 32 bytes aleatorios (`const 0x20`), registrado `PushEncryptionHelper/created new shared secret` |
| Almacenamiento | pref `push:push_pkey_data` (guardada como array JSON, parseada en `getSavedPKey`; un fallo de parseo registra `getSavedPKey failed to parse`) |
| Momento de generación | pref `push:push_pkey_generate_ts` |
| Caducidad | clave regenerada cuando supera `0x9a7ec800` ms = 2.592.000.000 ms = **30 días** (`isKeyExpired yes`) |
| Sincronización con el servidor | se registra `pKey hash mismatch with server` cuando el hash informado por el servidor difiere; la clave se envía como `pkey` en el IQ de config push (4.1) |
| Puntos de entrada de descifrado | `decryptPushPayloadInternal`, `decryptPushPayloadToJSON` (errores: `bad JSON`, `bad payload attributes`, `missing payload attributes`), `decryptPushPayloadForInactiveAccounts` (multicuenta: prueba la pKey de cada cuenta inactiva) |
| Formato en el cable | objeto JSON con claves `payload`, `IV`, `tag` (leído en `X/O3E`) |

El cifrado y el KDF no se nombran con un literal aquí; AES-GCM es `inferred` a partir de los nombres de campo `IV`/`tag` (misma inferencia que en `WA_CENSORSHIP_CIRCUMVENTION.md`). La relación entre el hash de `pkey` y los campos FCM `enc_p/enc_iv/enc_c/enc_t` (sección 6.1) no se resolvió.

---

## 6. Push entrante

### 6.1 Claves de datos FCM leídas por `GcmListenerService.onMessageReceived` (2.27.2.2 check, `found`)

| Clave | Grupo | Uso |
|-----|-------|-----|
| `from`, `message_type`, `collapse_key` | envelope FCM | metadatos FCM simples |
| `google.sent_time`, `google.priority`, `google.original_priority`, `google.delivered_priority`, `google.priority_reduced` | prioridad FCM | registrados como `originalPriority`, `deliveredPriority`, `providerSentTime`; guarda `Invalid sent time:` |
| `pim` | WhatsApp | JSON `push_infra_metadata`; se lee la clave `pjid`; un JSON inválido registra `invalid push_infra_metadata:` |
| `id`, `ip`, `cl_sess`, `er_ri`, `notify` | WhatsApp | id del push, `ip`, id de sesión del cliente (`sessionId`), información de enrutamiento (`routingInfo`), `notifyOnFailure` (se compara con `"1"`) |
| `push_batch_id`, `push_event_id`, `push_ts`, `push_server_timestamp` | WhatsApp | agrupación / temporización; `pushTs` |
| `pn` | WhatsApp | presente en 2.26.36.1 y 2.27.2.2 (significado sin resolver) |
| `registration_code` | WhatsApp | OTP de registro (sección 8) |
| `enc_p`, `enc_iv`, `enc_c`, `enc_t` | WhatsApp | campos de payload cifrado (flag `has encPayload` en los logs) |
| `data_payload_title`, `data_payload_body` | WhatsApp | campos de texto para mostrar |
| `pf` | WhatsApp | registrado como `pf=`; significado sin resolver |

Etiquetas de log del procesamiento: `IncomingPushHandler/pushWait type=` con tipo `group`, `1to1` o `call` más `heldMs` / `budgetMs` (una espera con presupuesto de tiempo por clase de push); `PushProcessingReturnManager/waitForProcessing interrupted`; se adquiere un wakelock para el procesamiento push (`acquiring push processing wakelock for`). Presupuestos numéricos sin resolver.

### 6.2 Etiquetas de handler y transporte (`X/O3E`, Business `X/QMF`)

`IncomingPushHandler` registra `<label> push received; id=...; pushTransport=<int>; pushNonce is empty=...; has encPayload=...; pushProvider=<int>; providerSentTime=...; pf=...`. La etiqueta es `FBNS` cuando el push llegó por la ruta FBNS, y `GCM` en caso contrario.

Cambio respecto a 2.26.41.6 (`WA_CENSORSHIP_CIRCUMVENTION.md`: transportes `ADM`, `GCM`, `FBNS`): el conjunto de etiquetas en 2.27.2.2 es **solo `FBNS` / `GCM`**; la cadena `ADM` no está presente en el handler (`found`, 2.27.2.2 check). Otras prefs: `push:most_recent_push_received_ts`, `push:recent_push_ts`, `push:recent_push_transport`; claves de métricas `is_duplicate_push_dropped`, `unread_messages_count`, `logins_with_messages`.

### 6.3 Tipos de payload `nt` (`PushPayloadParser/fromJSON`, 2.27.2.2 check, `found`)

| `nt` | Claves de payload leídas | Efecto |
|------|-------------------|--------|
| `message` | `from_jid`, `display_name`, `sender_pn` | pista de mensaje 1:1 |
| `group_message` | `group_jid`, `participant_jid`, `from_jid`, `participant_pn`, `display_name` | pista de mensaje de grupo |
| `voip_call_offer_1on1` | `call_id`, `from_device_jid`, `from_username`, `video_call`, `offer_ts_sec`, `offer_push_timeout_sec`, `from_pn` | llamada 1:1 entrante |
| `voip_call_offer_group` | igual que arriba más `group_jid` | llamada de grupo entrante |
| `call_terminate` | `call_id` | cancela un push de llamada pendiente |
| `wfac_ban` | `decision` | push de decisión de baneo (`WA_BAN_SYSTEM_DEEP_EN.md`) |
| `unblocking` | `fbips`, `unblocking_props`, `psl` | ver `WA_CENSORSHIP_CIRCUMVENTION.md` sección 5.3 |
| `pre_reg`, `post_reg` | se construye en un mapa con `registration_code`, `content_title`, `content_text`, `push_payload` | pushes de la fase de registro |
| `reserved_username_activation` | `version`, `event_id` | **nuevo en este informe**: pista de activación de reserva de nombre de usuario (clase `X/Mt5` construida a partir de `nt`, `version`, `event_id`); no estaba en el research archive ni en otros documentos antes de esta comprobación; presencia en versiones anteriores no comprobada |
| cualquier otro | | registrado `PushPayloadParser/fromJSON unknown nt:` |

`reserved_username_activation` encaja con el estado de nombre de usuario `RESERVED` (`WA_USERNAME.md`), pero el disparador del lado servidor y el consumidor cliente de `X/Mt5` no se trazaron (vínculo `inferred`).

---

## 7. FBNS (push preinstalado de Meta)

FBNS es el cliente del Facebook Notification Service que las apps de Meta usan a través de una app de sistema preinstalada. WhatsApp contiene solo el lado cliente (`found`, 2.27.2.2 check, consumer `X/20c`, Business `X/1zr`).

| Elemento | Detalle |
|------|--------|
| Receiver | `WAFbnsPreloadReceiver`, exportado, sin permiso; executor con wakelock (`FBNSPreloadWakefulExecutor/Notification skipped` al descartar) |
| Intent de registro | `com.facebook.rti.fbns.intent.REGISTER` con extras `pkg_name`, `appid` |
| Servicios destino | `com.facebook.oxygen.services.fbns.PreloadedFbnsService` (preinstalación Meta/Oxygen), `com.oculus.vrshell.notifications.fbns.VrFbnsService` (paquete `com.oculus.vrshell`; `com.oculus.horizon` también coincidió) |
| Gestor de tokens | `FbnsTokenManager/requestFbnsToken fbns-enabled:`; marcadores de traza `on_request_fbns_token_<...>_start/_end`, `on_verify_fbns_token_<...>` |
| Prefs | `fbns_token`, `fbns_app_vers`, `last_server_fbns_token` |
| Error | `FBNSPreloadClient/register failed`, `FBNSPreloadIPC/Unknown package` |
| Valor de plataforma en el servidor | `fbns` (enum de set-config y enum de 14 valores de clear, sección 4) |

Si algún dispositivo comercial preinstala el servicio FBNS para WhatsApp, y cuál prevalece cuando existen ambos tokens FCM y FBNS, es comportamiento de runtime/servidor y `unknown`.

---

## 8. OTP de registro por push

El flujo de registro `/v2/*` puede entregar el código de verificación como un push silencioso en lugar de SMS/voz. Vínculo Android reverificado en 2.27.2.2 (`found`); la mecánica de transporte por debajo del cliente Android (check-in de Google, MCS, APNS) es `inferred` a partir del cliente de referencia Cobalt y no está presente en el APK.

| Paso | Evidencia del research archive 2.26.36.1 | 2.27.2.2 check |
|------|--------------------------|----------------|
| Token anunciado | `push_token` de la pref `c2dm_reg_id` en `/v2/exist` y endpoints atestados (clase `I0R`) | `X/O52` lee `c2dm_reg_id`, pone `push_token` |
| Push del OTP | clave de datos FCM `registration_code` leída en `GcmListenerService` | misma clave en `GcmListenerService`; también gestionada en `X/O3E` (mapa `pre_reg`/`post_reg`), `X/F6r`, `X/0DE`, `X/OYW` |
| Puente de prefs | `registration_push_notif_code` (clase `IP0`) | nombre de pref presente en `X/NDM`, `X/O52`, `X/OYW`, `RequestCodeRepository` |
| Envío | `push_code` en la petición de código, pref borrada tras la comprobación exist | literal `push_code` en `com.whatsapp.registration.ui.task.RequestCodeRepository` |

La superficie de parámetros de petición/respuesta y la tabla de endpoints `/v2/*` están en `WA_ACCOUNT_SECURITY.md`; la reverificación del research archive de 2.27.2.2 no encontró cambio de comportamiento respecto a 2.26.49.6 para esta superficie, solo ids de clase rotados. Si `enc_p/enc_iv/enc_c/enc_t` envuelven el OTP o solo metadatos es `unknown`.

### 8.1 Mecánica derivada de Cobalt (`inferred`, no ejercitada, investigación del research archive 2.26.36.1)

| Etapa | Detalle (de la reimplementación Java de Cobalt, no del APK) |
|-------|--------------------------------------------------------------------|
| Check-in de Google | protobuf `AndroidCheckin` comprimido con gzip enviado al endpoint de check-in de Google devuelve un id de dispositivo y un token de seguridad |
| Firebase Installations | una petición JSON devuelve un FID confirmado y un token de auth (FID = 17 bytes aleatorios, nibble inicial `0111`, base64 URL-safe, 22 caracteres) |
| `c2dm/register3` | POST de formulario con `app`, `sender`, `device`, `cert`, `X-scope=*`, `X-appid=<fid>` devuelve el token de registro FCM |
| Stream MCS | TLS a `mtalk.google.com:5228`, byte de versión `41`, frames `[tag][varint len][protobuf]`, tags `HeartbeatPing=0`, `HeartbeatAck=1`, `LoginRequest=2`, `LoginResponse=3`, `Close=4`, `IqStanza=7`, `DataMessageStanza=8`; heartbeat cada 10 minutos; el OTP llega como entrada `app_data` `registration_code` de un `DataMessageStanza` |
| iOS APNS | topics `net.whatsapp.WhatsApp(.voip)` y `net.whatsapp.WhatsAppSMB(.voip)` (Business); OTP en un campo JSON NOTIFICATION `regcode`; activación del dispositivo con una cadena FairPlay filtrada (solo Cobalt, sin código iOS en este APK) |

Nada de esto es `tested`; el APK no contiene el cliente de check-in/MCS de Google (vive en Google Play Services) y no contiene código APNS.

---

## 9. Gestión de push en cierre de sesión y multicuenta

| Elemento | Detalle | Tier |
|------|--------|------|
| `LogoutPushManager` (`com.whatsapp.logout.core`) | en cierre de sesión suave desactiva el push GCM de la cuenta (`disable`), lo reactiva al revertir; espera la reconexión XMPP (hasta 5000 ms, `awaitXmppReconnect`); registra parámetros push: `numberOfAccounts`, `muteConfigPresent`, `muteConfigMutedChatsCount`, `muteConfigAppMuteSettingFlag`, `pKeyPresent`, `pKeyLength`; omite cuando xmpp no está conectado o no hay token (`/no gcm token available, skipping`), `/gcm/timed out` | `found`, 2.27.2.2 check; research archive 2.26.41.6: `WA_ACCOUNT_SECURITY.md` |
| Eliminación de cuenta | `RemoveAccountActivity` envía `<clear platform=gcm>` (4.3) | `found` |
| Alta multicuenta | `AddAccountNavigator/updatePushConfigForCurrentAccount` | `found` |
| Cuentas inactivas | `decryptPushPayloadForInactiveAccounts` prueba la pKey de cada cuenta inactiva | `found` |

La config push lleva `num_acc`, así que el servidor conoce el número de cuentas en el dispositivo (`inferred` a partir del nombre del atributo).

---

## 10. Almacenamiento local

| Archivo / pref | Clave | Valor | Propietario | Tier |
|-------------|-----|-------|-------|------|
| Prefs de WhatsApp (nombre de archivo no resuelto; leído mediante `X/0Eo.A02`) | `c2dm_reg_id` | token de registro FCM | WhatsApp | `found` |
| | `c2dm_app_vers` | versión de la app en el momento del token | WhatsApp | `found` |
| | `saved_gcm_token_server_unreg` | token aún no confirmado por el servidor | WhatsApp | `found` |
| | `fbns_token`, `fbns_app_vers`, `last_server_fbns_token` | token FBNS y contabilidad | WhatsApp | `found` |
| | `push:push_pkey_data`, `push:push_pkey_generate_ts` | clave del payload y hora de creación | WhatsApp | `found` |
| | `push:most_recent_push_received_ts`, `push:recent_push_ts`, `push:recent_push_transport` | contabilidad de entrega | WhatsApp | `found` |
| | `registration_push_notif_code` | OTP de registro recibido (borrado tras su uso) | WhatsApp | `found` |
| `com.google.android.gms.appid.xml` | `\|T\|<sender-id>\|*` | token FCM en caché (almacén IID de Firebase) | SDK de Firebase, no código de WhatsApp | `found` (volcado de dispositivo 2.26.47.x) |
| `com.google.firebase.messaging.xml` | flag de inicio | | SDK de Firebase | `found` |
| `FirebaseHeartBeat<b64 id>.xml`, `PersistedInstallation.<id>.json`, `generatefid.lock` | id de instalación de Firebase, caché del token de auth | | SDK de Firebase | `found` (volcado de dispositivo 2.26.47.x) |

Aquí no se registran valores. Referencia cruzada: `WA_LOCAL_STORAGE.md` (inventario de prefs). Borrado: `X/1e7` (`wa-shared-preferences/cleangcmregsettings`) elimina `c2dm_reg_id`, `c2dm_app_vers`, `saved_gcm_token_server_unreg`.

---

## 11. Historia de Amazon Device Messaging y cambios de 2.27.2.2

### 11.1 Cronología de ADM

| Versión | Consumer `com.whatsapp` | Business `com.whatsapp.w4b` | Tier | Fuente |
|---------|-------------------------|-----------------------------|------|--------|
| 2.26.36.1 | sin `api_key.txt` | no comprobado | `found` | research archive |
| 2.26.38.10 | **nuevo** `assets/api_key.txt` (único asset de texto nuevo respecto a 36.1); clases del SDK ADM `ADMMessageHandlerBase`, `ADMMessageHandlerJobBase`, `ADMMessageReceiver`; cadena `com.amazon.venezia` | n/a | `found` | research archive |
| 2.26.39.3 (Business) | | `api_key.txt` ausente | `found` | research archive |
| 2.26.41.6 | `api_key.txt` aún presente (misma forma de JWT) | | `found` | research archive |
| 2.26.49.6 | **desaparecido**: sin `api_key.txt`, sin clases ADM (grep smali + búsqueda de clases sobre 125.173 clases), sin permiso ni receiver ADM | 2.26.49.5 limpio | `found` | reverificación del research archive 2026-12-10 |
| 2.27.2.2 | sigue desaparecido (comprobación de este informe, sección 2.3) | sigue desaparecido | `found` | 2.27.2.2 check |
| 45.10 a 48.10 | versión de eliminación entre 41.6 y 49.6 | | `unknown` | no comprobado |

### 11.2 Qué era la clave ADM (histórico, 38.10 / 41.6)

`assets/api_key.txt` era un JWT compacto (`RSA-SHA256`, emisor Amazon, tipo `APIKey`) que el SDK de ADM exige para el registro (`ADM.startRegister()` lo lee). Es configuración pública del cliente, no un secreto: paquete `com.whatsapp`, un client id OAuth de Amazon, ids de familia de app/app/variante de app, endpoints `https://www.amazon.com/ap/oa` (authz) y `https://api.amazon.com/auth/o2/token` (intercambio de token), más el SHA-256 del certificado de firma de WhatsApp (`appsigSha256`) que lo vincula al APK. `found` para los campos decodificados (research archive, 38.10 y 41.6); la firma y el JWT en bruto no se almacenan.

Propósito: push en dispositivos Amazon (tablets/teléfonos Fire, instalaciones desde Amazon Appstore) sin Google Play Services. Esto es `inferred` a partir de la integración estándar de ADM (`api_key.txt` + `ADMMessageReceiver`) y sigue siendo `inferred`; ya no queda nada contra lo que probarlo. No era una integración de "Login with Amazon" ni de compras (`business_has_shopping_flow` / `fab_shopping` son flags de comercio de Business no relacionados). Solo la build consumer recibió la clave en ese ciclo; la afirmación de solo-consumer en `Etc/wa-vs-business-comparison.md` 38.10 ya no se sostiene (ninguna build tiene ADM en 2.27.2.2).

### 11.3 Qué cambió, en una tabla

| Área | 2.26.41.6 | 2.26.49.6 | 2.27.2.2 | Tier |
|------|-----------|-----------|----------|------|
| Asset de la clave ADM | presente | ausente | ausente | `found` |
| Clases del SDK ADM / receiver | presente | ausente | ausente | `found` |
| Permiso personalizado `RECEIVE_ADM_MESSAGE` | declarado | no listado de nuevo | **no declarado** | `found` |
| Etiquetas de transporte de push entrante | `ADM`, `GCM`, `FBNS` | no releído | `FBNS`, `GCM` | `found` (41.6 según `WA_CENSORSHIP_CIRCUMVENTION.md`, 2.27.2.2 según esta comprobación) |
| Enum de plataforma de config push | no leído | no leído | `adm`, `fbns`, `gcm` (el literal `adm` permanece) | `found` |
| Componentes FCM | `GcmListenerService`, `RegistrationIntentService`, `FirebaseInstanceIdReceiver`, `WAFbnsPreloadReceiver` | no releído | mismo conjunto, mismos nombres | `found` |
| FCM sender / app id | `293955441834` | confirmado (`push-registration`) | igual | `found` |
| Conjunto `nt` de `PushPayloadParser` | 9 valores (`pre_reg`, `post_reg`, `voip_call_offer_1on1`, `voip_call_offer_group`, `call_terminate`, `message`, `group_message`, `wfac_ban`, `unblocking`) | no releído | esos 9 más `reserved_username_activation` | `found` |
| Ids ofuscados | handler de push entrante `C28912ChD`/parser `CLl` (según nombrados en `WA_CENSORSHIP_CIRCUMVENTION.md`) | | `X/O3E` (Business `X/QMF`) | rota por build |
| Ids de clases de registro | `I0R`, `IP0`, `C21L` (2.26.36.1) | | `X/O52`, `RequestCodeRepository`, `X/NDM`, `X/OYW` | rota por build |

---

## 12. Distinciones clave

| No confundir | Con | Diferencia |
|----------------|------|------------|
| Literal de plataforma ADM `adm` (aún presente) | soporte ADM funcional | el literal es un valor enum de esquema; no se incluye código cliente ADM, clave ni entrada de manifest |
| Token FCM (`c2dm_reg_id`) | `push:push_pkey_data` | el token direcciona el dispositivo en Google; pkey es una clave de payload de 32 bytes a nivel de app, rotada cada 30 días |
| Etiqueta de log `GCM` | GCM heredado | la etiqueta es histórica; el servicio es Firebase Messaging (`FirebaseMessagingService`) |
| FBNS | FCM | FBNS pasa por un servicio preinstalado de Meta (`PreloadedFbnsService`, Oculus `VrFbnsService`); FCM por Google Play Services |
| `registration_code` (OTP por push) | OTP por SMS/voz | el OTP por push se entrega por FCM y se envía como `push_code`; endpoints sin cambios |
| Campo push `fbips` | stanza `<ib><fbip>` y `fallback_*` de `media_conn` | portadores distintos, ver `WA_CENSORSHIP_CIRCUMVENTION.md` |
| Archivos `FirebaseHeartBeat`/`PersistedInstallation` de Firebase | prefs de WhatsApp | artefactos de un SDK de terceros, no código de WhatsApp |
| Clear de config push `platform=gcm` | eliminación de cuenta | clear elimina el registro push de esa plataforma (flujo de eliminación de cuenta), no la cuenta |

---

## 13. Flujo de extremo a extremo

```
[App start / token refresh]
        │
        ▼
RegistrationIntentService ── Firebase getToken ──► c2dm_reg_id, c2dm_app_vers
        │ new token / mute change / call push payload version
        ▼
<iq set urn:xmpp:whatsapp:push><config id=token platform=gcm pkey=... num_acc=... app_mute=... settings=... voip_payload_type=.../>
        │                                     (X/E2r, over chatd)
        ▼
[WhatsApp server] ── stores token + pkey, chooses provider (FCM or FBNS)
        │
        ▼ push (nt = message | group_message | voip_call_offer_* | call_terminate | wfac_ban | unblocking | pre_reg | post_reg | reserved_username_activation)
[Google FCM] ──► FirebaseInstanceIdReceiver ──► GcmListenerService.onMessageReceived
[Meta FBNS ] ──► WAFbnsPreloadReceiver
        │
        ▼
IncomingPushHandler (X/O3E): wakelock, dedupe (is_duplicate_push_dropped), PushEncryptionHelper decrypt (payload/IV/tag with pkey)
        │
        ├─ message / call ─► reconnect chatd, fetch real stanzas
        ├─ unblocking ─────► fallback IPs / props / Psiphon PSL
        └─ registration_code ─► registration_push_notif_code ─► push_code on /v2 code request
```

---

## 14. Notas / límites

- Solo análisis estático (lecturas de smali/manifest/recursos de los árboles apktool de 2.27.2.2 más evidencia del research archive). Sin tráfico capturado, nada `tested`, sin push real, sin interacción con el servidor.
- Etiquetas de versión: la evidencia del research archive se mantiene en su propia versión (2.26.36.1 registro y Cobalt, 2.26.38.10 / 2.26.41.6 clave ADM, 2.26.49.6 ausencia). La versión del encabezado 2.27.2.2 es la más reciente contra la que se comprobó realmente esta página; las afirmaciones marcadas `2.27.2.2 check` se releyeron en los árboles consumer y Business. Los ids ofuscados (`X/O3E`, `X/NtU`, `X/E2r`, ...) son válidos solo para 2.27.2.2.
- No se reproducen claves, tokens, credenciales, ids de dispositivo ni datos de cuenta; la Firebase API key y el JWT de Amazon se referencian solo por dirección. El número de proyecto, el app id y el project id de Firebase son identificadores públicos del cliente.
- No reverificado en esta pasada: la mecánica derivada de Cobalt de check-in de Google / FIS / MCS / APNS (sección 8.1); la serialización de peticiones `/v2/*` del registro; el anidamiento exacto de nodos de la config push.
- El comportamiento del lado servidor (elección de proveedor, prioridad, agrupación, cómo se usa `pkey`, timeouts de push) no es observable desde el APK.

Elementos desconocidos / sin verificar:

| # | Elemento | Motivo |
|---|------|-----|
| 1 | Versión en la que se eliminaron la clave, las clases y el receiver de ADM (entre 2.26.41.6 y 2.26.49.6) | builds intermedias 45.10 a 48.10 no comprobadas |
| 2 | Por qué `adm` permanece en el enum de plataforma de la config push (esquema obsoleto vs valor vivo del servidor) | no se encontró ruta de código que lo seleccione; la lectura es `inferred` |
| 3 | Cifrado, KDF y uso exacto de `pkey` para el descifrado de `payload`/`IV`/`tag`, y su relación con FCM `enc_p/enc_iv/enc_c/enc_t` | cuerpo de descifrado en `X/O3E` no trazado; AES-GCM es `inferred` a partir de los nombres de campo |
| 4 | Significado de los enums del validador en el builder de set-config (4 cadenas numéricas, `0`/`1`/`2`) y los diseños de bits de `settings` y `app_mute` | constantes leídas, semántica sin resolver |
| 5 | Semántica de las claves FCM `pn`, `pf`, `er_ri`, `ip` y de `pim`/`pjid` (`push_infra_metadata`) | solo nombres y lecturas |
| 6 | Presupuestos de espera push por clase (`group`, `1to1`, `call`) y la unidad del watchdog `0x1e` de obtención de token | constantes numéricas sin resolver |
| 7 | Si algún dispositivo entrega realmente pushes por FBNS (y su precedencia sobre FCM) | comportamiento de runtime / servidor |
| 8 | Efecto en el servidor de que la app Business se registre bajo el Firebase app id del consumer | mismo proyecto en ambas builds, enrutamiento no observable |
| 9 | Consumidor cliente y disparador servidor de `reserved_username_activation` (`X/Mt5`) y si el `nt` existía antes de 2.27.2.2 | solo se leyeron el literal del parser y el constructor; 2.26.49.6 no se recomprobó |
| 10 | Formas de respuesta de los IQ get/set/clear de la config push | solo builders, ningún parser de respuesta trazado |
| 11 | Check-in de Google / FIS / MCS y todo el lado APNS | derivado de Cobalt (`inferred`), ausente del APK |
| 12 | Lecturas del enum de plataforma para los 14 valores de `clear` (`apple_*`, `ent`, `fb`, `smbi*`, `web`, `wns`, `worki*`) | inferidas de los nombres, no documentadas en el código |
