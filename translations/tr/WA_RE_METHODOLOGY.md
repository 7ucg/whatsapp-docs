<!-- src-sha1: 7be10564e9c7215ad9434cc0334684f6dea71da2 -->
# WhatsApp RE Metodolojisi ve Araçları — Full RE Report
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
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
| 9 | Sürüm başına orkestrasyon + kayıt | `wa-reconstruct`, `build-ai-index` (§11) | build başına yeniden başlatılabilir (resumable) tek bir çalıştırma, ardından yeniden oluşturulan makine tarafından okunabilir index |

§12, research archive'in `Tools/` dizininin tam kataloğudur (isim, amaç, kullanım tek satırlığı); §11 build başına runbook'tur. Katmanlar (tiers) research archive'in `IMPORTANT.md` dosyasını izler: `found` (doğrudan araç çıktısı), `tested` (ground truth'a karşı çalıştırılmış), `inferred`, `unknown`.

---

## 2. APK unpack

Standart `apktool d <apk>` decompile işlemi — smali, `res/`, `AndroidManifest.xml`, `assets/` ve `lib/<abi>/` (native kütüphaneler, hâlâ Superpack ile sıkıştırılmış, bkz. §3). Bu, aşağıdaki her aracın başlangıç noktasıdır; burada yeni bir şey yok, sadece her şeyden önce çalışması gerekiyor.

**Bellek güvenliği kuralı (research archive kılavuzu, 2.26.45.10 / operasyonel bir olay olarak `found`, araç sonucu değil):** asla tam APK üzerinde `jadx` Java decompile çalıştırmayın. Bu boyutta bir build'de ~85k sınıflık tam bir çalıştırma analiz makinesini daha önce çökertti/yeniden başlattı. Kuralın istisnası yoktur:

| İhtiyaç | Yapılacak | Neden |
|---|---|---|
| Kaynaklar, manifest, tüm smali | `apktool d` (tam decode, `--no-res` değil) | JVM açısından ağır değil; 170 MB'lık bir APK'dan 120k+ smali dosyası bellek sorunu olmadan decode edildi |
| smali ötesinde Java düzeyinde semantik | **tek** bir `classesN.dex` çıkarın (`unzip -j <apk> classesN.dex`) ve `bin/jadx` wrapper'ını yalnızca o dosya üzerinde çalıştırın | `jadx-*-all.jar` manifest'indeki `Main-Class` `jadx.gui.JadxGUI`'dir, dolayısıyla `java -jar` GUI'yi başlatır; wrapper'ı kullanın |
| Tek bir sınıf | `.smali` dosyasını bir scratch dizinine çekin, `smali.jar` ile bağımsız tek sınıflı bir dex'e yeniden birleştirin, jadx'i onun üzerinde çalıştırın | bir saniyenin altında ve bellek açısından önemsiz; `WamDaily` holder sınıfı için kullanıldı |
| Herhangi bir decompile adımı | öncesinde ve sonrasında `free -h` kontrol edin | |
| Etkileşimsiz (non-interactive) bir shell'de `apktool: command not found` | `java -jar <path>/apktool_3.0.2.jar d -f -o <out> <apk>` | wrapper her zaman `PATH`'te değildir |

**Herhangi bir aracın çıktısına güvenmeden önce decode edilmiş ağacı doğrulayın:** hedef, üst düzeyde bir `AndroidManifest.xml` (`package=` kontrol edin) ile `smali`, `smali_classes2`, ... şeklinde her DEX için bir dizin içermelidir. Bir aracı gerçek bir `apktool` çıktısı yerine Gradle/Android-Studio tarzı bir proje klasörüne (`app/src/main/...`) yöneltmek, hata vermek yerine sessizce boş/null sonuçlar üretir. 2.27.2.2 yenilemesinden beri research archive, salt okunur ağaçlarını `WA-APK-BETA/<version>/apktool-base` (consumer) ve `WA-APK-BETA/<version>-business/apktool-base` altında tutar.

---

## 3. Native kütüphanelerin çıkarılması (Superpack)

### 3.1 Sorun

WhatsApp'ın `lib/arm64-v8a/` dizini, gerçek native kütüphaneleri doğrudan değil, `libsuperpack.so` + bir `libs.so` payload'ı taşır. `libsuperpack.so` bir dekompresyon **yükleyicisidir (loader)**: Meta'nın "Superpack" şeması, gerçek native kütüphaneleri `libs.so`'nun `.data` bölümüne gömülü özel bir container (`SUPERPACK_OB`, magic `0x05ABAF0150C00100`) içine sıkıştırır ve bu, çalışma zamanında uygulamanın özel depolama alanına açılır (decompress edilir). Düz bir `apktool` unpack işlemi açılmış orijinalleri asla görmez — sadece loader stub'ını ve hâlâ paketlenmiş arşivi görür.

### 3.2 Cihaz tabanlı çıkarma (tarihsel yaklaşım)

Statik bir yöntem var olmadan önce üçüncü taraf araçların kullandığı pragmatik yaklaşım: APK'yı bir emülatöre veya rootlu bir cihaza kurmak, kendi kendini açması için bir kez başlatmak, ardından artık düz olan `.so` dosyalarını uygulamanın özel veri dizininden `adb pull` ile çekmek. Birkaç açık kaynak araç bunu uygular (bu depoda bakımı yapılmaz, sadece referans olarak anılır): `duperpack` (GitHub Actions workflow, ~15 dk/çalıştırma, özellikle WhatsApp/Instagram/Messenger için yapılmış) ve `desuperpacking-meta-superpacked-apks` yaklaşımı (reDroid emülatörü). `SUPERPACK-EXTRACTOR`, `.spo` container formatının tamamen statik bir ayrıştırmasını denemiştir ama son kontrolünde arm64 için eksikti.

