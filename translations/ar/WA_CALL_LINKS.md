<!-- src-sha1: 2eedaebb4fd2d9bfa89362d8275d24780bda371d -->
# WhatsApp روابط المكالمات — Full RE Report
**الإصدار:** 2.26.41.6 | **التاريخ:** 2026-11-02
**النطاق:** روابط مكالمات الضيوف (`call.whatsapp.com/{voice|video}/{token}`): تبادل `link_query` / `link_join`، وغرفة الانتظار، ونموذج تخصيص هوية/JID المشارك الضيف، ومادة الـ relay والمفتاح المُسلَّمة للضيف عند القبول. يغطي هذا التقرير طبقة الرابط/غرفة الانتظار/الضيف فقط؛ قواعد غلاف `<call>` العامة، وoffer/accept/terminate، ومفتاح المكالمة، ومنطق اختيار relay، ومسار الوسائط مغطاة في [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md) ومُشار إليها هنا، وليست مكررة.

---

## 1. ما هو

رابط المكالمة رمز (token) يتيح لمشارك الانضمام إلى مكالمة دون أن يكون مدعوًا بـ JID. يحلّ الخادم الرمز إلى مكالمة جارية أو قابلة للبدء، وإذا كانت المكالمة تملك غرفة انتظار، يُحتجَز المنضم فيها حتى يُسمَح له بالدخول. كل ما في القسم 3 فصاعدًا تحت جداول شكل stanza أدناه هو **tested**: مقروء من التقاط سلكي حقيقي لعميل ينضم إلى رابط مكالمة اختباري خاص به، فُكَّ تشفيره وفُكَّ ترميزه من قِبل العميل المنضم نفسه (لا باعتراض حركة طرف ثالث). تحليلات APK الساكنة (**found**) تدعم الأجزاء التي لا يُظهرها الالتقاط، بالأساس إنشاء الرابط. التحليل من جانب الخادم **unknown** ما لم يُذكَر غير ذلك.

| الكيان | الشكل | يحدَّد بواسطة | المستوى |
|--------|------|-----------|------|
| رابط الـ URL | `https://call.whatsapp.com/{voice\|video}/{token}` | العميل يبنيه حول الرمز (token) | found |
| الرمز (Token) | 22 حرفًا، أبجدي رقمي بحالة مختلطة (`Voip.kCallLinkTokenLength`=22) | موضع الاستدعاء عند الإنشاء لا يحمل معامل token في Java؛ الفرضية العاملة أنه يُخصَّص من الخادم | found (الطول)، inferred (المصدر) |
| معرّف المكالمة (Call-id) | 32 حرفًا سداسي عشري (16 بايت)، مثل `0076804DB4CA9D41EFCB547F08AE87BD` | الخادم، يُعاد في إقرار `link_join` | tested |
| `is_guest_eligible` | قيمة منطقية على الرابط | يحددها المضيف عند الإنشاء (`CallLinkInfo.isGuestEligible`) | found (الحقل)، tested (قيمة السلك) |
| `waiting_room` `enabled` | قيمة منطقية على الرابط | يحددها المضيف عند الإنشاء (`Voip.createCallLink(..., waitingRoomEnabled)`) | found (الحقل)، tested (قيمة السلك) |
| المشارك الضيف | إدخال في قائمة المشاركين (roster) بقيمة `account_kind="guest"` وJID مخصَّص من الخادم | الخادم، عند القبول | tested |
| JID نطاق المكالمة | نطاق `call` عاريًا قبل وجود معرّف مكالمة، و`<call-id>@call` بعد ذلك | الخادم | tested |

---

## 2. قاعدة الأدلة

تم التقاط عمليتي انضمام ضيف مستقلتين من البداية إلى النهاية، كلتاهما من اتصال chatd مصادَق عليه مسبقًا (لجلسة الانضمام هويتها الخاصة على السلك) يستدعي عمدًا مسار الرابط باسم عرض يختاره بنفسه ودون الكشف عن هويته، عِوَضًا عن الانضمام بـ JID الحساب الخاص به:

| | رابط الفيديو | رابط الصوت فقط |
|---|---|---|
| الرمز (Token) | `7vEdtKy61dqCtbWAQ59zuO` | `ENcQnTAwKj7lQOdOHVJPmQ` |
| معرّف المكالمة (Call-id) | `0076804DB4CA9D41EFCB547F08AE87BD` | `00BC509C0194CE83E26FA85A0319FD9C` |
| منشئ المكالمة (المضيف) | `48615137533978` الجهاز 24 | `21428363591910` الجهاز 0 |
| اسم push_name المُرسَل للضيف | `Baron als Gast ohne wa` | `Baron aus web testt` |

كلتا الجلستين تخاطبان المضيف ومنشئ معرّف المكالمة نفسه بشكل JID على هيئة `type=1, domainType=1` دون سمة `server` صريحة؛ وفي مكان آخر من نفس الالتقاطات يُقرَن هذا الشكل نفسه، لنفس الحساب، بسمة `server="lid"` صريحة (مثل إقرارات الإيصال من فئة الرسائل). قراءة ذلك معًا تعني أن إشارات المكالمة هنا تعمل عبر هويات LID، بما يتوافق مع ملاحظة [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md) §3.2 بأن stanzas المكالمة تتقبّل `to` من نوع LID في مواجهة `call-creator` من نطاق مختلف.

التقاط ثالث، من جلسة متصفح بلا حساب حقًا (بلا أي تسجيل دخول سابق إلى WhatsApp على الإطلاق، بقيادة إنسان، دون أي أتمتة)، يسدّ جزءًا من تلك الثغرة: يُظهر خطوة التسجيل التي تُنتج الهوية التي تفترض الأقسام أعلاه وجودها مسبقًا، ويؤكد أن هذه الخطوة تعمل عبر النقل (transport) العادي للويب، لا نقلًا منفصلًا. انظر §14–§15. محتوى stanza الضيف المفكوك التشفير من تلك الجلسة (وما إذا كان مطابقًا بايت لبايت لأشكال §4) لم يُلتَقط — قناة Noise تحجبه عن أي رصد شبكي سلبي، كما هو الحال لأي عميل آخر.

---

## 3. إنشاء الرابط (found، من APK؛ غير مُلتقط على السلك)

