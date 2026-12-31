<!-- src-sha1: 7e2bbc1fa501638f657c6b7aa07b68cdef056147 -->
# WhatsApp Recursos Beta, Debug e de Desenvolvedor — Full RE Report
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
**Escopo:** recursos beta, debug, de desenvolvedor, internos (funcionários/dogfood), de teste/mock, de diagnóstico e ainda não lançados no `com.whatsapp` consumer e no Business `com.whatsapp.w4b` 2.27.2.2: mecanismos de ativação (AB props, prefs, intents, system properties, build gates), catálogo verificado de recursos, recursos que existem mas estão desligados, diferenças consumer vs Business, canal beta e expiração de build, pegadinhas, limites

---

## 1. Visão geral

Varredura estática de dois builds (consumer `AppShell`, Business `SmbAppShell`, ambos 2.27.2.2, árvores apktool). Pergunta: quais recursos beta/debug/de desenvolvedor/internos/de teste/de diagnóstico/dark existem no código, o que controla cada um, e qual é o padrão compilado. Fonte: research archive `Etc/dev-beta-features-2.27.2.2/` (13 varreduras por ângulo, 349 chaves de recurso, 240 verificadas em profundidade em 40 grupos; onde a varredura e o arquivo deep divergem, o deep vence). Nada foi executado em dispositivo ou servidor: nenhuma linha é `tested`.

### 1.1 Respostas curtas

| Pergunta | Resposta | Tier |
|---|---|---|
| Build debuggable? | Não. `android:debuggable="false"` em ambos os manifests, sem `android:testOnly` | found |
| Códigos secretos do discador? | Nenhum. Zero intent filters `android_secret_code` / `SECRET_CODE` em ambos os manifests | found |
| Flags de tipo de build | A classe harness da Meta `com.facebook.endtoend.EndToEnd` registra `isDebugBuild`, `isPerfTestBuild`, `isE2EBuild`, `isInternalBuild`, `isSapienzBuild`, `isLionheadBuild` todos false ("Not debug build" na inicialização) | found |
| O que liga as superfícies live de desenvolvedor/internas? | AB props entregues pelo servidor: código numérico por um único resolver, padrão compilado quase sempre `false`. Nada no lado do cliente as altera numa instalação normal | found (mecanismo), unknown (valor do servidor por conta) |
| Hub de debug interno da Meta | Removido (stripped). `DebugToolsActivity`, telas de debug Wamo, hub de dogfooding WAMO, `com.whatsapp.debug.*` existem apenas como handlers de menu ou pontos de lançamento; as classes não estão em nenhum dex de nenhum dos APKs | found |
| Hooks inertes | Prefs, intent extras, arquivos marcadores e system properties que o código de release lê mas que nada no app escreve. Só podem ser alterados com acesso ao armazenamento privado do app ou ao shell do dispositivo | found (leitores, sem escritor), unknown (escritores dinâmicos/JNI) |
| Canal beta? | Sim. Constantes `release_channel=beta`, `app_build=beta`; Sobre mostra "Version 2.27.2.2 (Beta)"; expiração compilada 2027-02-01 06:05:08 UTC (Business 06:06:54), 47 dias após o horário do build | found; trilha beta da Play inferred |
| Opt-ins voltados ao usuário | Configurações > "Early access to features" (grupo Oxygen `wa_public_beta`, AB 22039, funcional só no consumer) e uma linha interna "Join Beta" / "Become a dogfooder" (AB 22822). Ambas ocultas por padrão | found |

### 1.2 Classes de recurso

| Tipo | Significado |
|---|---|
| debug UI | Tela, overlay, item de menu ou gesto para desenvolvedores |
| internal row | Linha de funcionário/dogfood dentro de uma tela normal |
| beta program | Opt-in, sessão de QA ou marcador de canal |
| dev tool | Override local ou ferramenta |
| endpoint override | Seleciona staging/tier/host |
| test hook | Pref, extra, arquivo ou property lido por código de teste |
| build gate | Fato de tempo de compilação ou de manifest |
| diagnostic | Logging, bug reporting, crash/ANR |
| dark feature | Código de produto enviado, desligado por padrão |
| mechanism | Infraestrutura da qual outras linhas dependem (não é um recurso em si) |

### 1.3 Regras de evidência deste relatório

- Tiers conforme `IMPORTANT.md`: `found` = lido em smali/res/manifest/strings nativas citados; `inferred` = deduzido de fatos found; `unknown` = não determinado. "found (code), inferred (audience)" = caminho de código lido, a quem se destina foi deduzido.
- "Default" = padrão compilado (tabela consumer `X/07U`, Business `X/07H`; idênticas em valor exceto o código 45720). O valor live do servidor por conta é `unknown` para toda AB prop.
- Nomes de AB props vêm do catálogo legado 2.26.35.8 cruzado pelo código numérico; só 43,7% dos códigos têm nome, os nomes são `inferred` para 2.27.2.2, os códigos são `found`.
- "Absent" em smali = nenhum hit de `rg`; acesso dinâmico ou JNI não está excluído, então ausência é `unknown`, não false.
- As libs nativas do Business estão empacotadas no superpack `libs.so` e não foram desempacotadas: toda afirmação do lado nativo do Business é `unknown`.
- Ids ofuscados (`X/07T`, ...) são ponteiros de 2.27.2.2 resolvidos neste build e rotacionam a cada build. Handles estáveis: strings, chaves de pref, nomes de manifest, códigos AB.
- Este relatório descreve como o código é controlado por gates. Não é um método para contornar bans, autenticação, atestação ou proteções do lado do servidor.

---

## 2. Mecanismos de ativação

### 2.1 AB props e MobileConfig (a chave principal)

| Parte | Detalhe (2.27.2.2) | Tier |
|---|---|---|
| Resolver | Consumer `X/07T` (abstract) com subclasse `X/07U` contendo cinco mapas de padrões compilados; Business `X/07G` com `X/07H`. Leituras tipadas: `A1J(code)` bool, `A0n` int, `A0v` string, `A13` JSON, `A0l` float | found |
| Armazenamento local | Arquivo SharedPreferences `ab-props`, uma chave por código decimal. O valor armazenado vence, senão o padrão compilado (ordem exata de fallback dentro de `X/07T.A08` não verificada) | found |
| Caminho de escrita do servidor | IQ `get` no namespace `abt` com um hash, escrito pelo refresh (`ab_props:sys:refresh`) | found |
| Rollback de crash-loop | Duas recuperações sobre um contador de crashes: arquivo armazenado revertido em 5, um passo adicional em 10 | found |
| Formato da tabela de padrões (consumer) | 24.599 códigos: bool 19.404 (1.614 `true`, 17.790 `false`), int 3.898, string 929, JSON 184, float 184. 50 props com KILL/KILLSWITCH no nome legado têm padrão `true` | found |
| Descritores tipados | Carregam um padrão de produção e um de debug; o padrão de debug difere do de produção em 1.108 props (Business 1.118), mas o slot de debug nunca é lido em release: dados mortos | found |
| Hash anti-tamper | `X/19R` faz hash de `ab-props` (excluindo as chaves `ab_props:`, `prop_override:`, `mc_expo:`) e o armazena criptografado; sem UI | found (nível de varredura) |
| Isto não é um override de desenvolvedor | As prefs `ab-props` são o cache de valores atribuídos pelo servidor | found |

**Props de identidade que destravam ramos "internos"** (todas com padrão `false`, atribuídas pelo servidor; nomes `inferred`):

| Código | Hex | Nome legado | Controla (sites de leitura encontrados para 1777 e 2945; efeitos das demais inferidos pelos nomes) |
|---|---|---|---|
| 1777 | 0x6f1 | IS_META_EMPLOYEE_OR_INTERNAL_TESTER | Chave mestra: linha de tier do Private Processing (TEE) e diálogo de recurso interno, rota de bug-bash e pré-carga de sessão, variante interna de bug-report |
| 2945 | 0xb81 | IS_INTERNAL_TESTER | IQ de override de país do servidor de pagamentos |
| 1570 | 0x622 | IS_META_EMPLOYEE | Ramos de funcionário |
| 12978 | 0x32b2 | IS_EMPLOYEE_ACCOUNT | Extras no upload de debug-info |
| 13886 | 0x363e | WAMO_IS_INTERNAL_TESTER | Ramos internos do WAMO (o próprio hub foi removido) |
| 549 | 0x225 | BLOKS_IS_EMPLOYEE_ANDROID | Ramos de funcionário do Bloks |