### 3.3 Üretici dekompresörünü emüle ederek cihazsız çıkarma (fiilen kullanılan yöntem)

Meta'nın sıkıştırma kodekini reverse-engineer etmek yerine, bu depo Meta'nın kendi `libsuperpack.so`'sunu (arm64) **Unicorn** CPU emülatörü altında çalıştırır ve arşivi kendisinin açmasına izin verir — cihaz yok, Frida yok, Android yok. Sonuç (2.26.49.6): **84 kütüphanenin 84'ü de byte-exact** (cihazdan çekilen ground truth'a karşı sha256 ile doğrulanmış), iki kez bağımsız olarak yeniden üretildi. 2.27.2.2'de aynı değiştirilmemiş `spemu.py` **89 kütüphane** verir (2.27.2.2, bkz. 3.4).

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
~2.5 dakika tek bir CPU çekirdeğinde, tepe host RSS ~0.3 GB, çıktı: 84 dosya / 66 MB (2.26.49.6 rakamları; 2.27.2.2 çalıştırmasının süresi ve boyutu kaydedilmedi).

**Kısaca nasıl çalışır:** host tarafındaki bir ELF loader, `libsuperpack.so`'nun `LOAD` segmentlerini map eder ve relocation'ları uygular; küçük bir Python libc alt kümesi onun import'larını destekler (malloc ailesi, mem/str fonksiyonları, anonim `mmap`, stack-protector canary için TLS); `pthread_create`/mutex/cond cooperatif olarak uygulanır (gerçek thread yok, deterministik round-robin); `qsort`'un guest comparator'ı, elle derlenmiş küçük bir guest-side stable merge sort olarak çalışır (Unicorn `emu_start`'ı iç içe çalıştıramaz, bu nedenle bir guest callback normal şekilde guest koduna geri çağrı yapamaz). Üretici kodu daha sonra doğrudan çağrılır: bir driver-registration çağrısı (normalde `JNI_OnLoad` tarafından yapılır), ardından tüm akışı 4 emüle edilmiş worker thread üzerinde decode etmek için `open(archive, "spo", …)`, sonra her kütüphaneyi çıkarmak için kayıt başına bir `next()` çağrısı, çıktıkça kendi xxhash'i container'ın index'ine karşı kontrol edilir.

**Sınırlar:** bir build'in `libsuperpack.so`'suna bağlıdır (fonksiyon offset'leri sürüme göre hardcode'dur; hardcode edilmiş offset'ler 2.27.2.2'de de değişmeden çalıştı, bkz. 3.4); sadece `spo`/`so` yolu bağlanmıştır (file-backed yollar değil); bu, üretici binary'sinin emülasyonudur, belgelenmiş bir kodek değil — formatı açıklamadan çıktıyı yeniden üretir. Research archive'in 2.26.45.10 kılavuzu "superpack container'ının byte-exact statik çıkarılmasını" açık bir sorun olarak listelemişti (yalnızca cihazdan yakalanmış bir `.spo` `found` katmanı boyutlar verdi, tek başına statik bir index dosya başına sınırları kurtaramadı); yukarıdaki emülasyon yolu çıkarma işlemi için bunu kapatır (2.26.49.6, cihaz ground truth'una karşı `tested`), ancak container'ın kendi kodek/header düzeni hâlâ açıklanmış değildir (`unknown`). Statik index düzeyi diff (`Tools/superpack-extraction/extract_libs_so_archive.py`, cihaz yok), tam bir emülasyon çalıştırmasından önce iki build'in container boyutunu ve index'ini karşılaştırmanın ucuz yolu olmaya devam eder.

### 3.4 2.27.2.2 üzerinde yeniden çalıştırma (2.27.2.2)

| Öğe | 2.26.49.6 | 2.27.2.2 (consumer) | Katman |
|---|---|---|---|
| `libs.so` `.data` (= arşiv) offset / boyut | `0x3d0` / `0xe9e01a` (15,327,258 B) | `0x3d0` / `0xec1870` (15,472,752 B); `libs.so` 15,474,904 B | found (`readelf -S`) |
| `libsuperpack.so` boyutu | 220,920 B | 220,920 B (sha256 `fe24d809…`; Business build'i aynı hash'e sahip) | found |
| Açılan kayıt / kütüphane sayısı | 84 | **89** (`spemu.py` değişmedi, exit 0, üretici kayıt başına xxhash kontrolü açık) | found |
| Doğrulama | cihazdan çekilen kütüphanelere karşı sha256 | bu build için cihaz ground truth'u yok: yalnızca üreticinin kendi xxhash kontrolü, sha256 ile karşılaştırılmadı | found (yöntem), `tested` değil |

2.26.49.6'ya karşı research archive 63 değişmiş, 20 byte-identical, 6 yeni (`libar-bundle6`, `libar-bundle7`, `libavif_utils_wa`, `libdgw-tigon-service`, `libmlock`, `libtranscription_executorch`) ve 1 kaldırılmış (`libwa_sandboxed_gifimage`) kaydeder. Kütüphane başına ELF olguları (boyut, sha256, export'lar, NEEDED, build-id, eskiye göre durum) `Tools/native-decompile/lib_facts.py` aracından `native-libs/research/2.27.2.2/facts.json` dosyasına gelir. `libs.so` header/index düzeninin bölüm boyutu ötesinde değişip değişmediği diff'lenmedi.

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

