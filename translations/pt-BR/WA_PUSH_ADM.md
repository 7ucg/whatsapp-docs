<!-- src-sha1: 908eea6f9cbfcd70ce434d99159de9a0529e402a -->
# WhatsApp Notificações Push e Amazon Device Messaging — Full RE Report
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
**Escopo:** canais de entrega push no Android (FCM/GCM, preload Meta FBNS, o caminho removido do Amazon Device Messaging), registro e armazenamento de tokens, os IQs de configuração `urn:xmpp:whatsapp:push`, a chave de criptografia do payload push, parsing de push recebido (tipos `nt`), OTP de registro entregue por push, tratamento de push de logout e o que mudou na 2.27.2.2

---

## 1. Visão geral

O WhatsApp Android recebe pushes de despertar e de conteúdo por até três canais de provedor. O socket chatd persistente (ver `WA_NOISE_TRANSPORT.md`) transporta todos os stanzas reais; o push é o caminho fora de banda que acorda um cliente parado, entrega uma dica curta (opcionalmente criptografada) ou carrega um OTP de registro.

| Canal | Provedor | Ponto de entrada no cliente (2.27.2.2) | Presente na 2.27.2.2 | Nível |
|-------|----------|----------------------------------------|----------------------|-------|
| FCM (rótulo de log `GCM`) | Google Firebase Cloud Messaging | `com.whatsapp.infra.push.GcmListenerService extends FirebaseMessagingService`, `RegistrationIntentService`, `FirebaseInstanceIdReceiver` | sim, consumer e Business | `found` |
| FBNS (rótulo de log `FBNS`) | Meta Facebook Notification Service, via um app de sistema Meta pré-instalado | `com.whatsapp.infra.push.WAFbnsPreloadReceiver` (`com.facebook.rti.fbns.intent.RECEIVE`), gerenciador de token `X/20c` | sim, consumer e Business; apenas o lado do cliente, o serviço FBNS em si não está no APK | `found` |
| ADM (Amazon Device Messaging) | Amazon | nenhum | **não**: sem classes do SDK, sem receiver, sem permissão, sem `assets/api_key.txt`; a string `adm` sobrevive apenas como valor de enum de plataforma da configuração push (seção 4.3) | `found` (ausência) |
| Push de fabricantes HMS / Xiaomi / OPPO / vivo | diversos | nenhum | nenhum caminho de pacote de SDK em qualquer diretório smali; as únicas entradas `huawei` no manifest são permissões de badge do launcher (seção 2.3) | `found` (ausência) |

O push é usado para quatro tarefas (todas `found`, salvo indicação):

| Tarefa | Mecanismo | Seção |
|--------|-----------|-------|
| Despertar para mensagens / chamadas | mensagem de dados FCM, `nt` = `message`, `group_message`, `voip_call_offer_1on1`, `voip_call_offer_group`, `call_terminate` | 6 |
| OTP de registro | mensagem de dados FCM silenciosa com `registration_code`, devolvida como `push_code` | 8 |
| Desbloqueio (IPs de fallback, config, lista de proxy) | `nt` = `unblocking` | 6.3, `WA_CENSORSHIP_CIRCUMVENTION.md` seção 5.3 |
| Limpeza de logout / remoção de conta | `LogoutPushManager` desabilitar/reabilitar, config push `<clear>` | 9 |

Referências cruzadas em vez de duplicação: os campos do payload de desbloqueio estão em `WA_CENSORSHIP_CIRCUMVENTION.md` (escrito contra a 2.26.41.6, transportes listados ali como `ADM`, `GCM`, `FBNS`; a seção 7 corrige isso para a 2.27.2.2); o fluxo de registro `/v2/*` e a posição do `push_token` estão em `WA_ACCOUNT_SECURITY.md`; a superfície de exportação do manifest (incluindo a remoção do receiver ADM) está em `WA_ACCOUNT_LESS_SURFACE.md`; os namespaces de stanza em `WA_XML_STANZAS.md` (`urn:xmpp:whatsapp:push`, "Push-notification tokens").

Base de evidências: evidências do research archive para a 2.26.36.1 (loop de push de registro, referência cruzada com Cobalt), 2.26.38.10/2.26.41.6 (chave ADM), 2.26.49.6 e 2.27.2.2 (ausência do ADM). Tudo marcado como `2.27.2.2 check` foi relido diretamente nas árvores apktool da 2.27.2.2 (consumer e Business) para este relatório. Toda a análise é estática.

---

## 2. Superfície do manifest (2.27.2.2)

### 2.1 Componentes push