Muitas leituras são apenas rótulos enviados a servidores, não gates de recurso (efeitos inferred).

**Tabela de overrides do MobileConfig.** O `MobileConfigOverridesTableHolder` da Meta (JNI `mobileconfig-jni`) carrega na inicialização um arquivo local de overrides por parâmetro, se existir (`hasOverridesFile()`; overrides de bool/int/string/experimento). Sem escritor in-app, sem arquivo numa instalação normal, gramática e localização não decodificadas; verificação nativa confirmada apenas na lib consumer (found; gramática unknown).

**Variantes do bug-bash e o link `override-abprops` são inertes.** A sessão de bug-bash pode carregar `variants` de AB props, mas o aplicador é um stub removido (§6.3). O host `override-abprops` é casado e despachado para a rota 0x9a, um `finish()` sem efeito; não existe parser.

### 2.2 Caminhos de override local (não são AB props)

| Caminho | Onde | Efeito | Escritor em release | Tier |
|---|---|---|---|---|
| Pref `pref_tee_tier_override`, arquivo `tee_prefs` | Consumer `X/0u9`, Business `X/0tu` | Tier do Private Processing PROD ou STAGING (DEBUG filtrado) | Linha de configurações do Private Processing (visível só com AB 1777) e o diálogo de confirmação "Internal Feature" | found |
| `pref_tee_debug_config_overrides(_enable)` | Handlers de requisição TEE | Overrides de requisição/config de debug | nenhum encontrado (só leitores; itens de menu que o escreviam nunca são criados) | found |
| `aura_flags_prefs`, chaves `flag_override_<AB code>` | Sheet Aura Flags | Override por benefício do gating do Aura | A própria sheet, alcançável apenas com AB 0x63c7 == 16767 | found |
| Arquivo `<filesDir>/debug_chat_host` (String serializada) | Consumer `X/1TP`, Business `X/1Sp`, lido a cada conexão de chat | Sobrescreve o host do chat | nenhum | found |
| `labyrinth_debug` / `debug_toasts_enabled` | Stack Labyrinth (consumer) | Toasts de debug | nenhum | found |
| `pref_dogfooding_enabled`, `pref_mocking_enabled`, `payments_sandbox` | `com.whatsapp_payment_preferences` | Override de suporte de país em pagamentos; parâmetro de sandbox `payment_dev_cycle=dev` | nenhum | found |
| `voip_prefs` / `debug_force_show_codec_avatar_consent` | UI de VoIP | Força a tela de consentimento de codec-avatar | nenhum | found |
| `mock_acs_reqeust` (sic) | Troca de DI | Provedor de requisição mock (significado de "ACS" inferred) | nenhum | found / inferred |
| `pref_skip_cert_verification` | RA-TLS (libohai) | Lido e descartado; flag nativa rastreada até ctx+0xab2; não é um bypass ativo neste build | nenhum | found |
| Business `ae_precheck_debug_override_ineligible`, chaves de `maiba_onboarding_prefs`, pref de skip-delay do BBPro | Prefs do Business | Força elegibilidade / cadência / skip delay | BBPro: ids de menu ocultos 100+ em `PremiumMessagesMainActivity`; os demais nenhum | found |
| `debug_afi_bypass_server_eligibility` | WAMO / AFI | Neutralizado pelo kill switch AB 0x72bc (29372, padrão `true`) | nenhum | found |
| IQ `get-country-override` do servidor | Init de pagamentos `X/Jv5` | Override de país de pagamentos | servidor, só quando AB 2945 true | found |

### 2.3 Intents e deep links

| Entrada | Alvo | Gate | Estado | Tier |
|---|---|---|---|---|
| Forma de path de uma URL `bugbash` de um segmento (`feature_id`, `feature_name` obrigatórios; `variants`, `min_versions`, `category` opcionais) | Rota 0xEA de `DeepLinkActivity`, persiste uma sessão de bug-bash | Conta no dispositivo e AB 1777 | Funciona apenas para contas de testers internos; a forma `whatsapp://bugbash` do manifest está morta (o classificador não retorna rota, o handler descarta esse scheme) | found; forma de web link inferred a partir do filtro autoVerify |
| `whatsapp-consumer://override-abprops`, `whatsapp-smb://override-abprops` | Rota 0x9a | nenhum | Casado, `finish()` sem efeito; nenhum valor AB pode ser aplicado | found |
| `wajest://test?action=jest_auto_login` | Builders em menus `RegisterPhone` / logout | n/a | Sem scheme `wajest` e sem `JestE2EDeepLinkActivity` em nenhum dos manifests: inerte | found |
| `whatsapp-smb://biz-ai-hub/review-chats?...&mock_scenario=...`, `/appointments/mock` | Rotas mock do Maiba | Apenas Business, gates do Maiba Business | Caminhos de dados mock, desligados | found |
| `whatsapp://caravan`, `whatsapp://smartglasses`, links `incognito`, link de code-linking (nonce `adl_deep_link_nonce`) | Links de produto em estágio | AB por recurso | Desligado (caravan finaliza enquanto o gate está desligado) | found |
| Activities apenas de intent explícito (sem filtro, não exportadas) | `BackupDebugActivity`, `ManagedAccountDebug*Activity`, `DogfooderDiagnosticsActivity`, `InAppBugReportingActivity`, Business `com.facebook.react.devsupport.DevSettingsActivity` | nenhum | Sem launcher no código (ausência found; início dinâmico não excluído) | found |
| Exportadas mas com verificação do chamador | `WhatsAppBugReportingBridgeActivity` (sem filtro), `InstrumentationAuthActivity` / `InstrumentationService` | Allow-list de chamadores confiáveis da Meta (assinatura/pacote) | Chamáveis apenas por pacotes da allow-list assinados pela Meta | found |
| Intent extras / fragment args sem builder in-app | `debug_shared_device_prototype` (mais AB 0x8669), `debug_force_smb_intro`, `extra_debug_skip_server_call` (graduação PMA, consumer), `skip_device_binding` | extra presente | desligado | found |
| Tabela de rejeição de deep links | Tabela de motivos de rejeição de 81 casos em `DeepLinkActivity`, gate AB por link; o novo resolver "DFA" é tentado primeiro, o switch legado como fallback | por link | mechanism | found |

### 2.4 System properties, arquivos marcadores, ambiente

| Nome | Lido por | Efeito | Requer | Tier |
|---|---|---|---|---|
| `fb.running_e2e`, `persist.fb.running_e2e` (property Android ou Java == "true") | `EndToEnd.isRunningEndToEndTest`, `X/08m` | Modo de teste da Meta: compra mock, chaves de proxy E2E, pular coleta de idade, injeção de header | escrita de property privilegiada | found |
| `files/allow_config_load` (arquivo regular de propriedade do root) + `files/e2e/config.json` com objeto `systemproperties` | `EndToEnd.<clinit>` | Define Java properties antes que qualquer coisa as leia | arquivo marcador de propriedade do root | found |
| `fb.e2e.webdriver_config` (Java) | Builders de requisição GraphQL | Adiciona o header `X-FB-E2E-Config` | modo E2E, valor não vazio | found |
| `wa.e2e.isAgeCollectionE2ETest` (Java) | Handlers de registro | Pula a etapa de coleta de idade (link com `supports_paa=1` inferred) | Java property + modo E2E | found |
| `wa.e2e.injectSyntheticPcm` | `JNIUtils.getE2eInjectSyntheticPcm` | Flag nativa `e2e_inject_synthetic_pcm` (efeito nativo unknown) | property | found (Java), unknown (nativo) |
| `debug.wa.parallel_export_override` | Exportador de migração de chats | `1`/`true` forçam exportação paralela de chunks, outro valor não vazio força sequencial, não definido segue AB 0x77cf (30671) | shell/root | found |
| `debug.wa.osmosis_override` | `X/NnG` | Força/nega a disponibilidade da transferência de dados em nível de SO de iOS para Android | shell/root | found |
| Property de hostname fwdproxy do TEE | `TeeTigonHttpClient` | Roteia tráfego OHTTP/TEE por um host proxy, consultada apenas dentro do modo E2E | modo E2E + property | found |
| `debug.fbsystrace.*`, `fb.enable_class_coverage`, `fb.throw_on_class_load`, `fb.running_sapienz`, `fb.report_source=jest_e2e` | Classes de infra da Meta | Tracing, logging de class-coverage, marcadores de harness | property | found |
| Env nativo `GLOG_*`, `FB_UNWIND_*` | libglog / libfbunwindstack | Verbosidade/diretório de log | ambiente do processo; o app nunca chama `Os.setenv` | found (nível de varredura) |

