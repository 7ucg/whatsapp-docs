<!-- src-sha1: 3aa0ead75a4702ef1e090330d439be72ed65662d -->
# WhatsApp Extensiones de Stanza de Mensaje — Full RE Report
**Versión:** 2.26.35.8 | **Fecha:** 2026-12-03
**Alcance:** superficie `additionalAttributes`/`additionalNodes` orientada al caller en stanzas `<message>`, catálogo de atributos de nivel superior, catálogo de nodos hijos directos (`biz`, `meta`, `bot`, `hsm`, `reporting`, nodos de cifrado/entrega), inventario estático de 34 handlers, allowlist de companion-support, helpers de relay del fork de Baileys, estabilidad del vocabulario entre versiones hasta 2.26.47.6

---

## 1. Resumen

Baileys expone dos escapes de bajo nivel en `relayMessage`: `additionalAttributes` extiende el conjunto de atributos del elemento externo `<message>`, y `additionalNodes` agrega nodos hijos directos junto al contenido de mensaje cifrado (`enc`, `participants`, etc.). Ambos son metadata de transporte. Ninguno es un segundo cuerpo de mensaje, y ninguno es un mecanismo general para inventar UI de WhatsApp — el contenido real de la burbuja/feature sigue viniendo del payload protobuf cifrado; los datos a nivel de stanza solo clasifican, enrutan o autentican ese payload.

| Entidad | Qué es | Dueño |
| --- | --- | --- |
| `additionalAttributes` | Pares clave/valor extra fusionados en `<message id to type ...>` | Caller (opción `relayMessage` de Baileys) |
| `additionalNodes` | Elementos XML hijos extra agregados después de los hijos propios generados por Baileys | Caller (opción `relayMessage` de Baileys) |
| Interfaz de handler Android | `InterfaceC31216Dkn`, 34 clases implementadoras, cada una leyendo un grupo de atributo/nodo de un stanza entrante | Cliente Android (lado de recepción) |
| Allowlist de companion-support | Conjunto fijo de `type`s de mensaje aceptados y nombres de tag de hijo directo | Cliente Android (lado de recepción) |

Un atributo o nodo suministrado por el caller solo tiene efecto si un handler Android coincidente lo lee **y** el payload cifrado que lo acompaña coincide con la clasificación. Un clasificador sin payload coincidente, o un payload sin clasificador coincidente, produce ningún contenido, un rechazo, o un estado de "mensaje no soportado" — nunca texto arbitrario renderizado.

---

## 2. Base de evidencia y método

- **`found` en Android 2.26.35.8**: análisis JADX estático de las 34 clases que implementan la interfaz de handler de stanza de mensaje `InterfaceC31216Dkn`, incluyendo métodos recuperados solo mediante modos alternos de decompilador (8 de las 34 clases tenían al menos un método que no decompiló limpiamente en el modo primario; sus campos fueron corroborados a partir de métodos circundantes, bytecode lineal, builders o consumidores downstream — ver §9).
- **`found` en el fork local de Baileys**: código del lado emisor y receptor en un fork en checkout basado en WhiskeySockets Baileys `7.0.0-rc13`.
- **`found` en clientes públicos**: código actual de WhiskeySockets Baileys y whatsmeow, usado como verificación cruzada de protocolo independiente.
- **`tested on`**: solo extracción con scanner y lecturas deterministas a nivel de fuente. No se realizó envío entre dos cuentas ni prueba de renderizado visual para este tema.
- **Re-verificación entre versiones**: la extracción completa de los 34 handlers está anclada al conjunto de símbolos obfuscados de 2.26.35.8 (`InterfaceC31216Dkn` más nombres de método accesor fijos) y no sobrevive al re-mapeo de ProGuard/R8 entre builds. Pasadas posteriores (2.26.45.10, WA Business 2.26.45.7, 2.26.47.6) re-verificaron solo el **vocabulario de literales de cadena** — nombres de atributo y nodo — mediante `grep` exhaustivo sobre el árbol decodificado, no el grafo de handler/clase en sí. Ver §11 para lo que esa re-verificación encontró y lo que dejó `unknown`.
- La semántica desconocida permanece desconocida en lugar de ser adivinada. En particular, el dispatcher `edit` de Android acepta el valor `3`; no se recuperó ningún significado confiable para él en ninguna pasada.

---

## 3. Ubicación en el stanza

```text
message [id, to, type, ...additionalAttributes]
    enc
    participants
    device-identity
    reporting
    tctoken or cstoken
    ...additionalNodes
```

El conjunto exacto de hijos generados automáticamente depende del tipo de chat, estado de reintento, modo de cifrado y capacidades del servidor. Un mensaje de newsletter es un caso especial: lleva `plaintext` y acepta atributos adicionales, pero la rama de newsletter de Baileys inspeccionada retorna antes del paso común de append de `additionalNodes`, por lo que los nodos suministrados por el caller se descartan silenciosamente en esa rama (específico del fork; ver §10).

Los atributos suministrados por el caller se fusionan **después** de que Baileys genera `id`, `to` y `type`. Un caller por lo tanto puede sobrescribir accidentalmente valores críticos de transporte. No suministrar `id`, `to`, `from`, `t` o `type` mediante `additionalAttributes`; usar los parámetros normales de `relayMessage`.

---

## 4. Clases de efecto

| Clase | Significado | Resultado visible directo |
| --- | --- | --- |
| Enrutamiento | Selecciona un dispositivo, namespace de identidad o destino de reintento | Ninguno |
| Cifrado | Describe ciphertext o autentica un dispositivo/token | Ninguno |
| Dispatch de parser | Selecciona el decoder para el protobuf cifrado | Ninguno por sí mismo |
| Asociación | Relaciona el payload con otro mensaje, hilo, encuesta o evento | Solo si el payload y la relación son válidos |
| Metadata de presentación | Agrega contexto de negocio, bot, estado o newsletter de confianza | A veces, tras validación |
| Reporting | Metadata de integridad, abuso, calidad o atribución | Ninguno |
| Marcador de fallo | Indica al receptor que el contenido no está disponible o fue bypaseado | Puede producir un placeholder o rechazo |

---

## 5. Atributos de nivel superior

### 5.1 Transporte y ciclo de vida

