<!-- src-sha1: 5605d1b9c19b1635ceb28146a3508b077f9b56ed -->
# WhatsApp Version-to-Version Changes — Full RE Report
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
**Escopo:** Log de mudanças por build do app Android (consumer `com.whatsapp`, Business `com.whatsapp.w4b`) de 2.26.41.6 passando por 2.26.45.10 até 2.27.2.2, pacotes novos e removidos, clusters de funcionalidades, deltas de proto, mudanças de `doc_id` GraphQL/MEX, mudanças no conjunto de libs nativas, fatos de build/assinatura/canal, afirmações substituídas, limites

---

## 1. Visão geral

Este relatório registra o que mudou **no app** entre os builds analisados. Não é o log deste repositório (`CHANGELOG.md`). Cada linha é `found`, salvo indicação em contrário; evidências mais antigas mantêm a própria tag de versão. Toda a análise é estática; nada foi `tested` contra um servidor real.

| Build | Pacote | versionCode | Papel neste log | Base de evidência |
|---|---|---:|---|---|
| 2.26.38.10 | consumer | `unknown` | antecessor da 41.6 (APK não está em disco) | apenas evidência de proto/MEX da 38.10 commitada |
| **2.26.41.6** | consumer | `unknown` (não registrado) | baseline deste relatório; diff contra 2.26.36.1 em disco | árvore apktool/smali, research archive `whats-new-2.26.41.6` |
| **2.26.45.10** | consumer | `unknown` (não registrado) | segundo passo | árvore apktool + árvore smali remanescente da 41.6 |
| 2.26.45.7 | Business | `unknown` (não registrado) | par Business da 45.10 | árvore apktool |
| 2.26.47.6 | consumer | `unknown` (não registrado) | ponte (apenas MEX, proto, libs) | `client_persist_ids`, índice superpack |
| 2.26.48.10 | consumer | 264801000 | ponte | bundle beta do Play `.apks` |
| 2.26.49.6 | consumer | 264900606 | baseline anterior da 2.27.2.2 | bundle beta do Play `.apks` |
| 2.26.49.5 | Business | `unknown` (não registrado) | par Business da 49.6 | proto + asset `mex` |
| **2.27.2.2** | consumer + Business | 270200200 (ambos) | alvo atual | árvores apktool; `minSdkVersion` 23, `targetSdkVersion` 37 nos dois `apktool.yml` (verificado aqui) |

Os builds 2.26.42.x a 2.26.44.x e 2.26.46.x nunca foram analisados; os saltos 41.6 para 45.10 e 45.10 para 47.6 abrangem, cada um, releases não vistos (`found`, notas de diff do research archive), então as contagens de rotação ali são maiores do que seriam com o bump de um único release.

### 1.1 Métricas por build

| Metric | 38.10 | 41.6 | 45.10 | 47.6 | 48.10 | 49.6 | 2.27.2.2 |
|---|---:|---:|---:|---:|---:|---:|---:|
| `com.whatsapp.*` package dirs | `unknown` | 1847 | 1945 | n/a | n/a | n/a | não diffado |
| Proto message classes | 1052 | 1061 | 1089 | 849 (artefato) | 969 (artefato) | 1087 | 1102 |
| Proto enums extracted | n/a | n/a | n/a | n/a | n/a | 248 | 256 |
| `mex` ops | 225 | 227 | 242 | 247 | 249 | 252 | 260 |
| `www` ops | 213 | 220 | 244 | 256 | 275 | 278 | 288 |
| `facebook-schema` ops | 15 | 15 | 17 | 16 | 17 | 17 | 17 |
| `wamo` ops | 22 | 22 | 22 | 22 | 22 | 22 | 22 |
| `whatsapp-schema` ops (+3 `_copied` Bloks) | 52 | 52 | 57 | 57 | 57 | 57 | 57 |
| Native libs shipped | `unknown` | 81 | 84 | 85 (pack 47.5) | `unknown` | 84 | 89 |
| WAM daily numeric slots | n/a | 218 | 318 | n/a | n/a | n/a | não diffado |

- As contagens de proto na 47.6 e na 48.10 são artefatos de lacuna de decompile do pipeline jadx da época, não remoções ou adições reais; não encadeie deltas através delas (`found`, research archive `NOTE.md`). 49.6 e 2.27.2.2 são extrações baseadas em smali (`protoc` OK), então o passo 1089 para 1087 da 45.10 para a 49.6 compara dois métodos e é `inferred` como ruído.
- A contagem de libs nativas 85 na 47.5 contra 84 na 49.6 não é itemizada no research archive (U19).
- 2.27.2.2 Business: 971 mensagens proto, 256 enums (Business 49.5: 959 mensagens).

### 1.2 O que não mudou

| Área | Intervalo de builds | Resultado | Tier |
|---|---|---|---|
| Tabela de tags do codec binary-node e dicionário | 41.6 a 45.10 | idênticos byte a byte; apenas nomes de classe mudaram | `found` |
| Contêiner superpack (`SUPERPACK_OB`, magic `0x05ABAF0150C00100`, versão de header 129) | 41.6 a 45.10 | layout idêntico; a contagem de registros 81 para 84 vem só da mudança no conjunto de libs | `found` |
| Vocabulário de message-stanza-extension | 41.6 a 45.10 | inalterado, exceto uma string não resolvida (U9) | `found` |
| Linhagem de assinatura do APK | 48.10 a 2.27.2.2 | mesmos digests de certificado, mesmo source stamp do Google (seção 6) | `found` |
| Tipos de mensagem verificados por amostragem (`requestLocationMessage`, `eventInviteMessage`, tipos admin de newsletter, `fastRatchetKeySenderKeyDistributionMessage`, `newsletterFollowerInviteMessageV2`) | 41.6 a 45.10 | inalterados | `found` |
| Conjunto de operações `wamo` | 38.10 a 2.27.2.2 | 22 ops em todo build; apenas rotações de `doc_id` | `found` |

---

## 2. 2.26.38.10 a 2.26.41.6 (build baseline)

O baseline de diff em disco era a 2.26.36.1; a atribuição da 38.10 é `inferred` a partir de evidência commitada da 38.10 (U3). Fonte: research archive `Etc/whats-new-2.26.41.6/`.

### 2.1 Contagens principais (36.1 a 41.6, `found`)

| Item | Valor |
|---|---|
| Novos diretórios de pacote smali `com.whatsapp.*` | 206 |
| Activities do manifest | 813 para 861 (+84 nomes novos, 36 removidos; cerca de 35 remoções são o refactor do pacote de settings, não exclusões) |
| Manifest, outros | +1 provider, +1 receiver, +3 services (um realocado), +3 `uses-permission`, +1 `<permission>` declarada, +2 `<meta-data>` |
| Chaves de `strings.xml` novas / removidas | 2015 / 582 |
| Novas entradas em `assets/` | 2 (`vmvnc`, `api_key.txt`; o arquivo de chave não foi lido) |
| Banco de gates booleanos de AB-prop `u1` | 564 para 575 (+11); `u2` 20744 para 20785; `u4` 69 para 72; `u6` 34 para 35 (nomes de gate `unknown`, apenas ids numéricos) |

