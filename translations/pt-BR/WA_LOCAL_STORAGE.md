<!-- src-sha1: 030f7346d25d15c9a2e07bc5baa04567a7bc6ee4 -->
# WhatsApp Armazenamento Local — Full RE Report
**Versão:** 2.26.41.6 | **Data:** 2026-10-23
**Escopo:** bancos de dados SQLite (nomes, localização, engine, versionamento, framework de tabelas), tabelas e colunas-chave de msgstore.db e wa.db, axolotl.db, sync.db e os bancos menores, backups crypt15 e arquivos de chave de backup, regras de auto-backup do Android e o content provider de migração, factory de SharedPreferences e inventário de chaves, layout de arquivos e cache, arquivos de log e telemetria, o que logout / unregister / reregister / exclusão de conta removem

---

## 1. O que é armazenado onde

Todas as afirmações são análise estática do APK decompilado e de suas bibliotecas nativas empacotadas. Nenhum dado de dispositivo foi lido. Tier: **found** = lido em código, manifesto ou strings nativas; **inferred** = deduzido a partir do código; **unknown** = não resolvido. Nomes obfuscados são como o JADX os mostra para 2.26.41.6 e mudam a cada build; não foram re-resolvidos para 2.27.2.2 (delta 2.27.2.2: seção 17).

### 1.1 Mapa de armazenamento

```
/data/data/com.whatsapp/                      (default account; secondary accounts: see 11.5)
├── databases/        msgstore.db wa.db axolotl.db sync.db status.db chatsettings.db
│                     stickers.db backup.db payments.db commerce.db companion_devices.db
│                     paa.db location.db daily_metrics.db qp_payload.db media.db ...  (+ -wal/-shm, wa-backup.db, msgstore.db-backup)
├── shared_prefs/     <name>.xml                                  (section 8)
├── files/            me  rc2  backup_token  encrypted_backup.key  Logs/  falco/  wam/  mobileconfig/
│                     decompressed/libs.spo  Stickers/  Drafts/  GroupHistory/  Wallpapers/  statistics.json ...  (section 9)
├── cache/            thumb_decoded_cache  webp_static_cache  stickers_cache  Profile Pictures  tigon_http_client ...
├── no_backup/ app_account_switching/ app_qpl/ app_minidumps/ app_light_prefs/ modules/ lib-compressed/ app_webview/
└── (Android) /Android/media/com.whatsapp/WhatsApp/   Media/  Backups/  Databases/   (section 7, 9.4)
```

| Local | Conteúdo | Sobrevive ao auto-backup do Android |
|----------|---------|------------------------------|
| `databases/` | todos os arquivos SQLite | não: todo domínio é excluído (8.1) |
| `shared_prefs/` | configurações, flags, chaves | não |
| `files/`, `cache/` | arquivos de chave, caches, logs | não |
| raiz externa `Backups/` | backup de conversas criptografado (crypt15) | n/a: mecanismo de backup próprio (7) |

### 1.2 Fatos do engine (found)

| Fato | Evidência |
|------|-----------|
| SQLite é o build embutido `io.requery.android.database.sqlite`, não o do framework | pacote em `java_src` |
| Sem SQLCipher: nenhum `PRAGMA key`, nenhuma string `sqlcipher` em todo o `java_src` | grep; os arquivos de banco estão em texto puro em repouso dentro do sandbox do app |
| WAL habilitado para todos os helpers construídos sobre `AbstractC11350Yn` (`setWriteAheadLoggingEnabled(true)`) | `AbstractC11350Yn`; checkpoint via `PRAGMA wal_checkpoint(FULL)` |
| msgstore abre com `PRAGMA synchronous=NORMAL`, `cache_size` opcional (flag **20777**), `PRAGMA secure_delete=1` | `C06980Hc.onOpen`; falha ao habilitar secure_delete é reportada como `db-integrity/enable-secure-delete/error/not-enabled` |
| `PRAGMA foreign_keys=ON` é definido para sync.db, paa.db, daily_metrics.db, não para msgstore.db | `AbstractC12530bK`, `AbstractC197088a3`, `AbstractC16650iN`; msgstore faz cascata via triggers (2.3) |

---

## 2. Bancos de dados SQLite

### 2.1 Inventário

Nomes de arquivo são literais (`getDatabasePath(...)` / construtores de helper). Contagens de tabela são o número de classes de definição de tabela no módulo DI que alimenta o helper (2.3).

| Arquivo | Helper / módulo (2.26.41.6) | Versão / migração | Classes de tabela | Papel | Tier |
|------|-----------------------------|---------------------|---------------|------|------|
| `msgstore.db` | `C06980Hc` (factory `C0HH`) | `user_version` do SQLite fixo em 1; fingerprint de schema em `props` (2.4) | 306 (factory `C1S0`) | mensagens, chats, JIDs, recibos, chamadas, newsletters, integridade, IA, TEE | found / atribuição de conjunto inferida |
| `wa.db` | `C12650bW` | **95** (`creating contacts database version 95`; mesmo literal em 2.27.2.2) | 88 (implementadores de `C8ZL`) | contatos, listas de bloqueio, perfis de empresa, tokens de contato confiável, sinais de integridade | found |
| `axolotl.db` | `C44861sL`, tabelas `AbstractC11250Yd` | **40** (2.27.2.2: `0x28` nos dois helpers do axolotl) | 15 (dispositivo 49.6: 17, novas `pq_session_upgrade_device_state`, `stanza_sts`) | sessões Signal, prekeys, sender keys, filas de stanza | found |
| `sync.db` | `AbstractC12530bK` (helper `X.1sK`) | migrações `ALTER` incrementais até pelo menos v50; downgrade = reset | 10 | sincronização de app-state, history sync, mensagens entre pares | found, versão desconhecida |
| `status.db` | `C41891nD` | **2** (`StatusDbHelper creating status database version 2`; mesmo literal em 2.27.2.2) | 29 (`AbstractC11620Zo`) | posts e interações de status | found |
| `backup.db` | `C44881sN` | **1** | `backups`, `backup_props` | contabilidade de backup; `backup_props` guarda `wa_db_schema_version` | found |
| `chatsettings.db` | `C11200Xy("chatsettings.db")` | desconhecida | `settings` (inferred) | mudo, fixado, toque, papel de parede, tema por chat | nome found, tabela inferred |
| `stickers.db` | módulo `AbstractC149676Ty` | desconhecida | 18 (o módulo também registra `offloaded_media*`, `backups`, `backup_props`) | pacotes de stickers | found |
| `offloaded-media.db` | `CMN` (componente de backup) | desconhecida | `offloaded_media`, `offloaded_media_staging` (atribuição inferida) | índice de mídia offloaded | found / inferred |
| `payments.db` | helper anônimo `C1S0`, `AbstractC22520tH` | **5** | `contacts`, `methods`, `receipts`, `tmp_transactions` | métodos de pagamento | found |
| `commerce.db` | `C27743C3e` | desconhecida | desconhecida | dados de comércio; tem variante de backup `commerce_backup.db` | nome found |
| `companion_devices.db` | `C48701zE` | **27** (2.27.2.2: constante `0x1b` ainda presente) | `devices` (+ outras) | dispositivos vinculados vistos do dispositivo primário | found |
| `paa.db` | `ManagedAccountDbHelper` (`AbstractC197088a3`) | migrações V1 a V7 | `paa_connection`, `contact_metadata`, `group_metadata` | dados de conta gerenciada (conta aprovada por responsável) | found |
| `daily_metrics.db` | `AbstractC16650iN` | desconhecida | `poll_event_logging`, `poll_daily_participant`, `comments_event_logging`, `pnh_daily_event_logging`, `community_home_action_logging`, `snapl_payload` | contadores de eventos diários | found |
| `qp_payload.db`, `location.db`, `fa_events.db`, `media.db`, `account_switcher.db` | getters de caminho (`C23985AVo`, `C33961Wh`) | desconhecida | desconhecida | quick promotions, localização em tempo real, analytics federado, jobs de mídia (inferred), lista de contas | nome found |
| `sqlite_vec.db` | `MessageEmbeddingsStore` | desconhecida | tabelas vetoriais (unknown) | embeddings de mensagens no dispositivo; presente apenas se habilitado | found |
| `emojidictionary.db`, `hsmpacks.db`, `events.db` | `C8JP`, `C6UR` | desconhecida | desconhecida; `events.db` em um dispositivo 49.6 contém `event`, `event_invitee`, `event_invitee_list`, `event_invite_link_token`, `event_creator_push_name`, `cover_image_url`, `props` (found, novo em relação ao levantamento 2.26.41.6) | dicionário de emoji, pacotes de template, eventos/convites | nome found; literal de `events.db` ainda no smali 2.27.2.2 |
| `wa-backup.db`, `msgstore.db-backup` | `CMN` / `C26042BNa`, `C0KE` | n/a | n/a | cópias de segurança locais de wa.db / msgstore | found |
| `migration_prefetcher.db`, `migration_import_metadata.db`, `migration_export_metadata.db` | `C23985AVo` | desconhecida | desconhecida | estado de transferência de chat / migração de SO; `migration_prefetcher.db` é excluído por `C28152CMi` | nome found |
| `androidx.work.workdb` | WorkManager (`no_backup/`) | Room | padrão | fila de jobs | inferido a partir das classes Room (`room_master_table`) |

(alterado após 2.26.41.6: um pull de dispositivo 2.26.49.6 mostra 332 tabelas de usuário em `msgstore.db`, +24 novas e nenhuma removida em relação ao dump de 306 tabelas, e 31 tabelas existentes ganharam colunas, found; nomes novos incluem `ai_scheduled_task_info` e `call_spam_caller_state`, ambos ainda literais smali em 2.27.2.2. As contagens de tabelas de 2.27.2.2 são `unknown`: nenhuma raiz de dados 2.27.2.2 foi lida. Outras contagens de 49.6: `wa.db` 107, `status.db` 33, `daily_metrics.db` 12, `stickers.db` 13.)

### 2.2 Qual DB guarda as tabelas citadas em outros relatórios

| Tabela | Arquivo DB | Classe de tabela | Evidência | Relatório |
|-------|---------|-------------|----------|--------|
| `wa_trusted_contacts`, `wa_trusted_contacts_send` | `wa.db` | `C23627AHs`, `C23628AHt` (`C8ZL`) | o helper de wa.db as recria; leituras via `C12810bn` do helper de wa.db | [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md) |
| `wa_biz_integrity_signals` | `wa.db` | `C53116Nmn` (`C8ZL`) | found | [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) 5.1 |
| `start_chat_trust_signals` | `wa.db` | `AI0` (`C8ZL`), trigger em `wa_contacts` | found | ban report 5.2 |
| `integrity_chat_info` | `msgstore.db` | `C08970Ox`, trigger `chat_bd_for_integrity_chat_info_trigger` em `chat` | found, atribuição pela FK a `chat` | ban report 5.3 |
| `meta_ai_memory` | **`wa.db`** | `C23621AHm` (`C8ZL`) | found; colunas `memory_id`, `memory_content`, `bot_jid_row_id` | [WA_META_AI.md](WA_META_AI.md) |
| `bot_memory_metadata`, `bot_chat_info`, `ai_thread_info` | `msgstore.db` | `C08640Nq`, `C08610Nn`, `C0MO` | no conjunto das 306 classes | Meta AI report |

`meta_ai_memory` está em `wa.db`, não em `msgstore.db`: sua classe implementa `C8ZL`, que só o helper de wa.db percorre (`C12650bW.onCreate` com `new C08050Lj("wa.db")`). `bot_jid_row_id` referencia uma linha `jid` do msgstore, então a coluna é uma referência leve entre bancos (inferred; não é possível foreign key entre arquivos).

### 2.3 Framework de tabelas (como os schemas são definidos)

Tabelas não são escritas como strings SQL. Cada tabela é uma classe que implementa `InterfaceC08060Lk` (wa.db: a sub-interface `C8ZL`) com três hooks (found):

| Hook | Propósito |
|------|-----------|
| `ASa(ctx, builder)` | declara colunas: builder `C08080Lm`, `.A02` = nome, `.A00` = tipo `EnumC08100Lo` (`INTEGER`, `TEXT`, `REAL`, `BLOB`, `LONG`, ...), flags para chave primária / not null / default |
| `ASX(ctx, builder)` | declara índices (`CRN`, `CRJ` = índice condicional) |
| `ASc(builder)` | declara triggers (`CRg`, `CRf`) |

