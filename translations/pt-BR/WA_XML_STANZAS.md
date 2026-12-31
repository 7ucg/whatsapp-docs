<!-- src-sha1: 7d4c0a0dd8bcb32b5d03a50e46a21d16f761bb50 -->
# WhatsApp Stanzas XML — Full RE Report
**Versão:** WhatsApp Web `2.3000.1046183720` (extração `xml-stanzas` do wa-spec) + árvores de nó do WhatsApp Android `2.26.20.8`, literais de namespace re-verificados até a `2.26.41.6` | **Data:** 2026-12-03
**Escopo:** camada de wire binário-XMPP (protocolo de stanza tunelado via Noise), corpus de operações IQ do Smax RPC do WhatsApp Web, tabela de despacho de stanza server-push do WhatsApp Web, catálogo de namespace `xmlns` do WhatsApp Android, protocolo de stanza VoIP `<call>` do Android, SyncD de sincronização de estado de app, pareamento de dispositivo companheiro, namespaces de pagamentos/WAM/encrypt/ToS/relatório de bugs, deltas de namespace/versão entre plataformas (Web vs. Android)

---

## 1. Visão geral

A camada de wire do WhatsApp abaixo do transporte Noise é uma árvore de "stanza" semelhante a XMPP binário (tag + attrs + filhos, a mesma forma em todas as plataformas de cliente). Este report mescla dois tópicos do research archive que documentam essa camada a partir de duas plataformas de cliente diferentes e dois pipelines de extração independentes:

| Superfície | Plataforma | Extração | Classe de evidência | Versão |
|---|---|---|---|---|
| Corpus de operações IQ do Smax RPC (194 ops) | WhatsApp Web | Caminhada AST sobre o bundle JS legível (`wa-spec` `packages/xml/`) | `found in` (nunca `tested on`) | `2.3000.1046183720` |
| Tabela de despacho de stanza server-push (15 tags raiz) | WhatsApp Web | Mesmo pipeline, caminhada de handler imperativo | `found in` (nunca `tested on`) | `2.3000.1046183720` |
| Catálogo de namespace `xmlns` + árvores de nó detalhadas | WhatsApp Android | Decompilação estática JADX/Kotlin | `found in` (nunca `tested on`) | `2.26.20.8` (árvores de nó), literais de namespace re-checados em `2.26.37.6`/`2.26.38.10`/`2.26.41.6` |

Ambas são evidências **puramente estáticas**: nenhum tráfego foi capturado, nenhuma stanza foi enviada ou recebida de um servidor em produção em nenhuma das plataformas. Tudo abaixo é `found in` fonte (bundle JS ou APK decompilado) a menos que explicitamente marcado `inferred` ou `unknown`. As duas plataformas usam **esquemas de numeração de versão independentes** — nada neste report compara um número de versão Web contra um número de versão Android; onde ambas documentam a mesma superfície conceitual (mais diretamente a stanza `<call>`/`call`), a referência cruzada é indicada inline, não mesclada em uma única afirmação.

---

## 2. WhatsApp Web — corpus de operações IQ do Smax RPC

### 2.1 Método de extração

`found in` o próprio README do pacote `wa-spec`. O extrator percorre todo módulo `WASmax*RPC` no bundle do WhatsApp Web reconstruído diariamente. Cada RPC vincula:

- Um builder `WASmaxOut*Request` — chama `smax(tag, attrs, ...children)` (`smax` = `WAWap.wap`) com coercers de atributo tipados: `WAWap.CUSTOM_STRING`, `INT`, `LONG_INT`, `USER_JID`, `DEVICE_JID`, `GROUP_JID`, `NEWSLETTER_JID`, opcionalmente envolvidos em `OPTIONAL(coercer, val)`.
- N parsers `WASmaxIn*Response*` — usam primitivas `WASmaxParseUtils.*` (`assertTag`, `attrString`, `attrInt`, `attrStringEnum`, `optionalChildWithTag`, `mapChildrenWithTag(...,min,max,...)`, `contentBytes`, …) para decodificar a resposta do servidor.
- Wrappers mixin `*BaseIQ<Type>RequestMixin` — seguidos para recuperar attrs injetados (`id: generateId()`, tipo `get`/`set`).
- O binding do RPC envia via `WAComms.sendSmaxStanza`, retornando a primeira variante de parser cujo `.success` é verdadeiro.

Stanzas não-IQ (server-push) usam um caminho de recuperação diferente — ver §3.

### 2.2 Tamanho do corpus

**194 operações** presentes no `index.json` desta build (chave de topo `operations`). O próprio README do pacote declara, contado por módulo em vez de por operação nomeada: 121 registros de RPC → 102 árvores de requisição + 285 árvores de resposta/entrada, 3541 attrs, 34 xmlns, em todo o corpus IQ. Estes são **o mesmo corpus em granularidades diferentes**, não uma discrepância — `found in`.

### 2.3 Exemplo trabalhado — `CompanionHello`

`found in`. Módulo `WASmaxMdCompanionHelloRPC`, tag raiz `iq`, xmlns `md`, tipo `set`. O handshake de pareamento de companheiro por QR/código de vínculo; construído via mixin `WASmaxOutMdBaseIQSetRequestMixin`.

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

Respostas (2 variantes, correspondendo ao próprio exemplo do README): `WASmaxInMdCompanionHelloResponseError` (attrs `from`: jid, `id`: stanzaId, mais corpo de erro) e uma variante de sucesso `NotifyCompanion`.

### 2.4 Exemplo trabalhado — `GetGroupInfo`

`found in`. Módulo `WASmaxGroupsGetGroupInfoRPC`, tag raiz `iq`, xmlns `w:g2`, tipo `get`; mixin `WASmaxOutGroupsBaseGetGroupMixin`.

```
iq[id=<generated stanzaId>, to=<groupJid, arg t>, type="get", xmlns="w:g2"]
  query[request=<string, arg t>, phash=<string?, arg r>]   (min=1 max=1)
    add_request[admin=<userJid>, code=<string>, expiration=<int>]   (OPTIONAL_CHILD, min=0 max=1)
```