| Componente | Tipo | Exportado | Gate | Notas |
|------------|------|-----------|------|-------|
| `com.whatsapp.infra.push.GcmListenerService` | service | não | intent `com.google.firebase.MESSAGING_EVENT` | destino das mensagens FCM; estende `FirebaseMessagingService` (smali_classes8) |
| `com.google.firebase.messaging.FirebaseMessagingService` | service | não, `directBootAware` | `MESSAGING_EVENT` | entrada padrão da biblioteca, também declarada |
| `com.whatsapp.infra.push.RegistrationIntentService` | service | não | `BIND_JOB_SERVICE` | job de busca de token / reenvio de config (smali_classes2) |
| `com.google.firebase.iid.FirebaseInstanceIdReceiver` | receiver | sim | `com.google.android.c2dm.permission.SEND` | `com.google.android.c2dm.intent.RECEIVE`, meta `FINISHED_AFTER_HANDLED` = true |
| `com.whatsapp.infra.push.WAFbnsPreloadReceiver` | receiver | sim | nenhum; categoria `com.whatsapp` | ação `com.facebook.rti.fbns.intent.RECEIVE` |
| `com.google.firebase.components.ComponentDiscoveryService` | service | não | nenhum | registrars: FirebaseMessaging(+Ktx), FirebaseInstallations(+Ktx), datatransport |
| `com.google.firebase.provider.FirebaseInitProvider` | provider | não | nenhum | authority `com.whatsapp.firebaseinitprovider` (Business: `com.whatsapp.w4b.firebaseinitprovider`) |

Todos `found`, `2.27.2.2 check`. O Business `com.whatsapp.w4b` carrega o mesmo conjunto (mesmos nomes de classe, mesmo projeto FCM, seção 3.1).

### 2.2 Permissões

| Permissão | Uso | Presente |
|-----------|-----|----------|
| `com.google.android.c2dm.permission.RECEIVE` | recebimento FCM (permissão c2dm legada, ainda solicitada) | consumer, Business |
| `android.permission.POST_NOTIFICATIONS` | permissão de runtime de notificação do Android 13+ | consumer, Business |
| `android.permission.WAKE_LOCK` | wakelock de processamento de push | consumer |
| `android.permission.FOREGROUND_SERVICE*` | serviços em primeiro plano tipados | consumer |
| `com.amazon.device.messaging.permission.RECEIVE` | recebimento ADM | **ausente** |
| `com.whatsapp.permission.RECEIVE_ADM_MESSAGE` (`PKG.permission.RECEIVE_ADM_MESSAGE`) | permissão customizada do ADM | **ausente** (não é mais declarada, ver `WA_ACCOUNT_LESS_SURFACE.md`) |
| `PKG.permission.C2D_MESSAGE` | permissão customizada antiga do GCM | não presente |

### 2.3 Verificações de ausência (2.27.2.2 check, `found`)

| Verificação | Resultado |
|-------------|-----------|
| `assets/api_key.txt` (JWT do Amazon ADM) | ausente, consumer e Business (sem `api_key*` em `assets/`) |
| grep no smali por `com/amazon/device/messaging`, `ADMMessageReceiver`, `RECEIVE_ADM` | 0 ocorrências, todos os diretórios e manifest |
| grep no smali por `com/huawei/hms`, `com/xiaomi/mipush`, `com/heytap/msp`, `com/vivo/push` | 0 ocorrências |
| `huawei` no manifest | 3 entradas, todas `com.huawei.android.launcher.permission.{READ_SETTINGS,WRITE_SETTINGS,CHANGE_BADGE}` (badge do ícone no launcher, não push) |
| strings Amazon restantes | allowlist de instaladores `com.amazon.venezia` (`X/JQo`, rotacionada a partir de `X/J1l` na 2.26.49.6) e entrada `<queries>` `in.amazon.mShop.android.shopping` (consumer linha 96, Business linha 100); nenhuma relacionada a push |

---

## 3. Caminho de registro FCM

### 3.1 Identidade Firebase (`found`, 2.27.2.2 check)

| Valor | Recurso (`res/values/strings.xml`) | Notas |
|-------|------------------------------------|-------|
| GCM sender id / número do projeto `293955441834` | `gcm_defaultSenderId` | mesmo valor no consumer e no Business |
| Firebase app id `1:293955441834:android:7373a2d0bdfa3228` | `google_app_id` | mesmo valor no consumer e no Business |
| Firebase project id `whatsapp-messenger` | `project_id` | |
| Firebase API key | `google_api_key`, `google_crash_reporting_api_key` | valor não reproduzido aqui (chave embutida, apenas por endereço) |
| `firebase_analytics_collection_deactivated` = true | `<meta-data>` do manifest | coleta do Firebase Analytics desligada |

O mesmo número de projeto é o número de projeto cloud do Play Integrity (evidência do research archive 2.26.36.1, `setCloudProjectNumber`); ver `WA_CLIENT_INTEGRITY.md`. Ambos os builds trazem o mesmo Firebase app id, então o cliente Business registra seu token sob o app Firebase do consumer (`found` nos recursos; efeito no roteamento do servidor `unknown`).

### 3.2 Ciclo de vida do token (2.27.2.2 check, `found` salvo indicação)