- 422 classes implementam `InterfaceC08060Lk`, das quais 88 também implementam `C8ZL`. São fornecidas em conjuntos DI; cada helper percorre seu conjunto (`C06980Hc.A03`, `C12650bW.onCreate`, `C44881sN`, `C41891nD`).
- Exclusões em cascata são triggers, não foreign keys: `AbstractC08210Lz.A01` constrói `CREATE TRIGGER <parent>_bd_for_<child>_trigger BEFORE DELETE ON <parent> BEGIN DELETE FROM <child> WHERE ...; END` (found; exemplo: `message_add_on_reaction` é excluída quando linhas de `message_add_on` são removidas).
- As listas de colunas abaixo são extraídas de `ASa` na ordem declarada. O decompilador omite algumas colunas construídas pelo helper (primeira coluna de algumas tabelas, valores default); essas são marcadas "(+ jid)" onde uma query ou trigger prova a coluna. Tipos são dados apenas onde o código os declara.
- A atribuição de banco das 306 classes de msgstore é pela factory DI `C1S0` (306 chamadas `new`, inclui `message`, `chat`, `jid`) e pelas triggers de FK para `chat` / `message` / `jid` (inferred). Existem tabelas com o mesmo nome em dois módulos (`status`, `status_attribution`, `mms_thumbnail_metadata`, `quick_promotion_payload`: msgstore e status.db ou wa.db têm cada um sua própria classe).

### 2.4 Versionamento e migrações

| DB | Estratégia (found) |
|----|------------------|
| `msgstore.db` | `onUpgrade` = `onCreate`; `setVersion(1)` sempre. A versão real é um hash guardado na tabela `props`: `msgtore_db_schema_version` e `msgtore_db_schema_indexes_version` = `Arrays.hashCode` sobre uma tag literal `Consumer-<hex>` e `MessageSchemaConfig=1;isGlobalChatDbMigrated=<bool>[;includeNewsletterInteractionTable=true]` (`C06980Hc.A04`). Declarativo: tabelas e índices são `CREATE ... IF NOT EXISTS` a partir do conjunto de classes. Outras chaves de `props`: `MessagesDBHelper_RestoredIndexesPending`, `MessagesDBHelper_CreateAsyncIndexesV2`, `..FailedAttempts` |
| `wa.db` | `onUpgrade` é um switch da versão antiga 3 até 94 que em geral descarta tabelas recriadas depois; versão antiga desconhecida cai para `onCreate`; downgrade = `onCreate`. `wa_db_schema_version` é escrita com uma tag `ConsumerBeta-<hex>`. A pref `force_wadb_check` (startup_prefs) força uma reverificação. wa.db é dado reconstruível (contatos, tokens, caches) |
| `axolotl.db` | versionada (40); variantes de DDL antigas visíveis em `C44861sL` (ex.: `identities` ganhou `recipient_type`, `next_kyber_prekey_id`, `account_encryption_attestation_type`; `sessions` ganhou `recipient_account_id`, `recipient_account_type`, `session_type`, `session_scope`; `sender_keys` ganhou `bucket_id`) |
| `sync.db` | `ALTER TABLE ... ADD` incremental (ex.: `collection_versions.dirty_version`, `history_sync_companion.inline_payload`, `msg_history_sync.size_limit_bytes`); downgrade ou versão desconhecida chama `sync-db-helper/reset`, que recria as tabelas, então o app state é resincronizado (inferred) |
| `status.db` | v2; linha `schema_version` em `key_value_store` |
| `paa.db` | `runMigrationV1`..`V7` (adiciona colunas como `age_experience`, `snooze_status`, `common_groups_count`) |
| backups (`BD0`) | os metadados crypt15 ainda carregam flags "migration finished" por tabela (`message_main`, `receipt_user`, `jid_store`, ...), o histórico das antigas migrações do msgstore (7.2) |

---

## 3. msgstore.db: tabelas e colunas-chave

### 3.1 Famílias de tabela (found, 306 classes)

| Família | Tabelas (exemplos) |
|--------|-------------------|
| Identidade | `jid`, `jid_map`, `lid_chat_state`, `lid_display_name`, `jid_user_metadata`, `integrator_display_name` |
| Chat | `chat`, `chat_ephemeral`, `chat_encryption_classification`, `community_chat`, `broadcast_chat_details`, `thread_messages`, `thread_id`, `draft_message_reminder` |
| Núcleo de mensagens | `message`, `message_text`, `message_media`, `message_quoted*` (14), `message_edit_info`, `message_revoked`, `message_forwarded`, `message_mentions`, `message_link`, `message_future`, `message_orphan`, `message_send_count`, `message_view_once_media`, `message_ephemeral*` |
| Mensagens de sistema | `message_system` + cerca de 35 tabelas de detalhe `message_system_*` (grupo, mudança de número, mudança de lid, mudança de username, mudança de dispositivo, privacidade, ...) |
| Add-ons | `message_add_on` e `message_add_on_reaction`, `_poll_vote`, `_poll_vote_selected_option`, `_keep_in_chat`, `_pin_in_chat`, `_question_response`, `_event_response`, `_receipt_device`, `_receipt_coex`, `_status_*` |
| Recibos | `receipt_user`, `receipt_device`, `receipt_coex`, `receipt_orphaned`, `played_self_receipt`, `optimised_delivery_info` |
| Grupos | `group_participant_user`, `group_past_participant_user`, `group_participant_device`, `parent_group_participants`, `group_history_*`, `group_root_key_mapping`, `group_notification_version` |
| Dispositivos | `user_device`, `user_device_info`, `primary_device_version`, `agent_devices` |
| Mídia | `media_hash_thumbnail`, `media_content`, `mms_metadata`, `mms_thumbnail_metadata`, `extended_media_data`, `message_media_map`, `message_streaming_sidecar`, `media_refs`, `message_thumbnail`, `audio_data`, `voice_data` |
| Chamadas | `call_log`, `call_log_participant_v2`, `joinable_call_log`, `missed_call_logs`, `bcall_session`, `call_link`, `scheduled_calls` |
| Newsletters | `newsletter`, `newsletter_message`, `newsletter_message_reaction`, `newsletter_admin_profile`, `newsletter_subscribers`, `newsletter_pinned_message`, `newsletter_interaction` |
| Enquetes / eventos / labels | `message_poll`, `message_poll_option`, `poll_vote_*`, `event*`, `labels`, `labeled_jid`, `favorite`, `quick_replies*` |
| Pagamentos / comércio | `pay_transaction`, `payment_*`, `message_payment*`, `message_order`, `message_product`, `cart_item` |
| Integridade / denúncias | `integrity_analysis_result`, `integrity_chat_info`, `integrity_input_feature`, `integrity_deleted_chat_*`, `message_quarantine`, `message_structure_analysis_result`, `reporting_info(_content)`, `scam_alert_events` |
| IA / TEE | `ai_thread_info`, `ai_rich_response_message_*`, `bot_*`, `agent_*`, `auth_agent_chat_metadata`, `tee_chat_request_table`, `tee_message_info_table`, `private_ai_*`, `embeddings_deletion_log` |

### 3.2 Identidade: jid, mapeamento de LID

| Tabela | Colunas (ordem declarada) | Notas |
|-------|--------------------------|-------|
| `jid` | `_id` (PK AUTOINCREMENT), `user`, `server`, `agent`, `device`, `type`, `raw_string` | índice único `jid_key_new_index` em (`user`,`server`,`agent`,`device`,`type`), único `jid_raw_string_index` em `raw_string`. `JidStore` (`C0W4`) escreve `jid.getType()` / `getRawString()`. Toda outra tabela referencia um JID por `*_jid_row_id` = `jid._id` |
| `jid_map` | `lid_row_id`, `jid_row_id`, `sort_id` | linha LID para linha de JID de número de telefone (superfície de migração LID; trigger em `lid_row_id`) |
| `lid_chat_state` | `jid_row_id`, `is_pn_shared`, `pn_requested_ts`, `pnh_duplicate_lid_thread` (+ colunas só-default) | estado de compartilhamento de número de telefone por chat LID |
| `lid_display_name` | `lid_row_id`, `display_name`, `username` | o username exibido para um contato LID, ver [WA_USERNAME.md](WA_USERNAME.md) |

### 3.3 chat

`chat` (`C0OM`), 57 colunas declaradas. Índice único `chat_account_jid_row_id_unique_index` em `account_jid_row_id`.

| Grupo | Colunas |
|-------|---------|
| Chave | `_id`, `jid_row_id`, `account_jid_row_id` (conta proprietária; novo com multi-conta / LID), `chat_origin` |
| Exibição | `subject`, `created_timestamp`, `hidden`, `archived`, `sort_timestamp`, `group_type`, `group_member_count`, `is_contact`, `chat_lock` |
| Ponteiros para `message` | `display_message_row_id`, `last_message_row_id`, `last_read_message_row_id`, `last_read_receipt_sent_message_row_id`, `last_important_message_row_id`, `change_number_notified_message_row_id`, mais variantes `*_sort_id` e `last_message_reaction_row_id`, `last_seen_message_reaction_row_id` |
| Contadores de não lidas | `unseen_message_count`, `unseen_important_message_count`, `unseen_missed_calls_count`, `unseen_row_count`, `unseen_message_reaction_count`, `unseen_comment_message_count`, `unseen_earliest_message_received_time` |
| Efêmero | `ephemeral_expiration`, `ephemeral_setting_timestamp`, `ephemeral_displayed_exemptions`, `ephemeral_disappearing_messages_initiator`, `ephemeral_after_read_duration` |
| Cripto / política | `plaintext_disabled`, `chat_encryption_state`, `limited_sharing`, `limited_sharing_setting_timestamp`, `growth_lock_level`, `growth_lock_expiration_ts`, `spam_detection`, `business_chat_state`, `participation_status`, `history_sync_progress`, `chat_props` |

### 3.4 message e satélites

`message` (`C09540Re`), 24 colunas; índice único `message_key_index` em (`chat_row_id`,`from_me`,`key_id`,`sender_jid_row_id`).

| Coluna | Uso |
|--------|-----|
| `_id` | id da linha, referenciado como `message_row_id` em todo lugar |
| `chat_row_id`, `sender_jid_row_id` | chat, remetente (`jid._id`) |
| `from_me`, `key_id` | parte da chave da mensagem (id da stanza) |
| `status`, `broadcast`, `recipient_count`, `participant_hash` | estado de entrega e resumo de fan-out do grupo |
| `origination_flags`, `origin`, `view_mode`, `sort_id` | origem e ordenação |
| `timestamp`, `received_timestamp`, `receipt_server_timestamp`, `server_sts` | horários |
| `message_type`, `text_data`, `translated_text` | tipo e corpo de texto puro (o texto vive na própria linha) |
| `starred`, `view_replies_thread_id` | flags |
| `lookup_tables`, `message_add_on_flags` | bitmasks que indicam quais tabelas satélite têm linhas (inferido a partir dos nomes e uso) |

| Satélite | Colunas-chave |
|-----------|-------------|
| `message_text` | `message_row_id`, `description`, `page_title`, `url`, `font_style`, `text_color`, `background_color`, `preview_type`, `invite_link_group_type`, `counter_abuse_token`, `link_end_index` |
| `message_quoted` | `message_row_id`, `chat_row_id`, `parent_message_chat_row_id`, `from_me`, `sender_jid_row_id`, `key_id`, `timestamp`, `message_type`, `text_data`, `quoted_source`, `quoted_type` |
| `message_edit_info` | `message_row_id`, `original_key_id`, `edited_timestamp`, `sender_timestamp` |
| `message_revoked` | `message_row_id`, `revoked_key_id`, `admin_jid_row_id`, `revoke_timestamp` |
| `message_ephemeral` | `message_row_id`, `duration`, `expire_timestamp`, `keep_in_chat`, `ephemeral_trigger`, `ephemeral_initiated_by_me`, `after_read_duration` |
| `message_secret` | `message_row_id` (+ a coluna secreta, omitida pelo decompilador): segredo por mensagem para criptografia de add-on (inferred) |
| `message_future` | `message_row_id`, `version`, `data`, `future_message_type`, `future_proof_stanza`, `edit_version`, `message_stanza_data` (mensagem não suportada guardada para depois) |
| `message_orphan` | `chat_row_id`, `from_me`, `key_id`, `sender_jid_row_id`, `parent_*`, `orphan_message_data`, `orphan_message_type`, `orphan_message_reason` (filha que chegou antes da mãe) |
| `message_quarantine` | `message_row_id`, `chat_row_id`, `timestamp`, `original_protobuf`, `serialized_stanza`, `protobuf_type` |
| `reporting_info` | `message_row_id`, `reporting_tag`, `stanza_id`, `send_timestamp`, `receive_timestamp`, `stanza_id_text`, `receive_flow`, `is_message_add_on` (ver [WA_REPORTING.md](WA_REPORTING.md)) |
| `message_send_count` | `message_row_id`, `send_count` |

### 3.5 Recibos, reações, add-ons