Nota de plataforma (inferred): definir system properties ou editar prefs privadas do app exige acesso em nível de shell/root. São hooks de infraestrutura de teste, não recursos para usuários.

### 2.5 Gates de build, manifest e identidade

| Gate | Fato | Tier |
|---|---|---|
| Flags da application | `debuggable=false`, sem `testOnly`; consumer `gwpAsanMode` 1 em API 31+ (Business `default`); `hasFragileUserData`; consumer `largeHeap` false, Business true | found |
| Sem `BuildConfig` | Nenhuma classe `BuildConfig` em nível de app em nenhuma das árvores; o tipo de build é expresso por literais de string e pelas constantes do harness | found |
| Marcadores de beta | `app_build=beta`, `release_channel=beta`, `app_version=2.27.2.2` no mapa de user-info de experimentação (`X/NZZ` consumer, `X/Fxc` Business com `platform=smba`); string do Sobre "Version %s (Beta)"; telemetria `app_is_beta_release` | found |
| Gate do instalador | A factory de provider compara o pacote instalador com o Google Play em toda instalação | found |
| App marcador da Meta | O pacote instalado `com.meta.testing`, assinado com uma chave Meta fixada e com meta-data `com.meta.testing.group`, alimenta o grupo de experimento | found (código), unknown (dispositivo) |
| Confiança de wearable assinado em debug | A confiança no pacote `stella_debug` e o fallback de servidor de debug de `SocketClientTransport` exigem o próprio WhatsApp assinado com chave de dev | found |
| Companion de teste do Play Billing | Caminho de biblioteca (billing-eap) usado apenas se o meta-data do app `enableBillingOverridesTesting` for true; meta-data ausente em ambos os manifests: morto | found |
| Fallback de dex Exopackage | Dois hooks Buck exopackage no loader de dex; a primeira busca precisa falhar, e aqui não falha | found |
| Experimentos GK do Dextricks | 35 constantes nomeando switches de dex-loader/ART (ex.: `disable_dex_verifier`), arquivos marcador/GK | found |
| Verificação de cert DCC em debug | AB 23916 (0x5d6c) `ANDROID_DCC_CERT_CHECK_ON_DEBUG_ENABLED`, padrão `true`, sem leitor Java (inerte) | found |
| Network security config | Idêntico byte a byte em ambos os apps: `base-config` com cleartext permitido, trust anchors `system` e `user` (entrada user com `overridePins="true"`); domain-configs de `facebook.com`, `instagram.com`, `jiomart.com`, `hatch-api.meta.ai` com cleartext desligado; `whatsapp.com`, `whatsapp.net`, `wa.me`, `wl.co` carregam um conjunto de 22 pins. O conjunto de pins herdar os anchors base é inferred a partir das regras da plataforma. Mesmo bloco presente em 2.25.20.83, ausente em 2.24.1.71. Governa apenas stacks HTTP da plataforma; socket Noise/chatd não coberto (inferred). Leitura estática, nenhum tráfego foi observado | found / inferred |
| Heurísticas de identidade (lado do cliente, só mecanismo) | O worker de upload QPL marca `is_employee` / `is_tester` (identidades no estilo fictício-555 e de domínio interno); o filtro de contatos descarta contatos com aparência de staff quando AB 20700 está ligada; a camada de passkey trata um padrão de número de teste como caso especial | found |

### 2.6 Gestos e itens de menu ocultos

Sem códigos de discador. Os gestos alcançáveis são todos controlados por AB:

| Gesto / item | Gate | Tier |
|---|---|---|
| Sacudir o telefone (rage shake) | AB 0x1128 (4392) interno; AB 0x278f (10127) público mais pref do usuário | found |
| Pressão longa em uma nota de voz | AB 0x21b8 (8632) e AB mestra de transcrição 0xb4a (2890) | found |
| Pressão longa em uma linha de lista do design system | AB 0x1eac (7852) mais atributo de layout por linha (definido em 219 de 792 linhas) | found |
| Overflow do visualizador de Status "Media Quality" | AB 15770 | found |
| Overflow das configurações de backup de chats "Backup Info" | AB 0x8ac5 (35525), não sob Sapienz | found |
| Overflow do Aura "Aura Flags" | AB 0x63c7 (25543) igual a 16767 | found |
| Handlers de `menuitem_debug_new`, `menuitem_wamo_afs_dogfooding_hub`, `menuitem_psp_test_tool`, Business "Email Debug logs" | Produtor de menu ou binding de DI (0x21f) ausente | found |

---

## 3. Catálogo de recursos (verificado)

Uma linha por recurso distinto; entradas duplicadas de arquivos deep são agrupadas. **APK:** C consumer, B Business.

### 3.1 Superfícies de debug in-app e linhas internas

| Recurso | Tipo | APK | O que faz | Como é ativado | Padrão | Tier |
|---|---|---|---|---|---|---|
| Backup Info (`BackupDebugActivity`) | debug UI | C+B | Relatório somente leitura: AB props, estimativa do tamanho do backup, estado do banner de armazenamento, copiar para a área de transferência | Item de menu das configurações de backup de chats, AB 0x8ac5 | off | found |
| Ações "[Debug Only]" de transcrição PTT | debug UI | C+B | Pressão longa em nota de voz: limpar transcrição, transcrição de debug, modo somente manual para notas longas | AB 0x21b8 E AB mestra 0xb4a | off | found |
| Painel de debug de item de lista WDS | debug UI | C+B | Painel de debug por pressão longa em linhas do design system | AB 0x1eac E atributo por linha | off | found |
| Linha de debug do ranker de audiência de Status | debug UI | C+B | Cabeçalho de debug no seletor de audiência de Status | AB 0x52b1 (21169) | off | found |
| Itens de menu de debug por superfície | debug UI | C+B | Um item live "Media Quality" no visualizador de Status; outros 7 itens de debug só com handler | AB 15770 | off | found |
| Overlay de debug de vídeo (`FbVideoDebugDialog`, player Hero) | debug UI | C+B | Overlay de texto com internos do player | AB 20031 (0x4e3f) | off | found |
| Indicador interno de grupo | internal row | C+B | Badge "INTERNAL" sob o nome do grupo | AB 18109 (0x46bd) E flag por grupo no objeto do grupo | hidden | found |
| Elevação de log ARCI / Hera | diagnostic | C | Aumenta a verbosidade de log do stack wearable (`com.meta.wearable.warp`), inicia logging periódico de estatísticas de conectividade; sem UI (o rótulo "debug view" é um equívoco) | AB 9245 (0x241d), lida em três sites | off | found |
| Sheet Aura Flags e simulação de assinatura | dev tool | C+B | Override local das flags de benefício do Aura (WhatsApp Plus / Meta One); "WA+ Simulation Mode" | O menu precisa de AB 0x63c7 == 16767; a simulação precisa de AB 26086 (0x65e6) | off | found |
| Linha "internal features" do Private Processing e diálogo de confirmação | internal row | C+B | Linha de configurações que define o override de tier TEE para STAGING; diálogo de confirmação só para funcionários | AB 1777; o diálogo também exige nenhum override de tier, ToS do grupo AI TEE, bot Meta AI no grupo | hidden | found |
| Linha interna "Log out" (mais variante legada "[Internal][Old]") | internal row | C+B | Configurações > Conta, logout com diálogo de manter-ou-apagar | AB 16405 (0x4015) true e AB de logout primário 28385 false; linha legada quando 28385 está off | hidden | found |
| Ícone de relatório de qualidade do Meta AI | internal row | C+B | Ícone de bug na barra de título / barra de ação do side-chat que abre o formulário interno de bug com uma flag Meta AI | AB 23833 (0x5d19) / 0x5ad9 (23257) | off | found |
| Override de país do servidor (pagamentos) | internal row | C+B | `PaymentsCountryManager` pede ao servidor um override de país | AB 2945 | off | found |
| Dogfooding interno da busca Business | internal row | C+B | Override de força-ligado para a superfície de negócios na busca global | AB 6743 (0x1a57); string opcional 6744 token, blocklist 6777 | off | found |
| Remover funcionários das sugestões | internal row | C+B | Filtra contatos com aparência de staff do ranking de sugestões | AB 20700 (0x50dc) | off | found |
| Linking de instrumentação com gate de dogfood | internal row | C+B | Gates por linha de produto da `InstrumentationAuthActivity` exportada (registro do companion de smart glasses, CRSC v3 / QR) | AB do servidor mais chamador confiável assinado pela Meta enviando os extras `device_type` / `pairing_mode` | off | found (gates), inferred (finalidade) |
| Assets de dogfood de emojis animados | test hook | C+B | Ids de assets de animação alternativos para mensagens só de emoji | AB 12495 (0x30cf); sem UI nem verificação de build | off | found |
| `SAVE_CAPTURE_INTERNAL` | internal row | C+B | A tarefa de foto da câmera salva capturas em um destino interno | Apenas AB 401; sem verificação de build ou de funcionário | off | found |
| Abas Feed/Goals "[Debug Only]" do Hatch | debug UI | C+B | Abas e telas de debug (`HatchFeedActivity`, `HatchGoalsActivity`) nas informações do chat do agente Muse | `isEnabled()` fixo em false: não habilitável | off | found |