Respostas (3 variantes): `WASmaxInGroupsGetGroupInfoResponseClientError` / `...ServerError` / `...Success`. A árvore `Success` (metadados completos do grupo — participantes, subject, criação, descrição, configurações de efemeridade) existe no `index.json`, mas não é transcrita no arquivo do research archive (detalhe **unknown** além deste apontamento).

---

## 3. WhatsApp Web — tabela de despacho de stanza server-push

### 3.1 Despacho por tag raiz

`found in`. Tudo que o cliente apenas *recebe*, roteado pelo switch externo do `WAWebCommsHandleLoggedInStanza` sobre a tag raiz. O `index.json` desta build (chave `stanzas`) tem **15 entradas de tag raiz**:

| Tag raiz | Discriminado? |
|---|---|
| `ack` | não |
| `call` | mesclagem `__variants` (24 vias, ver §3.4) |
| `chatstate` | mesclagem `__variants` |
| `error` | não |
| `failure` | não |
| `ib` | não |
| `iq` | `discriminator` + mapa `variants` |
| `message` | `discriminator` + mapa `variants` |
| `notification` | `discriminator` (`type`) + mapa `variants` (29 variantes, ver §3.2) |
| `presence` | mesclagem `__variants` |
| `receipt` | `discriminator` (`type`) + mapa `variants` (ver §3.3) |
| `status` | não |
| `stream:error` | não |
| `success` | não |
| `xmlstreamend` | `noSchema: true` — marcador de fechamento de stream, logado/confirmado, sem payload (`found in`) |

A contagem de cabeçalho do próprio README para esta superfície, contada por módulo-handler em vez de por tag raiz: 13 tags raiz despachadas / 37 sub-variantes / 46 árvores de handler extraídas — mesmo corpus, granularidade diferente (`found in`).

Handlers não-IQ são recuperados percorrendo a tabela de despacho e, por módulo `WAWebHandle*`, reconhecendo um de três estilos de parsing: uma fábrica `WADeprecatedWapParser`, uma cadeia de métodos `ParsableWapNode` inline (`.attrString`, `.maybeChild`, `.forEachChildWithTag`), ou delegação para um Smax `receive*RPC` (registrado como `delegatesToRPC`, com o schema então residindo no corpus do §2 em vez de duplicado). Conjuntos de valores enum são resolvidos no local traçando referências `attrStringEnum`/`attrEnum`/`contentStringEnum` de volta à tabela de nível de módulo (`WASmaxIn*Enums`, um objeto `Common` do lado do handler, ou uma fábrica `$InternalEnum`/`$Mirrored` envolvida) — `enumValues` na IR são listas resolvidas concretas, não nomes de referência (`found in`).

**Ressalva, carregada da fonte, não atenuada:** schemas não-IQ são observação de campo best-effort, não uma especificação estrita. Obrigatório-vs-opcional é inferido a partir da variante de accessor (`attrX` vs `maybeAttrX`); cardinalidade é inferida a partir dos padrões de chamada de `forEachChildWithTag`/`mapChildrenWithTag`. Trate o corpus IQ do §2 como o mais rigoroso das duas superfícies.

### 3.2 `notification` — despacho de 29 vias

`found in`. Discriminador `type`, variantes: `account_sync`, `business`, `companion_reg_refresh`, `contacts`, `devices`, `digital_commerce_subscription`, `disappearing_mode`, `encrypt` (+ `encrypt/digest`, `encrypt/identity`, `encrypt/pq_count`), `fb:update`, `hosted`, `link_code_companion_reg`, `mediaretry`, `mex`, `newsletter`, `pay`, `picture`, `privacy_token`, `psa` (+ `psa/*`, `psa/reset_smb_last_qp_prefetch_timestamp`, `psa/surfaces`), `registration`, `server`, `server_sync`, `status`, `w:gp2`, `w:growth`, `waffle`.

Exemplo trabalhado — variante `newsletter`, escolhida porque delega/enxerta em vez de ser parseada manualmente:

- `delegatesToRPC` / `inlinedFrom`: `WASmaxNewslettersLiveUpdatesNotificationRPC.receiveLiveUpdatesNotificationRPC`
- `handler`: `WAWebHandleNewsletterNotification.default`
- `inlinedOutgoingResponses`: o cliente envia um `ack` de volta (`class="notification"`, `id`, `to`, `type`) — módulo `WASmaxOutNewslettersLiveUpdatesNotificationResponseAck`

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

12 tipos de mensagem de conteúdo de newsletter (edição/reação/voto de enquete/contagem de visualizações/…) compartilham uma única tag `message`, diferenciadas por quais attrs/filhos opcionais estão populados — o mesmo mecanismo de "união por disjunção" usado para `presence`/`chatstate`.

### 3.3 `receipt` — variante `is-not-call-receipt`

`found in`. Discriminador `type`, 4 buckets de topo: `enc_rekey_retry`, `is-call-receipt`, `is-not-call-receipt`, `retry`. O recibo comum de entrega de mensagem é `is-not-call-receipt`, delegando ao parser `incomingMsgReceiptParser` (módulo `WAWebHandleMsgReceiptParser`), handler `WAWebHandleMsgReceipt.default`.

| Attr | Direção | Tipo / valores |
|---|---|---|
| `from` | entrada | jid |
| `id` | ambos | stanzaId |
| `t` | ambos | time |
| `to` | ambos | jid |
| `type` | ambos | enum?: `delivery`\|`inactive`\|`peer_msg`\|`played`\|`played-self`\|`read`\|`read-self`\|`sender`\|`server-error`\|`view` |
| `class` | ambos | enum?: `call`\|`message`\|`notification`\|`receipt`\|`status` |
| `participant` | ambos | userJid? |
| `recipient` | ambos | userJid? |
| `is_lid` | entrada | bool? |
| `offline` | entrada | int? |
| `server_id` | saída | int |
| `sts` | saída | string? |
| `client_thread_id` | saída | string? |
| `conversation_thread_id` | saída | string? |
| `privacy_token` | saída | literal `"false"` |
| `participant_pn` | entrada | userJid? |
| `participant_username` | entrada | string? |
| `peer_participant_pn` | ambos | userJid? |
| `category` | ambos | string |