| Tabela | Colunas | Notas |
|-------|---------|-------|
| `receipt_user` | `_id`, `message_row_id`, `receipt_user_jid_row_id`, `receipt_timestamp`, `read_timestamp`, `played_timestamp` | por destinatário (1:1 e grupo) |
| `receipt_device` | `_id`, `message_row_id`, `receipt_device_jid_row_id`, `receipt_device_timestamp`, `primary_device_version` | por dispositivo do destinatário |
| `receipt_orphaned` | `_id`, `chat_row_id`, `from_me`, `key_id`, `receipt_device_jid_row_id`, `receipt_recipient_jid_row_id`, `status`, `timestamp` | recibo antes de sua mensagem |
| `message_add_on` | `_id`, `chat_row_id`, `from_me`, `key_id`, `sender_jid_row_id`, `parent_message_row_id`, `timestamp`, `status`, `message_add_on_type`, `received_timestamp`, `expiry_duration_in_secs`, `server_timestamp`, `expiry_timestamp`, `expiry_type` | uma linha por reação / voto / pin / keep; a chave única é (`chat_row_id`,`key_id`,`from_me`) na query de busca |
| `message_add_on_reaction` | `message_add_on_row_id` (PK), `reaction`, `sender_timestamp` | índice parcial `message_add_on_reaction_empty_reaction_index` em `reaction = ''` (string vazia = reação removida, inferred) |
| `message_poll` | `message_row_id`, `enc_key`, `selectable_options_count`, `invalid_state`, `poll_logging_id`, `poll_type`, `correct_option_id`, `content_type`, `hide_participant_names`, `end_time`, `allow_add_option` | |

`C09010Pb.A00` é o conjunto de colunas de add-on; `AbstractC41651mo.A01` seleciona o conjunto de colunas pelo id do tipo de add-on: 56 = reação (`C0PV`), 67 = voto de enquete (`C0PT`), outros 68, 74, 79, 86, 93, 121, 122, 125 (found: o switch; o significado deles não foi rastreado).

### 3.6 Grupos e participantes

| Tabela | Colunas |
|-------|---------|
| `group_participant_user` | `_id`, `group_jid_row_id`, `user_jid_row_id`, `rank`, `pending`, `add_timestamp`, `label`, `join_method`, `group_history_send_state` |
| `group_past_participant_user` | `_id`, `group_jid_row_id`, `user_jid_row_id`, `is_leave`, `timestamp` |
| `group_participant_device` | `_id`, `group_participant_row_id`, `device_jid_row_id`, `sent_sender_key`, `sent_add_on_sender_key`, `sent_sender_key_bucket` (estado de distribuição de sender-key por dispositivo) |
| `group_root_key_mapping` | `_id`, `group_jid_row_id`, `key_id`, `is_current` |
| `feature_key_store` | `_id`, `key_id`, `key_jid`, `key`, `key_type`, `creation_timestamp`, `expiry_timestamp` |

Configurações de nível de grupo (apenas admin, anúncio, efêmero, aprovação de entrada, toggles de histórico) estão em **wa.db** `wa_group_admin_settings`, não aqui (4.3). Histórico de grupo: [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md).

### 3.7 Dispositivos

| Tabela | Colunas |
|-------|---------|
| `user_device` | `_id`, `user_jid_row_id`, `device_jid_row_id`, `key_index` |
| `user_device_info` | `user_jid_row_id`, `raw_id`, `timestamp`, `expected_timestamp`, `expected_ts_last_device_job_ts`, `expected_timestamp_update_ts`, `account_encryption_type` (estado ADV por usuário) |

### 3.8 Mídia, thumbnails, sidecar

| Tabela | Colunas | Nota |
|-------|---------|------|
| `message_media` | `message_row_id`, `chat_row_id`, `file_path`, `file_size`, `file_length`, `mime_type`, `media_name`, `media_key`, `media_key_timestamp`, `e2ee_media_key`, `file_hash`, `enc_file_hash`, `partial_media_hash`, `partial_media_enc_hash`, `original_file_hash`, `direct_path`, `message_url`, `metadata_url`, `media_duration`, `width`, `height`, `transferred`, `transcoded`, `is_offloaded`, `media_job_uuid`, `media_upload_handle`, `has_streaming_sidecar`, `media_caption`, `media_source_type`, `suspicious_content` | 55 colunas declaradas; `file_path` é armazenado relativo à raiz de mídia (`C0KE.A0A` remove o prefixo da raiz, found). Campos de upload / download: [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md) |
| `message_thumbnail` | `message_row_id`, `thumbnail` | bytes do thumbnail dentro do DB |
| `message_streaming_sidecar` | `message_row_id`, `sidecar`, `chunk_lengths`, `timestamp` | sidecar de streaming (dados de MAC por chunk para reprodução progressiva) no DB, não como arquivo |
| `media_hash_thumbnail` | `media_hash`, `thumbnail` | thumbnail indexado por hash de conteúdo |
| `media_refs` | `_id`, `path`, `ref_count` | contagem de referência por caminho de arquivo |
| `mms_thumbnail_metadata` | `message_row_id`, `direct_path`, `media_key`, `media_key_timestamp`, `enc_thumb_hash`, `thumb_hash`, `thumb_width`, `thumb_height`, `transferred`, `micro_thumbnail`, `insert_timestamp`, `handle` | |
| `extended_media_data` | `row_id`, `type`, `external_url`, `direct_path`, `preview_path`, `file_path`, `file_hash`, `media_key`, `enc_file_hash`, `mime_type`, `display_type` | |
| `offloaded_media` (offloaded-media.db) | `file_path`, `content_hash`, `file_size`, `media_source`, `media_state`, `is_offloadable`, `latest_reference_timestamp`, `refetch_timestamp`, `file_key` | |

### 3.9 Chamadas

| Tabela | Colunas |
|-------|---------|
| `call_log` | `_id`, `jid_row_id`, `from_me`, `call_id`, `transaction_id`, `timestamp`, `video_call`, `duration`, `call_result`, `is_dnd_mode_on`, `bytes_transferred`, `group_jid_row_id`, `is_joinable_group_call`, `call_creator_device_jid_row_id`, `call_random_id`, `call_link_row_id`, `call_type`, `offer_silence_reason`, `scheduled_id`, `telecom_uuid`, `terminated_by_device_switch` |
| `call_log_participant_v2` | `_id`, `call_log_row_id`, `jid_row_id`, `call_result` |

Sinalização de chamadas: [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md). As tabelas de newsletter (`newsletter`, `newsletter_message`, 45 e 17 colunas) estão listadas apenas em 3.1.

### 3.10 Views e tabelas de integridade / IA

Views criadas em `C06980Hc.A0C` (found): `available_message_view`, `deleted_messages_view`, `deleted_messages_ids_view`, `chat_view` (duas variantes, escolhidas por `isGlobalChatDbMigrated`).

| Tabela | Colunas |
|-------|---------|
| `integrity_chat_info` | `chat_row_id` (PK), `is_reach_out`, `is_eligible_for_link_friction_banner` |
| `integrity_analysis_result` | `chat_row_id`, `last_message_row_id`, `result`, `timestamp`, `animation_played`, `trusted_timestamp`, `view_timestamp`, `holdout_group`, `experiment_group`, `chatting_untrusted_timestamp`, `replied_timestamp`, `block_logged_timestamp`, `trust_logged_timestamp`, `report_logged_timestamp` |
| `integrity_input_feature` | `chat_row_id`, `sender_reputation`, `country_mismatch`, `fetched_timestamp` |
| `tee_chat_request_table` | `message_row_id`, `chat_request_type`, `anchor_message_row_id`, `node_token`, `extra_data` |
| `tee_message_info_table` | `message_row_id`, `message_interaction_type`, `message_outgoing_status`, `message_source`, `message_replay_metadata` |
| `ai_thread_info` | `thread_id_row_id`, `title`, `creation_ts`, `variant`, `last_thread_messages_row_id`, `last_message_timestamp`, `title_source`, `unseen_message_count`, `origin_chat_row_id`, `selected_mode`, `selected_modes` |
| `bot_chat_info` | `chat_row_id`, `welcome_request_message_sent`, `bot_metrics_thread_origin` |
| `bot_memory_metadata` | `_id`, `message_row_id`, `memory_annotated_user_message_key_id`, `memory`, `memory_id`, `added`, `bot_jid_row_id` |

---

## 4. wa.db: contatos, listas de bloqueio, dados de confiança

### 4.1 Famílias (found, 88 classes)

| Família | Tabelas |
|--------|--------|
| Contatos | `wa_contacts`, `wa_contact_details`, `wa_contacts_created_within_wa`, `wa_contacts_pending_operations`, `wa_contact_refresh_pending`, `wa_contact_refresh_patch_log`, `wa_contact_storage_usage`, `wa_address_book`, `wa_org_contacts`, `wa_orgs`, `system_contacts_version_table` |
| Listas de bloqueio / permissão | `wa_block_list`, `wa_block_list_interop`, `wa_last_seen_block_list`, `wa_profile_photo_block_list`, `wa_about_block_list`, `wa_pix_block_list`, `wa_cover_photo_block_list`, `wa_status_view_allow_list`, `wa_status_view_black_list`, `wa_group_add_allow_list`, `wa_group_add_black_list`, `wa_stickers_allow_list`, `wa_profile_links_deny_list` |
| Empresas | `wa_biz_profiles` + 12 tabelas de detalhe `wa_biz_profiles_*` / `wa_biz_*`, `wa_vnames`, `wa_vnames_localized` |
| Grupos | `wa_group_admin_settings`, `wa_group_descriptions`, `group_membership_approval_requests`, `non_admin_group_membership_approval_requests`, `group_membership_count`, `group_membership_form_questions`, `group_relationship`, `subgroup_info`, `community_settings`, `member_suggested_groups_v2`, `group_suspension_appeal`, `group_non_wa_invites` |
| Confiança / integridade | `wa_trusted_contacts`, `wa_trusted_contacts_send`, `wa_biz_integrity_signals`, `wa_biz_integrity_chat_settings`, `start_chat_trust_signals`, `wa_contact_server_signals` |
| Configuração | `wa_props`, `wa_newsletter_props`, `wa_coex_properties`, `wa_ml_models`, `wa_last_entry_point`, `wa_logging_entry_point` |
| IA / bots | `meta_ai_memory`, `wa_bot_profiles`, `wa_bot_commands`, `wa_subscriptions` |
| Outras | `status_ranking(_global)`, `wa_chat_ranking_scores`, `wa_storage_monitoring_data/_jobs`, `inbound_/outbound_connection_requests`, `dismissed_*`, `quick_promotion_payload` |

### 4.2 wa_contacts

36 colunas (`Nn5`), indexadas por `jid` (TEXT, string JID crua; um JID de telefone ou um JID `@lid`, não um id de linha `jid`):

`jid`, `is_whatsapp_user`, `status`, `status_timestamp`, `number`, `raw_contact_id`, `display_name`, `phone_type`, `phone_label`, `photo_ts`, `thumb_ts`, `photo_id_timestamp`, `given_name`, `family_name`, `wa_name`, `sort_name`, `nickname`, `company`, `title`, `status_autodownload_disabled`, `keep_timestamp`, `is_spam_reported`, `is_sidelist_synced`, `is_business_synced`, `disappearing_mode_duration`, `disappearing_mode_timestamp`, `disappearing_mode_support_disabled`, `history_sync_initial_phash`, `is_starred`, `is_wa_created_contact`, `sync_policy`, `status_emoji`, `is_contact_synced`, `is_reachable`, `external_user_state`, `fts_dirty_version`.

`wa_name` é o nome de exibição que o contato definiu; `display_name` / `given_name` vêm da agenda de contatos. Várias tabelas satélite usam triggers `BEFORE DELETE ON wa_contacts` (ex.: `start_chat_trust_signals_contact_delete`, `contact_bd_for_business_integrity_signals`).

### 4.3 Outras tabelas de wa.db