| Atributo | Productor o consumidor | Significado y efecto observado | Guía para el caller |
| --- | --- | --- | --- |
| `id` | Baileys y Android | Identificador de stanza y objetivo de asociación | Reservado; usar `messageId` |
| `to` | Baileys y servidor | Chat de destino o dispositivo de reintento | Reservado |
| `from` | Servidor y cliente receptor | Chat/cuenta de origen | Lado de recepción; no falsificar |
| `type` | Baileys y Android | Clase amplia de stanza: `text`, `media`, `reaction`, `poll`, `event` | Dejar que Baileys lo derive; `originalStanzaType` existe para un reintento conocido |
| `t` | Servidor y cliente receptor | Timestamp de servidor/mensaje | Lado de recepción |
| `notify`, `display_name` | Servidor y cliente receptor | Metadata de nombre visible del remitente | Sin renderizado de cuerpo de mensaje; lado de recepción |
| `count` | Emisor/receptor | Contador de reintento o entrega según el envelope | Gestionado por la librería |
| `offline` | Parser Android | Marca un envelope offline | Contabilidad de entrega, sin UI directa |
| `dhash` | Parser Android | Hash de entrega opaco | Sin UI directa; gestionado por servidor/cliente |
| `expiration` | Baileys y Android | Duración efímera en segundos | Baileys lo agrega desde los metadatos del grupo |
| `eph_setting` | Rutas de broadcast Android | Configuración efímera adjunta al enrutamiento de broadcast | Gestionado por la librería |
| `device_fanout` | Baileys | `false` en un reintento dirigido uno a uno | Control de reintento, sin UI |
| `server_id` | Parser de newsletter | Identificador de newsletter del servidor | Lado de recepción |
| `sts` | Parser Android | Metadata opaca de estado/timestamp de stanza | No se aisló ningún renderer directo |

---

### 5.2 Identidad y direccionamiento

| Atributo | Significado | Efecto en recepción | Guía para el caller |
| --- | --- | --- | --- |
| `addressing_mode` | Selecciona direccionamiento `lid` o `pn` para un envelope de grupo/broadcast | Controla qué identificador es primario y cuál se almacena como alias | Dejar que los metadatos del grupo lo seleccionen |
| `participant` | Remitente primario o participante objetivo | Se convierte en participante de grupo u objetivo de reintento | Usar la opción `participant` de Baileys para reintentos |
| `participant_pn`, `participant_lid`, `participant_username` | Identidad alternativa para el participante | Rellena alias de identidad como `participantAlt` | No inventar manualmente |
| `sender_pn`, `sender_lid`, `username` | Identidad alternativa del remitente | Resuelve migración de PN/LID/username | Generado por el lado de recepción o por el identity-store |
| `peer_recipient_pn`, `peer_recipient_lid`, `peer_recipient_username` | Identidad alternativa del destinatario par | Resuelve el otro lado de un envelope uno a uno o por dispositivo | Generado por librería/servidor |
| `recipient` | Destino lógico original durante fanout/reintento del propio dispositivo | Preserva el destino del chat cuando `to` es un JID de dispositivo | Baileys lo agrega automáticamente |
| `recipient_pn`, `recipient_lid` | Identidad alternativa de destinatario en el fork inspeccionado | El decoder local de Baileys la mapea a `remoteJidAlt`; whatsmeow usa la ruta análoga `peer_recipient_pn`/`peer_recipient_lid` | No se probó ningún productor Java de Android 2.26.35.8; no inyectar. **(cambiado en 2.26.49.6/2.27.2.2, `found`):** `recipient_pn` sí tiene un productor en Android, una emisión condicional en `SendE2EMessageJob` junto a `participant`/`recipient` (un segundo hit en `X/Eu7` solo lo elimina de un mapa de atributos); `recipient_lid` sigue sin ninguno (el único literal `recipient_lid` es una entrada de llamada GraphQL junto a `trusted_contact_token`, no un atributo de stanza) |
| `recipient_latest_lid` | Parser de identidad Android | Suministra el LID más reciente conocido para migración | Generado por identity-store/servidor |
| `category` | Categoría de ruta de mensaje | `peer` selecciona la ruta de peer-message; los envíos ordinarios la omiten | Solo usar a través de un helper de peer-operation probado |
| `is_sender` | Parser Android | Marcador de dirección del remitente | Lado de recepción/gestionado por librería |

Estos campos afectan la resolución de identidad, el enrutamiento de descifrado y las claves de base de datos. **No** cambian cómo se ve un mensaje. Un alias incorrecto puede causar mala atribución, chats duplicados, descifrado fallido o rechazo total.

---

### 5.3 Mutación y clasificación

| Atributo | Valores encontrados | Efecto | Renderizado directo |
| --- | --- | --- | --- |
| `edit` | vacío/`0`, `1`, `2`, `3`, `7`, `8` | Selecciona el handler de mutación (`C30299DLn`) | Depende del protobuf asociado; la metadata sola no hace nada |
| `verified_name` | Texto | Metadata legacy de verified-name | Solo confiable tras validación de negocio |
| `verified_level` | Token de nivel | Nivel de verificación que acompaña los datos de verified-name | Puede afectar el estado de negocio verificado, no texto arbitrario de burbuja |

**(2.27.2.2, `found`):** el parser `edit` del receptor (`X/Eua`) lee el valor con `parseInt` y bifurca exactamente en `8`, `7`, `3`, `2`, `1`; cualquier otro valor registra `EditInfoMessageStanzaParser/parseAttributes unrecognizededit`. Un atributo vacío significa sin edición; no se vio una rama distinta para `0`, así que el `0` listado arriba es el caso vacío/ninguno, no un valor separado (`inferred`).

El emisor de Baileys inspeccionado emite `edit="1"` para ediciones, `2` para pins, `7` para revocación propia y `8` para borrado por administrador. Android 2.26.35.8 acepta `3` pero su significado está **sin resolver** (`unknown`) — no debe asignarse por analogía a ninguno de los otros cinco valores.

---

## 6. Nodos hijos directos

### 6.1 Nodos de cifrado y entrega

