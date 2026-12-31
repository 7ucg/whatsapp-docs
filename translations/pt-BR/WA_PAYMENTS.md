<!-- src-sha1: 28ce99ebdfd4c7dcb54bf597f6162eb118944777 -->
# WhatsApp Payments — Full RE Report
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
**Escopo:** tipos de mensagem de pagamento no chat (`sendPaymentMessage`, `requestPaymentMessage`, `declinePaymentRequestMessage`, `cancelPaymentRequestMessage`, pagamentos divididos, convite/lembrete de pagamento) e seus campos proto, arquitetura de cliente multi-rail (UPI da Índia, Pix do Brasil, México, Indonésia, rail genérico "UPR"), vinculação de VPA/conta bancária e fluxo de onboarding UPI, a camada embutida de credencial/PIN/vinculação de dispositivo da NPCI ("Common Library", CL), sincronização de status de transação, camadas de criptografia (E2E do chat vs. blob de credencial NPCI), operações GraphQL/MEX de pagamento (doc_ids), regras de auto-leitura de OTP da NPCI, feature flags, tratamento de recusa/código de erro

---

## 1. O que é (visão geral)

O WhatsApp Android envia um protocolo de pagamento no chat compartilhado (tipos de mensagem proto carregados dentro da `Message` E2E normal) mais vários *rails* de pagamento específicos por país, cada um com sua própria UI de onboarding, operações GraphQL e (no caso da Índia) uma biblioteca de credencial de terceiros embutida. Todos os achados são análise estática do APK decompilado; nada foi capturado no tráfego. Tiers: **found** = lido diretamente no código/assets, **inferred** = deduzido do código, **unknown** = não resolvido. Nomes obfuscados são por build e foram resolvidos em 2.26.41.6 a partir de strings estáveis (constantes `FIELD_NUMBER`, nomes de interface AIDL, catálogos de operação GraphQL, nomes de arquivo de asset). **(2.27.2.2)** Todo id obfuscado no corpo abaixo é o id de 2.26.41.6, salvo indicação contrária; os ids de 2.27.2.2 que foram re-resolvidos estão na seção 1.1. Fatos de transmissão (números de campo, doc_ids, ids de flag, tipos de notificação, chaves de string) foram re-verificados contra 2.27.2.2 e estão marcados onde mudaram.

| Camada | Nome/caminho em 2.26.41.6 | Papel |
|-------|------------------------|------|
| Protocolo de mensagem do chat | `DSJ` SendPaymentMessage, `C30605DSz` RequestPaymentMessage, `C30502DPa` DeclinePaymentRequestMessage, `DPZ` CancelPaymentRequestMessage, `DT0`/`C30535DQh` pagamento dividido, `C30586DSg` PaymentInviteMessage, `C43112IrN` PaymentReminderMessage, `DTS` PaymentInfo | campos na seção 2 |
| Pacotes de rail | `com.whatsapp.payments.{common,indiaupi,brazilpay,mexico,indonesia,globalorder,upr,dcp,remittances,split,paymentkey,productinfra,integrity,phoenix}` | um pacote por mercado/rail, seção 3 |
| Biblioteca de credencial UPI da Índia | `org.npci.upi.security.{services,pinactivitycomponent}` (`CLRemoteService`, `CLRemoteServiceImpl`, `BinderC48420LDc`, `GetCredential`) | "Common Library" (CL) embutida da NPCI, seção 6 |
| Auto-leitura de OTP | `assets/npci/npci_otp_rules.json`, consumidor `org.npci.upi.security.pinactivitycomponent.C0315u` | seção 10 |
| Catálogo GraphQL/MEX | `assets/whatsapp-android-www_client_persist_ids.json` (schema `whatsapp`), `whatsapp-android-mex_client_persist_ids.json` (schema `whatsapp_mex`) | doc_ids, seção 9 |
| Handler de push do servidor | `C24410wL` ("PaymentsMessageHandler", log tag `PaymentsMessageHandler`) | `<notification type="pay\|upi\|fbpay\|transaction\|account-recovery\|alert\|...">`, seção 8 |
| Objeto de transação | `F7F` (linha de transação local), `DTS` (wire/history-sync PaymentInfo), construído por `EKY.A00` | seção 8 |

Rails identificados a partir de nomes de pacote/classe (found): **UPI da Índia** (`indiaupi`), **Pix do Brasil** (`brazilpay`), **México** (`mexico`), **Indonésia** (`indonesia`), além de um pacote agnóstico de rail "**UPR**" (`upr` — onboarding, gestão de conta, bubble UI) e uma referência legada ao Meta Pay/Novi ainda presente em código de enum/notificação (`FBPAY`, `NOVI`), embora esses serviços estejam há muito tempo descontinuados — mantidos aqui apenas porque as strings literais ainda existem em 2.26.41.6. As evidências abaixo são marcadas **específicas de India/UPI** ou **gerais** por seção; não assuma que achados sobre UPI se aplicam a Pix/México/Indonésia.

### 1.1 Mapa de ids 2.26.41.6 → 2.27.2.2 (2.27.2.2, found)

Todos os ids rotacionaram. Os ids de 2.27.2.2 vêm da extração proto (`Tools/proto-extractor/research/2.27.2.2`, correspondência de assinatura de campo independente de nome) e de `rg` na árvore smali de 2.27.2.2; os nomes são os nomes proto legíveis, os ids são específicos do build.

| Entidade | 2.26.41.6 | 2.27.2.2 |
|---|---|---|
| SendPaymentMessage | `DSJ` | `C0192D8g` |
| RequestPaymentMessage | `C30605DSz` | `D9T` |
| DeclinePaymentRequestMessage | `C30502DPa` | `C0033D2a` |
| CancelPaymentRequestMessage | `DPZ` | `D2Z` |
| PaymentInviteMessage | `C30586DSg` | `C0189D8d` |
| PaymentReminderMessage | `C43112IrN` | `IBb` |
| SplitPaymentMessage / SplitPaymentUpdateMessage / SplitPaymentParticipant | `DT0` / `C30535DQh` / `C30558DRe` | `D9U` / `D5E` / `D75` |
| PaymentInfo | `DTS` | `DA9` |
| Money / MessageKey / PaymentBackground / MediaData | `C30561DRh` / `BD5` / `DTJ` / `C30588DSi` | `D77` / `D8D` / `C0232D9u` / `C0194D8i` |
| Message / WebMessageInfo / ContextInfo | `C30628DTw` / `C30626DTu` / `C30617DTl` | `C0260DAz` / `DAr` / `C0242DAe` |
| PaymentsMessageHandler | `C24410wL` | `X.15C` (`smali/X/15C.smali`, strings de log `onPaymentTransactionStatusUpdate`, `onPaymentConsumerStatusUpdate`) |
| Accessor de prefs de pagamentos (`com.whatsapp_payment_preferences`) | n/a | `X.15R.A03()` (research archive g18) |
| Gerenciador do mapa de erros | unknown | `X.IFM` + callback `X.Jfi` (seção 12.3) |
| Consumidor NPCI CL (OTP) | `C0315u` | `o000O0O0` (seção 10) |
| Binder AIDL do CL, espelho cl18 | `BinderC48420LDc` | `X.UbX` (seção 6.4) |
| `PaymentsMexGraphQlClient$ApiEventCallBuilder` | mesmo nome | mesmo nome (classe ainda presente, `com.whatsapp.payments.indiaupi.common.graphql`) |

`F7F` (linha de transação local), `EKY.A00` (builder de PaymentInfo), `D8X.A00`/`C13G`, os ids de enum USync na seção 8.2 e os callers compartilhados `C42325Iq9`/`C42327IqB`/`RunnableC42211IoJ` na seção 9.2 **não** foram re-resolvidos em 2.27.2.2; permanecem como ids de 2.26.41.6.

---

## 2. Tipos de mensagem de pagamento e campos proto

### 2.1 Posicionamento em `Message` (found)

Todos os tipos de mensagem de pagamento são campos diretos da proto de nível superior `Message` (`C30628DTw`, mesma classe documentada em `WA_MESSAGE_SECRETS.md`). A maioria das submensagens de pagamento **não** expõe constantes `FIELD_NUMBER` públicas na própria `Message`; os números abaixo foram recuperados decodificando a string de message-info compactada (`GeneratedMessageLite`) da classe (uma codificação reproduzível de 2 ou 3 caracteres por campo: caractere do número do campo, caractere marcador de tipo, caractere de índice do has-bit; o índice do has-bit incrementa exatamente um por entrada ao longo da mensagem completa de ~150 campos, o que é uma forte verificação interna de consistência sobre a decodificação).

| Campo (Message) | Número | Tipo |
|---|---|---|
| `sendPaymentMessage` | **16** | `SendPaymentMessage` (`DSJ`) |
| `requestPaymentMessage` | **22** | `RequestPaymentMessage` (`C30605DSz`) |
| `declinePaymentRequestMessage` | **23** | `DeclinePaymentRequestMessage` (`C30502DPa`) |
| `cancelPaymentRequestMessage` | **24** | `CancelPaymentRequestMessage` (`DPZ`) |
| `paymentInviteMessage` | **44** | `PaymentInviteMessage` (`C30586DSg`) |
| `splitPaymentMessage` | **125** (2.27.2.2; mesmo número na extração de 2.26.41.6) | `SplitPaymentMessage` (`DT0`; 2.27.2.2 `D9U`) |
| `splitPaymentUpdateMessage` | **128** (2.27.2.2; igual em 2.26.41.6) | `SplitPaymentUpdateMessage` (`C30535DQh`; 2.27.2.2 `D5E`) |
| `paymentReminderMessage` | **124** (2.27.2.2; igual em 2.26.41.6) | `PaymentReminderMessage` (`C43112IrN`; 2.27.2.2 `IBb`) |