| Etapa | Classe (2.27.2.2) | Comportamento |
|-------|-------------------|---------------|
| Gatilho | `RegistrationIntentService` (base `X/1zU`, corpo do trabalho `X/1zT`) | job service; registra `RegistrationIntentService/onHandleWork/finished`; ação de intent desconhecida registra `GCM: registration intent action was unknown` |
| Init do Firebase | `X/1zT` | `GCM: Init firebase success:` |
| Busca do token | `X/1zT` `blockThreadAndGetToken` | bloqueia uma thread worker na task do Firebase; tag de watchdog `gcm-get-token-stuck` (constante de timeout `0x1e` = 30, unidade não resolvida) |
| Resultado do token | `X/OHd` | lê `registrationId` do intent de resultado; registra `GCM: token retrieved successfully`, `GCM: successful token fetch returned null`, `RegistrationIntentService/token updated` |
| Persistência | `X/OHd` | grava `c2dm_reg_id` (string do token) e `c2dm_app_vers` (int, versão do app no momento do registro) |
| Novo token detectado | `X/OHd` | registra `GCM: sending client config due to new token`, define `saved_gcm_token_server_unreg` = true até o servidor ter o token, depois envia o IQ de config push (seção 4) |
| Outros motivos de reenvio | `X/OHd` | `GCM: sending client config due to new muted chats`, `... due to calling push payload version` (config reenviada quando o estado de mute ou a versão do payload push de chamadas muda) |
| Token obsoleto | `X/1zT` | `GCM: verifying tokenUnregisteredOnServer deleting savedToken` |
| Falha de segurança | `RegistrationIntentService.A04` | `SecurityException` cuja mensagem contém `com.google.android.c2dm.permission.RECEIVE` ou `process is bad`: registra `GCM: security exception caught; switching to long-connect` e chama `X/1e7.A03` (limpa as prefs de registro GCM); o cliente passa a depender do socket persistente em vez de push |

### 3.3 Para onde o token vai (`found`, 2.27.2.2 check)

| Destino | Classe | Como |
|---------|--------|------|
| IQ de config push `<config>` para a plataforma `gcm` | `X/E2r` (consumer), `X/DIF` (Business) | seção 4 |
| `push_token` do registro (chamadas `/v2/*` atestadas) | `X/O52` (RegistrationHttpManager) | lê `c2dm_reg_id`, coloca `push_token` no mapa da requisição (bytes UTF-8 com checagem de comprimento) |
| Desabilitar push no logout | `LogoutPushManager` | lê `c2dm_reg_id`; log `/no gcm token available, skipping` quando vazio |
| Multi-conta | `X/9YP` (`AddAccountNavigator`) | `executeAddAccountFlow/pushId is null` / `is not null`, `updatePushConfigForCurrentAccount` |

---

## 4. IQs de config push (`urn:xmpp:whatsapp:push`)

O namespace `urn:xmpp:whatsapp:push` ("Push-notification tokens") é um dos 29 literais de namespace com prefixo (`WA_XML_STANZAS.md`). Três builders foram localizados na 2.27.2.2 (`found`); os nomes de atributo do stanza são literais nos builders, os formatos de resposta são `unknown`.

### 4.1 Set config (`X/E2r.A00`, Business `X/DIF`)

Linha de log do builder: `Sending config for platform:`. Formato do nó (reconstruído a partir dos literais do builder; validadores estilo schema com faixas mín/máx):

| Elemento | Atributo / filho | Tipo / faixa vista no código | Significado (conforme nomeado) |
|----------|------------------|------------------------------|--------------------------------|
| `<iq type="set" xmlns="urn:xmpp:whatsapp:push">` | | | requisição |
| filho config (`config`) | `id` | string (o token / registration id) | registration id do push |
| | `platform` | enum `adm`, `fbns`, `gcm` | canal do provedor |
| | `pkey` | string, faixa `0..` limitada | material da chave do payload push (seção 5) |
| | `num_acc` | inteiro até 2^53-1 | número de contas no dispositivo |
| | `app_mute` | inteiro, limites `0x40` / `0x400` vistos | flag de configurações de mute do app inteiro |
| | `settings` | inteiro | bitfield de configurações push (semântica não resolvida) |
| | `voip_payload_type` | inteiro | versão do payload push de chamadas (cf. log `calling push payload version`) |
| (constantes do validador) | enum de 4 strings numéricas e enum `0`,`1`,`2` | | significado não resolvido (seção 12) |

Qual campo corresponde a qual faixa de validador foi lido a partir das constantes do builder; o aninhamento exato de atributo/filho não foi rastreado nó por nó (`inferred` para o layout acima, `found` para a existência de cada literal).

### 4.2 Get config (`X/1od`)

`<iq type="get" xmlns="urn:xmpp:whatsapp:push"><config version=...></iq>`; a classe `X/1od extends X/0T1` recebe uma string (o valor do atributo `version`). `found`; o consumidor da resposta não foi rastreado.

### 4.3 Clear config (`X/Jyh`, Business `X/Buh`)

Linha de log `Sending clear config for platform:`; nó `<iq type="set" xmlns="urn:xmpp:whatsapp:push"><clear platform=...>`. O ponto de chamada está dentro do fluxo de remoção de conta (`RemoveAccountActivity`, com uma chamada MEX `MultiAccountRevokeAccount` na mesma classe; doc id `25846242091639661`, research archive `Querys/mex/managed-account.md`). Recebe `gcm`. O validador de plataforma de `clear` é um enum ordenado de 14 valores (`gcm` é o índice 6):

| Valor | Leitura (inferred a partir dos nomes; não documentada no código) |
|-------|-------------------------------------------------------------------|
| `fbns` | Meta FBNS (este cliente) |
| `gcm` | Google FCM (este cliente) |
| `apple`, `apple_dev`, `apple_inhouse` | builds iOS APNS de produção / desenvolvimento / enterprise |
| `ent` | build enterprise |
| `fb` | app da família Facebook |
| `smbi`, `smbi_dev` | app iOS Business produção / desenvolvimento |
| `web` | web push |
| `wns` | Windows notification service |
| `worki`, `worki_dev`, `worki_inhouse` | variantes iOS da família Workplace |

