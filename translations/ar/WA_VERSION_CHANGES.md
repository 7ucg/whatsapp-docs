<!-- src-sha1: 5605d1b9c19b1635ceb28146a3508b077f9b56ed -->
# تغييرات WhatsApp من إصدار إلى آخر — Full RE Report
**الإصدار:** 2.27.2.2 | **التاريخ:** 2026-12-31
**النطاق:** سجل تغييرات لكل بناء (build) لتطبيق Android (المستهلك `com.whatsapp`، الأعمال `com.whatsapp.w4b`) من 2.26.41.6 مرورًا بـ 2.26.45.10 وصولًا إلى 2.27.2.2، والحزم الجديدة والمحذوفة، وتجمعات الميزات، وتغييرات proto، وتغييرات `doc_id` في GraphQL/MEX، وتغييرات مجموعة المكتبات الأصلية، وحقائق البناء/التوقيع/القناة، والادعاءات المُستبدلة، والحدود

---

## 1. نظرة عامة

يسجّل هذا التقرير ما تغيّر **في التطبيق** بين البنايات المحلَّلة. وهو ليس سجل هذا المستودع (`CHANGELOG.md`). كل صف هو `found` ما لم يُوسَم بغير ذلك؛ والأدلة الأقدم تحتفظ بوسم إصدارها الخاص. كل التحليل ساكن (static)؛ لا شيء `tested` مقابل خادم حي.

| Build | Package | versionCode | الدور في هذا السجل | قاعدة الأدلة |
|---|---|---:|---|---|
| 2.26.38.10 | consumer | `unknown` | سابق لـ 41.6 (ملف APK غير موجود على القرص) | أدلة proto/MEX الخاصة بـ 38.10 المُودَعة فقط |
| **2.26.41.6** | consumer | `unknown` (غير مسجَّل) | خط أساس هذا التقرير؛ قورن بـ 2.26.36.1 الموجود على القرص | شجرة apktool/smali، ملاحظة research archive `whats-new-2.26.41.6` |
| **2.26.45.10** | consumer | `unknown` (غير مسجَّل) | الخطوة الثانية | شجرة apktool + شجرة smali الباقية لـ 41.6 |
| 2.26.45.7 | Business | `unknown` (غير مسجَّل) | نظير Business لـ 45.10 | شجرة apktool |
| 2.26.47.6 | consumer | `unknown` (غير مسجَّل) | جسر (MEX وproto والمكتبات فقط) | `client_persist_ids`، فهرس superpack |
| 2.26.48.10 | consumer | 264801000 | جسر | حزمة Play beta بصيغة `.apks` |
| 2.26.49.6 | consumer | 264900606 | خط الأساس السابق لـ 2.27.2.2 | حزمة Play beta بصيغة `.apks` |
| 2.26.49.5 | Business | `unknown` (غير مسجَّل) | نظير Business لـ 49.6 | proto + أصل `mex` |
| **2.27.2.2** | consumer + Business | 270200200 (كلاهما) | الهدف الحالي | أشجار apktool؛ `minSdkVersion` 23 و`targetSdkVersion` 37 في `apktool.yml` لكليهما (تم التحقق هنا) |

لم تُحلَّل البنايات من 2.26.42.x إلى 2.26.44.x ولا 2.26.46.x قط؛ وكل قفزة من 41.6 إلى 45.10 ومن 45.10 إلى 47.6 تمتد عبر إصدارات غير مرئية (`found`، ملاحظات diff في research archive)، لذا فأعداد التدوير (rotation) هناك أكبر مما تعطيه زيادة إصدار واحد.

### 1.1 المقاييس لكل بناء

| المقياس | 38.10 | 41.6 | 45.10 | 47.6 | 48.10 | 49.6 | 2.27.2.2 |
|---|---:|---:|---:|---:|---:|---:|---:|
| مجلدات الحزم `com.whatsapp.*` | `unknown` | 1847 | 1945 | n/a | n/a | n/a | لم يُقارَن |
| أصناف رسائل Proto | 1052 | 1061 | 1089 | 849 (artifact) | 969 (artifact) | 1087 | 1102 |
| تعدادات (enums) Proto المستخرجة | n/a | n/a | n/a | n/a | n/a | 248 | 256 |
| عمليات `mex` | 225 | 227 | 242 | 247 | 249 | 252 | 260 |
| عمليات `www` | 213 | 220 | 244 | 256 | 275 | 278 | 288 |
| عمليات `facebook-schema` | 15 | 15 | 17 | 16 | 17 | 17 | 17 |
| عمليات `wamo` | 22 | 22 | 22 | 22 | 22 | 22 | 22 |
| عمليات `whatsapp-schema` (+3 Bloks من نوع `_copied`) | 52 | 52 | 57 | 57 | 57 | 57 | 57 |
| المكتبات الأصلية المشحونة | `unknown` | 81 | 84 | 85 (حزمة 47.5) | `unknown` | 84 | 89 |
| خانات WAM الرقمية اليومية | n/a | 218 | 318 | n/a | n/a | n/a | لم يُقارَن |

- أعداد proto عند 47.6 و48.10 هي artifacts ناجمة عن فجوات فك التجميع (decompile) في خط jadx آنذاك، وليست عمليات إزالة أو إضافة حقيقية؛ لا تسلسل الفروقات عبرها (`found`، `NOTE.md` في research archive). أما 49.6 و2.27.2.2 فاستخراجهما مبني على smali (`protoc` ناجح)، لذا فالخطوة من 1089 إلى 1087 بين 45.10 و49.6 تقارن طريقتين، وتُعدّ ضجيجًا (`inferred`).
- العدد 85 للمكتبات الأصلية عند 47.5 مقابل 84 عند 49.6 غير مفصَّل في research archive (U19).
- 2.27.2.2 Business: 971 رسالة proto، و256 enum (Business 49.5: 959 رسالة).

### 1.2 ما لم يتغيّر

| المجال | مدى البناء | النتيجة | المستوى |
|---|---|---|---|
| جدول وسوم مرمّز العقد الثنائية (binary-node codec) والقاموس | 41.6 إلى 45.10 | متطابق بايت ببايت؛ تغيّرت أسماء الأصناف فقط | `found` |
| حاوية Superpack (`SUPERPACK_OB`، السحر `0x05ABAF0150C00100`، إصدار الترويسة 129) | 41.6 إلى 45.10 | بنية متطابقة؛ ارتفاع عدد السجلات من 81 إلى 84 ناجم فقط عن تغيّر مجموعة المكتبات | `found` |
| مفردات message-stanza-extension | 41.6 إلى 45.10 | دون تغيير باستثناء سلسلة واحدة غير محلولة (U9) | `found` |
| سلسلة توقيع APK | 48.10 إلى 2.27.2.2 | نفس بصمات الشهادات، ونفس ختم مصدر Google (القسم 6) | `found` |
| أنواع الرسائل المفحوصة عيّنيًا (`requestLocationMessage` و`eventInviteMessage` وأنواع مشرفي newsletter و`fastRatchetKeySenderKeyDistributionMessage` و`newsletterFollowerInviteMessageV2`) | 41.6 إلى 45.10 | دون تغيير | `found` |
| مجموعة عمليات `wamo` | 38.10 إلى 2.27.2.2 | 22 عملية في كل بناء؛ تدويرات `doc_id` فقط | `found` |

---

## 2. من 2.26.38.10 إلى 2.26.41.6 (بناء خط الأساس)

كان خط أساس المقارنة على القرص هو 2.26.36.1؛ ونسبة 38.10 هي `inferred` من أدلة 38.10 المُودَعة (U3). المصدر: research archive `Etc/whats-new-2.26.41.6/`.

### 2.1 الأعداد الرئيسية (من 36.1 إلى 41.6، `found`)

