<!-- src-sha1: 7acc621504e5e1547a3f60c6e44c4075910aabad -->
# WhatsApp فهرس رسائل السلك (Wire Message Catalog) — تقرير RE كامل
**الإصدار:** 2.27.2.2 | **التاريخ:** 2026-12-31
**النطاق:** فهرس الرسائل السلكية الـ114 الموثّقة في مستودع research archive (`Message.<field>` من protobuf `Message` على المستوى الأعلى): أرقام الحقول وأنواع proto المعاد قراءتها من استخراج proto لإصدار 2.27.2.2، الحقول الرئيسية، المجموعة، مستوى الدليل، حالات الاستخدام القابلة للتشغيل، روابط تبادلية إلى تقارير المواضيع؛ الحقول الموجودة في 2.27.2.2 ولم تُفهرس بعد؛ مُولَّد من `Messages/` + research-archive index في مستودع research archive

---

## 1. نظرة عامة

كل نوع حمولة يضعه عميل WhatsApp في رسالة هو حقل واحد من protobuf `Message` على المستوى الأعلى (`C0260DAz` في بناء المستهلك 2.27.2.2، و`C0175CTq` في Business؛ `found`، `Tools/proto-extractor/research/2.27.2.2/`). تعلن الحاوية `Message` عن **119 حقلاً** في 2.27.2.2 (Business: 119). يوثّق research archive **114** منها كمدخلات `Messages/<name>/` (info وattributes وschema و`usages/` قابلة للتشغيل)؛ هذه الصفحة هي فهرس ذلك الفهرس. لا تكرر الشروحات الخاصة بكل رسالة: بل تعطي حقائق التوجيه (رقم الحقل، نوع proto، الحقول الرئيسية)، ومستوى الدليل، وعدد حالات الاستخدام القابلة للتشغيل، وأي تقرير موضوعي يغطي الرسالة بعمق.

| الحقيقة | القيمة | المستوى |
|------|-------|------|
| حقول `Message` المعلن عنها، مستهلك 2.27.2.2 | 119 (الفئة `C0260DAz`) | `found` |
| حقول `Message` المعلن عنها، Business 2.27.2.2 | 119 (الفئة `C0175CTq`) | `found` |
| المفهرسة في research archive | 114 (111 موجودة في 2.27.2.2، و3 غائبة) | `found` |
| معلن عنها في 2.27.2.2 لكن غير مفهرسة | 8 (القسم 5) | `found` |
| حالات الاستخدام القابلة للتشغيل (`usages/*/send.js`) | 185 عبر 114 رسالة؛ 4 رسائل لديها أكثر من حالة | `found` (الملفات موجودة) |
| رسائل لها استخدام واحد مُختبَر على الأقل | 1 (`richResponseMessage`؛ 15 استخداماً، عرض على جهاز في 2.26.34.4) | `tested` |
| رسائل مرتبطة بتقرير موضوعي | 67 من 114 | - |
| فروقات أرقام الحقول، research archive مقابل proto الإصدار 2.27.2.2 | 0 | `found` |

proto الإصدار 2.27.2.2 هو استخراج **بأسماء مبهمة** (obfuscated): أسماء الحقول وأرقامها حقيقية (مستعادة من سلاسل معلومات protobuf-lite)، أما أسماء الفئات فتتبدل في كل بناء. معرّفات الفئات المعروضة هنا خاصة بـ2.27.2.2 فقط؛ كانت مختلفة في 2.26.49.6 وستتغير مجدداً.

التقارير ذات الصلة: يغطي [WA_MESSAGE_STANZA_EXTENSIONS](./WA_MESSAGE_STANZA_EXTENSIONS.md) الـstanza XML من نوع `<message>` المحيطة بهذه الحمولات، ويغطي [WA_MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) طبقة `messageSecret` / `secretEncryptedMessage`، ويغطي [WA_BINARY_NODE_ENCODING](./WA_BINARY_NODE_ENCODING.md) ترميز النقل. هذا الفهرس هو التقرير الوحيد المفهرس لكل `Message.<field>`.

---

## 2. كيفية قراءة الفهرس

| العمود | المعنى |
|--------|---------|
| Name | الاسم المختصر في research archive = اسم الحقل في `Message` (lowerCamelCase كما يكتبه proto؛ `callLogMesssage` يحتفظ بالحرف `s` ثلاث مرات) |
| Wire path | `Message.<field>` مع **رقم الحقل** من proto الإصدار 2.27.2.2. تحمل صفوف الرسائل الغائبة عن 2.27.2.2 الرقم من WAProto الأقدم في research archive |
| Proto type | نوع الحقل في 2.27.2.2: اسم مقروء يليه المعرّف المبهم بين backticks عندما يحلّ `name_map.json` الفئة المبهمة، أو `Name` مجرداً عندما يستخدم proto اسماً مقروءاً أصلاً، أو معرّف مبهم مجرد عند عدم الحل. `[]` = متكرر (repeated) |
| Key fields | أول خمسة حقول من ذلك النوع بالاسم و**الرقم** (`[]` = متكرر)، ثم `+N` للباقي. `FutureProofMessage` غلاف بحقل واحد (`message_` **1**، الاسم المستخرج): الحمولة الحقيقية بداخله، انظر القسم 4 |
| Group | مجموعة موضوعية معيّنة يدوياً (لا يملك research archive خاصية مجموعة)؛ مرتبة حسب المجموعة ثم رقم الحقل |
| Tier | مستوى الدليل للصف. رقم الحقل والنوع والحقول الرئيسية هي `found` (ساكن، استخراج proto). يظهر `tested` فقط حيث يسجل استخدام عرضاً وقت التشغيل. السلوك والعرض وقبول الخادم ومن يحق له إرسال الرسالة هي `inferred` أو `unknown` ما لم يذكر info.md الخاص بالرسالة غير ذلك |
| Usages | عدد مجلدات `Messages/<name>/usages/<case>/` (كل منها مثال `snowi.sendjson` قابل للتشغيل). العدد فقط: الشيفرة تبقى في research archive ولا تُستنسخ هنا |
| Archive ver. | أحدث إصدار يذكره info.md الخاص بالرسالة في عنوان قسم أو `research_versions`؛ `WAProto` = نص WAProto القديم فقط. محتوى info.md الأقدم من 2.27.2.2 **لم** يُعاد قراءته لهذه الصفحة، الأرقام والأنواع فقط |
| Docs | تقارير في هذا المستودع تذكر اسم الحقل مرتين على الأقل (أعلى اثنين)؛ `-` إن لم يوجد. الذكر ليس توثيقاً كاملاً |

