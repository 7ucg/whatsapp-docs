<!-- src-sha1: 7d4c0a0dd8bcb32b5d03a50e46a21d16f761bb50 -->
# WhatsApp عقد XML (Stanzas) — Full RE Report
**الإصدار:** واجهة WhatsApp Web `2.3000.1046183720` (استخراج `wa-spec` لـ `xml-stanzas`) + أشجار عقد WhatsApp Android `2.26.20.8`، وأُعيد التحقق من سلاسل xmlns الحرفية حتى `2.26.41.6` | **التاريخ:** 2026-12-03
**النطاق:** طبقة سلك XMPP الثنائي (بروتوكول stanza المنقول عبر نفق Noise)، فهرس عمليات Smax RPC IQ الخاص بـ WhatsApp Web، جدول توزيع stanza الذي يدفعه الخادم في WhatsApp Web، كتالوج نطاقات `xmlns` في WhatsApp Android، بروتوكول stanza الخاص بمكالمات VoIP ‏`<call>` على Android، مزامنة حالة التطبيق SyncD، اقتران الجهاز المرافق، نطاقات المدفوعات/WAM/التشفير/شروط الخدمة/تقارير الأخطاء، الفروق بين النطاقات/الإصدارات عبر المنصّتين (الويب مقابل Android)

---

## 1. نظرة عامة

بروتوكول السلك الخاص بـ WhatsApp أسفل نقل Noise هو شجرة "stanza" شبيهة بـ XMPP الثنائي (وسم + سمات + أبناء، الشكل نفسه عبر كل منصّة عميل). يجمع هذا التقرير بين موضوعي research archive يوثّقان هذه الطبقة من منصّتَي عميل مختلفتين وخطّي استخراج مستقلّين:

| السطح | المنصّة | الاستخراج | فئة الدليل | الإصدار |
|---|---|---|---|---|
| فهرس عمليات Smax RPC IQ (194 عملية) | WhatsApp Web | مسح AST لحزمة JS قابلة للقراءة (`wa-spec` `packages/xml/`) | `found in` (never `tested on`) | `2.3000.1046183720` |
| جدول توزيع stanza المدفوع من الخادم (15 وسمًا جذريًا) | WhatsApp Web | خط الاستخراج نفسه، مسح أمري (imperative) للمعالجات | `found in` (never `tested on`) | `2.3000.1046183720` |
| كتالوج نطاقات `xmlns` + أشجار عقد تفصيلية | WhatsApp Android | تفكيك ساكن بـ JADX/Kotlin | `found in` (never `tested on`) | `2.26.20.8` (أشجار العقد)، وأُعيد فحص سلاسل النطاقات الحرفية في `2.26.37.6`/`2.26.38.10`/`2.26.41.6` |

كلاهما دليل **ساكن بالكامل**: لم تُلتقط أي حركة شبكة، ولم تُرسَل أو تُستقبَل أي stanza من/إلى خادم فعلي على أي من المنصّتين. كل ما يرد أدناه `found in` المصدر (حزمة JS أو APK مُفكَّك) ما لم يُوسَم صريحًا بـ `inferred` أو `unknown`. تستخدم المنصّتان **مخطّطَي ترقيم إصدار مستقلّين** — لا شيء في هذا التقرير يقارن رقم إصدار الويب برقم إصدار Android؛ وحيث يوثّق كلاهما السطح المفهومي نفسه (وأوضح مثال stanza الـ `<call>`/`call`)، تُذكَر الإحالة المتقاطعة ضمن السياق، لا مدموجة في ادعاء واحد.

---

## 2. WhatsApp Web — فهرس عمليات Smax RPC IQ

### 2.1 طريقة الاستخراج

`found in` ملف README الخاص بحزمة `wa-spec` نفسها. يمسح المستخرج كل وحدة `WASmax*RPC` في حزمة WhatsApp Web التي تُعاد بناؤها يوميًا. يربط كل RPC:

- بانِي واحد من نوع `WASmaxOut*Request` — يستدعي `smax(tag, attrs, ...children)` (`smax` = `WAWap.wap`) بمحوّلات سمات مُنمَّطة: `WAWap.CUSTOM_STRING`، `INT`، `LONG_INT`، `USER_JID`، `DEVICE_JID`، `GROUP_JID`، `NEWSLETTER_JID`، ويمكن تغليفها اختياريًا بـ `OPTIONAL(coercer, val)`.
- N من المحلِّلات (parsers) من نوع `WASmaxIn*Response*` — تستخدم أساسيات `WASmaxParseUtils.*` (`assertTag`، `attrString`، `attrInt`، `attrStringEnum`، `optionalChildWithTag`، `mapChildrenWithTag(...,min,max,...)`، `contentBytes`، …) لفك ترميز رد الخادم.
- أغلفة مزج (mixin) من نوع `*BaseIQ<Type>RequestMixin` — تُتبَع لاستخلاص السمات المحقونة (`id: generateId()`، النوع `get`/`set`).
- يرسل ربط RPC عبر `WAComms.sendSmaxStanza`، ويُرجع أول صيغة محلِّل تكون `.success` فيها صحيحة.

تستخدم stanzas غير IQ (المدفوعة من الخادم) مسار استخلاص مختلفًا — انظر §3.

### 2.2 حجم الفهرس

**194 عملية** موجودة في `index.json` لهذا البناء (المفتاح الأعلى `operations`). يذكر README الخاص بالحزمة نفسها، محسوبًا لكل وحدة بدل كل عملية مسمّاة: 121 تسجيل RPC ← 102 شجرة طلب + 285 شجرة رد/وارد، 3541 سمة، 34 xmlns، عبر فهرس IQ. هذه **نفس الفهرس بدقّة مختلفة**، لا تناقضًا — `found in`.

### 2.3 مثال محلول — `CompanionHello`

`found in`. الوحدة `WASmaxMdCompanionHelloRPC`، الوسم الجذري `iq`، xmlns ‏`md`، النوع `set`. مصافحة اقتران الجهاز المرافق عبر رمز QR/رابط الربط؛ مبنيّة عبر المزج `WASmaxOutMdBaseIQSetRequestMixin`.

```
iq[id=<generated stanzaId>, to="s.whatsapp.net", type="set", xmlns="md"]
  link_code_companion_reg[stage="companion_hello", jid=<userJid, arg t>,
                           contact_point_type=<string, arg t>,
                           contact_point_value=<string, arg n>,
                           should_show_push_notification=<bool?, arg a>]   (min=1 max=1)
    link_code_pairing_wrapped_companion_ephemeral_pub   (presence-only, no content typed)
    companion_server_auth_key_pub                       (presence-only)
    companion_platform_id[]content=bytes                (min=1 max=1)
    companion_platform_display                          (presence-only)
    link_code_pairing_nonce                              (OPTIONAL_CHILD, min=0 max=1)
```

الردود (صيغتان، تطابقان المثال الخاص بـ README): `WASmaxInMdCompanionHelloResponseError` (السمات `from`: jid، `id`: stanzaId، بالإضافة إلى نص الخطأ) وصيغة نجاح `NotifyCompanion`.

### 2.4 مثال محلول — `GetGroupInfo`

`found in`. الوحدة `WASmaxGroupsGetGroupInfoRPC`، الوسم الجذري `iq`، xmlns ‏`w:g2`، النوع `get`؛ المزج `WASmaxOutGroupsBaseGetGroupMixin`.

