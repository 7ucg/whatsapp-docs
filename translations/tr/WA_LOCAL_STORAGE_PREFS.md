<!-- src-sha1: 5176949bb63572f741aea9c499cc8e25ba1eb9cd -->
# WhatsApp Local Storage: Shared Preferences — Full RE Report
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** Android `shared_prefs/` XML kataloğu: factory ve adlandırma mekanizması, alana göre dosya envanteri (sahip/yazıcı/okuyucu ve veri kaynağı ile), yapısal olarak önemli dosyaların anahtar aileleri ve değer tipleri, güvenlik/kimlik bilgisi tutan prefs'ler (yalnızca anahtar adları), AI ToS flag kataloğu, 2.26.34.4'ten 2.27.2.2'ye sürüm başına drift, üçüncü taraf ve mod'a ait dosyalar, çoklu hesap düzeni

---

## 1. Genel Bakış

`shared_prefs/*.xml`, cihaz üstü deponun küçük anahtar/değer katmanıdır: Android `SharedPreferences` XML'i (`boolean | int | long | float | string | set` girdilerinden oluşan bir `<map>`), her özellik sahibi için bir dosya. SQLite veritabanları, yedekler, `files/` ve cache'ler [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) içinde ele alınır (8. bölümü kısa factory + anahtar tablosudur; bu rapor tam kataloğdur ve prefs konusunda onun yerine geçer). Bu rapor dosya envanterini, sahipleri, veri kaynağını ve sürüm başına drift'i ekler.

| Konu | Nerede |
|-------|-------|
| Factory, adlandırma, özel kümeler | bölüm 2 |
| Sürüm başına kanıt tabanı | bölüm 3 |
| Alana göre tam dosya kataloğu | bölüm 4 |
| Yapısal dosyaların anahtar aileleri (ab-props, light prefs, startup, syncd, media_conn, ...) | bölüm 5 |
| Kimlik bilgisi / anahtar tutan prefs'ler (yalnızca adlar) | bölüm 6 |
| AI ToS flag kataloğu | bölüm 7 |
| Telemetri / günlük metrik prefs'leri | bölüm 8 |
| Üçüncü taraf ve mod'a ait dosyalar | bölüm 9 |
| Sürüm drift'i, çoklu hesap düzeni | bölüm 10-11 |
| Önemli ayrımlar, notlar ve sınırlar | bölüm 12-13 |