### 3.4 `call` — nó mesclado, lado Web

`found in`, sinalizado pelo extrator como best-effort. Nó único mesclado, handler `WAWebHandleVoipCall.handleCall`. Attrs raiz: `e` (time?), `from` (jid), `id` (stanzaId, ambos), `offline` (int?), `platform` (string?), `sender_lid` (lidUserJid?), `t` (time?), `to` (jid, ambos), `version` (int?), mais `call-creator` (jid), `call-id` (string), `caller_country_code`/`caller_pn` (opcionais), `group-jid` (jid opcional), `notify` (opcional).

Disjunção de filhos `__variants` de 24 vias: `offer`, `offer_receipt`, `accept`, `reject`, `terminate`, `transport`, `offer_ack`, `offer_nack`, `relay_latency`, `relay_election`, `interruption`, `mute`, `preaccept`, `accept_receipt`, `video_state`, `notify`, `group_info`, `enc_rekey`, `peer_state`, `video_state_ack`, `flow_control`, `web_client`, `accept_ack`, `group_update`, `offer_notice`.

Esta é a visão do lado Web da mesma superfície de wire que o tópico Android documenta como a stanza `<call>` — ver §5 e §8 para a referência cruzada; os dois schemas são derivados de forma independente e não mesclados em uma única afirmação.

---

## 4. WhatsApp Android — catálogo de namespace `xmlns`

`found in`, análise estática das fontes do APK WhatsApp Android `2.26.20.8` ("WhatsApp 2.26.20.8 APK sources", o próprio limite declarado da fonte). Nenhuma afirmação nesta seção é `tested on`.

### 4.1 Visão geral dos namespaces

| Namespace (`xmlns`) | Usado para | Detalhe |
|---|---|---|
| `w:g2` | Grupos v2, Comunidades, Grupos com IA | Coberto no tópico Grupos/Comunidades, não aqui |
| `w:mex` | Recursos sociais MEX (GraphQL sobre WS) | Coberto no tópico `mex-graphql` (contraparte do lado Web) |
| `usync` | Consultas em massa de dados de usuário | Coberto no tópico USync |
| `w:interop` | Interoperabilidade DMA (BirdyChat, Haiket) | Coberto no tópico `interop` |
| `status` | Privacidade de status | §4.2 |
| `w:pay` | Pagamentos UPI / Índia | §4.3 |
| `w:stats` | Relatório de estatísticas WAM | §4.4 |
| `encrypt` | Busca/troca de pre-key do Signal | §4.5 |
| `privatestats` | Troca de credenciais preservando privacidade | Coberto no tópico `ban-system` (adjacente) |
| `tos` | Termos de Serviço / consentimento CTWA | §4.6 |
| `fb:thrift_iq` | Relatório de bugs legado | §4.7 |
| `w:sync:app:state` | SyncD de sincronização de estado de app | §4.8 |
| `md` | Registro de dispositivo companheiro (multi-dispositivo) | §4.9 |

### 4.2 Privacidade de status (`xmlns="status"`)

`found in`. Stanzas IQ com um corpo `<privacy>`. Todas as outras configurações de privacidade são baseadas em MEX (§4.10).

```
→ IQ type="get" xmlns="status"
    <privacy/>
← IQ type="result"
    <privacy>
      <list type="contacts"/>          ← current setting
    </privacy>

→ IQ type="set" xmlns="status"
    <privacy>
      <list type="contacts">           ← "contacts" | "whitelist" | "blacklist"
        <user jid="...@s.whatsapp.net"/>
      </list>
      <list type="customlist" id="list-id" listname="Close Friends" emoji="⭐" selected="true">
        <user jid="...@s.whatsapp.net"/>
      </list>
      <list type="customlist" id="old-list-id" deleted="true"/>   ← delete a custom list
    </privacy>
← IQ type="result"
```

Enum interno `statusDistribution` (`found in`):

| Valor | Attr `type` |
|---|---|
| 0 | `contacts` |
| 1 | `whitelist` |
| 2 | `blacklist` |
| 4 | `null` (todos) |

Campos da lista personalizada `<list type="customlist">` (`found in`): `id` (UUID), `listname`, `emoji`, `deleted="true"`, `selected="true"`, filhos `<user jid="..."/>`.

**Timeout:** 32 s; retry condicionado pela feature flag **3843** (`found in` — ID/função da flag; o valor servido é controlado pelo servidor, `unknown`). (2.27.2.2: o timeout de 32 s é reconfirmado, `found` — `SendStatusPrivacyListJob` passa a const `0x7d00`; o ponto de condicionamento pela flag 3843 não foi localizado nessa classe de job, então o vínculo com a flag é `inferred` para a 2.27.2.2. Os campos `<list type="customlist">`, `listname`, `emoji`, `isDeleted` ainda estão presentes; nomes exatos de atributo de wire e o enum 0/1/2/4 não foram relidos.)

### 4.3 Pagamentos UPI (`xmlns="w:pay"`)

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

Valores de `provider-type` / `account-type`: `CREDIT`, `CREDIT_LINE`, `CURRENT`, `DEFAULT`. Outras operações de pagamento (PIX Brasil, gestão de mandato, chaves de pagamento) passam por HTTPS GraphQL, não por este namespace (fora do escopo aqui, conforme a fonte; `inferred`). (2.27.2.2: `w:pay` também carrega um IQ `upi-batch` com `type="set"` (action, version `"2"`, provider-type, include-banks, popular-banks, account-type; `IPS`, `found`; árvore completa `unknown`), e `IndiaUpiGetBankListGraphqlManager` tem um caminho GraphQL de lista de bancos usando `upi-get-banks`. `upi-batch` já existe na 2.25.20.83, portanto não é novo na 2.27.2.2. O construtor de requisição `get` e o parser de resposta `upi-get-banks` continuam presentes.)

