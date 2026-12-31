# WhatsApp Message Stanza Extensions — Full RE Report
**Version:** 2.26.35.8 | **Date:** 2026-12-03
**Scope:** caller-facing `additionalAttributes`/`additionalNodes` surface on `<message>` stanzas, top-level attribute catalog, direct-child-node catalog (`biz`, `meta`, `bot`, `hsm`, `reporting`, encryption/delivery nodes), 34-handler static inventory, companion-support allowlist, Baileys-fork relay helpers, cross-version vocabulary stability through 2.26.47.6

---

## 1. Overview

Baileys exposes two low-level escape hatches on `relayMessage`: `additionalAttributes` extends the outer `<message>` element's attribute set, and `additionalNodes` appends direct child nodes beside the encrypted message content (`enc`, `participants`, etc.). Both are transport metadata. Neither is a second message body, and neither is a general mechanism for inventing WhatsApp UI — the actual bubble/feature content still comes from the encrypted protobuf payload; stanza-level data only classifies, routes or authenticates it.

| Entity | What it is | Owner |
| --- | --- | --- |
| `additionalAttributes` | Extra key/value pairs merged onto `<message id to type ...>` | Caller (Baileys `relayMessage` option) |
| `additionalNodes` | Extra XML child elements appended after Baileys' own generated children | Caller (Baileys `relayMessage` option) |
| Android handler interface | `InterfaceC31216Dkn`, 34 implementing classes, each reading one attribute/node group off an incoming stanza | Android client (receive side) |
| Companion-support allowlist | Fixed set of accepted message `type`s and direct-child tag names | Android client (receive side) |

A caller-supplied attribute or node only has an effect if a matching Android handler reads it **and** the encrypted payload it accompanies agrees with the classification. A classifier with no matching payload, or a payload with no matching classifier, produces no content, a rejection, or an "unsupported message" state — never arbitrary rendered text.

---

## 2. Evidence basis and method

- **`found` in Android 2.26.35.8**: static JADX analysis of all 34 classes implementing the message-stanza handler interface `InterfaceC31216Dkn`, including methods recovered only via alternate decompiler modes (8 of the 34 classes had at least one method that did not decompile cleanly in the primary mode; their fields were corroborated from surrounding methods, linear bytecode, builders or downstream consumers — see §9).
- **`found` in local Baileys fork**: sender- and receiver-side code in a checked-out fork based on WhiskeySockets Baileys `7.0.0-rc13`.
- **`found` in public clients**: current WhiskeySockets Baileys and whatsmeow source, used as an independent protocol cross-check.
- **`tested on`**: scanner extraction and deterministic source-level reads only. No two-account send and no visual-rendering test was performed for this topic.
- **Cross-version re-verification**: the full 34-handler extraction is pinned to 2.26.35.8's obfuscated symbol set (`InterfaceC31216Dkn` plus fixed accessor method names) and does not survive ProGuard/R8 re-mapping across builds. Later passes (2.26.45.10, WA Business 2.26.45.7, 2.26.47.6) re-verified only the **string-literal vocabulary** — attribute and node names — by exhaustive `grep` over the decoded tree, not the handler/class graph itself. See §11 for what that re-verification found and what it left `unknown`.
- Unknown semantics remain unknown rather than guessed. In particular, Android's `edit` dispatcher accepts value `3`; no trustworthy meaning for it was recovered in any pass.

---

## 3. Stanza placement

```text
message [id, to, type, ...additionalAttributes]
    enc
    participants
    device-identity
    reporting
    tctoken or cstoken
    ...additionalNodes
```

The exact set of automatically generated children depends on chat type, retry state, encryption mode and server capabilities. A newsletter message is a special case: it carries `plaintext` and accepts additional attributes, but the inspected Baileys newsletter branch returns before the common `additionalNodes` append step, so caller-supplied nodes are silently dropped on that branch (fork-specific; see §10).

Caller-supplied attributes are merged **after** Baileys generates `id`, `to` and `type`. A caller can therefore accidentally override transport-critical values. Do not supply `id`, `to`, `from`, `t` or `type` through `additionalAttributes`; use the normal `relayMessage` parameters.

---

## 4. Effect classes

| Class | Meaning | Direct visible result |
| --- | --- | --- |
| Routing | Selects a device, identity namespace or retry destination | None |
| Encryption | Describes ciphertext or authenticates a device/token | None |
| Parser dispatch | Selects the decoder for the encrypted protobuf | None by itself |
| Association | Relates the payload to another message, thread, poll or event | Only if the payload and relation are valid |
| Presentation metadata | Adds trusted business, bot, status or newsletter context | Sometimes, after validation |
| Reporting | Integrity, abuse, quality or attribution metadata | None |
| Failure marker | Tells the receiver content is unavailable or bypassed | May produce a placeholder or rejection |

---

## 5. Top-level attributes

### 5.1 Transport and lifecycle

