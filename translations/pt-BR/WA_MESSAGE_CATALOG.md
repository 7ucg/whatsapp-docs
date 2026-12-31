<!-- src-sha1: 7acc621504e5e1547a3f60c6e44c4075910aabad -->
# WhatsApp Wire Message Catalog — Full RE Report
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
**Escopo:** Catálogo das 114 wire messages documentadas no repositório research archive (`Message.<field>` do protobuf de nível superior `Message`): números de campo e tipos proto relidos da extração do proto 2.27.2.2, key fields, grupo, evidence tier, usage cases executáveis, links cruzados para os relatórios de tópico; campos presentes na 2.27.2.2 mas ainda não catalogados; gerado a partir de `Messages/` + research-archive index do repositório research archive

---

## 1. Visão geral

Todo tipo de payload que um cliente WhatsApp coloca em uma mensagem é um campo do protobuf de nível superior `Message` (`C0260DAz` no build consumer 2.27.2.2, `C0175CTq` no Business; `found`, `Tools/proto-extractor/research/2.27.2.2/`). O contêiner `Message` declara **119 campos** na 2.27.2.2 (Business: 119). O research archive documenta **114** deles como entradas `Messages/<name>/` (info, attributes, schema, `usages/` executáveis); esta página é o índice desse catálogo. Ela não repete os write-ups por mensagem: fornece os fatos de roteamento (número do campo, tipo proto, key fields), o evidence tier, quantos usage cases executáveis existem e qual relatório de tópico cobre a mensagem em detalhe.

| Fato | Valor | Tier |
|------|-------|------|
| Campos `Message` declarados, 2.27.2.2 consumer | 119 (classe `C0260DAz`) | `found` |
| Campos `Message` declarados, 2.27.2.2 Business | 119 (classe `C0175CTq`) | `found` |
| Catalogadas no research archive | 114 (111 presentes na 2.27.2.2, 3 ausentes) | `found` |
| Declarados na 2.27.2.2 mas não catalogados | 8 (seção 5) | `found` |
| Usage cases executáveis (`usages/*/send.js`) | 185 em 114 mensagens; 4 mensagens têm mais de um | `found` (os arquivos existem) |
| Mensagens com pelo menos um usage testado | 1 (`richResponseMessage`; 15 usages, render em dispositivo na 2.26.34.4) | `tested` |
| Mensagens com link cruzado para um relatório de tópico | 67 de 114 | - |
| Divergências de número de campo, research archive vs proto 2.27.2.2 | 0 | `found` |

O proto 2.27.2.2 é a extração com **nomes ofuscados**: nomes e números de campo são reais (recuperados das info strings do protobuf-lite), os nomes de classe rotacionam a cada build. Os class ids mostrados aqui valem apenas para a 2.27.2.2; eram diferentes na 2.26.49.6 e mudarão novamente.

Relatórios relacionados: [WA_MESSAGE_STANZA_EXTENSIONS](./WA_MESSAGE_STANZA_EXTENSIONS.md) cobre a stanza XML `<message>` em torno desses payloads, [WA_MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) a camada `messageSecret` / `secretEncryptedMessage`, [WA_BINARY_NODE_ENCODING](./WA_BINARY_NODE_ENCODING.md) a codificação de transporte. Este catálogo é o único relatório indexado por `Message.<field>`.

---

## 2. Como ler o catálogo

| Coluna | Significado |
|--------|---------|
| Name | Nome curto no research archive = o nome do campo em `Message` (lowerCamelCase, como o proto o escreve; `callLogMesssage` mantém o triplo `s`) |
| Wire path | `Message.<field>` com o **número do campo** do proto 2.27.2.2. As linhas de mensagens ausentes da 2.27.2.2 trazem o número do WAProto antigo do research archive |
| Proto type | Tipo do campo na 2.27.2.2: nome legível seguido do id ofuscado entre crases quando `name_map.json` resolve a classe ofuscada, `Name` simples quando o proto já usa um nome legível, o id ofuscado puro quando não resolvido. `[]` = repeated |
| Key fields | Os cinco primeiros campos desse tipo como nome e **número** (`[]` = repeated), depois `+N` para o restante. `FutureProofMessage` é um wrapper de um campo (`message_` **1**, nome extraído): o payload real está dentro, ver seção 4 |
| Group | Grupo temático atribuído manualmente (o research archive não tem atributo de grupo); ordenado por grupo e depois por número de campo |
| Tier | Evidence tier da linha. Número do campo, tipo e key fields são `found` (estático, extração do proto). `tested` aparece apenas onde um usage registra um render em runtime. Comportamento, renderização, aceitação pelo servidor e quem pode enviar a mensagem são `inferred` ou `unknown`, salvo se o info.md da mensagem disser o contrário |
| Usages | Número de diretórios `Messages/<name>/usages/<case>/` (cada um um exemplo `snowi.sendjson` executável). Apenas a contagem: o código permanece no research archive e não é reproduzido aqui |
| Archive ver. | Versão mais recente que o info.md da mensagem cita em um título de seção ou em `research_versions`; `WAProto` = apenas o texto antigo do WAProto. O conteúdo do info.md anterior à 2.27.2.2 **não** foi relido para esta página, apenas os números e tipos |
| Docs | Relatórios deste repositório que citam o nome do campo ao menos duas vezes (os dois principais); `-` se nenhum. Uma citação não é um write-up completo |

