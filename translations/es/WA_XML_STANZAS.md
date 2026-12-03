<!-- src-sha1: 63d0fdfddd50a3be0e2677a48c4b914185cd8cc2 -->
# WhatsApp Stanzas XML — Full RE Report
**Versión:** WhatsApp Web `2.3000.1046183720` (extracción `xml-stanzas` de wa-spec) + árboles de nodos de WhatsApp Android `2.26.20.8`, literales de namespace re-verificados hasta `2.26.41.6` | **Fecha:** 2026-12-03
**Alcance:** capa de cable binario-XMPP (protocolo de stanza tunelizado por Noise), corpus de operaciones RPC IQ Smax de WhatsApp Web, tabla de despacho de stanzas push del servidor de WhatsApp Web, catálogo de namespaces `xmlns` de WhatsApp Android, protocolo de stanza VoIP `<call>` de Android, sincronización de app-state SyncD, emparejamiento de dispositivo complementario, namespaces de pagos/WAM/encrypt/ToS/reporte de bugs, deltas de namespace/versión entre plataformas (Web vs. Android)

---

## 1. Resumen

El protocolo de cable de WhatsApp por debajo del transporte Noise es un árbol de "stanza" tipo binario-XMPP (tag + atributos + hijos, la misma forma en todas las plataformas de cliente). Este informe fusiona dos temas del brain que documentan esa capa desde dos plataformas de cliente distintas y dos pipelines de extracción independientes:

| Superficie | Plataforma | Extracción | Clase de evidencia | Versión |
|---|---|---|---|---|
| Corpus de operaciones RPC IQ Smax (194 ops) | WhatsApp Web | Recorrido AST del bundle JS legible (`wa-spec` `packages/xml/`) | `found in` (nunca `tested on`) | `2.3000.1046183720` |
| Tabla de despacho de stanzas push del servidor (15 tags raíz) | WhatsApp Web | Mismo pipeline, recorrido imperativo de handlers | `found in` (nunca `tested on`) | `2.3000.1046183720` |
| Catálogo de namespace `xmlns` + árboles de nodo detallados | WhatsApp Android | Decompilación estática JADX/Kotlin | `found in` (nunca `tested on`) | `2.26.20.8` (árboles de nodo), literales de namespace re-revisados en `2.26.37.6`/`2.26.38.10`/`2.26.41.6` |

Ambas son evidencia **puramente estática**: no se capturó tráfico, no se envió ni recibió ninguna stanza de un servidor en vivo en ninguna de las dos plataformas. Todo lo que sigue es `found in` fuente (bundle JS o APK decompilado) salvo que se marque explícitamente `inferred` o `unknown`. Las dos plataformas usan **esquemas de versión numerados de forma independiente** — nada en este informe compara un número de versión de Web contra uno de Android; donde ambas documentan la misma superficie conceptual (lo más directo, la stanza `<call>`/`call`), la referencia cruzada se señala en línea, no se funde en una sola afirmación.

---

## 2. WhatsApp Web — corpus de operaciones RPC IQ Smax

### 2.1 Método de extracción

`found in` el propio README del paquete `wa-spec`. El extractor recorre cada módulo `WASmax*RPC` en el bundle de WhatsApp Web reconstruido a diario. Cada RPC vincula:

- Un builder `WASmaxOut*Request` — llama a `smax(tag, attrs, ...children)` (`smax` = `WAWap.wap`) con coercers de atributo tipados: `WAWap.CUSTOM_STRING`, `INT`, `LONG_INT`, `USER_JID`, `DEVICE_JID`, `GROUP_JID`, `NEWSLETTER_JID`, opcionalmente envueltos en `OPTIONAL(coercer, val)`.
- N parsers `WASmaxIn*Response*` — usan primitivas de `WASmaxParseUtils.*` (`assertTag`, `attrString`, `attrInt`, `attrStringEnum`, `optionalChildWithTag`, `mapChildrenWithTag(...,min,max,...)`, `contentBytes`, …) para decodificar la respuesta del servidor.
- Wrappers mixin `*BaseIQ<Type>RequestMixin` — se siguen para recuperar los atributos inyectados (`id: generateId()`, tipo `get`/`set`).
- El binding RPC envía vía `WAComms.sendSmaxStanza`, devolviendo la primera variante de parser cuyo `.success` sea true.

Las stanzas no-IQ (push del servidor) usan una ruta de recuperación distinta — ver §3.

### 2.2 Tamaño del corpus

**194 operaciones** presentes en el `index.json` de este build (clave de nivel superior `operations`). El propio README del paquete declara, contado por módulo en lugar de por operación nombrada: 121 registros RPC → 102 árboles de solicitud + 285 árboles de respuesta/entrantes, 3541 atributos, 34 xmlns, en todo el corpus IQ. Son **el mismo corpus en distinta granularidad**, no una discrepancia — `found in`.

### 2.3 Ejemplo trabajado — `CompanionHello`

`found in`. Módulo `WASmaxMdCompanionHelloRPC`, tag raíz `iq`, xmlns `md`, tipo `set`. El handshake de emparejamiento de complementario por QR/código de enlace; construido vía el mixin `WASmaxOutMdBaseIQSetRequestMixin`.

