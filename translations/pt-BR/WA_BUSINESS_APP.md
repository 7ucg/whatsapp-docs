<!-- src-sha1: 7023f792c0ddd3fb87ee94523a4b6f43b40128b1 -->
# WhatsApp App Empresarial — Full RE Report
**Versão:** 2.27.2.2 (consumer e Business, mesma build; pontos anteriores com tag inline 2.26.37.6 / 2.26.38.10-39.3 / 2.26.45.7-45.10 / 2.26.49.5-49.6) | **Data:** 2026-12-31
**Escopo:** diff estrutural do APK WhatsApp Business (`com.whatsapp.w4b`) contra o WhatsApp consumer (`com.whatsapp`) em cinco pares de build (2.26.37.6 a 2.27.2.2) — raízes de pacote exclusivas do Business, a pilha React Native, diff de bibliotecas nativas, assimetria de catálogo doc_id GraphQL/MEX/`www`/`facebook-schema`, diff de permissões/manifesto/assets, paridade no nível de wire (namespaces, contêiner `Message`), superfícies de desenvolvedor/debug/mock exclusivas do Business e exclusivas do consumer, recursos do Business desativados por padrão com gate no servidor; distinção da WhatsApp Business API/Cloud API e da Managed Account

---

## 1. Visão geral

WhatsApp Business é um app separado (`com.whatsapp.w4b`), não um modo alternável dentro do WhatsApp consumer. Ele compartilha o núcleo do protocolo Signal, o transporte Noise, e a maior parte da UI de chat com o WhatsApp consumer, mas embarca seu próprio conjunto de pacotes para recursos exclusivos de empresas e inclui uma dependência — um runtime React Native completo — que o consumer não carrega de forma alguma.

Este relatório cobre apenas o **app em si**, comparado como APK contra o WhatsApp consumer. É um eixo diferente de dois outros conceitos adjacentes a "business" já documentados neste repositório:

| Conceito | O que é | Relatório |
|---|---|---|
| **App WhatsApp Business** (este relatório) | Um APK de cliente distinto (`com.whatsapp.w4b`) que uma empresa instala em um telefone, com sua própria UI para catálogo, etiquetas, mensagens de ausência, anúncios | aqui |
| **WhatsApp Business API / Cloud API** | Infraestrutura do lado do servidor que hospeda/retransmite as mensagens do número de uma empresa, usada no lugar de ou junto com o app Business; sinalizada em qualquer cliente apenas via campos de certificado de nome verificado (`host_storage`, `actual_actors`, prefixo de emissor `smb:`/`ent:`) e banners de coexistência `business_state_id` | `WA_MANAGED_ACCOUNT.md` §9 |
| **Managed Account** | A própria conta consumer de um menor, supervisionada por um pai/responsável (`ManagedAccount*`/PAA/PMA/PMTA); não relacionado a nenhum dos conceitos business, não existe rótulo "gerenciado" para o caso business | `WA_MANAGED_ACCOUNT.md` §1-8 |

Uma única empresa pode combinar os três: rodar o app Business em um dispositivo, delegar partes de seu tráfego a um provedor de Cloud API (coexistência), enquanto a conta do parceiro de chat é uma conta consumer comum. Ver §9 para como esses interagem.

Fonte de evidência: um diff estático de pacote/asset/manifesto entre `WA-Business_2.26.45.7.apk` e `WhatsApp_2.26.45.10.apk` (par beta atual no momento do diff, não uma comparação versão-a-versão). Nenhum decompile jadx de APK completo foi executado em nenhum dos dois lados (regra rígida de segurança); todas as descobertas abaixo são no nível de árvore smali do apktool, JSON de assets, e manifesto reconstruído. Os tiers seguem `found`/`inferred`/`unknown` conforme o contrato de evidência do research archive.

**Atualização 2.27.2.2 (2026-12-31):** ambos os apps foram re-comparados na `2.27.2.2` (versionCode `270200200` em ambos, `com.whatsapp` vs `com.whatsapp.w4b`), apenas estático (árvores apktool de smali/assets/manifesto, extração proto do research archive); nada `tested`. Os números abaixo mantêm o valor 2.26.45.x quando não foram re-medidos e levam uma tag inline `(2.27.2.2: ...)` quando foram re-medidos. Apenas o diff de biblioteca nativa (§4) não pôde ser repetido para a build Business e permanece no valor 2.26.45.x. As seções 1.1, 2.4, 4.1, 5.4, 6.1-6.4 e 10-12 acrescentam a série Business-vs-consumer do research archive abrangendo várias versões (2.26.37.6, 2.26.38.10 vs 2.26.39.3, 2.26.45.10 vs 2.26.45.7, 2.26.49.6 vs 2.26.49.5, 2.27.2.2) e a varredura de desenvolvedor/beta/debug da 2.27.2.2; verificado por amostragem contra as árvores apktool da 2.27.2.2 (`debuggable="false"` nos dois manifestos, `DevSettingsActivity` declarada no manifesto do Business, `MOCK Insights data requires a Debug build` e `sandbox_subdomain` no smali do Business, `StartSimulation`/`CoachSimulationMessage`/`SmbVaultExperimentArm`/`WhatsAppGraphQLLogQEExposure` apenas no catálogo `facebook-schema` do Business).

### 1.1 Comparação entre versões — found

Cinco pares de build foram comparados estaticamente pelo research archive (`Etc/wa-vs-business-comparison.md`, `Etc/wa-vs-business-research/`, `Etc/whats-new-2.26.45.10/business-diff.md`, `Etc/dev-beta-features-2.27.2.2/research/business-vs-consumer.md`). Apenas 2.26.37.6 e 2.27.2.2 são pares de mesma build (`versionCode` idêntico); nos demais as duas variantes são builds diferentes, então alguns deltas são defasagem de build, não divergência de variante.

| Item (consumer / Business) | 2.26.37.6 | 2.26.38.10 / 2.26.39.3 | 2.26.45.10 / 2.26.45.7 | 2.26.49.6 / 2.26.49.5 | 2.27.2.2 |
|---|---|---|---|---|---|
| Tipo de par | mesma build, `263700603` | misto, `263801000` / `263900300` | misto | misto, `264900606` / `264900503` | mesma build, `270200200` |
| targetSdk | 36 | 36 | não registrado | 37 | 37 |
| Classes smali | 101.386 / 110.305 (+8,8 %) | 103.081 / 112.850 (+9,5 %) | não contado (diretórios de caminho de pacote 3.710 / 4.281) | 140.476 / 133.520 (Business menor: defasagem de build) | 139.079 / 146.984 (+5,7 %) |
| Ops `mex` | 225 / 225 | 225 / 225 | 242 / 242 | 252 / 252 | 260 / 260 |
| Ops `wamo` | 23 / 23 | 22 / 22 (1 defasagem de `doc_id` compartilhado) | 22 / 22 | 22 / 22 | 22 / 22 |
| Entradas `_client-persist` | 52 / 52 | não listado | não listado | 57 / 57 | 57 / 57 |
| Ops `www` | 208 / 210 | 213 / 214 | 244 / 237 | 278 / 261 | 288 / 270 |
| `www` exclusivas Business / consumer | 2 / 0 | 2 / 1 | 4 / 11 | 4 / 21 | 4 / 22 |
| Ops `facebook-schema` | 15 / 202 | 15 / 211 | 17 / 224 | 17 / 234 | 17 / 241 |
| `facebook-schema` exclusivas Business / consumer | 188 / 1 | 197 / 1 | 215 / 7 | 223 / 6 (derivado) | 230 / 6 |
| `com/whatsapp/*` exclusivos Business / consumer (a contagem difere por passagem) | 44 / 10 | 43 / 9 | 45 raízes / não listado | 48 / 13 | 53 / 14 |
| Campos do contêiner `Message` | 110 em ambos | não verificado | `unknown` (estágio proto falhou) | 119 em ambos | 119 em ambos |
| Literais `xmlns` | 30 / 31 | 30 / 31 | não verificado | 29 / 30 | 29 / 30 |
| `<service>` exclusivo do Business | nenhum | nenhum | não verificado | `SmbLinkingService` | `SmbLinkingService` |

Leitura: `mex`/`wamo`/`_client-persist` permanecem idênticos em todos os pares; a superfície específica do Business está em `facebook-schema` (ops exclusivas do Business de 188 a 230 ao longo da série) e em pacotes de código; a camada no nível de wire (§10) não diverge. Diferenças de `doc_id` em ops compartilhadas aparecem apenas em pares mistos: 3 ops na 2.26.38.10 / 2.26.39.3 (`WamoLeadGenFormQuery`, `GetPixBankList`, `WaAutofillAddPayCreditCard`, defasagem de build) e 0 na 2.27.2.2.

---

## 2. Diff no nível de pacote — found

Comparando todo diretório sob `smali*/` em cada árvore apktool: o Business tem 4.281 diretórios de caminho de pacote únicos (15 árvores `smali_classesN`), o consumer tem 3.710 (14 árvores). 853 caminhos existem apenas no Business, 282 apenas no consumer. 45 raízes de pacote `com/whatsapp/*` de nível superior são exclusivas do Business (o próprio diretório raiz ausente no consumer, não apenas um subcaminho). (2.27.2.2: Business 4.869 diretórios / 16 árvores `smali_classesN`, consumer 4.178 / 15; 1.022 caminhos apenas no Business, 331 apenas no consumer; 53 raízes `com/whatsapp/*` de nível superior exclusivas do Business e 14 exclusivas do consumer; contados como diretórios distintos sob toda árvore `smali*`. `maiba` saiu do conjunto exclusivo, ver §2.2.)

### 2.1 Raízes de pacote exclusivas do Business, por cluster de recurso

| Cluster | Raízes de pacote | Notas |
|---|---|---|
| Mensageria de ausência / saudação / resposta rápida | `businessaway`, `businessgreeting`, `businessquickreply`, `businessmissedcallfollowup` | recursos centrais de auto-resposta SMB |
| Etiquetas / agentes / atribuição de chat | `chatassignment`, `authagent`, `authagentfeaturecontrol`, `smbmultideviceagents`, `businesscontactmanager`, mais `lists/smb/labels` (subcaminho; a raiz `lists` é compartilhada) | assentos de agente e edição de etiqueta |
| Configuração de perfil / verificação | `businessregistration`, `protectedbusinessaccounts`, `metaverified` | |
| Catálogo/pedidos (lado de gerenciamento) | `ordermanagement` | a própria navegação/edição de catálogo (`catalog`, `businessproduct`, `businesscollection`) é **compartilhada** — ver §2.2 |
| Anúncios / integração Meta Ads | `ads4ads`, `adscreation`, `adcreationinterfaces` | ver §3 para o vínculo com React Native |
| Cobrança / assinaturas (tiers de API) | `metabilling`, `metabillingui`, `subscription`, `billingui` | |
| Coexistência app-para-API | `coexistence`, `connectedaccounts`, `linkedaccounts`, `dynamicaudience` | faz a ponte com o lado Cloud API, §9 |
| Agente business de Meta AI | `bizai`, `genai`, `maiba` | `maiba` não é mais uma raiz exclusiva na 2.27.2.2: o consumer a carrega com uma única classe (`maiba/smb/onboarding/api/MaibaSmbAgentOnboardingCache`) contra 384 classes no Business (§2.2) |
| Ferramentas business / compliance | `businesstools`, `businessinsights`, `rapidfeedbacksurvey`, `reportblocksharing`, `statistics`, `integrityenforcementsinfra`, `eligibilitychecker`, `googleeligibilityapi`, `smb`, `smbauth`, `waloginmbs`, `marketingmessage`, `marketingmessagemanagement`, `mediatemplates`, `bizdatasharing`, `bizgallerypicker`, `bizmedia` | |
| Raízes exclusivas do Business na 2.27.2.2, ausentes da tabela acima (2.27.2.2) | `appointments` (46 classes; corresponde às ops `*SmbBooking*`/`*AppointmentService*` em §5.3), `businesshomenotes` (5), `linkedmedia` (2), `adsdatasharing`, `bizaccountinfo`, `bizchatfooterqp`, `blokssmb`, `businesscallingreasons`, `ctwaqualitysurvey`, `messagedelete` (1 classe cada) | `found`; se cada uma é nova na 2.27.2.2 ou foi omitida da tabela da 2.26.45.7 é `unknown` (essa árvore não é mantida) |

### 2.2 Raízes compartilhadas com subpacotes exclusivos do Business