| Attribute | Producer or consumer | Meaning and observed effect | Caller guidance |
| --- | --- | --- | --- |
| `id` | Baileys and Android | Stanza identifier and association target | Reserved; use `messageId` |
| `to` | Baileys and server | Destination chat or retry device | Reserved |
| `from` | Server and receiving client | Source chat/account | Receive-side; do not forge |
| `type` | Baileys and Android | Broad stanza class: `text`, `media`, `reaction`, `poll`, `event` | Let Baileys derive it; `originalStanzaType` exists for a known retry |
| `t` | Server and receiving client | Server/message timestamp | Receive-side |
| `notify`, `display_name` | Server and receiving client | Sender display metadata | No message-body rendering; receive-side |
| `count` | Sender/receiver | Retry or delivery counter depending on envelope | Library-managed |
| `offline` | Android parser | Marks an offline envelope | Delivery bookkeeping, no direct UI |
| `dhash` | Android parser | Opaque delivery hash | No direct UI; server/client-managed |
| `expiration` | Baileys and Android | Ephemeral duration in seconds | Baileys adds it from group metadata |
| `eph_setting` | Android broadcast paths | Ephemeral setting attached to broadcast routing | Library-managed |
| `device_fanout` | Baileys | `false` on a targeted one-to-one retry | Retry control, no UI |
| `server_id` | Newsletter parser | Server-side newsletter identifier | Receive-side |
| `sts` | Android parser | Opaque stanza state/timestamp metadata | No direct renderer isolated |

---

### 5.2 Identity and addressing

| Attribute | Meaning | Receiving effect | Caller guidance |
| --- | --- | --- | --- |
| `addressing_mode` | Selects `lid` or `pn` addressing for a group/broadcast envelope | Controls which identifier is primary and which is stored as an alias | Let group metadata select it |
| `participant` | Primary sender or targeted participant | Becomes group participant or retry target | Use Baileys `participant` option for retries |
| `participant_pn`, `participant_lid`, `participant_username` | Alternate identity for the participant | Populates identity aliases such as `participantAlt` | Do not manually invent |
| `sender_pn`, `sender_lid`, `username` | Alternate sender identity | Resolves PN/LID/username migration | Receive-side or identity-store generated |
| `peer_recipient_pn`, `peer_recipient_lid`, `peer_recipient_username` | Alternate identity of the peer recipient | Resolves the other side of a one-to-one or per-device envelope | Library/server generated |
| `recipient` | Original logical destination during own-device fanout/retry | Preserves the chat destination when `to` is a device JID | Baileys adds it automatically |
| `recipient_pn`, `recipient_lid` | Alternate recipient identity in the inspected fork | Local Baileys decoder maps it to `remoteJidAlt`; whatsmeow uses the analogous `peer_recipient_pn`/`peer_recipient_lid` path | No Android 2.26.35.8 Java producer was proven; do not inject. **(changed in 2.26.49.6/2.27.2.2, `found`):** `recipient_pn` does have an Android producer, a conditional emit in `SendE2EMessageJob` next to `participant`/`recipient` (a second hit in `X/Eu7` only strips it from an attribute map); `recipient_lid` still has none (the lone `recipient_lid` literal is a GraphQL call input beside `trusted_contact_token`, not a stanza attribute) |
| `recipient_latest_lid` | Android identity parser | Supplies the newest known LID for migration | Identity-store/server generated |
| `category` | Message route category | `peer` selects the peer-message path; ordinary sends omit it | Only use through a proven peer-operation helper |
| `is_sender` | Android parser | Sender-direction marker | Receive-side/library-managed |

These fields affect identity resolution, decryption routing and database keys. They do **not** change how a message looks. A wrong alias can cause misattribution, duplicate chats, failed decryption or outright rejection.

---

### 5.3 Mutation and classification

| Attribute | Values found | Effect | Direct rendering |
| --- | --- | --- | --- |
| `edit` | empty/`0`, `1`, `2`, `3`, `7`, `8` | Selects the mutation handler (`C30299DLn`) | Depends on the associated protobuf; metadata alone does nothing |
| `verified_name` | Text | Legacy verified-name metadata | Only trusted after business validation |
| `verified_level` | Level token | Verification level accompanying verified-name data | May affect verified-business state, not arbitrary bubble text |

**(2.27.2.2, `found`):** the receiver's `edit` parser (`X/Eua`) reads the value with `parseInt` and branches on exactly `8`, `7`, `3`, `2`, `1`; anything else logs `EditInfoMessageStanzaParser/parseAttributes unrecognizededit`. An empty attribute means no edit; a distinct `0` branch was not seen, so the `0` listed above is the empty/none case, not a separate value (`inferred`).

The inspected Baileys sender emits `edit="1"` for edits, `2` for pins, `7` for own revoke and `8` for administrator delete. Android 2.26.35.8 accepts `3` but its meaning is **unresolved** (`unknown`) — it must not be assigned by analogy to any of the other five values.

---

## 6. Direct child nodes

### 6.1 Encryption and delivery nodes

