<!-- src-sha1: d4fa0213e5fe9e344fa5319eb75f8e8d1db3b6df -->
---
hide:
  - navigation
  - toc
---

# WhatsApp Docs

Documentação por engenharia reversa dos componentes internos do **WhatsApp Android**. Análise estática do APK, sem interceptação de tráfego.

<div class="grid cards" markdown>

-   :material-shield-lock: **[Ban System](WA_BAN_SYSTEM_DEEP_EN.md)**

    ---

    Ciclo de vida do WFAC, BizIntegrityQuery, marcação como suspeito, sinais de spam, prevenção.

    `APK 2.26.41.6`

-   :material-key-chain: **[TCToken & CSToken](WA_TCTOKEN_CSTOKEN.md)**

    ---

    Tokens de atestação antispam, sync de NctSalt, stanzas, campos proto, Baileys.

    `APK 2.26.41.6`

-   :material-robot-outline: **[Meta AI](WA_META_AI.md)**

    ---

    JIDs de bot, campos proto, protocolo de requisição/resposta, por que o Baileys falha.

    `APK 2.26.41.6`

-   :material-shield-alert: **[Reporting](WA_REPORTING.md)**

    ---

    Tipos de denúncia, stanza SMAX spam_list, 97 valores de spam_flow, tokens de denúncia, fluxo de bloqueio.

    `APK 2.26.41.6`

-   :material-fingerprint: **[Client Integrity](WA_CLIENT_INTEGRITY.md)**

    ---

    Atestação Keystore, Play Integrity, WASafe, flags de telemetria, o que é enviado.

    `APK 2.26.41.6`

-   :material-link-variant: **[Linked-Device Pairing](WA_LINKED_DEVICE_PAIRING.md)**

    ---

    Fluxos de QR e código de pareamento, identidade assinada ADV, lista de dispositivos, desvinculação.

    `APK 2.26.41.6`

-   :material-at: **[Username](WA_USERNAME.md)**

    ---

    Operações de username, chave do username, relação com LID, doc_ids de w:mex.

    `APK 2.26.41.6`

