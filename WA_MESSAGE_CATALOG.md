# WhatsApp Wire Message Catalog — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** Catalog of the 114 wire messages documented in the project's research archive (`Message.<field>` of the top-level protobuf `Message`): field numbers and proto types re-read from the 2.27.2.2 proto extraction, key fields, group, evidence tier, runnable usage cases, cross-links to the topic reports; fields present in 2.27.2.2 but not yet catalogued; generated from the project's research archive's `Messages/` + research-archive index

---

## 1. Overview

Every payload type a WhatsApp client puts in a message is one field of the top-level protobuf `Message` (`C0260DAz` in the 2.27.2.2 consumer build, `C0175CTq` in Business; `found`, `Tools/proto-extractor/research/2.27.2.2/`). The `Message` container declares **119 fields** in 2.27.2.2 (Business: 119). The research archive documents **114** of them as `Messages/<name>/` entries (info, attributes, schema, runnable `usages/`); this page is the index of that catalog. It does not repeat the per-message write-ups: it gives the routing facts (field number, proto type, key fields), the evidence tier, how many runnable usage cases exist, and which topic report covers the message in depth.

| Fact | Value | Tier |
|------|-------|------|
| `Message` fields declared, 2.27.2.2 consumer | 119 (class `C0260DAz`) | `found` |
| `Message` fields declared, 2.27.2.2 Business | 119 (class `C0175CTq`) | `found` |
| Catalogued in the research archive | 114 (111 present in 2.27.2.2, 3 absent) | `found` |
| Declared in 2.27.2.2 but not catalogued | 8 (section 5) | `found` |
| Runnable usage cases (`usages/*/send.js`) | 185 across 114 messages; 4 messages have more than one | `found` (files exist) |
| Messages with at least one tested usage | 1 (`richResponseMessage`; 15 usages, device render on 2.26.34.4) | `tested` |
| Messages cross-linked to a topic report | 67 of 114 | - |
| Field number mismatches, research archive vs 2.27.2.2 proto | 0 | `found` |

The 2.27.2.2 proto is the **obfuscated-name** extraction: field names and numbers are real (recovered from the protobuf-lite info strings), class names are rotated per build. Class ids shown here are 2.27.2.2 only; they were different in 2.26.49.6 and will change again.

Related reports: [WA_MESSAGE_STANZA_EXTENSIONS](./WA_MESSAGE_STANZA_EXTENSIONS.md) covers the `<message>` XML stanza around these payloads, [WA_MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) the `messageSecret` / `secretEncryptedMessage` layer, [WA_BINARY_NODE_ENCODING](./WA_BINARY_NODE_ENCODING.md) the transport encoding. This catalog is the only report indexed per `Message.<field>`.

---

## 2. How to read the catalog

| Column | Meaning |
|--------|---------|
| Name | Research archive short name = the field name in `Message` (lowerCamelCase, as the proto spells it; `callLogMesssage` keeps its triple `s`) |
| Wire path | `Message.<field>` with the **field number** from the 2.27.2.2 proto. Rows for messages absent from 2.27.2.2 carry the number from the older WAProto in the research archive |
| Proto type | Type of the field in 2.27.2.2: Readable name followed by the obfuscated id in backticks when `name_map.json` resolves the obfuscated class, bare `Name` when the proto already uses a readable name, a bare obfuscated id when unresolved. `[]` = repeated |
| Key fields | First five fields of that type as name and **number** (`[]` = repeated), then `+N` for the rest. `FutureProofMessage` is a one-field wrapper (`message_` **1**, extracted name): the real payload is inside, see section 4 |
| Group | Hand-assigned topical group (the research archive has no group attribute); sorted by group, then field number |
| Tier | Evidence tier of the row. Field number, type and key fields are `found` (static, proto extraction). `tested` appears only where a usage records a runtime render. Behaviour, rendering, server acceptance and who may send the message are `inferred` or `unknown` unless the per-message info.md says otherwise |
| Usages | Number of `Messages/<name>/usages/<case>/` directories (each a runnable `snowi.sendjson` example). Count only: the code stays in the research archive and is not reproduced here |
| Archive ver. | Newest version the message's info.md mentions in a section heading or `research_versions`; `WAProto` = only the old WAProto text. Info.md content older than 2.27.2.2 was **not** re-read for this page, only the numbers and types |
| Docs | Reports in this repo that mention the field name at least twice (top two); `-` if none. A mention is not a full write-up |

Do not treat a `found` row as proof that a client may send it: most of these are server- or client-emitted control messages, and nothing here was sent to a live server (see section 7).

---

## 3. Catalog

