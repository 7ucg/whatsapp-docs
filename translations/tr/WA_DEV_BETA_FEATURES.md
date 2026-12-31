<!-- src-sha1: 7e2bbc1fa501638f657c6b7aa07b68cdef056147 -->
# WhatsApp Beta, Debug ve Geliştirici Özellikleri — Full RE Report
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** Tüketici `com.whatsapp` ve Business `com.whatsapp.w4b` 2.27.2.2 içindeki beta, debug, geliştirici, dahili (çalışan/dogfood), test/mock, tanılama ve henüz yayınlanmamış özellikler: etkinleştirme mekanizmaları (AB props, prefs, intent'ler, sistem özellikleri, build kapıları), doğrulanmış özellik kataloğu, var olup kapalı olan özellikler, tüketici ile Business farkları, beta kanalı ve build sona erme süresi, tuzaklar, sınırlar

---

## 1. Genel Bakış

İki build'in statik taraması (tüketici `AppShell`, Business `SmbAppShell`, ikisi de 2.27.2.2, apktool ağaçları). Soru: kodda hangi beta/debug/geliştirici/dahili/test/tanılama/dark özellikler var, her birini ne kapılıyor ve derlenmiş varsayılan nedir. Kaynak: research archive `Etc/dev-beta-features-2.27.2.2/` (13 açı taraması, 349 özellik anahtarı, 40 grupta 240'ı derinlemesine doğrulanmış; tarama ve derin dosya çeliştiğinde derin dosya geçerlidir). Hiçbir şey cihazda veya sunucuda çalıştırılmadı: hiçbir satır `tested` değildir.

### 1.1 Kısa cevaplar

| Soru | Cevap | Katman |
|---|---|---|
| Debug'lanabilir build mi? | Hayır. İki manifest'te de `android:debuggable="false"`, `android:testOnly` yok | found |
| Gizli çevirici kodları? | Yok. İki manifest'te de sıfır `android_secret_code` / `SECRET_CODE` intent filtresi | found |
| Build tipi bayrakları | Meta harness sınıfı `com.facebook.endtoend.EndToEnd`, `isDebugBuild`, `isPerfTestBuild`, `isE2EBuild`, `isInternalBuild`, `isSapienzBuild`, `isLionheadBuild` değerlerini loglar, hepsi false (başlangıçta "Not debug build") | found |
| Canlı geliştirici/dahili yüzeyleri ne açar? | Sunucudan gelen AB props: tek bir resolver üzerinden sayısal kod, derlenmiş varsayılan neredeyse her zaman `false`. Normal bir kurulumda istemci tarafında bunları çeviren hiçbir şey yok | found (mekanizma), unknown (hesap başına sunucu değeri) |
| Meta-dahili debug hub'ı | Çıkarılmış. `DebugToolsActivity`, Wamo debug ekranları, WAMO dogfooding hub'ı, `com.whatsapp.debug.*` yalnızca menü işleyicileri veya başlatma noktaları olarak var; sınıflar iki APK'nın hiçbir dex'inde yok | found |
| Etkisiz kancalar (inert hooks) | Release kodunun okuduğu ama uygulamanın hiçbir şeyin yazmadığı prefs, intent extra'ları, işaret dosyaları ve sistem özellikleri. Yalnızca uygulamaya özel depolamaya veya cihaz shell'ine erişimle çevrilebilir | found (okuyucular, yazıcı yok), unknown (dinamik/JNI yazıcılar) |
| Beta kanalı var mı? | Evet. Sabitler `release_channel=beta`, `app_build=beta`; About "Version 2.27.2.2 (Beta)" gösterir; derlenmiş sona erme 2027-02-01 06:05:08 UTC (Business 06:06:54), build zamanından 47 gün sonra | found; Play beta kanalı inferred |
| Kullanıcıya dönük opt-in'ler | Ayarlar > "Early access to features" (Oxygen grubu `wa_public_beta`, AB 22039, yalnızca tüketicide işlevsel) ve dahili bir "Join Beta" / "Become a dogfooder" satırı (AB 22822). İkisi de varsayılan olarak gizli | found |

### 1.2 Özellik sınıfları

| Tür | Anlamı |
|---|---|
| debug UI | Geliştiriciler için ekran, overlay, menü öğesi veya hareket |
| internal row | Normal bir ekranın içindeki çalışan/dogfood satırı |
| beta program | Opt-in, QA oturumu veya kanal işareti |
| dev tool | Yerel override veya araç |
| endpoint override | Staging/tier/host seçer |
| test hook | Test kodunun okuduğu pref, extra, dosya veya özellik |
| build gate | Derleme zamanı veya manifest olgusu |
| diagnostic | Loglama, hata raporlama, crash/ANR |
| dark feature | Gönderilmiş ürün kodu, varsayılan kapalı |
| mechanism | Diğer satırların bağlı olduğu altyapı (kendisi bir özellik değil) |

### 1.3 Bu rapor için kanıt kuralları

- Katmanlar `IMPORTANT.md`'ye göredir: `found` = alıntılanan smali/res/manifest/native string'lerinde okundu; `inferred` = found olgulardan çıkarıldı; `unknown` = belirlenmedi. "found (code), inferred (audience)" = kod yolu okundu, kimin için olduğu çıkarım.
- "Default" = derlenmiş varsayılan (tüketici tablosu `X/07U`, Business `X/07H`; 45720 kodu dışında değer olarak aynı). Hesap başına canlı sunucu değeri her AB prop için `unknown`'dır.
- AB prop adları 2.26.35.8 legacy kataloğundan sayısal kodla eşleştirilerek gelir; kodların yalnızca %43,7'sinin adı var, adlar 2.27.2.2 için `inferred`, kodlar `found`.
- smali'de "Absent" = `rg` sonucu yok; dinamik veya JNI erişimi dışlanmaz, yani yokluk `unknown`'dır, false değil.
- Business native kütüphaneleri superpack `libs.so` içinde paketlidir ve açılmadı: Business'ın native tarafıyla ilgili her ifade `unknown`'dır.
- Karartılmış kimlikler (`X/07T`, ...) bu 2.27.2.2 build'inde çözülmüş işaretçilerdir ve build başına döner. Kararlı tutamaçlar: string'ler, pref anahtarları, manifest adları, AB kodları.
- Bu rapor kodun nasıl kapılandığını anlatır. Ban'ları, kimlik doğrulamayı, attestation'ı veya sunucu tarafı korumaları aşmanın yöntemi değildir.

---

## 2. Etkinleştirme mekanizmaları

### 2.1 AB props ve MobileConfig (ana anahtar)

| Parça | Ayrıntı (2.27.2.2) | Katman |
|---|---|---|
| Resolver | Tüketici `X/07T` (abstract), beş derlenmiş varsayılan harita tutan alt sınıf `X/07U`; Business `X/07G` ve `X/07H`. Tipli okumalar: `A1J(code)` bool, `A0n` int, `A0v` string, `A13` JSON, `A0l` float | found |
| Yerel depo | SharedPreferences dosyası `ab-props`, ondalık kod başına bir anahtar. Saklanan değer kazanır, yoksa derlenmiş varsayılan (`X/07T.A08` içindeki tam geri dönüş sırası kontrol edilmedi) | found |
| Sunucu yazma yolu | `abt` ad alanında hash'li IQ `get`, yenileme (`ab_props:sys:refresh`) tarafından yazılır | found |
| Crash-loop geri alma | Bir crash sayacında iki kurtarma: saklanan dosya 5'te geri takas edilir, 10'da bir sonraki adım | found |
| Varsayılan tablo şekli (tüketici) | 24.599 kod: bool 19.404 (1.614 `true`, 17.790 `false`), int 3.898, string 929, JSON 184, float 184. Legacy adında KILL/KILLSWITCH geçen 50 prop varsayılan `true` | found |
| Tipli descriptor'lar | Bir production ve bir debug varsayılanı taşır; debug varsayılanı 1.108 prop için production'dan farklıdır (Business 1.118) ama debug yuvası release'te hiç okunmaz: ölü veri | found |
| Tamper hash | `X/19R`, `ab-props` dosyasını hash'ler (`ab_props:`, `prop_override:`, `mc_expo:` anahtarları hariç) ve şifreli saklar; UI yok | found (sweep-level) |
| Bu bir geliştirici override'ı değildir | `ab-props` prefs'leri sunucunun atadığı değerlerin önbelleğidir | found |

**"Dahili" dalların kilidini açan kimlik prop'ları** (hepsi varsayılan `false`, sunucu atar; adlar `inferred`):

