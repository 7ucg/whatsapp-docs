<!-- src-sha1: 17ee6017db300fcb716e98ab1405360449dbd38b -->
# WhatsApp Clientes e Mods de Terceiros — Full RE Report
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
**Escopo:** comparação em nível de análise de três artefatos de terceiros que tocam o WhatsApp sem ser o app original — `zapo-js` (cliente de protocolo escrito do zero), WAEnhancer (`com.wmods.wppenhacer`, módulo de hooks Xposed/LSPosed) e FaWhatsApp (`com.fawhatsapp`, repack da família GBWhatsApp/YoWhatsApp) — o que cada um altera ou implementa, ao que se expõe em termos de detecção e qual código original do WhatsApp (2.27.2.2 consumer e Business) os observa ou ignora

---

## 1. Visão geral

São cobertos três tipos estruturalmente diferentes de software não oficial. Eles diferem em onde executam, qual camada do app original substituem e, portanto, no que o cliente original consegue observar sobre eles.

| Artefato | Tipo | Executa como | Código original do WhatsApp presente em runtime | Base de evidência |
|----------|------|--------------|--------------------------------------------------|-------------------|
| `zapo-js` (npm) | Implementação em TypeScript, escrita do zero, do protocolo multi-dispositivo do WhatsApp Web | Processo separado (Node/navegador); nunca executa código do WhatsApp | nenhum | snapshot de documentação de terceiros (2026-08-28), não é evidência do WhatsApp; afirmações de protocolo conferidas por amostragem na 2.27.2.2 |
| WAEnhancer / WPPEnhacer (`com.wmods.wppenhacer`) | Módulo Xposed/LSPosed | Dentro do processo `com.whatsapp` | todo ele (o módulo o instrumenta com hooks) | artefatos no dispositivo de uma instalação modificada (captura do data-root em 2026-08-28) + varreduras de ausência em builds originais |
| FaWhatsApp (`com.fawhatsapp`) | APK de cliente da família GB, reempacotado e com outra marca | Pacote próprio, assinatura própria | uma cópia modificada dele (repack) | análise estática de um arquivo APK (chamado `WhatsApp_2.26.28.78.apk`), jadx de DEX único + recursos do apktool |

Os níveis de evidência seguem o `IMPORTANT.md` do research archive: `found` (lido em código, recursos ou arquivos), `inferred` (derivado de `found`), `unknown`. Nada aqui foi `tested` em um servidor real. Tudo é estático.

Limite de escopo: este relatório compara os três artefatos. A mecânica da pilha de detecção do app original está em outros relatórios e é referenciada, não repetida:

