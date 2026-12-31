<!-- src-sha1: cb0828677072a707f8afccf9a6ce80d85956eb57 -->
# Scripts do Navegador In-App do WhatsApp — Full RE Report
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
**Escopo:** Os assets JavaScript `iabjs_*` que o WhatsApp Android injeta no seu navegador in-app embutido (WebView): inventário por build, comportamento de cada script, a ponte JS unificada e seu nonce, classes nativas de injeção/consumo, detecção de formulários de login e campos de pagamento, telemetria, tratamento de URL/origem, propriedades de segurança e questões em aberto

---

## 1. Visão geral

Quando o usuário toca em um link em uma conversa, o WhatsApp pode abri-lo em um WebView embutido em vez do navegador do SO. Um WebView que hospeda uma página comum não tem canal de volta para o app host, então o WhatsApp distribui JavaScript próprio como recursos brutos (`res/raw/iabjs_*`, sem extensão de arquivo) e o injeta na página. Os scripts adicionam três coisas: uma ponte de mensagens página-para-nativo, ganchos de autofill / credential-manager (formulários de login, campos de pagamento, OTP, idioma) e telemetria de carregamento de página. A mesma família existe no iOS (`window.webkit.messageHandlers`); aqui só foi analisado o lado Android.

| Item | Valor | Tier |
|------|-------|------|
| Assets | 16 recursos brutos `iabjs_*` no consumer 2.27.2.2, 11 no Business 2.27.2.2 | `found` |
| Business vs consumer | Todos os 11 arquivos do Business são byte a byte idênticos às cópias do consumer (`cmp`); 5 arquivos de autofill exclusivos do consumer | `found` |
| Estilo dos scripts | Minificados, identificadores não renomeados (nomes legíveis em inglês); `//# sourceURL=iabjs://<name>` é anexado pelo código nativo na injeção, não está presente no recurso bruto | `found` |
| Transporte | Um objeto de ponte unificada `iabjs_unified_bridge` (JSON `{method, payload, nonce}`), mais um objeto legado `addJavascriptInterface` para o logger de desempenho | `found` |
| Entrada no lado da página | `window.__call_iabjs_unified_bridge(method, nonce, payload)` e `window.__call_iabjs_unified_bridge_tagged(...)` | `found` |
| Autenticação das chamadas | Nonce por página comparado no lado nativo; divergência é registrada como `invalid_nonce` e descartada | `found` |
| Activities host | `com.whatsapp.iab.IABWebCoreActivity`, `com.whatsapp.iab.watchandbrowse.WatchAndBrowseActivity`, `com.whatsapp.webview.ui.WaInAppBrowsingActivity` (`exported="false"`), `com.whatsapp.waffle.accountlinking.wfal.FxWaInAppBrowserActivity` (`exported="false"`) | `found` |
| Teste em runtime | Nenhum. Nenhum WebView foi carregado e nenhum tráfego foi capturado; tudo é leitura estática de assets brutos e smali | n/a |

Pontos decisivos:

- O canal página-para-nativo carrega metadados estruturais e sinais de eventos (tipos de campo encontrados, eventos de foco/submit, tempos). Duas exceções carregam dados: `iabjs_autofill_payment_detection` envia os valores dos campos de cartão classificados no submit do formulário (seção 6.3), e `iabjs_autofill_form_detection` envia ids de campo e tags `autocomplete` (seção 6.2).
- O tráfego nativo-para-página é código injetado (`evaluateJavascript`) mais chamadas a globais que os scripts definem (`window.__autofillFillFields`, `window._AutofillCallbackHandler`); scripts do tipo function-expression (`otp_autofill`, `global_privacy_control`) recebem o argumento do nativo.
- 19 dos 35 nomes `sourceURL=iabjs://` no smali não têm corpo bruto no APK (seção 8); seu comportamento é desconhecido e não deve ser deduzido a partir dos nomes.

Relatórios relacionados: o resumo curto de iabjs e a política de host do `SecureWebView` do WebView separado do WhatsApp Flows estão em `WA_SERVER_DRIVEN_UI.md` (seção 5.3 e as seções da ponte do Flows); este relatório é o tratamento completo e substitui a tabela de iabjs de lá para 2.27.2.2. As prefs do WebView no dispositivo estão listadas em `WA_LOCAL_STORAGE.md`. A ação Bloks `bk.fx.action.OpenURLInIAB` (seção 3 de `WA_SERVER_DRIVEN_UI.md`) é uma rota orientada pelo servidor para o mesmo navegador in-app.