| البند | القيمة |
|---|---|
| مجلدات حزم smali الجديدة `com.whatsapp.*` | 206 |
| أنشطة (activities) manifest | من 813 إلى 861 (+84 اسمًا جديدًا، و36 محذوفًا؛ نحو 35 من المحذوفات هي إعادة هيكلة حزمة الإعدادات لا حذفًا) |
| manifest أخرى | +1 provider، +1 receiver، +3 services (واحدة نُقلت)، +3 `uses-permission`، +1 `<permission>` مُعلَن، +2 `<meta-data>` |
| مفاتيح `strings.xml` الجديدة / المحذوفة | 2015 / 582 |
| مدخلات `assets/` الجديدة | 2 (`vmvnc` و`api_key.txt`؛ لم يُقرأ ملف المفتاح) |
| بنك بوابات AB-prop المنطقية `u1` | من 564 إلى 575 (+11)؛ `u2` من 20744 إلى 20785؛ `u4` من 69 إلى 72؛ `u6` من 34 إلى 35 (أسماء البوابات `unknown`، المعرّفات الرقمية فقط) |

### 2.2 تجمعات الميزات الجديدة

| التجمع | الحزم / السطح | السلك (wire) وإمكانية الوصول | المستوى |
|---|---|---|---|
| وكيل Hatch / Muse + آلة وكيل المتصفح الافتراضية | `hatch.*`، `bot.agentspaces.*`، `bot.agentbrowser.*`، `bot.securecredentials.*`؛ حامل Noise-gateway، شهادة AMD SEV-SNP، مستوى تحكم `hatch-api.meta.ai`، بث noVNC | نقل منفصل مُصادَق عليه (attested)، لا يمكن لعميل طرف ثالث الوصول إليه؛ الإطار سابق لـ 41.6 (موجود في أدلة 38.10)، وبناء النقل جديد هنا | `found` (الحزم، manifest)، `inferred` (بناء المنشأ) |
| أسماء المستخدمين | `infra.usernames`، `.revocation` | عمليات `w:mex`: التوفر، الاقتراح، الإلغاء | `found` |
| إعادة تصميم كلمة المرور / passkey / 2SV / الجهاز الموثوق | `settings.ui.password`، `.passkeys`، `.trusteddevices`؛ `oauthaccountlinking.WaOAuthAccountLinkingActivity` | إعادة هيكلة الواجهة فوق سلك لم يتغيّر (كلمة المرور = OPAQUE، passkey = FIDO2)؛ ربط OAuth = WhatsApp كـ IdP للشركاء | `found` (الواجهة)، `inferred` (السلك لم يتغيّر) |
| Meta Saves | `metasaves.*` | استعلامات FOA المحفوظة عبر جسر WAFFLE، لا MEX عادي | `found` |
| طلبات الاتصال | `connectionrequests.*` | طلب الاتصال عبر جسر FOA | `found` |
| مجموعات التشغيل البيني 3P | `interopui.migration`؛ 7 عمليات interop MEX | معرّفات JID من نوع `@interop`؛ سطح السلك لم يتغيّر عن لقطة 2.26.26.4 | `found` |
| Events v2 | `eventsv2.*`، `chatinfo.event.*` | `eventInviteMessage` (الحقل 122) نما إلى 13 حقلًا، مع `status` الجديد (13)؛ 16 عملية `www` للأحداث | `found` |
| ترحيل القنوات + الجدولة | `newsletter.migration`، `.scheduling`، `.status.interactions` | `NewsletterMigrationDestinationsQuery` = `38792056207107698`؛ stanza للرسائل المجدولة | `found` |
| Limit Sharing (Advanced Chat Privacy v2) | `limitsharing.acp2` | app-state `SyncActionValue.acp2Setting` = 64؛ `Message.acp2SettingMessage` = 133 (ملاحظة research archive العميقة، لم يُعاد فحصها) | `found` (حسب research archive) |
| نسخ Labyrinth الاحتياطي | `labyrinth`، `labyrinth.sync` | 4 عمليات `www` لـ Labyrinth؛ التشفير أصلي (`labyrinth_wa_jni`) | `found`؛ المنشأ `inferred` عند 38.10 أو قبله |
| الاتصال بالأفاتار الترميزي | `calling.codecavatar` | يعيد استخدام إجراءات المكالمة `extension` رقم 79/81؛ مقيَّد بالعتاد | `found` (الحزمة)، `inferred` (الآلية) |
| Brazil Pix | `payments.brazilpay.*` | `BrGetMethods`، `BrSetDefaultCustomPaymentMethod`؛ و`p2ppills` هو حجز مواعيد | `found` |
| دفع Amazon Device Messaging | `infra.push.adm`؛ المستقبِل `AdmMessageReceiver`؛ الإذن `com.amazon.device.messaging.permission.RECEIVE` | نقل الدفع فقط | `found` |
| الإملاء الحي / النسخ الصوتي | `conversation.composer.livedictation.*`، `speechrecognition` | تعلّم آلي على الجهاز | `found` |
| الوارد ذو الأولوية، مركز جهات الاتصال، مبدّل الحسابات | `priorityinbox`، `contactshub`، `switcher.binding` | محلي بالعميل | `found` (الحزم)، `inferred` (النطاق) |
| الملصقات الصوتية، الملصقات المرحة | `stickers.sound.*`، `media.funstickers` | `StickerMessage.audio` = 26 كان موجودًا في 38.10، وليس إضافة في 41.6 | `found` |
| محرر Meta AI / Restyle | `metaai.ui.mediaeditor`، `PresetsFlowActivity` | GenAI على الخادم | `found` (الحزم) |
| متفرقات | `group.history`، `group.product.grouppermissions`، `ctwa.*`، `wamo.*`، `whatsappplus` (أهلية ترويج Meta، لا تعديل WAEnhancer)، `aura.*`، رفيق `orbit`، reCAPTCHA عند التسجيل، `FamilyAppsCredentialsProvider` | مختلط | `found` |

### 2.3 تغييرات Proto (من 38.10 إلى 41.6)

إجمالي (`found`): الرسائل من 1052 إلى 1061 (+9)، الحقول من 4864 إلى 4917 (+53)؛ 965 رسالة مطابَقة، 0 حقل محذوف. قوائم الإضافة/الإزالة لكل جانب هي ضجيج تعتيم (obfuscation) لأنواع مساعدة صغيرة متصادمة.

| المضيف (Host) | الحقل/الحقول الجديدة | المستوى |
|---|---|---|
| `Message` (المستوى الأعلى) | **136** `requestLocationMessage`، **137** `botGroupParticipantMessage` | `found` (الحقل)، `inferred` (أسماء المضيف والنوع) |
| بيانات CTWA plugin الوصفية | **35-41** `ctwaPromoResponseId` (bool)، `ctwaPromoOfferId`، `ctwaPromoAdEntryId`، `ctwaPromoResponseExpiresAtSeconds`، `ctwaPromoSchemaVersion` (uint64)، `ctwaPromoAdgroupId` (uint32)، 41 (الاسم غير مستعاد) | `found` |
| `HistorySync` | **23** `omittedConversations` (repeated msg)، **24** `omittedConversationsProvided` | `found` |
| `HistorySyncConfig` | **26** `supportUniversalReachChat`، **27** `supportOmittedConversationIndex` | `found` |
| على شكل `SyncActionValue` | **98** `bbProPendingCustomerBaseAction`، **99** `communityNestingStateAction` | `found` (الحقل)، `inferred` (المضيف) |
| `ContactAction` / `LidContactAction` | **7** / **4** `birthday` (string) | `found` |
| `PollAdditionalMetadata` | **3** `originalOptions` (repeated msg) | `found` |
| على شكل `EventInviteMessage` | **13** `status` (enum) | `found` (الحقل)، `inferred` (المضيف) |
| بيانات الفيديو الوصفية | **33** `dashManifestUrl` | `found` (الحقل)، `inferred` (المضيف) |
| أخرى | `supportsCompanionErrorTts` (13)، `companionErrorTts` (4)، حقول شجرة gradient-boost 6-8، `fileSize` (17)، `thumbnail` (5)، `resolvedSessionScopeForWam` (3)، `iosTrimmedPathsCount` (8) | `found` (الحقل)، `inferred` (المضيف) |

