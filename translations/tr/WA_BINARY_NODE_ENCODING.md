<!-- src-sha1: 8ae340d2c370ca8ac37de305e65b42a783c1f775 -->
# WhatsApp İkili Node Kodlaması — Full RE Report
**Sürüm:** 2.27.2.2 (baseline 2.26.36.1; 2.26.45.10, 2.26.47.6, 2.26.48.10, 2.26.49.6'da yeniden doğrulandı; etiketlenen yerler dışında wire formatı değişmedi) | **Tarih:** 2026-12-31
**Kapsam:** Transportun altındaki ikili-XMPP stanza codec'i: frame flags byte'ı, tag-byte tablosu, node (`LIST`) düzeni, string sıkıştırma merdiveni, JID kodlaması (JID_INTEROP/AD_JID/JID_PAIR), token dictionary v3, build'ler arasında obfuscate edilmiş sınıf eşlemesi, Cobalt (Web/Desktop) ile Android farkları

---

## 1. Genel Bakış

Bu, [`chatd` Noise transport'u](WA_NOISE_TRANSPORT.md)'nun doğrudan altındaki wire katmanıdır: bir transport frame'inin payload olarak taşıdığı, ve [USync](WA_USYNC.md) ile diğer her IQ/stanza namespace'inin nihayetinde serileştirildiği/ayrıştırıldığı byte dizisi. Transport (framing/şifreleme, bkz. `WA_NOISE_TRANSPORT.md`) değildir ve `<enc>` blob'ları içinde taşınan protobuf gövdeleri de değildir — bu codec yalnızca bir stanza ağacını (tag adı, öznitelik haritası, içerik) kompakt baytlara dönüştürür ve geri çözer.

WhatsApp Android'in statik RE'si, WhatsApp Web/Desktop istemcisinin bir Java yeniden uygulaması olan **Cobalt**'a (`stanza.binary` paketi: `StanzaTags`/`StanzaTokens`/`StanzaWriter`/`StanzaReader`/`StanzaSizer`/`StanzaPackedFormat`) karşı çapraz referanslanmıştır. Cobalt Web/Desktop'ı hedefler; bu rapor Android APK'sıdır. Tag byte'ları, sıkıştırma merdiveni, JID şekilleri, node düzeni ve token dictionary **found**'dur (sınıflar altta belirtilmiştir) ve bağımsız Android build'leri arasında yeniden doğrulanmıştır; tag byte'ları, node düzeni, frame flags ve dictionary sürümü 2.27.2.2'ye kadar değişmemiştir, ancak ~42 üzerindeki single-byte token ordinal'leri 2.26.48.10'da kaydı ve JID_INTEROP/nibble/outbound-DEFLATE ayrıntıları değişti (satır içinde etiketli, §2/§5/§6/§7). 2.27.2.2'de yeniden doğrulandı (consumer ağacı, smali okuması; Business ağacı okunmadı, hiçbir şey **tested** değil). Hiçbir anahtar, token, JID veya dictionary içeriği tam olarak yeniden üretilmemiştir (tam diziler için research archive'deki `info.md` ham spec referansına bakın).

### 1.1 Temel bileşenler

| Rol | 2.26.36.1 sınıfı | 2.26.45.10 sınıfı | 2.26.47.6 sınıfı | 2.27.2.2 sınıfı | Cobalt karşılığı |
|---|---|---|---|---|---|
| Decoder (byte'lar → ağaç) | `C261810k` | `LX/14D` | `LX/12t` | `X/15j` (`smali/`) (2.27.2.2) | `StanzaReader` |
| Encoder (ağaç → byte'lar) | `C40841lI` | `LX/1rw` | `LX/1m8` | `X/1nE` (`smali_classes2/`) (2.27.2.2) | `StanzaWriter` |
| Token dictionary tabloları | `AbstractC41321m4` | `LX/1sj` | `LX/1mv` | `X/1o7` (`smali_classes2/`) (2.27.2.2) | `StanzaTokens` |
| Ters-arama token haritası | `C41311m3` (girdiler `C41451mH`) | yeniden bulunamadı (`unknown`) | yeniden bulunamadı (`unknown`) | singleton holder `X/1o6` (statik `A00` haritası, null-guard string'i `"tokenReverseLookup"`), girdi `X/1oh` (2.27.2.2) | `StanzaTokens` hash index'i |
| Intro/handshake header'ı (dictionary sürümünü taşır) | `C40361kE` (`.A04`) | yeniden bulunamadı (`unknown`) | yeniden bulunamadı (`unknown`) | `X/1jx` (`.A04()`) (2.27.2.2) | n/a (transport) |
| Çözülmüş node / öznitelik türü | `C0PF` / `C0PD` | bu geçişte yeniden bulunamadı | bu geçişte yeniden bulunamadı | yeniden bulunamadı (`unknown`) | `Stanza` / `StanzaAttribute` |
| Decoder arayüzü | n/a kayıtlı değil | `LX/14C` | `LX/12s` | yeniden bulunamadı (`unknown`) | n/a |
| Decoder yer tutucu/alan taşıyıcısı | n/a kayıtlı değil | `LX/14B` | `LX/12q` | yeniden bulunamadı (`unknown`) | n/a |

Tüm roller, listelenen her sürümde smali/jadx okumasıyla **found**'dur, `unknown`/"yeniden bulunamadı" olarak işaretli satırlar hariç (wire formatını doğrulamak için gerekli değil, açık bırakıldı). Ara build'ler (2.26.48.10: decoder `X/C11H`, encoder `X/C39201o8`, dictionary `X/AbstractC39681ov`; 2.26.49.6: dictionary `X/1mY`, codec `X/14Y`) burada sütun değildir. Ters-arama holder'ı ve intro-header sınıfı 2.26.48.10/2.27.2.2'de yeniden bulundu (**found**); 2.26.48.10 satır içi holder'ı `C39671ou`/`C39761p5` bir yapısal değişiklik iddiası değildir, R8 her build'de yeniden adlandırır (**inferred**). `X/1oh` için `isDouble`/`dictTag`/`index` girdi-alanı etiketleri, alan kullanımının **inferred** bir okumasıdır.

---

## 2. Frame flags byte'ı (`found`)

Her encode edilmiş stanza'nın önünde, yukarıdaki decoder/encoder tarafından okunan/yazılan 1 byte'lık bir flags header'ı bulunur:

| Bit mask | Anlam | Kanıt |
|---|---|---|
| **`& 2`** | Payload DEFLATE ile sıkıştırılmıştır. Ayarlandığında decoder inflate eder (inflate etmeden önce flags byte'ını `InflaterInputStream` ile yeniden öne ekleyerek). | Decoder inflate dalı; Cobalt'ın `StanzaReader.COMPRESSION_FLAG = 2` ile eşleşir |
| **`& 1`** | Fragmentation flag'i. Ayarlandığında decoder `"server to client stanza fragmentation not supported"` hatasını fırlatır. | Aynı literal string, kontrol edilen tüm sürümlerde decoder sınıfında birebir mevcuttur (2.26.36.1 `C261810k`, 2.26.45.10 `LX/14D`, 2.26.47.6 `LX/12t`, 2.26.48.10 `C11H`, 2.27.2.2 `X/15j`, burada iki kez geçer; `X/15j.Bko` önce `& 2`, sonra `& 1` test eder) |

Varsayılan outbound yol bu byte için `0x00` yazar — sıkıştırma **varsayılan olarak yalnızca inbound'dur**. Cobalt'ın `writeByte(0)` flags emisyonuyla eşleşir. (2.27.2.2'de değişti: writer'ın `DeflaterOutputStream`'i hiç kullanmadığı yönündeki önceki iddia 2.26.48.10'dan itibaren yanlıştır; encoder'ın flag ile kapılanmış bir outbound DEFLATE yolu vardır: `X/1nE.DEg(node)`, `DEh(node, 1)` çağırır ve `DEh` `flags & 2` test eder, ayarlıysa 1 byte'lık `0x02` header ile bir `DeflaterOutputStream` gövdesi yazar, aksi halde `0` yazar — **found**; herhangi bir çağıranın flag'i ayarlı geçirip geçirmediği belirlenmedi, `unknown`.)

---

## 3. Tag byte'ları (`found`)

Her encode edilmiş değerin baştaki byte'ı onun şeklini seçer. Çok-byte'lı integer'lar **big-endian**'dır. Kontrol edilen tüm build'lerde (2.26.36.1'den 2.27.2.2'ye) aynı doğrulanan byte değerleri (hex, doğrudan smali'den okunduğu gibi): `0xf4`/`0xf7`/`0xf8`/`0xf9`/`0xfa`/`0xfb`/`0xfc`/`0xfd`/`0xfe`/`0xff`, ve `DICTIONARY_0..3` aralığının başlangıcı olarak `0xec` (2.27.2.2: `X/15j` içinde decoder `packed-switch` `0xec..0xef` ve `0xfa..0xff`; `X/15j` veya `X/1nE` içinde `0xf5`/`0xf6` sabiti yok).

| Byte (dec / hex) | Ad | Gövde | Notlar |
|---|---|---|---|
| **0** / `0x00` | LIST_EMPTY / yok / stream-end | (yok) | Reader, 0'da boş döner; writer düz bir `0` yazar |
| **1..235** | SINGLE_BYTE_TOKEN | — | Byte'ın kendisi single-byte token tablosuna giden index'tir; tüm string bir byte içinde |
| **236** / `0xec` | DICTIONARY_0 | dict tablo slot 0'a giden `index:u8` | 4 slot'lu dictionary tag aralığının başlangıcı |
| **237** | DICTIONARY_1 | dict tablo slot 1'e giden `index:u8` | |
| **238** | DICTIONARY_2 | dict tablo slot 2'ye giden `index:u8` | |
| **239** | DICTIONARY_3 | dict tablo slot 3'e giden `index:u8` | |
| **244** / `0xf4` | JID_INTEROP | `(user:str, device:u16, integrator:u16, domain:u8=0)` | Bkz. §6 |
| **247** / `0xf7` | AD_JID (multi-device JID) | `(domain:u8, device:u8, user:str)` | Bkz. §6 |
| **248** / `0xf8` | LIST_8 | `count:u8` | |
| **249** / `0xf9` | LIST_16 | `count:u16` (BE) | |
| **250** / `0xfa` | JID_PAIR | `(user:str \| 0x00, server:str)` | Bkz. §6 |
| **251** / `0xfb` | HEX_8 | `(lenAndOddBit:u8, payload)`, nibble'lar `[0-9A-F]` | |
| **252** / `0xfc` | BINARY_8 | `(len:u8, payload)` | |
| **253** / `0xfd` | BINARY_20 | `(len:u20, 3 byte içinde, payload)` | |
| **254** / `0xfe` | BINARY_32 | `(len:u32, payload)` | |
| **255** / `0xff` | NIBBLE_8 | `(lenAndOddBit:u8, payload)`, nibble'lar `[0-9]` + `-`/`.` | |

Decoder, yukarıdaki şekillerden biri olmayan `>= 240` değerine sahip herhangi bir baştaki byte'ı reddeder.

---

## 4. Node (stanza) düzeni (`found`)

Bir node, `LIST(size)`, ardından `description`, ardından öznitelikler, ardından isteğe bağlı content'tir.

```
listSize    = readListSize(read())          // 0, or 248 -> u8, or 249 -> u16
tag         = read(); if tag == 2 -> null    // stream-end marker
description = readString(tag)
attrCount   = ((listSize - 2) + (listSize % 2)) / 2
for each attr: key = readString(read()); value = readAttrValue(read())
if listSize % 2 == 1 -> node has no content (odd size)
else content tag = read():
   0 | 248 | 249   -> child-node list
   252 | 253 | 254  -> binary blob (u8 / u20 / u32 length)
   255 | 251        -> packed nibble / hex string
   else              -> readString(tag)   (token / dict / utf8)
```

`size` slot hesabı: **1** (description) + öznitelik başına **2** (key + value) + isteğe bağlı content için **1** slot. **Tek** (odd) bir `size`, node'un content'i olmadığı anlamına gelir. Encoder bu yapıyı birebir yansıtır; öznitelik ekleme sırası bir `LinkedHashMap` ile korunur.

---

## 5. String sıkıştırma merdiveni (`found`)

Her description, öznitelik key'i, öznitelik value'su ve metin content'i, sırayla şu adımlardan geçer:

| Adım | Kural | Sonuç |
|---|---|---|
| 1 | Single-byte ters token haritasında tam eşleşme | 1 byte (index, `1..235`) |
| 2 | 4 double-byte dictionary'den birinde tam eşleşme | 2 byte (tag `236..239` + index) |
| 3 | Slot bir JID'e izin veriyor ve string biri olarak ayrıştırılıyor | Bir JID tag'i olarak encode edilir (§6) |
| 4 | UTF-8 uzunluğu `< 128` ve paketlenebilir: her karakter `[0-9]`/`-`/`.` (2.26.48.10'da değişti, 2.27.2.2'de doğrulandı: ayrıca `:`, nibble `12` olarak paketlenir) | NIBBLE_8 (`255`) |
| 4b | UTF-8 uzunluğu `< 128`, nibble ile paketlenemez, her karakter `[0-9A-F]` (büyük harf) | HEX_8 (`251`) |
| 5 | Aksi halde: length-prefixed UTF-8 | BINARY_8 (`252`, `<256`), BINARY_20 (`253`, `<1 MiB`), BINARY_32 (`254`, diğer) |

Paketlenmiş string'ler (NIBBLE_8/HEX_8), byte başına iki karakter saklar, önce yüksek nibble. Length byte'ının yüksek biti (`0x80`), tek sayıda karakteri işaretler, dolayısıyla `nibbleCount = byteCount*2 - oddBit`. Nibble alfabesi (yazma tarafı): `0-9`, `- = 10`, `. = 11`, `: = 12` (`:`=12 yazma durumu 2.26.48.10'da yenidir, 2.27.2.2'de `X/1nE.A06` `packed-switch 0x2d..0x3a`; önceki build'ler yalnızca `10`/`11` yayıyordu). Hex alfabesi: `0-9`, `A-F = 10..15` (yalnızca büyük harf). Tek-sayı biti: `(len & 1) << 7 | byteCount` (2.27.2.2, `X/1nE.A06`). Liste boyutları: `0` -> `0x00`, `<256` -> `0xf8`, `<65536` -> `0xf9`, aksi halde `"list too long; count="` hatası; binary eşikleri `<256` / `<0x100000` / diğer (**found**, 2.27.2.2 `X/1nE.A04`/`A06`).

---

## 6. JID kodlaması (`found`)

```
interop JID             -> 244, user(str), device(u16), integrator(u16), 0x00
interop group JID       -> 244, user(str), 0x0000, 0x0000, 0x02         (new in 2.26.48.10, confirmed 2.27.2.2)
agent>0 || device>0      -> 247, domainByte(u8), device(u8), user(str)     (AD_JID)
otherwise                 -> 250, (user(str) | 0x00 if empty), server(str)   (JID_PAIR)
```

### 6.1 AD_JID domain byte'ı (mask)

| Bit / değer | Anlam |
|---|---|
| `& 1` | LID adres alanını seçer |
| `& 128` | hosted-business adres alanını seçer |
| `0` | `s.whatsapp.net` |
| `1` | `lid` |
| `128` | `hosted` |
| `129` | `hosted.lid` |

Cobalt'ın `DOMAIN_WHATSAPP/LID/HOSTED/HOSTED_LID` sabitleriyle eşleşir. 2.27.2.2: decoder `X/15j.A02` `& 1` ve `& 0x80` test eder; encoder hosted için `0x80` yazar (`X/1nE.A00`) (**found**). 2.27.2.2'de yeni gözlem (**found**; 49.6'ya göre yeni olup olmadığı `unknown`): `X/15j.A02`, device id `0x63` (99) değerini hosted flag'iyle karşılaştırır ve uyuşmazlıkta `"Hosted flag mismatch on jid; user="` / `"invalid-hosted-flag"` loglar, sonra devam eder.

### 6.2 JID_INTEROP (`244`)

`"{integrator}-{user}:{device}@interop"` olarak yeniden birleştirilir. (2.26.48.10'da değişti, 2.27.2.2'de doğrulandı: sondaki domain byte'ı düz bir interop JID için `0x00` **veya** bir interop-group JID için `0x02`dir; ikincisi `interop.g.us` olarak decode edilir ve device 0 ile integrator 0 gerektirir, aksi halde `"invalid interop group jid, invalid device or integrator ID, device="`; başka herhangi bir byte `"invalid domain received for JID_INTEROP tuple: "` hatasını fırlatır (`X/15j.A03`, **found**). Önceki metin yalnızca `0x00`'a izin veriyordu.)

---

## 7. Token dictionary — sürüm 3 (`found`)

Token tabloları (single-byte `A00` eşdeğeri, 236 giriş, index-0 ayrılmış; double-byte `A01` eşdeğeri, `String[4][256]`), kontrol edilen tüm build'lerde **v3** dictionary'dir (2.27.2.2: `X/1o7.<clinit>` `0xec` = 236 single-byte slot ayırır, index 0 null, `A01` = 4 × 256, 0 null; **found**). Sürüm, transport intro header'ının 4. byte'ı olarak taşınır:

| Varyant | Byte'lar | Dictionary-sürüm byte'ı |
|---|---|---|
| Multi-device / web | `"WA" 0x06 0x03` | `0x03` (2.27.2.2: `X/1jx.A04()` `0x57,0x41,0x06,0x03` oluşturur, **found**) |
| Mobil | `"WA" 0x05 0x03` | `0x03` (2.26.36.1'den sonraki hiçbir build'de bulunamadı, `unknown`) |

Cobalt'ın `StanzaTokens.DICTIONARY_VERSION = 3` değeriyle eşleşir; "4. byte = dictionary sürümü" adlandırması değerden **inferred**'dir. APK tabloları, 2.26.36.1'de sırayla Cobalt'ın v3 dizileriyle spot-check olarak byte-identical'dı (Cobalt, APK'nın index 0'da `null` kullandığı yerde `""` kullanır). (2.26.48.10'da değişti, 2.27.2.2'de aynı ordinal'ler: bu eşitlik artık tablonun tamamı için geçerli değil: `<=41` index'leri sabit, ancak ~index 42 üzerindeki token'lar kaydı; probe token'ların ötesinde Cobalt v3 ile ve 49.6/48.10 ile eşitlik **unknown**, Cobalt kaynağı yeniden kontrol edilmedi.) Temsili single-byte token'lar (index = değer), 2.27.2.2 (bir `<clinit>` const-string/aput simülatörüyle hesaplandı, **found**): sabit: `1=xmlstreamstart`, `2=xmlstreamend`, `3=s.whatsapp.net`, `4=type`, `5=participant`, `6=from`, `7=receipt`, `8=id`, `9=notification`, `22=xmlns`, `25=iq`, `29=enc`, `41=get`, `42=read`; 2.26.36.1'e göre kaymış: `50=skmsg`, `83=pkmsg` (eskiden 80), `86=ping` (eskiden 84), `87=w:p` (eskiden 85), `100=call` (eskiden 98), `121=usync` (eskiden 123); `118=lid` (burada daha önce listelenmemişti). Tam 236 + 4×256 diziler burada yeniden üretilmemiştir (bkz. research archive ham spec).

2.26.45.10/2.26.47.6'daki dictionary-version byte'ı yeniden doğrulanmadı (intro-header sınıfı o zaman yeniden bulunamadı); 2.26.48.10'da (`C38691mt.A04()`, `{87,65,6,3}` döndürür) ve 2.27.2.2'de (`X/1jx`) yeniden bulundu.

---

## 8. Build'ler arası doğrulama (`found`)

Beş statik-RE geçişi (2.26.36.1, 2.26.45.10, 2.26.47.6 aşağıda; 2.26.48.10, 2.26.49.6, 2.27.2.2 sonradan eklendi, son üç satıra bakın), her biri bir apktool decode'una karşı doğrudan bir smali/jadx okumasıdır (repo'nun güvenlik kuralına göre full-APK jadx çalıştırması yok):

| Build | Yöntem | Sonuç |
|---|---|---|
| 2.26.36.1 | jadx `java_src/` full read | Baseline türetme: yukarıdaki §2–§7'nin tümü |
| 2.26.45.10 | Doğrudan smali okuması (apktool decode mevcut; yeni bir full decompile yok) | Baseline'a byte-identical. Yalnızca obfuscate edilmiş adlar değişti |
| 2.26.47.6 | Doğrudan smali okuması (bu build için `WA-APK-BETA/sources/` altında full bir jadx ağacı mevcut, ancak sadece ilgisiz bir sibling vocabulary kontrolü için kullanıldı — bu codec için değil) | Baseline'a ve 2.26.45.10'a byte-identical. Yalnızca obfuscate edilmiş adlar değişti |
| 2.26.48.10 | O ağacın doğrudan jadx okuması | Tag'ler/flag'ler/düzen değişmedi; **baseline'a göre içerik değişiklikleri**: ~42 üzerindeki single-byte token'lar kaydı, interop-group sondaki byte'ı `2`, encoder `:` karakterini nibble 12 olarak paketler, flag ile kapılanmış outbound DEFLATE; ters-arama holder'ı ve intro header yeniden bulundu |
| 2.26.49.6 | Smali yeniden kontrolü | Probe-token ordinal'leri 48.10 ile eşleşir (`pkmsg=83`, `ping=86`, `w:p=87`, `call=100`, `usync=121`); intro header, `:`=12 dalı ve outbound DEFLATE orada yeniden okunmadı |
| 2.27.2.2 | Smali yeniden kontrolü, consumer ağacı (Business okunmadı) | Codec 48.10/49.6'ya göre değişmedi; yalnızca sınıf adları ve ters-arama holder düzeni kaydı; 49.6'da yeniden okunmayan öğeler doğrulandı (intro header, `:`=12, outbound DEFLATE) |

(2.27.2.2'de değişti: önceki "üç build arasında protokol değişikliği yok / aynı 236-girdili token tablosu" ifadesi yalnızca 2.26.36.1 ile 2.26.47.6 arası için geçerlidir. Tüm build'lerde değişmeyenler: tag byte'ları, 236-girdili tablo boyutu ve `String[4][256]` düzeni, fragmentation-guard string'i ve JID_PAIR kapısı. 2.26.47.6'nın encoder'ı JID_PAIR dalını `getAgent()==0 && getDevice()==0 && isProtocolCompliant()` üzerinden kapılar, aksi halde AD_JID'e geri döner; 2.27.2.2 kapısı `agent>0 || device>0` -> AD_JID, aksi halde JID_PAIR olarak okundu, `X/1nE.A00`.)

### 8.1 Obfuscate edilmiş ad değişimi (`found`, sebep `inferred`)

Build'ler arasında yalnızca adlar değişti, yapı veya davranış değişmedi (değişimin kendisi **found**'dur; bunu başka bir sebep değil de normal build-başına ProGuard/R8 yeniden eşlemesine bağlamak **inferred**'dir):

| Rol | 2.26.36.1 | 2.26.45.10 | 2.26.47.6 | 2.27.2.2 |
|---|---|---|---|---|
| Decoder | `C261810k` | `LX/14D` | `LX/12t` | `X/15j` |
| Encoder | `C40841lI` | `LX/1rw` | `LX/1m8` | `X/1nE` |
| Token dictionary | `AbstractC41321m4` | `LX/1sj` | `LX/1mv` | `X/1o7` |
| Decoder arayüzü | — | `LX/14C` | `LX/12s` | yeniden bulunamadı |
| Decoder yer tutucu taşıyıcısı | — | `LX/14B` | `LX/12q` | yeniden bulunamadı |

Encoder'ın iç adı, `"frame-tree-node-writer"`, zaten 2.26.36.1 baseline'ında **found**'dur (yeni değil). 2.26.47.6'da yeni olan, onun üzerine inşa edilmiş daha uzun tanı literal'idir: `"frame-tree-node-writer/writeJid/failed to write jid: "` (**found**, string literal; daha kısa temel ad bu build'den öncesine dayanır, burada yalnızca `writeJid` hata-yolu eki yeni olarak doğrulanmıştır). 2.27.2.2'de hâlâ mevcut (`X/1nE.smali` satır 337, **found**).

İki harfli/kısa-token adlandırma stili (`14D`, `1rw`, `1sj`, `14B`, `14C`, `12t`, `1m8`, `1mv`, `12q`, `12s`), 2.26.36.1'deki daha uzun `C#####xN` stilinden üslup olarak farklıdır, bu da obfuscator'ın adlandırma şemasının kendisinin yalnızca eşlemenin değil, o build'ler arasında değiştiğini düşündürür (**inferred**, ara bir sürüme karşı bağımsız olarak doğrulanmadı).

---

## 9. Cobalt (Web) ile Android farkları (işaretlenmiş)

| # | Fark | Android (bu codec) | Cobalt (Web/Desktop) | Durum |
|---|---|---|---|---|
| 1 | JID_INTEROP tag byte'ı | **244** | 245 | APK'da `found`; `245`, Android encoder/decoder yolunda hiçbir yerde görünmüyor |
| 2 | JID_FB tag'i | Yok — özel bir Facebook/Messenger JID tag'i yok | **246** | `found`; `245` ve `246` ikisi de Android codec'inde yok. Android'de interop/hosted adresleme `244` (interop) veya `247` (hosted domain'li AD_JID) üzerinden gider |
| 3 | Nibble alfabesi slot 12 | Decode'da `':'`e (`0x3A`) eşlenir | Replacement character (`U+FFFD`) | `found`; (2.26.48.10'da değişti, 2.27.2.2'de doğrulandı: Android **encoder** artık `:` için de `12` yayar (`X/1nE.A06`); 2.26.36.1'de yalnızca `10`/`11` (`-`/`.`) yayıyordu. Cobalt'ın encoder tarafı yeniden kontrol edilmedi: `unknown`) |

Bu üçünün, her iki uygulamadaki bir hata değil, platform/sürüm farklılıkları olduğu **inferred**'dir (Cobalt Web/Desktop'ı takip eder; diğer üçüncü taraf istemciler de kendi hedefleri için `245`/`246`'yı belgeler) — Android wire'ı için §3/§6'daki APK değerleri geçerlidir. Kesin bir Web-vs-Android uzlaştırması her platformda bir canlı capture gerektirir; hiçbiri alınmadı (**unknown**, bu raporda hiçbir şey **tested** değil — buradaki tüm analiz statiktir).

---

## 10. Bilinmeyenler

| Öğe | Durum | Notlar |
|---|---|---|
| 2.26.45.10 / 2.26.47.6'da ters-arama token haritası sınıfı | `unknown` | İki geçişte de yeniden bulunamadı; 2.26.48.10 ve 2.27.2.2'de yeniden bulundu (`X/1o6` / `X/1oh`, **found**) |
| 2.26.45.10 / 2.26.47.6'da intro-header sınıfı (dictionary-version taşıyıcısı) | `unknown` | O zaman yeniden bulunamadı; 2.26.48.10 ve 2.27.2.2'de yeniden bulundu (`X/1jx.A04()`, `0x03`, **found**). Mobil `"WA" 05 03` varyantı 2.26.36.1'den sonraki hiçbir build'de bulunamadı (`unknown`) |
| 2.26.45.10 / 2.26.47.6 / 2.27.2.2'de çözülmüş node/öznitelik türü sınıfları | `unknown` | Yeniden bulunamadı; ayrıca 2.27.2.2'de decoder arayüzü/yer tutucu sınıfları |
| Tüm token tablosunun 2.26.49.6/48.10 ve Cobalt v3 ile aynı olması | `unknown` | Yalnızca probe token'lar karşılaştırıldı (2.27.2.2); geri kalanı `inferred` değişmedi. 2.26.36.1 dönemindeki Cobalt byte-identity'si ~index 42 üzerinde geçerli değil |
| Herhangi bir outbound çağıranın DEFLATE flag'ini ayarlayıp ayarlamadığı (`X/1nE.DEh(node, flags & 2)`) | `unknown` | Varsayılan gönderim yolu `1` geçirir (flag `0`); wire capture yok |
| Business (`com.whatsapp.w4b`) 2.27.2.2 codec'i | `unknown` | Bu yenilemede Business ağacı okunmadı |
| Cobalt-vs-Android farkları (§9), canlı uzlaştırma | `unknown` | Her iki platformda da hiçbir wire/trafik capture'ı alınmadı; işaretlenen üç öğenin tümü yalnızca statik gözlemlerdir |
| Obfuscator adlandırma-şeması değişimi (kısa-token stili vs. uzun `C#####xN` stili) | `inferred` | 2.26.36.1 ile 2.26.45.10/47.6 arasında gözlendi; ara bir build'e karşı doğrulanmadı, dolayısıyla değişimin kademeli mi yoksa tek bir sürümde mi olduğu belirlenmedi |
| `writeJid` hata-yolu ekinin (`"frame-tree-node-writer/writeJid/failed to write jid: "`) 2.26.47.6'dan önce var olup olmadığı | `unknown` | Temel ad `"frame-tree-node-writer"` 2.26.36.1'de doğrulandı; yalnızca bu daha uzun tanı eki 2.26.47.6'da yeni olarak doğrulandı, önceki build'ler bu ek için özel olarak grep'lenmedi |

---

## Kanıt

**found**: decoder, encoder, token-dictionary sınıfları, tag byte'ları, frame flags byte'ı, node düzeni, string sıkıştırma merdiveni, JID kodlama şekilleri ve dictionary sürüm 3 — §1 ve §8'de build başına sınıf adıyla belirtilmiştir, Cobalt'ın `stanza.binary` paketine karşı çapraz kontrol edilmiştir. Tag'lerin, frame flags'in, node düzeninin ve dictionary düzeninin byte değerleri ve yapısı kontrol edilen tüm build'lerde (2.26.36.1'den 2.27.2.2'ye) aynıdır; ~42 üzerindeki single-byte token ordinal'leri, interop-group JID byte'ı, encoder `:`=12 ve flag ile kapılanmış outbound DEFLATE 2.26.48.10'da değişti ve 2.27.2.2'de değişmedi (**found**); obfuscate edilmiş sınıf adları her build'de değişir (**inferred**: normal build-başına ProGuard/R8 yeniden eşlemesi). **inferred**: §9'daki üç Cobalt-vs-Android farkının birer hata değil platform/sürüm farklılıkları olması. **unknown**: çözülmüş node/öznitelik türü sınıfları, Cobalt v3 ile tam tablo eşitliği, mobil `05 03` header'ı, Business 2.27.2.2, Cobalt farklarının canlı uzlaştırması (§9, §10). Tüm analiz statiktir (jadx/smali okuması); hiçbir build'de trafik yakalanmadı veya müdahale edilmedi.

Çapraz referanslar: [`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) (bu byte'ları frame'leyen ve şifreleyen transport; aynı zamanda intro-header/dictionary-version kaynağı), [`WA_USYNC.md`](WA_USYNC.md) (bu codec'in bir binary-IQ tüketicisi).
