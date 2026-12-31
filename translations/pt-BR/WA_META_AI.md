<!-- src-sha1: 1820ab6020c0d3ef5f4612afd8373e12b635c8ad -->
# WhatsApp Meta AI — Full RE Report
**Versão:** 2.26.41.6 | **Data:** 2026-10-17
**Escopo:** Internals do Meta AI — JIDs, roteamento, campos proto, requisições de metadados Hatch ("Hatch metadata"), renderização de respostas, por que o Baileys falha, correção

---

## 1. O que o Meta AI é (tecnicamente)

Meta AI é um contato bot endereçado por JIDs de bot especiais (servidor `bot`), com campos proto específicos de bot nos tipos normais de mensagem e um canal de requisição JSON separado ("Hatch metadata") carregado em um `ProtocolMessage`. Todas as afirmações são análise estática do APK decompilado. Camada: **found** = lido no código, **inferred** = deduzido do código, **unknown** = não resolvido.

Nomes neste relatório que estavam obfuscados em 2.26.26.4 (`C1A2`, `B2Y`, `B2C`, `Azz`, `C26654Bv8`) foram re-resolvidos a partir de âncoras estáveis; eles não existem sob esses nomes na 2.26.41.6.

Nota 2.27.2.2: os ids obfuscados rotacionaram de novo. Este relatório mantém seus ids da 2.26.41.6; todo id re-resolvido para a 2.27.2.2 está listado em 13.1 e marcado inline. A versão do cabeçalho não foi alterada: as seções não re-verificadas contra a 2.27.2.2 estão listadas em 13.6.

| Entidade | Nome em 2.26.41.6 | Papel |
|--------|----------------|------|
| BotJid | `C24770wv` | classe de JID, servidor `"bot"`, tipo 26, string numérica de 1-20 caracteres, sem zero à esquerda |
| Constantes de JID de bot | `AbstractC34361Xw` | constantes e conjuntos de Hatch / Fallback / LID |
| Mapeamento de JID | `AbstractC24760wu` | mapeamento bot ↔ LID, conversão do destino de saída |
| Gating | `C39311it` | controle por feature-flag por JID (`A0E(Jid)`) |
| Gerenciador de requisição Hatch | `HF1` (`HatchMetadataRequestManager`) | requisições JSON, mapa de pendências |
| Construtor de proto Hatch | `Hf6` | constrói `ProtocolMessage.aiMetadataOperation` |
| Message | `C30628DTw` | proto `Message` |
| WebMessageInfo | `C30626DTu` | proto `WebMessageInfo` |
| ProtocolMessage | `BD3` | proto `ProtocolMessage` |
| MessageContextInfo | `C30624DTs` | contém `botMetadata` |
| BotMetadata | `C30615DTj` | metadados de bot por mensagem |
| Registro de perfil de bot | `C199348dm` | nome, descrição, string do ID de persona, thumb |

---

## 2. JIDs do Meta AI

### 2.1 JIDs encontrados no código

| Constante | Classe | Papel | Camada |
|----------|-------|------|------|
| `1807055946647697` | `C24770wv` (`bot`) via `AbstractC34361Xw.A00` | **Hatch**, primário. Perfil padrão construído em `C223219iv` a partir do payload da flag **26190** | found |
| `1807055946647698` | `C24770wv` (`bot`) via `AbstractC34361Xw.A01` | Fallback. Controlado pela flag 27083 (mudou na 2.27.2.2: sem gate por flag, `X/0wi.A0g` retorna true para ele; ver 2.4, 13.2) | found |
| `165332417282214` | `C14080dr` (servidor `"lid"`) via `AbstractC34361Xw.A02` | Contraparte LID de `…698` | found |
| `1807055946647696` | nenhuma | Manus (legado em 2.26.26.4): **não presente** na 2.26.41.6 (ainda sem ocorrência literal em `smali*`/`assets` da 2.27.2.2) | found (ausente) |
| `1807055946647699` | `AbstractC33210EdN.A00` (`C24770wv`), mais `A01` = `DeviceJid` dispositivo 0 | JID servidor-bot usado como alvo de sessão/dispositivo para um "envelope de bot" (handler de sincronização CoEx v2 `C53148Nnt` cifra o payload de sync para seu dispositivo primário, log `coexv2 attached bot envelope`), adicionado aos conjuntos de dispositivos destinatários (`C12M`), e tratado como remetente bot no handling de recibos de retry (`C33020EaI`). Não é uma persona de chat | found (uso); propósito além disso é inferred |
| `2942131436135992` | `AbstractC24760wu.A00` (`C24770wv`) | JID do registro de perfil padrão embutido do "Meta AI" (`C9i5.A00`: nome `Meta AI`, texto de introdução padrão). Membro do teste de JID de bot `AbstractC24760wu.A07` junto com a linha a seguir | found |
| `867051314767696555` | `AbstractC24760wu.A01` (conjunto singleton, `C24770wv`) | Segundo membro do teste `A07` de JID de bot (`A07(jid)` = `C24770wv` igual a `…135992` ou presente neste conjunto); `A07` alimenta `AbstractC199328dk.A00` (um predicado de classe de JID). Propósito adicional não resolvido | found (uso), propósito desconhecido |
| `17015557208` | `AbstractC24760wu.A04` | String de usuário telefone. `A04(jid)` é verdadeiro para o LID `165332417282214` ou para este usuário telefone; usado com `A03` (qualquer JID de bot `C24770wv`, ou PN nos intervalos 13135550000-13135559999 / 13165550000-13165550099) em `E76.A00` (classe 10 vs 1) e no predicado de elegibilidade `C736539v.ARO`. Lê-se como a identidade PN do Meta AI; o que esses dois consumidores fazem com ela não está resolvido | found (uso), propósito desconhecido |

Conjuntos em `AbstractC34361Xw`: `A05 = {…697, …698}`; `A03 = {…697, …698, 165332417282214}`; mapa `A04`: `…697 → […697]`, `…698 → […698, 165332417282214]`. (2.27.2.2: mesma forma em `X/1w7`, `A05` contém as duas strings de usuário; os ids da 2.27.2.2 das demais linhas de JID estão em 13.1, mais um novo JID `1273596044787272`, 13.2.)

Tipo de JID: o relatório de 2.26.26.4 listava todos os quatro como `@s.whatsapp.net`. Na 2.26.41.6 os JIDs de bot são `C24770wv` com `getServer() = "bot"`; o de grupo/LID é `C14080dr` com servidor `"lid"`. Não é `s.whatsapp.net` (found).

Tabela de número de telefone para bot-FBID: `AbstractC199338dl.A00` (`HashBiMap`, 1313555xxxx → FBID, cerca de 200 entradas, ex.: `13135550002 → 867051314767696`). Usada por `C0DZ.A08(UserJid)` (`convertPNJidtoBotJidIfExists`) (found).

### 2.2 Conversão de roteamento

```java
// AbstractC24760wu.A01  (getRemoteTargetJidForOutgoingMessage)
if (A08(jid))   // LID jid with user 165332417282214
    return new C24770wv("1807055946647698");
else            // phone jid
    return C0DZ.A08((UserJid) jid);   // PN -> bot JID via AbstractC199338dl table

// AbstractC24760wu.A00
if (jid is bot "1807055946647698") return new C14080dr("165332417282214");  // bot -> LID
if (jid is bot)                      return C0DZ.A07(userJid);              // bot -> phone jid
```

Found: JID de bot `…698` ↔ LID `165332417282214`; contatos de bot por número de telefone mapeiam para JIDs de bot. O método afirma "needs FBID migration" (found).

### 2.3 O sufixo `$1`: mudou

O relatório de 2.26.26.4 colocava `$1` no JID de roteamento ("wire format", `C1A2.A00()/A01()`). Não encontrado na 2.26.41.6:
- Nenhuma função de roteamento anexa `$1` a um JID. A conversão em 2.2 produz JIDs de bot simples.
- `$1` é anexado à string do ID de persona armazenada no registro de perfil do bot: `C24121Ab2` faz `personaIdString = botFbid + "$1"`; `C223219iv` fixa (hardcode) `"1807055946647697$1"` para o perfil padrão do Hatch (found).
- Essa string (`C199348dm.A0A`) é o que `C33473Ehf.A0G` grava em `BotMetadata.personaId` (found).

Então `$1` pertence ao ID de persona, não ao JID de destino.

### 2.4 Detecção de isMetaAI

```java
// C39311it
boolean A02() {                       // Hatch
  if (!BRD() || capability("ai_hatch_integration_enabled")) return flag(26189);
  return false;
}
boolean A0E(Jid jid) {
  if (jid == HATCH_697)                 return A02();
  if (jid == FALLBACK_698 || jid == LID_165332417282214) {
    if (!BRD() || capability("ai_maiba_wass_migration_receiving_enabled")) return flag(27083);
  }
  return false;
}
```

O ramo Manus (flag 25119) desapareceu. O significado de `BRD()` e da consulta de capability (`C09L.A04`) não está resolvido (unknown).

Mudou na 2.27.2.2 (found): o gate por JID é `X/0wi.A0g(Jid)`. Hatch `…697` → `A07()` (string de capability `ai_hatch_integration_enabled` checada primeiro, depois a prop **26189** = `0x664d`, como antes). Fallback `…698` e o LID `165332417282214` → `true`, sem consulta de flag ou capability; a condição `ai_maiba_wass_migration_receiving_enabled` / 27083 da 2.26.41.6 não está neste método. `ai_maiba_wass_migration_receiving_enabled` é adicionada incondicionalmente à lista de strings de feature (`X/Pef`).

---

## 3. Feature Flags

| ID da Flag | Uso na 2.26.41.6 | Camada |
|---------|------------------|------|
| **25119** | Aparece apenas em tabelas de flags (`C06510El`, padrão `false` em `C08J`). Nenhum leitor encontrado. O nome antigo `ai_bot_integration_enabled` não foi encontrado como string (2.27.2.2: ainda só em tabelas, sem ocorrência como string) | found |
| **26189** | Controle do Hatch em `C39311it.A02()`. Padrão `false` (`C08J`) (2.27.2.2: o gate é `X/0wi.A07()`, mesma prop `0x664d`) | found |
| **27083** | Controle de Fallback / LID em `C39311it.A0E()`. Padrão `false` (mudou na 2.27.2.2: só em tabelas, sem leitor; o gate não a usa mais, ver 2.4) | found |
| **26190** | Config JSON (`name`, `description`, `profile_thumb`) do perfil padrão do Hatch, lido em `C223219iv` (2.27.2.2: lido em `X/389`, que também fixa `1807055946647697$1`) | found |
| **37227** | `C39311it.A03()`; `A05() = A02() && A03()`. Quando verdadeiro, a capability `HATCH_CONNECTOR_ACTION_CARD_ENABLED` (76) é anunciada ao Hatch (ver 5); `A05` também controla telemetria/UI de conector (`C28147CLx`, `C1427261o`, `C36186FnU`) (2.27.2.2: nome `ai_hatch_connectors_enabled`, gate `X/0wi.A0E()`, ver 13.3) | found |
| **37852** | `C39311it.A0A() = A02() && flag`. Anuncia `HATCH_SECURE_CREDENTIAL_CARD_ENABLED` (77); também controla disponibilidade de conector (`AbstractC26695Bhv`) (2.27.2.2: nome `ai_hatch_secure_credentials_enabled`, gate `X/0wi.A0Y()`) | found |
| **37054** | `C39311it.A0B() = A02() && flag`. Anuncia `HATCH_ARTIFACT_CARD_ENABLED` (79); também lida por `HatchSpacesSync` e `C7WL` (2.27.2.2: nome `ai_hatch_space_enabled`, gate `X/0wi.A0a()`) | found |