```
iq[id=<generated stanzaId>, to=<groupJid, arg t>, type="get", xmlns="w:g2"]
  query[request=<string, arg t>, phash=<string?, arg r>]   (min=1 max=1)
    add_request[admin=<userJid>, code=<string>, expiration=<int>]   (OPTIONAL_CHILD, min=0 max=1)
```

الردود (3 صيغ): `WASmaxInGroupsGetGroupInfoResponseClientError` / `...ServerError` / `...Success`. شجرة `Success` (بيانات المجموعة الوصفية الكاملة — المشاركون، الموضوع، الإنشاء، الوصف، إعدادات الزوال) موجودة في `index.json` لكنها لم تُستنسَخ في ملف research archive (**unknown** التفصيل بعد هذه الإشارة).

---

## 3. WhatsApp Web — جدول توزيع stanza المدفوع من الخادم

### 3.1 التوزيع بحسب الوسم الجذري

`found in`. كل ما *يستلمه* العميل فقط، يُوجَّه عبر switch الخارجي في `WAWebCommsHandleLoggedInStanza` بحسب الوسم الجذري. يحتوي `index.json` لهذا البناء (المفتاح `stanzas`) على **15 إدخال وسم جذري**:

| الوسم الجذري | مُمَيَّز (Discriminated)؟ |
|---|---|
| `ack` | لا |
| `call` | دمج `__variants` (24 اتجاهًا، انظر §3.4) |
| `chatstate` | دمج `__variants` |
| `error` | لا |
| `failure` | لا |
| `ib` | لا |
| `iq` | `discriminator` + خريطة `variants` |
| `message` | `discriminator` + خريطة `variants` |
| `notification` | `discriminator` (`type`) + خريطة `variants` (29 صيغة، انظر §3.2) |
| `presence` | دمج `__variants` |
| `receipt` | `discriminator` (`type`) + خريطة `variants` (انظر §3.3) |
| `status` | لا |
| `stream:error` | لا |
| `success` | لا |
| `xmlstreamend` | `noSchema: true` — علامة إغلاق التدفق (stream-close)، تُسجَّل/يُرسَل إيصال بها، بلا حمولة (`found in`) |

العدد الإجمالي الذي يذكره README نفسه لهذا السطح، محسوبًا لكل وحدة معالج بدل كل وسم جذري: 13 وسمًا جذريًا موزَّعًا / 37 صيغة فرعية / 46 شجرة معالج مُستخرَجة — نفس الفهرس بدقّة مختلفة (`found in`).

تُستخلَص معالجات غير IQ بمسح جدول التوزيع، وبحسب كل وحدة `WAWebHandle*`، بتمييز أحد ثلاثة أساليب تحليل: مصنع `WADeprecatedWapParser`، أو سلسلة طرق مضمَّنة من نوع `ParsableWapNode` (‏`.attrString`، `.maybeChild`، `.forEachChildWithTag`)، أو التفويض إلى `receive*RPC` من Smax (يُسجَّل كـ `delegatesToRPC`، فيعيش المخطط في فهرس §2 بدل تكراره). تُحَل مجموعات قيم التعداد في موضعها بتتبّع مراجع `attrStringEnum`/`attrEnum`/`contentStringEnum` رجوعًا إلى جدولها على مستوى الوحدة (`WASmaxIn*Enums`، أو كائن `Common` على جانب المعالج، أو مصنع `$InternalEnum`/`$Mirrored` مُغلَّف) — `enumValues` في التمثيل الوسيط هي قوائم مُحلَّلة فعلية، لا أسماء مرجعية (`found in`).

**تنبيه، منقول من المصدر دون تخفيف:** مخططات غير IQ هي رصد ميداني بأفضل جهد، لا مواصفة صارمة. يُستنتَج الإلزامي من الاختياري من صيغة الوصول (`attrX` مقابل `maybeAttrX`)؛ وتُستنتَج العددية (cardinality) من أنماط استدعاء `forEachChildWithTag`/`mapChildrenWithTag`. عامِل فهرس IQ في §2 بصفته الأكثر صرامة بين السطحين.

### 3.2 `notification` — توزيع بـ 29 اتجاهًا

`found in`. المُمَيِّز `type`، الصيغ: `account_sync`، `business`، `companion_reg_refresh`، `contacts`، `devices`، `digital_commerce_subscription`، `disappearing_mode`، `encrypt` (+ `encrypt/digest`، `encrypt/identity`، `encrypt/pq_count`)، `fb:update`، `hosted`، `link_code_companion_reg`، `mediaretry`، `mex`، `newsletter`، `pay`، `picture`، `privacy_token`، `psa` (+ `psa/*`، `psa/reset_smb_last_qp_prefetch_timestamp`، `psa/surfaces`)، `registration`، `server`، `server_sync`، `status`، `w:gp2`، `w:growth`، `waffle`.

مثال محلول — صيغة `newsletter`، اختيرت لأنها تفوّض/تطعّم بدل أن تُحلَّل يدويًا:

- `delegatesToRPC` / `inlinedFrom`: `WASmaxNewslettersLiveUpdatesNotificationRPC.receiveLiveUpdatesNotificationRPC`
- `handler`: `WAWebHandleNewsletterNotification.default`
- `inlinedOutgoingResponses`: يرسل العميل `ack` ردًا (`class="notification"`، `id`، `to`، `type`) — الوحدة `WASmaxOutNewslettersLiveUpdatesNotificationResponseAck`

```
notification[from=<newsletterJid>, id=<stanzaId>, offline=<int?>, t=<int>, type="newsletter"]
  live_updates                                    (min=1 max=1)
    messages                                      (min=1 max=1)
      message[server_id=<int 99..2147476647>, id=<stanzaId?>, type=<literal "text"?>,
               edit=<literal "3"?>, is_sender=<literal "true"?>, t=<int?>]  (min=0 max=300)
        __variants: NewsletterQuestion, NewsletterEdit, NewsletterQuestionReply,
                     NewsletterRevoke, NewsletterText, NewsletterMedia,
                     NewsletterPollCreation, NewsletterQuizCreation,
                     NewsletterPollResultSnapshot, NewsletterWAMOEmpty,
                     NewsletterViewsCountViews, NewsletterViewsCountDeprecated
        meta[original_msg_t=<int 1577865600..4102473600>]      (min=1 max=1)
        plaintext[]content=bytes(1..1048576)                    (min=1 max=1)
        reactions -> reaction[code=<string>, count=<int, min=1>]   (max=1000)
        votes -> vote[count=<int, min=1>]content=bytes(32..32)     (max=1000)
        responses_count[count=<int, min=0>]
        rcat[]content=bytes
        forwards_count[count=<int, min=0>]
        views_count[count=<int, min=0>, type=<literal "views"?>]  (max=2)
```

تشترك 12 نوعًا من رسائل محتوى النشرة (تحرير/تفاعل/تصويت استطلاع/عدّاد مشاهدات/…) في وسم `message` واحد، تُميَّز بحسب أي سمات/أبناء اختيارية مُعبَّأة — الآلية نفسها "اتحاد الانفصال (disjunction union)" المستخدمة لـ `presence`/`chatstate`.

### 3.3 `receipt` — الصيغة `is-not-call-receipt`