### 2.2 Novos clusters de funcionalidades

| Cluster | Pacotes / superfície | Wire e alcançabilidade | Tier |
|---|---|---|---|
| Agente Hatch / Muse + VM de agent-browser | `hatch.*`, `bot.agentspaces.*`, `bot.agentbrowser.*`, `bot.securecredentials.*`; portadora Noise-gateway, atestação AMD SEV-SNP, plano de controle `hatch-api.meta.ai`, stream noVNC | transporte atestado separado, não alcançável por um cliente de terceiros; o framework é anterior à 41.6 (presente na evidência da 38.10), a construção do transporte é nova aqui | `found` (pacotes, manifest), `inferred` (build de origem) |
| Usernames | `infra.usernames`, `.revocation` | ops `w:mex`: disponibilidade, sugestão, revogação | `found` |
| Revamp de senha / passkey / 2SV / dispositivo confiável | `settings.ui.password`, `.passkeys`, `.trusteddevices`; `oauthaccountlinking.WaOAuthAccountLinkingActivity` | refactor de UI sobre wire inalterado (senha = OPAQUE, passkey = FIDO2); OAuth linking = WhatsApp como IdP para parceiros | `found` (UI), `inferred` (wire inalterado) |
| Meta Saves | `metasaves.*` | persisted queries FOA sobre a bridge WAFFLE, não MEX puro | `found` |
| Connection requests | `connectionrequests.*` | request-to-connect sobre a bridge FOA | `found` |
| Grupos de interop 3P | `interopui.migration`; 7 ops MEX de interop | JIDs `@interop`; superfície no wire inalterada em relação ao snapshot 2.26.26.4 | `found` |
| Events v2 | `eventsv2.*`, `chatinfo.event.*` | `eventInviteMessage` (campo 122) cresceu para 13 campos, novo `status` (13); 16 ops `www` de eventos | `found` |
| Migração de canais + agendamento | `newsletter.migration`, `.scheduling`, `.status.interactions` | `NewsletterMigrationDestinationsQuery` = `38792056207107698`; stanza de mensagem agendada | `found` |
| Limit Sharing (Advanced Chat Privacy v2) | `limitsharing.acp2` | app-state `SyncActionValue.acp2Setting` = 64; `Message.acp2SettingMessage` = 133 (nota profunda do research archive, não reverificada) | `found` (segundo o research archive) |
| Backup Labyrinth | `labyrinth`, `labyrinth.sync` | 4 ops `www` Labyrinth; cripto nativa (`labyrinth_wa_jni`) | `found`; origem `inferred` na 38.10 ou antes |
| Chamadas com avatar codec | `calling.codecavatar` | reutiliza as ações de chamada `extension` 79/81; condicionado a hardware | `found` (pacote), `inferred` (mecanismo) |
| Pix Brasil | `payments.brazilpay.*` | `BrGetMethods`, `BrSetDefaultCustomPaymentMethod`; `p2ppills` é agendamento de compromissos | `found` |
| Push Amazon Device Messaging | `infra.push.adm`; receiver `AdmMessageReceiver`; permissão `com.amazon.device.messaging.permission.RECEIVE` | apenas transporte de push | `found` |
| Ditado / transcrição ao vivo | `conversation.composer.livedictation.*`, `speechrecognition` | ML no dispositivo | `found` |
| Caixa de entrada prioritária, hub de contatos, seletor de conta | `priorityinbox`, `contactshub`, `switcher.binding` | local ao cliente | `found` (pacotes), `inferred` (escopo) |
| Stickers sonoros, fun stickers | `stickers.sound.*`, `media.funstickers` | `StickerMessage.audio` = 26 já existia na 38.10, não é adição da 41.6 | `found` |
| Editor Meta AI / Restyle | `metaai.ui.mediaeditor`, `PresetsFlowActivity` | GenAI no servidor | `found` (pacotes) |
| Diversos | `group.history`, `group.product.grouppermissions`, `ctwa.*`, `wamo.*`, `whatsappplus` (elegibilidade de promoção da Meta, não o mod WAEnhancer), `aura.*`, companion `orbit`, reCAPTCHA no registro, `FamilyAppsCredentialsProvider` | misto | `found` |

### 2.3 Deltas de proto (38.10 a 41.6)

Agregado (`found`): mensagens 1052 para 1061 (+9), campos 4864 para 4917 (+53); 965 mensagens pareadas, 0 remoções de campo. As listas de adição/remoção por lado são churn de ofuscação de pequenos tipos auxiliares em colisão.

| Host | Novo(s) campo(s) | Tier |
|---|---|---|
| `Message` (nível superior) | **136** `requestLocationMessage`, **137** `botGroupParticipantMessage` | `found` (campo), `inferred` (nomes de host e tipo) |
| Metadados do plugin CTWA | **35-41** `ctwaPromoResponseId` (bool), `ctwaPromoOfferId`, `ctwaPromoAdEntryId`, `ctwaPromoResponseExpiresAtSeconds`, `ctwaPromoSchemaVersion` (uint64), `ctwaPromoAdgroupId` (uint32), 41 (nome não recuperado) | `found` |
| `HistorySync` | **23** `omittedConversations` (repeated msg), **24** `omittedConversationsProvided` | `found` |
| `HistorySyncConfig` | **26** `supportUniversalReachChat`, **27** `supportOmittedConversationIndex` | `found` |
| Em formato de `SyncActionValue` | **98** `bbProPendingCustomerBaseAction`, **99** `communityNestingStateAction` | `found` (campo), `inferred` (host) |
| `ContactAction` / `LidContactAction` | **7** / **4** `birthday` (string) | `found` |
| `PollAdditionalMetadata` | **3** `originalOptions` (repeated msg) | `found` |
| Em formato de `EventInviteMessage` | **13** `status` (enum) | `found` (campo), `inferred` (host) |
| Metadados de vídeo | **33** `dashManifestUrl` | `found` (campo), `inferred` (host) |
| Outros | `supportsCompanionErrorTts` (13), `companionErrorTts` (4), campos de árvore gradient-boost 6-8, `fileSize` (17), `thumbnail` (5), `resolvedSessionScopeForWam` (3), `iosTrimmedPathsCount` (8) | `found` (campo), `inferred` (host) |

`fileSize` e `thumbnail` são campos de contexto de agente do Meta AI, não campos de mídia de chat (nota profunda do research archive).

### 2.4 Mudanças de `doc_id` (38.10 a 41.6)

