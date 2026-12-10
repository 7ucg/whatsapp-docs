<!-- src-sha1: ae34c169efbb118439caa717ddad061bb04ba698 -->
# WhatsApp RE Metodolojisi ve Araçları — Full RE Report
**Sürüm:** 2.26.49.6 | **Tarih:** 2026-12-10
**Kapsam:** Bu depodaki her raporun arkasındaki statik analiz hattı ve araçları — APK unpack, native kütüphane (Superpack) çıkarma, obfuscate edilmiş isim kurtarma, protobuf şema yeniden oluşturma, toplu native decompilation ve binary config/crypto decoding

---

## 1. Genel Bakış

Bu depodaki her rapor, her yeni APK sürümünde yeniden çalıştırılan aynı temel hat (pipeline) ile üretilir. Bu sayfa, yeni bir APK'nın içlerinden geçtiği sırayla, o hattı ve arkasındaki araçları belgeler. Tamamı **statiktir**: buradaki hiçbir şey canlı bir WhatsApp sunucusuna bağlanmaz, mesaj göndermez veya trafiği ele geçirmez — bu, diğer tüm raporların "tüm analiz statiktir" notuyla tutarlıdır. Canlı bir cihaz/hesap gerektiren araçlar (Frida enstrümantasyonu, cihaz üzerinde yakalama) bu sayfada kasıtlı olarak **kapsanmamıştır**; bunlar, bu raporlardaki birkaç özel bulgu için kullanılan ayrı, daha dar bir kategoridir ve bu yazının kapsamı dışındadır.

| # | Aşama | Araç | Üretir |
|---|---|---|---|
| 1 | APK unpack | `apktool` | smali, kaynaklar, manifest, native kütüphaneler (sıkıştırılmış) |
| 2 | Native kütüphane çıkarma | Superpack emülasyonu (§3) | gerçek, byte-exact `.so` dosyaları |
| 3 | Obfuscate edilmiş isim kurtarma | `smali-deobfuscator` (§4) | sınıf/metot isim haritası |
| 4 | Deobfuscate edilmiş APK yeniden oluşturma | `wa-deobfuscate-apk` (§5) | jadx/Ghidra'da okunabilir açılan bir APK |
| 5 | Protobuf şema yeniden oluşturma | `proto-extractor` (§6) | tüm wire formatı için tek bir `.proto` |
| 6 | Toplu native decompilation | `native-decompile` (§7) | fonksiyon başına C + native kütüphaneler için geri yüklenmiş kaynak kod |
| 7 | Binary config decode etme | `params-map-decoder` (§8) | AB-props/feature-flag tablo yapısı |
| 8 | Crypto/encoding şemaları | `wa-decrypt` (§9) | kurtarılan her wire/cihaz crypto şemasının çalıştırılabilir bir kaydı |

---

## 2. APK unpack

Standart `apktool d <apk>` decompile işlemi — smali, `res/`, `AndroidManifest.xml`, `assets/` ve `lib/<abi>/` (native kütüphaneler, hâlâ Superpack ile sıkıştırılmış, bkz. §3). Bu, aşağıdaki her aracın başlangıç noktasıdır; burada yeni bir şey yok, sadece her şeyden önce çalışması gerekiyor.

---

## 3. Native kütüphanelerin çıkarılması (Superpack)

### 3.1 Sorun

WhatsApp'ın `lib/arm64-v8a/` dizini, gerçek native kütüphaneleri doğrudan değil, `libsuperpack.so` + bir `libs.so` payload'ı taşır. `libsuperpack.so` bir dekompresyon **yükleyicisidir (loader)**: Meta'nın "Superpack" şeması, gerçek native kütüphaneleri `libs.so`'nun `.data` bölümüne gömülü özel bir container (`SUPERPACK_OB`, magic `0x05ABAF0150C00100`) içine sıkıştırır ve bu, çalışma zamanında uygulamanın özel depolama alanına açılır (decompress edilir). Düz bir `apktool` unpack işlemi açılmış orijinalleri asla görmez — sadece loader stub'ını ve hâlâ paketlenmiş arşivi görür.

### 3.2 Cihaz tabanlı çıkarma (tarihsel yaklaşım)

