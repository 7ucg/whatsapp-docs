<!-- src-sha1: b9d7780cd7566e4458594995bbf42ad900589312 -->
# WhatsApp XMPP Namespaces (Android) — Full RE Report
**Версия:** 2.27.2.2 (литералы namespace и классы-билдеры пересканированы; деревья нод старых разделов помечены 2.26.20.8) | **Дата:** 2026-12-31
**Охват:** Каждый `xmlns` / IQ namespace, который Android-клиент прикрепляет к бинарным XMPP-станзам, по фичам, с направлением, типом IQ, атрибутами и уровнем доказательности; namespace с префиксом (`w:`/`urn:xmpp:`/`fb:`) и «голые» namespace; типы входящих notification; дельты версий 2.26.20.8 → 2.27.2.2; различия consumer и Business

---

## 1. Overview

Android-клиент говорит по бинарному XMPP (см. `WA_BINARY_NODE_ENCODING.md`, `WA_NOISE_TRANSPORT.md`). Каждый IQ несёт `xmlns="<namespace>"` на корне; namespace выбирает серверный обработчик, `type` (`get`/`set`/`result`/`error`) задаёт глагол. Namespace — строковые литералы в smali (`const-string "xmlns"` и следом значение) и в словаре бинарных токенов 2.27.2.2 (`X/1o7`, found: содержит `fb:thrift_iq`, `fb:multiway`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:dirty`, `w:*` как записи словаря, т. е. wire-токены).

| Метрика (2.27.2.2) | Значение | Tier |
|---|---|---|
| Литералы namespace с префиксом, consumer `com.whatsapp` | **29** | `found` |
| Литералы namespace с префиксом, Business `com.whatsapp.w4b` | **30** (добавляет `w:biz_utils`) | `found` |
| «Голые» namespace, присваиваемые напрямую в `xmlns` (consumer, скан по соседству, шум исключён) | около 21 (раздел 3) | `found` |
| Namespace с задокументированным деревом нод (источник 2.26.20.8) | 13 | `found` (2.26.20.8) |
| Namespace, виденные только как литерал, дерево не восстановлено | см. раздел 7 | `unknown` |

Ничто здесь не запускалось против живого сервера: каждая строка — `found` (литерал / билдер прочитан из smali), если не помечена `inferred` или `unknown`; ни одна строка не `tested`.

### 1.1 Related reports (cross-linked, not duplicated)

| Отчёт | Что охватывает |
|---|---|
| `WA_XML_STANZAS.md` | корпус Web Smax, таблица server-push, деревья нод 2.26.20.8 (status, w:pay, w:stats, encrypt, tos, SyncD, md, call), нарратив дельты версий набора namespace |
| `WA_USYNC.md` | запросы `usync` |
| `WA_GROUPS_AND_COMMUNITIES.md`, `WA_GROUP_HISTORY.md` | `w:g2`, `w:gp2` |
| `WA_INTEROP.md` | `w:interop` |
| `WA_APPSTATE_SYNC.md` | `w:sync:app:state` |
| `WA_LINKED_DEVICE_PAIRING.md` | `md`, `link_code_companion_reg` |
| `WA_PAYMENTS.md` | `w:pay`, смежные с платежами «голые» namespace |
| `WA_WAM_ANALYTICS.md`, `WA_BAN_SYSTEM_DEEP_EN.md` | `w:stats`, `privatestats` |
| `WA_TCTOKEN_CSTOKEN.md` | IQ токена `privacy`, tctoken в `w:profile:picture` |
| `WA_ACCOUNT_SECURITY.md` | `urn:xmpp:whatsapp:account`, passkey, 2FA, `w:auth:*` |
| `WA_CLIENT_INTEGRITY.md` | `waffle` |
| `WA_MEDIA_UPLOAD.md` | `w:m` (media_conn) |
| `WA_BROADCAST_LISTS.md` | `w:b` |
| `WA_AB_PROPS.md` | `abt` |
| `WA_GRAPHQL_MEX_IDS.md` | операции `w:mex` |
| `WA_CALL_SIGNALING.md` | станза `<call>` |

Обфусцированные id классов ниже относятся к 2.27.2.2 и меняются с каждой сборкой; не переиспользуйте их для другой версии.

---

## 2. Method and evidence rules

| Пункт | Детали |
|---|---|
| Дерево исходников | consumer `WA-APK-BETA/2.27.2.2/apktool-base`, Business `2.27.2.2-business/apktool-base` (smali, все каталоги `smali*`) |
| Скан с префиксом | `const-string(/jumbo) vN, "w:|urn:xmpp:|fb:..."` по всем каталогам; расширенный класс символов даёт тот же набор |
| Скан «голых» | `const-string "xmlns"` и затем в пределах 8 строк `const-string` со значением; имена классов результата подтверждены чтением окружающих литералов для 20+ билдеров (`found`) |
| Направление | out = класс-билдер строит IQ и отправляет его; in = namespace/type присутствует в таблице диспетчеризации notification/receipt; «both» только когда есть оба |
| Глагол | `get`/`set` читается из литерала рядом с `type` в билдере; отсутствие литерала = `unknown` |
| Не охвачено | namespace, построенные конкатенацией строк, и станзы, построенные в нативном коде (`libwhatsapp.so`, `libwhatsappmerged.so`), невидимы для скана литералов (`unknown` по построению) |
| Эвристический шум | сканы по соседству задевают и посторонние классы (`X/9r0`, `X/RS7`, `X/BHh`, `X/Jwb` несут `type`/`spam`/`qr` как обычные строки); эти попадания ниже исключены |

---

## 3. Catalog by feature

Колонки: Namespace | Направление и глагол | Атрибуты / дети, виденные в билдере (`found`) | Evidence (класс 2.27.2.2) | Tier. Роли в прозе «Use» — `inferred` из литералов, если не приведено дерево 2.26.20.8.

### 3.1 Transport, keepalive, push, configuration

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `urn:xmpp:ping` | только литерал (словарь токенов и диспетчеризация станз) | — | `X/1nO`, `X/1o7` | `found` (литерал); билдер `unknown` |
| `urn:xmpp:whatsapp:push` | out, `set` (регистрация) и `get` (конфиг) | `config`, `version`, `platform` (`gcm`, `fbns`, `apple`, `apple_dev`, `apple_inhouse`, `smbi`, `smbi_dev`, `worki*`, `web`, `wns`, `sms`, `voice`), `pkey`, `num_acc`, `voip_payload_type`, `app_mute`, `adm`, `settings` | `X/E2r` (set), `X/1od` (get), `X/Jyh` | `found`; семантика `inferred` (регистрация push-токена) |
| `urn:xmpp:whatsapp:dirty` | in (dirty-bit) / out (clean) | `ib` > `dirty` (`type`, `t`); `clean` | `X/0zM`, `X/1o7` | `found` (литерал); поток `<ib><dirty type="account"/>` `inferred` (2.26.20.8) |
| `fb:update` | in (токен типа notification) | — | `X/DbD`, `X/DmW` | `found` |
| `w:m` | out, `get` | `media_conn` > `auth_token`, `auth_ttl`, `conn_ttl`, `hosts`, `hostname`, `ip4`, `ip6`, `class`, `fallback_*`, `download_buckets`, `max_buckets`, `max_autodownload_retry`, `max_manual_retry`, `is_new`, `force_ip` | `X/0c9` (RouteSelector) | `found`; см. `WA_MEDIA_UPLOAD.md` |
| `abt` | out, `get` | `props`, `protocol`, `hash`, `refresh_id`, `ab_props:sys:config_hash` | `X/NZx` (обновление AB props); `X/CdJ` (AB props группы, `hash`) | `found`; см. `WA_AB_PROPS.md` |
| `w:mex` | out, `get` | `query` (`query_id`) | `X/0T2` | `found`; GraphQL поверх IQ, операции в `WA_GRAPHQL_MEX_IDS.md` |
| `fb:graphql` | out, `get` | `smax_id`, `version`, `algorithm` `rsa2048`, `encryption_metadata` (`nonce`, `auth_tag`, `encrypted_key`, `encrypted_data`, `auth_metadata`), `timestamp` | `X/FhF`, `X/FhG` (+ константы `X/FhI`, `X/FhJ`) | `found`; роль payload `inferred` |
| `fb:multiway` | только литерал | — | `X/1o7` (словарь токенов) | `found` (литерал); назначение `unknown` |
| `fb:thrift_iq` | out, `get` (3 билдера, `set` не найден) | `smax_id` `4` + `account_number`/`code`/`expected_source_url` (контекст CTWA, `X/RIv`); `smax_id` `91` (`X/Gx7`); `verify_link` (`DeepLinkActivity`) | consumer; у Business больше литеральных попаданий (16 против 4) | `found`; тег `set` bug-report `105` из 2.26.20.8 здесь `unknown` |

### 3.2 Account, authentication, security

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `urn:xmpp:whatsapp:account` | out, `get` и `set` | 2FA: `2fa` > `code`, `email`; GDPR: `gdpr` `action="request"` `report_type`; шифровальный ключ зашифрованного бэкапа: `crypto`, `version`, `password`, `google`, `action` `create`/`get`; литералы управления аккаунтом | `X/1Nr` (set 2FA), `X/1Nt` (get 2FA), `Gsi` (запрос отчёта GDPR), `BackupSendMethods`, `X/0zM`; всего 11 классов | `found`; см. `WA_ACCOUNT_SECURITY.md` |
| `w:account_defence` | out, `set` | `smax_id`, `approve` (`true`), `device_logout`, `code`, `id` | `X/JgO` | `found`; роль «защита от захвата аккаунта» `inferred` |
| `w:auth:key` | out, `set` | `key`, `keystore`; клиентские счётчики `remaining_auth_key_rotation_attempts`, `last_succeeded_/last_failed_auth_key_rotation_attempt` | `X/1TK` | `found`; в паре с notification type `authkey_rotation` (`inferred`) |
| `w:auth:backup:token` | out, `set` | `token`, `to`=`s.whatsapp.net`; хранилища токена `blockstore`, `com.google`, `foa` | `X/JNS` (`BackupTokenProtocolHelper`) | `found`; роль `inferred` |
| `passkey` | out, `get`/`set` (также MEX) | `credential`, `credential_create`, `credential_ids`, `key_attestation`, `passkey_create_challenge`; MEX `PasskeyDeleteMutation`, `PasskeyListExistResponseQuery` | `PasskeyServerApiImpl` | `found`; см. `WA_ACCOUNT_SECURITY.md` |
| `waffle` | out, `get` | `smax_id`, `only_if_suspended`, `timestamp` | `X/EfG`, `X/GyX`; дальнейшие попадания `X/IIT`, `X/IIV` | `found`; роль integrity `inferred`, см. `WA_CLIENT_INTEGRITY.md` |
| `privatestats` | out, `get` | токен ACS: `sign_credential`, `blinded_credential`, `signed_credential`, `dleq_proof`, `acs_public_key`, `config_id`, `project_name`, `version`; также в `JniBridge` | `X/2H3` (ACSSender/ACSToken), `JniBridge` | литералы `found`; схема слепой подписи `inferred`, см. `WA_BAN_SYSTEM_DEEP_EN.md` |
| `privacy` | out, `set` / `get` | задача токена: `generate-tc-token`, `tokens`, `token`, `trusted_contact`, `jid`; задача списка: `contact_allowlist`, `contact_blacklist`, `dhash`, `org`, `orgs_list`, `add`, `remove`, `value` | `GeneratePrivacyTokenJob`, `X/C1L` | `found`; см. `WA_TCTOKEN_CSTOKEN.md` |
| `blocklist` | out, `get`/`set` | `blocking`, `blocking_status`, `dhash`, `item`, `jid`, `action` `add`/`remove` (dhash block-list v2) | `X/1xX` (также содержит `w:comms:chat`, `w:biz`) | `found`; роли отдельных атрибутов `inferred` |
| `w:comms:chat` | out, `get`/`set` | переключатель статуса блокировки чата (`getChatBlockingStatus`, `updateChatBlockingStatus`, заметка 2.26.20.8) | `X/1xX` | литерал `found`; дерево `unknown` |
| `w:comms` | out | литерал в двух билдерах | `X/DQd`, `X/IIT` | литерал `found`; дерево `unknown` |
| `w:qr` | out, `get` (QR контакта) и `set` (`revoke`) | `action`, `code`, `contact`, `qr`, `revoke` | `X/JgP` (`sendGetContactQrCode`) | `found` |

### 3.3 Encryption keys

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `encrypt` | out, `set` (загрузка pre-keys) и `get` (получение для устройства); также в токенах типа notification | `registration`, `type`, `identity`, `list`/`key` (`id`, `value`), `skey` (`id`, `value`, `signature`), `user` `jid` `reason="identity"`; PQ pre-keys (`fetchPqPrekey`, "a PQ session upgrade must fetch PQ prekeys") | 6 билдеров (`X/0c1`, `X/0zM`, `X/EF4`, `X/EJl`, `X/Euv`, ...) | `found` (деревья: 2.26.20.8; PQ-литералы 2.27.2.2) |
| `key_transparency` | out, `get` | литерал рядом с `xmlns` в `X/IIT` | `X/IIT` | литерал `found`; дерево `unknown` |

### 3.4 Multi-device, companion pairing, app state

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `md` | out, `set` | `link_code_companion_reg` (`stage`, `link_code_pairing_nonce`, `link_code_pairing_wrapped_companion_ephemeral_pub`, `companion_server_auth_key_pub`), `remove-companion-device` (`jid`, `reason`, `all`), обновление `key-index-list` (`ts`, индекс ключа adv) | `X/0d8`, `X/JgR`, `X/14u`, `X/17f`; всего 9 классов | `found`; см. `WA_LINKED_DEVICE_PAIRING.md` |
| `w:sync:app:state` | out, `set` | `sync` > `collection` (`name`, `version`, `return_snapshot`), `patch`, `data_namespace` | `X/QYk`, `X/DQd` | `found`; см. `WA_APPSTATE_SYNC.md` |

### 3.5 Contacts, profile, presence

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `usync` | out, `get` | `device`, `device-list`, `device_hash`, `contact`, `business`, `devices`, `backoff`, коды ошибок `401`/`403`/`404` | `X/0on` и ещё 4 | `found`; см. `WA_USYNC.md` |
| `w:profile:picture` | out, `get` и `set` | get: `target`, `query`, `picture`, `preview`, `tctoken`, `common_gid`, `direct_path`; set: `encryption_metadata`, `reupload`, `fbid` | `X/ApE` (get), `X/HLt` (set), `X/0bn` | `found` |
| `disappearing_mode` | out, `get` | только `to` | `X/Bpj` | `found`; также токен типа notification |
| `location` | out, подписка типа `set` | `subscribe`, `participants`, `target`, `jid`, `message_id` (подписка на live-location) | `X/RRy` (`LocationSubscriptionSendMethods`) | `found`; также токен notification `location` |
| `status` | out, `get`/`set` | `privacy` > `list` (`type` `contacts`/`whitelist`/`blacklist`), `customlist` (`id`, `listname`, `emoji`, `selected`, `deleted`), `user` `jid` | `GetStatusPrivacyJob`, `SendStatusPrivacyListJob` | `found`; дерево 2.26.20.8, поля билдера перечитаны в 2.27.2.2; таймаут 32000 ms (`found`) |
| `newsletter` | out | три билдера; `live_updates`, `message_updates`, `status_updates`, `messages`, `my_addons`, `question_responses`, `reports` (дети) | `X/DQd` | `found`; см. `WA_CHANNELS_NEWSLETTERS.md` |
| `w:b` | out, `get`/`set` | `lists`, `list`, `delete` (списки рассылки), `badge`, `route` | `X/0oX`, `X/3dt`, `X/DQd` | `found`; см. `WA_BROADCAST_LISTS.md` |
| `w:p` | out, `get` | только литерал в `X/DQd` | `X/DQd` | литерал `found`; роль `unknown` |

### 3.6 Groups, communities, interop

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `w:g2` | out, `get`/`set` | `create`, `add`, `leave`, `accept`, `invite`, `invite_code`, `participant`, `description`, `mode`, `add_request`, `include_membership_form`, `linked_groups`, `sub_group_suggestions_action`, `group_join`, `membership_approval_mode`, `member_add_mode`; 22 класса | `X/0bn` (`GroupXmppMethods`), `X/0cA`, `II9`, `DeactivateCommunityIQProtocolHelper` | `found`; см. `WA_GROUPS_AND_COMMUNITIES.md` |
| `w:gp2` | in (словарь notification / receipt группы) | список участников: `participant`, `participant_pn`, `participant_username`, `lid`, `join_time`, `group_history_sent`, `parent_group_jid`, `participant_label` | `X/JRX`, `X/Dnp` (типы receipt `delivery`, `read`, `played`, `read-self`, `played-self`, `inactive`, `psa`), `X/Dac`, `X/DmW` | `found`; направление in = `inferred` (нет присваивания `xmlns` в билдере) |
| `w:interop` | out | информация о interop-группе (`sendGetInteropGroupInfo`) | `X/IIT`, `X/IIU` | `found`; см. `WA_INTEROP.md` |

### 3.7 Business

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `w:biz` | out, `get` | `business_profile` > `profile` (`jid`, `tag`); `verified_name` `fetch_cert`; конфиг причин блокировки | `X/JgQ` (профиль), `X/EOm` (сертификат VName), `X/1xX`, `X/IIT`, `X/IIU` | `found` |
| `w:biz:catalog` | out, `get` | `biz_jid`, `signed_user_info` | `X/LeB` | `found`; роль `inferred` |
| `w:biz:msg_feedback` | out, `set` | `action` `set_preference`/`unset_preference`; `feedback` `interested`/`not_interested`/`no_preference`; `jid`; `user_feedback` | `X/FEv` | `found` |
| `w:biz:directory` | только литерал | — | `X/1o7` (Business: 2 попадания) | литерал `found`; назначение `unknown` |
| `w:biz_utils` | только Business | — | Business `X/PCY` | литерал `found`; назначение `unknown` |

### 3.8 Payments (adjacent bare namespaces `inferred` from sitting in payment builders)

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `w:pay` | out, `get` и `set` | `upi` `action` `upi-get-banks` / `upi-batch` (`version` `2`, `provider-type`, `popular-banks`, `account-type` `CREDIT`/`CREDIT_LINE`/`CURRENT`/`DEFAULT`, `include-banks`), `upi-log-p2m-event` (`reference_id`, `payment_config_id`, `receiver`), бразильские действия `br-get-merchant-config`, `br-get-p2m-checkout-session`, `br-save-cpf`, `get-pix-info`, `complete-pix-transaction` | `IndiaUpiBankPickerActivity`, `X/IPS` (`upi-batch`), `X/IPM`, `X/IIU`, `X/Hrs`; 8 классов | `found`; `upi-batch` есть и в 2.25.20.83 (не новый) |
| `phoenix`, `ar`, `vesta`, `cover`, `optoutlist` | out | присваиваются в `xmlns` внутри классов-билдеров payment/support | `X/IIU` (`phoenix`, `ar`), `X/IIT` (`vesta`, `optoutlist`), `X/IIV` (`cover`) | литерал `found`; роль `unknown` (контекст платежей `inferred`) |

### 3.9 Calls

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| корень `<call>` (без IQ namespace) | out и in | дети `offer`, `accept`, `reject`, `terminate`, `video`, `enc_rekey`, `lobby`, `link_join`, `link_query`, `link_create` | `OutgoingSignalingHandler`, `VoipStanzaChildNode(+$Builder)`, `ProtocolJniHelper` | `found`; направления из таблицы 2.26.20.8, ветка retry для `terminate` перечитана в 2.27.2.2 |
| только нативные дети call | in | `accept_ack`, `flow_control`, `offer_nack`, `relay_election`, `relay_latency`, `video_state_ack` — строки в `libwhatsapp.so` (`flow_control` также в `libwhatsappmerged.so`, `relay_latency` в `librust.so`), не в smali | нативные строки | `found` (только наличие); обработчики `unknown` |

См. `WA_CALL_SIGNALING.md` и `WA_XML_STANZAS.md` раздел 5 для деревьев станз.

### 3.10 Telemetry, consent, disclosure

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `w:stats` | out, `set` | `wam` (бинарный payload), `to` | `JniBridge` (`com/whatsapp/wamsys`), нативная часть живёт в `libwhatsapp.so` | `found`; нативный хостинг `inferred`, см. `WA_WAM_ANALYTICS.md` |
| `tos` | out, `set` / `get` | CTWA: `smax_id` `130`, `ctwa_consumer_consent` (`version` `"1"`, `value`, `timestamp`); `trackable` (`id` `20240306`, `result`); получение уведомления: `notice`, `disclosure_id(s)`, `stage` | `ConsumerCtwaDisclosureProtocolHelper`, `DisclosureResultSendJob`, `X/OCx`, `X/2HM`, `X/IIV` | `found`; `result` 105/160 для 2.27.2.2 `unknown` |

---

## 4. Namespace presence by version

Только набор с префиксом; «голые» namespace перепроверены как присутствующие в каждой сборке (`found`, только имена).

| Namespace | 2.26.20.8 | 2.26.37.6 to 2.26.41.6 | 2.26.49.6 | 2.27.2.2 consumer | 2.27.2.2 Business |
|---|---|---|---|---|---|
| 23 стабильных (`fb:graphql`, `fb:multiway`, `fb:thrift_iq`, `fb:update`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:account/dirty/push`, `w:account_defence`, `w:auth:backup:token`, `w:auth:key`, `w:b`, `w:biz`, `w:biz:catalog`, `w:comms`, `w:comms:chat`, `w:g2`, `w:interop`, `w:mex`, `w:pay`, `w:qr`, `w:stats`, `w:sync:app:state`) | частично перечислены | есть | есть | есть | есть |
| `w:biz:directory`, `w:biz:msg_feedback`, `w:gp2`, `w:m`, `w:p`, `w:profile:picture` | нет в таблице 2.26.20.8 | есть | есть | есть | есть |
| `w:biz:p2b_report` | не перечислен | есть | **отсутствует как литерал** | отсутствует | отсутствует (`found`, 0 попаданий; динамическая сборка не исключена) |
| `w:biz:merchant_info`, `w:web` | перечислены | отсутствуют | отсутствуют | отсутствуют | отсутствуют |
| `w:biz_utils` | — | только Business (2.26.37.6 Business) | — | отсутствует | **есть** (`X/PCY`) |
| Всего с префиксом | — | 30 | 29 | **29** | **30** |

