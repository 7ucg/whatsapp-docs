<!-- src-sha1: ca808c107723ec53fdbf6e82e50578e293d87000 -->
# WhatsApp Native Kütüphaneler Referansı — Full RE Report
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** WhatsApp Android'in gönderdiği her native `.so` kütüphanesi, bunların tersine mühendislik yapılmış rolü, 2.26.49.6'ya göre kütüphane başına 2.27.2.2 değişiklik kararı, decompilation kapsamı ve indirilebilir yeniden inşa edilmiş kaynak — research archivesunun `native-libs/` kataloğundan üretilmiştir

---

## 1. Genel Bakış

WhatsApp Android 2.27.2.2, aşağıda listelenen her `lib<name>.so` için bir tane olmak üzere **89 native kütüphane** gönderir (tüketici derlemesinin `superpack` `libs.so` dosyasından açılmış). 2.26.49.6'ya (84 kütüphane) göre: **63 değişti, 20 byte-identical, 6 yeni, 1 kaldırıldı** (`found`, `native-libs/research/2.27.2.2/facts.json` içindeki sha256 karşılaştırması). Kaynak: `WA-APK-BETA/2.27.2.2/Libs/` (superpack extract'i). **Hiçbir orijinal `.so` ikili dosyası bu repoya commit edilmemiş veya burada dağıtılmamıştır** — bunlar Meta'nın mülkiyetli, derlenmiş eserleridir ve research archive'de gitignore edilmiştir. Kütüphane başına indirilebilir olan (**Download** sütunu üzerinden) şey, bu projenin kendi materyalidir: yazılı analiz (`info.md`: ELF exports/imports/strings, inferred amaç, yapıldığı yerde Deep-RE notları, `2.27.2.2 delta` bölümü), string dökümleri, sürüm başına Ghidra fonksiyon indeksleri (`research/<version>/functions.tsv.gz`) ve — decompilation geçişinin o kütüphaneye ulaştığı yerlerde — yeniden inşa edilmiş/yeniden yazılmış C kaynağı ve ham Ghidra araştırma verisi.

ELF gerçekleri (size, exports, NEEDED, sha256, build-id) `found`'dur (ikili dosyadan doğrudan `nm`/`readelf`/`strings` ile okunmuştur). Amaç/rol, bir kütüphanenin Deep-RE yazısı olmadığı sürece isim, bağımlılıklar, exports ve strings'den `inferred`'dır (kripto/güvenlik kütüphaneleri: `libwhatsapp.so`, `libvoprf-ed25519.so`, `libvoprf-ristretto.so`, `libwasafe.so`, `libwasafedeps.so`, `libcurve25519.so`, `libsodium.so`, ACS JNI köprüsü, `libtransparency.so`, `libohai.so`). 2.27.2.2 değişiklik kararları research archive'in kütüphane başına `2.27.2.2 delta` bölümlerinden gelir: ELF/`nm`/`strings` diff'leri `found`'dur; fonksiyon düzeyindeki eşleştirme parmak izine (size + callees + strings) dayanır, bu yüzden eklenen/kaldırılan sayıları gerçek değişikliği olduğundan fazla gösterir ve belirtilmedikçe karar `inferred`'dır. Burada hiçbir şey çalışma zamanında `tested` değildir; tüm analiz statiktir.

| Sütun | Anlam |
|---|---|
| Size | 2.27.2.2'de derlenmiş `.so` boyutu, byte cinsinden (ELF, `found`) |
| Exports | 2.27.2.2'de tanımlı dinamik sembollerin sayısı (`found`, `facts.json`) |
| Provenance | Üst kaynak (upstream) açık kaynak mı yoksa WhatsApp/Meta'ya özel mi, belirlenebildiği ölçüde (research archive sınıflandırması) |
| Coverage (2.26.49.6) | Bu kütüphanenin Ghidra fonksiyonlarının, geri yüklenmiş kaynak veya deterministik trivial-fonksiyon indeksi ile kapsanan yüzdesi, **2.26.49.6 derlemesi için** (bkz. bölüm 4). Geri yüklenen kaynak 2.27.2.2'ye taşınmadı |
| Purpose | Tek satırlık rol; bir Deep-RE bölümünden `found` veya isim/exports/strings'den `inferred` |
| 2.27.2.2 | 2.26.49.6'ya göre değişiklik kararı ve boyut farkı: `identical` (aynı sha256), `rebuild only`, `minor change`, `substantial change` veya `new` |
| Download | O kütüphane için bu projenin kendi yazısı + fonksiyon indeksleri + yeniden inşa edilmiş kaynağının `.zip`'i (orijinal ikili dosya değil) |

---

## 2. Kütüphaneler

