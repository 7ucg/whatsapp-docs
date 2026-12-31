<!-- src-sha1: b9d7780cd7566e4458594995bbf42ad900589312 -->
# WhatsApp XMPP Namespaces (Android) — Full RE Report
**Versión:** 2.27.2.2 (literales de namespace y clases builder reescaneados; los árboles de nodos de las secciones más antiguas están etiquetados 2.26.20.8) | **Fecha:** 2026-12-31
**Alcance:** Todo `xmlns` / namespace IQ que el cliente Android adjunta a stanzas XMPP binarias, agrupado por función con dirección, tipo de IQ, atributos y nivel de evidencia; namespaces con prefijo (`w:`/`urn:xmpp:`/`fb:`) y de palabra simple; tokens de tipo de notificación entrantes; deltas de versión 2.26.20.8 → 2.27.2.2; diferencias consumer vs Business

---

## 1. Visión general

El cliente Android habla XMPP binario (ver `WA_BINARY_NODE_ENCODING.md`, `WA_NOISE_TRANSPORT.md`). Cada IQ lleva `xmlns="<namespace>"` en su raíz; el namespace selecciona el manejador del lado servidor y `type` (`get`/`set`/`result`/`error`) el verbo. Los namespaces son literales de cadena en el smali (`const-string "xmlns"` seguido del valor) y en el diccionario de tokens binarios de 2.27.2.2 (`X/1o7`, `found`: contiene `fb:thrift_iq`, `fb:multiway`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:dirty`, `w:*` como entradas del diccionario, es decir, tokens de cable).

| Métrica (2.27.2.2) | Valor | Nivel |
|---|---|---|
| Literales de namespace con prefijo, consumer `com.whatsapp` | **29** | `found` |
| Literales de namespace con prefijo, Business `com.whatsapp.w4b` | **30** (añade `w:biz_utils`) | `found` |
| Namespaces de palabra simple asignados directamente a `xmlns` (consumer, escaneo de adyacencia, sin ruido) | unos 21 (sección 3) | `found` |
| Namespaces con árbol de nodos documentado (fuente 2.26.20.8) | 13 | `found` (2.26.20.8) |
| Namespaces vistos solo como literal, árbol no revertido | ver sección 7 | `unknown` |

Nada de esto se ejecutó contra un servidor real: cada fila es `found` (literal / builder leído del smali) salvo que se marque `inferred` o `unknown`; ninguna fila es `tested`.

### 1.1 Informes relacionados (con referencias cruzadas, sin duplicar)

| Informe | Cubre |
|---|---|
| `WA_XML_STANZAS.md` | Corpus Web Smax, tabla de push del servidor, los árboles de nodos 2.26.20.8 (status, w:pay, w:stats, encrypt, tos, SyncD, md, call), narrativa de deltas de versión del conjunto de namespaces |
| `WA_USYNC.md` | consultas `usync` |
| `WA_GROUPS_AND_COMMUNITIES.md`, `WA_GROUP_HISTORY.md` | `w:g2`, `w:gp2` |
| `WA_INTEROP.md` | `w:interop` |
| `WA_APPSTATE_SYNC.md` | `w:sync:app:state` |
| `WA_LINKED_DEVICE_PAIRING.md` | `md`, `link_code_companion_reg` |
| `WA_PAYMENTS.md` | `w:pay`, namespaces simples adyacentes a pagos |
| `WA_WAM_ANALYTICS.md`, `WA_BAN_SYSTEM_DEEP_EN.md` | `w:stats`, `privatestats` |
| `WA_TCTOKEN_CSTOKEN.md` | IQ de token `privacy`, tctoken de `w:profile:picture` |
| `WA_ACCOUNT_SECURITY.md` | `urn:xmpp:whatsapp:account`, passkey, 2FA, `w:auth:*` |
| `WA_CLIENT_INTEGRITY.md` | `waffle` |
| `WA_MEDIA_UPLOAD.md` | `w:m` (media_conn) |
| `WA_BROADCAST_LISTS.md` | `w:b` |
| `WA_AB_PROPS.md` | `abt` |
| `WA_GRAPHQL_MEX_IDS.md` | operaciones `w:mex` |
| `WA_CALL_SIGNALING.md` | stanza `<call>` |

Los ids de clase ofuscados de abajo son de 2.27.2.2 y rotan en cada build; no los reutilices para otra versión.

---

## 2. Método y reglas de evidencia

| Elemento | Detalle |
|---|---|
| Árbol fuente | consumer `WA-APK-BETA/2.27.2.2/apktool-base`, Business `2.27.2.2-business/apktool-base` (smali, todos los directorios `smali*`) |
| Escaneo con prefijo | `const-string(/jumbo) vN, "w:|urn:xmpp:|fb:..."` sobre todos los directorios; ampliar la clase de caracteres da el mismo conjunto |
| Escaneo de palabra simple | `const-string "xmlns"` seguido en un máximo de 8 líneas por un valor `const-string`; nombres de clase resultantes confirmados leyendo los literales circundantes de más de 20 builders (`found`) |
| Dirección | out = la clase builder construye un IQ y lo envía; in = el namespace/tipo aparece en una tabla de despacho de notificación/recibo; "both" solo donde existen ambos |
| Verbo | `get`/`set` leído del literal junto a `type` en el builder; literal ausente = `unknown` |
| No cubierto | namespaces construidos por concatenación de cadenas y stanzas construidas en código nativo (`libwhatsapp.so`, `libwhatsappmerged.so`) son invisibles a un escaneo de literales (`unknown` por construcción) |
| Ruido heurístico | los escaneos de adyacencia también aciertan en clases no relacionadas (`X/9r0`, `X/RS7`, `X/BHh`, `X/Jwb` llevan `type`/`spam`/`qr` como cadenas simples); esos aciertos se excluyen abajo |

---

## 3. Catálogo por función

Columnas: Namespace | Dirección y verbo | Atributos / hijos vistos en el builder (`found`) | Evidencia (clase 2.27.2.2) | Nivel. Los roles en la prosa de "Uso" son `inferred` a partir de los literales salvo que se cite un árbol 2.26.20.8.

### 3.1 Transporte, keepalive, push, configuración

| Namespace | Dir / verbo | Atributos / hijos | Evidencia | Nivel |
|---|---|---|---|---|
| `urn:xmpp:ping` | solo literal (diccionario de tokens y despacho de stanzas) | — | `X/1nO`, `X/1o7` | `found` (literal); builder `unknown` |
| `urn:xmpp:whatsapp:push` | out, `set` (registro) y `get` (config) | `config`, `version`, `platform` (`gcm`, `fbns`, `apple`, `apple_dev`, `apple_inhouse`, `smbi`, `smbi_dev`, `worki*`, `web`, `wns`, `sms`, `voice`), `pkey`, `num_acc`, `voip_payload_type`, `app_mute`, `adm`, `settings` | `X/E2r` (set), `X/1od` (get), `X/Jyh` | `found`; semántica `inferred` (registro de token push) |
| `urn:xmpp:whatsapp:dirty` | in (dirty-bit) / out (clean) | `ib` > `dirty` (`type`, `t`); `clean` | `X/0zM`, `X/1o7` | `found` (literal); flujo `<ib><dirty type="account"/>` `inferred` (2.26.20.8) |
| `fb:update` | in (token de tipo de notificación) | — | `X/DbD`, `X/DmW` | `found` |
| `w:m` | out, `get` | `media_conn` > `auth_token`, `auth_ttl`, `conn_ttl`, `hosts`, `hostname`, `ip4`, `ip6`, `class`, `fallback_*`, `download_buckets`, `max_buckets`, `max_autodownload_retry`, `max_manual_retry`, `is_new`, `force_ip` | `X/0c9` (RouteSelector) | `found`; ver `WA_MEDIA_UPLOAD.md` |
| `abt` | out, `get` | `props`, `protocol`, `hash`, `refresh_id`, `ab_props:sys:config_hash` | `X/NZx` (refresco de AB props); `X/CdJ` (AB props de grupo, `hash`) | `found`; ver `WA_AB_PROPS.md` |
| `w:mex` | out, `get` | `query` (`query_id`) | `X/0T2` | `found`; GraphQL sobre IQ, operaciones en `WA_GRAPHQL_MEX_IDS.md` |
| `fb:graphql` | out, `get` | `smax_id`, `version`, `algorithm` `rsa2048`, `encryption_metadata` (`nonce`, `auth_tag`, `encrypted_key`, `encrypted_data`, `auth_metadata`), `timestamp` | `X/FhF`, `X/FhG` (+ constantes `X/FhI`, `X/FhJ`) | `found`; rol del payload `inferred` |
| `fb:multiway` | solo literal | — | `X/1o7` (diccionario de tokens) | `found` (literal); uso `unknown` |
| `fb:thrift_iq` | out, `get` (3 builders, ningún `set` encontrado) | `smax_id` `4` + `account_number`/`code`/`expected_source_url` (contexto CTWA, `X/RIv`); `smax_id` `91` (`X/Gx7`); `verify_link` (`DeepLinkActivity`) | consumer; Business tiene más aciertos de literal (16 vs 4) | `found`; el tag `set` de bug-report `105` de 2.26.20.8 es `unknown` aquí |

### 3.2 Cuenta, autenticación, seguridad

| Namespace | Dir / verbo | Atributos / hijos | Evidencia | Nivel |
|---|---|---|---|---|
| `urn:xmpp:whatsapp:account` | out, `get` y `set` | 2FA: `2fa` > `code`, `email`; GDPR: `gdpr` `action="request"` `report_type`; clave de cifrado del backup cifrado: `crypto`, `version`, `password`, `google`, `action` `create`/`get`; literales de gestión de cuenta | `X/1Nr` (set 2FA), `X/1Nt` (get 2FA), `Gsi` (solicitud de informe GDPR), `BackupSendMethods`, `X/0zM`; 11 clases en total | `found`; ver `WA_ACCOUNT_SECURITY.md` |
| `w:account_defence` | out, `set` | `smax_id`, `approve` (`true`), `device_logout`, `code`, `id` | `X/JgO` | `found`; rol "defensa contra robo de cuenta" `inferred` |
| `w:auth:key` | out, `set` | `key`, `keystore`; contadores del cliente `remaining_auth_key_rotation_attempts`, `last_succeeded_/last_failed_auth_key_rotation_attempt` | `X/1TK` | `found`; emparejado con el tipo de notificación `authkey_rotation` (`inferred`) |
| `w:auth:backup:token` | out, `set` | `token`, `to`=`s.whatsapp.net`; almacén de tokens `blockstore`, `com.google`, `foa` | `X/JNS` (`BackupTokenProtocolHelper`) | `found`; rol `inferred` |
| `passkey` | out, `get`/`set` (también MEX) | `credential`, `credential_create`, `credential_ids`, `key_attestation`, `passkey_create_challenge`; MEX `PasskeyDeleteMutation`, `PasskeyListExistResponseQuery` | `PasskeyServerApiImpl` | `found`; ver `WA_ACCOUNT_SECURITY.md` |
| `waffle` | out, `get` | `smax_id`, `only_if_suspended`, `timestamp` | `X/EfG`, `X/GyX`; otros aciertos `X/IIT`, `X/IIV` | `found`; rol de integridad `inferred`, ver `WA_CLIENT_INTEGRITY.md` |
| `privatestats` | out, `get` | token ACS: `sign_credential`, `blinded_credential`, `signed_credential`, `dleq_proof`, `acs_public_key`, `config_id`, `project_name`, `version`; también en `JniBridge` | `X/2H3` (ACSSender/ACSToken), `JniBridge` | literales `found`; esquema de firma ciega `inferred`, ver `WA_BAN_SYSTEM_DEEP_EN.md` |
| `privacy` | out, `set` / `get` | job de token: `generate-tc-token`, `tokens`, `token`, `trusted_contact`, `jid`; job de lista: `contact_allowlist`, `contact_blacklist`, `dhash`, `org`, `orgs_list`, `add`, `remove`, `value` | `GeneratePrivacyTokenJob`, `X/C1L` | `found`; ver `WA_TCTOKEN_CSTOKEN.md` |
| `blocklist` | out, `get`/`set` | `blocking`, `blocking_status`, `dhash`, `item`, `jid`, `action` `add`/`remove` (dhash de lista de bloqueo v2) | `X/1xX` (también contiene `w:comms:chat`, `w:biz`) | `found`; roles por atributo `inferred` |
| `w:comms:chat` | out, `get`/`set` | conmutador de estado de bloqueo de chat (`getChatBlockingStatus`, `updateChatBlockingStatus`, nota 2.26.20.8) | `X/1xX` | literal `found`; árbol `unknown` |
| `w:comms` | out | literal en dos builders | `X/DQd`, `X/IIT` | literal `found`; árbol `unknown` |
| `w:qr` | out, `get` (QR de contacto) y `set` (`revoke`) | `action`, `code`, `contact`, `qr`, `revoke` | `X/JgP` (`sendGetContactQrCode`) | `found` |

### 3.3 Claves de cifrado

| Namespace | Dir / verbo | Atributos / hijos | Evidencia | Nivel |
|---|---|---|---|---|
| `encrypt` | out, `set` (subir pre-keys) y `get` (obtener para un dispositivo); también en los tokens de tipo de notificación | `registration`, `type`, `identity`, `list`/`key` (`id`, `value`), `skey` (`id`, `value`, `signature`), `user` `jid` `reason="identity"`; pre-keys PQ (`fetchPqPrekey`, "a PQ session upgrade must fetch PQ prekeys") | 6 builders (`X/0c1`, `X/0zM`, `X/EF4`, `X/EJl`, `X/Euv`, ...) | `found` (árboles: 2.26.20.8; literales PQ 2.27.2.2) |
| `key_transparency` | out, `get` | literal junto a `xmlns` en `X/IIT` | `X/IIT` | literal `found`; árbol `unknown` |

### 3.4 Multi-dispositivo, emparejamiento de compañero, estado de la app

| Namespace | Dir / verbo | Atributos / hijos | Evidencia | Nivel |
|---|---|---|---|---|
| `md` | out, `set` | `link_code_companion_reg` (`stage`, `link_code_pairing_nonce`, `link_code_pairing_wrapped_companion_ephemeral_pub`, `companion_server_auth_key_pub`), `remove-companion-device` (`jid`, `reason`, `all`), actualización de `key-index-list` (`ts`, índice de clave adv) | `X/0d8`, `X/JgR`, `X/14u`, `X/17f`; 9 clases en total | `found`; ver `WA_LINKED_DEVICE_PAIRING.md` |
| `w:sync:app:state` | out, `set` | `sync` > `collection` (`name`, `version`, `return_snapshot`), `patch`, `data_namespace` | `X/QYk`, `X/DQd` | `found`; ver `WA_APPSTATE_SYNC.md` |

### 3.5 Contactos, perfil, presencia

| Namespace | Dir / verbo | Atributos / hijos | Evidencia | Nivel |
|---|---|---|---|---|
| `usync` | out, `get` | `device`, `device-list`, `device_hash`, `contact`, `business`, `devices`, `backoff`, códigos de error `401`/`403`/`404` | `X/0on` y 4 más | `found`; ver `WA_USYNC.md` |
| `w:profile:picture` | out, `get` y `set` | get: `target`, `query`, `picture`, `preview`, `tctoken`, `common_gid`, `direct_path`; set: `encryption_metadata`, `reupload`, `fbid` | `X/ApE` (get), `X/HLt` (set), `X/0bn` | `found` |
| `disappearing_mode` | out, `get` | solo `to` | `X/Bpj` | `found`; también un token de tipo de notificación |
| `location` | out, suscripción de tipo `set` | `subscribe`, `participants`, `target`, `jid`, `message_id` (suscripción de ubicación en vivo) | `X/RRy` (`LocationSubscriptionSendMethods`) | `found`; también token de notificación `location` |
| `status` | out, `get`/`set` | `privacy` > `list` (`type` `contacts`/`whitelist`/`blacklist`), `customlist` (`id`, `listname`, `emoji`, `selected`, `deleted`), `user` `jid` | `GetStatusPrivacyJob`, `SendStatusPrivacyListJob` | `found`; árbol 2.26.20.8, campos del builder releídos en 2.27.2.2; timeout 32000 ms (`found`) |
| `newsletter` | out | tres builders; `live_updates`, `message_updates`, `status_updates`, `messages`, `my_addons`, `question_responses`, `reports` (hijos) | `X/DQd` | `found`; ver `WA_CHANNELS_NEWSLETTERS.md` |
| `w:b` | out, `get`/`set` | `lists`, `list`, `delete` (listas de difusión), `badge`, `route` | `X/0oX`, `X/3dt`, `X/DQd` | `found`; ver `WA_BROADCAST_LISTS.md` |
| `w:p` | out, `get` | solo literal en `X/DQd` | `X/DQd` | literal `found`; rol `unknown` |

### 3.6 Grupos, comunidades, interop

| Namespace | Dir / verbo | Atributos / hijos | Evidencia | Nivel |
|---|---|---|---|---|
| `w:g2` | out, `get`/`set` | `create`, `add`, `leave`, `accept`, `invite`, `invite_code`, `participant`, `description`, `mode`, `add_request`, `include_membership_form`, `linked_groups`, `sub_group_suggestions_action`, `group_join`, `membership_approval_mode`, `member_add_mode`; 22 clases | `X/0bn` (`GroupXmppMethods`), `X/0cA`, `II9`, `DeactivateCommunityIQProtocolHelper` | `found`; ver `WA_GROUPS_AND_COMMUNITIES.md` |
| `w:gp2` | in (vocabulario de notificación / recibo de grupo) | lista de participantes: `participant`, `participant_pn`, `participant_username`, `lid`, `join_time`, `group_history_sent`, `parent_group_jid`, `participant_label` | `X/JRX`, `X/Dnp` (tipos de recibo `delivery`, `read`, `played`, `read-self`, `played-self`, `inactive`, `psa`), `X/Dac`, `X/DmW` | `found`; dirección in = `inferred` (sin asignación de `xmlns` en un builder) |
| `w:interop` | out | info de grupo interop (`sendGetInteropGroupInfo`) | `X/IIT`, `X/IIU` | `found`; ver `WA_INTEROP.md` |

### 3.7 Business

| Namespace | Dir / verbo | Atributos / hijos | Evidencia | Nivel |
|---|---|---|---|---|
| `w:biz` | out, `get` | `business_profile` > `profile` (`jid`, `tag`); `verified_name` `fetch_cert`; config de motivo de bloqueo | `X/JgQ` (perfil), `X/EOm` (cert VName), `X/1xX`, `X/IIT`, `X/IIU` | `found` |
| `w:biz:catalog` | out, `get` | `biz_jid`, `signed_user_info` | `X/LeB` | `found`; rol `inferred` |
| `w:biz:msg_feedback` | out, `set` | `action` `set_preference`/`unset_preference`; `feedback` `interested`/`not_interested`/`no_preference`; `jid`; `user_feedback` | `X/FEv` | `found` |
| `w:biz:directory` | solo literal | — | `X/1o7` (Business: 2 aciertos) | literal `found`; uso `unknown` |
| `w:biz_utils` | solo Business | — | Business `X/PCY` | literal `found`; uso `unknown` |

### 3.8 Pagos (namespaces simples adyacentes, `inferred` por estar en builders de pagos)

| Namespace | Dir / verbo | Atributos / hijos | Evidencia | Nivel |
|---|---|---|---|---|
| `w:pay` | out, `get` y `set` | `upi` `action` `upi-get-banks` / `upi-batch` (`version` `2`, `provider-type`, `popular-banks`, `account-type` `CREDIT`/`CREDIT_LINE`/`CURRENT`/`DEFAULT`, `include-banks`), `upi-log-p2m-event` (`reference_id`, `payment_config_id`, `receiver`), acciones de Brasil `br-get-merchant-config`, `br-get-p2m-checkout-session`, `br-save-cpf`, `get-pix-info`, `complete-pix-transaction` | `IndiaUpiBankPickerActivity`, `X/IPS` (`upi-batch`), `X/IPM`, `X/IIU`, `X/Hrs`; 8 clases | `found`; `upi-batch` también está en 2.25.20.83 (no es nuevo) |
| `phoenix`, `ar`, `vesta`, `cover`, `optoutlist` | out | asignados a `xmlns` dentro de clases builder de pagos/soporte | `X/IIU` (`phoenix`, `ar`), `X/IIT` (`vesta`, `optoutlist`), `X/IIV` (`cover`) | literal `found`; el rol es `unknown` (contexto de pagos `inferred`) |

### 3.9 Llamadas

| Namespace | Dir / verbo | Atributos / hijos | Evidencia | Nivel |
|---|---|---|---|---|
| raíz `<call>` (sin namespace IQ) | out e in | hijos `offer`, `accept`, `reject`, `terminate`, `video`, `enc_rekey`, `lobby`, `link_join`, `link_query`, `link_create` | `OutgoingSignalingHandler`, `VoipStanzaChildNode(+$Builder)`, `ProtocolJniHelper` | `found`; direcciones de la tabla 2.26.20.8, rama de reintento de `terminate` releída en 2.27.2.2 |
| hijos de llamada solo nativos | in | `accept_ack`, `flow_control`, `offer_nack`, `relay_election`, `relay_latency`, `video_state_ack` son cadenas en `libwhatsapp.so` (`flow_control` también en `libwhatsappmerged.so`, `relay_latency` en `librust.so`), no en smali | cadenas nativas | `found` (solo presencia); manejadores `unknown` |

Ver `WA_CALL_SIGNALING.md` y `WA_XML_STANZAS.md` sección 5 para los árboles de stanzas.

### 3.10 Telemetría, consentimiento, divulgación

| Namespace | Dir / verbo | Atributos / hijos | Evidencia | Nivel |
|---|---|---|---|---|
| `w:stats` | out, `set` | `wam` (payload binario), `to` | `JniBridge` (`com/whatsapp/wamsys`), `libwhatsapp.so` aloja el lado nativo | `found`; alojamiento nativo `inferred`, ver `WA_WAM_ANALYTICS.md` |
| `tos` | out, `set` / `get` | CTWA: `smax_id` `130`, `ctwa_consumer_consent` (`version` `"1"`, `value`, `timestamp`); `trackable` (`id` `20240306`, `result`); obtención de aviso: `notice`, `disclosure_id(s)`, `stage` | `ConsumerCtwaDisclosureProtocolHelper`, `DisclosureResultSendJob`, `X/OCx`, `X/2HM`, `X/IIV` | `found`; `result` 105/160 `unknown` para 2.27.2.2 |

---

## 4. Presencia de namespaces por versión

Solo el conjunto con prefijo; los namespaces de palabra simple se reverificaron como presentes en todas las builds (`found`, solo nombres).

| Namespace | 2.26.20.8 | 2.26.37.6 a 2.26.41.6 | 2.26.49.6 | 2.27.2.2 consumer | 2.27.2.2 Business |
|---|---|---|---|---|---|
| 23 estables (`fb:graphql`, `fb:multiway`, `fb:thrift_iq`, `fb:update`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:account/dirty/push`, `w:account_defence`, `w:auth:backup:token`, `w:auth:key`, `w:b`, `w:biz`, `w:biz:catalog`, `w:comms`, `w:comms:chat`, `w:g2`, `w:interop`, `w:mex`, `w:pay`, `w:qr`, `w:stats`, `w:sync:app:state`) | listados en parte | presente | presente | presente | presente |
| `w:biz:directory`, `w:biz:msg_feedback`, `w:gp2`, `w:m`, `w:p`, `w:profile:picture` | no están en la tabla 2.26.20.8 | presente | presente | presente | presente |
| `w:biz:p2b_report` | no listado | presente | **ausente como literal** | ausente | ausente (`found`, 0 aciertos; no se excluye construcción dinámica) |
| `w:biz:merchant_info`, `w:web` | listado | ausente | ausente | ausente | ausente |
| `w:biz_utils` | — | solo Business (2.26.37.6 Business) | — | ausente | **presente** (`X/PCY`) |
| Total con prefijo | — | 30 | 29 | **29** | **30** |