Заметки: «нет в таблице 2.26.20.8» значит «не перечислен», а не «доказано добавлен» (`inferred`); отсутствие литерала не доказывает удаление (причина `unknown`).

---

## 5. Inbound notification type tokens (not `xmlns`)

`found`: строковые токены в enum диспетчеризации notification (`X/DbD`) и его родителе (`X/DmW`, 2.27.2.2). Это значения `type=` серверных `<notification>`-станз; соответствие типа семантике `inferred` из имён.

| Токен | Связанный namespace / отчёт |
|---|---|
| `account_sync`, `server_sync`, `devices`, `link_code_companion_reg`, `companion_reg_refresh`, `registration` | `md`, `w:sync:app:state`; `WA_LINKED_DEVICE_PAIRING.md` |
| `authkey_rotation`, `encrypt`, `integrity`, `waffle`, `privacy_token`, `encrypted_backup`, `passkey_prologue`, `ent:first_party_otp`, `ent:silent_nonce` | `w:auth:key`, `encrypt`, `waffle`; `WA_ACCOUNT_SECURITY.md` |
| `w:gp2`, `newsletter`, `picture`, `status`, `scheduled_status`, `contacts`, `username`, `location`, `disappearing_mode`, `cover`, `psa`, `mediaretry`, `hosted`, `gdpr`, `mex`, `server`, `fb:update` | группы, каналы, профиль |
| `pay`, `payment_notification`, `payment_reminder`, `digital_commerce_subscription`, `business`, `biz_thread_data`, `biz_thread_data_bulk`, `caravan`, `crsc_continuation` | платежи, Business, Caravan |

