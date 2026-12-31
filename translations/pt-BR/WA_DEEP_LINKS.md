<!-- src-sha1: 7023a7327efd695a633b68b1d02c2148b6e93442 -->
# WhatsApp Deep Links and Intents — Full RE Report
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
**Escopo:** esquemas de URL e hosts tratados pelo WhatsApp Android (consumer e Business), a estrutura de alias / parser / dispatcher de `DeepLinkActivity`, as famílias de rotas por trás dela, o gating por reject-reason, os links de bug-bash e de override de AB e as ações de intent e extras dos componentes exportados (pontes de apps Meta, providers, receivers, componentes habilitados em runtime, hooks de teste)

---

## 1. Visão geral

O WhatsApp Android canaliza quase todo link externo por uma única activity não exportada, `com.whatsapp.deeplink.ui.DeepLinkActivity`, alcançável apenas por entradas `activity-alias` exportadas. O alias `com.whatsapp.TextAndDirectChatDeepLink` carrega os hosts web (`wa.me`, `api.whatsapp.com`, caminhos de `whatsapp.com`) e os esquemas customizados `whatsapp`, `whatsapp-consumer`, `whatsapp-smb`, `whatsapp-sheet`. Um parser (`X/Hsh` na 2.27.2.2) converte a URI em um código de rota inteiro ou em um reject reason; um dispatcher (`X/JRS`) monta o `Intent` de destino; um packed-switch legado de 276 códigos em `DeepLinkActivity` executa o handler, com um resolvedor "DFA" mais novo tentado primeiro.

Números-chave (2.27.2.2, `found` por parse do manifest, ambos os apps):

| Fato | Consumer | Business |
|------|----------|----------|
| Intent filters com dados | 44 (149 filtros no total, research archive) | 43 |
| Hosts `whatsapp://` | 56 distintos (o research archive contou 57) | 54 |
| Hosts `whatsapp-consumer://` | 58 | - |
| Hosts `whatsapp-smb://` | 1 (`r`) | 61 |
| Hosts `whatsapp-sheet://` | 1 (`bizsearch`) | 1 (`bizsearch`) |
| Ação de redirect | `com.whatsapp.DEEP_LINK_REDIRECT` | `com.whatsapp.w4b.DEEP_LINK_REDIRECT` |
| `android:debuggable` | `false` | `false` |
| Componentes exportados do manifest | 103 (32 aliases, 23 activities, 18 services, 18 receivers, 12 providers) | não contado |

Os níveis de evidência seguem o contrato do research archive: `found` = literal no manifest ou smali da 2.27.2.2, `inferred` = leitura do fluxo de controle ou correspondência de nomes entre builds, `unknown` = não determinado. Nada aqui é `tested`; nenhum link foi resolvido em um dispositivo. Os ids de classe ofuscados rotacionam a cada build e são marcados com a versão em que foram lidos. O catálogo rota a rota (seção 5) vem de um scan da 2.26.35.2 e não foi reexecutado.

Relatórios relacionados: o comportamento de links de pré-registro (`whatsapp://s/signup`, links de e-mail com OTP, `/dl?wsu=`, o gate de pré-registro) está em `WA_ACCOUNT_LESS_SURFACE.md` seção 4; os ativadores dev/beta e o resumo do bug-bash estão em `WA_DEV_BETA_FEATURES.md` seção 2.3; os links de convite de grupo, de chamada e de evento estão em `WA_GROUPS_AND_COMMUNITIES.md` e `WA_CALL_LINKS.md`. Este relatório cobre a estrutura de dispatch, as tabelas de host/esquema e a superfície de componentes exportados em um só lugar e não repete esses passo a passo.

---

## 2. Pontos de entrada do manifest

### 2.1 Componentes de tratamento de links (2.27.2.2, consumer)

| Componente | Tipo / destino | Filtros (autoVerify marcado) | Nível |
|------------|----------------|------------------------------|-------|
| `TextAndDirectChatDeepLink` | alias exportado -> `DeepLinkActivity` | ver 2.2 | found |
| `OrgInviteLinkDeepLink` | alias exportado -> `DeepLinkActivity` | `https://www.whatsapp.com/org/` (autoVerify), `whatsapp://org` | found |
| `VerifyOtpDeepLink` | alias exportado -> `DeepLinkActivity` | `http(s)://b.whatsapp.com`, `http(s)://v.whatsapp.com` (autoVerify) | found |
| `FoaDeeplinkActivityAliasUniversalLink`, `FoaDeeplinkActivityAliasAppScheme` | alias -> `DeepLinkActivity` | nenhum filtro neste manifest | found |
| `WhatsAppVpcEntryActivity` | exportada, `noHistory` | `http(s)://familycenter.meta.com/approval/confirm_info_proto/` (autoVerify); meta-data `com.meta.familycenter.vpcrouting.PROTOCOL_VERSION=1` | found |
| `TpalOAuthRedirectActivity` | exportada, `noHistory` | `http(s)://www.whatsapp.com/oauth_account_linking/login_redirect`, `whatsapp://third_party_oauth`; o caminho `/oauth_account_linking_mobile/login_redirect` fica no alias principal | found |
| `HomeActivity` | exportada | `whatsapp://chat`, `whatsapp://call`, `http(s)://call.whatsapp.com` (autoVerify), NFC `NDEF_DISCOVERED` `application/com.whatsapp.chat` e `.join` | found |
| `AcceptInviteLinkActivityDeepLink` | alias -> `HomeActivity` | `http(s)://chat.whatsapp.com` (autoVerify) | found |
| `EventDeepLink` | alias -> `HomeActivity` | `http(s)://event.whatsapp.com` (autoVerify), `whatsapp://event` | found |
| `com.whatsapp.cuif.ConsentActivity` | exportada | `whatsapp://consent` (atributo autoVerify definido em esquema customizado; efeito nenhum, inferred) | found |
| `Conversation` | exportada | `sms:` / `smsto:` VIEW e SENDTO; também a ação `com.whatsapp.Conversation` | found |
| `accountsync.ProfileActivity`, `CallContactLandingActivity` | exportadas | `content://com.android.contacts` MIME `vnd.android.cursor.item/vnd.com.whatsapp.profile`, `.voip.call`, `.video.call`; `CallContactLandingActivity` exige `android.permission.CALL_PHONE` | found |
| `IdentityVerificationActivity` | exportada, permissão `com.whatsapp.permission.IDENTITY_VERIFICATION` | NFC `application/com.whatsapp.identity.ui` | found |
| `IndiaUpiPayIntentReceiverActivity` | exportada, mas `enabled=false` | `upi://pay`, `upi://mandate` | found |