### 3.2 Bug reporting e diagnósticos

| Recurso | Tipo | APK | O que faz | Como é ativado | Padrão | Tier |
|---|---|---|---|---|---|---|
| Stack de bug reporting in-app | internal row | C+B | `InAppBugReportingActivity`, `BugReportingCategoriesActivity`, `WAAIBugReportingActivity`; variante interna (categoria "fishfooding", switch "feature in development"), rage shake, workers de upload, mutation MEX de envio | Interno: AB 2090 (0x82a) + 18303 (0x477f); rage shake 4392 / 10127 (+ variante bottom-sheet 19892); entrada na Ajuda AB 18302; bloqueio offline AB 18501 (padrão `true`) | off | found (código), inferred (audiência) |
| Bridge de bug-report entre apps | dev tool | C+B | A `WhatsAppBugReportingBridgeActivity` exportada envia logs do WhatsApp para apps first-party da Meta | Intent explícito mais verificação de chamador confiável da Meta | chamável apenas por chamadores da allow-list | found |
| Grupo "Share logs" da Ajuda | diagnostic | C+B | Linhas ocultas na Ajuda: compartilhar logs recentes (10 min, 2 h), todos os logs, intervalo personalizado | ViewStub oculto; gate AB | off | found |
| `DogfooderDiagnosticsActivity` | diagnostic | C+B | Lista no dispositivo de eventos do tipo ghost-view/crash mais envio de relatório (prefixo "[DogfooderDiagnostics]") | Sem launcher e sem escritor de eventos no código | dormant | found |
| Store de debug do Labyrinth | dev tool | C | Toasts de debug e toggles AB 40520/40521 para o stack Labyrinth (sincronização/backup de mensagens); caminho de mensagem de teste companion em `LabyrinthJniBridge` | Arquivo de pref `labyrinth_debug`, chave `debug_toasts_enabled`; sem escritor | off | found |
| Parâmetros debug/mock de VoIP | test hook | C (nativo) | Campos de struct nativos com semântica debug/mock (logging verboso, log de decisão FEC, séries temporais) | Entrega a partir de voip_settings do servidor inferred; lib do Business empacotada | off | found (strings), inferred |
| Taps de captura de chamada VoIP, network conditioner, prefs de build de debug | diagnostic | C+B (nativo C) | O Java tem o lado receptor de um dump de mídia (RAW_CAPTURED, OUTGOING_ENCODED, ...); getters do conditioner são stubs nativos; stubs `getDebugVoipRecord*` retornam false | Dirigido por nativo/servidor; sem gatilho Java | off | found |
| Layout de overlay de debug de chamada, overlay de debug do motor AR, hooks de teste de crash do Breakpad, exports JNI órfãos | debug UI | C+B | Layouts/nativos sem chamador Java (`cycleDebugOverlaySetup`, `panicInRust()`, `sigsegvInRust()`) | Nenhum: argumentos constantes off, sem inflater | dead | found |
| Ids de chave de debug de transparência | test hook | C+B | Ids de chave da libtransparency `odml_debug`, `odml_staging`, `fa_job_debug` como strings de política para `nativeVerifyTransparency` | String de política; política de prod usada | prod | found |

### 3.3 Overrides de endpoint, tier e ambiente

| Recurso | Tipo | APK | O que faz | Como é ativado | Padrão | Tier |
|---|---|---|---|---|---|---|
| Seleção de tier TEE | endpoint override | C+B | O enum PROD / STAGING / DEBUG seleciona endpoints do Private Processing; DEBUG não selecionável pela UI; 16 políticas de cliente OHAI (`WaTeeTLSSession`) | `pref_tee_tier_override` + AB 1777 | PROD | found |
| Atribuição de tier do cluster TEE | mechanism | C+B | A ação de app-state `teeClusterAssignmentAction` (campo 103) carrega id do cluster, chave, string de tier; o override local é apenas STAGING | Ação sincronizada | PROD | found |
| Overrides de config de debug do TEE, configurações internas de incognito | dev tool | C+B | Overrides locais da config do cliente TEE; activity de configurações internas do incognito do Meta AI | Chave mestra mais lista/diálogo; sem escritor para a pref de override | off | found |
| Políticas de staging OHAI, ambientes da allow-list de chips Hatch | endpoint override | C (nativo) | Tabela de políticas da libohai com entradas de staging; nomes de ambiente para `HatchChipAllowlistVerifier` na libwhatsappmerged | Seleção de tier / config nativa; libs do Business empacotadas | PROD / unknown | found (strings) |
| Property fwdproxy do TEE, chaves de proxy Tigon E2E | endpoint override | C+B | Host proxy para o cliente HTTP Tigon usado pelo tráfego OHTTP/TEE | Apenas dentro do modo E2E (corrigido a partir da varredura) | off | found |
| Endpoint de staging do Voice TEE | endpoint override | C+B | `VoiceTeeHttpSignalingHandler` pode apontar para um endpoint de staging | String de guarda, controlado por tier/E2E | off | found |
| Arquivo `debug_chat_host` | endpoint override | C+B | Sobrescreve o host do chat a cada conexão | String serializada em `<filesDir>` (exige escrita em dados do app) | absent | found |
| Subdomínio sandbox do RN Relay | endpoint override | B | `RelayAPIConfigModule.setSandbox("<label>")` troca o host GraphQL para um subdomínio sandbox | Chamada do lado JS; chamadores unknown | off | found (método), unknown (chamadores) |
| RP de passkey sandbox do Pix, stub sandbox de `RequestStream` | endpoint override | C+B | Constantes de relying-party sandbox em `PixNativePaymentsEnabler`; stub Java da seleção sandbox do cliente realtime | Constantes / stub | off | found |
| RP de passkey dev para números de teste | test hook | C+B | Retorna um id de relying-party WebAuthn de dev quando a identidade da conta casa com um padrão de número de teste (só mecanismo) | Padrão de identidade da conta | RP de prod para contas normais | found |
| Tabela de overrides do MobileConfig | mechanism | C+B | Ver §2.1 | Arquivo; sem escritor in-app | off | found |

### 3.4 Test hooks e harness

