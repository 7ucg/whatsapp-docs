<!-- src-sha1: db1fb0d1893b968bd7bf62d925fdbce2ba888b91 -->
# WhatsApp App Data Root — Full RE Report
**Versão:** 2.26.49.6 | **Data:** 2026-12-31
**Escopo:** Mapa arquivo por arquivo do diretório de dados privado do app Android (`/data/data/com.whatsapp`): layout multi-conta, famílias de `shared_prefs/`, todos os bancos SQLite, `files/`, `cache/`, pequenos diretórios `app_*`, com finalidade, escritor/leitor, ciclo de vida e classe de sensibilidade por entrada. Somente estrutura, sem valores

---

## 1. Visão geral

### 1.1 O que é este relatório

| Item | Detalhe | Tier |
|---|---|---|
| Fonte | Levantamento estrutural de uma raiz de dados consumer 2.26.49.6 (pull de dispositivo com root, 2456 arquivos em 15 áreas de nível superior, cerca de 346 MB) combinado com o smali 2.26.49.6. O pull em si é privado e não está neste repositório | `found` |
| Método | Estático: listagem de arquivos, `PRAGMA`/`sqlite_master` em cópias privadas, bytes de cabeçalho, nomes de chaves e leitura de strings/call sites no smali. Linhas de banco e valores de prefs nunca foram lidos | `found` |
| Regra de privacidade | Apenas nomes de arquivos, chaves, tabelas e colunas, formatos, tamanhos e papéis. Sem valores, JIDs, números, tokens, chaves, texto de mensagens ou dados de contatos. Arquivos de classe secret são descritos pelo papel | n/a |
| Nada `tested` | Sem execução ao vivo, sem afirmação sobre tráfego. As afirmações de escritor/leitor são `found` onde um literal de arquivo/chave/tabela está no smali; o significado da funcionalidade é `inferred` onde apenas os nomes o sustentam | n/a |
| Escopo de versão | O conteúdo é 2.26.49.6. Re-verificação para este relatório: ~45 literais de nomes de arquivo/DB (seção 12.2) estão presentes no smali consumer 2.27.2.2, o que prova apenas continuidade de nomes, não donos nem layout. O Business (`com.whatsapp.w4b`) não foi levantado | `found` (nomes) |
| Ids ofuscados | Ids no estilo `X/...` e `X.0le` são localizadores da 49.6 e mudam a cada build; cada um é pareado com uma string ou comportamento estável. Classes com nome de pacote (`com.whatsapp...`, `androidx...`, `com.facebook...`) são estáveis | n/a |

### 1.2 Layout de nível superior

| Área (relativa à raiz de dados) | Arquivos | Detalhe em |
|---|---:|---|
| `shared_prefs/` (nível superior) | 261 | seção 3 |
| `accounts/<dir_id>/` (shared_prefs 158 arquivos, mais databases, files, cache, no_backup) | 158 prefs + árvores | seções 2, 3.6 |
| `databases/` (19 bancos + arquivos auxiliares WAL/SHM/journal) | 19 DBs | seção 4 |
| `files/` (+ `accounts/<id>/files/`) | cerca de 1200 | seção 5 |
| `cache/` (+ `accounts/<id>/cache/`) | 326 | seção 6 |
| `app_*`, `lib-assets/`, `modules/`, `no_backup/`, `code_cache/`, `app_webview/` | cerca de 65 | seção 7 |
| `app_account_switching/` | 2 | seção 2.3 |

### 1.3 Relação com outros relatórios

| Relatório | Relação |
|---|---|
| `WA_LOCAL_STORAGE.md` | Visão por funcionalidade (tabelas e colunas principais de msgstore/wa/axolotl, crypt15, regras de wipe, 2.26.41.6). Este relatório é o inventário por arquivo do dispositivo na 2.26.49.6; não repete o detalhe de tabelas e colunas |
| `WA_AB_PROPS.md` | Semântica do store `ab-props` e a camada MobileConfig (`params_map_v4_u*`), ver 5.7 |
| `WA_WAM_ANALYTICS.md` | Semântica dos eventos WAM por trás das prefs de telemetria e de `files/wam/` |
| `WA_NATIVE_LIBS.md` | Os 84 arquivos `.so` em `files/decompressed/libs.spo/` |
| `WA_CLIENT_MOD_DETECTION.md` | Pegada de mods dentro de uma raiz de dados (seção 10 aqui) |
| `WA_APPSTATE_SYNC.md`, `WA_ACCOUNT_SECURITY.md`, `WA_LINKED_DEVICE_PAIRING.md` | Semântica de `sync.db`, arquivos de chave de autenticação/senha, `companion_devices.db` |

### 1.4 Classes de sensibilidade usadas

| Classe | Significado |
|---|---|
| `secret` | Credencial ou material de chave, tickets, tokens |
| `identifier` | Id por instalação ou por usuário, contendo JID/LID/número |
| `content` | Texto derivado de mensagens, mídia, URLs |
| `config` | Configurações e caches dirigidos pelo servidor ou por AB |
| `telemetry` | Contadores e timestamps que alimentam analytics |
| `none` | Assets públicos, contabilidade genérica |

---

## 2. Layout multi-conta

### 2.1 Raízes

| Item | Achado | Tier |
|---|---|---|
| Conta primária | Usa os diretórios simples de nível superior `databases/ files/ shared_prefs/ cache/ no_backup/ code_cache/`. Seu `dir_id` no registro é a string vazia | `found` (registro), `inferred` (leitura) |
| Conta secundária | Fica em `accounts/<dir_id>/{databases,files,cache,no_backup,code_cache,shared_prefs}`. Este pull tem `1013` com dados; `1008` e `1009` são esqueletos vazios (nunca registrados, os ids não são reutilizados) | `found` |
| Context wrapper | A base da Application envolve o contexto base em um `ContextWrapper` cuja tag de log é `FileSystemInterceptingContextWrapper` (`X/00B`); ele redireciona `getFilesDir`, `getCacheDir`, `getCodeCacheDir`, `getNoBackupFilesDir`, `getDir`, `getDatabasePath`, `openOrCreateDatabase` e relacionados para um provider com escopo de conta (`X/06y`) assim que o flag "ultralight ready" é definido | `found` |
| Construtores de caminho | `X/06y` monta `<dataDir>/accounts/<dirId>/<cache\|files\|databases>`; `X/59Y` é um resolvedor somente leitura usado para abrir os arquivos de uma conta inativa; `X/06A` monta o prefixo `accounts/` e valida `<dir_id>` (apenas dígitos, no máximo 10 bytes) | `found` |
| Exceção de DB global | `account_switcher.db` (+ `-wal`/`-shm`) é excluído do escopo e permanece no nível superior; sobrevive aos wipes por conta (`deleteDefaultAccountDirectories` o exclui) | `found` |
| Modelo de processo | Uma conta por processo; `AccountSwitchingActivity` roda em seu próprio processo `:account_switching`; uma troca reescreve `active_account` e depois mata o processo | `found` |
| Leituras de conta inativa | `X/59h` (`AccountSwitchingFileManager`) abre `msgstore.db`, `wa.db`, `chatsettings.db` de outra conta somente leitura para notificações; `X/55R` percorre `/proc/self` atrás de arquivos deletados em `accounts/<id>/` (diagnóstico, papel `inferred`) | `found` / `inferred` |

### 2.2 Resolução da conta na inicialização

| Passo | Comportamento | Tier |
|---|---|---|
| 1 | Ler `app_account_switching/active_account` (dígitos, o diretório deve existir) | `found` |
| 2 | Ausente ou inválido: interpretar `app_account_switching/accounts`, escolher uma conta que não tenha feito logout | `found` |
| 3 | Registro inutilizável: varrer `accounts/<digits>/` atrás de `files/me` mais `shared_prefs/startup_prefs.xml` (ou `.bak`) cujo int `registration_state` marque uma conta registrada | `found` |
| Operações de troca | Métodos de `AccountSwitchingContentProvider.call()` `add_account`, `abandon_add_account`, `switch_account`, `remove_account`, `kill_process`; `accounts.bak` é um backup transitório em torno de uma operação de troca; existe um arquivo de checkpoint de recuperação de crash (nome não resolvido) | `found` |

### 2.3 `app_account_switching/`

| Arquivo | Formato | Papel | Escritor / leitor | Classe | Tier |
|---|---|---|---|---|---|
| `accounts` (354 B) | JSON: `allAccounts` (array de strings codificadas em JSON), `current_max_multi_account_unique_dir_id` (int, só cresce). Chaves dos elementos em disco: `dir_id`, `lid`, `jid`, `name`, `username`, `is_external_media_location_user_scoped`; o código também conhece `is_logged_out`, `logged_out_timestamp_ms`, `logout_reason` (`USER_INITIATED`, `FORCED_REGISTRATION`), `paymentsOnboardedLid` | Registro de todas as contas da instalação | `X/19a` (`AccountsRegistryFile/readJson/writeJson`, `AccountSwitchingDataRepo`) reescreve o arquivo inteiro em add, logout, login, mudança de nome/username; `X/06A` o percorre na inicialização | `identifier` | `found`; "dir_id vazio = primária" `inferred` |
| `active_account` (0 B aqui) | Texto, dir id | Qual conta a próxima inicialização de processo abre; vazio = primária | `X/06A` lê na inicialização, escrito na troca | none | `found` (caminhos), `inferred` (vazio = primária) |

---

## 3. `shared_prefs/`

### 3.1 Como os arquivos são produzidos

| Item | Achado | Tier |
|---|---|---|
| Factory | `SharedPreferencesFactory` (`X/03h`, `A05(name)`) devolve o `LightSharedPreferences` próprio do WhatsApp (V1 `X/0HQ`, V2 `X/08K`, escritor em segundo plano, thread agendadora `light-prefs-save-scheduler`, cópia `.bak`); apenas alguns nomes passam por `Context.getSharedPreferences` do Android | `found` |
| Formato em disco | XML `<map>` padrão do Android (string/int/long/float/boolean/set), então os arquivos parecem prefs comuns. Um arquivo aberto mas vazio é o `<map />` de 65 bytes | `found` (formato), `inferred` (vazio = 65 B) |
| Roteamento | Override de `getSharedPreferences` da Application: processo isolado ou "ultralight not ready" fixa o nome na rota do sistema (`shared_prefs/` de nível superior para toda conta); caso contrário factory, que escreve em `shared_prefs/` da conta ativa | `found` |
| Prefs globais do dispositivo | 9 nomes estão ligados a `files/shared_prefs/`; 2 existem neste pull: `account_switching_session_device_prefs.xml` (65 B), `ml_retention_device_prefs.xml` (409 B) | `found` (nomes), `inferred` (pertencimento) |
| Registro de nomes | `X/07n` (`SharedPreferenceGuardrailConstants`) contém seis conjuntos de nomes, ver 3.2 | `found` |
| Contadores de acesso | `X/07w` mantém `getterCounter`/`editorCounter` por arquivo (instrumentação de acesso a prefs, `inferred`); a lista de isenção inclui `ab-props`, `ab-props-backup`, `ab-prechatd-props`, `keystore`, `dropped_wam_events` | `found` |
| Pré-carga assíncrona | `X/M1p` (`SharedPrefsAsyncInit`) lê uma chave de cada de `tos_gating_prefs`, `username_prefs`, `status_prefs`, `stickers`, `wabai_consent_prefs` e outros em uma thread de segundo plano | `found` |
| Modelos de nome | `com.whatsapp_preferences` é `com.whatsapp` + `_preferences`; arquivos com sufixo `_light`, `_waffle_client_cache`, `_daily_events` seguem o mesmo padrão | `found` |
| Delta de inventário | 87 arquivos são novos em relação a um levantamento anterior de 190 arquivos, 14 arquivos antigos sumiram (segundo o research archive) | `found` (segundo o research archive), não recontado |