`DeepLinkActivity` não tem filtros próprios; Android Auto, widgets e share targets estão cobertos em 7.4 e 8.1.

### 2.2 Filtros em `TextAndDirectChatDeepLink`

| Grupo de filtros | Esquema / host | Caminhos | Ações | Nível |
|------------------|----------------|----------|-------|-------|
| Links de chat web | `http(s)://wa.me`, `api.whatsapp.com` (autoVerify) | `/` mais 71 entradas `pathPattern` (`/.`, `/..`, `/...` ...), então qualquer caminho curto casa | VIEW | found |
| Caminhos de whatsapp.com | `https://whatsapp.com`, `www.whatsapp.com` (autoVerify) | `/aimediainput`, `/aivoice`, `/channel`, `/channel_status`, `/updates`; `/download`, `/download/`; `/privacy/disclosure`; `/dl` (http e https); `/oauth_account_linking_mobile/login_redirect` | VIEW | found |
| Vinculação de anúncio in-house | `http(s)://www.whatsapp.com` (autoVerify) | `/wamo/status/link-facebook-in-house-ad`, `/wamo/status/link-instagram-in-house-ad` | VIEW | found |
| Grupo principal de esquemas customizados | `whatsapp`, `whatsapp-sheet`, `whatsapp-smb` | 43 hosts neste único filtro (`archive_settings`, `bizsearch`, `calendar-auth`, `call-phone-number`, `calling`, `calluser`, ...) | VIEW + redirect | found |
| Filtros de host único | `whatsapp` | `caravan` (só VIEW), `chat-theme` (só VIEW), `bugbash` (só VIEW), `subscriptions`, `vpc`, `hatch` + `hatch-start-onboarding`, `profile` com caminho `/username` (os quatro últimos com a ação de redirect) | ver à esquerda | found |
| Grupo business do consumer | `whatsapp-consumer` | 58 hosts, ver 3.2 | VIEW + redirect | found |

O filtro de `wa.me` / `api.whatsapp.com` tem `autoVerify="true"` e cobre apenas hosts https. Todo filtro de esquema customizado não tem `autoVerify`, então qualquer app pode reivindicar URIs `whatsapp://` quando o usuário o escolhe; a resolução, portanto, não é exclusiva (inferred pela semântica do Android, não testado).

---

## 3. Esquemas e hosts

### 3.1 `whatsapp://` (consumer, 56 hosts, found)

| Grupo | Hosts |
|-------|-------|
| Chat / chamada / mensagens | `chat`, `call`, `calling`, `calluser`, `call-phone-number`, `send`, `message`, `ph`, `directory`, `media-picker`, `status`, `updates`, `channel`, `channel_status`, `event` |
| Configurações / conta | `settings`, `privacy`, `archive_settings`, `disappearing_messages`, `favorites`, `new-list`, `set-about`, `profile` (caminho `/username`), `tos`, `help`, `support`, `family`, `guia` |
| Vinculação / autenticação | `code-linking`, `third_party_oauth`, `qr`, `r`, `s`, `consent`, `vpc`, `man-link`, `calendar-auth` |
| Comércio / pagamentos | `catalog`, `category`, `collection`, `product`, `pay`, `upi`, `meta_verified`, `subscriptions`, `stickerpack` |
| Funcionalidades / em estágio | `smartglasses`, `caravan`, `hatch`, `hatch-link`, `hatch-start-onboarding`, `chat-theme`, `org`, `wamo`, `suspicious-link`, `bugbash` |

### 3.2 `whatsapp-consumer://` (consumer, 58 hosts) e `whatsapp-smb://` (Business, 61 hosts)

As duas listas são o mesmo conjunto orientado a negócios; o WhatsApp consumer o usa para entregar links de negócios ao app Business (inferred a partir dos nomes de host e da ação de redirect; nenhum emissor da ação foi encontrado). Conjunto do consumer (found): `ad-details`, `advertise`, `automatic-events`, `billing-hub`, `biz-add-product`, `biz-ai-hub`, `biz-broadcast-home`, `biz-catalog-settings`, `biz-edit-catalog`, `biz-edit-description`, `biz-edit-profile`, `biz-hours`, `biz-link-facebook`, `biz-link-instagram`, `biz-linked-accounts`, `biz-location`, `biz-price-tier`, `biz-profile-completeness`, `biz-username`, `biz-website`, `biztab`, `biztools`, `business-broadcast`, `calendar-auth`, `call-phone-number`, `calluser`, `channel`, `clabe`, `code-linking`, `ctwa-messaging-guide`, `daily-ads-summary`, `event-link`, `fpm`, `hatch`, `hatch-link`, `hatch-start-onboarding`, `help`, `incognito`, `lists`, `man-link`, `manage-ads`, `marketingmessages`, `meta_verified`, `override-abprops`, `pay`, `ph`, `pix`, `premium`, `scale-good-campaign`, `send`, `settings`, `smartglasses`, `subscriptions`, `support`, `upi`, `upi-qr-code`, `upr-payments-home`, `username`.

Os hosts `whatsapp-smb://` do Business são a mesma lista mais `customer-manager`, `sso` e `r` (found, 61). Entrada exclusiva do Business: `https://b.whatsapp.com/sso/callback` tratada por `WebLoginResultHandlerActivity` (research archive, não relido).

### 3.3 Outros esquemas e hosts web

| URI | Componente | Notas | Nível |
|-----|------------|-------|-------|
| `https://wa.me/<phone>`, `/send?phone=&text=`, `/message/<token>`, `/ais/<id>`, `/qr/<token>`, `/stickerpack/<id>` | alias via parser | famílias de rotas na seção 5 (2.26.35.2) | found (35.2) |
| `https://whatsapp.com/dl?wsu=<6 digits>` | código de parser 193 | hand-off de cadastro web | found; ver `WA_ACCOUNT_LESS_SURFACE.md` |
| `whatsapp-sheet://bizsearch` | alias principal | único host restante neste esquema (a entrada `whatsapp-sheet://smartglasses` da 35.2 sumiu desde a 2.26.49.6) | found |
| `whatsapp-plus` | apenas smali do parser | duas ocorrências em `X/Hsh`; sem filtro no manifest | found (string), inferred (significado desconhecido) |
| `wajest://` | nenhum | apenas strings de builder, sem esquema em nenhum dos manifests, ver 8.4 | found |