Statik bir yöntem var olmadan önce üçüncü taraf araçların kullandığı pragmatik yaklaşım: APK'yı bir emülatöre veya rootlu bir cihaza kurmak, kendi kendini açması için bir kez başlatmak, ardından artık düz olan `.so` dosyalarını uygulamanın özel veri dizininden `adb pull` ile çekmek. Birkaç açık kaynak araç bunu uygular (bu depoda bakımı yapılmaz, sadece referans olarak anılır): `duperpack` (GitHub Actions workflow, ~15 dk/çalıştırma, özellikle WhatsApp/Instagram/Messenger için yapılmış) ve `desuperpacking-meta-superpacked-apks` yaklaşımı (reDroid emülatörü). `SUPERPACK-EXTRACTOR`, `.spo` container formatının tamamen statik bir ayrıştırmasını denemiştir ama son kontrolünde arm64 için eksikti.

### 3.3 Üretici dekompresörünü emüle ederek cihazsız çıkarma (fiilen kullanılan yöntem)

Meta'nın sıkıştırma kodekini reverse-engineer etmek yerine, bu depo Meta'nın kendi `libsuperpack.so`'sunu (arm64) **Unicorn** CPU emülatörü altında çalıştırır ve arşivi kendisinin açmasına izin verir — cihaz yok, Frida yok, Android yok. Sonuç: **84 kütüphanenin 84'ü de byte-exact** (cihazdan çekilen ground truth'a karşı sha256 ile doğrulanmış), iki kez bağımsız olarak yeniden üretildi.

**Girdiler** (asla commit edilmez — APK binary'leri proprietary'dir ve gitignore'dadır):
```bash
unzip split_config.arm64_v8a.apk 'lib/arm64-v8a/*'   # -> libs.so, libsuperpack.so
# the archive = the ELF .data section of libs.so (readelf -S libs.so to find offset/size)
python3 -c "d=open('libs.so','rb').read(); open('archive.bin','wb').write(d[0x3d0:0x3d0+0xe9e01a])"
```

**Kullanım:**
```bash
pip install --user unicorn
ulimit -v 8000000
nice -n 19 python3 -u spemu.py libsuperpack.so archive.bin OUT_DIR
python3 verify_emu.py OUT_DIR /path/to/ground-truth-libs
```
~2.5 dakika tek bir CPU çekirdeğinde, tepe host RSS ~0.3 GB, çıktı: 84 dosya / 66 MB.

**Kısaca nasıl çalışır:** host tarafındaki bir ELF loader, `libsuperpack.so`'nun `LOAD` segmentlerini map eder ve relocation'ları uygular; küçük bir Python libc alt kümesi onun import'larını destekler (malloc ailesi, mem/str fonksiyonları, anonim `mmap`, stack-protector canary için TLS); `pthread_create`/mutex/cond cooperatif olarak uygulanır (gerçek thread yok, deterministik round-robin); `qsort`'un guest comparator'ı, elle derlenmiş küçük bir guest-side stable merge sort olarak çalışır (Unicorn `emu_start`'ı iç içe çalıştıramaz, bu nedenle bir guest callback normal şekilde guest koduna geri çağrı yapamaz). Üretici kodu daha sonra doğrudan çağrılır: bir driver-registration çağrısı (normalde `JNI_OnLoad` tarafından yapılır), ardından tüm akışı 4 emüle edilmiş worker thread üzerinde decode etmek için `open(archive, "spo", …)`, sonra her kütüphaneyi çıkarmak için kayıt başına bir `next()` çağrısı, çıktıkça kendi xxhash'i container'ın index'ine karşı kontrol edilir.

**Sınırlar:** bir build'in `libsuperpack.so`'suna bağlıdır (fonksiyon offset'leri sürüme göre hardcode'dur); sadece `spo`/`so` yolu bağlanmıştır (file-backed yollar değil); bu, üretici binary'sinin emülasyonudur, belgelenmiş bir kodek değil — formatı açıklamadan çıktıyı yeniden üretir.

---

## 4. Obfuscate edilmiş isimlerin kurtarılması

WhatsApp, Redex ile obfuscate edilmiş kod gönderir: sınıflar `LX/C66432yA;` olarak okunur, metotlar `A00`, alanlar `A0O`, `.source` ve Kotlin `@Metadata` kaldırılmış. Hayatta kalan şey uygulamanın kendi loglamasıdır: birçok metot `"<RealClassName>/<realMethod> …"` şeklinde bir tag loglar ve bu string, adlandırdığı metodun içinde durur. `smali-deobfuscator` bu tag'leri çıkarır (mine eder).

```bash
# 1) build the map from an extracted APK's smali dirs
python3 deobfuscate_names.py build <project>/smali <project>/smali_classes* -o name-map.json

# 2) look names up (both directions + substring grep)
python3 lookup.py name-map.json 'LX/0Xb;'          # obfuscated -> readable + methods
python3 lookup.py name-map.json ConnectionThread   # readable -> obfuscated class(es)
python3 lookup.py name-map.json --grep Handshake

# 3) annotate smali in place with readable-name comments (still reassembles)
python3 deobfuscate_names.py annotate <smali-dir> --map name-map.json
```

Sürümden bağımsızdır (build başına yeniden çalıştırılır); son bir çalıştırma (2.26.38.10) 103,064 sınıftan 17,328'ini ve 1,608 metodu eşleştirdi. Sadece kendi adını loglayan sınıflar/metotlar kurtarılabilir — yoğun loglanan altyapı sınıfları neredeyse tamamen adlandırılmış çıkar, saf data/model sınıfları ise hiç. Obfuscate edilmiş id'ler her build'de değişir, bu nedenle verilen bir `LX/…;` eski bir rapordan yeniden kullanılmak yerine her sürüm için yeniden aranmalıdır.

---

## 5. Deobfuscate edilmiş bir APK'nın yeniden oluşturulması

`wa-deobfuscate-apk`, §4'teki isim haritasını kullanır ve güvenle kurtarılmış her sınıfın `Lcom/whatsapp/deob/<ReadableName>__<origLeaf>;` olarak yeniden adlandırıldığı bir APK yeniden oluşturur (orijinal obfuscate edilmiş leaf id isim içinde tutulur, böylece her zaman geriye izlenebilir) ve ona yapılan her referans tutarlı şekilde yeniden yazılır. Metotlar yeniden adlandırılmak yerine açıklama (`# >> method: <name>` yorumları) ile işaretlenir, çünkü yeniden adlandırma her virtual/inherited dispatch noktasının çözülmesini gerektirir ki bu otomatik olarak güvenli şekilde yapılamaz.

```bash
python3 deobfuscate_apk.py --project <apktool-project> --map name-map.json -o out-deob.apk --rebuild
```

Sonuç, `LX/…;` id'leri yerine gerçek sınıf isimleriyle jadx/JEB/Ghidra'da açılır. `--rebuild`, `apktool b` + tek kullanımlık bir dev keystore + `zipalign`/`apksigner` kullanır; native `lib/` katmanı dokunulmadan yeniden paketlenir, bu nedenle byte-identical kalır.

---

## 6. Protobuf şemasının yeniden oluşturulması

WhatsApp'ın wire mesajları protobuf-lite'dir. Her mesaj sınıfı kendi şemasını tek bir çağrıda kodlar: `GeneratedMessageLite.newMessageInfo(DEFAULT_INSTANCE, "<info-string>", objArr)`. Info string, bir protobuf-lite `RawMessageInfo` akışıdır (field numaraları, wire tipleri, oneof/hasbits düzeni); paralel `Object[]` ise field isimlerini ve enum/repeated-message/oneof/map field'ları için sınıf referanslarını taşır. `proto-extractor` her ikisini de decode eder ve tam şemayı tek, protoc-geçerli bir `.proto` (`proto2`) ve makine tarafından okunabilir bir `schema.json` olarak yeniden oluşturur.

```bash
python3 wa_proto_extractor.py <java_src_dir> <out_dir>
python3 wa_proto_extractor.py --test   # self-check: decode + print ClientPayload
```

Tam olarak kurtarılan: field numarası, isim, wire tipi, label (optional/repeated), oneof gruplaması, map key/value tipleri, enum değerleri. Kurtarılamayan: mesaj/enum **tip isimleri** (APK örneğin `C39321ha`'ya kadar obfuscate edilmiştir) — field grafiği buna rağmen tamamen bağlı ve gezinilebilir durumdadır. Bu, bu depodaki tüm raporlardaki her proto field tablosunun kaynağıdır.

---

## 7. Toplu native decompilation

`native-decompile`, `WA_NATIVE_LIBS.md`'deki yeniden oluşturulmuş kaynak kod ve kapsam rakamlarının arkasındaki Ghidra pipeline'ıdır. Girdiler, §3'teki 84 byte-exact kütüphanedir.

```bash
# one lib, into a throwaway Ghidra project (throttle externally, e.g. nice/CPUQuota)
run_one.sh <lib.so> <out_root> [maxmem]   # runs ExportAll.java headless -> <lib>.c + <lib>.functions.tsv

# split the raw decompile into agent-sized restoration jobs
make_plan.py <decompiled_root> <plan.json> [max_kb] [restore_list]
```

`ExportAll.java`, bir kütüphanedeki **her** fonksiyonu decompile eder ve ham C kodunu, bir fonksiyon index'i (adres, isim, boyut, flag'ler, caller sayısı, callee'ler, referans verilen string'ler) ile birlikte yazar. `make_plan.py` ardından küçük kütüphaneleri bütün olarak gruplar ve büyük olanları (2.5 MB'den fazla ham C içeren her kütüphane, export'larına ve depth-3 callee closure'ına indirilir, kütüphane gibi görünen isimler hariç tutulur) bir restorasyon geçişi için boyutlandırılmış işlere böler. Ham decompile çıktısı `found`'dur (doğrudan araç çıktısı); geri yüklenen isimler/yorumlar, bir fonksiyonun güveni HIGH olarak işaretlenmediği sürece (string'ler, tanınan bir algoritma veya bir JNI ismiyle gerekçelendirilmiş) `inferred`'dir — bu aşamadan hiçbir şey runtime-`tested` değildir. Mevcut kütüphane başına kapsam için `WA_NATIVE_LIBS.md` §1'e bakın.

---

## 8. Binary config tablolarının decode edilmesi

WhatsApp, `assets/params_map_v4_u{1,2,4,6}.txt` dosyalarını gönderir — `.txt` uzantısına rağmen bunlar **ne metin ne de şifrelidir**: parametre-id → depolama slotu için little-endian bir binary map, değer genişliğine göre sharded. `params-map-decoder` yapıyı parse eder ve doğrular.

```bash
python3 decode.py                             # decodes the four files of the pinned APK
python3 decode.py path/to/params_map_v4_u2.txt # or an arbitrary file
```

Header'ı (magic kontrolü, sürüm, param sayısı, content hash, metadata short'ları) ve decode edilmiş girişleri (`param_id`, `value_type_bits`, `offset_a`, `offset_b`) yazdırır. Bu, yalnızca tablo *düzenini (layout)* kurtarır — gerçek varsayılan değerler mobileconfig blob'unun başka bir yerinde yaşar ve header'ın metadata short'larının tam anlamı ile offset-pair lookup'ı `unknown`'dur.

---

## 9. Crypto/encoding şema araç seti

`wa-decrypt`, bu deponun kurtardığı her WhatsApp wire/cihaz şifreleme veya encoding şemasının sürüm bilinçli bir kaydıdır, her biri belirli bir kanıt yoluna dayanır, Python çekirdeği (CLI + kütüphane) ve client/Baileys kullanımı için bir JS portu ile birlikte gelir. Bir şema, yalnızca çalıştırılabilir ve test edilmiş olduğunda `implemented` olarak yayınlanır; çözülmemiş parametreleri olan şemalar bir sonuç icat etmek yerine `partial` veya `stub` olarak yayınlanır.

| Şema | Kategori | Durum | Ne yapar |
|---|---|---|---|
| `pwd_wa11` | wire | implemented | `#PWD_WA:11` 2FA şifresi: RSA-PKCS1/OAEP ile sarmalanmış AES-256-GCM |
| `message_secret` | wire | implemented | Edit/reaction/poll message-secret bağlama: HKDF-SHA256 → AES-256-GCM |
| `media_enc` | wire | implemented | Medya `.enc`: mediaKey → HKDF → AES-256-CBC + kısaltılmış (truncated) HMAC |
| `acs_token` | device | implemented | Cihaz üzerindeki `acs_token_WA_*.xml`'i decode eder |
| `crypt15` | device | partial | `.crypt15` yedek (backup): HKDF(rootKey) → zlib(sqlite) üzerinde AES-256-GCM; yedek anahtarını gerektirir |
| `call_keys` | wire | partial | Arama/SRTP HKDF-SHA256 zinciri |
| `waffle_token` | wire | stub | WASafe bütünlük (integrity) token zarfı; KDF/payload hâlâ unknown |
| `opaque` | wire | stub | OPAQUE şifre girişi; KE1/KE2/KE3 düzenleri hâlâ açık |

```bash
PYTHONPATH=. python3 -m wa_decrypt.cli list
PYTHONPATH=. python3 -m wa_decrypt.cli info pwd_wa11
PYTHONPATH=. python3 -m wa_decrypt.cli run media_enc --in image.enc media_key=hex:<32B> media_type=str:image
```

Araç setinde gerçek WhatsApp anahtarları, token'ları veya şifreleri saklanmaz — sadece şema mantığı. Belirli bir mesaj tipine uygulanan aynı yapılar için her raporun kendi Baileys bölümüne bakın.

---

## 10. Daha dar, konuya özel çıkarma script'leri

Yukarıdaki genel pipeline'dan ziyade tek bir rapor veya denetimi (audit) besleyen tek seferlik script'ler:

| Script | Çıkardığı | Beslediği |
|---|---|---|
| `ab-props-android-extraction` | smali tablolarından + Stable-ID registry + MobileConfig çağrı noktalarından Feature-flag/AB-prop varsayılanları | `WA_AB_PROPS.md` |
| `wam-daily-extraction` | `WamDaily` sayısal-id ↔ Falco-ismi field kataloğu | `WA_WAM_ANALYTICS.md` |
| `message-context-info-audit` | `messageContextInfo`/`BotMetadata`/`sessionTransparencyMetadata`/TEEResponse şeması | `WA_META_AI.md` |
| `protocol-message-audit` | `ProtocolMessage` field/davranış doğrulaması | `WA_MESSAGE_SECRETS.md` |
| `message-stanza-extension-extraction` | Message-stanza child-node/attribute handler envanteri | `WA_MESSAGE_STANZA_EXTENSIONS.md` |
| `apk-link-audit` | `wa.me`/`api.whatsapp.com` literalinden çağrı noktasına izleme | Raporlar arasında deep-link kapsam kontrolleri |
| `build-ai-index` | Bu deponun kendi makine index'i (WhatsApp verisi değil) | brain'in kendisi için `AI_INDEX.json`/`INDEX.md` |
| `dav1d-fuzzing` | Gelen medya yolundaki AV1 decoder için coverage-fuzzing test düzeneği (harness) | `WA_MEDIA_UPLOAD.md` §15 |

---

## 11. Bu sayfanın kapsamı dışında

Bu deponun brain'i ayrıca daha küçük bir **runtime** araç seti tutar — Frida tabanlı stanza logger'ları, feature-flag değiştiricileri ve rootlu bir test cihazında canlı bir uygulamaya hook eden bir isim-kurtarma geçişi — bunlar bu raporların başka yerlerinde birkaç özel bulgu için kullanılır (her zaman böyle olduğu satır içinde açıklanır, asla statik olarak sunulmaz). Bunlar kasıtlı olarak burada belgelenmemiştir: bu sayfa, bu deponun kanıtlarının büyük kısmını üreten, her diğer raporda "tüm analiz statiktir" notuyla tutarlı olan çevrimdışı, tekrarlanabilir pipeline'ı kapsar.

---

## Bakım

Bu sayfa, brain'in `Tools/` dizininde belgelenen araçları özetler. Bir aracın kullanımı veya sonuçları önemli şekilde değiştiğinde veya yeni bir pipeline aşaması eklendiğinde güncelleyin.
