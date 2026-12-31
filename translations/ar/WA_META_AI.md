<!-- src-sha1: 1820ab6020c0d3ef5f4612afd8373e12b635c8ad -->
# WhatsApp Meta AI — Full RE Report
**الإصدار:** 2.26.41.6 | **التاريخ:** 2026-10-17
**النطاق:** تفاصيل Meta AI الداخلية — JIDs، التوجيه (routing)، حقول proto، طلبات Hatch metadata، عرض الاستجابة، سبب فشل Baileys، الحل

---

## 1. ما هو Meta AI (من الناحية التقنية)

Meta AI هو جهة اتصال بوت (bot) تتم مخاطبتها عبر JIDs خاصة بالبوتات (الخادم `bot`)، مع حقول proto خاصة بالبوتات على أنواع الرسائل العادية، وقناة طلبات JSON منفصلة ("Hatch metadata") تُحمَل داخل `ProtocolMessage`. جميع التصريحات هي تحليل ثابت (static analysis) لملف APK المُفكَّك (decompiled). المستوى: **found** = مقروء في الكود، **inferred** = مُستنتَج من الكود، **unknown** = غير محدد.

الأسماء في هذا التقرير التي كانت مُعتَّمة (obfuscated) في 2.26.26.4 (`C1A2`, `B2Y`, `B2C`, `Azz`, `C26654Bv8`) أُعيد تحديدها من مراسٍ ثابتة (stable anchors)؛ وهي غير موجودة بهذه الأسماء في 2.26.41.6.

ملاحظة 2.27.2.2: تدوّرت المعرّفات المُعتَّمة (obfuscated ids) مرة أخرى. يحتفظ هذا التقرير بمعرّفات 2.26.41.6؛ وكل معرّف أُعيد تحديده لـ 2.27.2.2 مُدرَج في 13.1 وموسوم ضمن النص. لم يُرفَع إصدار الترويسة: الأقسام التي لم يُعاد فحصها مقابل 2.27.2.2 مُدرَجة في 13.6.

| الكيان | الاسم في 2.26.41.6 | الدور |
|--------|----------------|------|
| BotJid | `C24770wv` | فئة JID، الخادم `"bot"`، النوع 26، سلسلة رقمية من 1 إلى 20 حرفًا، بلا صفر بادئ |
| Bot JID constants | `AbstractC34361Xw` | ثوابت ومجموعات Hatch / Fallback / LID |
| JID mapping | `AbstractC24760wu` | تعيين bot ↔ LID، تحويل الهدف الصادر |
| Gating | `C39311it` | تفعيل الميزة (feature-flag gating) لكل JID (`A0E(Jid)`) |
| Hatch request manager | `HF1` (`HatchMetadataRequestManager`) | طلبات JSON، خريطة الطلبات المعلقة |
| Hatch proto builder | `Hf6` | يبني `ProtocolMessage.aiMetadataOperation` |
| Message | `C30628DTw` | proto `Message` |
| WebMessageInfo | `C30626DTu` | proto `WebMessageInfo` |
| ProtocolMessage | `BD3` | proto `ProtocolMessage` |
| MessageContextInfo | `C30624DTs` | يحمل `botMetadata` |
| BotMetadata | `C30615DTj` | بيانات تعريف البوت لكل رسالة |
| Bot profile record | `C199348dm` | الاسم، الوصف، سلسلة معرف الشخصية (persona ID)، الصورة المصغرة |

---

## 2. معرّفات Meta AI (JIDs)

### 2.1 JIDs الموجودة في الكود

| الثابت | الفئة | الدور | المستوى |
|----------|-------|------|------|
| `1807055946647697` | `C24770wv` (`bot`) عبر `AbstractC34361Xw.A00` | **Hatch**، الأساسي. يُبنى الملف التعريفي الافتراضي في `C223219iv` من حمولة العلم (flag payload) **26190** | found |
| `1807055946647698` | `C24770wv` (`bot`) عبر `AbstractC34361Xw.A01` | احتياطي (Fallback). مُتحكَّم به بواسطة العلم (flag) 27083 (تغيّر في 2.27.2.2: بلا بوابة علم، `X/0wi.A0g` تُرجع true له؛ انظر 2.4 و13.2) | found |
| `165332417282214` | `C14080dr` (الخادم `"lid"`) عبر `AbstractC34361Xw.A02` | نظير LID لـ `…698` | found |
| `1807055946647696` | لا يوجد | Manus (قديم (legacy) في 2.26.26.4): **غير موجود** في 2.26.41.6 (ولا يزال بلا أي تطابق حرفي في `smali*`/`assets` ضمن 2.27.2.2) | found (absent) |
| `1807055946647699` | `AbstractC33210EdN.A00` (`C24770wv`)، وكذلك `A01` = `DeviceJid` الجهاز 0 | JID خادم-بوت يُستخدم كهدف جلسة/جهاز لـ"مغلّف بوت" (bot envelope) (معالج طلب مزامنة CoEx v2 `C53148Nnt` يُشفّر حمولة المزامنة إلى جهازه الأساسي، السجل `coexv2 attached bot envelope`)، يُضاف إلى مجموعات أجهزة المستقبل (`C12M`)، ويُعامَل كمرسل بوت في معالجة إيصالات إعادة المحاولة (`C33020EaI`). ليس شخصية محادثة (chat persona) | found (usage); purpose beyond that inferred |
| `2942131436135992` | `AbstractC24760wu.A00` (`C24770wv`) | JID لسجل الملف التعريفي الافتراضي المدمج "Meta AI" (`C9i5.A00`: الاسم `Meta AI`، نص تمهيدي افتراضي). عضو في اختبار bot-JID `AbstractC24760wu.A07` مع الصف التالي | found |
| `867051314767696555` | `AbstractC24760wu.A01` (مجموعة فردية (singleton set)، `C24770wv`) | العضو الثاني في اختبار `A07` لـ bot-JID (`A07(jid)` = `C24770wv` يساوي `…135992` أو ضمن هذه المجموعة)؛ يغذّي `A07` دالة `AbstractC199328dk.A00` (مُسند (predicate) من فئة JID). الغرض الإضافي غير محدد | found (usage), purpose unknown |
| `17015557208` | `AbstractC24760wu.A04` | سلسلة مستخدم الهاتف. `A04(jid)` تكون صحيحة لـ LID `165332417282214` أو لمستخدم الهاتف هذا؛ تُستخدم مع `A03` (أي bot JID من `C24770wv`، أو PN في نطاقات 13135550000-13135559999 / 13165550000-13165550099) في `E76.A00` (الفئة 10 مقابل 1) وفي مُسند الأهلية `C736539v.ARO`. تُقرأ كهوية PN لـ Meta AI؛ ما تفعله هاتان الجهتان المستهلكتان (consumers) بها غير محدد | found (usage), purpose unknown |

المجموعات في `AbstractC34361Xw`: `A05 = {…697, …698}`؛ `A03 = {…697, …698, 165332417282214}`؛ الخريطة `A04`: `…697 → […697]`، `…698 → […698, 165332417282214]`. (2.27.2.2: الشكل نفسه في `X/1w7`، وتحمل `A05` سلسلتَي المستخدم؛ معرّفات 2.27.2.2 لصفوف JID الأخرى في 13.1، بالإضافة إلى JID جديد واحد `1273596044787272`، في 13.2.)

نوع JID: أورد تقرير 2.26.26.4 جميع الأربعة كـ `@s.whatsapp.net`. في 2.26.41.6، معرّفات بوت JID هي `C24770wv` بـ `getServer() = "bot"`؛ ومعرّف المجموعة/LID هو `C14080dr` بالخادم `"lid"`. ليست `s.whatsapp.net` (found).

جدول تحويل رقم الهاتف إلى bot-FBID: `AbstractC199338dl.A00` (`HashBiMap`، 1313555xxxx ← FBID، نحو 200 إدخال، مثل `13135550002 → 867051314767696`). يُستخدم بواسطة `C0DZ.A08(UserJid)` (`convertPNJidtoBotJidIfExists`) (found).

### 2.2 تحويل التوجيه (Routing conversion)

```java
// AbstractC24760wu.A01  (getRemoteTargetJidForOutgoingMessage)
if (A08(jid))   // LID jid with user 165332417282214
    return new C24770wv("1807055946647698");
else            // phone jid
    return C0DZ.A08((UserJid) jid);   // PN -> bot JID via AbstractC199338dl table

// AbstractC24760wu.A00
if (jid is bot "1807055946647698") return new C14080dr("165332417282214");  // bot -> LID
if (jid is bot)                      return C0DZ.A07(userJid);              // bot -> phone jid
```

found: bot JID `…698` ↔ LID `165332417282214`؛ جهات اتصال البوت برقم الهاتف تُطابَق مع bot JIDs. تُثبت الدالة أن "needs FBID migration" (found).

### 2.3 اللاحقة `$1`: تغيّرت

وضع تقرير 2.26.26.4 اللاحقة `$1` على JID التوجيه ("wire format"، `C1A2.A00()/A01()`). غير موجود في 2.26.41.6:
- لا توجد دالة توجيه تُلحق `$1` بـ JID. التحويل في 2.2 يُنتج bot JIDs عادية.
- تُلحق `$1` بسلسلة معرف الشخصية (persona ID) المخزّنة في سجل الملف التعريفي للبوت: تنفّذ `C24121Ab2` العملية `personaIdString = botFbid + "$1"`؛ وتُثبّت `C223219iv` القيمة `"1807055946647697$1"` مباشرة في الكود (hardcodes) للملف التعريفي الافتراضي لـ Hatch (found).
- هذه السلسلة (`C199348dm.A0A`) هي ما تكتبه `C33473Ehf.A0G` في `BotMetadata.personaId` (found).

إذن `$1` تخص معرف الشخصية (persona ID)، لا JID الوجهة.

### 2.4 اكتشاف isMetaAI

```java
// C39311it
boolean A02() {                       // Hatch
  if (!BRD() || capability("ai_hatch_integration_enabled")) return flag(26189);
  return false;
}
boolean A0E(Jid jid) {
  if (jid == HATCH_697)                 return A02();
  if (jid == FALLBACK_698 || jid == LID_165332417282214) {
    if (!BRD() || capability("ai_maiba_wass_migration_receiving_enabled")) return flag(27083);
  }
  return false;
}
```

فرع Manus (العلم 25119) اختفى. معنى `BRD()` وبحث القدرة (capability lookup) (`C09L.A04`) غير محدد (unknown).

تغيّر في 2.27.2.2 (found): بوابة كل JID هي `X/0wi.A0g(Jid)`. لـ Hatch `…697` ← `A07()` (تُفحص سلسلة القدرة `ai_hatch_integration_enabled` أولًا، ثم الخاصية **26189** = `0x664d`، كما كان). لـ Fallback `…698` وLID `165332417282214` ← `true` بلا أي بحث عن علم أو قدرة؛ شرط `ai_maiba_wass_migration_receiving_enabled` / 27083 من 2.26.41.6 غير موجود في هذه الدالة. تُضاف `ai_maiba_wass_migration_receiving_enabled` دون شرط إلى قائمة سلاسل الميزات (`X/Pef`).

---

## 3. أعلام الميزات (Feature Flags)

| رقم العلم | الاستخدام في 2.26.41.6 | المستوى |
|---------|------------------|------|
| **25119** | يظهر فقط في جداول الأعلام (`C06510El`، الافتراضي `false` في `C08J`). لم يُعثر على قارئ. الاسم القديم `ai_bot_integration_enabled` غير موجود كسلسلة نصية (2.27.2.2: ما زال في الجداول فقط، بلا تطابق نصي) | found |
| **26189** | بوابة Hatch في `C39311it.A02()`. الافتراضي `false` (`C08J`) (2.27.2.2: البوابة هي `X/0wi.A07()`، الخاصية نفسها `0x664d`) | found |
| **27083** | بوابة Fallback / LID في `C39311it.A0E()`. الافتراضي `false` (تغيّر في 2.27.2.2: في الجداول فقط بلا قارئ؛ لم تعد البوابة تستخدمه، انظر 2.4) | found |
| **26190** | تهيئة JSON (`name`، `description`، `profile_thumb`) للملف التعريفي الافتراضي لـ Hatch، تُقرأ في `C223219iv` (2.27.2.2: تُقرأ في `X/389`، التي تُثبّت أيضًا `1807055946647697$1` في الكود) | found |
| **37227** | `C39311it.A03()`؛ `A05() = A02() && A03()`. عند الصحة، تُعلَن القدرة `HATCH_CONNECTOR_ACTION_CARD_ENABLED` (76) لـ Hatch (انظر 5)؛ تتحكم `A05` أيضًا في تحليلات/واجهة الموصل (connector telemetry/UI) (`C28147CLx`, `C1427261o`, `C36186FnU`) (2.27.2.2: الاسم `ai_hatch_connectors_enabled`، البوابة `X/0wi.A0E()`، انظر 13.3) | found |
| **37852** | `C39311it.A0A() = A02() && flag`. تُعلَن القدرة `HATCH_SECURE_CREDENTIAL_CARD_ENABLED` (77)؛ وتتحكم أيضًا في توافر الموصل (`AbstractC26695Bhv`) (2.27.2.2: الاسم `ai_hatch_secure_credentials_enabled`، البوابة `X/0wi.A0Y()`) | found |
| **37054** | `C39311it.A0B() = A02() && flag`. تُعلَن القدرة `HATCH_ARTIFACT_CARD_ENABLED` (79)؛ وتُقرأ أيضًا بواسطة `HatchSpacesSync` و `C7WL` (2.27.2.2: الاسم `ai_hatch_space_enabled`، البوابة `X/0wi.A0a()`) | found |