| Tabela | Colunas |
|-------|---------|
| `wa_trusted_contacts` | (+ `jid`), `incoming_tc_token` BLOB, `incoming_tc_token_timestamp` LONG. Ver [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md) |
| `wa_trusted_contacts_send` | (+ `jid`), `sent_tc_token_timestamp` LONG, `real_issue_timestamp` LONG |
| `wa_biz_integrity_signals` | 17 colunas: `_id`, `jid`, `dhash`, `fb_linked_page_number_of_likes`, `ig_linked_page_number_of_followers`, `is_suspicious`, `join_date_ms`, `is_banned`, `phone_country_code`, `trust_tier`, `is_meta_verified`, `mv_friction_eligibility`, `integrity_tags`, `chat_row_id`, `last_sync_ts`, `hide_safety_tools_for_business`, `fmx_business_holdout_group`. Semântica completa no ban report 5.1 |
| `start_chat_trust_signals` | (+ `jid`), `is_sender_suspicious`, `is_sender_new_account`, `created_ts` REAL |
| `meta_ai_memory` | `memory_id` TEXT, `memory_content` TEXT, `bot_jid_row_id` INTEGER; índice `meta_ai_memory_memory_content_index` em `memory_content` |
| `wa_contact_server_signals` | `chat_jid`, `signal_type`, `value`, `update_ts` |
| `wa_group_admin_settings` | `jid`, `restrict_mode`, `announcement_group`, `no_frequently_forwarded`, `ephemeral_duration`, `creator_jid`, `is_suspended`, `group_state`, `require_membership_approval`, `member_add_mode`, `addressing_mode`, `history_enabled`, `group_history_toggle_mode`, `share_group_history_setting_mode`, `earliest_group_history_message_timestamp_ms`, `allow_member_labels`, ... (31 colunas) |
| `wa_storage_monitoring_data` | `db_name`, `table_name`, `table_size_bytes`, `index_size_bytes`, `table_unused_bytes`, `index_unused_bytes` (o cliente mede os tamanhos das próprias tabelas; ver 10.3) |

---

## 5. axolotl.db (estado do Signal)

DDL atual (variantes mais recentes em `C44861sL`, tabelas registradas por `AbstractC11250Yd`; found). O material de chave é armazenado como colunas BLOB `record`; nenhum byte de chave é documentado aqui.

| Tabela | Colunas | Papel |
|-------|---------|------|
| `identities` | `_id`, `recipient_id`, `recipient_type`, `device_id`, `registration_id`, `public_key`, `private_key`, `next_prekey_id`, `next_kyber_prekey_id`, `timestamp`, `account_encryption_attestation_type`, `mark_as_verified`, `mark_as_verified_action_seq`, ... | linha de identidade própria e identidades remotas (`recipient_type` separa contas de telefone e de LID) |
| `sessions` | `_id`, `device_id`, `record`, `timestamp`, `recipient_account_id`, `recipient_account_type`, `session_type`, `session_scope` | sessões Double Ratchet |
| `prekeys` | `_id`, `prekey_id` UNIQUE, `sent_to_server`, `record`, `direct_distribution`, `upload_timestamp`, `key_type` | prekeys de uso único |
| `signed_prekeys` | `_id`, `prekey_id` UNIQUE, `timestamp`, `record`, `key_type` | |
| `kyber_prekeys` | `_id`, `prekey_id` UNIQUE, `sent_to_server`, `record`, `direct_distribution`, `upload_timestamp`, `last_resort_key` | prekeys pós-quânticas |
| `prekey_uploads` | `_id`, `upload_timestamp`, `key_type` | |
| `sender_keys` | `_id`, `group_id`, `device_id`, `record`, `timestamp`, `sender_account_id`, `sender_account_type`, `bucket_id` | sender keys de grupo |
| `message_base_key` | `_id`, `msg_key_remote_jid`, `msg_key_from_me`, `msg_key_id`, `recipient_id`, `recipient_type`, `device_id`, `last_alice_base_key`, `timestamp` | |
| `chat_stanza_queue`, `e2ee_stanza_queue`, `unordered_stanza_queue`, `preacks`, `stanza_sts` | `stanza_id`, `stanza_key` UNIQUE, `stanza_class`, `chat_jid`, `sender_jid`, `stanza_payload`, ... | persistência de stanzas recebidas antes da descriptografia |
| `fast_ratchet_sender_keys`, `pq_session_upgrade_device_state` (2.27.2.2: ambos os nomes presentes como literais smali; presentes em um `axolotl.db` de dispositivo 49.6) | colunas não lidas | estado pós-quântico / fast-ratchet (nomes found; função inferred a partir dos nomes) |

A camada Java do store do Signal é um código no estilo `signal_protocol_store` sobre essas tabelas. As prefs de criptografia em nível de conta vivem em `keystore.xml` e `wacrypto.xml` (8.3), não aqui. Ver 5.1 para o algoritmo de decrypt de `keystore.xml` e uma migração testada das linhas desta tabela para um auth state no estilo Baileys.

#### 5.1 Decrypt do noiseKey em keystore.xml e migração axolotl.db -> Baileys `creds` (tested; restrito ao WhatsApp 2.26.36.1, testado em dispositivo em 2026-09-16)

Fecha a lacuna entre os nomes de chave do `keystore.xml` apenas found em 8.3 e o schema apenas found desta seção: o algoritmo de decrypt completo mais uma migração ao vivo, campo a campo, para um auth state no estilo Baileys, testada de ponta a ponta na raiz de dados de uma conta real registrada (arquivos estáticos descriptografados/reproduzidos localmente, não interceptação de tráfego).

**Duas variantes de armazenamento de `client_static_keypair_*`** (found):

| Chave de pref (`keystore.xml`) | Classe de suporte | Proteção | Decriptável offline |
|---|---|---|---|
| `client_static_keypair_enc` (array tipo `0`) | `C40291k6` | AES/GCM, chave do AndroidKeyStore (`aes_auth_key`, vinculada a TEE) | não, precisa de extração no dispositivo |
| `client_static_keypair_pwd_enc` (array tipo `2`) | `C18270m9` (DI id 6159), analisado via `C18240m6` -> `C18260m8` | baseado em senha (PBKDF2 + AES-OFB) | sim |

`can_user_android_key_store=false` seleciona a variante tipo `2` (senha); esta é a variante que 8.3 já nomeia pela chave, mas não pelo algoritmo.

**Formato do array tipo 2** `[2, ciphertext, iv, salt, suffix]` (campos de `C18260m8`, found):

| Índice | Campo (`C18260m8`) | Conteúdo | Tamanho |
|---|---|---|---|
| **0** | `A00` | versão = 2 | - |
| **1** | `A02` | ciphertext | 64 B |
| **2** | `A03` | IV (OFB) | 16 B |
| **3** | `A04` | salt do PBKDF2 | 4 B |
| **4** | `A01` | sufixo de senha, mantido como a string base64 crua | 22 caracteres |

**Algoritmo de decrypt** (`C18270m9.A02`, tested):

```
password_bytes = UTF8( C0UI.A0X + suffix )
key             = PBKDF2-HMAC-SHA1(password_bytes, salt, iterations=16, dkLen=16)
plaintext       = AES-128-OFB-NoPadding(key, iv).decrypt(ciphertext)   # 64 bytes
noiseKey        = { private: plaintext[0:32], public: plaintext[32:64] }   // split per libsignal C40301k7.A01
```

`C0UI.A0X` é uma constante embutida no app, recuperada por XOR-18 sobre a `const-string` smali crua em `X/0UI.smali` (`C0UI.A00`). É **específica da versão**: extraia-a de novo do APK que corresponde à versão da raiz de dados em questão, nunca reutilize um valor de outro build.

**Verificação (tested, WhatsApp 2.26.36.1, 2026-09-16)**: decriptar a entrada real `keystore.xml` de uma conta com o algoritmo acima produziu um par de 32+32 bytes que passa `X25519(private) == public` (autoconsistência) e a verificação de clamp de Curve25519 (`private[0] & 7 == 0`) — confirmando tanto o algoritmo quanto o layout de bytes, não apenas os nomes de chave que 8.3 já lista.

**Mapeamento de campos para `creds` do Baileys** (tested/found conforme marcado; para esta versão isso substitui a marca genérica "inferred" das linhas sobrepostas da tabela de 12):

| `creds.*` do Baileys | Fonte Android | Tier |
|---|---|---|
| `noiseKey` | `keystore.xml` `client_static_keypair_pwd_enc`, decriptado como acima | tested |
| `signedIdentityKey` | `axolotl.db` `identities WHERE recipient_id=-1`: `public_key` (33 B, remove o `05` inicial), `private_key` (32 B) | found |
| `registrationId` | mesma linha, `registration_id` | found |
| `signedPreKey` | `axolotl.db` `signed_prekeys.record` (protobuf `SignedPreKeyRecordStructure` do libsignal, abaixo) | found |
| `me.id` / `me.lid` | `files/me` + `com.whatsapp_preferences_light.xml` (`cc`, número, `self_lid`) | found |
| `routingInfo` | pref `routing_info` (base64) | found |
| server-static (default do handshake) | pref `server_static_public` | found |
| `registered` | - | definido manualmente como true, sem fonte Android |
| `account`, `advSecretKey` | - | não necessários para login primário, ver abaixo |

`files/key` (158 B, serializado em Java, magic `aced0005`) é a chave de backup do msgstore, sem relação com login — não faz parte deste mapeamento.

**`signed_prekeys.record`** (protobuf `SignedPreKeyRecordStructure` do libsignal, ~148 B, found):

| Campo | Número | Tipo | Corresponde a |
|---|---|---|---|
| id | **1** | uint32 | `keyId` do Baileys |
| publicKey | **2** | bytes(33) | `keyPair.public` (remove o prefixo `05`) |
| privateKey | **3** | bytes(32) | `keyPair.private` |
| signature | **4** | bytes(64) | `signature` (sobre a chave pública prefixada de 33 bytes) |
| timestamp | **5** | fixed64 LE | - |

**O login primário não precisa de `account` nem de `advSecretKey`** (found, a partir do próprio `generateMobileNode` do Baileys em `validate-connection.js`, não código Android): o `ClientPayload` mobile envia apenas `userAgent`, metadados de conexão, `device:0`, `pushName` e `username = cc‖nationalNumber`. A verificação de `account`/`advSecretKey` (`configureSuccessfulPairing`) pertence à vinculação de dispositivo companheiro, um caminho de código separado. A autenticação é o handshake Noise com `noiseKey` mais o número de telefone, ambos derivados apenas da raiz de dados.

**Migração do estado do Signal, `axolotl.db` -> key-store do Baileys** (tested):

| `axolotl.db` | Store do Baileys | Formato | Resultado |
|---|---|---|---|
| `sessions` | `session`, id = `<user>[_<domainType>].<device>` | serialização idêntica byte a byte a `SessionRecord`, carrega com `haveOpenSession()=true` | tested: 13 sessões migradas, todas carregaram abertas |
| `prekeys` (`key_type=0`) | `pre-key`, id = `keyId` | protobuf para `{private(32), public(32, remove 05)}` | tested: 2405 prekeys migradas |
| `sender_keys` | `sender-key` | o Baileys guarda `JSON(SenderKeyRecord.serialize())`; `axolotl.db` guarda a linha crua, precisa de conversão | não migrado neste teste; grupos se recuperam via SKDM em vez disso |
| `identities` (linhas de pares) | - | `isTrustedIdentity()` do Baileys é sempre true (TOFU) | não necessário |

Mapeamento de endereço: `recipient_account_type` 0 = PN (`@s.whatsapp.net`, domainType 0), 1 = LID (`@lid`, domainType 1); id de signal-address do Baileys = `<user>[_<domainType>].<device>`.

**Ressalva operacional**: fazer login como Baileys *primário* usando chaves extraídas desta forma reutiliza a chave de auth do próprio dispositivo Android fora do app que o registrou — exatamente o padrão que o sistema anti-abuso do WhatsApp foi construído para detectar. Espere um ban ou logout forçado do número; testado apenas contra a própria conta do autor.

---

## 6. sync.db, companion_devices.db e os bancos menores

| DB | Tabelas e colunas-chave |
|----|------------------------|
| `sync.db` | `syncd_mutations` (`mutation_index` UNIQUE, `mutation_value` BLOB, `mutation_version`, `collection_name`, `are_dependencies_missing`, `mutation_mac`, `device_id`, `epoch`, `chat_jid`, `mutation_name`), `pending_mutations` (iguais mais `operation`, `is_ready_to_sync`), `collection_versions` (`collection_name` PK, `version`, `lt_hash` BLOB, `dirty_version`), `crypto_info` (`device_id`, `epoch`, `key_data`, `timestamp`, `fingerprint`, `stale_timestamp`), `missing_keys`, `msg_history_sync`, `history_sync_companion`, `peer_messages`, `placeholder_retry_message`, `rmr_response_error`. Protocolo: [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md) |
| `companion_devices.db` | `devices`: `device_id`, `device_os`, `platform_type`, `last_active`, `login_time`, `logout_time`, `adv_key_index`, `full_sync_required`, `place_name`, `nickname`, ... Protocolo: [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) |
| `status.db` | `status`, `status_text`, `status_thumbnail`, `status_info`, `status_interactions`, `status_interactions_totals`, `status_seen_receipt`, `status_receipt_device`, `status_reply`, `status_send_part`, `status_privacy_custom_list`, `status_crossposting_v2/_v3`, ... mais `key_value_store` (`row_id`, `key`, `value`) |
| `backup.db` | `backups`, `backup_props` (`prop_name`, `prop_value`; linha `wa_db_schema_version`) |
| `chatsettings.db` | `settings`: `_id`, `jid`, `deleted`, `mute_end`, `muted_notifications`, `use_custom_notifications`, `message_tone`, `call_tone`, `status_muted`, `pinned`, `pinned_time`, `media_visibility`, `mute_reactions`, `wallpaper_*`, `auto_delete_media`, `transcription_locale`, `source_lang`, `target_lang`, `snooze_end_time`, `theme_id` (39 colunas) |
| `stickers.db` | `stickers` (`plain_file_hash`, `encrypted_file_hash`, `media_key`, `mime_type`, `sticker_pack_id`, `file_path`, `url`, `direct_path`, `emojis`, `is_lottie`, ...), `recent_stickers`, `starred_stickers`, `installed_sticker_packs`; `payments.db`: `methods` (`credential_id` PK, `country`, `issuer_name`, `type`, `balance_1000`), `contacts`, `receipts`, `tmp_transactions` |