### 3.2 Conjuntos guardrail (`X/07n`, 49.6)

| Conjunto | Comportamento | Membros de exemplo presentes no pull | Tier |
|---|---|---|---|
| `A02` | `allowAccessDuringAppInit` forçado ligado | `ab-props`, `ab-prechatd-props`, `startup_prefs`, `com.whatsapp_preferences` | `found` |
| `A03` | `allowAccessDuringColdStart` forçado ligado | `com.whatsapp_payment_preferences`, `critical_event_client_prefs`, `companion_mode_prefs`, `anr_shared_prefs`, `accounts_center_registration_prefs`, `scam_detection_prefs` | `found` |
| `A04` | Isento da soft assertion "Too many writes in the file" (limite de 50 mudanças pendentes, `X/08K`/`X/0HQ`) | `network_resources_pref`, `usernames_prefs`, `com.whatsapp_preferences_light`, `status_engagement_daily_preferences_v1`, `com.whatsapp.psa.qp_surface` | `found` |
| `A05` | `MULTI_ACCOUNT_MANAGED_PREFS`: deve ser aberto via `MultiAccountSharedPreferencesFactory` (`X/3jn`); a factory simples dispara a assertion "Pref not allowed to instantiate using SharedPreferencesFactory" | `meta_saves_prefs`, `hatch_group_agent`, `multi_account_metadata` | `found` |
| `A00`, `A01` | Nenhum leitor localizado fora de `X/07n`; finalidade desconhecida | n/a | `unknown` |

### 3.3 Inventário por família (`shared_prefs/` de nível superior)

Todo arquivo abaixo foi aberto pela factory, salvo indicação em contrário. "empty" = mapa de 65 bytes no momento do pull (conjunto de chaves tirado do código, papel `inferred`).

#### Remote config, AB props, experimentos, modelos

| Arquivo(s) | Dono (49.6) | Papel | Classe | Tier |
|---|---|---|---|---|
| `ab-props.xml` (422 KB, 8496 chaves) | `X/07Q`, `X/0CD`, `X/M4h` | Store ativo de AB props. As linhas `ab_table_*` em `wa_props` do `wa.db` NÃO são AB props (4.4) | `config` | `found` |
| `ab-props-backup.xml` (405 KB, 8150 chaves) | `X/M4h`, `X/4ud`, `X/0A2` | Último snapshot AB conhecido como bom | `config` | `found` |
| `ab-prechatd-props.xml` (empty) | `X/0CI` | AB props buscadas antes da conexão de chat | `config` | `found` |
| `ab-private-abprop.xml`, `odml_experiment_integrity.xml` | `PrivateABExpFetcher` (`X/0DX`), `com.whatsapp.infra.privateexp` | Experimentos privados (anônimos); contabilidade de salt/integridade do experimento de scam com ML no dispositivo | `identifier` | `found`; papel do salt `inferred` |
| `groupAbProps.xml` (16 KB, 220 chaves), `dynamicString.xml`, `default-cask-metadata.xml`, `early_access_shared_prefs.xml`, `embeds_prefs.xml`, `embeds_model_config_prefs.xml`, `extensions_prefs.xml` | vários | AB props por grupo, metadados de dynamic-string, metadados do registro de caminhos Cask, flag de early-access, configuração de modelo de embeds | `config` | `found` |
| `mc_fetch_tracker.xml` | `MobileConfigFetchCoordinatorImpl` | Última versão e hora buscadas do endpoint de config por conta (endpoints `erlang_ep`, `www_ep`, `igserver_ep`) | `config` | `found` |
| `network_resources_pref.xml` (3.3 KB) | Downloader de network-resource | Estado de download de assets de CDN sob demanda (ver 5.2) | `config` | `found` |
| `critical_event_client_prefs.xml` | `CriticalEventConfigManager` (`X/3jy`) | Tabela de amostragem do cliente para logs de critical-event; limpa no upgrade do app (`build_version`) | `config` | `found` |
| `BaseXGBRankerModelManager.xml`, `ml_prefs.xml`, `integrity_ai_model_config.xml`, `integrity_ai_telemetry.xml` | Gerenciadores de modelos ML | Cache do modelo ML ranker de Status; manifesto do conjunto de modelos on-device de integridade (digests, locais de CDN) | `config` | `found` |
| `ohai_key_config.xml`, `bot_pki_crl_prefs.xml` | `WaOhaiClient`, bot PKI | Cache de key-config HPKE do OHTTP; cache da lista de revogação de certificados de bot/IA (dados públicos) | `config` | `found` |
| `bloks.xml`, `bloks_device_gpu_memory.xml` | Meta Bloks | Índice do cache em disco de UI dirigida pelo servidor, estimativa de memória da GPU | `config` | `found` |

#### Identidade, registro, autenticação, vinculação

| Arquivo(s) | Dono (49.6) | Papel | Classe | Tier |
|---|---|---|---|---|
| `startup_prefs.xml` (3.5 KB, 56 chaves) | `WaStartupSharedPreferences` (`X/08J`), chave de schema `startup_migrated_version` (versão inicial 21) | Estado de init antecipado: última versão do app iniciada, flags de upgrade/verificação forçada (`force_db_check`, `force_backup_check`), `registration_state`; também interpretado manualmente para outras contas (`X/X4V`) | mixed | `found` |
| `reg_prefs.xml` (25 chaves), `register_phone_prefs.xml`, `registration.verifyphone.VerifyPhoneNumber.xml`, `registration.app.*` (2, empty) | `RegistrationSharedPreferences` (`X.0DA`), chave de schema `reg_migrated_version` | Estado do fluxo de registro do número de telefone (pedido de código, OTP, upsell de passkey, token) | `identifier` | `found` |
| `keystore.xml` (2 KB) | `AuthKeyStore`/`ServerStaticKeyStore` (`X.17A`), rotação `X.M4u` | Par de chaves estáticas Noise do cliente em duas cópias cifradas (alias AES do Android Keystore e derivada de senha), chaves estáticas do servidor fixadas (clássicas e PQ), estado de rotação | `secret` | `found` |
| `wacrypto.xml` | `X/4nm` | Flag `signed_prekey_id_seed_migration_completed` (ids de signed prekey baseados em seed) | `config` | `found` |
| `consent.xml`, `age_experience_prefs.xml`, `tos_gating_prefs.xml`, `security_prefs.xml` | `WaConsentStore`, alvo de migração de `X/08J` | Consentimento de idade/data de nascimento, flags de age-experience, ToS gating, toggles de privacidade (defense mode, detecção de escuta) | `identifier`/`config` | `found` |
| `username_prefs.xml`, `usernames_prefs.xml`, `push_name_banner.xml`, `contacts.xml` | funcionalidades de username | Estado de username, banner de push-name, cache do próprio nome | `identifier` | `found` |
| `companion_mode_prefs.xml`, `mft_trusted_device_prefs.xml`, `wa_tethered_epoch1.xml`, `wa_tethered_shortcake_recovery.xml` (empty) | `WhatsappTrustedDeviceRegistrar`, código de companion tethered | Estado do modo companion, cache de registro de dispositivo confiável, época tethered / recuperação Shortcake | `config` | `found` |
| `multi_account_metadata.xml` | `MultiAccountSharedPreferences` (`X/58J`, `X/44X`) | `badge_count`, `last_active_timestamp_ms`, `unread_messages_count`, `last_buzzed_timestamp_ms`; lido entre contas para a lista do switcher | `identifier` | `found` |
| `canonical_ent_credentials.xml`, `canonical_ent_auth_v2_*` (2), `fb_credentials_prefs.xml` (27 KB), `foanative_sharedprefs.xml`, `account_linking_prefs.xml`, `accounts_center_registration_prefs.xml` | `X/17L`, `X/17I` (`FBCredentialsStore`), `X/Lis` | Caches de vinculação de conta Meta/Facebook e de credenciais canonical-entity; estado do vínculo do Accounts Center; esquema de criptografia `inferred` a partir de strings de log | `secret`/`config` | dono `found` |
| `acs_ohai_single_use_token_pool.xml`, `acs_token_WA_<Name>.xml` (14 arquivos, um por caso de uso) | `AcsTokenRepository` (`X/X37`, `X/XST`) | Tokens ACS de uso único e por caso de uso para requisições OHAI/private-processing | `secret` | `found` |
| `com.google.android.gms.appid.xml`, `com.google.firebase.messaging.xml`, `FirebaseHeartBeat<b64>+<b64>.xml` | SDKs Firebase/GMS | Store de instance-id/token FCM, flag de init do messaging, heartbeat do SDK | `secret` (appid), `telemetry` | `found` |
| `tee_prefs.xml`, `hatch_*` (ver família AI) | Cliente TEE | Estado do cliente OHTTP/TEE | `config` | `found` |

#### Estado principal do app, backup, migração

| Arquivo(s) | Dono (49.6) | Papel | Classe | Tier |
|---|---|---|---|---|
| `com.whatsapp_preferences_light.xml` (38.7 KB, 276 chaves) | `WaSharedPreferences` | Store principal de estado do app; também contém hashes de manifesto `downloadable_*` e outros segredos por papel | mixed, contém `secret` | `found` |
| `com.whatsapp_preferences.xml` (14 chaves) | prefs padrão da implementação do sistema | Prefs padrão do app | mixed | `found` |
| `backup_prefs.xml` (3.1 KB), `backup_ui_prefs.xml` (empty), `vault_backups.xml` | `X/1Se`, `X/Ljb`, `X/M3P` | Estado de backup no Google Drive e local, flags de UI, estado do vault (offload de mídia) | `config` | `found` |
| `chat_transfer_prefs.xml`, `migration_export.xml`, `nc_prefs.xml`, `nc_cannot_restore_prefs.xml` (empty), `contacts_restore_state.xml`, `contact_sync_prefs.xml` | código de transfer/export/backup de contatos | Estado de transferência dispositivo a dispositivo; cache de parâmetros de chave do export multiplataforma; estado de backup/restauração de contatos nativos; timers de contact sync | `config` | `found` |
| `route_selector_prefs.xml` (1.2 KB) | `RouteSelector` (`X.0cZ`) | Resultado de `media_conn` em cache para seleção do host de mídia | `config` | `found` |

#### Mensagens, grupos, status, stickers, UI

