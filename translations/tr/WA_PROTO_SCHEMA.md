<!-- src-sha1: 2e222e1bf32636a06f28d07e5352e7abfa66b8dc -->
# WhatsApp Protobuf Schema Recovery — Full RE Report
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** WhatsApp Android APK'sının tam protobuf şemasının protobuf-lite sınıflarından nasıl geri kazanıldığı (RawMessageInfo yerleşimi ve sabitleri, Object[] ad dizileri, çıkarma hattı), tüketici ve Business için 2.27.2.2 sonuçları, 2.26.49.6 ile isimden bağımsız fark, konuya göre dikkate değer değişiklikler, Cobalt `name_map` dosyasının nasıl kullanılacağı ve indirilebilir yeniden oluşturulmuş `.proto` dosyaları

---

## 1. Genel Bakış

WhatsApp Android, her tel mesajını bir protobuf-lite `GeneratedMessageLite` sınıfı olarak taşır. Her sınıf kendi şemasını `dynamicMethod()` içindeki tek bir çağrıda barındırır: `GeneratedMessageLite.newMessageInfo(DEFAULT_INSTANCE, "<info-string>", Object[])` (birkaç sınıf doğrudan `new RawMessageInfo(...)` kurar). Info string, `RawMessageInfo` akışıdır (alan numaraları, wire type'lar, oneof/has-bit yerleşimi); `Object[]` ise alan adlarını (`"name_"`) ve enum, repeated-message, oneof ve map alanları için sınıf referanslarını tutar. Research archive aracı `Tools/proto-extractor` her ikisini de çözer ve protoc ile geçerli tek bir `proto2` dosyası ile makine tarafından okunabilir bir `schema.json` yeniden oluşturur. Bu repodaki raporlardaki her proto alan tablosunun kaynağı budur.

| Artifact | Nedir | Tier |
|---|---|---|
| `whatsapp.proto` / `schema.json` | Extractor çıktısı; mesaj ve enum tür adları gizlenmiş (obfuscated) sınıf id'leridir | `found` |
| `whatsapp-deobfuscated.proto` / `name_map.json` | Aynı şema; türlerin bir kısmı Cobalt'un WhatsApp-Web proto'suyla eşleştirilerek gerçek adlarla yeniden adlandırılmıştır | `inferred` (yeniden adlandırmalar) |
| `diff-from-<old>.md` | İki build arasında isimden bağımsız yapısal fark | `found` (yapı), `inferred` (yorumlar) |
| Downloads (bölüm 10) | Bu projenin 2.27.2.2 için kendi yeniden oluşturması, tüketici ve Business, sorumluluk reddi başlığıyla | yukarıdaki gibi `found` / `inferred` |

Tam olarak geri kazanılanlar (`found`): alan numarası, alan adı, wire type, etiket (optional / repeated / oneof üyesi / map), oneof gruplaması, map anahtar ve değer türleri, message alanı sınıf bağlantıları. Geri kazanılmayanlar: gerçek tür adları (build gizlenmiş), enum değerlerinin çoğu (bölüm 5.3), oneof üyelerinin ve 83 tüketici alanının adları (bölüm 3.4).

Bir bakışta 2.27.2.2 (tüketici `com.whatsapp`, Business `com.whatsapp.w4b`, ikisi de versionCode 270200200, `found`):

| | Tüketici | Business | 2.26.49.6 tüketici |
|---|---|---|---|
| Mesaj sınıfları | **1102** | **971** | 1087 |
| Enum bildirimleri | **256** | **256** | 248 |
| `fieldN` yer tutucuları | 83 | 84 | 82 |
| Önceki build'e göre fark, çıkarıldığı gibi (aynı / değişmiş / eşleşmemiş) | 1046 / 37 / 16 | 924 / 30 / 15 | |
| Aynı fark, map normalleştirilmiş (bölüm 6.2) | 1067 / 25 / 7 | 945 / 19 / 5 | |

İlgili raporlar: hat bağlamı ve diğer çıkarma adımları için [WA_RE_METHODOLOGY.md](./WA_RE_METHODOLOGY.md) bölüm 6; her yeni alanın ne yaptığı için bölüm 7'de adı geçen konu raporları.

---

## 2. Şemanın APK içindeki yeri

### 2.1 İki taşıyıcı

| Taşıyıcı | İçerik | smali / Java'daki biçimi |
|---|---|---|
| Info string | İkili yerleşim: alan numaraları, tür bitleri, has-bit/oneof indeksleri | `newMessageInfo` / `RawMessageInfo`'ya geçirilen UTF-16 karakterlerden oluşan bir Java `String` |
| `Object[]` | Sonunda alt çizgi olan alan adları (`"mimetype_"`), oneof adları ve has-bit tutucuları, sınıf referansları (enum verifier, message sınıfı, map-entry tutucusu) | Bir dizi sabit ifadesi (literal) ya da yardımcı metotlarla kurulan dizi (`X.A1b(2)` diziyi döndürür; `X.A0v(objArr, "name_")` yuvaları doldurur; `X.A1F("type_", verifier, objArr)` diziyi ilk olmayan argüman olarak alır) |

Tekil message tipli alanlar dizide **hiçbir** referans taşımaz; sınıfları Java alan bildiriminden gelir. Enum alanları bir `EnumVerifier` referansı taşır, bu referansın `forNumber` hedefi enum sınıfıdır. Map alanları anahtar ve değer türlerini veren bir `MapEntryLite(...)` tutucusu taşır (message değerleri sınıflarını korur).

### 2.2 Çözümlenmiş gövdesi olmayan sınıflar

Eski araştırma dizinleri tam bir jadx çalıştırmasından geliyordu. `base.apk` üzerinde tam bir jadx çalıştırması (1.5.6 ve 1.5.7 aynı şekilde) yaklaşık 1075 protobuf sınıfından yalnızca yaklaşık 740'ını yazar (2.26.49.6 için research archive `NOTE.md` içinde `found`; betik yorumu "about 390 of about 1130" der, iki rakam uzlaştırılmamıştır). Nedeni `unknown`. 2.26.49.6'dan beri referans yöntem, jadx'e yalnızca protobuf sınıflarının smali dosyalarını verir (bölüm 4).

---

## 3. RawMessageInfo akışının çözülmesi

Bunların hepsi `Tools/proto-extractor/wa_proto_extractor.py` dosyasından okunmuştur (`found`) ve research archive'de `ClientPayload` üzerinde alan alan doğrulanmıştır.

### 3.1 Okuyucu

Info string bir tamsayı akışı olarak okunur. `0xD800` altındaki bir karakter değerin kendisidir; `0xD800` ve üzerindeki bir karakter devam başlatır: her karakterin düşük 13 biti (`& 0x1FFF`), `0xD800` altında bir karakter sayıyı bitirene kadar 13'er bit kaydırılarak eklenir.

### 3.2 Başlık ve alan başına yerleşim

| Bölüm | Okunan int'ler | Anlamı |
|---|---|---|
| Başlık | `flags`, `fieldCount` | `fieldCount == 0` akışı bitirir (boş mesaj, 2.27.2.2'de 3 tane: `PUe`, `D1V`, `D1U`) |
| Başlık, `fieldCount > 0` ise | `oneofCount`, `hasBitsCount`, `minFieldNum`, `maxFieldNum`, `numEntries`, `mapCount`, `repeatedCount`, `checkInitialized` | Yerleşim sayıları; `numEntries` ardından gelen alan kayıtlarının sayısıdır |
| Alan başına | `number`, `typeBits` | Alan numarası ve tür kelimesi |
| Alan başına, koşullu | üçüncü int | Has-bit indeksi (tekil proto2 alanı) veya oneof indeksi (oneof üyesi); repeated, packed ve map alanlarında yoktur |

2.27.2.2 `schema.json` dosyasından çalışılmış başlıklar: `Any` için `fieldCount 2, hasbits 1, minf 1, maxf 2, entries 2` (alan 1 `string`, 2 `bytes`); `EngineState` için `entries 2, repc 1` (alan 1 repeated `Any`, alan 2 tekil message).

### 3.3 Sabitler (tür kelimesi)

| Sabit | Değer | Kullanım | Tier |
|---|---|---|---|
| Ordinal maskesi | `typeBits & 0x3F` | protobuf-lite `FieldType` ordinal'i | `found` |
| Presence bayrağı | `typeBits & 0x1000` | Üçüncü bir int (has-bit indeksi) izler | `found` |
| Oneof üyesi | **51..101** aralığında `typeBits & 0xFF` | Ordinal = değer − **51**; üçüncü int oneof indeksidir; üyeler oneof'larının ad yuvasını paylaşır | `found` |
| Normal aralık | ordinal'ler 0..50 (kod yorumuna göre `0x80` bayraklı 0..50 de) | Hiçbir zaman 51..101'e düşmez, bu da oneof testini belirsizlikten kurtarır | `found` (yorum); `0x80` bitinin anlamı belgelenmemiş, bölüm 11 |

Extractor'ın kullandığı ordinal tablosu:

| Ordinal | Tür | Etiket |
|---|---|---|
| 0..17 | `double`, `float`, `int64`, `uint64`, `int32`, `fixed64`, `fixed32`, `bool`, `string`, `message`, `bytes`, `uint32`, `enum`, `sfixed32`, `sfixed64`, `sint32`, `sint64`, `group` | optional |
| 18..34 | aynı sırada aynı skaler türler, packed olmayan | repeated |
| 35..48 | packed skaler türler (`double` .. `sint64`) | repeated |
| 49 | `group` listesi | repeated |
| 50 | map | map |

### 3.4 Object[] ile eşleştirme ve adlandırma kuralları

| Kural | Ayrıntı | Tier |
|---|---|---|
| Baştaki yuvalar | Dizinin başındaki `oneofCount * 2 + hasBitsCount` yuva atlanır (oneof ad/case tutucuları, has-bit alan adları) | `found` |
| Normal alan | Bir `name_` yuvası tüketir; enum, repeated-message, oneof message/enum ve map alanları ek olarak bir sınıf-referansı yuvası tüketir | `found` |
| Oneof üye adı | Geri kazanılamaz: `<oneofName>__<number>` olarak adlandırılır (ör. `request__19`, `result__2`); bunlar yer tutucudur, WhatsApp adı değildir | `found` |
| Eksik ad yuvası | `field<number>` olarak adlandırılır, sınıf `warn` alır: 82 tüketici mesajı alan #1'de, biri alan #2'de uyarı verir (toplam 83); neden: dizi oluşturucunun satır içi açma (inlining) adımının çözemediği bir yardımcı biçim | `found` (sayı), neden `inferred` |
| Geçersiz Java sınıf adları | jadx ham smali'deki `1Tb` gibi adları korur; extractor protoc kabul etsin diye `C` öneki ekler (dolayısıyla `C0258DAx` gibi id'ler) | `found` |
| Açık enum'lar | proto3 tarzı açık enum'lar verifier saklamaz, bu yüzden sınıf geri kazanılamaz: alan `int32 /* open enum, class not recoverable */` olarak türlenir (tüketicide 132 alan, Business'ta 47) | `found` |
| Enum değer adları | Enum'lar arasında çakışan değer adlarına önek eklenir (proto enum değerleri küresel kapsamlıdır); hiç değeri geri kazanılmamış enum'lar için sentezlenmiş bir `<id>_UNSET = 0` eklenir | `found` |

### 3.5 Ayrıştırma kabulü

`decode_info` iki presence stratejisini sırayla dener: (a) üçüncü int yalnızca `0x1000` taşıyan, 18'in altındaki tekil ordinal'ler için, (b) `0x1000` ayarlı olduğunda her durumda üçüncü int. Bir ayrıştırma yalnızca okuyucu string'in sonuna ulaşırsa, tam olarak `numEntries` alan okunmuşsa, alan numaraları artan sıradaysa ve `[minFieldNum, maxFieldNum]` içindeyse kabul edilir. 2.27.2.2 sonucu: her iki build'de **0 ayrıştırma hatası** (`found`, `schema.json` içinde `parse_ok`).

---

## 4. Çıkarma hattı

| Adım | Komut / araç | Ayrıntı |
|---|---|---|
| 1 | `extract_from_smali.sh <apktool_dir> <out_dir> [jadx]` | `newMessageInfo`, `RawMessageInfo`, `EnumVerifier`, `EnumLiteMap` veya `forNumber` geçen smali dosyalarını seç, `com/google`, `org`, `androidx`, `kotlin` hariç |
| 2 | aynı betik | `Object[]` dizilerini dolduran yardımcı sınıfları ekle (`Object[]` döndüren veya `[Ljava/lang/Object;` alan `invoke-static` hedefleri) |
| 3 | yalnızca bu dosyalar üzerinde `jadx -j 2` (`-Xmx4g`) | Çıktı `<out>/jadx/sources` içinde |
| 4 | `wa_proto_extractor.py` | `whatsapp.proto` ve `schema.json` yazar |
| 5 | `deobfuscate.py <schema.json> reference/cobalt-web-whatsapp.proto <out> <sources>` | `name_map.json` ve `whatsapp-deobfuscated.proto` yazar |
| 6 | `protoc --descriptor_set_out=/dev/null` | Geçerlilik denetimi (2.27.2.2'nin iki çıktısı için `protoc OK`, bölüm 10'daki indirmelerde yeniden çalıştırıldı) |
| 7 | `diff_versions.py OLD_schema.json NEW_schema.json OUT.md OLD NEW` | Yapısal fark, bölüm 6 |

2.26.49.6'da bulunan ve kural olarak korunan tuzaklar (research archive `NOTE.md`, `found`):

| Belirti | Neden | Çözüm |
|---|---|---|
| Alan adları numaralara göre kaymış (AudioMessage alan 2 `seconds` olarak adlandırılmış) | Yardımcı sınıflar jadx girdisinde eksik | Yardımcı smali'yi dahil et (adım 2) |
| Enum alanları sınıflarını kaybeder (248 yerine 15 enum) | Yerel verifier takma adı (`Internal.EnumVerifier v = X.A00;`) satır içi açılmamış | Takma adı extractor'da satır içi aç |
| `HandshakeMessage`, `ClientHello`, `ServerHello`, `ClientFinish`, `ClientPayload`, `UserAgent`, `DevicePairingRegistrationData` ve diğerleri eksik | Bu sınıflar doğrudan `new RawMessageInfo(...)` çağırır | `RawMessageInfo` seçimde olmalı |
| `protoc` bir id'yi reddeder | Sınıf adı rakamla başlıyor | `C` öneki (bölüm 3.4) |
| 2.26.47.6 / 2.26.48.10 ve daha eskisi için sayılar ve isme dayalı farklar kanıt değildir | Tam jadx çalıştırmaları eksiktir ve adları kaymış olabilir | İsimden bağımsız farkı kullan; smali yoluyla yeniden çıkar |

2.27.2.2 ağaçlarına karşı yeniden denetim (bu rapor, `found`): kütüphane paketleri dışında `newMessageInfo` veya `RawMessageInfo` geçen smali dosyalarının sayısı **1102** (tüketici) ve **971** (Business) olup çıkarılan mesaj sayılarına eşittir. Doğrudan `new-instance ... RawMessageInfo` noktaları: 4 (tüketici) ve 8 (Business), 2.26.49.6 için adı geçen 12 doğrudan-kurucu sınıfa karşı; uzlaştırılmadı (bölüm 11).

---

## 5. 2.27.2.2 sonuçları

### 5.1 Sayılar

`Tools/proto-extractor/research/` içindeki `schema.json` ve `.proto` dosyalarından sayıldı (`found`):

| Metrik | Tüketici 2.27.2.2 | Business 2.27.2.2 | Tüketici 2.26.49.6 |
|---|---|---|---|
| Mesaj sınıfları | 1102 | 971 | 1087 |
| En az bir alanı olan sınıflar | 1099 | 969 | 1084 |
| Alanlar | 5255 | 4728 | 5156 |
| optional / repeated / oneof üyesi / map | 4722 / 344 / 165 / 24 | 4235 / 317 / 152 / 24 | 4631 / 338 / 163 / 24 |
| Oneof içeren mesajlar | 45 | sayılmadı | sayılmadı |
| En büyük sınıf | `C0260DAz`, 119 alan (üst düzey `Message` konteyneri, bkz. 5.4) | `C0175CTq`, 119 alan | sayılmadı |
| Enum bildirimleri | 256 | 256 | 248 |
| Enum tipli alanlar (sınıflı / açık) | 432 (300 / 132) | 346 (299 / 47) | sayılmadı |
| Ayrıştırma hataları | 0 | 0 | 0 |
| `.proto` boyutu (deobfuscated dosya) | 9.899 satır | 8.968 satır | sayılmadı |

Bağlam için önceki build boyutları (research archive README, `found`): 2.26.36.1 1035 mesaj / 4778 alan, 2.26.38.10 1052 / 4864; ikisi de tam jadx çalıştırmalarından olup bölüm 2.2 bulgusu gereği eksiktir.

### 5.2 Tüketici ve Business karşılaştırması

| Bulgu | Değer | Tier |
|---|---|---|
| Yalnızca tüketicide bulunan mesaj sınıfları (sayı farkı) | 131 | `found` |
| Yapısal imzası (alan numarası, tür, etiket) hiçbir Business sınıfında bulunmayan tüketici sınıfları | 61 | `found` (kendi yeniden çalıştırmam) |
| Tüketici karşılığı olmayan Business sınıfları | 3 | `found` (kendi yeniden çalıştırmam) |
| 61'in içeriği | Neredeyse tamamı tek bir küme: giyilebilir / akıllı gözlük host protokolü (çağrı motoru durumu, kamera ve codec-avatar kontrolü, thread / mesaj / kişi / dosya aktarımı kayıtları, cihaz ve pil durumu); örnekler `Call`, `CallIntent`, `CameraHardware`, `D91` (çağrılar, kontrol listeleri, hold durumları), `DAD` (gözlük menteşesi, montaj, termal), `PWM`, `PW4`, `PXM`, `PX5`, `PX1` | `found` (alan adları); rol `inferred` |
| Yalnızca Business'taki 3 | `F12` (`nonce`, `serverSignedData`, `supportedOnboardingSurface`, `loggingContext`, `providerContext`), `P1w` (`tasksPicked`, `tasks`, `entries`, `cardCollapsed`), `P20` (`task`, `state`, `completedAt`, `completionSeenAt`, `hiddenAt`); onboarding-sağlayıcı ve görev listesi şekilleri | `found` (alanlar); rol `inferred` |

Yalnızca tüketicide bulunan giyilebilir küme, [WA_CALL_SIGNALING.md](./WA_CALL_SIGNALING.md) içindeki Hera çağrı motoru notu ve [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) içindeki tethered/peripheral eşleştirmesi ile uyuşur.

### 5.3 Enum değerleri çoğunlukla geri kazanılmaz

| Olgu (2.27.2.2) | Tüketici | Business | Tier |
|---|---|---|---|
| Üretilen `.proto` içindeki enum bildirimleri | 256 | 256 | `found` |
| Yalnızca sentezlenmiş `<id>_UNSET = 0` taslağı olan bildirimler | 240 | 241 | `found` |
| Gerçek değerleri olan bildirimler | 16 (dosyada 389 değer) | 15 | `found` |
| 2.26.49.6'da aynısı | 15 değerli, 248 içinden 233 taslak | | `found` |

Research archive `NOTE.md` içindeki "256 enums resolved" rakamları bu nedenle değerli enum'ları değil, enum **bildirimlerini ve bağlantılarını** sayar. Çalışılmış örnek: `C0170D7k` (`CompanionEphemeralIdentity`, eşleştirme) alan 4 `enum Q32` olarak türlenmiştir ve proto `Q32_UNSET = 0` gösterir; `X/Q32` smali'si `XWING` sabit adını taşır ve [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) `XWING = 1` kaydeder. Taslak bir enum için değer almak üzere apktool smali'sindeki enum sınıfını okuyun (sabit string'ler artı kurucu ordinal/değer argümanları). Taslakların nedeni, research archive README'deki decompiler-bağlaşım notuyla uyuşur (jadx 1.5.6 protobuf enum'larını extractor'ın `NAME(value)` / `forNumber` ayrıştırıcısının okumadığı `new Enum("NAME", ord, number)` başlatıcıları olarak üretir), ancak bu mekanizmayı burada yeniden doğrulamadım: `inferred`.

Tüketici dosyasında değerli olan 16 enum arasında `ConnectType` vardır (`CELLULAR_UNKNOWN = 0`, `WIFI_UNKNOWN = 1`, `CELLULAR_EDGE = 100` ve devamı).

### 5.4 Hangi sınıflar gerçek ad taşır

`deobfuscate.py` yalnızca Cobalt'un WhatsApp-Web proto'suyla eşleştirebildiği sınıfları yeniden adlandırır ve büyük Android tarafı konteynerlerinin hiçbiri bunlar arasında değildir:

| Sınıf (2.27.2.2) | Rol | `name_map` içinde mi? |
|---|---|---|
| `C0260DAz` (119 alan) | üst düzey `Message` | hayır |
| `PXV` (96 alan) | `SyncActionValue` (app-state, [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md)) | hayır |
| `C0241DAd` (66 alan) | `Conversation` ([WA_GROUP_HISTORY.md](./WA_GROUP_HISTORY.md)) | hayır |
| `C0258DAx` | `MessageContextInfo` ([WA_MESSAGE_SECRETS.md](./WA_MESSAGE_SECRETS.md)) | hayır |
| `C0257DAw` (45 alan) | `BotMetadata` ([WA_META_AI.md](./WA_META_AI.md)) | hayır |
| `C1lg`, `C28Z` | Noise `ClientHello`, sertifika zinciri ayrıntıları ([WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md)) | hayır |

Orta sütundaki roller konu raporlarından gelir (alan kümesi ve çağrı noktalarına göre tanımlama, ilgili raporlar öyle diyorsa `inferred`), `name_map.json` dosyasından değil.

---

## 6. Build'ler arası fark

### 6.1 Yöntem

`diff_versions.py` bir sınıfı `(alan numarası, normalleştirilmiş tür, etiket)` kümesiyle tanımlar. Tür `re.sub(r'^(msg|enum):.*', r'\1', type)` ile normalleştirilir, böylece message ve enum referansları (dönen) sınıf id'lerini kaybeder. Her yeni sınıf için eşleştirme sırası: özdeş küme; aksi halde en az 0,6 ise en yüksek Jaccard benzerliğine sahip eski sınıf ("changed"); aksi halde eşleşmemiş. İsimler hiçbir şey kanıtlamaz, çünkü sınıf id'leri her build'de döner. Kanıt `found`'dır (statik), asla `tested` değildir.

### 6.2 Map-tutucu artefaktı

Normalleştirme map alanlarını **kapsamaz**: bir map alanının türü `map:<holder class id>` biçimindedir ve tutucu id'si diğer tüm id'ler gibi döner (örnek: `configOverrides`, 2.26.49.6'da `POb` üzerinde `map:Ptf`, 2.27.2.2'de `PY5` üzerinde `map:QGR`'dir; alan numaraları, adlar ve türler aynıdır). Map alanı olan her sınıf bu yüzden "identical" dışına düşer. Aynı algoritmayı normalleştirilmiş türlere `map` ekleyerek yeniden çalıştırdım (research archive `schema.json` dosyaları üzerinde kendi denetimim, `found`):

| | Tüketici, çıkarıldığı gibi | Tüketici, map normalleştirilmiş | Business, çıkarıldığı gibi | Business, map normalleştirilmiş |
|---|---|---|---|---|
| Identical | 1046 | **1067** | 924 | **945** |
| Changed (benzerlik >= 0,6) | 37 | **25** | 30 | **19** |
| Unmatched (yeni veya ağır değişmiş) | 16 | **7** | 15 | **5** |
| Eşi olmayan eski sınıflar | 12 | 2 | 11 | 1 |

37 changed satırının 12'si ve 16 unmatched satırının 9'u map-tutucu artefaktlarıdır (hepsi `configOverrides`, `messageKeys`, `parameters`, `subfield`, `localSettings`, `threads`/`guestThreads`, `extraFields`, `valueToCode`, `clientSecretMap` ve benzerleri). Research archive `NOTE.md` bunu extractor'ın normalleştirmesinde map'in anahtar/değer türünün değişmesi olarak ifade eder; `diff_versions.py` içinde görünen neden tutucu sınıf id'sidir. [WA_META_AI.md](./WA_META_AI.md) `configOverrides` eklemelerinin bir extractor artefaktı olduğunu zaten belirtir.

Kalan 25 changed satırının 23'ü alan ekler (bölüm 7). İkisi (`D6Y`, `D7G`) hiçbir şey eklemez: ilgisiz 4 alanlı bir eski sınıfın imza alt kümesi olan 3 alanlı sınıflardır (benzerlik 0,75), dolayısıyla "changed" satırı bir tesadüftür, kaldırılmış bir alan değildir.

### 6.3 Farkın göremedikleri

| Kör nokta | Etki |
|---|---|
| Numarası ve türü değişmeyen alan yeniden adlandırmaları | Identical olarak raporlanır |
| Bir tür içindeki tür değişikliği (`int32`'den `int64`'e, bir enum sınıfından diğerine) | Identical olarak raporlanır |
| Enum değer değişiklikleri | Bu araç tarafından farklanmaz; zaten yalnızca 16 enum'un değeri vardır (5.3) |
| Aynı şekle sahip başka bir sınıfla değiştirilen message sınıfı | Identical olarak raporlanır |
| Eşleşmiş bir sınıftaki kaldırılan alanlar | Yalnızca sınıf hâlâ 0,6 veya üzerinde eşleşiyorsa "removed" sütununda listelenir |

---

## 7. Konuya göre dikkate değer değişiklikler (2.26.49.6'dan 2.27.2.2'ye)

Önce tüketici id'leri, fark bir tane veriyorsa Business ikizi parantez içinde. Id'ler 2.27.2.2 id'leridir ve döner. Alan numaraları, adları ve türleri `found`'dır; amaç, bağlantılı rapor aksini söylemedikçe `inferred`'dır. Aşağıdaki gizlenmiş mesaj id'leri, belirtilmedikçe `name_map` içinde gerçek ad taşımaz.

| Konu | Sınıf id'si (Business) | Değişiklik | Rapor |
|---|---|---|---|
| App-state sync | `PXV` (`C0375F1n`), `SyncActionValue` | Yeni alanlar **103** `teeClusterAssignmentAction` (`PWE`), **104** `channelsFolderChatPreferenceAction`, **105** `labelScheduleAction` (`D9D`) | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md), [WA_CHANNELS_NEWSLETTERS.md](./WA_CHANNELS_NEWSLETTERS.md) |
| TEE cluster tier | `PWE` (`a28`) | Alan **3** `tier` (string) | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) |
| Label schedule | `D9D` (`F1J`), yeni olarak eşleşmemiş | 6 alan: `notificationScheduleEnabled` 1, `windows` 2 (`D7G`: `days`, `startMinutes`, `endMinutes`), `muteOutside` 3, `hideOutside` 4, `unmutedUntilMs` 5, `unhiddenUntilMs` 6 | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) |
| Channels migration | `C0171D7l` (`C0354F0s`) | Alan **4** `channelsFolder` (bool) | [WA_CHANNELS_NEWSLETTERS.md](./WA_CHANNELS_NEWSLETTERS.md) |
| Eşleştirme, post-kuantum | `C0170D7k` (`C0351F0p`) companion identity | Alan **4** `offeredSuite` (enum `Q32`, değer `XWING`) | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Eşleştirme, post-kuantum | `PWQ` (`C0352F0q`) primary identity | Alan **4** `handoffSkip` (bool) | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Eşleştirme, post-kuantum | `D6Y` ilk mesaj; `C0400PVd` (`Ui9`) eşleşmemiş | `D6Y`: `companionEphemeralIdentity` 1, `commitment` 2, `shortcakeMessage1` 3; `C0400PVd`: alanlar **16** `primaryEphemeralIdentity` ve **17** `shortcakeMessage2` (bytes), başka hiçbir şema sınıfı tarafından referanslanmaz | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Noise handshake | `C1lg` (`C1l6`) `ClientHello` | Alan **12** `serverAuthProfile` (enum) | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) |
| Noise certificate chain | `C28Z` (`C27j`) | Alanlar **6** `altKey` (bytes), **8** `certificateProfile` (enum, `ML_KEM_512` / `ML_DSA_44` / `ML_DSA_65` adlarıyla 7 değer, değerler geri kazanıldı) | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) |
| Meta AI / bot | `C0257DAw` (`C0172CTn`) `BotMetadata` | Alanlar **46** `responsePartMetadata`, **47** `promptTemplateMetadata`, **48** `streamPhase` (enum) | [WA_META_AI.md](./WA_META_AI.md) |
| Meta AI / bot | `D83` (`CRV`), `C0259DAy` alan 20 `requestWelcomeMessageMetadata` üzerinden erişilir | Alan **4** `activationVariant` (uint32) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / private processing isteği | `C0477PYc` (`C0461Ujp`) TEE chat isteği | Alan **20** `agentStateRootKey` (bytes) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / private processing yanıtı | `C0479PYe` (`C0463Ujr`) ortak yanıt metadata'sı | Alanlar **9** `admissionRefusalReason`, **10** `agentStateRootStatus` (enum'lar) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / private processing | `C0488PYn` (`C0471Ujz`) | Alan **22** `senderDeviceId` (uint32) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / private processing | `PYU` (`C0453Ujh`), `C0489PYo` zarfının 19. istek üyesi | 3 alandan (`userJid`, `labyrinthReadBundle`, `userRootKey`, eski `SaG`) 6'ya çıktı: yeni **4** `identityToken`, **5** `agentStateRootEnrollment`, **7** `indexStatus` | başka yerde ele alınmadı; yalnızca alan adları |
| TEE / private processing | `C0557Xvz` (`a31`), `PY4` tarafından `indexStatus` olarak referanslanır | 20 alanlı index durumu: `status` enum, `nowMs`, `indexExists`, `indexStartedMs`, `messagesIndexed`, `newestMessageMs`, `oldestMessageMs`, `chatsTotal`, `chatsComplete`, `chatsAtOldest`, `chatsBackfilling`, `chatsNotStarted`, `chatsStopped`, `chatsWithGap`, ... (Business kopyası alan 1'i `field1` olarak adlandırır) | başka yerde ele alınmadı; yalnızca alan adları |
| Mesajlar / geçmiş | `C0241DAd` (`C0374F1m`) `Conversation` | Alan **70** `unreadReplyToMyMessageCount` (uint32) | [WA_GROUP_HISTORY.md](./WA_GROUP_HISTORY.md) |
| Mesajlar | `PXT` (`C0440Uiu`) 36 alanlı mesaj kaydı | Alanlar **35** `albumId` (bytes), **36** `albumIndex`, **37** `albumCount` (uint32) | başka yerde ele alınmadı |
| Zamanlanmış status | `V7E` (`KOL`), yeni olarak eşleşmemiş | 7 alan (`content` `Message` konteyneridir, `audience`, `recipientLid`, `payloadVersion`, `statusMentions`, `pairedContent`, `linkPreviewFavicon`); zamanlanmış status gönderilerinin yerel diskteki payload'ı, stanza payload'ı değil | [WA_MESSAGE_STANZA_EXTENSIONS.md](./WA_MESSAGE_STANZA_EXTENSIONS.md) |
| Tethered peripheral yanıtları | `PXH` (`C0480a2i`) | Alan **12** `phoneOffline` (bool) | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Giyilebilir host (yalnızca tüketici) | `Call`, `DAM`, `DAB`, `D6I`, `D9N` | `Call` **19** / **20** ve `DAM` **16** / **17** `hfpGatewayMac` / `hfpCompanionMac` (bytes); `DAB` **14** `calleeIdType` (enum); `D6I` **3** `predefinedCallId`; `D9N` **7** `hostRestoresCamera` | [WA_CALL_SIGNALING.md](./WA_CALL_SIGNALING.md) |
| Giyilebilir / peripheral host | `PWM` eşleşmemiş; `PW4`; `C0448PWz` (`C0429Uij`); `C0415PVs` eşleşmemiş | `PWM`: `contacts`, `hasMore`, `appliedSortOrder`, `contactIdFormat`; `PW4` alan **3** `sortOrder` (enum); `C0448PWz` alan **7** `isGroup`; `C0415PVs`: `threadId`, oneof result (`PXL` veya enum) | başka yerde ele alınmadı |
| Coexistence / agent edit | `C28Y` (`C27i`) | Alan **6** `sentByAgentPairingId` (string) | başka yerde ele alınmadı |
| Enum eklemeleri (değer kümeleri) | 25 değerli `AssociationType` (`C1Dg`) | + `AVIF_IMAGE_DUAL_UPLOAD = 26` | başka yerde ele alınmadı |
| Enum eklemeleri (değer kümeleri) | 45 değerli platform enum'u (`C1bP`, companion `PlatformType` şeklinde) | + `WAIL_ALEXA = 42`, `WAIL_WAI = 43`, `WAIL_WINDOWS = 44` | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Enum eklemeleri (değer kümeleri) | 7 değerli `C1lo` (certificate profile) | `CERTIFICATE_PROFILE_UNSPECIFIED`, `XED25519_X25519`, `P_384_X25519_ML_KEM_512`, `RSA_3072_X25519_ML_KEM_512`, `XED25519_ML_DSA_44_X25519_ML_KEM_512`, `XED25519_ML_DSA_65_X25519_ML_KEM_512`, `XED25519_X25519_ML_KEM_512`; değerli 2.26.49.6 karşılığı yok | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) |

Enum satırları, değerli 16 enum'un kendi değer-adı-kümesi karşılaştırmamdan gelir (en iyi eski enum'a karşı Jaccard 0,96, 0,93 ve 0,00); diğer tüm enum değişiklikleri görünmezdir (5.3). Business, Business id'si verilen sınıflarda aynı map dışı değişiklikleri gösterir; id'si olmayan satırların (`Call`, `DAM`, `DAB`, `D6I`, `D9N`, `PWM`, `PW4`, `C0415PVs`) değişmiş bir Business ikizi yoktur, bu da bölüm 5.2'deki yalnızca tüketiciye ait giyilebilir blokla uyuşur (`D6Y` ve `D7G`'nin, farkın ad eşleştirmesi olmadan listelediği Business ikizleri vardır, burada atanmadı).