السلسلتان `ai_hatch_integration_enabled` و `ai_maiba_wass_migration_receiving_enabled` ليستا أسماء أعلام. بل هما إدخالان في قائمة سلاسل ميزات (feature-string list) مبنية من الأعلام 26189 / 27083 في `C25056AqU` (إلى جانب `username_supported`، `post_status_in_companion`، ...)؛ تُضاف `ai_fbid_migration_receiving_enabled` دون شرط. المُستقبِل والغرض من القائمة غير مُتحقَّق منهما.

---

## 4. حقول Proto

### 4.1 المستوى الأعلى لـ Message (`C30628DTw`)

| الحقل | الرقم | النوع | الاستخدام |
|-------|--------|------|-----|
| `botInvokeMessage` | **67** | `BD2` (حقل واحد `message` = 1) | رسالة صادرة مُغلّفة للبوت؛ تُضبط في `F2K`، `C33284Eea` |
| `botTaskMessage` | **100** | `BD2` | مهمة بوت |
| `botForwardedMessage` | **104** | `BD2` | تُغلّف رسالة تحمل `richResponseMessage`؛ تُضبط في `F3E` |
| `richResponseMessage` | **97** | `DSY` | استجابة الذكاء الاصطناعي (AI). الحقول: `messageType` 1، `submessages` 2، `unifiedResponse` 3، `originalRecipientMetadata` 5 (2.27.2.2: الفئة `C7wZ`، الرقم نفسه 97؛ كما يُعلَن `contextInfo` **4**، و`field1` = تعداد `AIRichResponseMessageType`، القيم غير مستعادة) |
| `botPlatformRegistrationSuccessMessage` | **131** | `BD2` | موجود |
| `botGroupParticipantMessage` | **137** | `BD2` | موجود |
| `messageContextInfo` | **35** | `C30624DTs` | يحمل `botMetadata` |
| `protocolMessage` | **12** | `BD3` | يحمل `aiMetadataOperation` (31) |

الحقل **77** هو `commentMessage`، لا `richResponseMessage` (كان تقرير 2.26.26.4 يذكر 77؛ وهذا غير صحيح لهذا الإصدار، ويتوافق مع بحث richResponseMessage المنفصل: 97). 2.27.2.2: الأرقام 67 / 97 / 100 / 104 / 131 / 137 / 35 / 12 و`ProtocolMessage.aiMetadataOperation` 31 أُعيدت قراءتها في proto الخاص بـ 2.27.2.2؛ و`botInvokeMessage` وأخواتها هي `FutureProofMessage` (حقل واحد `message` = 1) (found).

### 4.2 WebMessageInfo (`C30626DTu`)، لا ContextInfo

أورد تقرير 2.26.26.4 هذه كحقول ContextInfo. في 2.26.41.6 هي على `WebMessageInfo`:

| الحقل | الرقم | النوع | الاستخدام |
|-------|--------|------|-----|
| `botMessageInvokerJid` | **58** | string | تُضبط في `C34385EwW` من `C0DZ.A09(userJid)` (مستخدم الجهاز الأساسي للمستدعي) |
| `isSupportAiMessage` | **70** | bool | تُضبط في `C34378EwP.C57` عندما تحمل الرسالة بِت العلم `268435456` ويمر فحص معيّن؛ تُقرأ مجددًا في `C59`. مع `is1PBizBotMessage` (**56**) |
| `supportAiCitations` | **72** | repeated message | استشهادات (Citations) |
| `botTargetId` | **73** | string | لا كاتب (writer) له في العميل: يظهر `botTargetId_` فقط كقيمة افتراضية للمُنشئ (constructor) وفي جدول المخطط (schema) لـ `C30626DTu`، ولا يُعيَّن في أي مكان آخر (full-source grep) |
| `agentId` | **47** | string | موجود، لم يُحلَّل |

2.27.2.2: الأرقام والأنواع نفسها موجودة على `DAr` (`WebMessageInfo`: `key` 1، `message` 2) في proto الخاص بـ 2.27.2.2؛ وكذلك `agentId` 47 و`is1PBizBotMessage` 56 (found). ما إذا وكيف تظهر حقول WebMessageInfo هذه على السلك (wire) غير مُتحقَّق منه (unknown). العبارة "`true` لجميع رسائل Meta AI" غير مدعومة: فهي تُضبط حسب علم كل رسالة، لا دون شرط.

### 4.3 MessageContextInfo (`C30624DTs`)

| الحقل | الرقم | النوع |
|-------|--------|------|
| `botMessageSecret` | **6** | bytes |
| `botMetadata` | **7** | `BotMetadata` (`C30615DTj`) |
| `teeBotMetadata` | **17** | bytes |

### 4.4 BotMetadata (`C30615DTj`)

| الحقل | الرقم | النوع | الاستخدام |
|-------|--------|------|-----|
| `personaId` | **2** | string | من سجل الملف التعريفي للبوت (`C199348dm.A0A`)، مثل `1807055946647697$1`. ليست قيمة ثابتة `"meta_ai"` |
| `pluginMetadata` | **3** | `DTL` | تهيئة الإضافة (plugin) |
| `invokerJid` | **5** | string | المستدعي |
| `aiConversationContext` | **20** | bytes | حالة المحادثة |
| `botResponseId` | **26** | string | معرف الاستجابة |

حقول أخرى موجودة (الأسماء من `*_FIELD_NUMBER`، الأنواع غير مقروءة): `suggestedPromptMetadata` 4, `searchMetadata` 6, `memuMetadata` 7, `timezone` 8, `modelMetadata` 10, `messageDisclaimerText` 11, `progressIndicatorMetadata` 12, `capabilityMetadata` 13, `imagineMetadata` 14, `memoryMetadata` 15, `renderingMetadata` 16, `botMetricsMetadata` 17, `botLinkedAccountsMetadata` 18, `richResponseSourcesMetadata` 19, `botPromotionMessageMetadata` 21, `botModeSelectionMetadata` 22, `botQuotaMetadata` 23, `botAgeCollectionMetadata` 24, `conversationStarterPromptId` 25, `verificationMetadata` 27, `unifiedResponseMutation` 28, `botMessageOriginMetadata` 29, `inThreadSurveyMetadata` 30, `botThreadInfo` 31, `sessionTransparencyMetadata` 33, `botDocumentMessageMetadata` 34, `botGroupMetadata` 35, `botRenderingConfigMetadata` 36, `botInfrastructureDiagnostics` 37, `aiMediaCollectionMetadata` 38, `commandMetadata` 39, `resolvedToolCallMetadata` 40, `subscriptionUpsellMetadata` 41, `pttPromptMetadata` 42, `botHistoryShareMetadata` 43, `responseStoppedByUser` 44. أُضيف بعد هذه القائمة (proto 2.27.2.2، `C0257DAw`، found): `interjectionMetadata` 45 (موجود سابقًا في 2.26.49.6؛ لم يُفحص أول إصدار)، `responsePartMetadata` **46** (`D2J`، `morePartsExpected` bool = 1)، `promptTemplateMetadata` **47** (`C7w7`، `promptKey` string = 1)، `streamPhase` **48** (تعداد `DdE`، القيم غير مستعادة). الحقول 46-48 جديدة منذ 2.26.49.6؛ واكتسب إصدار Business الثلاثة نفسها. معنى `streamPhase` وسلوك الخادم لـ `morePartsExpected` غير محددين (unknown)؛ والصلة بالاستجابات الغنية المتدفقة مُستنتَجة (inferred) من الأسماء فقط. تحتفظ الحقول 2 و3 و5 و20 و26 بأرقامها وأنواعها في 2.27.2.2.

تُعبَّأ `personaId` في `C33473Ehf.A0G`؛ وتُرجع الدالة مبكرًا إذا لم يكن للملف التعريفي سلسلة شخصية (persona string).

### 4.5 PluginMetadata (`DTL`)

| الحقل | الرقم | النوع | القيمة |
|-------|--------|------|-------|
| `provider` | **1** | int32 | معرف المزود |
| `pluginType` | **2** | enum `C4E0` | انظر أدناه |
| `profilePhotoCdnUrl` | **4** | string | |
| `referenceIndex` | **6** | | |
| `expectedLinksCount` | **7** | | |
| `pluginVersion` | **8** | | |
| `parentPluginType` | **11** | | |
| `faviconCdnUrl` | **13** | | |

تغيّر في 2.27.2.2 (found، smali `X/D9x`، تعدادات `X/Dbp`، `X/2AW`): يتحقق الحقل 2 `pluginType` (و`parentPluginType` 11) مقابل تعداد فيه `REELS` = 1 و`SEARCH` = 2 فقط؛ والحقل 1 `provider` هو تعداد `SearchProvider` {`BING` 1، `GOOGLE` 2، `SUPPORT` 3}، لا int32 حر. وللرسالة أيضًا `thumbnailCdnUrl` 3 و`searchProviderUrl` 5 و`searchQuery` 9. لذا فقائمة القيم الـ 18 أدناه غير صالحة لـ `pluginType`: أُسقطت الصلة بين تلك القائمة وهذا الحقل (يتتبّع research archive تلك الأسماء إلى تعداد مختلف). تُبقى كقراءة 2.26.41.6:

ثوابت `C4E0` (القيمة = الرقم الترتيبي للمُنشئ (constructor ordinal)؛ كونها تساوي رقم proto أمر مُستنتَج (inferred)): UNSET 0, ANIMATE 1, BACKDROP 2, EDIT 3, EDIT_FLASH 4, FEELS 5, FLASH 6, FLASH_TO_BASE 7, **IMAGINE 8**, **MEMU 9**, REIMAGINE 10, RESTYLE 11, SAM 12, STICKERS 13, VIDEO 14, **MEMU_AND_IMAGINE 15**, MEMU_STICKERS 16, IMAGINE_USER_UPLOADED_IMAGE 17. القيم القديمة 8/9/15 لم تتغير؛ التعداد (enum) أصبح أكبر. (حلّت محلها فقرة 2.27.2.2 أعلاه.)

### 4.6 Action oneof (`C61331Rfl`، تعداد الحالة `EnumC61601RkN`)

| الرقم | الحالة | المستوى |
|--------|------|------|
| 1 | `ASK_META_AI_ACTION` | found |
| 2 | `CREATE_A_TASK_ACTION` | found |
| 3 | `CREATE_A_POLL_ACTION` | found |
| 0 | `ACTION_NOT_SET` | found |

هذا oneof لحقول إجراء (action)، لا تعداد قيم بسيط. مكان تضمينه غير مُتتبَّع (unknown). 2.27.2.2: الأسماء الأربعة لا تزال موجودة (`ASK_META_AI_ACTION` و`CREATE_A_TASK_ACTION` و`CREATE_A_POLL_ACTION` في `X/Xvt` و`X/Y9C`، و`ACTION_NOT_SET` في `X/Y9C`)؛ الأرقام لم تُعَد قراءتها.

### 4.7 عملية بيانات تعريف الذكاء الاصطناعي (حامل Hatch)

| الرسالة | الحقل | الرقم | النوع |
|---------|-------|--------|------|
| `ProtocolMessage` (`BD3`) | `aiMetadataOperation` | **31** | `C25754B9o` |
| `C25754B9o` | `hatchMetadataSync` | **1** | `BB2` |
| `C25754B9o` | `bizAiMetadataSync` | **2** | `C156236jd` (`serverEvent` = 1) |
| `BB2` | `data` | **1** | bytes |
| `BB2` | `timestampMs` | **2** | int64 |
| `BB2` | `requestId` | **3** | string |

تغيّر الشكل في 2.27.2.2 (found، proto): `ProtocolMessage` (`C0259DAy`) 31 ← `D4K` { `hatchMetadataSync` 1 ← `HatchMetadataSync` { `data` 1 bytes، `timestampMs` 2 int64، `requestId` 3 string }، `bizAiMetadataSync` 2 ← `C7w5` }. أصبحت `C7w5` oneof باسم `operation` { `C7wA` = 1 }، و`C7wA` oneof باسم `event` { `C8G6` (تعداد النوع) = 1، `C7w4` = 2 }؛ الاسم `serverEvent` من 2.26.41.6 غير مستعاد (يُظهر المستخرِج `operation__1`/`event__1`/`event__2`).

---