Словарь receipt, виденный в `X/Dnp` (`delivery`, `read`, `played`, `read-self`, `played-self`, `sender`, `inactive`, `psa`), общий с диспетчеризацией `w:gp2` (`found`).

---

## 6. Stanza shapes by namespace (2.26.20.8 trees, condensed)

Полные деревья: `WA_XML_STANZAS.md` раздел 4. Здесь сжато для поиска; всё `found` (2.26.20.8), если не помечено иначе.

| Namespace | Запрос | Ответ / продолжение |
|---|---|---|
| `status` | `get` `<privacy/>`; `set` `<privacy><list type=…>` + `customlist` | `<privacy><list type="contacts"/>` (2.26.20.8) |
| `w:pay` | `get` `<upi action="upi-get-banks" version="2" provider-type=… >` | `<upi><banks/>` |
| `w:stats` | `set` `<wam>`(binary) | `result` |
| `encrypt` | `set` `registration`/`type`/`identity`/`list`/`skey`; `get` `<user jid reason="identity"><key/>` | по пользователю `registration`/`identity`/`key`/`skey` |
| `tos` | `set` `smax_id=130` `ctwa_consumer_consent`; `set` `trackable` | `result` |
| `w:sync:app:state` | `set` патчи collection | `result`; запускается `<ib><dirty type="account"/>` (`inferred`) |
| `md` | `set` регистрация / `remove-companion-device` / `key-index-list` | `result`; сообщения companion через `<message type="peer">` |

