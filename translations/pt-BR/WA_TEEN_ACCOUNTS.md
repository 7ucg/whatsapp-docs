<!-- src-sha1: 6d5a694a393f9495d5161e537d7a9c3a77f7c840 -->
# WhatsApp Consentimento de Patrocinador para Contas de Adolescentes — Full RE Report
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
**Escopo:** o pacote `com.whatsapp.vpc.sponsor` — uma tela de revisão para um pai/responsável ("sponsor") sobre a conta WhatsApp de um menor ("teen"), seu modelo de navegação, o gate de verificação de idade do lado do sponsor, as três telas de resultado (aprovado/recusado/não-pode-revisar), a consequência `account_deletion_time_ms` ao recusar, o que é e o que não é alcançável ou rastreado no wire, e a reescrita de 2.26.48.10 a 2.27.2.2 (prompt de consentimento nativo, ops MEX, link de entrada do Family Center, pacote do lado do adolescente; seção 12), e a distinção do sistema de supervisão parental do `WA_MANAGED_ACCOUNT.md`

---

> **Notas de versão.** As seções 1-11 foram escritas contra a `2.26.45.10`; toda afirmação que mudou está marcada inline como `(changed in 2.27.2.2: ...)` / `(2.26.48.10: ...)` e o estado atual consolidado está na seção 12. Os ids ofuscados (`X/B18`, `X/CaB`, `LX/CvW`, `X/CS*`) são ids da `2.26.45.10` e foram rotacionados; são mantidos como mostrados apenas para essa versão. **Re-verificado em 2.27.2.2 (2026-12-31, estático, contra a re-verificação 2.27.2.2 do research archive e uma checagem pontual de smali das árvores consumer e Business):** estado de exportação do manifesto, doc_ids MEX, chaves de lançamento, layout do pacote, literais de scope. Não re-verificado: ver seção 10.

---

## 1. O que é isto

Novo na `2.26.45.10` (ausente da linha de base `2.26.41.6`): quatro classes sob
`com.whatsapp.vpc.sponsor` (changed in 2.27.2.2: o pacote agora é um fluxo nativo completo, nove ou mais classes em vários arquivos dex mais um pacote do lado do adolescente, ver seção 12) implementando uma decisão de revisão única que um pai/responsável faz
sobre a conta WhatsApp de um menor — aprová-la, recusá-la, ou reportar incapacidade de revisá-la.
Isto é estruturalmente diferente do produto existente de supervisão parental do
`WA_MANAGED_ACCOUNT.md` (a seção 8 abaixo detalha a distinção); lê-se como o WhatsApp adotando o
mesmo padrão de segurança de conta de adolescente que a Meta já embarca para Instagram e Facebook:
um responsável deve aprovar a existência de uma conta de um menor, com uma consequência de exclusão
de conta em caso de recusa.

"VPC" não é expandido em nenhum lugar no cliente; "Verified Parent/guardian Consent" é a leitura
mais plausível dado o formato do recurso — **inferred**, não uma expansão de string encontrada.

| Entidade | Classe | Papel |
|---|---|---|
| Tela hospedeira | `VpcSponsorActivity` | não exportada, sem intent-filter (re-verificado 2.27.2.2, found); mecanismo de lançamento não resolvido na 2.26.45.10 (§6), (changed in 2.27.2.2: o `Intent` é construído em código e existe uma activity de link do Family Center exportada, §12.3) |
| View model | `X/B18` | mantém os argumentos de lançamento obrigatórios, executa o age-gate, dirige a navegação (id da 2.26.45.10; changed in 2.27.2.2: `VpcSponsorNavigationViewModel` + `VpcSponsorConsentViewModel` legíveis, §12.1) |
| Dispatcher de nav/resultado | `X/CaB` | (2.26.45.10; fora do caminho deste recurso desde a 2.26.48.10) classe compartilhada (também sustenta a `ConsentFlowActivity` de verificação de idade não relacionada e a `WamoSubActivity`); o ramo que trata eventos de `VpcSponsorActivity` é o que este relatório rastreia |
| Resultado aprovado | `VpcSponsorApprovedFragment` | mostrado na aprovação |
| Resultado recusado | `VpcSponsorDeclinedFragment` | mostrado na recusa; exibe a contagem regressiva de exclusão |
| Resultado não-pode-revisar | `VpcSponsorCannotReviewFragment` | mostrado quando o sponsor não pôde ser verificado para revisar |

