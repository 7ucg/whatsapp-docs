<!-- src-sha1: 7acc621504e5e1547a3f60c6e44c4075910aabad -->
# WhatsApp Wire-Mesaj Kataloğu — Full RE Report
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** research archive deposunda belgelenen 114 wire mesajının kataloğu (en üst düzey protobuf `Message` içindeki `Message.<field>`): 2.27.2.2 proto çıkarımından yeniden okunan alan numaraları ve proto tipleri, anahtar alanlar, grup, kanıt katmanı, çalıştırılabilir kullanım örnekleri, konu raporlarına çapraz bağlantılar; 2.27.2.2'de bulunan ancak henüz kataloglanmamış alanlar; research archive deposunun `Messages/` + research-archive index içeriğinden üretilmiştir

---

## 1. Genel bakış

Bir WhatsApp istemcisinin bir mesaja koyduğu her yük tipi, en üst düzey protobuf `Message`'ın bir alanıdır (2.27.2.2 tüketici sürümünde `C0260DAz`, Business'ta `C0175CTq`; `found`, `Tools/proto-extractor/research/2.27.2.2/`). `Message` kapsayıcısı 2.27.2.2'de **119 alan** bildirir (Business: 119). Research archive bunların **114** tanesini `Messages/<name>/` girdisi olarak belgeler (info, attributes, schema, çalıştırılabilir `usages/`); bu sayfa o kataloğun dizinidir. Mesaj başına yazıları tekrarlamaz: yönlendirme bilgilerini (alan numarası, proto tipi, anahtar alanlar), kanıt katmanını, kaç çalıştırılabilir kullanım örneği olduğunu ve mesajı hangi konu raporunun ayrıntılı ele aldığını verir.