## 5. بروتوكول الطلب (Hatch metadata)

تُبنى الطلبات بواسطة `HF1` (`HatchMetadataRequestManager`)، فئة coroutine هي `HatchMetadataRequestManager$sendRequest$2`. يختلف مغلف JSON (JSON envelope) عن 2.26.26.4: يصبح `method` و `params` متداخلين تحت `payload`. 2.27.2.2: المدير هو `com/whatsapp/bot/infra/message/aimetadata/HatchMetadataRequestManager` غير المُعتَّم (smali_classes12)؛ وحروف المغلف `version`، `type`، `req`، `payload`، `method`، `params`، `accepts_encoding`، `gzip` أُعيد تأكيدها (الباني `X/O4A`).

```json
{
  "version": 1,
  "type": "req",
  "payload": {
    "method": "<method_name>",
    "params": { },
    "accepts_encoding": ["gzip"]
  }
}
```

`params` و `accepts_encoding` اختياريان (found). معرف الطلب (request ID) ليس في JSON؛ بل هو `BB2.requestId` (سلسلة عشوائية من `C20F.A0x()`).

مسار الإرسال (found):
```
HF1.A01(jid, method, ..., params, viewMode, timeoutMs)
  → sendRequest$2: registers onPart callback in A03[requestId] = GuR(method, onPart)
  → JSON → bytes
  → C02381: A04[requestId] = continuation
  → GwX "HatchMetadataSyncHelper/sendMetadataToHatch" → C37393GKy(jidTo, 138, timestampMs)
       .A02 = payload bytes, .A01 = requestId, .A0M = viewMode
  → Hf6: ProtocolMessage.aiMetadataOperation.hatchMetadataSync = BB2{data, timestampMs, requestId}
```

- الطلبات المعلقة: `HF1.A04` (`ConcurrentHashMap`، requestId ← continuation) و `HF1.A03` (requestId ← `GuR`). يُمسَح كلاهما في `finally` (تغيّر في 2.27.2.2: لا تزال هناك خريطتا `ConcurrentHashMap`، `A03` (← `X/NQx` حالة كل طلب) و`A04` (← `X/0P3` إدخال معلق)، لكن الإكمال يضبط علم `NQx` ويُزيل من `A04` فقط؛ لم يُعثر على `remove` على `A03`، والإزالة في موضع آخر غير معروفة). سمّى تقرير 2.26.26.4 خريطة واحدة فقط `A02`.
- انتهاء المهلة (Timeout): تُعيد `GDB.A00` وتُسجّل `HatchMetadataRequestManager/sendRequest timed out method=` (2.27.2.2: سلسلة السجل هذه في `X/OvH`).
- العدد الصحيح `138` المُمرَّر إلى `C37393GKy` غير محدد (unknown).
- الحامل هو `ProtocolMessage.aiMetadataOperation` (الحقل 31)، لا رسالة محادثة عادية (تغيّر).
- تحتوي الحزمة `com.whatsapp.bot.infra.message.aimetadata` على فئات `Ideas*Wire` / `Idea*Wire` (found). علاقتها بأسماء الدوال مُستنتَجة فقط (inferred)؛ لم تُعدَّد أسماء الدوال.
- لم يُتتبَّع جانب الاستقبال الذي يُكمِل `A04`. مطابقة الاستجابة مع `requestId` مُستنتَجة (inferred) من خريطة `A04` و `BB2.requestId`. يضيف 2.27.2.2 جانب فك الترميز (found، `X/OXp`): النوع `res` مع `status`، `method`، `error`، `error_code`، والنوع `event` مع `name`، `ts_ms`، `seq`؛ وتُسقَط الحمولة الأكبر من 60000 بايت (السجل `payload over 60000 bytes; dropping`). أسماء الأحداث (التعداد `X/N4Y`): `agent.status`، `hitl.approval_record`، `identity.updated`، `notification`، `activity.updated`، `browser_task.presentation`، `ideas.snapshot`. ما إذا كان حد 60000 بايت و`gzip` جديدين في 2.27.2.2 غير معروف (لا مقارنة مع 2.26.41.6).

دعوى **عدم وجود مساحة اسم XMPP مخصصة**: لم تُلاحظ معالجة `w:ai` / `wa:ai` في المسار المُتتبَّع؛ قائمة على الغياب (absence-based)، ولم يُعاد التحقق منها بشكل شامل.

**الإعلان عن القدرات (capability advertisement) (found، `C33284Eea`؛ 2.27.2.2: الباني `X/DCv.CeM`، التعداد `X/2Aa`، انظر 13.3):** عندما تكون الوجهة هي Hatch JID `…697` (`AbstractC34361Xw.A00`) وتنجح إحدى البوابات (gate)، يبني العميل `DPJ` (حقل تعداد مُكرَّر واحد `capabilities` = 1، القيم `EnumC32144E2q`) وتُخزّنه `C33473Ehf.A06` في `BotMetadata.capabilityMetadata` (13) للرسالة الصادرة، مع `BotMetadata.timezone` (8) = معرّف `TimeZone` للجهاز. القدرات المُضافة حسب البوابة:

| البوابة | القدرة (رقم التعداد) |
|------|--------------------------|
| `C39311it.A04()` | `HATCH_NOTIFICATION_METADATA_EVENT_ENABLED` (72) |
| flag **37227** | `HATCH_CONNECTOR_ACTION_CARD_ENABLED` (76) |
| flag **37852** | `HATCH_SECURE_CREDENTIAL_CARD_ENABLED` (77) |
| `C39311it.A0D(userJid)` | `HATCH_BROWSER_TASK_CARD_ENABLED` (78) |
| flag **37054** | `HATCH_ARTIFACT_CARD_ENABLED` (79) |
| `C39311it.A09()` | `AI_MUSE_JARVIS_SCHEMA_ENABLED` (81) |

الأرقام هي وسيط المُنشئ الثاني (second constructor argument) للتعداد؛ كونها تساوي أرقام proto أمر مُستنتَج (inferred) (أُعيدت قراءة الأرقام الستة كلها في `X/2Aa` ضمن 2.27.2.2: 72، 76، 77، 78، 79، 81، دون تغيير). يُسرد التعداد أيضًا قدرات الاستجابة الغنية (rich-response): (`RICH_RESPONSE_TABLE`, `RICH_RESPONSE_CODE`, `AI_MEMORY`, `PROGRESS_INDICATOR`, ...).

**أمثلة طلبات (found، مفاتيح `params` مقروءة من مواضع الاستدعاء؛ الهدف هو Hatch JID `…697` إلا إذا استخدم موضع الاستدعاء JID المحادثة):**

| `method` | `params` |
|----------|----------|
| `ideas.detail` | `{"ideaCardId": "<id>"}` (تغيّر في 2.27.2.2: الحرف `ideas.detail` غير موجود؛ تُجلَب بطاقات الأفكار عبر `HatchIdeasApiImpl`/`HatchIdeasVmClient` بالطلب `GET /api/idea-cards?iconPalette=color` و`/api/idea-cards/<id>`؛ ما إذا كان نقل VM هذا يمرّ عبر قناة Hatch metadata غير معروف) |
| `ideas.execute` | تُبنى في `HatchIdeasManager$execute$job$1` (المفاتيح غير مقروءة)؛ يُرفَق استدعاء `onPart` (2.27.2.2: الحرف في `X/QzQ`، والمفاتيح `selectedItems`، `ideaCardId`، `locale` في الفئة نفسها؛ لم يُتتبَّع دور كل منها) |
| `ideas.complete_all` | `IdeasCompleteAllParamsWire` مُسلسَل (serialised) إلى JSON؛ يُرفَق استدعاء `onPart` (تغيّر في 2.27.2.2: لا حرف `ideas.complete_all` ولا سلسلة `IdeasCompleteAllParamsWire`) |
| `channel.bootstrap` | `{"sections": [ ... ]}` |
| `hitl.approval.decide` | `{"approval_id": "...", "decision": "...", "always_scope": "..."}` (`always_scope` فقط عندما لا تكون فارغة) (2.27.2.2: تكتب `HatchApprovalDecider$decide$1` أيضًا `credential_id`؛ لم يُتتبَّع متى يُكتب) |
| `hitl.payment.select` | `{"approval_id": "...", "payment_id": "..."}` |

شكل البايتات في `BB2.data` (الشكل found، قيم توضيحية):

```json
{"version":1,"type":"req","payload":{"method":"ideas.detail","params":{"ideaCardId":"<id>"},"accepts_encoding":["gzip"]}}
```

تُكتب `accepts_encoding` فقط عندما تكون `acceptsGzipResponse` للمستدعي صحيحة (true)؛ وتُكتب `params` فقط عندما لا تكون null. يُسجَّل استدعاء `onPart` في `A03` فقط عندما يُمرّر المستدعي واحدًا.

**رسالة محادثة إلى البوت (أجزاء found):**
- يُعاد تغليف `Message` الصادرة في `Message.botInvokeMessage` (`F2K`، `C33284Eea`)، ويحمل المغلّف `BD2` الرسالة في الحقل 1. في `F2K` يُتخطى التغليف (تُضبط الرسالة مباشرة) عندما تكون `C13S.A00()` خاطئة (false)، أو تكون `A10` للرسالة خاطئة، أو يكون العلم **10646** مُفعَّلًا (found). 2.27.2.2: الاختبار الثلاثي نفسه في `X/Emr` (`X/18n.A00()`، علم الرسالة `A11`، والخاصية `0x2996` = 10646 يجب أن تكون مُعطَّلة) قبل ضبط `botInvokeMessage_` مباشرة.
- تُبنى `BotMetadata` بواسطة `C33473Ehf.A0E` / `A0G`. تبحث `A0G` عن سجل الملف التعريفي لـ bot JID الهدف (`C199358dn.A06(userJid)`، سلسلة الشخصية `C199348dm.A0A`)؛ إذا كانت هذه السلسلة فارغة، تُرجع الدالة دون كتابة بيانات تعريف البوت، وإلا فإنها تضبط `personaId` (2) وعند وجودها `suggestedPromptMetadata` (4) ورسائل فرعية إضافية. تُخزَّن سلسلة الشخصية عند إنشاء سجل الملف التعريفي (تبني `C24121Ab2` القيمة `<id>$1`؛ وتُثبّت `C223219iv` القيمة `1807055946647697$1` لـ Hatch؛ 2.27.2.2: القيمة `1807055946647697$1` المُثبَّتة في `X/389`، والباني `C24121Ab2` لم يُعَد تحديده). لم يُحدَّد ما إذا كانت `messageContextInfo` تقع على `Message` الخارجية أو على الرسالة داخل `botInvokeMessage`.
- تُضبط `botMessageInvokerJid` / `isSupportAiMessage` على `WebMessageInfo` بواسطة خطّافات (hooks) D36 (`C34385EwW`، `C34378EwP`).

---

## 6. بروتوكول الاستجابة

### 6.1 النقل (Transport)

لم يُعاد التحقق كما ورد في 2.26.26.4 ("رسائل عادية تحمل بايتات `hatchMetadataSync`"، الفئة `Azz`). found: تعيش `hatchMetadataSync` في `C25754B9o` داخل `ProtocolMessage.aiMetadataOperation`. يُفترض أن استجابات Hatch تصل بالطريقة نفسها وتُطابَق عبر `requestId` (inferred). طلبات Hatch هي استدعاءات دوال (method calls)؛ ولم يثبت أنها مسار الردود العادية في المحادثة.

### 6.2 البث (Streaming) / القطع (chunks): غير مدعوم كما وُصف

جدول تقرير 2.26.26.4 (`chunkOrder`, `isLastChunk`, `clientStreaming`, `serverStreaming`, `streamingSidecar`) بصفته آلية بث واحدة لـ Meta AI غير مدعوم في 2.26.41.6:

| الحقل | موضعه في 2.26.41.6 |
|-------|--------------------------|
| `chunkOrder` | الحقل **7** في `C25834BCt` (إشعار مزامنة السجل التاريخي (history-sync notification)، `syncType`/`progress`/`oldestMsgInChunkTimestampSec`) والحقل **5** في `C25838BCy` (مزامنة السجل التاريخي) |
| `isLastChunk` | الحقل **8** في `C55285Ou6` (رسالة تحمل `attestationBundles`، `teeModelConfig`، `violationSignal`؛ متعلقة بـ TEE) |
| `streamingSidecar` | الحقل **18** على رسائل الصور/الفيديو/الصوت (`C30607DTb`, `DTR`, `DTX`, `C30614DTi`) |
| `clientStreaming`, `serverStreaming` | غير موجودين كحقلي proto |

إعادة فحص 2.27.2.2 (found): لا تزال `chunkOrder` فقط على `HistorySyncNotification` (7) وحمولة مزامنة السجل (`DAY`، 5)؛ و`isLastChunk` فقط على `C0479PYe` (8)؛ و`streamingSidecar` 18 على رسائل الوسائط؛ و`clientStreaming`/`serverStreaming` ليسا في أي رسالة proto ضمن 2.27.2.2 (smali: فقط `DescriptorProtos$MethodDescriptorProto`). أما حقول `BotMetadata` الجديدة 46-48 (`morePartsExpected`، `promptKey`، `streamPhase`) فهي حقول أجزاء الاستجابة الوحيدة القريبة من هذا الموضوع؛ ودلالاتها غير معروفة (انظر 4.4).