Todas as descobertas são análise estática do APK decompilado (decodificação smali via `apktool`;
nenhuma execução JADX de APK completo, conforme a prática de segurança deste repositório para
builds grandes). Nada aqui foi capturado no wire ou exercitado em runtime. Tiers de evidência:
**found** = lido diretamente no smali (uma string literal, campo, ou classe); **inferred** =
raciocinado a partir da estrutura do código sem um literal que o nomeie; **unknown** = não
resolvido nesta passagem.

As mesmas quatro classes existem, byte a byte inalteradas em formato de campo/string, em
`com.whatsapp.w4b` (WhatsApp Business) `2.26.45.7` — **found** pela presença da classe; não
re-rastreado independentemente, o rastreamento da build consumer abaixo é assumido como aplicável. (2.27.2.2: a Business `2.27.2.2` carrega as mesmas classes de sponsor — Activity, ViewModels de Navigation/Consent, `VpcRequestResolverImpl`, fragments Consent/ConfirmAge/Loading/CannotReview/Approved/Declined/NotSaved, sheet de Policies, diálogo Unavailable — mais `vpc/teen` e `vpc/mex`, e a `WhatsAppVpcEntryActivity` exportada; **found** apenas por presença de classe e manifesto, não rastreado.)

---

## 2. Modelo de navegação

(Changed in 2.27.2.2: esta seção descreve o modelo da `2.26.45.10`. O tipo sealed foi substituído na `2.26.48.10` por `VpcSponsorNavigation` (`LX/5XO`, 9 estados); na 2.27.2.2 as classes de estado rotacionaram de novo (`X/5V2`, `X/5V6`, `X/5VB`... na 2.26.49.6) e `ConsentNoticeScreen` agora é `ConsentScreen`. Ver §12.2.)

A tela é dirigida por um tipo de destino sealed, `LX/CvW` (found pela presença da classe; a própria
interface não carrega nenhuma string de auto-nomeação), com sete implementações identificadas por
seus próprios literais `toString()` (found, 2.26.45.10):

| Classe | `toString()` | O que faz |
|---|---|---|
| `X/CSM` | `"AgeCollectionScreen"` | desvia para o fluxo compartilhado de verificação de idade entre apps da Meta |
| `X/CSO` | `"ConsentNoticeScreen"` | o prompt real de aprovar/recusar — **não renderizado em lugar algum deste pacote** na 2.26.45.10, ver §4 (changed in 2.26.48.10/2.27.2.2: substituído por `ConsentScreen`, renderizado nativamente por `VpcSponsorConsentFragment`) |
| `X/CSN` | `"ApprovedScreen"` | mostra `VpcSponsorApprovedFragment` |
| `X/CSS` | `"DeclinedScreen(accountDeletionTimeMs=...)"` | mostra `VpcSponsorDeclinedFragment`; carrega um timestamp de exclusão `long` |
| `X/CSR` | `"CannotReviewScreen(teenName=...)"` | mostra `VpcSponsorCannotReviewFragment`; carrega o nome de exibição do adolescente |
| `X/CSP` | `"ErrorExit"` | mostra a tag de diálogo `vpc_sponsor_error_exit_dialog`, finaliza a activity ao dispensar |
| `X/CSQ` | `"Exit"` | finaliza a activity imediatamente |

---

## 3. Argumentos de lançamento obrigatórios e o age-gate do sponsor

(Changed in 2.27.2.2: `vpc_teen_name` e `vpc_account_deletion_time_ms` não ocorrem mais em nenhum lugar da árvore smali, res, assets ou manifesto (found, negativo). As chaves de lançamento atuais são `vpc_request_id` (obrigatória), `vpc_chat_jid` e `navigation`; o nome do adolescente e a info de exclusão migraram para argumentos de fragment. O gate de três vias `ContextualAgeCollectionRepository.A06()` abaixo não é mais referenciado por `com.whatsapp.vpc.*` (found, negativo); a máquina de estados agora abre em `ResolvingRequest`. §12.1-12.2.)

O construtor de `X/B18` (found, 2.26.45.10) lê três chaves do estado salvo/argumentos de navegação da activity,
duas delas obrigatórias — um valor ausente lança `IllegalStateException("Required value was
null.")`:

