<!-- src-sha1: 8b2f10253bd337d3e36fef994f7fffa55697efcf -->
# WhatsApp İkili Node Kodlaması — Full RE Report
**Sürüm:** 2.26.36.1 (2.26.45.10, 2.26.47.6'da byte-identical olarak yeniden doğrulandı) | **Tarih:** 2026-12-03
**Kapsam:** Transportun altındaki ikili-XMPP stanza codec'i: frame flags byte'ı, tag-byte tablosu, node (`LIST`) düzeni, string sıkıştırma merdiveni, JID kodlaması (JID_INTEROP/AD_JID/JID_PAIR), token dictionary v3, üç build arasında obfuscate edilmiş sınıf eşlemesi, Cobalt (Web/Desktop) ile Android farkları

---

## 1. Genel Bakış

Bu, [`chatd` Noise transport'u](WA_NOISE_TRANSPORT.md)'nun doğrudan altındaki wire katmanıdır: bir transport frame'inin payload olarak taşıdığı, ve [USync](WA_USYNC.md) ile diğer her IQ/stanza namespace'inin nihayetinde serileştirildiği/ayrıştırıldığı byte dizisi. Transport (framing/şifreleme, bkz. `WA_NOISE_TRANSPORT.md`) değildir ve `<enc>` blob'ları içinde taşınan protobuf gövdeleri de değildir — bu codec yalnızca bir stanza ağacını (tag adı, öznitelik haritası, içerik) kompakt baytlara dönüştürür ve geri çözer.

WhatsApp Android'in statik RE'si, WhatsApp Web/Desktop istemcisinin bir Java yeniden uygulaması olan **Cobalt**'a (`stanza.binary` paketi: `StanzaTags`/`StanzaTokens`/`StanzaWriter`/`StanzaReader`/`StanzaSizer`/`StanzaPackedFormat`) karşı çapraz referanslanmıştır. Cobalt Web/Desktop'ı hedefler; bu rapor Android APK'sıdır. Tag byte'ları, sıkıştırma merdiveni, JID şekilleri, node düzeni ve token dictionary **found**'dur (sınıflar altta belirtilmiştir) ve üç bağımsız Android build'i arasında byte-identical olarak yeniden doğrulanmıştır. Hiçbir anahtar, token, JID veya dictionary içeriği tam olarak yeniden üretilmemiştir (tam diziler için brain'deki `info.md` ham spec referansına bakın).

### 1.1 Temel bileşenler

| Rol | 2.26.36.1 sınıfı | 2.26.45.10 sınıfı | 2.26.47.6 sınıfı | Cobalt karşılığı |
|---|---|---|---|---|
| Decoder (byte'lar → ağaç) | `C261810k` | `LX/14D` | `LX/12t` | `StanzaReader` |
| Encoder (ağaç → byte'lar) | `C40841lI` | `LX/1rw` | `LX/1m8` | `StanzaWriter` |
| Token dictionary tabloları | `AbstractC41321m4` | `LX/1sj` | `LX/1mv` | `StanzaTokens` |
| Ters-arama token haritası | `C41311m3` (girdiler `C41451mH`) | yeniden bulunamadı (`unknown`) | yeniden bulunamadı (`unknown`) | `StanzaTokens` hash index'i |
| Intro/handshake header'ı (dictionary sürümünü taşır) | `C40361kE` (`.A04`) | yeniden bulunamadı (`unknown`) | yeniden bulunamadı (`unknown`) | n/a (transport) |
| Çözülmüş node / öznitelik türü | `C0PF` / `C0PD` | bu geçişte yeniden bulunamadı | bu geçişte yeniden bulunamadı | `Stanza` / `StanzaAttribute` |
| Decoder arayüzü | n/a kayıtlı değil | `LX/14C` | `LX/12s` | n/a |
| Decoder yer tutucu/alan taşıyıcısı | n/a kayıtlı değil | `LX/14B` | `LX/12q` | n/a |

Tüm roller, listelenen her sürümde smali/jadx okumasıyla **found**'dur, `unknown` olarak işaretli iki satır hariç (2.26.45.10/2.26.47.6 geçişlerinde yeniden bulunamadı — wire formatını doğrulamak için gerekli değil, açık bırakıldı).

---

## 2. Frame flags byte'ı (`found`)

Her encode edilmiş stanza'nın önünde, yukarıdaki decoder/encoder tarafından okunan/yazılan 1 byte'lık bir flags header'ı bulunur:

| Bit mask | Anlam | Kanıt |
|---|---|---|
| **`& 2`** | Payload DEFLATE ile sıkıştırılmıştır. Ayarlandığında decoder inflate eder (inflate etmeden önce flags byte'ını `InflaterInputStream` ile yeniden öne ekleyerek). | Decoder inflate dalı; Cobalt'ın `StanzaReader.COMPRESSION_FLAG = 2` ile eşleşir |
| **`& 1`** | Fragmentation flag'i. Ayarlandığında decoder `"server to client stanza fragmentation not supported"` hatasını fırlatır. | Aynı literal string, kontrol edilen tüm üç sürümde decoder sınıfında birebir mevcuttur (2.26.36.1 `C261810k`, 2.26.45.10 `LX/14D`, 2.26.47.6 `LX/12t`) |

Encoder, outbound yolda bu byte için her zaman `0x00` yazar (`DeflaterOutputStream` sıkıştırılmış yol için mevcuttur ama kontrol edilen hiçbir build'de writer tarafından kullanılmaz) — pratikte **sıkıştırma yalnızca inbound'dur**. Cobalt'ın `writeByte(0)` flags emisyonuyla eşleşir.

---

## 3. Tag byte'ları (`found`)

Her encode edilmiş değerin baştaki byte'ı onun şeklini seçer. Çok-byte'lı integer'lar **big-endian**'dır. Üç build'in tümünde aynı doğrulanan byte değerleri (hex, doğrudan smali'den okunduğu gibi): `0xf4`/`0xf7`/`0xf8`/`0xf9`/`0xfa`/`0xfb`/`0xfc`/`0xfd`/`0xfe`/`0xff`, ve `DICTIONARY_0..3` aralığının başlangıcı olarak `0xec`.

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
| 4 | UTF-8 uzunluğu `< 128` ve paketlenebilir: her karakter `[0-9]`/`-`/`.` | NIBBLE_8 (`255`) |
| 4b | UTF-8 uzunluğu `< 128`, nibble ile paketlenemez, her karakter `[0-9A-F]` (büyük harf) | HEX_8 (`251`) |
| 5 | Aksi halde: length-prefixed UTF-8 | BINARY_8 (`252`, `<256`), BINARY_20 (`253`, `<1 MiB`), BINARY_32 (`254`, diğer) |

Paketlenmiş string'ler (NIBBLE_8/HEX_8), byte başına iki karakter saklar, önce yüksek nibble. Length byte'ının yüksek biti (`0x80`), tek sayıda karakteri işaretler, dolayısıyla `nibbleCount = byteCount*2 - oddBit`. Nibble alfabesi (yazma tarafı): `0-9`, `- = 10`, `. = 11`. Hex alfabesi: `0-9`, `A-F = 10..15`.

---

## 6. JID kodlaması (`found`)

```
interop JID             -> 244, user(str), device(u16), integrator(u16), 0x00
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

Cobalt'ın `DOMAIN_WHATSAPP/LID/HOSTED/HOSTED_LID` sabitleriyle eşleşir.

### 6.2 JID_INTEROP (`244`)

`"{integrator}-{user}:{device}@interop"` olarak yeniden birleştirilir. Sondaki domain byte'ı `0x00` olmalıdır — aksi halde decoder `"invalid domain received for JID_INTEROP tuple"` hatasını fırlatır.

---

## 7. Token dictionary — sürüm 3 (`found`)

Token tabloları (single-byte `A00` eşdeğeri, 236 giriş, index-0 ayrılmış; double-byte `A01` eşdeğeri, `String[4][256]`), kontrol edilen üç build'in tümünde **v3** dictionary'dir. Sürüm, transport intro header'ının 4. byte'ı olarak taşınır:

| Varyant | Byte'lar | Dictionary-sürüm byte'ı |
|---|---|---|
| Multi-device / web | `"WA" 0x06 0x03` | `0x03` |
| Mobil | `"WA" 0x05 0x03` | `0x03` |

Cobalt'ın `StanzaTokens.DICTIONARY_VERSION = 3` değeriyle eşleşir. APK tabloları, sırayla, Cobalt'ın v3 `SINGLE_BYTE_TOKENS`'ı ve dört `DICTIONARY_*_TOKENS` dizisiyle spot-check olarak byte-identical'dır (Cobalt, APK'nın index 0'da `null` kullandığı yerde `""` kullanır). Temsili single-byte token'lar (index = değer): `1=xmlstreamstart`, `2=xmlstreamend`, `3=s.whatsapp.net`, `4=type`, `6=from`, `7=receipt`, `8=id`, `9=notification`, `22=xmlns`, `25=iq`, `29=enc`, `41=get`, `80=pkmsg`, `84=ping`, `85=w:p`, `98=call`, `123=usync`. Tam 236 + 4×256 diziler burada yeniden üretilmemiştir (bkz. brain ham spec).

2.26.45.10/2.26.47.6'da yeniden doğrulanmadı (`unknown`): intro-header sınıfı (2.26.36.1'de `C40361kE`), sonraki iki geçişte de yeniden bulunamadı, dolayısıyla dictionary-version byte'ının kendisi 2.26.36.1'in ötesinde wire üzerinde yeniden doğrulanmadı — yalnızca token *tablolarının* yapısı ve seed değerleri doğrulandı.

---

## 8. Build'ler arası doğrulama (`found`)

Üç bağımsız statik-RE geçişi, her biri bir apktool decode'una karşı doğrudan bir smali/jadx okumasıdır (repo'nun güvenlik kuralına göre full-APK jadx çalıştırması yok):

| Build | Yöntem | Sonuç |
|---|---|---|
| 2.26.36.1 | jadx `java_src/` full read | Baseline türetme: yukarıdaki §2–§7'nin tümü |
| 2.26.45.10 | Doğrudan smali okuması (apktool decode mevcut; yeni bir full decompile yok) | Baseline'a byte-identical. Yalnızca obfuscate edilmiş adlar değişti |
| 2.26.47.6 | Doğrudan smali okuması (bu build için `WA-APK-BETA/sources/` altında full bir jadx ağacı mevcut, ancak sadece ilgisiz bir sibling vocabulary kontrolü için kullanıldı — bu codec için değil) | Baseline'a ve 2.26.45.10'a byte-identical. Yalnızca obfuscate edilmiş adlar değişti |

Üç build'in hiçbirinde bir protokol değişikliği bulunmadı: aynı tag byte'ları, aynı 236-girdili single-byte token tablosu, aynı `String[4][256]` double-byte dictionary düzeni, aynı decoder fragmentation-guard string'i, JID_INTEROP/AD_JID/JID_PAIR için aynı encoder dal mantığı (2.26.47.6'nın encoder'ı JID_PAIR dalını hâlâ `getAgent()==0 && getDevice()==0 && isProtocolCompliant()` üzerinden kapılar, aksi halde AD_JID'e geri döner).

### 8.1 Obfuscate edilmiş ad değişimi (`found`, sebep `inferred`)

Build'ler arasında yalnızca adlar değişti, yapı veya davranış değişmedi (değişimin kendisi **found**'dur; bunu başka bir sebep değil de normal build-başına ProGuard/R8 yeniden eşlemesine bağlamak **inferred**'dir):

| Rol | 2.26.36.1 | 2.26.45.10 | 2.26.47.6 |
|---|---|---|---|
| Decoder | `C261810k` | `LX/14D` | `LX/12t` |
| Encoder | `C40841lI` | `LX/1rw` | `LX/1m8` |
| Token dictionary | `AbstractC41321m4` | `LX/1sj` | `LX/1mv` |
| Decoder arayüzü | — | `LX/14C` | `LX/12s` |
| Decoder yer tutucu taşıyıcısı | — | `LX/14B` | `LX/12q` |

Encoder'ın iç adı, `"frame-tree-node-writer"`, zaten 2.26.36.1 baseline'ında **found**'dur (yeni değil). 2.26.47.6'da yeni olan, onun üzerine inşa edilmiş daha uzun tanı literal'idir: `"frame-tree-node-writer/writeJid/failed to write jid: "` (**found**, string literal; daha kısa temel ad bu build'den öncesine dayanır, burada yalnızca `writeJid` hata-yolu eki yeni olarak doğrulanmıştır).

İki harfli/kısa-token adlandırma stili (`14D`, `1rw`, `1sj`, `14B`, `14C`, `12t`, `1m8`, `1mv`, `12q`, `12s`), 2.26.36.1'deki daha uzun `C#####xN` stilinden üslup olarak farklıdır, bu da obfuscator'ın adlandırma şemasının kendisinin yalnızca eşlemenin değil, o build'ler arasında değiştiğini düşündürür (**inferred**, ara bir sürüme karşı bağımsız olarak doğrulanmadı).

---

## 9. Cobalt (Web) ile Android farkları (işaretlenmiş)

| # | Fark | Android (bu codec) | Cobalt (Web/Desktop) | Durum |
|---|---|---|---|---|
| 1 | JID_INTEROP tag byte'ı | **244** | 245 | APK'da `found`; `245`, Android encoder/decoder yolunda hiçbir yerde görünmüyor |
| 2 | JID_FB tag'i | Yok — özel bir Facebook/Messenger JID tag'i yok | **246** | `found`; `245` ve `246` ikisi de Android codec'inde yok. Android'de interop/hosted adresleme `244` (interop) veya `247` (hosted domain'li AD_JID) üzerinden gider |
| 3 | Nibble alfabesi slot 12 (decode tarafı) | `':'`e (`0x3A`) eşlenir | Replacement character (`U+FFFD`) | `found`; her iki platformun **encoder**'ları da yalnızca `10`/`11` (`-`/`.`) yayar, dolayısıyla bu yalnızca sunucudan gelen ve `:` içeren bir nibble string'i decode ederken önem taşır |

Bu üçünün, her iki uygulamadaki bir hata değil, platform/sürüm farklılıkları olduğu **inferred**'dir (Cobalt Web/Desktop'ı takip eder; diğer üçüncü taraf istemciler de kendi hedefleri için `245`/`246`'yı belgeler) — Android wire'ı için §3/§6'daki APK değerleri geçerlidir. Kesin bir Web-vs-Android uzlaştırması her platformda bir canlı capture gerektirir; hiçbiri alınmadı (**unknown**, bu raporda hiçbir şey **tested** değil — buradaki tüm analiz statiktir).

---

## 10. Bilinmeyenler

| Öğe | Durum | Notlar |
|---|---|---|
| 2.26.45.10 / 2.26.47.6'da ters-arama token haritası sınıfı | `unknown` | İki geçişte de yeniden bulunamadı; wire formatını doğrulamak için gerekli değil |
| 2.26.45.10 / 2.26.47.6'da intro-header sınıfı (dictionary-version taşıyıcısı) | `unknown` | Yeniden bulunamadı; bu nedenle `0x03` dictionary-version byte'ı yalnızca 2.26.36.1'de doğrulandı, sonraki iki build'de wire üzerinde yeniden doğrulanmadı |
| 2.26.45.10 / 2.26.47.6'da çözülmüş node/öznitelik türü sınıfları | `unknown` | Bu geçişte yeniden bulunamadı |
| Cobalt-vs-Android farkları (§9), canlı uzlaştırma | `unknown` | Her iki platformda da hiçbir wire/trafik capture'ı alınmadı; işaretlenen üç öğenin tümü yalnızca statik gözlemlerdir |
| Obfuscator adlandırma-şeması değişimi (kısa-token stili vs. uzun `C#####xN` stili) | `inferred` | 2.26.36.1 ile 2.26.45.10/47.6 arasında gözlendi; ara bir build'e karşı doğrulanmadı, dolayısıyla değişimin kademeli mi yoksa tek bir sürümde mi olduğu belirlenmedi |
| `writeJid` hata-yolu ekinin (`"frame-tree-node-writer/writeJid/failed to write jid: "`) 2.26.47.6'dan önce var olup olmadığı | `unknown` | Temel ad `"frame-tree-node-writer"` 2.26.36.1'de doğrulandı; yalnızca bu daha uzun tanı eki 2.26.47.6'da yeni olarak doğrulandı, önceki build'ler bu ek için özel olarak grep'lenmedi |

---

## Kanıt

**found**: decoder, encoder, token-dictionary sınıfları, tag byte'ları, frame flags byte'ı, node düzeni, string sıkıştırma merdiveni, JID kodlama şekilleri ve dictionary sürüm 3 — §1 ve §8'de build başına sınıf adıyla belirtilmiştir, Cobalt'ın `stanza.binary` paketine karşı çapraz kontrol edilmiştir. Byte değerleri ve yapı, kontrol edilen üç build'in (2.26.36.1, 2.26.45.10, 2.26.47.6) tümünde aynıdır; build'ler arasında yalnızca obfuscate edilmiş sınıf adları değişir (**inferred**: normal build-başına ProGuard/R8 yeniden eşlemesi). **inferred**: §9'daki üç Cobalt-vs-Android farkının birer hata değil platform/sürüm farklılıkları olması. **unknown**: 2.26.36.1'in ötesinde ters-arama haritası ve intro-header sınıfları (§1.1, §10); Cobalt farklarının canlı uzlaştırması (§9, §10). Tüm analiz statiktir (jadx/smali okuması); hiçbir build'de trafik yakalanmadı veya müdahale edilmedi.

Çapraz referanslar: [`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) (bu byte'ları frame'leyen ve şifreleyen transport; aynı zamanda intro-header/dictionary-version kaynağı), [`WA_USYNC.md`](WA_USYNC.md) (bu codec'in bir binary-IQ tüketicisi).