| Nodo | Forma o productor | Efecto | Renderizado |
| --- | --- | --- | --- |
| `enc` | Capa de cifrado de Baileys | Lleva el ciphertext y la metadata de cifrado | Descifra al mensaje protobuf real |
| `participants` / `to` | Fanout de dispositivo de Baileys | Payloads cifrados por dispositivo y alias | Ninguno |
| `device-identity` | Identidad de dispositivo firmada de Baileys | Autentica material de dispositivo en envíos iniciales/reintentos | Ninguno; datos inválidos pueden fallar el procesamiento |
| `registration` | Exactamente cuatro bytes en el parser Android (2.26.35.8) | Material de registro de dispositivo | Ninguno; longitud malformada es rechazada. **(2.27.2.2, `inferred`):** `X/Eur` sigue leyendo `registration` y comprobando su longitud, pero la constante del ancho no se resolvió, así que solo la comprobación, no el ancho de 4 bytes, queda reconfirmada |
| `tctoken` | Bytes emitidos por el servidor y almacenados | Token anti-abuso de contacto de confianza | Ninguno |
| `cstoken` | Fallback HMAC del cliente en el fork inspeccionado | Token anti-abuso de contacto frío | Ninguno |
| `padding` | Relleno binario | Padding de tráfico/reintento | Ninguno |
| `unavailable` | Marcador vacío, solo aceptado sin `enc` | Señala contenido no disponible | Puede llevar a un placeholder de no disponible; `enc` junto con `unavailable` es rechazado |
| `bypassed` | Marcador vacío | Establece el flag de bypass de Android | No se aisló ningún renderer independiente |

Los atributos de `enc` encontrados a través de Android y Baileys incluyen `v`, `type`, `count`, `mediatype`, `native_flow_name`, `duration`, `decrypt-fail`, `phash`, `state` y `session_type`. Estos describen el envelope cifrado y pertenecen a `enc`, no a `additionalAttributes`.

---

### 6.2 Nodos de clasificación y dispatch de parser

| Nodo | Significado | Consecuencia de renderizado |
| --- | --- | --- |
| `biz` | Clasificador de negocio/native-flow y metadata de negocio | Selecciona un decoder; el protobuf cifrado sigue suministrando los botones, lista, producto o texto reales |
| `meta` | Metadata de asociación y feature | Activa una encuesta, evento, programación, hilo, estado o ruta de aplicación coincidente |
| `bot` | Metadata de mensaje de bot | Puede alterar el enrutamiento/estado de edición del bot; sin contenido por sí mismo |
| `hsm` | Clasificación de categoría/tag de plantilla | Influye en el procesamiento y política de plantilla, no el texto del mensaje |
| `automated` | Marcador de automatización | Android registra un flag; no se encontró renderer de UI separado |
| `multicast` | Marcador de multicast | Android registra el estado de multicast; sin UI separada |
| `url_text`, `url_number` | Marcadores de clasificación de URL vacíos | Android registra flags; no se crea ningún link o preview independiente |
| `rcat` | Datos binarios de categoría opacos | Almacenado como metadata codificada; no se aisló ningún renderer |

---

### 6.3 Nodos de confianza, reporting y presentación

| Nodo | Forma | Efecto |
| --- | --- | --- |
| `verified_name` | `v="1"` más bytes de certificado | Actualiza la identidad de negocio verificado solo cuando la validación de certificado/estado tiene éxito |
| `reporting` | `message` anidado, token de reporting y tag | Reporting de integridad/abuso; sin UI de burbuja |
| `plaintext` | Bytes de payload de newsletter | Cuerpo de mensaje de newsletter; rama de transporte especial no-E2EE |
| `votes`, `vote`, `reaction` | Hijos específicos de newsletter | Manejo de voto/reacción de newsletter |

No copiar `verified_name`, `device-identity`, `registration`, `reporting`, `tctoken` o `cstoken` de otro mensaje. Sus valores están ligados a identidad, mensaje o cuenta.

---

## 7. Catálogo del nodo `biz`

Android 2.26.35.8 reconoce estas formas de negocio:

```text
biz [campaign_id, notification_cta, privacy_mode_ts, host_storage, actual_actors,
     native_flow_name, biz_bot]
    interactive [type=native_flow, v=1]
        native_flow [name]
    list [type=product_list]
    buttons
    quality_control [source_type, decision_id]
        decision_source [value]
```

| Familia de payload | Forma de clasificador requerida | Efecto |
| --- | --- | --- |
| Pago dividido | `biz native_flow_name="split_payment"` | Selecciona la decodificación de native-flow de split-payment |
| Lista de productos | `biz/list type="product_list"` | Selecciona la decodificación de lista de productos |
| Detalles de pedido | `biz native_flow_name="order_details"` | Selecciona la decodificación de detalles de pedido |
| Mensaje multi-producto | `biz/interactive type="native_flow" v="1"/native_flow name="mpm"` | Selecciona el decoder de native-flow MPM |
| Native flow genérico | Misma forma anidada de `interactive` con el nombre de flow real del payload | Valida y selecciona el decoder correspondiente |

El nombre de flow en el stanza debe coincidir con el mensaje cifrado. Agregar un nodo `biz` de `quick_reply`, `mpm` u otro alrededor de datos protobuf no relacionados no convierte esos datos en un mensaje interactivo; el handler de native-flow de Android (`C30285DLz`) compara la clasificación del envelope y el payload, y una discrepancia puede producir contenido no soportado o parsing fallido.

Otros campos de `biz` son metadata y no contenido:

- `campaign_id` (`C23919Agy`) asocia una campaña premium/de negocio.
- `notification_cta` (`C30280DKu`) selecciona una clasificación de call-to-action de notificación.
- `privacy_mode_ts`, `host_storage`, `actual_actors` (`DL1`) describen actores de privacidad/almacenamiento de negocio.
- `quality_control` (`C30290DLe`) suministra metadata de análisis de decisión sin renderer de burbuja directo.
- `biz_bot="1"` (`C76953au`), junto con contexto de bot válido, puede disparar un mensaje de sistema de educación sobre bot-negocio. No es una forma genérica de mostrar texto arbitrario.

El fork local de Baileys actualmente inyecta un nodo de negocio `quick_reply` para formas amplias de wrapper/mensaje especial y agrega hijos clasificadores `buttons`, `buttons_response`, `interactive_response`, `list` o `list_response`. **Este comportamiento no se encontró en el Baileys público actual y es específico del fork** — no tratarlo como un requisito universal de WhatsApp.