```
iq[id=<generated stanzaId>, to="s.whatsapp.net", type="set", xmlns="md"]
  link_code_companion_reg[stage="companion_hello", jid=<userJid, arg t>,
                           contact_point_type=<string, arg t>,
                           contact_point_value=<string, arg n>,
                           should_show_push_notification=<bool?, arg a>]   (min=1 max=1)
    link_code_pairing_wrapped_companion_ephemeral_pub   (presence-only, no content typed)
    companion_server_auth_key_pub                       (presence-only)
    companion_platform_id[]content=bytes                (min=1 max=1)
    companion_platform_display                          (presence-only)
    link_code_pairing_nonce                              (OPTIONAL_CHILD, min=0 max=1)
```

Respuestas (2 variantes, coincidiendo con el propio ejemplo del README): `WASmaxInMdCompanionHelloResponseError` (atributos `from`: jid, `id`: stanzaId, más cuerpo de error) y una variante de éxito `NotifyCompanion`.

### 2.4 Ejemplo trabajado — `GetGroupInfo`

`found in`. Módulo `WASmaxGroupsGetGroupInfoRPC`, tag raíz `iq`, xmlns `w:g2`, tipo `get`; mixin `WASmaxOutGroupsBaseGetGroupMixin`.

```
iq[id=<generated stanzaId>, to=<groupJid, arg t>, type="get", xmlns="w:g2"]
  query[request=<string, arg t>, phash=<string?, arg r>]   (min=1 max=1)
    add_request[admin=<userJid>, code=<string>, expiration=<int>]   (OPTIONAL_CHILD, min=0 max=1)
```

Respuestas (3 variantes): `WASmaxInGroupsGetGroupInfoResponseClientError` / `...ServerError` / `...Success`. El árbol `Success` (metadatos completos del grupo — participantes, subject, creación, descripción, ajustes efímeros) existe en `index.json` pero no se transcribe en el archivo del brain (detalle **unknown** más allá de esta referencia).

---

## 3. WhatsApp Web — tabla de despacho de stanzas push del servidor

### 3.1 Despacho por tag raíz

`found in`. Todo lo que el cliente solo *recibe*, enrutado a través del switch externo de `WAWebCommsHandleLoggedInStanza` sobre el tag raíz. El `index.json` de este build (clave `stanzas`) tiene **15 entradas de tag raíz**:

| Tag raíz | ¿Discriminado? |
|---|---|
| `ack` | no |
| `call` | fusión `__variants` (24 vías, ver §3.4) |
| `chatstate` | fusión `__variants` |
| `error` | no |
| `failure` | no |
| `ib` | no |
| `iq` | `discriminator` + mapa `variants` |
| `message` | `discriminator` + mapa `variants` |
| `notification` | `discriminator` (`type`) + mapa `variants` (29 variantes, ver §3.2) |
| `presence` | fusión `__variants` |
| `receipt` | `discriminator` (`type`) + mapa `variants` (ver §3.3) |
| `status` | no |
| `stream:error` | no |
| `success` | no |
| `xmlstreamend` | `noSchema: true` — marcador de cierre de stream, se registra/confirma, sin payload (`found in`) |

El conteo de titular del propio README para esta superficie, contado por módulo-handler en lugar de por tag raíz: 13 tags raíz despachados / 37 sub-variantes / 46 árboles de handler extraídos — mismo corpus, distinta granularidad (`found in`).

Los handlers no-IQ se recuperan recorriendo la tabla de despacho y, por módulo `WAWebHandle*`, reconociendo uno de tres estilos de parseo: una factory `WADeprecatedWapParser`, una cadena de métodos `ParsableWapNode` inline (`.attrString`, `.maybeChild`, `.forEachChildWithTag`), o delegación a un `receive*RPC` de Smax (registrado como `delegatesToRPC`, con el esquema viviendo entonces en el corpus de §2 en lugar de duplicarse). Los conjuntos de valores enum se resuelven en el sitio rastreando las referencias `attrStringEnum`/`attrEnum`/`contentStringEnum` hasta su tabla a nivel de módulo (`WASmaxIn*Enums`, un objeto `Common` del lado del handler, o una factory envuelta `$InternalEnum`/`$Mirrored`) — los `enumValues` en el IR son listas resueltas concretas, no nombres de referencia (`found in`).

**Advertencia, llevada desde la fuente, sin suavizar:** los esquemas no-IQ son observación de campos a mejor esfuerzo, no una spec estricta. Lo obligatorio-vs-opcional se infiere de la variante de accesor (`attrX` vs `maybeAttrX`); la cardinalidad se infiere de los patrones de llamada `forEachChildWithTag`/`mapChildrenWithTag`. Tratar el corpus IQ de §2 como la más estricta de las dos superficies.

### 3.2 `notification` — despacho de 29 vías

`found in`. Discriminador `type`, variantes: `account_sync`, `business`, `companion_reg_refresh`, `contacts`, `devices`, `digital_commerce_subscription`, `disappearing_mode`, `encrypt` (+ `encrypt/digest`, `encrypt/identity`, `encrypt/pq_count`), `fb:update`, `hosted`, `link_code_companion_reg`, `mediaretry`, `mex`, `newsletter`, `pay`, `picture`, `privacy_token`, `psa` (+ `psa/*`, `psa/reset_smb_last_qp_prefetch_timestamp`, `psa/surfaces`), `registration`, `server`, `server_sync`, `status`, `w:gp2`, `w:growth`, `waffle`.