---

## 7. Backups e crypt15

### 7.1 Arquivos de backup local

| Padrão de nome (found, `AbstractC26994Bml`, `C29412Cpb`) | Conteúdo |
|--------------------------------------------------------|---------|
| `msgstore.db.crypt15`, `msgstore.db.crypt14` | backup completo do banco de conversas (regex `msgstore.db.crypt(\d+)`) |
| `msgstore-increment-<N>.db.crypt<V>` | backup incremental |
| `backup_settings.json.crypt<V>`, `status_backup.db.crypt<V>`, `commerce_backup.db.crypt<V>`, `chat_transfer_settings.json.crypt<V>` | configurações, status, comércio, configurações de transferência de chat |
| `stickers.db.crypt<V>`, `chatsettingsbackup.db`, `wa-backup.db` | backups de sticker / configurações de chat / wa.db (nomes de componente abaixo) |

A raiz é `Backups/` sob a raiz de mídia externa (`C0KE.A02`; legado `Databases/`, `C0KE.A03`). A raiz é escolhida pela pref `external_storage_type` (o valor `scoped` é verificado em `C11160Xu.A07`; outros valores não enumerados); `EnumC046905z` pode resolver para `getExternalMediaDirs()[0]`, `getExternalStorageDirectory()`, diretórios externos específicos do app ou os diretórios internos. Contas secundárias usam `<root>/accounts/<dirId>` para caminhos de `Media/WhatsApp ...` (`C0KE.A00`).

Componentes de backup (nomes `A0F` em subclasses de `CMN`, found): `stickers`, `stickers-db`, `wallpapers`, `payment-backgrounds-v2`, `chat-transfer`, `wa-db`, `commerce-db`, `status_db`, `offloaded-media.db`, `chatlock_backup`, `chat-settings`, `backup-settings`. `backup_prefs` guarda `<component>_backup_size` / `_backup_status` por componente (8.3).

Categorias de mídia na UI de backup (`EnumC26330BbW`, 17 valores): `CHAT_DB`, `SETTINGS`, `STATUS_DB`, `COMMERCE_DB`, `OTHER_DB`, `IMAGES`, `VIDEOS`, `AUDIO`, `VOICE_NOTES`, `VIDEO_NOTES`, `GIFS`, `DOCUMENTS`, `STICKERS`, `STICKER_PACKS`, `PROFILE_PHOTOS`, `EXCLUDED_STICKERS`, `OTHER`.

### 7.2 Prefixo do arquivo crypt15 (found)

`EnumC26325BbR`: `UNENCRYPTED` 0, `CRYPT14` 14, `CRYPT15` 15 (um sufixo `.crypt` sem número é a forma antiga; `CKv` dá match em `.crypt`). O leitor de crypt15 (`BN4.A09`) analisa um protobuf delimitado `BackupPrefix` (`BCE`) antes do ciphertext:

| Campo | Número | Tipo | Uso |
|-------|--------|------|-----|
| `key_type_deprecated` | **1** | enum | tipo de chave antigo |
| `wa_provided_key_data` | **2** | bytes | dados de chave para chaves fornecidas pelo servidor |
| `e2ee_key_data` | **3** | message | dados de chave para backup criptografado de ponta a ponta |
| `backup_metadata` | **4** | `BD0` | ver abaixo |
| `passkey_encryption_metadata` | **5** | message | caminho de passkey (`parsePasskeyEncryptionMetadata`) |
| `key_type_new` | **6** | enum | tipo de chave atual |

Tipos de chave (`BdX`): `WA_PROVIDED` 0, `E2EE_DEPRECATED` 1, `E2EE_PASSWORD` 2, `E2EE_ENCRYPTION_KEY` 3, `E2EE_PASSKEY` 4.

Campos de `BackupMetadata` (`BD0`) (seleção): `app_version` **1**, `device_model` **2**, `jid_suffix` **3**, `backup_version` **4**, `backup_export_file_size` **38**, `cleaned_db` **39**, `backup_encrypted_hash_salt` **40**, `backup_encrypted_hash` **41**, `identifier_type` **42**, `lid_suffix` **43**, `display_suffix` **44**, mais cerca de 30 booleanos `*_migration_finished` (números 5 a 35). Na restauração, `EncBackupUtils` compara `jid_suffix` com o usuário registrado (`has-jid-user-mismatch`): um backup é vinculado à conta que o fez.

A cifra, o KDF e o layout de MAC do ciphertext não foram lidos aqui (unknown).

### 7.3 Material de chave de backup

| Arquivo (em `files/`) | Conteúdo | Evidência |
|--------------------|---------|----------|
| `encrypted_backup.key` | chave raiz de 32 bytes do backup criptografado de ponta a ponta (`C29861Ep.A09`, tamanho verificado == 32); escrita por `A04(...)`, possivelmente envolvida por uma chave de encapsulamento do KeyStore (`failed to load or create KeyStore encapsulation key`) | found |
| `encrypted_backup.key_id` | identificador de chave | found |
| `password_data.key`, `passkey_data.key` | estado para as variantes de senha e passkey (os dados de passkey são JSON) | found |
| `vault_backup.key` | chave de vault de 32 bytes, gerada com `C00L.A0H(32)` e recusa sobrescrever um arquivo ilegível (`vault backup key present but could not be read`) | found |
| `prf_derived_root_key.key`, `secret_code.key` | chave raiz derivada de PRF de passkey, chave de código secreto | nome found, conteúdo unknown |
| `backup_token`, `foa_backup_token` | arquivo de token (`CMc`, variante `foa_` para a conta do accounts-center) | found |

`AbstractC29801Ej` exclui `encrypted_backup.key(_id)`, `password_data.key`, `passkey_data.key`, `vault_backup.key` juntos (reset de chave).

### 7.4 Auto-backup do Android e o provider de migração (found)

| Item | Valor |
|------|-------|
| `android:allowBackup` | `true`, `fullBackupOnly=true`, backup agent `SystemBackupAgent` |
| `fullBackupContent` (`xml0003`) e `dataExtractionRules` (`xml0006`: cloud-backup e device-transfer) | excluem **todo** domínio (`root`, `file`, `database`, `sharedpref`, `external`, `device_*`). Nada é transferido pela plataforma |
| `cross-platform-transfer platform="ios"` | declarado com o bundle id do iOS; a transferência passa por `OsMigrationAppDataService` (permissão `android.permission.BACKUP`) |
| `MigrationContentProvider` | exportado, `readPermission com.whatsapp.permission.MIGRATION_CONTENT_PROVIDER` (protectionLevel `signature`), `grantUriPermissions=false`. URIs: `msg_store`, `unencrypted_msg_store`, `wa_db`, `chat_setting_store`, `sticker_store`, `wallpaper`, `share_preferences`, `media`, `chat_lock_passcode`. `DirectMigrationContentProvider` usa a mesma permissão. O propósito (transferência para o app irmão do mesmo signatário) é inferido |

---

## 8. SharedPreferences

### 8.1 Factory

`C00S` (SharedPreferencesFactory, `A04(C00G, name)`): retorna uma implementação customizada sobre `<dataDir>/shared_prefs/<name>.xml` (wrapper de arquivo `C052308r`; classes `C052408s` / `RRP`), recuando para o `getSharedPreferences(name, 0)` do sistema se o diretório não puder ser criado. Se os bytes em disco são XML Android padrão não foi verificado em código (apenas a extensão do arquivo).

| Fato | Evidência |
|------|-----------|
| Conjuntos de nomes com tratamento especial em `AbstractC051008e` (`A02`, `A03`: flags de funcionalidade da implementação; `A00`, `A01`, `A04`: conjuntos com escopo) | found; semântica das flags de `C00G(boolean,boolean,boolean)` desconhecida |
| O conjunto `A05` (`multi_account_metadata`, `group_history_usage`, `hatch_group_agent`, `hatch_group_agent_debug`, `smb_token_lockout_cooldown`) não deve ser criado por esta factory: mensagem `Pref not allowed to instantiate using SharedPreferencesFactory, use MultiAccountSharedPreferencesFactory` | found |
| Os nomes de arquivo principais derivam de `AbstractC051108f`: `com.whatsapp_preferences` e `com.whatsapp_preferences_light` | found |
| `SharedPreferencesUsageRepository` (`C052508t`) registra tempos de carregamento por arquivo de prefs (`load`, `load2`), pulando `ab-props`, `ab-props-back-up`, `ab-prechatd-props`, `ab-props-backup`, `dropped_wam_events`, `keystore` | found: telemetria sobre as próprias prefs |
| `C09E` (classe-deus "Me" e de prefs, deprecated) envolve `com.whatsapp_preferences_light` (`C1WL` case 23); muitos wrappers pequenos (`C1DH`, `C56902Wq`, `C0G1`) são views desse mesmo arquivo | found |
| O `com.whatsapp_preferences` padrão é o arquivo Android comum; `chatCounts` é um arquivo separado (`RP5`) | found |

### 8.2 Arquivos por área (nomes found no código)

| Área | Arquivos |
|------|----------|
| Núcleo | `com.whatsapp_preferences`, `com.whatsapp_preferences_light`, `startup_prefs`, `reg_prefs`, `register_phone_prefs`, `registration.verifyphone.VerifyPhoneNumber`, `registration.app.phonenumberentry.RegisterPhone`, `registration.app.verifyphone.VerifyPhoneNumber`, `multi_account_metadata`, `account_linking_prefs`, `fb_credentials_prefs`, `fb_linked_account`, `accounts_center_registration_prefs` |
| Flags | `ab-props`, `ab-props-backup`, `ab-props-back-up`, `ab-prechatd-props`, `groupAbProps`, `network_resources_pref` |
| Cripto | `keystore`, `wacrypto`, `security_prefs`, `nc_prefs`, `chat_lock`, `migration_export`, `AccountDefenceLocalDataRepository_prefs` |
| Backup / sync | `backup_prefs`, `chat_transfer_prefs`, `syncd_prefs`, `contact_sync_prefs`, `device_capabilities`, `companion_mode_prefs` |
| Funcionalidades | `username_prefs`, `meta_ai_prefs`, `bonsai_prefs`, `paa_prefs`, `status_prefs`, `newsletter_prefs`, `voip_prefs`, `route_selector_prefs`, `interop_ui`, `interop_badge_prefs`, `avatar_prefs`, `bloks`, `privacy_disclosure_store`, `user_notice_prefs`, `tos_gating_prefs` |
| Telemetria | `critical_event_client_prefs`, `anr_shared_prefs`, `time_spent_prefs`, `dropped_wam_events`, `wam_prefs`, `chatCounts` |
| SDK de terceiros | `com.google.android.gms.appid`, `com.google.firebase.messaging`, `WebViewChromiumPrefs` (sistema) |

### 8.3 Chaves importantes (todos os nomes de chave found em 2.26.41.6; valores não reproduzidos)

