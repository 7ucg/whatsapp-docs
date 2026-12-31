<!-- src-sha1: 030f7346d25d15c9a2e07bc5baa04567a7bc6ee4 -->
# WhatsApp Almacenamiento Local — Full RE Report
**Versión:** 2.26.41.6 | **Fecha:** 2026-10-23
**Alcance:** bases de datos SQLite (nombres, ubicación, motor, versionado, framework de tablas), tablas y columnas clave de msgstore.db y wa.db, axolotl.db, sync.db y las bases de datos más pequeñas, backups crypt15 y archivos de claves de backup, reglas de auto-backup de Android y el content provider de migración, factory de SharedPreferences e inventario de claves, estructura de archivos y caché, archivos de log y telemetría, qué eliminan logout / unregister / reregister / la eliminación de cuenta

---

## 1. Qué se guarda y dónde

Todas las afirmaciones son análisis estático del APK decompilado y sus bibliotecas nativas incluidas. No se leyó ningún dato de dispositivo. Nivel: **found** = leído en código, manifest o cadenas nativas; **inferred** = deducido del código; **unknown** = no resuelto. Los nombres ofuscados son los que muestra JADX para 2.26.41.6 y cambian en cada build; no se volvieron a resolver para 2.27.2.2 (delta de 2.27.2.2: sección 17).

### 1.1 Mapa de almacenamiento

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

| Ubicación | Contenido | Sobrevive al auto-backup de Android |
|----------|---------|------------------------------|
| `databases/` | todos los archivos SQLite | no: todos los dominios están excluidos (8.1) |
| `shared_prefs/` | ajustes, flags, claves | no |
| `files/`, `cache/` | archivos de claves, cachés, logs | no |
| raíz externa `Backups/` | backup de chats cifrado (crypt15) | n/a: mecanismo de backup propio (7) |

### 1.2 Datos del motor (found)

| Hecho | Evidencia |
|------|----------|
| SQLite es el build incluido `io.requery.android.database.sqlite`, no el del framework | paquete en `java_src` |
| No hay SQLCipher: ni `PRAGMA key`, ni la cadena `sqlcipher` en ningún lugar de `java_src` | grep; los archivos de base de datos están en texto plano en reposo dentro del sandbox de la app |
| WAL habilitado para todos los helpers construidos sobre `AbstractC11350Yn` (`setWriteAheadLoggingEnabled(true)`) | `AbstractC11350Yn`; checkpoint vía `PRAGMA wal_checkpoint(FULL)` |
| msgstore se abre con `PRAGMA synchronous=NORMAL`, `cache_size` opcional (flag **20777**), `PRAGMA secure_delete=1` | `C06980Hc.onOpen`; el fallo al habilitar secure_delete se reporta como `db-integrity/enable-secure-delete/error/not-enabled` |
| `PRAGMA foreign_keys=ON` está activado para sync.db, paa.db, daily_metrics.db, no para msgstore.db | `AbstractC12530bK`, `AbstractC197088a3`, `AbstractC16650iN`; msgstore propaga en cascada mediante triggers (2.3) |

---

## 2. Bases de datos SQLite

### 2.1 Inventario

Los nombres de archivo son literales (`getDatabasePath(...)` / constructores de helper). El número de clases de tabla es la cantidad de clases de definición de tabla en el módulo DI que alimenta al helper (2.3).

| Archivo | Helper / módulo (2.26.41.6) | Versión / migración | Clases de tabla | Rol | Nivel |
|------|-----------------------------|---------------------|---------------|------|------|
| `msgstore.db` | `C06980Hc` (factory `C0HH`) | `user_version` de SQLite fijo en 1; huella del esquema en `props` (2.4) | 306 (factory `C1S0`) | mensajes, chats, JIDs, recibos, llamadas, newsletters, integridad, IA, TEE | found / atribución del conjunto inferred |
| `wa.db` | `C12650bW` | **95** (`creating contacts database version 95`; mismo literal en 2.27.2.2) | 88 (implementadores de `C8ZL`) | contactos, listas de bloqueo, perfiles de empresa, tokens de contacto de confianza, señales de integridad | found |
| `axolotl.db` | `C44861sL`, tablas `AbstractC11250Yd` | **40** (2.27.2.2: `0x28` en ambos helpers de axolotl) | 15 (dispositivo 49.6: 17, nuevas `pq_session_upgrade_device_state`, `stanza_sts`) | sesiones Signal, prekeys, sender keys, colas de stanzas | found |
| `sync.db` | `AbstractC12530bK` (helper `X.1sK`) | migraciones `ALTER` escalonadas hasta al menos v50; downgrade = reset | 10 | sincronización de app-state, history sync, mensajes entre pares | found, versión unknown |
| `status.db` | `C41891nD` | **2** (`StatusDbHelper creating status database version 2`; mismo literal en 2.27.2.2) | 29 (`AbstractC11620Zo`) | publicaciones de estado e interacciones | found |
| `backup.db` | `C44881sN` | **1** | `backups`, `backup_props` | contabilidad de backup; `backup_props` guarda `wa_db_schema_version` | found |
| `chatsettings.db` | `C11200Xy("chatsettings.db")` | unknown | `settings` (inferred) | mute, fijado, tono, fondo de pantalla, tema por chat | nombre found, tabla inferred |
| `stickers.db` | módulo `AbstractC149676Ty` | unknown | 18 (el módulo también registra `offloaded_media*`, `backups`, `backup_props`) | paquetes de stickers | found |
| `offloaded-media.db` | `CMN` (componente de backup) | unknown | `offloaded_media`, `offloaded_media_staging` (atribución inferred) | índice de medios descargados | found / inferred |
| `payments.db` | helper anónimo `C1S0`, `AbstractC22520tH` | **5** | `contacts`, `methods`, `receipts`, `tmp_transactions` | métodos de pago | found |
| `commerce.db` | `C27743C3e` | unknown | unknown | datos de comercio; tiene una variante de backup `commerce_backup.db` | nombre found |
| `companion_devices.db` | `C48701zE` | **27** (2.27.2.2: la constante `0x1b` sigue presente) | `devices` (+ otras) | dispositivos vinculados tal como los ve el primario | found |
| `paa.db` | `ManagedAccountDbHelper` (`AbstractC197088a3`) | migraciones V1 a V7 | `paa_connection`, `contact_metadata`, `group_metadata` | datos de cuenta administrada (cuenta aprobada por los padres) | found |
| `daily_metrics.db` | `AbstractC16650iN` | unknown | `poll_event_logging`, `poll_daily_participant`, `comments_event_logging`, `pnh_daily_event_logging`, `community_home_action_logging`, `snapl_payload` | contadores diarios de eventos | found |
| `qp_payload.db`, `location.db`, `fa_events.db`, `media.db`, `account_switcher.db` | getters de ruta (`C23985AVo`, `C33961Wh`) | unknown | unknown | promociones rápidas, ubicación en vivo, analítica federada, trabajos de medios (inferred), lista de cuentas | nombre found |
| `sqlite_vec.db` | `MessageEmbeddingsStore` | unknown | tablas de vectores (unknown) | embeddings de mensajes en el dispositivo; presente solo si está habilitado | found |
| `emojidictionary.db`, `hsmpacks.db`, `events.db` | `C8JP`, `C6UR` | unknown | unknown; `events.db` en un dispositivo 49.6 contiene `event`, `event_invitee`, `event_invitee_list`, `event_invite_link_token`, `event_creator_push_name`, `cover_image_url`, `props` (found, nuevo respecto al análisis de 2.26.41.6) | diccionario de emojis, paquetes de plantillas, eventos/invitaciones | nombre found; el literal `events.db` sigue en el smali de 2.27.2.2 |
| `wa-backup.db`, `msgstore.db-backup` | `CMN` / `C26042BNa`, `C0KE` | n/a | n/a | copias de seguridad locales de wa.db / msgstore | found |
| `migration_prefetcher.db`, `migration_import_metadata.db`, `migration_export_metadata.db` | `C23985AVo` | unknown | unknown | estado de transferencia de chats / migración de SO; `migration_prefetcher.db` es eliminado por `C28152CMi` | nombre found |
| `androidx.work.workdb` | WorkManager (`no_backup/`) | Room | estándar | cola de trabajos | inferred a partir de las clases de Room (`room_master_table`) |


(changed after 2.26.41.6: un pull de dispositivo 2.26.49.6 muestra 332 tablas de usuario en `msgstore.db`, +24 nuevas y ninguna eliminada respecto al volcado de 306 tablas, y 31 tablas existentes ganaron columnas, found; los nombres nuevos incluyen `ai_scheduled_task_info` y `call_spam_caller_state`, ambos aún literales smali en 2.27.2.2. Los conteos de tablas de 2.27.2.2 son `unknown`: no se leyó ninguna raíz de datos de 2.27.2.2. Otros conteos de 49.6: `wa.db` 107, `status.db` 33, `daily_metrics.db` 12, `stickers.db` 13.)
### 2.2 En qué base de datos están las tablas citadas en otros reports

| Tabla | Archivo de BD | Clase de tabla | Evidencia | Report |
|-------|---------|-------------|----------|--------|
| `wa_trusted_contacts`, `wa_trusted_contacts_send` | `wa.db` | `C23627AHs`, `C23628AHt` (`C8ZL`) | el helper de wa.db las recrea; se leen vía `C12810bn` del helper de wa.db | [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md) |
| `wa_biz_integrity_signals` | `wa.db` | `C53116Nmn` (`C8ZL`) | found | [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) 5.1 |
| `start_chat_trust_signals` | `wa.db` | `AI0` (`C8ZL`), trigger sobre `wa_contacts` | found | reporte de ban 5.2 |
| `integrity_chat_info` | `msgstore.db` | `C08970Ox`, trigger `chat_bd_for_integrity_chat_info_trigger` sobre `chat` | found, atribución por la FK a `chat` | reporte de ban 5.3 |
| `meta_ai_memory` | **`wa.db`** | `C23621AHm` (`C8ZL`) | found; columnas `memory_id`, `memory_content`, `bot_jid_row_id` | [WA_META_AI.md](WA_META_AI.md) |
| `bot_memory_metadata`, `bot_chat_info`, `ai_thread_info` | `msgstore.db` | `C08640Nq`, `C08610Nn`, `C0MO` | en el conjunto de 306 clases | reporte de Meta AI |

`meta_ai_memory` está en `wa.db`, no en `msgstore.db`: su clase implementa `C8ZL`, que solo itera el helper de wa.db (`C12650bW.onCreate` con `new C08050Lj("wa.db")`). `bot_jid_row_id` hace referencia a una fila `jid` de msgstore, por lo que la columna es una referencia débil entre bases de datos (inferred; no es posible una foreign key entre archivos).

### 2.3 Framework de tablas (cómo se definen los esquemas)

Las tablas no se escriben como cadenas SQL. Cada tabla es una clase que implementa `InterfaceC08060Lk` (en wa.db: la subinterfaz `C8ZL`) con tres hooks (found):

| Hook | Propósito |
|------|---------|
| `ASa(ctx, builder)` | declara columnas: builder `C08080Lm`, `.A02` = nombre, `.A00` = tipo `EnumC08100Lo` (`INTEGER`, `TEXT`, `REAL`, `BLOB`, `LONG`, ...), flags para primary key / not null / default |
| `ASX(ctx, builder)` | declara índices (`CRN`, `CRJ` = índice condicional) |
| `ASc(builder)` | declara triggers (`CRg`, `CRf`) |

- 422 clases implementan `InterfaceC08060Lk`, y 88 implementan además `C8ZL`. Se proveen en conjuntos DI; cada helper itera su propio conjunto (`C06980Hc.A03`, `C12650bW.onCreate`, `C44881sN`, `C41891nD`).
- Las eliminaciones en cascada son triggers, no foreign keys: `AbstractC08210Lz.A01` construye `CREATE TRIGGER <parent>_bd_for_<child>_trigger BEFORE DELETE ON <parent> BEGIN DELETE FROM <child> WHERE ...; END` (found; ejemplo: `message_add_on_reaction` se elimina cuando se van las filas de `message_add_on`).
- Las listas de columnas a continuación se extraen de `ASa` en el orden declarado. El decompilador omite algunas columnas construidas por el helper (la primera columna de algunas tablas, valores por defecto); esas se marcan como "(+ jid)" donde una query o un trigger prueba la columna. Los tipos se indican solo donde el código los declara.
- La atribución a la base de datos de las 306 clases de msgstore se hace por la factory DI `C1S0` (306 llamadas `new`, incluye `message`, `chat`, `jid`) y por los triggers de FK hacia `chat` / `message` / `jid` (inferred). Existen tablas con el mismo nombre en dos módulos (`status`, `status_attribution`, `mms_thumbnail_metadata`, `quick_promotion_payload`: msgstore y status.db o wa.db tienen cada uno su propia clase).