| Tópico | Relatório |
|--------|-----------|
| probe `is_whatsapp_plus_user`, varredura de ausência de frameworks de hook, UI de banimento WFAC, superfície de ataque do WaEnhancer | [`WA_CLIENT_MOD_DETECTION.md`](WA_CLIENT_MOD_DETECTION.md) |
| Keystore attestation, Play Integrity, WASafe, autoverificação de assinatura, origem da instalação, §9 Baileys/clientes de protocolo | [`WA_CLIENT_INTEGRITY.md`](WA_CLIENT_INTEGRITY.md) |
| Handshake Noise do chatd, `ClientPayload`, `UserAgent`, portas | [`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) |
| Codec de binary node (stanza) | [`WA_BINARY_NODE_ENCODING.md`](WA_BINARY_NODE_ENCODING.md) |
| Pareamento no lado primário, `DeviceProps`, identidade ADV | [`WA_LINKED_DEVICE_PAIRING.md`](WA_LINKED_DEVICE_PAIRING.md) |
| Canal de sincronização de app-state | [`WA_APPSTATE_SYNC.md`](WA_APPSTATE_SYNC.md) |
| Catálogo de `doc_id` GraphQL/MEX | [`WA_GRAPHQL_MEX_IDS.md`](WA_GRAPHQL_MEX_IDS.md) |
| Tokens de privacidade (`tctoken`) | [`WA_TCTOKEN_CSTOKEN.md`](WA_TCTOKEN_CSTOKEN.md) |
| Máquina de estados de banimento | [`WA_BAN_SYSTEM_DEEP_EN.md`](WA_BAN_SYSTEM_DEEP_EN.md) |
| Quais arquivos no dispositivo são escritos por mods, não pelo app original | [`WA_LOCAL_STORAGE_CACHE_TELEMETRY.md`](WA_LOCAL_STORAGE_CACHE_TELEMETRY.md) §8.2, [`WA_LOCAL_STORAGE.md`](WA_LOCAL_STORAGE.md) |

Nenhum relatório existente cobre zapo-js ou FaWhatsApp. O WAEnhancer é coberto apenas como seção de superfície de ataque (`WA_CLIENT_MOD_DETECTION.md` §5); este relatório acrescenta a comparação entre artefatos e não re-deriva aquela seção.

### 1.1 Versões e tags

| Item | Versão | Observação |
|------|--------|------------|
| Builds originais verificados | 2.27.2.2 consumer (`com.whatsapp`) e Business (`com.whatsapp.w4b`) | greps de ausência/presença em `smali*`, `assets`, `res`, manifest (§6) |
| Evidência anterior do app original | 2.26.49.6, 2.26.41.6 | marcadas inline onde uma afirmação ou id de classe vem delas |
| docs do zapo-js | snapshot 2026-08-28, versão do pacote não registrada | `unknown` qual versão upstream; os docs dizem "1.0, semver" |
| Artefatos do WAEnhancer | capturados em um dispositivo com build da era 34.x (ver `WA_LOCAL_STORAGE_CACHE_TELEMETRY.md` §8.2) | a versão do próprio mod não foi registrada (`unknown`) |
| APK do FaWhatsApp | arquivo chamado `WhatsApp_2.26.28.78.apk`, base do mod "GBWhatsApp V34.00" segundo o próprio asset de créditos | o nome do arquivo é o único marcador de versão (`found`); nenhuma equivalência com build original é afirmada |

Os ids de classes obfuscadas rotacionam a cada build. Os ids abaixo trazem o build em que foram lidos.

---

## 2. Matriz de comparação

| Eixo | `zapo-js` | WAEnhancer | FaWhatsApp |
|------|-----------|------------|------------|
| Substitui o código original? | o cliente inteiro; APK original não envolvido | não; altera o comportamento do código original em runtime | sim; entrega uma cópia modificada sob pacote próprio |
| A camada Java/UI original executa? | não | sim, com hooks | sim, modificada, mais bibliotecas do mod |
| As libs nativas originais executam? | não | sim (intactas, `inferred`) | sim (embutidas), mais suas próprias `libsaleh.so` / `libabu9aleh.so` |
| Identidade do processo | não é o app | `com.whatsapp` | `com.fawhatsapp` |
| Assinatura do APK | n/a | assinatura original (Play), o módulo é um APK separado | reassinado (outro certificado, `inferred` a partir do repack) |
| Onde vive a lógica | biblioteca JS/TS | dex do módulo Xposed, resolução de classes em runtime | camadas Java do mod (GB/Yo/Abood/`abu9aleh`) + libs nativas stripped |
| O que altera | nada no WhatsApp; reimplementa o comportamento do cliente | tratamento de presença, revogação e confirmação de leitura, visibilidade de stanzas (§4.3) | recursos de UI/comportamento, rebranding, edição de chat apenas local (§5.3) |
| Estado local que adiciona | store plugável (SQL, Redis, Mongo, memória) | prefs, dois bancos SQLite, log de stanzas, diagnósticos de hooks no diretório de dados original | seu próprio diretório de dados; não examinado |
| Protocolo de rede | fala-o do zero (segundo seus docs) | o cliente original o fala; o mod pode alterar o que é enviado (caminhos com hook) | o cliente derivado do original o fala |
| Registro de número | nenhum (segundo os docs: apenas credenciais já pareadas) | original | derivado do original |
| Detecção no cliente original que pode observá-lo | nenhuma (nenhum código original executa) | apenas probes genéricos (§6) | apenas probes genéricos, mais diferenças de pacote/assinatura (§6) |
| Detecção de mod nomeado no original | nenhuma | nenhuma | nenhuma |

---

## 3. `zapo-js` — cliente de protocolo independente

Fonte: `Etc/zapo-comparison.md` no research archive, ele próprio um resumo da documentação do projeto de terceiros. O research archive o marca como não sendo evidência de engenharia reversa. Toda afirmação abaixo sobre o zapo é "segundo seus próprios docs" (`inferred` no máximo quanto ao WhatsApp; `unknown` quanto ao comportamento real).

### 3.1 O que é

| Item | Afirmação (segundo os próprios docs do zapo) |
|------|-----------------------------------------------|
| Origem | implementação em TypeScript escrita do zero; explicitamente não é wrapper nem fork do Baileys |
| Fonte de verdade declarada | o cliente WhatsApp Web desobfuscado; artefatos de schema protobuf / app-state / MEX gerados por um projeto externo de especificação |
| Alvo | cargas de bot/automação multi-sessão em alta escala; declara 1.0 e semver |
| Transporte | WebSocket (navegador/Node) ou TCP puro ("modo mobile") -> handshake estilo Noise `XX` (Curve25519, AES-GCM, SHA-256) -> codec binário de stanzas -> correlação de IQ por id de stanza -> E2E Signal |
| Modelo de identidade | companion multi-dispositivo; conecta apenas com credenciais já pareadas; sem registro de novo número |
| Endereçamento | prefere LID ao JID de número de telefone quando disponível |
| Reconexão | deixada ao chamador (igual ao Baileys) |

### 3.2 Arquitetura e diferenças em relação ao Baileys

| Aspecto | zapo-js | Baileys (para contraste) |
|---------|---------|--------------------------|
| Formato do cliente | `WaClient` fino (ciclo de vida, auth, eventos tipados) + coordenadores por domínio (`message`, `group`, `newsletter`, `presence`, `chat`, `privacy`, `profile`, `business`, `bot`, `email`, `status`, `broadcastList`, `auth`, `lowlevel`) | métodos de socket planos em um único objeto |
| Persistência | `createStore({ backends, providers })`; todo domínio (`auth`, `signal`, `preKey`, `session`, `identity`, `senderKey`, `appState`, `privacyToken`, opcionais `messages`/`threads`/`contacts`) deve ser atribuído explicitamente assim que existir um backend; `cacheLayer` LRU opcional; um único escritor por `sessionId` | objeto `AuthenticationState` (`creds` + key store), o chamador conecta `creds.update` |
| Backends | memória, SQLite, PostgreSQL, MySQL, Redis, MongoDB, `WaStoreBackend` customizado | arquivo/JSON ou customizado |
| Escopo de sessão | toda consulta ao store e o cliente delimitados por `sessionId` explícito (multi-tenant de primeira classe) | um único auth state por socket |
| Eventos | um evento tipado por assunto no cliente (`message`, `receipt`, `group`, `auth_qr`, `auth_paired`, ...) | um único emissor `ev` |
| API de envio | `client.message.send(to, content)`; o conteúdo é uma união discriminada por `type` ou um `Proto.IMessage` cru; atributos de stanza `type`/media-type/`polltype`/`event_type` resolvidos a partir do campo proto preenchido | convenção de formato por chave |
| Migração | pacote separado `wa-store-migrate` converte um snapshot `{ creds, keys }` do Baileys em snapshot de store do zapo; documentado como sem perdas para os domínios Signal, com avisos menores (apenas o último estado de sender-key é mantido; timestamps de privacy-token perdem precisão de subsegundo) | n/a |
| Registro de número | nenhum | suportado em forks de modo mobile |

Todas as linhas: `unknown` em relação ao WhatsApp (descrevem uma biblioteca, não o app). O comportamento do fork Baileys deste repositório está coberto em `WA_CLIENT_INTEGRITY.md` §9 e `WA_LINKED_DEVICE_PAIRING.md` §10.

### 3.3 Afirmações de protocolo conferidas com o original 2.27.2.2

Foram conferidos apenas os fatos do protocolo WhatsApp que o zapo repassa (presença de string/proto no build Android). A presença mostra que a constante é distribuída, não como é usada na rede.

| Afirmação do zapo | Resultado no original 2.27.2.2 | Tier | Relatório de detalhe |
|-------------------|--------------------------------|------|----------------------|
| Noise `XX` (Curve25519, AES-GCM, SHA-256) | literal `Noise_XX_25519_AESGCM_SHA256` em 1 arquivo smali (consumer) e 1 no Business (verificação própria) | `found` | [`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) |
| Codec de binary node com dicionário de tokens | codec presente: string de guarda `server to client stanza fragmentation not supported` em `smali/X/15j` (era `X/14Y` na 2.26.49.6); tabela de tokens não re-comparada | `found` (codec) / `unknown` (tabela) | [`WA_BINARY_NODE_ENCODING.md`](WA_BINARY_NODE_ENCODING.md) |
| Tipos de payload `msg` / `pkmsg` / `skmsg` | `"pkmsg"` em 10 e `"skmsg"` em 6 arquivos smali (contagem do research archive); lógica de fanout não relida | `found` (presença) | [`WA_MESSAGE_STANZA_EXTENSIONS.md`](WA_MESSAGE_STANZA_EXTENSIONS.md) |
| `deviceSentMessage` copia para os outros dispositivos próprios | campo presente no proto desobfuscado da 2.27.2.2 (um campo protobuf, não uma string smali) | `found` | |
| `addressing_mode` de grupo (PN vs LID) | `"addressing_mode"` em 15 arquivos smali; valores enviados por grupo não relidos | `found` (presença) / `unknown` (valores) | [`WA_GROUPS_AND_COMMUNITIES.md`](WA_GROUPS_AND_COMMUNITIES.md) |
| App-state é um canal separado, cifrado, com MAC e LT-hash | não reverificado na passada do zapo | `unknown` aqui; ver relatório | [`WA_APPSTATE_SYNC.md`](WA_APPSTATE_SYNC.md) |
| Mídia cifrada no cliente (AES-CBC + HMAC), enviada fora de banda | `AES/CBC/PKCS5Padding` em 17 arquivos smali; string de info da media key `WhatsApp Image Keys` em 1 arquivo; key schedule e HMAC não re-derivados | `found` (primitiva) / `unknown` (esquema) | [`WA_MEDIA_UPLOAD.md`](WA_MEDIA_UPLOAD.md) |
| Superfícies novas trafegam GraphQL-sobre-IQ (MEX) | literal `w:mex` em 1 arquivo smali; catálogo de doc_id mudou: 19 ops novas, 1 removida, 16 doc_ids rotacionados vs 2.26.49.6 | `found` | [`WA_GRAPHQL_MEX_IDS.md`](WA_GRAPHQL_MEX_IDS.md) |
| Atributos de stanza `polltype` / `event_type` | nomes presentes em 11 / 29 arquivos smali; lógica de mapeamento não relida | `found` (presença) | [`WA_POLLS.md`](WA_POLLS.md), [`WA_EVENTS.md`](WA_EVENTS.md) |
| Taxonomia de envio com mensagens de suporte (`pollUpdateMessage`, `eventMessage`, `eventResponseMessage`, `pinInChatMessage`, `keepInChatMessage`, `ptvMessage`, `stickerPackMessage`, `encReactionMessage`) | todas presentes no proto desobfuscado da 2.27.2.2; diff de proto vs 2.26.49.6: 1046 idênticas, 37 alteradas, 16 classes sem correspondência; não foi verificado se estas oito estão entre as alteradas | `found` (presença) / `unknown` (delta) | |
| Domínio de persistência `privacyToken` | nome de wire `"privacy_token"` em 11 arquivos smali | `found` | [`WA_TCTOKEN_CSTOKEN.md`](WA_TCTOKEN_CSTOKEN.md) |
| Layout do store, ferramenta de migração, sem registro, postura de reconexão | não são fatos do WhatsApp | `unknown` | |