As strings `ai_hatch_integration_enabled`, `ai_maiba_wass_migration_receiving_enabled` não são nomes de flag. São entradas de uma lista de strings de feature construída a partir das flags 26189 / 27083 em `C25056AqU` (junto com `username_supported`, `post_status_in_companion`, ...); `ai_fbid_migration_receiving_enabled` é adicionada incondicionalmente. O destinatário e o propósito da lista não foram verificados.

---

## 4. Campos Proto

### 4.1 Message (`C30628DTw`) nível superior

| Campo | Número | Tipo | Uso |
|-------|--------|------|-----|
| `botInvokeMessage` | **67** | `BD2` (campo único `message` = 1) | Mensagem de saída envolvida para o bot; definida em `F2K`, `C33284Eea` |
| `botTaskMessage` | **100** | `BD2` | Tarefa de bot |
| `botForwardedMessage` | **104** | `BD2` | Envolve uma mensagem contendo `richResponseMessage`; definida em `F3E` |
| `richResponseMessage` | **97** | `DSY` | Resposta de AI. Campos: `messageType` 1, `submessages` 2, `unifiedResponse` 3, `originalRecipientMetadata` 5 (2.27.2.2: classe `C7wZ`, mesmo número 97; `contextInfo` **4** também é declarado, e `field1` = enum `AIRichResponseMessageType`, valores não recuperados) |
| `botPlatformRegistrationSuccessMessage` | **131** | `BD2` | Presente |
| `botGroupParticipantMessage` | **137** | `BD2` | Presente |
| `messageContextInfo` | **35** | `C30624DTs` | Transporta `botMetadata` |
| `protocolMessage` | **12** | `BD3` | Transporta `aiMetadataOperation` (31) |

O campo **77** é `commentMessage`, não `richResponseMessage` (o relatório de 2.26.26.4 tinha 77; errado para esta build, e consistente com a pesquisa separada sobre richResponseMessage: 97). 2.27.2.2: 67 / 97 / 100 / 104 / 131 / 137 / 35 / 12 e `ProtocolMessage.aiMetadataOperation` 31 relidos no proto da 2.27.2.2; `botInvokeMessage` etc. são `FutureProofMessage` (campo único `message` = 1) (found).

### 4.2 WebMessageInfo (`C30626DTu`), não ContextInfo

O relatório de 2.26.26.4 listava estes como campos de ContextInfo. Na 2.26.41.6 eles estão em `WebMessageInfo`:

| Campo | Número | Tipo | Uso |
|-------|--------|------|-----|
| `botMessageInvokerJid` | **58** | string | Definido em `C34385EwW` a partir de `C0DZ.A09(userJid)` (dispositivo primário do usuário invocador) |
| `isSupportAiMessage` | **70** | bool | Definido em `C34378EwP.C57` quando a mensagem tem o bit de flag `268435456` e uma verificação passa; lido de volta em `C59`. Junto com `is1PBizBotMessage` (**56**) |
| `supportAiCitations` | **72** | mensagem repetida | Citações |
| `botTargetId` | **73** | string | Nenhum escritor no cliente: `botTargetId_` aparece apenas como padrão do construtor e na tabela de schema de `C30626DTu`, nunca atribuído em outro lugar (grep completo no código-fonte) |
| `agentId` | **47** | string | Presente, não analisado |

2.27.2.2: os mesmos números e tipos estão em `DAr` (`WebMessageInfo`: `key` 1, `message` 2) no proto da 2.27.2.2; `agentId` 47 e `is1PBizBotMessage` 56 também estão lá (found). Se e como esses campos de WebMessageInfo aparecem no wire não está verificado (unknown). "`true` para todas as mensagens do Meta AI" não é sustentado: é definido por flag de mensagem, não incondicionalmente.

### 4.3 MessageContextInfo (`C30624DTs`)

| Campo | Número | Tipo |
|-------|--------|------|
| `botMessageSecret` | **6** | bytes |
| `botMetadata` | **7** | `BotMetadata` (`C30615DTj`) |
| `teeBotMetadata` | **17** | bytes |

### 4.4 BotMetadata (`C30615DTj`)

| Campo | Número | Tipo | Uso |
|-------|--------|------|-----|
| `personaId` | **2** | string | Do registro de perfil do bot (`C199348dm.A0A`), ex.: `1807055946647697$1`. Não é um `"meta_ai"` fixo | 
| `pluginMetadata` | **3** | `DTL` | Config de plugin |
| `invokerJid` | **5** | string | Invocador |
| `aiConversationContext` | **20** | bytes | Estado da conversa |
| `botResponseId` | **26** | string | ID da resposta |

Outros campos presentes (nomes de `*_FIELD_NUMBER`, tipos não lidos): `suggestedPromptMetadata` 4, `searchMetadata` 6, `memuMetadata` 7, `timezone` 8, `modelMetadata` 10, `messageDisclaimerText` 11, `progressIndicatorMetadata` 12, `capabilityMetadata` 13, `imagineMetadata` 14, `memoryMetadata` 15, `renderingMetadata` 16, `botMetricsMetadata` 17, `botLinkedAccountsMetadata` 18, `richResponseSourcesMetadata` 19, `botPromotionMessageMetadata` 21, `botModeSelectionMetadata` 22, `botQuotaMetadata` 23, `botAgeCollectionMetadata` 24, `conversationStarterPromptId` 25, `verificationMetadata` 27, `unifiedResponseMutation` 28, `botMessageOriginMetadata` 29, `inThreadSurveyMetadata` 30, `botThreadInfo` 31, `sessionTransparencyMetadata` 33, `botDocumentMessageMetadata` 34, `botGroupMetadata` 35, `botRenderingConfigMetadata` 36, `botInfrastructureDiagnostics` 37, `aiMediaCollectionMetadata` 38, `commandMetadata` 39, `resolvedToolCallMetadata` 40, `subscriptionUpsellMetadata` 41, `pttPromptMetadata` 42, `botHistoryShareMetadata` 43, `responseStoppedByUser` 44. Adicionados após esta lista (proto da 2.27.2.2, `C0257DAw`, found): `interjectionMetadata` 45 (já na 2.26.49.6; primeira versão não verificada), `responsePartMetadata` **46** (`D2J`, `morePartsExpected` bool = 1), `promptTemplateMetadata` **47** (`C7w7`, `promptKey` string = 1), `streamPhase` **48** (enum `DdE`, valores não recuperados). 46-48 são novos desde a 2.26.49.6; o build Business ganhou os mesmos três. O significado de `streamPhase` e o comportamento no servidor de `morePartsExpected` são unknown; um vínculo com respostas ricas em streaming é inferred apenas pelos nomes. Os campos 2, 3, 5, 20, 26 mantêm números e tipos na 2.27.2.2.

`personaId` é preenchido em `C33473Ehf.A0G`; retorna antecipadamente se o perfil não tiver string de persona.

### 4.5 PluginMetadata (`DTL`)

| Campo | Número | Tipo | Valor |
|-------|--------|------|-------|
| `provider` | **1** | int32 | ID do provedor |
| `pluginType` | **2** | enum `C4E0` | Ver abaixo |
| `profilePhotoCdnUrl` | **4** | string | |
| `referenceIndex` | **6** | | |
| `expectedLinksCount` | **7** | | |
| `pluginVersion` | **8** | | |
| `parentPluginType` | **11** | | |
| `faviconCdnUrl` | **13** | | |

Mudou na 2.27.2.2 (found, smali `X/D9x`, enums `X/Dbp`, `X/2AW`): o campo 2 `pluginType` (e `parentPluginType` 11) é verificado contra um enum com apenas `REELS` = 1 e `SEARCH` = 2; o campo 1 `provider` é o enum `SearchProvider` {`BING` 1, `GOOGLE` 2, `SUPPORT` 3}, não um int32 livre. A mensagem também tem `thumbnailCdnUrl` 3, `searchProviderUrl` 5, `searchQuery` 9. A lista de 18 valores abaixo, portanto, não é válida para `pluginType`: o vínculo entre essa lista e este campo é descartado (o research archive rastreia esses nomes para outro enum). Mantida como a leitura da 2.26.41.6:

Constantes de `C4E0` (valor = ordinal do construtor; ser igual ao número proto é inferred): UNSET 0, ANIMATE 1, BACKDROP 2, EDIT 3, EDIT_FLASH 4, FEELS 5, FLASH 6, FLASH_TO_BASE 7, **IMAGINE 8**, **MEMU 9**, REIMAGINE 10, RESTYLE 11, SAM 12, STICKERS 13, VIDEO 14, **MEMU_AND_IMAGINE 15**, MEMU_STICKERS 16, IMAGINE_USER_UPLOADED_IMAGE 17. Os valores antigos 8/9/15 permanecem inalterados; o enum ficou maior. (Substituído pelo parágrafo da 2.27.2.2 acima.)

### 4.6 Oneof de ação (`C61331Rfl`, enum de caso `EnumC61601RkN`)

| Número | Caso | Camada |
|--------|------|------|
| 1 | `ASK_META_AI_ACTION` | found |
| 2 | `CREATE_A_TASK_ACTION` | found |
| 3 | `CREATE_A_POLL_ACTION` | found |
| 0 | `ACTION_NOT_SET` | found |

É um oneof de campos de ação, não um enum de valor simples. Onde é embutido não foi rastreado (unknown). 2.27.2.2: os quatro nomes ainda estão presentes (`ASK_META_AI_ACTION`, `CREATE_A_TASK_ACTION`, `CREATE_A_POLL_ACTION` em `X/Xvt` e `X/Y9C`, `ACTION_NOT_SET` em `X/Y9C`); números não relidos.

### 4.7 Operação de metadados de AI (transportador do Hatch)

| Mensagem | Campo | Número | Tipo |
|---------|-------|--------|------|
| `ProtocolMessage` (`BD3`) | `aiMetadataOperation` | **31** | `C25754B9o` |
| `C25754B9o` | `hatchMetadataSync` | **1** | `BB2` |
| `C25754B9o` | `bizAiMetadataSync` | **2** | `C156236jd` (`serverEvent` = 1) |
| `BB2` | `data` | **1** | bytes |
| `BB2` | `timestampMs` | **2** | int64 |
| `BB2` | `requestId` | **3** | string |