| Node | Shape or producer | Effect | Rendering |
| --- | --- | --- | --- |
| `enc` | Baileys encryption layer | Carries ciphertext and encryption metadata | Decrypts into the real protobuf message |
| `participants` / `to` | Baileys device fanout | Per-device encrypted payloads and aliases | None |
| `device-identity` | Baileys signed device identity | Authenticates device material on first/retry sends | None; invalid data can fail processing |
| `registration` | Exactly four bytes in the Android parser (2.26.35.8) | Device registration material | None; malformed length is rejected. **(2.27.2.2, `inferred`):** `X/Eur` still reads `registration` and length-checks it, but the width constant was not resolved, so only the check, not the 4-byte width, is re-confirmed |
| `tctoken` | Stored server-issued bytes | Trusted-contact anti-abuse token | None |
| `cstoken` | Client HMAC fallback in the inspected fork | Cold-contact anti-abuse token | None |
| `padding` | Binary padding | Traffic/retry padding | None |
| `unavailable` | Empty marker, only accepted without `enc` | Signals unavailable content | May lead to an unavailable placeholder; `enc` plus `unavailable` is rejected |
| `bypassed` | Empty marker | Sets Android's bypass flag | No standalone renderer isolated |

`enc` attributes found across Android and Baileys include `v`, `type`, `count`, `mediatype`, `native_flow_name`, `duration`, `decrypt-fail`, `phash`, `state` and `session_type`. These describe the encrypted envelope and belong on `enc`, not in `additionalAttributes`.

---

### 6.2 Classification and parser-dispatch nodes

| Node | Meaning | Rendering consequence |
| --- | --- | --- |
| `biz` | Business/native-flow classifier and business metadata | Selects a decoder; the encrypted protobuf still supplies the actual buttons, list, product or text |
| `meta` | Association and feature metadata | Activates a matching poll, event, schedule, thread, status or application path |
| `bot` | Bot-message metadata | Can alter bot routing/edit state; no content by itself |
| `hsm` | Template category/tag classification | Influences template processing and policy, not message text |
| `automated` | Automation marker | Android records a flag; no separate UI renderer was found |
| `multicast` | Multicast marker | Android records multicast state; no separate UI |
| `url_text`, `url_number` | Empty URL classification markers | Android records flags; no independent link or preview is created |
| `rcat` | Opaque binary category data | Stored as encoded metadata; no renderer isolated |

---

### 6.3 Trust, reporting and presentation nodes

| Node | Shape | Effect |
| --- | --- | --- |
| `verified_name` | `v="1"` plus certificate bytes | Updates verified-business identity only when certificate/state validation succeeds |
| `reporting` | Nested `message`, reporting token and tag | Integrity/abuse reporting; no bubble UI |
| `plaintext` | Newsletter payload bytes | Newsletter message body; special non-E2EE transport branch |
| `votes`, `vote`, `reaction` | Newsletter-specific children | Newsletter vote/reaction handling |

Do not copy `verified_name`, `device-identity`, `registration`, `reporting`, `tctoken` or `cstoken` from another message. Their values are identity-, message- or account-bound.

---

## 7. `biz` node catalog

Android 2.26.35.8 recognizes these business shapes:

```text
biz [campaign_id, notification_cta, privacy_mode_ts, host_storage, actual_actors,
     native_flow_name, biz_bot]
    interactive [type=native_flow, v=1]
        native_flow [name]
    list [type=product_list]
    buttons
    quality_control [source_type, decision_id]
        decision_source [value]
```

| Payload family | Required classifier form | Effect |
| --- | --- | --- |
| Split payment | `biz native_flow_name="split_payment"` | Selects split-payment native-flow decoding |
| Product list | `biz/list type="product_list"` | Selects product-list decoding |
| Order details | `biz native_flow_name="order_details"` | Selects order-details decoding |
| Multi-product message | `biz/interactive type="native_flow" v="1"/native_flow name="mpm"` | Selects the MPM native-flow decoder |
| Generic native flow | Same nested `interactive` shape with the payload's real flow name | Validates and selects the matching decoder |

The flow name in the stanza must agree with the encrypted message. Adding a `quick_reply`, `mpm` or other `biz` node around unrelated protobuf data does not convert that data into an interactive message; Android's native-flow handler (`C30285DLz`) compares envelope and payload classification, and a mismatch can produce unsupported content or failed parsing.

Other `biz` fields are metadata rather than content:

- `campaign_id` (`C23919Agy`) associates a premium/business campaign.
- `notification_cta` (`C30280DKu`) selects a notification call-to-action classification.
- `privacy_mode_ts`, `host_storage`, `actual_actors` (`DL1`) describe business privacy/storage actors.
- `quality_control` (`C30290DLe`) supplies decision-analysis metadata with no direct bubble renderer.
- `biz_bot="1"` (`C76953au`), together with valid bot context, can trigger a bot-business education system message. It is not a generic way to show arbitrary text.

The local Baileys fork currently injects a `quick_reply` business node for broad wrapper/special message shapes and adds `buttons`, `buttons_response`, `interactive_response`, `list` or `list_response` classifier children. **This behavior was not found in current public Baileys and is fork-specific** — do not treat it as a universal WhatsApp requirement.

---

## 8. `meta` node catalog