---

## 8. Catálogo del nodo `meta`

| Forma | Valores encontrados | Propósito y efecto |
| --- | --- | --- |
| `meta polltype="..."` | `creation`, `vote`, `edit`, `add_option` | Selecciona la operación de encuesta (`C30282DKw`); el protobuf de encuesta coincidente es obligatorio |
| `meta event_type="..."` | `creation`, `edit` | Selecciona la operación de evento (`C30281DKv`); el protobuf de evento coincidente es obligatorio |
| `meta appdata="..."` | `default`, `group_history`, `member_tag`, otros pueden ser definidos por el servidor | Enruta un handler específico de aplicación (`C30287DLb`) |
| `meta tag_reason="user_update" appdata="member_tag"` | Forma exacta del helper del emisor | Clasificación de actualización de etiqueta de miembro |
| `meta type="scheduled_message" st="seconds"/key rkid="id"` | Formas de programación y desprogramación | Lleva metadata de programación de revelación condicional (`C30293DLh`); clave/contenido deben coincidir con el payload programado |
| `meta content_type="..."` | Token de clasificación de servidor/cliente | Almacena clasificación de contenido (`C30295DLj`); sin UI de cuerpo |
| `meta origin="..."` | `ctwa`, `group_status`, `general` | Registra la procedencia del mensaje (`C76943at`) |
| `meta capi="true"` | Booleano | Marcador de origen CAPI (`C30286DLa`) |
| `meta target_id`, `target_sender_jid`, `target_chat_jid`, `from` | Identificadores de mensaje/chat | Asociación y enrutamiento de bot/CoEx |
| `meta thread_msg_id`, `thread_msg_sender_jid` | Identificadores de mensaje | Metadata de asociación de hilo/respuesta (`DLY`) |
| `meta is_status_mention="true"` | Booleano | Clasificación de mención de estado (`DL2`) |
| `meta is_group_status_mention="true"` | Booleano | Clasificación de mención de estado de grupo |
| `meta status_setting` | `denylist`, `allowlist`, `closefriends`, `contacts`, `customlist` | Clasificación de audiencia de estado (`DL4`) |
| `meta status_mentioned` | Booleano/token | Marca el estado de mención de estado |
| `meta/mentioned_users/to jid="..."` | Lista de JID | Destinatarios mencionados en el estado |
| `meta/mention_source/to jid="..."` | Lista de JID | Fuente de mención de estado |
| `meta sender_country_code`, `sender_account_kind` | Clasificación del remitente | Metadata de identidad/telemetría |
| `meta is_group_status`, `read` | Booleano/token | Metadata de estado de grupo y estado de lectura |
| `meta tm_csat_exp_ts`, `tm_csat_cooldown` | Segundos decimales | Expiración/enfriamiento de satisfacción del cliente (`C30283DKx`) |
| `meta is_wamo_sub="true"`, `original_msg_t`, `msg_edit_t` | Metadata de newsletter | Contabilidad de suscripción/edición de newsletter |
| `meta/admin_profile` | `id`, `name` anidado, `picture` anidado con `direct_path`/`id` | Metadata de presentación del administrador de newsletter |
| `meta/paid_partnership`, `meta/ai_content` | Metadata vacía o definida por el servidor | Etiquetas/clasificación de newsletter |
| `meta message_association_type` | Enum/token de asociación | Clasifica la relación con otro mensaje |

El nodo de programación no es un simple interruptor de timer: su clave de revelación, identificador de clave, `conditionalRevealMessage` cifrado, evento de revelación del servidor y timestamps forman un solo protocolo. Usar el helper de mensaje programado del fork en lugar de adjuntar manualmente este nodo.

**`meta deprecated_lid_session` — eliminado (etiqueta de versión inline, found en 2.26.35.8, eliminación confirmada en 2.26.45.10, found):** este flag legacy de compatibilidad de sesión LID estaba presente (`found`) en 2.26.35.8 y aún presente en 2.26.41.6. **No se encontró** como literal de cadena exacto en Android 2.26.45.10 ni en WA Business 2.26.45.7, confirmado por un grep exhaustivo insensible a mayúsculas (incluyendo toda variante plausible, `lid_session`/`lidsession`) a través de todo el árbol decodificado de ambos builds (`smali*/`, `res/`, `assets/`), con cero coincidencias. Las únicas coincidencias cercanas son un campo protobuf no relacionado (`is_syncd_pure_lid_session`, `LX/L9G;`, campo número 2) y falsos positivos de regex (`isValidSession`, etc.). Re-confirmado nuevamente en 2.26.47.6 a través de dos árboles de decodificación independientes (apktool smali y un árbol de fuente java jadx completo), descartando un falso negativo específico de smali. **`found`**: el literal está ausente en 2.26.45.10, 2.26.45.7 y 2.26.47.6. **`inferred`**: esto es un retiro genuino del flag transitorio de compatibilidad de migración PN→LID, no un renombrado — no se encontró ningún candidato sucesor construido por concatenación ni clase adyacente renombrada en ninguna pasada. Ver §11 para el rastro completo entre versiones.

---

## 9. `bot`, `hsm` y `reporting`

La metadata de bot actual entre clientes incluye `edit`, `edit_target_id` y `sender_timestamp_ms` en el hijo `bot`. Android además enruta mensajes de categoría peer y WASA a través de rutas especializadas (`C30284DKy`) y puede usar campos `meta target_*`. Estos campos no crean renderizado de Meta AI sin un payload de bot válido e identidad de bot aceptada.

`hsm` acepta estas clasificaciones en Android 2.26.35.8 (`C30289DLd`):

- `category`: `OTP`, `TRANSACTIONAL`, `NON_TRANSACTIONAL`, `OTHER`;
- `tag`: `AUTHENTICATION`, `UTILITY`, `MARKETING`.

`reporting` tiene esta estructura observada (leída por `C30291DLf`; `C30298DLm` lee por separado el flag `multicast` más una segunda superficie `reporting`):

```text
reporting
    message [id]
        reporting_token [v] <binary token>
        reporting_tag <binary tag>
```

El tag es requerido por el parser Android. Baileys deriva tokens de reporting a partir del message secret real y el mensaje serializado cuando aplica — bytes placeholder escritos a mano no son equivalentes.

---