| الخطوة | الصنف / الدالة | التفصيل |
|------|-----------------|--------|
| نقاط الدخول | `CreateCallLinkBottomSheet` (رابط مستقل)، `EventCallLinkManager.createCallLink` (رابط مرتبط بحدث) | كلاهما يصُبّان في مدير واحد |
| المدير | `CallLinkManager` (وسم السجل log tag)، يُرسِل `actionCreateCallLink` / `actionCreateCallLinkForEvent` | |
| الاستدعاء native | `Voip.createCallLink(isVideo, eventStartTimeSec, waitingRoomEnabled)` | 3 معاملات فقط — لا token، ولا معامل `media`/`guest` صريح في توقيع Java |
| تجميع stanza | native (`wa_call_link_create_v2`) | يُبنى IQ الخاص بـ `link_create` نفسه تحت حدود JNI، كما كل stanza مكالمة أخرى (§2 من WA_CALL_SIGNALING.md) |
| النتيجة | `CallLinkInfo` (creatorJid، token، videoEnabled، eventStartTsSec، isGuestEligible، linkState، waitingRoomState، self)، تُعبَّأ من رد نداء native | يُقرأ token مرة أخرى، لا يُمرَّر |
| الرابط | `AbstractC227619sp.A01(token, isVideo)` (2.26.41.6؛ تغيّر معرّف الصنف، وفي 2.27.2.2 المُنشئ نفسه هو `X/Nmf.A01(String, boolean)`): `Uri.Builder().scheme("https").authority("call.whatsapp.com").appendPath(isVideo?"video":"voice").appendPath(token)` | يبني العميل رابط المشاركة حول الرمز الذي استعاده |

لا يوجد كود مولِّد `SecureRandom`/base62 قريبًا من `kCallLinkTokenLength` أو `createCallLink` في Java، ولم يتمكن فك تجميع المكتبة native. **Unknown**: ما إذا كان الرمز المكوَّن من 22 حرفًا يُصاغ على جانب العميل ويُرسَل في `link_create`، أو يُخصِّصه الخادم ويُعاد في الإقرار — موضع الاستدعاء المرئي للعميل لا يحمل معامل token، وهذا يرجّح التخصيص من الخادم، لكن هذا **inferred**، لا مُثبت. `connected-limit` (يظهر في `group_info`، §6) يُعاد من الخادم فقط؛ لم يُعثر على دالة ضبط من جانب العميل. لم يُعثر على حد معدل (rate limit) من جانب العميل لإنشاء الروابط.

---

## 4. الاستعلام والانضمام (tested)

### 4.1 `link_query`

يُرسَل عاريًا، قبل معرفة أي معرّف مكالمة، إلى JID نطاق المكالمة دون جزء مستخدم (`to: {user: null, server: "call"}`):

```
<call to="@call" id="...">
  <link_query token="7vEdtKy61dqCtbWAQ59zuO" media="video"/>
</call>
```

الإقرار (Ack):

```
<ack from="@call" class="call" type="link_query" id="...">
  <link_query link_creator="<host jid>" media="video" token="...">
    <guest is_guest_eligible="1"/>
    <waiting_room enabled="1"/>
  </link_query>
</ack>
```

`link_creator` يحدد هوية المضيف؛ و`is_guest_eligible` و`waiting_room enabled` هما إعدادات الرابط وقت الإنشاء (§3) تُعاد كصدى. لا يوجد معرّف مكالمة بعد — هذا الإقرار يعرض معاينة للرابط فقط.

### 4.2 `link_join`

يحمل نفس `token`/`media`، بالإضافة إلى `push_name` مختار وعناصر وسائط أبناء بالشكل المعتاد لـ offer:

```
<call to="@call" id="...">
  <link_join token="7vEdtKy61dqCtbWAQ59zuO" media="video" push_name="Baron als Gast ohne wa">
    <audio enc="opus" rate="16000"/>
    <video dec="H264" device_orientation="0"/>
    <net medium="2"/>
    <capability ver="1">...7 bytes...</capability>
  </link_join>
</call>
```

يحذف `link_join` الخاص برابط الصوت فقط (الالتقاط الثاني) العنصر الابن `<video>` تمامًا — مؤكَّد بالمقارنة المباشرة، لا بالاستنتاج:

```
<link_join token="ENcQnTAwKj7lQOdOHVJPmQ" media="audio" push_name="Baron aus web testt">
  <audio enc="opus" rate="16000"/>
  <net medium="2"/>
  <capability ver="1">...</capability>
</link_join>
```

`push_name` نص حر يختاره الضيف لهذا الانضمام؛ وهو ليس اسم عرض WhatsApp الخاص بالحساب (الحساب المنضم في كلا الالتقاطين جلسة حقيقية مسجَّلة الدخول، لكن الاسم المختار يختلف عن اسم ملفه الشخصي العادي — هوية الضيف هنا مجرد عرض تقديمي في هذه المرحلة). البايتات السبعة لـ `<capability>` المرصودة (`01 05 F5 09 E0 BB 53` للضيف في الفيديو، `01 05 F7 09 E0 3B 53` للمضيف) قيم خاصة بالجلسة، لا قناع عام؛ وقد وضع WA_CALL_SIGNALING.md §5.2 مسبقًا قيم بايت القدرات (capability) على Android كـ unknown بشكل عام، وهذا لا يحل تلك المسألة.

إقرار `link_join` يحمل الآن معرّف مكالمة — الخادم حلّ (أو بدأ) المكالمة:

```
<ack from="@call" class="call" type="link_join" id="...">
  <waiting_room link-token="7vEdtKy61dqCtbWAQ59zuO" media="video"
                call-id="0076804DB4CA9D41EFCB547F08AE87BD"
                call-creator="<host jid>" enabled="1"/>
  <guest is_guest_eligible="1"/>
</ack>
```

### 4.3 مخاطبة JID نطاق المكالمة (tested)

هذا يحلّ جزءًا من WA_CALL_SIGNALING.md §10.1، الذي ترك نوع JID نطاق المكالمة غير محدد:

1. يخاطب `link_query` / `link_join` النطاق العاري `call` — دون جزء مستخدم (`callDomainJID`).
2. في اللحظة التي يعيد فيها إقرار `link_join` معرّف مكالمة `call-id`، يبدأ العميل بمخاطبة ما يلي من stanzas داخل المكالمة (نبضة قلب غرفة الانتظار، ولاحقًا mute/transport/relaylatency/video) إلى `<call-id>@call` — JID مؤهَّل بجزء مستخدم تحت النطاق نفسه (`callJID`).
3. دفعة القبول (admission push) من الخادم نفسه (§5) تصل لاحقًا بسمة `from="<call-id>@call"`، مؤكِّدةً نفس المخاطبة على الجانب الوارد.

إذن معرّف المكالمة، بعد معرفته، *هو* جزء المستخدم في JID لكل ما يلي — وليس مفتاح ربط منفصل يُحمل جانب المخاطبة.

---

## 5. غرفة الانتظار (tested)