لم يُعثر على إعادة تجميع قطع (chunk reassembly) لردود Meta AI. ما هو موجود لـ Hatch: `GuR(method, onPart)` — استدعاء `onPart` لكل طلب (found)؛ كونه يحمل نتائج جزئية أمر مُستنتَج (inferred) من الاسم.

### 6.3 الاستجابة الغنية (Rich response) (الحقل 97)

`richResponseMessage` (`DSY`) = الحقل **97** على `Message`. توجد فئات عرض (rendering): `AiRichResponseFooterView` و `UnifiedResponseActionHandlerFactory` (الحزمة `com.whatsapp.conversationrow.botrichresponse`) (found). الاستشهادات (Citations): `WebMessageInfo.supportAiCitations` (72). أنواع المحتوى (صور، جداول، كود) لم يُعاد التحقق منها هنا؛ انظر بحث richResponseMessage المنفصل.

### 6.4 مؤشر الكتابة (Typing indicator)

الصادر (found، `C199098dN.A01`، السجل `HandleMeComposing/handleComposing`): حالة محادثة XMPP (chat state) قياسية، بلا مساحة اسم مخصصة في الكود المقروء.
- الحالة العادية (بلا بوت مذكور، أو bot JID يُحلّ إلى الافتراضي): `<chatstate to="[chat]"><composing [media="audio"]/></chatstate>`.
- بوت مذكور في المحادثة: `<chatstate to="[chat]"><bot jid="[botJid]"/><composing [media="audio"]/></chatstate>`.
- يُرسَل عبر `C10140Tq.A0X` بنوع IQ عدد صحيح 4. (2.27.2.2: تحمل `X/Ar4` / `X/Ar5` سلاسل السجل `HandleMeComposing/...` والحروف `chatstate`، `composing`، `paused`، `to`، `media` بالقيمتين `audio` و`sticker`، و`bot` بالخاصية `jid`؛ القيمة `sticker` للوسيط غير موجودة في وصف 2.26.41.6. المعالج الوارد `C40511kx` لم يُعَد تحديده.)

الوارد (found، معالج stanza هو `C40511kx`): عنصر `<chatstate>` يحمل عنصرًا فرعيًا `composing` (مع `media` اختياري) يستدعي رد نداء composing العام مع `from`/`participant`؛ وتستدعي `paused` رد نداء paused. لم يُعثر على فرع خاص بالبوت في هذا المعالج، فيسلك `composing` الخاص ببوت-JID المسار نفسه كأي جهة اتصال (inferred؛ لم تُلاحَظ stanza كتابة خاصة بالبوت من جهة الخادم). توجد `BotMetadata.progressIndicatorMetadata` (12) والقدرة `PROGRESS_INDICATOR` كآلية تقدّم منفصلة داخل الرسالة (أسماء فقط، لم تُتتبَّع).

### 6.5 مزامنة الملف التعريفي للبوت

تُجدوِل `BotProfileSyncManagerImpl` (`com.whatsapp.bot.home.sync`) تشغيل `BotProfileForChatListWorker` في `A03()`: طلب WorkManager موسوم بـ `BotProfileSyncManager` مع `setBackoffCriteria(policy, 1, MINUTES)` وقيد (constraint) (قيمة النوع غير محددة). الدقيقة الواحدة هي **تأخير تراجعي** (backoff) لإعادة المحاولة، لا فترة دورية (2.27.2.2: استدعاء الباني مع `MINUTES` و`1` والوسم `BotProfileSyncManager` موجودة في `BotProfileSyncManagerImpl`؛ دالة الباني مُعتَّمة، لذا تُقرأ "backoff" من شكل الاستدعاء، inferred). 2.27.2.2: تتخطى `BotProfileForChatListWorker` بوتًا يكون ملفه التعريفي المخزَّن أحدث من `0x5265c00` مللي ثانية (24 ساعة؛ السجل `bot profile is fresh`) (found). عبارة "كل ~دقيقة واحدة" من 2.26.26.4 غير مدعومة (تغيّر). تطلب `A02(groupJid, userJid)` ملفًا تعريفيًا واحدًا (`requestBotProfileResult`). ليست جزءًا من مزامنة القائمة (roster sync) العادية (لم يتغيّر).

سجل الملف التعريفي `C199348dm`: نوع البوت (`C1XY`)، jid، الاسم المعروض (`A09`)، الوصف (`A07`)، سلسلة الشخصية (`A0A`)، الصور المصغرة، الطابع الزمني.

### 6.6 سلاسل نوع البوت

تُعيّن `C718732k.A00(String)`: `meta_ai`, `meta_ai_thread`, `tee_meta_ai_group`, `side_chat`, `manus`, `hatch`, `muse`, `third_party`؛ وأي قيمة أخرى تصبح `AnonymousClass399(str)`. هذه تسميات نوع بوت (bot-type labels) (تُستخدم أيضًا في مرشحات واجهة المستخدم)، وليست قيم `BotMetadata.personaId` (found). 2.27.2.2: يسرد المُعيِّن (`X/3Kf`) أيضًا `group_muse` و`warp` و`caravan`؛ لم يُفحص ما إذا كانت موجودة في 2.26.41.6 (القائمة أعلاه قُرئت هناك).

---

## 7. التخزين

- `MetaAiMemoryStore`: لا توجد فئة بهذا الاسم في 2.26.41.6. النظير الموجود هو جدول `meta_ai_memory` الذي تُنشئه فئة المخطط `C23621AHm` (found): `memory_id` TEXT، `memory_content` TEXT، `bot_jid_row_id` INTEGER، فهرس `meta_ai_memory_memory_content_index` على `memory_content`. ملف قاعدة البيانات الذي يحمله غير محدد. (2.27.2.2: الجدول والأعمدة والفهرس نفسها، وفئة المخطط الآن `X/CNw`؛ وتفضيل إفصاح المكالمة الصوتية `meta_ai_memory_disclosure_seen` في `X/EXG`؛ ولا تزال `MemoryDeprecatedActivity` موجودة.) ذات صلة (found): `com.whatsapp.bot.botmemory.MemoryDeprecatedActivity` (واجهة مستخدم؛ الاسم يشير إلى أنها متقادمة (deprecated))، SharedPrefs المفتاح `meta_ai_memory_disclosure_seen` (شاشة تصميم مكالمة صوتية، `C29434Cpx`)، تعدادات القدرات `AI_MEMORY` 4، `AI_SHARED_MEMORY` 40، `AI_STUDIO_UGC_MEMORY` 23 (`EnumC32144E2q`)، و `BotMetadata.memoryMetadata` (15).
- مفتاح SharedPrefs `"meta_ai_forward_disclosure_seen"`: موجود، منطقي (boolean)، يُقرأ في `C230589xr.A03` لـ `ForwardMessageToMetaAiBottomSheet` (`com.whatsapp.bot.product.conversation.p027ui`) (found). 2.27.2.2: المفتاح موجود في `X/4sj` والورقة السفلية (bottom sheet) (الحزمة الآن `...conversation.ui`).
- `MetaAiIncognitoSessionManager`: موجودة في `com.whatsapp.metaai.incognito.infra` (found؛ ما زالت موجودة في 2.27.2.2).
- تخزين منفصل لمحادثات Meta AI خارج `msgstore.db` (2.26.26.4، لم يُعاد التحقق منه): لم يُعثر على فئة تخزين محادثات؛ تحمل `meta_ai_memory` حقائق الذاكرة فقط، فالدعوى غير مدعومة ولا مرفوضة.

### 7.1 البحث الخاص (Private Search) كنوع خيط محادثة بوت (جديد في 2.26.45.10، found)

2.27.2.2: لا تزال `PrivateSearchSessionManager` و`PrivateSearchThreadsManager` و`PsiSearchDialogFragment` و`PsiSearchUnifiedResponseRenderer` والحرف `TURN_ON_PRIVATE_PROCESSING` (`X/4Q5`) موجودة كلها. أما `PsiSearchManager` فليس اسم ملف في 2.27.2.2 (كان معرّفًا مُعتَّمًا، `LX/JjA`، لم يُعَد تحديده).

فئات جديدة (`com.whatsapp.privateai.privatesearch`, `com.whatsapp.searchui.search.psisearch`):

| الفئة | الدور |
|-------|------|
| `PrivateSearchSessionManager` | يتتبّع خيط البحث الخاص (Private Search) النشط/الأحدث الوحيد؛ يرفض استئناف خيط حلّت محله عملية بحث أحدث |
| `PrivateSearchThreadsManager` | ينشئ خيط بوت من النوع `PRIVATE_SEARCH`؛ يمتد من `LX/1gu`، نفس قاعدة `BotThreadsManager` التي تستخدمها `IncognitoAiThreadsManager` (أعلاه) بالفعل |
| `PsiSearchManager` (obfuscated `LX/JjA`) | يملك تدفق إرسال الاستعلام/المتابعة ("echo") |
| `PsiSearchDialogFragment` | واجهة مستخدم لمربع حوار (Dialog UI)؛ وسيط `"kind"` بقيمة `"TURN_ON_PRIVATE_PROCESSING"` يُظهر بوابة الموافقة على Private Processing ضمن السياق |
| `PsiSearchUnifiedResponseRenderer` | يعرض رد البوت |

يُنفَّذ البحث الخاص (Private Search) كنوع آخر من **خيوط محادثة البوت**، لا كبدائية شبكة (network primitive) جديدة. تستدعي `PrivateSearchThreadsManager` مُنشئ خيط البوت المشترك `LX/1gv;->A00(LX/2p4, ...)` مع تعداد ذو 5 قيم `LX/2p4`: `UNKNOWN`(0) / `DEFAULT`(1) / `INCOGNITO`(2) / `SIDE_CHAT`(3) / `PRIVATE_SEARCH`(4) (تغيّر في 2.27.2.2: التعداد هو `X/4Ra` وفيه قيمة سادسة `WARP_STANDALONE_CHAT`؛ وتحتفظ الخمس الأولى بأرقامها الترتيبية). تُعيد `PsiSearchManager` التحقق من نوع الخيط مقابل هذا المُمَيِّز (discriminator) قبل الإرسال، فترفض استعلامًا فارغًا أو خيطًا ليس من نوع `PRIVATE_SEARCH`.

**مسار إرسال الاستعلام (found).** تبني `PsiSearchManager.onEchoSelected` الرسالة الصادرة عبر أداة إنشاء الرسائل العامة نفسها التي تستخدمها عمليات إرسال المحادثة الأخرى، `LX/D1D;->A05(...)`، ثم تُرسل النتيجة عبر طابور الرسائل الصادرة العادي (`LX/JjA;->A0H:LX/0JB;->D2A`). لا يظهر أي استدعاء GraphQL/MEX/IQ في أي موضع من هذا المسار — فهي آلية `botInvokeMessage` (الحقل 67) نفسها للتغليف إلى bot-JID الموثَّقة في §11 ("رسالة محادثة إلى البوت")، أُعيد استخدامها حرفيًا ولم تُعَد اشتقاقها هنا.

**ما يبقى أصليًا (native) (مرجع متصالب).** خط أنابيب الاسترجاع PSI/TEE الذي يُجيب فعليًا على الاستعلام — `TeeClientToolOrchestrator`، `PsiSearchToolHandler` (أداة العميل `wa_search`)، `IplsdHandshakeExecutor`، المدعوم بالمكتبتين الأصليتين `libpsi.so`/`libxplat_psi.so` — لم يتغيّر منذ 2.26.41.6؛ لا تلمسه أي من الفئات الخمس أعلاه، التي تبني فقط الرسالة الصادرة وتعرض الرد. سطح `libpsi.so`/`libxplat_psi.so` الأصلي نفسه يُعاد اشتقاقه أدناه (§7.1a)، ولم يُترك للمرجع (research archive).

#### 7.1a سطح مكتبة PSI الأصلية (libpsi.so / libxplat_psi.so، مرجع متصالب، 2.26.36.1، found)

**تصحيح مصطلح.** `PSI` هنا **ليست** *تقاطع المجموعات الخاص* (Private Set Intersection) التشفيري. تُحلَّل رموز C++ غير المُشوَّهة (demangled) إلى `meta::gen_ai::psi::PSI` — **فهرس رسائل دلالي على الجهاز** (on-device semantic message index): نموذج تضمين (embedding model) بالإضافة إلى نموذج ترتيب (ranker model) منفصل (يعملان كلاهما عبر ExecuTorch) يفهرس ويسترجع/يرتّب رسائل المستخدم نفسه محليًا. هذه هي طبقة الاسترجاع على الجهاز بنمط RAG التي تقف خلف Meta-AI-over-your-chats / البحث الخاص (§7.1 أعلاه). اقرأ `psi` على أنها *Personal/Private Semantic Index*، لا تقاطع مجموعات.