`fileSize` و`thumbnail` حقلان لسياق وكيل Meta AI، وليسا حقلي وسائط محادثة (ملاحظة research archive العميقة).

### 2.4 تغييرات `doc_id` (من 38.10 إلى 41.6)

| الكتالوج | العدد | المُضاف | المحذوف (يُبقى كغير مؤكد) | المُدوَّر |
|---|---|---|---|---|
| `mex` | 225 إلى 227 | `GetUnpauseWithoutFoaNonce`، `GroupMembershipRequestUpdate` = `29469157542702726`، `QueryMembershipApprovalRequests` = `28845604101745223` | `AddMultiAccountLink` | 4 |
| `www` | 213 إلى 220 | `BrGetMethods`، `BrSetDefaultCustomPaymentMethod`، `HatchCreateAbraLinkMutation`، `HatchGenAbraAccessTokenMutation`، `NewsletterMigrationDestinationsQuery`، 4 عمليات Labyrinth (`WaCreateLabyrinthBackupMutation`، `WaDeleteLabyrinthAccountMutation`، `WaRotateLabyrinthEpochMutation`، `WaUploadLabyrinthMessagesMutation`) | `WAGizmoPostMetadataQuery`، `WaAutofillDeleteContactData` | 13 |
| `facebook-schema` / `wamo` / `whatsapp-schema` | 15 / 22 / 52 | لا شيء | لا شيء | 2 / 1 / 3 |

### 2.5 المكتبات الأصلية والتوقيع عند 41.6

81 مكتبة في فهرس superpack (`found`، فهرس ساكن). لا توجد أدلة توقيع أو قناة لهذا البناء مسجَّلة في research archive (U1).

---

## 3. من 2.26.41.6 إلى 2.26.45.10 (نظير Business هو 2.26.45.7)

المصدر: research archive `Etc/whats-new-2.26.45.10/`. أُعيد بناء جانب 41.6 من شجرة smali الباقية لأن ملف APK الأصلي مفقود (U4).

### 3.1 فرق الحزم

| البند | القيمة |
|---|---|
| مجلدات الحزم `com.whatsapp.*` | 1847 إلى 1945 (14 شظية dex مقابل 13) |
| الجديد / المحذوف | 142 / 44 (صافي +98)، `found` (وجود المجلد) |
| محذوف لكن غير مُزال | على الأقل 3 من 4 مفحوصة عيّنيًا: `TransparencyReportsManager`، `DigitalCommerceEntityOperationHelper` (أُعيدت تسميته إلى تدفق `dcpiap/iap/consumer`)، `AccountsCenterErrorHandlerImpl`، `RichOrderImagesManager` تبقى كأصناف مدمجة بـ R8 في المجمّع المشوَّش المشترك (`found`، بقاء السلسلة الحرفية) |
| محذوف، دون دليل في أي اتجاه | نحو 39 من 44 (U6) |
| إعادات هيكلة محتملة | `hatch/computer` حلّت محلها `hatch/browsertasks` و`hatch/chatlist` و`hatch/cvm*` و`hatch/permissions` و`hatch/subscriptions`؛ و`ml` و`ml/v2/scheduler` إلى `ml/neural` الجديدة (`inferred`) |
| محذوف، الحالة غير معروفة | `infra/push/adm` (دفع ADM)، `metaai/threads`، `aihub/metaai/product/*` (U6) |

### 3.2 تجمعات الميزات الجديدة

| # | التجمع | الحزم | السطح الملموس | المستوى |
|---|---|---|---|---|
| 1 | طبقة منتج Hatch/Muse | `hatch/permissions`، `hatch/datacontrols`، `hatch/subscriptions`، `hatch/subscription/iap`، `hatch/browsertasks`، `hatch/chatlist`، `hatch/ideas/data` | نموذج منح/سحب لكل موصِّل (connector)؛ تصدير البيانات وإعادة التعيين واستيراد الذاكرة؛ خطط مدفوعة متدرجة بفوترة IAP؛ سجل مهام المتصفح مع لقطات شاشة؛ بطاقات أفكار مع `IdeaExecuteRequestWire` | `found` |
| 1a | PIN الخاص بـ CVM | `hatch/cvm`، `hatch/cvm/pin`، `libvesta_client_jni.so` الجديدة | الـ PIN هو كلمة مرور OPAQUE PAKE (+ تغليف ما بعد الكم) إلى `hatch-api.meta.ai/hatch/vesta-auth/*` لاستعادة هوية جهاز CVM واختيار شريحة SEV-SNP (`/hatch/cvm-chip-allowlist`، `/hatch/cvm-chip-selection`)؛ HTTPS عادي، لا قناة Noise المُصادَق عليها؛ **ليس خزنة بطاقات** (لا حقل بطاقة أو PAN أو فوترة) | `found` |
| 2 | جماهير مشاركة رقم الهاتف | `pnsharing`، `pnsharing/settings` | `UsernamePhoneNumberPrivacyUpdateMutation` (`whatsapp-android-mex`)؛ القوائم `allow_list` و`contact_exclude_list` و`deny_list` و`none`؛ مفتاح ذاكرة التخزين المؤقت `dhash` | `found` |
| 3 | حسابات المؤسسات | `orgs/ui/join`، `orgs/ui/invite`، `orgs/data/graphql/mex` | `OrgCheckDisplayName` (`www`)، `OrgVerifyEmailCode` (`mex`)؛ رمز الدعوة عبر referrer | `found` |
| 4 | الشراء داخل التطبيق / DCP | `dcpiap/iap/consumer` | `WamoSubGetComplianceInfo`؛ 5 عمليات `whatsapp-schema` جديدة (`IAC*`، `DCP*`)؛ Google Play Billing مغلَّف بـ `com.facebook.payments.dcp.xapp`؛ حقول الطلب مُتتبَّعة فقط لـ `DCPFulfillIAPTransactionsMutation` | `found` |
| 5 | واجهة Private Search | `privateai/privatesearch`، `searchui/search/psisearch` | نوع خيط محادثة البوت `PRIVATE_SEARCH`؛ الاستعلام يُرسل كرسالة بوت صادرة عادية (نفس آلية `WA_META_AI.md`)؛ حوسبة PSI/TEE تبقى أصلية (`libpsi.so`) | `found` |
| 6 | إرسال سمة لكل محادثة | `chattheme/send`، `conversationrow/chattheme`، `media/upload/newinfra/plugin/chatwallpaper` | تُرفع الخلفية كوسائط E2EE عبر منسّق الرفع العام؛ لا رسالة proto جديدة ولا عملية MEX | `found` (الإرسال)، حقل المضيف `unknown` (U11) |
| 7 | الموافقة على الانضمام للمجتمع | `community/product/joinapproval` | تُعنوَن المجتمعات بـ JID المجموعة؛ `QueryMembershipApprovalRequests`، `GroupMembershipRequestUpdate`؛ `JoinMembershipForm` جديد (جانب الإرسال `inferred`) | `found` / `inferred` |
| 8 | إعادة صياغة استئناف الحظر | `userban/data`، `userban/signals` | تسخين Play Integrity (`BanAppealPlayIntegrityPrewarmer`) قبل إرسال رمز `ban_appeal` | `found` |
| 9 | واجهة تحرير الاستطلاعات | `polls/ui/edit` | لا حقل proto جديد؛ إضافة خيار `inferred` أنها تمر عبر `pollAddOptionMessage` (121)؛ مسار إعادة التسمية/الإزالة `unknown` (U12) | `found` (الواجهة) |
| 10 | عدّاد نجوم newsletter | `newsletter/starcount` | `NewsletterCounterIncrement`، `NewsletterCounterDecrement` (`counter_type` = `STARS`، حتى 100 معرّف رسالة لكل مهمة، مجدولة بـ WorkManager) | `found` |
| 11 | PKI لرسائل البوت | `bot/infra/message/signature` | `FetchBotPKICRL` (الحقل `crl_name`، ذاكرة CRL المؤقتة مع `nextUpdate` والتراجع backoff)؛ العملية كانت موجودة في كتالوج 41.6 (مُدوَّرة)، وحزمة العميل فقط هي الجديدة | `found` |
| 12 | واجهة محفظة Meta Pay | `payments/mpwwallet` | واجهة عميل لعمليات `WaWallet*`؛ لم يُلتقط اسم عملية من الصنف | `found` (الواجهة) |
| 13 | موافقة الكفيل الأبوي للمراهقين | `vpc/sponsor` | شظايا الموافقة والرفض وتعذّر المراجعة؛ الرفض يبدأ عدًّا تنازليًا لحذف الحساب (`account_deletion_time_ms`)؛ توسيع اختصار "VPC" هو `inferred`؛ مسار الشبكة لم يُتتبَّع | `found` (الواجهة) |
| 14 | RPC موحَّدة للإبلاغ عن السبام | `reportinfra` | `SpamReportRepo` مع RPC واحدة لكل سطح (فرد، مجموعة، حالة قناة، حدث، newsletter، حالة)؛ السلسلة الحرفية لمسار الإرسال `unknown` | `found` |
| 15 | محلي بالعميل | `firstpartyotp`، `camera/dual`، `migration/transfer/*`، `fbusers/canonical/*`، `waffle/sso/graphql/ntaprofileinfo`، `work/publicidentity` | ورقة تأكيد OTP، التقاط بكاميرا مزدوجة، فك تشفير نقل متوازٍ، دورة حياة WAFFLE SSO | `found` (القراءة)، إمكانية الوصول `unknown` حيث لم تُلتقط عملية |