Não trate uma linha `found` como prova de que um cliente pode enviá-la: a maioria destas são mensagens de controle emitidas pelo servidor ou pelo cliente, e nada aqui foi enviado a um servidor real (ver seção 7).

---

## 3. Catálogo

| Name | Wire path | Proto type (2.27.2.2) | Key fields | Group | Tier | Usages | Archive ver. | Docs |
|------|-----------|-----------------------|------------|-------|------|--------|------------|------|
| `conversation` | `Message.conversation` **1** | `string` | scalar | Texto e mídia | `found` | 1 | WAProto | - |
| `imageMessage` | `Message.imageMessage` **3** | `DAZ` | url **1**, mimetype **2**, caption **3**, fileSha256 **4**, fileLength **5**, +24 | Texto e mídia | `found` | 1 | 2.26.49.6 | [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md), [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `extendedTextMessage` | `Message.extendedTextMessage` **6** | `C0238DAa` | text **1**, matchedText **2**, description **5**, title **6**, textArgb **7**, +26 | Texto e mídia | `found` | 1 | 2.26.49.6 | [INTEROP](./WA_INTEROP.md) |
| `documentMessage` | `Message.documentMessage` **7** | `DAW` | url **1**, mimetype **2**, title **3**, fileSha256 **4**, fileLength **5**, +17 | Texto e mídia | `found` | 1 | 2.26.49.6 | - |
| `audioMessage` | `Message.audioMessage` **8** | `DAO` | url **1**, mimetype **2**, fileSha256 **3**, fileLength **4**, seconds **5**, +12 | Texto e mídia | `found` | 1 | 2.26.49.6 | [STICKERS](./WA_STICKERS.md) |
| `videoMessage` | `Message.videoMessage` **9** | `C0239DAb` | url **1**, mimetype **2**, fileSha256 **3**, fileLength **4**, seconds **5**, +26 | Texto e mídia | `found` | 1 | 2.26.49.6 | - |
| `documentWithCaptionMessage` | `Message.documentWithCaptionMessage` **53** | `FutureProofMessage` | message_ **1** | Texto e mídia | `found` | 1 | 2.26.49.6 | [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `ptvMessage` | `Message.ptvMessage` **66** | `C0239DAb` | url **1**, mimetype **2**, fileSha256 **3**, fileLength **4**, seconds **5**, +26 | Texto e mídia | `found` | 1 | 2.26.49.6 | [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md), [INTEROP](./WA_INTEROP.md) |
| `albumMessage` | `Message.albumMessage` **83** | `C0177D7r` | caption **1**, expectedImageCount **2**, expectedVideoCount **3**, contextInfo **17** | Texto e mídia | `found` | 1 | 2.26.49.6 | - |
| `spoilerMessage` | `Message.spoilerMessage` **118** | `FutureProofMessage` | message_ **1** | Texto e mídia | `found` | 1 | 2.26.49.6 | - |
| `musicMessage` | `Message.musicMessage` **129** | `C00175hw` | embeddedMusic **1**, songUri **2**, artworkUri **3**, style **4**, contextInfo **5**, +1 | Texto e mídia | `found` | 1 | 2.26.49.6 | - |
| `contactMessage` | `Message.contactMessage` **4** | `ContactMessage` | displayName **1**, vcard **16**, contextInfo **17**, isSelfContact **18** | Localização e contatos | `found` | 1 | WAProto | - |
| `locationMessage` | `Message.locationMessage` **5** | `LocationMessage` | degreesLatitude **1**, degreesLongitude **2**, name **3**, address **4**, url **5**, +7 | Localização e contatos | `found` | 1 | WAProto | - |
| `contactsArrayMessage` | `Message.contactsArrayMessage` **13** | `ContactsArrayMessage` | displayName **1**, contacts[] **2**, contextInfo **17** | Localização e contatos | `found` | 1 | WAProto | - |
| `liveLocationMessage` | `Message.liveLocationMessage` **18** | `LiveLocationMessage` | degreesLatitude **1**, degreesLongitude **2**, accuracyInMeters **3**, speedInMps **4**, degreesClockwiseFromMagneticNorth **5**, +5 | Localização e contatos | `found` | 1 | WAProto | - |
| `requestPhoneNumberMessage` | `Message.requestPhoneNumberMessage` **54** | `RequestPhoneNumberMessage_C0050D2r` | contextInfo **1** | Localização e contatos | `found` | 1 | 2.26.49.6 | - |
| `requestLocationMessage` | `Message.requestLocationMessage` **136** | `RequestPhoneNumberMessage` | contextInfo **1** | Localização e contatos | `found` | 1 | 2.26.49.6 | - |
| `stickerMessage` | `Message.stickerMessage` **26** | `StickerMessage` | url **1**, fileSha256 **2**, fileEncSha256 **3**, mediaKey **4**, mimetype **5**, +18 | Stickers | `found` | 1 | 2.26.49.6 | [STICKERS](./WA_STICKERS.md) |
| `stickerSyncRmrMessage` | `Message.stickerSyncRmrMessage` (**47** WAProto) | não está no proto 2.27.2.2 | - | Stickers | `found` (WAProto antigo) / ausente na 2.27.2.2 | 1 | 2.26.36.1 | [STICKERS](./WA_STICKERS.md) |
| `lottieStickerMessage` | `Message.lottieStickerMessage` **74** | `FutureProofMessage` | message_ **1** | Stickers | `found` | 1 | WAProto | [STICKERS](./WA_STICKERS.md) |
| `stickerPackMessage` | `Message.stickerPackMessage` **86** | `StickerPackMessage` | stickerPackId **1**, name **2**, publisher **3**, stickers[] **4**, fileLength **5**, +17 | Stickers | `found` | 1 | WAProto | [STICKERS](./WA_STICKERS.md) |
| `reactionMessage` | `Message.reactionMessage` **46** | `ReactionMessage` | key **1**, text **2**, groupingKey **3**, senderTimestampMs **4** | Reações, comentários, edições, fixações | `found` | 1 | 2.26.49.6 | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `keepInChatMessage` | `Message.keepInChatMessage` **51** | `KeepInChatMessage` | key **1**, keepType **2**, timestampMs **3** | Reações, comentários, edições, fixações | `found` | 1 | 2.26.49.6 | - |
| `encReactionMessage` | `Message.encReactionMessage` **56** | `C0145D6k` | targetMessageKey **1**, encPayload **2**, encIv **3** | Reações, comentários, edições, fixações | `found` | 1 | WAProto | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `editedMessage` | `Message.editedMessage` **58** | `FutureProofMessage` | message_ **1** | Reações, comentários, edições, fixações | `found` | 1 | WAProto | [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `pinInChatMessage` | `Message.pinInChatMessage` **63** | `PinInChatMessage` | key **1**, type **2**, senderTimestampMs **3** | Reações, comentários, edições, fixações | `found` | 1 | WAProto | - |
| `encCommentMessage` | `Message.encCommentMessage` **71** | `C0143D6i` | targetMessageKey **1**, encPayload **2**, encIv **3** | Reações, comentários, edições, fixações | `found` | 1 | WAProto | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `commentMessage` | `Message.commentMessage` **77** | `CommentMessage` | message_ **1**, targetMessageKey **2** | Reações, comentários, edições, fixações | `found` | 1 | WAProto | [META_AI](./WA_META_AI.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `pollCreationMessage` | `Message.pollCreationMessage` **49** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Enquetes e perguntas | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollUpdateMessage` | `Message.pollUpdateMessage` **50** | `PollUpdateMessage` | pollCreationMessageKey **1**, vote **2**, metadata **3**, senderTimestampMs **4** | Enquetes e perguntas | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `pollCreationMessageV2` | `Message.pollCreationMessageV2` **60** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Enquetes e perguntas | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md), [GROUPS_AND_COMMUNITIES](./WA_GROUPS_AND_COMMUNITIES.md) |
| `pollCreationMessageV3` | `Message.pollCreationMessageV3` **64** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Enquetes e perguntas | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollResultSnapshotMessage` | `Message.pollResultSnapshotMessage` **88** | `PollResultSnapshotMessage` | name **1**, pollVotes[] **2**, contextInfo **3**, pollType **4** | Enquetes e perguntas | `found` | 1 | WAProto | [POLLS](./WA_POLLS.md) |
| `pollCreationOptionImageMessage` | `Message.pollCreationOptionImageMessage` **90** | `FutureProofMessage` | message_ **1** | Enquetes e perguntas | `found` | 2 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollCreationMessageV4` | `Message.pollCreationMessageV4` **93** | `FutureProofMessage` | message_ **1** | Enquetes e perguntas | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `questionMessage` | `Message.questionMessage` **101** | `FutureProofMessage` | message_ **1** | Enquetes e perguntas | `found` | 1 | 2.26.49.6 | - |
| `questionReplyMessage` | `Message.questionReplyMessage` **106** | `FutureProofMessage` | message_ **1** | Enquetes e perguntas | `found` | 1 | 2.26.49.6 | - |
| `questionResponseMessage` | `Message.questionResponseMessage` **107** | `D5B` | key **1**, text **2** | Enquetes e perguntas | `found` | 1 | 2.26.49.6 | - |
| `pollCreationMessageV5` | `Message.pollCreationMessageV5` **111** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Enquetes e perguntas | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollResultSnapshotMessageV3` | `Message.pollResultSnapshotMessageV3` **115** | `PollResultSnapshotMessage` | name **1**, pollVotes[] **2**, contextInfo **3**, pollType **4** | Enquetes e perguntas | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollCreationMessageV6` | `Message.pollCreationMessageV6` **119** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | Enquetes e perguntas | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollAddOptionMessage` | `Message.pollAddOptionMessage` **121** | `PollAddOptionMessage` | pollCreationMessageKey **1**, addOption **2**, metadata **3** | Enquetes e perguntas | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `eventMessage` | `Message.eventMessage` **75** | `EventMessage` | contextInfo **1**, isCanceled **2**, name **3**, description **4**, location **5**, +7 | Eventos | `found` | 1 | WAProto | [EVENTS](./WA_EVENTS.md) |
| `encEventResponseMessage` | `Message.encEventResponseMessage` **76** | `EncEventResponseMessage` | eventCreationMessageKey **1**, encPayload **2**, encIv **3** | Eventos | `found` | 1 | WAProto | [EVENTS](./WA_EVENTS.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `eventCoverImage` | `Message.eventCoverImage` **85** | `FutureProofMessage` | message_ **1** | Eventos | `found` | 1 | WAProto | [EVENTS](./WA_EVENTS.md) |
| `eventInviteMessage` | `Message.eventInviteMessage` **122** | `DA7` | contextInfo **1**, eventId **2**, eventTitle **3**, jpegThumbnail **4**, startTime **5**, +8 | Eventos | `found` | 1 | 2.26.49.6 | [EVENTS](./WA_EVENTS.md) |
| `call` | `Message.call` **10** | `DA6` | callKey **1**, conversionSource **2**, conversionData **3**, conversionDelaySeconds **4**, ctwaSignals **5**, +8 | Chamadas | `found` | 1 | 2.26.49.6 | [CALL_SIGNALING](./WA_CALL_SIGNALING.md) |
| `scheduledCallCreationMessage` | `Message.scheduledCallCreationMessage` **61** | `ScheduledCallCreationMessage` | scheduledTimestampMs **1**, callType **2**, title **3** | Chamadas | `found` | 1 | WAProto | - |
| `scheduledCallEditMessage` | `Message.scheduledCallEditMessage` **65** | `ScheduledCallEditMessage` | key **1**, editType **2** | Chamadas | `found` | 1 | WAProto | - |
| `callLogMesssage` | `Message.callLogMesssage` **69** | `CallLogMessage` | isVideo **1**, callOutcome **2**, durationSecs **3**, callType **4**, participants[] **5** | Chamadas | `found` | 1 | WAProto | [CALL_SIGNALING](./WA_CALL_SIGNALING.md) |
| `bcallMessage` | `Message.bcallMessage` **72** | `BCallMessage` | sessionId **1**, mediaType **2**, masterKey **3**, caption **4** | Chamadas | `found` | 1 | WAProto | [CALL_SIGNALING](./WA_CALL_SIGNALING.md) |
| `sendPaymentMessage` | `Message.sendPaymentMessage` **16** | `C0192D8g` | noteMessage **2**, requestMessageKey **3**, background **4**, transactionData **5**, gift **6** | Pagamentos e comércio | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `requestPaymentMessage` | `Message.requestPaymentMessage` **22** | `RequestPaymentMessage` | currencyCodeIso4217 **1**, amount1000 **2**, requestFrom **3**, noteMessage **4**, expiryTimestamp **5**, +2 | Pagamentos e comércio | `found` | 1 | WAProto | [PAYMENTS](./WA_PAYMENTS.md) |
| `declinePaymentRequestMessage` | `Message.declinePaymentRequestMessage` **23** | `C0033D2a` | key **1** | Pagamentos e comércio | `found` | 1 | WAProto | [PAYMENTS](./WA_PAYMENTS.md) |
| `cancelPaymentRequestMessage` | `Message.cancelPaymentRequestMessage` **24** | `D2Z` | key **1** | Pagamentos e comércio | `found` | 1 | WAProto | [PAYMENTS](./WA_PAYMENTS.md) |
| `productMessage` | `Message.productMessage` **30** | `ProductMessage` | product **1**, businessOwnerJid **2**, catalog **4**, body **5**, footer **6**, +1 | Pagamentos e comércio | `found` | 1 | WAProto | - |
| `orderMessage` | `Message.orderMessage` **38** | `DAE` | orderId **1**, thumbnail **2**, itemCount **3**, status **4**, surface **5**, +9 | Pagamentos e comércio | `found` | 1 | 2.26.49.6 | - |
| `invoiceMessage` | `Message.invoiceMessage` (**41** WAProto) | não está no proto 2.27.2.2 | - | Pagamentos e comércio | `found` (WAProto antigo) / ausente na 2.27.2.2 | 1 | 2.26.36.1 | - |
| `paymentInviteMessage` | `Message.paymentInviteMessage` **44** | `PaymentInviteMessage` | field1 **1**, expiryTimestamp **2**, incentiveEligible **3**, referralId **4**, inviteType **5** | Pagamentos e comércio | `found` | 1 | 2.26.49.6 | - |
| `paymentReminderMessage` | `Message.paymentReminderMessage` **124** | `PaymentReminderMessage` | reminderId **1**, instanceId **2**, description **3**, frequency **4**, status **5**, +4 | Pagamentos e comércio | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `splitPaymentMessage` | `Message.splitPaymentMessage` **125** | `SplitPaymentMessage` | splitId **1**, totalAmount **2**, description **3**, requesterJid **4**, participants[] **5**, +2 | Pagamentos e comércio | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `splitPaymentUpdateMessage` | `Message.splitPaymentUpdateMessage` **128** | `SplitPaymentUpdateMessage` | splitId **1**, participantJid **2** | Pagamentos e comércio | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `highlyStructuredMessage` | `Message.highlyStructuredMessage` **14** | `HighlyStructuredMessage` | namespace **1**, elementName **2**, params[] **3**, fallbackLg **4**, fallbackLc **5**, +4 | Interativas e templates | `found` | 1 | WAProto | - |
| `templateMessage` | `Message.templateMessage` **25** | `TemplateMessage` | format__1 **1**, format__2 **2**, format__5 **5**, contextInfo **3**, hydratedTemplate **4**, +1 | Interativas e templates | `found` | 1 | 2.26.49.6 | - |
| `templateButtonReplyMessage` | `Message.templateButtonReplyMessage` **29** | `TemplateButtonReplyMessage` | selectedId **1**, selectedDisplayText **2**, contextInfo **3**, selectedIndex **4**, selectedCarouselCardIndex **5** | Interativas e templates | `found` | 1 | WAProto | - |
| `listMessage` | `Message.listMessage` **36** | `ListMessage` | title **1**, description **2**, buttonText **3**, listType **4**, sections[] **5**, +3 | Interativas e templates | `found` | 1 | WAProto | - |
| `listResponseMessage` | `Message.listResponseMessage` **39** | `ListResponseMessage` | title **1**, listType **2**, singleSelectReply **3**, contextInfo **4**, description **5** | Interativas e templates | `found` | 1 | WAProto | - |
| `buttonsMessage` | `Message.buttonsMessage` **42** | `ButtonsMessage` | header__1 **1**, header__2 **2**, header__3 **3**, header__4 **4**, header__5 **5**, +5 | Interativas e templates | `found` | 1 | 2.26.49.6 | - |
| `buttonsResponseMessage` | `Message.buttonsResponseMessage` **43** | `ButtonsResponseMessage` | selectedButtonId **1**, response__2 **2**, contextInfo **3**, type **4** | Interativas e templates | `found` | 1 | 2.26.49.6 | - |
| `interactiveMessage` | `Message.interactiveMessage` **45** | `InteractiveMessage` | header **1**, body **2**, footer **3**, interactiveMessage__4 **4**, interactiveMessage__5 **5**, +5 | Interativas e templates | `found` | 1 | 2.26.49.6 | - |
| `interactiveResponseMessage` | `Message.interactiveResponseMessage` **48** | `InteractiveResponseMessage` | body **1**, interactiveResponseMessage__2 **2**, contextInfo **15** | Interativas e templates | `found` | 1 | 2.26.49.6 | - |
| `conditionalRevealMessage` | `Message.conditionalRevealMessage` **120** | `ConditionalRevealMessage` | encPayload **1**, encIv **2**, conditionalRevealMessageType **3**, revealKeyId **4** | Interativas e templates | `found` | 1 | 2.26.49.6 | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `statusMentionMessage` | `Message.statusMentionMessage` **87** | `FutureProofMessage` | message_ **1** | Status | `found` | 1 | WAProto | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `groupStatusMentionMessage` | `Message.groupStatusMentionMessage` **92** | `FutureProofMessage` | message_ **1** | Status | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusAddYours` | `Message.statusAddYours` (**95** WAProto) | não está no proto 2.27.2.2 | - | Status | `found` (WAProto antigo) / ausente na 2.27.2.2 | 1 | 2.26.36.1 | - |
| `groupStatusMessage` | `Message.groupStatusMessage` **96** | `FutureProofMessage` | message_ **1** | Status | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusNotificationMessage` | `Message.statusNotificationMessage` **98** | `StatusNotificationMessage` | responseMessageKey **1**, originalMessageKey **2**, type **3** | Status | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `groupStatusMessageV2` | `Message.groupStatusMessageV2` **103** | `FutureProofMessage` | message_ **1** | Status | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusQuestionAnswerMessage` | `Message.statusQuestionAnswerMessage` **105** | `D5F` | key **1**, text **2** | Status | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusQuotedMessage` | `Message.statusQuotedMessage` **109** | `StatusQuotedMessage` | field1 **1**, text **2**, thumbnail **3**, originalStatusId **4** | Status | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusStickerInteractionMessage` | `Message.statusStickerInteractionMessage` **110** | `StatusStickerInteractionMessage` | key **1**, stickerKey **2**, type **3** | Status | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusLinkPreviewMetadata` | `Message.statusLinkPreviewMetadata` **130** | `C0053D2u` | field1 **1** | Status | `found` | 1 | 2.26.49.6 | - |
| `newsletterAdminInviteMessage` | `Message.newsletterAdminInviteMessage` **78** | `NewsletterAdminInviteMessage` | newsletterJid **1**, newsletterName **2**, jpegThumbnail **3**, caption **4**, inviteExpiration **5**, +1 | Newsletters e canais | `found` | 1 | WAProto | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterFollowerInviteMessage` | `Message.newsletterFollowerInviteMessage` **108** | `NewsletterFollowerInviteMessage` | newsletterJid **1**, newsletterName **2**, jpegThumbnail **3**, caption **4**, contextInfo **5** | Newsletters e canais | `found` | 1 | 2.26.49.6 | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterFollowerInviteMessageV2` | `Message.newsletterFollowerInviteMessageV2` **113** | `NewsletterFollowerInviteMessage` | newsletterJid **1**, newsletterName **2**, jpegThumbnail **3**, caption **4**, contextInfo **5** | Newsletters e canais | `found` | 1 | 2.26.49.6 | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterAdminProfileMessage` | `Message.newsletterAdminProfileMessage` **116** | `FutureProofMessage` | message_ **1** | Newsletters e canais | `found` | 1 | 2.26.49.6 | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterAdminProfileStatusMessage` | `Message.newsletterAdminProfileStatusMessage` **126** | `FutureProofMessage` | message_ **1** | Newsletters e canais | `found` | 1 | 2.26.49.6 | - |
| `newsletterScheduledMessage` | `Message.newsletterScheduledMessage` **132** | `FutureProofMessage` | message_ **1** | Newsletters e canais | `found` | 1 | WAProto | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `botInvokeMessage` | `Message.botInvokeMessage` **67** | `FutureProofMessage` | message_ **1** | Bots e IA | `found` | 1 | WAProto | [META_AI](./WA_META_AI.md), [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `richResponseMessage` | `Message.richResponseMessage` **97** | `C7wZ` | field1 **1**, submessages[] **2**, unifiedResponse **3**, contextInfo **4**, originalRecipientMetadata **5** | Bots e IA | `found` + `tested` (15 de 63 usages, render, 2.26.34.4) | 63 | 2.27.2.2 | [META_AI](./WA_META_AI.md) |
| `botTaskMessage` | `Message.botTaskMessage` **100** | `FutureProofMessage` | message_ **1** | Bots e IA | `found` | 1 | 2.26.49.6 | [META_AI](./WA_META_AI.md) |
| `botForwardedMessage` | `Message.botForwardedMessage` **104** | `FutureProofMessage` | message_ **1** | Bots e IA | `found` | 1 | 2.26.49.6 | [META_AI](./WA_META_AI.md) |
| `botPlatformRegistrationSuccessMessage` | `Message.botPlatformRegistrationSuccessMessage` **131** | `FutureProofMessage` | message_ **1** | Bots e IA | `found` | 1 | WAProto | - |
| `chat` | `Message.chat` **11** | `Chat` | displayName **1**, id **2** | Grupos e histórico | `found` | 1 | WAProto | - |
| `groupInviteMessage` | `Message.groupInviteMessage` **28** | `GroupInviteMessage` | groupJid **1**, inviteCode **2**, inviteExpiration **3**, groupName **4**, jpegThumbnail **5**, +3 | Grupos e histórico | `found` | 1 | WAProto | [GROUPS_AND_COMMUNITIES](./WA_GROUPS_AND_COMMUNITIES.md) |
| `groupMentionedMessage` | `Message.groupMentionedMessage` **62** | `FutureProofMessage` | message_ **1** | Grupos e histórico | `found` | 1 | WAProto | - |
| `messageHistoryBundle` | `Message.messageHistoryBundle` **70** | `MessageHistoryBundle` | mimetype **1**, fileSha256 **2**, mediaKey **3**, fileEncSha256 **4**, directPath **5**, +3 | Grupos e histórico | `found` | 1 | WAProto | [GROUP_HISTORY](./WA_GROUP_HISTORY.md) |
| `associatedChildMessage` | `Message.associatedChildMessage` **91** | `FutureProofMessage` | message_ **1** | Grupos e histórico | `found` | 1 | 2.26.49.6 | - |
| `limitSharingMessage` | `Message.limitSharingMessage` **99** | `FutureProofMessage` | message_ **1** | Grupos e histórico | `found` | 1 | 2.26.49.6 | - |
| `messageHistoryNotice` | `Message.messageHistoryNotice` **102** | `MessageHistoryNotice` | contextInfo **1**, messageHistoryMetadata **2**, botHistoryShareSyncMetadata **3** | Grupos e histórico | `found` | 1 | 2.26.49.6 | [GROUP_HISTORY](./WA_GROUP_HISTORY.md) |
| `acp2SettingMessage` | `Message.acp2SettingMessage` **133** | `FutureProofMessage` | message_ **1** | Grupos e histórico | `found` | 1 | 2.26.49.6 | - |
| `deviceSentMessage` | `Message.deviceSentMessage` **31** | `DeviceSentMessage` | destinationJid **1**, message_ **2**, phash **3** | Wrappers e visibilidade | `found` | 1 | WAProto | - |
| `viewOnceMessage` | `Message.viewOnceMessage` **37** | `FutureProofMessage` | message_ **1** | Wrappers e visibilidade | `found` | 1 | WAProto | [VIEW_ONCE](./WA_VIEW_ONCE.md), [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md) |
| `ephemeralMessage` | `Message.ephemeralMessage` **40** | `FutureProofMessage` | message_ **1** | Wrappers e visibilidade | `found` | 1 | 2.26.49.6 | [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `viewOnceMessageV2` | `Message.viewOnceMessageV2` **55** | `FutureProofMessage` | message_ **1** | Wrappers e visibilidade | `found` | 1 | 2.26.49.6 | [VIEW_ONCE](./WA_VIEW_ONCE.md), [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md) |
| `viewOnceMessageV2Extension` | `Message.viewOnceMessageV2Extension` **59** | `FutureProofMessage` | message_ **1** | Wrappers e visibilidade | `found` | 1 | WAProto | [VIEW_ONCE](./WA_VIEW_ONCE.md), [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md) |
| `placeholderMessage` | `Message.placeholderMessage` **80** | `C0048D2p` | field1 **1** | Wrappers e visibilidade | `found` | 2 | 2.26.49.6 | - |
| `senderKeyDistributionMessage` | `Message.senderKeyDistributionMessage` **2** | `SenderKeyDistributionMessage` | groupId **1**, axolotlSenderKeyDistributionMessage **2** | Distribuição de chaves e protocolo | `found` | 1 | WAProto | - |
| `protocolMessage` | `Message.protocolMessage` **12** | `C0259DAy` | key **1**, type **2**, ephemeralExpiration **4**, ephemeralSettingTimestamp **5**, historySyncNotification **6**, +36 | Distribuição de chaves e protocolo | `found` | 8 | 2.26.49.6 | [META_AI](./WA_META_AI.md), [INTEROP](./WA_INTEROP.md) |
| `fastRatchetKeySenderKeyDistributionMessage` | `Message.fastRatchetKeySenderKeyDistributionMessage` **15** | `SenderKeyDistributionMessage` | groupId **1**, axolotlSenderKeyDistributionMessage **2** | Distribuição de chaves e protocolo | `found` | 1 | WAProto | - |
| `messageContextInfo` | `Message.messageContextInfo` **35** | `C0258DAx` | deviceListMetadata **1**, deviceListMetadataVersion **2**, messageSecret **3**, paddingBytes **4**, messageAddOnDurationInSecs **5**, +17 | Distribuição de chaves e protocolo | `found` | 1 | 2.27.2.2 | [META_AI](./WA_META_AI.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `secretEncryptedMessage` | `Message.secretEncryptedMessage` **82** | `D84` | targetMessageKey **1**, encPayload **2**, encIv **3**, secretEncType **4** | Distribuição de chaves e protocolo | `found` | 1 | 2.26.49.6 | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md), [POLLS](./WA_POLLS.md) |
| `groupRootKeyShare` | `Message.groupRootKeyShare` **123** | `C0028D1v` | keys[] **1** | Distribuição de chaves e protocolo | `found` | 1 | 2.26.49.6 | - |
| `rootSecretDistributeMessage` | `Message.rootSecretDistributeMessage` **127** | `RootSecretDistributeMessage` | chatJid **1** | Distribuição de chaves e protocolo | `found` | 1 | 2.26.49.6 | - |

Tamanhos dos grupos:

| Grupo | Mensagens |
|-------|----------|
| Texto e mídia | 11 |
| Localização e contatos | 6 |
| Stickers | 4 |
| Reações, comentários, edições, fixações | 7 |
| Enquetes e perguntas | 14 |
| Eventos | 4 |
| Chamadas | 5 |
| Pagamentos e comércio | 11 |
| Interativas e templates | 10 |
| Status | 10 |
| Newsletters e canais | 6 |
| Bots e IA | 5 |
| Grupos e histórico | 8 |
| Wrappers e visibilidade | 6 |
| Distribuição de chaves e protocolo | 7 |

---

## 4. Tipos compartilhados e wrappers

Vários campos de `Message` reutilizam um mesmo tipo proto, então seus key fields são idênticos e o discriminador é apenas o número do campo (`found`, 2.27.2.2):

| Tipo proto | Campos que o usam | Nomes catalogados |
|------------|-----------------|------------------|
| `FutureProofMessage` | 28 | `viewOnceMessage`, `ephemeralMessage`, `documentWithCaptionMessage`, `viewOnceMessageV2`, `editedMessage`, `viewOnceMessageV2Extension`, `groupMentionedMessage`, `botInvokeMessage`, `lottieStickerMessage`, `eventCoverImage`, `statusMentionMessage`, `pollCreationOptionImageMessage`, `associatedChildMessage`, `groupStatusMentionMessage`, `pollCreationMessageV4`, `groupStatusMessage`, `limitSharingMessage`, `botTaskMessage`, `questionMessage`, `groupStatusMessageV2`, `botForwardedMessage`, `questionReplyMessage`, `newsletterAdminProfileMessage`, `spoilerMessage`, `newsletterAdminProfileStatusMessage`, `botPlatformRegistrationSuccessMessage`, `newsletterScheduledMessage`, `acp2SettingMessage` |
| `DA3` | 5 | `pollCreationMessage`, `pollCreationMessageV2`, `pollCreationMessageV3`, `pollCreationMessageV5`, `pollCreationMessageV6` |
| `PollResultSnapshotMessage` | 2 | `pollResultSnapshotMessage`, `pollResultSnapshotMessageV3` |
| `C0239DAb` | 2 | `videoMessage`, `ptvMessage` |
| `NewsletterFollowerInviteMessage` | 2 | `newsletterFollowerInviteMessage`, `newsletterFollowerInviteMessageV2` |
| `SenderKeyDistributionMessage` | 2 | `senderKeyDistributionMessage`, `fastRatchetKeySenderKeyDistributionMessage` |

`FutureProofMessage` (`message_` **1** como extraído; um `Message` aninhado segundo o info.md por mensagem do research archive) é o wrapper usado por 31 dos 119 campos da 2.27.2.2: para eles o catálogo documenta a *posição* (número do campo), e a semântica do payload está no `Message` interno. O contêiner `Message` também aparece em 2 cópias reduzidas na 2.27.2.2 (`D79` (3 campos), `C0224D9m` (9 campos); `found`, mesmos números do contêiner completo para os campos que compartilham); para que são usadas não foi rastreado aqui (`unknown`).

---

## 5. Campos da 2.27.2.2 fora do catálogo

`Message` declara 8 campos sem entrada `Messages/<name>/` no research archive (`found`, apenas campo e tipo; a finalidade de cada um é `unknown`, a menos que o nome seja autoexplicativo, e então é `inferred`):

| Campo | Número | Tipo proto (2.27.2.2) | No Business 2.27.2.2 |
|-------|--------|-----------------------|----------------------|
| `audioStickerMessage` | **134** | `FutureProofMessage` | sim |
| `instantImageMessage` | **135** | `DAZ` | sim |
| `botGroupParticipantMessage` | **137** | `FutureProofMessage` | sim |
| `requestLocationUpdateMessage` | **138** | `D72` | sim |
| `vpcRequestMessage` | **139** | `PW9` | sim |
| `instantVideoMessage` | **140** | `C0239DAb` | sim |
| `paymentDetailsMessage` | **141** | `C0213D9b` | sim |
| `audioStickerPackMessage` | **142** | `FutureProofMessage` | sim |

Paridade com o Business (`C0175CTq` vs `C0260DAz`): 0 campo(s) apenas no Business (nenhum); 0 apenas no consumer (nenhum); campos de mesmo nome com número diferente: 0 (`found`).

---

## 6. Catalogadas, mas ausentes da 2.27.2.2

Estas entradas do research archive vêm do texto antigo do WAProto (`WAProto.proto` do repositório irmão baron-baileys-v2, conforme citado em cada info.md). Seu número de campo **não é declarado** no `Message` da 2.27.2.2 (`found`, ausente no consumer e no Business) e nenhuma das três é declarada também no proto 2.26.49.6 (research archive `Tools/proto-extractor/research/2.26.49.6/`, grep, `found`). Se builds mais antigos chegaram a enviá-las ou se o texto antigo do WAProto trazia campos exclusivos do servidor é `unknown`.

| Nome | Número no WAProto | Tipo no research archive | Nota |
|------|----------------|------------|------|
| `invoiceMessage` | 41 | InvoiceMessage | portador de note/token/attachmentType |
| `statusAddYours` | 95 | FutureProofMessage | o nome coincide com `STATUS_ADD_YOURS` de `StatusNotificationType` (vínculo `inferred`) |
| `stickerSyncRmrMessage` | 47 | StickerSyncRMRMessage | a expansão de `RMR` não está estabelecida no research archive |

---

## 7. Notas / limites

- Apenas análise estática. Nada neste catálogo foi enviado ou recebido de um servidor WhatsApp real; nenhum tráfego foi interceptado. O único tier `tested` no research archive é um render em dispositivo de exemplos de `richResponseMessage` na 2.26.34.4, não aceitação pelo servidor.
- Números de campo, tipos e key fields foram lidos da extração do proto 2.27.2.2 pelo gerador em 2026-12-31. O texto info.md por mensagem (renderização, restrições, caminho de envio) **não** foi reverificado para a 2.27.2.2: apenas duas entradas (`richResponseMessage` e `extendedTextMessage`) trazem uma seção de comparação 2.27.2.2 no research archive; as demais são marcadas com a versão mais recente que citam (coluna Archive ver.).
- 0 divergências de número de campo entre o schema.json/info.md do research archive e o proto 2.27.2.2 (os números do research archive concordam com o proto 2.27.2.2 em todos os campos presentes).
- Key fields mostram o tipo proto 2.27.2.2, que pode ter crescido ou diminuído em relação ao schema.json do research archive (p. ex. `extendedTextMessage` perdeu `endCardTiles` **36** na 2.26.49.6 segundo seu info.md, `found`). Valores de enum não são listados aqui; leia `Messages/<name>/schema.json`.
- Tipos cujos nomes de campo não foram recuperados aparecem como `fieldN`; tipos sem bloco na extração mostram `type not extracted`, escalares mostram `scalar`.
- A coluna Group é uma atribuição editorial, não uma propriedade do protocolo. A coluna Docs é uma correspondência de texto (nome citado ao menos duas vezes), não uma afirmação de que o relatório documenta a mensagem por completo.
- Quem pode enviar cada mensagem, se o servidor a repassa inalterada e se os clientes atuais a renderizam são `unknown` para toda linha, salvo se o info.md da mensagem registrar um teste.
- Os wrappers `FutureProofMessage` ocultam o tipo do payload interno; o catálogo não resolve quais campos de `Message` podem aparecer dentro de um wrapper (`unknown`).
- Os class ids ofuscados (`C0260DAz`, `C0175CTq` e os ids de tipo acima) valem apenas para a 2.27.2.2; rotacionam a cada build.
- Regenere com `python3 Tools/docs-export/gen_message_catalog.py` no repositório research archive após mudanças em `Tools/proto-extractor/research/<version>/` ou `Messages/`.

### 7.1 Itens desconhecidos / não verificados

| Item | Status |
|------|--------|
| Finalidade dos 8 campos `Message` não catalogados (seção 5) | `unknown` |
| Origem dos 3 campos catalogados porém ausentes (seção 6) | `unknown` |
| Uso das cópias reduzidas de `Message` `D79` (3 campos), `C0224D9m` (9 campos) | `unknown` |
| Tipos de payload interno permitidos por wrapper `FutureProofMessage` | `unknown` |
| Regras de aceitação / repasse pelo servidor para toda mensagem | `unknown` (sem teste real) |
| Texto de renderização do info.md por mensagem reverificado na 2.27.2.2 | não reverificado, exceto 2 entradas |
| Listas de valores de enum dos tipos aninhados | não relidas para a 2.27.2.2 |
| Comportamento exclusivo do Business de mensagens presentes nos dois builds | não reverificado |

