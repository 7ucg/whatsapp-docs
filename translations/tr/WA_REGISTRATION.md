<!-- src-sha1: 196900d6827fa0f4127bfc50831389537d809c1a -->
# WhatsApp Registration — Full RE Report
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** Android birincil istemcisinin telefon numarası kaydı ve doğrulaması (tüketici `com.whatsapp` ve Business `com.whatsapp.w4b`, ikisi de 2.27.2.2): uçtan uca akış ve istemci durum makinesi, host'lar/transport/header'lar/gövde kodlaması, 16 yollu `/v2/*` endpoint kataloğu, endpoint başına istek parametreleri ve yanıtlar, kapılama ile OTP ve doğrulama yöntemleri, kayıt kriptografisi, cihaz kimliği ve attestation girdileri, hata ve hız sınırı işleme, kayıt sonrası, Business farkları, native (JNI/WAMSYS) katmanı, kayıt öncesi yüzey ve kayıt alanındaki `w:mex` doc_id'leri, 2.26.x'e göre değişiklikler, bilinmeyenler

---

## 1. Genel bakış

Birincil telefonun kaydı, `v.whatsapp.net` ile yapılan bir HTTPS istek/yanıt protokolüdür; bir XMPP/chatd alışverişi değildir ve Noise de değildir. İstemci her adımda bir parametre kümesi gönderir, sunucu `status` ve `reason` içeren JSON ile yanıt verir. Yalnızca `/v2/register` `status=ok` döndürdükten sonra istemci `g.whatsapp.net`'e chatd Noise bağlantısını açar (bölüm 11). Aşağıdakilerin tümü, dağıtılan APK'nın (smali, kaynaklar, manifest, native kütüphane dump'ları) ve research archive kanıtlarının statik analizidir; ağ üzerinde hiçbir şey gözlemlenmedi.

### 1.1 Entities
| Bölüm | Ne | Nerede |
|------|------|-------|
| `/v2/*` REST API | endpoint tablosunda 16 yol ve 2 GET yüzeyi | bölüm 3-6 |
| Doğrulama yöntemleri | `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `oauth_email`, `send_sms`, `silent_auth`, `silent_auth_ts_43`, `acc_tr`, `passkey`, `discoverable_credential`, `password`, `recaptcha`, `autoconf`, push ile teslim edilen kod, 2FA PIN | bölüm 7 |
| İstemci durum makinesi | `com.whatsapp.Main` tarafından yönlendirilen, kalıcı tek bir int `registration_state` (0..57) | bölüm 2 |
| Kayıt kriptografisi | `ENC=` gövde mühürleme, Keystore attestation (`H`, `Authorization`), `token`, Signal key bundle, at-rest sarmalama | bölüm 8 |
| Attestation değerleri (`gpia`, key attestation) | ek istek parametreleri | bölüm 9, [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| Ban / itiraz payload'ları | `violation_type`, `appeal_token`, `custom_block_screen` | [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) |
| Kayıt öncesi ekranlar, deep link'ler | hesapsız yüzey | bölüm 14, [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) |
| Chatd Noise handshake varyantları (XX / IK / ML-KEM hibrit) | kayıttan sonraki transport | [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md) |
| İkinci faktör / 2FA PIN / parola; companion eşleştirme | reason `security_code`; companion'lar `/v2/*` OTP kullanmaz | [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) bölüm 3-5, [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) |

### 1.2 Evidence tiers

`found` = 2.27.2.2 smali'sinde, manifest'inde, kaynaklarında veya native string'lerinde/dump'larında doğrudan okunmuş ya da etiketli sürümdeki research archive kanıtında bulunmuş. `tested` = canlı sunucuda doğrulanmış: **bu raporda hiçbiri yok**. `inferred` = adlardan, kod biçiminden veya log'lardan türetilmiş. `unknown` = belirlenmemiş; kanıt yokluğu `unknown`dır, asla "false" değildir. `found / inferred` = olgu bulunmuş, yorumu çıkarım.

### 1.3 Limits (binding)

- Yalnızca statik analiz. Hiçbir sunucuyla iletişim kurulmadı, hiçbir istek gönderilmedi, uygulama çalıştırılmadı. Sunucu davranışı (zorunlu parametreler, hız sınırı değerleri, bekleme merdivenleri, istemcinin ayrıştırdığı string'lerin ötesindeki status semantiği, eksik veya hatalı parametrelerin etkisi) `unknown`dır.
- Obfuscate edilmiş sınıf id'leri build başına değişir. Buradaki her id, aksi etiketlenmedikçe 2.27.2.2'ye aittir ve bir string, alan adı, log tag'i veya kaynak handle'ı ile eşleştirilmiştir; build'ler arasında id ile değil, handle ile eşleştirin. Obfuscate edilmemiş adlar (`KotlinRegistrationBridge`, `RetryingHttpClient`, `RegisterPhone`, `VerifyPhoneNumber`, ...) kararlıdır.
- AB-prop / config id'leri koddan okunan sayısal id'lerdir (ondalık / hex); adları `inferred` veya `unknown`dır, varsayılanlar ve sunulan değerler sunucu tarafındadır ve `unknown`dır.
- Hiçbir gerçek numara, token, anahtar baytı, salt, digest, IP adresi veya cihaz tanımlayıcısı kaydedilmez. Gömülü gizli veriler yalnızca sınıf ve alan (veya kütüphane ve adres) ile adlandırılır.
- Yalnızca betimleyici: bu raporun hiçbir bölümü doğrulamayı, hız sınırlarını, ban'ları veya attestation'ı aşmak için rehber değildir.

### 1.4 Headline findings
| # | Bulgu | Tier |
|---|---------|------|
| 1 | Kayıt, `https://v.whatsapp.net/v2/<name>` adresine HTTPS POST'tur, form-urlencoded, JSON yanıtlar. Query string her zaman mühürlenir (`ENC=`, ephemeral X25519 + statik sunucu anahtarına AES-256-GCM) ve iki endpoint dışında hepsinde Android-Keystore anahtarıyla imzalanır (`&H=`) ve Keystore sertifika zincirini taşıyan bir `Authorization` header'ı eklenir | found |
| 2 | Endpoint tablosunda 16 `/v2/*` yolu (`X/Now`, XOR `0x12`); `/v2/acverify*` bu build'de yok; hesap savunması onayı `/v2/device_logout_send` / `/v2/device_logout_fetch` kullanır | found |
| 3 | HTTP motoru Meta Tigon'dur; eski bir native WAMSYS yolu (`JniBridge`, `libwhatsapp.so` WCR motoru, aynı `ENC` yapısı) AB prop `0x60ba` VEYA config `0x60bb` ile seçilir; üretim varsayılanı `unknown` | found / unknown |
| 4 | İstemci durumu, kalıcı tek bir int `registration_state`'tir (0..57), `com/whatsapp/Main.A4k` tarafından yönlendirilir; adlar inferred, int'ler ve hedefler found | found / inferred |
| 5 | 15+ doğrulama token'ı, FCM push kodu ve 2FA PIN; yöntem seçimi sunucu güdümlüdür | found |
| 6 | `token` parametresi, build'e özgü veriler üzerinde bir HMAC'tir: build başına istemci özgünlük değeri | found |
| 7 | Business aynı wire protokolünü ve endpoint tablosunu kullanır (yalnızca sınıf-id rotasyonu); farklar: UA token'ı `SMBA`, `token` içindeki paket adı, `vname` sertifika akışı, tüketiciden doğrudan taşıma, SMB profili oluşturma | found |

2.27.2.2 için obfuscate edilmiş tutucular: endpoint tablosu `X/Now` (`smali_classes12`), istek oluşturucu `X/Nw7`, gövde oluşturucu `X/NrS`, key-bundle yardımcısı `X/NrP`, facade `X/O52`, köprü `com.whatsapp.registration.core.http.KotlinRegistrationBridge` (obfuscate edilmemiş). [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 2.26.41.6 tutucularını (`K49`, `AbstractC45307Jps`) adlandırır.

Kanıt temeli: research archive kayıt araştırması 2.26.36.1'de, 2.26.49.6'ya ve 2.27.2.2'ye karşı yeniden doğrulandı (2026-12-31, her biri bir doğrulama geçişiyle biten 13 açı dosyası; burada düzeltilmiş değer kullanılır), artı endpoint tablosu, key bundle, reason string'leri, parser başına yanıt anahtarı okumaları, push string'leri, native dump'lar ve Business varlığına ilişkin 2.27.2.2 kontrolleri.

---

## 2. End-to-end flow and state machine

### 2.1 Sequence

Sunucu tarafı eylemler parametre ve yanıt adlarından `inferred`dır; istemci çağrıları ve parser'lar `found`dır.

```
[Client]                                  [v.whatsapp.net /v2/*]               [OTP channel: SMS / call / FCM / carrier / old phone / mail]
   │ EULA (state 0) ▶ RegisterPhone (state 1)   │                                         │
   │ [pre-chatd] POST /v2/reg_onboard_abprop (ab_hash, rc, entrypoint) ▶│                  │
   │ ◀ ok, ab_key, ab_hash, exp_cfg, sim_check                                            │
   │ [funnel] POST /v2/pre_pn_client_log, /v2/client_log                                  │
   │ user enters cc + number, confirm dialog     │                                         │
   │ POST /v2/exist (cc,in,lg,lc,ids,token,key bundle,extras) ▶│                          │
   │ ◀ ok|fail; *_eligible, *_wait, *_length, method order, second_factor_methods,        │
   │   wipe_*, passkey_*, cli_*, silent_auth_*, email, consent/ban payloads               │
   │ RegisterPhone.A0h picks the first eligible method (2.4)                              │
   │ POST /v2/code (token, method, context, ...) ▶│ ── deliver code ──▶ SMS / voice / flash / FCM / old phone / mail
   │ ◀ sent|attached|ok|fail; length, *_wait, retry_after, cli_*, code_list, uri          │
   │ user types / app auto-reads (SMS Retriever, call log, FCM push_code, link)           │
   │ POST /v2/register (code, method, auth_response, context, key bundle) ▶│              │
   │ ◀ ok + login, lid, cert, flags  ▶ verified                                           │
   │ ◀ fail + reason: mismatch | stale | too_many_guesses | security_code |               │
   │   device_confirm_or_second_code | consent* | challenge | sms_required | ...          │
   │ [2FA]      POST /v2/security (code | reset + wipe_token) or /v2/register security_code=
   │ [consent]  POST /v2/consent (dob | consent_id, consent_decision, consent_version)    │
   │ [challenge] POST /v2/challenge (email_enter / email_verify / oauth_token)            │
   │ [old phone] POST /v2/device_logout_send ▶ poll /v2/device_logout_fetch               │
   │ [silent]   POST /v2/autoconf ▶ /v2/autoconf_verifier ; [passkey] POST /v2/passkey_auth
   │ RegisterName (state 2) ▶ profile ▶ upsells ▶ Home (state 3)                          │
   ▼ chatd Noise login with ClientPayload to g.whatsapp.net (section 11)
```

### 2.2 Registration-state machine

Depolama: `SharedPreferences` int `registration_state` (varsayılan `0`); getter `X/0Fa.A02()`, setter `A03` (asenkron `apply()`), yan etki yazıcısı `X/NZS.A00(int,boolean)`, facade `RegistrationManager.A0J(int)` (yaklaşık 60 çağrı yeri). Soğuk başlangıç yönlendiricisi `com/whatsapp/Main.A4k()` tek bir 58 girişli `packed-switch` (0..57) içerir; tüketici ve Business'ta bayt bayt aynıdır. Durum int'leri ve yönlendirme hedefleri `found`; adlar `inferred`.

| State | Ad (inferred) | `Main` yönlendirir | Main setter'ları / tetikleyiciler | Tier |
|-------|-----------------|------------------|-------------------------|------|
| 0 | EULA / başlangıç | `EULA` | `EULA.A0Y`, sıfırlama yolları | found / inferred |
| 1 | telefon numarası girişi | 0'a sıfırla, sonra `EULA`; `logged_out_phone_fallback_pending` iken `RegisterPhone` | `RegisterPhone.onCreate`, geri yolları | found / inferred |
| 2 | REGISTER_NAME (profil bekliyor) | `RegisterName` | `RegisterPhone.A5D`, `Nwq.A01` | found / inferred |
| 3 | VERIFIED (tamamlandı) | home (fall-through) | `Main` fall-through, numara değiştirme geri yolları | found / inferred |
| 4 | SMS kod girişi | `NXl` ▶ `VerifyPhoneNumber` (mod 0) | `VerifyPhoneNumber.A1W/A1d/A4s`, `OcH.A04` | found / inferred |
| 5 | VOICE kod girişi | `VerifyPhoneNumber` | `VerifyPhoneNumber.A4p`, `OcH.A01` | found / inferred |
| 6 | DELETE_ACCOUNT bekliyor | `DeleteAccountConfirmation` | setter unknown | found (hedef) / unknown (setter) |
| 7 | koddan sonra 2FA gerekli | `VerifyTwoFactorAuth` | `ODX.BsG`, `ODV.BsG`, `Obi.BuH` | found / inferred |
| 8 | FLASH çağrısı sürüyor | 4'e sıfırla, sonra `VerifyPhoneNumber` | `OcH.A03`, `VerifyPhoneNumber.A1W` | found / inferred |
| 9 / 10 | BANNED / BLOCKED (itiraz) | `BanAppealActivity` (`launch_source`=1) | `Mxp.A4r`, `VerifyPhoneNumber.A1f` | found / inferred |
| 11 | MIGRATION EXPORT tamamlandı | `ExportMigrationDataExportedActivity` | `Oh9.run` | found / inferred |
| 12 | AUTOCONF doğrulaması | numara değiştirme: 4 + `VerifyPhoneNumber`; aksi halde 1 + `RegisterPhone` | `RegisterPhone.A0h` (`pref_server_start_message`) | found / inferred |
| 13 | ACCOUNT-DEFENCE ikinci kod (mod 1) | `VerifyPhoneNumber` mod 1 | `RegisterPhone.A5I` (exist status 19) | found / inferred |
| 14 | DEVICE CONFIRMATION | `DeviceConfirmationRegistrationActivity` | `RegisterPhone.A5I` (exist status 20), `VerifyPhoneNumber.A20` | found / inferred |
| 15 | DEVICE SWITCHING (`wa_old`) | `VerifyPhoneNumber` (`wa_old_eligible`=1) | `OcH.A01`, `RegisterPhone.A18(..,0xf)` | found / inferred |
| 17 | EMAIL OTP kod girişi | `VerifyPhoneNumber` | `OcH.A01`, `O4x.A0Q` | found / inferred |
| 18 / 19 | exist aşamasında 2FA gerekli / PIN doğrulandı | `VerifyTwoFactorAuth` / `VerifyPhoneNumber` | `Mxp.A4r`, `VerifyTwoFactorAuth.A4n` | found / inferred |
| 20 | PASSKEY girişi | 1 + `RegisterPhone` | `Obx.CXN` | found / inferred |
| 21 | WFAC / reşit olmama ban'ı | `WfacBanActivity` (`launch_source`=59) | `WfacManager`, `Ogz.run` | found / inferred |
| 22 / 42 | SEND-SMS-TO-WA (varyantlar) | `SendSmsToWa` (`intentType` 0 / 1) | `RegisterPhone.A0a` 0x2a yazar, `ManualSmsRequest` | found / inferred |
| 23 | SILENT AUTH | 12 gibi | `RegisterPhone.A5K`, `OcH.A05` | found / inferred |
| 24 / 38 | BACKUP-RESTORE / chat-transfer ikinci doğrulama (mod 4 / 5) | `RegistrationManager.A0Q()` sonra `NXl` | `RestoreFromBackupActivity`, `ChatTransferActivity.A4m` | found / inferred |
| 25-30, 32, 34, 35, 41, 48, 49 | rıza / yaş / birincil bağlama ailesi | `ConsentFlowActivity` | `StatedAgeCollectionHandler`, `WaConsentRepository`, `Nbt` | found (hedef) / inferred (adlar); 27, 28, 30, 35, 48 setter'ları unknown |
| 31 | ACCOUNT TRANSFER | `RegisterPhone` | `RegisterPhone.A5F` | found / inferred |
| 33 | AUTHENTICITY düzeltme | `AuthenticityActivity` veya 0'a sıfırla | `WaConsentRepository.A0B` | found / inferred |
| 39 / 40 | EMAIL challenge kaydı / doğrulaması | `RegisterEmail` / `VerifyEmail` | `VerifyPhoneNumber.A4t`, `Ja4.BsG` | found / inferred |
| 45 | PAA / PMA onboarding | `PmaOnboardingActivity` | `WaConsentRepository.A00` | found / inferred |
| 46 | DEEP-LINK AUTO-VERIFY | 12 gibi | `RegisterPhone.A5O` ▶ `DeepLinkAutoVerifyUseCase` | found / inferred |
| 50 / 51 | LOGGED OUT / login-back doğrulaması | `PrimaryLoginBackActivity` | `PrimaryLoginBackActivity.A0a` | found / inferred |
| 55 | LOGOUT MESSAGE | `LogoutMessageActivity` | setter bulunamadı | found (hedef) |
| 56 | USERNAME yönetimi bekliyor | `UsernameManagementFlowActivity` | `0tB.A00` | found / inferred |
| 57 | PASSWORD birinci faktör | `VerifyPhoneNumber` | `OcH.A07`, `RegisterPhone.A18(..,0x39)` | found / inferred |
| 16, 36, 37, 43, 44, 47, 52-54 | kullanılmıyor / geçici | log `main/invalid/registration state=N; default to EULA` | | found |

Yardımcı olgular (`found`): `X/0Fa` üzerindeki predicate'ler (`A04` ==12, `A05` ==17, `A06` ==20, `A07` ==8, `A08` ==3, `A09` ==4, `A0A` ==23, `A0B` ==5, `A0C` ==15, `A0D` in {0,1}); `0Fa.A00(method)` `voice`→5, `flash`→8, `email_otp`→17, diğer her şeyi→4 eşler. `NXl.A00` (Business `X/FvV`) durumu `code_verification_mode`'a çevirir: 13→1, 24→4, 38→5, aksi halde 0 (mod 6 = `ML3.A08`'den dinamik-2FA yedek OTP); mod 4 ve 5 registration-state yazımını atlar. Companion cihazlar için ayrı bir `companion_registration_state` vardır.

`Main.A4k` içindeki "hesap nesnesi var" merdiveni: state 50/51 ▶ `PrimaryLoginBackActivity`, 56 ▶ kullanıcı adı akışı, 2 ▶ `RegisterName`, 24/38 ▶ yedek OTP, 45 ▶ PAA onboarding, 41 ▶ rıza yaş ban'ı, 21 ▶ WFAC ban'ı, aksi halde `A0J(3)` ve home (`found`).

### 2.3 Screen transitions

Ana geçişler (`found`): `Main.A4k` ▶ `EULA` (state 0) ▶ `RegisterPhone` (tablet: `RegTabletIntroActivity`) ▶ `CheckIfReinstalledTask` üzerinden `/v2/exist`; exist işleyicisi `Mxp.A4r` ve `RegisterPhone.A0h` ▶ `VerifyPhoneNumber` / `PrimaryFlashCallEducationScreen` / `SendSmsToWa` / `ManualSmsRequest` / `DeviceConfirmationRegistrationActivity`; OTP kabul edildi (`Nwq.A00/A01`) ▶ `0tB.A00`'dan sonraki aşama (56 veya 2); "2FA gerekli" ▶ `VerifyTwoFactorAuth` (S7 / S18, PIN kabul edildi: S19 ▶ `RegisterName` veya passkey upsell); "başka bir yolla doğrula" ▶ `RequestServerDrivenOtpCodeBottomSheetFragment` / `Dynamic2faMethodSelectionBottomSheet`; `sms_required`, `next_method(_required)` ▶ S4 veya `fallback_methods`'un sonraki token'ı; `blocked` ▶ S10 + `BanAppealActivity`; `custom_block_screen` ▶ `CustomRegistrationBlockActivity`; flash / autoconf sırasında soğuk yeniden açılış SMS'e sıfırlar (state 4); `RegisterName` bitti ▶ `BackupTokenEducationScreen`, `PasskeyCreateEducationScreen`, izin ön ekranları, Home.

Yeni kurulumun ötesindeki giriş noktaları (`found`): yeniden kayıt (`RegLinkChoiceActivity`), numara değiştirme (`ChangeNumberOverview` ▶ `ChangeNumber`), hesap ekleme (extra'lar `add_account_source`, `abandon_add_account_*`), oturumu kapatılmış login-back (state 50/51/55), yedekten geri yükleme, chat transferi (`ChatTransferActivity`), tüketiciden Business'a doğrudan taşıma, deep-link OTP (`DeepLinkAutoVerifyUseCase`), NTA / accounts-center ön doldurma (`NtaPhoneNumberPicker`), bağımlı hesap (`RegisterAsDependentActivity`).

### 2.4 Client-side method navigator

`RegisterPhone.A0h` karar sırası (`found`): (1) `pref_server_start_message` boş değil ▶ autoconf (S12); (2) `NlX.A01` e-posta döndürür ▶ `A0q(3)`; (3) parola ▶ `A0q(13)`; (4) hesap savunması bayrağı ▶ `A5I()` (S13 veya S14); (5) `silent_auth` ==1 öncelikli (hücresel veri, AB `0x636d`) ▶ `A5K()` (S23); (6) hesap transferi uygun ▶ `A5F()` (S31); (7) cihaz değiştirme ▶ `A0q(2)`; (8) `silent_auth` bayrağı != 0 öncelikli değil (bayrak 2 doğrudan silent auth'a gider); (9) `send_sms` ▶ `A0a()`; (10) sunucu sıra listesinin ilk uygun yöntemi (`pref_reg_methods_order`).

İstemci yöntem int'leri (`NlX.A01`, `found`): wa_old 2, email_otp 3, flash 4, sms 5 (AUTO_SMS, varsayılan), voice 7, silent_auth 9, send_sms 11, password 13. `RegisterPhone.A0q` dispatch: 2 ▶ state 15 + `VerifyPhoneNumber`; 3 ▶ email OTP; 4 ▶ flash (büyük ekranlarda `X/16s.A00()` flash'ı atlar ve SMS kullanır); 5/7 ▶ varsayılan dal `NnN.A00`; 9 ▶ `A5K`; 11 ▶ `A0a`; 13 ▶ state 57. Yedek navigator `NlX.A00(waOld, silentAuth, flashType)` (log tag'i `SIMBIND_DBG`) da 9 döndürebilir.

---

## 3. Hosts, transport, headers and encoding

### 3.1 Hosts and addressing
| Öğe | Değer / davranış | Handle | Tier |
|------|-------------------|--------|------|
| Kayıt API tabanı | `https://v.whatsapp.net` (XOR `0x12` sabiti) + `X/Now`'dan yol; Business taban alanı `X/0pz.A0b` | `X/0qC.A0Z` | found |
| Sunucu durumu GET | `https://www.whatsapp.com/status.php?v=2`, `available` okur | `X/0qC.A0H`, `X/MKX` (`reg_http_get_server_status`) | found |
| Operatör kapsama probu | `https://api.ipification.com/auth/realms/ipification/coverage?client_id=<id>` (silent-auth uygunluğu; id kaydedilmedi) | `X/0qC.A0T` | found |
| Silent-auth yönlendirme deseni | `Location`, `https://v.whatsapp.net/v2/register.*` ile eşleştirilir | `X/0qC.A0D` | found |
| Chatd host'ları (kayıt HTTP'si tarafından kullanılmaz) | `g.whatsapp.net`, `g-fallback.whatsapp.net` | `X/1UD` | found |
| Sabit kodlu yedek IP tablosu | 18 host adı (`e1`..`e16`, `g`, `v`, her biri ayrıca sondaki noktalı), 116 IPv4 + 52 IPv6 dizisi (kaydedilmedi); `DnsCache`/`WuZ` tarafından kullanılır, Tigon kayıt POST'u tarafından kullanıldığı gösterilmedi | `X/WCo` | found / unknown (bu yolda kullanım) |
| Domain-fronting sağlayıcıları | `res/raw/domain_fronting_providers.tsv` (`0x7f14001a`): sağlayıcılar `amazon` ve `google`; URL şablonu `{PATH}` ve `{QS}` taşır; header'lar `Host: <provider host>`, `X-Forwarded-Host: <original host>`; dosya Business'ta aynıdır | `X/Nqn.A00`, `RetryingHttpClient.A00` | found |
| HOST / PROXY stratejileri | enum üyeleri vardır; bu yolda listeleri her zaman boştur | `X/NV2`, `X/N4V` | found |

Relay ve yeniden deneme arka planı: [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) bölüm 7. Native yedek host: WAMSYS yeniden deneme işleyicisi, yeniden denenebilir bir hatadan sonra `v.whatsapp.net`'i `vx.whatsapp.net` olarak yeniden yazar (`found`, bölüm 13.4).

### 3.2 HTTP engine, timeouts, retries
| Yön | Değer | Handle | Tier |
|--------|-------|--------|------|
| İstemci zinciri | repository ▶ `X/O52` facade ▶ `KotlinRegistrationBridge` ▶ `RetryingHttpClient.A00` ▶ `Nz2`/`NrS` ▶ `X/15s.A03` ▶ `WATigonService.A02` | | found |
| Kotlin / native seçici | `X/O52.A0h`: AB prop `0x60ba` (`Nta.A02`) VEYA config bool `0x60bb` iken Kotlin köprüsü; aksi halde WAMSYS (`X/O0D`, `JniBridge`); log tag'leri `<op>/kotlin` ve `<op>/wamsys` | `O52.A0h` | found; varsayılan unknown |
| Tigon timeout'ları | bağlantı 15000 ms (`0x3a98`), idle 30000 ms (`0x7530`); istek timeout'u yalnızca config id `0x9625` > 0 ise (değer unknown) | `X/15s.A01` | found / unknown |
| Deneme sınırı | `NfT.isRetryable` iken 4, aksi halde AB `0xa6ad` yoksa 1 | `RetryingHttpClient.A00` | found |
| Strateji sırası | ORIGINAL (doğrudan) ▶ HOST ▶ PROXY ▶ DOMAIN_FRONTING; 2 sağlayıcıyla yeniden denenebilir bir çağrı en fazla 3 gerçek deneme yapar | `X/NV2` | found / inferred |
| n>1 denemesinden önce backoff | `clamp(random() * (n*n - 1) * 4.0 * 1000.0, 0, 60000)` ms; tavanlar n=2 12 s, n=3 32 s, n=4 60 s | `RetryingHttpClient.A00` | found / inferred |
| Yeniden denenemez | `failureReason` 2 (HTTP 403 `blocked`) ve 12 (HTTP 400 `bad_param`) hemen döner | | found |
| Endpoint başına bayraklar (`X/NJz` ▶ `X/NfT`) | `(sendAttestationPayload, isRetryable)`: `/v2/wfs` (true, false); `/v2/client_log`, `/v2/pre_pn_client_log` (false, true); diğer 12 satır ve varsayılan (true, true); 15 satır, `/v2/invite_preview` için yok | `NJz` | found |
| HTTP kodu ▶ hata kodu (`Nok.A00(int)`) | 2xx 0; 400 ▶ 12 `bad_param`; 403 ▶ 2 `blocked`; 408 ▶ -2; 429 ▶ 9 `too_many`; 5xx aynı tabloyla | `Nok.A00(I)` | found |
| Yanıt ayrıştırma | HTTP 2xx ▶ `0RV.A03(InputStream, 0xa00000)` ile JSON (10 MiB sınır); `Content-Type` kontrolü yok; ayrıştırma hatası `RegistrationHttpClient/processResponse/parseError` loglar | `X/Nz2.A00` | found |

### 3.3 TLS and pinning
| Öğe | Bulgu | Tier |
|------|---------|------|
| Network security config | manifest `android:networkSecurityConfig`; temel config cleartext'e izin verir; trust anchor'lar `system` ve `user` (kullanıcı CA'ları `overridePins="true"` ile) | found |
| Pinned domain'ler | `whatsapp.com`, `whatsapp.net`, `wa.me`, `wl.co` (includeSubdomains, cleartext false), 22 SHA-256 SPKI pin'i (son kullanma yok); `jiomart.com`, `facebook.com`, `instagram.com`, `hatch-api.meta.ai` için pin'siz ikinci bir domain-config; Business aynı | found |
| Tigon bu pin'leri kayıt POST'u için uygular mı? | native stack, Java sarmalayıcıda pin kodu yok | unknown |
| Uygulama katmanı mühürleme | TLS'den bağımsız (bölüm 8.1) | found |

### 3.4 Request envelope and encoding
| Adım | Davranış | Handle | Tier |
|------|-----------|--------|------|
| 1 Param map | ekleme sıralı `LinkedHashMap<String,String>` (`Nw7.A00`) + ham (zaten percent-encode edilmiş) anahtarlar kümesi (`Nw7.A01`) | `X/Nw7` | found |
| 2 Join | `k=v&k=v`; anahtar `URLEncoder.encode(.., "UTF-8")`; anahtarı ham kümede olmadıkça değer URL-encode edilir | `X/OkJ` case 47 | found |
| 3 Seal | `isEncrypted`, `RetryingHttpClient.A01` tarafından sabit kodlu true'dur | `X/NrS.A00` | found |
| 4 Wrap | gövde `ENC=<base64url>` (`Now.A05`); attestation ile `&H=<sig>` (`Now.A08`) | `NrS` | found |
| 5 Mühürleme hatası fallback'i | istisnada `RegistrationBodyBuilder/buildPostBody/encryption failed, using plain query string` loglar ve düz query'yi gönderir (attestation açıksa `&H=` eklenir); sunucunun kabulü unknown | `NrS.A00` | found / unknown |
| 6 Header'lar | `Content-Type: application/x-www-form-urlencoded`, `Content-Length`; `15s.A03` ayrıca önce bir JSON content-type ekler (yinelenen ad davranışı unknown); gzip header'ları kapalı; `Accept` yok | `RetryingHttpClient.A00`, `15s.A03` | found |
| 7 `Authorization` | Keystore sertifika zincirinin tersine indeks sırasıyla birleştirilmiş DER'inin Base64'ü (NO_WRAP); attestation kapalıysa (AB `0x78e`) veya zincir null ise atlanır; zincir istemci statik anahtarı başına önbelleğe alınır | `X/Nqv.A00`, `X/18X.A04` | found |
| 8 `User-Agent` | `WhatsApp/2.27.2.2 Android/<release> Device/<manufacturer>-<model>`; her token regex `[^,\.\w\-\(\)]` ▶ `_`, fallback `unknown`; kayıt `0nP.A02()` kullanır (`.beta` soneki yok); Business `0nC`, `Android` yerine literal `SMBA` kullanır | `X/0nP.A00/A02`, `0nC.A00` | found |
| 9 Yok | `WaMsysRequest` / `request_token` header'ları Kotlin yolunda oluşmaz | | found (yokluk) / unknown (WAMSYS yolu) |

`Nw7` içindeki değer kodlayıcıları: `A00` int 0/1 ▶ `false`/`true` (diğerleri atlanır); `A01` string; `A02` nullable string; `A03` UUID ▶ 16 bayt big-endian ▶ Base64url NO_PADDING|NO_WRAP (geçersiz UUID atılır, loglanır); `A04` bayt ▶ Base64url; `A05`/`A06` bayt ▶ `[A-Za-z0-9-._~]` dışındaki her şeyin percent-encoding'i (`X/NGW.A00`), anahtar ham kümeye eklenir. Bayt parametreleri: `authkey`, `e_*`, `client_capabilities`, `client_start_message`, `auth_response`, `encrypted_verifier_data` Base64url; `id`, `backup_token`, `foa_backup_token`, `wipe_token` percent-encode edilir; `expid` 16 bayt UUID ▶ Base64url (`found`).

Akıştaki `v.whatsapp.net` dışı trafik: bağlı bir hücresel `Network` üzerinden silent-auth operatör GET'i (`HttpURLConnection`, yönlendirmeler izlenmez, connect 15000 ms / read 30000 ms, header `X-FB-Request-Analytics-Tags`); chat bağlantısı üzerinden `verify_pn` IQ (bölüm 7.3); login'den sonra `w:mex` operasyonları. `libwhatsapp.so` endpoint string'lerini AES ile şifrelenmiş bir tabloda tuttuğu için `Libs/*.so` düz metin `/v2/*` yolu içermez (bölüm 13.5).

---

## 4. Endpoint catalog

Taban `https://v.whatsapp.net`; her kayıt çağrısı, aksi belirtilmedikçe 3.4'ün zarfıyla `POST`tur. "Bridge", `KotlinRegistrationBridge`'in obfuscate edilmiş statik metodudur (adı log tag'inden). Bayraklar `NJz` çiftidir `(attestation, retryable)`. Yollar `X/Now`'dan çözülür (XOR `0x12`), takma adlar `X/NKx`; Business tablosu `X/GB7` aynıdır. Tüm satırlar `found`; amaç sütunu adlardan `inferred`dır.

| Endpoint | Bridge (log adı) | Facade / QPL adı | Bayraklar | Amaç | Ne zaman çağrılır | İstek özeti | Yanıt özeti |
|----------|-------------------|-------------------|-------|---------|-------------|-----------------|------------------|
| `/v2/exist` | `A0A` performSameDeviceCheck | `reg_http_check_if_exists`, `O52.A0p`, `CheckIfReinstalledTask` | T/T | numara kontrolü, "aynı cihaz" / yeniden kurulum kontrolü, tüm yöntemlerin uygunluğu | numara girişinden sonra; ayrıca `BanAppealExistRequester` (`context=ban_appeal`) | cc, in, lg, lc, ids, token, id, backup_token, foa_backup_token, client_capabilities, advertising_id, key bundle, ~40 extra | status ok/fail + ~90 anahtar (6.1) |
| `/v2/code` | `A08` generateAuthCode | `reg_http_request_code`, `RequestCodeRepository` | T/T | OTP iste / bir yöntemi başlat | yöntem seçildikten sonra, yeniden gönderim | cc, in, lg, ids, token, method, context, flash boolean'ları, client_start_message, extra'lar | status sent/attached/ok/fail, wait/length/cli alanları (6.2) |
| `/v2/register` | `A07` registerPhoneNumber | `reg_http_verify_code`, `VerifyCodeRepository`; `O52.A0r`/`A0s` | T/T | OTP / token / assertion gönder; hesap oturumunu oluşturur; security-code yolları | kod girişinden sonra | cc, in, lg, ids, code, auth_response, context, method, key bundle, extra'lar | status ok/fail + login, lid, flags (6.3) |
| `/v2/security` | `A0B` verifySecurityCode | `reg_http_verify_security_code`, `reg_http_reset_security_code` | T/T | 2FA PIN doğrula / sıfırla | reason `security_code` sonrası | cc, in, lg, ids, code, reset, wipe_token | status + guess_wait, wipe_* (6.4) |
| `/v2/challenge` | `A0F` challengeRequest | `reg_http_challenge_request` (`O52.A0n`, `ChallengeRepository`) | T/T | e-posta challenge (`email_enter`, `email_verify`, `oauth_token`) | reason `challenge` sonrası | ids + en fazla 4 UI çifti | status sent/fail/ok, challenge, retry_after |
| `/v2/consent` | `A06` makeConsentRequest, `A09` sendConsentResult | `reg_http_consent_request` (`O52.A0o`) | T/T | yaş (dob) / rıza kararı / PAA | reason `consent*` sonrası | dob, security_code, supports_paa, consent_id, consent_decision, consent_version | status + consent_id, pending, paa_* (6.5) |
| `/v2/autoconf` | `A0E` makeAutoconfRequest | `reg_http_autoconf_request` (`X/MsK`) | T/T | sunucu başlatmalı silent assertion (FeO2) | exist `server_start_message` döndürdü | consent, client_capabilities (zorunlu) | status sent/fail, register_start_message, attribute_list |
| `/v2/autoconf_verifier` | `A0I` makeAutoconfVerifierRequest | `reg_http_autoconf_verifier_request` | T/T | autoconf verifier adımı | autoconf | encrypted_verifier_data | status ok/fail |
| `/v2/passkey_auth` | `A0J` passkeyAuth | `reg_http_passkey_auth_result` (`O52.A0q`) | T/T | discoverable-credential girişi | passkey ile giriş | lg, context, credential | status ok/fail, credential_create, login, cred_token |
| `/v2/wfs` | `A0H` wfsAuth | `reg_http_wfs_auth` (`X/Ogr`) | T/**F** | WFAC / waffle auth (Meta SSO); makine id'si | WFAC akışı | ids, id, backup_token | status ok, login, wa_ac_machine_id, lid |
| `/v2/reg_onboard_abprop` | `A0G` performABPropCheck | `reg_http_check_pre_chatd_ab_props` (`O52.A06`) | T/T | chatd öncesi AB prop'ları / deney config'i | numara girişinden önce / girişte | ids, rc, ab_hash, entrypoint | status ok, ab_key, ab_hash, exp_cfg, sim_check |
| `/v2/device_logout_send` | `A0D` sendAccountDefenceDeviceConfirmation | `reg_http_send_acct_defence_device_confirm` (`X/OhH`) | T/T | eski cihazdan onay iste | `device_confirm_or_second_code` üzerine | token, advertising_id | status sent/ok/fail, reason |
| `/v2/device_logout_fetch` | `A0C` fetchAccountDefenceDeviceConfirmation | `reg_http_fetch_acct_defence_device_confirm` (`X/OhD`) | T/T | onay durumunu yokla | gönderimden sonra, `retry_after` üzerine | token, advertising_id, mistyped, reason | status ok/fail, retry_after, login |
| `/v2/client_log` | `A03` sendClientFunnelLog | funnel logger | **F**/T | funnel telemetrisi | ekran geçişleri | current_screen, previous_screen, action_taken | yalnızca success/failure |
| `/v2/pre_pn_client_log` | `A04` sendPrePNClientFunnelLog | `X/OuD` | **F**/T | telefon numarası öncesi funnel telemetrisi | numara bilinmeden önce | lg, lc, expid, access_session_id, event_name, screens | yalnızca success/failure |
| `/v2/invite_preview` | yok (`X/NpY`, `X/OfY`) | `Nz2.A03` üzerinden | satır yok | grup / org davet önizlemesi, **GET** | davet deep link'i | query `type` (`public_group` / `org` / `group_creation`), `code`, isteğe bağlı `expid` | status ok, group_subject, group_profile_pic_url / name, icon_url |
| `https://www.whatsapp.com/status.php?v=2` | yok | `X/MKX` | n/a | sunucu kullanılabilirliği, **GET** | başlangıçta | yok | JSON anahtarları yinelenir |
| `/v2/code`'dan operatör URL'si (`uri` / `silent_auth_uri`) | yok | `X/OvV`, `VerifySilentAuthRepository` | n/a | silent-auth operatör kontrolü, hücresel üzerinden GET | silent_auth | yok | `Location` yönlendirmesi `/v2/register` desenine eşlenir |

Notlar (`found`):

- `/v2/exist`'in iki çağıranı vardır: kayıt yolu (`RetryingHttpClient`, yeniden deneme ve fronting ile) ve `BanAppealExistRequester` (`X/15s.A03` doğrudan, yeniden deneme veya fronting yok, `ban_appeal_token` gönderir).
- Güvenlik PIN'i ya `/v2/security` üzerinden ya da `security_code` / `reset` / `wipe_token` ile `/v2/register` üzerinden doğrulanır (`O52.A0r`/`A0s`); seçen bayrak AB `0x6667` ile bir çağıran bayrağını içerir (ikinci bayrak unknown).
- Bridge metod harfleri build başına değişir (2.26.36.1: `verifySecurityCode` = `A0C`; 2.27.2.2: `A0B`); `KotlinRegistrationBridge/<name>` log tag'leri kararlı çapadır.
- Endpoint başına QPL adları `RequestCodeRepository`, `VerifyCodeRepository`, `X/MsK`, `X/Ogr`, `X/OhH`, `X/OhD`, `X/OuD`, `X/O52` üzerine dağılmıştır, hepsi `O52.A0h` ile kapılanmıştır.
- `/v2/acverify_request` ve `/v2/acverify` (2.26.36.1 tablosu) 2.26.49.6 ve 2.27.2.2'de yoktur; halef adreslemesi `unknown`dır.

---

## 5. Request parameters per endpoint

Değerler wire üzerinde string'lerdir. Mandatory, istemci oluşturucusunun gerektirdiği anlamına gelir (`found`); sunucunun eksik bir alanı reddedip reddetmediği `unknown`dır. `*` = koşullu.

### 5.1 Assembly blocks (bridge helpers, `found`)

H-phone `A01(type,cc,in)` `cc`, `in` ekler (kimlik tipi `WA_TWO_FA_CONTACT_POINT` için `in` atlanır); H-phone3 `A02(cc,in,lg)` `cc`, `in`, `lg` ekler; H-ids `A0R` `lc`, `fdid`, `expid`, `access_session_id` ekler (`lg` öncesindedir); H-tokens `A0S` `id`, `backup_token` ekler (percent-encode edilmiş baytlar); H-login `A0Q` `login`, `type` ekler (yalnızca kimlik enum'u null değilse); H-keys `NrP.A00` key bundle'ı ekler (5.4; hata `e2e keys not available` loglar, istek yine de gönderilir); H-extras `Nw7.A06` her extra girdisini percent-encode edilmiş olarak ekler, en son uygulanır, yinelenenlerin üzerine yazar.

### 5.2 Order and extras per endpoint
| Endpoint | Bridge düzeyinde sıra | Extra anahtarlar (facade) | Tier |
|----------|--------------------|----------------------|------|
| `/v2/exist` | H-phone, `lg`, H-ids, H-tokens, `foa_backup_token`*, `client_capabilities`*, `advertising_id`*, H-login, H-keys, H-extras | `token`, `context`*, `tmobile_exp`*, `mistyped`, `offline_ab`*, `client_metrics`, `read_phone_permission_granted`*, `sim_state`*, `sim_status`*, `nta_registration`*/`nta_nonce`*, `backup_token_error/source`, `feo2_query_status`, `is_foa_fdid_app_installed`, `push_token`*, `device_name`, `network_operator_name`, `sim_operator_name`, `gpia`*, `recaptcha`*, `cred_token`*, `tos_version`*, `entrypoint`*, `old_phone_number`*, `language_selector_*`, cihaz bloğu (5.5) | found |
| `/v2/code` | `cc`,`in`,`lg` (doğrudan), H-ids, H-tokens, `token` (zorunlu), `method` (zorunlu), `context`*, PHONE tipi için: `clicked_education_link`, `manage_call_permission`, `call_log_permission`, `client_start_message`*, `advertising_id`*, H-login, H-keys, H-extras | `mistyped`*, `reason`, `hasav`*, `client_metrics`, `mcc`,`mnc`,`sim_mcc`,`sim_mnc`, `education_screen_displayed`, `prefer_sms_over_flash`, `push_code`*, `sim_status`*, `old_phone_number`*, `feo2_query_status`, `recaptcha`*, `gpia`*, cihaz bloğu | found |
| `/v2/register` | H-phone, `lg`, H-ids, H-tokens, `code` (zorunlu), `auth_response`*, `context`*, `method`*, `advertising_id`*, H-login, H-keys, H-extras | `mistyped`*, `vname`*, `client_metrics`, `entered`, mcc/mnc bloğu, `network_operator_name`, `sim_operator_name`, `has_play_store`, `passkey_login_status`, `old_phone_number`*, `device_ram`, `first_api_level`, `gpia`*, `recaptcha`*, `tos_version`*, `entrypoint`*, `cred_token`*, `security_code`* (`O52.A0s` üzerinden), `reset` / `wipe_token` (`O52.A0r` üzerinden; `reset` yalnızca AB `0x6667` ise) | found |
| `/v2/security` | H-phone3, H-ids, H-tokens, `code`*, `reset`, `wipe_token`*, `advertising_id`*, H-keys, H-extras (H-login yok) | çağıran map'i | found |
| `/v2/consent` (istek) | H-phone, `lg`, H-ids, H-tokens, `dob`* (boş değil), `security_code`*, `advertising_id`*, `context`, `supports_paa`="1"*, H-login, H-keys, H-extras | `tos_version`*, `rc`, `age_lower_bound`*, `entrypoint`*, `cred_token`* | found |
| `/v2/consent` (sonuç) | yukarıdaki gibi, `context`, `consent_id`, `consent_decision`, `consent_version` (ondalık), `security_code`*, `advertising_id`* ile | yukarıdaki gibi | found |
| `/v2/autoconf` | H-phone3, H-ids, H-tokens, `consent`, `client_capabilities` (zorunlu), H-keys, H-extras | yok | found |
| `/v2/autoconf_verifier` | H-phone3, H-ids, H-tokens, `encrypted_verifier_data`, H-keys | yok | found |
| `/v2/challenge` | H-phone3, H-ids (H-tokens yok), H-keys, H-extras | en fazla 4 ad/değer çifti (adlar izlenmedi), `rc`, `entrypoint`* | found / unknown (çift adları) |
| `/v2/passkey_auth` | `lg`, H-ids, `context`, H-keys (cc/in/id/backup_token yok) | `credential` | found |
| `/v2/wfs` | H-phone3, H-ids, H-tokens, H-keys, H-extras | yok | found |
| `/v2/reg_onboard_abprop` | H-phone3, H-ids (H-tokens yok), H-keys, H-extras | `rc`, `ab_hash`*, `entrypoint`* | found |
| `/v2/device_logout_send` / `_fetch` | H-phone3, H-ids, H-tokens, `token`, `advertising_id`*, H-keys, H-extras | fetch: `mistyped`, `reason` | found |
| `/v2/client_log` | `cc`*, `in`*, `lg`, H-ids, H-tokens, H-keys, `current_screen`, `previous_screen`, `action_taken` | `action_taken` | found |
| `/v2/pre_pn_client_log` | `lg`, `lc`, `expid`, `access_session_id`, `current_screen`, `previous_screen`, `action_taken`, `event_name`* (cc/in, fdid, id, key bundle yok) | `event_name` | found |
| `/v2/invite_preview` (GET) | query `type`, `code` (pref `invite_code_from_referrer`), `expid`* (Base64url UUID, yalnızca `X/NpY`'den) | | found |

### 5.3 Core parameters
| Ad | Tip / kodlama | Mandatory | Kaynak / türetme | Tier |
|------|-----------------|-----------|---------------------|------|
| `cc` | string | evet (contact-point kimliği için değil) | numara girişinden `Nf2.A00` | found |
| `in` | string, ulusal numara | evet (aynı kural) | `Nf2.A01`; ayrıca `token` girdisi | found |
| `lg` | string | evet | `O52.A0I` ▶ `0Es.A0C()` uygulama dili, regex ile doğrulanmış | found |
| `lc` | string | evet | `O52.A0J` ▶ `0Es.A0B()` `Locale.getCountry()`, geçersiz ▶ `ZZ` | found |
| `fdid` | UUID metni | evet (pre_pn log için değil) | `X/1d3` üzerinden pref `phoneid_id` (ilk okumada rastgele UUID) | found |
| `fid` (extra) | `phoneyid_id` + `\|` + zaman damgası | nesne varsa | `X/Jar.B46()`, pref'ler `phoneyid_id`, `phoneyid_timestamp` | found |
| `expid` | UUID ▶ 16 B big-endian ▶ Base64url | evet | pref `perf_device_id`: `UUID.nameUUIDFromBytes(ANDROID_ID)`, yoksa rastgele (`X/0x8.A03`); kalıcı, istek başına değil | found |
| `access_session_id` | UUID ▶ Base64url | yalnızca null değilse | `X/0v5.A02()` rastgele UUID, `resetSessionId` ile sıfırlanır | found |
| `id` | bayt, percent-encode | H-tokens olan yerlerde | `rc2` dosyasında (`getFilesDir()`) numara başına 20 baytlık kurtarma token'ı, AES ile sarılı; `00P.A0I()` (`KeyGenerator` 160 bit), `O52.A0x` ile üretilir | found |
| `backup_token` | bayt, percent-encode | H-tokens olan yerlerde | pref'ler `0DE.A0u()`; yoksa 20 B üretilir, `0DE.A0p` ile saklanır | found |
| `foa_backup_token` | percent bayt | exist, null değilse | repository katmanı; kaynak sınıf unknown | found / unknown |
| `client_capabilities` | Base64url bayt | exist*, autoconf (zorunlu) | FeO2 sağlayıcısı `X/Nv5.A01`; opak blob | found / unknown (yapı) |
| `client_start_message` | Base64url bayt | code, method `autoconf` | `Nv5.A03(serverStartMessage)`; opak | found |
| `auth_response` | Base64url bayt | register, autoconf verify | `Nv5.A02(authChallenge)`; opak | found |
| `encrypted_verifier_data` | Base64url bayt | autoconf_verifier | `$verifier` blob'u; köken unknown | found / unknown |
| `advertising_id` | string | isteğe bağlı | `O52.A0t`: `NKR.A00` ise alternatif sağlayıcı, aksi halde `cc` bölgesi `eu` olmadıkça GAID (o zaman atlanır) | found |
| `login`, `type` | string, int (`N3i`: PHONE 0, WA_TWO_FA_CONTACT_POINT 1) | isteğe bağlı | `$twoFaLoginKey`, `$userType` | found |
| `token` | HMAC-SHA1'in Base64 NO_WRAP'ı | code (zorunlu), exist (extra'lar), device_logout_* | bölüm 8.4 | found |
| `method` | string | code zorunlu, register isteğe bağlı | code: `sms`, `voice`, `flash`, `wa_old`, `autoconf`, `email_otp`, `send_sms`, `acc_tr`; register: `email_otp`, `send_sms`, `password`, `silent_auth`, `recaptcha`, `oauth_email`, `voice`, `flash`, `sms`, `passkey`, `discoverable_credential`, `acc_tr`, `silent_auth_ts_43`, `autoconf` | found |
| `context` | string | koşullu | `invite_registration` (pref `server_invite_otp`, register'da AB `0x5100`), `unban_registration` (pref `unban_otp`, bayrak `NKR.A02`), `web_registration` (pref `web_registration_otp`, AB `0x4c20`), `poll_2fa`, `sim_binding` (`O52.A0d`); `ban_appeal` yalnızca `BanAppealExistRequester`'dan; consent / passkey kendi değerlerini geçirir | found |
| `code` | string | register zorunlu | OTP rakamları; `password` için şifrelenmiş parola (`O52.A0L`; şifre unknown); flash: arayan numaranın rakamları; silent_auth: son `Location`'ın Base64'ü | found / unknown (şifre) |
| `reset`, `wipe_token`, `security_code` | string'ler / percent bayt | 2FA yolları | sunucunun verdiği `wipe_token`; PIN | found |
| `dob`, `supports_paa`, `consent_id`, `consent_decision`, `consent_version`, `age_lower_bound` | string / ondalık | consent | UI; `dob` biçimi unknown | found |
| `clicked_education_link`, `manage_call_permission`, `call_log_permission` | `true` / `false` | code, yalnızca PHONE | flash UI ve izin durumu (int 2 atlanır) | found |
| `credential` | passkey assertion string'i | passkey_auth | `O52.A0q`; biçim unknown | found / unknown |
| `current_screen`, `previous_screen`, `action_taken`, `event_name` | string | log endpoint'leri | funnel logger | found |

### 5.4 Signal key bundle (`NrP.A00`, appended wherever H-keys applies)

Tüm değerler açık materyal artı bir imzadır; hiçbir özel anahtar ve hiçbir tek kullanımlık prekey yüklenmez.

| Param | Kodlama | Kaynak | Koşul | Tier |
|-------|----------|--------|-----------|------|
| `authkey` | Base64url | `18W.A0E()` AuthKeyStore istemci statik anahtar çifti bileşeni (`18W.A0H()` ile aynı baytlar): chatd Noise statik açık anahtarı | her zaman (yoksa `AuthKeyStore/failed to get client static key pair` fırlatır) | found / inferred (rol) |
| `e_ident` | Base64url | `0c1.A0q()` libsignal kimlik açık anahtarı, Curve25519, 32 bayt | her zaman | found |
| `e_keytype` | `{0x05}`'in Base64url'ü (wire `BQ`) | sabit `EJD` | her zaman | found |
| `e_regid` | Base64url | `0c1.A0r()` registration id, 4 bayt | her zaman | found |
| `e_skey_id` / `e_skey_val` / `e_skey_sig` | Base64url | `0c1.A0X()` imzalı prekey (`Dut.A01/A00/A02`): 3 baytlık id, 32 baytlık açık anahtar, XEdDSA imzası (64 bayt); null imza bundle'ı iptal eder (`signedPreKey signature is null`) | her zaman | found; algoritma native adlardan `inferred` |
| `e_pq_last_resort_id` / `_val` / `_sig` | Base64url | `EJD.A00()` post-quantum last-resort prekey (`0fL`'den `NhT`) | AB `0x859e` açık ve üçü de mevcut | found / inferred (semantik) |

Aynı materyalin yerel depolaması: `axolotl.db` (`identities`, `signed_prekeys`, `prekeys`, `kyber_prekeys`, 2.26.36.1'e göre, yeniden kontrol edilmedi), bkz. [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md).

### 5.5 Device, SIM and environment extras (`X/O52`)
| Param | Değer / türetme | Kapı | Endpoint'ler | Tier |
|-------|--------------------|------|-----------|------|
| `mistyped` | pref `RegisterPhone.mistyped_state` | null değil | exist, code, register, fetch | found |
| `client_metrics` | JSON `{"attempts":N,"app_campaign_download_source":S?}` (`X/NYG.A02`); `offline_ab` JSON'unda `was_activated_from_stub` | her zaman | exist, code, register, security | found |
| `mcc`, `mnc`, `sim_mcc`, `sim_mnc` | `TelephonyManager` operatör string'leri, mnc `%03d`, varsayılan `000` | telephony | code, register | found |
| `network_operator_name`, `sim_operator_name`, `device_name` (`Build.DEVICE`), `has_play_store` | string'ler / bool | her zaman | exist, register | found |
| `read_phone_permission_granted`, `sim_state` | `"1"`, `getSimState()` | `READ_PHONE_STATE` verilmiş | exist | found |
| `sim_status` | pref `pref_cached_sim_status`, yoksa `not sent` | | exist, code, register | found |
| `simnum`, `hasinrc`, `pid`, `rc`, `network_radio_type` | cihaz numarasının okunabilir olup olmadığı `"1"`/`"0"` (numara gönderilmez); `rc2` dosyasının var olup olmadığı; `Process.myPid()`; release-channel enum'u; ağ tipi int | her zaman | exist, code, register, security | found |
| `sim_type`, `airplane_mode_type`, `cellular_strength`, `roaming_type` | int string'ler | AB `0x1153` (strength: API >= 28) | exist, code, register | found |
| çalışma zamanında obfuscate edilmiş `Settings.Global` param'ı | adı çalışma zamanında çözülen bir global ayarın ondalığı | AB `0x1f3f` | exist, code, register | found / unknown (ad) |
| `device_ram`, `first_api_level` | GiB `DecimalFormat("#.##")`; ilk API seviyesi | her zaman | exist, code, register, security | found |
| `entrypoint`, `tos_version`, `rc` | `create_paa` / `suma`; ToS kabul edildiyse `"5"`; release channel | koşullu | çeşitli | found |
| `push_token`, `push_code` | pref `c2dm_reg_id` (FCM); pref `registration_push_notif_code` | boş değil | exist; code | found |
| `gpia` | bütünlük token'ı (`X/NpW`, kullanım-durumu enum'u `N4U`) | AB `0xea9` | exist, code, register, security | found / inferred (Play Integrity) |
| `cred_token` | `cc\|\|in` anahtarlı kimlik bilgisi deposu `O1n` | AB `0x63dd` | exist, code, register, security, consent | found |
| `recaptcha` | `VoipRecaptchaClientHandler`'dan token | boş değil | exist, code, register | found |
| `old_phone_number` | önceki `cc\|\|in` (numara değiştirme) | bayrak | exist, code, register | found |
| `backup_token_error`, `backup_token_source`, `feo2_query_status`, `is_foa_fdid_app_installed`, `tmobile_exp`, `offline_ab`, `nta_registration`, `nta_nonce`, `language_selector_*` | pref'ler / JSON | koşullu | exist | found |
| `vname` | doğrulanmış-ad sertifikası protobuf'unun Base64url'ü | mevcut (pratikte Business; string'ler her iki ağaçta) | register, security | found |
| native extra'lar | `jvidispatchIOO(7)` sonrası `JniBridge.jvidispatchOOO(0x10)`'dan `Map<String,byte[]>` (`O52.A0W`); anahtarlar unknown | her zaman | exist, code, register, consent, security | found / unknown (anahtarlar) |

İzlenen bir çağrı yeri olmadan `KotlinRegistrationBridge` / `X/O52` içinde bulunan diğer literaller: Business ve co-existence (`coex_products`, `coex_usecase`, `is_eu_smb`, `is_meta_verified`), web ve davet (`web_registration`, `web_registration_otp`, `invite_registration`, `server_invite_otp`, `server_invite_otp_consumed`, `unban_otp`, `unban_registration`), telemetri (`source`, `exist_entrypoint`, `request_source`, `language_selector_time_spent`, `language_selector_clicked_count`) ve anlamı `unknown` olan sahtekârlık / yeniden kurulum literalleri (`rc2`, `jest_e2e`, `suma`, `eu`). 2.26.36.1 envanteri 43 builder param'ı artı telephony map'ini saydı; endpoint başına asgari küme `unknown`dır (yakalama gerekir).

### 5.6 Example request shapes (placeholders only)

```
POST https://v.whatsapp.net/v2/exist            (Tigon, traffic label "registration")
User-Agent: WhatsApp/2.27.2.2 Android/<rel> Device/<mfr>-<model>
Content-Type: application/x-www-form-urlencoded
Authorization: <b64 DER cert chain of the Keystore attestation key>
body:  ENC=<b64url( ephPub32 || AES-GCM(key = X25519(ephPriv, serverStaticPub), plaintext = query) )>&H=<b64url sig over the ENC string>
  plaintext query = cc=<cc>&in=<number>&lg=<lang>&lc=<country>&fdid=<uuid>&expid=<b64url16>&access_session_id=<b64url16>
        &id=<%XX>&backup_token=<%XX>&token=<b64>&authkey=<..>&e_ident=<..>&e_keytype=BQ&e_regid=<..>&e_skey_id=<..>
        &e_skey_val=<..>&e_skey_sig=<..>&<extras>

/v2/code      plaintext: cc, in, lg, lc, fdid, expid, [access_session_id], id, backup_token, token=<b64>, method=<sms|voice|flash|...>, [context], <key bundle>, <extras>
/v2/register  plaintext: cc, in, lg, lc, ..., code=<otp>, [method], [auth_response], <key bundle>, <extras>
/v2/security  plaintext: cc, in, lg, ..., code=<pin> | reset=<mode>&wipe_token=<%XX>
```

---

## 6. Responses per endpoint

### 6.0 Common handling
| Yön | Davranış | Tier |
|--------|-----------|------|
| Kapsayıcı | JSON nesnesi; `status` ve `reason` her çağrıda string'dir (`autoconf*` `reason`'ı `optInt` ile int okur; `reg_onboard_abprop`'ta reason yok) | found |
| `status` değerleri | `/v2/exist` ok, fail (diğer ▶ log `unknown-exist-status`, hata int 17); `/v2/code` sent ▶ YES, attached ▶ YES_WITH_CODE, ok ▶ OK, fail ▶ reason switch, diğer ▶ ERROR_UNSPECIFIED; `/v2/register` ok ▶ 0, fail ▶ reason switch, aksi halde int 2; `/v2/security` ok ▶ `N56.OK`; `/v2/consent` ok ▶ 0; `/v2/challenge` fail 0, ok 1, sent 2; `/v2/autoconf` sent 1, fail 0; `/v2/autoconf_verifier` ok 1, fail 0; `/v2/passkey_auth` ok 1, fail 0; `/v2/wfs` ve `/v2/reg_onboard_abprop` yalnızca ok; `/v2/device_logout_send` sent 1, ok 2, fail+reason 10..14; `/v2/device_logout_fetch` ok 1, fail+reason 10..13; `/v2/invite_preview` ok + boş olmayan `group_subject` | found |
| Bulunmayan string'ler | status `verified` ve anahtar `new_jid` Kotlin köprüsünde oluşmaz (`verified` native parser'da oluşur); hesap id'si `login` (+ `lid`) olarak gelir | found (yokluk) |
| Bekleme birimi | `*_wait` ve `retry_after`, `X/O4x.A02(String,default)` ile ayrıştırılan string'lerdir; `VerifyPhoneNumber.A0X` 1000 ile çarpar (wire üzerinde saniye, `inferred`); ayrıştırma hatası `time-not-int` loglar ve 60000 ms kullanır | found / inferred |
| İç içe nesneler | `version_upgrade` (yalnızca `btn_primary_text` ve `btn_primary_url` ile geçerli; anahtarlar `title`, `body`, `hide_date`) ▶ zorunlu güncelleme diyaloğu (`X/Njw`, `A14`); `custom_block_screen` (`title`, `body`, `btn_primary_text/url`, `btn_secondary_text/url`) ▶ `CustomRegistrationBlockActivity` (`ML3.A07`) | found |
| İhlal bilgisi `X/OBf` | `violation_type`, `violated_policy`, `violation_reason`, itiraz / idv token'ı, kaynak int, `is_eu_smb`; `appeal_token`, `KotlinRegistrationBridge.A0M` içinde `idv_token`, `violation_type`, `violated_policy`, `is_eu_smb`'den oluşturulur (çıktı biçimi unknown) | found / unknown |

### 6.1 `/v2/exist` ▶ `X/Nr5` (ExistResult), parser `A0A`
| Anahtar (tip) | Anlam (bir UI handle'ı vermedikçe inferred) | İstemci tepkisi / pref | Tier |
|------------|-----------------------------------------------|------------------------|------|
| `status`, `reason` | ok / fail + reason (6.6) | fail: `Mz4` `exist: Failure reason:` loglar, ban / sürüm diyaloglarını gösterir | found |
| `login` | contact-point kimliği için hesap id'si | | found |
| `cert` (nesne) | aynı cihaz sertifikası | `same-device-check/has-cert/`, saklanır | found / inferred |
| `first_party_migration_initiated`, `fpm_initiated_cross_platform` (bool) | hesap taşıma bayrakları | `SuccessfulRegistrationStateUtils` | found |
| `is_device_trusted` (bool) | güvenilen cihaz | `pref_is_device_trusted` | found |
| `retry_after`, `sms_wait`, `voice_wait`, `wa_old_wait`, `email_otp_wait`, `send_sms_wait`, `silent_auth_wait`, `flash_wait` | yöntem başına yeniden gönderim beklemeleri | `Nvz` bekleme pref'leri (`pref_<m>_wait_time`), zamanlayıcılar | found |
| `sms_length`, `voice_length`, `wa_old_length`, `email_otp_length` (int) | beklenen kod uzunluğu | `registration_sms_code_length`, `registration_voice_code_length` | found |
| `server_time` (long), `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait` (long), `min_poll` (long) | 2FA sıfırlama / silme zamanlaması | `registration_wipe_*` pref'leri | found |
| `passkey_auth_challenge`, `passkey_credential` | WebAuthn challenge / credential seçenekleri | `PasskeyUseCase` | found |
| `first_dbs_eligible` (bool), `link_choice` (int), `num_visible_dbs_methods` (int) | "başka bir yolla doğrula" sayfası; yeniden kayıt bağlantı seçimi | `pref_num_visible_dbs_methods`, `RegLinkChoiceActivity` | found / inferred |
| `password_eligible` (nullable int), `need_chat_restore_pn_verify` (int) | parola yöntemi; geri yükleme doğrulaması | `pref_password_eligible` | found |
| `flash_type` (int) | flash sürümü V1 / V2 | `pref_flash_type` | found |
| `server_start_message`, `autoconf_type`, `autoconf_cf_type` (int) | autoconf başlangıcı | `pref_server_start_message`, `autoconf_cf_type` | found |
| `email` | maskelenmiş kurtarma e-postası | e-posta-OTP ekranı | found |
| `in_app_ban_appeal` (int) | ==1 uygulama içi ban itirazını açar | `userban` akışı | found / inferred |
| `wa_old_eligible`, `wa_old_device_name`, `email_otp_eligible`, `silent_auth_eligible`, `silent_auth_ts_43_eligible`, `acc_tr_eligible`, `send_sms_eligible` (int'ler) | yöntem başına uygunluk | `O3d` pref'leri (`pref_wa_old_eligible`, `pref_email_otp_eligibility`, `pref_silent_auth_eligible`, ...) | found |
| `carrier_silent_auth_eligible` (int), `silent_auth_uri` | operatör silent auth | `pref_silent_auth_uri` | found |
| `cli_cc`, `cli_prefix`, `cli_match_length` | flash-call arayan-id eşleşme verisi | `pref_cli_*` | found |
| `pending`, `consent_id` (int), `consent_version` (int), `appeal_token`, `age_source`, `jurisdiction` | rıza / yaş kapılaması | `NlO` işleyicisi | found |
| `lid_blocklist` (bool), `lid`, `paa_role` (int), `paa_pending`, `coex_products`, `coex_usecase`, `source_acct` (int) | LID, ebeveyn yönetimli hesap, co-existence | | found |
| `second_factor_methods`, `fallback_methods`, `recommended_method` (diziler), `verify_pn_device` (int) | 2FA yedeği, yöntem sırası, SIM'e bağlı numara | `pref_second_factor_methods`, `pref_recommended_methods`, `pref_verify_pn_device` | found |
| `violation_type`, `violated_policy`, `violation_reason`, `is_eu_smb`, `version_upgrade`, `custom_block_screen` | ban / güncelleme ekranları | | found |

`Mxp.A4r(Nf2, Nr5, int status, long)` içinde işlenen exist status int'i (UI enum'u, `Nok` değil), Business ikizi `X/FOv`; int'ler `found`, adlar dal log tag'lerinden `inferred`: 1 reinstalled (doğrulanmış, ad / home'a atla); 2 `phoneNumberRefusedMessage` (dal yeniden okunmadı); 3, 4 bağlantı / belirtilmemiş hata; 5 `blocked` (S10 + ban itirazı veya reşit olmama ban'ı diyaloğu); 6, 7, 8 numara çok uzun / çok kısa / hatalı biçim; 9 `temporarily-unavailable` (diyalog + `REGISTRATION_RETRY` alarmı); 11 `too-recent` (bekleme ile diyalog + alarm); 12 `old-version` (güncelleme diyaloğu); 14, 15 `bad-token`, `invalid-skey`; 16 `onStatusNeedsTwoFa` (`secondFactorMethodCount=N`, S18 + `VerifyTwoFactorAuth` veya dinamik 2FA); 19, 20 `onStatusNeedsAccountDefenceVerification` akış tipi 2 / 1 (S13 ikinci kod / S14 cihaz onayı); 22 `wamsys initialization fails`; 23, 25 contact string'leri saklanır ve rıza / yaş / birincil-bağlama yönlendirmesi (hangi reason'ın hangisine eşlendiği: unknown); yalnızca Business: `limited-release` diyaloğu.

### 6.2 `/v2/code` ▶ `X/OBg` (RequestCodeResult), parser `A08`
| Anahtar (tip) | Anlam | İstemci tepkisi | Tier |
|------------|---------|-----------------|------|
| `status`, `reason` | enum `X/N3M` (31 değer) | 6.7a | found |
| `login`, `retry_after`, `length` (int), `code` | hesap id'si; bekleme; kod uzunluğu; status `attached` içinde `code` (otomatik doldurma, `YES_WITH_CODE`) | | found |
| `sms_wait`, `voice_wait`, `wa_old_wait`, `flash_wait`, `silent_auth_wait`, `send_sms_wait`, `email_otp_wait` | yöntem başına beklemeler; null veya `"-1"` bekleme, o yöntem token'ını yerel listeden kaldırır (`RequestCodeRepository.A00`) | zamanlayıcılar | found |
| `param`, `cli_filter`, `cli_cc`, `cli_prefix`, `cli_match_length`, `flash_timeout`, `notify_after` | flash eşleşme verisi ve timeout'lar; hatalı-parametre adı | `X/NnQ.A01`, flash V1/V2 | found |
| `wipe_token`, `wipe_wait`, `reset_method`, `wipe_type`, `auth_challenge`, `passkey_auth_challenge`, `passkey_credential`, `aux_attributes`, `image_blob`, `audio_blob` | 2FA silme, challenge materyali, medya blob'ları (kullanım unknown) | | found / unknown |
| `autoconf_type` (int), `email_otp_eligible` (int), `email`, `send_sms_number`, `uri`, `code_list`, `ts_43_cred`, `ts_43_nonce` | autoconf, e-posta OTP, MO-SMS numarası, silent-auth URI'si, hesap-transferi OTP listesi, TS.43 girdileri | | found |
| `first_party_migration_initiated`, `fpm_initiated_cross_platform`, `lid_blocklist`, `lid`, `next_method`, `second_factor_methods`, `fallback_methods`, `recommended_method`, `num_visible_dbs_methods`, `violation_type`, `violated_policy`, `is_eu_smb`, `appeal_token`, `version_upgrade`, `custom_block_screen` | 6.1'deki gibi | | found |

### 6.3 `/v2/register` ▶ `X/NyA` (VerifyCodeResult), parser `A07`
| Anahtar | Anlam | İstemci tepkisi | Tier |
|-----|---------|-----------------|------|
| `status`, `reason`; bayrak `next_method_required` (= fail ve reason `next_method_required`) | sonuç int 0..22 (6.7b) | | found |
| `login`, `lid` | hesap kimliği (telefon JID kullanıcısı ve LID) | `Nwq.A00/A01` (`SuccessfulRegistrationStateUtils/lid-lifecycle source=verify`) | found |
| `cert` | doğrulanmış-ad / aynı cihaz sertifikası | saklanır | found / inferred |
| `sim_binding_warning` (int) | SIM-bağlama uyarısı | `SimBindingWarningActivity` | found / inferred |
| `retry_after`, `guess_wait`, `server_time`, `min_poll`, `wipe_expiry_time`, `wipe_wait`, `wipe_type`, `wipe_token`, `reset_method` | kilitlenme ve 2FA sıfırlama zamanlaması | `registration_wipe_*` | found |
| `security_code_set` (bool), `secure_verifier` (bool), `wa_ac_machine_id`, `password_manager`, `passkey_credential`, `passkey_aaguid` | hesap koruma durumu | | found |
| `autoconf_type`, `sms_length`, `voice_length`, `sms_wait`, `voice_wait`, `flash_wait`, `need_chat_restore_pn_verify`, `edge_routing_info`, `ent_access_token`, `ent_canonical_fbid` | beklemeler, uzunluklar, edge yönlendirme, kurumsal token'lar (son ikisinin kullanımı unknown) | | found / unknown |
| `second_factor_methods`, `fallback_methods`, `is_device_trusted`, `pending`, `consent_id`, `consent_version`, `appeal_token`, `age_source`, `jurisdiction`, `coex_products`, `coex_usecase`, `paa_role`, `paa_pending`, `lid_blocklist`, `first_party_migration_initiated`, `fpm_initiated_cross_platform`, ihlal anahtarları, `version_upgrade`, `custom_block_screen` | yukarıdaki gibi | | found |

### 6.4 `/v2/security` ▶ `X/NVo`, parser `A0B`

Anahtarlar: `status`, `reason`, `login`, `guess_wait`, `server_time`, `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait`, `wipe_expiry_time`, `min_poll`, `security_code_set`, fpm bayrakları, `pending`, `consent_id`, `consent_version`, `appeal_token`, `age_source`, `jurisdiction`, `wa_ac_machine_id`, `passkey_credential`, `lid_blocklist`, `paa_*`, `lid`, `coex_*`, ihlal anahtarları, `version_upgrade`, `custom_block_screen` (`found`). Sonuç enum'u `X/N56`: OK (kararlı ad `verified`) ▶ PIN kabul edildi, register-verified gibi devam; FAIL_INCORRECT, FAIL_MISMATCH, FAIL_TOO_MANY_GUESSES / FAIL_GUESSED_TOO_FAST (`guess_wait`'ten geri sayım), FAIL_RESET_TOO_SOON, FAIL_STALE, FAIL_TEMPORARILY_UNAVAILABLE, FAIL_BLOCKED, FAIL_CONSENT_PENDING, FAIL_CONSENT_PRIMARY_LINKING_ALREADY_REGISTERED, diğer ▶ ERROR_UNSPECIFIED (`found`).

### 6.5 Small endpoints
| Endpoint | Anahtarlar | İstemci tepkisi | Tier |
|----------|------|-----------------|------|
| `/v2/consent` (`NVl`) | `status`, `reason`, `login`, fpm bayrakları, `pending` (literal `parent_verification`), `retry_after`, `consent_id`, `consent_version`, `lid`, `appeal_token`, `age_source`, `jurisdiction`, `paa_link_token`, `lid_blocklist`, `paa_role`, `paa_pending`, `url` (ebeveyn-rızası öneki `https://whatsapp.com/parent_consent/`) | status 0 bekleyen akışı sürdürür | found |
| `/v2/device_logout_fetch` | `status`, `reason` (`not_allowed`, `security_code`, `temporarily_unavailable`, `incorrect`), `login`, fpm bayrakları, `retry_after`, `lid` | ok ▶ cihaz onaylandı, devam | found / inferred |
| `/v2/device_logout_send` | `status` (`sent`, `ok`, `fail`), `reason` (`too_recent`, `not_allowed`, `security_code`, `too_many`, `temporarily_unavailable`), `login`, `retry_after`, `lid` (fpm bayrağı yok) | sent / ok ▶ istemci fetch'i `retry_after` takvimine göre yoklar | found |
| `/v2/autoconf` | `status` (`sent`/`fail`), `reason` (int), `register_start_message`, `attribute_list`, `version_upgrade`, `custom_block_screen` | `AutoconfUseCase/onAutoconfCodeSent` | found |
| `/v2/autoconf_verifier` | `status`, `reason` (int), `version_upgrade`, `custom_block_screen` | pref `pref_autoconf_secure_verifier` | found |
| `/v2/challenge` | `status`, `login`, `challenge`, `retry_after` | recaptcha / e-posta challenge sürer | found |
| `/v2/reg_onboard_abprop` | `status`, `ab_key`, `ab_hash`, `exp_cfg`, `sim_check` (int), `retry_after` (long) | AB verisini kalıcılaştırır; `sim_check==1` ▶ SIM kontrolü (`needSimCheck`) | found |
| `/v2/wfs` | `status`, `login`, `wa_ac_machine_id`, `reason`, `lid` | kodsuz giriş | found / inferred |
| `/v2/passkey_auth` | `status`, `reason` (`temporarily_unavailable` 0, `disabled` 2, aksi halde -1), `credential_create`, `login`, `cred_token` | passkey ile giriş / oluşturma | found |
| `/v2/client_log`, `/v2/pre_pn_client_log` | gövde anahtarları okunmaz; sonuç enum'u success / failure | yok | found |
| `/v2/invite_preview` | `status`=`ok`, `group_subject`, `group_profile_pic_url`; org: `name`, `icon_url` | davet önizlemesi | found |

### 6.6 `reason` vocabulary (`X/Nok`, Business `X/GAu`)

46 girdi (kod 35 kullanılmıyor) artı yanıt `type` anahtarı için `new`=1 / `existing`=2 ikinci map'i. `string = code` (`found`): incorrect 1, blocked 2, length_long 3, length_short 4, format_wrong 5, temporarily_unavailable 6, old_version 7, too_recent 8, too_many 9, next_method 10, too_many_guesses 11, bad_param 12, missing_param 13, provider_timeout 14, provider_unroutable 15, bad_token 16, too_many_all_methods 17, no_routes 18, mismatch 19, guessed_too_fast 20, missing 21, stale 22, security_code 23, invalid_skey 24, biz_not_allowed 25, limited_release 26, old_platform 27, reset_too_soon 28, flash_disabled 29, device_confirm_or_second_code 30, second_code 31, not_allowed 32, ab_server_error 33, code_checkpoint 34, send_sms 36, waiting_for_sms 37, consent 38, consent_underage_block 39, consent_impossible_age 40, consent_parent_block 41, challenge 42, challenge_email_start 43, consent_minor 44, app_store_age 45, consent_parent_linking_ineligible 46, consent_parent_linking_already_registered 47. Map dışındaki reason string'leri: `sms_required`, `next_method_required` (yalnızca `/v2/register`), `disabled` (yalnızca `/v2/passkey_auth`). HTTP düzeyindeki kodlar 3.2'dedir. `Mxp.A4r`'ın UI status int'leri (6.1) ayrı bir enum'dur, `Nok` kodları değildir. Anlamlar adlardan `inferred`dır.

### 6.7 Result mappings and client reactions

**a. `/v2/code` fail reason'ları ▶ `X/N3M`** (`found`): bad_token ERROR_BAD_TOKEN; bad_param ERROR_BAD_PARAMETER; too_recent ERROR_TOO_RECENT; not_allowed ERROR_NOT_ALLOWED; device_confirm_or_second_code ERROR_DEVICE_CONFIRM_OR_SECOND_OTP; challenge ERROR_CHALLENGE; next_method ERROR_NEXT_METHOD; send_sms ERROR_SEND_SMS_TO_WA; old_version ERROR_OLD_VERSION; no_routes ERROR_NO_ROUTES; invalid_skey ERROR_INVALID_SKEY_SIGNATURE; second_code ERROR_SECOND_OTP; blocked ERROR_BLOCKED; too_many_guesses ERROR_TOO_MANY_GUESSES; security_code SECURITY_CODE; too_many_all_methods ERROR_TOO_MANY_ALL_METHODS; limited_release ERROR_LIMITED_RELEASE; too_many ERROR_TOO_MANY; waiting_for_sms ERROR_WAITING_FOR_SMS; flash_disabled ERROR_FLASH_CALL_DISABLED; missing_param ERROR_MISSING_PARAMETER; temporarily_unavailable ERROR_TEMPORARILY_UNAVAILABLE; provider_unroutable ERROR_PROVIDER_UNROUTABLE; provider_timeout ERROR_PROVIDER_TIMEOUT; format_wrong ERROR_FORMAT_WRONG; diğer ERROR_UNSPECIFIED. İşleyici `VerifyPhoneNumber.A4t(OBg, method)`:

Bu sonuçlara istemci tepkileri (diyaloglar, `retry_after`'dan geri sayımlar, yöntem yedekleri, 2FA / hesap-savunması / ban ekranları; işleyici `VerifyPhoneNumber.A4t(OBg, method)`) 10.1'de belirtiye göre tablolanmıştır.

**b. `/v2/register` fail reason'ları ▶ sonuç int'i (`X/NnM`, işleyici `VerifyPhoneNumber.A4s`)** (`found`): 0 OK; 1 init-failed; 2 ERROR_UNSPECIFIED; 3 CONNECTIVITY; 4 mismatch; 5 too_many_guesses; 6 guessed_too_fast; 7 missing; 8 stale; 9 temporarily_unavailable; 10 blocked; 11 security_code; 12 limited_release; 13 device_confirm_or_second_code; 14 second_code; 15 not_allowed; 16 consent; 17 format_wrong; 18 consent_parent_linking_already_registered; 19 incorrect; 20 reset_too_soon; 21 challenge (recaptcha); 22 sms_required.

İşleyici `VerifyPhoneNumber.A4s`: 0, `login`, `lid`, `type`, fpm bayraklarını ve ihlal bilgisini `A10`'a (ad / kullanıcı adı aşamasına yönlendirme) verir; 21 bir recaptcha token'ından sonra çağrıyı tekrarlar; 16, 18 ve itiraz token'lı 10 rıza / itiraz işleyicisi `NlO.A01`'e gider; 22 bir SMS OTP ister; bayrak `next_method_required` `fallback_methods`'un sonraki token'ını seçer; 11 2FA başlatır (`second_factor_methods`, `is_device_trusted` saklanır); 13 ve 14 `DeviceConfirmationRegistrationActivity`'yi açar; diğer sonuçlar yöntem başına hata işleyicileri kullanır (mismatch varsayılan bekleme 60000 ms). `found`.

**c. `/v2/exist` fail reason'ları ▶ int (`KotlinRegistrationBridge.A05`, domain `X/NGQ`)** (`found`): 1 incorrect, 2 blocked, 3 length_long, 4 length_short, 5 format_wrong, 6 temporarily_unavailable, 7 old_version, 8 bad_token, 9 invalid_skey, 10 security_code, 11 limited_release, 12 biz_not_allowed, 13 not_allowed, 14 device_confirm_or_second_code, 15 second_code, 16 consent, 17 UNKNOWN_REASON (varsayılan), 18 consent_parent_linking_already_registered.

**d. `/v2/consent` reason ▶ status (`X/NGP`)** (`found`): incorrect 5, blocked 6, mismatch 7, too_many_guesses 8, guessed_too_fast 9, temporarily_unavailable 10, security_code 11, consent 12, consent_underage_block 14, consent_impossible_age 15, consent_parent_block 16, old_version 17, consent_minor 18 (`supports_paa` ayarlıysa REQUIRES_PAA, değilse 14), consent_parent_linking_ineligible 19, `_already_registered` 20, bad_param / missing_param 4, diğer 2; 13 (YOUTH_REQUIRED) hiç üretilmez.

**e. Diğer**: `/v2/exist` ok ▶ `processExistResult` status 1 uygunluk pref'lerini doldurur; bir `pending` string'i ▶ "pendingFor"; boş olmayan itiraz token'lı register / consent ▶ `NlO`.

### 6.8 Consent, age gate and ban payloads

`found` (semantik inferred): `/v2/consent` parser'ı `A0V` `consent_id`, `consent_version`, `age_source`, `parent_verification`, `jurisdiction`, `paa_link_token` okur; istek `consent`, `consent_decision`, `consent_id`, `consent_version`, `dob`, `supports_paa` taşır. `/v2/register` enum'undaki yaş reason'ları: `consent`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `consent_minor`, `app_store_age`, `consent_parent_linking_ineligible`, `consent_parent_linking_already_registered`. Ebeveyn bağlantılı hesap alanları `paa_role`, `paa_pending`, `paa_link_token`, `create_paa`, `supports_paa` ("PAA" açılımı unknown; ekran `RegisterAsDependentActivity`, 2.26.36.1). Yaş `w:mex` operasyonları 14.2'de. Ban / blok payload'ları: `violation_type`, `violated_policy`, `violation_reason`, `appeal_token`, `in_app_ban_appeal`, `custom_block_screen`, `version_upgrade` (blok ekranı `CustomRegistrationBlockActivity`; durum makinesi [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) içinde). Kayıttan sonra genç tarafı ve sponsor tarafı rıza: [WA_TEEN_ACCOUNTS.md](WA_TEEN_ACCOUNTS.md).

---
## 7. Verification methods

`method`, `/v2/code` ve `/v2/register` içindeki wire token'ıdır ve yerel bekleme map'lerinin anahtarıdır. Token yardımcıları `X/MJY.A1V..A1a` (sms, flash, voice, wa_old, send_sms, email_otp); `VerifyCodeRepository.A00`, `/v2/register` `method`'unu 13 literalli bir switch'ten geçirir (`wa_old` içinde değildir; `wa_old` için `method`'un atlanıp atlanmadığı `inferred`). Sunucu tarafı teslim davranışı parametre adlarından `inferred`dır.

### 7.1 Method inventory
| Token | Teslim kanalı | İstek | Doğrulama | İstemci tarafı çıkarma | Tier |
|-------|------------------|---------|--------|------------------------|------|
| `sms` | SIM numarasına SMS | `/v2/code method=sms` | `/v2/register method=sms code=<6 digits>` | Play SMS Retriever alıcısı (`X/OEK`, `X/NnN`) veya eski `SMS_RECEIVED` alıcısı (`X/MLi`); mesaj uygulama adı artı iki 3 haneli grup deseniyle eşleştirilir, kod = grup1+grup2; uygulama ölüyken `SMSRetrieverAppInactiveReceiver` | found |
| `voice` | kodu okuyan otomatik arama | `/v2/code method=voice` | `/v2/register method=voice code=` | yok; kullanıcı rakamları yazar (uzunluk pref'i `registration_voice_code_length`); isteğe bağlı reCAPTCHA ön adımı (`VoipRecaptchaClientHandler`) | found |
| `flash` | sessiz gelen arama; arayan numara kodu taşır | `/v2/code method=flash` + flash boolean'ları; yanıt `cli_filter`, `cli_cc`, `cli_prefix`, `cli_match_length`, `flash_timeout` | `/v2/register method=flash code=<digits from caller number>` | V1: `PHONE_STATE` alıcısı `X/OEL` + arama-kaydı gözlemcisi `X/MLr`, eşleştirici `X/NnQ.A01(num, filter)`; V2: Play cevapsız-arama retriever'ı (`X/Ns1`, `IncomingCallRetrieverRequest(cli_cc, cli_prefix, digit range x cli_match_length)`, kullanıcı rızası) | found; "kod = arayan numaranın sondaki rakamları" inferred |
| `wa_old` | zaten kayıtlı eski telefonda gösterilen kod | `/v2/code method=wa_old`; eski cihaz MEX `GetWaOldResponse` ile alır (`X/K3x`, doc_id `25784374561179853`, `assets/whatsapp-android-mex_client_persist_ids.json` içinde) | `/v2/register code=<typed>` (wire `method` atlanır: inferred) | kullanıcı kodu eski telefonda okur | found / inferred |
| `email_otp` | kurtarma e-postasına gönderilen OTP (exist `email`'den maskelenmiş adres) | `/v2/code method=email_otp` (yanıt `email_otp_wait`) | `/v2/register method=email_otp code=` veya `VerifyEmail`'e deep link | Google ID token'ı ile isteğe bağlı otomatik doğrulama (`EmailVerificationUtils`, `GET_ACCOUNTS`) | found |
| `oauth_email` | maskelenmiş e-posta için Google ID token'ı, kod yok | token istemci tarafında | `/v2/register method=oauth_email` ve/veya `/v2/challenge` alanı `oauth_token` | `GoogleIdTokenUtils` (Credential Manager) | found |
| `send_sms` | kullanıcının bir WhatsApp numarasına gönderdiği mobile-originated SMS | `/v2/code method=send_sms` (yanıt `send_sms_number`, `code`, `send_sms_wait`) | `/v2/register method=send_sms code=""` (istemci yoklar) | yok; `SendSmsToWa` SMS'i oluşturur (`sms_body` = yerelleştirilmiş metin + SHA-1 hex digest, girdiler unknown); `SEND_SMS` izni ▶ uygulama içi gönderim, aksi halde `ACTION_SENDTO smsto:` | found |
| `silent_auth` | hücresel üzerinden operatör yönlendirme kontrolü, kullanıcı kodu yok | `/v2/code method=silent_auth` (yanıt `uri`, `silent_auth_wait`) | `/v2/register method=silent_auth code=<Base64 of final Location>` | bağlı bir hücresel `Network` üzerinden `SilentAuthProcessCellularBinding` + `VerifySilentAuthRepository`; string'ler `ipification` operatör API'sine atıfta bulunur | found |
| `silent_auth_ts_43` | SIM operatöründen TS.43 dijital kimlik bilgisi | `/v2/code` yanıtı `ts_43_cred`, `ts_43_nonce` | `/v2/register method=silent_auth_ts_43` ile `vp_token` | Credential Manager (`requestTs43Credential`, `extractVpToken`) | found (param adı inferred) |
| `acc_tr` | telefondan telefona hesap transferi | `/v2/code method=acc_tr` (yanıt `code_list`) | `/v2/register method=acc_tr`, her 5000 ms yoklanır; eski cihaz MEX `RegAccountTransferVerifyTokenMutation` ile onaylar (doc_id `7580940708621318`) | `AccountTransferManager` | found (deneme sınırı unknown) |
| `passkey` | `passkey_auth_challenge`'a karşı WebAuthn assertion | exist / code yanıtı challenge'ı taşır | `/v2/register method=passkey` (+ `passkey_login_status`) | Credential Manager, `PasskeyUseCase` / `PasskeyVerifier` | found |
| `discoverable_credential` | resident passkey, numara yazmadan giriş | `/v2/passkey_auth` (`credential`) | `/v2/register method=discoverable_credential` | `PasskeyUseCase.verifyChallengeDiscoverableCred` | found |
| `password` | hesap parolası (yeniden kayıt kapısı) | yok | `/v2/register method=password code=<encrypted password>` (sunucu anahtarı alımı `O52.A0L`; şifre unknown) | `VerifyCodeUseCase` | found / unknown (şifre) |
| `recaptcha` | challenge sinyali, OTP değil | | param `recaptcha` (token); sonuç int 21 çağrıyı tekrarlar | `VoipRecaptchaClientHandler.A07` | found |
| `autoconf` | sunucu başlatmalı silent assertion (FeO2) | `/v2/autoconf` ▶ `/v2/autoconf_verifier` | `/v2/register method=autoconf auth_response=` | `X/Nv5` tipli sözleşme (Query / Authenticate / Start) | found |
| push ile teslim | FCM veri mesajı tipi `RegistrationVerification`, anahtar `registration_code` | exist `push_token` gönderir (pref `c2dm_reg_id`) | `/v2/code`'da `push_code` olarak yansıtılır; kendi method token'ı yok | `X/OYW.BMd`, pref `registration_push_notif_code`, `GcmListenerService` | found |
| 2FA PIN | kullanıcının belirlediği altı haneli PIN | sıfırlama postası için contact-point modu `type=1` + `login` | `/v2/security code=` veya `/v2/register security_code=` | `VerifyTwoFactorAuth` | found |

2.26.41.6 sunucu güdümlü sayfa (`RequestServerDrivenOtpCodeBottomSheetFragment`) `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `password`, `passkey`, `send_sms` listeler; `second_factor_methods` ayrıca `twofac_pin`, `oauth_email`, `wipe_full`, `wipe_offline` taşır ([WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6). 2.27.2.2'nin bölüm 7.1'in ötesinde bir yöntem ekleyip eklemediği kapsamlı biçimde kontrol edilmedi (`unknown`).

### 7.2 Gating, eligibility and ordering

- Uygunluk `/v2/exist`'ten gelir (`*_eligible`, `*_wait`, `*_length`, `flash_type`, `recommended_method`, `fallback_methods`, `second_factor_methods`, `num_visible_dbs_methods`); pref'ler `X/O3d` ve `X/Nvz` içinde. Sunucu sırası `pref_reg_methods_order` içinde saklanır ve `NlX.A01` tarafından ilk-uygun olarak tüketilir; liste başarıda temizlenir (`Nwq.A02`). `found`; sunucu tarafı kapılama mantığı `inferred`.
- Null veya `"-1"` olan yöntem başına bekleme, o token'ı saklanan sıralı listeden kaldırır (`silent_auth` değil); devre dışı bayrağı değildir (`RequestCodeRepository.A00`).
- Sunucunun zorladığı sonraki adım: `next_method`, `next_method_required` (code ve register yanıtları); hatadan sonra istemci yedekleri `flash_disabled`, `sms_required` ile yönlendirilir (reason'lardan `inferred`).
- "Başka bir yolla doğrula": `RequestServerDrivenOtpCodeBottomSheetFragment` (extra'lar `EXTRA_*_RETRY_TIME`, `EXTRA_SHOULD_ENABLE_PASSKEY_FALLBACK`, ...) ve `Dynamic2faMethodSelectionBottomSheet` (yöntemler `sms`, `voice`, `flash`, `email_otp`).
- Yöntem seçimini şekillendiren istek alanları: `method`, `context`, `token`, `clicked_education_link`, `manage_call_permission`, `call_log_permission`, `client_start_message`, `advertising_id`, `prefer_sms_over_flash`, `education_screen_displayed`.
- Yöntem seçimi AB id'leri (ondalık / hex; adlar `inferred`, varsayılanlar ve sunulan değerler unknown): 21677 `0x54ad` her zaman SMS Retriever kullan; 11185 `0x2bb1` / 11186 `0x2bb2` retriever yeniden başlatma / öldürmeden sonra tutma; 21865 `0x5569` retriever-inactive bildirimi; 18099 `0x46b3` flash V2; 8940 `0x22ec` flash ilerleme çubuğu; 20356 `0x4f84` flash ekranında verify-another-way'i gizle; 16081 `0x3ed1` chat-restore IQ'da flash; 41786 `0xa33a` flash ▶ voice yedek eşikleri; 17445 `0x4425` MO-SMS kaydı; 20250 `0x4f1a` sayfada MO-SMS; 26036 `0x65b4` send_sms bekleme düzeltmesi; 6320 `0x18b0` silent auth hücreseli zorla; 16295 `0x3fa7` hücresel kapalıyken silent auth atla; 22056 `0x5628` TS.43; 18562 `0x4882` / 22103 `0x5657` sayfada silent auth; 25453 `0x636d` numara girişinde yüksek öncelikli silent auth; 9810 `0x2652` silent-auth doğrulama ekranını kaldır; 11092 `0x2b54` e-postayı otomatik doğrula; 17577 `0x44a9` yeni ID-token akışı; 19488 `0x4c20` web OTP otomatik doğrulama; 20736 `0x5100` davet OTP otomatik doğrulama; 16591 `0x40cf` erken passkey istemci kontrolü; 25565 `0x63dd` discoverable-credential devre dışı (aynı zamanda `cred_token` kapısı; tek bayrak mı iki mi `unknown`); 5732 `0x1664` kayıt öncesi 2FA yeniden tasarımı; 26215 `0x6667` security endpoint'i için `/v2/register` kullan; 24763 `0x60bb` chatd öncesi kayıt için WAMSYS'i atla; 11505 `0x2cf1` / 23390 `0x5b5e` hesap transferi; 13141 `0x3355` geri yüklemeden önce ikinci PN doğrulaması; 18968 `0x4a18` arka plandayken doğrula; 12965 `0x32a5` kayıt için obfuscate edilmiş donanım parmak izi. Değerler `/v2/reg_onboard_abprop` üzerinden sunulur (`ab_key`, `ab_hash`, `exp_cfg`). Bkz. [WA_AB_PROPS.md](WA_AB_PROPS.md).

### 7.3 Non-HTTP verification channel (`verify_pn` IQ)

`found`: chat bağlantısı üzerinden `<iq xmlns="urn:xmpp:whatsapp:account" type="set"><verify_pn><method>{sms|voice|flash}</method><lg/><lc/></verify_pn></iq>` (`MessageClient`; kimlik doğrulama öncesi chatd Noise transportu izlenmedi), timeout kodu `0x1bc`; `code_verification_mode` 4 / 5 (yedekten geri yükleme, chat-transfer ikinci doğrulaması) için ve `useEmailPNOtpIq` iken kullanılır. Yanıt çocukları `sms_wait_time`, `voice_wait_time`, `flash_wait_time`, `cli_filter`, `flash_timeout`; hatalar `IQErrorPNOTPTooMany`, `IQErrorPNOTPTooRecent`. Doğrulama: `type="get"` `<verify_pn><code>..</code>`, yanıt `code_match`, `guess_wait_time`; hatalar `IQErrorPNOTPStale`. İlgili IQ'lar: `confirm_email` (`context` onboarding / settings), hesap `<2fa>` get (`TwoFactorXmppMethods`).

### 7.4 2FA, passkey, account defence, account move
| Konu | Davranış | Tier |
|-------|-----------|------|
| 2FA (kayıt kilidi) | code / register / exist üzerinde reason `security_code` ▶ `VerifyTwoFactorAuth`; `/v2/security` `code`; PIN'i unuttum sıfırlaması `wipe_wait` sonrası `reset` + `wipe_token` kullanır (`wipe_type` offline / full, `reset_method`); pref'ler `registration_wipe_*`; güvenilen cihaz onay kutusu pref'leri; `second_factor_methods` ile dinamik 2FA (`N6H` değerleri `twofac_pin`, `password`, `email_otp`, `oauth_email`, `sms`, `voice`, `flash`, `wipe_full`, `wipe_offline`) | found |
| Hesap savunması (hesap taşıma) | başka bir telefonda aktif olan bir numarayı kaydetme: reason'lar `device_confirm_or_second_code` / `second_code` ▶ `DeviceConfirmationRegistrationActivity`: yol A `/v2/device_logout_send` (`token`; log tag'i `device_confirm_send`, sınıf `X/OhH`) sonra `/v2/device_logout_fetch` yoklama, eski telefonda bir bildirim belirir; yol B `/v2/code` üzerinden başka bir kanaldan ikinci kod, aynı `code` / `security_code` alanı ile gönderilir (özel param yok, `inferred`); yerel pref'ler `AccountDefenceLocalDataRepository_prefs`; eski telefon ekranları `OldDeviceMoveAccountNoticeActivity` (extra `server_token`), `OldDeviceMoveAccountConfirmationDialogFragment`, `OldDeviceSecureAccountActivity`, `OldDeviceSecureAccount2FaActivity` | found; wire gövdeleri inferred |
| `/v2/exist` içindeki hesap öncesi bilgi | `email` (maskelenmiş kurtarma e-postası), `wa_old_device_name`, `wa_old_eligible`; uygunluk kuralı sunucu tarafındadır; `possible_migration` (eski araştırmada anılır) 2.27.2.2'de tam string eşleşmesi vermez | found / unknown |
| İlgili transfer yolları | `AccountTransferManager` (`RegAccountTransferVerifyTokenMutation`, bayrakla kapılanmış `acc_tr_eligible`), `AccountTransferReceiver` (`START_ACCOUNT_EXPORT`, güvenli keyguard gerektirir), tüketici ve Business kurulumları arasında doğrudan taşıma sağlayıcıları; `RegAccountTransferRequestCodeMutation` (2.26.36.1 notlarında anılır) 2.27.2.2'de bulunamadı | found |
| Passkey | giriş: exist `passkey_auth_challenge` / `passkey_credential`; aşama pref'i `passkey_login_stage`, `N5U` ile `passkey_login_status`'a eşlenir (`not_attempted`, `no_credentials`, `success`, `cancel`, `error`); kayıttan sonra oluşturma upsell'i (11.5) | found |
| E-posta challenge | `/v2/challenge` `challenge_type` `email_enter` / `email_verify`; ekranlar `RegisterEmail`, `VerifyEmail` (state 39 / 40) | found |

### 7.5 Timers, limits, permissions
| Öğe | Değer | Tier |
|------|-------|------|
| Yeniden gönderim bitiş-zamanı pref'leri | `X/O1p` üzerinden dosya `registration.verifyphone.VerifyPhoneNumber` (`saveRequestCodeRetryTime`); bekleme pref'leri `pref_<method>_wait_time` (`X/Nvz`); intent extra'ları `sms_retry_time`, `voice_retry_time`, `flash_retry_time`, `wa_old_retry_time`, `email_otp_retry_time`, `send_sms_retry_time` | found |
| Zamanlayıcı motoru | `VerifyPhoneNumber/updateRequestCodeTimers`; yeniden tick 5000 ms veya 1500 ms; yenileme broadcast'i `com.whatsapp.verifynumber.timer_refresh`; alarm `com.whatsapp.alarm.REGISTRATION_RETRY` | found |
| Deneme geçmişi | `pref_code_request_attempts` içinde `X/NxZ` JSON `{m,t}`; `VerifyPhoneNumber.A0W` içinde sabitler 172800000 (48 sa), 7200000, 900000 ms (amaç inferred) | found / inferred |
| 2FA kilitlenmesi | `/v2/security` üzerinde `guess_wait`; pref'ler `code_retry_time`, `cooldown_message_is_too_many`; silme pref'leri | found |
| Sunucu limitleri (günlük sınırlar, merdivenler) | istemcide yok | unknown |
| İzinler (tüketici manifest'i) | `RECEIVE_SMS` (yalnızca eski alıcı için çalışma zamanında istenir), `SEND_SMS`, `READ_PHONE_STATE`, `READ_PHONE_NUMBERS`, `READ_BASIC_PHONE_STATE`, `READ_CALL_LOG`, `ANSWER_PHONE_CALLS`, `CALL_PHONE`, `MANAGE_OWN_CALLS`, `GET_ACCOUNTS`, `POST_NOTIFICATIONS`; alıcılar `SMSRetrieverAppInactiveReceiver` (exported, GMS `SEND` izniyle korunur), `RegRetryVerificationReceiver`; App Link'ler `https://v.whatsapp.com` ve `https://b.whatsapp.com` için alias `VerifyOtpDeepLink` ▶ `DeepLinkActivity` (autoVerify) | found |

### 7.6 Push-based code delivery

`found`: istemci `/v2/exist` üzerinde `push_token` gönderir (FCM token'ı, pref `c2dm_reg_id`); sunucu sessiz bir FCM veri mesajı gönderir; `GcmListenerService` (`FirebaseMessagingService`, `smali_classes8`) map anahtarı `registration_code`'u (ve şifreli payload anahtarları `enc_p`, `enc_iv`, `enc_c`, `enc_t`; bunların kodu sarıp sarmadığı unknown) okur ve pref `registration_push_notif_code` içinde saklar (`X/O52`, `RequestCodeRepository`, `X/OYW`); istemci bunu kod isteğinde `push_code` olarak döndürür ve exist kontrolünden sonra pref'i temizler (2.26.36.1). `res/values/strings.xml` içindeki Firebase gönderici id'si (proje numarası `293955441834`) ve `google_app_id` tüketici ve Business'ta aynıdır ve Play Integrity cloud projesine eşittir (9.2). Google check-in / installations / MCS handshake'i ve iOS (APNS `regcode`) varyantı üçüncü taraf bir referans istemciye aittir, bu APK'da yoktur ve yalnızca `inferred`dır.

---

## 8. Cryptography

Anahtar baytları, salt'lar, digest'ler ve sunucu açık anahtarı yeniden üretilmez; her biri sınıf ve alan (veya kütüphane ve adres) ile adlandırılır. Tüm yapılar statik okumalardır; hiçbir şey çalıştırılmadı veya bir yakalamayla karşılaştırılmadı.

### 8.0 Layers

`found`: L1 `ENC=` gövde mühürleme (`X/NrS.A00`: ephemeral X25519, statik sunucu anahtarıyla ham ECDH, AES-256-GCM); L2 `H` + `Authorization` (`X/Nqv`, `X/18X`: AndroidKeyStore imzalama anahtarı, X.509 attestation zinciri); L3 `token` (`X/NVz.A00`: PBKDF2WithHmacSHA1And8BIT ▶ HMAC-SHA1); L4 key bundle (`X/NrP.A00`: Curve25519 kimlik + XEdDSA imzalı prekey + isteğe bağlı ML-KEM-1024 last-resort prekey); L5 chatd Noise (`X/1jx`, `X/1kk`, `X/1l2`: `Noise_XX_25519_AESGCM_SHA256` + ML-KEM hibritleri, HKDF-SHA256; REST çağrıları tarafından kullanılmaz); L6 at rest (`X/18W`, `X/18a`, `X/1iU`, `X/18c`, `X/00P`, `X/O4r`: AndroidKeyStore AES-GCM sarmalama, PBKDF2 + AES-OFB); L7 gizli veri taşıyan param'lar (`X/H33`, `X/Ogr`, `X/O52.A0L`, `X/MsK`: RSA ile sarılmış AES-GCM zarfları, XEdDSA, opak blob'lar); L8 native ikiz (`libwhatsapp.so` WCR modülü: aynı sunucu anahtarı ve parametre adları, mbedTLS AES-GCM; rol inferred).

### 8.1 `ENC=` body sealing (L1)
| Öğe | Değer | Handle | Tier |
|------|-------|--------|------|
| Ephemeral anahtar çifti | `EUJ.A01()`, sağlayıcı `"best"` (`OpportunisticCurve25519Provider`: native `libcurve25519.so` veya Java fallback), açık anahtar tip baytı 5; skaler `SHA1PRNG` 32 bayttan | `X/EUJ`, `X/1ko`, `X/E8S`, `X/1kr` | found |
| Sunucu anahtarı | `E8S(const, type 5)` ile sarılmış 32 baytlık statik dizi; değer kaydedilmedi; aynı 32 bayt `libwhatsapp.so` ve `libwasafe.so` içinde bulunur, `Libs/` altında başka yerde yok | `X/NJB.A00` | found |
| Anlaşma / KDF | ham X25519 çıktısı (32 B) doğrudan AES-256 anahtarı olarak kullanılır; KDF yok | `EUJ.A0B`, `1ko.A03`, `NrS.A00` | found |
| Şifre | `AES/GCM/NoPadding`, 128 bit tag, sabit tamamı sıfır 12 baytlık IV (yalnızca anahtar istek başına taze olduğu için güvenli), AAD ayarlanmaz | `NrS.A00`, `MJY.A11` | found; native ikizde AAD unknown |
| Düz metin / çıktı | UTF-8 birleştirilmiş query string; çıktı `eph_pub[1:]` (32 B, tip baytı atılır) `\|\|` şifreli metin `\|\|` tag, Base64url bayrakları 11 (URL_SAFE, NO_PADDING, NO_WRAP) | `7RG.A1U`, `MJZ.A17` | found |
| Native ikiz | `FUN_00468c18` (VA `0x368c18`, 1636 B) aynı anahtarı, tip baytı 5'i, sıfır IV'yi, tag uzunluğu 16'yı yükler, önce `eph_pub[1:]`, mbedTLS `WCIGcmAesCreateEncryptedCiphertextWithOutputDataPrefixLength` ile | `libwhatsapp.so` | found |
| Düz fallback | istisnada düz query gönderilir (3.4 adım 5) | `NrS` | found |
| Rotasyon / anahtar id'si | istekte anahtar id'si yok; rotasyon takvimi unknown (tek build analiz edildi) | | unknown |

### 8.2 Key attestation: `H` and `Authorization` (L2)
| Öğe | Değer | Handle | Tier |
|------|-------|--------|------|
| Yol başına anahtar | `NfT.sendAttestationPayload`: yalnızca `/v2/client_log`, `/v2/pre_pn_client_log` için false | `NJz.A01` | found |
| Ana anahtar | AB `0x78e` (`18X.A07`): kapalı ▶ `H` boş gönderilir, `Authorization` yok | `18X` | found |
| İmzalanan veri | şifreliyse Base64url ENC blob'u (`ENC=` olmadan), aksi halde düz query | `NrS.A00` ▶ `18X.A08` | found |
| İmza | `Signature.getInstance(<AB string 0x81b>)`, `initSign(AndroidKeyStore private key)`; config varsayılan map'inde varsayılan `SHA256withECDSA`; Base64url bayrakları 11 | `18X.A08`, `X/07U` | found (varsayılan) / unknown (canlı değer) |
| Anahtar algoritması | AB string `0x81c`, varsayılan `EC` (bir `RSA` + `PKCS1` dalı vardır); `KeyGenParameterSpec` amacı sign, digest'ler SHA-256 / SHA-512; StrongBox çağrısı görülmedi | `18X.A00` | found |
| Alias | AB string `0x81a` Keystore alias'ını seçer (kayıt için statik alias, başka yerde ön ek fallback'li dinamik alias oluşturucu); adlar kaydedilmedi | `18X`, `07U` | found |
| Challenge | `setAttestationChallenge( BE int64(time/1000) \|\| 0x1f \|\| payload )`; payload = istemci statik açık anahtar baytları (`authkey` ile aynı); rastgele baytlar (uzunluk AB `0x81e`) yalnızca payload geçilmediğinde | `18X.A00`, `Nqv.A00` | found |
| Zincir | `KeyStore.getCertificateChain(alias)`; DER tersine indeks sırasıyla birleştirilir; `Authorization` = Base64 bayrakları 2; önbelleğe alınır, okuma hatasında yeniden kullanılır | `18X.A04`, `Nqv.A00` | found |
| Yenileme / telemetri | pref'ler `ka_refresh_ts`, `ka_static_refresh_ts`, `ka_retried_ts`; log `blacknoise/disbabling device ids att`; hata tag'leri `attestation-creation`, `attestation-nosign`, `att-gen`, `att-sign` | `18X` | found |
| Sunucu tarafı doğrulama | istemciden belirlenemez | | unknown |

### 8.3 Key bundle generation and storage (L4)
| Öğe | Algoritma / kaynak | Handle | Tier |
|------|--------------------|--------|------|
| Kimlik anahtar çifti | ilk çalıştırmada Curve25519 (`EUJ.A01()`), SQLite tablosu `identities`; özel anahtar cihazdan asla çıkmaz | `X/0jC.A02`, `X/0ii` | found |
| Registration id | `SecureRandom "SHA1PRNG"` `nextInt(0x7ffffffe) + 1`, 4 bayt olarak gönderilir | `0jC.A02` | found |
| İmzalı prekey | `EUJ.A01()`, `signed_prekeys` içinde saklanır (protobuf `D90`); id 3 bayt, `E59.A00()` ile (API >= 26'da `SecureRandom.getInstanceStrong()`, `nextInt(0xfffffe)`) | `X/E59`, `X/18Y`, `1iy.A04` | found |
| İmzalı prekey imzası | 33 baytlık tip önekli açık anahtar üzerinde XEdDSA (`EUJ.A0C` ▶ `1ko.A04`, 64 rastgele bayt); `libcurve25519.so` X25519 (`generatePublicKey` VA `0x2cc4`, `calculateAgreement` `0x2dd8`) ve XEdDSA sign / verify dışa aktarır | `X/EUJ`, `libcurve25519.so` | found |
| Last-resort PQ prekey | `KEMKeyPair.generateNative(ML_KEM_1024)` (`KEMKeyType` ML_KEM_512=6, 768=7, 1024=10), ham `KEMPublicKey` baytları üzerinde kimlik anahtarıyla imzalanır; `libwhatsapp.so` içindeki native'ler (`generateNative` VA `0x2e6e0c`); PQXDH info string'i `WhisperText_X25519_SHA-256_CRYSTALS-KYBER-1024` | `X/EG0`, `X/0jN`, `X/0fL`, `X/E3y` | found |
| Tek kullanımlık prekey'ler | hiçbir kayıt isteğinde yok | `NrP` taraması | found (yokluk) |
| `authkey` çifti | `18W.A04` ▶ `1ix.A00()` Curve25519; 64 baytlık serileştirme `keystore` pref dosyasında sarılı saklanır (`client_static_keypair_enc`, `_pwd_enc` fallback); yalnızca açık yarısı gönderilir | `X/18W`, `X/1ix` | found |
| Native ikiz | `FUN_0046ae60` (VA `0x36ae60`) `e_keytype={5}`, bayt-takaslı 4 baytlık `e_regid`, 3 baytlık `e_skey_id`'yi oluşturur, üç işaretçide PQ kapısı | `libwhatsapp.so` | found |
| Native ikiz Android'de çalışır mı? | kapı `O52.A0h` (false ▶ `/wamsys`); varsayılan unknown | | found (yön) / unknown |

### 8.4 `token` (L3)
| Adım | Davranış | Tier |
|------|-----------|------|
| Girdiler | paket adı (`Context.getPackageName()`), APK'da paketlenmiş bir kaynak, imzalama sertifikası, `classes.dex` digest'i ve ulusal numara | found |
| Yapı | anahtar, paket adı ve paketlenmiş kaynaktan sabit salt ile `SecretKeyFactory "PBKDF2WithHmacSHA1And8BIT"` ile türetilir (`X/NJ9.A00`, Business `X/Fh6.A00`; değer kaydedilmedi); sertifika baytları, dex digest'i (null fallback) ve numara üzerinde `HMACSHA1` | found |
| Çıktı | `Base64.encodeToString(mac, 2)` (standart alfabe, dolgulu, wrap yok); düz string param | found |
| Çağıranlar | `RequestCodeRepository`, `CheckIfReinstalledTask`, `X/OhH`, `X/OhD`, `X/MKX`, `BanAppealExistParamsCollector` | found |
| Build bağımlılığı | paket adına, imzalama sertifikasına, dex digest'ine ve paketlenmiş kaynağa bağlıdır: build başına değer; paket adı farklı olduğu için Business token'ları farklıdır | inferred |
| Sunucunun neyi doğruladığı | | unknown |

Tarifin kalan sabitleri (iterasyon sayısı, anahtar boyutu, kaynak id'leri, salt) bilerek burada yayımlanmaz.

### 8.5 Randomness

`found`: Curve25519 skalerleri (ENC ephemeral, kimlik, imzalı prekey, Noise statik / ephemeral) `SHA1PRNG` 32 bayttan ▶ native `generatePrivateKey` gelir; XEdDSA nonce'u `getRandom(64)`; registration id ve ilk prekey id'leri `SHA1PRNG.nextInt`; imzalı prekey id'si `SecureRandom.getInstanceStrong()` (API >= 26); 20 baytlık gizli veriler (`backup_token`, `id`) `KeyGenerator "AES"` 160 bit (`00P.A0I`); at-rest salt'ları / IV'ler `00P.A0J(n)`; `#PWD_WA:11` GCM IV'si 12 rastgele bayt (`18Y`); `fdid`, `access_session_id` rastgele UUID'ler (`X/1d3`, `X/0v5`). JNI içinde ML-KEM anahtar üretimi entropisi: `unknown`.

### 8.6 Secret-bearing parameters and local token formats
| Öğe | Davranış | Tier |
|------|-----------|------|
| Parola zarfı `#PWD_WA:11` | `"#PWD_WA:11:<epoch>:<blob>"`; blob = RSA ile sarılmış AES-GCM (`RSA/ECB/PKCS1Padding`, 12 baytlık IV, tag şifreli metinden önce), Base64url bayrakları 11; `H33.A01` / `A4l` tarafından üretilir; sunucu RSA anahtarı GraphQL `WaPasswordEncryptionKeyQuery` ile alınır (`wa_password_encryption_key`, `CanonicalPasswordService`) ve `O52.A0L` tarafından kullanılır (`encryptRegistrationPassword`) | found |
| Varyant `#PWD_WAFFLE:12` | IV alanı yok; 16 baytlık sıfır IV, RSA-OAEP-SHA-256 (`H33.A02`) | found |
| `/v2/wfs` blob'u | `wfs_enc_blob` (`H33.A04(json, X509Certificate)`, RSA modülü >= 4096 bit kontrolü; JSON algoritmayı `rsa2048` olarak etiketler, tutarsızlık açıklanamadı); JSON anahtarları `foa_authproof`, `wa_ac_ent_enc_pw`; param'lar `foa_authproof`, `wa_ac_ent_id`, `id_ac_sign` (kimlik anahtarıyla XEdDSA; birleştirme sırası inferred), `wfs_enc_blob`, `wa_ac_machine_id` | found / inferred |
| FeO2 autoconf | `content://com.facebook.services.identity.feo2.api` `ContentResolver.call` (`X/MsK`, `NHF`, `Nv5`); verifier içeriği opak | found / unknown |
| `backup_token` dosyası | telefon başına girdilerin v1 / v2 LRU'su `header(2) \|\| salt(4) \|\| IV(16) \|\| AES-OFB(ct)`; `AES/OFB/NoPadding`, PBKDF2WithHmacSHA1And8BIT; `backup_token(_v2)`, `foa_backup_token(_v2)` + Block Store saklar | found |

### 8.7 Chatd Noise after registration (L5, context)

REST kaydı Noise değildir. Java Noise soketi (`NoiseSocket`, `X/1jx`, `X/1kk`, `X/1l2`) sonraki chatd transportudur ve `authkey` çiftini statik anahtarı olarak tüketir (`inferred`). Ayrıntı: [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md).

| Öğe | Değer | Tier |
|------|-------|------|
| Desenler | `Noise_XX_25519_AESGCM_SHA256`, `Noise_IK_25519_AESGCM_SHA256`, XXfallback ve ML-KEM hibritlerini (`XXkem`, `XXkem-FS`, `XXkemEph`, `IKkem`, `IKkem-FS`, `IKkem2`) içeren 12 girişli tablo; 32 B'tan uzun adlar SHA-256 ile hash'lenir, XX/IK 32 B'a sıfırla doldurulur | found |
| Prologue / giriş | `0x57 0x41 0x06 0x03` (`"WA"` + 6, 3) prologue olarak karıştırılır ve önce yazılır (`X/1jx.A04`); isteğe bağlı edge-routing header'ı `45 44 00 01` + 3 baytlık uzunluk + yönlendirme bilgisi (pref `routing_info`, Base64 bayrakları 3) | found |
| Simetrik durum | `mixHash` SHA-256, HKDF-SHA256 (`1l8`/`1l9`, 64 B ▶ 32 + 32), AAD = mevcut hash ile AES-GCM, nonce = 4 sıfır bayt + 8 baytlık BE sayaç | found |
| Mesajlar | `HandshakeMessage` { ClientHello=2, ServerHello=3, ClientFinish=4 }; `ClientHello` alanları ephemeral=1, static=2, payload=3, useExtended=4, extendedCiphertext=5, paddedBytes=6; `ServerHello` ephemeral=1, static=2, payload=3, extendedStatic=4, paddingBytes=5, extendedCiphertext=6; `ClientFinish` static=1, payload=2, extendedCiphertext=3, paddedBytes=4, simulateXxkemFs=5; `pqMode` enum 0 UNKNOWN, 1 XXKEM, 2 XXKEM_FS, 3 WA_CLASSICAL, 4 WA_PQ, ... (`XXKEM_EPH` 9) | found |
| Sunucu kimlik doğrulaması | çözülen `ServerHello.payload` `CertChain` olarak ayrıştırılır (leaf, intermediate); issuer / seri kontrolleri; pinned root `WhatsAppLongTerm1` (`X/2BZ`); öğrenilen sunucu statik (ve PQ statik) anahtarları pref'ler `server_static_public`, `server_static_pq_public` içinde | found |
| Bir yakalamaya karşı bayt-bayt takvim | yapılmadı | unknown |

---

## 9. Device identity, attestation and integrity inputs

### 9.1 Identifiers and persistent state ("same device" to the server)
| Durum | Depolama | Ömür | Tier |
|-------|---------|----------|------|
| `fdid` (`phoneid_id`, `phoneid_timestamp`) | `X/08H` üzerinden pref'ler | veri temizlenene kadar | found |
| `fid` (`phoneyid_id` + `\|` + zaman damgası) | pref'ler (`X/Jar.B46`) | aynı | found |
| `expid` (`perf_device_id`) | pref'ler (`X/0x8`); `ANDROID_ID`'nin tip-3 UUID'si, dolayısıyla aynı cihazda yeniden türetilebilir | aynı | found |
| `access_session_id` | pref'ler (`0DE.A09`), tembel rastgele UUID | oturum; `resetSessionId` | found |
| `id` kurtarma token'ı | dosya `rc2`, numara başına anahtar | yalnızca dosya korunursa geri yüklemeden sağ çıkar | found |
| `backup_token`, `foa_backup_token` | pref'ler + Block Store + `*_v2` dosyaları | Block Store aynı Google hesabında yeniden kurulumdan sağ çıkabilir | found |
| `authkey` Noise statik çifti | AndroidKeyStore ile sarılmış pref'ler | cihaz | found |
| Release channel `rc` | enum `1dH`: RELEASE 0, BETA 1, ALPHA 2, DEBUG 3; bu build BETA (1) gönderir; Business `1ci/1cj` BETA 1 | build | found |

### 9.2 Play Integrity (`gpia`) and related
| Öğe | Ayrıntı | Tier |
|------|--------|------|
| API | `GpiaLowLatencyClient` içinde Play Integrity Standard (`IntegrityManagerFactory.createStandard` ▶ prepare / request); cloud proje numarası sabiti `0x44711c14aa` (ondalık 293955441834); prepare / tetikleme kayıt pref'leri `pref_last_gpia_prepare_call_timestamp`, `pref_gpia_prepare_call_count_in_last_inter...` | found |
| İstek hash'i / nonce | `Ovi`, `Ouq`, `OmA`, `GpiaLowLatencyClient.A02` üzerinden `authkey` açık anahtar baytlarının Base64'ü (bayraklar 3) | found |
| Param | `gpia` = coroutine `Cbd` ile string-şifreli sınıf `registration/core/integritysignals/F43FA254595FE297CBAE8`'den bir string'in UTF-8 baytları; kapı AB `0xea9`; token yok ▶ param atlanır; token'dan param'a dönüşüm unknown | found / unknown |
| Kullanım-durumu enum'u `X/N4U` | `registration_exist`, `registration_request_code`, `registration_register`, `registration_verify_security_code`, `ban_appeal_exist`; çağıran enum'u `N5n` {REGISTRATION, APPEAL} | found |
| Yalnızca ban-appeal exist | `gpia`, `_gg` (`gpia_native`), `_gi` (`integrity_payload`); eski notlarda anılan `_gp` literalinin Java'da eşleşmesi yok ama native string tablosunda var | found |
| Native | `_WCAAPIGenerateGPIAParamOnMain` (`FUN_004642d0`), JNI üzerinden klasik Play Integrity, `WCAAPISha256Create`, `WAJIntegrityCreateEncryptedStringUsingKey` (`FUN_004634b0`), periyodik bütünlük (`_WCAAPIInitiatePeriodicIntegrityRequest`, `_WCAAPISendNonce`) | found (adlar) / unknown (düzen) |

Bütünlük stack'inin ayrıntıları: [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md). Sunucu uygulaması `unknown`dır.

### 9.3 Telephony, SIM and environment signals

Telephony ve cihaz durumu param'ları (`mcc`, `mnc`, `sim_*`, `network_*`, `roaming_type`, `cellular_strength`, `airplane_mode_*`, `device_ram`, `first_api_level`, `hasinrc`, `simnum`) 5.5'te tablolanmıştır. SIM bağlama: `performSameDeviceCheck` içinde log tag'i `SIMBIND`, AB-prop yanıtından `sim_check`, register'dan `sim_binding_warning`, pref'ler `pref_cached_sim_status`, `CheckIfReinstalledTask`, funnel `reg_sim_binding_passed` (`found` literaller; mekanizma `inferred`).

### 9.4 WASafe / WAFFLE signals and other checks
| Öğe | Ayrıntı | Tier |
|------|--------|------|
| `libwasafe.so` | dışa aktarır `WASafeSignalsConfigure`, `WASafeSignalsPrepare` (`0x103bf4`'te 1092 B, 14 obfuscate edilmiş adı çözer, durum kodlarını `0x564d01..0a` ayarlar), `WASafeStatus`, `WASafeSignalsCreate` (`0x104058`'de 1848 B, 17 çözülmüş yol, 13 `stat()` probu) | found (yapı) / unknown (adlar, semantik) |
| `libwasafedeps.so` | 8 `WASafeDepsCrypto*` dışa aktarımı (sunucu açık anahtarını ayarla, Base64 şifrele); L1 ile aynı tarif (`inferred`) | found / inferred |
| Kayda ulaşma | `jvidispatchOOO` seçici `0x10` ▶ `FUN_004579f4` ▶ dlsym ile `WASafeSignalsCreate` / base64 / release; ortaya çıkan map anahtarları unknown | found / unknown |
| Yerel girdi filtresi | `X/Mxs.A2y()` (AB `0x1f0a`) `Settings.Global adb_enabled` okur; wire param'ı çalışma zamanında obfuscate edilmiş `Settings.Global` int'idir (AB `0x1f3f`) | found / inferred |
| Root / emülatör probları | `00P.A0H` (`test-keys`, `su` yolları) vardır; exist / code / register param kümesinde root / emülatör anahtarı yok; WAM `WamAndroidRootedDeviceCheck` vardır | found (param'larda yokluk) |
| Diğer | reCAPTCHA Enterprise (`VoipRecaptchaClientHandler`, `X/NCF`), Play Age Signals (`AgeSignalsService`, `X/Npx`, `X/Nnx`), Credential Manager passkey attestation (`RegistrationPasskeyFinishRegisterMutation` `credential_create`, `key_attestation`), App Bundle code transparency JWT ([WA_CODE_TRANSPARENCY.md](WA_CODE_TRANSPARENCY.md)) | found |

---

## 10. Errors, rate limits and anti-abuse (client view)

Yalnızca istemcinin görünümü belgelenir. Eşikler, pencereler, puanlama ve herhangi bir reason'ın sunucu anlamı `unknown`dır. Satırlar istemcinin neyi gösterdiğini ve kalıcılaştırdığını anlatır.

### 10.1 Symptom / cause / client reaction
| Belirti (wire) | Neden (istemcinin gösterdiği kadarıyla) | İstemci tepkisi | Tier |
|----------------|------------------------------------|-----------------|------|
| HTTP 400 (`bad_param`, kod 12) / 403 (`blocked`, kod 2) | transport düzeyi eşleme `Nok.A00(I)` | yeniden denenmez, hata / blok olarak yüzeye çıkar | found |
| HTTP 429 (`too_many`, 9), 5xx, timeout'lar, IO hataları | transport | yeniden denenebilir endpoint'lerde en fazla 4 deneme, backoff `rand*(n^2-1)*4 s` 60 s ile sınırlı, sonra fronting sağlayıcıları | found |
| `too_recent` (`/v2/code`, exist) | kod yöntem için çok yakın zamanda istendi | diyalog, `retry_after`'dan geri sayım; exist status 11 ayrıca `REGISTRATION_RETRY` alarmını planlar | found |
| `too_many` | bir yöntem için çok fazla istek | yöntem kilitlenir, başka bir yöntem sunar (`showErrorOrOfferAnotherWay`) | found |
| `too_many_all_methods` | tüm yöntemler tükendi | tüm yöntemler kilitlenir, funnel `verify-tma`, pref `pref_fail_too_many_attempts`, destekle iletişim teklifi | found |
| `too_many_guesses` / `guessed_too_fast` (register, security) | yanlış veya çok hızlı kod girişleri | `guess_wait` / `retry_after`'a kadar kilit; funnel `verify-tmg` | found |
| `mismatch` / `incorrect` | yanlış kod | yanlış-kod mesajı; `retry_after`'dan bekleme, ayrıştırılamazsa varsayılan 60000 ms | found |
| `stale` / `missing` | kodun süresi doldu / kayıtta yok | "kod çok önce gönderildi", yeniden iste | found |
| `temporarily_unavailable`, `provider_timeout` | sunucu / sağlayıcı geçici | geri sayım diyaloğu, yeniden deneme zamanlayıcısı | found |
| `provider_unroutable`, `no_routes` | yöntem / numara için rota yok | `noRouteSms` / `noRouteVoice` diyaloğu, voice'a veya başka bir yönteme düş | found |
| `flash_disabled` | flash arama kullanılamıyor | voice'a düş | found |
| `next_method` / `next_method_required` | sunucu başka bir yönteme yönlendirir | `fallback_methods`'un sonraki token'ına geç | found |
| `sms_required` (register) | SMS kullanılmalı | SMS OTP iste (state 4) | found |
| `send_sms` / `waiting_for_sms` | mobile-originated SMS gerekli / bekliyor | `SendSmsToWa` (state 22 / 42) | found |
| `old_version`, `bad_token`, `invalid_skey` | istemci çok eski; reddedilen `token` / key bundle (adlardan inferred) | `version_upgrade` diyaloğu; log `/bad-token`, `/invalid-skey` | found / inferred |
| `blocked` (+ `violation_*`, `appeal_token`) | numara veya cihaz bloklandı | itiraz token'ı ve sayısal ihlal tipi mevcutsa S10 + `BanAppealActivity` (`VerifyPhoneNumber.A1f`), aksi halde ban diyaloğu (`O4x.A09/A0A/A0B`) veya `custom_block_screen`; geçici ve kalıcı bu katmanda ayırt edilmez | found / unknown |
| `security_code` | kayıt kilidi ayarlı | `VerifyTwoFactorAuth` (S7 / S18) | found |
| `device_confirm_or_second_code`, `second_code` | hesap savunması | `DeviceConfirmationRegistrationActivity` (S13 / S14) | found |
| `challenge`, `challenge_email_start` | challenge gerekli | recaptcha tekrarı (sonuç 21) veya e-posta challenge'ı (S39 / S40) | found |
| `consent*`, `app_store_age` | yaş / rıza kapısı | `ConsentFlowActivity` ailesi, `/v2/consent` | found |

### 10.2 Client-side persistence of limits
| Öğe | Ayrıntı | Tier |
|------|--------|------|
| Hata bayrakları | `pref_fail_too_many`, `pref_fail_too_many_attempts`, `pref_fail_too_many_guesses` (`X/NvK.A00`) | found |
| Deneme günlüğü | `pref_code_request_attempts` (`{m,t}`, 48 sa pencere) | found / inferred |
| Yeniden deneme alarmı | `com.whatsapp.alarm.REGISTRATION_RETRY` + `RegRetryVerificationReceiver`; pref `reg_retry_verification_timer_scheduled`; yeniden etkileşim `EnterPhoneNumberNotificationReceiver`, `OnboardingIncompleteReceiver` | found |
| 2FA kilidi | `VerifyTwoFactorAuth.A09` sıfırlama durumunu sınıflandırır (`NOT_ALLOWED`, 0-7 gün, 7-30 gün, 30 günden fazla etiketleri; eşikler etiketlerden inferred) `registration_wipe_type`, `_wait`, `_expiry`, `_server_time`'dan | found / inferred |
| Wire üzerindeki bekleme sinyalleri | `retry_after`, `*_wait`, `guess_wait`, `min_poll`, `notify_after`, `wipe_wait`, `wipe_expiry_time`, `server_time`; birimler saniye olarak inferred, sunucu eşikleri unknown | found / unknown |

### 10.3 First chatd login failures after `/v2/register` (`X/0fh` ▶ `X/1pO` ▶ `X/0dw`)

`<failure reason=N>`, `LoginFailureException(type, serverCode)` olur; `X/1pO` üzerindeki alanlar arasında `ageCollection`, `ageSource`, `ageTimelockJurisdiction`, `banAppealToken`, `banMessage`, `code`, `expiration_time`, `faqUrl`, `isEu`, `logout*`, `regInfo`, `violationReason`, `violationSourceAcct`, `violationType` vardır.

Eşleme (`found`): 402 ▶ ara 13 (alt kod 106), 14 (107), 15 (109), aksi halde 2, jurisdiction `ID` için 17 / 18'e yeniden yazılır (`0fh.A0M`), öznitelikler `code`, `expire`, `message`, `url`, `appeal_token`, `age_collection`, `age_source`; 403 ▶ 7 (`vt`, `violation_reason`, `appeal_token`, `is_eu`, `reg_info`); 405 ▶ 3 (`expiration_time`); 406 ▶ 5 (`code`); 416 ▶ 11 (`vt`, `violation_reason`, `source_acct`, `appeal_token`); 500..599 ▶ 4.

İşleyici dalları (`X/0dw`): `perm-banned`, `U13Banned`, `U13Banned from OS age`, `U13 Banned PAA Pending`, `underage-account`, `wf-underage-account`, `VPC required timelock`, `age unknown timelock`, `not authorized`, `missing self LID`, `exception-password`, `login-back in progress` (string'ler `found`; sunucu anlamı inferred).

### 10.4 Ban appeal and exist reuse

`BanAppealExistRequester`, `/v2/exist`'i `context=ban_appeal`, `ban_appeal_token`, `token`, cc/in/lg/lc, `id`, `backup_token`, `gpia`, `_gg`, `_gi`, `recaptcha`, `fdid`, key bundle ile gönderir; ön koşullar loglanır (`no key bundle`, `attestation preparation failed`); sinyaller `BanAppealSignalsAggregator`, `BanAppealExistParamsCollector`, `FirstApiLevelSignalCollector`'dan; UI `BanAppealActivity` (extra'lar `is_eu_smb`, `appeal_request_token`, `ban_violation_*`), `BanAppealRepository` durumları `IN_REVIEW`, `UNKNOWN_IN_CLIENT`; MEX `CreateEnforcementAppeal` (2.27.2.2'de yeniden doğrulanmadı). `found`; bkz. [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md).

### 10.5 Other AB ids and telemetry

Kayıt kodunda görülen, adı veya etkisi bilinmeyen AB id'leri: 42669 `0xa6ad` yeniden denenemez endpoint'lerde yeniden deneme bütçesi; 26242 `0x6682` reg endpoint'leri için QPL; 24686 `0x606e` destek simgesi; 17577 `0x44a9`; 16644 `0x4104` int config (discoverable-credential yeniden denemeleri, inferred); 47286, 35178, 30037, 30038, 30589, 32520, 39149, 36568, 38641; 26278 `0x66a6` (`SHOULD_ATTEMPT_DC_RECOVERY_IN_REGISTRATION`, okuyucu bulunamadı). `/v2/code` parser'ındaki `0xddc` (3548) id'si `"ok".hashCode()`'dur, AB prop değildir (`found`).

WAM olayları (`found`): `wam_reg_init` 2046 (`X/MoT`), `wam_registration_complete` 1342 (`X/Mou`), `wam_login` 460 (`X/1pm`), `login_dns_resolver` 4562 (`X/1Ta`), `wam_otp_retriever` 3468 (`X/KnR`), `wam_automatic_identity_verification` 3966 (`X/IDQ`), `wam_wa_old_code` 3940 (`X/IDK`), `wam_android_rooted_device_check` 3580 (`X/IDP`), `wam_wa_fs_backup_token_event` 6790 (`X/IDh`), `wam_email_event` 5236 (`X/IDk`), `wam_passkey_event` 4696 (`X/IDn`), `wam_android_reg_direct_migration_flow` 2054 (`X/IDl`), `wam_android_direct_migration_improvement` 6406 (`X/Mom`), `wam_reg_contact_sync` 7512 (`X/MoX`), `wam_post_reg_permissions_dialog` 7746 (`X/IDs`).

Funnel'lar: `/v2/client_log`, `/v2/pre_pn_client_log`, uygulama içi funnel logger'ı `X/ORn`, QPL işaretleyicileri `reg_http_*`, `cac_age_*`, `cac_under13_*`, `cac_impossible_age_*`. Bkz. [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md).

---

## 11. Post-registration

### 11.1 Client timeline (order from call edges and log strings; adjacency `inferred`)
| Adım | Tetikleyici | İstemci eylemi | Handle | Tier |
|------|---------|---------------|--------|------|
| 1 | `/v2/register` OK | `VerifyPhoneNumber.A10` `updateStateOnVerificationComplete`; mod 4 / 5 durum yazımını atlar | `X/Nwq` (`SuccessfulRegistrationStateUtils/lid-lifecycle source=verify`) | found |
| 2 | `Nwq.A00` | yeni hesap için backup token'ı güncelle (`BackupTokenUtils/updateBackupTokenOnSuccessfullRegistration`), yöntem biliniyorsa autoconf verifier'ı oluştur | `X/Nwq`, `X/OgX`, `X/Jxx` | found |
| 3 | `Nwq.A01` | hem `login` JID'i hem `lid` gerektirir (aksi halde `IllegalStateException`); `registration_jid`, `registration_lid` saklar (anomali olayları `registration_jid_set_without_lid`) | `RegistrationManager.A0M/A06/A07` | found |
| 4 | `Nwq.A01` | pasif modu başlat (`RegistrationManager.A0H`, pref `passive_connection_started`), `REGISTRATION_RETRY` alarmını iptal et, dosya `login_failed`'i temizle; `Nwq.A02` yöntem başına zamanlayıcıları ve `pref_reg_methods_order`'ı temizler | `RegistrationManager`, `X/0Fc.A0X` | found |
| 5 | `Nwq.A01` | sunucu `pending` listesinden `0tB.A00(list)` ile sonraki aşama: `username` içeriyorsa ▶ state 56 aksi halde 2; `passkey` ertelenir | `X/0tB` | found |
| 6 | diyalog biter (`VerifyPhoneNumber.A17`) | quick-promotion upsell'lerini al (pref `pref_has_fetched_qp_upsell`), passkey erken-upsell kontrolü, timeout ile çevrimiçi AB prop'larını bekle (`startAbPropsTimeout`) | `VerifyPhoneNumber.A17/A0j/A1A` | found |
| 7 | aşama 56 / 2 | `UsernameManagementFlowActivity` (`extra_from_registration`) veya `RegisterName` | `ML3.A04/A0K` | found |
| 8 | `RegisterName` | `reg_sim_binding_passed` işaretle; Google / yerel yedekleri ara; push adını doğrula (`NX2.A00` ▶ enum `N2M`: `EMPTY_NAME`, `CONTAINS_BLACKLISTED_EMOJI`, ...); isteğe bağlı fotoğraf (kaynaklar emoji / meta_ai / ig / fb / gallery / camera); `onProfileInfoSubmissionComplete` | `RegisterName`, `X/NX2` | found |
| 9 | `showNextScreen` | upsell'ler (11.4), izin ön ekranları, Home | `RegisterNameManager.A03/A04` | found |
| 10 | başlatıcı | `RegistrationInitializer.runInternal` (11.2), `registration_state` 3 ayarlar | `X/OhN` (Business `X/Gtx`) | found |

`RegistrationCompletedReceiver` (exported, `REGISTRATION` imza izni) onboarding tetikleyicisi değildir; string'leri SMB / ortak kurulum durumuyla ilgilidir (`com.whatsapp.SMBRegistrationCompleted`).

### 11.2 `RegistrationInitializer` (consumer `X/OhN`)

Kişi senkronizasyonu (`contact_sync_start`, `last_contact_full_sync`); DB hazır kontrolü ve mesaj geri yükleme; aktif olma (`setconnection/active`, IQ `<iq xmlns="passive" type="set"><active/></iq>`); broadcast listelerini ve ödemeleri yenileme; fotoğrafları önceden alma; e-posta senkronizasyonu (`sync_email_address_reg` ▶ `EmailVerificationXmppMethods.A04`); AB-props `fetch_app_version`; bekleyen kayıt-tamamlama raporu (pref'ler `pending_registration_completion_session_id`, `..._time`); `A0J(3)` = verified; `registration_initialized_time`; multi-device opt-in (`MDOptInInitializer/forceOptIn`); `pref_wfs_user`, `pref_wfs_pw`, `pref_wfs_id_sign`, `pref_nta_disclosure_id` pref'lerinden WFS / NTA verisi; PAA / PMTA kapıları. `found`; anlamlar kısmen inferred.

### 11.3 Auth and account state persisted (names only)
| Öğe | Depo | Tier |
|------|-------|------|
| JID / LID / cc / ulusal numara | pref'ler `registration_jid`, `registration_lid`, `cc`, `ph` (`X/08H.A0m..A0p`) | found |
| `registration_state`, zaman damgaları | başlangıç pref'leri; `registration_success_time_ms`, `registration_initialized_time` | found |
| Edge routing | `edge_routing_info`'dan pref `routing_info` (Base64), Noise girişinden önce yeniden oynatılır, sınır 256 bayt (`X/1jz`) | found |
| Noise statik çifti ("authkey") | `keystore` pref dosyası (AndroidKeyStore ile sarılı), rotasyon `X/OYR` (`AuthkeyRotationManager`, SetAuthkeyIq şekli unknown) | found |
| 2FA PIN | pref'ler `two_factor_auth_code`, `two_factor_auth_using_encryption` (şifre unknown), nag pref'leri | found |
| Güvenilen cihaz, silme bilgisi | `pref_is_device_trusted`, `registration_wipe_*` | found |
| Passkey önbellekleri | pref'ler `reg_passkey_exists`, `reg_passkey_credential_id`, `reg_passkey_created_ts`; bir Android KeyStore anahtarıyla sarılmış PRF kök anahtar dosyası `prf_derived_root_key.key` | found |

Uygulama veri kökünün pref düzeni: [WA_LOCAL_STORAGE_PREFS.md](WA_LOCAL_STORAGE_PREFS.md).

### 11.4 First chatd login and upsells

`ClientPayload` oluşturma (`X/1ae` sağlayıcıları; `X/1Tr.A07` / `X/0fh`'dan bağlantı parametreleri `1ac`); alan numaraları `ClientPayload` alanlarıdır, değerler yalnızca kaynağa göre:

| Sağlayıcı | Ayarlar | Kaynak | Tier |
|----------|------|--------|------|
| `X/1hz` IdentityInfoProvider (Business `X/1ec`) | `username`=1 (JID kullanıcı kısmının uint64'ü; LID olabilir: log "using lid for login", `product`=20 `WHATSAPP_LID`=4) | `1ac.A04` içindeki login JID'i | found |
| `X/1e6` SessionInfoProvider | `passive`=3, `sessionId`=9, `shortConnect`=10, `lc`=24 | bağlantı durumu | found |
| `X/1hy` CompanionRegInfoProvider | `device`=18 yalnızca `registration_device_id` > 0 ise; `devicePairingData`=19 yalnızca companion yolunda | companion eşleştirme | found / inferred (birincil) |
| `X/1bL` | `userAgent`=5, `memClass`=37, `yearClass`=36, `oc`=23 (mcc / mnc fallback `000`) | cihaz bilgisi | found |
| `X/1dt`, `X/1dx`, `X/1e9`, `X/1eA` | `trafficAnonymization`=40, `connectAttemptCount`=16, `connectionSequenceInfo`=43, `paaLink`=44, `pairedPeripherals`=47 | bağlantı / uygulama durumu | found |
| Java setter yok | `pull`=33, `lidDbMigrated`=41, `accountType`=42, `integrationAttestation`=50 | native doldurma unknown | found (yokluk) / unknown |

Transport: edge header'ı `45 44 00 01` + 3 baytlık uzunluk + yönlendirme blob'u, sonra `57 41 06 03`; isteğe bağlı ML-KEM-512 hibritli Noise XX (TLV açık anahtar uzunluğu 800); sunucu `CertChain`, `WhatsAppLongTerm1`'e karşı doğrulanır (8.7). Pasif mod yöneticisi `X/1TM`, `X/F6n` (vazgeçme / takılma istatistikleri). `found`.

İlk çalıştırma upsell'leri (bağlandığı sırayla, `found`): doğrulamadan hemen sonra erken passkey upsell'i (`passkey_reg_early_upsell_shown`; uygun olmama nedenleri `gms_too_old`, `device_not_secured`, `play_services_disabled`, `android_too_old`, ...); e-posta upsell'i (`EmailEducationScreen`, `RegisterEmail`, `VerifyEmail`, passkey upsell'i gösterildiyse atlanır); backup-token upsell'i (`BackupTokenEducationScreen`; QP şablonları `whatsapp_reg_upsell_add_email`, `wa_reg_upsell_backup_token`); geç passkey upsell'i (`passkey_reg_late_upsell_shown_with_education`); parola upsell'i (`PasswordUpsellEligibility`); izin ve bildirim ön ekranları (`RegPermissionsExplainerActivity`, `RegNotificationPermissionPrimerActivity`).

### 11.5 IQ and MEX surface after registration

Tüm IQ'lar chatd üzerinden gider. MEX transport adı `whatsapp-android-mex`; doc_id'ler 2.27.2.2 persisted-id kataloğundan; loglanan alan adlarının ötesindeki yanıt şekilleri `unknown`; hiçbir doc_id `tested` değil. Stanza sözlüğü: [WA_XML_STANZAS.md](WA_XML_STANZAS.md).

| Op / IQ | Amaç | Notlar / doc_id | Tier |
|---------|---------|----------------|------|
| `<iq xmlns="passive" type="set">` `<passive/>` / `<active/>` | pasif moddan çık / pasif moda gir | `X/2B3` | found |
| `<iq xmlns="encrypt" type="set">` | prekey yükleme: `registration`, `type`, `identity`, `list{key{id,value}}`, `skey{id,value,signature}`, PQ batch (`pq_list`, `pq_last_resort_key`; log `uploadPqKeys=`, `pqBatchSize=`) | `X/0c1` `MyPreKeysManager` | found |
| `<iq xmlns="urn:xmpp:whatsapp:account">` `<2fa/>` get / set `code`, `email` | 2FA PIN'i ve kurtarma e-postasını oku / ayarla | `X/1Nt`, `X/1Nr.A07` | found |
| `confirm_email` (`context` onboarding / settings) | hesap e-postasını onayla | `EmailVerificationXmppMethods.A03` | found |
| `<iq xmlns="w:auth:backup:token" type="set">` `token` `type="foa"` | backup token'ı yükle | `X/JNS` | found |
| `<iq xmlns="passkey">` get / set | `credential_create`, `credential`, `key_attestation`, `smax_id` | `PasskeyServerApiImpl` | found |
| `w:biz` business_profile | yalnızca Business | `X/Gtx` | found |
| MEX `GetTwofaQuery` `27607098285573573`, `SetTwofaMutation` `28092515560345874`, `GetRegMethodsInfoQuery` `28676776871949577` | 2FA / yöntem durumu | | found |
| MEX `AccountLogoutMutation` `26863447609979194`, `AccountLoginMutation` `27298465499757127` | birincil çıkış / geri giriş (state 50 / 51) | `LogoutManager` | found |
| MEX `UsernameSet` `27108705368767936`, `UsernamePinSet` `25529696019976770`, `UsernameCheck` `28847520141576154`, `UsernameGet` `39273761942272284` | kullanıcı adı (state 56; akış inferred); bkz. [WA_USERNAME.md](WA_USERNAME.md) | | found |

Kayıt alanındaki diğer operasyonlar (parola, passkey, güvenilen cihaz, upsell, yaş, WAMO, ACS token) 14.2'dedir.

### 11.6 Two-step verification, password, multi-device, backup

2FA PIN (`two_factor_auth_code`) kayıttan sonra ayarlarda belirlenir (`SettingsTwoFactorAuthActivity`); kayıt sırasında PIN `/v2/security` veya `/v2/register` ile doğrulanır. Parola: (a) sunucu RSA anahtarlı `#PWD_WA:11` zarfı (8.6), (b) `WaPasswordEncryptionKeyQuery` + `XfbWa*PasswordMutation` ile kanonik Meta parolası, (c) `libwhatsapp.so` / `librust.so` içinde OPAQUE aPAKE durum makineleri (`WESOpaqueClient{Registration,Login}`; parola mutation'larına bağlantı kanıtlanmadı). `GetRegMethodsInfoQuery.eligibleForPinToPasswordUpgrade` ile PIN'den parolaya yükseltme. Güvenilen cihaz: onay kutusu pref'leri; yeniden kayıtta `REREG` ile güveni kaldır.

`RestoreFromBackupActivity` (`verify_pn` IQ üzerinden ikinci doğrulama state 24 ▶ `code_verification_mode` 4), şifreli-yedek anahtar istemleri, `RestoreFromConsumerDatabaseActivity`, `MigrationStartTransferActivity` (kardeş uygulama taşıması), chat transferi (`ChatTransferActivity` ▶ state 38 / 25 / 49 / 7), kişi-yedeği geri yükleme (`ContactsBackupRestoreManager`). Birincil kayıt `devicePairingData` göndermez; bağlı cihaz eşleştirme ayrı bir akıştır ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)). İşaretlendiği gibi `found` / `inferred`.

---

## 12. Business (w4b) differences

Business `com.whatsapp.w4b` 2.27.2.2 (versionCode 270200200) aynı protokolü, endpoint tablosunu ve `Main` state switch'ini farklı sınıf id'leriyle kullanır (`found`; handle ile eşleştirin).

| Rol | Tüketici | Business |
|------|----------|----------|
| Endpoint tablosu / istek oluşturucu / gövde oluşturucu / key bundle | `X/Now` / `X/Nw7` / `X/NrS` / `X/NrP` | `X/GB7` (aynı 16 yol, `ENC`, `H`) / `X/GHU` / `X/GDI` / `X/GDH` |
| Facade / HTTP istemcisi / endpoint config | `X/O52` / `X/Nz2` / `X/NJz` + `X/NfT` | `X/GOi` / `X/GJl` / `X/Fhx` + `X/G3E` (alias tablosu `X/Fiz`) |
| Attestation / key store / reason map / token sınıfı | `X/Nqv`, `X/18X`, `X/18W` / `X/Nok` / `X/NVz` | `X/GCo`, `X/188`, `X/187` / `X/GAu` / `X/Ftd` |
| URL tablosu / Tigon sarmalayıcı / silent auth / yönlendirici durum başlatıcı | `X/0qC` / `X/15s` / `X/OvV` / `X/NXl` | `X/0pz` / `X/15W` / `X/H1K` / `X/FvV` |
| `VerifyPhoneNumber`, Gpia istemcisi | `smali_classes12` | `smali_classes9` (44389 satır), `smali_classes17` |

| Konu | Business davranışı | Tier |
|-------|--------------------|------|
| Host'lar, pin'ler, fronting dosyası | fark yok; `Fhx` aynı 15 satıra sahip; `domain_fronting_providers.tsv` ve network security config aynı | found |
| User-Agent | `WhatsApp/<ver> SMBA/<release> Device/<mfr>-<model>` (`X/0nC.A00`) | found |
| `token` | paket adı `com.whatsapp.w4b` ve kendi paketlenmiş kaynağı HMAC girdisine girer, dolayısıyla token'lar tüketiciden farklıdır | found |
| `vname` | `/v2/register` üzerinde Base64url param olarak doğrulanmış-ad sertifikası protobuf'u; log'lar `verifyCode/vname-attached` / `vname-absent` | found |
| Reason'lar | `limited_release` (26) için özel Business işleyicileri vardır (`onVerifyGenericCodeErrorLimitedRelease`, exist status "limited-release"); `biz_not_allowed` (25) her iki map'te; ayrıştırma tarafında bir ek literal `send_sms` | found |
| Facade farkları | `preloads_app_manager_id`, `preloads_attribution`, `jest_e2e` string'leri yok, bağımsız `verifySecurityCodeViaRegister` yok (başka yerdeki konumu unknown) | found / inferred |
| Ek activity'ler | `businessregistration.OnboardingActivity`, `MigrateFromConsumerDirectlyActivity`, `MigrationConfirmTransferActivity`, `RequestPermissionFromSisterAppActivity`, `registration/smb/profilecreation/*` altında SMB profili oluşturma | found |
| `RegisterName` / EULA | SMB profil adımları (işletme adı, kategori, adres, açıklama), `ProfilePhotoReminderManager`; Business ToS ve gizlilik bağlantıları | found |
| Tüketiciden doğrudan taşıma | Business, kardeş uygulama IPC'si (`MigrationRequesterBroadcastReceiver`, content provider'lar; tüketici manifest'inde `MigrationContentProvider` var, Business'ta yok) ile ister; extra `is_from_direct_migration_flow` | found |
| Kayıt sonrası | `RegistrationInitializer` `X/Gtx` `w:biz` business profile'ı ayarlar (v=3) ve `com.whatsapp.SMBRegistrationCompleted` yayınlar (extra `jid`); co-existence (`coex_products`, `coex_usecase`, `CoexReregReonboardingInitializerImpl`) | found |
| Business için sunucu davranışı | statik olarak gözlemlenemez | unknown |

Ayrıca bkz. [WA_BUSINESS_APP.md](WA_BUSINESS_APP.md).

---

## 13. Native layer (JNI, libraries, key functions)

Adresler, `libwhatsapp.so` 2.27.2.2'deki (8.601.656 bayt) Ghidra sanal adresleridir.

```
UI ▶ Repository ▶ X.O52 (RegistrationHttpManager)       params assembled in Java (key bundle NrP, native signal map A0W)
        O52.A0h(): Kotlin = AB 24762 (0x60ba) OR 24763 (0x60bb)          [log tags "<op>/kotlin" vs "<op>/wamsys"]
        ├─ Kotlin: KotlinRegistrationBridge ▶ RetryingHttpClient ▶ Nz2 ▶ NrS (ENC)                 (0 native methods in the bridge)
        └─ WAMSYS: X.NyW subclasses Mz5..MzI ▶ JniBridge.jvidispatch<sig>(sel,..) ▶ libwhatsapp.so WCR C engine
                   builds the ENC body, URL = https://v.whatsapp.net + path ▶ MCI session ▶ Java DataTask ▶ Tigon ("WaMsysRequest: 1")
                   result via JniBridge.jnidispatch<sig> ▶ X.NAr ▶ X.Mz4 "WamsysRegistrationWrapper" callbacks A00..A0E
```

Kotlin yolunda bile native kütüphaneye girilir: `O52.A0v`, `WaMsysSetup/bootstrapForReg`'i (`X/1W1.A04`) başlatır ve `O52.A0W` native sinyal map'ini birleştirir. Seçici bayrakların varsayılanı `unknown`dır.

| Kütüphane | Kayıttaki rolü | Tier |
|---------|----------------------|------|
| `libwhatsapp.so` (24.944 dump'lanmış fonksiyon) | JNI tablosu (49 native), WCR (WhatsAppCoreRegistration) motoru, GPIA, bütünlük probları, string tablosu, mbedTLS AES-GCM, `curve25519_scalarmult` | found |
| `libwhatsappmerged.so` | MCF / MCI kapsayıcıları, base64 ve string API'leri; ML-KEM / Noise string'leri; kayıt mantığı yok | found / inferred |
| `libcurve25519.so` | `NativeCurve25519Provider` X25519 / XEdDSA / VOPRF native'leri | found |
| `libwasafe.so`, `libwasafedeps.so` | WASafe sinyalleri, WAFFLE ECIES (`WASafeDepsCrypto*`), `libwhatsapp.so`'dan dlsym ile çağrılır | found |
| `librust.so` | OPAQUE / vesta istemci string'leri, `jni_registration` (ilgisiz JNI crate'i); kayıt endpoint kodu yok | found / inferred |
| `libohai.so`, `libsodium.so`, `libvoprf-*.so`, `libtransparency.so`, `libvesta_client_jni.so` | kayıtta kullanım bulunamadı | found (yokluk) |
| `libSecureComponent.so` (tüketici split'i), `libdgw-tigon-service.so` | incelenmedi / rol ada dayalı | unknown |

`JniBridge` (`com/whatsapp/wamsys/JniBridge`) 97 metoda sahiptir: 49 `static native jvidispatch<sig>` (Java ▶ C, ilk int/long argüman bir seçicidir; `RegisterNatives` ile kayıtlı, stub VA'ları `0x444080..0x44ed20`) ve 48 Java statik'i, bunlardan 30'u ada göre aranan `jnidispatch<sig>` upcall'larıdır. `X/0fP` (AndroidRegistration callback'leri) boştur; sonuçlar `X/NAr` / `X/Mz4` üzerinden gelir. Java görev sınıfı `CountDownLatch.await(60000 ms)` üzerinde bloklanır (`found`).

| JNI ailesi / seçici (stub VA) | Java görevi / çağıran | Native istek | Tier |
|---------------------------------|--------------------|----------------|------|
| `IOOOOO` 0 (`0x44be40`) / 1 | `Mz7` / `O52.A06`, `O52.A0n` | `/v2/reg_onboard_abprop` / `/v2/challenge` | found |
| `IOOOOOOOOOO` 0 (`0x44c1b4`) / 1 | `MzC` (`O52.A0p`) / `MzB` | `/v2/exist` / `/v2/client_log` | found |
| `IIIIOOOOOOOOOOOO` (`0x44c758`) | `MzI` / `RequestCodeRepository` | `/v2/code` | found |
| `IOOOOOOOOOOOOO` (`0x44ce7c`) | `MzG` / `VerifyCodeRepository`, `O52.A0r/A0s` | `/v2/register` | found |
| `IIOOOOOOOOOO` (`0x44d204`) | `MzF` / `O52.A08` | `/v2/security` | found |
| `IOOOOOOO` 0..3 (`0x44d56c`) | `MzA`, `Mz8`, `MzH`/`MzE`, `Mz9` | `/v2/autoconf`, `/v2/wfs`, `/v2/consent`, `/v2/pre_pn_client_log` | found |
| `IOOOOOO` (`0x44de08`) / `IOOOOOOOOO` 0, 1 (`0x44e018`) | `Mz6` / `MzD` | `/v2/autoconf_verifier` / `/v2/device_logout_send`, `_fetch` | found |
| `IOOOO` 2 (`0x445ed0`) | `Mz5` / `O52.A0q` | `/v2/passkey_auth` | found |
| `IOO` 0, `IOOO` 0, `OOO` 0x10, `IIDOOOO` | `X/1W1.A04`, `O52.A0v`, `O52.A0W`, integrity-signals sınıfı | WCR yöneticisi başlatma (`0x4710d8`, `0x451a74`); PQ last-resort prekey üçlüsünü sakla; native cihaz / bütünlük sinyal map'i (`FUN_004579f4`); GPIA parametre üretimi (`0x4642d0`) | found |

Sonuç upcall'ları: `NAr.A00` pre_pn log, `A01` client log, `A02` passkey_auth, `A03` fetch, `A04` send, `A05` challenge, `A06` wfs, `A07` abprop, `A08` consent, `A09` exist (en büyük), `A0A` code, `A0B` register (`coexProducts` dahil), `A0C` security, `A0D` autoconf, `A0E` autoconf_verifier (`found`; seçici rolleri 1 ve 8-0xb inferred).

| VA | Ad (geri yüklenmiş) | Fonksiyon | Tier |
|----|-----------------|----------|------|
| `0x451a74` | `WCRManager_create` | registration id'yi, kimlik / imzalı prekey'i, auth key'i yükler | found |
| `0x467e3c`, `0x467fd8`, `0x467b08`, `0x4689ec` | `WCRBuildURL`, `_WCRRegistrationDoExecuteRequest`, `WCRCreateURLRequest`, `WCRBuildQueryString` | string-tablosu host + yol; MCI kuyruğuna ekle; gövde `ENC=<enc>` ile POST ve bayrak biti 0 ayarlıysa `&H=` (abprop, client_log, pre_pn log için bayrak 0); percent-encode edilmiş birleştirmeler | found |
| `0x468c18` | `WCREncryptQuery` | ephemeral X25519, gömülü 32 baytlık anahtarla ECDH, AES-GCM (`0x489f44`), URL-safe Base64 | found |
| `0x46aaa0`, `0x46ac0c`, `0x46ae60`, `0x46b0cc` | `WCRAddCommonParams`, `WCRAddIdAndBackupToken`, `WCRAddKeyBundleParams`, `WCRAddTokenAndAdId` | `cc`, `in`, `lg`, `lc`, `fdid`, `expid`, `access_session_id`; `id`, `backup_token`; key bundle; `token`, `advertising_id` | found |
| `0x46b16c`..`0x46ec24` | status / login-tipi / yanıt / reason / ban-alanı / yöntem-adı / `second_factor_methods` parser'ları | status kümesi {`ok`, `sent`, `fail`, `attached`, `verified`}; login tipi {`new`, `existing`}; 14 yöntem adı (`any`, `sms`, `voice`, `flash`, `autoconf`, `wa_old`, `captcha`, `email_otp`, `passkey`, ...); reason parser'ı 49 değere sahip | found |
| `0x48cb78`, `0x48d154` | `_WCIRetryingHTTPCreateMCIURLRequest`, `_WCIRetryingHTTPDataCompletionHandler` | `{PATH}` / `{QS}`'nin fronting yeniden yazımı; HTTP >= 500 / hatada yeniden deneme, yedek host `vx.whatsapp.net`; azami deneme ve backoff çözülmedi | found / unknown |
| `0x488578`, `0x89e1bc` | `WCIDecryptString(idx)`, `curve25519_scalarmult` | string-tablosu şifre çözme; X25519 ilkeli | found (ad inferred) |

Kotlin köprüsünün ötesindeki yalnızca-native status ve reason sözlüğü: status `verified`, yöntem `captcha`, reason'lar `app_store_age`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `challenge_email_start`, `disabled`, `flash_disabled`, `old_platform`, `biz_not_allowed`, `code_checkpoint` ve anahtarlar `icdc_*`, `wa_device_id`, `devices`, `ent_access_token`, `ent_canonical_fbid`, `invited_user_hash`, `idv_token` (bir ICDC cihaz-listesi şekli, görünüşe göre referanssız bir yol için; küme üyeliği olarak `found`, yorum inferred).

Şifreli native string tablosu: `FUN_00488578(idx)`, 104 girişli bir tablonun `idx` girdisinin şifresini çözer (mbedTLS ile AES-128-ECB, anahtar her girdinin yanında saklanır; gizlilik değil obfuscation, `inferred`). Çözülen sınıflar (`found`): endpoint yolları (`/v2/invite_preview` hariç 16 Java yolunun tümü; `/v2/acverify*` ikisinde de yok), `https://v.whatsapp.net`, `ENC`, `H`; dump'ta yükleyicisi bulunmayan girdiler (ulaşılabilirlik `unknown`): `/v2/captcha_verify`, `/v2/fb_icdc_fetch`, `/v2/fb_register_v2`, `/3p/interop_reg`, `/3p/interop_msgr_reg`, Meta ailesinin üç `reg-e2ee` host'u; WAM telemetri transportu (kayıt değil); root / emülatör / monkey prob yolları; APK-hash probu; bütünlük-sinyal anahtarları (`_dh`, `_lh`, `_ln`, `_iln`, `_isb`, `_is`, `_icr`, `_das`, `hwfp`, `_p`, `_ip`, `_n`, `_gg`, `_acg`, `_acj`, `_gi`, `_gp`, `_ga`, `_ge`, `_gs`, `em`, `ai`, `ap`, `ae`, `mu`, `mp`, `bi`, `sv`, `sb`, `su`, `aid`, `did`).

Native sinyal map'i (`OOO` sel 0x10, `FUN_004579f4`) Google-sinyal kopyalarını (`_gg`, `_gi`, `_gp`, `_ga`, `_ge`, `_gs`), otomasyon / boot id'sini, `su` / emülatör problarını, kütüphane ve uygulama hash'lerini, yüklü-kütüphane hash'lerini ve WASafe'den `em`'i toplar (WAJ config boolean'larıyla kapılanır). Değerler yorumlanmaz; hangi anahtarların `/v2/*` isteklerine ulaştığı `unknown`dır. GPIA istek öznitelikleri: `token`, `sha256`, `packageName`, `code`, `retries` (`0x465220`). Native kripto: 8.1 ile aynı sabitlenmiş sunucu anahtarı ve düzen; `libcurve25519.so` ve mbedTLS üzerinden Curve25519 / XEdDSA (`WESCryptoProviderGcmEncrypt` `0x489f44`); `KEMKeyPair.generateNative` ile ML-KEM-1024 prekey (`0x2e6e0c`); `libwhatsapp.so` / `librust.so` içinde OPAQUE durum makineleri (`WESOpaqueClient*`). REST çağrıları için native olarak kayıt Noise handshake'i yoktur. Kütüphane bulguları: [WA_NATIVE_LIBS.md](WA_NATIVE_LIBS.md).

---

## 14. Pre-registration surface

### 14.1 Surfaces and deep links
| Yüzey | Ne zaman çalışır / ağ | Handle | Tier |
|---------|---------------------|--------|------|
| Install-referrer ayrıştırma | Play kurulumundan sonra ilk başlatma; yok | `X/JyD` (Business `X/GtI`) | found |
| Kayda deep link'ler | tarayıcı / SMS / Instagram bağlantısı; `/v2/exist`'e kadar yok | `DeepLinkActivity`, `X/Hsh` | found |
| EULA / ToS / gizlilik | state 0; kabulde yok (`tos_version` sonraki isteklere eklenir) | `EULA`, `X/Nlw` | found |
| Telefon girişi ve doğrulama | state 1; doğrulamadan sonra `/v2/exist` | `RegisterPhone`, `X/JRK`, `X/18d` | found |
| Chatd öncesi AB prop'ları | exist civarında, günlük; `/v2/reg_onboard_abprop` | `O52.A06`, `PreChatdABPropsUseCase`, `X/OWi` | found |
| Grup-daveti önizlemesi | yeni kurulumda davet bağlantısı; `GET /v2/invite_preview` | `X/NpY`, `X/OfY` | found |
| Rıza / yaş | exist veya code rıza durumu döndürür; `/v2/consent` + MEX yaş op'ları | bridge `A06/A09/A0V`, `dobverification/*` | found |
| Ağ yedeği | HTTP / bağlantı hatası; fronting host'ları, `g-fallback`, kullanıcı proxy'si | `RetryingHttpClient`, `X/1UD`, `X/0h5` | found |

Deep link'ler (`found`): `https://v.whatsapp.com` ve `https://b.whatsapp.com` için App Links alias'ı `com.whatsapp.VerifyOtpDeepLink` ▶ `DeepLinkActivity`; `DEEP_LINK_WEB_SIGNUP` (6 haneli kod ▶ pref `web_registration_otp`, `context=web_registration`); `DEEP_LINK_SERVER_INVITE` (query `sc`, 10 alfanümerik ▶ `server_invite_otp`, `context=invite_registration`); `DEEP_LINK_UNBAN_OTP_AUTO_VERIFY` (query `ubc`, 6 hane ▶ `unban_otp`, `context=unban_registration`); `DEEP_LINK_USER_INVITE` (`/dl/code=<10 chars>`); proxy kurulumu, chat-transfer kodu, kod-bağlama ve indirme-atıf bağlantıları. Install-referrer anahtarları arasında `utm_source`, `wame_code`, `1on1_invite_code`, `invite_code` (▶ `GET /v2/invite_preview type=public_group`), `event_code`, `org_invite_token` (▶ `type=org`), `qr_code`, `pre_reg_gc` (▶ `type=group_creation`), `wsu` (▶ `web_registration_otp`), `server_invite_code`, `unban_code`, `wa_web_visit_id`, `bct` (backup token), kullanıcı-adı-talebi anahtarları vardır. Diğer filtreler: `WhatsAppVpcEntryActivity` (ebeveyn rızası), `TpalOAuthRedirectActivity`, `cuif.ConsentActivity`; yeniden etkileşim alıcıları `EnterPhoneNumberNotificationReceiver`, `OnboardingIncompleteReceiver`, `RegRetryVerificationReceiver`, `PreRegNotificationLearnMoreReceiver`. Ayrıntı: [WA_DEEP_LINKS.md](WA_DEEP_LINKS.md), [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md).

Ülke algılama ve doğrulama: `res/raw/countries.tsv` (243 satır x 24 sütun; ISO kodu, arama kodu, MCC listesi, izinli uzunluklar, trunk önekleri, biçim grupları, advertising-id kararında kullanılan ToS bölge sütunu `row` / `eu`); DEX içi libphonenumber kopyasıyla doğrulayıcılar `X/JRK.A00(cc, number)` (Business `X/GOM`); SIM'den varsayılan ülke; `/v2/exist`'ten önce numara-onay diyaloğu (`found`). EULA: gizlilik / şartlar bağlantıları, bölge metni, saat kontrolü (`EULA/clock-wrong`). Numara değiştirme: `ChangeNumberOverview` ▶ `ChangeNumber`, sonraki çağrılarda `old_phone_number`, kişileri bilgilendirme ekranları, `ChangeNumberManager.sendChangeNumber` (`X/1E4.A05`, notify stanza'sı unknown). Hesap silme: `DeleteAccountActivity` / `DeleteAccountV2Activity`, IQ `urn:xmpp:whatsapp:account` `<remove>` (`X/0zM.A01`; yanıt biçimi unknown), soğuk başlangıç state 6. PIN'i unuttum: `VerifyTwoFactorAuth.ForgotPinDialog`, `wipe_type` offline / full, `wipe_wait`'ten bekleme, `wipe_token` ile `/v2/security` sıfırlama. Build son kullanma: statik `Roadblocks/regularExpirationDate` (`X/0A7`) tüketici 2027-02-01, sunucunun ittiği `software_forced_expiration` bunu geçersiz kılar; `minSdkVersion 23`, `targetSdkVersion 37` (`found`).

### 14.2 `w:mex` operations around registration (doc_ids as in the research archive)

`WaMexCallBuilder` üzerinden Pando persisted query'leri; şema `whatsapp-android-mex` (www operasyonları: `whatsapp-android-www`); doc_id'ler 2.27.2.2 için Android katalog değerleridir (`found`, 2.26.49.6 kataloğuna karşı kontrol edildi). "(source)" işaretli değişkenler yalnızca üçüncü taraf bir istemci kaynağından gelir; iç içe yanıt alanları `unknown`; hiçbir şey `tested` değil. Mutation'lar doc_id'lerini eski kaynak değerlerinden 2.27.2.2'ye kadar korudu; query'ler değişti. Tam katalog ve rotasyon geçmişi: [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md).

| Operasyon | doc_id (2.27.2.2) | Değişkenler / yanıt kökü | Tier |
|-----------|-------------------|---------------------------|------|
| `HasPasswordQuery` | `25386132944400003` | yok; `xwa2_has_password` (kaynak değeri `25379221318423478` eski) | found |
| `SetPasswordMutation` / `CheckPasswordMutation` / `DeletePasswordMutation` | `33855141324134176` / `26881928138061632` / `27247058691550586` | `input{password, old_password?}` (source); `xwa2_set_password`, `xwa2_check_password`, `xwa2_delete_password` | found |
| `GetRegMethodsInfoQuery` | `28676776871949577` | yok; `xwa2_get_reg_methods_info`: `has_pin`, `password.has_password`, `eligibleForPinToPasswordUpgrade` | found |
| `GetTwofaQuery` / `SetTwofaMutation` | `27607098285573573` / `28092515560345874` | `device_id` (yerel bir string'in SHA-256'sı), `twofa_enabled` | found |
| `WaPasswordEncryptionKeyQuery`, `XfbWaCreatePasswordMutation`, `XfbWaChangePasswordMutation` (www) | `27318258844468227` / `36595298760118580` / `27534818572826036` | `encrypted_password` | found |
| `PasskeyExistResponseQuery` / `PasskeyListExistResponseQuery` | `29959071793682838` / `29302342196118997` | yok; `xwa2_passkey_exist_response`, `xwa2_passkey_list_exist_response` (eski kaynak değerleri eski) | found |
| `PasskeyRequestChallengeMutation` / `PasskeyVerifyChallengeMutation` / `PasskeyDeleteMutation` | `26311497405176139` / `26876394218624479` / `25225683640428243` | verify: `credential_id`, `authenticator_data`, `client_data_json`, `signature` (source); delete: `credential_id` | found |
| `RegistrationPasskeyStartRegisterMutation` / `FinishRegisterMutation` | `25415371271434748` / `24611221275218156` (artı `Enable` / `Disable` / `Clear` / `UpdateClientEncryptionStatus` `25147880151540247` / `27775237998742831` / `25111972538494859` / `24866837389649930`) | finish: `credential_id`, `attestation_object`, `client_data_json` (source) | found |
| `AddTrustedDeviceMutation` / `GetTrustedDevicesQuery` / `DeleteTrustedDeviceMutation` / `UntrustTrustedDeviceMutation` | `24522952587403287` / `27153479274308570` / `33867503889559538` / `26574930682133620` | `device_id`, `device_name`, `last_ts`, `latitude`, `longitude`; untrust `reason=REREG` (2.26.36.1); çağrı yeri `RegTrustedDeviceGraphQLHelper` | found |
| `GetRegistrationUpsells` / `GetDynamicRegistrationUpsells` / `RegistrationUpsellShown` / `RegistrationDynamicUpsellShown` | `7568663459923361` / `28809288025418238` / `25896605016620945` / `25435755019399064` | `upsell_id`; `xwa2_dynamic_reg_upsells` (eski adlar smali'de yok: inferred) | found |
| `RegAccountTransferVerifyTokenMutation`, `GetWaOldResponse` | `7580940708621318`, `25784374561179853` | `token`; yok (`expiry_tts`) | found |
| `GetAutoConfConfidenceChallenge` / `ValidateVerifierConfidence` | `25578301865133112` / `25879669248324812` | `autoconf_cf_last_ping`; `verifier_id`, `confidence`, `auth_challenge` | found |
| `AgeCollection` / `SubmitAge` / `GetAgeExperience` / `SetAgeExperienceMutation` | `28777969948525048` / `26049558371296621` / `39911998051779941` / `26051006311231325` | `input{birth_year, country?}` (source) | found |
| `GetUNKUAgeCollectionInfoQuery` / `WamoAfsAgeCollection` / `WaffleUserAgeCheckQuery` | `25889467174066434` / `26154657254175071` / `26764575806469446` | unknown (yalnızca sonuncunun çağrı yeri var) | found (3'ten 1'i) |
| `TosSetResult`, `FetchUserNoticesByID`, `WamoFetchAdhocNoticeById` | `25225843213776555`, `24915568951426291`, `24836056786043942` | `tos_id`, `result`, `notice_stage`, `dependent_id`; `notice_ids` | found |
| `VpcRequestConsent` / `VpcDecideConsent` / `VpcRedeemConsent` | `29459387233691016` / `27431173896580682` / `30279632131623655` | `action`, `token`, `scopes` | found |
| `GenerateLinkingDataBundle`, `GetCacheableUnlinkedDataBundle`, `GetUnlinkedDataBundle`, `GetDsbInfo`, `GetUnpauseWithoutFoaNonce` | `29616293324638717`, `28227909353555527`, `27312253971806041`, `24832343819719050`, `29267872862838654` | yok (NTA uygunluk alanları) | found |
| `WamoUserIdVersion` / `SetWamoUserIdVersion` | `7832084743535023` / `8148672891859281` | yok / `version` | found |
| `WWWGetNonceForCompanionDevice`, `WWWExchangeNonceForAccessToken`, `WWWTradeNonceForAccessTokens`, `WWWCreateAccessToken`, `WWWCreateUser`, `WWWDeleteUser`, `WWWGetCertificates`, `WWWValidateCanonicalUser` | `24635485196143064`, `25727187160203620`, `24184092467936760`, `7956082757804344`, `8548056818544135`, `7989555047767245`, `26134625216181237`, `26336216866031557` | `nonce`, `nonces`, `user_id`, `input`, `token` (ACS token ailesi) | found |
| `WWWTriggerAcountRecovery` (yazım WhatsApp'a aittir) | `24896267680055094` | `phone_number` (source); `nonce_encryption_key`, `use_case`, `registration_trace_id`, `request_id` (uygulama, [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) bölüm 9) | found |
| `AccountLogoutMutation` / `AccountLoginMutation` | `26863447609979194` / `27298465499757127` | `enabled_biometric`; çağrı yeri `LogoutManager` | found |
| `GetAccountEmailStateQuery` | `40577184611896434` | unknown; 2.27.2.2'de yeni (49.6 kataloğunda yok), smali string'i `X/5OF` içinde; kayıt bağlantısı addan inferred | found |
| `FetchReachoutTimelockQuery` / `RemoveAccountReachoutTimelock` | `28799938419666228` / `25040013452293167` | unknown | found |
| `GetPreRegGroupSetupQuery` / `GetPreRegGroupAddRequestsQuery` / `SendPreRegGroupInvitesMutation` | `30376131075307164` / `24289956657350147` / `29245962545093486` | `preRegGroupCreationCode`; `groupJid`, `phoneNumbers`, `emails` | found |
| `GetInviteInfo` / `GetWaMeLinkQuery` / `QRCodeScan` | `28739831402335149` / `28524705720558348` / `28094661400207385` | referrer'dan davet kodu | found |
| `GuestMetaConfigFetchMutation` (www) / `MobileConfigFetchQuery` / `MobileConfigConsistencyLoggingQuery` | `29849076458110414` / `38808546565425547` / `40810973575156506` | `unit_type` | found |
| `ReportSimStatus` | `36650869897861120` | `sim_status`, `force_logout`, `device_network_state`, `source` + sim yuvası telemetrisi (`SimStatusMexReporter`) | found |
| `UserCountryCodeGet`, `WaVerifyDeepLinkQuery` (www), `OhaiKeyConfigQuery` | `28521691434198653`, `29667450026226787`, `24125252010416736` | `input` (lid'ler); `platform`, `release_channel`, `url`; yok (kayıt sınıflarından referans yok) | found |

Yalnızca üçüncü taraf kaynakta bulunan id'ler (`GetImagineMeOnboarded` `25082125671408942`, `DeleteImagineMeOnboarding` `7106989772737677`) hiçbir birinci taraf katalogda ve 2.27.2.2'de yoktur; aynı kaynak `SelfContactsQuery`, `SuggestedContactsV2`, `UsyncQuery` için Android değerlerinden (`29166244983007672`, `29369474772663779`, `29124469490552615`) farklı başka id'ler sabit kodlar (build başına üçüncü bir farklı değer, dolayısıyla "WA Web ve Android" açıklaması desteklenmez). `CreateEnforcementAppeal` ve kişi operasyonları (`ContactsUploadMutation`, `ContactsBackupMutation`, `ContactsBackupQuery`, `UserCountryCodeGet`): [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md), [WA_USYNC.md](WA_USYNC.md).

---

## 15. Changes versus 2.26.36.1 / 2.26.49.6
| # | Delta | Yön | Tier |
|---|-------|-----------|------|
| 1 | 16 `/v2/*` yolu + `ENC` + `H` (XOR `0x12`); `/v2/acverify*` yok (49.6'da da); hesap-savunması onayı `/v2/device_logout_send` / `_fetch` ile; `reg_onboard_abprop` AB ön-alımıdır (yanlış eşlenmişti); `/v2/wfs` ve `/v2/invite_preview` mevcut (`invite_preview` 49.6'da eklendi) | düzeltildi | found |
| 2 | Gövde `ENC=` (+ `&H=` + `Authorization`); endpoint başına politika map'i `NJz` / `NfT`; fronting stratejili ve ikinci dereceden backoff'lu Kotlin yeniden deneme istemcisi (36.1 "üstel" diyordu) | yeni belgeleme | found |
| 3 | `pre_pn_client_log` dışındaki her bridge isteğinde key bundle (36.1: yalnızca register); `e_pq_last_resort_{id,val,sig}` yalnızca üçü de mevcutsa (49.6'da eklendi); `e_keytype` `{5}` yeniden okundu | düzeltildi | found |
| 4 | `token` parola girdisi = paket adı + paketlenmiş kaynak (36.1: yalnızca kaynak) | düzeltildi | found |
| 5 | `expid` = kalıcı `perf_device_id` (36.1: istek başına rastgele); `fdid` = `phoneid_id` rastgele UUID; `fid` = `phoneyid_id\|ts` | düzeltildi | found |
| 6 | Yanıt `type`: `new` / `existing`; `new_jid` yerine `login`; status `verified` yalnızca native parser'da | düzeltildi | found |
| 8 | Baz çizgisinden beri yeni param'lar: `client_metrics`, `gpia`, `cred_token`, `tos_version`, `entrypoint`, `old_phone_number`, SIM / cihaz telemetri bloğu, `recaptcha`, `vname`, `passkey_login_status`, `coex_*`, `lid_blocklist`, `sim_binding_warning`, `next_method_required` | yeni | found |
| 9 | UI paketi `app/`, `verification/`, `core/`, `ui/task/` altında yeniden yapılandırıldı (`com.whatsapp.registration.ui.task`, düz adlar; 36.1: `p152ui/task`); yeni `simbinding/*`, `RegLinkChoiceActivity`, `NtaPhoneNumberPicker`, `DeepLinkAutoVerifyUseCase`, `RequestServerDrivenOtpCodeBottomSheetFragment`, `PreChatdABPropsUseCase`, passkey / parola / QP upsell sınıfları | yapısal | found |
| 10 | Yöntem seçimi sunucu güdümlüdür (`fallback_methods`, `recommended_method`, `num_visible_dbs_methods`); sms / voice / flash / wa_old'a karşı 15+ token | genişletildi | found |
| 11 | Bridge harfleri 36.1'e göre yeniden sıralandı; `generateAuthCodeStandalone` / `verifyAuthCodeStandalone` yok | eski 36.1 tablosu | found |
| 12 | LID yaşam döngüsü (`RegistrationManager/lid-lifecycle/*`): register'dan sonra `login` ve `lid` ikisi de gerekli; chatd kullanıcı adı LID olabilir | yeni | found |
| 13 | Noise 12-desen tablosu değişmedi; prologue `57 41 06 03` `X/1jx.A04`'te okundu (önceki research archive kaynakları `[5,2]` ve `[5,3]` konusunda çelişiyordu); edge header'ı `45 44 00 01` | netleştirildi | found |
| 15 | Yeni `w:mex` op `GetAccountEmailStateQuery`; kayıt alanındaki doc_id'lerden yalnızca `SuggestedContactsV2` yeniden değişti | yeni | found |
| 16 | Bridge, key bundle, push string'leri ve davranış için Business 2.27.2.2 okundu (bölüm 12); statik build son kullanma 2027-02-01 | yeni | found |

Host'lar değişmedi (`v.whatsapp.net`); önceki ağaçlar 2.20 / 2.23 4 endpoint'in tam XOR URL'lerini tutuyordu, 2.24+ taban + göreli yollar, 2.25 `rupload.facebook.com` ekledi (geçmiş). Kayıt paketi sınıf sayıları: 2.20.13 21, 2.23.10.74 45, 2.24.1.71 67, 2.25.20.83 146, 2.27.2.2 131. Build'ler arası sınıf-id haritası (handle ile): endpoint tablosu `X/Now` (2.27) / `X/LSC` (49.6) / `AbstractC40286Hkc` (36.1); key-bundle yardımcısı `X/NrP` / `X/LVl` / `C40430HnC`; Noise tablosu `X/1l2` / `smali/X/1X5` / `C40491kT`; AuthKeyStore `X/18W` (Business `X/187`); URL tablosu `X/0qC` (`X/0pz`); DNS map'i `X/WCo`; token `X/NVz` (`X/Ftd`); son kullanma `X/0A7` (`X/09v`). Build'ler arası sürüm geçmişi: [WA_VERSION_CHANGES.md](WA_VERSION_CHANGES.md).

---

## 16. Unknowns and open questions
| # | Öğe | Neden unknown |
|---|------|-------------|
| U1 | Her endpoint'in sunucu davranışı: zorunlu ve isteğe bağlı param'lar, eksikliğin etkisi, istemci string'lerinin ötesinde status / reason semantiği, hız sınırı değerleri, bekleme merdivenleri, sınırlar; `H`, `Authorization`, `token`, `gpia`, `cert`, key bundle, telemetri alanlarının sunucu tarafı kullanımı; bir ENC istisnasından sonra düz-query yedeğinin kabulü | hiçbir şey gönderilmedi, yakalama yok |
| U2 | AB / config id'lerinin `0x60ba`, `0x60bb`, `0xa6ad`, `0xea9`, `0x859e`, `0x78e`, `0x81a..0x81f`, `0x9625`, `0x69ab`, `0x945e`, `0x9f31` canlı değerleri ve varsayılanları (dolayısıyla üretim varsayılanının Kotlin mi WAMSYS mi olduğu ve çalışma zamanındaki `H` imzası / anahtar algoritması); AB id'lerinin 41786, 47286, 35178, 30037, 30038, 30589, 32520, 39149, 36568, 38641, 14434, 42669, 16644 adları; `0x63dd`'nin bir bayrak mı iki mi olduğu | çalışma zamanında sunulur / katalog girdisi yok |
| U3 | Tigon'un kayıt POST'u için pin kümesini uygulayıp uygulamadığı; POST'un `v.whatsapp.net`'i `X/1TI` + `X/WCo` yedek IP'leri üzerinden çözümleyip çözümlemediği; Tigon istek timeout'u; `WAUserAgentInterceptor`'ın UA'yı yeniden yazıp yazmadığı; yinelenen-header davranışı; WAMSYS native yeniden deneme politikası | native stack, çözülmedi |
| U4 | `/v2/security` ile via-register doğrulamasını seçen ikinci bayrak (AB `0x6667` dışında); `O52.A0n` (challenge) ve `O52.A0s` (ikinci faktör) tarafından eklenen çift adları | argümanlar izlenmedi |
| U5 | Native extras map'inin (`jvidispatchOOO` sel 0x10) anahtarları ve hangilerinin `/v2/*`'a ulaştığı; seçiciler 7 / 0xa; yalnızca-native `/v2/captcha_verify`, `/v2/fb_icdc_fetch`, `/v2/fb_register_v2`, `/3p/interop_*`, `reg-e2ee*` host'larının ulaşılabilirliği | `RegisterNatives` dispatch'i, dump'ta yükleyici yok |
| U6 | `WAJIntegrityCreateEncryptedStringUsingKey` çıktısının düzeni; `libwasafe.so`'nun probladığı adlar; durum kodları `0x564d01..0a`; `gpia` token'dan param'a dönüşümü; native AES-GCM çağrısının AAD'si; JNI içinde ML-KEM anahtar üretimi entropisi; imzalı `e_pq_last_resort_val`'in serileştirmesi | obfuscate edilmiş / okunmadı |
| U7 | Parola zarfı `O52.A0L`'nin, 2FA PIN depolamasının (`18c.A02`) şifresi; `foa_backup_token`'ın kaynak sınıfı; `appeal_token`, `dob`, `hasav`, `entered`, `image_blob`, `audio_blob`, `aux_attributes`, `param`, `ent_access_token`, `ent_canonical_fbid`, `passkey_aaguid` biçimi; `client_capabilities` / `client_start_message` / `auth_response` / `encrypted_verifier_data` blob yapısı | kısmi okumalar, opak veya UI tarafından ayarlı |
| U8 | 6'nın (setter), 16, 27, 28, 30, 35, 48'in state adları; 55'in setter'ları; `Mxp.A4r`'ın status-2 dalı; reason'ın exist status 23 ve 25'e eşlenmesi; `link_choice`, `first_dbs_eligible`, `verify_pn_device`, `flash_type` semantiği; `second_factor_methods` sıralaması; `reset_method`'un nasıl seçildiği | belirsizliği olmayan kanıt yok, etiketsiz int'ler / diziler |
| U9 | `verify_pn` IQ'sunun üretimde etkin olup olmadığı (`useEmailPNOtpIq` kapısı); `SetAuthkeyIq` şekli; numara değiştirme notify stanza'sı; hesap silme `remove` yanıtı; `wsu` / indirme bağlantılarının tam URL şekli | kapı çözülmedi, çıkarılmadı |
| U10 | `/v2/acverify*`'ın başka adlar altında aynı çağrılar olup olmadığı; `possible_migration` (2.27.2.2'de tam string değil); `RegAccountTransferRequestCodeMutation` (bulunamadı); `/v2/invite_preview`'ın önizlemenin ötesindeki rolü; kullanıcı proxy'sinin `/v2/*` HTTP'ye uygulanıp uygulanmadığı; herhangi bir kayıt relay yolunun var olup olmadığı | eski Java yok, yalnızca yokluk |
| U11 | `rc`, `rc2`, `jest_e2e`, `suma`, `eu`, `pid`'in anlamı; "PAA" ve "UNKU" açılımları; silent-auth mekaniği (TS.43, hücresel bağlama, timeout'lar); SMS Retriever yeniden başlatma sınırı; hesap-transferi yoklama sınırı; 2.27.2.2'nin 7.1'in ötesinde bir yöntem ekleyip eklemediği; `enc_*` push alanlarının OTP'yi sarıp sarmadığı | yalnızca literaller / yeniden okunmadı |
| U12 | Flash kodu = arayan numaranın sondaki rakamları ve uzunluğu; `type=1`'in (`WA_TWO_FA_CONTACT_POINT`, code ve register'dan `cc` / `in`'i kaldırır) neyi adreslediği; `GetAccountEmailStateQuery` değişkenleri, yanıtı ve kayıtla ilişkisi; tüm mex operasyonlarının değişkenleri ve iç içe yanıt alanları (Argo tipli) | yalnızca yapı / çıkarılmadı |
| U13 | Business sunucu davranışı ve `ClientPayload` farkları; güncel bir Android build'inde native `libwhatsapp.so` WCR davranışı; 2.27.2.2'de birincil Signal DB düzeni | yalnızca statik fark |


Research archive açı dosyaları arasındaki, çözülmüş artık çelişkiler: attestation alias varsayılanı (config-varsayılan map'i ile dinamik alias oluşturucu farklı değerler tutar, bkz. 8.2); `fdid` kökeni (rastgele UUID, `X/1d3`); Noise prologue (`X/1jx.A04`'te bulundu); `_gp` (Java'da yok, native string tablosunda var); `0x60bb` (`0x60ba` ile birlikte `O52.A0h`'yi besleyen config bool'u); silent-auth timeout'ları Tigon sabitlerini `0x3a98` / `0x7530` yeniden kullanır (`0x1388` rolü unknown). Herhangi bir `tested` yükseltmesi için ENC düzeninin, Noise takviminin ve `token`'ın canlı yakalama karşılaştırması gerekir.

---

## 17. Notes and limits

Yalnızca statik analiz. Hiçbir trafik yakalanmadı veya araya girilmedi; istek serileştirme ayrıntıları, sunucu eşikleri ve başarı davranışı gözlemlenmedi. Bu rapor, kayıt protokolünün şeklini belgeleme ve savunma için anlatır. Doğrulamayı, hız sınırlarını, ban'ları veya attestation'ı aşmak için hiçbir prosedür içermez ve `token`'ın tarif sabitlerini, anahtar materyalini, sunucu açık anahtarlarını, keystore alias'larını ve kimlik bilgilerini tasarım gereği dışarıda bırakır. Kendi 2.27.2.2 kontrollerimiz endpoint tablosunu, key bundle'ı, 46 reason string'ini, bridge parser'ı başına yanıt anahtarlarını, push string'lerini, native dump'ları, Business varlığını ve mex doc_id'lerini kapsar; geri kalan her şey eski sürüm etiketini taşır.

Temel ayrımlar:

| Karıştırmayın | Şununla | Fark |
|----------------|------|------------|
| Bu rapor (`/v2/*` HTTPS) | companion eşleştirme | companion cihazlar chatd'ye null JID ve eşleştirme verisiyle bağlanır; OTP yok |
| `/v2/*` kaydı | `w:mex` hesap operasyonları | farklı transport ve id'ler; mex kümesi kaydın çevresindeki hesap yönetimidir |
| Yanıtlardaki `login` / `lid` | `ent_*` alanları | `login` telefon numarası JID'idir; `ent_access_token` / `ent_canonical_fbid` Meta kanonik kullanıcısına aittir |
| `security_code` (kayıt kilidi PIN'i) | `code` (OTP) | ikisi de `/v2/register`'a gönderilir; PIN ikinci turdur |
| `token` istek param'ı | `gpia` | `token` bir build kanıtıdır; `gpia`, AB `0xea9` ile kapılanmış bir Play Integrity token'ıdır |
| `H` + `Authorization` | `token` | donanım destekli istek imzası ve zinciri, build başına HMAC'e karşı |
| Hesap-savunması cihaz onayı | hesap kurtarma (`WWWTriggerAcountRecovery`) | ilki bir numarayı yeni telefona taşır, ikincisi Meta kanonik kimlik bilgilerini yeniden oluşturur |
| `authkey` | `e_ident` | `authkey` chatd Noise statik anahtarıdır, `e_ident` Signal kimlik anahtarıdır |
| Yalnızca-native `/v2/captcha_verify`, `/3p/interop_*` string'leri | 16 yollu Java tablosu | yalnızca şifreli native string tablosunda var; ulaşılabilirlik unknown |
