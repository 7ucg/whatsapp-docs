<!-- src-sha1: 7acc621504e5e1547a3f60c6e44c4075910aabad -->
# Каталог wire-сообщений WhatsApp — Full RE Report
**Версия:** 2.27.2.2 | **Дата:** 2026-12-31
**Охват:** каталог 114 wire-сообщений, документированных в репозитории research archive (`Message.<field>` верхнеуровневого protobuf `Message`): номера полей и proto-типы, заново считанные из извлечённого proto 2.27.2.2, ключевые поля, группа, уровень доказательности, запускаемые случаи использования, перекрёстные ссылки на тематические отчёты; поля, присутствующие в 2.27.2.2, но ещё не внесённые в каталог; сгенерировано из `Messages/` репозитория research archive + research-archive index

---

## 1. Обзор

Каждый тип полезной нагрузки, который клиент WhatsApp кладёт в сообщение, — это одно поле верхнеуровневого protobuf `Message` (`C0260DAz` в потребительской сборке 2.27.2.2, `C0175CTq` в Business; `found`, `Tools/proto-extractor/research/2.27.2.2/`). Контейнер `Message` объявляет **119 полей** в 2.27.2.2 (Business: 119). Research archive документирует **114** из них как записи `Messages/<name>/` (info, attributes, schema, запускаемые `usages/`); эта страница — индекс этого каталога. Она не повторяет описания отдельных сообщений: она даёт сведения для маршрутизации (номер поля, proto-тип, ключевые поля), уровень доказательности, число запускаемых случаев использования и тематический отчёт, где сообщение разобрано подробно.

| Факт | Значение | Уровень |
|------|----------|---------|
| Объявлено полей `Message`, 2.27.2.2 consumer | 119 (класс `C0260DAz`) | `found` |
| Объявлено полей `Message`, 2.27.2.2 Business | 119 (класс `C0175CTq`) | `found` |
| Внесено в каталог research archive | 114 (111 присутствуют в 2.27.2.2, 3 отсутствуют) | `found` |
| Объявлено в 2.27.2.2, но не внесено в каталог | 8 (раздел 5) | `found` |
| Запускаемые случаи использования (`usages/*/send.js`) | 185 на 114 сообщений; у 4 сообщений больше одного | `found` (файлы существуют) |
| Сообщения как минимум с одним протестированным использованием | 1 (`richResponseMessage`; 15 usages, рендер на устройстве на 2.26.34.4) | `tested` |
| Сообщения с перекрёстной ссылкой на тематический отчёт | 67 из 114 | - |
| Расхождения номеров полей, research archive vs proto 2.27.2.2 | 0 | `found` |

Proto 2.27.2.2 — это извлечение с **обфусцированными именами**: имена и номера полей настоящие (восстановлены из info-строк protobuf-lite), имена классов ротируются от сборки к сборке. Показанные здесь id классов относятся только к 2.27.2.2; в 2.26.49.6 они были другими и снова изменятся.

Связанные отчёты: [WA_MESSAGE_STANZA_EXTENSIONS](./WA_MESSAGE_STANZA_EXTENSIONS.md) описывает XML-станзу `<message>` вокруг этих payload, [WA_MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) — слой `messageSecret` / `secretEncryptedMessage`, [WA_BINARY_NODE_ENCODING](./WA_BINARY_NODE_ENCODING.md) — транспортное кодирование. Этот каталог — единственный отчёт, индексированный по `Message.<field>`.

---

## 2. Как читать каталог

| Столбец | Значение |
|---------|----------|
| Name | Короткое имя в research archive = имя поля в `Message` (lowerCamelCase, как пишет proto; `callLogMesssage` сохраняет тройную `s`) |
| Wire path | `Message.<field>` с **номером поля** из proto 2.27.2.2. Строки сообщений, отсутствующих в 2.27.2.2, содержат номер из более старого WAProto в research archive |
| Proto type | Тип поля в 2.27.2.2: читаемое имя, за которым в обратных кавычках следует обфусцированный id, если `name_map.json` разрешает обфусцированный класс; просто `Name`, если proto уже использует читаемое имя; просто обфусцированный id, если разрешить не удалось. `[]` = repeated |
| Key fields | Первые пять полей этого типа как имя и **номер** (`[]` = repeated), затем `+N` для остальных. `FutureProofMessage` — обёртка из одного поля (`message_` **1**, извлечённое имя): реальный payload внутри, см. раздел 4 |
| Group | Тематическая группа, назначенная вручную (в research archive нет атрибута группы); сортировка по группе, затем по номеру поля |
| Tier | Уровень доказательности строки. Номер поля, тип и ключевые поля — `found` (статический анализ, извлечение proto). `tested` встречается только там, где использование фиксирует рантайм-рендер. Поведение, рендер, приём сервером и то, кто может отправлять сообщение, — `inferred` или `unknown`, если info.md отдельного сообщения не говорит иного |
| Usages | Число каталогов `Messages/<name>/usages/<case>/` (каждый — запускаемый пример `snowi.sendjson`). Только количество: код остаётся в research archive и здесь не воспроизводится |
| Archive ver. | Новейшая версия, которую info.md сообщения упоминает в заголовке раздела или в `research_versions`; `WAProto` = только старый текст WAProto. Содержимое info.md старше 2.27.2.2 для этой страницы **не** перечитывалось, только номера и типы |
| Docs | Отчёты в этом репозитории, упоминающие имя поля не менее двух раз (первые два); `-`, если таких нет. Упоминание — не полное описание |

