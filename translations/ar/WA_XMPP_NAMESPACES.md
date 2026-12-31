<!-- src-sha1: b9d7780cd7566e4458594995bbf42ad900589312 -->
# مساحات أسماء WhatsApp XMPP (Android) — Full RE Report
**الإصدار:** 2.27.2.2 (أُعيد مسح literals مساحات الأسماء وأصناف البناء؛ أشجار العقد في الأقسام الأقدم موسومة بـ 2.26.20.8) | **التاريخ:** 2026-12-31
**النطاق:** كل `xmlns` / مساحة أسماء IQ يُلحقها عميل Android بـ stanzas الـ XMPP الثنائية، مجمَّعة حسب الميزة مع الاتجاه ونوع IQ والسمات ومستوى الدليل؛ مساحات الأسماء ذات البادئة (`w:`/`urn:xmpp:`/`fb:`) والمساحات العارية؛ رموز أنواع الإشعارات الواردة؛ فروقات الإصدارات 2.26.20.8 ← 2.27.2.2؛ الفروق بين العميل الاستهلاكي وBusiness

---

## 1. نظرة عامة

يتحدث عميل Android بـ XMPP ثنائي (راجع `WA_BINARY_NODE_ENCODING.md` و`WA_NOISE_TRANSPORT.md`). يحمل كل IQ القيمة `xmlns="<namespace>"` على جذره؛ وتحدد مساحة الأسماء معالج جانب الخادم، ويحدد `type` (`get`/`set`/`result`/`error`) الفعل. مساحات الأسماء هي string literals في smali (`const-string "xmlns"` تتبعها القيمة) وقاموس الرموز الثنائي لـ 2.27.2.2 (`X/1o7`، found: يحمل `fb:thrift_iq` و`fb:multiway` و`urn:xmpp:ping` و`urn:xmpp:whatsapp:dirty` و`w:*` كمدخلات قاموس، أي رموز سلكية).

| المقياس (2.27.2.2) | القيمة | المستوى |
|---|---|---|
| literals مساحات الأسماء ذات البادئة، العميل الاستهلاكي `com.whatsapp` | **29** | `found` |
| literals مساحات الأسماء ذات البادئة، Business `com.whatsapp.w4b` | **30** (تضيف `w:biz_utils`) | `found` |
| مساحات الأسماء العارية المسندة مباشرةً إلى `xmlns` (استهلاكي، مسح التجاور، دون الضوضاء) | نحو 21 (القسم 3) | `found` |
| مساحات الأسماء ذات شجرة عقد موثَّقة (مصدر 2.26.20.8) | 13 | `found` (2.26.20.8) |
| مساحات الأسماء المرئية كـ literal فقط، دون عكس الشجرة | انظر القسم 7 | `unknown` |

لم يُشغَّل شيء هنا مقابل خادم حي: كل صف هو `found` (literal / builder مقروء من smali) ما لم يُوسَم بـ `inferred` أو `unknown`؛ ولا صف `tested`.

### 1.1 التقارير ذات الصلة (إحالات متبادلة، دون تكرار)

| التقرير | يغطي |
|---|---|
| `WA_XML_STANZAS.md` | مجموعة Web Smax، وجدول server-push، وأشجار عقد 2.26.20.8 (status, w:pay, w:stats, encrypt, tos, SyncD, md, call)، وسرد فروقات الإصدارات لمجموعة مساحات الأسماء |
| `WA_USYNC.md` | استعلامات `usync` |
| `WA_GROUPS_AND_COMMUNITIES.md`, `WA_GROUP_HISTORY.md` | `w:g2`, `w:gp2` |
| `WA_INTEROP.md` | `w:interop` |
| `WA_APPSTATE_SYNC.md` | `w:sync:app:state` |
| `WA_LINKED_DEVICE_PAIRING.md` | `md`, `link_code_companion_reg` |
| `WA_PAYMENTS.md` | `w:pay`، ومساحات الأسماء العارية المجاورة للمدفوعات |
| `WA_WAM_ANALYTICS.md`, `WA_BAN_SYSTEM_DEEP_EN.md` | `w:stats`, `privatestats` |
| `WA_TCTOKEN_CSTOKEN.md` | IQ رمز `privacy`، وtctoken في `w:profile:picture` |
| `WA_ACCOUNT_SECURITY.md` | `urn:xmpp:whatsapp:account`، وpasskey، و2FA، و`w:auth:*` |
| `WA_CLIENT_INTEGRITY.md` | `waffle` |
| `WA_MEDIA_UPLOAD.md` | `w:m` (media_conn) |
| `WA_BROADCAST_LISTS.md` | `w:b` |
| `WA_AB_PROPS.md` | `abt` |
| `WA_GRAPHQL_MEX_IDS.md` | عمليات `w:mex` |
| `WA_CALL_SIGNALING.md` | stanza الـ `<call>` |