### 4.4 Estatísticas WAM (`xmlns="w:stats"`)

`found in`. Enviado a partir de `JniBridge.java` (caso `w:stats`):

```
→ IQ xmlns="w:stats" type="set"
    <wam>{binary_metrics_payload}</wam>
← IQ type="result"
```

Tratado nativamente por `libwhatsapp.so` (alterado na 2.27.2.2: nenhum `libwa.so` é distribuído; `libwhatsapp.so` contém a string de nome de classe `com/whatsapp/wamsys/JniBridge`, hospedagem nativa `inferred`), sem envolvimento em nível de aplicação, conforme a descrição da fonte. (2.27.2.2: `JniBridge` ainda constrói o IQ `w:stats` com `type="set"`, `found`.) O payload `<wam>` é um blob protobuf binário de telemetria (layout de campos: **unknown** aqui). Cobertura adjacente do lado Web: tópico `wam-analytics`.

### 4.5 Troca de chave de criptografia (`xmlns="encrypt"`)

`found in`. Registro de dispositivo / renovação de chave — upload e busca de pre-keys do Signal.

```
→ IQ xmlns="encrypt" type="set"      (upload)
    <registration>{registration_id}</registration>
    <type>{key_type}</type>
    <identity>{identity_key_bytes}</identity>
    <list><key><id>{pre_key_id}</id><value>{pre_key_bytes}</value></key>...</list>
    <skey><id>{signed_pre_key_id}</id><value>{signed_pre_key_bytes}</value>
          <signature>{signature_bytes}</signature></skey>
← IQ type="result"

→ IQ xmlns="encrypt" type="get"      (fetch for a device)
    <user jid="{target_jid}" reason="identity"><key/></user>
← IQ type="result"
    <user jid="{jid}">
      <registration>{id}</registration><type>{key_type}</type><identity>{bytes}</identity>
      <key><id>{id}</id><value>{bytes}</value></key>
      <skey><id>{id}</id><value>{bytes}</value><signature>{bytes}</signature></skey>
    </user>
```

### 4.6 Termos de Serviço / divulgação CTWA (`xmlns="tos"`)

`found in`. Divulgação de consentimento do consumidor CTWA (Click-To-WhatsApp Ad):

```
→ IQ xmlns="tos" type="set" smax_id="130"
    <ctwa_consumer_consent version="{version}" value="true" timestamp="{unix_ts}"/>
← IQ type="result"
```

(2.27.2.2, `found`: `ConsumerCtwaDisclosureProtocolHelper` constrói este IQ com `smax_id="130"`, `value="true"`, `version="1"` como literal nesta build. `DisclosureResultSendJob` constrói o `<trackable id result>` com set para `s.whatsapp.net` e também tem um caminho MEX `TosSetResult`; os valores `105`/`160` abaixo não foram relidos, `unknown`.)

Também aceitação de ToS de interop durante a inicialização (par `<trackable>` id/result compartilhado, documentado no fluxo de init do tópico `interop`):

```
→ SET xmlns="tos" <trackable id="20240306" result="105"/>   (TOS shown)
→ SET xmlns="tos" <trackable id="20240306" result="160"/>   (TOS accepted)
```

### 4.7 Relatório de bugs (`xmlns="fb:thrift_iq"`)

`found in` (2.26.20.8). Envio de relatório de bug legado (tag `105`). (alterado na 2.27.2.2: o construtor `type="set"` da tag 105 não foi localizado, então a árvore abaixo é `unknown` para a 2.27.2.2; a ausência de um construtor não prova que ele sumiu. Os construtores `xmlns="fb:thrift_iq"` encontrados são todos `type="get"`: `GetCTWAContextIQ` (`smax_id` `"4"`; `account_number`/`code`/`expected_source_url`/`support_icebreakers`), um construtor com `smax_id` `"91"` e uma requisição `verify_link` de `DeepLinkActivity`; `found`. A build Business também tem o literal.)

```
→ IQ xmlns="fb:thrift_iq" type="set" tag="105"
    {thrift-encoded bug report payload}
← IQ type="result"
```

Existe um caminho moderno via mutação MEX `RequestPeerLogsUploadForBugMutation` (fora do escopo aqui; tópico `mex-graphql`; literal ainda presente na 2.27.2.2 em `ReportBugProtocolHelper`, `found`).

### 4.8 SyncD — sincronização de estado de app (`xmlns="w:sync:app:state"`)

`found in`. Sincroniza chats/contatos/configurações entre instâncias multi-dispositivo via mensagens peer (não diretamente por IQ) — payloads protobuf criptografados entre dispositivos companheiros.

Tipos de mensagem peer (criptografadas com Signal, entre dispositivos):

| String de tipo | Significado |
|---|---|
| `syncd-key-share` | Compartilhar a chave de criptografia syncd com um novo dispositivo |
| `syncd-key-request` | Solicitar a chave syncd do dispositivo primário |
| `syncd-fatal-exception-notification` | Notificar o primário de um erro fatal de syncd |
| `companion_syncd_snapshot_fatal_recovery` | Recuperação de corrupção de snapshot |

Nomes de coleção (categorias de estado de app):

| Coleção | O que sincroniza |
|---|---|
| `critical_block` | Mudo, fixado, arquivamento de chats (crítico) |
| `regular_high` | Mensagens, mídia |
| `regular_low` | Estado menos crítico |
| `regular`, `critical_unblock_low` | Presentes no enum de coleções (2.27.2.2); papéis `unknown` |