Notas: "no está en la tabla 2.26.20.8" significa no listado, no añadido demostrado (`inferred`); la ausencia de literal no prueba eliminación (causa `unknown`).

---

## 5. Tokens de tipo de notificación entrantes (no `xmlns`)

`found`: tokens de cadena en el enum de despacho de notificaciones (`X/DbD`) y su padre (`X/DmW`, 2.27.2.2). Son valores `type=` de stanzas `<notification>` enviadas por el servidor; el mapeo de tipo a semántica es `inferred` a partir de los nombres.

| Token | Namespace / informe relacionado |
|---|---|
| `account_sync`, `server_sync`, `devices`, `link_code_companion_reg`, `companion_reg_refresh`, `registration` | `md`, `w:sync:app:state`; `WA_LINKED_DEVICE_PAIRING.md` |
| `authkey_rotation`, `encrypt`, `integrity`, `waffle`, `privacy_token`, `encrypted_backup`, `passkey_prologue`, `ent:first_party_otp`, `ent:silent_nonce` | `w:auth:key`, `encrypt`, `waffle`; `WA_ACCOUNT_SECURITY.md` |
| `w:gp2`, `newsletter`, `picture`, `status`, `scheduled_status`, `contacts`, `username`, `location`, `disappearing_mode`, `cover`, `psa`, `mediaretry`, `hosted`, `gdpr`, `mex`, `server`, `fb:update` | grupos, canales, perfil |
| `pay`, `payment_notification`, `payment_reminder`, `digital_commerce_subscription`, `business`, `biz_thread_data`, `biz_thread_data_bulk`, `caravan`, `crsc_continuation` | pagos, Business, Caravan |

