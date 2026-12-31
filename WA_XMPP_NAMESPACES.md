# WhatsApp XMPP Namespaces (Android) — Full RE Report
**Version:** 2.27.2.2 (namespace literals and builder classes re-scanned; node trees of the older sections are tagged 2.26.20.8) | **Date:** 2026-12-31
**Scope:** Every `xmlns` / IQ namespace the Android client attaches to binary-XMPP stanzas, grouped by feature with direction, IQ type, attributes and evidence tier; prefixed (`w:`/`urn:xmpp:`/`fb:`) and bare-word namespaces; inbound notification type tokens; version deltas 2.26.20.8 → 2.27.2.2; consumer vs Business differences

---

## 1. Overview

The Android client speaks binary XMPP (see `WA_BINARY_NODE_ENCODING.md`, `WA_NOISE_TRANSPORT.md`). Every IQ carries `xmlns="<namespace>"` on its root; the namespace selects the server-side handler, `type` (`get`/`set`/`result`/`error`) the verb. Namespaces are string literals in the smali (`const-string "xmlns"` followed by the value) and the 2.27.2.2 binary-token dictionary (`X/1o7`, found: holds `fb:thrift_iq`, `fb:multiway`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:dirty`, `w:*` as dictionary entries, i.e. wire tokens).

| Metric (2.27.2.2) | Value | Tier |
|---|---|---|
| Prefixed namespace literals, consumer `com.whatsapp` | **29** | `found` |
| Prefixed namespace literals, Business `com.whatsapp.w4b` | **30** (adds `w:biz_utils`) | `found` |
| Bare-word namespaces assigned directly to `xmlns` (consumer, adjacency scan, noise excluded) | about 21 (section 3) | `found` |
| Namespaces with a documented node tree (2.26.20.8 source) | 13 | `found` (2.26.20.8) |
| Namespaces seen only as a literal, tree not reversed | see section 7 | `unknown` |

Nothing here was run against a live server: every row is `found` (literal / builder read from smali) unless marked `inferred` or `unknown`; no row is `tested`.

### 1.1 Related reports (cross-linked, not duplicated)

| Report | Covers |
|---|---|
| `WA_XML_STANZAS.md` | Web Smax corpus, server-push table, the 2.26.20.8 node trees (status, w:pay, w:stats, encrypt, tos, SyncD, md, call), version-delta narrative of the namespace set |
| `WA_USYNC.md` | `usync` queries |
| `WA_GROUPS_AND_COMMUNITIES.md`, `WA_GROUP_HISTORY.md` | `w:g2`, `w:gp2` |
| `WA_INTEROP.md` | `w:interop` |
| `WA_APPSTATE_SYNC.md` | `w:sync:app:state` |
| `WA_LINKED_DEVICE_PAIRING.md` | `md`, `link_code_companion_reg` |
| `WA_PAYMENTS.md` | `w:pay`, payment-adjacent bare namespaces |
| `WA_WAM_ANALYTICS.md`, `WA_BAN_SYSTEM_DEEP_EN.md` | `w:stats`, `privatestats` |
| `WA_TCTOKEN_CSTOKEN.md` | `privacy` token IQ, `w:profile:picture` tctoken |
| `WA_ACCOUNT_SECURITY.md` | `urn:xmpp:whatsapp:account`, passkey, 2FA, `w:auth:*` |
| `WA_CLIENT_INTEGRITY.md` | `waffle` |
| `WA_MEDIA_UPLOAD.md` | `w:m` (media_conn) |
| `WA_BROADCAST_LISTS.md` | `w:b` |
| `WA_AB_PROPS.md` | `abt` |
| `WA_GRAPHQL_MEX_IDS.md` | `w:mex` operations |
| `WA_CALL_SIGNALING.md` | `<call>` stanza |

Obfuscated class ids below are 2.27.2.2 and rotate per build; do not reuse them for another version.

---

## 2. Method and evidence rules

| Item | Detail |
|---|---|
| Source tree | consumer `WA-APK-BETA/2.27.2.2/apktool-base`, Business `2.27.2.2-business/apktool-base` (smali, all `smali*` dirs) |
| Prefixed scan | `const-string(/jumbo) vN, "w:|urn:xmpp:|fb:..."` over all dirs; widened character class gives the same set |
| Bare-word scan | `const-string "xmlns"` followed within 8 lines by a `const-string` value; result class names confirmed by reading the surrounding literals for 20+ builders (`found`) |
| Direction | out = builder class constructs an IQ and sends it; in = namespace/type appears in a notification/receipt dispatch table; "both" only where both exist |
| Verb | `get`/`set` read from the literal next to `type` in the builder; absent literal = `unknown` |
| Not covered | namespaces built by string concatenation, and stanzas built in native code (`libwhatsapp.so`, `libwhatsappmerged.so`) are invisible to a literal scan (`unknown` by construction) |
| Heuristic noise | adjacency scans also hit unrelated classes (`X/9r0`, `X/RS7`, `X/BHh`, `X/Jwb` carry `type`/`spam`/`qr` as plain strings); those hits are excluded below |

---

## 3. Catalog by feature

Columns: Namespace | Direction and verb | Attributes / children seen in the builder (`found`) | Evidence (2.27.2.2 class) | Tier. Roles in the "Use" prose are `inferred` from the literals unless a 2.26.20.8 tree is cited.

### 3.1 Transport, keepalive, push, configuration

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `urn:xmpp:ping` | literal only (token dictionary and stanza dispatch) | — | `X/1nO`, `X/1o7` | `found` (literal); builder `unknown` |
| `urn:xmpp:whatsapp:push` | out, `set` (register) and `get` (config) | `config`, `version`, `platform` (`gcm`, `fbns`, `apple`, `apple_dev`, `apple_inhouse`, `smbi`, `smbi_dev`, `worki*`, `web`, `wns`, `sms`, `voice`), `pkey`, `num_acc`, `voip_payload_type`, `app_mute`, `adm`, `settings` | `X/E2r` (set), `X/1od` (get), `X/Jyh` | `found`; semantics `inferred` (push-token registration) |
| `urn:xmpp:whatsapp:dirty` | in (dirty-bit) / out (clean) | `ib` > `dirty` (`type`, `t`); `clean` | `X/0zM`, `X/1o7` | `found` (literal); `<ib><dirty type="account"/>` flow `inferred` (2.26.20.8) |
| `fb:update` | in (notification type token) | — | `X/DbD`, `X/DmW` | `found` |
| `w:m` | out, `get` | `media_conn` > `auth_token`, `auth_ttl`, `conn_ttl`, `hosts`, `hostname`, `ip4`, `ip6`, `class`, `fallback_*`, `download_buckets`, `max_buckets`, `max_autodownload_retry`, `max_manual_retry`, `is_new`, `force_ip` | `X/0c9` (RouteSelector) | `found`; see `WA_MEDIA_UPLOAD.md` |
| `abt` | out, `get` | `props`, `protocol`, `hash`, `refresh_id`, `ab_props:sys:config_hash` | `X/NZx` (AB props refresh); `X/CdJ` (group AB props, `hash`) | `found`; see `WA_AB_PROPS.md` |
| `w:mex` | out, `get` | `query` (`query_id`) | `X/0T2` | `found`; GraphQL-over-IQ, ops in `WA_GRAPHQL_MEX_IDS.md` |
| `fb:graphql` | out, `get` | `smax_id`, `version`, `algorithm` `rsa2048`, `encryption_metadata` (`nonce`, `auth_tag`, `encrypted_key`, `encrypted_data`, `auth_metadata`), `timestamp` | `X/FhF`, `X/FhG` (+ `X/FhI`, `X/FhJ` constants) | `found`; payload role `inferred` |
| `fb:multiway` | literal only | — | `X/1o7` (token dictionary) | `found` (literal); use `unknown` |
| `fb:thrift_iq` | out, `get` (3 builders, no `set` found) | `smax_id` `4` + `account_number`/`code`/`expected_source_url` (CTWA context, `X/RIv`); `smax_id` `91` (`X/Gx7`); `verify_link` (`DeepLinkActivity`) | consumer; Business has more literal hits (16 vs 4) | `found`; the 2.26.20.8 bug-report `set` tag `105` `unknown` here |

### 3.2 Account, authentication, security

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `urn:xmpp:whatsapp:account` | out, `get` and `set` | 2FA: `2fa` > `code`, `email`; GDPR: `gdpr` `action="request"` `report_type`; encrypted-backup cipher key: `crypto`, `version`, `password`, `google`, `action` `create`/`get`; account-management literals | `X/1Nr` (set 2FA), `X/1Nt` (get 2FA), `Gsi` (GDPR report request), `BackupSendMethods`, `X/0zM`; 11 classes in total | `found`; see `WA_ACCOUNT_SECURITY.md` |
| `w:account_defence` | out, `set` | `smax_id`, `approve` (`true`), `device_logout`, `code`, `id` | `X/JgO` | `found`; "defence against account takeover" role `inferred` |
| `w:auth:key` | out, `set` | `key`, `keystore`; client counters `remaining_auth_key_rotation_attempts`, `last_succeeded_/last_failed_auth_key_rotation_attempt` | `X/1TK` | `found`; paired with notification type `authkey_rotation` (`inferred`) |
| `w:auth:backup:token` | out, `set` | `token`, `to`=`s.whatsapp.net`; token store `blockstore`, `com.google`, `foa` | `X/JNS` (`BackupTokenProtocolHelper`) | `found`; role `inferred` |
| `passkey` | out, `get`/`set` (also MEX) | `credential`, `credential_create`, `credential_ids`, `key_attestation`, `passkey_create_challenge`; MEX `PasskeyDeleteMutation`, `PasskeyListExistResponseQuery` | `PasskeyServerApiImpl` | `found`; see `WA_ACCOUNT_SECURITY.md` |
| `waffle` | out, `get` | `smax_id`, `only_if_suspended`, `timestamp` | `X/EfG`, `X/GyX`; further hits `X/IIT`, `X/IIV` | `found`; integrity role `inferred`, see `WA_CLIENT_INTEGRITY.md` |
| `privatestats` | out, `get` | ACS token: `sign_credential`, `blinded_credential`, `signed_credential`, `dleq_proof`, `acs_public_key`, `config_id`, `project_name`, `version`; also in `JniBridge` | `X/2H3` (ACSSender/ACSToken), `JniBridge` | `found` literals; blind-signature scheme `inferred`, see `WA_BAN_SYSTEM_DEEP_EN.md` |
| `privacy` | out, `set` / `get` | token job: `generate-tc-token`, `tokens`, `token`, `trusted_contact`, `jid`; list job: `contact_allowlist`, `contact_blacklist`, `dhash`, `org`, `orgs_list`, `add`, `remove`, `value` | `GeneratePrivacyTokenJob`, `X/C1L` | `found`; see `WA_TCTOKEN_CSTOKEN.md` |
| `blocklist` | out, `get`/`set` | `blocking`, `blocking_status`, `dhash`, `item`, `jid`, `action` `add`/`remove` (block-list v2 dhash) | `X/1xX` (also holds `w:comms:chat`, `w:biz`) | `found`; per-attribute roles `inferred` |
| `w:comms:chat` | out, `get`/`set` | chat-blocking status toggle (`getChatBlockingStatus`, `updateChatBlockingStatus`, 2.26.20.8 note) | `X/1xX` | `found` literal; tree `unknown` |
| `w:comms` | out | literal in two builders | `X/DQd`, `X/IIT` | `found` literal; tree `unknown` |
| `w:qr` | out, `get` (contact QR) and `set` (`revoke`) | `action`, `code`, `contact`, `qr`, `revoke` | `X/JgP` (`sendGetContactQrCode`) | `found` |

### 3.3 Encryption keys

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `encrypt` | out, `set` (upload pre-keys) and `get` (fetch for device); also in notification type tokens | `registration`, `type`, `identity`, `list`/`key` (`id`, `value`), `skey` (`id`, `value`, `signature`), `user` `jid` `reason="identity"`; PQ pre-keys (`fetchPqPrekey`, "a PQ session upgrade must fetch PQ prekeys") | 6 builders (`X/0c1`, `X/0zM`, `X/EF4`, `X/EJl`, `X/Euv`, ...) | `found` (trees: 2.26.20.8; PQ literals 2.27.2.2) |
| `key_transparency` | out, `get` | literal next to `xmlns` in `X/IIT` | `X/IIT` | `found` literal; tree `unknown` |

### 3.4 Multi-device, companion pairing, app state

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `md` | out, `set` | `link_code_companion_reg` (`stage`, `link_code_pairing_nonce`, `link_code_pairing_wrapped_companion_ephemeral_pub`, `companion_server_auth_key_pub`), `remove-companion-device` (`jid`, `reason`, `all`), `key-index-list` update (`ts`, adv key index) | `X/0d8`, `X/JgR`, `X/14u`, `X/17f`; 9 classes in total | `found`; see `WA_LINKED_DEVICE_PAIRING.md` |
| `w:sync:app:state` | out, `set` | `sync` > `collection` (`name`, `version`, `return_snapshot`), `patch`, `data_namespace` | `X/QYk`, `X/DQd` | `found`; see `WA_APPSTATE_SYNC.md` |

### 3.5 Contacts, profile, presence

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `usync` | out, `get` | `device`, `device-list`, `device_hash`, `contact`, `business`, `devices`, `backoff`, error codes `401`/`403`/`404` | `X/0on` and 4 more | `found`; see `WA_USYNC.md` |
| `w:profile:picture` | out, `get` and `set` | get: `target`, `query`, `picture`, `preview`, `tctoken`, `common_gid`, `direct_path`; set: `encryption_metadata`, `reupload`, `fbid` | `X/ApE` (get), `X/HLt` (set), `X/0bn` | `found` |
| `disappearing_mode` | out, `get` | `to` only | `X/Bpj` | `found`; also a notification type token |
| `location` | out, `set`-type subscribe | `subscribe`, `participants`, `target`, `jid`, `message_id` (live-location subscription) | `X/RRy` (`LocationSubscriptionSendMethods`) | `found`; also notification token `location` |
| `status` | out, `get`/`set` | `privacy` > `list` (`type` `contacts`/`whitelist`/`blacklist`), `customlist` (`id`, `listname`, `emoji`, `selected`, `deleted`), `user` `jid` | `GetStatusPrivacyJob`, `SendStatusPrivacyListJob` | `found`; tree 2.26.20.8, builder fields re-read 2.27.2.2; timeout 32000 ms (`found`) |
| `newsletter` | out | three builders; `live_updates`, `message_updates`, `status_updates`, `messages`, `my_addons`, `question_responses`, `reports` (children) | `X/DQd` | `found`; see `WA_CHANNELS_NEWSLETTERS.md` |
| `w:b` | out, `get`/`set` | `lists`, `list`, `delete` (broadcast lists), `badge`, `route` | `X/0oX`, `X/3dt`, `X/DQd` | `found`; see `WA_BROADCAST_LISTS.md` |
| `w:p` | out, `get` | literal only in `X/DQd` | `X/DQd` | `found` literal; role `unknown` |

### 3.6 Groups, communities, interop

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `w:g2` | out, `get`/`set` | `create`, `add`, `leave`, `accept`, `invite`, `invite_code`, `participant`, `description`, `mode`, `add_request`, `include_membership_form`, `linked_groups`, `sub_group_suggestions_action`, `group_join`, `membership_approval_mode`, `member_add_mode`; 22 classes | `X/0bn` (`GroupXmppMethods`), `X/0cA`, `II9`, `DeactivateCommunityIQProtocolHelper` | `found`; see `WA_GROUPS_AND_COMMUNITIES.md` |
| `w:gp2` | in (group notification / receipt vocabulary) | participant list: `participant`, `participant_pn`, `participant_username`, `lid`, `join_time`, `group_history_sent`, `parent_group_jid`, `participant_label` | `X/JRX`, `X/Dnp` (receipt types `delivery`, `read`, `played`, `read-self`, `played-self`, `inactive`, `psa`), `X/Dac`, `X/DmW` | `found`; direction in = `inferred` (no `xmlns` assignment in a builder) |
| `w:interop` | out | interop group info (`sendGetInteropGroupInfo`) | `X/IIT`, `X/IIU` | `found`; see `WA_INTEROP.md` |

### 3.7 Business

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `w:biz` | out, `get` | `business_profile` > `profile` (`jid`, `tag`); `verified_name` `fetch_cert`; block-reason config | `X/JgQ` (profile), `X/EOm` (VName cert), `X/1xX`, `X/IIT`, `X/IIU` | `found` |
| `w:biz:catalog` | out, `get` | `biz_jid`, `signed_user_info` | `X/LeB` | `found`; role `inferred` |
| `w:biz:msg_feedback` | out, `set` | `action` `set_preference`/`unset_preference`; `feedback` `interested`/`not_interested`/`no_preference`; `jid`; `user_feedback` | `X/FEv` | `found` |
| `w:biz:directory` | literal only | — | `X/1o7` (Business: 2 hits) | `found` literal; use `unknown` |
| `w:biz_utils` | Business only | — | Business `X/PCY` | `found` literal; use `unknown` |

### 3.8 Payments (adjacent bare namespaces `inferred` from sitting in payment builders)

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `w:pay` | out, `get` and `set` | `upi` `action` `upi-get-banks` / `upi-batch` (`version` `2`, `provider-type`, `popular-banks`, `account-type` `CREDIT`/`CREDIT_LINE`/`CURRENT`/`DEFAULT`, `include-banks`), `upi-log-p2m-event` (`reference_id`, `payment_config_id`, `receiver`), Brazil actions `br-get-merchant-config`, `br-get-p2m-checkout-session`, `br-save-cpf`, `get-pix-info`, `complete-pix-transaction` | `IndiaUpiBankPickerActivity`, `X/IPS` (`upi-batch`), `X/IPM`, `X/IIU`, `X/Hrs`; 8 classes | `found`; `upi-batch` is also in 2.25.20.83 (not new) |
| `phoenix`, `ar`, `vesta`, `cover`, `optoutlist` | out | assigned to `xmlns` inside payment/support builder classes | `X/IIU` (`phoenix`, `ar`), `X/IIT` (`vesta`, `optoutlist`), `X/IIV` (`cover`) | `found` literal; the role is `unknown` (payments context `inferred`) |

### 3.9 Calls

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `<call>` root (no IQ namespace) | out and in | children `offer`, `accept`, `reject`, `terminate`, `video`, `enc_rekey`, `lobby`, `link_join`, `link_query`, `link_create` | `OutgoingSignalingHandler`, `VoipStanzaChildNode(+$Builder)`, `ProtocolJniHelper` | `found`; directions of 2.26.20.8 table, `terminate` retry branch re-read 2.27.2.2 |
| native-only call children | in | `accept_ack`, `flow_control`, `offer_nack`, `relay_election`, `relay_latency`, `video_state_ack` are strings in `libwhatsapp.so` (`flow_control` also `libwhatsappmerged.so`, `relay_latency` `librust.so`), not in smali | native strings | `found` (presence only); handlers `unknown` |

See `WA_CALL_SIGNALING.md` and `WA_XML_STANZAS.md` section 5 for the stanza trees.

### 3.10 Telemetry, consent, disclosure

| Namespace | Dir / verb | Attributes / children | Evidence | Tier |
|---|---|---|---|---|
| `w:stats` | out, `set` | `wam` (binary payload), `to` | `JniBridge` (`com/whatsapp/wamsys`), `libwhatsapp.so` hosts the native side | `found`; native hosting `inferred`, see `WA_WAM_ANALYTICS.md` |
| `tos` | out, `set` / `get` | CTWA: `smax_id` `130`, `ctwa_consumer_consent` (`version` `"1"`, `value`, `timestamp`); `trackable` (`id` `20240306`, `result`); notice fetch: `notice`, `disclosure_id(s)`, `stage` | `ConsumerCtwaDisclosureProtocolHelper`, `DisclosureResultSendJob`, `X/OCx`, `X/2HM`, `X/IIV` | `found`; `result` 105/160 `unknown` for 2.27.2.2 |

---

## 4. Namespace presence by version

Prefixed set only; bare-word namespaces were re-verified present in every build (`found`, names only).

| Namespace | 2.26.20.8 | 2.26.37.6 to 2.26.41.6 | 2.26.49.6 | 2.27.2.2 consumer | 2.27.2.2 Business |
|---|---|---|---|---|---|
| 23 stable (`fb:graphql`, `fb:multiway`, `fb:thrift_iq`, `fb:update`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:account/dirty/push`, `w:account_defence`, `w:auth:backup:token`, `w:auth:key`, `w:b`, `w:biz`, `w:biz:catalog`, `w:comms`, `w:comms:chat`, `w:g2`, `w:interop`, `w:mex`, `w:pay`, `w:qr`, `w:stats`, `w:sync:app:state`) | partly listed | present | present | present | present |
| `w:biz:directory`, `w:biz:msg_feedback`, `w:gp2`, `w:m`, `w:p`, `w:profile:picture` | not in the 2.26.20.8 table | present | present | present | present |
| `w:biz:p2b_report` | not listed | present | **absent as literal** | absent | absent (`found`, 0 hits; dynamic build not excluded) |
| `w:biz:merchant_info`, `w:web` | listed | absent | absent | absent | absent |
| `w:biz_utils` | — | Business only (2.26.37.6 Business) | — | absent | **present** (`X/PCY`) |
| Total prefixed | — | 30 | 29 | **29** | **30** |

