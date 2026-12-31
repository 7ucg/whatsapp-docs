<!-- src-sha1: 3aa0ead75a4702ef1e090330d439be72ed65662d -->
# WhatsApp Extensões de Stanza de Mensagem — Full RE Report
**Versão:** 2.26.35.8 | **Data:** 2026-12-03
**Escopo:** superfície `additionalAttributes`/`additionalNodes` voltada ao chamador em stanzas `<message>`, catálogo de atributos de nível superior, catálogo de nós filhos diretos (`biz`, `meta`, `bot`, `hsm`, `reporting`, nós de criptografia/entrega), inventário estático de 34 handlers, allowlist de suporte a companion, helpers de relay do fork Baileys, estabilidade de vocabulário entre versões até 2.26.47.6

---

## 1. Visão geral

Baileys expõe dois mecanismos de escape de baixo nível em `relayMessage`: `additionalAttributes` estende o conjunto de atributos do elemento `<message>` externo, e `additionalNodes` anexa nós filhos diretos ao lado do conteúdo de mensagem criptografado (`enc`, `participants`, etc.). Ambos são metadados de transporte. Nenhum dos dois é um segundo corpo de mensagem, e nenhum é um mecanismo geral para inventar UI do WhatsApp — o conteúdo real da bolha/feature ainda vem do payload protobuf criptografado; os dados em nível de stanza apenas classificam, roteiam ou autenticam esse conteúdo.

| Entidade | O que é | Dono |
| --- | --- | --- |
| `additionalAttributes` | Pares extra de chave/valor mesclados em `<message id to type ...>` | Chamador (opção `relayMessage` do Baileys) |
| `additionalNodes` | Elementos XML filhos extras anexados depois dos próprios filhos gerados pelo Baileys | Chamador (opção `relayMessage` do Baileys) |
| Interface de handler do Android | `InterfaceC31216Dkn`, 34 classes implementadoras, cada uma lendo um grupo de atributo/nó de uma stanza entrante | Cliente Android (lado de recepção) |
| Allowlist de suporte a companion | Conjunto fixo de `type`s de mensagem aceitos e nomes de tag filho direto | Cliente Android (lado de recepção) |

Um atributo ou nó fornecido pelo chamador só tem efeito se um handler do Android correspondente o ler **e** o payload criptografado que o acompanha concordar com a classificação. Um classificador sem payload correspondente, ou um payload sem classificador correspondente, não produz conteúdo, produz uma rejeição, ou um estado de "mensagem não suportada" — nunca texto renderizado arbitrário.

---

## 2. Base de evidência e método

- **`found` em Android 2.26.35.8**: análise estática via JADX de todas as 34 classes que implementam a interface de handler de stanza de mensagem `InterfaceC31216Dkn`, incluindo métodos recuperados apenas por meio de modos alternativos do decompilador (8 das 34 classes tinham ao menos um método que não decompilou de forma limpa no modo primário; seus campos foram corroborados por métodos vizinhos, bytecode linear, builders ou consumidores downstream — ver §9).
- **`found` no fork Baileys local**: código do lado emissor e receptor em um fork já clonado baseado no WhiskeySockets Baileys `7.0.0-rc13`.
- **`found` em clientes públicos**: código-fonte atual do WhiskeySockets Baileys e do whatsmeow, usado como verificação cruzada independente de protocolo.
- **`tested on`**: apenas extração via scanner e leituras determinísticas em nível de código-fonte. Nenhum envio entre duas contas e nenhum teste de renderização visual foi realizado para este tópico.
- **Reverificação entre versões**: a extração completa dos 34 handlers está fixada ao conjunto de símbolos obfuscados da 2.26.35.8 (`InterfaceC31216Dkn` mais nomes de métodos de acesso fixos) e não sobrevive a um remapeamento ProGuard/R8 entre builds. Passagens posteriores (2.26.45.10, WA Business 2.26.45.7, 2.26.47.6) reverificaram apenas o **vocabulário de literais de string** — nomes de atributos e nós — por meio de `grep` exaustivo sobre a árvore decodificada, não o grafo de handlers/classes em si. Ver §11 para o que essa reverificação encontrou e o que deixou `unknown`.
- Semânticas desconhecidas permanecem desconhecidas em vez de supostas. Em particular, o dispatcher `edit` do Android aceita o valor `3`; nenhum significado confiável para ele foi recuperado em nenhuma passagem.

---

## 3. Posicionamento na stanza

```text
message [id, to, type, ...additionalAttributes]
    enc
    participants
    device-identity
    reporting
    tctoken or cstoken
    ...additionalNodes
```

O conjunto exato de filhos gerados automaticamente depende do tipo de chat, do estado de retry, do modo de criptografia e das capacidades do servidor. Uma mensagem de newsletter é um caso especial: ela carrega `plaintext` e aceita atributos adicionais, mas o branch de newsletter do Baileys inspecionado retorna antes da etapa comum de anexação de `additionalNodes`, então nós fornecidos pelo chamador são descartados silenciosamente nesse branch (específico do fork; ver §10).

Atributos fornecidos pelo chamador são mesclados **depois** que o Baileys gera `id`, `to` e `type`. Um chamador pode, portanto, sobrescrever acidentalmente valores críticos de transporte. Não forneça `id`, `to`, `from`, `t` ou `type` via `additionalAttributes`; use os parâmetros normais do `relayMessage`.

---

## 4. Classes de efeito

| Classe | Significado | Resultado visível direto |
| --- | --- | --- |
| Roteamento | Seleciona um dispositivo, namespace de identidade ou destino de retry | Nenhum |
| Criptografia | Descreve o texto cifrado ou autentica um dispositivo/token | Nenhum |
| Dispatch do parser | Seleciona o decoder para o protobuf criptografado | Nenhum por si só |
| Associação | Relaciona o payload a outra mensagem, thread, poll ou evento | Apenas se o payload e a relação forem válidos |
| Metadados de apresentação | Adiciona contexto confiável de negócio, bot, status ou newsletter | Às vezes, após validação |
| Reporting | Metadados de integridade, abuso, qualidade ou atribuição | Nenhum |
| Marcador de falha | Informa ao receptor que o conteúdo está indisponível ou foi contornado | Pode produzir um placeholder ou rejeição |