`found in`. المُمَيِّز `type`، أربع فئات على المستوى الأعلى: `enc_rekey_retry`، `is-call-receipt`، `is-not-call-receipt`، `retry`. إيصال تسليم الرسائل العادي هو `is-not-call-receipt`، ويفوِّض إلى المحلِّل `incomingMsgReceiptParser` (الوحدة `WAWebHandleMsgReceiptParser`)، المعالج `WAWebHandleMsgReceipt.default`.

| السمة | الاتجاه | النوع / القيم |
|---|---|---|
| `from` | وارد | jid |
| `id` | كلاهما | stanzaId |
| `t` | كلاهما | time |
| `to` | كلاهما | jid |
| `type` | كلاهما | enum?: `delivery`\|`inactive`\|`peer_msg`\|`played`\|`played-self`\|`read`\|`read-self`\|`sender`\|`server-error`\|`view` |
| `class` | كلاهما | enum?: `call`\|`message`\|`notification`\|`receipt`\|`status` |
| `participant` | كلاهما | userJid? |
| `recipient` | كلاهما | userJid? |
| `is_lid` | وارد | bool? |
| `offline` | وارد | int? |
| `server_id` | صادر | int |
| `sts` | صادر | string? |
| `client_thread_id` | صادر | string? |
| `conversation_thread_id` | صادر | string? |
| `privacy_token` | صادر | literal `"false"` |
| `participant_pn` | وارد | userJid? |
| `participant_username` | وارد | string? |
| `peer_participant_pn` | كلاهما | userJid? |
| `category` | كلاهما | string |

### 3.4 `call` — عقدة مُدمجة، جانب الويب

`found in`، ومُعلَّم من المستخرج كأفضل جهد. عقدة واحدة مُدمجة، المعالج `WAWebHandleVoipCall.handleCall`. سمات الجذر: `e` (وقت؟)، `from` (jid)، `id` (stanzaId، كلاهما)، `offline` (int؟)، `platform` (string؟)، `sender_lid` (lidUserJid؟)، `t` (وقت؟)، `to` (jid، كلاهما)، `version` (int؟)، بالإضافة إلى `call-creator` (jid)، `call-id` (string)، `caller_country_code`/`caller_pn` (اختياري)، `group-jid` (jid اختياري)، `notify` (اختياري).

انفصال أبناء `__variants` بـ 24 اتجاهًا: `offer`، `offer_receipt`، `accept`، `reject`، `terminate`، `transport`، `offer_ack`، `offer_nack`، `relay_latency`، `relay_election`، `interruption`، `mute`، `preaccept`، `accept_receipt`، `video_state`، `notify`، `group_info`، `enc_rekey`، `peer_state`، `video_state_ack`، `flow_control`، `web_client`، `accept_ack`، `group_update`، `offer_notice`.

هذا هو منظور جانب الويب لنفس سطح السلك الذي يوثّقه موضوع Android كـ stanza الـ `<call>` — انظر §5 و§8 للإحالة المتقاطعة؛ المخططان مُستخلَصان بشكل مستقل ولم يُدمَجا في ادعاء واحد.

---

## 4. WhatsApp Android — كتالوج نطاقات `xmlns`

`found in`، تحليل ساكن لمصادر APK الخاص بـ WhatsApp Android `2.26.20.8` ("WhatsApp 2.26.20.8 APK sources"، الحدّ الذي يذكره المصدر نفسه). لا يوجد في هذا القسم أي ادعاء `tested on`.

### 4.1 نظرة عامة على النطاقات

| النطاق (`xmlns`) | يُستخدَم لـ | التفصيل |
|---|---|---|
| `w:g2` | المجموعات الإصدار 2، المجتمعات، مجموعات AI | مُغطّى في موضوع المجموعات/المجتمعات، لا هنا |
| `w:mex` | ميزات MEX الاجتماعية (GraphQL عبر WS) | مُغطّى في موضوع `mex-graphql` (النظير على جانب الويب) |
| `usync` | استعلامات بيانات المستخدمين الجماعية | مُغطّى في موضوع USync |
| `w:interop` | قابلية التشغيل المتبادل بموجب DMA (BirdyChat، Haiket) | مُغطّى في موضوع `interop` |
| `status` | خصوصية الحالة (Status) | §4.2 |
| `w:pay` | مدفوعات UPI / الهند | §4.3 |
| `w:stats` | تبليغ إحصاءات WAM | §4.4 |
| `encrypt` | جلب/تبادل المفاتيح المسبقة الخاصة بـ Signal | §4.5 |
| `privatestats` | تبادل بيانات اعتماد حافظ للخصوصية | مُغطّى في موضوع `ban-system` (مجاور) |
| `tos` | شروط الخدمة / موافقة CTWA | §4.6 |
| `fb:thrift_iq` | تقارير الأخطاء القديمة (legacy) | §4.7 |
| `w:sync:app:state` | مزامنة حالة التطبيق SyncD | §4.8 |
| `md` | تسجيل الجهاز المرافق (متعدد الأجهزة) | §4.9 |

### 4.2 خصوصية الحالة (`xmlns="status"`)

`found in`. stanzas من نوع IQ بنص `<privacy>`. كل إعدادات الخصوصية الأخرى مبنية على MEX (§4.10).

```
→ IQ type="get" xmlns="status"
    <privacy/>
← IQ type="result"
    <privacy>
      <list type="contacts"/>          ← current setting
    </privacy>

→ IQ type="set" xmlns="status"
    <privacy>
      <list type="contacts">           ← "contacts" | "whitelist" | "blacklist"
        <user jid="...@s.whatsapp.net"/>
      </list>
      <list type="customlist" id="list-id" listname="Close Friends" emoji="⭐" selected="true">
        <user jid="...@s.whatsapp.net"/>
      </list>
      <list type="customlist" id="old-list-id" deleted="true"/>   ← delete a custom list
    </privacy>
← IQ type="result"
```

التعداد الداخلي لـ `statusDistribution` (`found in`):

| القيمة | سمة `type` |
|---|---|
| 0 | `contacts` |
| 1 | `whitelist` |
| 2 | `blacklist` |
| 4 | `null` (الكل) |

حقول القائمة المخصّصة `<list type="customlist">` (`found in`): `id` (UUID)، `listname`، `emoji`، `deleted="true"`، `selected="true"`، أبناء `<user jid="..."/>`.

**المهلة:** 32 ثانية؛ تُحكَم إعادة المحاولة بـ feature flag **3843** (`found in` — المعرّف/الوظيفة؛ القيمة المُقدَّمة يتحكّم فيها الخادم، `unknown`). (2.27.2.2: مهلة الـ 32 ثانية مؤكَّدة من جديد، `found` — يمرّر `SendStatusPrivacyListJob` الثابت `0x7d00`؛ لم يُعثَر على موضع الحكم بـ flag-3843 في فئة هذا الـ job، فربط الـ flag هو `inferred` في 2.27.2.2. حقول `<list type="customlist">` و`listname` و`emoji` و`isDeleted` لا تزال موجودة؛ أسماء سمات السلك الدقيقة وتعداد 0/1/2/4 لم تُعَد قراءتها.)

### 4.3 مدفوعات UPI (`xmlns="w:pay"`)

`found in`.

```
→ IQ xmlns="w:pay" type="get" id="{stanza_id}"
    <upi action="upi-get-banks" version="2" provider-type="CREDIT">
      <popular-banks>0,1</popular-banks>
      <account-type>CREDIT,CREDIT_LINE,CURRENT,DEFAULT</account-type>
    </upi>
← IQ type="result"
    <upi><banks>...</banks></upi>
```