Resultado: nenhuma afirmação de protocolo do zapo precisou de correção para a 2.27.2.2. Isto é consistência da descrição de um terceiro com constantes que vêm no build, não validação da implementação do zapo.

### 3.4 Exposição à detecção e reação do lado do WhatsApp

| Pergunta | Resposta | Tier |
|----------|----------|------|
| Alguma verificação do cliente original executa contra uma sessão zapo? | Não. Código de attestation, assinatura, origem da instalação, root/emulador e WASafe executa no app Android; um cliente de protocolo nunca o executa | `found` (por construção, `WA_CLIENT_INTEGRITY.md` §9) |
| O que o servidor vê que um cliente original enviaria e um cliente de protocolo omite? | stanzas `keystore_attestation` / `integrity_payload` e o token WASafe (quando os caminhos sob flag estão ligados) | `found` (lado cliente da omissão); reação do servidor `unknown` |
| O que é autodeclarado | `ClientPayload.UserAgent` (plataforma, versão) e `DeviceProps` (`platformType`, versão) são campos escolhidos pelo cliente; nenhum segredo do lado do cliente os vincula | `found` ([`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) §6.2, [`WA_LINKED_DEVICE_PAIRING.md`](WA_LINKED_DEVICE_PAIRING.md)) |
| Como um dispositivo pareado pelo zapo aparece para a conta | como dispositivo vinculado, com seu `companion-props` autodeclarado na lista de dispositivos do primário | `inferred` (o código de pareamento do lado primário aceita qualquer companion válido por ADV; não testado com zapo) |
| Existe caminho de código original que nomeie ou bloqueie clientes de protocolo de terceiros | nenhum encontrado | `found` (ausência; sem allowlist de nomes de cliente, `WA_CLIENT_MOD_DETECTION.md` §2.2) |
| Política do servidor para clientes de protocolo | depende da presença de attestation, comportamento, tempo de conta | `unknown` |

---

## 4. WAEnhancer — módulo de hooks Xposed/LSPosed

Fonte: `Protocols/waenhancer-mod/info.md` (captura do data-root em 2026-08-28, reverificada contra os builds originais 2.26.49.6 e 2.27.2.2 por varreduras de ausência). Nenhum binário nem código-fonte do mod foi analisado.

### 4.1 Mecanismo

| Item | Afirmação | Tier |
|------|-----------|------|
| Entrega | módulo carregado no processo `com.whatsapp` por um framework estilo Xposed; lê/escreve `shared_prefs/`, `databases/`, `files/` do próprio app | `inferred` (a classe `StanzaLogger` resolve para `com.wmods.wppenhacer.xposed.features.others.StanzaLogger`, nome da classe `found`; identidade do framework `inferred`) |
| Resolução de nomes em runtime | o "Unobfuscator" resolve em runtime as classes/métodos obfuscados do WhatsApp de que precisa e guarda os handles em cache | `found` (arquivos e chaves de cache), mecanismo `inferred` |
| Invalidação do cache | atrelada a `wae_version_name`, de modo que o cache é reconstruído quando o WhatsApp ou o mod atualiza | `found` (chaves) |
| Por que precisa do Unobfuscator | os ids originais rotacionam a cada build; ex.: o componente de rollback de sender-key é `X/Gsl` na 2.26.49.6 e `X/EfQ` na 2.27.2.2, `integrity_payload` fica em `X/KfA` e depois `X/N4x`, `keystore_attestation` em `X/1mY`+`X/2FB` e depois `X/2HN`+`X/1o7`, enquanto os literais permanecem estáveis | `found` (rotação observada no original) |
| Camada tocada | camada Java/UI; não parece substituir a cripto nativa nem o transporte Noise do chatd | `inferred` (não pode ser provado a partir de um APK original) |

### 4.2 Pegada no dispositivo (tudo escrito pelo mod no diretório de dados do WhatsApp)

| Caminho | Conteúdo | Tier |
|---------|----------|------|
| `shared_prefs/WaGlobal.xml` | configurações do mod: `ghostmode` (ocultar online/digitando), `need_restart`, `pending_changes`, `ignored_version` | `found` |
| `shared_prefs/UnobfuscatorCache.xml` | cache de classes resolvidas (`wae_version_name`, `loadExpirationClass`, `version`, `updateTime`) | `found` |
| `shared_prefs/UnobfuscatorCacheStrings.xml` | ids de recursos de string do WhatsApp que ele consultou (`mystatus`, `messagedeleted`, `online`, `groups`, `lastseensun%s`, ...) | `found` |
| `databases/com_waenhancer_message_history.db` | store de anti-revoke: tabelas `MessageHistory`, `hide_seen_messages` | `found` |
| `databases/MessageHistory.db` | variante baseada em Room das mesmas tabelas (o WhatsApp original não usa Room para armazenar mensagens) | `found` |
| `files/wae_stanzas.txt` | log em texto puro das stanzas que o cliente envia/recebe, escrito por `StanzaLogger.logStanza(...)`; contém metadados e conteúdo de mensagens, não reproduzidos aqui | `found` |
| `devtrace_logs/*.jsonl` | 21 eventos JSON-line, todos `eventType:"hook_config_loaded"`, payload `{hookCount, packageName}` | `found` (formato); "diagnósticos do framework de hooks" `inferred` |
| `shared_prefs/sender_key_bucketing_rollback.xml` (`manual_enabled`, `primcomp_enabled`) | não atribuível: o experimento tem código original (`X/EfQ` consumer, `X/DtA` Business, 2.27.2.2), mas nem o nome do arquivo nem as chaves ocorrem como literais no original; escrito pelo mod vs pelo original não provado | `unknown` (vínculo com `X/EfQ` `inferred`) |

Verificação cruzada no original, 2.27.2.2 consumer e Business: nenhum entre `wppenhacer`, `waenhancer`, `ghostmode`, `Unobfuscator`, `StanzaLogger`, `hide_seen_messages`, `wae_version_name`, `loadExpirationClass`, `wae_stanzas`, `devtrace_logs`, `hook_config_loaded`, `com_waenhancer`, `MessageHistory.db`, `UnobfuscatorCache` ocorre em smali, assets, res, manifest, `unknown/` nem nas 89 libs extraídas (research archive). Reverificação própria neste relatório: `wppenhacer` e `waenhancer` retornam 0 arquivos nas árvores consumer e Business (`found`, ausência). Strings próximas que são do original e não têm relação: `DirectMessageHistoryAggregator`, `FMessageHistorySyncNotification`, `deprecatedMessageHistoryBundle_`, `wae_commerce_merge` (`X/JRB`, uma flag de commerce).

### 4.3 O que altera (por recurso, descritivo)

| Recurso | Mudança de comportamento | Evidência | Tier |
|---------|--------------------------|-----------|------|
| Modo fantasma | suprime a presença online/digitando (configuração `ghostmode`) | chave de pref | `found` (configuração), alvo do hook `unknown` |
| Anti-revoke | guarda uma cópia local das mensagens para que "apagar para todos" ainda possa ser exibido | tabelas `MessageHistory` | `found` (store), ponto de interceptação `unknown` |
| Anti-confirmação de leitura | rastreia mensagens cuja confirmação de leitura é retida (`hide_seen_messages`) | nome da tabela | `found` (store), hook do receipt `unknown` |
| Visibilidade de stanzas | intercepta o próprio caminho de envio/recebimento do cliente após a decifragem E2E e grava stanzas em texto puro em um arquivo | `StanzaLogger`, `wae_stanzas.txt` | `found` |
| Download de status/mídia e outros recursos | listados pela nota do research archive como parte do conjunto de recursos do módulo | apenas descrição do research archive | `inferred` |

A interceptação de stanzas fica dentro do cliente já decifrado. Ela não ataca Signal nem Noise.

### 4.4 Exposição à detecção e reação do lado do WhatsApp

| Pergunta | Resposta | Tier |
|----------|----------|------|
| Detecção nomeada do WAEnhancer no original | nenhuma; sem literal de pacote ou arquivo do mod no original | `found` (ausência) |
| Detecção de framework de hooks (`Xposed`, `de.robv`, `LSPosed`, `Frida`, `Substrate`, `TracerPid`, Magisk/Zygisk) em smali | nenhuma; apenas ocorrências sem relação (`Exposed Dropdown Menu`, `isExposedToListExperiments`, `wam_username_exposed`, um regex de TLD contendo `frida`) | `found` (ausência); ver [`WA_CLIENT_MOD_DETECTION.md`](WA_CLIENT_MOD_DETECTION.md) §3 |
| Detecção no lado nativo | `WASafeSignalsPrepare` da `libwasafe.so` agora executa 10 verificações (propriedades de sistema, uma blocklist de valores, 3 probes de arquivo; códigos de acerto `0x564d01`..`0x564d0a`), strings decodificadas em runtime e não decodificadas; as 63 libs alteradas foram pesquisadas apenas por identificadores de mod | `found` (ligação) / `unknown` (o que é sondado) |
| Sinal genérico que poderia disparar | `is_whatsapp_plus_user` dispara apenas se `org.acra.ACRA` estiver no classpath; se o WAEnhancer o distribui | `unknown` |
| Pilha de integridade que o módulo acionaria | token WAFFLE/WASafe, `keystore_attestation`, `integrity_payload`: provas de dispositivo/app genuíno validadas no servidor; relevantes para um app rodando sob um framework, não nomeadas para ele | `found` (código), relevância `inferred` |
| Distinguibilidade no servidor de um cliente com hooks | não observável estaticamente | `unknown` |

---

## 5. FaWhatsApp — repack da família GB (`com.fawhatsapp`)

Fonte: `Etc/fawhatsapp-fake-chat-mod.md` (análise estática de um arquivo APK: recursos do apktool 3.0.2, jadx 1.5.6 apenas em arquivos DEX individuais; sem execução). O APK não está no repositório do research archive e não foi reaberto para este relatório.

### 5.1 Artefato

| Campo | Valor | Tier |
|-------|-------|------|
| Arquivo | `WhatsApp_2.26.28.78.apk`, 111.163.232 bytes | `found` |
| SHA-256 | `beae62d87055d4fda171e62b3c10d371263f75bc4ab7c58cfadb57fb962f946d` | `found` |
| Pacote | `com.fawhatsapp` (manifest) | `found` |
| Base do mod | GBWhatsApp V34.00 + YoWhatsApp (`com.whatsapp.yo.*`, `com.whatsapp.youbasha.*`) + "AboodMods" (`com.AboodMods.*`) + camada própria de rebranding (`abu9aleh.*`) | `found` (namespaces de pacote e asset de créditos) |
| Distribuição | creditada em `assets/credits.html` a um distribuidor individual com contatos de Telegram/YouTube/web (não reproduzidos) | `found` |
| Libs nativas | `libsaleh.so` (268.672 B, arm64, NDK r22b) e `libabu9aleh.so`, mais as contrapartes armeabi-v7a; stripped, apenas `JNI_OnLoad` exportado, ~80 métodos `SalehMods` registrados dinamicamente | `found` |
| Cobertura de decompilação | `classes12.dex` (1152 classes) lido; `classes.dex` (3434 classes, 8 falharam ao decompilar) pesquisado apenas parcialmente; decompilação do APK inteiro deliberadamente não feita | `found` |

### 5.2 Composição (o que é um repack da família GB)

| Camada | Papel | Tier |
|--------|-------|------|
| Núcleo derivado do original (classes obfuscadas `X.*`, `com.whatsapp.*`) | cópia modificada do app oficial; classes de núcleo obfuscadas oficiais como `X.30h` estão presentes | `found` |
| Bibliotecas do mod (`com.whatsapp.yo.*`, `com.AboodMods.*`) | código de recursos, wrapper de preferências (`shp`), uma entrada de envio de mensagem (`dep.sendAMsg`, método `native`), helpers de UI | `found` |
| Camada de rebranding (`abu9aleh.*`, `SalehMods`) | marca mais uma tabela de métodos nativos; um método nativo (`getFakeChat`) não tem chamador Java em nenhum dos 12 arquivos DEX | `found` |
| Métodos nativos | virtualizados/registrados no carregamento (`classes12Init0`, `JNI_OnLoad`), sem símbolos `Java_*` | `found` (estrutura), comportamento `unknown` |

Como um repack carrega uma cópia modificada do código original, ele também carrega todo código de telemetria original que não foi removido (`inferred`; quais probes sobrevivem em `com.fawhatsapp` não foi verificado, `unknown`).

### 5.3 Recurso analisado: "Fake real-time chat" / "Modify Chat"

Descrito no nível em que o research archive o documenta; nenhuma receita de implementação é dada aqui.

| Item | Afirmação | Tier |
|------|-----------|------|
| Strings de UI | "Modify Chat" (3 nomes de recurso), "Fake real-time chat", um aviso para não usar em grupos ("you may lose your data") e um aviso de que não funciona para novos usuários | `found` (`strings.xml`) |
| Chave de ativação | uma chave de preferência booleana `sammods_rtfc`; um item de menu por chat (rótulo em árabe que significa "inverter mensagens") a alterna e recria a activity | `found` |
| Escopo | apenas chats 1:1; o item de menu é omitido para JIDs de grupo | `found` |
| Superfície | dois botões extras (enviar / "receber") em um contêiner sobreposto à área de composição, usando o campo de composição real | `found` |
| Mecanismo | ambos os botões chamam a mesma entrada de envio nativa; a única diferença é uma flag booleana estática (`X.30h.isFCE`, uma classe obfuscada do núcleo original) definida antes da chamada | `found` (formato da chamada) |
| Efeito | o texto digitado é armazenado e renderizado como mensagem da outra parte no histórico local | `inferred` (a flag é escrita, mas nenhum leitor foi encontrado, §5.5) |
| Envolvimento de rede | sem evidência de qualquer um; o recurso é descrito como puramente local | `inferred` (ausência de código de rede nas classes lidas) |
| Sósias mortos | `SalehMods.getFakeChat(int)` (nativo, sem chamador Java), `com.whatsapp.yo.x.rlf` (um visualizador de logs), um diálogo alternativo `abu_saleh_fake_chat` em `abu9aleh.mas.extra.g` | `found` |

### 5.4 Exposição à detecção e reação do lado do WhatsApp

| Pergunta | Resposta | Tier |
|----------|----------|------|
| Autoverificação de assinatura | o repack é assinado com outro certificado e tem outro nome de pacote; o gate original (`X/1dT`, 2.27.2.2) calcula o hash da assinatura instalada contra um valor embutido e, no original, é apenas telemetria | `inferred` (consequência), gate `found` |
| Pacote/origem da instalação | a origem da instalação é comparada com `com.android.vending` no original; um repack instalado por sideload difere | `inferred` |
| Allowlist de mods nomeados (`gbwhatsapp`, `yowhatsapp`, `fmwhatsapp`, `ogwhatsapp`, `fawhatsapp`, `abu9aleh`, `AboodMods`) | nenhuma no original 2.27.2.2 consumer ou Business; `fawhatsapp`, `abu9aleh`, `AboodMods`, `yowhatsapp`, `youbasha`, `gbwhatsapp`, `sammods_rtfc`, `isFCE` retornam 0 arquivos em smali, assets, res e manifest | `found` (ausência, verificação própria) |
| A única heurística dedicada | `is_whatsapp_plus_user` via `Class.forName("org.acra.ACRA")`; nomeia a família GB/Plus pelo rótulo, testa uma classe de crash-reporter, não a identidade do mod; não se sabe se `com.fawhatsapp` embute `org.acra` | `found` (probe) / `unknown` (acerto) |
| Recursos apenas locais (edição de chat) | nenhuma pegada de rede documentada; código original reagindo a um registro local forjado não foi estudado | `unknown` |
| Relevância para banimento | decisão do servidor, opaca no cliente (`WfacBanActivity` renderiza apenas valores do servidor) | `found`; política do servidor `unknown` |

### 5.5 Não resolvido na análise de origem

| Item em aberto | Por quê |
|----------------|---------|
| Quem lê a flag de direção e como a linha armazenada é construída | a classe dona é uma das 8 classes em que o jadx falhou; exigiria análise de smali ou nativa |
| Quem chama o método de setup do overlay | exige busca completa de referências entre DEX |
| Se a contraparte nativa de `sendAMsg` define a flag por conta própria ou encaminha ao pipeline original | libs nativas não desmontadas (Ghidra não conectado naquela sessão) |

---

## 6. Código do lado do WhatsApp que os observa ou ignora (2.27.2.2)

Os ids são da 2.27.2.2, salvo quando marcados. Tudo é telemetria/diagnóstico no cliente; nenhum branch que se recuse a executar foi encontrado (`WA_CLIENT_MOD_DETECTION.md` §1).

| Mecanismo | Consumer (2.27.2.2) | Business (2.27.2.2) | Observa o zapo? | Observa o WAEnhancer? | Observa o FaWhatsApp? |
|-----------|---------------------|----------------------|-----------------|------------------------|------------------------|
| probe `is_whatsapp_plus_user` (`Class.forName("org.acra.ACRA")`) | `X/OXo` (`wam_daily`), `X/Nc7` (contact-us `nw-wap `), `X/18P` (debug report `NW-WAP-1 `); ids da 2.26.41.6 `Cdt`, `C1Z`, `C10V` | `org.acra.ACRA` em `X/180`, `X/WKG`, `X/G06` (verificação própria; papel por arquivo não resolvido) | não | só se `org.acra` estiver no classpath (`unknown`) | só se embutido (`unknown`) |
| Gate de autoverificação de assinatura | `X/1dT` `A00(Context)J` (janela de versão mais SHA-1 do certificado de assinatura), chamadores `X/1bL`, `X/OhJ`, `X/Of3`, `QplUploadScheduler$QPLUploadWorker`; 2.26.41.6 `AbstractC38241gg` | não re-resolvido | não | não (assinatura original) | provável (reassinado), `inferred`; nenhum branch do gate altera o comportamento |
| Origem da instalação (`com.android.vending`) | `CHH` na 2.26.41.6; não re-resolvido | | não | não | provável (sideload), `inferred` |
| Flags de root / emulador / ROM customizada | `X/00P` (`A0H` root, `A0E` emulador, `A0D` ROM customizada, `A0F` automação de teste) | | não | indiretamente (dispositivo com root é um host típico), `inferred` | indiretamente, `inferred` |
| Probe de VM/emulador `WASafeSignalsPrepare` da `libwasafe.so` | build de 21.608 B; o campo do token carrega qual verificação disparou | mesma família de lib | não (nenhuma lib executa) | sim, como lib original no processo; probes não decodificados | sim, se a lib estiver embutida sem alteração (`unknown`) |
| Keystore attestation / `integrity_payload` | `integrity_payload` em `JniBridge`, `X/N4x`; `keystore_attestation` em `X/2HN`, `X/1o7` | `JniBridge`, `X/FV6`; `X/2GE`, `X/1nR` | não executado; omissão visível ao servidor | executa como original | executa; uma identidade de assinatura diferente pode afetar o attestation (`unknown`) |
| Strings de framework de hooks ou pacote de mod | nenhuma | nenhuma | n/a | nenhuma | nenhuma |
| UI de banimento WFAC | `WfacBanActivity` (`smali_classes10`), helper `X/Hy9`, três extras `ban_violation_*` | mesmo formato | renderiza apenas valores do servidor | igual | igual |

A rotação de ids de classe vista nesta tabela (`X/Gsl` -> `X/EfQ`, `X/KfA` -> `X/N4x`, `X/1mY`+`X/2FB` -> `X/2HN`+`X/1o7`, `Cdt`/`X/OXo`) é o motivo pelo qual hooks baseados em nome precisam de um resolvedor (WAEnhancer) e pelo qual repacks precisam ser reconstruídos por versão base (`inferred`).

---

## 7. Distinções importantes

| Não confundir | Fato |
|---------------|------|
| Cliente de protocolo (zapo, Baileys) vs mod (WAEnhancer) vs repack (FaWhatsApp) | camada substituída diferente: nenhuma do app original / instrumenta-o com hooks / uma cópia modificada dele; o conjunto observável do lado original difere de acordo (§6) |
| `is_whatsapp_plus_user` vs uma allowlist de mods | um probe reflexivo de classe de uma biblioteca de crash-reporter; não existe lista de nomes de pacotes de mods |
| Log de stanzas por um módulo de hooks vs quebrar o E2E | o módulo lê as stanzas depois que o cliente as decifrou; a criptografia não é atacada |
| A descrição do protocolo pelo zapo vs evidência do WhatsApp | os docs do zapo são o relato de um terceiro; aqui foi conferida apenas a presença de constantes |
| A ausência de detecção de um repack vs um repack ser invisível | o código original não nomeia nenhum mod; a telemetria (assinatura, origem da instalação, ACRA, WASafe) ainda existe, e o uso no servidor é `unknown` |
| Recursos apenas locais (edição de chat, stores do modo fantasma) vs comportamento na rede | o recurso de fake-chat documentado não tem evidência de rede; o modo fantasma altera o que é enviado (presença), portanto é observável no nível do protocolo em princípio (`inferred`) |
| "Não encontrado" | significa ausente do build citado na linha (2.27.2.2 consumer e Business), não uma afirmação sobre o servidor |

---

## 8. Fluxo: o que o código original vê por artefato

```
[zapo-js process]        no stock code ──► WebSocket/TCP ──► Noise ──► stanzas
        │                                                          (self-declared UserAgent / DeviceProps,
        │                                                           no attestation stanzas)
        ▼
[WhatsApp server]  policy on protocol clients: unknown

[com.whatsapp + Xposed module]
   hooks ──► stock Java layer runs (presence, revoke, receipt, stanza tap)
   stock probes run unchanged ──► wam_daily / contact-us / debug text / WASafe token
        │   (org.acra present? unknown;  hook strings: none;  libwasafe checks: undecoded)
        ▼
[WhatsApp server]  server-side use of telemetry: unknown

[com.fawhatsapp repack]
   modified stock core + mod layers + libsaleh/libabu9aleh
   signature / package / install source differ ──► same telemetry paths, if unpatched (unknown)
   local-only features ──► no wire footprint documented
        ▼
[WhatsApp server]  ban decision (if any) arrives as ban_violation_* extras; WfacBanActivity displays it
```

---

## 9. Notas / limites

Escopo e método:

- Apenas análise estática. Nenhum tráfego foi observado, nenhum mod foi executado, nada é `tested`.
- O zapo é evidenciado por documentação, não por seu código; o WAEnhancer por artefatos no dispositivo e varreduras de ausência no build original, não pelo código do mod; o FaWhatsApp por uma única análise anterior de um APK que não está no research archive.
- A nota do research archive sobre o FaWhatsApp termina com um passo a passo para reproduzir o recurso de edição local de chat em outro cliente. Essa parte intencionalmente não foi trazida; este relatório permanece descritivo.
- Os resultados de ausência cobrem smali, assets, res e manifest das árvores apktool 2.27.2.2 consumer e Business (verificação própria: literais de pacotes de mods e de recursos; research archive: a lista mais ampla de identificadores mais as 89 libs extraídas). A ausência de uma string não prova a ausência de uma verificação, especialmente depois que a `libwasafe.so` passou a decodificar strings em runtime.
- Reverificado nesta passada: ausência de `fawhatsapp`, `abu9aleh`, `AboodMods`, `yowhatsapp`, `youbasha`, `gbwhatsapp`, `wppenhacer`, `waenhancer`, `sammods_rtfc`, `isFCE`; presença de `org.acra.ACRA` (3 arquivos em cada build), `is_whatsapp_plus_user` (1 arquivo em cada build), `Noise_XX_25519_AESGCM_SHA256` (1 arquivo em cada build). Todo o resto vem do research archive com a versão indicada.

Incógnitas e itens não verificados:

| # | Item | Por quê |
|---|------|---------|
| 1 | Qual versão upstream do `zapo-js` o snapshot de docs (2026-08-28) descreve, e como ele se comporta | apenas docs; sem código nem runtime |
| 2 | Se uma sessão pareada pelo zapo é tratada de forma diferente pelo servidor em relação a outros companions | não observável estaticamente; não testado |
| 3 | Afirmações do zapo sobre store, API e migração | descrevem uma biblioteca, não o WhatsApp |
| 4 | Afirmações sobre o canal de app-state nos docs do zapo contra a 2.27.2.2 | não reverificado na passada do research archive |
| 5 | Key schedule da media key e HMAC contra a descrição do zapo | apenas primitivas presentes |
| 6 | Se as oito mensagens proto da taxonomia de envio mudaram na 2.27.2.2 | entradas do diff não inspecionadas |
| 7 | A versão do WAEnhancer, seus alvos de hook e seu próprio comportamento anti-detecção | código-fonte/binário do mod não analisado |
| 8 | Se o WAEnhancer ou algum build da família GB distribui `org.acra.ACRA` (a única heurística dispararia?) | nenhum build de mod ativo verificado |
| 9 | Se `sender_key_bucketing_rollback.xml` é escrito pelo mod ou pelo original | os nomes do arquivo e das chaves não são literais no original |
| 10 | O que as 10 verificações da `libwasafe.so` e as 39 strings cifradas sondam | textos em claro não recuperados |
| 11 | Detecção nativa de hook/mod nas 63 libs alteradas | pesquisadas apenas por identificadores |
| 12 | Quais probes originais sobrevivem dentro de `com.fawhatsapp` e se sua assinatura ou origem da instalação altera alguma decisão do servidor | APK não reaberto; lado do servidor não observável |
| 13 | Leitor da flag de direção do FaWhatsApp e o comportamento nativo de `sendAMsg` | a classe dona falhou ao decompilar; libs nativas não desmontadas |
| 14 | Se o código original reage a um registro de mensagem forjado localmente | não estudado |
| 15 | Uso no servidor de `is_whatsapp_plus_user`, divergência de assinatura, origem da instalação, root e estado do WASafe como entradas de banimento ou confiança | lado do servidor |
| 16 | Ids WAM 6251 / 10255 e o detentor da origem da instalação na 2.27.2.2 | não re-resolvidos |
| 17 | Papéis, no build Business, dos três arquivos `org.acra.ACRA` (`X/180`, `X/WKG`, `X/G06`) | presença verificada, papéis não resolvidos |
| 18 | Se o núcleo derivado do original do FaWhatsApp corresponde a algum build original específico | o marcador de versão é apenas um nome de arquivo |
