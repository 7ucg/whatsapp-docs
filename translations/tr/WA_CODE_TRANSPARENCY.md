<!-- src-sha1: fa2d985bfc158445597322c2a44286475f2fcaab -->
# WhatsApp Code Transparency — Full RE Report
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** APK code-transparency JWT'leri (`fb_code_transparency_signed.jwt`, `code_transparency_signed.jwt`): biçim, imzalama sertifikası, sürüm başına manifest içeriği, yerel doğrulama, uygulama içi kullanım; ayrıca bunlarla ilgisi olmayan native artifact-transparency doğrulayıcısı `libtransparency.so` (Ed25519 profilleri, protobuf düzeni, sonuç kodları)

---

## 1. Genel bakış

"Transparency" WhatsApp Android APK'sinde **birbiriyle ilgisiz** iki mekanizmayı adlandırır. Bunları birleştirmeyin.

| | Bundle code transparency | Native artifact transparency |
|---|---|---|
| Ne | Gönderilen kod dosyalarının SHA-256 özetlerini listeleyen iki imzalı JWT dosyası | `libtransparency.so`, sunucu imzalı artifact kayıtları için bir JNI Ed25519 doğrulayıcısı |
| Dosyalar | `assets/fb_code_transparency_signed.jwt`, `META-INF/code_transparency_signed.jwt` | `libtransparency.so` (1 export), Java sınıfı `com.whatsapp.infra.transparency.TransparencyVerifier` |
| Kapsam | APK'nin kendi kodu: `classes*.dex`, `lib/**/*.so`, bazı `assets/` tanımlayıcıları, `AndroidManifest.xml` | İndirilen/üretilen artifact'lar: cihaz üstü ML model defteri (scam tespiti), federated-analytics işleri |
| İmzalayan | Her JWT'ye gömülü (`x5c`) Meta self-signed RSA sertifikası | `.so` içine gömülü Meta Ed25519 anahtarları (4 public key) |
| Doğrulayan | Uygulama değil (referans bulunamadı, bölüm 6); JWT + APK'ye sahip harici taraf | Uygulamanın kendisi, çalışma zamanında, artifact başına |
| İkisi arasındaki bağın katmanı | kodda bulunamadı (yokluktan `inferred`) | |

Research archive dokümanı `Etc/code-transparency.md` yalnızca JWT tarafını anlatır ve `libtransparency.so`'yu tamamlayıcı olarak adlandırır; kod ikisi arasında bir veri akışı göstermez (`inferred`, bölüm 8).