| Olgu | Değer | Katman |
|------|-------|------|
| Bildirilen `Message` alanları, 2.27.2.2 tüketici | 119 (sınıf `C0260DAz`) | `found` |
| Bildirilen `Message` alanları, 2.27.2.2 Business | 119 (sınıf `C0175CTq`) | `found` |
| Research archive'de kataloglanan | 114 (111'i 2.27.2.2'de var, 3'ü yok) | `found` |
| 2.27.2.2'de bildirilen ancak kataloglanmayan | 8 (bölüm 5) | `found` |
| Çalıştırılabilir kullanım örnekleri (`usages/*/send.js`) | 114 mesajda 185; 4 mesajda birden fazla | `found` (dosyalar mevcut) |
| En az bir test edilmiş kullanımı olan mesajlar | 1 (`richResponseMessage`; 15 kullanım, 2.26.34.4'te cihazda render) | `tested` |
| Bir konu raporuna çapraz bağlı mesajlar | 114'ün 67'si | - |
| Alan numarası uyuşmazlıkları, research archive ve 2.27.2.2 proto'su | 0 | `found` |

2.27.2.2 proto'su **gizlenmiş adlı** (obfuscated-name) çıkarımdır: alan adları ve numaraları gerçektir (protobuf-lite info dizelerinden kurtarılmıştır), sınıf adları ise her derlemede değişir. Burada gösterilen sınıf kimlikleri yalnızca 2.27.2.2'ye aittir; 2.26.49.6'da farklıydı ve yine değişecektir.

İlgili raporlar: [WA_MESSAGE_STANZA_EXTENSIONS](./WA_MESSAGE_STANZA_EXTENSIONS.md) bu yüklerin çevresindeki `<message>` XML stanza'sını, [WA_MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) `messageSecret` / `secretEncryptedMessage` katmanını, [WA_BINARY_NODE_ENCODING](./WA_BINARY_NODE_ENCODING.md) aktarım kodlamasını ele alır. Bu katalog, `Message.<field>` başına dizinlenen tek rapordur.

---

## 2. Katalog nasıl okunur

| Sütun | Anlamı |
|--------|---------|
| Name | Research archive kısa adı = `Message` içindeki alan adı (lowerCamelCase, proto'nun yazdığı gibi; `callLogMesssage` üçlü `s`'yi korur) |
| Wire path | 2.27.2.2 proto'sundaki **alan numarasıyla** `Message.<field>`. 2.27.2.2'de bulunmayan mesajların satırları, research archive'deki eski WAProto'nun numarasını taşır |
| Proto type | Alanın 2.27.2.2'deki tipi: `name_map.json` gizlenmiş sınıfı çözüyorsa okunabilir ad ve ardından backtick içinde gizlenmiş kimlik, proto zaten okunabilir ad kullanıyorsa yalın `Name`, çözülemediyse yalın gizlenmiş kimlik. `[]` = repeated |
| Key fields | O tipin ilk beş alanı ad ve **numara** olarak (`[]` = repeated), kalanlar için `+N`. `FutureProofMessage` tek alanlı bir sarmalayıcıdır (`message_` **1**, çıkarılan ad): gerçek yük içindedir, bkz. bölüm 4 |
| Group | Elle atanmış konu grubu (research archive'de grup özniteliği yoktur); önce gruba, sonra alan numarasına göre sıralı |
| Tier | Satırın kanıt katmanı. Alan numarası, tip ve anahtar alanlar `found`'dır (statik, proto çıkarımı). `tested` yalnızca bir kullanım çalışma zamanı render'ını kaydettiğinde görünür. Davranış, render, sunucu kabulü ve mesajı kimin gönderebileceği, mesaj başına info.md aksini söylemedikçe `inferred` veya `unknown`'dır |
| Usages | `Messages/<name>/usages/<case>/` dizinlerinin sayısı (her biri çalıştırılabilir bir `snowi.sendjson` örneği). Yalnızca sayı: kod research archive'de kalır ve burada çoğaltılmaz |
| Archive ver. | Mesajın info.md dosyasının bir bölüm başlığında veya `research_versions` içinde andığı en yeni sürüm; `WAProto` = yalnızca eski WAProto metni. 2.27.2.2'den eski info.md içeriği bu sayfa için **yeniden okunmadı**, yalnızca numaralar ve tipler okundu |
| Docs | Bu depoda alan adını en az iki kez anan raporlar (ilk ikisi); yoksa `-`. Bir anış tam bir yazı değildir |

Bir `found` satırını, istemcinin o mesajı gönderebileceğinin kanıtı saymayın: bunların çoğu sunucu veya istemci kaynaklı kontrol mesajlarıdır ve burada hiçbir şey canlı bir sunucuya gönderilmedi (bkz. bölüm 7).

---

## 3. Katalog

| Name | Wire path | Proto type (2.27.2.2) | Key fields | Group | Tier | Usages | Archive ver. | Docs |
|------|-----------|-----------------------|------------|-------|------|--------|------------|------|
| `conversation` | `Message.conversation` **1** | `string` | scalar | Metin ve medya | `found` | 1 | WAProto | - |
| `imageMessage` | `Message.imageMessage` **3** | `DAZ` | url **1**, mimetype **2**, caption **3**, fileSha256 **4**, fileLength **5**, +24 | Metin ve medya | `found` | 1 | 2.26.49.6 | [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md), [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `extendedTextMessage` | `Message.extendedTextMessage` **6** | `C0238DAa` | text **1**, matchedText **2**, description **5**, title **6**, textArgb **7**, +26 | Metin ve medya | `found` | 1 | 2.26.49.6 | [INTEROP](./WA_INTEROP.md) |
| `documentMessage` | `Message.documentMessage` **7** | `DAW` | url **1**, mimetype **2**, title **3**, fileSha256 **4**, fileLength **5**, +17 | Metin ve medya | `found` | 1 | 2.26.49.6 | - |
| `audioMessage` | `Message.audioMessage` **8** | `DAO` | url **1**, mimetype **2**, fileSha256 **3**, fileLength **4**, seconds **5**, +12 | Metin ve medya | `found` | 1 | 2.26.49.6 | [STICKERS](./WA_STICKERS.md) |
| `videoMessage` | `Message.videoMessage` **9** | `C0239DAb` | url **1**, mimetype **2**, fileSha256 **3**, fileLength **4**, seconds **5**, +26 | Metin ve medya | `found` | 1 | 2.26.49.6 | - |
| `documentWithCaptionMessage` | `Message.documentWithCaptionMessage` **53** | `FutureProofMessage` | message_ **1** | Metin ve medya | `found` | 1 | 2.26.49.6 | [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `ptvMessage` | `Message.ptvMessage` **66** | `C0239DAb` | url **1**, mimetype **2**, fileSha256 **3**, fileLength **4**, seconds **5**, +26 | Metin ve medya | `found` | 1 | 2.26.49.6 | [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md), [INTEROP](./WA_INTEROP.md) |
| `albumMessage` | `Message.albumMessage` **83** | `C0177D7r` | caption **1**, expectedImageCount **2**, expectedVideoCount **3**, contextInfo **17** | Metin ve medya | `found` | 1 | 2.26.49.6 | - |
| `spoilerMessage` | `Message.spoilerMessage` **118** | `FutureProofMessage` | message_ **1** | Metin ve medya | `found` | 1 | 2.26.49.6 | - |
| `musicMessage` | `Message.musicMessage` **129** | `C00175hw` | embeddedMusic **1**, songUri **2**, artworkUri **3**, style **4**, contextInfo **5**, +1 | Metin ve medya | `found` | 1 | 2.26.49.6 | - |
| `contactMessage` | `Message.contactMessage` **4** | `ContactMessage` | displayName **1**, vcard **16**, contextInfo **17**, isSelfContact **18** | Konum ve kişiler | `found` | 1 | WAProto | - |
| `locationMessage` | `Message.locationMessage` **5** | `LocationMessage` | degreesLatitude **1**, degreesLongitude **2**, name **3**, address **4**, url **5**, +7 | Konum ve kişiler | `found` | 1 | WAProto | - |
| `contactsArrayMessage` | `Message.contactsArrayMessage` **13** | `ContactsArrayMessage` | displayName **1**, contacts[] **2**, contextInfo **17** | Konum ve kişiler | `found` | 1 | WAProto | - |
| `liveLocationMessage` | `Message.liveLocationMessage` **18** | `LiveLocationMessage` | degreesLatitude **1**, degreesLongitude **2**, accuracyInMeters **3**, speedInMps **4**, degreesClockwiseFromMagneticNorth **5**, +5 | Konum ve kişiler | `found` | 1 | WAProto | - |
| `requestPhoneNumberMessage` | `Message.requestPhoneNumberMessage` **54** | `RequestPhoneNumberMessage_C0050D2r` | contextInfo **1** | Konum ve kişiler | `found` | 1 | 2.26.49.6 | - |
| `requestLocationMessage` | `Message.requestLocationMessage` **136** | `RequestPhoneNumberMessage` | contextInfo **1** | Konum ve kişiler | `found` | 1 | 2.26.49.6 | - |
| `stickerMessage` | `Message.stickerMessage` **26** | `StickerMessage` | url **1**, fileSha256 **2**, fileEncSha256 **3**, mediaKey **4**, mimetype **5**, +18 | Çıkartmalar | `found` | 1 | 2.26.49.6 | [STICKERS](./WA_STICKERS.md) |
| `stickerSyncRmrMessage` | `Message.stickerSyncRmrMessage` (**47** WAProto) | 2.27.2.2 proto'sunda yok | - | Çıkartmalar | `found` (eski WAProto) / 2.27.2.2'de yok | 1 | 2.26.36.1 | [STICKERS](./WA_STICKERS.md) |
| `lottieStickerMessage` | `Message.lottieStickerMessage` **74** | `FutureProofMessage` | message_ **1** | Çıkartmalar | `found` | 1 | WAProto | [STICKERS](./WA_STICKERS.md) |
| `stickerPackMessage` | `Message.stickerPackMessage` **86** | `StickerPackMessage` | stickerPackId **1**, name **2**, publisher **3**, stickers[] **4**, fileLength **5**, +17 | Çıkartmalar | `found` | 1 | WAProto | [STICKERS](./WA_STICKERS.md) |
| `reactionMessage` | `Message.reactionMessage` **46** | `ReactionMessage` | key **1**, text **2**, groupingKey **3**, senderTimestampMs **4** | Tepkiler, yorumlar, düzenlemeler, sabitlemeler | `found` | 1 | 2.26.49.6 | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `keepInChatMessage` | `Message.keepInChatMessage` **51** | `KeepInChatMessage` | key **1**, keepType **2**, timestampMs **3** | Tepkiler, yorumlar, düzenlemeler, sabitlemeler | `found` | 1 | 2.26.49.6 | - |
| `encReactionMessage` | `Message.encReactionMessage` **56** | `C0145D6k` | targetMessageKey **1**, encPayload **2**, encIv **3** | Tepkiler, yorumlar, düzenlemeler, sabitlemeler | `found` | 1 | WAProto | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `editedMessage` | `Message.editedMessage` **58** | `FutureProofMessage` | message_ **1** | Tepkiler, yorumlar, düzenlemeler, sabitlemeler | `found` | 1 | WAProto | [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `pinInChatMessage` | `Message.pinInChatMessage` **63** | `PinInChatMessage` | key **1**, type **2**, senderTimestampMs **3** | Tepkiler, yorumlar, düzenlemeler, sabitlemeler | `found` | 1 | WAProto | - |
| `encCommentMessage` | `Message.encCommentMessage` **71** | `C0143D6i` | targetMessageKey **1**, encPayload **2**, encIv **3** | Tepkiler, yorumlar, düzenlemeler, sabitlemeler | `found` | 1 | WAProto | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `commentMessage` | `Message.commentMessage` **77** | `CommentMessage` | message_ **1**, targetMessageKey **2** | Tepkiler, yorumlar, düzenlemeler, sabitlemeler | `found` | 1 | WAProto | [META_AI](./WA_META_AI.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `pollCreationMessage` | `Message.pollCreationMessage` **49** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Anketler ve sorular | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollUpdateMessage` | `Message.pollUpdateMessage` **50** | `PollUpdateMessage` | pollCreationMessageKey **1**, vote **2**, metadata **3**, senderTimestampMs **4** | Anketler ve sorular | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `pollCreationMessageV2` | `Message.pollCreationMessageV2` **60** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Anketler ve sorular | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md), [GROUPS_AND_COMMUNITIES](./WA_GROUPS_AND_COMMUNITIES.md) |
| `pollCreationMessageV3` | `Message.pollCreationMessageV3` **64** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Anketler ve sorular | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollResultSnapshotMessage` | `Message.pollResultSnapshotMessage` **88** | `PollResultSnapshotMessage` | name **1**, pollVotes[] **2**, contextInfo **3**, pollType **4** | Anketler ve sorular | `found` | 1 | WAProto | [POLLS](./WA_POLLS.md) |
| `pollCreationOptionImageMessage` | `Message.pollCreationOptionImageMessage` **90** | `FutureProofMessage` | message_ **1** | Anketler ve sorular | `found` | 2 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollCreationMessageV4` | `Message.pollCreationMessageV4` **93** | `FutureProofMessage` | message_ **1** | Anketler ve sorular | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `questionMessage` | `Message.questionMessage` **101** | `FutureProofMessage` | message_ **1** | Anketler ve sorular | `found` | 1 | 2.26.49.6 | - |
| `questionReplyMessage` | `Message.questionReplyMessage` **106** | `FutureProofMessage` | message_ **1** | Anketler ve sorular | `found` | 1 | 2.26.49.6 | - |
| `questionResponseMessage` | `Message.questionResponseMessage` **107** | `D5B` | key **1**, text **2** | Anketler ve sorular | `found` | 1 | 2.26.49.6 | - |
| `pollCreationMessageV5` | `Message.pollCreationMessageV5` **111** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Anketler ve sorular | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollResultSnapshotMessageV3` | `Message.pollResultSnapshotMessageV3` **115** | `PollResultSnapshotMessage` | name **1**, pollVotes[] **2**, contextInfo **3**, pollType **4** | Anketler ve sorular | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollCreationMessageV6` | `Message.pollCreationMessageV6` **119** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Anketler ve sorular | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollAddOptionMessage` | `Message.pollAddOptionMessage` **121** | `PollAddOptionMessage` | pollCreationMessageKey **1**, addOption **2**, metadata **3** | Anketler ve sorular | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `eventMessage` | `Message.eventMessage` **75** | `EventMessage` | contextInfo **1**, isCanceled **2**, name **3**, description **4**, location **5**, +7 | Etkinlikler | `found` | 1 | WAProto | [EVENTS](./WA_EVENTS.md) |
| `encEventResponseMessage` | `Message.encEventResponseMessage` **76** | `EncEventResponseMessage` | eventCreationMessageKey **1**, encPayload **2**, encIv **3** | Etkinlikler | `found` | 1 | WAProto | [EVENTS](./WA_EVENTS.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `eventCoverImage` | `Message.eventCoverImage` **85** | `FutureProofMessage` | message_ **1** | Etkinlikler | `found` | 1 | WAProto | [EVENTS](./WA_EVENTS.md) |
| `eventInviteMessage` | `Message.eventInviteMessage` **122** | `DA7` | contextInfo **1**, eventId **2**, eventTitle **3**, jpegThumbnail **4**, startTime **5**, +8 | Etkinlikler | `found` | 1 | 2.26.49.6 | [EVENTS](./WA_EVENTS.md) |
| `call` | `Message.call` **10** | `DA6` | callKey **1**, conversionSource **2**, conversionData **3**, conversionDelaySeconds **4**, ctwaSignals **5**, +8 | Aramalar | `found` | 1 | 2.26.49.6 | [CALL_SIGNALING](./WA_CALL_SIGNALING.md) |
| `scheduledCallCreationMessage` | `Message.scheduledCallCreationMessage` **61** | `ScheduledCallCreationMessage` | scheduledTimestampMs **1**, callType **2**, title **3** | Aramalar | `found` | 1 | WAProto | - |
| `scheduledCallEditMessage` | `Message.scheduledCallEditMessage` **65** | `ScheduledCallEditMessage` | key **1**, editType **2** | Aramalar | `found` | 1 | WAProto | - |
| `callLogMesssage` | `Message.callLogMesssage` **69** | `CallLogMessage` | isVideo **1**, callOutcome **2**, durationSecs **3**, callType **4**, participants[] **5** | Aramalar | `found` | 1 | WAProto | [CALL_SIGNALING](./WA_CALL_SIGNALING.md) |
| `bcallMessage` | `Message.bcallMessage` **72** | `BCallMessage` | sessionId **1**, mediaType **2**, masterKey **3**, caption **4** | Aramalar | `found` | 1 | WAProto | [CALL_SIGNALING](./WA_CALL_SIGNALING.md) |
| `sendPaymentMessage` | `Message.sendPaymentMessage` **16** | `C0192D8g` | noteMessage **2**, requestMessageKey **3**, background **4**, transactionData **5**, gift **6** | Ödemeler ve ticaret | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `requestPaymentMessage` | `Message.requestPaymentMessage` **22** | `RequestPaymentMessage` | currencyCodeIso4217 **1**, amount1000 **2**, requestFrom **3**, noteMessage **4**, expiryTimestamp **5**, +2 | Ödemeler ve ticaret | `found` | 1 | WAProto | [PAYMENTS](./WA_PAYMENTS.md) |
| `declinePaymentRequestMessage` | `Message.declinePaymentRequestMessage` **23** | `C0033D2a` | key **1** | Ödemeler ve ticaret | `found` | 1 | WAProto | [PAYMENTS](./WA_PAYMENTS.md) |
| `cancelPaymentRequestMessage` | `Message.cancelPaymentRequestMessage` **24** | `D2Z` | key **1** | Ödemeler ve ticaret | `found` | 1 | WAProto | [PAYMENTS](./WA_PAYMENTS.md) |
| `productMessage` | `Message.productMessage` **30** | `ProductMessage` | product **1**, businessOwnerJid **2**, catalog **4**, body **5**, footer **6**, +1 | Ödemeler ve ticaret | `found` | 1 | WAProto | - |
| `orderMessage` | `Message.orderMessage` **38** | `DAE` | orderId **1**, thumbnail **2**, itemCount **3**, status **4**, surface **5**, +9 | Ödemeler ve ticaret | `found` | 1 | 2.26.49.6 | - |
| `invoiceMessage` | `Message.invoiceMessage` (**41** WAProto) | 2.27.2.2 proto'sunda yok | - | Ödemeler ve ticaret | `found` (eski WAProto) / 2.27.2.2'de yok | 1 | 2.26.36.1 | - |
| `paymentInviteMessage` | `Message.paymentInviteMessage` **44** | `PaymentInviteMessage` | field1 **1**, expiryTimestamp **2**, incentiveEligible **3**, referralId **4**, inviteType **5** | Ödemeler ve ticaret | `found` | 1 | 2.26.49.6 | - |
| `paymentReminderMessage` | `Message.paymentReminderMessage` **124** | `PaymentReminderMessage` | reminderId **1**, instanceId **2**, description **3**, frequency **4**, status **5**, +4 | Ödemeler ve ticaret | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `splitPaymentMessage` | `Message.splitPaymentMessage` **125** | `SplitPaymentMessage` | splitId **1**, totalAmount **2**, description **3**, requesterJid **4**, participants[] **5**, +2 | Ödemeler ve ticaret | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `splitPaymentUpdateMessage` | `Message.splitPaymentUpdateMessage` **128** | `SplitPaymentUpdateMessage` | splitId **1**, participantJid **2** | Ödemeler ve ticaret | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `highlyStructuredMessage` | `Message.highlyStructuredMessage` **14** | `HighlyStructuredMessage` | namespace **1**, elementName **2**, params[] **3**, fallbackLg **4**, fallbackLc **5**, +4 | Etkileşimli mesajlar ve şablonlar | `found` | 1 | WAProto | - |
| `templateMessage` | `Message.templateMessage` **25** | `TemplateMessage` | format__1 **1**, format__2 **2**, format__5 **5**, contextInfo **3**, hydratedTemplate **4**, +1 | Etkileşimli mesajlar ve şablonlar | `found` | 1 | 2.26.49.6 | - |
| `templateButtonReplyMessage` | `Message.templateButtonReplyMessage` **29** | `TemplateButtonReplyMessage` | selectedId **1**, selectedDisplayText **2**, contextInfo **3**, selectedIndex **4**, selectedCarouselCardIndex **5** | Etkileşimli mesajlar ve şablonlar | `found` | 1 | WAProto | - |
| `listMessage` | `Message.listMessage` **36** | `ListMessage` | title **1**, description **2**, buttonText **3**, listType **4**, sections[] **5**, +3 | Etkileşimli mesajlar ve şablonlar | `found` | 1 | WAProto | - |
| `listResponseMessage` | `Message.listResponseMessage` **39** | `ListResponseMessage` | title **1**, listType **2**, singleSelectReply **3**, contextInfo **4**, description **5** | Etkileşimli mesajlar ve şablonlar | `found` | 1 | WAProto | - |
| `buttonsMessage` | `Message.buttonsMessage` **42** | `ButtonsMessage` | header__1 **1**, header__2 **2**, header__3 **3**, header__4 **4**, header__5 **5**, +5 | Etkileşimli mesajlar ve şablonlar | `found` | 1 | 2.26.49.6 | - |
| `buttonsResponseMessage` | `Message.buttonsResponseMessage` **43** | `ButtonsResponseMessage` | selectedButtonId **1**, response__2 **2**, contextInfo **3**, type **4** | Etkileşimli mesajlar ve şablonlar | `found` | 1 | 2.26.49.6 | - |
| `interactiveMessage` | `Message.interactiveMessage` **45** | `InteractiveMessage` | header **1**, body **2**, footer **3**, interactiveMessage__4 **4**, interactiveMessage__5 **5**, +5 | Etkileşimli mesajlar ve şablonlar | `found` | 1 | 2.26.49.6 | - |
| `interactiveResponseMessage` | `Message.interactiveResponseMessage` **48** | `InteractiveResponseMessage` | body **1**, interactiveResponseMessage__2 **2**, contextInfo **15** | Etkileşimli mesajlar ve şablonlar | `found` | 1 | 2.26.49.6 | - |
| `conditionalRevealMessage` | `Message.conditionalRevealMessage` **120** | `ConditionalRevealMessage` | encPayload **1**, encIv **2**, conditionalRevealMessageType **3**, revealKeyId **4** | Etkileşimli mesajlar ve şablonlar | `found` | 1 | 2.26.49.6 | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `statusMentionMessage` | `Message.statusMentionMessage` **87** | `FutureProofMessage` | message_ **1** | Durum | `found` | 1 | WAProto | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `groupStatusMentionMessage` | `Message.groupStatusMentionMessage` **92** | `FutureProofMessage` | message_ **1** | Durum | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusAddYours` | `Message.statusAddYours` (**95** WAProto) | 2.27.2.2 proto'sunda yok | - | Durum | `found` (eski WAProto) / 2.27.2.2'de yok | 1 | 2.26.36.1 | - |
| `groupStatusMessage` | `Message.groupStatusMessage` **96** | `FutureProofMessage` | message_ **1** | Durum | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusNotificationMessage` | `Message.statusNotificationMessage` **98** | `StatusNotificationMessage` | responseMessageKey **1**, originalMessageKey **2**, type **3** | Durum | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `groupStatusMessageV2` | `Message.groupStatusMessageV2` **103** | `FutureProofMessage` | message_ **1** | Durum | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusQuestionAnswerMessage` | `Message.statusQuestionAnswerMessage` **105** | `D5F` | key **1**, text **2** | Durum | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusQuotedMessage` | `Message.statusQuotedMessage` **109** | `StatusQuotedMessage` | field1 **1**, text **2**, thumbnail **3**, originalStatusId **4** | Durum | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusStickerInteractionMessage` | `Message.statusStickerInteractionMessage` **110** | `StatusStickerInteractionMessage` | key **1**, stickerKey **2**, type **3** | Durum | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusLinkPreviewMetadata` | `Message.statusLinkPreviewMetadata` **130** | `C0053D2u` | field1 **1** | Durum | `found` | 1 | 2.26.49.6 | - |
| `newsletterAdminInviteMessage` | `Message.newsletterAdminInviteMessage` **78** | `NewsletterAdminInviteMessage` | newsletterJid **1**, newsletterName **2**, jpegThumbnail **3**, caption **4**, inviteExpiration **5**, +1 | Haber bültenleri ve kanallar | `found` | 1 | WAProto | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterFollowerInviteMessage` | `Message.newsletterFollowerInviteMessage` **108** | `NewsletterFollowerInviteMessage` | newsletterJid **1**, newsletterName **2**, jpegThumbnail **3**, caption **4**, contextInfo **5** | Haber bültenleri ve kanallar | `found` | 1 | 2.26.49.6 | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterFollowerInviteMessageV2` | `Message.newsletterFollowerInviteMessageV2` **113** | `NewsletterFollowerInviteMessage` | newsletterJid **1**, newsletterName **2**, jpegThumbnail **3**, caption **4**, contextInfo **5** | Haber bültenleri ve kanallar | `found` | 1 | 2.26.49.6 | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterAdminProfileMessage` | `Message.newsletterAdminProfileMessage` **116** | `FutureProofMessage` | message_ **1** | Haber bültenleri ve kanallar | `found` | 1 | 2.26.49.6 | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterAdminProfileStatusMessage` | `Message.newsletterAdminProfileStatusMessage` **126** | `FutureProofMessage` | message_ **1** | Haber bültenleri ve kanallar | `found` | 1 | 2.26.49.6 | - |
| `newsletterScheduledMessage` | `Message.newsletterScheduledMessage` **132** | `FutureProofMessage` | message_ **1** | Haber bültenleri ve kanallar | `found` | 1 | WAProto | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `botInvokeMessage` | `Message.botInvokeMessage` **67** | `FutureProofMessage` | message_ **1** | Botlar ve yapay zekâ | `found` | 1 | WAProto | [META_AI](./WA_META_AI.md), [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `richResponseMessage` | `Message.richResponseMessage` **97** | `C7wZ` | field1 **1**, submessages[] **2**, unifiedResponse **3**, contextInfo **4**, originalRecipientMetadata **5** | Botlar ve yapay zekâ | `found` + `tested` (63 kullanımın 15'i, render, 2.26.34.4) | 63 | 2.27.2.2 | [META_AI](./WA_META_AI.md) |
| `botTaskMessage` | `Message.botTaskMessage` **100** | `FutureProofMessage` | message_ **1** | Botlar ve yapay zekâ | `found` | 1 | 2.26.49.6 | [META_AI](./WA_META_AI.md) |
| `botForwardedMessage` | `Message.botForwardedMessage` **104** | `FutureProofMessage` | message_ **1** | Botlar ve yapay zekâ | `found` | 1 | 2.26.49.6 | [META_AI](./WA_META_AI.md) |
| `botPlatformRegistrationSuccessMessage` | `Message.botPlatformRegistrationSuccessMessage` **131** | `FutureProofMessage` | message_ **1** | Botlar ve yapay zekâ | `found` | 1 | WAProto | - |
| `chat` | `Message.chat` **11** | `Chat` | displayName **1**, id **2** | Gruplar ve geçmiş | `found` | 1 | WAProto | - |
| `groupInviteMessage` | `Message.groupInviteMessage` **28** | `GroupInviteMessage` | groupJid **1**, inviteCode **2**, inviteExpiration **3**, groupName **4**, jpegThumbnail **5**, +3 | Gruplar ve geçmiş | `found` | 1 | WAProto | [GROUPS_AND_COMMUNITIES](./WA_GROUPS_AND_COMMUNITIES.md) |
| `groupMentionedMessage` | `Message.groupMentionedMessage` **62** | `FutureProofMessage` | message_ **1** | Gruplar ve geçmiş | `found` | 1 | WAProto | - |
| `messageHistoryBundle` | `Message.messageHistoryBundle` **70** | `MessageHistoryBundle` | mimetype **1**, fileSha256 **2**, mediaKey **3**, fileEncSha256 **4**, directPath **5**, +3 | Gruplar ve geçmiş | `found` | 1 | WAProto | [GROUP_HISTORY](./WA_GROUP_HISTORY.md) |
| `associatedChildMessage` | `Message.associatedChildMessage` **91** | `FutureProofMessage` | message_ **1** | Gruplar ve geçmiş | `found` | 1 | 2.26.49.6 | - |
| `limitSharingMessage` | `Message.limitSharingMessage` **99** | `FutureProofMessage` | message_ **1** | Gruplar ve geçmiş | `found` | 1 | 2.26.49.6 | - |
| `messageHistoryNotice` | `Message.messageHistoryNotice` **102** | `MessageHistoryNotice` | contextInfo **1**, messageHistoryMetadata **2**, botHistoryShareSyncMetadata **3** | Gruplar ve geçmiş | `found` | 1 | 2.26.49.6 | [GROUP_HISTORY](./WA_GROUP_HISTORY.md) |
| `acp2SettingMessage` | `Message.acp2SettingMessage` **133** | `FutureProofMessage` | message_ **1** | Gruplar ve geçmiş | `found` | 1 | 2.26.49.6 | - |
| `deviceSentMessage` | `Message.deviceSentMessage` **31** | `DeviceSentMessage` | destinationJid **1**, message_ **2**, phash **3** | Sarmalayıcılar ve görünürlük | `found` | 1 | WAProto | - |
| `viewOnceMessage` | `Message.viewOnceMessage` **37** | `FutureProofMessage` | message_ **1** | Sarmalayıcılar ve görünürlük | `found` | 1 | WAProto | [VIEW_ONCE](./WA_VIEW_ONCE.md), [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md) |
| `ephemeralMessage` | `Message.ephemeralMessage` **40** | `FutureProofMessage` | message_ **1** | Sarmalayıcılar ve görünürlük | `found` | 1 | 2.26.49.6 | [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `viewOnceMessageV2` | `Message.viewOnceMessageV2` **55** | `FutureProofMessage` | message_ **1** | Sarmalayıcılar ve görünürlük | `found` | 1 | 2.26.49.6 | [VIEW_ONCE](./WA_VIEW_ONCE.md), [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md) |
| `viewOnceMessageV2Extension` | `Message.viewOnceMessageV2Extension` **59** | `FutureProofMessage` | message_ **1** | Sarmalayıcılar ve görünürlük | `found` | 1 | WAProto | [VIEW_ONCE](./WA_VIEW_ONCE.md), [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md) |
| `placeholderMessage` | `Message.placeholderMessage` **80** | `C0048D2p` | field1 **1** | Sarmalayıcılar ve görünürlük | `found` | 2 | 2.26.49.6 | - |
| `senderKeyDistributionMessage` | `Message.senderKeyDistributionMessage` **2** | `SenderKeyDistributionMessage` | groupId **1**, axolotlSenderKeyDistributionMessage **2** | Anahtar dağıtımı ve protokol | `found` | 1 | WAProto | - |
| `protocolMessage` | `Message.protocolMessage` **12** | `C0259DAy` | key **1**, type **2**, ephemeralExpiration **4**, ephemeralSettingTimestamp **5**, historySyncNotification **6**, +36 | Anahtar dağıtımı ve protokol | `found` | 8 | 2.26.49.6 | [META_AI](./WA_META_AI.md), [INTEROP](./WA_INTEROP.md) |
| `fastRatchetKeySenderKeyDistributionMessage` | `Message.fastRatchetKeySenderKeyDistributionMessage` **15** | `SenderKeyDistributionMessage` | groupId **1**, axolotlSenderKeyDistributionMessage **2** | Anahtar dağıtımı ve protokol | `found` | 1 | WAProto | - |
| `messageContextInfo` | `Message.messageContextInfo` **35** | `C0258DAx` | deviceListMetadata **1**, deviceListMetadataVersion **2**, messageSecret **3**, paddingBytes **4**, messageAddOnDurationInSecs **5**, +17 | Anahtar dağıtımı ve protokol | `found` | 1 | 2.27.2.2 | [META_AI](./WA_META_AI.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `secretEncryptedMessage` | `Message.secretEncryptedMessage` **82** | `D84` | targetMessageKey **1**, encPayload **2**, encIv **3**, secretEncType **4** | Anahtar dağıtımı ve protokol | `found` | 1 | 2.26.49.6 | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md), [POLLS](./WA_POLLS.md) |
| `groupRootKeyShare` | `Message.groupRootKeyShare` **123** | `C0028D1v` | keys[] **1** | Anahtar dağıtımı ve protokol | `found` | 1 | 2.26.49.6 | - |
| `rootSecretDistributeMessage` | `Message.rootSecretDistributeMessage` **127** | `RootSecretDistributeMessage` | chatJid **1** | Anahtar dağıtımı ve protokol | `found` | 1 | 2.26.49.6 | - |

Group sizes:

| Group | Mesajlar |
|-------|----------|
| Metin ve medya | 11 |
| Konum ve kişiler | 6 |
| Çıkartmalar | 4 |
| Tepkiler, yorumlar, düzenlemeler, sabitlemeler | 7 |
| Anketler ve sorular | 14 |
| Etkinlikler | 4 |
| Aramalar | 5 |
| Ödemeler ve ticaret | 11 |
| Etkileşimli mesajlar ve şablonlar | 10 |
| Durum | 10 |
| Haber bültenleri ve kanallar | 6 |
| Botlar ve yapay zekâ | 5 |
| Gruplar ve geçmiş | 8 |
| Sarmalayıcılar ve görünürlük | 6 |
| Anahtar dağıtımı ve protokol | 7 |

---

## 4. Ortak tipler ve sarmalayıcılar

Birkaç `Message` alanı aynı proto tipini yeniden kullanır; bu nedenle anahtar alanları aynıdır ve ayırt edici tek şey alan numarasıdır (`found`, 2.27.2.2):

| Proto type | Onu kullanan alanlar | Kataloglanan adlar |
|------------|-----------------|------------------|
| `FutureProofMessage` | 28 | `viewOnceMessage`, `ephemeralMessage`, `documentWithCaptionMessage`, `viewOnceMessageV2`, `editedMessage`, `viewOnceMessageV2Extension`, `groupMentionedMessage`, `botInvokeMessage`, `lottieStickerMessage`, `eventCoverImage`, `statusMentionMessage`, `pollCreationOptionImageMessage`, `associatedChildMessage`, `groupStatusMentionMessage`, `pollCreationMessageV4`, `groupStatusMessage`, `limitSharingMessage`, `botTaskMessage`, `questionMessage`, `groupStatusMessageV2`, `botForwardedMessage`, `questionReplyMessage`, `newsletterAdminProfileMessage`, `spoilerMessage`, `newsletterAdminProfileStatusMessage`, `botPlatformRegistrationSuccessMessage`, `newsletterScheduledMessage`, `acp2SettingMessage` |
| `DA3` | 5 | `pollCreationMessage`, `pollCreationMessageV2`, `pollCreationMessageV3`, `pollCreationMessageV5`, `pollCreationMessageV6` |
| `PollResultSnapshotMessage` | 2 | `pollResultSnapshotMessage`, `pollResultSnapshotMessageV3` |
| `C0239DAb` | 2 | `videoMessage`, `ptvMessage` |
| `NewsletterFollowerInviteMessage` | 2 | `newsletterFollowerInviteMessage`, `newsletterFollowerInviteMessageV2` |
| `SenderKeyDistributionMessage` | 2 | `senderKeyDistributionMessage`, `fastRatchetKeySenderKeyDistributionMessage` |

`FutureProofMessage` (`message_` **1**, çıkarıldığı haliyle; research archive'in mesaj başına info.md dosyasına göre iç içe bir `Message`), 2.27.2.2'deki 119 alanın 31'i tarafından kullanılan sarmalayıcıdır: bunlar için katalog *konumu* (alan numarasını) belgeler, yük semantiği iç `Message` içinde yaşar. `Message` kapsayıcısı 2.27.2.2'de ayrıca 2 indirgenmiş kopya olarak da görünür (`D79` (3 alan), `C0224D9m` (9 alan); `found`, ortak alanlar için tam kapsayıcıyla aynı numaralar); ne için kullanıldıkları burada izlenmedi (`unknown`).

---

## 5. 2.27.2.2'de bulunan ancak katalogda olmayan alanlar

`Message`, research archive'de `Messages/<name>/` girdisi olmayan 8 alan bildirir (`found`, yalnızca alan ve tip; her birinin amacı, ad kendini açıklamıyorsa `unknown`, açıklıyorsa `inferred`'dir):

| Alan | Numara | Proto type (2.27.2.2) | Business 2.27.2.2'de |
|-------|--------|-----------------------|----------------------|
| `audioStickerMessage` | **134** | `FutureProofMessage` | yes |
| `instantImageMessage` | **135** | `DAZ` | yes |
| `botGroupParticipantMessage` | **137** | `FutureProofMessage` | yes |
| `requestLocationUpdateMessage` | **138** | `D72` | yes |
| `vpcRequestMessage` | **139** | `PW9` | yes |
| `instantVideoMessage` | **140** | `C0239DAb` | yes |
| `paymentDetailsMessage` | **141** | `C0213D9b` | yes |
| `audioStickerPackMessage` | **142** | `FutureProofMessage` | yes |

Business eşdeğerliği (`C0175CTq` ve `C0260DAz`): yalnızca Business'ta bulunan 0 alan (yok); yalnızca tüketicide bulunan 0 alan (yok); aynı adlı ancak farklı numaralı alan: 0 (`found`).

---

## 6. Katalogda olup 2.27.2.2'de bulunmayanlar

Bu research archive girdileri eski WAProto metninden gelir (her info.md'de belirtildiği gibi kardeş baron-baileys-v2 deposunun `WAProto.proto` dosyası). Alan numaraları 2.27.2.2 `Message` içinde **bildirilmemiştir** (`found`, hem tüketicide hem Business'ta yok) ve üçü de 2.26.49.6 proto'sunda da bildirilmemiştir (research archive `Tools/proto-extractor/research/2.26.49.6/`, grep, `found`). Eski derlemelerin bunları hiç gönderip göndermediği veya eski WAProto metninin yalnızca sunucuya ait alanlar taşıyıp taşımadığı `unknown`.

| Name | WAProto numarası | Research archive tipi | Not |
|------|----------------|------------|------|
| `invoiceMessage` | 41 | InvoiceMessage | note/token/attachmentType taşıyıcısı |
| `statusAddYours` | 95 | FutureProofMessage | ad, `StatusNotificationType` içindeki `STATUS_ADD_YOURS` ile eşleşir (`inferred` bağlantı) |
| `stickerSyncRmrMessage` | 47 | StickerSyncRMRMessage | `RMR` açılımı research archive'de belirlenmedi |

---

## 7. Notlar / sınırlar

- Yalnızca statik analiz. Bu katalogdaki hiçbir şey canlı bir WhatsApp sunucusuna gönderilmedi veya sunucudan alınmadı; hiçbir trafik yakalanmadı. Research archive'deki tek `tested` katmanı, 2.26.34.4 üzerinde `richResponseMessage` örneklerinin cihazda render edilmesidir, sunucu tarafından kabul edildiği anlamına gelmez.
- Alan numaraları, tipler ve anahtar alanlar, 2.27.2.2 proto çıkarımından üreteç tarafından 2026-12-31'de okundu. Mesaj başına info.md metni (render, kısıtlar, gönderim yolu) 2.27.2.2 için **yeniden doğrulanmadı**: research archive'de yalnızca iki girdi (`richResponseMessage` ve `extendedTextMessage`) 2.27.2.2 karşılaştırma bölümü taşır; geri kalanlar bahsettikleri en yeni sürümle etiketlidir (Archive ver. sütunu).
- Research archive'in schema.json/info.md dosyaları ile 2.27.2.2 proto'su arasında 0 alan numarası uyuşmazlığı (research archive numaraları, mevcut her alan için 2.27.2.2 proto'suyla uyuşur).
- Anahtar alanlar 2.27.2.2 proto tipini gösterir; bu tip research archive'in schema.json'una göre büyümüş veya küçülmüş olabilir (ör. `extendedTextMessage`, info.md'ye göre 2.26.49.6'da `endCardTiles` **36** alanını kaybetti, `found`). Enum değerleri burada listelenmez; `Messages/<name>/schema.json` dosyasına bakın.
- Alan adları kurtarılamayan tipler `fieldN` olarak görünür; çıkarımda bloğu olmayan tipler `type not extracted`, skalerler `scalar` gösterir.
- Group sütunu editoryal bir atamadır, protokol özelliği değildir. Docs sütunu bir metin eşleşmesidir (ad en az iki kez geçer); raporun mesajı tam belgelediği anlamına gelmez.
- Her mesajı kimin gönderebileceği, sunucunun onu değiştirmeden iletip iletmediği ve güncel istemcilerin onu render edip etmediği, mesaj başına info.md bir test kaydetmedikçe her satır için `unknown`'dır.
- `FutureProofMessage` sarmalayıcıları iç yük tipini gizler; katalog, belirli bir sarmalayıcının içinde hangi `Message` alanlarının görünebileceğini çözmez (`unknown`).
- Gizlenmiş sınıf kimlikleri (`C0260DAz`, `C0175CTq` ve yukarıdaki tip kimlikleri) yalnızca 2.27.2.2 için geçerlidir; her derlemede değişir.
- `Tools/proto-extractor/research/<version>/` veya `Messages/` değiştikten sonra research archive deposunda `python3 Tools/docs-export/gen_message_catalog.py` ile yeniden üretin.

### 7.1 Bilinmeyen / doğrulanmamış öğeler

| Öğe | Durum |
|------|--------|
| Kataloglanmayan 8 `Message` alanının amacı (bölüm 5) | `unknown` |
| Kataloglanmış ancak bulunmayan 3 alanın kaynağı (bölüm 6) | `unknown` |
| İndirgenmiş `Message` kopyalarının (`D79` (3 alan), `C0224D9m` (9 alan)) kullanımı | `unknown` |
| Her `FutureProofMessage` sarmalayıcısında izin verilen iç yük tipleri | `unknown` |
| Her mesaj için sunucu kabul / iletme kuralları | `unknown` (canlı test yok) |
| Mesaj başına info.md render metninin 2.27.2.2'de yeniden kontrolü | 2 girdi dışında yeniden doğrulanmadı |
| İç içe tiplerin enum değer listeleri | 2.27.2.2 için yeniden okunmadı |
| Her iki derlemede de bulunan mesajların yalnızca Business'a özgü davranışı | yeniden doğrulanmadı |