Algumas raízes existem em ambos os apps porque o consumer pode visualizar/consumir dados do lado business, mas os subpacotes de edição/gerenciamento são exclusivos do Business:

- `com/whatsapp/businessprofile/` — raiz compartilhada; `businessprofileaddress`, `businessprofilecategory`, `businessprofileedit` (+ `boostmedia`, `businessprofilecompleteness`), `businessvertical`, `businesscompliance/smb/...` são exclusivos do Business. O consumer mantém apenas os subpacotes de visualização de perfil do lado de leitura.
- `com/whatsapp/lists/` — raiz compartilhada (modelo de dados/UI de etiqueta, `labelitem` em ambos); o subpacote de **edição** de etiqueta `lists/smb/labels` é exclusivo do Business.
- `catalog`, `businessproduct` (+ `businessproductlist`), `businesscollection` — raízes compartilhadas, confirmadas presentes na árvore smali do consumer como a UI de **navegação** de catálogo/produto exibida ao visualizar um chat de empresa.
- `com/whatsapp/maiba/` (2.27.2.2) — raiz compartilhada, mas o consumer mantém uma classe (`MaibaSmbAgentOnboardingCache`, `maiba/smb/onboarding/api`); as outras 383 classes do Business (conversa/composer, modo demo, `common/ui`, ...) são exclusivas do Business. `found`; o motivo do stub no consumer é `unknown`.
- Re-verificado na 2.27.2.2: `businessprofile` e `lists` continuam divididos da mesma forma (exclusivos do Business: `businessprofileaddress`/`businessprofilecategory`/`businessprofileedit`/`businesscompliance/smb`, `lists/smb/...`; subdiretórios adicionais exclusivos do Business `businessprofile/ui` e `lists/smb/ui`, `lists/smb/labels/detectedoutcomes`).

Formato geral: a visualização de catálogo/produto, a visualização de perfil business, e a exibição de etiquetas são compartilhadas; a edição de catálogo/perfil, a mensageria de ausência/saudação/resposta rápida, a edição de etiquetas, a autenticação de agente/multi-dispositivo, a criação de anúncios, e a coexistência com Cloud API são exclusivas do Business.

### 2.3 Pacotes exclusivos do consumer — found, não agrupados

282 caminhos existem apenas no consumer. Uma verificação pontual não revelou um cluster temático comparável em tamanho ao conjunto exclusivo do Business; a maioria são filhos aninhados de um número menor de raízes exclusivas do consumer. Não investigado em profundidade — listado como uma lacuna aberta em §8.

(2.27.2.2: 331 caminhos exclusivos do consumer, 14 raízes de nível superior exclusivas do consumer: `bloksconsumer`, `caravan` (eSIM/planos, 46 classes, correspondendo às 11 ops `Caravan*` em §5.2), `chatrestrictions`, `continuity`, `hera` (10), `labyrinth` (23, correspondendo às ops `WaLabyrinth*`), `metasaves`, `npci`, `orbit` (15), `orbitmessages`, `orbitsso`, `pixel`, `searchuserjourney`, `whatsappplus` (2). `found` no nível de nome de pacote; a função de cada raiz é `inferred` a partir de nomes e nomes de op.)

### 2.4 Movimento do conjunto de pacotes entre versões — found

As contagens vêm de listagens de diretório por passagem com normalizações diferentes (esta tabela: nomes de subpacotes `com/whatsapp/*`; §2.1 acima: raízes de nível superior), então compare os movimentos, não as contagens absolutas.

| Par | Exclusivos do Business | Exclusivos do consumer | Movimento |
|---|---|---|---|
| 2.26.37.6 | 44 | 10: `aichathistory`, `car`, `chatrestrictions`, `continuity`, `hera`, `orbit`, `orbitmessages`, `orbitsso`, `pixel`, `teetransparency` | linha de base; os exclusivos do Business incluem `bizalerts`, `invitelink`, `billingui` |
| 2.26.38.10 / 2.26.39.3 | 43 | 9 | `invitelink` presente em ambos (o consumer ganhou); `orbitsso` ausente das duas árvores (causa `unknown`) |
| 2.26.49.6 / 2.26.49.5 | 48 | 13 | novos exclusivos do Business vs 2.26.37.6: `appointments`, `bizmedia`, `businesscallingreasons`, `businesshomenotes`, `integrityenforcementsinfra`, `linkedmedia`; `bizalerts` não é mais exclusivo do Business; `orbitsso` de volta no consumer; `car` compartilhado; `invitelink` e `teetransparency` sumiram; totais 298 diretórios `com/whatsapp/*` consumer / 333 Business |
| 2.27.2.2 | 53 | 14 | mais exclusivos do Business vs a lista da 2.26.37.6: `adsdatasharing`, `bizaccountinfo`, `bizchatfooterqp`, `blokssmb`, `ctwaqualitysurvey`, `messagedelete` (mais as adições da 49.5); `maiba`, `car`, `bizalerts` em ambas as árvores; `invitelink`, `teetransparency`, `aichathistory` não têm diretório em nenhuma; `smbmultideviceagents` exclusivo do Business; totais 306 nomes de diretório distintos consumer / 345 Business |

Das raízes vistas pela primeira vez após a 2.26.37.6, `bizmedia` e `integrityenforcementsinfra` já estão na lista de raízes da 2.26.45.7 (§2.1); `appointments`, `businesshomenotes`, `linkedmedia`, `businesscallingreasons` estão ausentes dessa lista mas presentes na 2.26.49.5 (a lista da 45.7 pode estar incompleta: `unknown`). Se cada adição da 2.27.2.2 é nova em relação à 2.26.49.5 não foi verificado: `unknown`.

---

## 3. A pilha React Native — found, exclusivo do Business

Descoberta inesperada: o Business embarca uma pilha React Native completa ausente do consumer no nível de pacote, não apenas um módulo de recurso extra.

| Pacote | Business | Consumer |
|---|---|---|
| `com/facebook/react/*` (bridge, fabric, animated, devsupport, turbomodule, …) | 88 diretórios (2.27.2.2: 81) | 0 |
| `com/facebook/catalyst/*`, `com/facebook/fbreact/*` (módulos de bridge RN, i18n, safe-area) | presente (2.27.2.2: 9 + 9 diretórios) | ausente |
| `com/facebook/hermes/*` | 3 diretórios (2.27.2.2: 4, incl. `reactexecutor`, `instrumentation`) | 1 diretório (2.27.2.2: 2, `hermes` + `hermes/unicode`, uma classe `AndroidUnicodeUtils`) — apenas uma referência solta, sem nenhum `com/facebook/react` para formar par, ou seja, não é um runtime RN funcional |
| `com/caverock/androidsvg`, `com/crossapp/graphql/facebook/*` | presente | ausente |
| (2.27.2.2) `com/crossapp/*` | `graphql/cxp_and_master_account`, `graphql/subs`, `tigonhttp/noise` | apenas `graphql/cxp_and_master_account`, `tigonhttp/noise`; não há `com/crossapp/graphql/facebook` em nenhuma das árvores 2.27.2.2, então a linha acima não vale mais como escrita; `androidsvg` continua exclusivo do Business |

Corroborado no nível de biblioteca nativa (§4): `libreactnative.so` (runtime RN), `libappmodules.so` (o carregador nativo do bundle JS do RN), e `libimagepipeline.so` (Fresco, o pipeline de imagem do RN) são arquivos `.so` exclusivos do Business.

**Inferred**, não confirmado: alguma superfície exclusiva do Business — mais plausivelmente a criação de anúncios (`adscreation/lwi/react/*` tem um subpacote `react` diretamente dentro de `lwi`), Meta-billing, ou onboarding de coexistência — é implementada como telas React Native embutidas em vez de UI Android nativa. Qual recurso específico usa a pilha RN não está confirmado apenas pelos nomes de pacote; precisaria de um decompile delimitado das classes `adscreation/lwi/react/activity`. Esta é a "dependência surpreendente" mais clara que resta: um app de mensageria para empresas embute um runtime JS de UI multiplataforma, aparentemente apenas para uma ou poucas telas (a criação de anúncios é a correspondência de nomenclatura mais forte).

### 3.1 Tabela de rotas RN e bundle — found (2.27.2.2)

- O Business embarca o bundle de bytecode Hermes `assets/WhatsAppSMBAndroidBundle.js.hbc` (2.178.485 bytes), carregado de `assets://` por `com/whatsapp/adscreation/lwi/react/ReactInstanceHolder`, mais `assets/rctnavigation.json` com **19** rotas RN.
- Todas as 19 rotas são rotas de cobrança: 17 sob `/business_payments/*` (`ADD_FUNDS`, `ADD_PM`, `MANAGE_AUTO_RELOAD`, `DISABLE_AUTO_RELOAD`, `CANCEL_ADD_FUNDS_POST_SCREENING`, `COUNTRY_CURRENCY_TIMEZONE`, `CREATE_NEW_FROM_OLD`, `GUIDED_EXPERIENCE_NUX_INIT`, `INIT_3DS`, `MANAGE_PAYMENT_THRESHOLD`, `PAY_NOW`, `RISK_VERIFY_SDC`, `RISK_VERIFY_3DS`, `TAX_INFO_FORM`, `VERIFY_COUNTRY`, `VERIFY_CREDENTIAL`, `VERIFY_CREDIT_CARD_CVV`) mais `/billing_hub_buat` e `/billing_wizard_buat`.
- Activities hospedeiras no manifesto: `WaReactActivity`, `WaReactWizardActivity`, `WaReactRouteActivity`, `WaBillingHubActivity`, `WbBillingFlowReactActivity` (todas sob `adscreation/lwi/react/activity`), com `WaReactBillingHubFragment`/`WaReactWizardFragment`/`WbBillingFlowReactFragment` em `.../react/fragment`.
- Consequência: a superfície RN roteada é o **fluxo de pagamento de anúncios/Meta-billing** (hospedado dentro do pacote de criação de anúncios), não as telas de criação de anúncios em si. Isso restringe o palpite "criação de anúncios / Meta-billing / coexistência" acima para cobrança; se o bundle de 2,1 MB contém outras telas não roteadas permanece `unknown` (bytecode Hermes não desmontado).
- Research archive: `Etc/dev-beta-features-2.27.2.2/research/business-vs-consumer.md` §1.1, §1.13 e `deep/g29.md`.

---

## 4. Diff de biblioteca nativa — found

Comparado o `superpack_index.csv` (o manifesto de biblioteca do próprio contêiner SUPERPACK_OB) entre as saídas de reconstrução dos dois apps:

| | Contagem |
|---|---|
| Bibliotecas consumer indexadas | 84 |
| Bibliotecas Business indexadas | 89 |

**Exclusivas do Business (5):** `libappmodules.so`, `libimagepipeline.so`, `libreactnative.so`, `libwacomponents.so` (o nome sugere uma biblioteca de componentes-bridge RN de autoria do WhatsApp, não o RN padrão), `libzstddecoder.so` (provavelmente descompressão de bundle/asset do RN).

**Exclusivas do consumer:** nenhuma — todo nome de biblioteca do consumer também aparece no índice do Business.

(2.27.2.2: não repetido. A build consumer agora tem 89 bibliotecas extraídas (research archive, todas despejadas no Ghidra); o `libs.so` superpack do Business não foi extraído, então a lista de bibliotecas do Business, os cinco nomes exclusivos do Business e a identidade das seis bibliotecas compartilhadas são `unknown` para a 2.27.2.2. Uma varredura com `strings` nos dois contêineres `libs.so` mostra `libimagepipeline.so` e `libwacomponents.so` apenas no do Business, consistente com a lista acima; os outros três nomes não são visíveis dessa forma. O `libs.so` tem 15.409.264 bytes no Business contra 15.474.904 no consumer, então os contêineres diferem.)

As 6 bibliotecas decompiladas por device-oracle compartilhadas por ambos os apps (`libwhatsapp.so`, `libwhatsappmerged.so`, `libwasafe.so`, `libvoprf-ed25519.so`, `libohai.so`, `libcurve25519.so`) são idênticas entre os dois apps (mesmos tamanhos, mesmas contagens de símbolo/export) — o núcleo do protocolo Signal/atestação/integridade de cliente não é tocado pela build Business. A pilha React Native + Fresco é exclusiva do Business tanto no nível de pacote Java/Kotlin quanto no nível de biblioteca nativa — uma descoberta consistente em duas camadas.

### 4.1 Conjunto nativo ao longo da série — found