Заметки об уровнях доказательности для 2.27.2.2: константа таймаута status `0x7d00` (32 s) `found`; feature flag `3843`, управляющий retry, не найден (`unknown`); флаг `24935`, управляющий `callEntryPoint`, `found` (`0x6167` проверяется в `OutgoingSignalingHandler`); отдаваемые значения флагов `unknown`.

---

## 7. Unresolved namespaces

Литерал присутствует (`found`), дерево нод здесь не восстановлено (`unknown`).

| Namespace | Где виден | Подсказка (всё `inferred`) |
|---|---|---|
| `urn:xmpp:ping` | `X/1nO`, `X/1o7` | keepalive XMPP; билдер не найден |
| `fb:multiway` | только `X/1o7` | запись словаря токенов, билдер не найден |
| `w:p` | `X/DQd` | `DQd` — многоцелевой билдер IQ (newsletter, status, reports, spam list) |
| `w:comms` | `X/DQd`, `X/IIT` | communications |
| `w:biz:directory` | `X/1o7`; Business 2 попадания | каталог бизнесов |
| `w:biz_utils` | Business `X/PCY` | утилитные IQ Business; класс содержит платёжные литералы (`br-*`), роль неясна |
| `key_transparency` | `X/IIT` | запрос key-transparency (см. `native-libs` `libtransparency.so`) |
| `phoenix`, `ar`, `vesta`, `cover`, `optoutlist` | `X/IIT`, `X/IIU`, `X/IIV` | смежно с payment/support |
| подоперации `w:b` сверх list get/delete | `X/0oX`, `X/3dt` | управление списками рассылки |
| `spam` | `X/DQd` содержит `spam_list`; прямой литерал `xmlns` лежит в `X/BHh` (большая таблица строк) | неясно, является ли это IQ namespace |
| `fb:thrift_iq` `set` bug-report (тег `105`, 2.26.20.8) | не найден в 2.27.2.2 | путь MEX `RequestPeerLogsUploadForBugMutation` присутствует (`found`, `ReportBugProtocolHelper`) |