| Chave | Tipo | Notas |
|---|---|---|
| `vpc_teen_name` | `String` | obrigatório; o nome de exibição do adolescente, posteriormente copiado para o bundle da tela não-pode-revisar como `teen_name` puro |
| `vpc_account_deletion_time_ms` | número boxed (`.longValue()`) | presença obrigatória, mas o valor lido aqui é **descartado** — confirmado lendo o bytecode do construtor, a local nunca é armazenada em um campo. O número que a tela de recusa realmente mostra vem de um campo `X/CSS.A00` separado, definido mais tarde, quando o resultado da revisão produz um destino `DeclinedScreen` |
| `navigation` | nullable, comparado contra `X/CSM.A00` | se presente e não `AgeCollectionScreen`, define o destino inicial diretamente (ex. um fluxo retomado/reiniciado) |

Se nenhum destino inicial é definido, `B18` chama
`Lcom/whatsapp/dobverification/ContextualAgeCollectionRepository;->A06()Ljava/lang/Boolean;` — um
booleano **nullable** (found):

- **`null`** → navega para `AgeCollectionScreen`. O dispatcher compartilhado `X/CaB` lança uma
  **tela de verificação de idade Bloks** para este estado — o mesmo caminho de código que a
  `ConsentFlowActivity` não relacionada usa para verificações de idade no momento do registro
  (linha de log `"ConsentFlowActivity/navigate/launch Bloks age verification screen"`, found na
  classe compartilhada, não específico do vpc, mas o ramo que o estado `AgeCollectionScreen` do
  vpc-sponsor alcança).
- **`true`** → navega para `ConsentNoticeScreen`.
- **`false`** → navega para `CannotReviewScreen(teenName)`.

A tela Bloks responde através de
`VpcSponsorActivity.onAgeCollectionResult(ContextualAgeCollectionUsecaseApi$CACResult)` (found,
assinatura exata; re-verificado 2.27.2.2 via o descritor de method-reference `X/RhQ` e os logs `...age collected` / `collected without an age` / `dismissed`; o roteamento por subtipo de `CACResult` abaixo não foi re-rastreado contra a nova máquina de estados), reexecutando a mesma decisão de três vias a partir do subtipo `CACResult` em vez
de um booleano simples: um resultado carregando um booleano reentra nos ramos `true`/`false` acima;
um resultado dispensado/bloqueado roteia para `Exit`; um resultado sem idade disponível ou falhado
roteia para `ErrorExit`.

**Interpretação (inferred, não nomeada no cliente):** o *sponsor* — não o adolescente — deve passar
pela verificação de idade compartilhada entre apps da Meta antes de ser mostrado o prompt de
aprovar/recusar. Um sponsor que não pode ou não vai completá-la nunca alcança a decisão de
consentimento real; ele é roteado para `CannotReviewScreen`, `Exit`, ou `ErrorExit` dependendo de
como a verificação de idade se resolveu.

---

## 4. O prompt de aprovar/recusar não é renderizado por este pacote (apenas 2.26.45.10)

(Changed in 2.27.2.2: **revertido.** Desde a `2.26.48.10` o prompt é um `VpcSponsorConsentFragment` nativo neste pacote (found, presente em consumer e Business 2.27.2.2), e desde a `2.26.49.6` o fluxo está ligado a ops MEX nomeadas (§12.4). A conclusão abaixo vale apenas para a `2.26.45.10`.)

Lendo o ramo `ConsentNoticeScreen` de `X/CaB` (found, bytecode exato): ao alcançar este estado, o
código reverifica o valor *atual* do `StateFlow` de navegação contra `ConsentNoticeScreen`
novamente — e se ainda corresponder, roteia imediatamente para `ErrorExit` em vez de renderizar
qualquer coisa. Nenhum fragment, activity, ou lançamento Bloks está conectado a este estado em
lugar algum em `com.whatsapp.vpc.sponsor` ou no ramo rastreado de `X/CaB`.

**Conclusão (inferred):** a UI real de aprovar/recusar sobre a qual o sponsor age não é código
nativo alcançável a partir deste pacote. A explicação mais consistente, dado que o age-gate também
é dirigido por Bloks, é uma tela Bloks renderizada do lado do servidor lançada *antes* de
`VpcSponsorActivity` iniciar, com esta activity apenas recebendo o **resultado** — aprovado,
recusado, ou não-pode-revisar — para exibir o fragment terminal correspondente. Nenhum nome de
operação GraphQL/MEX ou id de tela Bloks para a própria submissão de aprovar/recusar foi encontrado
nesta passagem. **Unknown** (2.26.45.10; a op de decisão agora é nomeada, §12.4).