| Par | Descoberta |
|---|---|
| 2.26.37.6, 2.26.38.10 / 2.26.39.3 | `lib/arm64-v8a` contém os mesmos três arquivos em ambos (`libs.so`, `libsuperpack.so`, `libunwindstack_binary.so`), chamado de "conjunto idêntico"; isso comparou nomes de arquivo, não o payload do superpack, então não contradiz as 5 bibliotecas exclusivas do Business em §4 |
| 2.26.49.6 / 2.26.49.5 | manifestos assinados de code-transparency (`META-INF`): o consumer lista 55 libs nativas incl. o conjunto QNN HTP (`npu_sr_qnn*`) e `libSecureComponent.so`; o Business lista 16 (`libgojni`, `libs`, `libsuperpack`, `libunwindstack_binary`) |
| 2.27.2.2 | `libsuperpack.so` e `libunwindstack_binary.so` byte-idênticos; `libs.so` difere (15.474.904 B consumer vs 15.409.264 B Business); o consumer embarca adicionalmente `libSecureComponent.so`; JWT de code-transparency: consumer 71 arquivos de código / 55 entradas `.so`, Business 33 / 16 (as 4 libs acima x 4 ABIs); conteúdo do payload do superpack não comparado: `unknown` |

---

## 5. Diff de catálogo doc_id GraphQL / MEX / `www` / `facebook-schema` — found

Cada app embarca seu próprio catálogo doc_id `assets/whatsapp-android-<schema>_client_persist_ids.json`, lido diretamente da árvore de assets decodificada pelo apktool (sem necessidade de decompile).

| Schema | Ops Business | Ops consumer | Exclusivo Business | Exclusivo consumer |
|---|---|---|---|---|
| `mex` | 242 (2.27.2.2: 260) | 242 (2.27.2.2: 260) | 0 | 0 — conjunto idêntico |
| `wamo` | 22 (2.27.2.2: 22) | 22 (2.27.2.2: 22) | 0 | 0 — conjunto idêntico |
| `www` | 237 (2.27.2.2: 270) | 244 (2.27.2.2: 288) | 4 (2.27.2.2: 4) | 11 (2.27.2.2: 22) |
| `facebook-schema` | 224 (2.27.2.2: 241) | 17 (2.27.2.2: 17) | 215 (2.27.2.2: 230) | 7 (2.27.2.2: 6) |

(2.27.2.2: re-contado a partir de `assets/whatsapp-android-<schema>_client_persist_ids.json` nas duas árvores 2.27.2.2; `found`. Para todo nome de op presente nos dois apps, o `doc_id` é idêntico, nos quatro schemas.)

### 5.1 `mex` e `wamo` — idênticos entre os apps

Ambos os catálogos têm exatamente os mesmos nomes de operação em ambos os APKs (a diferença de conjunto é vazia, não apenas igual em contagem). O Business não carrega nenhuma superfície MEX/GraphQL específica do Business neste nível de schema — ele compartilha o catálogo do consumer por completo.

### 5.2 `www` — pequena assimetria

- Exclusivo do Business (4; inalterado na 2.27.2.2): `BPAccessTokenAndSessionCookiesMutation`, `CatkitTypeaheadProxy`, `WACreateEnforcementAppeal`, `WAGetEnforcementAppealStatus`.
- Exclusivo do consumer (11; 2.27.2.2: 22, as mesmas 11 mais 11 ops `Caravan*`: `CaravanAcceptTermsMutation`, `CaravanCancelPlanMutation`, `CaravanCheckoutMutation`, `CaravanContractQuery`, `CaravanDestinationsQuery`, `CaravanEligibilityQuery`, `CaravanInstallInfoQuery`, `CaravanMyPlansQuery`, `CaravanOrderQuery`, `CaravanPlanDetailsQuery`, `CaravanPlansQuery`): `WaAutofillAcknowledgeWalletTerms`, `WaAutofillFetchContactData`, `WaAutofillFetchSettings`, `WaAutofillSaveContactData`, `WaAutofillUpdateNegativeInteraction`, `WaAutofillUpdateSaveCvv`, `WaCreateLabyrinthBackupMutation`, `WaDeleteLabyrinthAccountMutation`, `WaDeleteLabyrinthThreadsMutation`, `WaRotateLabyrinthEpochMutation`, `WaUploadLabyrinthMessagesMutation`.

O consumer carrega suas próprias ops de pagamentos pessoais/autofill (`WaAutofill*`) e de backup de chat E2E (`WaCreateLabyrinthBackupMutation` etc. — o sistema de backup de chat do WhatsApp, "Labyrinth" internamente) que o Business não tem; o Business carrega algumas ops de apelação de enforcement de conta e sessão/typeahead que o consumer não precisa.

### 5.3 `facebook-schema` — a descoberta principal: 215 ops exclusivas do Business (2.27.2.2: 230)

É aqui que a superfície GraphQL realmente específica do Business vive — não em `mex`/`wamo`, que são byte-idênticos entre os dois apps. O Business carrega 224 ops neste schema contra as 17 do consumer; as 17 do consumer são ops de pagamento pessoal/nonce de comércio não relacionadas (`AcDcCreateCanonicalDigitalCommerceNonce`, `WaAutofillAddPayCreditCard`, `WaGetServerEncryptionKey`, etc.) que o Business não carrega. (2.27.2.2: Business 241, 230 exclusivas do Business; o consumer continua com 17, das quais 6 exclusivas do consumer: `AcDcCreateDigitalCommerceNonse` (substitui `AcDcCreateCanonicalDigitalCommerceNonce`, que está ausente dos dois catálogos 2.27.2.2), `WaAutofillAddPayCreditCard`, `WaAutofillBindCard`, `WaAutofillFetchPaymentData`, `WaAutofillGetEncryptedPan`, `WaGetServerEncryptionKey`; as outras 11 ops do consumer também existem no Business.)

As 215 ops exclusivas do Business (2.27.2.2: 230; todo nome de op de exemplo da tabela foi re-verificado como presente e exclusivo do Business na 2.27.2.2), agrupadas por nome (agrupamento descritivo, derivado de análise estática, não uma taxonomia funcional confirmada):

| Cluster | Ops de exemplo |
|---|---|
| Base de conhecimento / resposta por IA / simulação ("coach") | `FetchAIAbilities`, `KnowledgeRepoFetchV2`, `UpdateAIKnowledge`, `DeleteAIKnowledge`, `CoachSimulationMessage`, `CoachSuggestedReply`, `StartSimulation`, `SubmitSimulationFeedback`, `FetchSuggestedReply`, `MarkSuggestedReplyUsed` |
| Agente business de Meta AI / MAIBA | `MAIBAOnboarding`, `MAIBACompleteParallelOnboarding`, `Maiba1pCalendarEvents`, `MaibaGetCurrentCatalog`, `MaibaDownloadLeadGenFlow`, `MetaAIBizAgentWAAIHome`, `MetaAIBizAgentWACoachingMutation` |
| Lead-gen / agendamentos | `CreateLeadGenFlow`, `GetLeadGenFlowLeads`, `UpdateLeadStages`, `CreateAppointmentFlow`, `GetAppointmentPrefill`, `GetDefaultAvailability`; (2.27.2.2) ops de reserva `CreateSmbBooking`, `AcceptSmbBooking`, `DeclineSmbBooking`, `CancelSmbBooking`, `SmbBookingsSync`, `SmbBookingFreeTimes`, `SmbAppointmentServices`, `CreateSmbAppointmentService`, `UpdateSmbAppointmentService`, `ArchiveSmbAppointmentService` (correspondem à raiz `appointments`, §2.1) |
| Agente de autenticação / multi-agente SMB / login | `AuthAgentCompanyInfoQuery`, `AuthAgentFeaturePolicyQuery`, `AddSmbAgentAndCoexQr`, `SmbRegistrationInit`, `WALoginClaimAuthChallenge`, `WALoginConfirmAuthChallenge` |
| Coexistência app-para-Cloud-API | `CoexUnifiedOnboarding`, `CoexMultiAppEligiblity`, `CoexAppsAndServicesOffboardProduct`, `CoexCompanionPairingStatusCallback`, `CoexistenceQRCodeFetch` |
| Anúncios click-to-WhatsApp (CTWA) | `CTWACreateLookAlikeAudienceMutation`, `CTWAPreviousAdsRecommendationQuery`, `CtwaLinkedMediaQuery`, `CtwaNativeUploadAdMediaMutation` |
| Conta de anúncios / elegibilidade | `AdAccountEligibilityCheckerQuery`, `OnboardToWhatsAppAdAccount`, `WhatsAppBizFetchAdDefaults`, `WhatsAppBizGetEstimatedAdReach` |
| Gerenciamento de catálogo (lado de escrita) | `WhatsAppCatalogAddProduct`, `WhatsAppCatalogEditProduct`, `WhatsAppCatalogDeleteProduct`, `WhatsAppCatalogCreateCollections`, `WhatsAppCatalogProductVisibilityUpdate` |
| Transmissão de mensagem de marketing ("Pro") | `BusinessBroadcastProCampaignContent`, `BusinessBroadcastProCustomAudiencesQuery`, `BusinessBroadcastProInsights`, `WAMarketingMessagesCustomAudienceCreateMutation` |
| Gerenciador de contatos / perfis de cliente | `BizContactManagerProfiles`, `ContactManagerAccessState`, `WACustomerProfiles`, `UpsertWACustomerProfiles`, `DeleteWACustomerProfile` |
| Cobrança / assinatura (tiers cobrados pela Meta) | `FetchSubscriptionState`, `FetchSubscriptionStateV2`, `WaSmbMetaOneTierPaymentPrefetchTargetQuery`, `AcceptBizAiPaymentTerms` |
| Exportação de histórico de chat / integração 3P (GDrive) | `FetchChatHistoryExportStatus`, `GDriveGetFiles`, `UploadHistoricalMetadata`, `Disconnect3PPartners` |
| Conta IG/FB vinculada | `SetIGDisplayContactInfoMutation`, `WAFBPageProfileImportGet`, `WhatsAppBusinessLinkedAccountsQuery` |
| Infraestrutura de QE/feature-flag (lado business) | `CheckQEBool`, `WaFetchQEBool`, `WaFetchQEString`, `WhatsAppGraphQLCheckQE` |

A lista completa dos 215 nomes é reproduzível a partir dos arquivos de asset dos dois apps citados acima; não reproduzida literalmente aqui (2.27.2.2: 230). Os **valores** de doc_id de `www`/`facebook-schema` (não apenas os nomes das ops) não foram comparados para a 2.26.45.x; na 2.27.2.2 foram: nenhuma op compartilhada difere em `doc_id` entre os apps (`found`). Quais das 15 ops adicionais exclusivas do Business são novas na 2.27.2.2 é `unknown` (a lista de assets da 2.26.45.7 não foi mantida).

### 5.4 Crescimento de ops exclusivas do Business e contagens por tema ao longo das versões — found

Ops `facebook-schema` exclusivas do Business por passagem: 188 (2.26.37.6), 197 (2.26.39.3), 215 (2.26.45.7), 223 (2.26.49.5, derivado), 230 (2.27.2.2). As contagens por tema abaixo são por palavra-chave do nome e se sobrepõem entre baldes; os baldes da 2.26.37.6 são exclusivos e somam 188, os valores da 2.26.39.3 são aproximados, e os grupos **não** foram recalculados na 2.27.2.2 (`unknown`).

| Tema | 2.26.37.6 | 2.26.39.3 (aprox.) |
|---|---|---|
| IA / agente (Maiba, coach, respostas por IA, repositório de conhecimento, simulação, imagem GenAI) | 29 | ~60 (contado de forma mais ampla: inclui imagem GenAI de monetização, `MetaAIBizAgentWA*`) |
| Catálogo / comércio (incl. lead-gen, fluxos de agendamento, perfis de cliente) | 29 | ~39 |
| Onboarding / autenticação (incl. coexistência na 39.3) | 17 | ~42 (coexistência / onboarding / autenticação) |
| Anúncios / CTWA | 16 | ~11 |
| Business Broadcast / marketing | 11 | ~24 |
| Coexistência (`Coex*`) | 11 | mesclado ao balde de onboarding/autenticação |
| Regras / fluxos / agendamento | 10 | ~16 |
| Cobrança / assinatura / elegibilidade / QE | 2 | ~16 |
| Outros | 63 | não dividido |