في أثناء الانتظار، يُرسِل الضيف المنضم وغير المقبول بعد نبضة قلب دورية إلى JID معرّف المكالمة:

```
<call to="<call-id>@call" id="...">
  <heartbeat call-id="0076804DB4CA9D41EFCB547F08AE87BD" call-creator="<host jid>" type="waiting_room"/>
</call>
```
يُقَرّ فورًا (`<ack ... type="heartbeat"/>`، دون محتوى).

**تنبيه بخصوص القبول**: هذا الالتقاط أحادي الطرف — يُظهر اتصال الضيف نفسه فقط. الإجراء من جانب المضيف الذي يقبل ضيفًا منتظرًا (`waitingRoomAdmit`، بإرسال stanza من نوع `waiting_room_toggle`/`_admit`، وفق WA_CALL_SIGNALING.md §10.3) يعمل على اتصال *المضيف* ولم يُرصَد هنا؛ هذا التقرير يُظهر نتيجته فقط. في كلا الالتقاطين، تبع القبول (§6) نبضة القلب الوحيدة المرصودة في أقل من ثانية بكثير — سريع بما يكفي ليكون **unknown** ما إذا كان هذا يعكس مضيفًا متيقظًا نقر على "قبول" فورًا، أو شرط قبول تلقائي (مثل كون المضيف نشطًا في المكالمة بالفعل)؛ لا يوجد دليل هنا يميّز بين الحالتين.

---

## 6. تخصيص JID الضيف (tested)

يصل القبول في شكل دفعة `group_update`/`group_info` عادية من `<call-id>@call`، تحمل إدخالين من نوع `<user>` — المضيف والضيف جنبًا إلى جنب:

| الحقل | إدخال المضيف | إدخال الضيف |
|-------|-----------|--------------|
| `jid` | `48615137533978` (الجهاز 24 تحت `<device>`) | `29554559176938` (الجهاز 0) |
| `type` | `admin` | *(غائب — بلا دور مرتفع)* |
| `account_kind` | *(غائب)* | `guest` |
| `push_name` | *(غائب في هذا الإدخال)* | `Baron als Gast ohne wa` — الاسم المُرسَل في `link_join` §4.2، منسوخ حرفيًا إلى قائمة المشاركين |
| `state` | `connected` | `connected` |
| منصة الجهاز `platform` | `web` | `web` |
| معرّف الجهاز `pid` | `0` | `1` |

JID الضيف (`29554559176938`) من نفس فئة شكل العنونة (`type=1`، `domainType=1`، أي بنمط LID، §2) كالتي للمضيف، ويُخصَّص جديدًا من الخادم لهذه المكالمة — وهو ليس هوية حساب جلسة الانضمام نفسها. معرّف جهاز `pid` (`1` للضيف) يطابق `self_pid="1"` في كتلة الـ relay بالـ stanza نفسها (§7) — معرّف المشارك لكل جهاز في قائمة المشاركين ومعرّف المشارك الخاص بـ relay هما نفس الرقم.

**Unknown**: ما إذا كان JID الضيف هذا يُعاد استخدامه عبر انضمامات متكررة لنفس الرابط من نفس المتصفح/الجلسة، ومدة الاحتفاظ به، وما إذا كان مرئيًا للمضيف بما يتجاوز `push_name` و`account_kind`.

---

## 7. تسليم الـ relay والمفتاح عند القبول (tested)

تحمل stanza القبول نفسها كتلة `<relay>`، أخًا لـ `<group_info>`، تعطي الضيف كل ما يحتاجه للوصول إلى الوسائط دون جولات ذهاب وعودة إضافية. الحقول تطابق القواعد النحوية في WA_CALL_SIGNALING.md §8.2؛ هذا القسم يضيف تفاصيل ملموسة على مستوى السلك تركها ذلك التقرير مفتوحة.

| العنصر الابن | العدد المرصود | ملاحظات |
|-------|-----------|-------|
| `<token id=N>` | 3 (المعرّفات 0، 1، 2) | ثنائي خام، 194 بايت لكل واحد |
| `<auth_token id=0>` | 1 | ثنائي خام، 70 بايت |
| `<key>` | 1 | 24 بايت على السلك — لكن هذه الـ24 بايت هي نفسها نص ASCII لسلسلة base64، تُفكّك ترميزها مرة أخرى إلى مفتاح خام مكوَّن من 16 بايت |
| `<hbh_key>` | 1 | 40 بايت على السلك — نفس النمط: نص ASCII بترميز base64، يُفكَّك إلى 30 بايت خام |
| `<te2 relay_id auth_token_id token_id domain_name relay_name c2r_rtt>` | 6 (عنصرا relay: `edgeray-ham3-1.wt.whatsapp.com`/`ham3c01`، `edgeray-ber1-1.wt.whatsapp.com`/`ber1c01`) | لا وجود لـ `<te>` — يؤكد قاعدة "لن يحدث الاثنان معًا"، هذه المكالمة استخدمت `te2` |
| سمات relay | `attribute_padding`، `transaction-id`، `self_pid`، `uuid`، `participant_uuid` | `self_pid="1"` يرتبط بمعرّف جهاز الضيف `pid` في `group_info` (§6) |
| `<participant pid jid>` | غير موجود | لم يُرصَد العنصر الابن الذي يربط معرّف المشارك بـ JID في §8.2 ضمن هذا الالتقاط الثنائي الأطراف؛ غير معروف ما إذا كان يظهر فقط في المكالمات الجماعية الأكبر |

`<key>` و`<hbh_key>` فقط يحملان الشكل المزدوج الترميز (عقدة ثنائية تحمل نص ASCII بترميز base64)؛ أما `<token>` و`<auth_token>` فثنائيان خامان بسيطان. الفائدة التي تجنيها هذه الطبقة المزدوجة مقارنةً بإرسال بايتات خام مباشرة أمر **unknown** (ربما من بقايا نقل داخلي موجَّه نحو النص، inferred).

العنصر الابن `<voip_settings uncompressed="1">`، وهو أيضًا أخ لـ `<group_info>`/`<relay>`، يحمل كتلة JSON لمعاملات المحرك (غير مضغوطة في هذا الالتقاط، بما يتوافق مع ملاحظة WA_CALL_SIGNALING.md §5.2 بأن الحمولات المضغوطة تُرفَض على مسار واحد على الأقل). وبداخلها، تحت الكائن `fs` (مفاتيح الميزات feature-switch): `"guest_calling_logging_enabled": "true"` — المفتاح الوحيد الخاص بالضيف في وثيقة إعدادات عامة بحجم ~32 كيلوبايت (`aec`، `bwe`، `decode`، `encode`، `sfu`، `rc`، ... — كلها ضبط عام لمحرك الوسائط، لا علاقة لها بانضمام الضيف). أحداث التتبّع (telemetry) التي يرسلها العميل المنضم حول هذه المكالمة تستخدم بشكل مستقل سلسلة الفئة `guest_calling` (رُصدت في كتل `w:stats`/WAM الخاصة بالعميل نفسه)، ما يطابق تسمية مفتاح الإعدادات.

