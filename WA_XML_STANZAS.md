# WhatsApp XML Stanzas — Full RE Report
**Version:** WhatsApp Web `2.3000.1046183720` (wa-spec `xml-stanzas` extraction) + WhatsApp Android `2.26.20.8` node trees, namespace literals re-verified through `2.26.41.6` | **Date:** 2026-12-03
**Scope:** binary-XMPP wire layer (Noise-tunneled stanza protocol), WhatsApp Web Smax RPC IQ-operation corpus, WhatsApp Web server-push stanza dispatch table, WhatsApp Android `xmlns` namespace catalog, Android `<call>` VoIP stanza protocol, SyncD app-state sync, companion-device pairing, payments/WAM/encrypt/ToS/bug-report namespaces, cross-platform (Web vs. Android) namespace/version deltas

---

## 1. Overview

WhatsApp's wire protocol below the Noise transport is a binary-XMPP-like "stanza" tree (tag + attrs + children, the same shape across every client platform). This report merges two research archive topics that document that layer from two different client platforms and two independent extraction pipelines:

| Surface | Platform | Extraction | Evidence class | Version |
|---|---|---|---|---|
| Smax RPC IQ-operation corpus (194 ops) | WhatsApp Web | AST walk of readable JS bundle (`wa-spec` `packages/xml/`) | `found in` (never `tested on`) | `2.3000.1046183720` |
| Server-push stanza dispatch table (15 root tags) | WhatsApp Web | Same pipeline, imperative handler walk | `found in` (never `tested on`) | `2.3000.1046183720` |
| `xmlns` namespace catalog + detailed node trees | WhatsApp Android | JADX/Kotlin static decompile | `found in` (never `tested on`) | `2.26.20.8` (node trees), namespace literals re-checked `2.26.37.6`/`2.26.38.10`/`2.26.41.6` |

Both are **purely static** evidence: no traffic was captured, no stanza was sent to or received from a live server on either platform. Everything below is `found in` source (JS bundle or decompiled APK) unless explicitly marked `inferred` or `unknown`. The two platforms use **independently numbered version schemes** — nothing in this report compares a Web version number against an Android version number; where both document the same conceptual surface (most directly the `<call>`/`call` stanza), the cross-reference is called out inline, not merged into one claim.

---

## 2. WhatsApp Web — Smax RPC IQ-operation corpus

### 2.1 Extraction method

`found in` the `wa-spec` package's own README. The extractor walks every `WASmax*RPC` module in the daily-rebuilt WhatsApp Web bundle. Each RPC binds:

- One `WASmaxOut*Request` builder — calls `smax(tag, attrs, ...children)` (`smax` = `WAWap.wap`) with typed attribute coercers: `WAWap.CUSTOM_STRING`, `INT`, `LONG_INT`, `USER_JID`, `DEVICE_JID`, `GROUP_JID`, `NEWSLETTER_JID`, optionally wrapped in `OPTIONAL(coercer, val)`.
- N `WASmaxIn*Response*` parsers — use `WASmaxParseUtils.*` primitives (`assertTag`, `attrString`, `attrInt`, `attrStringEnum`, `optionalChildWithTag`, `mapChildrenWithTag(...,min,max,...)`, `contentBytes`, …) to decode the server reply.
- Mixin wrappers `*BaseIQ<Type>RequestMixin` — followed to recover injected attrs (`id: generateId()`, `get`/`set` type).
- The RPC binding sends via `WAComms.sendSmaxStanza`, returning the first parser variant whose `.success` is true.

Non-IQ (server-push) stanzas use a different recovery path — see §3.

### 2.2 Corpus size

**194 operations** present in this build's `index.json` (`operations` top-level key). The package's own README states, counted per-module instead of per-named-operation: 121 RPC registrations → 102 request trees + 285 response/incoming trees, 3541 attrs, 34 xmlns, across the IQ corpus. These are **the same corpus at different granularity**, not a discrepancy — `found in`.

### 2.3 Worked example — `CompanionHello`

`found in`. Module `WASmaxMdCompanionHelloRPC`, root tag `iq`, xmlns `md`, type `set`. The QR/link-code companion-pairing handshake; built via mixin `WASmaxOutMdBaseIQSetRequestMixin`.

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