Os baldes foram desenhados de forma diferente entre as passagens, então só a direção é utilizável: o crescimento se concentra em ops de IA/agente, Broadcast Pro e CTWA.

**Variação de ops da 2.26.37.6 à 2.26.39.3 (`found`):** +10 novas ops exclusivas do Business: `BbProSendingRestrictionQuery`, `BusinessBroadcastProCampaignContent`, `BusinessBroadcastProCustomerBaseNameQuery`, `BusinessBroadcastProDataSharingConsentMutation`, `BusinessBroadcastProDataSharingQuery`, `BusinessBroadcastProSetupSubscriberPoolMutation`, `CoexAppsAndServicesUnifiedOnboarding`, `CTWAPreviousAdsRecommendationQuery`, `WABBProUpdateCampaignMutation`, `WAMarketingMessagesCustomAudienceDeleteMutation`; -1 removida: `BusinessBroadcastProPostCoexOnboardMutation`. O `www` exclusivo do consumer ganhou `WaAutofillDeleteContactData` (novo na 2.26.38.10). As 2 ops `www` exclusivas do Business (`BPAccessTokenAndSessionCookiesMutation`, `CatkitTypeaheadProxy`) são constantes desde a 2.26.37.6; as 2 ops de apelação de enforcement entraram até a 2.26.45.7.

**Ops `facebook-schema` exclusivas do consumer (histórico de nomes):** `AcDcCreateDigitalCommerceNonse` na 2.26.37.6 e 2.26.38.10, `AcDcCreateCanonicalDigitalCommerceNonce` na 2.26.45.10 (§5.3), `AcDcCreateDigitalCommerceNonse` de novo na 2.27.2.2; se é um renomeio ou duas ops distintas é `unknown`.

**Totais de ops persistidas na 2.27.2.2 (todos os schemas em `assets/*persist*ids.json`):** consumer 587, Business 793; exclusivas do Business 234 (230 `facebook-schema` + 4 `www`), exclusivas do consumer 28 (22 `www` + 6 `facebook-schema`). `found`.

**Adições de clusters na 2.27.2.2 (`found`, ops presentes apenas no catálogo `facebook-schema` do Business):**

| Cluster | Ops |
|---|---|
| Simulação Maiba ("Test your AI", §11.1) | `StartSimulation`, `SimulationState`, `FetchSimulationPrompts`, `SubmitSimulationFeedback`, `CoachSimulationMessage` (a nota do research archive as arquiva sob `www`; a verificação do catálogo 2.27.2.2 as coloca em `facebook-schema`) |
| Verificações Quick-Experiment e registro de exposição | `CheckQEBool`, `WaFetchQEBool`, `WaFetchQEString`, `WhatsAppGraphQLCheckQE`, `WhatsAppGraphQLLogQEExposure` (string `/isAllowedCheckAsync/EXPERIMENT QE status=`) |
| Braço A/B no servidor para o armazenamento em nuvem "Vault" do Business | `SmbVaultExperimentArm`: `SmbVaultExperimentFetcher` (`X/H1e`) armazena `in_test`, `fetched_at_ms`, `is_override` no arquivo SharedPreferences `smb_vault_experiment` (`X/GvE`); data class `SmbVaultExperimentCheck` (`X/G4n`); `is_override` sugere uma substituição de servidor/usuário de teste (`inferred`); nenhum braço até ser buscado (`unknown`) |
| Maiba / BizAi / conhecimento / simulação / lead-gen / agendamento | cerca de 46 ops por correspondência de nome (`FetchAIAbilities`, `UpdateResponseSettingsV2`, `GenWhatsAppRules`, `KnowledgeRepoFetch`, `Maiba*`); corresponde a 53 componentes de manifesto `maiba.smb.*` (§12) |
| Autenticação nativa do Instagram | `SetIGWALinkNativeAuthMutation` (§11.1) |

Os ids de classe nesta subseção (`X/H1e`, `X/GvE`, `X/G4n`) são apenas localizadores da 2.27.2.2.

---

## 6. Diff de permissões, componentes de manifesto, assets e flags de build — found

### 6.1 Permissões

Do inventário de manifesto de cada app:

| | Exclusivo Business | Exclusivo consumer |
|---|---|---|
| Permissão | `com.whatsapp.permission.MIGRATION_CONTENT_PROVIDER` | `android.permission.RECEIVE_SMS` (2.27.2.2: mais `READ_CALENDAR`, `WRITE_CALENDAR`, `com.android.alarm.permission.SET_ALARM`) |

Ambos os apps adicionalmente solicitam permissões próprias de auto-broadcast/mapas de pacote sob seus respectivos nomes de pacote (`com.whatsapp.w4b.*` vs `com.whatsapp.*`) — são equivalentes um do outro com o nome de pacote mascarado, não funcionalmente novos, e não contados acima.

(2.27.2.2: 94 entradas `uses-permission` no consumer, 91 no Business; `MIGRATION_CONTENT_PROVIDER` é solicitada pelo Business, enquanto o consumer a declara (`protectionLevel=signature`) e a usa como `readPermission` de seus providers de migração. As permissões de calendário/alarme exclusivas do consumer são novas em relação a esta tabela; seu uso é `unknown`.)

O Business não solicita recebimento de SMS. **Inferred**, não confirmado pelo código: consistente com contas Business se registrando mais frequentemente via um caminho Cloud/Business API em vez de depender de leitura automática de SMS no dispositivo para OTP — mas esse raciocínio não é verificado contra nenhum código de fluxo de registro nesta passagem.

Movimento de permissões ao longo da série (`found`):

| Par | Exclusivas do consumer | Exclusivas do Business |
|---|---|---|
| 2.26.37.6 | `RECEIVE_SMS` | `MIGRATION_CONTENT_PROVIDER` (migração consumer-para-Business) |
| 2.26.38.10 / 2.26.39.3 | `RECEIVE_SMS`, `com.amazon.device.messaging.permission.RECEIVE`, `PKG.permission.RECEIVE_ADM_MESSAGE` (push Amazon Device Messaging) | `MIGRATION_CONTENT_PROVIDER`, `android.permission.ACCESS_LOCAL_NETWORK` |
| 2.26.49.6 / 2.26.49.5 | `RECEIVE_SMS`, `READ_CALENDAR`, `WRITE_CALENDAR`, `SET_ALARM`; `ACCESS_LOCAL_NETWORK` agora em ambos; ADM sumiu | `MIGRATION_CONTENT_PROVIDER` |
| 2.27.2.2 | igual à 2.26.49.6 | igual à 2.26.49.6 |

### 6.2 Componentes de manifesto

| Par | Exclusivos do Business | Exclusivos do consumer |
|---|---|---|
| 2.26.38.10 / 2.26.39.3 | 276 (273 activities, 3 receivers): `maiba.smb.*` ~50, `adscreation.lwi.*` ~36, `businessprofile.*` ~24, `marketingmessage.*` ~12, `coexistence.ui.*` ~8, mais `ordermanagement`, `order.smb`, `lists.smb`, `subscriptionui.smb`, `smbmultideviceagents.view` | 109 (92 activities, 9 services, 6 providers, 2 receivers); ~78 das activities são `payments.*` (UPI da Índia etc.), provavelmente defasagem de build mais empacotamento de variante, causa `unknown` |
| 2.27.2.2 (1.123 consumer vs 1.305 Business no total) | 306: ads `lwi`, `maiba`, `marketingmessage*`, `coexistence`, `metaverified`, `businessprofile*`, `flexiblecheckout`, `waloginmbs`, `wamosub`, `smbmultideviceagents`, `reachouttimelock.smb`, `facebook.react.devsupport.DevSettingsActivity` | 124: `caravan`, `payments.indiaupi.*` do consumer, `pma.product`, `orbit*`, `pixel.besties`, Garmin/WearOS/ACDC, `metasaves`, `migration.export`, `subscriptionui.consumer`, `npci` |

- `<service>` exclusivo do Business: nenhum na 2.26.37.6 e 2.26.39.3; `PKG.accountlinking.ipc.service.SmbLinkingService` (exportado, action `com.whatsapp.w4b.wfl.OPERATION`) a partir da 2.26.49.5. Análogo no consumer: `WaAccountsCenterService` (`com.whatsapp.wfl.OPERATION`) mais o `QuickSendsContactsProvider` exportado (`com.whatsapp.qs.contacts`). Exclusivos do consumer na 2.27.2.2: 6 services (incl. `WaAccountsCenterService`, services Garmin/WearOS, `ACDCRegistrationService`, `CLRemoteServiceImpl`) e 9 providers (`OrbitSsoProvider`, `OrbitMessagesProvider`, `FamilyAppsCredentialsProvider`, `QuickSendsContactsProvider`, `StickerCommandProvider`, ...); providers exclusivos do Business: 0.
- `<receiver>` exclusivo do Business (6 na 2.27.2.2): receivers de alarme agendados de marketing/premium, `CreditExpiryReminderClockReceiver`, `BusinessBroadcastNotificationDismissedReceiver`, `BusinessPlatformSetupReminderBroadcastReceiver`, `ContentHubShareTargetReceiver`. Na 2.26.37.6/39.3 foram vistos apenas os receivers de alarme e um receiver de lembrete de configuração de coexistência.
- Outros componentes exportados exclusivos do Business (2.27.2.2): `coexistence.bizapplink.CoexBizAppLinkActivity`, `fbusers.smb.weblogin.WebLoginResultHandlerActivity`.
- Pontos de entrada do gerenciador de anúncios (apenas nomes, presentes no manifesto do Business na 2.26.37.6 e de novo na 2.27.2.2, 0 ocorrências no consumer): `adscreation.lwi.` `HubV2Activity`, `ManageAdsRootActivity`, `NativeAdEditHubActivity`, `BkAdPerformanceActivity`, `WaBillingHubActivity`, `AdAccountSettingsActivity`, `AudienceInterestSearchActivity`, `CtwaResolvePaymentIntermediateLoadingScreenActivity`; `bizalerts.ui.BizAlertsActivity`; activities `SmbDataSharingActivity`, `PerCustomerSmbDataSharingActivity` de `bizdatasharing`. Corpos das classes não verificados.
- Deep links: o `whatsapp-smb://` do Business tem 61 hosts, o `whatsapp-consumer://` do consumer 58; os 58 hosts compartilhados são os mesmos; exclusivos do Business: `customer-manager`, `r`, `sso`; o consumer não tem nenhum extra. Ambos os manifestos carregam entradas `override-abprops` e `whatsapp://bugbash` (§11.3). Exatamente uma entrada de dados `whatsapp-smb://biz-ai-hub`.
- Permissões Orbit `PKG.orbit.permission.{MESSAGES,SSO}` (2.26.37.6): na 2.27.2.2 o manifesto do consumer declara `OrbitMessagesProvider`, `OrbitSsoProvider` e um token `permission.SSO`; o token `MESSAGES` não foi encontrado (`unknown`). As permissões de wearable da Meta `com.facebook.wearable.companion.fbpermission.APP_LINKS` e `com.meta.wearable.acdc.service.fbpermission.ACDC_SERVICE` estão no manifesto do consumer.

Amazon Device Messaging (ADM): exclusivo do consumer na 2.26.38.10 (`assets/api_key.txt`, componentes de manifesto `infra.push.adm.AdmMessageReceiver`, `AdmJobMessageHandler`, `AdmLegacyMessageHandler`, as duas permissões ADM em 6.1; as 5 classes wrapper sob `com/whatsapp/infra/push/adm` estendem `ADMMessageHandlerBase` e foram compiladas em ambas as variantes, então o gate era asset + manifesto + permissão, não presença de classe). Na 2.26.49.6 e 2.27.2.2 ausente dos dois manifestos, `api_key.txt` ausente em ambos (a única ocorrência de "amazon" é uma entrada `<queries>` `in.amazon.mShop.android.shopping`, em ambos).

### 6.3 Assets

| Lado | 2.26.37.6 / 2.26.38.10 | 2.27.2.2 |
|---|---|---|
| Exclusivos do Business | `WhatsAppSMBAndroidBundle.js.hbc`, `rctnavigation.json`, `mediatemplate`, `vec_anim_SMBProfile_{BusinessProfile,Hours,Location,Sign}.data` | inalterado; `mediatemplate/` contém 14 arquivos (`template_list.json` mais SVGs) |
| Exclusivos do consumer | `app_modules(.json)`, `cl-{app,messages_en_us,util}.properties`, `validation.properties`, `version.properties`, `npci`, `i18n_de`, `api_key.txt` (apenas 38.10) | `app_modules/contents` existe em ambos; exclusivo do consumer é o conjunto `i18n_*.json` (incl. `i18n_de.json`) mais configs `npu_sr_qnn*` (v68 a v81); `cl18/` (cl-app, cl-messages_en_us, cl-util, validation, version properties, `cl18/npci/npci_otp_rules.json`), `cl-*.properties` de nível superior, `validation.properties`, `version.properties`, `npci/npci_otp_rules.json`, `compressed/strings/strings_{am,ha,om}.spo` |