---

## 5. Atributos de nível superior

### 5.1 Transporte e ciclo de vida

| Atributo | Produtor ou consumidor | Significado e efeito observado | Orientação ao chamador |
| --- | --- | --- | --- |
| `id` | Baileys e Android | Identificador da stanza e alvo de associação | Reservado; use `messageId` |
| `to` | Baileys e servidor | Chat de destino ou dispositivo de retry | Reservado |
| `from` | Servidor e cliente receptor | Chat/conta de origem | Lado de recepção; não falsificar |
| `type` | Baileys e Android | Classe ampla de stanza: `text`, `media`, `reaction`, `poll`, `event` | Deixe o Baileys derivá-lo; `originalStanzaType` existe para um retry conhecido |
| `t` | Servidor e cliente receptor | Timestamp do servidor/mensagem | Lado de recepção |
| `notify`, `display_name` | Servidor e cliente receptor | Metadados de exibição do remetente | Sem renderização no corpo da mensagem; lado de recepção |
| `count` | Remetente/receptor | Contador de retry ou entrega dependendo do envelope | Gerenciado pela biblioteca |
| `offline` | Parser do Android | Marca um envelope offline | Contabilidade de entrega, sem UI direta |
| `dhash` | Parser do Android | Hash de entrega opaco | Sem UI direta; gerenciado por servidor/cliente |
| `expiration` | Baileys e Android | Duração efêmera em segundos | Baileys o adiciona a partir dos metadados do grupo |
| `eph_setting` | Caminhos de broadcast do Android | Configuração efêmera anexada ao roteamento de broadcast | Gerenciado pela biblioteca |
| `device_fanout` | Baileys | `false` em um retry direcionado um-para-um | Controle de retry, sem UI |
| `server_id` | Parser de newsletter | Identificador de newsletter do lado do servidor | Lado de recepção |
| `sts` | Parser do Android | Metadados opacos de estado/timestamp da stanza | Nenhum renderizador direto isolado |

---

### 5.2 Identidade e endereçamento

| Atributo | Significado | Efeito na recepção | Orientação ao chamador |
| --- | --- | --- | --- |
| `addressing_mode` | Seleciona endereçamento `lid` ou `pn` para um envelope de grupo/broadcast | Controla qual identificador é primário e qual é armazenado como alias | Deixe os metadados do grupo selecioná-lo |
| `participant` | Remetente primário ou participante alvo | Torna-se participante do grupo ou alvo de retry | Use a opção `participant` do Baileys para retries |
| `participant_pn`, `participant_lid`, `participant_username` | Identidade alternativa para o participante | Popula aliases de identidade como `participantAlt` | Não inventar manualmente |
| `sender_pn`, `sender_lid`, `username` | Identidade alternativa do remetente | Resolve migração PN/LID/username | Gerado pelo lado de recepção ou pelo identity-store |
| `peer_recipient_pn`, `peer_recipient_lid`, `peer_recipient_username` | Identidade alternativa do destinatário peer | Resolve o outro lado de um envelope um-para-um ou por dispositivo | Gerado por biblioteca/servidor |
| `recipient` | Destino lógico original durante fanout/retry do próprio dispositivo | Preserva o destino do chat quando `to` é um JID de dispositivo | Baileys o adiciona automaticamente |
| `recipient_pn`, `recipient_lid` | Identidade de destinatário alternativa no fork inspecionado | O decoder Baileys local o mapeia para `remoteJidAlt`; o whatsmeow usa o caminho análogo `peer_recipient_pn`/`peer_recipient_lid` | Nenhum produtor Java do Android 2.26.35.8 foi comprovado; não injetar. **(alterado na 2.26.49.6/2.27.2.2, `found`):** `recipient_pn` tem sim um produtor Android, uma emissão condicional em `SendE2EMessageJob` ao lado de `participant`/`recipient` (um segundo acerto em `X/Eu7` apenas o remove de um mapa de atributos); `recipient_lid` continua sem nenhum (o único literal `recipient_lid` é uma entrada de chamada GraphQL ao lado de `trusted_contact_token`, não um atributo de stanza) |
| `recipient_latest_lid` | Parser de identidade do Android | Fornece o LID mais recente conhecido para migração | Gerado por identity-store/servidor |
| `category` | Categoria de rota da mensagem | `peer` seleciona o caminho de peer-message; envios comuns o omitem | Usar apenas por meio de um helper de operação peer comprovado |
| `is_sender` | Parser do Android | Marcador de direção do remetente | Lado de recepção/gerenciado pela biblioteca |

Esses campos afetam a resolução de identidade, o roteamento de decriptação e as chaves de banco de dados. Eles **não** mudam a aparência de uma mensagem. Um alias errado pode causar atribuição incorreta, chats duplicados, falha de decriptação ou rejeição completa.

---

### 5.3 Mutação e classificação

| Atributo | Valores encontrados | Efeito | Renderização direta |
| --- | --- | --- | --- |
| `edit` | vazio/`0`, `1`, `2`, `3`, `7`, `8` | Seleciona o handler de mutação (`C30299DLn`) | Depende do protobuf associado; metadados por si só não fazem nada |
| `verified_name` | Texto | Metadados legados de nome verificado | Só confiável após validação de negócio |
| `verified_level` | Token de nível | Nível de verificação que acompanha os dados de nome verificado | Pode afetar o estado de negócio verificado, não texto arbitrário na bolha |

**(2.27.2.2, `found`):** o parser `edit` do receptor (`X/Eua`) lê o valor com `parseInt` e ramifica exatamente em `8`, `7`, `3`, `2`, `1`; qualquer outro valor registra `EditInfoMessageStanzaParser/parseAttributes unrecognizededit`. Um atributo vazio significa nenhuma edição; um ramo `0` distinto não foi visto, então o `0` listado acima é o caso vazio/nenhum, não um valor separado (`inferred`).