`adm` **não** está no enum de `clear`, embora esteja no enum de set-config (4.1, 4.4). `found` para os literais, `inferred` para cada leitura na coluna da direita.

### 4.4 Resquício do ADM (2.27.2.2 check)

O literal `adm` permanece no enum de plataforma do set-config (`X/E2r`, valores `adm`, `fbns`, `gcm`) embora nenhum código de cliente ADM seja distribuído e o enum de `clear` (4.3) não tenha `adm`. Estado: `found` (o literal); que o enum seja um enum de schema do servidor compartilhado e não um caminho vivo do cliente é `inferred`. Nenhum caminho de código nas árvores verificadas seleciona `adm`.

---

## 5. Chave de criptografia do payload push

`PushEncryptionHelper` (`X/NtU`, 2.27.2.2 check, `found` para os fatos abaixo):

| Fato | Detalhe |
|------|---------|
| Chave | 32 bytes aleatórios (`const 0x20`), registrado `PushEncryptionHelper/created new shared secret` |
| Armazenamento | pref `push:push_pkey_data` (armazenada como array JSON, parseada em `getSavedPKey`; falha de parse registra `getSavedPKey failed to parse`) |
| Momento de geração | pref `push:push_pkey_generate_ts` |
| Expiração | chave regenerada quando mais antiga que `0x9a7ec800` ms = 2.592.000.000 ms = **30 dias** (`isKeyExpired yes`) |
| Sincronização com o servidor | `pKey hash mismatch with server` é registrado quando o hash informado pelo servidor difere; a chave é enviada como `pkey` no IQ de config push (4.1) |
| Pontos de entrada de decriptação | `decryptPushPayloadInternal`, `decryptPushPayloadToJSON` (erros: `bad JSON`, `bad payload attributes`, `missing payload attributes`), `decryptPushPayloadForInactiveAccounts` (multi-conta: tenta a pKey de cada conta inativa) |
| Layout no fio | objeto JSON com chaves `payload`, `IV`, `tag` (lido em `X/O3E`) |

A cifra e a KDF não são nomeadas por um literal aqui; AES-GCM é `inferred` a partir dos nomes de campo `IV`/`tag` (mesma inferência de `WA_CENSORSHIP_CIRCUMVENTION.md`). A relação entre o hash de `pkey` e os campos FCM `enc_p/enc_iv/enc_c/enc_t` (seção 6.1) não foi resolvida.

---

## 6. Push recebido

### 6.1 Chaves de dados FCM lidas por `GcmListenerService.onMessageReceived` (2.27.2.2 check, `found`)

| Chave | Grupo | Uso |
|-------|-------|-----|
| `from`, `message_type`, `collapse_key` | envelope FCM | metadados FCM simples |
| `google.sent_time`, `google.priority`, `google.original_priority`, `google.delivered_priority`, `google.priority_reduced` | prioridade FCM | registrados como `originalPriority`, `deliveredPriority`, `providerSentTime`; guarda `Invalid sent time:` |
| `pim` | WhatsApp | JSON `push_infra_metadata`; chave `pjid` lida; JSON inválido registra `invalid push_infra_metadata:` |
| `id`, `ip`, `cl_sess`, `er_ri`, `notify` | WhatsApp | id do push, `ip`, id de sessão do cliente (`sessionId`), informação de roteamento (`routingInfo`), `notifyOnFailure` (compara com `"1"`) |
| `push_batch_id`, `push_event_id`, `push_ts`, `push_server_timestamp` | WhatsApp | batching / temporização; `pushTs` |
| `pn` | WhatsApp | presente na 2.26.36.1 e na 2.27.2.2 (significado não resolvido) |
| `registration_code` | WhatsApp | OTP de registro (seção 8) |
| `enc_p`, `enc_iv`, `enc_c`, `enc_t` | WhatsApp | campos de payload criptografado (flag `has encPayload` nos logs) |
| `data_payload_title`, `data_payload_body` | WhatsApp | campos de texto de exibição |
| `pf` | WhatsApp | registrado como `pf=`; significado não resolvido |

Tags de log de processamento: `IncomingPushHandler/pushWait type=` com type `group`, `1to1` ou `call` mais `heldMs` / `budgetMs` (uma espera com orçamento de tempo por classe de push); `PushProcessingReturnManager/waitForProcessing interrupted`; um wakelock é adquirido para o processamento do push (`acquiring push processing wakelock for`). Orçamentos numéricos não resolvidos.

### 6.2 Rótulos de handler e transporte (`X/O3E`, Business `X/QMF`)

`IncomingPushHandler` registra `<label> push received; id=...; pushTransport=<int>; pushNonce is empty=...; has encPayload=...; pushProvider=<int>; providerSentTime=...; pf=...`. O rótulo é `FBNS` quando o push veio pelo caminho FBNS, senão `GCM`.