| Arquivo(s) | Papel | Classe | Tier |
|---|---|---|---|
| `block_reasons_prefs`, `report_reasons_prefs`, `broadcast_capping_pref_file`, `disappearing_mode_prefs`, `scheduled_message`, `events_prefs`, `events_unread_prefs`, `group_bulk_add`, `group_preferences`, `group_status_end_card_prefs`, `group_member_tag_companion_device_capabilities`, `regregistration_recovery` | Caches e contadores por funcionalidade (lista de motivos de bloqueio, motivos de denúncia, PSA de broadcast capping, modo de mensagens temporárias, mensagens agendadas, Events, group bulk add, end card de status de grupo, recuperação de member-tag de grupo após re-registro) | `config`/`identifier` | `found` |
| `status_prefs` (17 chaves), `status_ranking_prefs` (9 chaves), `status_client_prefs`, `status_logged_qp_events`, `updates_tab_prefs`, `chat_theme_save_audience` (empty) | Estado de Status e da aba Updates, estatísticas do modelo de ranking e timestamps de execução, deduplicação de eventos QP | `config`/`telemetry` | `found` |
| `stickers.xml` (16 chaves), `pref_sticker_shared_file`, `music_prefs`, `newsletter_prefs`, `imagine_session`, `ptt_prefs` (empty), `preloads_prefs` (empty) | Contadores e flags de migração do seletor de stickers, estado de música, canais e sessão imagine | `telemetry`/`config` | `found` |
| `settings_preference`, `interop_ui`, `interop_badge_prefs`, `badging_pref_file`, `pixel_besties`, `bug_reporting_pref_file`, `conversation_feature_usage_prefs`, `nudge_impressions`, `p2p_pills_thread_entry_point`, `unseen_marketing_message_count`, `not_interacted_marketing_message_count`, `marketing_opt_out` | Estado de UI: configurações, cache e badge da UI de interop da UE, badge do launcher, superfície de integração exclusiva do Pixel, tooltips, nudges, contadores de marketing | `none`/`config` | `found` |
| `user_notice_prefs`, `user_notice_cms_prefs` (empty), `privacy_disclosure_store.xml` (354 KB, 143 chaves), `privacy_disclosure_icon_attempts` (empty), `privacy_highlight` (empty) | Estado de user-notice / privacy-disclosure; o store guarda registros por disclosure e contadores `repeat_last_index_<id>` / `repeat_last_ts_<id>` (arquivos em 5.2) | `config` | `found` |

#### Chamadas, mídia, rede

| Arquivo(s) | Papel | Classe | Tier |
|---|---|---|---|
| `voip_prefs.xml` (4.5 KB, 35 chaves), `ongoing_call_prefs`, `voip_time_series_pref` (empty), `unacked_call_stanzas` (empty), `voicemail_pref` (empty), `outgoing_offer_tracker` (empty) | Cache de capacidades de câmera/áudio/codec (`voip_camera_info_<id>_api_2`, flags de codec), contabilidade da chamada anterior, dicas de call-screening, avaliação de chamada | `config`/`telemetry` | `found` |
| `media_bandwidth_shared_preferences_new` / `_v2` / `_v4` (9.7 KB), `media_daily_usage_preferences_v1` (4.8 KB), `media_experience_id_daily_event_preferences`, `media_engagement_daily_preferences_v1` (empty), `media_user_engagement_daily_preferences` (empty), `offline_resume_metrics` (empty), `delay_handler_shared_preferences_v1` (empty) | Estado do estimador de banda (`BandwidthManagerV4`, `X.1II`, store `X.1LN`; três gerações coexistem), acumuladores diários de uso de mídia, estado do handler de download adiado | `telemetry`/`config` | `found` |
| `ntp-scheduler.xml` | Estado do job de sincronização de relógio NTP | `config` | `found` |

#### Business, commerce, pagamentos, anúncios

| Arquivo(s) | Papel | Classe | Tier |
|---|---|---|---|
| `biz_opt_out`, `biz_integrity_logger`, `biz_integrity_logger_settings`, `biz_integrity_signals_rate_limit_store`, `bizIntegrityTelemetry` (segredo de thread-id), `com.whatsapp.biz.analytics_biz_intent_store`, `com.whatsapp_business_directory`, `pref_business_mm_disclosure` | Contadores de interação business, rate limit de busca de integrity-signals, estado de busca no diretório (texto de localização, `PII`), hora de sync de opt-out | `telemetry`/`secret` (um) | `found` |
| `WAMO_PREFERENCES.xml` (9 chaves), `wamo_afs_pref`, `wamo_media_expiration_preferences`, `wabai_consent_prefs` (os três empty) | Prefs de anúncios/monetização Wamo (`X/J2d`) | `config` | `found` |
| `ctwa_deeplink_rendering_content`, `ctwa_user_journey_metadata`, `entry_point_conversions_for_sending` (todos empty) | Stores Click-to-WhatsApp indexados por JID de business (base `X/5qg`, `JidKeyedDoubleWriteSharedPreferencesStore`; valor = JSON do conversor) | `identifier` | `found` |
| `com.whatsapp_payment_preferences`, `payment_daily_usage_preferences`, `payment_handle_prefs`, `vpa_daily_prefs`, `vpa_payment_handle_prefs`, `vpa_txn_prefs`, `hybrid_payment_methods_used`, `qr_code_daily_prefs`, `qr_code_txn_prefs` | Prefs relacionadas a pagamentos (todas empty aqui: pagamentos não ativos no dispositivo) | `config` | `found` |
| `com.whatsapp.psa.qp_surface.xml` (19 chaves) | Estado de impressões da superfície de Quick Promotions (payloads em `qp_payload.db`) | `telemetry` | `found` |

#### Meta AI, Hatch, Muse, private processing

| Arquivo(s) | Papel | Classe | Tier |
|---|---|---|---|
| `bonsai_prefs`, `meta_ai_prefs`, `meta_ai_read_only_decision`, `private_ai_prefs`, `ai_subscription_prefs` (`AiSubscriptionUsageRepository`), `nova_promo_eligibility`, `subscription_pref_file`, `subscription_ui_prefs` | ToS do Meta AI e hora de busca de bot-commands, decisão read-only de IA, estado de private-AI, cache de assinatura do Meta AI | `config` | `found` |
| `hatch_abra_token_prefs`, `hatch_approval_notification_prefs`, `hatch_device_node`, `hatch_muse_network_status`, `hatch_option_selections_prefs`, `hatch_pairing_prefs`, `hatch_peer_pairing_prefs`, `hatch_peer_pairing_card_states`, `hatch_seen_artifacts_prefs`, `hatch_linked_status_prefs`, `hatch_primary_feature_reads`, `hatch_primary_feature_values`, `jarvis_workspace_link_prefs`, `muse_channel_status`, `muse_chat_list_fab`, `muse_default_assistant_primary_feature` | Rastreadores de device-node, pareamento, aprovação e artefatos do Hatch (plataforma de agentes do Meta AI, `com.whatsapp.hatch.*`); a maioria está empty e é criada sob demanda, limpa no unlink ou na troca de conta. `hatch_abra_token_prefs` guarda um token cifrado vinculado a `owner_lid` (`ciphertext`, `iv`) | `secret` (abra token), `none` | `found` (donos), conjuntos de chaves do código |

#### Contadores de telemetria e integridade

| Arquivo(s) | Papel | Classe | Tier |
|---|---|---|---|
| `chatCounts.xml`, `consumer_disclosure_events.xml`, `bizIntegrityTelemetry.xml` | Contadores WAM por chat; cada um carrega um segredo de thread-id (chave HMAC pseudônima) | `telemetry` + `secret` | `found` |
| `chat_display_name_logging`, `chat_message_engagement_pref`, `conversationSketch`, `core_health_event_pref_file`, `app_health`, `time_spent_prefs`, `time_spent_logging_prefs`, `thread_switch_counter`, `single_emoji_message_daily_logging_pref`, `soccer_ball_reaction_animation_prefs`, `status_engagement_daily_preferences_v1`, `transcription_daily_logger`, `daily_metrics_prefs`, `epl_alpha_daily_prefs`, `field-stats-events-sampling`, `http_logging_reliability` | Contadores diários e por sessão que alimentam eventos WAM (vários empty) | `telemetry` | `found` |
| `thread_interaction_<Type>ThreadInteractionData.xml` (7: Ai, Biz, CoreConsumer, Integrity, Notification, PrivateIntegrity, Voip), `thread_interaction_at_creation_store`, `thread_interaction_conf`, `thread_interaction_p2p_read_rate` (22 KB) | Telemetria de engajamento por chat, um objeto por chat; as listas de campos correspondem a eventos `wam_thread_interaction_data_*` | `telemetry` | `found` |
| `receiver_logging_daily_harm` (17 KB), `receiver_logging_harm_config`, `receiver_logging_unprocessed_notifications` (empty), `scam_detection_prefs`, `integrity_ai_*` | Pipeline de sinais de dano no lado do receptor, detecção de scam no dispositivo | `telemetry` | `found` |
| `wam_prefs`, `wafalco`, `anr_shared_prefs`, `lacrima`, `notif_flow_orphan_tracker` (empty) | Contadores de init de WAM/Falco, estado de upload de ANR/crash, biblioteca de crash-session Lacrima (`com.facebook.errorreporting.lacrima`) | `telemetry` | `found`; significado de `no_init` em `wafalco` `inferred` |

#### Prefs de SDKs de terceiros (não é código do WhatsApp)

| Arquivo | Dono | Tier |
|---|---|---|
| `AwOriginVisitLoggerPrefs.xml`, `WebViewChromiumPrefs.xml` | Chromium / provedor Android System WebView | `inferred` |
| `GeoMonitoringSharedPref.xml`, `com.google.geo_sdk.PREFERENCES_FILE.xml`, `com.google.maps.api.android.lib6.drd.PREFERENCES_FILE.xml` | SDK Google Maps/geo executado a partir do GMS (não está no código do APK) | `inferred` |
| `com.google.mlkit.internal.xml` | Instance id do SDK ML Kit | `found` |
| `FirebaseHeartBeat*`, `com.google.android.gms.appid`, `com.google.firebase.messaging` | Firebase / GMS | `found` |

### 3.4 Arquivos de prefs de classe secret (somente o papel)

| Arquivo | Papel do segredo |
|---|---|
| `keystore.xml` | Cópias do par de chaves estáticas Noise do cliente, chaves estáticas do servidor fixadas |
| `acs_token_WA_*`, `acs_ohai_single_use_token_pool` | Tokens ACS / de uso único |
| `canonical_ent_credentials`, `fb_credentials_prefs` | Caches de credenciais de conta Meta |
| `com.google.android.gms.appid` | Store de FCM / instance-id |
| `chatCounts`, `consumer_disclosure_events`, `bizIntegrityTelemetry` | Segredos HMAC de thread-id |
| `hatch_abra_token_prefs` | Token Abra cifrado |
| `com.whatsapp_preferences_light` | Contém segredos entre 276 chaves |

### 3.5 Peculiaridades