### 2.4 Versionado y migraciones

| BD | Estrategia (found) |
|----|------------------|
| `msgstore.db` | `onUpgrade` = `onCreate`; `setVersion(1)` siempre. La versión real es un hash guardado en la tabla `props`: `msgtore_db_schema_version` y `msgtore_db_schema_indexes_version` = `Arrays.hashCode` sobre una etiqueta literal `Consumer-<hex>` y `MessageSchemaConfig=1;isGlobalChatDbMigrated=<bool>[;includeNewsletterInteractionTable=true]` (`C06980Hc.A04`). Declarativo: las tablas e índices son `CREATE ... IF NOT EXISTS` a partir del conjunto de clases. Otras claves de `props`: `MessagesDBHelper_RestoredIndexesPending`, `MessagesDBHelper_CreateAsyncIndexesV2`, `..FailedAttempts` |
| `wa.db` | `onUpgrade` es un switch sobre la versión antigua de 3 a 94 que en su mayoría elimina tablas que luego se recrean; una versión antigua desconocida cae en `onCreate`; downgrade = `onCreate`. `wa_db_schema_version` se escribe con una etiqueta `ConsumerBeta-<hex>`. La pref `force_wadb_check` (startup_prefs) fuerza una reverificación. wa.db son datos reconstruibles (contactos, tokens, cachés) |
| `axolotl.db` | versionado (40); las variantes antiguas de DDL son visibles en `C44861sL` (p. ej. `identities` ganó `recipient_type`, `next_kyber_prekey_id`, `account_encryption_attestation_type`; `sessions` ganó `recipient_account_id`, `recipient_account_type`, `session_type`, `session_scope`; `sender_keys` ganó `bucket_id`) |
| `sync.db` | `ALTER TABLE ... ADD` escalonados (p. ej. `collection_versions.dirty_version`, `history_sync_companion.inline_payload`, `msg_history_sync.size_limit_bytes`); un downgrade o una versión desconocida llama a `sync-db-helper/reset`, que recrea las tablas, por lo que el app-state se resincroniza (inferred) |
| `status.db` | v2; fila `schema_version` de `key_value_store` |
| `paa.db` | `runMigrationV1`..`V7` (agrega columnas como `age_experience`, `snooze_status`, `common_groups_count`) |
| backups (`BD0`) | los metadatos de crypt15 todavía llevan flags "migration finished" por tabla (`message_main`, `receipt_user`, `jid_store`, ...), herencia de las antiguas migraciones de msgstore (7.2) |

---

## 3. msgstore.db: tablas y columnas clave

### 3.1 Familias de tablas (found, 306 clases)

| Familia | Tablas (ejemplos) |
|--------|-------------------|
| Identidad | `jid`, `jid_map`, `lid_chat_state`, `lid_display_name`, `jid_user_metadata`, `integrator_display_name` |
| Chat | `chat`, `chat_ephemeral`, `chat_encryption_classification`, `community_chat`, `broadcast_chat_details`, `thread_messages`, `thread_id`, `draft_message_reminder` |
| Núcleo de mensajes | `message`, `message_text`, `message_media`, `message_quoted*` (14), `message_edit_info`, `message_revoked`, `message_forwarded`, `message_mentions`, `message_link`, `message_future`, `message_orphan`, `message_send_count`, `message_view_once_media`, `message_ephemeral*` |
| Mensajes de sistema | `message_system` + alrededor de 35 tablas de detalle `message_system_*` (group, number_change, lid_change, username_change, device_change, privacy, ...) |
| Add-ons | `message_add_on` y `message_add_on_reaction`, `_poll_vote`, `_poll_vote_selected_option`, `_keep_in_chat`, `_pin_in_chat`, `_question_response`, `_event_response`, `_receipt_device`, `_receipt_coex`, `_status_*` |
| Recibos | `receipt_user`, `receipt_device`, `receipt_coex`, `receipt_orphaned`, `played_self_receipt`, `optimised_delivery_info` |
| Grupos | `group_participant_user`, `group_past_participant_user`, `group_participant_device`, `parent_group_participants`, `group_history_*`, `group_root_key_mapping`, `group_notification_version` |
| Dispositivos | `user_device`, `user_device_info`, `primary_device_version`, `agent_devices` |
| Medios | `media_hash_thumbnail`, `media_content`, `mms_metadata`, `mms_thumbnail_metadata`, `extended_media_data`, `message_media_map`, `message_streaming_sidecar`, `media_refs`, `message_thumbnail`, `audio_data`, `voice_data` |
| Llamadas | `call_log`, `call_log_participant_v2`, `joinable_call_log`, `missed_call_logs`, `bcall_session`, `call_link`, `scheduled_calls` |
| Newsletters | `newsletter`, `newsletter_message`, `newsletter_message_reaction`, `newsletter_admin_profile`, `newsletter_subscribers`, `newsletter_pinned_message`, `newsletter_interaction` |
| Encuestas / eventos / etiquetas | `message_poll`, `message_poll_option`, `poll_vote_*`, `event*`, `labels`, `labeled_jid`, `favorite`, `quick_replies*` |
| Pagos / comercio | `pay_transaction`, `payment_*`, `message_payment*`, `message_order`, `message_product`, `cart_item` |
| Integridad / reportes | `integrity_analysis_result`, `integrity_chat_info`, `integrity_input_feature`, `integrity_deleted_chat_*`, `message_quarantine`, `message_structure_analysis_result`, `reporting_info(_content)`, `scam_alert_events` |
| IA / TEE | `ai_thread_info`, `ai_rich_response_message_*`, `bot_*`, `agent_*`, `auth_agent_chat_metadata`, `tee_chat_request_table`, `tee_message_info_table`, `private_ai_*`, `embeddings_deletion_log` |

### 3.2 Identidad: jid, mapeo de LID

| Tabla | Columnas (orden declarado) | Notas |
|-------|--------------------------|-------|
| `jid` | `_id` (PK AUTOINCREMENT), `user`, `server`, `agent`, `device`, `type`, `raw_string` | índice único `jid_key_new_index` sobre (`user`,`server`,`agent`,`device`,`type`), único `jid_raw_string_index` sobre `raw_string`. `JidStore` (`C0W4`) escribe `jid.getType()` / `getRawString()`. Toda otra tabla referencia un JID mediante `*_jid_row_id` = `jid._id` |
| `jid_map` | `lid_row_id`, `jid_row_id`, `sort_id` | fila de LID a fila de JID de número de teléfono (superficie de migración de LID; trigger sobre `lid_row_id`) |
| `lid_chat_state` | `jid_row_id`, `is_pn_shared`, `pn_requested_ts`, `pnh_duplicate_lid_thread` (+ columnas solo con valor por defecto) | estado de compartición del número de teléfono por chat LID |
| `lid_display_name` | `lid_row_id`, `display_name`, `username` | el username mostrado para un contacto LID, ver [WA_USERNAME.md](WA_USERNAME.md) |

### 3.3 chat

`chat` (`C0OM`), 57 columnas declaradas. Índice único `chat_account_jid_row_id_unique_index` sobre `account_jid_row_id`.

| Grupo | Columnas |
|-------|---------|
| Clave | `_id`, `jid_row_id`, `account_jid_row_id` (cuenta propietaria; nuevo con multi-cuenta / LID), `chat_origin` |
| Visualización | `subject`, `created_timestamp`, `hidden`, `archived`, `sort_timestamp`, `group_type`, `group_member_count`, `is_contact`, `chat_lock` |
| Punteros a `message` | `display_message_row_id`, `last_message_row_id`, `last_read_message_row_id`, `last_read_receipt_sent_message_row_id`, `last_important_message_row_id`, `change_number_notified_message_row_id`, además de variantes `*_sort_id` y `last_message_reaction_row_id`, `last_seen_message_reaction_row_id` |
| Contadores de no leídos | `unseen_message_count`, `unseen_important_message_count`, `unseen_missed_calls_count`, `unseen_row_count`, `unseen_message_reaction_count`, `unseen_comment_message_count`, `unseen_earliest_message_received_time` |
| Efímero | `ephemeral_expiration`, `ephemeral_setting_timestamp`, `ephemeral_displayed_exemptions`, `ephemeral_disappearing_messages_initiator`, `ephemeral_after_read_duration` |
| Cripto / políticas | `plaintext_disabled`, `chat_encryption_state`, `limited_sharing`, `limited_sharing_setting_timestamp`, `growth_lock_level`, `growth_lock_expiration_ts`, `spam_detection`, `business_chat_state`, `participation_status`, `history_sync_progress`, `chat_props` |

### 3.4 message y sus satélites

`message` (`C09540Re`), 24 columnas; índice único `message_key_index` sobre (`chat_row_id`,`from_me`,`key_id`,`sender_jid_row_id`).

| Columna | Uso |
|--------|-----|
| `_id` | id de fila, referenciado como `message_row_id` en todas partes |
| `chat_row_id`, `sender_jid_row_id` | chat, remitente (`jid._id`) |
| `from_me`, `key_id` | parte de la clave del mensaje (id de stanza) |
| `status`, `broadcast`, `recipient_count`, `participant_hash` | estado de entrega y resumen del fan-out de grupo |
| `origination_flags`, `origin`, `view_mode`, `sort_id` | origen y orden |
| `timestamp`, `received_timestamp`, `receipt_server_timestamp`, `server_sts` | marcas de tiempo |
| `message_type`, `text_data`, `translated_text` | tipo y cuerpo de texto plano (el texto vive en la propia fila) |
| `starred`, `view_replies_thread_id` | flags |
| `lookup_tables`, `message_add_on_flags` | bitmasks que indican qué tablas satélite tienen filas (inferred a partir de los nombres y su uso) |

| Satélite | Columnas clave |
|-----------|-------------|
| `message_text` | `message_row_id`, `description`, `page_title`, `url`, `font_style`, `text_color`, `background_color`, `preview_type`, `invite_link_group_type`, `counter_abuse_token`, `link_end_index` |
| `message_quoted` | `message_row_id`, `chat_row_id`, `parent_message_chat_row_id`, `from_me`, `sender_jid_row_id`, `key_id`, `timestamp`, `message_type`, `text_data`, `quoted_source`, `quoted_type` |
| `message_edit_info` | `message_row_id`, `original_key_id`, `edited_timestamp`, `sender_timestamp` |
| `message_revoked` | `message_row_id`, `revoked_key_id`, `admin_jid_row_id`, `revoke_timestamp` |
| `message_ephemeral` | `message_row_id`, `duration`, `expire_timestamp`, `keep_in_chat`, `ephemeral_trigger`, `ephemeral_initiated_by_me`, `after_read_duration` |
| `message_secret` | `message_row_id` (+ la columna del secreto, omitida por el decompilador): secreto por mensaje para el cifrado de add-ons (inferred) |
| `message_future` | `message_row_id`, `version`, `data`, `future_message_type`, `future_proof_stanza`, `edit_version`, `message_stanza_data` (mensaje no soportado guardado para más tarde) |
| `message_orphan` | `chat_row_id`, `from_me`, `key_id`, `sender_jid_row_id`, `parent_*`, `orphan_message_data`, `orphan_message_type`, `orphan_message_reason` (hijo que llegó antes que su padre) |
| `message_quarantine` | `message_row_id`, `chat_row_id`, `timestamp`, `original_protobuf`, `serialized_stanza`, `protobuf_type` |
| `reporting_info` | `message_row_id`, `reporting_tag`, `stanza_id`, `send_timestamp`, `receive_timestamp`, `stanza_id_text`, `receive_flow`, `is_message_add_on` (ver [WA_REPORTING.md](WA_REPORTING.md)) |
| `message_send_count` | `message_row_id`, `send_count` |

### 3.5 Recibos, reacciones, add-ons