| Shape | Values found | Purpose and effect |
| --- | --- | --- |
| `meta polltype="..."` | `creation`, `vote`, `edit`, `add_option` | Selects poll operation (`C30282DKw`); matching poll protobuf is mandatory |
| `meta event_type="..."` | `creation`, `edit` | Selects event operation (`C30281DKv`); matching event protobuf is mandatory |
| `meta appdata="..."` | `default`, `group_history`, `member_tag`, others may be server-defined | Routes an application-specific handler (`C30287DLb`) |
| `meta tag_reason="user_update" appdata="member_tag"` | Exact sender helper shape | Member-label update classification |
| `meta type="scheduled_message" st="seconds"/key rkid="id"` | Schedule and unschedule forms | Carries conditional-reveal scheduling metadata (`C30293DLh`); key/content must match the scheduled payload |
| `meta content_type="..."` | Server/client classification token | Stores content classification (`C30295DLj`); no body UI |
| `meta origin="..."` | `ctwa`, `group_status`, `general` | Records message provenance (`C76943at`) |
| `meta capi="true"` | Boolean | CAPI-origin marker (`C30286DLa`) |
| `meta target_id`, `target_sender_jid`, `target_chat_jid`, `from` | Message/chat identifiers | Bot/CoEx association and routing |
| `meta thread_msg_id`, `thread_msg_sender_jid` | Message identifiers | Thread/reply association metadata (`DLY`) |
| `meta is_status_mention="true"` | Boolean | Status mention classification (`DL2`) |
| `meta is_group_status_mention="true"` | Boolean | Group-status mention classification |
| `meta status_setting` | `denylist`, `allowlist`, `closefriends`, `contacts`, `customlist` | Status-audience classification (`DL4`) |
| `meta status_mentioned` | Boolean/token | Marks status mention state |
| `meta/mentioned_users/to jid="..."` | JID list | Status-mentioned recipients |
| `meta/mention_source/to jid="..."` | JID list | Status mention source |
| `meta sender_country_code`, `sender_account_kind` | Sender classification | Identity/telemetry metadata |
| `meta is_group_status`, `read` | Boolean/token | Group-status and read-state metadata |
| `meta tm_csat_exp_ts`, `tm_csat_cooldown` | Decimal seconds | Customer-satisfaction expiration/cooldown (`C30283DKx`) |
| `meta is_wamo_sub="true"`, `original_msg_t`, `msg_edit_t` | Newsletter metadata | Newsletter subscription/edit bookkeeping |
| `meta/admin_profile` | `id`, nested `name`, nested `picture` with `direct_path`/`id` | Newsletter administrator presentation metadata |
| `meta/paid_partnership`, `meta/ai_content` | Empty or server-defined metadata | Newsletter labels/classification |
| `meta message_association_type` | Association enum/token | Classifies relationship to another message |

The schedule node is not a plain timer switch: its reveal key, key identifier, encrypted `conditionalRevealMessage`, server reveal event and timestamps form one protocol. Use the fork's scheduled-message helper instead of manually attaching this node.

**`meta deprecated_lid_session` — removed (inline version tag, found in 2.26.35.8, confirmed removed by 2.26.45.10, found):** this legacy LID-session compatibility flag was present (`found`) at 2.26.35.8 and still present at 2.26.41.6. It was **not found** as an exact string literal in Android 2.26.45.10 or WA Business 2.26.45.7, confirmed by an exhaustive case-insensitive grep (including every plausible variant, `lid_session`/`lidsession`) across the entire decoded tree of both builds (`smali*/`, `res/`, `assets/`), with zero hits. The only near-matches are an unrelated protobuf field (`is_syncd_pure_lid_session`, `LX/L9G;`, field number 2) and regex false positives (`isValidSession` etc.). Re-confirmed again at 2.26.47.6 across two independent decode trees (apktool smali and a full jadx java source tree), ruling out a smali-specific false negative. **`found`**: the literal is absent from 2.26.45.10, 2.26.45.7 and 2.26.47.6. **`inferred`**: this is a genuine retirement of the transitional PN→LID migration-compatibility flag, not a rename — no concatenation-built successor candidate or renamed adjacent class was found in any pass. See §11 for the full cross-version trail.

---

## 9. `bot`, `hsm` and `reporting`

Current cross-client bot metadata includes `edit`, `edit_target_id` and `sender_timestamp_ms` on the `bot` child. Android additionally routes peer-category and WASA messages through specialized paths (`C30284DKy`) and can use `meta target_*` fields. These fields do not create Meta AI rendering without a valid bot payload and accepted bot identity.

`hsm` accepts these classifications in Android 2.26.35.8 (`C30289DLd`):

- `category`: `OTP`, `TRANSACTIONAL`, `NON_TRANSACTIONAL`, `OTHER`;
- `tag`: `AUTHENTICATION`, `UTILITY`, `MARKETING`.

`reporting` has this observed structure (read by `C30291DLf`; `C30298DLm` separately reads the `multicast` flag plus a second `reporting` surface):

```text
reporting
    message [id]
        reporting_token [v] <binary token>
        reporting_tag <binary tag>
```

The tag is required by the Android parser. Baileys derives reporting tokens from the real message secret and serialized message when applicable — handwritten placeholder bytes are not equivalent.

---

## 10. Handler inventory (2.26.35.8 static map)

34 classes implement `InterfaceC31216Dkn`. Obfuscated names are version-specific and are not protocol names; they are not expected to survive to other builds (confirmed in §11 — the interface itself could not be re-located at 2.26.45.10 or 2.26.47.6).