(alterado na 2.26.49.6/2.27.2.2: as antigas linhas `default` e `md_msg_hist` não são literais de coleção (0 ocorrências de `md_msg_hist` no smali da 2.27.2.2) e foram removidas. Enum `smali_classes13/X/P92` (`A00()` = ordinal+1): `regular`=1, `regular_low`=2, `regular_high`=3, `critical_block`=4, `critical_unblock_low`=5; `X/P9K` é um conjunto dos mesmos cinco nomes; `found`. Para que os inteiros são usados no wire é `unknown`; as descrições de "O que sincroniza" acima são da fonte e `inferred`.)

Gatilho de sincronização suja (dirty-sync):

```
← IQ/notification  <ib><dirty type="account" t="{ts}"/></ib>
→ IQ xmlns="w:sync:app:state" type="set"
    {collection patches}
← IQ type="result"
```

Ver também o tópico `appstate-sync` (adjacente, mesmo subsistema).

### 4.9 Pareamento de dispositivo companheiro (`xmlns="md"`)

`found in`. A contraparte do lado Web é a operação IQ `CompanionHello` em `xmlns="md"`, §2.3; esta é a visão do lado Android.

Fluxo de QR code → vínculo de companheiro:

1. O primário gera um código QR (ref + chave pública + chave de identidade).
2. O companheiro escaneia, envia um registro `<iq xmlns="md">`.
3. O servidor confirma que o dispositivo está vinculado.
4. O primário envia a sincronização de histórico ao companheiro via `syncd-key-share`.

Entrega de mensagem peer (`<message type="peer">`):

```xml
<message to="{primary_jid}" type="peer">
  <enc v="2" type="pkmsg">{encrypted_protobuf}</enc>
</message>
```

O protobuf `SyncActionMessage` carrega a mutação de estado de app (layout de campos: **unknown** aqui).

### 4.10 Configurações de privacidade (divisão de namespace)

`found in`. A privacidade de status é `xmlns="status"` (§4.2). Todas as outras configurações de privacidade são consultas MEX (tópico `mex-graphql`), expostas via `MexPrivacySettingsHandler`:

(alterado na 2.26.49.6, re-checado na 2.27.2.2: a primeira coluna é o literal de string na lista de 17 entradas em `MexPrivacySettingsHandler`; que seja o valor exato de wire é `inferred` (consumidor da lista não rastreado). Os nomes longos anteriores `LAST_SEEN`, `PROFILE_PHOTO`, `READ_RECEIPTS`, `GROUPS`, `CALLS` não são o que o APK carrega, e `STATUS`, `SCREENSHOT`, `LIVE_LOCATION` não são literais no handler (se outro código os carrega: `unknown`).)

| String de wire | O que controla (descrição da fonte; `inferred` pelo nome) |
|---|---|
| `LAST` | Quem vê seu "visto por último" |
| `ONLINE` | Quem vê quando você está online |
| `PROFILE` | Quem vê sua foto de perfil |
| `ABOUT` | Quem vê seu texto de Recado |
| `READRECEIPTS` | Visibilidade de confirmação de leitura |
| `GROUPADD` | Quem pode adicionar você a grupos |
| `CALLADD` | Quem pode ligar para você |
| `STICKERS`, `PIX`, `DEFENSE`, `CHANNELVIEW`, `CHANNELCREATION` | Presentes como literais; semântica `unknown` |
| `MESSAGES` | Quem pode enviar mensagens a você |
| `LINKED_PROFILES` | Visibilidade de vínculo de perfil FB/IG |
| `COVER_PHOTO` | Visibilidade da foto de capa |
| `GROUPCREATION` | Quem pode criar grupos com você |
| `DEPENDENT_ACCOUNT_MESSAGES` | Mensagens em contas gerenciadas |

---

## 5. Android — protocolo de stanza VoIP `<call>`

`found in`. Chamadas usam uma stanza `<call>` personalizada (**não** um IQ), nós construídos via `VoipStanzaChildNode`, enviados como uma `<message>` ao JID do destinatário ou a `@call`. Visão do lado Android da mesma superfície que o §3.4 documenta do lado Web.

### 5.1 Tags filhas

| Tag | Direção | Descrição |
|---|---|---|
| `offer` | saída | Iniciar uma chamada |
| `accept` | saída | Aceitar uma chamada entrante |
| `reject` | saída | Rejeitar uma chamada |
| `terminate` | ambos | Encerrar uma chamada |
| `video` | ambos | Metadados de videochamada |
| `enc_rekey` | ambos | Recriptografar a chave de chamada (para reconexões) |
| `lobby` | ambos | Lobby de chamada (chamadas em grupo) |
| `link_join` | saída | Entrar via link de chamada |
| `link_query` | saída | Consultar info de link de chamada |
| `link_create` | saída | Criar um link de chamada |

### 5.2 Árvore de nó de `offer`

`found in`, mantido completo:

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
    <device-identity>{binary_identity}</device-identity>   ← companion mode only
  </offer>