Forma alterada na 2.27.2.2 (found, proto): `ProtocolMessage` (`C0259DAy`) 31 → `D4K` { `hatchMetadataSync` 1 → `HatchMetadataSync` { `data` 1 bytes, `timestampMs` 2 int64, `requestId` 3 string }, `bizAiMetadataSync` 2 → `C7w5` }. `C7w5` agora é um oneof `operation` { `C7wA` = 1 }, `C7wA` um oneof `event` { `C8G6` (enum de tipo) = 1, `C7w4` = 2 }; o nome `serverEvent` da 2.26.41.6 não é recuperado (o extractor mostra `operation__1`/`event__1`/`event__2`).

---

## 5. Protocolo de Requisição (Hatch metadata)

As requisições são construídas por `HF1` (`HatchMetadataRequestManager`), classe coroutine `HatchMetadataRequestManager$sendRequest$2`. O envelope JSON difere da 2.26.26.4: `method` e `params` ficam aninhados dentro de `payload`. 2.27.2.2: o gerenciador é o `com/whatsapp/bot/infra/message/aimetadata/HatchMetadataRequestManager` não obfuscado (smali_classes12); os literais do envelope `version`, `type`, `req`, `payload`, `method`, `params`, `accepts_encoding`, `gzip` foram reconfirmados (construtor `X/O4A`).

```json
{
  "version": 1,
  "type": "req",
  "payload": {
    "method": "<method_name>",
    "params": { },
    "accepts_encoding": ["gzip"]
  }
}
```

`params` e `accepts_encoding` são opcionais (found). O ID da requisição não está no JSON; é `BB2.requestId` (uma string aleatória de `C20F.A0x()`).

Caminho de envio (found):
```
HF1.A01(jid, method, ..., params, viewMode, timeoutMs)
  → sendRequest$2: registers onPart callback in A03[requestId] = GuR(method, onPart)
  → JSON → bytes
  → C02381: A04[requestId] = continuation
  → GwX "HatchMetadataSyncHelper/sendMetadataToHatch" → C37393GKy(jidTo, 138, timestampMs)
       .A02 = payload bytes, .A01 = requestId, .A0M = viewMode
  → Hf6: ProtocolMessage.aiMetadataOperation.hatchMetadataSync = BB2{data, timestampMs, requestId}
```

- Requisições pendentes: `HF1.A04` (`ConcurrentHashMap`, requestId → continuation) e `HF1.A03` (requestId → `GuR`). Ambos limpos em `finally` (mudou na 2.27.2.2: dois `ConcurrentHashMap`s `A03` (→ estado por requisição `X/NQx`) e `A04` (→ entrada pendente `X/0P3`) ainda existem, mas a conclusão define a flag de `NQx` e remove apenas de `A04`; nenhum `remove` em `A03` foi encontrado, remoção em outro lugar é unknown). O relatório de 2.26.26.4 nomeava apenas um mapa `A02`.
- Timeout: retorna `GDB.A00` e registra em log `HatchMetadataRequestManager/sendRequest timed out method=` (2.27.2.2: essa string de log está em `X/OvH`).
- O inteiro `138` passado a `C37393GKy` não está resolvido (unknown).
- O transportador é `ProtocolMessage.aiMetadataOperation` (campo 31), não uma mensagem de chat simples (mudou).
- O pacote `com.whatsapp.bot.infra.message.aimetadata` contém classes `Ideas*Wire` / `Idea*Wire` (found). A relação delas com os nomes de método é apenas inferred; os nomes de método não foram enumerados.
- O lado de recebimento que completa `A04` não foi rastreado. A correspondência de uma resposta ao `requestId` é inferred a partir do mapa `A04` e de `BB2.requestId`. 2.27.2.2 adiciona o lado de decodificação (found, `X/OXp`): tipo de mensagem `res` com `status`, `method`, `error`, `error_code`, e tipo `event` com `name`, `ts_ms`, `seq`; um payload acima de 60000 bytes é descartado (log `payload over 60000 bytes; dropping`). Nomes de evento (enum `X/N4Y`): `agent.status`, `hitl.approval_record`, `identity.updated`, `notification`, `activity.updated`, `browser_task.presentation`, `ideas.snapshot`. Se o limite de 60000 bytes e o `gzip` são novos na 2.27.2.2 é unknown (sem comparação com a 2.26.41.6).

Afirmação de **nenhum namespace XMPP customizado**: nenhum tratamento `w:ai` / `wa:ai` visto no caminho rastreado; baseado em ausência, não re-verificado exaustivamente.

**Anúncio de capability (found, `C33284Eea`; 2.27.2.2: construtor `X/DCv.CeM`, enum `X/2Aa`, ver 13.3):** quando o destino é o JID Hatch `…697` (`AbstractC34361Xw.A00`) e um gate passa, o cliente constrói `DPJ` (campo único repetido `capabilities` = 1, valores `EnumC32144E2q`) e `C33473Ehf.A06` armazena isso em `BotMetadata.capabilityMetadata` (13) da mensagem de saída, junto com `BotMetadata.timezone` (8) = o ID do `TimeZone` do dispositivo. Capabilities adicionadas por gate:

| Gate | Capability (número do enum) |
|------|--------------------------|
| `C39311it.A04()` | `HATCH_NOTIFICATION_METADATA_EVENT_ENABLED` (72) |
| flag **37227** | `HATCH_CONNECTOR_ACTION_CARD_ENABLED` (76) |
| flag **37852** | `HATCH_SECURE_CREDENTIAL_CARD_ENABLED` (77) |
| `C39311it.A0D(userJid)` | `HATCH_BROWSER_TASK_CARD_ENABLED` (78) |
| flag **37054** | `HATCH_ARTIFACT_CARD_ENABLED` (79) |
| `C39311it.A09()` | `AI_MUSE_JARVIS_SCHEMA_ENABLED` (81) |

Os números são o segundo argumento do construtor do enum; que sejam iguais aos números proto é inferred (todos os seis números relidos em `X/2Aa` na 2.27.2.2: 72, 76, 77, 78, 79, 81, inalterados). O enum também lista capabilities de rich-response (`RICH_RESPONSE_TABLE`, `RICH_RESPONSE_CODE`, `AI_MEMORY`, `PROGRESS_INDICATOR`, ...).

**Exemplos de requisição (found, chaves de `params` lidas nos pontos de chamada; o destino é o JID Hatch `…697`, salvo quando o ponto de chamada usa o JID da conversa):**

| `method` | `params` |
|----------|----------|
| `ideas.detail` | `{"ideaCardId": "<id>"}` (mudou na 2.27.2.2: literal `ideas.detail` não encontrado; os cartões de ideia são buscados via `HatchIdeasApiImpl`/`HatchIdeasVmClient` com `GET /api/idea-cards?iconPalette=color` e `/api/idea-cards/<id>`; se esse transporte VM trafega pelo canal de metadados Hatch é unknown) |
| `ideas.execute` | construído em `HatchIdeasManager$execute$job$1` (chaves não lidas); callback `onPart` anexado (2.27.2.2: literal em `X/QzQ`, chaves `selectedItems`, `ideaCardId`, `locale` na mesma classe; papel de cada uma não rastreado) |
| `ideas.complete_all` | `IdeasCompleteAllParamsWire` serializado para JSON; callback `onPart` anexado (mudou na 2.27.2.2: nenhum literal `ideas.complete_all` e nenhuma string `IdeasCompleteAllParamsWire` encontrados) |
| `channel.bootstrap` | `{"sections": [ ... ]}` |
| `hitl.approval.decide` | `{"approval_id": "...", "decision": "...", "always_scope": "..."}` (`always_scope` apenas quando não vazio) (2.27.2.2: `HatchApprovalDecider$decide$1` também escreve `credential_id`; quando é escrito não foi rastreado) |
| `hitl.payment.select` | `{"approval_id": "...", "payment_id": "..."}` |

Formato dos bytes em `BB2.data` (formato found, valores de exemplo):

```json
{"version":1,"type":"req","payload":{"method":"ideas.detail","params":{"ideaCardId":"<id>"},"accepts_encoding":["gzip"]}}
```

`accepts_encoding` é escrito apenas quando o `acceptsGzipResponse` do chamador é verdadeiro; `params` apenas quando não nulo. O callback `onPart` é registrado em `A03` apenas quando o chamador passa um.

**Mensagem de chat para o bot (partes found):**
- O `Message` de saída é reembrulhado em `Message.botInvokeMessage` (`F2K`, `C33284Eea`), com o wrapper `BD2` contendo a mensagem no campo 1. Em `F2K` o envolvimento é pulado (mensagem definida diretamente) quando `C13S.A00()` é falso, o `A10` da mensagem é falso, ou a flag **10646** está ativa (found). 2.27.2.2: o mesmo teste de três condições está em `X/Emr` (`X/18n.A00()`, flag de mensagem `A11`, a prop `0x2996` = 10646 deve estar desligada) logo antes de `botInvokeMessage_` ser definido.
- `BotMetadata` é construído por `C33473Ehf.A0E` / `A0G`. `A0G` busca o registro de perfil para o JID de bot de destino (`C199358dn.A06(userJid)`, string de persona `C199348dm.A0A`); se essa string estiver vazia o método retorna sem escrever metadados de bot, caso contrário define `personaId` (2) e, quando presente, `suggestedPromptMetadata` (4) e outras submensagens. A string de persona é armazenada quando o registro de perfil é criado (`C24121Ab2` constrói `<id>$1`; `C223219iv` fixa `1807055946647697$1` para o Hatch; 2.27.2.2: o `1807055946647697$1` fixo está em `X/389`, o construtor `C24121Ab2` não foi re-resolvido). Se `messageContextInfo` fica na `Message` externa ou na mensagem dentro de `botInvokeMessage` não foi resolvido.
- `botMessageInvokerJid` / `isSupportAiMessage` são definidos em `WebMessageInfo` por hooks D36 (`C34385EwW`, `C34378EwP`).

---

## 6. Protocolo de Resposta

### 6.1 Transporte

Não re-verificado conforme afirmado em 2.26.26.4 ("mensagens normais com bytes de `hatchMetadataSync`", classe `Azz`). Found: `hatchMetadataSync` reside em `C25754B9o` dentro de `ProtocolMessage.aiMetadataOperation`. Respostas do Hatch presumivelmente chegam da mesma forma e são correspondidas por `requestId` (inferred). Requisições do Hatch são chamadas de método; não está demonstrado que sejam o caminho de respostas normais de chat.

### 6.2 Streaming / chunks: não suportado como descrito

A tabela de 2.26.26.4 (`chunkOrder`, `isLastChunk`, `clientStreaming`, `serverStreaming`, `streamingSidecar`) como um único mecanismo de streaming do Meta AI não é sustentada na 2.26.41.6:

| Campo | Onde está na 2.26.41.6 |
|-------|--------------------------|
| `chunkOrder` | `C25834BCt` campo **7** (notificação de history-sync, `syncType`/`progress`/`oldestMsgInChunkTimestampSec`) e `C25838BCy` campo **5** (history sync) |
| `isLastChunk` | `C55285Ou6` campo **8** (mensagem com `attestationBundles`, `teeModelConfig`, `violationSignal`; relacionado a TEE) |
| `streamingSidecar` | campo **18** em mensagens de imagem/vídeo/áudio (`C30607DTb`, `DTR`, `DTX`, `C30614DTi`) |
| `clientStreaming`, `serverStreaming` | não encontrados como campos proto |

Re-verificação 2.27.2.2 (found): `chunkOrder` continua apenas em `HistorySyncNotification` (7) e em um payload de history-sync (`DAY`, 5); `isLastChunk` apenas em `C0479PYe` (8); `streamingSidecar` 18 em mensagens de mídia; `clientStreaming`/`serverStreaming` não estão em nenhuma mensagem proto da 2.27.2.2 (smali: apenas `DescriptorProtos$MethodDescriptorProto`). Os novos `BotMetadata` 46-48 (`morePartsExpected`, `promptKey`, `streamPhase`) são os únicos campos de partes de resposta próximos a este tópico; sua semântica é unknown (ver 4.4).

Nenhuma remontagem de chunks de respostas do Meta AI encontrada. O que existe para o Hatch: `GuR(method, onPart)` — um callback `onPart` por requisição (found); que ele carregue resultados parciais é inferred a partir do nome.

### 6.3 Resposta rica (campo 97)

`richResponseMessage` (`DSY`) = campo **97** em `Message`. Existem classes de renderização: `AiRichResponseFooterView` e `UnifiedResponseActionHandlerFactory` (pacote `com.whatsapp.conversationrow.botrichresponse`) (found). Citações: `WebMessageInfo.supportAiCitations` (72). Tipos de conteúdo (imagens, tabelas, código) não re-verificados aqui; ver a pesquisa separada sobre richResponseMessage.

### 6.4 Indicador de digitação

Saída (found, `C199098dN.A01`, log `HandleMeComposing/handleComposing`): chat state XMPP padrão, nenhum namespace customizado no código lido.
- Caso simples (nenhum bot mencionado, ou um JID de bot resolvido para o padrão): `<chatstate to="[chat]"><composing [media="audio"]/></chatstate>`.
- Bot mencionado no chat: `<chatstate to="[chat]"><bot jid="[botJid]"/><composing [media="audio"]/></chatstate>`.
- Enviado via `C10140Tq.A0X` com IQ-type int 4. (2.27.2.2: `X/Ar4` / `X/Ar5` carregam as strings de log `HandleMeComposing/...` e os literais `chatstate`, `composing`, `paused`, `to`, `media` com valores `audio` e `sticker`, e `bot` com atributo `jid`; o valor de mídia `sticker` não está na descrição da 2.26.41.6. O handler de entrada `C40511kx` não foi re-resolvido.)

Entrada (found, handler de stanza `C40511kx`): um `<chatstate>` com filho `composing` (opcional `media`) chama o callback genérico de composing com `from`/`participant`; `paused` chama o callback de paused. Nenhum ramo específico de bot foi encontrado neste handler, então um `composing` de um JID de bot segue o mesmo caminho de qualquer contato (inferred; uma stanza server-side de "bot digitando" não foi observada). `BotMetadata.progressIndicatorMetadata` (12) e a capability `PROGRESS_INDICATOR` existem como um mecanismo de progresso dentro da mensagem separado (apenas nomes, não rastreado).

### 6.5 Sincronização de perfil de bot

`BotProfileSyncManagerImpl` (`com.whatsapp.bot.home.sync`) agenda `BotProfileForChatListWorker` em `A03()`: uma requisição WorkManager marcada com `BotProfileSyncManager` e `setBackoffCriteria(policy, 1, MINUTES)` e uma constraint (valor do tipo não resolvido). O 1 minuto é um **backoff** de retry, não um período (2.27.2.2: a chamada do construtor com `MINUTES` e `1` e a tag `BotProfileSyncManager` estão em `BotProfileSyncManagerImpl`; o método construtor é obfuscado, então "backoff" é lido a partir do formato da chamada, inferred). 2.27.2.2: `BotProfileForChatListWorker` pula um bot cujo perfil em cache é mais novo que `0x5265c00` ms (24 h; log `bot profile is fresh`) (found). O "a cada ~1 minuto" da 2.26.26.4 não é sustentado (mudou). `A02(groupJid, userJid)` requisita um único perfil (`requestBotProfileResult`). Não faz parte da sincronização normal de roster (inalterado).

Registro de perfil `C199348dm`: tipo de bot (`C1XY`), jid, nome de exibição (`A09`), descrição (`A07`), string de persona (`A0A`), thumbs, timestamp.

### 6.6 Strings de tipo de bot

`C718732k.A00(String)` mapeia: `meta_ai`, `meta_ai_thread`, `tee_meta_ai_group`, `side_chat`, `manus`, `hatch`, `muse`, `third_party`; qualquer outra coisa se torna `AnonymousClass399(str)`. São rótulos de tipo de bot (também usados em filtros de UI), não valores de `BotMetadata.personaId` (found). 2.27.2.2: o mapeador (`X/3Kf`) também lista `group_muse`, `warp` e `caravan`; se existiam na 2.26.41.6 não foi verificado (a lista acima foi lida lá).

---

## 7. Armazenamento

- `MetaAiMemoryStore`: nenhuma classe com esse nome na 2.26.41.6. O equivalente encontrado é uma tabela `meta_ai_memory` criada pela classe de schema `C23621AHm` (found): `memory_id` TEXT, `memory_content` TEXT, `bot_jid_row_id` INTEGER, índice `meta_ai_memory_memory_content_index` em `memory_content`. Qual arquivo de banco de dados a contém não está resolvido. (2.27.2.2: mesma tabela, colunas e índice, classe de schema agora `X/CNw`; a pref de disclosure da chamada de voz `meta_ai_memory_disclosure_seen` está em `X/EXG`; `MemoryDeprecatedActivity` ainda presente.) Relacionado (found): `com.whatsapp.bot.botmemory.MemoryDeprecatedActivity` (UI; o nome diz "deprecated"), SharedPrefs `meta_ai_memory_disclosure_seen` (tela de design de chamada de voz, `C29434Cpx`), enums de capability `AI_MEMORY` 4, `AI_SHARED_MEMORY` 40, `AI_STUDIO_UGC_MEMORY` 23 (`EnumC32144E2q`), e `BotMetadata.memoryMetadata` (15).
- Chave SharedPrefs `"meta_ai_forward_disclosure_seen"`: presente, booleana, lida em `C230589xr.A03` para `ForwardMessageToMetaAiBottomSheet` (`com.whatsapp.bot.product.conversation.p027ui`) (found). 2.27.2.2: chave presente em `X/4sj` e no bottom sheet (pacote agora `...conversation.ui`).
- `MetaAiIncognitoSessionManager`: presente em `com.whatsapp.metaai.incognito.infra` (found; ainda presente na 2.27.2.2).
- Armazenamento separado dos chats do Meta AI fora do `msgstore.db` (2.26.26.4, não re-verificado): nenhuma classe de chat-store encontrada; `meta_ai_memory` contém apenas fatos de memória, então a afirmação não é sustentada nem refutada.

### 7.1 Private Search como um tipo de thread de bot-chat (novo na 2.26.45.10, found)

2.27.2.2: `PrivateSearchSessionManager`, `PrivateSearchThreadsManager`, `PsiSearchDialogFragment`, `PsiSearchUnifiedResponseRenderer` e o literal `TURN_ON_PRIVATE_PROCESSING` (`X/4Q5`) continuam todos presentes. `PsiSearchManager` não é um nome de arquivo na 2.27.2.2 (era um id obfuscado, `LX/JjA`, não re-resolvido).

Novas classes (`com.whatsapp.privateai.privatesearch`, `com.whatsapp.searchui.search.psisearch`):

| Classe | Papel |
|-------|------|
| `PrivateSearchSessionManager` | Rastreia a única thread de Private Search ativa/mais recente; recusa-se a retomar uma thread superada por uma busca mais nova |
| `PrivateSearchThreadsManager` | Cria uma thread de bot do tipo `PRIVATE_SEARCH`; estende `LX/1gu`, a mesma base `BotThreadsManager` que `IncognitoAiThreadsManager` (acima) já usa |
| `PsiSearchManager` (obfuscado `LX/JjA`) | Dono do fluxo de envio de consulta/follow-up ("echo") |
| `PsiSearchDialogFragment` | UI de diálogo; um argumento `"kind"` de `"TURN_ON_PRIVATE_PROCESSING"` exibe o gate de opt-in do Private Processing inline |
| `PsiSearchUnifiedResponseRenderer` | Renderiza a resposta do bot |

Private Search é implementado como mais um **tipo de thread de bot-chat**, não uma nova primitiva de rede. `PrivateSearchThreadsManager` chama o construtor compartilhado de thread de bot `LX/1gv;->A00(LX/2p4, ...)` com um enum de 5 valores `LX/2p4`: `UNKNOWN`(0) / `DEFAULT`(1) / `INCOGNITO`(2) / `SIDE_CHAT`(3) / `PRIVATE_SEARCH`(4) (mudou na 2.27.2.2: o enum é `X/4Ra` e tem um sexto valor `WARP_STANDALONE_CHAT`; os cinco primeiros mantêm seus ordinais). `PsiSearchManager` revalida o tipo de uma thread contra esse discriminador antes de enviar, rejeitando uma consulta vazia ou uma thread que não seja `PRIVATE_SEARCH`.

**Caminho de envio de consulta (found).** `PsiSearchManager.onEchoSelected` constrói a mensagem de saída via o mesmo utilitário genérico de criação de mensagem que outros envios de chat usam, `LX/D1D;->A05(...)`, depois despacha o resultado pela fila comum de mensagens de saída (`LX/JjA;->A0H:LX/0JB;->D2A`). Nenhuma chamada GraphQL/MEX/IQ aparece em nenhum ponto deste caminho — é o mesmo mecanismo de envolvimento `botInvokeMessage` (campo 67) para JID-de-bot documentado em §11 ("Mensagem de chat para o bot"), reutilizado ao pé da letra e não re-derivado aqui.

**O que permanece nativo (referência cruzada).** O pipeline de recuperação PSI/TEE que efetivamente responde à consulta — `TeeClientToolOrchestrator`, `PsiSearchToolHandler` (ferramenta de cliente `wa_search`), `IplsdHandshakeExecutor`, apoiado por `libpsi.so`/`libxplat_psi.so` nativas — está inalterado em relação à 2.26.41.6; nenhuma dessas cinco classes acima o toca, elas apenas constroem a mensagem de saída e renderizam a resposta. A superfície nativa de `libpsi.so`/`libxplat_psi.so` em si é re-derivada abaixo (§7.1a), não deferida ao research archive.

#### 7.1a Superfície da biblioteca nativa PSI (libpsi.so / libxplat_psi.so, referência cruzada, 2.26.36.1, found)