| Tabla | Columnas | Notas |
|-------|---------|-------|
| `receipt_user` | `_id`, `message_row_id`, `receipt_user_jid_row_id`, `receipt_timestamp`, `read_timestamp`, `played_timestamp` | por destinatario (1:1 y grupo) |
| `receipt_device` | `_id`, `message_row_id`, `receipt_device_jid_row_id`, `receipt_device_timestamp`, `primary_device_version` | por dispositivo del destinatario |
| `receipt_orphaned` | `_id`, `chat_row_id`, `from_me`, `key_id`, `receipt_device_jid_row_id`, `receipt_recipient_jid_row_id`, `status`, `timestamp` | recibo llegado antes que su mensaje |
| `message_add_on` | `_id`, `chat_row_id`, `from_me`, `key_id`, `sender_jid_row_id`, `parent_message_row_id`, `timestamp`, `status`, `message_add_on_type`, `received_timestamp`, `expiry_duration_in_secs`, `server_timestamp`, `expiry_timestamp`, `expiry_type` | una fila por reacción / voto / fijado / keep; la clave única es (`chat_row_id`,`key_id`,`from_me`) en la query de búsqueda |
| `message_add_on_reaction` | `message_add_on_row_id` (PK), `reaction`, `sender_timestamp` | índice parcial `message_add_on_reaction_empty_reaction_index` sobre `reaction = ''` (cadena vacía = reacción eliminada, inferred) |
| `message_poll` | `message_row_id`, `enc_key`, `selectable_options_count`, `invalid_state`, `poll_logging_id`, `poll_type`, `correct_option_id`, `content_type`, `hide_participant_names`, `end_time`, `allow_add_option` | |

`C09010Pb.A00` es el conjunto de columnas de add-on; `AbstractC41651mo.A01` selecciona el conjunto de columnas según el id de tipo de add-on: 56 = reacción (`C0PV`), 67 = voto de encuesta (`C0PT`), otros 68, 74, 79, 86, 93, 121, 122, 125 (found: el switch; su significado no fue rastreado).

### 3.6 Grupos y participantes

| Tabla | Columnas |
|-------|---------|
| `group_participant_user` | `_id`, `group_jid_row_id`, `user_jid_row_id`, `rank`, `pending`, `add_timestamp`, `label`, `join_method`, `group_history_send_state` |
| `group_past_participant_user` | `_id`, `group_jid_row_id`, `user_jid_row_id`, `is_leave`, `timestamp` |
| `group_participant_device` | `_id`, `group_participant_row_id`, `device_jid_row_id`, `sent_sender_key`, `sent_add_on_sender_key`, `sent_sender_key_bucket` (estado de distribución de sender-key por dispositivo) |
| `group_root_key_mapping` | `_id`, `group_jid_row_id`, `key_id`, `is_current` |
| `feature_key_store` | `_id`, `key_id`, `key_jid`, `key`, `key_type`, `creation_timestamp`, `expiry_timestamp` |

Los ajustes a nivel de grupo (solo admin, anuncio, efímero, aprobación de membresía, toggles de historial) están en **wa.db** `wa_group_admin_settings`, no aquí (4.3). Historial de grupo: [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md).

### 3.7 Dispositivos

| Tabla | Columnas |
|-------|---------|
| `user_device` | `_id`, `user_jid_row_id`, `device_jid_row_id`, `key_index` |
| `user_device_info` | `user_jid_row_id`, `raw_id`, `timestamp`, `expected_timestamp`, `expected_ts_last_device_job_ts`, `expected_timestamp_update_ts`, `account_encryption_type` (estado ADV por usuario) |

### 3.8 Medios, miniaturas, sidecar

| Tabla | Columnas | Nota |
|-------|---------|------|
| `message_media` | `message_row_id`, `chat_row_id`, `file_path`, `file_size`, `file_length`, `mime_type`, `media_name`, `media_key`, `media_key_timestamp`, `e2ee_media_key`, `file_hash`, `enc_file_hash`, `partial_media_hash`, `partial_media_enc_hash`, `original_file_hash`, `direct_path`, `message_url`, `metadata_url`, `media_duration`, `width`, `height`, `transferred`, `transcoded`, `is_offloaded`, `media_job_uuid`, `media_upload_handle`, `has_streaming_sidecar`, `media_caption`, `media_source_type`, `suspicious_content` | 55 columnas declaradas; `file_path` se guarda relativo a la raíz de medios (`C0KE.A0A` elimina el prefijo de raíz, found). Campos de subida / descarga: [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md) |
| `message_thumbnail` | `message_row_id`, `thumbnail` | bytes de la miniatura dentro de la BD |
| `message_streaming_sidecar` | `message_row_id`, `sidecar`, `chunk_lengths`, `timestamp` | sidecar de streaming (datos MAC por chunk para reproducción progresiva) en la BD, no como archivo |
| `media_hash_thumbnail` | `media_hash`, `thumbnail` | miniatura indexada por hash de contenido |
| `media_refs` | `_id`, `path`, `ref_count` | conteo de referencias por ruta de archivo |
| `mms_thumbnail_metadata` | `message_row_id`, `direct_path`, `media_key`, `media_key_timestamp`, `enc_thumb_hash`, `thumb_hash`, `thumb_width`, `thumb_height`, `transferred`, `micro_thumbnail`, `insert_timestamp`, `handle` | |
| `extended_media_data` | `row_id`, `type`, `external_url`, `direct_path`, `preview_path`, `file_path`, `file_hash`, `media_key`, `enc_file_hash`, `mime_type`, `display_type` | |
| `offloaded_media` (offloaded-media.db) | `file_path`, `content_hash`, `file_size`, `media_source`, `media_state`, `is_offloadable`, `latest_reference_timestamp`, `refetch_timestamp`, `file_key` | |

### 3.9 Llamadas

| Tabla | Columnas |
|-------|---------|
| `call_log` | `_id`, `jid_row_id`, `from_me`, `call_id`, `transaction_id`, `timestamp`, `video_call`, `duration`, `call_result`, `is_dnd_mode_on`, `bytes_transferred`, `group_jid_row_id`, `is_joinable_group_call`, `call_creator_device_jid_row_id`, `call_random_id`, `call_link_row_id`, `call_type`, `offer_silence_reason`, `scheduled_id`, `telecom_uuid`, `terminated_by_device_switch` |
| `call_log_participant_v2` | `_id`, `call_log_row_id`, `jid_row_id`, `call_result` |

Señalización de llamadas: [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md). Las tablas de newsletter (`newsletter`, `newsletter_message`, 45 y 17 columnas) solo se listan en 3.1.

### 3.10 Vistas y tablas de integridad / IA

Vistas creadas en `C06980Hc.A0C` (found): `available_message_view`, `deleted_messages_view`, `deleted_messages_ids_view`, `chat_view` (dos variantes, elegidas por `isGlobalChatDbMigrated`).

| Tabla | Columnas |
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

## 4. wa.db: contactos, listas de bloqueo, datos de confianza

### 4.1 Familias (found, 88 clases)

| Familia | Tablas |
|--------|--------|
| Contactos | `wa_contacts`, `wa_contact_details`, `wa_contacts_created_within_wa`, `wa_contacts_pending_operations`, `wa_contact_refresh_pending`, `wa_contact_refresh_patch_log`, `wa_contact_storage_usage`, `wa_address_book`, `wa_org_contacts`, `wa_orgs`, `system_contacts_version_table` |
| Listas de bloqueo / permitidos | `wa_block_list`, `wa_block_list_interop`, `wa_last_seen_block_list`, `wa_profile_photo_block_list`, `wa_about_block_list`, `wa_pix_block_list`, `wa_cover_photo_block_list`, `wa_status_view_allow_list`, `wa_status_view_black_list`, `wa_group_add_allow_list`, `wa_group_add_black_list`, `wa_stickers_allow_list`, `wa_profile_links_deny_list` |
| Empresa | `wa_biz_profiles` + 12 tablas de detalle `wa_biz_profiles_*` / `wa_biz_*`, `wa_vnames`, `wa_vnames_localized` |
| Grupos | `wa_group_admin_settings`, `wa_group_descriptions`, `group_membership_approval_requests`, `non_admin_group_membership_approval_requests`, `group_membership_count`, `group_membership_form_questions`, `group_relationship`, `subgroup_info`, `community_settings`, `member_suggested_groups_v2`, `group_suspension_appeal`, `group_non_wa_invites` |
| Confianza / integridad | `wa_trusted_contacts`, `wa_trusted_contacts_send`, `wa_biz_integrity_signals`, `wa_biz_integrity_chat_settings`, `start_chat_trust_signals`, `wa_contact_server_signals` |
| Configuración | `wa_props`, `wa_newsletter_props`, `wa_coex_properties`, `wa_ml_models`, `wa_last_entry_point`, `wa_logging_entry_point` |
| IA / bots | `meta_ai_memory`, `wa_bot_profiles`, `wa_bot_commands`, `wa_subscriptions` |
| Otras | `status_ranking(_global)`, `wa_chat_ranking_scores`, `wa_storage_monitoring_data/_jobs`, `inbound_/outbound_connection_requests`, `dismissed_*`, `quick_promotion_payload` |

### 4.2 wa_contacts

36 columnas (`Nn5`), con clave `jid` (TEXT, cadena JID cruda; un JID de teléfono o un JID `@lid`, no un id de fila `jid`):

`jid`, `is_whatsapp_user`, `status`, `status_timestamp`, `number`, `raw_contact_id`, `display_name`, `phone_type`, `phone_label`, `photo_ts`, `thumb_ts`, `photo_id_timestamp`, `given_name`, `family_name`, `wa_name`, `sort_name`, `nickname`, `company`, `title`, `status_autodownload_disabled`, `keep_timestamp`, `is_spam_reported`, `is_sidelist_synced`, `is_business_synced`, `disappearing_mode_duration`, `disappearing_mode_timestamp`, `disappearing_mode_support_disabled`, `history_sync_initial_phash`, `is_starred`, `is_wa_created_contact`, `sync_policy`, `status_emoji`, `is_contact_synced`, `is_reachable`, `external_user_state`, `fts_dirty_version`.

`wa_name` es el push name que el contacto configuró; `display_name` / `given_name` provienen de la agenda. Varias tablas satélite usan triggers `BEFORE DELETE ON wa_contacts` (p. ej. `start_chat_trust_signals_contact_delete`, `contact_bd_for_business_integrity_signals`).

### 4.3 Otras tablas de wa.db

| Tabla | Columnas |
|-------|---------|
| `wa_trusted_contacts` | (+ `jid`), `incoming_tc_token` BLOB, `incoming_tc_token_timestamp` LONG. Ver [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md) |
| `wa_trusted_contacts_send` | (+ `jid`), `sent_tc_token_timestamp` LONG, `real_issue_timestamp` LONG |
| `wa_biz_integrity_signals` | 17 columnas: `_id`, `jid`, `dhash`, `fb_linked_page_number_of_likes`, `ig_linked_page_number_of_followers`, `is_suspicious`, `join_date_ms`, `is_banned`, `phone_country_code`, `trust_tier`, `is_meta_verified`, `mv_friction_eligibility`, `integrity_tags`, `chat_row_id`, `last_sync_ts`, `hide_safety_tools_for_business`, `fmx_business_holdout_group`. Semántica completa en el reporte de ban 5.1 |
| `start_chat_trust_signals` | (+ `jid`), `is_sender_suspicious`, `is_sender_new_account`, `created_ts` REAL |
| `meta_ai_memory` | `memory_id` TEXT, `memory_content` TEXT, `bot_jid_row_id` INTEGER; índice `meta_ai_memory_memory_content_index` sobre `memory_content` |
| `wa_contact_server_signals` | `chat_jid`, `signal_type`, `value`, `update_ts` |
| `wa_group_admin_settings` | `jid`, `restrict_mode`, `announcement_group`, `no_frequently_forwarded`, `ephemeral_duration`, `creator_jid`, `is_suspended`, `group_state`, `require_membership_approval`, `member_add_mode`, `addressing_mode`, `history_enabled`, `group_history_toggle_mode`, `share_group_history_setting_mode`, `earliest_group_history_message_timestamp_ms`, `allow_member_labels`, ... (31 columnas) |
| `wa_storage_monitoring_data` | `db_name`, `table_name`, `table_size_bytes`, `index_size_bytes`, `table_unused_bytes`, `index_unused_bytes` (el cliente mide el tamaño de sus propias tablas; ver 10.3) |