O remetente Baileys inspecionado emite `edit="1"` para edições, `2` para fixações, `7` para revogação própria e `8` para exclusão por administrador. O Android 2.26.35.8 aceita `3`, mas seu significado é **não resolvido** (`unknown`) — ele não deve ser atribuído por analogia a nenhum dos outros cinco valores.

---

## 6. Nós filhos diretos

### 6.1 Nós de criptografia e entrega

| Nó | Formato ou produtor | Efeito | Renderização |
| --- | --- | --- | --- |
| `enc` | Camada de criptografia do Baileys | Carrega o texto cifrado e metadados de criptografia | Decripta no protobuf de mensagem real |
| `participants` / `to` | Fanout de dispositivo do Baileys | Payloads criptografados por dispositivo e aliases | Nenhuma |
| `device-identity` | Identidade de dispositivo assinada do Baileys | Autentica material de dispositivo em envios iniciais/retry | Nenhuma; dados inválidos podem falhar no processamento |
| `registration` | Exatamente quatro bytes no parser do Android (2.26.35.8) | Material de registro de dispositivo | Nenhuma; comprimento malformado é rejeitado. **(2.27.2.2, `inferred`):** `X/Eur` ainda lê `registration` e verifica o comprimento, mas a constante de largura não foi resolvida, então apenas a verificação, não a largura de 4 bytes, foi reconfirmada |
| `tctoken` | Bytes emitidos pelo servidor, armazenados | Token anti-abuso de contato confiável | Nenhuma |
| `cstoken` | Fallback HMAC do cliente no fork inspecionado | Token anti-abuso de contato frio | Nenhuma |
| `padding` | Preenchimento binário | Preenchimento de tráfego/retry | Nenhuma |
| `unavailable` | Marcador vazio, aceito apenas sem `enc` | Sinaliza conteúdo indisponível | Pode levar a um placeholder de indisponibilidade; `enc` junto com `unavailable` é rejeitado |
| `bypassed` | Marcador vazio | Define a flag de bypass do Android | Nenhum renderizador isolado por si só |

Atributos de `enc` encontrados no Android e no Baileys incluem `v`, `type`, `count`, `mediatype`, `native_flow_name`, `duration`, `decrypt-fail`, `phash`, `state` e `session_type`. Eles descrevem o envelope criptografado e pertencem a `enc`, não a `additionalAttributes`.

---

### 6.2 Nós de classificação e dispatch de parser

| Nó | Significado | Consequência na renderização |
| --- | --- | --- |
| `biz` | Classificador de negócio/native-flow e metadados de negócio | Seleciona um decoder; o protobuf criptografado ainda fornece os botões, lista, produto ou texto reais |
| `meta` | Metadados de associação e feature | Ativa um poll, evento, agendamento, thread, status ou caminho de aplicação correspondente |
| `bot` | Metadados de mensagem de bot | Pode alterar o roteamento/estado de edição do bot; sem conteúdo por si só |
| `hsm` | Classificação de categoria/tag de template | Influencia o processamento e a política de template, não o texto da mensagem |
| `automated` | Marcador de automação | Android registra uma flag; nenhum renderizador de UI separado foi encontrado |
| `multicast` | Marcador de multicast | Android registra o estado de multicast; sem UI separada |
| `url_text`, `url_number` | Marcadores vazios de classificação de URL | Android registra flags; nenhum link ou preview independente é criado |
| `rcat` | Dados binários opacos de categoria | Armazenado como metadado codificado; nenhum renderizador isolado |

---

### 6.3 Nós de confiança, reporting e apresentação

| Nó | Formato | Efeito |
| --- | --- | --- |
| `verified_name` | `v="1"` mais bytes de certificado | Atualiza a identidade de negócio verificado apenas quando a validação de certificado/estado é bem-sucedida |
| `reporting` | `message` aninhado, token de reporting e tag | Reporting de integridade/abuso; sem UI de bolha |
| `plaintext` | Bytes de payload de newsletter | Corpo da mensagem de newsletter; branch de transporte especial não-E2EE |
| `votes`, `vote`, `reaction` | Filhos específicos de newsletter | Tratamento de voto/reação de newsletter |

Não copie `verified_name`, `device-identity`, `registration`, `reporting`, `tctoken` ou `cstoken` de outra mensagem. Seus valores são vinculados a identidade, mensagem ou conta.

---

## 7. Catálogo do nó `biz`

O Android 2.26.35.8 reconhece estas formas de negócio:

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

| Família de payload | Forma de classificador exigida | Efeito |
| --- | --- | --- |
| Pagamento dividido | `biz native_flow_name="split_payment"` | Seleciona a decodificação de pagamento dividido via native-flow |
| Lista de produtos | `biz/list type="product_list"` | Seleciona a decodificação de lista de produtos |
| Detalhes do pedido | `biz native_flow_name="order_details"` | Seleciona a decodificação de detalhes do pedido |
| Mensagem multi-produto | `biz/interactive type="native_flow" v="1"/native_flow name="mpm"` | Seleciona o decoder native-flow de MPM |
| Native flow genérico | Mesma forma `interactive` aninhada com o nome de flow real do payload | Valida e seleciona o decoder correspondente |

O nome do flow na stanza deve concordar com a mensagem criptografada. Adicionar um nó `biz` do tipo `quick_reply`, `mpm` ou outro em torno de dados protobuf não relacionados não converte esses dados em uma mensagem interativa; o handler de native-flow do Android (`C30285DLz`) compara a classificação do envelope e do payload, e uma discrepância pode produzir conteúdo não suportado ou falha de parsing.

Outros campos de `biz` são metadados, não conteúdo:

- `campaign_id` (`C23919Agy`) associa uma campanha premium/de negócio.
- `notification_cta` (`C30280DKu`) seleciona uma classificação de call-to-action de notificação.
- `privacy_mode_ts`, `host_storage`, `actual_actors` (`DL1`) descrevem atores de privacidade/armazenamento de negócio.
- `quality_control` (`C30290DLe`) fornece metadados de análise de decisão sem renderizador de bolha direto.
- `biz_bot="1"` (`C76953au`), junto com contexto de bot válido, pode disparar uma mensagem de sistema de educação sobre bot de negócio. Não é uma forma genérica de exibir texto arbitrário.

O fork Baileys local atualmente injeta um nó de negócio `quick_reply` para formas amplas de wrapper/mensagem especial e adiciona filhos classificadores `buttons`, `buttons_response`, `interactive_response`, `list` ou `list_response`. **Esse comportamento não foi encontrado no Baileys público atual e é específico do fork** — não o trate como um requisito universal do WhatsApp.

---

## 8. Catálogo do nó `meta`

| Forma | Valores encontrados | Propósito e efeito |
| --- | --- | --- |
| `meta polltype="..."` | `creation`, `vote`, `edit`, `add_option` | Seleciona a operação de poll (`C30282DKw`); o protobuf de poll correspondente é obrigatório |
| `meta event_type="..."` | `creation`, `edit` | Seleciona a operação de evento (`C30281DKv`); o protobuf de evento correspondente é obrigatório |
| `meta appdata="..."` | `default`, `group_history`, `member_tag`, outros podem ser definidos pelo servidor | Roteia um handler específico de aplicação (`C30287DLb`) |
| `meta tag_reason="user_update" appdata="member_tag"` | Forma exata do helper do remetente | Classificação de atualização de rótulo de membro |
| `meta type="scheduled_message" st="seconds"/key rkid="id"` | Formas de agendamento e desagendamento | Carrega metadados de agendamento de revelação condicional (`C30293DLh`); chave/conteúdo devem corresponder ao payload agendado |
| `meta content_type="..."` | Token de classificação servidor/cliente | Armazena classificação de conteúdo (`C30295DLj`); sem UI de corpo |
| `meta origin="..."` | `ctwa`, `group_status`, `general` | Registra a proveniência da mensagem (`C76943at`) |
| `meta capi="true"` | Booleano | Marcador de origem CAPI (`C30286DLa`) |
| `meta target_id`, `target_sender_jid`, `target_chat_jid`, `from` | Identificadores de mensagem/chat | Associação e roteamento de bot/CoEx |
| `meta thread_msg_id`, `thread_msg_sender_jid` | Identificadores de mensagem | Metadados de associação de thread/resposta (`DLY`) |
| `meta is_status_mention="true"` | Booleano | Classificação de menção em status (`DL2`) |
| `meta is_group_status_mention="true"` | Booleano | Classificação de menção em status de grupo |
| `meta status_setting` | `denylist`, `allowlist`, `closefriends`, `contacts`, `customlist` | Classificação de audiência de status (`DL4`) |
| `meta status_mentioned` | Booleano/token | Marca o estado de menção em status |
| `meta/mentioned_users/to jid="..."` | Lista de JIDs | Destinatários mencionados em status |
| `meta/mention_source/to jid="..."` | Lista de JIDs | Origem da menção em status |
| `meta sender_country_code`, `sender_account_kind` | Classificação do remetente | Metadados de identidade/telemetria |
| `meta is_group_status`, `read` | Booleano/token | Metadados de status de grupo e estado de leitura |
| `meta tm_csat_exp_ts`, `tm_csat_cooldown` | Segundos decimais | Expiração/cooldown de satisfação do cliente (`C30283DKx`) |
| `meta is_wamo_sub="true"`, `original_msg_t`, `msg_edit_t` | Metadados de newsletter | Contabilidade de assinatura/edição de newsletter |
| `meta/admin_profile` | `id`, `name` aninhado, `picture` aninhado com `direct_path`/`id` | Metadados de apresentação de administrador de newsletter |
| `meta/paid_partnership`, `meta/ai_content` | Metadados vazios ou definidos pelo servidor | Rótulos/classificação de newsletter |
| `meta message_association_type` | Enum/token de associação | Classifica a relação com outra mensagem |

O nó de agendamento não é um simples interruptor de timer: sua chave de revelação, identificador de chave, `conditionalRevealMessage` criptografado, evento de revelação do servidor e timestamps formam um único protocolo. Use o helper de mensagem agendada do fork em vez de anexar este nó manualmente.

**`meta deprecated_lid_session` — removido (inline version tag, found in 2.26.35.8, confirmed removed by 2.26.45.10, found):** esta flag legada de compatibilidade de sessão LID estava presente (`found`) na 2.26.35.8 e ainda presente na 2.26.41.6. Ela não foi encontrada como literal de string exato no Android 2.26.45.10 ou no WA Business 2.26.45.7, confirmado por um grep exaustivo sem distinção entre maiúsculas/minúsculas (incluindo toda variante plausível, `lid_session`/`lidsession`) em toda a árvore decodificada de ambos os builds (`smali*/`, `res/`, `assets/`), com zero ocorrências. As únicas quase-coincidências são um campo protobuf não relacionado (`is_syncd_pure_lid_session`, `LX/L9G;`, número de campo 2) e falsos positivos de regex (`isValidSession` etc.). Reconfirmado novamente na 2.26.47.6 em duas árvores de decodificação independentes (smali do apktool e uma árvore completa de código-fonte Java do jadx), descartando um falso negativo específico de smali. **`found`**: o literal está ausente na 2.26.45.10, 2.26.45.7 e 2.26.47.6. **`inferred`**: isto é uma retirada genuína da flag transitória de compatibilidade de migração PN→LID, não uma renomeação — nenhum candidato sucessor construído por concatenação ou classe adjacente renomeada foi encontrado em nenhuma passagem. Ver §11 para a trilha completa entre versões.

---

## 9. `bot`, `hsm` e `reporting`