| Catálogo | Contagem | Adicionados | Removidos (mantidos como incertos) | Rotacionados |
|---|---|---|---|---|
| `mex` | 225 para 227 | `GetUnpauseWithoutFoaNonce`, `GroupMembershipRequestUpdate` = `29469157542702726`, `QueryMembershipApprovalRequests` = `28845604101745223` | `AddMultiAccountLink` | 4 |
| `www` | 213 para 220 | `BrGetMethods`, `BrSetDefaultCustomPaymentMethod`, `HatchCreateAbraLinkMutation`, `HatchGenAbraAccessTokenMutation`, `NewsletterMigrationDestinationsQuery`, 4 ops Labyrinth (`WaCreateLabyrinthBackupMutation`, `WaDeleteLabyrinthAccountMutation`, `WaRotateLabyrinthEpochMutation`, `WaUploadLabyrinthMessagesMutation`) | `WAGizmoPostMetadataQuery`, `WaAutofillDeleteContactData` | 13 |
| `facebook-schema` / `wamo` / `whatsapp-schema` | 15 / 22 / 52 | nenhum | nenhum | 2 / 1 / 3 |

### 2.5 Libs nativas e assinatura na 41.6

81 libs no índice superpack (`found`, índice estático). Nenhuma evidência de assinatura ou canal para este build está registrada no research archive (U1).

---

## 3. 2.26.41.6 a 2.26.45.10 (par Business 2.26.45.7)

Fonte: research archive `Etc/whats-new-2.26.45.10/`. O lado 41.6 foi reconstruído a partir da árvore smali remanescente porque o APK original sumiu (U4).

### 3.1 Diff de pacotes

| Item | Valor |
|---|---|
| Diretórios de pacote `com.whatsapp.*` | 1847 para 1945 (14 shards dex vs 13) |
| Novos / removidos | 142 / 44 (líquido +98), `found` (presença de diretório) |
| Removidos mas não excluídos | pelo menos 3 de 4 verificados por amostragem: `TransparencyReportsManager`, `DigitalCommerceEntityOperationHelper` (renomeado para o fluxo `dcpiap/iap/consumer`), `AccountsCenterErrorHandlerImpl`, `RichOrderImagesManager` sobrevivem como classes mescladas pelo R8 no pool ofuscado compartilhado (`found`, sobrevivência de literal de string) |
| Removidos, sem evidência em nenhum sentido | cerca de 39 de 44 (U6) |
| Reestruturações prováveis | `hatch/computer` substituído por `hatch/browsertasks`, `hatch/chatlist`, `hatch/cvm*`, `hatch/permissions`, `hatch/subscriptions`; `ml` e `ml/v2/scheduler` para o novo `ml/neural` (`inferred`) |
| Removidos, status desconhecido | `infra/push/adm` (push ADM), `metaai/threads`, `aihub/metaai/product/*` (U6) |

### 3.2 Novos clusters de funcionalidades

| # | Cluster | Pacotes | Superfície concreta | Tier |
|---|---|---|---|---|
| 1 | Camada de produto Hatch/Muse | `hatch/permissions`, `hatch/datacontrols`, `hatch/subscriptions`, `hatch/subscription/iap`, `hatch/browsertasks`, `hatch/chatlist`, `hatch/ideas/data` | modelo de grant/revoke por conector; exportação de dados, reset, import-memory; planos pagos em camadas com cobrança IAP; histórico de tarefas de navegador com screenshots; cards de ideias com `IdeaExecuteRequestWire` | `found` |
| 1a | PIN do CVM | `hatch/cvm`, `hatch/cvm/pin`, novo `libvesta_client_jni.so` | o PIN é a senha de um OPAQUE PAKE (+ wrap pós-quântico) para `hatch-api.meta.ai/hatch/vesta-auth/*` para recuperação de identidade de dispositivo CVM e seleção de chip SEV-SNP (`/hatch/cvm-chip-allowlist`, `/hatch/cvm-chip-selection`); HTTPS simples, não o canal Noise atestado; **não é um cofre de cartões** (nenhum campo de cartão, PAN ou cobrança) | `found` |
| 2 | Audiências de compartilhamento de número de telefone | `pnsharing`, `pnsharing/settings` | `UsernamePhoneNumberPrivacyUpdateMutation` (`whatsapp-android-mex`); listas `allow_list`, `contact_exclude_list`, `deny_list`, `none`; chave de cache `dhash` | `found` |
| 3 | Contas de organização | `orgs/ui/join`, `orgs/ui/invite`, `orgs/data/graphql/mex` | `OrgCheckDisplayName` (`www`), `OrgVerifyEmailCode` (`mex`); token de convite via referrer | `found` |
| 4 | Compra no app / DCP | `dcpiap/iap/consumer` | `WamoSubGetComplianceInfo`; 5 novas ops `whatsapp-schema` (`IAC*`, `DCP*`); Google Play Billing encapsulado por `com.facebook.payments.dcp.xapp`; campos de requisição rastreados apenas para `DCPFulfillIAPTransactionsMutation` | `found` |
| 5 | UI do Private Search | `privateai/privatesearch`, `searchui/search/psisearch` | tipo de thread de bot-chat `PRIVATE_SEARCH`; consulta enviada como mensagem de bot de saída comum (mesmo mecanismo de `WA_META_AI.md`); a computação PSI/TEE permanece nativa (`libpsi.so`) | `found` |
| 6 | Envio de tema por chat | `chattheme/send`, `conversationrow/chattheme`, `media/upload/newinfra/plugin/chatwallpaper` | wallpaper enviado como mídia E2EE pelo coordenador de upload genérico; nenhuma nova mensagem proto nem op MEX | `found` (envio), campo host `unknown` (U11) |
| 7 | Aprovação de entrada em comunidade | `community/product/joinapproval` | comunidades endereçadas por JID de grupo; `QueryMembershipApprovalRequests`, `GroupMembershipRequestUpdate`; novo `JoinMembershipForm` (lado de envio `inferred`) | `found` / `inferred` |
| 8 | Retrabalho do recurso de banimento | `userban/data`, `userban/signals` | prewarm do Play Integrity (`BanAppealPlayIntegrityPrewarmer`) antes do envio do token `ban_appeal` | `found` |
| 9 | UI de edição de enquete | `polls/ui/edit` | nenhum novo campo proto; adição de opção `inferred` via `pollAddOptionMessage` (121); caminho de renomear/remover `unknown` (U12) | `found` (UI) |
| 10 | Contagem de estrelas de newsletter | `newsletter/starcount` | `NewsletterCounterIncrement`, `NewsletterCounterDecrement` (`counter_type` = `STARS`, até 100 ids de mensagem por job, agendado por WorkManager) | `found` |
| 11 | PKI de mensagens de bot | `bot/infra/message/signature` | `FetchBotPKICRL` (campo `crl_name`, cache de CRL com `nextUpdate` e backoff); a op já existia no catálogo 41.6 (rotacionada), apenas o pacote cliente é novo | `found` |
| 12 | UI da carteira Meta Pay | `payments/mpwwallet` | UI cliente para as ops `WaWallet*`; nenhum nome de op capturado da classe | `found` (UI) |
| 13 | Consentimento do responsável (adolescentes) | `vpc/sponsor` | fragments de aprovar, recusar, não pode revisar; recusar inicia uma contagem regressiva de exclusão de conta (`account_deletion_time_ms`); expansão de "VPC" `inferred`; caminho de rede não rastreado | `found` (UI) |
| 14 | RPCs consolidadas de denúncia de spam | `reportinfra` | `SpamReportRepo` mais uma RPC por superfície (individual, grupo, status de canal, evento, newsletter, status); literal do caminho de envio `unknown` | `found` |
| 15 | Local ao cliente | `firstpartyotp`, `camera/dual`, `migration/transfer/*`, `fbusers/canonical/*`, `waffle/sso/graphql/ntaprofileinfo`, `work/publicidentity` | sheet de confirmação de OTP, captura de câmera dupla, decrypt de transferência em paralelo, ciclo de vida do SSO WAFFLE | `found` (leitura), alcançabilidade `unknown` onde nenhuma op foi capturada |

