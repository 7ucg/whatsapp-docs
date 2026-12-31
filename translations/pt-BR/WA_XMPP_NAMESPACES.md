<!-- src-sha1: b9d7780cd7566e4458594995bbf42ad900589312 -->
# WhatsApp Namespaces XMPP (Android) — Full RE Report
**Versão:** 2.27.2.2 (literais de namespace e classes builder reescaneados; as árvores de nós das seções mais antigas estão marcadas como 2.26.20.8) | **Data:** 2026-12-31
**Escopo:** todo `xmlns` / namespace de IQ que o cliente Android anexa a stanzas XMPP binários, agrupado por funcionalidade com direção, tipo de IQ, atributos e tier de evidência; namespaces com prefixo (`w:`/`urn:xmpp:`/`fb:`) e de palavra simples; tokens de tipo de notificação de entrada; deltas de versão 2.26.20.8 → 2.27.2.2; diferenças entre consumer e Business

---

## 1. Visão geral

O cliente Android fala XMPP binário (ver `WA_BINARY_NODE_ENCODING.md`, `WA_NOISE_TRANSPORT.md`). Todo IQ carrega `xmlns="<namespace>"` na raiz; o namespace seleciona o handler no servidor e o `type` (`get`/`set`/`result`/`error`) o verbo. Os namespaces são literais de string no smali (`const-string "xmlns"` seguido do valor) e no dicionário de tokens binários da 2.27.2.2 (`X/1o7`, found: contém `fb:thrift_iq`, `fb:multiway`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:dirty`, `w:*` como entradas de dicionário, isto é, tokens de wire).

| Métrica (2.27.2.2) | Valor | Tier |
|---|---|---|
| Literais de namespace com prefixo, consumer `com.whatsapp` | **29** | `found` |
| Literais de namespace com prefixo, Business `com.whatsapp.w4b` | **30** (adiciona `w:biz_utils`) | `found` |
| Namespaces de palavra simples atribuídos diretamente a `xmlns` (consumer, scan de adjacência, ruído excluído) | cerca de 21 (seção 3) | `found` |
| Namespaces com árvore de nós documentada (fonte 2.26.20.8) | 13 | `found` (2.26.20.8) |
| Namespaces vistos apenas como literal, árvore não revertida | ver seção 7 | `unknown` |

Nada aqui foi executado contra um servidor real: toda linha é `found` (literal / builder lido do smali), salvo marcação `inferred` ou `unknown`; nenhuma linha é `tested`.

### 1.1 Relatórios relacionados (referência cruzada, sem duplicação)

| Relatório | Cobre |
|---|---|
| `WA_XML_STANZAS.md` | Corpus Smax da Web, tabela de server-push, as árvores de nós da 2.26.20.8 (status, w:pay, w:stats, encrypt, tos, SyncD, md, call), narrativa de deltas de versão do conjunto de namespaces |
| `WA_USYNC.md` | consultas `usync` |
| `WA_GROUPS_AND_COMMUNITIES.md`, `WA_GROUP_HISTORY.md` | `w:g2`, `w:gp2` |
| `WA_INTEROP.md` | `w:interop` |
| `WA_APPSTATE_SYNC.md` | `w:sync:app:state` |
| `WA_LINKED_DEVICE_PAIRING.md` | `md`, `link_code_companion_reg` |
| `WA_PAYMENTS.md` | `w:pay`, namespaces simples adjacentes a pagamentos |
| `WA_WAM_ANALYTICS.md`, `WA_BAN_SYSTEM_DEEP_EN.md` | `w:stats`, `privatestats` |
| `WA_TCTOKEN_CSTOKEN.md` | IQ do token `privacy`, tctoken de `w:profile:picture` |
| `WA_ACCOUNT_SECURITY.md` | `urn:xmpp:whatsapp:account`, passkey, 2FA, `w:auth:*` |
| `WA_CLIENT_INTEGRITY.md` | `waffle` |
| `WA_MEDIA_UPLOAD.md` | `w:m` (media_conn) |
| `WA_BROADCAST_LISTS.md` | `w:b` |
| `WA_AB_PROPS.md` | `abt` |
| `WA_GRAPHQL_MEX_IDS.md` | operações `w:mex` |
| `WA_CALL_SIGNALING.md` | stanza `<call>` |

Os ids de classe ofuscados abaixo são da 2.27.2.2 e rotacionam a cada build; não os reutilize para outra versão.

---

## 2. Método e regras de evidência

| Item | Detalhe |
|---|---|
| Árvore de origem | consumer `WA-APK-BETA/2.27.2.2/apktool-base`, Business `2.27.2.2-business/apktool-base` (smali, todos os diretórios `smali*`) |
| Scan de prefixados | `const-string(/jumbo) vN, "w:|urn:xmpp:|fb:..."` em todos os diretórios; a classe de caracteres ampliada dá o mesmo conjunto |
| Scan de palavra simples | `const-string "xmlns"` seguido, em até 8 linhas, por um valor `const-string`; nomes de classe do resultado confirmados lendo os literais ao redor em mais de 20 builders (`found`) |
| Direção | out = a classe builder constrói um IQ e o envia; in = o namespace/tipo aparece em uma tabela de despacho de notificação/recibo; "both" só quando ambos existem |
| Verbo | `get`/`set` lido do literal ao lado de `type` no builder; literal ausente = `unknown` |
| Não coberto | namespaces montados por concatenação de strings e stanzas montados em código nativo (`libwhatsapp.so`, `libwhatsappmerged.so`) são invisíveis a um scan de literais (`unknown` por construção) |
| Ruído heurístico | scans de adjacência também atingem classes não relacionadas (`X/9r0`, `X/RS7`, `X/BHh`, `X/Jwb` carregam `type`/`spam`/`qr` como strings simples); esses acertos são excluídos abaixo |

---

## 3. Catálogo por funcionalidade

Colunas: Namespace | Direção e verbo | Atributos / filhos vistos no builder (`found`) | Evidência (classe da 2.27.2.2) | Tier. Os papéis na prosa de "Uso" são `inferred` a partir dos literais, salvo quando uma árvore da 2.26.20.8 é citada.

### 3.1 Transporte, keepalive, push, configuração

| Namespace | Dir / verbo | Atributos / filhos | Evidência | Tier |
|---|---|---|---|---|
| `urn:xmpp:ping` | apenas literal (dicionário de tokens e despacho de stanza) | — | `X/1nO`, `X/1o7` | `found` (literal); builder `unknown` |
| `urn:xmpp:whatsapp:push` | out, `set` (registro) e `get` (config) | `config`, `version`, `platform` (`gcm`, `fbns`, `apple`, `apple_dev`, `apple_inhouse`, `smbi`, `smbi_dev`, `worki*`, `web`, `wns`, `sms`, `voice`), `pkey`, `num_acc`, `voip_payload_type`, `app_mute`, `adm`, `settings` | `X/E2r` (set), `X/1od` (get), `X/Jyh` | `found`; semântica `inferred` (registro de push-token) |
| `urn:xmpp:whatsapp:dirty` | in (dirty-bit) / out (clean) | `ib` > `dirty` (`type`, `t`); `clean` | `X/0zM`, `X/1o7` | `found` (literal); fluxo `<ib><dirty type="account"/>` `inferred` (2.26.20.8) |
| `fb:update` | in (token de tipo de notificação) | — | `X/DbD`, `X/DmW` | `found` |
| `w:m` | out, `get` | `media_conn` > `auth_token`, `auth_ttl`, `conn_ttl`, `hosts`, `hostname`, `ip4`, `ip6`, `class`, `fallback_*`, `download_buckets`, `max_buckets`, `max_autodownload_retry`, `max_manual_retry`, `is_new`, `force_ip` | `X/0c9` (RouteSelector) | `found`; ver `WA_MEDIA_UPLOAD.md` |
| `abt` | out, `get` | `props`, `protocol`, `hash`, `refresh_id`, `ab_props:sys:config_hash` | `X/NZx` (refresh de AB props); `X/CdJ` (AB props de grupo, `hash`) | `found`; ver `WA_AB_PROPS.md` |
| `w:mex` | out, `get` | `query` (`query_id`) | `X/0T2` | `found`; GraphQL sobre IQ, operações em `WA_GRAPHQL_MEX_IDS.md` |
| `fb:graphql` | out, `get` | `smax_id`, `version`, `algorithm` `rsa2048`, `encryption_metadata` (`nonce`, `auth_tag`, `encrypted_key`, `encrypted_data`, `auth_metadata`), `timestamp` | `X/FhF`, `X/FhG` (+ constantes `X/FhI`, `X/FhJ`) | `found`; papel do payload `inferred` |
| `fb:multiway` | apenas literal | — | `X/1o7` (dicionário de tokens) | `found` (literal); uso `unknown` |
| `fb:thrift_iq` | out, `get` (3 builders, nenhum `set` encontrado) | `smax_id` `4` + `account_number`/`code`/`expected_source_url` (contexto CTWA, `X/RIv`); `smax_id` `91` (`X/Gx7`); `verify_link` (`DeepLinkActivity`) | consumer; o Business tem mais acertos de literal (16 contra 4) | `found`; a tag `105` do `set` de bug-report da 2.26.20.8 é `unknown` aqui |

### 3.2 Conta, autenticação, segurança

| Namespace | Dir / verbo | Atributos / filhos | Evidência | Tier |
|---|---|---|---|---|
| `urn:xmpp:whatsapp:account` | out, `get` e `set` | 2FA: `2fa` > `code`, `email`; GDPR: `gdpr` `action="request"` `report_type`; chave de cifra do backup criptografado: `crypto`, `version`, `password`, `google`, `action` `create`/`get`; literais de gerenciamento de conta | `X/1Nr` (set 2FA), `X/1Nt` (get 2FA), `Gsi` (requisição de relatório GDPR), `BackupSendMethods`, `X/0zM`; 11 classes no total | `found`; ver `WA_ACCOUNT_SECURITY.md` |
| `w:account_defence` | out, `set` | `smax_id`, `approve` (`true`), `device_logout`, `code`, `id` | `X/JgO` | `found`; papel de "defesa contra account takeover" `inferred` |
| `w:auth:key` | out, `set` | `key`, `keystore`; contadores do cliente `remaining_auth_key_rotation_attempts`, `last_succeeded_/last_failed_auth_key_rotation_attempt` | `X/1TK` | `found`; pareado com o tipo de notificação `authkey_rotation` (`inferred`) |
| `w:auth:backup:token` | out, `set` | `token`, `to`=`s.whatsapp.net`; armazenamento do token `blockstore`, `com.google`, `foa` | `X/JNS` (`BackupTokenProtocolHelper`) | `found`; papel `inferred` |
| `passkey` | out, `get`/`set` (também MEX) | `credential`, `credential_create`, `credential_ids`, `key_attestation`, `passkey_create_challenge`; MEX `PasskeyDeleteMutation`, `PasskeyListExistResponseQuery` | `PasskeyServerApiImpl` | `found`; ver `WA_ACCOUNT_SECURITY.md` |
| `waffle` | out, `get` | `smax_id`, `only_if_suspended`, `timestamp` | `X/EfG`, `X/GyX`; outros acertos `X/IIT`, `X/IIV` | `found`; papel de integridade `inferred`, ver `WA_CLIENT_INTEGRITY.md` |
| `privatestats` | out, `get` | token ACS: `sign_credential`, `blinded_credential`, `signed_credential`, `dleq_proof`, `acs_public_key`, `config_id`, `project_name`, `version`; também em `JniBridge` | `X/2H3` (ACSSender/ACSToken), `JniBridge` | literais `found`; esquema de assinatura cega `inferred`, ver `WA_BAN_SYSTEM_DEEP_EN.md` |
| `privacy` | out, `set` / `get` | job de token: `generate-tc-token`, `tokens`, `token`, `trusted_contact`, `jid`; job de lista: `contact_allowlist`, `contact_blacklist`, `dhash`, `org`, `orgs_list`, `add`, `remove`, `value` | `GeneratePrivacyTokenJob`, `X/C1L` | `found`; ver `WA_TCTOKEN_CSTOKEN.md` |
| `blocklist` | out, `get`/`set` | `blocking`, `blocking_status`, `dhash`, `item`, `jid`, `action` `add`/`remove` (dhash da block-list v2) | `X/1xX` (também contém `w:comms:chat`, `w:biz`) | `found`; papéis por atributo `inferred` |
| `w:comms:chat` | out, `get`/`set` | alternância do status de bloqueio de chat (`getChatBlockingStatus`, `updateChatBlockingStatus`, nota da 2.26.20.8) | `X/1xX` | literal `found`; árvore `unknown` |
| `w:comms` | out | literal em dois builders | `X/DQd`, `X/IIT` | literal `found`; árvore `unknown` |
| `w:qr` | out, `get` (QR de contato) e `set` (`revoke`) | `action`, `code`, `contact`, `qr`, `revoke` | `X/JgP` (`sendGetContactQrCode`) | `found` |

### 3.3 Chaves de criptografia

| Namespace | Dir / verbo | Atributos / filhos | Evidência | Tier |
|---|---|---|---|---|
| `encrypt` | out, `set` (upload de pre-keys) e `get` (busca para dispositivo); também em tokens de tipo de notificação | `registration`, `type`, `identity`, `list`/`key` (`id`, `value`), `skey` (`id`, `value`, `signature`), `user` `jid` `reason="identity"`; pre-keys PQ (`fetchPqPrekey`, "a PQ session upgrade must fetch PQ prekeys") | 6 builders (`X/0c1`, `X/0zM`, `X/EF4`, `X/EJl`, `X/Euv`, ...) | `found` (árvores: 2.26.20.8; literais PQ 2.27.2.2) |
| `key_transparency` | out, `get` | literal ao lado de `xmlns` em `X/IIT` | `X/IIT` | literal `found`; árvore `unknown` |

### 3.4 Multi-dispositivo, pareamento de companion, app state

| Namespace | Dir / verbo | Atributos / filhos | Evidência | Tier |
|---|---|---|---|---|
| `md` | out, `set` | `link_code_companion_reg` (`stage`, `link_code_pairing_nonce`, `link_code_pairing_wrapped_companion_ephemeral_pub`, `companion_server_auth_key_pub`), `remove-companion-device` (`jid`, `reason`, `all`), atualização de `key-index-list` (`ts`, índice de chave adv) | `X/0d8`, `X/JgR`, `X/14u`, `X/17f`; 9 classes no total | `found`; ver `WA_LINKED_DEVICE_PAIRING.md` |
| `w:sync:app:state` | out, `set` | `sync` > `collection` (`name`, `version`, `return_snapshot`), `patch`, `data_namespace` | `X/QYk`, `X/DQd` | `found`; ver `WA_APPSTATE_SYNC.md` |

### 3.5 Contatos, perfil, presença

| Namespace | Dir / verbo | Atributos / filhos | Evidência | Tier |
|---|---|---|---|---|
| `usync` | out, `get` | `device`, `device-list`, `device_hash`, `contact`, `business`, `devices`, `backoff`, códigos de erro `401`/`403`/`404` | `X/0on` e mais 4 | `found`; ver `WA_USYNC.md` |
| `w:profile:picture` | out, `get` e `set` | get: `target`, `query`, `picture`, `preview`, `tctoken`, `common_gid`, `direct_path`; set: `encryption_metadata`, `reupload`, `fbid` | `X/ApE` (get), `X/HLt` (set), `X/0bn` | `found` |
| `disappearing_mode` | out, `get` | apenas `to` | `X/Bpj` | `found`; também um token de tipo de notificação |
| `location` | out, subscribe do tipo `set` | `subscribe`, `participants`, `target`, `jid`, `message_id` (assinatura de localização ao vivo) | `X/RRy` (`LocationSubscriptionSendMethods`) | `found`; também token de notificação `location` |
| `status` | out, `get`/`set` | `privacy` > `list` (`type` `contacts`/`whitelist`/`blacklist`), `customlist` (`id`, `listname`, `emoji`, `selected`, `deleted`), `user` `jid` | `GetStatusPrivacyJob`, `SendStatusPrivacyListJob` | `found`; árvore 2.26.20.8, campos do builder relidos na 2.27.2.2; timeout de 32000 ms (`found`) |
| `newsletter` | out | três builders; `live_updates`, `message_updates`, `status_updates`, `messages`, `my_addons`, `question_responses`, `reports` (filhos) | `X/DQd` | `found`; ver `WA_CHANNELS_NEWSLETTERS.md` |
| `w:b` | out, `get`/`set` | `lists`, `list`, `delete` (listas de transmissão), `badge`, `route` | `X/0oX`, `X/3dt`, `X/DQd` | `found`; ver `WA_BROADCAST_LISTS.md` |
| `w:p` | out, `get` | apenas literal em `X/DQd` | `X/DQd` | literal `found`; papel `unknown` |

### 3.6 Grupos, comunidades, interop

| Namespace | Dir / verbo | Atributos / filhos | Evidência | Tier |
|---|---|---|---|---|
| `w:g2` | out, `get`/`set` | `create`, `add`, `leave`, `accept`, `invite`, `invite_code`, `participant`, `description`, `mode`, `add_request`, `include_membership_form`, `linked_groups`, `sub_group_suggestions_action`, `group_join`, `membership_approval_mode`, `member_add_mode`; 22 classes | `X/0bn` (`GroupXmppMethods`), `X/0cA`, `II9`, `DeactivateCommunityIQProtocolHelper` | `found`; ver `WA_GROUPS_AND_COMMUNITIES.md` |
| `w:gp2` | in (vocabulário de notificação / recibo de grupo) | lista de participantes: `participant`, `participant_pn`, `participant_username`, `lid`, `join_time`, `group_history_sent`, `parent_group_jid`, `participant_label` | `X/JRX`, `X/Dnp` (tipos de recibo `delivery`, `read`, `played`, `read-self`, `played-self`, `inactive`, `psa`), `X/Dac`, `X/DmW` | `found`; direção in = `inferred` (nenhuma atribuição de `xmlns` em um builder) |
| `w:interop` | out | informações de grupo interop (`sendGetInteropGroupInfo`) | `X/IIT`, `X/IIU` | `found`; ver `WA_INTEROP.md` |

### 3.7 Business

| Namespace | Dir / verbo | Atributos / filhos | Evidência | Tier |
|---|---|---|---|---|
| `w:biz` | out, `get` | `business_profile` > `profile` (`jid`, `tag`); `verified_name` `fetch_cert`; config de motivo de bloqueio | `X/JgQ` (perfil), `X/EOm` (cert VName), `X/1xX`, `X/IIT`, `X/IIU` | `found` |
| `w:biz:catalog` | out, `get` | `biz_jid`, `signed_user_info` | `X/LeB` | `found`; papel `inferred` |
| `w:biz:msg_feedback` | out, `set` | `action` `set_preference`/`unset_preference`; `feedback` `interested`/`not_interested`/`no_preference`; `jid`; `user_feedback` | `X/FEv` | `found` |
| `w:biz:directory` | apenas literal | — | `X/1o7` (Business: 2 acertos) | literal `found`; uso `unknown` |
| `w:biz_utils` | apenas Business | — | Business `X/PCY` | literal `found`; uso `unknown` |

### 3.8 Pagamentos (namespaces simples adjacentes `inferred` por estarem em builders de pagamento)

| Namespace | Dir / verbo | Atributos / filhos | Evidência | Tier |
|---|---|---|---|---|
| `w:pay` | out, `get` e `set` | `upi` `action` `upi-get-banks` / `upi-batch` (`version` `2`, `provider-type`, `popular-banks`, `account-type` `CREDIT`/`CREDIT_LINE`/`CURRENT`/`DEFAULT`, `include-banks`), `upi-log-p2m-event` (`reference_id`, `payment_config_id`, `receiver`), ações do Brasil `br-get-merchant-config`, `br-get-p2m-checkout-session`, `br-save-cpf`, `get-pix-info`, `complete-pix-transaction` | `IndiaUpiBankPickerActivity`, `X/IPS` (`upi-batch`), `X/IPM`, `X/IIU`, `X/Hrs`; 8 classes | `found`; `upi-batch` também está na 2.25.20.83 (não é novo) |
| `phoenix`, `ar`, `vesta`, `cover`, `optoutlist` | out | atribuídos a `xmlns` dentro de classes builder de pagamento/suporte | `X/IIU` (`phoenix`, `ar`), `X/IIT` (`vesta`, `optoutlist`), `X/IIV` (`cover`) | literal `found`; o papel é `unknown` (contexto de pagamentos `inferred`) |

### 3.9 Chamadas

| Namespace | Dir / verbo | Atributos / filhos | Evidência | Tier |
|---|---|---|---|---|
| raiz `<call>` (sem namespace de IQ) | out e in | filhos `offer`, `accept`, `reject`, `terminate`, `video`, `enc_rekey`, `lobby`, `link_join`, `link_query`, `link_create` | `OutgoingSignalingHandler`, `VoipStanzaChildNode(+$Builder)`, `ProtocolJniHelper` | `found`; direções da tabela da 2.26.20.8, ramo de retry de `terminate` relido na 2.27.2.2 |
| filhos de chamada somente nativos | in | `accept_ack`, `flow_control`, `offer_nack`, `relay_election`, `relay_latency`, `video_state_ack` são strings em `libwhatsapp.so` (`flow_control` também em `libwhatsappmerged.so`, `relay_latency` em `librust.so`), não no smali | strings nativas | `found` (apenas presença); handlers `unknown` |

Ver `WA_CALL_SIGNALING.md` e `WA_XML_STANZAS.md` seção 5 para as árvores de stanza.

### 3.10 Telemetria, consentimento, divulgação

| Namespace | Dir / verbo | Atributos / filhos | Evidência | Tier |
|---|---|---|---|---|
| `w:stats` | out, `set` | `wam` (payload binário), `to` | `JniBridge` (`com/whatsapp/wamsys`), `libwhatsapp.so` hospeda o lado nativo | `found`; hospedagem nativa `inferred`, ver `WA_WAM_ANALYTICS.md` |
| `tos` | out, `set` / `get` | CTWA: `smax_id` `130`, `ctwa_consumer_consent` (`version` `"1"`, `value`, `timestamp`); `trackable` (`id` `20240306`, `result`); busca de aviso: `notice`, `disclosure_id(s)`, `stage` | `ConsumerCtwaDisclosureProtocolHelper`, `DisclosureResultSendJob`, `X/OCx`, `X/2HM`, `X/IIV` | `found`; `result` 105/160 `unknown` para a 2.27.2.2 |

---

## 4. Presença de namespaces por versão

Apenas o conjunto com prefixo; os namespaces de palavra simples foram reverificados como presentes em todos os builds (`found`, apenas nomes).

| Namespace | 2.26.20.8 | 2.26.37.6 a 2.26.41.6 | 2.26.49.6 | 2.27.2.2 consumer | 2.27.2.2 Business |
|---|---|---|---|---|---|
| 23 estáveis (`fb:graphql`, `fb:multiway`, `fb:thrift_iq`, `fb:update`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:account/dirty/push`, `w:account_defence`, `w:auth:backup:token`, `w:auth:key`, `w:b`, `w:biz`, `w:biz:catalog`, `w:comms`, `w:comms:chat`, `w:g2`, `w:interop`, `w:mex`, `w:pay`, `w:qr`, `w:stats`, `w:sync:app:state`) | listados em parte | presente | presente | presente | presente |
| `w:biz:directory`, `w:biz:msg_feedback`, `w:gp2`, `w:m`, `w:p`, `w:profile:picture` | fora da tabela da 2.26.20.8 | presente | presente | presente | presente |
| `w:biz:p2b_report` | não listado | presente | **ausente como literal** | ausente | ausente (`found`, 0 acertos; build dinâmico não excluído) |
| `w:biz:merchant_info`, `w:web` | listado | ausente | ausente | ausente | ausente |
| `w:biz_utils` | — | apenas Business (2.26.37.6 Business) | — | ausente | **presente** (`X/PCY`) |
| Total com prefixo | — | 30 | 29 | **29** | **30** |