APKs divididos (split) na 2.27.2.2 (`base.apk` sozinho: consumer 175.199.550 B, Business 194.612.605 B; split arm64 17 MB / 16 MB, xxhdpi 2,6 / 2,9 MB, `i18n_de` do consumer 0,4 MB). Os tamanhos da 2.26.37.6 (~148 MB / ~167 MB) eram presumivelmente tamanhos de instalação completa e não são comparáveis (`unknown`).

### 6.4 Flags no nível de build (2.27.2.2, ambas as builds) — found

- `android:debuggable="false"`, `allowBackup="true"`, sem `testOnly`, sem classe `BuildConfig` em nenhuma das árvores; os gates de tipo de build são compilados fora ou verificados em runtime (p. ex. `MOCK Insights data requires a Debug build`, `Release app; not trying debug servers`, §11).
- `networkSecurityConfig` com bytes idênticos em ambos: `base-config cleartextTrafficPermitted="true"` com âncoras de confiança do sistema mais `certificates src="user" overridePins="true"` (`overridePins="true"` re-verificado nas duas árvores); `facebook.com`, `instagram.com`, `jiomart.com`, `hatch-api.meta.ai` com clear-text desligado; `whatsapp.com`, `whatsapp.net`, `wa.me`, `wl.co` com clear-text desligado com um pin-set SHA-256. Se `overridePins` em âncoras de usuário enfraquece os domínios fixados (pinned): `inferred` a partir do XML, não testado.
- `<queries>` lista `com.google.android.apps.play.billingtestcompanion.BillingOverrideService.BIND` em ambos (Play Billing test companion); nenhum caminho de código que habilite billing override em release foi encontrado (`unknown`).

---

## 7. Nota Baileys / velowa

Quase nada da superfície deste relatório é alcançável a partir de um cliente WhatsApp Web comum (velowa ou qualquer implementação do protocolo Noise/multi-dispositivo):

- Os catálogos `mex`/`wamo` são **idênticos** aos do consumer (2.27.2.2: ainda idênticos) — nada específico do Business para adicionar aí; qualquer cliente WA Web já tem os mesmos doc_ids.
- As 215 (2.27.2.2: 230) ops `facebook-schema` (§5.3) são a superfície GraphQL realmente específica do Business, mas são fluxos conduzidos pela **UI do app** Business (edição de catálogo, criação de anúncios, coaching/MAIBA, onboarding de coexistência, autenticação de agente) com gate pelo próprio estado de conta do app Business e, em vários clusters, inteiramente pelo lado do servidor da WhatsApp Business API/Cloud API (coexistência, cobrança, contas de anúncio). Um cliente WA Web falando o protocolo multi-dispositivo comum não tem caminho para a maioria disso — não são de forma alguma recursos de protocolo de wire, são chamadas REST/GraphQL que a própria UI do app Business faz contra o backend da plataforma business da Meta.
- A superfície React Native de criação de anúncios / cobrança (§3, §3.1) é apenas UI do app Android (telas JS embutidas renderizadas por `libreactnative.so`); nada nela trafega no protocolo de wire do chat.
- A única área com qualquer relevância para o protocolo multi-dispositivo é a coexistência (`coexistence`/`connectedaccounts`/`linkedaccounts`), cuja representação de dispositivo/sessão é coberta pela documentação já existente em `WA_MANAGED_ACCOUNT.md` §9.3 e `WA_LINKED_DEVICE_PAIRING.md` (tipo de conta `HOSTED`, device id 99, `platformType` 23/25-27) — essa parte já é tão longe quanto uma visão apenas do lado cliente pode ir.

Resumo: este relatório é útil para entender o que o APK Business *contém*, não como fonte de nova superfície de protocolo de wire para a velowa.

---

## 8. O que este relatório NÃO verificou

| Lacuna | Motivo | Acompanhamento necessário |
|---|---|---|
| Diff de schema proto/wire entre os dois apps | **2.27.2.2: parcialmente fechada, ver §8.1.** 2.26.45.x: `unknown`, não inferred-same. O estágio proto do pipeline de reconstrução não rodou para nenhuma das duas builds (`protoc_ok=False` em ambos os lados); a extração proto mais profunda usada em outro lugar nesta passagem de atualização de versão (1089 mensagens, `protoc` exit 0) rodou apenas contra o decompile jadx pré-existente do consumer — não existe decompile equivalente para `com.whatsapp.w4b` neste workspace. Produzir um exigiria uma execução jadx de APK completo, proibida pela regra rígida de segurança desta sessão (travou a máquina de análise anteriormente). Ausência de evidência não é evidência de ausência. | Uma extração jadx de classe única ou DEX único delimitada apenas às classes de mensagem/proto (não um decompile de APK completo) |
| Qual(is) recurso(s) renderiza(m) através da pilha React Native exclusiva do Business | Apenas correlação de nome de pacote/biblioteca (`adscreation/lwi/react/*` é a correspondência de nomenclatura mais forte, mas não confirmada). 2.27.2.2: a tabela de 19 rotas é toda de cobrança (§3.1); conteúdo não roteado do bundle ainda desconhecido | Decompile delimitado das classes `com/whatsapp/adscreation/lwi/react/*` |
| Cluster de pacotes exclusivos do consumer (282 caminhos) | 2.27.2.2: 14 raízes listadas em §2.3. 2.26.45.x: não agrupado tematicamente nesta passagem — prioridade menor dado o enquadramento da tarefa na superfície exclusiva do Business | Uma passagem dedicada sobre o diff de 282 caminhos |
| **Valores** de doc_id de `www`/`facebook-schema` | 2.26.45.x: apenas **nomes** de op foram comparados. 2.27.2.2: feito, nenhuma op compartilhada difere (§5) | nenhum para a 2.27.2.2 |
| Lista de bibliotecas nativas do Business para a 2.27.2.2 | `libs.so` superpack não extraído para a build Business (§4) | Extração via device-oracle/Frida do `libs.so` do Business |
| Lista completa de 215 ops/variáveis/formatos de resposta de `facebook-schema` | O agrupamento é apenas por palavra-chave do nome; nenhuma recuperação de ponto de chamada ou campo de resposta foi tentada | Rastreamento de ponto de chamada direcionado por cluster, como feito para as ops MEX de outros relatórios |
| Contagens `facebook-schema` por tema e quais ops exclusivas do Business são novas desde a 2.26.49.5 | 2.27.2.2: contagens não recalculadas (§5.4); listas de assets da 2.26.45.7 / 2.26.49.5 não mantidas | Re-agrupar o asset da 2.27.2.2; manter o catálogo de cada build no research archive |
| Strings nativas do Business e payloads do superpack | As libs nativas do Business estão dentro de `libs.so` (superpack) e não foram extraídas; apenas `Libs/` do consumer (§4.1) | Extração via device-oracle/Frida |
| Conteúdo do bundle Hermes (`WhatsAppSMBAndroidBundle.js.hbc`) | apenas folheado com `strings` (nomes de módulos de UI RN/Relay/Billing/Comet); bytecode não desmontado; nenhum toggle `__DEV__` além do do framework foi avaliado | Desmontagem Hermes |
| Handler da rota `override-abprops` (`0x9a`), binding de DI de `menuitem_debug_new` e `Email Debug logs` | não rastreados (§11.3, §11.1) | Rastrear o handler da rota e o grafo de DI |
| Nomes de AB-prop para 115 códigos exclusivos do Business e 90 do consumer; props inteiras/string/JSON | ausentes do catálogo legado 2.26.35.8; apenas o leitor booleano foi enumerado; wrappers em torno do leitor não varridos (contagens de uso são um limite inferior) (§12) | Re-derivar nomes a partir do catálogo da 2.27.2.2 |
| Paridade de codificação de node/stanza e esquema de ID na 2.27.2.2 | apenas a paridade de `doc_id` foi re-verificada (§10) | Comparar o dicionário de tokens binary-node e os handlers `w:biz_utils` |
| Qualquer valor padrão ou do lado do servidor de um recurso com gate | apenas estático; nenhuma execução em dispositivo ou servidor | Teste em runtime (nenhum feito) |

### 8.1 Diff proto, consumer vs Business 2.27.2.2 — estrutura found, significado inferred (2.27.2.2)

- Extração do research archive (`Tools/proto-extractor/research/2.27.2.2*`): consumer 1.102 mensagens / 256 enums, Business 971 mensagens / 256 enums, ambos `protoc` OK. `found`.
- Correspondência de assinatura independente de nome (`diff_versions.py`: número do campo, tipo, label), executada consumer → Business sobre 969 classes do Business com campos (1.099 do consumer): **944 idênticas**, 14 alteradas (similaridade >= 0,6), 11 sem correspondência; 70 classes do consumer não têm par no Business. Direção inversa: 1.016 idênticas, 28 alteradas, 55 classes do consumer sem correspondência, 13 classes do Business sem correspondência no consumer.
- As 14 linhas alteradas são em sua maioria campos `configOverrides`/tipo-mapa re-normalizados pelo extrator (a NOTE do research archive diz para verificar essas linhas antes de chamá-las de mudanças de wire) mais `F12` (`loggingContext`, `providerContext`). As 11 classes do Business sem correspondência não carregam campos com nome Business (envelopes de requisição/resposta de agente de IA com `configOverrides`, lista de revogação `UiM`, id de usuário de música `F0K`, cartões de tarefa `P1w`/`P20`, e alguns mapas de 1-2 campos). Os ids de classe são apenas localizadores da 2.27.2.2.
- Wrapper `Message` (a mensagem contêiner de nível superior), contagem de campos: 110 em ambas as variantes na 2.26.37.6 (proto do Business extraído do seu próprio decompile), 119 em ambas na 2.26.49.6 / 2.26.49.5 e na 2.27.2.2 (número máximo de campo 142; listas de números e nomes de campo idênticas entre as variantes; ids de classe do wrapper `NEH`/`FHH` na 2.26.49, `C0260DAz` consumer / `C0175CTq` Business na 2.27.2.2). Totais na 2.27.2.2: consumer 1.102 mensagens + 256 enums, Business 971 + 256. Nenhum tipo de mensagem de wire exclusivo do Business no nível de `Message` em nenhum par (`found`).
- Leitura: o schema de wire do Business é um quase-subconjunto do schema do consumer; nenhuma mensagem proto exclusiva do Business foi identificada. Isso é **inferred** a partir de correspondência estrutural (uma assinatura genérica de poucos campos pode coincidir por acaso); não é um diff semântico campo a campo e nada foi executado ao vivo.

---

## 9. Distinções importantes

| A | B |
|---|---|
| **App** WhatsApp Business (`com.whatsapp.w4b`) — um APK distinto com seu próprio conjunto de pacotes, este relatório | WhatsApp Business **API / Cloud API** — hospedagem/retransmissão do lado do servidor das mensagens do número de uma empresa; nenhum APK de cliente dedicado, sinalizado em qualquer cliente via campos de certificado de nome verificado (`WA_MANAGED_ACCOUNT.md` §9) |
| Pacotes `coexistence`/`connectedaccounts`/`linkedaccounts` do app Business — a própria UI do app para fazer a ponte com um provedor de Cloud API | Banners de coexistência `business_state_id` vistos pelo cliente de um **parceiro** (consumer ou Business) quando um número business roda tanto o app quanto a API ao mesmo tempo (`WA_MANAGED_ACCOUNT.md` §9.2) |
| Managed Account (`ManagedAccount*`, PAA/PMA/PMTA) — a própria conta **consumer** de um menor sob supervisão parental | App Business — a conta de uma empresa, conceito totalmente não relacionado, sem sobreposição de código/schema |
| Catálogos doc_id `mex`/`wamo` — conjuntos de nomes de op byte-idênticos em ambos os apps | Catálogo doc_id `facebook-schema` — 215 ops existem apenas no Business; é aqui que a superfície GraphQL específica do Business realmente vive |
| **Visualização** de catálogo/perfil/etiqueta — raízes de pacote compartilhadas, presentes também no consumer (então um usuário consumer pode navegar o catálogo de uma empresa) | **Edição** de catálogo/perfil/etiqueta — raízes de pacote exclusivas do Business (o lado de escrita que apenas a própria empresa pode alcançar) |