| Handler | Surface read | Observed role | Rendering conclusion |
| --- | --- | --- | --- |
| `C23918Agx` | `enc duration` | Live-location duration/termination | Affects live-location state after decryption, not a stanza-only UI |
| `C23919Agy` | `biz campaign_id` | Premium/business campaign association | No direct renderer found |
| `C23920Agz` | top-level `verified_name`, `verified_level`; `verified_name v` certificate | Verified-business identity processing | Can affect trusted business presentation only after validation |
| `C23925Ah4` | newsletter `server_id`, `edit`, `plaintext`, votes/reaction and newsletter `meta` | Newsletter message, edit and administrator metadata | Can affect newsletter body and labels; special transport path |
| `C30280DKu` | `biz notification_cta` | Notification CTA classification | CTA behavior requires matching payload/context |
| `C30281DKv` | `meta event_type` | Event operation classifier | Matching event protobuf required |
| `C30282DKw` | `meta polltype` | Poll creation/vote/edit/add-option classifier | Matching poll protobuf required; invalid vote envelope is rejected |
| `C30283DKx` | `meta tm_csat_exp_ts`, `tm_csat_cooldown` | Customer-satisfaction expiration/cooldown | No message bubble UI |
| `C30284DKy` | `category=peer`; bot/CoEx target metadata; `enc type=msmsg` checks | Bot and peer-message routing | Bot rendering requires valid bot payload and identity |
| `C30285DKz` | `biz`, nested native-flow classifier, buttons/list and `hsm` | Native-flow/business decoder selection and consistency validation | Classifier alone creates no UI; mismatch can fail |
| `C30286DLa` | `meta capi` | CAPI-origin flag | No direct UI |
| `C30287DLb` | `meta appdata` | Application-specific classification | Depends on the matching application handler |
| `C30288DLc` | No parsed fields recovered | No-op handler in this build | None found |
| `C30289DLd` | `hsm category`, `tag` | Template policy/category classification | No body content |
| `C30290DLe` | `biz/quality_control` and `decision_source` | Quality/marketing decision metadata | No direct UI |
| `C30291DLf` | `reporting/message/reporting_token/reporting_tag` | Reporting token validation/storage | No direct UI |
| `C30292DLg` | message `type` and direct-child allowlist | Companion-support verification | Unknown child/type can become unsupported |
| `C30293DLh` | scheduled `meta type`, `st`, `key rkid` | Conditional-reveal schedule metadata | Works only with matching encrypted scheduled payload and server reveal |
| `C30294DLi` | `offline`, `dhash`, `bypassed`, `registration`, `device-identity` | Delivery, registration and device identity | No content UI; malformed registration is rejected |
| `C30295DLj` | `meta content_type` | Content classification | No direct UI isolated |
| `C30296DLk` | `unavailable` versus `enc` | Unavailable-content validation | May select placeholder; simultaneous `enc` and `unavailable` is invalid |
| `C30297DLl` | PN/LID/username identity attributes and sender metadata | Identity namespace and alias resolution | No UI; affects attribution, decryption and storage keys |
| `C30298DLm` | `multicast`, `reporting` | Multicast flag and reporting parser | No direct UI |
| `C30299DLn` | top-level `edit` | Mutation dispatch for values `0`, `1`, `2`, `3`, `7`, `8` | Payload-dependent; value `3` remains unresolved |
| `C76933as` | top-level `expiration` | Ephemeral expiration | Affects message lifetime |
| `C76943at` | `meta origin` | CTWA/group-status/general provenance | No standalone UI |
| `C76953au` | `biz biz_bot=1`, target chat | Business-bot education state | Can insert a bot-business education system message |
| `DL0` | broadcast `eph_setting`, `enc count`, per-recipient aliases | Broadcast device fanout | No direct UI |
| `DL1` | `biz privacy_mode_ts`, `host_storage`, `actual_actors` | Business privacy/storage actor metadata | No direct UI |
| `DL2` | status-mention flags | Status/group-status mention validation | Affects status mention behavior with a valid status payload |
| `DL3` | binary `rcat` | Opaque category storage | No renderer isolated |
| `DL4` | status audience, mentioned users and mention source | Status audience/mention routing | Can affect status visibility and mention semantics |
| `DLY` | thread message ID and sender JID | Thread association | Can group/associate a valid message in supporting surfaces |
| `DLZ` | `url_text`, `url_number` | URL classification flags | No link or preview is created without URL-bearing content |

### 10.1 Companion-support allowlist

The recovered verifier (`C30292DLg`) accepts message types `text`, `media`, `reaction`, `poll` and `event`, and direct children `enc`, `device-identity`, `verified_name`, `url_text`, `url_number`, `padding`, `biz`, `meta`, `automated`, `multicast`, `rcat`, `reporting`, `bot`, `hsm` and `registration`. `participants` and `unavailable` are processed in dedicated paths rather than this flat allowlist. Newsletter messages have their own `plaintext`, vote and reaction paths.

### 10.2 Decompiler limits