قيم `provider-type` / `account-type`: `CREDIT`، `CREDIT_LINE`، `CURRENT`، `DEFAULT`. عمليات الدفع الأخرى (PIX البرازيل، إدارة التفويضات (mandate)، مفاتيح الدفع) تمرّ عبر HTTPS GraphQL، لا عبر هذا النطاق (خارج النطاق هنا، وفقًا للمصدر؛ `inferred`). (2.27.2.2: يحمل `w:pay` أيضًا IQ من نوع `type="set"` باسم `upi-batch` (action، الإصدار `"2"`، provider-type، include-banks، popular-banks، account-type؛ `IPS`، `found`؛ الشجرة الكاملة `unknown`)، ولدى `IndiaUpiGetBankListGraphqlManager` مسار GraphQL لقائمة البنوك يستخدم `upi-get-banks`. الوسم `upi-batch` موجود أصلًا في 2.25.20.83، فهو ليس جديدًا في 2.27.2.2. لا يزال كل من منشئ طلب `get` ومحلّل ردّ `upi-get-banks` موجودًا.)

### 4.4 إحصاءات WAM (`xmlns="w:stats"`)

`found in`. تُرسَل من `JniBridge.java` (الحالة `w:stats`):

```
→ IQ xmlns="w:stats" type="set"
    <wam>{binary_metrics_payload}</wam>
← IQ type="result"
```

تُعالَج native عبر `libwhatsapp.so` (changed في 2.27.2.2: لا يُشحَن `libwa.so`؛ يحتوي `libwhatsapp.so` على سلسلة اسم الصنف `com/whatsapp/wamsys/JniBridge`، والاستضافة native هي `inferred`)، بلا تدخّل على مستوى التطبيق، وفقًا لوصف المصدر. (2.27.2.2: لا يزال `JniBridge` يبني IQ من نوع `type="set"` في `w:stats`، `found`.) حمولة `<wam>` هي كتلة protobuf ثنائية للقياس عن بعد (تخطيط الحقول: **unknown** هنا). التغطية المجاورة على جانب الويب: موضوع `wam-analytics`.

### 4.5 تبادل مفاتيح التشفير (`xmlns="encrypt"`)

`found in`. تسجيل الجهاز / تحديث المفاتيح — رفع وجلب المفاتيح المسبقة الخاصة بـ Signal.

```
→ IQ xmlns="encrypt" type="set"      (upload)
    <registration>{registration_id}</registration>
    <type>{key_type}</type>
    <identity>{identity_key_bytes}</identity>
    <list><key><id>{pre_key_id}</id><value>{pre_key_bytes}</value></key>...</list>
    <skey><id>{signed_pre_key_id}</id><value>{signed_pre_key_bytes}</value>
          <signature>{signature_bytes}</signature></skey>
← IQ type="result"

→ IQ xmlns="encrypt" type="get"      (fetch for a device)
    <user jid="{target_jid}" reason="identity"><key/></user>
← IQ type="result"
    <user jid="{jid}">
      <registration>{id}</registration><type>{key_type}</type><identity>{bytes}</identity>
      <key><id>{id}</id><value>{bytes}</value></key>
      <skey><id>{id}</id><value>{bytes}</value><signature>{bytes}</signature></skey>
    </user>
```

### 4.6 إفشاء شروط الخدمة / CTWA (`xmlns="tos"`)

`found in`. إفشاء موافقة المستهلك على CTWA (إعلان الضغط للتواصل عبر WhatsApp):

```
→ IQ xmlns="tos" type="set" smax_id="130"
    <ctwa_consumer_consent version="{version}" value="true" timestamp="{unix_ts}"/>
← IQ type="result"
```

(2.27.2.2، `found`: يبني `ConsumerCtwaDisclosureProtocolHelper` هذا الـ IQ بالقيم `smax_id="130"` و`value="true"` و`version="1"` كسلاسل حرفية في هذا البناء. يبني `DisclosureResultSendJob` الزوج `<trackable id result>` من نوع set إلى `s.whatsapp.net`، ولديه أيضًا مسار MEX باسم `TosSetResult`؛ لم تُعَد قراءة القيمتين `105`/`160` أدناه، `unknown`.)

كذلك قبول شروط خدمة interop أثناء التهيئة (زوج `<trackable>` id/result مشترك، موثَّق في تدفق التهيئة لموضوع `interop`):

```
→ SET xmlns="tos" <trackable id="20240306" result="105"/>   (TOS shown)
→ SET xmlns="tos" <trackable id="20240306" result="160"/>   (TOS accepted)
```

### 4.7 تقارير الأخطاء (`xmlns="fb:thrift_iq"`)

`found in` (2.26.20.8). إرسال تقرير خطأ قديم (legacy) (الوسم `105`). (changed في 2.27.2.2: لم يُعثَر على منشئ `type="set"` للوسم 105، فالشجرة أدناه `unknown` في 2.27.2.2؛ غياب المنشئ ليس دليلًا على إزالته. منشئات `xmlns="fb:thrift_iq"` التي عُثر عليها كلها من نوع `type="get"`: ‏`GetCTWAContextIQ` (‏`smax_id` ‏`"4"`؛ ‏`account_number`/`code`/`expected_source_url`/`support_icebreakers`)، ومنشئ بـ `smax_id` ‏`"91"`، وطلب `verify_link` في `DeepLinkActivity`؛ `found`. بناء الأعمال يحتوي أيضًا على السلسلة الحرفية.)

```
→ IQ xmlns="fb:thrift_iq" type="set" tag="105"
    {thrift-encoded bug report payload}
← IQ type="result"
```

يوجد مسار حديث عبر طفرة (mutation) MEX ‏`RequestPeerLogsUploadForBugMutation` (خارج النطاق هنا؛ موضوع `mex-graphql`؛ لا تزال السلسلة الحرفية موجودة في 2.27.2.2 داخل `ReportBugProtocolHelper`، `found`).

### 4.8 SyncD — مزامنة حالة التطبيق (`xmlns="w:sync:app:state"`)

`found in`. تُزامن الدردشات/جهات الاتصال/الإعدادات بين نُسخ متعددة الأجهزة عبر رسائل peer (لا IQ مباشرة) — حمولات protobuf مشفَّرة بين الأجهزة المرافقة.

أنواع رسائل peer (مشفَّرة بـ Signal، بين الأجهزة):

| سلسلة النوع | المعنى |
|---|---|
| `syncd-key-share` | مشاركة مفتاح تشفير syncd مع جهاز جديد |
| `syncd-key-request` | طلب مفتاح syncd من الجهاز الأساسي |
| `syncd-fatal-exception-notification` | إشعار الجهاز الأساسي بخطأ syncd قاتل |
| `companion_syncd_snapshot_fatal_recovery` | التعافي من تلف اللقطة (snapshot) |

أسماء المجموعات (فئات حالة التطبيق):

| المجموعة | ما تُزامنه |
|---|---|
| `critical_block` | كتم الدردشات، التثبيت، الأرشفة (حرجة) |
| `regular_high` | الرسائل، الوسائط |
| `regular_low` | حالة أقل أهمية |
| `regular`، `critical_unblock_low` | موجودتان في تعداد المجموعات (2.27.2.2)؛ الأدوار `unknown` |