Mudança em relação à 2.26.41.6 (`WA_CENSORSHIP_CIRCUMVENTION.md`: transportes `ADM`, `GCM`, `FBNS`): o conjunto de rótulos na 2.27.2.2 é **somente `FBNS` / `GCM`**; a string `ADM` não está presente no handler (`found`, 2.27.2.2 check). Outras prefs: `push:most_recent_push_received_ts`, `push:recent_push_ts`, `push:recent_push_transport`; chaves de métricas `is_duplicate_push_dropped`, `unread_messages_count`, `logins_with_messages`.

### 6.3 Tipos de payload `nt` (`PushPayloadParser/fromJSON`, 2.27.2.2 check, `found`)

| `nt` | Chaves de payload lidas | Efeito |
|------|-------------------------|--------|
| `message` | `from_jid`, `display_name`, `sender_pn` | dica de mensagem 1:1 |
| `group_message` | `group_jid`, `participant_jid`, `from_jid`, `participant_pn`, `display_name` | dica de mensagem de grupo |
| `voip_call_offer_1on1` | `call_id`, `from_device_jid`, `from_username`, `video_call`, `offer_ts_sec`, `offer_push_timeout_sec`, `from_pn` | chamada 1:1 recebida |
| `voip_call_offer_group` | igual ao anterior mais `group_jid` | chamada de grupo recebida |
| `call_terminate` | `call_id` | cancela um push de chamada pendente |
| `wfac_ban` | `decision` | push de decisão de banimento (`WA_BAN_SYSTEM_DEEP_EN.md`) |
| `unblocking` | `fbips`, `unblocking_props`, `psl` | ver `WA_CENSORSHIP_CIRCUMVENTION.md` seção 5.3 |
| `pre_reg`, `post_reg` | montado em um mapa com `registration_code`, `content_title`, `content_text`, `push_payload` | pushes da fase de registro |
| `reserved_username_activation` | `version`, `event_id` | **novo neste relatório**: dica de ativação de reserva de username (classe `X/Mt5` construída a partir de `nt`, `version`, `event_id`); não estava no research archive nem em outros documentos antes desta verificação; presença em versões anteriores não verificada |
| qualquer outro | | registrado `PushPayloadParser/fromJSON unknown nt:` |

`reserved_username_activation` se encaixa no estado `RESERVED` de username (`WA_USERNAME.md`), mas o gatilho no servidor e o consumidor no cliente de `X/Mt5` não foram rastreados (ligação `inferred`).

---

## 7. FBNS (push pré-instalado da Meta)

FBNS é o cliente do Facebook Notification Service que os apps da Meta usam por meio de um app de sistema pré-instalado. O WhatsApp contém apenas o lado do cliente (`found`, 2.27.2.2 check, consumer `X/20c`, Business `X/1zr`).

| Item | Detalhe |
|------|---------|
| Receiver | `WAFbnsPreloadReceiver`, exportado, sem permissão; executor com wakelock (`FBNSPreloadWakefulExecutor/Notification skipped` ao descartar) |
| Intent de registro | `com.facebook.rti.fbns.intent.REGISTER` com extras `pkg_name`, `appid` |
| Serviços alvo | `com.facebook.oxygen.services.fbns.PreloadedFbnsService` (preload Meta/Oxygen), `com.oculus.vrshell.notifications.fbns.VrFbnsService` (pacote `com.oculus.vrshell`; `com.oculus.horizon` também correspondeu) |
| Gerenciador de token | `FbnsTokenManager/requestFbnsToken fbns-enabled:`; marcadores de trace `on_request_fbns_token_<...>_start/_end`, `on_verify_fbns_token_<...>` |
| Prefs | `fbns_token`, `fbns_app_vers`, `last_server_fbns_token` |
| Erro | `FBNSPreloadClient/register failed`, `FBNSPreloadIPC/Unknown package` |
| Valor de plataforma no servidor | `fbns` (enum de set-config e enum de 14 valores de clear, seção 4) |

Se algum dispositivo comercializado pré-instala o serviço FBNS para o WhatsApp, e qual vence quando existem tokens FCM e FBNS, é comportamento de runtime/servidor e `unknown`.

---

## 8. OTP de registro via push

O fluxo de registro `/v2/*` pode entregar o código de verificação como um push silencioso em vez de SMS/voz. A ligação no Android foi reverificada na 2.27.2.2 (`found`); a mecânica de transporte abaixo do cliente Android (check-in do Google, MCS, APNS) é `inferred` a partir do cliente de referência Cobalt e não está presente no APK.

| Etapa | Evidência do research archive 2.26.36.1 | 2.27.2.2 check |
|-------|------------------------------|----------------|
| Token anunciado | `push_token` da pref `c2dm_reg_id` em `/v2/exist` e endpoints atestados (classe `I0R`) | `X/O52` lê `c2dm_reg_id`, coloca `push_token` |
| Push do OTP | chave de dados FCM `registration_code` lida em `GcmListenerService` | mesma chave em `GcmListenerService`; também tratada em `X/O3E` (mapa `pre_reg`/`post_reg`), `X/F6r`, `X/0DE`, `X/OYW` |
| Ponte via pref | `registration_push_notif_code` (classe `IP0`) | nome de pref presente em `X/NDM`, `X/O52`, `X/OYW`, `RequestCodeRepository` |
| Envio | `push_code` na requisição de código, pref limpa após a checagem exist | literal `push_code` em `com.whatsapp.registration.ui.task.RequestCodeRepository` |