---

## 2. Inventário e histórico de versões

Os tamanhos são bytes do recurso bruto. Versões de evidência: 2.26.34.4 (estudo original do research archive), 2.26.49.6 (reverificação), 2.27.2.2 (árvores apktool consumer + Business, arquivos lidos aqui).

| Script (prefixo `iabjs_`) | 2.26.34.4 | 2.26.49.6 | 2.27.2.2 consumer | 2.27.2.2 Business | Tier |
|---------------------------|-----------|-----------|-------------------|-------------------|------|
| `iabjs_bridge_init` (arquivo `iabjs_iabjs_bridge_init`) | 433 | alterado | 1349 | presente | `found` |
| `iabjs_register_proxy` | 201 | presente | 208 | presente | `found` |
| `iabjs_request_idle_callback` | 219 | presente | 377 | presente | `found` |
| `detect_login_forms` | 14862 | alterado | 17267 | presente | `found` |
| `navigation_performance_logger_android` | 18893 | alterado | 21828 | presente | `found` |
| `navigation_timing_logger_new` | 2089 | alterado | 2646 | presente | `found` |
| `contentful_paint_logger` | 2529 | alterado | 3437 | presente | `found` |
| `web_vital_reporter` | 561 | alterado | 1427 | presente | `found` |
| `theme_color` | 569 | alterado | 1652 | presente | `found` |
| `autofill_form_detection` | 1087 | alterado | 1107 | ausente | `found` |
| `autofill_form_fill` | 453 | alterado | 473 | ausente | `found` |
| `autofill_execute_callback` | n/a | novo | 89 | ausente | `found` |
| `autofill_language_detect` | n/a | novo | 778 | ausente | `found` |
| `autofill_payment_detection` | n/a | novo | 2328 | ausente | `found` |
| `otp_autofill` | n/a | novo | 282 | presente | `found` |
| `global_privacy_control` | n/a | n/a | 236 | presente | `found` |

- 2.26.34.4: 11 scripts, byte a byte idênticos entre o consumer 2.26.34.4 e o Business 2.26.33.74 (`found`, `diff`).
- 2.26.49.6: 15 consumer / 10 Business; os 10 compartilhados eram idênticos; 4 scripts novos no consumer (`found`, reverificação do research archive, não relido aqui).
- 2.27.2.2: 16 consumer / 11 Business. A única adição é `global_privacy_control`; o Business o inclui e também `otp_autofill`, então o conjunto exclusivo do consumer são os cinco scripts de autofill (`found`, `ls` + `cmp`).
- As mudanças de tamanho por coluna de 34.4 até 2.27.2.2 significam que todo script mais antigo foi reescrito pelo menos uma vez; as cópias originais de 34.4 no research archive (`research/2.26.34.4/`) portanto não são o código atual.

---

## 3. Ponte unificada

### 3.1 Lado da página (`iabjs_bridge_init`, 2.27.2.2, `found`)

| Elemento | Comportamento |
|----------|---------------|
| `window.__iabjs_unified_bridge_nonce` | Recebe o literal `"%s"` no recurso bruto; o código nativo substitui pelo nonce por página antes da injeção |
| `window.__iabjs.documentId` | Objeto de namespace criado se ausente; `documentId` é `crypto.randomUUID()` quando disponível, senão um fallback em formato v4 com `Math.random()` |
| `window.__call_iabjs_unified_bridge(method, nonce, payload)` | Se `window.iabjs_unified_bridge` existe: `postMessage(JSON.stringify({method, payload, nonce}))`, retorna true. Senão recorre a `window.webkit.messageHandlers[method].postMessage(payload)` (caminho iOS, sem nonce) |
| `window.__call_iabjs_unified_bridge_tagged(...)` | Igual, mas antes adiciona `documentId` a payloads de objeto que não sejam array |

Quais scripts usam a chamada tagged (2.27.2.2, `found`): `contentful_paint_logger`, `navigation_timing_logger_new` (`DCL`), `iabjs_register_proxy`. Sem tag: `request_idle_callback`, `autofill_language_detect`, `autofill_payment_detection`, `autofill_form_detection`, `detect_login_forms`.

### 3.2 Catálogo de canais (página para nativo)