Metadados de bot atuais entre clientes incluem `edit`, `edit_target_id` e `sender_timestamp_ms` no filho `bot`. O Android adicionalmente roteia mensagens de categoria peer e WASA por caminhos especializados (`C30284DKy`) e pode usar campos `meta target_*`. Esses campos não criam renderização de Meta AI sem um payload de bot válido e identidade de bot aceita.

`hsm` aceita estas classificações no Android 2.26.35.8 (`C30289DLd`):

- `category`: `OTP`, `TRANSACTIONAL`, `NON_TRANSACTIONAL`, `OTHER`;
- `tag`: `AUTHENTICATION`, `UTILITY`, `MARKETING`.

`reporting` tem esta estrutura observada (lida por `C30291DLf`; `C30298DLm` lê separadamente a flag `multicast` mais uma segunda superfície `reporting`):

```text
reporting
    message [id]
        reporting_token [v] <binary token>
        reporting_tag <binary tag>
```

A tag é obrigatória pelo parser do Android. O Baileys deriva tokens de reporting a partir do segredo de mensagem real e da mensagem serializada quando aplicável — bytes de placeholder escritos manualmente não são equivalentes.

---

## 10. Inventário de handlers (mapa estático da 2.26.35.8)

34 classes implementam `InterfaceC31216Dkn`. Nomes obfuscados são específicos de versão e não são nomes de protocolo; não se espera que sobrevivam a outros builds (confirmado no §11 — a própria interface não pôde ser relocalizada na 2.26.45.10 ou na 2.26.47.6).

| Handler | Superfície lida | Papel observado | Conclusão sobre renderização |
| --- | --- | --- | --- |
| `C23918Agx` | `enc duration` | Duração/encerramento de live location | Afeta o estado de live location após a decriptação, não é uma UI apenas de stanza |
| `C23919Agy` | `biz campaign_id` | Associação de campanha premium/de negócio | Nenhum renderizador direto encontrado |
| `C23920Agz` | `verified_name`, `verified_level` de nível superior; certificado `verified_name v` | Processamento de identidade de negócio verificado | Pode afetar a apresentação de negócio confiável apenas após validação |
| `C23925Ah4` | `server_id`, `edit`, `plaintext` de newsletter, votos/reação e `meta` de newsletter | Mensagem de newsletter, edição e metadados de administrador | Pode afetar o corpo e os rótulos da newsletter; caminho de transporte especial |
| `C30280DKu` | `biz notification_cta` | Classificação de CTA de notificação | O comportamento do CTA exige payload/contexto correspondente |
| `C30281DKv` | `meta event_type` | Classificador de operação de evento | Protobuf de evento correspondente é obrigatório |
| `C30282DKw` | `meta polltype` | Classificador de criação/voto/edição/add-option de poll | Protobuf de poll correspondente é obrigatório; envelope de voto inválido é rejeitado |
| `C30283DKx` | `meta tm_csat_exp_ts`, `tm_csat_cooldown` | Expiração/cooldown de satisfação do cliente | Sem UI de bolha de mensagem |
| `C30284DKy` | `category=peer`; metadados de alvo de bot/CoEx; verificações `enc type=msmsg` | Roteamento de bot e peer-message | A renderização de bot exige payload de bot válido e identidade |
| `C30285DKz` | `biz`, classificador de native-flow aninhado, botões/lista e `hsm` | Seleção de decoder de native-flow/negócio e validação de consistência | O classificador por si só não cria UI; uma discrepância pode falhar |
| `C30286DLa` | `meta capi` | Flag de origem CAPI | Sem UI direta |
| `C30287DLb` | `meta appdata` | Classificação específica de aplicação | Depende do handler de aplicação correspondente |
| `C30288DLc` | Nenhum campo analisado recuperado | Handler no-op neste build | Nada encontrado |
| `C30289DLd` | `hsm category`, `tag` | Classificação de política/categoria de template | Sem conteúdo no corpo |
| `C30290DLe` | `biz/quality_control` e `decision_source` | Metadados de decisão de qualidade/marketing | Sem UI direta |
| `C30291DLf` | `reporting/message/reporting_token/reporting_tag` | Validação/armazenamento de token de reporting | Sem UI direta |
| `C30292DLg` | `type` de mensagem e allowlist de filho direto | Verificação de suporte a companion | Filho/tipo desconhecido pode se tornar não suportado |
| `C30293DLh` | `meta` agendado `type`, `st`, `key rkid` | Metadados de agendamento de revelação condicional | Funciona apenas com payload agendado criptografado correspondente e revelação do servidor |
| `C30294DLi` | `offline`, `dhash`, `bypassed`, `registration`, `device-identity` | Entrega, registro e identidade de dispositivo | Sem UI de conteúdo; registro malformado é rejeitado |
| `C30295DLj` | `meta content_type` | Classificação de conteúdo | Nenhuma UI direta isolada |
| `C30296DLk` | `unavailable` versus `enc` | Validação de conteúdo indisponível | Pode selecionar placeholder; `enc` e `unavailable` simultâneos é inválido |
| `C30297DLl` | Atributos de identidade PN/LID/username e metadados do remetente | Resolução de namespace de identidade e alias | Sem UI; afeta atribuição, decriptação e chaves de armazenamento |
| `C30298DLm` | `multicast`, `reporting` | Flag de multicast e parser de reporting | Sem UI direta |
| `C30299DLn` | `edit` de nível superior | Dispatch de mutação para os valores `0`, `1`, `2`, `3`, `7`, `8` | Depende do payload; o valor `3` permanece não resolvido |
| `C76933as` | `expiration` de nível superior | Expiração efêmera | Afeta o tempo de vida da mensagem |
| `C76943at` | `meta origin` | Proveniência CTWA/status de grupo/geral | Sem UI autônoma |
| `C76953au` | `biz biz_bot=1`, chat alvo | Estado de educação sobre bot de negócio | Pode inserir uma mensagem de sistema de educação sobre bot de negócio |
| `DL0` | `eph_setting` de broadcast, `enc count`, aliases por destinatário | Fanout de dispositivo de broadcast | Sem UI direta |
| `DL1` | `biz privacy_mode_ts`, `host_storage`, `actual_actors` | Metadados de ator de privacidade/armazenamento de negócio | Sem UI direta |
| `DL2` | flags de menção em status | Validação de menção em status/status de grupo | Afeta o comportamento de menção em status com um payload de status válido |
| `DL3` | `rcat` binário | Armazenamento de categoria opaco | Nenhum renderizador isolado |
| `DL4` | audiência de status, usuários mencionados e origem da menção | Roteamento de audiência/menção de status | Pode afetar a visibilidade do status e a semântica de menção |
| `DLY` | ID de mensagem de thread e JID do remetente | Associação de thread | Pode agrupar/associar uma mensagem válida em superfícies de suporte |
| `DLZ` | `url_text`, `url_number` | Flags de classificação de URL | Nenhum link ou preview é criado sem conteúdo com URL |