## 10. Inventario de handlers (mapa estático de 2.26.35.8)

34 clases implementan `InterfaceC31216Dkn`. Los nombres obfuscados son específicos de versión y no son nombres de protocolo; no se espera que sobrevivan a otros builds (confirmado en §11 — la interfaz misma no pudo ser re-localizada en 2.26.45.10 ni en 2.26.47.6).

| Handler | Superficie leída | Rol observado | Conclusión de renderizado |
| --- | --- | --- | --- |
| `C23918Agx` | `enc duration` | Duración/terminación de ubicación en vivo | Afecta el estado de ubicación en vivo tras el descifrado, no es una UI solo de stanza |
| `C23919Agy` | `biz campaign_id` | Asociación de campaña premium/de negocio | No se encontró renderer directo |
| `C23920Agz` | `verified_name`, `verified_level` de nivel superior; certificado `verified_name v` | Procesamiento de identidad de negocio verificado | Puede afectar la presentación de negocio confiable solo tras validación |
| `C23925Ah4` | `server_id` de newsletter, `edit`, `plaintext`, votos/reacción y `meta` de newsletter | Metadata de mensaje, edición y administrador de newsletter | Puede afectar el cuerpo y etiquetas de newsletter; ruta de transporte especial |
| `C30280DKu` | `biz notification_cta` | Clasificación de CTA de notificación | El comportamiento de CTA requiere payload/contexto coincidente |
| `C30281DKv` | `meta event_type` | Clasificador de operación de evento | Protobuf de evento coincidente requerido |
| `C30282DKw` | `meta polltype` | Clasificador de creación/voto/edición/add-option de encuesta | Protobuf de encuesta coincidente requerido; envelope de voto inválido es rechazado |
| `C30283DKx` | `meta tm_csat_exp_ts`, `tm_csat_cooldown` | Expiración/enfriamiento de satisfacción del cliente | Sin UI de burbuja de mensaje |
| `C30284DKy` | `category=peer`; metadata de objetivo bot/CoEx; comprobaciones `enc type=msmsg` | Enrutamiento de bot y peer-message | El renderizado de bot requiere payload e identidad de bot válidos |
| `C30285DKz` | `biz`, clasificador de native-flow anidado, botones/lista y `hsm` | Selección de decoder native-flow/negocio y validación de consistencia | El clasificador solo no crea UI; una discrepancia puede fallar |
| `C30286DLa` | `meta capi` | Flag de origen CAPI | Sin UI directa |
| `C30287DLb` | `meta appdata` | Clasificación específica de aplicación | Depende del handler de aplicación coincidente |
| `C30288DLc` | No se recuperaron campos parseados | Handler no-op en este build | Nada encontrado |
| `C30289DLd` | `hsm category`, `tag` | Clasificación de política/categoría de plantilla | Sin contenido de cuerpo |
| `C30290DLe` | `biz/quality_control` y `decision_source` | Metadata de decisión de calidad/marketing | Sin UI directa |
| `C30291DLf` | `reporting/message/reporting_token/reporting_tag` | Validación/almacenamiento de token de reporting | Sin UI directa |
| `C30292DLg` | `type` de mensaje y allowlist de hijo directo | Verificación de companion-support | Un hijo/tipo desconocido puede volverse no soportado |
| `C30293DLh` | `meta type`, `st`, `key rkid` programados | Metadata de programación de revelación condicional | Funciona solo con payload programado cifrado coincidente y revelación del servidor |
| `C30294DLi` | `offline`, `dhash`, `bypassed`, `registration`, `device-identity` | Entrega, registro e identidad de dispositivo | Sin UI de contenido; registro malformado es rechazado |
| `C30295DLj` | `meta content_type` | Clasificación de contenido | Sin UI directa aislada |
| `C30296DLk` | `unavailable` versus `enc` | Validación de contenido no disponible | Puede seleccionar placeholder; `enc` y `unavailable` simultáneos es inválido |
| `C30297DLl` | Atributos de identidad PN/LID/username y metadata del remitente | Resolución de namespace de identidad y alias | Sin UI; afecta atribución, descifrado y claves de almacenamiento |
| `C30298DLm` | `multicast`, `reporting` | Flag de multicast y parser de reporting | Sin UI directa |
| `C30299DLn` | `edit` de nivel superior | Dispatch de mutación para valores `0`, `1`, `2`, `3`, `7`, `8` | Depende del payload; el valor `3` permanece sin resolver |
| `C76933as` | `expiration` de nivel superior | Expiración efímera | Afecta la vida del mensaje |
| `C76943at` | `meta origin` | Procedencia CTWA/estado de grupo/general | Sin UI independiente |
| `C76953au` | `biz biz_bot=1`, chat objetivo | Estado de educación de bot-negocio | Puede insertar un mensaje de sistema de educación bot-negocio |
| `DL0` | `eph_setting` de broadcast, `enc count`, alias por destinatario | Fanout de dispositivo de broadcast | Sin UI directa |
| `DL1` | `biz privacy_mode_ts`, `host_storage`, `actual_actors` | Metadata de actor de privacidad/almacenamiento de negocio | Sin UI directa |
| `DL2` | Flags de mención de estado | Validación de mención de estado/estado de grupo | Afecta el comportamiento de mención de estado con un payload de estado válido |
| `DL3` | `rcat` binario | Almacenamiento de categoría opaca | Sin renderer aislado |
| `DL4` | Audiencia de estado, usuarios mencionados y fuente de mención | Enrutamiento de audiencia/mención de estado | Puede afectar visibilidad del estado y semántica de mención |
| `DLY` | ID de mensaje de hilo y JID del remitente | Asociación de hilo | Puede agrupar/asociar un mensaje válido en superficies de soporte |
| `DLZ` | `url_text`, `url_number` | Flags de clasificación de URL | No se crea ningún link o preview sin contenido que lleve URL |

### 10.1 Allowlist de companion-support

El verificador recuperado (`C30292DLg`) acepta los tipos de mensaje `text`, `media`, `reaction`, `poll` y `event`, y los hijos directos `enc`, `device-identity`, `verified_name`, `url_text`, `url_number`, `padding`, `biz`, `meta`, `automated`, `multicast`, `rcat`, `reporting`, `bot`, `hsm` y `registration`. `participants` y `unavailable` se procesan en rutas dedicadas en lugar de esta allowlist plana. Los mensajes de newsletter tienen sus propias rutas de `plaintext`, voto y reacción.