مسح اليتامى: 105 من 142 حزمة جديدة لم يسمّها التجميع الأول؛ أربع منها كبيرة (الصفوف 11-14)، ونحو 100 واجهة/بنية تحتية (الأسماء `found`، الدور `inferred`).

### 3.3 الأصول (Assets) وBusiness

| البند | النتيجة |
|---|---|
| `assets/vmvnc/` | عميل noVNC في WebView؛ الكود الأصلي يملك المقبس (Tigon، `Authorization: Bearer <jwt>`) ويمرّر RFB عبر كائن JS اسمه `AndroidVncBridge` (`found`)؛ يضيف تفاصيل الآلية، لا إمكانية الوصول |
| `assets/versioning/phoenix-features.json` | مخطط/DSL لمحرك قواعد (`pass`، `choice`، معرّفات `resource` مثل `send_fds_iq` و`open_bloks_screen_graphql`)، وليس جدول أعلام (`found`) |
| `npci_otp_rules.json` | قواعد regex لـ OTP الخاصة بـ UPI الهندي (`found`) |
| Business 2.26.45.7 مقابل consumer 45.10 | 4281 مقابل 3710 مسار حزمة smali؛ 45 جذر `com/whatsapp/*` خاصًا بـ Business فقط (away/greeting/quick-reply، تحرير التسميات، مصادقة الوكيل، إنشاء الإعلانات، تعايش Cloud-API، metabilling)؛ حزمة React Native + Fresco (88 مجلد `com/facebook/react` مقابل 0 في consumer)؛ 215 عملية `facebook-schema` خاصة بـ Business فقط؛ كتالوجا `mex` و`wamo` متطابقان؛ 5 مكتبات خاصة بـ Business فقط (`libreactnative.so`، `libappmodules.so`، `libimagepipeline.so`، `libwacomponents.so`، `libzstddecoder.so`)؛ لم يُقارَن proto الخاص بـ Business في هذا البناء (U22) |

### 3.4 Proto (من 41.6 إلى 45.10)

| المقياس | 41.6 | 45.10 |
|---|---:|---:|
| الرسائل | 1061 | 1089 (+28) |
| الحقول | 4917 | 5081 (+164): optional +144، repeated +17، oneof +2، map +1 |
| إخفاقات التحليل | 0 | 0 |

- لا حقل أُضيف أو أُزيل بين الرسائل المستقرة بنيويًا بعد تطبيع المراجع (`found`)؛ النمو حقيقي لكن لا يمكن نسبته إلى أنواع مسمّاة (U7).
- إضافة واحدة محلولة: **13** `recentConversationsOnDemandRequest` في `peerDataOperationRequestMessage` (المضيف `DKo`، صنف متداخل جديد `L8f`)، للجهاز الأساسي فقط، مقيَّدة بـ AB prop معطّل افتراضيًا (`found`). كان المستخرِج قد وسم `L8f` خطأً بـ `BwaInfo`.
- إشارات ضعيفة غير محلولة (`inferred`): الأسماء `Config` و`MessageHistoryMetadata` و`StatusAttribution` و`StatusAudienceMetadata` والـ enum `AudienceType` مفقودة في خرائط 45.10؛ ضمن حد ضجيج المطابِق (U7).
- سلسلة الخطأ `promptMessageKey` في `FMessageStopGeneration` غائبة في 45.10 (`found`)؛ أفضل تفسير `inferred`: انتقل stop-generation إلى GraphQL (`MetaAIStopGenerationMutation` في `com/meta/metaai/stopgeneration/` الجديدة غير المشوَّشة) (U10).

### 3.5 تغييرات `doc_id` (من 41.6 إلى 45.10، أربعة إصدارات)

| الكتالوج | العدد | المُضاف | المحذوف | المُدوَّر |
|---|---|---|---|---|
| `mex` | 227 إلى 242 | 15: `GetPreRegGroupSetupQuery`، `GetRegMethodsInfoQuery`، `GroupIntegritySignalsQuery`، `JoinMembershipForm`، `NewsletterCounterDecrement`، `NewsletterCounterIncrement`، `OrgSendEmailCode`، `OrgVerifyEmailCode`، `PnSharingPhoneNumberFetch`، `QueryGroupRootKey`، `QueryMembershipForm`، `SendPreRegGroupInvitesMutation`، `SuggestedInviteContacts`، `UsernamePhoneNumberPrivacyGetQuery`، `UsernamePhoneNumberPrivacyUpdateMutation` | 0 | 95 (42%) |
| `www` | 220 إلى 244 | 27: 5 `Org*` (`OrgCheckDisplayName`، `OrgCheckEmailEligibility`، `OrgInvitePreview`، `OrgJoin`، `OrgLeaveMutation`)؛ 3 للمحفظة (`WaWalletExperienceGateQuery`، `WaWalletServiceQuery`، `WaAutofillAcknowledgeWalletTerms`)؛ 4 `HatchSubscription*` + `HatchGenFrlPaymentsAccessTokenMutation` + `HatchRemoveAbraLinkMutation`؛ `CreateEventGroupChat`، `NotifyEventHostPushName`؛ `CreateScheduledStatus`، `ResolveScheduledStatus`؛ `WorkPublicContactInfoQuery`، `WorkPublicOrgInfoQuery`؛ `WaDeleteLabyrinthThreadsMutation`، `MaibaAssistanceEligibility`، `MetaConfigNameFetchMutation`، `AiProactiveCampaignSend`، `BackfillStorageBenefitMutation`، `BrResolvePaymentAccountLink`، `GetUpiP2mPaymentLinkMetadata` | 3 (فيديو GenAI Imagine: `AIImagineEditVideoStylesQuery`، `ImagineEditVideoMutation`، `ImagineVideoStatusQuery`) | 19 |
| `facebook-schema` | 15 إلى 17 | `AcDcCreateCanonicalDigitalCommerceNonce`، `BizAlertsOrdersDeprecationAlertMutation` | 0 | 1 |
| `wamo` | 22 | 0 | 0 | 2 |
| `whatsapp-schema` | 52 إلى 57 | `DCPFulfillIAPTransactionsMutation`، `DCPInternalSandboxCreateSessionMutation`، `IACQueryProductInfo`، `IACQuoteDisplay`، `IACSandboxPlatformMode` | 0 | 7 |