Не считайте строку `found` доказательством того, что клиент вправе её отправить: большинство из них — управляющие сообщения, отправляемые сервером или клиентом, и ничто здесь не отправлялось на живой сервер (см. раздел 7).

---

## 3. Каталог

| Name | Wire path | Proto type (2.27.2.2) | Key fields | Group | Tier | Usages | Archive ver. | Docs |
|------|-----------|-----------------------|------------|-------|------|--------|------------|------|
| `conversation` | `Message.conversation` **1** | `string` | scalar | Текст и медиа | `found` | 1 | WAProto | - |
| `imageMessage` | `Message.imageMessage` **3** | `DAZ` | url **1**, mimetype **2**, caption **3**, fileSha256 **4**, fileLength **5**, +24 | Текст и медиа | `found` | 1 | 2.26.49.6 | [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md), [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `extendedTextMessage` | `Message.extendedTextMessage` **6** | `C0238DAa` | text **1**, matchedText **2**, description **5**, title **6**, textArgb **7**, +26 | Текст и медиа | `found` | 1 | 2.26.49.6 | [INTEROP](./WA_INTEROP.md) |
| `documentMessage` | `Message.documentMessage` **7** | `DAW` | url **1**, mimetype **2**, title **3**, fileSha256 **4**, fileLength **5**, +17 | Текст и медиа | `found` | 1 | 2.26.49.6 | - |
| `audioMessage` | `Message.audioMessage` **8** | `DAO` | url **1**, mimetype **2**, fileSha256 **3**, fileLength **4**, seconds **5**, +12 | Текст и медиа | `found` | 1 | 2.26.49.6 | [STICKERS](./WA_STICKERS.md) |
| `videoMessage` | `Message.videoMessage` **9** | `C0239DAb` | url **1**, mimetype **2**, fileSha256 **3**, fileLength **4**, seconds **5**, +26 | Текст и медиа | `found` | 1 | 2.26.49.6 | - |
| `documentWithCaptionMessage` | `Message.documentWithCaptionMessage` **53** | `FutureProofMessage` | message_ **1** | Текст и медиа | `found` | 1 | 2.26.49.6 | [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `ptvMessage` | `Message.ptvMessage` **66** | `C0239DAb` | url **1**, mimetype **2**, fileSha256 **3**, fileLength **4**, seconds **5**, +26 | Текст и медиа | `found` | 1 | 2.26.49.6 | [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md), [INTEROP](./WA_INTEROP.md) |
| `albumMessage` | `Message.albumMessage` **83** | `C0177D7r` | caption **1**, expectedImageCount **2**, expectedVideoCount **3**, contextInfo **17** | Текст и медиа | `found` | 1 | 2.26.49.6 | - |
| `spoilerMessage` | `Message.spoilerMessage` **118** | `FutureProofMessage` | message_ **1** | Текст и медиа | `found` | 1 | 2.26.49.6 | - |
| `musicMessage` | `Message.musicMessage` **129** | `C00175hw` | embeddedMusic **1**, songUri **2**, artworkUri **3**, style **4**, contextInfo **5**, +1 | Текст и медиа | `found` | 1 | 2.26.49.6 | - |
| `contactMessage` | `Message.contactMessage` **4** | `ContactMessage` | displayName **1**, vcard **16**, contextInfo **17**, isSelfContact **18** | Геолокация и контакты | `found` | 1 | WAProto | - |
| `locationMessage` | `Message.locationMessage` **5** | `LocationMessage` | degreesLatitude **1**, degreesLongitude **2**, name **3**, address **4**, url **5**, +7 | Геолокация и контакты | `found` | 1 | WAProto | - |
| `contactsArrayMessage` | `Message.contactsArrayMessage` **13** | `ContactsArrayMessage` | displayName **1**, contacts[] **2**, contextInfo **17** | Геолокация и контакты | `found` | 1 | WAProto | - |
| `liveLocationMessage` | `Message.liveLocationMessage` **18** | `LiveLocationMessage` | degreesLatitude **1**, degreesLongitude **2**, accuracyInMeters **3**, speedInMps **4**, degreesClockwiseFromMagneticNorth **5**, +5 | Геолокация и контакты | `found` | 1 | WAProto | - |
| `requestPhoneNumberMessage` | `Message.requestPhoneNumberMessage` **54** | `RequestPhoneNumberMessage_C0050D2r` | contextInfo **1** | Геолокация и контакты | `found` | 1 | 2.26.49.6 | - |
| `requestLocationMessage` | `Message.requestLocationMessage` **136** | `RequestPhoneNumberMessage` | contextInfo **1** | Геолокация и контакты | `found` | 1 | 2.26.49.6 | - |
| `stickerMessage` | `Message.stickerMessage` **26** | `StickerMessage` | url **1**, fileSha256 **2**, fileEncSha256 **3**, mediaKey **4**, mimetype **5**, +18 | Стикеры | `found` | 1 | 2.26.49.6 | [STICKERS](./WA_STICKERS.md) |
| `stickerSyncRmrMessage` | `Message.stickerSyncRmrMessage` (**47** WAProto) | нет в proto 2.27.2.2 | - | Стикеры | `found` (старый WAProto) / отсутствует в 2.27.2.2 | 1 | 2.26.36.1 | [STICKERS](./WA_STICKERS.md) |
| `lottieStickerMessage` | `Message.lottieStickerMessage` **74** | `FutureProofMessage` | message_ **1** | Стикеры | `found` | 1 | WAProto | [STICKERS](./WA_STICKERS.md) |
| `stickerPackMessage` | `Message.stickerPackMessage` **86** | `StickerPackMessage` | stickerPackId **1**, name **2**, publisher **3**, stickers[] **4**, fileLength **5**, +17 | Стикеры | `found` | 1 | WAProto | [STICKERS](./WA_STICKERS.md) |
| `reactionMessage` | `Message.reactionMessage` **46** | `ReactionMessage` | key **1**, text **2**, groupingKey **3**, senderTimestampMs **4** | Реакции, комментарии, правки, закрепления | `found` | 1 | 2.26.49.6 | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `keepInChatMessage` | `Message.keepInChatMessage` **51** | `KeepInChatMessage` | key **1**, keepType **2**, timestampMs **3** | Реакции, комментарии, правки, закрепления | `found` | 1 | 2.26.49.6 | - |
| `encReactionMessage` | `Message.encReactionMessage` **56** | `C0145D6k` | targetMessageKey **1**, encPayload **2**, encIv **3** | Реакции, комментарии, правки, закрепления | `found` | 1 | WAProto | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `editedMessage` | `Message.editedMessage` **58** | `FutureProofMessage` | message_ **1** | Реакции, комментарии, правки, закрепления | `found` | 1 | WAProto | [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `pinInChatMessage` | `Message.pinInChatMessage` **63** | `PinInChatMessage` | key **1**, type **2**, senderTimestampMs **3** | Реакции, комментарии, правки, закрепления | `found` | 1 | WAProto | - |
| `encCommentMessage` | `Message.encCommentMessage` **71** | `C0143D6i` | targetMessageKey **1**, encPayload **2**, encIv **3** | Реакции, комментарии, правки, закрепления | `found` | 1 | WAProto | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `commentMessage` | `Message.commentMessage` **77** | `CommentMessage` | message_ **1**, targetMessageKey **2** | Реакции, комментарии, правки, закрепления | `found` | 1 | WAProto | [META_AI](./WA_META_AI.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `pollCreationMessage` | `Message.pollCreationMessage` **49** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Опросы и вопросы | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollUpdateMessage` | `Message.pollUpdateMessage` **50** | `PollUpdateMessage` | pollCreationMessageKey **1**, vote **2**, metadata **3**, senderTimestampMs **4** | Опросы и вопросы | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `pollCreationMessageV2` | `Message.pollCreationMessageV2` **60** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Опросы и вопросы | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md), [GROUPS_AND_COMMUNITIES](./WA_GROUPS_AND_COMMUNITIES.md) |
| `pollCreationMessageV3` | `Message.pollCreationMessageV3` **64** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Опросы и вопросы | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollResultSnapshotMessage` | `Message.pollResultSnapshotMessage` **88** | `PollResultSnapshotMessage` | name **1**, pollVotes[] **2**, contextInfo **3**, pollType **4** | Опросы и вопросы | `found` | 1 | WAProto | [POLLS](./WA_POLLS.md) |
| `pollCreationOptionImageMessage` | `Message.pollCreationOptionImageMessage` **90** | `FutureProofMessage` | message_ **1** | Опросы и вопросы | `found` | 2 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollCreationMessageV4` | `Message.pollCreationMessageV4` **93** | `FutureProofMessage` | message_ **1** | Опросы и вопросы | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `questionMessage` | `Message.questionMessage` **101** | `FutureProofMessage` | message_ **1** | Опросы и вопросы | `found` | 1 | 2.26.49.6 | - |
| `questionReplyMessage` | `Message.questionReplyMessage` **106** | `FutureProofMessage` | message_ **1** | Опросы и вопросы | `found` | 1 | 2.26.49.6 | - |
| `questionResponseMessage` | `Message.questionResponseMessage` **107** | `D5B` | key **1**, text **2** | Опросы и вопросы | `found` | 1 | 2.26.49.6 | - |
| `pollCreationMessageV5` | `Message.pollCreationMessageV5` **111** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Опросы и вопросы | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollResultSnapshotMessageV3` | `Message.pollResultSnapshotMessageV3` **115** | `PollResultSnapshotMessage` | name **1**, pollVotes[] **2**, contextInfo **3**, pollType **4** | Опросы и вопросы | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollCreationMessageV6` | `Message.pollCreationMessageV6` **119** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Опросы и вопросы | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollAddOptionMessage` | `Message.pollAddOptionMessage` **121** | `PollAddOptionMessage` | pollCreationMessageKey **1**, addOption **2**, metadata **3** | Опросы и вопросы | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `eventMessage` | `Message.eventMessage` **75** | `EventMessage` | contextInfo **1**, isCanceled **2**, name **3**, description **4**, location **5**, +7 | События | `found` | 1 | WAProto | [EVENTS](./WA_EVENTS.md) |
| `encEventResponseMessage` | `Message.encEventResponseMessage` **76** | `EncEventResponseMessage` | eventCreationMessageKey **1**, encPayload **2**, encIv **3** | События | `found` | 1 | WAProto | [EVENTS](./WA_EVENTS.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `eventCoverImage` | `Message.eventCoverImage` **85** | `FutureProofMessage` | message_ **1** | События | `found` | 1 | WAProto | [EVENTS](./WA_EVENTS.md) |
| `eventInviteMessage` | `Message.eventInviteMessage` **122** | `DA7` | contextInfo **1**, eventId **2**, eventTitle **3**, jpegThumbnail **4**, startTime **5**, +8 | События | `found` | 1 | 2.26.49.6 | [EVENTS](./WA_EVENTS.md) |
| `call` | `Message.call` **10** | `DA6` | callKey **1**, conversionSource **2**, conversionData **3**, conversionDelaySeconds **4**, ctwaSignals **5**, +8 | Звонки | `found` | 1 | 2.26.49.6 | [CALL_SIGNALING](./WA_CALL_SIGNALING.md) |
| `scheduledCallCreationMessage` | `Message.scheduledCallCreationMessage` **61** | `ScheduledCallCreationMessage` | scheduledTimestampMs **1**, callType **2**, title **3** | Звонки | `found` | 1 | WAProto | - |
| `scheduledCallEditMessage` | `Message.scheduledCallEditMessage` **65** | `ScheduledCallEditMessage` | key **1**, editType **2** | Звонки | `found` | 1 | WAProto | - |
| `callLogMesssage` | `Message.callLogMesssage` **69** | `CallLogMessage` | isVideo **1**, callOutcome **2**, durationSecs **3**, callType **4**, participants[] **5** | Звонки | `found` | 1 | WAProto | [CALL_SIGNALING](./WA_CALL_SIGNALING.md) |
| `bcallMessage` | `Message.bcallMessage` **72** | `BCallMessage` | sessionId **1**, mediaType **2**, masterKey **3**, caption **4** | Звонки | `found` | 1 | WAProto | [CALL_SIGNALING](./WA_CALL_SIGNALING.md) |
| `sendPaymentMessage` | `Message.sendPaymentMessage` **16** | `C0192D8g` | noteMessage **2**, requestMessageKey **3**, background **4**, transactionData **5**, gift **6** | Платежи и коммерция | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `requestPaymentMessage` | `Message.requestPaymentMessage` **22** | `RequestPaymentMessage` | currencyCodeIso4217 **1**, amount1000 **2**, requestFrom **3**, noteMessage **4**, expiryTimestamp **5**, +2 | Платежи и коммерция | `found` | 1 | WAProto | [PAYMENTS](./WA_PAYMENTS.md) |
| `declinePaymentRequestMessage` | `Message.declinePaymentRequestMessage` **23** | `C0033D2a` | key **1** | Платежи и коммерция | `found` | 1 | WAProto | [PAYMENTS](./WA_PAYMENTS.md) |
| `cancelPaymentRequestMessage` | `Message.cancelPaymentRequestMessage` **24** | `D2Z` | key **1** | Платежи и коммерция | `found` | 1 | WAProto | [PAYMENTS](./WA_PAYMENTS.md) |
| `productMessage` | `Message.productMessage` **30** | `ProductMessage` | product **1**, businessOwnerJid **2**, catalog **4**, body **5**, footer **6**, +1 | Платежи и коммерция | `found` | 1 | WAProto | - |
| `orderMessage` | `Message.orderMessage` **38** | `DAE` | orderId **1**, thumbnail **2**, itemCount **3**, status **4**, surface **5**, +9 | Платежи и коммерция | `found` | 1 | 2.26.49.6 | - |
| `invoiceMessage` | `Message.invoiceMessage` (**41** WAProto) | нет в proto 2.27.2.2 | - | Платежи и коммерция | `found` (старый WAProto) / отсутствует в 2.27.2.2 | 1 | 2.26.36.1 | - |
| `paymentInviteMessage` | `Message.paymentInviteMessage` **44** | `PaymentInviteMessage` | field1 **1**, expiryTimestamp **2**, incentiveEligible **3**, referralId **4**, inviteType **5** | Платежи и коммерция | `found` | 1 | 2.26.49.6 | - |
| `paymentReminderMessage` | `Message.paymentReminderMessage` **124** | `PaymentReminderMessage` | reminderId **1**, instanceId **2**, description **3**, frequency **4**, status **5**, +4 | Платежи и коммерция | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `splitPaymentMessage` | `Message.splitPaymentMessage` **125** | `SplitPaymentMessage` | splitId **1**, totalAmount **2**, description **3**, requesterJid **4**, participants[] **5**, +2 | Платежи и коммерция | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `splitPaymentUpdateMessage` | `Message.splitPaymentUpdateMessage` **128** | `SplitPaymentUpdateMessage` | splitId **1**, participantJid **2** | Платежи и коммерция | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `highlyStructuredMessage` | `Message.highlyStructuredMessage` **14** | `HighlyStructuredMessage` | namespace **1**, elementName **2**, params[] **3**, fallbackLg **4**, fallbackLc **5**, +4 | Интерактив и шаблоны | `found` | 1 | WAProto | - |
| `templateMessage` | `Message.templateMessage` **25** | `TemplateMessage` | format__1 **1**, format__2 **2**, format__5 **5**, contextInfo **3**, hydratedTemplate **4**, +1 | Интерактив и шаблоны | `found` | 1 | 2.26.49.6 | - |
| `templateButtonReplyMessage` | `Message.templateButtonReplyMessage` **29** | `TemplateButtonReplyMessage` | selectedId **1**, selectedDisplayText **2**, contextInfo **3**, selectedIndex **4**, selectedCarouselCardIndex **5** | Интерактив и шаблоны | `found` | 1 | WAProto | - |
| `listMessage` | `Message.listMessage` **36** | `ListMessage` | title **1**, description **2**, buttonText **3**, listType **4**, sections[] **5**, +3 | Интерактив и шаблоны | `found` | 1 | WAProto | - |
| `listResponseMessage` | `Message.listResponseMessage` **39** | `ListResponseMessage` | title **1**, listType **2**, singleSelectReply **3**, contextInfo **4**, description **5** | Интерактив и шаблоны | `found` | 1 | WAProto | - |
| `buttonsMessage` | `Message.buttonsMessage` **42** | `ButtonsMessage` | header__1 **1**, header__2 **2**, header__3 **3**, header__4 **4**, header__5 **5**, +5 | Интерактив и шаблоны | `found` | 1 | 2.26.49.6 | - |
| `buttonsResponseMessage` | `Message.buttonsResponseMessage` **43** | `ButtonsResponseMessage` | selectedButtonId **1**, response__2 **2**, contextInfo **3**, type **4** | Интерактив и шаблоны | `found` | 1 | 2.26.49.6 | - |
| `interactiveMessage` | `Message.interactiveMessage` **45** | `InteractiveMessage` | header **1**, body **2**, footer **3**, interactiveMessage__4 **4**, interactiveMessage__5 **5**, +5 | Интерактив и шаблоны | `found` | 1 | 2.26.49.6 | - |
| `interactiveResponseMessage` | `Message.interactiveResponseMessage` **48** | `InteractiveResponseMessage` | body **1**, interactiveResponseMessage__2 **2**, contextInfo **15** | Интерактив и шаблоны | `found` | 1 | 2.26.49.6 | - |
| `conditionalRevealMessage` | `Message.conditionalRevealMessage` **120** | `ConditionalRevealMessage` | encPayload **1**, encIv **2**, conditionalRevealMessageType **3**, revealKeyId **4** | Интерактив и шаблоны | `found` | 1 | 2.26.49.6 | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `statusMentionMessage` | `Message.statusMentionMessage` **87** | `FutureProofMessage` | message_ **1** | Статусы | `found` | 1 | WAProto | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `groupStatusMentionMessage` | `Message.groupStatusMentionMessage` **92** | `FutureProofMessage` | message_ **1** | Статусы | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusAddYours` | `Message.statusAddYours` (**95** WAProto) | нет в proto 2.27.2.2 | - | Статусы | `found` (старый WAProto) / отсутствует в 2.27.2.2 | 1 | 2.26.36.1 | - |
| `groupStatusMessage` | `Message.groupStatusMessage` **96** | `FutureProofMessage` | message_ **1** | Статусы | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusNotificationMessage` | `Message.statusNotificationMessage` **98** | `StatusNotificationMessage` | responseMessageKey **1**, originalMessageKey **2**, type **3** | Статусы | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `groupStatusMessageV2` | `Message.groupStatusMessageV2` **103** | `FutureProofMessage` | message_ **1** | Статусы | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusQuestionAnswerMessage` | `Message.statusQuestionAnswerMessage` **105** | `D5F` | key **1**, text **2** | Статусы | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusQuotedMessage` | `Message.statusQuotedMessage` **109** | `StatusQuotedMessage` | field1 **1**, text **2**, thumbnail **3**, originalStatusId **4** | Статусы | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusStickerInteractionMessage` | `Message.statusStickerInteractionMessage` **110** | `StatusStickerInteractionMessage` | key **1**, stickerKey **2**, type **3** | Статусы | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusLinkPreviewMetadata` | `Message.statusLinkPreviewMetadata` **130** | `C0053D2u` | field1 **1** | Статусы | `found` | 1 | 2.26.49.6 | - |
| `newsletterAdminInviteMessage` | `Message.newsletterAdminInviteMessage` **78** | `NewsletterAdminInviteMessage` | newsletterJid **1**, newsletterName **2**, jpegThumbnail **3**, caption **4**, inviteExpiration **5**, +1 | Рассылки и каналы | `found` | 1 | WAProto | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterFollowerInviteMessage` | `Message.newsletterFollowerInviteMessage` **108** | `NewsletterFollowerInviteMessage` | newsletterJid **1**, newsletterName **2**, jpegThumbnail **3**, caption **4**, contextInfo **5** | Рассылки и каналы | `found` | 1 | 2.26.49.6 | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterFollowerInviteMessageV2` | `Message.newsletterFollowerInviteMessageV2` **113** | `NewsletterFollowerInviteMessage` | newsletterJid **1**, newsletterName **2**, jpegThumbnail **3**, caption **4**, contextInfo **5** | Рассылки и каналы | `found` | 1 | 2.26.49.6 | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterAdminProfileMessage` | `Message.newsletterAdminProfileMessage` **116** | `FutureProofMessage` | message_ **1** | Рассылки и каналы | `found` | 1 | 2.26.49.6 | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterAdminProfileStatusMessage` | `Message.newsletterAdminProfileStatusMessage` **126** | `FutureProofMessage` | message_ **1** | Рассылки и каналы | `found` | 1 | 2.26.49.6 | - |
| `newsletterScheduledMessage` | `Message.newsletterScheduledMessage` **132** | `FutureProofMessage` | message_ **1** | Рассылки и каналы | `found` | 1 | WAProto | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `botInvokeMessage` | `Message.botInvokeMessage` **67** | `FutureProofMessage` | message_ **1** | Боты и ИИ | `found` | 1 | WAProto | [META_AI](./WA_META_AI.md), [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `richResponseMessage` | `Message.richResponseMessage` **97** | `C7wZ` | field1 **1**, submessages[] **2**, unifiedResponse **3**, contextInfo **4**, originalRecipientMetadata **5** | Боты и ИИ | `found` + `tested` (15 из 63 usages, рендер, 2.26.34.4) | 63 | 2.27.2.2 | [META_AI](./WA_META_AI.md) |
| `botTaskMessage` | `Message.botTaskMessage` **100** | `FutureProofMessage` | message_ **1** | Боты и ИИ | `found` | 1 | 2.26.49.6 | [META_AI](./WA_META_AI.md) |
| `botForwardedMessage` | `Message.botForwardedMessage` **104** | `FutureProofMessage` | message_ **1** | Боты и ИИ | `found` | 1 | 2.26.49.6 | [META_AI](./WA_META_AI.md) |
| `botPlatformRegistrationSuccessMessage` | `Message.botPlatformRegistrationSuccessMessage` **131** | `FutureProofMessage` | message_ **1** | Боты и ИИ | `found` | 1 | WAProto | - |
| `chat` | `Message.chat` **11** | `Chat` | displayName **1**, id **2** | Группы и история | `found` | 1 | WAProto | - |
| `groupInviteMessage` | `Message.groupInviteMessage` **28** | `GroupInviteMessage` | groupJid **1**, inviteCode **2**, inviteExpiration **3**, groupName **4**, jpegThumbnail **5**, +3 | Группы и история | `found` | 1 | WAProto | [GROUPS_AND_COMMUNITIES](./WA_GROUPS_AND_COMMUNITIES.md) |
| `groupMentionedMessage` | `Message.groupMentionedMessage` **62** | `FutureProofMessage` | message_ **1** | Группы и история | `found` | 1 | WAProto | - |
| `messageHistoryBundle` | `Message.messageHistoryBundle` **70** | `MessageHistoryBundle` | mimetype **1**, fileSha256 **2**, mediaKey **3**, fileEncSha256 **4**, directPath **5**, +3 | Группы и история | `found` | 1 | WAProto | [GROUP_HISTORY](./WA_GROUP_HISTORY.md) |
| `associatedChildMessage` | `Message.associatedChildMessage` **91** | `FutureProofMessage` | message_ **1** | Группы и история | `found` | 1 | 2.26.49.6 | - |
| `limitSharingMessage` | `Message.limitSharingMessage` **99** | `FutureProofMessage` | message_ **1** | Группы и история | `found` | 1 | 2.26.49.6 | - |
| `messageHistoryNotice` | `Message.messageHistoryNotice` **102** | `MessageHistoryNotice` | contextInfo **1**, messageHistoryMetadata **2**, botHistoryShareSyncMetadata **3** | Группы и история | `found` | 1 | 2.26.49.6 | [GROUP_HISTORY](./WA_GROUP_HISTORY.md) |
| `acp2SettingMessage` | `Message.acp2SettingMessage` **133** | `FutureProofMessage` | message_ **1** | Группы и история | `found` | 1 | 2.26.49.6 | - |
| `deviceSentMessage` | `Message.deviceSentMessage` **31** | `DeviceSentMessage` | destinationJid **1**, message_ **2**, phash **3** | Обёртки и видимость | `found` | 1 | WAProto | - |
| `viewOnceMessage` | `Message.viewOnceMessage` **37** | `FutureProofMessage` | message_ **1** | Обёртки и видимость | `found` | 1 | WAProto | [VIEW_ONCE](./WA_VIEW_ONCE.md), [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md) |
| `ephemeralMessage` | `Message.ephemeralMessage` **40** | `FutureProofMessage` | message_ **1** | Обёртки и видимость | `found` | 1 | 2.26.49.6 | [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `viewOnceMessageV2` | `Message.viewOnceMessageV2` **55** | `FutureProofMessage` | message_ **1** | Обёртки и видимость | `found` | 1 | 2.26.49.6 | [VIEW_ONCE](./WA_VIEW_ONCE.md), [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md) |
| `viewOnceMessageV2Extension` | `Message.viewOnceMessageV2Extension` **59** | `FutureProofMessage` | message_ **1** | Обёртки и видимость | `found` | 1 | WAProto | [VIEW_ONCE](./WA_VIEW_ONCE.md), [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md) |
| `placeholderMessage` | `Message.placeholderMessage` **80** | `C0048D2p` | field1 **1** | Обёртки и видимость | `found` | 2 | 2.26.49.6 | - |
| `senderKeyDistributionMessage` | `Message.senderKeyDistributionMessage` **2** | `SenderKeyDistributionMessage` | groupId **1**, axolotlSenderKeyDistributionMessage **2** | Распространение ключей и протокол | `found` | 1 | WAProto | - |
| `protocolMessage` | `Message.protocolMessage` **12** | `C0259DAy` | key **1**, type **2**, ephemeralExpiration **4**, ephemeralSettingTimestamp **5**, historySyncNotification **6**, +36 | Распространение ключей и протокол | `found` | 8 | 2.26.49.6 | [META_AI](./WA_META_AI.md), [INTEROP](./WA_INTEROP.md) |
| `fastRatchetKeySenderKeyDistributionMessage` | `Message.fastRatchetKeySenderKeyDistributionMessage` **15** | `SenderKeyDistributionMessage` | groupId **1**, axolotlSenderKeyDistributionMessage **2** | Распространение ключей и протокол | `found` | 1 | WAProto | - |
| `messageContextInfo` | `Message.messageContextInfo` **35** | `C0258DAx` | deviceListMetadata **1**, deviceListMetadataVersion **2**, messageSecret **3**, paddingBytes **4**, messageAddOnDurationInSecs **5**, +17 | Распространение ключей и протокол | `found` | 1 | 2.27.2.2 | [META_AI](./WA_META_AI.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `secretEncryptedMessage` | `Message.secretEncryptedMessage` **82** | `D84` | targetMessageKey **1**, encPayload **2**, encIv **3**, secretEncType **4** | Распространение ключей и протокол | `found` | 1 | 2.26.49.6 | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md), [POLLS](./WA_POLLS.md) |
| `groupRootKeyShare` | `Message.groupRootKeyShare` **123** | `C0028D1v` | keys[] **1** | Распространение ключей и протокол | `found` | 1 | 2.26.49.6 | - |
| `rootSecretDistributeMessage` | `Message.rootSecretDistributeMessage` **127** | `RootSecretDistributeMessage` | chatJid **1** | Распространение ключей и протокол | `found` | 1 | 2.26.49.6 | - |

Размеры групп:

| Группа | Сообщений |
|--------|-----------|
| Текст и медиа | 11 |
| Геолокация и контакты | 6 |
| Стикеры | 4 |
| Реакции, комментарии, правки, закрепления | 7 |
| Опросы и вопросы | 14 |
| События | 4 |
| Звонки | 5 |
| Платежи и коммерция | 11 |
| Интерактив и шаблоны | 10 |
| Статусы | 10 |
| Рассылки и каналы | 6 |
| Боты и ИИ | 5 |
| Группы и история | 8 |
| Обёртки и видимость | 6 |
| Распространение ключей и протокол | 7 |

---

## 4. Общие типы и обёртки

Несколько полей `Message` переиспользуют один proto-тип, поэтому их ключевые поля идентичны, а единственный различитель — номер поля (`found`, 2.27.2.2):

| Proto-тип | Использующих полей | Имена из каталога |
|-----------|--------------------|-------------------|
| `FutureProofMessage` | 28 | `viewOnceMessage`, `ephemeralMessage`, `documentWithCaptionMessage`, `viewOnceMessageV2`, `editedMessage`, `viewOnceMessageV2Extension`, `groupMentionedMessage`, `botInvokeMessage`, `lottieStickerMessage`, `eventCoverImage`, `statusMentionMessage`, `pollCreationOptionImageMessage`, `associatedChildMessage`, `groupStatusMentionMessage`, `pollCreationMessageV4`, `groupStatusMessage`, `limitSharingMessage`, `botTaskMessage`, `questionMessage`, `groupStatusMessageV2`, `botForwardedMessage`, `questionReplyMessage`, `newsletterAdminProfileMessage`, `spoilerMessage`, `newsletterAdminProfileStatusMessage`, `botPlatformRegistrationSuccessMessage`, `newsletterScheduledMessage`, `acp2SettingMessage` |
| `DA3` | 5 | `pollCreationMessage`, `pollCreationMessageV2`, `pollCreationMessageV3`, `pollCreationMessageV5`, `pollCreationMessageV6` |
| `PollResultSnapshotMessage` | 2 | `pollResultSnapshotMessage`, `pollResultSnapshotMessageV3` |
| `C0239DAb` | 2 | `videoMessage`, `ptvMessage` |
| `NewsletterFollowerInviteMessage` | 2 | `newsletterFollowerInviteMessage`, `newsletterFollowerInviteMessageV2` |
| `SenderKeyDistributionMessage` | 2 | `senderKeyDistributionMessage`, `fastRatchetKeySenderKeyDistributionMessage` |

`FutureProofMessage` (`message_` **1** по извлечению; вложенный `Message` согласно info.md отдельных сообщений в research archive) — обёртка, используемая 31 из 119 полей 2.27.2.2: для них каталог документирует *позицию* (номер поля), а семантика payload находится во внутреннем `Message`. Контейнер `Message` также встречается в 2 сокращённых копиях в 2.27.2.2 (`D79` (3 поля), `C0224D9m` (9 полей); `found`, те же номера, что в полном контейнере, для общих полей); для чего они используются, здесь не прослеживалось (`unknown`).

---

## 5. Поля 2.27.2.2, отсутствующие в каталоге

`Message` объявляет 8 полей, не имеющих записи `Messages/<name>/` в research archive (`found`, только поле и тип; назначение каждого — `unknown`, если имя не говорит само за себя, и тогда это `inferred`):

| Поле | Номер | Proto-тип (2.27.2.2) | В Business 2.27.2.2 |
|------|-------|----------------------|---------------------|
| `audioStickerMessage` | **134** | `FutureProofMessage` | да |
| `instantImageMessage` | **135** | `DAZ` | да |
| `botGroupParticipantMessage` | **137** | `FutureProofMessage` | да |
| `requestLocationUpdateMessage` | **138** | `D72` | да |
| `vpcRequestMessage` | **139** | `PW9` | да |
| `instantVideoMessage` | **140** | `C0239DAb` | да |
| `paymentDetailsMessage` | **141** | `C0213D9b` | да |
| `audioStickerPackMessage` | **142** | `FutureProofMessage` | да |

Паритет Business (`C0175CTq` vs `C0260DAz`): 0 полей только в Business (нет); 0 только в consumer (нет); одноимённые поля с другим номером: 0 (`found`).

---

## 6. Внесены в каталог, но отсутствуют в 2.27.2.2

Эти записи research archive происходят из старого текста WAProto (`WAProto.proto` соседнего репозитория baron-baileys-v2, как указано в каждом info.md). Их номер поля **не объявлен** в `Message` 2.27.2.2 (`found`, отсутствуют и в consumer, и в Business), и ни одно из трёх не объявлено также в proto 2.26.49.6 (research archive `Tools/proto-extractor/research/2.26.49.6/`, grep, `found`). Поставлялись ли они в более старых сборках или старый текст WAProto содержал поля только для сервера — `unknown`.

| Имя | Номер WAProto | Тип в research archive | Примечание |
|-----|---------------|-------------|------------|
| `invoiceMessage` | 41 | InvoiceMessage | носитель note/token/attachmentType |
| `statusAddYours` | 95 | FutureProofMessage | имя совпадает с `STATUS_ADD_YOURS` из `StatusNotificationType` (связь `inferred`) |
| `stickerSyncRmrMessage` | 47 | StickerSyncRMRMessage | расшифровка `RMR` в research archive не установлена |

---

## 7. Заметки / ограничения

- Только статический анализ. Ничто в этом каталоге не отправлялось на живой сервер WhatsApp и не принималось с него; трафик не перехватывался. Единственный уровень `tested` в research archive — рендер примеров `richResponseMessage` на устройстве на 2.26.34.4, а не приём сервером.
- Номера полей, типы и ключевые поля считаны из извлечённого proto 2.27.2.2 генератором 2026-12-31. Текст info.md отдельных сообщений (рендер, ограничения, путь отправки) для 2.27.2.2 **не** перепроверялся: только две записи (`richResponseMessage` и `extendedTextMessage`) содержат раздел сравнения с 2.27.2.2 в research archive; остальные помечены новейшей упомянутой версией (столбец Archive ver.).
- 0 расхождений номеров полей между schema.json/info.md research archive и proto 2.27.2.2 (номера research archive совпадают с proto 2.27.2.2 для каждого присутствующего поля).
- Ключевые поля показывают proto-тип 2.27.2.2, который мог вырасти или сократиться относительно schema.json research archive (например, `extendedTextMessage` потерял `endCardTiles` **36** в 2.26.49.6 согласно его info.md, `found`). Значения enum здесь не перечислены; читайте `Messages/<name>/schema.json`.
- Типы, имена полей которых не восстановлены, показаны как `fieldN`; типы без блока в извлечении показывают `type not extracted`, скаляры показывают `scalar`.
- Столбец Group — редакторское назначение, а не свойство протокола. Столбец Docs — текстовое совпадение (имя упомянуто не менее двух раз), а не утверждение, что отчёт полностью документирует сообщение.
- Кто вправе отправлять каждое сообщение, ретранслирует ли сервер его без изменений и отображают ли его текущие клиенты — `unknown` для каждой строки, если info.md отдельного сообщения не фиксирует тест.
- Обёртки `FutureProofMessage` скрывают тип внутреннего payload; каталог не определяет, какие поля `Message` могут встречаться внутри конкретной обёртки (`unknown`).
- Обфусцированные id классов (`C0260DAz`, `C0175CTq` и id типов выше) действительны только для 2.27.2.2; они ротируются от сборки к сборке.
- Пересоберите командой `python3 Tools/docs-export/gen_message_catalog.py` в репозитории research archive после изменений `Tools/proto-extractor/research/<version>/` или `Messages/`.

### 7.1 Неизвестные / непроверенные пункты

| Пункт | Статус |
|-------|--------|
| Назначение 8 некаталогизированных полей `Message` (раздел 5) | `unknown` |
| Происхождение 3 каталогизированных, но отсутствующих полей (раздел 6) | `unknown` |
| Использование сокращённых копий `Message` `D79` (3 поля), `C0224D9m` (9 полей) | `unknown` |
| Допустимые типы внутреннего payload для каждой обёртки `FutureProofMessage` | `unknown` |
| Правила приёма / ретрансляции сервером для каждого сообщения | `unknown` (нет живого теста) |
| Текст про рендер из info.md отдельных сообщений, перепроверенный на 2.27.2.2 | не перепроверялся, кроме 2 записей |
| Списки значений enum вложенных типов | не перечитывались для 2.27.2.2 |
| Поведение только для Business у сообщений, присутствующих в обеих сборках | не перепроверялось |