Notes: "not in the 2.26.20.8 table" means unlisted, not proven added (`inferred`); literal absence does not prove removal (`unknown` cause).

---

## 5. Inbound notification type tokens (not `xmlns`)

`found`: string tokens in the notification dispatch enum (`X/DbD`) and its parent (`X/DmW`, 2.27.2.2). These are `type=` values of server-pushed `<notification>` stanzas; the mapping type to semantics is `inferred` from the names.

| Token | Related namespace / report |
|---|---|
| `account_sync`, `server_sync`, `devices`, `link_code_companion_reg`, `companion_reg_refresh`, `registration` | `md`, `w:sync:app:state`; `WA_LINKED_DEVICE_PAIRING.md` |
| `authkey_rotation`, `encrypt`, `integrity`, `waffle`, `privacy_token`, `encrypted_backup`, `passkey_prologue`, `ent:first_party_otp`, `ent:silent_nonce` | `w:auth:key`, `encrypt`, `waffle`; `WA_ACCOUNT_SECURITY.md` |
| `w:gp2`, `newsletter`, `picture`, `status`, `scheduled_status`, `contacts`, `username`, `location`, `disappearing_mode`, `cover`, `psa`, `mediaretry`, `hosted`, `gdpr`, `mex`, `server`, `fb:update` | groups, channels, profile |
| `pay`, `payment_notification`, `payment_reminder`, `digital_commerce_subscription`, `business`, `biz_thread_data`, `biz_thread_data_bulk`, `caravan`, `crsc_continuation` | payments, Business, Caravan |