| Recurso | Tipo | APK | O que faz | Como é ativado | Padrão | Tier |
|---|---|---|---|---|---|---|
| Harness `EndToEnd` da Meta | test hook | C+B | Flags de modo, loader de config, overrides de teste; 13 classes que o referenciam; flags de tipo de build reduzidas a constantes | Property `fb.running_e2e`, ou marcador de propriedade do root + `e2e/config.json` (§2.4) | off | found |
| Efeitos do modo E2E | test hook | C+B | Compra in-app mock (`is_mock_purchase`), pular coleta de idade, header `X-FB-E2E-Config`, flag de PCM sintético. A allow-list `X/TAS` que poderia fazer `proceed()` em erros SSL nunca é populada (o ramo parece inalcançável); o sinal de tamanho de payload do Bloks é suprimido, não habilitado, pelo E2E | Modo E2E (§2.4) | off | found |
| Deep links Jest E2E, flag Jest de reonboard do Coex | test hook | C+B / B | Builders `wajest://` sem scheme nem activity; ramo de falha de teste do Business `CoexAutomaticReonboardingManager` | Inerte; AB 22984 (0x59c8) | inert / off | found |
| Hooks de teste E2E do MobileConfig, `REG_HTTP_MOCKING_ENABLED` | test hook | C+B | `sessionbasedMcE2ETestValues`, leitura de teste de prereg; AB 4126 tem apenas uma entrada na tabela de padrões e mapeamento (sem leitor) | AB 0x7237 (29239) etc.; sem verificação de build | off | found |
| Companion de teste do Play Billing | test hook | C+B | Cliente de override do Billing Lab | Meta-data `enableBillingOverridesTesting` (ausente) | off, dead | found |
| App marcador `com.meta.testing`, confiança `stella_debug`, Exopackage, Dextricks GK | test hook | C+B (stella C, parcialmente B) | Ver §2.5 | App marcador / build assinado com dev / arquivos GK | off | found (código), unknown (dispositivo) |
| Overrides de property `debug.wa.*` | test hook | C+B | Disponibilidade do Osmosis e forçamento de exportação paralela de chats (leitor reflexivo de `SystemProperties` `X/05i`) | Property via shell/root | unset | found |
| Bundle de prefs/extras de debug ocultos | test hook | C+B | `debug_force_smb_intro`, `debug_afi_bypass_server_eligibility`, `debug_key_validity_ms` (dead), `debug_simulate_new_years_day`, protótipo de dispositivo compartilhado (+AB 0x8669), consentimento de codec-avatar, `skip_device_binding`, pref forçada do FAB do Muse, `extra_debug_skip_server_call` (C), `psp_test_tool_enabled` (C) | Prefs/extras/arquivos com uma leitura cada, sem escritor | off | found |
| Dogfood/mocking e sandbox de pagamentos | test hook | C+B | Override de suporte de país `pref_dogfooding_enabled` / `pref_mocking_enabled` (pertencem à família de elegibilidade de pagamentos `X/15n`), `payments_sandbox` acrescenta `payment_dev_cycle=dev` | Prefs, sem escritor | off | found |
| Ferramentas de teste UPI da Índia | dev tool | C (B só id de menu) | Ferramenta de teste PSP, ambiente de bill-pay, props skip-prechecks | Precisa de código que adiciona o menu, que está ausente; AB props | Ferramenta PSP off; bill-pay prod; skip-prechecks on | found |
| Prop do menu de debug Garmin WAG | test hook | C (Java) | `wag_enable_debug_menu` é um booleano do conjunto de props de periférico retornado ao app do relógio | A tabela de regras nativa decide | off | found / inferred |
| Hera `MockRawAudioSource/Sink`, fallback de `SocketClientTransport` | test hook | C | Áudio mock no stack wearable dentro da libsmartglasses-bundle; serviço de socket de servidor de debug | Sem outro chamador / WhatsApp assinado com dev | off, dead | found (probe), inferred |
| Campos de requisição mock/load-test do Aletheia | dark feature | C+B | `AletheiaRequest` carrega `mockSoteriaLookup`, `loadTestQps`, `loadTestRunningPeriodInSec`; nenhum código do cliente os preenche | nenhum encontrado | unknown | found (nível de varredura) |

### 3.5 Removidos, mortos ou inertes (presentes apenas como strings, handlers ou recursos)

| Recurso | APK | Estado | Tier |
|---|---|---|---|
| `DebugToolsActivity`, telas de debug Wamo (incl. `WamoStatusDebugActivity`), hub de dogfooding WAMO (`wamo_dogfooding_hub_prefs`), registro de prefs do debug drawer, `com.whatsapp.debug.*` | C+B | Classes ausentes em todos os 16 arquivos dex de cada APK; pontos de lançamento e handlers de menu permanecem (`RegisterPhone`, `RegisterName`, menus Contacts/Home, um clique em bubble "BCall" que faz `startActivity` sem guarda em uma classe ausente) | found |
| `ManagedAccountDebug*Activity` ("Debug Connections", teste de passcode-auth) | C+B | Presente, sem launcher; apenas intent explícito | found |
| Linha "[Internal] Debug" das Configurações | C+B | ViewStub nunca inflado | found |
| Recursos de debug órfãos (layout de overlay de chamada, "[Internal] Set location to Colombia", ferramentas "[DEBUG]" de sticker, controles de zoom) | C+B | Sem inflater/chamador | found |
| Item de menu "Debug IG Native Auth" (AB 26751 para a própria native auth) | B | Item invisível; nenhum código o torna visível | found |
| Item de menu "Email Debug logs" | B | Precisa do binding opcional de DI 0x21f; sem implementação no build | found + inferred |
| Link `override-abprops`, links Jest, aplicador de variantes do bug-bash | C+B | Ver §2.3 | found |
| Reparo `SqliteShell` | C+B | Não é recurso de dev: recuperação comum de DB durante a restauração de backup | found |

### 3.6 Recursos exclusivos do Business

| Recurso | Tipo | O que faz | Como é ativado | Padrão | Tier |
|---|---|---|---|---|---|
| `DevSettingsActivity` do React Native ("Debug Settings") | dev tool | `PreferenceActivity` padrão do RN; props de webview-debug e teste RTL do RN | Apenas intent explícito (`exported=false`, sem filtro) | off | found |
| Fonte LIVE/MOCK do Insights v2 | test hook | `MockMetricsSource`; selecionar MOCK lança exceção em release | UI de dev (dead) | apenas live | found |
| Cenários mock do Organize-your-day, repositórios fake de appointment/OAuth do Maiba | test hook | Parâmetro `mock_scenario` em `MaibaReviewChatsActivity`, fonte QP fake, rotas `/appointments/mock` | `whatsapp-smb://biz-ai-hub/...` | off / no-op | found |
| Skip de send delay do BBPro | dev tool | Pula o delay do carrossel de broadcast "For you" | Ids de menu ocultos 100+ escrevem uma pref | off | found |
| Pesquisa de qualidade debug do CTWA, override de precheck AE, overrides de banner educacional do Maiba | test hook | Forçam pesquisa / precheck inelegível / cadência | Prefs de debug, sem escritor | off | found |
| Modo demo "Test your AI" do Maiba (`MaibaDemoModeActivity`), fluxo demo de perfil Google | dark feature | Conversa simulada de agente destinada à produção; tela de composição "Demo flow - production will use Google OAuth" com "Mock multiple locations" | Controlado pelo servidor / gate unknown | unknown / off | found |
| Modo de debug de UI de alertas Biz | ab prop | `BIZ_ALERTS_ENBALE_UI_DEBUGGING_MODE` (sic) lido no repositório de alertas | AB do servidor | off | found (nível de varredura) |

### 3.7 Não são recursos de dev (não classificar como debug)

Prefs `ab-props`, caminho de refresh/rollback/leitura de AB, marcação QPL de tester interno, schemes de URL de produção (58 hosts), pontos de entrada de linking exportados para apps da Meta na allow-list (`WFL_IPC`), bridge de Instrumentation para clientes first-party da Meta (smart glasses), rotas RN `Billing BUAT`, configuração de proxy do usuário, network security config, reparo `SqliteShell`, gate do instalador Play. Veredito por passada deep: produção ou infraestrutura.

---

## 4. Recursos que existem mas não estão ligados

Código enviado com padrão compilado off, um kill switch ou sem entrada alcançável. "Turn-on" = o que o código exige; se alguma conta o recebe é `unknown`.