El vocabulario de recibos visto en `X/Dnp` (`delivery`, `read`, `played`, `read-self`, `played-self`, `sender`, `inactive`, `psa`) se comparte con el despacho de `w:gp2` (`found`).

---

## 6. Formas de stanza por namespace (árboles 2.26.20.8, condensados)

Árboles completos: `WA_XML_STANZAS.md` sección 4. Condensados aquí para consulta; todo `found` (2.26.20.8) salvo que se etiquete.

| Namespace | Solicitud | Respuesta / seguimiento |
|---|---|---|
| `status` | `get` `<privacy/>`; `set` `<privacy><list type=…>` + `customlist` | `<privacy><list type="contacts"/>` (2.26.20.8) |
| `w:pay` | `get` `<upi action="upi-get-banks" version="2" provider-type=… >` | `<upi><banks/>` |
| `w:stats` | `set` `<wam>`(binario) | `result` |
| `encrypt` | `set` `registration`/`type`/`identity`/`list`/`skey`; `get` `<user jid reason="identity"><key/>` | `registration`/`identity`/`key`/`skey` por usuario |
| `tos` | `set` `smax_id=130` `ctwa_consumer_consent`; `set` `trackable` | `result` |
| `w:sync:app:state` | `set` parches de colección | `result`; disparado por `<ib><dirty type="account"/>` (`inferred`) |
| `md` | `set` registro / `remove-companion-device` / `key-index-list` | `result`; mensajes de compañero vía `<message type="peer">` |