---

## 5. axolotl.db (estado Signal)

DDL actual (últimas variantes en `C44861sL`, tablas registradas por `AbstractC11250Yd`; found). El material de claves se guarda en columnas BLOB `record`; no se documentan aquí bytes de clave.

| Tabla | Columnas | Rol |
|-------|---------|------|
| `identities` | `_id`, `recipient_id`, `recipient_type`, `device_id`, `registration_id`, `public_key`, `private_key`, `next_prekey_id`, `next_kyber_prekey_id`, `timestamp`, `account_encryption_attestation_type`, `mark_as_verified`, `mark_as_verified_action_seq`, ... | fila de identidad propia e identidades remotas (`recipient_type` separa cuentas de teléfono y LID) |
| `sessions` | `_id`, `device_id`, `record`, `timestamp`, `recipient_account_id`, `recipient_account_type`, `session_type`, `session_scope` | sesiones Double Ratchet |
| `prekeys` | `_id`, `prekey_id` UNIQUE, `sent_to_server`, `record`, `direct_distribution`, `upload_timestamp`, `key_type` | prekeys de un solo uso |
| `signed_prekeys` | `_id`, `prekey_id` UNIQUE, `timestamp`, `record`, `key_type` | |
| `kyber_prekeys` | `_id`, `prekey_id` UNIQUE, `sent_to_server`, `record`, `direct_distribution`, `upload_timestamp`, `last_resort_key` | prekeys post-cuánticas |
| `prekey_uploads` | `_id`, `upload_timestamp`, `key_type` | |
| `sender_keys` | `_id`, `group_id`, `device_id`, `record`, `timestamp`, `sender_account_id`, `sender_account_type`, `bucket_id` | sender keys de grupo |
| `message_base_key` | `_id`, `msg_key_remote_jid`, `msg_key_from_me`, `msg_key_id`, `recipient_id`, `recipient_type`, `device_id`, `last_alice_base_key`, `timestamp` | |
| `chat_stanza_queue`, `e2ee_stanza_queue`, `unordered_stanza_queue`, `preacks`, `stanza_sts` | `stanza_id`, `stanza_key` UNIQUE, `stanza_class`, `chat_jid`, `sender_jid`, `stanza_payload`, ... | persistencia de stanzas entrantes antes de descifrar |
| `fast_ratchet_sender_keys`, `pq_session_upgrade_device_state` (2.27.2.2: ambos nombres presentes como literales smali; presentes en un `axolotl.db` de dispositivo 49.6) | columnas no leídas | estado post-cuántico / fast-ratchet (nombres found; rol inferred a partir de los nombres) |

La capa Java del store de Signal es código al estilo `signal_protocol_store` sobre estas tablas. Las prefs de cripto a nivel de cuenta viven en `keystore.xml` y `wacrypto.xml` (8.3), no aquí. Ver 5.1 para el algoritmo de descifrado de `keystore.xml` y una migración tested de las filas de esta tabla hacia un estado de auth estilo Baileys.

#### 5.1 Descifrado de noiseKey de keystore.xml y migración de axolotl.db -> `creds` estilo Baileys (tested; acotado a WhatsApp 2.26.36.1, probado en vivo el 2026-09-16)

Cierra la brecha entre los nombres de clave found-only de 8.3 en `keystore.xml` y el esquema found-only de esta sección: el algoritmo de descifrado completo más una migración en vivo, a nivel de campo, hacia un estado de auth estilo Baileys, probada de extremo a extremo sobre los datos propios de una cuenta real registrada (archivos estáticos descifrados/reproducidos localmente, no interceptación de tráfico).

**Dos variantes de almacenamiento de `client_static_keypair_*`** (found):

| Clave de pref (`keystore.xml`) | Clase de respaldo | Protección | Descifrable offline |
|---|---|---|---|
| `client_static_keypair_enc` (tipo de arreglo `0`) | `C40291k6` | AES/GCM, clave desde AndroidKeyStore (`aes_auth_key`, ligada al TEE) | no, necesita extracción en el dispositivo |
| `client_static_keypair_pwd_enc` (tipo de arreglo `2`) | `C18270m9` (id DI 6159), parseado vía `C18240m6` -> `C18260m8` | basado en contraseña (PBKDF2 + AES-OFB) | sí |

`can_user_android_key_store=false` selecciona la variante tipo `2` (contraseña); esta es la variante que 8.3 ya nombra por clave pero no por algoritmo.

**Formato del arreglo tipo 2** `[2, ciphertext, iv, salt, suffix]` (campos de `C18260m8`, found):

| Índice | Campo (`C18260m8`) | Contenido | Longitud |
|---|---|---|---|
| **0** | `A00` | versión = 2 | - |
| **1** | `A02` | ciphertext | 64 B |
| **2** | `A03` | IV (OFB) | 16 B |
| **3** | `A04` | salt de PBKDF2 | 4 B |
| **4** | `A01` | sufijo de contraseña, se guarda como la cadena base64 cruda | 22 caracteres |

**Algoritmo de descifrado** (`C18270m9.A02`, tested):

```
password_bytes = UTF8( C0UI.A0X + suffix )
key             = PBKDF2-HMAC-SHA1(password_bytes, salt, iterations=16, dkLen=16)
plaintext       = AES-128-OFB-NoPadding(key, iv).decrypt(ciphertext)   # 64 bytes
noiseKey        = { private: plaintext[0:32], public: plaintext[32:64] }   // split per libsignal C40301k7.A01
```

`C0UI.A0X` es una constante embebida en la app, recuperada con XOR-18 sobre el `const-string` crudo en smali de `X/0UI.smali` (`C0UI.A00`). Es **específica de versión**: hay que reextraerla del APK que corresponde a la versión del propio data root, nunca reutilizar un valor de otro build.

**Verificación (tested, WhatsApp 2.26.36.1, 2026-09-16)**: descifrar la entrada real `keystore.xml` de una cuenta con el algoritmo anterior produjo un par de 32+32 bytes que pasa `X25519(private) == public` (autoconsistencia) y la verificación de clamp de Curve25519 (`private[0] & 7 == 0`) — confirmando tanto el algoritmo como el layout de bytes, no solo los nombres de clave que 8.3 ya lista.

**Mapeo de campos a `creds` de Baileys** (tested/found según se marca; para esta versión esto reemplaza la etiqueta "inferred" genérica de las filas superpuestas de la tabla de la sección 12):

| `creds.*` de Baileys | Fuente Android | Nivel |
|---|---|---|
| `noiseKey` | `client_static_keypair_pwd_enc` de `keystore.xml`, descifrado como se indicó arriba | tested |
| `signedIdentityKey` | `axolotl.db` `identities WHERE recipient_id=-1`: `public_key` (33 B, quitando el `05` inicial), `private_key` (32 B) | found |
| `registrationId` | misma fila, `registration_id` | found |
| `signedPreKey` | `axolotl.db` `signed_prekeys.record` (protobuf `SignedPreKeyRecordStructure` de libsignal, abajo) | found |
| `me.id` / `me.lid` | `files/me` + `com.whatsapp_preferences_light.xml` (`cc`, number, `self_lid`) | found |
| `routingInfo` | pref `routing_info` (base64) | found |
| server-static (default del handshake) | pref `server_static_public` | found |
| `registered` | - | se fija manualmente en true, sin fuente Android |
| `account`, `advSecretKey` | - | no se requieren para el login primario, ver abajo |

`files/key` (158 B, serializado en Java, magic `aced0005`) es la clave de backup de msgstore, no relacionada con el login — no forma parte de este mapeo.

**`signed_prekeys.record`** (protobuf `SignedPreKeyRecordStructure` de libsignal, ~148 B, found):

| Campo | Número | Tipo | Mapea a |
|---|---|---|---|
| id | **1** | uint32 | `keyId` de Baileys |
| publicKey | **2** | bytes(33) | `keyPair.public` (quitando el prefijo `05`) |
| privateKey | **3** | bytes(32) | `keyPair.private` |
| signature | **4** | bytes(64) | `signature` (sobre la clave pública con prefijo de 33 bytes) |
| timestamp | **5** | fixed64 LE | - |

**El login primario no necesita `account` ni `advSecretKey`** (found, a partir del propio `generateMobileNode` de Baileys en `validate-connection.js`, no del código Android): el `ClientPayload` mobile envía solo `userAgent`, metadata de conexión, `device:0`, `pushName` y `username = cc‖nationalNumber`. La verificación de `account`/`advSecretKey` (`configureSuccessfulPairing`) pertenece al vinculado de companion, un flujo de código separado. La autenticación es el handshake Noise más `noiseKey` y el número de teléfono, ambos derivables solo a partir del data root.

**Migración del estado Signal, `axolotl.db` -> key-store de Baileys** (tested):

| `axolotl.db` | Store de Baileys | Formato | Resultado |
|---|---|---|---|
| `sessions` | `session`, id = `<user>[_<domainType>].<device>` | idéntico byte a byte a la serialización de `SessionRecord`, carga con `haveOpenSession()=true` | tested: 13 sesiones migradas, todas cargaron abiertas |
| `prekeys` (`key_type=0`) | `pre-key`, id = `keyId` | protobuf a `{private(32), public(32, quitando 05)}` | tested: 2405 prekeys migradas |
| `sender_keys` | `sender-key` | Baileys guarda `JSON(SenderKeyRecord.serialize())`; `axolotl.db` guarda el registro crudo, necesita conversión | no migrado en esta prueba; los grupos se recuperan vía SKDM en su lugar |
| `identities` (filas de pares) | - | `isTrustedIdentity()` de Baileys siempre es true (TOFU) | no se necesita |

Mapeo de direcciones: `recipient_account_type` 0 = PN (`@s.whatsapp.net`, domainType 0), 1 = LID (`@lid`, domainType 1); el id de dirección Signal de Baileys es `<user>[_<domainType>].<device>`.

**Advertencia operacional**: iniciar sesión como *primario* de Baileys con claves extraídas de esta forma reutiliza la propia clave de auth del dispositivo Android fuera de la app que lo registró — exactamente el patrón que el sistema antiabuso de WhatsApp está diseñado para detectar. Hay que esperar un ban o un logout forzado del número; probado solo contra la cuenta propia del autor.

---

## 6. sync.db, companion_devices.db y las bases de datos más pequeñas

| BD | Tablas y columnas clave |
|----|------------------------|
| `sync.db` | `syncd_mutations` (`mutation_index` UNIQUE, `mutation_value` BLOB, `mutation_version`, `collection_name`, `are_dependencies_missing`, `mutation_mac`, `device_id`, `epoch`, `chat_jid`, `mutation_name`), `pending_mutations` (lo mismo más `operation`, `is_ready_to_sync`), `collection_versions` (`collection_name` PK, `version`, `lt_hash` BLOB, `dirty_version`), `crypto_info` (`device_id`, `epoch`, `key_data`, `timestamp`, `fingerprint`, `stale_timestamp`), `missing_keys`, `msg_history_sync`, `history_sync_companion`, `peer_messages`, `placeholder_retry_message`, `rmr_response_error`. Protocolo: [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md) |
| `companion_devices.db` | `devices`: `device_id`, `device_os`, `platform_type`, `last_active`, `login_time`, `logout_time`, `adv_key_index`, `full_sync_required`, `place_name`, `nickname`, ... Protocolo: [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) |
| `status.db` | `status`, `status_text`, `status_thumbnail`, `status_info`, `status_interactions`, `status_interactions_totals`, `status_seen_receipt`, `status_receipt_device`, `status_reply`, `status_send_part`, `status_privacy_custom_list`, `status_crossposting_v2/_v3`, ... además de `key_value_store` (`row_id`, `key`, `value`) |
| `backup.db` | `backups`, `backup_props` (`prop_name`, `prop_value`; fila `wa_db_schema_version`) |
| `chatsettings.db` | `settings`: `_id`, `jid`, `deleted`, `mute_end`, `muted_notifications`, `use_custom_notifications`, `message_tone`, `call_tone`, `status_muted`, `pinned`, `pinned_time`, `media_visibility`, `mute_reactions`, `wallpaper_*`, `auto_delete_media`, `transcription_locale`, `source_lang`, `target_lang`, `snooze_end_time`, `theme_id` (39 columnas) |
| `stickers.db` | `stickers` (`plain_file_hash`, `encrypted_file_hash`, `media_key`, `mime_type`, `sticker_pack_id`, `file_path`, `url`, `direct_path`, `emojis`, `is_lottie`, ...), `recent_stickers`, `starred_stickers`, `installed_sticker_packs`; `payments.db`: `methods` (`credential_id` PK, `country`, `issuer_name`, `type`, `balance_1000`), `contacts`, `receipts`, `tmp_transactions` |