---

## 10. Paridade no nível de wire entre versões — found

Na camada XMPP binária as variantes são quase idênticas em todo par; a divergência está na camada GraphQL/`doc_id` e no código do app (§5), não na superfície de stanza.

| Aspecto | Descoberta | Versão |
|---|---|---|
| Namespace exclusivo do Business | exatamente um: `w:biz_utils`; nenhum namespace exclusivo do consumer | 2.26.37.6, 2.26.38.10 / 2.26.39.3, 2.26.49.6 / 2.26.49.5, 2.27.2.2 |
| Contagem de literais de namespace (varredura `const-string` do smali, limite inferior) | consumer 30 / Business 31 (2.26.37.6, 2.26.39.3); consumer 29 / Business 30 (2.26.49.6, 2.27.2.2: `w:biz:p2b_report` não é mais um literal em nenhum dos apps) | por par |
| Classe portadora de `w:biz_utils` | `X/GMN` (2.26.37.6), `X/PCY` (2.27.2.2, `smali_classes13`); os ids de classe rotacionam | por par |
| Atributos de `w:biz_utils` | 2.26.37.6: `accept_pay`, `amount`, `auth_token`, `cpf` / `cpf_value` (id fiscal do Brasil), `credential_id`, `email`, `device_locale`, `fetch`, `action_id`. 2.27.2.2: `accept_pay`, `credential_id`, `device_locale`, `payment_config_id`, `success_url` e ações `w:pay` `br-get-merchant-config`, `br-get-p2m-checkout-session`, `remove-custom-payment-method`, `recover-account`; `cpf`/`cpf_value`/`auth_token`/`email`/`amount` não re-pesquisados com grep lá (`unknown`) | por par |
| Finalidade de `w:biz_utils` | IQ utilitário de pagamento/onboarding do Business; `inferred` a partir dos nomes de atributo, não verificado em runtime | todas |
| Namespaces IQ business compartilhados | `w:biz`, `w:biz:catalog`, `w:biz:directory`, `w:biz:msg_feedback` (e `w:biz:p2b_report` até a 2.26.39.3): o consumer os embarca para interagir com contas business; o Business não ganha nenhum protocolo de stanza privado de catálogo/pedido, os fluxos de catálogo/pedido rodam sobre estes mais GraphQL | 2.26.37.6, 2.26.39.3; `directory`/`msg_feedback` re-confirmados na 2.27.2.2 |
| Contêiner `Message` | 110 campos em ambos (2.26.37.6), 119 em ambos (2.26.49.x, 2.27.2.2); tipos de comércio (`orderMessage`, `productMessage`, `interactiveMessage`, `buttonsMessage`, `listMessage`, `templateMessage`, `paymentInviteMessage`) já existem no proto do consumer | ver §8.1 |
| Enquadramento binary-node, dicionário de tokens | código compartilhado e nativos compartilhados empacotados no superpack, então nenhuma divergência na camada de node foi observada; não re-verificado na 2.27.2.2 (`unknown`) | 2.26.37.6, 2.26.38.10 / 2.26.39.3 |
| IDs | `mex`/`wamo`/`_client-persist` byte-idênticos (§1.1); ops `www`/`facebook-schema` compartilhadas têm 0 diferenças de `doc_id` na 2.27.2.2; esquema de id de stanza/JID: nenhuma diferença vista na 2.26.37.6 | por par |

Conjunto `xmlns` do consumer na 2.26.37.6 (30): `fb:graphql`, `fb:multiway`, `fb:thrift_iq`, `fb:update`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:account`, `urn:xmpp:whatsapp:dirty`, `urn:xmpp:whatsapp:push`, `w:account_defence`, `w:auth:backup:token`, `w:auth:key`, `w:b`, `w:biz`, `w:biz:catalog`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report`, `w:comms`, `w:comms:chat`, `w:g2`, `w:gp2`, `w:interop`, `w:m`, `w:mex`, `w:p`, `w:pay`, `w:profile:picture`, `w:qr`, `w:stats`, `w:sync:app:state`. `fb:graphql`, `fb:multiway`, `fb:update`, `urn:xmpp:whatsapp:dirty`, `w:account_defence`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report` não estavam listados no tópico de namespaces mais antigo `2.26.20.8` do research archive; se são novos ou apenas não listados antes é `unknown`.

---

## 11. Superfícies de desenvolvedor, debug, mock e beta — found (2.27.2.2)

Diff estático de smali/res/manifesto/assets das duas builds 2.27.2.2 (consumer 310.408 vs Business 321.946 valores `const-string` únicos, comparados e filtrados por `debug|internal|dogfood|mock|demo|beta|sandbox|staging|fake|override|simulat|force_|experiment|bypass|killswitch`; diff de ids de `res/values/strings.xml` e `public.xml`). Tudo `found` salvo quando marcado; nada foi executado em dispositivo ou servidor, então todo "padrão" é o padrão do código, não um valor observado. Os ids de classe (`X/...`) são localizadores da 2.27.2.2; os ids `X/` do Business e do consumer não têm relação entre si.

### 11.1 Superfícies exclusivas do Business

| Superfície | Evidência (2.27.2.2) | Padrão / alcançabilidade |
|---|---|---|
| `DevSettingsActivity` do React Native ("Debug Settings") | manifesto `com.facebook.react.devsupport.DevSettingsActivity`, `exported="false"`, sem intent filter, sem nenhuma referência exceto o manifesto; `PreferenceActivity` com `js_dev_mode_debug` (padrão true), `js_minify_debug` (false), `animations_debug` (false), `debug_http_host`; gerenciador de dev-support do RN substituído por stub (`ReactHostImpl` `X/YpI` apenas registra `DevSupportManager.onNewReactContextCreated()`); efeito das prefs `inferred` | inalcançável; código morto |
| Módulo sandbox do RN `RelayAPIConfigModule` | `com/facebook/catalyst/modules/fbauth/`; `getSandbox(Callback)` / `setSandbox(String)` chamáveis por JS, armazena `sandbox_subdomain` (regex `[A-Za-z0-9]+([._-][A-Za-z0-9]+)*`, máx. 253 caracteres), padrões do construtor `facebook.com` / `graph`; finalidade (apontar a Graph API para um host sandbox de desenvolvimento da Meta) `inferred`; se a camada de rede o lê: `unknown` | desligado (vazio); ativação por chamada JS ou edição de pref |
| Hooks de debug do framework RN | prop `webviewDebuggingEnabled` do `ReactWebViewManager`, `FORCE_RTL_FOR_TESTING` do `I18nUtil`, `unstable_devToolsRequestId`, `ReactNative__DevToolsSettings`, string `okhttp3.mockwebserver.MockWebServer` | inerte, não ligado à UI |
| Dados mock de Insights | `com.whatsapp.businesstools.insights.v2` (`InsightsOverviewActivity`, `InsightsDetailActivity`, `exported="false"`); enum `X/N2J` `LIVE`/`MOCK`; extras de intent `initial_data_mode` (null = LIVE), `metric_ids`; MOCK termina em `IllegalArgumentException("MOCK Insights data requires a Debug build")` (`DefaultInsightsMetricsProvider.A00`, `X/OGM`, `X/Mkj`); strings do seletor de fonte de dados `Choose data source` / `Live data` / `Mock data` em `X/OSk`, exibidas quando `InsightsOverviewActivity.A09` é false (`A09` vem de `X/NRi.A00()`); condição que exibe o seletor em release: `unknown`; ids `insight_in_development`, `mock_locations_button`, `action_add_mock_data`, `new_test_button` exclusivos do Business | LIVE; MOCK inutilizável em release |
| Cenários mock "Organize your day" do Business Home | `X/Nzq` cartões hardcoded `mock_organize_day_{no_chats_ad,no_chats_broadcast,chats_down_ad,chats_down_broadcast,no_status_post,no_status_link,waiting_up_ai,waiting_up_quick_replies}` com deep links (`whatsapp-smb://advertise`, `business-broadcast?destination=create`, `status?gallery=1`, `biz-linked-accounts`, `biz-agents-onboarding`, `biztab/quick-replies`); `X/NB6` surface `MOCK_WHATSAPP_FOR_SMBA_BUSINESS_HOME_ORGANIZE_DAY_QP`; `X/5Uj` adiciona uma variável `mock_scenario` à requisição GraphQL (log `section filters recognized, mock scenario requested: `); setter `unknown` (sem chamador de UI) | desligado; o caminho QP real é usado |
| Maiba "Test your AI" / modo demo | `maiba.smb.demomode.ui.MaibaDemoModeActivity` (+ fragments `CustomPrompt`, `Feedback`, `SimulationStatePollingManager`); enum de entrada `TEST_YOUR_AI` (`X/4Vy`); ids `test_ai_button`, `test_ai_entrypoint_viewstub`, `demo_mode_composer_banner*`; ops de suporte `StartSimulation`, `SimulationState`, `FetchSimulationPrompts`, `SubmitSimulationFeedback`, `CoachSimulationMessage` (§5.4); fixtures locais `maiba_simulation_id_mock_consumer_` / `maiba_simulation_id_mock_ai_` com chat de exemplo hardcoded | gate no servidor; gate AB/QE não resolvido; props de nome legado relacionadas `BIZ_AI_COACHING_ENTRYPOINT_IMPROVEMENTS` (24466), `BIZ_AI_HOME_SETTINGS_SEARCH` (14854), padrão false |
| Rotas mock de deep link do Maiba | enum de rotas `X/4UO` para `whatsapp-smb://biz-ai-hub...` (handlers `X/5H*`): `/appointments/mock`, `/appointments/mock-disconnected`, `/appointments/mock-empty`, `/demo-mode-conversation` ao lado das rotas de produção (`/ai-checklist`, `/review-knowledge`, `/knowledge-center`, `/ai-replies`, `/chat-history`, `/finish-setup`, `/ads-upsell`, `/lead-gen-collect-info`, `/select-catalog`, `/review-chats`, `/ai-handoffs`, `/oauth/biz_ai_redirect`, `/appointments`, `/customer-appointments`, `/retry-onboarding`, `/gdrive-connect`, `/connections`, `/setup-payment`, `/verbatim-review`); `MaibaReviewChatsActivity` lê a query de URI `mock_scenario`, `section_ids` | uma entrada `biz-ai-hub` navegável; se o release respeita as rotas mock: `unknown` (handler não rastreado) |
| Fluxo demo do Google Business Profile | strings `Demo flow - production will use Google OAuth to verify business ownership`, `Mock multiple locations`, `Google Place ID`, `Enter a Google Place ID to link your business profile`; tela Compose `X/OIq` (`google_place_id_field`, `mock_locations_button`); activities `ConnectGoogleAccountActivity`, `GoogleAccountSettingsActivity`, `GoogleEligibilityApiOptOutActivity`; a leitura como fluxo substituto inacabado é `inferred`; prop nomeada mais próxima `WA_GOOGLE_ELIGIBILITY_API_OPT_OUT_ENABLED` (padrão false) | gate `unknown` |
| Menu oculto "Debug IG Native Auth" | `action_debug_ig_native_auth` (`0x7f0b0306`, `visible="false"`) no menu de `ConnectedAccountsActivity`; nenhum smali referencia o id; autenticação nativa do Instagram `connectedaccounts.ig.nativeauth.*`, `IgNativeAuthLauncherImpl`; `SMBA_IG_LINKING_NATIVE_AUTH_ENABLED` (26751 = `0x687f`, padrão false) lido em `IgNativeAuthViewModel$loadAccounts$1` e `IgNativeAuthLauncherImpl` (verificado); `SetIGWALinkNativeAuthMutation`, extra `force_linked_account_refresh` | item de menu morto |
| Menu "Email Debug logs" | `X/8D7` adiciona o item de menu id 3 quando um campo Guava `Optional` (`A0B`) está presente; string ausente do consumer; presença via DI desconhecida (assumida ausente) | `unknown` |
| SharedPreferences de debug (apenas leituras, nenhum escritor encontrado) | `debug_skip_first_send_delay` (carrossel "For you" do Broadcast, `X/A61`, `X/A5j`); `pref_should_show_quality_survey`, `pref_is_debug_quality_survey` (padrão true; a pesquisa de qualidade CTWA `CtwaQualitySurveyViewModel$loadQualitySurvey$1` monta uma pesquisa placeholder `[Debug]`; AB `CTWA_CONVERSATION_QUALITY_SURVEY_ENABLED` padrão false); `ae_precheck_debug_override_ineligible` (`AeEligibilityPrecheckManagerImpl`, força a pré-verificação de detected-outcomes como inelegível); `maiba_suggestions_education_banner_{cooldown_override_ms,impressions_per_cycle_override,max_cycles_override}` (`X/5UV`); `smb_qp_emergency_force_fetch_last_handled_nonce` (`X/O4C`, dirigido pelo servidor: `inferred`) | configurável apenas por build de debug, edição root/arquivo ou prefs enviadas pelo servidor |
| Rotas BUAT de cobrança | `assets/rctnavigation.json`: `BillingHubBUATRoute`, `BillingWizardBUATRoute` parecem rotas de teste; ler "BUAT" como "business user acceptance test" é `inferred` (§3.1) | no conjunto RN roteado |
| Pontos de entrada exportados exclusivos do Business | `SmbLinkingService` (action `com.whatsapp.w4b.wfl.OPERATION`), `CoexBizAppLinkActivity`, `WebLoginResultHandlerActivity` (§6.2) | exportados |