Ejemplo trabajado — variante `newsletter`, elegida porque delega/injerta en lugar de parsearse a mano:

- `delegatesToRPC` / `inlinedFrom`: `WASmaxNewslettersLiveUpdatesNotificationRPC.receiveLiveUpdatesNotificationRPC`
- `handler`: `WAWebHandleNewsletterNotification.default`
- `inlinedOutgoingResponses`: el cliente envía un `ack` de vuelta (`class="notification"`, `id`, `to`, `type`) — módulo `WASmaxOutNewslettersLiveUpdatesNotificationResponseAck`

```
notification[from=<newsletterJid>, id=<stanzaId>, offline=<int?>, t=<int>, type="newsletter"]
  live_updates                                    (min=1 max=1)
    messages                                      (min=1 max=1)
      message[server_id=<int 99..2147476647>, id=<stanzaId?>, type=<literal "text"?>,
               edit=<literal "3"?>, is_sender=<literal "true"?>, t=<int?>]  (min=0 max=300)
        __variants: NewsletterQuestion, NewsletterEdit, NewsletterQuestionReply,
                     NewsletterRevoke, NewsletterText, NewsletterMedia,
                     NewsletterPollCreation, NewsletterQuizCreation,
                     NewsletterPollResultSnapshot, NewsletterWAMOEmpty,
                     NewsletterViewsCountViews, NewsletterViewsCountDeprecated
        meta[original_msg_t=<int 1577865600..4102473600>]      (min=1 max=1)
        plaintext[]content=bytes(1..1048576)                    (min=1 max=1)
        reactions -> reaction[code=<string>, count=<int, min=1>]   (max=1000)
        votes -> vote[count=<int, min=1>]content=bytes(32..32)     (max=1000)
        responses_count[count=<int, min=0>]
        rcat[]content=bytes
        forwards_count[count=<int, min=0>]
        views_count[count=<int, min=0>, type=<literal "views"?>]  (max=2)
```

12 tipos de mensaje de contenido de newsletter (edición/reacción/voto de encuesta/conteo de vistas/…) comparten un solo tag `message`, distinguidos por qué atributos/hijos opcionales están poblados — el mismo mecanismo de "unión por disyunción" usado para `presence`/`chatstate`.

### 3.3 `receipt` — variante `is-not-call-receipt`

`found in`. Discriminador `type`, 4 cubetas de nivel superior: `enc_rekey_retry`, `is-call-receipt`, `is-not-call-receipt`, `retry`. El recibo ordinario de entrega de mensaje es `is-not-call-receipt`, que delega al parser `incomingMsgReceiptParser` (módulo `WAWebHandleMsgReceiptParser`), handler `WAWebHandleMsgReceipt.default`.

| Atributo | Dirección | Tipo / valores |
|---|---|---|
| `from` | entrante | jid |
| `id` | ambas | stanzaId |
| `t` | ambas | time |
| `to` | ambas | jid |
| `type` | ambas | enum?: `delivery`\|`inactive`\|`peer_msg`\|`played`\|`played-self`\|`read`\|`read-self`\|`sender`\|`server-error`\|`view` |
| `class` | ambas | enum?: `call`\|`message`\|`notification`\|`receipt`\|`status` |
| `participant` | ambas | userJid? |
| `recipient` | ambas | userJid? |
| `is_lid` | entrante | bool? |
| `offline` | entrante | int? |
| `server_id` | saliente | int |
| `sts` | saliente | string? |
| `client_thread_id` | saliente | string? |
| `conversation_thread_id` | saliente | string? |
| `privacy_token` | saliente | literal `"false"` |
| `participant_pn` | entrante | userJid? |
| `participant_username` | entrante | string? |
| `peer_participant_pn` | ambas | userJid? |
| `category` | ambas | string |

### 3.4 `call` — nodo fusionado, lado Web

`found in`, señalado por el extractor como de mejor esfuerzo. Nodo único fusionado, handler `WAWebHandleVoipCall.handleCall`. Atributos raíz: `e` (¿time?), `from` (jid), `id` (stanzaId, ambas), `offline` (int?), `platform` (string?), `sender_lid` (lidUserJid?), `t` (time?), `to` (jid, ambas), `version` (int?), más `call-creator` (jid), `call-id` (string), `caller_country_code`/`caller_pn` (opcional), `group-jid` (jid opcional), `notify` (opcional).

Disyunción de hijos `__variants` de 24 vías: `offer`, `offer_receipt`, `accept`, `reject`, `terminate`, `transport`, `offer_ack`, `offer_nack`, `relay_latency`, `relay_election`, `interruption`, `mute`, `preaccept`, `accept_receipt`, `video_state`, `notify`, `group_info`, `enc_rekey`, `peer_state`, `video_state_ack`, `flow_control`, `web_client`, `accept_ack`, `group_update`, `offer_notice`.

Esta es la vista del lado Web de la misma superficie de cable que el tema de Android documenta como la stanza `<call>` — ver §5 y §8 para la referencia cruzada; los dos esquemas se derivan de forma independiente y no se fusionan en una sola afirmación.