---

## 4. Estrutura de dispatch

### 4.1 Pipeline

| Estágio | id na 2.27.2.2 | id na 2.26.49.6 | id na 2.26.35.2 | Função |
|---------|----------------|-----------------|-----------------|--------|
| Entrada por alias | `TextAndDirectChatDeepLink` | igual | igual | exportado, nome estável |
| Parser (`DeepLinkHelper/parseUri/...`) | `X/Hsh` (smali_classes10, ~13k linhas; Business `X/Eic`) | `X/Jug` | `X/1mM` | URI para código de rota ou reject reason |
| Tabela de rotas / construtor de Intent | `X/JRS` (~27k linhas, `A04`/`A05`/`A06` retornam `Intent`, 80 constantes `http://wa.me/`) | `X/Ll5` (81 constantes) | `X/FC7.A05` (154 refs diretas de URL) | código para `Intent` de destino |
| Switch de handlers | packed-switch de `DeepLinkActivity`, 276 entradas (códigos 1..276) | - | - | handlers por código |
| Resolvedor mais novo | "DFA" (`handleByGlobalUriResolver`) tentado antes do switch legado | - | - | código da flag `unknown` |
| Query de verificação | `WaVerifyDeepLinkQuery` (`xwa_verify_deep_link`) | - | - | envia a plataforma `ANDROID`, `release_channel` `BETA` |

Todos os ids são `found` por build; nenhum vale fora da sua própria versão. Strings de log escritas pelo parser e pela activity (estáveis entre builds): `DeepLinkHelper/parseUri/web signup uri`, `.../ig invite uri`, `.../user invite uri`, `.../server invite uri`, `.../unban uri`, `DeepLinkActivity/onCreate deepLinkType=`, `DEBUG/ DeepLinkActivity DFA enabled - attempting DFA resolution`, `DEBUG/ DeepLinkActivity Continuing to legacy deeplink handling`. Essas linhas `DEBUG/` são log comum de release, não uma UI de debug (found).

### 4.2 Códigos de rota vistos no código (2.27.2.2, found)

| Código | Rota | Gate / nota |
|--------|------|-------------|
| 30 | `whatsapp://support` | exige conectividade |
| 62 | `whatsapp://help/<segment>` | o ramo offline registra `DeepLinkActivity/help/no-connectivity` |
| 77 | `whatsapp://code-linking` | AB 4560, nonce, ver 4.4 |
| 154 (0x9a) | host `override-abprops` | cai no ramo default (rejeitado), ver 6.2 |
| 193 | `https://[www.]whatsapp.com/dl?wsu=<6 digits>` | apenas regex |
| 216 | `whatsapp://s/signup` | AB 25005 ou 25801 |
| 234 (0xea) | segmento de caminho `bugbash` | conta no dispositivo e AB 1777, ver 6.1 |
| 250 (0xfa) | `whatsapp-consumer://incognito` | `IncognitoChatSettingsActivity`, gate `unknown` |
| 257 (0x101), 266 (0x10a) | família `hatch` | além da tabela de 276 entradas, na prática tratada fora dela (caminho DFA) |
| 277 (0x115) | `whatsapp://caravan` | gate `unknown` |
| 279 (0x117) | `whatsapp://vpc` | gate `unknown` |

Os códigos 0x101/0x10a/0x115/0x117 ficam fora do packed-switch 1..276; onde eles são de fato tratados é `unknown` (research archive: caminho DFA ou outro dispatcher). Cerca de 111 códigos do switch mapeiam para o ramo default (`pswitch_0` -> `goto_4`), isto é, sem handler no switch legado (found, contagem do research archive).

### 4.3 Tabela de reject reasons

`DeepLinkActivity.A0Y(Integer)` mapeia 81 inteiros para rótulos de analytics. Muitos são nomes de kill-switches de funcionalidades, então a tabela é o que mais se aproxima de uma lista de gates (found). Entradas selecionadas:

| Int | Rótulo | Int | Rótulo |
|-----|--------|-----|--------|
| 1 | `not_supported_on_companion` | 2 | `empty_scheme` |
| 4 | `no_match` | 6 | `edit_profile_photo_disabled` |
| 8 | `community_creation_disabled` | 12 | `chat_theme_gate_disabled` |
| 35 | `event_link_disabled` | 37 | `hatch_disabled` |
| 38 | `abprop_override_not_allowed` | 50 | `meta_verified_not_enabled` |
| 51 | `premium_handling_disabled` | 52 | `premium_not_enabled` |
| 53 | `marketing_message_not_enabled` | 56 | `payment_disabled` |
| 61 | `smb_upi_qr_disabled` | 62 | `smb_br_pix_disabled` |
| 63 | `smb_mx_clabe_disabled` | 65 | `smb_biz_tab_data_sharing_disabled` |
| 70 | `settings_feature_disabled` | 72 | `settings_account_email_disabled` |
| 75 | `settings_verify_email_disabled` | 78 | `settings_coex_https_disabled` |

Outras strings de reject (found): `not_allowed_before_registration`, `caller_not_allowed`, `companion_mode`, `account_mismatch`, `accounts_paused`, `no_accounts_linked`, `invalid_deeplink_params`, `smart_glasses_no_match`, `chat_theme_invalid`, `chat_theme_preset_unavailable`. O caminho de reject envia `release_channel "BETA"` à query de verificação no build distribuído (found; uso no servidor `unknown`).

### 4.4 Tipos de link com gate (found, salvo indicação)