---

## 7. Backups y crypt15

### 7.1 Archivos de backup locales

| Patrón de nombre (found, `AbstractC26994Bml`, `C29412Cpb`) | Contenido |
|--------------------------------------------------------|---------|
| `msgstore.db.crypt15`, `msgstore.db.crypt14` | backup completo de la base de datos de chats (regex `msgstore.db.crypt(\d+)`) |
| `msgstore-increment-<N>.db.crypt<V>` | backup incremental |
| `backup_settings.json.crypt<V>`, `status_backup.db.crypt<V>`, `commerce_backup.db.crypt<V>`, `chat_transfer_settings.json.crypt<V>` | ajustes, estado, comercio, ajustes de transferencia de chats |
| `stickers.db.crypt<V>`, `chatsettingsbackup.db`, `wa-backup.db` | backups de stickers / ajustes de chat / wa.db (nombres de componentes abajo) |

La raíz es `Backups/` bajo la raíz de medios externa (`C0KE.A02`; legado `Databases/`, `C0KE.A03`). La raíz se elige según la pref `external_storage_type` (el valor `scoped` se verifica en `C11160Xu.A07`; otros valores no se enumeran); `EnumC046905z` puede resolver a `getExternalMediaDirs()[0]`, `getExternalStorageDirectory()`, directorios externos específicos de la app o directorios internos. Las cuentas secundarias usan `<root>/accounts/<dirId>` para las rutas de `Media/WhatsApp ...` (`C0KE.A00`).

Componentes de backup (nombres `A0F` en las subclases de `CMN`, found): `stickers`, `stickers-db`, `wallpapers`, `payment-backgrounds-v2`, `chat-transfer`, `wa-db`, `commerce-db`, `status_db`, `offloaded-media.db`, `chatlock_backup`, `chat-settings`, `backup-settings`. `backup_prefs` guarda `<component>_backup_size` / `_backup_status` por componente (8.3).

Categorías de medios en la UI de backup (`EnumC26330BbW`, 17 valores): `CHAT_DB`, `SETTINGS`, `STATUS_DB`, `COMMERCE_DB`, `OTHER_DB`, `IMAGES`, `VIDEOS`, `AUDIO`, `VOICE_NOTES`, `VIDEO_NOTES`, `GIFS`, `DOCUMENTS`, `STICKERS`, `STICKER_PACKS`, `PROFILE_PHOTOS`, `EXCLUDED_STICKERS`, `OTHER`.

### 7.2 Prefijo de archivo crypt15 (found)

`EnumC26325BbR`: `UNENCRYPTED` 0, `CRYPT14` 14, `CRYPT15` 15 (un sufijo `.crypt` sin número es la forma antigua; `CKv` coincide con `.crypt`). El lector de crypt15 (`BN4.A09`) parsea un protobuf delimitado `BackupPrefix` (`BCE`) antes del ciphertext:

| Campo | Número | Tipo | Uso |
|-------|--------|------|-----|
| `key_type_deprecated` | **1** | enum | tipo de clave antiguo |
| `wa_provided_key_data` | **2** | bytes | datos de clave para claves provistas por el servidor |
| `e2ee_key_data` | **3** | message | datos de clave para el backup cifrado de extremo a extremo |
| `backup_metadata` | **4** | `BD0` | ver abajo |
| `passkey_encryption_metadata` | **5** | message | ruta de passkey (`parsePasskeyEncryptionMetadata`) |
| `key_type_new` | **6** | enum | tipo de clave actual |

Tipos de clave (`BdX`): `WA_PROVIDED` 0, `E2EE_DEPRECATED` 1, `E2EE_PASSWORD` 2, `E2EE_ENCRYPTION_KEY` 3, `E2EE_PASSKEY` 4.

Campos de `BackupMetadata` (`BD0`) (selección): `app_version` **1**, `device_model` **2**, `jid_suffix` **3**, `backup_version` **4**, `backup_export_file_size` **38**, `cleaned_db` **39**, `backup_encrypted_hash_salt` **40**, `backup_encrypted_hash` **41**, `identifier_type` **42**, `lid_suffix` **43**, `display_suffix` **44**, además de unos 30 booleanos `*_migration_finished` (números 5 a 35). Al restaurar, `EncBackupUtils` compara `jid_suffix` con el usuario registrado (`has-jid-user-mismatch`): un backup está ligado a la cuenta que lo creó.

El cifrado, el KDF y el layout del MAC del ciphertext no se leyeron aquí (unknown).

### 7.3 Material de claves de backup

| Archivo (en `files/`) | Contenido | Evidencia |
|--------------------------|---------|----------|
| `encrypted_backup.key` | clave raíz de 32 bytes del backup cifrado de extremo a extremo (`C29861Ep.A09`, se verifica longitud == 32); escrita por `A04(...)`, posiblemente envuelta por una clave de encapsulación de KeyStore (`failed to load or create KeyStore encapsulation key`) | found |
| `encrypted_backup.key_id` | identificador de clave | found |
| `password_data.key`, `passkey_data.key` | estado de las variantes de contraseña y passkey (los datos de passkey son JSON) | found |
| `vault_backup.key` | clave de vault de 32 bytes, generada con `C00L.A0H(32)` y se niega a sobrescribir un archivo ilegible (`vault backup key present but could not be read`) | found |
| `prf_derived_root_key.key`, `secret_code.key` | clave raíz derivada de PRF de passkey, clave de código secreto | nombre found, contenido unknown |
| `backup_token`, `foa_backup_token` | archivo de token (`CMc`, variante `foa_` para la cuenta del accounts-center) | found |

`AbstractC29801Ej` elimina juntos `encrypted_backup.key(_id)`, `password_data.key`, `passkey_data.key`, `vault_backup.key` (reinicio de claves).

### 7.4 Auto-backup de Android y el provider de migración (found)

| Elemento | Valor |
|------|-------|
| `android:allowBackup` | `true`, `fullBackupOnly=true`, backup agent `SystemBackupAgent` |
| `fullBackupContent` (`xml0003`) y `dataExtractionRules` (`xml0006`: cloud-backup y device-transfer) | excluyen **todos** los dominios (`root`, `file`, `database`, `sharedpref`, `external`, `device_*`). La plataforma no transfiere nada |
| `cross-platform-transfer platform="ios"` | declarado con el bundle id de iOS; la transferencia pasa por `OsMigrationAppDataService` (permiso `android.permission.BACKUP`) |
| `MigrationContentProvider` | exportado, `readPermission com.whatsapp.permission.MIGRATION_CONTENT_PROVIDER` (protectionLevel `signature`), `grantUriPermissions=false`. URIs: `msg_store`, `unencrypted_msg_store`, `wa_db`, `chat_setting_store`, `sticker_store`, `wallpaper`, `share_preferences`, `media`, `chat_lock_passcode`. `DirectMigrationContentProvider` usa el mismo permiso. El propósito (entrega a la app hermana del mismo firmante) es inferred |

---

## 8. SharedPreferences

### 8.1 Factory

`C00S` (SharedPreferencesFactory, `A04(C00G, name)`): devuelve una implementación propia sobre `<dataDir>/shared_prefs/<name>.xml` (wrapper de archivo `C052308r`; clases `C052408s` / `RRP`), recayendo en el `getSharedPreferences(name, 0)` del sistema si no se puede crear el directorio. No se verificó en el código si los bytes en disco son XML estándar de Android (solo la extensión del archivo lo sugiere).

| Hecho | Evidencia |
|------|----------|
| Conjuntos de nombres con manejo especial en `AbstractC051008e` (`A02`, `A03`: flags de característica de la implementación; `A00`, `A01`, `A04`: conjuntos acotados) | found; semántica de flags de `C00G(boolean,boolean,boolean)` unknown |
| El conjunto `A05` (`multi_account_metadata`, `group_history_usage`, `hatch_group_agent`, `hatch_group_agent_debug`, `smb_token_lockout_cooldown`) no debe crearse con esta factory: mensaje `Pref not allowed to instantiate using SharedPreferencesFactory, use MultiAccountSharedPreferencesFactory` | found |
| Los nombres de archivo principales derivan de `AbstractC051108f`: `com.whatsapp_preferences` y `com.whatsapp_preferences_light` | found |
| `SharedPreferencesUsageRepository` (`C052508t`) registra tiempos de carga por archivo de prefs (`load`, `load2`), omitiendo `ab-props`, `ab-props-back-up`, `ab-prechatd-props`, `ab-props-backup`, `dropped_wam_events`, `keystore` | found: telemetría sobre las propias prefs |
| `C09E` (clase dios deprecada de "Me" y prefs) envuelve `com.whatsapp_preferences_light` (`C1WL` caso 23); muchos wrappers pequeños (`C1DH`, `C56902Wq`, `C0G1`) son vistas de ese mismo archivo | found |
| `com.whatsapp_preferences` por defecto es el archivo plano de Android; `chatCounts` es un archivo separado (`RP5`) | found |

### 8.2 Archivos por área (nombres found en el código)

| Área | Archivos |
|------|------|
| Núcleo | `com.whatsapp_preferences`, `com.whatsapp_preferences_light`, `startup_prefs`, `reg_prefs`, `register_phone_prefs`, `registration.verifyphone.VerifyPhoneNumber`, `registration.app.phonenumberentry.RegisterPhone`, `registration.app.verifyphone.VerifyPhoneNumber`, `multi_account_metadata`, `account_linking_prefs`, `fb_credentials_prefs`, `fb_linked_account`, `accounts_center_registration_prefs` |
| Flags | `ab-props`, `ab-props-backup`, `ab-props-back-up`, `ab-prechatd-props`, `groupAbProps`, `network_resources_pref` |
| Cripto | `keystore`, `wacrypto`, `security_prefs`, `nc_prefs`, `chat_lock`, `migration_export`, `AccountDefenceLocalDataRepository_prefs` |
| Backup / sync | `backup_prefs`, `chat_transfer_prefs`, `syncd_prefs`, `contact_sync_prefs`, `device_capabilities`, `companion_mode_prefs` |
| Funcionalidades | `username_prefs`, `meta_ai_prefs`, `bonsai_prefs`, `paa_prefs`, `status_prefs`, `newsletter_prefs`, `voip_prefs`, `route_selector_prefs`, `interop_ui`, `interop_badge_prefs`, `avatar_prefs`, `bloks`, `privacy_disclosure_store`, `user_notice_prefs`, `tos_gating_prefs` |
| Telemetría | `critical_event_client_prefs`, `anr_shared_prefs`, `time_spent_prefs`, `dropped_wam_events`, `wam_prefs`, `chatCounts` |
| SDK de terceros | `com.google.android.gms.appid`, `com.google.firebase.messaging`, `WebViewChromiumPrefs` (del sistema) |

### 8.3 Claves importantes (todos los nombres de clave found en 2.26.41.6; valores no reproducidos)

