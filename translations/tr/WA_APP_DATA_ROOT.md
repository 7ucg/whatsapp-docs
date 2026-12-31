<!-- src-sha1: db1fb0d1893b968bd7bf62d925fdbce2ba888b91 -->
# WhatsApp App Data Root — Full RE Report
**Sürüm:** 2.26.49.6 | **Tarih:** 2026-12-31
**Kapsam:** Android uygulamasının özel veri dizininin (`/data/data/com.whatsapp`) dosya dosya haritası: çoklu hesap düzeni, `shared_prefs/` aileleri, her SQLite veritabanı, `files/`, `cache/`, küçük `app_*` dizinleri; her giriş için amaç, yazıcı/okuyucu, yaşam döngüsü ve hassasiyet sınıfı. Yalnızca yapı, değer yok

---

## 1. Genel Bakış

### 1.1 Bu rapor nedir

| Öğe | Ayrıntı | Tier |
|---|---|---|
| Kaynak | Tek bir consumer 2.26.49.6 veri kökünün yapısal incelemesi (root'lu cihazdan çekim, 15 üst düzey alanda 2456 dosya, yaklaşık 346 MB), 2.26.49.6 smali ile birleştirilmiş. Çekimin kendisi özeldir ve bu repoda yoktur | `found` |
| Yöntem | Statik: dosya listesi, özel kopyalarda `PRAGMA`/`sqlite_master`, başlık baytları, anahtar adları ve smali'de string/çağrı noktası okuma. Veritabanı satırları ve pref değerleri hiç okunmadı | `found` |
| Gizlilik kuralı | Yalnızca dosya, anahtar, tablo ve sütun adları, formatlar, boyutlar ve roller. Değer, JID, numara, token, anahtar, mesaj metni veya kişi verisi yok. Secret sınıfı dosyalar rolleriyle anlatılır | n/a |
| Hiçbir şey `tested` değil | Canlı çalıştırma yok, trafik iddiası yok. Yazıcı/okuyucu iddiaları, smali'de bir dosya/anahtar/tablo literal'i bulunduğunda `found`'dur; özellik anlamı yalnızca adlar destekliyorsa `inferred`'dir | n/a |
| Sürüm kapsamı | İçerik 2.26.49.6'dır. Bu rapor için yeniden kontrol: ~45 dosya/DB adı literal'i (bölüm 12.2) 2.27.2.2 consumer smali'sinde mevcuttur; bu yalnızca ad sürekliliğini kanıtlar, sahipleri veya düzeni değil. Business (`com.whatsapp.w4b`) incelenmedi | `found` (adlar) |
| Obfuscated id'ler | `X/...` ve `X.0le` tarzı id'ler 49.6 konumlandırıcılarıdır ve her build'de değişir; her biri kararlı bir string veya davranışla eşlenmiştir. Paket adlı sınıflar (`com.whatsapp...`, `androidx...`, `com.facebook...`) kararlıdır | n/a |

### 1.2 Üst düzey düzen

| Alan (veri köküne göre) | Dosya | Ayrıntı |
|---|---:|---|
| `shared_prefs/` (üst düzey) | 261 | bölüm 3 |
| `accounts/<dir_id>/` (158 dosyalık shared_prefs, ayrıca databases, files, cache, no_backup) | 158 pref + ağaçlar | bölümler 2, 3.6 |
| `databases/` (19 veritabanı + WAL/SHM/journal eşlikçileri) | 19 DB | bölüm 4 |
| `files/` (+ `accounts/<id>/files/`) | yaklaşık 1200 | bölüm 5 |
| `cache/` (+ `accounts/<id>/cache/`) | 326 | bölüm 6 |
| `app_*`, `lib-assets/`, `modules/`, `no_backup/`, `code_cache/`, `app_webview/` | yaklaşık 65 | bölüm 7 |
| `app_account_switching/` | 2 | bölüm 2.3 |

### 1.3 Diğer raporlarla ilişki

| Rapor | İlişki |
|---|---|
| `WA_LOCAL_STORAGE.md` | Özellik düzeyinde görünüm (msgstore/wa/axolotl anahtar tabloları ve sütunları, crypt15, silme kuralları, 2.26.41.6). Bu rapor 2.26.49.6'da dosya başına cihaz envanteridir; tablo-sütun ayrıntısını tekrarlamaz |
| `WA_AB_PROPS.md` | `ab-props` store semantiği ve MobileConfig katmanı (`params_map_v4_u*`), bkz. 5.7 |
| `WA_WAM_ANALYTICS.md` | Telemetri pref'lerinin ve `files/wam/` dizininin arkasındaki WAM olay semantiği |
| `WA_NATIVE_LIBS.md` | `files/decompressed/libs.spo/` içindeki 84 `.so` dosyası |
| `WA_CLIENT_MOD_DETECTION.md` | Bir veri kökü içindeki mod izi (buradaki bölüm 10) |
| `WA_APPSTATE_SYNC.md`, `WA_ACCOUNT_SECURITY.md`, `WA_LINKED_DEVICE_PAIRING.md` | `sync.db`, auth-key/parola dosyaları, `companion_devices.db` için semantik |

### 1.4 Kullanılan hassasiyet sınıfları

| Sınıf | Anlamı |
|---|---|
| `secret` | Kimlik bilgisi veya anahtar malzemesi, ticket'lar, token'lar |
| `identifier` | Kurulum veya kullanıcı başına id, JID/LID/numara taşıyan |
| `content` | Mesajdan türetilmiş metin, medya, URL'ler |
| `config` | Sunucu veya AB kaynaklı ayarlar ve cache'ler |
| `telemetry` | Analitiği besleyen sayaçlar ve zaman damgaları |
| `none` | Herkese açık asset'ler, genel kayıt tutma |

---

## 2. Çoklu hesap düzeni

### 2.1 Kökler

| Öğe | Bulgu | Tier |
|---|---|---|
| Birincil hesap | Düz üst düzey `databases/ files/ shared_prefs/ cache/ no_backup/ code_cache/` dizinlerini kullanır. Kayıt defterindeki `dir_id` değeri boş string'dir | `found` (kayıt defteri), `inferred` (okuma) |
| İkincil hesap | `accounts/<dir_id>/{databases,files,cache,no_backup,code_cache,shared_prefs}` altında yaşar. Bu çekimde `1013` veri içerir; `1008` ve `1009` boş iskelettir (hiç kaydedilmedi, id'ler yeniden kullanılmaz) | `found` |
| Context wrapper | Application base, base context'i log etiketi `FileSystemInterceptingContextWrapper` olan bir `ContextWrapper` ile sarar (`X/00B`); "ultralight ready" bayrağı ayarlandıktan sonra `getFilesDir`, `getCacheDir`, `getCodeCacheDir`, `getNoBackupFilesDir`, `getDir`, `getDatabasePath`, `openOrCreateDatabase` ve ilgili çağrıları hesap kapsamlı bir sağlayıcıya (`X/06y`) yönlendirir | `found` |
| Yol oluşturucular | `X/06y` `<dataDir>/accounts/<dirId>/<cache\|files\|databases>` yolunu oluşturur; `X/59Y` aktif olmayan bir hesabın dosyalarını açmak için kullanılan salt okunur çözümleyicidir; `X/06A` `accounts/` önekini oluşturur ve `<dir_id>` değerini doğrular (yalnızca rakamlar, en fazla 10 bayt) | `found` |
| Global DB istisnası | `account_switcher.db` (+ `-wal`/`-shm`) kapsamlamanın dışında tutulur ve üst düzeyde kalır; hesap başına silmelerden sağ çıkar (`deleteDefaultAccountDirectories` bunu hariç tutar) | `found` |
| Süreç modeli | Süreç başına bir hesap; `AccountSwitchingActivity` kendi `:account_switching` sürecinde çalışır; geçiş `active_account` dosyasını yeniden yazar ve ardından süreci öldürür | `found` |
| Aktif olmayan hesap okumaları | `X/59h` (`AccountSwitchingFileManager`) bildirimler için başka bir hesabın `msgstore.db`, `wa.db`, `chatsettings.db` dosyalarını salt okunur açar; `X/55R` `accounts/<id>/` altındaki silinmiş dosyalar için `/proc/self` dizinini tarar (tanılama, rol `inferred`) | `found` / `inferred` |

### 2.2 Başlangıçta hesap çözümleme

| Adım | Davranış | Tier |
|---|---|---|
| 1 | `app_account_switching/active_account` oku (rakamlar, dizin mevcut olmalı) | `found` |
| 2 | Eksik veya geçersiz: `app_account_switching/accounts` dosyasını ayrıştır, oturumu kapatılmamış bir hesap seç | `found` |
| 3 | Kayıt defteri kullanılamaz: `accounts/<digits>/` dizinlerini `files/me` ile birlikte `shared_prefs/startup_prefs.xml` (veya `.bak`) için tara; int `registration_state` değeri kayıtlı bir hesabı işaretler | `found` |
| Geçiş işlemleri | `AccountSwitchingContentProvider.call()` metotları `add_account`, `abandon_add_account`, `switch_account`, `remove_account`, `kill_process`; `accounts.bak` bir geçiş işlemi etrafındaki geçici yedektir; bir çökme kurtarma checkpoint dosyası vardır (adı çözülmedi) | `found` |

### 2.3 `app_account_switching/`

| Dosya | Format | Rol | Yazıcı / okuyucu | Sınıf | Tier |
|---|---|---|---|---|---|
| `accounts` (354 B) | JSON: `allAccounts` (JSON kodlu string dizisi), `current_max_multi_account_unique_dir_id` (int, yalnızca artar). Diskteki eleman anahtarları: `dir_id`, `lid`, `jid`, `name`, `username`, `is_external_media_location_user_scoped`; kod ayrıca `is_logged_out`, `logged_out_timestamp_ms`, `logout_reason` (`USER_INITIATED`, `FORCED_REGISTRATION`), `paymentsOnboardedLid` değerlerini bilir | Kurulumdaki tüm hesapların kayıt defteri | `X/19a` (`AccountsRegistryFile/readJson/writeJson`, `AccountSwitchingDataRepo`) ekleme, çıkış, giriş, ad/kullanıcı adı değişikliğinde dosyanın tamamını yeniden yazar; `X/06A` başlangıçta bunu dolaşır | `identifier` | `found`; "boş dir_id = birincil" `inferred` |
| `active_account` (burada 0 B) | Metin, dizin id'si | Bir sonraki süreç başlangıcının hangi hesabı açtığı; boş = birincil | `X/06A` başlangıçta okur, geçişte yazar | none | `found` (yollar), `inferred` (boş = birincil) |

---

## 3. `shared_prefs/`

### 3.1 Dosyaların üretilme biçimi

| Öğe | Bulgu | Tier |
|---|---|---|
| Factory | `SharedPreferencesFactory` (`X/03h`, `A05(name)`) WhatsApp'ın kendi `LightSharedPreferences` sınıfını döndürür (V1 `X/0HQ`, V2 `X/08K`, arka plan yazıcısı, zamanlayıcı thread'i `light-prefs-save-scheduler`, `.bak` kopyası); yalnızca bazı adlar Android `Context.getSharedPreferences` üzerinden geçer | `found` |
| Diskteki format | Standart Android `<map>` XML (string/int/long/float/boolean/set), dolayısıyla dosyalar sıradan pref'ler gibi görünür. Açılmış ama boş bir dosya 65 baytlık `<map />` içeriğidir | `found` (format), `inferred` (boş = 65 B) |
| Yönlendirme | Application `getSharedPreferences` override'ı: izole süreç veya "ultralight not ready" adı sistem rotasına sabitler (her hesap için üst düzey `shared_prefs/`); aksi halde factory, aktif hesabın `shared_prefs/` dizinine yazar | `found` |
| Cihaz-global pref'ler | 9 ad `files/shared_prefs/` dizinine bağlıdır; bu çekimde 2 tanesi vardır: `account_switching_session_device_prefs.xml` (65 B), `ml_retention_device_prefs.xml` (409 B) | `found` (adlar), `inferred` (üyelik) |
| Ad kayıt defteri | `X/07n` (`SharedPreferenceGuardrailConstants`) altı ad kümesi tutar, bkz. 3.2 | `found` |
| Erişim sayaçları | `X/07w` dosya başına `getterCounter`/`editorCounter` tutar (prefs erişim enstrümantasyonu, `inferred`); muaf listesi `ab-props`, `ab-props-backup`, `ab-prechatd-props`, `keystore`, `dropped_wam_events` değerlerini içerir | `found` |
| Eşzamansız ön yükleme | `X/M1p` (`SharedPrefsAsyncInit`) `tos_gating_prefs`, `username_prefs`, `status_prefs`, `stickers`, `wabai_consent_prefs` ve diğerlerinden arka plan thread'inde birer anahtar okur | `found` |
| Ad şablonları | `com.whatsapp_preferences`, `com.whatsapp` + `_preferences` biçimidir; `_light`, `_waffle_client_cache`, `_daily_events` sonekli dosyalar aynı kalıbı izler | `found` |
| Envanter farkı | Daha eski 190 dosyalık bir incelemeye göre 87 dosya yeni, 14 eski dosya kayıp (research archive'e göre) | `found` (research archive'e göre), yeniden sayılmadı |

### 3.2 Guardrail kümeleri (`X/07n`, 49.6)

| Küme | Davranış | Çekimde bulunan örnek üyeler | Tier |
|---|---|---|---|
| `A02` | `allowAccessDuringAppInit` zorla açık | `ab-props`, `ab-prechatd-props`, `startup_prefs`, `com.whatsapp_preferences` | `found` |
| `A03` | `allowAccessDuringColdStart` zorla açık | `com.whatsapp_payment_preferences`, `critical_event_client_prefs`, `companion_mode_prefs`, `anr_shared_prefs`, `accounts_center_registration_prefs`, `scam_detection_prefs` | `found` |
| `A04` | "Too many writes in the file" yumuşak assertion'ından muaf (sınır 50 bekleyen değişiklik, `X/08K`/`X/0HQ`) | `network_resources_pref`, `usernames_prefs`, `com.whatsapp_preferences_light`, `status_engagement_daily_preferences_v1`, `com.whatsapp.psa.qp_surface` | `found` |
| `A05` | `MULTI_ACCOUNT_MANAGED_PREFS`: `MultiAccountSharedPreferencesFactory` (`X/3jn`) üzerinden açılmalıdır; düz factory "Pref not allowed to instantiate using SharedPreferencesFactory" assertion'ını verir | `meta_saves_prefs`, `hatch_group_agent`, `multi_account_metadata` | `found` |
| `A00`, `A01` | `X/07n` dışında okuyucu bulunamadı; amaç bilinmiyor | n/a | `unknown` |

### 3.3 Aile bazında envanter (üst düzey `shared_prefs/`)

Aşağıdaki her dosya, aksi belirtilmedikçe factory üzerinden açıldı. "empty" = çekim anında 65 baytlık map (anahtar kümesi koddan alındı, rol `inferred`).

#### Uzak yapılandırma, AB props, deneyler, modeller

| Dosya(lar) | Sahip (49.6) | Rol | Sınıf | Tier |
|---|---|---|---|---|
| `ab-props.xml` (422 KB, 8496 anahtar) | `X/07Q`, `X/0CD`, `X/M4h` | Canlı AB props store'u. `wa.db` `wa_props` içindeki `ab_table_*` satırları AB props DEĞİLDİR (4.4) | `config` | `found` |
| `ab-props-backup.xml` (405 KB, 8150 anahtar) | `X/M4h`, `X/4ud`, `X/0A2` | Bilinen son iyi AB anlık görüntüsü | `config` | `found` |
| `ab-prechatd-props.xml` (empty) | `X/0CI` | Chat bağlantısından önce alınan AB props | `config` | `found` |
| `ab-private-abprop.xml`, `odml_experiment_integrity.xml` | `PrivateABExpFetcher` (`X/0DX`), `com.whatsapp.infra.privateexp` | Özel (anonim) deneyler; cihaz üstü ML scam deneyi için salt/bütünlük kayıt tutma | `identifier` | `found`; salt rolü `inferred` |
| `groupAbProps.xml` (16 KB, 220 anahtar), `dynamicString.xml`, `default-cask-metadata.xml`, `early_access_shared_prefs.xml`, `embeds_prefs.xml`, `embeds_model_config_prefs.xml`, `extensions_prefs.xml` | çeşitli | Grup başına AB props, dinamik string metadata'sı, Cask yol kayıt defteri metadata'sı, erken erişim bayrağı, embed model yapılandırması | `config` | `found` |
| `mc_fetch_tracker.xml` | `MobileConfigFetchCoordinatorImpl` | Hesap başına son alınan yapılandırma endpoint sürümü ve zamanı (endpoint'ler `erlang_ep`, `www_ep`, `igserver_ep`) | `config` | `found` |
| `network_resources_pref.xml` (3.3 KB) | Ağ kaynağı indiricisi | İsteğe bağlı CDN asset'lerinin indirme durumu (bkz. 5.2) | `config` | `found` |
| `critical_event_client_prefs.xml` | `CriticalEventConfigManager` (`X/3jy`) | Kritik olay logları için istemci örnekleme tablosu; uygulama yükseltmesinde temizlenir (`build_version`) | `config` | `found` |
| `BaseXGBRankerModelManager.xml`, `ml_prefs.xml`, `integrity_ai_model_config.xml`, `integrity_ai_telemetry.xml` | ML model yöneticileri | Status ML ranker model cache'i; integrity cihaz üstü model kümesi manifest'i (digest'ler, CDN konumları) | `config` | `found` |
| `ohai_key_config.xml`, `bot_pki_crl_prefs.xml` | `WaOhaiClient`, bot PKI | OHTTP HPKE key-config cache'i; bot/AI sertifika iptal listesi (CRL) cache'i (herkese açık veri) | `config` | `found` |
| `bloks.xml`, `bloks_device_gpu_memory.xml` | Meta Bloks | Sunucu güdümlü UI disk cache indeksi, GPU bellek tahmini | `config` | `found` |

#### Kimlik, kayıt, auth, bağlama

| Dosya(lar) | Sahip (49.6) | Rol | Sınıf | Tier |
|---|---|---|---|---|
| `startup_prefs.xml` (3.5 KB, 56 anahtar) | `WaStartupSharedPreferences` (`X/08J`), şema anahtarı `startup_migrated_version` (başlangıç sürümü 21) | Erken init durumu: son başlatılan uygulama sürümü, yükseltme/zorla kontrol bayrakları (`force_db_check`, `force_backup_check`), `registration_state`; ayrıca diğer hesaplar için elle ayrıştırılır (`X/X4V`) | mixed | `found` |
| `reg_prefs.xml` (25 anahtar), `register_phone_prefs.xml`, `registration.verifyphone.VerifyPhoneNumber.xml`, `registration.app.*` (2, empty) | `RegistrationSharedPreferences` (`X.0DA`), şema anahtarı `reg_migrated_version` | Telefon numarası kayıt akışı durumu (kod isteği, OTP, passkey upsell, token) | `identifier` | `found` |
| `keystore.xml` (2 KB) | `AuthKeyStore`/`ServerStaticKeyStore` (`X.17A`), rotasyon `X.M4u` | İki şifreli kopya halinde Noise istemci statik anahtar çifti (Android-Keystore AES alias'ı ve paroladan türetilmiş), sabitlenmiş sunucu statik anahtarları (klasik ve PQ), rotasyon durumu | `secret` | `found` |
| `wacrypto.xml` | `X/4nm` | `signed_prekey_id_seed_migration_completed` bayrağı (seed tabanlı signed prekey id'leri) | `config` | `found` |
| `consent.xml`, `age_experience_prefs.xml`, `tos_gating_prefs.xml`, `security_prefs.xml` | `WaConsentStore`, `X/08J` migration hedefi | Yaş/DOB onayı, yaş deneyimi bayrakları, ToS gating, gizlilik anahtarları (defense mode, eavesdrop detection) | `identifier`/`config` | `found` |
| `username_prefs.xml`, `usernames_prefs.xml`, `push_name_banner.xml`, `contacts.xml` | kullanıcı adı özellikleri | Kullanıcı adı durumu, push-name banner'ı, kendi ad cache'i | `identifier` | `found` |
| `companion_mode_prefs.xml`, `mft_trusted_device_prefs.xml`, `wa_tethered_epoch1.xml`, `wa_tethered_shortcake_recovery.xml` (empty) | `WhatsappTrustedDeviceRegistrar`, tethered-companion kodu | Companion-mode durumu, trusted-device kayıt cache'i, tethered epoch / Shortcake kurtarma | `config` | `found` |
| `multi_account_metadata.xml` | `MultiAccountSharedPreferences` (`X/58J`, `X/44X`) | `badge_count`, `last_active_timestamp_ms`, `unread_messages_count`, `last_buzzed_timestamp_ms`; geçiş listesi için hesaplar arası okunur | `identifier` | `found` |
| `canonical_ent_credentials.xml`, `canonical_ent_auth_v2_*` (2), `fb_credentials_prefs.xml` (27 KB), `foanative_sharedprefs.xml`, `account_linking_prefs.xml`, `accounts_center_registration_prefs.xml` | `X/17L`, `X/17I` (`FBCredentialsStore`), `X/Lis` | Meta/Facebook hesap bağlama ve canonical-entity kimlik bilgisi cache'leri; Accounts Center bağlantı durumu; şifreleme şeması log string'lerinden `inferred` | `secret`/`config` | sahip `found` |
| `acs_ohai_single_use_token_pool.xml`, `acs_token_WA_<Name>.xml` (14 dosya, kullanım senaryosu başına bir) | `AcsTokenRepository` (`X/X37`, `X/XST`) | OHAI/private-processing istekleri için tek kullanımlık ve kullanım senaryosu başına ACS token'ları | `secret` | `found` |
| `com.google.android.gms.appid.xml`, `com.google.firebase.messaging.xml`, `FirebaseHeartBeat<b64>+<b64>.xml` | Firebase/GMS SDK'ları | Instance-id/FCM token store'u, messaging init bayrağı, SDK heartbeat | `secret` (appid), `telemetry` | `found` |
| `tee_prefs.xml`, `hatch_*` (bkz. AI ailesi) | TEE istemcisi | OHTTP/TEE istemci durumu | `config` | `found` |

#### Ana uygulama durumu, yedekleme, migration

| Dosya(lar) | Sahip (49.6) | Rol | Sınıf | Tier |
|---|---|---|---|---|
| `com.whatsapp_preferences_light.xml` (38.7 KB, 276 anahtar) | `WaSharedPreferences` | Ana uygulama durum store'u; ayrıca `downloadable_*` manifest hash'lerini ve rol olarak diğer secret'ları tutar | mixed, `secret` içerir | `found` |
| `com.whatsapp_preferences.xml` (14 anahtar) | sistem-impl varsayılan pref'ler | Varsayılan uygulama pref'leri | mixed | `found` |
| `backup_prefs.xml` (3.1 KB), `backup_ui_prefs.xml` (empty), `vault_backups.xml` | `X/1Se`, `X/Ljb`, `X/M3P` | Google Drive ve yerel yedekleme durumu, UI bayrakları, vault (medya offload) durumu | `config` | `found` |
| `chat_transfer_prefs.xml`, `migration_export.xml`, `nc_prefs.xml`, `nc_cannot_restore_prefs.xml` (empty), `contacts_restore_state.xml`, `contact_sync_prefs.xml` | transfer/export/kişi-yedekleme kodu | Cihazdan cihaza aktarım durumu; platformlar arası export anahtar parametresi cache'i; yerel kişi yedekleme/geri yükleme durumu; kişi senkronizasyonu zamanlayıcıları | `config` | `found` |
| `route_selector_prefs.xml` (1.2 KB) | `RouteSelector` (`X.0cZ`) | Medya host seçimi için cache'lenmiş `media_conn` sonucu | `config` | `found` |

#### Mesajlaşma, gruplar, status, sticker'lar, UI

| Dosya(lar) | Rol | Sınıf | Tier |
|---|---|---|---|
| `block_reasons_prefs`, `report_reasons_prefs`, `broadcast_capping_pref_file`, `disappearing_mode_prefs`, `scheduled_message`, `events_prefs`, `events_unread_prefs`, `group_bulk_add`, `group_preferences`, `group_status_end_card_prefs`, `group_member_tag_companion_device_capabilities`, `regregistration_recovery` | Özellik başına cache'ler ve sayaçlar (engelleme nedeni listesi, şikayet nedenleri, broadcast capping PSA, disappearing mode, zamanlanmış mesajlar, Events, toplu grup ekleme, grup-status bitiş kartı, yeniden kayıttan sonra grup üye-etiketi kurtarma) | `config`/`identifier` | `found` |
| `status_prefs` (17 anahtar), `status_ranking_prefs` (9 anahtar), `status_client_prefs`, `status_logged_qp_events`, `updates_tab_prefs`, `chat_theme_save_audience` (empty) | Status ve Updates sekmesi durumu, sıralama modeli istatistikleri ve çalıştırma zaman damgaları, QP olay tekilleştirme | `config`/`telemetry` | `found` |
| `stickers.xml` (16 anahtar), `pref_sticker_shared_file`, `music_prefs`, `newsletter_prefs`, `imagine_session`, `ptt_prefs` (empty), `preloads_prefs` (empty) | Sticker seçici sayaçları ve migration bayrakları, müzik, kanal, imagine oturum durumu | `telemetry`/`config` | `found` |
| `settings_preference`, `interop_ui`, `interop_badge_prefs`, `badging_pref_file`, `pixel_besties`, `bug_reporting_pref_file`, `conversation_feature_usage_prefs`, `nudge_impressions`, `p2p_pills_thread_entry_point`, `unseen_marketing_message_count`, `not_interacted_marketing_message_count`, `marketing_opt_out` | UI durumu: ayarlar, EU interop UI cache'i ve rozeti, başlatıcı rozeti, yalnızca Pixel'e özgü entegrasyon yüzeyi, ipuçları, nudge'lar, pazarlama sayaçları | `none`/`config` | `found` |
| `user_notice_prefs`, `user_notice_cms_prefs` (empty), `privacy_disclosure_store.xml` (354 KB, 143 anahtar), `privacy_disclosure_icon_attempts` (empty), `privacy_highlight` (empty) | Kullanıcı bildirimi / gizlilik açıklaması durumu; store, açıklama başına kayıtları ve `repeat_last_index_<id>` / `repeat_last_ts_<id>` sayaçlarını tutar (dosyalar 5.2'de) | `config` | `found` |

#### Aramalar, medya, ağ

| Dosya(lar) | Rol | Sınıf | Tier |
|---|---|---|---|
| `voip_prefs.xml` (4.5 KB, 35 anahtar), `ongoing_call_prefs`, `voip_time_series_pref` (empty), `unacked_call_stanzas` (empty), `voicemail_pref` (empty), `outgoing_offer_tracker` (empty) | Kamera/ses/codec yetenek cache'i (`voip_camera_info_<id>_api_2`, codec bayrakları), önceki arama kayıt tutma, arama tarama ipuçları, arama derecelendirme | `config`/`telemetry` | `found` |
| `media_bandwidth_shared_preferences_new` / `_v2` / `_v4` (9.7 KB), `media_daily_usage_preferences_v1` (4.8 KB), `media_experience_id_daily_event_preferences`, `media_engagement_daily_preferences_v1` (empty), `media_user_engagement_daily_preferences` (empty), `offline_resume_metrics` (empty), `delay_handler_shared_preferences_v1` (empty) | Bant genişliği tahmin edicisi durumu (`BandwidthManagerV4`, `X.1II`, store `X.1LN`; üç nesil bir arada), medya kullanımı günlük biriktiricileri, ertelenmiş indirme işleyici durumu | `telemetry`/`config` | `found` |
| `ntp-scheduler.xml` | NTP saat senkronizasyonu işi durumu | `config` | `found` |

#### Business, ticaret, ödemeler, reklamlar

| Dosya(lar) | Rol | Sınıf | Tier |
|---|---|---|---|
| `biz_opt_out`, `biz_integrity_logger`, `biz_integrity_logger_settings`, `biz_integrity_signals_rate_limit_store`, `bizIntegrityTelemetry` (thread-id secret), `com.whatsapp.biz.analytics_biz_intent_store`, `com.whatsapp_business_directory`, `pref_business_mm_disclosure` | Business etkileşim sayaçları, integrity-signals alma hız sınırı, dizin arama durumu (konum metni, `PII`), opt-out senkronizasyon zamanı | `telemetry`/`secret` (biri) | `found` |
| `WAMO_PREFERENCES.xml` (9 anahtar), `wamo_afs_pref`, `wamo_media_expiration_preferences`, `wabai_consent_prefs` (üçü de empty) | Wamo reklam/para kazanma pref'leri (`X/J2d`) | `config` | `found` |
| `ctwa_deeplink_rendering_content`, `ctwa_user_journey_metadata`, `entry_point_conversions_for_sending` (hepsi empty) | Business JID ile anahtarlanan Click-to-WhatsApp store'ları (taban `X/5qg`, `JidKeyedDoubleWriteSharedPreferencesStore`; değer = dönüştürücü JSON'u) | `identifier` | `found` |
| `com.whatsapp_payment_preferences`, `payment_daily_usage_preferences`, `payment_handle_prefs`, `vpa_daily_prefs`, `vpa_payment_handle_prefs`, `vpa_txn_prefs`, `hybrid_payment_methods_used`, `qr_code_daily_prefs`, `qr_code_txn_prefs` | Ödemelerle ilgili pref'ler (burada hepsi empty: ödemeler cihazda aktif değil) | `config` | `found` |
| `com.whatsapp.psa.qp_surface.xml` (19 anahtar) | Quick Promotions yüzeyi gösterim durumu (payload'lar `qp_payload.db` içinde) | `telemetry` | `found` |

#### Meta AI, Hatch, Muse, private processing

| Dosya(lar) | Rol | Sınıf | Tier |
|---|---|---|---|
| `bonsai_prefs`, `meta_ai_prefs`, `meta_ai_read_only_decision`, `private_ai_prefs`, `ai_subscription_prefs` (`AiSubscriptionUsageRepository`), `nova_promo_eligibility`, `subscription_pref_file`, `subscription_ui_prefs` | Meta AI ToS ve bot-komut alma zamanı, AI salt okunur kararı, private-AI durumu, Meta AI abonelik cache'i | `config` | `found` |
| `hatch_abra_token_prefs`, `hatch_approval_notification_prefs`, `hatch_device_node`, `hatch_muse_network_status`, `hatch_option_selections_prefs`, `hatch_pairing_prefs`, `hatch_peer_pairing_prefs`, `hatch_peer_pairing_card_states`, `hatch_seen_artifacts_prefs`, `hatch_linked_status_prefs`, `hatch_primary_feature_reads`, `hatch_primary_feature_values`, `jarvis_workspace_link_prefs`, `muse_channel_status`, `muse_chat_list_fab`, `muse_default_assistant_primary_feature` | Hatch (Meta AI ajan platformu, `com.whatsapp.hatch.*`) cihaz-node, eşleştirme, onay ve artifact izleyicileri; çoğu empty'dir ve tembel oluşturulur, bağlantı kaldırıldığında veya hesap değiştiğinde temizlenir. `hatch_abra_token_prefs`, `owner_lid` değerine bağlı şifreli bir token tutar (`ciphertext`, `iv`) | `secret` (abra token), `none` | `found` (sahipler), anahtar kümeleri koddan |

#### Telemetri ve integrity sayaçları

| Dosya(lar) | Rol | Sınıf | Tier |
|---|---|---|---|
| `chatCounts.xml`, `consumer_disclosure_events.xml`, `bizIntegrityTelemetry.xml` | Chat başına WAM sayaçları; her biri bir thread-id secret'ı taşır (takma adlı HMAC anahtarı) | `telemetry` + `secret` | `found` |
| `chat_display_name_logging`, `chat_message_engagement_pref`, `conversationSketch`, `core_health_event_pref_file`, `app_health`, `time_spent_prefs`, `time_spent_logging_prefs`, `thread_switch_counter`, `single_emoji_message_daily_logging_pref`, `soccer_ball_reaction_animation_prefs`, `status_engagement_daily_preferences_v1`, `transcription_daily_logger`, `daily_metrics_prefs`, `epl_alpha_daily_prefs`, `field-stats-events-sampling`, `http_logging_reliability` | WAM olaylarını besleyen günlük ve oturum başına sayaçlar (birkaçı empty) | `telemetry` | `found` |
| `thread_interaction_<Type>ThreadInteractionData.xml` (7: Ai, Biz, CoreConsumer, Integrity, Notification, PrivateIntegrity, Voip), `thread_interaction_at_creation_store`, `thread_interaction_conf`, `thread_interaction_p2p_read_rate` (22 KB) | Chat başına etkileşim telemetrisi, chat başına bir nesne; alan listeleri `wam_thread_interaction_data_*` olaylarıyla eşleşir | `telemetry` | `found` |
| `receiver_logging_daily_harm` (17 KB), `receiver_logging_harm_config`, `receiver_logging_unprocessed_notifications` (empty), `scam_detection_prefs`, `integrity_ai_*` | Alıcı tarafı zarar sinyalleri hattı, cihaz üstü scam tespiti | `telemetry` | `found` |
| `wam_prefs`, `wafalco`, `anr_shared_prefs`, `lacrima`, `notif_flow_orphan_tracker` (empty) | WAM/Falco init sayaçları, ANR/çökme yükleme durumu, Lacrima çökme-oturumu kütüphanesi (`com.facebook.errorreporting.lacrima`) | `telemetry` | `found`; `wafalco` `no_init` anlamı `inferred` |

#### Üçüncü taraf SDK pref'leri (WhatsApp kodu değil)

| Dosya | Sahip | Tier |
|---|---|---|
| `AwOriginVisitLoggerPrefs.xml`, `WebViewChromiumPrefs.xml` | Chromium / Android System WebView sağlayıcısı | `inferred` |
| `GeoMonitoringSharedPref.xml`, `com.google.geo_sdk.PREFERENCES_FILE.xml`, `com.google.maps.api.android.lib6.drd.PREFERENCES_FILE.xml` | GMS içinden çalışan Google Maps/geo SDK'sı (APK kodunda değil) | `inferred` |
| `com.google.mlkit.internal.xml` | ML Kit SDK instance id | `found` |
| `FirebaseHeartBeat*`, `com.google.android.gms.appid`, `com.google.firebase.messaging` | Firebase / GMS | `found` |

### 3.4 Secret sınıfı pref dosyaları (yalnızca rol)

| Dosya | Secret rolü |
|---|---|
| `keystore.xml` | Noise istemci statik anahtar çifti kopyaları, sabitlenmiş sunucu statik anahtarları |
| `acs_token_WA_*`, `acs_ohai_single_use_token_pool` | ACS / tek kullanımlık token'lar |
| `canonical_ent_credentials`, `fb_credentials_prefs` | Meta hesap kimlik bilgisi cache'leri |
| `com.google.android.gms.appid` | FCM / instance-id store'u |
| `chatCounts`, `consumer_disclosure_events`, `bizIntegrityTelemetry` | Thread-id HMAC secret'ları |
| `hatch_abra_token_prefs` | Şifreli Abra token'ı |
| `com.whatsapp_preferences_light` | 276 anahtar arasında secret'lar içerir |

### 3.5 Tuhaflıklar

| Tuhaflık | Ayrıntı | Tier |
|---|---|---|
| A/B props `wa.db` içinde değildir | `ab-props.xml` içinde yaşarlar (store `X/07Q`); `wa_props` içindeki `ab_table_*` satırları adres defteri yeniden oluşturma checkpoint'idir (`AbTableInitStore`); `ab_table_init_prefs.xml` artık mevcut değil | `found` |
| Üç bant genişliği nesli | `media_bandwidth_shared_preferences_new`, `_v2`, `_v4` bir arada durur; yalnızca `_v4` günceldir (`BandwidthManagerV4`) | `found` (v4), `inferred` (diğerleri eski) |
| Boş map'ler, kodun yazabileceği anahtarlardır | Birçok 65 baytlık dosya tembel oluşturulan store'lardır; anahtar yokluğu özelliğin yokluğu değildir | `inferred` |
| Çözülmemiş pref'ler | `force_wadb_check` bilinmeyen bir prefs dosyasından okunur; light-prefs yapıcısı içindeki `A00`/`A02`/`A03` yapılandırma bayraklarının etkisi izlenmedi | `unknown` |

### 3.6 Hesap başına ikiz (`accounts/1013/shared_prefs/`, 158 dosya)

| Olgu | Ayrıntı | Tier |
|---|---|---|
| Örtüşme | 155 ad her iki kapsamda mevcut, 106 yalnızca üst düzeyde, 3 yalnızca `accounts/1013` altında | `found` |
| Okuma | Yakalama anında aktif hesap birincildi, bu yüzden üst düzey "birincil kapsam + global + sistem rotası"dır; yalnızca kökte bulunan adların çoğu en iyi "1013 hesabı özelliği hiç kullanmadı" şeklinde açıklanır | `inferred` |
| İkiz kapsamı | 14 `acs_token_*` dosyasından yalnızca `acs_token_WA_StatusMusic.xml` hesap ikizine sahip; dosya başına ikiz boyutları research archive'de | `found` |
| `no_backup` | `accounts/1013/no_backup/` yalnızca `com.google.android.gms.appid-no-backup` (0 B) tutar | `found` |
| Hesaplar arası okuyucular | Aktif olmayan bir hesabın `multi_account_metadata.xml` ve `startup_prefs.xml` (`registration_state`, `push_name`, `self_user_name` anahtar adları) dosyaları, o hesaba geçmeden okunur | `found` |

---

## 4. `databases/`

### 4.1 Envanter

Aksi belirtilmedikçe hepsi uygulama yardımcıları üzerinden WAL açık olarak açılır (`X/0h0`, `X/0h1` "SchemaApiSQLiteOpenHelper" `setWriteAheadLoggingEnabled(true)` çağırır). "acct" = `accounts/<id>/databases/` içinde bir kopya var.

| Veritabanı | Kapsam | `user_version` | Rol | Yardımcı (49.6) | Sınıf | Tier |
|---|---|---:|---|---|---|---|
| `msgstore.db` | acct | 1 | Mesajlar, chat'ler, gruplar, aramalar, ödemeler, kanallar (4.2) | `X/0GH` | `content` | `found` |
| `wa.db` | acct | 95 | Kişiler, engelleme listeleri, business/bot profilleri, props (4.3) | `X.0le` | `identifier` | `found` |
| `axolotl.db` | acct | 40 | Signal/PQ durumu: kimlikler, prekey'ler, kyber prekey'ler, oturumlar, sender key'ler, gelen stanza kuyrukları | `X/FX8`, `X/0h2` | `secret` | `found` |
| `sync.db` | acct | 54 | App-state sync koleksiyonları ve mutasyonları, bekleyen mutasyonlar, history-sync durumu, peer mesajları, medya yeniden yükleme hataları | `X/26g` | `secret`-adjacent | `found` |
| `status.db` | acct | 2 | msgstore'dan ayrı Status (hikayeler) store'u | `X/1rX` | `content` | `found` |
| `stickers.db` | acct | 53 | Yüklü/indirilebilir/üçüncü taraf paketler, son kullanılanlar, avatar-sticker araması, sticker sesleri | `X/6IL` | `identifier` | `found` |
| `media.db` | acct | 29 | Medya iş istatistikleri, Express Path indirme durumu, taslak sesli not bayrakları, paylaşılan-medya id eşlemesi, arama geçmişi | `X/0na` | `identifier` | `found` |
| `events.db` | acct | 20 | Events (takvim tarzı, RSVP) cache'i; yükseltme/düşürmede silinip yeniden oluşturulur | `X/6IK` | `identifier` | `found` |
| `location.db` | acct | 2 | Canlı konum paylaşımı durumu (`location_sharer`, `location_cache`, `location_key_distribution`) | `X/6IJ` | `identifier` | `found` |
| `payments.db` | acct | 5 | Ödemeler cache'i (`methods`, `contacts`, `tmp_transactions`, `receipts`) | `X/6IM` | `identifier` | `found` |
| `qp_payload.db` | acct | 1 | Quick Promotions payload'ları (`quick_promotion_payload`) | `X/6IC` | `config` | `found` |
| `chatsettings.db` | acct | 1 | Chat başına görünüm/bildirim ayarları (`settings` ve 3 tablo daha) | `X/0ha`, store `X/0hK` | `identifier` | `found` |
| `commerce.db` | acct | 1 | Alıcı tarafı business sepeti ve uygulanan promosyonlar (5 tablo) | `X/6IA`, `X/LZM` | `identifier` | `found` |
| `companion_devices.db` | acct | kod sabiti 27 | Bağlı cihaz listesi, yetenekler, history-sync sınırları (4 tablo) | `X/1RR`, `X/6IN` | `identifier` | `found` |
| `daily_metrics.db` | acct | 9 | Günde bir kez çalışan analitik biriktiriciler (13 tablo; hesap kopyasında 14, ek `updates_tab_daily`) | `X/6IE` | `telemetry` | `found` |
| `_jobqueue-WhatsAppJobManager` | acct | 1 | Kalıcı iş kuyruğu (`queue(_id, item, encrypted)`), rollback journal, WAL değil | `X/Evu`, `X/Exv` | `content` | `found` |
| `backup.db` | global | 0 (başlık; sürüm `backup_props` içinde) | Bulut yedekleme envanteri ve medya-offload (vault) kayıt tutma (`backups`, `local_files`, `remote_files`, `offloaded_media`) | `X/26h` | `config` | `found` |
| `account_switcher.db` | global | 4 | Aktif olmayan hesap bildirim posta kutusu (`notifications`, `props`) | çoklu hesap bildirim sınıfları | `identifier` | `found` |
| `emojidictionary.db` | global | 1 | Emoji anahtar kelime arama indeksi (`emoji_search_tag`) | `X/6I4`, `X/7RA` | `none` | `found` |
| `com.google.android.datatransport.events` | global | 5 | Google Transport SDK çevrimdışı olay tamponu (ML Kit, FCM logging, `GDT_CLIENT_METRICS`), rollback journal | Google SDK (`X/02Y`, `X/031`) | `telemetry` | `found` |
| `no_backup/androidx.work.workdb` | hesap başına (yol tuhaflığı) | 23 | WorkManager iş DB'si (`WorkSpec`, `WorkTag`, `WorkName`, `Dependency`...) | AndroidX Room | `config` | `found` |

### 4.2 `msgstore.db` kabı

| Olgu | Ayrıntı | Tier |
|---|---|---|
| Format | Düz şifrelenmemiş SQLite 3, UTF-8, `page_size` 4096, `auto_vacuum` 1 (kim ayarlıyor: `unknown`), `application_id` 0; kod şifreli görünümlü bir dosyayı hata sayar | `found` |
| Journal | WAL (`-wal`, `-shm`); WAL modu `SQLiteOpenHelper` platform varsayılanından gelir (açık çağrı yok), `inferred`; eski `-journal` yalnızca temizlik için ele alınır | `found` / `inferred` |
| Açılış pragma'ları | `synchronous=NORMAL`, `cache_size=<n>`, `secure_delete=1` | `found` |
| Şema sürümleme | `user_version` 1, migration için hiç kullanılmaz; `onUpgrade` loglar ve `onCreate` çağırır | `found` |
| Migration | Bildirimsel ve idempotent: 445 şema-modülü sınıfı (`X/0LV`: tablolar, indeksler, trigger'lar) her açılışta uzlaştırılır; eksik sütunlar `ALTER TABLE ADD` ile, varsayılansız NOT NULL reddedilir; props anahtarı bir şema hash'i tutar | `found` |
| Şema boyutu | 333 `sqlite_master` tablosu (332 kullanıcı + `sqlite_sequence`), 279 indeks, 445 trigger, 4 view (`available_message_view`, `chat_view`, `deleted_messages_view`, `deleted_messages_ids_view`) | `found` |
| Foreign key yok | `<parent>_bd_for_<child>_trigger` adlı `BEFORE DELETE` trigger'larıyla temizlik (`message` üzerinde 147, `chat` üzerinde 29) | `found` |
| Yedekleme journal'ı | 36 tablo, `backup_changes` içine (`operation`, `table_name`, `table_row_id`) ekleyen `<table>_insert\|update\|delete_for_backup_changes_trigger` taşır; artımlı yedekleme değişen satırları dışa aktarır | `found` |
| Bütünlük/onarım | `X/0Fl` (`msgstore-manager/checkhealth`, karantina, `deleted-corrupt-db`), `X/0FE` (`MessageStoreLifecycleManager`) | `found` |
| Hassasiyet | Düz metin mesaj içeriği, kişi grafiği, medya anahtarları, `feature_key_store`, düz metin FTS kopyası: dosyanın tamamı `secret`'tır | `found` |

Tablo aileleri (research archive 166 + 167 = 333 tabloyu iki yarıda belgeler; aşağıdaki aile sayıları ikinci yarıdan gelir; yalnızca adlar, tablo başına ayrıntı research archive'dedir):

| Aile | Örnekler |
|---|---|
| Adres defteri ve kimlik | `jid`, `jid_map` (PN'den LID'ye), `jid_user_metadata`, `lid_display_name`, `lid_chat_state`, `lid_pn_learn_state` |
| Chat'ler, taslaklar, etiketler | `chat`, chat başına durum tabloları, taslaklar, etiketler/listeler |
| Business | ajanlar, uzakta mesajları, anahtar kelimeler, interop tabloları |
| Mesaj çekirdeği ve yan tablolar | `message` ve mesaj başına uydular, disappearing-mode ve gizlilik mesajları, tipli payload'lar (konum, events, commerce, davetler, aramalar) |
| Medya | `message_media`, küçük resimler, medya metadata'sı (5 tablo) |
| Eklentiler | tepkiler, oylar, sabitlemeler, makbuzlar (8 makbuz/cihaz tablosu) |
| Gruplar ve sender-key durumu | grup tabloları, sender-key kayıt tutma |
| Aramalar ve Meta AI/botlar | arama logları, bot/AI tabloları (TEE/Private AI ve thread'ler: 7) |
| Ödemeler ve bölüşümler | 14 tablo (ödeme mesajları, `pay_transaction`, bölüşümler) |
| Anketler | 10 tablo |
| Alıntılanan (yanıt) mesajlar | 18 tablo |
| Sistem mesajları | 34 tablo (`message_system*`) |
| Payload uzantıları | 31 tablo (metin, şablonlar, interaktif, kişiler, sticker'lar) |
| Newsletter'lar (kanallar) | 12 tablo |
| Status | 9 tablo |
| Tam metin arama | FTS4 tabloları ve gölge tablolar |
| Yedekleme journal'ı ve altyapı | `backup_changes`, 2 altyapı tablosu |

msgstore belgelerinin çözülmemiş listeleri altındaki yaklaşık 40 girişin literal adla bulunan bir store sınıfı yoktur (rol yalnızca sütunlardan, `inferred`), örn. `chat_future_proof_signal`, `broadcast_chat_details`, `agent_chat_assignment`, `agent_devices`, `away_messages`, `keywords`, `message_invoice`, `invoice_transactions`, `call_unknown_caller`, `ai_agentic_metadata`.

### 4.3 `wa.db` kabı

| Olgu | Ayrıntı | Tier |
|---|---|---|
| Biçim | `user_version` 95, `page_size` 4096, WAL; 108 tablo (94 normal + 12 FTS4 iç tablosu + `android_metadata` + `sqlite_sequence`), 115 indeks, 26 trigger; 27 tablo AUTOINCREMENT kullanır | `found` |
| Açıcı | `X.0le` (`WaDatabaseHelper`, "contacts database"), sürüm literal'i 95; `onDowngrade` `onCreate` çağırır | `found` |
| Şema | Bildirimsel: tablo başına kayıtçı sınıflar (tüm uygulama DB'lerinde 546) `X.0e9` tarafından uzlaştırılan bir şema modelini besler. Parmak izi satırı `wa_props.wa_db_schema_version` = `ConsumerBeta-<32 hex>` (APK sabiti); uyuşmazlık tek bir transaction'da tam uzlaştırmayı tetikler | `found` |
| Zorlanmış kontrol | Boolean `force_wadb_check` (prefs dosyası bilinmiyor) uzlaştırmayı zorlar | `found` (anahtar), `unknown` (dosya) |
| Eski yükseltme | `onUpgrade` switch'i (3..94) çoğunlukla türetilmiş tabloları siler: wa.db yeniden oluşturulabilir kabul edilir | `found` |
| Bozulma | `onCorruption` DB-kaldırma koordinatörü ile siler ve yeniden oluşturur; kişiler kişi senkronizasyonuyla yeniden kurulur | `found` |
| Trigger'lar | JID string'iyle yumuşak foreign key'ler (bildirilmiş FK yok): `wa_contacts` üzerindeki BEFORE DELETE, business-profile, group-admin, trust-signal ve FTS satırlarına yayılır; `jid` değişikliğinde BEFORE UPDATE `wa_biz_profiles`, `wa_coex_properties`, `wa_org_contacts` satırlarını yeniden anahtarlar (PN'den LID yolu) | `found` |
| Yedekleme | `WaDatabaseBackupProducer` (`X.KQL`) yalnızca `group_membership_approval_requests`, `group_membership_form_submissions`, `wa_trusted_contacts`, `wa_trusted_contacts_send` tablolarını ayrı bir `wa-backup.db` dosyasına kopyalar (hazırlama konumu `unknown`; çekimde yok) | `found` / `unknown` |
| `wa_props` | Genel anahtar/değer store'u: şema parmak izi, adres defteri checkpoint'i (`ab_table_*`), LID migration bayrakları, tek seferlik temizlik bayrakları, `canonical::` ve `tee::` anahtarları (TEE ACS-token cache'i, relay tercihi, imzalı OHTTP config JSON'u), `read_self_watermark_last_sent_sts::<chat jid>`, depolama-kullanımı ve yedekleme-boyutu cache'leri, `media_daily::` anahtarları, integrity-inbox anlık görüntü sayaçları | `found` |

Tablo grupları (yalnızca adlar):

| Grup | Tablolar |
|---|---|
| Kişi çekirdeği | `wa_contacts`, `wa_address_book`, `system_contacts_version_table`, `wa_contacts_pending_operations`, `wa_contacts_created_within_wa`, `wa_contact_details`, `wa_contact_server_signals`, `wa_contact_refresh_pending`, `wa_contact_refresh_patch_log`, `wa_contacts_fts`, `wa_vnames`, `wa_vnames_localized` |
| Gizlilik ve engelleme listeleri | `wa_block_list`, `wa_block_list_interop`, `wa_about_block_list`, `wa_cover_photo_block_list`, `wa_last_seen_block_list`, `wa_pix_block_list`, `wa_profile_links_deny_list`, `wa_profile_photo_block_list`, `wa_group_add_allow_list`, `wa_status_view_allow_list`, `wa_stickers_allow_list`, `wa_pn_sharing_list` |
| Gruplar ve topluluklar | `wa_group_admin_settings`, `wa_group_descriptions`, `group_membership_count`, `group_relationship`, `subgroup_info`, `community_settings`, `member_suggested_groups_v2`, `group_membership_*` (approval, form), `group_non_wa_invites`, `group_suspension_appeal`, `recently_accepted_deeplink_invites` |
| Güven ve giriş noktaları | `wa_trusted_contacts`, `wa_trusted_contacts_send`, `wa_last_entry_point`, `wa_logging_entry_point`, `start_chat_trust_signals`, `wa_coex_properties`, `dismissed_chat`, `mm_notification_impression`, `dismissed_contacts` |
| Bağlantı istekleri (uygulamalar arası) | `inbound_connection_requests`, `outbound_connection_requests`, `dismissed_connection_requests`, `foa_crosspost` |
| Business ve botlar | `wa_biz_profiles` (+ alt tablolar), `wa_biz_brand_id_list`, `wa_biz_integrity_signals`, `wa_biz_integrity_chat_settings`, `wa_bot_profiles`, `wa_bot_commands`, `meta_ai_memory`, `wa_orgs`, `wa_work_public_contact_info`, `wa_subscriptions`, `wa_cover_photos`, `profile_links` |
| Status, sıralama, ML | `status_ranking`, `status_ranking_global`, `status_prefetch_info`, `wa_chat_ranking_scores`, `wa_ml_models`, `integrity_inbox_snapshot` |
| Depolama izleme | `wa_storage_monitoring_jobs`, `wa_storage_monitoring_data`, `wa_contact_storage_usage` |
| Yapılandırma ve çeşitli | `wa_props`, `wa_newsletter_props`, `quick_promotion_payload`, `dogfooder_diagnostics_events` |

### 4.4 Küçük veritabanlarının ortak mekanikleri

| Mekanizma | Ayrıntı | Tier |
|---|---|---|
| Schema-API yardımcısı | `X/0h1` ("SchemaApiSQLiteOpenHelper") tabloları, indeksleri, trigger'ları bildirir; DB başına `props` anahtar/değer tablosu bir şema hash'i tutar; `account_switcher`, `axolotl`, `commerce`, `daily_metrics`, `companion_devices`, `chatsettings` tarafından kullanılır | `found` |
| WAL içindeki içerik | Birkaç DB, 4096 B ana dosya ve tüm sayfaları `-wal` içinde gösterir (örn. `events.db`, `sync.db`, `payments.db`, `companion_devices.db`); WAL uygulanana kadar ham `.db` tek başına boş görünür | `found` |
| WAL boyut kuralı | Birçok WAL tam olarak 524,288 B'ta durur (Android `journal_size_limit` 512 KiB); 0 baytlık WAL = tamamen checkpoint edilmiş (`commerce`, `stickers`); `-shm` her zaman 32,768 B | `inferred` (platform davranışı) |
| WAL olmayan DB'ler | `_jobqueue-WhatsAppJobManager` ve datatransport DB'si rollback journal kullanır (0 baytlık `-journal` kalıntısı) | `found` |
| Yeniden oluşturulabilir DB'ler | `events.db` sürüm değişince tüm tabloları siler; `wa.db` yükseltmeleri çoğunlukla silip yeniden oluşturur; `stickers.db` bozulmada siler ve yedekten geri yükler (`sticker_picker_restore_from_backup`) | `found` |
| Foreign key'ler | Trigger'larla taklit edilir (`status.db`: 51 içinden 22 `status_bd_for_<child>_trigger`); `media.db` yardımcısı foreign key'leri AÇAR | `found` |
| `axolotl.db` tabloları | `identities`, `prekeys`, `signed_prekeys`, `kyber_prekeys`, `prekey_uploads`, `sessions`, `sender_keys`, `fast_ratchet_sender_keys`, `message_base_key`, `pq_session_upgrade_device_state`, `chat_stanza_queue`, `unordered_stanza_queue`, `preacks`, `stanza_sts`, ayrıca genel tablolar; toplam 18 tablo; dosya düzeyinde şifreleme bulunamadı | `found` |
| `account_switcher.db` | backup/emoji/datatransport dışındaki tek global DB; tablolar `notifications`, `props` | `found` |
| WorkManager DB yol tuhaflığı | 1013 hesabının kopyası `accounts/1013/databases/data/user/0/com.whatsapp/accounts/1013/no_backup/androidx.work.workdb` altında durur: mutlak bir yol, hesap farkındalıklı yol çözümleyicisi tarafından yeniden köklendirildi | `found` (yol), `inferred` (neden) |

### 4.5 `databases/` içindeki veritabanı olmayan dosyalar

| Dosya | Rol | Tier |
|---|---|---|
| 18 DB için `<db>-wal`, `<db>-shm` | WAL ve wal-index eşlikçileri | `found` |
| `_jobqueue-WhatsAppJobManager-journal`, `com.google.android.datatransport.events-journal` | 0 baytlık rollback-journal kalıntıları | `found` |
| `companion_device.db` (0 B, tekil), `signal.db` (0 B) | 49.6 smali, kaynaklar veya asset'ler içinde iki adın da literal'i yok; aynı saniyede, journal/WAL olmadan oluşturulmuş; gerçek store'lar `companion_devices.db` ve `axolotl.db`'dir. En iyi okuma: WhatsApp tarafından değil, bir araç veya probe tarafından oluşturuldu | sahip `unknown`; literal yokluğu `found` |

---

## 5. `files/`

İki kök: `files/` (uygulama düzeyi) ve `accounts/<dir_id>/files/` (hesap düzeyi). Aynı kod, Context'e bağlı olarak ikisinden birine yazar. Asset dizinlerinin hesap başına kopyaları eski alt kümeler olabilir (mtime = hesap oluşturma), sonraki alımlar ise uygulama düzeyine gider (`inferred`).

### 5.1 Kimlik, yedekleme ve kayıt durumu (secret sınıfı)

| Giriş | Kök / hesap | Format | Rol | Yazıcı / okuyucu (49.6) | Tier |
|---|---|---|---|---|---|
| `me` | ikisi de, 158 B | Java-serileştirilmiş `com.whatsapp.Me` (`cc`, `jabber_id`, `lid`, `number`) | Hesabın kendi kimlik kaydı; çıkış/kayıt silmede `removeMe` tarafından silinir (`self_lid` pref'ini de siler) | `X/08E` MeManager (`memanager/setMe`), `X/0Bv` MePersistenceStore | `found` |
| `key` | ikisi de, 158 B | Java-serileştirilmiş `byte[]` | Eski yerel yedekleme (crypt14) anahtar dosyası; E2EE yedekleme kapalıyken `X/KPm` tarafından seçilir; yazıcı bulunamadı | `X/KPm`, `X/LgA` | okuyucu `found`, yazıcı `unknown` |
| `rc2` | ikisi de, 69 B | Java-serileştirilmiş `byte[]`, PBKDF2 türevli anahtarla AES/OFB artı HMAC-SHA1 | Şifreli kayıt/kurtarma blob'u (kayıt isteğinde `hasinrc`); kayıt tamamlanınca silinir | `X/00P`, `X/Lso`, `X/MXO`, okuyucu `X/LlC` | `found`; `rc` anlamı `inferred` |
| `password_data.key` | kök, 177 B | `ObjectOutputStream`: sürüm int, hash[64], salt[64], iterasyon int | E2EE-yedekleme parolasının yerel doğrulayıcısı (`PasswordData`) | `X/1Sc` (`encb/EncBackupLocalStorage`) | `found` |
| `encrypted_backup.key` | kök, 88 B | Keystore ile sarılmış blob tutan Java-serileştirilmiş `byte[]` | Şifreli yedekleme kök anahtarı; düz metin fallback yalnızca API 23 altında; fsync ve geri okumalı atomik yazma; kardeş `vault_backup.key` yok | `X/1Sc`, `X/KPm`/`X/LgA` okur | `found`; blob bileşimi `inferred` |
| `backup_token`, `foa_backup_token` | ikisi de, 382 B | Java-serileştirilmiş cache (v1, geri alma için tutulur); ayrıca Google BlockStore, prefs ve `*_v2` dosyalarında protobuf | Yeniden kurulumdan sonra SMS'siz otomatik giriş için token'lar; FoA token'ı kardeş Meta uygulaması broadcast'iyle iletilir (`com.facebook.GET_FOA_BACKUP_TOKEN`) | `X/Ll4` BackupTokenUtils, `X/KQN` backup agent | `found` |
| `login_failed` | kök, 5 B | `DataOutputStream`: boolean + int | Kalıcı login-failed bayrağı ve neden kodu; her durum değişikliğinde üzerine yazılır (hepsi sıfır = başarısız değil); sınıf `none` | `X/0FT` LoginManager (`loginmanager/failed/save login_failed`) | `found` |
| `invalid_numbers` | ikisi de, 73 B | Java-serileştirilmiş `HashSet` | Kişi senkronizasyonunun kullanılamaz bulduğu telefon numaraları, böylece yeniden gönderilmezler; senkronizasyonlarla büyür, temizleme izlenmedi; sınıf `identifier` | `X/25S`, kullanıcı `X/21g` ContactSyncRequestExecutor | `found` (sınıf), semantik `inferred` |

### 5.2 İndirilebilir ve sunucudan servis edilen asset'ler (sınıf `none`)

| Dizin | İçerik | Yazıcı | Yaşam döngüsü | Tier |
|---|---|---|---|---|
| `downloadable/` (473 dosya) | `manifest.json` (`categories.doodle_emoji` paketleri + `id_hash`, `categories.filter`), `doodle_emoji_<idx>_<hash>/` (her biri 100 PNG, `e<NNNN>.png`), `filter_<idhash>/` (5 LUT tarzı PNG), `wallpaper-v3-1/`, `wallpaper-v4/` (yalnızca JPEG küçük resimler), isteğe bağlı `bloks_pay/` | `X/X77` ManifestManager (durum makinesi `UP_TO_DATE/READ_NEEDED/NO_MANIFEST/MANIFEST_STALE/LOADING_FAILED/LOADING`), `X/X5M` CategoryManager, duvar kağıdı `X/OIF`/`X/OHm`; URL `https://<host>/wa/static/downloadable` ile `category`, `locale`, `existing_id`, `version`, `idhash` başlığıyla yanıtlanır; zip-slip kontrollü ZIP akışı; yerel hash'ler `com.whatsapp_preferences_light` içinde tutulur | `files/` içinde olduğu için yedeğe dahildir ve "cache temizle"den sağ çıkar; yerini alan `doodle_emoji_*`/`filter_*` dizinlerini silen kod yolu bulunamadı (temizlik `unknown`) | `found` |
| `privacy_disclosure/<id>/` (252 dosya, 52 dizin) | Görseller (adı `.png` olan WebP baytları) ve açıklama id'si başına bir Lottie JSON | `X/57H` `DisclosureIconsFetcher`, `X/5Xd` renderer; durum `privacy_disclosure_store.xml` içinde | Giriş değişikliğinde / hesap kaldırmada `X/13m.A06()` ile tam silme; dosya başına tahliye yok | `found` |
| `NetworkResource/` (45 dosya, `Dynamic/` alt store'u) | Chat-transfer görselleri, AI sticker örnekleri, Lottie emoji JSON (`v<k>_<name>_<codepoints>_...`), ttf/webp, `Dynamic/` içinde arama-tarama `.m4a` | `X/Nyc` (`NetworkResourceDownloadTask`), `X/NKG` (dinamik); 104 kaynak id'si enum `X/YJR` | Günlük cron, 49.6'da boş olan bir kümedeki kaynakları siler (fiilen tahliye yok); yeniden alma id başına günde bire kısıtlıdır | `found` |
| `Avatars/` (144 dosya) | `<jid>.j` küçük resimleri (JPEG, `.j` uygulamanın kendi uzantısı), `me.j`; `@s.whatsapp.net`, `@newsletter`, `@g.us`, `@lid`, `@bot` ile anahtarlanır | `X/0jY` ContactPhotoHelper (`.tmp`, fsync, rename; LRU bitmap cache) | Fotoğraf değişince üzerine yazılır, fotoğraf silinince silinir; dosya adları telefon numaraları/LID'ler taşır: sınıf `identifier` yüksek | `found` |

### 5.3 Kütüphaneler, modeller, medya

| Giriş | İçerik | Yazıcı / okuyucu | Yaşam döngüsü / notlar | Sınıf | Tier |
|---|---|---|---|---|---|
| `decompressed/` (yalnızca kök, 89 dosya, 69.7 MB) | 84 `lib*.so` içeren `libs.spo/` (aarch64, NDK r25c), `.superpack_version` token'ı `<versionName>:<abi>:<apk mtime s>`; `strings_en.spo`, `strings_de.spo` paketleri | `X/0Cx` (`whatsappassetdecompressor`, libsuperpack `AssetDecompressor`); okuyucular `WhatsAppLibLoader`, `AbstractAppShellDelegate` | Token uyuşmazlığında yeniden açılır; diğer yerel ayarlar tembel doldurulur (37.6'dan eski bir Almanca paket bulundu); native-libs raporu için kullanılan temel gerçek `Libs/` ile bayt bayt aynı | `none` | `found` |
| `ML_MODEL/<model>/<model>_<version>` (kökte 51, hesapta 49 dosya) | ExecuTorch `ET12` modelleri (`wa_bwe_pl_classifier_mobile`, `wa_bwe_undershoot_mobile`, `wa_bwe_hd_target_mobile`, `wa_bwe_quickhd_mobile`, `wa_media_vmos_mobile`, `wa_media_ns_mobile`, `wa_transport_mobile`), bir `DNNw` blob'u (`wa_media_mlow_companion_mobile`), XGBoost ranker'ları (`whatsapp_forward_picker_ranker`, `whatsapp_status_ranker`, `whatsapp_status_audience_allow_list_ranker`, `whatsapp_status_prefetch`) | `X/GcW` MLModelManager, `X/Gdt` cache, `X/GgU` LargeMlModelDownloadManager (BWE, yalnızca Wi-Fi); `WhatsAppDynamicExecuTorchLoader` ile çalışma zamanı `libexecutorch.so` | AB-prop sürümü değişince yenilenir; eski sürümler `removeModels` veya v2 cron'una kadar kalır | `low` | `found`; arama-özelliği eşlemesi kısmen `inferred` |
| `ExoPlayerCacheDir/videocache/` (24 dosya) | ExoPlayer `SimpleCache` span dosyaları `<id>.null.<stream><a\|v>.-1.<token>.mp4.<pos>.<ts>.v2.exo` | `X/TtA` video CacheManager; Cask kayıt defterinde `X/Wq2` ile kayıtlı | Kodda time-to-live tahliyesi (`runTimeToLiveCacheEviction`); videoların arkasındaki özellik izlenmedi | `medium` | `found` / `inferred` |
| `Stickers/` | `<base64 plain hash>.webp`, `<hash>.was` (Lottie JSON'lu zip, `application/was`), yerleşik paket tepsi ikonu | `X/0H4` yolları, sticker store'ları; hash = `stickers.db` içindeki `plain_file_hash` | tepsi ikonları yedekten hariç tutulan bir konuma kopyalanır | `medium` | `found` |
| `ViewOnce/` | `IMG-<8 base36>.jpg` artı `.nomedia` | `X/8cy` medya-dizin tablosu, `X/OII` | Uygulamaya özel (`WhatsApp Images`'ın aksine); sınıf `high` | `high` | `found` |
| `Wallpapers/` | `received_theme_<theme id>_<message row id>` uzantısız JPEG | `X/OmJ` (`SharedChatThemeSettingManager`), `X/MpY` | Paylaşılan bir chat teması geldiğinde kopyalanır; eski `files/wallpaper.jpg` yok | `medium` | `found` |
| Diğerleri | `StickerAudio/` (`.opus`), `SavedStickerAudio/`, `Gifs/`, `Drafts/`, `Payment Backgrounds/`, `Channels Admin Profile Photos/`, `billpayments/`, `doodle_state/`, `biz_directory/directory_recent_search_history`, `meta_ai_*_list.json.<lang>`, `music_catalog_disk_cache.json`, `me.jpg`, `me_cover_photo.jpg`, `GroupHistory/`, `WhatsApp Images/`, `WhatsApp Video/` içinde `.nomedia` işaretleri | çeşitli | İçerik ve medya cache'leri; birçok boş çalışma dizini | mixed | `found` (düzen) |

### 5.4 Log ve telemetri dizinleri

| Giriş | İçerik | Yazıcı | Notlar | Sınıf | Tier |
|---|---|---|---|---|---|
| `Logs/` (kök, 3 dosya, 30 MB) | `whatsapp.log` (metin, satır formatı `<ts> LL_<V\|D\|I\|W\|E\|A> <tag> [<tid>:<thread>] <msg>`), `whatsapp-<date>.<N>.log.gz` günlük arşivler | `com.whatsapp.infra.logging.Log` (`X/005`); `.tmp` rotasyon karalama dosyası | Günlük rotasyon + gzip; log kuyruğu tanımlayıcılar taşıyabilir, hassas kabul edin | `high` | `found` |
| `falco/` | `FFLogger.sql` (SQLite, WAL, `user_version` 18; tablolar `batch`, `event`, `buffer_event`, `event_config`, `collection_constraint`, `checksum`, `claim`, `upload`), `fflogger_health_counters.bin` (eski 2 MiB), `hc_v2/<paket adının hex'i>/fflogger_health_counters.bin` | native `libffsingletonmerged.so`; Java `WAFalcoLoggerImpl` dizini oluşturur | `claim` satırları secret-adjacent; `event_config` binlerce olay başına örnekleme satırı taşır (kökte 2869 `wam_` adı); yüklemeden sonra satır silme `inferred` | `medium` | `found` |
| `wam/` (11 dosya) | `wam-metadata` (`MTD` magic), `WAMMetadataPrivateCredential-0`, `WAMMetadataPSIDProfile-0-<n>` (8 profil id'si), `wamt-a-0-0-<n>` (64 KiB taşıma tamponu, magic `WMT`, `<n>` büyür) | `com.whatsapp.wamsys.JniBridge` üzerinden `libwhatsapp.so` WAM çalışma zamanı | Private credential özel WAM kanalını doğrular; alan anlamları `unknown` | `medium` | `found` |
| `mobileconfig/` (kökte 10, hesapta 14) | `<k>.mctable` (değer tablosu, başlık `3c f1 01 08`, ardından u32 dosya uzunluğu) ve `<k>.meta` (param id'leri, tipler, varsayılanlar) içeren `<short id>@s.whatsapp.net.data/`, ayrıca indeks/hız-sınırlayıcı dosyaları | `libmobileconfig-jni.so`; fetcher `X/1ov` | Kullanıcı başına sunucu güdümlü parametre tabloları; iç yapı `unknown` | `medium` | yapı `found` |

### 5.5 Yapılandırma bootstrap'i ve kütüphane durumu

| Giriş | Rol | Tier |
|---|---|---|
| `lacrima/experiments.bin` (magic `LEXP`, sürüm 1, tipli girişler, sondaki CRC), `experiments.bin.lock`, `lacrima_boot_count` | AB-prop/MobileConfig yığınından önce okunan çökmeye dayanıklı deney anlık görüntüsü, ayrıca çökme döngülerini algılayan bir boot sayacı; `.tmp` ile atomik yazma (`X/07G`, `X/07E`) | `found` |
| `GkBootstrap/mc_ratelimit_api2` (4 B), `MNSResolverCache/dns` (`MNSD` magic), `http/historical/vps_network_info_store`, `app_state/1` (2048 B) | Mobile-config alma hız sınırı işareti (jitter'lı 30 günlük aralık, `X/Tvx`, `X/083`); Meta Network Stack DNS cache'i (native yazıcı, kayıt düzeni `unknown`); video oynatıcı için satır tabanlı ağ-kalitesi geçmişi (`id=,bw=,ttfb=,ts=,bwt=`); bir sonraki çökme/ANR raporunun okuduğu son yaşam döngüsü olaylarının UI-gezinme mezar taşı halkası (`X/0Bq`) | `found` |
| `cldr_strings_<N>.pack`, `strings_de_<N>.pack` (APK mtime başına yeni bir paket, eskiler silinmez), `dynamic_string_bundle.langpack`, `dynamic_string_bundle.adopted.langpack`, `statistics.json` (mesaj/medya sayaçları), `network_statistics.json` (`rx_data`, `tx_data`) | Yerelleştirme paketleri, dinamik string paketleri, Ayarlar ağ kullanımı sayaçları (kullanıcı tarafından sıfırlanır) | `found` |
| `PersistedInstallation.<b64>+<b64>.json`, `generatefid.lock`, `DATA_ServerControlledParametersManager.data.v1.com.whatsapp`, `SavedClientParameters.data.cs`, `_m_t`, `phenotype_storage_info/shared/storage-info.pb`, `ShortcutInfoCompatSaver_share_targets/` | Firebase Installations, GMS/Phenotype ve AndroidX kısayol durumu (WhatsApp mantığı değil) | `found` |
| `accounts/1013/files/.Shared/<b64>.tmp.chck` (2 x 0 B), `.trash/<uuid>/` (2 boş dizin), `uj_files/`, `hatch_device_node_sync/`, `wa_canary/`, `migration/export/` | Tembel oluşturulan geçici/kilit dosyaları ve boş çalışma dizinleri | `inferred` (roller) |
| `files/shared_prefs/` | Cihaz-global pref'ler (3.1) | `found` |

### 5.6 `mobileconfig` ve statik parametre map'leri

| Öğe | Ayrıntı | Tier |
|---|---|---|
| `assets/params_map_v4_u1/u2/u4/u6.txt` | Metin değil, şifreli değil: little-endian ikili tablolar, 30 baytlık başlık (`v4` magic, `0x7fff` magic kontrolü, sürüm anahtarı, sayı N, hash uzunluğu + ASCII hash) ardından N x 8 baytlık giriş (`param_id` 9 bit, değer-tipi bitleri, offset'ler). Sonek = değer-genişliği shard'ı (1, 2, 4, 6 bayt). `libmobileconfig-jni` tarafından tüketilen statik düzen indeksi; varsayılan değerleri değil düzeni tutarlar | `found` (düzen), `inferred` (alan semantiği) |
| 2.26.41.6'daki sayılar | `u1` 575, `u2` 20,844, `u4` 72, `u6` 35 giriş | `found` |
| Veri köküyle ilişki | Yukarıdaki kullanıcı başına `mobileconfig/` tabloları sunucunun atadığı değerleri tutar; APK map'leri slot düzenini tutar | `inferred` |

(Tam AB-prop ve MobileConfig semantiği: `WA_AB_PROPS.md`.)

---

## 6. `cache/` ve `accounts/<id>/cache/`

Global `cache/` (284 dosya, 43 üst düzey giriş) `getCacheDir()` dizinidir; hesap cache'i `accounts/<id>/cache` dizinidir (31 giriş). Bir yazıcının hangisini kullanacağı kendisine verilen Context'e göre belirlenir; tasarım gereği hesap farkındalıklıdır: Pathfinder (log "refusing shared-cache fallback to preserve account isolation") ve Bloks stash.

| Dizin | Kök | Yazıcı / rol (49.6) | Sınıf | Tier |
|---|---|---|---|---|
| `.facebook_cache` | G | Facebook Maps SDK tile DiskLruCache (`X/K2d`) | `identifier` (kaba konum) | `found` |
| `qpl/` (`qpl_<version>_<i>.txt`) | G, A | `X/0C3` `QplFSWriter`; başlıklı (`app_version`, `app_build_number`) JSON-lines QPL trace'leri; yüklü build başına bir küme; annotation anahtar aileleri GraphQL/MEX zamanlamasını içerir (`operation_name`, `doc_id`, `client_doc_id`, `cache_hit`, `status_code`) | `identifier` | `found` |
| `voip/` | G | Native VoIP geçmiş store'u: ilk satır = geri kalanın ondalık CRC-32'si, ardından `WA_STORAGE_ROOT_NODE` JSON (`kCallingHistory*RecordType`, `wa_voip_history.json`) | `identifier` | `found` |
| `LARGE_ML_MODEL/`, `ML_MODEL/` | G, A | Arama bant genişliği ML modelleri (ExecuTorch `ET12`), geçici indirme dizini | `none` | `found` |
| `tigon_http_client/`, `tigon_cache/` | G (ilki için A) | Tigon (`libwhatsappmerged.so` içindeki Meta HTTP/QUIC istemcisi) kalıcı durumu: `dns`, `mvfst_resumption_fizz`, `secure_tcp_resumption` (magic `MNSD`); `tigon_cache` `TeeTigonHttpClient`'a aittir (TEE/OHTTP relay'leri) | `secret` (resumption ticket'ları) | `found` |
| `thumb_decoded_cache` | G, A | `ThumbDiskCache` (`X/QVS`, 50 MiB) | `identifier` | `found` |
| `Profile Pictures` | G, A | `X/0jY` profil fotoğrafı yardımcısı | `identifier` | `found` |
| `event_cover_images`, `events` | G | Events kapak görselleri (16 MiB DiskLruCache), hazır kapak JSON'u | `none` | `found` |
| `interop_image_cache`, `privacy_disclosure_image_cache` | A | Görsel yükleyici DiskLruCache'leri (8 MiB) | `identifier` / `none` | `found` |
| `bk_cache_dir`, `bloks_entrypoints_shared_templates_session_scoped` | G, A | Bloks disk cache'leri (`X/BWc`, `X/Wfy`) | `none` | `found` |
| `crash_upload`, `minidumps`, `account_report`, `export_*` (6), `flows_responses`, `avatar-temporary`, `mlkit_docscan_ui_client`, `hatch_workspace_thumbs`, `Places` | G, A | Hazırlama dizinleri (çökme raporları, Lacrima üzerinden minidump'lar, GDPR/export, Flows yanıtları, doc-scan sonuçları); çoğu beklemede boş | `identifier` | `found` / `inferred` |
| `SSLSessionCache` | G, A | `android.net.SSLSessionCache` dizini | doluyken `secret` | `found` |
| `ai_presets_thumbnails`, `lottie_network_cache`, `sticker_outlines`, `sticker_sound`, `stickers_cache`, `music_album_artwork`, `music_media`, `ar_effects_cache`, `pathfinder`, `simple_db_migration`, `com.google.android.gms.maps.volley` | G / A | Preset/Lottie/sticker/müzik/AR cache'leri, Pathfinder unsampling yapılandırması, SimpleDbMigration dosya depolaması, GMS Maps tile cache'i | `none`/`identifier` | `found` / `inferred` (AI presets yazıcısı bulunamadı) |
| `data/user/0/com.whatsapp/...` | G, A | WorkManager DB'si için Room `ProcessLock` dosyası | `none` | `found` |
| `Crash Reports/ANR Variations`, `WebView/` | G | Chromium WebView artefaktları (variations listesi, HTTP cache) | `identifier` | `inferred` |

Dosya paylaşımı izin listesi: yol sağlayıcısı `X/0H4` dizinlerden oluşan bir `HashSet<File>` döndürür (cache: `export_chats`, `export_chat_folder`, `export_gdpr`, `export_personal_dyi`, `export_business_dyi`, `export_business_activity`, `flows_responses`, `account_report`, `avatar-temporary`, `stickers_cache`, `music_album_artwork`, `mlkit_docscan_ui_client`; files: `Gifs` ve diğerleri); `X/1gq` kanonik-yol öneki izin listesi oluşturur (`externalfilevalidator/initializing allowlist lazily`). Hangi uygulamaya özel dizinlerin FileProvider/intent'ler üzerinden açığa çıkarılabileceğini denetler, tahliyeyi değil (`found`).

Genel olarak tahliye: OS herhangi bir cache dizinini silebilir; uygulama cache'leri sert boyut sınırı veya açık temizleme koduna sahip `libcore.io.DiskLruCache` örnekleridir (platform davranışı ve cache başına koddan `inferred`).

---

## 7. Küçük üst düzey dizinler

| Dizin | Dosya | İçerik ve rol | Sahip (49.6) | Sınıf | Tier |
|---|---:|---|---|---|---|
| `app_account_switching/` | 2 | Bkz. 2.3 | WhatsApp (`X/19a`, `X/06A`) | `identifier` | `found` |
| `app_light_prefs/com.whatsapp/` | 4 | Meta LightSharedPreferences ikili store'u (XML değil): `01` sürüm baytı, 4 baytlık BE giriş sayısı, giriş başına tip baytı (`02` long, `00` boolean), uzunluk önekli anahtar. Dosyalar `AppModules::InitialInstallRequestTs-1`, `AppModules::InstallLatency-1`, `AppModules::PrevDownload`, `AppModules::Uninstall`; kardeş anahtarlar `InitialPrefetchTime`/`LastPrefetchTime` kodda var ama diskte yok | Voltron modül yükleyici (`X/0mU`, `OxygenScheduledInstallerJobService`) | `low` | adlar/yazıcı `found`, düzen `inferred` |
| `app_qpl/` | 5 | `qpl_sampling_config_v2.<sha256 hex>`: sürüm int'li bir HyperThrift `SetQPLConfigDirective` içeren Java serileştirme akışı; QPL/Falco için örnekleme yapılandırması | Meta altyapısı (`X/X02`) | `low`-`medium` | `found`; içerik çözülmedi |
| `app_webview/` | yaklaşık 40 | Android System WebView'ın Chromium profili: `last-exit-info`, `pref_store`, `webview_data.lock`, `Default/` (Flows origin'i için `aw_client_hints_cached_per_origin_map` içeren `Preferences`, `Cookies` SQLite, `IndexedDB`, `Local Storage`, `Session Storage`, `Shared Dictionary`, `WebStorage/QuotaManager`, `shared_proto_db`, `blob_storage`) | Android WebView, WhatsApp WebView activity'leri tarafından yönlendirilir (gömülü Chromium yok) | `medium` | düzen `found`, roller `inferred` |
| `lib-assets/` | 3 | SoLoader açma-store'u kayıt tutma: `dso_lock` (0 B), `dso_state` (1 bayt, `01` = temiz), `dso_deps` (yüklü `base.apk` yolunun artı kaynak adı `lib-assets` değerinin 220 B parmak izi) | `X/PLO`, `X/PLN` (`fb-UnpackingSoSource`) | `low` | `found`; `dso_deps` alanları `inferred` |
| `modules/` | 1 + 2 dizin | Voltron dinamik-özellik store'u: `usage_log` (modül başına CSV: `first_request_ver`, `last_fg_ver`, `first_entry_time`, `last_fg_result`), `i18n_<locale>_<64 hex>/lib-compressed/arm64-v8a/1/` dil paketi split'leri (kod ayrıca `npu_sr_qnn*` ve proxy modüllerini listeler) | `X/0mR`, `X/Pni`, `X/0FN` | `low` | `found` |
| `no_backup/` | 4 | `androidx.work.workdb` (+ `-wal`, `-shm`), `com.google.android.gms.appid-no-backup` (0 B işaretçi: instance-id store'u için yedekten geri yükleme algılama) | AndroidX WorkManager, Firebase/GMS (`X/05C`) | `medium` | `found` |
| `code_cache/` | 0 | Android framework kod cache'i | Android OS | `none` | `found` |
| `app_textures/` | 0 | WebView ilk çalıştığında oluşturulan Chromium küçük resim/doku dizini | Chromium (APK dışı) | `none` | `inferred` |
| `app_/testdata/map_cache.key` | 1 (48 B) | Anahtar gibi adlandırılmış opak ikili; 49.6 smali, asset'ler veya lib'ler hiçbir sınıfta adını anmıyor | sahip `unknown` (bkz. 10) | `secret` kabul edin | `unknown` |

---

## 8. Yaşam döngüsü özeti

| Olay | Veri köküne etkisi | Tier |
|---|---|---|
| Kurulum / güncelleme | `.superpack_version` uyuşmazsa `files/decompressed/` yeniden doldurulur; `startup_prefs` şema migration'ı çalıştırır ve `run_on_connect_tasks_for_version_change` değerini ayarlar; DB yardımcıları her açılışta şemaları uzlaştırır; `critical_event_client_prefs` yükseltmede temizlenir | `found` |
| Android "Cache'i temizle" | `cache/` dizinini kaldırır; `files/` (`downloadable`, `Avatars`, `Logs` dahil) hayatta kalır | `found` (düzen), `inferred` (OS davranışı) |
| Android "Verileri temizle" / kaldırma | `files/downloadable`, WebView profili, `no_backup/` dahil her şeyi kaldırır | `inferred` (platform) |
| Yedekleme / cihaz aktarımı | `no_backup/` hariç tutulur; `files/` hariç tutulmadıkça dahildir; tepsi ikonları yedekten hariç tutulan bir konuma kopyalanır; `wa.db` yalnızca kısmen yedeklenir (4 tablo, 4.3) | `found` / `inferred` |
| Çıkış / kayıt silme | `removeMe` `me` dosyasını ve `self_lid` pref'ini siler; `rc2` kayıt tamamlanınca silinir; varsayılan hesabın dizinlerini silmek `account_switcher.db` dosyasını korur, ikincil hesaplar `accounts/` altında silinir; tam silme kuralları: `WA_LOCAL_STORAGE.md` bölüm 11 | `found` |
| Hesap ekleme | Kendi `databases/ files/ cache/ no_backup/ shared_prefs/` dizinleriyle yeni `accounts/<dir_id>/` ağacı; `current_max_multi_account_unique_dir_id` artar ve hiç yeniden kullanılmaz | `found` |

---

## 9. Önemli ayrımlar

| Karıştırmayın | Ayrım |
|---|---|
| `ab-props.xml` ve `wa_props` `ab_table_*` satırları | AB props prefs dosyasında yaşar; `ab_table_*` adres defteri yeniden oluşturma checkpoint'idir |
| `companion_devices.db` ve `companion_device.db` | Çoğul dosya gerçek bağlı-cihaz store'udur; tekil 0 baytlık dosyaya 49.6'daki hiçbir WhatsApp kodu başvurmaz |
| `axolotl.db` ve `signal.db` | `axolotl.db` Signal/PQ store'udur; `signal.db` (0 B) için kod referansı yoktur |
| `app_light_prefs/` ve `shared_prefs/` | İlki Voltron kayıt tutma için ikili bir Meta anahtar/değer store'udur; ikincisi `LightSharedPreferences` tarafından yazılsa bile Android formatında XML'dir |
| `files/Avatars/*.j` ve avatar sticker'ları | `Avatars/` kişi/grup/kanal fotoğrafı küçük resim cache'idir, 3B avatar özelliği değildir |
| `msgstore.db` ve `status.db` | Status gönderilerinin kendi veritabanı ve yardımcısı vardır |
| `downloadable/` ve `app_modules.json` "downloadable" | Dizin statik-asset indiricisidir; diğer sözcük Play özellik-modülü metadata'sıdır |
| `files/` ve `cache/` | `files/` "Cache'i temizle"den sağ çıkar ve hariç tutulmadıkça yedeğin parçasıdır |
| WhatsApp pref'leri ve mod pref'leri | Bir Xposed modunun veri köküne yazdığı dosyalar WhatsApp durumu değildir (bölüm 10) |

---

## 10. Yabancı ve açıklanamayan artefaktlar

| Artefakt | Bulgu | Tier |
|---|---|---|
| WAEnhancer / WPPEnhacer (Xposed/LSPosed, `com.wmods.wppenhacer`) iz dosyaları | WhatsApp'ın parçası değil. Research archive'in mod notuna göre: `shared_prefs/WaGlobal.xml` (mod ayarları), `UnobfuscatorCache.xml`, `UnobfuscatorCacheStrings.xml`, `files/wae_stanzas.txt` (stanza logu), `databases/com_waenhancer_message_history.db`, `databases/MessageHistory.db` (anti-revoke store'ları). Yalnızca daha önceki, ayrı bir `wa-data-root` test yakalamasında görünürler | orada `found` |
| `shared_prefs/sender_key_bucketing_rollback.xml` | O yakalamanın mod izinde listelenmişti, ancak research archive'de düzeltildi: deneyin stok kodu (`SenderKeyBucketingRollback`) var ve dosya/anahtar adlarına literal olarak başvurulmuyor, bu yüzden modun mu stokun mu yazdığı kanıtlanmadı | `unknown` |
| Mevcut çekim (2.26.49.6) | `WaGlobal`, `Unobfuscator*`, `sender_key_bucketing_rollback`, `wae_stanzas` hiçbiri mevcut değil. Tek bir dökümde yokluk, modun hiç kurulmadığını göstermez | `found` (yokluk) |
| `app_/testdata/map_cache.key` (48 B) | Hiçbir WhatsApp sınıfı adını anmıyor; en iyi çıkarım cihazda bir test veya modlama aracı olduğu; secret kabul edin | sahip `unknown`, mod kökeni `inferred` |
| `databases/companion_device.db`, `databases/signal.db` (her biri 0 B) | Aynı saniyede oluşturma, APK'da literal yok: araç veya probe, WhatsApp değil | `inferred` |
| Mod algılama bağlamı | Böyle bir modun neyi hook'ladığı ve hangi tanımlayıcıların stok 2.27.2.2'de bulunmadığı için bkz. `WA_CLIENT_MOD_DETECTION.md` | n/a |

---

## 11. Hassasiyet haritası

| Sınıf | Nerede |
|---|---|
| `secret` | `axolotl.db`, `msgstore.db` (bütün olarak), `keystore.xml`, `acs_*`, `canonical_ent_credentials`, `fb_credentials_prefs`, `com.google.android.gms.appid`, `files/key`, `rc2`, `password_data.key`, `encrypted_backup.key`, `backup_token`, `foa_backup_token`, `cache/tigon_*` ve `SSLSessionCache`, `wam/WAMMetadataPrivateCredential-0`, `app_/testdata/map_cache.key` |
| `identifier` | `app_account_switching/accounts`, `files/me`, `files/Avatars/`, `wa.db`, `companion_devices.db`, `chatsettings.db`, JID başına CTWA pref'leri, thread-id secret'ları, `qpl/` trace'leri |
| `content` | `msgstore.db`, `status.db`, `files/ViewOnce/`, `Logs/`, `_jobqueue-WhatsAppJobManager` |
| `config` / `telemetry` / `none` | AB ve MobileConfig store'ları, sayaçlar, indirilebilir ve ağ-kaynağı asset'leri, decompressed lib'ler, ML modelleri |

---

## 12. Notlar / sınırlar

### 12.1 Sınırlar

| Sınır | Ayrıntı |
|---|---|
| Yalnızca statik ve yapısal | Canlı çalıştırma yok, trafik yakalama yok, hiçbir şey `tested` değil. Satırlar, pref değerleri ve secret'lar okunmadı |
| Bir cihaz, bir an | 2.26.47.5'ten yükseltildi (`cache/qpl`'ye göre); temiz bir kurulum veya başka bir hesap durumu farklı dosya kümelerine sahiptir. Değerlerin sunucu tarafı anlamı incelenmedi |
| Yalnızca consumer | Business (`com.whatsapp.w4b`) veri kökü incelenmedi; dosya kümeleri ve pref aileleri farklı olabilir |
| Obfuscated id'ler | Her `X/...` id'si bir 49.6 konumlandırıcısıdır; id'ler 2.27.2.2 için yeniden çözülmedi |
| Sayılar | Dosya sayıları ve boyutlar tek bir çekimden; msgstore satır sayıları bilerek çıkarıldı |

### 12.2 2.27.2.2'ye karşı yeniden kontrol (consumer smali, kendi kontrolümüz)

Yalnızca string varlığı (`apktool-base/smali*` üzerinde rg): `active_account`, `account_switching`, `ExoPlayerCacheDir`, `privacy_disclosure`, `NetworkResource`, `msgstore.db`, `axolotl.db`, `account_switcher.db`, `decompressed`, `ML_MODEL`, `Avatars`, `backup_token`, `encrypted_backup.key`, `password_data.key`, `ab-props`, `app_light_prefs`, `qpl_sampling_config_v2`, `_jobqueue-`, `startup_prefs`, `com.whatsapp_preferences`, `keystore.xml`, `ViewOnce`, `mobileconfig`, `wa_bwe_pl_classifier`, `params_map_v4`, `chatsettings.db`, `companion_devices.db`, `daily_metrics.db`, `status.db`, `qp_payload.db`, `stickers.db`, `emojidictionary.db`, `sync.db`, `wa.db`, `backup.db`, `commerce.db`, `payments.db`, `events.db`, `location.db`, `media.db` hepsi geçer. `FFLogger.sql` bir native-lib string'idir (smali'de değil; native string'ler `WA_LOCAL_STORAGE.md` bölüm 17'ye göre aynıdır). Bu yalnızca ad sürekliliğini gösterir.

### 12.3 Bilinmeyen / doğrulanmamış öğeler

| # | Öğe | Durum |
|---|---|---|
| 1 | `app_/testdata/map_cache.key` sahibi ve kökeni | `unknown` |
| 2 | `companion_device.db` ve `signal.db` (0 B) sahibi | `unknown` (araç çıkarımı) |
| 3 | `files/key` (crypt14 anahtarı) yazıcısı | `unknown` |
| 4 | `force_wadb_check` değerini hangi prefs dosyasının tuttuğu | `unknown` |
| 5 | `X/07n` kümeleri `A00`/`A01` ve light-prefs yapıcısındaki `A02`/`A03` bayraklarının etkisi | `unknown` |
| 6 | `msgstore.db` üzerinde `auto_vacuum` 1 değerini kimin ayarladığı; WAL modu kaynağı `inferred` | `unknown` |
| 7 | `wa-backup.db` hazırlama konumu | `unknown` |
| 8 | Yerini alan `downloadable/doodle_emoji_*` ve `filter_*` dizinlerinin temizliği | `unknown` |
| 9 | 8 haneli `privacy_disclosure/<id>` id'lerinin ve `modules/i18n_*` 64-hex sonekinin anlamı | `unknown` |
| 10 | `app_light_prefs` değerlerinin alan düzeni (long/boolean ötesi tip baytları), `lib-assets/dso_deps`, `app_qpl` HyperThrift directive içeriği | `unknown` / `inferred` |
| 11 | `mobileconfig/*.mctable` ve `.meta`, `wam/` dosyaları ve PSID genişletmesinin iç yapısı | `unknown` |
| 12 | Her `files/` dizinini hangi context'in (uygulama vs hesap) yazdığı; hesap başına eski-kopya okuması | `inferred` |
| 13 | Boş 65 baytlık pref sayısı: research archive başlığı 16 diyor ama yalnızca chunk 3 20 tane listeliyor | doğrulanmadı, yeniden sayılmadı |
| 14 | ML modellerinin adların ötesinde `*_bwe_*` arama-özelliği eşlemesi | `inferred` |
| 15 | `cache/ai_presets_thumbnails` ve `Crash Reports`/`WebView` cache'lerinin sahibi | `inferred` |
| 16 | `login_failed`, `invalid_numbers` dosya semantiği ve hesap geçişindeki çökme-kurtarma checkpoint dosyası adı | `inferred` / `unknown` |
| 17 | Adla bulunan store sınıfı olmayan yaklaşık 40 msgstore tablosu/girişi (rol yalnızca sütunlardan) | `inferred` |
| 18 | Mod-iz pref'lerinin/DB'lerinin (bölüm 10) güncel WAEnhancer build'leriyle hâlâ eşleşip eşleşmediği | kontrol edilmedi |
| 19 | Business (`w4b`) veri kökü farkları | kontrol edilmedi |
| 20 | Burada yalnızca aileye göre listelenen pref chunk'ları için dosya başına sahip/anahtar ayrıntısı (tam anahtar başına listeler research archive'de kalır, belgeler arasında yaklaşık 180 çözülmemiş giriş) | yeniden doğrulanmadı |