---

## 5. Telas de resultado terminal

(Changed in 2.27.2.2: os três fragments ainda existem. `account_deletion_time_ms` sumiu de toda a árvore; os argumentos dos fragments Declined/Consent agora são `teen_name`, `shows_account_deletion` (boolean), `request_scope`, `requester_app`, `requester_account_id` (found, em `X/RTg`, `X/RWz`, `X/OjO`), então a leitura de "contagem regressiva de exclusão" abaixo **não está confirmada para a 2.27.2.2**. `VpcSponsorCannotReviewFragment` não recebe mais `teen_name` desde a 2.26.48.10. Os fragments Approved/Declined são finos (227 linhas smali cada, sem literais `const-string`, id de inflate via chamada de interface). A tabela e o texto abaixo descrevem a `2.26.45.10`.)

| Tela | Lê | Mostra | Chamada de rede no próprio fragment |
|---|---|---|---|
| `VpcSponsorApprovedFragment` | nada dos próprios argumentos | imagem de cabeçalho, texto de título/corpo, um span clicável marcado `"manage"` dentro do corpo, um botão `"Done"` | nenhuma encontrada |
| `VpcSponsorDeclinedFragment` | `account_deletion_time_ms` (long, bundle de argumento do Fragment, definido a partir de `CSS.A00`) | imagem de cabeçalho, título, texto de corpo com o tempo de exclusão **formatado como uma string relativa/de duração** (via `LX/0Fg;->A05(LX/0Fc;J)Ljava/lang/String;`, não um timestamp puro), um botão `"Done"` | nenhuma encontrada |
| `VpcSponsorCannotReviewFragment` | `teen_name` (String, bundle de argumento do Fragment, definido a partir de `CSR.A00`) | imagem de cabeçalho, título interpolando o nome do adolescente, texto de corpo, um botão `"OK"` que dispensa | nenhuma encontrada |

**O que `account_deletion_time_ms` significa na prática:** a tela de recusa formata este valor
através de um formatador de duração relativa e o mostra como "tempo restante", ou seja, isto é
apresentado ao visualizador como uma **contagem regressiva**, não um aviso de que a exclusão já
aconteceu — found, a partir da chamada do formatador. Se a recusa realmente *agenda* a exclusão do
lado do servidor, versus a exclusão já estar em andamento no momento em que esta tela é renderizada,
é **unknown**: nenhum fragment neste pacote faz uma chamada de rede própria; o valor simplesmente
chega como um argumento de lançamento/navegação que a tela exibe.

Todo o texto do corpo para essas três telas (`str5e24`-`str5e2c` no `res/values/strings.xml` desta
build) é texto placeholder Lorem-ipsum literal — esta é uma build beta; o layout e o data-binding
são found, o texto final de lançamento é **unknown**. (2.27.2.2: as telas CannotReview, NotSaved e Policies ainda usam strings Lorem-ipsum, found.)

---

## 6. Ponto de entrada — não resolvido (2.26.45.10)

(Changed in 2.27.2.2: resolvido em parte. `X/Z1h` e `X/Qrp` constroem o `Intent` de lançamento com `setClassName("com.whatsapp.vpc.sponsor.VpcSponsorActivity")` — por nome de classe em string, e por isso o grep negativo abaixo não o achou — e colocam `vpc_request_id` (`Qrp` também `vpc_chat_jid`). A `WhatsAppVpcEntryActivity` exportada referencia `Z1h`. §12.3. Os chamadores de `Qrp` não foram rastreados.)

`VpcSponsorActivity` é declarada `android:exported="false"` sem nenhum `<intent-filter>` no
manifesto (found). Uma busca em todo o repositório pelas chaves de argumento de navegação literais
(`vpc_teen_name`, `vpc_account_deletion_time_ms`) e por qualquer construção de
`VpcSponsorActivity` fora de suas próprias quatro classes e das classes auxiliares compartilhadas
`X/CaB`/infraestrutura de nav não retorna **nenhum resultado em lugar algum na árvore smali
decodificada** — um resultado negativo, found.