| Archivo | Clave | Tipo / uso |
|------|-----|-----------|
| `startup_prefs` | `registration_state` | int; predicados de `C06810Gk`: 0/1 inicial, 3, 4, 5, 8 (flash verify), 12, 15, 17 (OTP por email), 20, 23 |
| | `startup_migrated_version` | int; objetivo **20** en 2.26.41.6, **21** en 2.27.2.2 (changed in 2.27.2.2: `WaStartupSharedPreferences` compara el valor almacenado con `0x15`; registra `upgrade from: N to: 21` y ejecuta la lista de migraciones por debajo del objetivo) |
| | `push_name` | nombre de visualización propio |
| | `force_db_check`, `force_wadb_check` | fuerza la verificación de integridad de msgstore / wa.db (se limpia en `C0HS.BoJ`, `C12650bW.onCreate`) |
| | `pending_repair_db_name`, `pending_repair_db_file_id`, `pending_repair_corruption_type`, `pending_repair_attempt_count`, `pending_repair_request_id`, `pending_repair_timestamp`, `pending_repair_gate_suppressed` | cola de reparación de base de datos |
| | `privacy_fingerprint_enabled`, `night_mode`, `client_server_time_diff` (leído por `C050708b`) | |
| `com.whatsapp_preferences_light` | `registration_jid`, `registration_lid`, `cc`, `ph`, `self_lid`, `registration_initialized_time`, `registration_success_time_ms`, `registration_wipe_info_timestamp`, `reg_attempts_verify_code` | identidad de esta instalación (se limpia en `RegistrationManager.A0I`) |
| | `adv_raw_id`, `adv_current_key_index`, `adv_timestamp_sec`, `phoneid_id`, `phoneid_timestamp` | estado de ADV / phone id |
| | `privacy_last_seen`, `privacy_profile_photo`, `privacy_status`, `privacy_online`, `read_receipts_enabled`, `privacy_token_batch_offset_sec` | ajustes de privacidad (`C18260lS`, `C09E.A0S()`) |
| | `md_messaging_enabled`, `last_login_time`, `last_daily_cron`, `next_randomized_daily_cron`, `nct_salt` | flag de multi-dispositivo, contabilidad de cron, salt de tctoken ([WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md)) |
| `backup_prefs` | `gdrive_state`, `backup_provider`, `backup_encryption_method`, `encrypted_backup_fleet_migration_state`, `encrypted_backup_num_attempts_remaining`, `google_restore_result`, `msg_restore_timestamp`, `last_seen_app_version`, `device_backup_integration_enabled`, `blocking_restore_in_progress`, `cloud_api_type`, `restore_second_verification_needed` | estado de backup y restauración (`C22090sX`) |
| `keystore` | `server_static_public`, `server_static_pq_public`, `client_static_keypair_pwd_enc`, `client_static_keypair_enc_success`, `can_user_android_key_store`, `remaining_auth_key_rotation_attempts` | claves estáticas Noise ([WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md), [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md)); algoritmo de descifrado de `client_static_keypair_pwd_enc` y mapeo a `creds` de Baileys: 5.1 |
| `wacrypto` | `signed_prekey_id_seed_migration_completed` | migración del seed de id de prekey de Signal |
| `ohai_key_config` (nombre de pref en `C53596Nzj`) | `public_key` y campos de configuración de clave | clave del gateway OHAI |
| `syncd_prefs` | `syncd_dirty`, `syncd_bootstrap_state`, `syncd_bootstrapped_mutations` (set), `mutation_counter` | bootstrap de sync de app-state |
| `companion_mode_prefs` | `previously_logged_out_from_primary` | estado de companion |
| `username_prefs` | `username_reservation_state`, `username_pin` | ver [WA_USERNAME.md](WA_USERNAME.md) |
| `route_selector_prefs` | `media_conn` | ruta de medios cacheada (lista de hosts y datos de auth; [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md)) |
| `ab-props` | claves de cadena numérica (códigos de configuración), `ab_props:sys:last_refresh_time`, `ab_props:sys:config_hash`, `ab_props:sys:last_version`; `com.whatsapp_preferences` guarda `ab_props:hash_v2` | caché de props AB; `ab-props-backup` es la copia anterior |
| `chatCounts` | contadores por chat, `thread_user_secret` (32 bytes aleatorios, en base64) | `WamThreadIdManager` hace HMAC de los ids de thread con ella; `RP5.A0w` la conserva a través de un reset |

---

## 9. Archivos, cachés y estructura de medios

### 9.1 `files/` interno (found salvo que se indique lo contrario)

| Ruta | Contenido |
|------|------|
| `me` | registro `Me` serializado en Java (`C9V.A01`, campos que incluyen `cc`, `number`); foto de perfil `me.jpg` / `me_old.jpg` |
| `rc2` | valor aleatorio de 160 bits cifrado con AES/OFB, generado en el primer uso para dos entradas de cadena (`K49.A0v`, `C00L.A0G`; inferred: código de país y número); el propósito es inferred (secreto de registro). Lo eliminan los runnables de wipe `RunnableC29329CoG`, `RunnableC46625KYz` |
| `backup_token`, `foa_backup_token`, `encrypted_backup.key*`, `vault_backup.key` | sección 7.3 |
| `invalid_numbers`, `login_failed`, `customTSValues`, `emoji` | archivos de estado pequeños (`IJU`, `C06850Go`); en el dispositivo 49.6 `customTSValues` y `emoji` estaban ausentes (found; el código los nombra, que los archivos se creen bajo demanda es inferred) |
| `statistics.json`, `network_statistics.json` | contadores de rx / tx (`C17B`, `C17J`; claves `statistics`, `bytes`, `timestamp`, `rx_data`, `tx_data`) |
| `Logs/` | archivos de log (10.1) |
| `decompressed/libs.spo/` (+ `.superpack_version`) | bibliotecas desempaquetadas en runtime por `C0EE`; **excluido de todo wipe**. Cantidad de bibliotecas: 84 `.so` en un dispositivo 49.6 (igual al conjunto distribuido); el APK 2.27.2.2 distribuye 89 (changed in 2.27.2.2: +`libar-bundle6`, `libar-bundle7`, `libavif_utils_wa`, `libdgw-tigon-service`, `libmlock`, `libtranscription_executorch`; -`libwa_sandboxed_gifimage`). Que el `libs.spo` en dispositivo de 2.27.2.2 sea igual al conjunto distribuido es `unknown` |
| `mobileconfig/` | `mc_overrides.json`, `id_name_mapping.json` (`C053409d`) y el store de configuración |
| `falco/`, `wam/` | motores de telemetría (10) |
| `Stickers/`, `Drafts/`, `GroupHistory/`, `Payment Backgrounds/`, `Wallpapers/`, `.trash/`, `biz_directory/`, `privacy_disclosure/<version>/`, `downloadable/`, `NetworkResource/`, `MNSResolverCache/`, `app_state/` | cachés de funcionalidades (`C0I1`, `C58398QKk`, `C27574Bxe`, `MNSStreamRuntime`, `C06110Cn`) |

Otros directorios privados nombrados por el switch de configuración de almacenamiento (`AbstractC13030c9`): `lib-compressed`, `app_secure_shared`, `app_sigquit`, `modules`, `app_optsvc_analytics`, `app_overtheair`, `app_qpl`, `app_light_prefs`, `cache/secure_shared`, `files/secure_shared`, `app_minidumps`, `app_fb-forker-tmp`.

### 9.2 `cache/` (found)

| Dir | Nota |
|-----|------|
| `thumb_decoded_cache` | disk LRU, **52428800 bytes (50 MiB)** (`C33000EZy`) |
| `webp_static_cache`, `stickers_cache`, `avatar-temporary`, `interop_image_cache`, `tigon_http_client`, `ML_MODEL`, `hatch_space_images`, `meta_ai_thread_photo_uploads` | cachés de imágenes / red / modelos |
| `Profile Pictures/` | acotado por cuenta (`C28025CFb.A01` devuelve el directorio de caché; `QLH` construye `Profile Pictures`) |

#### 9.2a `cache/watls-sessions` — caché de reanudación de sesión TLS 1.3 propio de WhatsApp (nuevo, found; acotado a 2.26.34.4, captura de dispositivo del 2026-08-28)

Un solo archivo; el **nombre de archivo mismo es la clave de la caché**: base64 de `<sni>#<port>#<tls-cipher-suite>`. Instancia observada: un host `media-*.cdn.whatsapp.net`, puerto `443`, cifrado `TLS_AES_128_GCM_SHA256` (TLS 1.3). "watls" = **WhatsApp TLS**.

Contenido del archivo (JSON): `{"sni", "port", "cipher", "psks": ["<base64>"]}`; 2.27.2.2 también lee y escribe un array `certs` de objetos `{type, data}` (changed in 2.27.2.2, found: la captura 2.26.34.4 no tiene la clave `certs`). `psks[0]` decodifica a un objeto Java serializado anidado; el único nombre de clase totalmente calificado encontrado en el análisis de 2.26.34.4 es `com.whatsapp.net.WatCache$WsPsk` — confirma que el mecanismo es código propio de WhatsApp (`com.whatsapp.net.*`), no código de la biblioteca de transporte compartida de Meta. (changed in 2.26.49.6/2.27.2.2: la clase PSK es `com.whatsapp.net.tls13.WtCachedPsk`, `serialVersionUID` 0x5084d15; no queda ninguna cadena `WatCache` en el smali de 2.27.2.2; el código de caché registra como `WtPersistentSessionCacheImpl/{readSession,putSession,removeSession,getCacheDir}`.)

Campos de `WsPsk` (found, a partir de constantes de cadena embebidas, 2.26.34.4): `sni`, `cipher`, `psk` (bytes crudos del secreto PSK), `certsIssuer`, `maxEarlyDataSize`, `ticketAgeAddend`, `ticketIssueTime`, `ticketLifetime`, `useTestTime` — el conjunto de campos de `NewSessionTicket` de RFC 8446 §4.6.1. Campos de `WtCachedPsk` (changed in 2.27.2.2, found, lista de campos smali): `sni`, `cipher`, `pskVal` (byte[]), `ticket` (byte[], nuevo), `certsID` (byte, reemplaza a `certsIssuer`), `maxEarlyDataSize`, `ticketAgeAdd`, `ticketIssuedTime`, `ticketLifetime`, `useTestTime`. Si cambiaron el nombre de archivo y el layout del contenido en disco es `unknown` (sin datos de dispositivo 2.27.2.2).

| Caché | Alcance | Respaldo |
|---|---|---|
| `cache/watls-sessions` (`WatCache$WsPsk`) | solo fetches TLS al CDN de medios de WhatsApp | clase propia de WhatsApp, `com.whatsapp.net` |
| `cache/tigon_http_client/mvfst_resumption_fizz`, `secure_tcp_resumption_fizz` | Tigon/QUIC (el stack HTTP/QUIC compartido de Meta) | biblioteca Fizz/mvfst, no específica de WhatsApp |

Dos cachés independientes de reanudación de sesión TLS corren en paralelo en el mismo cliente: el store propio del transporte compartido Tigon/Fizz de Meta, y este, específico de WhatsApp, para la ruta de fetch del CDN de medios. Ninguna parte anterior de este reporte cubrió el estado de reanudación de sesión TLS.

**Nivel**: found (captura 2.26.34.4; nombre de clase y campos releídos en el smali de 2.27.2.2, ver arriba) — esquema de nombre de archivo como clave, wrapper JSON, nombre de clase, nombres de campo, ambas instancias de caché. Los bytes crudos del secreto `psk` y el objeto decodificado completo no se transcribieron (material de clave en vivo); no probado de forma independiente.

### 9.3 Cuentas secundarias (found)

`getDir("account_switching")` (= `app_account_switching/`) guarda `active_account` (el id del directorio activo, `C00W`) y la lista de cuentas (`C25160AsA`). Los datos de una cuenta secundaria viven en `<dataDir>/accounts/<dirId>/{databases,files,cache}` (`C28025CFb`) y sus medios bajo `<root>/accounts/<dirId>`; la cuenta por defecto usa los directorios normales. `account_switcher.db` y las prefs multi-cuenta son compartidas.

### 9.4 Raíz de medios externa (found)

`<root>/Media/WhatsApp <Category>/` con categorías `Images`, `Video`, `Audio`, `Documents`, `Voice Notes`, `Video Notes`, `Animated Gifs`, `Stickers`, `Sticker Packs`, `Profile Photos`, `Backup Excluded Stickers` (`AbstractC26994Bml`), subcarpetas `Sent`, `Private`, `.Thumbs` (`*.prog.thumb.jpg`, `C0I1.A08`), `.Shared`, marcadores `.nomedia`. `message_media.file_path` guarda la parte posterior a la raíz.

---

## 10. Logs y telemetría guardados en el dispositivo

### 10.1 Logs (found)

| Archivo | Detalle |
|------|--------|
| `files/Logs/whatsapp.log`, `whatsapp.tmp` | log de texto, encabezado `==== logfile version=2.26.41.6 level=4 ====`; la rotación comprime a `.gz` con una fecha (`Log.rotate`, `AbstractC28128CKx.A00`). `C24971Ap6` recopila `Logs` junto con el directorio de la BD para exportación de soporte / reporte de errores |
| `app_minidumps/`, `<dir>/minidumps`, `crash_upload/` | dumps de crash nativos y el staging de subida (`C0FQ`, `JJ1`, `CKN`, `ExceptionsUploadService`) |
| `anr_report_<n>.dmp`, `anr_shared_prefs` | reportes de ANR (`C45432Jrw`) |
| `cache/qpl`, `app_qpl` | trazas de QuickPerformanceLogger |

