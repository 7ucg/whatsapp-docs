<!-- src-sha1: f0b63d32ab5cccc47fd2311290a472d7b8c481f4 -->
# WhatsApp APK Signing and Release Channel — Full RE Report
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** APK imza şemaları (v1, v2, v3, v3.1, v4), imzacı sayısı ve v3 sertifika lineage'ı (herkese açık parmak izleriyle), Google Play source stamp, consumer ve Business eşitliği, split APK'lar, build başına geçmiş, paketteki diğer imzalar (code-transparency JWT'leri, signature düzeyi izinler, istemcinin kendi kendini kontrolü), beta build'inin release-channel sabitleri, derlenmiş ve sunucu güdümlü build sona erme mekanikleri, beta/test opt-in yolları

---

## 1. Genel Bakış

İkisi de "bu build nereden geliyor ve ne kadar yaşıyor" sorusuyla ilgili iki farklı konu ele alınır:

| Konu | Nedir | Bölüm |
|---|---|---|
| APK imzası | Android paket imzası (v1 JAR + v2 + v3 + v3.1 + Google Play source stamp). Dosyaların, WhatsApp imza kimliğine ait, Play üzerinden dağıtılmış değiştirilmemiş artifact'lar olduğunu kanıtlar | 2-6 |
| APK içindeki diğer imzalar | Code-transparency JWT'leri (farklı anahtar), `signature` düzeyi izinler, istemcinin kendi sertifika self-check'i | 7 |
| Release channel | 2.27.2.2 build'inin derleme zamanı "Beta" flavour sabitleri, telemetri etiketleri | 8 |
| Build sona erme | Derlenmiş sona erme tarihi artı sunucunun zorladığı override (Roadblocks) | 9 |
| Beta dağıtım yolları | Meta Oxygen opt-in, Google Play test opt-out bağlantısı | 10 |

Hedefler: consumer `com.whatsapp` ve Business `com.whatsapp.w4b`, ikisi de `versionName 2.27.2.2`, `versionCode 270200200`, `minSdkVersion 23`, `targetSdkVersion 37`, `android:debuggable="false"` (`found`, her iki ağacın `apktool.yml` + manifest'i).

Öne çıkan bulgular (`found`, bu rapor için her iki uygulamanın çıkarılmış `base.apk` ve tüm split APK'ları üzerinde `apksigner` build-tools 36.0.0 ile yeniden çalıştırıldı):

| Bulgu | Değer |
|---|---|
| Doğrulanan şemalar | v1, v2, v3, v3.1 = true; v4 = false (ayrık `.idsig` yok, beklenen durum) |
| Source stamp | doğrulandı, `CN=Android, OU=Android, O=Google Inc.` tarafından imzalı |
| `apksigner` imzacı sayısı | 1 (iki sertifikalı bir v3 proof-of-rotation lineage'ı) |
| Mevcut imzacı (SDK 33+) | `CN=WhatsApp LLC`, RSA 4096, SHA-256 `fb920d38…a6c2` |
| Eski imzacı (SDK 24-32 ve v1) | `CN=Brian Acton, O=WhatsApp Inc.`, DSA 1024, SHA-256 `3987d043…5d44` |
| Consumer ve Business | Aynı imzacı lineage'ı ve aynı source-stamp sertifikası |
| Derlenmiş sona erme | 2027-02-01 06:05:08 UTC (consumer), derlenmiş build zamanından 47 gün sonra |
| Kanal etiketi | `Version 2.27.2.2 (Beta)`, `app_build=beta`, `app_distribution=store` |

İlgili raporlar: [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) (§5 istemci tarafı imza self-check'i, kurulum kaynağı), [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md) (§2.3 yeniden çözülen id'ler), [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) (§6 beta programı ve sona erme, aynı sona erme bulguları özellik kataloğu biçiminde), [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (imza korumalı `MigrationContentProvider`).

---

## 2. İmza şeması doğrulaması

### 2.1 Şema başına sonuç (2.27.2.2, consumer ve Business, base ve tüm split'ler)

| Şema | Doğrulandı | Notlar | Tier |
|---|---|---|---|
| v1 (JAR signing) | true | Blok dosyaları `META-INF/BNDLTOOL.SF` ve `BNDLTOOL.DSA` (dosya adları imzalama aracının bundletool olduğunu düşündürür; `inferred`). `.SF` içinde `Created-By: 1.0 (Android)` ve `X-Android-APK-Signed: 2, 3` bulunur | found |
| v2 | true | | found |
| v3 | true | Rotation lineage'ını taşır (§3) | found |
| v3.1 | true | `apksigner` ile doğrulandı; rotation SDK 33+'yı hedefler (§3.2) | found |
| v4 | false | Çıkarılan dosyaların yanında `.idsig` yok. Değerlendirilmedi | found |
| SourceStamp | true | §4 | found |
| İmzacı sayısı | 1 | Lineage tek imzacı sayılır | found |

v1 `.SF` içindeki `X-Android-APK-Signed: 2, 3`, JAR tarafındaki stripping-protection özniteliğidir: yalnızca v1 gören bir doğrulayıcı, v2 ve v3 bloklarının kaldırıldığını tespit edebilir (genel Android davranışı, amaç olarak `inferred`; başlık metni kendisi `found`).

### 2.2 Android sürümüne göre hangi şema geçerli

| Cihaz SDK | Etkin imza | Tier |
|---|---|---|
| 23 | yalnızca v1 (v2, SDK 24'te başlar; manifest `minSdkVersion` 23'tür, bu yüzden SDK 23 kurulumu, eski DSA sertifikası olan JAR imzasına dayanır) | inferred |
| 24-32 | v3 imzacısı `minSdkVersion=24..32`, eski sertifika (§3.3) | found |
| 33+ | v3 imzacısı `minSdkVersion=33..2147483647`, mevcut sertifika (§3.2) | found |

### 2.3 Split APK'lar

Her bundle, `base.apk` artı config/dil split'leriyle gelir. Hepsi 2.27.2.2'de doğrulandı (bu, önceki "split'ler kontrol edilmedi" açığını kapatır).

| Split | Consumer | Business |
|---|---|---|
| `base.apk` | v1-v3.1 true, stamp true | aynı |
| `split_config.arm64_v8a.apk` | v1-v3.1 true, stamp true | aynı |
| `split_config.xxhdpi.apk` | v1-v3.1 true, stamp true | aynı |
| `split_i18n_de.apk` | v1-v3.1 true, stamp true | yerel Business bundle'ında yok |

Her split, base'i ile aynı iki sertifikalı lineage'ı ve aynı source-stamp sertifikasını taşır. Tek bir bundle'ın source-stamp zaman damgaları birbirinden en fazla 1 sn farklıdır (consumer base `1797629435`, split'ler `1797629434`; Business base `1797630364`, split'ler `1797630362`/`1797630363`), yani stamp'leme bundle build'i başına yapılır (`found`).

---

## 3. İmza sertifikası lineage'ı

### 3.1 Lineage yapısı

| Özellik | Değer | Tier |
|---|---|---|
| Kapsayıcı | v3 imza bloğu, 2 sertifikalı proof-of-rotation zinciri | found |
| Eski → yeni | `CN=Brian Acton` (DSA 1024) → `CN=WhatsApp LLC` (RSA 4096) | found |
| Kapı | Yeni sertifika SDK 33'ten itibaren geçerlidir; SDK 24-32 eskisini korur | found |
| v1 bloğu | Yalnızca eski sertifika ile imzalı (`BNDLTOOL.DSA`, `SHA1withDSA`) | found |
| Rotation tarihi | Pakette yok; v3 lineage'ı `apksigner`'ın yazdırdığı bir tarih taşımıyor | unknown |

### 3.2 Mevcut sertifika (SDK 33+)

| Alan | Değer |
|---|---|
| DN | `CN=WhatsApp LLC, O=WhatsApp LLC, L=Menlo Park, ST=California, C=US` |
| Anahtar | RSA 4096 |
| SHA-256 | `fb920d381bee1b2093f27dc8f13d994da629dc91887d0529b35c9a2dc4f4a6c2` |
| SHA-1 | `8b0debf9516af037c9be2f539584b97fe9781764` |
| MD5 | `0d200010f949baaa30c3764458066452` |
| Public-key SHA-256 | `da20616489af7f02458b5e488c3fcf7f51f7cce20360a7b7da978d23666bf660` |
| Public-key SHA-1 | `3bb0b191c6eddc01c5de12d53c7d6dd2984900c1` |

### 3.3 Eski sertifika (SDK 24-32 ve v1 bloğu)

| Alan | Değer |
|---|---|
| DN | `CN=Brian Acton, OU=Engineering, O=WhatsApp Inc., L=Santa Clara, ST=California, C=US` |
| Anahtar | DSA 1024 (`keytool` algoritmayı devre dışı olarak işaretler; Android burada v1/v3 için yine de kabul eder) |
| Geçerlilik (keytool, yerel görünüm) | 2010-06-26 ile 2044-02-16 arası; serial `4c2536a4` |
| SHA-256 | `3987d043d10aefaf5a8710b3671418fe57e0e19b653c9df82558feb5ffce5d44` |
| SHA-1 | `38a0f7d505fe18fec64fbf343ecaaaf310dbd799` |
| MD5 | `556c6019249bbc0cab70495178d3a9d1` |
| Public-key SHA-256 | `f1de30ca96948e887cf743c792498851ad019a294169d93202b4ce772656540f` |
| Public-key SHA-1 | `41688e3470d2c4d31648d4f48d2e629cabc0d97d` |

Eski SHA-1/SHA-256 çifti, uzun süredir yayımlanmış WhatsApp imza parmak izidir. Bunlar herkese açık sertifika digest'leridir, sır değildir. Yorum: uzun ömürlü bir anahtar, modern Android için bir `WhatsApp LLC` kimliğine rotate edildi (`inferred`; paket yalnızca zinciri belirtir, nedenini değil).

### 3.4 Kontroller için parmak izi çapraz referansı

| Kullanım | Karşılaştırılacak değer |
|---|---|
| SDK 33+ üzerinde kurulu veya çıkarılmış bir build'in `adb`/`apksigner` parmak izi | `fb920d38…a6c2` (SHA-256) |
| SDK 24-32 üzerinde aynısı veya yalnızca v1 okuması (`keytool -printcert -jarfile`) | `3987d043…5d44` (SHA-256) |
| Tarihsel yayımlanmış parmak izi listeleri | `38:A0:F7:D5:…:DB:D7:99` (SHA-1) |
| Orijinal build testi | Her iki lineage sertifikası artı doğrulanmış bir source stamp (§4) |

---

## 4. Google Play source stamp

| Alan | Değer | Tier |
|---|---|---|
| Doğrulandı | `SourceStamp: true` (consumer, Business, tüm split'ler) | found |
| İmzacı DN | `CN=Android, OU=Android, O=Google Inc., L=Mountain View, ST=California, C=US` | found |
| Anahtar | RSA 4096 | found |
| Sertifika SHA-256 | `3257d599a49d2c961a471ca9843f59d341a405884583fc087df4237b733bbd6d` | found |
| Sertifika SHA-1 | `b1af3a0bf998aeede1a8716a539e5a59da1d86d6` | found |
| Sertifika MD5 | `577b8a9fbc7e308321aec6411169d2fb` | found |
| Public-key SHA-256 | `4c53c1d28f2ecceadcb1351603f0b702615b3454b6e30070de759359f241b802` | found |
| Public-key SHA-1 | `188b067a9ee881bde55dabe0f8f7ecb320b1a091` | found |
| Araç notu | `SourceStamp: No digests are available in the source stamp for signature scheme: 31` (bilgilendirici; stamp yine de doğrulanır) | found |

### 4.1 Stamp neyi kanıtlar

| İddia | Dayanak | Tier |
|---|---|---|
| Source stamp, dağıtım sırasında Google Play tarafından eklenir ve Google'ın anahtarıyla imzalanır | genel Android/Play davranışı | inferred |
| Bu dosyalar bir üçüncü tarafça yeniden imzalanmak yerine Play'den geçti | doğrulanmış stamp + WhatsApp lineage'ı birlikte | inferred (güçlü), her parça found |
| Analiz edilen APK'lar orijinaldir, repack değildir | aynı | inferred; research archive'de not edilen WAEnhancer ile modlanmış uygulama verisiyle karşılaştırın (WhatsApp'ın kendi prefs'i değil) |

### 4.2 Stamp zaman damgaları (Unix saniye, apksigner "Source Stamp Timestamp")

| Build | Zaman damgası | UTC | Tier |
|---|---|---|---|
| Consumer `base.apk` | `1797629435` | 2026-12-18 21:30:35 | found (değer), inferred (anlam = Play'in artifact'ı stamp'lediği zaman) |
| Business `base.apk` | `1797630364` | 2026-12-18 21:46:04 | aynı |

Stamp'ler, sona erme saat kontrolünde kullanılan derlenmiş build zamanından (2026-12-16 06:05:08 UTC, §9.1) yaklaşık 2g 15sa sonradır: yalnızca aritmetik, ilişki kanıtlanmış değildir.

---

## 5. Consumer ve Business

| Öğe | Consumer `com.whatsapp` | Business `com.whatsapp.w4b` | Tier |
|---|---|---|---|
| versionName / versionCode | 2.27.2.2 / 270200200 | 2.27.2.2 / 270200200 | found |
| İmzacı lineage'ı | `fb920d38…a6c2` / `3987d043…5d44` | aynı | found |
| Source-stamp sertifikası | `3257d599…bd6d` | aynı | found |
| Source-stamp zaman damgası | `1797629435` | `1797630364` (+929 sn) | found |
| v1 bloğu | `BNDLTOOL.SF/.DSA` | aynı | found |
| Manifest'teki `protectionLevel="signature"` izinlerinin sayısı | 7 | 6 | found |
| Code-transparency JWT imzacı sertifikası (§7.1) | `00:47:44:…:79:76` | research archive'e göre aynı (burada yeniden çıkarılmadı) | found (consumer), found in research archive (Business, eski build) |
| Derlenmiş sona erme | 2027-02-01 06:05:08 UTC | 2027-02-01 06:06:54 UTC | found |

İki uygulama da aynı kimlikle imzalıdır, bu yüzden bir uygulamanın signature düzeyi izinleri diğerine verilebilir (genel Android kuralı; paket içinde bulunan tek consumer, [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) içinde anlatılan `MigrationContentProvider` devridir, amaç `inferred`).

---

## 6. Build başına geçmiş

| Build | Uygulama | Şemalar | İmzacılar | Lineage / stamp değişikliği | Kaynak | Tier |
|---|---|---|---|---|---|---|
| 2.26.48.10 | consumer | v1, v2, v3, v3.1 true; v4 false | 1 | baseline: aşağıdakilerle aynı üç parmak izi | research archive `Etc/apk-signing-certificate.md` | found (research archive) |
| 2.26.49.6 | consumer | aynı | 1 | 2.26.48.10'a göre yok | research archive | found (research archive) |
| 2.26.49.5 | Business | aynı | 1 | yok; ilk Business doğrulaması, consumer ile aynı | research archive | found (research archive) |
| 2.27.2.2 | consumer + Business | aynı | 1 | yok | research archive ve bu raporda yeniden çalıştırma | found |

Doğrulanan dört build genelinde sonuç: sertifika veya lineage değişikliği yok; üç SHA-256 digest'i (mevcut, eski, source stamp) her build'de ve her iki uygulamada bayt bayt aynıdır. 2.26.48.10'dan eski build'ler ve 2.26.49.5'ten eski Business build'ler kontrol edilmedi (`unknown`).

Yeniden üretme:

```bash
apksigner verify --verbose --print-certs --print-certs-pem base.apk
unzip -p base.apk META-INF/BNDLTOOL.DSA | keytool -printcert    # legacy v1 certificate
```

---

## 7. Paketteki diğer imzalar (karıştırmayın)

### 7.1 Code-transparency JWT'leri

| Öğe | Değer | Tier |
|---|---|---|
| Dosyalar | `META-INF/code_transparency_signed.jwt` (2.27.2.2'de 21,658 B), `assets/fb_code_transparency_signed.jwt` (28,286 B) | found |
| JWT | `alg RS256`, 1 sertifikalı `x5c` | found |
| Sertifika DN | `C=US, ST=California, L=Menlo Park, O=Meta Platforms Inc., OU=Meta Mobile, CN=Meta Platforms Inc.`, self-signed | found |
| Geçerlilik | 2026-08-18 19:47:11 GMT ile 2028-08-17 19:47:11 GMT arası | found |
| SHA-256 parmak izi | `00:47:44:57:14:90:C7:08:69:EC:18:05:1A:E7:15:D0:C5:81:B8:E1:62:DC:16:58:B4:89:01:6C:A1:25:79:76` | found |
| APK imzasıyla ilişki | Farklı anahtar. Play dağıtım kimliği değil, bir kod dosyası hash listesi üzerindeki Meta Platforms code-signing kimliği | found (anahtar), inferred (rol, bundletool code-transparency geleneğinden) |
| JWT imza geçerliliği | doğrulanmadı (trust anchor yok) | unknown |
| `apksigner` uyarısı | `META-INF/code_transparency_signed.jwt`, `META-INF/androidx.compose.ui_ui.version` ve `META-INF/services/kotlinx.coroutines.CoroutineExceptionHandler` JAR imzası kapsamında değildir (imzasız META-INF girdileri hakkında araç uyarısı, doğrulama hatası değil) | found (research archive, 2.27.2.2) |

Research archive, tam decode'u `Etc/code-transparency.md` içinde tutar (şemalar, dosya listeleri). Docs-repo'daki hiçbir rapor, [WA_NATIVE_LIBS.md](WA_NATIVE_LIBS.md) içindeki tek satırlık anma (`libtransparency`, farklı bir bileşen) dışında bunu kapsamaz.

### 7.2 İmza sertifikasının istemci tarafında kullanımı

| Mekanizma | Ayrıntı | Rapor |
|---|---|---|
| İmza self-check | Kapı (2.27.2.2'de `X/1dT.A00`) yalnızca `270200200..270200208` version code'larını kabul eder, kurulu imzayı SHA-1 ile hash'ler; doğrulayıcı (`X/MKi.A00` + `X/JQL.A00`, rol çağrı şekline göre) paket adını ve XOR maskeli bir SHA-256'yı gömülü değerlerle karşılaştırır. Sonuç WAM ortak özniteliği 6251'e gider (yalnızca telemetri, enforcement bulunamadı) | [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) §5, [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md) §2.3 |
| Kurulum kaynağı | `getInstallSourceInfo` / `getInstallerPackageName`, `com.android.vending` ile karşılaştırılır, WAM özniteliği 10255 | WA_CLIENT_INTEGRITY.md §5.4 |
| Gömülü beklenen sertifika değerleri | bu raporda §3 parmak izleriyle yeniden karşılaştırılmadı | unknown |
| Dev-signature AB props | `ENABLE_INTEGRITY_ALL_DEV_SIGNATURES_IN_DIP` 13455 (0x348f), `..._IN_REGISTRATION` 13456 (0x3490), `ANDROID_DCC_CERT_CHECK_ON_DEBUG_ENABLED` 23916 (0x5d6c): 2.27.2.2'de çağrı noktası bulunamadı (adlar 2.26.35.8 kataloğundan, bu build için `inferred`; literal-code okuyucusunun yokluğu, yokluğun kanıtı değildir) | WA_DEV_BETA_FEATURES.md |

### 7.3 Signature düzeyi manifest izinleri (2.27.2.2)

| Öğe | Ayrıntı | Tier |
|---|---|---|
| `protectionLevel="signature"` olan consumer izinleri | 7, şunlar dahil: `com.whatsapp.permission.BROADCAST`, `MAPS_RECEIVE`, `IDENTITY_VERIFICATION`, `REGISTRATION`, `MIGRATION_CONTENT_PROVIDER`, `com.whatsapp.sticker.READ`, `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | found |
| `sharedUserId` | consumer manifest'inde tanımlı değil | found |
| Anlam | Aynı lineage ile imzalı bir uygulama bu izinleri tutabilir; yeniden imzalanmış bir repack tutamaz (Android platform kuralı) | inferred |

---

## 8. Release channel sabitleri

Gönderilen 2.27.2.2 APK'ları, runtime anahtarı olmadan **beta flavour** olarak derlenmiştir (`found`). WhatsApp'ın kendi `BuildConfig`'i R8 tarafından katlanmıştır; aşağıdaki işaretler sınıflara yayılmış literal'ler ve sabitlerdir.

| İşaret | Değer | Nerede | Tier |
|---|---|---|---|
| About ekranı | literal `"2.27.2.2"` → `Version %s (Beta)` (Business'ta aynı metin) | `com.whatsapp.settings.ui.help.About` | found |
| Telemetri özniteliği `app_build` | `"beta"` | `X/0XD` (Business `X/0X3`) ve yaklaşık 20 diğer emitter | found |
| Telemetri özniteliği `app_distribution` | `"store"` | aynı emitter'lar | found |
| Telemetri özniteliği `app_is_beta_release` | `true` (string consumer'da 21x, Business'ta 23x geçer) | aynı | found |
| Deney user-info map'i | `app_build=beta`, `release_channel=beta`, `app_version=2.27.2.2` | bkz. [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.1 | found |
| Bug-bash `min_versions` eşleşmesi | platform `android`, build tipi `beta`, sürüm literal'i `2.27.2.2` | `DeepLinkActivity.A0W` | found |
| Reject yolu | `release_channel "BETA"` gönderir | deep-link reject | found |
| Build tipi komşuları | dialog string'leri `beta`, `alpha`, `debug`'ı ayrı dahili build tipleri olarak adlandırır; bu APK `beta` olandır | `DeepLinkActivity` string'leri | found |
| Companion capability listesi | koşulsuz `is_primary_beta_build`, `external_web_beta_opt_in` | `X/Pef.A0f` | found |
| DB şema işaretleri | `wa_db_schema_version` / `schema_version` satırları `ConsumerBeta-<md5>` tutar (`X/0kr`, `X/29E`, `X/1uS` içinde üç değer); anlam (kanal başına upgrade/downgrade koruması) | | found (string'ler), inferred (anlam) |
| Yalnızca beta'ya özgü ekler | `DLL.loadAll betaBuild:%s flags:0x%08x` (`DexLibLoader`), `DownloadableUtils/reportCriticalEventIfBeta` (`X/O3i`), `SoftError ... mOnlyIfEmployeeOrBetaBuild` (`X/1sZ`, yalnızca `toString` içinde görüldü) | | found (string'ler), unknown (etki) |
| Destek maili | konu `Question about WhatsApp (Beta) for Android` (Business `...WhatsApp Business (Beta)...`), alıcı `android@support.whatsapp.com` | `X/IF0` | found |
| Sunucu universe'leri | ~390 girdili `X/ZBp` tablosundaki MobileConfig universe adları `*_android_beta_universe` (beta nüfusuna yönelik sunucu tarafı A/B grupları, adlardan `inferred`) | | found (adlar), inferred (anlam) |

### 8.1 Hepsi `false` olan build tipi sabitleri

| Öğe | Değer | Tier |
|---|---|---|
| `android:debuggable` (her iki manifest) | `false` | found |
| `EndToEnd` flag'leri `isDebugBuild`, `isPerfTestBuild`, `isE2EBuild`, `isInternalBuild`, `isSapienzBuild`, `isLionheadBuild` | hepsi `false` olarak katlanmış (`com/facebook/endtoend/EndToEnd.smali`) | found |
| Telemetri `is_debug_build` | sabit `false` | found |
| Üçüncü taraf kütüphane `BuildConfig` | `crossdevicesdk` `DEBUG=false`, `BUILD_TYPE="release"` | found |

### 8.2 2.25.20.83 baseline'ına göre değişiklik

| Öğe | 2.25.20.83 | 2.27.2.2 | Tier |
|---|---|---|---|
| `app_build` | `release` | `beta` | found ([WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.4'e göre) |
| Sona erme tabanı | taban + (90 + k) gün, telefon numarasından türetilen bir değerden jitter | derlenmiş build zamanından 47 gün sonrası tek sabit | found |

---

## 9. Build sona erme mekanikleri (Roadblocks)

### 9.1 Derlenmiş sabitler (2.27.2.2)

| Değer | Consumer (`X/0A7`) | Business (`X/09v`) | Tier |
|---|---|---|---|
| Sona erme (`const-wide`) | `0x1a36f7f4220` ms = 2027-02-01 06:05:08 UTC | `0x1a36f80e030` ms = 2027-02-01 06:06:54 UTC | found (smali'de yeniden doğrulandı) |
| Derlenmiş build zamanı (saat kontrolü) | `0x1a27d745e20` ms = 2026-12-16 06:05:08 UTC | `0x1a27d75fc30` ms = 2026-12-16 06:06:54 UTC | found |
| Ömür | 47 gün (2026-12-16 ile 2027-02-01 arası) | 47 gün | found (aritmetik) |
| 2026-12-31'de kalan | 32 gün | 32 gün | found (aritmetik) |
| "Sona ermenin çok ötesi" penceresi | `0x757b12c00` ms = 365 gün | aynı | found |

Consumer'ın sona erme metodu ayrıca telefon numarasından türetilen bir değeri okur ve ayrıştıramadığında `Roadblocks/regularExpirationDate: phone number format not valid` loglar, ancak döndürdüğü tarih iki dalda da derlenmiş sabittir (`found`, smali okuması; türetilen değer döndürülen tarihte kullanılmaz). Dolayısıyla 2.25.20.83'ün hesap başına jitter'ı 2.27.2.2'nin tarih mantığında yoktur (`found`).

### 9.2 Etkin sona erme çözümlemesi (`X/0A7.A00()`)

| Öncelik | Kaynak | Tier |
|---|---|---|
| 1 | pref `software_forced_expiration` (long ms), > 0 ise | found |
| 2 | pref `client_expiration_time` (long ms), > 0 ise | found |
| 3 | derlenmiş sabit (§9.1) | found |

| Metot | Davranış | Tier |
|---|---|---|
| `A01()` | `now.after(A00())`, bir alanda cache'lenir | found |
| `A02()` clock-wrong | saklanmış bir `clockWrongDate` varsa, veya `now` derlenmiş build zamanından önceyse (log `roadblocks/isclockwrong build time in future`), veya `now` sona ermeden 365 günden fazla sonraysa (log `roadblocks/isclockwrong expiration date in the past`) true | found |

### 9.3 Sunucu güdümlü sona erme

| Yol | Etki | Tier |
|---|---|---|
| `expiration_time` taşıyan login hatası (`X/0dw`, loglar `MessageHandler/onSoftwareHasExpired/send` ve `.../recv/software-expired`) | `software_forced_expiration` pref'ini yazar (fallback now), ardından `X/1Q3.A02` roadblock ekranının devralmasını sağlar | found |
| Hata neden kodu `405`, öznitelik `t` (saniye) | [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.4'e göre; bu raporu yazan research archive geçişinde yeniden izole edilmedi (o geçiş: kod `unknown`) | found (docs raporu), unknown (research archive açısı) |
| `t` içeren `ib` child'ı `client_expiration` | `X/0cX.A02(long)` üzerinden `client_expiration_time` yazar (loglar `wa-shared-prefs/set-client-expiration-time/`, `.../clear-client-expiration-time`) | found (docs raporu) |
| Uygulama güncellemesi (`X/5BC`, `Roadblocks/onAppUpdated`) | her iki pref'i temizler | found |
| Neden string'i | `WA_VERSION_EXPIRED`: "This version of WhatsApp is no longer supported. Please download the latest version" (`X/Q0z`) | found |
| Telemetri | WAM `client_expiry_*` alanları; event, expired dialog'unda oluşturulur | found |

### 9.4 UI ve sıklık

| Öğe | Ayrıntı | Tier |
|---|---|---|
| Uyarı sıklığı | `X/0cX.A01()` kalan günleri döndürür; pref `software_expiration_last_warned` ile 24 saat bastırılır (loglar `software/expiration/suppress/24h`, `software/expiration/days`) | found |
| Expired dialog | `X/IWu`, layout `0x7f0e1686` (id'ler `software_too_old*`): başlık "Update WhatsApp", "This version of %1$s became out of date on <date>…", "Download" Google Play'i açar | found |
| Yanlış saat varyantı | "Your device's date is <date>. If this is incorrect, please correct your device's date settings then restart" (bağlantı `date-settings`) | found |
| Beta opt-out düğmesi | `beta_optout_text` / `beta_optout_button` ("Leave Testing Program"), XML'de `visibility=gone` ama `X/IWu` içinde koşulsuz VISIBLE yapılır; tıklama (`X/JYH` case `0x20`) `X/07p.A05` = `https://play.google.com/apps/testing/<package>` adresini açar (Business `X/07c`) | found |

Ana ekrandaki dialog sıralaması (saat yanlış, sonra expired, sonra son-3-gün uyarısı) [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.4'te belgelenmiştir ve burada tekrarlanmaz.

---

## 10. Beta dağıtımı ve opt-in yolları

| Yol | Mekanizma | Kanıt | Tier |
|---|---|---|---|
| Meta Oxygen "Early access to features" | AB `0x5617` (22039, 2.26.35.8 kataloğundan ad `ANDROID_EARLY_ACCESS_SETTINGS_ENABLED`) ve not-companion ile kapılanmış Settings satırı. `whatsapp-android-www` yüzeyinde Pando/GraphQL `OxygenChannelOptInMutation` / `OxygenChannelOptOutMutation`, değişkenler `device_id`, `group_identifier`, `package_name`; consumer log string'i `packageName=com.whatsapp`, `groupIdentifier=wa_public_beta` taşır. Uygunluk için bir Meta AppManager device id gerekir (content provider `content://com.facebook.appmanager.attribution`, pref `preloads_app_manager_id`); onsuz ekran "unavailable" gösterir | `SettingsEarlyAccessActivity`, `X/Hwv`, `X/K3f`, `X/K3L` | found |
| Kimler kaydolabilir | Yalnızca Meta'nın AppManager/Oxygen preload'unu taşıyan cihazlar (`inferred`: düz bir Play telefonunda id yoktur) | | inferred |
| Business Oxygen değerleri | `group_identifier` / `package_name` Business smali'sinde açık metin olarak bulunamadı | | unknown |
| Google Play testing | Expired dialog'undan açılan `https://play.google.com/apps/testing/<package>` bağlantısı; uygulama içi "join" UI'ı yok | `X/07p.A05` | found (bağlantı), inferred (bir Play beta track'i var; aynı bağlantı 2.25.20.83 paylaşılan kodunda da var) |
| Play installer kontrolü | `getInstallerPackageName(self) == "com.android.vending"` on-demand module installer davranışını seçer (`X/1eV`, `X/0sH`) | | found; sideload davranışı inferred |
| Web beta sync | bağlı bir web istemcisinden gelen app-state action `external_web_beta` (`ExternalWebBetaAction{isOptIn=1}`); telefon yalnızca yansıtır | | found |

Her programın ayrıntıları (Oxygen mutation id'leri, dogfooder satırı, bug bash) [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6 ve research archive notu `Etc/dev-beta-features-2.27.2.2/research/beta-programs-optin.md` içindedir.

İmza ile kanalı birbirine bağlayan zincir (bütünüyle `inferred`, her düğüm `found`):

```
 [Meta build pipeline] beta flavour, compiled expiry = build + 47 d
        │
        ▼
 [Google Play / Oxygen] distribution; Play adds source stamp (§4)
        │
        ▼
 [Device] v3 lineage checked by the OS (SDK 33+: WhatsApp LLC cert)
        │
        ▼
 [App start] Roadblocks: forced pref > client pref > compiled date (§9)
        │      client self-check: cert hash -> WAM 6251 (telemetry)
        ▼
 [Expired] dialog -> Google Play / "Leave Testing Program" link
```

---

## 11. Tuzaklar ve temel ayrımlar

| Karışıklık | Gerçek |
|---|---|
| "APK'nın 2 imzacısı var" | `apksigner` için tek imzacı; iki sertifika tek bir rotation lineage'ıdır |
| "Brian Acton sertifikası mevcut sertifikadır" | Yalnızca SDK 24-32 ve v1 bloğu için; SDK 33+ `WhatsApp LLC` kullanır |
| "Source stamp = WhatsApp'ın imzası" | Play'den dağıtılan artifact üzerindeki Google'ın stamp'idir |
| "Code-transparency sertifikası = APK imza sertifikası" | Farklı anahtar (`00:47:44…`, Meta Platforms Inc.), farklı amaç |
| "6251 = 1 bir şeyi zorlar" | Yalnızca telemetri özniteliği; enforcement bulunamadı |
| "Sona erme hesap başınadır (telefon numarası jitter'ı)" | 2.27.2.2'de değil; tek derlenmiş tarih, artı sunucu override pref'leri |
| "`build-channel-gates` build'e gömülü tarih yok diyor" | O önceki research archive geçişi yalnızca pref'leri buldu; `X/0A7` içindeki derlenmiş sabit sonraki beta-programs geçişiyle bulundu ve burada yeniden doğrulandı |
| Bu raporda `X/*` id'leri | 2.27.2.2'ye sürüm etiketli; build başına döner |

---

## 12. Notlar / sınırlar

Yalnızca statik analiz. Hiçbir şey cihazda veya sunucuda test edilmedi; trafik yakalanmadı. İmza bulguları, gönderilen dosyaların `apksigner`, `keytool` ve `openssl` çıktılarından gelir; kod bulguları, 2.27.2.2 apktool ağaçlarının smali'sinden gelir.

| Öğe | Durum |
|---|---|
| Source-stamp sertifikasının köke zincir doğrulaması | yapılmadı (sabitlenmiş trust anchor yok); `apksigner`'ın `SourceStamp: true` çıktısı olduğu gibi kabul edildi (ötesi `unknown`) |
| v4 şeması | değerlendirilmedi (`.idsig` yok) (`unknown`) |
| Lineage'ın rotation tarihi ve rotation nedeni | pakette yok (`unknown`) |
| 2.26.48.10 öncesi build'ler, 2.26.49.5 öncesi Business | kontrol edilmedi (`unknown`) |
| İstemci self-check'inin gömülü beklenen sertifika değerleri ve §3 parmak izleri | yeniden karşılaştırılmadı (`unknown`) |
| Business code-transparency sertifikası | research archive'e göre aynı (eski build); 2.27.2.2 için yeniden çıkarılmadı (bu build için `unknown`) |
| Code-transparency JWT'lerinin imza geçerliliği | doğrulanmadı (`unknown`) |
| `expiration_time` / `client_expiration` hangi hata koduyla gelir | docs beta raporunda kayıtlı (405 + `t`); research archive beta-programs geçişi `unknown` bıraktı; burada yeniden izlenmedi |
| Sona erdiğinde diğer `X/0A7` çağıranlarının (registration, `PopupNotification`, `ProfilePhotoReminder`, `InstrumentationAuthActivity`, `WaAccountsCenterServiceBinder`, `FamilyAppsCredentialsProvider`) etkisi | izlenmedi (`unknown`) |
| 2.27.2.2'de 0x5617 ve dev-signature props için derlenmiş AB varsayılanları | yalnızca 2.26.35.8 katalog varsayılanları (false) biliniyor; canlı değer hesap başına sunucu tarafından atanır (`unknown`) |
| Bir Play beta track'inin var olup olmadığı | yalnızca bir opt-out bağlantısı bulundu (`inferred`) |
| Business Oxygen `group_identifier` / `package_name` | `unknown` |
| Source-stamp zaman damgası anlamı | `inferred` (Play'in artifact'ı stamp'lediği zaman) |
| Bu raporda yeniden doğrulanmayanlar | Oxygen/App Manager iç yapısı, bug-bash, telemetri öznitelik sayıları, `X/ZBp` universe adları, 2.25.20.83 baseline karşılaştırması (research archive'den ve docs beta raporundan alındı) |
| Bu raporda yeniden doğrulananlar | consumer ve Business `base.apk` ile tüm yerel split'ler üzerinde `apksigner`; `keytool` ile v1 sertifikası; `openssl` ile code-transparency sertifikası; `X/0A7` / `X/09v` smali'sindeki sona erme sabitleri ve öncelik sırası; manifest izin sayıları; `apktool.yml` SDK seviyeleri |
| Yerel Business bundle'ı | yalnızca `base`, `split_config.arm64_v8a`, `split_config.xxhdpi` içerir (`split_i18n_de` yok) |