(changed في 2.26.49.6/2.27.2.2: الصفّان السابقان `default` و`md_msg_hist` ليسا سلاسل حرفية لمجموعات (0 نتيجة لـ `md_msg_hist` في smali ‏2.27.2.2) وقد حُذفا. التعداد `smali_classes13/X/P92` (‏`A00()` = الترتيب+1): ‏`regular`=1، ‏`regular_low`=2، ‏`regular_high`=3، ‏`critical_block`=4، ‏`critical_unblock_low`=5؛ و`X/P9K` مجموعة بالأسماء الخمسة نفسها؛ `found`. استخدام هذه الأعداد على السلك `unknown`؛ وأوصاف "ما تُزامنه" أعلاه هي من المصدر و`inferred`.)

مُحفِّز المزامنة القذرة (dirty-sync):

```
← IQ/notification  <ib><dirty type="account" t="{ts}"/></ib>
→ IQ xmlns="w:sync:app:state" type="set"
    {collection patches}
← IQ type="result"
```

انظر أيضًا موضوع `appstate-sync` (مجاور، النظام الفرعي نفسه).

### 4.9 اقتران الجهاز المرافق (`xmlns="md"`)

`found in`. النظير على جانب الويب هو عملية IQ ‏`CompanionHello` على `xmlns="md"`، §2.3؛ وهذا هو المنظور على جانب Android.

تدفق رمز QR ← ربط الجهاز المرافق:

1. يُولِّد الجهاز الأساسي رمز QR (مرجع + مفتاح عام + مفتاح هوية).
2. يمسح الجهاز المرافق الرمز، ويرسل تسجيل `<iq xmlns="md">`.
3. يؤكّد الخادم ربط الجهاز.
4. يرسل الجهاز الأساسي مزامنة السجل إلى الجهاز المرافق عبر `syncd-key-share`.

تسليم رسالة peer (`<message type="peer">`):

```xml
<message to="{primary_jid}" type="peer">
  <enc v="2" type="pkmsg">{encrypted_protobuf}</enc>
</message>
```

تحمل protobuf ‏`SyncActionMessage` تعديل حالة التطبيق (تخطيط الحقول: **unknown** هنا).

### 4.10 إعدادات الخصوصية (تقسيم النطاقات)

`found in`. خصوصية الحالة هي `xmlns="status"` (§4.2). كل إعدادات الخصوصية الأخرى هي استعلامات MEX (موضوع `mex-graphql`)، تُعرَض عبر `MexPrivacySettingsHandler`:

(changed في 2.26.49.6، أُعيد فحصه في 2.27.2.2: العمود الأول هو السلسلة الحرفية في القائمة ذات الـ 17 إدخالًا داخل `MexPrivacySettingsHandler`؛ كونه قيمة السلك الدقيقة هو `inferred` (لم يُتتبَّع مستهلك القائمة). الأسماء الطويلة السابقة `LAST_SEEN` و`PROFILE_PHOTO` و`READ_RECEIPTS` و`GROUPS` و`CALLS` ليست ما يحمله APK، كما أن `STATUS` و`SCREENSHOT` و`LIVE_LOCATION` ليست سلاسل حرفية في المعالج (هل يحملها كود آخر: `unknown`).)

| سلسلة السلك | ما تتحكّم فيه (وصف المصدر؛ `inferred` من الاسم) |
|---|---|
| `LAST` | من يرى آخر ظهور لك |
| `ONLINE` | من يرى متى تكون متصلًا |
| `PROFILE` | من يرى صورة ملفك الشخصي |
| `ABOUT` | من يرى نص النبذة (About) |
| `READRECEIPTS` | ظهور إيصالات القراءة |
| `GROUPADD` | من يمكنه إضافتك إلى مجموعات |
| `CALLADD` | من يمكنه الاتصال بك |
| `STICKERS`، `PIX`، `DEFENSE`، `CHANNELVIEW`، `CHANNELCREATION` | موجودة كسلاسل حرفية؛ الدلالات `unknown` |
| `MESSAGES` | من يمكنه مراسلتك |
| `LINKED_PROFILES` | ظهور ربط الملف الشخصي بـ FB/IG |
| `COVER_PHOTO` | ظهور صورة الغلاف |
| `GROUPCREATION` | من يمكنه إنشاء مجموعات معك |
| `DEPENDENT_ACCOUNT_MESSAGES` | الرسائل في الحسابات المُدارة |

---

## 5. Android — بروتوكول stanza مكالمات VoIP ‏`<call>`

`found in`. تستخدم المكالمات stanza مخصّصة من نوع `<call>` (**ليست** IQ)، تُبنى العقد عبر `VoipStanzaChildNode`، وتُرسَل كـ `<message>` إلى JID المستلم أو إلى `@call`. هذا منظور جانب Android لنفس السطح الذي يوثّقه §3.4 لجانب الويب.

### 5.1 الوسوم الفرعية

| الوسم | الاتجاه | الوصف |
|---|---|---|
| `offer` | صادر | بدء مكالمة |
| `accept` | صادر | قبول مكالمة واردة |
| `reject` | صادر | رفض مكالمة واردة |
| `terminate` | كلاهما | إنهاء مكالمة |
| `video` | كلاهما | بيانات وصفية لمكالمة الفيديو |
| `enc_rekey` | كلاهما | إعادة تشفير مفتاح المكالمة (لإعادة الاتصال) |
| `lobby` | كلاهما | ردهة المكالمة (مكالمات المجموعة) |
| `link_join` | صادر | الانضمام عبر رابط المكالمة |
| `link_query` | صادر | الاستعلام عن معلومات رابط المكالمة |
| `link_create` | صادر | إنشاء رابط مكالمة |

### 5.2 شجرة عقدة `offer`

`found in`، مُحتفَظ بها كاملة:

```xml
<call to="{recipient_jid}" id="{stanza_id}" call-id="{call_id}">
  <offer>
    <destination>
      <device jid="{device_jid}">
        <enc v="2" type="pkmsg">{encrypted_call_key}</enc>
      </device>
      <device jid="{companion_jid}">
        <enc v="2" type="pkmsg">{encrypted_call_key}</enc>
      </device>
    </destination>
    <device-identity>{binary_identity}</device-identity>   ← companion mode only
  </offer>
</call>
```

### 5.3 حقول `<enc>`

| الحقل | القيمة | المعنى |
|---|---|---|
| `v` | `"2"` | إصدار بروتوكول Signal |
| `type` | `"pkmsg"` | رسالة PreKey (الرسالة الأولى) |
| `type` | `"msg"` | رسالة عادية (لاحقة) |
| data | binary | مفتاح جلسة المكالمة المشفَّر (protobuf ‏`CallMessage`، تخطيط الحقول **unknown** هنا) |

### 5.4 سلوك `terminate` / `enc_rekey`

`found in` (فرع تدفّق تحكّم مقروء من العميل):