-   :material-lock-check: **[Segurança da conta](WA_ACCOUNT_SECURITY.md)**

    ---

    Login com senha (envelope #PWD_WA), PIN, e-mail de recuperação, passkeys, dispositivos confiáveis, OPAQUE nativo.

    `APK 2.26.41.6`

-   :material-account-plus-outline: **[Registro](WA_REGISTRATION.md)**

    ---

    Registro de número de telefone no Android pela API HTTPS /v2/*: tabela de endpoints da 2.27.2.2, métodos e seleção de OTP, campos de request/response por endpoint, 46 motivos de erro, campos de espera, verificações de dispositivo, key bundle, entrega por push e doc_ids de mex.

    `APK 2.27.2.2`

-   :material-sync: **[Sincronização de estado](WA_APPSTATE_SYNC.md)**

    ---

    Coleções syncd, patches e snapshots, MACs e LTHash, compartilhamento de chaves, 96 sync actions.

    `APK 2.26.41.6`

-   :material-lan-connect: **[Transporte Noise](WA_NOISE_TRANSPORT.md)**

    ---

    chatd sobre TCP, handshake Noise XX, ClientPayload, codificação binary node, backoff de reconexão, Tigon.

    `APK 2.26.41.6`

-   :material-lan-connect: **[Transporte Tigon](WA_TIGON_TRANSPORT.md)**

    ---

    Stack HTTP/MNS Tigon da Meta e gateway DistribGW no WhatsApp: famílias de classes, TigonHttpClientConfig, novo DGWTigonService e libdgw-tigon-service.so, canal Tigon Noise, relays OHTTP, libtigon-ue-reporter, roteamento vs chatd.

    `APK 2.27.2.2`

-   :material-bell-ring-outline: **[Notificações push e Amazon Device Messaging](WA_PUSH_ADM.md)**

    ---

    Registro de push FCM e Meta FBNS, tratamento de token e chave de payload, IQs de config urn:xmpp:whatsapp:push, tipos de push recebidos, OTP de registro entregue por push e a remoção do Amazon ADM na 2.27.2.2.

    `APK 2.27.2.2`

-   :material-phone-in-talk: **[Sinalização de chamadas](WA_CALL_SIGNALING.md)**

    ---

    Stanzas de chamada, offer e call key, rekey, relay e caminho de mídia, chamadas em grupo, links, histórico de chamadas.

    `APK 2.26.41.6`

-   :material-cloud-upload: **[Upload de mídia](WA_MEDIA_UPLOAD.md)**

    ---

    media_conn, URLs de upload e download, chaves de mídia HKDF, AES-CBC + HMAC, retomada e retry, códigos de resultado, hardening nativo.

    `APK 2.26.41.6`

-   :material-sync: **[USync](WA_USYNC.md)**

    ---

    Stanza USync, 4 modos, 10 contextos, 30 tipos de sync, sincronização de contatos e dispositivos, mapeamento LID.

    `APK 2.26.41.6`

-   :material-account-group: **[Histórico de grupos](WA_GROUP_HISTORY.md)**

    ---

    Pacote de histórico para novos membros, history sync de dispositivos companion, modos de endereçamento, limites.

    `APK 2.26.41.6`

-   :material-bullhorn: **[Listas de transmissão](WA_BROADCAST_LISTS.md)**

    ---

    IQs w:b de listas, fan-out, cota mensal, banimentos por aviso de spam, status@broadcast.

    `APK 2.26.41.6`

-   :material-chart-line: **[Análise WAM](WA_WAM_ANALYTICS.md)**

    ---

    Modelo de eventos WAM, 4 canais, upload w:stats, estatísticas privadas, eventos diários, formato de buffer.

    `APK 2.26.41.6`

-   :material-flag: **[AB Props](WA_AB_PROPS.md)**

    ---

    Tabelas de flags (21.424 ids), MobileConfig, sincronização de props, armazenamento, overrides, catálogo de flags.

    `APK 2.26.41.6`

-   :material-database: **[Armazenamento local](WA_LOCAL_STORAGE.md)**

    ---

    msgstore.db e wa.db, tabelas principais, prefs, caches, backups, caminhos de exclusão no logout.

    `APK 2.26.41.6`

-   :material-folder-open-outline: **[Raiz de dados do app WhatsApp](WA_APP_DATA_ROOT.md)**

    ---

    Mapa arquivo por arquivo do diretório de dados privado do app: layout multiconta, famílias de shared_prefs, todos os 19 bancos de dados, files/, cache/ e diretórios pequenos com escritor, ciclo de vida e sensibilidade, somente estrutura.

    `APK 2.26.49.6`

-   :material-tune-variant: **[Armazenamento local: Shared Preferences](WA_LOCAL_STORAGE_PREFS.md)**

    ---

    Catálogo completo de shared_prefs: mecanismo de fábrica, arquivos por área com dono/origem, famílias de chaves e tipos, prefs de credenciais (somente nomes), flags de ToS de IA e deriva de 2.26.34.4 a 2.27.2.2.

    `APK 2.27.2.2`

-   :material-database-clock-outline: **[Armazenamento local: caches e telemetria](WA_LOCAL_STORAGE_CACHE_TELEMETRY.md)**

    ---

    Caches no dispositivo (traces QPL, métricas VoIP, Tigon/watls/Bloks/Flows, mídia, WebView) e stores de telemetria Falco/Lacrima: locais, formatos, retenção e classes de dados locais, somente estático.

    `APK 2.27.2.2`

-   :material-import: **[Importação de sessão Android](WA_ANDROID_SESSION_IMPORT.md)**

    ---

    Armazenamento da chave Noise em keystore.xml e decrypt PBKDF2+AES-OFB, mapeamento de campos do axolotl.db para um auth state de dispositivo primário e reverificação dos class-ids da 2.27.2.2.

    `APK 2.27.2.2`

-   :material-key-chain-variant: **[Segredos de mensagem](WA_MESSAGE_SECRETS.md)**

    ---

    messageSecret, chaves HKDF por caso de uso, reações, enquetes e eventos criptografados, extensões de stanza.

    `APK 2.26.41.6`

-   :material-lock-outline: **[Catálogo de construções criptográficas](WA_CRYPTO_SCHEMES.md)**

    ---

    Catálogo das construções criptográficas documentadas do WhatsApp (#PWD_WA:11, HKDF do message-secret, chaves de mídia, Noise, ADV, Shortcake, OPAQUE/VOPRF, WAFFLE, syncd, call keys, crypt15) com parâmetros de KDF/cifra, cobertura do wa-decrypt e evidence tiers.

    `APK 2.27.2.2`

-   :material-swap-horizontal: **[Interoperabilidade](WA_INTEROP.md)**

    ---

    Interoperabilidade de chats com terceiros (desativada): IQs w:interop, InteropMessage, domínios JID, consentimento.

    `APK 2.26.41.6`

-   :material-shield-off: **[Contorno de censura](WA_CENSORSHIP_CIRCUMVENTION.md)**

    ---

    Proxy do WhatsApp, túnel SOCKS do Psiphon, push de desbloqueio, relay de registro, o que não existe.

    `APK 2.26.41.6`

-   :material-view-dashboard: **[UI dirigida pelo servidor](WA_SERVER_DRIVEN_UI.md)**

    ---

    Phoenix, Bloks, native flows e WhatsApp Flows, formatos de payload, ações, segurança.

    `APK 2.26.41.6`

-   :material-account-off: **[Superfície sem conta](WA_ACCOUNT_LESS_SURFACE.md)**

    ---

    Telas pré-registro, deep links, hosts, identificadores, 97 componentes exportados.

    `APK 2.26.41.6`

-   :material-link-box-variant-outline: **[Deep links e intents](WA_DEEP_LINKS.md)**

    ---

    Alias DeepLinkActivity, parser e dispatcher, schemes e hosts para consumidor e Business, gates de motivo de rejeição, links bugbash e override-abprops e as ações de intent dos componentes exportados.

    `APK 2.27.2.2`

-   :material-web: **[Scripts do navegador in-app](WA_IN_APP_BROWSER.md)**

    ---

    Os 16 scripts iabjs_* injetados na WebView in-app do WhatsApp: a ponte JS unificada protegida por nonce, hooks de autofill de login/pagamento/OTP, telemetria, classes injetoras nativas, propriedades de segurança e questões em aberto.

    `APK 2.27.2.2`

-   :material-credit-card-outline: **[Pagamentos](WA_PAYMENTS.md)**

    ---

    Tipos de mensagens de pagamento, camada de credenciais UPI/NPCI CL (Índia), doc_ids GraphQL, recusas/erros.

    `APK 2.26.41.6`

-   :material-bank-outline: **[Pagamentos: UPI, regras de OTP do NPCI e Common Library](WA_PAYMENTS_UPI_NPCI.md)**

    ---

    Conjunto de assets da NPCI Common Library (templates de versão, validação, códigos de erro CL, valores de credType), formatos de bloco de credencial/challenge e o conjunto de 7 regras de leitura automática de OTP com ambas as gerações da CL, 2.26.34.4 a 2.27.2.2.

    `APK 2.27.2.2`

-   :material-account-child-outline: **[Conta gerenciada](WA_MANAGED_ACCOUNT.md)**

    ---

    Supervisão parental (sponsor/dependente), distinta da delegação de negócio BSP/Cloud-API.

    `APK 2.26.41.6`

-   :material-eye-off-outline: **[Ver uma vez](WA_VIEW_ONCE.md)**

    ---

    Marcação no proto, aplicação do FLAG_SECURE, job de exclusão local, o caso de erro unavailable.

    `APK 2.26.41.6`

-   :material-shield-bug-outline: **[Detecção de mods do cliente](WA_CLIENT_MOD_DETECTION.md)**

    ---

    Superfície de detecção de mods/adulteração, sonda ACRA genérica, superfície de ataque do WaEnhancer.

    `APK 2.26.41.6`

-   :material-certificate-outline: **[Transparência de código](WA_CODE_TRANSPARENCY.md)**

    ---

    JWTs de transparência de código do APK (RS256, cert da Meta, manifests de digest por versão) mais o verificador de artefatos Ed25519 separado da libtransparency.so: schemas, perfis, chaves por id, códigos de resultado.

    `APK 2.27.2.2`

-   :material-signature-freehand: **[Assinatura do APK e canal de release](WA_APK_SIGNING.md)**

    ---

    Esquemas de assinatura de APK v1-v3.1, linhagem de um único signatário WhatsApp LLC/Brian Acton com fingerprints públicos, source stamp do Google Play, paridade consumidor/Business, constantes do canal de release beta e a mecânica de expiração de build compilada de 47 dias.

    `APK 2.27.2.2`

-   :material-puzzle-outline: **[Clientes e mods de terceiros](WA_THIRD_PARTY_CLIENTS_AND_MODS.md)**

    ---

    Compara zapo-js (cliente de protocolo), WAEnhancer (módulo de hook Xposed) e FaWhatsApp (repack da família GB): o que cada um altera, o que a detecção do 2.27.2.2 stock observa e o que continua desconhecido.

    `APK 2.27.2.2`

-   :material-bullhorn-variant-outline: **[Canais e newsletters](WA_CHANNELS_NEWSLETTERS.md)**

    ---

    JID de canal/fluxo de seguir, convites de admin, tipos de mensagem newsletter, protocolo IQ xmlns=newsletter.

    `APK 2.26.41.6`

-   :material-poll: **[Enquetes](WA_POLLS.md)**

    ---

    Histórico de versões das mensagens de enquete (v2-v6), modelo de privacidade do voto, snapshots de resultado, hashing de opções.

    `APK 2.26.41.6`

-   :material-sticker-emoji: **[Figurinhas](WA_STICKERS.md)**

    ---

    Tipos de mensagem sticker/lottie/pack, contrato de intent e content provider para pacotes de terceiros.

    `APK 2.26.41.6`

-   :material-calendar-star: **[Eventos](WA_EVENTS.md)**

    ---

    Eventos estilo calendário, respostas RSVP criptografadas, ciclo de vida, modelo de visibilidade.

    `APK 2.26.41.6`

-   :material-link-variant: **[Links de chamada](WA_CALL_LINKS.md)**

    ---

    Links de chamada para convidados, handshake link_query/link_join, sala de espera, atribuição de JID do convidado, entrega de relay/chave.

    `APK 2.26.41.6`

-   :material-account-group: **[Grupos e comunidades](WA_GROUPS_AND_COMMUNITIES.md)**

    ---

    Estrutura de grupo vs. comunidade, `w:g2`/`w:gp2`, catálogo completo de operações MEX de grupo+comunidade, convites, configurações de admin, aprovação de entrada em comunidade.

    `APK 2.26.41.6 / 2.26.45.10`

-   :material-domain: **[Contas de organização](WA_ORG_ACCOUNTS.md)**

    ---

    Modelo de entidade de conta de organização, fluxo de entrada por link de convite + OTP por e-mail, operações `GraphQlOrgApi`/`OrgEmailCodeClient`, distinção em relação a Conta gerenciada e delegação de Business API.

    `APK 2.26.45.10`

-   :material-robot-outline: **[Agente de IA Hatch/Muse](WA_HATCH_MUSE.md)**

    ---

    Transporte de VM de gateway Noise com atestação, atestação nativa de carrier + SEV-SNP, stream noVNC do navegador do agente, workspace, identidade OPAQUE do Vesta/recuperação de PIN, tier pago, veredito de reachability.

    `APK 2.26.41.6 / 2.26.45.10`

-   :material-briefcase-outline: **[App empresarial](WA_BUSINESS_APP.md)**

    ---

    Diff estrutural do APK Business vs. WhatsApp de consumidor — raízes de pacote exclusivas, a stack React Native, diff de libs nativas, assimetria de doc_id GraphQL/MEX.

    `APK 2.26.45.7 / 2.26.45.10`

-   :material-account-child-outline: **[Contas de adolescentes](WA_TEEN_ACCOUNTS.md)**

    ---

    Fluxo de revisão do responsável para a conta de um menor, modelo de navegação, gate de verificação de idade, resultados aprovar/recusar/não é possível revisar.

    `APK 2.26.45.10`

-   :material-numeric: **[Codificação de Nó Binário](WA_BINARY_NODE_ENCODING.md)**

    ---

    Codec de stanza binário-XMPP abaixo do transporte: flags de frame, tabela de tag-bytes, layout de nó, compressão de strings, codificação de JID, token dictionary v3.

    `APK 2.26.36.1 (re-verified 2.26.45.10, 2.26.47.6)`

-   :material-xml: **[Stanzas XML](WA_XML_STANZAS.md)**

    ---

    Corpus de IQ RPC Smax da Web, dispatch de stanzas server-push, catálogo de namespaces `xmlns` do Android, protocolo VoIP `<call>`, SyncD, pareamento de companion.

    `WhatsApp Web 2.3000.1046183720 + Android 2.26.20.8`

-   :material-tag-multiple-outline: **[Namespaces XMPP (Android)](WA_XMPP_NAMESPACES.md)**

    ---

    Catálogo completo de namespaces xmlns/IQ do Android agrupados por recurso, com direção, verbos, atributos, tokens de notificação, deltas de versão até a 2.27.2.2 (29 de consumidor, 30 prefixados de Business) e evidence tiers.

    `APK 2.27.2.2`

-   :material-message-text-outline: **[Message Stanza Extensions](WA_MESSAGE_STANZA_EXTENSIONS.md)**

    ---

    Catálogo de atributos e child-nodes do stanza de mensagem, nós `biz`/`meta`/`bot`/`hsm`/`reporting`, inventário de 34 handlers de dispatch, tabela de uso incorreto pelo Baileys.

    `APK 2.26.35.8 (re-verified through 2.26.47.6)`

-   :material-bug-outline: **[Beta, Debug & Dev Features](WA_DEV_BETA_FEATURES.md)**

    ---

    Todo recurso beta, de debug, de desenvolvedor, interno e ainda não habilitado nos builds de consumidor e Business: o que faz, o que o controla (AB props, prefs, intents, build flags), seu default de fábrica e a mecânica do canal beta/expiração.

    `APK 2.27.2.2`

-   :material-code-braces: **[Recuperação do schema Protobuf](WA_PROTO_SCHEMA.md)**

    ---

    Como o schema protobuf é reconstruído a partir do RawMessageInfo do protobuf-lite (2.27.2.2: 1102 mensagens de consumidor / 971 de Business), diff independente de nomes vs 2.26.49.6, deltas por tema, uso do name_map, arquivos .proto para download.

    `APK 2.27.2.2`

-   :material-format-list-bulleted: **[Catálogo de mensagens de wire](WA_MESSAGE_CATALOG.md)**

    ---

    Índice gerado das 114 mensagens de wire catalogadas: números de campo e tipos proto de Message relidos do proto da 2.27.2.2, campos-chave, grupo, evidence tier, contagens de uso, links de docs, 8 campos não catalogados.

    `APK 2.27.2.2`

-   :material-source-branch: **[Mudanças entre versões](WA_VERSION_CHANGES.md)**

    ---

    Change log por build do app de 2.26.41.6 via 2.26.45.10 até 2.27.2.2: pacotes, recursos, deltas de proto, mudanças de doc_id, bibliotecas nativas, fatos de assinatura e do canal beta, afirmações corrigidas.

    `APK 2.27.2.2`

-   :material-graphql: **[GraphQL/Mex Query ID Reference](WA_GRAPHQL_MEX_IDS.md)**

    ---

    Todo `doc_id` conhecido nos 6 sistemas de query-ID first-party (`mex`, `www`, `facebook-schema`, `wamo`, `whatsapp-schema`, `whatsapp-client-persist`), mais a divergência de ID entre Android e Web.

    `APK 2.27.2.2`

-   :material-cube-outline: **[Native Libraries Reference](WA_NATIVE_LIBS.md)**

    ---

    Todas as 89 bibliotecas nativas `.so`: tamanho, exports, procedência, cobertura de decompilação, propósito inferred/found — cada uma com um `.zip` de código-fonte reconstruído para download.

    `APK 2.27.2.2`

-   :material-wrench-cog-outline: **[RE Methodology & Tools](WA_RE_METHODOLOGY.md)**

    ---

    O pipeline de análise estática por trás de cada report: extração de biblioteca nativa Superpack sem dispositivo, recuperação de nomes ofuscados, reconstrução de schema protobuf, decompilação nativa em massa.

    `APK 2.27.2.2`

</div>

!!! info "Em breve"
    Em breve haverá mais relatórios: novos temas e atualizações a cada nova versão do APK.

## Contribuir

Encontrou um erro, quer um recurso ou um tema que nenhum report cobre ainda? Abra uma issue — é o caminho mais rápido.

[:material-bug: Relatar um erro](https://github.com/7ucg/whatsapp-docs/issues/new?template=report_error.yml){ .md-button } [:material-lightbulb-on: Sugerir um recurso](https://github.com/7ucg/whatsapp-docs/issues/new?template=feature_request.yml){ .md-button } [:material-plus-box: Solicitar um tema](https://github.com/7ucg/whatsapp-docs/issues/new?template=new_topic.yml){ .md-button }

## Links

[:fontawesome-brands-github: GitHub](https://github.com/7ucg){ .md-button } [:material-source-repository: Repository](https://github.com/7ucg/whatsapp-docs){ .md-button } [:material-package-variant-closed: velowa](https://github.com/7ucg/velowa){ .md-button } [:fontawesome-brands-discord: Discord](https://discord.gg/R77JyK2Fu6){ .md-button } [:fontawesome-brands-telegram: Telegram](https://t.me/wegschleifen){ .md-button } [:material-history: Changelog](CHANGELOG.md){ .md-button }

## Como ler os reports

!!! success "found"
    Lido diretamente no código decompilado do APK.

!!! warning "inferred"
    Derivado do contexto do código ou de nomes. Não confirmado em runtime.

!!! failure "(2.26.26.4, not re-verified)"
    Herdado de um APK mais antigo. Trate como possivelmente desatualizado.

Todo report termina com uma tabela **Changes vs 2.26.26.4**. Os nomes de classe ofuscados (por exemplo `C51530MtC`) mudam a cada build.

## Escopo

- Ban system: ciclo de vida do WFAC, GraphQL BizIntegrityQuery, níveis de confiança
- Marcação como suspeito: quando, por quê, sinais, prevenção
- Sistema de denúncias: stanzas SMAX, spam_list, tipos de denúncia
- Detalhes de XMPP: estruturas de stanza, dicionário binário de tokens
- Sinais do lado do cliente: dhash, velocidade de mensagens, limites de broadcast, WaFA
- Reporting, client integrity, pareamento de dispositivos vinculados, usernames