| Recurso | APK | Gate | O que o código exige | Padrão | Tier |
|---|---|---|---|---|---|
| Stickers de IA ("Imagine") | C+B | AB 0xa3c8 (41928) | Servidor true, termos do bot aceitos, consulta de elegibilidade elegível; ops `AiStickerImagine*` novas na 2.27.2.2 | off | found |
| Caravan "Travel eSIM" | C | `X/Bo6.A00` (módulo opcional vinculado, não menor de idade, AB 0x9ac6 / 39622; tela de detalhe 0xada7) | Elegibilidade do servidor ELIGIBLE; `whatsapp://caravan` finaliza enquanto off | off | found |
| Agente Muse em grupo | C+B | `X/2ML.A08` isGroupMuseMemberAccessEnabled; AB 33864 (prod false), 37866 | O servidor altera as props; todo membro precisa de um cliente novo o bastante | off | found |
| Onboarding / upsell por código de convite do Muse | C+B | AB 0xb501 (46337), 0x98d8 (39128), 0x93e7 (37863) | Servidor; muitas recusas de elegibilidade (under_18, business_app, companion_device, ...) | off | found |
| Suíte de agente Hatch (Muse) | C+B | 50 activities (`exported=false`); 9 flags `ai_hatch_*` ligadas a códigos AB (ex.: 37223, 37854, 38652, 39093); debug-default-true para 36472, 36027 é dado morto | Servidor | off | found (existência), inferred (finalidade) |
| Migração de Channels para Chats | C+B | AB 37159 (0x9127) true e 0x9129 (37161) false; snapshot de `NewsletterMigrationDestinationsQuery` | Servidor | off | found |
| Aura / WhatsApp Plus / Meta One | C+B (promo C) | AB 23270 (0x5ae6) on, kill switch 28345 (0x6eb9) off; props por benefício | Servidor por conta/promo | off | found |
| Chat incognito do Meta AI | C+B | AB 29865 (0x74a9) e gerenciador de sessão; links `whatsapp-consumer://incognito`, `whatsapp-smb://incognito` | Servidor | off | found |
| `CarAppService` do Android Auto (2 serviços) | C+B | `enabled=false`; `CarServiceEnabler` (verificação gearhead) | Enabler em runtime mais AB | off | found |
| Pontos de entrada do Meta AI (tile, text action, widget; 5 componentes) | C (B stubs vazios) | Componentes desabilitados alternados por reconcilers | Reconcilers em runtime, AB | off | found |
| Exportação Android para iOS (`ExportMigrationActivity/Provider`, handshake Move to iOS) | C (B só código) | Componentes desabilitados | Enabler em runtime / AB | off | found |
| Deep link de code-linking | C+B | Nonce `adl_deep_link_nonce` criado apenas pelo `/altLinkingPrefillRequest` do consumer | Fluxo consumer | off | found |
| Onboarding de dispositivo compartilhado (texto "[Internal test]") | C+B | AB 0x8669 (34409) mais extra `debug_shared_device_prototype` | Servidor mais extra | off | found |
| Embeddings de busca semântica | C+B | AB 0x62cf (25295): job de indexação de embeddings de nomes de contatos | Servidor | off | found |
| History sync sob demanda (beta Android) | C+B | Variante beta AB 0x1027 (4135) ou 0xd09 (3337) | Servidor; o primário responde à requisição de um dispositivo vinculado e anuncia `history_sync_on_demand` | off | found |
| Ramo de teste beta CAWC | C+B | AB 20087 (0x4e77) e um link de anúncio com opção de chamada | Ramo de experimento no fluxo de link de chamada de anúncios click-to-WhatsApp (nomenclatura de rollout, não um beta de usuário) | off | found |
| Usernames (criar, reservar, buscar) | C+B | AB 4745, 20189, 15956 | Servidor | off | found (nível de varredura) |
| Agendamento de Listas | C+B | Descritor 47577 (0xb9d9); ação de sync `labelScheduleAction` (105) | Servidor | off | found (nível de varredura) |
| Business: suíte Maiba AI (53 componentes), coexistência, Meta Verified, BBPro | B | AB por recurso, em sua maioria padrão false; entrada `whatsapp-smb://biz-ai-hub` | Servidor | off/unknown | found |

**Kill switches com padrão enviado `true`** (o recurso permanece ligado até o servidor desligá-los): 50 props com KILL/KILLSWITCH no nome legado (ex.: 1934, 2337, 4015, 11985, 24866; polaridade em cada site de leitura não verificada), 0x72bc (kill switch do bypass AFI), 17586 `BLOKS_ENABLE_DEBUG_ERROR_NOTIFICATION`, 23916 verificação de cert DCC (sem leitor), `OVERRIDE_INTERACTIVE_MESSAGE_TYPE_STRING_ENABLED`.

---

## 5. Consumer vs Business

Mesmo código, ids ofuscados diferentes. As tabelas de padrões AB são idênticas em valor exceto o código 45720. Compartilhados: harness `EndToEnd`, maquinário AB, store de tier TEE, bug-bash, bug reporting, activities de debug Backup/ManagedAccount, o módulo de debug removido. Manifest: 1.122 componentes consumer / 1.304 Business; 306 exclusivos do Business, 124 exclusivos do consumer. GraphQL: 234 ops exclusivas do Business, 28 do consumer. Leituras AB: 546 códigos exclusivos do Business, 298 do consumer, 4.250 compartilhados.

| Apenas no Business | Apenas no consumer |
|---|---|
| Stack React Native: `DevSettingsActivity`, `RelayAPIConfigModule.setSandbox`, hooks RN webview-debug/RTL | Store de debug do Labyrinth e mensagem de teste companion |
| Insights LIVE/MOCK, cenários mock do Organize-day, repositórios fake do Maiba | Caravan Travel eSIM |
| Maiba "Test your AI", overrides do banner educacional, BBPro skip-delay, pesquisa debug CTWA, override de precheck AE | Elevação de log wearable Hera/ARCI (AB 9245), `MockRawAudioSource/Sink`, tabela de regras Garmin WAG em Java, fallback de servidor de debug de `SocketClientTransport` |
| "Debug IG Native Auth", "Email Debug logs", fluxo demo de perfil Google, flag Jest de reonboard coex, debugging de UI de biz-alerts | Pref da ferramenta de teste UPI da Índia `psp_test_tool_enabled` (B: apenas id de menu e handler) |
| Mensagem de registro "beta is full" (código de servidor 0x11, limited release, handler de registro `X/FOv`) | Skip de debug de `PmaGraduationNuxActivity`, activity/provider de exportação para iOS, componentes de provider Orbit/pixel |
| `platform=smba` no mapa de experimentação; `largeHeap` true | Os reconcilers do tile/text-action do Meta AI realmente rodam (Business: stubs vazios) |

Diferenças na mecânica beta:

| Item | Consumer | Business |
|---|---|---|
| Opt-in de early access (Oxygen) | Funcional se AB 22039 true e existir um device id do AppManager | Mesma tela; as coroutines de opt-in/out/disponibilidade registram incondicionalmente "no AppManager device ID, device cannot enroll"; o literal `wa_public_beta` está ausente do smali do Business |
| "Leave Testing Program" no diálogo de expirado | Sempre mostrado (`X/IWu` define visible) | Oculto (`X/FKY` define GONE) |
| Constante de expiração | 2027-02-01 06:05:08 UTC | 2027-02-01 06:06:54 UTC |
| Link de dogfood | Short link `df_android` | Short link `df_smb` |
| Lado nativo | Dumps Ghidra de 89 libs | Empacotado no superpack, `unknown` |

---

## 6. Programa beta e mecânica de expiração

### 6.1 O que identifica este build como beta

| Marcador | Valor | Tier |
|---|---|---|
| Tela Sobre | "Version 2.27.2.2 (Beta)" (literal em tempo de compilação) | found |
| Mapa de user-info de experimentação | `app_build=beta`, `release_channel=beta`, `app_version=2.27.2.2` | found |
| Telemetria | `app_is_beta_release` | found |
| Casamento de versão mínima do bug-bash | Fixa em código a plataforma `android`, tipo de build `beta`, literal de versão `2.27.2.2` | found |
| Caminho de rejeição de deep link | Envia `release_channel "BETA"` | found |
| Universos do servidor | Nomes como `*_android_beta_universe` na tabela `X/ZBp` de ~390 entradas; como o servidor mapeia `release_channel=beta` para atribuições | found / unknown |
| E-mail de suporte | Assunto "Question about WhatsApp (Beta) for Android" (Business "...Business (Beta)..."); CC extra apenas quando AB 0x680 é true | found (nível de varredura) |

### 6.2 Opt-ins e programas