- مكالمة نشطة (`CallState.ACTIVE`) أو متّصلة ← يُرسَل `terminate` **مع إعادة محاولة**.
- مكالمة بوت، أو حالة اتصال منفردة ← يُرسَل `terminate` **بلا إعادة محاولة**.
- تُنظِّف `preSendTerminate()` أولًا stanzas العرض (offer) المعلّقة.
- `enc_rekey`: الآلية `found in`؛ والغرض "لإعادة الاتصال" هو قراءة المصدر نفسه (**inferred**، لم تُستنتَج مستقلًا هنا). يُرسَل عندما يُعيد جهاز الاتصال في منتصف المكالمة — مفتاح E2E مشفَّر جديد إلى الجهاز الذي أعاد الاتصال تحديدًا. تحتوي عقدة `<enc>` على عدّاد إعادة محاولة، بمدى **0–4** (`inferred` في 2.27.2.2: القيمة هي السمة `count` المُحلَّلة كبايت في `VoipUtilV2/getRetryCount` ("invalid retry count!")؛ لم يُرَ هناك حدّ 0–4). (2.27.2.2، `found`: لا يزال فرع إعادة المحاولة/بلا إعادة المحاولة لـ `terminate` على `CallState.ACTIVE`/`CONNECTED_LONELY`/`isBotCall` و`preSendTerminate` في `OutgoingSignalingHandler`؛ والوسوم `enc_rekey` و`lobby` و`link_join` و`link_query` و`link_create` لا تزال موجودة، ولم تُعَد مراجعة الاتجاهات.)

### 5.5 مكالمات البوت (مكالمات مجموعة AI)

`found in`. عندما يكون `callInfo.isBotCall == true`، تحمل حمولة العرض (offer) حقولًا إضافية: `adType` (نوع رد الإعلان الخارجي)، `callEntryPoint` (يُحكَم بـ feature flag **24935**؛ أُعيد تأكيده في 2.27.2.2: يختبر `OutgoingSignalingHandler` القيمة `0x6167`، `found`، والقيمة المُقدَّمة `unknown`)، `nativeFlowCallButtonPayload`، `deeplinkPayload`.

---

## 6. بنية البروتوكول التحتية في Android

`found in`.

### 6.1 `VoipStanzaChildNode`

يستخدم النظام الفرعي للمكالمات نوع عقدة خاصًا به بدل عقدة stanza الثنائية القياسية (`C12140br`):

```java
VoipStanzaChildNode node = new VoipStanzaChildNode.Builder("enc")
    .addAttribute("v", "2")
    .addAttribute("type", "pkmsg")
    .setData(encryptedBytes)
    .build()
```

تحوّل `VoipStanzaChildNode.fromProtocolTreeNode(C12140br)` بين صيغتَي العقدة. (`C12140br` هو معرّف `2.26.20.8`، ولم يُعَد حلّه في 2.27.2.2. لا يزال كل من `VoipStanzaChildNode` + `$Builder` و`ProtocolJniHelper` (‏`createProtocolTreeNode`/`getAttributes`/`getChildren`/`getData`) موجودًا في 2.27.2.2، `found`.)

### 6.2 `ProtocolJniHelper`

جسر JNI للتعامل native مع شجرة البروتوكول؛ يستخدمه مكدّس المكالمات native (`libwhatsapp.so`، `inferred`؛ changed في 2.27.2.2: الاسم القديم `libwa.so` لا يُشحَن) لبناء stanzas من نوع IQ من C++ قبل تسليمها إلى طبقة Java/Kotlin.

---

## 7. جرد نطاقات Android — الفروق بين الإصدارات

`found in` (استخراج ساكن لسلاسل `xmlns` الحرفية `const-string`/`const-string/jumbo` عبر smali). تظل أشجار العقد في §4–§5 محصورة بنطاق `2.26.20.8`؛ يتتبّع هذا القسم فقط سطح النطاقات الحرفية عبر الإصدارات اللاحقة.

### 7.1 مجموعة النطاقات ذات البادئة (`w:`/`urn:xmpp:`/`fb:`) — مستقرّة عند 30 عبر `2.26.37.6` → `2.26.38.10` → `2.26.41.6`؛ و29 منذ `2.26.49.6`/`2.27.2.2` (انظر §7.5)

`fb:graphql`، `fb:multiway`، `fb:thrift_iq`، `fb:update`، `urn:xmpp:ping`، `urn:xmpp:whatsapp:account`، `urn:xmpp:whatsapp:dirty`، `urn:xmpp:whatsapp:push`، `w:account_defence`، `w:auth:backup:token`، `w:auth:key`، `w:b`، `w:biz`، `w:biz:catalog`، `w:biz:directory`، `w:biz:msg_feedback`، `w:biz:p2b_report`، `w:comms`، `w:comms:chat`، `w:g2`، `w:gp2`، `w:interop`، `w:m`، `w:mex`، `w:p`، `w:pay`، `w:profile:picture`، `w:qr`، `w:stats`، `w:sync:app:state`.

لم تُضَف أو تُحذَف أي نطاقات ذات بادئة عبر أي من إعادات الفحص الثلاث (القائمة أعلاه هي مجموعة `2.26.41.6` ذات الـ 30 إدخالًا؛ لم يعد `w:biz:p2b_report` سلسلة حرفية في `2.27.2.2`، §7.5) (`2.26.37.6`→`2.26.38.10`: لا إضافة ولا حذف؛ `2.26.38.10`→`2.26.41.6`: لا إضافة ولا حذف).

### 7.2 الفرق عن جدول الأساس `2.26.20.8`

| | النطاقات |
|---|---|
| جديدة/لم تكن مُدرَجة سابقًا، موجودة `2.26.37.6`→`2.26.41.6` | `fb:graphql`، `fb:multiway`، `fb:update`، `urn:xmpp:whatsapp:dirty`، `w:account_defence`، `w:biz:directory`، `w:biz:msg_feedback`، `w:biz:p2b_report`، `w:gp2`، `w:m`، `w:p`، `w:profile:picture` |
| مُدرَجة في `2.26.20.8`، غائبة كسلسلة حرفية `2.26.37.6`→`2.26.41.6` | `w:biz:merchant_info`، `w:web` |

تنبيهات على كلا الصفّين (`found in` / تحذير صريح من المصدر، **لم** تُرفَع إلى حقيقة مؤكَّدة):

- قد تكون الإدخالات "الجديدة" موجودة في `2.26.20.8` ولم تُعدَّد فقط في جدول تلك اللقطة — تُسجَّل كـ "ملاحظة"، لا "إضافة مُثبَتة".
- غياب السلسلة الحرفية يتوافق مع الحذف لكنه لا يُثبت زوال النظام الفرعي (يمكن بناء نطاق بتسلسل سلاسل نصية) — السبب **unknown**، ولا يُؤكَّد أبدًا كحذف.
- النطاقات ذات الكلمة المجرّدة (`status`، `encrypt`، `usync`، `md`، `passkey`، `notification`، `receipt`، …) مؤكَّد أنها لا تزال موجودة كسلاسل حرفية في كل إعادة فحص؛ وتطغى على أعداد ظهورها إعادة استخدام غير ذي صلة لنفس الرموز، فالمُسجَّل هو الوجود (لا التعدّدية).

### 7.3 صيغة الأعمال (Business)

`w:biz_utils` خاص بالأعمال (Business) فقط، ولوحظ في بناء الأعمال `2.26.37.6` (`WA-Business_2.26.39.3`، وهو بناء دقيق مختلف عن بناءَي المستهلك `2.26.38.10`/`2.26.41.6`). هل لا يزال يُشحَن في بناء الأعمال `2.26.38.10` أو `2.26.41.6` تحديدًا فهذا **unknown** (2.27.2.2: موجود في ملف smali واحد من بناء الأعمال `2.27.2.2` وغائب في بناء المستهلك، `found`) — لم تكن حزمة `com.whatsapp.w4b` متوفّرة محليًا بهاتين النسختين الدقيقتين للتحقق. في `2.26.41.6`، تأكَّد غياب `w:biz_utils` (0 نتيجة) في smali **المستهلك**، كما هو متوقَّع لنطاق خاص بالأعمال فقط — وهذا لا يخصّ بناء الأعمال نفسه.