| Nome do método / handler | Mecanismo | Script | Payload | Tier |
|--------------------------|-----------|--------|---------|------|
| `iabjs_register_proxy` | ponte unificada (tagged) | `iabjs_register_proxy` | `{}` (+ `documentId`); protegido pela presença de `__call_iabjs_unified_bridge` e do nonce | `found` |
| `iabjs_idle_callback` | ponte unificada | `iabjs_request_idle_callback` | `{}`; ignorado em iframes; `requestIdleCallback` (timeout 2000 ms) ou `setTimeout(0)` | `found` |
| `IABAPMJSHandler` | ponte unificada | `detect_login_forms` (Android) | `{type: login_form_detected \| login_form_field_detected \| login_form_field_focused \| login_submit_button_clicked, fieldType?}` | `found` |
| `ucmLoginFormsLogger` | `messageHandlers` do iOS | `detect_login_forms` (iOS) | mesmos eventos | `found` (script), sem consumidor Android |
| `requestAutoFill` | ponte unificada | `autofill_form_detection`, `autofill_payment_detection` | `{selectedAutoCompleteTag, fieldId, eventType}` | `found` |
| `notifyAutofillFocusoutEventV2` | ponte unificada | `autofill_form_detection` | `{fieldId}` | `found` |
| `formSubmitted` | ponte unificada | `autofill_form_detection` (`{}`), `autofill_payment_detection` (`{fields:[{autocomplete,value}]}`) | ver seções 6.2, 6.3 | `found` |
| `languageDetermined` | ponte unificada ou handler iOS de mesmo nome | `autofill_language_detect` | `{languageCode}` | `found` |
| `DCL` | ponte unificada (tagged) | `navigation_timing_logger_new` | `{type:"FBNavDomContentLoaded", value, documentId}` | `found` |
| `ContentfulPaintLogger` | ponte unificada (tagged), condicionada a `window.webkit` | `contentful_paint_logger` | `{fcp}` / `{lcp}` / `{inp}` | `found` |
| `navigationPerformanceLoggerJavascriptInterface` | objeto `addJavascriptInterface`, `.postMessage(encodedObject)` | `navigation_performance_logger_android` | telemetria JSON (seção 7) | `found` |
| nenhum (só console) | prefixo `console.log` `FBNav...` | `web_vital_reporter`, restante de `navigation_timing_logger_new` | n/a | `found` |

### 3.3 Nativo para página

| Script | Forma | Como o nativo o aciona | Tier |
|--------|-------|------------------------|------|
| `theme_color` | Avalia para um valor | `evaluateJavascript(source, callback)` lê de volta `#RRGGBB` (padrão `#FFFFFF`; faixa de alfa do rgba validada) | `found` (injetor 2.26.34.4 `C43851K1q`; script relido em 2.27.2.2) |
| `autofill_form_fill` | Define `window.__autofillFillFields(fields)` uma vez | O nativo o chama com `[{k,v}]`; cada `v` vai para o primeiro elemento `[autocomplete*="<k>"]`, depois eventos sintéticos `input` e `change` | `found` |
| `otp_autofill` | Function expression `(function(otp){...})` | O nativo a aplica a uma string OTP; dá foco em `input[autocomplete="one-time-code"]`, define o valor, dispara `input` e `change` | `found` |
| `autofill_execute_callback` | `window._AutofillCallbackHandler(!0,"%s","%s","%s")` se o handler estiver definido | Três slots de template substituídos pelo nativo; semântica dos slots não rastreada | `found` (script), slots `unknown` |
| `global_privacy_control` | Function expression `(function(enabled){...})` | Define `navigator.globalPrivacyControl = enabled` como não gravável e não configurável, a menos que já seja `true` ou já seja igual a `enabled`; erros engolidos | `found` |

`autofill_form_fill` e `otp_autofill` não têm verificação de origem própria: qualquer coisa que o DOM da própria página contenha é um alvo válido (`found`, texto do script).

---

## 4. Lado nativo (ids de classe 2.27.2.2)

Os ids rotacionam a cada build; só as strings e o comportamento se mantêm. Ids de 2.27.2.2 abaixo, encontrados em `smali_classes14/X`, `smali_classes15/X`, `smali_classes16/X` e `com/whatsapp/iab/`.