معرّفات الأصناف المشوَّشة أدناه خاصة بـ 2.27.2.2 وتتبدّل مع كل بناء؛ لا تُعِد استخدامها لإصدار آخر.

---

## 2. المنهج وقواعد الدليل

| البند | التفصيل |
|---|---|
| شجرة المصدر | الاستهلاكي `WA-APK-BETA/2.27.2.2/apktool-base`، وBusiness `2.27.2.2-business/apktool-base` (smali، كل أدلة `smali*`) |
| مسح البادئات | `const-string(/jumbo) vN, "w:|urn:xmpp:|fb:..."` على كل الأدلة؛ توسيع فئة المحارف يعطي المجموعة نفسها |
| مسح الكلمات العارية | `const-string "xmlns"` تتبعها قيمة `const-string` خلال 8 أسطر؛ أُكِّدت أسماء الأصناف الناتجة بقراءة literals المحيطة لأكثر من 20 builder (`found`) |
| الاتجاه | out = صنف builder ينشئ IQ ويرسله؛ in = تظهر مساحة الأسماء/النوع في جدول توزيع إشعار/إيصال؛ "both" فقط حيث يوجد الاثنان |
| الفعل | `get`/`set` يُقرآن من literal المجاور لـ `type` في builder؛ غياب literal = `unknown` |
| غير مغطى | مساحات الأسماء المبنية بضمّ السلاسل، وstanzas المبنية في الكود native (`libwhatsapp.so`, `libwhatsappmerged.so`) غير مرئية لمسح literals (`unknown` بحكم البناء) |
| ضوضاء استدلالية | تصيب مسوح التجاور أيضًا أصنافًا غير ذات صلة (`X/9r0`, `X/RS7`, `X/BHh`, `X/Jwb` تحمل `type`/`spam`/`qr` كسلاسل عادية)؛ هذه الإصابات مستبعدة أدناه |

---

## 3. الفهرس حسب الميزة

الأعمدة: Namespace | الاتجاه والفعل | السمات / الأبناء المرئية في builder (`found`) | الدليل (صنف 2.27.2.2) | المستوى. الأدوار في نص "الاستخدام" `inferred` من literals ما لم تُذكر شجرة 2.26.20.8.