**Inferred:** nada neste cliente constrói estaticamente o `Intent` de lançamento. A explicação mais
plausível, consistente com como a navegação dirigida por push é conhecida por funcionar em outras
partes deste app, é uma ação de notificação dirigida pelo servidor que resolve a activity alvo e
seus extras a partir dos dados do payload de push em runtime, em vez de um ponto de chamada fixo —
mas nenhum dispatcher desse tipo foi identificado nesta passagem. **Unknown** como um sponsor é
realmente notificado e roteado para esta tela.

---

## 7. Superfície de rede

(Changed in 2.27.2.2: o fluxo agora referencia três operações MEX nomeadas, §12.4. A afirmação abaixo vale para a `2.26.45.10`.)

Nenhum nome de operação GraphQL/MEX, id de tela Bloks, ou `xmlns` de stanza binária foi encontrado
em lugar algum deste pacote para nenhuma etapa do fluxo: não para notificar um sponsor de que uma
revisão está pendente, não para o age-gate (Bloks inferido, nenhum id de tela capturado), não para a
própria submissão de aprovar/recusar (§4), não para o que quer que realmente dispare a contagem
regressiva de exclusão de conta na recusa. Tudo com formato de rede neste fluxo é inferido como
trafegando sobre Bloks em vez de uma query GraphQL/MEX nomeada e persistida — consistente com como o
resto do ferramental de verificação de idade entre apps da Meta funciona neste cliente — mas nenhuma
operação ou identificador de tela foi capturado para nenhuma parte disso.

---

## 8. Distinções importantes

### 8.1 vs. `WA_MANAGED_ACCOUNT.md` ("Managed account")

| `vpc.sponsor` (este relatório) | `managedaccount.*` / PAA / PMA / PMTA (`WA_MANAGED_ACCOUNT.md` §2-8) |
|---|---|
| Uma **decisão de revisão única**: aprovar, recusar, ou reportar incapacidade de revisar a conta de um menor específico | Um **relacionamento de supervisão contínuo** entre duas contas registradas independentemente |
| Nenhuma operação `w:mex` encontrada na 2.26.45.10 (changed in 2.27.2.2: `VpcRedeemConsent` / `VpcDecideConsent` / `VpcRequestConsent`, §12.4); Bloks inferido, nenhum id de op/tela capturado | Nove operações `w:mex` `ManagedAccount*` nomeadas com doc_ids, schema `whatsapp-android-mex` |
| Nenhum registro de relacionamento local encontrado neste pacote | Linha local `ManagedAccountConnection` (`connectionLid`, `role`, `linkTs`, `connectionPnJid`, ...) |
| Recusar produz uma consequência `account_deletion_time_ms` para a **própria conta do adolescente** | Desvincular (`ManagedAccountRevokeLinkingMutation`) termina a supervisão; nenhuma das contas é excluída |
| Sem enum de papéis; o sponsor é simplesmente "o revisor" | `EnumC08540Ng`: `NONE`/`DEPENDENT`/`SPONSOR`/`SPONSOR_ADMIN` |
| Ponto de entrada não resolvido na 2.26.45.10; activity não exportada, sem deep link (changed in 2.27.2.2: `WhatsAppVpcEntryActivity` exportada em `familycenter.meta.com`, §12.3) | O ponto de entrada é um deep link dentro do app (`ManagedAccountSponsorOnboardingViewModel`) |
| Não compartilha nenhuma classe, pacote, ou string com `managedaccount.*`/`pma.*`/`pmta.*` | — |

Nenhum código em nenhum dos dois pacotes referencia o outro por classe ou string (re-verificado 2.27.2.2: grep em todos os diretórios `com/whatsapp/vpc` não encontra nenhuma referência a `managedaccount`; as novas ops `ManagedAccountAcknowledgeTransitionMutation`/graduation não são usadas pelo pacote sponsor, found negativo). Se uma aprovação
`vpc.sponsor` posteriormente cria ou interage com um relacionamento `managedaccount.*` não foi
rastreado; **unknown**.

### 8.2 vs. criação de conta normal