### 11.2 Superfícies exclusivas do consumer

| Superfície | Evidência (2.27.2.2) | Padrão |
|---|---|---|
| Store de debug de backup/sync Labyrinth | pacote `com.whatsapp.labyrinth` (`LabyrinthJniBridge`, `LabyrinthSyncJob`, `CompanionTestMessage`, `Backup`, `Epoch`, `Device`); ops `WaCreateLabyrinthBackupMutation`, `WaDeleteLabyrinthAccountMutation`, `WaDeleteLabyrinthThreadsMutation`, `WaRotateLabyrinthEpochMutation`, `WaUploadLabyrinthMessagesMutation`, `WaGetServerEncryptionKey`; arquivo SharedPreferences `labyrinth_debug` (`X/R0l`), apenas nomes de chave registrados: `backup_id`, `device_id`, `epoch_id`, `orf_client_state`, `mailbox_root_*`, `epoch_*`, `recovery_code`, `global_sync_backup_id`, `created_backup_state`, `enabled_feature`, `debug_toasts_enabled`; enum `enabled_feature` `X/Pvj` = `INTERNAL_INDEXING`, `SIDECHAT`, `COMPANION_TEST_BACKUP`; `QZy` registra `LabyrinthSidechatConfig/isUploadEligible result=false reason=privateProcessingDisabled/uploadDisabled`; `debug_toasts_enabled` faz `LabyrinthSyncJob` exibir toasts | tudo desligado; nenhum escritor de UI encontrado |
| Caravan (eSIM / planos) | `CaravanActivity`, `CaravanEntryActivity` (`exported="false"`), receiver `caravan.esim.EsimDownloadReceiver` (actions `...DOWNLOAD_RESULT`, `...SWITCH_RESULT`), host de deep link `caravan` sob `whatsapp://`, 11 ops `Caravan*` | gate `unknown` (parece ter gate de servidor/AB) |
| Wearable Hera / ARCI (óculos inteligentes) | props de nome legado: `ARCI_DEBUG_VIEW_ENABLED` (9245, `HeraPluginImpl`), `ARCI_TCP_SERVER_ENABLED` (9241, código em `X/F6u`, vínculo `inferred`), `ENABLE_ARCI_LOGGING` (12267, true), `ARCI_RELAY_ALWAYS_ON_ENABLED` (18855, true), `WA_ON_GARMIN` (17317), `CRSC_ENABLED_WEAROS` (13282), `SATELLITE_NETWORK_ENABLED` (18095), `HN_ENABLE_WA_GROUP_VIDEO_CALL` (22283), `DISABLE_META_AI_FOR_GARMIN` (true); strings `MockRawAudioSink`, `MockRawAudioSource`, `[codec-bypass]` (`HeraEncodeBypass`), `Simulating BLE, sleeping `, `Simulator connected`, `Waiting for simulator connection.` (`X/RQS`), `Simulated IMU sample ready`; `SocketClientTransport` faz bind em `com.facebook.stella`, recorre a `com.facebook.stella_debug` apenas quando o app é assinado de debug (`Release app; not trying debug servers`) | a assinatura de release nunca tenta o servidor de debug |
| Ferramentas de teste de UPI da Índia / pagamentos | `psp_test_tool_enabled` (`X/JMY`), menu `menuitem_psp_test_tool`, `menuitem_debug_fetch_bill_details`; `PAYMENTS_INDIA_BILL_PAY_UAT_ENV_ENABLED` (17034, padrão false, `X/K0L`, `X/Jyo`); `PAYMENT_SKIP_DEVICE_BINDING_PRECHECKS` (1774, padrão **true**, `IndiaUpiSimVerificationActivity`); string `IndiaUpiMpinDebugActivity` (ambas as builds); `FBPAY_DEBUG_PIN` é apenas um valor de enum do servidor; o Business tem seus próprios `payments.indiaupi.smb.*`, `brazilpay.smb.*`, `PAYMENTS_BR_*`, nenhuma prop UAT encontrada | UAT desligado |
| Hooks de teste em código de produto | `PmaGraduationNuxActivity` extra `extra_debug_skip_server_call` (padrão false, `exported="false"`); `ContextualAgeCollectionRepository$verifyParentalControlsDob$2$2` monta uma requisição com o literal `nbac_mock_appeal_token` (efeito não verificado); `USE_TEST_AGE_SIGNAL` compartilhado | desligado |
| Componentes de estado padrão desconhecido | Orbit (`OrbitMessagesProvider`, `OrbitSsoProvider`, `companiondevice.orbit`), Pixel Besties (`pixel.besties.*`, actions `...ACTION_CHAT/INVITE`), `MetaSavesPreviewActivity`, exportação de migração iOS (`migration.export.*`, action `com.whatsapp.intent.action.migrate.ios.START`), gifting da Índia (`payments.indiaupi.gifting.*`), `UnlinkedYouthAfsSubscriptionCancellationActivity`, `WearOsCtaActionReceiver`, binding Garmin ConnectIQ | `unknown` |

### 11.3 Mecanismos presentes em ambas as builds

| Mecanismo | Evidência | Nota |
|---|---|---|
| Activities de ferramentas de debug referenciadas por nome mas **não embarcadas** | strings `com.whatsapp.debug.core.library.DebugToolsActivity`, `...debug.core.tools.wamo.WamoAfsDogfoodingHubActivity`, `...debug.wamo.WamoStatusDebugActivity`, `...payments.indiaupi.debug.ui.IndiaUpiPspTestToolActivity`, `...calling.debug.bcall.BCallSubscriberActivity`; nenhuma classe smali, nenhuma entrada de manifesto | existem apenas em builds internas; `HomeActivity` e fragments de IA (`X/4yO`, `X/55o`) tratam o id de menu `menuitem_debug_new` (`0x7f0b2add` consumer / `0x7f0b3400` Business) com `Intent.setClassName(..., DebugToolsActivity)`; o item de menu é adicionado em código, qual tipo de build o adiciona é `unknown` |
| Registro de strings das ferramentas de debug | `X/Wu5` (consumer) / `X/WG8` (Business) mapeiam chaves `DEBUG_TOOLS_*`: About, Accessibility, Contacts, Conversation logging, Cron, Data Generator, Database Subsystem, Desktop Cross Sell, Gestures Education, Group Appeal, Logs, Privacy Disclosure, Privacy Tip, Reactions, Stickers, Threads logging, User Notice Framework, User Session, config save/copy/reset/overridden; aviso "Make sure to disable flows_ssl_pinning_enabled abprop, if you are pointing to OD" (servidor on-demand) | UI das ferramentas ausente |
| `OsmosisImporterActivity` | extra int `com.whatsapp.migration.extra.OSMOSIS_DEBUG_INITIAL_SCREEN` (padrão 3) | tela inicial do importador de migração de chat |
| `BackupDebugActivity` | `com.whatsapp.backup.debugscreen`, rótulo "Backup debug", `exported="false"`, views `backup_debug_abprops_*`, `backup_debug_estimate_*`, `backup_debug_storage_banner_*`; referenciada apenas por referências de função Kotlin `X/K1u` / `X/Gxf` | |
| Diagnósticos de dogfooder | `DogfooderDiagnosticsActivity`, `DogfooderDiagnosticsDetailReportActivity` (prefs `dogfooder_diagnostics_preferences`, eventos `dogfooder_diagnostics_events`, tag `[DogfooderDiagnostics]`); iniciada a partir de código; `ANDROID_DOGFOODER_DIAGNOSTICS_ENABLED` (7814, padrão false), uso direto pelo leitor não encontrado, então o gate é `inferred` | |
| Managed-account e outras telas de debug | `ManagedAccountDebugConnectionActivity`, `ManagedAccountDebugPinAuthActivity` (sem intent filter); `DebugAccountInfoBottomSheetFragment`, `DebugBotProfileBottomSheetFragment`, `WDSListItemDebugPanel` (`ENABLE_WDS_LIST_ITEM_DEBUG_CONTROL_PANEL` 7852, padrão false) | |
| Incognito do Meta AI / debug TEE | prefs `pref_tee_debug_config_overrides`, `pref_tee_debug_config_overrides_enable`, `pref_tee_incognito_use_case_override`, `tee_debug_request_overrides`; linha Compose "Incognito use case" (`Default (gtm1/ABProp)` ou customizado; `X/5O0` consumer, `X/5UJ` Business); `metaai.incognito.internal.IncognitoChatSettingsActivity` | |
| Gravação de debug de VoIP | `JNIUtils.getDebugVoipRecord{Decoder,Encoder,PreprocessedCapture,RawCapture,RawRender}Video()` com `return false` hard-coded após tocar `waDebugBuildSharedPreferences` | stub de release, compile-gated |
| Prefs / args de debug | `debug_force_smb_intro` (`ListsEducationalBottomSheetFragment`), `debug_shared_device_prototype` (`LinkedDevicesActivity`), `debug_afi_bypass_server_eligibility` (`WamoStatusPlaybackFragment`), `debug_simulate_new_years_day`, `debug_key_validity_ms`, `debug_chat_host`, `debugGraduationScreenShownInRelease`, `pending_invite_reminder_debug_prefs`, `subscription_debug_pref_file`, `args_is_debug_flow`, `extra_unknown_age_debug_*`, `debug.wa.osmosis_override`, `debug.wa.parallel_export_override` | |
| UI do programa beta | strings "Join the beta program", "Early access to features", "Leave the beta program?"; ids `beta_optout_button`, `beta_optout_text`, `beta_text` (consumer `X/IWu`, `X/Mvi`; Business `X/FKY`, `X/89A`); extras exclusivos do Business: texto de lista de espera "the beta is full right now ... allow more businesses" e tópico de suporte "Question about WhatsApp Business (Beta) for Android" | |
| Nudge de dogfood e props de testador interno | `SettingsTabActivity` infla `settings_dogfooding_nudge` (`0x7f0b4025` consumer / `0x7f0b4b60` Business, "Join Beta" / "Become a dogfooder") quando `DOGFOODING_NUDGE_SETTINGS_ENTRYPOINT_ENABLED` (22822 = `0x5926`, padrão false; verificado em ambas); `IS_INTERNAL_TESTER` (2945), `IS_META_EMPLOYEE_OR_INTERNAL_TESTER` (1777, `WaFaConfigFetcher`), `INTERNAL_IN_APP_BUG_REPORTING_ENABLE` (2090), `PUBLIC_BUG_REPORTING_ANDROID` (10127), `INTERNAL_RAGE_SHAKE_ENABLED` (4392, `InAppBugReportingActivity` com `feature_in_development_switch`), todas com padrão false | |
| Bug bash | host de deep link `whatsapp://bugbash` em ambos os manifestos; strings `BugBashSession`, `BugBashMinVersion`, `bugbash_variant_override`, `bugbash_uri`; texto "You joined the bug bash", "Start bug bash", "This test requires version %1$s or newer. Install the latest beta, alpha or debug build."; parser `X/Hsh` (consumer) / `X/Eic` (Business) | |
| Deep link `override-abprops` | `whatsapp-consumer://override-abprops` e `whatsapp-smb://override-abprops`; ambos os parsers mapeiam o host para o código de rota `0x9a` com um inteiro de ponto de entrada; o handler que consome `0x9a` não foi encontrado | disponibilidade e status exclusivamente interno `unknown` |