### 3.1 النقل، keepalive، push، الإعدادات

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `urn:xmpp:ping` | literal فقط (قاموس الرموز وتوزيع stanza) | — | `X/1nO`, `X/1o7` | `found` (literal)؛ builder `unknown` |
| `urn:xmpp:whatsapp:push` | out, `set` (تسجيل) و`get` (إعداد) | `config`, `version`, `platform` (`gcm`, `fbns`, `apple`, `apple_dev`, `apple_inhouse`, `smbi`, `smbi_dev`, `worki*`, `web`, `wns`, `sms`, `voice`), `pkey`, `num_acc`, `voip_payload_type`, `app_mute`, `adm`, `settings` | `X/E2r` (set), `X/1od` (get), `X/Jyh` | `found`؛ الدلالات `inferred` (تسجيل رمز push) |
| `urn:xmpp:whatsapp:dirty` | in (dirty-bit) / out (clean) | `ib` > `dirty` (`type`, `t`); `clean` | `X/0zM`, `X/1o7` | `found` (literal)؛ تدفق `<ib><dirty type="account"/>` هو `inferred` (2.26.20.8) |
| `fb:update` | in (رمز نوع الإشعار) | — | `X/DbD`, `X/DmW` | `found` |
| `w:m` | out, `get` | `media_conn` > `auth_token`, `auth_ttl`, `conn_ttl`, `hosts`, `hostname`, `ip4`, `ip6`, `class`, `fallback_*`, `download_buckets`, `max_buckets`, `max_autodownload_retry`, `max_manual_retry`, `is_new`, `force_ip` | `X/0c9` (RouteSelector) | `found`؛ راجع `WA_MEDIA_UPLOAD.md` |
| `abt` | out, `get` | `props`, `protocol`, `hash`, `refresh_id`, `ab_props:sys:config_hash` | `X/NZx` (تحديث AB props)؛ `X/CdJ` (AB props للمجموعات، `hash`) | `found`؛ راجع `WA_AB_PROPS.md` |
| `w:mex` | out, `get` | `query` (`query_id`) | `X/0T2` | `found`؛ GraphQL عبر IQ، والعمليات في `WA_GRAPHQL_MEX_IDS.md` |
| `fb:graphql` | out, `get` | `smax_id`, `version`, `algorithm` `rsa2048`, `encryption_metadata` (`nonce`, `auth_tag`, `encrypted_key`, `encrypted_data`, `auth_metadata`), `timestamp` | `X/FhF`, `X/FhG` (+ ثوابت `X/FhI`, `X/FhJ`) | `found`؛ دور الحمولة `inferred` |
| `fb:multiway` | literal فقط | — | `X/1o7` (قاموس الرموز) | `found` (literal)؛ الاستخدام `unknown` |
| `fb:thrift_iq` | out, `get` (3 builders، لا `set` موجود) | `smax_id` `4` + `account_number`/`code`/`expected_source_url` (سياق CTWA، `X/RIv`)؛ `smax_id` `91` (`X/Gx7`)؛ `verify_link` (`DeepLinkActivity`) | استهلاكي؛ Business فيه إصابات literal أكثر (16 مقابل 4) | `found`؛ وسم `set` لتقرير الأخطاء `105` في 2.26.20.8 هو `unknown` هنا |

### 3.2 الحساب، المصادقة، الأمان

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `urn:xmpp:whatsapp:account` | out, `get` و`set` | 2FA: `2fa` > `code`, `email`; GDPR: `gdpr` `action="request"` `report_type`; مفتاح تشفير النسخ الاحتياطي المشفَّر: `crypto`, `version`, `password`, `google`, `action` `create`/`get`; literals إدارة الحساب | `X/1Nr` (set 2FA), `X/1Nt` (get 2FA), `Gsi` (طلب تقرير GDPR), `BackupSendMethods`, `X/0zM`؛ 11 صنفًا إجمالًا | `found`؛ راجع `WA_ACCOUNT_SECURITY.md` |
| `w:account_defence` | out, `set` | `smax_id`, `approve` (`true`), `device_logout`, `code`, `id` | `X/JgO` | `found`؛ دور "الدفاع ضد الاستيلاء على الحساب" هو `inferred` |
| `w:auth:key` | out, `set` | `key`, `keystore`؛ عدّادات العميل `remaining_auth_key_rotation_attempts`, `last_succeeded_/last_failed_auth_key_rotation_attempt` | `X/1TK` | `found`؛ مقترن بنوع الإشعار `authkey_rotation` (`inferred`) |
| `w:auth:backup:token` | out, `set` | `token`, `to`=`s.whatsapp.net`؛ مخزن الرموز `blockstore`, `com.google`, `foa` | `X/JNS` (`BackupTokenProtocolHelper`) | `found`؛ الدور `inferred` |
| `passkey` | out, `get`/`set` (وأيضًا MEX) | `credential`, `credential_create`, `credential_ids`, `key_attestation`, `passkey_create_challenge`; MEX `PasskeyDeleteMutation`, `PasskeyListExistResponseQuery` | `PasskeyServerApiImpl` | `found`؛ راجع `WA_ACCOUNT_SECURITY.md` |
| `waffle` | out, `get` | `smax_id`, `only_if_suspended`, `timestamp` | `X/EfG`, `X/GyX`؛ إصابات أخرى `X/IIT`, `X/IIV` | `found`؛ دور السلامة `inferred`، راجع `WA_CLIENT_INTEGRITY.md` |
| `privatestats` | out, `get` | رمز ACS: `sign_credential`, `blinded_credential`, `signed_credential`, `dleq_proof`, `acs_public_key`, `config_id`, `project_name`, `version`؛ وأيضًا في `JniBridge` | `X/2H3` (ACSSender/ACSToken), `JniBridge` | literals `found`؛ مخطط blind-signature هو `inferred`، راجع `WA_BAN_SYSTEM_DEEP_EN.md` |
| `privacy` | out, `set` / `get` | مهمة الرمز: `generate-tc-token`, `tokens`, `token`, `trusted_contact`, `jid`؛ مهمة القوائم: `contact_allowlist`, `contact_blacklist`, `dhash`, `org`, `orgs_list`, `add`, `remove`, `value` | `GeneratePrivacyTokenJob`, `X/C1L` | `found`؛ راجع `WA_TCTOKEN_CSTOKEN.md` |
| `blocklist` | out, `get`/`set` | `blocking`, `blocking_status`, `dhash`, `item`, `jid`, `action` `add`/`remove` (dhash قائمة الحظر v2) | `X/1xX` (يحمل أيضًا `w:comms:chat`, `w:biz`) | `found`؛ أدوار كل سمة `inferred` |
| `w:comms:chat` | out, `get`/`set` | تبديل حالة حظر الدردشة (`getChatBlockingStatus`, `updateChatBlockingStatus`، ملاحظة 2.26.20.8) | `X/1xX` | literal `found`؛ الشجرة `unknown` |
| `w:comms` | out | literal في builderين | `X/DQd`, `X/IIT` | literal `found`؛ الشجرة `unknown` |
| `w:qr` | out, `get` (QR جهة اتصال) و`set` (`revoke`) | `action`, `code`, `contact`, `qr`, `revoke` | `X/JgP` (`sendGetContactQrCode`) | `found` |