| Papel | Classe (2.27.2.2) | Evidência | Tier |
|-------|-------------------|-----------|------|
| Registra o listener da ponte | `X/TKL` | `addWebMessageListener("iabjs_unified_bridge", origins, listener, ...)` e `removeWebMessageListener`, via a fronteira da support library | `found` |
| Remove a interface legada | `X/UEc` | `removeJavascriptInterface("iabjs_unified_bridge")` | `found` |
| Registro legado, injeção de bridge-init e register-proxy, criação do nonce | `X/Txm` | `addJavascriptInterface`, `sourceURL=iabjs://iabjs_bridge_init` e `iabjs_register_proxy`; nonce construído a partir de `W09.A00()` (`UUID.randomUUID()` dentro de uma permissão de leitura de disco do StrictMode) `.toString()`; caminho de erro `nonceScriptString_is_null` | `found` |
| Despachante de mensagens da ponte | `X/TRM` | Faz parse do JSON, lê `nonce` via `optString`, equals null-safe contra o campo armazenado `A07`; correspondência com `A07` não nulo, então `method` (`getString`) e `payload` (`getJSONObject`); senão anota `invalid_nonce` | `found` |
| Consumidor do idle callback | `X/TI0` | literal `iabjs_idle_callback` | `found` |
| Objeto de interface de desempenho | `X/TIq` (construído por `X/UGB` case `0x14`, repassado via `X/Sy7` campo `A06` para `X/Rxm`) | métodos `@JavascriptInterface` `enableLoafReporting()` e `enableSubresourceLogging()` retornam constante 0 | `found` |
| Registro da interface de desempenho | `X/Rxm` | `addJavascriptInterface(obj, "navigationPerformanceLoggerJavascriptInterface")` | `found` |
| Registro de `IABAPMJSHandler` | `com/whatsapp/iab/IABWebCoreActivity` | string do handler presente | `found` |
| Injetor de `global_privacy_control` | `X/UGF` | lê o recurso bruto, envolve como `(` + arg + `)`, anexa `sourceURL=iabjs://global_privacy_control`, registra via `X/TKL.A01` com conjunto de origens `{"*"}` (`Collections.singleton`) | `found` |
| Referência ao recurso `otp_autofill` | `X/LmI` | id bruto referenciado | `found` |
| Referência a `autofill_execute_callback`; strings `requestAutoFill` / `formSubmitted` | `X/TRh`; `X/TRh`, `X/Tkf`, `X/UIe` | strings presentes; tratamento não lido | `found` (strings), tratamento `unknown` |

Builds anteriores (ids de classe, 2.26.34.4, `found`): injetor `C43125Jkh` (lê o recurso bruto, anexa `sourceURL`, `addJavascriptInterface`), `L34` (`addWebMessageListener`/`removeJavascriptInterface`), `L8J` (comparação de string em `iabjs_register_proxy`), `C46260L4s` (idle callback), `C43851K1q` (theme color). Em 2.26.49.6 o código da ponte migrou para `smali_classes11/X/Lbb`, `MFB`, `Ma9` (`found`, research archive). No build consumer 2.26.41.6 os equivalentes do despachante eram `HJY.A05`, `RunnableC40709HoJ`, `C39590HNn` (`found`, `WA_SERVER_DRIVEN_UI.md`, onde são descritos adicionalmente como registrando no mundo JS isolado `iab_js` quando a support library permite; esse nome de mundo não foi relido em 2.27.2.2, então é mantido como `found` apenas em 2.26.41.6).

Strings sem nenhum hit nativo em `smali*` (2.27.2.2): `ucmLoginFormsLogger` (handler iOS, esperado), `ContentfulPaintLogger` (o script também é condicionado ao iOS). `found` (`rg`, ausência significando apenas que não há literal).

### 4.1 Fluxo de injeção (2.27.2.2)

| Passo | O que acontece | Tier |
|-------|----------------|------|
| 1 | O nativo cria o nonce (string UUID aleatória) e o substitui no `"%s"` de `iabjs_bridge_init` (ponto de substituição não rastreado) | `found` criação, `unknown` substituição |
| 2 | `bridge_init` injetado com `sourceURL=iabjs://iabjs_bridge_init`; define `__call_iabjs_unified_bridge[_tagged]`, `__iabjs.documentId` | `found` |
| 3 | Objeto de ponte `iabjs_unified_bridge` registrado com `addWebMessageListener` (preferido) ou `addJavascriptInterface` (fallback) | `found` |
| 4 | `iabjs_register_proxy` dispara `iabjs_register_proxy` (tagged, `{}`); `X/TRM` compara o nome do método | `found` |
| 5 | Scripts de funcionalidade injetados com seu próprio `sourceURL`; o JS da página e o nativo trocam eventos como na seção 3 | `found` |

---

## 5. Propriedades de segurança