| Library | Size | Exports | Provenance | Coverage (2.26.49.6) | Purpose | 2.27.2.2 | Download |
|---|---:|---:|---|---|---|---|---|
| `libDav1dExo.so` | 332,904 | 39 | **Meta tarafından değiştirilmiş** — dav1d etrafında ExoPlayer/HeroPlayer AV1 eklentisi (`inferred`). Derinlemesine decompile edilmedi | 100% (886/886) | libdav1d üzerinde ExoPlayer/HeroPlayer AV1 yazılım-decode eklentisi (GLES + ASurfaceControl presenter) | rebuild only (+2,320 B) | [.zip](/downloads/native-libs/libDav1dExo.so.zip) |
| `libSvtAv1Enc.so` | 1,340,456 | 24 | **Upstream açık kaynak** — SVT-AV1 v4.3.1 (AOM/Intel/Netflix). RE gerekmiyor | 100% (1,773/1,773) | SVT-AV1 v4.3.1 AV1 kodlayıcı (upstream; JNI export yok, libwhatsapp'ın SvtAv1Jni native'leri üzerinden kullanılır) | minor change (+2,640 B) | [.zip](/downloads/native-libs/libSvtAv1Enc.so.zip) |
| `libandroidx.graphics.path.so` | 9,952 | 1 | **Upstream açık kaynak** — AndroidX (OSS). RE gerekmiyor | 100% (14/14) | Android < API 34 için AndroidX Path iterator JNI (Path segmentleri, conic-to-quad) | identical | [.zip](/downloads/native-libs/libandroidx.graphics.path.so.zip) |
| `libar-bundle2.so` | 2,953,064 | 166 | **Tespit edilmiş Meta framework/altyapısı** (özel WhatsApp protokol mantığı değil). Düşük deep-RE önceliği | 100% (9,166/9,166) | Meta SoLoader ile birleştirilmiş AR paketi (Hermes, IGL, Oboe, libogg, fba_manager ses grafiği) | minor change (+4,208 B) | [.zip](/downloads/native-libs/libar-bundle2.so.zip) |
| `libar-bundle3.so` | 1,796,904 | 799 | **Tespit edilmiş Meta framework/altyapısı** (özel WhatsApp protokol mantığı değil). Düşük deep-RE önceliği | 42% (2,253/5,302) | Üçüncü taraf/altyapı kodunun birleştirilmiş AR paketi (libyuv, zlib, libpng, libwebp, zstd, Yoga, folly, boost, libevent) | minor change (+104,672 B) | [.zip](/downloads/native-libs/libar-bundle3.so.zip) |
| `libar-bundle4.so` | 1,802,176 | 38 | **Tespit edilmiş Meta framework/altyapısı** (özel WhatsApp protokol mantığı değil). Düşük deep-RE önceliği | 16% (968/5,898) | Meta AR efektleri / ARD / segmentasyon paketi | minor change (+5,768 B) | [.zip](/downloads/native-libs/libar-bundle4.so.zip) |
| `libar-bundle5.so` | 7,268,392 | 1218 | **Tespit edilmiş Meta framework/altyapısı** (özel WhatsApp protokol mantığı değil). Düşük deep-RE önceliği | 20% (6,556/33,270) | Meta Spark/Arfx AR motoru paketi | substantial change (-2,321,248 B) | [.zip](/downloads/native-libs/libar-bundle5.so.zip) |
| `libar-bundle6.so` | 1,420,120 | 1 | **Tespit edilmiş Meta framework/altyapısı** (Facebook cameracore/onecamera/IGL), WhatsApp protokol mantığı değil. Kripto yok. Düşük deep-RE önceliği | yok (2.26.49.6 geri yüklemesi yok; 2.27.2.2'de yeni) | Birleştirilmiş IGLU filtre / OneCamera medya-pipeline yığını (GPU filtre grafikleri, IGLU Script, GL context glue) | new | [.zip](/downloads/native-libs/libar-bundle6.so.zip) |
| `libar-bundle7.so` | 1,707,272 | 6 | **Tespit edilmiş Meta framework/altyapısı** (WhatsApp protokol mantığı değil). Düşük deep-RE önceliği | yok (2.26.49.6 geri yüklemesi yok; 2.27.2.2'de yeni) | Meta Spark AR ("arfx") motor parçası (yalnızca C++ exports, JNI_OnLoad yok) | new | [.zip](/downloads/native-libs/libar-bundle7.so.zip) |
| `libarcore_sdk_c.so` | 68,120 | 343 | **Upstream açık kaynak** — Google ARCore SDK. RE gerekmiyor | 100% (373/373) | Google ARCore SDK C API'si | identical | [.zip](/downloads/native-libs/libarcore_sdk_c.so.zip) |
| `libavif_utils_wa.so` | 166,040 | 1 | **Meta/WhatsApp JNI yapıştırıcısı** (glue), upstream libavif üzerinde (statik gömülü). Kripto yok | yok (2.26.49.6 geri yüklemesi yok; 2.27.2.2'de yeni) | AVIF durağan görüntü decode/encode JNI (libavif gömülü; libdav1d ile decode, libSvtAv1Enc ile encode) | new | [.zip](/downloads/native-libs/libavif_utils_wa.so.zip) |
| `libbloks_gpu_query.so` | 20,672 | 1 | **Tespit edilmiş Meta framework/altyapısı** (özel WhatsApp protokol mantığı değil). Düşük deep-RE önceliği | 100% (43/43) | Bloks GPU query JNI (isimden `inferred`; yalnızca JNI_OnLoad) | rebuild only (+0 B) | [.zip](/downloads/native-libs/libbloks_gpu_query.so.zip) |
| `libc++_shared.so` | 498,736 | 297 | **Upstream açık kaynak** — LLVM libc++. RE gerekmiyor | 100% (1,234/1,234) | LLVM libc++ paylaşımlı C++ çalışma zamanı | rebuild only (+7,064 B) | [.zip](/downloads/native-libs/libc++_shared.so.zip) |
| `libctsmarttrim-frame-based-native.so` | 263,360 | 1 | **Meta'ya özel** — CVAT akıllı kırpma (smart-trim) motoru yapıştırıcısı (`inferred`). WhatsApp protokol mantığı değil | 100% (949/949) | Cihaz üzerinde kare tabanlı akıllı video kırpma (fbjni hybrid + ExecuTorch shim; `inferred`) | minor change (+1,432 B) | [.zip](/downloads/native-libs/libctsmarttrim-frame-based-native.so.zip) |
| `libcurve25519.so` | 98,008 | 14 | **Tamamen tersine mühendisliği yapılmış** (kripto/güvenlik kütüphanesi). Daha fazla RE gerekmiyor | 100% (156/156) | Bağımsız Curve25519 sağlayıcısı (libsignal curve25519 API'si) | identical | [.zip](/downloads/native-libs/libcurve25519.so.zip) |
| `libdav1d.so` | 632,736 | 16 | **Upstream açık kaynak** — dav1d (VideoLAN AV1). RE gerekmiyor | 100% (948/948) | dav1d AV1 video kod çözücü (VideoLAN) | minor change (+3,688 B) | [.zip](/downloads/native-libs/libdav1d.so.zip) |
| `libdgw-tigon-service.so` | 45,880 | 3 | **Tespit edilmiş Meta framework'ü** — Tigon MNS HTTP/QUIC servis yapıştırıcısı (glue). WhatsApp protokol mantığı değil | yok (2.26.49.6 geri yüklemesi yok; 2.27.2.2'de yeni) | Meta'nın Tigon MNS HTTP/QUIC ağ servisini ("DGW") bir Java config'inden kuran JNI glue | new | [.zip](/downloads/native-libs/libdgw-tigon-service.so.zip) |
| `libessential.so` | 261,768 | 12 | **WhatsApp/Meta'ya özel** — WhatsApp crash/ANR altyapısı. Decompile'dan yeniden türetilmiş (49.6) | 100% (787/787) | WhatsApp crash/ANR altyapısı JNI (AbortHooks, SIGQUIT ANR dedektörü, Apollo, Fixie düzeltmeleri) | minor change (+2,744 B) | [.zip](/downloads/native-libs/libessential.so.zip) |
| `libexecutorch.so` | 13,473,504 | 22 | **Upstream açık kaynak** — PyTorch ExecuTorch (OSS). RE gerekmiyor | 100% (10,022/10,022) | PyTorch ExecuTorch cihaz üzerinde ML çalışma zamanı (pyspeech, xplat_psi, transcription, smart-trim tarafından kullanılır) | minor change (+154,176 B) | [.zip](/downloads/native-libs/libexecutorch.so.zip) |
| `libfb.so` | 38,368 | 11 | **Upstream açık kaynak** — fbjni base (Meta OSS). RE gerekmiyor | 100% (93/93) | Meta fbjni temeli / C++ çalışma zamanı desteği | rebuild only (+824 B) | [.zip](/downloads/native-libs/libfb.so.zip) |
| `libfb_libyuv_jni.so` | 21,696 | 1 | **Upstream açık kaynak** — libyuv (OSS). RE gerekmiyor | 100% (47/47) | libyuv JNI (görüntü/piksel-format yardımcısı) | identical | [.zip](/downloads/native-libs/libfb_libyuv_jni.so.zip) |
| `libfb_sqlite_3540100.so` | 906,032 | 65 | **Upstream açık kaynak** — SQLite 3.54.1 (Meta `fb_sqlite_<ver>` rebuild). RE gerekmiyor | 100% (2,694/2,694) | SQLite 3.54.1 (Meta fb_sqlite yeniden derlemesi); libfb_sqlite_3530200'ün (3.53.2) halefi | identical | [.zip](/downloads/native-libs/libfb_sqlite_3540100.so.zip) |
| `libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so` | 5,824 | 6 | **Tamamen tersine mühendisliği yapılmış** (kripto/güvenlik kütüphanesi). Daha fazla RE gerekmiyor | 100% (16/16) | VOPRF API'sini dışa açan Meta ACS (Anonymous Credential Service) JNI köprüsü | identical | [.zip](/downloads/native-libs/libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so.zip) |
| `libfbjni.so` | 66,608 | 68 | **Upstream açık kaynak** — fbjni (Meta OSS). RE gerekmiyor | 100% (213/213) | Meta fbjni (C++/JNI yardımcı katmanı) | minor change (-384 B) | [.zip](/downloads/native-libs/libfbjni.so.zip) |
| `libfbjni_kt.so` | 23,872 | 1 | **Upstream açık kaynak** — fbjni (Meta OSS). RE gerekmiyor | 100% (45/45) | Meta fbjni Kotlin desteği | rebuild only (+0 B) | [.zip](/downloads/native-libs/libfbjni_kt.so.zip) |
| `libfbsocketthreadlocalscope.so` | 4,440 | 2 | **Upstream açık kaynak** — Meta OSS. RE gerekmiyor | 100% (8/8) | Meta fbjni / C++ çalışma zamanı desteği | identical | [.zip](/downloads/native-libs/libfbsocketthreadlocalscope.so.zip) |
| `libfbsofterror.so` | 14,896 | 5 | **Upstream açık kaynak** — Meta OSS. RE gerekmiyor | 100% (29/29) | Meta fbjni / C++ çalışma zamanı desteği | rebuild only (-176 B) | [.zip](/downloads/native-libs/libfbsofterror.so.zip) |
| `libfbunwindstack.so` | 330,616 | 19 | **Upstream açık kaynak** — unwindstack (AOSP). RE gerekmiyor | 100% (1,176/1,176) | Native stack unwinding (AOSP unwindstack) | rebuild only (+1,104 B) | [.zip](/downloads/native-libs/libfbunwindstack.so.zip) |
| `libffsingletonmerged.so` | 2,419,144 | 1 | **Tespit edilmiş Meta framework'ü** — Tigon ağ taşıma katmanı dahil birleştirilmiş singleton'lar. info.md'de belgelenmiş | 100% (8,278/8,278) | Birleştirilmiş Meta singleton'ları: Tigon ağ taşıma katmanı, falco/onefabric telemetrisi, SQLite glue | minor change (+39,904 B) | [.zip](/downloads/native-libs/libffsingletonmerged.so.zip) |
| `libflexlayout.so` | 47,496 | 1 | **Upstream açık kaynak** — Yoga/flexbox (OSS). RE gerekmiyor | 100% (107/107) | Yoga/flexbox yerleşim (layout) motoru | identical | [.zip](/downloads/native-libs/libflexlayout.so.zip) |
| `libforce_dlopen.so` | 8,432 | 3 | **Tespit edilmiş Meta framework/altyapısı** (özel WhatsApp protokol mantığı değil). Düşük deep-RE önceliği | 100% (17/17) | android_aware_dlopen yardımcıları (exports'tan `inferred`) | rebuild only (+400 B) | [.zip](/downloads/native-libs/libforce_dlopen.so.zip) |
| `libfortify.so` | 5,168 | 3 | **Tespit edilmiş Meta framework/altyapısı** (özel WhatsApp protokol mantığı değil). Düşük deep-RE önceliği | 100% (13/13) | Export'suz destek kütüphanesi; libwhatsapp/librust/libmlock için NEEDED; rolü yalnızca isimden `inferred` | identical | [.zip](/downloads/native-libs/libfortify.so.zip) |
| `libggml_core_ops_enhanced.so` | 13,224 | 2 | **Upstream açık kaynak** — GGML (OSS). RE gerekmiyor | 100% (9/9) | GGML tensör işlemleri (cihaz üzerinde ML çekirdekleri) | identical | [.zip](/downloads/native-libs/libggml_core_ops_enhanced.so.zip) |
| `libggml_core_ops_universal.so` | 13,256 | 2 | **Upstream açık kaynak** — GGML (OSS). RE gerekmiyor | 100% (9/9) | GGML tensör işlemleri (cihaz üzerinde ML çekirdekleri) | identical | [.zip](/downloads/native-libs/libggml_core_ops_universal.so.zip) |
| `libgifimage.so` | 38,144 | 1 | **Upstream açık kaynak** — giflib. RE gerekmiyor | 100% (114/114) | giflib JNI (GIF decode) | rebuild only (+688 B) | [.zip](/downloads/native-libs/libgifimage.so.zip) |
| `libglog.so` | 42,912 | 27 | **Upstream açık kaynak** — Google glog. RE gerekmiyor | 100% (110/110) | Google glog günlükleme | rebuild only (+896 B) | [.zip](/downloads/native-libs/libglog.so.zip) |
| `libgraphicsengine-arengineservices-whatsappservicehost-native.so` | 1,562,096 | 1 | **Tespit edilmiş Meta framework/altyapısı** (özel WhatsApp protokol mantığı değil). Düşük deep-RE önceliği | 16% (649/3,935) | Meta AR motoru servis host'u (ifade fitting'i, model/config; yalnızca JNI_OnLoad) | minor change (-52,704 B) | [.zip](/downloads/native-libs/libgraphicsengine-arengineservices-whatsappservicehost-native.so.zip) |
| `libgraphstorecerealutil.so` | 12,896 | 5 | **Tespit edilmiş Meta framework/altyapısı** (özel WhatsApp protokol mantığı değil). Düşük deep-RE önceliği | 100% (25/25) | Meta graph-store serileştirme yardımcısı (isimden `inferred`) | identical | [.zip](/downloads/native-libs/libgraphstorecerealutil.so.zip) |
| `libgraphutil.so` | 12,760 | 7 | **Tespit edilmiş Meta framework/altyapısı** (özel WhatsApp protokol mantığı değil). Düşük deep-RE önceliği | 100% (32/32) | Meta graph util (EmptyToken/ServiceToken/UpdatingToken/WrappingToken/CompoundToken sınıfları) | rebuild only (+944 B) | [.zip](/downloads/native-libs/libgraphutil.so.zip) |
| `libhiddenapis2.so` | 22,168 | 1 | **Tespit edilmiş Meta framework/altyapısı** (özel WhatsApp protokol mantığı değil). Düşük deep-RE önceliği | 100% (45/45) | Hidden-API ile ilgili yardımcı (isimden `inferred`; yalnızca JNI_OnLoad) | rebuild only (+704 B) | [.zip](/downloads/native-libs/libhiddenapis2.so.zip) |
| `liblacrimajni.so` | 163,144 | 1 | **Tespit edilmiş Meta framework/altyapısı** (özel WhatsApp protokol mantığı değil). Düşük deep-RE önceliği | 100% (488/488) | Lacrima — Meta istemci taraflı hata/telemetri | rebuild only (+1,552 B) | [.zip](/downloads/native-libs/liblacrimajni.so.zip) |
| `libmlock.so` | 42,048 | 1 | **Tespit edilmiş Meta framework/altyapısı** — başlangıç performansı (dextricks) sayfa kilitleme. Kripto yok | yok (2.26.49.6 geri yüklemesi yok; 2.27.2.2'de yeni) | dex/odex/oat eşlemelerinin dextricks sayfa kilitlemesi (başlangıç performansı) için mlock/readahead yardımcısı | new | [.zip](/downloads/native-libs/libmlock.so.zip) |
| `libmobileconfig-jni.so` | 869,112 | 1 | **Tespit edilmiş Meta framework/altyapısı** (özel WhatsApp protokol mantığı değil). Düşük deep-RE önceliği | 100% (2,959/2,959) | Meta MobileConfig istemcisi (AB props / sunucu güdümlü yapılandırma) | minor change (+10,648 B) | [.zip](/downloads/native-libs/libmobileconfig-jni.so.zip) |
| `libnative-filters.so` | 20,440 | 1 | **WhatsApp/Meta'ya özel** (basit). Tersine mühendisliği yapılmış (bkz. info.md) | 100% (34/34) | Android Bitmap üzerinde yinelemeli box-blur (JNI) | rebuild only (+368 B) | [.zip](/downloads/native-libs/libnative-filters.so.zip) |
| `libnative_utils.so` | 13,208 | 9 | **WhatsApp/Meta'ya özel** — düşük seviyeli dosya/socket yardımcı programları. Tersine mühendisliği yapılmış (bkz. info.md) | 100% (27/27) | Küçük WhatsApp dosya/socket yardımcı JNI'si | rebuild only (+0 B) | [.zip](/downloads/native-libs/libnative_utils.so.zip) |
| `libohai.so` | 303,496 | 22 | **Tamamen tersine mühendisliği yapılmış** (kripto/güvenlik kütüphanesi). Daha fazla RE gerekmiyor | 100% (762/762) | OHAI: HPKE (RFC 9180) üzerinde Oblivious HTTP (RFC 9458), SEV-SNP attestation doğrulamalı (Private Processing) | minor change (+4,512 B) | [.zip](/downloads/native-libs/libohai.so.zip) |
| `libopus_mlow.so` | 816,536 | 48 | **Upstream açık kaynak** — Opus codec. RE gerekmiyor | 100% (460/460) | Düşük bit hızlı "mlow" modlu Opus (arama sesi) | minor change (+528 B) | [.zip](/downloads/native-libs/libopus_mlow.so.zip) |
| `libpando-client-runtimedefaults-jni.so` | 32,968 | 1 | **Tespit edilmiş Meta framework/altyapısı** (özel WhatsApp protokol mantığı değil). Düşük deep-RE önceliği | 100% (81/81) | Pando GraphQL istemci çalışma zamanı varsayılanları JNI | minor change (+864 B) | [.zip](/downloads/native-libs/libpando-client-runtimedefaults-jni.so.zip) |
| `libprofilo.so` | 94,976 | 12 | **Upstream açık kaynak** — Profilo (Meta OSS). RE gerekmiyor | 100% (265/265) | Meta Profilo cihaz üzerinde performans izleme/profilleme | minor change (+1,440 B) | [.zip](/downloads/native-libs/libprofilo.so.zip) |
| `libprofilo_atrace.so` | 66,784 | 2 | **Upstream açık kaynak** — Profilo (OSS). RE gerekmiyor | 100% (160/160) | Meta Profilo cihaz üzerinde performans izleme/profilleme | rebuild only (+2,096 B) | [.zip](/downloads/native-libs/libprofilo_atrace.so.zip) |
| `libprofilo_counters.so` | 47,136 | 15 | **Upstream açık kaynak** — Profilo (OSS). RE gerekmiyor | 100% (91/91) | Meta Profilo cihaz üzerinde performans izleme/profilleme | rebuild only (+728 B) | [.zip](/downloads/native-libs/libprofilo_counters.so.zip) |
| `libprofilo_logger.so` | 14,144 | 13 | **Upstream açık kaynak** — Profilo (OSS). RE gerekmiyor | 100% (35/35) | Meta Profilo cihaz üzerinde performans izleme/profilleme | rebuild only (+440 B) | [.zip](/downloads/native-libs/libprofilo_logger.so.zip) |
| `libprofilo_mmapbuf.so` | 26,664 | 1 | **Upstream açık kaynak** — Profilo (OSS). RE gerekmiyor | 100% (60/60) | Meta Profilo cihaz üzerinde performans izleme/profilleme | rebuild only (+664 B) | [.zip](/downloads/native-libs/libprofilo_mmapbuf.so.zip) |
| `libprofilo_mmapbuf_buffer.so` | 12,664 | 4 | **Upstream açık kaynak** — Profilo (OSS). RE gerekmiyor | 100% (20/20) | Meta Profilo cihaz üzerinde performans izleme/profilleme | identical | [.zip](/downloads/native-libs/libprofilo_mmapbuf_buffer.so.zip) |
| `libprofilo_mmapbuf_buffer_jni.so` | 21,048 | 2 | **Upstream açık kaynak** — Profilo (OSS). RE gerekmiyor | 100% (58/58) | Meta Profilo cihaz üzerinde performans izleme/profilleme | minor change (+552 B) | [.zip](/downloads/native-libs/libprofilo_mmapbuf_buffer_jni.so.zip) |
| `libprofilo_multi_buffer_logger.so` | 12,504 | 4 | **Upstream açık kaynak** — Profilo (OSS). RE gerekmiyor | 100% (29/29) | Meta Profilo cihaz üzerinde performans izleme/profilleme | rebuild only (+496 B) | [.zip](/downloads/native-libs/libprofilo_multi_buffer_logger.so.zip) |
| `libprofilo_stacktrace.so` | 148,560 | 8 | **Upstream açık kaynak** — Profilo (OSS). RE gerekmiyor | 100% (388/388) | Meta Profilo cihaz üzerinde performans izleme/profilleme | minor change (+1,544 B) | [.zip](/downloads/native-libs/libprofilo_stacktrace.so.zip) |
| `libprofilo_systemcounters.so` | 49,992 | 1 | **Upstream açık kaynak** — Profilo (OSS). RE gerekmiyor | 100% (113/113) | Meta Profilo cihaz üzerinde performans izleme/profilleme | rebuild only (+1,096 B) | [.zip](/downloads/native-libs/libprofilo_systemcounters.so.zip) |
| `libprofilo_threadmetadata.so` | 19,168 | 1 | **Upstream açık kaynak** — Profilo (OSS). RE gerekmiyor | 100% (31/31) | Meta Profilo cihaz üzerinde performans izleme/profilleme | rebuild only (+720 B) | [.zip](/downloads/native-libs/libprofilo_threadmetadata.so.zip) |
| `libpsi.so` | 80,512 | 1 | **WhatsApp/Meta'ya özel** — cihaz üzerindeki semantik mesaj indeksi için JNI sarmalayıcı (wrapper). Tersine mühendisliği yapılmış (bkz. info.md) | 100% (280/280) | Cihaz üzerindeki semantik mesaj indeksi için JNI ön yüzü (libxplat_psi) | rebuild only (+344 B) | [.zip](/downloads/native-libs/libpsi.so.zip) |
| `libpyspeech.so` | 570,320 | 67 | **Meta'ya özel** — cihaz üzerinde konuşma ML çalışma zamanı. Tersine mühendisliği yapılmış (bkz. info.md) | 100% (1,630/1,630) | Cihaz üzerinde konuşma modeli çalışma zamanı (Meta xplat/langtech/pyspeech, ExecuTorch) | minor change (+2,920 B) | [.zip](/downloads/native-libs/libpyspeech.so.zip) |
| `libqnn_runtime_paths_jni.so` | 10,680 | 1 | **Tespit edilmiş Meta framework/altyapısı** (özel WhatsApp protokol mantığı değil). Düşük deep-RE önceliği | 100% (16/16) | Qualcomm QNN çalışma zamanı yol shim'i (cihaz üzerinde NN hızlandırma) | identical | [.zip](/downloads/native-libs/libqnn_runtime_paths_jni.so.zip) |
| `libqpl.so` | 288,072 | 48 | **Tespit edilmiş Meta framework/altyapısı** (özel WhatsApp protokol mantığı değil). Düşük deep-RE önceliği | 100% (1,075/1,075) | Meta QuickPerformanceLogger (QPL) performans izleme kütüphanesi | minor change (+1,456 B) | [.zip](/downloads/native-libs/libqpl.so.zip) |
| `librtvip.so` | 6,888 | 1 | **Meta'ya özel** — ART DEX doğrulama yamalayıcısı (DexTricks). Tersine mühendisliği yapılmış (bkz. info.md) | 100% (9/9) | ART DEX doğrulama yamalayıcısı (DexTricks "RunTime Verification InPainter") | identical | [.zip](/downloads/native-libs/librtvip.so.zip) |
| `librust.so` | 6,350,592 | 498 | **WhatsApp/Meta'ya özel** — vendored crate'li Rust cdylib (jni, cxxbridge); kripto davranışı tam doğrulanmadı | 100% (26,813/26,819) | Rust cdylib (jni, cxxbridge): medya ayrıştırıcıları, vesta, Shortcake, vendored kripto crate'leri | substantial change (-135,112 B) | [.zip](/downloads/native-libs/librust.so.zip) |
| `libsigmux.so` | 10,040 | 4 | **WhatsApp/Meta'ya özel** — crash/ANR altyapısı için sinyal işleyici çoklayıcı (multiplexer). Decompile'dan yeniden türetilmiş (49.6) | 100% (22/22) | Crash/ANR altyapısı için sinyal işleyici çoklayıcı (libessential) | rebuild only (+440 B) | [.zip](/downloads/native-libs/libsigmux.so.zip) |
| `libsimplejni.so` | 45,488 | 100 | **Tespit edilmiş Meta framework/altyapısı** (özel WhatsApp protokol mantığı değil). Düşük deep-RE önceliği | 100% (164/164) | Meta SimpleJNI yardımcı katmanı (facebook::simplejni), Msys sınıfları tarafından kullanılır | rebuild only (+392 B) | [.zip](/downloads/native-libs/libsimplejni.so.zip) |
| `libsmartglasses-bundle.so` | 1,785,344 | 191 | **Meta'ya özel** — akıllı gözlük/giyilebilir arama motoru (Hera). Tersine mühendisliği yapılmış (bkz. info.md) | 19% (1,354/7,080) | Meta "Hera" giyilebilir/akıllı gözlük arama motoru | minor change (+9,248 B) | [.zip](/downloads/native-libs/libsmartglasses-bundle.so.zip) |
| `libsodium.so` | 76,712 | 33 | **Tamamen tersine mühendisliği yapılmış** (kripto/güvenlik kütüphanesi). Daha fazla RE gerekmiyor | 100% (126/126) | libsodium — libvoprf-* tarafından kullanılan kripto backend'i | minor change (+80 B) | [.zip](/downloads/native-libs/libsodium.so.zip) |
| `libsqlitejni.so` | 46,488 | 1 | **Upstream açık kaynak** — SQLite JNI. RE gerekmiyor | 100% (135/135) | SQLite JNI | identical | [.zip](/downloads/native-libs/libsqlitejni.so.zip) |
| `libsqlitevec.so` | 86,320 | 1 | **Upstream açık kaynak** — sqlite-vec (OSS). RE gerekmiyor | 100% (177/177) | sqlite-vec vektör arama uzantısı | identical | [.zip](/downloads/native-libs/libsqlitevec.so.zip) |
| `libstatic-webp.so` | 29,072 | 1 | **Upstream açık kaynak** — libwebp. RE gerekmiyor | 100% (83/83) | libwebp (statik WebP decode, JNI) | rebuild only (+608 B) | [.zip](/downloads/native-libs/libstatic-webp.so.zip) |
| `libtigon-ue-reporter.so` | 16,776 | 1 | **Tespit edilmiş Meta framework'ü** — Tigon ağ yığını telemetrisi. Hafif; info.md'de belgelenmiş | 100% (40/40) | Tigon ağ yığını "beklenmeyen olayları" ileten JNI raporlayıcı | rebuild only (+184 B) | [.zip](/downloads/native-libs/libtigon-ue-reporter.so.zip) |
| `libtranscription_executorch.so` | 26,040 | 1 | **WhatsApp/Meta'ya özel** — cihaz üzerinde ses transkripsiyonu için JNI köprüsü. Derinlemesine decompile edilmedi | yok (2.26.49.6 geri yüklemesi yok; 2.27.2.2'de yeni) | Cihaz üzerinde ses transkripsiyonu ("SraVaani") ile libexecutorch arasındaki JNI köprüsü | new | [.zip](/downloads/native-libs/libtranscription_executorch.so.zip) |
| `libtransparency.so` | 50,424 | 1 | **Tamamen tersine mühendisliği yapılmış** (kripto/güvenlik kütüphanesi). Daha fazla RE gerekmiyor | 100% (176/176) | Code/binary-transparency imza doğrulayıcısı (libsodium kullanır) | rebuild only (+704 B) | [.zip](/downloads/native-libs/libtransparency.so.zip) |
| `libunityjni.so` | 233,272 | 9 | **WhatsApp/Meta'ya özel** — cihaz üzerinde "Unity" çok modlu (multimodal) AI (çeviri + ses transkripsiyonu). Tersine mühendisliği yapılmış (bkz. info.md) | 100% (619/619) | "Unity" cihaz üzerinde çok modlu AI JNI (çeviri + ses transkripsiyonu) | rebuild only (+1,424 B) | [.zip](/downloads/native-libs/libunityjni.so.zip) |
| `libvesta_client_jni.so` | 18,320 | 1 | **WhatsApp/Meta'ya özel** — `librust.so` `vesta_client_*` içine ince JNI shim'i. Decompile'dan yeniden türetilmiş (49.6) | 100% (41/41) | librust `vesta_client_*` içine yönlendiren VestaClient JNI shim'i (HSM destekli register/login; `inferred`) | rebuild only (+0 B) | [.zip](/downloads/native-libs/libvesta_client_jni.so.zip) |
| `libvlc.so` | 5,240 | 2 | **Upstream açık kaynak** — VLC (OSS). RE gerekmiyor | 100% (9/9) | Küçük VLC türevi medya yardımcısı | identical | [.zip](/downloads/native-libs/libvlc.so.zip) |
| `libvoprf-ed25519.so` | 17,280 | 1 | **Tamamen tersine mühendisliği yapılmış** (kripto/güvenlik kütüphanesi). Daha fazla RE gerekmiyor | 100% (29/29) | Ed25519 üzerinde Meta ACS VOPRF (libsodium destekli) | rebuild only (+0 B) | [.zip](/downloads/native-libs/libvoprf-ed25519.so.zip) |
| `libvoprf-ristretto.so` | 16,632 | 1 | **Tamamen tersine mühendisliği yapılmış** (kripto/güvenlik kütüphanesi). Daha fazla RE gerekmiyor | 100% (26/26) | Ristretto255 üzerinde Meta ACS VOPRF (libsodium destekli) | rebuild only (+0 B) | [.zip](/downloads/native-libs/libvoprf-ristretto.so.zip) |
| `libwa_log.so` | 13,984 | 36 | **Tespit edilmiş Meta framework/altyapısı** (özel WhatsApp protokol mantığı değil). Düşük deep-RE önceliği | 100% (70/70) | WhatsApp native günlükleme sink'i (`wa_log*` API'si) | minor change (-1,648 B) | [.zip](/downloads/native-libs/libwa_log.so.zip) |
| `libwasafe.so` | 21,608 | 6 | **Tamamen tersine mühendisliği yapılmış** (kripto/güvenlik kütüphanesi). Daha fazla RE gerekmiyor | 100% (15/15) | WASafe — WAFFLE bütünlük token'ı native ön yüzü | substantial change (+8,648 B) | [.zip](/downloads/native-libs/libwasafe.so.zip) |
| `libwasafedeps.so` | 15,384 | 8 | **Tamamen tersine mühendisliği yapılmış** (kripto/güvenlik kütüphanesi). Daha fazla RE gerekmiyor | 100% (27/27) | WASafe kripto bağımlılıkları (`WASafeDepsCrypto*` exports) | identical | [.zip](/downloads/native-libs/libwasafedeps.so.zip) |
| `libwebpencoder-native.so` | 19,088 | 1 | **Upstream açık kaynak** — libwebp. RE gerekmiyor | 100% (39/39) | libwebp kodlayıcı JNI (WebPEncoder) | rebuild only (+0 B) | [.zip](/downloads/native-libs/libwebpencoder-native.so.zip) |
| `libwhatsapp.so` | 8,601,656 | 292 | **WhatsApp'a özel** ana kütüphane. Kripto/protokol kısımlarının Deep-RE yazısı artı hedefli decompile yeniden türetmesi (49.6); fonksiyon fonksiyon okunmadı | 100% (19,916/19,916) | Ana WhatsApp native kütüphanesi: JNI yüzeyi, VoIP yığını, libsignal/ML-KEM native'leri, OPAQUE (WES) | minor change (-88,976 B) | [.zip](/downloads/native-libs/libwhatsapp.so.zip) |
| `libwhatsappmerged.so` | 7,645,488 | 730 | **Tespit edilmiş Meta framework/altyapısı** (özel WhatsApp protokol mantığı değil). Düşük deep-RE önceliği | 61% (16,397/26,854) | Birleştirilmiş Meta/xplat native kodu (mbedtls, liboqs, key-transparency doğrulayıcı, Noise, pando/mobileconfig glue) | substantial change (+258,280 B) | [.zip](/downloads/native-libs/libwhatsappmerged.so.zip) |
| `libwzav1.so` | 1,118,216 | 10 | **Meta'ya özel** — RTC AV1 video kodlayıcı. Tersine mühendisliği yapılmış (bkz. info.md) | 100% (642/642) | Meta RTC AV1 video kodlayıcı (`wz_encoder_*`) | identical | [.zip](/downloads/native-libs/libwzav1.so.zip) |
| `libxplat_psi.so` | 189,320 | 28 | **WhatsApp/Meta'ya özel** — GenAI/Meta-AI için cihaz üzerinde semantik mesaj indeksi. Tersine mühendisliği yapılmış (bkz. info.md) | 100% (346/346) | GenAI / Meta AI için cihaz üzerinde semantik mesaj indeksi (libpsi'nin C++ çekirdeği) | minor change (+1,272 B) | [.zip](/downloads/native-libs/libxplat_psi.so.zip) |
| `libyoga.so` | 67,160 | 1 | **Upstream açık kaynak** — Yoga (Meta OSS). RE gerekmiyor | 100% (181/181) | Yoga/flexbox yerleşim (layout) motoru (JNI binding) | minor change (+6,272 B) | [.zip](/downloads/native-libs/libyoga.so.zip) |
2.27.2.2'de kaldırılanlar (yukarıdaki tabloda yok): bkz. bölüm 3.5.

---

## 3. 2.27.2.2'deki değişiklikler (2.26.49.6'ya göre)

### 3.1 Karar özeti

| Verdict | Libs | Meaning |
|---|---:|---|
| identical | 20 | 2.26.49.6 ile aynı sha256; 2.26.49.6'daki her ifade değişmeden geçerlidir (`found`) |
| rebuild only | 33 | aynı exports, imports, NEEDED ve strings; farklı byte'lar (build-id, BTI/PAC property note, PLT/layout, outlining); statik olarak görülen işlevsel değişiklik yok (`inferred`) |
| minor change | 26 | küçük ek/düzenlenmiş mantık, bir export farkı veya paketlenmiş kütüphane yükseltmesi; aynı rol |
| substantial change | 4 | güvenlik veya protokol açısından ilgili mantık değişti ya da kütüphanenin içeriği taşındı |
| new | 6 | 2.26.49.6'da yok |

Değişen birçok kütüphane bir AArch64 BTI/PAC `.note.gnu.property` ve `bti c` PLT stub'ları kazandı (toolchain/hardening yapılandırma değişikliği, kütüphane başına delta'larda `found`); tek başına bu, rebuild only olarak sayılır.

