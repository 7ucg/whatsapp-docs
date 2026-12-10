<!-- src-sha1: fc8a72cc6a0b2175778aea2e6a4ee1fbf38be47c -->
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

-   :material-sync: **[Sincronização de estado](WA_APPSTATE_SYNC.md)**

    ---

    Coleções syncd, patches e snapshots, MACs e LTHash, compartilhamento de chaves, 96 sync actions.

    `APK 2.26.41.6`

-   :material-lan-connect: **[Transporte Noise](WA_NOISE_TRANSPORT.md)**

    ---

    chatd sobre TCP, handshake Noise XX, ClientPayload, codificação binary node, backoff de reconexão, Tigon.

    `APK 2.26.41.6`

-   :material-phone-in-talk: **[Sinalização de chamadas](WA_CALL_SIGNALING.md)**

    ---

    Stanzas de chamada, offer e call key, rekey, relay e caminho de mídia, chamadas em grupo, links, histórico de chamadas.

    `APK 2.26.41.6`

-   :material-cloud-upload: **[Upload de mídia](WA_MEDIA_UPLOAD.md)**

    ---

    media_conn, URLs de upload e download, chaves de mídia HKDF, AES-CBC + HMAC, retomada e retry, códigos de resultado, hardening nativo.

    `APK 2.26.41.6`

-   :material-sync-multiple: **[USync](WA_USYNC.md)**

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

-   :material-key-chain-variant: **[Segredos de mensagem](WA_MESSAGE_SECRETS.md)**

    ---

    messageSecret, chaves HKDF por caso de uso, reações, enquetes e eventos criptografados, extensões de stanza.

    `APK 2.26.41.6`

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

-   :material-credit-card-outline: **[Pagamentos](WA_PAYMENTS.md)**

    ---

    Tipos de mensagens de pagamento, camada de credenciais UPI/NPCI CL (Índia), doc_ids GraphQL, recusas/erros.

    `APK 2.26.41.6`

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

-   :material-binary: **[Codificação de Nó Binário](WA_BINARY_NODE_ENCODING.md)**

    ---

    Codec de stanza binário-XMPP abaixo do transporte: flags de frame, tabela de tag-bytes, layout de nó, compressão de strings, codificação de JID, token dictionary v3.

    `APK 2.26.36.1 (re-verified 2.26.45.10, 2.26.47.6)`

-   :material-xml: **[Stanzas XML](WA_XML_STANZAS.md)**

    ---

    Corpus de IQ RPC Smax da Web, dispatch de stanzas server-push, catálogo de namespaces `xmlns` do Android, protocolo VoIP `<call>`, SyncD, pareamento de companion.

    `WhatsApp Web 2.3000.1046183720 + Android 2.26.20.8`

-   :material-message-text-outline: **[Message Stanza Extensions](WA_MESSAGE_STANZA_EXTENSIONS.md)**

    ---

    Catálogo de atributos e child-nodes do stanza de mensagem, nós `biz`/`meta`/`bot`/`hsm`/`reporting`, inventário de 34 handlers de dispatch, tabela de uso incorreto pelo Baileys.

    `APK 2.26.35.8 (re-verified through 2.26.47.6)`

-   :material-graphql: **[GraphQL/Mex Query ID Reference](WA_GRAPHQL_MEX_IDS.md)**

    ---

    Todo `doc_id` conhecido nos 6 sistemas de query-ID first-party (`mex`, `www`, `facebook-schema`, `wamo`, `whatsapp-schema`, `whatsapp-client-persist`), mais a divergência de ID entre Android e Web.

    `APK 2.26.49.6`

-   :material-cube-outline: **[Native Libraries Reference](WA_NATIVE_LIBS.md)**

    ---

    Todas as 79 bibliotecas nativas `.so`: tamanho, exports, procedência, cobertura de decompilação, propósito inferred/found — cada uma com um `.zip` de código-fonte reconstruído para download.

    `APK 2.26.49.6`

-   :material-wrench-cog-outline: **[RE Methodology & Tools](WA_RE_METHODOLOGY.md)**

    ---

    O pipeline de análise estática por trás de cada report: extração de biblioteca nativa Superpack sem dispositivo, recuperação de nomes ofuscados, reconstrução de schema protobuf, decompilação nativa em massa.

    `APK 2.26.49.6`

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