### 10.1 Allowlist de suporte a companion

O verificador recuperado (`C30292DLg`) aceita os tipos de mensagem `text`, `media`, `reaction`, `poll` e `event`, e os filhos diretos `enc`, `device-identity`, `verified_name`, `url_text`, `url_number`, `padding`, `biz`, `meta`, `automated`, `multicast`, `rcat`, `reporting`, `bot`, `hsm` e `registration`. `participants` e `unavailable` são processados em caminhos dedicados em vez desta allowlist plana. Mensagens de newsletter têm seus próprios caminhos de `plaintext`, voto e reação.

### 10.2 Limites do decompilador

Oito handlers contêm ao menos um método que não decompilou de forma limpa nos modos disponíveis do JADX: `C23919Agy`, `C23925Ah4`, `C30283DKx`, `C30284DKy`, `C30289DLd`, `C30291DLf`, `C30292DLg` e `C30297DLl`. Seus campos documentados foram corroborados por métodos vizinhos, saída de bytecode linear, builders ou consumidores downstream — nenhuma branch ausente é apresentada aqui como comprovadamente inexistente.

---

## 11. Estabilidade de vocabulário entre versões (2.26.45.10, WA Business 2.26.45.7, 2.26.47.6, 2.26.49.6, 2.27.2.2)

**Inline version tag — 2.26.45.10/2.26.45.7/2.26.47.6, found/inferred/unknown mix.** A extração dos 34 handlers acima não é re-derivável sem reexecutar o extrator contra um conjunto de símbolos renomeado, o que exige uma árvore de fontes jadx mais completa do que o tooling deste tópico permite em uma única passagem. O que segue é uma reverificação **apenas de vocabulário**: cada literal de string de atributo/nó em §5–§10 foi submetido a grep diretamente contra a árvore smali decodificada (`grep -rl` sobre `smali*/`) para cada build posterior.

| Build | Método | Resultado |
| --- | --- | --- |
| 2.26.45.10 | grep de literal smali, todo termo do catálogo | Todos presentes (`found`), nenhuma remoção exceto `deprecated_lid_session` (ver §8) |
| 2.26.45.7 (WA Business) | Mesmo grep negativo exaustivo apenas para `deprecated_lid_session` | Ausente, igual à 2.26.45.10 (`found`) |
| 2.26.47.6 | Grep smali repetido + árvore completa de código-fonte Java do jadx (primeira versão em que uma árvore jadx completa esteve disponível) | Todos presentes (`found`), ausência de `deprecated_lid_session` reconfirmada em ambas as árvores (`found`) |
| 2.26.49.6 | `grep -rF` em smali, apenas consumidor | Todos os termos verificados presentes (`found`); `deprecated_lid_session`/`deprecated_lid` continuam ausentes; produtor de stanza de `recipient_pn` localizado (ver §5.2) |
| 2.27.2.2 (consumidor; Business não consultado) | `grep -rlF` de literal exato em smali mais leitura dos métodos de parser/produtor nomeados | Atributos de transporte/identidade, `biz`, `meta`, `status_setting`, `hsm`, `reporting`, filho `bot` (`edit_target_id`, `sender_timestamp_ms`) e marcadores de entrega, todos presentes (`found`); `deprecated_lid_session` e `deprecated_lid` ausentes (`found`, a leitura de retirada continua `inferred`) |

Nota de metodologia (`found`, ressalva): executar a mesma busca de literal entre aspas contra uma árvore Java do jadx isoladamente dá falsos resultados de "não encontrado" para aproximadamente metade dos termos do catálogo (por exemplo, `target_sender_jid`, `thread_msg_id`, `biz_bot`, `padding`) — constantes de string longas ou divididas pelo obfuscador nem sempre se reconstroem como um único literal entre aspas no Java decompilado da mesma forma que no smali. O método `grep -rl` em smali é o confiável para verificações de presença de literal nessas passagens; o jadx é melhor usado para contexto de classe/campo, que foi como o decoy `deprecated_lid_session` (`is_syncd_pure_lid_session`, um campo/pref key de estado de sincronização protobuf não relacionado) foi confirmado como não relacionado.

### 11.1 Adições da 2.27.2.2 (consumidor, estático, nada `tested`)

