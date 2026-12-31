# WhatsApp Channels & Newsletters — Full RE Report
**Version:** 2.26.41.6 | **Date:** 2026-11-01
**Scope:** `@newsletter` JID domain and internal "newsletter" naming, follow/unfollow, channel creation, admin roles and handoff, the six `newsletterAdmin*`/`newsletterFollower*`/`newsletterScheduledMessage` proto fields, channel metadata (name, description, picture, verification, state), reactions on posts, view/follower counts, admin invite/revoke/accept flow, GraphQL/MEX newsletter operations (doc_ids), local storage, feature flags, error cases

---

## 1. What it is (technically)

A "channel" is the consumer name for what the client internally calls a **newsletter**: a one-to-many broadcast JID with server-side (non-E2E) storage, a small set of roles (owner/admin/subscriber/guest), and most control-plane operations carried over `w:mex` GraphQL rather than classic XMPP IQs. Content delivery (post fetch, status fetch, scheduled messages, live-update subscription) still uses a dedicated XMPP IQ namespace, `xmlns="newsletter"`. All statements are static analysis of the decompiled APK; nothing was captured on the wire. Tiers: **found** = read in code, **inferred** = deduced from code, **unknown** = not resolved. Unlike most of this repository's obfuscated-name reports, the client-visible newsletter package (`com.whatsapp.newsletter.*`, 122 files) ships with **readable class and method names** in 2.26.41.6; only shared infra (JID, message proto, IQ builders) is obfuscated and is re-resolved here from stable strings. (2.27.2.2: the package is still readable, 98 smali classes under `com/whatsapp/newsletter`, plus 46 under `newsletterenforcements`; the "122 files" figure was a 2.26.41.6 JADX-file count and is not comparable. Obfuscated ids below carry their 2.26.41.6 spelling and rotated; section 1.1 re-resolves the ones that matter, found by strings/constants in the 2.27.2.2 smali. Re-verification scope: header stays 2.26.41.6, touched claims are tagged inline.)

Out of scope: classic broadcast lists and `status@broadcast` — see [WA_BROADCAST_LISTS.md](WA_BROADCAST_LISTS.md). Contact/device lookup mechanics reused by newsletters (not newsletter-specific) — see [WA_USYNC.md](WA_USYNC.md).

| Entity | Value | Tier |
|--------|-------|------|
| JID server | `newsletter` (e.g. `120363000000000000@newsletter`) | found |
| `Jid.getType()` | **21** (re-verified 2.27.2.2: `X/0Cj.A0a` compares to `0x15`) | found |
| Encryption | `EnumC14260eC.NON_E2EE` — channel content is **not end-to-end encrypted** | found |
| Local model class | `C2130898y` ("NewsletterInfo"), extends the generic chat row `C14220e7` | found |
| JID class | `C1Y7` (`NewsletterJid`) (2.27.2.2: `X/1wG`, server string `"newsletter"`, type const `0x15` = 21) | found |
| Invite link | `https://whatsapp.com/channel/<invite_code>` | found |
| Local DB table | `newsletter` (columns include `membership`, `invite_code`, indexed) | found |

| Component | 2.26.41.6 name | Role |
|-----------|----------------|------|
| JID parser | `C0DL.A03` (server-string switch), `C1Y7` (JID), `C1Y8` (JID companion/cache) | validates numeric id, no leading zero, builds/caches `C1Y7` |
| JID predicates | `C0DZ.A0a(jid)` = `getType()==21`; `C0DZ.A0M` includes type 21 in the set that also contains groups (18), broadcast list (3), status (5) etc. | isNewsletter / multi-recipient-capable set |
| Local model | `C2130898y` | role, verification, mute, reaction setting, state, counts |
| Roles | `C9U5` (local enum), `C9U4` (wire string enum) | section 4 |
| Metadata job | `BaseMetadataNewsletterGraphqlJob`, `GetNewsletterAdminMetadataJob` | `NewsletterMetadata` / `NewsletterAdminMetadataQuery` |
| Update job | `UpdateNewsletterGraphqlJob` | `NewsletterMetadataUpdate` |
| Create/delete job | under `com.whatsapp.newsletter.editcreate`, `com.whatsapp.newsletter.delete` | `NewsletterCreate(Verified)` / `NewsletterDelete` |
| Message fetch | `GetNewsletterMessagesJob`, `GetNewsletterMessagesUpdatesJob`, `GetNewsletterMyAddOnMessagesJob`, `SendNewsletterMessageJob`, `SendViewReceiptJob` | `com.whatsapp.newsletter.messages.job` |
| Status (channel updates) fetch | `GetNewsletterStatusesJob`, `GetNewsletterStatusUpdatesJob`, `GetStatusMyAddOnsJob` | `com.whatsapp.newsletter.status.job` |
| IQ builder | `C9EN` (`xmlns="newsletter"` constructors), `C9E2` (view-role / child-node value sets) | section 6 |
| Admin invite send | `C9m6` (`UserActionsNewsletterMessaging`), `C213489Am` | section 5.4 |
| Reaction store | `C12H`, `C23768ANd` → table `newsletter_message_reaction` | section 7 |

### 1.1 Obfuscated ids re-resolved in 2.27.2.2 (found, strings/constants in the smali; ids rotate per build)

| 2.26.41.6 id | 2.27.2.2 id | Resolved by |
|--------------|-------------|-------------|
| `C0DL` (JID parser) / `C0DZ` (predicates) | `X/0Cb` / `X/0Cj` | `"newsletter"` server switch and `"Identifier must be a valid number starting with non-zero"` in `0Cb`; `0Cj.A0a` tests type `0x15` |
| `C1Y7` (JID) | `X/1wG` | server `"newsletter"`, type `0x15` |
| `Message` (`C30628DTw`) | `X/DAz` | `NEWSLETTER_*_FIELD_NUMBER` constants (section 5.1, 6) |
| `NewsletterAdminInviteMessage` (`C30596DSq`) | `D9A` | proto extractor `name_map.json` |
| `NewsletterFollowerInviteMessage` (`C30585DSf`) | `C0188D8c` | same |
| `FutureProofMessage` (`BD2`) | `C0243DAf` | same |
| `C9m6` `UserActionsNewsletterMessaging` (admin invite send) | `X/3Aw` | log string `userActionSendNewsletterAdminInviteMessages`, message-type tag `0x5e` = 94 (unchanged) |
| wire role `C9U4` | `X/BXY` | strings `ADMIN GUEST OWNER SUBSCRIBER` |
| `state.type` `C9UA` | `X/BXf` | `ACTIVE DELETED GEOSUSPENDED NON_EXISTING SUSPENDED` |
| `verification` `EnumC216369Tx` | `X/BXP` | `UNVERIFIED VERIFIED`; referenced by the `thread_metadata` parser `X/B06` |
| `verification_source` `EnumC216219Ti` | `X/BX9` | `LEGACY_MANUAL_REVIEW META_VERIFIED_SUBSCRIPTION` |
| `reaction_codes` `C9U3` | `X/BXX` | `ALL BASIC BLOCKLIST NONE` |
| `settings[].type` `EnumC216349Tv` | `X/BXN` | `MUTE_ADMIN_ACTIVITY MUTE_FOLLOWER_ACTIVITY` |
| local enforcement state `C9T2` / verification source `C9T1` / reaction setting `C9TA` | `X/BWG` / `X/BWF` / `X/BWT` | `NOT_ENFORCED SUSPENDED GEOSUSPENDED` / `UNKNOWN_VERIFICATION_SOURCE ...` / `DEFAULT ALL NONE BLOCKLIST` (same ordinal order) |
| admin-invite action enum `EnumC215899Sc` | `X/2qZ` | `NOT_SUPPORTED INVITE ACCEPT_INVITE REVOKE DISMISS` |
| `xwa2_newsletter` response chain `C208048tR`... | `X/B0B` (node), `X/B06` (`thread_metadata`) | literal `"xwa2_newsletter"`, field names `creation_time ... wamo_sub` |