---

## 8. name_map.json kullanımı

### 8.1 Yapı

`name_map.json` üç anahtara sahiptir: `message_map` (`{obfuscatedId: realName}`), `enum_map` (enum'lar için aynısı) ve `detail` (`{obfuscatedId: {real, qualified, method}}`). Anahtar, extractor'ın gösterdiği id'dir; jadx'in okunabilir bıraktığı id'ler de dahildir (`EngineState`, `Device`, `Call`).

| İstatistik (2.27.2.2) | Tüketici | Business |
|---|---|---|
| Mesaj girdileri / farklı gerçek adlar | 459 / 399 | 449 / 398 |
| Enum girdileri / farklı gerçek adlar | 150 / 139 | 150 / 139 |
| Eşleştirme yöntemi (mesajlar) `field-names` / `structural` / `combined` | 349 / 102 / 8 | 349 / 92 / 8 |
| Birden fazla sınıfa atanan gerçek adlar (ad / sınıf) | 38 / 98 | 35 / 86 |
| Eşlenmiş mesaj sınıflarındaki alanlar | 5255'in 1583'ü (%30) | 4728'in 1559'u (%33) |

Yöntem anlamı (research archive README): `field-names`, Cobalt'un gerçek adlı proto'suna karşı tam alan-adı imza eşleşmesidir; `combined` yapısal parmak izini ekler; `structural` yalnızca `(number, type category, label)` (mesajlar) veya en az 0,6 değer-adı Jaccard'ıdır (enum'lar).