أخَوان غير ضارَّين، `<uploadfieldstat/>` و`<userrate interval="0"/>`، يرافقان نفس الـ stanza؛ دون محتوى خاص بالضيف.

يرسل العميل فورًا `<ack class="call" type="group_update">` بسيطًا لهذه الدفعة (دون محتوى) — معالجة عادية وفق WA_CALL_SIGNALING.md §3.3 (لا يقع group_update في مجموعة الوسوم التي لا تتطلب إقرارًا فوريًا).

---

## 8. حركة ما بعد القبول (tested، مختصر)

بعد القبول، لا يمكن تمييز الحركة عن مكالمة عادية على نفس JID معرّف المكالمة: `mute_v2` (يُكتم المضيف صوت الضيف فورًا بعد القبول في هذا الالتقاط)، و`transport` (`transport-message-type="4"`، عنصر ابن `<net medium="2" protocol="0"/>`)، و`relaylatency` (في كلا الاتجاهين، كل منها يحمل `<te latency relay_name>` يشير إلى أسماء relay من §7)، وتغيّرات حالة `video` (`state="6"`، أي `Stopped` وفق جدول `kVideoState*` في WA_CALL_SIGNALING.md §13، مكرَّرة ثلاث مرات على التتابع السريع أثناء الإعداد). لا شيء من هذا خاص بالرابط؛ انظر WA_CALL_SIGNALING.md §§8، 13 للدلالة العامة.

---

## 9. رابط الفيديو مقابل رابط الصوت فقط — اختلافات مرصودة (tested)

| الجانب | رابط الفيديو | رابط الصوت فقط |
|--------|-----------|------------------|
| سمة `media` في `link_query`/`link_join` | `video` | `audio` |
| عناصر `link_join` الأبناء | `<audio>`، `<video>`، `<net>`، `<capability>` | `<audio>`، `<net>`، `<capability>` — `<video>` محذوف |
| سمة `media` في إقرار `waiting_room` | `video` | `audio` |
| آليات غرفة الانتظار / أهلية الضيف | متطابقة | متطابقة |

لم يُرصَد أي اختلاف بروتوكولي آخر بين الحالتين؛ يُحمل نوع الوسائط من البداية إلى النهاية كسمة بسيطة، لا كعائلة stanza مختلفة.

---

## 10. الاختلافات عن مكالمة فردية أو جماعية عادية

| الجانب | مكالمة فردية/جماعية عادية (WA_CALL_SIGNALING.md) | انضمام ضيف برابط (هذا التقرير) |
|--------|------------------------------------------------|-------------------------------|
| stanza الدخول | `offer` إلى JID نظير/جماعة معروف | `link_query` ثم `link_join` إلى نطاق `call` العاري |
| مفتاح المكالمة | `Message.call.callKey` مشفَّر بـ Signal لكل جهاز داخل offer | غير مرصود في قبول هذا الالتقاط؛ يستلم الضيف مادة relay/المفتاح (§7) مباشرة، لا مفتاح مكالمة مُغلَّف بـ Signal — بما يتوافق مع عدم وجود جلسة Signal ثنائية بين الضيف والمضيف |
| هوية المتصل/المتلقي | كلا الطرفين JID معروف قبل بدء المكالمة | الهوية الحقيقية للطرف المنضم لا تُكشَف في قائمة المشاركين؛ يخصِّص الخادم JID جديدًا ويضع له وسم `account_kind="guest"` |
| القبول | لا يوجد — offer/accept هي البوابة الوحيدة | غرفة انتظار اختيارية: `waiting_room enabled`، يُحتجَز فيها حتى قبول (غير مرصود، من جانب المضيف) |
| تسليم قائمة المشاركين | `group_info` داخل offer أو تحديث لاحق | دفعة `group_update`/`group_info` من `<call-id>@call`، مُجمَّعة مع `<relay>` و`<voip_settings>` في نفس الـ stanza |
| مخاطبة JID | JID النظير/الجماعة طوال الوقت | نطاق `call` العاري حتى وجود معرّف مكالمة، ثم `<call-id>@call` |

غياب مفتاح المكالمة لكل جهاز بالنسبة للضيف (الصف 2) هو الاختلاف الأكثر تأثيرًا، وهو **tested** فقط بصفته غيابًا في هذا الالتقاط — غير مؤكَّد كقاعدة بروتوكولية؛ ويتوافق أيضًا مع ملاحظة WA_CALL_SIGNALING.md §9.2 بأن عروض المجموعة لا تحمل مفتاحًا لكل جهاز وأن المفاتيح تُعاد مشاركتها خارج النطاق (`enc_rekey`). ما إذا كان الضيف يستلم `enc_rekey` في أي وقت، وما إذا كان صالحًا للاستخدام على الإطلاق، يُحسَم في §15.1: نعم في الحالتين — يُفكُّ تشفيره ويُثبَّت في محرك الوسائط كما عند أي مشارك آخر.

---

## 11. حالات الخطأ / المزالق

| العرض | السبب | الإصلاح / ملاحظة |
|---------|-------|-----------|
| إقرار `link_query` بلا `call-id` | لم يُحلَّل الرابط إلى مكالمة جارية/قابلة للبدء بعد | طبيعي لمعاينة عارية؛ يصل معرّف المكالمة فقط في إقرار `link_join` |
| الضيف عالق بعد إقرار `link_join`، تُتبادَل نبضات القلب فقط | غرفة الانتظار مفعَّلة والمضيف لم يقبل بعد | يتطلب إجراءً من جانب المضيف؛ غير مرئي من اتصال الضيف |
| `link_join` يحمل عنصرًا ابنًا `<video>` لرابط صوت فقط | خطأ في العميل — يُظهر الالتقاطان أن هذا العنصر الابن يجب أن يكون غائبًا تمامًا عند `media="audio"` | حذف `<video>` لانضمامات الصوت فقط |
| ظهور JID حساب الضيف نفسه في قائمة مشاركي المكالمة بدلًا من JID ضيف جديد | مسار انضمام خاطئ (`offer`/انضمام جماعي عادي عِوَضًا عن `link_join`) | استخدم `link_query`→`link_join` للحصول على معالجة `account_kind="guest"` |
| الضيف لا يستلم مفتاح مكالمة لكنه يملك مادة relay/المفتاح | متوقَّع لهذا المسار (§10) — الضيف لا يستلم مفتاحًا مُغلَّفًا بـ Signal كما يستلمه المتلقي العادي | لا تعامل ذلك كفشل في فك التشفير |