O registro normal do WhatsApp (`WA_ACCOUNT_LESS_SURFACE.md` / o fluxo padrão de OTP por
SMS/email) não tem nenhuma etapa de revisão por responsável; uma conta se torna ativa uma vez que
seu próprio proprietário completa o registro. `vpc.sponsor` insere um gate de aprovação externo —
mantido por uma pessoa diferente, em um dispositivo diferente — entre algum gatilho (não resolvido,
§6) e a existência continuada da conta, com a recusa carregando uma consequência de exclusão. O que
especificamente faz uma conta ser roteada para este estado de revisão por responsável em primeiro
lugar (idade no registro, um sinal de idade no dispositivo, uma reclassificação posterior) não foi
encontrado neste pacote e é **unknown**.

---

## 9. Nota de alcançabilidade Baileys / velowa

(Changed in 2.27.2.2: existem três doc_ids MEX `VpcXxxConsent` e um campo de mensagem `vpcRequestMessage = 139`, §12.4-12.5; os formatos de request/response são `unknown` e nada aqui foi exercitado ao vivo. O parágrafo abaixo é a afirmação da 2.26.45.10.)

Nada neste fluxo é alcançável para um cliente de terceiros apenas-wire. A própria decisão de
aprovar/recusar é inferida como uma tela Bloks renderizada do lado do servidor que o próprio cliente
first-party do sponsor renderiza (§4) — não uma mensagem, IQ, ou mutation GraphQL/MEX nomeada que a
velowa poderia enviar ou observar. O gate de verificação de idade do lado do sponsor (§3) também é
dirigido por Bloks. Nenhum doc_id, nome de operação MEX, ou `xmlns` de nó binário existe para
nenhuma parte deste fluxo nos catálogos desta build. Não há nada aqui para implementar; esta seção
existe para registrar isso explicitamente em vez de deixá-lo implícito.

---

## 10. Incertezas

O status na 2.27.2.2 por linha está nas notas da coluna da direita; linhas marcadas "not re-verified 2.27.2.2" não foram re-rastreadas. Linhas adicionadas ao final.

| Tópico | Motivo |
|---|---|
| Expansão de "VPC" | nunca expandida no cliente; inferida como Verified Parent/guardian Consent |
| O que lança `VpcSponsorActivity` e define seus argumentos de navegação | nenhum ponto de chamada estático encontrado em lugar algum na árvore decodificada; não exportada, sem intent-filter |
| A própria submissão de aprovar/recusar (operação de rede, id de tela) | não implementada neste pacote; Bloks inferido, nenhum identificador capturado |
| Se a recusa agenda a exclusão do lado do servidor, ou a contagem regressiva é puramente informativa | nenhuma chamada de rede em `VpcSponsorDeclinedFragment`; a exclusão é assumida como já iniciada do lado do servidor no momento em que esta tela é renderizada |
| O que roteia a conta de um adolescente para a revisão do responsável em primeiro lugar | não rastreado; nenhuma condição de gatilho encontrada neste pacote |
| Relacionamento, se houver, com `managedaccount.*` | nenhuma referência cruzada encontrada em nenhuma direção |
| Texto final de lançamento de todas as strings de `vpc.sponsor` | esta build beta embarca texto placeholder Lorem-ipsum |
| Semântica exata dos estados null/true/false de `ContextualAgeCollectionRepository.A06()` além de "desconhecido/suficiente/insuficiente" | inferida apenas do fluxo de controle; nenhum nome de campo ou enum encontrado |
| Tráfego real | apenas análise estática; nada capturado ou exercitado em runtime |
| (2.27.2.2) Formatos de request/response e variáveis de `VpcRedeemConsent` / `VpcDecideConsent` / `VpcRequestConsent` | não determináveis estaticamente; a semântica das ops é inferida a partir de nomes e literais |
| (2.27.2.2) Se o token de path do link do Family Center vira `vpc_request_id`; chamadores completos de `X/Qrp` | regex e `setClassName` found, mapeamento `inferred`, chamadores não rastreados |
| (2.27.2.2) Pelo que o gate `ContextualAgeCollectionRepository.A06()` foi substituído; o roteamento por subtipo de `CACResult` | not re-verified 2.27.2.2; o repositório não é mais referenciado a partir de `vpc/` |
| (2.27.2.2) Para onde foi o papel do lado da conversa `VpcSponsorActionCoordinatorImpl` | classe sumiu; a string de log `VpcSponsorActionCoordinator/launchApproval sponsor flow not launched` sobrevive em `X/RgG`, papel `inferred` |
| (2.27.2.2) Se recusar ainda mostra uma contagem regressiva | o argumento de timestamp sumiu, substituído pelo boolean `shows_account_deletion`; código do fragment Declined não rastreado além disso |
| (2.27.2.2) Se `vpc.teen`, `VpcSponsorNotSavedDialogFragment` e a entrada do Family Center são novos na 2.27.2.2 | nenhuma árvore 2.26.49.6 disponível para diff dessas classes |