Notas de nivel de evidencia para 2.27.2.2: constante de timeout de status `0x7d00` (32 s) `found`; flag de feature `3843` que controla el reintento no localizado (`unknown`); flag `24935` que controla `callEntryPoint` `found` (`0x6167` probado en `OutgoingSignalingHandler`); valores servidos de flags `unknown`.

---

## 7. Namespaces sin resolver

Literal presente (`found`), árbol de nodos no revertido aquí (`unknown`).

| Namespace | Visto en | Pista (todo `inferred`) |
|---|---|---|
| `urn:xmpp:ping` | `X/1nO`, `X/1o7` | keepalive XMPP; builder no localizado |
| `fb:multiway` | solo `X/1o7` | entrada del diccionario de tokens, sin builder encontrado |
| `w:p` | `X/DQd` | `DQd` es un builder de IQ multipropósito (newsletter, status, reports, lista de spam) |
| `w:comms` | `X/DQd`, `X/IIT` | comunicaciones |
| `w:biz:directory` | `X/1o7`; Business 2 aciertos | directorio de negocios |
| `w:biz_utils` | Business `X/PCY` | IQs de utilidad de Business; la clase contiene literales de pago (`br-*`), rol poco claro |
| `key_transparency` | `X/IIT` | consulta de transparencia de claves (ver `native-libs` `libtransparency.so`) |
| `phoenix`, `ar`, `vesta`, `cover`, `optoutlist` | `X/IIT`, `X/IIU`, `X/IIV` | adyacente a pagos/soporte |
| subooperaciones de `w:b` más allá de list get/delete | `X/0oX`, `X/3dt` | gestión de listas de difusión |
| `spam` | `X/DQd` tiene `spam_list`; un literal `xmlns` directo está en `X/BHh` (una tabla de cadenas grande) | no está claro si es un namespace IQ |
| `fb:thrift_iq` `set` bug-report (tag `105`, 2.26.20.8) | no encontrado en 2.27.2.2 | ruta MEX `RequestPeerLogsUploadForBugMutation` presente (`found`, `ReportBugProtocolHelper`) |