- **Os ids de classe dos parsers rotacionaram de novo (`found`).** Os parsers de stanza agora ficam em `smali_classes8/X/`. Re-resolvidos por handle de string, válidos apenas para este build: parser `edit` `Eua` (log `unrecognizededit`), leitor `hsm` `EuM` (categoria `OTP`/`TRANSACTIONAL`/`NON_TRANSACTIONAL`/`OTHER`, tag `AUTHENTICATION`/`UTILITY`/`MARKETING`, inalterado), leitor `interactive`/`native_flow` `Eu5` (`type=native_flow`, `v`, `name`), `quality_control` `EuN`, rejeição de `<enc>`+`<unavailable>` `EuW` (log `Received <enc> and <unavailable> in same message stanza`), `notification_cta` `EtQ`, `tm_csat_exp_ts` `EtV`, `user_update` `Eo7`, `registration` `Eur`. Os nomes `C302xxDLx` em §5-§10 são exclusivos da 2.26.35.8 e não foram mapeados um a um para estes.
- **Nenhum delta no nível da stanza.** O delta de proto nominalmente atribuído a este tópico, a nova mensagem de nível superior `V7E` (gêmea Business `KOL`), não é um payload de stanza: é o payload local em disco de posts de status agendados (classe e 7 campos `found`: `content` `Message`, `audience` `StatusPrivacyAction`, `recipientLid`, `payloadVersion`, `statusMentions`, `pairedContent`, `linkPreviewFavicon`; papel `inferred`). Persistido por `X/TS4` (`ScheduledStatusFileStore`), tabela `scheduled_status_send`; é lido e escrito apenas por esse store e nunca é enviado como está. Seu eventual post na rede pertence ao caminho de status/broadcast, não a este catálogo. `V7E.recipientLid` não tem relação com o atributo de stanza `recipient_lid`. Nenhum novo literal de atributo de stanza ou de nó filho é atribuível a ele (`inferred`).
- Mudanças de proto em outros lugares (37 classes alteradas no diff 2.26.49.6 para 2.27.2.2) não foram mapeadas por classe para payloads de enquete/evento/interativos: `unknown`.

**`unknown` após todas as passagens:**
- O nome atual (pós-2.26.35.8) de `InterfaceC31216Dkn` e seus 34 implementadores — não relocalizado na 2.26.45.10, na 2.26.47.6 ou na 2.27.2.2 (o literal `InterfaceC31216Dkn` tem zero acertos em smali na 2.27.2.2); encontrá-lo exigiria primeiro o nome da interface para delimitar uma decompilação jadx, um problema de ovo e galinha que nenhuma passagem resolveu.
- Se algum vocabulário *novo* de atributo/nó foi introduzido após a 2.26.35.8 (ainda verdadeiro na 2.27.2.2) — cada passagem de reverificação checou apenas a presença contínua dos termos existentes do catálogo, não um escaneamento de descoberta por literais recém-adicionados.
- Se o valor de `deprecated_lid_session` agora trafega por um mecanismo totalmente diferente (por exemplo, um código enum numérico em vez de uma chave de string) em vez de ter sido simplesmente removido — nenhuma evidência positiva para esta alternativa foi encontrada, mas ela também não foi descartada.

---

## 12. Dados automáticos versus fornecidos pelo chamador

| Dado | Dono normal |
| --- | --- |
| `id`, `to`, `type`, `participant`, `recipient`, `device_fanout` | Lógica de relay/retry do Baileys |
| `addressing_mode`, `expiration` | Metadados de grupo e Baileys |
| `enc`, `participants`, `device-identity` | Camada de criptografia/sessão do Baileys |
| `reporting` | Helper de reporting de segredo de mensagem do Baileys |
| `tctoken`, `cstoken` | Armazéns de token de auth-state e helper de token |
| Aliases PN/LID | Mapeamento de identidade, remetente/servidor e fanout de dispositivo |
| `edit`, `meta` de poll/evento | Helper de envio/mutação de alto nível |
| Classificador `biz` de negócio | Gerador de mensagem pareado com seu payload protobuf |
| `additionalAttributes` ou `additionalNodes` arbitrários | Chamador, apenas para um caminho de alto nível documentado como ausente |

A regra mais segura é usar um método Baileys de alto nível quando existir um. Extensões de baixo nível são apropriadas apenas quando o payload completo, a classificação e o contrato do receptor foram rastreados juntos.

---

## 13. Implementação no Baileys (fork local)

O fork já clonado (baseado no WhiskeySockets Baileys `7.0.0-rc13`) expõe uma guarda mais um conjunto de helpers wrapper finos em torno de `relayMessage`. Todos os nomes de atributo reservados são rejeitados antes da stanza ser construída, e todo valor de `additionalAttributes` deve ser uma string:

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

Helpers wrapper tipados construídos sobre `relayWithStanzaExtensions` no fork (`relayPollCreation`, `relayEventCreation`, `relayClassifiedMutation`, `relayNativeFlow`, `relayProductList`, `relaySplitPayment`, `relayOrderDetails`, `relayMultiProductMessage`, `relayThreadMessage`, `relayOriginClassifiedMessage`, `relayHsmClassifiedMessage`) constroem cada um exatamente uma das formas de classificador de §7–§8 e validam argumentos semelhantes a enum (código `edit`, `origin`, categoria/tag de `hsm`) contra os conjuntos de valores conhecidos antes de chamar adiante. Código-fonte completo: `baileys-examples.js` no diretório `Protocols/message-stanza-extensions/` do research archive (interno ao fork; não enviado ao Baileys público).

### 13.1 Orientação ao chamador / uso indevido

| Uso indevido | Consequência | Correção |
| --- | --- | --- |
| Passar atributos `id`/`to`/`type`/`participant`/alias via `additionalAttributes` | Rejeitado por `assertCallerAttributes` no fork; em um cliente sem essa guarda, sobrescreve silenciosamente valores de transporte | Usar os parâmetros normais do `relayMessage` |
| Anexar um classificador `biz` sem o payload protobuf correspondente | Discrepância de decoder; conteúdo não suportado ou falha de parsing | Parear classificador e payload juntos, como fazem os helpers wrapper tipados |
| Definir `polltype`/`event_type`/`edit` sem um protobuf de mutação | Nenhuma UI é criada | Usar o helper tipado do fork, nunca uma entrada `additionalNodes` nua |
| Copiar `device-identity`, `registration`, `reporting`, `tctoken`, `cstoken` ou `verified_name` de outra mensagem | A validação vinculada a identidade, mensagem ou conta falha | Regenerar por mensagem/conta; nunca reutilizar |
| Depender de `additionalNodes` em um relay de newsletter neste fork | Nós descartados silenciosamente (a branch retorna antes da etapa de anexação) | Tratar envios de newsletter como um caminho de código separado, não com `additionalNodes` |
| Atribuir `edit="3"` por analogia a `1`/`2`/`7`/`8` | Comportamento do Android desconhecido — não reproduzido por nenhum remetente Baileys/whatsmeow conhecido | Não enviar `edit="3"`; seu significado não está resolvido |