Varredura de órfãos: 105 dos 142 pacotes novos não foram nomeados pelo primeiro agrupamento; quatro eram substanciais (linhas 11-14), cerca de 100 são UI/infra (nomes `found`, papel `inferred`).

### 3.3 Assets e Business

| Item | Resultado |
|---|---|
| `assets/vmvnc/` | cliente noVNC em WebView; o código nativo é dono do socket (Tigon, `Authorization: Bearer <jwt>`) e retransmite RFB pelo objeto JS `AndroidVncBridge` (`found`); acrescenta detalhe de mecanismo, não alcançabilidade |
| `assets/versioning/phoenix-features.json` | schema/DSL de um motor de regras (`pass`, `choice`, ids `resource` como `send_fds_iq`, `open_bloks_screen_graphql`), não uma tabela de flags (`found`) |
| `npci_otp_rules.json` | regras de regex de OTP do UPI da Índia (`found`) |
| Business 2.26.45.7 vs consumer 45.10 | 4281 vs 3710 caminhos de pacote smali; 45 raízes `com/whatsapp/*` exclusivas do Business (away/greeting/quick-reply, edição de labels, autenticação de agente, criação de anúncios, coexistência com Cloud-API, metabilling); stack React Native + Fresco (88 diretórios `com/facebook/react` vs 0 no consumer); 215 ops `facebook-schema` exclusivas do Business; catálogos `mex` e `wamo` idênticos; 5 libs exclusivas do Business (`libreactnative.so`, `libappmodules.so`, `libimagepipeline.so`, `libwacomponents.so`, `libzstddecoder.so`); proto do Business não diffado neste build (U22) |

### 3.4 Proto (41.6 a 45.10)

| Metric | 41.6 | 45.10 |
|---|---:|---:|
| Messages | 1061 | 1089 (+28) |
| Fields | 4917 | 5081 (+164): optional +144, repeated +17, oneof +2, map +1 |
| Parse failures | 0 | 0 |

- Nenhum campo adicionado ou removido entre mensagens estruturalmente estáveis depois de normalizadas as referências (`found`); o crescimento é real, mas não atribuível a tipos nomeados (U7).
- Uma adição resolvida: **13** `recentConversationsOnDemandRequest` em `peerDataOperationRequestMessage` (host `DKo`, nova classe aninhada `L8f`), apenas no dispositivo primário, condicionada por uma AB prop desligada por padrão (`found`). O extractor havia rotulado `L8f` incorretamente como `BwaInfo`.
- Sinais fracos não resolvidos (`inferred`): nomes `Config`, `MessageHistoryMetadata`, `StatusAttribution`, `StatusAudienceMetadata` e o enum `AudienceType` ausentes nos mapas da 45.10; dentro do piso de ruído do matcher (U7).
- A string de erro `promptMessageKey` de `FMessageStopGeneration` está ausente na 45.10 (`found`); melhor explicação `inferred`: stop-generation migrou para GraphQL (`MetaAIStopGenerationMutation` no novo `com/meta/metaai/stopgeneration/` não ofuscado) (U10).

### 3.5 Mudanças de `doc_id` (41.6 a 45.10, quatro releases)

| Catálogo | Contagem | Adicionados | Removidos | Rotacionados |
|---|---|---|---|---|
| `mex` | 227 para 242 | 15: `GetPreRegGroupSetupQuery`, `GetRegMethodsInfoQuery`, `GroupIntegritySignalsQuery`, `JoinMembershipForm`, `NewsletterCounterDecrement`, `NewsletterCounterIncrement`, `OrgSendEmailCode`, `OrgVerifyEmailCode`, `PnSharingPhoneNumberFetch`, `QueryGroupRootKey`, `QueryMembershipForm`, `SendPreRegGroupInvitesMutation`, `SuggestedInviteContacts`, `UsernamePhoneNumberPrivacyGetQuery`, `UsernamePhoneNumberPrivacyUpdateMutation` | 0 | 95 (42%) |
| `www` | 220 para 244 | 27: 5 `Org*` (`OrgCheckDisplayName`, `OrgCheckEmailEligibility`, `OrgInvitePreview`, `OrgJoin`, `OrgLeaveMutation`); 3 wallet (`WaWalletExperienceGateQuery`, `WaWalletServiceQuery`, `WaAutofillAcknowledgeWalletTerms`); 4 `HatchSubscription*` + `HatchGenFrlPaymentsAccessTokenMutation` + `HatchRemoveAbraLinkMutation`; `CreateEventGroupChat`, `NotifyEventHostPushName`; `CreateScheduledStatus`, `ResolveScheduledStatus`; `WorkPublicContactInfoQuery`, `WorkPublicOrgInfoQuery`; `WaDeleteLabyrinthThreadsMutation`, `MaibaAssistanceEligibility`, `MetaConfigNameFetchMutation`, `AiProactiveCampaignSend`, `BackfillStorageBenefitMutation`, `BrResolvePaymentAccountLink`, `GetUpiP2mPaymentLinkMetadata` | 3 (vídeo Imagine do GenAI: `AIImagineEditVideoStylesQuery`, `ImagineEditVideoMutation`, `ImagineVideoStatusQuery`) | 19 |
| `facebook-schema` | 15 para 17 | `AcDcCreateCanonicalDigitalCommerceNonce`, `BizAlertsOrdersDeprecationAlertMutation` | 0 | 1 |
| `wamo` | 22 | 0 | 0 | 2 |
| `whatsapp-schema` | 52 para 57 | `DCPFulfillIAPTransactionsMutation`, `DCPInternalSandboxCreateSessionMutation`, `IACQueryProductInfo`, `IACQuoteDisplay`, `IACSandboxPlatformMode` | 0 | 7 |