Kanıt: JWT yapısı `found` (çözülmüş header/payload/sertifika, ayrıca 2.27.2.2'de hash yeniden hesaplaması); şemanın platform amacı `inferred` (genel Android App Bundle bilgisi, dosyalarda belirtilmemiş); `libtransparency.so` ELF olguları ve decompile `found`; canlı sunucuda veya cihazda hiçbir şey `tested` değil. İlgili raporlar: `WA_NATIVE_LIBS.md` (kütüphane kataloğu), `WA_CENSORSHIP_CIRCUMVENTION.md` (`libgojni.so` proxy köprüsü), `WA_CLIENT_INTEGRITY.md`, `WA_CLIENT_MOD_DETECTION.md`, `WA_DEV_BETA_FEATURES.md` (debug politika adları).

---

## 2. Bundle code transparency: dosyalar ve biçim

### 2.1 Dosyalar

| Dosya | APK içindeki yol | Boyut 2.26.34.4 | Boyut 2.27.2.2 consumer | Boyut 2.27.2.2 Business |
|---|---|---|---|---|
| `fb_code_transparency_signed.jwt` | `assets/` | 19,690 B | 28,286 B | 9,722 B |
| `code_transparency_signed.jwt` | `META-INF/` | 9,462 B | 21,658 B | 10,298 B |

Her ikisi de consumer ve Business'ta aynı iki yolda bulunur (`found`, 2.26.33.74 Business, 2.26.49.5 ve 2.27.2.2 Business). 2.26.34.4 sütunundaki boyutlar consumer build'e aittir.

### 2.2 Zarf

| Öğe | Değer | Katman |
|---|---|---|
| Biçim | JWS compact serialization, `header.payload.signature`, base64url | `found` |
| Header | `{"typ":"jwt","alg":"RS256","x5c":[<1 entry>]}` | `found` |
| İmza uzunluğu | 512 bayt (RSA-4096 modulus boyutu, uzunluktan `inferred`; her iki dosya, 2.27.2.2 consumer) | `found` (uzunluk), `inferred` (anahtar boyutu) |
| `x5c` | tam olarak bir DER sertifikası, base64 (standart, base64url değil) | `found` |
| İmza doğrulaması | research archive'de ve burada yapılmadı | `unknown` |

### 2.3 İmzalama sertifikası (`x5c[0]`)

DER baytları iki dosyada ve consumer ile Business arasında bayt bayt aynıdır; 2.26.34.4'te dört çıkarımın tamamında ve yine 2.26.49.6 / 2.27.2.2'de `openssl x509` ile doğrulandı (`found`). Anahtar 2.26.34.4'ten beri değişmedi.

| Alan | Değer |
|---|---|
| Subject = Issuer (self-signed) | `C=US, ST=California, L=Menlo Park, O=Meta Platforms Inc., OU=Meta Mobile, CN=Meta Platforms Inc.` |
| notBefore | 2026-08-18 19:47:11 GMT |
| notAfter | 2028-08-17 19:47:11 GMT |
| Serial | `3171FA94189FD3FD6924A48D160607F559CBA4F4` |
| SHA-256 fingerprint | `00:47:44:57:14:90:C7:08:69:EC:18:05:1A:E7:15:D0:C5:81:B8:E1:62:DC:16:58:B4:89:01:6C:A1:25:79:76` |

2026-08-18'de başlayan 2 yıllık pencere yakın zamanda verilmiş bir anahtara işaret eder (`inferred`); eski bir sertifikanın yerini alıp almadığı `unknown` (eski APK anlık görüntüleri karşılaştırılmadı). Sertifika self-signed olduğundan tek başına güven çıpası değildir: bir doğrulayıcının fingerprint'e bağımsız bir kanaldan ulaşması gerekir.

### 2.4 Amaçlanan şema (`inferred`)

Google'ın bundletool'u, bundle build zamanında imzalı bir code-transparency JWT üretebilir. Geliştiricinin kendi anahtarı (Play upload/dağıtım anahtarından ayrı), her DEX ve native kütüphane dosyasının SHA-256'sıyla bir manifesti imzalar. JWT'ye ve teslim edilmiş bir APK/split'e sahip bir taraf, özetleri yeniden hesaplayıp dağıtıcının getirdiği yeniden imzalamayı veya kod değişikliğini tespit edebilir. Standart araçlar kapsamı `classes*.dex` ve `lib/**/*.so` ile sınırlar. Bu amaç dosyaların kendisinde belirtilmemiştir.

---

## 3. Manifest şemaları

İki dosya yapısal olarak farklıdır, birbirinin kopyası değildir (`found`).

| | `assets/fb_code_transparency_signed.jwt` | `META-INF/code_transparency_signed.jwt` |
|---|---|---|
| Payload kökü | `{"versions":[{"version":4,"codeTransparencyRelatedFile":[...]}]}` | `{"codeRelatedFile":[...]}` |
| Sürüm sarmalayıcı | evet, `version: 4` | yok |
| Özet anahtarı | `digest` | `sha256` |
| Yol anahtarı | `apkPath` (düz, APK'ye göreli) | `path` (bundle'a göreli, modül önekli) + yalnızca native kütüphaneler için `apkPath` |
| `type` anahtarı | yalnızca manifest girdisinde (`ANDROID_MANIFEST_V2`); diğer tüm girdiler tipsiz | her girdide: `NATIVE_LIBRARY` veya `DEX` |
| `AndroidManifest.xml` girdisi | evet | hayır |
| Kapsam | `lib/`, `assets/` (modül tanımlayıcıları), `classes*.dex` (2.26.49.6'dan beri), manifest | `classes*.dex`, tüm modüllerin native kütüphaneleri |
| Standart bundletool'a en yakın | hayır; `fb_` öneki Meta'nın bir üst kümesine işaret eder (`inferred`) | evet |

Girdi biçimleri:

| Şema | Girdi | Anahtarlar |
|---|---|---|
| `fb_` | manifest | `apkPath`, `digest`, `type: "ANDROID_MANIFEST_V2"`, `manifestAndResources: {}` |
| `fb_` | lib / asset / dex | `apkPath`, `digest` |
| META-INF | `NATIVE_LIBRARY` | `type`, `path`, `apkPath`, `sha256` |
| META-INF | `DEX` | `type`, `path`, `sha256` (`apkPath` yok) |

Özetler her ikisinde de 64 hex karakterdir (SHA-256). Her iki dosyada bulunan kütüphaneler için özetler eşittir (`found`: `libunwindstack_binary.so`, `libsuperpack.so`, diğerleri).

### 3.1 META-INF `path` alanında modül ataması

| Modül öneki | Anlam | Katman |
|---|---|---|
| `base/` | base modül (`base/dex/classesN.dex`, `base/lib/<abi>/...`) | `found` |
| `proxyservice/` | `libgojni.so`'yu (4 ABI) barındıran dynamic-feature/asset modülü | `found` |
| `npu_sr_qnn`, `npu_sr_qnn_v68`, `_v69`, `_v73`, `_v75`, `_v79`, `_v81` | Qualcomm QNN HTP asset modülleri, yalnızca consumer | `found` |

`fb_` JWT, `assets/app_modules/contents/proxyservice.json` ve `proxyservice.config.{x86_64,x86,armeabi_v7a,arm64_v8a}.json` modül tanımlayıcılarını özetleriyle listeler (`found`, 2.27.2.2'de consumer ve Business'ta aynı).

---

## 4. Sürüm başına içerik

### 4.1 Girdi sayıları

| Sürüm | Uygulama | `fb_` girdileri | META-INF girdileri | Katman |
|---|---|---|---|---|
| 2.26.34.4 | consumer | 94 (1 manifest + 93 lib/assets) | 28 (16 `NATIVE_LIBRARY` + 12 `DEX`) | `found` |
| 2.26.33.74 | Business | 27 | 24 | `found` |
| 2.26.49.6 | consumer | 137 | 71 (55 + 16) | `found` |
| 2.26.49.5 | Business | 38 | 33 | `found` |
| 2.27.2.2 | consumer | 137 | 71 (55 `NATIVE_LIBRARY` + 16 `DEX`) | `found` |
| 2.27.2.2 | Business | 38 | 33 (16 + 17) | `found` |

2.27.2.2'deki sayılar 2.26.49.6'ya eşittir; 2.26.34.4'ten 2.26.49.6'ya büyüme şema değişikliğinden değil, yeni kapsamdan geldi.

### 4.2 2.27.2.2 dökümü

| JWT | Uygulama | Bileşim | Katman |
|---|---|---|---|
| `fb_` | consumer | 1 `ANDROID_MANIFEST_V2` + `assets/` altında 104 + `lib/` altında 16 + 16 `classes*.dex` | `found` |
| `fb_` | Business | 1 manifest + 8 `assets/` + 12 `lib/` + 17 dex | `found` |
| META-INF | consumer | `base` 32, `proxyservice` 4, 7 QNN modülü x 5 = 35 (toplam 71) | `found` |
| META-INF | Business | `base` 29, `proxyservice` 4 (toplam 33; 16 native = `libgojni`, `libs`, `libsuperpack`, `libunwindstack_binary` x 4 ABI) | `found` |

QNN modülleri (7 x 5 dosya, yalnızca consumer META-INF, Business JWT'lerinde `npu_sr_qnn` yolu yok): `libQnnHtp.so`, `libQnnSystem.so`, `libQnnHtpV<nn>Skel.so`, `libQnnHtpV<nn>Stub.so`, `libqnn_htp_<variant>_abi_placeholder.so` (`found`).

### 4.3 Sürüme göre kütüphane özetleri (SHA-256, kısaltılmış)

| Kütüphane | ABI | 2.26.34.4 | 2.26.49.6 | 2.27.2.2 |
|---|---|---|---|---|
| `libgojni.so` (`proxyservice`) | arm64-v8a | `aa8dc6d4...` | `75ddf6b2...` | `75ddf6b2...` (consumer = Business) |
| `libgojni.so` | x86_64 / x86 / armeabi-v7a | kaydedilmedi | kaydedilmedi | `ab043589...` / `8349b0d1...` / `4257d08f...` |
| `libsuperpack.so` | x86_64 | `481c4ce7...` | kaydedilmedi | `481c4ce7...` |
| `libsuperpack.so` | arm64-v8a | kaydedilmedi | kaydedilmedi | `fe24d809...` |
| `libunwindstack_binary.so` | x86_64 | `20a153c3...` | kaydedilmedi | `42a71d55...` |
| `libunwindstack_binary.so` | arm64-v8a | kaydedilmedi | kaydedilmedi | `4ee16d0c...` |
| `libs.so` (superpack container) | arm64-v8a | listelenmedi | listelendi (consumer) | `3fc61f23...` (consumer) |
| `libs.so` | x86_64 | listelenmedi | listelendi | `ddae7a6b...` (consumer), `578de9b3...` (Business) |
| `libs.so` | arm64-v8a, Business | listelenmedi | Business'ta listelenmedi | `a09991fb...` |
| `proxyservice.json` tanımlayıcısı | yok | kaydedilmedi | kaydedilmedi | `81cf1770...` |

Tüm değerler `found`. 2.26.34.4 `libgojni.so` arm64 özeti 2.26.49.6'dan farklıdır, yani proxy binary'si aradaki sürümlerde değişti; 2.26.49.6'dan 2.27.2.2'ye değişmedi. `libsuperpack.so` x86_64 2.26.34.4'ten beri değişmedi; `libunwindstack_binary.so` 2.26.34.4'ten sonra bir noktada yeniden derlendi (değişim noktası `unknown`, 2.26.49.6 bu kütüphane için karşılaştırılmadı).

Research archive'in önceki "Business `libs.so` göndermez" notu 2.26.49.6 karşılaştırma metni için doğruydu, ancak **2.27.2.2'de yanlıştır**: Business, META-INF JWT'sinde 4 ABI'nin tamamı için `base/lib/<abi>/libs.so` listeler; özetler consumer'ınkinden farklıdır. Business `libSecureComponent.so`'yu listelemez. `libs.so` Business `fb_` JWT'sinde yoktur (`found`). Business 2.26.49.5'in `libs.so` listeleyip listelemediği yeniden kontrol edilmedi (`unknown`).

### 4.4 `libproxyservice.so` yok

Hiçbir kontrol edilen sürümde iki JWT'de de `libproxyservice*` girdisi yoktur (`found`). `proxyservice` modülüne atfedilen tek native nesne `libgojni.so`'dur; modül `fb_` JWT'de yalnızca tanımlayıcı JSON olarak görünür. Proxy köprüsü rolü için `WA_CENSORSHIP_CIRCUMVENTION.md`'ye bakın; orada adı geçen `libproxyservice.so`'nun eski veya yeniden adlandırılmış bir artifact olup olmadığı `unknown`.

---

## 5. Yerel doğrulama

### 5.1 Hash yeniden hesaplaması (2.27.2.2, `found`)

Yöntem: JWT payload'ını çöz, listelenen dosyaları `base.apk` ve `split_config.arm64_v8a.apk` içinden yeniden hash'le, karşılaştır.

| Kontrol | Consumer | Business | Sonuç |
|---|---|---|---|
| `fb_` girdileri vs `base.apk` | 121'den 120'si eşleşir (104 asset + 16 dex) | 26'dan 25'i eşleşir (8 asset + 17 dex, research archive'in saydığı gibi) | manifest girdisi hariç hepsi eşleşir |
| DEX sayısı | `classes.dex` + `classes2..16.dex` = 16 | 17 | her iki JWT'deki DEX girdilerine eşit |
| arm64-v8a split kütüphaneleri | `libsuperpack.so`, `libunwindstack_binary.so`, `libs.so` META-INF JWT ile eşleşir | yeniden çalıştırılmadı | `libgojni.so` yerel split'te yok, hash yeniden kontrol edilmedi |

`AndroidManifest.xml` eşleşmez: özet `ANDROID_MANIFEST_V2` bundle biçimine aittir ve kurulu binary manifest'ten yeniden hesaplanamaz. Bundle manifest'e karşı doğrulanıp doğrulanmadığı `unknown`.

### 5.2 Doğrulama adımları (kendi gözlemim, dosyalardan değil)

| Adım | Eylem |
|---|---|
| 1 | JWT'yi `.` üzerinden böl; header ve payload'ı base64url çöz (yeniden pad'le) |
| 2 | `x5c[0]`'ı Base64 çöz, `openssl x509 -inform DER -noout -subject -issuer -dates -serial -fingerprint -sha256` çalıştır, bölüm 2.3 ile karşılaştır |
| 3 | RS256 imzasını sertifikanın public key'i ile doğrula (bu projede yapılmadı) |
| 4 | Listelenen her yol için APK/split içindeki dosyanın SHA-256'sını al, `digest` / `sha256` ile karşılaştır |
| 5 | Güven kararını yalnızca fingerprint bağımsız bir kaynaktan geldiyse geçerli say |

Kullanım: yerel decompile ağacının Meta'nın build'inin imzaladığına eşit olduğuna dair bütünlük taban çizgisi; sürümler arası ucuz diff (özetleri karşılaştır, decompile gerekmez).

### 5.3 APK v1 imzasıyla ilişki

2.27.2.2 consumer APK'sinin `META-INF/MANIFEST.MF` dosyası her iki JWT dosyasını kendi SHA-256 girdileriyle listeler (`found`: `META-INF/code_transparency_signed.jwt` ve `assets/fb_code_transparency_signed.jwt`). Yani JWT dosyalarının kendisi, içerdikleri özetlerden ayrı olarak normal APK imzası tarafından kapsanır.

---

## 6. Uygulamanın JWT'lerle yaptığı

| Soru | Cevap | Katman |
|---|---|---|
| smali iki dosya adından birine (`code_transparency`, `fb_code_transparency`) referans veriyor mu? | consumer 2.27.2.2'nin hiçbir `smali*` ağacında eşleşme yok (yalnızca `original/META-INF/MANIFEST.MF` ve `BNDLTOOL.SF` adı içerir) | `found` |
| Uygulama bunları çalışma zamanında ayrıştırıyor veya doğruluyor mu? | uygulama içi tüketici bulunamadı; native veya reflective erişim dışlanmadı | `inferred` (yokluktan negatif) |
| Bunları kim tüketir? | JWT'ye ve bir APK/split'e sahip harici bir doğrulayıcı (bölüm 2.4) | `inferred` |
| `BNDLTOOL.SF` varlığı | `original/META-INF/BNDLTOOL.SF` bundletool'un ürettiği imza dosyasıdır, bundle build hattıyla tutarlıdır | `found` (dosya), `inferred` (anlam) |

---

## 7. Native artifact transparency: `libtransparency.so`

### 7.1 ELF olguları

| Öğe | 2.26.49.6 | 2.27.2.2 | Katman |
|---|---|---|---|
| Boyut | 49,720 B | 50,424 B (+704) | `found` |
| sha256 | `c0246271...f6ae` | `716c1410...45f7` | `found` |
| build-id | `4466f12f1a8761cba32b8f8ad32ac13ae2702cea` | `32f4553400046a574e7a3cd255db1a79c864112a` | `found` |
| Export | 1: `Java_com_whatsapp_infra_transparency_TransparencyVerifier_nativeVerifyTransparentArtifact` | aynı, offset 0x4b88 (eskiden 0x4afc) | `found` |
| NEEDED | `libsodium.so`, `liblog.so`, `libc++_shared.so`, `libc.so` | aynı | `found` |
| Crypto import | yalnızca `crypto_sign_open` (libsodium) | aynı | `found` |
| Import'lar | 76 (36.1: 75; +`__register_atfork`, `stderr` `__sF`'nin yerini alır) | 49.6 ile aynı | `found` |
| 2.26.36.1 boyutu | 59,960 B | yok | `found` |

2.27.2.2 hükmü (`found`): yalnızca yeniden derleme. Aynı mantık, veri, anahtarlar, profiller, namespace'ler ve maksimum yaş. Farklar toolchain kaynaklıdır: yeni `.note.gnu.property` bölümü, yeni build-id, yaklaşık 0x8c kaydırılmış offset'ler, birkaç outlined C++ yardımcısı (4 küçük eklenmiş fonksiyon, amaç `inferred`). Fonksiyon diff'inde "kaldırılmış" olarak listelenen 13 `SignatureResponse` vtable yuvası bir Ghidra toplu döküm artefaktıdır, kaldırılmış kod değildir (kod kaydırılmış adreslerde kelime kelime eşleşir).

### 7.2 Java tarafı

| Öğe | Değer | Katman |
|---|---|---|
| Sınıf | `com.whatsapp.infra.transparency.TransparencyVerifier`, `System.loadLibrary("transparency")` yükler | `found` |
| Native imza | `nativeVerifyTransparentArtifact([B proof, [B expectedDigest, String policyName)I` | `found` |
| Sarmalayıcı | `A00(policyName, proof, expectedDigest)`; "Proof bytes are empty", "Expected digest is empty", "Policy name is empty" için koruma yapar; `0` = OK, diğer `n` "Transparency verification failed with native error code n" olur | `found` (2.26.49.6 smali) |
| Çağıranlar 2.26.49.6 | `X/1hO` (ODML model defteri kontrolü, politika `odml_prod`, imzalı içeriğin SHA-256'sı özet olarak geçirilir), `X/WrO`, `X/Xsh` (reflective `verify([B[BLjava/lang/String;)` referansı), `FaReportingOrchestrator` (`fa_job_prod`) | `found` |
| Çağıranlar 2.27.2.2 | `smali/X/1gh`, `X/Rid`, `X/Qnl`, `FaReportingOrchestrator` (`fa_job_prod`); `TransparencyVerifier` `smali_classes13` içinde | `found` |
| Model kontrolü yakınında görülen string'ler | `LEDGER_VERIFICATION_FAILED`, "Failed to build SignatureResponse for model " | `found` |

Obfuscate edilmiş çağıran id'leri her build'de döner; 49.6 ve 2.27.2.2 kümeleri farklıdır ve hiçbiri sonraki build'ler için güncel değildir.

### 7.3 Protobuf düzeni (paket `facebook.bt`, protobuf-lite 3.20.3)

| Mesaj | Alan | Numara | Tip | Kullanım |
|---|---|---|---|---|
| `Epoch` | `inner` | **1** | uint64 | epoch sayacı |
| `SignatureMessage` | `version` | **1** | uint32 | kayıt sürümü |
| | `namespace` | **2** | string | artifact namespace'i, profil izin listesine karşı kontrol edilir |
| | `timestamp` | **3** | uint64 | milisaniye |
| | `epoch` | **4** | `Epoch` | |
| | `digest` | **5** | bytes | artifact içeriğinin SHA-256'sı (hash Java çağıranı tarafından hesaplanır) |
| `SignatureResponse` | `message` | **1** | `SignatureMessage` | |
| | `signature` | **2** | bytes | ayrık Ed25519 imzası, 64 B |
| | `key_id` | **3** | uint32 | isteğe bağlı; doğrulama anahtarını seçer |
| | `serialized_message` | **4** | bytes | isteğe bağlı; imzalanan tam baytlar |

`found`: alan numaraları serializer tag'lerinden okundu (`SignatureMessage` için `0x08/0x12/0x18/0x22/0x2a`, `SignatureResponse` için `0x0a/0x12/0x18/0x22`), 2.27.2.2'de değişmedi. Aynı düzen `libohai.so` içinde protobuf-c tanımlayıcıları olarak da görünür (bkz. `WA_NATIVE_LIBS.md`).

### 7.4 Doğrulama profilleri (politika adı argümanı)

Beşi de `max_age` 0x76a700 s = 7,776,000 s = 90 gün taşır (`found`, export'ta beş store, 2.27.2.2'de değişmedi).

| Politika | İzin verilen namespace'ler | Anahtar kümesi | Kullanım |
|---|---|---|---|
| `fa_job_prod` | `prod.whatsapp_federated_analytics_jobs` | prod (2 anahtar) | federated-analytics iş artifact'ları, `FaReportingOrchestrator` |
| `fa_job_debug` | `test.` ve `prod.whatsapp_federated_analytics_jobs` | debug birleşimi (4 anahtar) | debug hook |
| `odml_prod` | `prod.whatsapp_odml_scam_detection`, `prod.whatsapp_odml_scam_detection_groups` | prod (2 anahtar) | cihaz üstü ML model defteri |
| `odml_staging` | aynı 4 (`test.` + `prod.` x 2 ad) | debug birleşimi | staging |
| `odml_debug` | aynı 4 | debug birleşimi | debug hook |

`whatsapp_federated_analytics_jobs` ve `whatsapp_odml_scam_detection_groups` namespace'leri ilk kez 2.26.49.6'da görünür; 2.26.36.1'de yalnızca `whatsapp_odml_scam_detection` vardı (`found`). Artifact'ların amacı adlardan `inferred`. Debug politika adları `WA_DEV_BETA_FEATURES.md`'de test hook'ları olarak da listelenir; gönderilen çağıranların kullandığı politikalar prod olanlardır.

### 7.5 Gömülü anahtarlar

| Küme | Anahtar id'leri | Nerede | Katman |
|---|---|---|---|
| yalnızca debug | 177, 206 | `.rodata`, 2.26.49.6 offset 0x29cc, 2 girdi | `found` |
| prod | 212, 187 | `.rodata`, 2.26.49.6 offset 0x2a14, 2 girdi | `found` |

Girdi biçimi: u32 little-endian anahtar id'si ve ardından 32 baytlık Ed25519 public key. 2.27.2.2'de dördü de 10848, 10884, 10920, 10956 dosya offset'lerinde bayt bayt aynıdır. Anahtar değerleri research archive `functions.md` bölüm 3'tedir (public key'ler, burada çoğaltılmadı). Her anahtar id'si kendi public key'inin son baytına eşittir (desen olarak `found`); bunun tasarım gereği olduğu `inferred`. Hangi anahtarların aktif olduğu ve private yarıların kimde olduğu `unknown`.

### 7.6 Algoritma (`found`, 2.26.49.6 decompile'ı, 2.27.2.2'de değişmedi)

```
resp = parse SignatureResponse(proof)           -> fail: 1
policy = lookup profile(policyName)             -> unknown/null: 6
digest argument empty                           -> 3
msg = resp.serialized_message if present else serialize(resp.message)
if key_id absent: try every key of the profile
else:             key = profile.keys[key_id]    -> miss: "Invalid key id"
verify: crypto_sign_open(sig(64) || msg, pk)    -> fail: "Invalid signature"
if serialized_message present:
    reparse it, require equal to resp.message in order:
    version, namespace, timestamp, epoch, digest
    -> "<Field>s are different", logged to std::cout as "Failed match: ..."
any failure above                               -> 2
resp.message.digest != digest argument          -> 3
resp.message.namespace not in profile.ns        -> 4
ts = timestamp/1000; ts < now && now - ts > max_age -> 5
else                                            -> 0
```

| Kod | Anlam | Katman |
|---|---|---|
| 0 | tüm kontroller geçti | `found` |
| 1 | proof boş veya `SignatureResponse` ayrıştırması başarısız | `found` |
| 2 | imza veya alan eşitliği hatası | `found` |
| 3 | digest boş veya beklenen digest'ten farklı | `found` |
| 4 | namespace profil tarafından izin verilmiyor | `found` |
| 5 | 90 günden eski | `found` |
| 6 | politika null, bilinmiyor veya JNI string alımı başarısız | `found` |

Ayrıntılar: ayrık imza, libsodium'un attached `crypto_sign_open`'ını beslemek için mesajın önüne eklenir (yardımcı `FUN_00105e14`, research archive'de atanmış bir ad, özgün sembol değil). Gelecekteki bir timestamp hiçbir zaman süresi dolmuş olarak raporlanmaz (yaş kontrolü `ts < now` ile korunur). Kütüphane Merkle, inclusion-proof, checkpoint, witness veya cosignature mantığı içermez: yalnızca Ed25519 + alan eşitliği + namespace + yaş (decompile olarak `found`; negatif yokluktan `inferred`). Varsa bu kontroller başka yerdedir (research archive bunları `libohai.so` içine yerleştirir).

---

## 8. Temel ayrımlar

| Karıştırmayın | Neden |
|---|---|
| Bundle code-transparency JWT vs `libtransparency.so` | farklı imzalayan (RSA self-signed sertifika vs 4 gömülü Ed25519 anahtarı), farklı nesne (APK kod dosyaları vs çalışma zamanı artifact'ları), farklı doğrulayıcı (harici vs uygulama içi). Paylaşılan kod veya veri bulunamadı. |
| `fb_code_transparency_signed.jwt` vs `code_transparency_signed.jwt` | farklı şema, özet anahtar adı ve kapsam; örtüşme yalnızca native-lib özetlerinde |
| JWT `digest` eşleşmesi vs imza geçerliliği | digest eşleşmesi dosyanın listelenen baytlara eşit olduğunu söyler; imza ve sertifika fingerprint'i kontrol edilmedikçe hiçbir şeyi kanıtlamaz (burada yapılmadı) |
| Debug politika adları vs production | `fa_job_debug`, `odml_debug`, `odml_staging` `test.*` namespace'lerini ve 4 anahtarlı birleşimi kabul eder; gönderilen çağıranlar `fa_job_prod` / `odml_prod` kullanır |
| Key transparency (hesap anahtarları) vs code/binary transparency | `WA_NATIVE_LIBS.md`, `libwhatsappmerged.so` içinde bir key-transparency doğrulayıcısı listeler; bu, buradaki iki mekanizmanın ikisinden de ayrı bir alt sistemdir |

---

## 9. Notlar / sınırlar

- Yalnızca statik analiz. Trafik yakalanmadı, cihazda çalıştırılmadı, canlı sunucu etkileşimi yok; buradaki hiçbir şey `tested` değil.
- JWT olguları APK'ye gömülü dosyaların çözülmesinden gelir; research archive'de tutulan ham kopyalar yalnızca 2.26.34.4 çiftidir. 2.26.49.6 ve 2.27.2.2 sayıları research archive'in yeniden doğrulama geçişlerindendir; smali yokluk kontrolü, JAR manifest girdileri ve imza uzunluğu consumer 2.27.2.2 apktool ağacında doğrudan yeniden kontrol edildi.
- `libtransparency.so` decompile'ı (algoritma, şema, anahtarlar) 2.26.49.6 üzerinde yapıldı; 2.27.2.2 diff ve örnek kontrollerle karşılaştırıldı, hüküm yalnızca yeniden derleme.
- Obfuscate edilmiş Java çağıranlar (`X/1hO`, `X/WrO`, `X/Xsh`, `X/1gh`, `X/Rid`, `X/Qnl`) sürüme özeldir ve değişecektir.

Bilinmeyen / doğrulanmamış:

| # | Öğe | Neden |
|---|---|---|
| 1 | İki JWT'den herhangi birinin RS256 imza geçerliliği | doğrulama hiç yapılmadı |
| 2 | `fb_` biçiminin bir Meta uzantısı mı yoksa diğer yayıncıların kullandığı bir Google varyantı mı olduğu | başka bir yayıncının APK'si karşılaştırılmadı |
| 3 | `ANDROID_MANIFEST_V2` özetinin bundle manifest ile eşleşip eşleşmediği | kurulu binary manifest'ten yeniden hesaplanamaz |
| 4 | Google Play veya başka bir tarafın JWT'leri tüketip tüketmediği | uygulama içi tüketici bulunamadı; harici kullanım gözlemlenemez |
| 5 | İmzalama sertifikasının eskisinin yerini alıp almadığı | eski anlık görüntüler karşılaştırılmadı |
| 6 | `libunwindstack_binary.so`'nun 2.26.34.4'ten sonra değiştiği sürüm | ara sürümler karşılaştırılmadı |
| 7 | Business 2.26.49.5'in `libs.so` listeleyip listelemediği | yeniden kontrol edilmedi |
| 8 | `libgojni.so` hash'inin yerel split'e karşı eşleşmesi | yerel arm64 split'te yok |
| 9 | JWT şeması ile `libtransparency.so` arasında herhangi bir veri akışı bağı | yalnızca kanıt yokluğu |
| 10 | Sunucunun `SignatureResponse`'u nasıl oluşturduğu ve `key_id`'yi nasıl seçtiği | istemciden çıkarılamaz |
| 11 | Anahtar id = public key'in son baytı olmasının tasarım gereği olup olmadığı | yalnızca `inferred` desen |
| 12 | Dört gömülü Ed25519 anahtarından hangilerinin aktif olduğu ve kimde olduğu | binary'den çıkarılamaz |
| 13 | `libtransparency.so` dışında herhangi bir Merkle/witness kontrolünün var olup olmadığı | bu raporda kapsanmadı |
| 14 | `odml_*` / `fa_job_*` namespace'lerinin arkasındaki gerçek artifact tipleri | yalnızca adlar (`inferred`) |
| 15 | Yukarıdakilerden herhangi birinin cihazdaki çalışma zamanı davranışı | hiç çalıştırılmadı |