**Correção de terminologia.** `PSI` aqui **não** é o *Private Set Intersection* criptográfico. Os símbolos C++ desmangulados resolvem para `meta::gen_ai::psi::PSI` — um **índice semântico de mensagens on-device**: um modelo de embedding mais um modelo ranker separado (ambos executados via ExecuTorch) que indexa e recupera/classifica as próprias mensagens do usuário localmente. Esta é a camada de recuperação on-device, no estilo RAG, por trás do Meta-AI-sobre-seus-chats / Private Search (§7.1 acima). Leia `psi` como *Personal/Private Semantic Index*, não interseção de conjuntos.

**`libxplat_psi.so` (found, API completa a partir de símbolos desmangulados).** 28 métodos exportados, todos na classe `meta::gen_ai::psi::PSI`:

| Grupo | Métodos |
|-------|------|
| Construção/config | `PSI(PSIConfig)`, `PSI(PSIConfig, PSILoggerInterface)`, `PSI(modelPath, rankerModelPath)`, `~PSI`, `release_resources` |
| Embeddings | `batch_generate_embeddings_v2(vector<string>[, bool])`, `stop_embedding_generation`, `get_embedding_size`, `get_embeddings_type` |
| Índice | `index_messages(vector<Message>)`, `delete_indexes(vector<long>)`, `delete_all_indexes`, `delete_table`, `get_index_size`, `get_index_size_on_disk` |
| Recuperação/ranking | `query(QueryRequest)`, `rank_messages(query, vector<string>)`, `get_ranker_min/max_batch_size` |
| Metadados do modelo | `get_model_asset_name`, `get_model_version[_as_int]`, `get_revision`, `get_min/max_batch_size`, `get_thread_count`, `generate_etdump` |

`NEEDED libexecutorch.so` (o runtime de ML on-device), mais `libc++_shared.so`, `libqpl.so`, `liblog.so`. `batch_generate_embeddings_v2` é protegido por concorrência (string: "Detected concurrent batch_generate_embeddings_v2 call!").

**`libpsi.so` (found).** Um wrapper JNI fino, 101.576 bytes, exportando apenas `JNI_OnLoad`. `NEEDED libfbjni.so`, `libxplat_psi.so`, `libc++_shared.so`, `libc.so`; reexporta a mesma superfície `meta::gen_ai::psi::PSI::*` acima e encaminha toda chamada para `libxplat_psi.so`. Este é o ponto de entrada nativo que a camada Java/Kotlin `TeeClientToolOrchestrator`/`PsiSearchToolHandler` chama.

**Atualização 2.27.2.2 (found, research archive `native-libs/libpsi.so`, `libxplat_psi.so`):** `libpsi.so` tem 80.512 B (os 101.576 B acima pertencem à extração da 2.26.36.1; 80.168 B na 2.26.49.6), ainda uma única exportação `JNI_OnLoad`, mesmos 4 NEEDED, mesmos imports: apenas recompilação. `libxplat_psi.so` tem 189.320 B, ainda 28 exportações; NEEDED tem 7 entradas (`libexecutorch`, `libc++_shared`, `libqpl`, `liblog`, `libar-bundle3`, `libglog`, `libc`; a lista de 4 acima é o estado da 2.26.36.1). Mudança menor: um helper de normalização de diacríticos latinos alimenta uma checagem de vocabulário WordPiece estilo BERT (`[CLS]`/`[SEP]`/`[UNK]`/`[PAD]`) (propósito inferred). O loader Java `com/meta/genai/psi/PSI` carrega `libpsi`; `X/0EB` carrega `libxplat_psi`.

**Evidência.** Análise estática com `nm -C`/`readelf` de ambos os arquivos `.so`, extração da 2.26.36.1 (binário gitignored) — API/propósito são **found** a partir de símbolos desmangulados + strings; nada testado em runtime.

**Desconhecido.** O formato do índice em disco, o algoritmo de ANN/recuperação e as arquiteturas dos modelos de embedding/ranker são **unknown** — o modelo é um asset baixado e os corpos por função não foram decompilados (a API desmangulada é a extensão da documentação). Não existe instrumentação em runtime (Frida ou outra) de nenhum dos dois `.so`; nada da API acima é `tested`, apenas `found`.

**Veredito de alcançabilidade: envio alcançável, valor inalcançável.** O envio de iniciação da busca é alcançável por um cliente terceiro exatamente no mesmo sentido em que o chat do Meta AI já é (§8, §11) — nada novo a vencer. O que não é alcançável é o valor real de preservação de privacidade da feature: a busca PSI on-device sobre o banco de dados local de chat e o round-trip de enclave atestado são nativos, e a `Message` de saída não carrega material PSI pré-computado. Um cliente terceiro que envie texto puro para o JID de bot do Private Search receberia o que quer que o bot server-side faça com uma consulta em texto puro não-PSI'd, não a semântica de private-search real do WhatsApp (unknown, não verificado em nenhum sentido).

### 7.2 Stop-generation movido para fora do caminho de wire-message (novo na 2.26.45.10)

A string de erro `promptMessageKey` (presente desde a 2.26.35.8, ligada a `FMessageStopGeneration` / `ProtocolMessage.extraJson_`, tipo 26) tem **zero ocorrências** em todos os 14 arquivos DEX na 2.26.45.10 (found, varredura exaustiva de strings). O campo subjacente `extraJson_` ainda está declarado em `LX/DHC;` (a classe hospedeira de `ProtocolMessage`) mas é referenciado apenas dentro da própria declaração de campo e do array de reflexão dessa classe — nenhum getter, nenhuma outra classe no app o lê (found). O D8 removeu completamente as informações de debug nesta build (zero nomes de arquivo `DBG_SET_FILE` recuperáveis em 34.255 métodos em `classes6.dex`), então a classe obfuscada que antes dava suporte a `FMessageStopGeneration` não pôde ser identificada a partir de metadados de debug; as três strings de nome de arquivo `.kt` para ela sobrevivem apenas como entradas órfãs no pool de strings, não como código alcançável (found).

Encontrado em vez disso: uma nova classe **não obfuscada**, `com/meta/metaai/stopgeneration/data/StopGenerationRepository`, cujo `A00(threadIdentifier, messageIdentifier, messageIdString, surface, mode, Continuation)` dispara uma mutação GraphQL Pando `MetaAIStopGenerationMutation` (op `xfb_genai_stop_generation`), com campos `thread_identifier`, `message_identifier`, `message_id_string`, `surface`, `mode`, validados por checagens de nulo genéricas sem chave de string (`LX/00m;->A09`) — nenhum texto de erro no estilo `promptMessageKey`.

Re-verificação 2.27.2.2 (found): `StopGenerationRepository` e a op `xfb_genai_stop_generation` continuam lá (literal `xfb_genai_stop_generation` em `X/9j9`; o nome da mutação em `X/8iz` e `X/9j9`); `promptMessageKey` tem zero ocorrências em `smali*`/`assets`. O id persistido `MetaAIStopGenerationMutation` = `25449755391321783` (schema `whatsapp`) está em `assets/whatsapp-android_client-persist.json` (found em um asset distribuído; nunca testado em um servidor live). A capability `AI_STOP_GENERATION_ENABLED` (70) existe no enum de capabilities (13.3).

Melhor explicação (**inferred**, não comprovada): o stop-generation migrou para esta mutação GraphQL para esta superfície, em vez de a antiga verificação de wire-message ter sido apenas renomeada no lugar. Se o caminho legado `protocolMessage`/tipo-26/`extraJson_` está hoje morto, mantido por compatibilidade com clientes mais antigos, ou ainda alcançável a partir de algum chamador não rastreado é **unknown** — nenhum chamador foi encontrado nesta build, mas uma varredura estática de um único DEX não pode provar remoção.

---

## 8. Por que o Baileys não recebe resposta

Todas as linhas são **inferred**: comparação estática entre os requisitos do cliente e um caminho de envio de terceiros; sem teste em produção (live).

| Problema | Base na 2.26.41.6 | Camada |
|-------|--------------------|------|
| Tipo de JID de destino errado | JIDs de bot usam servidor `bot` (`C24770wv`), não `s.whatsapp.net`; bots por número de telefone mapeiam via uma tabela PN→FBID | found (classe do JID), inferred (efeito) |
| `$1` no JID de roteamento | Não presente. `$1` está na string do ID de persona | found |
| Wrapper `botInvokeMessage` ausente | O cliente envolve a `Message` de saída no campo 67 (`F2K`) | found, requisito inferred |
| `messageContextInfo.botMetadata` ausente | O cliente grava `personaId`, `invokerJid`, etc. nele | found, requisito inferred |
| `personaId = "meta_ai"` | Não é o que o cliente envia; ele envia a string de persona do perfil (ex.: `1807055946647697$1`) | found |
| `aiConversationContext` ausente | Campo 20 de `BotMetadata`; comportamento no primeiro turno desconhecido | unknown |
| `isSupportAiMessage` / `botMessageInvokerJid` | Campos de WebMessageInfo definidos por hooks do cliente; requisito do servidor desconhecido | unknown |
| `botTargetId` | Nenhum escritor no código do cliente | found |
| Resposta não analisada (parsed) | `richResponseMessage` é o campo 97 de `Message` | found |
| Remontagem de chunks | Não suportada pelas evidências da 2.26.41.6 (ver 6.2) | found |

---

## 9. Verificação de Assinatura de Bot (autenticidade de conteúdo)

Separado de tudo acima: um mecanismo que permite ao cliente **destinatário** verificar que o conteúdo de `richResponseMessage` genuinamente vem do backend de AI da Meta, independentemente de quem retransmitiu a mensagem. As descobertas estáticas abaixo são `found` no código da 2.26.41.6 (re-verificação da 2.27.2.2: 13.4); o resultado do replay em 9.4 é `tested` (em um cliente da era 2.26.41.6, não repetido na 2.27.2.2) (em produção/live, na própria conta do autor — não interceptação de tráfego, um cliente legítimo compondo e retransmitindo sua própria mensagem).

### 9.1 Localização no proto

`BotMetadata.verificationMetadata` — campo **27** (`messageContextInfo` (35) → `botMetadata` (7) → `verificationMetadata` (27)), tipo `DPC`/`BotSignatureVerificationMetadata` (o toString revela o nome real): `proofs[]`, cada um um `BotSignatureVerificationUseCaseProof` com `version` (int), `useCase` (enum `WA_BOT_MSG` / `WA_TEE_BOT_MSG`), `signature` (bytes), `certificateChain` (bytes repetidos, DER X.509).

### 9.2 Algoritmo de verificação

Classe `C33259EeB`, nome interno `BotSignatureVerificationUtils` (de strings de log; 2.27.2.2: `X/EJV` contém as strings de verify/EdDSA, `X/EoQ` a orquestração e a consulta de modo):