| Link | Gate | Detalhe |
|------|------|---------|
| `whatsapp://code-linking` (e `whatsapp-consumer://`) | AB 4560 (0x11d0, nome de catálogo `ENABLE_CODE_LINKING_DEEP_LINK`, nome `inferred` da 2.26.35.8, padrão `false`) | log `DeepLinkActivity/maybeStartCodeLinkingFlow ENABLE_CODE_LINKING_DEEP_LINK_CODE not enabled`; prefs de nonce `adl_deep_link_nonce`, `adl_deep_link_nonce_gen_timestamp`; janela 300000 (unidade inferred ms); nonce criado apenas pelo `/altLinkingPrefillRequest` do consumer |
| `whatsapp://hatch`, `hatch-link`, `hatch-start-onboarding` | reject reason 37 `hatch_disabled` | onboarding de agentes de IA; handler fora da tabela de 276 |
| `whatsapp://chat-theme` | reasons 12 / `chat_theme_invalid` / `chat_theme_preset_unavailable` | link de preset de tema de chat |
| `https://whatsapp.com/aimediainput`, `/aivoice`, `/aimediagallery` | log `handleAi*Link: entry point disabled` | pontos de entrada do Meta AI; ver `WA_META_AI.md` |
| Link de transferência de chat com `otpCode` | log `DEEP_LINK_CHAT_TRANSFER: refusing account-transfer deep link; in-app QR scan required` | a transferência de conta apenas por link é recusada |
| `whatsapp://upi/pay`, `upi://pay`, `upi://mandate` | componente `enabled=false`, habilitado em runtime (ver 8.1) | UPI da Índia |
| `whatsapp://smartglasses`, `whatsapp-consumer://smartglasses` | reason `smart_glasses_no_match` | bottom-sheet de conexão |
| `whatsapp://caravan` | rota 0x115, gate `unknown` | somente consumer; `EsimDownloadReceiver` não exportado |
| `whatsapp://vpc`, `familycenter.meta.com/approval/confirm_info_proto/` | rota 0x117, gate `unknown` | verificação parental / family-center (baseado em nome, inferred) |
| `whatsapp://consent` | `unknown` | `ConsentActivity` exportada |
| `whatsapp://org`, `https://www.whatsapp.com/org/` | `unknown` | convite de org; ver `WA_ORG_ACCOUNTS.md` |
| `whatsapp://wamo`, `/wamo/status/link-*-in-house-ad` | `unknown` | vinculação de anúncio in-house |
| `whatsapp://s`, `whatsapp://r`, `set-about`, `suspicious-link`, `calendar-auth` | `unknown` | `s` e `r` são os hosts de cadastro e de OTP por e-mail em `WA_ACCOUNT_LESS_SURFACE.md` |

Comportamento de pré-registro: cada handler verifica o estado de registro por conta própria; `not_allowed_before_registration` é o reject comum (ver `WA_ACCOUNT_LESS_SURFACE.md` seção 4.3).

---

## 5. Famílias de rotas (catálogo da 2.26.35.2)

Fonte: um scan de URLs de `WhatsApp_2.26.35.2.apks` (12 arquivos dex, 190 registros de URL: 174 diretos, 8 filtros de manifest, 5 rotas de parser, 3 literais de resource). As contagens **não** foram reexecutadas na 2.27.2.2; o conjunto de rotas é um limite inferior para o build atual, e um caminho presente aqui pode ter mudado de lugar, de gate ou ter sido removido. Na 2.26.35.2 as 154 strings `http(s)://wa.me/...` ficavam em `X/FC7.A05`; espera-se os mesmos caminhos em `X/JRS` agora (inferred a partir das 80 constantes `http://wa.me/` ali, sem diff). A lista completa por rota está no `Etc/deep-links/info.md` do research archive.

| Família (caminhos sob `https://wa.me/` e `api.whatsapp.com/`) | Exemplos | Finalidade (leitura estática de nomes) |
|---------------------------------------------------------------|----------|----------------------------------------|
| Entrada de chat | `<phone>`, `send?phone=&text=`, `message_yourself`, `create/group`, `message/<token>` | chat direto, chat consigo mesmo, criação de grupo, link curto de negócio |
| Configurações | `settings/account/{2fa,account_switcher,delete,email,passkeys,password,request_info}`, `settings/chats/{backup,history}`, `settings/chats?page=`, `settings/chat-themes`, `settings/interop`, `settings/storage-management`, `settings/home-screen-notifications`, `settings/recommended-channels-notifications` | abre uma tela de configurações; `?source=` e `?page=` são repassados |
| Privacidade | `privacy/{calls,checkup,groups,profile}`, `privacy-settings`, `status-privacy`, `disappearing_messages`, `archive_settings` | telas de privacidade |
| Permissões | `contacts/permission`, `gallery/permission`, `notifications/permission`, `turn-off-do-not-disturb` | prompts de permissão |
| Perfil | `profile/edit-profile-photo`, `profile/edit-profile-photo-qp`, `profile/username`, `profile/username/key`, `edit-profile-picture`, `profile-photo-sync`, `linked-profiles` | edição de perfil e de username |
| Ferramentas de negócio | `advertise`, `advertise/{draft-ad,profile,status}`, `manage-ads`, `manage-ads/edit-ad/{boost_id}`, `biz-*` (add-product, hours, location, website, price-tier, ...), `biztab/{catalog,manage-data-sharing,quick-replies}`, `biztools/accounts`, `business-broadcast`, `new-list` | telas de gestão do app Business |
| Meta AI | `aimediainput`, `aimediagallery`, `aivoice` (também `?s=26` a partir do widget), `ais/<id>` | entrada de input de IA e de conversa com IA |
| Calling awareness | `calling/awareness/{calls-tab,group-call}` | nudges de funcionalidades |
| Tutoriais Chat PSA | `chatpsa/try-it/{message-edit,poll-creation,ptt-send}` | demos de funcionalidades no chat |
| Comunidade / status / diversos | `community/create`, `status/gallery`, `favorites`, `fpm`, `invite/invite-a-friend`, `subscriptions`, `bill_payments`, `pay/remittance`, `stickerpack/%s`, `qr/<token>`, `suspicious-link?phishing-chars=`, `foa_native_playground`, `dl` | variados |
| Smart glasses | `whatsapp[-consumer|-sheet|-smb]://smartglasses/connect-bottomsheet`, `https://wa.me/smartglasses/connect-bottomsheet` | sheet de conexão; `parser route candidate`, confiança média |

`foa_native_playground` é, pelo nome, uma superfície de teste da família de apps da Meta (inferred); se a rota é alcançável em release é `unknown`. Dois resultados da 2.26.35.2 permanecem apenas como fatos do manifest: nenhuma URL exata de `wa.me`/`api.whatsapp.com` contendo `smartglasses` foi encontrada no DEX; as entradas de filtro `smartglasses` são só de esquema customizado.

Referências diretas de URL por chamador na 2.26.35.2 (top três, found): `X/FC7.A05` 154, `X/Em5.<init>` 20, `X/F3o.A02` 4. Os demais chamadores são referências únicas de `MetaAiAppWidgetProvider.onReceive`, `ShareCatalogLinkActivity`, `ShareProductLinkActivity`, `StickerStorePackPreviewActivity`, `IndiaBillPaymentsBillSummaryActivity` e da coroutine de remessa de pagamentos.