**`libxplat_psi.so` (found، واجهة API كاملة من الرموز غير المُشوَّهة).** 28 دالة مُصدَّرة (exported)، جميعها على فئة `meta::gen_ai::psi::PSI`:

| المجموعة | الدوال |
|-------|---------|
| الإنشاء/التهيئة | `PSI(PSIConfig)`, `PSI(PSIConfig, PSILoggerInterface)`, `PSI(modelPath, rankerModelPath)`, `~PSI`, `release_resources` |
| التضمينات (Embeddings) | `batch_generate_embeddings_v2(vector<string>[, bool])`, `stop_embedding_generation`, `get_embedding_size`, `get_embeddings_type` |
| الفهرس | `index_messages(vector<Message>)`, `delete_indexes(vector<long>)`, `delete_all_indexes`, `delete_table`, `get_index_size`, `get_index_size_on_disk` |
| الاسترجاع/الترتيب | `query(QueryRequest)`, `rank_messages(query, vector<string>)`, `get_ranker_min/max_batch_size` |
| بيانات تعريف النموذج | `get_model_asset_name`, `get_model_version[_as_int]`, `get_revision`, `get_min/max_batch_size`, `get_thread_count`, `generate_etdump` |

`NEEDED libexecutorch.so` (بيئة تشغيل ML على الجهاز)، بالإضافة إلى `libc++_shared.so`، `libqpl.so`، `liblog.so`. دالة `batch_generate_embeddings_v2` محمية من التزامن (concurrency-guarded) (السلسلة: "Detected concurrent batch_generate_embeddings_v2 call!").

**`libpsi.so` (found).** مغلّف JNI رقيق، بحجم 101,576 بايت، يُصدّر فقط `JNI_OnLoad`. `NEEDED libfbjni.so`، `libxplat_psi.so`، `libc++_shared.so`، `libc.so`؛ يُعيد تصدير سطح `meta::gen_ai::psi::PSI::*` نفسه أعلاه ويُمرّر كل استدعاء إلى `libxplat_psi.so`. هذه هي نقطة الدخول الأصلية (native entry point) التي تستدعيها طبقة `TeeClientToolOrchestrator`/`PsiSearchToolHandler` بلغة Java/Kotlin.

**تحديث 2.27.2.2 (found، research archive `native-libs/libpsi.so`، `libxplat_psi.so`):** حجم `libpsi.so` هو 80,512 بايت (الـ 101,576 بايت أعلاه تخص مستخرَج 2.26.36.1؛ و80,168 بايت في 2.26.49.6)، ولا يزال تصديرًا واحدًا `JNI_OnLoad`، وNEEDED الأربعة نفسها، والواردات نفسها: إعادة بناء فقط. و`libxplat_psi.so` بحجم 189,320 بايت، ولا يزال 28 تصديرًا؛ وNEEDED سبعة إدخالات (`libexecutorch`، `libc++_shared`، `libqpl`، `liblog`، `libar-bundle3`، `libglog`، `libc`؛ والقائمة ذات الأربعة أعلاه هي حالة 2.26.36.1). تغيير طفيف: دالة مساعدة لطيّ الحروف اللاتينية المُشكَّلة (Latin-diacritics folding) تغذّي فحص مفردات WordPiece بنمط BERT (`[CLS]`/`[SEP]`/`[UNK]`/`[PAD]`) (الغرض inferred). المحمِّل في Java هو `com/meta/genai/psi/PSI` الذي يحمّل `libpsi`؛ و`X/0EB` يحمّل `libxplat_psi`.

**الدليل.** تحليل ثابت (static analysis) بواسطة `nm -C`/`readelf` لكل من ملفي `.so`، مستخرَج 2.26.36.1 (ملف ثنائي مُستثنى من git / gitignored) — واجهة API/الغرض **found** من الرموز غير المُشوَّهة + السلاسل؛ لا شيء مُختبَر وقت التشغيل (runtime-tested).

**Unknown.** تنسيق الفهرس على القرص، وخوارزمية ANN/الاسترجاع، وبُنى نماذج التضمين/الترتيب **unknown** — فالنموذج أصل (asset) مُنزَّل ولم تُفكَّك أجسام الدوال (per-function bodies). واجهة API غير المُشوَّهة هي كل ما يُوثَّق. لا توجد أدوات تحليل وقت التشغيل (Frida أو غيرها) لأي من ملفي `.so`؛ لا شيء من الواجهة أعلاه `tested`، بل `found` فقط.

**الحكم على إمكانية الوصول: إرسال قابل للوصول، قيمة غير قابلة للوصول.** إرسال بدء البحث قابل للوصول من عميل خارجي (third-party) بالمعنى نفسه الذي تكون عليه محادثة Meta AI بالفعل (§8، §11) — لا جديد يجب تجاوزه. ما لا يمكن الوصول إليه هو القيمة الفعلية لحماية الخصوصية في الميزة: فبحث PSI على الجهاز عبر قاعدة بيانات المحادثة المحلية والرحلة ذهابًا وعودة عبر المنطقة المعزولة المُصادَق عليها (attested enclave) أصليان (native)، ولا تحمل `Message` الصادرة أي مادة PSI محسوبة مسبقًا. عميل خارجي يرسل نصًا عاديًا إلى bot JID الخاص بالبحث الخاص سيحصل على ما يفعله البوت من جهة الخادم باستعلام نص عادي غير مُعالَج بـ PSI، لا دلالات البحث الخاص الحقيقية لواتساب (unknown، غير مُتحقَّق منه في كلا الاتجاهين).

### 7.2 انتقال إيقاف التوليد (Stop-generation) خارج مسار رسالة السلك (wire-message) (جديد في 2.26.45.10)

سلسلة الخطأ `promptMessageKey` (موجودة منذ 2.26.35.8، مرتبطة بـ `FMessageStopGeneration` / `ProtocolMessage.extraJson_`، النوع 26) لها **صفر نتائج** عبر جميع ملفات DEX الأربعة عشر في 2.26.45.10 (found، فحص شامل للسلاسل). لا يزال الحقل الأساسي `extraJson_` مُعلَنًا على `LX/DHC;` (الفئة المُستضيفة لـ `ProtocolMessage`) لكنه يُشار إليه فقط داخل إعلان الحقل الخاص بتلك الفئة ومصفوفة الانعكاس (reflection array) — بلا دالة getter، ولا تقرؤه أي فئة أخرى في التطبيق (found). أزال D8 معلومات التصحيح (debug info) بالكامل في هذا الإصدار (صفر أسماء ملفات `DBG_SET_FILE` قابلة للاستعادة عبر 34,255 دالة في `classes6.dex`)، فلم يتسن تحديد الفئة المُعتَّمة (obfuscated) التي كانت تدعم `FMessageStopGeneration` من بيانات التصحيح؛ تنجو سلاسل أسماء ملفات `.kt` الثلاث الخاصة بها فقط كإدخالات يتيمة في مجمع السلاسل (string pool)، لا كأكواد قابلة للوصول (found).

الموجود بدلًا من ذلك: فئة جديدة **غير مُعتَّمة** (unobfuscated) هي `com/meta/metaai/stopgeneration/data/StopGenerationRepository` تُطلق دالتها `A00(threadIdentifier, messageIdentifier, messageIdString, surface, mode, Continuation)` تحوّلًا (mutation) من Pando GraphQL باسم `MetaAIStopGenerationMutation` (العملية `xfb_genai_stop_generation`)، بحقول `thread_identifier`، `message_identifier`، `message_id_string`، `surface`، `mode`، تُحقَّق بفحوص null عامة غير مرتبطة بمفتاح نصي (`LX/00m;->A09`) — بلا نص خطأ من نوع `promptMessageKey`.

إعادة فحص 2.27.2.2 (found): لا تزال `StopGenerationRepository` والعملية `xfb_genai_stop_generation` موجودتين (الحرف `xfb_genai_stop_generation` في `X/9j9`؛ واسم التحوّل في `X/8iz` و`X/9j9`)؛ وصفر نتائج لـ `promptMessageKey` في `smali*`/`assets`. المعرّف المُخزَّن `MetaAIStopGenerationMutation` = `25449755391321783` (المخطط `whatsapp`) موجود في `assets/whatsapp-android_client-persist.json` (found في أصل مشحون؛ لم يُختبَر قط على خادم حي). والقدرة `AI_STOP_GENERATION_ENABLED` (70) موجودة في تعداد القدرات (13.3).

أفضل تفسير (**inferred**، غير مُثبَت): انتقل إيقاف التوليد إلى هذا التحوّل GraphQL لهذا السطح (surface)، بدلًا من إعادة تسمية الفحص القديم في رسالة السلك في مكانه. ما إذا كان مسار `protocolMessage`/النوع-26/`extraJson_` القديم كودًا ميتًا (dead code) الآن، أو مُحتفَظ به للتوافق مع عملاء أقدم، أو لا يزال قابلًا للوصول من مُستدعٍ غير مُتتبَّع، فهو **unknown** — لم يُعثر على مُستدعٍ في هذا الإصدار، لكن فحصًا ثابتًا لملف DEX واحد لا يمكن أن يُثبت الإزالة.

---

## 8. سبب عدم حصول Baileys على استجابة

جميع الصفوف **inferred**: مقارنة ثابتة (static) بين متطلبات العميل ومسار إرسال طرف ثالث؛ بلا اختبار مباشر (live).

| المشكلة | الأساس في 2.26.41.6 | المستوى |
|-------|--------------------|------|
| نوع JID الهدف خاطئ | تستخدم bot JIDs الخادم `bot` (`C24770wv`)، لا `s.whatsapp.net`؛ تُطابَق بوتات رقم الهاتف عبر جدول PN←FBID | found (JID class), inferred (effect) |
| `$1` على JID التوجيه | غير موجودة. `$1` على سلسلة معرف الشخصية | found |
| غياب مغلّف `botInvokeMessage` | يُغلّف العميل `Message` الصادرة في الحقل 67 (`F2K`) | found, requirement inferred |
| غياب `messageContextInfo.botMetadata` | يكتب العميل `personaId`، `invokerJid`، وغيرها فيها | found, requirement inferred |
| `personaId = "meta_ai"` | ليست ما يرسله العميل؛ يرسل سلسلة شخصية الملف التعريفي (مثل `1807055946647697$1`) | found |
| غياب `aiConversationContext` | الحقل 20 في `BotMetadata`؛ السلوك في الجولة الأولى unknown | unknown |
| `isSupportAiMessage` / `botMessageInvokerJid` | حقلا WebMessageInfo تُضبطان بخطّافات العميل؛ متطلب الخادم unknown | unknown |
| `botTargetId` | لا كاتب له في كود العميل | found |
| لم يُحلَّل الرد | `richResponseMessage` هو الحقل 97 في `Message` | found |
| إعادة تجميع القطع (chunk reassembly) | غير مدعومة بدليل 2.26.41.6 (انظر 6.2) | found |

---

## 9. التحقق من توقيع البوت (Bot Signature Verification) (صحة المحتوى)

منفصل عن كل ما سبق: آلية تسمح للعميل **المُستقبِل** بالتحقق من أن محتوى `richResponseMessage` جاء بالفعل من خلفية (backend) الذكاء الاصطناعي لدى Meta، بصرف النظر عن من نقل (relayed) الرسالة. النتائج الثابتة (static) أدناه `found` في كود 2.26.41.6 (إعادة فحص 2.27.2.2: 13.4)؛ نتيجة إعادة التشغيل (replay) في 9.4 `tested` (على عميل من حقبة 2.26.41.6، ولم تُكرَّر على 2.27.2.2) (مباشرة (live)، على حساب المؤلف الخاص — ليس اعتراض حركة بيانات (traffic interception)، بل عميل شرعي يُركّب ويُعيد نقل رسالته الخاصة).

### 9.1 موضع Proto

`BotMetadata.verificationMetadata` — الحقل **27** (`messageContextInfo` (35) ← `botMetadata` (7) ← `verificationMetadata` (27))، النوع `DPC`/`BotSignatureVerificationMetadata` (تكشف `toString` الاسم الحقيقي): `proofs[]`، كل عنصر هو `BotSignatureVerificationUseCaseProof` بحقول `version` (عدد صحيح)، `useCase` (تعداد `WA_BOT_MSG` / `WA_TEE_BOT_MSG`)، `signature` (بايتات)، `certificateChain` (بايتات مُكرَّرة، DER X.509).

### 9.2 خوارزمية التحقق

الفئة `C33259EeB`، الاسم الداخلي `BotSignatureVerificationUtils` (من سلاسل السجل؛ 2.27.2.2: `X/EJV` تحمل سلاسل verify/EdDSA، و`X/EoQ` التنسيق والبحث عن الوضع):