Notas: "fora da tabela da 2.26.20.8" significa não listado, não adição comprovada (`inferred`); a ausência de literal não prova remoção (causa `unknown`).

---

## 5. Tokens de tipo de notificação de entrada (não `xmlns`)

`found`: tokens de string no enum de despacho de notificações (`X/DbD`) e em seu pai (`X/DmW`, 2.27.2.2). São valores de `type=` de stanzas `<notification>` enviados pelo servidor; o mapeamento de tipo para semântica é `inferred` a partir dos nomes.

| Token | Namespace / relatório relacionado |
|---|---|
| `account_sync`, `server_sync`, `devices`, `link_code_companion_reg`, `companion_reg_refresh`, `registration` | `md`, `w:sync:app:state`; `WA_LINKED_DEVICE_PAIRING.md` |
| `authkey_rotation`, `encrypt`, `integrity`, `waffle`, `privacy_token`, `encrypted_backup`, `passkey_prologue`, `ent:first_party_otp`, `ent:silent_nonce` | `w:auth:key`, `encrypt`, `waffle`; `WA_ACCOUNT_SECURITY.md` |
| `w:gp2`, `newsletter`, `picture`, `status`, `scheduled_status`, `contacts`, `username`, `location`, `disappearing_mode`, `cover`, `psa`, `mediaretry`, `hosted`, `gdpr`, `mex`, `server`, `fb:update` | grupos, canais, perfil |
| `pay`, `payment_notification`, `payment_reminder`, `digital_commerce_subscription`, `business`, `biz_thread_data`, `biz_thread_data_bulk`, `caravan`, `crsc_continuation` | pagamentos, Business, Caravan |