| Recurso | Tipo | APK | O que faz | Como é ativado | Padrão | Tier |
|---|---|---|---|---|---|---|
| Early access (opt-in Oxygen) | beta program | C funcional, B stubbed | Configurações "Early access to features" (`SettingsEarlyAccessActivity`), switch "Join the beta program": GraphQL `OxygenChannelOptInMutation`, `group_identifier=wa_public_beta`, `package_name=com.whatsapp`; opt-out via `OxygenChannelOptOutMutation`; sucesso armazena `early_access_enabled` | Linha inflada apenas com AB 0x5617 (22039); a entrada na busca das configurações tem um gate extra de visibilidade; device id do Meta AppManager (pref `preloads_app_manager_id` ou `attribution_json` do content-resolver), sem id = inscrição abortada | hidden | found (estrutura), inferred (efeito) |
| Linha "Join Beta" / "Become a dogfooder" | beta program | C+B | `WDSListItem` (ícone `wa_ic_science`, subtexto definido em código) que abre um short link externo da Meta; não inscreve nada in-app | AB 0x5926 (22822) true E 0x5617 false; sem verificação de funcionário | hidden | found |
| Sessão de bug-bash | beta program | C+B | QA interno: entra em uma sessão para um recurso, marca bug reports (`key_bug_bash_feature_id`), mostra o switch "feature in development" | Ver §6.3 | off | found |
| Beta de companion/web | beta program | C+B | O primário anuncia strings de capability (`is_primary_beta_build`, `external_web_beta_opt_in`, `history_sync_on_demand` quando AB 4135/3337 true); ação de app-state `external_web_beta` (`ExternalWebBetaAction{isOptIn}`, campo 40 de `SyncActionValue`) vinda de um cliente web beta vinculado | A mutation chega de um dispositivo vinculado; nada no telefone a envia; o gate AB 3530 do lado do telefone não tem leitor literal | unknown | found |
| Botão "Leave Testing Program" | beta program | C (B hidden) | Abre `https://play.google.com/apps/testing/<package>` a partir do diálogo de expirado; também presente na 2.25.20.83, logo é código compartilhado, não prova de uma trilha beta da Play | Mostrado em todo diálogo de expirado do consumer; não é um switch | off até a expiração | found |

### 6.3 Caminho de código do bug-bash

```
 link (one-segment bugbash URL, feature_id + feature_name)
   │   whatsapp://bugbash form: classifier returns no route → dropped
   ▼
 DeepLinkActivity classifier (X/Hsh C, X/Eic B): needs account on device AND AB 1777
   ▼
 route 0xEA → parse feature_id, feature_name, category, variants[], min_versions[]
   ▼
 min-version check (android + beta + "2.27.2.2") → VALID / UPDATE_REQUIRED / BUILD_CHECK_WARNING
   ▼
 session persisted: prefs file bugbash_session {session, active, selected_variant_index, variant_applied=false}
   ▼
 variant applier: injected Optional absent in shipped build → NPE stub "applySelectedVariant"
   ▼
 result: reports tagged, NO AB-prop write
```

Props AB das variantes são parseadas e persistidas mas nunca lidas (`BugBashVariant.abProps` referenciado apenas pelo parser de link e pelo serializador). Qualquer pessoa pode disparar o link (alias exportado, sem verificação de origem), mas para contas não internas o classificador não gera rota; o efeito para contas internas se limita a marcação (inferred).

### 6.4 Expiração do build (mecanismo comum "Roadblocks", não exclusivo de beta)

| Etapa | Detalhe | Tier |
|---|---|---|
| Prioridade da expiração efetiva | pref `software_forced_expiration` (> 0), senão `client_expiration_time` (> 0), senão constante compilada (`X/0A7.A00`, Business `X/09v`) | found |
| Constantes compiladas | Horário do build 2026-12-16 06:05:08 UTC; expiração 2027-02-01 06:05:08 UTC (Business 06:06:54 em ambos); exatamente 47 dias | found |
| Tempo restante | 33 dias em 2026-12-30; 32 dias na data do relatório (aritmética) | found |
| Diálogo de relógio errado | Existe `clockWrongDate` armazenado, ou relógio anterior ao horário do build, ou mais de 365 dias após a expiração | found |
| Ordem dos diálogos na Home | Relógio errado, depois expirado (`SoftwareExpiredDialogFragment`: "became out of date", "Download" abre a Play), depois prestes a expirar (últimos 3 dias, limiares {1,2,3}, no máximo um aviso por 24 h via `software_expiration_last_warned`, construído em `X/JNI`) | found |
| Outros chamadores da verificação de expiração | Telas de registro, `PopupNotification`, `ProfilePhotoReminder`, `InstrumentationAuthActivity`, `WaAccountsCenterServiceBinder`, `FamilyAppsCredentialsProvider`; comportamento de cada um não rastreado | found (lista), unknown (comportamento) |
| Expiração forçada pelo servidor | `failure` de login com motivo 405 e atributo `t` (segundos) escreve `software_forced_expiration` (pode definir qualquer data); um filho `client_expiration` de `ib` com `t` escreve `client_expiration_time` (só pode encurtar, pelo menos 3 dias à frente, retratável); migração de DB travada define agora + 14 dias. Ambas as prefs removidas após atualização do app (`Roadblocks/onAppUpdated`) | found |
| Comparado com 2.25.20.83 | `app_build=release`, expiração base + (90 + k) dias com jitter do número de telefone; a 2.27.2.2 tem uma única constante 47 dias após o build. Vida curta fixa consistente com um canal beta | found (fatos), inferred (leitura) |
| Telemetria | Evento WAM `client_expiry_*` construído no diálogo de expirado, controlado por AB 0xce3 | found |

---

## 7. Pegadinhas e distinções-chave

| Sintoma / confusão | Causa | Resolução |
|---|---|---|
| "debug view" no nome de uma flag significa uma UI | Os nomes são nomes legados de catálogo; ex.: AB 9245 eleva a verbosidade de log do wearable, nenhuma view existe | Leia o código do leitor, não o nome |
| Nome de AB prop visto num catálogo é tomado como fato da 2.27.2.2 | Os nomes vêm da 2.26.35.8, cruzados por código; 56,3% dos códigos não têm nome | Cite o código (found), o nome como inferred |
| "Debug default" difere do de prod num descritor, então o build de debug o habilita | O slot de debug nunca é lido em release | Trate os 1.108 descritores divergentes como dados mortos |
| Prefs `ab-props` tratadas como arquivo de override local | São o cache de valores do servidor escritos pelo refresh | Não é um override de dev |
| `mc_early_access` / `early_access_snapshot` tomados como o opt-in beta | Colisão de nomes: é um snapshot do MobileConfig | O estado do opt-in é `early_access_enabled` |
| `whatsapp://bugbash` presumido como iniciador de sessão | O classificador descarta essa forma; apenas a forma web de um segmento de path chega à rota 0xEA, e só para contas AB 1777 | Ver §6.3 |
| Link `override-abprops` presumido como aplicador de valores AB | A rota 0x9a despacha para um `finish()` sem efeito; a tag `abprop_override_not_allowed` é classificação, não logging | Inerte |
| A presença de uma string de handler implica um hub de debug alcançável | Handlers (`menuitem_debug_new`, hub WAMO) apontam para classes ausentes de todo dex | Ausente = não habilitável aqui |
| Pref com leitor é um switch que usuários podem alternar | Sem escritor no app; precisa de acesso ao armazenamento privado do app | Hook inerte |
| `pref_skip_cert_verification` é um bypass de certificado | Lido e descartado; flag nativa rastreada, não é bypass ativo neste build | Não é um switch |
| Network security config lida como prova de interceptação | Apenas config estática (anchors de CA do usuário com `overridePins`, cleartext no base-config); presente desde 2.25.20.83 | Nenhum tráfego foi observado; socket Noise não coberto (inferred) |
| A property fwdproxy do TEE funciona isoladamente | Só é consultada dentro do modo E2E | Precisa do modo E2E antes |
| O modo E2E "habilita" avisos de payload / SSL proceed | O sinal de tamanho de payload do Bloks é suprimido pelo E2E; a allow-list `X/TAS` nunca é populada | Corrigido na passada deep |
| "Leave Testing Program" prova uma trilha beta da Play | Mesmo código na 2.25.20.83; o Business oculta o botão | Código compartilhado |
| "Maiba Test your AI", rotas Billing BUAT, bridge de Instrumentation como ferramentas de dev | Superfícies de produção ou de interoperabilidade first-party da Meta | Não são recursos de dev (§3.7) |
| Afirmações nativas do Business | `libs.so` do Business não desempacotado | `unknown` |

### 7.1 Distinções-chave