### 3.2 Esaslı değişiklikler

| Library | What changed |
|---|---|
| `libar-bundle5.so` | kod tabanı yaklaşık %24 küçüldü; kamera/IGLU filtre ve Core Image shader kodu bu paketten çıktı; libandroid/libfb/libEGL artık NEEDED değil; exports 293 -> 1,218 |
| `librust.so` | hatch attestation doğrulayıcısı gitti; Shortcake, AAD bağlamalı initiator/PQ-v3 JNI API'si ve yeni bir kütüphane adı kazandı; 3 JNI crate eklendi, 11 düz export kaldırıldı (538 -> 498 exports) |
| `libwasafe.so` | `WASafeSignalsPrepare` stub'ı gerçek bir VM/emülatör yoklamasına dönüştü (sistem özellikleri + dosya yoklamaları; yoklanan token düz metinleri `unknown`); iki yeni string çözücü; +8,648 B |
| `libwhatsappmerged.so` | Noise PQ hibrit profili, hatch noise-auth etiketleri (v1 -> v2), SEV doğrulayıcı ve chip-allowlist/JNI arayüzü değişti; +8 `_Z` export; fonksiyon değişiminin çoğu yeniden bağlama (relinking) gürültüsüdür |

### 3.3 Küçük değişiklikler