1. **التحقق من سلسلة الشهادات** (certificate-chain validation) لـ `certificateChain` مقابل مرساة ثقة (trust anchor)، عبر `HFg.A01(date, certs, true)`.
2. **بناء البايتات الموقَّعة**: `"1" + <سلسلة رقم الهاتف> + <بايتات unifiedResponse>` — يربط التوقيع **المحتوى ورقم الهاتف معًا**، لا المحتوى وحده.
3. **تحقق EdDSA** (السجل: `"EdDSA signature verification result"`) باستخدام مفتاح Ed25519 الخام المُستخرَج من SubjectPublicKeyInfo لشهادة الورقة (leaf certificate).
4. **وضع التطبيق (Enforcement mode)**، يُقرأ من التهيئة **19590** (2.27.2.2: لا تزال `0x4c86`، تُقرأ كسلسلة في `X/EoQ` وتُعيَّن بواسطة `X/DZp`)، تعداد `EnumC32057Dzg`: `NONE` (`"none"`، معطَّل، ينجح دائمًا)، `LOG_ONLY` (`"log_only"`، يتحقق + يسجّل، لا يحظر أبدًا)، `ENFORCE_BLOCKING` (`"enforce_blocking"`، فحص فاشل يُعيد `false`). تُخزَّن النتيجة كـ `E05`: `UNKNOWN` / `VALID` / `FAILED` / `DOWNLOAD_CONSENT_ACCEPTED`، وتُحفَظ في عمود SQLite `bot_message_info.signature_validation_status` (يحتوي الجدول أيضًا على `bot_client_public_key`).

### 9.3 بوابة عرض الصف (Row rendering gate)

`C30085D6v.A00` (موزِّع نوع الصف) و `EOK`/`C32608EKo` (2.27.2.2: الموزِّع `X/7Rs`، والصفوف `X/82W` المُقنَّع و`X/82X` المعاينة؛ سلسلتا السجل دون تغيير): إذا كانت حالة التوقيع `FAILED` والعلم **27635** مُفعَّلًا (2.27.2.2: لم يُعثر على قارئ رقمي لـ `0x6bf3`، فقط جداول الأعلام؛ وقد يستخدم القارئ كائنات مفاتيح، غير محدد) ← صف مُقنَّع (masked) هو `ConversationRowAiUnknownSenderMasked` ("signature verification failed"). بشكل مستقل، إذا لم يكن JID المرسل موجودًا في مخزن الملفات التعريفية للبوت المُزامَن محليًا (`C224899mg`، نفس مزامنة `BotProfileSyncManagerImpl`) والعلم **27355** مُفعَّلًا (2.27.2.2: يُقرأ في `X/7Rw` بالقيمة `0x6adb`) ← `ConversationRowAiUnknownSenderPreview` ("unknown sender with unconsented content")، معاينة مشروطة بالموافقة (consent-gated) بدلًا من حظر صارم.

### 9.4 تسجيل حقيقي وإعادة تشغيل مباشرة (tested)

رد حقيقي من Meta AI، مُسجَّل من جهة العميل في محادثة حقيقية (الحساب الخاص، فُكّ تشفيره بواسطة عميل المؤلف نفسه — ليس اعتراض حركة بيانات)، يحمل:

- `botMetadata.verificationMetadata.proofs[0]`: `version: 1`، `useCase: "WA_BOT_MSG"`، `signature` بحجم 64 بايت (حجم Ed25519)، `certificateChain` بإدخالين.
- شهادة الورقة (Leaf certificate): `CN=svc:wa-bot-msg-leaf`، مفتاح Ed25519، صادرة عن `Meta WA SS Int CA 2025-09`، تتسلسل إلى `Meta WA Feature Root CA` (`O=Meta Platforms Inc.`)، صلاحية ≈7 أشهر (شهادة خدمة تُدوَّر تلقائيًا) — المفتاح الخاص للتوقيع موجود فقط في خلفية Meta.
- `botMetadata.botInfrastructureDiagnostics.botBackend: "CLIPPY"` — اسم خلفية بوت (bot backend) غير موثَّق سابقًا (انظر أيضًا "Hatch" في الأقسام 1–6).
- `messageContextInfo.accountEncryptionAttestation.accountType: "NON_E2EE"`، حقل مجاور (sibling) لـ `botMetadata`.
- شكل التوصيل (Delivery): `protocolMessage` بالنوع `type: MESSAGE_EDIT`، `editedMessage.richResponseMessage` (يصل أول رد في الخيط مُغلَّفًا مسبقًا كتحرير (edit) لعنصر نائب (placeholder))، `key.remoteJid` = JID المؤلف نفسه.

**الاختبار:** أُعيد نقل `richResponseMessage` + `messageContextInfo.botMetadata` نفسهما بدقة (التوقيع وسلسلة الشهادات بدون تغيير بايت لبايت) عبر `relayMessage` من جهاز المؤلف نفسه — لا من bot JID `867051314767696@bot` — إلى رقم المؤلف نفسه (الرقم نفسه المُضمَّن فعلًا في البايتات الموقَّعة).

**النتيجة:** عُرض المحتوى بتنسيق "AI" الكامل والنص الحقيقي، موسومًا بـ"Forwarded" (مُعاد توجيهها). أظهرت بعض عمليات توصيل الحمولة نفسها بدلًا من ذلك "WhatsApp can't verify the security of this media. Only download if you trust the sender." مع إجراء تنزيل (Download)؛ وكشف النقر على Download المحتوى نفسه، بما يتوافق مع حالة `DOWNLOAD_CONSENT_ACCEPTED` ومسار الكود "unknown sender with unconsented content" في 9.3. أظهرت عملية توصيل واحدة بدلًا من ذلك بديلًا عامًا "your version of WhatsApp doesn't support it"؛ السبب غير مُحدَّد (unknown).

**الخلاصة (tested):** يرتبط الفحص التشفيري في 9.2 بـ *(المحتوى، رقم الهاتف)*، لا بهوية المرسل الفعلي أو JID الخاص به. يمكن إعادة تشغيل `richResponseMessage` موقَّعة بصلاحية من مرسل غير بوت وتظل تنجح في التحقق من التوقيع، ما دام رقم المستقبِل يطابق الرقم المُضمَّن في التوقيع — ويعرضها العميل المُستقبِل كمحتوى ذكاء اصطناعي حقيقي (مشروطًا في أفضل الأحوال بخطوة موافقة شكلية (cosmetic) بنقرة واحدة "unknown sender"، لا حظرًا صارمًا). هذه آلية لصحة المحتوى (content-authenticity)، لا لصحة المرسل (sender-authenticity)؛ تشفير طبقة Signal الخاص بواتساب نفسه، لا هذا التوقيع، هو ما يُصادق على المرسل الفعلي.

### 9.5 فحص قائمة إبطال الشهادات (CRL) (جديد في 2.26.45.10، found)

اكتسبت خطوة التحقق من سلسلة الشهادات في 9.2 (الخطوة 1، "التحقق من سلسلة الشهادات... عبر `HFg.A01`") فحص CRL مقابل شهادتي الورقة والوسيطة (intermediate) في `certificateChain`، قبل فحص توقيع Ed25519 على (الهاتف، المحتوى) (9.2، الخطوة 3). الفئات: `BotPkiCrlGraphQLFetcher`/`BotPkiCrlManager` (`com/whatsapp/bot/infra/message/signature/`)، تُستدعى من فئة التحقق من السلسلة في 2.26.45.10، وهي `BotSignatureVerificationCertificateManager` (`LX/HEe`؛ 2.27.2.2: `X/GuR` — الخليفة المُعاد تسميتها لـ `BotSignatureVerificationUtils`/`C33259EeB` من 9.2؛ الفئة نفسها، مؤكَّدة بسلاسل سجل مشتركة: `"Certificate chain validation successful"`/`"Parsed <n> certificates from chain"`).

- **عملية GraphQL**: `FetchBotPKICRL` على `whatsapp-android-mex` (2.27.2.2: `doc_id` 34584235367888222 في `assets/whatsapp-android-mex_client_persist_ids.json`، دون تغيير عن 2.26.45.10؛ found في أصل مشحون، لم يُختبَر قط حيًّا) — حقل الطلب `crl_name`، استجابة `xwa2FetchFeaturePkiCrl` تحمل CRL كـ blob بايتات DER خام (لا كقائمة أرقام تسلسلية مُبطَلة مُحلَّلة مسبقًا) بالإضافة إلى طوابع زمنية `fetchedAt`/`nextUpdate` وعدد إدخالات مُبطَلة.
- **قائمتا CRL قيد الاستخدام**، بالاسم: `whatsapp_simple_signal` لشهادة **الورقة**، و `whatsapp_feature` لشهادة **الوسيطة** (سلاسل السجل `"...Leaf certificate CRL validation passed"` / `"...is revoked"` / `"...CRL unavailable..."`، الزوج نفسه لـ "Intermediate").
- **مرساة الثقة (Trust anchor)**: شهادة جذر (root certificate) صالحة 40 عامًا، مُثبَّتة (pinned) كنص PEM حرفي داخل `LX/HEe` (2.27.2.2: شهادة PEM نفسها، حرف واحد في `X/GuR`؛ الموضوع `Meta WA Feature Root CA`، والصلاحية 2025-09-04 إلى 2065-09-04 مقروءة من DER الخاصة بها) — `CN=Meta WA Feature Root CA`، `O=Meta Platforms Inc.`، مفتاح EC، صالحة من 2025-09-04 إلى 2065-09-04. يُتحقَّق من توقيع كل CRL مُستردَّة بنفسها مقابل المفتاح العام لمُصدِرها ذي الصلة (`X509CRL.verify(...)`) قبل الوثوق بقائمتها المُبطَلة — إلا `whatsapp_simple_signal`، التي تُعامَل كحالة خاصة لتخطّي خطوة التحقق الذاتي هذه (السبب `inferred`، غير محدد).
- **التخزين المؤقت/التحديث (Caching/refresh)**: مخزن مؤقت SharedPreferences لكل `crlName` (`crl-data`/`crl-fetched-at`/`crl-next-update`)، يُجلَب مسبقًا مرة واحدة عند تهيئة التطبيق بعد تسجيل المستخدم وجهوزية قاعدة البيانات (السجل: `"BotPkiCrlManager/...starting CRL prefetch"`)، ويُحدَّث على مؤقِّت مرتبط بـ `nextUpdate` الخاصة بـ CRL (بحد أدنى 60 ثانية)، ويُجلَب عند الطلب مع نافذة تراجعية (backoff) إذا كان المخزن المؤقت غائبًا/قديمًا عند تشغيل فحص.
- **الأثر**: شهادة ورقة أو وسيطة مُبطَلة تفشل في التحقق من السلسلة بالطريقة نفسها التي كانت تفشل بها شهادة منتهية الصلاحية بالفعل — وهذا يغذّي حالة `E05` الموجودة (`FAILED`) وبوابة `ENFORCE_BLOCKING`/`LOG_ONLY`/`NONE` من الخطوة 4 في 9.2، لا مسار تطبيق جديدًا ومنفصلًا.
- **المستوى**: found — العملية، مساحة الاسم، كلا crlName، آليات التخزين المؤقت/التحديث، مواضع الاستدعاء، شهادة الجذر المُثبَّتة. Inferred — تخطيط بايتات الإدخال المُبطَل الدقيق (رقم تسلسلي مقابل بايتات الشهادة الكاملة) وسبب تخطي `whatsapp_simple_signal` للتحقق الذاتي من CRL. كل ذلك تحليل ثابت؛ لم تُلاحَظ شهادة مُبطَلة عمليًا.
- **سطح العميل/Baileys**: `FetchBotPKICRL` عملية MEX محددة ومُسمَّاة قابلة للوصول بالطريقة نفسها التي تُوصَل بها عمليات `whatsapp-android-mex` الأخرى، لكنها تغذّي فقط قرارات الثقة من جهة العميل بشأن شهادات رسائل البوت — لا أثر لها على ما يمكن لمرسل غير عميل إعادة نقله (نتيجة إعادة التشغيل في 9.4 لا تتأثر: فالإبطال يغيّر النتائج فقط لشهادة مُبطَلة فعليًا، وهذا لا يُستحضَر هنا أبدًا).

---

## 10. حل Baileys

لا تُزعَم أي تطبيق (implementation) عامل. ما يلي هو مخطط بنيوي (structural sketch) لموضع الحقول وفق 2.26.41.6، مُعلَّم بـ **inferred**؛ ولم يُشغَّل مقابل خادم.

### 9.1 الهدف

```ts
// inferred: bot JIDs use server 'bot', not 's.whatsapp.net'
const META_AI_JID = '1807055946647697@bot'   // Hatch (C24770wv server "bot")
// Do NOT append '$1' to the JID; '$1' is part of the persona ID string (found).
```

ما إذا كانت سلسلة الخادم `bot` تعمل كهدف ترحيل (relay target) لـ Baileys، وكيف يستنتج الخادم `to` النهائي للـ stanza، أمر unknown.

### 9.2 موضع الحقول (الشكل فقط)