| Arquivo | Chave | Tipo / uso |
|------|-----|-----------|
| `startup_prefs` | `registration_state` | int; predicados de `C06810Gk`: 0/1 inicial, 3, 4, 5, 8 (flash verify), 12, 15, 17 (OTP por email), 20, 23 |
| | `startup_migrated_version` | int; alvo **20** em 2.26.41.6, **21** em 2.27.2.2 (alterado em 2.27.2.2: `WaStartupSharedPreferences` compara o valor armazenado com `0x15`; registra `upgrade from: N to: 21` e executa a lista de migrações abaixo do alvo) |
| | `push_name` | nome de exibição próprio |
| | `force_db_check`, `force_wadb_check` | força verificação de integridade de msgstore / wa.db (limpa por `C0HS.BoJ`, `C12650bW.onCreate`) |
| | `pending_repair_db_name`, `pending_repair_db_file_id`, `pending_repair_corruption_type`, `pending_repair_attempt_count`, `pending_repair_request_id`, `pending_repair_timestamp`, `pending_repair_gate_suppressed` | fila de reparo de banco |
| | `privacy_fingerprint_enabled`, `night_mode`, `client_server_time_diff` (lido por `C050708b`) | |
| `com.whatsapp_preferences_light` | `registration_jid`, `registration_lid`, `cc`, `ph`, `self_lid`, `registration_initialized_time`, `registration_success_time_ms`, `registration_wipe_info_timestamp`, `reg_attempts_verify_code` | identidade desta instalação (limpa por `RegistrationManager.A0I`) |
| | `adv_raw_id`, `adv_current_key_index`, `adv_timestamp_sec`, `phoneid_id`, `phoneid_timestamp` | estado de ADV / phone id |
| | `privacy_last_seen`, `privacy_profile_photo`, `privacy_status`, `privacy_online`, `read_receipts_enabled`, `privacy_token_batch_offset_sec` | configurações de privacidade (`C18260lS`, `C09E.A0S()`) |
| | `md_messaging_enabled`, `last_login_time`, `last_daily_cron`, `next_randomized_daily_cron`, `nct_salt` | flag de multi-dispositivo, controle de cron, salt do tctoken ([WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md)) |
| `backup_prefs` | `gdrive_state`, `backup_provider`, `backup_encryption_method`, `encrypted_backup_fleet_migration_state`, `encrypted_backup_num_attempts_remaining`, `google_restore_result`, `msg_restore_timestamp`, `last_seen_app_version`, `device_backup_integration_enabled`, `blocking_restore_in_progress`, `cloud_api_type`, `restore_second_verification_needed` | estado de backup e restauração (`C22090sX`) |
| `keystore` | `server_static_public`, `server_static_pq_public`, `client_static_keypair_pwd_enc`, `client_static_keypair_enc_success`, `can_user_android_key_store`, `remaining_auth_key_rotation_attempts` | chaves estáticas Noise ([WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md), [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md)); algoritmo de decrypt e mapeamento para `creds` do Baileys de `client_static_keypair_pwd_enc`: 5.1 |
| `wacrypto` | `signed_prekey_id_seed_migration_completed` | migração do seed de id de prekey do Signal |
| `ohai_key_config` (nome da pref em `C53596Nzj`) | `public_key` e campos de configuração de chave | chave do gateway OHAI |
| `syncd_prefs` | `syncd_dirty`, `syncd_bootstrap_state`, `syncd_bootstrapped_mutations` (conjunto), `mutation_counter` | bootstrap do app-state sync |
| `companion_mode_prefs` | `previously_logged_out_from_primary` | estado de companion |
| `username_prefs` | `username_reservation_state`, `username_pin` | ver [WA_USERNAME.md](WA_USERNAME.md) |
| `route_selector_prefs` | `media_conn` | rota de mídia em cache (lista de hosts e dados de autenticação; [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md)) |
| `ab-props` | chaves de string numéricas (códigos de configuração), `ab_props:sys:last_refresh_time`, `ab_props:sys:config_hash`, `ab_props:sys:last_version`; `com.whatsapp_preferences` guarda `ab_props:hash_v2` | cache de AB prop; `ab-props-backup` é a cópia anterior |
| `chatCounts` | contadores por chat, `thread_user_secret` (32 bytes aleatórios, base64) | `WamThreadIdManager` faz HMAC de ids de thread com ele; `RP5.A0w` o mantém através de um reset |

---

## 9. Arquivos, caches e layout de mídia

### 9.1 `files/` interno (found salvo quando marcado)

| Caminho | Conteúdo |
|------|----------|
| `me` | registro `Me` serializado em Java (`C9V.A01`, campos incluem `cc`, `number`); foto de perfil `me.jpg` / `me_old.jpg` |
| `rc2` | valor aleatório de 160 bits criptografado em AES/OFB, gerado no primeiro uso para duas entradas de string (`K49.A0v`, `C00L.A0G`; inferred: código do país e número); propósito inferred (segredo de registro). Excluído pelos runnables de wipe `RunnableC29329CoG`, `RunnableC46625KYz` |
| `backup_token`, `foa_backup_token`, `encrypted_backup.key*`, `vault_backup.key` | seção 7.3 |
| `invalid_numbers`, `login_failed`, `customTSValues`, `emoji` | arquivos de estado pequenos (`IJU`, `C06850Go`); no dispositivo 49.6 `customTSValues` e `emoji` estavam ausentes (found; o código os nomeia, arquivos criados sob demanda é inferred) |
| `statistics.json`, `network_statistics.json` | contadores de rx / tx (`C17B`, `C17J`; chaves `statistics`, `bytes`, `timestamp`, `rx_data`, `tx_data`) |
| `Logs/` | arquivos de log (10.1) |
| `decompressed/libs.spo/` (+ `.superpack_version`) | bibliotecas descompactadas em tempo de execução por `C0EE`; **excluído de todo wipe**. Contagem de bibliotecas: 84 `.so` em um dispositivo 49.6 (igual ao conjunto empacotado); o APK 2.27.2.2 empacota 89 (alterado em 2.27.2.2: +`libar-bundle6`, `libar-bundle7`, `libavif_utils_wa`, `libdgw-tigon-service`, `libmlock`, `libtranscription_executorch`; -`libwa_sandboxed_gifimage`). Que o `libs.spo` no dispositivo de 2.27.2.2 seja igual ao conjunto empacotado é `unknown` |
| `mobileconfig/` | `mc_overrides.json`, `id_name_mapping.json` (`C053409d`) e o store de configuração |
| `falco/`, `wam/` | engines de telemetria (10) |
| `Stickers/`, `Drafts/`, `GroupHistory/`, `Payment Backgrounds/`, `Wallpapers/`, `.trash/`, `biz_directory/`, `privacy_disclosure/<version>/`, `downloadable/`, `NetworkResource/`, `MNSResolverCache/`, `app_state/` | caches de funcionalidade (`C0I1`, `C58398QKk`, `C27574Bxe`, `MNSStreamRuntime`, `C06110Cn`) |

Outros diretórios privados nomeados pelo switch de configuração de armazenamento (`AbstractC13030c9`): `lib-compressed`, `app_secure_shared`, `app_sigquit`, `modules`, `app_optsvc_analytics`, `app_overtheair`, `app_qpl`, `app_light_prefs`, `cache/secure_shared`, `files/secure_shared`, `app_minidumps`, `app_fb-forker-tmp`.

### 9.2 `cache/` (found)

| Diretório | Nota |
|-----|------|
| `thumb_decoded_cache` | LRU em disco, **52428800 bytes (50 MiB)** (`C33000EZy`) |
| `webp_static_cache`, `stickers_cache`, `avatar-temporary`, `interop_image_cache`, `tigon_http_client`, `ML_MODEL`, `hatch_space_images`, `meta_ai_thread_photo_uploads` | caches de imagem / rede / modelo |
| `Profile Pictures/` | com escopo de conta (`C28025CFb.A01` retorna o diretório de cache; `QLH` constrói `Profile Pictures`) |

#### 9.2a `cache/watls-sessions` — cache de retomada de sessão TLS 1.3 específico do WhatsApp (novo, found; restrito a 2.26.34.4, captura de dispositivo em 2026-08-28)

Um arquivo; o **nome do arquivo é a própria chave do cache**: base64 de `<sni>#<port>#<tls-cipher-suite>`. Instância observada: um host `media-*.cdn.whatsapp.net`, porta `443`, cifra `TLS_AES_128_GCM_SHA256` (TLS 1.3). "watls" = **WhatsApp TLS**.

Conteúdo do arquivo (JSON): `{"sni", "port", "cipher", "psks": ["<base64>"]}`. 2.27.2.2 também lê e grava um array `certs` de objetos `{type, data}` (alterado em 2.27.2.2, found: a captura 2.26.34.4 não tem a chave `certs`). `psks[0]` decodifica para um objeto Java serializado aninhado; o único nome de classe totalmente qualificado encontrado no levantamento 2.26.34.4 é `com.whatsapp.net.WatCache$WsPsk` — confirma que o mecanismo é código próprio do WhatsApp (`com.whatsapp.net.*`), não código compartilhado da biblioteca de transporte da Meta. (alterado em 2.26.49.6/2.27.2.2: a classe PSK é `com.whatsapp.net.tls13.WtCachedPsk`, `serialVersionUID` 0x5084d15; nenhuma string `WatCache` resta no smali 2.27.2.2; o código do cache registra logs como `WtPersistentSessionCacheImpl/{readSession,putSession,removeSession,getCacheDir}`.)

Campos de `WsPsk` (found, a partir de constantes de string embutidas, 2.26.34.4): `sni`, `cipher`, `psk` (bytes crus do segredo PSK), `certsIssuer`, `maxEarlyDataSize`, `ticketAgeAddend`, `ticketIssueTime`, `ticketLifetime`, `useTestTime` — o conjunto de campos `NewSessionTicket` da RFC 8446 §4.6.1. Campos de `WtCachedPsk` (alterado em 2.27.2.2, found, lista de campos do smali): `sni`, `cipher`, `pskVal` (byte[]), `ticket` (byte[], novo), `certsID` (byte, substitui `certsIssuer`), `maxEarlyDataSize`, `ticketAgeAdd`, `ticketIssuedTime`, `ticketLifetime`, `useTestTime`. Se o nome do arquivo e o layout do conteúdo em disco mudaram é `unknown` (sem dados de dispositivo 2.27.2.2).

| Cache | Escopo | Suporte |
|---|---|---|
| `cache/watls-sessions` (`WatCache$WsPsk`) | apenas fetches de TLS da CDN de mídia do WhatsApp | classe específica do WhatsApp, `com.whatsapp.net` |
| `cache/tigon_http_client/mvfst_resumption_fizz`, `secure_tcp_resumption_fizz` | Tigon/QUIC (pilha HTTP/QUIC compartilhada da Meta) | biblioteca Fizz/mvfst, não específica do WhatsApp |

Dois caches independentes de retomada de sessão TLS correm lado a lado no mesmo cliente: o store próprio do transporte Tigon/Fizz compartilhado da Meta, e este, específico do WhatsApp, para o caminho de fetch da CDN de mídia. Nenhuma parte anterior deste relatório cobriu estado de retomada de sessão TLS.

**Tier**: found (captura 2.26.34.4; classe e campos relidos no smali 2.27.2.2, ver acima) — esquema de nome-de-arquivo-como-chave, wrapper JSON, nome da classe, nomes dos campos, ambas as instâncias de cache. Os bytes crus do segredo `psk` e o objeto decodificado completo não foram transcritos (material de chave vivo); não testado de forma independente.

### 9.3 Contas secundárias (found)

`getDir("account_switching")` (= `app_account_switching/`) guarda `active_account` (o id do diretório ativo, `C00W`) e a lista de contas (`C25160AsA`). Os dados de uma conta secundária vivem em `<dataDir>/accounts/<dirId>/{databases,files,cache}` (`C28025CFb`) e sua mídia em `<root>/accounts/<dirId>`; a conta padrão usa os diretórios normais. `account_switcher.db` e as prefs multi-conta são compartilhadas.

### 9.4 Raiz de mídia externa (found)

`<root>/Media/WhatsApp <Category>/` com categorias `Images`, `Video`, `Audio`, `Documents`, `Voice Notes`, `Video Notes`, `Animated Gifs`, `Stickers`, `Sticker Packs`, `Profile Photos`, `Backup Excluded Stickers` (`AbstractC26994Bml`), subpastas `Sent`, `Private`, `.Thumbs` (`*.prog.thumb.jpg`, `C0I1.A08`), `.Shared`, marcadores `.nomedia`. `message_media.file_path` guarda a parte após a raiz.

---

## 10. Logs e telemetria mantidos no dispositivo

### 10.1 Logs (found)

| Arquivo | Detalhe |
|------|--------|
| `files/Logs/whatsapp.log`, `whatsapp.tmp` | log em texto, cabeçalho `==== logfile version=2.26.41.6 level=4 ====`; a rotação compacta para `.gz` com uma data (`Log.rotate`, `AbstractC28128CKx.A00`). `C24971Ap6` reúne `Logs` com o diretório do db para exportação de suporte / bug-report |
| `app_minidumps/`, `<dir>/minidumps`, `crash_upload/` | dumps de crash nativos e a área de staging de upload (`C0FQ`, `JJ1`, `CKN`, `ExceptionsUploadService`) |
| `anr_report_<n>.dmp`, `anr_shared_prefs` | relatórios de ANR (`C45432Jrw`) |
| `cache/qpl`, `app_qpl` | traces do QuickPerformanceLogger |

### 10.2 Engines de telemetria