### 8.2 Tarifler

```bash
# real name of an obfuscated message id
jq -r '.message_map["C0170D7k"]' Tools/proto-extractor/research/2.27.2.2/name_map.json
# how it was matched
jq '.detail["PWR"]' .../name_map.json
# every id that claims a given real name (check for ambiguity)
jq -r '.message_map | to_entries[] | select(.value=="ADVSignedDeviceIdentity") | .key' .../name_map.json
```

Yeni bir build'de bir id'yi ada göre değil şekle göre çözün: eski sınıfın alan kümesini `(number, name, type kind)` eski `schema.json` dosyasından alın ve yeni `schema.json` içinde aynı kümeye sahip sınıfı arayın; `diff_versions.py` bunu büyük ölçekte yapar. Sınıf adları asla taşınmaz.

### 8.3 Tuzaklar

| Tuzak | Kanıt | Kural |
|---|---|---|
| Birkaç sınıfta tek gerçek ad | `URLMetadata` 7 tüketici sınıfında (hepsi 1 alanlı, çoğunlukla `structural`); `ADVSignedDeviceIdentity` 4 sınıfta (`PWR`, `PWO`, `XvX`, `PWF`); `MusicUserIdAction` `C0411PVo`, `V7C`, `C0469PXu` üzerinde (`musicUserId/musicUserIdMap`, `featureName/valueToCode`, `name/extraFields` alan kümeleri, açıkça farklı roller) | Gerçek ad başına en fazla bir sınıf doğrudur. `method` `field-names` olmadıkça ve sınıfın birkaç ayırt edici adı olmadıkça küçük sınıflardaki adları eşleşme değil `unknown` sayın |
| Sahte yapısal eşleşme | `EngineState`, jadx okunabilir `EngineState` adını korumasına rağmen `UnCountedAssociatedMessageListWithMessageBytes`'a eşlenir | Extractor bir ad korumuşsa okunabilir sınıf adını tercih edin |
| Cobalt vintage'ı | Referans, Cobalt'tan (MIT) alınmış bir WhatsApp-Web proto'sudur; Android, Web'den yaklaşık %40 daha fazla iç mesaj taşır (README, 2.26.36.1) ve en büyük Android konteynerleri eşlenmemiştir (5.4) | Eksik ad "referansta yok" demektir, "mevcut değil" demek değildir |
| Adlar sürüm değildir | Gerçek adlar build'ler arasında sabittir, id'ler değildir | Id'leri sürüm etiketiyle birlikte alıntılayın, eski bir id'yi asla güncel diye vermeyin |