```ts
// inferred shape, field numbers found in 2.26.41.6
const content = {
  botInvokeMessage: {            // Message 67, wrapper with message = 1 (found; wrap is conditional, see 5)
    message: {
      extendedTextMessage: { text }
    }
  },
  // Placement of messageContextInfo (outer Message vs. inner message) is unresolved.
  messageContextInfo: {          // Message 35
    botMetadata: {               // MessageContextInfo 7
      personaId: '1807055946647697$1', // BotMetadata 2: profile persona string (found in C223219iv for Hatch)
      invokerJid: yourJid,             // BotMetadata 5: field exists; writer not read
      timezone: 'Europe/Berlin',       // BotMetadata 8: client sets the TimeZone ID when advertising capabilities (Hatch)
      capabilityMetadata: { capabilities: [/* EnumC32144E2q numbers, Hatch only */] } // BotMetadata 13
      // aiConversationContext (20): field exists; client write not traced, do not invent a value
    }
  }
}
```

- تضمين `botMetadata` في `messageContextInfo` (الحقل 7) **found**. تُكتب `capabilityMetadata` (13) و `timezone` (8) من العميل فقط لوجهات Hatch (found)؛ متطلبهما من جهة الخادم unknown. لم يُفحَص ما إذا كان proto الخاص بـ `baron-baileys-v2` يحتوي على هذه الحقول بالفعل؛ إن لم يكن، فيجب توسيع proto (inferred).
- `isSupportAiMessage` (70) و `botMessageInvokerJid` (58) حقلا `WebMessageInfo`. ما إذا كان يجب وجودهما على السلك (wire) أمر unknown؛ لا تضعهما في `contextInfo` (كان ذلك خطأ في تقرير 2.26.26.4).
- `botTargetId`: لا كاتب له في العميل في أي موضع من الكود المُفكَّك (found)؛ لا تضبطه.
- التغليف الدقيق (`botInvokeMessage.message` يحتوي الرسالة الحقيقية مقابل وجودها بجانبها) يتبع إعادة التغليف في `F2K` / `C33284Eea`؛ لم تُستنسَخ النتيجة المُسلسَلة (serialized) الدقيقة (unknown).

### 9.3 معالجة الاستجابة

- الردود الغنية (Rich replies): `Message.richResponseMessage` هو الحقل **97** (found). حلّل ذلك الحقل، لا الحقل 77.
- أزِل معالجة القطع (chunk handling): `chunkOrder` / `isLastChunk` ليسا حقلي بث (streaming) لـ Meta AI (6.2).
- `ProtocolMessage.aiMetadataOperation` (31) الخاصة بـ Hatch هي قناة طلبات JSON؛ لم يثبت أن ردود المحادثة العادية تستخدمها.

### 9.4 سياق المحادثة

توجد `BotMetadata.aiConversationContext` (20). كون الخادم يُعيد حالة مُحدَّثة في الردود وأنه يجب إعادة ترديدها (echoed back) أمر **inferred** (من اسم الحقل وتقرير 2.26.26.4)؛ غير مُتحقَّق منه.

---

## 11. التدفقات (Flows)

### 10.1 رسالة محادثة إلى البوت (found من جهة العميل، inferred من جهة الخادم)

```
[Client] outgoing Message
    │  F2K / C33284Eea: Message.botInvokeMessage = BD2{ message = original }
    │  C33473Ehf: messageContextInfo.botMetadata{ personaId = profile.A0A, ... }
    │  D36 hooks: WebMessageInfo.botMessageInvokerJid (58), isSupportAiMessage (70)
    ▼
[Routing] AbstractC24760wu.A01: LID 165332417282214 → bot 1807055946647698
    │  phone JID → bot JID via PN→FBID table
    ▼
[WA Server] (not observed; inferred) → Meta AI backend
    ▼
[Client] incoming Message.richResponseMessage (97)  →  AiRichResponseFooterView / UnifiedResponseActionHandlerFactory
```

### 10.2 طلب بيانات تعريف Hatch (found من جهة العميل)

```
[Feature code] HF1.A01(jid, method, params)
    │  requestId = random; A03[requestId] = GuR(method, onPart); A04[requestId] = continuation
    ▼
JSON {"version":1,"type":"req","payload":{"method","params","accepts_encoding"}} → bytes
    ▼
Hf6: ProtocolMessage.aiMetadataOperation.hatchMetadataSync = BB2{data, timestampMs, requestId}
    ▼
[WA Server] (not observed)
    ▼
Response: matched by requestId (inferred) → continuation resumes; timeout → GDB.A00
```

---

## 12. التغييرات مقارنة بـ 2.26.26.4

| العنصر | 2.26.26.4 | 2.26.41.6 |
|------|-----------|-----------|
| JID `1807055946647696` (Manus) | قديم (Legacy)، العلم 25119 | غير موجود. 25119 فقط في جداول الأعلام، بلا قارئ |
| JIDs 697 / 698 / 165332417282214 | `@s.whatsapp.net` | 697، 698 هما خادم `bot` (`C24770wv`)؛ 165332417282214 هو `lid` (`C14080dr`) |
| ثوابت JID جديدة | لا توجد في القائمة | `1807055946647699` (مغلّف بوت CoEx v2 / هدف مجموعة الأجهزة)، `2942131436135992` (JID الملف التعريفي الافتراضي لـ Meta AI، اختبار bot-JID `A07`)، `867051314767696555` (عضو `A07` الثاني، الغرض unknown)، `17015557208` (رقم هاتف Meta AI، `A04`) |
| اللاحقة `$1` | على JID التوجيه، `C1A2.A00/A01` | ليست على JID؛ تُلحَق بسلسلة معرف الشخصية (`C24121Ab2`, `C223219iv`) |
| تحويل التوجيه | إلحاق `$1` | `AbstractC24760wu.A01`: LID `165332417282214` ← bot `…698`، PN ← bot عبر جدول FBID |
| أسماء الأعلام 25119/26189/27083 | أسماء أعلام `ai_*` | السلاسل هي إدخالات قائمة ميزات (`C25056AqU`)؛ 26190 = JSON ملف تعريف Hatch؛ 37227/37852/37054 تتحكم في قيم قدرات Hatch 76 / 77 / 79 |
| `richResponseMessage` | الحقل 77 | الحقل 97 (77 = `commentMessage`) |
| `botInvokeMessage` / `botTaskMessage` / `botForwardedMessage` | 67 / 100 / 104 على "WebMessageInfo" | 67 / 100 / 104 على `Message`؛ وأيضًا 131، 137 |
| `botMessageInvokerJid`، `isSupportAiMessage`، `supportAiCitations`، `botTargetId` | ContextInfo 58/70/72/73 | `WebMessageInfo` 58/70/72/73؛ `botTargetId` لم تُكتب أبدًا |
| موضع BotMetadata | "مُضمَّنة في الرسالة" | `Message.messageContextInfo` (35) ← `botMetadata` (7) |
| `personaId` | `"meta_ai"` | سلسلة شخصية الملف التعريفي، مثل `1807055946647697$1`؛ `meta_ai` تسمية نوع بوت |
| أنواع الإضافات (Plugin types) | 8، 9، 15 | نفسها، التعداد يحتوي 18 قيمة (حتى 17) |
| تعداد Action | تعداد قيم 1/2/3 | oneof 1/2/3 + `ACTION_NOT_SET` 0 |
| مغلّف JSON لـ Hatch | `method`، `params` في المستوى الأعلى | متداخلان تحت `payload`؛ إضافة `accepts_encoding` |
| حامل Hatch | رسالة قياسية، الفئة `Azz` | `ProtocolMessage.aiMetadataOperation` (31) ← `C25754B9o`؛ إضافة `bizAiMetadataSync` (2) |
| التحقق من توقيع البوت | غير موثَّق | جديد: `BotMetadata.verificationMetadata` (27)، EdDSA + سلسلة شهادات X.509 على (المحتوى، رقم الهاتف)؛ اختُبر مباشرة (tested)، يرتبط برقم الهاتف لا بالمرسل الفعلي (القسم 9) |
| خرائط الطلبات المعلقة | واحدة (`A02`) | اثنتان: `A04` للاستمراريات (continuations)، `A03` لاستدعاءات `GuR` الجزئية |
| حقول البث (Streaming) | جدول قطع واحد لـ Meta AI | `chunkOrder` (مزامنة السجل)، `isLastChunk` (رسالة TEE)، `streamingSidecar` (وسائط)؛ `clientStreaming`/`serverStreaming` غير موجودين |
| فترة مزامنة الملف التعريفي | "كل ~دقيقة واحدة" | الدقيقة الواحدة هي تأخير تراجعي (backoff) لـ WorkManager، لا فترة دورية |
| `MetaAiMemoryStore` | موجودة | غير موجودة بهذا الاسم؛ جدول `meta_ai_memory` (`C23621AHm`: `memory_id`، `memory_content`، `bot_jid_row_id`) موجود |
| `MetaAiIncognitoSessionManager`، `meta_ai_forward_disclosure_seen`، `AiRichResponseFooterView`، `UnifiedResponseActionHandlerFactory`، `BotProfileSyncManagerImpl`، `BotProfileForChatListWorker` | موجودة | موجودة |
| مؤشر الكتابة (chatstates) | Found | Found: صادر `<chatstate><composing/></chatstate>`، مع `<bot jid/>` عند ذكر بوت (`C199098dN.A01`)؛ وارد `composing`/`paused` عبر معالج عام `C40511kx`، بلا فرع خاص بالبوت |
| الإعلان عن القدرات | غير موثَّق | `BotMetadata.capabilityMetadata` (13) + `timezone` (8) لـ Hatch؛ الأعلام 37227 / 37852 / 37054 تُطابَق مع قيم التعداد 76 / 77 / 79 |
| أمثلة طلبات Hatch | غير موثَّقة | `ideas.detail`، `ideas.execute`، `ideas.complete_all`، `channel.bootstrap`، `hitl.approval.decide`، `hitl.payment.select` |

---

## 13. تحديث 2.27.2.2 (2026-12-31)

النطاق: WhatsApp 2.27.2.2 (للمستهلك؛ ونظير Business حيث يُذكر)، تحليل ثابت فقط (شجرة smali من apktool، مستخرَج proto لـ 2.27.2.2، فروقات research archive). لا شيء `tested` على 2.27.2.2؛ ونتيجة إعادة التشغيل المباشرة في 9.4 تبقى نتيجة من حقبة 2.26.41.6. تحتفظ الأقسام 1-12 بنص 2.26.41.6؛ وتحمل الدعاوى المتغيرة وسمًا ضمن النص بالصيغة `(2.27.2.2 ...)`.

### 13.1 معرّفات أُعيد تحديدها في 2.27.2.2

| الكيان | معرّف 2.27.2.2 | الأساس |
|--------|-------------|-------|
| نوع Bot JID / المصنع | `X/18j` / `X/18m` (حرف الخادم `bot`) | تبني `X/1w7.<clinit>` معرّفات JID بـ `X/18m.A01` |
| ثوابت Bot JID | `X/1w7` (`A00` = …697، `A01` = …698، `A02` = LID `X/0Cr`؛ المجموعات `A03`، `A04`، `A05`) | smali |
| تعيين / اختبارات JID | `X/18i` (`A00` = `2942131436135992`؛ `A02` "needs FBID migration" ← …698؛ `A08(jid)` = اختبار bot-JID القديم `A07`؛ `A0D(String)` = مجموعة سلاسل المستخدم) | smali |
| التحكم (Gating) | `X/0wi` (`A07` Hatch، `A0g(Jid)` بوابة كل JID، `A04(Jid)` مجموعة أنواع البطاقات) | smali |
| باني القدرات / التعداد | `X/DCv` (`CeM`) / `X/2Aa` (98 قيمة، أعلى رقم 100) | smali |
| تعداد أنواع بطاقات Hatch | `X/DYm` {`CONNECTOR_ACTION`، `SECURE_CREDENTIAL`، `BROWSER_TASK`، `ARTIFACT`، `JARVIS_SCHEMA`} | smali |
| جداول أسماء أعلام Hatch | `X/QHb` | smali |
| مدير طلبات Hatch | `HatchMetadataRequestManager` (الاسم الحقيقي، `smali_classes12`) | اسم الملف |
| Message / MessageContextInfo / BotMetadata / ProtocolMessage | `C0260DAz` / `C0258DAx` / `C0257DAw` / `C0259DAy` (smali `X/DAz`، `X/DAx`، `X/DAw`، `X/DAy`) | proto + smali |
| WebMessageInfo / PluginMetadata / RichResponse | `DAr` / `C0235D9x` / `C7wZ` | proto |
| حامل بيانات AI التعريفية | `D4K` (`hatchMetadataSync` 1، `bizAiMetadataSync` 2) | proto |
| أدوات توقيع البوت / مدير الشهادات | `X/EJV`، `X/EoQ` / `X/GuR` | سلاسل السجل |
| تعداد نوع الخيط | `X/4Ra` | smali |
| مُعيِّن سلاسل نوع البوت | `X/3Kf` | smali |