### 3.3 مفاتيح التشفير

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `encrypt` | out, `set` (رفع المفاتيح المسبقة) و`get` (جلب لجهاز)؛ وأيضًا في رموز أنواع الإشعارات | `registration`, `type`, `identity`, `list`/`key` (`id`, `value`), `skey` (`id`, `value`, `signature`), `user` `jid` `reason="identity"`؛ مفاتيح PQ المسبقة (`fetchPqPrekey`، "a PQ session upgrade must fetch PQ prekeys") | 6 builders (`X/0c1`, `X/0zM`, `X/EF4`, `X/EJl`, `X/Euv`, ...) | `found` (الأشجار: 2.26.20.8؛ literals PQ: 2.27.2.2) |
| `key_transparency` | out, `get` | literal بجوار `xmlns` في `X/IIT` | `X/IIT` | literal `found`؛ الشجرة `unknown` |

### 3.4 الأجهزة المتعددة، اقتران الرفيق، حالة التطبيق

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `md` | out, `set` | `link_code_companion_reg` (`stage`, `link_code_pairing_nonce`, `link_code_pairing_wrapped_companion_ephemeral_pub`, `companion_server_auth_key_pub`), `remove-companion-device` (`jid`, `reason`, `all`), تحديث `key-index-list` (`ts`، فهرس مفتاح adv) | `X/0d8`, `X/JgR`, `X/14u`, `X/17f`؛ 9 أصناف إجمالًا | `found`؛ راجع `WA_LINKED_DEVICE_PAIRING.md` |
| `w:sync:app:state` | out, `set` | `sync` > `collection` (`name`, `version`, `return_snapshot`), `patch`, `data_namespace` | `X/QYk`, `X/DQd` | `found`؛ راجع `WA_APPSTATE_SYNC.md` |

### 3.5 جهات الاتصال، الملف الشخصي، الحضور

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `usync` | out, `get` | `device`, `device-list`, `device_hash`, `contact`, `business`, `devices`, `backoff`، رموز الأخطاء `401`/`403`/`404` | `X/0on` و4 أخرى | `found`؛ راجع `WA_USYNC.md` |
| `w:profile:picture` | out, `get` و`set` | get: `target`, `query`, `picture`, `preview`, `tctoken`, `common_gid`, `direct_path`؛ set: `encryption_metadata`, `reupload`, `fbid` | `X/ApE` (get), `X/HLt` (set), `X/0bn` | `found` |
| `disappearing_mode` | out, `get` | `to` فقط | `X/Bpj` | `found`؛ وهو أيضًا رمز نوع إشعار |
| `location` | out، اشتراك من نوع `set` | `subscribe`, `participants`, `target`, `jid`, `message_id` (اشتراك الموقع الحي) | `X/RRy` (`LocationSubscriptionSendMethods`) | `found`؛ وأيضًا رمز إشعار `location` |
| `status` | out, `get`/`set` | `privacy` > `list` (`type` `contacts`/`whitelist`/`blacklist`), `customlist` (`id`, `listname`, `emoji`, `selected`, `deleted`), `user` `jid` | `GetStatusPrivacyJob`, `SendStatusPrivacyListJob` | `found`؛ الشجرة 2.26.20.8، وأُعيدت قراءة حقول builder في 2.27.2.2؛ المهلة 32000 ms (`found`) |
| `newsletter` | out | ثلاثة builders؛ `live_updates`, `message_updates`, `status_updates`, `messages`, `my_addons`, `question_responses`, `reports` (أبناء) | `X/DQd` | `found`؛ راجع `WA_CHANNELS_NEWSLETTERS.md` |
| `w:b` | out, `get`/`set` | `lists`, `list`, `delete` (قوائم البث), `badge`, `route` | `X/0oX`, `X/3dt`, `X/DQd` | `found`؛ راجع `WA_BROADCAST_LISTS.md` |
| `w:p` | out, `get` | literal فقط في `X/DQd` | `X/DQd` | literal `found`؛ الدور `unknown` |