| Peculiaridade | Detalhe | Tier |
|---|---|---|
| AB props não estão em `wa.db` | Elas ficam em `ab-props.xml` (store `X/07Q`); as linhas `ab_table_*` em `wa_props` são o checkpoint de reconstrução da agenda de endereços (`AbTableInitStore`); `ab_table_init_prefs.xml` não existe mais | `found` |
| Três gerações de bandwidth | `media_bandwidth_shared_preferences_new`, `_v2`, `_v4` coexistem; só `_v4` é o atual (`BandwidthManagerV4`) | `found` (v4), `inferred` (outras obsoletas) |
| Mapas vazios são chaves que o código pode escrever | Muitos arquivos de 65 bytes são stores criados sob demanda; ausência de chaves não é ausência da funcionalidade | `inferred` |
| Prefs não resolvidas | `force_wadb_check` é lido de um arquivo de prefs desconhecido; o efeito dos flags de config `A00`/`A02`/`A03` dentro do construtor de light-prefs não foi rastreado | `unknown` |

### 3.6 Gêmeo por conta (`accounts/1013/shared_prefs/`, 158 arquivos)

| Fato | Detalhe | Tier |
|---|---|---|
| Sobreposição | 155 nomes existem nos dois escopos, 106 apenas no nível superior, 3 apenas em `accounts/1013` | `found` |
| Leitura | A conta ativa na captura era a primária, então o nível superior é "escopo primário + global + rota do sistema"; a maioria dos nomes só na raiz se explica melhor como "a conta 1013 nunca exercitou a funcionalidade" | `inferred` |
| Cobertura do gêmeo | Dos 14 arquivos `acs_token_*`, apenas `acs_token_WA_StatusMusic.xml` tem gêmeo por conta; os tamanhos dos gêmeos por arquivo estão no research archive | `found` |
| `no_backup` | `accounts/1013/no_backup/` contém apenas `com.google.android.gms.appid-no-backup` (0 B) | `found` |
| Leitores entre contas | `multi_account_metadata.xml` e `startup_prefs.xml` (nomes de chave `registration_state`, `push_name`, `self_user_name`) de uma conta inativa são lidos sem trocar para ela | `found` |

---

## 4. `databases/`

### 4.1 Inventário

Todos abertos por helpers do app com WAL ligado (`X/0h0`, `X/0h1` "SchemaApiSQLiteOpenHelper" chamam `setWriteAheadLoggingEnabled(true)`), salvo indicação em contrário. "acct" = existe uma cópia em `accounts/<id>/databases/`.

| Banco | Escopo | `user_version` | Papel | Helper (49.6) | Classe | Tier |
|---|---|---:|---|---|---|---|
| `msgstore.db` | acct | 1 | Mensagens, chats, grupos, chamadas, pagamentos, canais (4.2) | `X/0GH` | `content` | `found` |
| `wa.db` | acct | 95 | Contatos, listas de bloqueio, perfis de business/bot, props (4.3) | `X.0le` | `identifier` | `found` |
| `axolotl.db` | acct | 40 | Estado Signal/PQ: identidades, prekeys, kyber prekeys, sessões, sender keys, filas de stanzas recebidas | `X/FX8`, `X/0h2` | `secret` | `found` |
| `sync.db` | acct | 54 | Coleções e mutações de app-state sync, mutações pendentes, estado de history-sync, mensagens peer, erros de reenvio de mídia | `X/26g` | adjacente a `secret` | `found` |
| `status.db` | acct | 2 | Store de Status (stories) separado do msgstore | `X/1rX` | `content` | `found` |
| `stickers.db` | acct | 53 | Pacotes instalados/baixáveis/de terceiros, recentes, busca de avatar-sticker, sons de sticker | `X/6IL` | `identifier` | `found` |
| `media.db` | acct | 29 | Estatísticas de jobs de mídia, estado de download Express Path, flags de nota de voz em rascunho, mapa de ids de mídia compartilhada, histórico de busca | `X/0na` | `identifier` | `found` |
| `events.db` | acct | 20 | Cache de Events (estilo calendário, RSVP); descartado e recriado em up/downgrade | `X/6IK` | `identifier` | `found` |
| `location.db` | acct | 2 | Estado de compartilhamento de localização ao vivo (`location_sharer`, `location_cache`, `location_key_distribution`) | `X/6IJ` | `identifier` | `found` |
| `payments.db` | acct | 5 | Cache de pagamentos (`methods`, `contacts`, `tmp_transactions`, `receipts`) | `X/6IM` | `identifier` | `found` |
| `qp_payload.db` | acct | 1 | Payloads de Quick Promotions (`quick_promotion_payload`) | `X/6IC` | `config` | `found` |
| `chatsettings.db` | acct | 1 | Configurações de aparência/notificação por chat (`settings` e mais 3 tabelas) | `X/0ha`, store `X/0hK` | `identifier` | `found` |
| `commerce.db` | acct | 1 | Carrinho de business do lado do comprador e promoções aplicadas (5 tabelas) | `X/6IA`, `X/LZM` | `identifier` | `found` |
| `companion_devices.db` | acct | const de código 27 | Lista de dispositivos vinculados, capacidades, limites de history-sync (4 tabelas) | `X/1RR`, `X/6IN` | `identifier` | `found` |
| `daily_metrics.db` | acct | 9 | Acumuladores de analytics de uma vez por dia (13 tabelas; 14 na cópia da conta, extra `updates_tab_daily`) | `X/6IE` | `telemetry` | `found` |
| `_jobqueue-WhatsAppJobManager` | acct | 1 | Fila de jobs persistente (`queue(_id, item, encrypted)`), rollback journal, não WAL | `X/Evu`, `X/Exv` | `content` | `found` |
| `backup.db` | global | 0 (cabeçalho; versão em `backup_props`) | Inventário de backup na nuvem e contabilidade de offload de mídia (vault) (`backups`, `local_files`, `remote_files`, `offloaded_media`) | `X/26h` | `config` | `found` |
| `account_switcher.db` | global | 4 | Caixa de notificações de contas inativas (`notifications`, `props`) | classes de notificação multi-conta | `identifier` | `found` |
| `emojidictionary.db` | global | 1 | Índice de busca por palavra-chave de emoji (`emoji_search_tag`) | `X/6I4`, `X/7RA` | `none` | `found` |
| `com.google.android.datatransport.events` | global | 5 | Buffer offline de eventos do Google Transport SDK (ML Kit, logging do FCM, `GDT_CLIENT_METRICS`), rollback journal | SDK Google (`X/02Y`, `X/031`) | `telemetry` | `found` |
| `no_backup/androidx.work.workdb` | por acct (peculiaridade de caminho) | 23 | DB de jobs do WorkManager (`WorkSpec`, `WorkTag`, `WorkName`, `Dependency`...) | AndroidX Room | `config` | `found` |

### 4.2 Contêiner `msgstore.db`

| Fato | Detalhe | Tier |
|---|---|---|
| Formato | SQLite 3 simples sem criptografia, UTF-8, `page_size` 4096, `auto_vacuum` 1 (quem define: `unknown`), `application_id` 0; o código trata um arquivo de aparência cifrada como erro | `found` |
| Journal | WAL (`-wal`, `-shm`); o modo WAL vem do padrão da plataforma para `SQLiteOpenHelper` (sem chamada explícita), `inferred`; o `-journal` legado só é tratado para limpeza | `found` / `inferred` |
| Pragmas de abertura | `synchronous=NORMAL`, `cache_size=<n>`, `secure_delete=1` | `found` |
| Versionamento de schema | `user_version` 1, nunca usado para migração; `onUpgrade` registra log e chama `onCreate` | `found` |
| Migração | Declarativa e idempotente: 445 classes de módulo de schema (`X/0LV`: tabelas, índices, triggers) reconciliam a cada abertura; colunas ausentes via `ALTER TABLE ADD`, NOT NULL sem default é recusado; a chave de props guarda um hash do schema | `found` |
| Tamanho do schema | 333 tabelas em `sqlite_master` (332 de usuário + `sqlite_sequence`), 279 índices, 445 triggers, 4 views (`available_message_view`, `chat_view`, `deleted_messages_view`, `deleted_messages_ids_view`) | `found` |
| Sem foreign keys | Limpeza por triggers `BEFORE DELETE` nomeados `<parent>_bd_for_<child>_trigger` (147 em `message`, 29 em `chat`) | `found` |
| Journal de backup | 36 tabelas carregam triggers `<table>_insert\|update\|delete_for_backup_changes_trigger` que acrescentam (`operation`, `table_name`, `table_row_id`) a `backup_changes`; o backup incremental exporta as linhas alteradas | `found` |
| Integridade/reparo | `X/0Fl` (`msgstore-manager/checkhealth`, quarentena, `deleted-corrupt-db`), `X/0FE` (`MessageStoreLifecycleManager`) | `found` |
| Sensibilidade | Texto de mensagens em claro, grafo de contatos, chaves de mídia, `feature_key_store`, cópia FTS em claro: o arquivo inteiro é `secret` | `found` |

Famílias de tabelas (o research archive documenta 166 + 167 = 333 tabelas em duas metades; as contagens por família abaixo vêm da segunda metade; apenas nomes, o detalhe por tabela está no research archive):

| Família | Exemplos |
|---|---|
| Agenda de endereços e identidade | `jid`, `jid_map` (PN para LID), `jid_user_metadata`, `lid_display_name`, `lid_chat_state`, `lid_pn_learn_state` |
| Chats, rascunhos, etiquetas | `chat`, tabelas de estado por chat, rascunhos, etiquetas/listas |
| Business | agentes, mensagens de ausência, palavras-chave, tabelas de interop |
| Núcleo de mensagens e tabelas satélite | `message` e satélites por mensagem, mensagens de modo temporário e de privacidade, payloads tipados (localização, eventos, commerce, convites, chamadas) |
| Mídia | `message_media`, thumbnails, metadados de mídia (5 tabelas) |
| Add-ons | reações, votos, fixações, recibos (8 tabelas de recibos/dispositivos) |
| Grupos e estado de sender-key | tabelas de grupo, contabilidade de sender-key |
| Chamadas e Meta AI/bots | logs de chamadas, tabelas de bot/IA (TEE/Private AI e threads: 7) |
| Pagamentos e divisões | 14 tabelas (mensagens de pagamento, `pay_transaction`, divisões) |
| Enquetes | 10 tabelas |
| Mensagens citadas (resposta) | 18 tabelas |
| Mensagens de sistema | 34 tabelas (`message_system*`) |
| Extensões de payload | 31 tabelas (texto, templates, interativo, contatos, stickers) |
| Newsletters (canais) | 12 tabelas |
| Status | 9 tabelas |
| Busca full-text | tabelas FTS4 e tabelas shadow |
| Journal de backup e infraestrutura | `backup_changes`, 2 tabelas de infraestrutura |

Cerca de 40 entradas nas listas não resolvidas dos documentos do msgstore não têm classe de store encontrada por nome literal (papel apenas pelas colunas, `inferred`), por exemplo `chat_future_proof_signal`, `broadcast_chat_details`, `agent_chat_assignment`, `agent_devices`, `away_messages`, `keywords`, `message_invoice`, `invoice_transactions`, `call_unknown_caller`, `ai_agentic_metadata`.

### 4.3 Contêiner `wa.db`