A superfície de parâmetros de requisição/resposta e a tabela de endpoints `/v2/*` estão em `WA_ACCOUNT_SECURITY.md`; a reverificação do research archive da 2.27.2.2 não encontrou mudança de comportamento em relação à 2.26.49.6 para essa superfície, apenas ids de classe rotacionados. Se `enc_p/enc_iv/enc_c/enc_t` envolvem o OTP ou apenas metadados é `unknown`.

### 8.1 Mecânica derivada do Cobalt (`inferred`, não exercitada, pesquisa do research archive 2.26.36.1)

| Estágio | Detalhe (da reimplementação Java Cobalt, não do APK) |
|---------|------------------------------------------------------|
| Check-in do Google | protobuf `AndroidCheckin` comprimido com gzip para o endpoint de check-in do Google retorna um id por dispositivo e um security token |
| Firebase Installations | requisição JSON retorna um FID confirmado e um auth token (FID = 17 bytes aleatórios, nibble inicial `0111`, base64 URL-safe, 22 caracteres) |
| `c2dm/register3` | POST de formulário com `app`, `sender`, `device`, `cert`, `X-scope=*`, `X-appid=<fid>` retorna o token de registro FCM |
| Stream MCS | TLS para `mtalk.google.com:5228`, byte de versão `41`, frames `[tag][varint len][protobuf]`, tags `HeartbeatPing=0`, `HeartbeatAck=1`, `LoginRequest=2`, `LoginResponse=3`, `Close=4`, `IqStanza=7`, `DataMessageStanza=8`; heartbeat a cada 10 minutos; o OTP chega como entrada `app_data` `registration_code` de um `DataMessageStanza` |
| iOS APNS | tópicos `net.whatsapp.WhatsApp(.voip)` e `net.whatsapp.WhatsAppSMB(.voip)` (Business); OTP em um campo JSON NOTIFICATION `regcode`; ativação do dispositivo com uma cadeia FairPlay vazada (somente Cobalt, sem código iOS neste APK) |

Nada disso é `tested`; o APK não contém o cliente de check-in/MCS do Google (ele vive no Google Play Services) e não contém código APNS.

---

## 9. Tratamento de push em logout e multi-conta

| Item | Detalhe | Nível |
|------|---------|-------|
| `LogoutPushManager` (`com.whatsapp.logout.core`) | no soft logout desabilita o push GCM da conta (`disable`), reabilita ao reverter; espera a reconexão XMPP (até 5000 ms, `awaitXmppReconnect`); registra parâmetros push: `numberOfAccounts`, `muteConfigPresent`, `muteConfigMutedChatsCount`, `muteConfigAppMuteSettingFlag`, `pKeyPresent`, `pKeyLength`; pula quando o xmpp não está conectado ou não há token (`/no gcm token available, skipping`), `/gcm/timed out` | `found`, 2.27.2.2 check; research archive 2.26.41.6: `WA_ACCOUNT_SECURITY.md` |
| Remoção de conta | `RemoveAccountActivity` envia `<clear platform=gcm>` (4.3) | `found` |
| Adição de multi-conta | `AddAccountNavigator/updatePushConfigForCurrentAccount` | `found` |
| Contas inativas | `decryptPushPayloadForInactiveAccounts` tenta a pKey de cada conta inativa | `found` |

A config push carrega `num_acc`, então o servidor fica sabendo o número de contas no dispositivo (`inferred` a partir do nome do atributo).

---

## 10. Armazenamento local

| Arquivo / pref | Chave | Valor | Dono | Nível |
|----------------|-------|-------|------|-------|
| Prefs do WhatsApp (nome do arquivo não resolvido; lido via `X/0Eo.A02`) | `c2dm_reg_id` | token de registro FCM | WhatsApp | `found` |
| | `c2dm_app_vers` | versão do app no momento do token | WhatsApp | `found` |
| | `saved_gcm_token_server_unreg` | token ainda não confirmado pelo servidor | WhatsApp | `found` |
| | `fbns_token`, `fbns_app_vers`, `last_server_fbns_token` | token FBNS e controle | WhatsApp | `found` |
| | `push:push_pkey_data`, `push:push_pkey_generate_ts` | chave do payload e momento de criação | WhatsApp | `found` |
| | `push:most_recent_push_received_ts`, `push:recent_push_ts`, `push:recent_push_transport` | controle de entrega | WhatsApp | `found` |
| | `registration_push_notif_code` | OTP de registro recebido (limpo após o uso) | WhatsApp | `found` |
| `com.google.android.gms.appid.xml` | `\|T\|<sender-id>\|*` | token FCM em cache (store IID do Firebase) | SDK Firebase, não código do WhatsApp | `found` (dump de dispositivo 2.26.47.x) |
| `com.google.firebase.messaging.xml` | flag de init | | SDK Firebase | `found` |
| `FirebaseHeartBeat<b64 id>.xml`, `PersistedInstallation.<id>.json`, `generatefid.lock` | id de instalação do Firebase, cache do auth token | | SDK Firebase | `found` (dump de dispositivo 2.26.47.x) |