### 3.6 المجموعات، المجتمعات، interop

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `w:g2` | out, `get`/`set` | `create`, `add`, `leave`, `accept`, `invite`, `invite_code`, `participant`, `description`, `mode`, `add_request`, `include_membership_form`, `linked_groups`, `sub_group_suggestions_action`, `group_join`, `membership_approval_mode`, `member_add_mode`؛ 22 صنفًا | `X/0bn` (`GroupXmppMethods`), `X/0cA`, `II9`, `DeactivateCommunityIQProtocolHelper` | `found`؛ راجع `WA_GROUPS_AND_COMMUNITIES.md` |
| `w:gp2` | in (مفردات إشعار/إيصال المجموعة) | قائمة المشاركين: `participant`, `participant_pn`, `participant_username`, `lid`, `join_time`, `group_history_sent`, `parent_group_jid`, `participant_label` | `X/JRX`, `X/Dnp` (أنواع الإيصالات `delivery`, `read`, `played`, `read-self`, `played-self`, `inactive`, `psa`), `X/Dac`, `X/DmW` | `found`؛ الاتجاه in هو `inferred` (لا إسناد `xmlns` في builder) |
| `w:interop` | out | معلومات مجموعة interop (`sendGetInteropGroupInfo`) | `X/IIT`, `X/IIU` | `found`؛ راجع `WA_INTEROP.md` |

### 3.7 Business

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `w:biz` | out, `get` | `business_profile` > `profile` (`jid`, `tag`)؛ `verified_name` `fetch_cert`؛ إعداد سبب الحظر | `X/JgQ` (الملف الشخصي), `X/EOm` (شهادة VName), `X/1xX`, `X/IIT`, `X/IIU` | `found` |
| `w:biz:catalog` | out, `get` | `biz_jid`, `signed_user_info` | `X/LeB` | `found`؛ الدور `inferred` |
| `w:biz:msg_feedback` | out, `set` | `action` `set_preference`/`unset_preference`؛ `feedback` `interested`/`not_interested`/`no_preference`؛ `jid`؛ `user_feedback` | `X/FEv` | `found` |
| `w:biz:directory` | literal فقط | — | `X/1o7` (Business: إصابتان) | literal `found`؛ الاستخدام `unknown` |
| `w:biz_utils` | Business فقط | — | Business `X/PCY` | literal `found`؛ الاستخدام `unknown` |

### 3.8 المدفوعات (مساحات أسماء عارية مجاورة، `inferred` لوجودها داخل builders المدفوعات)

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `w:pay` | out, `get` و`set` | `upi` `action` `upi-get-banks` / `upi-batch` (`version` `2`, `provider-type`, `popular-banks`, `account-type` `CREDIT`/`CREDIT_LINE`/`CURRENT`/`DEFAULT`, `include-banks`), `upi-log-p2m-event` (`reference_id`, `payment_config_id`, `receiver`)، إجراءات البرازيل `br-get-merchant-config`, `br-get-p2m-checkout-session`, `br-save-cpf`, `get-pix-info`, `complete-pix-transaction` | `IndiaUpiBankPickerActivity`, `X/IPS` (`upi-batch`), `X/IPM`, `X/IIU`, `X/Hrs`؛ 8 أصناف | `found`؛ `upi-batch` موجود أيضًا في 2.25.20.83 (ليس جديدًا) |
| `phoenix`, `ar`, `vesta`, `cover`, `optoutlist` | out | تُسنَد إلى `xmlns` داخل أصناف builder للمدفوعات/الدعم | `X/IIU` (`phoenix`, `ar`), `X/IIT` (`vesta`, `optoutlist`), `X/IIV` (`cover`) | literal `found`؛ الدور `unknown` (سياق المدفوعات `inferred`) |