Araştırma arşivi sözleşmesine göre seviyeler: `found` = bir cihaz veri kökündeki prefs dosyasında veya APK'da string literal / çağrı noktası olarak okundu; `inferred` = adlardan ve akıştan çıkarıldı; `unknown` = çözülemedi. Buradaki hiçbir şey runtime'da `tested` değildir. Tüm analiz statiktir (APK smali/JADX artı cihaz veri köklerinin yalnızca anahtar adı okumaları). **Hiçbir değer yeniden üretilmez**: telefon numarası, JID, token, anahtar baytı, görünen ad, e-posta adresi veya kullanıcıya özel zaman damgası yok; yalnızca anahtar adları, değer tipleri, dosya adları ve hassas olmayan yapısal sabitler (enum id'leri, sentinel'ler, protokol parametre id'leri).

Çapraz bağlantılar: AB props wire formatı [WA_AB_PROPS.md](WA_AB_PROPS.md); app-state sync [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md); Noise statik anahtarları [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md); OPAQUE / hesap güvenliği [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md); istemci bütünlüğü / WAFFLE [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md); tctoken salt [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md); medya rotası [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md); username [WA_USERNAME.md](WA_USERNAME.md); Meta AI [WA_META_AI.md](WA_META_AI.md); Hatch/Muse [WA_HATCH_MUSE.md](WA_HATCH_MUSE.md); WAM telemetrisi [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md); interop [WA_INTEROP.md](WA_INTEROP.md); mod tespiti [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md).

---

## 2. Mekanizma

### 2.1 Factory ve adlandırma

| Gerçek | Tier | Sürüm |
|------|------|---------|
| Prefs doğrudan değil, bir wrapper üzerinden açılır: `C033100h.A02(ctx, "<name>")`, `c00r.A05("<name>")` çağırır | `found` | 2.26.36.1 |
| Çoğu sahip dosyayı bir factory lambda'sı (`new C34481Ye(this, <caseNo>)`, `invoke()` case'i prefs'i döndürür) üzerinden tembel (lazy) açar; bu alanı tutan sınıf sahip/yöneticidir | `found` | 2.26.36.1 |
| `C00S` (SharedPreferencesFactory, `A04(C00G, name)`), `<dataDir>/shared_prefs/<name>.xml` üzerinde özel bir implementasyon (`C052308r` dosya wrapper'ı) döndürür; dizin oluşturulamazsa sistemin `getSharedPreferences(name, 0)` çağrısına düşer | `found` | 2.26.41.6 |
| Özel işlem gören ad kümeleri `AbstractC051008e` içinde durur (`A02`/`A03` flag kümeleri, `A00`/`A01`/`A04` kapsamlı kümeler); `C00G(boolean,boolean,boolean)` flag'lerinin semantiği | `unknown` | 2.26.41.6 |
| `A05` kümesi bu factory tarafından oluşturulmamalıdır: `multi_account_metadata`, `group_history_usage`, `hatch_group_agent`, `hatch_group_agent_debug`, `smb_token_lockout_cooldown` (hata metni: `Pref not allowed to instantiate using SharedPreferencesFactory, use MultiAccountSharedPreferencesFactory`). Hata literal'i smali'de (`X/03g`) ve beş adın tamamı hâlâ mevcut | `found` | 2.26.41.6; literal'ler 2.27.2.2'de yeniden kontrol edildi |
| Ana dosya adları `AbstractC051108f`'ten türer: `com.whatsapp_preferences`, `com.whatsapp_preferences_light` | `found` | 2.26.41.6 |
| `SharedPreferencesUsageRepository` (`C052508t`), prefs dosyası başına yükleme süresini kaydeder (`load`, `load2`); `ab-props`, `ab-props-back-up`, `ab-prechatd-props`, `ab-props-backup`, `dropped_wam_events`, `keystore` atlanır (prefs'lerin kendileri hakkında telemetri) | `found` | 2.26.41.6 |
| `C09E` (kullanımdan kalkmış "Me"/prefs god-class), `com.whatsapp_preferences_light` dosyasını sarar (`C1WL` case 23); `C1DH`, `C56902Wq`, `C0G1` wrapper'ları bu tek dosyanın görünümleridir | `found` | 2.26.41.6 |
| Varsayılan `com.whatsapp_preferences` düz Android dosyasıdır; `chatCounts` ayrı bir dosyadır (`RP5`) | `found` | 2.26.41.6 |
| Bazı adlar runtime'da oluşturulur ve tek bir literal'leri yoktur: `acs_token_` + servis adı (`AcsTokenRepository`), `tos_acceptance_state_` / `tos_last_refresh_timestamp_` + `20210210` soneki, `ab_table` rebuild adları | `found` | 2.26.36.1 / 2.27.2.2 |
| Factory implementasyonunun disk formatı (standart Android XML mi?) factory kodunda görünmez (yalnızca uzantı); cihaz veri kökleri standart Android XML gösterir | factory kodu `unknown`; dosyalar `found` | 2.26.41.6 / cihaz |

### 2.2 Katalogda kullanılan kaynak etiketleri

| Etiket | Anlamı |
|-----|---------|
| `WA` | dosyanın sahibi WhatsApp'ın kendi kodudur |
| `3P` | üçüncü taraf kütüphane (Google/Firebase/WebView), WhatsApp kodu değil |
| `Meta` | WhatsApp'a gömülü Meta paylaşımlı kütüphanesi (`lacrima`) |
| `MOD` | WhatsApp değil: WAEnhancer tarzı mod artefaktı (bölüm 9.2) |

Bölüm 4'te kullanılan veri kaynağı sözlüğü: **server** (IQ/GraphQL/MEX yanıtı, config push), **user** (ayarlar/girdi), **local** (sayaçlar, günlük rollup'lar, migration flag'leri), **native** (JNI üzerinden bir `.so`'dan yazılır). Araştırma arşivi bir çağrı noktası gösteriyorsa kaynak `found`, aksi halde sahibin rolünden `inferred`.

---

## 3. Kanıt tabanı

| Kaynak | Sürüm | İçerik | Tier |
|--------|---------|---------|------|
| Test hesabı veri kökü, 190 dosya | 2.26.34.4 | örneklenen 25 dosyanın dosya adları, anahtar adları, değer tipleri | `found` (cihaz) |
| Test hesabı veri kökü, 193 dosya | 2.26.36.1 | 193 dosyanın tamamı yapısal olarak tarandı; 15 güvenlik açısından önemli dosyanın elle sahip/yazıcı/okuyucu izi | `found` (cihaz + JADX) |
| Smali/JADX anahtar adı literal'leri | 2.26.41.6 | factory, [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) bölüm 8'in anahtar tabloları | `found` |
| Literal yeniden kontrolü (smali) | 2.26.49.6 | ab-props sys anahtarları, syncd, media_conn, ToS enum, OHAI, keystore | `found` |
| Cihaz yapı çekimi (`app-data-root`, 2.26.47.5'ten yükseltilmiş) | 2.26.49.6 | 261 üst düzey dosya, 158 hesap başına dosya; yalnızca adlar | `found` |
| Smali literal yeniden kontrolü, consumer apktool ağacı | 2.27.2.2 | aşağıdaki tüm kararlı anahtarlar; dosya sayıları ve değerler okunamaz (veri kökü yok) | `found` |
| Spot kontrol, consumer + Business apktool ağaçları | 2.27.2.2 | dosya adı literal'leri iki build'de de mevcut (bölüm 10.3) | `found` |

Bu raporda obfuscate edilmiş sınıf id'leri (`C266012a`, `X/0jX`, ...) göründükleri sütun veya cümle ile sürüm etiketlidir: bölüm 4 ve 6'daki id'ler, kendi etiketiyle bir 2.27.2.2 id'si verilmedikçe **2.26.36.1**'dir. Id'ler build başına döner ve 2.27.2.2 için yeniden çözülmedi; yalnızca bulucudurlar.

---

## 4. Alana göre dosya kataloğu

Sahip = dosyayı açan sınıf (2.26.36.1 id'leri). Alan başına sayılar 2.26.36.1 envanterindendir (193 dosya); 2.26.49.6 cihazında 261 üst düzey dosya vardır (bölüm 10).

### 4.1 Feature flag'ler / deneyler

| Dosya | Sahip (36.1) | Kaynak | İçerik / kullanım | Kaynak etiketi |
|------|--------------|--------|---------------|-----|
| `ab-props` | `C048807t` (ABProps) | server (IQ/GraphQL) + statik varsayılanlar | sayısal config koduyla anahtarlanan A/B değer cache'i | WA |
| `ab-props-backup` (ve `ab-props-back-up` ad literal'i) | `C048807t` | `ab-props`'un eski anlık görüntüsü | fallback cache | WA |
| `ab-prechatd-props` | `C05920Cd` | server (pre-chatd) | pre-chatd flag'leri + exposure anahtarları | WA |
| `ab-private-abprop` | `C0E7` | server (özel varyant, `PrivateABExpFetcher`) | özel deney kayıt tutma | WA |
| `groupAbProps` | `C3YJ` (GroupABPropertiesManager) | grup JID başına server IQ | grup düzeyi A/B props | WA |
| `ab_table_init_prefs` | `AbTableInit` | local | adres defteri rebuild init sürümü; **kaldırıldı**, durum artık `wa.db` `wa_props` içinde (bölüm 10.2) | WA |
| `early_access_shared_prefs` | `C41893Ic3` | AB props | early-access kapısı | WA |
| `epl_alpha_daily_prefs` | `C33947Esn` | AB props | early-preview alpha kapısı | WA |
| `wafalco` | `C30568DMs` (Kaleidoscope) | server A/B | Kaleidoscope flag cache'i | WA |
| `field-stats-events-sampling` | `C0BK` | config | telemetri örnekleme filtresi | WA |
| `critical_event_client_prefs` | `C21S` | AB props + build sürümü | kritik olay örnekleme kuralları | WA |

### 4.2 Çekirdek uygulama durumu, kayıt, hesap

| Dosya | Sahip (36.1) | Kaynak | İçerik / kullanım | Kaynak etiketi |
|------|--------------|--------|---------------|-----|
| `com.whatsapp_preferences` | `C00R` çekirdek | server IQ (AB testleri) + local | `ab_props:hash_v2`, offline exposure kümeleri, `file_date`, `file_index`, `perform_sync_manager_version`, `thread_id_start_times` | WA |
| `com.whatsapp_preferences_light` | `C00R` light varyantı (`C09E`) | kullanıcı ayarları alt kümesi, kimlik ağırlıklı | ~239 anahtar: gizlilik, kayıt, ADV, push, nux, cron, emoji, sticker store (bölüm 5.2) | WA |
| `com.whatsapp_preferences_daily_events` | günlük olay batcher'ı | local | günlük olay toplamları | WA |
| `com.whatsapp_preferences_waffle_client_cache` | WAFFLE cache | server IQ + local | cache'lenmiş WAFFLE bütünlük/attestation durumu | WA |
| `startup_prefs` | `O77` | kullanıcı + server ToS + NTP | boot durumu, ToS flag'leri, saat kayması (bölüm 5.3) | WA |
| `reg_prefs` | `C06210Dp` (kayıt durum makinesi) | kullanıcı girdisi + server | kod, SMS uygunluğu, 2FA, e-posta, EULA damgaları, cihaz durumu (anahtar başına ayrım `inferred`) | WA |
| `register_phone_prefs` | `RegisterPhone` | kullanıcı girdisi | ülke kodu / telefon girdisi (transfer loglaması için `C40797Hur` okur) | WA |
| `registration.app.phonenumberentry.RegisterPhone`, `registration.app.verifyphone.VerifyPhoneNumber`, `registration.verifyphone.VerifyPhoneNumber` | Activity prefs / `C40942HyL` | kullanıcı + server OTP | Activity başına kayıt durumu | WA |
| `regregistration_recovery` | `C723537o` | kullanıcı eylemi flag'leri | grup başına `has_sent_recovery_request_for_group_<jid>` | WA |
| `accounts_center_registration_prefs` | `AnonymousClass204` | accounts-center kaydı | NTA bağlama hatası durumu | WA |
| `AccountDefenceLocalDataRepository_prefs` | `C40513Hp2` | kayıt akışı | SMS/sesli bekleme süreleri (account-defence throttle) | WA |
| `multi_account_metadata` | `C28817CfO` | sayaçlar/zaman damgaları | çoklu hesap oturum durumu; yalnızca MultiAccount factory | WA |
| `switcher_prefs` | `C5Qi` | uygulama değiştirici config'i | çoklu görev durumu | WA |
| `activation_sandbox_pref_file` | `C228989yr` | bootstrap | sandbox flag'i + mesaj sayısı | WA |
| `connection_requests` | `C55P` | server IQ + kullanıcı | bağlı cihaz eşleştirme isteği durumu | WA |
| `username_prefs`, `username_pin_upsell_banner` | `AbstractC06490Fo`, `C66W` | kullanıcı + server pull; upsell durum makinesi | username durumu, pin upsell gösterim/kapatma | WA |
| `user_notice_prefs`, `consent`, `tos_gating_prefs` | `C08E`, `C1177558b`/`IT7`, `AbstractC06490Fo` (ToSGating) | server IQ/GraphQL + local onay | bildirimler, onay flag'leri, ToS fetch throttle | WA |

### 4.3 Kripto, anahtarlar, kimlik bilgileri (yalnızca anahtar adları; bölüm 6)

| Dosya | Sahip (36.1) | Kaynak | İçerik / kullanım | Kaynak etiketi |
|------|--------------|--------|---------------|-----|
| `keystore` | `C266012a` (AuthKeyStore), `C17V` (AuthKeyRotationManager) | server (handshake anahtarları, rotasyon kotası) + AndroidKeyStore | PQ server anahtarı dahil Noise statik anahtarları | WA |
| `wacrypto` | `CEZ`, migration `CNV` | local | signed-prekey id seed migration flag'i | WA |
| `nc_prefs` | `C0YP`, `C268012u` | server'ın sağladığı metadata anahtarı | kişi-metadata şifreleme anahtarları | WA |
| `migration_export` | `C30570DMu`, `C29158Cld` | server export handshake'i | şifreli sohbet export'u için önceden çekilmiş anahtar materyali | WA |
| `ohai_key_config` | `C41897Ic7`, `HUF` | server (OHAI key-config fetch) | HPKE ciphersuite + gateway anahtarı | WA |
| `security_prefs` | `C13700e6` | server gizlilik sync'i; günlük cron | defense-mode, lockout, privacy-token yükleme kayıtları | WA |
| `bot_pki_crl_prefs` | `DN7` | server IQ (sertifika teslimi) | bot PKI sertifika zinciri ve CRL blob'ları | WA |
| `canonical_ent_credentials` | `C29411Dn` | companion kimlik bilgisi provisioning'i (HTTP/JSON) | Meta ENT kimlik bilgisi | WA |
| `fb_credentials_prefs` | `C18190m1` | aynı provisioning yolu | şifreli FB kimlik bilgisi + sertifikalar | WA |
| `account_linking_prefs` | `C18080lq` | XMPP IQ yanıtı | WAFFLE pre-consent bütünlük token'ları | WA |
| `nta_bundle_cache` | `NtaBundleCacheManager` | MEX `MexGetCacheableUnlinkedBundleApi` | WAFFLE hesap bağlama istemci cache'i | WA |
| `mft_trusted_device_prefs` | `L0X` | GraphQL mutation yanıtı | güvenilir cihaz faktör blob'u | WA |
| `chat_lock` | `C13200dG` | kullanıcı eylemi | sohbet başına kilit durumu | WA |
| `acs_token_WA_StatusMusic`, `acs_token_WA_StatusMusicReporting`, `acs_token_WA_Theia` | `AcsTokenRepository` (ad = `acs_token_` + servis) | ACS token servisi | servis başına ACS auth token'ı | WA |

### 4.4 Companion / bağlı cihazlar / sync

| Dosya | Sahip (36.1) | Kaynak | İçerik / kullanım | Kaynak etiketi |
|------|--------------|--------|---------------|-----|
| `syncd_prefs` | `C0UP` (SyncdPrefsManager) | çoklu cihaz sync durumu | app-state sync bootstrap FSM (bölüm 5.4) | WA |
| `companion_mode_prefs` | `C051408u` | app-state mutation deposu; logout olayı; local | `primary_features`, `previously_logged_out_from_primary`, `companion_syncd_critical_bootstrap_state` | WA |
| `device_capabilities` | `C721936w`, `C3FP` | eşleştirme yaşam döngüsü; capabilities handshake protobuf'u | `registered_devices`, cihaz başına capability anahtarları | WA |
| `group_member_tag_companion_device_capabilities` | `C78193Us` | local + server sync | companion'larda member-tag kapısı | WA |
| `linked_device_status_badge`, `cross_sell_desktop_app_pref` | `C28032CGg`, `AnonymousClass205` | bağlı cihaz IQ / local | companion rozeti, masaüstü upsell | WA |
| `linked_profiles_cache_pref`, `linked_profiles_private_cache_pref` | `C23410vP`, `C34491Yf` | hesap bağlama / companion IQ | profil çözümleme, çoklu hesap | WA |
| `contact_sync_prefs` | `C14430fe` (ContactSyncManager) | server IQ | domain başına sync backoff/son sync | WA |
| `contacts`, `contact_suggestions`, `contacts_restore_state` | `C1JX` (ContactStore), `C23129A7e`, `J88` | kullanıcı + local; GraphQL; yedek akışı | kişi cache'i, öneriler, geri yükleme orkestrasyonu | WA |
| `ig_source_account_cache`, `invite_source_data_pref`, `invites` | `L49`(KT6), `C36941dF`, `C23190v2` | IG bağlama IQ; server davetleri | kaynak hesap çözümleme, davet listesi | WA |
| `pixel_besties` | `C85463lw` | cihaz eşleştirme akışı | companion `device_identifier` | WA |

### 4.5 Yedek, transfer, depolama

| Dosya | Sahip (36.1) | Kaynak | İçerik / kullanım | Kaynak etiketi |
|------|--------------|--------|---------------|-----|
| `backup_prefs` | `D1O` (41.6'da `C22090sX`) | yedek ayarları UI'ı + sağlayıcı | DB başına yedek boyutu/durumu, sağlayıcı, geri yükleme flag'leri (bölüm 5.5) | WA |
| `backup_ui_prefs` | `HXV` | şifreli yedek UI'ı | geçici UI durumu | WA |
| `chat_transfer_prefs` | `C14G` | kullanıcı ayarları | sohbet transferi config'i | WA |
| `vault_backups` | `C30575DMz` | yedek katmanı çözümleyicisi | vault-yedek metadata'sı (sağlayıcı/katman), chat-db boyut cache'i | WA |
| `pref_sticker_shared_file` | `C25659BAf` | kullanıcı / Drive durumu | paylaşılan sticker metadata'sı | WA |

### 4.6 Mesajlaşma özellikleri ve UI durumu

| Dosya | Sahip (36.1) | Kaynak | İçerik / kullanım | Kaynak etiketi |
|------|--------------|--------|---------------|-----|
| `status_prefs` | `C17540kw` | kullanıcı seçimi | status kitlesi/gizlilik/alıcılar | WA |
| `status_client_prefs` | `C24017Acb` | migration sürümü | status-arşiv migration'ı | WA |
| `status_engagement_daily_preferences_v1` | `c0wx.A03` | syncd günlük metrikleri | status başına etkileşim | WA |
| `status_logged_qp_events` | `C171577Zv` | loglanmış QP olay-id kümesi | status quick-promotion olayları | WA |
| `status_ranking_prefs`, `BaseXGBRankerModelManager` | `C7Y1`, `AbstractC48403Lel` | sıralama durumu; server ML-model indirmesi | status sıralama ve allowlist model sürümleri; takvim tarihiyle anahtarlanan günlük JSON blob'ları | WA |
| `group_preferences`, `group_bulk_add`, `community_shared_pref` | `C34481Ye`/`AbstractC11500aP`, `C3V4`, `C68702wr` | server IQ (push-name sync'i); native sayaç; kullanıcı | grup bildirim ayarları, toplu ekleme UX'i, topluluk durumu | WA |
| `newsletter_prefs` | `C34501Yg`/`C3V0` | server GraphQL | newsletter sync/migration durumu | WA |
| `disappearing_mode_prefs` | `C24775Ap0` | kullanıcı + zaman damgası | kaybolan mesaj modu zamanlayıcı durumu | WA |
| `stickers` | `C11080Zd` (StickerStore) | kullanım sayaçları | sticker gönderme/silme sayıları, migration flag'leri | WA |
| `ptt_prefs`, `ptv_prefs`, `conversationSketch`, `soccer_ball_reaction_animation_prefs`, `embeds_prefs`, `extensions_prefs`, `voicemail_pref` | `C65352rH`, `C190258Fx`, `C31023DdJ`, `AbstractC508127v`, `AnonymousClass205`, `C35811FkB` | local / native | sesli/görüntülü not oranı ve durumu, sketch telemetrisi, reaksiyon animasyonu, embed indeksi, flows salt'ı, sesli mesaj | WA |
| `delay_handler_shared_preferences_v1`, `incoming_stanza_processing_cache_msgs`, `msg_attribute_pref_file`, `in_app_msg_source_pref_file` | `C34591Yp`, `AnonymousClass205`, `C48396Lec` | native ertelenmiş görevler; server stanza'ları; server metadata'sı | gönderim/kuyruk gecikmesi, stanza dedup cache'i, mesaj attribute ve kaynak yönlendirme | WA |
| `badging_pref_file`, `receiver_logging_unprocessed_notifications`, `updates_tab_prefs`, `privacy_disclosure_*`, `privacy_highlight` | `C14930gU`, `C39638HWf`, `C78153Uo`, `C25910zj`/`C5Bu`, `C1KX` | bildirim alt sistemi; UI durumu; server config'i | rozet sayısı, işlenmemiş bildirim birikimi, sekme ve disclosure durumu | WA |
| `subscription_ui_prefs`, `aura_ringtone_cleanup_prefs`, `aura_upsell_impression_prefs` | `C38831gO`, `C18780n0`, `C33516Ekz` | kullanıcı etkileşimi | premium/upsell UI durumu | WA |
| `bloks`, `com.whatsapp.psa.qp_surface` | `C29016Ciu`, `C39737HaU` | Bloks cache'i; server GraphQL (QP/PSA) | bileşen-tanım cache'i, QP yüzey gösterimleri | WA |
| `network_resources_pref`, `preloads_prefs`, `default-cask-metadata` | `C23950wS`, `C40322HlE`, `IER` (CaskCache) | ağ fetch durumu; native init | asset ön yükleme/cache sürümleme ve tahliye | WA |
| `route_selector_prefs` | `C09100Qc` (RouteSelector) | server JSON (`media_conn`) | medya rota cache'i (bölüm 5.6) | WA |
| `block_reasons_prefs`, `report_reasons_prefs` | `C82543fj`, `EvJ` | server GraphQL/JSON | yerelleştirilmiş engelleme/şikayet neden metinleri | WA |
| `biz_opt_out` | `C44721rk` | server IQ + local | jid/marka başına business commerce opt-out | WA |

### 4.7 Arama

| Dosya | Sahip (36.1) | Kaynak | İçerik / kullanım | Kaynak etiketi |
|------|--------------|--------|---------------|-----|
| `voip_prefs` | `C14D` | kamera/codec/relay tespiti | kamera başına kamera-yetenek JSON'u, codec-destek flag'leri, `previous_call_peer_id` ve `previous_relay_call_uuid` (tanımlayıcılar; değerler burada okunmadı) | WA |
| `voip_time_series_pref` | `C29469CrA` | VoIP analitik toplayıcısı | arama kalitesi zaman serisi | WA |
| `unacked_call_stanzas` | `C78153Uo` | XMPP stanza tamponu | güvenilir arama olayı teslimi | WA |
| `outgoing_offer_tracker` | `C43561po` | kullanıcı/ödeme loglaması | ödeme-teklifi durum makinesi (göründüğü gruba rağmen bir arama teklifi değil) | WA |

### 4.8 Ödemeler

| Dosya | Sahip (36.1) | Kaynak | İçerik / kullanım | Kaynak etiketi |
|------|--------------|--------|---------------|-----|
| `com.whatsapp_payment_preferences` | `C14380fZ` | server IQ + kullanıcı | ödeme yöntemi prefs'leri, UPI config'i | WA |
| `payment_daily_usage_preferences`, `payment_handle_prefs`, `hybrid_payment_methods_used` | `EvT`, `C5KI`, `C262010m` | native günlük kovalar; form durumu; kullanım sync'i | kullanım metrikleri, handle araması, biz başına yöntem sayıları | WA |
| `vpa_daily_prefs`, `vpa_payment_handle_prefs`, `vpa_txn_prefs`, `qr_code_daily_prefs`, `qr_code_txn_prefs` | `C5KI` | kullanıcı + server (UPI) | VPA/QR işlem durumu ve günlük limitler | WA |
| `p2p_pills_thread_entry_point` | `AnonymousClass389` | kullanıcı etkileşimi | P2P ödeme UI durumu | WA |

Ödeme yüzeyinin kendisi için bkz. [WA_PAYMENTS.md](WA_PAYMENTS.md).

### 4.9 AI

| Dosya | Sahip (36.1) | Kaynak | İçerik / kullanım | Kaynak etiketi |
|------|--------------|--------|---------------|-----|
| `meta_ai_prefs` | `C16590jJ`/`C24757Aoi` | server (GraphQL/IQ) + AB | model seçim modu, tooltip sayaçları, kota zaman damgaları, `serialized_model_selection_modes` JSON'u | WA |
| `bonsai_prefs` | `C4EV` | kullanıcı girdisi (age_experience'tan migrate edildi) | özellik başına ToS kabulü (bölüm 7) | WA |
| `ai_subscription_prefs` | `C205188rG` | server GraphQL | katman/kredi/avantajlar | WA |
| `paa_prefs`, `wabai_consent_prefs` | `C5ZK`, `C717634u` | server GraphQL/IQ + onay | AI onay takibi (consumer, Business-AI) | WA |
| `foa_linking_eligibility_prefs_file`, `foanative_sharedprefs` | `C34491Yf`, `ModelSelectionRepository` | server | Meta-AI (FOA) bağlama uygunluğu, model-seçim modları | WA |
| `ml_prefs` | `G59` (ExecutorchModelLoaderImpl) | model yükleyici | integrity-AI model yönetimi | WA |
| `tee_prefs`, `tee_test_prefs` | `C16670jR`, `C38441fk` | config katman override'ı + süre sonu; test config'i | cihaz üstü TEE (Theia) katman seçimi | WA |
| `music_prefs` | `C8XY` | server/GraphQL | Theia/status için müzik sağlayıcı id'leri (tanımlayıcı biçimli, okunmadı) | WA |
| `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*` (`wa_tethered_inbox_`, `wa_tethered_inbox_meta`, `wa_tethered_shortcake_recovery`) | n/a (36.1'den sonra eklendi) | n/a | ad literal'leri smali'de mevcut (sırasıyla 1, 3, 2, 6 sınıf); içerikler okunmadı | WA |
| `hatch_*` / `muse_*` pref dosyaları | n/a (36.1'den sonra eklendi) | n/a | bkz. bölüm 4.10 | WA |

### 4.10 Hatch / Muse prefs (36.1'den beri yeni)

2.26.49.6 cihazında 87 yeni dosya vardır (`hatch_*`, `muse_*`, `acs_token_WA_*`, `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*` ve diğerleri; `found`, yalnızca adlar). 2.27.2.2 consumer smali ağacındaki pref dosyası adı literal'leri (`found`; içerikler okunmadı):

`hatch_abra_token_prefs`, `hatch_approval_notification_prefs`, `hatch_artifacts_library_prefs`, `hatch_connectors_cache`, `hatch_contacts_muse_status_prefs`, `hatch_linked_status_prefs`, `hatch_media_prefs`, `hatch_option_selections_prefs`, `hatch_pairing_prefs`, `hatch_peer_pairing_prefs`, `hatch_seen_artifacts_prefs`, `hatch_spaces_prefs`, `hatch_vm_type_hint_prefs`; `hatch_group_agent` ve `hatch_group_agent_debug` yalnızca MultiAccount-factory'dir (bölüm 2.1). Her birinin amacı addan `inferred`; bkz. [WA_HATCH_MUSE.md](WA_HATCH_MUSE.md).

### 4.11 Telemetri ve günlük metrikler

| Dosya | Sahip (36.1) | Kaynak | İçerik / kullanım | Kaynak etiketi |
|------|--------------|--------|---------------|-----|
| `wam_prefs`, `wamo_afs_pref`, `WAMO_PREFERENCES` | `C24758Aoj`, `C41889Ibz`, `C08E` | WAM toplayıcısı; AFS durumu; WAMO + server AB | analitik metrik cache'i, async flush, örnekleme/anahtarlar | WA |
| `chatCounts` | `L49`/`C13130d9` | local sayaçlar + WAM | sohbet başına sayaçlar, `thread_user_secret` (bölüm 5.7) | WA |
| `bizIntegrityTelemetry`, `biz_integrity_logger`, `biz_integrity_logger_settings` | `C38340GoT`, `PTF`, `C51907NLt` | gönderme/alma hattı | WAM `thread_user_secret` + başlangıç zamanı; biz başına günlük mesaj/thread sayıları; teslim edilen mesaj hash'leri | WA |
| `integrity_ai_inference_daily` | `E7T` | native AI inference | integrity-AI inference analitiği | WA |
| `thread_interaction_{Ai,Biz,CoreConsumer,Integrity,Notification,PrivateIntegrity,Voip}ThreadInteractionData`, `thread_interaction_conf`, `thread_interaction_at_creation_store` | `C48460Lfi` (ThreadInteractionFactory) | domain başına etkileşim puanlaması; oluşturma ts + CMC taraması | domain başına thread etkileşim puanlaması | WA |
| `media_bandwidth_shared_preferences_{new,v2,v4}`, `media_daily_usage_preferences_v1`, `media_engagement_daily_preferences_v1`, `media_user_engagement_daily_preferences` | `C173897dq`, `C181387rM`, `C173537dE`, `C8EP`, `C184347wb`, `C7XC` | bant genişliği örnekleri; günlük loglar | bitrate/kalite adaptasyonu, medya etkileşim analitiği | WA |
| `time_spent_prefs`, `time_spent_logging_prefs`, `thread_switch_counter`, `chat_message_engagement_pref`, `chat_display_name_logging` | `C34521Yi`, `C1D7`, `C0GS`, `C28244CPb`, `DNC` | presence izleyici; sayaçlar | etkileşim süresi ve thread değiştirme metrikleri | WA |
| `single_emoji_message_daily_logging_pref`, `transcription_daily_logger`, `about_consumption_daily_logger`, `entry_point_conversions_for_sending`, `daily_metrics_prefs`, `offline_resume_metrics`, `ctwa_user_journey_metadata`, `mc_fetch_tracker` | `C23960wT`, `L49`/`KG3`, günlük logger, `C08E`/`C30989Dck`, `AnonymousClass122`, `C38011f2`, `ECD`, `C34461Yc` | native/local sayaçlar | günlük rollup ve funnel metrikleri | WA |
| `core_health_event_pref_file`, `app_health`, `anr_shared_prefs`, `ntp-scheduler`, `i_infra_prefs`, `instrumentation` | `C25539B5o`, `C66142sf`, `C28299CRn`, `CP6`, `C66212sm`, `C36381cK` | native başlangıç olayları; yaşam döngüsü; NTP sayaçları | soğuk/sıcak başlangıç, wakeup'lar, audio-NR synth-exit damgaları, zaman-sync heartbeat'i, cihaz paketleme | WA |

### 4.12 Üçüncü taraf ve Meta paylaşımlı

| Dosya | Kaynak | İçerik / kullanım |
|------|--------|---------------|
| `com.google.android.gms.appid` | `3P` Play Services | Play uygulama örneği id'si |
| `com.google.firebase.messaging` | `3P` FCM | FCM token/abonelik durumu |
| `com.google.mlkit.internal` | `3P` ML Kit | SDK örnek id'si + model metadata'sı |
| `FirebaseHeartBeat<base64>` | `3P` Firebase | heartbeat; dosya adı bir base64 proje/kurulum dizesi gömer (burada çözülmedi) |
| `AwOriginVisitLoggerPrefs`, `WebViewChromiumPrefs` | `3P` Android WebView | WebView analitiği, feature flag'leri/sürüm |
| `lacrima` | `Meta` Lacrima çökme raporlayıcısı | çökme olayları, boot damgası, uygulamalar arası kullanıcı id'si (tanımlayıcı biçimli, okunmadı); Lacrima cache dosyaları için bkz. [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) 10.2a |

---

## 5. Yapısal dosyaların anahtar aileleri

### 5.1 `ab-props` ailesi (2.26.34.4 taraması, 2.26.49.6 cihazı, 2.27.2.2 literal'leri)

| Anahtar ailesi | Tip | Anlamı | Sürüm |
|------------|------|---------|---------|
| `<numeric code>` (çıplak sayısal string, ör. 5 haneli) | boolean / int / string / float / long | wire koduyla cache'lenen AB prop değeri; adlar istemciden asla çıkmaz, kod cache anahtarıdır ([WA_AB_PROPS.md](WA_AB_PROPS.md) ile eşleşir) | 34.4; 6.357 satırın 6.321 sayısal anahtarı (boolean 5.180, int 891, string 242, float 36, long 3, bir set) |
| `<code>_expo_key` | string | prop başına exposure-loglama token'ı (kodların alt kümesi); amaç `inferred` | 34.4: ~20 kod; 49.6 cihazı: 412 girdi |
| `ab_props:sys:last_daily_expo_key_update` | long | exposure-anahtarı günlük yenileme damgası | 49.6 ve 2.27.2.2 literal'lerinde `found` |
| `ab_props:sys:refresh`, `:config_key`, `:fetch_attemp_count` (yazım hatası korunmuş), `:last_error_code`, `:last_exposure_keys` (set), `:private_experimentation_id` | long / string / int / set | fetch kayıt tutma | `found` 2.27.2.2 literal'leri |
| `ab_props:sys:last_version`, `:last_refresh_time`, `:config_hash`, `:fetch_app_version` | çeşitli | 2.27.2.2'de literal olarak mevcut; 49.6 cihazında `last_version` ve `fetch_app_version` yalnızca `ab-props-backup` içinde, `last_refresh_time`/`config_hash` hiçbir ab-props dosyasında görünmez | literal'ler `found` 2.27.2.2; cihaz `found` 49.6 |
| `mc_expo:sys:ab_key`, `mc_expo:sys:last_exposure_keys` | string / set | ikinci exposure-anahtarı ad alanı | `found` 49.6 cihazı ve 2.27.2.2 literal'leri |
| `ab_private_props:sys:last_assigned_codes`, `:last_read_time_ms`, `:last_fetch_time_ms` | string / long | `ab-private-abprop` kayıt tutma (49.6 cihazında 7 anahtar) | `found` |
| `ab-prechatd-props` | n/a | 34.4: bir anahtar (`last_daily_expo_key_update`); 49.6 cihazı: 65 baytlık boş map. Dosya adı literal'i 2.27.2.2'de hâlâ kullanılıyor; orada boş olup olmadığı `unknown` | `found` / `unknown` |
| `com.whatsapp_preferences`: `ab_props:hash_v2` (JSON string), `ab_offline_props:offline_exposure_strings`, `ab_offline_props:offline_exposure_hash_strings` (boru karakteriyle ayrılmış kohort etiketlerinin setleri) | string / set | katalog bütünlük hash'i ve offline exposure kohortları (değerler yeniden üretilmez) | `found` 34.4 / 49.6 |
| `groupAbProps`: `<groupJid>_<code>_value`, `_lastRefreshHash`, `_nextRefreshTimeInSeconds`; eklenenler `_<code>_exposureKey`, `_lastExposureKeyUpdateTime`, `_exposureKeysSet` (tireli `N-N@g.us` önekleri de görülür) | boolean / string / long / set | grup düzeyi props, grup JID'sine göre anahtarlı (JID yeniden üretilmez) | 34.4 temel sonekler; ekstralar `found` 49.6; beş literal'in tamamı `found` 2.27.2.2 |

Çapraz kontrol (`found` 34.4, yalnızca kod eşleşmesi): `groupAbProps` **27025**, **23245**, **23246**, **28358** kodlarını taşır; bunlar [WA_AB_PROPS.md](WA_AB_PROPS.md) içindeki dört grup düzeyi prop ile eşleşir (`poll_hide_voters_enabled_group_level`, `group_history_send_group_level`, `group_history_settings_toggle_ui_group_level`, `poll_creator_edit_enabled_group_level`). Bunların istemciler arasında "aynı prop" olduğu `inferred`. **31456**, **29275**, **21609** kodlarının o tabloda eşleşmesi yoktu (`inferred`: AB-props anlık görüntüsünden daha yeni grup props'ları).

### 5.2 `com.whatsapp_preferences_light` (34.4 taraması: 490 satır, ~239 anahtar)

Tipler: boolean 62, int 49, long 80, string 291 görünüm, bir map, 3 set. Yerel olarak izlenen özellik alanlarının manifesti; yalnızca anahtar adları.

| Tema | Anahtar adları | Tip |
|-------|-----------|------|
| Gizlilik ayarları | `privacy_linkpreview`, `privacy_status`, `privacy_groupadd`, `privacy_channelcreation`, `privacy_calladd`, `privacy_profile_links`, `privacy_online`, `privacy_last_seen`, `privacy_profile_photo`, `privacy_stickers`, `privacy_cover_photo`, `privacy_channelview`, `privacy_setting_messages_brigading`, `read_receipts_enabled` | int enum (herkes/kişiler/hiç kimse) / bool |
| tctoken batching | `privacy_token_batch_offset_sec`, `privacy_token_last_batch_time_sec`, `nct_salt` (41.6) | long / salt; bkz. [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md) |
| Bu kurulumun kayıt / kimliği | `registration_jid`, `registration_lid`, `cc`, `ph`, `self_lid`, `new_jid`, `registration_state`, `registration_initialized_time`, `registration_success_time_ms`, `registration_wipe_info_timestamp`, `reg_attempts_check_exist`, `reg_attempts_generate_code`, `reg_attempts_verify_code`, `registration_push_notif_code`, `registration_biz_registered_on_device`, `previous_registration_action`, `previous_registration_screen`, `pref_country_code_of_logged_out_user`, `pref_phone_number_of_logged_out_user` | string / int / long / bool; `RegistrationManager.A0I` tarafından temizlenir (41.6); değerler saklı |
| ADV / phone id | `adv_raw_id`, `adv_current_key_index`, `adv_timestamp_sec`, `adv_last_device_job_ts`, `phoneid_id`, `phoneid_timestamp`, `phoneid_last_sync_timestamp` | karışık; değerler saklı |
| Push / kimliğe bitişik | `self_user_name`, `push:push_pkey_data`, `push:push_pkey_generate_ts`, `push:most_recent_push_received_ts`, `push:recent_push_ts`, `push:recent_push_transport`, `encrypted_rid`, `c2dm_reg_id`, `c2dm_app_vers` | string / long; değerler saklı |
| Özellik anahtarları | `input_enter_send`, `has_ever_set_color_scheme`, `has_ever_set_wallpaper`, `has_ever_set_chat_theme`, `has_sent_gif`, `md_messaging_enabled`, `archive_v2_enabled`, `notify_new_message_for_archived_chats`, `is_last_video_autoplay_mute`, `signal_protocol_store_is_new`, `underage_account_banned`, `spam_banned` | bool |
| Onboarding nux | `qr_education`, `ephemeral_nux`, `ephemeral_kic_nux`, `group_status_creation_tooltip_nux`, `show_nux_group_status_v2`, `wac_intro_shown`, `show_account_switching_toast` | bool / int |
| Cron kayıt tutma | `last_read_conversation_time`, `last_login_time`, `last_daily_cron`, `last_daily_event`, `last_heartbeat_login`, `last_app_open_timestamp`, `next_daily_cron_catchup`, `next_randomized_daily_cron`, `app_background_time` | long |
| Emoji / klavye | `top_emojis`, `emoji_search_algorithm_version`, `emoji_dictionary_info`, `wa_dictionary_version`, `expressions_keyboard_selected_tab`, `expressions_tray_peek_height_portrait`, `keyboard_height_portrait`, `interface_font_size` | string / int |
| Sticker store sync | `sticker_store_last_fetch_time`, `sticker_store_etag`, `sticker_store_backoff_time`, `sticker_store_backoff_attempt`, `sticker_picker_initial_download` | long / string / int |
| Runtime izin onayları | `android.permission.ACCESS_FINE_LOCATION`, `android.permission.ACCESS_COARSE_LOCATION`, `android.permission.POST_NOTIFICATIONS` | string (onay damgası, `inferred`) |

Yaklaşık 150 ek anahtar (arama-bildirimi hash'leme, yedek token'ları, autoconf/FEO2 doğrulaması, canlı konum zamanlayıcıları, gruba katılma sync sayaçları, müzik-uygun-ülke cache'i, username-pin upsell döngüsü) listelenmedi (`unknown`, bölüm 13'te yer alır).

### 5.3 `startup_prefs` (34.4'te 36 anahtar)

| Anahtar / aile | Tip | Anlamı | Sürüm |
|--------------|------|---------|---------|
| `registration_state` | int enum | kayıt FSM'i; `C06810Gk` predicate'leri 0/1 başlangıç, 3, 4, 5, 8 (flash verify), 12, 15, 17 (e-posta OTP), 20, 23 değerlerini test eder | `found` 41.6 |
| `startup_migrated_version` | int | migration hedefi 2.26.41.6'da **20**, 2.27.2.2'de **21** (`WaStartupSharedPreferences` `0x15` ile karşılaştırır, `upgrade from: N to: 21` loglar, hedefin altındaki migration listesini çalıştırır) | `found` |
| `master_tos_accepted`, `smb_master_tos_accepted`, `ai_open_group_tos_accepted`, `ai_studio_tos_accepted`, `ai_tee_group_tos_accepted`, `ai_world_tos_accepted`, `ai_privacy_tos_accepted`, `ai_group_call_tos_accepted`, `side_chat_tos_accepted`, `incognito_tos_accepted`, `bonsai_agent_tos_accepted`, `bonsai_invoke_tos_accepted`, `bonsai_meta_ai_shortcut_tos_accepted` | bool | AI ToS kabulünün yerel yansıması (bölüm 7); `*_discover_tos_accepted` flag'leri yalnızca 34.4'te vardır | `found` 34.4; 2.27.2.2 literal'leri `X/1ec` içinde |
| `app_lock_auth_needed`, `is_following_newsletters`, `privacy_group_creation_enabled`, `paa_from_pma_in_overflow_menu` | bool | özellik/kilit durumu | `found` 34.4 |
| `async_tasks_pending_for_version_change`, `run_on_connect_tasks_for_version_change` | bool | sürüm-değişikliği görev kapıları | `found` 34.4 |
| `force_db_check`, `force_wadb_check` | bool | msgstore / `wa.db` bütünlük kontrolünü zorla (`C0HS.BoJ`, `C12650bW.onCreate` tarafından temizlenir) | `found` 41.6 |
| `pending_repair_db_name`, `_db_file_id`, `_corruption_type`, `_attempt_count`, `_request_id`, `_timestamp`, `_gate_suppressed` | string / int / long / bool | veritabanı onarım kuyruğu | `found` 41.6 |
| `client_server_time_diff`, `client_ntp_time_diff` | long | saat kayması (ms) | `found` 34.4 |
| `pref_device_type`, `registration_device_id` (küçük ordinal), `profile_photo_thumb_id`, `profile_photo_full_id`, `privacy_dependent_account_messages`, `most_recent_navigated_to_home_tab_id`, `year_class_cached_value_pref`, `year_class_cached_value_2016_pref`, `version` (uygulama sürüm string'i), `privacy_fingerprint_enabled`, `night_mode` | karışık | yapısal | `found` 34.4 / 41.6 |
| `push_name` | string | kendi görünen adı | yalnızca anahtar; değer saklı |

### 5.4 `syncd_prefs`

| Anahtar | Tip | Sürüm / not |
|-----|------|----------------|
| `syncd_dirty`, `syncd_bootstrap_state`, `mutation_counter`, `is_syncd_pure_lid_session` | int / int / long / bool | 34.4; 2.27.2.2'de `X/0jX` / `X/0l8` içinde literal'ler |
| `syncd_first_companion_reg_logging_time`, `syncd_last_device_reg_time` | long | 34.4; `syncd_last_device_reg_time` 2.27.2.2'de `X/0eu` içinde |
| `syncd_bootstrapped_mutations` | ~51 mutation-tipi adından oluşan set (ör. `setting_chatLock`, `thread_pin`, `mute`, `archive`, `label_edit`, `call_log`, `star`, `interactive_message_action`, `device_capabilities`, `lid_contact`, `waffle_account_link_state`) | 34.4; 49.6 cihazında yalnızca hesap başına kopyada görünür |
| `syncd_dirty_reason`, `syncd_failure`, `syncd_last_companion_dereg_time`, `syncd_last_companion_dereg_logging_time`, `syncd_last_lthash_consistency_check_time`, `syncd_has_logged_snapshot_mac_mismatch_in_patch` | karışık | 34.4'ten sonra eklendi (`found` 49.6; literal'ler 2.27.2.2'de değişmedi) |

`syncd_bootstrapped_mutations` kümesinin [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md) içindeki action-tipi listesine eşit olup olmadığı diff'lenmedi (`unknown`; adlar öyle düşündürür, `inferred`). Üst düzey `syncd_prefs` 49.6 cihazında yalnızca 3 anahtara sahiptir; yani anahtarların çoğu hesap başınadır veya duruma bağlıdır.

### 5.5 `backup_prefs` (34.4'te 44 anahtar)

| Anahtar ailesi | Tip | Anlamı |
|------------|------|---------|
| `wa-db`, `stickers-db`, `commerce-db`, `chat-settings`, `status_db`, `chatlock_backup`, `payment-backgrounds-v2`, `offloaded-media.db`, `avatar-token` için `<db>_backup_size`, `<db>_backup_status` | long / int enum | veritabanı başına yedek kayıt tutma |
| `gdrive_state`, `backup_provider`, `backup_encryption_method`, `encrypted_backup_fleet_migration_state`, `encrypted_backup_num_attempts_remaining`, `google_restore_result`, `msg_restore_timestamp`, `last_seen_app_version`, `device_backup_integration_enabled`, `cloud_api_type` (ör. bir sağlayıcı etiketi), `gdrive_setup_user_prompted_count` | int / string / long / bool | sağlayıcı ve geri yükleme durumu (`C22090sX`, 41.6) |
| `blocking_restore_in_progress`, `restore_was_skipped`, `restore_funnel_logging_enabled`, `restore_second_verification_needed`, `is_new_device_backup_user`, `force_base_backup_after_lid_migration` | bool | geri yükleme flag'leri |

### 5.6 `route_selector_prefs`

Tek anahtar, `media_conn` (string, JSON). JSON ayrıca bir auth token'ı ve bir IP token'ı taşır, bu yüzden değer asla yeniden üretilmez. Alan adları (`found` 34.4, 49.6, 2.27.2.2; sınıflar `X/26p`, `X/1o7`): `auth_token`, `conn_ttl`, `auth_ttl`, `max_buckets`, `hosts` (`{hostname, ip4, ip6, fallback_hostname, fallback_ip4, fallback_ip6, download_buckets, type, force_ip}` dizisi), `send_time_abs_ms`, `last_id`, `is_new`, `max_autodownload_retry`, `max_manual_retry`, `ip_token`, `set_ip_token`; 2.27.2.2 ayrıca `type`, `upload`, `download` literal'lerini gösterir. Wire bağlamı: [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md). Ders: yapısal görünen bir dosya adı, bir JSON string değerinin içinde yine de bir token saklayabilir.

### 5.7 Küçük yapısal dosyalar

| Dosya | Anahtarlar (tipler) | Notlar |
|------|--------------|-------|
| `chatCounts` | sohbet başına sayaçlar; `thread_user_secret` (32 rastgele bayt, base64) | `WamThreadIdManager` thread id'lerini secret ile HMAC'ler; `RP5.A0w` bunu reset boyunca korur (41.6); 2.27.2.2'de literal |
| `critical_event_client_prefs` | `build_version` (int), `critical_event_client_config` (string: `;` ile birleştirilmiş ~50 `<event>:<sample-rate>:<epoch-ms>` üçlüsü) | örnekleme kuralları, config-yenileme damgaları; literal'ler `X/7RO` (2.27.2.2) |
| `security_prefs` | `defense_mode_enabled`, `defense_mode_server_enabled`, `eavesdrop_detection_enabled`, kategori başına `lockout_*` (bool), `privtok_reliability_last_upload_msec` (long) | `lockout_*` ve defense-mode, bir server gizlilik sync'inden `C24420AjD.Bpz(Map)` tarafından yazılır; yükleme damgası günlük cron'da `C24044Ad3` (tag `PrivacyToken`) tarafından |
| `tos_gating_prefs` | `tos_acceptance_state_<suffix>` (int enum), `tos_last_refresh_timestamp_<suffix>` (long), `tos_fetch_iteration`, `request_refresh_rate_seconds` | sonek `20210210`'dur, önek + sonek olarak oluşturulur; "seconds" alanı milisaniye ölçeklidir (1 gün), adlandırma/birim uyuşmazlığı `inferred` |
| `username_prefs` | `username_reservation_state` (string enum), `username_ever_reserved`, `username_ever_created`, `username_pin`, `is_username_revoked`, `is_teen_account` | `username_fetched` (34.4) 49.6 veya 2.27.2.2'de literal değildir; 49.6 cihazında `username_ever_reserved` ve `username_fetched` yoktu, `username_ever_created` vardı |
| `interop_ui` | `unified_inbox_option`, `who_can_add_me_to_interop_groups` (int enum'lar), `has_previously_onboarded` (bool), sayısal anahtarlı uygulama adı string'leri, `optedInIntegratorNames` seti | `has_previously_onboarded` literal'i `InteropSettingsMainFragment`, `X/Juj` içinde (2.27.2.2); 49.6 cihazında yok |
| `interop_badge_prefs` | `pref_interop_badge_{home,setting,account,third_party_chats}_state` (int) | 2.27.2.2 literal'i `found` |
| `newsletter_prefs` | `newsletter_status_self_reactions_fetched`, `newsletter_message_received`, `newsletter_migrated_version`, `newsletter_multi_admin_nux`, `newsletter_wrong_ref_cleanup_version`, `newsletter_my_reactions_fetched`, `reco_newsletters_are_interest_filtered` + bir long | 34.4 |
| `disappearing_mode_prefs` | `disappearing_mode_duration_int` (saniye), `after_read_duration_int`, `disappearing_mode_timestamp` | 34.4 |
| `embeds_prefs` | `pref_key_index_state_version` (int), `pref_key_oldest_to_be_indexed_ts` (long; `Long.MAX_VALUE` "ayarlanmamış" sentinel'idir) | 34.4 |
| `block_reasons_prefs` | `biz_block_reasons` (yerelleştirilmiş etiketlerin JSON'u), `_language`, `_country`, `_version`, `_api_back_off_days`, `_api_cooling_timestamp` | 34.4 |
| `contact_sync_prefs` | `text_status`, `reachability`, `delta`, `contact`, `sidelist`, `disappearing_mode`, `business`, `lid`, `devices`, `status`, `payment`, `bot`, `picture` için domain başına backoff/full-sync long'ları; `contact_version` (int); bir anahtar e-posta biçimli bir değer tutar (anahtar burada saklı, değer asla okunmadı) | 34.4 |
| `network_resources_pref` | 76 `int downloadstate/<asset-id>` anahtarı, gözlenen tek değer 3 (tamamlandı sentinel'i, `inferred`) | 34.4 |
| `stickers` | int kullanım sayaçları (`sticker_send_count`, `sticker_send_from_favorites_count`, `sticker_pack_delete_count`, ...), bool migration flag'leri (`third_party_sticker_migration_completed`, `third_party_sticker_cache_cleanup_completed`, `pref_avatar_workers_cancelled`) | 34.4 |
| `meta_ai_prefs` | `meta_ai_selected_mode` (int enum), `ai_default_bot_ftux_state`, `meta_ai_overscroll_tooltip_count`, `meta_ai_threads_tooltip_seen`, `straw_hat_ab_prop_state` (bool; AB'den yansıtılan flag, `inferred`), `meta_ai_premium_model_quota_exceeding_ts`, `serialized_model_selection_modes` (JSON: model id/tip/başlık/alt başlık/ikon), `model_selection_last_fetch_ts` | 34.4 |

---

## 6. Kimlik bilgisi ve anahtar tutan prefs (yalnızca adlar)

Bu dosyalardaki hiçbir değer yeniden üretilmez ve bu rapor için anahtar adlarının ötesinde okunmadı. Sahip/yazıcı/okuyucu id'leri, etiketlenmedikçe 2.26.36.1'dir (`found`).

| Dosya | Anahtarlar / yapı | Yazıcı (veri kaynağı) | Okuyucu / kullanım | Tier |
|------|------------------|----------------------|--------------|------|
| `keystore` | `client_static_keypair_enc`, `client_static_keypair_pwd_enc`, `client_static_keypair_enc_success`/`_failed`, `can_user_android_key_store`, `server_static_public` (32 baytlık X25519), `server_static_pq_public` (~800 baytlık PQ KEM public anahtarı), `remaining_auth_key_rotation_attempts`, `last_failed_/last_succeeded_auth_key_rotation_attempt`, `android_key_store_verified_failures` | `C266012a.A0B()`, Noise istemci statik anahtar çiftini AndroidKeyStore ile mühürler (JNI); `_pwd_enc`, `can_user_android_key_store=false` olduğunda kullanılan parola-KDF fallback'idir; `C17V` rotasyonu: kota auth-key IQ yanıtından, 30 dk yeniden deneme backoff'u, 24 saat minimum aralık | Noise handshake statik anahtarları; hata eşiği aşıldığında kurtarma. Decrypt/Baileys eşlemesi: [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) 5.1 (orada `tested`, 2.26.36.1) | `found`; 2.27.2.2 literal'leri `X/2H6`, `X/18W`, `X/OYR`, `X/18a` |
| `ohai_key_config` | `id`, `kem`, `kdf`, `aead`, `public_key`, `expiration_date` | OHAI key-config fetch (`WaOhaiHttpClient`, 2.27.2.2'de `X/HcW`); gerçek yazma noktası Java'da görünmez | `HUF` (OHAI yöneticisi) Private Processing isteklerini kapsüller. 36.1 cihazında gözlenen id'ler: `kem=32` (DHKEM X25519 / HKDF-SHA256), `kdf=1` (HKDF-SHA256), `aead=1` (AES-128-GCM), `id=150`; bu, daha önceki bir ChaCha20-Poly1305 tahminini düzeltir. Değerler server'dan gelir ve 2.27.2.2'de yeniden okunmadı | alanlar `found`; yazma noktası `inferred` |
| `nc_prefs` | `encryption_secret_key`, `encryption_secret_key_list` (anahtar id'li rotasyon seti), `Base64(protobuf)` | server'ın sağladığı metadata anahtarından `C268012u.A05()` | `C268012u.A01()/A02()` ClientContactMetadata'yı şifreler/çözer; `A04()` temizler | `found` |
| `migration_export` | `/export/enc/prefetched/{owner, version, account_hash, server_salt, seed, last_fetch_time}` | bir server export handshake'inden `C29158Cld.A02()` | `A01()` export-şifreleme anahtarlarını türetir (`seed` temel materyal, `server_salt` KDF salt'ı); `A08()` tamamlanınca anahtarları siler | `found` |
| `wacrypto` | `signed_prekey_id_seed_migration_completed` (bool) | `CNV.A00()` yerel migration | eski ve seed tabanlı Signal signed-prekey id üretimini kapılar | `found` |
| `canonical_ent_credentials` | `fb_id`, `access_token`, `password`, `timestamp_ms`, `ttl_seconds`, `analytics_claim`, `user_lid` | `CanonicalUserCompanionDeviceManager.onCredentialsReceived(...)` üzerinden `C29411Dn.A05` (HTTP/JSON companion kimlik bilgisi provisioning'i, shim `C18180m0` = FBCredentialsStore) | `A00()` bir kimlik bilgisi struct'ı okur, `A04()` (saklanan `user_lid` mevcut hesap LID'siyle eşleşmeli) ve AB props ile kapılanır. Girişin Meta-hesap tarafı; WhatsApp tarafı OPAQUE'tur | `found` |
| `fb_credentials_prefs` | `pref_fb_user_credentials_encrypted` (şifreli JSON blob), `pref_fb_user_certs_encrypted`, `pref_fb_canonical_credential_validation_status_<id>` | aynı provisioning yolundan `C18190m1.A01()`, `C18270m9.A01()` ile şifrelenir | `C18180m0.A03()` çözer; WAFFLE/accounts-center bağlantısı | `found` |
| `account_linking_prefs` | `pre_consent_bloks_integrity_{timestamp, disclosure_id, df_token, enc_token, jurisdiction}` (df/enc Base64; dump'ta boş) | bir XMPP IQ yanıtından `C139275yi` (`BloksPreConsentGraphqlIntegrityCheck` handler'ı) | `C118705Cl.A00()` WAFFLE bağlantı doğrulamasını besler | `found` |
| `nta_bundle_cache` | `encrypted_bundle`, `eligibility_flags` (JSON proto), `data_checksum`, `wa_rpc_session_id`, `schema_version` (2), `cache_ttl_sec`, `last_refreshed_ts` | MEX `MexGetCacheableUnlinkedBundleApi.A00()` sonrası `NtaBundleCacheManager.A02` | `A04()` ön yükleme; `A00()` TTL doğrulaması (`now - last_refreshed >= cache_ttl*1000`) şifreli iç içe hesap bundle'ını kapılar | `found` |
| `mft_trusted_device_prefs` | `tdf_shared_prefs_key` (JSON: cihaz bağlama + `family_device_id`) | GraphQL mutation `fbpay_create_authentication_ticket_based_factor` sonucu `L0X` | güvenilir cihaz faktörü | `found` |
| `bot_pki_crl_prefs` | `whatsapp_feature/crl-data`, `whatsapp_simple_signal/crl-data`, `crl-fetched-at`, `crl-next-update` | bir server sertifika-teslim IQ'sundan `DN7` | bot PKI sertifika zinciri + CRL (herkese açık CA materyali, blob'lar çıkarıldı) | `found` anahtar adları |
| `security_prefs` | bölüm 5.7 | `C24420AjD`, `C24044Ad3` | `C13700e6.A02(id)` gizlilik uygulamasını, defense-mode UI'ını, eavesdrop tespitini kapılar | `found` |
| `device_capabilities` | `registered_devices` (companion cihaz JID'leri seti), cihaz başına `chat_lock_support_level:<deviceJid>`, `member_tag_{sender,receiver}_enabled`, `contact_refresh_supported` | eşleştirme yaşam döngüsünde `C721936w.A03(Set)`; device-capabilities handshake protobuf'undan `C3FP.Bgx(DeviceJid, caps)` | `C721936w.A01()`; cihaz başına int'ler chat-lock uygulamasını ve capability UI'ını kapılar. Bağlı cihaz bağlamı: [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) | `found` |
| `companion_mode_prefs` | `primary_features` (StringSet), `previously_logged_out_from_primary`, `companion_syncd_critical_bootstrap_state` | `C25547B5w` (`primaryFeature_` protobuf flag'lerinden), `C0SG` (logout olayı), `C051408u` | companion sync/bootstrap flag'leri, imzalı kimlik | `found` |
| `acs_token_*` | ACS servisi başına tek token girdisi | `AcsTokenRepository` | servis başına ACS auth | `found` ad; içerik okunmadı |

Tanımlayıcı biçimli değerler tutan diğer dosyalar (anahtar adları not edildi, değerler okunmadı): `voip_prefs` (`previous_call_peer_id`, `previous_relay_call_uuid`), `pixel_besties` (`device_identifier`), `lacrima`, `music_prefs`, `com.whatsapp_preferences_light` (yukarıdaki kimlik anahtarları).

---

## 7. AI ToS flag kataloğu

İki yansıma: `bonsai_prefs`, `ai_entry_point_<NAME>_TOS` (int, `YYYYMMDD` ToS-sürüm işaretçisi) veya düz boolean'lar saklar; `startup_prefs`, `*_tos_accepted` boolean'ları saklar (bölüm 5.3). Sahip `C4EV` (bonsai, 36.1); startup sınıfı `X/1ec` (2.27.2.2).

| Dönem | Adlar | Tier |
|-----|-------|------|
| 34.4 (`bonsai_prefs`, 15 anahtar) | `MASTER_TOS`, `AI_OPEN_GROUP_TOS`, `AI_OPEN_GROUP_DISCOVER_TOS`, `AGENT_TOS`, `AI_PRIVACY_TOS`, `INVOKE_TOS`, `SIDE_CHAT_TOS`, `AI_TEE_GROUP_TOS`, `AI_STUDIO_TOS`, `META_AI_SHORTCUT_TOS`, `AI_TEE_GROUP_DISCOVER_TOS`; bool'lar `meta_ai_imagine_me_tos_accepted`, `ai_threads_post_compatible_setup_done`, `ai_inline_tos_rendered`, `ai_threads_companion_compatible` | `found` |
| 2.26.49.6 | `*_DISCOVER_TOS` girdileri ve startup flag'leri kalktı; `AI_WORLD`, `IMAGINE_ME`, `GROUP_CALL_*`, `INCOGNITO` ve bölgesel BR/US/EU varyantları eklendi; 49.6 cihazındaki `bonsai_prefs` ayrıca bot başına `bot_command_last_fetch_<jid>` anahtarına sahiptir | `found` |
| 2.27.2.2 enum `X/1mU` | hâlâ `MASTER_TOS`, `AI_OPEN_GROUP_TOS`, `AGENT_TOS`, `AI_PRIVACY_TOS`, `INVOKE_TOS`, `SIDE_CHAT_TOS`, `AI_TEE_GROUP_TOS`, `AI_STUDIO_TOS`, `META_AI_SHORTCUT_TOS`, `AI_WORLD_TOS`, `IMAGINE_ME_TOS`, `INCOGNITO_TOS`, `AI_GROUP_CALL_*`, `WARP_TOS`, `*_INLINE_*` ve BR/EU/UK/US varyantlarını tutar; smali ağacının hiçbir yerinde sıfır `DISCOVER_TOS` eşleşmesi | `found`; bölgesel/inline adlar yeniden okunmadı |
| 2.27.2.2 `BotInteractionType` (`com.whatsapp.bot.infra.core.tos`, smali_classes2) | `$VALUES` boyutu 23 (0x17) olan `.enum`: 16 düz sabit (`AGENT_TOS`, `AI_GROUP_CALL_{CALLEE,CALLER,START_CALL}_TOS`, `AI_OPEN_GROUP_TOS`, `AI_PRIVACY_TOS`, `AI_TEE_GROUP_TOS`, `AI_VOICE_FAB`, `AI_VOICE_WAVEFORM`, `AI_WORLD_TOS`, `INCOGNITO_TOS`, `MASTER_TOS`, `META_AI_IMAGINE_ME_NUX/TOS`, `SIDE_CHAT_TOS`, `SMB_MASTER_TOS`) + 7 sabit-gövdeli alt sınıf `X/1q5`..`X/1qB` (`AI_STUDIO_TOS`, `META_AI_SHORTCUT_TOS`, `INVOKE_TOS`, `WARP_TOS`, `AI_GROUP_AGENT_NON_INITIATOR_NUX`, `AI_GROUP_MUSE_INITIATOR_NUX`, `AI_HATCH_M2M_CONSENT`); 16 + 7 = 23. 49.6'nın aynı kümeye sahip olup olmadığı `unknown` | `found` / delta `unknown` |

Not: daha önceki bir araştırma arşivi geçişi tek değerli `X/1q5`..`X/1qB` sınıflarını `BotInteractionType` *değil* olarak okumuştu; yeniden kontrol bunu geçersiz kıldı (bunlar `.super BotInteractionType` olan enum sabit gövdeleridir).

---

## 8. Telemetri ve günlük metrik prefs'leri: şekil

190 dosyalık katalog çoğunlukla kayıt tutmadır. Yinelenen şekiller (193 dosyalık taramada yapısal olarak `found`, 36.1):

| Şekil | Örnekler | İçerik |
|-------|----------|---------|
| Günlük rollup sayaçları | `*_daily_*`, `single_emoji_message_daily_logging_pref`, `transcription_daily_logger`, `qr_code_daily_prefs`, `vpa_daily_prefs` | `int` sayaçlar + son-rollup `long` |
| Sync backoff / son-sync damgaları | `contact_sync_prefs`, `mc_fetch_tracker`, `sticker_store_*` | sync domain'i başına `long` |
| Gösterim / QP takibi | `status_logged_qp_events`, `com.whatsapp.psa.qp_surface`, `aura_upsell_impression_prefs`, `username_pin_upsell_banner` | olay-id kümeleri, son-gösterim damgaları (hız sınırı) |
| Günlük JSON blob'ları | `chat_message_engagement_pref`, `status_ranking_prefs` | takvim tarihiyle anahtarlanan JSON; alan adları `sent`, `received`, `min`/`p50`/`p75`/`p90`/`p95`/`max`; sayılar gerçek etkinliktir ve yeniden üretilmez |
| Örnekleme / config tabloları | `critical_event_client_prefs`, `field-stats-events-sampling`, `WAMO_PREFERENCES` | AB props'tan / server'dan oran tabloları |
| Thread-etkileşim puanlaması | `thread_interaction_*` (8 dosya, bir factory `C48460Lfi`) | domain başına etkileşim puanları + oluşturma zaman damgaları + tarama flag'i |
| Boş `<map/>` yer tutucuları | ör. 36.1 dump'ında `about_consumption_daily_logger` | anahtar yok |

WAM olay semantiği: [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md).

---

## 9. WhatsApp olmayan dosyalar

### 9.1 Üçüncü taraf

`com.google.android.gms.appid`, `com.google.firebase.messaging`, `com.google.mlkit.internal`, `FirebaseHeartBeat<base64>`, `AwOriginVisitLoggerPrefs`, `WebViewChromiumPrefs` (6 dosya, `3P`); `lacrima` `Meta`'dır (bölüm 4.12).

### 9.2 Mod'a ait dosyalar (WAEnhancer tarzı)

| Dosya | Anahtarlar | Durum |
|------|------|--------|
| `WaGlobal` | `ghostmode`, `need_restart`, `pending_changes`, `ignored_version` | mod ayar deposu, bir Xposed hook'u tarafından yazılır; `ghostmode`/`WaGlobal` literal'leri 2.26.36.1 veya 2.27.2.2 smali'sinin hiçbir yerinde yoktur (`found`, yalnızca yokluk) |
| `UnobfuscatorCache`, `UnobfuscatorCacheStrings` | `wae_version_name`, `loadExpirationClass`; string-kaynak id'leri | mod'un runtime sınıf/string de-obfuscation cache'i |
| `sender_key_bucketing_rollback` | `manual_enabled`, `primcomp_enabled` | 36.1 notunda mod artefaktı olarak sınıflandırıldı; 49.6/2.27.2.2'de **çelişir**: stock smali `X/Gsl` / `X/EfQ`, `SenderKeyBucketingRollback/rollback detected primcomp=... manual=...` loglar. Dosya adı ve her iki anahtar adı 49.6 veya 2.27.2.2'de string literal değildir. Dosya adının kaynağı `unknown` kalır; stock-bileşen okuması `inferred` |

36.1 veri kökü modlu bir kurulumdan geldi, bu yüzden bu dosyalar WhatsApp'a atfedilmemelidir. Üç dosyanın hiçbiri 49.6 cihazında yoktur (üst düzey veya hesap başına); bu, mod'un orada hiç kurulup kurulmadığı hakkında hiçbir şey kanıtlamaz (`unknown`). İlgili: [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md).

---

## 10. Sürüm drift'i

### 10.1 Dosya ve anahtar sayıları

| Sürüm | Kaynak | Üst düzey dosyalar | Notlar |
|---------|--------|-----------------|-------|
| 2.26.34.4 | cihaz | 190 | orijinal tarama |
| 2.26.36.1 | cihaz | 193 | özellikle `nta_bundle_cache`, `migration_export`, WAFFLE prefs ekler |
| 2.26.49.6 | cihaz, 47.5'ten yükseltilmiş | 261 (+ 158 hesap başına) | 87 yeni, 14 belgelenmiş dosya gitti |
| 2.27.2.2 | yalnızca smali | `unknown` | veri kökü yok |

2.26.49.6 `ab-props.xml`: 8.075 sayısal anahtar, 412 `<code>_expo_key`; tipler boolean 6.618, int 1.097, string 726, float 51, long 2, set 2 (34.4: 6.321 sayısal, boolean 5.180, int 891, string 242, float 36, long 3). `found`.

### 10.2 Değişiklikler (aksi belirtilmedikçe 2.26.34.4'e karşı kontrol edildi)

| Öğe | Değişiklik | Tier | Sürüm |
|------|--------|------|---------|
| `ab_table_init_prefs` / `pref_ab_table_last_completed_init_ver` | dosya kaldırıldı; durum `wa.db` `wa_props` satırlarına taşındı: `ab_table_last_completed_init_ver`, `ab_table_checkpoint_init_ver`, `ab_table_last_processed_id` (TEXT). Bunlar **adres defteri rebuild checkpoint'idir** (`AbTableInitStore`), A/B deney props'u değildir. `ab_table_last_completed_init_ver` literal'i `AbTableInit$startRebuild$1` ve `X/3Wd` içindedir; prefs literal'leri 2.27.2.2'de ne consumer'da ne de Business'ta vardır | `found` | 49.6, 2.27.2.2 |
| `ab-prechatd-props` | 34.4'te bir anahtar, 49.6'da boş map | `found` | 49.6 |
| `ab-private-abprop` | 34.4'te 1 anahtar, 49.6'da 7 anahtar | `found` | 49.6 |
| `username_prefs` | `username_ever_reserved`, `username_fetched` yok, `username_ever_created` var | `found` | 49.6 cihazı |
| `interop_ui` | belgelenmiş anahtar kümesi cihazda yok | `found` | 49.6 cihazı |
| `startup_prefs` | AI ToS flag kümesi değişti (bölüm 7); `startup_migrated_version` 20'den 21'e | `found` | 49.6 / 2.27.2.2 |
| `syncd_prefs` | altı anahtar eklendi (bölüm 5.4); literal'ler 2.27.2.2'de sınıflar arasında taşındı, anahtar kümesi değişmedi | `found` | 49.6 / 2.27.2.2 |
| 49.6 cihazından kaldırılanlar | `ab_table_init_prefs`, `chat_lock`, `device_capabilities`, `instrumentation`, `switcher_prefs`, `ptv_prefs`, `tee_test_prefs` dahil 14 belgelenmiş dosya | `found` | 49.6 cihazı |
| 49.6'da yeni | `hatch_*`, `muse_*`, `acs_token_WA_*`, `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*` | `found` (adlar) | 49.6 cihazı |
| 2.27.2.2 smali'de hâlâ literal | `chat_lock`, `switcher_prefs`, `instrumentation`, `ptv_prefs`, `tee_test_prefs`, `device_capabilities` (her biri 1 ila 8 sınıfta, consumer ve Business). Literal varlığı dosyanın oluşturulduğunu göstermez; 49.6 cihazında yoktu. `chat_lock` ve `device_capabilities` kısa genel string'lerdir ve başka amaçlarla kullanılıyor olabilir | `found` literal'ler; örnekleme `unknown` | 2.27.2.2 |

### 10.3 2.27.2.2 literal spot kontrolü

Tam tırnaklı adı içeren smali sınıflarının sayısı, consumer `com.whatsapp` / Business `com.whatsapp.w4b` (`found`, kendi kontrolümüz, 2026-12-31). Business aynı paylaşımlı pref katmanını gösterir; içerikler diff'lenmedi.

| Ad | Consumer | Business |
|------|----------|----------|
| `ab-props` | 13 | 13 |
| `keystore` | 8 | 8 |
| `chat_lock` | 8 | 8 |
| `device_capabilities` | 6 | 6 |
| `scam_detection_prefs` | 3 | 3 |
| `nc_prefs`, `voip_prefs` | 2, 2 | 2, 2 |
| `private_ai_prefs`, `switcher_prefs`, `instrumentation`, `ptv_prefs`, `tee_test_prefs` | her biri 1 | her biri 1 |
| `groupAbProps`, `security_prefs`, `chatCounts`, `thread_user_secret`, `usernames_prefs`, `fb_credentials_prefs`, `account_linking_prefs` | 2, 4, 5, 2, 2, 2, 2 | kontrol edilmedi |
| `wacrypto`, `nta_bundle_cache`, `canonical_ent_credentials`, `mft_trusted_device_prefs` | her biri 1 | kontrol edilmedi |
| `ab_table_init_prefs`, `WaGlobal`, `ghostmode` | 0 | `ab_table_init_prefs` için 0; diğerleri kontrol edilmedi |

### 10.4 Çoklu hesap düzeni (2.26.49.6 cihazı, `found`)

Hesaba kapsamlı prefs `accounts/<dir_id>/shared_prefs/` içinde yaşar (158 dosya, dizin `1013`); bunların 155'inin adı üst düzeyde de vardır. `syncd_bootstrapped_mutations` yalnızca hesap başına kopyada görünür. Adları yalnızca-MultiAccount kümesinde olan dosyalar (bölüm 2.1) `MultiAccountSharedPreferencesFactory` ile oluşturulmalıdır. 2.27.2.2'de hangi dosyaların hesap başına, hangilerinin global olduğu `unknown`.

---

## 11. Veri kaynağı özeti

| Kaynak | Dosyalar (temsilci) | Tier |
|--------|------------------------|------|
| Server config / IQ / GraphQL / MEX | `ab-*`, `groupAbProps`, `route_selector_prefs`, `block_reasons_prefs`, `report_reasons_prefs`, `meta_ai_prefs`, `ai_subscription_prefs`, `tos_gating_prefs`, `nta_bundle_cache`, `account_linking_prefs`, `security_prefs` (defense/lockout), `bot_pki_crl_prefs`, `nc_prefs`, `migration_export`, `ohai_key_config` | çağrı noktası belirtilen yerde `found`, aksi halde `inferred` |
| Kullanıcı girdisi / ayarlar | `com.whatsapp_preferences_light` (gizlilik, anahtarlar), `register_phone_prefs`, `bonsai_prefs`, `status_prefs`, `disappearing_mode_prefs`, `chat_lock` | `found` / `inferred` |
| Yerel sayaçlar / günlük rollup'lar | telemetri dosyaları (bölüm 8), `stickers`, `chatCounts` | `inferred` |
| Native (JNI üzerinden `.so`) | `keystore` istemci anahtarı mühürleme, `integrity_ai_inference_daily`, `delay_handler_*`, `embeds_prefs`, `ptt_prefs`, `offline_resume_metrics`, `daily_metrics_prefs`; `ohai_key_config` yazma noktası native/inline olarak çıkarıldı | karışık |
| Companion provisioning (HTTP/JSON) | `canonical_ent_credentials`, `fb_credentials_prefs` | `found` |

---

## 12. Önemli ayrımlar

| Karıştırma | Şununla |
|----------------|------|
| `ab-props` (SharedPreferences, wire koduyla A/B deney değerleri) | `wa.db` `wa_props` `ab_table_*` satırları (adres defteri rebuild checkpoint'i) |
| `keystore.xml` Noise statik anahtarları | `axolotl.db` Signal oturum/kimlik anahtarları (farklı depo, [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) bölüm 5) |
| `canonical_ent_credentials` (Meta ENT kimlik bilgisi, companion tarafından sağlanır) | OPAQUE parola girişi (WhatsApp tarafı, [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md)) |
| `nta_bundle_cache` (WAFFLE hesap-bağlama cache'i; NTA = hesap-bağlama istemci cache'i, 36.1 kodunda çözüldü) | "NTA"nın herhangi bir trafik-analizi anlamı |
| `WaGlobal` / `Unobfuscator*` (mod) | WhatsApp prefs'leri |
| `outgoing_offer_tracker` (ödeme teklifleri) | arama teklifleri (`unacked_call_stanzas`, `voip_prefs`) |
| `com.whatsapp_preferences` (düz Android dosyası, AB hash'leri) | `com.whatsapp_preferences_light` (kimlik ağırlıklı ayarlar, `C09E`) |
| `tos_gating_prefs` (server ToS fetch kapılama) | `startup_prefs`/`bonsai_prefs` AI ToS kabul flag'leri |
| Yalnızca-MultiAccount pref adları | düz factory'nin oluşturabileceği adlar |

Hata durumu: yalnızca-MultiAccount bir adı standart factory ile oluşturmak `Pref not allowed to instantiate using SharedPreferencesFactory` mesajıyla başarısız olur (bölüm 2.1).

---

## 13. Notlar / sınırlar

Yalnızca statik analiz; hiçbir trafik gözlenmedi ve buradaki hiçbir şey runtime'da `tested` değildir. Cihazdan türetilen satırlar yerel veri köklerinin yalnızca anahtar adı okumalarından gelir (2.26.34.4, 2.26.36.1, 2.26.49.6); smali satırları string literal'leri ve sınıf yapısıdır. Obfuscate edilmiş sınıf id'leri sürüme özeldir ve 2.27.2.2 için yeniden çözülmedi (bölüm 4 ve 6'daki id'ler, etiketlenmedikçe 2.26.36.1'dir). 174 dosyalık sahip/yazıcı/okuyucu envanteri 2.26.36.1 üzerinde otomatik çok geçişli bir izle derlendi ve satır başına elle doğrulanmadı; yalnızca 15 güvenlik açısından önemli dosya ve mod dosyaları doğrulandı. Başlık sürümü 2.27.2.2, 5-7 ve 10. bölümlerin literal kontrollerini yansıtır; katalogun kendisi 36.1'den 49.6'ya bir cihaz resmidir.

| # | Unknown / yeniden doğrulanmadı | Tier |
|---|---------------------------|------|
| 1 | Bir 2.27.2.2 kurulumunun dosya sayısı, değer-tipi dağılımları ve hesap başına düzeni (veri kökü okunmadı) | `unknown` |
| 2 | 2.27.2.2 için sahip/yazıcı/okuyucu sınıf id'leri (döndü; yalnızca 5-7. bölümlerde adı geçen id'ler görüldü) | `unknown` |
| 3 | `ab-prechatd-props.xml` dosyasının 2.27.2.2'de boş olup olmadığı | `unknown` |
| 4 | `username_fetched`'ın dinamik oluşturulması (49.6/2.27.2.2'de literal değil) | `unknown` |
| 5 | `sender_key_bucketing_rollback` dosya adının ve iki anahtarının kaynağı | `unknown` |
| 6 | `ohai_key_config` yazma noktası (Java'da görünmez) ve `kem`/`kdf`/`aead` için 2.27.2.2 server-sağlanan değerleri | `unknown` |
| 7 | Mod'un 49.6 cihazında hiç kurulmamış mı yoksa kaldırılmış mı olduğu | `unknown` |
| 8 | `syncd_bootstrapped_mutations` kümesinin [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md) action-tipi listesine eşit olup olmadığı (diff yapılmadı) | `unknown` |
| 9 | 49.6'nın aynı 23 `BotInteractionType` değerine sahip olup olmadığı; `X/1mU`'nun bölgesel BR/EU/UK/US ve `*_INLINE_*` adları yeniden okunmadı | `unknown` |
| 10 | `C00G(boolean,boolean,boolean)` factory flag'lerinin ve `A00`-`A04` özel ad kümelerinin semantiği | `unknown` |
| 11 | Literal'leri 2.27.2.2'de kalan dosyaların (`chat_lock`, `switcher_prefs`, `instrumentation`, `ptv_prefs`, `tee_test_prefs`, `device_capabilities`) hâlâ oluşturulup oluşturulmadığı | `unknown` |
| 12 | 49.6'da yeni olan 87 dosyanın (`hatch_*`, `muse_*`, `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*`) içerikleri, anahtarları ve amaçları; yalnızca adlar bilinir | `unknown` |
| 13 | Araştırma arşivinde listelenmeyen yaklaşık 150 `com.whatsapp_preferences_light` anahtarı | `unknown` |
| 14 | pref içeriklerindeki Business'a özgü farklar (yalnızca literal varlığı karşılaştırıldı; bölüm 10.3'ün yalnızca-consumer literal'leri Business'ta kontrol edilmedi) | `unknown` |
| 15 | Otomatik 174 dosyalık envanterin satır başına doğruluğu (sahip, kaynak, okuyucu) | `inferred` |
| 16 | `<code>_expo_key` ve `mc_expo:*` exposure anahtarlarının "exposure-loglama token'ları"nın ötesindeki amacı | `inferred` |

Bu rapor için okunmayanlar: herhangi bir pref değeri, ikili cache içeriği, SQLite katmanı (bkz. [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md)) ve Lacrima/WatLS cache dosyaları.