| Fato | Detalhe | Tier |
|---|---|---|
| Forma | `user_version` 95, `page_size` 4096, WAL; 108 tabelas (94 regulares + 12 internas de FTS4 + `android_metadata` + `sqlite_sequence`), 115 índices, 26 triggers; 27 tabelas usam AUTOINCREMENT | `found` |
| Opener | `X.0le` (`WaDatabaseHelper`, "contacts database"), literal de versão 95; `onDowngrade` chama `onCreate` | `found` |
| Schema | Declarativo: classes registradoras por tabela (546 em todos os DBs do app) alimentam um modelo de schema reconciliado por `X.0e9`. Linha de fingerprint `wa_props.wa_db_schema_version` = `ConsumerBeta-<32 hex>` (constante do APK); divergência dispara uma reconciliação completa em uma transação | `found` |
| Verificação forçada | O booleano `force_wadb_check` (arquivo de prefs desconhecido) força a reconciliação | `found` (chave), `unknown` (arquivo) |
| Upgrade legado | O switch de `onUpgrade` (3..94) em sua maioria descarta tabelas derivadas: o wa.db é tratado como reconstruível | `found` |
| Corrupção | `onCorruption` deleta via o coordenador de remoção de DB e recria; contatos reconstruídos pelo contact sync | `found` |
| Triggers | Foreign keys soft por string de JID (sem FKs declaradas): BEFORE DELETE em `wa_contacts` propaga para linhas de business-profile, group-admin, trust-signal e FTS; BEFORE UPDATE em mudança de `jid` re-indexa `wa_biz_profiles`, `wa_coex_properties`, `wa_org_contacts` (caminho PN para LID) | `found` |
| Backup | `WaDatabaseBackupProducer` (`X.KQL`) copia apenas `group_membership_approval_requests`, `group_membership_form_submissions`, `wa_trusted_contacts`, `wa_trusted_contacts_send` para um `wa-backup.db` separado (local de staging `unknown`; ausente no pull) | `found` / `unknown` |
| `wa_props` | Store genérico de chave/valor: fingerprint do schema, checkpoint da agenda de endereços (`ab_table_*`), flags de migração de LID, flags de limpeza única, chaves `canonical::` e `tee::` (cache de token ACS do TEE, preferência de relay, JSON de config OHTTP assinado), `read_self_watermark_last_sent_sts::<chat jid>`, caches de uso de armazenamento e tamanho de backup, chaves `media_daily::`, contadores de snapshot do integrity-inbox | `found` |

Grupos de tabelas (somente nomes):

| Grupo | Tabelas |
|---|---|
| Núcleo de contatos | `wa_contacts`, `wa_address_book`, `system_contacts_version_table`, `wa_contacts_pending_operations`, `wa_contacts_created_within_wa`, `wa_contact_details`, `wa_contact_server_signals`, `wa_contact_refresh_pending`, `wa_contact_refresh_patch_log`, `wa_contacts_fts`, `wa_vnames`, `wa_vnames_localized` |
| Privacidade e listas de bloqueio | `wa_block_list`, `wa_block_list_interop`, `wa_about_block_list`, `wa_cover_photo_block_list`, `wa_last_seen_block_list`, `wa_pix_block_list`, `wa_profile_links_deny_list`, `wa_profile_photo_block_list`, `wa_group_add_allow_list`, `wa_status_view_allow_list`, `wa_stickers_allow_list`, `wa_pn_sharing_list` |
| Grupos e comunidades | `wa_group_admin_settings`, `wa_group_descriptions`, `group_membership_count`, `group_relationship`, `subgroup_info`, `community_settings`, `member_suggested_groups_v2`, `group_membership_*` (approval, form), `group_non_wa_invites`, `group_suspension_appeal`, `recently_accepted_deeplink_invites` |
| Trust e pontos de entrada | `wa_trusted_contacts`, `wa_trusted_contacts_send`, `wa_last_entry_point`, `wa_logging_entry_point`, `start_chat_trust_signals`, `wa_coex_properties`, `dismissed_chat`, `mm_notification_impression`, `dismissed_contacts` |
| Solicitações de conexão (entre apps) | `inbound_connection_requests`, `outbound_connection_requests`, `dismissed_connection_requests`, `foa_crosspost` |
| Business e bots | `wa_biz_profiles` (+ tabelas filhas), `wa_biz_brand_id_list`, `wa_biz_integrity_signals`, `wa_biz_integrity_chat_settings`, `wa_bot_profiles`, `wa_bot_commands`, `meta_ai_memory`, `wa_orgs`, `wa_work_public_contact_info`, `wa_subscriptions`, `wa_cover_photos`, `profile_links` |
| Status, ranking, ML | `status_ranking`, `status_ranking_global`, `status_prefetch_info`, `wa_chat_ranking_scores`, `wa_ml_models`, `integrity_inbox_snapshot` |
| Monitoramento de armazenamento | `wa_storage_monitoring_jobs`, `wa_storage_monitoring_data`, `wa_contact_storage_usage` |
| Config e diversos | `wa_props`, `wa_newsletter_props`, `quick_promotion_payload`, `dogfooder_diagnostics_events` |

### 4.4 Mecânicas compartilhadas dos bancos menores

| Mecanismo | Detalhe | Tier |
|---|---|---|
| Helper Schema-API | `X/0h1` ("SchemaApiSQLiteOpenHelper") declara tabelas, índices, triggers; a tabela chave/valor `props` por DB guarda um hash do schema; usado por `account_switcher`, `axolotl`, `commerce`, `daily_metrics`, `companion_devices`, `chatsettings` | `found` |
| Conteúdo no WAL | Vários DBs mostram um arquivo principal de 4096 B e todas as páginas no `-wal` (por exemplo `events.db`, `sync.db`, `payments.db`, `companion_devices.db`); o `.db` bruto sozinho parece vazio até o WAL ser aplicado | `found` |
| Regra de tamanho do WAL | Muitos WALs param em exatamente 524,288 B (`journal_size_limit` do Android de 512 KiB); WAL de 0 byte = totalmente checkpointed (`commerce`, `stickers`); `-shm` é sempre 32,768 B | `inferred` (comportamento da plataforma) |
| DBs sem WAL | `_jobqueue-WhatsAppJobManager` e o DB do datatransport usam rollback journals (sobra de `-journal` de 0 byte) | `found` |
| DBs reconstruíveis | `events.db` descarta todas as tabelas na mudança de versão; os upgrades do `wa.db` em sua maioria descartam e recriam; `stickers.db` descarta e restaura do backup em caso de corrupção (`sticker_picker_restore_from_backup`) | `found` |
| Foreign keys | Emuladas por triggers (`status.db`: 22 `status_bd_for_<child>_trigger` de 51); o helper do `media.db` liga as foreign keys | `found` |
| Tabelas do `axolotl.db` | `identities`, `prekeys`, `signed_prekeys`, `kyber_prekeys`, `prekey_uploads`, `sessions`, `sender_keys`, `fast_ratchet_sender_keys`, `message_base_key`, `pq_session_upgrade_device_state`, `chat_stanza_queue`, `unordered_stanza_queue`, `preacks`, `stanza_sts`, mais tabelas genéricas; 18 tabelas no total; nenhuma criptografia em nível de arquivo encontrada | `found` |
| `account_switcher.db` | Único DB global além de backup/emoji/datatransport; tabelas `notifications`, `props` | `found` |
| Peculiaridade do caminho do DB do WorkManager | A cópia da conta 1013 fica em `accounts/1013/databases/data/user/0/com.whatsapp/accounts/1013/no_backup/androidx.work.workdb`: um caminho absoluto foi re-enraizado pelo resolvedor de caminhos ciente de conta | `found` (caminho), `inferred` (causa) |

### 4.5 Arquivos que não são banco em `databases/`

| Arquivo | Papel | Tier |
|---|---|---|
| `<db>-wal`, `<db>-shm` para 18 DBs | Arquivos auxiliares de WAL e wal-index | `found` |
| `_jobqueue-WhatsAppJobManager-journal`, `com.google.android.datatransport.events-journal` | Sobras de rollback journal de 0 byte | `found` |
| `companion_device.db` (0 B, singular), `signal.db` (0 B) | Nenhum literal de qualquer um dos nomes em todo o smali, resources ou assets da 49.6; criados no mesmo segundo sem journal/WAL; os stores reais são `companion_devices.db` e `axolotl.db`. Melhor leitura: criados por ferramenta ou sonda, não pelo WhatsApp | dono `unknown`; ausência de literal `found` |

---

## 5. `files/`

Duas raízes: `files/` (nível do app) e `accounts/<dir_id>/files/` (nível da conta). O mesmo código escreve em qualquer uma conforme o Context. Cópias por conta de diretórios de assets podem ser subconjuntos obsoletos (mtime = criação da conta) enquanto buscas posteriores vão para o nível do app (`inferred`).

### 5.1 Identidade, backup e estado de registro (classe secret)

| Entrada | Raiz / conta | Formato | Papel | Escritor / leitor (49.6) | Tier |
|---|---|---|---|---|---|
| `me` | ambas, 158 B | `com.whatsapp.Me` serializado em Java (`cc`, `jabber_id`, `lid`, `number`) | O registro de identidade da própria conta; deletado por `removeMe` em logout/unregister (também deleta a pref `self_lid`) | `X/08E` MeManager (`memanager/setMe`), `X/0Bv` MePersistenceStore | `found` |
| `key` | ambas, 158 B | `byte[]` serializado em Java | Arquivo de chave do backup local legado (crypt14); selecionado por `X/KPm` quando o E2EE de backup está desligado; escritor não localizado | `X/KPm`, `X/LgA` | leitor `found`, escritor `unknown` |
| `rc2` | ambas, 69 B | `byte[]` serializado em Java, AES/OFB com chave derivada por PBKDF2 mais HMAC-SHA1 | Blob cifrado de registro/recuperação (`hasinrc` na requisição de registro); deletado ao concluir o registro | `X/00P`, `X/Lso`, `X/MXO`, leitor `X/LlC` | `found`; significado de `rc` `inferred` |
| `password_data.key` | raiz, 177 B | `ObjectOutputStream`: int de versão, hash[64], salt[64], int de iterações | Verificador local da senha do backup E2EE (`PasswordData`) | `X/1Sc` (`encb/EncBackupLocalStorage`) | `found` |
| `encrypted_backup.key` | raiz, 88 B | `byte[]` serializado em Java contendo um blob envolvido pelo Keystore | Chave raiz do backup cifrado; fallback em texto claro apenas abaixo da API 23; escrita atômica com fsync e releitura; o irmão `vault_backup.key` está ausente | `X/1Sc`, lido por `X/KPm`/`X/LgA` | `found`; composição do blob `inferred` |
| `backup_token`, `foa_backup_token` | ambas, 382 B | Cache serializado em Java (v1, mantido para rollback); também protobuf no Google BlockStore, prefs e arquivos `*_v2` | Tokens para login automático sem SMS após reinstalação; o token FoA é entregue por um broadcast de app Meta irmão (`com.facebook.GET_FOA_BACKUP_TOKEN`) | `X/Ll4` BackupTokenUtils, `X/KQN` backup agent | `found` |
| `login_failed` | raiz, 5 B | `DataOutputStream`: boolean + int | Flag persistida de login-failed e código de motivo; sobrescrita a cada mudança de estado (tudo zero = não falhou); classe `none` | `X/0FT` LoginManager (`loginmanager/failed/save login_failed`) | `found` |
| `invalid_numbers` | ambas, 73 B | `HashSet` serializado em Java | Números de telefone que o contact sync considerou inutilizáveis, para não serem reenviados; cresce com os syncs, nenhuma limpeza rastreada; classe `identifier` | `X/25S`, usuário `X/21g` ContactSyncRequestExecutor | `found` (classe), semântica `inferred` |