---

## 14. Modos de falha

| Sintoma | Causa | Correção |
| --- | --- | --- |
| Confirmações/retries/associações quebram | O chamador sobrescreveu `id`, `to` ou `type` via `additionalAttributes` | Nunca definir esses valores; usar os próprios parâmetros do `relayMessage` |
| Namespace de identidade errado selecionado, entradas de chat duplicadas ou mal atribuídas | Atributos de alias PN/LID inventados | Usar apenas aliases que a camada de identidade/servidor realmente produziu |
| Mensagem decodificada com o decoder errado | Nome de flow `biz` discorda do protobuf criptografado | Manter classificador e payload sincronizados (usar o helper tipado) |
| Nenhuma UI aparece apesar de um classificador `meta`/`biz` | `polltype`, `event_type` ou `edit` enviado sem o protobuf de mutação exigido | Fornecer o payload correspondente, não apenas metadados |
| Envio falha na validação de assinatura/segredo/identidade | Nó binário autenticado (`device-identity`, `reporting`, nós de token) copiado de outra mensagem | Regenerar o nó para a mensagem/conta atual |
| Mensagem classificada como "não suportada" pela lógica de suporte a companion | Filho direto ou `type` desconhecido fora da allowlist (§10.1) | Usar apenas filhos/tipos da allowlist recuperada |
| Envio de newsletter não tem nenhum nó do chamador aplicado | A branch de newsletter do Baileys inspecionado retorna antes da etapa comum de anexação de `additionalNodes` | Não depender de `additionalNodes` para relays de newsletter neste fork |

---

## 15. Distinções-chave

- `additionalAttributes`/`additionalNodes` são **metadados de transporte**, não um segundo corpo de mensagem. O protobuf criptografado dentro de `enc` é sempre a fonte real do conteúdo; os dados em nível de stanza apenas classificam, roteiam ou autenticam.
- Um classificador `biz`/`meta`/`hsm` sem um payload correspondente não equivale a "a feature que ele nomeia" — na melhor das hipóteses é ignorado, na pior causa uma discrepância de decoder ou um estado de mensagem não suportada.
- Atributos configuráveis pelo chamador (§5) são diferentes em natureza de atributos apenas do lado de recepção (`from`, `t`, `notify`, `display_name`, etc.) — estes últimos nunca devem ser definidos por um remetente.
- O comportamento de injeção de classificador de botão/`quick_reply` do fork (§7) é **específico do fork**, não encontrado no Baileys público atual nem no próprio catálogo de classificadores do Android como mecanismo genérico — não generalizar para outros tipos de mensagem.
- A estabilidade de vocabulário (§11) não é a mesma afirmação que estabilidade de handler/classe: os literais de string sobreviverem entre builds não diz nada sobre se a mesma estrutura de 34 classes, ou algo semelhante a ela, ainda existe em builds posteriores.

---

## 16. Fluxo de ponta a ponta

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

## Desconhecidos

Os níveis de evidência seguem o próprio contrato `found`/`tested`/`inferred`/`unknown` do research archive (`IMPORTANT.md`). Nada neste relatório é `tested on` além de extração via scanner e leituras determinísticas de código-fonte — nenhum envio entre duas contas, nenhum teste de renderização visual, em nenhuma passagem.

**Found (análise estática JADX/smali, o nível mais forte aqui):**
- O catálogo completo de atributos/nós de §5–§10 e o mapa de 34 handlers, delimitado ao Android 2.26.35.8.
- A allowlist de suporte a companion e a lista de handlers limitados pelo decompilador (§10.1–§10.2).
- Presença de vocabulário (nenhuma remoção além de uma) até a 2.26.45.10, 2.26.45.7, 2.26.47.6, 2.26.49.6 e consumidor 2.27.2.2 (§11).
- Ausência de `deprecated_lid_session` na 2.26.45.10, 2.26.45.7, 2.26.47.6, 2.26.49.6 e consumidor 2.27.2.2 (grep exaustivo; árvores smali e jadx até a 2.26.47.6).
- A guarda de atributo reservado do fork e os helpers de relay tipados (§13).

**Inferred (leitura do próprio research archive, não uma afirmação literal da fonte):**
- A ausência de `deprecated_lid_session` ser uma retirada de feature genuína em vez de uma renomeação ou técnica de ocultação (§8, §11) — baseado em uma busca negativa exaustiva e no nome autodescritivo do atributo, não em um commit de migração ou entrada de changelog encontrado.
- As colunas de conclusão sobre renderização ao longo de §10 ("nenhum renderizador isolado", "nenhuma UI direta") — elas descrevem o que *não foi encontrado* na análise estática, não um negativo comprovado por teste dinâmico.

**Unknown (evidência ausente, não assumida como falsa ou verdadeira):**
- O significado de `edit="3"` (§5.3, §13.1) — aceito pelo parser do Android (reconfirmado na 2.27.2.2), nenhuma semântica confiável recuperada em nenhuma passagem.
- O nome obfuscado atual (pós-2.26.35.8) de `InterfaceC31216Dkn` e seus 34 implementadores (§10, §11) — não relocalizado na 2.26.45.10 ou na 2.26.47.6.
- Se algum vocabulário de atributo/nó foi *adicionado* após a 2.26.35.8 — todas as passagens de reverificação checaram apenas a presença contínua de termos existentes, não uma descoberta nova.
- Se a funcionalidade de `deprecated_lid_session` migrou para uma codificação diferente (por exemplo, numérica) em vez de ter sido removida (§11) — nenhuma evidência encontrada em nenhum dos sentidos.
- A largura de 4 bytes de `registration` e o build Business 2.27.2.2 para este tópico (não reverificados na 2.27.2.2).
- Comportamento real do lado do servidor para qualquer combinação de classificador/payload — todos os achados são estáticos; nenhum tráfego foi interceptado e nenhum envio entre duas contas foi realizado.