O vocabulário de recibos visto em `X/Dnp` (`delivery`, `read`, `played`, `read-self`, `played-self`, `sender`, `inactive`, `psa`) é compartilhado com o despacho de `w:gp2` (`found`).

---

## 6. Formatos de stanza por namespace (árvores da 2.26.20.8, condensadas)

Árvores completas: `WA_XML_STANZAS.md` seção 4. Condensadas aqui para consulta; tudo `found` (2.26.20.8), salvo marcação.

| Namespace | Requisição | Resposta / seguimento |
|---|---|---|
| `status` | `get` `<privacy/>`; `set` `<privacy><list type=…>` + `customlist` | `<privacy><list type="contacts"/>` (2.26.20.8) |
| `w:pay` | `get` `<upi action="upi-get-banks" version="2" provider-type=… >` | `<upi><banks/>` |
| `w:stats` | `set` `<wam>`(binário) | `result` |
| `encrypt` | `set` `registration`/`type`/`identity`/`list`/`skey`; `get` `<user jid reason="identity"><key/>` | `registration`/`identity`/`key`/`skey` por usuário |
| `tos` | `set` `smax_id=130` `ctwa_consumer_consent`; `set` `trackable` | `result` |
| `w:sync:app:state` | `set` patches de coleção | `result`; disparado por `<ib><dirty type="account"/>` (`inferred`) |
| `md` | `set` registro / `remove-companion-device` / `key-index-list` | `result`; mensagens do companion via `<message type="peer">` |