1. **Validação da cadeia de certificados** de `certificateChain` contra uma âncora de confiança, via `HFg.A01(date, certs, true)`.
2. **Construção dos bytes assinados**: `"1" + <string do número de telefone> + <bytes de unifiedResponse>` — a assinatura vincula **conteúdo e um número de telefone juntos**, não apenas o conteúdo.
3. **Verificação EdDSA** (log: `"EdDSA signature verification result"`) usando a chave Ed25519 crua extraída do SubjectPublicKeyInfo do certificado folha (leaf).
4. **Modo de enforcement**, lido da config **19590** (2.27.2.2: ainda `0x4c86`, lido como string em `X/EoQ` e mapeado por `X/DZp`), enum `EnumC32057Dzg`: `NONE` (`"none"`, desabilitado, sempre aprova), `LOG_ONLY` (`"log_only"`, verifica + registra em log, nunca bloqueia), `ENFORCE_BLOCKING` (`"enforce_blocking"`, uma checagem falha retorna `false`). Resultado armazenado como `E05`: `UNKNOWN` / `VALID` / `FAILED` / `DOWNLOAD_CONSENT_ACCEPTED`, persistido na coluna SQLite `bot_message_info.signature_validation_status` (a tabela também tem `bot_client_public_key`).

### 9.3 Gate de renderização de linha

`C30085D6v.A00` (despachante de tipo de linha) e `EOK`/`C32608EKo` (2.27.2.2: despachante `X/7Rs`, linhas `X/82W` mascarada e `X/82X` pré-visualização; ambas as strings de log inalteradas): se o status da assinatura é `FAILED` e a flag **27635** está ativa (2.27.2.2: nenhum leitor numérico de `0x6bf3` encontrado, apenas as tabelas de flags; o leitor pode usar objetos-chave, não resolvido) → linha mascarada `ConversationRowAiUnknownSenderMasked` ("signature verification failed"). Independentemente, se o JID remetente não estiver presente no armazenamento local sincronizado de perfis de bot (`C224899mg`, a mesma sincronização de `BotProfileSyncManagerImpl`) e a flag **27355** estiver ativa (2.27.2.2: lida em `X/7Rw` como `0x6adb`) → `ConversationRowAiUnknownSenderPreview` ("unknown sender with unconsented content"), uma pré-visualização condicionada a consentimento em vez de um bloqueio rígido.

### 9.4 Captura real e replay em produção (tested)

Uma resposta genuína do Meta AI, capturada no lado do cliente em uma conversa real (própria conta, decifrada pelo próprio cliente do autor — não interceptação de tráfego), trazia:

- `botMetadata.verificationMetadata.proofs[0]`: `version: 1`, `useCase: "WA_BOT_MSG"`, uma `signature` de 64 bytes (tamanho de Ed25519), um `certificateChain` de 2 entradas.
- Certificado folha: `CN=svc:wa-bot-msg-leaf`, chave Ed25519, emitido por `Meta WA SS Int CA 2025-09`, encadeando até `Meta WA Feature Root CA` (`O=Meta Platforms Inc.`), validade de ≈7 meses (certificado de serviço com rotação automática) — a chave privada de assinatura existe apenas no backend da Meta.
- `botMetadata.botInfrastructureDiagnostics.botBackend: "CLIPPY"` — um nome de backend de bot não documentado anteriormente (ver também "Hatch" nas seções 1–6).
- `messageContextInfo.accountEncryptionAttestation.accountType: "NON_E2EE"`, um campo irmão de `botMetadata`.
- Formato de entrega: `protocolMessage` com `type: MESSAGE_EDIT`, `editedMessage.richResponseMessage` (a primeira resposta em uma thread chega pré-envolvida como uma edição de um placeholder), `key.remoteJid` = o próprio JID do autor.

**Teste:** o exato `richResponseMessage` + `messageContextInfo.botMetadata` (assinatura e cadeia de certificado idênticas byte a byte) foi retransmitido via `relayMessage` a partir do próprio dispositivo do autor — não do JID de bot `867051314767696@bot` — para o próprio número do autor (o mesmo número já embutido nos bytes assinados).

**Resultado:** o conteúdo foi renderizado com o estilo "AI" completo e o texto real, marcado como "Encaminhada". Algumas entregas do mesmo payload idêntico, em vez disso, mostraram "WhatsApp can't verify the security of this media. Only download if you trust the sender." com uma ação de Download; tocar em Download revelava o conteúdo idêntico, correspondendo ao status `DOWNLOAD_CONSENT_ACCEPTED` e ao caminho de código "unknown sender with unconsented content" em 9.3. Uma entrega mostrou um fallback genérico de "sua versão do WhatsApp não suporta isso" em vez disso; a causa não foi estabelecida (unknown).

**Conclusão (tested):** a verificação criptográfica em 9.2 vincula-se a *(conteúdo, número de telefone)*, não à identidade ou JID do remetente real (live). Um `richResponseMessage` validamente assinado pode ser retransmitido por um remetente não-bot e ainda passar a verificação de assinatura, desde que o número do destinatário corresponda ao número embutido na assinatura — o cliente destinatário o renderiza como conteúdo de AI genuíno (no máximo condicionado a um passo de consentimento cosmético de "remetente desconhecido", de um toque, não um bloqueio rígido). Este é um mecanismo de autenticidade de conteúdo, não de autenticidade de remetente; a própria criptografia de camada Signal do WhatsApp, não esta assinatura, é o que autentica o remetente real.

### 9.5 Verificação de lista de revogação de certificados (CRL) (novo na 2.26.45.10, found)

O passo de validação de cadeia em 9.2 (passo 1, "validação da cadeia de certificados... via `HFg.A01`") ganhou uma verificação de CRL contra tanto o certificado folha quanto o intermediário em `certificateChain`, antes da verificação de assinatura Ed25519 sobre (telefone, conteúdo) (9.2 passo 3). Classes: `BotPkiCrlGraphQLFetcher`/`BotPkiCrlManager` (`com/whatsapp/bot/infra/message/signature/`), chamadas pela classe de validação de cadeia da 2.26.45.10 `BotSignatureVerificationCertificateManager` (`LX/HEe`; 2.27.2.2: `X/GuR` — sucessora renomeada de `BotSignatureVerificationUtils`/`C33259EeB` de 9.2; a mesma classe, confirmado pelas strings de log compartilhadas `"Certificate chain validation successful"`/`"Parsed <n> certificates from chain"`).

- **Op GraphQL**: `FetchBotPKICRL` em `whatsapp-android-mex` (2.27.2.2: `doc_id` 34584235367888222 em `assets/whatsapp-android-mex_client_persist_ids.json`, inalterado desde a 2.26.45.10; found em um asset distribuído, nunca testado live) — campo de requisição `crl_name`, resposta `xwa2FetchFeaturePkiCrl` contendo a CRL como um blob de bytes DER crus (não uma lista pré-analisada de seriais revogados) mais timestamps `fetchedAt`/`nextUpdate` e uma contagem de entradas revogadas.
- **Duas CRLs em uso**, por nome: `whatsapp_simple_signal` para o certificado **folha**, `whatsapp_feature` para o certificado **intermediário** (strings de log `"...Leaf certificate CRL validation passed"` / `"...is revoked"` / `"...CRL unavailable..."`, mesmo par para "Intermediate").
- **Âncora de confiança**: um certificado raiz de 40 anos fixado (pinned) como literal PEM dentro de `LX/HEe` (2.27.2.2: o mesmo PEM, um literal em `X/GuR`; subject `Meta WA Feature Root CA`, validade 2025-09-04 a 2065-09-04 lida do seu DER) — `CN=Meta WA Feature Root CA`, `O=Meta Platforms Inc.`, chave EC, válido de 2025-09-04 a 2065-09-04. A assinatura de cada CRL buscada é verificada contra a chave pública do emissor correspondente (`X509CRL.verify(...)`) antes de sua lista de revogados ser confiada — exceto para `whatsapp_simple_signal`, que é tratada como caso especial para pular esse passo de autoverificação (motivo `inferred`, não resolvido).
- **Cache/atualização**: cache `SharedPreferences` por `crlName` (`crl-data`/`crl-fetched-at`/`crl-next-update`), pré-buscado uma vez na inicialização do app após o usuário ser registrado e o DB estar pronto (log: `"BotPkiCrlManager/...starting CRL prefetch"`), atualizado em um timer referenciado ao próprio `nextUpdate` da CRL (com piso de 60s), e buscado sob demanda com uma janela de backoff se o cache estiver ausente/obsoleto quando uma verificação roda.
- **Efeito**: um certificado folha ou intermediário revogado falha a validação de cadeia da mesma forma que um já expirado falhava — isso alimenta o `E05` status existente (`FAILED`) e o gate `ENFORCE_BLOCKING`/`LOG_ONLY`/`NONE` de 9.2 passo 4, não um caminho de enforcement novo e separado.
- **Camada**: found — op, namespace, ambos os crlNames, mecânica de cache/atualização, pontos de chamada, certificado raiz fixado. Inferred — o layout exato de bytes da entrada revogada (serial vs. bytes completos do certificado) e o motivo de `whatsapp_simple_signal` pular a autoverificação de CRL. Toda análise estática; nenhum certificado revogado foi observado na prática.
- **Superfície para cliente/Baileys**: `FetchBotPKICRL` é uma op MEX concreta e nomeada, alcançável do mesmo modo que outras ops de `whatsapp-android-mex`, mas ela só alimenta decisões de confiança do lado do cliente sobre certificados de mensagem de bot — não tem efeito sobre o que um remetente não-cliente pode retransmitir (o resultado do replay de 9.4 não é afetado: revogação só muda resultados para um certificado de fato revogado, o que isso nunca exercita).

---

## 10. Correção do Baileys

Nenhuma implementação funcional é reivindicada. O que segue é um esboço estrutural de onde os campos residem conforme a 2.26.41.6, marcado como **inferred**; não foi executado contra um servidor.

### 9.1 Destino

```ts
// inferred: bot JIDs use server 'bot', not 's.whatsapp.net'
const META_AI_JID = '1807055946647697@bot'   // Hatch (C24770wv server "bot")
// Do NOT append '$1' to the JID; '$1' is part of the persona ID string (found).
```

Se a string do servidor `bot` funciona como destino de relay no Baileys, e como o servidor deriva o `to` final da stanza, é desconhecido.

### 9.2 Posicionamento de campos (apenas formato)

```ts
// inferred shape, field numbers found in 2.26.41.6
const content = {
  botInvokeMessage: {            // Message 67, wrapper with message = 1 (found; wrap is conditional, see 5)
    message: {
      extendedTextMessage: { text }
    }
  },
  // Placement of messageContextInfo (outer Message vs. inner message) is unresolved.
  messageContextInfo: {          // Message 35
    botMetadata: {               // MessageContextInfo 7
      personaId: '1807055946647697$1', // BotMetadata 2: profile persona string (found in C223219iv for Hatch)
      invokerJid: yourJid,             // BotMetadata 5: field exists; writer not read
      timezone: 'Europe/Berlin',       // BotMetadata 8: client sets the TimeZone ID when advertising capabilities (Hatch)
      capabilityMetadata: { capabilities: [/* EnumC32144E2q numbers, Hatch only */] } // BotMetadata 13
      // aiConversationContext (20): field exists; client write not traced, do not invent a value
    }
  }
}
```