---

## 11. Fluxo (até onde a evidência alcança, estado 2.26.45.10; estado atual na seção 12)

```
[Server / push — mechanism unresolved]
   │
   ▼
[VpcSponsorActivity starts] (launch args: vpc_teen_name, vpc_account_deletion_time_ms, navigation)
   │
   ▼
ContextualAgeCollectionRepository.A06() : Boolean?
   │
   ├─ null  ──► [Bloks age-verification screen] ──► onAgeCollectionResult(CACResult)
   │                                                     │
   │                                     ┌───────────────┼───────────────────┐
   │                                     ▼               ▼                   ▼
   │                             boolean payload   dismissed/blocked   no-age / failed
   │                             (re-enter below)      Exit               ErrorExit
   │
   ├─ true  ──► ConsentNoticeScreen
   │                 │
   │                 ▼
   │      [approve/decline prompt — not native to this package; inferred Bloks, unknown op]
   │                 │
   │      ┌──────────┼──────────────────┐
   │      ▼          ▼                  ▼
   │  ApprovedScreen  DeclinedScreen      (re-check of current state == ConsentNoticeScreen
   │      │          (accountDeletionTimeMs)   with no result yet falls to ErrorExit)
   │      ▼                 ▼
   │  VpcSponsorApproved  VpcSponsorDeclined
   │  Fragment ("Done")   Fragment (countdown text, "Done")
   │
   └─ false ──► CannotReviewScreen(teenName) ──► VpcSponsorCannotReviewFragment ("OK")
```

---

## 12. Estado na 2.27.2.2 (consumer e Business, estático)

Evidência da re-verificação 2.27.2.2 do research archive em `Protocols/teen-account-sponsor-consent` mais uma checagem pontual de smali de ambas as árvores. O pacote cresceu em duas etapas: `2.26.48.10` (prompt de consentimento nativo, novo tipo de nav) e `2.26.49.6` (nomes de classe legíveis, ligação MEX). Nada testado em runtime.

### 12.1 Layout do pacote (found)

| Classe (legível, não renomeada) | Papel |
|---|---|
| `VpcSponsorActivity` | hospedeira; `android:exported="false"`, sem intent-filter (re-verificado, linha 1767 do manifesto) |
| `VpcSponsorNavigationViewModel`, `VpcSponsorConsentViewModel` | chaves de lançamento `vpc_request_id` (obrigatória), `vpc_chat_jid`, `navigation`; literais de scope `META`, `WHATSAPP`, `WHATSAPP_META_AI` (changed in 2.27.2.2 vs 2.26.49.6: sem literal `META_AI` avulso); `APPROVE`, `REJECT` |
| `VpcRequestResolverImpl` | resolve a revisão pendente: MEX `VpcRedeemConsent`, literal `REDEEM`, logs `VpcRequestResolver/resolve redeem failed reason=`, `...not actionable consents=`, `dpdpConsents` |
| `VpcSponsorConsentFragment`, `VpcSponsorConfirmAgeFragment`, `VpcSponsorLoadingFragment` | prompt de consentimento nativo, confirmação de idade, carregamento |
| `VpcSponsorApprovedFragment`, `VpcSponsorDeclinedFragment`, `VpcSponsorCannotReviewFragment` | telas terminais |
| `VpcSponsorPoliciesBottomSheet`, `VpcSponsorNotSavedDialogFragment` (tags `vpc_sponsor_not_saved_dialog_close` / `_try_again`), `VpcSponsorUnavailableDialogFragment` (extra `reason`, agora em `com.whatsapp.vpc.sponsor`) | sheet de políticas e diálogos |
| `vpc/mex/*` (`VpcConsentMexKt`, `VpcConsentDecisionClient`), `vpc/teen/*` | clientes MEX; pacote do lado do adolescente (seção 12.6) |

As classes de sponsor estão espalhadas por vários arquivos dex na 2.27.2.2 (consumer `smali_classes{3,4,12,13}`; Business `smali_classes{4,5,13}`).