Números 16/22/23/24/44 re-confirmados na extração proto de 2.27.2.2 (found). O classificador de stanza `<message type="pay">` (compartilhado com outros add-on types) está documentado em `WA_MESSAGE_SECRETS.md`, na seção sobre o seletor de tipo (`AbstractC30999De0.A02`); não re-derivado aqui.

### 2.2 SendPaymentMessage (`DSJ`, found)

| Campo | Número | Tipo | Uso |
|---|---|---|---|
| `noteMessage` | **2** | `Message` (`C30628DTw`) | a "nota" anexada a um pagamento é ela mesma uma `Message` completa (normalmente carrega apenas um `extendedTextMessage` ou sticker) |
| `requestMessageKey` | **3** | `MessageKey` (`BD5`) | presente quando este envio é uma resposta a um `requestPaymentMessage` anterior |
| `background` | **4** | `PaymentBackground` (`DTJ`) | seção 2.7 |
| `transactionData` | **5** | string | opaco; o valor padrão no código decompilado é uma constante de string vazia compartilhada, não um default real |
| `gift` | **6** | `Gift` (2.27.2.2 `C0195D8j`) | **(adicionado após 2.26.41.6; visto pela primeira vez na extração de 2.26.48.10, presente em 2.27.2.2, found)** sub-campos `version` **1** uint32, `look` **2** string, `design` **3** uint32, `seed` **4** int64, `occasion` **5** enum (`DdP`, labels apagados). Liga-se à UI de presentes do UPI da Índia `com.whatsapp.payments.indiaupi.gifting.*` (`IndiaUpiGiftActivity`, `GiftRevealActivity`, `GiftBubbleArtView`; apenas consumidor segundo o research archive, found); a ligação do campo com a UI é `inferred` a partir dos nomes |

O número de campo 1 está não utilizado/reservado (sem constante `FIELD_NUMBER` para ele).

### 2.3 RequestPaymentMessage (`C30605DSz`, found)

| Campo | Número | Tipo | Uso |
|---|---|---|---|
| `currencyCodeIso4217` | **1** | string | código ISO 4217 |
| `amount1000` | **2** | uint64 (corrigido: estava escrito int64; a extração mostra `uint64` em 2.26.41.6 e 2.27.2.2) | valor × 1000 (ponto fixo, sem decimais no valor transmitido) |
| `requestFrom` | **3** | string | identificador do solicitante (string de JID observada nos call sites) |
| `noteMessage` | **4** | `Message` | mesmo padrão da 2.2 |
| `expiryTimestamp` | **5** | int64 | segundos unix |
| `amount` | **6** | `Money` (`C30561DRh`) | valor estruturado, seção 2.7 |
| `background` | **7** | `PaymentBackground` (`DTJ`) | seção 2.7 |

### 2.4 DeclinePaymentRequestMessage / CancelPaymentRequestMessage (found)

Ambas as mensagens são mínimas — um único campo referenciando a solicitação original:

| Classe | Campo | Número | Tipo |
|---|---|---|---|
| `DeclinePaymentRequestMessage` (`C30502DPa`) | `key` | **1** | `MessageKey` (`BD5`) |
| `CancelPaymentRequestMessage` (`DPZ`) | `key` | **1** | `MessageKey` (`BD5`) |

**Nenhuma das duas mensagens carrega um campo de motivo/código de erro.** Decline e cancel são no-ops de protocolo além de "esta solicitação (identificada por `key`) foi recusada/cancelada" — qualquer texto de motivo mostrado na UI é apenas local, não parte do payload transmitido (found: não existe um segundo campo em nenhuma das classes; ver seção 12).

### 2.5 Pagamentos divididos (found)

`SplitPaymentMessage` (`DT0`):

| Campo | Número | Tipo |
|---|---|---|
| `splitId` | **1** | string |
| `totalAmount` | **2** | `Money` |
| `description` | **3** | string |
| `requesterJid` | **4** | string |
| `participants` | **5** | repeated `SplitPaymentParticipant` (`C30558DRe`) |
| `createdAtMs` | **6** | int64 |
| `contextInfo` | **17** | tipo semelhante a `MessageContextInfo` (`C30617DTl`; em 2.27.2.2 o campo 17 é `C0242DAe`, cujos primeiros campos `stanzaId` 1 / `participant` 2 correspondem a `ContextInfo`, então "semelhante a MessageContextInfo" é melhor lido como `ContextInfo`) |

`SplitPaymentParticipant` (`C30558DRe`; 2.27.2.2 `D75`): `jid` (**1**, string), `amount` (**2**, `Money`), `status` (**3**, enum `Dc9`, labels apagados) (found na extração de 2.27.2.2).

`SplitPaymentUpdateMessage` (`C30535DQh`): `splitId` (**1**, string), `participantJid` (**2**, string) — um ping de status por participante, sem payload próprio de valor/status.

### 2.6 PaymentInviteMessage / PaymentReminderMessage (found)

`PaymentInviteMessage` (`C30586DSg`): `serviceType` (**1**, int/enum — ligado aos códigos de serviço `UPI`/`PIX`/`NOVI`/`FBPAY` vistos na seção 8), `expiryTimestamp` (**2**, int64), `incentiveEligible` (**3**, bool), `referralId` (**4**, string), `inviteType` (**5**, int/enum).

`PaymentReminderMessage` (`C43112IrN`):

| Campo | Número | Tipo |
|---|---|---|
| `reminderId` | **1** | string |
| `instanceId` | **2** | string |
| `description` | **3** | string |
| `frequency` | **4** | int/enum |
| `status` | **5** | int/enum |
| `payeeVpa` | **6** | string |
| `payeeJid` | **7** | string |
| `payerJid` | **8** | string |
| `amount` | **9** | `Money` |

`payeeVpa` (campo 6) é um **campo VPA literal no protocolo de transmissão** — confirmação direta a nível de proto de que endereços de pagamento virtual (VPA) do UPI viajam dentro de mensagens de chat, não só por canais laterais GraphQL.

### 2.7 Tipos de suporte (found)

| Tipo | Classe | Campos |
|---|---|---|
| `Money` | `C30561DRh` | `value` (**1**, int64), `offset` (**2**, uint32 — deslocamento do ponto decimal; corrigido de int32, a extração mostra `uint32` em ambas as versões), `currencyCode` (**3**, string) |
| `MessageKey` | `BD5` | `remoteJid` (**1**, string), `fromMe` (**2**, bool), `id` (**3**, string), `participant` (**4**, string) |
| `PaymentBackground` | `DTJ` | `id` (**1**, string), `fileLength` (**2**, uint64), `width` (**3**, uint32), `height` (**4**, uint32), `mimetype` (**5**, string), `placeholderArgb` (**6**, fixed32), `textArgb` (**7**, fixed32), `subtextArgb` (**8**, fixed32) (tipos corrigidos conforme a extração em 2.26.41.6/2.27.2.2; o relatório antes escrevia int64/int32), `mediaData` (**9**, `MediaData` `C30588DSi`), `type` (**10**, enum) |

### 2.8 PaymentInfo — objeto de status de transação (found)

`DTS` ("PaymentInfo") **não** é um tipo de mensagem de chat; é anexado ao `WebMessageInfo` (`C30626DTu`, o carrier de history-sync/companion documentado em `WA_MESSAGE_SECRETS.md`) como `paymentInfo_` e `quotedPaymentInfo_`. Representa o status conhecido atual de uma transação de pagamento, construído a partir da linha de transação local por `EKY.A00`:

| Campo | Número | Tipo | Nota |
|---|---|---|---|
| `currencyDeprecated` | **1** | enum | legado |
| `amount1000` | **2** | uint64 | (tipo corrigido de int64) |
| `receiverJid` | **3** | string | |
| `status` | **4** | enum | status grosseiro |
| `transactionTimestamp` | **5** | uint64 | (tipo corrigido de int64) |
| `requestMessageKey` | **6** | `MessageKey` | |
| `expiryTimestamp` | **7** | uint64 | (tipo corrigido de int64) |
| `futureproofed` | **8** | bool | definido quando o objeto de transação local do remetente não tem moeda/valor resolvível (escape hatch de evolução de schema) |
| `currency` | **9** | string | |
| `txnStatus` | **10** | enum | status mais detalhado (nível NPCI), enum separada de `status` |
| `useNoviFiatFormat` | **11** | bool | flag legada de formato de exibição do Meta Pay/Novi |
| `primaryAmount` | **12** | `Money` | |
| `exchangeAmount` | **13** | `Money` | exibição cross-currency |

Os **nomes** das constantes da enum `status`/`txnStatus` são apagados pelo obfuscador no nível de bytecode javalite (restam apenas ordinais + classes `EnumVerifier`); o mapeamento ordinal→label é `unknown` nesta passada. `EKY.A00` lê a moeda/valor do objeto de transação local e, quando ausente, define `futureproofed=true` em vez de adivinhar — found no código (guard `f7fA00.A03 == 5 || !f7fA00.A0N()`).