---

## 4. WhatsApp Android — catálogo de namespace `xmlns`

`found in`, análisis estático de las fuentes del APK de WhatsApp Android `2.26.20.8` ("WhatsApp 2.26.20.8 APK sources", el límite declarado por la propia fuente). Ninguna afirmación en esta sección es `tested on`.

### 4.1 Resumen de namespaces

| Namespace (`xmlns`) | Usado para | Detalle |
|---|---|---|
| `w:g2` | Grupos v2, Comunidades, AI Groups | Cubierto en el tema de Grupos/Comunidades, no aquí |
| `w:mex` | Funciones sociales MEX (GraphQL sobre WS) | Cubierto en el tema `mex-graphql` (contraparte del lado Web) |
| `usync` | Consultas masivas de datos de usuario | Cubierto en el tema USync |
| `w:interop` | Interoperabilidad DMA (BirdyChat, Haiket) | Cubierto en el tema `interop` |
| `status` | Privacidad de estado | §4.2 |
| `w:pay` | Pagos UPI / India | §4.3 |
| `w:stats` | Reporte de estadísticas WAM | §4.4 |
| `encrypt` | Obtención/intercambio de pre-keys de Signal | §4.5 |
| `privatestats` | Intercambio de credenciales que preserva privacidad | Cubierto en el tema `ban-system` (adyacente) |
| `tos` | Términos de Servicio / consentimiento CTWA | §4.6 |
| `fb:thrift_iq` | Reporte de bugs legado | §4.7 |
| `w:sync:app:state` | Sincronización de app-state SyncD | §4.8 |
| `md` | Registro de dispositivo complementario (multi-dispositivo) | §4.9 |

### 4.2 Privacidad de estado (`xmlns="status"`)

`found in`. Stanzas IQ con un cuerpo `<privacy>`. Todos los demás ajustes de privacidad son vía MEX (§4.10).

```
→ IQ type="get" xmlns="status"
    <privacy/>
← IQ type="result"
    <privacy>
      <list type="contacts"/>          ← ajuste actual
    </privacy>

→ IQ type="set" xmlns="status"
    <privacy>
      <list type="contacts">           ← "contacts" | "whitelist" | "blacklist"
        <user jid="...@s.whatsapp.net"/>
      </list>
      <list type="customlist" id="list-id" listname="Close Friends" emoji="⭐" selected="true">
        <user jid="...@s.whatsapp.net"/>
      </list>
      <list type="customlist" id="old-list-id" deleted="true"/>   ← eliminar una lista personalizada
    </privacy>
← IQ type="result"
```

Enum interno `statusDistribution` (`found in`):

| Valor | Atributo `type` |
|---|---|
| 0 | `contacts` |
| 1 | `whitelist` |
| 2 | `blacklist` |
| 4 | `null` (todos) |

Campos de la lista personalizada `<list type="customlist">` (`found in`): `id` (UUID), `listname`, `emoji`, `deleted="true"`, `selected="true"`, hijos `<user jid="..."/>`.

**Timeout:** 32 s; el reintento está condicionado por el feature flag **3843** (`found in` — id/función del flag; el valor servido es controlado por el servidor, `unknown`).

### 4.3 Pagos UPI (`xmlns="w:pay"`)

`found in`.

```
→ IQ xmlns="w:pay" type="get" id="{stanza_id}"
    <upi action="upi-get-banks" version="2" provider-type="CREDIT">
      <popular-banks>0,1</popular-banks>
      <account-type>CREDIT,CREDIT_LINE,CURRENT,DEFAULT</account-type>
    </upi>
← IQ type="result"
    <upi><banks>...</banks></upi>
```

Valores de `provider-type` / `account-type`: `CREDIT`, `CREDIT_LINE`, `CURRENT`, `DEFAULT`. Otras operaciones de pago (PIX Brasil, gestión de mandatos, claves de pago) pasan por GraphQL sobre HTTPS, no por este namespace (fuera de alcance aquí, según la fuente).

### 4.4 Estadísticas WAM (`xmlns="w:stats"`)

`found in`. Enviado desde `JniBridge.java` (caso `w:stats`):

```
→ IQ xmlns="w:stats" type="set"
    <wam>{binary_metrics_payload}</wam>
← IQ type="result"
```

Manejado de forma nativa por `libwa.so`, sin participación a nivel de aplicación, según la descripción de la fuente. El payload de `<wam>` es un blob protobuf binario de telemetría (layout de campos: **unknown** aquí). Cobertura adyacente del lado Web: tema `wam-analytics`.

### 4.5 Intercambio de claves de cifrado (`xmlns="encrypt"`)

`found in`. Registro de dispositivo / renovación de claves — subida y obtención de pre-keys de Signal.

```
→ IQ xmlns="encrypt" type="set"      (subida)
    <registration>{registration_id}</registration>
    <type>{key_type}</type>
    <identity>{identity_key_bytes}</identity>
    <list><key><id>{pre_key_id}</id><value>{pre_key_bytes}</value></key>...</list>
    <skey><id>{signed_pre_key_id}</id><value>{signed_pre_key_bytes}</value>
          <signature>{signature_bytes}</signature></skey>
← IQ type="result"

→ IQ xmlns="encrypt" type="get"      (obtención para un dispositivo)
    <user jid="{target_jid}" reason="identity"><key/></user>
← IQ type="result"
    <user jid="{jid}">
      <registration>{id}</registration><type>{key_type}</type><identity>{bytes}</identity>
      <key><id>{id}</id><value>{bytes}</value></key>
      <skey><id>{id}</id><value>{bytes}</value><signature>{bytes}</signature></skey>
    </user>
```