### 5.2 Assets baixáveis e servidos pelo servidor (classe `none`)

| Diretório | Conteúdo | Escritor | Ciclo de vida | Tier |
|---|---|---|---|---|
| `downloadable/` (473 arquivos) | `manifest.json` (bundles `categories.doodle_emoji` + `id_hash`, `categories.filter`), `doodle_emoji_<idx>_<hash>/` (100 PNGs cada, `e<NNNN>.png`), `filter_<idhash>/` (5 PNGs estilo LUT), `wallpaper-v3-1/`, `wallpaper-v4/` (apenas thumbnails JPEG), `bloks_pay/` opcional | `X/X77` ManifestManager (máquina de estados `UP_TO_DATE/READ_NEEDED/NO_MANIFEST/MANIFEST_STALE/LOADING_FAILED/LOADING`), `X/X5M` CategoryManager, wallpaper `X/OIF`/`X/OHm`; URL `https://<host>/wa/static/downloadable` com `category`, `locale`, `existing_id`, `version`, respondida com um header `idhash`; stream ZIP com verificações de zip-slip; hashes locais mantidos em `com.whatsapp_preferences_light` | Em `files/`, portanto incluído no backup e sobrevive a "limpar cache"; nenhum caminho de código encontrado que delete diretórios `doodle_emoji_*`/`filter_*` substituídos (limpeza `unknown`) | `found` |
| `privacy_disclosure/<id>/` (252 arquivos, 52 dirs) | Imagens (bytes WebP com nome `.png`) e um JSON Lottie por id de disclosure | `X/57H` `DisclosureIconsFetcher`, renderer `X/5Xd`; estado em `privacy_disclosure_store.xml` | Wipe completo por `X/13m.A06()` na mudança de login / remoção de conta; sem eviction por arquivo | `found` |
| `NetworkResource/` (45 arquivos, sub-store `Dynamic/`) | Arte de chat-transfer, amostras de sticker de IA, JSON Lottie de emoji (`v<k>_<name>_<codepoints>_...`), ttf/webp, `.m4a` de call-screening em `Dynamic/` | `X/Nyc` (`NetworkResourceDownloadTask`), `X/NKG` (dynamic); 104 ids de recurso enum `X/YJR` | O cron diário deleta recursos de um conjunto que está vazio na 49.6 (na prática sem eviction); nova busca limitada a uma vez por dia por id | `found` |
| `Avatars/` (144 arquivos) | Thumbnails `<jid>.j` (JPEG, `.j` é a extensão própria do app), `me.j`; indexados por `@s.whatsapp.net`, `@newsletter`, `@g.us`, `@lid`, `@bot` | `X/0jY` ContactPhotoHelper (`.tmp`, fsync, rename; cache LRU de bitmaps) | Sobrescritos na mudança de foto, deletados na exclusão da foto; nomes de arquivo carregam números de telefone/LIDs: classe `identifier` alta | `found` |

### 5.3 Bibliotecas, modelos, mídia

| Entrada | Conteúdo | Escritor / leitor | Ciclo de vida / notas | Classe | Tier |
|---|---|---|---|---|---|
| `decompressed/` (apenas raiz, 89 arquivos, 69.7 MB) | `libs.spo/` com 84 `lib*.so` (aarch64, NDK r25c), token `.superpack_version` `<versionName>:<abi>:<apk mtime s>`; packs `strings_en.spo`, `strings_de.spo` | `X/0Cx` (`whatsappassetdecompressor`, `AssetDecompressor` do libsuperpack); leitores `WhatsAppLibLoader`, `AbstractAppShellDelegate` | Redescomprimido quando o token diverge; outros locales preenchidos sob demanda (foi encontrado um pack alemão obsoleto da 37.6); byte-idêntico ao `Libs/` de ground truth usado para o relatório de native-libs | `none` | `found` |
| `ML_MODEL/<model>/<model>_<version>` (51 arquivos raiz, 49 conta) | Modelos ExecuTorch `ET12` (`wa_bwe_pl_classifier_mobile`, `wa_bwe_undershoot_mobile`, `wa_bwe_hd_target_mobile`, `wa_bwe_quickhd_mobile`, `wa_media_vmos_mobile`, `wa_media_ns_mobile`, `wa_transport_mobile`), um blob `DNNw` (`wa_media_mlow_companion_mobile`), rankers XGBoost (`whatsapp_forward_picker_ranker`, `whatsapp_status_ranker`, `whatsapp_status_audience_allow_list_ranker`, `whatsapp_status_prefetch`) | `X/GcW` MLModelManager, cache `X/Gdt`, `X/GgU` LargeMlModelDownloadManager (BWE, só Wi-Fi); `libexecutorch.so` em runtime via `WhatsAppDynamicExecuTorchLoader` | Atualizado quando a versão da AB-prop muda; versões antigas permanecem até `removeModels` ou o cron v2 | `low` | `found`; mapeamento para funcionalidades de chamada em parte `inferred` |
| `ExoPlayerCacheDir/videocache/` (24 arquivos) | Arquivos de span do `SimpleCache` do ExoPlayer `<id>.null.<stream><a\|v>.-1.<token>.mp4.<pos>.<ts>.v2.exo` | `X/TtA` video CacheManager; registrado no registro Cask `X/Wq2` | Eviction por time-to-live no código (`runTimeToLiveCacheEviction`); funcionalidade por trás dos vídeos não rastreada | `medium` | `found` / `inferred` |
| `Stickers/` | `<base64 plain hash>.webp`, `<hash>.was` (zip com JSON Lottie, `application/was`), ícone de bandeja do pacote embutido | caminhos `X/0H4`, stores de stickers; hash = `plain_file_hash` em `stickers.db` | ícones de bandeja copiados para um local excluído do backup | `medium` | `found` |
| `ViewOnce/` | `IMG-<8 base36>.jpg` mais `.nomedia` | tabela de diretórios de mídia `X/8cy`, `X/OII` | Privado do app (ao contrário de `WhatsApp Images`); classe `high` | `high` | `found` |
| `Wallpapers/` | `received_theme_<theme id>_<message row id>` JPEG sem extensão | `X/OmJ` (`SharedChatThemeSettingManager`), `X/MpY` | Copiado quando chega um tema de chat compartilhado; o legado `files/wallpaper.jpg` está ausente | `medium` | `found` |
| Outros | `StickerAudio/` (`.opus`), `SavedStickerAudio/`, `Gifs/`, `Drafts/`, `Payment Backgrounds/`, `Channels Admin Profile Photos/`, `billpayments/`, `doodle_state/`, `biz_directory/directory_recent_search_history`, `meta_ai_*_list.json.<lang>`, `music_catalog_disk_cache.json`, `me.jpg`, `me_cover_photo.jpg`, marcadores `.nomedia` em `GroupHistory/`, `WhatsApp Images/`, `WhatsApp Video/` | vários | Caches de conteúdo e mídia; muitos diretórios de trabalho vazios | mixed | `found` (layout) |

### 5.4 Diretórios de logs e telemetria

| Entrada | Conteúdo | Escritor | Notas | Classe | Tier |
|---|---|---|---|---|---|
| `Logs/` (raiz, 3 arquivos, 30 MB) | `whatsapp.log` (texto, formato de linha `<ts> LL_<V\|D\|I\|W\|E\|A> <tag> [<tid>:<thread>] <msg>`), arquivos diários `whatsapp-<date>.<N>.log.gz` | `com.whatsapp.infra.logging.Log` (`X/005`); rascunho de rotação `.tmp` | Rotação diária + gzip; o final do log pode carregar identificadores, tratar como sensível | `high` | `found` |
| `falco/` | `FFLogger.sql` (SQLite, WAL, `user_version` 18; tabelas `batch`, `event`, `buffer_event`, `event_config`, `collection_constraint`, `checksum`, `claim`, `upload`), `fflogger_health_counters.bin` (legado 2 MiB), `hc_v2/<hex of package name>/fflogger_health_counters.bin` | nativo `libffsingletonmerged.so`; o Java `WAFalcoLoggerImpl` cria o diretório | Linhas de `claim` são adjacentes a secret; `event_config` carrega milhares de linhas de amostragem por evento (2869 nomes `wam_` na raiz); deleção de linhas após o upload `inferred` | `medium` | `found` |
| `wam/` (11 arquivos) | `wam-metadata` (magic `MTD`), `WAMMetadataPrivateCredential-0`, `WAMMetadataPSIDProfile-0-<n>` (8 ids de perfil), `wamt-a-0-0-<n>` (buffer de transporte de 64 KiB, magic `WMT`, `<n>` cresce) | runtime WAM do `libwhatsapp.so` via `com.whatsapp.wamsys.JniBridge` | A credencial privada autentica o canal WAM privado; significado dos campos `unknown` | `medium` | `found` |
| `mobileconfig/` (10 raiz, 14 conta) | `<short id>@s.whatsapp.net.data/` com `<k>.mctable` (tabela de valores, cabeçalho `3c f1 01 08`, depois u32 com o tamanho do arquivo) e `<k>.meta` (ids de parâmetro, tipos, padrões), mais arquivos de índice/rate-limiter | `libmobileconfig-jni.so`; fetcher `X/1ov` | Tabelas de parâmetros dirigidas pelo servidor por usuário; internos `unknown` | `medium` | estrutura `found` |

### 5.5 Bootstrap de config e estado de bibliotecas

| Entrada | Papel | Tier |
|---|---|---|
| `lacrima/experiments.bin` (magic `LEXP`, versão 1, entradas tipadas, CRC final), `experiments.bin.lock`, `lacrima_boot_count` | Snapshot de experimentos à prova de crash lido antes da pilha AB-prop/MobileConfig, mais um contador de boot que detecta crash loops; escrita atômica via `.tmp` (`X/07G`, `X/07E`) | `found` |
| `GkBootstrap/mc_ratelimit_api2` (4 B), `MNSResolverCache/dns` (magic `MNSD`), `http/historical/vps_network_info_store`, `app_state/1` (2048 B) | Marcador de rate limit de busca do mobile-config (intervalo de 30 dias com jitter, `X/Tvx`, `X/083`); cache DNS do Meta Network Stack (escritor nativo, layout de registro `unknown`); histórico de qualidade de rede por linhas para o player de vídeo (`id=,bw=,ttfb=,ts=,bwt=`); anel de tombstones de navegação de UI com eventos recentes de ciclo de vida lido pelo próximo relatório de crash/ANR (`X/0Bq`) | `found` |
| `cldr_strings_<N>.pack`, `strings_de_<N>.pack` (um novo pack por mtime do APK, os antigos não são deletados), `dynamic_string_bundle.langpack`, `dynamic_string_bundle.adopted.langpack`, `statistics.json` (contadores de mensagens/mídia), `network_statistics.json` (`rx_data`, `tx_data`) | Packs de localização, bundles de dynamic string, os contadores de uso de rede das Configurações (zerados pelo usuário) | `found` |
| `PersistedInstallation.<b64>+<b64>.json`, `generatefid.lock`, `DATA_ServerControlledParametersManager.data.v1.com.whatsapp`, `SavedClientParameters.data.cs`, `_m_t`, `phenotype_storage_info/shared/storage-info.pb`, `ShortcutInfoCompatSaver_share_targets/` | Firebase Installations, estado de GMS/Phenotype e atalhos AndroidX (não é lógica do WhatsApp) | `found` |
| `accounts/1013/files/.Shared/<b64>.tmp.chck` (2 x 0 B), `.trash/<uuid>/` (2 dirs vazios), `uj_files/`, `hatch_device_node_sync/`, `wa_canary/`, `migration/export/` | Arquivos temporários/de lock e diretórios de trabalho vazios criados sob demanda | `inferred` (papéis) |
| `files/shared_prefs/` | Prefs globais do dispositivo (3.1) | `found` |