Receipt vocabulary seen in `X/Dnp` (`delivery`, `read`, `played`, `read-self`, `played-self`, `sender`, `inactive`, `psa`) is shared with the `w:gp2` dispatch (`found`).

---

## 6. Stanza shapes by namespace (2.26.20.8 trees, condensed)

Full trees: `WA_XML_STANZAS.md` section 4. Condensed here for lookup; all `found` (2.26.20.8) unless tagged.

| Namespace | Request | Response / follow-up |
|---|---|---|
| `status` | `get` `<privacy/>`; `set` `<privacy><list type=…>` + `customlist` | `<privacy><list type="contacts"/>` (2.26.20.8) |
| `w:pay` | `get` `<upi action="upi-get-banks" version="2" provider-type=… >` | `<upi><banks/>` |
| `w:stats` | `set` `<wam>`(binary) | `result` |
| `encrypt` | `set` `registration`/`type`/`identity`/`list`/`skey`; `get` `<user jid reason="identity"><key/>` | per-user `registration`/`identity`/`key`/`skey` |
| `tos` | `set` `smax_id=130` `ctwa_consumer_consent`; `set` `trackable` | `result` |
| `w:sync:app:state` | `set` collection patches | `result`; triggered by `<ib><dirty type="account"/>` (`inferred`) |
| `md` | `set` registration / `remove-companion-device` / `key-index-list` | `result`; companion messages via `<message type="peer">` |