### 4.6 Términos de Servicio / divulgación CTWA (`xmlns="tos"`)

`found in`. Divulgación de consentimiento del consumidor CTWA (Click-To-WhatsApp Ad):

```
→ IQ xmlns="tos" type="set" smax_id="130"
    <ctwa_consumer_consent version="{version}" value="true" timestamp="{unix_ts}"/>
← IQ type="result"
```

También la aceptación de ToS de interop durante la inicialización (par id/result `<trackable>` compartido, documentado en el flujo de init del tema `interop`):

```
→ SET xmlns="tos" <trackable id="20240306" result="105"/>   (ToS mostrada)
→ SET xmlns="tos" <trackable id="20240306" result="160"/>   (ToS aceptada)
```

### 4.7 Reporte de bugs (`xmlns="fb:thrift_iq"`)

`found in`. Envío de reporte de bug legado (tag `105`):

```
→ IQ xmlns="fb:thrift_iq" type="set" tag="105"
    {thrift-encoded bug report payload}
← IQ type="result"
```

Existe una ruta moderna vía la mutación MEX `RequestPeerLogsUploadForBugMutation` (fuera de alcance aquí; tema `mex-graphql`).

### 4.8 SyncD — sincronización de app-state (`xmlns="w:sync:app:state"`)

`found in`. Sincroniza chats/contactos/ajustes entre instancias multi-dispositivo mediante mensajes peer (no IQ directamente) — payloads protobuf cifrados entre dispositivos complementarios.

Tipos de mensaje peer (cifrados con Signal, entre dispositivos):

| String de tipo | Significado |
|---|---|
| `syncd-key-share` | Compartir la clave de cifrado syncd con un nuevo dispositivo |
| `syncd-key-request` | Solicitar la clave syncd al dispositivo primario |
| `syncd-fatal-exception-notification` | Notificar al primario de un error fatal de syncd |
| `companion_syncd_snapshot_fatal_recovery` | Recuperación tras corrupción de snapshot |

Nombres de colección (categorías de app-state):

| Colección | Qué sincroniza |
|---|---|
| `critical_block` | Silenciar chats, fijar, archivar (crítico) |
| `default` | Ajustes generales de chat |
| `regular_high` | Mensajes, medios |
| `regular_low` | Estado menos crítico |
| `md_msg_hist` | Historial de mensajes multi-dispositivo |

Disparador de sincronización "dirty":

```
← IQ/notification  <ib><dirty type="account" t="{ts}"/></ib>
→ IQ xmlns="w:sync:app:state" type="set"
    {collection patches}
← IQ type="result"
```

Ver también el tema `appstate-sync` (adyacente, mismo subsistema).

### 4.9 Emparejamiento de dispositivo complementario (`xmlns="md"`)

`found in`. La contraparte del lado Web es la operación IQ `CompanionHello` sobre `xmlns="md"`, §2.3; esta es la vista del lado Android.

Flujo de QR → vinculación de complementario:

1. El primario genera un código QR (ref + clave pública + clave de identidad).
2. El complementario escanea, envía registro `<iq xmlns="md">`.
3. El servidor confirma que el dispositivo está vinculado.
4. El primario envía la sincronización de historial al complementario vía `syncd-key-share`.

Entrega de mensaje peer (`<message type="peer">`):

```xml
<message to="{primary_jid}" type="peer">
  <enc v="2" type="pkmsg">{encrypted_protobuf}</enc>
</message>
```

El protobuf `SyncActionMessage` lleva la mutación de app-state (layout de campos: **unknown** aquí).

### 4.10 Ajustes de privacidad (división de namespace)

`found in`. La privacidad de estado es `xmlns="status"` (§4.2). Todos los demás ajustes de privacidad son consultas MEX (tema `mex-graphql`), expuestas vía `MexPrivacySettingsHandler`:

| Nombre de función | Qué controla |
|---|---|
| `LAST_SEEN` | Quién ve tu última vez en línea |
| `ONLINE` | Quién ve cuándo estás en línea |
| `PROFILE_PHOTO` | Quién ve tu foto de perfil |
| `STATUS` | Quién ve tu estado |
| `READ_RECEIPTS` | Visibilidad de recibos de lectura |
| `GROUPS` | Quién puede añadirte a grupos |
| `CALLS` | Quién puede llamarte |
| `SCREENSHOT` | Bloqueo de capturas de pantalla |
| `LIVE_LOCATION` | Compartir ubicación en vivo |
| `MESSAGES` | Quién puede enviarte mensajes |
| `LINKED_PROFILES` | Visibilidad de vinculación de perfil FB/IG |
| `COVER_PHOTO` | Visibilidad de la foto de portada |
| `GROUPCREATION` | Quién puede crear grupos contigo |
| `DEPENDENT_ACCOUNT_MESSAGES` | Mensajes en cuentas gestionadas |

