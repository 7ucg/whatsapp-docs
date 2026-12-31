<!-- src-sha1: 7acc621504e5e1547a3f60c6e44c4075910aabad -->
# WhatsApp Wire Message Catalog — Full RE Report
**Versión:** 2.27.2.2 | **Fecha:** 2026-12-31
**Alcance:** Catálogo de los 114 mensajes de wire documentados en el repo research archive (`Message.<field>` del protobuf `Message` de nivel superior): números de campo y tipos proto releídos de la extracción proto de 2.27.2.2, campos clave, grupo, nivel de evidencia, casos de uso ejecutables, enlaces cruzados a los informes temáticos; campos presentes en 2.27.2.2 pero aún sin catalogar; generado a partir de `Messages/` + research-archive index del repo research archive

---

## 1. Resumen

Cada tipo de payload que un cliente de WhatsApp coloca en un mensaje es un campo del protobuf `Message` de nivel superior (`C0260DAz` en el build consumer 2.27.2.2, `C0175CTq` en Business; `found`, `Tools/proto-extractor/research/2.27.2.2/`). El contenedor `Message` declara **119 campos** en 2.27.2.2 (Business: 119). El research archive documenta **114** de ellos como entradas `Messages/<name>/` (info, attributes, schema, `usages/` ejecutables); esta página es el índice de ese catálogo. No repite las descripciones por mensaje: da los datos de enrutamiento (número de campo, tipo proto, campos clave), el nivel de evidencia, cuántos casos de uso ejecutables existen y qué informe temático cubre el mensaje en profundidad.

| Dato | Valor | Nivel |
|------|-------|------|
| Campos de `Message` declarados, 2.27.2.2 consumer | 119 (clase `C0260DAz`) | `found` |
| Campos de `Message` declarados, 2.27.2.2 Business | 119 (clase `C0175CTq`) | `found` |
| Catalogados en el research archive | 114 (111 presentes en 2.27.2.2, 3 ausentes) | `found` |
| Declarados en 2.27.2.2 pero sin catalogar | 8 (sección 5) | `found` |
| Casos de uso ejecutables (`usages/*/send.js`) | 185 en 114 mensajes; 4 mensajes tienen más de uno | `found` (los archivos existen) |
| Mensajes con al menos un uso `tested` | 1 (`richResponseMessage`; 15 usos, render en dispositivo en 2.26.34.4) | `tested` |
| Mensajes enlazados a un informe temático | 67 de 114 | - |
| Discrepancias de número de campo, research archive vs proto 2.27.2.2 | 0 | `found` |

El proto 2.27.2.2 es la extracción con **nombres ofuscados**: los nombres y números de campo son reales (recuperados de las info strings de protobuf-lite), los nombres de clase rotan en cada build. Los ids de clase mostrados aquí son solo de 2.27.2.2; eran distintos en 2.26.49.6 y volverán a cambiar.

Informes relacionados: [WA_MESSAGE_STANZA_EXTENSIONS](./WA_MESSAGE_STANZA_EXTENSIONS.md) cubre el stanza XML `<message>` que rodea estos payloads, [WA_MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) la capa `messageSecret` / `secretEncryptedMessage`, [WA_BINARY_NODE_ENCODING](./WA_BINARY_NODE_ENCODING.md) la codificación de transporte. Este catálogo es el único informe indexado por `Message.<field>`.

---

## 2. Cómo leer el catálogo

| Columna | Significado |
|--------|---------|
| Name | Nombre corto del research archive = el nombre del campo en `Message` (lowerCamelCase, tal como lo escribe el proto; `callLogMesssage` conserva su triple `s`) |
| Wire path | `Message.<field>` con el **número de campo** del proto 2.27.2.2. Las filas de mensajes ausentes en 2.27.2.2 llevan el número del WAProto antiguo del research archive |
| Proto type | Tipo del campo en 2.27.2.2: nombre legible seguido del id ofuscado entre acentos graves cuando `name_map.json` resuelve la clase ofuscada, `Name` sin más cuando el proto ya usa un nombre legible, un id ofuscado sin más cuando no está resuelto. `[]` = repeated |
| Key fields | Los cinco primeros campos de ese tipo como nombre y **número** (`[]` = repeated), luego `+N` para el resto. `FutureProofMessage` es un envoltorio de un solo campo (`message_` **1**, nombre extraído): el payload real va dentro, ver sección 4 |
| Group | Grupo temático asignado a mano (el research archive no tiene atributo de grupo); ordenado por grupo y luego por número de campo |
| Tier | Nivel de evidencia de la fila. El número de campo, el tipo y los campos clave son `found` (estático, extracción proto). `tested` aparece solo donde un uso registra un render en runtime. El comportamiento, el render, la aceptación por el servidor y quién puede enviar el mensaje son `inferred` o `unknown`, salvo que el info.md del mensaje diga otra cosa |
| Usages | Número de directorios `Messages/<name>/usages/<case>/` (cada uno, un ejemplo `snowi.sendjson` ejecutable). Solo el recuento: el código permanece en el research archive y no se reproduce aquí |
| Archive ver. | Versión más reciente que el info.md del mensaje menciona en un encabezado de sección o en `research_versions`; `WAProto` = solo el texto antiguo de WAProto. El contenido de info.md anterior a 2.27.2.2 **no** se releyó para esta página, solo los números y tipos |
| Docs | Informes de este repo que mencionan el nombre del campo al menos dos veces (los dos primeros); `-` si ninguno. Una mención no es una descripción completa |