| Propriedade | Observação | Tier |
|-------------|------------|------|
| Autenticação página-para-nativo | Nonce em todo envelope da ponte unificada, comparado em `X/TRM`; nonce inválido é descartado e anotado como `invalid_nonce` | `found` |
| Origem do nonce | UUID aleatório (`UUID.randomUUID()` em `X/W09`) por injeção de página | `found` (criação), força como segredo inadivinhável `inferred` |
| Exposição do nonce | O nonce é um global JS (`window.__iabjs_unified_bridge_nonce`) legível por qualquer script rodando no mesmo mundo JS; se o mundo da ponte é isolado dos scripts da própria página em 2.27.2.2 não foi relido | `inferred` / `unknown` |
| Caminho iOS | `messageHandlers[method].postMessage(payload)`: sem nonce no fio | `found` (script) |
| Filtro de origem em `addWebMessageListener` | O nativo passa um conjunto de origens fornecido pelo chamador; para `global_privacy_control` é `{"*"}`; para a ponte em si o conjunto não foi rastreado | `found` (GPC), `unknown` (ponte) |
| Fallback legado | O objeto `addJavascriptInterface` é exposto a todos os frames do WebView; não há filtro por origem (comportamento da plataforma) | `inferred` |
| Despacho de método | Comparação simples de string / busca no listener por método, não uma tabela assinada ou tipada | `found` (2.26.34.4 `L8J`, 2.27.2.2 `X/TRM`) |
| Exportação das activities host | `WaInAppBrowsingActivity` e `FxWaInAppBrowserActivity` definem `exported="false"`; `IABWebCoreActivity` e `WatchAndBrowseActivity` não declaram `exported` nem intent filter (o manifest é da era `targetSdkVersion` 36, então não exportadas por padrão) | `found` (manifest), comportamento padrão `inferred` |
| Escopo entre frames | `iabjs_request_idle_callback` retorna cedo quando `window.self !== window.top`; `detect_login_forms` roda no documento em que é injetado | `found` |
| Marcadores `iabjs_*` | Os scripts se marcam com `//# sourceURL=iabjs://...`; o logger de desempenho classifica a atribuição de long-animation-frame como `iab` por `IABJS_TSS_PATTERN` (`^iabjs://` ou `^https?://connect.facebook.(net\|com)/[locale/]promo.v2.js(\?\|$)`) | `found` |
| Sinal de privacidade | `global_privacy_control` define `navigator.globalPrivacyControl` para as páginas no navegador; qual valor o nativo passa (o literal `"true"` existe em `X/UGF`) e sob qual configuração não foi rastreado | `found` (mecanismo), `unknown` (seleção) |
| Hardening do WebView | A política de URL do `SecureWebView` (somente https, host ou subdomínio da URL de lançamento, acesso a file e content desligado) pertence ao WebView do WhatsApp Flows, não à família iab; as configurações de WebView das próprias activities iab não foram lidas aqui | ver `WA_SERVER_DRIVEN_UI.md`; configurações iab `unknown` |

---

## 6. Scripts de autofill e credenciais

### 6.1 Detecção de formulário de login (`iabjs_detect_login_forms`, 17267 B)

| Aspecto | Comportamento (strings de 2.27.2.2 reverificadas; heurísticas como lidas em 2.26.34.4) | Tier |
|---------|------------------------------------------------------------------------------------------|------|
| Chave de plataforma | `ON_IOS` seleciona o messageHandler `ucmLoginFormsLogger`; `ON_ANDROID = !ON_IOS` seleciona a ponte unificada `IABAPMJSHandler` | `found` |
| Loop de varredura | `MutationObserver` em `document.body`, throttle de 1000 ms (`THROTTLE_MS`), desiste após 30 varreduras sem progresso (`MAX_SCANS_WITHOUT_PROGRESS`) | `found` |
| Campos de e-mail / usuário | `input[type=email]`, inputs de texto / sem tipo cujo `name`, `id`, `autocomplete`, `aria-label`, `placeholder` contenham `email`, `user`, `login` (seletores de substring), `autocomplete="username"`, `input[type=tel][autocomplete=username]` | `found` |
| Campos equivalentes a senha | `input[type=password]`, `autocomplete` em `current-password`, `new-password`, `one-time-code` | `found` |
| Filtro de falso positivo | `isLikelyNewsletterOrSubscription`: texto de newsletter / cupom / promo sem texto de login rejeita o campo; formulário de input único sem senha e sem contexto de login é rejeitado | `found` |
| Botão de submit | `isValidLoginSubmitButton`: lista de seletores (`submit`, `login`, `signin`, `signup`, `register`, `continue`, `next`), excluído quando aparecem tokens de carrossel / carrinho / fechar-modal ou texto de loja; botões que não são `type=submit` precisam de texto de login ou do mesmo formulário do campo detectado | `found` |
| Visibilidade | Campo de tamanho zero é rejeitado se ele ou um ancestral (10 níveis) é `display:none` ou `visibility:hidden` | `found` |
| iframe do Shop Pay | `iframe[id*='shop-pay-login-iframe']` (`detectShopPayLoginIframe`, só Android) dispara `login_form_detected` diretamente | `found` |
| Eventos | `login_form_field_detected {fieldType: "email_or_userid" \| "password"}`, `login_form_detected {}`, `login_form_field_focused {fieldType}`, `login_submit_button_clicked {}` (no `submit` do formulário) | `found` |
| Dados enviados | Apenas tipos de campo e sinais de eventos; nenhum valor digitado e nenhum conteúdo da página | `found` |
| Consumidor nativo / UI | Apenas o registro de `IABAPMJSHandler` em `IABWebCoreActivity` localizado; se os eventos acionam uma UI de credential-manager não foi rastreado | `unknown` |

