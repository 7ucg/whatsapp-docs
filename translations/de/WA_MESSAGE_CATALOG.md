<!-- src-sha1: 7acc621504e5e1547a3f60c6e44c4075910aabad -->
# WhatsApp Wire-Message-Katalog — Full RE Report
**Version:** 2.27.2.2 | **Datum:** 2026-12-31
**Umfang:** Katalog der 114 im Research archive-Repo dokumentierten Wire-Messages (`Message.<field>` des Top-Level-Protobuf `Message`): Feldnummern und Proto-Typen neu aus der 2.27.2.2-Proto-Extraktion gelesen, Key Fields, Gruppe, Evidence-Tier, lauffähige Usage-Cases, Querverweise auf die Topic-Reports; in 2.27.2.2 vorhandene, aber noch nicht katalogisierte Felder; generiert aus `Messages/` + research-archive index des Research archive-Repos

---

## 1. Überblick

Jeder Payload-Typ, den ein WhatsApp-Client in eine Nachricht legt, ist ein Feld des Top-Level-Protobuf `Message` (`C0260DAz` im 2.27.2.2-Consumer-Build, `C0175CTq` in Business; `found`, `Tools/proto-extractor/research/2.27.2.2/`). Der `Message`-Container deklariert in 2.27.2.2 **119 Felder** (Business: 119). Das Research archive dokumentiert **114** davon als `Messages/<name>/`-Einträge (info, attributes, schema, lauffähige `usages/`); diese Seite ist der Index dieses Katalogs. Sie wiederholt nicht die Einzel-Write-ups: Sie liefert die Routing-Fakten (Feldnummer, Proto-Typ, Key Fields), den Evidence-Tier, wie viele lauffähige Usage-Cases es gibt und welcher Topic-Report die Message im Detail behandelt.

| Fakt | Wert | Tier |
|------|-------|------|
| `Message`-Felder deklariert, 2.27.2.2 Consumer | 119 (Klasse `C0260DAz`) | `found` |
| `Message`-Felder deklariert, 2.27.2.2 Business | 119 (Klasse `C0175CTq`) | `found` |
| Im Research archive katalogisiert | 114 (111 in 2.27.2.2 vorhanden, 3 fehlen) | `found` |
| In 2.27.2.2 deklariert, aber nicht katalogisiert | 8 (Abschnitt 5) | `found` |
| Lauffähige Usage-Cases (`usages/*/send.js`) | 185 über 114 Messages; 4 Messages haben mehr als einen | `found` (Dateien existieren) |
| Messages mit mindestens einer getesteten Usage | 1 (`richResponseMessage`; 15 Usages, Geräte-Render auf 2.26.34.4) | `tested` |
| Mit einem Topic-Report verlinkte Messages | 67 von 114 | - |
| Feldnummern-Abweichungen, Research archive vs. 2.27.2.2-Proto | 0 | `found` |

Der 2.27.2.2-Proto ist die Extraktion mit **obfuskierten Namen**: Feldnamen und -nummern sind echt (aus den protobuf-lite-Info-Strings gewonnen), Klassennamen rotieren pro Build. Die hier gezeigten Klassen-IDs gelten nur für 2.27.2.2; in 2.26.49.6 waren sie anders und werden sich wieder ändern.

Verwandte Reports: [WA_MESSAGE_STANZA_EXTENSIONS](./WA_MESSAGE_STANZA_EXTENSIONS.md) behandelt die `<message>`-XML-Stanza um diese Payloads, [WA_MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) die `messageSecret`-/`secretEncryptedMessage`-Schicht, [WA_BINARY_NODE_ENCODING](./WA_BINARY_NODE_ENCODING.md) die Transport-Kodierung. Dieser Katalog ist der einzige Report, der pro `Message.<field>` indiziert ist.

---

## 2. So liest man den Katalog

| Spalte | Bedeutung |
|--------|---------|
| Name | Kurzname im Research archive = Feldname in `Message` (lowerCamelCase, wie der Proto ihn schreibt; `callLogMesssage` behält sein dreifaches `s`) |
| Wire path | `Message.<field>` mit der **Feldnummer** aus dem 2.27.2.2-Proto. Zeilen für in 2.27.2.2 fehlende Messages tragen die Nummer aus dem älteren WAProto im Research archive |
| Proto type | Typ des Feldes in 2.27.2.2: lesbarer Name, gefolgt von der obfuskierten ID in Backticks, wenn `name_map.json` die obfuskierte Klasse auflöst; nacktes `Name`, wenn der Proto bereits einen lesbaren Namen nutzt; nackte obfuskierte ID, wenn nicht aufgelöst. `[]` = repeated |
| Key fields | Die ersten fünf Felder dieses Typs als Name und **Nummer** (`[]` = repeated), dann `+N` für den Rest. `FutureProofMessage` ist ein Ein-Feld-Wrapper (`message_` **1**, extrahierter Name): der eigentliche Payload liegt darin, siehe Abschnitt 4 |
| Group | Von Hand zugewiesene thematische Gruppe (das Research archive hat kein Gruppen-Attribut); sortiert nach Gruppe, dann Feldnummer |
| Tier | Evidence-Tier der Zeile. Feldnummer, Typ und Key Fields sind `found` (statisch, Proto-Extraktion). `tested` erscheint nur, wo eine Usage einen Runtime-Render festhält. Verhalten, Rendering, Server-Akzeptanz und wer die Message senden darf sind `inferred` oder `unknown`, sofern die info.md der Message nichts anderes sagt |
| Usages | Anzahl der Verzeichnisse `Messages/<name>/usages/<case>/` (jeweils ein lauffähiges `snowi.sendjson`-Beispiel). Nur die Anzahl: der Code bleibt im Research archive und wird hier nicht wiedergegeben |
| Archive ver. | Neueste Version, die die info.md der Message in einer Abschnittsüberschrift oder in `research_versions` nennt; `WAProto` = nur der alte WAProto-Text. Info.md-Inhalt älter als 2.27.2.2 wurde für diese Seite **nicht** neu gelesen, nur Nummern und Typen |
| Docs | Reports in diesem Repo, die den Feldnamen mindestens zweimal erwähnen (die obersten zwei); `-` wenn keiner. Eine Erwähnung ist kein vollständiges Write-up |