| Kod | Hex | Legacy ad | Kapıladığı yerler (1777 ve 2945 için okuma noktaları bulundu; geri kalanların etkileri adlardan inferred) |
|---|---|---|---|
| 1777 | 0x6f1 | IS_META_EMPLOYEE_OR_INTERNAL_TESTER | Ana anahtar: Private Processing (TEE) tier satırı ve dahili özellik diyaloğu, bug-bash rotası ve oturum ön yüklemesi, dahili bug-report varyantı |
| 2945 | 0xb81 | IS_INTERNAL_TESTER | Ödemeler sunucu ülke override IQ'su |
| 1570 | 0x622 | IS_META_EMPLOYEE | Çalışan dalları |
| 12978 | 0x32b2 | IS_EMPLOYEE_ACCOUNT | Debug-info yüklemesindeki ekstralar |
| 13886 | 0x363e | WAMO_IS_INTERNAL_TESTER | WAMO-dahili dallar (hub'ın kendisi çıkarılmış) |
| 549 | 0x225 | BLOKS_IS_EMPLOYEE_ANDROID | Bloks çalışan dalları |

Okumaların çoğu yalnızca sunuculara gönderilen etiketlerdir, özellik kapısı değildir (etkiler inferred).

**MobileConfig overrides tablosu.** Meta `MobileConfigOverridesTableHolder` (JNI `mobileconfig-jni`), varsa init sırasında parametre başına yerel bir overrides dosyası yükler (`hasOverridesFile()`; bool/int/string/experiment override'ları). Uygulama içi yazıcı yok, normal kurulumda dosya yok, dilbilgisi ve konum çözülmedi; native kontrol yalnızca tüketici kütüphanesinde doğrulandı (found; dilbilgisi unknown).

**Bug-bash varyantları ve `override-abprops` bağlantısı etkisizdir.** Bug-bash oturumu AB-prop `variants` taşıyabilir, ama uygulayıcı çıkarılmış bir stub'dır (§6.3). `override-abprops` hostu eşleşir ve 0x9a rotasına yönlendirilir, bu da etkisiz bir `finish()`'tir; ayrıştırıcı yok.

### 2.2 Yerel override yolları (AB props değil)

| Yol | Nerede | Etki | Release'te yazıcı | Katman |
|---|---|---|---|---|
| Pref `pref_tee_tier_override`, dosya `tee_prefs` | Tüketici `X/0u9`, Business `X/0tu` | Private Processing tier'ı PROD veya STAGING (DEBUG filtrelenir) | Private Processing ayar satırı (yalnızca AB 1777 ile görünür) ve "Internal Feature" onay diyaloğu | found |
| `pref_tee_debug_config_overrides(_enable)` | TEE istek işleyicileri | Debug istek/yapılandırma override'ları | bulunamadı (yalnızca okuyucular; onu yazan menü öğeleri hiç oluşturulmaz) | found |
| `aura_flags_prefs`, anahtarlar `flag_override_<AB code>` | Aura Flags sheet'i | Aura kapılamasının fayda başına override'ı | Sheet'in kendisi, yalnızca AB 0x63c7 == 16767 ile erişilebilir | found |
| Dosya `<filesDir>/debug_chat_host` (serileştirilmiş String) | Tüketici `X/1TP`, Business `X/1Sp`, her chat bağlantısında okunur | Chat hostunu override eder | yok | found |
| `labyrinth_debug` / `debug_toasts_enabled` | Labyrinth yığını (tüketici) | Debug toast'ları | yok | found |
| `pref_dogfooding_enabled`, `pref_mocking_enabled`, `payments_sandbox` | `com.whatsapp_payment_preferences` | Ödemeler ülke-desteği override'ı; sandbox parametresi `payment_dev_cycle=dev` | yok | found |
| `voip_prefs` / `debug_force_show_codec_avatar_consent` | VoIP UI | Codec-avatar onay ekranını zorlar | yok | found |
| `mock_acs_reqeust` (sic) | DI takası | Mock istek sağlayıcı ("ACS" anlamı inferred) | yok | found / inferred |
| `pref_skip_cert_verification` | RA-TLS (libohai) | Okunur ve atılır; native bayrak ctx+0xab2'ye kadar izlendi; bu build'de aktif bir bypass değil | yok | found |
| Business `ae_precheck_debug_override_ineligible`, `maiba_onboarding_prefs` anahtarları, BBPro skip-delay pref'i | Business prefs | Uygunluğu / sıklığı / atlama gecikmesini zorlar | BBPro: `PremiumMessagesMainActivity` içinde 100+ gizli menü kimlikleri; diğerleri yok | found |
| `debug_afi_bypass_server_eligibility` | WAMO / AFI | AB 0x72bc kill switch'i (29372, varsayılan `true`) ile etkisizleştirilmiş | yok | found |
| Sunucu `get-country-override` IQ'su | Ödemeler init `X/Jv5` | Ödemeler ülke override'ı | sunucu, yalnızca AB 2945 true iken | found |

### 2.3 Intent'ler ve deep link'ler

| Giriş | Hedef | Kapı | Durum | Katman |
|---|---|---|---|---|
| Tek segmentli bir `bugbash` URL'sinin yol formu (`feature_id`, `feature_name` zorunlu; `variants`, `min_versions`, `category` isteğe bağlı) | `DeepLinkActivity` rota 0xEA, bir bug-bash oturumunu kalıcılaştırır | Cihazda hesap ve AB 1777 | Yalnızca dahili test hesapları için çalışır; `whatsapp://bugbash` manifest formu ölüdür (sınıflandırıcı rota döndürmez, işleyici o şemayı düşürür) | found; web-link formu autoVerify filtresinden inferred |
| `whatsapp-consumer://override-abprops`, `whatsapp-smb://override-abprops` | Rota 0x9a | yok | Eşleşir, etkisiz `finish()`; hiçbir AB değeri uygulanamaz | found |
| `wajest://test?action=jest_auto_login` | `RegisterPhone` / logout menülerindeki oluşturucular | yok | İki manifest'te de `wajest` şeması ve `JestE2EDeepLinkActivity` yok: etkisiz | found |
| `whatsapp-smb://biz-ai-hub/review-chats?...&mock_scenario=...`, `/appointments/mock` | Maiba mock rotaları | Yalnızca Business, Business Maiba kapıları | Mock veri yolları, kapalı | found |
| `whatsapp://caravan`, `whatsapp://smartglasses`, `incognito` bağlantıları, code-linking bağlantısı (nonce `adl_deep_link_nonce`) | Sahnelenmiş ürün bağlantıları | Özellik başına AB | Kapalı (kapı kapalıyken caravan finish eder) | found |
| Yalnızca açık intent'li activity'ler (filtre yok, exported değil) | `BackupDebugActivity`, `ManagedAccountDebug*Activity`, `DogfooderDiagnosticsActivity`, `InAppBugReportingActivity`, Business `com.facebook.react.devsupport.DevSettingsActivity` | yok | Kodda başlatıcı yok (yokluk found; dinamik başlatma dışlanmaz) | found |
| Exported ama çağıranı denetlenen | `WhatsAppBugReportingBridgeActivity` (filtre yok), `InstrumentationAuthActivity` / `InstrumentationService` | Meta güvenilir-çağıran izin listesi (imza/paket) | Yalnızca izin listesindeki Meta imzalı paketler çağırabilir | found |
| Uygulama içi oluşturucusu olmayan intent extra'ları / fragment argümanları | `debug_shared_device_prototype` (artı AB 0x8669), `debug_force_smb_intro`, `extra_debug_skip_server_call` (PMA mezuniyeti, tüketici), `skip_device_binding` | extra mevcut | kapalı | found |
| Deep-link reddetme tablosu | `DeepLinkActivity` 81 durumlu reddetme-nedeni tablosu, bağlantı başına AB kapısı; önce yeni "DFA" resolver denenir, geri dönüş olarak legacy switch | bağlantı başına | mekanizma | found |

### 2.4 Sistem özellikleri, işaret dosyaları, ortam

| Ad | Okuyan | Etki | Gerektirir | Katman |
|---|---|---|---|---|
| `fb.running_e2e`, `persist.fb.running_e2e` (Android veya Java özelliği == "true") | `EndToEnd.isRunningEndToEndTest`, `X/08m` | Meta test modu: mock satın alma, E2E proxy anahtarları, yaş-toplama atlama, header enjeksiyonu | ayrıcalıklı özellik yazma | found |
| `files/allow_config_load` (root'a ait düzenli dosya) + `systemproperties` nesneli `files/e2e/config.json` | `EndToEnd.<clinit>` | Java özelliklerini herhangi bir şey okumadan önce ayarlar | root'a ait işaret dosyası | found |
| `fb.e2e.webdriver_config` (Java) | GraphQL istek oluşturucuları | `X-FB-E2E-Config` header'ını ekler | E2E modu, boş olmayan değer | found |
| `wa.e2e.isAgeCollectionE2ETest` (Java) | Kayıt işleyicileri | Yaş-toplama adımını atlar (`supports_paa=1` bağlantısı inferred) | Java özelliği + E2E modu | found |
| `wa.e2e.injectSyntheticPcm` | `JNIUtils.getE2eInjectSyntheticPcm` | Native bayrak `e2e_inject_synthetic_pcm` (native etki unknown) | özellik | found (Java), unknown (native) |
| `debug.wa.parallel_export_override` | Chat-migrasyon dışa aktarıcısı | `1`/`true` paralel parça dışa aktarımını zorlar, diğer boş olmayanlar sıralıyı zorlar, ayarsızsa AB 0x77cf (30671) izlenir | shell/root | found |
| `debug.wa.osmosis_override` | `X/NnG` | iOS'tan Android'e OS düzeyinde veri aktarımı kullanılabilirliğini zorlar/reddeder | shell/root | found |
| TEE fwdproxy hostname özelliği | `TeeTigonHttpClient` | OHTTP/TEE trafiğini bir proxy hostu üzerinden yönlendirir, yalnızca E2E modu içinde danışılır | E2E modu + özellik | found |
| `debug.fbsystrace.*`, `fb.enable_class_coverage`, `fb.throw_on_class_load`, `fb.running_sapienz`, `fb.report_source=jest_e2e` | Meta altyapı sınıfları | İzleme, sınıf-kapsama loglama, harness işaretleri | özellik | found |
| Native ortam `GLOG_*`, `FB_UNWIND_*` | libglog / libfbunwindstack | Log ayrıntı düzeyi/dizini | süreç ortamı; uygulama hiç `Os.setenv` çağırmaz | found (sweep-level) |

Platform notu (inferred): sistem özelliklerini ayarlamak veya uygulamaya özel prefs'i düzenlemek shell/root düzeyi erişim gerektirir. Bunlar test-altyapısı kancalarıdır, kullanıcı özellikleri değil.

### 2.5 Build, manifest ve kimlik kapıları

| Kapı | Olgu | Katman |
|---|---|---|
| Uygulama bayrakları | `debuggable=false`, `testOnly` yok; tüketici `gwpAsanMode` API 31+'da 1 (Business `default`); `hasFragileUserData`; tüketici `largeHeap` false, Business true | found |
| `BuildConfig` yok | İki ağaçta da uygulama düzeyinde `BuildConfig` sınıfı yok; build tipi string literal'leri ve harness sabitleriyle ifade edilir | found |
| Beta işaretleri | Deney kullanıcı-bilgi haritasında `app_build=beta`, `release_channel=beta`, `app_version=2.27.2.2` (`X/NZZ` tüketici, `platform=smba` ile `X/Fxc` Business); About string'i "Version %s (Beta)"; telemetri `app_is_beta_release` | found |
| Yükleyici kapısı | Sağlayıcı fabrikası her kurulumda yükleyici paketini Google Play ile karşılaştırır | found |
| Meta işaret uygulaması | Sabitlenmiş bir Meta anahtarıyla imzalı ve `com.meta.testing.group` meta-data'sı taşıyan kurulu `com.meta.testing` paketi deney grubunu besler | found (code), unknown (device) |
| Debug imzalı giyilebilir güveni | `stella_debug` paket güveni ve `SocketClientTransport` debug-sunucu geri dönüşü, WhatsApp'ın kendisinin bir geliştirici anahtarıyla imzalanmasını gerektirir | found |
| Play Billing test yoldaşı | Kütüphane yolu (billing-eap) yalnızca uygulama meta-data'sı `enableBillingOverridesTesting` true ise kullanılır; meta-data iki manifest'te de yok: ölü | found |
| Exopackage dex geri dönüşü | Dex yükleyicide iki Buck exopackage kancası; ilk arama başarısız olmalı, burada olmuyor | found |
| Dextricks GK deneyleri | dex-yükleyici/ART anahtarlarını adlandıran 35 sabit (ör. `disable_dex_verifier`), işaret/GK dosyaları | found |
| Debug'da DCC sertifika kontrolü | AB 23916 (0x5d6c) `ANDROID_DCC_CERT_CHECK_ON_DEBUG_ENABLED`, varsayılan `true`, Java okuyucusu yok (etkisiz) | found |
| Ağ güvenliği yapılandırması | İki uygulamada bayt bayt aynı: `base-config` cleartext izinli, güven çıpaları `system` ve `user` (user girdisi `overridePins="true"`); `facebook.com`, `instagram.com`, `jiomart.com`, `hatch-api.meta.ai` domain-config'leri cleartext kapalı; `whatsapp.com`, `whatsapp.net`, `wa.me`, `wl.co` 22'li bir pin kümesi taşır. Taban çıpaları miras alan pin kümesi platform kurallarından inferred. Aynı blok 2.25.20.83'te var, 2.24.1.71'de yok. Yalnızca platform HTTP yığınlarını yönetir; Noise/chatd soketi kapsanmaz (inferred). Statik okuma, hiç trafik gözlenmedi | found / inferred |
| Kimlik sezgileri (istemci tarafı, yalnızca mekanizma) | QPL yükleme işçisi `is_employee` / `is_tester` etiketler (kurgusal-555 tarzı ve dahili-alan-adı kimlikleri); AB 20700 açıkken kişi filtresi personel gibi görünen kişileri düşürür; passkey katmanı bir test-numarası desenini özel durum olarak ele alır | found |

### 2.6 Gizli hareketler ve menü öğeleri

Çevirici kodu yok. Erişilebilir hareketlerin hepsi AB kapılıdır:

| Hareket / öğe | Kapı | Katman |
|---|---|---|
| Telefonu sallamak (rage shake) | AB 0x1128 (4392) dahili; AB 0x278f (10127) genel artı kullanıcı pref'i | found |
| Bir ses notuna uzun basmak | AB 0x21b8 (8632) ve ana transkripsiyon AB 0xb4a (2890) | found |
| Bir tasarım-sistemi liste satırına uzun basmak | AB 0x1eac (7852) artı satır başına layout özniteliği (792 satırın 219'unda ayarlı) | found |
| Durum görüntüleyici taşma menüsü "Media Quality" | AB 15770 | found |
| Chat-yedekleme ayarları taşma menüsü "Backup Info" | AB 0x8ac5 (35525), Sapienz altında değil | found |
| Aura taşma menüsü "Aura Flags" | AB 0x63c7 (25543) 16767'ye eşit | found |
| `menuitem_debug_new`, `menuitem_wamo_afs_dogfooding_hub`, `menuitem_psp_test_tool`, Business "Email Debug logs" işleyicileri | Menü üreticisi veya DI bağlaması (0x21f) yok | found |

---

## 3. Özellik kataloğu (doğrulanmış)

Farklı özellik başına bir satır; yinelenen derin-dosya girdileri birleştirildi. **APK:** C tüketici, B Business.

### 3.1 Uygulama içi debug yüzeyleri ve dahili satırlar

| Özellik | Tür | APK | Ne yapar | Nasıl etkinleşir | Varsayılan | Katman |
|---|---|---|---|---|---|---|
| Backup Info (`BackupDebugActivity`) | debug UI | C+B | Salt okunur rapor: AB props, yedek boyutu tahmini, depolama banner durumu, panoya kopyalama | Chat yedekleme ayarları menü öğesi, AB 0x8ac5 | kapalı | found |
| PTT transkripsiyon "[Debug Only]" eylemleri | debug UI | C+B | Ses notuna uzun basma: transkripsiyonu temizle, debug transkripti, uzun notlar için yalnızca-manuel mod | AB 0x21b8 VE ana AB 0xb4a | kapalı | found |
| WDS liste-öğesi debug paneli | debug UI | C+B | Tasarım-sistemi satırlarında uzun basma debug paneli | AB 0x1eac VE satır başına öznitelik | kapalı | found |
| Durum kitle sıralayıcı debug satırı | debug UI | C+B | Durum kitle seçicisinde debug başlığı | AB 0x52b1 (21169) | kapalı | found |
| Yüzey başına debug menü öğeleri | debug UI | C+B | Durum görüntüleyicide bir canlı öğe "Media Quality"; diğer 7 debug öğesi yalnızca işleyici | AB 15770 | kapalı | found |
| Video debug overlay'i (`FbVideoDebugDialog`, Hero oynatıcı) | debug UI | C+B | Oynatıcı iç durumlarıyla metin overlay'i | AB 20031 (0x4e3f) | kapalı | found |
| Dahili grup göstergesi | internal row | C+B | Grup adının altında "INTERNAL" rozeti | AB 18109 (0x46bd) VE grup nesnesindeki grup başına bayrak | gizli | found |
| ARCI / Hera log yükseltmesi | diagnostic | C | Giyilebilir (`com.meta.wearable.warp`) yığınının log ayrıntısını yükseltir, periyodik bağlantı-istatistik loglamasını başlatır; UI yok ("debug view" etiketi yanlış bir adlandırmadır) | AB 9245 (0x241d), üç noktada okunur | kapalı | found |
| Aura Flags sheet'i ve abonelik simülasyonu | dev tool | C+B | Aura (WhatsApp Plus / Meta One) fayda bayraklarının yerel override'ı; "WA+ Simulation Mode" | Menü AB 0x63c7 == 16767 gerektirir; simülasyon AB 26086 (0x65e6) gerektirir | kapalı | found |
| Private Processing "internal features" satırı ve onay diyaloğu | internal row | C+B | TEE tier override'ını STAGING yapan ayar satırı; yalnızca çalışanlara onay diyaloğu | AB 1777; diyalog ayrıca tier override'ının olmamasını, AI TEE grubu ToS'unu, grupta Meta AI botunu gerektirir | gizli | found |
| Dahili "Log out" satırı (artı legacy "[Internal][Old]" varyantı) | internal row | C+B | Ayarlar > Hesap oturum kapatma, sakla-veya-sil diyaloğuyla | AB 16405 (0x4015) true ve birincil-logout AB 28385 false; 28385 kapalıyken legacy satır | gizli | found |
| Meta AI kalite-raporu simgesi | internal row | C+B | Yan-chat başlık çubuğunda / eylem çubuğunda, Meta AI bayrağıyla dahili hata formunu açan böcek simgesi | AB 23833 (0x5d19) / 0x5ad9 (23257) | kapalı | found |
| Sunucu ülke override'ı (ödemeler) | internal row | C+B | `PaymentsCountryManager` sunucudan bir ülke override'ı ister | AB 2945 | kapalı | found |
| Business arama dahili dogfooding | internal row | C+B | Genel aramada business yüzeyi için zorla-aç override'ı | AB 6743 (0x1a57); isteğe bağlı string 6744 token'ı, engelleme listesi 6777 | kapalı | found |
| Çalışanları önerilerden kaldır | internal row | C+B | Personel gibi görünen kişileri öneri sıralamasından filtreler | AB 20700 (0x50dc) | kapalı | found |
| Dogfood kapılı instrumentation bağlama | internal row | C+B | Exported `InstrumentationAuthActivity`'nin ürün-hattı kapıları (akıllı gözlük yoldaş kaydı, CRSC v3 / QR) | Sunucu AB artı `device_type` / `pairing_mode` extra'ları gönderen güvenilir Meta imzalı çağıran | kapalı | found (kapılar), inferred (amaç) |
| Animasyonlu emoji dogfood varlıkları | test hook | C+B | Yalnızca-emoji mesajları için alternatif animasyon varlık kimlikleri | AB 12495 (0x30cf); UI veya build kontrolü yok | kapalı | found |
| `SAVE_CAPTURE_INTERNAL` | internal row | C+B | Kamera fotoğraf görevi çekimleri dahili bir hedefe kaydeder | yalnızca AB 401; build veya çalışan kontrolü yok | kapalı | found |
| Hatch "[Debug Only]" Feed/Goals sekmeleri | debug UI | C+B | Muse ajan chat bilgisinde debug sekmeleri ve ekranları (`HatchFeedActivity`, `HatchGoalsActivity`) | `isEnabled()` sabit false: etkinleştirilemez | kapalı | found |

### 3.2 Hata raporlama ve tanılama

| Özellik | Tür | APK | Ne yapar | Nasıl etkinleşir | Varsayılan | Katman |
|---|---|---|---|---|---|---|
| Uygulama içi hata raporlama yığını | internal row | C+B | `InAppBugReportingActivity`, `BugReportingCategoriesActivity`, `WAAIBugReportingActivity`; dahili varyant ("fishfooding" kategorisi, "feature in development" anahtarı), rage shake, yükleme işçileri, MEX submit mutation'ı | Dahili: AB 2090 (0x82a) + 18303 (0x477f); rage shake 4392 / 10127 (+ 19892 bottom-sheet varyantı); Yardım girişi AB 18302; çevrimdışı engelleme AB 18501 (varsayılan `true`) | kapalı | found (code), inferred (audience) |
| Uygulamalar arası hata-raporu köprüsü | dev tool | C+B | Exported `WhatsAppBugReportingBridgeActivity`, Meta birinci taraf uygulamaları için WhatsApp loglarını yükler | Açık intent artı Meta güvenilir-çağıran kontrolü | yalnızca izin listesindeki çağıranlar çağırabilir | found |
| Yardım "Share logs" grubu | diagnostic | C+B | Gizli Yardım satırları: son logları paylaş (10 dk, 2 sa), tüm loglar, özel aralık | Gizli ViewStub; AB kapısı | kapalı | found |
| `DogfooderDiagnosticsActivity` | diagnostic | C+B | Ghost-view/crash türü olayların cihaz üstü listesi artı rapor gönderimi (önek "[DogfooderDiagnostics]") | Kodda başlatıcı ve olay yazıcısı yok | uyuyor | found |
| Labyrinth debug deposu | dev tool | C | Labyrinth (mesaj senkronu/yedekleme) yığını için debug toast'ları ve AB 40520/40521 anahtarları; `LabyrinthJniBridge` içinde yoldaş test-mesajı yolu | Pref dosyası `labyrinth_debug`, anahtar `debug_toasts_enabled`; yazıcı yok | kapalı | found |
| VoIP debug/mock parametreleri | test hook | C (native) | Debug/mock anlamlı native struct alanları (ayrıntılı loglama, FEC karar logu, zaman serisi) | Sunucu voip_settings'ten teslim inferred; Business kütüphanesi paketli | kapalı | found (strings), inferred |
| VoIP çağrı-yakalama noktaları, ağ koşullandırıcı, debug-build prefs | diagnostic | C+B (native C) | Java'da medya dökümünün alıcı tarafı var (RAW_CAPTURED, OUTGOING_ENCODED, ...); koşullandırıcı getter'ları native stub'lar; `getDebugVoipRecord*` stub'ları false döndürür | Native/sunucu güdümlü; Java tetikleyicisi yok | kapalı | found |
| Çağrı debug overlay layout'u, AR motoru debug overlay'i, Breakpad crash test kancaları, öksüz JNI export'ları | debug UI | C+B | Java çağıranı olmayan layout'lar/native'ler (`cycleDebugOverlaySetup`, `panicInRust()`, `sigsegvInRust()`) | Yok: sabit-kapalı argümanlar, inflater yok | ölü | found |
| Şeffaflık debug anahtar kimlikleri | test hook | C+B | libtransparency anahtar kimlikleri `odml_debug`, `odml_staging`, `fa_job_debug`, `nativeVerifyTransparency`'ye politika string'leri olarak | Politika string'i; prod politikası kullanılır | prod | found |

### 3.3 Uç nokta, tier ve ortam override'ları

| Özellik | Tür | APK | Ne yapar | Nasıl etkinleşir | Varsayılan | Katman |
|---|---|---|---|---|---|---|
| TEE tier seçimi | endpoint override | C+B | PROD / STAGING / DEBUG enum'u Private Processing uç noktalarını seçer; DEBUG UI ile seçilemez; 16 OHAI istemci politikası (`WaTeeTLSSession`) | `pref_tee_tier_override` + AB 1777 | PROD | found |
| TEE küme tier ataması | mechanism | C+B | App-state eylemi `teeClusterAssignmentAction` (alan 103) küme kimliği, anahtar, tier string'i taşır; yerel override yalnızca STAGING | Senkronlanan eylem | PROD | found |
| TEE debug yapılandırma override'ları, incognito dahili ayarlar | dev tool | C+B | TEE istemci yapılandırmasının yerel override'ları; Meta AI incognito dahili ayarlar activity'si | Ana anahtar artı liste/diyalog; override pref'i için yazıcı yok | kapalı | found |
| OHAI staging politikaları, Hatch chip izin-listesi ortamları | endpoint override | C (native) | Staging girdili libohai politika tablosu; libwhatsappmerged içinde `HatchChipAllowlistVerifier` için ortam adları | Tier seçimi / native yapılandırma; Business kütüphaneleri paketli | PROD / unknown | found (strings) |
| TEE fwdproxy özelliği, E2E Tigon proxy anahtarları | endpoint override | C+B | OHTTP/TEE trafiği için kullanılan Tigon HTTP istemcisinin proxy hostu | Yalnızca E2E modu içinde (taramadan düzeltildi) | kapalı | found |
| Ses TEE staging uç noktası | endpoint override | C+B | `VoiceTeeHttpSignalingHandler` bir staging uç noktasını hedefleyebilir | Koruma string'i, tier/E2E kapılı | kapalı | found |
| `debug_chat_host` dosyası | endpoint override | C+B | Her bağlantıda chat hostunu override eder | `<filesDir>` içinde serileştirilmiş String (uygulama-verisi yazması gerekir) | yok | found |
| RN Relay sandbox alt alan adı | endpoint override | B | `RelayAPIConfigModule.setSandbox("<label>")` GraphQL hostunu bir sandbox alt alan adına geçirir | JS tarafı çağrı; çağıranlar unknown | kapalı | found (yöntem), unknown (çağıranlar) |
| Pix sandbox passkey RP, `RequestStream` sandbox stub'ı | endpoint override | C+B | `PixNativePaymentsEnabler` içinde sandbox relying-party sabitleri; gerçek zamanlı istemci sandbox seçiminin Java stub'ı | Sabitler / stub | kapalı | found |
| Test numaraları için passkey dev RP | test hook | C+B | Hesap kimliği bir test-numarası desenine uyduğunda bir dev WebAuthn relying-party kimliği döndürür (yalnızca mekanizma) | Hesap kimliği deseni | normal hesaplar için prod RP | found |
| MobileConfig overrides tablosu | mechanism | C+B | Bkz. §2.1 | Dosya; uygulama içi yazıcı yok | kapalı | found |

### 3.4 Test kancaları ve harness

| Özellik | Tür | APK | Ne yapar | Nasıl etkinleşir | Varsayılan | Katman |
|---|---|---|---|---|---|---|
| Meta `EndToEnd` harness'i | test hook | C+B | Mod bayrakları, yapılandırma yükleyici, test override'ları; 13 başvuran sınıf; build-tipi bayrakları sabitlere katlanmış | `fb.running_e2e` özelliği, veya root'a ait işaret + `e2e/config.json` (§2.4) | kapalı | found |
| E2E-modu etkileri | test hook | C+B | Mock uygulama içi satın alma (`is_mock_purchase`), yaş-toplama atlama, `X-FB-E2E-Config` header'ı, sentetik PCM bayrağı. SSL hatalarında `proceed()` yapabilecek `X/TAS` izin listesi hiç doldurulmaz (dal ulaşılamaz görünür); Bloks payload-boyutu sinyali E2E ile etkinleştirilmez, bastırılır | E2E modu (§2.4) | kapalı | found |
| Jest E2E deep link'leri, Coex reonboard Jest bayrağı | test hook | C+B / B | Şeması veya activity'si olmayan `wajest://` oluşturucuları; Business `CoexAutomaticReonboardingManager` test-başarısızlık dalı | Etkisiz; AB 22984 (0x59c8) | etkisiz / kapalı | found |
| MobileConfig E2E test kancaları, `REG_HTTP_MOCKING_ENABLED` | test hook | C+B | `sessionbasedMcE2ETestValues`, prereg test okuması; AB 4126'nın yalnızca varsayılan-tablo girdisi ve eşlemesi var (okuyucu yok) | AB 0x7237 (29239) vb.; build kontrolü yok | kapalı | found |
| Play Billing test yoldaşı | test hook | C+B | Billing Lab override istemcisi | Meta-data `enableBillingOverridesTesting` (yok) | kapalı, ölü | found |
| `com.meta.testing` işaret uygulaması, `stella_debug` güveni, Exopackage, Dextricks GK | test hook | C+B (stella C, kısmen B) | Bkz. §2.5 | İşaret uygulaması / dev-imzalı build / GK dosyaları | kapalı | found (code), unknown (device) |
| `debug.wa.*` özellik override'ları | test hook | C+B | Osmosis kullanılabilirliği ve paralel chat-dışa-aktarma zorlaması (yansımalı `SystemProperties` okuyucusu `X/05i`) | Shell/root özelliği | ayarsız | found |
| Gizli debug prefs/extras paketi | test hook | C+B | `debug_force_smb_intro`, `debug_afi_bypass_server_eligibility`, `debug_key_validity_ms` (ölü), `debug_simulate_new_years_day`, shared-device prototipi (+AB 0x8669), codec-avatar onayı, `skip_device_binding`, Muse FAB zorlanmış pref'i, `extra_debug_skip_server_call` (C), `psp_test_tool_enabled` (C) | Birer okuması olan, yazıcısı olmayan prefs/extras/dosyalar | kapalı | found |
| Ödemeler dogfood/mocking ve sandbox | test hook | C+B | `pref_dogfooding_enabled` / `pref_mocking_enabled` ülke-desteği override'ı (ödemeler uygunluğu `X/15n` ailesine ait), `payments_sandbox` `payment_dev_cycle=dev` ekler | Prefs, yazıcı yok | kapalı | found |
| Hindistan UPI test araçları | dev tool | C (B yalnızca menü kimliği) | PSP test aracı, bill-pay ortamı, ön-kontrol-atlama prop'ları | Eksik olan menü-ekleyen kod gerekir; AB props | PSP aracı kapalı; bill-pay prod; ön-kontrol-atlama açık | found |
| Garmin WAG debug menü prop'u | test hook | C (Java) | `wag_enable_debug_menu`, saat uygulamasına döndürülen çevre-birim prop kümesinin bir boolean'ıdır | Native kural tablosu karar verir | kapalı | found / inferred |
| Hera `MockRawAudioSource/Sink`, `SocketClientTransport` geri dönüşü | test hook | C | libsmartglasses-bundle içinde giyilebilir yığınında mock ses; debug-sunucu soket servisi | Başka çağıran yok / dev-imzalı WhatsApp | kapalı, ölü | found (probe), inferred |
| Aletheia mock/yük-testi istek alanları | dark feature | C+B | `AletheiaRequest`, `mockSoteriaLookup`, `loadTestQps`, `loadTestRunningPeriodInSec` taşır; bunları dolduran istemci kodu yok | bulunamadı | unknown | found (sweep-level) |

### 3.5 Çıkarılmış, ölü veya etkisiz (yalnızca string, işleyici veya kaynak olarak mevcut)

| Özellik | APK | Durum | Katman |
|---|---|---|---|
| `DebugToolsActivity`, Wamo debug ekranları (`WamoStatusDebugActivity` dahil), WAMO dogfooding hub'ı (`wamo_dogfooding_hub_prefs`), debug drawer pref kayıt defteri, `com.whatsapp.debug.*` | C+B | Sınıflar her APK'nın 16 dex dosyasının hiçbirinde yok; başlatma noktaları ve menü işleyicileri kalmış (`RegisterPhone`, `RegisterName`, Kişiler/Ana menüleri, mevcut olmayan bir sınıfa korumasız `startActivity` yapan "BCall" balon tıklaması) | found |
| `ManagedAccountDebug*Activity` ("Debug Connections", passcode-auth testi) | C+B | Mevcut, başlatıcı yok; yalnızca açık intent | found |
| Ayarlar "[Internal] Debug" satırı | C+B | ViewStub hiç inflate edilmez | found |
| Öksüz debug kaynakları (çağrı overlay layout'u, "[Internal] Set location to Colombia", sticker "[DEBUG]" araçları, zoom kontrolleri) | C+B | Inflater/çağıran yok | found |
| "Debug IG Native Auth" menü öğesi (native auth'un kendisi için AB 26751) | B | Görünmez öğe; onu görünür kılan kod yok | found |
| "Email Debug logs" menü öğesi | B | İsteğe bağlı DI bağlaması 0x21f gerekir; build'de uygulama yok | found + inferred |
| `override-abprops` bağlantısı, Jest bağlantıları, bug-bash varyant uygulayıcısı | C+B | Bkz. §2.3 | found |
| `SqliteShell` onarımı | C+B | Geliştirici özelliği değil: yedek geri yükleme sırasında olağan DB kurtarma | found |

### 3.6 Yalnızca Business özellikleri

| Özellik | Tür | Ne yapar | Nasıl etkinleşir | Varsayılan | Katman |
|---|---|---|---|---|---|
| React Native `DevSettingsActivity` ("Debug Settings") | dev tool | Stok RN `PreferenceActivity`; RN webview-debug ve RTL test prop'ları | Yalnızca açık intent (`exported=false`, filtre yok) | kapalı | found |
| Insights v2 LIVE/MOCK kaynağı | test hook | `MockMetricsSource`; MOCK seçmek release'te exception fırlatır | Dev UI (ölü) | yalnızca live | found |
| Organize-your-day mock senaryoları, sahte Maiba randevu/OAuth depoları | test hook | `MaibaReviewChatsActivity` üzerinde `mock_scenario` parametresi, sahte QP kaynağı, `/appointments/mock` rotaları | `whatsapp-smb://biz-ai-hub/...` | kapalı / etkisiz | found |
| BBPro gönderim gecikmesini atlama | dev tool | "For you" yayın karuselinin gecikmesini atlar | 100+ gizli menü kimlikleri bir pref yazar | kapalı | found |
| CTWA debug kalite anketi, AE ön-kontrol override'ı, Maiba eğitim banner override'ları | test hook | Anketi / uygun-olmayan ön-kontrolü / sıklığı zorlar | Debug prefs, yazıcı yok | kapalı | found |
| Maiba "Test your AI" demo modu (`MaibaDemoModeActivity`), Google profil demo akışı | dark feature | Üretime-hazır simüle edilmiş ajan konuşması; "Demo flow - production will use Google OAuth" ve "Mock multiple locations" içeren oluşturma ekranı | Sunucu kapılı / kapı unknown | unknown / kapalı | found |
| Biz alerts UI debug modu | ab prop | alerts deposunda okunan `BIZ_ALERTS_ENBALE_UI_DEBUGGING_MODE` (sic) | Sunucu AB | kapalı | found (sweep-level) |

### 3.7 Geliştirici özelliği olmayanlar (debug altına dosyalamayın)

`ab-props` prefs'leri, AB yenileme/geri alma/okuma yolu, QPL dahili test-kullanıcısı etiketleme, production URL şemaları (58 host), izin listesindeki Meta uygulamaları için exported bağlama giriş noktaları (`WFL_IPC`), Meta birinci taraf istemcileri (akıllı gözlükler) için Instrumentation köprüsü, `Billing BUAT` RN rotaları, kullanıcı proxy ayarı, ağ güvenliği yapılandırması, `SqliteShell` onarımı, Play yükleyici kapısı. Derin geçiş başına karar: production veya altyapı.

---

## 4. Var olan ama açık olmayan özellikler

Derlenmiş varsayılanı kapalı, kill switch'li veya ulaşılabilir girişi olmayan gönderilmiş kod. "Turn-on" = kodun gerektirdiği şey; herhangi bir hesabın bunu alıp almadığı `unknown`'dır.

| Özellik | APK | Kapı | Kodun gerektirdiği | Varsayılan | Katman |
|---|---|---|---|---|---|
| AI sticker'lar ("Imagine") | C+B | AB 0xa3c8 (41928) | Sunucu true, bot şartları kabul edilmiş, uygunluk sorgusu eligible; `AiStickerImagine*` işlemleri 2.27.2.2'de yeni | kapalı | found |
| Caravan "Travel eSIM" | C | `X/Bo6.A00` (isteğe bağlı modül bağlı, reşit olmayan değil, AB 0x9ac6 / 39622; detay ekranı 0xada7) | Sunucu uygunluğu ELIGIBLE; kapalıyken `whatsapp://caravan` finish eder | kapalı | found |
| Grup Muse ajanı | C+B | `X/2ML.A08` isGroupMuseMemberAccessEnabled; AB 33864 (prod false), 37866 | Sunucu prop'ları çevirir; her üyenin yeterince yeni bir istemcisi olmalı | kapalı | found |
| Muse davet-kodu onboarding / upsell | C+B | AB 0xb501 (46337), 0x98d8 (39128), 0x93e7 (37863) | Sunucu; çok sayıda uygunluk reddi (under_18, business_app, companion_device, ...) | kapalı | found |
| Hatch (Muse) ajan paketi | C+B | 50 activity (`exported=false`); AB kodlarına bağlı 9 `ai_hatch_*` bayrağı (ör. 37223, 37854, 38652, 39093); 36472, 36027 için debug-varsayılan-true ölü veridir | Sunucu | kapalı | found (varlık), inferred (amaç) |
| Channels'tan Chats'e geçiş | C+B | AB 37159 (0x9127) true ve 0x9129 (37161) false; `NewsletterMigrationDestinationsQuery` anlık görüntüsü | Sunucu | kapalı | found |
| Aura / WhatsApp Plus / Meta One | C+B (promo C) | AB 23270 (0x5ae6) açık, kill switch 28345 (0x6eb9) kapalı; fayda başına prop'lar | Hesap/promo başına sunucu | kapalı | found |
| Meta AI incognito chat | C+B | AB 29865 (0x74a9) ve oturum yöneticisi; bağlantılar `whatsapp-consumer://incognito`, `whatsapp-smb://incognito` | Sunucu | kapalı | found |
| Android Auto `CarAppService` (2 servis) | C+B | `enabled=false`; `CarServiceEnabler` (gearhead kontrolü) | Çalışma zamanı etkinleştiricisi artı AB | kapalı | found |
| Meta AI giriş noktaları (karo, metin eylemi, widget; 5 bileşen) | C (B boş stub'lar) | Reconciler'larla değiştirilen devre dışı bileşenler | Çalışma zamanı reconciler'ları, AB | kapalı | found |
| Android'den iOS'a dışa aktarma (`ExportMigrationActivity/Provider`, Move to iOS el sıkışması) | C (B yalnızca kod) | Devre dışı bileşenler | Çalışma zamanı etkinleştiricisi / AB | kapalı | found |
| Code-linking deep link'i | C+B | Nonce `adl_deep_link_nonce` yalnızca tüketici `/altLinkingPrefillRequest` tarafından oluşturulur | Tüketici akışı | kapalı | found |
| Shared-device onboarding ("[Internal test]" metni) | C+B | AB 0x8669 (34409) artı extra `debug_shared_device_prototype` | Sunucu artı extra | kapalı | found |
| Semantik arama gömmeleri | C+B | AB 0x62cf (25295): kişi-adı gömme indeksleme işi | Sunucu | kapalı | found |
| İsteğe bağlı geçmiş senkronu (Android beta) | C+B | AB 0x1027 (4135) beta varyantı veya 0xd09 (3337) | Sunucu; birincil, bağlı bir cihazın isteğini yanıtlar ve `history_sync_on_demand` duyurur | kapalı | found |
| CAWC beta test dalı | C+B | AB 20087 (0x4e77) ve bir çağrı-seçeneği reklam bağlantısı | Click-to-WhatsApp reklamları çağrı bağlantı akışında deney dalı (kullanıcı betası değil, kullanıma sunma adlandırması) | kapalı | found |
| Kullanıcı adları (oluştur, ayır, ara) | C+B | AB 4745, 20189, 15956 | Sunucu | kapalı | found (sweep-level) |
| Listeler zamanlaması | C+B | Descriptor 47577 (0xb9d9); senkron eylemi `labelScheduleAction` (105) | Sunucu | kapalı | found (sweep-level) |
| Business: Maiba AI paketi (53 bileşen), coexistence, Meta Verified, BBPro | B | Özellik başına AB, çoğunlukla varsayılan false; giriş `whatsapp-smb://biz-ai-hub` | Sunucu | kapalı/unknown | found |

**Gönderilmiş varsayılanı `true` olan kill switch'ler** (sunucu çevirene kadar özellik açık kalır): legacy adında KILL/KILLSWITCH geçen 50 prop (ör. 1934, 2337, 4015, 11985, 24866; her okuma noktasındaki polarite kontrol edilmedi), 0x72bc (AFI bypass kill switch'i), 17586 `BLOKS_ENABLE_DEBUG_ERROR_NOTIFICATION`, 23916 DCC sertifika kontrolü (okuyucu yok), `OVERRIDE_INTERACTIVE_MESSAGE_TYPE_STRING_ENABLED`.

---

## 5. Tüketici ve Business

Aynı kod, farklı karartılmış kimlikler. AB varsayılan tabloları 45720 kodu dışında değer olarak aynıdır. Ortak: `EndToEnd` harness'i, AB makinesi, TEE tier deposu, bug-bash, hata raporlama, Backup/ManagedAccount debug activity'leri, çıkarılmış debug modülü. Manifest: 1.122 tüketici / 1.304 Business bileşeni; 306 yalnızca Business, 124 yalnızca tüketici. GraphQL: yalnızca Business 234 işlem, yalnızca tüketici 28. AB okumaları: yalnızca Business 546 kod, yalnızca tüketici 298, ortak 4.250.

| Yalnızca Business'ta | Yalnızca tüketicide |
|---|---|
| React Native yığını: `DevSettingsActivity`, `RelayAPIConfigModule.setSandbox`, RN webview-debug/RTL kancaları | Labyrinth debug deposu ve yoldaş test mesajı |
| Insights LIVE/MOCK, Organize-day mock senaryoları, sahte Maiba depoları | Caravan Travel eSIM |
| Maiba "Test your AI", eğitim-banner override'ları, BBPro skip-delay, CTWA debug anketi, AE ön-kontrol override'ı | Hera/ARCI giyilebilir log yükseltmesi (AB 9245), `MockRawAudioSource/Sink`, Java'da Garmin WAG kural tablosu, `SocketClientTransport` debug-sunucu geri dönüşü |
| "Debug IG Native Auth", "Email Debug logs", Google profil demo akışı, coex reonboard Jest bayrağı, biz-alerts UI debug | Hindistan UPI test aracı pref'i `psp_test_tool_enabled` (B: yalnızca menü kimliği ve işleyici) |
| Kayıt "beta is full" mesajı (sunucu kodu 0x11, sınırlı sürüm, kayıt işleyicisi `X/FOv`) | `PmaGraduationNuxActivity` debug atlama, iOS-dışa-aktarma activity/sağlayıcısı, Orbit/piksel sağlayıcı bileşenleri |
| Deney haritasında `platform=smba`; `largeHeap` true | Meta AI karo/metin-eylemi reconciler'ları gerçekten çalışır (Business: boş stub'lar) |

Beta mekaniğindeki farklar:

| Öğe | Tüketici | Business |
|---|---|---|
| Early access (Oxygen) opt-in | AB 22039 true ve bir AppManager cihaz kimliği varsa işlevsel | Aynı ekran; opt-in/out/kullanılabilirlik coroutine'leri koşulsuz "no AppManager device ID, device cannot enroll" loglar; literal `wa_public_beta` Business smali'sinde yok |
| Süresi dolmuş diyalogda "Leave Testing Program" | Her zaman gösterilir (`X/IWu` görünür yapar) | Gizli (`X/FKY` GONE yapar) |
| Sona erme sabiti | 2027-02-01 06:05:08 UTC | 2027-02-01 06:06:54 UTC |
| Dogfood bağlantısı | `df_android` kısa bağlantısı | `df_smb` kısa bağlantısı |
| Native taraf | 89 kütüphanenin Ghidra dökümleri | superpack içinde paketli, `unknown` |

---

## 6. Beta programı ve sona erme mekaniği

### 6.1 Bu build'i neyin beta olarak tanımladığı

| İşaret | Değer | Katman |
|---|---|---|
| About ekranı | "Version 2.27.2.2 (Beta)" (derleme zamanı literal'i) | found |
| Deney kullanıcı-bilgi haritası | `app_build=beta`, `release_channel=beta`, `app_version=2.27.2.2` | found |
| Telemetri | `app_is_beta_release` | found |
| Bug-bash minimum-sürüm eşleştirme | Platform `android`, build tipi `beta`, sürüm literal'i `2.27.2.2` sabit kodlu | found |
| Deep-link reddetme yolu | `release_channel "BETA"` gönderir | found |
| Sunucu evrenleri | ~390 girdili `X/ZBp` tablosunda `*_android_beta_universe` gibi adlar; sunucunun `release_channel=beta`'yı atamalara nasıl eşlediği | found / unknown |
| Destek e-postası | Konu "Question about WhatsApp (Beta) for Android" (Business "...Business (Beta)..."); ek CC yalnızca AB 0x680 true iken | found (sweep-level) |

### 6.2 Opt-in'ler ve programlar

| Özellik | Tür | APK | Ne yapar | Nasıl etkinleşir | Varsayılan | Katman |
|---|---|---|---|---|---|---|
| Early access (Oxygen opt-in) | beta program | C işlevsel, B stub'lanmış | Ayarlar "Early access to features" (`SettingsEarlyAccessActivity`), "Join the beta program" anahtarı: GraphQL `OxygenChannelOptInMutation`, `group_identifier=wa_public_beta`, `package_name=com.whatsapp`; opt-out `OxygenChannelOptOutMutation` ile; başarı `early_access_enabled` saklar | Satır yalnızca AB 0x5617 (22039) ile inflate edilir; ayar-araması girdisinin ek bir görünürlük kapısı var; cihaz kimliği Meta AppManager'dan (pref `preloads_app_manager_id` veya content-resolver `attribution_json`), kimlik yoksa kayıt iptal edilir | gizli | found (yapı), inferred (etki) |
| "Join Beta" / "Become a dogfooder" satırı | beta program | C+B | Harici bir Meta kısa bağlantısını açan `WDSListItem` (simge `wa_ic_science`, alt metin kodda ayarlı); uygulama içinde hiçbir şeye kaydolmaz | AB 0x5926 (22822) true VE 0x5617 false; çalışan kontrolü yok | gizli | found |
| Bug-bash oturumu | beta program | C+B | Dahili QA: bir özellik için bir oturuma katılır, hata raporlarını etiketler (`key_bug_bash_feature_id`), "feature in development" anahtarını gösterir | Bkz. §6.3 | kapalı | found |
| Yoldaş/web betası | beta program | C+B | Birincil, yetenek string'lerini duyurur (`is_primary_beta_build`, `external_web_beta_opt_in`, AB 4135/3337 true iken `history_sync_on_demand`); bağlı bir web beta istemcisinden app-state eylemi `external_web_beta` (`ExternalWebBetaAction{isOptIn}`, `SyncActionValue` alan 40) | Mutation bağlı bir cihazdan gelir; telefonda onu gönderen bir şey yok; telefon tarafı AB 3530 kapısının literal okuyucusu yok | unknown | found |
| "Leave Testing Program" düğmesi | beta program | C (B gizli) | Süresi dolmuş diyalogdan `https://play.google.com/apps/testing/<package>` açar; 2.25.20.83'te de mevcut, yani paylaşılan kod, bir Play beta kanalının kanıtı değil | Her tüketici süresi-dolmuş diyalogunda gösterilir; bir anahtar değil | sona ermeye kadar kapalı | found |

### 6.3 Bug-bash kod yolu

```
 link (one-segment bugbash URL, feature_id + feature_name)
   │   whatsapp://bugbash form: classifier returns no route → dropped
   ▼
 DeepLinkActivity classifier (X/Hsh C, X/Eic B): needs account on device AND AB 1777
   ▼
 route 0xEA → parse feature_id, feature_name, category, variants[], min_versions[]
   ▼
 min-version check (android + beta + "2.27.2.2") → VALID / UPDATE_REQUIRED / BUILD_CHECK_WARNING
   ▼
 session persisted: prefs file bugbash_session {session, active, selected_variant_index, variant_applied=false}
   ▼
 variant applier: injected Optional absent in shipped build → NPE stub "applySelectedVariant"
   ▼
 result: reports tagged, NO AB-prop write
```

Varyant AB prop'ları ayrıştırılır ve kalıcılaştırılır ama hiç okunmaz (`BugBashVariant.abProps` yalnızca bağlantı ayrıştırıcısı ve serileştiricide başvurulur). Bağlantıyı herkes tetikleyebilir (exported alias, kaynak kontrolü yok), ama dahili olmayan hesaplar için sınıflandırıcı rota vermez; dahili hesaplar için etki etiketlemeyle sınırlıdır (inferred).

### 6.4 Build sona ermesi (olağan "Roadblocks" mekanizması, yalnızca beta'ya özgü değil)

| Adım | Ayrıntı | Katman |
|---|---|---|
| Etkin sona erme önceliği | pref `software_forced_expiration` (> 0), yoksa `client_expiration_time` (> 0), yoksa derlenmiş sabit (`X/0A7.A00`, Business `X/09v`) | found |
| Derlenmiş sabitler | Build zamanı 2026-12-16 06:05:08 UTC; sona erme 2027-02-01 06:05:08 UTC (Business ikisi de 06:06:54); tam 47 gün | found |
| Kalan süre | 2026-12-30'da 33 gün; rapor tarihinde 32 gün (aritmetik) | found |
| Saat-yanlış diyalogu | Saklanmış `clockWrongDate` var, veya saat build zamanından önce, veya sona ermeden 365 günden fazla sonra | found |
| Ana ekranda diyalog sırası | Saat yanlış, sonra süresi dolmuş (`SoftwareExpiredDialogFragment`: "became out of date", "Download" Play'i açar), sonra dolmak-üzere (son 3 gün, eşikler {1,2,3}, `software_expiration_last_warned` ile 24 saatte en fazla bir uyarı, `X/JNI` içinde oluşturulur) | found |
| Sona erme kontrolünün diğer çağıranları | Kayıt ekranları, `PopupNotification`, `ProfilePhotoReminder`, `InstrumentationAuthActivity`, `WaAccountsCenterServiceBinder`, `FamilyAppsCredentialsProvider`; her birinin davranışı izlenmedi | found (liste), unknown (davranış) |
| Sunucu-zorlamalı sona erme | Neden 405 ve öznitelik `t` (saniye) ile giriş `failure`, `software_forced_expiration` yazar (herhangi bir tarih ayarlayabilir); `t` ile bir `ib` `client_expiration` çocuğu `client_expiration_time` yazar (yalnızca kısaltabilir, en az 3 gün ilerde, geri alınabilir); takılmış DB migrasyonu şimdi + 14 gün ayarlar. İki pref de uygulama güncellemesinden sonra silinir (`Roadblocks/onAppUpdated`) | found |
| 2.25.20.83 ile karşılaştırma | `app_build=release`, sona erme taban + (90 + k) gün ve telefon numarası jitter'ı; 2.27.2.2'de build'den 47 gün sonrası tek bir sabit var. Kısa sabit ömür bir beta kanalıyla tutarlı | found (olgular), inferred (yorum) |
| Telemetri | Süresi dolmuş diyalogda oluşturulan, AB 0xce3 ile kapılı WAM `client_expiry_*` olayı | found |

---

## 7. Tuzaklar ve temel ayrımlar

| Belirti / karışıklık | Neden | Çözüm |
|---|---|---|
| Bir bayrak adındaki "debug view" bir UI anlamına gelir | Adlar legacy katalog adlarıdır; ör. AB 9245 giyilebilir log ayrıntısını yükseltir, hiçbir view yok | Adı değil, okuyucu kodu okuyun |
| Bir katalogda görülen AB prop adı 2.27.2.2 olgusu sanılır | Adlar kodla eşleştirilen 2.26.35.8'den gelir; kodların %56,3'ünün adı yok | Kodu alıntılayın (found), adı inferred olarak |
| Bir descriptor'da "debug default" prod'dan farklıdır, yani debug build bunu etkinleştirir | Debug yuvası release'te hiç okunmaz | Farklı olan 1.108 descriptor'ı ölü veri sayın |
| `ab-props` prefs'i yerel bir override dosyası sanılır | Yenilemenin yazdığı sunucu değerlerinin önbelleğidir | Geliştirici override'ı değil |
| `mc_early_access` / `early_access_snapshot` beta opt-in sanılır | İsim çakışması: bu bir MobileConfig anlık görüntüsüdür | Opt-in durumu `early_access_enabled`'dır |
| `whatsapp://bugbash`'in bir oturum başlattığı varsayılır | Sınıflandırıcı o formu düşürür; yalnızca tek yol segmentli web formu 0xEA rotasına ulaşır, o da yalnızca AB 1777 hesapları için | Bkz. §6.3 |
| `override-abprops` bağlantısının AB değerlerini uyguladığı varsayılır | Rota 0x9a etkisiz bir `finish()`'e yönlendirir; `abprop_override_not_allowed` etiketi sınıflandırmadır, loglama değil | Etkisiz |
| Bir işleyici string'inin varlığı ulaşılabilir bir debug hub'ı ima eder | İşleyiciler (`menuitem_debug_new`, WAMO hub'ı) hiçbir dex'te olmayan sınıflara işaret eder | Yok = burada etkinleştirilemez |
| Okuyucusu olan bir pref, kullanıcıların çevirebileceği bir anahtardır | Uygulamada yazıcı yok; uygulamaya özel depolamaya erişim gerekir | Etkisiz kanca |
| `pref_skip_cert_verification` bir sertifika bypass'ıdır | Okunur ve atılır; native bayrak izlendi, bu build'de aktif bir bypass değil | Anahtar değil |
| Ağ güvenliği yapılandırması müdahalenin kanıtı olarak okunur | Yalnızca statik yapılandırma (`overridePins` ile kullanıcı CA çıpaları, base-config'te cleartext); 2.25.20.83'ten beri mevcut | Hiç trafik gözlenmedi; Noise soketi kapsanmaz (inferred) |
| TEE fwdproxy özelliği tek başına çalışır | Yalnızca E2E modu içinde danışılır | Önce E2E modu gerekir |
| E2E modu payload uyarılarını / SSL proceed'i "etkinleştirir" | Bloks payload-boyutu sinyali E2E ile bastırılır; `X/TAS` izin listesi hiç doldurulmaz | Derin geçişte düzeltildi |
| "Leave Testing Program" bir Play beta kanalını kanıtlar | 2.25.20.83'te aynı kod; Business düğmeyi gizler | Paylaşılan kod |
| "Maiba Test your AI", Billing BUAT rotaları, Instrumentation köprüsü geliştirici araçlarıdır | Production veya Meta-birinci-taraf birlikte-çalışma yüzeyleri | Geliştirici özelliği değil (§3.7) |
| Business native ifadeleri | Business `libs.so` açılmadı | `unknown` |

### 7.1 Temel ayrımlar

- Derlenmiş varsayılan ve canlı değer: buradaki her "kapalı" derlenmiş varsayılandır; hesap başına sunucu değeri `unknown`'dır.
- Mevcut ve ulaşılabilir ve etkin: manifest/sınıf varlığı, bir yazıcı yolu ve bir AB kapısı üç ayrı kontroldür; çoğu satır ikincisinde başarısız olur.
- Çalışan/dahili test kullanıcısı bayrakları ve kullanıcı opt-in'leri: AB 1777/2945/1570/12978/13886/549 dahili dalların kilidini açar; AB 22039/22822 iki kullanıcıya dönük satırı yürütür.
- Beta tadı ve beta kanal üyeliği: sabitler build'in kendini beta olarak tanıtmasını sağlar; Oxygen opt-in'i ayrı, gizli, yalnızca tüketici programıdır.
- Build sona ermesi bir production mekanizmasıdır; yalnızca 47 günlük ömür beta benzeridir.

---

## 8. Uçtan uca akışlar

### 8.1 Kapılı bir debug veya dahili yüzeye nasıl ulaşılır

```
 [Server]  AB assignment (employee / tester / cohort)
    │
    ▼
 IQ get xmlns="abt" + hash (ab_props:sys:refresh)
    │
    ▼
 [ab-props prefs]  key = decimal code  (crash counter 5 / 10: rollback)
    │
    ▼
 [Resolver X/07T.A1J(code)]  stored value, else compiled default (false)
    │
    ├── false ──────────────────────────────► surface never appears
    ▼ true
 second condition?  other AB (e.g. 0xb4a, 0x5617 false)  |  per-object flag  |  pref  |  not-under-Sapienz
    │
    ├── fails ──────────────────────────────► surface hidden
    ▼ passes
 entry point exists in this build?
    │
    ├── menu producer / class / DI binding absent ──► dead end (stripped hub, handler-only items)
    ├── no inflater, no launcher ──────────────────► dead (orphan layouts, ManagedAccountDebug*)
    ▼ yes
 [User gesture]  shake  |  long-press voice note / list row  |  overflow menu item  |  Settings row
    │
    ▼
 [Debug / internal surface]  Backup Info, PTT debug actions, rage-shake bug form, Media Quality ...
    │
    ▼
 optional local write  (tier pref, aura_flags_prefs)  ──►  next read of the pref changes behaviour
```

### 8.2 Test-altyapısı yolu (kullanıcı tarafından erişilemez)

```
 [Device shell / root]  property fb.running_e2e=true   or   root-owned allow_config_load + e2e/config.json
    │
    ▼
 [EndToEnd.<clinit>]  load config → set Java properties → isRunningEndToEndTest()
    │
    ▼
 consumers of the flag:  mock IAP | age-collection skip | X-FB-E2E-Config header |
                         Tigon proxy keys | TEE fwdproxy | synthetic PCM flag
```

### 8.3 Sona erme yaşam döngüsü

```
 [Build time 2026-12-16]  ──47 days──►  [Compiled expiry 2027-02-01]
    │                                          │
    │  server may override:                    ▼
    │  reason 405 (any date)            last 3 days: about-to-expire dialog (≤1 per 24 h)
    │  client_expiration (shorten only)        │
    ▼                                          ▼
 Home: clock-wrong? → expired? → about-to-expire?     expired: blocking dialog, "Download" → Play
```

---

## 9. Sınırlar ve bilinmeyenler

### 9.1 Buradaki hiçbir statik geçişin kapatamayacağı şeyler

- Yukarıdaki herhangi bir AB prop'unu hangi hesapların ne zaman aldığı. Her "kapalı" derlenmiş varsayılandır.
- Dahili veya Meta imzalı bir build'in çıkarılmış `com.whatsapp.debug.*` modülünü, `DogfooderDiagnosticsActivity` olaylarını veya 0x9a rotası için bir işleyiciyi geri getirip getirmediği.
- `mc_overrides.json` / native MobileConfig override dosyası dilbilgisi ve Meta tarafından hazırlanmış bir cihazda onu kimin yazdığı.
- `e2e_inject_synthetic_pcm`'in native etkisi; VoIP debug/mock parametre varsayılanları (`libwhatsapp.so` / `libwhatsappmerged.so` için Ghidra dökümü yok); Business'taki her native şey.
- Hangi cihazların Oxygen opt-in'inin gerektirdiği AppManager kimliğini taşıdığı ve Play'in bu paketler için bir test kanalı listeleyip listelemediği.
- Yaklaşık 27.000 üzerindeki AB kodlarının çoğunun adları (legacy katalog girdisi yok); 13.141 yalnızca-varsayılan kod dinamik olarak veya JNI ile okunuyor olabilir.
- `is_mock_purchase`, `X-FB-E2E-Config`, `payment_dev_cycle`, `supportsPAA` ve benzeri test işaretleri için sunucu davranışı.
- Release-kanalı build'lerinin farklı bir ağ güvenliği yapılandırması gönderip göndermediği (2.27.x'in hiçbir mağaza build'i karşılaştırılmadı); kullanıcı-CA güveninin amaçlı olup olmadığı.
- `X/07T.A08` içindeki geri dönüş sırası; Business Oxygen tanımlayıcıları (düz metin yok).
- Business `limited_release` neden string'i ile kayıt kodu 0x11 arasındaki bağlantı (izlenmedi).

### 9.2 Yöntem sınırları

- Yalnızca statik (apktool smali/res/manifest artı tüketici için native string'ler ve Ghidra dökümleri). Çalışma zamanı yok, sunucu yok, gözlenen trafik yok.
- 349 özellik anahtarı: 40 grupta 240'ı şüpheci geçişle derinlemesine doğrulandı; 109'u sweep düzeyinde kaldı (tek okuyucu, çapraz kontrol yok). Düşürülen küme birleştirmeyi yeniden oynatarak yeniden oluşturulur, bu yüzden birkaç sınır anahtarı yanlış sınıflandırılmış olabilir.
- Research archive'deki 234 özet satırı yukarıdaki farklı özelliklere indirgenir; farklı derin gruplarca görülen yinelenenler birleştirildi.

### 9.3 Yalnızca sweep düzeyi (şüpheci doğrulaması yok)

| Öğe | Taramanın bulduğu | Katman |
|---|---|---|
| Log düzeyi sabit kodlu 4 | `Application.attachBaseContext` koşulsuz `Log.level=4` ayarlar, `logfile version=2.27.2.2 level=4` başlığı yazar; çalışma zamanı anahtarı yok | found (single reader) |
| Debug-info log yükleyicisi | `X/18P` (Business `X/180`) `debuginfo.json` artı `logs.tar.gz` oluşturur, `is_internal` ile `wa_clb_data` uç noktasına yükler; ekstralar AB 1777, 2090, 2945, 10127, 12978, 13007'ye bağlı | found (single reader) |
| Sunucu-push log tetikleyicisi | Stanza etiket kimliği 0xeb ve `log` çocuğu (`bug_id`, `is_bug_reporter`) istemcinin bir tanılama string'i oluşturmasını sağlar; kullanıcı eylemi yok | found (single reader) |
| QPL dahili yükleme | `QPLUploadWorker`, `is_employee` / `is_tester` ile `wa_qpl_data`'ya gönderir | found (single reader) |
| ANR / OOM / Breakpad | `SigquitBasedANRDetector` (kurulum AB 36088 ile kapılı), OOM heap-dump işleyicisi (koşullar kodda), libessential üzerinden Breakpad; `os-exitinfo` yakalama AB 7771 | found (single reader) |
| Profilo / Loom izleme | AB 11667 (0x2d93) `PROFILO_PROFILING_ENABLED`; 11 `libprofilo*.so`; chat-açma loom AB 5233 | found (single reader) |
| Syncd debug verisi | AB 6614 `ENABLE_SYNCD_DEBUG_DATA_IN_PATCH`, AB 624 `MD_INTERNAL_APP_LOG` | found (single reader) |
| Diğer tanılama AB prop'ları | 7287 görünür mesaj-düşürme yer tutucusu (yalnızca dahili), 25217 Pathfinder debug toast'ı, 4725 ACE anket debug bilgisi, 17974 sıra-dışı konuşma loglama, 4435 / 7999 ADB-durumu kayıt bayrakları, 25812 optimize log-dosyaya, 9591 WorkManager logları, 22590 `USE_TEST_AGE_SIGNAL` (sahte Play Age Signals yöneticisi), 24042 rastgele aralıklarla TEE test isteği | found (single reader) |
| Parmak izi dedektörleri | Raporlar için toplanan emülatör/özel-ROM/su işaretleri ve androidx Espresso/Robolectric/monkey tespiti; probe'lar otomatik çalışır, anahtar değildir | found (single reader) |
| Falco ve canary native'leri | `FFSingletonJNILogger` debug-yapılandırma native'leri (sunucu direktifi; WhatsApp tarafı çağıran izlenmedi); `getCanarySentinelDirectory` (AB 0x7b47 / 31559) | found (single reader) |
| androidx alıcıları | `ProfileInstallReceiver`, `WorkManager DiagnosticsReceiver` exported, `android.permission.DUMP` ile korunur | found (single reader) |
| Diğer dark özellikler | UPI fatura ödemesi (Hindistan), me-tab (AB 4023), hesap e-posta rozeti, akıllı gözlük aramaları, Orbit yoldaş-bağlantı SSO (AB 0x9491 / 38033), aktivasyon sandbox anti-spam (AB 27506), business holdout'ları (AB 36764), group-ack MEX migrasyonu (AB 45522) | found (single reader) |