Eight handlers contain at least one method that did not decompile cleanly in the available JADX modes: `C23919Agy`, `C23925Ah4`, `C30283DKx`, `C30284DKy`, `C30289DLd`, `C30291DLf`, `C30292DLg` and `C30297DLl`. Their documented fields were corroborated by surrounding methods, linear bytecode output, builders or downstream consumers — no missing branch is presented here as proven absent.

---

## 11. Cross-version vocabulary stability (2.26.45.10, WA Business 2.26.45.7, 2.26.47.6, 2.26.49.6, 2.27.2.2)

**Inline version tag — 2.26.45.10/2.26.45.7/2.26.47.6, found/inferred/unknown mix.** The 34-handler extraction above is not re-derivable without re-running the extractor against a renamed symbol set, which needs a fuller jadx source tree than this topic's tooling permits in one pass. The following is a **vocabulary-only** re-verification: every attribute/node string literal in §5–§10 was grepped directly against the decoded smali tree (`grep -rl` over `smali*/`) for each later build.

| Build | Method | Result |
| --- | --- | --- |
| 2.26.45.10 | smali literal grep, every catalog term | All present (`found`), no removals except `deprecated_lid_session` (see §8) |
| 2.26.45.7 (WA Business) | Same exhaustive negative grep for `deprecated_lid_session` only | Absent, same as 2.26.45.10 (`found`) |
| 2.26.47.6 | Repeated smali grep + full jadx java source tree (first version where a full jadx tree was available) | All present (`found`), `deprecated_lid_session` absence re-confirmed in both trees (`found`) |
| 2.26.49.6 | smali `grep -rF`, consumer only | All checked terms present (`found`); `deprecated_lid_session`/`deprecated_lid` still absent; `recipient_pn` stanza producer located (see §5.2) |
| 2.27.2.2 (consumer; Business not consulted) | smali exact-literal `grep -rlF` plus reading the named parser/producer methods | Transport/identity attrs, `biz`, `meta`, `status_setting`, `hsm`, `reporting`, `bot` child (`edit_target_id`, `sender_timestamp_ms`), delivery markers all present (`found`); `deprecated_lid_session` and `deprecated_lid` absent (`found`, retirement reading stays `inferred`) |

Methodology note (`found`, caveat): running the same quoted-literal search against a jadx java tree alone gives false "not found" results for roughly half the catalog's terms (e.g. `target_sender_jid`, `thread_msg_id`, `biz_bot`, `padding`) — long or obfuscator-split string constants do not always reconstruct as a single quoted literal in decompiled Java the way they do in smali. The smali `grep -rl` method is the reliable one for literal-presence checks across these passes; jadx is better used for class/field context, which is how the `deprecated_lid_session` decoy (`is_syncd_pure_lid_session`, an unrelated protobuf sync-state field/pref key) was confirmed unrelated.

### 11.1 2.27.2.2 additions (consumer, static, nothing `tested`)

- **Parser class ids rotated again (`found`).** The stanza parsers now sit in `smali_classes8/X/`. Re-resolved by string handle, valid for this build only: `edit` parser `Eua` (log `unrecognizededit`), `hsm` reader `EuM` (category `OTP`/`TRANSACTIONAL`/`NON_TRANSACTIONAL`/`OTHER`, tag `AUTHENTICATION`/`UTILITY`/`MARKETING`, unchanged), native-flow `interactive`/`native_flow` reader `Eu5` (`type=native_flow`, `v`, `name`), `quality_control` `EuN`, `<enc>`+`<unavailable>` rejection `EuW` (log `Received <enc> and <unavailable> in same message stanza`), `notification_cta` `EtQ`, `tm_csat_exp_ts` `EtV`, `user_update` `Eo7`, `registration` `Eur`. The `C302xxDLx` names in §5-§10 are 2.26.35.8-only and were not mapped one-to-one onto these.
- **No stanza-level delta.** The proto delta nominally assigned to this topic, new top-level message `V7E` (Business twin `KOL`), is not a stanza payload: it is the local on-disk payload of scheduled status posts (`found` class and 7 fields: `content` `Message`, `audience` `StatusPrivacyAction`, `recipientLid`, `payloadVersion`, `statusMentions`, `pairedContent`, `linkPreviewFavicon`; role `inferred`). Persisted by `X/TS4` (`ScheduledStatusFileStore`), table `scheduled_status_send`; it is read and written only through that store and is never sent as-is. Its eventual wire post belongs to the status/broadcast path, not to this catalog. `V7E.recipientLid` is unrelated to the stanza attribute `recipient_lid`. No new stanza attribute or child-node literal is attributable to it (`inferred`).
- Proto changes elsewhere (37 changed classes in the 2.26.49.6 to 2.27.2.2 diff) were not mapped per class to poll/event/interactive payloads: `unknown`.

**`unknown` after all passes:**
- The exact current (post-2.26.35.8) name of `InterfaceC31216Dkn` and its 34 implementors — not re-located in 2.26.45.10, 2.26.47.6 or 2.27.2.2 (the literal `InterfaceC31216Dkn` has zero smali hits in 2.27.2.2); finding it needs the interface name first to scope a jadx decompile, a chicken-and-egg problem no pass resolved.
- Whether any *new* attribute/node vocabulary was introduced after 2.26.35.8 (still true at 2.27.2.2) — every re-verification pass checked only the existing catalog's terms for continued presence, not a fresh discovery scan for newly added literals.
- Whether `deprecated_lid_session`'s value now travels under a different mechanism entirely (e.g. a numeric enum code instead of a string key) rather than being dropped outright — no positive evidence for this alternative was found, but it was not ruled out either.