### 6.2 Ganchos genéricos de autofill (`iabjs_autofill_form_detection`, `iabjs_autofill_form_fill`)

| Item | Comportamento | Tier |
|------|---------------|------|
| Listeners | `focusin`, `focusout`, `click`, `submit` na fase de captura; protegido por `window.__autofillListenersAttached` | `found` |
| Elementos elegíveis | `INPUT`, `TEXTAREA`, `SELECT`, tipo diferente de `hidden`/`submit`/`button` | `found` |
| `requestAutoFill` | Enviado em `focusin` / `click` apenas quando o campo está vazio: `{selectedAutoCompleteTag, fieldId, eventType}` (`fieldId` = id, senão name) | `found` |
| `notifyAutofillFocusoutEventV2` | `{fieldId}` | `found` |
| `formSubmitted` | `{}` em qualquer submit de formulário | `found` |
| Preenchimento | `autofill_form_fill`: define `value` da primeira correspondência `[autocomplete*="<k>"]`, dispara `input` e `change` | `found` |
| Tratamento nativo | strings `requestAutoFill` / `formSubmitted` em `X/TRh`, `X/Tkf`, `X/UIe`; comportamento não rastreado; em 2.26.34.4 `requestAutoFill` aparecia em `L2M` / `C46100Kyw` | `found` (strings), tratamento `unknown` |

### 6.3 Campos de pagamento (`iabjs_autofill_payment_detection`, 2328 B, novo em 2.26.49.6)

| Item | Comportamento | Tier |
|------|---------------|------|
| Tags | `cc-csc`, `cc-exp-month`, `cc-exp-year`, `cc-exp`, `cc-name`, `cc-number`, classificadas por token `autocomplete` explícito (qualquer token `cc-*`, `on`/`off` ignorados) ou por regex sobre `name` + `id` + `placeholder` + `aria-label` | `found` |
| Inputs elegíveis | `INPUT` com tipo em `text`, `tel`, `number`, vazio; ou `SELECT` | `found` |
| Sinal em nível de campo | `requestAutoFill {selectedAutoCompleteTag: <cc-tag>, fieldId, eventType}` em `focusin` e `click` | `found` |
| No submit | `formSubmitted {fields: [{autocomplete: <cc-tag>, value: <field value>}]}` para todo campo classificado e não vazio do formulário submetido | `found` |
| Consequência | Os valores de número do cartão, validade, CVC e nome saem da página em direção ao código nativo quando um formulário é submetido no navegador in-app. A primeira versão que carrega esse comportamento é desconhecida (2.26.49.6 não rediffada) | `found` (2.27.2.2), `unknown` (49.6) |
| Uso nativo | Para onde vai `formSubmitted` com `fields` (armazenamento, UI, rede): não rastreado | `unknown` |

### 6.4 Scripts menores

| Script | Comportamento | Tier |
|--------|---------------|------|
| `autofill_language_detect` | Idioma da página a partir de `document.documentElement.lang`, depois `meta[http-equiv=Content-Language]`, depois `html[lang]`; enviado como `languageDetermined {languageCode}` via handler iOS ou ponte unificada | `found` |
| `otp_autofill` | Preenchimento de OTP nativo-para-página no primeiro `input[autocomplete=one-time-code]`; sem verificação de origem | `found` |

---

## 7. Scripts de telemetria