نسبة التدوير تفسَّر بفجوة الإصدارات الأربعة (`inferred`). قراءات وظائف العمليات الجديدة هي `inferred` ما لم تُتتبَّع في القسم 3.2.

### 3.6 المكتبات الأصلية والقياس عن بُعد (telemetry)

| البند | القيمة | المستوى |
|---|---|---|
| مجموعة المكتبات | 81 إلى 84؛ أُضيفت `librust.so` (5,178,480 B) و`libsigmux.so` (10,008 B) و`libvesta_client_jni.so` (15,888 B)؛ لم تُزَل أي مكتبة | `found` (فهرس ساكن) |
| المحتوى | 80 من 81 مكتبة مشتركة لها تجزئة محتوى جديدة؛ لا واحدة متطابقة بايت ببايت | `found` |
| تغيّرات الحجم (حسب الفهرس) | `libwhatsapp.so` من 13,921,640 إلى 8,588,696 B؛ `libwhatsappmerged.so` من 8,467,304 إلى 6,987,832 B؛ `libar-bundle5.so` -2.0 MB؛ `libctsmarttrim-frame-based-native.so` من 1,906,360 إلى 263,896 B؛ `libexecutorch.so` +430 KB | `inferred` (أحجام الفهرس تخالف أحجام device-oracle لـ `libwhatsapp.so`) |
| WAM اليومي | من 218 إلى 318 خانة رقمية (+100 معرّف، 0 محذوف)؛ هوية الحدث (المعرّف 1158) دون تغيير؛ 96 معرّفًا جديدًا (269-364) تُقرأ كعدّادات keystore / ترحيل بيانات الاعتماد، وإقران المعرّف بالاسم ملتبس | `found` (العدد)، `inferred` (كتلة `sg_*`) (U8) |
| مفردات stanza | `deprecated_lid_session` لم يعد موجودًا حرفيًا | `unknown` (U9) |

---

## 4. من 2.26.45.10 إلى 2.26.49.6 (بنايات الجسر)

قورنت فقط كتالوجات MEX وأعداد proto وفهرس superpack لهذه البنايات؛ لا يوجد مسح للحزم أو manifest أو الميزات في research archive (U5).

### 4.1 تغييرات `doc_id` لكل قفزة

| القفزة | `mex` | `www` | أخرى | أبرز الإضافات (`found`) |
|---|---|---|---|---|
| 45.10 إلى 47.6 | 242 إلى 247 (+5، 7 rot) | 244 إلى 256 (+13، -1، 7 rot) | `facebook-schema` 17 إلى 16 | `GetAccountEmailsOptInQuery`، `SetAccountEmailsOptInMutation`، `IplsLidVaultClientHello`، `IplsLidVaultHandshakeInit`، `QueryMembershipFormRequests`؛ `WassCreateGroupMuseMutation`، `OrgGet`، `HatchSubscriptionNativePurchaseStartMutation`، `HatchSubscriptionNativeTerminalMutation`، `HatchSubscriptionNameSaveMutation`، `GetCanonicalSubscriptionsAndFeatureFlags`، `GetUpiRecoveryConfiguration`، `WAMetaAiFetchReelQuery`، `WaReadAloudAudioStreamQuery`، `SupportChatAuthRefreshMutation`، `BrGeneratePaymentsDYIReport`، `BrDeletePaymentsDYIReport`؛ المحذوف `OrgMemberSearch` |
| 47.6 إلى 48.10 | 247 إلى 249 (+3، -1، 4 rot) | 256 إلى 275 (+19، 11 rot) | `facebook-schema` 16 إلى 17 | `VpcRequestConsent`، `VpcDecideConsent`، `VpcRedeemConsent` (موافقة المراهقين)؛ 10 عمليات `Caravan*` (الخطط، الدفع، معلومات التثبيت)؛ `HatchCvmWaitlistGetMutation`، `SendEventInviteSms`، `UpiRegister`، `NativeMLModelBatchedQuery`، `WAStatusTemplatesCatalogueQuery`، `WALiveEditingEffectQuery`، `AREffectCollectionMetadataQuery`، `CommerceMetadataTranslations`، `WdsAdoptionFetcherQuery`؛ المحذوف `GetSuggestedContacts` |
| 48.10 إلى 49.6 | 249 إلى 252 (+3، 2 rot) | 275 إلى 278 (+3، 9 rot) | `whatsapp-schema` 1 rot (`FetchMetaAiModes`) | `ManagedAccountAcknowledgeTransitionMutation`، `ManagedAccountGraduationLinkingQuery`، `ManagedAccountGraduationSetAgeExperienceMutation` (تخرّج العمر، `inferred`)؛ `HatchContactsMuseStatusQuery`، `WABloksGetLayoutQuery`، `WaVerifyDeepLinkQuery`؛ التدويرات تتركز في خطط Caravan والأحداث |

### 4.2 حقائق أخرى

| البند | النتيجة | المستوى |
|---|---|---|
| Superpack عند 47.x | حزمة من 85 مكتبة مفكوكة الضغط على الجهاز (علامة الحزمة `2.26.47.5:arm64-v8a`) استُخدمت لاختبار الاستخراج بايت ببايت | `found` |
| التوقيع عند 48.10 | v1 وv2 وv3 وv3.1 صحيحة، v4 خاطئة (لا `.idsig`)، SourceStamp صحيح | `found` |
| versionCodes | 48.10 = 264801000، 49.6 = 264900606 | `found` |
| Proto عند 49.6 | 1087 رسالة، 248 enum، 82 عنصرًا نائبًا `fieldN` | `found` |

---

## 5. من 2.26.49.6 إلى 2.27.2.2 (الحالي)

المصادر: research archive `Querys/graphql-diff-2.26.49.6-to-2.27.2.2.md`، فروقات proto، `native-libs/info.md` القسم "2.27.2.2 update"، `Etc/dev-beta-features-2.27.2.2/`. جداول كل عملية وكل مكتبة موجودة في التقارير المرتبطة؛ تُلخَّص هنا الفروقات فقط.

### 5.1 تغييرات `doc_id` (أعداد العمليات أُعيد فحصها في الأصول المشحونة: `mex` 260، `www` 288، `wamo` 22، `facebook-schema` 17)

| الكتالوج | 49.6 | 2.27.2.2 | المُضاف | المحذوف | المُدوَّر |
|---|---:|---:|---:|---:|---:|
| `mex` | 252 | 260 | 8 | 0 | 3 |
| `www` | 278 | 288 | 11 | 1 | 11 |
| `wamo` | 22 | 22 | 0 | 0 | 1 |
| `facebook-schema` | 17 | 17 | 0 | 0 | 1 |
| `whatsapp-schema` | 57 | 57 | 0 | 0 | 1 (`IACQuoteDisplay`) |

17 تدويرًا في المجموع. جداول `doc_id` القديمة/الجديدة: `WA_GRAPHQL_MEX_IDS.md` القسم 4.