Sürümden bağımsızdır (build başına yeniden çalıştırılır); research archive'deki son kaydedilmiş çalıştırma 2.26.38.10 üzerindedir (`Tools/smali-deobfuscator/research/` altında 2.27.2.2 isim haritası yoktur) ve 103,064 sınıftan 17,328'ini ve 1,608 metodu eşleştirdi. Sadece kendi adını loglayan sınıflar/metotlar kurtarılabilir — yoğun loglanan altyapı sınıfları neredeyse tamamen adlandırılmış çıkar, saf data/model sınıfları ise hiç. Obfuscate edilmiş id'ler her build'de değişir, bu nedenle verilen bir `LX/…;` eski bir rapordan yeniden kullanılmak yerine her sürüm için yeniden aranmalıdır.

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
extract_from_smali.sh <apktool_dir> <out_dir> [jadx]   # 2.26.49.x and later: feed jadx only the protobuf-class smali, then extractor + deobfuscate.py + protoc
python3 diff_versions.py OLD_schema.json NEW_schema.json OUT.md OLD_label NEW_label   # name-independent version diff
```

Tam olarak kurtarılan: field numarası, isim, wire tipi, label (optional/repeated), oneof gruplaması, map key/value tipleri, enum değerleri. Yalnızca APK'dan kurtarılamayan: mesaj/enum **tip isimleri** (APK örneğin `C39321ha`'ya kadar obfuscate edilmiştir) — field grafiği buna rağmen tamamen bağlı ve gezinilebilir durumdadır. `deobfuscate.py`, field-ismi/numara parmak izlerini Cobalt'ın vendored WhatsApp-Web `.proto` dosyasıyla eşleştirerek bunların bir kısmını gerçek isimlere geri eşler (yalnızca eşleşen tipler; geri kalanı obfuscate edilmiş id'sini korur; field-ismi imzası tam olmadıkça yapısal eşleşmeyle inferred). Bu, bu depodaki tüm raporlardaki her proto field tablosunun kaynağıdır.

**2.27.2.2 (found, statik):** consumer `base.apk` üzerinde `extract_from_smali.sh` çalıştırması **1102 mesaj / 256 enum** verir, `protoc` OK (2.26.49.6: 1087 / 248); Business 2.27.2.2: 971 / 256 (Business 2.26.49.5: 959 / 248). `deobfuscate.py` consumer build'de 459 mesajı + 150 enum'u gerçek isimlere eşledi. `diff_versions.py`, sınıf isimleri build başına döndüğü için sınıfları isimden bağımsız bir imzayla (field numarası, tip türü, label) eşleştirir: 2.26.49.6'ya karşı 1046 aynı, 37 değişmiş (benzerlik >= 0.6), 16 eşleşmemiş (yeni veya ağır değişmiş); Business 924 / 30 / 15. Map tipli bir field, map'in key/value tip türü extractor'ın normalizasyonunda değiştiğinde "değişmiş" görünür; bu yüzden bir wire değişikliği demeden önce satırı kontrol edin. 2.26.48.10'a kadar olan research dizinlerinin arkasındaki tam-jadx çalıştırmaları, ~1075 protobuf sınıfından yaklaşık 390'ını düşürür ve eksiktir; smali yolu 2.26.49.6'dan beri referanstır.

---

## 7. Toplu native decompilation

`native-decompile`, `WA_NATIVE_LIBS.md`'deki yeniden oluşturulmuş kaynak kod ve kapsam rakamlarının arkasındaki Ghidra pipeline'ıdır. Girdiler, §3'teki byte-exact kütüphanelerdir (2.26.49.6 için 84; 2.27.2.2 için 89 (2.27.2.2), hepsi Ghidra ile dump edildi).

```bash
# one lib, into a throwaway Ghidra project (throttle externally, e.g. nice/CPUQuota)
run_one.sh <lib.so> <out_root> [maxmem]   # (GHIDRA_INSTALL_DIR / JAVA_HOME override the defaults) runs ExportAll.java headless -> <lib>.c + <lib>.functions.tsv