A proporção de rotação é explicada pelo intervalo de quatro releases (`inferred`). Leituras de função das novas ops são `inferred`, a menos que rastreadas na seção 3.2.

### 3.6 Libs nativas e telemetria

| Item | Valor | Tier |
|---|---|---|
| Conjunto de libs | 81 para 84; adicionadas `librust.so` (5,178,480 B), `libsigmux.so` (10,008 B), `libvesta_client_jni.so` (15,888 B); nenhuma removida | `found` (índice estático) |
| Conteúdo | 80 de 81 libs em comum têm novo hash de conteúdo; nenhuma idêntica byte a byte | `found` |
| Mudanças de tamanho (reportadas pelo índice) | `libwhatsapp.so` 13,921,640 para 8,588,696 B; `libwhatsappmerged.so` 8,467,304 para 6,987,832 B; `libar-bundle5.so` -2.0 MB; `libctsmarttrim-frame-based-native.so` 1,906,360 para 263,896 B; `libexecutorch.so` +430 KB | `inferred` (tamanhos do índice divergem dos tamanhos do device-oracle para `libwhatsapp.so`) |
| WAM daily | 218 para 318 slots numéricos (+100 ids, 0 removidos); identidade do evento (id 1158) inalterada; 96 novos ids (269-364) lidos como contadores de keystore / migração de credenciais, pareamento id-nome ambíguo | `found` (contagem), `inferred` (bloco `sg_*`) (U8) |
| Vocabulário de stanza | `deprecated_lid_session` não é mais encontrado literalmente | `unknown` (U9) |

---

## 4. 2.26.45.10 a 2.26.49.6 (builds ponte)

Para estes builds foram diffados apenas os catálogos MEX, as contagens de proto e o índice superpack; não existe varredura de pacote, manifest ou funcionalidades no research archive (U5).

### 4.1 Deltas de `doc_id` por salto

| Salto | `mex` | `www` | Outros | Adições notáveis (`found`) |
|---|---|---|---|---|
| 45.10 a 47.6 | 242 para 247 (+5, 7 rot) | 244 para 256 (+13, -1, 7 rot) | `facebook-schema` 17 para 16 | `GetAccountEmailsOptInQuery`, `SetAccountEmailsOptInMutation`, `IplsLidVaultClientHello`, `IplsLidVaultHandshakeInit`, `QueryMembershipFormRequests`; `WassCreateGroupMuseMutation`, `OrgGet`, `HatchSubscriptionNativePurchaseStartMutation`, `HatchSubscriptionNativeTerminalMutation`, `HatchSubscriptionNameSaveMutation`, `GetCanonicalSubscriptionsAndFeatureFlags`, `GetUpiRecoveryConfiguration`, `WAMetaAiFetchReelQuery`, `WaReadAloudAudioStreamQuery`, `SupportChatAuthRefreshMutation`, `BrGeneratePaymentsDYIReport`, `BrDeletePaymentsDYIReport`; removida `OrgMemberSearch` |
| 47.6 a 48.10 | 247 para 249 (+3, -1, 4 rot) | 256 para 275 (+19, 11 rot) | `facebook-schema` 16 para 17 | `VpcRequestConsent`, `VpcDecideConsent`, `VpcRedeemConsent` (consentimento de adolescentes); 10 ops `Caravan*` (planos, checkout, info de instalação); `HatchCvmWaitlistGetMutation`, `SendEventInviteSms`, `UpiRegister`, `NativeMLModelBatchedQuery`, `WAStatusTemplatesCatalogueQuery`, `WALiveEditingEffectQuery`, `AREffectCollectionMetadataQuery`, `CommerceMetadataTranslations`, `WdsAdoptionFetcherQuery`; removida `GetSuggestedContacts` |
| 48.10 a 49.6 | 249 para 252 (+3, 2 rot) | 275 para 278 (+3, 9 rot) | `whatsapp-schema` 1 rot (`FetchMetaAiModes`) | `ManagedAccountAcknowledgeTransitionMutation`, `ManagedAccountGraduationLinkingQuery`, `ManagedAccountGraduationSetAgeExperienceMutation` (graduação de idade, `inferred`); `HatchContactsMuseStatusQuery`, `WABloksGetLayoutQuery`, `WaVerifyDeepLinkQuery`; as rotações se concentram em planos Caravan e Events |

### 4.2 Outros fatos

| Item | Resultado | Tier |
|---|---|---|
| Superpack na 47.x | pack de 85 libs descomprimido no dispositivo (marcador do pack `2.26.47.5:arm64-v8a`) usado para testar extração byte-exata | `found` |
| Assinatura na 48.10 | v1, v2, v3, v3.1 true, v4 false (sem `.idsig`), SourceStamp true | `found` |
| versionCodes | 48.10 = 264801000, 49.6 = 264900606 | `found` |
| Proto na 49.6 | 1087 mensagens, 248 enums, 82 placeholders `fieldN` | `found` |

---

## 5. 2.26.49.6 a 2.27.2.2 (atual)

Fontes: research archive `Querys/graphql-diff-2.26.49.6-to-2.27.2.2.md`, os diffs de proto, `native-libs/info.md` seção "2.27.2.2 update", `Etc/dev-beta-features-2.27.2.2/`. As tabelas por op e por lib vivem nos relatórios vinculados; aqui só os deltas são resumidos.

### 5.1 Mudanças de `doc_id` (contagens de ops reverificadas nos assets entregues: `mex` 260, `www` 288, `wamo` 22, `facebook-schema` 17)

| Catálogo | 49.6 | 2.27.2.2 | Adicionados | Removidos | Rotacionados |
|---|---:|---:|---:|---:|---:|
| `mex` | 252 | 260 | 8 | 0 | 3 |
| `www` | 278 | 288 | 11 | 1 | 11 |
| `wamo` | 22 | 22 | 0 | 0 | 1 |
| `facebook-schema` | 17 | 17 | 0 | 0 | 1 |
| `whatsapp-schema` | 57 | 57 | 0 | 0 | 1 (`IACQuoteDisplay`) |

17 rotações no total. Tabelas de `doc_id` antigo/novo: `WA_GRAPHQL_MEX_IDS.md` seção 4.

