<!-- src-sha1: 030f7346d25d15c9a2e07bc5baa04567a7bc6ee4 -->
# WhatsApp Yerel Depolama — Full RE Report
**Sürüm:** 2.26.41.6 | **Tarih:** 2026-10-23
**Kapsam:** SQLite veritabanları (adlar, konum, motor, versiyonlama, tablo çerçevesi), msgstore.db ve wa.db'nin anahtar tabloları ve kolonları, axolotl.db, sync.db ve daha küçük veritabanları, crypt15 yedekleri ve yedek anahtar dosyaları, Android auto-backup kuralları ve migration content provider'ı, SharedPreferences factory'si ve anahtar envanteri, dosya ve cache düzeni, log ve telemetri dosyaları, logout / unregister / reregister / hesap silme işlemlerinin ne sildiği

---

## 1. Nerede ne saklanıyor

Tüm ifadeler decompile edilmiş APK'nın ve içine gömülü native kütüphanelerin statik analizine dayanır. Hiçbir cihaz verisi okunmadı. Seviye: **found** = kodda, manifestte veya native string'lerde okundu; **inferred** = koddan çıkarıldı; **unknown** = çözülemedi. Obfuscate edilmiş adlar JADX'in 2.26.41.6 için gösterdiği haliyledir ve her build'de değişir; 2.27.2.2 için yeniden çözülmediler (2.27.2.2 delta'sı: bölüm 17).

### 1.1 Depolama haritası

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

| Konum | İçerik | Android otomatik yedeklemesinde hayatta kalır mı |
|----------|---------|------------------------------|
| `databases/` | tüm SQLite dosyaları | hayır: her alan hariç tutulmuş (8.1) |
| `shared_prefs/` | ayarlar, flag'ler, anahtarlar | hayır |
| `files/`, `cache/` | anahtar dosyaları, cache'ler, loglar | hayır |
| harici kök `Backups/` | şifrelenmiş sohbet yedeği (crypt15) | yok: kendi yedekleme mekanizması (7) |

### 1.2 Motor gerçekleri (found)

| Gerçek | Kanıt |
|------|----------|
| SQLite, framework'ünki değil, gömülü `io.requery.android.database.sqlite` derlemesidir | `java_src` içindeki paket |
| SQLCipher yok: `java_src` içinde hiçbir yerde `PRAGMA key` veya `sqlcipher` dizesi yok | grep; veritabanı dosyaları uygulama sandbox'ı içinde beklerken düz metin (plaintext) halde |
| `AbstractC11350Yn` üzerine kurulu tüm helper'lar için WAL etkin (`setWriteAheadLoggingEnabled(true)`) | `AbstractC11350Yn`; `PRAGMA wal_checkpoint(FULL)` üzerinden checkpoint |
| msgstore `PRAGMA synchronous=NORMAL`, isteğe bağlı `cache_size` (flag **20777**) ve `PRAGMA secure_delete=1` ile açılır | `C06980Hc.onOpen`; secure_delete'in etkinleştirilememesi `db-integrity/enable-secure-delete/error/not-enabled` olarak raporlanır |
| `PRAGMA foreign_keys=ON`, sync.db, paa.db, daily_metrics.db için ayarlı, msgstore.db için değil | `AbstractC12530bK`, `AbstractC197088a3`, `AbstractC16650iN`; msgstore cascade'leri trigger'lar üzerinden yapar (2.3) |

---

## 2. SQLite veritabanları

### 2.1 Envanter

Dosya adları literal'dir (`getDatabasePath(...)` / helper constructor'ları). Tablo sayıları, helper'ı besleyen DI modülündeki tablo tanım sınıflarının sayısıdır (2.3).