---

## 12. تمييزات أساسية

| لا تخلط بين | وبين |
|-----------------|------|
| **رمز** رابط المكالمة (Token) (22 حرفًا، يواجه الـ URL) | **معرّف** المكالمة (Call-id) (32 حرفًا سداسي عشري، يواجه البروتوكول، يظهر فقط بعد `link_join`) |
| JID نطاق `call` العاري (قبل معرّف المكالمة) | `<call-id>@call` (بعد معرّف المكالمة) — كلاهما "JID نطاق المكالمة" في مراحل مختلفة، لا عنوانان غير مرتبطين |
| `is_guest_eligible` (إعداد الرابط: هل يمكن *لأي شخص* الانضمام لهذا الرابط كضيف) | `waiting_room enabled` (إعداد الرابط: هل يُحتجَز الضيوف للقبول) — علامتان مستقلتان، تُعادان كصدى في نفس الإقرارات |
| `push_name` الضيف في `link_join` (نص حر، يُختار لكل انضمام) | اسم ملف WhatsApp الشخصي الخاص بالحساب المنضم (ليس ما ينتهي به الأمر في قائمة المشاركين لانضمام ضيف) |
| بايتات `<key>` / `<hbh_key>` على السلك (عقدة ثنائية تحتوي نص ASCII بترميز base64، يلزمها فك ترميز مزدوج) | بايتات `<token>` / `<auth_token>` على السلك (ثنائي خام بسيط، فك ترميز واحد) |
| تخصيص JID الضيف (من جانب الخادم، عند القبول، لكل مكالمة) | JIDs LID/PN العادية (على مستوى الحساب، دائمة) |

---

## 13. التدفق الكامل (انضمام ضيف، من الالتقاط)

```
[Guest client]  already has a chatd session (own identity, not used for the call)
     │  <call to="@call"><link_query token media/></call>
     ▼
[WA Server]  resolves the token
     │  ack: link_creator, media, token, <guest is_guest_eligible/>, <waiting_room enabled/>
     ▼
[Guest client]  <call to="@call"><link_join token media push_name><audio/>[<video/>]<net/><capability/></link_join></call>
     ▼
[WA Server]  starts/resolves the call
     │  ack: <waiting_room link-token media call-id call-creator enabled/>, <guest is_guest_eligible/>
     ▼
[Guest client]  learns call-id → addresses it as <call-id>@call from now on
     │  <call to="<call-id>@call"><heartbeat call-id call-creator type="waiting_room"/></call>  (repeats)
     ▼
[Host, out of band — not in this capture]  taps Admit (waiting_room_toggle/_admit)
     ▼
[WA Server]  <call from="<call-id>@call"><group_update><group_info ...>
                 <user host .../><user account_kind="guest" push_name jid=<allocated> .../>
              </group_info>
              <relay token×N auth_token key hbh_key te2×N/>
              <voip_settings uncompressed fs.guest_calling_logging_enabled=true/>
              </group_update></call>
     │  ack: <ack class="call" type="group_update"/>
     ▼
[Both]  ordinary call traffic on <call-id>@call: mute_v2, transport, relaylatency, video state
              (see WA_CALL_SIGNALING.md §§8, 13 for generic semantics)
```

---

## 14. تسجيل الضيف (عميل الويب، tested)

جلسة متصفح بلا حساب حقًا — دون تسجيل دخول سابق إلى WhatsApp — تسجِّل هوية مؤقتة (throwaway) قبل أن ترسل `link_query` على الإطلاق. الدليل: التقاط CDP لجلسة واحدة بقيادة إنسان تفتح رابط مكالمة حقيقيًا في متصفح؛ لم يكن أي شيء في التدفق أدناه مؤتمتًا أو مكتوبًا كسكريبت بعد نقطة فتح الصفحة وكتابة اسم.

```
GET https://v.whatsapp.net/v2/guest_reg?...
```

| المعامل | مثال | المعنى |
|-------|---------|---------|
| `mcc` / `mnc` | `310` / `999` | رموز مشغّل افتراضية (dummy) |
| `lc` / `lg` | locale (مثل `DE`/`DE`) | لغة واجهة المستخدم |
| `device_id` | uuid | معرّف جهاز يُنشئه المتصفح |
| `access_session_id` | uuid | معرّف الجلسة |
| `authkey` | base64، 32 بايت | مفتاح Noise العام الثابت من نوع Curve25519 |
| `e_regid` | base64، 4 بايت | معرّف التسجيل |
| `e_keytype` | base64، 1 بايت | `0x05` = Curve25519 |
| `e_ident` | base64، 32 بايت | مفتاح هوية Signal العام |
| `e_skey_id` / `e_skey_val` / `e_skey_sig` | — | معرّف المفتاح الموقَّع المسبق (signed-prekey)، المفتاح العام (32 بايت)، التوقيع (64 بايت) |
| `os_name` / `os_version` / `browser` / `browser_version` | حقائق UA | بصمة العميل |
| `web_build_version` | مثل `2.3000.1052682108` | إصدار بناء العميل |
| `guest_type` | `guest_calling` | يعلّم هذا كتسجيل ضيف لرابط مكالمة |
| `invite_code` | رمز (token) الرابط | أي رابط ينضم إليه الضيف |
| `guest_name` | نص حر | اسم العرض الذي كتبه الضيف |
| `id` | 20 بايت خام | يأخذ الموضع الذي يشغله رقم الهاتف في التسجيل العادي |
| `backup_token` | 20 بايت خام | يساوي `id` في هذا الالتقاط |

الاستجابة (200، لم يُلتَقط المتن) تُعيد بيانات الاعتماد التي يسجّل الضيف الدخول بها. من الناحية البنيوية هذه هي **حزمة التسجيل نفسها** (regid، مفتاح الهوية، المفتاح الموقَّع المسبق، التوقيع) كما في تسجيل WhatsApp العادي — `guest_type`/`invite_code`/`guest_name` هي الإضافات الوحيدة الخاصة بالضيف، و`guest_reg` نقطة نهاية (endpoint) مستقلة عن مسار `/v2/reg` العادي (**found**، أسماء مضيف/مسارات مختلفة مرصودة؛ لم تُقابَل مع كود تسجيل Android نفسه هنا — انظر ملاحظة نطاق `WA_MOBILE_REGISTRATION` إذا كان ذلك الموضوع مغطًّى في مكان آخر).