Notas de tier de evidência para a 2.27.2.2: constante de timeout do status `0x7d00` (32 s) `found`; feature flag `3843` que controla o retry não localizada (`unknown`); flag `24935` que controla `callEntryPoint` `found` (`0x6167` testado em `OutgoingSignalingHandler`); valores servidos das flags `unknown`.

---

## 7. Namespaces não resolvidos

Literal presente (`found`), árvore de nós não revertida aqui (`unknown`).

| Namespace | Visto em | Indício (tudo `inferred`) |
|---|---|---|
| `urn:xmpp:ping` | `X/1nO`, `X/1o7` | keepalive XMPP; builder não localizado |
| `fb:multiway` | apenas `X/1o7` | entrada do dicionário de tokens, nenhum builder encontrado |
| `w:p` | `X/DQd` | `DQd` é um builder de IQ multiuso (newsletter, status, reports, lista de spam) |
| `w:comms` | `X/DQd`, `X/IIT` | comunicações |
| `w:biz:directory` | `X/1o7`; Business 2 acertos | diretório de negócios |
| `w:biz_utils` | Business `X/PCY` | IQs utilitários do Business; a classe contém literais de pagamento (`br-*`), papel pouco claro |
| `key_transparency` | `X/IIT` | consulta de key-transparency (ver `native-libs` `libtransparency.so`) |
| `phoenix`, `ar`, `vesta`, `cover`, `optoutlist` | `X/IIT`, `X/IIU`, `X/IIV` | adjacentes a pagamento/suporte |
| sub-operações de `w:b` além de list get/delete | `X/0oX`, `X/3dt` | gerenciamento de listas de transmissão |
| `spam` | `X/DQd` tem `spam_list`; um literal direto de `xmlns` está em `X/BHh` (uma grande tabela de strings) | não está claro se é um namespace de IQ |
| `fb:thrift_iq` `set` de bug-report (tag `105`, 2.26.20.8) | não encontrado na 2.27.2.2 | caminho MEX `RequestPeerLogsUploadForBugMutation` presente (`found`, `ReportBugProtocolHelper`) |