- Padrão compilado vs valor live: todo "off" aqui é o padrão compilado; o valor do servidor por conta é `unknown`.
- Presente vs alcançável vs habilitado: presença de manifest/classe, um caminho de escritor e um gate AB são três verificações separadas; a maioria das linhas falha na segunda.
- Flags de funcionário/tester interno vs opt-ins de usuário: AB 1777/2945/1570/12978/13886/549 destravam ramos internos; AB 22039/22822 comandam as duas linhas voltadas ao usuário.
- Sabor beta vs participação no canal beta: constantes fazem o build se autoidentificar como beta; o opt-in Oxygen é um programa separado, oculto, exclusivo do consumer.
- A expiração do build é um mecanismo de produção; só a vida de 47 dias é do tipo beta.

---

## 8. Fluxos ponta a ponta

### 8.1 Como uma superfície de debug ou interna com gate é alcançada

```
 [Server]  AB assignment (employee / tester / cohort)
    │
    ▼
 IQ get xmlns="abt" + hash (ab_props:sys:refresh)
    │
    ▼
 [ab-props prefs]  key = decimal code  (crash counter 5 / 10: rollback)
    │
    ▼
 [Resolver X/07T.A1J(code)]  stored value, else compiled default (false)
    │
    ├── false ──────────────────────────────► surface never appears
    ▼ true
 second condition?  other AB (e.g. 0xb4a, 0x5617 false)  |  per-object flag  |  pref  |  not-under-Sapienz
    │
    ├── fails ──────────────────────────────► surface hidden
    ▼ passes
 entry point exists in this build?
    │
    ├── menu producer / class / DI binding absent ──► dead end (stripped hub, handler-only items)
    ├── no inflater, no launcher ──────────────────► dead (orphan layouts, ManagedAccountDebug*)
    ▼ yes
 [User gesture]  shake  |  long-press voice note / list row  |  overflow menu item  |  Settings row
    │
    ▼
 [Debug / internal surface]  Backup Info, PTT debug actions, rage-shake bug form, Media Quality ...
    │
    ▼
 optional local write  (tier pref, aura_flags_prefs)  ──►  next read of the pref changes behaviour
```

### 8.2 Caminho de infraestrutura de teste (não alcançável por usuários)

```
 [Device shell / root]  property fb.running_e2e=true   or   root-owned allow_config_load + e2e/config.json
    │
    ▼
 [EndToEnd.<clinit>]  load config → set Java properties → isRunningEndToEndTest()
    │
    ▼
 consumers of the flag:  mock IAP | age-collection skip | X-FB-E2E-Config header |
                         Tigon proxy keys | TEE fwdproxy | synthetic PCM flag
```

### 8.3 Ciclo de vida da expiração

```
 [Build time 2026-12-16]  ──47 days──►  [Compiled expiry 2027-02-01]
    │                                          │
    │  server may override:                    ▼
    │  reason 405 (any date)            last 3 days: about-to-expire dialog (≤1 per 24 h)
    │  client_expiration (shorten only)        │
    ▼                                          ▼
 Home: clock-wrong? → expired? → about-to-expire?     expired: blocking dialog, "Download" → Play
```

---

## 9. Limites e incógnitas

### 9.1 O que nenhuma passada estática aqui consegue fechar

- Quais contas recebem qualquer AB prop acima, e quando. Todo "off" é um padrão compilado.
- Se um build interno ou assinado pela Meta restaura o módulo removido `com.whatsapp.debug.*`, os eventos de `DogfooderDiagnosticsActivity`, ou um handler para a rota 0x9a.
- Gramática do arquivo `mc_overrides.json` / de override nativo do MobileConfig, e quem o escreve num dispositivo provisionado pela Meta.
- Efeito nativo de `e2e_inject_synthetic_pcm`; padrões dos parâmetros debug/mock de VoIP (`libwhatsapp.so` / `libwhatsappmerged.so` não têm dump Ghidra); tudo que é nativo no Business.
- Quais dispositivos carregam o id do AppManager de que o opt-in Oxygen precisa, e se a Play lista uma trilha de testes para esses pacotes.
- Nomes da maioria dos códigos AB acima de cerca de 27.000 (sem entrada no catálogo legado); 13.141 códigos só com padrão podem ser lidos dinamicamente ou via JNI.
- Comportamento do servidor para `is_mock_purchase`, `X-FB-E2E-Config`, `payment_dev_cycle`, `supportsPAA` e marcadores de teste semelhantes.
- Se builds de canal de release enviam uma network security config diferente (nenhum build de loja da 2.27.x foi comparado); se a confiança em CA do usuário é intencional.
- Ordem de fallback dentro de `X/07T.A08`; identificadores Oxygen do Business (nenhum em texto claro).
- Ligação entre a string de motivo `limited_release` do Business e o código de registro 0x11 (não rastreada).

### 9.2 Limites do método

- Apenas estático (smali/res/manifest do apktool mais strings nativas e dumps Ghidra para o consumer). Sem runtime, sem servidor, nenhum tráfego observado.
- 349 chaves de recurso: 240 verificadas em profundidade em 40 grupos com uma passada cética; 109 ficaram em nível de varredura (leitor único, sem checagem cruzada). O conjunto descartado é reconstruído reproduzindo o merge, então algumas chaves de fronteira podem estar mal classificadas.
- 234 linhas de resumo no research archive colapsam nos recursos distintos acima; duplicatas vistas por diferentes grupos deep foram agrupadas.

### 9.3 Apenas nível de varredura (não verificado por cético)

| Item | O que a varredura encontrou | Tier |
|---|---|---|
| Nível de log fixo em 4 | `Application.attachBaseContext` define `Log.level=4` incondicionalmente, escreve um cabeçalho `logfile version=2.27.2.2 level=4`; sem switch em runtime | found (leitor único) |
| Uploader de log de debug-info | `X/18P` (Business `X/180`) constrói `debuginfo.json` mais `logs.tar.gz`, envia ao endpoint `wa_clb_data` com `is_internal`; extras dependem de AB 1777, 2090, 2945, 10127, 12978, 13007 | found (leitor único) |
| Gatilho de log por push do servidor | Tag de stanza id 0xeb com filho `log` (`bug_id`, `is_bug_reporter`) faz o cliente construir uma string de diagnósticos; sem ação do usuário | found (leitor único) |
| Upload QPL interno | `QPLUploadWorker` faz post em `wa_qpl_data` com `is_employee` / `is_tester` | found (leitor único) |
| ANR / OOM / Breakpad | `SigquitBasedANRDetector` (instalação controlada por AB 36088), handler de heap-dump de OOM (condições no código), Breakpad via libessential; captura `os-exitinfo` AB 7771 | found (leitor único) |
| Tracing Profilo / Loom | AB 11667 (0x2d93) `PROFILO_PROFILING_ENABLED`; 11 `libprofilo*.so`; loom de abertura de chat AB 5233 | found (leitor único) |
| Dados de debug do Syncd | AB 6614 `ENABLE_SYNCD_DEBUG_DATA_IN_PATCH`, AB 624 `MD_INTERNAL_APP_LOG` | found (leitor único) |
| Outras AB props de diagnóstico | 7287 placeholder visível de mensagem descartada (apenas interno), 25217 toast de debug do Pathfinder, 4725 info de debug da pesquisa ACE, 17974 logging de conversa fora de ordem, 4435 / 7999 flags de registro de estado ADB, 25812 log-to-file otimizado, 9591 logs do WorkManager, 22590 `USE_TEST_AGE_SIGNAL` (gerenciador falso do Play Age Signals), 24042 requisição de teste TEE em intervalos aleatórios | found (leitor único) |
| Detectores de fingerprint | Marcadores de emulador/ROM customizada/su e detecção de androidx Espresso/Robolectric/monkey coletados para relatórios; as sondas rodam automaticamente, não são toggles | found (leitor único) |
| Nativos Falco e canary | Nativos de debug-config de `FFSingletonJNILogger` (diretiva do servidor; nenhum chamador do lado do WhatsApp rastreado); `getCanarySentinelDirectory` (AB 0x7b47 / 31559) | found (leitor único) |
| Receivers androidx | `ProfileInstallReceiver`, `WorkManager DiagnosticsReceiver` exportados, protegidos por `android.permission.DUMP` | found (leitor único) |
| Outros dark features | Checkout de contas UPI (Índia), aba me (AB 4023), badge de e-mail da conta, chamadas em smart glasses, SSO de companion-link Orbit (AB 0x9491 / 38033), anti-spam de sandbox de ativação (AB 27506), holdouts de negócios (AB 36764), migração MEX de group-ack (AB 45522) | found (leitor único) |