| Name | Wire path | Proto type (2.27.2.2) | Key fields | Group | Tier | Usages | Archive ver. | Docs |
|------|-----------|-----------------------|------------|-------|------|--------|------------|------|
| `conversation` | `Message.conversation` **1** | `string` | scalar | Text and media | `found` | 1 | WAProto | - |
| `imageMessage` | `Message.imageMessage` **3** | `DAZ` | url **1**, mimetype **2**, caption **3**, fileSha256 **4**, fileLength **5**, +24 | Text and media | `found` | 1 | 2.26.49.6 | [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md), [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `extendedTextMessage` | `Message.extendedTextMessage` **6** | `C0238DAa` | text **1**, matchedText **2**, description **5**, title **6**, textArgb **7**, +26 | Text and media | `found` | 1 | 2.26.49.6 | [INTEROP](./WA_INTEROP.md) |
| `documentMessage` | `Message.documentMessage` **7** | `DAW` | url **1**, mimetype **2**, title **3**, fileSha256 **4**, fileLength **5**, +17 | Text and media | `found` | 1 | 2.26.49.6 | - |
| `audioMessage` | `Message.audioMessage` **8** | `DAO` | url **1**, mimetype **2**, fileSha256 **3**, fileLength **4**, seconds **5**, +12 | Text and media | `found` | 1 | 2.26.49.6 | [STICKERS](./WA_STICKERS.md) |
| `videoMessage` | `Message.videoMessage` **9** | `C0239DAb` | url **1**, mimetype **2**, fileSha256 **3**, fileLength **4**, seconds **5**, +26 | Text and media | `found` | 1 | 2.26.49.6 | - |
| `documentWithCaptionMessage` | `Message.documentWithCaptionMessage` **53** | `FutureProofMessage` | message_ **1** | Text and media | `found` | 1 | 2.26.49.6 | [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `ptvMessage` | `Message.ptvMessage` **66** | `C0239DAb` | url **1**, mimetype **2**, fileSha256 **3**, fileLength **4**, seconds **5**, +26 | Text and media | `found` | 1 | 2.26.49.6 | [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md), [INTEROP](./WA_INTEROP.md) |
| `albumMessage` | `Message.albumMessage` **83** | `C0177D7r` | caption **1**, expectedImageCount **2**, expectedVideoCount **3**, contextInfo **17** | Text and media | `found` | 1 | 2.26.49.6 | - |
| `spoilerMessage` | `Message.spoilerMessage` **118** | `FutureProofMessage` | message_ **1** | Text and media | `found` | 1 | 2.26.49.6 | - |
| `musicMessage` | `Message.musicMessage` **129** | `C00175hw` | embeddedMusic **1**, songUri **2**, artworkUri **3**, style **4**, contextInfo **5**, +1 | Text and media | `found` | 1 | 2.26.49.6 | - |
| `contactMessage` | `Message.contactMessage` **4** | `ContactMessage` | displayName **1**, vcard **16**, contextInfo **17**, isSelfContact **18** | Location and contacts | `found` | 1 | WAProto | - |
| `locationMessage` | `Message.locationMessage` **5** | `LocationMessage` | degreesLatitude **1**, degreesLongitude **2**, name **3**, address **4**, url **5**, +7 | Location and contacts | `found` | 1 | WAProto | - |
| `contactsArrayMessage` | `Message.contactsArrayMessage` **13** | `ContactsArrayMessage` | displayName **1**, contacts[] **2**, contextInfo **17** | Location and contacts | `found` | 1 | WAProto | - |
| `liveLocationMessage` | `Message.liveLocationMessage` **18** | `LiveLocationMessage` | degreesLatitude **1**, degreesLongitude **2**, accuracyInMeters **3**, speedInMps **4**, degreesClockwiseFromMagneticNorth **5**, +5 | Location and contacts | `found` | 1 | WAProto | - |
| `requestPhoneNumberMessage` | `Message.requestPhoneNumberMessage` **54** | `RequestPhoneNumberMessage_C0050D2r` | contextInfo **1** | Location and contacts | `found` | 1 | 2.26.49.6 | - |
| `requestLocationMessage` | `Message.requestLocationMessage` **136** | `RequestPhoneNumberMessage` | contextInfo **1** | Location and contacts | `found` | 1 | 2.26.49.6 | - |
| `stickerMessage` | `Message.stickerMessage` **26** | `StickerMessage` | url **1**, fileSha256 **2**, fileEncSha256 **3**, mediaKey **4**, mimetype **5**, +18 | Stickers | `found` | 1 | 2.26.49.6 | [STICKERS](./WA_STICKERS.md) |
| `stickerSyncRmrMessage` | `Message.stickerSyncRmrMessage` (**47** WAProto) | not in 2.27.2.2 proto | - | Stickers | `found` (old WAProto) / absent in 2.27.2.2 | 1 | 2.26.36.1 | [STICKERS](./WA_STICKERS.md) |
| `lottieStickerMessage` | `Message.lottieStickerMessage` **74** | `FutureProofMessage` | message_ **1** | Stickers | `found` | 1 | WAProto | [STICKERS](./WA_STICKERS.md) |
| `stickerPackMessage` | `Message.stickerPackMessage` **86** | `StickerPackMessage` | stickerPackId **1**, name **2**, publisher **3**, stickers[] **4**, fileLength **5**, +17 | Stickers | `found` | 1 | WAProto | [STICKERS](./WA_STICKERS.md) |
| `reactionMessage` | `Message.reactionMessage` **46** | `ReactionMessage` | key **1**, text **2**, groupingKey **3**, senderTimestampMs **4** | Reactions, comments, edits, pins | `found` | 1 | 2.26.49.6 | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `keepInChatMessage` | `Message.keepInChatMessage` **51** | `KeepInChatMessage` | key **1**, keepType **2**, timestampMs **3** | Reactions, comments, edits, pins | `found` | 1 | 2.26.49.6 | - |
| `encReactionMessage` | `Message.encReactionMessage` **56** | `C0145D6k` | targetMessageKey **1**, encPayload **2**, encIv **3** | Reactions, comments, edits, pins | `found` | 1 | WAProto | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `editedMessage` | `Message.editedMessage` **58** | `FutureProofMessage` | message_ **1** | Reactions, comments, edits, pins | `found` | 1 | WAProto | [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `pinInChatMessage` | `Message.pinInChatMessage` **63** | `PinInChatMessage` | key **1**, type **2**, senderTimestampMs **3** | Reactions, comments, edits, pins | `found` | 1 | WAProto | - |
| `encCommentMessage` | `Message.encCommentMessage` **71** | `C0143D6i` | targetMessageKey **1**, encPayload **2**, encIv **3** | Reactions, comments, edits, pins | `found` | 1 | WAProto | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `commentMessage` | `Message.commentMessage` **77** | `CommentMessage` | message_ **1**, targetMessageKey **2** | Reactions, comments, edits, pins | `found` | 1 | WAProto | [META_AI](./WA_META_AI.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `pollCreationMessage` | `Message.pollCreationMessage` **49** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Polls and questions | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollUpdateMessage` | `Message.pollUpdateMessage` **50** | `PollUpdateMessage` | pollCreationMessageKey **1**, vote **2**, metadata **3**, senderTimestampMs **4** | Polls and questions | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `pollCreationMessageV2` | `Message.pollCreationMessageV2` **60** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Polls and questions | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md), [GROUPS_AND_COMMUNITIES](./WA_GROUPS_AND_COMMUNITIES.md) |
| `pollCreationMessageV3` | `Message.pollCreationMessageV3` **64** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Polls and questions | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollResultSnapshotMessage` | `Message.pollResultSnapshotMessage` **88** | `PollResultSnapshotMessage` | name **1**, pollVotes[] **2**, contextInfo **3**, pollType **4** | Polls and questions | `found` | 1 | WAProto | [POLLS](./WA_POLLS.md) |
| `pollCreationOptionImageMessage` | `Message.pollCreationOptionImageMessage` **90** | `FutureProofMessage` | message_ **1** | Polls and questions | `found` | 2 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollCreationMessageV4` | `Message.pollCreationMessageV4` **93** | `FutureProofMessage` | message_ **1** | Polls and questions | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `questionMessage` | `Message.questionMessage` **101** | `FutureProofMessage` | message_ **1** | Polls and questions | `found` | 1 | 2.26.49.6 | - |
| `questionReplyMessage` | `Message.questionReplyMessage` **106** | `FutureProofMessage` | message_ **1** | Polls and questions | `found` | 1 | 2.26.49.6 | - |
| `questionResponseMessage` | `Message.questionResponseMessage` **107** | `D5B` | key **1**, text **2** | Polls and questions | `found` | 1 | 2.26.49.6 | - |
| `pollCreationMessageV5` | `Message.pollCreationMessageV5` **111** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Polls and questions | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollResultSnapshotMessageV3` | `Message.pollResultSnapshotMessageV3` **115** | `PollResultSnapshotMessage` | name **1**, pollVotes[] **2**, contextInfo **3**, pollType **4** | Polls and questions | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollCreationMessageV6` | `Message.pollCreationMessageV6` **119** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Polls and questions | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollAddOptionMessage` | `Message.pollAddOptionMessage` **121** | `PollAddOptionMessage` | pollCreationMessageKey **1**, addOption **2**, metadata **3** | Polls and questions | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `eventMessage` | `Message.eventMessage` **75** | `EventMessage` | contextInfo **1**, isCanceled **2**, name **3**, description **4**, location **5**, +7 | Events | `found` | 1 | WAProto | [EVENTS](./WA_EVENTS.md) |
| `encEventResponseMessage` | `Message.encEventResponseMessage` **76** | `EncEventResponseMessage` | eventCreationMessageKey **1**, encPayload **2**, encIv **3** | Events | `found` | 1 | WAProto | [EVENTS](./WA_EVENTS.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `eventCoverImage` | `Message.eventCoverImage` **85** | `FutureProofMessage` | message_ **1** | Events | `found` | 1 | WAProto | [EVENTS](./WA_EVENTS.md) |
| `eventInviteMessage` | `Message.eventInviteMessage` **122** | `DA7` | contextInfo **1**, eventId **2**, eventTitle **3**, jpegThumbnail **4**, startTime **5**, +8 | Events | `found` | 1 | 2.26.49.6 | [EVENTS](./WA_EVENTS.md) |
| `call` | `Message.call` **10** | `DA6` | callKey **1**, conversionSource **2**, conversionData **3**, conversionDelaySeconds **4**, ctwaSignals **5**, +8 | Calls | `found` | 1 | 2.26.49.6 | [CALL_SIGNALING](./WA_CALL_SIGNALING.md) |
| `scheduledCallCreationMessage` | `Message.scheduledCallCreationMessage` **61** | `ScheduledCallCreationMessage` | scheduledTimestampMs **1**, callType **2**, title **3** | Calls | `found` | 1 | WAProto | - |
| `scheduledCallEditMessage` | `Message.scheduledCallEditMessage` **65** | `ScheduledCallEditMessage` | key **1**, editType **2** | Calls | `found` | 1 | WAProto | - |
| `callLogMesssage` | `Message.callLogMesssage` **69** | `CallLogMessage` | isVideo **1**, callOutcome **2**, durationSecs **3**, callType **4**, participants[] **5** | Calls | `found` | 1 | WAProto | [CALL_SIGNALING](./WA_CALL_SIGNALING.md) |
| `bcallMessage` | `Message.bcallMessage` **72** | `BCallMessage` | sessionId **1**, mediaType **2**, masterKey **3**, caption **4** | Calls | `found` | 1 | WAProto | [CALL_SIGNALING](./WA_CALL_SIGNALING.md) |
| `sendPaymentMessage` | `Message.sendPaymentMessage` **16** | `C0192D8g` | noteMessage **2**, requestMessageKey **3**, background **4**, transactionData **5**, gift **6** | Payments and commerce | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `requestPaymentMessage` | `Message.requestPaymentMessage` **22** | `RequestPaymentMessage` | currencyCodeIso4217 **1**, amount1000 **2**, requestFrom **3**, noteMessage **4**, expiryTimestamp **5**, +2 | Payments and commerce | `found` | 1 | WAProto | [PAYMENTS](./WA_PAYMENTS.md) |
| `declinePaymentRequestMessage` | `Message.declinePaymentRequestMessage` **23** | `C0033D2a` | key **1** | Payments and commerce | `found` | 1 | WAProto | [PAYMENTS](./WA_PAYMENTS.md) |
| `cancelPaymentRequestMessage` | `Message.cancelPaymentRequestMessage` **24** | `D2Z` | key **1** | Payments and commerce | `found` | 1 | WAProto | [PAYMENTS](./WA_PAYMENTS.md) |
| `productMessage` | `Message.productMessage` **30** | `ProductMessage` | product **1**, businessOwnerJid **2**, catalog **4**, body **5**, footer **6**, +1 | Payments and commerce | `found` | 1 | WAProto | - |
| `orderMessage` | `Message.orderMessage` **38** | `DAE` | orderId **1**, thumbnail **2**, itemCount **3**, status **4**, surface **5**, +9 | Payments and commerce | `found` | 1 | 2.26.49.6 | - |
| `invoiceMessage` | `Message.invoiceMessage` (**41** WAProto) | not in 2.27.2.2 proto | - | Payments and commerce | `found` (old WAProto) / absent in 2.27.2.2 | 1 | 2.26.36.1 | - |
| `paymentInviteMessage` | `Message.paymentInviteMessage` **44** | `PaymentInviteMessage` | field1 **1**, expiryTimestamp **2**, incentiveEligible **3**, referralId **4**, inviteType **5** | Payments and commerce | `found` | 1 | 2.26.49.6 | - |
| `paymentReminderMessage` | `Message.paymentReminderMessage` **124** | `PaymentReminderMessage` | reminderId **1**, instanceId **2**, description **3**, frequency **4**, status **5**, +4 | Payments and commerce | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `splitPaymentMessage` | `Message.splitPaymentMessage` **125** | `SplitPaymentMessage` | splitId **1**, totalAmount **2**, description **3**, requesterJid **4**, participants[] **5**, +2 | Payments and commerce | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `splitPaymentUpdateMessage` | `Message.splitPaymentUpdateMessage` **128** | `SplitPaymentUpdateMessage` | splitId **1**, participantJid **2** | Payments and commerce | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `highlyStructuredMessage` | `Message.highlyStructuredMessage` **14** | `HighlyStructuredMessage` | namespace **1**, elementName **2**, params[] **3**, fallbackLg **4**, fallbackLc **5**, +4 | Interactive and templates | `found` | 1 | WAProto | - |
| `templateMessage` | `Message.templateMessage` **25** | `TemplateMessage` | format__1 **1**, format__2 **2**, format__5 **5**, contextInfo **3**, hydratedTemplate **4**, +1 | Interactive and templates | `found` | 1 | 2.26.49.6 | - |
| `templateButtonReplyMessage` | `Message.templateButtonReplyMessage` **29** | `TemplateButtonReplyMessage` | selectedId **1**, selectedDisplayText **2**, contextInfo **3**, selectedIndex **4**, selectedCarouselCardIndex **5** | Interactive and templates | `found` | 1 | WAProto | - |
| `listMessage` | `Message.listMessage` **36** | `ListMessage` | title **1**, description **2**, buttonText **3**, listType **4**, sections[] **5**, +3 | Interactive and templates | `found` | 1 | WAProto | - |
| `listResponseMessage` | `Message.listResponseMessage` **39** | `ListResponseMessage` | title **1**, listType **2**, singleSelectReply **3**, contextInfo **4**, description **5** | Interactive and templates | `found` | 1 | WAProto | - |
| `buttonsMessage` | `Message.buttonsMessage` **42** | `ButtonsMessage` | header__1 **1**, header__2 **2**, header__3 **3**, header__4 **4**, header__5 **5**, +5 | Interactive and templates | `found` | 1 | 2.26.49.6 | - |
| `buttonsResponseMessage` | `Message.buttonsResponseMessage` **43** | `ButtonsResponseMessage` | selectedButtonId **1**, response__2 **2**, contextInfo **3**, type **4** | Interactive and templates | `found` | 1 | 2.26.49.6 | - |
| `interactiveMessage` | `Message.interactiveMessage` **45** | `InteractiveMessage` | header **1**, body **2**, footer **3**, interactiveMessage__4 **4**, interactiveMessage__5 **5**, +5 | Interactive and templates | `found` | 1 | 2.26.49.6 | - |
| `interactiveResponseMessage` | `Message.interactiveResponseMessage` **48** | `InteractiveResponseMessage` | body **1**, interactiveResponseMessage__2 **2**, contextInfo **15** | Interactive and templates | `found` | 1 | 2.26.49.6 | - |
| `conditionalRevealMessage` | `Message.conditionalRevealMessage` **120** | `ConditionalRevealMessage` | encPayload **1**, encIv **2**, conditionalRevealMessageType **3**, revealKeyId **4** | Interactive and templates | `found` | 1 | 2.26.49.6 | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `statusMentionMessage` | `Message.statusMentionMessage` **87** | `FutureProofMessage` | message_ **1** | Status | `found` | 1 | WAProto | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `groupStatusMentionMessage` | `Message.groupStatusMentionMessage` **92** | `FutureProofMessage` | message_ **1** | Status | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusAddYours` | `Message.statusAddYours` (**95** WAProto) | not in 2.27.2.2 proto | - | Status | `found` (old WAProto) / absent in 2.27.2.2 | 1 | 2.26.36.1 | - |
| `groupStatusMessage` | `Message.groupStatusMessage` **96** | `FutureProofMessage` | message_ **1** | Status | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusNotificationMessage` | `Message.statusNotificationMessage` **98** | `StatusNotificationMessage` | responseMessageKey **1**, originalMessageKey **2**, type **3** | Status | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `groupStatusMessageV2` | `Message.groupStatusMessageV2` **103** | `FutureProofMessage` | message_ **1** | Status | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusQuestionAnswerMessage` | `Message.statusQuestionAnswerMessage` **105** | `D5F` | key **1**, text **2** | Status | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusQuotedMessage` | `Message.statusQuotedMessage` **109** | `StatusQuotedMessage` | field1 **1**, text **2**, thumbnail **3**, originalStatusId **4** | Status | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusStickerInteractionMessage` | `Message.statusStickerInteractionMessage` **110** | `StatusStickerInteractionMessage` | key **1**, stickerKey **2**, type **3** | Status | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusLinkPreviewMetadata` | `Message.statusLinkPreviewMetadata` **130** | `C0053D2u` | field1 **1** | Status | `found` | 1 | 2.26.49.6 | - |
| `newsletterAdminInviteMessage` | `Message.newsletterAdminInviteMessage` **78** | `NewsletterAdminInviteMessage` | newsletterJid **1**, newsletterName **2**, jpegThumbnail **3**, caption **4**, inviteExpiration **5**, +1 | Newsletters and channels | `found` | 1 | WAProto | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterFollowerInviteMessage` | `Message.newsletterFollowerInviteMessage` **108** | `NewsletterFollowerInviteMessage` | newsletterJid **1**, newsletterName **2**, jpegThumbnail **3**, caption **4**, contextInfo **5** | Newsletters and channels | `found` | 1 | 2.26.49.6 | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterFollowerInviteMessageV2` | `Message.newsletterFollowerInviteMessageV2` **113** | `NewsletterFollowerInviteMessage` | newsletterJid **1**, newsletterName **2**, jpegThumbnail **3**, caption **4**, contextInfo **5** | Newsletters and channels | `found` | 1 | 2.26.49.6 | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterAdminProfileMessage` | `Message.newsletterAdminProfileMessage` **116** | `FutureProofMessage` | message_ **1** | Newsletters and channels | `found` | 1 | 2.26.49.6 | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterAdminProfileStatusMessage` | `Message.newsletterAdminProfileStatusMessage` **126** | `FutureProofMessage` | message_ **1** | Newsletters and channels | `found` | 1 | 2.26.49.6 | - |
| `newsletterScheduledMessage` | `Message.newsletterScheduledMessage` **132** | `FutureProofMessage` | message_ **1** | Newsletters and channels | `found` | 1 | WAProto | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `botInvokeMessage` | `Message.botInvokeMessage` **67** | `FutureProofMessage` | message_ **1** | Bots and AI | `found` | 1 | WAProto | [META_AI](./WA_META_AI.md), [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `richResponseMessage` | `Message.richResponseMessage` **97** | `C7wZ` | field1 **1**, submessages[] **2**, unifiedResponse **3**, contextInfo **4**, originalRecipientMetadata **5** | Bots and AI | `found` + `tested` (15 of 63 usages, render, 2.26.34.4) | 63 | 2.27.2.2 | [META_AI](./WA_META_AI.md) |
| `botTaskMessage` | `Message.botTaskMessage` **100** | `FutureProofMessage` | message_ **1** | Bots and AI | `found` | 1 | 2.26.49.6 | [META_AI](./WA_META_AI.md) |
| `botForwardedMessage` | `Message.botForwardedMessage` **104** | `FutureProofMessage` | message_ **1** | Bots and AI | `found` | 1 | 2.26.49.6 | [META_AI](./WA_META_AI.md) |
| `botPlatformRegistrationSuccessMessage` | `Message.botPlatformRegistrationSuccessMessage` **131** | `FutureProofMessage` | message_ **1** | Bots and AI | `found` | 1 | WAProto | - |
| `chat` | `Message.chat` **11** | `Chat` | displayName **1**, id **2** | Groups and history | `found` | 1 | WAProto | - |
| `groupInviteMessage` | `Message.groupInviteMessage` **28** | `GroupInviteMessage` | groupJid **1**, inviteCode **2**, inviteExpiration **3**, groupName **4**, jpegThumbnail **5**, +3 | Groups and history | `found` | 1 | WAProto | [GROUPS_AND_COMMUNITIES](./WA_GROUPS_AND_COMMUNITIES.md) |
| `groupMentionedMessage` | `Message.groupMentionedMessage` **62** | `FutureProofMessage` | message_ **1** | Groups and history | `found` | 1 | WAProto | - |
| `messageHistoryBundle` | `Message.messageHistoryBundle` **70** | `MessageHistoryBundle` | mimetype **1**, fileSha256 **2**, mediaKey **3**, fileEncSha256 **4**, directPath **5**, +3 | Groups and history | `found` | 1 | WAProto | [GROUP_HISTORY](./WA_GROUP_HISTORY.md) |
| `associatedChildMessage` | `Message.associatedChildMessage` **91** | `FutureProofMessage` | message_ **1** | Groups and history | `found` | 1 | 2.26.49.6 | - |
| `limitSharingMessage` | `Message.limitSharingMessage` **99** | `FutureProofMessage` | message_ **1** | Groups and history | `found` | 1 | 2.26.49.6 | - |
| `messageHistoryNotice` | `Message.messageHistoryNotice` **102** | `MessageHistoryNotice` | contextInfo **1**, messageHistoryMetadata **2**, botHistoryShareSyncMetadata **3** | Groups and history | `found` | 1 | 2.26.49.6 | [GROUP_HISTORY](./WA_GROUP_HISTORY.md) |
| `acp2SettingMessage` | `Message.acp2SettingMessage` **133** | `FutureProofMessage` | message_ **1** | Groups and history | `found` | 1 | 2.26.49.6 | - |
| `deviceSentMessage` | `Message.deviceSentMessage` **31** | `DeviceSentMessage` | destinationJid **1**, message_ **2**, phash **3** | Wrappers and visibility | `found` | 1 | WAProto | - |
| `viewOnceMessage` | `Message.viewOnceMessage` **37** | `FutureProofMessage` | message_ **1** | Wrappers and visibility | `found` | 1 | WAProto | [VIEW_ONCE](./WA_VIEW_ONCE.md), [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md) |
| `ephemeralMessage` | `Message.ephemeralMessage` **40** | `FutureProofMessage` | message_ **1** | Wrappers and visibility | `found` | 1 | 2.26.49.6 | [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `viewOnceMessageV2` | `Message.viewOnceMessageV2` **55** | `FutureProofMessage` | message_ **1** | Wrappers and visibility | `found` | 1 | 2.26.49.6 | [VIEW_ONCE](./WA_VIEW_ONCE.md), [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md) |
| `viewOnceMessageV2Extension` | `Message.viewOnceMessageV2Extension` **59** | `FutureProofMessage` | message_ **1** | Wrappers and visibility | `found` | 1 | WAProto | [VIEW_ONCE](./WA_VIEW_ONCE.md), [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md) |
| `placeholderMessage` | `Message.placeholderMessage` **80** | `C0048D2p` | field1 **1** | Wrappers and visibility | `found` | 2 | 2.26.49.6 | - |
| `senderKeyDistributionMessage` | `Message.senderKeyDistributionMessage` **2** | `SenderKeyDistributionMessage` | groupId **1**, axolotlSenderKeyDistributionMessage **2** | Key distribution and protocol | `found` | 1 | WAProto | - |
| `protocolMessage` | `Message.protocolMessage` **12** | `C0259DAy` | key **1**, type **2**, ephemeralExpiration **4**, ephemeralSettingTimestamp **5**, historySyncNotification **6**, +36 | Key distribution and protocol | `found` | 8 | 2.26.49.6 | [META_AI](./WA_META_AI.md), [INTEROP](./WA_INTEROP.md) |
| `fastRatchetKeySenderKeyDistributionMessage` | `Message.fastRatchetKeySenderKeyDistributionMessage` **15** | `SenderKeyDistributionMessage` | groupId **1**, axolotlSenderKeyDistributionMessage **2** | Key distribution and protocol | `found` | 1 | WAProto | - |
| `messageContextInfo` | `Message.messageContextInfo` **35** | `C0258DAx` | deviceListMetadata **1**, deviceListMetadataVersion **2**, messageSecret **3**, paddingBytes **4**, messageAddOnDurationInSecs **5**, +17 | Key distribution and protocol | `found` | 1 | 2.27.2.2 | [META_AI](./WA_META_AI.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `secretEncryptedMessage` | `Message.secretEncryptedMessage` **82** | `D84` | targetMessageKey **1**, encPayload **2**, encIv **3**, secretEncType **4** | Key distribution and protocol | `found` | 1 | 2.26.49.6 | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md), [POLLS](./WA_POLLS.md) |
| `groupRootKeyShare` | `Message.groupRootKeyShare` **123** | `C0028D1v` | keys[] **1** | Key distribution and protocol | `found` | 1 | 2.26.49.6 | - |
| `rootSecretDistributeMessage` | `Message.rootSecretDistributeMessage` **127** | `RootSecretDistributeMessage` | chatJid **1** | Key distribution and protocol | `found` | 1 | 2.26.49.6 | - |

Group sizes:

| Group | Messages |
|-------|----------|
| Text and media | 11 |
| Location and contacts | 6 |
| Stickers | 4 |
| Reactions, comments, edits, pins | 7 |
| Polls and questions | 14 |
| Events | 4 |
| Calls | 5 |
| Payments and commerce | 11 |
| Interactive and templates | 10 |
| Status | 10 |
| Newsletters and channels | 6 |
| Bots and AI | 5 |
| Groups and history | 8 |
| Wrappers and visibility | 6 |
| Key distribution and protocol | 7 |

---

## 4. Shared types and wrappers

Several `Message` fields reuse one proto type, so their key fields are identical and the discriminator is the field number alone (`found`, 2.27.2.2):

| Proto type | Fields using it | Catalogued names |
|------------|-----------------|------------------|
| `FutureProofMessage` | 28 | `viewOnceMessage`, `ephemeralMessage`, `documentWithCaptionMessage`, `viewOnceMessageV2`, `editedMessage`, `viewOnceMessageV2Extension`, `groupMentionedMessage`, `botInvokeMessage`, `lottieStickerMessage`, `eventCoverImage`, `statusMentionMessage`, `pollCreationOptionImageMessage`, `associatedChildMessage`, `groupStatusMentionMessage`, `pollCreationMessageV4`, `groupStatusMessage`, `limitSharingMessage`, `botTaskMessage`, `questionMessage`, `groupStatusMessageV2`, `botForwardedMessage`, `questionReplyMessage`, `newsletterAdminProfileMessage`, `spoilerMessage`, `newsletterAdminProfileStatusMessage`, `botPlatformRegistrationSuccessMessage`, `newsletterScheduledMessage`, `acp2SettingMessage` |
| `DA3` | 5 | `pollCreationMessage`, `pollCreationMessageV2`, `pollCreationMessageV3`, `pollCreationMessageV5`, `pollCreationMessageV6` |
| `PollResultSnapshotMessage` | 2 | `pollResultSnapshotMessage`, `pollResultSnapshotMessageV3` |
| `C0239DAb` | 2 | `videoMessage`, `ptvMessage` |
| `NewsletterFollowerInviteMessage` | 2 | `newsletterFollowerInviteMessage`, `newsletterFollowerInviteMessageV2` |
| `SenderKeyDistributionMessage` | 2 | `senderKeyDistributionMessage`, `fastRatchetKeySenderKeyDistributionMessage` |

`FutureProofMessage` (`message_` **1** as extracted; a nested `Message` per the research archive's per-message info.md) is the wrapper used by 31 of the 119 2.27.2.2 fields: for those the catalog documents the *position* (field number), and the payload semantics live in the inner `Message`. The `Message` container also appears in 2 reduced copies in 2.27.2.2 (`D79` (3 fields), `C0224D9m` (9 fields); `found`, same numbers as the full container for the fields they share); what they are used for was not traced here (`unknown`).

---

## 5. Fields in 2.27.2.2 not in the catalog

`Message` declares 8 fields that have no `Messages/<name>/` entry in the research archive (`found`, field and type only; purpose of each is `unknown` unless the name is self-explanatory, and that is `inferred`):

| Field | Number | Proto type (2.27.2.2) | In Business 2.27.2.2 |
|-------|--------|-----------------------|----------------------|
| `audioStickerMessage` | **134** | `FutureProofMessage` | yes |
| `instantImageMessage` | **135** | `DAZ` | yes |
| `botGroupParticipantMessage` | **137** | `FutureProofMessage` | yes |
| `requestLocationUpdateMessage` | **138** | `D72` | yes |
| `vpcRequestMessage` | **139** | `PW9` | yes |
| `instantVideoMessage` | **140** | `C0239DAb` | yes |
| `paymentDetailsMessage` | **141** | `C0213D9b` | yes |
| `audioStickerPackMessage` | **142** | `FutureProofMessage` | yes |

Business parity (`C0175CTq` vs `C0260DAz`): 0 field(s) only in Business (none); 0 only in consumer (none); same-name fields with a different number: 0 (`found`).

---

## 6. Catalogued but absent from 2.27.2.2

These research archive entries come from the old WAProto text (`WAProto.proto` of the sibling baron-baileys-v2 repo, as cited in each info.md). Their field number is **not declared** in the 2.27.2.2 `Message` (`found`, absent in both consumer and Business) and none of the three is declared in the 2.26.49.6 proto either (research archive `Tools/proto-extractor/research/2.26.49.6/`, grep, `found`). Whether older builds ever shipped them or the old WAProto text carried server-only fields is `unknown`.

| Name | WAProto number | Research archive type | Note |
|------|----------------|------------|------|
| `invoiceMessage` | 41 | InvoiceMessage | note/token/attachmentType carrier |
| `statusAddYours` | 95 | FutureProofMessage | name matches `STATUS_ADD_YOURS` of `StatusNotificationType` (`inferred` link) |
| `stickerSyncRmrMessage` | 47 | StickerSyncRMRMessage | `RMR` expansion not established in the research archive |

---

## 7. Notes / limits

- Static analysis only. Nothing in this catalog was sent to or received from a live WhatsApp server; no traffic was intercepted. The one `tested` tier in the research archive is a device render of `richResponseMessage` examples on 2.26.34.4, not server acceptance.
- Field numbers, types and key fields were read from the 2.27.2.2 proto extraction by the generator on 2026-12-31. Per-message info.md text (rendering, constraints, send path) was **not** re-verified for 2.27.2.2: only two entries (`richResponseMessage` and `extendedTextMessage`) carry a 2.27.2.2 comparison section in the research archive; the rest are tagged with the newest version they mention (column Archive ver.).
- 0 field-number mismatches between the research archive's schema.json/info.md and the 2.27.2.2 proto (the research archive numbers agree with the 2.27.2.2 proto for every present field).
- Key fields show the 2.27.2.2 proto type, which can have grown or shrunk relative to the research archive's schema.json (e.g. `extendedTextMessage` lost `endCardTiles` **36** in 2.26.49.6 per its info.md, `found`). Enum values are not listed here; read `Messages/<name>/schema.json`.
- Types whose field names were not recovered appear as `fieldN`; types without a block in the extraction show `type not extracted`, scalars show `scalar`.
- The Group column is an editorial assignment, not a protocol property. The Docs column is a text match (name mentioned at least twice), not a statement that the report fully documents the message.
- Who may send each message, whether the server relays it unchanged, and whether current clients render it are `unknown` for every row unless the per-message info.md records a test.
- `FutureProofMessage` wrappers hide the inner payload type; the catalog does not resolve which `Message` fields may appear inside a given wrapper (`unknown`).
- Obfuscated class ids (`C0260DAz`, `C0175CTq` and the type ids above) are valid for 2.27.2.2 only; they rotate per build.
- Regenerate with `python3 Tools/docs-export/gen_message_catalog.py` in the project's research archive after `Tools/proto-extractor/research/<version>/` or `Messages/` changes.

### 7.1 Unknown / unverified items

| Item | Status |
|------|--------|
| Purpose of the 8 uncatalogued `Message` fields (section 5) | `unknown` |
| Origin of the 3 catalogued-but-absent fields (section 6) | `unknown` |
| Use of the reduced `Message` copies `D79` (3 fields), `C0224D9m` (9 fields) | `unknown` |
| Inner payload types allowed per `FutureProofMessage` wrapper | `unknown` |
| Server acceptance / relay rules for every message | `unknown` (no live test) |
| Per-message info.md rendering text re-checked on 2.27.2.2 | not re-verified except 2 entries |
| Enum value lists of nested types | not re-read for 2.27.2.2 |
| Business-only behaviour of messages present in both builds | not re-verified |