---

## 6. Ativadores ocultos e links internos

### 6.1 Link `bugbash` (found, ambos os apps)

Finalidade: coloca um dispositivo em uma sessão de bug-bash para uma funcionalidade: opcionalmente aplica uma variante nomeada de AB-prop, registra a sessão e vincula bug reports posteriores no app a um id de funcionalidade. Funcionalidade de testadores internos da Meta.

| Item | Detalhe |
|------|---------|
| Manifest | filtro VIEW `whatsapp://bugbash` (consumer e Business) |
| Gate do parser (`X/Hsh` consumer, `X/Eic` Business) | o segmento de caminho `bugbash` exige uma conta no dispositivo (`hasMe`) E a AB prop 1777 (0x6f1); resulta no código 0xea |
| Nome da AB 1777 | nome de catálogo `IS_META_EMPLOYEE_OR_INTERNAL_TESTER`, booleano, padrão `false` (`inferred` para a 2.27.2.2: mesmo código, catálogo da 2.26.35.8); a mesma prop controla a visão dev de `InAppBugReportingActivity` |
| Handler | descarta o link quando o esquema é `whatsapp`; caso contrário exige exatamente um segmento de caminho `bugbash` |
| Parâmetros de query | `feature_id`, `feature_name` (ambos obrigatórios, não vazios), `variants`, `min_versions`, `category` |
| `variants` | array JSON de `{label, abprops:[{abprop_key, abprop_value}]}` -> `BugBashVariant` |
| `min_versions` | array JSON de `{platform, build_type, min_version}`; apenas entradas com plataforma `android` e build type `beta` são comparadas com a `2.27.2.2` em execução |
| Armazenamento da sessão | chaves de SharedPreferences de `X/JLQ` `session` (JSON), `active`, `selected_variant_index`, `variant_applied`; tag de runnable `bugbash_variant_override` |
| URL interna da Meta | `https://www.internalfb.com/whatsapp-bug-bash-portal/feature/<id>` (helper de diálogo `X/JMp`) |
| UI | diálogos "Start bug bash" / "Leave session"; o texto de versão baixa demais pede o build beta, alpha ou debug mais recente |

Forma alcançável: o filtro de manifest `whatsapp://bugbash` é efetivamente morto, porque o ramo do esquema `whatsapp` retorna o reason 4 `no_match` e o handler descarta o esquema `whatsapp` (found, 4.3). A forma alcançável é um link web de um segmento em `wa.me` ou `api.whatsapp.com`, já que as 71 entradas `pathPattern` casam qualquer caminho curto (inferred; não resolvido em dispositivo). Onde o mapa de variantes de `JLQ` é consumido pelo leitor de AB-props é `unknown`; os usuários de `JLQ` incluem `X/H8t`, `X/58f`, `X/Jzv`, `X/Hru`, `X/JyW`. Estado padrão em uma conta normal: bloqueado pela prop de testador interno (`inferred`); override pelo servidor `unknown`.

### 6.2 Link `override-abprops` (found; efeito `inferred` desabilitado)

| Item | Detalhe |
|------|---------|
| Manifest | `whatsapp-consumer://override-abprops` (consumer), `whatsapp-smb://override-abprops` (Business); VIEW + ação de redirect; não está sob `whatsapp://` |
| Parser | `X/Hsh` mapeia o host para o reject reason 38 `abprop_override_not_allowed`, código 0x9a (154) |
| Dispatch | o código 154 cai no ramo default do switch de 276 entradas, igual a cerca de 111 outros códigos |
| Handler | nenhum encontrado que leia uma query `abprop` ou `value` para esta rota |
| Leitura | o tipo de link de override de AB existe como stub de reject; o filtro de manifest é um resquício (`inferred`) |

### 6.3 Outros links de perfil interno

| Link | Observação | Nível |
|------|------------|-------|
| `whatsapp://caravan` | rota 0x115, somente consumer, eSIM/caravan (baseado em nome) | found; significado inferred |
| `whatsapp-consumer://incognito` | configurações do chat incógnito do Meta AI (`IncognitoChatSettingsActivity`, não exportada) | found; gate `unknown` |
| `whatsapp://hatch*` | onboarding do Hatch (agentes de IA), reject `hatch_disabled` | found |
| `whatsapp://consent` | `com.whatsapp.cuif.ConsentActivity` | found; gate `unknown` |
| `whatsapp://s/signup` | AB 25005 ou 25801, `handleInAppSignupDeepLink` | found |
| `whatsapp://third_party_oauth` | `TpalOAuthRedirectActivity` | found |

O estado dos links em estágio por funcionalidade (desligado / com gate) está tabulado em `WA_DEV_BETA_FEATURES.md` seção 2.3.

---

## 7. Componentes exportados além de links

`exp` = `android:exported="true"`. "Sem permissão" significa nenhuma declarada no manifest; as verificações de chamador no código são citadas onde encontradas. Contagens: 32 aliases, 23 activities, 18 services, 18 receivers, 12 providers exportados no manifest do consumer (found).

### 7.1 Pontes de apps Meta e verificações de chamador

| Componente | Ações / extras | Proteção | Nível |
|------------|----------------|----------|-------|
| `instrumentation.product.ui.WhatsAppBugReportingBridgeActivity` | nenhuma (início explícito) | exp, sem permissão; verificação de chamador `X/JNg.A03(context, intent)`, log `Failed caller check` -> `setResult(0)`; em caso de sucesso envia logs (`X/5NU`, "Uploading WhatsApp Logs...") | found |
| `instrumentation.product.ui.InstrumentationAuthActivity` + alias `instrumentation.ui.InstrumentationAuthActivity` | extras `companion_registration_only`, `consent_only`, `companion_ephemeral_identity`, `content_variant`, `display_llama4_disclaimer`, `enable_message_recall_indexing`, `device_display_name`, `device_id`, `device_type`, `device_product_line` | exp, sem permissão; verificação de chamador; log `rejected retired Silent QR linking mode` | found; finalidade (vinculação de smart-glasses / companion Meta) inferred |
| `instrumentation.product.api.InstrumentationService` | ação `com.whatsapp.instrumentation.REQUEST` | exp, sem permissão; provider `InstrumentationProvider` não exportado (grantUri) | found |
| `companiondevice.orbit.OrbitCompanionLinkActivity` | extras `qr_data`, `return_result_only`, `companion_platform_display` | exp, sem permissão; verificação `getCallingPackage()` ("untrusted caller"); AB 38033 (0x9491), nome a partir do log `enable_orbit_companion_link is off, linking nothing` | found (nome no log); código fora do catálogo da 2.26.35.8 |