</call>
```

### 5.3 Campos de `<enc>`

| Campo | Valor | Significado |
|---|---|---|
| `v` | `"2"` | Versão do protocolo Signal |
| `type` | `"pkmsg"` | Mensagem PreKey (primeira mensagem) |
| `type` | `"msg"` | Mensagem normal (subsequente) |
| data | binário | Chave de sessão de chamada criptografada (protobuf `CallMessage`, layout de campos **unknown** aqui) |

### 5.4 Comportamento de `terminate` / `enc_rekey`

`found in` (ramo de fluxo de controle lido do cliente):

- Chamada ativa (`CallState.ACTIVE`) ou conectada → `terminate` enviado **com retry**.
- Chamada de bot, ou estado conectado-solitário → `terminate` enviado **sem retry**.
- `preSendTerminate()` limpa primeiro as stanzas de offer pendentes.
- `enc_rekey`: mecanismo **found in**; o propósito "para reconexões" é a própria leitura da fonte (**inferred**, não re-derivado independentemente aqui). Enviado quando um dispositivo se reconecta no meio de uma chamada — nova chave E2E criptografada especificamente para o dispositivo reconectado. O nó `<enc>` inclui um contador de retry, intervalo **0–4** (`inferred` para a 2.27.2.2: o valor é o atributo `count` parseado como byte em `VoipUtilV2/getRetryCount` ("invalid retry count!"); nenhum limite 0–4 foi visto ali). (2.27.2.2, `found`: o ramo retry/sem-retry de `terminate` em `CallState.ACTIVE`/`CONNECTED_LONELY`/`isBotCall` e `preSendTerminate` ainda estão em `OutgoingSignalingHandler`; as tags `enc_rekey`, `lobby`, `link_join`, `link_query`, `link_create` ainda estão presentes, direções não reverificadas.)

### 5.5 Chamadas de bot (chamadas de Grupo com IA)

`found in`. Quando `callInfo.isBotCall == true`, o payload de offer carrega campos extras: `adType` (tipo de ad-reply externo), `callEntryPoint` (condicionado pela feature flag **24935**; reconfirmado na 2.27.2.2: `OutgoingSignalingHandler` testa `0x6167`, `found`, valor servido `unknown`), `nativeFlowCallButtonPayload`, `deeplinkPayload`.

---

## 6. Infraestrutura de protocolo Android

`found in`.

### 6.1 `VoipStanzaChildNode`

O subsistema de chamadas usa seu próprio tipo de nó em vez do nó de stanza binário padrão (`C12140br`):

```java
VoipStanzaChildNode node = new VoipStanzaChildNode.Builder("enc")
    .addAttribute("v", "2")
    .addAttribute("type", "pkmsg")
    .setData(encryptedBytes)
    .build()
```

`VoipStanzaChildNode.fromProtocolTreeNode(C12140br)` converte entre os dois formatos de nó. (`C12140br` é o id da `2.26.20.8`, não re-resolvido na 2.27.2.2. `VoipStanzaChildNode` + `$Builder` e `ProtocolJniHelper` (`createProtocolTreeNode`/`getAttributes`/`getChildren`/`getData`) ainda existem na 2.27.2.2, `found`.)

### 6.2 `ProtocolJniHelper`

Ponte JNI para manipulação nativa de árvore de protocolo; usada pela pilha de chamadas nativa (`libwhatsapp.so`, `inferred`; alterado na 2.27.2.2: o nome antigo `libwa.so` não é distribuído) para construir stanzas IQ a partir de C++ antes de entregá-las à camada Java/Kotlin.

---

## 7. Inventário de namespace Android — deltas de versão

`found in` (extração estática de literal `xmlns` via `const-string`/`const-string/jumbo` sobre smali). As árvores de nó em §4–§5 permanecem restritas à `2.26.20.8`; esta seção acompanha apenas a superfície de literal de namespace em builds posteriores.

### 7.1 Conjunto de namespace prefixado (`w:`/`urn:xmpp:`/`fb:`) — estável em 30 entre `2.26.37.6` → `2.26.38.10` → `2.26.41.6`; 29 a partir da `2.26.49.6`/`2.27.2.2` (ver §7.5)

`fb:graphql`, `fb:multiway`, `fb:thrift_iq`, `fb:update`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:account`, `urn:xmpp:whatsapp:dirty`, `urn:xmpp:whatsapp:push`, `w:account_defence`, `w:auth:backup:token`, `w:auth:key`, `w:b`, `w:biz`, `w:biz:catalog`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report`, `w:comms`, `w:comms:chat`, `w:g2`, `w:gp2`, `w:interop`, `w:m`, `w:mex`, `w:p`, `w:pay`, `w:profile:picture`, `w:qr`, `w:stats`, `w:sync:app:state`.

Nenhum namespace prefixado adicionado ou removido em nenhuma das três re-checagens (a lista acima é o conjunto de 30 entradas da `2.26.41.6`; `w:biz:p2b_report` não é mais um literal na `2.27.2.2`, §7.5) (`2.26.37.6`→`2.26.38.10`: nenhum adicionado, nenhum removido; `2.26.38.10`→`2.26.41.6`: nenhum adicionado, nenhum removido).

### 7.2 Delta vs. a tabela baseline da `2.26.20.8`

| | Namespaces |
|---|---|
| Novos/previamente não listados, presentes `2.26.37.6`→`2.26.41.6` | `fb:graphql`, `fb:multiway`, `fb:update`, `urn:xmpp:whatsapp:dirty`, `w:account_defence`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report`, `w:gp2`, `w:m`, `w:p`, `w:profile:picture` |
| Listados na `2.26.20.8`, ausentes como literal `2.26.37.6`→`2.26.41.6` | `w:biz:merchant_info`, `w:web` |

Ressalvas para ambas as linhas (`found in` / cautela explícita da fonte, **não** elevada a fato):

- Entradas "novas" podem ter existido na `2.26.20.8` e simplesmente não ter sido enumeradas naquele snapshot da tabela — registradas como "observadas", não "comprovadamente adicionadas".
- A ausência literal é consistente com remoção, mas não prova que o subsistema desapareceu (um namespace pode ser construído por concatenação de string) — a causa é **unknown**, nunca afirmada como remoção.
- Namespaces de palavra simples (`status`, `encrypt`, `usync`, `md`, `passkey`, `notification`, `receipt`, …) verificados como ainda presentes como literais em cada re-checagem; suas contagens de ocorrência são dominadas por reuso de string não relacionado dos mesmos tokens, então o que é registrado é a presença (não a multiplicidade).

### 7.3 Variante Business

`w:biz_utils` é exclusivo do Business, observado na build Business `2.26.37.6` (`WA-Business_2.26.39.3`, uma build exata diferente das builds consumidor `2.26.38.10`/`2.26.41.6`). Se ainda está presente na build Business exata `2.26.38.10` ou `2.26.41.6` é **unknown** (2.27.2.2: presente em 1 arquivo smali da build Business `2.27.2.2` e ausente na build consumidor, `found`) — nenhum pacote `com.whatsapp.w4b` nessas versões exatas estava disponível localmente para checagem. Na `2.26.41.6`, `w:biz_utils` está confirmado ausente (0 ocorrências) no smali **consumidor**, como esperado para um namespace exclusivo do Business — isso não se pronuncia sobre a própria build Business.