| المجموعة | العمليات المُضافة | البوابة أو القراءة (البوابة/الافتراضي `found`، القراءة `inferred`) |
|---|---|---|
| MEX للمجموعات / المجتمعات | `GroupJoin`، `GroupRevokeAddRequests`، `GroupUpdateParticipantProperty`، `QueryCommunityParticipants`، `RemoveGroupParticipants` (`CreateGroup` مُدوَّرة) | استبدال MEX مرحلي لعمليات IQ الخاصة بالمجموعات؛ `GroupUpdateParticipantProperty` مقيَّدة بـ AB 45522 (الافتراضي false)؛ موضع استدعاء `GroupRevokeAddRequests` لم يُعثر عليه (U17) |
| ملصقات AI | `AiStickerImagineCreateMutation`، `AiStickerImagineEditMutation`، `AiStickersEntryEligibilityQuery` | البوابة AB 41928، الافتراضي false؛ أُزيلت `ImagineSpotlightMutation` (U16) |
| Group Muse | `WassCreateGroupMuseMemberTicketMutation`، `WassGetGroupMuseTrainingQuery`، `WassSetGroupMuseTrainingMutation` | بوابة مسار member-browser هي AB 33864، الافتراضي في الإنتاج false |
| تهيئة Muse | `HatchMuseInviteCodeGetMutation` | واصف البوابة 46337، false |
| المدفوعات | `CaravanContractQuery`، `CreateUpiBillCheckoutSession` | دفع فاتورة UPI للمستهلك فقط؛ بوابة Caravan هي AB 39622، الافتراضي false |
| Business | `BusinessHoldoutsQuery`، `BusinessHoldoutsExposeQuery` | ذراع FMX business holdout؛ البوابة AB 36764، الافتراضي false |
| الحساب / الإعداد | `GetAccountEmailStateQuery`، `GuestMetaConfigFetchMutation`، `WaBrowserPrivacyJurisdictions` | شارة الإعدادات؛ MobileConfig قبل التسجيل (`inferred`)؛ قائمة خصوصية المتصفح داخل التطبيق |

### 5.2 حالة الميزات في 2.27.2.2 (كلها معطّلة افتراضيًا؛ قيمة الخادم لكل حساب `unknown`، U18)

| الميزة | APK | الجديد في هذا البناء | الدليل |
|---|---|---|---|
| AI Stickers (`com.whatsapp.aistickers.creation`) | C + B | 3 عمليات؛ جِدّة حزمة الواجهة مقابل 49.6 `unknown` (U23) | الحزمة في كلا APK، البوابة AB 41928 |
| Caravan = "Travel eSIM" (`com.whatsapp.caravan`، 46 ملف smali) | C فقط | `CaravanContractQuery`، تدويران؛ العمليات العشر `Caravan*` ظهرت أول مرة عند 48.10 | البوابة AB 39622 + غير قاصر + أهلية الخادم |
| وكيل Group Muse (`bot.group.groupmuse`، `bot.wass.*`) | C + B | 3 عمليات؛ `WassCreateGroupMuseMutation` ظهرت أول مرة عند 47.6 | البوابتان 33864، 37866 |
| رمز دعوة Muse والترويج | C + B | `HatchMuseInviteCodeGetMutation`؛ أسباب الرفض مثل `under_18` و`business_app` و`companion_device` و`cvm_disabled` | الواصف 46337 |
| انتقال القنوات إلى المحادثات | C + B | آلة حالة العميل موثَّقة (`channels_folder`، `chats_review`، `chats_countdown_final_day`، `migration_complete`، `chats_rollback`، `rolled_back`)؛ العمليات تعود إلى 41.6 | البوابة AB 38695 |
| محادثة incognito مع Meta AI | C + B | الحالة موثَّقة | الواصف 29865 |
| Business holdouts | C + B | عمليتان | `BizIntegritySignalsManager` |
| الاتصال بالنظارات الذكية | C | حقول proto في رسالة `Call` للأجهزة القابلة للارتداء | الرابط العميق `whatsapp://smartglasses` |

### 5.3 تغييرات Proto

الطريقة: مطابقة توقيع مستقلة عن الأسماء. Consumer: 1046 متطابقة، 37 متغيّرة، 16 جديدة غير مطابَقة، 12 قديمة غير مطابَقة. Business: 924 / 30 / 15 / 11. الصفوف من نوع map (`configOverrides`، `threads`، `guestThreads`، `localSettings`، `subfield`، `parameters`، `messageKeys`) تظهر كمتغيّرة عندما يتغيّر نوع حامل map في المستخرِج؛ وهي ليست تغييرات سلك ما لم تُفحص صفًا صفًا (`found`، ملاحظة الطريقة).

| الحقل/الحقول | المضيف (معرّف 2.27.2.2) | القراءة | المستوى |
|---|---|---|---|
| `SyncActionValue` **103** `teeClusterAssignmentAction`، **104** `channelsFolderChatPreferenceAction`، **105** `labelScheduleAction` | `PXV` (Business `C0375F1n`) | تعيين عنقود TEE (سلسلة `tier` جديدة على الإجراء، enum العميل فقط `DEBUG` و`RC`)، تفضيل مجلد القنوات، جداول القوائم (كتم/إخفاء خارج الساعات) | `found` (الحقول)، `inferred` (الدلالات) |
| `Message` **35** `albumId` (bytes)، **36** `albumIndex`، **37** `albumCount` | `PXT` | معرّفات تجميع الألبوم؛ واجهة الألبوم كانت موجودة سابقًا | `found` |
| **46** `responsePartMetadata`، **47** `promptTemplateMetadata`، **48** `streamPhase` (enum) | `C0257DAw` | بيانات وصفية لبث استجابة GenAI (`inferred`) | `found` (الحقول)، المضيف `unknown` (U24) |
| **22** `senderDeviceId` (uint32) | `C0488PYn` | المضيف غير محلول | `found`، المضيف `unknown` (U24) |
| حالة Agent / Hatch: **20** `agentStateRootKey` (bytes)، **9** `admissionRefusalReason`، **10** `agentStateRootStatus`، **4** `activationVariant`، **4** `handoffSkip`، **6** `sentByAgentPairingId` | `C0477PYc`، `C0479PYe`، `D83`، `PWQ`، `C28Y` | جذر حالة الوكيل ورسائل القبول (`inferred`) | `found` (الحقول) |
| ملف المصافحة / المصادقة: **12** `serverAuthProfile`، **6** `altKey`، **8** `certificateProfile`، **4** `offeredSuite` | `C1lg`، `C28Z`، `C0170D7k` | أسماء فقط | `found` (الحقول)، الدور `unknown` |
| الاتصال بالنظارات الذكية: `Call` **19** `hfpGatewayMac`، **20** `hfpCompanionMac`؛ **16/17** نفس عناوين MAC في `DAM`؛ **7** `hostRestoresCamera` (`D9N`)؛ **14** `calleeIdType` (`DAB`)؛ **3** `predefinedCallId` (`D6I`)؛ **12** `phoneOffline` (`PXH`) | كما هو مذكور | محرك المكالمات للأجهزة القابلة للارتداء | `found` |
| **70** `unreadReplyToMyMessageCount` (`C0241DAd`)، **7** `isGroup` (`C0448PWz`)، **4** `channelsFolder` (`C0171D7l`)، **3** `sortOrder` (`PW4`) | كما هو مذكور | عدّادات وأعلام؛ لا واجهة مظلمة وُجدت للعدّاد | `found` |

المعرّفات المشوَّشة تدور لكل بناء: المعرّفات أعلاه صالحة لـ 2.27.2.2 فقط ويجب ألا تُطابَق بمعرّفات 49.6 إلا عبر فرق التوقيع.

### 5.4 المكتبات الأصلية (من 84 إلى 89: 63 متغيّرة، 20 متطابقة، 6 جديدة، 1 محذوفة)

الأحكام: 20 متطابقة، 33 إعادة بناء فقط، 26 طفيفة، 4 جوهرية، 6 جديدة (`found` لفروقات ELF و`nm` و`strings`، `inferred` للمطابقة على مستوى الدالة). التفاصيل لكل مكتبة: `WA_NATIVE_LIBS.md` القسم 3.