| Script | O que mede | Destino | Tier |
|--------|------------|---------|------|
| `navigation_performance_logger_android` (21828 B) | Navigation timing, FCP, LCP (`largestContentfulPaintData`), INP/event timing (`event`, `firstEventMessage`), long tasks (`longtask`), paint (`paint`, `paintData`), long-animation-frame (LoAF) com atribuição por script (`iab` vs `publisher` vs `third_party`), subresource timing com hash SHA-256 (`crypto.subtle.digest`), profundidade de scroll, contagem de cliques, page-show / before-unload | `navigationPerformanceLoggerJavascriptInterface.postMessage(encodedObject)` | `found` (strings, 2.27.2.2); detalhe das métricas `found` em 2.26.34.4 |
| `navigation_timing_logger_new` | `FBNavDomContentLoaded`, `FBNavResponseStart`, `FBNavResponseEnd`, `FBNavLoadEventEnd`, `FBNavAmpDetect`, `FBNavStatusCode` | Apenas `FBNavDomContentLoaded` é postado (`DCL`, tagged); o resto vai para `console.log`, sufixo `:<documentId>` | `found` |
| `contentful_paint_logger` | FCP, LCP, INP | As três chamadas de ponte exigem `window.webkit`; o caminho Android apenas faz `console.log` de `FBNavFirstContentfulPaint` / `FBNavLargestContentfulPaint` | `found` |
| `web_vital_reporter` | INP | `console.log("FBNav" + "INP:" + value + ":" + documentId)`, sem ponte | `found` |

Condicionamento em 2.27.2.2 (`found`): o script de desempenho primeiro exige que `iface.enableLoafReporting()` e `iface.enableSubresourceLogging()` sejam truthy. O objeto registrado em `navigationPerformanceLoggerJavascriptInterface` (`X/TIq`) retorna false constante para ambos, então o registro de LoAF e de hash de subrecursos está estaticamente desligado neste caminho de registro. Outras implementações da interface e se o gate existia em 2.26.49.6 são desconhecidos. Se algum outro bloco de métricas (navigation timing, scroll, contagem de cliques) é condicionado não foi lido.

`detect_login_forms` e os scripts de autofill leem estado do DOM; os scripts de telemetria leem entradas de `performance` / `PerformanceObserver`. Que os scripts não contêm chamada própria a `fetch`, `XMLHttpRequest`, `sendBeacon` ou WebSocket não foi verificado com grep em 2.27.2.2 (`unknown`, item em aberto 14).

---

## 8. Scripts sem corpo

O smali em 2.27.2.2 rende 35 strings `sourceURL=iabjs://<name>` distintas; 16 correspondem a arquivos brutos (`bridge_init`, `register_proxy`, `request_idle_callback` correspondem a `iabjs_iabjs_*`), 19 não (`found`, `rg -o` sobre `smali*`). A contagem de 19 nomes sem corpo também foi relatada para 2.26.49.6 (research archive, não rederivada).

| Grupo de nomes sem corpo | Nomes visíveis | Tier |
|--------------------------|----------------|------|
| Scripts de estilo over-the-air | `readability`, `reader mode`, `info hub`, `bookmark`, `AI-agent context`, `form_selector_extraction_ota` (conjunto `_ota`) | nomes `found`; corpos e entrega `unknown` |
| Gravadores / logging | `session_replay_recorder`, `qr_code_logging` | nomes `found`; corpos `unknown` |
| Promo | `promo_v2` (também correspondido por `IABJS_TSS_PATTERN`) | nome `found`; corpo `unknown` |

O comportamento desses scripts não deve ser inferido a partir dos nomes. Se são baixados, empacotados em outro lugar (assets fora de `res/raw`, strings no dex, um servidor) ou código morto não está resolvido. O sufixo `_ota` é apenas uma dica de nomenclatura (`inferred`).

---

## 9. Diferenças entre versões (resumo)

| Tópico | 2.26.34.4 | 2.26.49.6 | 2.27.2.2 |
|--------|-----------|-----------|----------|
| Quantidade de scripts (consumer / Business) | 11 / 11 | 15 / 10 | 16 / 11 |
| Ponte | nonce, `__call_iabjs_unified_bridge` | + `documentId`, `_tagged` | igual, `bridge_init` 1349 B |
| Scripts exclusivos do consumer | nenhum | 5 scripts de autofill | os mesmos 5 |
| Envio de valores de pagamento | nenhum | script novo (comportamento de valores não diffado) | valores enviados em `formSubmitted` |
| Gating do logger de desempenho | não presente nas notas | desconhecido | gates `enableLoafReporting` / `enableSubresourceLogging`, constante false |
| Ids de classe nativos | `C43125Jkh`, `L34`, `L8J`, ... | `smali_classes11` (`X/Lbb`, `MFB`, `Ma9`, `LXe`, `MIF`) | `X/TKL`, `X/Txm`, `X/TRM`, `X/TI0`, `X/TIq`, `X/Rxm`, `X/UGF` |
| Global privacy control | nenhum | nenhum | `global_privacy_control` |