# split the raw decompile into agent-sized restoration jobs
make_plan.py <decompiled_root> <plan.json> [max_kb] [restore_list]
```

`ExportAll.java`, bir kütüphanedeki **her** fonksiyonu decompile eder ve ham C kodunu, bir fonksiyon index'i (adres, isim, boyut, flag'ler, caller sayısı, callee'ler, referans verilen string'ler) ile birlikte yazar. `make_plan.py` ardından küçük kütüphaneleri bütün olarak gruplar ve büyük olanları (2.5 MB'den fazla ham C içeren her kütüphane, export'larına ve depth-3 callee closure'ına indirilir, kütüphane gibi görünen isimler hariç tutulur) bir restorasyon geçişi için boyutlandırılmış işlere böler. Ham decompile çıktısı `found`'dur (doğrudan araç çıktısı); geri yüklenen isimler/yorumlar, bir fonksiyonun güveni HIGH olarak işaretlenmediği sürece (string'ler, tanınan bir algoritma veya bir JNI ismiyle gerekçelendirilmiş) `inferred`'dir — bu aşamadan hiçbir şey runtime-`tested` değildir. Mevcut kütüphane başına kapsam için `WA_NATIVE_LIBS.md` §1'e bakın.

### 7.1 2.27.2.2 eklemeleri (2.27.2.2)

| Öğe | Olgu | Katman |
|---|---|---|
| Ghidra / JDK | 2.27.2.2 dump'ı Ghidra 12.2 ve Temurin JDK 25 ile çalıştı (kütüphane başına `ghidra.log`'dan); `run_one.sh`, `GHIDRA_INSTALL_DIR` / `JAVA_HOME` ayarlanmadıkça hâlâ varsayılan olarak Ghidra 12.1.3 / JDK 21 kullanır; `maxmem`, `GHIDRA_HEADLESS_MAXMEM` (ve `MAXMEM`) olarak geçirilir | found |
| `lib_facts.py <libs_dir> <out.json> [old_facts.json]` | kütüphane başına ELF olguları + eski build'in olgularına göre durum | found |
| `fn_diff.py <old_tsv(.gz)> <new_tsv>` | build'ler arası fonksiyon deltası; `FUN_<addr>` isimleri kaydığı için fonksiyonlar isimden bağımsız bir parmak izi (boyut, sıralı callee isimleri, referans verilen string'ler) ile, export edilen/JNI isimleri ise isimle eşleştirilir | found (araç); eşleştirme heuristiktir, küçük eklenen/kaldırılan satırlar büyük ölçüde PLT-thunk gürültüsüdür |
| `make_lib_deltas.py <repo> <old_ver> <new_decompiled_root> <out_dir> [cap_kb]` | değişen kütüphane başına: delta JSON + eklenen fonksiyonların ham C kodu (en büyük/string içerenler önce, sınırlandırılmış); böylece bir inceleyici tüm kütüphaneyi değil deltayı okur | found |
| 2.26.49.6'ya karşı sonuç | değişen kütüphanelerin çoğu yalnızca yeniden derlemedir (aynı fonksiyonlar, farklı byte'lar: parmak izi eşleştirmesinden inferred); `libwasafe.so` esaslı değişikliktir (12,960 -> 21,608 B; `WASafeSignalsPrepare` artık stub değil) | found (boyutlar), inferred (yalnızca yeniden derleme) |
| Geri yüklenen kaynak | `native-libs/<lib>/src/` hâlâ 2.26.49.6 durumundadır; 2.27.2.2'ye taşınmadı | found |
| `Tools/native-decompile/workflows/` | yenileme için kullanılan orkestrasyon script'leri (`native_libs_2_27_2_2.js`, `proto_delta_2_27_2_2.js`, `refresh_docs_2_27_2_2.js`, `restore_full.js`, `dev_beta_features.js`) | found |


---

## 8. Binary config tablolarının decode edilmesi

WhatsApp, `assets/params_map_v4_u{1,2,4,6}.txt` dosyalarını gönderir (2.27.2.2'de değişti: beşinci bir shard olan `params_map_v4_u12.txt` de gönderilir, aşağıya bakın) — `.txt` uzantısına rağmen bunlar **ne metin ne de şifrelidir**: parametre-id → depolama slotu için little-endian bir binary map, değer genişliğine göre sharded. `params-map-decoder` yapıyı parse eder ve doğrular.

```bash
python3 decode.py                             # decodes the four files of the pinned APK
python3 decode.py path/to/params_map_v4_u2.txt # or an arbitrary file
```

Header'ı (magic kontrolü, sürüm, param sayısı, content hash, metadata short'ları) ve decode edilmiş girişleri (`param_id`, `value_type_bits`, `offset_a`, `offset_b`) yazdırır. 2.27.2.2'de (found) decoder beş dosyanın tamamı için `VALID` raporlar (u1 684 giriş, u2 23,988, u4 79, u6 33, u12 11); research archive'e göre consumer ve Business asset'leri byte-identical'dır. `u{N}` soneki bir değer genişliği yerine bir MobileConfigUnitType id'si olabilir (inferred, research archive `Etc/params-map-format.md`); u12'nin 2.26.49.6'da var olup olmadığı unknown'dur. Bu, yalnızca tablo *düzenini (layout)* kurtarır — gerçek varsayılan değerler mobileconfig blob'unun başka bir yerinde yaşar ve header'ın metadata short'larının tam anlamı ile offset-pair lookup'ı `unknown`'dur.

---

## 9. Crypto/encoding şema araç seti

`wa-decrypt`, bu deponun kurtardığı her WhatsApp wire/cihaz şifreleme veya encoding şemasının sürüm bilinçli bir kaydıdır, her biri belirli bir kanıt yoluna dayanır, Python çekirdeği (CLI + kütüphane) ve client/Baileys kullanımı için bir JS portu ile birlikte gelir. Bir şema, yalnızca çalıştırılabilir ve test edilmiş olduğunda `implemented` olarak yayınlanır; çözülmemiş parametreleri olan şemalar bir sonuç icat etmek yerine `partial` veya `stub` olarak yayınlanır.

| Şema | Kategori | Durum | Gerektirir | Ne yapar |
|---|---|---|---|---|
| `pwd_wa11` | wire | implemented | sunucunun RSA public key'i | `#PWD_WA:11` 2FA şifresi: RSA-PKCS1/OAEP ile sarmalanmış AES-256-GCM; blob'u oluşturur/decrypt eder |
| `message_secret` | wire | implemented | 32 B message secret + orijinal mesaj id'si + IV, yakalanmış bir stanza/ciphertext'ten | Edit/reaction/poll-vote message-secret bağlama: HKDF-SHA256 -> AES-256-GCM (`iv(12) \|\| ciphertext \|\| tag(16)`) |
| `media_enc` | wire | implemented | mesajla birlikte gönderilen 32 B media key | Medya `.enc`: mediaKey -> HKDF -> AES-256-CBC + kısaltılmış (truncated) HMAC |
| `acs_token` | device | implemented | cihaz üzerindeki `acs_token_WA_*.xml` dosyası | Hesap değiştirici/companion token'ını **decode eder** (şifreli metin değil, bir token) |
| `crypt15` | device | partial | kullanıcının 64 karakterlik yedek anahtarı | `.crypt15` yedek (backup): HKDF(rootKey) -> zlib(sqlite) üzerinde AES-256-GCM; header offset'i dosyaya göre değişir, sabit olduğunu varsaymadan önce inceleyin |
| `call_keys` | wire | partial | yok | Arama/SRTP HKDF-SHA256 zinciri; belgelenmiş, belirli bir build'in Android native'lerine karşı bağımsız olarak yeniden doğrulanmamış |
| `waffle_token` | wire | stub | native tarafı gözlemi (runtime, burada kapsam dışı) | WASafe bütünlük (integrity) token zarfı; KDF/payload düzeni kurtarılmadı |
| `opaque` | wire | stub | native tarafı gözlemi (runtime, burada kapsam dışı) | OPAQUE şifre girişi; KE1/KE2/KE3 düzenleri hâlâ açık |