---

## 3. Arquitetura de cliente multi-rail ("payment-common-library")

O código de pagamento é organizado como um pacote de UI/infraestrutura compartilhado mais um pacote por rail de mercado (found, pelo layout de pacotes sob `com.whatsapp.payments`):

| Pacote | Rail | Conteúdo (found) |
|---|---|---|
| `common` | compartilhado | `p144ui` (bottom sheets de pagamento genéricos, configurações, histórico de transações, seletores de método), `pin` (UI de entrada de PIN compartilhada entre rails), `paymentkeys`, `compliance`, `care` (CSAT), `qpl` (marcadores de logging de qualidade/performance) |
| `indiaupi` | UPI da Índia | onboarding, vinculação de banco/VPA, mandates, pagamento de contas, UPI Lite, QR, recuperação de conta — seção 4 |
| `brazilpay` | Pix do Brasil | gestão de chave Pix, cadastro biométrico/passkey, CPF |
| `mexico`, `indonesia` | rails locais | presentes como pacotes; não explorados além da existência nesta passada (detalhe `unknown`) |
| `upr` | agnóstico de rail | `nux` (onboarding), `accountmanagement`, `bubble` (sheet de opções de pagamento no chat), `shared` (seletores de instituição/tipo de conta) — mapeia para as operações GraphQL `GenUprPaymentConfig`/`GenUprPaymentConfigForViewer` (seção 9); a expansão de "UPR" não é explicitada em nenhuma string encontrada (`inferred`: "Universal/Unified Payment Rail") |
| `mpwwallet`, `alerts` | misto | **(2.27.2.2, found)** presentes como pacotes sob `com.whatsapp.payments`: `mpwwallet` = `MpwWalletActivity`/`MpwWalletSectionView` (documentado pela primeira vez pelo research archive em 2.26.45.10, liga-se às ops `WaWallet*`), `alerts` = `AlertCardListActivity`/`AlertCardListFragment`; não estão na lista de pacotes de 2.26.41.6 acima |
| `globalorder`, `remittances`, `split`, `paymentkey`, `productinfra`, `integrity`, `dcp`, `phoenix` | misto | presentes como pacotes (todos ainda presentes no consumidor 2.27.2.2); `integrity` contém um bottom sheet de "fricção" de pagamento (UI de risco/step-up), `dcp` e `phoenix` não tiveram arquivos resolvidos sob seus dois níveis superiores de diretório nesta passada (`unknown`) |

O transporte GraphQL cross-rail é envolvido por `PaymentsMexGraphQlClient$ApiEventCallBuilder` (`com.whatsapp.payments.indiaupi.common.graphql`, apesar do nome do pacote é o wrapper de chamada MEX compartilhado, found) — decora toda chamada MEX de pagamento com callbacks de início/sucesso/falha de logging QPL/evento (`FDA.BYz`) antes de delegar ao transporte subjacente `InterfaceC17070jD`. Esta é a correspondência mais próxima neste build de uma "biblioteca comum de pagamento" no nível do **cliente**: uma classe wrapper de chamada obfuscada, reutilizada pelos gerenciadores GraphQL do UPI da Índia (`IndiaUpiChangeMpinGraphqlManager`, `IndiaUpiCheckBalanceGraphqlManager`, `IndiaUpiEnrollIncentiveGraphqlManager`, etc. — found, mesmo pacote). **(2.27.2.2)** `PaymentsMexGraphQlClient$ApiEventCallBuilder`, `IndiaUpiChangeMpinGraphqlManager` e `IndiaUpiEnrollIncentiveGraphqlManager` ainda existem em `indiaupi.common.graphql`; uma classe chamada `IndiaUpiCheckBalanceGraphqlManager` **não** foi encontrada (a string `CheckUpiBalance` agora está na obfuscada `X.K3A`; `IndiaUpiCheckBalanceActivity` existe em `indiaupi.ui`). O mesmo pacote também contém `IndiaUpiGetAccountsGraphqlManager`, `IndiaUpiGetBankListGraphqlManager`, `IndiaUpiGetPaymentLinkMetadataGraphqlManager`, `IndiaUpiCheckDeviceRegistrationGraphqlManager`, `IndiaUpiGraphqlQueryExecutor`, `IndiaUpiGraphqlRequestRunner` (found).

Separadamente, a Índia embarca uma biblioteca **de terceiros** embutida sob o pacote de propriedade da NPCI `org.npci.upi.security.*` (não `com.whatsapp.*`) — esta é a "CL" ("Common Library") referenciada pelos próprios assets `.properties` da NPCI (`version.properties`, `validation.properties`, `cl-*.properties`) e é coberta na seção 6. **(2.27.2.2)** O Business `com.whatsapp.w4b` embarca seu próprio código `payments.indiaupi.smb.*` / `brazilpay.smb.*` (research archive, found) e, dos assets CL, apenas `version_cl_1.5.properties`; nenhuma referência smali a `org/npci` foi encontrada no Business (re-verificação do research archive, found). Todos os achados de CL abaixo são apenas do app consumidor. O vocabulário dos próprios assets NPCI (`salt`, `payInfo`, `controls`, `configuration`, `trust`, `keyXmlPayload`, `keyCode`) corresponde exatamente às strings de chave de bundle encontradas nas implementações `CLRemoteService.Acc`/`Acf` deste build (seção 6) — corroboração direta, neste build, de uma análise anterior apenas de assets. A expansão literal "Common Library" ainda não é explicitada em nenhuma string (`inferred`, agora corroborada pelos próprios nomes de classe `CLRemoteService`/`CLResultReceiver`/`CLRemoteServiceImpl`, o que é evidência nova desta passada).

---

## 4. Vinculação de VPA/conta bancária e onboarding UPI (específico da Índia)

Nomes de activity recuperados de `com.whatsapp.payments.indiaupi.*` (found, apenas existência e nomenclatura de classe — a ordem exata de navegação entre elas é `inferred` a partir da nomenclatura e NÃO rastreada via grafos de intent nesta passada):

| Etapa | Activity/Fragment |
|---|---|
| Entrada / proposta de valor | `IndiaUpiPaymentsValuePropsActivity`, `IndiaUpiPaymentsValuePropsBottomSheetActivity`, `IndiaUpiPaymentsTosActivity` |
| Verificação de SIM | `IndiaUpiSimPickerDialogFragment`, `IndiaUpiSimVerificationActivity` |
| Seleção de banco | `IndiaUpiBankPickerActivity` (pacote `onboarding`), `IndiaUpiBankAccountPickerActivity` |
| Verificação de identidade/cartão | `IndiaUpiDebitCardVerificationActivity`, `IndiaUpiAadhaarCardVerificationActivity`, `IndiaUpiDobPickerActivity` |
| Vinculação de dispositivo | `IndiaUpiDeviceBindStepActivity` (ver seção 6 para a criptografia por trás desta etapa) |
| Configuração de PIN | `IndiaUpiPinPrimerDialogFragment` / `...FullSheetActivity`, `IndiaUpiPinHandlerActivity`, `IndiaUpiPinSetUpCompletedActivity`, `IndiaUpiChangePinActivity`, `IndiaUpiForgotPinDialogFragment` (**2.27.2.2: apenas este nome de classe não foi encontrado na árvore smali; os demais nomes desta tabela foram todos encontrados**) |
| Conclusão | `IndiaUpiBankAccountAddedLandingActivity`, `IndiaUpiPaymentsAccountSetupActivity` |
| Mapeador de número para VPA | `IndiaUpiMapperValuePropsActivity` → `IndiaUpiMapperLinkActivity` → `IndiaUpiMapperPendingActivity` → `IndiaUpiMapperConfirmationActivity`; `IndiaUpiCreateCustomNumberActivity` para um número de celular não padrão |
| Resolução de contato VPA | `IndiaUpiVpaContactInfoActivity`, `IndiaUpiSendPaymentToVpaFragment` |

"Mapper" aqui é o termo da própria NPCI para o serviço de diretório número de telefone↔VPA; as quatro activities `mapper.register.*` implementam esse sub-fluxo de registro específico (found: caminho de pacote `indiaupi.p148ui.mapper.register`).

Operações GraphQL relevantes para a vinculação com variáveis verificadas em call-site (found em 2.26.41.6; doc_ids re-verificados contra o asset de 2.27.2.2, de `com.whatsapp.payments.indiaupi.common.graphql.*` e classes `X/*` relacionadas; ver seção 9 para o catálogo completo):

| Operação | doc_id | Variáveis (found) |
|---|---|---|
| `GetUpiBankList` | `27764018976534565` | `account_type`, `provider_type`, `request` |
| `GetUpiAccounts` | `25691302307224710` | `bank_code`, `device_id`, `provider_type`, `account_type` |
| `GetUpiToken` | `37628063080114238` (**mudou desde 2.26.41.6, relido em 2.27.2.2**: rotacionado em 2.26.47.6, era `25639185495767704`) | `challenge`, `device_id`, `token_type`, `provider_type` |
| `GenCreatePaymentKey` | `24662763616751127` | `add_bank`, `account_holder_name`, `display_name`, `payment_method_type`, `payment_account`, … (superconjunto ruidoso, caller compartilhado entre várias ops — ver ressalva na seção 9) |
| `SetUpiChangeMpin` | `27149786891388216` | `credential_fbid`, `device_id`, `new_mpin`, `old_mpin`, `seq_no`, `upi_bank_info`, `vpa` |