### 10.2 Motores de telemetría

| Ruta | Motor | Evidencia |
|------|--------|----------|
| `files/wam/` | directorio de runtime de WAM pasado a `WAJContextInitWAMRuntime` (JNI) | `RunnableC29323CoA`; prefs `dropped_wam_events` y `wam_prefs` |
| `files/falco/` | logger de eventos en `libffsingletonmerged.so` | cadenas nativas abajo |
| `files/mobileconfig/` | store de Mobile Config | `C053409d` |

Archivo SQLite de Falco `FFLogger.sql` (ubicación inferred: Java crea `files/falco/`, el nombre de archivo es una cadena en la lib nativa): tablas presentes en las cadenas del esquema nativo (found): `event`, `buffer_event`, `upload` (`request_data`, `num_events`, `is_compressed`, `compression_method`), `claim` (`principal_subject_hash`, `claim`, `expires_at`), `collection_constraint`, `event_config` (`event_config_hash` UNIQUE, `event_name`, `sampling_rate`, `collection_constraint_ref`, `is_deidentified`), `checksum`, `amendment_outbox`, índice `event_0` sobre `event(requested_latency)`; `batch` se une por `identities_hash`. (corrected in the 2.27.2.2 refresh: `amendment_outbox` no es una tabla de `FFLogger.sql`. Es una cadena de un store de outbox separado de request-stream de bladerunner (`xplat/bladerunner/requeststream/outbox/SqliteAmendmentOutboxStore.cpp`, `rs_amendment_outbox`) en la misma lib nativa y está ausente de un `FFLogger.sql` de un dispositivo 49.6; si ese store persiste en un archivo es `unknown`. El `FFLogger.sql` de un dispositivo 49.6 tiene además SQLite user_version 18, columnas extra `device_timezone`, `device_utc_offset_sec`, `clock_offset_*` en `event`/`buffer_event`, e índices `event_1`, `event_2`. En 2.27.2.2 el conjunto de cadenas `CREATE`/`ALTER` de `libffsingletonmerged.so` (2,419,144 B) es idéntico al de 49.6, found.) `fflogger_health_counters.bin` guarda contadores de autoinstrumentación (`mobile_health_counters`). El lado Java solo crea el directorio.

#### 10.2a `files/lacrima/` — caché de flags de experimento Lacrima (nuevo, found; acotado a 2.26.34.4, captura de dispositivo del 2026-08-28)

Un segundo mecanismo de flags de experimento en el dispositivo, mucho más pequeño que `ab-props` (8.3), respaldado por código nativo (`decompressed/libs.spo/liblacrimajni.so`, 191 KB en la captura 2.26.34.4; 163,144 B en `Libs/` de 2.27.2.2, changed in 2.27.2.2) y archivos complementarios de nivel superior `lacrima_boot_count`, `lacrima_poison_flag`, `lacrima_divergence_count` (los dos últimos vistos como literales smali en 2.27.2.2, con variantes `.tmp`; found). El archivo se escribe de forma atómica mediante `experiments.bin.tmp` y, si falla el rename atómico, por escritura directa. En 2.27.2.2 un nuevo `libmlock.so` (42,048 B, found) respalda `MLockedFile.mlockBuffer/munlockBuffer`, y el código recurre a un archivo mapeado simple cuando falla la inicialización de mlock ("fija el buffer en RAM" es inferred a partir de los nombres).

`files/lacrima/experiments.bin` (59 B) + `experiments.bin.lock` (0 B, vacío). Layout de bytes (found, lectura completa del archivo, captura 2.26.34.4). **Lectura corregida (changed in 2.27.2.2, found: el lector de 2.27.2.2 comprueba el magic `0x4c455850`, exige el byte de versión 1, lee un `short` de cantidad y `short` de longitudes de nombre, valores tipados y un trailer CRC32, y elimina el archivo ante "CRC mismatch"; los bytes capturados encajan exactamente con este parseo):** la lectura anterior como u16 little-endian de los offsets 4-7 era errónea.

| Offset | Bytes | Significado |
|---|---|---|
| 0-3 | `"LEXP"` (ASCII) | magic (`0x4c455850`), probablemente "Lacrima EXPeriments" |
| 4 | `0x01` | versión de formato = 1 (un solo byte) |
| 5-6 | `0x0002` (u16 BE) | cantidad de entradas = 2 |
| 7-8 | `0x0012` (u16 BE) | longitud del nombre 18 |
| 9-26 | `"wa_lacrima_enabled"` | nombre del flag (18 B ASCII) |
| 27 | `0x00` | byte de tipo de valor (el lector admite valores byte / short / int / long; que el tipo `0` sea un valor de 1 byte es inferred a partir de este archivo) |
| 28 | `0x00` | valor (cero) |
| 29-30 | `0x0016` (u16 BE) | longitud del nombre 22 |
| 31-52 | `"wa_lacrima_keep_legacy"` | nombre del flag (22 B ASCII) |
| 53 | `0x00` | byte de tipo de valor |
| 54 | `0x00` | valor (cero) |
| 55-58 | `56 65 2f 5d` | trailer CRC32 (changed in 2.27.2.2: el lector verifica el checksum; la nota anterior de "no decodificados" queda superada; el rango de cobertura del CRC no se recalculó aquí) |

Ambos flags se leen como no configurados/deshabilitados en la cuenta capturada (todos los valores en cero). Distinto de `ab-props` (8.3): aquí un blob binario pequeño, con magic y por nombre, con 2 entradas, frente a miles de filas con código numérico allí; no se confirmó ninguna convención de nombres ni formato de wire compartido entre ambos.

**Nivel**: found (lectura completa del archivo de 59 bytes; layout contrastado con el smali de 2.27.2.2). Desconocido: el significado de cada código de tipo de valor (solo se observó el tipo `0`) y el rango de cobertura del CRC.

### 10.3 Automedición

`wa_storage_monitoring_data` / `_jobs` de wa.db (tamaños por tabla y bytes sin usar por `db_name`) y las estadísticas de carga de prefs (8.1) son telemetría que el cliente guarda sobre su propio almacenamiento. El pipeline de eventos WAM en sí está fuera del alcance aquí.

---

## 11. Qué se elimina, y cuándo

### 11.1 Operaciones

| Operación | Entrada (2.26.41.6) | Efecto |
|-----------|-------------------|--------|
| Eliminar cuenta / reinicio de datos locales | `C25007Aph.A0L` y luego `A02` (`removeDatabasesAndResetState`) | wipe local completo, 11.2 |
| Companion eliminado | `C25007Aph.A0M` (`deleteCompanionCleanup`) | `ActivityManager.clearApplicationUserData()` (fallback `pm clear <package>`, fallback a `A02`) |
| Volver a registrar | `RegistrationManager.A06` (`reregister reason=`) | limpia las prefs de registro y `me`, 11.3 |
| Desregistrar desde el dispositivo | `RegistrationManager.A0F` | detiene la conexión con `should_unregister=true`, elimina `me`, limpia el estado |
| Logout (primario, con multi-cuenta) | `LogoutManager` (`AccountLogoutMutation`, w:mex) | logout en el servidor, la cuenta queda marcada como deslogueada; los datos permanecen hasta que el usuario elimine la cuenta deslogueada (11.4). No se rastreó si el primer paso elimina algo localmente (unknown) |
| Eliminar cuenta deslogueada | `LogoutManager.removeLoggedOutAccountWithCleanup` | elimina la entrada de la cuenta, luego `deleteDefaultAccountDirectories` o `deleteSecondaryAccountDirectories`, luego el estado de backup de GMS |

### 11.2 Eliminación de cuenta (`C25007Aph.A02`, found)

| Objetivo | Acción |
|--------|--------|
| Stores en memoria, feature managers | se limpian; `last_contact_full_sync` = -1 |
| Bases de datos | eliminación propia de cada helper (`A0D`, `A0N`): msgstore vía `C0HC` (`msgstore-manager/deletedb/result`), wa.db (`deleteaccountconfirm/wa-db-delete-incomplete` es un error si quedan archivos), commerce, `emojidictionary`, store de paquetes de idioma, `MediaJobDataStore`, stores de history-sync, directorio de empresas (`files/biz_directory`) |
| `files/` | todas las entradas excepto `decompressed`; `Logs` se conserva cuando el flag `z` está activo (ruta de companion) |
| Raíz externa | `Backups/` se elimina y se recrea vacía, los archivos de `Databases/` se eliminan (`AbstractC28132CLd.A04`), solo si el estado del almacenamiento externo es usable |
| `com.whatsapp_preferences` | `clear()` y luego se reescribe `version` con `2.26.41.6` |
| `backup_prefs` | `clear()` pero se restauran `last_seen_app_version` y `device_backup_integration_enabled` |
| `chatCounts` | se eliminan todas las claves excepto `thread_user_secret` (`RP5.A0A`) |
| Otras prefs | `avatar_prefs`, los archivos de las pantallas de registro y VerifyPhone, el registro de companion (`registration_device_id`, `companion_registration_state` = 0), algunas prefs de funcionalidades |
| WebView | se eliminan cookies y web storage, también para perfiles nombrados cuando hay multi-perfil disponible |

### 11.3 Reregistro / desregistro (found)

`RegistrationManager.A0I` elimina `registration_jid`, `registration_lid`, `cc`, `ph` y `registration_wipe_info_timestamp`; `A0A` limpia las prefs de las dos pantallas de registro; el archivo `me` se elimina (`rm-me`).

### 11.4 Diálogo de chats deslogueados (`FilesDeletionUtility`)

Elimina la raíz externa del usuario deslogueado, `cacheDir`, todas las entradas de `filesDir` excepto `decompressed`, el directorio de archivos de la cuenta secundaria, y luego llama a la eliminación de los helpers de BD; un fallo al eliminar wa.db lanza una excepción y el diálogo reporta un error (`FilesDeletionUtility/deleteInternalFiles/wa-db-delete-incomplete`).

### 11.5 Eliminación de archivos multi-cuenta (`AccountSwitchingFileManager.deleteDefaultAccountDirectories`)

Para la cuenta por defecto: `shared_prefs` se elimina excepto una lista de permitidos; `databases` se elimina excepto `account_switcher.db` (y sus variantes de sufijo); los demás directorios se eliminan por completo.

---

## 12. Notas de Baileys (mapeo inferred)

Baileys guarda credenciales y un store con clave (`creds`, pre-key, session, sender-key, app-state-sync-key / -version, lid-mapping, device-list, tctoken). Las contrapartes conceptuales en Android (inferred; ningún código las vincula):

| Estado en Baileys | Almacenamiento en Android |
|---------------|-----------------|
| `session`, `pre-key`, signed pre-key | `axolotl.db` `sessions`, `prekeys`, `signed_prekeys` (+ `kyber_prekeys` en Android) |
| `sender-key`, `sender-key-memory` | `axolotl.db` `sender_keys`; distribución por dispositivo en `group_participant_device` de msgstore |
| clave / versión de sync de app-state | `sync.db` `crypto_info` (`key_data`, `epoch`), `collection_versions` (`lt_hash`) |
| mapeo de lid | `jid_map` de msgstore (+ `lid_display_name`) |
| lista de dispositivos | `user_device`, `user_device_info` de msgstore |
| `tctoken` | `wa_trusted_contacts(_send)` de wa.db |
| `creds.me`, registration id, ADV | `files/me`, prefs `adv_*`, fila `identities` |

Una sesión de Baileys no tiene equivalente de la tabla `message`; eliminar su estado de auth es la contraparte del wipe de la sección 11 y requiere un nuevo vinculado.

5.1 eleva las filas `noiseKey` / `signedIdentityKey` / `registrationId` / `signedPreKey` de arriba, y la migración de `session` / `pre-key`, de inferred a tested/found, con un algoritmo de descifrado verificado y una migración en vivo probada — acotado a WhatsApp 2.26.36.1, no reverificado contra 2.26.41.6.

---

## 13. Casos de error y detalles a tener en cuenta