**Sürüm çözümleme:** her şema bilindiği build'i bildirir ve parametreleri en yeni-`<=`-istenen kuralıyla çözer; böylece daha yeni bir build, biri bir sürüm girişi ekleyene kadar şemanın bilinen en son parametreleriyle çalışmaya devam eder. Bir yenileme şemayla ilgili bir değişiklik bulursa (yeni bir KDF label'ı, değişmiş bir zarf magic'i), eskisinin üzerine yazmak yerine `Tools/wa-decrypt/wa_decrypt/schemes/<scheme>.py` altına yeni bir sürüm girişi ekleyin; kayıt eski sürüm doğruluğunu korur. 2.26.45.10 geçişi şemayla ilgili bir değişiklik bulmadı (binary-node codec'i ve superpack container'ı byte-identical çıktı) ve şemaların çoğu research archive'de 2.26.35.x / 2.26.36.1'e sabitlenmiştir (`found`, registry pin'leri; build başına yeniden türetilmedi). `list --detect <apktool_dir>`, decode edilmiş bir ağaca hangi şemaların uygulandığını raporlar.

**Sert kural:** gerekli girdisi eksik bir `stub`/`partial` şema için asla decrypt edilmiş bir sonuç icat etmeyin. CLI/kütüphane tasarım gereği reddeder; bunun üzerine inşa edilen her şey bunu korumalıdır. `waffle_token` ve `opaque`, yalnızca statik APK analiziyle decrypt edilemez.