| التغيير | المكتبات |
|---|---|
| جوهري | `libar-bundle5.so` (أصغر بنحو 24%، نُقل كود الكاميرا/IGLU خارجها)، `librust.so` (اختفى مُحقِّق شهادة hatch، واجهة JNI لمُبادِر Shortcake/PQ-v3 مع ربط AAD، من 538 إلى 498 تصديرة)، `libwasafe.so` (من 12,960 إلى 21,608 B؛ صار stub الـ `WASafeSignalsPrepare` مسبارًا للآلة الافتراضية/المحاكي)، `libwhatsappmerged.so` (ملف Noise PQ الهجين، تسميات noise-auth الخاصة بـ hatch من v1 إلى v2، واجهة مُحقِّق SEV وقائمة السماح للشرائح) |
| جديد | `libar-bundle6.so`، `libar-bundle7.so`، `libavif_utils_wa.so`، `libdgw-tigon-service.so`، `libmlock.so`، `libtranscription_executorch.so` |
| محذوف | `libwa_sandboxed_gifimage.so` (السبب غير معروف، U15)؛ أما `libfb_sqlite_3530200.so` و`libminscompiler-jni.so` فكانتا قد اختفتا عند 49.6 |
| سلسلة الأدوات (Toolchain) | اكتسبت مكتبات كثيرة `.note.gnu.property` لـ AArch64 BTI/PAC وأجزاء PLT من نوع `bti c` (تُحتسب كإعادة بناء فقط) |
| ترقيات المكتبات المضمَّنة | {fmt} من v9 إلى v12 (`libar-bundle3`، `libar-bundle4`، `libctsmarttrim-frame-based-native`، `libgraphicsengine-arengineservices-whatsappservicehost-native`)، نواة dav1d 1.5.1، شبكة CSS في Yoga |

مكتبات Business الأصلية في 2.27.2.2 معبّأة في superpack ولم تُفكّ (U13).

### 5.5 Business في 2.27.2.2

| البند | القيمة | المستوى |
|---|---|---|
| مكونات manifest | consumer 1123، Business 1305؛ Business فقط 306، consumer فقط 124 | `found` |
| عمليات GraphQL المحفوظة (كل الأصول) | consumer 587، Business 793؛ Business فقط 234، consumer فقط 28 | `found` |
| رموز AB المقروءة عبر `A1J` | consumer 4548، Business 4796؛ مشتركة 4250، Business فقط 546، consumer فقط 298 | `found` (الرموز)، `inferred` (الأسماء من كتالوج 2.26.35.8) |
| جداول AB الافتراضية المترجمة | متطابقة لكل رمز باستثناء 45720 (consumer فقط، int 20، لم يُعثر على قارئ) | `found` |
| سطح التطوير الخاص بـ Business فقط | React Native `DevSettingsActivity` (`exported=false`، بلا launcher، تُحمَّل الحزمة من assets) | `found` |
| أصل Business `mex` مقابل consumer | متطابق بايت ببايت عند 49.5؛ لم يُعاد مقارنته عند 2.27.2.2 (U14) | `found` / `unknown` |

---

## 6. حقائق البناء والتوقيع والقناة عبر الإصدارات

أُعيد تشغيل `apksigner verify` هنا على `base.apk` لـ consumer وBusiness بإصدار 2.27.2.2؛ وعمود 48.10 هو تحقق research archive السابق.

| الحقيقة | 2.26.48.10 consumer | 2.27.2.2 consumer | 2.27.2.2 Business | المستوى |
|---|---|---|---|---|
| المخططات المتحقَّق منها | v1 وv2 وv3 وv3.1 صحيحة؛ v4 خاطئة | نفسه | نفسه | `found` |
| الموقِّع، SDK 33+ | `CN=WhatsApp LLC`، SHA-256 للشهادة `fb920d38...f4a6c2` | نفسه | نفسه | `found` |
| الموقِّع، SDK 24-32 (سلسلة v3) | `CN=Brian Acton`، SHA-256 للشهادة `3987d043...5d44` | نفسه | نفسه | `found` |
| ختم مصدر Google | SHA-256 للشهادة `3257d599...bd6d` | نفسه | نفسه | `found` |
| Debuggable / `testOnly` / أكواد المتصل السرية | n/a | false / لا شيء / لا شيء | false / لا شيء / لا شيء | `found` |
| قناة الإصدار | n/a | `release_channel=beta`، `app_build=beta`، شاشة About تعرض "Version 2.27.2.2 (Beta)" | نفسه | `found` |
| وقت البناء المترجَم / الانتهاء | n/a | 2026-12-16 06:05:08 UTC / 2027-02-01 06:05:08 UTC (47 يومًا) | الانتهاء 06:06:54 UTC (+106 ثانية) | `found` |
| أولوية الانتهاء | n/a | التفضيل `software_forced_expiration`، ثم `client_expiration_time`، ثم الثابت المترجَم؛ يستطيع الخادم الفرض عبر سبب تسجيل الدخول 405 | نفسه | `found` |
| الاشتراك في الوصول المبكر | n/a | صف في الإعدادات مقيَّد بـ AB 22039 (الافتراضي false)؛ مجموعة Oxygen `wa_public_beta` | مُعطَّل (stubbed) | `found` |

- لا تغيير في التوقيع بين 48.10 و2.27.2.2 (`found`). لم تُفحص شهادات 41.6 و45.10 و47.6 و49.6 (U21).
- مقابل 2.25.20.83 (`app_build=release`) الذي كان انتهاؤه = البناء + (90 + k) يومًا مع تذبذب مرتبط برقم الهاتف، فإن 2.27.2.2 له ثابت واحد هو 47 يومًا بعد وقت البناء (`found`، حساب)؛ وقراءة قناة beta هي `inferred`.
- يحمل حوار البناء المنتهي دائمًا زر "Leave Testing Program" (`https://play.google.com/apps/testing/<package>`)؛ والكود مشترك مع 2.25.20.83، لذا فهو ليس دليلًا على مسار Play beta (`found`).
- فحص مثبِّت Play (`getInstallerPackageName` يساوي `com.android.vending`) يغذي مثبِّت الوحدات عند الطلب؛ وسلوك البنايات المثبَّتة جانبيًا (sideloaded) هو `inferred`.

---

## 7. الادعاءات المُستبدلة والمصحَّحة

| الادعاء السابق | وسم الإصدار | التصحيح | المكان |
|---|---|---|---|
| `hatch/cvm` هو خزنة بطاقات افتراضية مقيَّدة بـ PIN | ملخص `features.md` لـ 45.10 | CVM هو استعادة هوية الجهاز / شهادة الشريحة بـ OPAQUE PAKE؛ لا حقل بطاقة | research archive `deep-hatch-cvm.md` |
| رسالة proto جديدة `BwaInfo` | فرق proto لـ 45.10 | وسم خاطئ من المطابِق؛ هي الحقل 13 من `peerDataOperationRequestMessage` | تحقق يدوي، `found` |
| سمة المحادثة مرتبطة بـ `BwaInfo` | `features.md` لـ 45.10 | أُزيلت الإحالة المرجعية؛ لا علاقة | research archive `features.md` القسم 6 |
| Meta Saves وطلبات الاتصال هما MEX عادي | المرور الأول لـ 41.6 | ستة استعلامات FOA محفوظة عبر جسر WAFFLE | research archive `deep/meta-saves-and-connections.md` |
| `fileSize` و`thumbnail` حقلا وسائط محادثة | فرق proto لـ 41.6 | حقلا سياق وكيل Meta AI | research archive `deep/media-and-creation.md` |
| `StickerMessage.audio` إضافة في 41.6 | 41.6 | الـ oneof كان موجودًا في 38.10 | research archive `deep/media-and-creation.md` |
| `p2ppills` ينتمي إلى المدفوعات | المرور الأول لـ 41.6 | حجز مواعيد | research archive `deep/payments.md` |
| Private Search أصلي/TEE فقط | `features.md` لـ 45.10 | إرسال الاستعلام رسالة بوت-محادثة عادية؛ وحوسبة PSI فقط هي الأصلية | research archive `deep/private-search-ui.md` |
| كل الحزم الـ 44 المحذوفة هي عمليات حذف | 45.10 | 3 على الأقل هي عمليات دمج R8 | research archive `features.md` قسم المحذوف |
| أعداد رسائل proto عند 47.6 و48.10 تعكس تغييرًا حقيقيًا | 47.6، 48.10 | artifacts فجوات فك التجميع | research archive `NOTE.md` لكل بناء |