Classe de allowlist de chamadores `X/JNg` (2.27.2.2): embute a cadeia pública da CA de assinatura de código Android da Meta e uma allowlist de pacotes que inclui `com.facebook.stella_debug`. As entradas `<meta-data>` do manifest usam o modelo `fbpermission` (`com.facebook.katana.fbpermission.SSO_ACCESS`, `LITE_PROVIDER_ACCESS`, `com.facebook.services.fbpermission.FEO2*`, `com.facebook.wearable.companion.fbpermission.APP_LINKS`, `com.meta.wearable.acdc.service.fbpermission.ACDC_SERVICE`) (found). O bloco `<queries>` lista `com.facebook.stella_debug` e `com.meta.testing` (companions de teste da Meta; finalidade inferred).

### 7.2 Providers sem permissão no manifest (verificações no código)

| Provider | Authority / string de permissão | Notas |
|----------|---------------------------------|-------|
| `OrbitMessagesProvider` | `com.whatsapp.orbitmessages`, `com.whatsapp.fbpermission.ORBIT_MESSAGES_ACCESS` | AES-GCM / HMAC, contratos de paginação |
| `OrbitSsoProvider` | `com.whatsapp.orbit.v2.sso`, `...fbpermission.ORBIT_SSO` | `get_accounts`, `get_nonce`, emissão de auth-token; recusa contas companion e não ativas |
| `FamilyAppsUserValuesProvider`, `FamilyAppsCredentialsProvider` | `...ACCESS_LIBRARY_PROVIDER_ACCESS` | família de apps; caminhos de URI não enumerados |
| `QuickSendsContactsProvider` | `com.whatsapp.qs.contacts`, `...fbpermission.WFL_OPERATIONS` | retorna `FEATURE_DISABLED` quando desligado |
| `PixelBestiesApiContentProvider` | permissão de manifest `com.google.permission.besties.API` | integração com Google Pixel |
| `ExportMigrationContentProvider` | permissão de manifest `com.apple.movetoios.ACCESS` | transferência de iOS para Android |
| `MigrationContentProvider`, `DirectMigrationContentProvider` | permissão de leitura `com.whatsapp.permission.MIGRATION_CONTENT_PROVIDER` | migração |
| `StickerCommandProvider`, `WhitelistPackQueryContentProvider`, `StickerPackSubmissionProvider` | nenhuma | API de stickers de terceiros; ver `WA_STICKERS.md` |

Tudo found (research archive, 2.27.2.2). Essas são interfaces entre apps, não funcionalidades de debug.

### 7.3 Services e receivers

| Componente | Ação | Notas | Nível |
|------------|------|-------|-------|
| `WaAccountsCenterService` | `com.whatsapp.wfl.OPERATION` | Business: `SmbLinkingService`, `com.whatsapp.w4b.wfl.OPERATION` | found |
| `TetheredService`, `BackupNowService`, `BackupStateService`, `WearOsListenerService`, shim de binding da Garmin | - | chamadores desconhecidos além dos nomes | found |
| `OtpRequestedReceiver` | `com.whatsapp.otp.OTP_REQUESTED` | handshake de autofill de OTP; verifica "OTP intent has no caller info"; PendingIntent `com.whatsapp.otp.OTP_HANDSHAKE_CONFIRMATION` | found |
| `OtpIdentityHashRequestedReceiver` | `com.whatsapp.otp.ID_HASH_REQUESTED` | mesma família de handshake | found |
| `WAFbnsPreloadReceiver` | `com.facebook.rti.fbns.intent.RECEIVE` | canal de push | found |
| `PhoneIdRequestReceiver` | `com.facebook.GET_PHONE_ID` | requisição de phone-id da família | found |
| `AccountTransferReceiver` | `com.google.android.gms.auth.START_ACCOUNT_EXPORT` | transferência de conta Google | found |
| `BootReceiver`, `AppUpdatedReceiver`, `WidgetProvider`, `ExternalMediaStateReceiver` | - | ciclo de vida | found |
| `androidx.profileinstaller.ProfileInstallReceiver` | `INSTALL_PROFILE`, `SKIP_FILE`, `SAVE_PROFILE`, `BENCHMARK_OPERATION` | protegido por `android.permission.DUMP` | found |
| `androidx.work.impl.diagnostics.DiagnosticsReceiver` | `androidx.work.diagnostics.REQUEST_DIAGNOSTICS` | protegido por `android.permission.DUMP` | found |

Receivers de notificação não exportados (por exemplo `DeclineIntentReceiver` com `com.whatsapp.calling.hangup_call`, `reject_call`; `AlarmBroadcastReceiver` com `com.whatsapp.action.DAILY_CRON`) não carregam ação de debug (found). Chamadas dinâmicas a `registerReceiver` não foram enumeradas.

### 7.4 Hooks de compartilhamento, sticker, voz e sistema

| Componente | Ação | Notas |
|------------|------|-------|
| `stickers.command.send.SendStickerCommandActivity` | `SEND_STICKER`, `image/webp` | exp |
| `voicemessaging.productinfra.VoiceMessagingActivity` | `SEND_MESSAGE_TO_CONTACTS`, `audio/wav`, `text/plain` | exp |
| alias `SetAsProfilePhoto` -> `ProfileInfoActivity` | `ATTACH_DATA`, `image/*` | exp |
| `contact.ui.picker.ExternalShareAlias` | `SEND`, `SEND_MULTIPLE`, `*/*` | exp |
| `metaai.engagementboost.AskMetaAiTextAction` | `PROCESS_TEXT`, `text/plain` | alias desabilitado no manifest, habilitado em runtime (8.1) |
| `Conversation` | `com.whatsapp.Conversation`, `SENDTO` / `VIEW` em `sms`, `smsto` | exp |

Permissões customizadas declaradas por ambos os apps (todas de nível signature, found): `com.whatsapp.permission.BROADCAST`, `MAPS_RECEIVE`, `IDENTITY_VERIFICATION`, `REGISTRATION`, `MIGRATION_CONTENT_PROVIDER`, `com.whatsapp.sticker.READ`, `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`.

---

## 8. Componentes habilitados em runtime e superfície de debug

