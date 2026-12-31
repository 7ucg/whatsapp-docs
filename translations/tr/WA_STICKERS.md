<!-- src-sha1: 75550bd8a1f771ac44f6313b1849987b0207ab42 -->
# WhatsApp Çıkartmalar — Full RE Report
**Sürüm:** 2.26.41.6 | **Tarih:** 2026-11-01
**Kapsam:** `Message.StickerMessage` proto'su (görsel/Lottie metadata, avatar/AI/premium bayrakları, `emojis`, `accessibilityLabel`), gömülü sesli çıkartmalar (`StickerMessage.audioMessage`), `lottieStickerMessage` / `audioStickerMessage` genel sarmalayıcıları, `stickerPackMessage` (paket paylaşımı), çıkartma paketi yerel depolama ve `.was`/Lottie ZIP formatı, `stickerSyncRmrMessage` (bulunmadığı doğrulandı), üçüncü taraf çıkartma paketi intent'leri ve content-provider sözleşmesi, `sticker_pack_submission` sağlayıcısı, AI çıkartma üretimi (sağlayıcı yolu ve GraphQL yolu), yerel çıkartma araması, özellik bayrakları; medya kriptografisi tekrarlanmıyor (bkz. [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md))

---

## 1. Genel Bakış

Android'de bir "çıkartma", birkaç farklı hat (wire) mesaj tipinin yanı sıra büyük bir birinci taraf uygulama alt sistemi (mağaza, yerel son kullanılanlar, arama, AI üretimi) ve üçüncü taraflara açık bir entegrasyon yüzeyinden (intent'ler + content provider'lar) oluşur. Tüm medya baytları (çıkartma görseli, paket ZIP'i, küçük resimler) diğer tüm eklerle aynı şifreli medya hattından geçer — `MmsType` satırları (`sticker`, `sticker-pack`, `thumbnail-sticker-pack`, `newsletter-sticker`, `newsletter-sticker-pack`) için [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md) bölüm 3'e bakın.