```bash
PYTHONPATH=. python3 -m wa_decrypt.cli list [--detect <apktool_dir>]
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
| `dav1d-fuzzing` | Gelen medya yolundaki AV1 decoder için coverage-fuzzing test düzeneği (harness) | `WA_MEDIA_UPLOAD.md` §15 |

**Sürüme sabitlenmiş script'ler (research archive kılavuzu, 2.26.45.10, `found`):** `message-context-info-audit/audit.mjs`, 2.26.35.8 dönemi çapa sınıf isimlerini (`MessageContextInfo`, `BotMetadata`) hardcode eder ve yerel bir Baileys checkout'una (`WAProto/WAProto.proto` + `protobufjs`) ile `_FIELD_NUMBER` sabitlerini gösteren tam bir jadx `sources/X` ağacına ihtiyaç duyar. `message-stanza-extension-extraction`, handler interface ismini ve decompile edilmiş Java'da (smali'de değil) grep'lediği, build başına sabit bir ProGuard accessor metot ismi kümesini hardcode eder; R8 bu tanımlayıcıları her sürümde yeniden havuzlar ve araç, implementor'ları bulabilmek için interface'in yeni ismine ihtiyaç duyar. Hiçbiri hızlı bir düzeltme değildir (sabitleri yeniden adlandırmak yetmez; eksik girdiler yapısaldır) ve ikisi de §2'nin toptan yapılmasını yasakladığı, tek sınıftan daha geniş bir decompile gerektirir. Son doğrulanmış girdileri 2.26.35.8'dir; sonraki bir build'de çalıştıklarını varsaymayın.

---

## 11. Sürüm başına runbook

Research archive'in yeni bir build için izlediği sıra (consumer `com.whatsapp` ve Business `com.whatsapp.w4b`). Tüm komutlar research archive içinde depoya göre göreli yoldadır; aşağıdaki yollar örnektir.

| Adım | Eylem | Araç / komut | Çıktı |
|---|---|---|---|
| 1 | Her iki APK'yı tamamen decode edin | `apktool d -f -o WA-APK-BETA/<ver>/apktool-base <apk>` (§2) | smali + res + manifest |
| 2 | Yapısal yeniden oluşturma, 9 aşama: inventory, config, java, proto, superpack, native, jni, decrypt-plan, report | `python3 Tools/wa-reconstruct/reconstruct.py [--apk <apk>] <apktool_dir> <version>` | `Tools/wa-reconstruct/out/<version>/` (gitignore'da) |
| 3 | Decode edilmiş ağaca karşı boyut başına çıkarma | aşağıdaki listeye bakın | her konunun yanındaki `research/<version>/` dizinleri |
| 4 | Decrypt-yeteneği kontrolü | `wa_decrypt.cli list --detect <apktool_dir>` (§9) | hangi şemaların uygulandığı |
| 5 | Bulguları kaydedin | `python3 Tools/build-ai-index/build_index.py`, ayrıca `--check` ile (exit 0 olmalı) | `INDEX.md`, `AI_INDEX.json` |

**`wa-reconstruct`**, kanonik, yeniden başlatılabilir sürüm başına pipeline'dır. Ham `.apk` veya bir Gradle klasörünü değil, `apktool` ile decode edilmiş dizini gerektirir. Her aşama `out/<version>/` altına bir `.STAGE.done` işaretçisi yazar; temiz bir yeniden çalıştırmayı zorlamak için tek tek işaretçileri değil, tüm çıktı dizinini silin. Flag'ler: `--dry-run`, `--force`, `--java-depth {names,decompile,full}` (varsayılan `names`, yalnızca smali ve güvenli), `--native-depth {exports,functions,full}` (varsayılan `exports`). Dürüst kapsam (`inferred`/`unknown` işaretli kalır): "deobfuscate", okunabilir yeniden adlandırılmış kodun yalnızca kanıt olan yerlerde (smali kendi-log tag'leri, Cobalt proto sözlüğü, protobuf metadata'sı, hiç obfuscate edilmemiş descriptor'lar) olduğu anlamına gelir ve orijinal Kotlin kaynağı geri dönüştürülemez; "her şeyi decrypt et", gerçekte şifreli olmayan artifact'leri (superpack `libs.so`, `params_map_v4`, kalıcı id'ler, manifest/kaynaklar) decode etmek anlamına gelirken anahtar korumalı veri (message-secret, backup, OPAQUE, WAFFLE) bir yakalama planı alır ve asla uydurulmuş plaintext almaz; native "kaynak", Ghidra/Hopper pseudo-C artı kurtarılan sınırlar, string'ler, xref'ler ve bir JNI binding haritasıdır, Rust native'leri neredeyse okunamaz (`unknown`). Ön koşullar: Python >= 3.10, `protoc`, binutils; Ghidra/JADX engine'leri isteğe bağlıdır (araç, binutils artı depo araçlarına düşer).

**Adım 3 boyutları** (her biri son analiz edilen baseline'a karşı diff'lenir; yalnızca field sayısıyla eşleşen bir sınıf gibi `inferred` bir eşleşme, benzersiz tanımlayıcı bir string olmadan `found`'a yükseltilmez):

| Boyut | Araç | Çıktı dizini |
|---|---|---|
| Proto şeması | `proto-extractor` + vendored Cobalt `.proto`'ya karşı `deobfuscate.py` (§6) | `Tools/proto-extractor/research/<ver>/` |
| GraphQL/MEX/www op'ları | her `assets/*_client_persist_ids.json` kataloğunu `operation_name` anahtarıyla, eski ve yeni `doc_id`'yi diff'leyin | `Querys/graphql-diff-<old>-to-<new>.md` |
| richResponse/GenAI | çıkarılmış DEX üzerinde `search-whatsapp-rich-responses/scripts/dex_rich_scan.py` + `dex_deep_trace.py` | `Messages/richResponseMessage/research/<ver>/` |
| Binary-node (XMPP stanza) codec'i | decoder/encoder/token-dictionary sınıflarının hedefli smali okumaları, eski obfuscate edilmiş isimlerle değil tag-byte sabitleriyle grep'lenerek | `Protocols/binary-node-encoding/research/<ver>/` |
| Native kütüphaneler / superpack | `superpack-extraction` statik index diff'i veya Unicorn emülasyonu (§3.3) | `Tools/superpack-extraction/research/<ver>/` |
| WAM telemetrisi | `WamDaily` holder'ını bulun (`grep -rl "wam_daily" smali*`), tek sınıflı decompile (§2), ardından `wam-daily-extraction` | `Protocols/wam-daily/research/<ver>/` |

Research archive'in kılavuzu consumer 2.26.45.10 / Business 2.26.45.7 için yazılmıştır ve sürüm başına "ne bulundu" sayfalarından ayrı bir metodoloji sayfasıdır (nasıl). 2.27.2.2 yenilemesi `Tools/native-decompile/workflows/` altındaki orkestrasyon script'leri ile yürütüldü (§7.1); `wa-reconstruct`, bu yazının bir parçası olarak 2.27.2.2 üzerinde yeniden çalıştırılmadı (doğrulanmadı).

---

## 12. Araç kataloğu (`Tools/`)

Research archive 28 deterministik araç sayar; denetlenen ağaçta diskte `Tools/` altında 26 dizin vardır (sayı farkı uzlaştırılmadı). Pipeline araçlarının ayrıntılı kullanımı §3-§9'dadır; bu tablo tüm kataloğdur. Araç başına kanıt, kendi çıktı katmanıdır, asla canlı bir sunucuya karşı `tested` değildir.

| Araç | Amaç | Kullanım tek satırlığı | Ayrıntı |
|---|---|---|---|
| `wa-reconstruct` | yeniden başlatılabilir sürüm başına pipeline: inventory, config, java, proto, superpack, native, jni, decrypt-plan, report | `python3 Tools/wa-reconstruct/reconstruct.py <apktool_dir> <ver>` | §11 |
| `superpack-extraction` | Superpack native kütüphanelerinin cihazsız çıkarılması: üretici `libsuperpack.so`'nun Unicorn emülasyonu (`emu/spemu.py`, `verify_emu.py`) artı statik bir index çıkarıcı | `python3 -u spemu.py libsuperpack.so archive.bin OUT_DIR` | §3 |
| `smali-deobfuscator` | kendi-loglanan `"<Class>/<method>"` tag'lerinden isim haritası; arama; yerinde smali annotation | `deobfuscate_names.py build <smali dirs> -o name-map.json` | §4 |
| `wa-deobfuscate-apk` | kurtarılan sınıf isimleriyle (`Lcom/whatsapp/deob/...`) bir APK'yı yeniden oluşturur | `deobfuscate_apk.py --project <dir> --map name-map.json -o out.apk --rebuild` | §5 |
| `apk-rebuild` | bir apktool projesini 1:1 imzalı, kurulabilir bir APK'ya yeniden oluşturur (`apktool b`, dev keystore, `zipalign`, `apksigner`); bir Gradle portu değildir, çünkü AAPT2 ham decompile edilmiş `res/`'i reddeder | `Tools/apk-rebuild/rebuild.sh <apktool-dir> [out-name]` | aşağıda |
| `proto-extractor` | protobuf-lite sınıflarından tüm şemalı `.proto` + `schema.json`; Cobalt isim eşleştirme; sürüm diff'i | `wa_proto_extractor.py <java_src> <out>`; `extract_from_smali.sh <apktool_dir> <out>` | §6 |
| `native-decompile` | Ghidra toplu export, job planlayıcı, ELF olguları, fonksiyon-delta araçları, kapsam/durum raporları | `run_one.sh <lib.so> <out_root> [maxmem]` | §7 |
| `params-map-decoder` | `params_map_v4_u*.txt` binary tablolarını decode eder | `python3 decode.py [file]` | §8 |
| `wa-decrypt` | sürüm bilinçli crypto/encoding şema kaydı (Python CLI + JS portu) | `python3 -m wa_decrypt.cli run <scheme> ...` | §9 |
| `ab-props-android-extraction` | AB-prop varsayılanları: daha eski adlandırılmış `*_CODE` smali tablosu, hedefin tipli varsayılan map'leri, Stable-ID registry ve MobileConfig çağrı noktalarıyla birleştirilmiş; yerel yol bağımlılığı yok | `python3 extract_ab_props.py ...` (araç README'sine bakın) | §10 |
| `wam-daily-extraction` | bir jadx kaynak ağacından `WamDaily` sayısal-id <-> Falco-ismi field kataloğu | `python3 extract_wam_daily.py <WamDaily.java> ...` | §10 |
| `message-context-info-audit` | `messageContextInfo` / `BotMetadata` / `sessionTransparencyMetadata` / TEEResponse şema denetimi (Node `.mjs`) | `node audit.mjs` (bir Baileys checkout'u + jadx ağacı gerektirir) | §10, 2.26.35.8'e sabitlenmiş |
| `protocol-message-audit` | `ProtocolMessage` field/davranış çıkarma ve çevrimdışı doğrulama; ayrıca AI-bot çağrı ve chat-theme denetimleri | `node Tools/protocol-message-audit/extract.mjs <baileys> <jadx X dir> <out>` | §10, 2.26.35.8'e sabitlenmiş |
| `message-stanza-extension-extraction` | bir jadx ağacından message-stanza handler envanteri: doğrudan child-node ve attribute lookup'ları, çözülmemiş metotlar, companion-mode allowlist | `python extract_message_stanza_extensions.py <jadx-sources> <out.json> --version <v> --expected-handlers <n>` | §10, build'e sabitlenmiş |
| `apk-link-audit` | `wa.me` / `api.whatsapp.com` literallerini (ve derlenmiş manifest intent filtrelerini) APKS/XAPK/APKM/APK/DEX girdileri boyunca DEX sınıf/metotlarına kadar izler | `python apk_link_audit.py <artifact> --version <v> [--term <t>]` | §10 |
| `search-whatsapp-rich-responses` | `richResponseMessage`/Unified Response renderer'ları için skill + script'ler: DEX taraması, derin izleme, ters referanslar, şema çıkarma, tarama karşılaştırması | `scripts/dex_rich_scan.py`, `dex_deep_trace.py`, `compare_rich_scans.py` | §11 |
| `dav1d-fuzzing` | gelen medya yolundaki AV1 decoder sürümü için deterministik coverage-fuzz düzeneği | araç README'sine bakın | §10 |
| `baileys-group-history` | sürüme sabitlenmiş bir Baileys checkout'u (`7.0.0-rc14`) için, Baileys'in `media_conn`, streaming şifreleme ve relay kodunu yeniden kullanarak Android tarzı grup-geçmişi paketi oluşturma/yükleme ekleyen yama; kanıt WhatsApp 2.26.35.2'dir, temiz bir uygulama wire uyumluluğunu kanıtlamaz | `git apply Tools/baileys-group-history/baileys-7.0.0-rc14.patch` (base commit kontrol edildikten sonra) | yok |
| `build-ai-index` | deterministik mesaj/doküman kataloğu; her `Messages/<shortName>/` dizinini kendi usage dosyalarına karşı doğrular | `python3 Tools/build-ai-index/build_index.py [--check]` | §10 |
| `docs-export` (2.27.2.2 eklemesi) | docs-repo sayfalarını research archive'den deterministik olarak yeniden üretir: `gen_graphql_page.py` (`WA_GRAPHQL_MEX_IDS.md`), `gen_message_catalog.py` (`WA_MESSAGE_CATALOG.md`), `gen_native_libs_page.py` (`WA_NATIVE_LIBS.md` artı kütüphane başına indirme zip'leri) | `gen_graphql_page.py [--out PATH] [--version V] [--prev V] [--date D]` | aşağıda |
| `whatsbaron` | WhatsBaron client projesinden interop araçları (rootlu bir test cihazında WhatsApp 2.26.36.1) | yok | runtime, §13 |
| `frida`, `frida-feature-flags`, `frida-name-recovery`, `frida-richresponse-capture` | runtime Frida araçları: stanza logger'ları, feature-gate değiştirici, runtime sınıf-ismi kurtarma, ham rich-response JSON yakalama | yok | runtime, §13 |

`native-decompile` dizini, §7'nin ötesinde şunları da barındırır: `coverage.py <repo> <decompiled_root> [--missing OUT.json]` (bir `native-libs/<lib>/src/*.md` index'inde görünen decompile edilmiş fonksiyonların kütüphane başına payı), `status.py <repo> <decompiled_root> <plan_full.json>` (`native-libs/RESTORATION-STATUS.md`'yi yeniden üretir), `plan_full.py <repo> <decompiled_root> <work_dir> [--write-auto]` (henüz kapsanmamış her fonksiyonun restorasyonunu planlar: önemsiz tek çağrılı thunk'lar deterministik bir otomatik index alır, geri kalanı adres sıralı parçalara kesilir; `libexecutorch.so`, `libdav1d.so` veya `libDav1dExo.so` gibi açık kaynak engine'ler bunun yerine upstream'e eşlenir), `make_source_index.py` (kaynak-restorasyon/fonksiyon-index genel bakışı; 2.26.49.6 research dizinlerine hardcode'dur), artı `RESUME.md`. **`apk-rebuild` uyarıları:** yeniden oluşturulan APK paket adını korur ama yeni bir sertifikayla imzalanır, bu nedenle bir uninstall olmadan Play-Store build'inin üzerine kurulmaz; native `lib/` katmanı dokunulmadan yeniden paketlenir (byte-identical); çıktı (proprietary byte'lar) gitignore'dadır; research archive tarafından 2.26.41.6 üzerinde doğrulandı (175 MB imzalı APK, 13 dex artı `libs.so`), 2.27.2.2 üzerinde değil. **`docs-export`** üreticileri research archive'e karşı salt okunurdur ve deterministiktir (aynı girdiler, byte-identical sayfa); `gen_graphql_page.py` Business girdisi isteğe bağlıdır ve Business asset'leri yokken `unknown` gösterir.

---

## 13. Bu sayfanın kapsamı dışında

Bu deponun research archive'i ayrıca daha küçük bir **runtime** araç seti tutar — Frida tabanlı stanza logger'ları, feature-flag değiştiricileri ve rootlu bir test cihazında canlı bir uygulamaya hook eden bir isim-kurtarma geçişi — bunlar bu raporların başka yerlerinde birkaç özel bulgu için kullanılır (her zaman böyle olduğu satır içinde açıklanır, asla statik olarak sunulmaz). Bunlar kasıtlı olarak burada belgelenmemiştir: bu sayfa, bu deponun kanıtlarının büyük kısmını üreten, her diğer raporda "tüm analiz statiktir" notuyla tutarlı olan çevrimdışı, tekrarlanabilir pipeline'ı kapsar.

---

## Bakım

Bu sayfa, research archive'in `Tools/` dizininde belgelenen araçları özetler. Bir aracın kullanımı veya sonuçları önemli şekilde değiştiğinde veya yeni bir pipeline aşaması eklendiğinde güncelleyin.

2026-12-31 tarihinde research archive'in RE-ve-decrypt kılavuzu (2.26.45.10) ve `Tools/` kataloğuyla genişletildi (§11-§12); kılavuzun kendi build'e özgü iddiaları 2.26.45.10 etiketini korur. 2.27.2.2 (2026-12-31) için yeniden doğrulandı: araç açıklamaları ve kullanım, research archive'in `Tools/` ağacına karşı yeniden kontrol edildi; sürüme özgü sayılar satır içi etiket taşır. 2.27.2.2 üzerinde yeniden çalıştırılmadı: `smali-deobfuscator` / `wa-deobfuscate-apk` çıktıları (§4, §5), `wa-decrypt` kayıt durumları (§9, research archive README'sinde değişmedi) ve §10 tek seferlik script'leri.