---

## 5. Configuração/onboarding de pagamento (geral, cross-rail)

O pacote `upr` implementa uma shell de onboarding agnóstica de rail: `UprOnboardingActivity` → `UprOnboardingFragment` → `UprAccountTypePickerBottomSheet` → `AddPaymentMethodFragment` / `UprInstitutionPickerBottomSheet` (found, apenas nomes de classe; ordem do fluxo `inferred`). A gestão de conta após a configuração passa por `UprAccountManagementActivity`/`UprAccountManagementListFragment`, e o gatilho de pagamento no chat aparece via `UprPaymentOptionsBottomSheet`/`UprPaymentAccountDetailBottomSheet` (pacote "bubble" — o sheet flutuante de opções de pagamento aberto a partir de um chat).

A configuração server-side para essa shell é obtida via `GenUprPaymentConfig` (doc_id `26905963415743456`) e `GenUprPaymentConfigForViewer` (doc_id `37307071662269517`) — found no catálogo de doc_id, não verificado independentemente por call-site nesta passada (variáveis `unknown`). **(2.27.2.2)** ambos os doc_ids inalterados (found no asset www de 2.27.2.2).

---

## 6. "Common Library" (CL) da NPCI: credencial, PIN e vinculação de dispositivo (específico de India/UPI)

### 6.1 Arquitetura (found)

A entrada de PIN e o tratamento de credenciais bancárias do UPI da Índia são delegados a um serviço Android AIDL embutido, de propriedade da NPCI, totalmente separado do próprio código `com.whatsapp.*` do WhatsApp:

```
org.npci.upi.security.services.CLRemoteService      <- AIDL interface
org.npci.upi.security.services.CLResultReceiver     <- AIDL callback interface
org.npci.upi.security.pinactivitycomponent.CLRemoteServiceImpl  <- Android Service, binds the AIDL
org.npci.upi.security.pinactivitycomponent.BinderC48420LDc      <- Binder implementation of CLRemoteService
org.npci.upi.security.pinactivitycomponent.GetCredential        <- PIN-entry Activity launched by the binder
org.npci.upi.security.pinactivitycomponent.Keypad               <- on-screen keypad widget
```

Métodos de `CLRemoteService` (found, assinaturas de interface): `AQR(otpResultJson)`, `AZO(mode, nonce)` (desafio-resposta de vinculação de dispositivo, seção 6.2), `Acc(...)`/`Acf(...)` (inicia a activity de PIN com um bundle de credencial), `BBj(...)` (leitura de saldo), `BVz/CRh/CRi(...)` (validação de certificado/estado do dispositivo), `BW1()` (verificação de integridade do dispositivo).

### 6.2 Vinculação de dispositivo e troca de credenciais (found)

`BinderC48420LDc.AZO(mode, nonce)`:
- modo "initial": constrói `deviceId|randomHex|nonce`, criptografa com RSA contra um certificado NPCI embutido (`MYU.A00`), codifica em base64, retorna `"2.3-v1.8|" + ciphertext`. O prefixo `2.3-v1.8` é uma tag de versão de protocolo CL fixa no código (literal, found).
- modo subsequente: deriva uma chave AES do registro de credencial armazenado, criptografa com AES/GCM a mesma tripla `deviceId|randomHex|nonce` com um IV aleatório novo, retorna `ciphertext|iv` sob o mesmo prefixo de versão.

`BinderC48420LDc.Acc`/`Acf` constroem um `Bundle` com as chaves `keyCode`, `keyXmlPayload`, `controls`, `configuration`, `salt`, `payInfo`, `trust`, `languagePref` e iniciam a activity `GetCredential` com ele (found, chaves de string literais) — este é exatamente o vocabulário que uma análise anterior apenas de assets de `version.properties`/`validation.properties` inferiu que o esquema "CL" usaria (`salt`, `payInfo`); o código deste build confirma que essas são chaves de bundle reais em tempo de execução, não apenas placeholders de arquivo de asset.

`C51962N8y` (helper de criptografia usado em todo o binder):
- `A00`: gera um **par de chaves RSA-2048 dentro do Android KeyStore**, `CN=NPCI_CERT`, SHA-512/PSS, requer hardware seguro (`isInsideSecureHardware()`, lança exceção caso contrário) e (dependendo do SDK) autenticação do usuário dentro de uma janela de validade curta — esta é a chave de vinculação de dispositivo.
- `A03`/`A04`: AES/GCM-NoPadding, tag de 128 bits, chave e IV fornecidos explicitamente pelo chamador — criptografia/descriptografia no nível de sessão.
- `A02`: digest SHA-256 (hash do desafio).
- `A01`: descriptografa uma string no formato `ciphertext|iv` usando uma chave AES armazenada — pareado com o formato de saída do `AZO` acima.

`BinderC48420LDc.BW1()` executa uma verificação de root/adulteração (tags de build, caminhos comuns do binário `su`, probe `which su`) **e** verifica se a chave RSA recém-gerada é backed por StrongBox/TEE; uma verificação falha faz `BW1()` retornar `false`, o que bloqueia o caminho de emissão de credencial a montante (found: valor booleano de retorno consumido pelos caminhos de lógica `CRh`/`CRi`, não rastreado independentemente até uma mensagem de UI).

### 6.3 O que isso significa para o conteúdo da mensagem

O MPIN do UPI em si nunca aparece em uma mensagem de chat nem nos campos proto da seção 2 deste relatório — é tratado inteiramente dentro da activity `GetCredential` e trocado com o banco emissor/switch da NPCI através da camada RSA/AES acima, produzindo um *blob de credencial* opaco que é o que eventualmente chega às variáveis GraphQL como `new_mpin`/`old_mpin`/`mpin` em `SetUpiChangeMpin`/`CheckUpiBalance` (seção 9). Que a string que uma variável GraphQL realmente carrega já esteja criptografada pela NPCI (em vez de texto plano do cliente protegido apenas por TLS) é **inferred** a partir do propósito do fluxo CL que a precede, não confirmado independentemente ao ler o conteúdo de bytes do call site GraphQL.

### 6.4 Layout de 2.27.2.2: duas gerações de CL lado a lado (found, salvo indicação contrária)

Os nomes de classe de 6.1/6.2 são de 2.26.41.6. Em 2.27.2.2 os mesmos conceitos de CL são embarcados duas vezes no app consumidor (Business: sem código CL, seção 3):

| Aspecto | Espelho legado `com.whatsapp.npci.cl18.org.npci.upi.security.*` | `org.npci.upi.security.*` de nível superior |
|---|---|---|
| Manifest | serviço `CLRemoteServiceImpl` (action `com.whatsapp.npci.cl18.org.npci.upi.security.services.CLRemoteService`), `GetCredential`, `UserAuthInfoActivity` | `GetCredential`, `UserAuthInfoActivity` com `android:process=":npci"`, mais o serviço host `com.whatsapp.security.npci.NpciClHostService` em `:npci` |
| Binder AIDL | `X.UbX` implementa o `CLRemoteService` do cl18; métodos da interface `AjX`, `AjY`, `BIi`, `Bb2`, `Bb3`, `Ci5`, `Ci6`, `execute`, `getChallenge`, `registerApp` | `CLRemoteService` com nomes legíveis: `execute`, `getBalance`, `getChallenge`, `getClVersion`, `getConsentData`, `getCredential`, `getCredentialIntent`, `isBound`, `isOfflineSupported`, `offlineTxnFlow`, `registerApp`, `registerState`, `registerVaultOnboarding`, `removeBioAuthData`, `unBindData`, `unBindDevice`; fachada `org.npci.upi.security.services.CLServices` com tipos de serviço `UPI` e `ERUPEE` |
| Chaves de bundle | `keyCode`, `keyXmlPayload`, `controls`, `configuration`, `salt`, `payInfo`, `trust`, `languagePref` em `AjX`/`AjY` (também `org.npci.upi.language.pref`) | mesmas chaves em `o0000O00` / `OooOo` |
| Tag `2.3-v1.8\|` | `X.UbX.getChallenge` (também `X.VMx`) | `o000000O`, `Oooo000` |

O mapeamento dos nomes de método de 6.1 para a interface cl18 é **inferred** a partir de literais de string compartilhados, não rastreado método a método: `Acc`/`Acf` → `AjX`/`AjY` (construção do bundle), `AZO` → `getChallenge` (modo `initial`, join com `\|`, `AES/GCM/NoPadding`, `2.3-v1.8\|`), `BW1` → `Bb3` (`test-keys`, caminhos `su`, `which su`, AndroidKeyStore, RSA, `demo_key`), `CRh`/`CRi` → `Ci5`/`Ci6` (`STATE`/`DEVICE-CERT`, `ACSTATUS`/`DA`), `BBj` → `BIi` (`BAL`, `PendingTxn`, `ServerRiskParams`), `AQR` → `execute` (`TRIGGERED_OTP_RESPONSE`, `TRIGGERED_AADHAAR_OTP_RESPONSE`). Qual geração o fluxo de pagamento seleciona em tempo de execução é `unknown` (também unknown no research archive).