---

## 8. روابط متقاطعة

| الموضوع | التقرير |
|---|---|
| كل `doc_id` وجداول 49.6 إلى 2.27.2.2 | `WA_GRAPHQL_MEX_IDS.md` |
| أدوار كل مكتبة وتغييرات 2.27.2.2 | `WA_NATIVE_LIBS.md` |
| ميزات beta وdebug والمطوّر والمظلمة في 2.27.2.2 | `WA_DEV_BETA_FEATURES.md` |
| وكيل Hatch/Muse، CVM/Vesta، نقل VM | `WA_HATCH_MUSE.md` |
| سطح تطبيق Business | `WA_BUSINESS_APP.md` |
| أسماء المستخدمين وخصوصية رقم الهاتف | `WA_USERNAME.md` |
| القنوات (الترحيل، الجدولة، عدّاد النجوم) | `WA_CHANNELS_NEWSLETTERS.md` |
| Events v2 | `WA_EVENTS.md` |
| سجل المجموعات، المجتمعات، الموافقة على الانضمام | `WA_GROUP_HISTORY.md`، `WA_GROUPS_AND_COMMUNITIES.md` |
| حسابات المؤسسات | `WA_ORG_ACCOUNTS.md` |
| موافقة المراهقين | `WA_TEEN_ACCOUNTS.md` |
| استئناف الحظر وRPC الإبلاغ عن السبام | `WA_BAN_SYSTEM_DEEP_EN.md`، `WA_REPORTING.md` |
| سلك محادثة بوت Meta AI، إرسال Private Search | `WA_META_AI.md` |
| إجراءات app-state (`SyncActionValue` 98-105) | `WA_APPSTATE_SYNC.md` |
| سلامة العميل، WAFFLE، `libwasafe` | `WA_CLIENT_INTEGRITY.md` |
| المدفوعات، Pix، UPI، IAP | `WA_PAYMENTS.md` |
| قياس WAM عن بُعد | `WA_WAM_ANALYTICS.md` |
| مجموعات التشغيل البيني | `WA_INTEROP.md` |
| الملصقات | `WA_STICKERS.md` |
| الاستطلاعات | `WA_POLLS.md` |
| رفع وسائط سمة المحادثة | `WA_MEDIA_UPLOAD.md` |

---

## 9. ملاحظات / حدود

- تحليل ساكن فقط (apktool smali، الأصول، `apksigner`، `nm`، `strings`). لا صف `tested`؛ لا شيء هنا ملاحظة لحركة المرور.
- المعرّفات المشوَّشة (`PXV`، `DKo`، `L8f`) تدور لكل بناء وصالحة فقط للإصدار الموسوم بجانبها.
- إصدار الترويسة 2.27.2.2 يعكس الأجزاء التي أُعيد فحصها هنا (التوقيع، `apktool.yml`، أعداد عمليات الأصول). الأقسام الأقدم تحمل وسم بنائها وأُخذت من أدلة research archive دون إعادة اشتقاق؛ والملاحظات العميقة مثل `acp2Setting` = 64 لم تُعاد مقابل APK.
- أحكام المكتبات الأصلية على مستوى الدالة تأتي من مطابقة البصمات (الحجم، callees، السلاسل) وتبالغ في التغيير الحقيقي؛ وحقائق مستوى ELF هي `found`.
- صفوف ميزات 2.27.2.2 تصف الكود والقيم الافتراضية المترجمة، لا الطرح (rollout). قيمة الخادم لكل AB prop لكل حساب هي `unknown`.
- المستوى `found` للأرقام المصدرها research archive يعني أن research archive سجّلها كـ found؛ ولم يعد هذا التقرير اشتقاقها.

### 9.1 بنود غير معروفة / غير متحقَّق منها

| # | البند | سبب بقائه مفتوحًا |
|---|---|---|
| U1 | versionCode والتوقيع وقناة الإصدار لـ 41.6 و45.10 و47.6 | غير مسجَّلة في research archive؛ ملفات APK حلّ محلها غيرها |
| U2 | البنايات من 2.26.42.x إلى 2.26.44.x و2.26.46.x | لم تُحلَّل قط؛ فروقات 41.6 إلى 45.10 و45.10 إلى 47.6 تمتد عبرها |
| U3 | نسبة البناء من 38.10 إلى 41.6 | ملف APK لـ 38.10 غير موجود على القرص؛ `inferred` من الأدلة المُودَعة |
| U4 | فرق مكونات manifest و`strings.xml` من 41.6 إلى 45.10 | لا manifest أو موارد لـ 41.6 باقية |
| U5 | فرق الحزم/manifest/السلاسل من 45.10 إلى 49.6 ومن 49.6 إلى 2.27.2.2 | لم يُجرَ؛ صفوف ميزات 2.27.2.2 من مسح dev/beta لا من فرق حزم |
| U6 | محذوف مقابل منقول لنحو 39 من 44 حزمة محذوفة (بما فيها `infra/push/adm` و`metaai/threads` و`aihub/metaai/product/*`) | لم يُجرَ ربط بخلَف |
| U7 | نسبة +28 رسالة و+164 حقلًا (من 41.6 إلى 45.10)؛ أربعة أسماء مفقودة؛ `AudienceType` | ضجيج تعتيم، حدود المستخرِج |
| U8 | إقران معرّف-اسم WAM لكتلة `sg_*` (96 معرّفًا) | عدم تطابق العدّين 97 مقابل 92 |
| U9 | غياب `deprecated_lid_session` عند 45.10 | لم يُفكَّك معالج stanza-extension |
| U10 | هل مسار السلك القديم `FMessageStopGeneration` كود ميت | الصنف لا يمكن بلوغه من معلومات التنقيح |
| U11 | حقل `Message` المضيف الذي يحمل خلفية سمة المحادثة | لم يُثبَّت |
| U12 | بدائية السلك لإعادة تسمية الاستطلاع وإزالة الخيار | موزّع النقر غير محلول |
| U13 | المكتبات الأصلية لـ Business 2.27.2.2 | superpack غير مفكوك |
| U14 | أصل Business `mex` عند 2.27.2.2 مقابل consumer | قورن عند 49.5 فقط؛ لم تُقارَن أصول Business الأخرى |
| U15 | لماذا غادرت `libwa_sandboxed_gifimage.so` | لم يُحدَّد خلَف |
| U16 | لماذا غادرت `ImagineSpotlightMutation` | إعادة تسمية أو دمج أو نقل للخادم غير محدَّد |
| U17 | موضع استدعاء `GroupRevokeAddRequests` | لا نتيجة `const-string` |
| U18 | حالة طرح الخادم لكل الميزات المظلمة في 2.27.2.2 | ساكن فقط |
| U19 | فرق المكتبات من 47.5 (85 مكتبة) إلى 49.6 (84 مكتبة) | غير مفصَّل |
| U20 | فرق proto مباشر من 45.10 إلى 49.6 | أعداد 47.6 و48.10 artifacts؛ لا فرق متسلسل مُدَّعى |
| U21 | شهادة توقيع 41.6 و45.10 و47.6 و49.6 | تم التحقق من 48.10 (research archive) و2.27.2.2 (هذا التقرير) فقط |
| U22 | proto الخاص بـ Business عند 2.26.45.7 | لم يُبنَ مخطط Business حينها |
| U23 | جِدّة حزمة واجهة AI Stickers وGroup Muse مقابل 49.6 | العمليات فقط قورنت |
| U24 | أسماء أصناف المضيف لحقول proto 46-48 و22 في 2.27.2.2 | غير محلولة في smali |