### 7.4 ملاحظات المنهجية (`found in`)

الاستخراج: فحص `grep`/`const-string` عبر كل مجلدات `smali*` للبناء (`2.26.38.10`: `smali`..`smali_classes12`؛ `2.26.41.6`: `smali`..`smali_classes13` — مجلد dex واحد أكثر من `2.26.38.10`، مُمسوح بالكامل). أعطى كلا تمريري الفئة الضيقة (`[A-Za-z0-9:_]`) والفئة الموسَّعة (`[A-Za-z0-9:._-]`) نفس مجموعة النطاقات ذات البادئة الـ 30 في كل بناء — لم تُفقَد سلسلة حرفية بسبب اختيار فئة المحارف. النطاقات المبنية بتسلسل سلاسل نصية ديناميكي خارج نطاق الاستخراج الحرفي (**unknown** بالبناء، لا تُؤكَّد كغائبة).

### 7.5 إعادة فحص 2.27.2.2 (المستهلك `2.27.2.2`، وفحص عيّنة للأعمال)

`found in` (فحص `const-string`/`const-string/jumbo` عبر كل مجلدات smali للمستهلك؛ فحوص عيّنات، لا إعادة تحليل كاملة).

| البند | نتيجة 2.27.2.2 |
|---|---|
| مجموعة النطاقات الحرفية ذات البادئة | **29** (changed: 30 ← 29). مثل `2.26.49.6` |
| المحذوف مقابل قائمة §7.1 | `w:biz:p2b_report` (0 نتيجة؛ السبب `unknown`، ولا يُستبعَد البناء الديناميكي) |
| المُضاف مقابل قائمة §7.1 | لا شيء |
| لا يزال غائبًا كسلسلة حرفية | `w:biz:merchant_info`، `w:web` (0 نتيجة) |
| خاص بالأعمال فقط | `w:biz_utils`: 0 نتيجة في المستهلك، موجود في بناء الأعمال |
| نطاقات مجرّدة / سلاسل الموافقة | `status`، `encrypt`، `usync`، `md`، `tos`، `privatestats`، `ctwa_consumer_consent`، `trackable`/`20240306` لا تزال موجودة كسلاسل حرفية (الأسماء فقط) |

المفردات المشتقة من الويب (§2–§3) فُحص وجودها كسلاسل فقط على Android؛ أما مخططات الويب نفسها (194 عملية، 15 وسمًا جذريًا، 29 صيغة إشعار، الأشجار، الأعداد) فلا يمكن تأكيدها أو دحضها من APK (`unknown`). موجودة كسلاسل smali حرفية (`found`): ‏`link_code_companion_reg`، ‏`companion_hello`، ‏`link_code_pairing_wrapped_companion_ephemeral_pub`، ‏`companion_server_auth_key_pub`، وأنواع الإشعارات `account_sync`/`companion_reg_refresh`/`digital_commerce_subscription`/`disappearing_mode`/`mediaretry`/`privacy_token`/`psa`/`server_sync`، ومفردات الإيصالات (`played-self`، `read-self`، `peer_msg`، `server-error`، `inactive`، `enc_rekey_retry`، `participant_pn`، `participant_username`، `is_lid`)، وسمات المكالمات (`call-creator`، `call-id`، `caller_country_code`، `caller_pn`، `sender_lid`) والأبناء `offer_notice`/`group_update`/`preaccept`، ووسوم القنوات `live_updates`، و`add_request`/`phash` في `w:g2`، ووسوم stream. أبناء المكالمات `accept_ack` و`flow_control` و`offer_nack` و`relay_election` و`relay_latency` و`video_state_ack` ليست في smali لكنها سلاسل في المكتبات native (‏`libwhatsapp.so`، إضافةً إلى `libwhatsappmerged.so` لـ `flow_control` و`librust.so` لـ `relay_latency`؛ الوجود فقط). لا نتائج في أي مكان لـ `w:growth` و`peer_participant_pn` و`web_client`: على الأرجح خاصة بالويب فقط، `inferred` (لا يمكن استبعاد سلسلة مبنية ديناميكيًا).

---

## 8. العلاقة بين المنصّتين (الويب مقابل Android)

هذا الموضوع في هذا المستودع هو النصف المصدره من الويب لزوج موثَّق ويب/Android: يذكر دليل Android ‏`xmpp-namespaces-android` صريحًا أنه "النظير المصدره من Android/APK" لهذا الكتالوج المصدره من الويب — بروتوكول السلك المفهومي نفسه (stanzas من نوع XMPP الثنائي عبر نفق Noise)، مُلتقَط من قاعدتَي كود عميل مختلفتين بخطّي استخراج مختلفين. نقاط التداخل المباشر:

| السطح | الويب (§3.4) | Android (§5) |
|---|---|---|
| جذر إشارات المكالمة | عقدة `call` المدفوعة من الخادم، `__variants` بـ 24 اتجاهًا | stanza الـ `<call>`، 10 وسوم فرعية موثَّقة |
| خطوات الإشارات المشتركة | `offer`، `accept`، `reject`، `terminate`، `enc_rekey`، بيانات وصفية لمكالمة المجموعة | `offer`، `accept`، `reject`، `terminate`، `enc_rekey`، `lobby`/مكالمات المجموعة |
| اقتران الجهاز المرافق | عملية IQ ‏`CompanionHello`، `xmlns="md"` (§2.3) | تدفق تسجيل QR←`<iq xmlns="md">` (§4.9) |

المخططان **مُستخلَصان بشكل مستقل، ولم يُتحقَّق منهما تبادليًا** — لا يُؤكِّد هذا التقرير أنهما مطابقان بايتًا ببايت، فقط أنهما يوثّقان النظام الفرعي نفسه من زاويتين. وبعيدًا عن `call` وَ`md`، مدى التداخل 1:1 بين فهرس عمليات الويب (§2) وكتالوج نطاقات Android (§4) هو **unknown** — لا يوجد في دليل research archive أي مطابقة منهجية بين الفهرسين.

---

## 9. الأثر العملي (استنتاج ذاتي، لا ادعاء من المصدر)

**هذا القسم هو تقييم مصدر research archive نفسه، منقول كما هو — لم يُستنتَج بشكل مستقل في هذا التقرير.** ينفِّذ `baron-baileys-v2` (مشروع تنفيذ عميل، متوقِّف منذ 2026-11-01 وفقًا لاتفاقية المستودع) ترميز/فك ترميز العقد الثنائية بأسلوب XMPP يدويًا، واعتمد على مُلتَقطات (dumps) مخصَّصة لفحوص عينة متبادلة لشكل stanza. رأي مصدر research archive نفسه هو أن `index.json`/`index.d.ts` الخاصَين بـ `wa-spec` (أصل §2–§3) أنسب جوهريًا لتلك الحاجة — منهجي، مُرقَّم بالإصدار، مُنمَّط لكل سمة بما يشمل مجموعات التعداد المُحلَّلة، ويُحدَّث يوميًا — مع الإشارة إلى أنه **لا يمكنه** أن يحلّ محل الالتقاط المباشر (live): يُستنتَج العددية/الاختيارية من تدفّق تحكّم المحلِّل، لا من توزيع قيم مُعاين من حركة حقيقية. هذه مجموعة stanzas خاصّة بـ WhatsApp Web على وجه التحديد؛ والتداخل مع مفردات سلك Android (§8) *مُتوقَّع*، لا مُتحقَّق منه بشكل مستقل، لأن كلاهما يتحدّث نفس بروتوكول XMPP الثنائي عبر نفق Noise إلى نفس الخلفية متعددة الأجهزة.