| Síntoma | Causa | Solución / nota |
|---------|-------|-----------|
| `msgstore/upgrade version 1 to N` nunca aparece | el `user_version` de msgstore siempre es 1 | leer `props.msgtore_db_schema_version` para el estado real del esquema |
| msgstore "restored-db-not-indexed" / `RestoredIndexesPending` | BD restaurada desde un backup; los índices se crean de forma perezosa | claves `props` `MessagesDBHelper_*`; la ejecución se completa de forma asíncrona |
| `still-corrupt-after-repair`, `delete-superseded-by-new-repair` | la verificación de integridad falló (`C0HC.checkhealth`) | cola en `startup_prefs` `pending_repair_*`; `force_db_check` |
| wa.db queda vacío de repente tras una actualización | el switch de upgrade eliminó tablas (versiones 3 a 94) o cambió el hash del esquema | wa.db es reconstruible desde el servidor y la agenda de contactos |
| `deleteaccountconfirm/completion-blocked/wa-db-files-remain` | no se pudieron eliminar los archivos de wa.db | reintentar; el wipe se aborta con `Be5` |
| El restore rechaza un backup (`has-jid-user-mismatch`) | `BackupMetadata.jid_suffix` difiere de la cuenta | restaurar con el mismo número |
| `backup-file-crypt15/prefix null` | archivo vacío o no es crypt15 | verificar el prefijo delimitado (7.2) |
| `vault backup key present but could not be read` | `vault_backup.key` ilegible | el código se niega a generar un reemplazo para evitar sobrescribir un archivo recuperable |
| `Pref not allowed to instantiate using SharedPreferencesFactory` | pref solo-multicuenta creada con la factory incorrecta | usar `MultiAccountSharedPreferencesFactory` |
| Los datos de una cuenta deslogueada permanecen | el logout no elimina los datos de la cuenta (11.1) | eliminar la cuenta explícitamente |

---

## 14. Distinciones clave

| No confundir | Diferencia |
|----------------|-----------|
| `msgstore.db` vs `wa.db` | mensajes, chats y filas `jid` frente a contactos, listas de bloqueo, tokens de contacto de confianza, cachés de empresa e integridad; los id de fila de JID existen solo en msgstore, las claves de wa.db son cadenas JID crudas |
| `jid._id` vs JID crudo | las columnas `*_jid_row_id` son ids de fila de msgstore; las tablas `wa_*` usan `jid` TEXT |
| `user_version` de SQLite vs versión de esquema | msgstore siempre 1; wa.db 95; el esquema es un hash en `props` (msgstore) o una etiqueta (wa.db) |
| Auto-backup de Android vs backup de chats | el auto-backup excluye todo; el backup de chats es el propio archivo `crypt15` de la app en la raíz externa |
| Archivo crypt15 vs archivos de claves | el ciphertext está en `Backups/`; las claves en `files/*.key` (nunca en la misma carpeta) |
| `com.whatsapp_preferences` vs `_light` | prefs planas de Android (se limpian a una clave de versión) frente al archivo de implementación propia usado por `C09E` (identidad, privacidad, flags) |
| `ab-props` vs `wa_props` | códigos de experimento AB (prefs) frente a props de cuenta del servidor (tabla de wa.db) |
| Logout vs eliminación de cuenta | el logout marca la cuenta; la eliminación borra BDs, archivos, Backups, prefs (11) |
| Falco vs WAM | Falco es el logger de eventos SQLite en una lib nativa; `wam/` es el directorio de runtime de WAM; ambos son telemetría |
| Archivos de mods de terceros | bases de datos extra, logs de stanzas o diagnósticos de hooks no los crea la app original y no están cubiertos aquí |
---

## 15. Estructura y ciclo de vida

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

## 16. No cubierto y desconocido

| Tema | Estado |
|-------|--------|
| Atribución de BD por tabla para las 306 + 422 clases de tabla más allá de las verificadas | tamaños de conjuntos found; el mapeo de cada clase a su base de datos mediante el grafo DI no fue rastreado (inferred por FKs y nombres) |
| Tipos de columna, valores por defecto y NOT NULL para tablas construidas con funciones helper | el decompilador omite algunos; solo se listan los nombres |
| Las ~250 tablas restantes de msgstore, y las tablas restantes de wa.db y status.db | nombres listados por familia; columnas no extraídas |
| Formato del ciphertext de crypt15, KDF, MAC; contenido de los submensajes de `BackupPrefix` | unknown |
| Formato en disco XML estándar de la implementación propia de prefs | no verificado |
| Lista completa de claves de cada archivo de prefs (cientos de claves) | solo los archivos y claves nombrados en 8.3 |
| Significado de los flags de `C00G`, los ids de tipo de add-on, los valores de `registration_state` | parcialmente nombrados |
| Versiones de `sync.db`, `chatsettings.db`, `stickers.db`, `commerce.db`, `daily_metrics.db`, `location.db` | no resueltas |
| Propósito de `files/rc2`, `files/key` | `rc2` inferred; `key` no resuelto |
| Si el logout primario por sí solo elimina datos locales | no rastreado |
| Comportamiento en runtime, tamaños de archivo, contenido del WAL | solo análisis estático |


---

## 17. Delta de 2.27.2.2 y reverificación

Actualización frente a WhatsApp 2.27.2.2 (consumer; versionCode 270200200), solo estática, nada probado en vivo. Fuentes: las secciones de reverificación de `Protocols/local-storage-{schema,prefs,cache,telemetry}` del research archive (2026-12-30), un pull de estructura de un dispositivo 2.26.49.6 (solo nombres de archivos/tablas/columnas) y comprobaciones directas de smali/`strings` en el árbol apktool de 2.27.2.2. Los ids de clase de las secciones 1-16 son de 2.26.41.6 y rotan en cada build; no se volvieron a resolver. La cabecera del report se mantiene en 2.26.41.6: las tablas, listas de columnas e ids de clase de las secciones 2-4 y 6-7 no se releyeron frente a 2.27.2.2, por lo que cada afirmación afectada lleva una etiqueta en línea. No existe raíz de datos de 2.27.2.2, por lo que los conteos, tamaños y contenidos de directorios son `unknown` para este build.

### 17.1 Cambiado en 2.27.2.2 (o desde 2.26.41.6)

| Elemento | Report 2.26.41.6 | 2.27.2.2 / más reciente | Nivel |
|------|------------------|------------------|------|
| Objetivo de `startup_migrated_version` | 20 | 21 (comparación `0x15` en `WaStartupSharedPreferences`) | found |
| Clase PSK de reanudación TLS | `WatCache$WsPsk` (34.4) | `com.whatsapp.net.tls13.WtCachedPsk`; array `certs` añadido al JSON | found |
| Layout de `experiments.bin` | versión/cantidad u16 LE, bytes finales sin decodificar | byte de versión, cantidad y longitudes u16 BE, trailer CRC32 | found |
| Tamaño de `liblacrimajni.so` | 191 KB (34.4) | 163,144 B | found |
| Nuevo `libmlock.so` (42,048 B) | ausente | respalda `MLockedFile` para el archivo mapeado de Lacrima | found; propósito inferred |
| Bibliotecas nativas distribuidas | 79 (34.4) / 84 (49.6) | 89 | found |
| Sellos de sincronización de reloj de Falco (`libffsingletonmerged.so`, 2,419,144 B) | n/a | `clocksync.stamp.v2.{boot,tag}`, `stamp_hash_failed`, referencias a `javax/crypto/Mac` y `SecretKeySpec` eliminadas; añadidos `meta.bootidentity.v1.{boot_id,boot_start,process_id,tag}`, `stamp_boot_identity_mismatch`, `stamp_boot_start_outside_tolerance`, `stamp_taken_near_boot`, `setClockSyncInBackground`; añadidos los motivos `edge_transport_*` `_cancelled`, `_network_changed`, `_not_ready`, `_request_refused`, `_retry_refused`, `_timed_out`. Si la etiqueta del sello sigue siendo con clave es `unknown` | found (solo cadenas); interpretación unknown |
| Conteos de tablas de msgstore / otras | 306 clases | 332 tablas en un dispositivo 49.6 (+24, ninguna eliminada); `wa.db` 107, `status.db` 33, `axolotl.db` 17 | found (dispositivo 49.6) |
| `amendment_outbox` | listada como tabla de `FFLogger.sql` | store de outbox separado, ausente del `FFLogger.sql` del dispositivo 49.6 | found / persistencia unknown |
| Archivos nuevos o cambiados en un dispositivo 49.6 (no estaban en el análisis de 2.26.41.6) | n/a | `events.db`; entradas de `files/` `DATA_ServerControlledParametersManager.data.v1.com.whatsapp`, `SavedClientParameters.data.cs`, `dynamic_string_bundle.langpack`, `dynamic_string_bundle.adopted.langpack` (los literales `dynamic_string_bundle.langpack` están en el smali de 2.27.2.2), `encrypted_backup.key`, `password_data.key` (Java serializado); una segunda cuenta bajo `accounts/<id>/`; directorio de datos `mobileconfig` con una sola generación | found (dispositivo 49.6); layout 2.27.2.2 unknown |

### 17.2 Reverificado sin cambios en 2.27.2.2

| Afirmación | Evidencia (2.27.2.2) | Nivel |
|-------|---------------------|------|
| `wa.db` versión 95, `status.db` versión 2, `axolotl.db` versión 40, `companion_devices.db` versión 27 | literales y constantes de versión hallados en los helpers de DB | found |
| El opener de msgstore establece `PRAGMA synchronous=NORMAL` y `cache_size` desde el flag **20777** (`0x5129`); cadena `enable-secure-delete/error/not-enabled` presente | smali del helper de msgstore | found |
| Tamaño de `thumb_decoded_cache` 52428800 (50 MiB) | constante `0x3200000` junto al nombre de la caché | found |
| Nombres axolotl post-cuánticos (`kyber_prekeys`, `next_kyber_prekey_id`, `last_resort_key`, `direct_distribution`, `message_base_key`, `sender_keys`, `signed_prekeys`) | literales smali | found |
| Tablas de msgstore `group_root_key_mapping`, `feature_key_store`, `message_quarantine`, `tee_chat_request_table`, `tee_message_info_table`; claves de props `msgtore_db_schema_version`, `MessagesDBHelper_*` | literales smali | found |
| Nombres de archivos de backup/claves `encrypted_backup.key(_id)`, `password_data.key`, `vault_backup.key`, `prf_derived_root_key`, `secret_code.key`, `chat_transfer_settings.json`, `msgstore-increment-`; cadenas de error `has-jid-user-mismatch`, `backup-file-crypt15/prefix null` | literales smali | found |
| Claves de prefs `thread_user_secret`, `force_wadb_check`, `pending_repair_gate_suppressed`, `client_static_keypair_pwd_enc`, `signed_prekey_id_seed_migration_completed`, `previously_logged_out_from_primary`, `ohai_key_config`, `critical_event_client_prefs`, claves de `syncd_prefs`, campos `media_conn` de `route_selector_prefs` | literales smali (los literales de claves de syncd y ToS se movieron a otras clases, comportamiento sin cambios) | found |
| Nombres de rutas de wipe `deleteaccountconfirm`, `FilesDeletionUtility`, `removeLoggedOutAccountWithCleanup`, `account_switching`; literal de cabecera de log `==== logfile version=` | literales smali | found |
| `sqlite_vec.db`, `wa_storage_monitoring_data` | literales smali | found |
| `FFLogger.sql` / `fflogger_health_counters.bin` de Falco pertenecen a `libffsingletonmerged.so`; el conjunto de tablas de FFLogger no cambió frente a 49.6 | cadenas nativas | found |
| Los artefactos de estilo WAEnhancer (`wae_stanzas`, `com_waenhancer`, `Unobfuscator*`, `devtrace_logs`) no están en el APK stock | ausencia de las cadenas en el smali y los assets de 2.27.2.2 (solo ausencia) | found |

### 17.3 No reverificado para 2.27.2.2

Listas de columnas de las secciones 3, 4 y 6; los conteos de clases 306 / 422 / 88; los números de campo de `BackupPrefix` y `BackupMetadata` de 7.2 (los campos proto no tienen literales de cadena; el diff de proto de 2.27.2.2 no lista cambios de backup); la constante de descifrado de `keystore.xml` `C0UI.A0X` de 5.1 (específica de versión, probada solo en 2.26.36.1); los ids de clase de wipe de la sección 11; tamaños de archivo, contenido de `libs.spo` y contenido de directorios en una instalación 2.27.2.2.