| Caminho | Engine | Evidência |
|------|--------|----------|
| `files/wam/` | diretório de runtime WAM passado a `WAJContextInitWAMRuntime` (JNI) | `RunnableC29323CoA`; prefs `dropped_wam_events` e `wam_prefs` |
| `files/falco/` | logger de eventos em `libffsingletonmerged.so` | strings nativas abaixo |
| `files/mobileconfig/` | store do Mobile Config | `C053409d` |

Arquivo SQLite do Falco `FFLogger.sql` (localização inferred: Java cria `files/falco/`, o nome do arquivo é uma string na lib nativa): tabelas presentes nas strings de schema nativo (found): `event`, `buffer_event`, `upload` (`request_data`, `num_events`, `is_compressed`, `compression_method`), `claim` (`principal_subject_hash`, `claim`, `expires_at`), `collection_constraint`, `event_config` (`event_config_hash` UNIQUE, `event_name`, `sampling_rate`, `collection_constraint_ref`, `is_deidentified`), `checksum`, `amendment_outbox`, índice `event_0` em `event(requested_latency)`; `batch` faz join por `identities_hash`. (corrigido no refresh 2.27.2.2: `amendment_outbox` não é uma tabela de `FFLogger.sql`. É uma string de um store de outbox separado do request-stream do bladerunner (`xplat/bladerunner/requeststream/outbox/SqliteAmendmentOutboxStore.cpp`, `rs_amendment_outbox`) na mesma lib nativa e está ausente do `FFLogger.sql` de um dispositivo 49.6; se esse store persiste em arquivo é `unknown`. O `FFLogger.sql` do dispositivo 49.6 também tem SQLite user_version 18, colunas extras `device_timezone`, `device_utc_offset_sec`, `clock_offset_*` em `event`/`buffer_event`, e índices `event_1`, `event_2`. Em 2.27.2.2 o conjunto de strings `CREATE`/`ALTER` de `libffsingletonmerged.so` (2.419.144 B) é idêntico ao de 49.6, found.) `fflogger_health_counters.bin` guarda contadores de auto-instrumentação (`mobile_health_counters`). O lado Java só cria o diretório.

#### 10.2a `files/lacrima/` — cache de flags de experimento Lacrima (novo, found; restrito a 2.26.34.4, captura de dispositivo em 2026-08-28)

Um segundo mecanismo de flags de experimento no dispositivo, muito menor que `ab-props` (8.3), com suporte em código nativo (`decompressed/libs.spo/liblacrimajni.so`, 191 KB na captura 2.26.34.4; 163.144 B no `Libs/` de 2.27.2.2, alterado em 2.27.2.2) e arquivos complementares de nível superior `lacrima_boot_count`, `lacrima_poison_flag`, `lacrima_divergence_count` (os dois últimos vistos como literais smali em 2.27.2.2, com variantes `.tmp`; found). O arquivo é gravado atomicamente via `experiments.bin.tmp` e, se a renomeação atômica falhar, por gravação direta. Em 2.27.2.2 uma nova `libmlock.so` (42.048 B, found) sustenta `MLockedFile.mlockBuffer/munlockBuffer`, e o código recorre a um arquivo mapeado simples quando a init do mlock falha ("fixa o buffer na RAM" é inferred a partir dos nomes).

`files/lacrima/experiments.bin` (59 B) + `experiments.bin.lock` (0 B, vazio). Layout de bytes (found, leitura completa do arquivo, captura 2.26.34.4). **Leitura corrigida (alterado em 2.27.2.2, found: o leitor de 2.27.2.2 verifica o magic `0x4c455850`, exige o byte de versão 1, lê um `short` de contagem e `short` de tamanhos de nome, valores tipados e um trailer CRC32, excluindo o arquivo em "CRC mismatch"; os bytes capturados se encaixam exatamente nesse parse):** a leitura anterior em u16 little-endian dos offsets 4-7 estava errada.

| Offset | Bytes | Significado |
|---|---|---|
| 0-3 | `"LEXP"` (ASCII) | magic (`0x4c455850`), provavelmente "Lacrima EXPeriments" |
| 4 | `0x01` | versão de formato = 1 (byte único) |
| 5-6 | `0x0002` (u16 BE) | contagem de entradas = 2 |
| 7-8 | `0x0012` (u16 BE) | tamanho do nome 18 |
| 9-26 | `"wa_lacrima_enabled"` | nome da flag (18 B ASCII) |
| 27 | `0x00` | byte de tipo de valor (o leitor suporta valores byte / short / int / long; tipo `0` = valor de 1 byte é inferred a partir deste arquivo) |
| 28 | `0x00` | valor (zero) |
| 29-30 | `0x0016` (u16 BE) | tamanho do nome 22 |
| 31-52 | `"wa_lacrima_keep_legacy"` | nome da flag (22 B ASCII) |
| 53 | `0x00` | byte de tipo de valor |
| 54 | `0x00` | valor (zero) |
| 55-58 | `56 65 2f 5d` | trailer CRC32 (alterado em 2.27.2.2: o checksum é verificado pelo leitor; a nota anterior "não decodificados" está superada; a faixa coberta pelo CRC não foi recalculada aqui) |

Ambas as flags leem como desativadas/não definidas na conta capturada (valores todos zero). Distinto de `ab-props` (8.3): um blob binário pequeno, marcado com magic, indexado por nome, com 2 entradas aqui vs. milhares de linhas com código numérico lá; nenhum formato de wire ou nomenclatura compartilhada confirmado entre os dois.

**Tier**: found (leitura completa do arquivo de 59 bytes; layout conferido com o smali de 2.27.2.2). Desconhecido: o significado de cada código de tipo de valor (só o tipo `0` foi observado) e a faixa coberta pelo CRC.

### 10.3 Automedição

`wa_storage_monitoring_data` / `_jobs` de wa.db (tamanhos por tabela e bytes não usados, por `db_name`) e as estatísticas de carregamento de prefs (8.1) são telemetria que o cliente mantém sobre o próprio armazenamento. O pipeline de eventos WAM em si está fora do escopo aqui.

---

## 11. O que é apagado, e quando

### 11.1 Operações

| Operação | Entrada (2.26.41.6) | Efeito |
|-----------|-------------------|--------|
| Excluir conta / reset de dados local | `C25007Aph.A0L` depois `A02` (`removeDatabasesAndResetState`) | wipe local completo, 11.2 |
| Companion removido | `C25007Aph.A0M` (`deleteCompanionCleanup`) | `ActivityManager.clearApplicationUserData()` (fallback `pm clear <package>`, fallback para `A02`) |
| Reregistrar | `RegistrationManager.A06` (`reregister reason=`) | limpa prefs de registro e `me`, 11.3 |
| Desregistrar do dispositivo | `RegistrationManager.A0F` | encerra a conexão com `should_unregister=true`, exclui `me`, limpa estado |
| Logout (primário, com multi-conta) | `LogoutManager` (`AccountLogoutMutation`, w:mex) | logout no servidor, conta marcada como deslogada; os dados permanecem até o usuário remover a conta deslogada (11.4). Se o primeiro passo exclui algo localmente não foi rastreado (unknown) |
| Remover conta deslogada | `LogoutManager.removeLoggedOutAccountWithCleanup` | remove a entrada da conta, depois `deleteDefaultAccountDirectories` ou `deleteSecondaryAccountDirectories`, depois o estado de backup do GMS |

### 11.2 Exclusão de conta (`C25007Aph.A02`, found)

| Alvo | Ação |
|--------|--------|
| Stores em memória, gerenciadores de funcionalidade | limpos; `last_contact_full_sync` = -1 |
| Bancos de dados | exclusão própria de cada helper (`A0D`, `A0N`): msgstore via `C0HC` (`msgstore-manager/deletedb/result`), wa.db (`deleteaccountconfirm/wa-db-delete-incomplete` é um erro se arquivos permanecerem), comércio, `emojidictionary`, store de pacote de idioma, `MediaJobDataStore`, stores de history-sync, diretório de empresas (`files/biz_directory`) |
| `files/` | todas as entradas exceto `decompressed`; `Logs` é mantido quando a flag `z` está definida (caminho de companion) |
| Raiz externa | `Backups/` removida e recriada vazia, arquivos de `Databases/` removidos (`AbstractC28132CLd.A04`), apenas se o estado de armazenamento externo estiver usável |
| `com.whatsapp_preferences` | `clear()` e então `version` é reescrita com `2.26.41.6` |
| `backup_prefs` | `clear()`, mas `last_seen_app_version` e `device_backup_integration_enabled` são restaurados |
| `chatCounts` | todas as chaves removidas exceto `thread_user_secret` (`RP5.A0A`) |
| Outras prefs | `avatar_prefs`, os arquivos de registro e VerifyPhone, registro de companion (`registration_device_id`, `companion_registration_state` = 0), algumas prefs de funcionalidades |
| WebView | cookies e web storage excluídos, também para perfis nomeados quando o multi-perfil está disponível |

### 11.3 Reregistrar / desregistrar (found)

`RegistrationManager.A0I` remove `registration_jid`, `registration_lid`, `cc`, `ph` e `registration_wipe_info_timestamp`; `A0A` limpa as prefs das duas telas de registro; o arquivo `me` é removido (`rm-me`).

### 11.4 Diálogo de conversas deslogadas (`FilesDeletionUtility`)

Exclui a raiz externa do usuário deslogado, o `cacheDir`, toda entrada de `filesDir` exceto `decompressed`, o diretório de arquivos da conta secundária, depois chama a exclusão dos helpers de DB; uma falha na exclusão de wa.db lança uma exceção e o diálogo reporta um erro (`FilesDeletionUtility/deleteInternalFiles/wa-db-delete-incomplete`).

### 11.5 Exclusão de arquivos multi-conta (`AccountSwitchingFileManager.deleteDefaultAccountDirectories`)

Para a conta padrão: `shared_prefs` é excluído exceto uma lista de permissão; `databases` é excluído exceto `account_switcher.db` (e suas variantes de sufixo); outros diretórios são removidos por completo.

---

## 12. Notas sobre o Baileys (mapeamento inferido)

O Baileys mantém credenciais e um store indexado por chave (`creds`, pre-key, session, sender-key, app-state-sync-key / -version, lid-mapping, device-list, tctoken). As contrapartidas conceituais no Android (inferred; nenhum código os liga):

| Estado do Baileys | Armazenamento Android |
|---------------|-----------------|
| `session`, `pre-key`, signed pre-key | `axolotl.db` `sessions`, `prekeys`, `signed_prekeys` (+ `kyber_prekeys` no Android) |
| `sender-key`, `sender-key-memory` | `axolotl.db` `sender_keys`; distribuição por dispositivo em `group_participant_device` do msgstore |
| chave de sync de app-state / versão | `sync.db` `crypto_info` (`key_data`, `epoch`), `collection_versions` (`lt_hash`) |
| mapeamento de lid | `jid_map` (+ `lid_display_name`) do msgstore |
| lista de dispositivos | `user_device`, `user_device_info` do msgstore |
| `tctoken` | `wa_trusted_contacts(_send)` de wa.db |
| `creds.me`, id de registro, ADV | `files/me`, prefs `adv_*`, linha `identities` |

Uma sessão Baileys não tem equivalente à tabela `message`; excluir seu auth state é a contrapartida do wipe na seção 11 e requer uma nova vinculação.

5.1 promove as linhas `noiseKey` / `signedIdentityKey` / `registrationId` / `signedPreKey` acima, e a migração de `session` / `pre-key`, de inferred para tested/found, com um algoritmo de decrypt verificado e um teste de migração ao vivo — restrito ao WhatsApp 2.26.36.1, não re-verificado contra 2.26.41.6.

---

## 13. Casos de erro e pegadinhas

| Sintoma | Causa | Correção / nota |
|---------|-------|-----------|
| `msgstore/upgrade version 1 to N` nunca aparece | `user_version` do msgstore é sempre 1 | leia `props.msgtore_db_schema_version` para o estado real do schema |
| msgstore "restored-db-not-indexed" / `RestoredIndexesPending` | DB restaurado de backup; índices criados de forma lazy | chaves `props` `MessagesDBHelper_*`; a execução completa de forma assíncrona |
| `still-corrupt-after-repair`, `delete-superseded-by-new-repair` | verificação de integridade falhou (`C0HC.checkhealth`) | fila em `startup_prefs` `pending_repair_*`; `force_db_check` |
| wa.db subitamente vazio após atualização | switch de upgrade descartou tabelas (versões 3 a 94) ou o hash de schema mudou | wa.db é reconstruível a partir do servidor e da agenda de contatos |
| `deleteaccountconfirm/completion-blocked/wa-db-files-remain` | arquivos de wa.db não puderam ser excluídos | tente de novo; o wipe aborta com `Be5` |
| Restauração recusa um backup (`has-jid-user-mismatch`) | `BackupMetadata.jid_suffix` difere da conta | restaure com o mesmo número |
| `backup-file-crypt15/prefix null` | arquivo vazio ou não é crypt15 | verifique o prefixo delimitado (7.2) |
| `vault backup key present but could not be read` | `vault_backup.key` ilegível | o código recusa gerar um substituto para evitar sobrescrever um arquivo recuperável |
| `Pref not allowed to instantiate using SharedPreferencesFactory` | pref exclusiva de multi-conta criada com a factory errada | use `MultiAccountSharedPreferencesFactory` |
| Dados de uma conta deslogada permanecem | o logout não exclui os dados da conta (11.1) | remova a conta explicitamente |