Os valores não são registrados aqui. Referência cruzada: `WA_LOCAL_STORAGE.md` (inventário de prefs). Limpeza: `X/1e7` (`wa-shared-preferences/cleangcmregsettings`) remove `c2dm_reg_id`, `c2dm_app_vers`, `saved_gcm_token_server_unreg`.

---

## 11. Histórico do Amazon Device Messaging e mudanças da 2.27.2.2

### 11.1 Linha do tempo do ADM

| Versão | Consumer `com.whatsapp` | Business `com.whatsapp.w4b` | Nível | Fonte |
|--------|-------------------------|-----------------------------|-------|-------|
| 2.26.36.1 | sem `api_key.txt` | não verificado | `found` | research archive |
| 2.26.38.10 | **novo** `assets/api_key.txt` (único asset de texto novo vs 36.1); classes do SDK ADM `ADMMessageHandlerBase`, `ADMMessageHandlerJobBase`, `ADMMessageReceiver`; string `com.amazon.venezia` | n/a | `found` | research archive |
| 2.26.39.3 (Business) | | `api_key.txt` ausente | `found` | research archive |
| 2.26.41.6 | `api_key.txt` ainda presente (mesmo formato de JWT) | | `found` | research archive |
| 2.26.49.6 | **sumiu**: sem `api_key.txt`, sem classes ADM (grep no smali + busca de classes em 125.173 classes), sem permissão ou receiver ADM | 2.26.49.5 limpo | `found` | reverificação do research archive 2026-12-10 |
| 2.27.2.2 | continua ausente (verificação deste relatório, seção 2.3) | continua ausente | `found` | 2.27.2.2 check |
| 45.10 a 48.10 | versão de remoção entre 41.6 e 49.6 | | `unknown` | não verificado |

### 11.2 O que era a chave ADM (histórico, 38.10 / 41.6)

`assets/api_key.txt` era um JWT compacto (`RSA-SHA256`, emissor Amazon, tipo `APIKey`) que o SDK ADM exige para o registro (`ADM.startRegister()` o lê). É configuração pública do cliente, não um segredo: pacote `com.whatsapp`, um client id OAuth da Amazon, ids de família de app/app/variante de app, endpoints `https://www.amazon.com/ap/oa` (authz) e `https://api.amazon.com/auth/o2/token` (troca de token), mais o SHA-256 do certificado de assinatura do WhatsApp (`appsigSha256`) que o vincula ao APK. `found` para os campos decodificados (research archive, 38.10 e 41.6); a assinatura e o JWT bruto não são armazenados.

Finalidade: push em dispositivos Amazon (tablets/telefones Fire, instalações da Amazon Appstore) sem Google Play Services. Isso é `inferred` a partir da integração ADM padrão (`api_key.txt` + `ADMMessageReceiver`) e permanece `inferred`; não resta nada contra o que testar. Não era uma integração "Login with Amazon" nem de compras (`business_has_shopping_flow` / `fab_shopping` são flags de comércio do Business não relacionadas). Apenas a chave foi distribuída no build consumer naquele ciclo; a afirmação apenas-consumer em `Etc/wa-vs-business-comparison.md` 38.10 não vale mais (nenhum dos builds tem ADM na 2.27.2.2).

### 11.3 O que mudou, em uma tabela

| Área | 2.26.41.6 | 2.26.49.6 | 2.27.2.2 | Nível |
|------|-----------|-----------|----------|-------|
| Asset da chave ADM | presente | ausente | ausente | `found` |
| Classes do SDK ADM / receiver | presentes | ausentes | ausentes | `found` |
| Permissão customizada `RECEIVE_ADM_MESSAGE` | declarada | não listada novamente | **não declarada** | `found` |
| Rótulos de transporte de push recebido | `ADM`, `GCM`, `FBNS` | não relido | `FBNS`, `GCM` | `found` (41.6 conforme `WA_CENSORSHIP_CIRCUMVENTION.md`, 2.27.2.2 conforme esta verificação) |
| Enum de plataforma da config push | não lido | não lido | `adm`, `fbns`, `gcm` (literal `adm` permanece) | `found` |
| Componentes FCM | `GcmListenerService`, `RegistrationIntentService`, `FirebaseInstanceIdReceiver`, `WAFbnsPreloadReceiver` | não relido | mesmo conjunto, mesmos nomes | `found` |
| FCM sender / app id | `293955441834` | confirmado (`push-registration`) | igual | `found` |
| Conjunto `nt` do `PushPayloadParser` | 9 valores (`pre_reg`, `post_reg`, `voip_call_offer_1on1`, `voip_call_offer_group`, `call_terminate`, `message`, `group_message`, `wfac_ban`, `unblocking`) | não relido | esses 9 mais `reserved_username_activation` | `found` |
| Ids ofuscados | handler de push recebido `C28912ChD`/parser `CLl` (conforme nomeado em `WA_CENSORSHIP_CIRCUMVENTION.md`) | | `X/O3E` (Business `X/QMF`) | rotaciona por build |
| Ids de classe do registro | `I0R`, `IP0`, `C21L` (2.26.36.1) | | `X/O52`, `RequestCodeRepository`, `X/NDM`, `X/OYW` | rotaciona por build |

---

## 12. Distinções importantes