لم يُعَد تحديدها (تُبقى المعرّفات القديمة بوسم 2.26.41.6): `Hf6` (باني proto)، `C199348dm` (سجل الملف التعريفي للبوت)، `C24121Ab2`، `C33473Ehf`، خطّافات `D36` (`C34385EwW`، `C34378EwP`)، `C40511kx`، `C230589xr`، `GDB`، ومسار باني `BB2`.

### 13.2 معرّفات JID

| البند | 2.27.2.2 | المستوى |
|------|----------|------|
| بوابة Fallback `…698` وLID `165332417282214` | لا بوابة علم في `X/0wi.A0g` (true)؛ العلم 27083 في جداول الأعلام فقط. ولا يزال Hatch `…697` مُتحكَّمًا به بـ `A07()` (الخاصية 26189) | found |
| `1273596044787272` (غير مُدرَج أعلاه) | العضو الثالث في مجموعة السلاسل `X/18i.A07` (مع `2942131436135992` و`867051314767696555`، يُختبر بـ `A0D(String user)`)؛ الملف التعريفي الافتراضي لمساعد الأعمال في `X/38A` بسلسلة الشخصية `1273596044787272$850249627752703` ونص تمهيدي لمساعد أعمال؛ ويُقارَن أيضًا في `X/EQ4` (السجل `UserActionsGroups/sendHistoryShareNotice: stamping history share for TEE bot`). لم يُفحص أول إصدار يحمله | found (usage); purpose beyond that unknown |
| `1807055946647699` | موجود فقط في `X/ENX`؛ وسجل CoEx v2 `coexv2 attached bot envelope` في `com/whatsapp/consumer/companiondevice/iq/SyncRequestHandler` | found |
| `2942131436135992`، `867051314767696555`، `17015557208` | موجودة في `X/18i` (`A00`، المفردة `A03`، فحص PN في `A05`)، بالأدوار نفسها كما في 2.1 | found |
| اللاحقة `$1` | `1807055946647697$1` مُثبَّتة في `X/389`؛ تُرجع الدالة المساعدة للتوجيه `X/18i.A02` BotJid العادي …698؛ لم يُعثر على `$1` مُلحقة بأي JID | found |

### 13.3 أسماء أعلام Hatch والتحكم بالقدرات

في 2.27.2.2 تُبحَث بوابات Hatch بالاسم: `X/0wi.A02(name, fallback)` وجداول `X/QHb` تُعيّن أسماء `ai_hatch_*` إلى معرّفات الخصائص (prop ids). الاقتران أدناه مقروء من ترتيب الثوابت في `X/QHb.<clinit>` (found)؛ وكيف يحلّ البحث الاسم إلى معرّفه لم يُتتبَّع.

| معرّف الخاصية | الاسم | البوابة | القدرة (الرقم) |
|---------|------|------|---------------------|
| **37227** | `ai_hatch_connectors_enabled` | `X/0wi.A0E()` | `HATCH_CONNECTOR_ACTION_CARD_ENABLED` (76) |
| **37852** | `ai_hatch_secure_credentials_enabled` | `X/0wi.A0Y()` | `HATCH_SECURE_CREDENTIAL_CARD_ENABLED` (77) |
| (اسم فقط) | `ai_hatch_browser_enabled` + JID | `X/0wi.A0f(Jid)` | `HATCH_BROWSER_TASK_CARD_ENABLED` (78) |
| **37054** | `ai_hatch_space_enabled` | `X/0wi.A0a()` | `HATCH_ARTIFACT_CARD_ENABLED` (79) |
| (اسم فقط) | `ai_hatch_response_ux_parity_enabled` | `X/0wi.A0X()` | `AI_MUSE_JARVIS_SCHEMA_ENABLED` (81) |
| (اسم فقط) | `ai_hatch_approval_notification_enabled` | `X/DCv.CeM` | `HATCH_NOTIFICATION_METADATA_EVENT_ENABLED` (72) |

تبني `X/0wi.A04(Jid)` مجموعة أنواع البطاقات (`X/DYm`)، وتُعيّنها `X/DCv` إلى قدرات وتضيف `timezone` إلى `BotMetadata`. أنواع البطاقات الخمسة وتعيين الصفوف الأربعة الأولى تطابق جدول 2.26.41.6 في 5 (found؛ والأرقام 76/77/78/79/81 هي وسيط المُنشئ الثاني لـ `X/2Aa`). أسماء `ai_hatch_*` الأخرى في `X/QHb`/`X/0wi` (found، أسماء فقط، الأدوار غير مُتتبَّعة): `ideas`، `theme`، `vm_capability_sync`، `approval_notification`، `revoke`، `avatar_working_video`، `in_app_activation`، `video_avatars`، `activity`، `identity`، `data_controls`، `scheduled_tasks`، `shopping`، `cvm`، `media`، `manage_subscription`، `in_app_subscriptions`، `in_app_additional_tokens`، `custom_connectors`، `permission_enable`، `approval_history`، `peer_pairing_card`، `peer_connections_send`، `fab_large_size`، `hitl_*_cards`.

يسرد تعداد القدرات `X/2Aa` أيضًا (found، أسماء وأرقام): `AI_STOP_GENERATION_ENABLED` 70، `AI_SUGGESTED_REPLIES_ENABLED` 73، `HATCH_CVM_ENABLED` 83، `AI_INTERJECTIONS_ENABLED` 86، `AI_MUSE_JARVIS_ENVELOPE_GZIP_ENABLED` 90، `HATCH_DEVICE_NODE_HOST` 92، `AI_MUSE_JARVIS_PAYLOAD_GZIP_ENABLED` 93، `AI_RICH_RESPONSE_A2UI_CARDS_ENABLED` 94، `AI_MUSE_CONNECTOR_RECONNECT_CARD_ENABLED` 100. أيّ منها يعلنه العميل، ولأي JID، لم يُتتبَّع للصفوف غير المذكورة في الجدول أعلاه (unknown)؛ وكون الأرقام تساوي أرقام proto يبقى مُستنتَجًا (inferred).

### 13.4 التحقق من توقيع البوت: سلاسل 2.27.2.2

أُعيد فحصها ولم تتغير (found): تبدأ البايتات الموقَّعة بالثابت `"1"`؛ حالات استخدام الإثبات `WA_BOT_MSG` / `WA_TEE_BOT_MSG`؛ سلسلة الوضع من التهيئة 19590 (`none` / `log_only` / `enforce_blocking`)؛ أسماء CRL هي `whatsapp_simple_signal` (الورقة) و`whatsapp_feature` (الوسيطة)؛ حقل طلب `FetchBotPKICRL` هو `crl_name`؛ والجدول/العمودان `bot_message_info.signature_validation_status` و`bot_client_public_key`.

سلاسل جديدة ظهرت في `X/EoQ` / `X/GuR` (found؛ ما إذا كانت جديدة مقارنةً بـ 2.26.41.6 لم يُفحص، والدلالات لم تُتتبَّع):

| السلسلة | الموضع |
|--------|-------|
| أسباب الفشل `missing_forwarding_data`، `missing_signature_metadata`، `missing_unified_response`، `missing_verification_metadata`، `missing_wa_bot_msg_proof` | `X/EoQ` |
| وسوم المصدر `quote`، `live`، `edit`، `history_sync`، `group_history_bundle`، `forward` | `X/EoQ` |
| السجل "Bot forwarding data missing — no valid ForwardedAiBotMessageInfo" | `X/EoQ` |
| "Leaf certificate not valid at server time"، "Root certificate not available"، `BotSignatureRootCertificate/Root certificate loaded successfully, version:` | `X/GuR` |

الأثر على نتيجة إعادة التشغيل في 9.4: غير معروف (unknown). يوحي فحص بيانات إعادة التوجيه بأن رسائل الذكاء الاصطناعي المُعاد توجيهها تُعالَج بفرع منفصل؛ ولم يُكرَّر اختبار 9.4، فاستنتاجه ثابت فقط للإصدار الذي شُغّل عليه.

### 13.5 فروقات 2.27.2.2 الأخرى (مصدرها research archive، found ما لم يُوسَم خلاف ذلك)

| البند | الحقيقة | المستوى |
|------|------|------|
| طلب رسالة الترحيب | اكتسب `ProtocolMessage.requestWelcomeMessageMetadata` = 20 (`D83`) الحقل `activationVariant` **4** (uint32). يُرسَل فقط عندما يكون المتغيّر المخزَّن > 0، بالمُحفِّز `NON_META_AI_ACTIVATION` (`WelcomeTrigger` 0 `CHAT_OPEN`، 1 `COMPANION_PAIRING`، 2 `NON_META_AI_ACTIVATION`). المتغيّرات 1-4 = `all_non_meta_ai`، `wa_power_users`، `heavy_status_sharers`، `heavy_photo_sharers`؛ تُخزَّن في التفضيل `meta_ai_non_meta_ai_user_activation_variant` (`X/EDo`، `X/F99`). يحمل نظير Business `CRV` الحقل | found (field, enum, prefs); purpose inferred |
| حقول طلب TEE / Private Processing (القناة خلف البحث الخاص، ليست رسائل محادثة) | `agentStateRootKey` 20 على طلب محادثة TEE (`C0477PYc`)؛ `admissionRefusalReason` 9 (`ROOT_NOT_PROVISIONED`) و`agentStateRootStatus` 10 (القيم `STORED`، `INVALID_PROOF`، `NO_CLUSTER`، `CONFLICT`، `RETRY`، ...) على ترويسة الاستجابة `C0479PYe`؛ `senderDeviceId` 22 على `C0488PYn` (لم يُعثر على كاتب)؛ `teeClusterAssignmentAction` 103 يحمل `clusterId`، `membershipPublicKey`، `tier`. "الإضافات" في خريطة `configOverrides` ضمن الفروقات هي أثر جانبي للمستخرِج (extractor artefact)، لا تغيير في السلك. الأغراض مُستنتَجة؛ ولا يقرأ العميل التعدادين الجديدين للاستجابة في هذا الإصدار | found (fields); inferred (purpose) |
| `libohai.so` (نقل المنطقة المعزولة المُصادَق عليها، انظر 7.1a) | 303,496 بايت، 22 تصديرًا و209 واردات مطابقة لـ 2.26.49.6؛ نمو الكود في مسار التصديق: طبقة إثبات Cluster-Manager (CM) / GA فوق فحص عضوية العنقود (cluster-membership)، وفحص الوقت الموثوق مقابل ساعة الجهاز، ومحمِّل سياسات أشد صرامة. نواة HPKE/OHTTP/BHTTP دون تغيير. تغيير طفيف | found (strings, sizes); inferred (mechanism) |
| `libtranscription_executorch.so` (جديدة) | جسر JNI بحجم 26,040 بايت بين محرك تفريغ الرسائل الصوتية على الجهاز (`SraVaaniNatives`) و`libexecutorch.so`؛ دوال native بنمط المُرمِّز / خطوة المُفكِّك / خطوة الدمج (encoder / decoder-step / joint-step). ليست جزءًا من مسار محادثة Meta AI؛ ولم يُعثر على صلة بـ Meta AI | found (ELF, natives); inferred (purpose) |
| إصدار Business | يحمل نظير `BotMetadata` وهو `C0172CTn` الحقول 46-48 نفسها؛ وتحمل نظائر TEE الحقول نفسها بالأرقام نفسها؛ ولم تُعَد قراءة smali الخاص بـ Business لهذا التقرير | found (proto only) |

### 13.6 غير مُتحقَّق منه مقابل 2.27.2.2

أقسام بقيت بنص 2.26.41.6 دون فحص 2.27.2.2: كُتّاب 4.2 (`C34385EwW`، `C34378EwP`) و"لا كاتب" لـ `botTargetId`؛ 4.3 `teeBotMetadata`؛ تفاصيل مسار الإرسال في 5 (`GwX`، `C37393GKy`، `138`، `Hf6`)، ومعرّفات الطلب `C20F.A0x()`؛ عبارة النقل في 6.1؛ أنواع المحتوى في 6.3؛ المعالج الوارد في 6.4؛ معرّفات فئات مسار إرسال الاستعلام في 7.1 (`LX/D1D`، `LX/JjA`) وعبارة خط الأنابيب غير المتغيّر لـ `TeeClientToolOrchestrator`/`PsiSearchToolHandler`/`IplsdHandshakeExecutor` (أُكِّد وجود ملفات الفئات فقط)؛ 9.1-9.4 فيما يتجاوز البنود في 13.4 (إعادة التشغيل `tested` غير قابلة للتكرار من التحليل الثابت)؛ مخطط Baileys في 10 والتدفقات في 11 (inferred، معرّفات الفئات قديمة)؛ جدول المقارنة في 12 (التاريخ حتى 2.26.41.6). مُحلِّل العلم 27635 غير محدد. لا دعوى هنا `tested`؛ ولم يُختبَر أي من doc_ids على خادم حي.