### 7.4 Notas de método (`found in`)

Extração: varredura `grep`/`const-string` por todos os diretórios `smali*` da build (`2.26.38.10`: `smali`..`smali_classes12`; `2.26.41.6`: `smali`..`smali_classes13` — um diretório dex mais que a `2.26.38.10`, totalmente varrido). Passagens de classe de caractere estreita (`[A-Za-z0-9:_]`) e ampliada (`[A-Za-z0-9:._-]`) renderam o mesmo conjunto prefixado de 30 namespaces em cada build — nenhum literal perdido pela escolha de classe de caractere. Namespaces construídos por concatenação dinâmica de string estão fora do escopo da extração literal (**unknown** por construção, não afirmado como ausente).

### 7.5 Re-checagem da 2.27.2.2 (consumidor `2.27.2.2`, checagem pontual do Business)

`found in` (varredura `const-string`/`const-string/jumbo` sobre todos os diretórios smali do consumidor; checagens pontuais, não uma re-análise completa).

| Item | Resultado na 2.27.2.2 |
|---|---|
| Conjunto de literais de namespace prefixado | **29** (alterado: 30 → 29). Igual à `2.26.49.6` |
| Removido vs. lista do §7.1 | `w:biz:p2b_report` (0 ocorrências; causa `unknown`, construção dinâmica não excluída) |
| Adicionado vs. lista do §7.1 | nenhum |
| Ainda ausente como literal | `w:biz:merchant_info`, `w:web` (0 ocorrências) |
| Exclusivo do Business | `w:biz_utils`: 0 ocorrências no consumidor, presente na build Business |
| Namespaces simples / strings de consentimento | `status`, `encrypt`, `usync`, `md`, `tos`, `privatestats`, `ctwa_consumer_consent`, `trackable`/`20240306` ainda presentes como literais (apenas nomes) |

Vocabulário derivado do Web (§2–§3) verificado apenas quanto à presença de string no Android; os próprios esquemas Web (194 ops, 15 tags raiz, 29 variantes de notificação, árvores, contagens) não podem ser confirmados nem refutados a partir do APK (`unknown`). Presentes como literais smali (`found`): `link_code_companion_reg`, `companion_hello`, `link_code_pairing_wrapped_companion_ephemeral_pub`, `companion_server_auth_key_pub`, tipos de notificação `account_sync`/`companion_reg_refresh`/`digital_commerce_subscription`/`disappearing_mode`/`mediaretry`/`privacy_token`/`psa`/`server_sync`, vocabulário de recibo (`played-self`, `read-self`, `peer_msg`, `server-error`, `inactive`, `enc_rekey_retry`, `participant_pn`, `participant_username`, `is_lid`), atributos de chamada (`call-creator`, `call-id`, `caller_country_code`, `caller_pn`, `sender_lid`) e filhos `offer_notice`/`group_update`/`preaccept`, tags `live_updates` de newsletter, `w:g2` `add_request`/`phash`, tags de stream. Os filhos de chamada `accept_ack`, `flow_control`, `offer_nack`, `relay_election`, `relay_latency`, `video_state_ack` não estão no smali, mas são strings em libs nativas (`libwhatsapp.so`, mais `libwhatsappmerged.so` para `flow_control`, `librust.so` para `relay_latency`; apenas presença). Nenhuma ocorrência em lugar algum para `w:growth`, `peer_participant_pn`, `web_client`: plausivelmente exclusivos do Web, `inferred` (uma string construída dinamicamente não pode ser excluída).

---

## 8. Relação entre plataformas (Web vs. Android)

Este tópico neste repositório é a metade de origem Web de um par Web/Android documentado: a evidência Android `xmpp-namespaces-android` declara explicitamente que é "a contraparte de origem Android/APK" deste catálogo de origem Web — o mesmo protocolo de wire conceitual (stanzas XMPP binárias sobre um túnel Noise), capturado a partir de duas bases de código de cliente diferentes por dois pipelines diferentes. Pontos de sobreposição direta:

| Superfície | Web (§3.4) | Android (§5) |
|---|---|---|
| Raiz de sinalização de chamada | nó server-push `call`, `__variants` de 24 vias | stanza `<call>`, 10 tags filhas documentadas |
| Etapas de sinalização compartilhadas | `offer`, `accept`, `reject`, `terminate`, `enc_rekey`, metadados de chamada em grupo | `offer`, `accept`, `reject`, `terminate`, `enc_rekey`, `lobby`/chamadas em grupo |
| Pareamento de companheiro | operação IQ `CompanionHello`, `xmlns="md"` (§2.3) | fluxo de registro QR→`<iq xmlns="md">` (§4.9) |

Os dois schemas são **derivados de forma independente, não validados de forma cruzada entre si** — este report não afirma que são byte-idênticos, apenas que documentam o mesmo subsistema a partir de dois ângulos. Além de `call` e `md`, a extensão da sobreposição 1:1 entre o corpus de operações Web (§2) e o catálogo de namespace Android (§4) é **unknown** — não existe um cruzamento sistemático entre os dois corpora na evidência do research archive.

---

## 9. Implicação prática (inferência própria, não uma afirmação da fonte)

**Esta seção é a avaliação da própria fonte do research archive, carregada tal como está — não re-derivada independentemente neste report.** `baron-baileys-v2` (um projeto de implementação de cliente, pausado desde 2026-11-01 conforme convenção do repositório) implementa manualmente codificação/decodificação de nó binário estilo XMPP e tem dependido de dumps de captura ad-hoc para checagens cruzadas pontuais da forma da stanza. A própria visão da fonte do research archive é que o `index.json`/`index.d.ts` do `wa-spec` (origem de §2–§3) é um ajuste materialmente melhor para essa necessidade — sistemático, versionado, tipado por atributo incluindo conjuntos enum resolvidos, atualizado diariamente — embora observando que isso **não pode** substituir uma captura em tempo real: cardinalidade/opcionalidade são inferidas do fluxo de controle do parser, não de uma distribuição de valor amostrada de tráfego real. Este é o conjunto de stanzas do WhatsApp Web especificamente; a sobreposição com o vocabulário de wire do Android (§8) é *esperada*, não verificada independentemente, já que ambos falam o mesmo protocolo XMPP binário tunelado via Noise ao mesmo backend multi-dispositivo.