### 12.2 Estados de navegação (found; ids rotacionam a cada build)

Estados: `ResolvingRequest`, `AgeCollectionScreen`, `ConfirmAgeScreen`, `ConsentScreen`, `ApprovedScreen`, `DeclinedScreen`, `CannotReviewScreen`, `ErrorExit`, `Exit`. Payloads (2.26.49.6, found; não re-resolvidos para ids de classe da 2.27.2.2): `ConsentScreen(teenName, showsAccountDeletion, scope)`, `ApprovedScreen(scope)`, `DeclinedScreen(showsAccountDeletion)`, `CannotReviewScreen` sem campos. Argumentos de fragment da 2.27.2.2 (found, `X/RTg`, `X/RWz`, `X/OjO`): `teen_name`, `shows_account_deletion` (boolean), `request_scope`, `requester_app`, `requester_account_id`. Um boolean substitui o timestamp de exclusão.

### 12.3 Caminho de entrada (found; mapeamento do token inferred)

| Item | Valor |
|---|---|
| Entrada exportada | `com.whatsapp.deeplink.ui.WhatsAppVpcEntryActivity`: VIEW/BROWSABLE, `autoVerify`, `https://familycenter.meta.com/approval/confirm_info_proto/`, meta-data `com.meta.familycenter.vpcrouting.PROTOCOL_VERSION=1` |
| Validação do path | regex `^/approval/confirm_info_proto/([A-Za-z0-9_-]{1,1024})/?$` (`X/VWw`) |
| Extras de roteamento lidos | `ATTEMPTED_APP_IDS`, `CANDIDATE_ORDER`, `CORRELATION_ID`, `HAND_OFF_COUNT`, `INCOMPLETE_FALLBACK_APP_ID`, `vpc_order`, `vpc_routed`; semântica desconhecida |
| `Intent` de lançamento | `X/Z1h`, `X/Qrp`: `setClassName("com.whatsapp.vpc.sponsor.VpcSponsorActivity")` + `vpc_request_id` (`Qrp`: + `vpc_chat_jid`) |
| Removido | o filtro `whatsapp://dpdp_vpc` da 2.26.49.6: nenhum `dpdp_vpc` no manifesto, smali ou res |

Que o token de path da URL vira `vpc_request_id` é **inferred**. O enquadramento DPDP (Índia) é **inferred** a partir dos literais `INDIA_DPDP` e `dpdpConsents`.

### 12.4 Operações MEX (found; semântica inferred)

Schema `whatsapp-android-mex`, ids de `assets/whatsapp-android-mex_client_persist_ids.json` (inalterados desde a 2.26.49.6, nenhuma op Vpc no diff de doc_ids 2.26.49.6 a 2.27.2.2; checagem pontual 2.27.2.2):

| Operação | doc_id | Usada por | Semântica |
|---|---|---|---|
| `VpcRedeemConsent` | `30279632131623655` | `vpc/sponsor/VpcRequestResolverImpl` | resgatar um token de request (inferred, literal `REDEEM`) |
| `VpcDecideConsent` | `27431173896580682` | `vpc/mex/VpcConsentDecisionClient` | aprovar/rejeitar (inferred, literais `APPROVE`, `REJECT`) |
| `VpcRequestConsent` | `29459387233691016` | apenas `vpc/teen/VpcTeenConsentRequester` (literais `INDIA_DPDP`, `REQUEST`, `program`, `recipient`), não o pacote sponsor | request do lado do adolescente (inferred) |

Variáveis e respostas: **unknown**.

### 12.5 Proto de mensagem

`vpcRequestMessage = 139` (`PW9`: `payloadSchemaVersion`, `scopeHint`, `token`) no proto de mensagem desofuscado; presente desde a 2.26.48.10, sem mudança no diff 2.26.49.6 a 2.27.2.2 (found). Como o sponsor o recebe e sua ligação com `vpc_request_id` são **unknown**.

### 12.6 Pacote do lado do adolescente `com.whatsapp.vpc.teen` (found, não rastreado)

`VpcTeenAskParent`, `VpcTeenConsentRequester`, `VpcTeenRecipientRepository`, `VpcTeenActivity` (`.../teen/ui`), `VpcTeenQrCodeActivity` (`.../teen/qr`); ambas as activities `exported="false"`. Presente em consumer e Business. Se é novo desde a 2.26.49.6 é unknown.