| Grupo | Ops adicionadas | Gate ou leitura (gate/padrão `found`, leitura `inferred`) |
|---|---|---|
| MEX de grupo / comunidade | `GroupJoin`, `GroupRevokeAddRequests`, `GroupUpdateParticipantProperty`, `QueryCommunityParticipants`, `RemoveGroupParticipants` (`CreateGroup` rotacionada) | substituição MEX escalonada das ops IQ de grupo; `GroupUpdateParticipantProperty` condicionada por AB 45522 (padrão false); ponto de chamada de `GroupRevokeAddRequests` não encontrado (U17) |
| Stickers de IA | `AiStickerImagineCreateMutation`, `AiStickerImagineEditMutation`, `AiStickersEntryEligibilityQuery` | gate AB 41928, padrão false; `ImagineSpotlightMutation` removida (U16) |
| Group Muse | `WassCreateGroupMuseMemberTicketMutation`, `WassGetGroupMuseTrainingQuery`, `WassSetGroupMuseTrainingMutation` | gate do caminho member-browser AB 33864, padrão de produção false |
| Onboarding do Muse | `HatchMuseInviteCodeGetMutation` | gate de descritor 46337, false |
| Pagamentos | `CaravanContractQuery`, `CreateUpiBillCheckoutSession` | checkout de conta UPI somente consumer; gate Caravan AB 39622, padrão false |
| Business | `BusinessHoldoutsQuery`, `BusinessHoldoutsExposeQuery` | braço de holdout FMX de business; gate AB 36764, padrão false |
| Conta / config | `GetAccountEmailStateQuery`, `GuestMetaConfigFetchMutation`, `WaBrowserPrivacyJurisdictions` | badge de settings; MobileConfig de pré-registro (`inferred`); lista de privacidade do navegador in-app |

### 5.2 Estado das funcionalidades na 2.27.2.2 (todas desligadas por padrão; valor do servidor por conta `unknown`, U18)

| Funcionalidade | APK | Novo neste build | Evidência |
|---|---|---|---|
| AI Stickers (`com.whatsapp.aistickers.creation`) | C + B | 3 ops; novidade do pacote de UI vs 49.6 `unknown` (U23) | pacote nos dois APKs, gate AB 41928 |
| Caravan = "Travel eSIM" (`com.whatsapp.caravan`, 46 arquivos smali) | somente C | `CaravanContractQuery`, 2 rotações; as 10 ops `Caravan*` apareceram pela primeira vez na 48.10 | gate AB 39622 mais não-menor de idade mais elegibilidade do servidor |
| Agente Group Muse (`bot.group.groupmuse`, `bot.wass.*`) | C + B | 3 ops; `WassCreateGroupMuseMutation` apareceu pela primeira vez na 47.6 | gates 33864, 37866 |
| Código de convite e upsell do Muse | C + B | `HatchMuseInviteCodeGetMutation`; motivos de recusa como `under_18`, `business_app`, `companion_device`, `cvm_disabled` | descritor 46337 |
| Canais passam para Chats | C + B | máquina de estados do cliente documentada (`channels_folder`, `chats_review`, `chats_countdown_final_day`, `migration_complete`, `chats_rollback`, `rolled_back`); as ops datam da 41.6 | gate AB 38695 |
| Chat incógnito com Meta AI | C + B | estado documentado | descritor 29865 |
| Business holdouts | C + B | 2 ops | `BizIntegritySignalsManager` |
| Chamadas com óculos inteligentes | C | campos proto na mensagem `Call` do wearable | deep link `whatsapp://smartglasses` |

### 5.3 Deltas de proto

Método: match de assinatura independente de nome. Consumer: 1046 idênticas, 37 alteradas, 16 novas sem par, 12 antigas sem par. Business: 924 / 30 / 15 / 11. Linhas de tipo map (`configOverrides`, `threads`, `guestThreads`, `localSettings`, `subfield`, `parameters`, `messageKeys`) aparecem como alteradas quando o tipo do holder do map mudou no extractor; não são mudanças no wire, a menos que verificadas linha a linha (`found`, nota de método).

| Campo(s) | Host (id 2.27.2.2) | Leitura | Tier |
|---|---|---|---|
| `SyncActionValue` **103** `teeClusterAssignmentAction`, **104** `channelsFolderChatPreferenceAction`, **105** `labelScheduleAction` | `PXV` (Business `C0375F1n`) | atribuição de cluster TEE (nova string `tier` na action, enum do cliente apenas `DEBUG` e `RC`), preferência de pasta de canais, agendamentos de lista (silenciar/ocultar fora do horário) | `found` (campos), `inferred` (semântica) |
| `Message` **35** `albumId` (bytes), **36** `albumIndex`, **37** `albumCount` | `PXT` | ids de agrupamento de álbum; a UI de álbum já existia | `found` |
| **46** `responsePartMetadata`, **47** `promptTemplateMetadata`, **48** `streamPhase` (enum) | `C0257DAw` | metadados de streaming de resposta GenAI (`inferred`) | `found` (campos), host `unknown` (U24) |
| **22** `senderDeviceId` (uint32) | `C0488PYn` | host não resolvido | `found`, host `unknown` (U24) |
| Estado de agente / Hatch: **20** `agentStateRootKey` (bytes), **9** `admissionRefusalReason`, **10** `agentStateRootStatus`, **4** `activationVariant`, **4** `handoffSkip`, **6** `sentByAgentPairingId` | `C0477PYc`, `C0479PYe`, `D83`, `PWQ`, `C28Y` | raiz de estado do agente e mensagens de admissão (`inferred`) | `found` (campos) |
| Perfil de handshake / auth: **12** `serverAuthProfile`, **6** `altKey`, **8** `certificateProfile`, **4** `offeredSuite` | `C1lg`, `C28Z`, `C0170D7k` | apenas nomes | `found` (campos), papel `unknown` |
| Chamadas com óculos inteligentes: `Call` **19** `hfpGatewayMac`, **20** `hfpCompanionMac`; **16/17** os mesmos MACs em `DAM`; **7** `hostRestoresCamera` (`D9N`); **14** `calleeIdType` (`DAB`); **3** `predefinedCallId` (`D6I`); **12** `phoneOffline` (`PXH`) | conforme listado | engine de chamada do wearable | `found` |
| **70** `unreadReplyToMyMessageCount` (`C0241DAd`), **7** `isGroup` (`C0448PWz`), **4** `channelsFolder` (`C0171D7l`), **3** `sortOrder` (`PW4`) | conforme listado | contadores e flags; nenhuma UI dark encontrada para o contador | `found` |

Os ids ofuscados rotacionam a cada build: os ids acima valem apenas para a 2.27.2.2 e não devem ser pareados com ids da 49.6, exceto pelo diff de assinatura.

### 5.4 Libs nativas (84 para 89: 63 alteradas, 20 idênticas, 6 novas, 1 removida)

Veredictos: 20 idênticas, 33 só rebuild, 26 menores, 4 substanciais, 6 novas (`found` para diffs de ELF, `nm` e `strings`, `inferred` para matching em nível de função). Detalhe por biblioteca: `WA_NATIVE_LIBS.md` seção 3.