| Library | What changed |
|---|---|
| `libSvtAv1Enc.so` | 2,478 dahili kodlayıcı fonksiyonundan yaklaşık 185'i farklı (~%7); API, exports ve `v4.3.1` değişmedi |
| `libar-bundle2.so` | birkaç kod ince ayarı; gömülü Hermes polyfill blob'u artık `WeakSet` içeriyor; BTI/PAC property note eklendi |
| `libar-bundle3.so` | libyuv, Yoga (CSS grid) ve {fmt} (v9 -> v12) yükseltildi; +86 exports, +104 KB |
| `libar-bundle4.so` | {fmt} 9 -> 12.2.1, Brotli decoder soyutlaması, manifest güdümlü domain whitelist, yeni NEEDED `libar-bundle7.so` |
| `libctsmarttrim-frame-based-native.so` | {fmt} v9 -> v12 ABI yükseltmesi; ExecuTorch shim durum sarmalayıcı tipi değişti |
| `libdav1d.so` | dav1d 1.5.1 çekirdeği; bir ekstra export `dav1d_meta_set_image_fast_paths`; +3.2 KB text |
| `libessential.so` | yalnızca Apollo değişiklikleri (framework-dir yol kümesi, `NO_PATH` nedeni, kayıt sürümü 3 -> 4, `scanM` içinde `(deleted)` işleme) |
| `libexecutorch.so` | upstream tarzı yükseltmeler: Vulkan Adreno/SDPA-mask çekirdekleri, header uzunluk kontrolleri, bir QNN seçeneği, `ftruncate` -> `posix_fallocate`; tam upstream commit'i bilinmiyor |
| `libfbjni.so` | ek `make_jstring(const char*, size_t)` aşırı yüklemesi; dahililer yeniden bağlandı |
| `libffsingletonmerged.so` | yeni ClockSync damga şeması (Java HMAC-SHA256 damgası kaldırıldı), JNI imza değişiklikleri, bir yeni NEEDED kütüphane |
| `libgraphicsengine-arengineservices-whatsappservicehost-native.so` | {fmt} v9 -> v12, dahili namespace yeniden adlandırması, relink |
| `libmobileconfig-jni.so` | ek metadata'lı exposure günlükleme ve yeni bir `MetaConfigSwitchNative` decode girişi; export yüzeyi ve NEEDED değişmedi |
| `libohai.so` | attestation/üyelik doğrulama yolunda +4.5 KB (kanıt katmanlama, clock-skew, policy TCB aralık kontrolü); OHTTP/HPKE çekirdeği ve 22 JNI export değişmedi |
| `libopus_mlow.so` | encode/decode CTL yollarında +512 B `.text`; amaç bilinmiyor |
| `libpando-client-runtimedefaults-jni.so` | parametre-haritası yazmaları artık libwhatsappmerged'in `Parameters::mutableMap()` fonksiyonundan geçiyor |
| `libprofilo.so` | yalnızca derleme yapılandırması (BTI/PAC, yeni PLT yerleşimi) artı outlined bir tamsayı biçimlendirici; davranışsal değişiklik bulunmadı |
| `libprofilo_mmapbuf_buffer_jni.so` | eklenmiş bir header-setter benzeri JNI native'i ve bir atomic yardımcı |
| `libprofilo_stacktrace.so` | BTI/PAC etkinleştirildi; async-unwinder thread başlangıcına thread-adı trace girişi eklendi |
| `libpyspeech.so` | pffft yollu `am_fft_context(int, bool)`, küçük DSP yardımcıları (resampler/RMS/dot product), c10/pthreadpool yenilemesi; ~+600 B |
| `libqpl.so` | yeni export `QPL::isMarkerOn(int,int)`; {fmt} v12 `vformat` bağlandı |
| `libsmartglasses-bundle.so` | ek mantık: güvenli socket-server allowlist, airshield auth-services JNI yüzeyi, kamera-iptal ve codec-avatar hata işleme; ~+3.3 KB |
| `libsodium.so` | 33 exports (+`crypto_sign_ed25519_verify_detached`); HMAC-SHA-256 init'inde bir hardening guard'ı; sabitler byte-identical |
| `libwa_log.so` | on `wa_logj_*` export kaldırıldı; JNI log yolu tek bir yardımcıya refactor edildi |
| `libwhatsapp.so` | +2 Muse çağrı-imzalama export'u, 5 `WebpUtils` native'i görünüşe göre librust'a taşındı (`inferred`), 9 yinelenen `com_facebook` Opus export'u düşürüldü; VoIP/AV1 düzenlemeleri; kod ~0x23000 kadar yer değiştirdi |
| `libxplat_psi.so` | WordPiece kelime dağarcığı yolunda aksan-temizleyen metin normalleştirici; 602 fonksiyonun 582'si özdeş |
| `libyoga.so` | CSS-grid ve justify-items/justify-self JNI binding'leri eklendi |