### 10.2 Límites del decompilador

Ocho handlers contienen al menos un método que no decompiló limpiamente en los modos JADX disponibles: `C23919Agy`, `C23925Ah4`, `C30283DKx`, `C30284DKy`, `C30289DLd`, `C30291DLf`, `C30292DLg` y `C30297DLl`. Sus campos documentados fueron corroborados por métodos circundantes, salida de bytecode lineal, builders o consumidores downstream — ninguna rama faltante se presenta aquí como probadamente ausente.

---

## 11. Estabilidad del vocabulario entre versiones (2.26.45.10, WA Business 2.26.45.7, 2.26.47.6, 2.26.49.6, 2.27.2.2)

**Etiqueta de versión inline — 2.26.45.10/2.26.45.7/2.26.47.6, mezcla found/inferred/unknown.** La extracción de 34 handlers de arriba no es re-derivable sin volver a ejecutar el extractor contra un conjunto de símbolos renombrado, lo que necesita un árbol de fuente jadx más completo del que el tooling de este tema permite en una sola pasada. Lo siguiente es una re-verificación **solo de vocabulario**: cada literal de cadena de atributo/nodo en §5–§10 fue grepeado directamente contra el árbol smali decodificado (`grep -rl` sobre `smali*/`) para cada build posterior.

| Build | Método | Resultado |
| --- | --- | --- |
| 2.26.45.10 | Grep de literal smali, cada término del catálogo | Todos presentes (`found`), sin eliminaciones excepto `deprecated_lid_session` (ver §8) |
| 2.26.45.7 (WA Business) | Mismo grep negativo exhaustivo solo para `deprecated_lid_session` | Ausente, igual que 2.26.45.10 (`found`) |
| 2.26.47.6 | Grep smali repetido + árbol de fuente java jadx completo (primera versión donde un árbol jadx completo estuvo disponible) | Todos presentes (`found`), ausencia de `deprecated_lid_session` reconfirmada en ambos árboles (`found`) |
| 2.26.49.6 | `grep -rF` smali, solo consumidor | Todos los términos comprobados presentes (`found`); `deprecated_lid_session`/`deprecated_lid` siguen ausentes; productor de stanza de `recipient_pn` localizado (ver §5.2) |
| 2.27.2.2 (consumidor; Business no consultado) | `grep -rlF` smali de literal exacto más lectura de los métodos parser/productor nombrados | Atributos de transporte/identidad, `biz`, `meta`, `status_setting`, `hsm`, `reporting`, hijo `bot` (`edit_target_id`, `sender_timestamp_ms`), marcadores de entrega, todos presentes (`found`); `deprecated_lid_session` y `deprecated_lid` ausentes (`found`, la lectura de retiro sigue `inferred`) |

Nota de metodología (`found`, con salvedad): ejecutar la misma búsqueda de literal entre comillas solo contra un árbol java jadx da resultados falsos de "no encontrado" para aproximadamente la mitad de los términos del catálogo (p. ej. `target_sender_jid`, `thread_msg_id`, `biz_bot`, `padding`) — las constantes de cadena largas o divididas por el obfuscador no siempre se reconstruyen como un único literal entre comillas en Java decompilado como sí lo hacen en smali. El método `grep -rl` sobre smali es el confiable para comprobaciones de presencia literal en estas pasadas; jadx se usa mejor para contexto de clase/campo, que es cómo se confirmó que el señuelo de `deprecated_lid_session` (`is_syncd_pure_lid_session`, un campo/pref key de estado de sincronización protobuf no relacionado) no estaba relacionado.

### 11.1 Adiciones de 2.27.2.2 (consumidor, estático, nada `tested`)

- **Los ids de clase de los parsers rotaron de nuevo (`found`).** Los parsers de stanza ahora están en `smali_classes8/X/`. Re-resueltos por string handle, válidos solo para este build: parser `edit` `Eua` (log `unrecognizededit`), lector `hsm` `EuM` (category `OTP`/`TRANSACTIONAL`/`NON_TRANSACTIONAL`/`OTHER`, tag `AUTHENTICATION`/`UTILITY`/`MARKETING`, sin cambios), lector native-flow `interactive`/`native_flow` `Eu5` (`type=native_flow`, `v`, `name`), `quality_control` `EuN`, rechazo `<enc>`+`<unavailable>` `EuW` (log `Received <enc> and <unavailable> in same message stanza`), `notification_cta` `EtQ`, `tm_csat_exp_ts` `EtV`, `user_update` `Eo7`, `registration` `Eur`. Los nombres `C302xxDLx` de §5-§10 son solo de 2.26.35.8 y no se mapearon uno a uno sobre estos.
- **Sin delta a nivel de stanza.** El delta de proto asignado nominalmente a este tema, el nuevo mensaje de nivel superior `V7E` (gemelo Business `KOL`), no es un payload de stanza: es el payload local en disco de las publicaciones de estado programadas (`found` la clase y 7 campos: `content` `Message`, `audience` `StatusPrivacyAction`, `recipientLid`, `payloadVersion`, `statusMentions`, `pairedContent`, `linkPreviewFavicon`; rol `inferred`). Persistido por `X/TS4` (`ScheduledStatusFileStore`), tabla `scheduled_status_send`; se lee y escribe solo a través de ese store y nunca se envía tal cual. Su eventual publicación en el wire pertenece a la ruta de status/broadcast, no a este catálogo. `V7E.recipientLid` no está relacionado con el atributo de stanza `recipient_lid`. Ningún literal nuevo de atributo de stanza o nodo hijo es atribuible a él (`inferred`).
- Los cambios de proto en otras partes (37 clases cambiadas en el diff 2.26.49.6 a 2.27.2.2) no se mapearon clase por clase a payloads de poll/event/interactive: `unknown`.