كان موجودًا على الصفحة إدخال في قائمة السماح CSP لمزوّد تحدٍّ (challenge) لمكافحة الأتمتة، وكود تهيئة الضيف (guest-bootstrap) يشير إلى مفهوم captcha/تحدٍّ، لكن لم يُطلَب أو يُرسَل أي رمز تحدٍّ في هذه الجلسة منخفضة الحجم بقيادة إنسان (**tested**: غائب هنا؛ **unknown**: تحت أي شروط يُفعَّل — الفرضية العاملة هي بوابة مكافحة إساءة استخدام مبنية على المخاطر (risk-based)، غير مؤكَّدة). لا يتعمّق هذا التقرير أكثر في ذلك الضابط؛ القيام بذلك يعني استكشاف آلية مكافحة إساءة استخدام، وهو خارج نطاق هذا التقرير.

دليل من جانب العميل على أن هذا مسار كود مستقل وواعٍ بالضيف (found، مجموعة فرعية تمثيلية من أسماء وحدات (module) مشابهة كثيرة رُصدت): وحدة لمعالجة اسم المشارك، ووحدة مراسلة/استمرار مهام (job-persistence) خاصة بالضيف تختلف عن نظيراتها في عميل الدردشة العادي، بالإضافة إلى وحدة مُسمّاة حرفيًا لسؤال "هل واجهة المستخدم لهذه المكالمة تعمل لضيف".

## 15. نقل Noise لجلسة ضيف (tested)

تسجِّل هوية الضيف المسجَّلة الدخول عبر **النقل نفسه** الموثَّق مسبقًا في [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md): WebSocket مسبوق بطول (length-prefixed) إلى `wss://web.whatsapp.com/ws/chat` (رُصد منفذ بديل `5222`)، وتصدير `WA` + الإصدار (prologue)، ونفس تسلسل رسائل Noise XX (ClientHello → ServerHello مع سلسلة الشهادات → ClientFinish مشفَّر يحمل المفتاح الثابت/الهوية → أول `ClientPayload` مشفَّر). لا شيء في إطار (framing) التراسل التمهيدي (handshake) يختلف لضيف؛ هذا يؤكد بشكل مستقل، من منصة عميل ثانية (متصفح، لا تطبيق Android المغطى في مكان آخر من هذا المشروع)، أن ضيوف روابط المكالمات هم عملاء Noise XX عاديون، لا بروتوكول خفيف موازٍ.

حقيقة واحدة على مستوى proto يضيفها هذا: يُعرِّف `ClientPayload` مسبقًا حقل `AccountType` (`DEFAULT = 0`، `GUEST = 1`) في مخطط proto المشترك لـ WhatsApp. وجد [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md) أن هذا الحقل موجود لكنه غير مكتوب على Android (لا يوجد مسار كود يضبطه — Android لا يكون ضيفًا أبدًا). جلسة ضيف من متصفح هي العميل الذي يضبطه فعليًا: `accountType = GUEST` هو الاختلاف الوحيد في `ClientPayload` بين تسجيل دخول ضيف وتسجيل دخول عميل عادي، بالإضافة إلى أن الهوية تأتي من `guest_reg` (§14) عِوَضًا عن تسجيل الهاتف العادي ولا تحمل بيانات إقران جهاز (device-pairing).

جلسة ضيف ثانية مستقلة استخرجت ذلك التفصيل الأعمق على مستوى الدوال مباشرة: 106 سكريبتات نُفِّذت فعليًا خلال جلسة ضيف جديدة (21 ميجابايت، سُحبت عبر `Debugger.getScriptSource`، لا جلبًا ثابتًا (static fetch) — الحِزَم الكسولة/الخاصة بالـ worker التي لم يستطع التقاط §14 الوصول إليها) تتضمن باني `ClientPayload` الخاص بالضيف حرفيًا (**found**، مصدر حرفي):

```js
{
  product:     WAWebProtobufsWa6.pb.ClientPayload$Product.WHATSAPP_LID,
  accountType: WAWebProtobufsWa6.pb.ClientPayload$AccountType.GUEST
}
```

ما يؤكد التعداد (enum) كـ `AccountType = {DEFAULT: 0, GUEST: 1}` و`Product.WHATSAPP_LID = 4`. و`Wa6.pb` في هذه الحزمة هو نفس مخطط proto المشترك المشار إليه أعلاه.

نفس التفريغ (dump) يحلّ سلسلة الوحدات (module chain) خلف التراسل التمهيدي، وكلها found بصفتها إعلانات تبعية (dependency) بسيطة في الكود المنفَّذ، لا مستنتجة من السلوك:

```
WAComms                — top-level connection manager (Smax ping RPCs, retry loop)
 └ WAWebWatchedSocket  — holds both WS URLs: wss://web.whatsapp.com/ws/chat and the :5222 fallback
    └ WANoiseHandshake — Noise XX
       └ WANoiseSocket — AES-GCM record layer
          └ WAFrameSocket — 3-byte length framing
             └ WASocketTransport — raw WebSocket
```

هذا نفس المكدس (stack) الذي يستخدمه عميل عادي (غير ضيف) — لا يوجد فرع نقل خاص بالضيف تحت `WAWebGuestCoreBackendBootstrap`، الوحدة التي تجمِّع جلسة الضيف وتغذيها بعد ذلك في خط الأنابيب العادي `WAComms`/`WAWebClientPayload` عبر `WAWebGuestCoreBackendApi` (أكثر من 80 دالة جسر (bridge)، بما فيها تنفيذات جسر منفصلة لـ socket/الهوية/VoIP). ويمر تبادل إشارات مكالمة الضيف عبر `WAWebGuestCallingVoipBridge` → `WAWebVoipBridgeSignalingHandlers`، الذي يسلِّم إلى نفس `WAWebHandleVoipCall`/`WAWebVoipStackInterface` الذي تستخدمه مكالمة عادية — أي أن مسار الضيف طبقة رقيقة من bootstrap/جسر أمام الأجزاء الداخلية العادية للعميل، لا تنفيذًا موازيًا.

ما لم تحسمه جلستا المتصفح أعلاه: متن استجابة HTTP الخاص بـ `guest_reg` — لم تلتقطه أي منهما، فلم تستطع كلتاهما وصف الهوية إلا كما *تُستخدَم* على السلك، لا ما يعيده الخادم مقابلها.

### 15.1 استجابة `guest_reg` و`ClientPayload` تسجيل الدخول، محسومان بانضمام عميل مباشر (tested)