---

## 8. Notas / límites

- Solo análisis estático (lecturas de cadenas y lógica smali, una build por variante). No se capturó ni reprodujo ninguna stanza; dirección y verbo provienen de clases builder, no de observación en el cable.
- Los árboles de nodos de las secciones 3.3 (encrypt), 3.10, 6 y la tabla de llamadas son reconstrucciones de la fuente 2.26.20.8; solo los elementos etiquetados 2.27.2.2 se releyeron. Los conjuntos de valores de enum son mínimos, no catálogos completos.
- El conjunto de namespaces se basa en literales: las stanzas construidas por concatenación de cadenas o en código nativo (`libwhatsapp.so`, `libwhatsappmerged.so`, `librust.so`) no se capturan (`unknown`); los literales ausentes (`w:biz:merchant_info`, `w:web`, `w:biz:p2b_report`) no son prueba de eliminación.
- Los conteos de namespaces de palabra simple provienen de un escaneo de adyacencia (`xmlns` seguido de un literal en un máximo de 8 líneas) y el conjunto de clases por namespace es una muestra, no exhaustivo; los aciertos en `X/9r0`, `X/CWM`, `X/RS7`, `X/BHh`, `X/Jwb` se excluyeron como reutilización de cadenas no relacionada (`type`, `spam`, `qr`, `duration`, `http://www.w3.org/2000/xmlns/`).
- Los verbos de las filas 2.27.2.2 no mostradas como `get`/`set` no se leyeron; los roles en el texto de "uso" o "pista" son `inferred` a partir de los nombres de literales.
- La dirección de `w:gp2` y `w:interop` y el flujo `<ib><dirty>` son `inferred` (tablas de despacho, sin lectura de builder).
- Los ids de clase (`X/…`) son válidos solo para 2.27.2.2 y rotan en cada build; el id `C12140br` de la era 2.26.20.8 no se re-resolvió.
- No reverificado: valores servidos de feature flags (`3843`, `24935`), disposiciones de campos del payload de `<wam>`, `CallMessage`, `SyncActionMessage`, los valores de resultado 105/160 de `trackable`, árbol `upi-batch` de `w:pay`, uso en el cable de los enteros de colección SyncD (`regular`=1 … `critical_unblock_low`=5, enum `X/P92`), si los nombres de privacidad MEX (17 literales en `MexPrivacySettingsHandler`) son los valores exactos del cable.
- El vocabulario solo web (`w:growth`, `peer_participant_pn`, `web_client`) no tiene aciertos de literal en Android (`found`, solo ausencia; no se excluye construcción dinámica).