Material de chave (2.27.2.2): `CN=NPCI_CERT` é definido no helper estático compartilhado `X.UZJ.A0l`; os callers são `X.Vsk` (RSA-2048, padding de criptografia OAEP, propósitos encrypt+decrypt), o `o0ooOOo` de nível superior e o legado `X.WGu` (RSA com digest SHA-512 e padding de assinatura PSS, autenticação do usuário exigida; `isInsideSecureHardware` é lido em ambos). **Novo vs 6.2:** o `o0ooOOo` de nível superior e `Oooo0` definem `setAttestationChallenge` (attestation de chave por hardware); `X.WGu` não (found). A afirmação de 6.2 "RSA-2048, SHA-512/PSS, hardware seguro" é portanto confirmada para o caminho legado e ainda não verificada quanto ao tamanho de chave da chave PSS no caminho de nível superior.

---

## 7. Camadas de criptografia: E2E do chat vs. blob de credencial NPCI

Duas camadas de criptografia independentes estão envolvidas em um pagamento, e não devem ser confundidas (seção 13):

| Camada | Protege | Mecanismo | Evidência |
|---|---|---|---|
| E2E da mensagem de chat | a proto `Message` inteira, incluindo todos os campos da seção 2 (valor, nota, VPA em `payeeVpa`, JIDs, referências `MessageKey`) | criptografia de sessão padrão do WhatsApp via protocolo Signal/Noise — fora do escopo deste relatório, ver outros relatórios de RE para essa camada | não re-derivado aqui |
| Blob de credencial/vinculação de dispositivo da NPCI | MPIN, desafio-resposta de vinculação de dispositivo, payloads de verificação de risco trocados com o banco emissor via NPCI | RSA-2048 (KeyStore, vinculado a TEE, `CN=NPCI_CERT`) para vinculação de dispositivo; AES/GCM-128 com IV explícito para dados de sessão; SHA-256 para hash de desafio | seção 6.2, found |

A segunda camada é **específica de India/UPI** e roda abaixo/antes da chamada GraphQL, nunca dentro da proto `Message` do chat. Não foi encontrada uma camada AES/RSA específica de pagamento para Pix do Brasil ou México nesta passada (`unknown` — não explorado).

---

## 8. Sincronização de status de transação

### 8.1 Objeto local e history sync (found)

`F7F` é o objeto de transação de pagamento em memória/local (obtido via `D8X.A00(c13g)` a partir da linha de mensagem genérica `C13G`). `EKY.A00` converte-o no `PaymentInfo` (`DTS`, seção 2.8) de nível de transmissão anexado a `WebMessageInfo.paymentInfo_`/`quotedPaymentInfo_` para exportação via history-sync/companion.

### 8.2 Atualizações de status enviadas pelo servidor (found, `C24410wL` "PaymentsMessageHandler"; **2.27.2.2: `X.15C`**)

O canal de push voltado ao cliente é uma stanza `<notification>` com um atributo `type` despachado por `PaymentsMessageHandler.A0A`. Valores de `type` observados e seu tratamento. **(2.27.2.2)** Re-confirmado em `X.15C`: os literais `pay` (+ `hash`), `upi`, `fbpay`, `transaction`, `account-recovery`, `alert`, `step_up`, `merchant_status`, `merchant-update`, `kyc-state`, `alias`, `invite`, `document_verification_status`, `age_verification_update` e as strings de log `onPaymentTransactionStatusUpdate` / `onPaymentConsumerStatusUpdate` estão todos presentes; literais adicionais vistos ali: `account-info`, `account-status`, `card-update`, `onPaymentMerchantStatusUpdate`, `remittance`, `pix_underage_restricted`, `payment_status_update_action_pix_native`, `youth_age_notification` (found, tratamento não rastreado):