مصدر ثالث يسدّ تلك الثغرة: velowa (المشروع العميل النشط الذي تُكتَب من أجله أمثلة التقارير في هذا المستودع) ينفِّذ تدفق الضيف الموصوف في §14-§15 وشُغِّل مباشرةً مقابل رابط مكالمة حقيقي صُنع ذاتيًا — استدعاؤه الخاص لـ `guest_reg`، وتسجيل دخوله الخاص عبر Noise، و`link_query`/`link_join` الخاصين به، مفكوكة التشفير ومفكوكة الترميز من قِبل نفس هذا العميل (نفس معيار "tested" المستخدَم في التقاطات §2: عميل يقرأ جلسته الخاصة، لا اعتراض). حقيقتان لم تستطع التقاطات المتصفح أعلاه إظهارهما:

- **متن استجابة `guest_reg`**، عند `200`، هو JSON: `{ "ent_access_token": "<token>", "ent_canonical_fbid": "<digits>", "lid": "<digits>@lid", "status": "ok" }`. و`lid` هو رقم JID الضيف نفسه — **مُخصَّص وقت `guest_reg`**، لا فقط عند قبول المكالمة كما افترضت §14 (باستخدام التقاط المتصفح وحده، الذي لم يشاهد هذا المتن إطلاقًا). السؤال المفتوح في §16 بشأن هذا محسوم فيما يتعلق بالتوقيت؛ ويبدو `ent_access_token`/`ent_canonical_fbid` على شكل Graph API (قارن `access_token=WA|...` في استدعاء `graphql/` من §2)، لكن ما يُفترَض بعميل الضيف أن يفعله بهما، إن وُجد شيء على الإطلاق، لم يُختبَر.
- **يحتاج `ClientPayload` تسجيل الدخول أن يكون `username` مضبوطًا على رقم ذلك الـ `lid`.** تسجيل الدخول بـ `accountType = GUEST` / `product = WHATSAPP_LID` فقط (الحرفية المفرَّغة من §15، التي — لكونها كائنًا جزئيًا في المصدر، لا الحمولة الكاملة — تبيَّن أنها ليست القصة كاملة) يُكمِل التراسل التمهيدي Noise بشكل طبيعي، لكن الخادم بعد ذلك يغلق WebSocket تمامًا (دون إطار إغلاق close frame، إغلاق غير طبيعي) فورًا بعدها. إضافة `username = <رقم lid الصادر من guest_reg>` أصلحت ذلك: يبقى الاتصال قائمًا، وينجح `link_query`/`link_join` منه.

مع كلا الإصلاحين، سار التدفق الكامل في §13 من البداية إلى النهاية على رابط حقيقي، مرارًا: مسجَّل → تسجيل دخول Noise → `link_query` → `link_join` → احتُجز في غرفة الانتظار (`inWaitingRoom: true`) → قُبِل من المضيف → قائمة مشاركين `group_update` تسرد المضيف والضيف (`account_kind="guest"`، الاسم المختار) جنبًا إلى جنب → حركة عادية داخل المكالمة (`mute_v2`، `transport`، `relaylatency`، `enc_rekey`) على `<call-id>@call` → مغادرة نظيفة (`terminate` بمدة المكالمة، ثم `group_call_duration`) تُظهرها دفعة قائمة المشاركين التالية من المضيف نفسه بصفتها `state="terminated"`، لا كانقطاع. لا شيء في هذا التسلسل يختلف عن الأشكال المُلتقطة بالمتصفح في §4-§8.

أمر واحد يحسمه هذا التشغيل إلى جانب أشكال تبادل الإشارات: **`enc_rekey` الخاص بالضيف مفتاح مكالمة حقيقي قابل لفك التشفير ومُغلَّف بـ Signal**، لا شكلية فارغة. كانت §10 قد وضعت ما إذا كان الضيف يستلم واحدًا في أي وقت بصفته غير مرصود؛ وهنا فكّ الضيف تشفير مغلَّف `enc_rekey` من جهاز المضيف، وثبَّت المفتاح الناتج في محرك وسائطه، وقام اتصال relay — `status: 'connected'` بجلسة وسائط مباشرة، مع تطبيق المفتاح المشترَك (لا مجرد وجوده على السلك). هذا يعني أن للضيف كل ما لدى مشارك عادي بخصوص محتوى المكالمة الفعلي، لا تبادل الإشارات فقط: ملاحظة §10 عن "لا مفتاح مكالمة لكل جهاز" تصف التراسل التمهيدي للقبول فقط، لا مسار وسائط بقدرات مخفَّضة.

ملاحظة على مستوى البنية التحتية من نفس التشغيلات، لا صلة لها بالبروتوكول الخاص بـ WhatsApp نفسه: عميل HTTP بسيط (`fetch` الخاص بـ Node) يصل إلى `guest_reg` بمجموعة رؤوس (headers) متصفح واقعية، كان يحصل على نحو متقطع على لا استجابة لنحو 30 ثانية قبل `HTTP 408` بمتن فارغ، في حين كان الطلب نفسه عبر `curl` يستجيب باستمرار في 2-3 ثوانٍ. السبب غير مُثبَت (بصمة TLS/HTTP2 هي المشتبه به الواضح، غير مؤكَّدة)؛ مُدوَّن هنا فقط لأنه بخلاف ذلك قد يبدو كأن `guest_reg` نفسه غير مستقر.

---

## 16. المجهولات

| العنصر | الحالة |
|------|--------|
| موضع توليد الرمز (مصوغ على العميل مقابل مخصَّص من الخادم) | موضع استدعاء `createCallLink` لا يحمل معامل token (found)؛ المصدر الحقيقي native (unknown) |
| ما إذا كانت جلسة متصفح بلا حساب حقًا تُنتج نفس تسلسل stanza المفكوك التشفير | محسوم (§15.1): عميل من جانب الضيف يفكّ تشفير جلسته الخاصة حصل على نفس أشكال إقرارات `link_query`/`link_join` كما في §4، عبر نقل Noise XX نفسه بقيمة `ClientPayload.accountType = GUEST` |
| متن استجابة HTTP الخاص بـ `guest_reg` (شكل بيانات الاعتماد المُعادة إلى الضيف) | محسوم (§15.1): JSON `{ent_access_token, ent_canonical_fbid, lid, status:"ok"}`؛ يُخصَّص `lid` الضيف نفسه هنا، لا فقط عند القبول |
| شكل إجراء القبول من جانب المضيف (`waiting_room_toggle`/`_admit`) على السلك | ليس في هذا الالتقاط (أحادي الطرف)؛ وُصف فقط من تحليل WA_CALL_SIGNALING.md §10.3 الساكن |
| لماذا تبع القبول نبضة القلب الوحيدة المرصودة بهذه السرعة | مضيف متيقظ في مقابل شرط قبول تلقائي — لا يمكن التمييز بينهما من هذا الدليل |
| مدة بقاء JID الضيف / إعادة استخدامه عبر الانضمامات المتكررة | غير مرصود |
| ما إذا كان الضيف يستلم `enc_rekey` أو أي مفتاح مكالمة مُغلَّف بـ Signal في أي وقت | محسوم (§15.1): نعم — يستلمه الضيف، ويفكّ تشفيره، ويُثبَّت المفتاح في محرك الوسائط؛ ويقوم اتصال relay/الوسائط به |
| ربط `<participant pid jid>` تحت `<relay>` | غير موجود في هذا الالتقاط الثنائي الأطراف؛ غير معروف ما إذا كانت المكالمات الجماعية مع ضيوف تستخدمه |
| الغرض من الترميز المزدوج بـ base64 على `<key>`/`<hbh_key>` مقابل `<token>`/`<auth_token>` الخام | unknown |
| `connected-limit` كحد قابل للضبط من العميل مقابل مخصَّص دائمًا من الخادم | لم يُعثر على دالة ضبط من العميل (found: يُعاد من الخادم فقط)؛ ولا يزال كذلك في 2.27.2.2 (§17) |
| حدود المعدل / ضوابط سوء الاستخدام على إنشاء الروابط أو انضمامات الضيوف | لم يُعثر على شيء من جانب العميل؛ سلوك الخادم unknown |
</content>