A second verification enum `X/BXJ` (`UNCONFIRMED UNVERIFIED VERIFIED`) exists; the `thread_metadata` parser references `X/BXP`, not `X/BXJ`, so `UNCONFIRMED` is not a newsletter value (found for the parser reference; what `BXJ` serves: unknown). Not re-resolved in 2.27.2.2: `C2130898y`, `C9U5`, `C9EN`, `C9E2`, `X/RunnableC24381AnW`, `C12H`, `C23768ANd` (keep their 2.26.41.6 ids).

---

## 2. JID and domain

### 2.1 Parsing (found, `C0DL.A03`)

```java
// X.0DL (C0DL)
public C1Y7 A03(String str, String str2) throws C09B {
    String strTrim = str.trim();
    if (strTrim.isEmpty() || "0".equals(strTrim) || strTrim.indexOf("0") == 0)
        throw new C09B("Identifier must be a valid number starting with non-zero");
    if (!"newsletter".equals(str2)) throw new C09B(...);
    // cache lookup/insert, returns C1Y7(str)
}
```

`C1Y7.getServer()` returns the literal string `"newsletter"`; `getType()` returns `21`. Same no-leading-zero numeric-id rule as other multi-party JID types (groups, broadcast lists — see [WA_BROADCAST_LISTS.md](WA_BROADCAST_LISTS.md) §2.1). The generic JID router `C0DZ.A01` falls through to `C1Y7.A03.A02(str)` as its default case when the string is neither a known singleton, a `UserJid`, nor a `GroupJid` — i.e. `@newsletter` is the fallback domain in that parser (found).

### 2.2 Type-set membership (found, `C0DZ.java`)

```java
public static boolean A0a(Jid jid) { return jid != null && jid.getType() == 21; }   // isNewsletter
public static boolean A0M(Jid jid) {
    int type = jid.getType();
    return type==0||type==1||type==18||type==22||type==3||type==7||type==21||type==26||type==28;
}
```
`A0a` is the dedicated newsletter predicate. `A0M` groups type 21 together with groups (18/22), broadcast list (3), community (7) and others into a broader "multi-participant-capable" set (purpose of the exact grouping not fully traced; inferred to gate shared participant/session machinery).

---

## 3. Follow / unfollow

Following is **not** a stanza subscription; it is a `w:mex` mutation, and the local role (`C9U5`) flips between `GUEST` and `SUBSCRIBED`.

| Operation | doc_id | Variables (found) |
|-----------|--------|--------------------|
| `NewsletterJoin` | `24658527423838739` | `entry_point`, `record`, `recipient_account_id`, `sessions`, `jid`, `fetch_and_validate_vname`, `call_offer`, `request_bottom_sheet_fragment` |
| `NewsletterLeave` | `25758579043742316` | identical shape to `NewsletterJoin` |

Both doc_ids are unchanged in 2.27.2.2 (found, asset `whatsapp-android-mex_client_persist_ids.json`). Both are built by the same class, `X/RunnableC24381AnW.java` (found, 2.26.41.6 id; not re-resolved in 2.27.2.2). The shared variable set (`entry_point`, `call_offer`, `request_bottom_sheet_fragment`) suggests join/leave reuse a generic "chat action" mutation wrapper also used for calls and bottom-sheet-triggered actions elsewhere in the app (inferred).

Local role transitions on the `C2130898y` ("NewsletterInfo") object:

| Helper | Condition | Meaning |
|--------|-----------|---------|
| `A0p()` | `!muted && role==ADMIN` | is admin |
| `A0q()` | `!muted && (role==ADMIN \|\| role==OWNER)` | is admin or owner |
| `A0r()` | `role==SUBSCRIBED` | is following |
| `A0s()` | `role==GUEST` | not following (used to force `fetch_viewer_metadata=true` on a metadata refresh — found in `BaseMetadataNewsletterGraphqlJob`) |
| `A0u()` | `!muted && role==OWNER` | is owner |

UI error string on follow failure: `str1c0d` "Couldn't follow channel", `str1c0e` "Couldn't follow channel. Check your device's internet connection and try again." (found, `res/values/strings.xml`). (2.27.2.2: the same texts exist, resource names are now `APKTOOL_RENAMED_0x...` in the apktool tree, and a matching unfollow string "Couldn't unfollow channel. Check your device's internet connection and try again." exists; not listed in the 2.26.41.6 pass.)

---

## 4. Roles

Two parallel role enums exist: a local persisted enum and a wire string enum used in GraphQL variables/responses.

### 4.1 Local role (found, `C9U5`)

```java
GUEST=0 (A03), SUBSCRIBED=1 (A05), ADMIN=2 (A02), OWNER=3 (A04)
```
`C9U5.A00()` maps ordinal → a priority rank: GUEST→4, SUBSCRIBED→3, ADMIN→2, OWNER→1 (lower = more privileged; purpose — sort order for admin lists — inferred).

### 4.2 Wire role (found, `C9U4`, `serverValue` = enum name)

```
UNSET_OR_UNRECOGNIZED_ENUM_VALUE, ADMIN, GUEST, OWNER, SUBSCRIBER
```
Used as the `view_role` attribute value on the `smax:any` child of newsletter XMPP IQs (section 6) and as the GraphQL `viewer_metadata.role` value (section 8).

### 4.3 Capabilities and handoff

| Action | GraphQL op | doc_id |
|--------|-----------|--------|
| Invite a user as admin | `NewsletterAdminInvite` | `26278681041745438` |
| Revoke a pending admin invite | `NewsletterAdminInviteRevoke` | `24369392486051948` |
| Accept an admin invite | `NewsletterAcceptAdminInvite` | `24934958956134858` |
| Demote an admin | `NewsletterAdminDemote` | `25054538847517281` |
| Transfer ownership | `NewsletterChangeOwner` | `24737692515842078` |
| Admin profiles batch fetch | `NewsletterAdminProfilesQuery` | `28089989690595314` |
| Admin profile update (name/photo) | `NewsletterAdminProfileUpdate` | `25959584293627630` |
| Admin metadata (full, admin-only fields) | `NewsletterAdminMetadataQuery` | `26882701001369256` |
| Capabilities gate | `NewslettersAdminCapabilitiesQuery` | `27579307995002556` |

Admin-invite flow action enum (found, `EnumC215899Sc`, used by `AdminInviteErrorDialog`): `NOT_SUPPORTED=0`, `INVITE=1`, `ACCEPT_INVITE=2`, `REVOKE=3`, `DISMISS=4`. (2.27.2.2: same five names in `X/2qZ`; ordinals not re-read. All nine doc_ids in the table above are unchanged in 2.27.2.2.)