**`unknown` tras todas las pasadas:**
- El nombre actual exacto (posterior a 2.26.35.8) de `InterfaceC31216Dkn` y sus 34 implementadores — no re-localizado en 2.26.45.10, 2.26.47.6 ni 2.27.2.2 (el literal `InterfaceC31216Dkn` tiene cero hits smali en 2.27.2.2); encontrarlo necesita primero el nombre de la interfaz para acotar una decompilación jadx, un problema de huevo y gallina que ninguna pasada resolvió.
- Si se introdujo algún vocabulario de atributo/nodo *nuevo* después de 2.26.35.8 (sigue siendo cierto en 2.27.2.2) — cada pasada de re-verificación comprobó solo la presencia continua de los términos del catálogo existente, no un escaneo de descubrimiento fresco de literales recién agregados.
- Si el valor de `deprecated_lid_session` ahora viaja bajo un mecanismo completamente distinto (p. ej. un código enum numérico en lugar de una clave de cadena) en lugar de haber sido eliminado del todo — no se encontró evidencia positiva para esta alternativa, pero tampoco fue descartada.

---

## 12. Datos automáticos versus suministrados por el caller

| Datos | Dueño normal |
| --- | --- |
| `id`, `to`, `type`, `participant`, `recipient`, `device_fanout` | Lógica de relay/reintento de Baileys |
| `addressing_mode`, `expiration` | Metadata de grupo y Baileys |
| `enc`, `participants`, `device-identity` | Capa de cifrado/sesión de Baileys |
| `reporting` | Helper de reporting de message-secret de Baileys |
| `tctoken`, `cstoken` | Almacenes de token de auth-state y helper de token |
| Alias PN/LID | Mapeo de identidad, remitente/servidor y fanout de dispositivo |
| `edit`, `meta` de encuesta/evento | Helper de envío/mutación de alto nivel |
| Clasificador `biz` de negocio | Generador de mensaje emparejado a su payload protobuf |
| `additionalAttributes` o `additionalNodes` arbitrarios | Caller, solo para una ruta de alto nivel documentada como faltante |

La regla más segura es usar un método de alto nivel de Baileys cuando exista uno. Las extensiones de bajo nivel son apropiadas solo cuando el payload completo, la clasificación y el contrato del receptor han sido trazados juntos.

---

## 13. Implementación de Baileys (fork local)

El fork en checkout (basado en WhiskeySockets Baileys `7.0.0-rc13`) expone un guard más un conjunto de helpers wrapper delgados alrededor de `relayMessage`. Todos los nombres de atributo reservados son rechazados antes de construir el stanza, y cada valor de `additionalAttributes` debe ser una cadena:

```js
const RESERVED_ATTRIBUTES = new Set([
    'id', 'to', 'from', 't', 'type', 'participant', 'participant_pn',
    'participant_lid', 'participant_username', 'sender_pn', 'sender_lid',
    'recipient', 'recipient_pn', 'recipient_lid', 'recipient_latest_lid',
    'peer_recipient_pn', 'peer_recipient_lid', 'peer_recipient_username',
    'addressing_mode', 'device_fanout'
])

const assertCallerAttributes = attributes => {
    for (const [name, value] of Object.entries(attributes || {})) {
        if (RESERVED_ATTRIBUTES.has(name)) {
            throw new TypeError(`Transport attribute is library-managed: ${name}`)
        }
        if (typeof value !== 'string') {
            throw new TypeError(`Stanza attribute must be a string: ${name}`)
        }
    }
}

const relayWithStanzaExtensions = async (
    snowi, jid, message,
    { messageId, additionalAttributes = {}, additionalNodes = [] } = {}
) => {
    assertCallerAttributes(additionalAttributes)
    return snowi.relayMessage(jid, message, { messageId, additionalAttributes, additionalNodes })
}
```

Los helpers wrapper tipados construidos sobre `relayWithStanzaExtensions` en el fork (`relayPollCreation`, `relayEventCreation`, `relayClassifiedMutation`, `relayNativeFlow`, `relayProductList`, `relaySplitPayment`, `relayOrderDetails`, `relayMultiProductMessage`, `relayThreadMessage`, `relayOriginClassifiedMessage`, `relayHsmClassifiedMessage`) construyen cada uno exactamente una de las formas de clasificador de §7–§8 y validan argumentos tipo-enum (código `edit`, `origin`, categoría/tag de `hsm`) contra los conjuntos de valores conocidos antes de llamar a través. Fuente completa: `baileys-examples.js` en el directorio `Protocols/message-stanza-extensions/` del research archive (interno al fork; no subido al Baileys público).

### 13.1 Guía para el caller / mal uso

| Mal uso | Consecuencia | Fix |
| --- | --- | --- |
| Pasar atributos `id`/`to`/`type`/`participant`/alias mediante `additionalAttributes` | Rechazado por `assertCallerAttributes` en el fork; en un cliente sin este guard, sobrescribe silenciosamente valores de transporte | Usar los parámetros normales de `relayMessage` |
| Adjuntar un clasificador `biz` sin el payload protobuf coincidente | Discrepancia de decoder; contenido no soportado o parsing fallido | Emparejar clasificador y payload juntos, como hacen los helpers wrapper tipados |
| Establecer `polltype`/`event_type`/`edit` sin protobuf de mutación | No se crea ninguna UI | Usar el helper tipado del fork, nunca una entrada `additionalNodes` desnuda |
| Copiar `device-identity`, `registration`, `reporting`, `tctoken`, `cstoken` o `verified_name` de otro mensaje | La validación ligada a identidad, mensaje o cuenta falla | Regenerar por mensaje/cuenta; nunca reutilizar |
| Confiar en `additionalNodes` en un relay de newsletter en este fork | Nodos descartados silenciosamente (la rama retorna antes del paso de append) | Tratar los envíos de newsletter como una ruta de código separada, no con `additionalNodes` |
| Asignar `edit="3"` por analogía a `1`/`2`/`7`/`8` | Comportamiento Android desconocido — no reproducido desde ningún emisor conocido de Baileys/whatsmeow | No enviar `edit="3"`; su significado está sin resolver |

---

## 14. Modos de fallo