---

## 14. Distinções importantes

| Não confundir | Diferença |
|----------------|-----------|
| `msgstore.db` vs `wa.db` | mensagens, chats e linhas `jid` vs contatos, listas de bloqueio, tokens de contato confiável, caches de empresa e integridade; ids de linha de JID só existem em msgstore, as chaves de wa.db são strings JID cruas |
| `jid._id` vs JID cru | colunas `*_jid_row_id` são ids de linha do msgstore; tabelas `wa_*` usam `jid` TEXT |
| `user_version` do SQLite vs versão de schema | msgstore sempre 1; wa.db 95; o schema é um hash em `props` (msgstore) ou uma tag (wa.db) |
| Auto-backup do Android vs backup de conversas | o auto-backup exclui tudo; o backup de conversas é o próprio arquivo `crypt15` do app na raiz externa |
| Arquivo crypt15 vs arquivos de chave | ciphertext em `Backups/`; chaves em `files/*.key` (nunca na mesma pasta) |
| `com.whatsapp_preferences` vs `_light` | prefs Android comuns (apagadas de volta a uma chave de versão) vs o arquivo de implementação customizada usado por `C09E` (identidade, privacidade, flags) |
| `ab-props` vs `wa_props` | códigos de experimento AB (prefs) vs props de conta no servidor (tabela de wa.db) |
| Logout vs exclusão de conta | o logout marca a conta; a exclusão apaga DBs, arquivos, Backups, prefs (11) |
| Falco vs WAM | Falco é o logger de eventos SQLite numa lib nativa; `wam/` é o diretório de runtime WAM; ambos são telemetria |
| Arquivos de mods de terceiros | bancos de dados extras, logs de stanza ou diagnósticos de hook não são criados pelo app original e não são cobertos aqui |
---

## 15. Layout e ciclo de vida

```
[App start]
   │
   ▼
 SharedPreferencesFactory ── shared_prefs/<name>.xml
   │         startup_prefs: registration_state, startup_migrated_version (20; 21 in 2.27.2.2)
   ▼
 DB helpers open (WAL, requery SQLite, no cipher)
   ├─ msgstore.db   user_version 1 ── props.msgtore_db_schema_version (hash) ── CREATE IF NOT EXISTS
   ├─ wa.db         v95 ── upgrade switch (3..94) | onCreate ── wa_db_schema_version
   ├─ axolotl.db    v40 ── Signal sessions / prekeys / kyber / sender keys
   └─ sync.db       stepwise ALTER | reset on downgrade
   │
   ▼
 Runtime
   ├─ message in/out ──► message + satellites + receipt_* + message_add_on*
   ├─ media ───────────► message_media / thumbnails in DB; files under <root>/Media/WhatsApp <Cat>/
   ├─ contacts / tokens ► wa_contacts, wa_trusted_contacts(_send), wa_biz_integrity_signals
   └─ telemetry ───────► Logs/whatsapp.log, falco/, wam/, daily_metrics.db
   │
   ▼
 [Backup]  msgstore.db ──► Backups/msgstore.db.crypt15 (BackupPrefix + ciphertext)
             keys ───────► files/encrypted_backup.key, vault_backup.key
   │
   ▼
 [Logout / delete]
   logout ───► AccountLogoutMutation, account marked logged out (data kept)
   delete ───► DB helpers delete, files/ (except decompressed), Backups/, prefs cleared,
               chatCounts keeps thread_user_secret, backup_prefs keeps 2 keys
```

---

## 16. Não coberto e desconhecido

| Tópico | Status |
|-------|--------|
| Atribuição de DB por tabela para as 306 + 422 classes de tabela além das já verificadas | tamanhos de conjunto found; mapeamento de cada classe para seu banco pelo grafo DI não rastreado (inferido por FKs e nomes) |
| Tipos de coluna, defaults e NOT NULL para tabelas construídas com funções auxiliares | o decompilador omite algumas; só os nomes estão listados |
| Tabelas restantes de msgstore (~250), tabelas restantes de wa.db e status.db | nomes listados nas famílias; colunas não extraídas |
| Formato do ciphertext crypt15, KDF, MAC; conteúdo das submensagens de `BackupPrefix` | unknown |
| Formato XML padrão em disco da implementação customizada de prefs | não verificado |
| Lista completa de chaves de cada arquivo de prefs (centenas de chaves) | apenas os arquivos e chaves nomeados em 8.3 |
| Significado das flags de `C00G`, ids de tipo de add-on, valores de `registration_state` | parcialmente nomeado |
| Versões de `sync.db`, `chatsettings.db`, `stickers.db`, `commerce.db`, `daily_metrics.db`, `location.db` | não resolvidas |
| Propósito de `files/rc2`, `files/key` | `rc2` inferred; `key` não resolvido |
| Se o logout primário por si só exclui dados locais | não rastreado |
| Comportamento em runtime, tamanhos de arquivo, conteúdo do WAL | apenas análise estática |

---

## 17. Delta 2.27.2.2 e reverificação

Refresh contra o WhatsApp 2.27.2.2 (consumer; versionCode 270200200), apenas estático, nada testado ao vivo. Fontes: seções de reverificação do research archive `Protocols/local-storage-{schema,prefs,cache,telemetry}` (2026-12-30), um pull de estrutura de dispositivo 2.26.49.6 (apenas nomes de arquivos/tabelas/colunas) e verificações diretas de smali/`strings` na árvore apktool de 2.27.2.2. Os ids de classe das seções 1-16 são de 2.26.41.6 e rotacionam a cada build; não foram re-resolvidos. O cabeçalho do relatório permanece em 2.26.41.6: as tabelas, listas de colunas e ids de classe das seções 2-4 e 6-7 não foram relidos contra 2.27.2.2, então cada afirmação tocada leva uma tag inline. Não existe raiz de dados 2.27.2.2, portanto contagens, tamanhos e conteúdo de diretórios são `unknown` para este build.

### 17.1 Alterado em 2.27.2.2 (ou desde 2.26.41.6)

| Item | Relatório 2.26.41.6 | 2.27.2.2 / mais novo | Tier |
|------|---------------------|----------------------|------|
| alvo de `startup_migrated_version` | 20 | 21 (comparação `0x15` em `WaStartupSharedPreferences`) | found |
| classe PSK de retomada TLS | `WatCache$WsPsk` (34.4) | `com.whatsapp.net.tls13.WtCachedPsk`; array `certs` adicionado ao JSON | found |
| layout de `experiments.bin` | versão/contagem u16 LE, bytes finais não decodificados | byte de versão, contagem e tamanhos u16 BE, trailer CRC32 | found |
| tamanho de `liblacrimajni.so` | 191 KB (34.4) | 163.144 B | found |
| Nova `libmlock.so` (42.048 B) | ausente | sustenta `MLockedFile` para o arquivo mapeado do Lacrima | found; propósito inferred |
| Libs nativas empacotadas | 79 (34.4) / 84 (49.6) | 89 | found |
| Carimbos de clock-sync do Falco (`libffsingletonmerged.so`, 2.419.144 B) | n/a | `clocksync.stamp.v2.{boot,tag}`, `stamp_hash_failed`, referências a `javax/crypto/Mac` e `SecretKeySpec` removidas; `meta.bootidentity.v1.{boot_id,boot_start,process_id,tag}`, `stamp_boot_identity_mismatch`, `stamp_boot_start_outside_tolerance`, `stamp_taken_near_boot`, `setClockSyncInBackground` adicionados; motivos `edge_transport_*` `_cancelled`, `_network_changed`, `_not_ready`, `_request_refused`, `_retry_refused`, `_timed_out` adicionados. Se a tag do carimbo ainda é com chave é `unknown` | found (apenas strings); interpretação unknown |
| Contagens de tabelas de msgstore / outros | 306 classes | 332 tabelas em um dispositivo 49.6 (+24, nenhuma removida); `wa.db` 107, `status.db` 33, `axolotl.db` 17 | found (dispositivo 49.6) |
| `amendment_outbox` | listada como tabela de `FFLogger.sql` | store de outbox separado, ausente do `FFLogger.sql` do dispositivo 49.6 | found / persistência unknown |
| Arquivos novos ou alterados em um dispositivo 49.6 (não no levantamento 2.26.41.6) | n/a | `events.db`; entradas de `files/` `DATA_ServerControlledParametersManager.data.v1.com.whatsapp`, `SavedClientParameters.data.cs`, `dynamic_string_bundle.langpack`, `dynamic_string_bundle.adopted.langpack` (os literais `dynamic_string_bundle.langpack` estão no smali 2.27.2.2), `encrypted_backup.key`, `password_data.key` (Java serializado); uma segunda conta em `accounts/<id>/`; diretório de dados `mobileconfig` com uma única geração | found (dispositivo 49.6); layout 2.27.2.2 unknown |

### 17.2 Reverificado inalterado em 2.27.2.2

| Afirmação | Evidência (2.27.2.2) | Tier |
|-----------|----------------------|------|
| `wa.db` versão 95, `status.db` versão 2, `axolotl.db` versão 40, `companion_devices.db` versão 27 | literais e constantes de versão encontrados nos helpers de DB | found |
| O opener do msgstore define `PRAGMA synchronous=NORMAL` e `cache_size` a partir da flag **20777** (`0x5129`); string `enable-secure-delete/error/not-enabled` presente | smali do helper do msgstore | found |
| tamanho de `thumb_decoded_cache` 52428800 (50 MiB) | constante `0x3200000` ao lado do nome do cache | found |
| Nomes axolotl pós-quânticos (`kyber_prekeys`, `next_kyber_prekey_id`, `last_resort_key`, `direct_distribution`, `message_base_key`, `sender_keys`, `signed_prekeys`) | literais smali | found |
| Tabelas do msgstore `group_root_key_mapping`, `feature_key_store`, `message_quarantine`, `tee_chat_request_table`, `tee_message_info_table`; chaves de props `msgtore_db_schema_version`, `MessagesDBHelper_*` | literais smali | found |
| Nomes de arquivos de backup/chave `encrypted_backup.key(_id)`, `password_data.key`, `vault_backup.key`, `prf_derived_root_key`, `secret_code.key`, `chat_transfer_settings.json`, `msgstore-increment-`; strings de erro `has-jid-user-mismatch`, `backup-file-crypt15/prefix null` | literais smali | found |
| Chaves de prefs `thread_user_secret`, `force_wadb_check`, `pending_repair_gate_suppressed`, `client_static_keypair_pwd_enc`, `signed_prekey_id_seed_migration_completed`, `previously_logged_out_from_primary`, `ohai_key_config`, `critical_event_client_prefs`, chaves de `syncd_prefs`, campos `media_conn` de `route_selector_prefs` | literais smali (os literais de chaves syncd e ToS mudaram para outras classes, comportamento inalterado) | found |
| Nomes de caminho de wipe `deleteaccountconfirm`, `FilesDeletionUtility`, `removeLoggedOutAccountWithCleanup`, `account_switching`; literal de cabeçalho de log `==== logfile version=` | literais smali | found |
| `sqlite_vec.db`, `wa_storage_monitoring_data` | literais smali | found |
| `FFLogger.sql` / `fflogger_health_counters.bin` do Falco pertencem a `libffsingletonmerged.so`; conjunto de tabelas do FFLogger inalterado em relação a 49.6 | strings nativas | found |
| Artefatos estilo WAEnhancer (`wae_stanzas`, `com_waenhancer`, `Unobfuscator*`, `devtrace_logs`) não estão no APK stock | ausência das strings no smali e assets de 2.27.2.2 (apenas ausência) | found |

### 17.3 Não reverificado para 2.27.2.2

Listas de colunas das seções 3, 4 e 6; as contagens de classes 306 / 422 / 88; os números de campo de `BackupPrefix` e `BackupMetadata` de 7.2 (campos proto não têm literais de string; o diff de proto de 2.27.2.2 não lista mudança de backup); a constante de descriptografia do `keystore.xml` `C0UI.A0X` de 5.1 (específica da versão, testada apenas em 2.26.36.1); os ids de classe de wipe da seção 11; tamanhos de arquivo, conteúdo de `libs.spo` e conteúdo de diretórios em uma instalação 2.27.2.2.