---

## 5. Android — protocolo de stanza VoIP `<call>`

`found in`. Las llamadas usan una stanza `<call>` personalizada (**no** un IQ), nodos construidos vía `VoipStanzaChildNode`, enviados como `<message>` al JID del destinatario o a `@call`. La vista del lado Android de la misma superficie que §3.4 documenta del lado Web.

### 5.1 Tags hijos

| Tag | Dirección | Descripción |
|---|---|---|
| `offer` | saliente | Iniciar una llamada |
| `accept` | saliente | Aceptar una llamada entrante |
| `reject` | saliente | Rechazar una llamada entrante |
| `terminate` | ambas | Finalizar una llamada |
| `video` | ambas | Metadatos de videollamada |
| `enc_rekey` | ambas | Re-cifrar la clave de llamada (para reconexiones) |
| `lobby` | ambas | Lobby de llamada (llamadas de grupo) |
| `link_join` | saliente | Unirse vía enlace de llamada |
| `link_query` | saliente | Consultar info de enlace de llamada |
| `link_create` | saliente | Crear un enlace de llamada |

### 5.2 Árbol del nodo `offer`

`found in`, conservado completo:

```xml
<call to="{recipient_jid}" id="{stanza_id}" call-id="{call_id}">
  <offer>
    <destination>
      <device jid="{device_jid}">
        <enc v="2" type="pkmsg">{encrypted_call_key}</enc>
      </device>
      <device jid="{companion_jid}">
        <enc v="2" type="pkmsg">{encrypted_call_key}</enc>
      </device>
    </destination>
    <device-identity>{binary_identity}</device-identity>   ← solo modo complementario
  </offer>
</call>
```

### 5.3 Campos de `<enc>`

| Campo | Valor | Significado |
|---|---|---|
| `v` | `"2"` | Versión del protocolo Signal |
| `type` | `"pkmsg"` | Mensaje PreKey (primer mensaje) |
| `type` | `"msg"` | Mensaje normal (subsiguiente) |
| data | binario | Clave de sesión de llamada cifrada (protobuf `CallMessage`, layout de campos **unknown** aquí) |

### 5.4 Comportamiento de `terminate` / `enc_rekey`

`found in` (rama de flujo de control leída del cliente):

- Llamada activa (`CallState.ACTIVE`) o conectada → `terminate` se envía **con reintento**.
- Llamada de bot, o estado conectado-en-solitario → `terminate` se envía **sin reintento**.
- `preSendTerminate()` limpia primero las stanzas de oferta pendientes.
- `enc_rekey`: el mecanismo es **found**; el propósito "para reconexiones" es la propia lectura de la fuente (**inferred**, no re-derivado de forma independiente aquí). Se envía cuando un dispositivo se reconecta en medio de una llamada — nueva clave E2E cifrada específicamente al dispositivo reconectado. El nodo `<enc>` incluye un contador de reintentos, rango **0–4**.

### 5.5 Llamadas de bot (llamadas de AI Group)

`found in`. Cuando `callInfo.isBotCall == true`, el payload de la oferta lleva campos extra: `adType` (tipo de ad-reply externo), `callEntryPoint` (condicionado por el feature flag **24935**), `nativeFlowCallButtonPayload`, `deeplinkPayload`.

---

## 6. Infraestructura de protocolo en Android

`found in`.

### 6.1 `VoipStanzaChildNode`

El subsistema de llamadas usa su propio tipo de nodo en lugar del nodo de stanza binaria estándar (`C12140br`):

```java
VoipStanzaChildNode node = new VoipStanzaChildNode.Builder("enc")
    .addAttribute("v", "2")
    .addAttribute("type", "pkmsg")
    .setData(encryptedBytes)
    .build()
```

`VoipStanzaChildNode.fromProtocolTreeNode(C12140br)` convierte entre los dos formatos de nodo.

### 6.2 `ProtocolJniHelper`

Puente JNI para manipulación nativa del árbol de protocolo; usado por el stack de llamadas nativo (`libwa.so`) para construir stanzas IQ desde C++ antes de entregarlas a la capa Java/Kotlin.

---

## 7. Inventario de namespace en Android — deltas de versión

`found in` (extracción estática de literales `xmlns` por `const-string`/`const-string/jumbo` sobre smali). Los árboles de nodo en §4–§5 permanecen acotados a `2.26.20.8`; esta sección solo rastrea la superficie de literales de namespace en builds posteriores.

### 7.1 Conjunto de namespaces con prefijo (`w:`/`urn:xmpp:`/`fb:`) — estable en 30 a través de `2.26.37.6` → `2.26.38.10` → `2.26.41.6`

`fb:graphql`, `fb:multiway`, `fb:thrift_iq`, `fb:update`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:account`, `urn:xmpp:whatsapp:dirty`, `urn:xmpp:whatsapp:push`, `w:account_defence`, `w:auth:backup:token`, `w:auth:key`, `w:b`, `w:biz`, `w:biz:catalog`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report`, `w:comms`, `w:comms:chat`, `w:g2`, `w:gp2`, `w:interop`, `w:m`, `w:mex`, `w:p`, `w:pay`, `w:profile:picture`, `w:qr`, `w:stats`, `w:sync:app:state`.