- A inclusão de `botMetadata` em `messageContextInfo` (campo 7) é **found**. `capabilityMetadata` (13) e `timezone` (8) são escritos pelo cliente apenas para destinos Hatch (found); o requisito do lado do servidor para eles é desconhecido. Se o proto do `baron-baileys-v2` já tem esses campos não foi checado; se não, o proto precisa ser estendido (inferred).
- `isSupportAiMessage` (70) e `botMessageInvokerJid` (58) são campos de `WebMessageInfo`. Se eles precisam estar presentes no wire é desconhecido; não os coloque em `contextInfo` (isso estava errado no relatório da 2.26.26.4).
- `botTargetId`: nenhum escritor do cliente em nenhum lugar do código decompilado (found); não o defina.
- O envolvimento exato (`botInvokeMessage.message` contendo a mensagem real vs. ao lado) segue o reembrulhamento de `F2K` / `C33284Eea`; o resultado serializado exato não foi reproduzido (unknown).

### 9.3 Tratamento de resposta

- Respostas ricas: `Message.richResponseMessage` é o campo **97** (found). Analise esse, não o campo 77.
- Remova o tratamento de chunk: `chunkOrder` / `isLastChunk` não são campos de streaming do Meta AI (6.2).
- `ProtocolMessage.aiMetadataOperation` (31) do Hatch é o canal de requisição JSON; não está demonstrado que respostas normais de chat o usem.

### 9.4 Contexto de conversa

`BotMetadata.aiConversationContext` (20) existe. Que o servidor retorne estado atualizado nas respostas e que ele precise ser ecoado de volta é **inferred** (a partir do nome do campo e do relatório da 2.26.26.4); não verificado.

---

## 11. Fluxos

### 10.1 Mensagem de chat para o bot (found no lado do cliente, inferred no lado do servidor)

```
[Client] outgoing Message
    │  F2K / C33284Eea: Message.botInvokeMessage = BD2{ message = original }
    │  C33473Ehf: messageContextInfo.botMetadata{ personaId = profile.A0A, ... }
    │  D36 hooks: WebMessageInfo.botMessageInvokerJid (58), isSupportAiMessage (70)
    ▼
[Routing] AbstractC24760wu.A01: LID 165332417282214 → bot 1807055946647698
    │  phone JID → bot JID via PN→FBID table
    ▼
[WA Server] (not observed; inferred) → Meta AI backend
    ▼
[Client] incoming Message.richResponseMessage (97)  →  AiRichResponseFooterView / UnifiedResponseActionHandlerFactory
```

### 10.2 Requisição de metadados Hatch (found no lado do cliente)

```
[Feature code] HF1.A01(jid, method, params)
    │  requestId = random; A03[requestId] = GuR(method, onPart); A04[requestId] = continuation
    ▼
JSON {"version":1,"type":"req","payload":{"method","params","accepts_encoding"}} → bytes
    ▼
Hf6: ProtocolMessage.aiMetadataOperation.hatchMetadataSync = BB2{data, timestampMs, requestId}
    ▼
[WA Server] (not observed)
    ▼
Response: matched by requestId (inferred) → continuation resumes; timeout → GDB.A00
```

---

## 12. Mudanças em relação à 2.26.26.4

| Item | 2.26.26.4 | 2.26.41.6 |
|------|-----------|-----------|
| JID `1807055946647696` (Manus) | Legado, flag 25119 | Não presente. 25119 apenas em tabelas de flag, nenhum leitor |
| JIDs 697 / 698 / 165332417282214 | `@s.whatsapp.net` | 697, 698 são servidor `bot` (`C24770wv`); 165332417282214 é `lid` (`C14080dr`) |
| Novas constantes de JID | nenhuma listada | `1807055946647699` (envelope-de-bot CoEx v2 / alvo de conjunto de dispositivos), `2942131436135992` (JID do perfil padrão do Meta AI, teste de JID de bot `A07`), `867051314767696555` (segundo membro de `A07`, propósito desconhecido), `17015557208` (PN do Meta AI, `A04`) |
| Sufixo `$1` | No JID de roteamento, `C1A2.A00/A01` | Não está no JID; anexado à string do ID de persona (`C24121Ab2`, `C223219iv`) |
| Conversão de roteamento | Anexação de `$1` | `AbstractC24760wu.A01`: LID `165332417282214` → bot `…698`, PN → bot via tabela FBID |
| Nomes de flag 25119/26189/27083 | nomes de flag `ai_*` | As strings são entradas de lista de feature (`C25056AqU`); 26190 = JSON de perfil Hatch; 37227/37852/37054 controlam valores de capability Hatch 76 / 77 / 79 |
| `richResponseMessage` | Campo 77 | Campo 97 (77 = `commentMessage`) |
| `botInvokeMessage` / `botTaskMessage` / `botForwardedMessage` | 67 / 100 / 104 em "WebMessageInfo" | 67 / 100 / 104 em `Message`; também 131, 137 |
| `botMessageInvokerJid`, `isSupportAiMessage`, `supportAiCitations`, `botTargetId` | ContextInfo 58/70/72/73 | `WebMessageInfo` 58/70/72/73; `botTargetId` nunca escrito |
| Localização do BotMetadata | "embutido na mensagem" | `Message.messageContextInfo` (35) → `botMetadata` (7) |
| `personaId` | `"meta_ai"` | String de persona do perfil, ex.: `1807055946647697$1`; `meta_ai` é um rótulo de tipo de bot |
| Tipos de plugin | 8, 9, 15 | Os mesmos, enum tem 18 valores (até 17) |
| Enum de ação | Enum de valor 1/2/3 | oneof 1/2/3 + `ACTION_NOT_SET` 0 |
| Envelope JSON Hatch | `method`, `params` no nível superior | Aninhado sob `payload`; adiciona `accepts_encoding` |
| Transportador Hatch | Mensagem padrão, classe `Azz` | `ProtocolMessage.aiMetadataOperation` (31) → `C25754B9o`; adiciona `bizAiMetadataSync` (2) |
| Verificação de assinatura de bot | não documentada | Novo: `BotMetadata.verificationMetadata` (27), EdDSA + cadeia de certificado X.509 sobre (conteúdo, número de telefone); testado em produção, vincula-se ao número de telefone, não ao remetente real (seção 9) |
| Mapas de pendências | Um (`A02`) | Dois: continuations `A04`, callbacks de parte `GuR` `A03` |
| Campos de streaming | Uma tabela única de chunk do Meta AI | `chunkOrder` (history sync), `isLastChunk` (mensagem TEE), `streamingSidecar` (mídia); `clientStreaming`/`serverStreaming` não encontrados |
| Intervalo de sincronização de perfil | "a cada ~1 min" | 1 min é backoff do WorkManager, não um período |
| `MetaAiMemoryStore` | Presente | Não encontrado por esse nome; tabela `meta_ai_memory` encontrada (`C23621AHm`: `memory_id`, `memory_content`, `bot_jid_row_id`) |
| `MetaAiIncognitoSessionManager`, `meta_ai_forward_disclosure_seen`, `AiRichResponseFooterView`, `UnifiedResponseActionHandlerFactory`, `BotProfileSyncManagerImpl`, `BotProfileForChatListWorker` | Presente | Presente |
| Indicador de digitação (chatstates) | Encontrado | Encontrado: saída `<chatstate><composing/></chatstate>`, com `<bot jid/>` quando um bot é mencionado (`C199098dN.A01`); entrada `composing`/`paused` via handler genérico `C40511kx`, nenhum ramo específico de bot |
| Anúncio de capability | não documentado | `BotMetadata.capabilityMetadata` (13) + `timezone` (8) para Hatch; flags 37227 / 37852 / 37054 mapeiam para valores de enum 76 / 77 / 79 |
| Exemplos de requisição Hatch | não documentado | `ideas.detail`, `ideas.execute`, `ideas.complete_all`, `channel.bootstrap`, `hitl.approval.decide`, `hitl.payment.select` |

---

## 13. Atualização 2.27.2.2 (2026-12-31)

Escopo: WhatsApp 2.27.2.2 (consumer; gêmeo Business onde indicado), apenas análise estática (árvore smali do apktool, extração de proto da 2.27.2.2, deltas do research archive). Nada é `tested` na 2.27.2.2; o replay live em 9.4 continua sendo um resultado da era 2.26.41.6. As seções 1-12 mantêm o texto da 2.26.41.6; afirmações alteradas levam uma tag inline `(2.27.2.2 ...)`.

### 13.1 Ids re-resolvidos na 2.27.2.2

| Entidade | Id na 2.27.2.2 | Base |
|--------|-------------|-------|
| Tipo / fábrica de JID de bot | `X/18j` / `X/18m` (literal de servidor `bot`) | `X/1w7.<clinit>` constrói JIDs com `X/18m.A01` |
| Constantes de JID de bot | `X/1w7` (`A00` = …697, `A01` = …698, `A02` = LID `X/0Cr`; conjuntos `A03`, `A04`, `A05`) | smali |
| Mapeamento / testes de JID | `X/18i` (`A00` = `2942131436135992`; `A02` "needs FBID migration" → …698; `A08(jid)` = o antigo teste de JID de bot `A07`; `A0D(String)` = conjunto de strings de usuário) | smali |
| Gating | `X/0wi` (`A07` Hatch, `A0g(Jid)` gate por JID, `A04(Jid)` conjunto de tipos de cartão) | smali |
| Construtor / enum de capability | `X/DCv` (`CeM`) / `X/2Aa` (98 valores, maior número 100) | smali |
| Enum de tipo de cartão Hatch | `X/DYm` {`CONNECTOR_ACTION`, `SECURE_CREDENTIAL`, `BROWSER_TASK`, `ARTIFACT`, `JARVIS_SCHEMA`} | smali |
| Tabelas de nomes de flag Hatch | `X/QHb` | smali |
| Gerenciador de requisição Hatch | `HatchMetadataRequestManager` (nome real, `smali_classes12`) | nome de arquivo |
| Message / MessageContextInfo / BotMetadata / ProtocolMessage | `C0260DAz` / `C0258DAx` / `C0257DAw` / `C0259DAy` (smali `X/DAz`, `X/DAx`, `X/DAw`, `X/DAy`) | proto + smali |
| WebMessageInfo / PluginMetadata / RichResponse | `DAr` / `C0235D9x` / `C7wZ` | proto |
| Transportador de metadados de AI | `D4K` (`hatchMetadataSync` 1, `bizAiMetadataSync` 2) | proto |
| Utils de assinatura de bot / gerenciador de certificado | `X/EJV`, `X/EoQ` / `X/GuR` | strings de log |
| Enum de tipo de thread | `X/4Ra` | smali |
| Mapeador de string de tipo de bot | `X/3Kf` | smali |

Não re-resolvidos (ids antigos mantidos com sua tag da 2.26.41.6): `Hf6` (construtor de proto), `C199348dm` (registro de perfil de bot), `C24121Ab2`, `C33473Ehf`, hooks `D36` (`C34385EwW`, `C34378EwP`), `C40511kx`, `C230589xr`, `GDB`, caminho do construtor de `BB2`.

