<!-- src-sha1: 5176949bb63572f741aea9c499cc8e25ba1eb9cd -->
# WhatsApp Local Storage: Shared Preferences — Full RE Report
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
**Escopo:** catálogo de `shared_prefs/` XML do Android: mecanismo de fábrica e nomenclatura, inventário de arquivos por área com dono/escritor/leitor e origem dos dados, famílias de chaves e tipos de valor dos arquivos estruturalmente importantes, prefs que guardam segurança/credenciais (somente nomes de chaves), catálogo de flags de ToS de IA, deriva por versão de 2.26.34.4 a 2.27.2.2, arquivos de terceiros e de mods, layout multiconta

---

## 1. Visão geral

`shared_prefs/*.xml` é a pequena camada chave/valor do armazenamento no dispositivo: XML de `SharedPreferences` do Android (`<map>` de entradas `boolean | int | long | float | string | set`), um arquivo por dono de funcionalidade. Bancos SQLite, backups, `files/` e caches são tratados em [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (a seção 8 dele é a tabela curta de fábrica + chaves; este relatório é o catálogo completo e o substitui para prefs). Este relatório acrescenta o inventário de arquivos, donos, origem dos dados e deriva por versão.

| Tópico | Onde |
|--------|------|
| Fábrica, nomenclatura, conjuntos especiais | seção 2 |
| Base de evidências por versão | seção 3 |
| Catálogo completo de arquivos por área | seção 4 |
| Famílias de chaves dos arquivos estruturais (ab-props, light prefs, startup, syncd, media_conn, ...) | seção 5 |
| Prefs de credenciais / chaves (somente nomes) | seção 6 |
| Catálogo de flags de ToS de IA | seção 7 |
| Prefs de telemetria / métricas diárias | seção 8 |
| Arquivos de terceiros e de mods | seção 9 |
| Deriva por versão, layout multiconta | seções 10-11 |
| Distinções importantes, notas e limites | seções 12-13 |

Tiers conforme o contrato do research archive: `found` = lido em um arquivo de prefs em uma raiz de dados do dispositivo, ou como string literal / ponto de chamada no APK; `inferred` = deduzido de nomes e fluxo; `unknown` = não resolvido. Nada aqui foi `tested` em runtime. Toda a análise é estática (smali/JADX do APK mais leituras somente de nomes de chaves em raízes de dados de dispositivos). **Nenhum valor é reproduzido**: sem números de telefone, JIDs, tokens, bytes de chaves, nomes de exibição, e-mails nem timestamps por usuário; apenas nomes de chaves, tipos de valor, nomes de arquivos e constantes estruturais não sensíveis (ids de enum, sentinelas, ids de parâmetros de protocolo).

Referências cruzadas: formato de rede de AB props [WA_AB_PROPS.md](WA_AB_PROPS.md); app-state sync [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md); chaves estáticas Noise [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md); OPAQUE / segurança da conta [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md); integridade do cliente / WAFFLE [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md); salt do tctoken [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md); rota de mídia [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md); username [WA_USERNAME.md](WA_USERNAME.md); Meta AI [WA_META_AI.md](WA_META_AI.md); Hatch/Muse [WA_HATCH_MUSE.md](WA_HATCH_MUSE.md); telemetria WAM [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md); interop [WA_INTEROP.md](WA_INTEROP.md); detecção de mods [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md).

---

## 2. Mecanismo

### 2.1 Fábrica e nomenclatura

| Fato | Tier | Versão |
|------|------|--------|
| Os prefs são abertos por um wrapper, não diretamente: `C033100h.A02(ctx, "<name>")` chama `c00r.A05("<name>")` | `found` | 2.26.36.1 |
| A maioria dos donos abre o arquivo de forma preguiçosa por meio de uma lambda de fábrica (`new C34481Ye(this, <caseNo>)`, o case de `invoke()` retorna os prefs); a classe que guarda esse campo é o dono/gerenciador | `found` | 2.26.36.1 |
| `C00S` (SharedPreferencesFactory, `A04(C00G, name)`) retorna uma implementação própria sobre `<dataDir>/shared_prefs/<name>.xml` (wrapper de arquivo `C052308r`), recorrendo ao `getSharedPreferences(name, 0)` do sistema se o diretório não puder ser criado | `found` | 2.26.41.6 |
| Os conjuntos de nomes com tratamento especial ficam em `AbstractC051008e` (conjuntos de flags `A02`/`A03`, conjuntos com escopo `A00`/`A01`/`A04`); semântica das flags de `C00G(boolean,boolean,boolean)` | `unknown` | 2.26.41.6 |
| O conjunto `A05` não pode ser criado por esta fábrica: `multi_account_metadata`, `group_history_usage`, `hatch_group_agent`, `hatch_group_agent_debug`, `smb_token_lockout_cooldown` (texto do erro: `Pref not allowed to instantiate using SharedPreferencesFactory, use MultiAccountSharedPreferencesFactory`). Literal de erro no smali (`X/03g`) e os cinco nomes ainda presentes | `found` | 2.26.41.6; literais reverificados em 2.27.2.2 |
| Os nomes dos arquivos principais derivam de `AbstractC051108f`: `com.whatsapp_preferences`, `com.whatsapp_preferences_light` | `found` | 2.26.41.6 |
| `SharedPreferencesUsageRepository` (`C052508t`) registra o tempo de carga por arquivo de prefs (`load`, `load2`), ignorando `ab-props`, `ab-props-back-up`, `ab-prechatd-props`, `ab-props-backup`, `dropped_wam_events`, `keystore` (telemetria sobre os próprios prefs) | `found` | 2.26.41.6 |
| `C09E` (classe-deus "Me"/prefs, obsoleta) envolve `com.whatsapp_preferences_light` (`C1WL` case 23); os wrappers `C1DH`, `C56902Wq`, `C0G1` são visões desse mesmo arquivo | `found` | 2.26.41.6 |
| O `com.whatsapp_preferences` padrão é o arquivo Android simples; `chatCounts` é um arquivo separado (`RP5`) | `found` | 2.26.41.6 |
| Alguns nomes são construídos em runtime e não têm um literal único: `acs_token_` + nome do serviço (`AcsTokenRepository`), `tos_acceptance_state_` / `tos_last_refresh_timestamp_` + sufixo `20210210`, nomes de reconstrução de `ab_table` | `found` | 2.26.36.1 / 2.27.2.2 |
| O formato em disco da implementação da fábrica (XML Android padrão?) não aparece no código da fábrica (só a extensão); as raízes de dados de dispositivos mostram XML Android padrão | código da fábrica `unknown`; arquivos `found` | 2.26.41.6 / dispositivo |

### 2.2 Tags de origem usadas no catálogo

| Tag | Significado |
|-----|-------------|
| `WA` | o código próprio do WhatsApp é dono do arquivo |
| `3P` | biblioteca de terceiros (Google/Firebase/WebView), não é código do WhatsApp |
| `Meta` | biblioteca compartilhada da Meta embutida no WhatsApp (`lacrima`) |
| `MOD` | não é do WhatsApp: artefato de mod no estilo WAEnhancer (seção 9.2) |

Vocabulário de origem dos dados usado na seção 4: **server** (resposta de IQ/GraphQL/MEX, push de config), **user** (configurações/entrada), **local** (contadores, rollups diários, flags de migração), **native** (escrito por uma `.so` via JNI). A origem é `found` onde o research archive cita um ponto de chamada, caso contrário `inferred` pelo papel do dono.

---

## 3. Base de evidências

| Fonte | Versão | Conteúdo | Tier |
|-------|--------|----------|------|
| Raiz de dados de conta de teste, 190 arquivos | 2.26.34.4 | nomes de arquivos, nomes de chaves, tipos de valor de 25 arquivos amostrados | `found` (dispositivo) |
| Raiz de dados de conta de teste, 193 arquivos | 2.26.36.1 | todos os 193 arquivos varridos estruturalmente; rastreio manual de dono/escritor/leitor de 15 arquivos relevantes para segurança | `found` (dispositivo + JADX) |
| Literais de nomes de chaves em smali/JADX | 2.26.41.6 | fábrica, tabelas de chaves da seção 8 de [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) | `found` |
| Reverificação de literais (smali) | 2.26.49.6 | chaves sys de ab-props, syncd, media_conn, enum de ToS, OHAI, keystore | `found` |
| Coleta da estrutura do dispositivo (`app-data-root`, atualizado a partir de 2.26.47.5) | 2.26.49.6 | 261 arquivos de nível superior, 158 arquivos por conta; somente nomes | `found` |
| Reverificação de literais smali, árvore apktool do consumer | 2.27.2.2 | todas as chaves estáveis abaixo; contagens de arquivos e valores não legíveis (sem raiz de dados) | `found` |
| Verificação por amostragem, árvores apktool do consumer + Business | 2.27.2.2 | literais de nomes de arquivos presentes nas duas builds (seção 10.3) | `found` |

Os ids de classes ofuscados neste relatório (`C266012a`, `X/0jX`, ...) são marcados com a versão pela coluna ou frase em que aparecem: os ids das seções 4 e 6 são de **2.26.36.1**, a menos que um id de 2.27.2.2 seja dado com sua própria tag. Os ids rotacionam a cada build e não foram resolvidos novamente para 2.27.2.2; são apenas localizadores.

---

## 4. Catálogo de arquivos por área

Dono = classe que abre o arquivo (ids de 2.26.36.1). As contagens por área vêm do inventário de 2.26.36.1 (193 arquivos); o dispositivo 2.26.49.6 tem 261 arquivos de nível superior (seção 10).

### 4.1 Feature flags / experimentos

| Arquivo | Dono (36.1) | Origem | Conteúdo / uso | Src |
|---------|-------------|--------|----------------|-----|
| `ab-props` | `C048807t` (ABProps) | server (IQ/GraphQL) + padrões estáticos | cache de valores A/B indexado por código numérico de config | WA |
| `ab-props-backup` (e o literal de nome `ab-props-back-up`) | `C048807t` | snapshot mais antigo de `ab-props` | cache de fallback | WA |
| `ab-prechatd-props` | `C05920Cd` | server (pre-chatd) | flags pre-chatd + chaves de exposição | WA |
| `ab-private-abprop` | `C0E7` | server (variante privada, `PrivateABExpFetcher`) | controle de experimentos privados | WA |
| `groupAbProps` | `C3YJ` (GroupABPropertiesManager) | server IQ por JID de grupo | props A/B em nível de grupo | WA |
| `ab_table_init_prefs` | `AbTableInit` | local | versão de init da reconstrução da agenda; **removido**, estado agora em `wa.db` `wa_props` (seção 10.2) | WA |
| `early_access_shared_prefs` | `C41893Ic3` | AB props | gate de acesso antecipado | WA |
| `epl_alpha_daily_prefs` | `C33947Esn` | AB props | gate alfa de pré-visualização antecipada | WA |
| `wafalco` | `C30568DMs` (Kaleidoscope) | server A/B | cache de flags do Kaleidoscope | WA |
| `field-stats-events-sampling` | `C0BK` | config | filtro de amostragem de telemetria | WA |
| `critical_event_client_prefs` | `C21S` | AB props + versão da build | regras de amostragem de eventos críticos | WA |

### 4.2 Estado central do app, registro, conta

| Arquivo | Dono (36.1) | Origem | Conteúdo / uso | Src |
|---------|-------------|--------|----------------|-----|
| `com.whatsapp_preferences` | `C00R` core | server IQ (testes AB) + local | `ab_props:hash_v2`, conjuntos de exposição offline, `file_date`, `file_index`, `perform_sync_manager_version`, `thread_id_start_times` | WA |
| `com.whatsapp_preferences_light` | variante light de `C00R` (`C09E`) | subconjunto de configurações do usuário, com muita identidade | ~239 chaves: privacidade, registro, ADV, push, nux, cron, emoji, loja de stickers (seção 5.2) | WA |
| `com.whatsapp_preferences_daily_events` | batcher de eventos diários | local | agregados de eventos diários | WA |
| `com.whatsapp_preferences_waffle_client_cache` | cache do WAFFLE | server IQ + local | estado de integridade/atestação do WAFFLE em cache | WA |
| `startup_prefs` | `O77` | usuário + ToS do servidor + NTP | estado de boot, flags de ToS, defasagem de relógio (seção 5.3) | WA |
| `reg_prefs` | `C06210Dp` (máquina de estados de registro) | entrada do usuário + server | código, elegibilidade de SMS, 2FA, e-mail, carimbos de EULA, estado do dispositivo (divisão por chave `inferred`) | WA |
| `register_phone_prefs` | `RegisterPhone` | entrada do usuário | código do país / entrada do telefone (lido por `C40797Hur` para log de transferência) | WA |
| `registration.app.phonenumberentry.RegisterPhone`, `registration.app.verifyphone.VerifyPhoneNumber`, `registration.verifyphone.VerifyPhoneNumber` | prefs de Activity / `C40942HyL` | usuário + OTP do server | estado de registro por Activity | WA |
| `regregistration_recovery` | `C723537o` | flags de ações do usuário | `has_sent_recovery_request_for_group_<jid>` por grupo | WA |
| `accounts_center_registration_prefs` | `AnonymousClass204` | registro no accounts-center | estado de erro de vinculação NTA | WA |
| `AccountDefenceLocalDataRepository_prefs` | `C40513Hp2` | fluxo de registro | tempos de espera de SMS/voz (throttle de account-defence) | WA |
| `multi_account_metadata` | `C28817CfO` | contadores/timestamps | estado de sessão multiconta; somente pela fábrica MultiAccount | WA |
| `switcher_prefs` | `C5Qi` | config do alternador de apps | estado de multitarefa | WA |
| `activation_sandbox_pref_file` | `C228989yr` | bootstrap | flag de sandbox + contagem de mensagens | WA |
| `connection_requests` | `C55P` | server IQ + usuário | estado das solicitações de pareamento de dispositivo vinculado | WA |
| `username_prefs`, `username_pin_upsell_banner` | `AbstractC06490Fo`, `C66W` | usuário + pull do servidor; máquina de estados de upsell | estado do username, impressão/dispensa do upsell de pin | WA |
| `user_notice_prefs`, `consent`, `tos_gating_prefs` | `C08E`, `C1177558b`/`IT7`, `AbstractC06490Fo` (ToSGating) | server IQ/GraphQL + ack local | avisos, flags de consentimento, throttle de fetch de ToS | WA |

### 4.3 Cripto, chaves, credenciais (somente nomes de chaves; seção 6)

| Arquivo | Dono (36.1) | Origem | Conteúdo / uso | Src |
|---------|-------------|--------|----------------|-----|
| `keystore` | `C266012a` (AuthKeyStore), `C17V` (AuthKeyRotationManager) | server (chaves de handshake, cota de rotação) + AndroidKeyStore | chaves estáticas Noise incl. chave PQ do servidor | WA |
| `wacrypto` | `CEZ`, migração `CNV` | local | flag de migração da semente de id do signed-prekey | WA |
| `nc_prefs` | `C0YP`, `C268012u` | chave de metadados fornecida pelo servidor | chaves de criptografia de metadados de contatos | WA |
| `migration_export` | `C30570DMu`, `C29158Cld` | handshake de exportação do servidor | material de chave pré-buscado da exportação criptografada de chats | WA |
| `ohai_key_config` | `C41897Ic7`, `HUF` | server (fetch de key-config OHAI) | suíte HPKE + chave do gateway | WA |
| `security_prefs` | `C13700e6` | sync de privacidade do servidor; cron diário | defense-mode, lockout, controle de upload de privacy-token | WA |
| `bot_pki_crl_prefs` | `DN7` | server IQ (entrega de certificado) | cadeia de certificados PKI de bots e blobs de CRL | WA |
| `canonical_ent_credentials` | `C29411Dn` | provisionamento de credencial de companion (HTTP/JSON) | credencial Meta ENT | WA |
| `fb_credentials_prefs` | `C18190m1` | mesmo caminho de provisionamento | credencial FB criptografada + certificados | WA |
| `account_linking_prefs` | `C18080lq` | resposta de XMPP IQ | tokens de integridade de pré-consentimento do WAFFLE | WA |
| `nta_bundle_cache` | `NtaBundleCacheManager` | MEX `MexGetCacheableUnlinkedBundleApi` | cache do cliente de vinculação de contas do WAFFLE | WA |
| `mft_trusted_device_prefs` | `L0X` | resposta de mutação GraphQL | blob do fator de dispositivo confiável | WA |
| `chat_lock` | `C13200dG` | ação do usuário | estado de bloqueio por chat | WA |
| `acs_token_WA_StatusMusic`, `acs_token_WA_StatusMusicReporting`, `acs_token_WA_Theia` | `AcsTokenRepository` (nome = `acs_token_` + serviço) | serviço de token ACS | token de auth ACS por serviço | WA |

### 4.4 Companion / dispositivos vinculados / sync

| Arquivo | Dono (36.1) | Origem | Conteúdo / uso | Src |
|---------|-------------|--------|----------------|-----|
| `syncd_prefs` | `C0UP` (SyncdPrefsManager) | estado de sync multi-dispositivo | FSM de bootstrap do app-state sync (seção 5.4) | WA |
| `companion_mode_prefs` | `C051408u` | store de mutações do app-state; evento de logout; local | `primary_features`, `previously_logged_out_from_primary`, `companion_syncd_critical_bootstrap_state` | WA |
| `device_capabilities` | `C721936w`, `C3FP` | ciclo de vida do pareamento; protobuf do handshake de capacidades | `registered_devices`, chaves de capacidade por dispositivo | WA |
| `group_member_tag_companion_device_capabilities` | `C78193Us` | local + sync do servidor | gating de member-tag em companions | WA |
| `linked_device_status_badge`, `cross_sell_desktop_app_pref` | `C28032CGg`, `AnonymousClass205` | IQ de dispositivo vinculado / local | badge de companion, upsell do desktop | WA |
| `linked_profiles_cache_pref`, `linked_profiles_private_cache_pref` | `C23410vP`, `C34491Yf` | IQ de vinculação de conta / companion | resolução de perfil, multiconta | WA |
| `contact_sync_prefs` | `C14430fe` (ContactSyncManager) | server IQ | backoff/último sync por domínio | WA |
| `contacts`, `contact_suggestions`, `contacts_restore_state` | `C1JX` (ContactStore), `C23129A7e`, `J88` | usuário + local; GraphQL; fluxo de backup | cache de contatos, sugestões, orquestração de restauração | WA |
| `ig_source_account_cache`, `invite_source_data_pref`, `invites` | `L49`(KT6), `C36941dF`, `C23190v2` | IQ de vinculação IG; convites do servidor | resolução da conta de origem, lista de convites | WA |
| `pixel_besties` | `C85463lw` | fluxo de pareamento de dispositivo | `device_identifier` do companion | WA |

### 4.5 Backup, transferência, armazenamento

| Arquivo | Dono (36.1) | Origem | Conteúdo / uso | Src |
|---------|-------------|--------|----------------|-----|
| `backup_prefs` | `D1O` (`C22090sX` em 41.6) | UI de configurações de backup + provedor | tamanho/status de backup por DB, provedor, flags de restauração (seção 5.5) | WA |
| `backup_ui_prefs` | `HXV` | UI de backup criptografado | estado efêmero de UI | WA |
| `chat_transfer_prefs` | `C14G` | configurações do usuário | config de transferência de chats | WA |
| `vault_backups` | `C30575DMz` | resolvedor de tier de backup | metadados de backup do vault (provedor/tier), cache do tamanho do DB de chats | WA |
| `pref_sticker_shared_file` | `C25659BAf` | usuário / estado do Drive | metadados de stickers compartilhados | WA |

### 4.6 Funcionalidades de mensagens e estado de UI

| Arquivo | Dono (36.1) | Origem | Conteúdo / uso | Src |
|---------|-------------|--------|----------------|-----|
| `status_prefs` | `C17540kw` | seleção do usuário | audiência/privacidade/destinatários do status | WA |
| `status_client_prefs` | `C24017Acb` | versão de migração | migração do arquivo de status | WA |
| `status_engagement_daily_preferences_v1` | `c0wx.A03` | métricas diárias do syncd | engajamento por status | WA |
| `status_logged_qp_events` | `C171577Zv` | conjunto de ids de eventos QP registrados | eventos de quick-promotion de status | WA |
| `status_ranking_prefs`, `BaseXGBRankerModelManager` | `C7Y1`, `AbstractC48403Lel` | estado de ranking; download de modelo ML do servidor | versões do modelo de ranking e de allowlist de status; blobs JSON por dia indexados por data do calendário | WA |
| `group_preferences`, `group_bulk_add`, `community_shared_pref` | `C34481Ye`/`AbstractC11500aP`, `C3V4`, `C68702wr` | server IQ (sync de push-name); contador nativo; usuário | configurações de notificação de grupo, UX de adição em massa, estado de comunidade | WA |
| `newsletter_prefs` | `C34501Yg`/`C3V0` | server GraphQL | estado de sync/migração de newsletters | WA |
| `disappearing_mode_prefs` | `C24775Ap0` | usuário + timestamp | estado do timer do modo de mensagens temporárias | WA |
| `stickers` | `C11080Zd` (StickerStore) | contadores de uso | contagens de envio/exclusão de stickers, flags de migração | WA |
| `ptt_prefs`, `ptv_prefs`, `conversationSketch`, `soccer_ball_reaction_animation_prefs`, `embeds_prefs`, `extensions_prefs`, `voicemail_pref` | `C65352rH`, `C190258Fx`, `C31023DdJ`, `AbstractC508127v`, `AnonymousClass205`, `C35811FkB` | local / native | taxa e estado de notas de voz/vídeo, telemetria de sketch, animação de reação, índice de embeds, salt de flows, voicemail | WA |
| `delay_handler_shared_preferences_v1`, `incoming_stanza_processing_cache_msgs`, `msg_attribute_pref_file`, `in_app_msg_source_pref_file` | `C34591Yp`, `AnonymousClass205`, `C48396Lec` | tarefas atrasadas nativas; stanzas do servidor; metadados do servidor | atraso de envio/fila, cache de dedup de stanzas, atributo de mensagem e roteamento de origem | WA |
| `badging_pref_file`, `receiver_logging_unprocessed_notifications`, `updates_tab_prefs`, `privacy_disclosure_*`, `privacy_highlight` | `C14930gU`, `C39638HWf`, `C78153Uo`, `C25910zj`/`C5Bu`, `C1KX` | subsistema de notificações; estado de UI; config do servidor | contagem de badge, backlog de notificações não processadas, estado de aba e de disclosure | WA |
| `subscription_ui_prefs`, `aura_ringtone_cleanup_prefs`, `aura_upsell_impression_prefs` | `C38831gO`, `C18780n0`, `C33516Ekz` | interação do usuário | estado de UI premium/upsell | WA |
| `bloks`, `com.whatsapp.psa.qp_surface` | `C29016Ciu`, `C39737HaU` | cache do Bloks; server GraphQL (QP/PSA) | cache de definições de componentes, impressões de superfícies QP | WA |
| `network_resources_pref`, `preloads_prefs`, `default-cask-metadata` | `C23950wS`, `C40322HlE`, `IER` (CaskCache) | estado de fetch de rede; init nativo | versionamento e remoção de cache/preload de assets | WA |
| `route_selector_prefs` | `C09100Qc` (RouteSelector) | server JSON (`media_conn`) | cache da rota de mídia (seção 5.6) | WA |
| `block_reasons_prefs`, `report_reasons_prefs` | `C82543fj`, `EvJ` | server GraphQL/JSON | strings localizadas de motivos de bloqueio/denúncia | WA |
| `biz_opt_out` | `C44721rk` | server IQ + local | opt-out de comércio de negócios por jid/marca | WA |

### 4.7 Chamadas

| Arquivo | Dono (36.1) | Origem | Conteúdo / uso | Src |
|---------|-------------|--------|----------------|-----|
| `voip_prefs` | `C14D` | detecção de câmera/codec/relay | JSON de capacidades por câmera, flags de suporte a codecs, `previous_call_peer_id` e `previous_relay_call_uuid` (identificadores; valores não lidos aqui) | WA |
| `voip_time_series_pref` | `C29469CrA` | agregador de analytics de VoIP | série temporal de qualidade de chamada | WA |
| `unacked_call_stanzas` | `C78153Uo` | buffer de stanzas XMPP | entrega confiável de eventos de chamada | WA |
| `outgoing_offer_tracker` | `C43561po` | log de usuário/pagamento | máquina de estados de oferta de pagamento (não é oferta de chamada, apesar do grupo em que apareceu) | WA |

### 4.8 Pagamentos

| Arquivo | Dono (36.1) | Origem | Conteúdo / uso | Src |
|---------|-------------|--------|----------------|-----|
| `com.whatsapp_payment_preferences` | `C14380fZ` | server IQ + usuário | prefs de método de pagamento, config UPI | WA |
| `payment_daily_usage_preferences`, `payment_handle_prefs`, `hybrid_payment_methods_used` | `EvT`, `C5KI`, `C262010m` | buckets diários nativos; estado de formulário; sync de uso | métricas de uso, lookup de handle, contagem de métodos por negócio | WA |
| `vpa_daily_prefs`, `vpa_payment_handle_prefs`, `vpa_txn_prefs`, `qr_code_daily_prefs`, `qr_code_txn_prefs` | `C5KI` | usuário + server (UPI) | estado de transações VPA/QR e limites diários | WA |
| `p2p_pills_thread_entry_point` | `AnonymousClass389` | interação do usuário | estado de UI de pagamento P2P | WA |

Veja [WA_PAYMENTS.md](WA_PAYMENTS.md) para a superfície de pagamentos em si.

### 4.9 IA

| Arquivo | Dono (36.1) | Origem | Conteúdo / uso | Src |
|---------|-------------|--------|----------------|-----|
| `meta_ai_prefs` | `C16590jJ`/`C24757Aoi` | server (GraphQL/IQ) + AB | modo de seleção de modelo, contadores de tooltip, timestamps de cota, JSON `serialized_model_selection_modes` | WA |
| `bonsai_prefs` | `C4EV` | entrada do usuário (migrado de age_experience) | aceitação de ToS por funcionalidade (seção 7) | WA |
| `ai_subscription_prefs` | `C205188rG` | server GraphQL | tier/créditos/benefícios | WA |
| `paa_prefs`, `wabai_consent_prefs` | `C5ZK`, `C717634u` | server GraphQL/IQ + consentimento | rastreamento de consentimento de IA (consumer, Business-AI) | WA |
| `foa_linking_eligibility_prefs_file`, `foanative_sharedprefs` | `C34491Yf`, `ModelSelectionRepository` | server | elegibilidade de vinculação Meta-AI (FOA), modos de seleção de modelo | WA |
| `ml_prefs` | `G59` (ExecutorchModelLoaderImpl) | carregador de modelos | gerenciamento de modelos de IA de integridade | WA |
| `tee_prefs`, `tee_test_prefs` | `C16670jR`, `C38441fk` | override de tier por config + expiração; config de teste | seleção de tier de TEE on-device (Theia) | WA |
| `music_prefs` | `C8XY` | server/GraphQL | ids de provedores de música para Theia/status (formato de identificador, não lido) | WA |
| `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*` (`wa_tethered_inbox_`, `wa_tethered_inbox_meta`, `wa_tethered_shortcake_recovery`) | n/a (introduzido após 36.1) | n/a | literais de nomes presentes no smali (1, 3, 2, 6 classes); conteúdo não lido | WA |
| arquivos de pref `hatch_*` / `muse_*` | n/a (introduzido após 36.1) | n/a | veja a seção 4.10 | WA |

### 4.10 Prefs de Hatch / Muse (novos desde 36.1)

O dispositivo 2.26.49.6 tem 87 arquivos novos (`hatch_*`, `muse_*`, `acs_token_WA_*`, `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*` e outros; `found`, somente nomes). Literais de nomes de arquivos de pref na árvore smali do consumer 2.27.2.2 (`found`; conteúdo não lido):

`hatch_abra_token_prefs`, `hatch_approval_notification_prefs`, `hatch_artifacts_library_prefs`, `hatch_connectors_cache`, `hatch_contacts_muse_status_prefs`, `hatch_linked_status_prefs`, `hatch_media_prefs`, `hatch_option_selections_prefs`, `hatch_pairing_prefs`, `hatch_peer_pairing_prefs`, `hatch_seen_artifacts_prefs`, `hatch_spaces_prefs`, `hatch_vm_type_hint_prefs`; `hatch_group_agent` e `hatch_group_agent_debug` só podem ser criados pela fábrica MultiAccount (seção 2.1). O propósito de cada um é `inferred` pelo nome; veja [WA_HATCH_MUSE.md](WA_HATCH_MUSE.md).

### 4.11 Telemetria e métricas diárias

| Arquivo | Dono (36.1) | Origem | Conteúdo / uso | Src |
|---------|-------------|--------|----------------|-----|
| `wam_prefs`, `wamo_afs_pref`, `WAMO_PREFERENCES` | `C24758Aoj`, `C41889Ibz`, `C08E` | coletor WAM; estado AFS; WAMO + AB do servidor | cache de métricas de analytics, flush assíncrono, amostragem/toggles | WA |
| `chatCounts` | `L49`/`C13130d9` | contadores locais + WAM | contadores por chat, `thread_user_secret` (seção 5.7) | WA |
| `bizIntegrityTelemetry`, `biz_integrity_logger`, `biz_integrity_logger_settings` | `C38340GoT`, `PTF`, `C51907NLt` | pipeline de envio/recebimento | `thread_user_secret` do WAM + hora de início; contagens diárias de mensagens/threads por negócio; hashes de mensagens entregues | WA |
| `integrity_ai_inference_daily` | `E7T` | inferência de IA nativa | analytics de inferência de IA de integridade | WA |
| `thread_interaction_{Ai,Biz,CoreConsumer,Integrity,Notification,PrivateIntegrity,Voip}ThreadInteractionData`, `thread_interaction_conf`, `thread_interaction_at_creation_store` | `C48460Lfi` (ThreadInteractionFactory) | pontuação de engajamento por domínio; ts de criação + varredura CMC | pontuação de engajamento de threads por domínio | WA |
| `media_bandwidth_shared_preferences_{new,v2,v4}`, `media_daily_usage_preferences_v1`, `media_engagement_daily_preferences_v1`, `media_user_engagement_daily_preferences` | `C173897dq`, `C181387rM`, `C173537dE`, `C8EP`, `C184347wb`, `C7XC` | amostras de largura de banda; logs diários | adaptação de bitrate/qualidade, analytics de engajamento de mídia | WA |
| `time_spent_prefs`, `time_spent_logging_prefs`, `thread_switch_counter`, `chat_message_engagement_pref`, `chat_display_name_logging` | `C34521Yi`, `C1D7`, `C0GS`, `C28244CPb`, `DNC` | rastreador de presença; contadores | métricas de tempo de engajamento e de troca de thread | WA |
| `single_emoji_message_daily_logging_pref`, `transcription_daily_logger`, `about_consumption_daily_logger`, `entry_point_conversions_for_sending`, `daily_metrics_prefs`, `offline_resume_metrics`, `ctwa_user_journey_metadata`, `mc_fetch_tracker` | `C23960wT`, `L49`/`KG3`, daily logger, `C08E`/`C30989Dck`, `AnonymousClass122`, `C38011f2`, `ECD`, `C34461Yc` | contadores nativos/locais | métricas de rollup diário e de funil | WA |
| `core_health_event_pref_file`, `app_health`, `anr_shared_prefs`, `ntp-scheduler`, `i_infra_prefs`, `instrumentation` | `C25539B5o`, `C66142sf`, `C28299CRn`, `CP6`, `C66212sm`, `C36381cK` | eventos de startup nativos; ciclo de vida; contadores NTP | partida a frio/morno, wakeups, carimbos de saída de síntese do audio-NR, heartbeat de sincronização de hora, empacotamento do dispositivo | WA |

### 4.12 Terceiros e compartilhados da Meta

| Arquivo | Origem | Conteúdo / uso |
|---------|--------|----------------|
| `com.google.android.gms.appid` | `3P` Play Services | id de instância do app no Play |
| `com.google.firebase.messaging` | `3P` FCM | estado de token/assinatura do FCM |
| `com.google.mlkit.internal` | `3P` ML Kit | id de instância do SDK + metadados de modelos |
| `FirebaseHeartBeat<base64>` | `3P` Firebase | heartbeat; o nome do arquivo embute uma string base64 de projeto/instalação (não decodificada aqui) |
| `AwOriginVisitLoggerPrefs`, `WebViewChromiumPrefs` | `3P` Android WebView | analytics do WebView, flags de feature/versão |
| `lacrima` | `Meta` Lacrima crash reporter | eventos de crash, carimbo de boot, id de usuário entre apps (formato de identificador, não lido); veja [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) 10.2a para os arquivos de cache do Lacrima |

---

## 5. Famílias de chaves dos arquivos estruturais

### 5.1 Família `ab-props` (levantamento 2.26.34.4, dispositivo 2.26.49.6, literais 2.27.2.2)

| Família de chaves | Tipo | Significado | Versão |
|-------------------|------|-------------|--------|
| `<numeric code>` (string numérica pura, p. ex. 5 dígitos) | boolean / int / string / float / long | valor de AB prop em cache pelo código de rede; os nomes nunca saem do cliente, o código é a chave do cache (corresponde a [WA_AB_PROPS.md](WA_AB_PROPS.md)) | 34.4; 6.321 chaves numéricas em 6.357 linhas (boolean 5.180, int 891, string 242, float 36, long 3, um set) |
| `<code>_expo_key` | string | token de log de exposição por prop (subconjunto de códigos); propósito `inferred` | 34.4: ~20 códigos; dispositivo 49.6: 412 entradas |
| `ab_props:sys:last_daily_expo_key_update` | long | carimbo do refresh diário da chave de exposição | `found` em 49.6 e nos literais de 2.27.2.2 |
| `ab_props:sys:refresh`, `:config_key`, `:fetch_attemp_count` (typo preservado), `:last_error_code`, `:last_exposure_keys` (set), `:private_experimentation_id` | long / string / int / set | controle de fetch | `found` literais 2.27.2.2 |
| `ab_props:sys:last_version`, `:last_refresh_time`, `:config_hash`, `:fetch_app_version` | variados | presentes como literais em 2.27.2.2; no dispositivo 49.6 `last_version` e `fetch_app_version` aparecem apenas em `ab-props-backup`, e `last_refresh_time`/`config_hash` em nenhum arquivo ab-props | literais `found` 2.27.2.2; dispositivo `found` 49.6 |
| `mc_expo:sys:ab_key`, `mc_expo:sys:last_exposure_keys` | string / set | segundo namespace de chaves de exposição | `found` dispositivo 49.6 e literais 2.27.2.2 |
| `ab_private_props:sys:last_assigned_codes`, `:last_read_time_ms`, `:last_fetch_time_ms` | string / long | controle de `ab-private-abprop` (7 chaves no dispositivo 49.6) | `found` |
| `ab-prechatd-props` | n/a | 34.4: uma chave (`last_daily_expo_key_update`); dispositivo 49.6: mapa vazio de 65 bytes. O literal do nome do arquivo ainda é usado em 2.27.2.2; se ele está vazio lá é `unknown` | `found` / `unknown` |
| `com.whatsapp_preferences`: `ab_props:hash_v2` (string JSON), `ab_offline_props:offline_exposure_strings`, `ab_offline_props:offline_exposure_hash_strings` (sets de rótulos de coorte delimitados por pipe) | string / set | hash de integridade do catálogo e coortes de exposição offline (valores não reproduzidos) | `found` 34.4 / 49.6 |
| `groupAbProps`: `<groupJid>_<code>_value`, `_lastRefreshHash`, `_nextRefreshTimeInSeconds`; adicionados `_<code>_exposureKey`, `_lastExposureKeyUpdateTime`, `_exposureKeysSet` (prefixos hifenizados `N-N@g.us` também ocorrem) | boolean / string / long / set | props em nível de grupo, indexadas por JID de grupo (JID não reproduzido) | 34.4 sufixos base; extras `found` 49.6; os cinco literais `found` 2.27.2.2 |

Verificação cruzada (`found` 34.4, apenas correspondência de código): `groupAbProps` carrega os códigos **27025**, **23245**, **23246**, **28358**, que correspondem a quatro das props em nível de grupo de [WA_AB_PROPS.md](WA_AB_PROPS.md) (`poll_hide_voters_enabled_group_level`, `group_history_send_group_level`, `group_history_settings_toggle_ui_group_level`, `poll_creator_edit_enabled_group_level`). Que essas sejam "a mesma prop" entre clientes é `inferred`. Os códigos **31456**, **29275**, **21609** não tiveram correspondência nessa tabela (`inferred`: props de grupo mais novas que o snapshot de AB-props).

### 5.2 `com.whatsapp_preferences_light` (levantamento 34.4: 490 linhas, ~239 chaves)

Tipos: boolean 62, int 49, long 80, string 291 ocorrências, um map, 3 sets. Um manifesto das áreas de funcionalidade rastreadas localmente; somente nomes de chaves.

| Tema | Nomes de chaves | Tipo |
|------|-----------------|------|
| Configurações de privacidade | `privacy_linkpreview`, `privacy_status`, `privacy_groupadd`, `privacy_channelcreation`, `privacy_calladd`, `privacy_profile_links`, `privacy_online`, `privacy_last_seen`, `privacy_profile_photo`, `privacy_stickers`, `privacy_cover_photo`, `privacy_channelview`, `privacy_setting_messages_brigading`, `read_receipts_enabled` | enum int (todos/contatos/ninguém) / bool |
| Batching de tctoken | `privacy_token_batch_offset_sec`, `privacy_token_last_batch_time_sec`, `nct_salt` (41.6) | long / salt; veja [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md) |
| Registro / identidade desta instalação | `registration_jid`, `registration_lid`, `cc`, `ph`, `self_lid`, `new_jid`, `registration_state`, `registration_initialized_time`, `registration_success_time_ms`, `registration_wipe_info_timestamp`, `reg_attempts_check_exist`, `reg_attempts_generate_code`, `reg_attempts_verify_code`, `registration_push_notif_code`, `registration_biz_registered_on_device`, `previous_registration_action`, `previous_registration_screen`, `pref_country_code_of_logged_out_user`, `pref_phone_number_of_logged_out_user` | string / int / long / bool; limpos por `RegistrationManager.A0I` (41.6); valores omitidos |
| ADV / id do telefone | `adv_raw_id`, `adv_current_key_index`, `adv_timestamp_sec`, `adv_last_device_job_ts`, `phoneid_id`, `phoneid_timestamp`, `phoneid_last_sync_timestamp` | misto; valores omitidos |
| Push / adjacente a identidade | `self_user_name`, `push:push_pkey_data`, `push:push_pkey_generate_ts`, `push:most_recent_push_received_ts`, `push:recent_push_ts`, `push:recent_push_transport`, `encrypted_rid`, `c2dm_reg_id`, `c2dm_app_vers` | string / long; valores omitidos |
| Toggles de funcionalidades | `input_enter_send`, `has_ever_set_color_scheme`, `has_ever_set_wallpaper`, `has_ever_set_chat_theme`, `has_sent_gif`, `md_messaging_enabled`, `archive_v2_enabled`, `notify_new_message_for_archived_chats`, `is_last_video_autoplay_mute`, `signal_protocol_store_is_new`, `underage_account_banned`, `spam_banned` | bool |
| Nux de onboarding | `qr_education`, `ephemeral_nux`, `ephemeral_kic_nux`, `group_status_creation_tooltip_nux`, `show_nux_group_status_v2`, `wac_intro_shown`, `show_account_switching_toast` | bool / int |
| Controle de cron | `last_read_conversation_time`, `last_login_time`, `last_daily_cron`, `last_daily_event`, `last_heartbeat_login`, `last_app_open_timestamp`, `next_daily_cron_catchup`, `next_randomized_daily_cron`, `app_background_time` | long |
| Emoji / teclado | `top_emojis`, `emoji_search_algorithm_version`, `emoji_dictionary_info`, `wa_dictionary_version`, `expressions_keyboard_selected_tab`, `expressions_tray_peek_height_portrait`, `keyboard_height_portrait`, `interface_font_size` | string / int |
| Sync da loja de stickers | `sticker_store_last_fetch_time`, `sticker_store_etag`, `sticker_store_backoff_time`, `sticker_store_backoff_attempt`, `sticker_picker_initial_download` | long / string / int |
| Concessões de permissões de runtime | `android.permission.ACCESS_FINE_LOCATION`, `android.permission.ACCESS_COARSE_LOCATION`, `android.permission.POST_NOTIFICATIONS` | string (carimbo de concessão, `inferred`) |

Cerca de 150 outras chaves (hashing de notificações de chamada, tokens de backup, verificação autoconf/FEO2, timers de localização em tempo real, contadores de sync de entrada em grupos, cache de países elegíveis para música, ciclo de upsell do pin de username) não foram enumeradas (`unknown`, listadas na seção 13).

### 5.3 `startup_prefs` (36 chaves em 34.4)

| Chave / família | Tipo | Significado | Versão |
|-----------------|------|-------------|--------|
| `registration_state` | enum int | FSM de registro; predicados de `C06810Gk` testam 0/1 inicial, 3, 4, 5, 8 (flash verify), 12, 15, 17 (OTP por e-mail), 20, 23 | `found` 41.6 |
| `startup_migrated_version` | int | alvo de migração **20** em 2.26.41.6, **21** em 2.27.2.2 (`WaStartupSharedPreferences` compara com `0x15`, registra `upgrade from: N to: 21`, executa a lista de migrações abaixo do alvo) | `found` |
| `master_tos_accepted`, `smb_master_tos_accepted`, `ai_open_group_tos_accepted`, `ai_studio_tos_accepted`, `ai_tee_group_tos_accepted`, `ai_world_tos_accepted`, `ai_privacy_tos_accepted`, `ai_group_call_tos_accepted`, `side_chat_tos_accepted`, `incognito_tos_accepted`, `bonsai_agent_tos_accepted`, `bonsai_invoke_tos_accepted`, `bonsai_meta_ai_shortcut_tos_accepted` | bool | espelho local da aceitação de ToS de IA (seção 7); flags `*_discover_tos_accepted` existem apenas em 34.4 | `found` 34.4; literais 2.27.2.2 em `X/1ec` |
| `app_lock_auth_needed`, `is_following_newsletters`, `privacy_group_creation_enabled`, `paa_from_pma_in_overflow_menu` | bool | estado de funcionalidade/bloqueio | `found` 34.4 |
| `async_tasks_pending_for_version_change`, `run_on_connect_tasks_for_version_change` | bool | gates de tarefas de mudança de versão | `found` 34.4 |
| `force_db_check`, `force_wadb_check` | bool | força verificação de integridade de msgstore / `wa.db` (limpas por `C0HS.BoJ`, `C12650bW.onCreate`) | `found` 41.6 |
| `pending_repair_db_name`, `_db_file_id`, `_corruption_type`, `_attempt_count`, `_request_id`, `_timestamp`, `_gate_suppressed` | string / int / long / bool | fila de reparo de banco de dados | `found` 41.6 |
| `client_server_time_diff`, `client_ntp_time_diff` | long | defasagem de relógio (ms) | `found` 34.4 |
| `pref_device_type`, `registration_device_id` (ordinal pequeno), `profile_photo_thumb_id`, `profile_photo_full_id`, `privacy_dependent_account_messages`, `most_recent_navigated_to_home_tab_id`, `year_class_cached_value_pref`, `year_class_cached_value_2016_pref`, `version` (string da versão do app), `privacy_fingerprint_enabled`, `night_mode` | misto | estrutural | `found` 34.4 / 41.6 |
| `push_name` | string | nome de exibição próprio | somente a chave; valor omitido |

### 5.4 `syncd_prefs`

| Chave | Tipo | Versão / nota |
|-------|------|---------------|
| `syncd_dirty`, `syncd_bootstrap_state`, `mutation_counter`, `is_syncd_pure_lid_session` | int / int / long / bool | 34.4; literais em `X/0jX` / `X/0l8` em 2.27.2.2 |
| `syncd_first_companion_reg_logging_time`, `syncd_last_device_reg_time` | long | 34.4; `syncd_last_device_reg_time` em `X/0eu` em 2.27.2.2 |
| `syncd_bootstrapped_mutations` | set de ~51 nomes de tipos de mutação (p. ex. `setting_chatLock`, `thread_pin`, `mute`, `archive`, `label_edit`, `call_log`, `star`, `interactive_message_action`, `device_capabilities`, `lid_contact`, `waffle_account_link_state`) | 34.4; no dispositivo 49.6 aparece apenas na cópia por conta |
| `syncd_dirty_reason`, `syncd_failure`, `syncd_last_companion_dereg_time`, `syncd_last_companion_dereg_logging_time`, `syncd_last_lthash_consistency_check_time`, `syncd_has_logged_snapshot_mac_mismatch_in_patch` | misto | adicionadas após 34.4 (`found` 49.6; literais inalterados em 2.27.2.2) |

Se `syncd_bootstrapped_mutations` é igual à lista de tipos de ação de [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md) não foi comparado por diff (`unknown`; os nomes sugerem que sim, `inferred`). O `syncd_prefs` de nível superior tem apenas 3 chaves no dispositivo 49.6, então a maioria das chaves é por conta ou depende do estado.

### 5.5 `backup_prefs` (44 chaves em 34.4)

| Família de chaves | Tipo | Significado |
|-------------------|------|-------------|
| `<db>_backup_size`, `<db>_backup_status` para `wa-db`, `stickers-db`, `commerce-db`, `chat-settings`, `status_db`, `chatlock_backup`, `payment-backgrounds-v2`, `offloaded-media.db`, `avatar-token` | long / enum int | controle de backup por banco de dados |
| `gdrive_state`, `backup_provider`, `backup_encryption_method`, `encrypted_backup_fleet_migration_state`, `encrypted_backup_num_attempts_remaining`, `google_restore_result`, `msg_restore_timestamp`, `last_seen_app_version`, `device_backup_integration_enabled`, `cloud_api_type` (p. ex. um rótulo de provedor), `gdrive_setup_user_prompted_count` | int / string / long / bool | estado de provedor e restauração (`C22090sX`, 41.6) |
| `blocking_restore_in_progress`, `restore_was_skipped`, `restore_funnel_logging_enabled`, `restore_second_verification_needed`, `is_new_device_backup_user`, `force_base_backup_after_lid_migration` | bool | flags de restauração |

### 5.6 `route_selector_prefs`

Uma chave, `media_conn` (string, JSON). O JSON também carrega um token de autenticação e um token de IP, então o valor nunca é reproduzido. Nomes de campos (`found` 34.4, 49.6, 2.27.2.2; classes `X/26p`, `X/1o7`): `auth_token`, `conn_ttl`, `auth_ttl`, `max_buckets`, `hosts` (array de `{hostname, ip4, ip6, fallback_hostname, fallback_ip4, fallback_ip6, download_buckets, type, force_ip}`), `send_time_abs_ms`, `last_id`, `is_new`, `max_autodownload_retry`, `max_manual_retry`, `ip_token`, `set_ip_token`; 2.27.2.2 também mostra os literais `type`, `upload`, `download`. Contexto de rede: [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md). Lição: um nome de arquivo de aparência estrutural ainda pode esconder um token dentro de um valor string JSON.

### 5.7 Pequenos arquivos estruturais

| Arquivo | Chaves (tipos) | Notas |
|---------|----------------|-------|
| `chatCounts` | contadores por chat; `thread_user_secret` (32 bytes aleatórios, base64) | `WamThreadIdManager` faz HMAC dos ids de thread com o segredo; `RP5.A0w` o mantém após um reset (41.6); literal em 2.27.2.2 |
| `critical_event_client_prefs` | `build_version` (int), `critical_event_client_config` (string: ~50 triplas `<event>:<sample-rate>:<epoch-ms>` unidas por `;`) | regras de amostragem, carimbos de refresh de config; literais `X/7RO` (2.27.2.2) |
| `security_prefs` | `defense_mode_enabled`, `defense_mode_server_enabled`, `eavesdrop_detection_enabled`, `lockout_*` por categoria (bool), `privtok_reliability_last_upload_msec` (long) | `lockout_*` e defense-mode escritos por `C24420AjD.Bpz(Map)` a partir de um sync de privacidade do servidor; carimbo de upload por `C24044Ad3` (tag `PrivacyToken`) no cron diário |
| `tos_gating_prefs` | `tos_acceptance_state_<suffix>` (enum int), `tos_last_refresh_timestamp_<suffix>` (long), `tos_fetch_iteration`, `request_refresh_rate_seconds` | o sufixo é `20210210`, construído como prefixo + sufixo; o campo "seconds" tem escala de milissegundos (1 dia), incompatibilidade de nome/unidade `inferred` |
| `username_prefs` | `username_reservation_state` (enum string), `username_ever_reserved`, `username_ever_created`, `username_pin`, `is_username_revoked`, `is_teen_account` | `username_fetched` (34.4) não é um literal em 49.6 nem em 2.27.2.2; no dispositivo 49.6 `username_ever_reserved` e `username_fetched` estavam ausentes e `username_ever_created` presente |
| `interop_ui` | `unified_inbox_option`, `who_can_add_me_to_interop_groups` (enums int), `has_previously_onboarded` (bool), strings de nomes de apps com chave numérica, set `optedInIntegratorNames` | literal `has_previously_onboarded` em `InteropSettingsMainFragment`, `X/Juj` (2.27.2.2); ausente no dispositivo 49.6 |
| `interop_badge_prefs` | `pref_interop_badge_{home,setting,account,third_party_chats}_state` (int) | literal 2.27.2.2 `found` |
| `newsletter_prefs` | `newsletter_status_self_reactions_fetched`, `newsletter_message_received`, `newsletter_migrated_version`, `newsletter_multi_admin_nux`, `newsletter_wrong_ref_cleanup_version`, `newsletter_my_reactions_fetched`, `reco_newsletters_are_interest_filtered` + um long | 34.4 |
| `disappearing_mode_prefs` | `disappearing_mode_duration_int` (segundos), `after_read_duration_int`, `disappearing_mode_timestamp` | 34.4 |
| `embeds_prefs` | `pref_key_index_state_version` (int), `pref_key_oldest_to_be_indexed_ts` (long; `Long.MAX_VALUE` é a sentinela de "não definido") | 34.4 |
| `block_reasons_prefs` | `biz_block_reasons` (JSON de rótulos localizados), `_language`, `_country`, `_version`, `_api_back_off_days`, `_api_cooling_timestamp` | 34.4 |
| `contact_sync_prefs` | longs de backoff/full-sync por domínio para `text_status`, `reachability`, `delta`, `contact`, `sidelist`, `disappearing_mode`, `business`, `lid`, `devices`, `status`, `payment`, `bot`, `picture`; `contact_version` (int); uma chave guarda um valor com formato de e-mail (chave omitida aqui, valor nunca lido) | 34.4 |
| `network_resources_pref` | 76 chaves `int downloadstate/<asset-id>`, único valor observado 3 (sentinela de concluído, `inferred`) | 34.4 |
| `stickers` | contadores de uso int (`sticker_send_count`, `sticker_send_from_favorites_count`, `sticker_pack_delete_count`, ...), flags bool de migração (`third_party_sticker_migration_completed`, `third_party_sticker_cache_cleanup_completed`, `pref_avatar_workers_cancelled`) | 34.4 |
| `meta_ai_prefs` | `meta_ai_selected_mode` (enum int), `ai_default_bot_ftux_state`, `meta_ai_overscroll_tooltip_count`, `meta_ai_threads_tooltip_seen`, `straw_hat_ab_prop_state` (bool; flag espelhada de AB, `inferred`), `meta_ai_premium_model_quota_exceeding_ts`, `serialized_model_selection_modes` (JSON: id/tipo/título/subtítulo/ícone do modelo), `model_selection_last_fetch_ts` | 34.4 |

---

## 6. Prefs de credenciais e chaves (somente nomes)

Nenhum valor desses arquivos é reproduzido nem foi lido para este relatório além de nomes de chaves. Os ids de dono/escritor/leitor são de 2.26.36.1 (`found`), salvo indicação.

| Arquivo | Chaves / estrutura | Escritor (fonte dos dados) | Leitor / uso | Tier |
|---------|--------------------|----------------------------|--------------|------|
| `keystore` | `client_static_keypair_enc`, `client_static_keypair_pwd_enc`, `client_static_keypair_enc_success`/`_failed`, `can_user_android_key_store`, `server_static_public` (X25519 de 32 bytes), `server_static_pq_public` (chave pública PQ KEM de ~800 bytes), `remaining_auth_key_rotation_attempts`, `last_failed_/last_succeeded_auth_key_rotation_attempt`, `android_key_store_verified_failures` | `C266012a.A0B()` sela o par de chaves estáticas Noise do cliente com o AndroidKeyStore (JNI); `_pwd_enc` é o fallback por KDF de senha usado quando `can_user_android_key_store=false`; rotação `C17V`: cota vinda da resposta do IQ de auth-key, backoff de retry de 30 min, intervalo mínimo de 24 h | Chaves estáticas do handshake Noise; recuperação quando o limiar de falhas é ultrapassado. Mapeamento de decrypt/Baileys: [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) 5.1 (`tested` lá, 2.26.36.1) | `found`; literais 2.27.2.2 `X/2H6`, `X/18W`, `X/OYR`, `X/18a` |
| `ohai_key_config` | `id`, `kem`, `kdf`, `aead`, `public_key`, `expiration_date` | fetch de key-config OHAI (`WaOhaiHttpClient`, `X/HcW` em 2.27.2.2); ponto de escrita real não visível em Java | `HUF` (gerenciador OHAI) encapsula requisições de Private Processing. Ids observados no dispositivo 36.1: `kem=32` (DHKEM X25519 / HKDF-SHA256), `kdf=1` (HKDF-SHA256), `aead=1` (AES-128-GCM), `id=150`; isso corrige uma suposição anterior de ChaCha20-Poly1305. Os valores vêm do servidor e não foram relidos em 2.27.2.2 | campos `found`; ponto de escrita `inferred` |
| `nc_prefs` | `encryption_secret_key`, `encryption_secret_key_list` (conjunto de rotação com ids de chaves), `Base64(protobuf)` | `C268012u.A05()` a partir de uma chave de metadados fornecida pelo servidor | `C268012u.A01()/A02()` criptografam/descriptografam ClientContactMetadata; `A04()` limpa | `found` |
| `migration_export` | `/export/enc/prefetched/{owner, version, account_hash, server_salt, seed, last_fetch_time}` | `C29158Cld.A02()` a partir de um handshake de exportação do servidor | `A01()` deriva as chaves de criptografia da exportação (`seed` material base, `server_salt` salt de KDF); `A08()` apaga as chaves ao concluir | `found` |
| `wacrypto` | `signed_prekey_id_seed_migration_completed` (bool) | `CNV.A00()` migração local | controla a geração de id de signed-prekey Signal legada vs baseada em seed | `found` |
| `canonical_ent_credentials` | `fb_id`, `access_token`, `password`, `timestamp_ms`, `ttl_seconds`, `analytics_claim`, `user_lid` | `C29411Dn.A05` via `CanonicalUserCompanionDeviceManager.onCredentialsReceived(...)` (provisionamento de credencial de companion por HTTP/JSON, shim `C18180m0` = FBCredentialsStore) | `A00()` lê uma struct de credencial, controlada por `A04()` (o `user_lid` armazenado deve corresponder ao LID da conta atual) e AB props. Lado Meta-account do login; o lado WhatsApp é OPAQUE | `found` |
| `fb_credentials_prefs` | `pref_fb_user_credentials_encrypted` (blob JSON criptografado), `pref_fb_user_certs_encrypted`, `pref_fb_canonical_credential_validation_status_<id>` | `C18190m1.A01()` a partir do mesmo caminho de provisionamento, criptografado via `C18270m9.A01()` | `C18180m0.A03()` descriptografa; vínculo WAFFLE/accounts-center | `found` |
| `account_linking_prefs` | `pre_consent_bloks_integrity_{timestamp, disclosure_id, df_token, enc_token, jurisdiction}` (df/enc Base64; vazio no dump) | `C139275yi` (handler `BloksPreConsentGraphqlIntegrityCheck`) a partir de uma resposta de XMPP IQ | `C118705Cl.A00()` alimenta a validação de vínculo do WAFFLE | `found` |
| `nta_bundle_cache` | `encrypted_bundle`, `eligibility_flags` (proto JSON), `data_checksum`, `wa_rpc_session_id`, `schema_version` (2), `cache_ttl_sec`, `last_refreshed_ts` | `NtaBundleCacheManager.A02` após o MEX `MexGetCacheableUnlinkedBundleApi.A00()` | `A04()` pré-carga; a validação de TTL `A00()` (`now - last_refreshed >= cache_ttl*1000`) controla o bundle criptografado de conta aninhada | `found` |
| `mft_trusted_device_prefs` | `tdf_shared_prefs_key` (JSON: vínculo do dispositivo + `family_device_id`) | `L0X` a partir da mutação GraphQL `fbpay_create_authentication_ticket_based_factor` | fator de dispositivo confiável | `found` |
| `bot_pki_crl_prefs` | `whatsapp_feature/crl-data`, `whatsapp_simple_signal/crl-data`, `crl-fetched-at`, `crl-next-update` | `DN7` a partir de um IQ de entrega de certificado do servidor | cadeia de certificados PKI de bots + CRL (material público de CA, blobs omitidos) | nomes de chaves `found` |
| `security_prefs` | seção 5.7 | `C24420AjD`, `C24044Ad3` | `C13700e6.A02(id)` controla a aplicação de privacidade, a UI de defense-mode, a detecção de eavesdrop | `found` |
| `device_capabilities` | `registered_devices` (set de JIDs de dispositivos companion), por dispositivo `chat_lock_support_level:<deviceJid>`, `member_tag_{sender,receiver}_enabled`, `contact_refresh_supported` | `C721936w.A03(Set)` no ciclo de vida do pareamento; `C3FP.Bgx(DeviceJid, caps)` a partir do protobuf do handshake de capacidades do dispositivo | `C721936w.A01()`; ints por dispositivo controlam a aplicação do chat-lock e a UI de capacidades. Contexto de dispositivo vinculado: [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) | `found` |
| `companion_mode_prefs` | `primary_features` (StringSet), `previously_logged_out_from_primary`, `companion_syncd_critical_bootstrap_state` | `C25547B5w` (a partir das flags protobuf `primaryFeature_`), `C0SG` (evento de logout), `C051408u` | flags de sync/bootstrap do companion, identidade assinada | `found` |
| `acs_token_*` | única entrada de token por serviço ACS | `AcsTokenRepository` | auth ACS por serviço | nome `found`; conteúdo não lido |

Outros arquivos que guardam valores com formato de identificador (nomes de chaves anotados, valores não lidos): `voip_prefs` (`previous_call_peer_id`, `previous_relay_call_uuid`), `pixel_besties` (`device_identifier`), `lacrima`, `music_prefs`, `com.whatsapp_preferences_light` (chaves de identidade acima).

---

## 7. Catálogo de flags de ToS de IA

Dois espelhos: `bonsai_prefs` guarda `ai_entry_point_<NAME>_TOS` (int, marcador de versão de ToS `YYYYMMDD`) ou booleanos simples; `startup_prefs` guarda booleanos `*_tos_accepted` (seção 5.3). Dono `C4EV` (bonsai, 36.1); classe de startup `X/1ec` (2.27.2.2).

| Era | Nomes | Tier |
|-----|-------|------|
| 34.4 (`bonsai_prefs`, 15 chaves) | `MASTER_TOS`, `AI_OPEN_GROUP_TOS`, `AI_OPEN_GROUP_DISCOVER_TOS`, `AGENT_TOS`, `AI_PRIVACY_TOS`, `INVOKE_TOS`, `SIDE_CHAT_TOS`, `AI_TEE_GROUP_TOS`, `AI_STUDIO_TOS`, `META_AI_SHORTCUT_TOS`, `AI_TEE_GROUP_DISCOVER_TOS`; bools `meta_ai_imagine_me_tos_accepted`, `ai_threads_post_compatible_setup_done`, `ai_inline_tos_rendered`, `ai_threads_companion_compatible` | `found` |
| 2.26.49.6 | entradas `*_DISCOVER_TOS` e suas flags de startup removidas; `AI_WORLD`, `IMAGINE_ME`, `GROUP_CALL_*`, `INCOGNITO` e variantes regionais BR/US/EU adicionados; o `bonsai_prefs` do dispositivo 49.6 também tem uma chave `bot_command_last_fetch_<jid>` por bot | `found` |
| 2.27.2.2 enum `X/1mU` | ainda contém `MASTER_TOS`, `AI_OPEN_GROUP_TOS`, `AGENT_TOS`, `AI_PRIVACY_TOS`, `INVOKE_TOS`, `SIDE_CHAT_TOS`, `AI_TEE_GROUP_TOS`, `AI_STUDIO_TOS`, `META_AI_SHORTCUT_TOS`, `AI_WORLD_TOS`, `IMAGINE_ME_TOS`, `INCOGNITO_TOS`, `AI_GROUP_CALL_*`, `WARP_TOS`, `*_INLINE_*` e variantes BR/EU/UK/US; zero ocorrências de `DISCOVER_TOS` em toda a árvore smali | `found`; nomes regionais/inline não relidos |
| 2.27.2.2 `BotInteractionType` (`com.whatsapp.bot.infra.core.tos`, smali_classes2) | `.enum` com `$VALUES` de tamanho 23 (0x17): 16 constantes simples (`AGENT_TOS`, `AI_GROUP_CALL_{CALLEE,CALLER,START_CALL}_TOS`, `AI_OPEN_GROUP_TOS`, `AI_PRIVACY_TOS`, `AI_TEE_GROUP_TOS`, `AI_VOICE_FAB`, `AI_VOICE_WAVEFORM`, `AI_WORLD_TOS`, `INCOGNITO_TOS`, `MASTER_TOS`, `META_AI_IMAGINE_ME_NUX/TOS`, `SIDE_CHAT_TOS`, `SMB_MASTER_TOS`) + 7 subclasses com corpo de constante `X/1q5`..`X/1qB` (`AI_STUDIO_TOS`, `META_AI_SHORTCUT_TOS`, `INVOKE_TOS`, `WARP_TOS`, `AI_GROUP_AGENT_NON_INITIATOR_NUX`, `AI_GROUP_MUSE_INITIATOR_NUX`, `AI_HATCH_M2M_CONSENT`); 16 + 7 = 23. Se 49.6 tinha o mesmo conjunto é `unknown` | `found` / delta `unknown` |

Nota: uma passagem anterior do research archive leu as classes de valor único `X/1q5`..`X/1qB` como *não* sendo `BotInteractionType`; a reverificação reverteu isso (são corpos de constantes de enum com `.super BotInteractionType`).

---

## 8. Prefs de telemetria e métricas diárias: forma

O catálogo de 190 arquivos é em grande parte controle auxiliar. Formas recorrentes (`found` estruturalmente na varredura de 193 arquivos, 36.1):

| Forma | Exemplos | Conteúdo |
|-------|----------|----------|
| Contadores de rollup diário | `*_daily_*`, `single_emoji_message_daily_logging_pref`, `transcription_daily_logger`, `qr_code_daily_prefs`, `vpa_daily_prefs` | contadores `int` + `long` do último rollup |
| Backoff de sync / carimbos de último sync | `contact_sync_prefs`, `mc_fetch_tracker`, `sticker_store_*` | `long` por domínio de sync |
| Rastreamento de impressão / QP | `status_logged_qp_events`, `com.whatsapp.psa.qp_surface`, `aura_upsell_impression_prefs`, `username_pin_upsell_banner` | sets de ids de eventos, carimbos de última exibição (rate limit) |
| Blobs JSON por dia | `chat_message_engagement_pref`, `status_ranking_prefs` | JSON indexado por data do calendário; nomes de campos `sent`, `received`, `min`/`p50`/`p75`/`p90`/`p95`/`max`; as contagens são atividade real e não são reproduzidas |
| Tabelas de amostragem / config | `critical_event_client_prefs`, `field-stats-events-sampling`, `WAMO_PREFERENCES` | tabelas de taxas vindas de AB props / servidor |
| Pontuação de interação de threads | `thread_interaction_*` (8 arquivos, uma fábrica `C48460Lfi`) | pontuações de engajamento por domínio + timestamps de criação + flag de varredura |
| Placeholders `<map/>` vazios | p. ex. `about_consumption_daily_logger` no dump 36.1 | sem chaves |

Semântica de eventos WAM: [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md).

---

## 9. Arquivos que não são do WhatsApp

### 9.1 Terceiros

`com.google.android.gms.appid`, `com.google.firebase.messaging`, `com.google.mlkit.internal`, `FirebaseHeartBeat<base64>`, `AwOriginVisitLoggerPrefs`, `WebViewChromiumPrefs` (6 arquivos, `3P`); `lacrima` é `Meta` (seção 4.12).

### 9.2 Arquivos de mods (estilo WAEnhancer)

| Arquivo | Chaves | Status |
|---------|--------|--------|
| `WaGlobal` | `ghostmode`, `need_restart`, `pending_changes`, `ignored_version` | store de configurações do mod, escrito por um hook Xposed; os literais `ghostmode`/`WaGlobal` não ocorrem em lugar nenhum do smali de 2.26.36.1 ou 2.27.2.2 (`found`, apenas ausência) |
| `UnobfuscatorCache`, `UnobfuscatorCacheStrings` | `wae_version_name`, `loadExpirationClass`; ids de recursos de string | cache de desofuscação de classes/strings em runtime do mod |
| `sender_key_bucketing_rollback` | `manual_enabled`, `primcomp_enabled` | classificado como artefato de mod na nota de 36.1; **contradito** em 49.6/2.27.2.2: o smali stock `X/Gsl` / `X/EfQ` registra `SenderKeyBucketingRollback/rollback detected primcomp=... manual=...`. O nome do arquivo e os dois nomes de chaves não são string literals em 49.6 nem em 2.27.2.2. A origem do nome do arquivo permanece `unknown`; a leitura como componente stock é `inferred` |

A raiz de dados de 36.1 veio de uma instalação modificada, então esses arquivos não devem ser atribuídos ao WhatsApp. Nenhum dos três existe no dispositivo 49.6 (nível superior ou por conta); isso não prova nada sobre se o mod chegou a ser instalado lá (`unknown`). Relacionado: [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md).

---

## 10. Deriva por versão

### 10.1 Contagens de arquivos e chaves

| Versão | Fonte | Arquivos de nível superior | Notas |
|--------|-------|----------------------------|-------|
| 2.26.34.4 | dispositivo | 190 | levantamento original |
| 2.26.36.1 | dispositivo | 193 | adiciona notavelmente `nta_bundle_cache`, `migration_export`, prefs do WAFFLE |
| 2.26.49.6 | dispositivo, atualizado a partir de 47.5 | 261 (+ 158 por conta) | 87 novos, 14 arquivos documentados removidos |
| 2.27.2.2 | somente smali | `unknown` | sem raiz de dados |

`ab-props.xml` de 2.26.49.6: 8.075 chaves numéricas, 412 `<code>_expo_key`; tipos boolean 6.618, int 1.097, string 726, float 51, long 2, set 2 (34.4: 6.321 numéricas, boolean 5.180, int 891, string 242, float 36, long 3). `found`.

### 10.2 Mudanças (verificadas contra 2.26.34.4, salvo indicação)

| Item | Mudança | Tier | Versão |
|------|---------|------|--------|
| `ab_table_init_prefs` / `pref_ab_table_last_completed_init_ver` | arquivo removido; estado movido para as linhas `wa_props` de `wa.db` `ab_table_last_completed_init_ver`, `ab_table_checkpoint_init_ver`, `ab_table_last_processed_id` (TEXT). Esses são o **checkpoint de reconstrução da agenda** (`AbTableInitStore`), não props de experimentos A/B. O literal `ab_table_last_completed_init_ver` está em `AbTableInit$startRebuild$1` e `X/3Wd`; os literais de prefs não existem nem no consumer nem no Business 2.27.2.2 | `found` | 49.6, 2.27.2.2 |
| `ab-prechatd-props` | uma chave em 34.4, mapa vazio em 49.6 | `found` | 49.6 |
| `ab-private-abprop` | 1 chave em 34.4, 7 chaves em 49.6 | `found` | 49.6 |
| `username_prefs` | `username_ever_reserved`, `username_fetched` ausentes, `username_ever_created` presente | `found` | dispositivo 49.6 |
| `interop_ui` | conjunto de chaves documentado ausente no dispositivo | `found` | dispositivo 49.6 |
| `startup_prefs` | conjunto de flags de ToS de IA mudou (seção 7); `startup_migrated_version` de 20 para 21 | `found` | 49.6 / 2.27.2.2 |
| `syncd_prefs` | seis chaves adicionadas (seção 5.4); literais movidos entre classes em 2.27.2.2, conjunto de chaves inalterado | `found` | 49.6 / 2.27.2.2 |
| Removidos do dispositivo 49.6 | 14 arquivos documentados incl. `ab_table_init_prefs`, `chat_lock`, `device_capabilities`, `instrumentation`, `switcher_prefs`, `ptv_prefs`, `tee_test_prefs` | `found` | dispositivo 49.6 |
| Novos em 49.6 | `hatch_*`, `muse_*`, `acs_token_WA_*`, `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*` | `found` (nomes) | dispositivo 49.6 |
| Literal ainda presente no smali 2.27.2.2 | `chat_lock`, `switcher_prefs`, `instrumentation`, `ptv_prefs`, `tee_test_prefs`, `device_capabilities` (cada um em 1 a 8 classes, consumer e Business). A presença do literal não mostra que o arquivo é criado; o dispositivo 49.6 não os tinha. `chat_lock` e `device_capabilities` são strings curtas e genéricas e podem ser usadas para outros fins | literais `found`; instanciação `unknown` | 2.27.2.2 |

### 10.3 Verificação por amostragem de literais em 2.27.2.2

Contagens de classes smali que contêm o nome exato entre aspas, consumer `com.whatsapp` / Business `com.whatsapp.w4b` (`found`, verificação própria, 2026-12-31). O Business mostra a mesma camada compartilhada de prefs; os conteúdos não foram comparados por diff.

| Nome | Consumer | Business |
|------|----------|----------|
| `ab-props` | 13 | 13 |
| `keystore` | 8 | 8 |
| `chat_lock` | 8 | 8 |
| `device_capabilities` | 6 | 6 |
| `scam_detection_prefs` | 3 | 3 |
| `nc_prefs`, `voip_prefs` | 2, 2 | 2, 2 |
| `private_ai_prefs`, `switcher_prefs`, `instrumentation`, `ptv_prefs`, `tee_test_prefs` | 1 cada | 1 cada |
| `groupAbProps`, `security_prefs`, `chatCounts`, `thread_user_secret`, `usernames_prefs`, `fb_credentials_prefs`, `account_linking_prefs` | 2, 4, 5, 2, 2, 2, 2 | não verificado |
| `wacrypto`, `nta_bundle_cache`, `canonical_ent_credentials`, `mft_trusted_device_prefs` | 1 cada | não verificado |
| `ab_table_init_prefs`, `WaGlobal`, `ghostmode` | 0 | 0 para `ab_table_init_prefs`; os demais não verificados |

### 10.4 Layout multiconta (dispositivo 2.26.49.6, `found`)

Os prefs com escopo de conta ficam em `accounts/<dir_id>/shared_prefs/` (158 arquivos, dir `1013`); 155 desses nomes também existem no nível superior. `syncd_bootstrapped_mutations` aparece apenas na cópia por conta. Arquivos cujos nomes estão no conjunto exclusivo de MultiAccount (seção 2.1) devem ser criados por meio de `MultiAccountSharedPreferencesFactory`. Quais arquivos são por conta vs globais em 2.27.2.2 é `unknown`.

---

## 11. Resumo da origem dos dados

| Origem | Arquivos (representativos) | Tier |
|--------|----------------------------|------|
| Config do servidor / IQ / GraphQL / MEX | `ab-*`, `groupAbProps`, `route_selector_prefs`, `block_reasons_prefs`, `report_reasons_prefs`, `meta_ai_prefs`, `ai_subscription_prefs`, `tos_gating_prefs`, `nta_bundle_cache`, `account_linking_prefs`, `security_prefs` (defense/lockout), `bot_pki_crl_prefs`, `nc_prefs`, `migration_export`, `ohai_key_config` | `found` onde um ponto de chamada é citado, senão `inferred` |
| Entrada do usuário / configurações | `com.whatsapp_preferences_light` (privacidade, toggles), `register_phone_prefs`, `bonsai_prefs`, `status_prefs`, `disappearing_mode_prefs`, `chat_lock` | `found` / `inferred` |
| Contadores locais / rollups diários | arquivos de telemetria (seção 8), `stickers`, `chatCounts` | `inferred` |
| Nativo (`.so` via JNI) | selagem da chave de cliente do `keystore`, `integrity_ai_inference_daily`, `delay_handler_*`, `embeds_prefs`, `ptt_prefs`, `offline_resume_metrics`, `daily_metrics_prefs`; ponto de escrita de `ohai_key_config` inferido como nativo/inline | misto |
| Provisionamento de companion (HTTP/JSON) | `canonical_ent_credentials`, `fb_credentials_prefs` | `found` |

---

## 12. Distinções importantes

| Não confundir | Com |
|---------------|-----|
| `ab-props` (SharedPreferences, valores de experimentos A/B por código de rede) | linhas `ab_table_*` de `wa.db` `wa_props` (checkpoint de reconstrução da agenda) |
| chaves estáticas Noise de `keystore.xml` | chaves de sessão/identidade Signal de `axolotl.db` (outro store, [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) seção 5) |
| `canonical_ent_credentials` (credencial Meta ENT, provisionada pelo companion) | login por senha OPAQUE (lado WhatsApp, [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md)) |
| `nta_bundle_cache` (cache de vinculação de contas do WAFFLE; NTA = cache do cliente de vinculação de contas, resolvido no código de 36.1) | qualquer significado de análise de tráfego de "NTA" |
| `WaGlobal` / `Unobfuscator*` (mod) | prefs do WhatsApp |
| `outgoing_offer_tracker` (ofertas de pagamento) | ofertas de chamada (`unacked_call_stanzas`, `voip_prefs`) |
| `com.whatsapp_preferences` (arquivo Android simples, hashes de AB) | `com.whatsapp_preferences_light` (configurações com muita identidade, `C09E`) |
| `tos_gating_prefs` (gating de fetch de ToS do servidor) | flags de aceitação de ToS de IA em `startup_prefs`/`bonsai_prefs` |
| nomes de prefs exclusivos de MultiAccount | nomes que a fábrica simples pode criar |

Caso de erro: criar um nome exclusivo de MultiAccount pela fábrica padrão falha com a mensagem `Pref not allowed to instantiate using SharedPreferencesFactory` (seção 2.1).

---

## 13. Notas / limites

Somente análise estática; nenhum tráfego foi observado e nada aqui foi `tested` em runtime. As linhas derivadas de dispositivo vêm de leituras somente de nomes de chaves de raízes de dados locais (2.26.34.4, 2.26.36.1, 2.26.49.6); as linhas de smali são string literals e estrutura de classes. Os ids de classes ofuscados são específicos de versão e não foram resolvidos novamente para 2.27.2.2 (os ids das seções 4 e 6 são de 2.26.36.1, salvo indicação). O inventário de dono/escritor/leitor de 174 arquivos foi compilado por um rastreio automatizado em várias passagens em 2.26.36.1 e não foi verificado manualmente linha a linha; apenas os 15 arquivos relevantes para segurança e os arquivos de mod foram. A versão do cabeçalho 2.27.2.2 reflete as verificações de literais das seções 5-7 e 10; o catálogo em si é um retrato de dispositivos de 36.1 a 49.6.

| # | Desconhecido / não reverificado | Tier |
|---|---------------------------------|------|
| 1 | Contagem de arquivos, distribuições de tipos de valor e layout por conta de uma instalação 2.27.2.2 (nenhuma raiz de dados lida) | `unknown` |
| 2 | Ids de classes de dono/escritor/leitor para 2.27.2.2 (rotacionaram; apenas os ids citados nas seções 5-7 foram vistos) | `unknown` |
| 3 | Se `ab-prechatd-props.xml` está vazio em 2.27.2.2 | `unknown` |
| 4 | Construção dinâmica de `username_fetched` (não é um literal em 49.6/2.27.2.2) | `unknown` |
| 5 | Origem do nome do arquivo `sender_key_bucketing_rollback` e de suas duas chaves | `unknown` |
| 6 | Ponto de escrita de `ohai_key_config` (não visível em Java) e os valores de `kem`/`kdf`/`aead` fornecidos pelo servidor em 2.27.2.2 | `unknown` |
| 7 | Se o mod nunca foi instalado ou foi removido no dispositivo 49.6 | `unknown` |
| 8 | Se `syncd_bootstrapped_mutations` é igual à lista de tipos de ação de [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md) (nenhum diff feito) | `unknown` |
| 9 | Se 49.6 tinha os mesmos 23 valores de `BotInteractionType`; nomes regionais BR/EU/UK/US e `*_INLINE_*` de `X/1mU` não relidos | `unknown` |
| 10 | Semântica das flags da fábrica `C00G(boolean,boolean,boolean)` e dos conjuntos especiais de nomes `A00`-`A04` | `unknown` |
| 11 | Se os arquivos cujos literais permanecem em 2.27.2.2 (`chat_lock`, `switcher_prefs`, `instrumentation`, `ptv_prefs`, `tee_test_prefs`, `device_capabilities`) ainda são criados | `unknown` |
| 12 | Conteúdo, chaves e propósitos dos 87 arquivos novos em 49.6 (`hatch_*`, `muse_*`, `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*`); apenas os nomes são conhecidos | `unknown` |
| 13 | Cerca de 150 chaves de `com.whatsapp_preferences_light` não enumeradas no research archive | `unknown` |
| 14 | Diferenças específicas do Business no conteúdo dos prefs (apenas a presença de literais foi comparada; literais exclusivos do consumer da seção 10.3 não verificados no Business) | `unknown` |
| 15 | Precisão por linha do inventário automatizado de 174 arquivos (dono, origem, leitor) | `inferred` |
| 16 | Propósito das chaves de exposição `<code>_expo_key` e `mc_expo:*` além de "tokens de log de exposição" | `inferred` |

Não lidos para este relatório: qualquer valor de pref, conteúdo binário de cache, a camada SQLite (veja [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md)) e os arquivos de cache do Lacrima/WatLS.