### 3.9 المكالمات

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| جذر `<call>` (دون مساحة أسماء IQ) | out و in | الأبناء `offer`, `accept`, `reject`, `terminate`, `video`, `enc_rekey`, `lobby`, `link_join`, `link_query`, `link_create` | `OutgoingSignalingHandler`, `VoipStanzaChildNode(+$Builder)`, `ProtocolJniHelper` | `found`؛ اتجاهات جدول 2.26.20.8، وأُعيدت قراءة فرع إعادة محاولة `terminate` في 2.27.2.2 |
| أبناء مكالمة native فقط | in | `accept_ack`, `flow_control`, `offer_nack`, `relay_election`, `relay_latency`, `video_state_ack` هي سلاسل في `libwhatsapp.so` (`flow_control` أيضًا في `libwhatsappmerged.so`، و`relay_latency` في `librust.so`)، وليست في smali | سلاسل native | `found` (الوجود فقط)؛ المعالجات `unknown` |

راجع `WA_CALL_SIGNALING.md` و`WA_XML_STANZAS.md` القسم 5 لأشجار stanza.

### 3.10 القياس عن بُعد، الموافقة، الإفصاح

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `w:stats` | out, `set` | `wam` (حمولة ثنائية), `to` | `JniBridge` (`com/whatsapp/wamsys`)، ويستضيف `libwhatsapp.so` الجانب native | `found`؛ الاستضافة native هي `inferred`، راجع `WA_WAM_ANALYTICS.md` |
| `tos` | out, `set` / `get` | CTWA: `smax_id` `130`, `ctwa_consumer_consent` (`version` `"1"`, `value`, `timestamp`)؛ `trackable` (`id` `20240306`, `result`)؛ جلب الإشعار: `notice`, `disclosure_id(s)`, `stage` | `ConsumerCtwaDisclosureProtocolHelper`, `DisclosureResultSendJob`, `X/OCx`, `X/2HM`, `X/IIV` | `found`؛ `result` 105/160 هو `unknown` في 2.27.2.2 |

---

## 4. وجود مساحات الأسماء حسب الإصدار

المجموعة ذات البادئة فقط؛ أُعيد التحقق من وجود مساحات الأسماء العارية في كل بناء (`found`، الأسماء فقط).