---

## 17. إعادة التحقق في 2.27.2.2 (ساكن، المستهلك + Business)

جرى التحقق مقابل أشجار apktool لـ 2.27.2.2 و`libwhatsapp.so` المستخرج (وجود السلاسل فقط، دون فك تجميع في native ودون تشغيل). النطاق: ادعاءات جانب APK (**found**) في §1 و§3. أشكال السلك في §4-§15 مأخوذة من التقاطات لإصدارات أقدم وعميل ويب، و**لم** تُختبر من جديد؛ ويبقى الترويسة على 2.26.41.6. لم يُعثر على أي تغيير في مفردات السلك لمسار الرابط في إعادة التحقق من call-signaling الخاصة بـ research archive (تغيّرت معرّفات الأصناف فقط).

| الادعاء | نتيجة 2.27.2.2 | المستوى |
|---------|----------------|---------|
| `Voip.createCallLink(isVideo, eventStartTimeSec, waitingRoomEnabled)`، بلا معامل token | دون تغيير: `native createCallLink(ZJZ)V` في `Voip` (المستهلك وBusiness)؛ و`VoipNativeImpl` يمرّره | found |
| `Voip.kCallLinkTokenLength` = 22 | دون تغيير (`0x16`، المستهلك وBusiness) | found |
| حقول `CallLinkInfo` (creatorJid, token, videoEnabled, eventStartTsSec, isGuestEligible, linkState, waitingRoomState, self) | دون تغيير، الحقول الثمانية نفسها؛ إضافةً إلى الثابت `DEFAULT_CALL_LINK_CALL_ID` = `"default"` | found |
| نقاط الدخول `CreateCallLinkBottomSheet`، `EventCallLinkManager.createCallLink`؛ وسم السجل `CallLinkManager/actionCreateCallLink` / `...ForEvent` | موجودة (`CreateCallLinkBottomSheet`، `EventCallLinkManager$createCallLink$3`؛ وسلسلتا السجل في `X/F4Y` و`X/Ofu`) | found |
| مُنشئ رابط المشاركة | تغيّر إلى `X/Nmf.A01` (صف §3)؛ و`kCallLinkTokenLength` وشكل الرابط دون تغيير | found |
| native يبني `link_create` (`wa_call_link_create_v2`) | السلسلة لا تزال موجودة في `libwhatsapp.so` (السجل `wa_call_link_create_v2 bad start time %lu`)؛ والشقيقة `wa_call_link_edit` موجودة أيضًا | found |
| `link_create` / `link_query` / `link_join` وسوم stanza للمكالمة تُوزَّع في Java | `OutgoingSignalingHandler` (انتقل dex من `smali_classes9` إلى `smali_classes8`) لا يزال يحوي const-strings `link_create` و`link_query` و`link_join` | found |

### 17.1 سلاسل native التي تدعم §4-§7 (سلاسل found؛ دلالات السلك كما في تلك الأقسام)

| السلسلة في `libwhatsapp.so` | الصلة |
|-----------------------------|-------|
| `serialize_link_query`, `make_and_send_link_query` | native يبني stanza الـ `link_query` (§4.1) |
| أخطاء `fill_waiting_room` التي تسمّي السمات `call-creator` و`link-token` و`call-id` و`media`، إضافةً إلى `fill_waiting_room_user` (`jid`) | محلّل native لإقرار `<waiting_room>` (§4.2) يقرأ هذه السمات بالضبط |
| `make_and_send_waiting_room_admit` / `_deny` / `_leave`، وسجل إقرار `waiting_room_toggle` (رمز الرابط، منشئ المكالمة، معرّف المكالمة)، و`waiting_room_timeout`، و`waiting_room_receipt` | توجد إجراءات غرفة انتظار native للمضيف/الضيف إلى جانب نبضة القلب في §5؛ وتبقى أشكال السلك غير مرصودة (**unknown**) |
| `vp->guest_calling_logging_enabled`, `is_guest_participant`, `call_has_guest`, `num_connected_guest_participants`, `send_update_lid_display_info_event_for_guests` | معالجة الضيف في جانب native؛ واسم معامل voip يطابق مفتاح `fs` في §7 |
| `Handle MESSAGE CriticalGroupUpdate ... connected_limit: %d, link_token: %s ...`, `wa_call_group_get_connected_limit`, `max connected limit exceeded %d` | يُحلَّل `connected-limit` (§3، §16) من تحديث المجموعة ويُقرأ في native فقط؛ ولا تزال لا توجد دالة ضبط من العميل (**found**: غياب في السلاسل/smali، وليس دليلًا على الغياب) |

واجهة الضيف في العميل: `GuestCallingLinkNuxBottomSheet` مع علم shared-pref باسم `has_seen_guest_calling_nux` (**found**، smali). و`GuestMetaConfigFetchMutation` (جلب إعدادات Meta دون مصادقة، بحسب مسح dev-beta في research archive) موجود في التطبيقين؛ وما إذا كان مسار مكالمة الضيف يستخدمه **unknown**.

تغييرات المكالمات الأخرى في 2.27.2.2 (عروض مكالمات موقّعة بـ Muse عبر WebSocket للإشارات، وسجّل HBH SRTP، وprotos الخاصة بـ Hera للأجهزة القابلة للارتداء) **غير** ظاهرة على مسار الرابط؛ وما إذا كان `link_join` يستطيع استخدام المسار الموقّع بـ Muse **unknown**.