AB props de aparência de desenvolvimento compartilhadas (lidas em ambas as builds, padrão do catálogo legado false salvo indicação; o valor real por conta fica no servidor, `unknown`): `BLOKS_IS_EMPLOYEE_ANDROID` (549), `IS_EMPLOYEE_ACCOUNT` (12978), `WAMO_IS_INTERNAL_TESTER` (13886), `BIZ_SEARCH_INTERNAL_DOGFOODING_ENABLED` (6743), `ANDROID_ENABLE_VIDEO_DEBUG_OVERLAY` (20031), `INTERNAL_GROUP_INDICATOR`, `ENABLE_SYNCD_DEBUG_DATA_IN_PATCH`, `USE_TEST_AGE_SIGNAL`, `AURA_SUBSCRIPTION_SIMULATION_ENABLED`, `AI_INFRA_TEE_TEST_REQUEST_ENABLED`, `HN_DOGFOODING`, `MALIBU_DOGFOODING`, `BLOKS_ENABLE_DEBUG_ERROR_NOTIFICATION` (padrão true), `OVERRIDE_INTERACTIVE_MESSAGE_TYPE_STRING_ENABLED` (padrão true), `NATIVE_LIB_SANDBOXING_ENABLE_{OPUSFILE,MOZJPEG,OXIDIZED_CURVE25519}`, `ANIMATED_EMOJIS_{TEST_ASSET,DOGFOOD_TEST_ASSETS}_ENABLED`.

---

## 12. Recursos exclusivos do Business com gate no servidor, desligados por padrão — found (2.27.2.2)

O código está presente (`found`); "desligado por padrão" é o padrão do código lido do `target_default` do catálogo AB legado 2.26.35.8 (tier `inferred` na 2.27.2.2); o estado real por conta é `unknown`.

Método: os booleanos são lidos via `->A1J(I)Z` no leitor MobileConfig (`LX/07T` consumer, `LX/07G` Business); toda constante inteira passada a ele foi extraída: consumer 4.548 códigos, Business 4.796, exclusivos do Business 546, exclusivos do consumer 298, compartilhados 4.250; nomes de `Protocols/ab-props/research/2.26.35.8/android-legacy-code-catalog.csv`, 115 códigos exclusivos do Business e 90 do consumer não têm nome ali. Props inteiras, string e JSON não foram enumeradas; wrappers (`A0I`/`A0F`) não varridos, então as contagens são um limite inferior.

| Recurso | Evidência | AB props (nomes legados, padrão) |
|---|---|---|
| Agente de IA (Maiba / Meta Business Agent) | `maiba.smb.*` 53 componentes de manifesto (conexão gdrive, repositório de conhecimento, partners hub, payments home, calendário 1p, regras, coaching, exportação de histórico de chat, review chats, conexão muse); ~46 ops correspondentes (§5.4) | `BIZ_AI_CHAT_HISTORY_EXPLICIT_OPT_IN_ENABLED` (29017), `BIZ_AI_PAYMENT_METHOD_LINKING_ENABLED`, `BIZ_AI_THREAD_STATUS_SYNC_ENABLED`, `BIZ_AI_HIDE_MAIBA_ENTRY_POINT_WHEN_DETECTED_OUTCOME_ENABLED`: todas false |
| Business Broadcast / Premium Messages | activities `marketingmessage*`, `marketingmessagemanagement` (`BbPro*` orçamento, limites de mensagens, verificação, públicos personalizados) | `SMB_MARKETING_MESSAGES_ENABLED`, `SMBA_BUSINESS_BROADCAST_GENAI_MASTER_ABPROP` (22384), `..._GENAI_TEXT`, `..._GENAI_TEXT_TO_IMAGE`, `..._GENAI_PHOTO_TO_IMAGE`, `BUSINESS_BROADCAST_CATALOG_MESSAGE_SEND_ENABLED`, `BUSINESS_BROADCAST_DOCUMENT_MESSAGE_SEND_ENABLED`: false; padrão true: `PREMIUM_BROADCAST_SMB_PREVIEW_ENABLED`, interatividade `SMBA_PREMIUM_MESSAGES_*`, `BUSINESS_BROADCAST_CAMPAIGN_SYNCD_ENABLED`, `BUSINESS_BROADCAST_ACCOUNT_RECOVERY_ENABLED` |
| Meta Verified | `metaverified.*`, `MetaVerified*Activity`, `subscriptionui.smb.metaone` | `SMB_META_VERIFIED_PHASE_1B_ELIGIBILITY`, `SMB_META_VERIFIED_ADDITIONAL_ENTRY_POINTS_ENABLED`, `SMB_META_VERIFIED_MD_EXTENSION_TIERING_ENABLED`, `WA_META_VERIFIED_LOCKED_PROFILE_*`: false; `META_VERIFIED_QPL_ENABLED` true |
| Anúncios (CTWA, `adscreation.lwi.*`, RN + Bloks) | §3.1, §6.2 | `CTWA_*`, `SMBA_CTWA_*`, `NAC_VALUE_PROP_*`, `SMBA_CTWA_REACT_NATIVE_BILLING_HUB_SUPPORT_ENABLED`, `..._MSITE_SUPPORT_ENABLED` (false), `SMBA_CTWA_BLOKS_STEPPER_FLOW_ENABLED`, `SMBA_ADS4ADS_M1/M2/M3_*` |
| Coexistência (app Business + Cloud API/BSP) | `coexistence.*`, ops `Coex*`, `CoexDummyQuery` | `COEX_ONBOARDING_ENABLED` (4705), `COEX_ONE_CLICK_REONBOARDING_CHANGE_NUMBER_ENABLED`, `COEX_ON_DEMAND_MULTI_1P_HISTORY_SYNC_M1`, `COEX_WA_LOGIN_M2_ENABLED`, `COEX_REVOKE_MESSAGE_ENABLED`: false; `COEX_INFRA_PAIRING_MUTEX_KILLSWITCH` true; `COEX_REVOKE_MESSAGE_ENABLED_FOR_MAIBA_CONSUMER` do lado consumer (código exclusivo do consumer, false) |
| Agentes multi-dispositivo | `smbmultideviceagents.*` | `SMB_MULTI_DEVICE_AGENTS_ENABLED` (1438), props de atribuição de chat: false |
| Catálogo / pedidos / checkout / agendamentos / páginas | `flexiblecheckout`, `order*` | `ORDER_MANAGEMENT_ENABLED`, `DRAFT_ORDERS_ENABLED`, `FLEXIBLE_CHECKOUT_SMB_ENABLED`, `FLEX_CHECKOUT_AI_FORM_GENERATION_ENABLED` (26260), `SMB_WA_PAGES_ONBOARDING_ENABLED`, `SMB_MV_CUSTOM_URL_SCALING_ENABLED`: false |
| Diretório business "Project Waldo" | `nativediscovery.businessdirectory.smb` | `SMB_PROJECT_WALDO_*`, `SMB_DIRECTORY_*_GRAPHQL_REQUEST_ENABLED`: false |
| Handoff Windows/XDR | código exclusivo do Business | `ENABLE_WINDOWS_XDR_CHAT_HANDOFF` (24783), `ENABLE_WINDOWS_XDR_CALL_TRANSFER` (29120): false |
| UI de reach-out timelock, contas business protegidas, bizalerts | `reachouttimelock.smb.*`, `protectedbusinessaccounts`, `bizalerts` | `WABIE_*REACHOUT_TIMELOCK*`: false |
| Props exclusivas do Business de sabor dev | leitores verificados na 2.27.2.2: `BIZ_ALERTS_ENBALE_UI_DEBUGGING_MODE` (20022 = `0x4e36`, repositório bizalerts `X/5kd`), `COEX_REONBOARD_JEST_TEST_REREG_FAILURE_ENABLE` (22984 = `0x59c8`, `CoexAutomaticReonboardingManager`), `SMBA_IG_LINKING_NATIVE_AUTH_ENABLED` (`0x687f`), `FLEX_CHECKOUT_AI_FORM_GENERATION_ENABLED` (`0x6694`, `flexiblecheckout.view.CreateFormActivity`), `ENABLE_BIZ_ALERTS` (18418 = `0x47f2`, `OrdersDeprecationAlertTrigger`); também `SMB_AUTH_AGENTS_FEATURE_CONTROL_ENABLED` (27585), `KA_AT_MD_ENABLED` (true), muitos kill-switches | padrão false salvo indicação |

Verificação código-para-comportamento: sete códigos verificados por amostragem na 2.27.2.2, `0x4e36`, `0x59c8`, `0x687f`, `0x6694`, `0x47f2` (Business) e `0x5926`, `0x1128` (ambas as builds; `0x278f` e `0x82a` também são lidos em `SettingsTabActivity`), todos corresponderam aos seus nomes legados; um único código ainda pode ter sido reutilizado (`inferred`).

---

## 13. Resumo

Confirma o formato esperado de entrada — catálogo, perfil business/verificação, etiquetas, resposta rápida/saudação/mensageria de ausência, cluster de autenticação de agente/multi-dispositivo em código exclusivo do Business, com a metade de visualização/exibição de cada um compartilhada com o consumer — e adiciona duas descobertas não previstas:

1. **`facebook-schema` é onde a superfície GraphQL realmente específica do Business vive** (215 ops exclusivas do Business: coach de IA/base de conhecimento, MAIBA, lead-gen, auth-agent, coexistência, anúncios CTWA, ops de escrita de catálogo, transmissão de marketing, cobrança), não os catálogos principais `mex`/`wamo`, que são conjuntos de nomes de op byte-idênticos entre os dois apps.
2. **O Business embarca uma pilha React Native + Fresco completa** (`com.facebook.react.*`, `libreactnative.so`, `libimagepipeline.so`, `libwacomponents.so`) totalmente ausente do consumer, tanto no nível de pacote quanto no nível de biblioteca nativa — mais plausivelmente sustentando telas de criação de anúncios, mas a fronteira exata do recurso não está confirmada sem um decompile delimitado.

O diff de schema proto/wire não pôde ser feito nesta passagem (§8) e é registrado como unknown, não inferred-same.

**Atualização 2.27.2.2:** o mesmo formato se mantém. A superfície exclusiva do Business cresceu (53 raízes de pacote exclusivas, 230 ops `facebook-schema`; `maiba` agora é uma raiz compartilhada com uma classe no consumer), `mex`/`wamo` continuam idênticos (260/22 ops) e nenhuma op compartilhada difere em `doc_id`. A tabela de rotas RN é toda de cobrança (19 rotas, §3.1). Uma comparação proto independente de nome encontra 944 de 969 classes do Business estruturalmente idênticas às do consumer (§8.1, quase-subconjunto inferred). As bibliotecas nativas do Business não foram re-comparadas (§4). Re-verificado na 2.27.2.2 exceto §4.

**Atualização entre versões (2.26.37.6 a 2.27.2.2):** ao longo de cinco pares de build, `mex`/`wamo`/`_client-persist` nunca divergem, a superfície `facebook-schema` exclusiva do Business cresce monotonicamente (188, 197, 215, 223, 230 ops) com o crescimento em ops de IA/agente, Broadcast Pro e CTWA (§5.4), as raízes de pacote exclusivas do Business crescem 44, 43, 48, 53 enquanto as exclusivas do consumer oscilam em 9-14 com `orbitsso`, `invitelink`, `car`, `bizalerts`, `maiba` entrando e saindo dos conjuntos exclusivos (§2.4), o contêiner `Message` é idêntico nas duas variantes com 110 campos (2.26.37.6) e 119 (2.26.49.x, 2.27.2.2) e `w:biz_utils` permanece o único namespace exclusivo do Business (§10), e o manifesto ganhou um service exportado exclusivo do Business (`SmbLinkingService`) a partir da 2.26.49.5 (§6.2). As superfícies de desenvolvedor/debug são em sua maioria mortas ou substituídas por stubs em release em ambas as builds (`debuggable="false"` em ambas; `DevSettingsActivity` do RN do Business sem referência, MOCK de Insights lança exceção em release, `DebugToolsActivity` referenciada mas não embarcada, §11); os recursos exclusivos do Business com gate no servidor (Maiba, Broadcast Pro, Meta Verified, CTWA, coexistência) vêm com padrões do código desligados e estado real desconhecido (§12). Tudo é estático (`found`/`inferred`); nada foi `tested`.