### 8.1 Componentes distribuídos com `enabled="false"`, ligados com `setComponentEnabledSetting`

| Componente | Habilitador (2.27.2.2) | Gate | Nível |
|------------|------------------------|------|-------|
| `car.androidauto.WhatsAppCarAppService`, `ValidatingWhatsAppCarAppService` (exp) | `X/Egl.Bnt()`, log `CarServiceEnabler/syncServiceState enabled= validateHosts=` | AB 26387 (0x6713, nome de catálogo `ENABLE_ANDROID_AUTO_UI_UPGRADE`, padrão `false`, nome inferred) mais verificação de instalação do Android Auto; o habilitador também existe no Business | found |
| `metaai.engagementboost.AskMetaAiTextAction`, `AskMetaAiTileService` | `X/ORj.A02`, log `MetaAiEngagementBoostReconciler/setEnabled` | config 45252 (0xb0c4) / 45268 (0xb0d4); nomes `unknown` | found |
| `metaai.FbQpImageDraftCapability` (ação `com.whatsapp.metaai.action.IMAGE_DRAFT_V1`) | `X/Jeb.A00`, log `MetaAiQpDraftCapabilityReconciler/reconcile` | config 42608 (0xa670); nome `unknown` | found |
| `MetaAiAppWidgetProvider`, `StatusOnlyWidgetProvider` | `X/HaM`, `X/HZx`, `HomeActivity` | `unknown` | found |
| `IndiaUpiPayIntentReceiverActivity` (+alias) | `X/JRy`, `X/IQF`, `X/IMN` | `unknown`; somente Índia | found |
| `migration.export.ui.ExportMigrationActivity` (ação `com.whatsapp.intent.action.migrate.ios.START`, permissão `com.apple.movetoios.ACCESS`) | `X/MMm`, `X/Oh9` | `unknown` | found |
| aliases de launcher `AppIcon01` .. `AppIcon14` | `X/0qa`..`X/0qe`, `X/13u`, `LauncherIconUpdateReceiver` | ícones alternativos; seleção não rastreada | found |

### 8.2 Activities de debug e dev declaradas no manifest

| Componente | Exportado | Notas |
|------------|-----------|-------|
| `backup.debugscreen.BackupDebugActivity` | não | item "Backup Info" em `SettingsGoogleDrive` apenas quando a AB 35525 (0x8ac5) está ligada e fora do Sapienz |
| `dogfood.DogfooderDiagnosticsActivity`, `DetailReportActivity` | não | classes de lançamento `X/CZa`, `X/Cch`, `X/CAm`; gate `unknown` |
| `managedaccount.product.ManagedAccountDebugPinAuthActivity`, `DebugConnectionActivity` | não | chamadores `X/K3K`, `X/K1v`, `X/Hrn`; gate `unknown` |
| `inappbugreporting.InAppBugReportingActivity`, `BugReportingCategoriesActivity` | não | extras `extra_bug_reporting_category`, `extra_bug_reporting_endpoint`, `extra_bug_reporting_entrypoint_name`, `extra_prefill_title`, `extra_prefill_description`, `extra_screenshot_uri`, `extra_message_id`, `extra_chat_jid`, `extra_call_log_key`, `extra_is_calling_bug`, `extra_is_private_ai_bug`, `extra_custom_bloks_*`, `extra_redirected_from_rage_shake_toggle`; a AB 1777 controla a visão dev; pref `seen_bug_reporting_education_with_rage_shake` |
| `waaibugreporting.WAAIBugReportingActivity` | não | extras `com.whatsapp.waaibugreporting.extra.FEATURE_NAME`, `...MESSAGE_KEY_IDS` |
| `OsmosisImporterActivity` | não | extra int `com.whatsapp.migration.extra.OSMOSIS_DEBUG_INITIAL_SCREEN` (padrão 3) escolhe a tela inicial do importador multiplataforma |
| `debug.core.library.DebugToolsActivity` | classe ausente | `setClassName` a partir de `HomeActivity` (id de menu `menuitem_debug_new` 0x7f0b2add, em `public.xml` mas em nenhum `res/menu`), `X/4yO`, `X/TZ9` e quatro classes de registro/consentimento; a activity foi removida (inferred: o menu de debug existe apenas em builds internos); nomes irmãos (`WamoStatusDebugActivity`, `WamoAfsDogfoodingHubActivity`, `BCallSubscriberActivity`, `IndiaUpiPspTestToolActivity`) também estão ausentes |

Nenhum componente exportado aceita um extra `debug` ou `test` no nível do manifest (found para as strings buscadas). Os extras com nome de debug localizados são o extra `OSMOSIS_DEBUG_INITIAL_SCREEN` acima, `sagaEmailDebugInfo`, `ContactUsActivity.debug_info`, `com.whatsapp.conversation.extra.FORCE_DARK_MODE` (5 usos, override de aparência) e `com.whatsapp.action.FORCE_REPLACE` (re-registro FCM em `RegistrationIntentService`).

### 8.3 Hooks de test-harness (found; precisam de adb ou root para definir)

| Propriedade | Leitor | Efeito |
|-------------|--------|--------|
| `fb.running_sapienz` = `true` | `X/00P.A0F()` (em cache via `/system/bin/getprop`) | detector do Sapienz da Meta; esconde "Backup Info" |
| `fb.running_e2e`, `persist.fb.running_e2e`, `fb.running_mobilelab`, `fb.running_e2e_locally` | `com.facebook.endtoend.EndToEnd.isRunningEndToEndTest()`, `X/08m`, `X/NnQ`, `X/1gE` | modo E2E; `AbstractAppShellDelegate.onCreate` registra `WAJestBuildGuard: fb.running_e2e is set, but this APK was not built debug/SMOKE. Jest E2E deep links will be ignored.` |
| `fb.e2e.webdriver_config`, `fb.testing.build_target`, `fb.maui_command_id`, `fb.test_sandcastle_alias(.count)`, `fb.test_name`, `fb.test_run_purpose`, `fb.test_execution_uuid`, `fb.test_diff_number` | `X/Rke`, `X/83o`, `X/Pkc`, `X/Ui4`, `X/WbU`, `X/Vya` | metadados de CI da Meta para log e configuração; o header `X-FB-E2E-Config` aparece em 3 classes |
| propriedade JVM `wa.e2e.isAgeCollectionE2ETest` = `true` | `X/NGX.A00` (log `RegistrationE2ETestUtils`) | caminho de teste de coleta de idade em `X/OhH`, `X/Ofy`, `X/O52` |
| `wa.e2e.injectSyntheticPcm` (padrão true quando legível) | `JNIUtils.getE2eInjectSyntheticPcm()` | injeção de PCM sintético no VoIP; efeito nativo `unknown` |