| Não confundir | Com | Diferença |
|---------------|-----|-----------|
| Literal de plataforma `adm` do ADM (ainda presente) | suporte funcional ao ADM | o literal é um valor de enum de schema; nenhum código de cliente ADM, chave ou entrada de manifest é distribuído |
| Token FCM (`c2dm_reg_id`) | `push:push_pkey_data` | o token endereça o dispositivo no Google; a pkey é uma chave de payload de 32 bytes em nível de app, rotacionada a cada 30 dias |
| Rótulo de log `GCM` | GCM legado | o rótulo é histórico; o serviço é o Firebase Messaging (`FirebaseMessagingService`) |
| FBNS | FCM | o FBNS passa por um serviço de preload da Meta (`PreloadedFbnsService`, Oculus `VrFbnsService`); o FCM pelo Google Play Services |
| `registration_code` (OTP por push) | OTP por SMS/voz | o OTP por push é entregue via FCM e enviado como `push_code`; endpoints inalterados |
| Campo push `fbips` | stanza `<ib><fbip>` e `fallback_*` do `media_conn` | portadores diferentes, ver `WA_CENSORSHIP_CIRCUMVENTION.md` |
| Arquivos Firebase `FirebaseHeartBeat`/`PersistedInstallation` | prefs do WhatsApp | artefatos de SDK de terceiros, não código do WhatsApp |
| Clear da config push `platform=gcm` | exclusão de conta | o clear remove o registro push daquela plataforma (fluxo de remoção de conta), não a conta |

---

## 13. Fluxo ponta a ponta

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

## 14. Notas / limites

- Apenas análise estática (leituras de smali/manifest/recursos das árvores apktool da 2.27.2.2 mais evidências do research archive). Nenhum tráfego capturado, nada `tested`, nenhum push real, nenhuma interação com o servidor.
- Tags de versão: a evidência do research archive é mantida na sua própria versão (2.26.36.1 registro e Cobalt, 2.26.38.10 / 2.26.41.6 chave ADM, 2.26.49.6 ausência). A versão do cabeçalho 2.27.2.2 é a mais nova contra a qual esta página foi realmente verificada; as afirmações marcadas `2.27.2.2 check` foram relidas nas árvores consumer e Business. Ids ofuscados (`X/O3E`, `X/NtU`, `X/E2r`, ...) valem apenas para a 2.27.2.2.
- Nenhuma chave, token, credencial, id de dispositivo ou dado de conta é reproduzido; a Firebase API key e o JWT da Amazon são referenciados apenas por endereço. O número do projeto Firebase, o app id e o project id são identificadores públicos do cliente.
- Não reverificado nesta passagem: a mecânica derivada do Cobalt de check-in do Google / FIS / MCS / APNS (seção 8.1); a serialização das requisições `/v2/*` do registro; o aninhamento exato dos nós da config push.
- O comportamento no lado do servidor (escolha do provedor, prioridade, batching, como a `pkey` é usada, timeouts de push) não é observável a partir do APK.

Itens desconhecidos / não verificados:

| # | Item | Por quê |
|---|------|---------|
| 1 | Versão em que a chave, as classes e o receiver do ADM foram removidos (entre 2.26.41.6 e 2.26.49.6) | builds intermediários 45.10 a 48.10 não verificados |
| 2 | Por que `adm` permanece no enum de plataforma da config push (schema obsoleto vs valor vivo no servidor) | nenhum caminho de código encontrado que o selecione; a leitura é `inferred` |
| 3 | Cifra, KDF e uso exato da `pkey` na decriptação de `payload`/`IV`/`tag`, e sua relação com os campos FCM `enc_p/enc_iv/enc_c/enc_t` | corpo da decriptação em `X/O3E` não rastreado; AES-GCM é `inferred` a partir dos nomes de campo |
| 4 | Significado dos enums do validador no builder de set-config (4 strings numéricas, `0`/`1`/`2`) e os layouts de bits de `settings` e `app_mute` | constantes lidas, semântica não resolvida |
| 5 | Semântica das chaves FCM `pn`, `pf`, `er_ri`, `ip` e de `pim`/`pjid` (`push_infra_metadata`) | apenas nomes e leituras |
| 6 | Orçamentos de espera de push por classe (`group`, `1to1`, `call`) e a unidade do watchdog `0x1e` de busca do token | constantes numéricas não resolvidas |
| 7 | Se algum dispositivo realmente entrega pushes via FBNS (e sua precedência sobre o FCM) | comportamento de runtime / servidor |
| 8 | Efeito no servidor do app Business registrar sob o Firebase app id do consumer | mesmo projeto nos dois builds, roteamento não observável |
| 9 | Consumidor no cliente e gatilho no servidor de `reserved_username_activation` (`X/Mt5`) e se o `nt` existia antes da 2.27.2.2 | apenas o literal do parser e o construtor foram lidos; 2.26.49.6 não reverificada |
| 10 | Formatos de resposta dos IQs de get/set/clear da config push | apenas builders, nenhum parser de resposta rastreado |
| 11 | Check-in do Google / FIS / MCS e todo o lado APNS | derivado do Cobalt (`inferred`), ausente do APK |
| 12 | Leituras de plataforma dos 14 valores de `clear` (`apple_*`, `ent`, `fb`, `smbi*`, `web`, `wns`, `worki*`) | inferidas a partir dos nomes, não documentadas no código |