---

## 12. Automatic versus caller-supplied data

| Data | Normal owner |
| --- | --- |
| `id`, `to`, `type`, `participant`, `recipient`, `device_fanout` | Baileys relay/retry logic |
| `addressing_mode`, `expiration` | Group metadata and Baileys |
| `enc`, `participants`, `device-identity` | Baileys encryption/session layer |
| `reporting` | Baileys message-secret reporting helper |
| `tctoken`, `cstoken` | Auth-state token stores and token helper |
| PN/LID aliases | Identity mapping, sender/server and device fanout |
| `edit`, poll/event `meta` | High-level send/mutation helper |
| Business `biz` classifier | Message generator paired to its protobuf payload |
| Arbitrary `additionalAttributes` or `additionalNodes` | Caller, only for a documented missing high-level path |

The safest rule is to use a high-level Baileys method when one exists. Low-level extensions are appropriate only when the complete payload, classification and receiver contract have been traced together.

---

## 13. Baileys (local fork) implementation

The checked-out fork (based on WhiskeySockets Baileys `7.0.0-rc13`) exposes a guard plus a set of thin wrapper helpers around `relayMessage`. All reserved attribute names are rejected before the stanza is built, and every `additionalAttributes` value must be a string:

```js
const RESERVED_ATTRIBUTES = new Set([
    'id', 'to', 'from', 't', 'type', 'participant', 'participant_pn',
    'participant_lid', 'participant_username', 'sender_pn', 'sender_lid',
    'recipient', 'recipient_pn', 'recipient_lid', 'recipient_latest_lid',
    'peer_recipient_pn', 'peer_recipient_lid', 'peer_recipient_username',
    'addressing_mode', 'device_fanout'
])

const assertCallerAttributes = attributes => {
    for (const [name, value] of Object.entries(attributes || {})) {
        if (RESERVED_ATTRIBUTES.has(name)) {
            throw new TypeError(`Transport attribute is library-managed: ${name}`)
        }
        if (typeof value !== 'string') {
            throw new TypeError(`Stanza attribute must be a string: ${name}`)
        }
    }
}

const relayWithStanzaExtensions = async (
    snowi, jid, message,
    { messageId, additionalAttributes = {}, additionalNodes = [] } = {}
) => {
    assertCallerAttributes(additionalAttributes)
    return snowi.relayMessage(jid, message, { messageId, additionalAttributes, additionalNodes })
}
```

Typed wrapper helpers built on top of `relayWithStanzaExtensions` in the fork (`relayPollCreation`, `relayEventCreation`, `relayClassifiedMutation`, `relayNativeFlow`, `relayProductList`, `relaySplitPayment`, `relayOrderDetails`, `relayMultiProductMessage`, `relayThreadMessage`, `relayOriginClassifiedMessage`, `relayHsmClassifiedMessage`) each build exactly one of the classifier shapes from §7–§8 and validate enum-like arguments (`edit` code, `origin`, `hsm` category/tag) against the known value sets before calling through. Full source: `baileys-examples.js` in the research archive's `Protocols/message-stanza-extensions/` directory (fork-internal; not upstreamed to public Baileys).

### 13.1 Caller guidance / misuse

| Misuse | Consequence | Fix |
| --- | --- | --- |
| Pass `id`/`to`/`type`/`participant`/alias attrs through `additionalAttributes` | Rejected by `assertCallerAttributes` in the fork; on a client without this guard, silently overrides transport values | Use the normal `relayMessage` parameters |
| Attach a `biz` classifier without the matching protobuf payload | Decoder mismatch; unsupported content or failed parsing | Pair classifier and payload together, as the typed wrapper helpers do |
| Set `polltype`/`event_type`/`edit` with no mutation protobuf | No UI is created | Use the fork's typed helper, never a bare `additionalNodes` entry |
| Copy `device-identity`, `registration`, `reporting`, `tctoken`, `cstoken` or `verified_name` from another message | Identity-, message- or account-bound validation fails | Regenerate per-message/per-account; never reuse |
| Rely on `additionalNodes` on a newsletter relay in this fork | Nodes silently dropped (branch returns before the append step) | Treat newsletter sends as a separate code path, not with `additionalNodes` |
| Assign `edit="3"` by analogy to `1`/`2`/`7`/`8` | Unknown Android behavior — not reproduced from any known Baileys/whatsmeow sender | Do not send `edit="3"`; its meaning is unresolved |

---

## 14. Failure modes