### 5.6 `mobileconfig` e mapas estáticos de parâmetros

| Item | Detalhe | Tier |
|---|---|---|
| `assets/params_map_v4_u1/u2/u4/u6.txt` | Não é texto, não é cifrado: tabelas binárias little-endian, cabeçalho de 30 bytes (magic `v4`, verificação de magic `0x7fff`, chave de versão, contagem N, comprimento do hash + hash ASCII) depois N entradas de 8 bytes (`param_id` 9 bits, bits de tipo de valor, offsets). Sufixo = shard de largura de valor (1, 2, 4, 6 bytes). Índice de layout estático consumido por `libmobileconfig-jni`; guardam layout, não valores padrão | `found` (layout), `inferred` (semântica dos campos) |
| Contagens na 2.26.41.6 | `u1` 575, `u2` 20,844, `u4` 72, `u6` 35 entradas | `found` |
| Relação com a raiz de dados | As tabelas `mobileconfig/` por usuário acima guardam os valores atribuídos pelo servidor; os mapas do APK guardam o layout dos slots | `inferred` |

(Semântica completa de AB-prop e MobileConfig: `WA_AB_PROPS.md`.)

---

## 6. `cache/` e `accounts/<id>/cache/`

O `cache/` global (284 arquivos, 43 entradas de nível superior) é `getCacheDir()`; o cache da conta é `accounts/<id>/cache` (31 entradas). Qual deles um escritor usa é decidido pelo Context que recebeu; ciente de conta por design: Pathfinder (log "refusing shared-cache fallback to preserve account isolation") e o stash do Bloks.

| Diretório | Raiz | Escritor / papel (49.6) | Classe | Tier |
|---|---|---|---|---|
| `.facebook_cache` | G | DiskLruCache de tiles do Facebook Maps SDK (`X/K2d`) | `identifier` (localização aproximada) | `found` |
| `qpl/` (`qpl_<version>_<i>.txt`) | G, A | `X/0C3` `QplFSWriter`; traces QPL em JSON-lines com cabeçalho (`app_version`, `app_build_number`); um conjunto por build instalado; as famílias de chaves de anotação incluem timing de GraphQL/MEX (`operation_name`, `doc_id`, `client_doc_id`, `cache_hit`, `status_code`) | `identifier` | `found` |
| `voip/` | G | Store nativo de histórico VoIP: primeira linha = CRC-32 decimal do restante, depois JSON `WA_STORAGE_ROOT_NODE` (`kCallingHistory*RecordType`, `wa_voip_history.json`) | `identifier` | `found` |
| `LARGE_ML_MODEL/`, `ML_MODEL/` | G, A | Modelos ML de banda de chamada (ExecuTorch `ET12`), diretório temporário de download | `none` | `found` |
| `tigon_http_client/`, `tigon_cache/` | G (A para o primeiro) | Estado persistente do Tigon (cliente HTTP/QUIC da Meta em `libwhatsappmerged.so`): `dns`, `mvfst_resumption_fizz`, `secure_tcp_resumption` (magic `MNSD`); `tigon_cache` pertence ao `TeeTigonHttpClient` (relays TEE/OHTTP) | `secret` (tickets de resumption) | `found` |
| `thumb_decoded_cache` | G, A | `ThumbDiskCache` (`X/QVS`, 50 MiB) | `identifier` | `found` |
| `Profile Pictures` | G, A | helper de foto de perfil `X/0jY` | `identifier` | `found` |
| `event_cover_images`, `events` | G | Imagens de capa de Events (DiskLruCache de 16 MiB), JSON de capas predefinidas | `none` | `found` |
| `interop_image_cache`, `privacy_disclosure_image_cache` | A | DiskLruCaches do carregador de imagens (8 MiB) | `identifier` / `none` | `found` |
| `bk_cache_dir`, `bloks_entrypoints_shared_templates_session_scoped` | G, A | Caches em disco do Bloks (`X/BWc`, `X/Wfy`) | `none` | `found` |
| `crash_upload`, `minidumps`, `account_report`, `export_*` (6), `flows_responses`, `avatar-temporary`, `mlkit_docscan_ui_client`, `hatch_workspace_thumbs`, `Places` | G, A | Diretórios de staging (relatórios de crash, minidumps via Lacrima, GDPR/export, respostas de Flows, resultados de doc-scan); em sua maioria vazios em repouso | `identifier` | `found` / `inferred` |
| `SSLSessionCache` | G, A | diretório de `android.net.SSLSessionCache` | `secret` quando populado | `found` |
| `ai_presets_thumbnails`, `lottie_network_cache`, `sticker_outlines`, `sticker_sound`, `stickers_cache`, `music_album_artwork`, `music_media`, `ar_effects_cache`, `pathfinder`, `simple_db_migration`, `com.google.android.gms.maps.volley` | G / A | Caches de presets/Lottie/sticker/música/AR, config de unsampling do Pathfinder, armazenamento de arquivos do SimpleDbMigration, cache de tiles do GMS Maps | `none`/`identifier` | `found` / `inferred` (escritor de AI presets não localizado) |
| `data/user/0/com.whatsapp/...` | G, A | Arquivo `ProcessLock` do Room para o DB do WorkManager | `none` | `found` |
| `Crash Reports/ANR Variations`, `WebView/` | G | Artefatos do Chromium WebView (lista de variations, cache HTTP) | `identifier` | `inferred` |

Allowlist de compartilhamento de arquivos: o path provider `X/0H4` devolve um `HashSet<File>` de diretórios (cache: `export_chats`, `export_chat_folder`, `export_gdpr`, `export_personal_dyi`, `export_business_dyi`, `export_business_activity`, `flows_responses`, `account_report`, `avatar-temporary`, `stickers_cache`, `music_album_artwork`, `mlkit_docscan_ui_client`; files: `Gifs` e outros); `X/1gq` monta uma allowlist de prefixos de caminho canônico (`externalfilevalidator/initializing allowlist lazily`). Ela controla quais diretórios privados do app podem ser expostos via FileProvider/intents, não a eviction (`found`).

Eviction em geral: o SO pode deletar qualquer diretório de cache; os caches do app são instâncias de `libcore.io.DiskLruCache` com limite rígido de tamanho ou código explícito de purge (`inferred` a partir do comportamento da plataforma mais o código de cada cache).

---

## 7. Pequenos diretórios de nível superior

| Diretório | Arquivos | Conteúdo e papel | Dono (49.6) | Classe | Tier |
|---|---:|---|---|---|---|
| `app_account_switching/` | 2 | Ver 2.3 | WhatsApp (`X/19a`, `X/06A`) | `identifier` | `found` |
| `app_light_prefs/com.whatsapp/` | 4 | Store binário LightSharedPreferences da Meta (não XML): byte de versão `01`, contagem de entradas de 4 bytes BE, por entrada um byte de tipo (`02` long, `00` boolean), chave com prefixo de comprimento. Arquivos `AppModules::InitialInstallRequestTs-1`, `AppModules::InstallLatency-1`, `AppModules::PrevDownload`, `AppModules::Uninstall`; as chaves irmãs `InitialPrefetchTime`/`LastPrefetchTime` existem no código mas não em disco | Instalador de módulos Voltron (`X/0mU`, `OxygenScheduledInstallerJobService`) | `low` | nomes/escritor `found`, layout `inferred` |
| `app_qpl/` | 5 | `qpl_sampling_config_v2.<sha256 hex>`: stream de serialização Java contendo um `SetQPLConfigDirective` HyperThrift com um int de versão; config de amostragem para QPL/Falco | Infra da Meta (`X/X02`) | `low`-`medium` | `found`; conteúdo não decodificado |
| `app_webview/` | cerca de 40 | Perfil Chromium do Android System WebView: `last-exit-info`, `pref_store`, `webview_data.lock`, `Default/` (`Preferences` com `aw_client_hints_cached_per_origin_map` para a origem de Flows, `Cookies` SQLite, `IndexedDB`, `Local Storage`, `Session Storage`, `Shared Dictionary`, `WebStorage/QuotaManager`, `shared_proto_db`, `blob_storage`) | Android WebView, acionado por activities WebView do WhatsApp (sem Chromium embutido) | `medium` | layout `found`, papéis `inferred` |
| `lib-assets/` | 3 | Contabilidade do unpacking-store do SoLoader: `dso_lock` (0 B), `dso_state` (1 byte, `01` = limpo), `dso_deps` (220 B de fingerprint do caminho do `base.apk` instalado mais o nome de origem `lib-assets`) | `X/PLO`, `X/PLN` (`fb-UnpackingSoSource`) | `low` | `found`; campos de `dso_deps` `inferred` |
| `modules/` | 1 + 2 dirs | Store de dynamic features Voltron: `usage_log` (CSV por módulo: `first_request_ver`, `last_fg_ver`, `first_entry_time`, `last_fg_result`), splits de language-pack `i18n_<locale>_<64 hex>/lib-compressed/arm64-v8a/1/` (o código também lista `npu_sr_qnn*` e módulos proxy) | `X/0mR`, `X/Pni`, `X/0FN` | `low` | `found` |
| `no_backup/` | 4 | `androidx.work.workdb` (+ `-wal`, `-shm`), `com.google.android.gms.appid-no-backup` (marcador de 0 B: detecção de restauração de backup para o store de instance-id) | AndroidX WorkManager, Firebase/GMS (`X/05C`) | `medium` | `found` |
| `code_cache/` | 0 | Code cache do framework Android | Android OS | `none` | `found` |
| `app_textures/` | 0 | Diretório de thumbnail/textura do Chromium criado quando o WebView roda pela primeira vez | Chromium (fora do APK) | `none` | `inferred` |
| `app_/testdata/map_cache.key` | 1 (48 B) | Binário opaco com nome de chave; nenhuma classe no smali, assets ou libs da 49.6 o nomeia | dono `unknown` (ver 10) | tratar como `secret` | `unknown` |

---

## 8. Resumo do ciclo de vida