### 3.4 2.27.2.2'de yeni olanlar

| Library | Size | Exports | Role (`inferred` unless noted) |
|---|---:|---:|---|
| `libar-bundle6.so` | 1,420,120 | 1 | altı eski kamera/medya-efekt JNI kütüphanesinin (IGL context/frame buffer, IGLU filtre, OneCamera pipeline, WhatsApp filtre fabrikası) SoLoader ile birleştirilmiş kütüphane paketi; yalnızca `JNI_OnLoad`, geri kalanı `RegisterNatives` ile |
| `libar-bundle7.so` | 1,707,272 | 6 | Meta Spark AR ("arfx") motor parçası; 6 C++-mangled export, `JNI_OnLoad` yok; imports libar-bundle2/3/5'ten çözülür; libar-bundle4 tarafından NEEDED. Kripto yok |
| `libavif_utils_wa.so` | 166,040 | 1 | `AvifDecoder`/`AvifEncoder` için JNI (libavif gömülü, decode libdav1d üzerinden, encode dlopen ile libSvtAv1Enc üzerinden); çağıranlar arasında decode öncesi bir AVIF güvenlik kontrolü var (`inferred`). Kripto yok, ağ yok |
| `libdgw-tigon-service.so` | 45,880 | 3 | `com.facebook.tigon.dgw.DGWTigonService`'in native yarısı: ~40 Java config alanını bir `MinimalTigonHttpClientConfig` içine okur, MNS olay döngüsünü ve HTTP/QUIC servisini kurar (QUIC DSCP/QoS ayarları dahil); consumer ve Business gönderir |
| `libmlock.so` | 42,048 | 1 | başlangıç yığınındaki "mlock optimization"ın native yardımcısı: `RLIMIT_MEMLOCK` altında sıcak dex/odex/oat aralıklarının `mlock`/`mlock2`'si, readahead; fbjni ile bağlı 15 native; consumer ve Business gönderir |
| `libtranscription_executorch.so` | 26,040 | 1 | `SraVaaniNatives` (sesli mesaj transkripsiyonu) için JNI köprüsü (Rust `jni` + C++): çalışma zamanında yüklenen bir shim ile ExecuTorch `.pte` yükleme/çalıştırma; encode / decoder-step / joint-step isimleri bir transducer modeline işaret eder (`inferred`) |