| Symptom | Cause | Fix |
| --- | --- | --- |
| Acknowledgements/retries/associations break | Caller overrode `id`, `to` or `type` via `additionalAttributes` | Never set these; use `relayMessage`'s own parameters |
| Wrong identity namespace selected, duplicate or misattributed chat entries | Invented PN/LID alias attributes | Only use aliases the identity/server layer actually produced |
| Message parsed with the wrong decoder | `biz` flow name disagrees with the encrypted protobuf | Keep classifier and payload in sync (use the typed helper) |
| No UI appears despite a `meta`/`biz` classifier | `polltype`, `event_type` or `edit` sent without the required mutation protobuf | Supply the matching payload, not metadata alone |
| Send fails signature/secret/identity validation | Authenticated binary node (`device-identity`, `reporting`, token nodes) copied from another message | Regenerate the node for the current message/account |
| Message classified "unsupported" by companion-support logic | Unknown direct child or `type` outside the allowlist (§10.1) | Only use children/types in the recovered allowlist |
| Newsletter send has no caller nodes applied | Inspected Baileys newsletter branch returns before the common `additionalNodes` append step | Do not rely on `additionalNodes` for newsletter relays in this fork |

---

## 15. Key distinctions

- `additionalAttributes`/`additionalNodes` are **transport metadata**, not a second message body. The encrypted protobuf inside `enc` is always the actual content source; stanza-level data only classifies, routes or authenticates it.
- A `biz`/`meta`/`hsm` classifier without a matching payload is not equivalent to "the feature it names" — at best it is ignored, at worst it causes a decoder mismatch or an unsupported-message state.
- Caller-settable attributes (§5) are different in kind from receive-side-only attributes (`from`, `t`, `notify`, `display_name`, etc.) — the latter should never be set by a sender.
- The fork's `quick_reply`/button-classifier injection behavior (§7) is **fork-specific**, not found in current public Baileys or in Android's own classifier catalog as a generic mechanism — do not generalize it to other message types.
- Vocabulary stability (§11) is not the same claim as handler/class stability: the string literals surviving across builds says nothing about whether the same 34-class structure, or anything resembling it, still exists in later builds.

---

## 16. End-to-end flow

```text
[Caller]
  │  additionalAttributes, additionalNodes
  ▼
[Baileys relayWithStanzaExtensions]
  │  assertCallerAttributes() rejects reserved names / non-string values
  ▼
[Baileys relayMessage]
  │  generates id/to/type, encrypts payload into enc, builds participants/
  │  device-identity/reporting/token children, merges caller attrs + appends
  │  caller nodes (newsletter branch: appends before this step — caller nodes dropped)
  ▼
[<message> stanza on the wire]
  │
  ▼
[Android companion-support allowlist (C30292DLg)]
  │  type/child-name check — unknown child/type → unsupported
  ▼
[Per-attribute / per-node handler dispatch (34 classes)]
  │  each handler reads its own attribute/node group
  ▼
[Encrypted protobuf decryption + decoder selection]
  │  classifier must agree with payload shape
  ▼
[Effect: routing / identity / UI / rejection / placeholder]
```

---

## Unknowns

Evidence tiers follow the research archive's own `found`/`tested`/`inferred`/`unknown` contract (`IMPORTANT.md`). Nothing in this report is `tested on` beyond scanner extraction and deterministic source reads — no two-account send, no visual-rendering test, in any pass.

**Found (static JADX/smali analysis, strongest tier here):**
- The full §5–§10 attribute/node catalog and 34-handler map, scoped to Android 2.26.35.8.
- The companion-support allowlist and decompiler-limited handler list (§10.1–§10.2).
- Vocabulary presence (no removals beyond one) through 2.26.45.10, 2.26.45.7, 2.26.47.6, 2.26.49.6 and 2.27.2.2 consumer (§11).
- `deprecated_lid_session`'s absence from 2.26.45.10, 2.26.45.7, 2.26.47.6, 2.26.49.6 and 2.27.2.2 consumer (exhaustive grep; smali and jadx trees through 2.26.47.6).
- The fork's reserved-attribute guard and typed relay helpers (§13).

**Inferred (the research archive's own reading, not a literal source statement):**
- `deprecated_lid_session`'s absence being a genuine feature retirement rather than a rename or hiding technique (§8, §11) — based on an exhaustive negative search and the attribute's self-describing name, not a found migration commit or changelog entry.
- Rendering-conclusion columns throughout §10 ("no renderer isolated", "no direct UI") — these describe what was *not found* in the static analysis, not a proven negative from dynamic testing.

**Unknown (absent evidence, not assumed false or true):**
- The meaning of `edit="3"` (§5.3, §13.1) — accepted by the Android parser (re-confirmed 2.27.2.2), no trustworthy semantics recovered in any pass.
- The current (post-2.26.35.8) obfuscated name of `InterfaceC31216Dkn` and its 34 implementors (§10, §11) — not re-located at 2.26.45.10 or 2.26.47.6.
- Whether any attribute/node vocabulary was *added* after 2.26.35.8 — all re-verification passes checked only for continued presence of existing terms, not new discovery.
- Whether `deprecated_lid_session`'s functionality moved to a different encoding (e.g. numeric) instead of being dropped (§11) — no evidence found either way.
- The `registration` 4-byte width and the Business 2.27.2.2 build for this topic (not re-checked at 2.27.2.2).
- Live server-side behavior for any classifier/payload combination — all findings are static; no traffic was intercepted and no two-account send was performed.