لا تعتبر صف `found` دليلاً على أن العميل يستطيع إرسالها: معظم هذه رسائل تحكم يصدرها الخادم أو العميل، ولم يُرسل شيء هنا إلى خادم حي (انظر القسم 7).

---

## 3. الفهرس

| Name | Wire path | Proto type (2.27.2.2) | Key fields | Group | Tier | Usages | Archive ver. | Docs |
|------|-----------|-----------------------|------------|-------|------|--------|------------|------|
| `conversation` | `Message.conversation` **1** | `string` | scalar | نصوص ووسائط | `found` | 1 | WAProto | - |
| `imageMessage` | `Message.imageMessage` **3** | `DAZ` | url **1**, mimetype **2**, caption **3**, fileSha256 **4**, fileLength **5**, +24 | نصوص ووسائط | `found` | 1 | 2.26.49.6 | [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md), [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `extendedTextMessage` | `Message.extendedTextMessage` **6** | `C0238DAa` | text **1**, matchedText **2**, description **5**, title **6**, textArgb **7**, +26 | نصوص ووسائط | `found` | 1 | 2.26.49.6 | [INTEROP](./WA_INTEROP.md) |
| `documentMessage` | `Message.documentMessage` **7** | `DAW` | url **1**, mimetype **2**, title **3**, fileSha256 **4**, fileLength **5**, +17 | نصوص ووسائط | `found` | 1 | 2.26.49.6 | - |
| `audioMessage` | `Message.audioMessage` **8** | `DAO` | url **1**, mimetype **2**, fileSha256 **3**, fileLength **4**, seconds **5**, +12 | نصوص ووسائط | `found` | 1 | 2.26.49.6 | [STICKERS](./WA_STICKERS.md) |
| `videoMessage` | `Message.videoMessage` **9** | `C0239DAb` | url **1**, mimetype **2**, fileSha256 **3**, fileLength **4**, seconds **5**, +26 | نصوص ووسائط | `found` | 1 | 2.26.49.6 | - |
| `documentWithCaptionMessage` | `Message.documentWithCaptionMessage` **53** | `FutureProofMessage` | message_ **1** | نصوص ووسائط | `found` | 1 | 2.26.49.6 | [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `ptvMessage` | `Message.ptvMessage` **66** | `C0239DAb` | url **1**, mimetype **2**, fileSha256 **3**, fileLength **4**, seconds **5**, +26 | نصوص ووسائط | `found` | 1 | 2.26.49.6 | [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md), [INTEROP](./WA_INTEROP.md) |
| `albumMessage` | `Message.albumMessage` **83** | `C0177D7r` | caption **1**, expectedImageCount **2**, expectedVideoCount **3**, contextInfo **17** | نصوص ووسائط | `found` | 1 | 2.26.49.6 | - |
| `spoilerMessage` | `Message.spoilerMessage` **118** | `FutureProofMessage` | message_ **1** | نصوص ووسائط | `found` | 1 | 2.26.49.6 | - |
| `musicMessage` | `Message.musicMessage` **129** | `C00175hw` | embeddedMusic **1**, songUri **2**, artworkUri **3**, style **4**, contextInfo **5**, +1 | نصوص ووسائط | `found` | 1 | 2.26.49.6 | - |
| `contactMessage` | `Message.contactMessage` **4** | `ContactMessage` | displayName **1**, vcard **16**, contextInfo **17**, isSelfContact **18** | الموقع وجهات الاتصال | `found` | 1 | WAProto | - |
| `locationMessage` | `Message.locationMessage` **5** | `LocationMessage` | degreesLatitude **1**, degreesLongitude **2**, name **3**, address **4**, url **5**, +7 | الموقع وجهات الاتصال | `found` | 1 | WAProto | - |
| `contactsArrayMessage` | `Message.contactsArrayMessage` **13** | `ContactsArrayMessage` | displayName **1**, contacts[] **2**, contextInfo **17** | الموقع وجهات الاتصال | `found` | 1 | WAProto | - |
| `liveLocationMessage` | `Message.liveLocationMessage` **18** | `LiveLocationMessage` | degreesLatitude **1**, degreesLongitude **2**, accuracyInMeters **3**, speedInMps **4**, degreesClockwiseFromMagneticNorth **5**, +5 | الموقع وجهات الاتصال | `found` | 1 | WAProto | - |
| `requestPhoneNumberMessage` | `Message.requestPhoneNumberMessage` **54** | `RequestPhoneNumberMessage_C0050D2r` | contextInfo **1** | الموقع وجهات الاتصال | `found` | 1 | 2.26.49.6 | - |
| `requestLocationMessage` | `Message.requestLocationMessage` **136** | `RequestPhoneNumberMessage` | contextInfo **1** | الموقع وجهات الاتصال | `found` | 1 | 2.26.49.6 | - |
| `stickerMessage` | `Message.stickerMessage` **26** | `StickerMessage` | url **1**, fileSha256 **2**, fileEncSha256 **3**, mediaKey **4**, mimetype **5**, +18 | الملصقات | `found` | 1 | 2.26.49.6 | [STICKERS](./WA_STICKERS.md) |
| `stickerSyncRmrMessage` | `Message.stickerSyncRmrMessage` (**47** WAProto) | غير موجود في proto الإصدار 2.27.2.2 | - | الملصقات | `found` (WAProto القديم) / غائب في 2.27.2.2 | 1 | 2.26.36.1 | [STICKERS](./WA_STICKERS.md) |
| `lottieStickerMessage` | `Message.lottieStickerMessage` **74** | `FutureProofMessage` | message_ **1** | الملصقات | `found` | 1 | WAProto | [STICKERS](./WA_STICKERS.md) |
| `stickerPackMessage` | `Message.stickerPackMessage` **86** | `StickerPackMessage` | stickerPackId **1**, name **2**, publisher **3**, stickers[] **4**, fileLength **5**, +17 | الملصقات | `found` | 1 | WAProto | [STICKERS](./WA_STICKERS.md) |
| `reactionMessage` | `Message.reactionMessage` **46** | `ReactionMessage` | key **1**, text **2**, groupingKey **3**, senderTimestampMs **4** | التفاعلات والتعليقات والتعديلات والتثبيت | `found` | 1 | 2.26.49.6 | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `keepInChatMessage` | `Message.keepInChatMessage` **51** | `KeepInChatMessage` | key **1**, keepType **2**, timestampMs **3** | التفاعلات والتعليقات والتعديلات والتثبيت | `found` | 1 | 2.26.49.6 | - |
| `encReactionMessage` | `Message.encReactionMessage` **56** | `C0145D6k` | targetMessageKey **1**, encPayload **2**, encIv **3** | التفاعلات والتعليقات والتعديلات والتثبيت | `found` | 1 | WAProto | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `editedMessage` | `Message.editedMessage` **58** | `FutureProofMessage` | message_ **1** | التفاعلات والتعليقات والتعديلات والتثبيت | `found` | 1 | WAProto | [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `pinInChatMessage` | `Message.pinInChatMessage` **63** | `PinInChatMessage` | key **1**, type **2**, senderTimestampMs **3** | التفاعلات والتعليقات والتعديلات والتثبيت | `found` | 1 | WAProto | - |
| `encCommentMessage` | `Message.encCommentMessage` **71** | `C0143D6i` | targetMessageKey **1**, encPayload **2**, encIv **3** | التفاعلات والتعليقات والتعديلات والتثبيت | `found` | 1 | WAProto | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `commentMessage` | `Message.commentMessage` **77** | `CommentMessage` | message_ **1**, targetMessageKey **2** | التفاعلات والتعليقات والتعديلات والتثبيت | `found` | 1 | WAProto | [META_AI](./WA_META_AI.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `pollCreationMessage` | `Message.pollCreationMessage` **49** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | الاستطلاعات والأسئلة | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollUpdateMessage` | `Message.pollUpdateMessage` **50** | `PollUpdateMessage` | pollCreationMessageKey **1**, vote **2**, metadata **3**, senderTimestampMs **4** | الاستطلاعات والأسئلة | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `pollCreationMessageV2` | `Message.pollCreationMessageV2` **60** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | الاستطلاعات والأسئلة | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md), [GROUPS_AND_COMMUNITIES](./WA_GROUPS_AND_COMMUNITIES.md) |
| `pollCreationMessageV3` | `Message.pollCreationMessageV3` **64** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | الاستطلاعات والأسئلة | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollResultSnapshotMessage` | `Message.pollResultSnapshotMessage` **88** | `PollResultSnapshotMessage` | name **1**, pollVotes[] **2**, contextInfo **3**, pollType **4** | الاستطلاعات والأسئلة | `found` | 1 | WAProto | [POLLS](./WA_POLLS.md) |
| `pollCreationOptionImageMessage` | `Message.pollCreationOptionImageMessage` **90** | `FutureProofMessage` | message_ **1** | الاستطلاعات والأسئلة | `found` | 2 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollCreationMessageV4` | `Message.pollCreationMessageV4` **93** | `FutureProofMessage` | message_ **1** | الاستطلاعات والأسئلة | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `questionMessage` | `Message.questionMessage` **101** | `FutureProofMessage` | message_ **1** | الاستطلاعات والأسئلة | `found` | 1 | 2.26.49.6 | - |
| `questionReplyMessage` | `Message.questionReplyMessage` **106** | `FutureProofMessage` | message_ **1** | الاستطلاعات والأسئلة | `found` | 1 | 2.26.49.6 | - |
| `questionResponseMessage` | `Message.questionResponseMessage` **107** | `D5B` | key **1**, text **2** | الاستطلاعات والأسئلة | `found` | 1 | 2.26.49.6 | - |
| `pollCreationMessageV5` | `Message.pollCreationMessageV5` **111** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | الاستطلاعات والأسئلة | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollResultSnapshotMessageV3` | `Message.pollResultSnapshotMessageV3` **115** | `PollResultSnapshotMessage` | name **1**, pollVotes[] **2**, contextInfo **3**, pollType **4** | الاستطلاعات والأسئلة | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollCreationMessageV6` | `Message.pollCreationMessageV6` **119** | `DA3` | encKey **1**, name **2**, options[] **3**, selectableOptionsCount **4**, contextInfo **5**, +7 | الاستطلاعات والأسئلة | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `pollAddOptionMessage` | `Message.pollAddOptionMessage` **121** | `PollAddOptionMessage` | pollCreationMessageKey **1**, addOption **2**, metadata **3** | الاستطلاعات والأسئلة | `found` | 1 | 2.26.49.6 | [POLLS](./WA_POLLS.md) |
| `eventMessage` | `Message.eventMessage` **75** | `EventMessage` | contextInfo **1**, isCanceled **2**, name **3**, description **4**, location **5**, +7 | الفعاليات | `found` | 1 | WAProto | [EVENTS](./WA_EVENTS.md) |
| `encEventResponseMessage` | `Message.encEventResponseMessage` **76** | `EncEventResponseMessage` | eventCreationMessageKey **1**, encPayload **2**, encIv **3** | الفعاليات | `found` | 1 | WAProto | [EVENTS](./WA_EVENTS.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `eventCoverImage` | `Message.eventCoverImage` **85** | `FutureProofMessage` | message_ **1** | الفعاليات | `found` | 1 | WAProto | [EVENTS](./WA_EVENTS.md) |
| `eventInviteMessage` | `Message.eventInviteMessage` **122** | `DA7` | contextInfo **1**, eventId **2**, eventTitle **3**, jpegThumbnail **4**, startTime **5**, +8 | الفعاليات | `found` | 1 | 2.26.49.6 | [EVENTS](./WA_EVENTS.md) |
| `call` | `Message.call` **10** | `DA6` | callKey **1**, conversionSource **2**, conversionData **3**, conversionDelaySeconds **4**, ctwaSignals **5**, +8 | المكالمات | `found` | 1 | 2.26.49.6 | [CALL_SIGNALING](./WA_CALL_SIGNALING.md) |
| `scheduledCallCreationMessage` | `Message.scheduledCallCreationMessage` **61** | `ScheduledCallCreationMessage` | scheduledTimestampMs **1**, callType **2**, title **3** | المكالمات | `found` | 1 | WAProto | - |
| `scheduledCallEditMessage` | `Message.scheduledCallEditMessage` **65** | `ScheduledCallEditMessage` | key **1**, editType **2** | المكالمات | `found` | 1 | WAProto | - |
| `callLogMesssage` | `Message.callLogMesssage` **69** | `CallLogMessage` | isVideo **1**, callOutcome **2**, durationSecs **3**, callType **4**, participants[] **5** | المكالمات | `found` | 1 | WAProto | [CALL_SIGNALING](./WA_CALL_SIGNALING.md) |
| `bcallMessage` | `Message.bcallMessage` **72** | `BCallMessage` | sessionId **1**, mediaType **2**, masterKey **3**, caption **4** | المكالمات | `found` | 1 | WAProto | [CALL_SIGNALING](./WA_CALL_SIGNALING.md) |
| `sendPaymentMessage` | `Message.sendPaymentMessage` **16** | `C0192D8g` | noteMessage **2**, requestMessageKey **3**, background **4**, transactionData **5**, gift **6** | المدفوعات والتجارة | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `requestPaymentMessage` | `Message.requestPaymentMessage` **22** | `RequestPaymentMessage` | currencyCodeIso4217 **1**, amount1000 **2**, requestFrom **3**, noteMessage **4**, expiryTimestamp **5**, +2 | المدفوعات والتجارة | `found` | 1 | WAProto | [PAYMENTS](./WA_PAYMENTS.md) |
| `declinePaymentRequestMessage` | `Message.declinePaymentRequestMessage` **23** | `C0033D2a` | key **1** | المدفوعات والتجارة | `found` | 1 | WAProto | [PAYMENTS](./WA_PAYMENTS.md) |
| `cancelPaymentRequestMessage` | `Message.cancelPaymentRequestMessage` **24** | `D2Z` | key **1** | المدفوعات والتجارة | `found` | 1 | WAProto | [PAYMENTS](./WA_PAYMENTS.md) |
| `productMessage` | `Message.productMessage` **30** | `ProductMessage` | product **1**, businessOwnerJid **2**, catalog **4**, body **5**, footer **6**, +1 | المدفوعات والتجارة | `found` | 1 | WAProto | - |
| `orderMessage` | `Message.orderMessage` **38** | `DAE` | orderId **1**, thumbnail **2**, itemCount **3**, status **4**, surface **5**, +9 | المدفوعات والتجارة | `found` | 1 | 2.26.49.6 | - |
| `invoiceMessage` | `Message.invoiceMessage` (**41** WAProto) | غير موجود في proto الإصدار 2.27.2.2 | - | المدفوعات والتجارة | `found` (WAProto القديم) / غائب في 2.27.2.2 | 1 | 2.26.36.1 | - |
| `paymentInviteMessage` | `Message.paymentInviteMessage` **44** | `PaymentInviteMessage` | field1 **1**, expiryTimestamp **2**, incentiveEligible **3**, referralId **4**, inviteType **5** | المدفوعات والتجارة | `found` | 1 | 2.26.49.6 | - |
| `paymentReminderMessage` | `Message.paymentReminderMessage` **124** | `PaymentReminderMessage` | reminderId **1**, instanceId **2**, description **3**, frequency **4**, status **5**, +4 | المدفوعات والتجارة | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `splitPaymentMessage` | `Message.splitPaymentMessage` **125** | `SplitPaymentMessage` | splitId **1**, totalAmount **2**, description **3**, requesterJid **4**, participants[] **5**, +2 | المدفوعات والتجارة | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `splitPaymentUpdateMessage` | `Message.splitPaymentUpdateMessage` **128** | `SplitPaymentUpdateMessage` | splitId **1**, participantJid **2** | المدفوعات والتجارة | `found` | 1 | 2.26.49.6 | [PAYMENTS](./WA_PAYMENTS.md) |
| `highlyStructuredMessage` | `Message.highlyStructuredMessage` **14** | `HighlyStructuredMessage` | namespace **1**, elementName **2**, params[] **3**, fallbackLg **4**, fallbackLc **5**, +4 | التفاعلية والقوالب | `found` | 1 | WAProto | - |
| `templateMessage` | `Message.templateMessage` **25** | `TemplateMessage` | format__1 **1**, format__2 **2**, format__5 **5**, contextInfo **3**, hydratedTemplate **4**, +1 | التفاعلية والقوالب | `found` | 1 | 2.26.49.6 | - |
| `templateButtonReplyMessage` | `Message.templateButtonReplyMessage` **29** | `TemplateButtonReplyMessage` | selectedId **1**, selectedDisplayText **2**, contextInfo **3**, selectedIndex **4**, selectedCarouselCardIndex **5** | التفاعلية والقوالب | `found` | 1 | WAProto | - |
| `listMessage` | `Message.listMessage` **36** | `ListMessage` | title **1**, description **2**, buttonText **3**, listType **4**, sections[] **5**, +3 | التفاعلية والقوالب | `found` | 1 | WAProto | - |
| `listResponseMessage` | `Message.listResponseMessage` **39** | `ListResponseMessage` | title **1**, listType **2**, singleSelectReply **3**, contextInfo **4**, description **5** | التفاعلية والقوالب | `found` | 1 | WAProto | - |
| `buttonsMessage` | `Message.buttonsMessage` **42** | `ButtonsMessage` | header__1 **1**, header__2 **2**, header__3 **3**, header__4 **4**, header__5 **5**, +5 | التفاعلية والقوالب | `found` | 1 | 2.26.49.6 | - |
| `buttonsResponseMessage` | `Message.buttonsResponseMessage` **43** | `ButtonsResponseMessage` | selectedButtonId **1**, response__2 **2**, contextInfo **3**, type **4** | التفاعلية والقوالب | `found` | 1 | 2.26.49.6 | - |
| `interactiveMessage` | `Message.interactiveMessage` **45** | `InteractiveMessage` | header **1**, body **2**, footer **3**, interactiveMessage__4 **4**, interactiveMessage__5 **5**, +5 | التفاعلية والقوالب | `found` | 1 | 2.26.49.6 | - |
| `interactiveResponseMessage` | `Message.interactiveResponseMessage` **48** | `InteractiveResponseMessage` | body **1**, interactiveResponseMessage__2 **2**, contextInfo **15** | التفاعلية والقوالب | `found` | 1 | 2.26.49.6 | - |
| `conditionalRevealMessage` | `Message.conditionalRevealMessage` **120** | `ConditionalRevealMessage` | encPayload **1**, encIv **2**, conditionalRevealMessageType **3**, revealKeyId **4** | التفاعلية والقوالب | `found` | 1 | 2.26.49.6 | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `statusMentionMessage` | `Message.statusMentionMessage` **87** | `FutureProofMessage` | message_ **1** | الحالة | `found` | 1 | WAProto | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `groupStatusMentionMessage` | `Message.groupStatusMentionMessage` **92** | `FutureProofMessage` | message_ **1** | الحالة | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusAddYours` | `Message.statusAddYours` (**95** WAProto) | غير موجود في proto الإصدار 2.27.2.2 | - | الحالة | `found` (WAProto القديم) / غائب في 2.27.2.2 | 1 | 2.26.36.1 | - |
| `groupStatusMessage` | `Message.groupStatusMessage` **96** | `FutureProofMessage` | message_ **1** | الحالة | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusNotificationMessage` | `Message.statusNotificationMessage` **98** | `StatusNotificationMessage` | responseMessageKey **1**, originalMessageKey **2**, type **3** | الحالة | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `groupStatusMessageV2` | `Message.groupStatusMessageV2` **103** | `FutureProofMessage` | message_ **1** | الحالة | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusQuestionAnswerMessage` | `Message.statusQuestionAnswerMessage` **105** | `D5F` | key **1**, text **2** | الحالة | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusQuotedMessage` | `Message.statusQuotedMessage` **109** | `StatusQuotedMessage` | field1 **1**, text **2**, thumbnail **3**, originalStatusId **4** | الحالة | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusStickerInteractionMessage` | `Message.statusStickerInteractionMessage` **110** | `StatusStickerInteractionMessage` | key **1**, stickerKey **2**, type **3** | الحالة | `found` | 1 | 2.26.49.6 | [BROADCAST_LISTS](./WA_BROADCAST_LISTS.md) |
| `statusLinkPreviewMetadata` | `Message.statusLinkPreviewMetadata` **130** | `C0053D2u` | field1 **1** | الحالة | `found` | 1 | 2.26.49.6 | - |
| `newsletterAdminInviteMessage` | `Message.newsletterAdminInviteMessage` **78** | `NewsletterAdminInviteMessage` | newsletterJid **1**, newsletterName **2**, jpegThumbnail **3**, caption **4**, inviteExpiration **5**, +1 | النشرات والقنوات | `found` | 1 | WAProto | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterFollowerInviteMessage` | `Message.newsletterFollowerInviteMessage` **108** | `NewsletterFollowerInviteMessage` | newsletterJid **1**, newsletterName **2**, jpegThumbnail **3**, caption **4**, contextInfo **5** | النشرات والقنوات | `found` | 1 | 2.26.49.6 | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterFollowerInviteMessageV2` | `Message.newsletterFollowerInviteMessageV2` **113** | `NewsletterFollowerInviteMessage` | newsletterJid **1**, newsletterName **2**, jpegThumbnail **3**, caption **4**, contextInfo **5** | النشرات والقنوات | `found` | 1 | 2.26.49.6 | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterAdminProfileMessage` | `Message.newsletterAdminProfileMessage` **116** | `FutureProofMessage` | message_ **1** | النشرات والقنوات | `found` | 1 | 2.26.49.6 | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `newsletterAdminProfileStatusMessage` | `Message.newsletterAdminProfileStatusMessage` **126** | `FutureProofMessage` | message_ **1** | النشرات والقنوات | `found` | 1 | 2.26.49.6 | - |
| `newsletterScheduledMessage` | `Message.newsletterScheduledMessage` **132** | `FutureProofMessage` | message_ **1** | النشرات والقنوات | `found` | 1 | WAProto | [CHANNELS_NEWSLETTERS](./WA_CHANNELS_NEWSLETTERS.md) |
| `botInvokeMessage` | `Message.botInvokeMessage` **67** | `FutureProofMessage` | message_ **1** | البوتات والذكاء الاصطناعي | `found` | 1 | WAProto | [META_AI](./WA_META_AI.md), [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `richResponseMessage` | `Message.richResponseMessage` **97** | `C7wZ` | field1 **1**, submessages[] **2**, unifiedResponse **3**, contextInfo **4**, originalRecipientMetadata **5** | البوتات والذكاء الاصطناعي | `found` + `tested` (15 من 63 استخداماً، عرض، 2.26.34.4) | 63 | 2.27.2.2 | [META_AI](./WA_META_AI.md) |
| `botTaskMessage` | `Message.botTaskMessage` **100** | `FutureProofMessage` | message_ **1** | البوتات والذكاء الاصطناعي | `found` | 1 | 2.26.49.6 | [META_AI](./WA_META_AI.md) |
| `botForwardedMessage` | `Message.botForwardedMessage` **104** | `FutureProofMessage` | message_ **1** | البوتات والذكاء الاصطناعي | `found` | 1 | 2.26.49.6 | [META_AI](./WA_META_AI.md) |
| `botPlatformRegistrationSuccessMessage` | `Message.botPlatformRegistrationSuccessMessage` **131** | `FutureProofMessage` | message_ **1** | البوتات والذكاء الاصطناعي | `found` | 1 | WAProto | - |
| `chat` | `Message.chat` **11** | `Chat` | displayName **1**, id **2** | المجموعات والسجل | `found` | 1 | WAProto | - |
| `groupInviteMessage` | `Message.groupInviteMessage` **28** | `GroupInviteMessage` | groupJid **1**, inviteCode **2**, inviteExpiration **3**, groupName **4**, jpegThumbnail **5**, +3 | المجموعات والسجل | `found` | 1 | WAProto | [GROUPS_AND_COMMUNITIES](./WA_GROUPS_AND_COMMUNITIES.md) |
| `groupMentionedMessage` | `Message.groupMentionedMessage` **62** | `FutureProofMessage` | message_ **1** | المجموعات والسجل | `found` | 1 | WAProto | - |
| `messageHistoryBundle` | `Message.messageHistoryBundle` **70** | `MessageHistoryBundle` | mimetype **1**, fileSha256 **2**, mediaKey **3**, fileEncSha256 **4**, directPath **5**, +3 | المجموعات والسجل | `found` | 1 | WAProto | [GROUP_HISTORY](./WA_GROUP_HISTORY.md) |
| `associatedChildMessage` | `Message.associatedChildMessage` **91** | `FutureProofMessage` | message_ **1** | المجموعات والسجل | `found` | 1 | 2.26.49.6 | - |
| `limitSharingMessage` | `Message.limitSharingMessage` **99** | `FutureProofMessage` | message_ **1** | المجموعات والسجل | `found` | 1 | 2.26.49.6 | - |
| `messageHistoryNotice` | `Message.messageHistoryNotice` **102** | `MessageHistoryNotice` | contextInfo **1**, messageHistoryMetadata **2**, botHistoryShareSyncMetadata **3** | المجموعات والسجل | `found` | 1 | 2.26.49.6 | [GROUP_HISTORY](./WA_GROUP_HISTORY.md) |
| `acp2SettingMessage` | `Message.acp2SettingMessage` **133** | `FutureProofMessage` | message_ **1** | المجموعات والسجل | `found` | 1 | 2.26.49.6 | - |
| `deviceSentMessage` | `Message.deviceSentMessage` **31** | `DeviceSentMessage` | destinationJid **1**, message_ **2**, phash **3** | الأغلفة والظهور | `found` | 1 | WAProto | - |
| `viewOnceMessage` | `Message.viewOnceMessage` **37** | `FutureProofMessage` | message_ **1** | الأغلفة والظهور | `found` | 1 | WAProto | [VIEW_ONCE](./WA_VIEW_ONCE.md), [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md) |
| `ephemeralMessage` | `Message.ephemeralMessage` **40** | `FutureProofMessage` | message_ **1** | الأغلفة والظهور | `found` | 1 | 2.26.49.6 | [VIEW_ONCE](./WA_VIEW_ONCE.md) |
| `viewOnceMessageV2` | `Message.viewOnceMessageV2` **55** | `FutureProofMessage` | message_ **1** | الأغلفة والظهور | `found` | 1 | 2.26.49.6 | [VIEW_ONCE](./WA_VIEW_ONCE.md), [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md) |
| `viewOnceMessageV2Extension` | `Message.viewOnceMessageV2Extension` **59** | `FutureProofMessage` | message_ **1** | الأغلفة والظهور | `found` | 1 | WAProto | [VIEW_ONCE](./WA_VIEW_ONCE.md), [MEDIA_UPLOAD](./WA_MEDIA_UPLOAD.md) |
| `placeholderMessage` | `Message.placeholderMessage` **80** | `C0048D2p` | field1 **1** | الأغلفة والظهور | `found` | 2 | 2.26.49.6 | - |
| `senderKeyDistributionMessage` | `Message.senderKeyDistributionMessage` **2** | `SenderKeyDistributionMessage` | groupId **1**, axolotlSenderKeyDistributionMessage **2** | توزيع المفاتيح والبروتوكول | `found` | 1 | WAProto | - |
| `protocolMessage` | `Message.protocolMessage` **12** | `C0259DAy` | key **1**, type **2**, ephemeralExpiration **4**, ephemeralSettingTimestamp **5**, historySyncNotification **6**, +36 | توزيع المفاتيح والبروتوكول | `found` | 8 | 2.26.49.6 | [META_AI](./WA_META_AI.md), [INTEROP](./WA_INTEROP.md) |
| `fastRatchetKeySenderKeyDistributionMessage` | `Message.fastRatchetKeySenderKeyDistributionMessage` **15** | `SenderKeyDistributionMessage` | groupId **1**, axolotlSenderKeyDistributionMessage **2** | توزيع المفاتيح والبروتوكول | `found` | 1 | WAProto | - |
| `messageContextInfo` | `Message.messageContextInfo` **35** | `C0258DAx` | deviceListMetadata **1**, deviceListMetadataVersion **2**, messageSecret **3**, paddingBytes **4**, messageAddOnDurationInSecs **5**, +17 | توزيع المفاتيح والبروتوكول | `found` | 1 | 2.27.2.2 | [META_AI](./WA_META_AI.md), [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md) |
| `secretEncryptedMessage` | `Message.secretEncryptedMessage` **82** | `D84` | targetMessageKey **1**, encPayload **2**, encIv **3**, secretEncType **4** | توزيع المفاتيح والبروتوكول | `found` | 1 | 2.26.49.6 | [MESSAGE_SECRETS](./WA_MESSAGE_SECRETS.md), [POLLS](./WA_POLLS.md) |
| `groupRootKeyShare` | `Message.groupRootKeyShare` **123** | `C0028D1v` | keys[] **1** | توزيع المفاتيح والبروتوكول | `found` | 1 | 2.26.49.6 | - |
| `rootSecretDistributeMessage` | `Message.rootSecretDistributeMessage` **127** | `RootSecretDistributeMessage` | chatJid **1** | توزيع المفاتيح والبروتوكول | `found` | 1 | 2.26.49.6 | - |

أحجام المجموعات:

| المجموعة | الرسائل |
|-------|----------|
| نصوص ووسائط | 11 |
| الموقع وجهات الاتصال | 6 |
| الملصقات | 4 |
| التفاعلات والتعليقات والتعديلات والتثبيت | 7 |
| الاستطلاعات والأسئلة | 14 |
| الفعاليات | 4 |
| المكالمات | 5 |
| المدفوعات والتجارة | 11 |
| التفاعلية والقوالب | 10 |
| الحالة | 10 |
| النشرات والقنوات | 6 |
| البوتات والذكاء الاصطناعي | 5 |
| المجموعات والسجل | 8 |
| الأغلفة والظهور | 6 |
| توزيع المفاتيح والبروتوكول | 7 |

---

## 4. الأنواع المشتركة والأغلفة

تعيد عدة حقول من `Message` استخدام نوع proto واحد، فتتطابق حقولها الرئيسية ويكون المميِّز هو رقم الحقل وحده (`found`، 2.27.2.2):

| نوع proto | الحقول التي تستخدمه | الأسماء المفهرسة |
|------------|-----------------|------------------|
| `FutureProofMessage` | 28 | `viewOnceMessage`, `ephemeralMessage`, `documentWithCaptionMessage`, `viewOnceMessageV2`, `editedMessage`, `viewOnceMessageV2Extension`, `groupMentionedMessage`, `botInvokeMessage`, `lottieStickerMessage`, `eventCoverImage`, `statusMentionMessage`, `pollCreationOptionImageMessage`, `associatedChildMessage`, `groupStatusMentionMessage`, `pollCreationMessageV4`, `groupStatusMessage`, `limitSharingMessage`, `botTaskMessage`, `questionMessage`, `groupStatusMessageV2`, `botForwardedMessage`, `questionReplyMessage`, `newsletterAdminProfileMessage`, `spoilerMessage`, `newsletterAdminProfileStatusMessage`, `botPlatformRegistrationSuccessMessage`, `newsletterScheduledMessage`, `acp2SettingMessage` |
| `DA3` | 5 | `pollCreationMessage`, `pollCreationMessageV2`, `pollCreationMessageV3`, `pollCreationMessageV5`, `pollCreationMessageV6` |
| `PollResultSnapshotMessage` | 2 | `pollResultSnapshotMessage`, `pollResultSnapshotMessageV3` |
| `C0239DAb` | 2 | `videoMessage`, `ptvMessage` |
| `NewsletterFollowerInviteMessage` | 2 | `newsletterFollowerInviteMessage`, `newsletterFollowerInviteMessageV2` |
| `SenderKeyDistributionMessage` | 2 | `senderKeyDistributionMessage`, `fastRatchetKeySenderKeyDistributionMessage` |

`FutureProofMessage` (`message_` **1** كما استُخرج؛ و`Message` متداخل بحسب info.md الخاص بكل رسالة في research archive) هو الغلاف المستخدم في 31 من حقول 2.27.2.2 البالغة 119: وبالنسبة لها يوثّق الفهرس *الموضع* (رقم الحقل)، بينما دلالات الحمولة موجودة في `Message` الداخلي. تظهر الحاوية `Message` أيضاً في نسختين مختصرتين في 2.27.2.2 (`D79` (3 حقول)، `C0224D9m` (9 حقول)؛ `found`، بنفس أرقام الحاوية الكاملة للحقول المشتركة)؛ ولم يُتتبَّع الغرض من استخدامهما هنا (`unknown`).

---

## 5. حقول 2.27.2.2 غير الموجودة في الفهرس

تعلن `Message` عن 8 حقول ليس لها مدخل `Messages/<name>/` في research archive (`found`، الحقل والنوع فقط؛ والغرض من كل منها `unknown` ما لم يكن الاسم واضحاً بذاته، وهذا `inferred`):

| الحقل | الرقم | نوع proto (2.27.2.2) | في Business 2.27.2.2 |
|-------|--------|-----------------------|----------------------|
| `audioStickerMessage` | **134** | `FutureProofMessage` | نعم |
| `instantImageMessage` | **135** | `DAZ` | نعم |
| `botGroupParticipantMessage` | **137** | `FutureProofMessage` | نعم |
| `requestLocationUpdateMessage` | **138** | `D72` | نعم |
| `vpcRequestMessage` | **139** | `PW9` | نعم |
| `instantVideoMessage` | **140** | `C0239DAb` | نعم |
| `paymentDetailsMessage` | **141** | `C0213D9b` | نعم |
| `audioStickerPackMessage` | **142** | `FutureProofMessage` | نعم |

تطابق Business (`C0175CTq` مقابل `C0260DAz`): 0 حقل في Business فقط (لا شيء)؛ 0 في المستهلك فقط (لا شيء)؛ حقول بنفس الاسم ورقم مختلف: 0 (`found`).

---

## 6. مفهرسة لكنها غائبة عن 2.27.2.2

تأتي مدخلات research archive هذه من نص WAProto القديم (`WAProto.proto` في المستودع الشقيق baron-baileys-v2، كما يُستشهد به في كل info.md). رقم حقلها **غير معلن** في `Message` الخاص بـ2.27.2.2 (`found`، غائب في المستهلك وBusiness معاً) ولا يُعلن أي من الثلاثة في proto الإصدار 2.26.49.6 أيضاً (research archive `Tools/proto-extractor/research/2.26.49.6/`، grep، `found`). أما هل شحنت إصدارات أقدم هذه الحقول أو أن نص WAProto القديم حمل حقولاً خاصة بالخادم فقط فهو `unknown`.

| الاسم | رقم WAProto | نوع research archive | ملاحظة |
|------|----------------|------------|------|
| `invoiceMessage` | 41 | InvoiceMessage | حامل note/token/attachmentType |
| `statusAddYours` | 95 | FutureProofMessage | الاسم يطابق `STATUS_ADD_YOURS` من `StatusNotificationType` (ربط `inferred`) |
| `stickerSyncRmrMessage` | 47 | StickerSyncRMRMessage | لم يُثبَّت معنى اختصار `RMR` في research archive |

---

## 7. ملاحظات / حدود

- تحليل ساكن فقط. لم يُرسل شيء من هذا الفهرس إلى خادم WhatsApp حي ولم يُستقبل منه؛ ولم تُعترض أي حركة مرور. مستوى `tested` الوحيد في research archive هو عرض أمثلة `richResponseMessage` على جهاز في 2.26.34.4، وليس قبول الخادم.
- قرأ المولِّد أرقام الحقول والأنواع والحقول الرئيسية من استخراج proto الإصدار 2.27.2.2 بتاريخ 2026-12-31. نص info.md الخاص بكل رسالة (العرض، القيود، مسار الإرسال) **لم** يُعاد التحقق منه لـ2.27.2.2: مدخلان فقط (`richResponseMessage` و`extendedTextMessage`) يحملان قسم مقارنة 2.27.2.2 في research archive؛ أما الباقي فموسوم بأحدث إصدار يذكره (عمود Archive ver.).
- 0 فروقات في أرقام الحقول بين schema.json/info.md في research archive وproto الإصدار 2.27.2.2 (أرقام research archive تتفق مع proto الإصدار 2.27.2.2 لكل حقل موجود).
- تعرض الحقول الرئيسية نوع proto الإصدار 2.27.2.2، وقد يكون نما أو تقلص مقارنة بـschema.json في research archive (مثلاً فقدت `extendedTextMessage` الحقل `endCardTiles` **36** في 2.26.49.6 بحسب info.md الخاص بها، `found`). لا تُسرد قيم enum هنا؛ اقرأ `Messages/<name>/schema.json`.
- الأنواع التي لم تُستعد أسماء حقولها تظهر كـ`fieldN`؛ والأنواع التي لا كتلة لها في الاستخراج تعرض `type not extracted`، والقيم البسيطة تعرض `scalar`.
- عمود Group تعيين تحريري وليس خاصية بروتوكول. وعمود Docs مطابقة نصية (الاسم مذكور مرتين على الأقل)، وليس إقراراً بأن التقرير يوثّق الرسالة بالكامل.
- من يحق له إرسال كل رسالة، وهل يمرّرها الخادم دون تغيير، وهل تعرضها العملاء الحالية: كلها `unknown` لكل صف ما لم يسجل info.md الخاص بالرسالة اختباراً.
- تُخفي أغلفة `FutureProofMessage` نوع الحمولة الداخلية؛ ولا يحدد الفهرس أي حقول `Message` قد تظهر داخل غلاف معيّن (`unknown`).
- معرّفات الفئات المبهمة (`C0260DAz` و`C0175CTq` ومعرّفات الأنواع أعلاه) صالحة لـ2.27.2.2 فقط؛ وتتبدل في كل بناء.
- أعد التوليد عبر `python3 Tools/docs-export/gen_message_catalog.py` في مستودع research archive بعد تغيّر `Tools/proto-extractor/research/<version>/` أو `Messages/`.

### 7.1 بنود غير معروفة / غير متحقَّق منها

| البند | الحالة |
|------|--------|
| الغرض من حقول `Message` الـ8 غير المفهرسة (القسم 5) | `unknown` |
| أصل الحقول الثلاثة المفهرسة لكن الغائبة (القسم 6) | `unknown` |
| استخدام نسخَتي `Message` المختصرتين `D79` (3 حقول)، `C0224D9m` (9 حقول) | `unknown` |
| أنواع الحمولة الداخلية المسموحة لكل غلاف `FutureProofMessage` | `unknown` |
| قواعد قبول/تمرير الخادم لكل رسالة | `unknown` (لا اختبار حي) |
| نص عرض info.md لكل رسالة أُعيد فحصه على 2.27.2.2 | لم يُعاد التحقق إلا لمدخلين |
| قوائم قيم enum للأنواع المتداخلة | لم تُعاد قراءتها لـ2.27.2.2 |
| سلوك Business فقط للرسائل الموجودة في البنائين | لم يُعاد التحقق منه |