---

## 9. Yeniden üretme ve yeniden denetleme

| Görev | Nasıl |
|---|---|
| Bir build'i yeniden çıkar | `extract_from_smali.sh <apktool_dir> <out_dir> [jadx]` (`jadx` ve `protoc` gerekir); 2.27.2.2 girdileri: `WA-APK-BETA/2.27.2.2/apktool-base` ve `2.27.2.2-business/apktool-base` |
| İki build'i farkla | `python3 diff_versions.py OLD/schema.json NEW/schema.json out.md OLD NEW`; map-tutucu düzeltmesi için normalleştirme regex'ine `map` ekle (6.2) |
| Sınıf sayısını denetle | `grep -rlE 'newMessageInfo\|RawMessageInfo' <apktool_dir> --include=*.smali`, kütüphane yolları hariç (bu raporun 5.4'ü: 1102 ve 971) |
| Bir enum'un değerlerini oku | Alanın `enum:<id>` değerinin adını verdiği enum smali'sini aç, sabit string'leri ve ordinal'leri oku (5.3) |
| Doğrula | `protoc --proto_path=<dir> --descriptor_set_out=/dev/null <file>` |

2.27.2.2 için research archive araştırma dizinleri `Tools/proto-extractor/research/2.27.2.2/` (tüketici) ve `.../2.27.2.2-business/` (Business)'tır. `NOTE.md` ve `diff-from-2.26.49.6.md` tüketici dizinindedir, `diff-from-2.26.49.5-business.md` Business dizinindedir. 2.26.48.10'a kadar olan dizinler tam jadx çalıştırmalarından gelir ve eksiktir (2.2).

---

## 10. İndirmeler

Her iki dosya da bu projenin kendi yeniden oluşturmasıdır, **Meta dosyası değildir ve resmi bir şema değildir**. Her biri bunu belirten bir başlık yorumuyla başlar. Bunlar, research archive'in 2.27.2.2 için `whatsapp-deobfuscated.proto` dosyasının başına bu başlığın eklenmiş halidir; `protoc` ikisini de kabul eder.

| Dosya | Build | Mesajlar / enum'lar | Satırlar |
|---|---|---|---|
| [whatsapp-2.27.2.2.proto](/downloads/proto/whatsapp-2.27.2.2.proto) | tüketici `com.whatsapp` | 1102 / 256 | 9.910 |
| [whatsapp-2.27.2.2-business.proto](/downloads/proto/whatsapp-2.27.2.2-business.proto) | Business `com.whatsapp.w4b` | 971 / 256 | 8.979 |

Okurken beklenmesi gerekenler:

| Öğe | Okuma kuralı |
|---|---|
| `C0260DAz` gibi tür id'leri | Gizlenmiş 2.27.2.2 sınıf id'leri, yalnızca bu build için geçerli |
| Yeniden adlandırılmış türler | `inferred` (bölüm 8); kopyaları doğrulayın |
| `fieldN` ve `<group>__<number>` adları | Yer tutucular, WhatsApp adı değil (3.4) |
| `<id>_UNSET = 0` enum'ları | Değersiz taslaklar (5.3) |
| `int32 /* open enum */` | Açık enum, sınıf bilinmiyor (3.4) |
| `syntax = "proto2"` | Presence ve etiketler build'den okunduğu gibi |

---

## 11. Notlar / sınırlar

Tüm analiz statiktir (apktool smali, seçili smali üzerinde jadx, research archive'in extractor çıktısı). Hiçbir şey canlı bir sunucuya karşı test edilmedi, hiçbir trafik yakalanmadı ve bu rapordaki hiçbir alan `tested` değildir; istemcinin belirli bir yeni alanı okuyup yazmadığı bu sayfanın dışındadır ve bilindiği yerde bağlantılı konu raporlarında belirtilmiştir.

Burada yeniden doğrulanmayanlar: çıkarmanın kendisi (`extract_from_smali.sh`'yi yeniden çalıştırmadım); sınıfları, alanları, etiketleri, enum'ları ve name-map istatistiklerini research archive çıktı dosyalarından yeniden saydım, smali sınıf sayılarını yeniden grep'ledim (5.4), fark algoritmasını map normalleştirmesiyle yeniden çalıştırdım (6.2) ve enum değer kümesi ile tüketici-Business karşılaştırmalarını yeniden hesapladım.

| # | Bilinmeyen veya doğrulanmamış öğe | Tier |
|---|---|---|
| 1 | Tam bir jadx çalıştırmasının neden yaklaşık 1075 protobuf sınıfından yaklaşık 390'ını düşürdüğü (ve betik yorumunun neden yaklaşık 1130 dediği) | `unknown` |
| 2 | 240 değersiz enum taslağının arkasındaki mekanizma; jadx enum-üretimi açıklaması research archive README'den gelir ve yeniden doğrulanmadı | `inferred` |
| 3 | 132 tüketici / 47 Business açık-enum alanının somut enum sınıfları | `unknown` |
| 4 | 83 / 84 `fieldN` yuvasının ve tüm oneof üyelerinin (`<group>__<number>`) gerçek adları | `unknown` |
| 5 | `name_map`'in birkaç sınıfa verdiği bir gerçek adın hangi sınıfa ait olduğu (tüketicide 38 ad) | `unknown` |
| 6 | Eşlenmemiş büyük konteynerlerin (`C0260DAz`, `PXV`, `C0241DAd`, `C0258DAx`, `C0257DAw`) gerçek adları: konu raporlarından alınmıştır, `name_map`'ten değil | `inferred` |
| 7 | Alınmış Cobalt referans proto'sunun vintage'ı | `unknown` |
| 8 | Map normalleştirilmiş farkın eşsiz bıraktığı 2 eski tüketici ve 1 eski Business sınıfı incelenmedi | `unknown` |
| 9 | Doğrudan `RawMessageInfo` kurucuları: 4 ve 8 nokta bulundu, 2.26.49.6 için 12 sınıf adı geçti; uzlaştırılmadı | `unknown` |
| 10 | `0x80` bitinin ve extractor'ın yok saydığı diğer tür-kelimesi bayraklarının anlamı (yalnızca `0x3F`, `0x1000` ve 51..101 oneof aralığı çözülür) | `unknown` |
| 11 | Eşleşmemiş veya yeni sınıfların amacı: `PYU`, `C0557Xvz`, `PWM`, `C0415PVs`, `C0400PVd`, `PXT` album alanları, `C28Y` agent pairing id (alan adları `found`, roller inferred veya açık) | `inferred` / `unknown` |
| 12 | `D6Y`'nin yeni mi yoksa yeniden yapılandırılmış mı olduğu: o şekilde 2.26.49.6 sınıfı yok, eski şekil bilinmiyor | `unknown` |
| 13 | Build'ler arasındaki alan yeniden adlandırmaları, aynı türde tür değişiklikleri ve enum değer değişiklikleri (farka görünmez, 6.3) | `unknown` |
| 14 | 2.26.38.10 ile 2.26.48.10 arasındaki araştırma dizinleri: smali yoluyla yeniden çıkarılsalar değişir miydi; yerelde eski APK veya decompile yok | `unknown` |
| 15 | Üç yalnızca-Business sınıfının ötesindeki Business'a özgü değişiklikler (5.2): Business farkı tüketiciyle aynı map dışı değişiklikleri gösterir, diğer farklılıklar incelenmedi | `unknown` |

Sürüm kuralları: sayılar ve değişiklikler 2.27.2.2'nin 2.26.49.6 (tüketici) ve 2.26.49.5 (Business) ile karşılaştırmasıdır; bölüm 7'deki gizlenmiş id'ler 2.27.2.2 id'leridir ve research archive fark dosyalarındaki "old" id'ler 2.26.49.6 / 2.26.49.5 id'leridir. `Q32` ve `XWING`, 2.27.2.2'de [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) ile çapraz doğrulanan eşleştirme enum'udur.