Ningún namespace con prefijo se añadió ni se eliminó en ninguna de las tres re-revisiones (`2.26.37.6`→`2.26.38.10`: ninguno añadido, ninguno eliminado; `2.26.38.10`→`2.26.41.6`: ninguno añadido, ninguno eliminado).

### 7.2 Delta frente a la tabla base de `2.26.20.8`

| | Namespaces |
|---|---|
| Nuevos/no listados previamente, presentes `2.26.37.6`→`2.26.41.6` | `fb:graphql`, `fb:multiway`, `fb:update`, `urn:xmpp:whatsapp:dirty`, `w:account_defence`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report`, `w:gp2`, `w:m`, `w:p`, `w:profile:picture` |
| Listados en `2.26.20.8`, ausentes como literal `2.26.37.6`→`2.26.41.6` | `w:biz:merchant_info`, `w:web` |

Advertencias sobre ambas filas (`found in` / cautela explícita de la fuente, **no** elevada a hecho):

- Las entradas "nuevas" pueden haber existido ya en `2.26.20.8` y simplemente no haber sido enumeradas en esa captura — registradas como "observadas", no "probadas como añadidas".
- La ausencia literal es consistente con una eliminación pero no prueba que el subsistema haya desaparecido (un namespace puede construirse por concatenación de strings) — la causa es **unknown**, nunca se afirma como eliminación.
- Los namespaces sin prefijo (`status`, `encrypt`, `usync`, `md`, `passkey`, `notification`, `receipt`, …) se verifican aún presentes como literales en cada re-revisión; sus conteos de coincidencias están dominados por reutilización no relacionada de los mismos tokens, así que lo que se registra es la presencia (no la multiplicidad).

### 7.3 Variante de Business

`w:biz_utils` es exclusivo de Business, observado en el build Business de `2.26.37.6` (`WA-Business_2.26.39.3`, un build exacto distinto de los builds de consumidor `2.26.38.10`/`2.26.41.6`). Si todavía se envía en el build Business exacto `2.26.38.10` o `2.26.41.6` es **unknown** — no se dispuso localmente de un paquete `com.whatsapp.w4b` en esas versiones exactas para verificar. En `2.26.41.6`, `w:biz_utils` se confirma ausente (0 coincidencias) en el smali de **consumidor**, como se esperaría de un namespace exclusivo de Business — esto no dice nada sobre el propio build Business.

### 7.4 Notas de método (`found in`)

Extracción: escaneo `grep`/`const-string` en todos los directorios `smali*` del build (`2.26.38.10`: `smali`..`smali_classes12`; `2.26.41.6`: `smali`..`smali_classes13` — un directorio dex más que `2.26.38.10`, barrido completo). Las pasadas de clase estrecha (`[A-Za-z0-9:_]`) y clase ampliada (`[A-Za-z0-9:._-]`) arrojaron el mismo conjunto de 30 namespaces con prefijo en cada build — ningún literal perdido por la elección de clase de carácter. Los namespaces construidos por concatenación dinámica de strings están fuera de alcance para la extracción de literales (**unknown** por construcción, no afirmado ausente).

---

## 8. Relación entre plataformas (Web vs. Android)

Este tema en este repositorio es la mitad de origen Web de un par Web/Android documentado: la evidencia de Android `xmpp-namespaces-android` declara explícitamente que es "la contraparte de origen Android/APK" de este catálogo de origen Web — el mismo protocolo de cable conceptual (stanzas binarias XMPP sobre un túnel Noise), capturado desde dos bases de código de cliente distintas por dos pipelines distintos. Puntos de solapamiento directo:

| Superficie | Web (§3.4) | Android (§5) |
|---|---|---|
| Raíz de señalización de llamada | nodo push del servidor `call`, fusión `__variants` de 24 vías | stanza `<call>`, 10 tags hijos documentados |
| Pasos de señalización compartidos | `offer`, `accept`, `reject`, `terminate`, `enc_rekey`, metadatos de llamada de grupo | `offer`, `accept`, `reject`, `terminate`, `enc_rekey`, `lobby`/llamadas de grupo |
| Emparejamiento de complementario | operación IQ `CompanionHello`, `xmlns="md"` (§2.3) | flujo de registro QR→`<iq xmlns="md">` (§4.9) |

Los dos esquemas se derivan **de forma independiente, sin validación cruzada entre sí** — este informe no afirma que sean byte a byte idénticos, solo que documentan el mismo subsistema desde dos ángulos. Más allá de `call` y `md`, el grado de solapamiento 1:1 entre el corpus de operaciones Web (§2) y el catálogo de namespace de Android (§4) es **unknown** — no existe un cruce sistemático entre ambos corpus en la evidencia del brain.

---

## 9. Implicación práctica (inferencia propia, no una afirmación de la fuente)

**Esta sección es la propia evaluación de la fuente del brain, trasladada tal cual — no re-derivada de forma independiente en este informe.** `baron-baileys-v2` (un proyecto de implementación de cliente, pausado desde 2026-11-01 según la convención del repo) implementa a mano la codificación/decodificación de nodo binario estilo XMPP y se ha apoyado en volcados de captura ad-hoc para verificaciones puntuales de la forma de la stanza. La propia visión de la fuente del brain es que el `index.json`/`index.d.ts` de `wa-spec` (origen de §2–§3) se ajusta materialmente mejor a esa necesidad — sistemático, versionado, tipado por atributo incluyendo conjuntos enum resueltos, refrescado a diario — aunque señalando que **no puede** sustituir a una captura en vivo: la cardinalidad/opcionalidad se infiere del flujo de control del parser, no de una distribución de valores muestreada de tráfico real. Esto es el conjunto de stanzas de WhatsApp Web específicamente; el solapamiento con el vocabulario de cable de Android (§8) es *esperado*, no verificado de forma independiente, ya que ambos hablan el mismo protocolo binario-XMPP tunelizado por Noise con el mismo backend multi-dispositivo.

---

## 10. Namespaces de Android sin resolver

`found in` como constantes de string `xmlns` presentes en las fuentes de `2.26.20.8` pero no analizadas por completo por la fuente. El "propósito probable" es el propio etiquetado de la fuente (**inferred**); las formas de solicitud/respuesta son **unknown**.

| Namespace | Propósito probable (sin verificar, inferred) |
|---|---|
| `w:auth:backup:token` | Intercambio de token de respaldo de auth |
| `w:auth:key` | Operaciones de clave de auth |
| `w:b` | Interno |
| `w:comms` | Comunicaciones |
| `w:comms:chat` | Toggle de bloqueo de chat (`getChatBlockingStatus`, `updateChatBlockingStatus`) |
| `w:biz` | Funciones de negocio |
| `w:biz:catalog` | Catálogo de negocio |
| `w:biz:merchant_info` | Información de comercio |
| `w:qr` | Operaciones de código QR (distinto del `qrCodeScan` de MEX) |
| `urn:xmpp:whatsapp:account` | Operaciones de cuenta |
| `urn:xmpp:whatsapp:push` | Tokens de notificación push |
| `urn:xmpp:ping` | Ping keepalive de XMPP |

Los 12 siguen presentes como literales en `2.26.41.6` (§7.1); ninguno se ha resuelto más desde la captura de `2.26.20.8`.

---

## 11. Incógnitas

Niveles de evidencia según el propio contrato `found`/`tested`/`inferred`/`unknown` de cada tema del brain (`IMPORTANT.md`). Nada en este informe es `tested on` — ambos temas fuente son solo estáticos.

**Found (leído directamente de la fuente, el nivel más fuerte aquí):**
- Web: corpus estructural completo de §2–§3 — 194 operaciones IQ, 15 tags raíz de push del servidor, todos los árboles de nodo transcritos, atributos, listas de valores enum, nombres de variante.
- Android: todos los árboles de nodo de namespace de §4–§6, tags/campos de la stanza de llamada, nombres de clase de infraestructura de protocolo, ids de feature flag (**3843**, **24935**), y el inventario de literales de namespace de §7 a través de 4 builds.

**Inferred (la propia lectura del brain o de este informe, no una afirmación literal de la fuente):**
- El propósito "para reconexiones" de `enc_rekey` (§5.4) — el mecanismo es found, el propósito es la propia lectura de la fuente de Android.
- La columna de "propósito probable" de §10 para namespaces sin resolver — el propio etiquetado de la fuente, no derivado de un árbol de nodo parseado.
- La afirmación de solapamiento entre plataformas de §8 y toda la sección de implicación práctica de §9 — explícitamente la propia evaluación del brain, no una afirmación de la fuente de `wa-spec`/Android.
- Las entradas de namespace "nuevas, o no listadas previamente" en §7.2 — pueden ser preexistentes y simplemente no enumeradas antes; registradas como "observadas", no "probadas como nuevas".

**Unknown (evidencia ausente, no asumida falsa ni verdadera):**
- Árbol de respuesta `Success` completo para `GetGroupInfo` (§2.4) — presente en el `index.json` fuente, no transcrito en el archivo del brain.
- Layouts de campo protobuf binario para `<wam>` (§4.4), `CallMessage` (§5.3), y `SyncActionMessage` (§4.9) — la existencia del payload es found, los números de campo internos no están en la evidencia del brain.
- Valor servido (vs. definido) de los feature flags **3843** y **24935** — controlado por el servidor, no observable estáticamente.
- Paridad de namespace/árbol de nodo de WhatsApp Business en los builds exactos `2.26.38.10` y `2.26.41.6` — no se dispuso de un APK de Business en esas versiones exactas para las pasadas de extracción del brain (§7.3).
- Si los namespaces ausentes como literal (`w:biz:merchant_info`, `w:web`) están realmente eliminados o se construyen dinámicamente (concatenación de strings) — la causa de la ausencia es explícitamente `unknown` en cada re-revisión (§7.2).
- Mapeo sistemático 1:1 entre el corpus RPC Smax de Web (§2) y el catálogo de namespace de Android (§4) más allá de `call`/`md` — no existe un cruce en la evidencia del brain (§8).
- Si los conjuntos de valores enum de `wa-xml` de WhatsApp Web (§2–§3) son catálogos completos o solo pisos — la fuente declara explícitamente que solo se capturan valores de comparación observados, así que una lista `enumValues` resuelta es un piso, no un conjunto garantizado-completo.