Evidence-tier notes for 2.27.2.2: status timeout const `0x7d00` (32 s) `found`; feature flag `3843` gating retry not located (`unknown`); flag `24935` gating `callEntryPoint` `found` (`0x6167` tested in `OutgoingSignalingHandler`); served flag values `unknown`.

---

## 7. Unresolved namespaces

Literal present (`found`), node tree not reversed here (`unknown`).

| Namespace | Seen in | Hint (all `inferred`) |
|---|---|---|
| `urn:xmpp:ping` | `X/1nO`, `X/1o7` | XMPP keepalive; builder not located |
| `fb:multiway` | `X/1o7` only | token dictionary entry, no builder found |
| `w:p` | `X/DQd` | `DQd` is a multi-purpose IQ builder (newsletter, status, reports, spam list) |
| `w:comms` | `X/DQd`, `X/IIT` | communications |
| `w:biz:directory` | `X/1o7`; Business 2 hits | business directory |
| `w:biz_utils` | Business `X/PCY` | Business utility IQs; the class holds payment (`br-*`) literals, role unclear |
| `key_transparency` | `X/IIT` | key-transparency query (see `native-libs` `libtransparency.so`) |
| `phoenix`, `ar`, `vesta`, `cover`, `optoutlist` | `X/IIT`, `X/IIU`, `X/IIV` | payment/support-adjacent |
| `w:b` sub-operations beyond list get/delete | `X/0oX`, `X/3dt` | broadcast-list management |
| `spam` | `X/DQd` has `spam_list`; a direct `xmlns` literal sits in `X/BHh` (a large string table) | unclear whether it is an IQ namespace |
| `fb:thrift_iq` `set` bug-report (tag `105`, 2.26.20.8) | not found in 2.27.2.2 | MEX path `RequestPeerLogsUploadForBugMutation` present (`found`, `ReportBugProtocolHelper`) |