| Evento | Efeito na raiz de dados | Tier |
|---|---|---|
| Instalação / atualização | `files/decompressed/` preenchido de novo quando `.superpack_version` diverge; `startup_prefs` executa migração de schema e define `run_on_connect_tasks_for_version_change`; helpers de DB reconciliam schemas a cada abertura; `critical_event_client_prefs` limpo no upgrade | `found` |
| "Limpar cache" do Android | Remove `cache/`; `files/` (incluindo `downloadable`, `Avatars`, `Logs`) sobrevive | `found` (layout), `inferred` (comportamento do SO) |
| "Limpar dados" do Android / desinstalação | Remove tudo, incluindo `files/downloadable`, perfil do WebView, `no_backup/` | `inferred` (plataforma) |
| Backup / transferência de dispositivo | `no_backup/` excluído; `files/` incluído a menos que excluído; ícones de bandeja são copiados para um local excluído do backup; `wa.db` só parcialmente no backup (4 tabelas, 4.3) | `found` / `inferred` |
| Logout / unregister | `removeMe` deleta `me` e a pref `self_lid`; `rc2` é deletado ao concluir o registro; deletar os diretórios da conta padrão poupa `account_switcher.db`, contas secundárias são deletadas em `accounts/`; regras completas de wipe: `WA_LOCAL_STORAGE.md` seção 11 | `found` |
| Adição de conta | Nova árvore `accounts/<dir_id>/` com seus próprios `databases/ files/ cache/ no_backup/ shared_prefs/`; `current_max_multi_account_unique_dir_id` incrementa e nunca é reutilizado | `found` |

---

## 9. Distinções importantes

| Não confundir | Distinção |
|---|---|
| `ab-props.xml` vs linhas `ab_table_*` de `wa_props` | As AB props ficam no arquivo de prefs; `ab_table_*` é o checkpoint de reconstrução da agenda de endereços |
| `companion_devices.db` vs `companion_device.db` | O arquivo no plural é o store real de dispositivos vinculados; o arquivo singular de 0 byte não é referenciado por nenhum código do WhatsApp na 49.6 |
| `axolotl.db` vs `signal.db` | `axolotl.db` é o store Signal/PQ; `signal.db` (0 B) não tem referência no código |
| `app_light_prefs/` vs `shared_prefs/` | O primeiro é um store binário chave/valor da Meta para a contabilidade do Voltron; o segundo é XML no formato Android mesmo quando escrito por `LightSharedPreferences` |
| `files/Avatars/*.j` vs avatar stickers | `Avatars/` é um cache de thumbnails de foto de contato/grupo/canal, não a funcionalidade de avatar 3D |
| `msgstore.db` vs `status.db` | Posts de Status têm seu próprio banco e helper |
| `downloadable/` vs "downloadable" em `app_modules.json` | O diretório é o downloader de assets estáticos; a outra palavra é metadado de módulo de funcionalidade do Play |
| `files/` vs `cache/` | `files/` sobrevive a "Limpar cache" e faz parte do backup a menos que excluído |
| Prefs do WhatsApp vs prefs de mod | Arquivos escritos por um mod Xposed na raiz de dados não são estado do WhatsApp (seção 10) |

---

## 10. Artefatos estranhos e sem explicação

| Artefato | Achado | Tier |
|---|---|---|
| Arquivos de pegada do WAEnhancer / WPPEnhacer (Xposed/LSPosed, `com.wmods.wppenhacer`) | Não fazem parte do WhatsApp. Segundo a nota de mod do research archive: `shared_prefs/WaGlobal.xml` (configurações do mod), `UnobfuscatorCache.xml`, `UnobfuscatorCacheStrings.xml`, `files/wae_stanzas.txt` (log de stanzas), `databases/com_waenhancer_message_history.db`, `databases/MessageHistory.db` (stores de anti-revoke). Aparecem apenas em uma captura de teste `wa-data-root` anterior e separada | `found` ali |
| `shared_prefs/sender_key_bucketing_rollback.xml` | Listado na pegada de mod dessa captura, mas corrigido no research archive: o experimento tem código stock (`SenderKeyBucketingRollback`) e os nomes de arquivo/chave não são referenciados por literal, então se foi definido pelo mod ou escrito pelo stock não está provado | `unknown` |
| Pull atual (2.26.49.6) | Nenhum de `WaGlobal`, `Unobfuscator*`, `sender_key_bucketing_rollback`, `wae_stanzas` existe. A ausência em um dump não mostra que o mod nunca foi instalado | `found` (ausência) |
| `app_/testdata/map_cache.key` (48 B) | Nenhuma classe do WhatsApp o nomeia; a melhor inferência é uma ferramenta de teste ou de modding no dispositivo; tratar como secret | dono `unknown`, origem de mod `inferred` |
| `databases/companion_device.db`, `databases/signal.db` (0 B cada) | Criação no mesmo segundo, nenhum literal no APK: ferramenta ou sonda, não o WhatsApp | `inferred` |
| Contexto de detecção de mod | Ver `WA_CLIENT_MOD_DETECTION.md` para o que tal mod intercepta e quais identificadores não ocorrem no stock 2.27.2.2 | n/a |

---

## 11. Mapa de sensibilidade

| Classe | Onde |
|---|---|
| `secret` | `axolotl.db`, `msgstore.db` (como um todo), `keystore.xml`, `acs_*`, `canonical_ent_credentials`, `fb_credentials_prefs`, `com.google.android.gms.appid`, `files/key`, `rc2`, `password_data.key`, `encrypted_backup.key`, `backup_token`, `foa_backup_token`, `cache/tigon_*` e `SSLSessionCache`, `wam/WAMMetadataPrivateCredential-0`, `app_/testdata/map_cache.key` |
| `identifier` | `app_account_switching/accounts`, `files/me`, `files/Avatars/`, `wa.db`, `companion_devices.db`, `chatsettings.db`, prefs CTWA por JID, segredos de thread-id, traces de `qpl/` |
| `content` | `msgstore.db`, `status.db`, `files/ViewOnce/`, `Logs/`, `_jobqueue-WhatsAppJobManager` |
| `config` / `telemetry` / `none` | Stores de AB e MobileConfig, contadores, assets downloadable e de network-resource, libs descomprimidas, modelos ML |

---

## 12. Notas / limites

### 12.1 Limites

| Limite | Detalhe |
|---|---|
| Apenas estático e estrutural | Sem execução ao vivo, sem interceptação de tráfego, nada `tested`. Linhas, valores de prefs e segredos não foram lidos |
| Um dispositivo, um momento | Atualizado a partir da 2.26.47.5 (segundo `cache/qpl`); uma instalação limpa ou outro estado de conta tem conjuntos de arquivos diferentes. O significado dos valores no lado do servidor não foi examinado |
| Somente consumer | A raiz de dados do Business (`com.whatsapp.w4b`) não foi levantada; conjuntos de arquivos e famílias de prefs podem diferir |
| Ids ofuscados | Todo id `X/...` é um localizador da 49.6; os ids não foram re-resolvidos para a 2.27.2.2 |
| Contagens | Contagens e tamanhos de arquivos vêm de um pull; contagens de linhas do msgstore deliberadamente omitidas |

### 12.2 Re-verificação contra a 2.27.2.2 (smali consumer, verificação própria)

Apenas presença de strings (rg sobre `apktool-base/smali*`): `active_account`, `account_switching`, `ExoPlayerCacheDir`, `privacy_disclosure`, `NetworkResource`, `msgstore.db`, `axolotl.db`, `account_switcher.db`, `decompressed`, `ML_MODEL`, `Avatars`, `backup_token`, `encrypted_backup.key`, `password_data.key`, `ab-props`, `app_light_prefs`, `qpl_sampling_config_v2`, `_jobqueue-`, `startup_prefs`, `com.whatsapp_preferences`, `keystore.xml`, `ViewOnce`, `mobileconfig`, `wa_bwe_pl_classifier`, `params_map_v4`, `chatsettings.db`, `companion_devices.db`, `daily_metrics.db`, `status.db`, `qp_payload.db`, `stickers.db`, `emojidictionary.db`, `sync.db`, `wa.db`, `backup.db`, `commerce.db`, `payments.db`, `events.db`, `location.db`, `media.db` ocorrem todos. `FFLogger.sql` é uma string de lib nativa (não está no smali; as strings nativas são idênticas segundo `WA_LOCAL_STORAGE.md` seção 17). Isso mostra apenas continuidade de nomes.

### 12.3 Itens desconhecidos / não verificados

| # | Item | Estado |
|---|---|---|
| 1 | Dono e origem de `app_/testdata/map_cache.key` | `unknown` |
| 2 | Dono de `companion_device.db` e `signal.db` (0 B) | `unknown` (ferramenta inferida) |
| 3 | Escritor de `files/key` (chave crypt14) | `unknown` |
| 4 | Qual arquivo de prefs guarda `force_wadb_check` | `unknown` |
| 5 | Efeito dos conjuntos `A00`/`A01` de `X/07n` e dos flags `A02`/`A03` no construtor de light-prefs | `unknown` |
| 6 | Quem define `auto_vacuum` 1 no `msgstore.db`; a origem do modo WAL é `inferred` | `unknown` |
| 7 | Local de staging do `wa-backup.db` | `unknown` |
| 8 | Limpeza de diretórios `downloadable/doodle_emoji_*` e `filter_*` substituídos | `unknown` |
| 9 | Significado dos ids de 8 dígitos de `privacy_disclosure/<id>` e do sufixo de 64 hex de `modules/i18n_*` | `unknown` |
| 10 | Layout de campos dos valores de `app_light_prefs` (bytes de tipo além de long/boolean), `lib-assets/dso_deps`, conteúdo da diretiva HyperThrift de `app_qpl` | `unknown` / `inferred` |
| 11 | Internos de `mobileconfig/*.mctable` e `.meta`, arquivos de `wam/` e expansão de PSID | `unknown` |
| 12 | Qual contexto (app vs conta) escreve cada diretório de `files/`; leitura de cópia obsoleta por conta | `inferred` |
| 13 | Número de prefs vazias de 65 bytes: o headline do research archive diz 16 mas só o chunk 3 lista 20 | não verificado, não recontado |
| 14 | Mapeamento das funcionalidades de chamada `*_bwe_*` dos modelos ML além dos nomes | `inferred` |
| 15 | Dono de `cache/ai_presets_thumbnails` e dos caches `Crash Reports`/`WebView` | `inferred` |
| 16 | Semântica dos arquivos `login_failed`, `invalid_numbers` e o nome do arquivo de checkpoint de recuperação de crash na troca de contas | `inferred` / `unknown` |
| 17 | Cerca de 40 tabelas/entradas do msgstore sem classe de store encontrada por nome (papel só pelas colunas) | `inferred` |
| 18 | Se as prefs/DBs da pegada de mod (seção 10) ainda correspondem aos builds atuais do WAEnhancer | não verificado |
| 19 | Diferenças da raiz de dados do Business (`w4b`) | não verificado |
| 20 | Detalhe de dono/chave por arquivo para chunks de prefs listados aqui apenas por família (as listas completas por chave permanecem no research archive, cerca de 180 entradas não resolvidas entre documentos) | não re-verificado |