| Síntoma | Causa | Fix |
| --- | --- | --- |
| Confirmaciones/reintentos/asociaciones se rompen | El caller sobrescribió `id`, `to` o `type` vía `additionalAttributes` | Nunca establecer estos; usar los propios parámetros de `relayMessage` |
| Namespace de identidad incorrecto seleccionado, entradas de chat duplicadas o mal atribuidas | Atributos de alias PN/LID inventados | Usar solo alias que la capa de identidad/servidor realmente produjo |
| Mensaje parseado con el decoder incorrecto | El nombre de flow de `biz` no coincide con el protobuf cifrado | Mantener clasificador y payload sincronizados (usar el helper tipado) |
| No aparece ninguna UI pese a un clasificador `meta`/`biz` | `polltype`, `event_type` o `edit` enviado sin el protobuf de mutación requerido | Suministrar el payload coincidente, no solo metadata |
| El envío falla la validación de firma/secret/identidad | Nodo binario autenticado (`device-identity`, `reporting`, nodos de token) copiado de otro mensaje | Regenerar el nodo para el mensaje/cuenta actual |
| Mensaje clasificado como "no soportado" por la lógica de companion-support | Hijo directo o `type` desconocido fuera de la allowlist (§10.1) | Usar solo hijos/tipos en la allowlist recuperada |
| El envío de newsletter no tiene nodos del caller aplicados | La rama de newsletter de Baileys inspeccionada retorna antes del paso común de append de `additionalNodes` | No confiar en `additionalNodes` para relays de newsletter en este fork |

---

## 15. Distinciones clave

- `additionalAttributes`/`additionalNodes` son **metadata de transporte**, no un segundo cuerpo de mensaje. El protobuf cifrado dentro de `enc` siempre es la fuente real de contenido; los datos a nivel de stanza solo clasifican, enrutan o autentican.
- Un clasificador `biz`/`meta`/`hsm` sin payload coincidente no es equivalente a "la feature que nombra" — en el mejor caso se ignora, en el peor causa una discrepancia de decoder o un estado de mensaje no soportado.
- Los atributos configurables por el caller (§5) son de distinta naturaleza que los atributos solo de lado de recepción (`from`, `t`, `notify`, `display_name`, etc.) — estos últimos nunca deberían ser establecidos por un emisor.
- El comportamiento de inyección de clasificador `quick_reply`/botón del fork (§7) es **específico del fork**, no encontrado en el Baileys público actual ni en el propio catálogo de clasificador de Android como mecanismo genérico — no generalizarlo a otros tipos de mensaje.
- La estabilidad del vocabulario (§11) no es la misma afirmación que la estabilidad de handler/clase: que los literales de cadena sobrevivan entre builds no dice nada sobre si la misma estructura de 34 clases, o algo parecido, aún existe en builds posteriores.

---

## 16. Flujo de extremo a extremo

```text
[Caller]
  │  additionalAttributes, additionalNodes
  ▼
[Baileys relayWithStanzaExtensions]
  │  assertCallerAttributes() rejects reserved names / non-string values
  ▼
[Baileys relayMessage]
  │  generates id/to/type, encrypts payload into enc, builds participants/
  │  device-identity/reporting/token children, merges caller attrs + appends
  │  caller nodes (newsletter branch: appends before this step — caller nodes dropped)
  ▼
[<message> stanza on the wire]
  │
  ▼
[Android companion-support allowlist (C30292DLg)]
  │  type/child-name check — unknown child/type → unsupported
  ▼
[Per-attribute / per-node handler dispatch (34 classes)]
  │  each handler reads its own attribute/node group
  ▼
[Encrypted protobuf decryption + decoder selection]
  │  classifier must agree with payload shape
  ▼
[Effect: routing / identity / UI / rejection / placeholder]
```

---

## Desconocidos

Los niveles de evidencia siguen el propio contrato `found`/`tested`/`inferred`/`unknown` del research archive (`IMPORTANT.md`). Nada en este reporte es `tested on` más allá de extracción con scanner y lecturas deterministas a nivel de fuente — ningún envío entre dos cuentas, ninguna prueba de renderizado visual, en ninguna pasada.

**Found (análisis estático JADX/smali, el nivel más fuerte aquí):**
- El catálogo completo de atributos/nodos de §5–§10 y el mapa de 34 handlers, acotado a Android 2.26.35.8.
- La allowlist de companion-support y la lista de handlers limitados por el decompilador (§10.1–§10.2).
- La presencia de vocabulario (sin eliminaciones más allá de una) hasta 2.26.45.10, 2.26.45.7, 2.26.47.6, 2.26.49.6 y el consumidor 2.27.2.2 (§11).
- La ausencia de `deprecated_lid_session` en 2.26.45.10, 2.26.45.7, 2.26.47.6, 2.26.49.6 y el consumidor 2.27.2.2 (grep exhaustivo; árboles smali y jadx hasta 2.26.47.6).
- El guard de atributo reservado del fork y los helpers de relay tipados (§13).

**Inferred (la propia lectura del research archive, no una afirmación literal de la fuente):**
- La ausencia de `deprecated_lid_session` siendo un retiro genuino de feature en lugar de un renombrado o técnica de ocultamiento (§8, §11) — basado en una búsqueda negativa exhaustiva y el nombre autodescriptivo del atributo, no en un commit de migración o entrada de changelog encontrado.
- Las columnas de conclusión de renderizado a través de §10 ("no renderer isolated", "no direct UI") — estas describen lo que *no se encontró* en el análisis estático, no un negativo probado mediante pruebas dinámicas.

**Unknown (evidencia ausente, no asumida falsa ni verdadera):**
- El significado de `edit="3"` (§5.3, §13.1) — aceptado por el parser Android (reconfirmado en 2.27.2.2), sin semántica confiable recuperada en ninguna pasada.
- El nombre obfuscado actual (posterior a 2.26.35.8) de `InterfaceC31216Dkn` y sus 34 implementadores (§10, §11) — no re-localizado en 2.26.45.10 ni en 2.26.47.6.
- Si se *agregó* algún vocabulario de atributo/nodo después de 2.26.35.8 — todas las pasadas de re-verificación comprobaron solo la presencia continua de términos existentes, no un descubrimiento nuevo.
- Si la funcionalidad de `deprecated_lid_session` se movió a una codificación distinta (p. ej. numérica) en lugar de ser eliminada (§11) — no se encontró evidencia en ningún sentido.
- El ancho de 4 bytes de `registration` y el build Business 2.27.2.2 para este tema (no re-comprobados en 2.27.2.2).
- El comportamiento en vivo del lado del servidor para cualquier combinación clasificador/payload — todos los hallazgos son estáticos; no se interceptó tráfico ni se realizó ningún envío entre dos cuentas.