---

## 8. Notes / limits

- Static analysis only (smali string and logic reads, one build per variant). No stanza was captured or replayed; direction and verb come from builder classes, not wire observation.
- Node trees in sections 3.3 (encrypt), 3.10, 6 and the call table are the 2.26.20.8 source reconstructions; only the items tagged 2.27.2.2 were re-read. Enum value sets are floors, not complete catalogs.
- Namespace set is literal-based: stanzas built by string concatenation or in native code (`libwhatsapp.so`, `libwhatsappmerged.so`, `librust.so`) are not captured (`unknown`); absent literals (`w:biz:merchant_info`, `w:web`, `w:biz:p2b_report`) are not proof of removal.
- Bare-word namespace counts come from an adjacency scan (`xmlns` followed by a literal within 8 lines) and the class set per namespace is a sample, not exhaustive; hits in `X/9r0`, `X/CWM`, `X/RS7`, `X/BHh`, `X/Jwb` were excluded as unrelated string reuse (`type`, `spam`, `qr`, `duration`, `http://www.w3.org/2000/xmlns/`).
- Verbs for the 2.27.2.2 rows not shown as `get`/`set` were not read; roles in "use" or "hint" text are `inferred` from literal names.
- `w:gp2` and `w:interop` direction and the `<ib><dirty>` flow are `inferred` (dispatch tables, no builder read).
- Class ids (`X/…`) are valid for 2.27.2.2 only and rotate per build; the 2.26.20.8-era id `C12140br` is not re-resolved.
- Not re-verified: feature-flag served values (`3843`, `24935`), payload field layouts of `<wam>`, `CallMessage`, `SyncActionMessage`, the `trackable` result values 105/160, `w:pay` `upi-batch` tree, wire use of SyncD collection ints (`regular`=1 … `critical_unblock_low`=5, enum `X/P92`), whether MEX privacy names (17 literals in `MexPrivacySettingsHandler`) are the exact wire values.
- Web-only vocabulary (`w:growth`, `peer_participant_pn`, `web_client`) has no Android literal hits (`found`, absence only; dynamic build not excluded).