As três colunas são `found` na respectiva versão (evidência do research archive para 34.4 e 49.6; arquivos lidos para 2.27.2.2).

---

## 10. Notas / limites

- Somente estático. Nenhuma página do navegador in-app foi carregada, nenhuma chamada de ponte foi observada, nada é `tested`. `found` aqui significa lido em recursos brutos, manifest ou smali; não significa que o comportamento foi exercitado.
- Os ids de classe ofuscados (`X/TKL`, `X/Txm`, `X/TRM`, ...) são ids de 2.27.2.2 e rotacionam por build; os ids de 2.26.34.4 e 2.26.49.6 permanecem marcados com suas versões.
- A evidência do research archive em 2.26.34.4 (11 cópias de scripts armazenadas em `research/2.26.34.4/`) e em 2.26.49.6 (reverificação, sem árvore local) foi reutilizada, não relida, para todas as heurísticas não listadas como reverificadas em 2.27.2.2 (heurísticas de formulário de login, lista de métricas de desempenho).
- Reverificado em 2.27.2.2 lendo arquivos aqui: inventário e tamanhos dos recursos brutos (consumer e Business), conjunto de arquivos Business-vs-consumer, `bridge_init`, `register_proxy`, `request_idle_callback`, `autofill_*`, `otp_autofill`, `global_privacy_control`, declarações de activities do manifest, lista de hits de `iabjs_unified_bridge` no smali, presença de strings-chave em `detect_login_forms` e no logger de desempenho. Os detalhes de smali de `X/TKL`, `X/Txm`, `X/TRM`, `X/TIq`, `X/UGF`, `X/W09` vêm da reverificação 2.27.2.2 do research archive (não relidos nesta passada).
- Este relatório não cobre o cliente iOS, o WebView do WhatsApp Flows nem os componentes `WebView` do Bloks (estes estão em `WA_SERVER_DRIVEN_UI.md`).

Itens em aberto (`unknown`):

| # | Item |
|---|------|
| 1 | Onde o nonce é substituído no template `%s`, e o tempo de vida do nonce (por página, por navegação, por sessão) |
| 2 | Conjunto de origens permitidas passado a `addWebMessageListener` para `iabjs_unified_bridge` (só `{"*"}` para `global_privacy_control` é conhecido) |
| 3 | Se o listener da ponte roda em um mundo JS isolado em 2.27.2.2 (mundo isolado `iab_js` encontrado em 2.26.41.6) e, portanto, se scripts da página podem ler o nonce |
| 4 | Tratamento nativo de `requestAutoFill`, `formSubmitted` (`X/TRh`, `X/Tkf`, `X/UIe`) e dos eventos de login-form de `IABAPMJSHandler`; se resulta em uma UI de credential-manager ou autofill |
| 5 | Para onde vão os valores dos campos de cartão de `autofill_payment_detection` após `formSubmitted` |
| 6 | Se `iabjs_autofill_payment_detection` enviava valores de campos em 2.26.49.6 |
| 7 | O que seleciona o valor `"true"` para `global_privacy_control` em `X/UGF`, e qual configuração do usuário o controla |
| 8 | Se `X/TIq` é a única implementação da interface de desempenho, e se o gate de LoAF / subrecursos existia em 2.26.49.6 |
| 9 | Corpos e entrega dos 19 nomes `sourceURL=iabjs://` sem corpo (seção 8) |
| 10 | Significado dos três slots de template de `autofill_execute_callback` |
| 11 | Configurações de WebView das activities iab (JavaScript, acesso a arquivos, allowlist de URL, `shouldOverrideUrlLoading`, safe-browsing); não lidas aqui, portanto nenhuma allowlist de URL para o navegador in-app está documentada |
| 12 | `X/R3A` e `X/HZA` também contêm `invalid_nonce`; sua relação com `X/TRM` |
| 13 | Ligação nativa no iOS dos nomes de `messageHandlers` |
| 14 | Se os scripts contêm alguma primitiva de rede própria (não verificada com grep em 2.27.2.2) |

Contagem de itens desconhecidos ou não verificados neste relatório: 14.