| Dosya | Helper / modül (2.26.41.6) | Sürüm / migration | Tablo sınıfı | Rol | Seviye |
|------|-----------------------------|---------------------|---------------|------|------|
| `msgstore.db` | `C06980Hc` (factory `C0HH`) | SQLite `user_version` 1'de sabit; `props` içinde schema fingerprint (2.4) | 306 (factory `C1S0`) | mesajlar, sohbetler, JID'ler, receipt'ler, aramalar, newsletter'lar, integrity, AI, TEE | found / set ataması inferred |
| `wa.db` | `C12650bW` | **95** (`creating contacts database version 95`; 2.27.2.2'de aynı literal) | 88 (`C8ZL` uygulayıcıları) | kişiler, blocklist'ler, business profilleri, trusted-contact token'ları, integrity sinyalleri | found |
| `axolotl.db` | `C44861sL`, tablolar `AbstractC11250Yd` | **40** (2.27.2.2: her iki axolotl helper'ında `0x28`) | 15 (49.6 cihazı: 17, yeni `pq_session_upgrade_device_state`, `stanza_sts`) | Signal session'ları, prekey'ler, sender key'ler, stanza kuyrukları | found |
| `sync.db` | `AbstractC12530bK` (helper `X.1sK`) | aşamalı (stepwise) `ALTER` migration'ları en az v50'ye kadar; downgrade = reset | 10 | app-state sync, history sync, peer mesajları | found, sürüm unknown |
| `status.db` | `C41891nD` | **2** (`StatusDbHelper creating status database version 2`; 2.27.2.2'de aynı literal) | 29 (`AbstractC11620Zo`) | status gönderileri ve etkileşimleri | found |
| `backup.db` | `C44881sN` | **1** | `backups`, `backup_props` | yedek defter tutma; `backup_props`, `wa_db_schema_version`'ı tutar | found |
| `chatsettings.db` | `C11200Xy("chatsettings.db")` | unknown | `settings` (inferred) | sohbet başına mute, pin, ton, duvar kağıdı, tema | isim found, tablo inferred |
| `stickers.db` | modül `AbstractC149676Ty` | unknown | 18 (modül ayrıca `offloaded_media*`, `backups`, `backup_props`'u da kaydeder) | sticker paketleri | found |
| `offloaded-media.db` | `CMN` (backup bileşeni) | unknown | `offloaded_media`, `offloaded_media_staging` (atıf inferred) | offload edilmiş medya indeksi | found / inferred |
| `payments.db` | `C1S0` anonim helper, `AbstractC22520tH` | **5** | `contacts`, `methods`, `receipts`, `tmp_transactions` | ödeme yöntemleri | found |
| `commerce.db` | `C27743C3e` | unknown | unknown | commerce verisi; bir yedek varyantı var: `commerce_backup.db` | isim found |
| `companion_devices.db` | `C48701zE` | **27** (2.27.2.2: `0x1b` sabiti hâlâ mevcut) | `devices` (+ diğerleri) | primary'den görüldüğü haliyle bağlı cihazlar | found |
| `paa.db` | `ManagedAccountDbHelper` (`AbstractC197088a3`) | migration'lar V1'den V7'ye | `paa_connection`, `contact_metadata`, `group_metadata` | managed-account (ebeveyn onaylı hesap) verisi | found |
| `daily_metrics.db` | `AbstractC16650iN` | unknown | `poll_event_logging`, `poll_daily_participant`, `comments_event_logging`, `pnh_daily_event_logging`, `community_home_action_logging`, `snapl_payload` | günlük olay sayaçları | found |
| `qp_payload.db`, `location.db`, `fa_events.db`, `media.db`, `account_switcher.db` | path getter'ları (`C23985AVo`, `C33961Wh`) | unknown | unknown | quick promotion'lar, canlı konum, federated analytics, medya işleri (inferred), hesap listesi | isim found |
| `sqlite_vec.db` | `MessageEmbeddingsStore` | unknown | vektör tabloları (unknown) | cihaz üstü mesaj embedding'leri; yalnızca etkinleştirilmişse var | found |
| `emojidictionary.db`, `hsmpacks.db`, `events.db` | `C8JP`, `C6UR` | unknown | unknown; 49.6 cihazındaki `events.db` `event`, `event_invitee`, `event_invitee_list`, `event_invite_link_token`, `event_creator_push_name`, `cover_image_url`, `props` tutar (found, 2.26.41.6 taramasına göre yeni) | emoji sözlüğü, şablon paketleri, event'ler/davetler | isim found; `events.db` literal'i 2.27.2.2 smali'sinde hâlâ var |
| `wa-backup.db`, `msgstore.db-backup` | `CMN` / `C26042BNa`, `C0KE` | n/a | n/a | wa.db / msgstore'un yerel güvenlik kopyaları | found |
| `migration_prefetcher.db`, `migration_import_metadata.db`, `migration_export_metadata.db` | `C23985AVo` | unknown | unknown | chat-transfer / OS migration durumu; `migration_prefetcher.db`, `C28152CMi` tarafından silinir | isim found |
| `androidx.work.workdb` | WorkManager (`no_backup/`) | Room | standart | iş kuyruğu (job queue) | Room sınıflarından inferred (`room_master_table`) |

(2.26.41.6'dan sonra değişti: bir 2.26.49.6 cihaz pull'u 332 `msgstore.db` kullanıcı tablosu gösterir, 306 tablolu dump'a göre +24 yeni ve hiçbiri kaldırılmamış, ve 31 mevcut tablo kolon kazanmış, found; yeni adlar arasında `ai_scheduled_task_info` ve `call_spam_caller_state` var, ikisi de 2.27.2.2'de hâlâ smali literal'idir. 2.27.2.2 tablo sayıları `unknown`: hiçbir 2.27.2.2 data root'u okunmadı. Diğer 49.6 sayıları: `wa.db` 107, `status.db` 33, `daily_metrics.db` 12, `stickers.db` 13.)

### 2.2 Hangi DB, diğer raporlarda atıf edilen tabloları tutuyor

| Tablo | DB dosyası | Tablo sınıfı | Kanıt | Rapor |
|-------|---------|-------------|----------|--------|
| `wa_trusted_contacts`, `wa_trusted_contacts_send` | `wa.db` | `C23627AHs`, `C23628AHt` (`C8ZL`) | wa.db helper'ı bunları yeniden oluşturur; wa.db helper'ının `C12810bn`'si üzerinden okunur | [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md) |
| `wa_biz_integrity_signals` | `wa.db` | `C53116Nmn` (`C8ZL`) | found | [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) 5.1 |
| `start_chat_trust_signals` | `wa.db` | `AI0` (`C8ZL`), `wa_contacts` üzerinde trigger | found | ban raporu 5.2 |
| `integrity_chat_info` | `msgstore.db` | `C08970Ox`, `chat` üzerinde trigger `chat_bd_for_integrity_chat_info_trigger` | found, `chat`'e FK ile atıf | ban raporu 5.3 |
| `meta_ai_memory` | **`wa.db`** | `C23621AHm` (`C8ZL`) | found; kolonlar `memory_id`, `memory_content`, `bot_jid_row_id` | [WA_META_AI.md](WA_META_AI.md) |
| `bot_memory_metadata`, `bot_chat_info`, `ai_thread_info` | `msgstore.db` | `C08640Nq`, `C08610Nn`, `C0MO` | 306'lık sette | Meta AI raporu |

`meta_ai_memory`, `msgstore.db`'de değil `wa.db`'dedir: sınıfı `C8ZL`'i implemente eder, bunu yalnızca wa.db helper'ı dolaşır (`C12650bW.onCreate`, `new C08050Lj("wa.db")` ile). `bot_jid_row_id`, msgstore'un bir `jid` satırına referans verir, yani bu kolon veritabanları arası bir soft referanstır (inferred; dosyalar arası foreign key mümkün değildir).

### 2.3 Tablo çerçevesi (schema'lar nasıl tanımlanıyor)

Tablolar SQL string'leri olarak yazılmaz. Her tablo, üç hook'a sahip `InterfaceC08060Lk`'yı (wa.db'de alt-arayüz `C8ZL`) implemente eden bir sınıftır (found):

| Hook | Amaç |
|------|------|
| `ASa(ctx, builder)` | kolonları bildirir: `C08080Lm` builder, `.A02` = isim, `.A00` = `EnumC08100Lo` tipi (`INTEGER`, `TEXT`, `REAL`, `BLOB`, `LONG`, ...), primary key / not null / default için flag'ler |
| `ASX(ctx, builder)` | indeksleri bildirir (`CRN`, `CRJ` = koşullu indeks) |
| `ASc(builder)` | trigger'ları bildirir (`CRg`, `CRf`) |

- `InterfaceC08060Lk`'yı implemente eden 422 sınıf, buna ek olarak `C8ZL`'yi implemente eden 88 sınıf var. Bunlar DI setlerinde sağlanır; her helper kendi setini dolaşır (`C06980Hc.A03`, `C12650bW.onCreate`, `C44881sN`, `C41891nD`).
- Cascade silmeler foreign key değil, trigger'dır: `AbstractC08210Lz.A01`, `CREATE TRIGGER <parent>_bd_for_<child>_trigger BEFORE DELETE ON <parent> BEGIN DELETE FROM <child> WHERE ...; END` kurar (found; örnek: `message_add_on` satırları gidince `message_add_on_reaction` silinir).
- Aşağıdaki kolon listeleri, `ASa`'dan bildirilen sırayla çıkarılmıştır. Decompiler, helper tarafından oluşturulan bazı kolonları (bazı tabloların ilk kolonu, default değerler) atlar; bunlar bir sorgu veya trigger kolonu kanıtladığında "(+ jid)" olarak işaretlenmiştir. Tipler yalnızca kodda belirtildiğinde verilmiştir.
- 306 msgstore sınıfının DB ataması, DI factory `C1S0` üzerinden (306 `new` çağrısı, `message`, `chat`, `jid` dahil) ve `chat` / `message` / `jid`'e olan FK trigger'ları üzerinden yapılır (inferred). İki modülde aynı isme sahip tablolar var (`status`, `status_attribution`, `mms_thumbnail_metadata`, `quick_promotion_payload`: msgstore ve status.db veya wa.db'nin her birinde ayrı bir sınıf var).

### 2.4 Versiyonlama ve migration'lar

| DB | Strateji (found) |
|----|------------------|
| `msgstore.db` | `onUpgrade` = `onCreate`; `setVersion(1)` her zaman. Gerçek sürüm, `props` tablosunda tutulan bir hash'tir: `msgtore_db_schema_version` ve `msgtore_db_schema_indexes_version`, literal bir `Consumer-<hex>` etiketi ve `MessageSchemaConfig=1;isGlobalChatDbMigrated=<bool>[;includeNewsletterInteractionTable=true]` üzerinden `Arrays.hashCode`'dur (`C06980Hc.A04`). Deklaratiftir: tablolar ve indeksler, sınıf setinden `CREATE ... IF NOT EXISTS` ile gelir. Diğer `props` anahtarları: `MessagesDBHelper_RestoredIndexesPending`, `MessagesDBHelper_CreateAsyncIndexesV2`, `..FailedAttempts` |
| `wa.db` | `onUpgrade`, eski sürüm 3'ten 94'e kadar bir switch'tir, çoğunlukla tabloları düşürür ve sonra yeniden oluşturur; bilinmeyen eski sürüm `onCreate`'e düşer; downgrade = `onCreate`. `wa_db_schema_version`, bir `ConsumerBeta-<hex>` etiketiyle yazılır. Pref `force_wadb_check` (startup_prefs) yeniden kontrolü zorlar. wa.db yeniden inşa edilebilir veridir (kişiler, token'lar, cache'ler) |
| `axolotl.db` | versiyonlu (40); eski DDL varyantları `C44861sL`'de görülebilir (örn. `identities`, `recipient_type`, `next_kyber_prekey_id`, `account_encryption_attestation_type` kazandı; `sessions`, `recipient_account_id`, `recipient_account_type`, `session_type`, `session_scope` kazandı; `sender_keys`, `bucket_id` kazandı) |
| `sync.db` | aşamalı `ALTER TABLE ... ADD` (örn. `collection_versions.dirty_version`, `history_sync_companion.inline_payload`, `msg_history_sync.size_limit_bytes`); downgrade veya bilinmeyen sürüm, tabloları yeniden oluşturan `sync-db-helper/reset`'i çağırır, yani app state yeniden senkronize edilir (inferred) |
| `status.db` | v2; `key_value_store` satırı `schema_version` |
| `paa.db` | `runMigrationV1`..`V7` (`age_experience`, `snooze_status`, `common_groups_count` gibi kolonlar ekler) |
| yedekler (`BD0`) | crypt15 metadata'sı hâlâ tablo başına "migration finished" flag'lerini taşır (`message_main`, `receipt_user`, `jid_store`, ...), bu eski msgstore migration'larının geçmişidir (7.2) |

---

## 3. msgstore.db: anahtar tablolar ve kolonlar

### 3.1 Tablo aileleri (found, 306 sınıf)

| Aile | Tablolar (örnekler) |
|--------|-------------------|
| Identity | `jid`, `jid_map`, `lid_chat_state`, `lid_display_name`, `jid_user_metadata`, `integrator_display_name` |
| Chat | `chat`, `chat_ephemeral`, `chat_encryption_classification`, `community_chat`, `broadcast_chat_details`, `thread_messages`, `thread_id`, `draft_message_reminder` |
| Message core | `message`, `message_text`, `message_media`, `message_quoted*` (14), `message_edit_info`, `message_revoked`, `message_forwarded`, `message_mentions`, `message_link`, `message_future`, `message_orphan`, `message_send_count`, `message_view_once_media`, `message_ephemeral*` |
| System messages | `message_system` + yaklaşık 35 `message_system_*` detay tablosu (group, number_change, lid_change, username_change, device_change, privacy, ...) |
| Add-on'lar | `message_add_on` ve `message_add_on_reaction`, `_poll_vote`, `_poll_vote_selected_option`, `_keep_in_chat`, `_pin_in_chat`, `_question_response`, `_event_response`, `_receipt_device`, `_receipt_coex`, `_status_*` |
| Receipt'ler | `receipt_user`, `receipt_device`, `receipt_coex`, `receipt_orphaned`, `played_self_receipt`, `optimised_delivery_info` |
| Gruplar | `group_participant_user`, `group_past_participant_user`, `group_participant_device`, `parent_group_participants`, `group_history_*`, `group_root_key_mapping`, `group_notification_version` |
| Cihazlar | `user_device`, `user_device_info`, `primary_device_version`, `agent_devices` |
| Medya | `media_hash_thumbnail`, `media_content`, `mms_metadata`, `mms_thumbnail_metadata`, `extended_media_data`, `message_media_map`, `message_streaming_sidecar`, `media_refs`, `message_thumbnail`, `audio_data`, `voice_data` |
| Aramalar | `call_log`, `call_log_participant_v2`, `joinable_call_log`, `missed_call_logs`, `bcall_session`, `call_link`, `scheduled_calls` |
| Newsletter'lar | `newsletter`, `newsletter_message`, `newsletter_message_reaction`, `newsletter_admin_profile`, `newsletter_subscribers`, `newsletter_pinned_message`, `newsletter_interaction` |
| Poll / event / etiketler | `message_poll`, `message_poll_option`, `poll_vote_*`, `event*`, `labels`, `labeled_jid`, `favorite`, `quick_replies*` |
| Ödeme / commerce | `pay_transaction`, `payment_*`, `message_payment*`, `message_order`, `message_product`, `cart_item` |
| Integrity / raporlama | `integrity_analysis_result`, `integrity_chat_info`, `integrity_input_feature`, `integrity_deleted_chat_*`, `message_quarantine`, `message_structure_analysis_result`, `reporting_info(_content)`, `scam_alert_events` |
| AI / TEE | `ai_thread_info`, `ai_rich_response_message_*`, `bot_*`, `agent_*`, `auth_agent_chat_metadata`, `tee_chat_request_table`, `tee_message_info_table`, `private_ai_*`, `embeddings_deletion_log` |

### 3.2 Identity: jid, LID eşlemesi

| Tablo | Kolonlar (bildirilen sıra) | Notlar |
|-------|--------------------------|-------|
| `jid` | `_id` (PK AUTOINCREMENT), `user`, `server`, `agent`, `device`, `type`, `raw_string` | (`user`,`server`,`agent`,`device`,`type`) üzerinde unique indeks `jid_key_new_index`, `raw_string` üzerinde unique `jid_raw_string_index`. `JidStore` (`C0W4`), `jid.getType()` / `getRawString()`'i yazar. Diğer her tablo bir JID'e `*_jid_row_id` = `jid._id` ile referans verir |
| `jid_map` | `lid_row_id`, `jid_row_id`, `sort_id` | LID satırından telefon-numarası JID satırına (LID migration yüzeyi; `lid_row_id` üzerinde trigger) |
| `lid_chat_state` | `jid_row_id`, `is_pn_shared`, `pn_requested_ts`, `pnh_duplicate_lid_thread` (+ sadece-default kolonlar) | LID sohbeti başına telefon-numarası paylaşım durumu |
| `lid_display_name` | `lid_row_id`, `display_name`, `username` | bir LID kişisi için gösterilen kullanıcı adı, bkz. [WA_USERNAME.md](WA_USERNAME.md) |

### 3.3 chat

`chat` (`C0OM`), 57 bildirilmiş kolon. `account_jid_row_id` üzerinde unique indeks `chat_account_jid_row_id_unique_index`.

| Grup | Kolonlar |
|-------|---------|
| Key | `_id`, `jid_row_id`, `account_jid_row_id` (sahip hesap; multi-account / LID ile yeni), `chat_origin` |
| Görünüm | `subject`, `created_timestamp`, `hidden`, `archived`, `sort_timestamp`, `group_type`, `group_member_count`, `is_contact`, `chat_lock` |
| `message`'a işaretçiler | `display_message_row_id`, `last_message_row_id`, `last_read_message_row_id`, `last_read_receipt_sent_message_row_id`, `last_important_message_row_id`, `change_number_notified_message_row_id`, ayrıca `*_sort_id` varyantları ve `last_message_reaction_row_id`, `last_seen_message_reaction_row_id` |
| Okunmamış sayaçları | `unseen_message_count`, `unseen_important_message_count`, `unseen_missed_calls_count`, `unseen_row_count`, `unseen_message_reaction_count`, `unseen_comment_message_count`, `unseen_earliest_message_received_time` |
| Ephemeral | `ephemeral_expiration`, `ephemeral_setting_timestamp`, `ephemeral_displayed_exemptions`, `ephemeral_disappearing_messages_initiator`, `ephemeral_after_read_duration` |
| Kripto / politika | `plaintext_disabled`, `chat_encryption_state`, `limited_sharing`, `limited_sharing_setting_timestamp`, `growth_lock_level`, `growth_lock_expiration_ts`, `spam_detection`, `business_chat_state`, `participation_status`, `history_sync_progress`, `chat_props` |

### 3.4 message ve uyduları

`message` (`C09540Re`), 24 kolon; (`chat_row_id`,`from_me`,`key_id`,`sender_jid_row_id`) üzerinde unique indeks `message_key_index`.

| Kolon | Kullanım |
|--------|-----|
| `_id` | satır id, her yerde `message_row_id` olarak referans verilir |
| `chat_row_id`, `sender_jid_row_id` | sohbet, gönderen (`jid._id`) |
| `from_me`, `key_id` | mesaj anahtarının parçası (stanza id) |
| `status`, `broadcast`, `recipient_count`, `participant_hash` | teslim durumu ve grup fan-out özeti |
| `origination_flags`, `origin`, `view_mode`, `sort_id` | köken ve sıralama |
| `timestamp`, `received_timestamp`, `receipt_server_timestamp`, `server_sts` | zamanlar |
| `message_type`, `text_data`, `translated_text` | tip ve düz metin gövde (metin satırın kendisinde yaşar) |
| `starred`, `view_replies_thread_id` | flag'ler |
| `lookup_tables`, `message_add_on_flags` | hangi uydu tabloların satır tuttuğunu söyleyen bitmask'lar (isimlerden ve kullanımdan inferred) |

| Uydu | Anahtar kolonlar |
|-----------|-------------|
| `message_text` | `message_row_id`, `description`, `page_title`, `url`, `font_style`, `text_color`, `background_color`, `preview_type`, `invite_link_group_type`, `counter_abuse_token`, `link_end_index` |
| `message_quoted` | `message_row_id`, `chat_row_id`, `parent_message_chat_row_id`, `from_me`, `sender_jid_row_id`, `key_id`, `timestamp`, `message_type`, `text_data`, `quoted_source`, `quoted_type` |
| `message_edit_info` | `message_row_id`, `original_key_id`, `edited_timestamp`, `sender_timestamp` |
| `message_revoked` | `message_row_id`, `revoked_key_id`, `admin_jid_row_id`, `revoke_timestamp` |
| `message_ephemeral` | `message_row_id`, `duration`, `expire_timestamp`, `keep_in_chat`, `ephemeral_trigger`, `ephemeral_initiated_by_me`, `after_read_duration` |
| `message_secret` | `message_row_id` (+ decompiler tarafından atlanan secret kolonu): add-on şifrelemesi için mesaj başına secret (inferred) |
| `message_future` | `message_row_id`, `version`, `data`, `future_message_type`, `future_proof_stanza`, `edit_version`, `message_stanza_data` (daha sonra için tutulan desteklenmeyen mesaj) |
| `message_orphan` | `chat_row_id`, `from_me`, `key_id`, `sender_jid_row_id`, `parent_*`, `orphan_message_data`, `orphan_message_type`, `orphan_message_reason` (ebeveyninden önce gelen çocuk) |
| `message_quarantine` | `message_row_id`, `chat_row_id`, `timestamp`, `original_protobuf`, `serialized_stanza`, `protobuf_type` |
| `reporting_info` | `message_row_id`, `reporting_tag`, `stanza_id`, `send_timestamp`, `receive_timestamp`, `stanza_id_text`, `receive_flow`, `is_message_add_on` (bkz. [WA_REPORTING.md](WA_REPORTING.md)) |
| `message_send_count` | `message_row_id`, `send_count` |

### 3.5 Receipt'ler, reaksiyonlar, add-on'lar

| Tablo | Kolonlar | Notlar |
|-------|---------|-------|
| `receipt_user` | `_id`, `message_row_id`, `receipt_user_jid_row_id`, `receipt_timestamp`, `read_timestamp`, `played_timestamp` | alıcı başına (1:1 ve grup) |
| `receipt_device` | `_id`, `message_row_id`, `receipt_device_jid_row_id`, `receipt_device_timestamp`, `primary_device_version` | alıcı cihazı başına |
| `receipt_orphaned` | `_id`, `chat_row_id`, `from_me`, `key_id`, `receipt_device_jid_row_id`, `receipt_recipient_jid_row_id`, `status`, `timestamp` | mesajından önce gelen receipt |
| `message_add_on` | `_id`, `chat_row_id`, `from_me`, `key_id`, `sender_jid_row_id`, `parent_message_row_id`, `timestamp`, `status`, `message_add_on_type`, `received_timestamp`, `expiry_duration_in_secs`, `server_timestamp`, `expiry_timestamp`, `expiry_type` | reaksiyon / oy / pin / keep başına bir satır; lookup sorgusunda unique key (`chat_row_id`,`key_id`,`from_me`)'dir |
| `message_add_on_reaction` | `message_add_on_row_id` (PK), `reaction`, `sender_timestamp` | `reaction = ''` üzerinde partial indeks `message_add_on_reaction_empty_reaction_index` (boş string = kaldırılmış reaksiyon, inferred) |
| `message_poll` | `message_row_id`, `enc_key`, `selectable_options_count`, `invalid_state`, `poll_logging_id`, `poll_type`, `correct_option_id`, `content_type`, `hide_participant_names`, `end_time`, `allow_add_option` | |

`C09010Pb.A00`, add-on kolon setidir; `AbstractC41651mo.A01`, kolon setini add-on tip id'sine göre seçer: 56 = reaksiyon (`C0PV`), 67 = poll vote (`C0PT`), diğerleri 68, 74, 79, 86, 93, 121, 122, 125 (found: switch; anlamları izlenmedi).

### 3.6 Gruplar ve katılımcılar

| Tablo | Kolonlar |
|-------|---------|
| `group_participant_user` | `_id`, `group_jid_row_id`, `user_jid_row_id`, `rank`, `pending`, `add_timestamp`, `label`, `join_method`, `group_history_send_state` |
| `group_past_participant_user` | `_id`, `group_jid_row_id`, `user_jid_row_id`, `is_leave`, `timestamp` |
| `group_participant_device` | `_id`, `group_participant_row_id`, `device_jid_row_id`, `sent_sender_key`, `sent_add_on_sender_key`, `sent_sender_key_bucket` (cihaz başına sender-key dağıtım durumu) |
| `group_root_key_mapping` | `_id`, `group_jid_row_id`, `key_id`, `is_current` |
| `feature_key_store` | `_id`, `key_id`, `key_jid`, `key`, `key_type`, `creation_timestamp`, `expiry_timestamp` |

Grup seviyesindeki ayarlar (sadece admin, duyuru, ephemeral, üyelik onayı, history toggle'ları) burada değil **wa.db**'nin `wa_group_admin_settings`'indedir (4.3). Grup geçmişi: [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md).

### 3.7 Cihazlar

| Tablo | Kolonlar |
|-------|---------|
| `user_device` | `_id`, `user_jid_row_id`, `device_jid_row_id`, `key_index` |
| `user_device_info` | `user_jid_row_id`, `raw_id`, `timestamp`, `expected_timestamp`, `expected_ts_last_device_job_ts`, `expected_timestamp_update_ts`, `account_encryption_type` (kullanıcı başına ADV durumu) |

### 3.8 Medya, thumbnail'lar, sidecar

| Tablo | Kolonlar | Not |
|-------|---------|------|
| `message_media` | `message_row_id`, `chat_row_id`, `file_path`, `file_size`, `file_length`, `mime_type`, `media_name`, `media_key`, `media_key_timestamp`, `e2ee_media_key`, `file_hash`, `enc_file_hash`, `partial_media_hash`, `partial_media_enc_hash`, `original_file_hash`, `direct_path`, `message_url`, `metadata_url`, `media_duration`, `width`, `height`, `transferred`, `transcoded`, `is_offloaded`, `media_job_uuid`, `media_upload_handle`, `has_streaming_sidecar`, `media_caption`, `media_source_type`, `suspicious_content` | 55 bildirilmiş kolon; `file_path`, medya kökü göre relatif olarak saklanır (`C0KE.A0A`, kök prefix'ini siler, found). Upload / download alanları: [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md) |
| `message_thumbnail` | `message_row_id`, `thumbnail` | thumbnail byte'ları DB içinde |
| `message_streaming_sidecar` | `message_row_id`, `sidecar`, `chunk_lengths`, `timestamp` | progresif oynatma için streaming sidecar (chunk MAC verisi), bir dosya olarak değil DB içinde |
| `media_hash_thumbnail` | `media_hash`, `thumbnail` | içerik hash'ine göre anahtarlanmış thumbnail |
| `media_refs` | `_id`, `path`, `ref_count` | dosya yolu başına referans sayısı |
| `mms_thumbnail_metadata` | `message_row_id`, `direct_path`, `media_key`, `media_key_timestamp`, `enc_thumb_hash`, `thumb_hash`, `thumb_width`, `thumb_height`, `transferred`, `micro_thumbnail`, `insert_timestamp`, `handle` | |
| `extended_media_data` | `row_id`, `type`, `external_url`, `direct_path`, `preview_path`, `file_path`, `file_hash`, `media_key`, `enc_file_hash`, `mime_type`, `display_type` | |
| `offloaded_media` (offloaded-media.db) | `file_path`, `content_hash`, `file_size`, `media_source`, `media_state`, `is_offloadable`, `latest_reference_timestamp`, `refetch_timestamp`, `file_key` | |

### 3.9 Aramalar

| Tablo | Kolonlar |
|-------|---------|
| `call_log` | `_id`, `jid_row_id`, `from_me`, `call_id`, `transaction_id`, `timestamp`, `video_call`, `duration`, `call_result`, `is_dnd_mode_on`, `bytes_transferred`, `group_jid_row_id`, `is_joinable_group_call`, `call_creator_device_jid_row_id`, `call_random_id`, `call_link_row_id`, `call_type`, `offer_silence_reason`, `scheduled_id`, `telecom_uuid`, `terminated_by_device_switch` |
| `call_log_participant_v2` | `_id`, `call_log_row_id`, `jid_row_id`, `call_result` |

Call signaling: [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md). Newsletter tabloları (`newsletter`, `newsletter_message`, 45 ve 17 kolon), yalnızca 3.1'de listelenmiştir.

### 3.10 View'lar ve integrity / AI tabloları

`C06980Hc.A0C`'de (found) oluşturulan view'lar: `available_message_view`, `deleted_messages_view`, `deleted_messages_ids_view`, `chat_view` (`isGlobalChatDbMigrated`'e göre seçilen iki varyant).

| Tablo | Kolonlar |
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

## 4. wa.db: kişiler, blocklist'ler, trust verisi

### 4.1 Aileler (found, 88 sınıf)

| Aile | Tablolar |
|--------|--------|
| Kişiler | `wa_contacts`, `wa_contact_details`, `wa_contacts_created_within_wa`, `wa_contacts_pending_operations`, `wa_contact_refresh_pending`, `wa_contact_refresh_patch_log`, `wa_contact_storage_usage`, `wa_address_book`, `wa_org_contacts`, `wa_orgs`, `system_contacts_version_table` |
| Blocklist'ler / allowlist'ler | `wa_block_list`, `wa_block_list_interop`, `wa_last_seen_block_list`, `wa_profile_photo_block_list`, `wa_about_block_list`, `wa_pix_block_list`, `wa_cover_photo_block_list`, `wa_status_view_allow_list`, `wa_status_view_black_list`, `wa_group_add_allow_list`, `wa_group_add_black_list`, `wa_stickers_allow_list`, `wa_profile_links_deny_list` |
| Business | `wa_biz_profiles` + 12 `wa_biz_profiles_*` / `wa_biz_*` detay tablosu, `wa_vnames`, `wa_vnames_localized` |
| Gruplar | `wa_group_admin_settings`, `wa_group_descriptions`, `group_membership_approval_requests`, `non_admin_group_membership_approval_requests`, `group_membership_count`, `group_membership_form_questions`, `group_relationship`, `subgroup_info`, `community_settings`, `member_suggested_groups_v2`, `group_suspension_appeal`, `group_non_wa_invites` |
| Trust / integrity | `wa_trusted_contacts`, `wa_trusted_contacts_send`, `wa_biz_integrity_signals`, `wa_biz_integrity_chat_settings`, `start_chat_trust_signals`, `wa_contact_server_signals` |
| Config | `wa_props`, `wa_newsletter_props`, `wa_coex_properties`, `wa_ml_models`, `wa_last_entry_point`, `wa_logging_entry_point` |
| AI / bot'lar | `meta_ai_memory`, `wa_bot_profiles`, `wa_bot_commands`, `wa_subscriptions` |
| Diğer | `status_ranking(_global)`, `wa_chat_ranking_scores`, `wa_storage_monitoring_data/_jobs`, `inbound_/outbound_connection_requests`, `dismissed_*`, `quick_promotion_payload` |

### 4.2 wa_contacts

36 kolon (`Nn5`), `jid` ile anahtarlanmış (TEXT, raw JID string; bir telefon JID'i veya `@lid` JID'i, bir `jid` satır id'si değil):

`jid`, `is_whatsapp_user`, `status`, `status_timestamp`, `number`, `raw_contact_id`, `display_name`, `phone_type`, `phone_label`, `photo_ts`, `thumb_ts`, `photo_id_timestamp`, `given_name`, `family_name`, `wa_name`, `sort_name`, `nickname`, `company`, `title`, `status_autodownload_disabled`, `keep_timestamp`, `is_spam_reported`, `is_sidelist_synced`, `is_business_synced`, `disappearing_mode_duration`, `disappearing_mode_timestamp`, `disappearing_mode_support_disabled`, `history_sync_initial_phash`, `is_starred`, `is_wa_created_contact`, `sync_policy`, `status_emoji`, `is_contact_synced`, `is_reachable`, `external_user_state`, `fts_dirty_version`.

`wa_name`, kişinin belirlediği push name'dir; `display_name` / `given_name` adres defterinden gelir. Birçok uydu tablo `wa_contacts` üzerinde `BEFORE DELETE` trigger'ları kullanır (örn. `start_chat_trust_signals_contact_delete`, `contact_bd_for_business_integrity_signals`).

### 4.3 Diğer wa.db tabloları

| Tablo | Kolonlar |
|-------|---------|
| `wa_trusted_contacts` | (+ `jid`), `incoming_tc_token` BLOB, `incoming_tc_token_timestamp` LONG. Bkz. [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md) |
| `wa_trusted_contacts_send` | (+ `jid`), `sent_tc_token_timestamp` LONG, `real_issue_timestamp` LONG |
| `wa_biz_integrity_signals` | 17 kolon: `_id`, `jid`, `dhash`, `fb_linked_page_number_of_likes`, `ig_linked_page_number_of_followers`, `is_suspicious`, `join_date_ms`, `is_banned`, `phone_country_code`, `trust_tier`, `is_meta_verified`, `mv_friction_eligibility`, `integrity_tags`, `chat_row_id`, `last_sync_ts`, `hide_safety_tools_for_business`, `fmx_business_holdout_group`. Tam semantik ban raporu 5.1'de |
| `start_chat_trust_signals` | (+ `jid`), `is_sender_suspicious`, `is_sender_new_account`, `created_ts` REAL |
| `meta_ai_memory` | `memory_id` TEXT, `memory_content` TEXT, `bot_jid_row_id` INTEGER; `memory_content` üzerinde indeks `meta_ai_memory_memory_content_index` |
| `wa_contact_server_signals` | `chat_jid`, `signal_type`, `value`, `update_ts` |
| `wa_group_admin_settings` | `jid`, `restrict_mode`, `announcement_group`, `no_frequently_forwarded`, `ephemeral_duration`, `creator_jid`, `is_suspended`, `group_state`, `require_membership_approval`, `member_add_mode`, `addressing_mode`, `history_enabled`, `group_history_toggle_mode`, `share_group_history_setting_mode`, `earliest_group_history_message_timestamp_ms`, `allow_member_labels`, ... (31 kolon) |
| `wa_storage_monitoring_data` | `db_name`, `table_name`, `table_size_bytes`, `index_size_bytes`, `table_unused_bytes`, `index_unused_bytes` (client kendi tablo boyutlarını ölçer; bkz. 10.3) |

---

## 5. axolotl.db (Signal durumu)

Geçerli DDL (en son varyantlar `C44861sL`'de, tablolar `AbstractC11250Yd` tarafından kaydedilir; found). Anahtar materyali BLOB `record` kolonları olarak saklanır; hiçbir anahtar byte'ı burada belgelenmemiştir.

| Tablo | Kolonlar | Rol |
|-------|---------|------|
| `identities` | `_id`, `recipient_id`, `recipient_type`, `device_id`, `registration_id`, `public_key`, `private_key`, `next_prekey_id`, `next_kyber_prekey_id`, `timestamp`, `account_encryption_attestation_type`, `mark_as_verified`, `mark_as_verified_action_seq`, ... | kendi identity satırı ve uzak identity'ler (`recipient_type`, telefon ve LID hesaplarını ayırır) |
| `sessions` | `_id`, `device_id`, `record`, `timestamp`, `recipient_account_id`, `recipient_account_type`, `session_type`, `session_scope` | Double Ratchet session'ları |
| `prekeys` | `_id`, `prekey_id` UNIQUE, `sent_to_server`, `record`, `direct_distribution`, `upload_timestamp`, `key_type` | tek kullanımlık prekey'ler |
| `signed_prekeys` | `_id`, `prekey_id` UNIQUE, `timestamp`, `record`, `key_type` | |
| `kyber_prekeys` | `_id`, `prekey_id` UNIQUE, `sent_to_server`, `record`, `direct_distribution`, `upload_timestamp`, `last_resort_key` | post-quantum prekey'ler |
| `prekey_uploads` | `_id`, `upload_timestamp`, `key_type` | |
| `sender_keys` | `_id`, `group_id`, `device_id`, `record`, `timestamp`, `sender_account_id`, `sender_account_type`, `bucket_id` | grup sender key'leri |
| `message_base_key` | `_id`, `msg_key_remote_jid`, `msg_key_from_me`, `msg_key_id`, `recipient_id`, `recipient_type`, `device_id`, `last_alice_base_key`, `timestamp` | |
| `chat_stanza_queue`, `e2ee_stanza_queue`, `unordered_stanza_queue`, `preacks`, `stanza_sts` | `stanza_id`, `stanza_key` UNIQUE, `stanza_class`, `chat_jid`, `sender_jid`, `stanza_payload`, ... | çözme (decrypt) öncesi gelen stanza'nın kalıcı hale getirilmesi |
| `fast_ratchet_sender_keys`, `pq_session_upgrade_device_state` (2.27.2.2: iki ad da smali literal'i olarak mevcut; bir 49.6 cihazının `axolotl.db`'sinde mevcut) | kolonlar okunmadı | post-quantum / fast-ratchet durumu (adlar found; rol adlardan inferred) |

Signal store'un Java katmanı, bu tablolar üzerinde `signal_protocol_store` tarzı koddur. Hesap seviyesindeki kripto pref'leri burada değil `keystore.xml` ve `wacrypto.xml`'dedir (8.3). `keystore.xml` decrypt algoritması ve bu tablonun satırlarının Baileys tarzı bir auth state'e tested bir migration'ı için 5.1'e bakın.

#### 5.1 keystore.xml noiseKey decrypt ve axolotl.db -> Baileys `creds` migration'ı (tested; WhatsApp 2.26.36.1 ile sınırlı, canlı test 2026-09-16)

8.3'ün sadece-found `keystore.xml` anahtar adları ile bu bölümün sadece-found schema'sı arasındaki boşluğu kapatır: gerçek bir kayıtlı hesabın kendi veri kökü üzerinde baştan sona canlı olarak test edilmiş (statik dosyalar yerel olarak çözüldü/replay edildi, trafik dinleme değil) tam decrypt algoritması ve alan seviyesinde bir Baileys tarzı auth state'e migration.

**İki `client_static_keypair_*` saklama varyantı** (found):

| Pref anahtarı (`keystore.xml`) | Backing sınıf | Koruma | Offline çözülebilir mi |
|---|---|---|---|
| `client_static_keypair_enc` (array tipi `0`) | `C40291k6` | AES/GCM, anahtar AndroidKeyStore'dan (`aes_auth_key`, TEE'ye bağlı) | hayır, cihaz üstü extraction gerekir |
| `client_static_keypair_pwd_enc` (array tipi `2`) | `C18270m9` (DI id 6159), `C18240m6` -> `C18260m8` üzerinden parse edilir | parola tabanlı (PBKDF2 + AES-OFB) | evet |

`can_user_android_key_store=false`, tip-`2` (parola) varyantını seçer; bu, 8.3'ün zaten isimle ama algoritmayla değil andığı varyanttır.

**Tip-2 array formatı** `[2, ciphertext, iv, salt, suffix]` (`C18260m8` alanları, found):

| İndeks | Alan (`C18260m8`) | İçerik | Uzunluk |
|---|---|---|---|
| **0** | `A00` | sürüm = 2 | - |
| **1** | `A02` | ciphertext | 64 B |
| **2** | `A03` | IV (OFB) | 16 B |
| **3** | `A04` | PBKDF2 salt | 4 B |
| **4** | `A01` | parola suffix'i, ham base64 string olarak tutulur | 22 karakter |

**Decrypt algoritması** (`C18270m9.A02`, tested):

```
password_bytes = UTF8( C0UI.A0X + suffix )
key             = PBKDF2-HMAC-SHA1(password_bytes, salt, iterations=16, dkLen=16)
plaintext       = AES-128-OFB-NoPadding(key, iv).decrypt(ciphertext)   # 64 bytes
noiseKey        = { private: plaintext[0:32], public: plaintext[32:64] }   // split per libsignal C40301k7.A01
```

`C0UI.A0X`, uygulama içine gömülü bir sabittir, ham smali `const-string`'i (`X/0UI.smali`, `C0UI.A00`) üzerinde XOR-18 ile geri kazanılmıştır. **Sürüme özgüdür**: veri kökünün kendi sürümüyle eşleşen APK'dan yeniden çıkarın, başka bir build'den bir değeri asla yeniden kullanmayın.

**Doğrulama (tested, WhatsApp 2.26.36.1, 2026-09-16)**: gerçek bir hesabın `keystore.xml` girdisini yukarıdaki algoritmayla çözmek, `X25519(private) == public` (kendi kendine tutarlılık) ve Curve25519 clamp kontrolünü (`private[0] & 7 == 0`) geçen 32+32 byte'lık bir çift üretti — bu, hem algoritmayı hem byte düzenini doğrular, sadece 8.3'ün zaten listelediği anahtar adlarını değil.

**Baileys `creds` alan eşlemesi** (işaretlendiği gibi tested/found; bu sürüm için bu, 12'nin tablosunun örtüşen satırlarındaki genel "inferred" etiketinin yerini alır):

| Baileys `creds.*` | Android kaynağı | Seviye |
|---|---|---|
| `noiseKey` | `keystore.xml` `client_static_keypair_pwd_enc`, yukarıdaki gibi çözülür | tested |
| `signedIdentityKey` | `axolotl.db` `identities WHERE recipient_id=-1`: `public_key` (33 B, baştaki `05`'i at), `private_key` (32 B) | found |
| `registrationId` | aynı satır, `registration_id` | found |
| `signedPreKey` | `axolotl.db` `signed_prekeys.record` (libsignal `SignedPreKeyRecordStructure`, aşağıda) | found |
| `me.id` / `me.lid` | `files/me` + `com.whatsapp_preferences_light.xml` (`cc`, numara, `self_lid`) | found |
| `routingInfo` | pref `routing_info` (base64) | found |
| server-static (handshake default) | pref `server_static_public` | found |
| `registered` | - | elle true'ya ayarlanır, Android kaynağı yok |
| `account`, `advSecretKey` | - | primary login için gerekli değil, aşağıya bakın |

`files/key` (158 B, Java-serialized, `aced0005` magic), msgstore yedek anahtarıdır, login ile ilgisi yoktur — bu eşlemenin parçası değildir.

**`signed_prekeys.record`** (libsignal `SignedPreKeyRecordStructure` protobuf, ~148 B, found):

| Alan | Numara | Tip | Eşlendiği yer |
|---|---|---|---|
| id | **1** | uint32 | Baileys `keyId` |
| publicKey | **2** | bytes(33) | `keyPair.public` (`05` prefix'ini at) |
| privateKey | **3** | bytes(32) | `keyPair.private` |
| signature | **4** | bytes(64) | `signature` (33 byte'lık prefix'li public key üzerinden) |
| timestamp | **5** | fixed64 LE | - |

**Primary login ne `account` ne de `advSecretKey` gerektirmez** (found, Android kodundan değil Baileys'in kendi `validate-connection.js` içindeki `generateMobileNode`'undan): mobile `ClientPayload`, yalnızca `userAgent`, bağlantı metadata'sı, `device:0`, `pushName` ve `username = cc‖nationalNumber` gönderir. `account`/`advSecretKey` doğrulaması (`configureSuccessfulPairing`), companion-linking'e aittir, ayrı bir kod yoludur. Authentication, `noiseKey` ile telefon numarası üzerinden Noise handshake'tir, ikisi de yalnızca veri kökünden türetilebilir.

**Signal durumu migration'ı, `axolotl.db` -> Baileys key-store** (tested):

| `axolotl.db` | Baileys store | Format | Sonuç |
|---|---|---|---|
| `sessions` | `session`, id = `<user>[_<domainType>].<device>` | `SessionRecord` serialization'ına byte-identical, `haveOpenSession()=true` ile yüklenir | tested: 13 session migrate edildi, hepsi açık yüklendi |
| `prekeys` (`key_type=0`) | `pre-key`, id = `keyId` | protobuf'tan `{private(32), public(32, 05'i at)}`'a | tested: 2405 prekey migrate edildi |
| `sender_keys` | `sender-key` | Baileys `JSON(SenderKeyRecord.serialize())` tutar; `axolotl.db` ham record'u tutar, dönüşüm gerekir | bu testte migrate edilmedi; gruplar bunun yerine SKDM ile yeniden iyileşir |
| `identities` (peer satırları) | - | Baileys `isTrustedIdentity()` her zaman true'dur (TOFU) | gerekli değil |

Adres eşlemesi: `recipient_account_type` 0 = PN (`@s.whatsapp.net`, domainType 0), 1 = LID (`@lid`, domainType 1); Baileys signal-address id = `<user>[_<domainType>].<device>`.

**Operasyonel uyarı**: bu şekilde çıkarılan anahtarlarla Baileys *primary* olarak giriş yapmak, Android cihazının kendi auth anahtarını onu kaydeden uygulamanın dışında yeniden kullanmak demektir — WhatsApp'ın anti-abuse sisteminin yakalamak için kurulduğu tam olarak bu örüntüdür. Bir ban veya zorla logout bekleyin; yalnızca yazarın kendi hesabına karşı test edilmiştir.

---

## 6. sync.db, companion_devices.db ve daha küçük veritabanları

| DB | Tablolar ve anahtar kolonlar |
|----|------------------------|
| `sync.db` | `syncd_mutations` (`mutation_index` UNIQUE, `mutation_value` BLOB, `mutation_version`, `collection_name`, `are_dependencies_missing`, `mutation_mac`, `device_id`, `epoch`, `chat_jid`, `mutation_name`), `pending_mutations` (aynısı + `operation`, `is_ready_to_sync`), `collection_versions` (`collection_name` PK, `version`, `lt_hash` BLOB, `dirty_version`), `crypto_info` (`device_id`, `epoch`, `key_data`, `timestamp`, `fingerprint`, `stale_timestamp`), `missing_keys`, `msg_history_sync`, `history_sync_companion`, `peer_messages`, `placeholder_retry_message`, `rmr_response_error`. Protokol: [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md) |
| `companion_devices.db` | `devices`: `device_id`, `device_os`, `platform_type`, `last_active`, `login_time`, `logout_time`, `adv_key_index`, `full_sync_required`, `place_name`, `nickname`, ... Protokol: [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) |
| `status.db` | `status`, `status_text`, `status_thumbnail`, `status_info`, `status_interactions`, `status_interactions_totals`, `status_seen_receipt`, `status_receipt_device`, `status_reply`, `status_send_part`, `status_privacy_custom_list`, `status_crossposting_v2/_v3`, ... ayrıca `key_value_store` (`row_id`, `key`, `value`) |
| `backup.db` | `backups`, `backup_props` (`prop_name`, `prop_value`; satır `wa_db_schema_version`) |
| `chatsettings.db` | `settings`: `_id`, `jid`, `deleted`, `mute_end`, `muted_notifications`, `use_custom_notifications`, `message_tone`, `call_tone`, `status_muted`, `pinned`, `pinned_time`, `media_visibility`, `mute_reactions`, `wallpaper_*`, `auto_delete_media`, `transcription_locale`, `source_lang`, `target_lang`, `snooze_end_time`, `theme_id` (39 kolon) |
| `stickers.db` | `stickers` (`plain_file_hash`, `encrypted_file_hash`, `media_key`, `mime_type`, `sticker_pack_id`, `file_path`, `url`, `direct_path`, `emojis`, `is_lottie`, ...), `recent_stickers`, `starred_stickers`, `installed_sticker_packs`; `payments.db`: `methods` (`credential_id` PK, `country`, `issuer_name`, `type`, `balance_1000`), `contacts`, `receipts`, `tmp_transactions` |

---

## 7. Yedekler ve crypt15

### 7.1 Yerel yedek dosyaları

| Ad kalıbı (found, `AbstractC26994Bml`, `C29412Cpb`) | İçerik |
|--------------------------------------------------------|---------|
| `msgstore.db.crypt15`, `msgstore.db.crypt14` | tam sohbet veritabanı yedeği (regex `msgstore.db.crypt(\d+)`) |
| `msgstore-increment-<N>.db.crypt<V>` | artımlı (incremental) yedek |
| `backup_settings.json.crypt<V>`, `status_backup.db.crypt<V>`, `commerce_backup.db.crypt<V>`, `chat_transfer_settings.json.crypt<V>` | ayarlar, status, commerce, chat-transfer ayarları |
| `stickers.db.crypt<V>`, `chatsettingsbackup.db`, `wa-backup.db` | sticker / chat-settings / wa.db yedekleri (bileşen adları aşağıda) |

Kök, harici medya kökü altındaki `Backups/`'dır (`C0KE.A02`; eski `Databases/`, `C0KE.A03`). Kök, pref `external_storage_type` ile seçilir (değer `scoped`, `C11160Xu.A07`'de kontrol edilir; diğer değerler sayılmamıştır); `EnumC046905z`, `getExternalMediaDirs()[0]`, `getExternalStorageDirectory()`, uygulamaya özgü harici dizinler veya internal dizinlere çözülebilir. İkincil hesaplar `Media/WhatsApp ...` yolları için `<root>/accounts/<dirId>` kullanır (`C0KE.A00`).

Yedek bileşenleri (`CMN` alt sınıflarındaki `A0F` adları, found): `stickers`, `stickers-db`, `wallpapers`, `payment-backgrounds-v2`, `chat-transfer`, `wa-db`, `commerce-db`, `status_db`, `offloaded-media.db`, `chatlock_backup`, `chat-settings`, `backup-settings`. `backup_prefs`, bileşen başına `<component>_backup_size` / `_backup_status` tutar (8.3).

Yedekleme UI'sındaki medya kategorileri (`EnumC26330BbW`, 17 değer): `CHAT_DB`, `SETTINGS`, `STATUS_DB`, `COMMERCE_DB`, `OTHER_DB`, `IMAGES`, `VIDEOS`, `AUDIO`, `VOICE_NOTES`, `VIDEO_NOTES`, `GIFS`, `DOCUMENTS`, `STICKERS`, `STICKER_PACKS`, `PROFILE_PHOTOS`, `EXCLUDED_STICKERS`, `OTHER`.

### 7.2 crypt15 dosya prefix'i (found)

`EnumC26325BbR`: `UNENCRYPTED` 0, `CRYPT14` 14, `CRYPT15` 15 (numarasız bir `.crypt` suffix'i eski formdur; `CKv`, `.crypt` ile eşleşir). crypt15 okuyucusu (`BN4.A09`), ciphertext'ten önce delimited bir protobuf `BackupPrefix`'i (`BCE`) parse eder:

| Alan | Numara | Tip | Kullanım |
|-------|--------|------|-----|
| `key_type_deprecated` | **1** | enum | eski anahtar tipi |
| `wa_provided_key_data` | **2** | bytes | sunucu tarafından sağlanan anahtarlar için anahtar verisi |
| `e2ee_key_data` | **3** | message | uçtan uca şifrelenmiş yedek için anahtar verisi |
| `backup_metadata` | **4** | `BD0` | aşağıya bakın |
| `passkey_encryption_metadata` | **5** | message | passkey yolu (`parsePasskeyEncryptionMetadata`) |
| `key_type_new` | **6** | enum | geçerli anahtar tipi |

Anahtar tipleri (`BdX`): `WA_PROVIDED` 0, `E2EE_DEPRECATED` 1, `E2EE_PASSWORD` 2, `E2EE_ENCRYPTION_KEY` 3, `E2EE_PASSKEY` 4.

`BackupMetadata` (`BD0`) alanları (seçki): `app_version` **1**, `device_model` **2**, `jid_suffix` **3**, `backup_version` **4**, `backup_export_file_size` **38**, `cleaned_db` **39**, `backup_encrypted_hash_salt` **40**, `backup_encrypted_hash` **41**, `identifier_type` **42**, `lid_suffix` **43**, `display_suffix` **44**, ayrıca yaklaşık 30 `*_migration_finished` boolean'ı (numaralar 5'ten 35'e). Restore sırasında, `EncBackupUtils`, `jid_suffix`'i kayıtlı kullanıcıyla karşılaştırır (`has-jid-user-mismatch`): bir yedek, onu oluşturan hesaba bağlıdır.

Ciphertext'in cipher, KDF ve MAC düzeni burada okunmadı (unknown).

### 7.3 Yedek anahtar materyali

| Dosya (`files/` içinde) | İçerik | Kanıt |
|--------------------|---------|----------|
| `encrypted_backup.key` | uçtan uca şifrelenmiş yedeğin 32 byte'lık kök anahtarı (`C29861Ep.A09`, uzunluk == 32 kontrol edilir); `A04(...)` tarafından yazılır, muhtemelen bir KeyStore encapsulation anahtarıyla sarılmıştır (`failed to load or create KeyStore encapsulation key`) | found |
| `encrypted_backup.key_id` | anahtar tanımlayıcısı | found |
| `password_data.key`, `passkey_data.key` | parola ve passkey varyantları için durum (passkey verisi JSON'dur) | found |
| `vault_backup.key` | `C00L.A0H(32)` ile üretilen 32 byte'lık vault anahtarı, okunamayan bir dosyanın üzerine yazmayı reddeder (`vault backup key present but could not be read`) | found |
| `prf_derived_root_key.key`, `secret_code.key` | passkey PRF türevi kök anahtarı, secret-code anahtarı | isim found, içerik unknown |
| `backup_token`, `foa_backup_token` | token dosyası (`CMc`, accounts-center hesabı için `foa_` varyantı) | found |

`AbstractC29801Ej`, `encrypted_backup.key(_id)`, `password_data.key`, `passkey_data.key`, `vault_backup.key`'i birlikte siler (anahtar reset'i).

### 7.4 Android auto-backup ve migration provider'ı (found)

| Öğe | Değer |
|------|-------|
| `android:allowBackup` | `true`, `fullBackupOnly=true`, backup agent `SystemBackupAgent` |
| `fullBackupContent` (`xml0003`) ve `dataExtractionRules` (`xml0006`: cloud-backup ve device-transfer) | **her** alanı hariç tutar (`root`, `file`, `database`, `sharedpref`, `external`, `device_*`). Platform tarafından hiçbir şey transfer edilmez |
| `cross-platform-transfer platform="ios"` | iOS bundle id'siyle bildirilmiştir; transfer `OsMigrationAppDataService` üzerinden geçer (izin `android.permission.BACKUP`) |
| `MigrationContentProvider` | exported, `readPermission com.whatsapp.permission.MIGRATION_CONTENT_PROVIDER` (protectionLevel `signature`), `grantUriPermissions=false`. URI'ler: `msg_store`, `unencrypted_msg_store`, `wa_db`, `chat_setting_store`, `sticker_store`, `wallpaper`, `share_preferences`, `media`, `chat_lock_passcode`. `DirectMigrationContentProvider` aynı izni kullanır. Amacı (aynı imzalayana ait kardeş uygulamaya devir) inferred'dir |

---

## 8. SharedPreferences

### 8.1 Factory

`C00S` (SharedPreferencesFactory, `A04(C00G, name)`): `<dataDir>/shared_prefs/<name>.xml` üzerinde özel bir implementasyon döndürür (`C052308r` dosya sarmalayıcı; sınıflar `C052408s` / `RRP`), dizin oluşturulamazsa sistemin `getSharedPreferences(name, 0)`'ına düşer. Diskteki byte'ların standart Android XML'i olup olmadığı kodda doğrulanmadı (sadece dosya uzantısı).

| Gerçek | Kanıt |
|------|----------|
| `AbstractC051008e`'de özel işlem gören isim setleri (`A02`, `A03`: implementasyonun feature flag'leri; `A00`, `A01`, `A04`: scoped setler) | found; `C00G(boolean,boolean,boolean)`'ın flag semantiği unknown |
| `A05` seti (`multi_account_metadata`, `group_history_usage`, `hatch_group_agent`, `hatch_group_agent_debug`, `smb_token_lockout_cooldown`) bu factory tarafından oluşturulmamalıdır: mesaj `Pref not allowed to instantiate using SharedPreferencesFactory, use MultiAccountSharedPreferencesFactory` | found |
| Ana dosya adları `AbstractC051108f`'den türer: `com.whatsapp_preferences` ve `com.whatsapp_preferences_light` | found |
| `SharedPreferencesUsageRepository` (`C052508t`), pref dosyası başına yükleme zamanlarını kaydeder (`load`, `load2`), `ab-props`, `ab-props-back-up`, `ab-prechatd-props`, `ab-props-backup`, `dropped_wam_events`, `keystore`'u atlar | found: pref'lerin kendisi hakkında telemetri |
| `C09E` (deprecated "Me" ve pref god-class'ı), `com.whatsapp_preferences_light`'ı sarar (`C1WL` case 23); birçok küçük sarmalayıcı (`C1DH`, `C56902Wq`, `C0G1`), o tek dosyanın view'larıdır | found |
| Default `com.whatsapp_preferences`, düz Android dosyasıdır; `chatCounts` ayrı bir dosyadır (`RP5`) | found |

### 8.2 Alana göre dosyalar (adlar kodda found)

| Alan | Dosyalar |
|------|------|
| Core | `com.whatsapp_preferences`, `com.whatsapp_preferences_light`, `startup_prefs`, `reg_prefs`, `register_phone_prefs`, `registration.verifyphone.VerifyPhoneNumber`, `registration.app.phonenumberentry.RegisterPhone`, `registration.app.verifyphone.VerifyPhoneNumber`, `multi_account_metadata`, `account_linking_prefs`, `fb_credentials_prefs`, `fb_linked_account`, `accounts_center_registration_prefs` |
| Flag'ler | `ab-props`, `ab-props-backup`, `ab-props-back-up`, `ab-prechatd-props`, `groupAbProps`, `network_resources_pref` |
| Kripto | `keystore`, `wacrypto`, `security_prefs`, `nc_prefs`, `chat_lock`, `migration_export`, `AccountDefenceLocalDataRepository_prefs` |
| Yedek / sync | `backup_prefs`, `chat_transfer_prefs`, `syncd_prefs`, `contact_sync_prefs`, `device_capabilities`, `companion_mode_prefs` |
| Özellikler | `username_prefs`, `meta_ai_prefs`, `bonsai_prefs`, `paa_prefs`, `status_prefs`, `newsletter_prefs`, `voip_prefs`, `route_selector_prefs`, `interop_ui`, `interop_badge_prefs`, `avatar_prefs`, `bloks`, `privacy_disclosure_store`, `user_notice_prefs`, `tos_gating_prefs` |
| Telemetri | `critical_event_client_prefs`, `anr_shared_prefs`, `time_spent_prefs`, `dropped_wam_events`, `wam_prefs`, `chatCounts` |
| Üçüncü taraf SDK | `com.google.android.gms.appid`, `com.google.firebase.messaging`, `WebViewChromiumPrefs` (sistem) |

### 8.3 Önemli anahtarlar (tüm anahtar adları 2.26.41.6'da found; değerler burada verilmemiştir)

| Dosya | Anahtar | Tip / kullanım |
|------|-----|-----------|
| `startup_prefs` | `registration_state` | int; `C06810Gk` yüklemleri: 0/1 başlangıç, 3, 4, 5, 8 (flash verify), 12, 15, 17 (email OTP), 20, 23 |
| | `startup_migrated_version` | int; hedef 2.26.41.6'da **20**, 2.27.2.2'de **21** (2.27.2.2'de değişti: `WaStartupSharedPreferences` saklanan değeri `0x15` ile karşılaştırır; `upgrade from: N to: 21` loglar ve hedefin altındaki migration listesini çalıştırır) |
| | `push_name` | kendi görünen adı |
| | `force_db_check`, `force_wadb_check` | msgstore / wa.db'nin integrity kontrolünü zorlar (`C0HS.BoJ`, `C12650bW.onCreate` tarafından temizlenir) |
| | `pending_repair_db_name`, `pending_repair_db_file_id`, `pending_repair_corruption_type`, `pending_repair_attempt_count`, `pending_repair_request_id`, `pending_repair_timestamp`, `pending_repair_gate_suppressed` | veritabanı onarım kuyruğu |
| | `privacy_fingerprint_enabled`, `night_mode`, `client_server_time_diff` (`C050708b` tarafından okunur) | |
| `com.whatsapp_preferences_light` | `registration_jid`, `registration_lid`, `cc`, `ph`, `self_lid`, `registration_initialized_time`, `registration_success_time_ms`, `registration_wipe_info_timestamp`, `reg_attempts_verify_code` | bu kurulumun identity'si (`RegistrationManager.A0I` tarafından temizlenir) |
| | `adv_raw_id`, `adv_current_key_index`, `adv_timestamp_sec`, `phoneid_id`, `phoneid_timestamp` | ADV / phone id durumu |
| | `privacy_last_seen`, `privacy_profile_photo`, `privacy_status`, `privacy_online`, `read_receipts_enabled`, `privacy_token_batch_offset_sec` | gizlilik ayarları (`C18260lS`, `C09E.A0S()`) |
| | `md_messaging_enabled`, `last_login_time`, `last_daily_cron`, `next_randomized_daily_cron`, `nct_salt` | multi-device flag'i, cron defter tutma, tctoken salt'ı ([WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md)) |
| `backup_prefs` | `gdrive_state`, `backup_provider`, `backup_encryption_method`, `encrypted_backup_fleet_migration_state`, `encrypted_backup_num_attempts_remaining`, `google_restore_result`, `msg_restore_timestamp`, `last_seen_app_version`, `device_backup_integration_enabled`, `blocking_restore_in_progress`, `cloud_api_type`, `restore_second_verification_needed` | yedekleme ve restore durumu (`C22090sX`) |
| `keystore` | `server_static_public`, `server_static_pq_public`, `client_static_keypair_pwd_enc`, `client_static_keypair_enc_success`, `can_user_android_key_store`, `remaining_auth_key_rotation_attempts` | Noise statik anahtarları ([WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md), [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md)); `client_static_keypair_pwd_enc` decrypt algoritması ve Baileys `creds` eşlemesi: 5.1 |
| `wacrypto` | `signed_prekey_id_seed_migration_completed` | Signal prekey id seed migration'ı |
| `ohai_key_config` (`C53596Nzj`'de pref adı) | `public_key` ve key-config alanları | OHAI gateway anahtarı |
| `syncd_prefs` | `syncd_dirty`, `syncd_bootstrap_state`, `syncd_bootstrapped_mutations` (set), `mutation_counter` | app-state sync bootstrap'ı |
| `companion_mode_prefs` | `previously_logged_out_from_primary` | companion durumu |
| `username_prefs` | `username_reservation_state`, `username_pin` | bkz. [WA_USERNAME.md](WA_USERNAME.md) |
| `route_selector_prefs` | `media_conn` | cache'lenmiş medya route'u (host listesi ve auth verisi; [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md)) |
| `ab-props` | sayısal string anahtarlar (config kodları), `ab_props:sys:last_refresh_time`, `ab_props:sys:config_hash`, `ab_props:sys:last_version`; `com.whatsapp_preferences`, `ab_props:hash_v2`'yi tutar | AB prop cache'i; `ab-props-backup` önceki kopyadır |
| `chatCounts` | sohbet başına sayaçlar, `thread_user_secret` (32 rastgele byte, base64) | `WamThreadIdManager`, thread id'lerini bununla HMAC'ler; `RP5.A0w` bunu bir reset sonrasında da korur |

---

## 9. Dosyalar, cache'ler ve medya düzeni

### 9.1 Internal `files/` (aksi belirtilmedikçe found)

| Yol | İçerik |
|------|------|
| `me` | Java-serialized `Me` kaydı (`C9V.A01`, alanlar arasında `cc`, `number` var); `me.jpg` / `me_old.jpg` profil fotoğrafı |
| `rc2` | ilk kullanımda iki string girdi için üretilen AES/OFB şifrelenmiş 160-bit rastgele değer (`K49.A0v`, `C00L.A0G`; inferred: ülke kodu ve numara); amaç inferred (kayıt secret'ı). `RunnableC29329CoG`, `RunnableC46625KYz` wipe runnable'ları tarafından silinir |
| `backup_token`, `foa_backup_token`, `encrypted_backup.key*`, `vault_backup.key` | bölüm 7.3 |
| `invalid_numbers`, `login_failed`, `customTSValues`, `emoji` | küçük durum dosyaları (`IJU`, `C06850Go`); 49.6 cihazında `customTSValues` ve `emoji` yoktu (found; kod bunları adlandırır, dosyaların talep üzerine oluşturulduğu inferred) |
| `statistics.json`, `network_statistics.json` | rx / tx sayaçları (`C17B`, `C17J`; anahtarlar `statistics`, `bytes`, `timestamp`, `rx_data`, `tx_data`) |
| `Logs/` | log dosyaları (10.1) |
| `decompressed/libs.spo/` (+ `.superpack_version`) | `C0EE` tarafından çalışma zamanında açılan kütüphaneler; **her wipe'dan hariç tutulur**. Kütüphane sayısı: bir 49.6 cihazında 84 `.so` (gönderilen kümeye eşit); 2.27.2.2 APK'sı 89 gönderir (2.27.2.2'de değişti: +`libar-bundle6`, `libar-bundle7`, `libavif_utils_wa`, `libdgw-tigon-service`, `libmlock`, `libtranscription_executorch`; -`libwa_sandboxed_gifimage`). 2.27.2.2 cihaz üstü `libs.spo`'nun gönderilen kümeye eşit olduğu `unknown`'dır |
| `mobileconfig/` | `mc_overrides.json`, `id_name_mapping.json` (`C053409d`) ve config store |
| `falco/`, `wam/` | telemetri motorları (10) |
| `Stickers/`, `Drafts/`, `GroupHistory/`, `Payment Backgrounds/`, `Wallpapers/`, `.trash/`, `biz_directory/`, `privacy_disclosure/<version>/`, `downloadable/`, `NetworkResource/`, `MNSResolverCache/`, `app_state/` | özellik cache'leri (`C0I1`, `C58398QKk`, `C27574Bxe`, `MNSStreamRuntime`, `C06110Cn`) |

Storage-config switch'inin (`AbstractC13030c9`) adlandırdığı diğer private dizinler: `lib-compressed`, `app_secure_shared`, `app_sigquit`, `modules`, `app_optsvc_analytics`, `app_overtheair`, `app_qpl`, `app_light_prefs`, `cache/secure_shared`, `files/secure_shared`, `app_minidumps`, `app_fb-forker-tmp`.

### 9.2 `cache/` (found)

| Dizin | Not |
|-----|------|
| `thumb_decoded_cache` | disk LRU, **52428800 byte (50 MiB)** (`C33000EZy`) |
| `webp_static_cache`, `stickers_cache`, `avatar-temporary`, `interop_image_cache`, `tigon_http_client`, `ML_MODEL`, `hatch_space_images`, `meta_ai_thread_photo_uploads` | görsel / ağ / model cache'leri |
| `Profile Pictures/` | hesap kapsamlı (`C28025CFb.A01`, cache dizinini döndürür; `QLH`, `Profile Pictures`'ı oluşturur) |

#### 9.2a `cache/watls-sessions` — WhatsApp'a özgü TLS 1.3 session-resumption cache'i (yeni, found; 2.26.34.4 ile sınırlı, cihaz capture'ı 2026-08-28)

Bir dosya; **dosya adının kendisi cache anahtarıdır**: `<sni>#<port>#<tls-cipher-suite>`'in base64'ü. Gözlenen örnek: bir `media-*.cdn.whatsapp.net` host'u, port `443`, cipher `TLS_AES_128_GCM_SHA256` (TLS 1.3). "watls" = **WhatsApp TLS**.

Dosya içeriği (JSON): `{"sni", "port", "cipher", "psks": ["<base64>"]}`. 2.27.2.2 ayrıca `{type, data}` nesnelerinden oluşan bir `certs` dizisini okur ve yazar (2.27.2.2'de değişti, found: 2.26.34.4 capture'ında `certs` anahtarı yok). `psks[0]`, iç içe geçmiş Java-serialized bir nesneye çözülür; 2.26.34.4 taramasında bulunan tek tam nitelikli sınıf adı `com.whatsapp.net.WatCache$WsPsk`'dır — bu, mekanizmanın WhatsApp'ın kendi kodu olduğunu (`com.whatsapp.net.*`, paylaşılan Meta transport kütüphane kodu değil) doğrular. (2.26.49.6/2.27.2.2'de değişti: PSK sınıfı `com.whatsapp.net.tls13.WtCachedPsk`'dır, `serialVersionUID` 0x5084d15; 2.27.2.2 smali'sinde `WatCache` string'i kalmamıştır; cache kodu `WtPersistentSessionCacheImpl/{readSession,putSession,removeSession,getCacheDir}` olarak loglar.)

`WsPsk` alanları (found, gömülü string sabitlerinden, 2.26.34.4): `sni`, `cipher`, `psk` (ham PSK secret byte'ları), `certsIssuer`, `maxEarlyDataSize`, `ticketAgeAddend`, `ticketIssueTime`, `ticketLifetime`, `useTestTime` — RFC 8446 §4.6.1 `NewSessionTicket` alan seti. `WtCachedPsk` alanları (2.27.2.2'de değişti, found, smali alan listesi): `sni`, `cipher`, `pskVal` (byte[]), `ticket` (byte[], yeni), `certsID` (byte, `certsIssuer`'ın yerini alır), `maxEarlyDataSize`, `ticketAgeAdd`, `ticketIssuedTime`, `ticketLifetime`, `useTestTime`. Diskteki dosya adının ve içerik düzeninin değişip değişmediği `unknown`'dır (2.27.2.2 cihaz verisi yok).

| Cache | Kapsam | Backing |
|---|---|---|
| `cache/watls-sessions` (`WatCache$WsPsk`) | yalnızca WhatsApp medya-CDN TLS fetch'leri | WhatsApp'a özgü sınıf, `com.whatsapp.net` |
| `cache/tigon_http_client/mvfst_resumption_fizz`, `secure_tcp_resumption_fizz` | Tigon/QUIC (Meta'nın paylaşılan HTTP/QUIC stack'i) | Fizz/mvfst kütüphanesi, WhatsApp'a özgü değil |

Aynı client üzerinde yan yana çalışan iki bağımsız TLS session-resumption cache'i var: paylaşılan Meta Tigon/Fizz transport'unun kendi store'u, ve medya-CDN fetch yolu için bu WhatsApp'a özgü olanı. Bu raporun daha önceki hiçbir bölümü TLS session-resumption durumunu kapsamadı.

**Seviye**: found (2.26.34.4 capture'ı; sınıf adı ve alanlar 2.27.2.2 smali'sinde yeniden okundu, yukarıya bakın) — dosya-adı-anahtar şeması, JSON sarmalayıcısı, sınıf adı, alan adları, iki cache örneği. Ham `psk` secret byte'ları ve tam çözülmüş nesne burada yazıya geçirilmedi (canlı anahtar materyali); bağımsız olarak test edilmedi.

### 9.3 İkincil hesaplar (found)

`getDir("account_switching")` (= `app_account_switching/`), `active_account`'ı (aktif dizin id'si, `C00W`) ve hesap listesini (`C25160AsA`) tutar. İkincil bir hesabın verisi `<dataDir>/accounts/<dirId>/{databases,files,cache}`'de yaşar (`C28025CFb`) ve medyası `<root>/accounts/<dirId>` altındadır; default hesap normal dizinleri kullanır. `account_switcher.db` ve multi-account pref'leri paylaşılır.

### 9.4 Harici medya kökü (found)

`<root>/Media/WhatsApp <Kategori>/`, kategoriler `Images`, `Video`, `Audio`, `Documents`, `Voice Notes`, `Video Notes`, `Animated Gifs`, `Stickers`, `Sticker Packs`, `Profile Photos`, `Backup Excluded Stickers` (`AbstractC26994Bml`), alt klasörler `Sent`, `Private`, `.Thumbs` (`*.prog.thumb.jpg`, `C0I1.A08`), `.Shared`, `.nomedia` işaretleri. `message_media.file_path`, kökten sonraki kısmı saklar.

---

## 10. Cihazda tutulan log'lar ve telemetri

### 10.1 Log'lar (found)

| Dosya | Detay |
|------|--------|
| `files/Logs/whatsapp.log`, `whatsapp.tmp` | metin log, başlık `==== logfile version=2.26.41.6 level=4 ====`; rotation, bir tarihle `.gz`'ye sıkıştırır (`Log.rotate`, `AbstractC28128CKx.A00`). `C24971Ap6`, destek / bug-report export'u için `Logs`'u db dizini ile birlikte toplar |
| `app_minidumps/`, `<dir>/minidumps`, `crash_upload/` | native crash dump'ları ve upload staging'i (`C0FQ`, `JJ1`, `CKN`, `ExceptionsUploadService`) |
| `anr_report_<n>.dmp`, `anr_shared_prefs` | ANR raporları (`C45432Jrw`) |
| `cache/qpl`, `app_qpl` | QuickPerformanceLogger izleri |

### 10.2 Telemetri motorları

| Yol | Motor | Kanıt |
|------|--------|--------|
| `files/wam/` | `WAJContextInitWAMRuntime`'a (JNI) geçirilen WAM runtime dizini | `RunnableC29323CoA`; `dropped_wam_events` ve `wam_prefs` pref'leri |
| `files/falco/` | `libffsingletonmerged.so` içindeki event logger | aşağıdaki native string'ler |
| `files/mobileconfig/` | Mobile Config store'u | `C053409d` |

Falco SQLite dosyası `FFLogger.sql` (konum inferred: Java `files/falco/`'yu oluşturur, dosya adı native kütüphanede bir string'dir): native schema string'lerinde bulunan tablolar (found): `event`, `buffer_event`, `upload` (`request_data`, `num_events`, `is_compressed`, `compression_method`), `claim` (`principal_subject_hash`, `claim`, `expires_at`), `collection_constraint`, `event_config` (`event_config_hash` UNIQUE, `event_name`, `sampling_rate`, `collection_constraint_ref`, `is_deidentified`), `checksum`, `amendment_outbox`, `event(requested_latency)` üzerinde indeks `event_0`; `batch`, `identities_hash` ile join olur. (2.27.2.2 yenilemesinde düzeltildi: `amendment_outbox` bir `FFLogger.sql` tablosu değildir. Aynı native kütüphanedeki ayrı bir bladerunner request-stream outbox store'unun string'idir (`xplat/bladerunner/requeststream/outbox/SqliteAmendmentOutboxStore.cpp`, `rs_amendment_outbox`) ve bir 49.6 cihazının `FFLogger.sql`'inde yoktur; bu store'un bir dosyaya kalıcı yazıp yazmadığı `unknown`'dır. 49.6 cihazının `FFLogger.sql`'i ayrıca SQLite user_version 18'e, ek `event`/`buffer_event` kolonlarına `device_timezone`, `device_utc_offset_sec`, `clock_offset_*` ve `event_1`, `event_2` indekslerine sahiptir. 2.27.2.2'de `libffsingletonmerged.so`'nun (2.419.144 B) `CREATE`/`ALTER` string kümesi 49.6 ile aynıdır, found.) `fflogger_health_counters.bin`, kendi kendini ölçen sayaçları tutar (`mobile_health_counters`). Java tarafı sadece dizini oluşturur.

#### 10.2a `files/lacrima/` — Lacrima experiment-flag cache'i (yeni, found; 2.26.34.4 ile sınırlı, cihaz capture'ı 2026-08-28)

`ab-props`'tan (8.3) çok daha küçük, native kod tarafından desteklenen (`decompressed/libs.spo/liblacrimajni.so`, 2.26.34.4 capture'ında 191 KB; 2.27.2.2 `Libs/`'inde 163.144 B, 2.27.2.2'de değişti) ikinci bir cihaz üstü experiment-flag mekanizması, ve ona eşlik eden üst seviye dosyalar `lacrima_boot_count`, `lacrima_poison_flag`, `lacrima_divergence_count` (son ikisi 2.27.2.2'de `.tmp` varyantlarıyla smali literal'i olarak görüldü; found). Dosya `experiments.bin.tmp` üzerinden atomik olarak yazılır ve atomik rename başarısız olursa doğrudan yazılır. 2.27.2.2'de yeni bir `libmlock.so` (42.048 B, found) `MLockedFile.mlockBuffer/munlockBuffer`'ı destekler ve mlock init başarısız olduğunda kod düz bir mapped dosyaya geri düşer ("buffer'ı RAM'de sabitler" adlardan inferred).

`files/lacrima/experiments.bin` (59 B) + `experiments.bin.lock` (0 B, boş). Byte düzeni (found, tam dosya okuması, 2.26.34.4 capture'ı). **Düzeltilmiş okuma (2.27.2.2'de değişti, found: 2.27.2.2 reader'ı magic `0x4c455850`'yi kontrol eder, sürüm byte'ının 1 olmasını şart koşar, bir `short` sayı ve `short` ad uzunlukları, tipli değerler ve bir CRC32 trailer okur, "CRC mismatch"te dosyayı siler; yakalanan byte'lar bu parse'a tam uyar):** 4-7 offset'lerinin önceki little-endian u16 okuması yanlıştı.

| Offset | Byte'lar | Anlam |
|---|---|---|
| 0-3 | `"LEXP"` (ASCII) | magic (`0x4c455850`), muhtemelen "Lacrima EXPeriments" |
| 4 | `0x01` | format sürümü = 1 (tek byte) |
| 5-6 | `0x0002` (u16 BE) | girdi sayısı = 2 |
| 7-8 | `0x0012` (u16 BE) | ad uzunluğu 18 |
| 9-26 | `"wa_lacrima_enabled"` | flag adı (18 B ASCII) |
| 27 | `0x00` | değer tip byte'ı (reader byte / short / int / long değerleri destekler; tip `0` = 1 byte'lık değer bu dosyadan inferred) |
| 28 | `0x00` | değer (sıfır) |
| 29-30 | `0x0016` (u16 BE) | ad uzunluğu 22 |
| 31-52 | `"wa_lacrima_keep_legacy"` | flag adı (22 B ASCII) |
| 53 | `0x00` | değer tip byte'ı |
| 54 | `0x00` | değer (sıfır) |
| 55-58 | `56 65 2f 5d` | CRC32 trailer (2.27.2.2'de değişti: checksum'ı reader doğrular; önceki "çözülmedi" notu geçersizdir; CRC kapsam aralığı burada yeniden hesaplanmadı) |

Yakalanan hesapta her iki flag de kapalı/devre dışı okunuyor (tüm değerler sıfır). `ab-props`'tan (8.3) farklıdır: burada küçük, magic-etiketli, isim-indeksli bir binary blob var ve 2 girdisi var, orada binlerce sayısal-kodlu satır var; ikisi arasında paylaşılan bir adlandırma veya wire format doğrulanmadı.

**Seviye**: found (tam 59 byte'lık dosya okuması; düzen 2.27.2.2 smali'siyle çapraz kontrol edildi). Unknown: her değer-tipi kodunun anlamı (yalnızca tip `0` gözlendi) ve CRC kapsam aralığı.

### 10.3 Kendi kendini ölçme

wa.db `wa_storage_monitoring_data` / `_jobs` (`db_name`'e göre tablo başına boyutlar ve kullanılmayan byte'lar) ve pref-yükleme istatistikleri (8.1), client'ın kendi depolaması hakkında tuttuğu telemetridir. WAM event pipeline'ının kendisi burada kapsam dışıdır.

---

## 11. Ne siliniyor, ne zaman

### 11.1 İşlemler

| İşlem | Giriş (2.26.41.6) | Etki |
|-----------|-------------------|------|
| Hesap sil / yerel veri sıfırlama | `C25007Aph.A0L` sonra `A02` (`removeDatabasesAndResetState`) | tam yerel wipe, 11.2 |
| Companion kaldırıldı | `C25007Aph.A0M` (`deleteCompanionCleanup`) | `ActivityManager.clearApplicationUserData()` (fallback `pm clear <package>`, `A02`'ye fallback) |
| Yeniden kaydol | `RegistrationManager.A06` (`reregister reason=`) | kayıt pref'lerini ve `me`'yi temizler, 11.3 |
| Cihazdan unregister | `RegistrationManager.A0F` | bağlantıyı `should_unregister=true` ile durdurur, `me`'yi siler, durumu temizler |
| Logout (primary, multi-account ile) | `LogoutManager` (`AccountLogoutMutation`, w:mex) | sunucu logout'u, hesap logged-out olarak işaretlenir; veri, kullanıcı logged-out hesabı kaldırana kadar durur (11.4). İlk adımın yerel olarak bir şey silip silmediği izlenmedi (unknown) |
| Logged-out hesabı kaldır | `LogoutManager.removeLoggedOutAccountWithCleanup` | hesap girdisini kaldırır, sonra `deleteDefaultAccountDirectories` veya `deleteSecondaryAccountDirectories`, sonra GMS backup durumu |

### 11.2 Hesap silme (`C25007Aph.A02`, found)

| Hedef | Eylem |
|--------|-------|
| Bellek içi store'lar, özellik yöneticileri | temizlenir; `last_contact_full_sync` = -1 |
| Veritabanları | her helper'ın silmesi (`A0D`, `A0N`): msgstore `C0HC` üzerinden (`msgstore-manager/deletedb/result`), wa.db (`deleteaccountconfirm/wa-db-delete-incomplete`, dosyalar kalırsa bir hatadır), commerce, `emojidictionary`, dil-paketi store'u, `MediaJobDataStore`, history-sync store'ları, business directory (`files/biz_directory`) |
| `files/` | `decompressed` hariç tüm girdiler; flag `z` ayarlıysa (companion yolu) `Logs` korunur |
| Harici kök | `Backups/` kaldırılır ve boş yeniden oluşturulur, `Databases/` dosyaları kaldırılır (`AbstractC28132CLd.A04`), yalnızca harici depolama durumu kullanılabilirse |
| `com.whatsapp_preferences` | `clear()` sonra `version`, `2.26.41.6` ile yeniden yazılır |
| `backup_prefs` | `clear()` ama `last_seen_app_version` ve `device_backup_integration_enabled` geri yüklenir |
| `chatCounts` | `thread_user_secret` hariç tüm anahtarlar kaldırılır (`RP5.A0A`) |
| Diğer pref'ler | `avatar_prefs`, kayıt ve VerifyPhone dosyaları, companion kaydı (`registration_device_id`, `companion_registration_state` = 0), birkaç özellik pref'i |
| WebView | cookie'ler ve web storage silinir, multi-profile mevcutsa isimli profiller için de |

### 11.3 Yeniden kaydol / unregister (found)

`RegistrationManager.A0I`, `registration_jid`, `registration_lid`, `cc`, `ph` ve `registration_wipe_info_timestamp`'ı kaldırır; `A0A`, iki kayıt ekranının pref'lerini temizler; `me` dosyası kaldırılır (`rm-me`).

### 11.4 Logged-out sohbetler diyaloğu (`FilesDeletionUtility`)

Logged-out kullanıcının harici kökünü, `cacheDir`'i, `decompressed` hariç `filesDir`'in her girdisini, ikincil-hesap dosyalar dizinini siler, sonra DB helper'larının silmesini çağırır; başarısız bir wa.db silmesi throw eder ve diyalog bir hata raporlar (`FilesDeletionUtility/deleteInternalFiles/wa-db-delete-incomplete`).

### 11.5 Multi-account dosya silme (`AccountSwitchingFileManager.deleteDefaultAccountDirectories`)

Default hesap için: `shared_prefs`, bir allow-list hariç silinir; `databases`, `account_switcher.db` (ve suffix varyantları) hariç silinir; diğer dizinler bütün olarak kaldırılır.

---

## 12. Baileys notları (inferred eşleme)

Baileys, kimlik bilgilerini ve anahtarlı bir store'u tutar (`creds`, pre-key, session, sender-key, app-state-sync-key / -version, lid-mapping, device-list, tctoken). Android üzerindeki kavramsal karşılıkları (inferred; hiçbir kod bunları bağlamaz):

| Baileys durumu | Android depolaması |
|---------------|-----------------|
| `session`, `pre-key`, signed pre-key | `axolotl.db` `sessions`, `prekeys`, `signed_prekeys` (+ Android'de `kyber_prekeys`) |
| `sender-key`, `sender-key-memory` | `axolotl.db` `sender_keys`; msgstore `group_participant_device`'te cihaz başına dağıtım |
| app-state sync key / version | `sync.db` `crypto_info` (`key_data`, `epoch`), `collection_versions` (`lt_hash`) |
| lid eşlemesi | msgstore `jid_map` (+ `lid_display_name`) |
| cihaz listesi | msgstore `user_device`, `user_device_info` |
| `tctoken` | wa.db `wa_trusted_contacts(_send)` |
| `creds.me`, registration id, ADV | `files/me`, pref `adv_*`, `identities` satırı |

Bir Baileys session'ının `message` tablosunun bir karşılığı yoktur; onun auth state'ini silmek 11'deki wipe'ın karşılığıdır ve yeni bir link gerektirir.

5.1, yukarıdaki `noiseKey` / `signedIdentityKey` / `registrationId` / `signedPreKey` satırlarını ve `session` / `pre-key` migration'ını inferred'den tested/found'a yükseltir, doğrulanmış bir decrypt algoritması ve canlı bir migration testiyle — WhatsApp 2.26.36.1 ile sınırlı, 2.26.41.6'ya karşı yeniden doğrulanmadı.

---

## 13. Hata durumları ve tuzaklar

| Belirti | Neden | Düzeltme / not |
|---------|-------|-----------|
| `msgstore/upgrade version 1 to N` hiç görünmez | msgstore `user_version` her zaman 1'dir | gerçek schema durumu için `props.msgtore_db_schema_version`'ı okuyun |
| msgstore "restored-db-not-indexed" / `RestoredIndexesPending` | DB yedekten restore edildi; indeksler lazy olarak oluşturulur | `props` anahtarları `MessagesDBHelper_*`; işlem asenkron olarak tamamlanır |
| `still-corrupt-after-repair`, `delete-superseded-by-new-repair` | integrity kontrolü başarısız oldu (`C0HC.checkhealth`) | `startup_prefs`'te kuyruğa alınır `pending_repair_*`; `force_db_check` |
| update sonrası wa.db aniden boş | upgrade switch'i tabloları düşürdü (sürüm 3'ten 94'e) veya schema hash'i değişti | wa.db, sunucudan ve adres defterinden yeniden inşa edilebilir |
| `deleteaccountconfirm/completion-blocked/wa-db-files-remain` | wa.db dosyaları silinemedi | yeniden deneyin; wipe `Be5` ile iptal olur |
| Restore bir yedeği reddediyor (`has-jid-user-mismatch`) | `BackupMetadata.jid_suffix`, hesaptan farklı | aynı numarayla restore edin |
| `backup-file-crypt15/prefix null` | dosya boş veya crypt15 değil | delimited prefix'i kontrol edin (7.2) |
| `vault backup key present but could not be read` | `vault_backup.key` okunamıyor | kod, kurtarılabilir bir dosyanın üzerine yazmamak için yenisini basmayı reddeder |
| `Pref not allowed to instantiate using SharedPreferencesFactory` | yalnızca-multi-account pref'i yanlış factory ile oluşturuldu | `MultiAccountSharedPreferencesFactory` kullanın |
| Logged-out bir hesabın verisi kalır | logout, hesap verisini silmez (11.1) | hesabı açıkça kaldırın |

---

## 14. Karıştırılmaması gerekenler

| Karıştırılmamalı | Fark |
|----------------|-----------|
| `msgstore.db` vs `wa.db` | mesajlar, sohbetler ve `jid` satırları vs kişiler, blocklist'ler, trusted-contact token'ları, business ve integrity cache'leri; JID satır id'leri yalnızca msgstore'da bulunur, wa.db anahtarları ham JID string'leridir |
| `jid._id` vs ham JID | `*_jid_row_id` kolonları msgstore satır id'leridir; `wa_*` tabloları `jid` TEXT kullanır |
| SQLite `user_version` vs schema sürümü | msgstore her zaman 1; wa.db 95; schema, `props`'ta (msgstore) bir hash veya (wa.db) bir etikettir |
| Android auto-backup vs sohbet yedeği | auto-backup her şeyi hariç tutar; sohbet yedeği uygulamanın kendi `crypt15` dosyasıdır, harici kökte |
| crypt15 dosyası vs anahtar dosyaları | ciphertext `Backups/`'ta; anahtarlar `files/*.key`'de (asla aynı klasörde değil) |
| `com.whatsapp_preferences` vs `_light` | düz Android pref'leri (bir sürüm anahtarına wipe edilir) vs `C09E` tarafından kullanılan özel implementasyon dosyası (identity, gizlilik, flag'ler) |
| `ab-props` vs `wa_props` | AB experiment kodları (pref'ler) vs sunucu hesap prop'ları (wa.db tablosu) |
| Logout vs hesap silme | logout hesabı işaretler; silme DB'leri, dosyaları, Backups'ı, pref'leri wipe eder (11) |
| Falco vs WAM | Falco, native bir kütüphanedeki SQLite event logger'dır; `wam/`, WAM runtime dizinidir; ikisi de telemetridir |
| Üçüncü taraf mod'lardan dosyalar | ekstra veritabanları, stanza log'ları veya hook tanı dosyaları stok uygulama tarafından oluşturulmaz ve kapsanmaz |
---

## 15. Düzen ve yaşam döngüsü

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

## 16. Kapsanmayanlar ve bilinmeyenler

| Konu | Durum |
|-------|--------|
| 306 + 422 tablo sınıfının, kontrol edilenlerin ötesindeki tablo başına DB ataması | set boyutları found; her sınıfın DI grafiğiyle veritabanına eşlemesi izlenmedi (FK'lerden ve adlardan inferred) |
| Helper fonksiyonlarla kurulan tablolar için kolon tipleri, default'lar ve NOT NULL | decompiler bazılarını atlar; sadece adlar listelenmiştir |
| Kalan ~250 msgstore tablosu, kalan wa.db ve status.db tabloları | ailelerde adları listelenmiştir; kolonlar çıkarılmamıştır |
| crypt15 ciphertext formatı, KDF, MAC; `BackupPrefix` alt mesajlarının içeriği | unknown |
| Özel pref implementasyonunun diskteki standart-XML formatı | doğrulanmadı |
| Her pref dosyasının tam anahtar listesi (yüzlerce anahtar) | yalnızca 8.3'te adlandırılan dosyalar ve anahtarlar |
| `C00G` flag'lerinin, add-on tip id'lerinin, `registration_state` değerlerinin anlamı | kısmen adlandırılmış |
| `sync.db`, `chatsettings.db`, `stickers.db`, `commerce.db`, `daily_metrics.db`, `location.db` sürümleri | çözülmedi |
| `files/rc2`, `files/key`'in amacı | `rc2` inferred; `key` çözülmedi |
| Primary logout'un tek başına yerel veriyi silip silmediği | izlenmedi |
| Runtime davranışı, dosya boyutları, WAL içeriği | yalnızca statik analiz |

---

## 17. 2.27.2.2 delta'sı ve yeniden doğrulama

WhatsApp 2.27.2.2'ye (consumer; versionCode 270200200) karşı yenileme, yalnızca statik, hiçbir şey canlı test edilmedi. Kaynaklar: research archive `Protocols/local-storage-{schema,prefs,cache,telemetry}` yeniden-doğrulama bölümleri (2026-12-30), bir 2.26.49.6 cihaz yapı pull'u (yalnızca dosya/tablo/kolon adları) ve 2.27.2.2 apktool ağacının doğrudan smali/`strings` kontrolleri. 1-16. bölümlerdeki class id'leri 2.26.41.6'dır ve her build'de döner; yeniden çözülmediler. Rapor başlığı 2.26.41.6'da kalır: 2-4 ve 6-7. bölümlerdeki tablolar, kolon listeleri ve class id'leri 2.27.2.2'ye karşı yeniden okunmadı, bu yüzden dokunulan her iddia satır içi bir etiket taşır. Hiçbir 2.27.2.2 data root'u yoktur, bu yüzden sayılar, boyutlar ve dizin içerikleri bu build için `unknown`'dır.

### 17.1 2.27.2.2'de (veya 2.26.41.6'dan beri) değişenler

| Öğe | 2.26.41.6 raporu | 2.27.2.2 / daha yeni | Seviye |
|------|------------------|------------------|------|
| `startup_migrated_version` hedefi | 20 | 21 (`WaStartupSharedPreferences`'ta `0x15` karşılaştırması) | found |
| TLS resumption PSK sınıfı | `WatCache$WsPsk` (34.4) | `com.whatsapp.net.tls13.WtCachedPsk`; JSON'a `certs` dizisi eklendi | found |
| `experiments.bin` düzeni | u16 LE sürüm/sayı, sondaki byte'lar çözülmemiş | sürüm byte'ı, u16 BE sayı ve uzunluklar, CRC32 trailer | found |
| `liblacrimajni.so` boyutu | 191 KB (34.4) | 163.144 B | found |
| Yeni `libmlock.so` (42.048 B) | yok | Lacrima mapped dosyası için `MLockedFile`'ı destekler | found; amaç inferred |
| Gönderilen native kütüphaneler | 79 (34.4) / 84 (49.6) | 89 | found |
| Falco clock-sync damgaları (`libffsingletonmerged.so`, 2.419.144 B) | yok | `clocksync.stamp.v2.{boot,tag}`, `stamp_hash_failed`, `javax/crypto/Mac` ve `SecretKeySpec` referansları kaldırıldı; `meta.bootidentity.v1.{boot_id,boot_start,process_id,tag}`, `stamp_boot_identity_mismatch`, `stamp_boot_start_outside_tolerance`, `stamp_taken_near_boot`, `setClockSyncInBackground` eklendi; `edge_transport_*` nedenleri `_cancelled`, `_network_changed`, `_not_ready`, `_request_refused`, `_retry_refused`, `_timed_out` eklendi. Damga tag'inin hâlâ anahtarlı olup olmadığı `unknown`'dır | found (yalnızca string'ler); yorum unknown |
| msgstore / diğer tablo sayıları | 306 sınıf | bir 49.6 cihazında 332 tablo (+24, hiçbiri kaldırılmamış); `wa.db` 107, `status.db` 33, `axolotl.db` 17 | found (49.6 cihazı) |
| `amendment_outbox` | bir `FFLogger.sql` tablosu olarak listelenmişti | ayrı outbox store, 49.6 cihazının `FFLogger.sql`'inde yok | found / kalıcılık unknown |
| Bir 49.6 cihazında yeni veya değişen dosyalar (2.26.41.6 taramasında yok) | yok | `events.db`; `files/` girdileri `DATA_ServerControlledParametersManager.data.v1.com.whatsapp`, `SavedClientParameters.data.cs`, `dynamic_string_bundle.langpack`, `dynamic_string_bundle.adopted.langpack` (`dynamic_string_bundle.langpack` literal'leri 2.27.2.2 smali'sinde var), `encrypted_backup.key`, `password_data.key` (Java-serialized); `accounts/<id>/` altında ikinci bir hesap; tek bir generation'lı `mobileconfig` data dizini | found (49.6 cihazı); 2.27.2.2 düzeni unknown |

### 17.2 2.27.2.2'de değişmediği yeniden doğrulananlar

| İddia | Kanıt (2.27.2.2) | Seviye |
|-------|---------------------|------|
| `wa.db` sürüm 95, `status.db` sürüm 2, `axolotl.db` sürüm 40, `companion_devices.db` sürüm 27 | DB helper'larında bulunan sürüm literal'leri ve sabitleri | found |
| msgstore opener'ı `PRAGMA synchronous=NORMAL` ayarlar ve `cache_size`'ı flag **20777**'den (`0x5129`) alır; `enable-secure-delete/error/not-enabled` string'i mevcut | msgstore helper smali'si | found |
| `thumb_decoded_cache` boyutu 52428800 (50 MiB) | cache adının yanındaki `0x3200000` sabiti | found |
| Post-quantum axolotl adları (`kyber_prekeys`, `next_kyber_prekey_id`, `last_resort_key`, `direct_distribution`, `message_base_key`, `sender_keys`, `signed_prekeys`) | smali literal'leri | found |
| msgstore tabloları `group_root_key_mapping`, `feature_key_store`, `message_quarantine`, `tee_chat_request_table`, `tee_message_info_table`; `msgtore_db_schema_version`, `MessagesDBHelper_*` props anahtarları | smali literal'leri | found |
| Yedek/anahtar dosya adları `encrypted_backup.key(_id)`, `password_data.key`, `vault_backup.key`, `prf_derived_root_key`, `secret_code.key`, `chat_transfer_settings.json`, `msgstore-increment-`; hata string'leri `has-jid-user-mismatch`, `backup-file-crypt15/prefix null` | smali literal'leri | found |
| Pref anahtarları `thread_user_secret`, `force_wadb_check`, `pending_repair_gate_suppressed`, `client_static_keypair_pwd_enc`, `signed_prekey_id_seed_migration_completed`, `previously_logged_out_from_primary`, `ohai_key_config`, `critical_event_client_prefs`, `syncd_prefs` anahtarları, `route_selector_prefs` `media_conn` alanları | smali literal'leri (syncd ve ToS anahtar literal'leri başka sınıflara taşındı, davranış değişmedi) | found |
| Wipe yol adları `deleteaccountconfirm`, `FilesDeletionUtility`, `removeLoggedOutAccountWithCleanup`, `account_switching`; log başlık literal'i `==== logfile version=` | smali literal'leri | found |
| `sqlite_vec.db`, `wa_storage_monitoring_data` | smali literal'leri | found |
| Falco `FFLogger.sql` / `fflogger_health_counters.bin` `libffsingletonmerged.so`'ya aittir; FFLogger tablo kümesi 49.6'ya göre değişmedi | native string'ler | found |
| WAEnhancer tarzı artifact'lar (`wae_stanzas`, `com_waenhancer`, `Unobfuscator*`, `devtrace_logs`) stock APK'da yoktur | 2.27.2.2 smali ve asset'lerinde string'lerin yokluğu (yalnızca yokluk) | found |

### 17.3 2.27.2.2 için yeniden doğrulanmayanlar

3, 4 ve 6. bölümlerin kolon listeleri; 306 / 422 / 88 sınıf sayıları; 7.2'nin `BackupPrefix` ve `BackupMetadata` alan numaraları (proto alanlarının string literal'i yoktur; 2.27.2.2 proto diff'i bir yedek değişikliği listelemez); 5.1'in `keystore.xml` decrypt sabiti `C0UI.A0X` (sürüme özgü, yalnızca 2.26.36.1'de tested); 11. bölümün wipe class id'leri; bir 2.27.2.2 kurulumundaki dosya boyutları, `libs.spo` içeriği ve dizin içerikleri.