| `type` | Tratamento |
|---|---|
| `pay` (com `hash`) | hash base64 decodificado, enfileirado como refresh USync de side-list (conjunto de protocolo `EnumC21760rz.A0Q`, `C21820s6.A0N`) — reutiliza o mecanismo USync documentado em `WA_USYNC.md` em vez de carregar o próprio status |
| `transaction` | faz parse da transação via `C24880x6.A07`, registra `onPaymentTransactionStatusUpdate`, atualiza o `F7F` local, expõe uma string de erro de transação para qualquer UI conectada (`InterfaceC35566Fb1.BIp`), e (sob gating das flags **1746** + **5049**) pode construir um card "custom item" de resumo de pedido para um nudge educativo pós-pagamento |
| `upi` | `consumer_status{value,dhash}` → `onPaymentConsumerStatusUpdate` (ping de elegibilidade de consumidor específico da Índia, distinto do status de transação) |
| `fbpay` | ping legado de elegibilidade do Meta Pay, mesmo caminho de handler que `upi` com uma chave de mapa de oferta diferente |
| `account-recovery` | `service=UPI` ou `service=BR`; conduz os fluxos de recuperação de conta de India/Brasil, sob gating das flags **1644**/**2000** |
| `alert`, `step_up`, `merchant_status`, `merchant-update`, `account`, `kyc-state`, `invite`, `alias`, `age_verification_update`, `document_verification_status` | nudges de UI/atualizações de compliance diversos, não status de transação |

### 8.3 Controle de sincronização (found, strings de chave de preferência)

`payments_all_transactions_last_sync_time`, `payments_block_list_last_sync_time`, `payments_error_map_last_sync_time_millis` — existem sincronizações periódicas de lista completa e de mapa de erros (classes consumidoras não totalmente rastreadas nesta passada; `unknown` cadência). **(2.27.2.2)** as três chaves encontradas: transações em `PaymentSettingsFragment`, `X.Jxj`, `X.15R`; lista de bloqueio em `X.15E`, `X.JOM`, `X.IPt`; mapa de erros em `X.IFM` / `X.Jfi` (seção 12.3). Cadência ainda `unknown`.

---

## 9. Operações GraphQL/MEX de pagamento

### 9.1 Dois transportes, dois schemas (found)

| Schema | Transporte | Contagem (neste build) |
|---|---|---|
| `whatsapp` (catálogo `www`) | POST GraphQL de doc_id persistido, mecanismo de transporte em si `inferred` (não rastreado até um call site HTTP/IQ nesta passada) | 81 operações marcadas como pagamento (contagem de 2.26.41.6). **(2.27.2.2)** o asset www tem 288 ops no total (278 em 2.26.49.6); a categoria `payment` do research archive agora lista 119, um agrupamento mais amplo (Caravan, assinaturas Hatch, Wamo, wallet/autofill incluídos), então 81 vs 119 não é uma medida de crescimento comparável; não recontei com o limite antigo |
| `whatsapp_mex` (catálogo `mex`) | IQ `w:mex` sobre a conexão de stanza existente (`xmlns="w:mex"`) | 1 operação marcada como pagamento: `PaymentsIsAccountRecoverable` (doc_id `28800417202900855`; **mudou desde 2.26.41.6**, rotacionado em 2.26.45.10, era `27351347491148282`); catálogo mex com 260 ops em 2.27.2.2 (found) |

Fonte: `assets/whatsapp-android-www_client_persist_ids.json` e `assets/whatsapp-android-mex_client_persist_ids.json`, ambos assets declarativos próprios lidos em tempo de execução (found também em 2.27.2.2, o tier mais forte além de uma captura de tráfego — os próprios valores de doc_id não são "tested", apenas confirmados presentes no asset enviado).

### 9.2 Operações representativas com variáveis verificadas em call-site (found)

| Operação | doc_id | Tipo | Variáveis |
|---|---|---|---|
| `GetUpiAccounts` | `25691302307224710` | Query | `bank_code`, `device_id`, `provider_type`, `account_type` |
| `CheckUpiBalance` | `37205951525662520` | Query | `credential_fbid`, `device_id`, `mpin`, `seq_no`, `upi_bank_info`, `vpa`, `cl_version`, `device_ssid`, `request` |
| `SetUpiChangeMpin` | `27149786891388216` | Mutation | `credential_fbid`, `device_id`, `new_mpin`, `old_mpin`, `seq_no`, `upi_bank_info`, `vpa` |
| `GetUpiBankList` | `27764018976534565` | Query | `account_type`, `provider_type`, `request` |
| `GetUpiToken` | `37628063080114238` (**mudou desde 2.26.41.6, relido em 2.27.2.2**: rotacionado em 2.26.47.6, era `25639185495767704`) | Query | `challenge`, `device_id`, `token_type`, `provider_type` |
| `UpiCreateMandate` / `UpiAcceptMandate` | `26775212245448044` / `26786867597629452` | Mutation | caller compartilhado (`C42562IuV`): `frequency_rule`, `mandate_no`, `purpose_code`, `recurrence_day`, `recurring_rule`, `ref_id`, `device_id`, `top_up_amount`, `provider_type`, `upi_banks`, `is_revocable`, … |
| `CreateEnrollment` | `27165641776466176` (**mudou desde 2.26.41.6, relido em 2.27.2.2**: rotacionado em 2.26.48.10, era `34570903025891763`) | Mutation | `participant_id`, `device_id` |
| `GenRaisePaymentComplaint` | `27569318002686860` | Query | `complaint_type`, `reason`, `transaction_ref_id`, `user_description` |
| `PaymentsIsAccountRecoverable` (MEX) | `28800417202900855` (**mudou desde 2.26.41.6, relido em 2.27.2.2**; era `27351347491148282`) | Query | nenhuma encontrada (provavelmente `{}`) |

**(2.27.2.2)** Os doc_ids de `GetUpiAccounts`, `GetUpiBankList`, `GenCreatePaymentKey`, `SetUpiChangeMpin`, `CheckUpiBalance`, `UpiCreateMandate`, `UpiAcceptMandate`, `GenRaisePaymentComplaint` foram relidos do asset de 2.27.2.2 e estão inalterados. A string de caller de `CheckUpiBalance` agora está em `X.K3A`, que constrói `credential_fbid`, `device_id`, `mpin`, `vpa`, `request`; `seq_no`, `upi_bank_info`, `cl_version`, `device_ssid` ocorrem em outras classes (`X.Hrr`, `X.IIV`, `X.HwT`, `X.IIR`), então a lista completa de variáveis de 2.26.41.6 não foi re-verificada em um único call site.

A presença da variável `mpin` em `CheckUpiBalance`, lida ao lado de `cl_version`, é consistente com a seção 6.3: o nome da variável isoladamente não prova que o conteúdo é pré-criptografado, mas ela viaja junto a uma string explícita de versão de protocolo CL, o que só faz sentido se o valor tiver se originado da troca CL.

**Ressalva (found como uma limitação, não um achado sobre o WhatsApp):** `GenCreatePaymentKey`, `RevokeEnrollment` e `BrSaveCPF` resolvem todas para as *mesmas* classes de caller compartilhadas (`C42325Iq9`/`C42327IqB`, `RunnableC42211IoJ`) no catálogo de origem, o que retorna todo literal de string próximo a esse caller como "variáveis" para as três ops — isso coleta em excesso (por exemplo, campos específicos do Pix como `pix_key` aparecem sob uma op com nome de UPI). Trate as longas listas de variáveis dessas três operações específicas como um superconjunto ruidoso, não um schema por operação confirmado.

As demais operações no catálogo de 81 entradas (2.26.41.6; nomes re-verificados: todos os nomes listados ainda existem no asset de 2.27.2.2, incluindo `RevokeEnrollment` e `BrSaveCPF`) (lista completa: `UpiPauseMandate`, `UpiResumeMandate`, `UpiRevokeMandate`, `UpiRejectMandate`, `UpiExecuteMandate`, `GetUpiLiteDetails`, `GetUpiP2mConfig`, `GetUpiPurposeLimitingKey`, `GetUpiSmsContentAndVmn`, `PaymentReminderCreate/Get/Cancel/Stop`, `GetBillReceipt`, `GetBillerPlans`, Pix do Brasil (`GetPixInfo`, `GetPixBankList`, `GetMerchantPixInfo`, `CompletePixTransaction`, `GenPayWithPixPrecheck`), biométrico/passkey (`Br*Passkey*`, `BrAuthorizeBiometricPayment`), e as ops de assinatura/promoção `Wamo*`) estão catalogadas com seus doc_ids mas não foram re-verificadas individualmente contra um call site nesta passada — trate sua presença como `found` (são entradas literais no asset de 2.26.41.6) e seu formato exato de requisição como `unknown`, exceto as listadas acima.

### 9.3 Delta do catálogo de 2.27.2.2 para ops de pagamento (found no diff de assets 2.26.49.6 → 2.27.2.2)

| Operação | Mudança | Detalhe |
|---|---|---|
| `CreateUpiBillCheckoutSession` | adicionada, doc_id `29495333573459090` | `BillCheckoutGraphqlFlow` (pagamento de contas UPI da Índia, research archive); `input` carrega `amount`, `bill_reference_id`, `biller_payment_account_id`, `payment_type`, `request_id`, `success_url` (uma URL `wa.me/bill_payments`), `device_id`, `external_app_name`, `transaction_referral`, `client_tags`; tipo de fluxo `HPP_PAYMENT_LINK` (link de pagamento hospedado). AB prop de gating não encontrada (`unknown`), o research archive a lista como feature dark |
| `GetUpiRecoveryConfiguration` | rotacionada | `40357066317210847` → `29133187799715030` |

Nenhuma op de pagamento foi removida nesse diff. Rotações anteriores de ops citadas neste relatório (`GetUpiToken` 2.26.47.6, `CreateEnrollment` 2.26.48.10, `PaymentsIsAccountRecoverable` 2.26.45.10) estão incorporadas nas linhas acima.

---

## 10. Regras de auto-leitura de OTP da NPCI (específico de India/UPI)

`assets/npci/npci_otp_rules.json` (found; **mudou desde 2.26.41.6, inalterado de 2.26.49.6 → 2.27.2.2 (re-verificação do research archive): 636 B, 7 regras**, eram 5 regras em 2.26.34.4/2.26.41.6) é consumido para extrair automaticamente um OTP de um SMS bancário/NPCI recebido durante um fluxo UPI, puramente como conveniência de digitação — não gera, valida ou transmite o OTP. Todas as regras compartilham `sender: ["[a-zA-Z]+"]` (código curto alfabético) e `otp: "\d{6}"`; apenas a frase de gatilho difere. Gatilhos na ordem do arquivo (2.27.2.2, found): `".*OTP for Aadhaar.*"`, `"is your OTP"`, `"OTP is"`, `"OTP for UPI"`, `"UPI PIN"`, `"one time password is"`, `"is your one time password"` (os dois novos gatilhos `OTP for UPI` e `UPI PIN` apareceram até 2.26.49.6; a regra Aadhaar passou para a primeira posição). Um corpo contendo `"Aadhaar"`/`"AADHAAR"` é cacheado sob a chave de SharedPreferences `otp_type_aadhaar`, caso contrário `otp_type_bank` (found, em ambos os consumidores).

Duas cópias e dois consumidores são embarcados em 2.27.2.2 (found): o arquivo legado de 5 regras `assets/cl18/npci/npci_otp_rules.json` (490 B, os cinco gatilhos originais) com o consumidor legado `com.whatsapp.npci.cl18.org.npci.upi.security.pinactivitycomponent.u` (+ `s`), e o arquivo ativo de 7 regras com o novo consumidor `org.npci.upi.security.pinactivitycomponent.o000O0O0` (substitui `C0315u`; ambos em `smali_classes15`, a divisão de dex muda entre builds). **Mudança de comportamento no novo consumidor:** ele lê `sender` e `message` de cada regra, mas nunca a chave `otp` da regra; extrai com uma regex fixa no código `\b(\d{4}|\d{6}|\d{8}|\d{10}|\d{12})\b` (`Pattern.compile`, `Matcher.find()`, `group(0)`), então o `\d{6}` da regra não é aplicado ali. O consumidor legado ainda constrói a regex de contagem de dígitos como `\d{` + length do caller + `}` com o `otp` da regra como padrão. A correspondência de sender e message é `find()` sem distinção de maiúsculas (`Pattern.compile(regex, 2)`). O manifest declara `RECEIVE_SMS` e não `READ_SMS`; se essa permissão alimenta este fluxo é `unknown`, assim como qual dos dois bundles é escolhido em tempo de execução (research archive, found/unknown).

---

## 11. Feature flags

IDs de AB-prop conforme lidos diretamente em `PaymentsMessageHandler` (`C24410wL`; **2.27.2.2: `X.15C`, todos os dez ids abaixo re-encontrados como literais `const/16` alimentando `X.07T.A1J`/`A0v` nos mesmos papéis de call site, found**) salvo indicação contrária. Nenhum ID de flag numérico foi encontrado controlando os campos proto da seção 2 em si (esses são incondicionais na transmissão); todas as flags encontradas nesta passada controlam o *tratamento* de pushes do servidor ou nudges de UI.

| Flag | Controla |
|---|---|
| **1458** | remove um alias de pagamento UPI cacheado localmente assim que o servidor reporta que ele foi `deregistered` |
| **1644** | elegibilidade de recuperação de conta UPI (`payments-enabled:account-recovery-enabled`) |
| **2000** | elegibilidade de recuperação de conta Pix do Brasil (gate equivalente para `service=BR`) |
| **1746** + **5049** (ambas necessárias) | card educativo "custom item"/resumo de pedido mostrado após um pagamento concluído (nudge educativo BIP) |
| **12214** | caminho de criação de usuário FB durante a recuperação de conta UPI (vs. chamada de recuperação direta) |
| **423** | rastreamento de convite usado em pagamentos, caminho mais antigo |
| **544** | rastreamento de convite usado em pagamentos, caminho adicional (verificado junto com 423 via OR) |
| **20869** | verificação de allow-list de PSP durante o tratamento de notificação de recuperação de conta; pref string pareada `32353` (lista de PSPs opt-in separada por vírgula, lida via uma AB prop de valor string, não uma flag numérica) |

Nenhum ID de feature flag foi encontrado controlando especificamente a sequência de activities de onboarding do UPI da Índia (seção 4) ou o caminho de vinculação de dispositivo CL da NPCI (seção 6) nesta passada — `unknown`, não rastreado além da classe de handler acima. **(2.27.2.2, research archive g18/g20/g26, verificação pontual no smali)** AB props e prefs adicionais relacionadas a pagamentos, todas found, defaults segundo o research archive:

| Flag / pref | Controla |
|---|---|
| **1774** `PAYMENT_SKIP_DEVICE_BINDING_PRECHECKS` | `IndiaUpiSimVerificationActivity` (dois pontos): se o número do WA não corresponde ao número do SIM e a prop é true, registra `Cannot read sim number, allow device binding` e continua com `allow_undetermined_number_device_binding`; default do research archive true |
| **17034** (`0x428a`) `PAYMENTS_INDIA_BILL_PAY_UAT_ENV_ENABLED` | escolhe a string de ambiente do backend de pagamento de contas `dev` vs `prod` (lida em `X.K0L` e outras); não é uma UI de debug; default desligado |
| **2945** (`0xb81`) `IS_INTERNAL_TESTER` | a inicialização de pagamentos (`X.Jv5`, duas leituras) pode chamar o IQ de servidor `get-country-override`; default desligado |
| pref `psp_test_tool_enabled` | lida em `X.JMY` (gerenciador de armazenamento de chaves do CL): se true, a configuração do Android KeyStore é pulada; apenas leitor, nenhum escritor encontrado; a classe `IndiaUpiPspTestToolActivity` alvo do handler de menu não é embarcada |
| prefs `pref_dogfooding_enabled`, `pref_mocking_enabled` (`X.15o`), `payments_sandbox` (`X.15R`/`X.15I`) | override de suporte de país dos pagamentos e um modo sandbox que acrescenta `payment_dev_cycle=dev` (string presente em `X.IEJ`, `X.A9S`); nenhum escritor encontrado, desligado. São hooks de teste, não recursos de usuário |

---

## 12. Códigos de erro/motivo de recusa

### 12.1 Recusa/cancelamento no protocolo (found)

Como estabelecido na seção 2.4, `declinePaymentRequestMessage`/`cancelPaymentRequestMessage` carregam **apenas** uma referência `MessageKey` à solicitação original — sem enum de motivo, sem campo de texto livre. Um cliente mostrando "recusado: fundos insuficientes" ou similar está fazendo isso a partir de estado **local** (a própria cópia de UI do remetente, ou um status `transaction`/`PaymentInfo` correlacionado posterior, seção 8), não a partir de algo que a própria mensagem de decline/cancel transmite.

### 12.2 Campos de status de PaymentInfo (existência found, mapeamento unknown)

`DTS.status_` (campo 4) e `DTS.txnStatus_` (campo 10) são campos de tipo enum separados (seção 2.8). Seu mapeamento ordinal→label não pôde ser recuperado apenas a partir do bytecode javalite (os nomes das constantes enum são apagados pela obfuscação das classes `Internal.EnumVerifier` deste build) — `unknown`. `futureproofed` (campo 8, bool) é um escape hatch deliberado definido quando o objeto local do remetente não tem valor/moeda resolvível, permitindo que um receptor em um cliente mais novo renderize um status que de outra forma não conseguiria parsear.

### 12.3 Mapa de erro enviado pelo servidor (chaves de pref found; consumidor resolvido em 2.27.2.2)

As chaves de preferência `payments_error_code`, `payments_error_text`, `payments_error_title`, `payments_error_map_tag`, `payments_error_map_last_sync_time_millis` indicam que códigos de erro são resolvidos contra um **mapa sincronizado pelo servidor** (código → título/texto), não uma enum fixa do lado do cliente ou tabela de strings. Isso significa que o texto de erro/recusa mostrado a um usuário pode mudar com o tempo/região sem uma atualização do app. A classe que realiza essa sincronização não foi identificada em 2.26.41.6 (`unknown`). **(2.27.2.2, found)** é `X.IFM` (log tag `PAY:ErrorMapAssetManager`, callback de fetch `X.Jfi`, `PAY:PaymentErrorMapAssetManager/triggerBackgroundFetch`): ela baixa `https://static.whatsapp.net/payments/error_map?product_type=payments_p2p_fbpay&country=<c>&lg=<lang>&platform=android&app_type=CONSUMER&api_version=1`, armazena o arquivo como `payments_error_map.json` e registra `payments_error_map_tag`, `payments_error_map_last_sync_time_millis` e `error_map_key` (estilo `<country>_<lang>_1`) nas prefs. O transporte é um fetch simples de asset estático, não uma chamada GraphQL/IQ; o conteúdo da resposta e a busca código→texto não foram lidos (`unknown`). Se essa URL já era usada em 2.26.41.6 não foi verificado.

### 12.4 Falhas da camada CL da NPCI (found, sem código estruturado)

`BinderC48420LDc.BW1()` (verificação de integridade do dispositivo), `CRH`/`CRh`/`CRi` (validação de certificado/estado do dispositivo) (equivalentes cl18 de 2.27.2.2 inferidos em 6.4: `X.UbX.Bb3`/`Ci5`/`Ci6`; a superfície de erro da geração de nível superior não foi re-rastreada) falham todos **silenciosamente** — retornam `false`/lançam exceção, sem código de erro exposto através da fronteira AIDL além do booleano. Qualquer mensagem visível ao usuário para uma falha na camada CL é, portanto, construída inteiramente do lado do WhatsApp a partir do resultado booleano, não a partir de um código fornecido pela NPCI (`inferred`, consistente com a forma da interface AIDL na seção 6.1 não ter métodos de retorno de código de erro).

---

## 13. Específico de India/UPI vs. geral — divisão explícita

| Achado | Escopo |
|---|---|
| Campos proto de `sendPaymentMessage`/`requestPaymentMessage`/`declinePaymentRequestMessage`/`cancelPaymentRequestMessage`/pagamento dividido/`PaymentInviteMessage`/`PaymentReminderMessage` (seção 2) | **geral** — mesmos campos proto de `Message` independentemente do rail; `payeeVpa` (seção 2.6) é o único nome de campo com sabor UPI, mas o campo em si está presente incondicionalmente no schema |
| Objeto de status de transação `PaymentInfo` (`DTS`) (seção 2.8, 8) | estrutura **geral**; `useNoviFiatFormat` e os códigos de serviço legados `FBPAY`/`NOVI`/`PIX`/`UPI` mostram que o mesmo objeto/caminho de notificação é compartilhado entre todos os rails |
| Pacotes de rail `indiaupi`, `brazilpay`, `mexico`, `indonesia`, `upr` (seção 3) | dividido explicitamente por pacote; `upr`/`common` são agnósticos de rail, o restante é de país único |
| Vinculação de VPA, fluxo de mapper UPI, activities de onboarding (seção 4) | **exclusivo de India/UPI** |
| Biblioteca "CL" de credencial/vinculação de dispositivo da NPCI, criptografia RSA/AES, auto-leitura de OTP (seções 6, 7, 10) | **exclusivo de India/UPI** — essa camada inteira está ausente para Pix/México/Indonésia no código explorado |
| Catálogo de doc_id GraphQL (seção 9) | misto — o próprio catálogo abrange UPI, Pix, biométrico/passkey (Brasil) e operações agnósticas de rail (`Wamo*`, `Gen*`) sob um único schema; o escopo de cada op segue seu próprio nome/prefixo (`Br*` = Brasil, `Upi*`/`GetUpi*`/`SetUpi*` = Índia) |
| Tipos de notificação do `PaymentsMessageHandler` (seção 8.2) | misto — tipos estilo `pay`/`transaction`/`alert`/`step_up`/`account` são genéricos; o tipo `upi` e os ramos `service=UPI` são específicos da Índia, os ramos `service=BR` são específicos do Brasil |

---

## 14. Nota sobre Baileys

Clientes estilo Baileys podem construir e parsear os tipos de mensagem da seção 2 (são campos protobuf simples na `Message` padrão) e podem, em princípio, chamar os doc_ids GraphQL `whatsapp`/`whatsapp_mex` com variáveis construídas manualmente. Eles **não conseguem** completar um pagamento UPI de forma significativa: a troca de MPIN/vinculação de dispositivo na seção 6 passa por um componente Android nativo embutido, assinado pela NPCI, vinculado a uma relação de confiança real com o backend do banco/NPCI (chave RSA backed por TEE, `CN=NPCI_CERT`) que não tem equivalente fora do app oficial. Um `sendPaymentMessage` do Baileys é, portanto, uma mensagem correta em termos de protocolo mas funcionalmente inerte, a menos que pareada com uma transação que foi de fato autorizada através do fluxo real da NPCI.

---

## 15. Casos de erro/pegadinhas

| Sintoma | Causa | Correção/nota |
|---|---|---|
| Mensagem de decline/cancel sem motivo visível na transmissão | design de protocolo (seção 2.4) — existe apenas uma referência de volta `MessageKey` | não espere um código de motivo da própria mensagem; correlacione com uma notificação `transaction` posterior ou estado local |
| Operação de credencial com gating de `BW1()` falha sem texto de erro | dispositivo sem StrongBox/TEE, ou está rooted | exposto apenas como falha booleana ao lado do WhatsApp; não pode ser distinguido de outras falhas de CL sem logging adicional |
| Variáveis GraphQL `mpin`/`new_mpin`/`old_mpin` parecem texto plano em um dump de call-site decompilado | são produzidas pela troca CL (seção 6.3), não digitadas diretamente na chamada GraphQL | não assuma transmissão de PIN em texto plano sem rastrear os bytes reais em tempo de execução — este relatório não afirma ter feito isso |
| `GenCreatePaymentKey`/`RevokeEnrollment`/`BrSaveCPF` mostram listas enormes de variáveis com sabor Pix | coleta em excesso por classe de caller compartilhada na extração do catálogo de doc_id (seção 9.2) | trate como ruidoso, verifique por campo antes de confiar |
| Valores enum de `txnStatus`/`status` não podem ser nomeados | `EnumVerifier` obfuscado apaga os nomes das constantes | requer correlação de string em tempo de execução (strings de recurso de UI mapeadas para ordinais), não feito nesta passada |

---

## 16. Distinções importantes

| Não confundir | Detalhe |
|---|---|
| E2E da mensagem de chat vs. blob de credencial NPCI (seção 7) | duas camadas de criptografia separadas; a segunda é exclusiva de India/UPI e fica totalmente fora da proto `Message` |
| `DTS` PaymentInfo vs. os quatro tipos de mensagem de pagamento do chat | `DTS` é um objeto de history-sync/status (`WebMessageInfo.paymentInfo_`), nunca uma mensagem de chat enviável isolada |
| `status` vs. `txnStatus` em `DTS` | duas enums independentes, granularidade diferente, ambas opacas no nível de ordinal neste build |
| Schema `www`/`whatsapp` vs. schema `mex`/`whatsapp_mex` de doc_ids | transporte diferente (POST GraphQL de doc_id persistido vs. IQ `w:mex`); quase todas as ops de pagamento estão do lado `www`/`whatsapp` neste build |
| Onboarding agnóstico de rail "UPR" vs. onboarding UPI da Índia | UPR (`com.whatsapp.payments.upr`) é uma shell genérica mais nova; as activities de onboarding específicas da Índia `indiaupi` (seção 4) são um fluxo separado, mais antigo e muito maior, ainda presente lado a lado em 2.26.41.6 e 2.27.2.2 (ambos os pacotes encontrados em 2.27.2.2) |
| `org.npci.upi.security.*` vs `com.whatsapp.npci.cl18.org.npci.upi.security.*` (2.27.2.2, seção 6.4) | duas gerações paralelas de CL no APK consumidor; o espelho cl18 é o mais antigo e tem seu próprio serviço de manifest, assets (`assets/cl18/*`) e regras de OTP; não misture seus ids de classe |
| "Common Library" da NPCI (`org.npci.upi.*`) vs. o próprio código `com.whatsapp.payments.*` do WhatsApp | a primeira é um componente de terceiros embutido com sua própria superfície AIDL; o código do WhatsApp apenas a inicia e lê de volta uma string/bundle opaca |

---

## 17. Fluxo completo (UPI da Índia, caso de envio de dinheiro)

```
[Payer chat]                 [WhatsApp client]                    [NPCI CL component]            [NPCI / Issuer bank]
     │ tap "Pay"                    │                                      │                             │
     ▼                              ▼                                      │                             │
 open IndiaUpiSendPaymentActivity → IndiaUpiSendPaymentToVpaFragment       │                             │
     │                              │ amount/VPA/note entered              │                             │
     │                              ▼                                      │                             │
     │                     CLRemoteService.Acc(keyCode, keyXmlPayload,     │                             │
     │                       controls, configuration, salt, payInfo, …) ──►│                             │
     │                              │                                GetCredential activity (PIN pad)    │
     │                              │                                      │ user enters MPIN            │
     │                              │                             AZO(): RSA/AES challenge-response ────►│
     │                              │                                      │◄──── signed/verified ────── │
     │                              │◄──── opaque credential blob ─────────│                             │
     │                              │                                      │                             │
     │                     build RequestPaymentMessage / SendPaymentMessage (section 2)                  │
     │                              │ amount, note, requestMessageKey, background                        │
     │                              ▼                                                                     │
     │                     chat E2E encrypt, send as normal <message>                                    │
     │                              │                                                                     │
     │                     CheckUpiBalance / SetUpiChangeMpin / mandate GraphQL op ─────────────────────► │
     │                              │          (credential_fbid, device_id, mpin blob, vpa, seq_no)       │
     │                              │◄──────────────── result / error (section 12.3 error map) ────────── │
     ▼                              ▼                                                                     │
[Payee chat]            server pushes <notification type="transaction"> ──────────────────────────────── │
     │                              │  PaymentsMessageHandler.A0A updates local F7F,                      │
     │                              │  EKY.A00 builds PaymentInfo (DTS) for history sync                  │
     ▼                              ▼
 status shown in chat        transaction row updated, payments_all_transactions_last_sync_time bumped
```

(2.27.2.2: os ids de classe e os nomes de método CL no diagrama são os de 2.26.41.6, ver seções 1.1 e 6.4; a sequência em si não foi re-rastreada e o fluxo é parcialmente `inferred`.)

---

## 18. Desconhecidos

| Tópico | Motivo |
|---|---|
| ~~Números de campo de nível superior em `Message` para `splitPaymentMessage`, `splitPaymentUpdateMessage`, `paymentReminderMessage`~~ | **resolvido (2.27.2.2)**: 125 / 128 / 124 (seção 2.1, da extração proto; mesmos números na extração de 2.26.41.6) |
| Mapeamento de label das enums `DTS.status_`/`txnStatus_` | `EnumVerifier` obfuscado, nomes das constantes apagados |
| Mecanismo exato de transporte para chamadas GraphQL de doc_id persistido do schema `whatsapp` (`www`) | não rastreado até um call site HTTP/IQ nesta passada; marcado `inferred` ao longo do relatório |
| ~~Classe(s) consumidora(s) do mapa de erro sincronizado pelo servidor `payments_error_map_*`~~ | **resolvido (2.27.2.2)**: `X.IFM` / `X.Jfi`, seção 12.3; o conteúdo do mapa e o código de busca permanecem `unknown` |
| Conteúdo dos pacotes `mexico`/`indonesia`/`dcp`/`phoenix` | existência do pacote confirmada, conteúdo não explorado |
| Se as variáveis GraphQL `mpin`/`new_mpin`/`old_mpin` carregam um blob já criptografado pela NPCI ou se proteção adicional é aplicada apenas no nível de TLS | inferred a partir do propósito do fluxo CL, não confirmado por inspeção do conteúdo de bytes real em tempo de execução |
| IDs de feature flag (se houver) controlando a sequência de onboarding UPI da Índia ou o próprio caminho de vinculação de dispositivo CL | nenhum encontrado nas classes exploradas; **(2.27.2.2)** apenas o relaxamento de pré-verificação de vinculação de dispositivo `1774` (seção 11) é conhecido |
| Continuidade byte a byte de `npci_otp_rules.json` e dos assets `.properties` CL entre `2.26.34.4` e `2.26.41.6` | não re-diferenciado. **(2.27.2.2)** superado: o asset de OTP ativo não é mais o arquivo de 5 regras (seção 10) e os assets CL existem como um conjunto legado `cl18/` mais um conjunto de nível superior ampliado (research archive: `version.properties` 14 chaves de fragmento, `l30` de `cl-messages` lista 15 valores de `credType`); as cópias de 34.4 estão preservadas como `cl18/*` |
| Qual geração de CL (nível superior vs `cl18`) o fluxo de pagamento vincula em tempo de execução; os tamanhos de chave/superfície de erro do nível superior | não rastreado em 2.27.2.2 (seção 6.4) |
| Labels das enums `status`/`txnStatus`/`Split participant status`/`occasion` em 2.27.2.2 | ainda apagados (`Dc9`, `DeS`, `DeY`, `DdP` carregam apenas o valor zero sintetizado) |
| Comportamento real de tráfego/transação em tempo real | apenas análise estática, sem captura de tráfego, nenhuma transação real executada |

---

## 19. Resumo da re-verificação de 2.27.2.2

Verificação estática pontual contra a árvore apktool do consumidor 2.27.2.2, a extração proto de 2.27.2.2 e os assets persist-id; nada testado em um servidor real nem capturado no tráfego. O Business 2.27.2.2 foi verificado apenas quanto aos assets CL e à lista de pacotes.

| Área | Resultado | Tier |
|---|---|---|
| Números e nomes de campo proto, seções 2.1-2.8 (16/22/23/24/44, 124/125/128, todos os campos de submensagem) | inalterados; `gift` (6) em `SendPaymentMessage` adicionado desde 2.26.41.6; tipos de transmissão corrigidos (uint64/uint32/fixed32); todos os ids obfuscados rotacionaram (1.1) | found |
| doc_ids nas seções 4, 5, 9 | 13 de 13 relidos; 3 diferem dos valores de 2.26.41.6 (`GetUpiToken`, `CreateEnrollment`, `PaymentsIsAccountRecoverable`), 10 inalterados; `CreateUpiBillCheckoutSession` adicionada, `GetUpiRecoveryConfiguration` rotacionada | found |
| Tipos do handler de push e AB ids 1458/1644/2000/1746/5049/12214/423/544/20869/32353 | todos presentes com os mesmos papéis em `X.15C` | found |
| Camada NPCI CL | reorganizada estruturalmente: espelho legado `cl18` mais geração de nível superior em `:npci` (6.4); `2.3-v1.8`, chaves de bundle, `CN=NPCI_CERT` ainda presentes | found; mapeamento de classes inferred |
| Regras de OTP | 7 regras, novo consumidor com regex fixa de múltiplos comprimentos (seção 10) | found |
| Consumidor do mapa de erros | resolvido (`X.IFM`) | found |
| Não re-verificado | `F7F`/`EKY.A00` e ids USync (8.1, 8.2), ids de callers compartilhados em 9.2, ordem de navegação de activities na seção 4, conteúdo de México/Indonésia/dcp/phoenix, labels de `status`/`txnStatus`, sequência da seção 17 | n/a |