| Varlık | `Message` alanı | Hat tipi | Rolü |
|--------|------------------|-----------|------|
| Tekil çıkartma | `stickerMessage` | **26**, `StickerMessage` (`C30611DTf`; 2.27.2.2: `C0249DAn`) | sohbette gönderilen tek bir çıkartma görseli/animasyonu |
| Sesli çıkartma (gömülü) | `StickerMessage.audioMessage` | `StickerMessage`'ın **26**'sı, `oneof audio` → `AudioMessage` | bir çıkartma gönderimine eklenen kısa sesli klip |
| Lottie sarmalayıcı | `lottieStickerMessage` | **74**, `FutureProofMessage` (`BD2`; 2.27.2.2: `C0243DAf`) | genel zarf, ad Lottie'ye özel bir yük ima ediyor; iç içe içerik çözülemedi |
| Sesli-çıkartma sarmalayıcı | `audioStickerMessage` | **134**, `FutureProofMessage` (`BD2`; 2.27.2.2: `C0243DAf`) | aynı genel zarf deseni, 2.26.41.6'da yeni; hâlâ mevcut, 2.27.2.2'de hâlâ çıplak bir `FutureProofMessage{ message }`; iç içe içerik çözülemedi |
| Sesli-çıkartma-paketi sarmalayıcı | `audioStickerPackMessage` | **142**, `FutureProofMessage` (`C0243DAf`) | (2.27.2.2) kardeş sarmalayıcı, ilk kez 2.26.48.10 çıkarımında görüldü (2.26.47.6'da yok), 2.27.2.2'de değişmedi; iç içe içerik çözülemedi, anlamı addan çıkarıldı (inferred) |
| Çıkartma paketi | `stickerPackMessage` | **86**, `StickerPackMessage` (`C30610DTe`; 2.27.2.2: `DAX`) | bir paketi (çıkartmaların ZIP'i) paylaşır/kurar |
| Çıkartma-senkron isteği | `stickerSyncRmrMessage` | **47** (eski derlemeler) | 2.26.41.6'daki `Message` proto'sunda **yok** ve 2.27.2.2'de de hâlâ yok (bkz. bölüm 6) |
| Durum çıkartma tepkisi | `statusStickerInteractionMessage` | **110**, `StatusStickerInteractionMessage` (`C30560DRg`; 2.27.2.2: `D76`: `key` 1, `stickerKey` 2, `type` 3) | bir durum (status) gönderisine tepki çıkartması; bu belgede sadece referans olarak geçer, kapsam dışı |
| Üçüncü taraf paket ekleme | Android `Intent` | `com.whatsapp.intent.action.ENABLE_STICKER_PACK` | harici uygulama WhatsApp'tan kendi barındırdığı bir paketi içe aktarmasını ister |
| Üçüncü taraf gönderim | Android `Intent` | `com.whatsapp.intent.action.SEND_STICKER` | harici uygulama tek bir WebP çıkartmasını WhatsApp'ın seçicisine teslim eder |
| Paket içerik sözleşmesi | `ContentProvider` (harici uygulamanın kendi) | `content://<authority>/metadata`, `/stickers`, `/stickers_asset` | WhatsApp'ın üçüncü taraf bir paketi nasıl okuduğu |
| AI çıkartma üretimi | `ContentProvider` (WhatsApp'ın kendi) | `content://com.whatsapp.provider.sticker_command/generate` (2.26.41.6) | uygulama içi GenAI çıkartma oluşturma, content-provider çağrılarıyla kullanılır, bir sohbet mesajı değildir. **2.27.2.2'de değişti:** `generate` yolu sağlayıcıdan kalktı; üretim bir GraphQL yoludur (bölüm 8) |
| Paket gönderim sağlayıcısı | `ContentProvider` (WhatsApp'ın kendi) | `content://com.whatsapp.provider.sticker_pack_submission` (`exported="true"`) | (2.27.2.2) yerel olarak tutulan paketlerin güvenilir bir çağırana salt-okunur dışa aktarımı, bkz. bölüm 7.7 |

Katmanlar `IMPORTANT.md`'yi takip eder: **found** = decompile edilmiş kod/string/manifest içinde doğrudan okundu, **inferred** = kod şeklinden çıkarıldı, **unknown** = çözülemedi. Buradaki tüm kanıtlar statiktir (decompile edilmiş APK + manifest); hat üzerinde hiçbir şey yakalanmadı.

**2.27.2.2 yeniden doğrulaması (statik, tüketici apktool ağacı artı çıkarılmış şema; Business yalnızca manifest üzerinden kontrol edildi):** `StickerMessage` ve `StickerPackMessage` (dış) hat proto'ları değişmedi; yeni veya düzeltilen: iç içe paket `Sticker`'ında `audio` (8) var ve yayımlanan `premium` (7) yok, paket DB'sine ses sütunları eklendi, sesli çıkartmalar paketlere ve üçüncü taraf paketlere ulaşıyor (bölüm 3.1), `sticker_command` `generate`/`availability`/`image` yollarını kaybetti ve AI akışı GraphQL (bölüm 7.6, 8), yeni `sticker_pack_submission` sağlayıcısı (7.7), güvenilir-çağıran kapıları (7.4, 7.6), 13081/22198/13711 bayraklarının kalan çağrı noktası yok (7.3, 11), varlık-sınırı aritmetiği düzeltildi (7.3). Başlık Sürüm/Tarih bilinçli olarak 2.26.41.6'da bırakıldı: bölüm 9, 10, 12, 13 baştan sona yeniden doğrulanmadı. Sürüm etiketi olmadan gösterilen sınıf id'leri, dönen (rotated) 2.26.41.6 id'leridir.

---

## 2. `Message.StickerMessage` (alan 26)

### 2.1 Alanlar (found, `C30611DTf`; 2.27.2.2: `C0249DAn`, alan kümesi aynı)

| Alan | # | Tip | Kullanım |
|-------|---|------|-----|
| `url` | 1 | string | eski tip tam URL |
| `fileSha256` | 2 | bytes | düz metin hash'i |
| `fileEncSha256` | 3 | bytes | şifreli metin+MAC hash'i, aynı zamanda yükleme yolu hash'i |
| `mediaKey` | 4 | bytes | 32 baytlık anahtar, HKDF bilgisi `WhatsApp Image Keys` (medya hattı, burada tekrarlanmıyor) |
| `mimetype` | 5 | string | sıradan çıkartmalar için `image/webp` |
| `height` / `width` | 6 / 7 | uint32 | piksel boyutları |
| `directPath` | 8 | string | indirme yolu |
| `fileLength` | 9 | uint64 | şifreli metin uzunluğu |
| `mediaKeyTimestamp` | 10 | int64 | saniye |
| `firstFrameLength` / `firstFrameSidecar` | 11 / 12 | uint32 / bytes | ilk animasyon karesi için sidecar (bkz. [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md) bölüm 7) |
| `isAnimated` | 13 | bool | animasyonlu WebP |
| `pngThumbnail` | 16 | bytes | satır içi küçük resim |
| `contextInfo` | 17 | `ContextInfo` | alıntı/yanıt/reklam metadata |
| `stickerSentTs` | 18 | int64 | gönderim zaman damgası |
| `isAvatar` | 19 | bool | avatar çıkartması |
| `isAiSticker` | 20 | bool | AI tarafından üretilmiş çıkartma |
| `isLottie` | 21 | bool | çıkartma yükü düz bir WebP değil, bir Lottie animasyonudur (bkz. bölüm 4) |
| `accessibilityLabel` | 22 | string | ekran okuyucu metni |
| `premium` | 24 | int32 | çözülemedi (2.26.41.6'da tüketici bulunamadı; 2.27.2.2 şemasında değişmeden mevcut, tüketici araması tekrarlanmadı) |
| `emojis` | 25 | string | **found kullanım**: yerel arama etiketi, bkz. bölüm 9 |
| `audioMessage` | 26 | `AudioMessage` (`oneof audio`) | gömülü sesli-çıkartma klibi, bkz. bölüm 3 |

2.27.2.2'de yeniden doğrulandı: tüm 22 alan, numara ve tip değişmedi (çıkarılmış şema `Tools/proto-extractor/research/2.27.2.2`, `StickerMessage` 2.26.49.6 → 2.27.2.2 diff'inin 37 değişen sınıfı arasında değil; `audio` hâlâ 26'da `oneof`, artık `DAO`). Alan numarası boşlukları 14, 15, 23: tanımlı alan yok; önceki kullanım bilinmiyor. Bu, başlangıç materyali olan `Messages/stickerMessage` notunu düzeltir — o not `emojis` (25)'i son alan olarak listeler ve alan 26'yı (`audioMessage`) hiç içermez — 2.26.41.6'da `C30611DTf` içinde var olduğu doğrulandı (`AUDIO_MESSAGE_FIELD_NUMBER = 26`; 2.27.2.2: aynı düzen) ve bu, güncel `baron-baileys-v2` proto'sundaki `oneof audio` bloğuyla eşleşiyor.

### 2.2 Mesaj-tipi-string sınıflandırması (found)

Bir `StickerMessage`/`StickerPackMessage` gönderimine bağlı gözlenen tip string'leri, analitik dispatch'ten (`C21880sC`; 2.27.2.2: altı string'in hepsi `X/0zJ`, `X/BHh`, `X/Cn1`, `X/DQB` içinde literal olarak yeniden bulundu, sınıf id'leri bire bir eşlenmedi) ve çıkartma-tipi yardımcı fonksiyondan toplandı: `sticker`, `avatar_sticker`, `genai_sticker`, `1p_sticker`, `user_created_sticker`, `sticker_pack`. `avatar_sticker` ve `genai_sticker`, `isAvatar`/`isAiSticker`'dan gelir; `1p_sticker` ve `user_created_sticker`, `StickerPackOrigin` enum'uyla (bölüm 5) örtüşür ama `sticker`, `1p_sticker` ve `user_created_sticker` arasında seçim yapan kesin karar fonksiyonu bu geçişte izole edilemedi (öncelik bilinmiyor). Baileys (`messages-send.js`), bu string'i istemci tarafında türetirken `isLottie`'yi `isAvatar`'dan önce kontrol eder; Android'in de aynısını yapıp yapmadığı doğrulanmadı.

### 2.3 `emojis` ve `accessibilityLabel` (found, başlangıç materyalinden yükseltildi)

- `emojis` (25): `EmojiGroupMapper`/`StickerSearchManager` tarafından yerel arama etiketi string'i olarak tüketilir — amacının alan adının ötesine geçtiğini doğrular (bölüm 9). Sunucuya sorgulanmıyor.
- *Gönderilmiş bir çıkartma* üzerindeki `accessibilityLabel` ile *üçüncü taraf paket çıkartması* (`StickerContentProviderFetcher`, bölüm 8) üzerindeki `sticker_accessibility_text`, her ikisi de statik bir çıkartma için **125** karakter, animasyonlu bir çıkartma için **250** karakter sınırına sahiptir (`ThirdPartyStickerFetcher`, literal int'ler 125/250; 2.27.2.2: `X/H4U` içinde hâlâ `0x7d`/`0xfa`; JADX 125 dalını, 125 değerini de barındıran ilgisiz bir alan olan `C30628DTw.SPLIT_PAYMENT_MESSAGE_FIELD_NUMBER` olarak hatalı gösterir — bu bir decompiler adlandırma artefaktıdır, sayısal değerin kendisi doğrudan bytecode'dan okunur).
- Üçüncü taraf paketler ayrıca çıkartma başına emoji sayısını **3** ile sınırlar (`X/H4U`, `array-length > 3` durumunda `emoji count exceed limit, sticker name:` verir; 2.27.2.2'de found, 2.26.41.6 için kaydedilmedi).

---

## 3. Sesli çıkartmalar: `StickerMessage.audioMessage` ve `audioStickerMessage` (134)

İki ayrı, found mekanizma, birbirine karıştırmayın:

| Mekanizma | Alan | Kanıt |
|-----------|-------|----------|
| Gömülü klip | `StickerMessage.audioMessage` (26, `oneof audio`) | `C30611DTf` içinde mevcut; `baron-baileys-v2`'nin `WAProto.proto`'suyla tam eşleşiyor (`oneof audio { Message.AudioMessage audioMessage = 26; }`) |
| Bağımsız sarmalayıcı | `Message.audioStickerMessage` (134, `FutureProofMessage`/`BD2`) | 2.26.41.6 için `C30628DTw`'de yeni alan, `Messages/` başlangıç materyalinde yok; `lottieStickerMessage` (bölüm 1) ile aynı genel-zarf deseni, iç içe içerik bilinmiyor. 2.27.2.2: `Message` içinde hâlâ alan 134 (`C0260DAz`), ayrıca yeni kardeş `audioStickerPackMessage` (142, 2.26.48.10'dan beri) |

İstemci destek paketi `com.whatsapp.stickers.sound`, bir "sesli çıkartma" yazım özelliğini doğrular: `StickerOpusEncoder` (`nativeEncode(short[] pcm, String outPath)`, kaydedilen bir klibin native Opus kodlaması) ve `SoundStickerAudioDownloader` (eklenmiş sesin oynatılmadan önce indirildiğinden emin olur, sıradan medya hattından geçirir). Bu, kısa bir sesli notanın yeni alan-134 sarmalayıcısı yerine (veya onunla birlikte) alan 26 üzerinden gömülmesiyle uyumludur.

### 3.1 Paketlerde ve üçüncü taraf paketlerde sesli çıkartmalar (2.27.2.2, found)

Ses özelliği artık paket yoluna da ulaşıyor; bunların hiçbiri 2.26.41.6 yazısında yok (önceki varlık bilinmiyor, bu yüzden 2.27.2.2'de yeni olarak iddia edilmiyor):

| Yer | Olgu |
|-------|------|
| `StickerPackMessage.Sticker` (`D9V`) | alan **8** `audio` (`D86`: `fileName` **1** string, `fileSha256` **2** bytes, `mimetype` **3** string, `waveform` **4** bytes). 2.26.48.10 çıkarımından beri mevcut, 2.26.47.6'da ve 2.26.41.6 çıkarımında yok |
| Yerel DB `message_sticker_pack_stickers` | ek sütunlar `audio_file_name`, `audio_file_sha256`, `audio_mimetype`, `audio_waveform` (bölüm 5.2); okuma sorgusu `audio_file_name IS NOT NULL AS has_audio` seçer |
| Paket ZIP çıkarma | `X/FVy` (`StickerPackZipEntrySaver/saveSound`) ses girdilerini `pack_sound*.tmp` dosyasına yazar; tek bir ses en fazla 1.000.000 bayt (`0xf4240`) okunur, ses bütçesi beklenen ses dosyası başına `0xf6240` (1.008.192) bayttır, girdi sınırı 65 + beklenen ses dosyası sayısı olur; log string'leri `sounds over their budget` / `stickers over their budget` (bölüm 4.3) |
| Üçüncü taraf `/stickers/<id>` cursor'ı | isteğe bağlı sütun `sticker_sound_file_name` (`X/H4U`); `AddThirdPartyStickerPackActivity`, reddedilen bir ses için `validation_error=sticker sound rejected` döndürür; log `ThirdPartyStickerManager/.../failed to keep third party sticker sounds` |
| Yazım | `StickerOpusEncoder`, `com.whatsapp.stickers.sound.creation` içinde; `EditedStickerSound`, `StickerInfoSound` da mevcut |

`FVy`'ye geçirilen beklenen-ses-adı kümesinin nereden geldiği çözülmedi (inferred: paket metadata'sındaki çıkartma başına `audio.fileName`).

---

## 4. Çıkartma dosya formatları

### 4.1 Düz ve animasyonlu WebP (found)

`mimetype = image/webp`; `isAnimated`, animasyonlu bir WebP'yi işaretler. Çözme işlemi `libstatic-webp.so`'nun sandbox'lanmış libwebp'inden geçer (bkz. [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md) bölüm 15).

### 4.2 Lottie çıkartmaları — `.was` ZIP konteyneri (found, `LottieStickerZipEntrySaver` / `C161836tL`; 2.27.2.2: log string'leri `X/Fli`, `X/Fm3`, `X/H2u` içinde, dört girdi adının hepsi `X/H2u` içinde yeniden bulundu)

`isLottie` ayarlandığında, çıkartmanın medya dosyası bir WebP değildir: bir `LottieStickerZipEntrySaver` üzerinden kaydedilen ve okunan bir ZIP arşividir ve şunları içermelidir:

| Girdi | Rol |
|-------|-----|
| `animation/animation.json` | Lottie (bodymovin) JSON animasyonu, birincil |
| `animation/animation.json.trust_token` | JSON için eşlik eden güven/imza token'ı |
| `animation/animation_secondary.json` + `.trust_token` | isteğe bağlı ikincil animasyon varyantı |

Genel paket seviyesi çıkarıcı (`C161826tK`; 2.27.2.2: `X/Fm2`, `webp`/`png`/`was` uzantı string'leri orada yeniden bulundu; log etiketi `StickerPackZipEntrySaver`, temel sınıf adı `SafeZipEntrySaver`), ayrıca çıkarılan dosya uzantılarını `png`, `webp` ve `was` ile sınırlar — yani kamuya açık `.was` ("WhatsApp Animated Sticker") dosya uzantısı, bu Lottie konteynerinin disk üzerindeki/ZIP-girdisi işaretidir ve kabul edilmeden önce bir içerik koklayıcı (sniffer) ile iddia edilen MIME (`application/was`) karşılaştırılarak kontrol edilir.

### 4.3 Paket ZIP çıkarma sınırları (found, `C161826tK` constructor; 2.27.2.2: `X/Fm2` constructor, değerler değişmedi)

| Sınır | Değer |
|-------|-------|
| Paket ZIP başına maksimum girdi | **65** (sabit kodlanmış; 2.27.2.2: `X/Fm2` içinde `0x41`, `X/FVy` bunu beklenen ses dosyası sayısı kadar artırır, bölüm 3.1) |
| Girdi başına maksimum bayt | sözlük token'ı (bayrak id **1900** = `0x76c`, KB) × 1024 (2.27.2.2: derlenmiş varsayılan **1024** KB, `X/07U` varsayılan haritasında bulundu, yani varsayılan olarak girdi başına ~1 MiB ve toplam ~65 MiB; sunucu değeri bilinmiyor) |
| Paket başına toplam maksimum bayt | aynı token × 1024 × 65 |
| Yol aşımı (path traversal) | her girdinin hedef yolu normalize edilir ve hiçbir bayt yazılmadan önce paketin kendi dizini içinde çözülmelidir ("Zip entry is attempting to save outside of current directory") — zip-slip koruması |
| Reddedilen girdi | başarısız bir içerik-tipi koklamasından sonra silinir, `StickerPackZipEntrySaver/file in zip is not valid` olarak loglanır |

Bu, `Messages/stickerPackMessage` başlangıç notunu (sadece 2.26.34.4'ten bir log referansı olarak "ZIP extraction and file validation" ve "validates sticker files reside within extracted ZIP boundaries"i andan, sınırlar olmadan) doğrular ve genişletir.

---

## 5. `Message.StickerPackMessage` (alan 86)

### 5.1 Alanlar (found, `C30610DTe`; 2.27.2.2: `DAX`) — dış alanlar 1-22 başlangıç materyali ve `baron-baileys-v2` ile eşleşir; iç içe `Sticker` farklıdır (aşağıda)

| Alan | # | Tip |
|-------|---|------|
| `stickerPackId` | 1 | string |
| `name` | 2 | string |
| `publisher` | 3 | string |
| `stickers` | 4 | repeated `Sticker` |
| `fileLength` / `fileSha256` / `fileEncSha256` / `mediaKey` / `directPath` / `mediaKeyTimestamp` | 5, 6, 7, 8, 9, 13 | paket ZIP medya referansı (`MmsType` `sticker-pack`, HKDF bilgisi `WhatsApp Sticker Pack Keys`) |
| `caption` | 10 | string |
| `contextInfo` | 11 | `ContextInfo` |
| `packDescription` | 12 | string |
| `trayIconFileName` | 14 | string |
| `thumbnailDirectPath` / `thumbnailSha256` / `thumbnailEncSha256` / `thumbnailHeight` / `thumbnailWidth` | 15–19 | paket küçük resmi (`MmsType` `thumbnail-sticker-pack`) |
| `imageDataHash` | 20 | string |
| `stickerPackSize` | 21 | uint64 |
| `stickerPackOrigin` | 22 | enum `StickerPackOrigin` |

İç içe `Sticker` (2.26.41.6 yazısı): `fileName` (1), `isAnimated` (2), `emojis` (3, repeated), `accessibilityLabel` (4), `isLottie` (5), `mimetype` (6), `premium` (7).

2.27.2.2 için düzeltildi (found, çıkarılmış şema `D9V`): `fileName` (**1**), `isAnimated` (**2**), `emojis` (**3**, repeated string), `accessibilityLabel` (**4**), `isLottie` (**5**), `mimetype` (**6**), **`audio` (8, `D86`)**; **alan 7 `premium` yayımlanmıyor** (2.26.41.6 ve 2.26.49.6 çıkarımlarında da yok, yani önceki `premium` (7) satırı çıkarımdan değil research archive'in başlangıç materyalinden geliyordu; alan 7'nin gerçekten kullanılmadığı mı yoksa çıkarıcı tarafından sadece yayımlanmadığı mı bilinmiyor). `audio` (`D86`): `fileName` **1**, `fileSha256` **2**, `mimetype` **3**, `waveform` **4** (bölüm 3.1). Dış `StickerPackMessage` alanları 1-22 2.27.2.2'de değişmedi.

`StickerPackOrigin`: `FIRST_PARTY` = 0, `THIRD_PARTY` = 1, `USER_CREATED` = 2 (enum değerleri 2.27.2.2 çıkarımı tarafından yayımlanmıyor, o yalnızca `UNSET` sentezliyor; değerler 2.26.41.6 yazısından kalıyor ve `first_party`/`third_party`/`user_created` string biçimleri `X/FVy` içinde yeniden bulundu).

### 5.2 Yerel depolama (found, `AbstractC149676Ty.java`, `C1888782f.java`, `C0R5.java`; 2.27.2.2: `X/0YA`, `X/0Y9`, okuyucu `X/DJL`)

| Tablo | Sütunlar |
|-------|-------|
| `message_sticker_pack` | `message_row_id`, `sticker_pack_id`, `pack_name`, `pack_description`, `publisher`, `tray_icon_file_name`, `image_data_hash`, `sticker_pack_size`, `sticker_pack_origin`; `pack_name` ve `publisher` üzerinde indekslenmiş |
| `message_sticker_pack_stickers` | `_id`, `message_row_id`, `file_name`, `is_animated`, `emojis`, `accessibility_label`, `is_lottie`, `mimetype`; **2.27.2.2'de değişti:** ayrıca `audio_file_name`, `audio_file_sha256`, `audio_mimetype`, `audio_waveform`; `message_row_id` üzerinde indeks `sticker_pack_stickers_message_row_id_index` |

2.27.2.2 okuyucusu (`GET_MESSAGE_STICKER_PACK_STICKERS`) `ORDER BY _id LIMIT ?` uygular ve paket sınırdan fazla satır tuttuğunda `sticker-pack-stickers-truncated-on-read` loglar; sınırın kaynağı bir config okumasıdır (çözülemedi). `message_sticker_pack` sütunları ve iki indeksi (`pack_name`, `publisher`) değişmedi. Bu, başlangıç materyalinin sürüm-2.26.34.4 işaretçisini (`StickerPackMessageMapper` / `message_sticker_pack`, sadece bir log string'i ile anılan) 2.26.41.6'nın somut sütun listesiyle değiştirir.

---

## 6. `stickerSyncRmrMessage` — 2.26.41.6 ve 2.27.2.2'de bulunmadığı doğrulandı

Alan 47 (`StickerSyncRMRMessage`: `filehash` repeated string, `rmrSource` string, `requestTimestamp` int64), 2.26.41.6 için `C30628DTw` (`Message` konteyneri) içinde **görünmüyor**: hiçbir alan numarası 47 ona eşlenmiyor ve decompile edilmiş ağaçta `StickerSyncRMR`/`stickerSyncRmr` içeren hiçbir sınıf veya string yok. Bu, başlangıç materyalinin alanın 2.26.36.1'de de zaten yok olduğuna dair kendi gözlemiyle eşleşiyor ve genişletiyor — beş derleme sonra bile yok. Kanıt sözleşmesine göre bu **gözlenen bir yokluktur**, doğrulanmış bir kaldırma değil: yeniden adlandırılmış, farklı bir proto'ya taşınmış veya tamamen düşürülmüş mü olduğu bilinmiyor. 2.27.2.2'de yeniden kontrol edildi: `Message` (`C0260DAz`) içinde alan 47 yok (Message düzeyindeki 46/48 komşuları `reactionMessage`/`interactiveResponseMessage`), ve tüketici smali ağacında `rg -i stickerSyncRmr` hiçbir şey döndürmüyor. Hâlâ yok.

`filehash`-anahtarlı bir tablo hâlâ var, ama ilgisiz bir amaç için: `RecentStickerDBStorage` (`C6VB`, `C17460jr`, `C6V8`), son kullanılanlar tepsisi için yerel olarak gönderilmiş/alınmış çıkartmaları dosya hash'ine göre takip eder — bu yerel bir defter tutmadır, hat senkron mesajı değildir ve onunla karıştırılmamalıdır.

---

## 7. Üçüncü taraf çıkartma paketi API'si

Bu, kamuya açık, kural olarak belgelenmiş bir entegrasyon yüzeyidir (`com.whatsapp.sticker.READ` izin ailesi); aşağıdakilerin tümü `AndroidManifest.xml`'de ve bunu destekleyen sınıflarda bulundu (found). 2.27.2.2'de yeniden doğrulandı (manifest ve smali): izin, her iki paket-ekleme bileşeni, `SEND_STICKER` aktivitesi, beyaz liste sağlayıcısı ve `whatsapp://stickerpack` host'u değişmedi; destekleyen sınıf id'leri döndü (rotated), alt bölüm başına çözüldü.

### 7.1 Manifest yüzeyi

| Bileşen | Bildirim |
|-----------|-------------|
| İzin | `com.whatsapp.sticker.READ` — WhatsApp sorgu yapmadan önce üçüncü taraf uygulamanın kendi content provider'ında gereken `android:readPermission` |
| Paket ekleme aktivitesi | `com.whatsapp.stickers.ui.thirdpartystickers.AddThirdPartyStickerPackActivity`, `exported="true"`, intent-filter `action com.whatsapp.intent.action.ENABLE_STICKER_PACK` + `category DEFAULT` |
| Paket ekleme eski takma ad | `activity-alias` `com.whatsapp.stickers.thirdpartystickers.AddThirdPartyStickerPackActivity` → aynı hedef (eski paket adına göre derlenmiş uygulamalar için korunmuş) |
| Tekil çıkartma gönderme aktivitesi | `com.whatsapp.stickers.command.send.SendStickerCommandActivity`, `exported="true"`, intent-filter `action com.whatsapp.intent.action.SEND_STICKER` + `category DEFAULT` + `data mimeType="image/webp"` |
| Beyaz liste kontrolü sağlayıcısı | `com.whatsapp.provider.sticker_whitelist_check` → `WhitelistPackQueryContentProvider`, `exported="true"` |
| Paket gönderim sağlayıcısı (2.27.2.2) | `com.whatsapp.provider.sticker_pack_submission` → `com.whatsapp.stickers.submission.StickerPackSubmissionProvider`, `exported="true"`, manifest izni yok; kodda güvenilir-çağıran kapılı, bkz. bölüm 7.7 |
| Derin bağlantı | `whatsapp://stickerpack` (`<data android:host="stickerpack" android:scheme="whatsapp"/>`); bu özel host için hedef aktivite/yönlendirme bu geçişte izole edilemedi (bilinmiyor) |

### 7.2 `ENABLE_STICKER_PACK` intent sözleşmesi (found, `AddThirdPartyStickerPackActivity`)

İstek ekstraları (`String`): `sticker_pack_id`, `sticker_pack_authority`, `sticker_pack_name`.

Herhangi bir şey getirilmeden önce doğrulama:
1. `getCallingActivity()` null olmamalı (intent, bir broadcast-tarzı başlatma değil, `startActivityForResult`'tan gelmelidir).
2. `PackageManager.resolveContentProvider(sticker_pack_authority, …)` bir sağlayıcıya çözülmelidir.
3. Çözülen sağlayıcının paketi, çağıran aktivitenin paketine eşit olmalıdır — **bir uygulama ancak kendisine ait authority'ler için kefil olabilir**.

Döndürülen `Intent` üzerindeki sonuç ekstraları (birisi): `add_successful=true`, `already_added=true`, `validation_error=<string>`, veya `user_cancelled=true` (kullanıcı ekleme iletişim kutusunu kapattı; 2.27.2.2: gerçek anahtar `user_cancelled` string'idir, önceki `CancelReason.USER_CANCELLED` yazımı bir decompiler etiketiydi). 2.27.2.2'de yeni `validation_error` metni: `sticker sound rejected` (bölüm 3.1). Yukarıdaki üç doğrulama adımı ve `cannot find the provider for authority: `, `does not own authority: `, `the calling activity package is null` string'leri `AddThirdPartyStickerPackActivity` içinde (2.27.2.2) yeniden bulundu.

### 7.3 Paket içerik-sağlayıcı sözleşmesi (found, `StickerContentProviderFetcher`/`C179697lN`, `C175327dG`; 2.27.2.2: metadata getirme `X/H2A` içinde, çıkartma getirme `X/H4U` içinde)

WhatsApp, üçüncü taraf bir paketi *çağıran uygulamanın kendi* sağlayıcısını verilen authority'de sorgulayarak okur, bu sağlayıcı üzerinde `readPermission == "com.whatsapp.sticker.READ"` ile korunur:

| URI | Döndürülen sütunlar |
|-----|-------------------|
| `content://<authority>/metadata/<identifier>` | `sticker_pack_identifier`, `sticker_pack_name`, `sticker_pack_publisher`, `sticker_pack_icon`, `android_play_store_link`, `ios_app_download_link`, `image_data_version`, `whatsapp_will_not_cache_stickers`, `animated_sticker_pack` |
| `content://<authority>/stickers/<identifier>` | `sticker_file_name`, `sticker_emoji`, `sticker_accessibility_text`; 2.27.2.2: ayrıca isteğe bağlı `sticker_sound_file_name` (bölüm 3.1) |
| `content://<authority>/stickers_asset/<identifier>/<filename>` | açılabilir akış (tepsi simgesi veya tekil çıkartma dosyası) |

Fetcher'da bulunan doğrulama: `authority`/`identifier`, geçersiz karakterleri reddeder; `identifier` ≤ 128 karakter; döndürülen `sticker_pack_identifier`, istenen identifier'ı yansıtmalıdır; `sticker_pack_icon` dosya adı ≤ 128 karakter; `android_play_store_link`, `play.google.com` içermelidir, `ios_app_download_link`, `itunes.apple.com` veya `apps.apple.com` içermelidir; `publisher`/`name` boş olmamalı ve ≤ 128 karakter; `tray` id boş olmamalı; çıkartma sayısı `[flag 17124, flag 17327]` aralığında olmalıdır (sözlük-token sınırları, sayısal değerler çözülemedi; 2.27.2.2: `X/H4U` içinde `0x42e4`/`0x43af` okunuyor); getirilen her çıkartma varlığı `(Math.min(animated ? 500 : 100, 1024) + 1) * 1024` bayt ile sınırlıdır = **103424** (statik, ~101 KB) veya **513024** (animasyonlu, ~501 KB); **2.27.2.2'de düzeltildi:** önceki "512512 (500.5 KB)" değeri bir aritmetik hatasıydı ve smali (`X/H4U`), saklanan dosya uzunluğunu bu değerin bir eksiğiyle karşılaştırır, yani kabul edilen en büyük dosya 103423 / 513023 bayttır; aşırı büyük bir dosya `sticker exceeds size limit` loglar ve `Sticker file exceeds size limit` fırlatır; okunamayan akışlar, dosya null olarak ayarlanıp düşürülür (2.26.41.6 okuması, yeniden kontrol edilmedi). Sağlayıcının paketinin getirme sırasında ortadan kaybolmasını işleyen eşleşen bir `app may have been deleted` / `third_party_sticker_app_deleted` yolu var (2.27.2.2'de yeniden bulundu, ayrıca `third_party_sticker_read_permission_missing` ve `third_party_sticker_pack_restricted`). 2.27.2.2'de ayrıca bulundu (`X/H2A`, `X/H4U`; 2.26.41.6 için kaydedilmedi): tepsi simgesi, yüksekliği ve genişliği kontrol edilen bir görsel olarak ayrıştırılmalıdır (boyutlar çözülemedi), boyut sınırı **50 KB**, ve PNG olmayan bir tepsi simgesi `third_party_sticker_tray_icon_non_png` olarak loglanır; çıkartma başına en fazla 3 emoji (bölüm 2.3).

Ayrı bir boolean bayrak (**13081**), zaten beyaz listeye alınmış bir paketin content provider'dan yeniden getirilip getirilmeyeceğini veya önbellekten sunulup sunulmayacağını kontrol eder ve bayrak **22198**, daha eski bir eşzamanlı iletişim-kutusu-odaklı ekleme akışı ile çıkartma-paketi önizleme ekranına doğrudan yönlendirme arasında geçiş yapar; bayrak **13711**, aktivite yerine content-provider kısayol yolu (bölüm 7.6) üzerinden kurulum yaparken iki dahili kurulum varyantı (`C175327dG.A00` vs `A01`) arasında seçim yapar (2.26.41.6 okumaları). **2.27.2.2'de değişti:** `AddThirdPartyStickerPackActivity`, `StickerCommandProvider` veya herhangi bir çıkartma sınıfında `0x3319` (13081), `0x56b6` (22198) veya `0x358f` (13711) için literal okuma kalmadı (üç id yalnızca `X/07U` varsayılan haritasında ve `X/08l`/`X/0E0` id tablolarında geçer; `0x358f` ayrıca ilgisiz QPL-olay switch'lerinde `X/8Sy`, `X/8UA` içinde de görünür). Davranışların kaldırılıp kaldırılmadığı veya farklı bir kapının arkasına taşınıp taşınmadığı bilinmiyor. (Kısayol yoluna ait önceki "bölüm 7.5" işaretçisi yanlıştı; doğrusu 7.6.)

### 7.4 `SEND_STICKER` intent sözleşmesi (found, `SendStickerCommandActivity`; 2.27.2.2: kontroller aktiviteden çıkıp `X/HYd`/`X/FVC` içine taşındı)

Veri: çağıran uygulamanın kendi sağlayıcısından, authority'si o çağıran pakete çözülmesi gereken bir `content://` URI'si. Referans verilen dosya tam olarak **512×512** WebP olarak çözülmeli ve ≤ **500000 bayt** olmalıdır; istemci bunu normal çıkartma hattı (hash, saklama, ekleme) üzerinden yeniden damgalar ve varsa şu `Intent` ekstralarını `Sticker` paket metadata'sı olarak ekler: `sticker_accessibility_text`, `sticker_pack_id`, `sticker_pack_name`, `sticker_pack_publisher`, `sticker_pack_ios_store_link`, `sticker_pack_play_store_link` (iki mağaza bağlantısı, bölüm 7.3'tekiyle aynı alan adı kontrolleriyle doğrulanır). 2.27.2.2 yeniden kontrolü: `0x200` (512), `0x7a120` (500000) ve `the sticker is not a 512px WebP` metni `X/HYd` içinde mevcut; aktivitenin kendi string'leri `no sticker uri`, `send_started`, `user_cancelled`'a indirgenir.

**2.27.2.2'de eklendi (found, 2.26.41.6 için kaydedilmedi):** URI incelenmeden önce `X/HYd` bir çağıran-güven kontrolü çağırır (`X/MKm.A03(callingPackage)`); güvenilmeyen bir paket `the calling package is not trusted` ile reddedilir. "Güvenilir", (paket adı, imzalama-sertifikası özeti) çiftinin bir allowlist nesnesinde (`X/MKQ`) olması demektir; allowlist içeriği okunmadı, bu yüzden hangi üçüncü taraf gönderenlerin geçtiği bilinmiyor. İkinci bir kapı, bir config nesnesi (`X/GKh`) kapalıyken `sending from Sticker Store is disabled` ile reddeder. Kalan kontroller 2.26.41.6 olanlardır, string olarak yeniden bulundu: `the sticker uri is not a content uri`, `the sticker uri has no authority`, `cannot find the provider for the sticker uri`, `the calling activity does not own the sticker uri authority`, `the sticker file could not be hashed`, `the sticker could not be stored`. Güven kapısının 2.27.2.2'de yeni mi yoksa yalnızca yeni fark edilmiş mi olduğu bilinmiyor.

### 7.5 Beyaz liste kontrolü sağlayıcısı (found, `WhitelistPackQueryContentProvider`; 2.27.2.2: değişmedi, `the calling package `, ` does not own the queried authority: `, `result` string'leri, MIME soneki `.is_whitelisted` yeniden bulundu, `ThirdPartyWhitelistedPacksStore` ile desteklenir)

`content://com.whatsapp.provider.sticker_whitelist_check/<match>?authority=<pkg-authority>&identifier=<pack-id>` — "bu paket zaten eklendi mi" sorusunu yanıtlayan, tek satırlı, tek sütunlu (`result`, `0`/`1`) bir cursor. Çağıran doğrulaması 7.2'yi yansıtır: çağıran paket, sorgulanan `authority`'ye sahip paketle eşleşmelidir. `getType()`'ın döndürdüğü MIME tipi: `vnd.android.cursor.item/vnd.com.whatsapp.provider.sticker_whitelist_check.is_whitelisted`.

### 7.6 Dahili çıkartma-komutu sağlayıcısı (found, `StickerCommandProvider`, `com.whatsapp.provider.sticker_command`, `exported="true"`; yalnızca tüketici: 2.27.2.2 Business manifest'inde `sticker_command` girdisi yok)

Yukarıdaki üçüncü taraf sözleşmesinin bir parçası değil — bu, WhatsApp'ın kendi UI/asistan yüzeyleri tarafından sorgulanan, WhatsApp'ın kendi sağlayıcısıdır, URI son-yol-bölümü dispatch'iyle:

| Yol | Davranış |
|------|-----------|
| `installPack?authority=&identifier=` | bölüm 7.3'teki aynı `C175327dG` getirme/doğrulama yolu üzerinden bir paket kurar, aktivite UI'sını atlayarak |
| `removePack?authority=&identifier=` | önceden eklenmiş bir paketi kaldırır |
| `generate?prompt=` | 2.26.41.6: AI çıkartma üretimi (bölüm 8); prompt uzunluğu, trim sonrası 3–200 karakter olmalıdır. **2.27.2.2: yok** |
| `availability` | 2.26.41.6: `{available, consent_required}` döndürür. **2.27.2.2: yok** |
| `image/<token>` (`openFile` üzerinden) | 2.26.41.6: üretilen bir çıkartmayı opak bir token ile geri akıtır. **2.27.2.2: yok** (sınıfta `openFile` ve `generate`/`availability`/`consent_required` string'leri yok) |

**2.27.2.2'de değişti (found):** sağlayıcının `query`'si yalnızca son yol bölümü `installPack` ve `removePack` üzerinde dispatch eder; diğer her şey `Unknown URI path` alır. İkisi de `authority` ve `identifier` sorgu parametrelerini alır (aksi halde `Missing authority` / `Missing identifier`) ve bir `result` sütunu döndürür; kurulum hataları `app restricted`, `validation failed`, `fetch failed`, `invalid pack` loglar. Dispatch'ten önce sağlayıcı güvenilir-çağıran kontrolünü uygular (`X/MKm`, paket artı imzalama-sertifikası özeti allowlist'i, bkz. bölüm 7.4); güvenilmeyen bir çağıran `X/Ql3.A00`'dan bir `SecurityException` alır. `AiStickerCommands` ve `C174467bs` tarzı uygunluk/onay sınıfları, 2.27.2.2 ağacında eski adları veya string'leri altında hiçbir yerde bulunamıyor.

### 7.7 Paket gönderim sağlayıcısı (2.27.2.2'de found, `StickerPackSubmissionProvider`)

2.26.41.6 yazısında yok; önceki varlık bilinmiyor. `com.whatsapp.provider.sticker_pack_submission`, `exported="true"`, manifest izni yok (hem tüketici hem Business manifest'inde mevcut). Salt-okunur (yazma girişimlerinde `Read-only surface`, bilinmeyen yollarda `Unknown URI path`):

| Yol | Davranış |
|------|-----------|
| `packs` yolunun `query`'si | sütunları `token`, `name`, `sticker_count` olan `MatrixCursor`, yerel olarak tutulan her paket için bir satır; liste, aşağıdaki kapı açık olmadıkça boştur |
| `tray` veya `pack` yaprağı olan bir paket token'ının `openFile`'ı (mod `r`) | PNG olarak yazılan tepsi simgesi (`StickerPackSubmissionWriter/writeTray`) veya paket ZIP'i (`Could not write the pack`); bilinmeyen bir token `Unknown token` verir |

Kapılar: 7.6'daki aynı güvenilir-çağıran kontrolü (`X/MKm` sonra `X/Ql3.A00`), artı AB prop **41021** (`0xa03d`, derlenmiş varsayılan **false**, `X/07U` varsayılan haritasında bulundu) ve ikinci bir çalışma zamanı kontrolü (`X/0qq.A07()`, anlamı çözülemedi). Yani varsayılan olarak sağlayıcı boş bir paket listesiyle yanıt verir. Amaç addan çıkarıldı (yerel paketleri güvenilir bir gönderim yüzeyine devretmek); hiçbir tüketici bulunamadı.

---

## 8. AI tarafından üretilen çıkartmalar (found, 2.26.41.6'da `AiStickerCommands`, `StickerCommandProvider`; 2.27.2.2'de GraphQL yolu)

`isAiSticker` (alan 20), bir `StickerMessage`'ı AI tarafından üretilmiş olarak işaretler; tip string'i `genai_sticker`'dır (bölüm 2.2; 2.27.2.2'de literal olarak yeniden bulundu). 2.26.41.6'da üretim, `generate` sağlayıcı yolu (7.6) üzerinden yerel-UI tarafından tetikleniyordu: herhangi bir üretim çağrısından önce uygunluk (`C174467bs.A00`) ve onay (`A02`) kapıları kontrol ediliyordu; sonuçlar, daha sonra `image/<token>` üzerinden çözülen opak `token`'lar listesi olarak geri geliyordu. Arka uç (cihaz üzerinde mi yoksa sunucu tarafı model mi) o kod yolundan bilinmiyordu.

**2.27.2.2'de değişti (found):** o sağlayıcı yolu artık yok (bölüm 7.6). AI çıkartma akışı, istemci açısından arka uç sorusunu yanıtlayan bir GraphQL yoludur: üretim isteği bir sunucu çağrısıdır (`found`; sunucu tarafında hangi modelin çalıştığı bilinmiyor).

| Öğe | Değer |
|------|-------|
| Kapı | AB prop **41928** (`0xa3c8`), `X/07U` (tüketici) ve Business `X/07H` içinde derlenmiş varsayılan **false**; giriş kapısı `X/6cN`; ayrıca `StickerFileCreator`, `X/H1t` (`sendComposedSticker`) ve AI çıkartma sanat deposu tarafından okunur, yani yalnızca giriş düğmesi değil, şemsiye bayraktır |
| Kullanıcı onayı | Meta AI Bot-TOS etkileşimi `INVOKE_TOS` kabul edilmiş olmalıdır |
| Uygunluk | GraphQL sorgusu `AiStickersEntryEligibilityQuery`, doc_id `30042812505336437` (istemci id'si `whatsapp-android-www`); önbelleğe alınmış boolean yanıt kapının parçasıdır |
| Oluşturma | mutation `AiStickerImagineCreateMutation`, doc_id `29246551025006770` (`Querys/graphql-diff-2.26.49.6-to-2.27.2.2.md`'ye göre 2.27.2.2'de yeni); değişkenler arasında `prompt`, `sticker_mode`, `sticker_style`, `intents_surface = "WHATSAPP_AI_STICKERS"` bulunur |
| Düzenleme | mutation `AiStickerImagineEditMutation`, doc_id `28485789394428525` (2.27.2.2'de yeni) |

Kanıt katmanı: operasyon adları ve yüzey string'i smali içinde found, üç doc_id gönderilen kalıcı-sorgu tablosunda (`assets/whatsapp-android-www_client_persist_ids.json`) found, hiçbir zaman bir sunucuda tested değil; sonuç tipi adlarının (`XFBGenAIImagineResultSuccess`, `...GenericError`, `GenAIImagineResultRateLimitForNewAppError`) ötesindeki yanıt şekilleri unknown. Kaynak: research archive `Etc/dev-beta-features-2.27.2.2/deep/g39.md`.

---

## 9. Çıkartma araması (found, `StickerSearchManager`, `EmojiGroupMapper`, bağlamsal-öneri paketi)

Tamamen yerel, bir sunucu sorgusu değil. `StickerSearchManager.A00`, serbest metin bir sorgu alır, bunu `EmojiGroupMapper` aracılığıyla bir emoji karakter kümesine çözer, bunları boşlukla ayrılmış bir string'e birleştirir ve bu string'i her `StickerMessage`/paket `Sticker`'ının **yerel olarak depolanmış** `emojis` alanına (bölüm 2.3) artı son kullanılan/öne çıkan adaylara karşı eşleştirir, sonuçları "tam emoji eşleşmesi" ile "diğer" kovalarına ayırır ve bir sözlük-token sonuç sınırına (bayrak **22573**; 2.27.2.2: `0x582d` hâlâ `StickerSearchManager$performSearch$2` ve `X/5AQ` içinde okunuyor) kırpar. Ayrı bir `includeAvatarResults` bayrağı, avatar çıkartmalarının katılıp katılmayacağını kontrol eder, kendi uygunluk kontrolünün arkasında korunur. Bu, proto'nun `emojis` string alanının istemci tarafı arama indeks anahtarı olduğunu — sadece görüntüleme amaçlı bir etiket değil — doğrular ve "olabilir… bilinmiyor" statüsünden found'a yükseltir.

---

## 10. Medya şifrelemesi (bağlantı, tekrarlanmıyor)

Her çıkartma taşıyan medya referansı (`stickerMessage`, `stickerPackMessage`, bunların küçük resimleri), [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md)'de belgelenen aynı medya hattından geçer: 32 baytlık rastgele medya anahtarı, HKDF-80 (`sticker` için `WhatsApp Image Keys`, `sticker-pack` için `WhatsApp Sticker Pack Keys`, paket küçük resmi için `WhatsApp Sticker Pack Thumbnail Keys`, `WhatsApp Image Thumbnail Keys`-tarzı işleme burada kullanılmıyor — çıkartma ve paket küçük resimlerinin kendi özel bilgi string'leri var), AES-CBC + 10 baytlık kesilmiş HMAC-SHA256, `fileSha256`/`fileEncSha256`, `media_conn` tarafından verilen host'lar ve `/mms/<type>/<hash>` yükleme URL şekli. Çıkartmaya özel hiçbir şey bunların hiçbirini değiştirmiyor; tam türetme, tekrar deneme ve hata-kodu tabloları için o raporun 2–9. bölümlerine bakın.

---

## 11. Özellik bayrakları (çağrı noktalarında okunduğu gibi id'ler; adlar çözülemedi; 2.27.2.2 smali'sine karşı yeniden kontrol edildi, farklar satır içinde)

| Bayrak | Yer | Kontrol ettiği |
|------|-------|----------|
| **1900** | `C161826tK` ctor (2.27.2.2: `X/Fm2`, ayrıca `X/Fm3`, `X/GnP`, `X/HaM`) | girdi başına ve toplam paket-ZIP çıkarma boyutu bütçesi (KB); 2.27.2.2 derlenmiş varsayılan 1024 |
| **13081** | `AddThirdPartyStickerPackActivity` (2.26.41.6) | zaten beyaz listeye alınmış üçüncü taraf paket için yeniden getirme vs. önbellek; **2.27.2.2: çağrı noktası bulunamadı**, id yalnızca `X/07U`/`X/08l`/`X/0E0` içinde |
| **13711** | `StickerCommandProvider`, `AddThirdPartyStickerPackActivity` (2.26.41.6) | kurulum-yolu varyantını seçer (`C175327dG.A00` vs `A01`); **2.27.2.2: çıkartma çağrı noktası bulunamadı** |
| **17124** / **17327** | `StickerContentProviderFetcher` (2.27.2.2: `X/H4U`, 17327 ayrıca `X/HIL`) | üçüncü taraf paketten kabul edilen min / maks çıkartma sayısı |
| **22198** | `AddThirdPartyStickerPackActivity` (2.26.41.6) | eşzamansız iletişim-kutusu-odaklı ekleme akışı vs. doğrudan önizleme-ekranı yönlendirmesi; **2.27.2.2: çağrı noktası bulunamadı** |
| **22573** | `StickerSearchManager` (2.27.2.2: yeniden bulundu) | yerel arama sonuç sınırı |
| **41928** | `X/6cN` ve diğerleri (2.27.2.2) | AI çıkartma şemsiye kapısı, varsayılan false (bölüm 8); katalog adı olmayan gerçek bir AB prop id'si |
| **41021** | `StickerPackSubmissionProvider` (2.27.2.2) | `packs` listelemesi için kapı, varsayılan false (bölüm 7.7) |

---

## 12. Baileys (`baron-baileys-v2`, kaynak okundu, hiçbir şey test edilmedi)

| Yön | Baileys | Android 2.26.41.6 |
|--------|---------|-------------------|
| `Message.StickerMessage` alanları | `audioMessage` (26, `oneof audio`) dahil aynı alan kümesi — proto kaynağı, decompile edilmiş 2.26.41.6 düzeniyle alan-alan eşleşiyor | aynı (bölüm 2.1) |
| `Message.StickerPackMessage` alanları | aynı alan kümesi (1–22) | aynı (bölüm 5.1) |
| Çıkartma gönderme | `prepareWAMessageMedia({ sticker })`, genel medya-hazırlama yolu (`MmsType` `sticker`, Image HKDF bilgisi) üzerinden `stickerMessage` oluşturur; `stickerAudio` seçeneği, hazırlanmış bir `audioMessage`'ı `m.stickerMessage.audioMessage` üzerine ekler | [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md) bölüm 17'ye göre aynı medya hattı |
| Paket gönderme | `stickerPackMessage`/`stickerPack` girdisi, ek doğrulama olmadan `StickerPackMessage.fromObject` üzerinden geçirilir | istemci, kendi oluşturduğu bir paketi kabul etmeden önce ek olarak ZIP çıkarıcı ve DB kısıtlamaları (bölüm 5, 6) üzerinden doğrular |
| Çözümleme | `decode-wa-message.js`, `isAvatar`→`avatar_sticker`, `isAiSticker`/`isGenAI`→`genai_sticker` eşler; `messages-send.js`, giden tip string'ini türetirken `isLottie`→`1p_sticker`'ı `isAvatar`/düz `sticker`'dan önce eşler | aynı üç mesaj-tipi string'i Android analitik dispatch'inde bulundu (`avatar_sticker`, `genai_sticker`, artı `1p_sticker`/`user_created_sticker`); kesin Android öncelik sırası doğrulanmadı (bölüm 2.2) |
| Üçüncü taraf paket intent'leri/sağlayıcıları | uygulanmamış — Baileys'in Android `Intent`/`ContentProvider` yüzeyi yok | tam yüzey, bölüm 7 (2.27.2.2: artı `sticker_pack_submission`, bölüm 7.7) |
| `lottieStickerMessage` / `audioStickerMessage` / `audioStickerPackMessage` sarmalayıcıları | sadece proto içinde çıplak bir `FutureProofMessage` alanı olarak mevcut (142, 2.27.2.2 için Baileys kaynağında yeniden okunmadı); özel bir kodlayıcı/çözücü yolu bulunamadı | aynı çıplak zarf, alan-özel işleme de bulunamadı (bölüm 3) |

---

## 13. Hata durumları

| Semptom | Neden | Çözüm |
|---------|-------|-----|
| `ENABLE_STICKER_PACK`, "cannot find the provider for authority" `validation_error`'ı döndürür | üçüncü taraf uygulamanın `authority` string'i kurulu hiçbir sağlayıcıya çözülmüyor | çıkartma-paketi yayınlayan uygulama, o tam authority altında kendi sağlayıcısını bildirmeli ve dışa aktarmalıdır |
| `ENABLE_STICKER_PACK`, "does not own authority" döndürür | çağıran paket, çözülen sağlayıcının paketinden farklı | bir uygulama ancak kendi paketi içindeki authority'ler için kefil olabilir |
| Paket ekleme "sticker count should be between X and Y" ile sessizce başarısız olur | paketin `stickers` sorgusu `[flag 17124, flag 17327]` dışında bir satır sayısı döndürdü | üçüncü taraf `/stickers/<id>` cursor'ını sunucu tarafında yapılandırılmış sınırlar içinde tut |
| `SafeZipEntrySaver: File being unzipped is too big` / "Too many files to unzip" | paket ZIP'i girdi-başına/toplam bayt bütçesini veya 65-girdi sınırını aşıyor | paketi küçültün veya çıkartmaları paketlere bölün |
| `tray image name invalid` / ad uzunluğu hatası | üçüncü taraf `sticker_pack_icon`, geçersiz karakterler içeriyor veya 128 karakteri aşıyor | tepsi dosya adını temizleyin ve kısaltın |
| `StickerPackZipEntrySaver/file in zip is not valid` | çıkarılan bir girdinin koklanmış içerik tipi, iddia edilen uzantısı/MIME'ı ile eşleşmiyor | baytları `png`/`webp`/`was` ile gerçekten eşleşen girdiler gönderin |
| `the sticker is not a 512px WebP` (`SEND_STICKER`) | tekil-çıkartma intent'inin görseli tam olarak 512×512 değil | intent'i göndermeden önce yeniden boyutlandırın |
| `the calling package is not trusted` (`SEND_STICKER`, 2.27.2.2) | çağıran paket/imzalama-sertifikası çifti istemcinin güvenilir-çağıran allowlist'inde değil | çağıran tarafta yapılacak bir şey yok; allowlist içeriği bilinmiyor |
| `sticker sound rejected` (`ENABLE_STICKER_PACK`, 2.27.2.2) | bir paketin `sticker_sound_file_name` girdisi ses kontrollerinden geçemedi | ses girdisini bırakın veya düzeltin (sınırlar bölüm 3.1'de; kesin ses doğrulaması izlenmedi) |
| `emoji count exceed limit, sticker name:` (2.27.2.2) | bir çıkartmada 3'ten fazla `sticker_emoji` girdisi | çıkartma başına en fazla 3 emoji |

---

## 14. Temel ayrımlar

| Karıştırılmamalı | Gerçek |
|----------------|------|
| `StickerMessage.audioMessage` (alan 26) vs. `Message.audioStickerMessage` (alan 134) | öncesi, bir çıkartma gönderimi içinde gömülü, doğrulanmış bir `AudioMessage`'dır; sonrası, bu derlemeye yeni gelen, hâlâ opak, ayrı bir üst seviye sarmalayıcı alandır |
| `isLottie` (çıkartma başı bayrak) vs. `Message.lottieStickerMessage` (alan 74 sarmalayıcı) | bayrak, somut, found bir dosya formatına (`animation/animation.json` içeren `.was` ZIP) bağlıdır; sarmalayıcı alanın iç içe yükü hâlâ çözülmedi — aynı mekanizma oldukları gösterilmedi |
| `stickerSyncRmrMessage` (hat mesajı, yok) vs. `RecentStickerDBStorage` (`filehash`-anahtarlı yerel tablo) | öncesi bu derlemede hat üzerinde artık mevcut değil; sonrası, aynı zamanda dosya hash'ine göre anahtarlanan, ilgisiz bir yerel defter tutmadır |
| Üçüncü taraf paket sözleşmesi (bölüm 7.2–7.5, harici uygulamanın sağlayıcısı) vs. `StickerCommandProvider` (bölüm 7.6, WhatsApp'ın kendi sağlayıcısı) | her ikisi de "authority+identifier ile bir paket kurabilir", ama öncesi WhatsApp'ın *başka bir uygulamanın* sağlayıcısını okuması, sonrası WhatsApp'ın kendi aktivite UI'sı etrafındaki dahili kısayoludur |
| AI çıkartma üretimi (`isAiSticker`, GenAI akışı) vs. üçüncü taraf AI/çıkartma uygulamaları | öncesi, WhatsApp'ın kendi uygulama içi özelliğidir (2.26.41.6: `StickerCommandProvider`'ın arkasında; 2.27.2.2: GraphQL `AiStickerImagine*` operasyonlarının arkasında); üçüncü taraf content-provider sözleşmesiyle hiçbir ilgisi yoktur |

---

## 15. Akış: üçüncü taraf bir çıkartma paketi ekleme

```
[Third-party app]  exports ContentProvider at authority X, readPermission=com.whatsapp.sticker.READ
     │  startActivityForResult(ACTION_ENABLE_STICKER_PACK, extras: sticker_pack_id, sticker_pack_authority=X, sticker_pack_name)
     ▼
[AddThirdPartyStickerPackActivity]  getCallingActivity() != null?
     │  resolveContentProvider(X) exists?  calling package == provider's package?
     ▼  (all pass)
[StickerContentProviderFetcher]  query content://X/metadata/<id>
     │  validate identifier echo, name/publisher length, tray icon name, store links
     ▼
[StickerContentProviderFetcher]  query content://X/stickers/<id>  (sticker_file_name, sticker_emoji, sticker_accessibility_text)
     │  validate count in [flag 17124, flag 17327], accessibility text ≤ 125/250 chars
     ▼
[StickerContentProviderFetcher]  openInputStream content://X/stickers_asset/<id>/<file>  per sticker + tray icon
     │  cap ~101 KB (static) / ~501 KB (animated) per asset (2.27.2.2 correction, section 7.3)
     ▼
[Client]  store pack + stickers, mark whitelisted (ThirdPartyWhitelistedPacksStore)
     │
     ▼
[AddThirdPartyStickerPackActivity]  result Intent: add_successful=true | already_added=true | validation_error=<reason>
     │
     ▼
[Third-party app]  onActivityResult()
```

---

## 16. Bilinmeyenler

| Öğe | Durum |
|------|--------|
| `lottieStickerMessage` (74), `audioStickerMessage` (134) ve `audioStickerPackMessage` (142)'nin iç içe yükü | alanlar mevcut, genel `FutureProofMessage` sarmalayıcı, içeriği çözülemedi (2.27.2.2) |
| `sticker` vs. `1p_sticker` vs. `user_created_sticker` tip string'leri için kesin Android önceliği | sadece analitik bytecode eşlemesi bulundu, seçici fonksiyon bulunamadı |
| `StickerMessage`/`Sticker` üzerindeki `premium` alanı (24) | tüketici bulunamadı |
| Sözlük-token bayrakları 17124, 17327, 22573'ün ardındaki sayısal değerler | token id'leri bulundu, canlı değerler statik olarak çözülemedi; 1900'ün derlenmiş varsayılanı 1024 (2.27.2.2), sunucu değeri bilinmiyor |
| `whatsapp://stickerpack` derin bağlantısının hedef aktivitesi | host, manifest'in genel derin-bağlantı intent-filter'ında bildirilmiş; hangi dahili ekranın bunu tükettiği izole edilemedi |
| AI çıkartma üretim arka ucu | 2.27.2.2: sunucu GraphQL operasyonları (bölüm 8); model, yanıt şekli ve uygunluk kuralları bilinmiyor |
| `SEND_STICKER`, `sticker_command`, `sticker_pack_submission` arkasındaki güvenilir-çağıran allowlist'i (2.27.2.2) | (paket, sertifika özeti) allowlist'i `X/MKQ` okunmadı; hangi çağıranların geçtiği bilinmiyor |
| AB prop 41021'in ve `X/0qq.A07()`'nin tüketicileri ve anlamı; `sticker_pack_submission`'ı kimin çağırdığı | bulunamadı |
| İç içe `Sticker` üzerindeki `premium` (7) ve `StickerMessage` üzerindeki `premium` (24)'ün herhangi bir hat davranışı taşıyıp taşımadığı | alan 24 2.27.2.2 şemasında mevcut (tüketici araması tekrarlanmadı); alan 7 çıkarım tarafından yayımlanmıyor |
| Sunucunun kendi paket boyutu/sayısı sınırlarını istemcinin ötesinde uygulayıp uygulamadığı | sunucu tarafı, bilinmiyor |
| `stickerSyncRmrMessage`'ın kaderi (yeniden adlandırıldı, taşındı veya düşürüldü) | 2.26.36.1'den 2.26.41.6'ya kadar ve 2.27.2.2'de tekrar hat proto'sunda yok olduğu doğrulandı; kaldırma doğrulanmadı |
| Trafik | hiçbir şey yakalanmadı; dinamik test yok |