| Mudança | Bibliotecas |
|---|---|
| Substancial | `libar-bundle5.so` (cerca de 24% menor, código de câmera/IGLU movido para fora), `librust.so` (verificador de atestação hatch removido, API JNI Shortcake initiator/PQ-v3 com binding de AAD, 538 para 498 exports), `libwasafe.so` (12,960 para 21,608 B; o stub `WASafeSignalsPrepare` virou uma sonda de VM/emulador), `libwhatsappmerged.so` (perfil Noise híbrido PQ, labels hatch noise-auth v1 para v2, interface de verificador SEV e chip-allowlist) |
| Nova | `libar-bundle6.so`, `libar-bundle7.so`, `libavif_utils_wa.so`, `libdgw-tigon-service.so`, `libmlock.so`, `libtranscription_executorch.so` |
| Removida | `libwa_sandboxed_gifimage.so` (motivo desconhecido, U15); `libfb_sqlite_3530200.so` e `libminscompiler-jni.so` já haviam sumido na 49.6 |
| Toolchain | muitas libs ganharam AArch64 BTI/PAC `.note.gnu.property` e stubs PLT `bti c` (contadas como só rebuild) |
| Bumps de bibliotecas embutidas | {fmt} v9 para v12 (`libar-bundle3`, `libar-bundle4`, `libctsmarttrim-frame-based-native`, `libgraphicsengine-arengineservices-whatsappservicehost-native`), núcleo dav1d 1.5.1, Yoga CSS grid |

As libs nativas do Business na 2.27.2.2 estão empacotadas no superpack e não foram desempacotadas (U13).

### 5.5 Business na 2.27.2.2

| Item | Valor | Tier |
|---|---|---|
| Componentes do manifest | consumer 1123, Business 1305; só Business 306, só consumer 124 | `found` |
| Ops GraphQL persistidas (todos os assets) | consumer 587, Business 793; só Business 234, só consumer 28 | `found` |
| Códigos AB lidos via `A1J` | consumer 4548, Business 4796; compartilhados 4250, só Business 546, só consumer 298 | `found` (códigos), `inferred` (nomes do catálogo 2.26.35.8) |
| Tabelas de padrões AB compiladas | idênticas para todo código, exceto 45720 (só consumer, int 20, nenhum leitor encontrado) | `found` |
| Superfície de dev exclusiva do Business | `DevSettingsActivity` do React Native (`exported=false`, sem launcher, bundle carregado dos assets) | `found` |
| Asset `mex` do Business vs consumer | idêntico byte a byte na 49.5; não recomparado na 2.27.2.2 (U14) | `found` / `unknown` |

---

## 6. Fatos de build, assinatura e canal entre versões

`apksigner verify` foi executado novamente aqui no `base.apk` consumer e Business da 2.27.2.2; a coluna 48.10 é a verificação anterior do research archive.

| Fato | 2.26.48.10 consumer | 2.27.2.2 consumer | 2.27.2.2 Business | Tier |
|---|---|---|---|---|
| Esquemas verificados | v1, v2, v3, v3.1 true; v4 false | igual | igual | `found` |
| Signatário, SDK 33+ | `CN=WhatsApp LLC`, cert SHA-256 `fb920d38...f4a6c2` | igual | igual | `found` |
| Signatário, SDK 24-32 (linhagem v3) | `CN=Brian Acton`, cert SHA-256 `3987d043...5d44` | igual | igual | `found` |
| Source stamp do Google | cert SHA-256 `3257d599...bd6d` | igual | igual | `found` |
| Debuggable / `testOnly` / códigos secretos do dialer | n/a | false / nenhum / nenhum | false / nenhum / nenhum | `found` |
| Canal de release | n/a | `release_channel=beta`, `app_build=beta`, About mostra "Version 2.27.2.2 (Beta)" | igual | `found` |
| Hora de build compilada / expiração | n/a | 2026-12-16 06:05:08 UTC / 2027-02-01 06:05:08 UTC (47 dias) | expiração 06:06:54 UTC (+106 s) | `found` |
| Prioridade da expiração | n/a | pref `software_forced_expiration`, depois `client_expiration_time`, depois constante compilada; o servidor pode forçar via login reason 405 | igual | `found` |
| Opt-in de acesso antecipado | n/a | linha em Settings condicionada por AB 22039 (padrão false); grupo Oxygen `wa_public_beta` | stubbed | `found` |

- Nenhuma mudança de assinatura entre a 48.10 e a 2.27.2.2 (`found`). Os certificados de 41.6, 45.10, 47.6 e 49.6 não foram verificados (U21).
- Contra a 2.25.20.83 (`app_build=release`), cuja expiração era base + (90 + k) dias com jitter por número de telefone, a 2.27.2.2 tem uma única constante de 47 dias após a hora de build (`found`, aritmética); a leitura de canal beta é `inferred`.
- O diálogo de build expirado sempre traz um botão "Leave Testing Program" (`https://play.google.com/apps/testing/<package>`); o código é compartilhado com a 2.25.20.83, então não prova uma trilha beta do Play (`found`).
- A verificação do instalador do Play (`getInstallerPackageName` igual a `com.android.vending`) alimenta o instalador de módulos sob demanda; o comportamento de builds sideloaded é `inferred`.

---

## 7. Afirmações substituídas e corrigidas

| Afirmação anterior | Tag de versão | Correção | Onde |
|---|---|---|---|
| `hatch/cvm` é um cofre de cartão virtual protegido por PIN | resumo `features.md` da 45.10 | CVM é recuperação de identidade de dispositivo / atestação de chip com um OPAQUE PAKE; nenhum campo de cartão | research archive `deep-hatch-cvm.md` |
| Nova mensagem proto `BwaInfo` | diff de proto da 45.10 | rótulo errado do matcher; é o campo 13 de `peerDataOperationRequestMessage` | verificado à mão, `found` |
| Tema de chat ligado a `BwaInfo` | `features.md` da 45.10 | referência cruzada removida; sem relação | research archive `features.md` seção 6 |
| Meta Saves e connection requests são MEX puro | primeira passada da 41.6 | seis persisted queries FOA sobre a bridge WAFFLE | research archive `deep/meta-saves-and-connections.md` |
| `fileSize` e `thumbnail` são campos de mídia de chat | diff de proto da 41.6 | campos de contexto de agente do Meta AI | research archive `deep/media-and-creation.md` |
| `StickerMessage.audio` é uma adição da 41.6 | 41.6 | o oneof já existia na 38.10 | research archive `deep/media-and-creation.md` |
| `p2ppills` pertence a pagamentos | primeira passada da 41.6 | agendamento de compromissos | research archive `deep/payments.md` |
| Private Search é apenas nativo/TEE | `features.md` da 45.10 | o envio da consulta é uma mensagem simples de bot-chat; só a computação PSI é nativa | research archive `deep/private-search-ui.md` |
| Todos os 44 pacotes removidos são exclusões | 45.10 | pelo menos 3 são merges do R8 | seção de removidos de research archive `features.md` |
| As contagens de mensagens proto na 47.6 e 48.10 refletem mudança real | 47.6, 48.10 | artefatos de lacuna de decompile | research archive `NOTE.md` por build |