Eine `found`-Zeile ist kein Beleg dafür, dass ein Client sie senden darf: die meisten dieser Messages sind vom Server oder Client ausgesendete Control-Messages, und nichts hier wurde an einen Live-Server gesendet (siehe Abschnitt 7).

---

## 3. Katalog

| Name | Wire path | Proto type (2.27.2.2) | Key fields | Group | Tier | Usages | Archive ver. | Docs |
|------|-----------|-----------------------|------------|-------|------|--------|------------|------|
| `conversation` | `Message.conversation` **1** | `string` | scalar | Text und Medien | `found` | 1 | WAProto | - |
| `imageMessage` | `Message.imageMessage` **3** | `DAZ` | url **1**, mimetype **2**, caption **3**, fileSha256 **4**, fileLength **5**, +24 | Text und Medien | `found` | 1 | 2.26.49.6 | [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md), [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `extendedTextMessage` | `Message.extendedTextMessage` **6** | `C0238DAa` | text **1**, matchedText **2**, description **5**, title **6**, textArgb **7**, +26 | Text und Medien | `found` | 1 | 2.26.49.6 | [INTEROP](./WA_INTEROP.md) |
| `documentMessage` | `Message.documentMessage` **7** | `DAW` | url **1**, mimetype **2**, title **3**, fileSha256 **4**, fileLength **5**, +17 | Text und Medien | `found` | 1 | 2.26.49.6 | - |
| `audioMessage` | `Message.audioMessage` **8** | `DAO` | url **1**, mimetype **2**, fileSha256 **3**, fileLength **4**, seconds **5**, +12 | Text und Medien | `found` | 1 | 2.26.49.6 | [STICKERS](./WA_STICKERS.md) |
| `videoMessage` | `Message.videoMessage` **9** | `C0239DAb` | url **1**, mimetype **2**, fileSha256 **3**, fileLength **4**, seconds **5**, +26 | Text und Medien | `found` | 1 | 2.26.49.6 | - |
| `documentWithCaptionMessage` | `Message.documentWithCaptionMessage` **53** | `FutureProofMessage` | message_ **1** | Text und Medien | `found` | 1 | 2.26.49.6 | [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `ptvMessage` | `Message.ptvMessage` **66** | `C0239DAb` | url **1**, mimetype **2**, fileSha256 **3**, fileLength **4**, seconds **5**, +26 | Text und Medien | `found` | 1 | 2.26.49.6 | [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md), [INTEROP](./WA_INTEROP.md) |
| `albumMessage` | `Message.albumMessage` **83** | `C0177D7r` | caption **1**, expectedImageCount **2**, expectedVideoCount **3**, contextInfo **17** | Text und Medien | `found` | 1 | 2.26.49.6 | - |
| `spoilerMessage` | `Message.spoilerMessage` **118** | `FutureProofMessage` | message_ **1** | Text und Medien | `found` | 1 | 2.26.49.6 | - |
| `musicMessage` | `Message.musicMessage` **129** | `C00175hw` | embeddedMusic **1**, songUri **2**, artworkUri **3**, style **4**, contextInfo **5**, +1 | Text und Medien | `found` | 1 | 2.26.49.6 | - |
| `contactMessage` | `Message.contactMessage` **4** | `ContactMessage` | displayName **1**, vcard **16**, contextInfo **17**, isSelfContact **18** | Standort und Kontakte | `found` | 1 | WAProto | - |
| `locationMessage` | `Message.locationMessage` **5** | `LocationMessage` | degreesLatitude **1**, degreesLongitude **2**, name **3**, address **4**, url **5**, +7 | Standort und Kontakte | `found` | 1 | WAProto | - |
| `contactsArrayMessage` | `Message.contactsArrayMessage` **13** | `ContactsArrayMessage` | displayName **1**, contacts[] **2**, contextInfo **17** | Standort und Kontakte | `found` | 1 | WAProto | - |
| `liveLocationMessage` | `Message.liveLocationMessage` **18** | `LiveLocationMessage` | degreesLatitude **1**, degreesLongitude **2**, accuracyInMeters **3**, speedInMps **4**, degreesClockwiseFromMagneticNorth **5**, +5 | Standort und Kontakte | `found` | 1 | WAProto | - |
| `requestPhoneNumberMessage` | `Message.requestPhoneNumberMessage` **54** | `RequestPhoneNumberMessage_C0050D2r` | contextInfo **1** | Standort und Kontakte | `found` | 1 | 2.26.49.6 | - |
| `requestLocationMessage` | `Message.requestLocationMessage` **136** | `RequestPhoneNumberMessage` | contextInfo **1** | Standort und Kontakte | `found` | 1 | 2.26.49.6 | - |
| `stickerMessage` | `Message.stickerMessage` **26** | `StickerMessage` | url **1**, fileSha256 **2**, fileEncSha256 **3**, mediaKey **4**, mimetype **5**, +18 | Sticker | `found` | 1 | 2.26.49.6 | [STICKERS](./WA_STICKERS.md) |
| `stickerSyncRmrMessage` | `Message.stickerSyncRmrMessage` (**47** WAProto) | nicht im 2.27.2.2-Proto | - | Sticker | `found` (altes WAProto) / in 2.27.2.2 nicht vorhanden | 1 | 2.26.36.1 | [STICKERS](./WA_STICKERS.md) |
| `lottieStickerMessage` | `Message.lottieStickerMessage` **74** | `FutureProofMessage` | message_ **1** | Sticker | `found` | 1 | WAProto | [STICKERS](./WA_STICKERS.md) |
| `stickerPackMessage` | `Message.stickerPackMessage` **86** | `StickerPackMessage` | stickerPackId **1**, name **2**, publisher **3**, stickers[] **4**, fileLength **5**, +17 | Sticker | `found` | 1 | WAProto | [STICKERS](./WA_STICKERS.md) |
| `reactionMessage` | `Message.reactionMessage` **46** | `ReactionMessage` | key **1**, text **2**, groupingKey **3**, senderTimestampMs **4** | Reaktionen, Kommentare, Bearbeitungen, Pins | `found` | 1 | 2.26.49.6 | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `keepInChatMessage` | `Message.keepInChatMessage` **51** | `KeepInChatMessage` | key **1**, keepType **2**, timestampMs **3** | Reaktionen, Kommentare, Bearbeitungen, Pins | `found` | 1 | 2.26.49.6 | - |
| `encReactionMessage` | `Message.encReactionMessage` **56** | `C0145D6k` | targetMessageKey **1**, encPayload **2**, encIv **3** | Reaktionen, Kommentare, Bearbeitungen, Pins | `found` | 1 | WAProto | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `editedMessage` | `Message.editedMessage` **58** | `FutureProofMessage` | message_ **1** | Reaktionen, Kommentare, Bearbeitungen, Pins | `found` | 1 | WAProto | [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `pinInChatMessage` | `Message.pinInChatMessage` **63** | `PinInChatMessage` | key **1**, type **2**, senderTimestampMs **3** | Reaktionen, Kommentare, Bearbeitungen, Pins | `found` | 1 | WAProto | - |
| `encCommentMessage` | `Message.encCommentMessage` **71** | `C0143D6i` | targetMessageKey **1**, encPayload **2**, encIv **3** | Reaktionen, Kommentare, Bearbeitungen, Pins | `found` | 1 | WAProto | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `commentMessage` | `Message.commentMessage` **77** | `CommentMessage` | message_ **1**, targetMessageKey **2** | Reaktionen, Kommentare, Bearbeitungen, Pins | `found` | 1 | WAProto | [META_AI](./WA_META_AI.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `pollCreationMessage` | `Message.pollCreationMessage` **49** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Umfragen und Fragen | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollUpdateMessage` | `Message.pollUpdateMessage` **50** | `PollUpdateMessage` | pollCreationMessageKey **1**, vote **2**, metadata **3**, senderTimestampMs **4** | Umfragen und Fragen | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `pollCreationMessageV2` | `Message.pollCreationMessageV2` **60** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Umfragen und Fragen | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md), [GROUPS_AND_COMMUNITIES](./WA_GROUPS_AND_COMMUNITIES.md) |
| `pollCreationMessageV3` | `Message.pollCreationMessageV3` **64** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Umfragen und Fragen | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollResultSnapshotMessage` | `Message.pollResultSnapshotMessage` **88** | `PollResultSnapshotMessage` | name **1**, pollVotes[] **2**, contextInfo **3**, pollType **4** | Umfragen und Fragen | `found` | 1 | WAProto | [POLLS](./WA_POLLS.md) |
| `pollCreationOptionImageMessage` | `Message.pollCreationOptionImageMessage` **90** | `FutureProofMessage` | message_ **1** | Umfragen und Fragen | `found` | 2 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollCreationMessageV4` | `Message.pollCreationMessageV4` **93** | `FutureProofMessage` | message_ **1** | Umfragen und Fragen | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `questionMessage` | `Message.questionMessage` **101** | `FutureProofMessage` | message_ **1** | Umfragen und Fragen | `found` | 1 | 2.26.49.6 | - |
| `questionReplyMessage` | `Message.questionReplyMessage` **106** | `FutureProofMessage` | message_ **1** | Umfragen und Fragen | `found` | 1 | 2.26.49.6 | - |
| `questionResponseMessage` | `Message.questionResponseMessage` **107** | `D5B` | key **1**, text **2** | Umfragen und Fragen | `found` | 1 | 2.26.49.6 | - |
| `pollCreationMessageV5` | `Message.pollCreationMessageV5` **111** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Umfragen und Fragen | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollResultSnapshotMessageV3` | `Message.pollResultSnapshotMessageV3` **115** | `PollResultSnapshotMessage` | name **1**, pollVotes[] **2**, contextInfo **3**, pollType **4** | Umfragen und Fragen | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollCreationMessageV6` | `Message.pollCreationMessageV6` **119** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Umfragen und Fragen | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollAddOptionMessage` | `Message.pollAddOptionMessage` **121** | `PollAddOptionMessage` | pollCreationMessageKey **1**, addOption **2**, metadata **3** | Umfragen und Fragen | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `eventMessage` | `Message.eventMessage` **75** | `EventMessage` | contextInfo **1**, isCanceled **2**, name **3**, description **4**, location **5**, +7 | Events | `found` | 1 | WAProto | [EVENTS](./WA_EVENTS.md) |
| `encEventResponseMessage` | `Message.encEventResponseMessage` **76** | `EncEventResponseMessage` | eventCreationMessageKey **1**, encPayload **2**, encIv **3** | Events | `found` | 1 | WAProto | [EVENTS](./WA_EVENTS.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `eventCoverImage` | `Message.eventCoverImage` **85** | `FutureProofMessage` | message_ **1** | Events | `found` | 1 | WAProto | [EVENTS](./WA_EVENTS.md) |
| `eventInviteMessage` | `Message.eventInviteMessage` **122** | `DA7` | contextInfo **1**, eventId **2**, eventTitle **3**, jpegThumbnail **4**, startTime **5**, +8 | Events | `found` | 1 | 2.26.49.6 | [EVENTS](./WA_EVENTS.md) |
| `call` | `Message.call` **10** | `DA6` | callKey **1**, conversionSource **2**, conversionData **3**, conversionDelaySeconds **4**, ctwaSignals **5**, +8 | Anrufe | `found` | 1 | 2.26.49.6 | [CALL_SIGNALING](./WA_CALL_SIGNALING.md) |
| `scheduledCallCreationMessage` | `Message.scheduledCallCreationMessage` **61** | `ScheduledCallCreationMessage` | scheduledTimestampMs **1**, callType **2**, title **3** | Anrufe | `found` | 1 | WAProto | - |
| `scheduledCallEditMessage` | `Message.scheduledCallEditMessage` **65** | `ScheduledCallEditMessage` | key **1**, editType **2** | Anrufe | `found` | 1 | WAProto | - |
| `callLogMesssage` | `Message.callLogMesssage` **69** | `CallLogMessage` | isVideo **1**, callOutcome **2**, durationSecs **3**, callType **4**, participants[] **5** | Anrufe | `found` | 1 | WAProto | [CALL_SIGNALING](./WA_CALL_SIGNALING.md) |
| `bcallMessage` | `Message.bcallMessage` **72** | `BCallMessage` | sessionId **1**, mediaType **2**, masterKey **3**, caption **4** | Anrufe | `found` | 1 | WAProto | [CALL_SIGNALING](./WA_CALL_SIGNALING.md) |
| `sendPaymentMessage` | `Message.sendPaymentMessage` **16** | `C0192D8g` | noteMessage **2**, requestMessageKey **3**, background **4**, transactionData **5**, gift **6** | Zahlungen und Commerce | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `requestPaymentMessage` | `Message.requestPaymentMessage` **22** | `RequestPaymentMessage` | currencyCodeIso4217 **1**, amount1000 **2**, requestFrom **3**, noteMessage **4**, expiryTimestamp **5**, +2 | Zahlungen und Commerce | `found` | 1 | WAProto | [PAYMENTS](./WA_PAYMENTS.md) |
| `declinePaymentRequestMessage` | `Message.declinePaymentRequestMessage` **23** | `C0033D2a` | key **1** | Zahlungen und Commerce | `found` | 1 | WAProto | [PAYMENTS](./WA_PAYMENTS.md) |
| `cancelPaymentRequestMessage` | `Message.cancelPaymentRequestMessage` **24** | `D2Z` | key **1** | Zahlungen und Commerce | `found` | 1 | WAProto | [PAYMENTS](./WA_PAYMENTS.md) |
| `productMessage` | `Message.productMessage` **30** | `ProductMessage` | product **1**, businessOwnerJid **2**, catalog **4**, body **5**, footer **6**, +1 | Zahlungen und Commerce | `found` | 1 | WAProto | - |
| `orderMessage` | `Message.orderMessage` **38** | `DAE` | orderId **1**, thumbnail **2**, itemCount **3**, status **4**, surface **5**, +9 | Zahlungen und Commerce | `found` | 1 | 2.26.49.6 | - |
| `invoiceMessage` | `Message.invoiceMessage` (**41** WAProto) | nicht im 2.27.2.2-Proto | - | Zahlungen und Commerce | `found` (altes WAProto) / in 2.27.2.2 nicht vorhanden | 1 | 2.26.36.1 | - |
| `paymentInviteMessage` | `Message.paymentInviteMessage` **44** | `PaymentInviteMessage` | field1 **1**, expiryTimestamp **2**, incentiveEligible **3**, referralId **4**, inviteType **5** | Zahlungen und Commerce | `found` | 1 | 2.26.49.6 | - |
| `paymentReminderMessage` | `Message.paymentReminderMessage` **124** | `PaymentReminderMessage` | reminderId **1**, instanceId **2**, description **3**, frequency **4**, status **5**, +4 | Zahlungen und Commerce | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `splitPaymentMessage` | `Message.splitPaymentMessage` **125** | `SplitPaymentMessage` | splitId **1**, totalAmount **2**, description **3**, requesterJid **4**, participants[] **5**, +2 | Zahlungen und Commerce | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `splitPaymentUpdateMessage` | `Message.splitPaymentUpdateMessage` **128** | `SplitPaymentUpdateMessage` | splitId **1**, participantJid **2** | Zahlungen und Commerce | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `highlyStructuredMessage` | `Message.highlyStructuredMessage` **14** | `HighlyStructuredMessage` | namespace **1**, elementName **2**, params[] **3**, fallbackLg **4**, fallbackLc **5**, +4 | Interaktiv und Templates | `found` | 1 | WAProto | - |
| `templateMessage` | `Message.templateMessage` **25** | `TemplateMessage` | format__1 **1**, format__2 **2**, format__5 **5**, contextInfo **3**, hydratedTemplate **4**, +1 | Interaktiv und Templates | `found` | 1 | 2.26.49.6 | - |
| `templateButtonReplyMessage` | `Message.templateButtonReplyMessage` **29** | `TemplateButtonReplyMessage` | selectedId **1**, selectedDisplayText **2**, contextInfo **3**, selectedIndex **4**, selectedCarouselCardIndex **5** | Interaktiv und Templates | `found` | 1 | WAProto | - |
| `listMessage` | `Message.listMessage` **36** | `ListMessage` | title **1**, description **2**, buttonText **3**, listType **4**, sections[] **5**, +3 | Interaktiv und Templates | `found` | 1 | WAProto | - |
| `listResponseMessage` | `Message.listResponseMessage` **39** | `ListResponseMessage` | title **1**, listType **2**, singleSelectReply **3**, contextInfo **4**, description **5** | Interaktiv und Templates | `found` | 1 | WAProto | - |
| `buttonsMessage` | `Message.buttonsMessage` **42** | `ButtonsMessage` | header__1 **1**, header__2 **2**, header__3 **3**, header__4 **4**, header__5 **5**, +5 | Interaktiv und Templates | `found` | 1 | 2.26.49.6 | - |
| `buttonsResponseMessage` | `Message.buttonsResponseMessage` **43** | `ButtonsResponseMessage` | selectedButtonId **1**, response__2 **2**, contextInfo **3**, type **4** | Interaktiv und Templates | `found` | 1 | 2.26.49.6 | - |
| `interactiveMessage` | `Message.interactiveMessage` **45** | `InteractiveMessage` | header **1**, body **2**, footer **3**, interactiveMessage__4 **4**, interactiveMessage__5 **5**, +5 | Interaktiv und Templates | `found` | 1 | 2.26.49.6 | - |
| `interactiveResponseMessage` | `Message.interactiveResponseMessage` **48** | `InteractiveResponseMessage` | body **1**, interactiveResponseMessage__2 **2**, contextInfo **15** | Interaktiv und Templates | `found` | 1 | 2.26.49.6 | - |
| `conditionalRevealMessage` | `Message.conditionalRevealMessage` **120** | `ConditionalRevealMessage` | encPayload **1**, encIv **2**, conditionalRevealMessageType **3**, revealKeyId **4** | Interaktiv und Templates | `found` | 1 | 2.26.49.6 | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `statusMentionMessage` | `Message.statusMentionMessage` **87** | `FutureProofMessage` | message_ **1** | Status | `found` | 1 | WAProto | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `groupStatusMentionMessage` | `Message.groupStatusMentionMessage` **92** | `FutureProofMessage` | message_ **1** | Status | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusAddYours` | `Message.statusAddYours` (**95** WAProto) | nicht im 2.27.2.2-Proto | - | Status | `found` (altes WAProto) / in 2.27.2.2 nicht vorhanden | 1 | 2.26.36.1 | - |
| `groupStatusMessage` | `Message.groupStatusMessage` **96** | `FutureProofMessage` | message_ **1** | Status | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusNotificationMessage` | `Message.statusNotificationMessage` **98** | `StatusNotificationMessage` | responseMessageKey **1**, originalMessageKey **2**, type **3** | Status | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `groupStatusMessageV2` | `Message.groupStatusMessageV2` **103** | `FutureProofMessage` | message_ **1** | Status | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusQuestionAnswerMessage` | `Message.statusQuestionAnswerMessage` **105** | `D5F` | key **1**, text **2** | Status | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusQuotedMessage` | `Message.statusQuotedMessage` **109** | `StatusQuotedMessage` | field1 **1**, text **2**, thumbnail **3**, originalStatusId **4** | Status | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusStickerInteractionMessage` | `Message.statusStickerInteractionMessage` **110** | `StatusStickerInteractionMessage` | key **1**, stickerKey **2**, type **3** | Status | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusLinkPreviewMetadata` | `Message.statusLinkPreviewMetadata` **130** | `C0053D2u` | field1 **1** | Status | `found` | 1 | 2.26.49.6 | - |
| `newsletterAdminInviteMessage` | `Message.newsletterAdminInviteMessage` **78** | `NewsletterAdminInviteMessage` | newsletterJid **1**, newsletterName **2**, jpegThumbnail **3**, caption **4**, inviteExpiration **5**, +1 | Newsletter und Channels | `found` | 1 | WAProto | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterFollowerInviteMessage` | `Message.newsletterFollowerInviteMessage` **108** | `NewsletterFollowerInviteMessage` | newsletterJid **1**, newsletterName **2**, jpegThumbnail **3**, caption **4**, contextInfo **5** | Newsletter und Channels | `found` | 1 | 2.26.49.6 | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterFollowerInviteMessageV2` | `Message.newsletterFollowerInviteMessageV2` **113** | `NewsletterFollowerInviteMessage` | newsletterJid **1**, newsletterName **2**, jpegThumbnail **3**, caption **4**, contextInfo **5** | Newsletter und Channels | `found` | 1 | 2.26.49.6 | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterAdminProfileMessage` | `Message.newsletterAdminProfileMessage` **116** | `FutureProofMessage` | message_ **1** | Newsletter und Channels | `found` | 1 | 2.26.49.6 | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterAdminProfileStatusMessage` | `Message.newsletterAdminProfileStatusMessage` **126** | `FutureProofMessage` | message_ **1** | Newsletter und Channels | `found` | 1 | 2.26.49.6 | - |
| `newsletterScheduledMessage` | `Message.newsletterScheduledMessage` **132** | `FutureProofMessage` | message_ **1** | Newsletter und Channels | `found` | 1 | WAProto | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `botInvokeMessage` | `Message.botInvokeMessage` **67** | `FutureProofMessage` | message_ **1** | Bots und KI | `found` | 1 | WAProto | [META_AI](./WA_META_AI.md), [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `richResponseMessage` | `Message.richResponseMessage` **97** | `C7wZ` | field1 **1**, submessages[] **2**, unifiedResponse **3**, contextInfo **4**, originalRecipientMetadata **5** | Bots und KI | `found` + `tested` (15 von 63 Usages, Render, 2.26.34.4) | 63 | 2.27.2.2 | [META_AI](./WA_META_AI.md) |
| `botTaskMessage` | `Message.botTaskMessage` **100** | `FutureProofMessage` | message_ **1** | Bots und KI | `found` | 1 | 2.26.49.6 | [META_AI](./WA_META_AI.md) |
| `botForwardedMessage` | `Message.botForwardedMessage` **104** | `FutureProofMessage` | message_ **1** | Bots und KI | `found` | 1 | 2.26.49.6 | [META_AI](./WA_META_AI.md) |
| `botPlatformRegistrationSuccessMessage` | `Message.botPlatformRegistrationSuccessMessage` **131** | `FutureProofMessage` | message_ **1** | Bots und KI | `found` | 1 | WAProto | - |
| `chat` | `Message.chat` **11** | `Chat` | displayName **1**, id **2** | Gruppen und Verlauf | `found` | 1 | WAProto | - |
| `groupInviteMessage` | `Message.groupInviteMessage` **28** | `GroupInviteMessage` | groupJid **1**, inviteCode **2**, inviteExpiration **3**, groupName **4**, jpegThumbnail **5**, +3 | Gruppen und Verlauf | `found` | 1 | WAProto | [GROUPS_AND_COMMUNITIES](./WA_GROUPS_AND_COMMUNITIES.md) |
| `groupMentionedMessage` | `Message.groupMentionedMessage` **62** | `FutureProofMessage` | message_ **1** | Gruppen und Verlauf | `found` | 1 | WAProto | - |
| `messageHistoryBundle` | `Message.messageHistoryBundle` **70** | `MessageHistoryBundle` | mimetype **1**, fileSha256 **2**, mediaKey **3**, fileEncSha256 **4**, directPath **5**, +3 | Gruppen und Verlauf | `found` | 1 | WAProto | [GROUP_HISTORY](./WA_GROUP_HISTORY.md) |
| `associatedChildMessage` | `Message.associatedChildMessage` **91** | `FutureProofMessage` | message_ **1** | Gruppen und Verlauf | `found` | 1 | 2.26.49.6 | - |
| `limitSharingMessage` | `Message.limitSharingMessage` **99** | `FutureProofMessage` | message_ **1** | Gruppen und Verlauf | `found` | 1 | 2.26.49.6 | - |
| `messageHistoryNotice` | `Message.messageHistoryNotice` **102** | `MessageHistoryNotice` | contextInfo **1**, messageHistoryMetadata **2**, botHistoryShareSyncMetadata **3** | Gruppen und Verlauf | `found` | 1 | 2.26.49.6 | [GROUP_HISTORY](./WA_GROUP_HISTORY.md) |
| `acp2SettingMessage` | `Message.acp2SettingMessage` **133** | `FutureProofMessage` | message_ **1** | Gruppen und Verlauf | `found` | 1 | 2.26.49.6 | - |
| `deviceSentMessage` | `Message.deviceSentMessage` **31** | `DeviceSentMessage` | destinationJid **1**, message_ **2**, phash **3** | Wrapper und Sichtbarkeit | `found` | 1 | WAProto | - |
| `viewOnceMessage` | `Message.viewOnceMessage` **37** | `FutureProofMessage` | message_ **1** | Wrapper und Sichtbarkeit | `found` | 1 | WAProto | [VIEW_ONCE](./WA_VIEW_ONCE.md), [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md) |
| `ephemeralMessage` | `Message.ephemeralMessage` **40** | `FutureProofMessage` | message_ **1** | Wrapper und Sichtbarkeit | `found` | 1 | 2.26.49.6 | [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `viewOnceMessageV2` | `Message.viewOnceMessageV2` **55** | `FutureProofMessage` | message_ **1** | Wrapper und Sichtbarkeit | `found` | 1 | 2.26.49.6 | [VIEW_ONCE](./WA_VIEW_ONCE.md), [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md) |
| `viewOnceMessageV2Extension` | `Message.viewOnceMessageV2Extension` **59** | `FutureProofMessage` | message_ **1** | Wrapper und Sichtbarkeit | `found` | 1 | WAProto | [VIEW_ONCE](./WA_VIEW_ONCE.md), [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md) |
| `placeholderMessage` | `Message.placeholderMessage` **80** | `C0048D2p` | field1 **1** | Wrapper und Sichtbarkeit | `found` | 2 | 2.26.49.6 | - |
| `senderKeyDistributionMessage` | `Message.senderKeyDistributionMessage` **2** | `SenderKeyDistributionMessage` | groupId **1**, axolotlSenderKeyDistributionMessage **2** | Schlüsselverteilung und Protokoll | `found` | 1 | WAProto | - |
| `protocolMessage` | `Message.protocolMessage` **12** | `C0259DAy` | key **1**, type **2**, ephemeralExpiration **4**, ephemeralSettingTimestamp **5**, historySyncNotification **6**, +36 | Schlüsselverteilung und Protokoll | `found` | 8 | 2.26.49.6 | [META_AI](./WA_META_AI.md), [INTEROP](./WA_INTEROP.md) |
| `fastRatchetKeySenderKeyDistributionMessage` | `Message.fastRatchetKeySenderKeyDistributionMessage` **15** | `SenderKeyDistributionMessage` | groupId **1**, axolotlSenderKeyDistributionMessage **2** | Schlüsselverteilung und Protokoll | `found` | 1 | WAProto | - |
| `messageContextInfo` | `Message.messageContextInfo` **35** | `C0258DAx` | deviceListMetadata **1**, deviceListMetadataVersion **2**, messageSecret **3**, paddingBytes **4**, messageAddOnDurationInSecs **5**, +17 | Schlüsselverteilung und Protokoll | `found` | 1 | 2.27.2.2 | [META_AI](./WA_META_AI.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `secretEncryptedMessage` | `Message.secretEncryptedMessage` **82** | `D84` | targetMessageKey **1**, encPayload **2**, encIv **3**, secretEncType **4** | Schlüsselverteilung und Protokoll | `found` | 1 | 2.26.49.6 | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md), [POLLS](./WA_POLLS.md) |
| `groupRootKeyShare` | `Message.groupRootKeyShare` **123** | `C0028D1v` | keys[] **1** | Schlüsselverteilung und Protokoll | `found` | 1 | 2.26.49.6 | - |
| `rootSecretDistributeMessage` | `Message.rootSecretDistributeMessage` **127** | `RootSecretDistributeMessage` | chatJid **1** | Schlüsselverteilung und Protokoll | `found` | 1 | 2.26.49.6 | - |

Gruppengrößen:

| Gruppe | Messages |
|-------|----------|
| Text und Medien | 11 |
| Standort und Kontakte | 6 |
| Sticker | 4 |
| Reaktionen, Kommentare, Bearbeitungen, Pins | 7 |
| Umfragen und Fragen | 14 |
| Events | 4 |
| Anrufe | 5 |
| Zahlungen und Commerce | 11 |
| Interaktiv und Templates | 10 |
| Status | 10 |
| Newsletter und Channels | 6 |
| Bots und KI | 5 |
| Gruppen und Verlauf | 8 |
| Wrapper und Sichtbarkeit | 6 |
| Schlüsselverteilung und Protokoll | 7 |

---

## 4. Geteilte Typen und Wrapper

Mehrere `Message`-Felder verwenden denselben Proto-Typ, ihre Key Fields sind also identisch und das Unterscheidungsmerkmal ist allein die Feldnummer (`found`, 2.27.2.2):

| Proto-Typ | Felder, die ihn nutzen | Katalogisierte Namen |
|------------|-----------------|------------------|
| `FutureProofMessage` | 28 | `viewOnceMessage`, `ephemeralMessage`, `documentWithCaptionMessage`, `viewOnceMessageV2`, `editedMessage`, `viewOnceMessageV2Extension`, `groupMentionedMessage`, `botInvokeMessage`, `lottieStickerMessage`, `eventCoverImage`, `statusMentionMessage`, `pollCreationOptionImageMessage`, `associatedChildMessage`, `groupStatusMentionMessage`, `pollCreationMessageV4`, `groupStatusMessage`, `limitSharingMessage`, `botTaskMessage`, `questionMessage`, `groupStatusMessageV2`, `botForwardedMessage`, `questionReplyMessage`, `newsletterAdminProfileMessage`, `spoilerMessage`, `newsletterAdminProfileStatusMessage`, `botPlatformRegistrationSuccessMessage`, `newsletterScheduledMessage`, `acp2SettingMessage` |
| `DA3` | 5 | `pollCreationMessage`, `pollCreationMessageV2`, `pollCreationMessageV3`, `pollCreationMessageV5`, `pollCreationMessageV6` |
| `PollResultSnapshotMessage` | 2 | `pollResultSnapshotMessage`, `pollResultSnapshotMessageV3` |
| `C0239DAb` | 2 | `videoMessage`, `ptvMessage` |
| `NewsletterFollowerInviteMessage` | 2 | `newsletterFollowerInviteMessage`, `newsletterFollowerInviteMessageV2` |
| `SenderKeyDistributionMessage` | 2 | `senderKeyDistributionMessage`, `fastRatchetKeySenderKeyDistributionMessage` |

`FutureProofMessage` (`message_` **1** wie extrahiert; laut der info.md der Messages im Research archive ein verschachteltes `Message`) ist der Wrapper von 31 der 119 Felder in 2.27.2.2: für diese dokumentiert der Katalog die *Position* (Feldnummer), und die Payload-Semantik liegt im inneren `Message`. Der `Message`-Container erscheint in 2.27.2.2 außerdem in 2 reduzierten Kopien (`D79` (3 Felder), `C0224D9m` (9 Felder); `found`, gleiche Nummern wie der volle Container für die gemeinsamen Felder); wofür sie verwendet werden, wurde hier nicht verfolgt (`unknown`).

---

## 5. Felder in 2.27.2.2 ohne Katalogeintrag

`Message` deklariert 8 Felder, die keinen `Messages/<name>/`-Eintrag im Research archive haben (`found`, nur Feld und Typ; der Zweck jedes Feldes ist `unknown`, sofern der Name nicht selbsterklärend ist, und dann `inferred`):

| Feld | Nummer | Proto-Typ (2.27.2.2) | In Business 2.27.2.2 |
|-------|--------|-----------------------|----------------------|
| `audioStickerMessage` | **134** | `FutureProofMessage` | ja |
| `instantImageMessage` | **135** | `DAZ` | ja |
| `botGroupParticipantMessage` | **137** | `FutureProofMessage` | ja |
| `requestLocationUpdateMessage` | **138** | `D72` | ja |
| `vpcRequestMessage` | **139** | `PW9` | ja |
| `instantVideoMessage` | **140** | `C0239DAb` | ja |
| `paymentDetailsMessage` | **141** | `C0213D9b` | ja |
| `audioStickerPackMessage` | **142** | `FutureProofMessage` | ja |

Business-Parität (`C0175CTq` vs. `C0260DAz`): 0 Feld(er) nur in Business (keine); 0 nur im Consumer (keine); gleichnamige Felder mit abweichender Nummer: 0 (`found`).

---

## 6. Katalogisiert, aber in 2.27.2.2 nicht vorhanden

Diese Research archive-Einträge stammen aus dem alten WAProto-Text (`WAProto.proto` des Schwester-Repos baron-baileys-v2, wie in jeder info.md zitiert). Ihre Feldnummer ist im `Message` von 2.27.2.2 **nicht deklariert** (`found`, fehlt in Consumer und Business), und keines der drei ist im 2.26.49.6-Proto deklariert (Research archive `Tools/proto-extractor/research/2.26.49.6/`, grep, `found`). Ob ältere Builds sie je ausgeliefert haben oder der alte WAProto-Text reine Server-Felder enthielt, ist `unknown`.

| Name | WAProto-Nummer | Research archive-Typ | Hinweis |
|------|----------------|------------|------|
| `invoiceMessage` | 41 | InvoiceMessage | Träger für note/token/attachmentType |
| `statusAddYours` | 95 | FutureProofMessage | Name entspricht `STATUS_ADD_YOURS` von `StatusNotificationType` (Verknüpfung `inferred`) |
| `stickerSyncRmrMessage` | 47 | StickerSyncRMRMessage | Auflösung von `RMR` im Research archive nicht etabliert |

---

## 7. Hinweise / Grenzen

- Nur statische Analyse. Nichts in diesem Katalog wurde an einen Live-WhatsApp-Server gesendet oder von ihm empfangen; es wurde kein Traffic abgefangen. Der einzige `tested`-Tier im Research archive ist ein Geräte-Render von `richResponseMessage`-Beispielen auf 2.26.34.4, keine Server-Akzeptanz.
- Feldnummern, Typen und Key Fields wurden vom Generator am 2026-12-31 aus der 2.27.2.2-Proto-Extraktion gelesen. Der info.md-Text je Message (Rendering, Constraints, Sendepfad) wurde für 2.27.2.2 **nicht** neu verifiziert: nur zwei Einträge (`richResponseMessage` und `extendedTextMessage`) tragen im Research archive einen 2.27.2.2-Vergleichsabschnitt; die übrigen sind mit der neuesten Version getaggt, die sie erwähnen (Spalte Archive ver.).
- 0 Feldnummern-Abweichungen zwischen schema.json/info.md des Forschungsarchivs und dem 2.27.2.2-Proto (die Research archive-Nummern stimmen für jedes vorhandene Feld mit dem 2.27.2.2-Proto überein).
- Key Fields zeigen den 2.27.2.2-Proto-Typ, der gegenüber der schema.json des Forschungsarchivs gewachsen oder geschrumpft sein kann (z. B. verlor `extendedTextMessage` laut info.md `endCardTiles` **36** in 2.26.49.6, `found`). Enum-Werte werden nicht aufgelistet; siehe `Messages/<name>/schema.json`.
- Typen, deren Feldnamen nicht wiederhergestellt wurden, erscheinen als `fieldN`; Typen ohne Block in der Extraktion zeigen `type not extracted`, Skalare zeigen `scalar`.
- Die Spalte Group ist eine redaktionelle Zuordnung, keine Protokolleigenschaft. Die Spalte Docs ist ein Textmatch (Name mindestens zweimal erwähnt), keine Aussage, dass der Report die Message vollständig dokumentiert.
- Wer jede Message senden darf, ob der Server sie unverändert weiterleitet und ob aktuelle Clients sie rendern, ist für jede Zeile `unknown`, sofern die info.md der Message keinen Test festhält.
- `FutureProofMessage`-Wrapper verbergen den inneren Payload-Typ; der Katalog löst nicht auf, welche `Message`-Felder in einem gegebenen Wrapper vorkommen dürfen (`unknown`).
- Obfuskierte Klassen-IDs (`C0260DAz`, `C0175CTq` und die obigen Typ-IDs) gelten nur für 2.27.2.2; sie rotieren pro Build.
- Neu generieren mit `python3 Tools/docs-export/gen_message_catalog.py` im Research archive-Repo, nachdem sich `Tools/proto-extractor/research/<version>/` oder `Messages/` geändert haben.

### 7.1 Unbekannte / unverifizierte Punkte

| Punkt | Status |
|------|--------|
| Zweck der 8 nicht katalogisierten `Message`-Felder (Abschnitt 5) | `unknown` |
| Herkunft der 3 katalogisierten, aber fehlenden Felder (Abschnitt 6) | `unknown` |
| Verwendung der reduzierten `Message`-Kopien `D79` (3 Felder), `C0224D9m` (9 Felder) | `unknown` |
| Erlaubte innere Payload-Typen je `FutureProofMessage`-Wrapper | `unknown` |
| Server-Akzeptanz-/Relay-Regeln für jede Message | `unknown` (kein Live-Test) |
| info.md-Rendering-Text je Message auf 2.27.2.2 neu geprüft | nicht neu verifiziert, außer 2 Einträge |
| Enum-Wertelisten verschachtelter Typen | für 2.27.2.2 nicht neu gelesen |
| Business-spezifisches Verhalten von in beiden Builds vorhandenen Messages | nicht neu verifiziert |