As mesmas strings existem no build Business (contadas no smali).

### 8.4 Links Jest E2E `wajest://` (strings found; mortos em release, inferred)

Strings: `wajest://test?action=jest_auto_login` (`LogoutMessageActivity.onOptionsItemSelected` item 0x66, `RegisterPhone`), `wajest://test?action=jest_launch_bloks&appId=com.bloks.www.bloks.error.detail&params=` (`X/9em`), `JestE2E/screen: ` (`X/7S8`), `/isJestE2ETest: ` (`X/OhF`), `JestE2EDeepLinkActivity` (`X/NHu`), `JestE2ETestLeakDetectorImpl`, `ObjectCountJestE2EBridge`, `MobileConfigJestE2EPanelUtils`. Nenhum esquema `wajest` em nenhum dos manifests, nenhuma classe `JestE2EDeepLinkActivity` no smali, e o item de menu 0x66 nunca é adicionado em `onCreateOptionsMenu`. A mensagem do guard diz que os links são ignorados a menos que o build seja debug ou SMOKE, então a automação Jest está compilada fora deste release (`inferred`).

### 8.5 Outros fatos do manifest

- `android:debuggable="false"` em ambos os manifests, sem `testOnly`, `allowBackup="true"` (found).
- Nenhum intent filter `SECRET_CODE` / `android_secret_code` e nenhum tratamento de discador `*#*#` encontrado; `rg SECRET_CODE` acerta apenas classes de UI de código secreto do ChatLock, sem relação (found para as strings buscadas, não para as libs nativas).

---

## 9. Referências cruzadas

| Tópico | Relatório |
|--------|-----------|
| Cadastro, OTP e links com gate de registro, lista completa de exportados do manifest | `WA_ACCOUNT_LESS_SURFACE.md` |
| Ativadores de links em estágio e dev/beta com estado padrão | `WA_DEV_BETA_FEATURES.md` |
| Broadcast `br_verify_card_deeplink` do Phoenix (restrito por pacote) e ações `OpenUniversalLink` do Bloks | `WA_SERVER_DRIVEN_UI.md` |
| Link de code-linking e nonce | `WA_LINKED_DEVICE_PAIRING.md` |
| `chat.whatsapp.com`, `call.whatsapp.com`, `event.whatsapp.com` | `WA_GROUPS_AND_COMMUNITIES.md`, `WA_CALL_LINKS.md`, `WA_EVENTS.md` |
| `profile/username`, `/username` | `WA_USERNAME.md` |
| `aimediainput`, `aivoice`, `ais/`, incognito | `WA_META_AI.md` |
| Link de convite de org | `WA_ORG_ACCOUNTS.md` |
| `stickerpack/` e providers de stickers | `WA_STICKERS.md` |

---

## 10. Notas / limites

Apenas análise estática (manifest e smali do apktool das árvores consumer e Business 2.27.2.2, mais pesquisa do research archive das 2.26.35.2, 2.26.35.8 e 2.26.49.6). Nenhum link foi resolvido em um dispositivo e nenhum tráfego foi interceptado; toda afirmação de "alcançável" é `inferred` a partir do formato dos filtros e do fluxo de controle. Rechecado para este relatório na 2.27.2.2 (parse do manifest): contagens de filtros, conjuntos de esquema/host, filtros de alias e activity, contagens de componentes exportados, flag debuggable, ações de redirect, presença dos componentes de bridge e Orbit. Todo o resto das seções 4, 6, 7 e 8 vem da pesquisa de smali 2.27.2.2 do research archive e não foi relido.

Desconhecido ou não verificado:

| # | Item |
|---|------|
| 1 | O research archive diz 57 hosts `whatsapp://` distintos; o parse do manifest aqui dá 56. A causa da diferença de um não foi determinada |
| 2 | O catálogo por rota (seção 5) é da 2.26.35.2; 174 diretas / 5 rotas de parser não reexecutadas na 2.27.2.2 nem no Business, então adições, remoções e mudanças de gate são desconhecidas |
| 3 | Código e nome da flag que controla o resolvedor "DFA" |
| 4 | Handler e gate para códigos além de 276 (hatch, caravan, vpc, incognito, subscriptions) |
| 5 | Gates de `caravan`, `vpc`, `consent`, `org`, `wamo`, `incognito`, hosts `s`/`r` além dos nomes de reject reason |
| 6 | Emissor de `com.whatsapp.DEEP_LINK_REDIRECT` / `com.whatsapp.w4b.DEEP_LINK_REDIRECT` (a string não é constante smali) |
| 7 | Consumidor do mapa de variantes do bug-bash no leitor de AB-props (usuários de `X/JLQ` não rastreados) |
| 8 | Se `https://wa.me/bugbash` resolve como descrito (inferred pela lista de `pathPattern`, não executado) |
| 9 | Significado de `whatsapp-plus` em `X/Hsh` e se `wa.me/qr/` ainda existe no parser (nenhuma string `wa.me/qr` encontrada em `X/Hsh`; presente na 2.26.49.6) |
| 10 | Nomes de AB-props para 38033, 45252, 45268, 42608 (fora do catálogo da 2.26.35.8); 1777, 4560, 26387 são nomes herdados de um build mais antigo |
| 11 | Gates de lançamento para diagnósticos de dogfooder, activities de debug de managed-account, widgets habilitados em runtime, receiver UPI, activity de export para iOS |
| 12 | Caminhos de URI dos providers de family-app e nomes parciais de métodos do provider Orbit não enumerados |
| 13 | Componentes de `registerReceiver` dinâmico não enumerados; tratamento de códigos de discador em libs nativas não pesquisado |
| 14 | Handlers do Business verificados apenas por presença de string e diff de manifest, não lidos por handler |
| 15 | Se o atributo autoVerify de `whatsapp://consent` tem algum efeito em esquema customizado (inferred nenhum) |

Os ids ofuscados neste relatório (`X/Hsh`, `X/JRS`, `X/Eic`, `X/JNg`, `X/JLQ`, ...) valem apenas para a 2.27.2.2; ids mais antigos são marcados com a versão e precisam ser re-resolvidos por string para qualquer outro build.