### 3.5 Kaldırılanlar

| Library | Last size | Status |
|---|---:|---|
| `libwa_sandboxed_gifimage.so` | 82,056 (2.26.49.6) | 2.27.2.2'de gönderilmiyor; neden bilinmiyor, halef tespit edilmedi (`libgifimage.so` hâlâ gönderiliyor, onun devralıp devralmadığı `unknown`). İndirme zip'i ve araştırması 2.26.49.6 durumunda kalır. |
| `libfb_sqlite_3530200.so` | 974,768 (2.26.36.1) | 2.26.49.6'dan beri gönderilmiyor; halef `libfb_sqlite_3540100.so` (SQLite 3.53.2 -> 3.54.1, aynı 65 export kümesi). Zip kalır. |
| `libminscompiler-jni.so` | 78,592 (2.26.36.1) | 2.26.49.6'dan beri gönderilmiyor; Java `MinsCompilerImpl$Helper` gitti, halef bulunamadı (found-negative). Zip kalır. |

### 3.6 2.26.49.6 ile byte-identical olanlar

`libandroidx.graphics.path.so`, `libarcore_sdk_c.so`, `libcurve25519.so`, `libfb_libyuv_jni.so`, `libfb_sqlite_3540100.so`, `libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so`, `libfbsocketthreadlocalscope.so`, `libflexlayout.so`, `libfortify.so`, `libggml_core_ops_enhanced.so`, `libggml_core_ops_universal.so`, `libgraphstorecerealutil.so`, `libprofilo_mmapbuf_buffer.so`, `libqnn_runtime_paths_jni.so`, `librtvip.so`, `libsqlitejni.so`, `libsqlitevec.so`, `libvlc.so`, `libwasafedeps.so`, `libwzav1.so`.