No tomes una fila `found` como prueba de que un cliente pueda enviarla: la mayoría son mensajes de control emitidos por el servidor o por el cliente, y nada de esto se envió a un servidor real (ver sección 7).

---

## 3. Catálogo

| Name | Wire path | Proto type (2.27.2.2) | Key fields | Group | Tier | Usages | Archive ver. | Docs |
|------|-----------|-----------------------|------------|-------|------|--------|------------|------|
| `conversation` | `Message.conversation` **1** | `string` | scalar | Texto y multimedia | `found` | 1 | WAProto | - |
| `imageMessage` | `Message.imageMessage` **3** | `DAZ` | url **1**, mimetype **2**, caption **3**, fileSha256 **4**, fileLength **5**, +24 | Texto y multimedia | `found` | 1 | 2.26.49.6 | [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md), [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `extendedTextMessage` | `Message.extendedTextMessage` **6** | `C0238DAa` | text **1**, matchedText **2**, description **5**, title **6**, textArgb **7**, +26 | Texto y multimedia | `found` | 1 | 2.26.49.6 | [INTEROP](./WA_INTEROP.md) |
| `documentMessage` | `Message.documentMessage` **7** | `DAW` | url **1**, mimetype **2**, title **3**, fileSha256 **4**, fileLength **5**, +17 | Texto y multimedia | `found` | 1 | 2.26.49.6 | - |
| `audioMessage` | `Message.audioMessage` **8** | `DAO` | url **1**, mimetype **2**, fileSha256 **3**, fileLength **4**, seconds **5**, +12 | Texto y multimedia | `found` | 1 | 2.26.49.6 | [STICKERS](./WA_STICKERS.md) |
| `videoMessage` | `Message.videoMessage` **9** | `C0239DAb` | url **1**, mimetype **2**, fileSha256 **3**, fileLength **4**, seconds **5**, +26 | Texto y multimedia | `found` | 1 | 2.26.49.6 | - |
| `documentWithCaptionMessage` | `Message.documentWithCaptionMessage` **53** | `FutureProofMessage` | message_ **1** | Texto y multimedia | `found` | 1 | 2.26.49.6 | [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `ptvMessage` | `Message.ptvMessage` **66** | `C0239DAb` | url **1**, mimetype **2**, fileSha256 **3**, fileLength **4**, seconds **5**, +26 | Texto y multimedia | `found` | 1 | 2.26.49.6 | [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md), [INTEROP](./WA_INTEROP.md) |
| `albumMessage` | `Message.albumMessage` **83** | `C0177D7r` | caption **1**, expectedImageCount **2**, expectedVideoCount **3**, contextInfo **17** | Texto y multimedia | `found` | 1 | 2.26.49.6 | - |
| `spoilerMessage` | `Message.spoilerMessage` **118** | `FutureProofMessage` | message_ **1** | Texto y multimedia | `found` | 1 | 2.26.49.6 | - |
| `musicMessage` | `Message.musicMessage` **129** | `C00175hw` | embeddedMusic **1**, songUri **2**, artworkUri **3**, style **4**, contextInfo **5**, +1 | Texto y multimedia | `found` | 1 | 2.26.49.6 | - |
| `contactMessage` | `Message.contactMessage` **4** | `ContactMessage` | displayName **1**, vcard **16**, contextInfo **17**, isSelfContact **18** | Ubicación y contactos | `found` | 1 | WAProto | - |
| `locationMessage` | `Message.locationMessage` **5** | `LocationMessage` | degreesLatitude **1**, degreesLongitude **2**, name **3**, address **4**, url **5**, +7 | Ubicación y contactos | `found` | 1 | WAProto | - |
| `contactsArrayMessage` | `Message.contactsArrayMessage` **13** | `ContactsArrayMessage` | displayName **1**, contacts[] **2**, contextInfo **17** | Ubicación y contactos | `found` | 1 | WAProto | - |
| `liveLocationMessage` | `Message.liveLocationMessage` **18** | `LiveLocationMessage` | degreesLatitude **1**, degreesLongitude **2**, accuracyInMeters **3**, speedInMps **4**, degreesClockwiseFromMagneticNorth **5**, +5 | Ubicación y contactos | `found` | 1 | WAProto | - |
| `requestPhoneNumberMessage` | `Message.requestPhoneNumberMessage` **54** | `RequestPhoneNumberMessage_C0050D2r` | contextInfo **1** | Ubicación y contactos | `found` | 1 | 2.26.49.6 | - |
| `requestLocationMessage` | `Message.requestLocationMessage` **136** | `RequestPhoneNumberMessage` | contextInfo **1** | Ubicación y contactos | `found` | 1 | 2.26.49.6 | - |
| `stickerMessage` | `Message.stickerMessage` **26** | `StickerMessage` | url **1**, fileSha256 **2**, fileEncSha256 **3**, mediaKey **4**, mimetype **5**, +18 | Stickers | `found` | 1 | 2.26.49.6 | [STICKERS](./WA_STICKERS.md) |
| `stickerSyncRmrMessage` | `Message.stickerSyncRmrMessage` (**47** WAProto) | no está en el proto 2.27.2.2 | - | Stickers | `found` (WAProto antiguo) / ausente en 2.27.2.2 | 1 | 2.26.36.1 | [STICKERS](./WA_STICKERS.md) |
| `lottieStickerMessage` | `Message.lottieStickerMessage` **74** | `FutureProofMessage` | message_ **1** | Stickers | `found` | 1 | WAProto | [STICKERS](./WA_STICKERS.md) |
| `stickerPackMessage` | `Message.stickerPackMessage` **86** | `StickerPackMessage` | stickerPackId **1**, name **2**, publisher **3**, stickers[] **4**, fileLength **5**, +17 | Stickers | `found` | 1 | WAProto | [STICKERS](./WA_STICKERS.md) |
| `reactionMessage` | `Message.reactionMessage` **46** | `ReactionMessage` | key **1**, text **2**, groupingKey **3**, senderTimestampMs **4** | Reacciones, comentarios, ediciones, fijados | `found` | 1 | 2.26.49.6 | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `keepInChatMessage` | `Message.keepInChatMessage` **51** | `KeepInChatMessage` | key **1**, keepType **2**, timestampMs **3** | Reacciones, comentarios, ediciones, fijados | `found` | 1 | 2.26.49.6 | - |
| `encReactionMessage` | `Message.encReactionMessage` **56** | `C0145D6k` | targetMessageKey **1**, encPayload **2**, encIv **3** | Reacciones, comentarios, ediciones, fijados | `found` | 1 | WAProto | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `editedMessage` | `Message.editedMessage` **58** | `FutureProofMessage` | message_ **1** | Reacciones, comentarios, ediciones, fijados | `found` | 1 | WAProto | [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `pinInChatMessage` | `Message.pinInChatMessage` **63** | `PinInChatMessage` | key **1**, type **2**, senderTimestampMs **3** | Reacciones, comentarios, ediciones, fijados | `found` | 1 | WAProto | - |
| `encCommentMessage` | `Message.encCommentMessage` **71** | `C0143D6i` | targetMessageKey **1**, encPayload **2**, encIv **3** | Reacciones, comentarios, ediciones, fijados | `found` | 1 | WAProto | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `commentMessage` | `Message.commentMessage` **77** | `CommentMessage` | message_ **1**, targetMessageKey **2** | Reacciones, comentarios, ediciones, fijados | `found` | 1 | WAProto | [META_AI](./WA_META_AI.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `pollCreationMessage` | `Message.pollCreationMessage` **49** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Encuestas y preguntas | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollUpdateMessage` | `Message.pollUpdateMessage` **50** | `PollUpdateMessage` | pollCreationMessageKey **1**, vote **2**, metadata **3**, senderTimestampMs **4** | Encuestas y preguntas | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `pollCreationMessageV2` | `Message.pollCreationMessageV2` **60** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Encuestas y preguntas | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md), [GROUPS_AND_COMMUNITIES](./WA_GROUPS_AND_COMMUNITIES.md) |
| `pollCreationMessageV3` | `Message.pollCreationMessageV3` **64** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Encuestas y preguntas | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollResultSnapshotMessage` | `Message.pollResultSnapshotMessage` **88** | `PollResultSnapshotMessage` | name **1**, pollVotes[] **2**, contextInfo **3**, pollType **4** | Encuestas y preguntas | `found` | 1 | WAProto | [POLLS](./WA_POLLS.md) |
| `pollCreationOptionImageMessage` | `Message.pollCreationOptionImageMessage` **90** | `FutureProofMessage` | message_ **1** | Encuestas y preguntas | `found` | 2 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollCreationMessageV4` | `Message.pollCreationMessageV4` **93** | `FutureProofMessage` | message_ **1** | Encuestas y preguntas | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `questionMessage` | `Message.questionMessage` **101** | `FutureProofMessage` | message_ **1** | Encuestas y preguntas | `found` | 1 | 2.26.49.6 | - |
| `questionReplyMessage` | `Message.questionReplyMessage` **106** | `FutureProofMessage` | message_ **1** | Encuestas y preguntas | `found` | 1 | 2.26.49.6 | - |
| `questionResponseMessage` | `Message.questionResponseMessage` **107** | `D5B` | key **1**, text **2** | Encuestas y preguntas | `found` | 1 | 2.26.49.6 | - |
| `pollCreationMessageV5` | `Message.pollCreationMessageV5` **111** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Encuestas y preguntas | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollResultSnapshotMessageV3` | `Message.pollResultSnapshotMessageV3` **115** | `PollResultSnapshotMessage` | name **1**, pollVotes[] **2**, contextInfo **3**, pollType **4** | Encuestas y preguntas | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollCreationMessageV6` | `Message.pollCreationMessageV6` **119** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Encuestas y preguntas | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollAddOptionMessage` | `Message.pollAddOptionMessage` **121** | `PollAddOptionMessage` | pollCreationMessageKey **1**, addOption **2**, metadata **3** | Encuestas y preguntas | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `eventMessage` | `Message.eventMessage` **75** | `EventMessage` | contextInfo **1**, isCanceled **2**, name **3**, description **4**, location **5**, +7 | Eventos | `found` | 1 | WAProto | [EVENTS](./WA_EVENTS.md) |
| `encEventResponseMessage` | `Message.encEventResponseMessage` **76** | `EncEventResponseMessage` | eventCreationMessageKey **1**, encPayload **2**, encIv **3** | Eventos | `found` | 1 | WAProto | [EVENTS](./WA_EVENTS.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `eventCoverImage` | `Message.eventCoverImage` **85** | `FutureProofMessage` | message_ **1** | Eventos | `found` | 1 | WAProto | [EVENTS](./WA_EVENTS.md) |
| `eventInviteMessage` | `Message.eventInviteMessage` **122** | `DA7` | contextInfo **1**, eventId **2**, eventTitle **3**, jpegThumbnail **4**, startTime **5**, +8 | Eventos | `found` | 1 | 2.26.49.6 | [EVENTS](./WA_EVENTS.md) |
| `call` | `Message.call` **10** | `DA6` | callKey **1**, conversionSource **2**, conversionData **3**, conversionDelaySeconds **4**, ctwaSignals **5**, +8 | Llamadas | `found` | 1 | 2.26.49.6 | [CALL_SIGNALING](./WA_CALL_SIGNALING.md) |
| `scheduledCallCreationMessage` | `Message.scheduledCallCreationMessage` **61** | `ScheduledCallCreationMessage` | scheduledTimestampMs **1**, callType **2**, title **3** | Llamadas | `found` | 1 | WAProto | - |
| `scheduledCallEditMessage` | `Message.scheduledCallEditMessage` **65** | `ScheduledCallEditMessage` | key **1**, editType **2** | Llamadas | `found` | 1 | WAProto | - |
| `callLogMesssage` | `Message.callLogMesssage` **69** | `CallLogMessage` | isVideo **1**, callOutcome **2**, durationSecs **3**, callType **4**, participants[] **5** | Llamadas | `found` | 1 | WAProto | [CALL_SIGNALING](./WA_CALL_SIGNALING.md) |
| `bcallMessage` | `Message.bcallMessage` **72** | `BCallMessage` | sessionId **1**, mediaType **2**, masterKey **3**, caption **4** | Llamadas | `found` | 1 | WAProto | [CALL_SIGNALING](./WA_CALL_SIGNALING.md) |
| `sendPaymentMessage` | `Message.sendPaymentMessage` **16** | `C0192D8g` | noteMessage **2**, requestMessageKey **3**, background **4**, transactionData **5**, gift **6** | Pagos y comercio | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `requestPaymentMessage` | `Message.requestPaymentMessage` **22** | `RequestPaymentMessage` | currencyCodeIso4217 **1**, amount1000 **2**, requestFrom **3**, noteMessage **4**, expiryTimestamp **5**, +2 | Pagos y comercio | `found` | 1 | WAProto | [PAYMENTS](./WA_PAYMENTS.md) |
| `declinePaymentRequestMessage` | `Message.declinePaymentRequestMessage` **23** | `C0033D2a` | key **1** | Pagos y comercio | `found` | 1 | WAProto | [PAYMENTS](./WA_PAYMENTS.md) |
| `cancelPaymentRequestMessage` | `Message.cancelPaymentRequestMessage` **24** | `D2Z` | key **1** | Pagos y comercio | `found` | 1 | WAProto | [PAYMENTS](./WA_PAYMENTS.md) |
| `productMessage` | `Message.productMessage` **30** | `ProductMessage` | product **1**, businessOwnerJid **2**, catalog **4**, body **5**, footer **6**, +1 | Pagos y comercio | `found` | 1 | WAProto | - |
| `orderMessage` | `Message.orderMessage` **38** | `DAE` | orderId **1**, thumbnail **2**, itemCount **3**, status **4**, surface **5**, +9 | Pagos y comercio | `found` | 1 | 2.26.49.6 | - |
| `invoiceMessage` | `Message.invoiceMessage` (**41** WAProto) | no está en el proto 2.27.2.2 | - | Pagos y comercio | `found` (WAProto antiguo) / ausente en 2.27.2.2 | 1 | 2.26.36.1 | - |
| `paymentInviteMessage` | `Message.paymentInviteMessage` **44** | `PaymentInviteMessage` | field1 **1**, expiryTimestamp **2**, incentiveEligible **3**, referralId **4**, inviteType **5** | Pagos y comercio | `found` | 1 | 2.26.49.6 | - |
| `paymentReminderMessage` | `Message.paymentReminderMessage` **124** | `PaymentReminderMessage` | reminderId **1**, instanceId **2**, description **3**, frequency **4**, status **5**, +4 | Pagos y comercio | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `splitPaymentMessage` | `Message.splitPaymentMessage` **125** | `SplitPaymentMessage` | splitId **1**, totalAmount **2**, description **3**, requesterJid **4**, participants[] **5**, +2 | Pagos y comercio | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `splitPaymentUpdateMessage` | `Message.splitPaymentUpdateMessage` **128** | `SplitPaymentUpdateMessage` | splitId **1**, participantJid **2** | Pagos y comercio | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `highlyStructuredMessage` | `Message.highlyStructuredMessage` **14** | `HighlyStructuredMessage` | namespace **1**, elementName **2**, params[] **3**, fallbackLg **4**, fallbackLc **5**, +4 | Interactivos y plantillas | `found` | 1 | WAProto | - |
| `templateMessage` | `Message.templateMessage` **25** | `TemplateMessage` | format__1 **1**, format__2 **2**, format__5 **5**, contextInfo **3**, hydratedTemplate **4**, +1 | Interactivos y plantillas | `found` | 1 | 2.26.49.6 | - |
| `templateButtonReplyMessage` | `Message.templateButtonReplyMessage` **29** | `TemplateButtonReplyMessage` | selectedId **1**, selectedDisplayText **2**, contextInfo **3**, selectedIndex **4**, selectedCarouselCardIndex **5** | Interactivos y plantillas | `found` | 1 | WAProto | - |
| `listMessage` | `Message.listMessage` **36** | `ListMessage` | title **1**, description **2**, buttonText **3**, listType **4**, sections[] **5**, +3 | Interactivos y plantillas | `found` | 1 | WAProto | - |
| `listResponseMessage` | `Message.listResponseMessage` **39** | `ListResponseMessage` | title **1**, listType **2**, singleSelectReply **3**, contextInfo **4**, description **5** | Interactivos y plantillas | `found` | 1 | WAProto | - |
| `buttonsMessage` | `Message.buttonsMessage` **42** | `ButtonsMessage` | header__1 **1**, header__2 **2**, header__3 **3**, header__4 **4**, header__5 **5**, +5 | Interactivos y plantillas | `found` | 1 | 2.26.49.6 | - |
| `buttonsResponseMessage` | `Message.buttonsResponseMessage` **43** | `ButtonsResponseMessage` | selectedButtonId **1**, response__2 **2**, contextInfo **3**, type **4** | Interactivos y plantillas | `found` | 1 | 2.26.49.6 | - |
| `interactiveMessage` | `Message.interactiveMessage` **45** | `InteractiveMessage` | header **1**, body **2**, footer **3**, interactiveMessage__4 **4**, interactiveMessage__5 **5**, +5 | Interactivos y plantillas | `found` | 1 | 2.26.49.6 | - |
| `interactiveResponseMessage` | `Message.interactiveResponseMessage` **48** | `InteractiveResponseMessage` | body **1**, interactiveResponseMessage__2 **2**, contextInfo **15** | Interactivos y plantillas | `found` | 1 | 2.26.49.6 | - |
| `conditionalRevealMessage` | `Message.conditionalRevealMessage` **120** | `ConditionalRevealMessage` | encPayload **1**, encIv **2**, conditionalRevealMessageType **3**, revealKeyId **4** | Interactivos y plantillas | `found` | 1 | 2.26.49.6 | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `statusMentionMessage` | `Message.statusMentionMessage` **87** | `FutureProofMessage` | message_ **1** | Estados | `found` | 1 | WAProto | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `groupStatusMentionMessage` | `Message.groupStatusMentionMessage` **92** | `FutureProofMessage` | message_ **1** | Estados | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusAddYours` | `Message.statusAddYours` (**95** WAProto) | no está en el proto 2.27.2.2 | - | Estados | `found` (WAProto antiguo) / ausente en 2.27.2.2 | 1 | 2.26.36.1 | - |
| `groupStatusMessage` | `Message.groupStatusMessage` **96** | `FutureProofMessage` | message_ **1** | Estados | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusNotificationMessage` | `Message.statusNotificationMessage` **98** | `StatusNotificationMessage` | responseMessageKey **1**, originalMessageKey **2**, type **3** | Estados | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `groupStatusMessageV2` | `Message.groupStatusMessageV2` **103** | `FutureProofMessage` | message_ **1** | Estados | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusQuestionAnswerMessage` | `Message.statusQuestionAnswerMessage` **105** | `D5F` | key **1**, text **2** | Estados | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusQuotedMessage` | `Message.statusQuotedMessage` **109** | `StatusQuotedMessage` | field1 **1**, text **2**, thumbnail **3**, originalStatusId **4** | Estados | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusStickerInteractionMessage` | `Message.statusStickerInteractionMessage` **110** | `StatusStickerInteractionMessage` | key **1**, stickerKey **2**, type **3** | Estados | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusLinkPreviewMetadata` | `Message.statusLinkPreviewMetadata` **130** | `C0053D2u` | field1 **1** | Estados | `found` | 1 | 2.26.49.6 | - |
| `newsletterAdminInviteMessage` | `Message.newsletterAdminInviteMessage` **78** | `NewsletterAdminInviteMessage` | newsletterJid **1**, newsletterName **2**, jpegThumbnail **3**, caption **4**, inviteExpiration **5**, +1 | Boletines y canales | `found` | 1 | WAProto | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterFollowerInviteMessage` | `Message.newsletterFollowerInviteMessage` **108** | `NewsletterFollowerInviteMessage` | newsletterJid **1**, newsletterName **2**, jpegThumbnail **3**, caption **4**, contextInfo **5** | Boletines y canales | `found` | 1 | 2.26.49.6 | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterFollowerInviteMessageV2` | `Message.newsletterFollowerInviteMessageV2` **113** | `NewsletterFollowerInviteMessage` | newsletterJid **1**, newsletterName **2**, jpegThumbnail **3**, caption **4**, contextInfo **5** | Boletines y canales | `found` | 1 | 2.26.49.6 | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterAdminProfileMessage` | `Message.newsletterAdminProfileMessage` **116** | `FutureProofMessage` | message_ **1** | Boletines y canales | `found` | 1 | 2.26.49.6 | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterAdminProfileStatusMessage` | `Message.newsletterAdminProfileStatusMessage` **126** | `FutureProofMessage` | message_ **1** | Boletines y canales | `found` | 1 | 2.26.49.6 | - |
| `newsletterScheduledMessage` | `Message.newsletterScheduledMessage` **132** | `FutureProofMessage` | message_ **1** | Boletines y canales | `found` | 1 | WAProto | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `botInvokeMessage` | `Message.botInvokeMessage` **67** | `FutureProofMessage` | message_ **1** | Bots e IA | `found` | 1 | WAProto | [META_AI](./WA_META_AI.md), [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `richResponseMessage` | `Message.richResponseMessage` **97** | `C7wZ` | field1 **1**, submessages[] **2**, unifiedResponse **3**, contextInfo **4**, originalRecipientMetadata **5** | Bots e IA | `found` + `tested` (15 de 63 usos, render, 2.26.34.4) | 63 | 2.27.2.2 | [META_AI](./WA_META_AI.md) |
| `botTaskMessage` | `Message.botTaskMessage` **100** | `FutureProofMessage` | message_ **1** | Bots e IA | `found` | 1 | 2.26.49.6 | [META_AI](./WA_META_AI.md) |
| `botForwardedMessage` | `Message.botForwardedMessage` **104** | `FutureProofMessage` | message_ **1** | Bots e IA | `found` | 1 | 2.26.49.6 | [META_AI](./WA_META_AI.md) |
| `botPlatformRegistrationSuccessMessage` | `Message.botPlatformRegistrationSuccessMessage` **131** | `FutureProofMessage` | message_ **1** | Bots e IA | `found` | 1 | WAProto | - |
| `chat` | `Message.chat` **11** | `Chat` | displayName **1**, id **2** | Grupos e historial | `found` | 1 | WAProto | - |
| `groupInviteMessage` | `Message.groupInviteMessage` **28** | `GroupInviteMessage` | groupJid **1**, inviteCode **2**, inviteExpiration **3**, groupName **4**, jpegThumbnail **5**, +3 | Grupos e historial | `found` | 1 | WAProto | [GROUPS_AND_COMMUNITIES](./WA_GROUPS_AND_COMMUNITIES.md) |
| `groupMentionedMessage` | `Message.groupMentionedMessage` **62** | `FutureProofMessage` | message_ **1** | Grupos e historial | `found` | 1 | WAProto | - |
| `messageHistoryBundle` | `Message.messageHistoryBundle` **70** | `MessageHistoryBundle` | mimetype **1**, fileSha256 **2**, mediaKey **3**, fileEncSha256 **4**, directPath **5**, +3 | Grupos e historial | `found` | 1 | WAProto | [GROUP_HISTORY](./WA_GROUP_HISTORY.md) |
| `associatedChildMessage` | `Message.associatedChildMessage` **91** | `FutureProofMessage` | message_ **1** | Grupos e historial | `found` | 1 | 2.26.49.6 | - |
| `limitSharingMessage` | `Message.limitSharingMessage` **99** | `FutureProofMessage` | message_ **1** | Grupos e historial | `found` | 1 | 2.26.49.6 | - |
| `messageHistoryNotice` | `Message.messageHistoryNotice` **102** | `MessageHistoryNotice` | contextInfo **1**, messageHistoryMetadata **2**, botHistoryShareSyncMetadata **3** | Grupos e historial | `found` | 1 | 2.26.49.6 | [GROUP_HISTORY](./WA_GROUP_HISTORY.md) |
| `acp2SettingMessage` | `Message.acp2SettingMessage` **133** | `FutureProofMessage` | message_ **1** | Grupos e historial | `found` | 1 | 2.26.49.6 | - |
| `deviceSentMessage` | `Message.deviceSentMessage` **31** | `DeviceSentMessage` | destinationJid **1**, message_ **2**, phash **3** | Envoltorios y visibilidad | `found` | 1 | WAProto | - |
| `viewOnceMessage` | `Message.viewOnceMessage` **37** | `FutureProofMessage` | message_ **1** | Envoltorios y visibilidad | `found` | 1 | WAProto | [VIEW_ONCE](./WA_VIEW_ONCE.md), [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md) |
| `ephemeralMessage` | `Message.ephemeralMessage` **40** | `FutureProofMessage` | message_ **1** | Envoltorios y visibilidad | `found` | 1 | 2.26.49.6 | [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `viewOnceMessageV2` | `Message.viewOnceMessageV2` **55** | `FutureProofMessage` | message_ **1** | Envoltorios y visibilidad | `found` | 1 | 2.26.49.6 | [VIEW_ONCE](./WA_VIEW_ONCE.md), [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md) |
| `viewOnceMessageV2Extension` | `Message.viewOnceMessageV2Extension` **59** | `FutureProofMessage` | message_ **1** | Envoltorios y visibilidad | `found` | 1 | WAProto | [VIEW_ONCE](./WA_VIEW_ONCE.md), [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md) |
| `placeholderMessage` | `Message.placeholderMessage` **80** | `C0048D2p` | field1 **1** | Envoltorios y visibilidad | `found` | 2 | 2.26.49.6 | - |
| `senderKeyDistributionMessage` | `Message.senderKeyDistributionMessage` **2** | `SenderKeyDistributionMessage` | groupId **1**, axolotlSenderKeyDistributionMessage **2** | Distribución de claves y protocolo | `found` | 1 | WAProto | - |
| `protocolMessage` | `Message.protocolMessage` **12** | `C0259DAy` | key **1**, type **2**, ephemeralExpiration **4**, ephemeralSettingTimestamp **5**, historySyncNotification **6**, +36 | Distribución de claves y protocolo | `found` | 8 | 2.26.49.6 | [META_AI](./WA_META_AI.md), [INTEROP](./WA_INTEROP.md) |
| `fastRatchetKeySenderKeyDistributionMessage` | `Message.fastRatchetKeySenderKeyDistributionMessage` **15** | `SenderKeyDistributionMessage` | groupId **1**, axolotlSenderKeyDistributionMessage **2** | Distribución de claves y protocolo | `found` | 1 | WAProto | - |
| `messageContextInfo` | `Message.messageContextInfo` **35** | `C0258DAx` | deviceListMetadata **1**, deviceListMetadataVersion **2**, messageSecret **3**, paddingBytes **4**, messageAddOnDurationInSecs **5**, +17 | Distribución de claves y protocolo | `found` | 1 | 2.27.2.2 | [META_AI](./WA_META_AI.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `secretEncryptedMessage` | `Message.secretEncryptedMessage` **82** | `D84` | targetMessageKey **1**, encPayload **2**, encIv **3**, secretEncType **4** | Distribución de claves y protocolo | `found` | 1 | 2.26.49.6 | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md), [POLLS](./WA_POLLS.md) |
| `groupRootKeyShare` | `Message.groupRootKeyShare` **123** | `C0028D1v` | keys[] **1** | Distribución de claves y protocolo | `found` | 1 | 2.26.49.6 | - |
| `rootSecretDistributeMessage` | `Message.rootSecretDistributeMessage` **127** | `RootSecretDistributeMessage` | chatJid **1** | Distribución de claves y protocolo | `found` | 1 | 2.26.49.6 | - |

Tamaños de los grupos:

| Grupo | Mensajes |
|-------|----------|
| Texto y multimedia | 11 |
| Ubicación y contactos | 6 |
| Stickers | 4 |
| Reacciones, comentarios, ediciones, fijados | 7 |
| Encuestas y preguntas | 14 |
| Eventos | 4 |
| Llamadas | 5 |
| Pagos y comercio | 11 |
| Interactivos y plantillas | 10 |
| Estados | 10 |
| Boletines y canales | 6 |
| Bots e IA | 5 |
| Grupos e historial | 8 |
| Envoltorios y visibilidad | 6 |
| Distribución de claves y protocolo | 7 |

---

## 4. Tipos compartidos y envoltorios

Varios campos de `Message` reutilizan un mismo tipo proto, así que sus campos clave son idénticos y el discriminador es solo el número de campo (`found`, 2.27.2.2):

| Tipo proto | Campos que lo usan | Nombres catalogados |
|------------|-----------------|------------------|
| `FutureProofMessage` | 28 | `viewOnceMessage`, `ephemeralMessage`, `documentWithCaptionMessage`, `viewOnceMessageV2`, `editedMessage`, `viewOnceMessageV2Extension`, `groupMentionedMessage`, `botInvokeMessage`, `lottieStickerMessage`, `eventCoverImage`, `statusMentionMessage`, `pollCreationOptionImageMessage`, `associatedChildMessage`, `groupStatusMentionMessage`, `pollCreationMessageV4`, `groupStatusMessage`, `limitSharingMessage`, `botTaskMessage`, `questionMessage`, `groupStatusMessageV2`, `botForwardedMessage`, `questionReplyMessage`, `newsletterAdminProfileMessage`, `spoilerMessage`, `newsletterAdminProfileStatusMessage`, `botPlatformRegistrationSuccessMessage`, `newsletterScheduledMessage`, `acp2SettingMessage` |
| `DA3` | 5 | `pollCreationMessage`, `pollCreationMessageV2`, `pollCreationMessageV3`, `pollCreationMessageV5`, `pollCreationMessageV6` |
| `PollResultSnapshotMessage` | 2 | `pollResultSnapshotMessage`, `pollResultSnapshotMessageV3` |
| `C0239DAb` | 2 | `videoMessage`, `ptvMessage` |
| `NewsletterFollowerInviteMessage` | 2 | `newsletterFollowerInviteMessage`, `newsletterFollowerInviteMessageV2` |
| `SenderKeyDistributionMessage` | 2 | `senderKeyDistributionMessage`, `fastRatchetKeySenderKeyDistributionMessage` |

`FutureProofMessage` (`message_` **1** tal como se extrae; un `Message` anidado según el info.md por mensaje del research archive) es el envoltorio usado por 31 de los 119 campos de 2.27.2.2: para ellos el catálogo documenta la *posición* (número de campo), y la semántica del payload vive en el `Message` interno. El contenedor `Message` aparece además en 2 copias reducidas en 2.27.2.2 (`D79` (3 campos), `C0224D9m` (9 campos); `found`, mismos números que el contenedor completo para los campos que comparten); para qué se usan no se rastreó aquí (`unknown`).

---

## 5. Campos de 2.27.2.2 que no están en el catálogo

`Message` declara 8 campos sin entrada `Messages/<name>/` en el research archive (`found`, solo campo y tipo; el propósito de cada uno es `unknown` salvo que el nombre se explique por sí solo, y entonces es `inferred`):

| Campo | Número | Proto type (2.27.2.2) | En Business 2.27.2.2 |
|-------|--------|-----------------------|----------------------|
| `audioStickerMessage` | **134** | `FutureProofMessage` | sí |
| `instantImageMessage` | **135** | `DAZ` | sí |
| `botGroupParticipantMessage` | **137** | `FutureProofMessage` | sí |
| `requestLocationUpdateMessage` | **138** | `D72` | sí |
| `vpcRequestMessage` | **139** | `PW9` | sí |
| `instantVideoMessage` | **140** | `C0239DAb` | sí |
| `paymentDetailsMessage` | **141** | `C0213D9b` | sí |
| `audioStickerPackMessage` | **142** | `FutureProofMessage` | sí |

Paridad con Business (`C0175CTq` vs `C0260DAz`): 0 campo(s) solo en Business (ninguno); 0 solo en consumer (ninguno); campos del mismo nombre con distinto número: 0 (`found`).

---

## 6. Catalogados pero ausentes de 2.27.2.2

Estas entradas del research archive provienen del texto antiguo de WAProto (`WAProto.proto` del repo hermano baron-baileys-v2, tal como lo cita cada info.md). Su número de campo **no está declarado** en el `Message` de 2.27.2.2 (`found`, ausente tanto en consumer como en Business) y ninguno de los tres está declarado tampoco en el proto de 2.26.49.6 (research archive `Tools/proto-extractor/research/2.26.49.6/`, grep, `found`). Si builds anteriores los incluyeron alguna vez o si el texto antiguo de WAProto contenía campos solo de servidor es `unknown`.

| Nombre | Número WAProto | Tipo en el research archive | Nota |
|------|----------------|------------|------|
| `invoiceMessage` | 41 | InvoiceMessage | portador de note/token/attachmentType |
| `statusAddYours` | 95 | FutureProofMessage | el nombre coincide con `STATUS_ADD_YOURS` de `StatusNotificationType` (vínculo `inferred`) |
| `stickerSyncRmrMessage` | 47 | StickerSyncRMRMessage | la expansión de `RMR` no está establecida en el research archive |

---

## 7. Notas / límites

- Solo análisis estático. Nada de este catálogo se envió a un servidor real de WhatsApp ni se recibió de él; no se interceptó tráfico. El único nivel `tested` del research archive es un render en dispositivo de ejemplos de `richResponseMessage` en 2.26.34.4, no una aceptación por el servidor.
- Los números de campo, tipos y campos clave se leyeron de la extracción proto de 2.27.2.2 mediante el generador el 2026-12-31. El texto info.md por mensaje (render, restricciones, ruta de envío) **no** se reverificó para 2.27.2.2: solo dos entradas (`richResponseMessage` y `extendedTextMessage`) llevan una sección de comparación 2.27.2.2 en el research archive; el resto está etiquetado con la versión más reciente que mencionan (columna Archive ver.).
- 0 discrepancias de número de campo entre el schema.json/info.md del research archive y el proto 2.27.2.2 (los números del research archive coinciden con el proto 2.27.2.2 en todos los campos presentes).
- Los campos clave muestran el tipo proto de 2.27.2.2, que puede haber crecido o disminuido respecto al schema.json del research archive (p. ej. `extendedTextMessage` perdió `endCardTiles` **36** en 2.26.49.6 según su info.md, `found`). No se listan los valores de enum; lee `Messages/<name>/schema.json`.
- Los tipos cuyos nombres de campo no se recuperaron aparecen como `fieldN`; los tipos sin bloque en la extracción muestran `type not extracted`, los escalares muestran `scalar`.
- La columna Group es una asignación editorial, no una propiedad del protocolo. La columna Docs es una coincidencia de texto (nombre mencionado al menos dos veces), no una afirmación de que el informe documente por completo el mensaje.
- Quién puede enviar cada mensaje, si el servidor lo retransmite sin cambios y si los clientes actuales lo renderizan es `unknown` para todas las filas, salvo que el info.md del mensaje registre una prueba.
- Los envoltorios `FutureProofMessage` ocultan el tipo de payload interno; el catálogo no resuelve qué campos de `Message` pueden aparecer dentro de un envoltorio dado (`unknown`).
- Los ids de clase ofuscados (`C0260DAz`, `C0175CTq` y los ids de tipo anteriores) son válidos solo para 2.27.2.2; rotan en cada build.
- Regenerar con `python3 Tools/docs-export/gen_message_catalog.py` en el repo research archive tras cambios en `Tools/proto-extractor/research/<version>/` o `Messages/`.

### 7.1 Elementos desconocidos / sin verificar

| Elemento | Estado |
|------|--------|
| Propósito de los 8 campos de `Message` sin catalogar (sección 5) | `unknown` |
| Origen de los 3 campos catalogados pero ausentes (sección 6) | `unknown` |
| Uso de las copias reducidas de `Message` `D79` (3 campos), `C0224D9m` (9 campos) | `unknown` |
| Tipos de payload interno permitidos por cada envoltorio `FutureProofMessage` | `unknown` |
| Reglas de aceptación / retransmisión del servidor para cada mensaje | `unknown` (sin prueba real) |
| Texto de render de info.md por mensaje reverificado en 2.27.2.2 | no reverificado salvo 2 entradas |
| Listas de valores de enum de los tipos anidados | no releídas para 2.27.2.2 |
| Comportamiento solo de Business de los mensajes presentes en ambos builds | no reverificado |