---

## 8. Notes / limits

- Только статический анализ (чтение строк и логики smali, одна сборка на вариант). Ни одна станза не перехватывалась и не воспроизводилась; направление и глагол берутся из классов-билдеров, а не из наблюдений на wire.
- Деревья нод в разделах 3.3 (encrypt), 3.10, 6 и таблица call — реконструкции источника 2.26.20.8; перечитывались только пункты с тегом 2.27.2.2. Наборы значений enum — нижние оценки, не полные каталоги.
- Набор namespace основан на литералах: станзы, построенные конкатенацией строк или в нативном коде (`libwhatsapp.so`, `libwhatsappmerged.so`, `librust.so`), не охвачены (`unknown`); отсутствующие литералы (`w:biz:merchant_info`, `w:web`, `w:biz:p2b_report`) не доказательство удаления.
- Счётчики «голых» namespace получены сканом по соседству (`xmlns` и литерал в пределах 8 строк), набор классов на namespace — выборка, не исчерпывающий; попадания в `X/9r0`, `X/CWM`, `X/RS7`, `X/BHh`, `X/Jwb` исключены как посторонние переиспользования строк (`type`, `spam`, `qr`, `duration`, `http://www.w3.org/2000/xmlns/`).
- Глаголы для строк 2.27.2.2, не показанных как `get`/`set`, не читались; роли в тексте «use» или «hint» `inferred` из имён литералов.
- Направление `w:gp2` и `w:interop` и поток `<ib><dirty>` — `inferred` (таблицы диспетчеризации, билдер не читался).
- Id классов (`X/…`) действительны только для 2.27.2.2 и меняются с каждой сборкой; id эпохи 2.26.20.8 `C12140br` не пере-резолвился.
- Не перепроверено: отдаваемые значения feature-флагов (`3843`, `24935`), раскладки полей payload `<wam>`, `CallMessage`, `SyncActionMessage`, значения результата `trackable` 105/160, дерево `upi-batch` в `w:pay`, использование на wire целых коллекций SyncD (`regular`=1 … `critical_unblock_low`=5, enum `X/P92`), являются ли имена MEX privacy (17 литералов в `MexPrivacySettingsHandler`) точными wire-значениями.
- Web-only словарь (`w:growth`, `peer_participant_pn`, `web_client`) не имеет попаданий литералов в Android (`found`, только отсутствие; динамическая сборка не исключена).