Responses (2 variants, matching the README's own example): `WASmaxInMdCompanionHelloResponseError` (attrs `from`: jid, `id`: stanzaId, plus error body) and a `NotifyCompanion` success variant.

### 2.4 Worked example — `GetGroupInfo`

`found in`. Module `WASmaxGroupsGetGroupInfoRPC`, root tag `iq`, xmlns `w:g2`, type `get`; mixin `WASmaxOutGroupsBaseGetGroupMixin`.

```
iq[id=<generated stanzaId>, to=<groupJid, arg t>, type="get", xmlns="w:g2"]
  query[request=<string, arg t>, phash=<string?, arg r>]   (min=1 max=1)
    add_request[admin=<userJid>, code=<string>, expiration=<int>]   (OPTIONAL_CHILD, min=0 max=1)
```

Responses (3 variants): `WASmaxInGroupsGetGroupInfoResponseClientError` / `...ServerError` / `...Success`. The `Success` tree (full group metadata — participants, subject, creation, description, ephemeral settings) exists in `index.json` but is not transcribed in the research archive file (**unknown** detail beyond this pointer).

---

## 3. WhatsApp Web — server-push stanza dispatch table

### 3.1 Root-tag dispatch

`found in`. Everything the client only *receives*, routed through `WAWebCommsHandleLoggedInStanza`'s outer switch on root tag. This build's `index.json` (`stanzas` key) has **15 root-tag entries**:

| Root tag | Discriminated? |
|---|---|
| `ack` | no |
| `call` | `__variants` merge (24-way, see §3.4) |
| `chatstate` | `__variants` merge |
| `error` | no |
| `failure` | no |
| `ib` | no |
| `iq` | `discriminator` + `variants` map |
| `message` | `discriminator` + `variants` map |
| `notification` | `discriminator` (`type`) + `variants` map (29 variants, see §3.2) |
| `presence` | `__variants` merge |
| `receipt` | `discriminator` (`type`) + `variants` map (see §3.3) |
| `status` | no |
| `stream:error` | no |
| `success` | no |
| `xmlstreamend` | `noSchema: true` — stream-close marker, logged/acked, no payload (`found in`) |

The README's own headline count for this surface, counted per-handler-module rather than per-root-tag: 13 dispatched root tags / 37 sub-variants / 46 extracted handler trees — same corpus, different granularity (`found in`).

Non-IQ handlers are recovered by walking the dispatch table and, per `WAWebHandle*` module, recognizing one of three parsing styles: a `WADeprecatedWapParser` factory, an inline `ParsableWapNode` method chain (`.attrString`, `.maybeChild`, `.forEachChildWithTag`), or delegation to a Smax `receive*RPC` (recorded as `delegatesToRPC`, schema then living in the §2 corpus instead of being duplicated). Enum value sets are resolved in-place by tracing `attrStringEnum`/`attrEnum`/`contentStringEnum` references back to their module-level table (`WASmaxIn*Enums`, a handler-side `Common` object, or a wrapped `$InternalEnum`/`$Mirrored` factory) — `enumValues` in the IR are concrete resolved lists, not reference names (`found in`).

**Caveat, carried from source, not softened:** non-IQ schemas are best-effort field observation, not a strict spec. Required-vs-optional is inferred from accessor variant (`attrX` vs `maybeAttrX`); cardinality is inferred from `forEachChildWithTag`/`mapChildrenWithTag` call patterns. Treat the §2 IQ corpus as the stricter of the two surfaces.

### 3.2 `notification` — 29-way dispatch

`found in`. Discriminator `type`, variants: `account_sync`, `business`, `companion_reg_refresh`, `contacts`, `devices`, `digital_commerce_subscription`, `disappearing_mode`, `encrypt` (+ `encrypt/digest`, `encrypt/identity`, `encrypt/pq_count`), `fb:update`, `hosted`, `link_code_companion_reg`, `mediaretry`, `mex`, `newsletter`, `pay`, `picture`, `privacy_token`, `psa` (+ `psa/*`, `psa/reset_smb_last_qp_prefetch_timestamp`, `psa/surfaces`), `registration`, `server`, `server_sync`, `status`, `w:gp2`, `w:growth`, `waffle`.

Worked example — `newsletter` variant, chosen because it delegates/grafts rather than being hand-parsed:

- `delegatesToRPC` / `inlinedFrom`: `WASmaxNewslettersLiveUpdatesNotificationRPC.receiveLiveUpdatesNotificationRPC`
- `handler`: `WAWebHandleNewsletterNotification.default`
- `inlinedOutgoingResponses`: client sends an `ack` back (`class="notification"`, `id`, `to`, `type`) — module `WASmaxOutNewslettersLiveUpdatesNotificationResponseAck`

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

12 newsletter-content message kinds (edit/reaction/poll-vote/view-count/…) share one `message` tag, told apart by which optional attrs/children are populated — the same "disjunction union" mechanism used for `presence`/`chatstate`.

### 3.3 `receipt` — variant `is-not-call-receipt`

`found in`. Discriminator `type`, 4 top-level buckets: `enc_rekey_retry`, `is-call-receipt`, `is-not-call-receipt`, `retry`. Ordinary message-delivery receipt is `is-not-call-receipt`, delegating to parser `incomingMsgReceiptParser` (module `WAWebHandleMsgReceiptParser`), handler `WAWebHandleMsgReceipt.default`.

| Attr | Direction | Type / values |
|---|---|---|
| `from` | in | jid |
| `id` | both | stanzaId |
| `t` | both | time |
| `to` | both | jid |
| `type` | both | enum?: `delivery`\|`inactive`\|`peer_msg`\|`played`\|`played-self`\|`read`\|`read-self`\|`sender`\|`server-error`\|`view` |
| `class` | both | enum?: `call`\|`message`\|`notification`\|`receipt`\|`status` |
| `participant` | both | userJid? |
| `recipient` | both | userJid? |
| `is_lid` | in | bool? |
| `offline` | in | int? |
| `server_id` | out | int |
| `sts` | out | string? |
| `client_thread_id` | out | string? |
| `conversation_thread_id` | out | string? |
| `privacy_token` | out | literal `"false"` |
| `participant_pn` | in | userJid? |
| `participant_username` | in | string? |
| `peer_participant_pn` | both | userJid? |
| `category` | both | string |

### 3.4 `call` — merged node, Web side

`found in`, flagged by the extractor as best-effort. Single merged node, handler `WAWebHandleVoipCall.handleCall`. Root attrs: `e` (time?), `from` (jid), `id` (stanzaId, both), `offline` (int?), `platform` (string?), `sender_lid` (lidUserJid?), `t` (time?), `to` (jid, both), `version` (int?), plus `call-creator` (jid), `call-id` (string), `caller_country_code`/`caller_pn` (optional), `group-jid` (optional jid), `notify` (optional).

24-way `__variants` child disjunction: `offer`, `offer_receipt`, `accept`, `reject`, `terminate`, `transport`, `offer_ack`, `offer_nack`, `relay_latency`, `relay_election`, `interruption`, `mute`, `preaccept`, `accept_receipt`, `video_state`, `notify`, `group_info`, `enc_rekey`, `peer_state`, `video_state_ack`, `flow_control`, `web_client`, `accept_ack`, `group_update`, `offer_notice`.

This is the Web-side view of the same wire surface the Android topic documents as the `<call>` stanza — see §5 and §8 for the cross-reference; the two schemas are independently derived and not merged into one claim.

---

## 4. WhatsApp Android — `xmlns` namespace catalog

`found in`, static analysis of WhatsApp Android `2.26.20.8` APK sources ("WhatsApp 2.26.20.8 APK sources", the source's own stated boundary). No claim in this section is `tested on`.

### 4.1 Namespace overview

| Namespace (`xmlns`) | Used for | Detail |
|---|---|---|
| `w:g2` | Groups v2, Communities, AI Groups | Covered in Groups/Communities topic, not here |
| `w:mex` | MEX social features (GraphQL-over-WS) | Covered in `mex-graphql` topic (Web-side counterpart) |
| `usync` | Bulk user-data queries | Covered in USync topic |
| `w:interop` | DMA interoperability (BirdyChat, Haiket) | Covered in `interop` topic |
| `status` | Status privacy | §4.2 |
| `w:pay` | Payments UPI / India | §4.3 |
| `w:stats` | WAM statistics reporting | §4.4 |
| `encrypt` | Signal pre-key fetch/exchange | §4.5 |
| `privatestats` | Privacy-preserving credential exchange | Covered in `ban-system` topic (adjacent) |
| `tos` | Terms of Service / CTWA consent | §4.6 |
| `fb:thrift_iq` | Legacy bug reporting | §4.7 |
| `w:sync:app:state` | SyncD app-state sync | §4.8 |
| `md` | Companion-device (multi-device) registration | §4.9 |

### 4.2 Status privacy (`xmlns="status"`)

`found in`. IQ stanzas with a `<privacy>` body. All other privacy settings are MEX-based (§4.10).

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

`statusDistribution` internal enum (`found in`):

| Value | `type` attr |
|---|---|
| 0 | `contacts` |
| 1 | `whitelist` |
| 2 | `blacklist` |
| 4 | `null` (all) |

Custom-list `<list type="customlist">` fields (`found in`): `id` (UUID), `listname`, `emoji`, `deleted="true"`, `selected="true"`, `<user jid="..."/>` children.

**Timeout:** 32 s; retry gated by feature flag **3843** (`found in` — flag ID/function; served value is server-controlled, `unknown`). (2.27.2.2: the 32 s timeout is re-confirmed, `found` — `SendStatusPrivacyListJob` passes const `0x7d00`; the flag-3843 gating site was not located in that job class, so the flag link is `inferred` for 2.27.2.2. `<list type="customlist">`, `listname`, `emoji`, `isDeleted` fields still present; exact wire attribute names and the 0/1/2/4 enum not re-read.)

### 4.3 Payments UPI (`xmlns="w:pay"`)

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

`provider-type` / `account-type` values: `CREDIT`, `CREDIT_LINE`, `CURRENT`, `DEFAULT`. Other payment operations (PIX Brazil, mandate management, payment keys) go through HTTPS GraphQL, not this namespace (out of scope here, per source; `inferred`). (2.27.2.2: `w:pay` also carries a `type="set"` `upi-batch` IQ (action, version `"2"`, provider-type, include-banks, popular-banks, account-type; `IPS`, `found`; full tree `unknown`), and `IndiaUpiGetBankListGraphqlManager` has a GraphQL bank-list path using `upi-get-banks`. `upi-batch` already exists in 2.25.20.83, so it is not new in 2.27.2.2. The `get` request builder and `upi-get-banks` response parser are still present.)

### 4.4 WAM statistics (`xmlns="w:stats"`)

`found in`. Sent from `JniBridge.java` (case `w:stats`):

```
→ IQ xmlns="w:stats" type="set"
    <wam>{binary_metrics_payload}</wam>
← IQ type="result"
```

Handled natively by `libwhatsapp.so` (changed in 2.27.2.2: no `libwa.so` ships; `libwhatsapp.so` contains the `com/whatsapp/wamsys/JniBridge` class-name string, native hosting `inferred`), no application-level involvement, per source description. (2.27.2.2: `JniBridge` still builds the `w:stats` `type="set"` IQ, `found`.) `<wam>` payload is a binary protobuf telemetry blob (field layout: **unknown** here). Adjacent Web-side coverage: `wam-analytics` topic.

### 4.5 Encryption key exchange (`xmlns="encrypt"`)

`found in`. Device registration / key refresh — upload and fetch Signal pre-keys.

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

### 4.6 Terms of Service / CTWA disclosure (`xmlns="tos"`)

`found in`. CTWA (Click-To-WhatsApp Ad) consumer-consent disclosure:

```
→ IQ xmlns="tos" type="set" smax_id="130"
    <ctwa_consumer_consent version="{version}" value="true" timestamp="{unix_ts}"/>
← IQ type="result"
```

(2.27.2.2, `found`: `ConsumerCtwaDisclosureProtocolHelper` builds this IQ with `smax_id="130"`, `value="true"`, `version="1"` as a literal in this build. `DisclosureResultSendJob` builds the `<trackable id result>` set to `s.whatsapp.net` and also has a MEX `TosSetResult` path; the `105`/`160` values below were not re-read, `unknown`.)

Also interop ToS acceptance during init (shared `<trackable>` id/result pair documented in the `interop` topic's init flow):

```
→ SET xmlns="tos" <trackable id="20240306" result="105"/>   (TOS shown)
→ SET xmlns="tos" <trackable id="20240306" result="160"/>   (TOS accepted)
```

### 4.7 Bug reporting (`xmlns="fb:thrift_iq"`)

`found in` (2.26.20.8). Legacy bug-report submission (tag `105`). (changed in 2.27.2.2: the tag-105 `type="set"` builder was not located, so the tree below is `unknown` for 2.27.2.2; absence of a builder is not proof it is gone. The `xmlns="fb:thrift_iq"` builders found are all `type="get"`: `GetCTWAContextIQ` (`smax_id` `"4"`; `account_number`/`code`/`expected_source_url`/`support_icebreakers`), a `smax_id` `"91"` builder, and a `DeepLinkActivity` `verify_link` request; `found`. The Business build also has the literal.)

```
→ IQ xmlns="fb:thrift_iq" type="set" tag="105"
    {thrift-encoded bug report payload}
← IQ type="result"
```

A modern path exists via MEX mutation `RequestPeerLogsUploadForBugMutation` (out of scope here; `mex-graphql` topic; literal still present in 2.27.2.2 in `ReportBugProtocolHelper`, `found`).

### 4.8 SyncD — app-state sync (`xmlns="w:sync:app:state"`)

`found in`. Synchronizes chats/contacts/settings between multi-device instances over peer messages (not IQ directly) — encrypted protobuf payloads between companion devices.

Peer-message types (Signal-encrypted, between devices):

| Type string | Meaning |
|---|---|
| `syncd-key-share` | Share syncd encryption key with a new device |
| `syncd-key-request` | Request syncd key from the primary device |
| `syncd-fatal-exception-notification` | Notify primary of a fatal syncd error |
| `companion_syncd_snapshot_fatal_recovery` | Recovery from snapshot corruption |

Collection names (app-state categories):

| Collection | What it syncs |
|---|---|
| `critical_block` | Chat mutes, pin, archive (critical) |
| `regular_high` | Messages, media |
| `regular_low` | Less critical state |
| `regular`, `critical_unblock_low` | Present in the collection enum (2.27.2.2); roles `unknown` |

(changed in 2.26.49.6/2.27.2.2: the former `default` and `md_msg_hist` rows are not collection literals (0 hits for `md_msg_hist` in 2.27.2.2 smali) and were dropped. Enum `smali_classes13/X/P92` (`A00()` = ordinal+1): `regular`=1, `regular_low`=2, `regular_high`=3, `critical_block`=4, `critical_unblock_low`=5; `X/P9K` is a set of the same five names; `found`. What the ints are used for on the wire is `unknown`; the "What it syncs" descriptions above are the source's and `inferred`.)

Dirty-sync trigger:

```
← IQ/notification  <ib><dirty type="account" t="{ts}"/></ib>
→ IQ xmlns="w:sync:app:state" type="set"
    {collection patches}
← IQ type="result"
```

See also the `appstate-sync` topic (adjacent, same subsystem).

### 4.9 Companion-device pairing (`xmlns="md"`)

`found in`. The Web-side counterpart is the `CompanionHello` IQ operation on `xmlns="md"`, §2.3; this is the Android-side view.

QR-code → companion-link flow:

1. Primary generates a QR code (ref + public key + identity key).
2. Companion scans, sends `<iq xmlns="md">` registration.
3. Server confirms the device is linked.
4. Primary sends history sync to the companion via `syncd-key-share`.

Peer-message delivery (`<message type="peer">`):

```xml
<message to="{primary_jid}" type="peer">
  <enc v="2" type="pkmsg">{encrypted_protobuf}</enc>
</message>
```

Protobuf `SyncActionMessage` carries the app-state mutation (field layout: **unknown** here).

### 4.10 Privacy settings (namespace split)

`found in`. Status privacy is `xmlns="status"` (§4.2). All other privacy settings are MEX queries (`mex-graphql` topic), surfaced via `MexPrivacySettingsHandler`:

(changed in 2.26.49.6, re-checked in 2.27.2.2: the first column is the string literal in the 17-entry list in `MexPrivacySettingsHandler`; that it is the exact wire value is `inferred` (list consumer not traced). The earlier long names `LAST_SEEN`, `PROFILE_PHOTO`, `READ_RECEIPTS`, `GROUPS`, `CALLS` are not what the APK carries, and `STATUS`, `SCREENSHOT`, `LIVE_LOCATION` are not literals in the handler (whether other code carries them: `unknown`).)

| Wire string | What it controls (source's description; `inferred` from name) |
|---|---|
| `LAST` | Who sees your last seen |
| `ONLINE` | Who sees when you're online |
| `PROFILE` | Who sees your profile picture |
| `ABOUT` | Who sees your About text |
| `READRECEIPTS` | Read-receipt visibility |
| `GROUPADD` | Who can add you to groups |
| `CALLADD` | Who can call you |
| `STICKERS`, `PIX`, `DEFENSE`, `CHANNELVIEW`, `CHANNELCREATION` | Present as literals; semantics `unknown` |
| `MESSAGES` | Who can message you |
| `LINKED_PROFILES` | FB/IG profile-linking visibility |
| `COVER_PHOTO` | Cover-photo visibility |
| `GROUPCREATION` | Who can create groups with you |
| `DEPENDENT_ACCOUNT_MESSAGES` | Messages in managed accounts |

---

## 5. Android — `<call>` VoIP stanza protocol

`found in`. Calls use a custom `<call>` stanza (**not** an IQ), nodes built via `VoipStanzaChildNode`, sent as a `<message>` to the recipient's JID or to `@call`. Android-side view of the same surface §3.4 documents Web-side.

### 5.1 Child tags

| Tag | Direction | Description |
|---|---|---|
| `offer` | outgoing | Initiate a call |
| `accept` | outgoing | Accept an incoming call |
| `reject` | outgoing | Decline an incoming call |
| `terminate` | both | End a call |
| `video` | both | Video-call metadata |
| `enc_rekey` | both | Re-encrypt call key (for reconnects) |
| `lobby` | both | Call lobby (group calls) |
| `link_join` | outgoing | Join via call link |
| `link_query` | outgoing | Query call-link info |
| `link_create` | outgoing | Create a call link |

### 5.2 `offer` node tree

`found in`, kept complete:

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

### 5.3 `<enc>` fields

| Field | Value | Meaning |
|---|---|---|
| `v` | `"2"` | Signal protocol version |
| `type` | `"pkmsg"` | PreKey message (first message) |
| `type` | `"msg"` | Normal message (subsequent) |
| data | binary | Encrypted call session key (protobuf `CallMessage`, field layout **unknown** here) |

### 5.4 `terminate` / `enc_rekey` behavior

`found in` (control-flow branch read from client):

- Call active (`CallState.ACTIVE`) or connected → `terminate` sent **with retry**.
- Bot call, or lonely-connected state → `terminate` sent **without retry**.
- `preSendTerminate()` cleans up pending offer stanzas first.
- `enc_rekey`: mechanism `found in`; "for reconnects" purpose is the source's own reading (**inferred**, not independently re-derived here). Sent when a device reconnects mid-call — new encrypted E2E key to the reconnected device specifically. `<enc>` node includes a retry counter, range **0–4** (`inferred` for 2.27.2.2: the value is the byte-parsed `count` attribute in `VoipUtilV2/getRetryCount` ("invalid retry count!"); no 0–4 bound was seen there). (2.27.2.2, `found`: the `terminate` retry/no-retry branch on `CallState.ACTIVE`/`CONNECTED_LONELY`/`isBotCall` and `preSendTerminate` are still in `OutgoingSignalingHandler`; tags `enc_rekey`, `lobby`, `link_join`, `link_query`, `link_create` still present, directions not re-verified.)

### 5.5 Bot calls (AI Group calls)

`found in`. When `callInfo.isBotCall == true`, the offer payload carries extra fields: `adType` (external ad-reply type), `callEntryPoint` (gated by feature flag **24935**; re-confirmed 2.27.2.2: `OutgoingSignalingHandler` tests `0x6167`, `found`, served value `unknown`), `nativeFlowCallButtonPayload`, `deeplinkPayload`.

---

## 6. Android protocol infrastructure

`found in`.

### 6.1 `VoipStanzaChildNode`

Calling subsystem uses its own node type instead of the standard binary-stanza node (`C12140br`):

```java
VoipStanzaChildNode node = new VoipStanzaChildNode.Builder("enc")
    .addAttribute("v", "2")
    .addAttribute("type", "pkmsg")
    .setData(encryptedBytes)
    .build()
```

`VoipStanzaChildNode.fromProtocolTreeNode(C12140br)` converts between the two node formats. (`C12140br` is the `2.26.20.8` id, not re-resolved in 2.27.2.2. `VoipStanzaChildNode` + `$Builder` and `ProtocolJniHelper` (`createProtocolTreeNode`/`getAttributes`/`getChildren`/`getData`) still exist in 2.27.2.2, `found`.)

### 6.2 `ProtocolJniHelper`

JNI bridge for native protocol-tree manipulation; used by the native calling stack (`libwhatsapp.so`, `inferred`; changed in 2.27.2.2: the old name `libwa.so` is not shipped) to build IQ stanzas from C++ before handing them to the Java/Kotlin layer.

---

## 7. Android namespace inventory — version deltas

`found in` (static `const-string`/`const-string/jumbo` `xmlns` literal extraction over smali). Node trees in §4–§5 remain `2.26.20.8`-scoped; this section tracks only the namespace-literal surface across later builds.

### 7.1 Prefixed (`w:`/`urn:xmpp:`/`fb:`) namespace set — stable at 30 across `2.26.37.6` → `2.26.38.10` → `2.26.41.6`; 29 from `2.26.49.6`/`2.27.2.2` (see §7.5)

`fb:graphql`, `fb:multiway`, `fb:thrift_iq`, `fb:update`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:account`, `urn:xmpp:whatsapp:dirty`, `urn:xmpp:whatsapp:push`, `w:account_defence`, `w:auth:backup:token`, `w:auth:key`, `w:b`, `w:biz`, `w:biz:catalog`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report`, `w:comms`, `w:comms:chat`, `w:g2`, `w:gp2`, `w:interop`, `w:m`, `w:mex`, `w:p`, `w:pay`, `w:profile:picture`, `w:qr`, `w:stats`, `w:sync:app:state`.

No prefixed namespace added or removed across any of the three re-checks (list below is the 30-entry `2.26.41.6` set; `w:biz:p2b_report` is no longer a literal in `2.27.2.2`, §7.5) (`2.26.37.6`→`2.26.38.10`: none added, none removed; `2.26.38.10`→`2.26.41.6`: none added, none removed).

### 7.2 Delta vs. the `2.26.20.8` baseline table

| | Namespaces |
|---|---|
| New/previously-unlisted, present `2.26.37.6`→`2.26.41.6` | `fb:graphql`, `fb:multiway`, `fb:update`, `urn:xmpp:whatsapp:dirty`, `w:account_defence`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report`, `w:gp2`, `w:m`, `w:p`, `w:profile:picture` |
| Listed `2.26.20.8`, absent as literal `2.26.37.6`→`2.26.41.6` | `w:biz:merchant_info`, `w:web` |

Caveats on both rows (`found in` / explicit source caution, **not** upgraded to fact):

- "New" entries may have existed in `2.26.20.8` and simply not been enumerated in that snapshot's table — recorded as "observed", not "proven added".
- Literal absence is consistent with removal but does not prove the subsystem is gone (a namespace can be built by string concatenation) — cause is **unknown**, never asserted as removal.
- Bare-word namespaces (`status`, `encrypt`, `usync`, `md`, `passkey`, `notification`, `receipt`, …) verified still present as literals at every re-check; their hit counts are dominated by unrelated string reuse of the same tokens, so presence (not multiplicity) is what's recorded.

### 7.3 Business variant

`w:biz_utils` is Business-only, observed in the `2.26.37.6` Business build (`WA-Business_2.26.39.3`, a different exact build than the consumer `2.26.38.10`/`2.26.41.6` builds). Whether it still ships at Business-build `2.26.38.10` or `2.26.41.6` exactly is **unknown** (2.27.2.2: present in 1 smali file of the Business `2.27.2.2` build and absent in the consumer build, `found`) — no `com.whatsapp.w4b` package at those exact versions was available locally to check. At `2.26.41.6`, `w:biz_utils` is confirmed absent (0 hits) in the **consumer** smali, as expected for a Business-only namespace — this does not speak to the Business build itself.

### 7.4 Method notes (`found in`)

Extraction: `grep`/`const-string` scan across all `smali*` dirs for the build (`2.26.38.10`: `smali`..`smali_classes12`; `2.26.41.6`: `smali`..`smali_classes13` — one more dex dir than `2.26.38.10`, fully swept). Narrow-class (`[A-Za-z0-9:_]`) and widened-class (`[A-Za-z0-9:._-]`) passes both yielded the same 30-namespace prefixed set at every build — no literal lost to character-class choice. Namespaces built by dynamic string concatenation are out of scope for literal extraction (**unknown** by construction, not asserted absent).

### 7.5 2.27.2.2 re-check (consumer `2.27.2.2`, Business spot-check)

`found in` (`const-string`/`const-string/jumbo` scan over all consumer smali dirs; spot checks, not a full re-analysis).

| Item | 2.27.2.2 result |
|---|---|
| Prefixed namespace literal set | **29** (changed: 30 → 29). Same as `2.26.49.6` |
| Dropped vs. §7.1 list | `w:biz:p2b_report` (0 hits; cause `unknown`, dynamic construction not excluded) |
| Added vs. §7.1 list | none |
| Still absent as literal | `w:biz:merchant_info`, `w:web` (0 hits) |
| Business-only | `w:biz_utils`: 0 hits consumer, present in Business build |
| Bare namespaces / consent strings | `status`, `encrypt`, `usync`, `md`, `tos`, `privatestats`, `ctwa_consumer_consent`, `trackable`/`20240306` still present as literals (names only) |

Web-derived vocabulary (§2–§3) checked for string presence only on Android; the Web schemas themselves (194 ops, 15 root tags, 29 notification variants, trees, counts) can be neither confirmed nor refuted from the APK (`unknown`). Present as smali literals (`found`): `link_code_companion_reg`, `companion_hello`, `link_code_pairing_wrapped_companion_ephemeral_pub`, `companion_server_auth_key_pub`, notification types `account_sync`/`companion_reg_refresh`/`digital_commerce_subscription`/`disappearing_mode`/`mediaretry`/`privacy_token`/`psa`/`server_sync`, receipt vocabulary (`played-self`, `read-self`, `peer_msg`, `server-error`, `inactive`, `enc_rekey_retry`, `participant_pn`, `participant_username`, `is_lid`), call attrs (`call-creator`, `call-id`, `caller_country_code`, `caller_pn`, `sender_lid`) and children `offer_notice`/`group_update`/`preaccept`, newsletter `live_updates` tags, `w:g2` `add_request`/`phash`, stream tags. The call children `accept_ack`, `flow_control`, `offer_nack`, `relay_election`, `relay_latency`, `video_state_ack` are not in smali but are strings in native libs (`libwhatsapp.so`, plus `libwhatsappmerged.so` for `flow_control`, `librust.so` for `relay_latency`; presence only). No hits anywhere for `w:growth`, `peer_participant_pn`, `web_client`: plausibly Web-only, `inferred` (a dynamically built string cannot be excluded).

---

## 8. Cross-platform relation (Web vs. Android)

This topic in this repository is the Web-sourced half of a documented Web/Android pair: the Android `xmpp-namespaces-android` evidence states explicitly that it is "the Android/APK-sourced counterpart" to this Web-sourced catalog — same conceptual wire protocol (binary XMPP stanzas over a Noise tunnel), captured from two different client codebases by two different pipelines. Points of direct overlap:

| Surface | Web (§3.4) | Android (§5) |
|---|---|---|
| Call signaling root | `call` server-push node, 24-way `__variants` | `<call>` stanza, 10 documented child tags |
| Shared signaling steps | `offer`, `accept`, `reject`, `terminate`, `enc_rekey`, group-call metadata | `offer`, `accept`, `reject`, `terminate`, `enc_rekey`, `lobby`/group calls |
| Companion pairing | `CompanionHello` IQ op, `xmlns="md"` (§2.3) | QR→`<iq xmlns="md">` registration flow (§4.9) |

The two schemas are **independently derived, not cross-validated against each other** — this report does not assert they are byte-identical, only that they document the same subsystem from two angles. Beyond `call` and `md`, the extent of 1:1 overlap between the Web operation corpus (§2) and the Android namespace catalog (§4) is **unknown** — no systematic cross-walk between the two corpora exists in the research archive evidence.

---

## 9. Practical implication (own inference, not a source claim)

**This section is the research archive source's own assessment, carried through as-is — not independently re-derived in this report.** `baron-baileys-v2` (a client implementation project, paused as of 2026-11-01 per repo convention) hand-implements XMPP-style binary node encode/decode and has relied on ad-hoc capture dumps for spot cross-checks of stanza shape. The research archive source's own view is that `wa-spec`'s `index.json`/`index.d.ts` (§2–§3's origin) is a materially better fit for that need — systematic, versioned, per-attribute typed including resolved enum sets, refreshed daily — while noting it **cannot** replace live capture: cardinality/optionality are inferred from parser control flow, not from a sampled value distribution of real traffic. This is WhatsApp Web's stanza set specifically; overlap with Android's wire vocabulary (§8) is *expected*, not independently verified, since both speak the same Noise-tunneled binary-XMPP protocol to the same multi-device backend.

---

## 10. Unresolved Android namespaces

`found in` as `xmlns` string constants present in `2.26.20.8` sources but not fully analyzed by the source. "Likely purpose" is the source's own labeling (**inferred**); request/response shapes are **unknown**.

| Namespace | Likely purpose (unverified, inferred) |
|---|---|
| `w:auth:backup:token` | Auth backup-token exchange |
| `w:auth:key` | Auth key operations |
| `w:b` | Internal |
| `w:comms` | Communications |
| `w:comms:chat` | Chat-blocking toggle (`getChatBlockingStatus`, `updateChatBlockingStatus`) |
| `w:biz` | Business features |
| `w:biz:catalog` | Business catalog |
| `w:biz:merchant_info` | Merchant info |
| `w:qr` | QR-code operations (separate from MEX `qrCodeScan`) |
| `urn:xmpp:whatsapp:account` | Account operations |
| `urn:xmpp:whatsapp:push` | Push-notification tokens |
| `urn:xmpp:ping` | XMPP keepalive ping |

All 12 are still present as literals at `2.26.41.6` (§7.1); none have been further resolved since the `2.26.20.8` snapshot. (changed in 2.27.2.2: 11 of 12 remain literals; `w:biz:merchant_info` is absent (0 hits, §7.5), cause `unknown`.)

---

## 11. Unknowns

Evidence tiers per each research archive topic's own `found`/`tested`/`inferred`/`unknown` contract (`IMPORTANT.md`). Nothing in this report is `tested on` — both source topics are static-only.

**Found (directly read from source, strongest tier here):**
- Web: full §2–§3 structural corpus — 194 IQ operations, 15 server-push root tags, all transcribed node trees, attrs, enum value lists, variant names.
- Android: all §4–§6 namespace node trees (`2.26.20.8`; only the items tagged 2.27.2.2 were re-read), call-stanza tags/fields, protocol infrastructure class names, feature-flag IDs (**3843**, **24935**), and the §7 namespace-literal inventory across 5 builds (through `2.27.2.2`).

**Inferred (the research archive's or this report's own reading, not a literal source statement):**
- `enc_rekey`'s "for reconnects" purpose (§5.4) — mechanism is found, purpose is the Android source's own reading; the retry range 0–4 and the flag-3843 link (§4.2) are also `inferred` for 2.27.2.2; the SyncD collection descriptions (§4.8), MEX privacy wire-value claim (§4.10) and the native hosting by `libwhatsapp.so` (§4.4, §6.2) are `inferred`.
- §10's "likely purpose" column for unresolved namespaces — the source's own labeling, not derived from a parsed node tree.
- §8's cross-platform overlap claim and §9's whole practical-implication section — explicitly the research archive's own assessment, not a `wa-spec`/Android-source claim.
- "New, or previously unlisted" namespace entries in §7.2 — may be pre-existing and merely unenumerated earlier; recorded as "observed", not "proven new".

**Unknown (absent evidence, not assumed false or true):**
- Full `Success` response tree for `GetGroupInfo` (§2.4) — present in source `index.json`, not transcribed in the research archive file.
- Binary protobuf field layouts for `<wam>` (§4.4), `CallMessage` (§5.3), and `SyncActionMessage` (§4.9) — payload existence is found, internal field numbers are not in research archive evidence.
- Served (vs. defined) value of feature flags **3843** and **24935** — server-controlled, not observable statically. The flag-3843 gating site was not located in 2.27.2.2 (§4.2).
- The `fb:thrift_iq` `type="set"` tag-`105` bug-report IQ in 2.27.2.2 (§4.7), the `upi-batch` tree (§4.3), and the wire use of the SyncD collection ints (§4.8).
- WhatsApp Business namespace/node-tree parity at exact builds `2.26.38.10` and `2.26.41.6` — no Business APK at those exact versions was available to the research archive's extraction passes (§7.3). Business `2.27.2.2` was only spot-checked (`w:biz_utils`, `fb:thrift_iq` literal).
- Whether literal-absent namespaces (`w:biz:merchant_info`, `w:web`, and since `2.26.49.6` `w:biz:p2b_report`) are actually removed vs. built dynamically (string concatenation) — cause of absence is explicitly `unknown` in every re-check (§7.2).
- Systematic 1:1 mapping between the Web Smax RPC corpus (§2) and the Android namespace catalog (§4) beyond `call`/`md` — no cross-walk exists in research archive evidence (§8).
- Whether the WhatsApp Web `wa-xml` enum value sets (§2–§3) are complete catalogs or floors — source explicitly states only observed-comparison values are captured, so a resolved `enumValues` list is a floor, not a guaranteed-complete set.