---

## 4. Kapsam ve geri yükleme durumu

Kapsam rakamları, **2.26.49.6** ikili dosyaları için research archive'in `native-libs/RESTORATION-STATUS.md` dosyasıdır (2026-12-14'te üretilmiş). **2.27.2.2 için yeniden türetilmediler**: geri yüklenen kaynak (`<lib>/src/`) ve fonksiyon-indeksi-kaynak eşlemesi hâlâ 2.26.49.6 durumundadır. 2.27.2.2 Ghidra fonksiyon indeksleri (`research/2.27.2.2/functions.tsv.gz`) değişen/yeni 69 kütüphane için mevcuttur (20 byte-identical kütüphane 2.26.49.6 indeksini yeniden kullanır), ancak hiçbir kaynak taşınmadı. Sonuçlar:

- 20 byte-identical kütüphane için geri yüklenen kaynak olduğu gibi geçerlidir (`found`, aynı sha256).
- Yeniden derlenen/değişen kütüphaneler için kaynak 2.26.49.6 derlemesini tanımlar; adresler ve bazı fonksiyon sınırları farklıdır (2.27.2.2 gövdeleri yalnızca delta'nın söylediği yerde değişmemiştir). 2.26.49.6 adreslerini 2.27.2.2'ye eşlemeyin.
- 6 yeni kütüphanenin geri yüklenmiş kaynağı ve kapsam rakamı yoktur; `info.md` dosyaları ELF yüzeyi artı Deep-RE tarzı bir yazıdır.

| Measure (2.26.49.6 build, 84 libs with a function dump) | Functions |
|---|---:|
| Ghidra dökümlerindeki fonksiyonlar | 180,691 |
| Agent'larca geri yüklenen/indekslenen (yeniden yazılmış C veya upstream eşlemesi) | 93,759 (51.9%) |
| Otomatik indekslenmiş trivial (boş stub'lar, ince wrapper'lar; deterministik) | 32,764 (18.1%) |
| Açık (kaynak indeks satırı yok) | 54,168 (30.0%) |
| **Coverage** (geri yüklenmiş + trivial) | **70.0%** |

Toplamlar `libwa_sandboxed_gifimage.so`'yu (148 fonksiyon, 2.27.2.2'de kaldırıldı) içerir. Açık iş, Meta AR/grafik paketlerinde yoğunlaşmıştır (`libar-bundle3`/`4`/`5`, `libsmartglasses-bundle`, `libgraphicsengine-...`, `libwhatsappmerged`). Paydalar ham Ghidra dökümündeki fonksiyonlardır; kütüphane başına TSV indeksleri daha fazla satır listeler (PLT thunk'ları, GOT slotları). Bir satır, bir `src/*.index.md` adresini listelediğinde kapsanmış sayılır; bu, yeniden inşanın doğrulandığı anlamına gelmez: isimler, amaçlar ve struct yerleşimleri `inferred`'dır, DÜŞÜK güvenli satırlar (<= 64 B tüm outlined parçalar dahil) tutulur ve çıktı okunabilir bir yeniden inşadır, orijinal kaynak değil ve yeniden derlenebilir değildir. Açık kaynak motorlar (dav1d, SQLite, ExecuTorch, ...) upstream fonksiyonlarına eşlenir, okunabilir kaynak upstream kaynağıdır. Hiçbir şey çalışma zamanında `tested` değildir.

---

## 5. Yükleme sırası ve dikkat çekici gruplamalar

`assets/native_deps.txt`, WhatsApp'ın kendi bağımlılık sıralı native kütüphane yükleme manifestosudur (düz ASCII, `found`); özel native yükleyicisi her kütüphaneyi listelenen ön koşullarından sonra `dlopen` eder. Özelliğe göre dikkat çekici gruplamalar (`found` isimler, `inferred` amaç):

- **Cihaz üzerinde ML / GenAI çıkarımı (inference):** `executorch`, `ggml_core_ops_enhanced`/`ggml_core_ops_universal`, `qnn_runtime_paths_jni` (Qualcomm NN), `pyspeech`, `transcription_executorch` (yeni), `ctsmarttrim-frame-based-native`, `xplat_psi`/`psi`, `unityjni`.
- **Kripto:** `curve25519`, `sodium`, `voprf-ed25519`, `voprf-ristretto` (OPAQUE/VOPRF), `transparency` (key/code transparency), `rust` içindeki vendored Rust kripto crate'leri, `whatsappmerged` (mbedtls/liboqs).
- **Bütünlük / gizlilik:** `wasafe` + `wasafedeps` (WA Safe; `wasafe` bu derlemedeki esaslı değişikliktir), `ohai` (Private Processing), `pando-client-runtimedefaults-jni`, `tigon-ue-reporter`, `hiddenapis2`.
- **Ağ (Tigon):** `ffsingletonmerged`, `dgw-tigon-service` (yeni), `tigon-ue-reporter`, `whatsappmerged`.
- **AR / kamera / donanım:** `arcore_sdk_c`, `ar-bundle2`..`ar-bundle7` (`ar-bundle6`, `ar-bundle7` yeni), `graphicsengine-arengineservices-whatsappservicehost-native` (Ray-Ban Meta gözlükleri), `smartglasses-bundle`.
- **Medya:** `dav1d` (AV1 decode), `Dav1dExo`, `SvtAv1Enc`, `wzav1` (AV1 encode), `avif_utils_wa` (yeni), `static-webp`/`webpencoder-native`/`gifimage`, `opus_mlow`, `fb_libyuv_jni`, `vlc`.
- **Başlangıç / crash altyapısı:** `mlock` (yeni), `rtvip`, `essential` + `sigmux` (crash/ANR), `qpl`, `profilo*` (performans izleme), `force_dlopen`, `fortify`.
- **Altyapı:** `superpack` (`libs.so` paketleyicisinin kendisi), `fbjni`, `mobileconfig-jni`, `fb_sqlite_3540100`/`sqlitejni`/`sqlitevec`, `whatsappmerged`, `rust`.

---

## Bakım

Bu sayfa ve `.zip` indirmeleri, research archive'in `native-libs/` kataloğundan `Tools/docs-export/gen_native_libs_page.py` (research archivesu) ile üretilmiştir. Elle düzenlemek yerine bir research archive decompilation batch'inden veya sürüm yenilemesinden sonra yeniden üretin. Kaldırılan kütüphanelerin zip'leri olduğu gibi bırakılır.