UI error strings (found): `str0095` "Couldn't accept the admin invite. Please try again.", `str106c`/`str2bed` "Couldn't transfer ownership. Please try again(.)/ later.", `str2300`/`str2abd` "Channel admin invite", `str22fb` "Invite %s as admin?", `str2bd8` "Invite as channel admin". (2.27.2.2: all six texts still present, resource names `APKTOOL_RENAMED_0x...`.)

---

## 5. Admin invite — client-to-client message, not just GraphQL

The admin-invite UX has **two** separate mechanisms that both run: a MEX mutation (`NewsletterAdminInvite`, server-side grant) and a normal end-to-end **1:1 message** carrying the invite payload to the invitee, built independently of MEX.

### 5.1 Proto (found, confirms and extends the `Messages/newsletterAdminInviteMessage` starting material)

`Message.newsletterAdminInviteMessage` — field **78** of `Message` (`C30628DTw`), type `NewsletterAdminInviteMessage` (obfuscated `C30596DSq` in 2.26.41.6; JADX constants on the class itself, not the field number on `Message`, since the admin-invite field constant wasn't in the grepped set — field 78 matches an earlier WAProto.proto reference and is independently corroborated by every other field below resolving exactly as documented):

| Field | Number | Type |
|-------|--------|------|
| `newsletterJid` | **1** | string |
| `newsletterName` | **2** | string |
| `jpegThumbnail` | **3** | bytes |
| `caption` | **4** | string |
| `inviteExpiration` | **5** | int64 |
| `contextInfo` | **6** | `ContextInfo` |

(2.27.2.2: `Message` is `X/DAz`; `NEWSLETTER_ADMIN_INVITE_MESSAGE_FIELD_NUMBER` = `0x4e` = 78 is now read directly off the class, closing the "not in the grepped set" caveat above; submessage `D9A`, fields 1-6 identical in `whatsapp-deobfuscated.proto`, and the 2.26.49.6 to 2.27.2.2 proto diff lists no newsletter message change.)

Confirmed field-number constants `CAPTION_FIELD_NUMBER=4`, `CONTEXT_INFO_FIELD_NUMBER=6`, `INVITE_EXPIRATION_FIELD_NUMBER=5`, `JPEG_THUMBNAIL_FIELD_NUMBER=3`, `NEWSLETTER_JID_FIELD_NUMBER=1`, `NEWSLETTER_NAME_FIELD_NUMBER=2` read directly off `C30596DSq` (found) — matches an earlier field map exactly for this version.

### 5.2 Send path (found, `C9m6` = `UserActionsNewsletterMessaging`)

```java
public final void A00(Context context, C1Y7 c1y7, String name, String caption, HashMap userJidToExpiration) {
    byte[] thumbnail = A01(context, c1y7);           // JPEG of the channel picture, quality 80
    for (entry in userJidToExpiration) {
        C213489Am item = new C213489Am(..., 94, ...); // message-type tag 94
        item.A01 = c1y7;          // newsletterJid
        item.A03 = name;          // newsletterName
        item.A00 = entry.value;   // inviteExpiration
        item.A02 = caption;
        item.A0O(thumbnail, false);
        // enqueued as a normal E2E message to the invitee's UserJid
    }
}
```
Log line: `"UserActionsNewsletterMessaging/userActionSendNewsletterAdminInviteMessages"`. (2.27.2.2: the log string is in `X/3Aw`, the message-type tag is still `0x5e` = 94; a parallel `UserActionsNewsletterMessaging/userActionSendNewsletterFollowerInviteMessages` log string exists in `X/3eP`, i.e. the follower-invite message (section 6.1) has its own send path, found as a string only, flow not traced, and not listed in the 2.26.41.6 pass.) One message is sent per invitee, each carrying its own expiration timestamp — i.e. the invite is a **per-recipient E2E message**, while the MEX `NewsletterAdminInvite` op (server-side) is the authoritative grant record (inferred relationship between the two paths; both present in code, order/dependency not traced).

### 5.3 Accept

The invitee's client calls `NewsletterAcceptAdminInvite` (MEX). Its request already carries the full metadata-fetch variable set (`fetch_followers_count`, `fetch_state`, `fetch_verification`, `fetch_viewer_metadata`, …) — accepting an invite and re-fetching the channel's metadata are one round trip (found, variables from `X/AbstractC23610Aaw.java`).

---

## 6. Other newsletter messages: follower invite, admin profile, scheduled

### 6.1 `newsletterFollowerInviteMessage` / `newsletterFollowerInviteMessageV2`

Confirmed in 2.26.41.6 exactly as the starting material states, and independently re-verified here: both `Message` fields exist (`NEWSLETTER_FOLLOWER_INVITE_MESSAGE_FIELD_NUMBER` = **108**, `NEWSLETTER_FOLLOWER_INVITE_MESSAGE_V2_FIELD_NUMBER` = **113**, both found as named constants on `C30628DTw`), and **both map to the identical submessage type**, `C30585DSf`:

| Field | Number | Type |
|-------|--------|------|
| `newsletterJid` | **1** | string |
| `newsletterName` | **2** | string |
| `jpegThumbnail` | **3** | bytes |
| `caption` | **4** | string |
| `contextInfo` | **5** | `ContextInfo` |

(2.27.2.2: constants `0x6c` = 108 and `0x71` = 113 on `X/DAz`, both still one type, `C0188D8c`, fields 1-5 unchanged.)

Why both field numbers exist for one type is still **unknown** — no behavioral split was found at the Java layer in this pass either (consistent with an earlier finding).

### 6.2 `newsletterAdminProfileMessage` / `newsletterAdminProfileStatusMessage` / `newsletterScheduledMessage`

All three confirmed present as named constants on `C30628DTw` (`NEWSLETTER_ADMIN_PROFILE_MESSAGE_FIELD_NUMBER` = **116**, `NEWSLETTER_ADMIN_PROFILE_STATUS_MESSAGE_FIELD_NUMBER` = **126**, `NEWSLETTER_SCHEDULED_MESSAGE_FIELD_NUMBER` = **132**), and all three resolve to the same generic one-field wrapper type, `BD2` (= `FutureProofMessage`):

```java
public final class BD2 { public C30628DTw message_; }   // field "message", number 1, type Message (recursive)
```

(2.27.2.2: constants `0x74` = 116, `0x7e` = 126, `0x84` = 132 on `X/DAz`, all three still typed `FutureProofMessage` = `C0243DAf` in the extracted proto.)

No field-specific render/validator class exists for any of the three (found, matches an earlier note for `newsletterAdminProfileMessage` and `newsletterScheduledMessage`). `newsletterScheduledMessage` does have a dedicated non-message surface: the local table `newsletter_scheduled_message` (`chat_row_id`, `scheduled_server_id`, unique-indexed) and the wire IQ child `<scheduled_messages/>` (section 6.3) — the scheduling *feature* is real and traced; only the `Message.newsletterScheduledMessage` proto field itself stays an unexpanded wrapper.

### 6.3 Related local tables

`newsletter_scheduled_message`, `newsletter_admin_profile` (`chat_row_id`, `admin_profile_id`, `timestamp`) back `NewsletterAdminProfilesQuery`/`NewsletterAdminProfileUpdate` and the scheduling UI respectively (found, `C0SG.java`, `C0S3.java`).

---

## 7. Channel posts: fetch, send, reactions, view counts

### 7.1 XMPP IQ namespace `newsletter` (found, `C9EN`)

Content retrieval and a few write actions use a dedicated IQ namespace, separate from MEX:

```xml
<iq xmlns="newsletter" type="get" to="<jid>@newsletter" id="…">
  <messages count="N">
    <smax:any type="jid" jid="<jid>@newsletter" view_role="admin|guest|owner|subscriber"/>
    <before count="N"/> <!-- or <after count="N"/> -->
  </messages>
</iq>
```

| Child element | Constructor | Purpose |
|---------------|-------------|---------|
| `<messages count/>` + `<before>`/`<after>` | `C9EN(C9EB, C9E2, id, count)` | paginate channel posts |
| `<message_updates count since/>` | `C9EN(C1Y7, C9E8, Long, id, count)` | delta sync of edited/deleted posts |
| `<statuses count/>` | `C9EN(C9E9, C9E2, id, count)` | channel status/update fetch |
| `<status_updates count since/>` | `C9EN(C1Y7, C9EA, Long, id, count)` | delta sync of status posts |
| `<scheduled_messages count/>` | `C9EN(C1Y7, C31085Dfd, id, count)` | pending scheduled posts |
| `<question_responses server_id count/>` (plain and `type="status"`) | `C9EN(...)` | poll/question answers on a post |
| `<my_question_responses server_id/>` | `C9EN(C1Y7, String, long)` | caller's own answers |
| `<my_addons type="status" limit jid/>` | `C9EN(C1Y7, String, int, long)` | caller's own reactions/add-ons |
| `<live_updates/>` (`type="set"`) | `C9EN(C1Y7, String)` | subscribe to live push for a channel |

(2.27.2.2: the child-element literals `messages`, `message_updates`, `statuses`/`status_updates`, `scheduled_messages`, `question_responses`, `my_question_responses`, `my_addons`, `live_updates` and the attribute `view_role` all still occur in the smali; constructor ids `C9EN`/`C9E2` not re-resolved, element shapes not re-read.)

The `view_role` attribute on `smax:any` carries the caller's own `C9U4` role string (admin/guest/owner/subscriber) with every content-fetch IQ — the server appears to gate response content (e.g. admin-only fields) per-request rather than purely by session state (inferred).

### 7.2 Send (found, `SendNewsletterMessageJob`) and view receipts

Posting to a channel reuses the standard send pipeline (not detailed further here; the job wraps the normal `<message>` stanza machinery). Viewing a post is explicit and separate from delivery/read receipts:

```java
// com.whatsapp.newsletter.messages.job.SendViewReceiptJob
<receipt to="<jid>@newsletter" id="…" type="view">
  <list><item server_id="…"/> …</list>
</receipt>
```
One `view` receipt batches multiple server message ids. This is the mechanism that feeds the per-post **view count** shown in the channel UI (found; the counter itself is server-aggregated — client only reports, never reads back a count via this IQ).

### 7.3 Reactions (found)

Reactions on channel posts are **aggregated, not attributed** in local storage:

```sql
CREATE UNIQUE INDEX newsletter_message_reaction_index
  ON newsletter_message_reaction (message_row_id, reaction);
-- columns include: reaction, reaction_count
```
i.e. one row per `(message, emoji)` pair with a running count, not one row per reacting user — matching the channel UI showing an aggregate count per emoji rather than a list of reactors to ordinary users. `newsletter_my_reaction_orphan_message` (`chat_row_id`, `server_message_id`, unique-indexed) holds the caller's **own** reaction when it arrives before the post it targets, to be reconciled once the post lands.

Who reacted is visible only to admins, via a dedicated MEX query:

| Operation | doc_id | Variables |
|-----------|--------|-----------|
| `NewsletterReactionSendersList` | `25219734117717032` | `server_id` |

Reaction policy is configurable per channel (section 8.2, `reaction_codes`): `ALL`, `BASIC`, `BLOCKLIST`, `NONE` (wire strings, see `C9U3`/`C9TA` below; 2.27.2.2: `X/BXX` / `X/BWT`, same values).

### 7.4 Follower / view counts in metadata

`thread_metadata.followers_count` is returned as part of `NewsletterMetadata` (section 8.1). A dedicated paginated op also exists:

| Operation | doc_id | Variables |
|-----------|--------|-----------|
| `NewsletterFollowers` | `25646542368289354` | `newsletter_id`, `count` |

Per-post view counts are not returned by a documented standalone op in this pass; they are inferred to live inside the per-message metadata returned by the `messages`/`message_updates` IQ (section 7.1), which was not expanded further here (unknown exact field name).

---

## 8. Channel metadata (GraphQL response shape)

### 8.1 `NewsletterMetadata` response (found, chain `C208048tR → C208038tQ → C208028tP`, GraphQL node `xwa2_newsletter`)

Android doc_id of the operation: `NewsletterMetadata` = `26629010453445271` (found, `whatsapp-android-mex_client_persist_ids.json`; identical in 2.26.41.6, 2.26.45.10, 2.26.49.6 and 2.27.2.2; the 2.26.41.6 pass did not record it). 2.27.2.2: node literal `xwa2_newsletter` in `X/B0B`, `thread_metadata` fields in `X/B06` with the same names (`creation_time`, `description`, `followers_count`, `handle`, `invite`, `name`, `picture`, `pinned_messages`, `preview`, `settings`, `verification`, `verification_source`, `wamo_sub`); the literals `refresh_after_interval_sec` and `wamo_sub_status` also still occur.

```
xwa2_newsletter {
  id
  refresh_after_interval_sec
  state { type }                                    // C9UA
  status_metadata { last_status_sent_time, last_status_server_id }
  thread_metadata {
    creation_time
    description { text, id }
    followers_count
    handle
    invite                                           // invite code / link token
    name { text, id }
    picture { direct_path, type, url, id }
    pinned_messages[]
    preview
    settings { reaction_codes { value } }            // C9U3
    verification                                     // EnumC216369Tx
    verification_source                              // EnumC216219Ti
    wamo_sub { plan_id }
  }
  viewer_metadata {
    role                                             // C9U4
    settings[]                                       // { type, value } = EnumC216349Tv / EnumC216359Tw
    wamo_sub_status                                  // EnumC216229Tj
  }
}
```

### 8.2 Enums (found)

| Enum | Values (server-value strings where applicable) |
|------|---|
| `state.type` (`C9UA`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`, `ACTIVE`, `DELETED`, `GEOSUSPENDED`, `NON_EXISTING`, `SUSPENDED` |
| `verification` (`EnumC216369Tx`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`, `UNVERIFIED`, `VERIFIED` |
| `verification_source` (`EnumC216219Ti`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`, `LEGACY_MANUAL_REVIEW`, `META_VERIFIED_SUBSCRIPTION` |
| `viewer_metadata.role` (`C9U4`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`, `ADMIN`, `GUEST`, `OWNER`, `SUBSCRIBER` |
| `wamo_sub_status` (`EnumC216229Tj`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`, `ACTIVE`, `INACTIVE` |
| `settings[].type` (`EnumC216349Tv`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`, `MUTE_ADMIN_ACTIVITY`, `MUTE_FOLLOWER_ACTIVITY` |
| `settings[].value` (`EnumC216359Tw`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`, `OFF`, `ON` |
| `reaction_codes.value` (`C9U3`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`, `ALL`, `BASIC`, `BLOCKLIST`, `NONE` |

(2.27.2.2: all wire-enum value sets above re-read unchanged in `X/BXf`, `X/BXP`, `X/BX9`, `X/BXY`, `X/BXN`, `X/BXX`; ids in section 1.1.)

Local mirrors on `C2130898y` ("NewsletterInfo"): verification state `EnumC216079Su` (`NOT_VERIFIED=0`, `VERIFIED=1`), verification source `C9T1` (`UNKNOWN_VERIFICATION_SOURCE=0`, `META_VERIFIED_SUBSCRIPTION=1`, `LEGACY_MANUAL_REVIEW=2`), enforcement state `C9T2` (`NOT_ENFORCED`, `SUSPENDED`, `GEOSUSPENDED` — gated for read behind flag **3877** in `A0w`/`A0x`), local "active" state `C9T3` (`NOT_SET`, `INACTIVE`, `ACTIVE`), migration/creation progress `C9T9` (`NOT_STARTED`, `IN_PROGRESS`, `FAILED`, `COMPLETED`), directory visibility `EnumC216039Sq` (`PUBLIC`, `PRIVATE`) and local reaction setting `C9TA` (`DEFAULT=0`→wire `"BASIC"`, `ALL=1`→`"ALL"`, `NONE=2`→`"NONE"`, `BLOCKLIST=3`→`"BLOCKLIST"` — mapping read from `UpdateNewsletterGraphqlJob.A0M`).

### 8.3 Update (found, `UpdateNewsletterGraphqlJob` → `NewsletterMetadataUpdate`)

```js
// GraphQl input built for doc_id 27150690864552229
updates: {
  description?: string,   // "" clears
  name?: string,
  picture?: base64,        // "" clears
  admin_profiles_enabled?: { settings: { admin_profiles_enabled, reaction_codes: { value: "ALL"|"BASIC"|"NONE"|"BLOCKLIST" } } }
}
newsletter_id: <jid>
fetch_image: true, fetch_preview: true, fetch_name: true,
fetch_viewer_metadata / fetch_state / fetch_verification / fetch_followers_count: <bool, usually mirrors viewer role>
```

### 8.4 Verification UI strings (found)

`str136f` "New verified channel", `str2be2`/`str2be3` "Create verified channel"/icon, `str2c51` "Verified channels", `str2c78` "Your verified badge will be removed from this channel. Your Meta Verified subscription will remain active.", `str2ca9` "Sorry, you cannot change the name of a verified channel from the app. Please contact customer support for assistance." (changed in 2.27.2.2: wording is now "You can't change the name of a verified channel from the app. Please contact customer support for assistance."; the other strings of this paragraph are unchanged) — i.e. verified channels have a server-enforced immutable name (client-side UX only; enforcement side unknown).

### 8.5 Channels-in-Chats migration (2.27.2.2; consumer and Business; static, research archive `Etc/dev-beta-features-2.27.2.2`)

The `com.whatsapp.newsletter.migration` package (repository, auto-migrator, destinations and snapshot fetchers, `NewsletterMigrationReviewActivity`, `NewsletterMigrationMovedBottomSheet`, `NewsletterMigrationChannelIdentityView`) moves followed channels from the Updates tab into a Channels folder in Chats. Evidence for 2.27.2.2:

| Item | Value | Tier |
|------|-------|------|
| Backend op `NewsletterMigrationDestinationsQuery` | doc_id `38792056207107698` (www catalog, `whatsapp-android-www_client_persist_ids.json`, since 2.26.41.6, present in 2.27.2.2); node `xwa_newsletter_migration_destinations`, fields `followed_newsletter_ids`, `administered_newsletter_ids`, destination `ARCHIVE`/inbox | found (doc_id), found (fields per research archive) |
| `SyncActionValue` field **104** `channelsFolderChatPreferenceAction` (`PV2`, Business `Ez5`) | new in 2.27.2.2; one sub-message, field 1 `preference` enum `CHANNELS_FOLDER_CHAT_PREFERENCE_UNKNOWN`=0, `_FOLDER_ONLY`=1, `_ALL_CHATS`=2; wire name `channels_folder_chat_preference`, collection `regular_low`; index `[wire name, chat JID]` | field/enum names found; meaning of FOLDER_ONLY vs ALL_CHATS inferred |
| `channelsFolder` bool (field **4**) in the device-capabilities sub-message `newsletterChatsMigration` (`SyncActionValue.deviceCapabilities`=54 / `deviceCapabilitiesV2`=92, sub-field 11) | companion follows the primary's value (`NewsletterMigrationCapability/followPrimary` log); purpose inferred | field found, purpose inferred |
| Client state machine strings (`NewsletterMigrationMovedBottomSheet`) | `channels_folder`, `chats_review`, `chats_countdown_final_day`, `countdown_final_day`, `migration_complete`, `chats_rollback`, `rolled_back`; auto-migrator logs `migrated ... to archive / to inbox` | found |
| Gate | AB **37159** (`0x9127`) true AND AB **37161** (`0x9129`) false, plus a `Function0` precondition (content unknown); both props default false, so the feature is off by default; AB **38695** (`0x9727`, default false) only selects a text variant of the "moved" sheet and is not the master gate | found (props, defaults); effect of the precondition unknown |
| Debug pref | `newsletter_chats_migration_debug_master_forced` (descriptor list; semantics unknown) | found (string), unknown (semantics) |

Server-side rollout state is unknown; nothing was run live.

---

## 9. GraphQL / MEX newsletter operations (doc_ids)

All doc_ids below were independently re-verified for this build against `assets/whatsapp-android-mex_client_persist_ids.json` inside `WhatsApp_2.26.41.6.apk` (found — doc_ids are static asset entries, not obfuscated, and are stable across the version comparison attempted here). 46 `Newsletter*` operations exist in that asset in total; the ones not detailed elsewhere in this report. (Changed in 2.27.2.2: the same asset in 2.27.2.2 (260 ops total) holds 48 such operations; since 2.26.41.6 two were added at 2.26.45.10, `NewsletterCounterIncrement` `28362058140139120` and `NewsletterCounterDecrement` `29649372531322040` (purpose inferred from names), and three doc_ids rotated at 2.26.45.10 and have not moved since: `NewsletterBlockUser` now `28321960174148005`, `NewsletterQuestionResponseStateUpdate` now `28955984354029416`, `NewsletterRecommended` now `29094080403564923`. Every other doc_id in sections 3, 4.3, 7, 8 and this table is byte-identical in 2.27.2.2; the three corrected values are shown below.)

| Operation | doc_id | Purpose (inferred from name/variables) |
|-----------|--------|------------------------------------------|
| `NewsletterCreate` | `27009199332109318` | create a channel |
| `NewsletterCreateVerified` | `27777918425146464` | create a pre-verified channel (privileged accounts) |
| `NewsletterDelete` | `31838460859131915` | delete a channel |
| `NewsletterUpdateVerification` | `27133493439664458` | request/update verification state |
| `NewsletterHide` / `NewsletterUnhide` | `25033614912931367` / `24551592861177484` | directory visibility toggle (local `EnumC216039Sq`) |
| `NewsletterFollowing` | `26856957210673444` | list of channels the account follows |
| `NewsletterDirectoryList` / `Search` / `CategoryPreview` | `27480627564903390` / `27887355094203575` / `27432651036395658` | public directory browsing |
| `NewsletterSimilar` / `NewsletterRecommended` | `36410329795280256` / `29094080403564923` (`NewsletterRecommended` 2.26.41.6: `26638880912457992`; rotated 2.26.45.10, same in 2.27.2.2) | discovery |
| `NewsletterInsights` | `24672564052397921` | owner/admin analytics |
| `NewsletterPinMessages` / `NewsletterUnpinMessages` | `28521965914059511` / `37386851567568720` | pinned-post management (`message_ids`) |
| `NewsletterBlockUser` | `28321960174148005` (2.26.41.6: `25106066249006236`; rotated 2.26.45.10, same in 2.27.2.2) | block a follower |
| `NewsletterLogExposures` | `24606408825709914` | directory impression telemetry |
| `NewsletterLinkPreviewCheck` | `24188786150796507` | validate link preview domains in posts |
| `NewsletterPollVoterList` | `24803802869271956` | poll voters on a post (`jid`, `vote_hash`) |
| `NewsletterQuestionResponseStateUpdate` | `28955984354029416` (2.26.41.6: `24896618076668076`; rotated 2.26.45.10, same in 2.27.2.2) | Q&A moderation state |
| `NewsletterLabelAiContent` / `NewsletterLabelPaidPartnership` | `27470054215955630` / `26221505494211174` | per-post AI-generated / paid-partnership label |
| `NewsletterChangeWamoSub` / `Enable`/`DisableWamoSub` | `25201342542835866` / `25122474967344830` / `31916794074578680` | WhatsApp monetization subscription state |
| `NewsletterUserReports` / `NewsletterCreateReportAppeal` | `27149305681394065` / `27792557363683798` | abuse reporting / appeal |
| `NewsletterEnforcements` / `NewsletterEnforcementAlertStates` | `27089116857425014` / `27640745535604048` | enforcement/suspension state (own `com.whatsapp.newsletterenforcements` package) |
| `NewsletterUpdateUserSetting` | `24935528202764688` | per-user UI pref (e.g. contact-picker tooltip count) |
| `FetchNewsletterRankingFeatures` | `24742757908756088` | ranking signal fetch (directory/recommendation) |
| `NewsletterCounterIncrement` / `NewsletterCounterDecrement` (2.26.45.10, present in 2.27.2.2) | `28362058140139120` / `29649372531322040` | counter mutation pair; purpose inferred from names only (no call site read) |
| `NewsletterMetadata` | `26629010453445271` | channel metadata fetch (section 8.1); the 2.26.41.6 pass left this id unrecorded |

All are `w:mex` IQs (`type="get"`), schema `whatsapp_mex`, transport confirmed by the shared `C16880is`/`TreeWithGraphQL` call pattern seen in §5–8 (found). Response shapes beyond §8's `NewsletterMetadata` were not expanded in this pass (unknown).

### 9.1 `FetchNewsletter` response/request shape — WhatsApp **Web** Mex evidence (added evidence, found/inferred, Web `waVersion 2.3000.1046183720`; not re-derived on the Android 2.26.41.6/2.26.45.10 target this report otherwise analyses)

Partially closes the §15 item "Full response shape of most MEX ops beyond `NewsletterMetadata`" — for one operation (`FetchNewsletter`), on **WhatsApp Web**, not Android. Source: `wa-spec` (`github.com/vinikjkkj/wa-spec`, `packages/mex/`), a daily automated extraction of the live WhatsApp Web JS bundle (readable minified source, not decompiled bytecode) — a different evidence class from the rest of this report (no APK, no JADX, no traffic capture by this extraction or by this report). Operation name, `docId`, and the raw request/response shape are read as literal source tokens (found); per-field leaf *types* are inferred by the pipeline's own layered process (call-site coercions, cross-module enum tables, naming-convention heuristics, and, when available, a separate live-capture tool) — see research archive `Protocols/mex-graphql/info.md` and `research/2.3000.1046183720/upstream-README.md` for the method.

| Item | Value | Tier |
|---|---|---|
| `originalName` | `WAWebMexFetchNewsletterJobQuery` | found |
| `docId` (Web) | `27456920720571478` | found |
| `operationKind` | `query` | found |
| `clientDocId` | absent on this and all 205 operations inspected in this capture | found (absence) |
| Relation to Android | §8.1's Android `NewsletterMetadata` fetch chain (`C208048tR → C208038tQ → C208028tP`) carries no doc_id literal in this report; whether the Android client uses this same `docId` or a separate per-platform one for the equivalent fetch is unresolved (changed in 2.27.2.2 evidence: the Android asset lists `NewsletterMetadata` = `26629010453445271`, a different value from the Web `27456920720571478`, which does not occur in the Android catalog at all; that the two are the equivalent fetch is inferred from the names, the request/response shapes were not compared) | found (ids differ), inferred (equivalence) |

**Request shape (not covered anywhere else in this report, found):**

```
variables: fetch_creation_time, fetch_full_image, fetch_pinned_messages,
           fetch_status_metadata, fetch_viewer_metadata, fetch_wamo_sub, input
input: { key: string, type: enum:INVITE|JID, view_role: enum:ADMIN|GUEST|OWNER|SUBSCRIBER }
```

I.e. the fetch is keyed by either an invite code or a JID (`type` selects which), and `view_role` is a caller-supplied variable, not only a returned field.

**Response shape cross-check against §8.2's Android-derived enums:**

| Field | Android (§8.2, found) | Web `FetchNewsletter` (found/inferred) | Note |
|---|---|---|---|
| `state.type` | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE, ACTIVE, DELETED, GEOSUSPENDED, NON_EXISTING, SUSPENDED` (`C9UA`) | `ACTIVE\|DELETED\|GEOSUSPENDED\|NON_EXISTING\|SUSPENDED` | matches minus the protobuf default sentinel, which a comparison-based extractor structurally cannot observe (inferred reason) |
| `verification` | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE, UNVERIFIED, VERIFIED` (`EnumC216369Tx`) | `UNVERIFIED\|VERIFIED` | matches, same caveat |
| `viewer_metadata.role` | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE, ADMIN, GUEST, OWNER, SUBSCRIBER` (`C9U4`) | `ADMIN\|GUEST\|OWNER\|SUBSCRIBER` | matches, same caveat — cross-platform agreement on the role enum |
| `wamo_sub_status` | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE, ACTIVE, INACTIVE` (`EnumC216229Tj`) | `ACTIVE\|INACTIVE` | matches, same caveat |
| follower-count field name | `thread_metadata.followers_count` (§8.1) | `subscribers_count` | **naming differs between platforms** for what is presumably the same counter; not resolved whether this is a genuine schema difference or a per-platform field alias — filed as unknown rather than assumed-identical |

Every Web-side `enum:...` set above is an explicit lower bound (only values some caller in the bundle actually compares against; research archive `info.md` "Ambiguous or unresolvable claims" §3) — "observed members," not a closed schema, the same caution this report already applies to its own §8.2 Android enum tables.

**Scope limit:** this closes one operation (`FetchNewsletter`) of the 46 `Newsletter*` doc_ids tabulated in §9; the response shapes of the other 45 remain unexpanded, and the §15 item stands for all of them. The Web capture corroborates that the enum sets are plausible cross-platform; it does not confirm the Android client's wire format matches byte-for-byte, and no doc_id rotation check was performed (`wa-spec` is a daily pipeline — the `docId` above is a single-day snapshot, found at capture time only). Not checkable from the APK for 2.27.2.2 and left as-is (research archive `Protocols/mex-graphql`, 2.27.2.2 re-verification).

---

## 10. Storage

| Table | Key columns (found) |
|-------|----------------------|
| `newsletter` | `membership` (indexed), `invite_code` (indexed) |
| `newsletter_message` | unique on `(chat_row_id, server_message_id)`; `is_autodelete_eligible` (indexed) |
| `newsletter_message_reaction` | unique on `(message_row_id, reaction)`; `reaction`, `reaction_count` |
| `newsletter_my_reaction_orphan_message` | unique on `(chat_row_id, server_message_id)` — caller's own reaction arriving before its target post |
| `newsletter_admin_profile` | unique on `(chat_row_id, admin_profile_id)`; `timestamp` (indexed) |
| `newsletter_subscribers` | indexed on `(chat_row_id, type_of_fetch)` |
| `newsletter_scheduled_message` | unique on `(chat_row_id, scheduled_server_id)` |
| `newsletter_interaction` | indexed on `timestamp_ms` and `(newsletter_jid_row_id, timestamp_ms)` |
| `newsletter_linked_account` | indexed on `chat_row_id` |
| `newsletter_pinned_message` | indexed on `(chat_row_id, pin_timestamp_ms)` |
| `newsletter_media_clear` | unique on `(chat_row_id, media_type)` |
| `message_newsletter_admin_invite` (2.27.2.2) | indexed on `newsletter_jid_row_id`; per-message table for the section 5 admin-invite message |
| `message_newsletter_follower_invite` (2.27.2.2) | indexed on `newsletter_jid_row_id`; per-message table for the section 6.1 follower-invite message |
| `message_newsletter_fts` (2.27.2.2) | FTS4 virtual table, columns `content`, `fts_jid`, `fts_namespace` |

All eleven tables/indexes above were re-found as `CREATE ... IF NOT EXISTS` literals in the 2.27.2.2 smali (index names and key columns unchanged). The last three rows were not listed in the 2.26.41.6 pass; whether they are new in a later build was not checked (found as strings, purpose inferred from names).

Shared chat infrastructure (`chat`/`chat_view`, `message` core columns) is reused as for any `Jid`-typed chat, same as groups/broadcast lists (see [WA_BROADCAST_LISTS.md](WA_BROADCAST_LISTS.md) §3.5) — not re-detailed here.

---

## 11. Feature flags

IDs as read at call sites in `com.whatsapp.newsletter.*`; defaults not all resolved in this pass (marked where known).

| ID | Controls |
|----|----------|
| **3877** | gates read of the local enforcement-state helpers `A0w`/`A0x` (`SUSPENDED`/`GEOSUSPENDED` checks) on `C2130898y` |
| **1777** | country selector in directory filters (2.27.2.2: unverified, conflicts with the catalog name, see 11.1) |
| **5276** | channel-identity view during newsletter→something migration UI |
| **6445** | `ShareNewsletterInviteLinkActivity` |
| **6618** | `ViewNewsletterProfilePhoto` |
| **7237** | `NewsletterStatusView` |
| **9096** | `SendNewsletterMessageJob` |
| **12989** | `NewsletterDirectoryCategoriesActivity` |
| **15754** | perf-tracker "messages_fetch_end" marker in `GetNewsletterMessagesJob` |
| **17985** | `ForwardCounterAcsRepository` (forwarded-post counter) |
| **19889** | `ForwardCounterApi` |
| **23797** | `NewsletterDescriptionView` |

Exact default values and the gated behavior's full extent were not traced beyond "class is reachable only when the flag is on" (inferred from call-site shape); treat this table as a map of where to look, not confirmed on/off defaults (unknown for most rows).

### 11.1 Re-check in 2.27.2.2 (found call sites; names inferred from the 2.26.35.8 legacy catalog)

Prop names come from `Protocols/ab-props/research/2.26.35.8/android-legacy-code-catalog.csv` (an older build, so the name for a code is inferred for 2.27.2.2); the catalog's target default for every catalogued row below is `false`; the 2.27.2.2 shipped default of these ten codes was not re-read (unknown).

| ID | Legacy name (inferred) | 2.27.2.2 call site (const `0x...` in smali) |
|----|------------------------|---------------------------------------------|
| **3877** (`0xf25`) | not in the catalog | still read in `NewsletterManager`, `RemoteNewsletterPinningManager` and several `X/` classes (the 2.26.41.6 attribution to the enforcement-state helpers `A0w`/`A0x` was not re-resolved) |
| **5276** (`0x149c`) | `BLUE_ENABLED` | `NewsletterMigrationChannelIdentityView` |
| **6445** (`0x192d`) | `CHANNELS_STATUS_INVITE_LINKS_PRODUCTION_ENABLED` | `ShareNewsletterInviteLinkActivity` |
| **6618** (`0x19da`) | `META_VERIFIED_NEWSLETTER_ENABLED` | `ViewNewsletterProfilePhoto`, `NewsletterInfoActivity` |
| **7237** (`0x1c45`) | `CHANNELS_ADMIN_REPLY_RECEIVER_ENABLED` | `NewsletterStatusView` |
| **9096** (`0x2388`) | `ANDROID_CHANNEL_VIDEO_SERVER_TRANSCODE_UPLOAD` | `SendNewsletterMessageJob` |
| **12989** (`0x32bd`) | `CHANNELS_CATEGORIES_REPLACE_RECOMMENDED_CHANNELS_ENABLED` | `NewsletterDirectoryCategoriesActivity` |
| **19889** (`0x4db1`) | `NEWSLETTER_FORWARD_COUNTER_INFRA_ENABLED` | `ForwardCounterApi` |
| **15754**, **17985**, **23797** | `CHANNELS_OPEN_QPL_IMPROVEMENTS_ENABLED`, `ACS_LISTENER_STRONG_REF_ENABLED`, `CHANNELS_PHONE_NUMBER_LINK_IN_DESCRIPTION_ENABLED` | codes still in the default maps, but no constant read found in the `com/whatsapp/newsletter` classes named in the table above (`GetNewsletterMessagesJob`, `NewsletterDescriptionView` no longer show it); current readers unknown |
| **1777** (`0x6f1`) | `IS_META_EMPLOYEE_OR_INTERNAL_TESTER` (default `false`) | no read in `com/whatsapp/newsletter`; the table row above (country selector in directory filters) is not reproduced for 2.27.2.2 and conflicts with the catalog name, treat as unverified |

New props read inside the newsletter code in 2.27.2.2 (found; names inferred; defaults from the research archive's 2.27.2.2 default tables): **38274** (`SendNewsletterMessageJob` and one more reader; shipped `false`, debug descriptor `true`); **41999** (`AiContentLabelsBottomSheet`; shipped `false`, debug `true`); **3604** `MEX_NEWSLETTER_KILLSWITCH` (shipped `false`); **17251** `WAMO_SUB_CHANNEL_SUBSCRIPTION_KILL_SWITCH` (shipped `false`, read in `NewsletterInfoActivity`); **25979** `CHANNELS_ANR_HOLDOUT_FIXES_ENABLED` (shipped `false`). Migration gates: section 8.5.

---

## 12. Error cases

| Symptom | Cause | Fix / expected behavior |
|---------|-------|--------------------------|
| "Couldn't follow channel" (`str1c0d`/`str1c0e`) | `NewsletterJoin` failed or no connectivity | retry; check connection |
| "Couldn't accept the admin invite. Please try again." (`str0095`) | `NewsletterAcceptAdminInvite` failed | retry |
| "Couldn't transfer ownership…" (`str106c`/`str2bed`) | `NewsletterChangeOwner` failed | retry later |
| "Sorry, you cannot change the name of a verified channel from the app." (`str2ca9`; changed in 2.27.2.2: "You can't change the name of a verified channel from the app.") | channel is `VERIFIED`; name immutable client-side | contact support (server-side; unknown exact enforcement) |
| Own reaction has no matching post yet | reaction stanza/event raced the post's own delivery | held in `newsletter_my_reaction_orphan_message` until the post lands, then reconciled |
| `state.type` = `SUSPENDED`/`GEOSUSPENDED` | enforcement action against the channel | content fetch still returns `state`; posting/admin actions presumably blocked server-side (unknown exact gate) |
| `state.type` = `DELETED`/`NON_EXISTING` | channel deleted or never existed | client should drop the local `newsletter` row (apply path not traced) |
| Admin-invite action = `NOT_SUPPORTED` (`EnumC215899Sc`) | invite/accept/revoke attempted in an unsupported context (e.g. role, build) | generic error dialog, no retry button (`str5735`) |

---

## 13. Key distinctions

| Do not confuse | Difference |
|----------------|------------|
| Newsletter (`@newsletter`, type 21) vs broadcast list (`@broadcast`, type 3) | newsletter: server-stored, non-E2E, public follow model, roles; broadcast list: E2E sender-key fan-out to saved contacts only — see [WA_BROADCAST_LISTS.md](WA_BROADCAST_LISTS.md) |
| `xmlns="newsletter"` IQ vs `w:mex` `Newsletter*` GraphQL ops | IQ = content fetch/paginate/subscribe (messages, statuses, scheduled, live-updates); MEX = metadata, roles, directory, moderation, monetization |
| `newsletterAdminInviteMessage` (E2E 1:1 message, field 78) vs `NewsletterAdminInvite` (MEX mutation) | the message is the per-recipient notification with its own expiration; the MEX op is the server-side grant — both exist, relationship inferred |
| `newsletterFollowerInviteMessage` (field 108) vs `newsletterFollowerInviteMessageV2` (field 113) | identical payload type (`C30585DSf`); duplication reason unknown |
| Local role `C9U5` (GUEST/SUBSCRIBED/ADMIN/OWNER) vs wire role `C9U4` (…GUEST/ADMIN/OWNER/SUBSCRIBER) | same four roles, different ordinal order and different string casing/ordering — do not assume ordinal compatibility |
| `reaction_codes` wire value (`ALL`/`BASIC`/`BLOCKLIST`/`NONE`, from `C9U3`) vs local `C9TA` ordinal-to-string map | local ordinal 0 (`DEFAULT`) serializes to wire string `"BASIC"`, not `"DEFAULT"` |
| Per-post reaction storage (`newsletter_message_reaction`, aggregate count) vs normal message reactions | channels store one row per `(message, emoji)` with a count, not one row per reacting user |

---

## 14. Complete flow

```
[Admin]  create channel
    │   NewsletterCreate / NewsletterCreateVerified (MEX) ──► [WA Server] allocates <id>@newsletter
    ▼
[Admin]  set name/description/picture, reaction policy
    │   UpdateNewsletterGraphqlJob ──► NewsletterMetadataUpdate (MEX)
    ▼
[Admin]  invite co-admin
    │   C9m6: per-recipient E2E message (newsletterAdminInviteMessage, field 78, own expiration)
    │   + NewsletterAdminInvite (MEX, server-side grant)
    ▼
[Invitee]  NewsletterAcceptAdminInvite (MEX) ──► role GUEST/SUBSCRIBED → ADMIN (C9U5)

[User]  discover channel (directory / shared link https://whatsapp.com/channel/<code>)
    ▼
[Client]  NewsletterJoin (MEX) ──► role → SUBSCRIBED
    ▼
[Client]  <iq xmlns="newsletter" type="get"><messages count view_role=subscriber/></iq>
    │◄── posts, paginated by before/after server_id
    ▼
[User]  views post ──► <receipt type="view"><list><item server_id/></list></receipt> (view count)
[User]  reacts ──► newsletter_message_reaction (aggregate count, own reaction may be orphaned until post lands)

[Admin]  moderates: NewsletterReactionSendersList (who reacted), NewsletterBlockUser,
         NewsletterPinMessages/Unpin, NewsletterUpdateVerification, NewsletterChangeOwner
    ▼
[Owner]  delete channel ──► NewsletterDelete (MEX)
```

---

## 15. Unknowns

| Item | Reason |
|------|--------|
| Exact relationship/ordering between the E2E admin-invite message and the MEX `NewsletterAdminInvite` grant | both exist in code; which is authoritative, or whether one triggers the other, not traced |
| Why `newsletterFollowerInviteMessage` (108) and `…V2` (113) share one proto type | no behavioral split found at the Java layer |
| Per-post view-count field name/location in the message-fetch response | inferred to exist inside `messages`/`message_updates` IQ payload; not expanded |
| Server-side enforcement of immutable name on verified channels | client only shows a static error string |
| Full response shape of most MEX ops beyond `NewsletterMetadata` (2.27.2.2: unchanged, still not read; 48 ops now) | not read in this pass for Android; §9.1 adds `FetchNewsletter`'s request/response shape from WhatsApp Web (`wa-spec`, `waVersion 2.3000.1046183720`) — closes 1 of 46 ops, Web platform only, still unknown/unread for the other 45 and for Android's own wire shape |
| Default values for most feature flags in §11 | class-reachability only, not confirmed default state |
| Purpose of `NewsletterCounterIncrement`/`Decrement`, `message_newsletter_*` tables, follower-invite send path (`X/3eP`) | found as names/strings in 2.27.2.2, behaviour not traced |
| Server rollout of the Channels-in-Chats migration (section 8.5) | only client gates read; rollout state unknown |
| Traffic / live server behavior | nothing captured; static analysis only |

---

## 16. Baileys

Not covered: `baron-baileys-v2` (the Baileys fork used as the comparison baseline in this repository's other reports) has no confirmed, verified-against-this-APK newsletter/channel implementation to compare at the time of writing. No Baileys-side code was inspected for this report; adding a Baileys section without checked facts would violate this repository's evidence rules. If/when `baron-baileys-v2` ships newsletter support, this section should be filled in against the JID (type 21, server `newsletter`), the `xmlns="newsletter"` IQs of §7.1, and the MEX doc_ids of §9.