### 13.2 JIDs

| Item | 2.27.2.2 | Camada |
|------|----------|------|
| Gate de Fallback `…698` e LID `165332417282214` | Sem gate por flag em `X/0wi.A0g` (true); a flag 27083 está apenas em tabelas de flags. Hatch `…697` ainda controlado por `A07()` (prop 26189) | found |
| `1273596044787272` (não listado acima) | Terceiro membro do conjunto de strings `X/18i.A07` (com `2942131436135992` e `867051314767696555`, testado por `A0D(String user)`); perfil padrão de assistente de negócios em `X/38A` com string de persona `1273596044787272$850249627752703` e um texto de introdução para um assistente de negócios; também comparado em `X/EQ4` (log `UserActionsGroups/sendHistoryShareNotice: stamping history share for TEE bot`). A primeira versão que o traz não foi verificada | found (uso); propósito além disso desconhecido |
| `1807055946647699` | Presente apenas em `X/ENX`; o log CoEx v2 `coexv2 attached bot envelope` está em `com/whatsapp/consumer/companiondevice/iq/SyncRequestHandler` | found |
| `2942131436135992`, `867051314767696555`, `17015557208` | Presentes em `X/18i` (`A00`, singleton `A03`, checagem de PN em `A05`), mesmos papéis de 2.1 | found |
| Sufixo `$1` | `1807055946647697$1` fixo em `X/389`; o helper de roteamento `X/18i.A02` retorna o BotJid simples …698; nenhum `$1` anexado a um JID encontrado | found |

### 13.3 Nomes de flag Hatch e gating de capability

Na 2.27.2.2 os gates do Hatch são consultados por nome: `X/0wi.A02(name, fallback)` e as tabelas `X/QHb` mapeiam nomes `ai_hatch_*` para ids de prop. O pareamento abaixo é lido da ordem das constantes em `X/QHb.<clinit>` (found); como a consulta resolve um nome para seu id não foi rastreado.

| ID da prop | Nome | Gate | Capability (número) |
|---------|------|------|---------------------|
| **37227** | `ai_hatch_connectors_enabled` | `X/0wi.A0E()` | `HATCH_CONNECTOR_ACTION_CARD_ENABLED` (76) |
| **37852** | `ai_hatch_secure_credentials_enabled` | `X/0wi.A0Y()` | `HATCH_SECURE_CREDENTIAL_CARD_ENABLED` (77) |
| (apenas nome) | `ai_hatch_browser_enabled` + JID | `X/0wi.A0f(Jid)` | `HATCH_BROWSER_TASK_CARD_ENABLED` (78) |
| **37054** | `ai_hatch_space_enabled` | `X/0wi.A0a()` | `HATCH_ARTIFACT_CARD_ENABLED` (79) |
| (apenas nome) | `ai_hatch_response_ux_parity_enabled` | `X/0wi.A0X()` | `AI_MUSE_JARVIS_SCHEMA_ENABLED` (81) |
| (apenas nome) | `ai_hatch_approval_notification_enabled` | `X/DCv.CeM` | `HATCH_NOTIFICATION_METADATA_EVENT_ENABLED` (72) |

`X/0wi.A04(Jid)` constrói o conjunto de tipos de cartão (`X/DYm`), `X/DCv` o mapeia para capabilities e adiciona `timezone` ao `BotMetadata`. Os 5 tipos de cartão e o mapeamento das quatro primeiras linhas coincidem com a tabela da 2.26.41.6 em 5 (found; os números 76/77/78/79/81 são o segundo argumento do construtor de `X/2Aa`). Os demais nomes `ai_hatch_*` em `X/QHb`/`X/0wi` (found, apenas nomes, papéis não rastreados): `ideas`, `theme`, `vm_capability_sync`, `approval_notification`, `revoke`, `avatar_working_video`, `in_app_activation`, `video_avatars`, `activity`, `identity`, `data_controls`, `scheduled_tasks`, `shopping`, `cvm`, `media`, `manage_subscription`, `in_app_subscriptions`, `in_app_additional_tokens`, `custom_connectors`, `permission_enable`, `approval_history`, `peer_pairing_card`, `peer_connections_send`, `fab_large_size`, `hitl_*_cards`.

O enum de capabilities `X/2Aa` também lista (found, nomes e números): `AI_STOP_GENERATION_ENABLED` 70, `AI_SUGGESTED_REPLIES_ENABLED` 73, `HATCH_CVM_ENABLED` 83, `AI_INTERJECTIONS_ENABLED` 86, `AI_MUSE_JARVIS_ENVELOPE_GZIP_ENABLED` 90, `HATCH_DEVICE_NODE_HOST` 92, `AI_MUSE_JARVIS_PAYLOAD_GZIP_ENABLED` 93, `AI_RICH_RESPONSE_A2UI_CARDS_ENABLED` 94, `AI_MUSE_CONNECTOR_RECONNECT_CARD_ENABLED` 100. Quais delas o cliente anuncia, e para qual JID, não foi rastreado para as linhas fora da tabela acima (unknown); que os números sejam iguais aos números proto continua inferred.

### 13.4 Verificação de assinatura de bot: strings da 2.27.2.2

Re-verificado e inalterado (found): os bytes assinados começam com a constante `"1"`; casos de uso de prova `WA_BOT_MSG` / `WA_TEE_BOT_MSG`; string de enforcement da config 19590 (`none` / `log_only` / `enforce_blocking`); nomes de CRL `whatsapp_simple_signal` (folha) e `whatsapp_feature` (intermediário); campo de requisição `crl_name` de `FetchBotPKICRL`; tabela/coluna `bot_message_info.signature_validation_status` e `bot_client_public_key`.

Novas strings vistas em `X/EoQ` / `X/GuR` (found; se são novas em relação à 2.26.41.6 não foi verificado, semântica não rastreada):

| String | Onde |
|--------|-------|
| Motivos de falha `missing_forwarding_data`, `missing_signature_metadata`, `missing_unified_response`, `missing_verification_metadata`, `missing_wa_bot_msg_proof` | `X/EoQ` |
| Tags de origem `quote`, `live`, `edit`, `history_sync`, `group_history_bundle`, `forward` | `X/EoQ` |
| Log "Bot forwarding data missing — no valid ForwardedAiBotMessageInfo" | `X/EoQ` |
| "Leaf certificate not valid at server time", "Root certificate not available", `BotSignatureRootCertificate/Root certificate loaded successfully, version:` | `X/GuR` |

Efeito sobre o resultado do replay de 9.4: unknown. A checagem de dados de encaminhamento sugere que mensagens de AI encaminhadas são tratadas por um ramo separado; o teste de 9.4 não foi repetido, então sua conclusão só está estabelecida para o build em que foi executado.

### 13.5 Outros deltas da 2.27.2.2 (originados do research archive, found salvo indicação)

| Item | Fato | Camada |
|------|------|------|
| Requisição de mensagem de boas-vindas | `ProtocolMessage.requestWelcomeMessageMetadata` = 20 (`D83`) ganhou `activationVariant` **4** (uint32). Enviado apenas quando a variante armazenada é > 0, com o gatilho `NON_META_AI_ACTIVATION` (`WelcomeTrigger` 0 `CHAT_OPEN`, 1 `COMPANION_PAIRING`, 2 `NON_META_AI_ACTIVATION`). Variante 1-4 = `all_non_meta_ai`, `wa_power_users`, `heavy_status_sharers`, `heavy_photo_sharers`; armazenada na pref `meta_ai_non_meta_ai_user_activation_variant` (`X/EDo`, `X/F99`). O gêmeo Business `CRV` tem o campo | found (campo, enum, prefs); propósito inferred |
| Campos de requisição TEE / Private Processing (canal por trás do Private Search, não mensagens de chat) | `agentStateRootKey` 20 na requisição de chat TEE (`C0477PYc`); `admissionRefusalReason` 9 (`ROOT_NOT_PROVISIONED`) e `agentStateRootStatus` 10 (valores `STORED`, `INVALID_PROOF`, `NO_CLUSTER`, `CONFLICT`, `RETRY`, ...) no cabeçalho de resposta `C0479PYe`; `senderDeviceId` 22 em `C0488PYn` (nenhum escritor encontrado); `teeClusterAssignmentAction` 103 carrega `clusterId`, `membershipPublicKey`, `tier`. As "adições" do mapa `configOverrides` no diff são um artefato do extractor, não uma mudança no wire. Propósitos inferred; o cliente não lê os dois novos enums de resposta neste build | found (campos); inferred (propósito) |
| `libohai.so` (transporte de enclave atestado, ver 7.1a) | 303.496 B, 22 exportações e 209 imports idênticos aos da 2.26.49.6; o crescimento de código está no caminho de atestação: uma camada de prova Cluster-Manager (CM) / GA sobre a checagem de membership do cluster, uma checagem de tempo confiável vs. relógio do dispositivo e um carregador de política mais estrito. Núcleo HPKE/OHTTP/BHTTP inalterado. Mudança menor | found (strings, tamanhos); inferred (mecanismo) |
| `libtranscription_executorch.so` (novo) | Ponte JNI de 26.040 B entre o motor de transcrição de mensagens de voz on-device (`SraVaaniNatives`) e `libexecutorch.so`; natives no estilo encoder / decoder-step / joint-step. Não faz parte do caminho de chat do Meta AI; nenhum vínculo com o Meta AI foi encontrado | found (ELF, natives); inferred (propósito) |
| Build Business | O gêmeo `C0172CTn` de `BotMetadata` tem os mesmos campos 46-48; os gêmeos TEE carregam os mesmos campos nos mesmos números; o smali do Business não foi relido para este relatório | found (apenas proto) |

### 13.6 Não re-verificado contra a 2.27.2.2

Seções mantidas como texto da 2.26.41.6 sem verificação na 2.27.2.2: 4.2 escritores (`C34385EwW`, `C34378EwP`) e "sem escritor" de `botTargetId`; 4.3 `teeBotMetadata`; 5 detalhes do caminho de envio (`GwX`, `C37393GKy`, `138`, `Hf6`), ids de requisição `C20F.A0x()`; 6.1 afirmação de transporte; 6.3 tipos de conteúdo; 6.4 handler de entrada; 7.1 ids de classe do envio de consulta (`LX/D1D`, `LX/JjA`) e a afirmação de pipeline inalterado para `TeeClientToolOrchestrator`/`PsiSearchToolHandler`/`IplsdHandshakeExecutor` (apenas os arquivos de classe foram confirmados presentes); 9.1-9.4 além dos itens em 13.4 (o replay `tested` não é repetível por análise estática); 10 esboço do Baileys e 11 fluxos (inferred, ids de classe antigos); 12 tabela de comparação (histórico até a 2.26.41.6). O leitor da flag 27635 não está resolvido. Nenhuma afirmação aqui é `tested`; nenhum dos doc_ids foi exercitado em um servidor live.