---

## 8. Referências cruzadas

| Tópico | Relatório |
|---|---|
| Todos os `doc_id`s e as tabelas 49.6 para 2.27.2.2 | `WA_GRAPHQL_MEX_IDS.md` |
| Papéis por biblioteca e deltas da 2.27.2.2 | `WA_NATIVE_LIBS.md` |
| Funcionalidades beta, debug, de desenvolvedor e dark da 2.27.2.2 | `WA_DEV_BETA_FEATURES.md` |
| Agente Hatch/Muse, CVM/Vesta, transporte da VM | `WA_HATCH_MUSE.md` |
| Superfície do app Business | `WA_BUSINESS_APP.md` |
| Usernames e privacidade de número de telefone | `WA_USERNAME.md` |
| Canais (migração, agendamento, contagem de estrelas) | `WA_CHANNELS_NEWSLETTERS.md` |
| Events v2 | `WA_EVENTS.md` |
| Histórico de grupo, comunidades, aprovação de entrada | `WA_GROUP_HISTORY.md`, `WA_GROUPS_AND_COMMUNITIES.md` |
| Contas de organização | `WA_ORG_ACCOUNTS.md` |
| Consentimento de adolescentes | `WA_TEEN_ACCOUNTS.md` |
| Recurso de banimento e RPCs de denúncia de spam | `WA_BAN_SYSTEM_DEEP_EN.md`, `WA_REPORTING.md` |
| Wire de bot-chat do Meta AI, envio do Private Search | `WA_META_AI.md` |
| Ações de app-state (`SyncActionValue` 98-105) | `WA_APPSTATE_SYNC.md` |
| Integridade do cliente, WAFFLE, `libwasafe` | `WA_CLIENT_INTEGRITY.md` |
| Pagamentos, Pix, UPI, IAP | `WA_PAYMENTS.md` |
| Telemetria WAM | `WA_WAM_ANALYTICS.md` |
| Grupos de interop | `WA_INTEROP.md` |
| Stickers | `WA_STICKERS.md` |
| Enquetes | `WA_POLLS.md` |
| Upload de mídia do tema de chat | `WA_MEDIA_UPLOAD.md` |

---

## 9. Notas / limites

- Apenas análise estática (apktool smali, assets, `apksigner`, `nm`, `strings`). Nenhuma linha é `tested`; nada aqui é observação de tráfego.
- Ids ofuscados (`PXV`, `DKo`, `L8f`) rotacionam a cada build e valem apenas para a versão indicada ao lado.
- A versão do header 2.27.2.2 reflete as partes reverificadas aqui (assinatura, `apktool.yml`, contagens de ops dos assets). As seções mais antigas carregam sua tag de build e foram tiradas de evidência do research archive sem nova derivação; notas profundas como `acp2Setting` = 64 não foram reabertas contra um APK.
- Os veredictos de libs nativas em nível de função vêm de matching por fingerprint (tamanho, callees, strings) e superestimam a mudança real; fatos em nível de ELF são `found`.
- As linhas de funcionalidades da 2.27.2.2 descrevem código e padrões compilados, não rollout. O valor de servidor de cada AB prop por conta é `unknown`.
- Tier `found` para números vindos do research archive significa que o research archive os registrou como found; este relatório não os rederivou.

### 9.1 Itens desconhecidos / não verificados

| # | Item | Por que está em aberto |
|---|---|---|
| U1 | versionCode, assinatura e canal de release de 41.6, 45.10, 47.6 | não registrados no research archive; APKs substituídos |
| U2 | Builds 2.26.42.x a 2.26.44.x e 2.26.46.x | nunca analisados; os diffs 41.6 para 45.10 e 45.10 para 47.6 os abrangem |
| U3 | Atribuição de build 38.10 para 41.6 | APK 38.10 não está em disco; `inferred` de evidência commitada |
| U4 | Diff de componentes do manifest e de `strings.xml` 41.6 para 45.10 | nenhum manifest ou resource da 41.6 sobrevive |
| U5 | Diff de pacote/manifest/strings 45.10 a 49.6 e 49.6 a 2.27.2.2 | não executado; as linhas de funcionalidades da 2.27.2.2 vêm da varredura dev/beta, não de um diff de pacotes |
| U6 | Removido-vs-movido para cerca de 39 de 44 pacotes removidos (incl. `infra/push/adm`, `metaai/threads`, `aihub/metaai/product/*`) | nenhuma correlação de sucessor feita |
| U7 | Atribuição de +28 mensagens e +164 campos (41.6 a 45.10); quatro nomes ausentes; `AudienceType` | churn de ofuscação, limites do extractor |
| U8 | Pareamento id-nome dos WAM `sg_*` (96 ids) | divergência de contagem 97 vs 92 |
| U9 | Ausência de `deprecated_lid_session` na 45.10 | handler de stanza-extension não decompilado |
| U10 | Se o caminho legado de wire `FMessageStopGeneration` é código morto | classe inalcançável a partir de debug info |
| U11 | Campo host de `Message` que carrega o wallpaper do tema de chat | não fixado |
| U12 | Primitiva de wire para renomear enquete e remover opção | dispatcher de clique não resolvido |
| U13 | Libs nativas do Business 2.27.2.2 | superpack não desempacotado |
| U14 | Asset `mex` do Business na 2.27.2.2 vs consumer | comparado apenas na 49.5; outros assets do Business não comparados |
| U15 | Por que `libwa_sandboxed_gifimage.so` saiu | nenhum sucessor identificado |
| U16 | Por que `ImagineSpotlightMutation` saiu | renomeação, merge ou migração para o servidor indeterminados |
| U17 | Ponto de chamada de `GroupRevokeAddRequests` | nenhum hit de `const-string` |
| U18 | Estado de rollout no servidor de todas as funcionalidades dark da 2.27.2.2 | apenas estático |
| U19 | Delta de libs 47.5 (85 libs) para 49.6 (84 libs) | não itemizado |
| U20 | Diff direto de proto 45.10 a 49.6 | as contagens da 47.6 e 48.10 são artefatos; nenhum delta encadeado afirmado |
| U21 | Certificado de assinatura de 41.6, 45.10, 47.6, 49.6 | apenas 48.10 (research archive) e 2.27.2.2 (este relatório) verificados |
| U22 | Proto do Business na 2.26.45.7 | nenhum schema Business construído na época |
| U23 | Novidade do pacote de UI de AI Stickers e Group Muse vs 49.6 | apenas as ops foram diffadas |
| U24 | Nomes de classe host dos campos proto 46-48 e 22 da 2.27.2.2 | não resolvidos no smali |