| Namespace | 2.26.20.8 | 2.26.37.6 إلى 2.26.41.6 | 2.26.49.6 | 2.27.2.2 استهلاكي | 2.27.2.2 Business |
|---|---|---|---|---|---|
| 23 مستقرة (`fb:graphql`, `fb:multiway`, `fb:thrift_iq`, `fb:update`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:account/dirty/push`, `w:account_defence`, `w:auth:backup:token`, `w:auth:key`, `w:b`, `w:biz`, `w:biz:catalog`, `w:comms`, `w:comms:chat`, `w:g2`, `w:interop`, `w:mex`, `w:pay`, `w:qr`, `w:stats`, `w:sync:app:state`) | مدرجة جزئيًا | موجودة | موجودة | موجودة | موجودة |
| `w:biz:directory`, `w:biz:msg_feedback`, `w:gp2`, `w:m`, `w:p`, `w:profile:picture` | ليست في جدول 2.26.20.8 | موجودة | موجودة | موجودة | موجودة |
| `w:biz:p2b_report` | غير مدرجة | موجودة | **غائبة كـ literal** | غائبة | غائبة (`found`، 0 إصابة؛ البناء الديناميكي غير مستبعد) |
| `w:biz:merchant_info`, `w:web` | مدرجة | غائبة | غائبة | غائبة | غائبة |
| `w:biz_utils` | — | Business فقط (2.26.37.6 Business) | — | غائبة | **موجودة** (`X/PCY`) |
| إجمالي ذات البادئة | — | 30 | 29 | **29** | **30** |

ملاحظات: "ليست في جدول 2.26.20.8" تعني غير مدرجة، لا أنها أُضيفت بالتأكيد (`inferred`)؛ غياب literal لا يثبت الإزالة (السبب `unknown`).

---

## 5. رموز أنواع الإشعارات الواردة (ليست `xmlns`)

`found`: رموز سلاسل في enum توزيع الإشعارات (`X/DbD`) وأصله (`X/DmW`، 2.27.2.2). هذه قيم `type=` لـ stanzas الـ `<notification>` المدفوعة من الخادم؛ وربط النوع بالدلالات هو `inferred` من الأسماء.

| Token | Related namespace / report |
|---|---|
| `account_sync`, `server_sync`, `devices`, `link_code_companion_reg`, `companion_reg_refresh`, `registration` | `md`, `w:sync:app:state`; `WA_LINKED_DEVICE_PAIRING.md` |
| `authkey_rotation`, `encrypt`, `integrity`, `waffle`, `privacy_token`, `encrypted_backup`, `passkey_prologue`, `ent:first_party_otp`, `ent:silent_nonce` | `w:auth:key`, `encrypt`, `waffle`; `WA_ACCOUNT_SECURITY.md` |
| `w:gp2`, `newsletter`, `picture`, `status`, `scheduled_status`, `contacts`, `username`, `location`, `disappearing_mode`, `cover`, `psa`, `mediaretry`, `hosted`, `gdpr`, `mex`, `server`, `fb:update` | المجموعات، القنوات، الملف الشخصي |
| `pay`, `payment_notification`, `payment_reminder`, `digital_commerce_subscription`, `business`, `biz_thread_data`, `biz_thread_data_bulk`, `caravan`, `crsc_continuation` | المدفوعات، Business، Caravan |

مفردات الإيصالات المرئية في `X/Dnp` (`delivery`, `read`, `played`, `read-self`, `played-self`, `sender`, `inactive`, `psa`) مشتركة مع توزيع `w:gp2` (`found`).

---

## 6. أشكال stanza حسب مساحة الأسماء (أشجار 2.26.20.8، مكثَّفة)

الأشجار الكاملة: `WA_XML_STANZAS.md` القسم 4. مكثَّفة هنا للبحث السريع؛ كلها `found` (2.26.20.8) ما لم تُوسَم.

| Namespace | Request | Response / follow-up |
|---|---|---|
| `status` | `get` `<privacy/>`; `set` `<privacy><list type=…>` + `customlist` | `<privacy><list type="contacts"/>` (2.26.20.8) |
| `w:pay` | `get` `<upi action="upi-get-banks" version="2" provider-type=… >` | `<upi><banks/>` |
| `w:stats` | `set` `<wam>`(binary) | `result` |
| `encrypt` | `set` `registration`/`type`/`identity`/`list`/`skey`; `get` `<user jid reason="identity"><key/>` | لكل مستخدم `registration`/`identity`/`key`/`skey` |
| `tos` | `set` `smax_id=130` `ctwa_consumer_consent`; `set` `trackable` | `result` |
| `w:sync:app:state` | `set` collection patches | `result`؛ يُطلَق بواسطة `<ib><dirty type="account"/>` (`inferred`) |
| `md` | `set` registration / `remove-companion-device` / `key-index-list` | `result`؛ رسائل الرفيق عبر `<message type="peer">` |

ملاحظات مستوى الدليل لـ 2.27.2.2: ثابت مهلة status `0x7d00` (32 s) `found`؛ الراية `3843` التي تتحكم في إعادة المحاولة لم يُعثر عليها (`unknown`)؛ الراية `24935` التي تتحكم في `callEntryPoint` `found` (`0x6167` مُختبَر في `OutgoingSignalingHandler`)؛ قيم الرايات المقدَّمة من الخادم `unknown`.

---

## 7. مساحات الأسماء غير المحسومة

literal موجود (`found`)، وشجرة العقد لم تُعكس هنا (`unknown`).

| Namespace | Seen in | Hint (all `inferred`) |
|---|---|---|
| `urn:xmpp:ping` | `X/1nO`, `X/1o7` | keepalive الخاص بـ XMPP؛ builder لم يُحدَّد |
| `fb:multiway` | `X/1o7` فقط | مدخل في قاموس الرموز، لا builder |
| `w:p` | `X/DQd` | `DQd` هو builder IQ متعدد الأغراض (newsletter, status, reports, spam list) |
| `w:comms` | `X/DQd`, `X/IIT` | الاتصالات |
| `w:biz:directory` | `X/1o7`؛ Business إصابتان | دليل الأعمال |
| `w:biz_utils` | Business `X/PCY` | IQs أدوات Business؛ يحمل الصنف literals المدفوعات (`br-*`)، والدور غير واضح |
| `key_transparency` | `X/IIT` | استعلام شفافية المفاتيح (راجع `native-libs` `libtransparency.so`) |
| `phoenix`, `ar`, `vesta`, `cover`, `optoutlist` | `X/IIT`, `X/IIU`, `X/IIV` | مجاورة للمدفوعات/الدعم |
| `w:b` sub-operations beyond list get/delete | `X/0oX`, `X/3dt` | إدارة قوائم البث |
| `spam` | يحمل `X/DQd` القيمة `spam_list`؛ ويقع literal مباشر لـ `xmlns` في `X/BHh` (جدول سلاسل كبير) | غير واضح هل هو مساحة أسماء IQ |
| `fb:thrift_iq` `set` bug-report (tag `105`, 2.26.20.8) | غير موجود في 2.27.2.2 | مسار MEX `RequestPeerLogsUploadForBugMutation` موجود (`found`، `ReportBugProtocolHelper`) |

---

## 8. ملاحظات / حدود

- تحليل ساكن فقط (قراءات سلاسل ومنطق smali، بناء واحد لكل متغير). لم يُلتقَط أو يُعاد تشغيل أي stanza؛ الاتجاه والفعل مأخوذان من أصناف builder، لا من مراقبة سلكية.
- أشجار العقد في الأقسام 3.3 (encrypt) و3.10 و6 وجدول المكالمات هي إعادات بناء من مصدر 2.26.20.8؛ فقط البنود الموسومة بـ 2.27.2.2 أُعيدت قراءتها. مجموعات قيم enum هي حدود دنيا، لا فهارس كاملة.
- مجموعة مساحات الأسماء مبنية على literals: stanzas المبنية بضمّ السلاسل أو في الكود native (`libwhatsapp.so`, `libwhatsappmerged.so`, `librust.so`) غير ملتقطة (`unknown`)؛ والـ literals الغائبة (`w:biz:merchant_info`, `w:web`, `w:biz:p2b_report`) ليست دليلًا على الإزالة.
- أعداد مساحات الأسماء العارية من مسح تجاور (`xmlns` تتبعها literal خلال 8 أسطر) ومجموعة الأصناف لكل مساحة أسماء عيّنة وليست شاملة؛ واستُبعدت الإصابات في `X/9r0`, `X/CWM`, `X/RS7`, `X/BHh`, `X/Jwb` بوصفها إعادة استخدام سلاسل غير ذات صلة (`type`, `spam`, `qr`, `duration`, `http://www.w3.org/2000/xmlns/`).
- لم تُقرأ أفعال صفوف 2.27.2.2 غير المعروضة كـ `get`/`set`؛ والأدوار في نص "use" أو "hint" هي `inferred` من أسماء literals.
- اتجاه `w:gp2` و`w:interop` وتدفق `<ib><dirty>` هي `inferred` (جداول توزيع، دون قراءة builder).
- معرّفات الأصناف (`X/…`) صالحة لـ 2.27.2.2 فقط وتتبدّل مع كل بناء؛ والمعرّف `C12140br` من حقبة 2.26.20.8 لم يُعَد حلّه.
- لم يُعاد التحقق من: القيم المقدَّمة للرايات (`3843`, `24935`)، وتخطيطات حقول حمولة `<wam>` و`CallMessage` و`SyncActionMessage`، وقيم نتيجة `trackable` ‏105/160، وشجرة `upi-batch` في `w:pay`، والاستخدام السلكي لأعداد SyncD الصحيحة (`regular`=1 … `critical_unblock_low`=5، enum `X/P92`)، وما إذا كانت أسماء خصوصية MEX (17 literal في `MexPrivacySettingsHandler`) هي القيم السلكية الدقيقة.
- المفردات الخاصة بالويب فقط (`w:growth`, `peer_participant_pn`, `web_client`) ليس لها إصابات literal في Android (`found`، غياب فقط؛ البناء الديناميكي غير مستبعد).
