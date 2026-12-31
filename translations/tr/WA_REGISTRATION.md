<!-- src-sha1: 1a63bcfe8512fbafbbfe74a34f57b35cd88a7f6a -->
# WhatsApp Registration — Full RE Report
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** Android birincil istemcisinin `/v2/*` HTTPS API'si üzerinden telefon numarası kaydı (endpoint tablosu, endpoint başına istek ve yanıt alanları, OTP teslim yöntemleri ve yöntem seçimi, hata reason'ları, bekleme ve yeniden deneme alanları, gönderilen cihaz ve bütünlük değerleri, Signal key bundle), kayıt Noise handshake desenleri, push tabanlı kod teslimi, hesap taşıma ikinci faktörü (`wa_old`), rıza ve yaş kapısı, kayıt sonrası bootstrap ve 2.27.2.2 doc_id'leriyle kayıt alanındaki w:mex operasyonları

---

## 1. Genel bakış

Birincil telefonun kaydı, `v.whatsapp.net` ile yapılan bir HTTPS istek/yanıt protokolüdür; bir XMPP/chatd alışverişi değildir. İstemci her adımda bir parametre kümesi gönderir, sunucu `status` ve `reason` içeren JSON ile yanıt verir. Yalnızca `/v2/register` `status=ok` döndürdükten sonra istemci `g.whatsapp.net`'e chatd Noise bağlantısını açar (bölüm 12). Aşağıdakilerin tümü statik analizdir (smali string kontrolleri, research archive kanıtları); ağ üzerinde hiçbir şey gözlemlenmedi.