---

## 10. نطاقات Android غير المحلولة

`found in` كثوابت سلاسل `xmlns` موجودة في مصادر `2.26.20.8` لكنها لم تُحلَّل بالكامل من المصدر. "الغرض المحتمَل" هو وسم المصدر نفسه (**inferred**)؛ وأشكال الطلب/الرد **unknown**.

| النطاق | الغرض المحتمَل (غير مؤكَّد، inferred) |
|---|---|
| `w:auth:backup:token` | تبادل رمز النسخ الاحتياطي للمصادقة |
| `w:auth:key` | عمليات مفتاح المصادقة |
| `w:b` | داخلي |
| `w:comms` | الاتصالات |
| `w:comms:chat` | مفتاح حظر الدردشة (`getChatBlockingStatus`، `updateChatBlockingStatus`) |
| `w:biz` | ميزات الأعمال |
| `w:biz:catalog` | كتالوج الأعمال |
| `w:biz:merchant_info` | معلومات التاجر |
| `w:qr` | عمليات رمز QR (منفصلة عن `qrCodeScan` في MEX) |
| `urn:xmpp:whatsapp:account` | عمليات الحساب |
| `urn:xmpp:whatsapp:push` | رموز إشعارات الدفع (push) |
| `urn:xmpp:ping` | ping للحفاظ على الاتصال في XMPP |

كل الـ 12 لا تزال موجودة كسلاسل حرفية في `2.26.41.6` (§7.1)؛ ولم يُحَل أي منها أكثر منذ لقطة `2.26.20.8`. (changed في 2.27.2.2: 11 من 12 لا تزال سلاسل حرفية؛ `w:biz:merchant_info` غائب (0 نتيجة، §7.5)، والسبب `unknown`.)

---

## 11. المجهولات

مستويات الدليل وفق عقد `found`/`tested`/`inferred`/`unknown` الخاص بكل موضوع research archive (`IMPORTANT.md`). لا شيء في هذا التقرير `tested on` — كلا الموضوعين المصدرَين ساكنان بالكامل.

**Found (مقروء مباشرة من المصدر، أقوى مستوى هنا):**
- الويب: الفهرس البنيوي الكامل §2–§3 — 194 عملية IQ، 15 وسمًا جذريًا مدفوعًا من الخادم، كل أشجار العقد المُستنسَخة، السمات، قوائم قيم التعداد، أسماء الصيغ.
- Android: كل أشجار عقد النطاقات في §4–§6 (`2.26.20.8`؛ أُعيدت قراءة البنود الموسومة 2.27.2.2 فقط)، وسوم/حقول stanza المكالمة، أسماء أصناف بنية البروتوكول التحتية، معرّفات feature flags (**3843**، **24935**)، وجرد النطاقات الحرفية في §7 عبر 5 إصدارات بناء (حتى `2.27.2.2`).

**Inferred (قراءة research archive أو هذا التقرير نفسه، لا تصريح حرفي من المصدر):**
- غرض `enc_rekey` "لإعادة الاتصال" (§5.4) — الآلية found، والغرض قراءة مصدر Android نفسه؛ ومدى إعادة المحاولة 0–4 وربط flag-3843 (§4.2) هما أيضًا `inferred` في 2.27.2.2؛ وأوصاف مجموعات SyncD (§4.8)، وادعاء قيمة السلك لخصوصية MEX (§4.10)، والاستضافة native عبر `libwhatsapp.so` (§4.4، §6.2) هي `inferred`.
- عمود "الغرض المحتمَل" في §10 للنطاقات غير المحلولة — وسم المصدر نفسه، لا مُستنتَج من شجرة عقدة مُحلَّلة.
- ادعاء التداخل بين المنصّتين في §8 وكل قسم الأثر العملي في §9 — صريحًا تقييم research archive نفسه، لا ادعاء من `wa-spec`/مصدر Android.
- إدخالات النطاقات "الجديدة، أو غير المُدرَجة سابقًا" في §7.2 — قد تكون موجودة مسبقًا ولم تُعدَّد فقط سابقًا؛ تُسجَّل كـ "ملاحظة"، لا "جديدة مُثبَتة".

**Unknown (دليل غائب، لا يُفترَض خاطئًا أو صحيحًا):**
- شجرة رد `Success` الكاملة لـ `GetGroupInfo` (§2.4) — موجودة في `index.json` المصدر، لم تُستنسَخ في ملف research archive.
- تخطيطات حقول protobuf الثنائية لـ `<wam>` (§4.4)، و`CallMessage` (§5.3)، و`SyncActionMessage` (§4.9) — وجود الحمولة found، وأرقام الحقول الداخلية غير موجودة في دليل research archive.
- القيمة المُقدَّمة (مقابل المُعرَّفة) لـ feature flags **3843** و**24935** — يتحكّم فيها الخادم، غير قابلة للرصد سكونيًا. لم يُعثَر على موضع الحكم بـ flag-3843 في 2.27.2.2 (§4.2).
- الـ IQ الخاص بتقرير الأخطاء ذي الوسم `105` من نوع `type="set"` في `fb:thrift_iq` في 2.27.2.2 (§4.7)، وشجرة `upi-batch` (§4.3)، واستخدام أعداد مجموعات SyncD على السلك (§4.8).
- تكافؤ نطاقات/أشجار عقد WhatsApp Business في بناءَي `2.26.38.10` و`2.26.41.6` الدقيقين — لم يكن APK الأعمال متوفّرًا بهاتين النسختين الدقيقتين لتمريرات استخراج research archive (§7.3). بناء الأعمال `2.27.2.2` فُحصت منه عيّنة فقط (`w:biz_utils`، وسلسلة `fb:thrift_iq` الحرفية).
- هل النطاقات الغائبة حرفيًا (`w:biz:merchant_info`، `w:web`، ومنذ `2.26.49.6` ‏`w:biz:p2b_report`) محذوفة فعليًا مقابل مبنية ديناميكيًا (تسلسل سلاسل نصية) — سبب الغياب `unknown` صريحًا في كل إعادة فحص (§7.2).
- مطابقة منهجية 1:1 بين فهرس Smax RPC للويب (§2) وكتالوج نطاقات Android (§4) بعيدًا عن `call`/`md` — لا توجد مطابقة متقاطعة في دليل research archive (§8).
- هل مجموعات قيم التعداد لـ `wa-xml` في WhatsApp Web (§2–§3) كتالوجات كاملة أم حدّ أدنى — يذكر المصدر صريحًا أن فقط القيم المُلاحَظة بالمقارنة مُلتقَطة، فقائمة `enumValues` المُحلَّلة هي حدّ أدنى، لا مجموعة كاملة مضمونة.