---

## 8. Notas / limites

- Apenas análise estática (leituras de strings e lógica do smali, um build por variante). Nenhum stanza foi capturado ou reproduzido; direção e verbo vêm das classes builder, não de observação no wire.
- As árvores de nós das seções 3.3 (encrypt), 3.10, 6 e a tabela de chamadas são reconstruções de fonte da 2.26.20.8; apenas os itens marcados 2.27.2.2 foram relidos. Os conjuntos de valores de enum são pisos, não catálogos completos.
- O conjunto de namespaces é baseado em literais: stanzas montados por concatenação de strings ou em código nativo (`libwhatsapp.so`, `libwhatsappmerged.so`, `librust.so`) não são capturados (`unknown`); literais ausentes (`w:biz:merchant_info`, `w:web`, `w:biz:p2b_report`) não são prova de remoção.
- As contagens de namespaces de palavra simples vêm de um scan de adjacência (`xmlns` seguido de um literal em até 8 linhas) e o conjunto de classes por namespace é uma amostra, não exaustivo; os acertos em `X/9r0`, `X/CWM`, `X/RS7`, `X/BHh`, `X/Jwb` foram excluídos como reuso de string não relacionado (`type`, `spam`, `qr`, `duration`, `http://www.w3.org/2000/xmlns/`).
- Os verbos das linhas da 2.27.2.2 não mostrados como `get`/`set` não foram lidos; os papéis em textos de "uso" ou "indício" são `inferred` a partir dos nomes dos literais.
- A direção de `w:gp2` e `w:interop` e o fluxo `<ib><dirty>` são `inferred` (tabelas de despacho, nenhum builder lido).
- Os ids de classe (`X/…`) valem apenas para a 2.27.2.2 e rotacionam a cada build; o id `C12140br` da era 2.26.20.8 não foi re-resolvido.
- Não reverificado: valores servidos das feature flags (`3843`, `24935`), layouts de campos do payload de `<wam>`, `CallMessage`, `SyncActionMessage`, os valores de resultado 105/160 de `trackable`, a árvore `upi-batch` de `w:pay`, o uso no wire dos inteiros de coleção SyncD (`regular`=1 … `critical_unblock_low`=5, enum `X/P92`), se os nomes de privacy MEX (17 literais em `MexPrivacySettingsHandler`) são os valores exatos do wire.
- O vocabulário exclusivo da Web (`w:growth`, `peer_participant_pn`, `web_client`) não tem acertos de literal no Android (`found`, apenas ausência; build dinâmico não excluído).