| Bölüm | Ne | Nerede belgelenmiş |
|------|------|------------------|
| `/v2/*` REST API | 2.27.2.2 tablosunda 16 endpoint (bölüm 2) | bu rapor |
| OTP yöntemleri | `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `send_sms`, `silent_auth`, `passkey`, push ile teslim edilen kod (bölüm 4) | bu rapor |
| İkinci faktör, 2FA PIN, parola, forgot-PIN silme | aynı endpoint'ler, `security_code` reason'ı | [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) bölüm 3-5 |
| Attestation değerleri (`gpia`, `regtime_ka`, key attestation) | ek istek parametreleri | [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| Yanıtlardaki ban / itiraz payload'ları | `violation_type`, `appeal_token`, `custom_block_screen` | [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) |
| `v.whatsapp.net` için relay sağlayıcıları ve yeniden deneme stratejileri | cloud-function relay, backoff | [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) bölüm 7 |
| Kayıt öncesi ekranlar, deep link'ler, login öncesi gönderilen id'ler | hesapsız yüzey | [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) |
| Noise handshake varyantları (XX / IK / ML-KEM-512) | chatd transportu | [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md) |
| Companion (bağlı cihaz) kaydı | farklı yol, `/v2/*` OTP yok | [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) |
| Kayıt alanındaki w:mex operasyonları (parolalar, passkey'ler, upsell'ler, yaş, ACS token) | bölüm 14 | bu rapor, id'ler ayrıca [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md) içinde |

Obfuscate edilmiş id'ler build başına değişir ve bir sürüm etiketi taşır. 2.27.2.2 tutucuları string üzerinden yeniden çözüldü: endpoint tablosu `X/Now` (`smali_classes12`), kayıt HTTP yöneticisi `X/O52`, key-bundle yardımcısı `X/NrP`, köprü `com.whatsapp.registration.core.http.KotlinRegistrationBridge` (obfuscate edilmemiş ad, tüketici tarafı 14482 smali satırı, Business 14475). [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) raporu 2.26.41.6 tutucularını (`K49`, `AbstractC45307Jps`) adlandırır.

| Tier | Burada anlamı |
|------|--------------|
| `found` | 2.27.2.2 smali'sinde okunan string veya bağlantı, ya da etiketli sürümdeki research archive kanıtı |
| `inferred` | adlardan veya kod biçiminden türetildi, değer olarak okunmadı |
| `unknown` | statik olarak çözülemiyor veya yeniden okunmadı |

Kanıt temeli: research archive `Protocols/mobile-registration/` (araştırma 2.26.36.1'de, 2026-12-10'da 2.26.49.6'ya ve 2026-12-30'da 2.27.2.2'ye karşı yeniden doğrulandı) artı endpoint tablosu, key-bundle string'leri, reason string'leri, parser başına yanıt anahtarı okumaları, push string'leri ve Business varlığına ilişkin kendi 2.27.2.2 kontrolleri. Canlı bir sunucuda hiçbir şey `tested` değildir.

---

## 2. Transport, host'lar ve endpoint tablosu

### 2.1 Host'lar

| Host | Kullanım | Tier |
|------|-----|------|
| `v.whatsapp.net:443` | HTTPS REST `/v2/*` | found (`smali_classes15/X/WCo`, `X/WuY` içinde ve `libwhatsapp.so` içinde literal) |
| `g.whatsapp.net:443` (+ `g-fallback`) | Noise gateway (kayıttan sonra chatd) | found (`e1`..`e16.whatsapp.net` DNS map'li `smali/X/1UD`, `X/WCo`) |
| `android.clients.google.com`, `mtalk.google.com:5228`, `firebaseinstallations.googleapis.com` | push ile teslim edilen kodlar için kullanılan Google push kaydı | inferred (üçüncü taraf istemci; Play Services kodu, APK içinde değil) |

Her iki WhatsApp host'u da 2.26.36.1'in pinned-host listelerindedir (orada `found`; 2.27.2.2'de yeniden okunmadı).

### 2.2 İstek zarfı

| Öğe | Değer | Tier |
|------|-------|------|
| Yöntem | POST, parametreler `name=value` çiftleri olarak | inferred (tam serileştirme yakalanmadı) |
| Gövde koruması | kodlanmış parametre string'i, istemcide gelen bir sunucu açık anahtarına mühürlenir (ephemeral X25519 + AES-256-GCM, gövde `ENC=<base64url>`); literal `ENC` 2.27.2.2 endpoint sınıfı `X/Now` içinde mevcuttur, yapı çalışan bir üçüncü taraf istemciden gelir | literal found; yapı `inferred` (üçüncü taraf istemci), yeniden okunmadı |
| Bayt parametreleri | `authkey`, `e_*`: Base64 URL-safe, padding yok; `id`, `backup_token`, `foa_backup_token`, `wipe_token`: percent-encoding; `expid`: 16 bayt big-endian UUID, sonra Base64url | found (2.26.36.1 builder `C40638HrQ`), yeniden okunmadı |
| Stack seçimi | Kotlin köprüsü ile native `wamsys` istemcisi arasında, config 24762 / flag 24763 ile seçilir | found (2.26.41.6, bkz. [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.1) |
| Yeniden deneme | `RetryingHttpClient`: en fazla 4 deneme, stratejiler `ORIGINAL`, `HOST`, `PROXY`, `DOMAIN_FRONTING` | found (2.26.41.6, bkz. [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) 7.3) |

### 2.3 Endpoint tablosu (XOR 0x12 çözülmüş, 2.27.2.2)

Yollar `0x12` ile XOR'lanmış string'ler olarak saklanır ve çalışma zamanında çözülür (`found`; 2.26.36.1 `AbstractC40286Hkc`, 2.26.49.6 `X/LSC` ile aynı şema). 2.27.2.2 sınıfı `X/Now` tam olarak 16 yola ek olarak literal `ENC`'ye çözülür:

| Yol | Köprü metodu (2.27.2.2 obfuscate adı) | Rol | Tier |
|------|------------------------------------------|------|------|
| `/v2/exist` | `performSameDeviceCheck` (`A0A`) | numaranın hesap durumu, uygun yöntemler, bekleme süreleri, ikinci faktör yöntemleri | found |
| `/v2/code` | `generateAuthCode` (`A08`) | bir `method` için OTP iste | found |
| `/v2/register` | `registerPhoneNumber` (`A07`) | kodu (ve `security_code`) ile key bundle'ı gönder | found |
| `/v2/security` | `verifySecurityCode` (`A0B`) | eski 2FA PIN yolu (flag 26215 kapalı) | found (2.26.41.6 gate) |
| `/v2/challenge` | `challengeRequest` (`A0F`) | ek challenge turu | found |
| `/v2/consent` | `makeConsentRequest` (`A06`), `sendConsentResult` (`A09`), parser `A0V` | rıza ve yaş kapısı | found |
| `/v2/autoconf` | `makeAutoconfRequest` (`A0E`) | otomatik yapılandırma (sessiz doğrulama) | found |
| `/v2/autoconf_verifier` | `makeAutoconfVerifierRequest` (`A0I`) | autoconf'un verifier adımı | found |
| `/v2/passkey_auth` | `passkeyAuth` (`A0J`) | passkey assertion girişi | found |
| `/v2/wfs` | `wfsAuth` (`A0H`) | Meta SSO ("WFS") kimlik doğrulaması | found |
| `/v2/reg_onboard_abprop` | `performABPropCheck` (`A0G`) | chatd öncesi AB props (`ab_key`, `ab_hash`) | found |
| `/v2/device_logout_send`, `/v2/device_logout_fetch` | `sendAccountDefenceDeviceConfirmation` (`A0D`), `fetchAccountDefenceDeviceConfirmation` (`A0C`) | hesap taşımada eski cihaz onayı (bölüm 13) | yollar ve metod etiketleri için found; hangi metodun hangi yolu çağırdığı: inferred |
| `/v2/client_log`, `/v2/pre_pn_client_log` | `sendClientFunnelLog` (`A03`), `sendPrePNClientFunnelLog` (`A04`) | funnel telemetrisi, numara öncesi varyant yalnızca phone id gönderir | found |
| `/v2/invite_preview` | bir köprü metoduna eşlenmedi | 2.26.49.6'da eklendi | found (yol); rol unknown |
| `/v2/acverify_request`, `/v2/acverify` | yok | 2.26.36.1 tablosunda listelenmişti; 2.26.49.6 ve 2.27.2.2'de düz ya da XOR string olarak yok | kaldırıldı veya yeniden adreslendi, unknown |

Köprü metod harfleri build'ler arasında değişti (2.26.36.1: `verifySecurityCode` = `A0C`; 2.27.2.2: `A0B`). `KotlinRegistrationBridge/<name>` log etiketleri sabit çıpadır.

---

## 3. Akış ve durum makinesi

| # | Adım | Endpoint | Kanıt |
|---|------|----------|----------|
| 1 | EULA kabul edildi, telefon girildi (`RegisterPhone`: `cc`, `in`) | yok | found (2.26.36.1'de `master_tos_accepted` pref) |
| 2 | chatd öncesi AB props alınır (`ab_key`, `ab_hash`; yanıtta ayrıca `exp_cfg`, `sim_check`) | `/v2/reg_onboard_abprop` | found |
| 3 | Numara için hesap durumu ve yöntem uygunluğu | `/v2/exist` | found |
| 4 | İsteğe bağlı kısayollar: `passkey_auth_challenge` varsa passkey girişi; `/v2/autoconf` ile sessiz doğrulama | `/v2/passkey_auth`, `/v2/autoconf` | found |
| 5 | Kullanıcı veya sunucu bir `method` seçer; kod istenir | `/v2/code` | found |
| 6 | Dallar: `/v2/challenge`, `/v2/consent`, cihaz onayı (bölüm 13) | bkz. 2.3 | found |
| 7 | Kod gönderilir; ikinci faktörlü hesapta `reason=security_code` ve `security_code` ile ikinci bir `/v2/register` | `/v2/register` | found (ikinci tur için 2.26.41.6) |
| 8 | `status=ok`: `login`, `lid`, `edge_routing_info`, ... ayrıştırılır; chatd Noise bağlantısı açılır | `/v2/register` sonra `g.whatsapp.net` | found / inferred (bölüm 12) |

Mevcut bir hesap ayrı bir API değildir: aynı `exist` / `code` / `register` çağrıları onu da karşılar, ek yanıt alanlarıyla (`possible_migration`, `acc_tr_eligible`, `wa_old_eligible`; bkz. [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.2). 4-6. adımların sırası parser kümesinden ve ekranlardan `inferred`'dir; hangi dalın uygulanacağına sunucu karar verir.

Ekran sırası (sınıf adlarından inferred, sınıflar için `found`): tablet girişi (`RegTabletIntroActivity`) > EULA > telefon girişi (`RegisterPhone`) > doğrulama (`VerifyPhoneNumber` / flash-call / e-posta ekranları) > 2FA yöntem sayfası (`Dynamic2faMethodSelectionBottomSheet`) > PIN (`VerifyTwoFactorAuth`) > ad ve fotoğraf (`RegisterName`) > izin primer'ları > upsell'ler. Mevcut bir numarayı değiştirmek aynı paket ailesinde `ChangeNumber` / `ChangeNumberNotifyContacts` kullanır (2.26.36.1, `found`).

---

## 4. OTP yöntemleri ve yöntem seçimi

### 4.1 `method` değerleri

| `method` | Teslim | İstemci sınıfları (etiketlenmedikçe 2.27.2.2) | Tier |
|----------|----------|------------------------------------------|------|
| `sms` | kodlu kısa mesaj; Play SMS Retriever ile otomatik okuma | `app/verifyphone/*`, `SMSRetrieverAppInactiveReceiver` (exported, GMS `SEND` izni), alarm `RegRetryVerificationReceiver` | found |
| `voice` | kodu okuyan sesli arama; bu yolda reCAPTCHA işleyicisi | `recaptcha/VoipRecaptchaClientHandler` (2.27.2.2'de mevcut) | found; reCAPTCHA rolü sınıf adından `inferred` (2.26.36.1 haritası) |
| `flash` | flash call: arayan numarasının kodu taşıdığı gelen arama (`cli_*` alanları) | `app/flashcall/*`; manifest'te `READ_CALL_LOG`, `ANSWER_PHONE_CALLS`, `MANAGE_OWN_CALLS`, `CALL_PHONE` izinleri | found; caller-id mekanizması `inferred` |
| `wa_old` | kod, numaranın eski telefondaki mevcut WhatsApp'ı içinde teslim edilir | alanlar `wa_old_eligible`, `wa_old_wait`, `wa_old_length`, `wa_old_device_name` | found (alanlar) |
| `email_otp` | kurtarma e-postasına kod, ayrıca `v.whatsapp.com/<code>` veya `whatsapp://r?c=<code>` bağlantısı ile | `verification/email`, alanlar `email_otp_eligible`, `email_otp_wait`, `email_otp_length`, `email` | found; bağlantı işleme [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) 4.2'de |
| `send_sms` | kullanıcı sunucunun verdiği bir numaraya SMS gönderir (`send_sms_number`) | `verification/sendsmstowa`, `app/sendsmstowa`; alanlar `send_sms_eligible`, `send_sms_wait` | found; yön (kullanıcıdan WhatsApp'a) `SendSmsToWa` sınıf adından `inferred` |
| `silent_auth` | operatör tarafı sessiz doğrulama, kullanıcı girdisi yok | `verification/silentauth/VerifySilentAuthUseCase` (`ipification` string'i mevcut); alanlar `silent_auth_eligible`, `carrier_silent_auth_eligible`, `silent_auth_ts_43_eligible`, `silent_auth_uri`, `ts_43_cred`, `ts_43_nonce` | found (string'ler); TS.43 dijital kimlik bilgisi ve hücresel bağlama mekaniği 2.26.36.1 haritasından, 2.27.2.2'de yeniden okunmadı |
| `passkey` | `/v2/passkey_auth` üzerinde FIDO2 assertion | `verification/passkey`; `exist` / `code` yanıtlarında `passkey_auth_challenge`, `passkey_credential`; passkey yanıtında `credential_create`, `cred_token` | found |
| `password` | kod konumunda hesap parolası zarfı | [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6 | orada found |
| push ile teslim | OTP bir HTTP yanıtında değil, sessiz bir push olarak gelir (bölüm 11) | `GcmListenerService`, `push_token`, `push_code` | found (Android tarafı) |

`sms`, `voice`, `flash`, `wa_old`, `email_otp`, `password`, `passkey`, `send_sms` değer kümesi, sunucu güdümlü sayfanın (`RequestServerDrivenOtpCodeBottomSheetFragment`) 2.26.41.6 listesidir; 2.27.2.2'de yeniden okunmadı (bir yöntemin eklenip eklenmediği `unknown`). `second_factor_methods` ek olarak `twofac_pin`, `oauth_email`, `wipe_full`, `wipe_offline` taşır ([WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6).

### 4.2 Yöntemi kim seçer

| Mekanizma | Ayrıntı | Tier |
|-----------|--------|------|
| Sunucu uygunluğu | `/v2/exist` yöntem başına `*_eligible`, `*_wait`, `*_length` alanları döndürür (bölüm 8); istemci yalnızca uygun yöntemleri sunar | found (alan adları); gate mantığı `inferred` |
| Sunucu sıralaması | `recommended_method`, `fallback_methods`, `num_visible_dbs_methods`, `first_dbs_eligible` (`exist` / `code` yanıtı) | found (anahtarlar); UI kullanımı `inferred` |
| Sunucu güdümlü sayfa | `RequestServerDrivenOtpCodeBottomSheetFragment` sunucunun listesini çizer | found (2.26.36.1 / 2.26.41.6) |
| Sunucunun zorladığı sonraki adım | `next_method`, `next_method_required` (code ve register yanıtları); reason `next_method` | found (anahtarlar) |
| İstemci fallback'leri | bir başarısızlıktan sonra istemci başka bir yöntem sunar; `flash_disabled`, `sms_required` bunu yönlendirir | reason'lardan `inferred` |
| Kullanıcı seçiminden önceki sessiz yollar | `autoconf`, `passkey_auth` | found |

Yöntem seçimini şekillendiren istemci istek alanları: `method`, `context`, `token` (önceki bir yanıttan), `clicked_education_link`, `manage_call_permission`, `call_log_permission` (flash), `client_start_message`, `advertising_id`, `prefer_sms_over_flash` (`X/O52` içinde literal), `education_screen_displayed` (`RequestCodeRepository` içinde literal), ikisi de 2.27.2.2.

---

## 5. İstek alanları

2.27.2.2'de `KotlinRegistrationBridge` ve `X/O52` içinde bulunan literal'ler (`found`). Hangi isteğin hangi alanı taşıdığı hepsi için endpoint başına yeniden izlenmedi; endpoint sütunu yalnızca research archive'in izlediğini belirtir (2.26.36.1 / 2.26.41.6).

| Grup | Alanlar | Notlar |
|-------|--------|-------|
| Numara ve yerel ayar | `cc`, `in`, `lg`, `lc` | ülke arama kodu, ulusal numara, dil, ülke; `lg`/`lc` `Locale`'den (2.26.36.1) |
| Cihaz kimliği | `id`, `fdid`, `expid`, `access_session_id`, `backup_token`, `foa_backup_token`, `advertising_id`, `pid` | `id` ve `backup_token` kalıcılaştırılmış rastgele baytlardır; `expid` bir UUID'dir; `fdid` bir cihaz parmak izi UUID'sidir (2.26.36.1, `fdid` üretim yeri unknown) |
| OTP | `method`, `code`, `context`, `token`, `auth_response`, `reason`, `entered`, `mistyped`, `push_token`, `push_code` | `token` aynı zamanda bir build kanıtıdır (bölüm 6) |
| İkinci faktör | `security_code`, `reset`, `wipe_token`, `credential`, `cred_token`, `wipe`, `poll_2fa` | bkz. [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6-3.7 |
| Flash call | `clicked_education_link`, `manage_call_permission`, `call_log_permission` | `/v2/code` üzerinde gönderilir (2.26.41.6) |
| Autoconf | `client_capabilities`, `encrypted_verifier_data`, `feo2_query_status`, `cred_token` | `feo2_query_status` ayrıca `X/O52` içindedir |
| Rıza ve yaş | `consent`, `consent_id`, `consent_version`, `consent_decision`, `consent_entrypoint`, `dob`, `age_lower_bound`, `age_source`, `supports_paa`, `parent_verification`, `create_paa` | bölüm 9 |
| Telemetri | `action_taken`, `event_name`, `current_screen`, `previous_screen`, `client_metrics`, `source`, `entrypoint`, `exist_entrypoint`, `request_source`, `language_selector_time_spent`, `language_selector_clicked_count`, `tos_version` | funnel log'ları ve atıf |
| Business / coex | `coex_products`, `coex_usecase`, `is_eu_smb`, `is_meta_verified` | SMB ve birlikte var olma akışları; anlam adlardan `inferred` |
| Web / davet | `web_registration`, `web_registration_otp`, `invite_registration`, `server_invite_otp`, `server_invite_otp_consumed`, `unban_otp`, `unban_registration`, `nta_nonce`, `nta_registration` | `X/O52` içinde literal'ler; akışlar izlenmedi |

2.26.36.1 envanteri, istek builder'ına geçirilen 43 parametreyi ve bir map olarak geçirilen telefon (telephony) kümesini sayar. Endpoint başına minimum küme `unknown`'dır (yakalama gerekir).

---

## 6. Gönderilen cihaz ve bütünlük değerleri

| Değer | Param | Kaynak | Tier |
|-------|-------|--------|------|
| Phone id | `fdid` (ve pref `phoneid_id`) | UUID, ilk açılış | found (2.26.36.1) |
| Cihaz kayıt kimliği | `id` | Block Store değeri `perf_device_id`, fallback yerel `backup_token` dosyası | found (2.26.36.1) |
| Kurtarma bağlantısı | `backup_token`, `foa_backup_token` | diskte şifreli saklanan rastgele token (`backup_token` / `backup_token_v2` dosyaları); `backup_token_error`, `backup_token_source`, `backup_token_retrieval_error` hataları bildirir | literal'ler found; üretim 2.26.36.1 |
| Reklam id'si | `advertising_id` | Google Advertising ID | found |
| Telefon (telephony) | `mcc`, `mnc`, `sim_mcc`, `sim_mnc`, `sim_state`, `simnum`, `sim_type`, `network_radio_type`, `network_operator_name`, `sim_operator_name`, `roaming_type`, `cellular_strength`, `hasinrc`, `device_name` | `TelephonyManager` (operatör string'i üzerinde regex ile MCC/MNC, 2.26.36.1) | `X/O52` içinde literal'ler found; endpoint başına kullanım unknown |
| Cihaz durumu | `device_ram`, `first_api_level`, `airplane_mode_type`, `airplane_mode_on`, `is_foa_fdid_app_installed`, `tmobile_exp`, `preloads_app_manager_id`, `preloads_attribution`, `downloader_stub`, `was_activated_from_stub` | sistem özellikleri ve kurulum kaynağı | literal'ler found; anlam adlardan `inferred` |
| İzin durumu | `read_phone_permission_granted`, `call_log_permission`, `manage_call_permission` | çalışma zamanı izin kontrolleri | literal'ler found |
| İstemci kaynağı kanıtı | `token` | uygulama imzalama sertifikası, `classes.dex` özeti ve telefon numarası üzerinde MAC, APK içinde paketlenmiş bir kaynaktan anahtarlanır; build'e özgü | found (2.26.36.1 `C40419Hmz`), 2.27.2.2'de yeniden okunmadı: değişmediği `unknown` |
| Play Integrity | `gpia` | Standard Integrity token, ab-prop **3753** ile kapılı (varsayılan `false`), cloud project `293955441834` | found, bkz. [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) 3.2; sunucu tarafı uygulaması unknown |
| Key attestation | `regtime_ka` (`X/O52` içinde job etiketi) | native koda verilen statik alias keystore attestation'ı | found (etiket); tüketici unknown, bkz. [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| reCAPTCHA | `recaptcha` | varsa reCAPTCHA Enterprise sonucu | found (literal ayrıca `BanAppealExistRequester` içinde) |
| SIM bağlama | `sim_binding`, `sim_check`, `sim_binding_warning`, `sim_status`, `pref_cached_sim_status` | `performSameDeviceCheck` içinde `SIMBIND` log etiketi; AB-prop yanıtından okunan `sim_check`; `CheckIfReinstalledTask` | literal'ler found; mekanizma `inferred` |
| AB durumu | `ab_key`, `ab_hash`, `offline_ab`, `pref_pre_chatd_ab_hash`, `exp_cfg` | `/v2/reg_onboard_abprop` | found |
| Noise statik anahtarı | `authkey` | istemci chatd Noise statik açık anahtarı, kaydı sonradan kullanılan Noise kimliğine bağlar | found (2.26.36.1); açık yarı `inferred` |
| Signal bundle | `e_*` | bölüm 7 | found |
| Dolandırıcılık / yeniden kurulum | `rc`, `rc2`, `pid`, `jest_e2e`, `suma`, `eu` | `X/O52` içinde literal'ler | found; anlam `unknown` |

Bunlardan hangisini sunucunun tarttığı, hangisine göre reddettiği veya yalnızca logladığı `unknown`'dır. Bu rapor, bunlardan herhangi birinin nasıl üretileceğini veya değiştirileceğini anlatmaz.

---

## 7. Signal kayıt key bundle'ı

`X/NrP` yardımcısı tarafından `/v2/register`'a eklenir (2.27.2.2; 2.26.49.6'da `X/LVl`, 2.26.36.1'de `C40430HnC`). Tüm değerler açık materyal artı bir imzadır; hiçbir özel anahtar yüklenmez.

| Param | İçerik | Tier |
|-------|---------|------|
| `authkey` | chatd Noise statik açık anahtarı (AuthKeyStore, `keystore.xml` içinde `client_static_keypair`) | found; açık yarı `inferred` |
| `e_ident` | libsignal kimlik açık anahtarı, Curve25519, 32 bayt | found |
| `e_keytype` | eğri tipi, değer `{5}` (Curve25519) | found 2.26.36.1; 2.27.2.2'de yeniden okunmadı |
| `e_regid` | kayıt id'si, 4 bayt | found |
| `e_skey_id` | signed-prekey id'si, 3 bayt | found (genişlik 2.26.36.1) |
| `e_skey_val` | signed-prekey açık anahtarı, 32 bayt | found |
| `e_skey_sig` | signed prekey imzası (XEdDSA, 64 bayt); null kontrol mesajı `signedPreKey signature is null` | found (mesaj `X/NrP` içinde); algoritma `inferred` |
| `e_pq_last_resort_id`, `_val`, `_sig` | post-quantum last-resort prekey id'si, açık anahtar, imza | found (2.26.49.6'da yeni, 2.27.2.2'de `X/NrP` içinde mevcut); anlam `inferred` |

Aynı materyalin yerel depolaması: `axolotl.db` (`identities`, `signed_prekeys`, `prekeys`, `kyber_prekeys`), bkz. [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md).

---

## 8. Endpoint başına yanıtlar (2.27.2.2)

Her köprü parser'ı içinde JSON sonucundan okunan anahtarlar (literal anahtarlı `JSONObject.opt*`, `found`). Tipler ve birimler tablolanmadı; aksi belirtilmedikçe anlam anahtar adından `inferred`'dir. Tüm parser'lar `status` ve `reason`'ı paylaşır.

| Endpoint (parser, 2.27.2.2 harfi) | Okunan anahtarlar |
|------------------------------------|-----------|
| `/v2/exist` (`parseSameDeviceCheckResponse`, `A0A`) | `login`, `lid`, `is_device_trusted`, `retry_after`, `server_time`; bekleme süreleri `sms_wait`, `voice_wait`, `wa_old_wait`, `email_otp_wait`, `send_sms_wait`, `silent_auth_wait`, `flash_wait`; uzunluklar `sms_length`, `voice_length`, `wa_old_length`, `email_otp_length`; uygunluk `wa_old_eligible`, `email_otp_eligible`, `silent_auth_eligible`, `silent_auth_ts_43_eligible`, `carrier_silent_auth_eligible`, `send_sms_eligible`, `acc_tr_eligible`, `first_dbs_eligible`; `email`, `wa_old_device_name`; `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait`; `passkey_auth_challenge`, `passkey_credential`; `flash_type`, `cli_cc`, `cli_prefix`, `cli_match_length`; `silent_auth_uri`; `autoconf_type`, `autoconf_cf_type`; `link_choice`, `verify_pn_device`, `source_acct`, `server_start_message`; `need_chat_restore_pn_verify`, `first_party_migration_initiated`, `fpm_initiated_cross_platform`; `second_factor_methods`, `fallback_methods`, `recommended_method`, `num_visible_dbs_methods`; `pending`, `consent_id`, `consent_version`; `paa_role`, `paa_pending`; `coex_products`, `coex_usecase`, `lid_blocklist`, `is_eu_smb`; ban ve yükseltme: `in_app_ban_appeal`, `appeal_token`, `violation_type`, `violated_policy`, `violation_reason`, `version_upgrade`, `custom_block_screen` |
| `/v2/code` (`parseGenerateAuthCodeResponse`, `A08`) | `login`, `lid`, `retry_after`, `length`, `code`; bekleme süreleri `sms_wait`, `voice_wait`, `wa_old_wait`, `flash_wait`, `silent_auth_wait`, `send_sms_wait`, `email_otp_wait`; `param`; flash `cli_filter`, `cli_cc`, `cli_prefix`, `cli_match_length`, `flash_timeout`; `notify_after`; `next_method`; `send_sms_number`; `email`, `email_otp_eligible`; `uri`; `code_list`; `image_blob`, `audio_blob`, `aux_attributes` (challenge medyası); `auth_challenge`, `passkey_auth_challenge`, `passkey_credential`; `ts_43_cred`, `ts_43_nonce`; `wipe_token`, `reset_method`, `wipe_type`; `autoconf_type`; `second_factor_methods`, `fallback_methods`, `recommended_method`, `num_visible_dbs_methods`; `lid_blocklist`, `is_eu_smb`; yukarıdaki gibi ban ve yükseltme anahtarları |
| `/v2/register` (`parseRegisterPhoneResponse`, `A07`) | `login`, `lid`, `retry_after`, `guess_wait`, `min_poll`, `server_time`, `edge_routing_info`; `voice_length`, `sms_length`, `sms_wait`, `voice_wait`, `flash_wait`; `next_method_required`; `security_code_set`; `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait`, `wipe_expiry_time`; `wa_ac_machine_id`; `ent_access_token`, `ent_canonical_fbid`; `secure_verifier`; `passkey_credential`, `passkey_aaguid`, `password_manager`; `second_factor_methods`, `fallback_methods`, `is_device_trusted`; `autoconf_type`; `pending`, `consent_id`, `consent_version`; `paa_role`, `paa_pending`; `sim_binding_warning`; `coex_usecase`, `lid_blocklist`, `need_chat_restore_pn_verify`, `first_party_migration_initiated`, `fpm_initiated_cross_platform`; ban ve yükseltme anahtarları |
| `/v2/security` (`parseSecurityCodeResponse`, `A0B`) | `login`, `lid`, `guess_wait`, `server_time`, `min_poll`, `wipe_*`, `reset_method`, `security_code_set`, `wa_ac_machine_id`, `passkey_credential`, `consent_id`, `consent_version`, `paa_role`, `paa_pending`, `coex_*`, ban ve yükseltme anahtarları |
| `/v2/challenge` (`parseChallengeResponse`, `A0F`) | `login`, `challenge`, `retry_after` |
| `/v2/consent` (`parseConsentResponse`, `A0V`) | `login`, `lid`, `pending`, `retry_after`, `consent_id`, `consent_version`, `appeal_token`, `paa_link_token`, `paa_role`, `paa_pending`, `age_source`, `parent_verification`, `jurisdiction`, `lid_blocklist`, `first_party_migration_initiated`, `fpm_initiated_cross_platform` |
| `/v2/autoconf` (`parseAutoconfResponse`, `A0E`) | `register_start_message`, `attribute_list`, `version_upgrade`, `custom_block_screen` |
| `/v2/autoconf_verifier` (`parseAutoconfVerifierResponse`, `A0I`) | `version_upgrade`, `custom_block_screen` |
| `/v2/passkey_auth` (`parsePasskeyAuthResponse`, `A0J`) | `login`, `credential_create`, `cred_token` |
| `/v2/wfs` (`parseWfsAuthResponse`, `A0H`) | `login`, `lid`, `wa_ac_machine_id` |
| `/v2/reg_onboard_abprop` (`parseABPropCheckResponse`, `A0G`) | `ab_key`, `ab_hash`, `exp_cfg`, `sim_check` |
| cihaz onayı (`A0C`, `A0D`) | `login`, `lid`, `retry_after`, `first_party_migration_initiated`, `fpm_initiated_cross_platform` |

Kodda ve research archive'de görülen status değerleri: `ok`, `fail`, `sent`, `verified`. `new_jid` (eski research archive metninde anılır) 2.26.49.6 veya 2.27.2.2'deki kayıt sınıflarında isabet vermez; onu bir kayıt yanıt anahtarı olarak ele almayın.

---

## 9. Rıza, yaş kapısı ve ban payload'ları

| Öğe | Ayrıntı | Tier |
|------|--------|------|
| Rıza kapısı | `/v2/consent`; parser `A0V` `consent_id`, `consent_version`, `age_source`, `parent_verification`, `jurisdiction`, `paa_link_token` okur; istek `consent`, `consent_decision`, `consent_id`, `consent_version`, `dob`, `supports_paa` taşır | found (anahtarlar); anlam `inferred` |
| `/v2/register` enum'undaki yaş reason'ları | `consent`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `consent_minor`, `app_store_age`, `consent_parent_linking_ineligible`, `consent_parent_linking_already_registered` | found (hepsi 2.27.2.2 smali'sinde mevcut) |
| Ebeveyne bağlı hesap alanları | `paa_role`, `paa_pending`, `paa_link_token`, `create_paa`, `supports_paa`; ekran `RegisterAsDependentActivity` (2.26.36.1) | found (anahtarlar); "PAA" açılımı unknown |
| Yaş mex operasyonları | `AgeCollection`, `GetAgeExperience`, `SetAgeExperienceMutation`, `SubmitAge`, `GetUNKUAgeCollectionInfoQuery` (bölüm 14) | found |
| Kayıt yanıtlarında ban / engel | `violation_type`, `violated_policy`, `violation_reason`, `appeal_token`, `in_app_ban_appeal`, `custom_block_screen`, `version_upgrade`; engel ekranı `app/parole/CustomRegistrationBlockActivity` (2.26.36.1) | found; durum makinesi [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) içinde |

Kayıttan sonra genç tarafı ve sponsor tarafı rıza: [WA_TEEN_ACCOUNTS.md](WA_TEEN_ACCOUNTS.md).

---

## 10. Hata reason'ları, bekleme alanları ve hız sınırları

### 10.1 `/v2/register` reason enum'u (46 değer)

2.26.36.1'deki enum (`HJR`, 46 değer, `found`). 2.27.2.2'de 46 string'in her biri kayıt smali'sinde geçer (`found`; `old_platform`, `code_checkpoint`, `consent_*` varyantları ve `challenge_email_start` her biri tek bir sınıfta). Anlamlar adlardan `inferred`'dir; istemcinin tepkileri (ekran, yeniden deneme) yalnızca [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) bölüm 3.5'te işaretli satırlar için eşlendi.

| Grup | Reason'lar |
|-------|---------|
| Kod girişi | `incorrect`, `format_wrong`, `length_long`, `length_short`, `mismatch`, `missing`, `stale`, `bad_token`, `invalid_skey`, `bad_param`, `missing_param` |
| Tahmin ve gönderim sınırları | `too_many_guesses`, `guessed_too_fast`, `too_many`, `too_many_all_methods`, `too_recent`, `reset_too_soon` |
| Yönlendirme ve sağlayıcı | `no_routes`, `provider_timeout`, `provider_unroutable`, `temporarily_unavailable`, `ab_server_error`, `waiting_for_sms` |
| Yöntem yönlendirme | `next_method`, `send_sms`, `sms_required`, `flash_disabled`, `code_checkpoint` |
| İkinci faktör ve hesap taşıma | `security_code`, `second_code`, `device_confirm_or_second_code`, `challenge`, `challenge_email_start` |
| Politika ve uygunluk | `blocked`, `not_allowed`, `limited_release`, `biz_not_allowed`, `old_version`, `old_platform` |
| Rıza ve yaş | `consent`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `consent_minor`, `app_store_age`, `consent_parent_linking_ineligible`, `consent_parent_linking_already_registered` |

### 10.2 Bulunan hız sınırı ve bekleme sinyalleri

Sunucunun eşikleri, pencereleri ve numara veya cihaz başına muhasebesi `unknown`'dır. İstemcinin aldığı ve sakladığı şeyler:

| Sinyal | Nerede | Anlam (adlardan inferred) | Tier |
|--------|-------|-------------------------------|------|
| `retry_after` | `exist`, `code`, `register`, `challenge`, `consent`, cihaz onayı | başka bir denemeden önceki süre | found (anahtar); birim unknown |
| `sms_wait`, `voice_wait`, `flash_wait`, `wa_old_wait`, `email_otp_wait`, `send_sms_wait`, `silent_auth_wait` | `exist`, `code`, `register` | sonraki istekten önce kanal başına bekleme | found (anahtarlar); birim unknown |
| `guess_wait` | `register`, `security` | yanlış tahminlerden sonra bekleme (reason'lar `too_many_guesses`, `guessed_too_fast`) | found |
| `min_poll`, `notify_after` | `register`, `exist`, `code` | bekleyen adımlar için yoklama aralığı ve bildirim gecikmesi (cihaz onayı, sessiz yollar) | inferred |
| `wipe_wait`, `wipe_expiry_time`, `server_time` | `exist`, `register`, `security` | forgot-PIN bekleme süresi; istemci bunu dört duruma eşler, bkz. [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.7 | found |
| `*_length` | `exist` | beklenen kod uzunluğu | found |
| İstemci yeniden denemesi | `RetryingHttpClient`, backoff `clamp(r * (n*n - 1) * 4 * 1000, 0, 60000)` ms, sonuç kodları 2, 5, 7, 12 yeniden denenemez | transport yeniden denemesi, sunucu sınırı değil | found 2.26.41.6, bkz. [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) 7.3 |
| Kayıt öncesi hatırlatıcılar | alarmlar `RegRetryVerificationReceiver`, `OnboardingIncompleteReceiver`, `EnterPhoneNumberNotificationReceiver` | yerel yeniden etkileşim, sınır değil | found |

---

## 11. Push tabanlı kod teslimi

Kod, SMS veya sesli arama yerine platform push kanalı üzerinden gelebilir (Android bağlantısı için 2.26.36.1'de `found`, anahtar string'ler 2.27.2.2'de yeniden bulundu).

| Adım | Ayrıntı | Tier |
|------|--------|------|
| 1 | istemci `/v2/exist` üzerinde `push_token` gönderir (pref `c2dm_reg_id`'den FCM kayıt token'ı); `push_token` literal'i `X/O52` içinde | found (2.27.2.2) |
| 2 | sunucu sessiz bir FCM veri mesajı gönderir; `GcmListenerService` (`FirebaseMessagingService`, `smali_classes8`) `registration_code` map anahtarını okur; aynı servis şifreli payload anahtarlarını `enc_p`, `enc_iv`, `enc_c`, `enc_t` okur | found; şifreli alanların kodu sarıp sarmadığı: unknown |
| 3 | değer `registration_push_notif_code` pref'inde saklanır (`X/O52`, `RequestCodeRepository`, `X/OYW` içinde string'ler) | found |
| 4 | istemci bunu code isteğinde `push_code` olarak geri gönderir (`RequestCodeRepository`); pref exist kontrolünden sonra temizlenir | found (temizleme: 2.26.36.1) |

Firebase kimliği: `res/values/strings.xml` içindeki sender id ve app id (`gcm_defaultSenderId` = proje numarası `293955441834`, `google_app_id`) consumer ve Business 2.27.2.2'de aynıdır (`found`); aynı proje numarası Play Integrity cloud project'idir ([WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md)). Google check-in / installations / MCS handshake'i ve iOS (APNS `regcode`) varyantı üçüncü taraf bir referans istemciden gelir; bu APK içinde değildirler ve yalnızca `inferred`'dir. Burada yeniden üretilmezler.

---

## 12. `/v2/register` sonrası

| Adım | Ayrıntı | Tier |
|------|--------|------|
| 1 | `login` kendi JID'i olur, ayrıca `lid`, `server_time`, `edge_routing_info`, `security_code_set`, `wa_ac_machine_id`; kayıt pref'lerinde saklanır (`registration_jid`, `self_lid`, `registration_state`) | found (anahtarlar 2.27.2.2; pref adları 2.26.36.1) |
| 2 | `RegistrationCompletedReceiver` (exported, `REGISTRATION` imza izni) tamamlanmayı yayınlar; kardeş uygulama sinyali `com.whatsapp.SMBRegistrationCompleted` | found |
| 3 | `g.whatsapp.net:443`'e chatd Noise bağlantısı, `edge_routing_info` ile yönlendirilir; yeni bir hesabın ilk girişi düz bir login yerine kayıt verisi taşır | `inferred` (native transport, kayıt Java'sı değil) |
| 4 | tek seferlik prekey yüklemesi (IQ `xmlns="encrypt"`), prekey sayısı ve özet kontrolleri, passive/active geçişi, md ve usync IQ'ları, props, presence | sıra `inferred`, çalışan bir üçüncü taraf istemciden |
| 5 | app-state bootstrap (`syncd_prefs`, `sync.db`), ad ve fotoğraf (`RegisterName`), güvenilir cihaz kaydı (`AddTrustedDeviceMutation`, bölüm 14), passkey ve e-posta upsell'leri | found / inferred |

chatd handshake'i için Noise desenleri (XX, IK, `XXkem`, `XXkem-FS`, `XXkemEph`, `IKkem`, `IKkem-FS`, `IKkem2` ve fallback varyantları, ML-KEM-512 hibrit): `X/1l2` içinde 12 girişli tablo (2.27.2.2, `found`); ayrıntı [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md) içinde. Mobil prologue `WA` + sürüm baytları (`[5,2]` / `[5,3]` research archive kaynakları arasında çelişir): socket/native katmanında yazılır, 2.27.2.2 için `unknown`.

---

## 13. Hesap taşıma (`wa_old`) ve account-defence

Başka bir telefonda etkin olan bir numarayı kaydetmek ikinci faktör gereksinimini tetikler (`found` 2.26.36.1, string'ler 2.27.2.2'de yeniden bulundu).

| Öğe | Ayrıntı | Tier |
|------|--------|------|
| Tetikleyici | ilk `wa_old` koduyla `/v2/register` `reason=device_confirm_or_second_code` yanıtı verir, sonra `second_code` | found |
| Yol A: eski cihaz onayı | köprü `sendAccountDefenceDeviceConfirmation` (log etiketi `device_confirm_send`, 2.27.2.2'de sınıf `X/OhH`); eski telefonda bir "telefon değiştirmeyi onayla" bildirimi görünür; yeni istemci yoklar; ekran `app/accountdefence/DeviceConfirmationRegistrationActivity` | found (string'ler, sınıflar); wire gövdesi `inferred` |
| Yol B: ikinci kod | farklı bir kanal üzerinden ikinci bir kod (`/v2/code` `method=sms|voice|flash`), aynı `code` / `security_code` alanı ile gönderilir; özel bir param yok | found (2.26.36.1); wire `inferred` |
| Eski cihaz tarafı | `OldDeviceMoveAccountNoticeActivity`, `OldDeviceMoveAccountConfirmationDialogFragment`, `OldDeviceSecureAccountActivity`, `OldDeviceSecureAccount2FaActivity` | found (2.26.36.1) |
| `/v2/exist` içinde hesap öncesi bilgi | `email` (maskelenmiş kurtarma e-postası), `wa_old_device_name`, `wa_old_eligible`, `possible_migration`, yalnızca sunucu dahil ettiğinde gösterilir | found (`A0A` içinde anahtarlar: `email`, `wa_old_device_name`, `wa_old_eligible`); uygunluk kuralı sunucu tarafı, unknown; `possible_migration` 2.27.2.2'de tam string olarak bulunamadı |
| İlgili aktarım yolları | `AccountTransferManager` (`RegAccountTransferVerifyTokenMutation`, flag kapılı `acc_tr_eligible`), `AccountTransferReceiver` (`START_ACCOUNT_EXPORT`, güvenli keyguard gerekir), consumer ve Business kurulumları arasındaki doğrudan migrasyon sağlayıcıları | found; `RegAccountTransferRequestCodeMutation` 2.27.2.2'de bulunamadı |
| Kaldırılan adresleme | `/v2/acverify_request`, `/v2/acverify` | 2.26.49.6 veya 2.27.2.2 tablosunda yok; account-defence onayının yeni adreslemesi unknown |

---

## 14. Kayıt alanındaki w:mex operasyonları

Hesap kurulumuna ait, `w:mex` IQ transportu üzerindeki operasyonlar. doc_id'ler 2.27.2.2 için Android katalog değerleridir (`Querys/mex/research/2.27.2.2`, `found`), 49.6 kataloğuna karşı kontrol edildi. Değişkenler ve yanıt kökleri üçüncü taraf bir istemci kaynağından gelir (`baron-baileys-v2` `REGISTRATION_MEX_IDS`), yalnızca o kaynakta `found in`; iç içe yanıt alanları `unknown`'dır. Burada hiçbir şey `tested` değildir. Mutation'lar eski kaynak değerinden 2.27.2.2'ye aynı doc_id'yi korudu; query'ler değişti (bir desen, kural değil). Tam katalog ve rotasyon geçmişi: [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md).

### 14.1 Parola, passkey, güvenilir cihaz

| Operasyon | doc_id (2.27.2.2) | Değişkenler (üçüncü taraf kaynak) | Yanıt kökü | Not |
|-----------|-------------------|--------------------------------|---------------|------|
| `HasPasswordQuery` | `25386132944400003` | yok | `xwa2_has_password` | kaynak değeri `25379221318423478` eski |
| `SetPasswordMutation` | `33855141324134176` | `input{password, old_password?}` | `xwa2_set_password` | |
| `CheckPasswordMutation` | `26881928138061632` | `input{password}` | `xwa2_check_password` | |
| `DeletePasswordMutation` | `27247058691550586` | `input{password}` | `xwa2_delete_password` | |
| `PasskeyExistResponseQuery` | `29959071793682838` | yok | `xwa2_passkey_exist_response` | kaynak değeri `25188064727509430` eski |
| `PasskeyListExistResponseQuery` | `29302342196118997` | yok | `xwa2_passkey_list_exist_response` | kaynak değeri `26930537423220681` eski |
| `PasskeyRequestChallengeMutation` | `26311497405176139` | yok | `xwa2_passkey_request_challenge` | |
| `PasskeyVerifyChallengeMutation` | `26876394218624479` | `credential_id`, `authenticator_data`, `client_data_json`, `signature` | `xwa2_passkey_verify_challenge` | assertion alanları |
| `PasskeyDeleteMutation` | `25225683640428243` | `credential_id` | `xwa2_passkey_delete` | |
| `RegistrationPasskeyStartRegisterMutation` | `25415371271434748` | yok | `xwa2_reg_passkey_start_register` | |
| `RegistrationPasskeyFinishRegisterMutation` | `24611221275218156` | `credential_id`, `attestation_object`, `client_data_json` | `xwa2_reg_passkey_finish_register` | attestation alanları |
| `RegistrationPasskeyEnableMutation` / `DisableMutation` / `Clear` | `25147880151540247` / `27775237998742831` / `25111972538494859` | yok | `xwa2_reg_passkey_enable` / `_disable` / `_clear` | |
| `RegistrationPasskeyUpdateClientEncryptionStatusMutation` | `24866837389649930` | `encryption_enabled` | `xwa2_reg_passkey_update_encryption_status` | |
| `AddTrustedDeviceMutation` | `24522952587403287` | `device_id`, `device_name` (2.26.36.1) | `xwa2_add_trusted_device` | çağrı yeri `RegTrustedDeviceGraphQLHelper` |
| `UntrustTrustedDeviceMutation` | `26574930682133620` | `reason=REREG` (2.26.36.1) | `xwa2_untrust_trusted_device` | |

Eski `/v2/passkey_auth` yolu, 2.26.41.6'da kayıt ekranının passkey girişi için kullandığı yoldur ([WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) bölüm 7).

### 14.2 Upsell'ler, yaş, bağlama verisi, WAMO, ACS token

| Operasyon | doc_id (2.27.2.2) | Değişkenler | Yanıt kökü |
|-----------|-------------------|-----------|---------------|
| `GetRegistrationUpsells` | `7568663459923361` | yok | `xwa2_dynamic_reg_upsells` |
| `GetDynamicRegistrationUpsells` | `28809288025418238` | yok | `xwa2_dynamic_reg_upsells` |
| `RegistrationUpsellShown` / `RegistrationDynamicUpsellShown` | `25896605016620945` / `25435755019399064` | `upsell_id` | `xwa2_reg_dynamic_upsell_shown` |
| `RegAccountTransferVerifyTokenMutation` | `7580940708621318` | `token` | `xwa2_reg_account_transfer_verify_token` |
| `AgeCollection` | `28777969948525048` | yok | `xwa2_age_collection` |
| `GetAgeExperience` | `39911998051779941` | yok | `xwa2_get_age_experience` |
| `SetAgeExperienceMutation` | `26051006311231325` | `input{birth_year, country?}` | `xwa2_set_age_experience` |
| `SubmitAge` | `26049558371296621` | `input{birth_year, country?}` | `xwa2_submit_age` |
| `GetUNKUAgeCollectionInfoQuery` | `25889467174066434` | yok | `xwa2_get_unku_age_info` |
| `GenerateLinkingDataBundle` | `29616293324638717` | yok | `xwa2_waffle_generate_linking_data_bundle` |
| `GetCacheableUnlinkedDataBundle` / `GetUnlinkedDataBundle` / `GetDsbInfo` | `28227909353555527` / `27312253971806041` / `24832343819719050` | yok | `xwa2_get_cacheable_unlinked_bundle` / `xwa2_get_unlinked_bundle` / `xwa2_get_dsb_info` |
| `WamoUserIdVersion` / `SetWamoUserIdVersion` | `7832084743535023` / `8148672891859281` | yok / `version` | `xwa2_wamo_user_id_version` / `_set` |
| `WWWGetNonceForCompanionDevice` | `24635485196143064` | yok | `xwa2_ent_get_canonical_ent_device_nonce` |
| `WWWExchangeNonceForAccessToken` | `25727187160203620` | `nonce` | `xwa2_www_exchange_nonce_for_access_token` |
| `WWWTradeNonceForAccessTokens` | `24184092467936760` | `nonces` | `xwa2_www_trade_nonce_for_access_tokens` |
| `WWWCreateAccessToken` / `WWWCreateUser` / `WWWDeleteUser` | `7956082757804344` / `8548056818544135` / `7989555047767245` | `nonce`, `user_id` / `input` / yok | `xwa2_www_create_access_token` / `_create_user` / `_delete_user` |
| `WWWGetCertificates` | `26134625216181237` | yok | `xwa2_www_get_certificates` |
| `WWWTriggerAcountRecovery` (yazım WhatsApp'a aittir) | `24896267680055094` | `phone_number` (kaynak); `nonce_encryption_key`, `use_case`, `registration_trace_id`, `request_id` (uygulama, [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) bölüm 9) | `xwa2_www_trigger_account_recovery` |
| `WWWValidateCanonicalUser` | `26336216866031557` | `token` | `xwa2_www_validate_canonical_user` |
| `ValidateVerifierConfidence` / `GetAutoConfConfidenceChallenge` | `25879669248324812` / `25578301865133112` | `verifier_id`, `confidence` / yok | `xwa2_autoconf_validate_confidence` / `xwa2_autoconf_request_confidence_challenge` |
| `TosSetResult` | `25225843213776555` | `tos_id`, `result` | `xwa2_tos_set_result` |
| `GetAccountEmailStateQuery` | `40577184611896434` | unknown | unknown |

Notlar: `GetAccountEmailStateQuery` 2.27.2.2'de yenidir (49.6 kataloğunda yok; smali string'i `X/5OF` içinde); kayıtla bağlantısı addan `inferred`'dir. `GetImagineMeOnboarded` (`25082125671408942`) ve `DeleteImagineMeOnboarding` (`7106989772737677`) yalnızca üçüncü taraf kaynakta görünür ve hiçbir birinci taraf katalogda yoktur (2.27.2.2'de de yok). Aynı kaynak `SelfContactsQuery`, `SuggestedContactsV2` ve `UsyncQuery` için Android kataloglarından farklı id'ler sabit kodlar; Android 2.27.2.2 değerleri `29166244983007672`, `29369474772663779`, `29124469490552615`'tir (build başına üçüncü bir farklı değer, dolayısıyla "WA Web ile Android" açıklaması desteklenmiyor). Kişilerle ilgili operasyonlar (`ContactsUploadMutation`, `ContactsBackupMutation`, `ContactsBackupQuery`, `UserCountryCodeGet`) [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md) ve [WA_USYNC.md](WA_USYNC.md) içinde listelenir. Kullanıcı oturumu olmadan MEX'in kayıt öncesi kullanımı: [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) bölüm 8.

---

## 15. Sürüm farkları

| Değişiklik | 2.26.36.1 | 2.26.49.6 | 2.27.2.2 | Tier |
|--------|-----------|-----------|----------|------|
| Endpoint tablosu sınıfı | `AbstractC40286Hkc` | `X/LSC` | `X/Now` (`smali_classes12`) | found |
| `/v2/acverify_request`, `/v2/acverify` | mevcut | yok | yok | found |
| `/v2/invite_preview` | yok | mevcut | mevcut | found |
| `/v2/wfs` | `wfsAuth` metodu | research archive 49.6 metninde doğrulanmadı | `X/Now` içinde mevcut | found |
| Key bundle | 7 param | + `e_pq_last_resort_{id,val,sig}` | aynı 10 param (`X/NrP`) | found |
| Key-bundle yardımcı sınıfı | `C40430HnC` | `X/LVl` | `X/NrP` | found |
| Noise desen sınıfı | `C40491kT` | `smali/X/1X5` | `X/1l2` (`smali_classes2`) | found |
| Repository paketi | `p152ui/task` | yeniden okunmadı | `com.whatsapp.registration.ui.task` (düz adlar) | found |
| Mex doc_id'leri (bu alan) | başlangıç | eski değerlere karşı 28 eşleşti / yaklaşık 24 query değişti | yalnızca `SuggestedContactsV2` yeniden değişti | found |
| Yeni mex op | n/a | n/a | `GetAccountEmailStateQuery` | found |
| Business uygulaması | okunmadı | okunmadı | aynı köprü, key-bundle ve push string'leri mevcut (`smali_classes9` / `X/GDH`) | found (yalnızca varlık) |

---

## 16. Temel ayrımlar

| Karıştırmayın | Şununla | Fark |
|----------------|------|------------|
| Bu rapor (`/v2/*` HTTPS) | Companion eşleştirme | companion cihazlar chatd'ye null JID ve eşleştirme verisiyle bağlanır; OTP yok ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)) |
| `/v2/*` kaydı | `w:mex` hesap operasyonları | farklı transport ve id'ler; mex kümesi kaydın çevresindeki hesap yönetimidir |
| Yanıtlardaki `login` / `lid` | `ent_*` alanları | `login` telefon numarası JID'idir, `ent_access_token` / `ent_canonical_fbid` Meta canonical kullanıcıya aittir |
| `security_code` (registration lock PIN) | `code` (OTP) | ikisi de `/v2/register`'a gönderilir; PIN ikinci turdur |
| `token` istek param'ı | `gpia` | `token` bir build kanıtıdır; `gpia` prop 3753 ile kapılı bir Play Integrity token'ıdır |
| Account-defence cihaz onayı | hesap kurtarma (`WWWTriggerAcountRecovery`) | birincisi bir numarayı yeni telefona taşır, ikincisi Meta canonical kimlik bilgilerini yeniden oluşturur |
| `authkey` | `e_ident` | `authkey` chatd Noise statik anahtarıdır, `e_ident` Signal kimlik anahtarı |

---

## 17. Uçtan uca akış

```
[Client]                                   [v.whatsapp.net]                 [g.whatsapp.net]
   │  EULA, phone entry (cc, in)                  │                                │
   │ ── /v2/reg_onboard_abprop (ab_key, ab_hash) ─▶│                                │
   │ ── /v2/exist (ids, telephony, push_token) ───▶│ eligibility, *_wait, methods   │
   │ ◀─ status, second_factor_methods, passkey_auth_challenge                       │
   │        ├─ passkey: /v2/passkey_auth ─────────▶│ login, cred_token              │
   │        ├─ silent:  /v2/autoconf ─────────────▶│ (carrier / TS.43 path)         │
   │ ── /v2/code method=sms|voice|flash|wa_old|email_otp|send_sms ─▶│               │
   │ ◀─ length, *_wait, cli_*, next_method, send_sms_number         │ (code out of band: SMS, call, push, email)
   │        ├─ /v2/challenge, /v2/consent, device confirmation      │               │
   │ ── /v2/register (code, method, authkey, e_* bundle, ids) ─────▶│               │
   │ ◀─ status=fail reason=security_code | device_confirm_or_second_code | ...      │
   │ ── /v2/register (security_code) ─────────────▶│                                │
   │ ◀─ status=ok login, lid, edge_routing_info, security_code_set                  │
   │                                               │                                │
   │ ── Noise handshake (authkey as static) ───────────────────────────────────────▶│
   │ ── prekey upload, app-state bootstrap, RegisterName, trusted device ──────────▶│
   ▼
```

---

## 18. Notlar / sınırlar

Yalnızca statik analiz. Hiçbir trafik yakalanmadı veya araya girilmedi; istek serileştirmesi, sunucu eşikleri ve başarı davranışı gözlemlenmedi. Bu rapor, kayıt protokolünün biçimini belgeleme ve savunma amacıyla anlatır; doğrulamayı, hız sınırlarını veya banları atlatmaya yönelik hiçbir prosedür içermez ve build-proof tarif sabitlerini, anahtar materyalini, sunucu açık anahtarlarını ve kimlik bilgilerini bilerek dışarıda bırakır.

| Öğe | Durum |
|------|-------|
| Kendi 2.27.2.2 kontrollerinin kapsamı | endpoint tablosu, key-bundle string'leri, 46 reason string'i, köprü parser'ı başına yanıt anahtarları, push string'leri, Business varlığı, mex doc_id'leri; geri kalan her şey daha eski sürüm etiketini taşır |
| İstek serileştirmesi (`ENC=` yapısı, header'lar, `WaMsysRequest`) | yalnızca üçüncü taraf istemci; literal `ENC` found; yapı 2.27.2.2 için unknown |
| `token` build-proof tarifi | 2.26.36.1'de okundu; 2.27.2.2'de yeniden okunmadı; unknown |
| Mobil Noise prologue baytları (`[5,2]` ve `[5,3]`) | research archive kaynakları çelişiyor; native katman; unknown |
| `e_keytype` değeri `{5}`, `e_skey_id` genişliği | yalnızca 2.26.36.1; yeniden okunmadı |
| Endpoint başına gerekli istek alanları | unknown (yakalama gerekir); yalnızca literal varlığı bilinir |
| `*_wait`, `retry_after`, `guess_wait`, `min_poll`, `notify_after` birimleri ve sunucu eşikleri | unknown |
| `gpia`, `regtime_ka`, `token`, SIM bağlama, `rc`, `rc2`, `jest_e2e`, `suma` değerlerinin sunucu tarafında tartılması | unknown |
| `rc`, `rc2`, `jest_e2e`, `suma`, `eu`, `pid` anlamı | unknown (yalnızca literal'ler) |
| `/v2/acverify*` halef adreslemesi | unknown |
| `/v2/invite_preview` rolü | unknown |
| `/v2/exist` alanları `possible_migration`, `new_jid` | `possible_migration` 2.27.2.2'de tam string olarak bulunamadı; `new_jid` bir kayıt anahtarı değil |
| `RegAccountTransferRequestCodeMutation` | 2.26.36.1 notlarında adı geçiyor, 2.27.2.2 smali'sinde veya katalogunda bulunamadı; unknown |
| `generateAuthCodeStandalone` / `verifyAuthCodeStandalone` | adlar research archive çıkarımıdır, 2.26.49.6 veya 2.27.2.2'de log etiketi yok; unknown |
| Silent-auth mekaniği (TS.43 kimlik bilgisi, hücresel bağlama, zaman aşımları) | 2.26.36.1 haritası; string'ler yeniden bulundu, mekanizma yeniden okunmadı |
| Yöntem listesinin eksiksizliği | 2.26.41.6 sunucu güdümlü sayfa değerleri; 2.27.2.2'deki eklemeler kontrol edilmedi |
| `enc_*` push alanlarının OTP'yi sarıp sarmadığı | unknown |
| Google push handshake'i ve iOS APNS tarafı | üçüncü taraf istemci, APK içinde değil, `inferred`, denenmedi |
| mex operasyonlarının değişkenleri ve iç içe yanıt alanları | unknown (Argo tipli; kökler üçüncü taraf kaynaktan) |
| `GetAccountEmailStateQuery` değişkenleri, yanıtı ve kayıtla ilişkisi | unknown / inferred |
| "PAA" ve "UNKU" açılımları | unknown |
| Kayıt sonrası chatd stanza sırası | çalışan bir üçüncü taraf istemciden inferred, native transport okunmadı |
| Native `libwhatsapp.so` kayıt kodu (wamsys yolu) | 2.27.2.2 için okunmadı |
| Business 2.27.2.2 | yalnızca köprü, key bundle ve push string'lerinin varlığı; consumer'a karşı endpoint başına fark yok |
| Endpoint başına `X/O52` istek anahtarı literal'leri (bölüm 5'teki gruplama) | gruplama research archive'den ve adlardan; çağrı yeri başına izlenmedi |