---

## 10. Namespaces Android não resolvidos

`found in` como constantes de string `xmlns` presentes nas fontes `2.26.20.8`, mas não totalmente analisadas pela fonte. "Propósito provável" é a própria rotulagem da fonte (**inferred**); as formas de requisição/resposta são **unknown**.

| Namespace | Propósito provável (não verificado, inferred) |
|---|---|
| `w:auth:backup:token` | Troca de token de backup de autenticação |
| `w:auth:key` | Operações de chave de autenticação |
| `w:b` | Interno |
| `w:comms` | Comunicações |
| `w:comms:chat` | Alternância de bloqueio de chat (`getChatBlockingStatus`, `updateChatBlockingStatus`) |
| `w:biz` | Recursos de negócio |
| `w:biz:catalog` | Catálogo de negócio |
| `w:biz:merchant_info` | Informações do comerciante |
| `w:qr` | Operações de código QR (separado do `qrCodeScan` do MEX) |
| `urn:xmpp:whatsapp:account` | Operações de conta |
| `urn:xmpp:whatsapp:push` | Tokens de notificação push |
| `urn:xmpp:ping` | Ping de keepalive XMPP |

Todos os 12 ainda estão presentes como literais na `2.26.41.6` (§7.1); nenhum foi resolvido além disso desde o snapshot da `2.26.20.8`. (alterado na 2.27.2.2: 11 dos 12 continuam como literais; `w:biz:merchant_info` está ausente (0 ocorrências, §7.5), causa `unknown`.)

---

## 11. Desconhecidos

Camadas de evidência conforme o próprio contrato `found`/`tested`/`inferred`/`unknown` de cada tópico do research archive (`IMPORTANT.md`). Nada neste report é `tested on` — ambos os tópicos de origem são apenas estáticos.

**Found (lido diretamente da fonte, camada mais forte aqui):**
- Web: corpus estrutural completo de §2–§3 — 194 operações IQ, 15 tags raiz server-push, todas as árvores de nó transcritas, attrs, listas de valor enum, nomes de variante.
- Android: todas as árvores de nó de namespace de §4–§6 (`2.26.20.8`; apenas os itens marcados 2.27.2.2 foram relidos), tags/campos de stanza de chamada, nomes de classe de infraestrutura de protocolo, IDs de feature flag (**3843**, **24935**), e o inventário de literal de namespace do §7 em 5 builds (até a `2.27.2.2`).

**Inferred (a própria leitura do research archive ou deste report, não uma afirmação literal da fonte):**
- O propósito "para reconexões" de `enc_rekey` (§5.4) — o mecanismo é found, o propósito é a própria leitura da fonte Android; o intervalo de retry 0–4 e o vínculo com a flag 3843 (§4.2) também são `inferred` para a 2.27.2.2; as descrições de coleção do SyncD (§4.8), a afirmação de valor de wire de privacidade MEX (§4.10) e a hospedagem nativa por `libwhatsapp.so` (§4.4, §6.2) são `inferred`.
- A coluna "propósito provável" do §10 para namespaces não resolvidos — a própria rotulagem da fonte, não derivada de uma árvore de nó parseada.
- A afirmação de sobreposição entre plataformas do §8 e toda a seção de implicação prática do §9 — explicitamente a própria avaliação do research archive, não uma afirmação da fonte `wa-spec`/Android.
- Entradas de namespace "novas, ou previamente não listadas" no §7.2 — podem ser pré-existentes e meramente não enumeradas antes; registradas como "observadas", não "comprovadamente novas".

**Unknown (evidência ausente, não presumida falsa ou verdadeira):**
- Árvore de resposta `Success` completa para `GetGroupInfo` (§2.4) — presente no `index.json` da fonte, não transcrita no arquivo do research archive.
- Layouts de campo protobuf binário para `<wam>` (§4.4), `CallMessage` (§5.3) e `SyncActionMessage` (§4.9) — a existência do payload é found, os números de campo internos não estão na evidência do research archive.
- Valor servido (vs. definido) das feature flags **3843** e **24935** — controlado pelo servidor, não observável estaticamente. O ponto de condicionamento pela flag 3843 não foi localizado na 2.27.2.2 (§4.2).
- O IQ de relatório de bug `fb:thrift_iq` `type="set"` com tag `105` na 2.27.2.2 (§4.7), a árvore `upi-batch` (§4.3) e o uso no wire dos inteiros de coleção do SyncD (§4.8).
- Paridade de namespace/árvore de nó do WhatsApp Business nas builds exatas `2.26.38.10` e `2.26.41.6` — nenhum APK Business nessas versões exatas estava disponível para as passagens de extração do research archive (§7.3). O Business `2.27.2.2` foi apenas checado pontualmente (`w:biz_utils`, literal `fb:thrift_iq`).
- Se namespaces ausentes como literal (`w:biz:merchant_info`, `w:web` e, desde a `2.26.49.6`, `w:biz:p2b_report`) estão de fato removidos vs. construídos dinamicamente (concatenação de string) — a causa da ausência é explicitamente `unknown` em cada re-checagem (§7.2).
- Mapeamento sistemático 1:1 entre o corpus Smax RPC Web (§2) e o catálogo de namespace Android (§4) além de `call`/`md` — não existe cruzamento na evidência do research archive (§8).
- Se os conjuntos de valor enum do WhatsApp Web `wa-xml` (§2–§3) são catálogos completos ou pisos — a fonte declara explicitamente que apenas valores observados por comparação são capturados, então uma lista `enumValues` resolvida é um piso, não um conjunto garantidamente completo.
