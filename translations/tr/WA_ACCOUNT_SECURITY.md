<!-- src-sha1: 2946b5c6110653ad155c895f737a90cae696d99c -->
# WhatsApp Hesap Güvenliği — Full RE Report
**Sürüm:** 2.26.41.6 | **Tarih:** 2026-10-22
**Kapsam:** mevcut bir hesaba telefon numarası doğrulaması (`/v2/*` kayıt HTTP), ikinci faktör yöntemleri, iki aşamalı doğrulama PIN'i ve kurtarma e-postası, hesap şifresi (`#PWD_WA` zarfı, canonical-user bağımlılığı), OPAQUE / VOPRF native kod ve gerçekte neye hizmet ettiği, passkey girişi ve yönetimi, güvenilir cihazlar, hesap kurtarma (canonical user nonce değişimi), soft logout / login-back, w:mex işlemleri (doc_id'ler, değişkenler, yanıt kökleri), özellik bayrakları, Baileys notları

---

## 1. Teknik olarak ne olduğu

Android istemcisinde "hesap güvenliği" tek bir alt sistem değildir. Telefon numarası kayıt akışı üzerine katmanlanmış beş bağımsız mekanizmadır. Tüm ifadeler decompile edilmiş APK'nin statik analizine dayanır; hatta hiçbir şey yakalanmamıştır. Katman: **found** = kodda veya asset'lerde okundu, **inferred** = koddan çıkarsandı, **unknown** = çözülmedi. Obfuscate edilmiş adlar build'e özeldir ve 2.26.41.6'da yeniden çözüldü; 2.27.2.2 yeniden kontrolü (bölüm 1.1) dokunulan her iddiayı satır içinde etiketler.

| Mekanizma | Nerede uygulanıyor | Kimlik bilgisi | Ana istemci sınıfları (2.26.41.6) |
|-----------|---------------------|------------|-------------------------------|
| Telefon doğrulama (OTP) | kayıt HTTP, `/v2/exist` → `/v2/code` → `/v2/register` | SMS / sesli arama / flash / eski cihaz / e-posta OTP / sessiz kimlik doğrulama | `K49` (`RegistrationHttpManager`), `KotlinRegistrationBridge`, `AbstractC45307Jps` |
| Kayıtta ikinci faktör | `/v2/register` reason `security_code`, ardından `VerifyTwoFactorAuth` | 6 haneli PIN, hesap şifresi, e-posta OTP | `VerifyTwoFactorAuth`, `EnumC43759JAu`, `HOZ` |
| İki aşamalı doğrulama (PIN + e-posta) | IQ `urn:xmpp:whatsapp:account` `<2fa>` | 6 haneli PIN, isteğe bağlı kurtarma e-postası | `C1DP` (`TwoFactorAuthManager`), `C1DT` (`TwoFactorXmppMethods`) |
| Hesap şifresi | w:mex (`whatsapp-android-mex`, `whatsapp-android-www`) | 8-20 karakter, harf + rakam | `PasswordRepository`, `PasswordServerApiImpl`, `CanonicalPasswordService` |
| Passkey (WebAuthn) | girişte `/v2/passkey_auth`; yönetim için IQ `passkey` veya w:mex | Credential Manager üzerinden platform passkey'i | `PasskeyServerApiImpl`, `PasskeyCreateFlow`, `PasskeyVerifier`, `K15` |
| Güvenilir cihaz | w:mex | hash'lenmiş `ANDROID_ID` ile anahtarlanmış sunucu tarafı kayıt | `TrustedDevicesServerApiImpl`, `RegTrustedDeviceGraphQLHelper` |
| Soft logout / login-back | w:mex | yok (durum bayrağı) | `LogoutManager`, `LogoutPushManager` |
| Hesap kurtarma | w:mex, Meta canonical user | istemci tarafında üretilen bir sırrın RSA/AES zarfı | `AccountRecoveryManager` |

Raporun tamamını belirleyen iki nokta:

- `libwhatsapp.so` içindeki OPAQUE durum makinesi **uçtan uca şifreli yedekleme** şifresine (`encb/*` handler'ları) bağlıdır, hesap şifresine değil (bölüm 6).
- Bu build'deki hesap şifresi, `XfbWaCreatePasswordMutation` / `XfbWaChangePasswordMutation` üzerinden bir RSA/AES zarfıyla (`#PWD_WA:11`) oluşturulup değiştirilir ve bu yalnızca uygulama Meta canonical-user kimlik bilgilerini elinde tutuyorsa mümkündür (bölüm 5).

### 1.1 2.27.2.2 yeniden kontrolü (statik, hiçbir şey test edilmedi)

Başlık 2.26.41.6'da bırakıldı: yalnızca aşağıdaki iddialar tüketici 2.27.2.2'ye karşı yeniden kontrol edildi (apktool ağacı, persisted-id asset'leri, research archive delta'ları); geri kalan her şey etiketsizdir ve yeniden doğrulanmadı. Bu raporda geçen sınıf id'leri (`K49`, `C1DP`, `HOZ`, ...) 2.26.41.6'ya aittir ve build başına döner; yukarıdaki tablodaki adlandırılmış (obfuscate edilmemiş) sınıfların hepsi 2.27.2.2'de hâlâ mevcuttur (found).

| Öğe | 2.27.2.2 sonucu | Katman |
|------|-----------------|------|
| Beş sorgu doc_id'si aşağıdaki değerlerden farklı (`HasPassword`, `GetTwofa`, `GetTrustedDevices`, `PasskeyListExistResponse`, `PasskeyExistResponse`); `GetRegistrationUpsells` / `GetDynamicRegistrationUpsells` de farklı | 2.3 / 2.4'te yerinde düzeltildi. 2.3 / 2.4 / 6.4'teki diğer tüm id'ler 2.27.2.2'de değişmedi (`whatsapp-android-{mex,www,facebook-schema}_client_persist_ids.json` ile karşılaştırıldı) | found |
| Yeni işlemler `GetAccountEmailStateQuery`, `GetAccountEmailsOptInQuery` | bölüm 2.5 | found (id'ler, şekil); amaç inferred |
| `#PWD_WA:11` build yolu hâlâ mevcut; `#PWD_WAFFLE` sürüm `12` taşıyor | bölümler 3.6, 5.3 | found |
| `libvoprf-*.so` için WhatsApp Java çağıranı yok; ACS token'ları `libohai.so` üzerinden çalışır; OPAQUE'in ikinci bir istemci yığını var (Vesta) | bölümler 6.3-6.5 düzeltildi | found; Vesta'nın canlı kullanımı unknown |
| Bayrak id'leri 26215, 25565, 20409, 16591, 21638, 10452 / 10453 / 10461, 28809 sabit üzerinden hâlâ aynı sınıfları kapılıyor; 28755 ve 30530 yeniden çözülmedi | bölüm 11 | found / yeniden doğrulanmadı |
| Hesap güvenliği protobuf mesajları | 2.26.49.6 -> 2.27.2.2 proto diff'inde kayıt yok (yalnızca ad araması) | found (ad bazında yokluk) |

---

## 2. Taşıyıcılar ve işlem kataloğu

### 2.1 Dört taşıyıcı

| Taşıyıcı | Ne için kullanılıyor | Kanıt |
|-----------|----------|----------|
| HTTPS `/v2/<name>` (kayıt yığını) | telefon doğrulama, girişte ikinci faktör, passkey assertion'ı, cihaz onayı | found: `AbstractC45307Jps` içindeki path sabitleri (bölüm 3.1) |
| IQ `xmlns="urn:xmpp:whatsapp:account"` | PIN / e-posta ayarlama, kontrol ve okuma; hesap e-posta OTP'si; kullanıcı adı vb. | found |
| IQ `xmlns="passkey"` (smax id 125, 126, 129) | eski passkey start / finish / clear | found, bayrak 10452 / 10453 / 10461 ile kapılı |
| IQ `xmlns="w:mex"` | aşağıdaki tüm GraphQL işlemleri | found |

### 2.2 w:mex zarfı ve doc_id kaynağı

Değişkenler JSON olarak gönderilir. Mutasyonların neredeyse hepsi alanlarını tek bir nesneye sarar: yardımcı `AbstractC197058a0.A17(obj, vars)` nesneyi `input` anahtarı altında saklar (found). İstisnalar: iki `Xfb*` şifre mutasyonu `encrypted_password`'ü `data` altına koyar (found); `PasskeyDeleteMutation` da `input` kullanır (`c16770ig.A00(obj, "input")` üzerinden).

doc_id'ler kodda literal değildir. İstemci işlem adını ve bir config adını (`whatsapp-android-mex`, `whatsapp-android-www`, `whatsapp-android-facebook-schema`) gönderir; sayısal id `assets/whatsapp-android-{mex,www,facebook-schema}_client_persist_ids.json` dosyasından okunur (found). Aşağıdaki her doc_id 2.26.41.6'da bu asset'lerden okundu ve işlem adı bir çağrı noktasına karşı kontrol edildi. Hiçbiri `tested` değildir. 2.27.2.2 asset'leriyle yeniden karşılaştırıldı: tablolarda "2.27.2.2" ile işaretlenen id'ler değişti, diğerlerinin hepsi aynıdır (found).

### 2.3 İşlem kataloğu (çağrı noktaları mevcut)

Belirtilmedikçe değişkenler `input` içindedir. "Kök" istemcinin okuduğu yanıt nesnesi adıdır.

| İşlem | doc_id | Config | Değişkenler | Kök ve okunan alanlar |
|-----------|--------|--------|-----------|----------------------|
| `HasPasswordQuery` | `25379221318423478` (2.27.2.2: `25386132944400003`) | mex | yok | `xwa2_has_password`: `has_password`, `upgrade_needed` |
| `DeletePasswordMutation` | `27247058691550586` | mex | yok | `xwa2_delete_password`: `success`, `twofa_auto_disabled`; 409 hatası "e-posta gerekiyor" anlamına gelir |
| `GetTwofaQuery` | `27608881388708005` (2.27.2.2: `27607098285573573`) | mex | `device_id` | `xwa2_get_twofa`: `twofa_enabled`, `twofa_methods[]{method,value,state}`, `is_device_trusted`, `latitude`, `longitude` (2.27.2.2 okumasında değişti: Argo wire-type asset'i bu işlem için `twofa_methods{method}` ve `is_device_trusted` listeler; `twofa_enabled` `GetRegMethodsInfoQuery`'ye aittir, bu yüzden bu yanıtın parçası değil sayın) |
| `SetTwofaMutation` | `28092515560345874` | mex | `twofa_enabled` (bool), `device_id` | `xwa2_set_twofa`: `success`, `twofa_already_enabled`, `is_device_trusted` |
| `WaPasswordEncryptionKeyQuery` | `27318258844468227` | www | yok | `wa_password_encryption_key`: `public_key` (PEM), `key_id` |
| `XfbWaCreatePasswordMutation` | `36595298760118580` | www | `data.encrypted_password` (`input` altında değil) | `xfb_wa_create_password` (success / error alanları çözülmedi) |
| `XfbWaChangePasswordMutation` | `27534818572826036` | www | `data.encrypted_password` | `xfb_wa_change_password` |
| `AddTrustedDeviceMutation` | `24522952587403287` | mex | `device_id`, `device_name` | `xwa2_add_trusted_device.list_of_trusted_device[]` |
| `UntrustTrustedDeviceMutation` | `26574930682133620` | mex | `device_id`, `reason` (tek çağrıda `"REREG"`) | kök çözülmedi |
| `DeleteTrustedDeviceMutation` | `33867503889559538` | mex | `device_id` | `xwa2_delete_trusted_device` (bool) |
| `GetTrustedDevicesQuery` | `27391232653862770` (2.27.2.2: `27153479274308570`) | mex | `device_id` | `xwa2_get_trusted_devices.list_of_trusted_device[]`: `device_id`, `device_name`, `latitude`, `longitude`, `last_ts` |
| `WhatsappTrustedDeviceRegistration` | `27335489319457030` | facebook-schema | `client_mutation_id`, `payment_type="TRUST_BINDING"`, `platform_trust_token`, null `actor_id` / `logging_id` / `product_id` | ödemeler trust binding'i (`RunnableC53437NtS`), login'deki güvenilir cihaz değil |
| `RegistrationPasskeyStartRegisterMutation` | `25415371271434748` | mex | yok | `xwa2_passkey_start_register.credential_create` (string) |
| `RegistrationPasskeyFinishRegisterMutation` | `24611221275218156` | mex | `credential`, `key_attestation` | `xwa2_passkey_finish_register` (bool) |
| `RegistrationPasskeyEnableMutation` | `25147880151540247` | mex | `credential` | `xwa2_passkey_enable` (bool) |
| `RegistrationPasskeyClear` | `25111972538494859` | mex | yok | `xwa2_passkey_clear` (bool) |
| `RegistrationPasskeyUpdateClientEncryptionStatusMutation` | `24866837389649930` | mex | `credential`, `status` (true) | `xwa2_passkey_update_client_encryption_status` (bool) |
| `PasskeyListExistResponseQuery` | `26930537423220681` (2.27.2.2: `29302342196118997`) | mex | yok | `xwa2_passkey_exist_v2`: `result`, `uuid`, `passkeys[]{credential,create_ts_s,used_ts_s,password_manager,aaguid,usecases,is_disabled}` |
| `PasskeyDeleteMutation` | `25225683640428243` | mex | `credential_ids` (liste) | `xwa2_passkey_delete.credential_ids` |
| `AccountLoginMutation` | `27298465499757127` | mex | `phone_number` (ham JID string) | okunmuyor |
| `AccountLogoutMutation` | `26863447609979194` | mex | `enabled_biometric` (bool), `phone_number` | okunmuyor; 5 s istemci zaman aşımı |
| `WWWTriggerAcountRecovery` | `24896267680055094` | mex | `nonce_encryption_key` (base64 PEM), `use_case`, `registration_trace_id`, `request_id` | nonce bildirimle teslim edilir (bölüm 9) |
| `WWWExchangeNonceForAccessToken` | `25727187160203620` | mex | `nonce`, `use_case`, `encrypted_password`, `request_id`, `registration_trace_id` | erişim token'ı |
| `WWWGetNonceForCompanionDevice` | `24635485196143064` | mex | `fbid`, `nonce_encryption_key`, `encrypted_password`, `request_id`, `registration_trace_id` | companion canonical user |
| `RegAccountTransferVerifyTokenMutation` | `7580940708621318` | mex | `token` | hesap transferi OTP kontrolü, 60 s zaman aşımı |
| `ValidateVerifierConfidence` | `25879669248324812` | mex | `authResponse` (base64) | autoconf güven ping'i |
| `GetRegistrationUpsells` / `GetDynamicRegistrationUpsells` / `RegistrationDynamicUpsellShown` | `24265038133175291` / `32273353145641323` / `25435755019399064` (2.26.41.6'dan beri değişti, 2.26.45.10 ile döndü ve 2.27.2.2'de değişmedi: `7568663459923361` / `28809288025418238`; `RegistrationDynamicUpsellShown` değişmedi) | mex | shown: `input="PASSKEYS"` (string) | kayıt upsell zamanlaması |

### 2.4 Bu build'de çağrı noktası olmayan asset işlemleri

`java_src` ve smali içinde ada göre arandı; referans yok (found). Değişkenleri ve yanıtları unknown.

| İşlem | doc_id |
|-----------|--------|
| `SetPasswordMutation` | `33855141324134176` |
| `CheckPasswordMutation` | `26881928138061632` |
| `PasskeyExistResponseQuery` | `25188064727509430` (2.27.2.2: `29959071793682838`) |
| `PasskeyRequestChallengeMutation` | `26311497405176139` |
| `PasskeyVerifyChallengeMutation` | `26876394218624479` |
| `RegistrationPasskeyDisableMutation` | `27775237998742831` |

2.27.2.2'de yeniden kontrol edildi: bu altı adın hiçbiri (ne de `WaAcsGetConfig` / `WaAcsIssueCredentials`, bölüm 6.4) smali ağacında geçmiyor, dolayısıyla çağrı noktası olmama durumu geçerli (found; yansıtmalı veya Argo güdümlü kullanım dışlanamaz).

2.26.41.6'da passkey girişi request / verify mutasyonlarını kullanmaz; `/v2/passkey_auth` kullanır (bölüm 7.1). Ödemeler (`PaymentsPasskey*`) ve Brezilya (`BrPasskey*`) passkey işlemleri ayrı yüzeylerdir ve kapsanmamıştır.

### 2.5 2.27.2.2'de yeni

| İşlem | doc_id | Config | Şekil (Argo wire-type asset'i) | Notlar |
|-----------|--------|--------|------------------------------|-------|
| `GetAccountEmailStateQuery` | `40577184611896434` | mex | kök `xwa2_get_reg_methods_info` -> `email` -> `has_email`; enum `XWA2EmailVerificationState` | 2.26.49.6 kataloğunda yok (found). Çağıran, hesap e-postası ayarları rozetidir ("dikkat gerekiyor" fetch'i, `AccountEmailBadgeManager`, çağrı noktası sınıfı `X/5OF`, build'e özel); "kurtarma e-postası durumu" amacı inferred; canlı yanıt unknown |
| `GetAccountEmailsOptInQuery` | `39843909978589355` | mex | kök `xwa2_get_account_emails_opt_in` -> `opted_in` | aynı Argo bloğu; string `X/Cdg` içinde mevcut (build'e özel); değişkenler ve tetikleyici izlenmedi |

PIN kurtarma e-postası (bölüm 4) ile ilişki kanıtlanmadı: bunlar w:mex okumalarıdır, PIN e-postası `<2fa>` IQ'sunu kullanır.

---

## 3. Mevcut bir hesaba telefon numarası doğrulaması

### 3.1 Kayıt yığını ve endpoint'ler

`K49` (`RegistrationHttpManager`) istekleri oluşturur ve sonuçları parse eder. İki HTTP yığını mevcuttur: Kotlin bridge (`KotlinRegistrationBridge`, `RetryingHttpClient`) ve `AbstractC45509Jtc` ile `JniBridge.jvidispatch*` üzerinden erişilen native bir `wamsys` istemcisi. Seçici `K49.A0b`, config 24762 veya bayrak **24763** ayarlıysa true döner (found); log tag'leri `/kotlin` veya `/wamsys` ile biter.

Path'ler `AbstractC45307Jps` içinde XOR 0x12 ile obfuscate edilmiştir ve şuna çözülür (found):

| Path | Kotlin fonksiyonu | Gönderilen alanlar (cihaz / e2e alanları hariç) |
|------|-----------------|------------------------------------------|
| `/v2/exist` | `performSameDeviceCheck` / `checkIfExists` | `lg`, `cc`, `in`, `foa_backup_token`, `client_capabilities`, `advertising_id`, `context`, `id`, `backup_token` |
| `/v2/challenge` | `challengeRequest` | giriş challenge'ı; yanıt `login`, `challenge`, `retry_after` |
| `/v2/code` | `generateAuthCode` | `token`, `method`, `context`, `advertising_id`, `clicked_education_link`, `manage_call_permission`, `call_log_permission`, `client_start_message` |
| `/v2/register` | `registerPhoneNumber` | `code`, `auth_response` (bytes), `method`, `context`, `advertising_id`, ayrıca `security_code`, `reset`, `wipe_token`, `cred_token` gibi map girdileri |
| `/v2/security` | `verifySecurityCode` | `code`, `reset`, `wipe_token` (eski path, bayrak 26215 kapalı) |
| `/v2/passkey_auth` | `passkeyAuth` | `lg`, `context`, `credential` (assertion sonucu) |
| `/v2/device_logout_send`, `/v2/device_logout_fetch` | `sendAccountDefenceDeviceConfirmation`, `fetchAccountDefenceDeviceConfirmation` | `token` |
| `/v2/wfs` | `wfsAuth` | Meta SSO ("WFS") kimlik doğrulama, yanıt `login`, `wa_ac_machine_id`, `lid` |
| `/v2/consent`, `/v2/client_log`, `/v2/pre_pn_client_log`, `/v2/autoconf`, `/v2/autoconf_verifier`, `/v2/invite_preview`, `/v2/reg_onboard_abprop` | onay, funnel logları, sessiz doğrulama, AB özellikleri | güvenliğe özel değil |

### 3.2 Adımlar

| # | Adım | Kanıt |
|---|------|------|
| 1 | `/v2/exist` hesap durumunu döner: hangi OTP yöntemleri uygun, bekleme süreleri, `second_factor_methods`, `is_device_trusted`, `passkey_auth_challenge`, `password_eligible`, wipe durumu | found (3.3) |
| 2 | `passkey_auth_challenge` mevcut ve süresi geçmemişse passkey girişi sunulur (bölüm 7.1) | found |
| 3 | Kullanıcı bir yöntem seçer; `method` ile `/v2/code` | found |
| 4 | Kullanıcı OTP'yi yazar; `code` ve `method` ile `/v2/register` | found |
| 5 | `status=ok` kaydı sonlandırır (sonuçtan `login`, `lid`, `ent_access_token`, `ent_canonical_fbid` okunur). `status=fail` ve bir sebep (3.5) | found |
| 6 | Sebep `security_code` ise hesapta ikinci faktör vardır: `VerifyTwoFactorAuth` PIN, şifre veya e-posta OTP'si toplar ve `/v2/register`'ı tekrar çağırır (3.6) | sebep adı found; navigasyon inferred |
| 7 | Başarıdan sonra: `RegisterName`, güvenilir cihaz kaydı (bölüm 8), passkey upsell (bölüm 7.2) | found |

"Mevcut hesap" ayrı bir API değildir: sunucu, aynı durum / sebep sözlüğüyle zaten hesabı olan bir numara için `/v2/exist` ve `/v2/register`'ı yanıtlar. `possible_migration`, `need_chat_restore_pn_verify`, `acc_tr_eligible` (hesap transferi) ve `wa_old_eligible` (eski telefon üzerinden doğrulama) gibi alanlar, sunucunun mevcut hesap akışlarını aynı iki çağrı üzerinden yönlendirdiğini gösterir (alanlar found, anlamları adlardan inferred).

### 3.3 İstemcinin okuduğu `/v2/exist` yanıt alanları

| Alan | Tip | Kullanım |
|-------|------|-----|
| `status` (`ok`/`fail`), `reason` | string | sonuç |
| `login`, `lid` | string | istemciye döndürülen hesap tanımlayıcıları (tüketici izlenmedi) |
| `is_device_trusted` | bool | `pref_is_device_trusted` olarak saklanır; güvenilir cihaz onay kutusunu gizler |
| `second_factor_methods` | string dizisi | `pref_second_factor_methods` olarak saklanır; değerler `EnumC43759JAu` wire string'leridir |
| `passkey_auth_challenge`, `passkey_credential` | string | challenge bir zaman damgasıyla `reg_passkey_auth_challenge` olarak saklanır; credential id ipucu |
| `password_eligible` | int | şifre upsell uygunluğu |
| `sms_wait`, `voice_wait`, `wa_old_wait`, `email_otp_wait`, `send_sms_wait`, `silent_auth_wait`, `retry_after` | string | kanal başına bekleme süreleri |
| `sms_length`, `voice_length`, `wa_old_length`, `email_otp_length` | int | beklenen kod uzunluğu |
| `email_otp_eligible`, `wa_old_eligible`, `silent_auth_eligible`, `carrier_silent_auth_eligible`, `send_sms_eligible`, `acc_tr_eligible` | int | yöntem uygunluğu |
| `email`, `wa_old_device_name` | string | maskelenmiş e-posta / eski cihaz etiketi (maskeleme doğrulanmadı) |
| `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait`, `wipe_expiry_time`, `server_time` | mixed | PIN unuttum akışı (3.7) |
| `fallback_methods`, `recommended_method`, `num_visible_dbs_methods` | dizi / int | UI sıralaması |
| `ent_access_token`, `ent_canonical_fbid` (`/v2/register` içinde) | string | Meta canonical-user kimlik bilgileri |
| `violation_type`, `violated_policy`, `appeal_token`, `in_app_ban_appeal`, `version_upgrade`, `custom_block_screen` | mixed | ban / yükseltme ekranları (bkz. ban raporu) |

### 3.4 OTP yöntemleri

Sunucu güdümlü kod isteği sheet'i (`RequestServerDrivenOtpCodeBottomSheetFragment`, `C46760Kbq`) şu `method` string'lerini sunar (found): `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `password`, `passkey`, `send_sms`. `silent_auth` ve `account transfer` kendi uygunluk alanlarına sahiptir.

### 3.5 `/v2/register` hata sebepleri (`KotlinRegistrationBridge` içindeki parser)

| `reason` | Anlam (found: ad; anlam inferred) |
|----------|-----------------------------------------|
| `incorrect` | yanlış kod veya yanlış PIN |
| `security_code` | ikinci faktör gerekli |
| `second_code`, `device_confirm_or_second_code` | ikinci faktör veya cihaz onayı gerekli |
| `too_many_guesses`, `guessed_too_fast` | tahmin limiti; `guess_wait` döner |
| `stale`, `mismatch`, `missing`, `format_wrong` | kod süresi geçmiş / eşleşmiyor / yok / hatalı biçimli |
| `sms_required` | SMS ile doğrulanmalı |
| `blocked`, `not_allowed`, `limited_release` | banlı, izin verilmiyor, yayılım kapısı |
| `temporarily_unavailable` | geçici |
| `challenge` | challenge turu gerekli (`/v2/challenge`) |
| `reset_too_soon` | PIN unuttum sıfırlaması çok erken istendi |
| `consent`, `consent_parent_linking_already_registered` | onay ekranları |

### 3.6 İkinci faktör yöntemleri

`EnumC43759JAu` (found): `twofac_pin`, `password`, `email_otp`, `oauth_email`, `sms`, `voice`, `flash`, `wipe_full`, `wipe_offline`. Bayrak **28755** ile ekran `second_factor_methods` tarafından yönlendirilir ("dinamik 2FA", context string `twofac_dynamic`), ve "başka bir yolla doğrula" `Dynamic2faMethodSelectionBottomSheet`'i açar.

`K49.A0o` (`verifySecurityCode`):

| Koşul | Wire |
|-----------|------|
| bayrak 26215 kapalı | eski: `code` ile `/v2/security` (ve sıfırlama sırasında `reset`, `wipe_token`) |
| bayrak 26215 açık, yöntem `password` değil | `security_code` = istek map'inde açık metin sır olan `/v2/register`, `method` |
| bayrak 26215 açık, yöntem `password` | şifre önce `HOZ.A08` tarafından `#PWD_WA:11:<epoch>:<blob>` olarak şifrelenir (bölüm 5.3; 2.27.2.2: aynı build yolu, sınıflar `X/H33` / `X/HE6` / `X/Ogr` olarak yeniden adlandırıldı, kapı 26215 = `0x6667` kayıt repository'si `X/O52` içinde test edilir); blob `/v2/register`'ın `code` konumunda gönderilir; şifreleme başarısız olursa QPL `PASSWORD_ENCRYPT_FAILED` bildirir |

Zarf için anahtar, `CanonicalPasswordService.A04(..., true)` üzerinden `WaPasswordEncryptionKeyQuery`'den gelir (`C47204KjV`'den çağrılır, found). Blob'un wire'da hangi istek alanını tam olarak taşıdığı, yakalanmış bir istekten değil constructor argüman sırasından okundu (inferred).

### 3.7 PIN unuttum, wipe ve e-posta sıfırlama

`/v2/exist` veya `/v2/register`, `reset_method`, `wipe_type` (`offline` veya `full`), `wipe_wait` (saniye), `wipe_token`, `wipe_expiry_time`, `server_time` döndürebilir (found). `VerifyTwoFactorAuth.A03` bunları dört duruma eşler (found): 0 izin verilmiyor, 1 bekleme süresinde ("0_7 gün, offline_info"), 2 `offline` ("7_30"), 3 `full` ("30'dan fazla"). Sıfırlama çağrısı `reset=<mode>` ve `wipe_token` gönderir; `wipe_full` ve `wipe_offline` ikinci faktör yöntemleridir (3.6). Sunucunun `offline` ile `full` wipe'ta ne sildiği unknown.

---

## 4. İki aşamalı doğrulama (PIN) ve kurtarma e-postası

### 4.1 İstemci durumu

`C1DP` (`TwoFactorAuthManager`) PIN'i yerelde tutar (found): pref `two_factor_auth_code`, isteğe bağlı olarak şifreli (`two_factor_auth_using_encryption`, bir keystore yardımcısı üzerinden `C1DP.A01` tarafından şifresi çözülür). Periyodik bir "PIN'inizi doğrulayın" istemi için kullanılır: hatırlatma aralıkları 6 sa, 12 sa, 1 gün, 1 gün, 3 gün, 7 gün (`C1DP.A0I`, pref'ler `two_factor_auth_nag_time`, `two_factor_auth_nag_interval`). Diğer pref'ler: `two_factor_auth_email_set`, `two_factor_auth_dynamic_validated`, `two_factor_auth_last_code_correctness`, `pref_2fa_{sms,voice,flash,email_otp}_wait_time`.

### 4.2 IQ stanza'ları (`xmlns="urn:xmpp:whatsapp:account"`, 32 s zaman aşımı)

| Eylem | Stanza | Okunan yanıt | Sınıf |
|--------|--------|---------------|-------|
| Durumu al (smax 114) | `type=get` `<2fa/>` | `<2fa>`: `code` alt elemanının varlığı PIN'in ayarlı olduğu anlamına gelir; `email` alt elemanı `two_factor_auth_email_set`'i ayarlar | `C1DT.A00`, `C28896Cgx` |
| PIN / e-posta ayarla | `type=set` `<2fa><code>PIN</code><email>addr</email></2fa>` (her alt eleman isteğe bağlı) | başarı pref'leri yazar; hata kodu + metni listener'lara gider | `C1DP.A07`, `C28899Ch0` |
| PIN kontrol et | `type=get` `<2fa><code>PIN</code></2fa>` | `code` içeren `<2fa>` doğru anlamına gelir | `VerifyTwoFactorAuthCodeDialogFragment` yolu, `HandlerC25225AtN` |

PIN 6 hanelidir (`SetCodeFragment`, uzunluk kontrolü `== 6`). Ayarlama type 1, onaylama type 2'dir. `Fetch2FAEmailStatusJob` e-postanın doğrulanıp doğrulanmadığını görmek için durumu yeniden okur (32 s). Sunucunun `code` / `email` dışında daha fazla alt eleman döndürüp döndürmediği unknown.

### 4.3 Hesap e-posta OTP'si (`<2fa><email>`'den ayrı)

`C31107Dfz` oluşturur, `KRB` parse eder (log prefix'i `EmailVerificationXmppMethods`):

| Adım | Stanza | Yanıt |
|------|--------|---------|
| OTP iste | `type=set` `<verify_email><lg/><lc/></verify_email>` (dil / bölge, 2-3 karakter) | `verify_email.wait_time` |
| OTP doğrula | `type=get` `<verify_email><code>NNNNNN</code></verify_email>` (6 karakter) | `verify_email.code_match` (`true`/`false`), `wait_time` |

E-posta adresinin kendisi bu stanza'larda yoktur (daha önce ayarlanmıştır, yolu izlenmedi). `VerifyEmailActivity` ve `email_otp` ikinci faktörü tarafından kullanılır.

### 4.4 PIN vs şifre vs GetTwofa

`GetTwofaQuery`, `twofa_methods[]{method,value,state}` döndürür. `PasswordUpsellEligibility`, bu listede `password` ve `pin` string'lerini kontrol eder (found). `SetTwofaMutation` yalnızca bir şifre oluşturulduktan sonra, en iyi çaba ile, hash'lenmiş cihaz id'siyle çağrılır (bölüm 5.2); `twofa_auto_enabled` / `twofa_auto_disabled` sonuç bayraklarıdır. PIN'in kendisi hiçbir zaman w:mex üzerinden gönderilmez.

---

## 5. Hesap şifresi

### 5.1 Varlıklar

| Varlık | Rol |
|--------|------|
| `PasswordRepository` | orkestrasyon: `setPassword`, `getTwofa`, cihaz id'si (`computeDeviceId`) |
| `PasswordServerApiImpl` | `HasPasswordQuery`, `DeletePasswordMutation`, `GetTwofaQuery`, `SetTwofaMutation` |
| `CanonicalPasswordService` | anahtar alma, `A03` oluştur, `A02` değiştir (`Xfb*` mutasyonları, schema `whatsapp-android-www`) |
| `HOZ` | zarf şifrelemesi (`A08` → `#PWD_WA:11`) |
| `PasswordCredentialManager` | kimlik bilgisini Android Credential Manager'a kaydeder (`saveCredential`, E.164 numarası yoksa atlanır) |
| UI | `CreatePasswordActivity`, `ReplacePinWithPasswordActivity`, `PasswordUpgradeFragment`, `SettingsPassword`, `TrustThisDeviceActivity` |

### 5.2 Oluşturma / değiştirme / silme

`PasswordRepository.setPassword` önce canonical kimlik bilgilerine ihtiyaç duyar; bunlar yoksa "No canonical credentials available to set password" hatasıyla başarısız olur (found). Yani şifre sadece WhatsApp numarasına değil, Meta canonical user'a bağlanır.

```
setPassword(pw, isChange, enableTwofa)
  isChange  -> CanonicalPasswordService.A02  XfbWaChangePasswordMutation
  !isChange -> CanonicalPasswordService.A03  XfbWaCreatePasswordMutation
               then, if enableTwofa: GetTwofa/SetTwofa best effort (device_id = base64(SHA-256(ANDROID_ID)))
each: A04 = key fetch (WaPasswordEncryptionKeyQuery) + HOZ.A08 -> data.encrypted_password
```

`device_id`, `K2M.A01(android_id)` = `Settings.Secure.ANDROID_ID`'nin SHA-256'sının Base64'üdür (flag 2, wrap yok) (found). Silme hiçbir değişken göndermez; HTTP benzeri 409 kodu "blocked, needs email" sonucuna eşlenir (found). `CreatePasswordActivity`'deki yerel kurallar: uzunluk 8 ile 20 arası, en az bir harf ve bir rakam, onay eşleşmeli (found).

### 5.3 `#PWD_WA:11` zarfı (`HOZ.A02` / `A08`)

```
epoch   = current time in seconds
aesKey  = random 32 B (AES-256)         iv = random 12 B
ct||tag = AES-GCM(aesKey, iv, utf8(secret))    // no AAD on this path
wrapped = RSA/ECB/PKCS1Padding(serverPublicKey, aesKey)
blob    = 0x01 | key_id(1 B) | iv(12) | len(wrapped) as uint16 LE | wrapped | tag(16) | ct
out     = "#PWD_WA:11:" + epoch + ":" + base64(blob, URL_SAFE | NO_WRAP | NO_PADDING)
```

`key_id` 1 ile 255 arasında olmalıdır (`CanonicalPasswordService.A01`). RSA anahtarı PEM'den X.509 SPKI olarak parse edilir; PKCS1 yolu modül boyutunu kontrol etmez (≥ 4096 bit testi sadece `HOZ.A06`'da vardır, farklı bir OAEP varyantı). Aynı zarf üç yerde kullanılır (found): kayıtta ikinci faktör (3.6), canonical oluşturma / değiştirme (5.2) ve kurtarma (`exchangeNonce`, bölüm 9, JSON `{version:1,timestamp,password}` içine sarılmış).

`HOZ` içindeki diğer varyantlar (`#PWD_WA:11` değil): `A03` ve `A06`, sıfır IV ve AAD ile RSA-OAEP-SHA-256 kullanır (Waffle SSO yolu `C40069Hd8` / `C40090HdT` içinde `#PWD_WAFFLE` yazar). (2.27.2.2: Waffle string'i sürüm `12` ile `#PWD_WAFFLE` biçimindedir (`#PWD_WAFFLE:12:<ts>:...`, `X/A4l` ve `X/ZcH` içinde) ve `RSA/ECB/OAEPWithSHA-256AndMGF1Padding` `X/H33` içindedir; string olarak found, semantik decompile edilmedi, "WAFFLE'a bağlı şifre blob'u" inferred.)

---

## 6. OPAQUE, VOPRF ve native kripto

### 6.1 Mevcut olan

| Öğe | Nerede | Katman |
|------|-------|------|
| `WESOpaqueClientRegistrationStartResult` (.rodata `0xaebae`), `...LoginStartResult` (`0xaebd5`), `...RegistrationFinishResult` (`0xaeda9`), `...LoginFinishResult` (`0xaedd1`), `...RegistrationState` (`0x115042`), `...LoginState` (`0x115072`) | `libwhatsapp.so` string'leri | found |
| `OPAQUE_PBKDF2_SALT` (`0x17e129`), `VOPRF06-HashToGroup-` (`0x19465a`), `VOPRF06-Finalize-` (`0x19466f`) | `libwhatsapp.so` string'leri | found |
| `org/whispersystems/curve25519/NativeVOPRFExtension` | aynı kütüphane; Java sınıfında `nativeBlind`, `nativeUnBlind`, `nativePcdBlind` var | found |
| `libvoprf-ed25519.so`, `libvoprf-ristretto.so` | ayrı kütüphaneler, sadece `JNI_OnLoad` export eder; Java wrapper'ları `com.facebook.privacy.acs.VoprfEd25519` / `VoprfRistretto` | found |
| (2.27.2.2) yukarıdakilerin hepsi yeniden doğrulandı: 2.27.2.2 `libwhatsapp.so` üzerinde `strings` (baytlar 2.26.41.6'dan farklı) altı `WESOpaque*` tipini, her iki `VOPRF06-*` etiketini ve `OPAQUE_PBKDF2_SALT`'ı listeler; `librust.so` da opaque string'leri taşır; `libvoprf-*.so`, build-id notu (17280 / 16632 B) dışında 2.26.49.6 ile bayt bayt aynıdır ve `VOPRF06` / `WESOpaque` string'i içermez. İkinci bir OPAQUE istemci yığını vardır: `com/facebook/vesta/VestaClient` -> `libvesta_client_jni.so` -> `librust.so` içindeki vendor'lanmış `opaque-ke` | found; canlı şifre girişine hangi yığının hizmet ettiği unknown |

### 6.2 String'lere referans veren fonksiyonlar (arm64, vaddr)

Aşağıdaki adresler ve fonksiyon adları 2.26.41.6 `libwhatsapp.so` içindir; bu kütüphane 2.27.2.2'de değişti ve fonksiyonlar yeniden bulunmadı (yeniden doğrulanmadı). 2.26.49.6 decompile çapraz kontrolü OPAQUE istemcisini kendi VOPRF-06 hash-to-group / finalize'ı ve literal `OPAQUE_PBKDF2_SALT` kullanan bir PBKDF2-HMAC-SHA512 KSF ile `libwhatsapp.so` içine yerleştirir (found); KE1/KE2/KE3 düzeni, cipher suite id'si ve AKE varyantı unknown kalır (2.27.2.2 için yeniden decompile edilmedi).

| Fonksiyon | Boyut | İçerik | Katman |
|----------|------|--------|------|
| `fcn.0075a1c0` | 644 B | `VOPRF06-HashToGroup-`'a referans verir; mbedTLS SHA-512 init / update ×6 / finish, ardından ikinci bir SHA-512 geçişi | found |
| `fcn.0075b550` | 712 B | `VOPRF06-Finalize-` ve `OPAQUE_PBKDF2_SALT`'a referans verir; finalize transcript'i üzerinden SHA-512, ardından `mbedtls_pkcs5_pbkdf2_hmac` | found |
| `fcn.0075a618`, `fcn.0075ad40` | - | ikisi de `fcn.0075b550`'yi çağırır, ardından `mbedtls_hkdf_extract` + üç `mbedtls_hkdf_expand` (md type `0xb`) | found |
| `fcn.0075a0d4` | - | `fcn.0075a1c0`'ı çağırır | found |

`fcn.0075b550` içindeki PBKDF2 çağrısı (disassembly): şifre uzunluğu `0x40` (64 B, OPRF çıktısı), salt uzunluğu `0x12` = 18 = `OPAQUE_PBKDF2_SALT` etiketinin uzunluğu ve buffer bu etiketten ilklendirilir, türetilen uzunluk `0x40`, iterasyon sayısı çağıran tarafından geçirilir (bu fonksiyonda sabit değil), md type `0xb`. Md type `0xb`, mbedTLS 3.6 numaralandırmasında SHA-512'ye eşittir (enum değerinden ve 64-byte uzunluklardan inferred). Yani OPRF çıktısı, salt olarak ASCII etiketle PBKDF2-HMAC-SHA-512'yi besler (çağrı şekli için found, hash için inferred).

Fonksiyonların rolleri (blind, finalize, registration-finish, login-finish) çağrı şeklinden inferred. Grup / cipher suite (eğri, `VOPRF06-` önekine eklenen id), KE1 / KE2 / KE3 byte düzenleri, zarf içeriği ve AKE varyantı **unknown**'dur; native kod sadece atıfta bulunulan fonksiyonların disassembly'si olarak okundu, decompile edilmedi.

### 6.3 Kim çağırıyor: hesap şifresi değil, şifreli yedekleme

Durum makinesinin Java girişi şifreli yedekleme protokolüdür (log prefix'i `encb/`):

| Sınıf | Rol (found) |
|-------|--------------|
| `EncBackupViewModel` | kullanıcının yedekleme şifresi string'iyle `C61447Rhg`'yi (giriş handler'ı) oluşturur |
| `AbstractC62498S8e` | IQ'ları gönderir: `sendInitRegIq`, `sendBeginRegIq`, `sendFinishRegIq`, `sendInitLoginIq`, `finishLoginOnSuccess`, `sendDeleteAccountIq` (`EncryptedBackupProtocolHelper`) |
| `C62510S8q` (smali `X/S8q`) | yanıt handler'ı; `jvidispatchOOO(0xb, password, ...)` giriş durumunu (`Rtz`) döndürür, `jvidispatchOO(0x20, state)` sıradaki mesajı döndürür |
| `C62511S8r` | begin-login yanıtı: `l2`'yi `l2_sig` ve `ed_pub` ile doğrular (Ed25519), `count`, `backoff`, `max_attempts`'i okur, ardından `jvidispatchOIOOO(1, 100000L, state, ...)` |
| `RunnableC29321Co8` | finish-login: `jvidispatchOIOO(1, 100000L, state, ...)`, model alanlarını okur, AES-GCM ile yedekleme anahtarının şifresini çözer, `C25803BBm` proto'sunu (`backupKeyData_`, `r3_`, `opaqueChallenge_`, `transcript_`) inşa eder |

`100000`, hem register hem login'de native finish çağrılarına geçirilir (found). Muhtemel PBKDF2 iterasyon sayısıdır (inferred: native fonksiyon bunu parametre olarak alır). Bu `jvidispatch` indekslerinin `WESOpaque*` koduna düştüğü, argümanlardan (giren şifre string'i, çağrılar arası durum nesneleri, `l2` / `r3` alanları) ve başka bir tüketicinin yokluğundan inferred; hiçbir Java sembolü OPAQUE adını taşımıyor. Hesap şifresi kodu (bölüm 5) bunlara hiç dokunmaz.

### 6.4 Diğer VOPRF: Meta ACS token'ları

`NativeVOPRFExtension` ve `libvoprf-ed25519.so`'nun Java tüketicileri `C1N9` (`ACSTokenProviderImpl`, log prefix'i `ACSToken/`) ve `KYL`'dir (2.26.49.6 / 2.27.2.2'de değişti: `libvoprf-ed25519.so` / `libvoprf-ristretto.so` için WhatsApp çağıranı yok; bunları yükleyen tek sınıflar kendi `com.facebook.privacy.acs.Voprf*` wrapper'larıdır ve hiçbir şey bunlara referans vermez. `ACSToken/` kodu artık `X/Z7B`, `X/ZlY`, `X/ZmM` içinde durur ve `libohai`'yi yükleyen `com.whatsapp.infra.acs.VoprfEd25519`'u kullanır; ACS blind / unblind işini libsignal `NativeVOPRFExtension` (`libcurve25519.so`, `VOPRF06` string'i yok) yapar. voprf kütüphanelerinin yansıtmalı kullanımı dışlanmadı; found): blinding faktörü, imzalı blinded token, DLEQ ispatı, unblind, paylaşılan sır (found string'ler `blinding_factor_string`, `shared_secret_string`, `ACSToken/processSignedBlindedToken`). Asset'lerdeki karşılık gelen işlemler `WaAcsGetConfig` (`27388182297440754`) ve `WaAcsIssueCredentials` (`26645395115100537`)'dir; her iki ad da kodda görünmez, dolayısıyla token isteğinin taşıyıcısı izlenmedi. Bu anonim bir credential token'dır, şifre girişi değildir.

#### 6.4a `libvoprf-ed25519.so` native cebiri: Ed25519 üzerinde additive-blinding VOPRF (native decompile: 2.26.36.1, found)

(2.27.2.2: kütüphane, 20 baytlık build-id notu dışında 2.26.49.6 build'iyle bayt bayt aynıdır, dolayısıyla aşağıdakilerin hepsi bayt özdeşliğiyle devam eder; found. `FUN_` adresleri 2.26.36.1 Ghidra çalışmasındandır; 2.26.49.6 dökümü JNI giriş noktalarını `FUN_00102004` (blind), `FUN_00102184` (unblind), `FUN_00102388` (computeSharedSecret), `FUN_001024e8` (unblindBatched), `FUN_00102714` (verify) olarak adlandırır.)

Yukarıdaki §6.4, bu kütüphaneyi yalnızca JNI export string'leri ve Java wrapper'ıyla adlandırır. ARM64 `.so`'nun Ghidra decompilation'ı (JNI bridge `libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so` üzerinden bağlanır, `initVoprfBuffer`, `blind`/`cleanUpBlind`, `unblind`/`cleanUpUnblind`, `unblindBatched`, `computeSharedSecret`/`cleanUpComputeSharedSecret`, `verifyEd25519` export eder) gerçekte çalıştırdığı grubu ve aritmetiği verir:

| İlke | Fonksiyon(lar) | Katman |
|-----------|-------------|------|
| Grup: Ed25519, noclamp varyantı | `crypto_scalarmult_ed25519_noclamp`, `crypto_scalarmult_ed25519_base_noclamp`, `crypto_core_ed25519_{add,sub,is_valid_point,scalar_random,scalar_reduce,from_uniform}` | found |
| Hash | `crypto_hash_sha512` | found |
| Hash-to-curve | Elligator2, 64-byte SHA-512 digest üzerinde `crypto_core_ed25519_from_uniform` ile | found |

`blind(msg)` — `FUN_00106dc8` (found, decompile edildi):
1. `r = crypto_core_ed25519_scalar_random()` — 32-byte blinding skaleri (çıkış argümanı).
2. `B = crypto_scalarmult_ed25519_base_noclamp(r)` = `r·G`.
3. `h = crypto_hash_sha512(msg)` (64 B).
4. `H = crypto_core_ed25519_from_uniform(h)` — `h`'nin Elligator2 ile bir Ed25519 noktasına eşlenmesi.
5. `blinded = crypto_core_ed25519_add(H, B)` → **`blinded = HashToPoint(SHA512(msg)) + r·G`**.

Bu, RFC 9497 tarzı VOPRF cipher suite'lerinin kullandığı çarpımsal `r·HashToPoint(msg)` değil, **toplamsal** (additive) blinding'dir (`H + r·G`). 32-byte uzunluk kontrolleri skaleri/noktayı korur; `"Blinded message doesn't represent a point on Ed25519 curve"` ve `"Failed to add hashedMessagePoint to blindingFactor"` hata string'leri add-point adımını doğrular.

`computeSharedSecret(...)` — `FUN_0010689c` (found, kısmi): sunucunun değerlendirilmiş yanıtını ve saklanan blinding skaleri/anahtar materyalini alır, 0x40 (64-byte) çıktı buffer'ı ayırır, `r·G` blinding terimini kaldırdıktan sonra paylaşılan sırrı SHA-512 ile türetir. 64-byte SHA-512 tabanlı paylaşılan sır found; finalize adımındaki tam unblind cebiri ve herhangi bir KDF/domain-separation etiketi decompile'dan tam olarak transkript edilemedi (unknown). (2.26.49.6 yeniden türetmesiyle düzeltildi, 2.27.2.2'de değişmedi: `computeSharedSecret` = `SHA-512(message || unblindedSignature)`, malloc'lanmış değil çağıranın verdiği 64 baytlık buffer'a yazılır; unblind `Z - bf*Y`'dir; tekil ispat DLEQ challenge'ı etiketsiz `SHA-512(G||Y||M||Z||t2||t3)`'tür; toplu DLEQ bağlamı `"OPRFV1-" 0x01 "-ed25519-SHA512"`'dir; `verify` = `crypto_sign_verify_detached`; found.)

Bu, §6.4'ün ACS açıklamasını derinleştirir yalnızca, OPAQUE hesap şifresi sorusunu değil: kardeş `libvoprf-ristretto.so` 2.26.36.1'de decompile edilmedi, dolayısıyla aynı toplamsal Ed25519 yapısını mı yoksa farklı (örn. standart çarpımsal) bir suite mi çalıştırdığı unknown idi (2.26.49.6'da değişti, 2.27.2.2'de bayt bayt aynı: `blind = ristretto255_from_hash(SHA-512(msg)) + r*B`, o da toplamsaldır, ctx `"OPRFV1-" 0x01 "-ristretto255-SHA512"`; found); §6.1-§6.3'teki OPAQUE durum makinesinin gerçekte hangi VOPRF kütüphanesini çağırdığı — bu Ed25519 ACS yolu mu yoksa §6.2'deki `VOPRF06-*` string etiketlerinin işaret ettiği libsignal VOPRF06 yolu mu — §6.5 ve §16'nın da belirttiği gibi çözülmemiş durumdadır. Burada hiçbir şey trafik yakalamadan veya Frida'dan gelmiyor; sadece gönderilen `.so`'nun statik decompilation'ı.

### 6.5 "Şifre girişi" için bunun anlamı

| İddia | 2.26.41.6'da durum (2.27.2.2 yeniden kontrolü satır içinde belirtilir) |
|-------|---------------------|
| Hesap şifresi girişi OPAQUE kullanır | kod tarafından desteklenmiyor: şifre bir RSA/AES zarfı (`#PWD_WA:11`) olarak gönderiliyor, okunan yollarda hiçbir OPAQUE mesajı inşa edilmiyor; `SetPasswordMutation` ve `CheckPasswordMutation`'ın çağrı noktası yok |
| Native bir OPAQUE istemcisi mevcut | found (2.27.2.2'de hâlâ mevcut; ayrıca Vesta / `opaque-ke` yığını, bölüm 6.1) |
| Şifreli yedekleme şifresine hizmet ediyor | found (Java çağıranı), native sembollere bağlanması inferred. 2.27.2.2: `encb/` handler'ları (`EncBackupViewModel`, `sendBeginRegIq`) ve `jvidispatchOOO` çağıranları hâlâ mevcut (sınıf id'leri döndü: örn. `X/Hrs`, `X/IZ2`, `X/Zez`); argüman şekline göre bağlama değişmedi |
| Sunucu hesap şifresi için şifre yerine bir verifier saklıyor | unknown |

OPAQUE kanıtı gibi görünen ama ilgisiz Java string'leri (found): `opaqueChallenge_` (yukarıdaki backup bootstrap proto'su), `opaquePayload_` (`C61318RfY`, tethered migration frame'i), `OpaqueConfig` / `prefersOpaqueConfig` (`EnumC167127Ba`'da bitmap config'i), `OpaqueKey(` (`C44715Jfl`, bir string wrapper'ı), `KE1` (`X.KE1` bir Android Compose sınıfıdır), `opaque_client_data` (history-sync kolonu).

---

## 7. Passkey'ler (WebAuthn)

### 7.1 Kayıt sırasında giriş

| Adım | Kanıt |
|------|------|
| `/v2/exist`, `passkey_auth_challenge`'ı döndürür; `K15.A03`, bu `SignalCredentialStateController.MAX_RETRY_TIME`'dan daha yeniyse kabul eder | found |
| `PasskeyVerifier.onPasskeyChallengeReceived`, `androidx.credentials` üzerinden discoverable-credential assertion'ı çalıştırır (`PasskeyLowLevelAndroidApiImpl.loginWithPasskey`); aşama pref `passkey_login_stage`'de tutulur | found |
| `K49.A0l`, sonucu `credential` olarak `/v2/passkey_auth`'a postlar | found |
| Yanıt: `status` (`ok`/`fail`), `reason` (`temporarily_unavailable`, `disabled`), `credential_create` (string), `login`, `cred_token` | found |
| `cred_token`, telefon numarası başına `passkey_disabled_cred_token_map`'te saklanır ve bayrak **25565** açıkken sonraki isteklerde `cred_token` olarak geri gönderilir | found; amacı (bir passkey'in devre dışı bırakıldığını kanıtlamak) inferred |

İstemci tarafı sonuçlar `passkey_client_login_{cancelled,nopasskey,ineligible,error,success}` olarak loglanır. `prepareGetCredential` sadece Android 14+ (SDK 34) ve bayrak **21638**'de kullanılır (found).

### 7.2 Oluşturma ve yönetim

2FA adımından sonra upsell: `VerifyTwoFactorAuth.onCheckPasskeyUpsellAfter2FA`, `PasskeyCreateEducationScreen` veya bir bottom sheet kullanır; bayrak **20409**, kontrol akışı ile quick-promotion (QP) yolu arasında geçiş yapar, bayrak **16591** upsell öncesi bir uygunluk kontrolü ekler (found).

| İşlem | MEX kapısı | IQ fallback (`xmlns="passkey"`) |
|-----------|----------|---------------------------------|
| start register | bayrak **10453** | smax 125, `type=get` |
| finish register | bayrak **10452** | smax 126, `type=set` |
| clear | bayrak **10461** | smax 129, `type=set` |
| list / exists, delete, enable, update encryption status | her zaman MEX | yok |

start-register'dan gelen `credential_create`, `passkey_create_challenge`'da cache'lenir. Finish register `credential` ve `key_attestation`'ı gönderir; attestation payload'ı sadece bayrak **28809** açıksa inşa edilir (key attestation'ın base64'ü, `getKeyAttestationPayload`). Bayrak **8877**, start / finish'i bir retry / timeout yardımcısına sarar (`C29707Cw7`, rolü inferred). `PasskeyRandomizedDailyCronJob` ve `PasskeyExistsCache`, exists listesini yeniler; exists yanıtı `uuid`'yi `reg_passkey_exists_uuid`'de saklar.

### 7.3 PRF ve istemci tarafı şifreleme

`PasskeyPrfSecrets`, statik PRF girdisi `WhatsAppPasskeyStaticPrfInputV1`'i kullanır ve PRF'den türetilmiş bir kök anahtarı `prf_derived_root_key.key`'de saklar (encapsulation key etiketi `prf_derived_root_key_file_encapsulation_key`). `RegistrationPasskeyUpdateClientEncryptionStatusMutation`, sunucuya passkey'in istemci tarafı şifreleme için kullanıldığını bildirir. Tüketici şifreli yedekleme akışıdır (`VerifyPasskeyFragment`, sınıfın konumundan inferred).

---

## 8. Güvenilir cihazlar

| Öğe | Değer |
|------|-------|
| `device_id` | `Base64(SHA-256(ANDROID_ID))` (wrap yok), `K2M.A01` |
| `device_name` | `<MANUFACTURER>-<MODEL>` (`HO4.A00`) |
| Onay kutusu | bayrak **30530** açıkken ve `pref_is_device_trusted` false'ken `VerifyPhoneNumber` ve `VerifyTwoFactorAuth`'ta gösterilir; pref'ler `pref_trusted_device_checkbox_shown` / `_checked` |
| Kayıt tamamlanması (`RegisterName`) | katıldı: `AddTrustedDeviceMutation`; katılmadı: `reason="REREG"` ile `UntrustTrustedDeviceMutation` (`C29652Cu9`, found) |
| Ayarlar | `TrustedDevicesRepository`, listeler (`GetTrustedDevicesQuery`) ve kaldırır (`DeleteTrustedDeviceMutation`); `TrustThisDeviceActivity` |
| Etki | `is_device_trusted`, `/v2/exist`, `/v2/register`, `GetTwofa` ve `SetTwofa` tarafından döndürülür; istemci bunu onay kutusunu atlamak için kullanır. Güvenilir bir cihazın PIN / şifre istemini atladığı inferred; hiçbir istemci kodu ikinci faktörü atlamaz |

`list_of_trusted_device[]` girdileri `device_id`, `device_name`, `latitude`, `longitude`, `last_ts` taşır (son kullanım konumu sunucu tarafından sağlanır, nasıl türetildiği unknown).

---

## 9. Hesap kurtarma (Meta canonical user)

`AccountRecoveryManager`, WhatsApp sohbetlerini veya telefon numarası hesabını kurtarmaz. FB-bağlı bir hesabın Meta canonical-user kimlik bilgilerini yeniden oluşturur (found).

| Adım | Detay |
|------|------|
| Tetikleyici | `maybeRecoverAccount`: canonical user yok veya kimlik bilgileri geçersiz; gecikmiş varyant bayrak **16017** ile kapılı |
| İstemci anahtarı | bir anahtar çifti üretir, `WWWTriggerAcountRecovery`'de `use_case`, `registration_trace_id`, `request_id` ile birlikte public anahtarı (PEM, base64) `nonce_encryption_key` olarak gönderir |
| Nonce | bildirimle gelir; zaman aşımı "Account Recovery Failed due to Nonce notification timeout" üretir |
| Değişim | `nonce`, `use_case`, `request_id`, `registration_trace_id` ile `WWWExchangeNonceForAccessToken`, `encrypted_password` = JSON `{version:1,timestamp,password}` içindeki rastgele bir istemci sırrının `#PWD_WA:11` zarfı |
| Companion | `WWWGetNonceForCompanionDevice`, `WWWTradeNonceForAccessTokens`, bağlı cihazlar için aynısını yapar (`CompanionCanonicalUserNonceManager`, `CompanionCanonicalUserAccessTokenJob`) |
| İlgili | `WWWValidateCanonicalUser`, `WWWCanonicalUserValid`, `WWWAppGenerateCanonicalNonce` (çağrı noktaları var; alanlar okunmadı) |

`Acount` yazımı WhatsApp'ın kendisine ait. Nonce şifreleme anahtarı algoritmasının ne olduğu (çift `N6T.A02`'den gelir) çözülmedi.

---

## 10. Giriş ve çıkış

`LogoutManager`, soft logout (çoklu hesap) ve login-back yolunu uygular (found).

| Eylem | Wire | Notlar |
|--------|------|-------|
| Logout | `AccountLogoutMutation` `{phone_number, enabled_biometric}` | `enabled_biometric`, bir biyometrik ayardan gelir; 5 s zaman aşımı, ardından logout yerelde devam eder ("timed out, proceeding with logout") |
| Push | `LogoutPushManager`, GCM push'u devre dışı bırakır / yeniden etkinleştirir (geri alındığında `"re-enable"`) | found |
| Yerel | `markCurrentAccountLoggedOut`, `removeLoggedOutAccountWithCleanup`, `deleteGmsBackupState`, isteğe bağlı sohbet silme UI'ı (`DeleteChatsOnLogoutDialog`, `LoggedOutChatsFragmentDialog`) | found |
| Login back | `AccountLoginMutation` `{phone_number}`, ardından `loginBack` → `actionReconnect`; bağlantı için 7 s'ye kadar bekler | `PrimaryLoginBackActivity` |

Bu, çoklu hesap kurulumunun sunucu tarafında bir durum bayrağıdır, bölüm 3'ün telefon numarası girişi değildir ve bağlı bir cihazın kaldırılması değildir. Bayrak **28385**, `LogoutManager`'da okunur (rolü çözülmedi).

---

## 11. Özellik bayrakları

ID'ler kalın. Tipler: B = boolean AB özelliği, C = config. Adlar istemcide yok; rol kodun bayrakla ne yaptığıdır.

2.27.2.2 yeniden kontrolü (found, smali'de hex sabitiyle): 26215 (`0x6667`, `X/O52`), 25565 (`0x63dd`, `X/O52` ve `PasskeyUseCase`), 20409 (`0x4fb9`) ve 16591 (`0x40cf`) `VerifyTwoFactorAuth` içinde, 21638 (`0x5486`) `PasskeyAndroidApi` içinde, 10452 / 10453 / 10461 (`0x28d4` / `0x28d5` / `0x28dd`) ve 28809 (`0x7089`) `PasskeyServerApiImpl` içinde. Yeniden çözülmedi: 28755 (`0x7053` artık `VerifyTwoFactorAuth` içinde değil; `twofac_dynamic` string'i ve dinamik 2FA bottom sheet'i hâlâ var), 30530 (`0x7742` `X/NL3` içinde görünür, kapı sınıfı doğrulanmadı), 24762 / 24763, 5156, 5711, 8877, 31281, 16017, 28385.

| ID | Nerede | Kontrol ettiği |
|----|-------|----------|
| **24762** (C) / **24763** (B) | `K49.A0b` | native `wamsys` yerine Kotlin kayıt yığını |
| **26215** | `K49` güvenlik kodu doğrulama / sıfırlama | `/v2/register` üzerinden kayıt ikinci faktörü, şifre zarfını etkinleştirir; kapalı = eski `/v2/security` |
| **25565** | `K49.A0M` | saklanan `cred_token`'ı gönder |
| **28755** | `VerifyTwoFactorAuth` | `second_factor_methods`'den dinamik 2FA yöntem seçimi |
| **30530** | `VerifyPhoneNumber`, `VerifyTwoFactorAuth` | güvenilir cihaz onay kutusu |
| **20409** | `VerifyTwoFactorAuth` | kontrole karşı 2FA sonrası QP passkey upsell'i |
| **16591** | `VerifyTwoFactorAuth` | upsell öncesi passkey uygunluk kontrolü |
| **21638** | `PasskeyAndroidApi` | `prepareGetCredential` (Android 14+) |
| **10452** / **10453** / **10461** | `PasskeyServerApiImpl` | finish / start / clear için IQ yerine MEX |
| **28809** | `PasskeyServerApiImpl` | key attestation payload'ı |
| **8877**, **31281** | `PasskeyCreateFlow` | retry wrapper'ı; alternatif ödemeler-passkey yolu (roller inferred) |
| **5156** | `SetCodeFragment` | PIN ayarlandıktan sonra "e-posta ekle" sun |
| **5711** | `TwoFactorAuthActivity`, `SetCodeFragment` | sadece layout (sayfa göstergesini gizler) |
| **16017** | `AccountRecoveryManager` | gecikmiş nonce işleme |
| **28385** | `LogoutManager` | çözülmedi |

---

## 12. Hata durumları

| Belirti | Sebep | Çözüm / not |
|---------|-------|------------|
| `/v2/register` sebep `security_code` veya `second_code` | hesapta ikinci faktör var | `/v2/register` üzerinden PIN / şifre / e-posta OTP gönder (3.6) |
| `PASSWORD_ENCRYPT_FAILED` (QPL) | anahtar alma başarısız, `key_id` 1-255 aralığının dışında veya kripto istisnası (`encryptRegistrationPassword/*` logları) | yeniden dene; istemci denemeyi sonlandırır |
| `reset_too_soon` | `wipe_wait` dolmadan önce PIN unuttum sıfırlaması | bekle; UI durumu 1 |
| `too_many_guesses` / `guessed_too_fast` | PIN veya OTP tahmin limiti | `guess_wait` bekle |
| `No canonical credentials available to set password` | cihazda Meta canonical user yok | önce canonical-user kurulumunu tamamla |
| Şifre oluşturma / değiştirme başarısız | `xfb_wa_*` payload'ı başarısız; hata kodu `CanonicalPasswordService.A00` tarafından eşlendi | UI hata enum'u `EnumC49982M3j` |
| `DeletePassword` 409 | kaldırmadan önce hesap e-postası gerekli | önce e-posta ekle |
| `Account Recovery Failed due to Nonce notification timeout` | bildirim alınmadı | tetikleyiciyi yeniden dene |
| `...passwordPublicKeyStr is null` / `passwordKeyIdStr is null` | kurtarma değişiminde şifreleme sertifikası eksik | yeniden dene |
| `LogoutManager/callLogoutApi/timed out` | 5 s içinde yanıt yok | logout yerelde devam eder |
| Passkey: `NoCredentialException`, `NotAllowedError`, GMS çok eski, Play services eksik | Credential Manager hataları | diğer yöntemlere geri döner |

---

## 13. Önemli ayrımlar

| A | B |
|---|---|
| OPAQUE native kodu (şifreli yedekleme şifresi, HSM `encb/*` IQ'ları) | hesap şifresi (`XfbWa*` + `#PWD_WA:11`) |
| `libvoprf-*.so` + `NativeVOPRFExtension` (ACS anonim token'ları) | OPAQUE durum makinesi (`WESOpaque*`) |
| PIN (IQ `<2fa>`, 6 hane) | şifre (w:mex, 8-20 karakter) |
| `<2fa><email>` (PIN sıfırlama için kurtarma e-postası) | `<verify_email>` OTP akışı ve `email_otp` ikinci faktörü |
| `SetTwofaMutation` (şifreden sonra cihaz id'si başına bayrak) | PIN ayarlama IQ'su |
| Güvenilir cihaz (giriş, `AddTrustedDeviceMutation`) | `WhatsappTrustedDeviceRegistration` (ödemeler trust binding'i) |
| `AccountLogoutMutation` (soft logout) | bir companion'ın bağlantısını kesme (`remove-companion-device`) ve ban logout'u |
| `WWWTriggerAcountRecovery` (canonical user kimlik bilgileri) | PIN unuttum wipe'ı (`wipe_*`, `/v2/security`) |
| `#PWD_WA:11` (WhatsApp) | `#PWD_WAFFLE` (Waffle SSO) |
| `PasskeyServerApiImpl` işlemleri (hesap passkey'leri) | `PaymentsPasskey*`, `BrPasskey*` |
| `/v2/passkey_auth` (giriş assertion'ı) | `PasskeyRequestChallengeMutation` / `PasskeyVerifyChallengeMutation` (çağrı noktası yok) |

---

## 14. Baileys (`baron-baileys-v2`)

`src/Socket/privacy.js` ve `src/Socket/registration.js`'e karşı karşılaştırıldı.

| Öğe | APK 2.26.41.6 | Baileys | Sonuç |
|------|---------------|---------|--------|
| Güvenilir cihazlar, giriş, çıkış, şifreler, passkey'ler için doc_id'ler | asset'ler | aynı sayılar | 2.26.41.6'da eşleşiyor; 2.27.2.2'de asset'ler `HasPassword`, `GetTwofa`, `GetTrustedDevices`, `PasskeyListExistResponse`, `PasskeyExistResponse` için farklı (bölüm 2.3), Baileys yeniden karşılaştırılmadı |
| `accountLogin` / `accountLogout` | `input{phone_number}` / `input{phone_number, enabled_biometric}` | aynı | eşleşiyor |
| `getTrustedDevices` | her zaman gönderilen `input{device_id}` | `{}` | farklı; `device_id` olmadan sunucu davranışı unknown |
| `untrustTrustedDevice` varsayılan sebebi | tek çağrıda `"REREG"` | `'USER_INITIATED'` | farklı, diğer sebepler unknown |
| passkey işlemleri | değişkenler `credential`, `key_attestation`, `credential_ids`; kökler `xwa2_passkey_*` | okunan dosyalarda implement edilmemiş | APK şekillerini kullan |
| `SetPassword` / `CheckPassword` | çağrı noktası yok | sadece doc_id'ler | doğrulanmadı, güvenme |
| `#PWD_WA:11` şifrelemesi | bölüm 5.3 | okunan `src` ağacında mevcut değil | bölüm 5.3'ten implement et |

Bağımsız bir istemcinin bu yollarda neden başarısız olduğu (inferred, hiçbir şey test edilmedi): kayıt endpoint'leri uygulamanın inşa ettiği e2e-korumalı istek alanlarını bekler (`C45446JsB`); şifre ve kurtarma çağrıları canonical-user kimlik bilgilerine ihtiyaç duyar; passkey assertion'ı bir platform authenticator'ı gerektirir.

---

## 15. Tam akışlar

### 15.1 Zaten hesabı olan bir numarayı doğrulama

```
[User]            [Client]                                   [Server]
  │ enter number    │                                           │
  ▼                 ▼                                           │
            POST /v2/exist ───────────────────────────────────►│
                    │◄── methods, waits, second_factor_methods, │
                    │    passkey_auth_challenge, is_device_trusted
  passkey? ─yes──►  Credential Manager assertion                │
                    POST /v2/passkey_auth {credential} ────────►│
                    │◄── status, login, cred_token              │
  no                ▼                                           │
            POST /v2/code {method} ─────────────────────────────►│  OTP sent (sms/voice/flash/wa_old/email_otp)
  type OTP ──►  POST /v2/register {code, method} ───────────────►│
                    │◄── ok | fail(reason)                      │
   reason=security_code / second_code                           │
  PIN / password ─► POST /v2/register {security_code | #PWD_WA blob, method}
                    │◄── ok (login, lid, ent_access_token)      │
                    ▼                                           │
        optional: AddTrustedDeviceMutation | UntrustTrustedDeviceMutation(REREG)
        optional: passkey upsell -> StartRegister -> Credential Manager -> FinishRegister
  forgot PIN ─────► reset=<mode>, wipe_token (after wipe_wait) ─►│
```

### 15.2 Bir PIN ve kurtarma e-postası ayarlama

```
[Client]  IQ get <2fa/> ───────────────► [Server]  <2fa>[<code/>][<email/>]
[Client]  IQ set <2fa><code>NNNNNN</code><email>x</email></2fa> ──► ok | error(code,text)
[Client]  Fetch2FAEmailStatusJob: IQ get <2fa/> until <email> present
[Client]  IQ get <2fa><code>NNNNNN</code></2fa> ──► <2fa><code/></2fa> = correct   (periodic reminder)
```

### 15.3 Bir hesap şifresi oluşturma

```
[Client]  canonical credentials present? ── no ─► fail
[Client]  WaPasswordEncryptionKeyQuery ──► public_key (PEM), key_id (1..255)
[Client]  HOZ.A08: AES-GCM + RSA-PKCS1 wrap -> "#PWD_WA:11:<epoch>:<blob>"
[Client]  XfbWaCreatePasswordMutation {data:{encrypted_password}} ──► success
[Client]  (best effort) GetTwofaQuery / SetTwofaMutation {input:{twofa_enabled:true, device_id}}
```

---

## 16. Bilinmeyenler

| Konu | Sebep |
|-------|--------|
| OPAQUE cipher suite (grup, `VOPRF06-`'den sonraki id), KE1 / KE2 / KE3 ve zarf düzenleri, AKE varyantı | native, sadece 4 fonksiyonun disassembly'si olarak okundu |
| `libvoprf-ristretto.so`'nun `libvoprf-ed25519.so` (§6.4a) ile aynı additive-Ed25519 yapısını çalıştırıp çalıştırmadığı | 2.26.36.1'de decompile edilmedi; 2.26.49.6 decompile'ında additive olarak çözüldü (2.27.2.2'de bayt bayt aynı), bkz. §6.4a |
| `computeSharedSecret`'in tam unblind cebiri ve finalize adımındaki herhangi bir KDF/domain-separation etiketi (§6.4a) | `FUN_0010689c` decompile'ından tam olarak transkript edilmedi; sonradan `SHA-512(message \|\| unblindedSignature)` olarak çözüldü (2.26.49.6, 2.27.2.2'de değişmedi) |
| Şifreli yedekleme `jvidispatch` indekslerinin `WESOpaque*` koduna bağlanması | sembol yoluyla değil, argüman şekliyle |
| OPAQUE KSF için PBKDF2 iterasyon sayısı | parametre olarak geçirilir; `100000`, Java çağıranları tarafından geçirilen literaldir |
| Hesap şifresi için herhangi bir yolun OPAQUE üzerinden şifre gönderip göndermediği | böyle bir yol bulunamadı; sayısal dispatch'in ardında gizli wrapper'lar hariç tutulamaz |
| `XfbWa*`, `AccountLogin`, `AccountLogout`, `UntrustTrustedDevice` yanıtları | kök ve alanlar okunmadı |
| Çağrı noktası olmayan işlemler (2.4) | değişkenler ve yanıtlar unknown |
| `/v2/register`'da `#PWD_WA` blob'unu taşıyan tam alan | constructor sırasından türetildi |
| `/v2/exist` ve `/v2/passkey_auth` tarafından döndürülen `login`, `lid` alanlarının anlamı | tüketiciler izlenmedi |
| `wipe_full` / `wipe_offline`'ın sunucudaki etkisi | istemci sadece metin gösteriyor |
| Güvenilir bir cihazın ikinci faktörü atlayıp atlamadığı | sunucu tarafı; istemci atlama mantığı yok |
| Kurtarma anahtar çiftinin algoritması (`N6T.A02`) | okunmadı |
| Bayrak 8877, 31281, 28385'in rolleri | sadece kapılar |
| Canlı bir şifre girişine hangi OPAQUE yığınının (`libwhatsapp.so` mi Vesta / `opaque-ke` mi) hizmet ettiği (2.27.2.2) | ikisi de statik kodda mevcut |
| `GetAccountEmailStateQuery` / `GetAccountEmailsOptInQuery`'nin amacı ve canlı yanıtı (2.27.2.2) | yalnızca Argo şekli |
| Gerçek trafik | sadece statik analiz |
